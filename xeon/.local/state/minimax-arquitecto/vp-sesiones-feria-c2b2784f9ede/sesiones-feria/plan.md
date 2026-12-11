# Plan: sesiones-feria — la presencia de operadores (`user_sessions`) es de UNA feria

Worktree `/home/cesar/ai-worktrees/vp-sesiones-feria`, rama `bugfix/claude-sesiones-feria-20261127` (base develop
83a742a5 + 4a703f87). Todas las rutas son relativas a la raíz del worktree. Sin atribución a IA en los commits;
commit por tarea con `git commit --only -- <rutas>`.

## Diagnóstico

Reproducido (ver al final de la sección). Causa:

1. **El documento de sesión no lleva feria.** `app/src/hooks/useFirestore.js:1461-1477` (`updateMySession`),
   `:1524-1538` (registro) y `:1567-1574` (latido) escriben `uid, username, selectedPuestos, puestosInDrawer,
   lastActivity, color`. Nada de `feriaId`.
2. **El listener escucha la colección completa.** `app/src/hooks/useFirestore.js:1481-1482`:
   `onSnapshot(collection(db, "user_sessions"), …)`. Toda cuenta activa recibe las sesiones (con el nombre del
   operador) de cualquier feria y de cualquier municipio (minimización, Ley 21.719 art. 3).
3. **Los ids de puesto se repiten entre ferias.** `app/src/lib/grillaPuestos.js:39-41`: `id = <prefijo>_<numero>`
   (`a_12` existe en toda feria con sector «A»).
4. **El bloqueo se decide solo por id.** `app/src/components/GestionPuestos.jsx:3753-3771` arma
   `puestosSeleccionadosPorOtros` / `puestosEnDrawerPorOtros` con `Map<puestoId, …>` de TODAS las sesiones, y
   `:4645-4646` + `:1613` (`bloqueadoPorOtro = … (isInDrawerByOther || otherUserSelection) …`) marca «en atención por
   …» el `a_12` de la feria B porque alguien tomó el `a_12` de la feria A. El puesto queda `aria-disabled` y no se
   puede seleccionar (es presentación; la doble venta la frenan transacción y reserva, pero el operador de B queda
   trabado hasta 60 s).
5. **La regla no acota nada.** `app/firestore.rules:2019-2022`: `allow read: if activo();` y el `create` exige
   `keys().hasOnly([...])` SIN `feriaId` (hoy una sesión con feria sería RECHAZADA: por eso reglas y hosting se
   publican juntos). Además `useAuth.js:315` y `useFirestore.js:1581-1584` (`clearAllUserSessions`) consultan por `uid`, y la
   limpieza inicial (`useFirestore.js:1440-1441`) consulta por `username` (nombre repetible; `useAuth.js:310-312` ya
   documenta que no debe usarse).

**Reproducción (comandos ejecutados por el arquitecto, código actual):**

- `env -C app npx vitest run tests/unit/sesionesPorFeria.test.js tests/unit/sesionColaborativaFeria.test.js
  tests/unit/gestionPuestosSesionesFeria.test.js` (tests de las Tareas 1-3 copiados temporalmente) → **14 rojos**,
  por la razón correcta: `expected [ { id: 's-otra', … } ] to deeply equal []` (la sesión de la feria f2 con `a_12`
  bloquea en f1), `expected '<div …' not to contain 'en atención por Operador Remoto'` (el panel de f1 marca el puesto
  tomado en f2), listener sin `where` (`expected [] to deeply equal [['feriaId','==','f1']]`), funciones puras
  inexistentes. El test «el puesto tomado en ESTA feria sí se marca» pasa (es guarda de no regresión).
- `env -C app flock /home/cesar/ai-worktrees/.emu.lock npm run test:reglas -- tests/reglas/userSessionsFeria.rules.test.js`
  (test de la Tarea 4) → **7 rojos / 1 verde**: `Expected request to fail, but it succeeded` (colección completa,
  feria ajena, otro municipio, sesión sin `feriaId`) y `PERMISSION_DENIED` al crear con `feriaId` (el `hasOnly`
  actual no lo admite).

**Verde comprobado** con la implementación de este plan aplicada temporalmente (y revertida; `git status` limpio):
unitarios de las Tareas 1-3 + `useCollaborativeSession`, `sesionColaborativa`, `gestionPuestosRender`,
`gestionPuestosPagehide`, `gestionEnlaceVolver`, `bloqueoPuestosUI`, `gestionPuestosPublicaSector` → **10 archivos,
56 tests verdes**; reglas `userSessionsFeria` + `userSessions` + `firestore.rules.test.js` → **3 archivos, 65 tests
verdes**. En particular quedó comprobado en el emulador que la regla de `list` con
`leeFeriaExistente(resource.data.feriaId)` (un `get()` cuya ruta sale de `resource.data`) se evalúa bien contra una
consulta `where('feriaId','==',X)`, y que la consulta por `uid` propio pasa por la otra rama del `||`.

**Tope de expresiones (`mutacionesPresupuesto`):** no aplica. `tests/reglas/mutacionesPresupuesto.rules.test.js`,
`grillaPresupuesto`, `equivalenciaPresupuesto` y `coherenciaPresupuesto` miden los caminos de escritura de
`ferias/{id}/…` (venta, modificación, cancelación, comprador). `user_sessions` es una colección raíz que se escribe
con `setDoc`/`deleteDoc` sueltos (nunca dentro del `writeBatch`/transacción de la venta: `grep -n user_sessions
app/src` solo muestra esas llamadas), así que su regla es una evaluación aparte con presupuesto propio. Accesos por
evaluación: `usuarios/{uid}` + `ferias/{feriaId}` (`exists`+`get` del mismo doc) = 2 documentos ≪ 10. No se tocan
`leeFeria`, `operaFeria`, `mismoMunicipio` ni ningún predicado del camino de la venta: se REUSA
`leeFeriaExistente` (`app/firestore.rules:211-218`, null-safe, rol + feria asignada al vendedor + municipio de la
feria vía `mismoMunicipioParaLeer`).

**Tests preexistentes que fijan el comportamiento que cambia** (barrido con grep de `user_sessions`,
`useCollaborativeSession`, `selectedPuestos`, `activeSessions` y de los tests con `readFileSync`):

| Test | Por qué cambia | Cambio exacto | Tarea |
|---|---|---|---|
| `app/tests/unit/useCollaborativeSession.test.js:74-82` (fixture `sesion`) | Sin `feriaId` la sesión ya no cuenta: «otra sesión de hace 10 s sí bloquea» y «dos operadores distintos sí se bloquean» pasan a rojo (comprobado) | Añadir `feriaId: "f1",` después de `uid: "u2",` en el fixture (el `montar` de `:96` ya pasa `"f1"` como 3er argumento) | 2 |
| `app/tests/reglas/userSessions.rules.test.js:15,29-36,39-41` | Lee la colección completa y siembra/escribe sesiones sin feria | Importar `query, where`; añadir `feriaId: "f1",` al fixture `sesion`; el primer `it` pasa a «…en su feria» con `getDocs(query(collection(…), where("feriaId", "==", "f1")))`. Los `assertFails` de lectura completa de la cuenta inactiva y anónima (`:74`, `:84`) se quedan igual (siguen fallando) | 4 |
| `app/tests/reglas/firestore.rules.test.js:279-290` | Crea sesiones sin feria y lee la colección completa | Añadir `feriaId: "f1",` a los dos `setDoc` y cambiar `getDocs(collection(db("vend"), "user_sessions"))` por `getDocs(query(collection(db("vend"), "user_sessions"), where("feriaId", "==", "f1")))` (`query`/`where` ya están importados en `:8`) | 4 |
| `app/tests/reglas/firestore.rules.test.js:142` | `assertFails` de cuenta inactiva | Ninguno (sigue fallando) | — |
| 69 tests de `GestionPuestos` que mockean `useCollaborativeSession` (`vi.fn()` o `mockReturnValue({ activeSessions: [], … })`) | Ninguno afirma los argumentos del hook ni pasa sesiones | Ninguno | — |
| Tests con `readFileSync` sobre `src/` | Ninguno busca `user_sessions`, `useCollaborativeSession(` ni `sesionColaborativa` con regex (grep hecho) | Ninguno | — |

`src/lib/sesionColaborativa.js` NO está en `ENTRADAS` de `app/functions/scripts/copiarCompartido.mjs:12`: no es
código compartido con funciones.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: es un filtro por clave compuesta (feria + puesto) que se resuelve
con dos funciones puras en el módulo que ya decide la presencia (`src/lib/sesionColaborativa.js`, junto a
`sesionBloquea`/`sesionExpirada`) y una consulta con `where`. Un Strategy o un Specification sobre un único criterio
sería abstracción especulativa. Sí se corrige un *smell*: **Duplicate Code** — los dos `useMemo` de
`GestionPuestos.jsx:3753-3771` son el mismo bucle con otro campo; se extraen a `puestosTomadosPorOtros(sesiones,
feriaId, campo)` (Extract Function), probada en aislamiento.

## Transición (reglas y hosting se publican juntos)

`.github/workflows/ci-cd.yml:762` publica `--only hosting,firestore:rules` en un mismo comando. No hace falta una
transición en dos fases, por esto:

- **Bundle nuevo + reglas nuevas**: caso objetivo.
- **Pestaña abierta con el bundle viejo tras publicar** (hasta que recarga): su `create` sin `feriaId` se niega y su
  `onSnapshot` de la colección completa recibe `permission-denied` (sin callback de error: el SDK lo corta y la lista
  se queda con el último valor). Efecto: esa pestaña deja de publicar su presencia y puede seguir mostrando como
  «en atención» lo último que vio hasta recargar. **La venta no se afecta** (transacción + reserva). Basta pedir a
  los operadores que recarguen; publicar fuera del horario de venta.
- **Bundle nuevo con reglas viejas** (segundos, durante el despliegue): el `create` con `feriaId` se niega por el
  `hasOnly` viejo → sin presencia hasta el siguiente latido/selección con reglas nuevas (`updateMySession` reescribe
  el documento completo con `merge`). Inofensivo.
- **Documentos viejos sin `feriaId`**: nadie más que su dueño los lee (no bloquean a nadie, no exponen nombres). Se
  borran solos: la limpieza inicial del hook (ahora por `uid`, Tarea 2) borra las sesiones propias inactivas > 30 s al
  abrir el panel, y `signOut` (`useAuth.js:315`) borra todas las propias por `uid`. Las de cuentas que no vuelvan
  quedan como residuo sin lectores; una purga única con Admin SDK es opcional (decisión de César, fuera de alcance).
- Una transición en dos fases (primero reglas que acepten `feriaId` opcional, después estrictas) costaría dos
  publicaciones para evitar solo la degradación de presencia en pestañas viejas: no compensa.

## Tarea 1 — Funciones puras: sesión de la feria y puestos tomados por otros

Constructor: haiku

**Archivos a tocar:** `app/src/lib/sesionColaborativa.js` (agregar al final, sin cambiar lo existente) y
`app/tests/unit/sesionColaborativaFeria.test.js` (nuevo).

**Test de aceptación (nuevo, completo):** `app/tests/unit/sesionColaborativaFeria.test.js`

```js
// app/tests/unit/sesionColaborativaFeria.test.js
// sesiones-feria (2026-11-27): qué puestos tienen tomados OTROS operadores, por feria.
//
// Los ids de puesto se repiten entre ferias (`a_12` existe en todas las que tienen sector «A»): el mapa que
// pinta «en atención por …» se arma SOLO con las sesiones de la feria abierta. Una sesión de otra feria o
// sin `feriaId` (anterior a este cambio) no aporta puestos.
import { describe, it, expect } from "vitest";
import { sesionDeLaFeria, puestosTomadosPorOtros } from "../../src/lib/sesionColaborativa.js";

const s = (extra) => ({ username: "Otro", color: "#EF4444", selectedPuestos: [], puestosInDrawer: [], ...extra });

describe("sesionDeLaFeria", () => {
  it("compara la feria de la sesión con la abierta", () => {
    expect(sesionDeLaFeria(s({ feriaId: "f1" }), "f1")).toBe(true);
    expect(sesionDeLaFeria(s({ feriaId: "f2" }), "f1")).toBe(false);
  });

  it("una sesión sin feria, o sin feria abierta, no es de ninguna", () => {
    expect(sesionDeLaFeria(s({}), "f1")).toBe(false);
    expect(sesionDeLaFeria(s({ feriaId: "" }), "")).toBe(false);
    expect(sesionDeLaFeria(s({ feriaId: "f1" }), undefined)).toBe(false);
    expect(sesionDeLaFeria(null, "f1")).toBe(false);
  });
});

describe("puestosTomadosPorOtros", () => {
  it("el mismo id de puesto en otra feria no aparece", () => {
    const sesiones = [
      s({ feriaId: "f2", username: "De otra feria", selectedPuestos: ["a_12"] }),
      s({ feriaId: "f1", username: "De esta feria", selectedPuestos: ["a_13"] }),
      s({ username: "Antigua", selectedPuestos: ["a_14"] }),
    ];

    const mapa = puestosTomadosPorOtros(sesiones, "f1", "selectedPuestos");

    expect([...mapa.keys()]).toEqual(["a_13"]);
    expect(mapa.get("a_13")).toEqual({ username: "De esta feria", color: "#EF4444" });
  });

  it("arma el mapa del cajón con `puestosInDrawer`", () => {
    const mapa = puestosTomadosPorOtros([s({ feriaId: "f1", puestosInDrawer: ["b_1"] })], "f1", "puestosInDrawer");

    expect([...mapa.keys()]).toEqual(["b_1"]);
  });

  it("tolera sesiones sin listas", () => {
    expect(puestosTomadosPorOtros([{ feriaId: "f1" }], "f1", "selectedPuestos").size).toBe(0);
    expect(puestosTomadosPorOtros(undefined, "f1", "selectedPuestos").size).toBe(0);
  });
});
```

**Implementación (exacta, agregar al final de `app/src/lib/sesionColaborativa.js`):**

```js
/**
 * ¿La sesión es de la feria abierta?
 *
 * Los ids de puesto (`<prefijo>_<numero>`) se repiten entre ferias: una sesión solo cuenta en la feria que
 * declara. Una sesión sin `feriaId` (anterior a sesiones-feria) o sin feria abierta no es de ninguna.
 */
export function sesionDeLaFeria(sesion, feriaId) {
  if (!sesion || typeof feriaId !== "string" || feriaId === "") return false;
  return sesion.feriaId === feriaId;
}

/**
 * Puestos que OTROS operadores tienen tomados en la feria abierta: `Map<puestoId, {username, color}>`.
 *
 * `campo`: `"selectedPuestos"` (seleccionados) o `"puestosInDrawer"` (en el cajón de venta).
 */
export function puestosTomadosPorOtros(sesiones, feriaId, campo) {
  const mapa = new Map();
  for (const sesion of sesiones ?? []) {
    if (!sesionDeLaFeria(sesion, feriaId)) continue;
    for (const puestoId of sesion[campo] ?? []) {
      mapa.set(puestoId, { username: sesion.username, color: sesion.color });
    }
  }
  return mapa;
}
```

Actualizar además el comentario de cabecera del módulo (párrafo «OJO: …»): las reglas ya no dejan leer la colección
completa; la sesión declara `feriaId` y solo cuenta en esa feria. El `uid` sigue sin ser autorización.

**Verificación:**

```
env -C app npx vitest run tests/unit/sesionColaborativaFeria.test.js tests/unit/sesionColaborativa.test.js
```

Rojo esperado antes de implementar: `TypeError: sesionDeLaFeria is not a function` (5 tests). Verde: 2 archivos.

## Tarea 2 — `useCollaborativeSession(username, uid, feriaId)`: sesión con feria y listener acotado

Constructor: sonnet

**Archivos a tocar:** `app/src/hooks/useFirestore.js` (solo `useCollaborativeSession`, su import de
`sesionColaborativa.js` y el comentario de cabecera `:55-61` que describe el hook),
`app/tests/unit/sesionesPorFeria.test.js` (nuevo), `app/tests/unit/useCollaborativeSession.test.js` (fixture).

Requisitos (todos cubiertos por el test):
- Tercer parámetro `feriaId`. Sin feria (falsy): no registra sesión, no hay latido, `updateMySession` no escribe, no
  hay listener y `activeSessions` es `[]`.
- Registro, `updateMySession` y latido escriben `feriaId`.
- Listener: `onSnapshot(query(collection(db, "user_sessions"), where("feriaId", "==", feriaId)), …)`, deps
  `[sessionId, uid, feriaId]`; cada sesión armada lleva `feriaId` (string o `null`) y se descarta con
  `!sesionDeLaFeria(sesion, feriaId)` antes de evaluar expiración/bloqueo (defensa en profundidad: tampoco se borran
  sesiones de otra feria).
- Registro con deps `[sessionId, username, uid, myColor, feriaId]` (al cambiar de feria el `setDoc` sin merge reescribe
  el documento con la nueva; la regla de la Tarea 4 exige que también sea legible).
- Limpieza inicial: `where("uid", "==", uid || auth.currentUser?.uid)` (no `username`); sin uid no consulta.
- `clearAllUserSessions` y el borrado en `pagehide`/desmontaje no cambian.

**Test de aceptación (nuevo, completo):** `app/tests/unit/sesionesPorFeria.test.js`

```js
// @vitest-environment jsdom
// app/tests/unit/sesionesPorFeria.test.js
// sesiones-feria (2026-11-27): la presencia de operadores es de UNA feria.
//
// Los ids de puesto (`<prefijo>_<numero>`, `grillaPuestos.js`) se repiten entre ferias. El hook escuchaba la
// colección `user_sessions` COMPLETA y la sesión no llevaba feria: quien seleccionaba `a_12` en una feria lo
// mostraba «OCUPADO» en otra, y cada operador veía los nombres de los de cualquier municipio. Ahora la sesión
// lleva `feriaId`, el listener consulta solo la feria abierta y una sesión de otra feria (o antigua, sin
// `feriaId`) no bloquea.
import { describe, it, expect, vi, beforeEach, afterEach } from "vitest";
import * as React from "react";
import { renderHook, act, cleanup } from "@testing-library/react";

globalThis.React = React;

class TimestampMock {
  constructor(ms) {
    this.ms = ms;
  }
  toDate() {
    return new Date(this.ms);
  }
  toMillis() {
    return this.ms;
  }
}

const estado = vi.hoisted(() => ({ oyentes: [], escritos: [], consultas: [] }));

vi.mock("firebase/firestore", () => ({
  collection: (...args) => ({ tipo: "collection", args }),
  query: (...args) => ({ tipo: "query", args }),
  where: (...args) => ({ tipo: "where", args }),
  getDoc: async () => ({ exists: () => false }),
  getDocs: async (...args) => {
    estado.consultas.push(args);
    return { docs: [] };
  },
  onSnapshot: (ref, alCambiar) => {
    estado.oyentes.push({ ref, alCambiar });
    return () => {};
  },
  doc: (...args) => ({ tipo: "doc", args }),
  setDoc: async (ref, datos, opciones) => {
    estado.escritos.push({ ref, datos, opciones });
  },
  deleteDoc: async () => {},
  addDoc: async () => ({}),
  limit: () => ({}),
  orderBy: () => ({}),
  Timestamp: TimestampMock,
  serverTimestamp: () => 0,
  runTransaction: async () => {},
  deleteField: () => ({}),
  writeBatch: () => ({}),
}));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: { currentUser: { uid: "u1" } } }));

const { useCollaborativeSession } = await import("../../src/hooks/useFirestore.js");

const sesion = (extra = {}) => ({
  username: "Otro Operador",
  uid: "u2",
  feriaId: "f1",
  selectedPuestos: ["a_12"],
  puestosInDrawer: [],
  lastActivity: new TimestampMock(Date.now() - 10 * 1000),
  color: "#3B82F6",
  ...extra,
});

const emitir = async (documentos) => {
  await act(async () => {
    const instantanea = {
      forEach: (fn) => documentos.forEach(({ id, datos }) => fn({ id, data: () => datos })),
    };
    for (const { alCambiar } of estado.oyentes) alCambiar(instantanea);
  });
};

const filtrosDe = (ref) =>
  ref?.tipo === "query" ? ref.args.filter((a) => a?.tipo === "where").map((a) => a.args) : [];

beforeEach(() => {
  estado.oyentes.length = 0;
  estado.escritos.length = 0;
  estado.consultas.length = 0;
});
afterEach(() => {
  cleanup();
  vi.useRealTimers();
});

describe("useCollaborativeSession: la presencia es de una feria", () => {
  it("el listener consulta solo las sesiones de la feria abierta, no la colección completa", () => {
    renderHook(() => useCollaborativeSession("Ana", "u1", "f1"));

    expect(estado.oyentes.length).toBe(1);
    expect(filtrosDe(estado.oyentes[0].ref)).toEqual([["feriaId", "==", "f1"]]);
  });

  it("una sesión de OTRA feria con el mismo id de puesto no bloquea", async () => {
    const { result } = renderHook(() => useCollaborativeSession("Ana", "u1", "f1"));
    await emitir([{ id: "s-otra", datos: sesion({ feriaId: "f2" }) }]);

    expect(result.current.activeSessions).toEqual([]);
  });

  it("una sesión antigua sin feriaId no bloquea", async () => {
    const { result } = renderHook(() => useCollaborativeSession("Ana", "u1", "f1"));
    const { feriaId: _sinFeria, ...antigua } = sesion();
    await emitir([{ id: "s-vieja", datos: antigua }]);

    expect(result.current.activeSessions).toEqual([]);
  });

  it("una sesión de la MISMA feria sí bloquea y lleva su feria", async () => {
    const { result } = renderHook(() => useCollaborativeSession("Ana", "u1", "f1"));
    await emitir([{ id: "s1", datos: sesion() }]);

    expect(result.current.activeSessions.map((s) => [s.id, s.feriaId])).toEqual([["s1", "f1"]]);
  });

  it("el documento propio lleva la feria al registrarse, al seleccionar y en el latido", async () => {
    vi.useFakeTimers();
    const { result } = renderHook(() => useCollaborativeSession("Ana", "u1", "f1"));
    await act(async () => {
      await result.current.updateMySession(["a_12"], []);
    });
    await act(async () => {
      vi.advanceTimersByTime(30000);
    });

    const aSesiones = estado.escritos.filter((e) => e.ref?.args?.[1] === "user_sessions");
    expect(aSesiones.length).toBeGreaterThanOrEqual(3);
    expect(aSesiones.every((e) => e.datos.feriaId === "f1")).toBe(true);
  });

  it("sin feria no registra sesión ni escucha a nadie", () => {
    const { result } = renderHook(() => useCollaborativeSession("Ana", "u1", undefined));

    expect(estado.oyentes).toEqual([]);
    expect(estado.escritos.filter((e) => e.ref?.args?.[1] === "user_sessions")).toEqual([]);
    expect(result.current.activeSessions).toEqual([]);
  });

  it("al cambiar de feria el listener pasa a la nueva", () => {
    const { rerender } = renderHook(({ feria }) => useCollaborativeSession("Ana", "u1", feria), {
      initialProps: { feria: "f1" },
    });
    rerender({ feria: "f2" });

    expect(filtrosDe(estado.oyentes.at(-1).ref)).toEqual([["feriaId", "==", "f2"]]);
  });

  it("la limpieza inicial busca las sesiones propias por uid, no por nombre", async () => {
    vi.useFakeTimers();
    renderHook(() => useCollaborativeSession("Ana", "u1", "f1"));
    await act(async () => {
      vi.advanceTimersByTime(1000);
    });

    const filtros = estado.consultas.flatMap(([consulta]) => filtrosDe(consulta));
    expect(filtros).toContainEqual(["uid", "==", "u1"]);
    expect(filtros.some(([campo]) => campo === "username")).toBe(false);
  });
});
```

**Test preexistente a cambiar:** `app/tests/unit/useCollaborativeSession.test.js` — en el fixture `sesion` (`:74-82`)
añadir `feriaId: "f1",` tras `uid: "u2",`. Sin ese cambio, con la implementación nueva, «otra sesión de hace 10 s sí
bloquea» y «dos operadores distintos sí se bloquean» fallan (comprobado). No cambiar nada más de ese archivo.

**Implementación de referencia (la que dejó todo en verde; aplicarla tal cual):**

```diff
diff --git a/app/src/hooks/useFirestore.js b/app/src/hooks/useFirestore.js
index 64d2da39..efd7a67b 100644
--- a/app/src/hooks/useFirestore.js
+++ b/app/src/hooks/useFirestore.js
@@ -112,7 +112,7 @@ import { cambioDeTarifa, tarifaDe } from "../lib/tarifas.js";
 import { armarAccionVenta, mensajeErrorPago, accionNegadaPorSinCobro, MENSAJE_ACCION_SIN_COBRO, MENSAJE_PAGO_SIN_COBRO } from "../lib/accionesVenta.js";
 import { esSinCobro } from "../lib/precioVenta.js";
 import { compradorCorregido, idComprador, separarComprador } from "../lib/comprador.js";
-import { milisDeActividad, sesionBloquea, sesionExpirada } from "../lib/sesionColaborativa.js";
+import { milisDeActividad, sesionBloquea, sesionExpirada, sesionDeLaFeria } from "../lib/sesionColaborativa.js";
 import { nombreUsuarioSeguro } from "../lib/nombreUsuario.js";
 import { sinAutorizador } from "../lib/autorizacionHistorial.js";
 
@@ -1422,23 +1422,28 @@ const generarSessionId = () => `session_${Date.now()}_${Math.random().toString(3
  * Presencia de otros operadores en la grilla.
  *
  * `username`: nombre que se muestra · `uid`: quién es (para que las sesiones
- * del mismo operador no se bloqueen entre sí).
+ * del mismo operador no se bloqueen entre sí) · `feriaId`: la feria abierta
+ * (sesiones-feria): la sesión la declara y el listener consulta solo esa feria.
+ * Sin feria no se registra sesión ni se escucha a nadie.
  *
  * Este hook NO suelta reservas: las suelta el panel que tomó los puestos
  * (`GestionPuestos`), con los ids que esa pestaña tiene tomados, sin leer
  * nada antes de borrar.
  */
-export function useCollaborativeSession(username, uid) {
+export function useCollaborativeSession(username, uid, feriaId) {
   const [sessionId] = useState(() => generarSessionId());
   const [activeSessions, setActiveSessions] = useState([]);
   const [myColor] = useState(() => COLORES_SESION[Math.floor(Math.random() * COLORES_SESION.length)]);
 
-  // Limpieza inicial (1 s después de montar): borra sesiones viejas del mismo usuario inactivas > 30 s
+  // Limpieza inicial (1 s después de montar): borra sesiones viejas de la MISMA cuenta inactivas > 30 s.
+  // Por `uid`, no por `username` (puede repetirse): la regla deja listar las sesiones propias por `uid`.
   useEffect(() => {
     const timeoutLimpieza = setTimeout(async () => {
+      const propio = uid || auth.currentUser?.uid;
+      if (!propio) return;
       try {
         const sesionesRef = collection(db, "user_sessions");
-        const consultaUsuario = query(sesionesRef, where("username", "==", username));
+        const consultaUsuario = query(sesionesRef, where("uid", "==", propio));
         const snapshot = await getDocs(consultaUsuario);
         const ahora = new Date();
         const umbralInactividadMs = 30 * 1000;
@@ -1459,6 +1464,7 @@ export function useCollaborativeSession(username, uid) {
   }, []);
 
   const updateMySession = async (selectedPuestos, puestosInDrawer = []) => {
+    if (!feriaId) return;
     try {
       const sesionRef = doc(db, "user_sessions", sessionId);
       await setDoc(
@@ -1467,6 +1473,7 @@ export function useCollaborativeSession(username, uid) {
           uid: auth.currentUser?.uid || "",
           username: username,
           uid: uid || null,
+          feriaId: feriaId,
           selectedPuestos: selectedPuestos,
           puestosInDrawer: puestosInDrawer,
           lastActivity: serverTimestamp(),
@@ -1477,9 +1484,14 @@ export function useCollaborativeSession(username, uid) {
     } catch {}
   };
 
-  // Listener global de sesiones: arma la lista de sesiones ajenas y borra las inactivas > 600 s
+  // Listener de las sesiones de ESTA feria: arma la lista de sesiones ajenas y borra las inactivas > 600 s.
+  // La regla niega la colección completa: la consulta va filtrada por `feriaId`.
   useEffect(() => {
-    const sesionesRef = collection(db, "user_sessions");
+    if (!feriaId) {
+      setActiveSessions([]);
+      return undefined;
+    }
+    const sesionesRef = query(collection(db, "user_sessions"), where("feriaId", "==", feriaId));
     const unsubscribe = onSnapshot(sesionesRef, async (snapshot) => {
       const sesiones = [];
       const ahora = Date.now();
@@ -1492,11 +1504,14 @@ export function useCollaborativeSession(username, uid) {
           id: docSesion.id,
           username: datos.username || "Usuario",
           uid: datos.uid || null,
+          feriaId: typeof datos.feriaId === "string" ? datos.feriaId : null,
           selectedPuestos: datos.selectedPuestos || [],
           puestosInDrawer: datos.puestosInDrawer || [],
           lastActivity: milis === null ? null : new Date(milis),
           color: datos.color || COLORES_SESION[0],
         };
+        // Defensa en profundidad: aunque la consulta ya filtra, una sesión de otra feria (o sin feria) no cuenta.
+        if (!sesionDeLaFeria(sesion, feriaId)) return;
         // El documento viejo se borra a los 10 minutos...
         if (sesionExpirada(sesion, { ahora })) {
           expiradas.push(docSesion.id);
@@ -1519,15 +1534,17 @@ export function useCollaborativeSession(username, uid) {
     return () => {
       unsubscribe();
     };
-  }, [sessionId, uid]);
+  }, [sessionId, uid, feriaId]);
 
   // Registro de la sesión propia (setDoc sin merge: resetea selección)
   useEffect(() => {
+    if (!feriaId) return;
     const sesionRef = doc(db, "user_sessions", sessionId);
     setDoc(sesionRef, {
       uid: auth.currentUser?.uid || "",
       username: username,
       uid: uid || null,
+      feriaId: feriaId,
       lastActivity: serverTimestamp(),
       color: myColor,
       selectedPuestos: [],
@@ -1535,7 +1552,7 @@ export function useCollaborativeSession(username, uid) {
     })
       .then(() => {})
       .catch((error) => {});
-  }, [sessionId, username, uid, myColor]);
+  }, [sessionId, username, uid, myColor, feriaId]);
 
   // Al desmontar: borra la sesión propia
   useEffect(
@@ -1566,12 +1583,17 @@ export function useCollaborativeSession(username, uid) {
 
   // Heartbeat cada 30 s
   useEffect(() => {
+    if (!feriaId) return undefined;
     const intervalo = setInterval(() => {
       const sesionRef = doc(db, "user_sessions", sessionId);
-      setDoc(sesionRef, { uid: uid || auth.currentUser?.uid || "", lastActivity: serverTimestamp() }, { merge: true }).catch(() => {});
+      setDoc(
+        sesionRef,
+        { uid: uid || auth.currentUser?.uid || "", feriaId: feriaId, lastActivity: serverTimestamp() },
+        { merge: true },
+      ).catch(() => {});
     }, 30000);
     return () => clearInterval(intervalo);
-  }, [sessionId, uid]);
+  }, [sessionId, uid, feriaId]);
 
   return {
     sessionId: sessionId,
```

**Verificación:**

```
env -C app npx vitest run tests/unit/sesionesPorFeria.test.js tests/unit/useCollaborativeSession.test.js tests/unit/sesionColaborativaFeria.test.js
```

Rojo esperado antes de implementar: 8 de 8 en `sesionesPorFeria` (listener sin `where`, sesión de f2 bloquea, sin
`feriaId` en lo escrito, limpieza por `username`).

## Tarea 3 — `GestionPuestos`: pasa la feria y arma los mapas por feria

Constructor: haiku

**Archivos a tocar:** `app/src/components/GestionPuestos.jsx` y `app/tests/unit/gestionPuestosSesionesFeria.test.js`
(nuevo).

- Importar `{ puestosTomadosPorOtros, sesionDeLaFeria }` de `../lib/sesionColaborativa.js`.
- `:2111`: `useCollaborativeSession(username, user?.uid, currentFeriaId)` (`currentFeriaId` está declarado en `:2106`).
- `:3753-3771`: los dos `useMemo` pasan a `puestosTomadosPorOtros(activeSessions, currentFeriaId, "selectedPuestos")` /
  `"puestosInDrawer"`, deps `[activeSessions, currentFeriaId]`.
- `resumenUsuariosActivos` (`:3773-3791`): iterar solo `activeSessions.filter((s) => sesionDeLaFeria(s, currentFeriaId))`,
  deps `[activeSessions, currentFeriaId]`.
- `:1613` (`bloqueadoPorOtro`) NO cambia: recibe mapas ya filtrados por feria.

**Test de aceptación (nuevo, completo):** `app/tests/unit/gestionPuestosSesionesFeria.test.js`

```js
// @vitest-environment jsdom
// app/tests/unit/gestionPuestosSesionesFeria.test.js
// sesiones-feria (2026-11-27): el panel de puestos solo marca «en atención por …» los puestos que otro operador
// tiene tomados EN ESTA FERIA. Antes el mapa se armaba solo por id de puesto, y los ids se repiten entre ferias.
import { describe, it, expect, vi, beforeEach } from "vitest";
import * as React from "react";
import { htmlPanelCargado } from "../helpers/panelCargado.js";

globalThis.React = React;
globalThis.IS_REACT_ACT_ENVIRONMENT = true;

const useAuthMock = vi.fn();
const usePuestosMock = vi.fn();
const useCupoDiarioMock = vi.fn();
const useReservasMock = vi.fn();
const useCollaborativeSessionMock = vi.fn();

vi.mock("../../src/hooks/useAuth.js", () => ({ useAuth: () => useAuthMock() }));
vi.mock("../../src/hooks/useFirestore.js", () => ({
  useCollaborativeSession: (...args) => useCollaborativeSessionMock(...args),
  usePuestos: (...args) => usePuestosMock(...args),
  useCupoDiario: (...args) => useCupoDiarioMock(...args),
  useReservas: (...args) => useReservasMock(...args),
  useCompradores: () => ({}),
  leerComprador: async () => null,
  agregarNuevoPuesto: vi.fn(),
  eliminarPuestoExtra: vi.fn(),
  updatePuesto: vi.fn(),
  registrarHistorial: vi.fn(),
  liberarPuesto: vi.fn(),
  registrarVentasConCupo: vi.fn(),
  abrirJornadaDelDia: vi.fn(),
  reservarPuestos: vi.fn(),
  liberarReservas: vi.fn(),
}));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: { currentUser: null } }));
vi.mock("firebase/firestore", async (original) => ({
  ...(await original()),
  doc: () => ({}), collection: () => ({}), query: () => ({}), where: () => ({}),
  onSnapshot: () => () => {},
  getDocs: async () => ({ forEach: () => {}, docs: [], empty: true }),
  getDoc: async () => ({ exists: () => true, id: "f1", data: () => ({}) }),
}));
const { default: GestionPuestos } = await import("../../src/components/GestionPuestos.jsx");

const PUESTO = { id: "molino_1", numero: 1, sector: "Sector Molino", fila: 1, columna: 1, estado: "disponible" };
const sesionDe = (feriaId) => ({
  id: `s-${feriaId}`,
  username: "Operador Remoto",
  uid: "u9",
  feriaId,
  selectedPuestos: ["molino_1"],
  puestosInDrawer: [],
  lastActivity: new Date(),
  color: "#EF4444",
});

beforeEach(() => {
  useAuthMock.mockReset();
  useCollaborativeSessionMock.mockReset();
  useAuthMock.mockReturnValue({ user: { uid: "u1", email: "a@b.cl" }, nombre: "Ana", rol: "admin", puedeAutorizar: false });
  usePuestosMock.mockReturnValue({ puestos: [PUESTO], loading: false });
  useCupoDiarioMock.mockReturnValue({ fecha: "2026-11-10", vendidos: 0, limite: 200, jornadaAbierta: true });
  useReservasMock.mockReturnValue({});
});

describe("GestionPuestos: presencia por feria", () => {
  it("pasa la feria abierta al hook de presencia", async () => {
    useCollaborativeSessionMock.mockReturnValue({ activeSessions: [], updateMySession: vi.fn() });
    await htmlPanelCargado(React.createElement(GestionPuestos, { feriaId: "f1" }));

    expect(useCollaborativeSessionMock).toHaveBeenCalledWith("Ana", "u1", "f1");
  });

  it("el mismo puesto tomado en OTRA feria no se marca en atención", async () => {
    useCollaborativeSessionMock.mockReturnValue({ activeSessions: [sesionDe("f2")], updateMySession: vi.fn() });
    const html = await htmlPanelCargado(React.createElement(GestionPuestos, { feriaId: "f1" }));

    expect(html).not.toContain("en atención por Operador Remoto");
    expect(html).not.toContain("Operador Remoto");
  });

  it("el puesto tomado en ESTA feria sí se marca en atención", async () => {
    useCollaborativeSessionMock.mockReturnValue({ activeSessions: [sesionDe("f1")], updateMySession: vi.fn() });
    const html = await htmlPanelCargado(React.createElement(GestionPuestos, { feriaId: "f1" }));

    expect(html).toContain("en atención por Operador Remoto");
  });
});
```

**Implementación de referencia:**

```diff
diff --git a/app/src/components/GestionPuestos.jsx b/app/src/components/GestionPuestos.jsx
index 7a7d975c..a6a75722 100644
--- a/app/src/components/GestionPuestos.jsx
+++ b/app/src/components/GestionPuestos.jsx
@@ -77,6 +77,7 @@
 import React, { useState, useEffect, useMemo, useRef, useReducer, useCallback, useId } from "react";
 import { getDoc, doc, setDoc, updateDoc, deleteDoc, serverTimestamp } from "firebase/firestore";
 import { db } from "../lib/firebase.js";
+import { puestosTomadosPorOtros, sesionDeLaFeria } from "../lib/sesionColaborativa.js";
 import { useAuth } from "../hooks/useAuth.js";
 import VoucherModal from "./VoucherModal.jsx";
 import ConfirmModal from "./ConfirmModal.jsx";
@@ -2106,9 +2107,10 @@ const GestionPuestos = ({ feriaId }) => {
   const [currentFeriaId, setCurrentFeriaId] = useState(feriaId || getFeriaIdFromUrl());
 
   // La sesión lleva el `uid` (para que dos pestañas del mismo operador no se
-  // bloqueen entre sí). Las reservas las suelta este panel al cerrar la
+  // bloqueen entre sí) y la feria abierta (sesiones-feria: los ids de puesto se
+  // repiten entre ferias). Las reservas las suelta este panel al cerrar la
   // pestaña, con los puestos que esta pestaña tenía tomados.
-  const { activeSessions, updateMySession } = useCollaborativeSession(username, user?.uid);
+  const { activeSessions, updateMySession } = useCollaborativeSession(username, user?.uid, currentFeriaId);
 
   useEffect(() => {
     if (!feriaId && typeof window !== "undefined") {
@@ -3750,29 +3752,20 @@ Esta acción no se puede deshacer.`,
     }
   };
 
-  const puestosSeleccionadosPorOtros = useMemo(() => {
-    const mapa = new Map();
-    activeSessions.forEach((sesion) => {
-      sesion.selectedPuestos.forEach((puestoId) => {
-        mapa.set(puestoId, { username: sesion.username, color: sesion.color });
-      });
-    });
-    return mapa;
-  }, [activeSessions]);
+  // sesiones-feria: solo cuentan las sesiones de ESTA feria (el id de puesto se repite entre ferias).
+  const puestosSeleccionadosPorOtros = useMemo(
+    () => puestosTomadosPorOtros(activeSessions, currentFeriaId, "selectedPuestos"),
+    [activeSessions, currentFeriaId],
+  );
 
-  const puestosEnDrawerPorOtros = useMemo(() => {
-    const mapa = new Map();
-    activeSessions.forEach((sesion) => {
-      sesion.puestosInDrawer.forEach((puestoId) => {
-        mapa.set(puestoId, { username: sesion.username, color: sesion.color });
-      });
-    });
-    return mapa;
-  }, [activeSessions]);
+  const puestosEnDrawerPorOtros = useMemo(
+    () => puestosTomadosPorOtros(activeSessions, currentFeriaId, "puestosInDrawer"),
+    [activeSessions, currentFeriaId],
+  );
 
   const resumenUsuariosActivos = useMemo(() => {
     const mapa = new Map();
-    activeSessions.forEach((sesion) => {
+    activeSessions.filter((sesion) => sesionDeLaFeria(sesion, currentFeriaId)).forEach((sesion) => {
       const existente = mapa.get(sesion.username);
       if (existente) {
         existente.sessionCount++;
@@ -3789,7 +3782,7 @@ Esta acción no se puede deshacer.`,
       }
     });
     return Array.from(mapa.values());
-  }, [activeSessions]);
+  }, [activeSessions, currentFeriaId]);
 
   const puestosFiltrados = useMemo(
     () =>
```

**Verificación:**

```
env -C app npx vitest run tests/unit/gestionPuestosSesionesFeria.test.js tests/unit/gestionPuestosRender.test.js tests/unit/gestionPuestosPagehide.test.js tests/unit/gestionEnlaceVolver.test.js tests/unit/bloqueoPuestosUI.test.js tests/unit/gestionPuestosPublicaSector.test.js
```

Rojo esperado antes de implementar: «pasa la feria abierta al hook» y «el mismo puesto tomado en OTRA feria no se
marca» (el panel muestra `en atención por Operador Remoto`).

## Tarea 4 — Regla de `user_sessions`: `feriaId` obligatorio y lectura acotada por feria

Constructor: sonnet

**Archivos a tocar:** `app/firestore.rules` (solo el bloque `match /user_sessions/{sessionId}` y su comentario,
`:2015-2034`), `app/tests/reglas/userSessionsFeria.rules.test.js` (nuevo), `app/tests/reglas/userSessions.rules.test.js`
y `app/tests/reglas/firestore.rules.test.js` (cambios exactos en la tabla del Diagnóstico). No tocar ningún otro
predicado de las reglas (`leeFeria`, `operaFeria`, `mismoMunicipio*`): solo se REUSA `leeFeriaExistente`.

**Bloque nuevo (reemplaza `app/firestore.rules:2015-2034` completo, comprobado en el emulador):**

```
    // sesiones-feria (2026-11-27): la presencia es de UNA feria. Antes cualquier cuenta activa leía la
    // colección completa (nombres de operadores de cualquier municipio) y una sesión de otra feria con el
    // mismo id de puesto (`a_12`) lo mostraba «OCUPADO». Ahora:
    // - leer: la sesión propia (limpieza por `uid`) o las de una feria que la cuenta puede leer
    //   (`leeFeriaExistente`: rol, feria asignada al vendedor y municipio de la feria, null-safe). La
    //   consulta tiene que ir filtrada por `feriaId` (o por el `uid` propio): la colección entera se niega;
    // - crear: con `feriaId` obligatorio y legible por quien escribe;
    // - actualizar: el dueño; si cambia la feria, la nueva también tiene que ser legible.
    // Una sesión antigua sin `feriaId` no la ve nadie más que su dueño (no bloquea a nadie) y se borra
    // como antes (dueño, admin/devs o vencida).
    match /user_sessions/{sessionId} {
      function feriaDeSesionLegible(d) {
        return d.get('feriaId', null) is string
          && d.feriaId.matches('^[A-Za-z0-9_-]{1,100}$')
          && leeFeriaExistente(d.feriaId);
      }
      allow read: if activo()
        && (resource.data.get('uid', '') == request.auth.uid || feriaDeSesionLegible(resource.data));
      allow create: if activo()
        && request.resource.data.keys().hasOnly(['uid', 'username', 'selectedPuestos', 'puestosInDrawer', 'lastActivity', 'color', 'feriaId'])
        && request.resource.data.uid == request.auth.uid
        && request.resource.data.username is string
        && request.resource.data.lastActivity is timestamp
        && feriaDeSesionLegible(request.resource.data);
      allow update: if activo()
        && resource.data.uid == request.auth.uid
        && request.resource.data.uid == request.auth.uid
        && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['uid', 'username', 'selectedPuestos', 'puestosInDrawer', 'lastActivity', 'color', 'feriaId'])
        && (!request.resource.data.diff(resource.data).affectedKeys().hasAny(['feriaId'])
          || feriaDeSesionLegible(request.resource.data));
      allow delete: if activo()
        && (resource.data.uid == request.auth.uid
          || esRol(['devs', 'admin'])
          || (resource.data.lastActivity is timestamp && resource.data.lastActivity < request.time - duration.value(10, 'm')));
    }
```

`delete` no cambia. El `read` admite la consulta por `uid` propio (limpieza de `useAuth.signOut`,
`clearAllUserSessions` y la limpieza inicial del hook) y la consulta por `feriaId` legible; la colección completa o
por `username` se niega.

**Test de aceptación (nuevo, completo):** `app/tests/reglas/userSessionsFeria.rules.test.js`

```js
// app/tests/reglas/userSessionsFeria.rules.test.js
// sesiones-feria (2026-11-27): la presencia de operadores (`user_sessions`) es de UNA feria.
//
// Antes cualquier cuenta activa leía la colección completa (nombres de operadores de cualquier
// municipio, Ley 21.719: minimización) y escribía sesiones sin feria. Ahora la sesión lleva `feriaId`
// obligatorio, legible por quien la escribe (rol, feria asignada al vendedor, municipio de la feria), y
// la lectura va acotada a las ferias que la cuenta puede leer o a sus propias sesiones.
import { describe, it, beforeAll, afterAll, beforeEach } from "vitest";
import { assertSucceeds, assertFails } from "@firebase/rules-unit-testing";
import { collection, deleteDoc, doc, getDoc, getDocs, query, setDoc, updateDoc, where, Timestamp } from "firebase/firestore";
import { crearEntorno } from "../helpers/cierre.js";

let e;
beforeAll(async () => {
  e = await crearEntorno("sesiones-feria");
});
beforeEach(async () => {
  await e.limpiar();
  await e.sembrar({
    // Feria de OTRO municipio: el admin sin municipio la lee (compatibilidad), el de Graneros no.
    "ferias/fx": { nombre: "Feria de otra comuna", activa: true, municipioId: "otra-comuna" },
    "usuarios/admin-graneros": {
      uid: "admin-graneros", rol: "admin", nombre: "Admin Graneros", email: "admin-graneros@prueba.invalid",
      activo: true, municipioId: "graneros", feriasAsignadas: [],
    },
  });
});
afterAll(async () => {
  await e?.env.cleanup();
});

const sesion = (uid, feriaId = "f1") => ({
  username: `Nombre ${uid}`,
  uid,
  feriaId,
  selectedPuestos: ["a_12"],
  puestosInDrawer: [],
  color: "#3B82F6",
  lastActivity: Timestamp.now(),
});
const deLaFeria = (db, feriaId) => query(collection(db, "user_sessions"), where("feriaId", "==", feriaId));

describe("user_sessions por feria", () => {
  it("la colección completa ya no se lee", async () => {
    await e.sembrar({ "user_sessions/s1": sesion("otro", "f1") });
    await assertFails(getDocs(collection(e.db("vend"), "user_sessions")));
  });

  it("el vendedor lee las sesiones de su feria asignada, no las de otra", async () => {
    await e.sembrar({ "user_sessions/s1": sesion("otro", "f1"), "user_sessions/s2": sesion("dev", "f2") });
    await assertSucceeds(getDocs(deLaFeria(e.db("vend"), "f1")));
    await assertFails(getDocs(deLaFeria(e.db("vend"), "f2")));
    await assertFails(getDoc(doc(e.db("vend"), "user_sessions", "s2")));
  });

  it("el admin de un municipio no lee las sesiones de la feria de otro municipio", async () => {
    await e.sembrar({ "user_sessions/s1": sesion("dev", "fx") });
    await assertFails(getDocs(deLaFeria(e.db("admin-graneros"), "fx")));
    await assertSucceeds(getDocs(deLaFeria(e.db("dev"), "fx")));
  });

  it("cada cuenta lee SUS sesiones por uid (limpieza al salir), aunque no tengan feria", async () => {
    await e.sembrar({
      "user_sessions/vieja": { username: "Nombre vend", uid: "vend", lastActivity: Timestamp.now() },
      "user_sessions/s1": sesion("vend", "f1"),
    });
    await assertSucceeds(getDocs(query(collection(e.db("vend"), "user_sessions"), where("uid", "==", "vend"))));
    await assertFails(getDocs(query(collection(e.db("vend"), "user_sessions"), where("uid", "==", "otro"))));
    await assertSucceeds(deleteDoc(doc(e.db("vend"), "user_sessions", "vieja")));
  });

  it("una sesión sin feriaId no se crea", async () => {
    const { feriaId: _sinFeria, ...sinFeria } = sesion("vend");
    await assertFails(setDoc(doc(e.db("vend"), "user_sessions", "s1"), sinFeria));
  });

  it("se crea la sesión de una feria legible, no la de una feria ajena, inexistente o mal formada", async () => {
    await assertSucceeds(setDoc(doc(e.db("vend"), "user_sessions", "s1"), sesion("vend", "f1")));
    await assertFails(setDoc(doc(e.db("vend"), "user_sessions", "s2"), sesion("vend", "f2")));
    await assertFails(setDoc(doc(e.db("vend"), "user_sessions", "s3"), sesion("vend", "no-existe")));
    await assertFails(setDoc(doc(e.db("vend"), "user_sessions", "s4"), sesion("vend", "../f1")));
    await assertFails(setDoc(doc(e.db("admin-graneros"), "user_sessions", "s5"), sesion("admin-graneros", "fx")));
  });

  it("el dueño no mueve su sesión a una feria que no puede leer", async () => {
    await e.sembrar({ "user_sessions/s1": sesion("vend", "f1") });
    await assertSucceeds(updateDoc(doc(e.db("vend"), "user_sessions", "s1"), { selectedPuestos: ["a_13"], lastActivity: Timestamp.now() }));
    await assertFails(updateDoc(doc(e.db("vend"), "user_sessions", "s1"), { feriaId: "f2" }));
  });

  it("el admin cambia su sesión de feria a otra que también lee", async () => {
    await e.sembrar({ "user_sessions/s1": sesion("admin", "f1") });
    await assertSucceeds(updateDoc(doc(e.db("admin"), "user_sessions", "s1"), { feriaId: "f2" }));
  });
});
```

**Cambios a los tests preexistentes (referencia exacta, comprobada en verde):**

```diff
diff --git a/app/tests/reglas/firestore.rules.test.js b/app/tests/reglas/firestore.rules.test.js
index 5de7154f..d3902d03 100644
--- a/app/tests/reglas/firestore.rules.test.js
+++ b/app/tests/reglas/firestore.rules.test.js
@@ -278,12 +278,12 @@ describe("historial y sesiones", () => {
   });
   it("user_sessions: el propietario escribe y borra su sesión, otro activo solo lee", async () => {
     await assertSucceeds(setDoc(doc(db("vend"), "user_sessions", "s1"), {
-      uid: "vend", username: "Nombre vend", lastActivity: serverTimestamp(),
+      uid: "vend", username: "Nombre vend", lastActivity: serverTimestamp(), feriaId: "f1",
     }));
     await setDoc(doc(db("admin"), "user_sessions", "admin-session"), {
-      uid: "admin", username: "Nombre admin", lastActivity: serverTimestamp(),
+      uid: "admin", username: "Nombre admin", lastActivity: serverTimestamp(), feriaId: "f1",
     });
-    await assertSucceeds(getDocs(collection(db("vend"), "user_sessions")));
+    await assertSucceeds(getDocs(query(collection(db("vend"), "user_sessions"), where("feriaId", "==", "f1"))));
     await assertFails(updateDoc(doc(db("admin"), "user_sessions", "s1"), { username: "secuestrada" }));
     await assertFails(deleteDoc(doc(db("vend"), "user_sessions", "admin-session")));
     await assertSucceeds(deleteDoc(doc(db("vend"), "user_sessions", "s1")));
diff --git a/app/tests/reglas/userSessions.rules.test.js b/app/tests/reglas/userSessions.rules.test.js
index 5055d971..419608dd 100644
--- a/app/tests/reglas/userSessions.rules.test.js
+++ b/app/tests/reglas/userSessions.rules.test.js
@@ -12,7 +12,7 @@
 // información del cliente, no un permiso.
 import { describe, it, expect, beforeAll, afterAll, beforeEach } from "vitest";
 import { assertSucceeds, assertFails } from "@firebase/rules-unit-testing";
-import { collection, deleteDoc, doc, getDoc, getDocs, setDoc, Timestamp } from "firebase/firestore";
+import { collection, deleteDoc, doc, getDoc, getDocs, query, setDoc, where, Timestamp } from "firebase/firestore";
 import { crearEntorno } from "../helpers/cierre.js";
 
 let e;
@@ -29,6 +29,7 @@ afterAll(async () => {
 const sesion = (uid) => ({
   username: `Nombre ${uid}`,
   uid,
+  feriaId: "f1",
   selectedPuestos: [],
   puestosInDrawer: [],
   color: "#3B82F6",
@@ -36,8 +37,8 @@ const sesion = (uid) => ({
 });
 
 describe("user_sessions", () => {
-  it("una cuenta activa lee las sesiones de los demás", async () => {
-    await assertSucceeds(getDocs(collection(e.db("vend"), "user_sessions")));
+  it("una cuenta activa lee las sesiones de los demás en su feria", async () => {
+    await assertSucceeds(getDocs(query(collection(e.db("vend"), "user_sessions"), where("feriaId", "==", "f1"))));
   });
 
   it("una cuenta activa escribe su sesión", async () => {
```

Actualizar también el comentario de cabecera de `userSessions.rules.test.js` (la lectura ya no es «de cualquier
cuenta activa»: es de la feria legible o de la sesión propia).

**Verificación (con emulador; SOLO estos tres archivos — `relojDeMediodia.mjs` reemplaza `FILTROS` con los argumentos
posteriores a `--`: sin ellos corre la suite completa de reglas):**

```
env -C app flock /home/cesar/ai-worktrees/.emu.lock npm run test:reglas -- tests/reglas/userSessionsFeria.rules.test.js tests/reglas/userSessions.rules.test.js tests/reglas/firestore.rules.test.js
```

Rojo esperado antes de cambiar la regla: 7 de 8 en `userSessionsFeria`. Verde: 3 archivos, 65 tests.

## Verificación final

Archivos afectados: `app/src/lib/sesionColaborativa.js`, `app/src/hooks/useFirestore.js`,
`app/src/components/GestionPuestos.jsx`, `app/firestore.rules`, `app/tests/unit/sesionColaborativaFeria.test.js`,
`app/tests/unit/sesionesPorFeria.test.js`, `app/tests/unit/gestionPuestosSesionesFeria.test.js`,
`app/tests/unit/useCollaborativeSession.test.js`, `app/tests/reglas/userSessionsFeria.rules.test.js`,
`app/tests/reglas/userSessions.rules.test.js`, `app/tests/reglas/firestore.rules.test.js`.

```
env -C app npx vitest run tests/unit/sesionColaborativaFeria.test.js tests/unit/sesionColaborativa.test.js tests/unit/sesionesPorFeria.test.js tests/unit/useCollaborativeSession.test.js tests/unit/gestionPuestosSesionesFeria.test.js tests/unit/gestionPuestosRender.test.js tests/unit/gestionPuestosPagehide.test.js tests/unit/gestionEnlaceVolver.test.js tests/unit/bloqueoPuestosUI.test.js tests/unit/gestionPuestosPublicaSector.test.js
env -C app npm run test:unit
env -C app flock /home/cesar/ai-worktrees/.emu.lock npm run test:reglas -- tests/reglas/userSessionsFeria.rules.test.js tests/reglas/userSessions.rules.test.js tests/reglas/firestore.rules.test.js
env -C app npm run build
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

- `src/lib/sesionColaborativa.js` no es compartido con funciones (`copiarCompartido.mjs:12`): no corre
  `copiarCompartido.mjs --verificar`.
- No se tocan funciones: no corre `test:funciones`.
- Las pruebas de presupuesto de reglas (`mutacionesPresupuesto`, `grillaPresupuesto`, …) no se corren: el bloque
  tocado no está en ningún camino que midan (ver Diagnóstico). Si el revisor lo exige, correr solo
  `-- tests/reglas/mutacionesPresupuesto.rules.test.js` con `flock`.

## Fuera de alcance

- Purga única con Admin SDK de las sesiones antiguas sin `feriaId` (residuo sin lectores; se van borrando por `uid`):
  decisión de César.
- Política TTL de Firestore sobre `user_sessions` (necesitaría un campo de expiración propio; `lastActivity` no sirve).
- Que la regla verifique que `selectedPuestos`/`puestosInDrawer` sean puestos de esa feria o que `username` sea el
  nombre real del usuario (presencia, no autorización).
- El `uid` duplicado en el literal de `setDoc` (`uid: auth.currentUser?.uid`, luego `uid: uid || null`): se conserva.
- `listener` sin callback de error (`onSnapshot` sin manejo de `permission-denied`): se conserva el comportamiento.
- Índices (`firestore.indexes.json`): una igualdad sobre un campo usa el índice automático; no se agregan.
- Push, PR, CI y despliegue.

PLAN_LISTO
