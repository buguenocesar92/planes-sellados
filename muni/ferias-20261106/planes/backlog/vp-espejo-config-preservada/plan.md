# Plan: el panel abre, cierra y edita el formulario público sin borrar ni bloquear la configuración de la API

Base: `origin/main` 91cef5b. Rama `bugfix/claude-espejo-config-20261108` en worktree `/tmp/ai-worktrees/vp-espejo-config`,
PR → `develop`. Commits en español, convencionales, sin atribución a IA. Cada verificación se registra con
`bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-espejo-config-preservada <N|final> [--rojo] '<cmd>'`.
Si el puerto 8385 del emulador está ocupado, ejecutar `node ../scripts/ci/puertosLibres.mjs` desde `app/` en el worktree
(reescribe `firebase.test.json` solo localmente; **no se commitea**).

## Diagnóstico

- `app/firestore.rules:1518-1536` (`espejoPublicoBienFormado`) exige
  `request.resource.data.keys().hasOnly([...10 claves...])` (`:1524`) sobre el documento **resultante**. Se usa para
  create y update (`:1546`).
- La API escribe en el mismo documento `inscripciones_publicas/{id}` la configuración del formulario
  (`ferias-api-graneros: app/Ferias/ConfiguracionFormulario.php:27`, `CLAVES`: `camposOpcionales`, `preguntas`,
  `comunasPermitidas`, `comunasExcluidas`, `abreEn`, `cierraEn`, `maxInscripciones`; además `vinculadoA`/`sinFeria`,
  `FirestoreRest.php:1972-1974`).
- `app/src/components/Inscritos.jsx:363-383` (`cambiarApertura`) hace `setDoc` **sin `merge`** con `espejoDesdeFeria`
  (`:370-373`, `inscritos.js:169`). El resultado solo tiene claves de la lista blanca, así que la regla lo acepta y se
  **borra toda la configuración** (cupo, comunas, preguntas, plazo) al pulsar «Abrir/Cerrar inscripciones».
- `app/src/components/GestionFerias.jsx:833-857` (`actualizarEspejoPublico`) usa `merge: true`. En un espejo
  configurado, el resultado conserva claves de la API → `hasOnly` falla → toast «Feria guardada, pero el formulario
  público no se actualizó».
- `GestionFerias.jsx:1046-1054` (`cambiarActiva`): el lote incluye `set({abierta:false},{merge:true})` del espejo →
  con un espejo configurado se rechaza **el lote entero** y la feria no se puede desactivar.
- `app/src/lib/inscritos.js` forma parte del código copiado a funciones (`reporteVentas.js:13` importa `rutParcial`).
  Al tocarlo hay que regenerar `app/functions/compartido/inscritos.js` (`functions/scripts/copiarCompartido.mjs`;
  lo comprueba `tests/unit/compartidoFunciones.test.js`).
- Las pruebas M-11 vigentes (`app/tests/reglas/inscripciones.rules.test.js:74-94`) deben seguir en verde: el panel no
  puede **agregar** claves fuera de la lista blanca.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita patrón? No: es un arreglo de causa (la regla compara el documento resultante en vez del cambio, y una
  escritura sin `merge`); no hay variación de comportamiento que abstraer.

## Tarea 1: la regla limita lo que el panel cambia, no lo que el documento contiene

Archivos: `app/firestore.rules`; nuevo `app/tests/reglas/espejoConfiguracion.rules.test.js`.

Fragmento exacto. Reemplaza la condición de claves de `espejoPublicoBienFormado`; el resto de la función no cambia:
```
    // Claves que el panel escribe en el espejo. Las demás (configuración del formulario que escribe la API:
    // camposOpcionales, preguntas, comunasPermitidas, comunasExcluidas, abreEn, cierraEn, maxInscripciones,
    // y sinFeria/vinculadoA) el panel no las crea, no las cambia y no las borra.
    function camposEspejoPanel() {
      return ['nombre', 'ubicacion', 'fechaInicio', 'fechaFin', 'rubros', 'tiposProcedencia', 'abierta', 'activa', 'municipioId', 'actualizado'];
    }

    function espejoPublicoBienFormado(feriaId) {
      let d = request.resource.data;
      let feria = datosO(get(rutaFeria(feriaId)), null);
      return feria != null
        && (resource == null
              ? d.keys().hasOnly(camposEspejoPanel())
              : d.diff(resource.data).affectedKeys().hasOnly(camposEspejoPanel()))
        && d.get('nombre', '') is string
        // ... (resto idéntico a :1526-1535)
```

Test completo, escrito primero (`app/tests/reglas/espejoConfiguracion.rules.test.js`):
```js
// app/tests/reglas/espejoConfiguracion.rules.test.js — no modificar sin el arquitecto.
import { readFileSync } from "node:fs";
import { resolve, dirname } from "node:path";
import { fileURLToPath } from "node:url";
import { initializeTestEnvironment, assertSucceeds, assertFails } from "@firebase/rules-unit-testing";
import { doc, getDoc, setDoc, updateDoc, deleteField, serverTimestamp } from "firebase/firestore";
import { beforeAll, afterAll, beforeEach, describe, it, expect } from "vitest";

const [hostEmulador, puertoEmulador] = (process.env.FIRESTORE_EMULATOR_HOST || "127.0.0.1:8385").split(":");
const aqui = dirname(fileURLToPath(import.meta.url));
let env;
const U = {
  dev: { rol: "devs" },
  admin: { rol: "admin", municipioId: "municipio-a" },
  vend: { rol: "vendedor", feriasAsignadas: ["f2"] },
};
const email = (uid) => `${uid}@t.local`;
const db = (uid) => env.authenticatedContext(uid, { email: email(uid) }).firestore();

// Lo que escribe la API (ConfiguracionFormulario::CLAVES) en el espejo de una feria normal.
const CONFIG_API = {
  camposOpcionales: { edad: false, genero: false },
  preguntas: [{ id: "detalle", etiqueta: "¿Qué vende?", tipo: "texto", obligatoria: false, max: 120 }],
  comunasExcluidas: ["06106"],
  abreEn: "2026-11-09T09:00:00-03:00",
  cierraEn: "2026-11-30T18:00:00-03:00",
  maxInscripciones: 300,
};
const PUBLICO = {
  nombre: "F2", ubicacion: "Plaza", fechaInicio: "2026-12-08", fechaFin: "2026-12-08",
  rubros: ["Bazar"], tiposProcedencia: ["Otra Comuna"], activa: true, municipioId: "municipio-a",
};

async function leer(ruta) {
  let datos;
  await env.withSecurityRulesDisabled(async (ctx) => {
    datos = (await getDoc(doc(ctx.firestore(), ruta))).data();
  });
  return datos;
}

beforeAll(async () => {
  env = await initializeTestEnvironment({
    projectId: "demo-venta-puestos-espejo",
    firestore: { rules: readFileSync(resolve(aqui, "../../firestore.rules"), "utf8"), host: hostEmulador, port: Number(puertoEmulador) },
  });
});
afterAll(async () => { await env?.cleanup(); });
beforeEach(async () => {
  await env.clearFirestore();
  await env.withSecurityRulesDisabled(async (ctx) => {
    const s = ctx.firestore();
    for (const [uid, d] of Object.entries(U)) {
      await setDoc(doc(s, "usuarios", uid), { uid, email: email(uid), nombre: uid, activo: true, feriasAsignadas: [], ...d });
    }
    await setDoc(doc(s, "ferias", "f2"), { nombre: "F2", activa: true, municipioId: "municipio-a" });
    await setDoc(doc(s, "ferias", "f3"), { nombre: "F3", activa: true, municipioId: "municipio-a" });
    await setDoc(doc(s, "ferias", "fInactiva"), { nombre: "FI", activa: false, municipioId: "municipio-a" });
    await setDoc(doc(s, "inscripciones_publicas", "f2"), { ...PUBLICO, abierta: false, ...CONFIG_API });
    await setDoc(doc(s, "inscripciones_publicas", "fInactiva"), { ...PUBLICO, nombre: "FI", activa: false, abierta: false, ...CONFIG_API });
  });
});

describe("espejo con configuración de la API", () => {
  it("abrir con merge pasa y conserva toda la configuración", async () => {
    await assertSucceeds(setDoc(doc(db("admin"), "inscripciones_publicas", "f2"),
      { ...PUBLICO, abierta: true, actualizado: serverTimestamp() }, { merge: true }));
    const espejo = await leer("inscripciones_publicas/f2");
    expect(espejo.abierta).toBe(true);
    for (const [clave, valor] of Object.entries(CONFIG_API)) expect(espejo[clave]).toEqual(valor);
  });

  it("cerrar con merge (lo que hace desactivar la feria) pasa y conserva la configuración", async () => {
    await env.withSecurityRulesDisabled(async (ctx) => {
      await updateDoc(doc(ctx.firestore(), "inscripciones_publicas", "f2"), { abierta: true });
    });
    await assertSucceeds(setDoc(doc(db("dev"), "inscripciones_publicas", "f2"), { abierta: false }, { merge: true }));
    const espejo = await leer("inscripciones_publicas/f2");
    expect(espejo.abierta).toBe(false);
    expect(espejo.maxInscripciones).toBe(300);
    expect(espejo.preguntas).toHaveLength(1);
  });

  it("reemplazar el espejo sin merge (borra la configuración) se rechaza", async () => {
    await assertFails(setDoc(doc(db("admin"), "inscripciones_publicas", "f2"),
      { ...PUBLICO, abierta: true, actualizado: serverTimestamp() }));
    expect((await leer("inscripciones_publicas/f2")).maxInscripciones).toBe(300);
  });

  it("el panel no cambia, no agrega y no borra claves de configuración", async () => {
    await assertFails(updateDoc(doc(db("admin"), "inscripciones_publicas", "f2"), { maxInscripciones: 1 }));
    await assertFails(updateDoc(doc(db("admin"), "inscripciones_publicas", "f2"), { preguntas: deleteField() }));
    await assertFails(setDoc(doc(db("admin"), "inscripciones_publicas", "f2"), { comunasExcluidas: [] }, { merge: true }));
    await assertFails(setDoc(doc(db("dev"), "inscripciones_publicas", "f2"), { comunasPermitidas: ["06101"] }, { merge: true }));
    await assertFails(setDoc(doc(db("dev"), "inscripciones_publicas", "f2"), { sinFeria: true }, { merge: true }));
  });

  it("una feria inactiva sigue sin poder abrirse aunque su espejo tenga configuración", async () => {
    await assertFails(setDoc(doc(db("admin"), "inscripciones_publicas", "fInactiva"), { abierta: true }, { merge: true }));
  });

  it("el municipio del espejo sigue atado al de la feria", async () => {
    await assertFails(setDoc(doc(db("dev"), "inscripciones_publicas", "f2"), { municipioId: "municipio-b" }, { merge: true }));
  });

  it("un vendedor no escribe el espejo", async () => {
    await assertFails(setDoc(doc(db("vend"), "inscripciones_publicas", "f2"), { abierta: true }, { merge: true }));
  });
});

describe("crear el espejo sigue con la lista blanca estricta", () => {
  it("el panel crea el espejo solo con los campos públicos", async () => {
    await assertSucceeds(setDoc(doc(db("admin"), "inscripciones_publicas", "f3"),
      { ...PUBLICO, nombre: "F3", abierta: false, actualizado: serverTimestamp() }));
  });
  it("el panel no crea un espejo con configuración", async () => {
    await assertFails(setDoc(doc(db("admin"), "inscripciones_publicas", "f3"),
      { ...PUBLICO, nombre: "F3", abierta: false, maxInscripciones: 5 }));
  });
});
```

Verificación (desde la raíz del repo):
- Rojo antes del cambio de reglas:
  `verificar.sh vp-espejo-config-preservada 1 --rojo 'cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/espejoConfiguracion.rules.test.js --no-file-parallelism"'`
  (fallan «abrir con merge…» y «cerrar con merge…»).
- Verde después:
  `verificar.sh vp-espejo-config-preservada 1 'cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "vitest run tests/reglas/espejoConfiguracion.rules.test.js tests/reglas/inscripciones.rules.test.js tests/reglas/ferias.fechaLlegada.rules.test.js tests/reglas/listadoTenant.rules.test.js --no-file-parallelism"'`
  → `Test Files  4 passed (4)`.

Criterios de aceptación:
- Los 11 tests nuevos pasan. `inscripciones.rules.test.js` (M-11), `ferias.fechaLlegada` y `listadoTenant` siguen en
  verde sin modificarse.
- La función `camposEspejoPanel()` existe con exactamente esas 10 claves.
- `npm run test:reglas` completo no tiene fallos nuevos respecto de `origin/main`.

## Tarea 2: el panel abre y cierra con `merge` y solo con la lista blanca

Archivos: `app/src/lib/inscritos.js`, `app/src/components/Inscritos.jsx`,
`app/functions/compartido/inscritos.js` (regenerado, no a mano); nuevo `app/tests/unit/espejoApertura.test.js`.

Contrato exacto en `inscritos.js` (después de `espejoDesdeFeriaPreservando`):
```js
/** Claves que el panel escribe en el espejo. Igual a `camposEspejoPanel()` de firestore.rules. */
export const CAMPOS_ESPEJO_PANEL = Object.freeze([
  "nombre", "ubicacion", "fechaInicio", "fechaFin", "rubros", "tiposProcedencia",
  "abierta", "activa", "municipioId", "actualizado",
]);

/**
 * Escritura del espejo al abrir o cerrar inscripciones: solo la lista blanca y con `merge`,
 * para no borrar la configuración del formulario que escribe la API.
 * @returns {{ datos: object, opciones: { merge: true } }}
 */
export function escrituraAperturaEspejo(feria, abierta, existente) {
  return { datos: espejoDesdeFeriaPreservando(feria || {}, Boolean(abierta), existente || {}), opciones: { merge: true } };
}
```

En `Inscritos.jsx` `cambiarApertura` (`:369-373`):
```js
const { datos, opciones } = escrituraAperturaEspejo(feria, nuevoValor, espejo);
await setDoc(doc(db, "inscripciones_publicas", feriaId), { ...datos, actualizado: serverTimestamp() }, opciones);
```
Se quita `espejoDesdeFeria` del import si queda sin uso. **No se agrega ningún `useState`** a `Inscritos.jsx`:
`tests/unit/inscritosAuditoria.test.js:4-25` simula `useState` por posición. `GestionFerias.jsx` no cambia: con la
regla nueva su `merge` pasa.

Test completo, escrito primero (`app/tests/unit/espejoApertura.test.js`):
```js
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";
import { resolve, dirname } from "node:path";
import { fileURLToPath } from "node:url";
import { escrituraAperturaEspejo, CAMPOS_ESPEJO_PANEL } from "../../src/lib/inscritos.js";

const aqui = dirname(fileURLToPath(import.meta.url));
const CONFIG_API = {
  maxInscripciones: 300, comunasExcluidas: ["06106"],
  preguntas: [{ id: "detalle", etiqueta: "¿Qué vende?", tipo: "texto", obligatoria: false, max: 120 }],
  abreEn: "2026-11-09T09:00:00-03:00", cierraEn: "2026-11-30T18:00:00-03:00",
  camposOpcionales: { edad: false, genero: false },
};
const FERIA = {
  nombre: "8 de Diciembre 2026", ubicacion: "Graneros", fechaInicio: "2026-12-08", fechaFin: "2026-12-08",
  rubros: ["Bazar"], tiposProcedencia: ["Otra Comuna"], activa: true, municipioId: "graneros",
  precios: [{ precio: 1 }], sectores: [{ nombre: "S" }],
};

describe("escrituraAperturaEspejo", () => {
  it("escribe con merge para no borrar la configuración que puso la API", () => {
    expect(escrituraAperturaEspejo(FERIA, true, { ...CONFIG_API, abierta: false }).opciones).toEqual({ merge: true });
  });
  it("solo lleva claves de la lista blanca del panel, nunca la configuración de la API", () => {
    const { datos } = escrituraAperturaEspejo(FERIA, true, { ...CONFIG_API, abierta: false });
    for (const clave of Object.keys(datos)) expect(CAMPOS_ESPEJO_PANEL).toContain(clave);
    for (const clave of Object.keys(CONFIG_API)) expect(datos).not.toHaveProperty(clave);
    expect(datos).not.toHaveProperty("precios");
    expect(datos).not.toHaveProperty("sectores");
    expect(datos.abierta).toBe(true);
    expect(datos.municipioId).toBe("graneros");
  });
  it("cerrar deja abierta en false", () => {
    expect(escrituraAperturaEspejo(FERIA, false, { abierta: true }).datos.abierta).toBe(false);
  });
  it("sin espejo previo (null) no falla", () => {
    const { datos, opciones } = escrituraAperturaEspejo(FERIA, false, null);
    expect(opciones).toEqual({ merge: true });
    expect(datos.nombre).toBe("8 de Diciembre 2026");
  });
  it("la lista blanca del panel es la misma que admite firestore.rules", () => {
    const reglas = readFileSync(resolve(aqui, "../../firestore.rules"), "utf8");
    const m = /function camposEspejoPanel\(\)\s*\{\s*return\s*\[([^\]]+)\]/.exec(reglas);
    expect(m).not.toBeNull();
    const enReglas = m[1].split(",").map((s) => s.trim().replace(/^'|'$/g, "")).sort();
    expect(enReglas).toEqual([...CAMPOS_ESPEJO_PANEL].sort());
  });
  it("Inscritos abre y cierra con la escritura con merge", () => {
    const fuente = readFileSync(resolve(aqui, "../../src/components/Inscritos.jsx"), "utf8");
    expect(fuente).toContain("escrituraAperturaEspejo(");
    expect(fuente).not.toMatch(/setDoc\(\s*doc\(db,\s*"inscripciones_publicas"[\s\S]{0,80}espejoDesdeFeria\(/);
  });
});
```

Pasos: test → código → `npm --prefix app/functions run copiar-compartido`.

Verificación:
- `verificar.sh vp-espejo-config-preservada 2 --rojo 'cd app && npx vitest run tests/unit/espejoApertura.test.js'` (antes del código).
- `verificar.sh vp-espejo-config-preservada 2 'cd app && npx vitest run tests/unit/espejoApertura.test.js tests/unit/inscritos.test.js tests/unit/inscritosAuditoria.test.js tests/unit/inscritosDescarga.test.js tests/unit/compartidoFunciones.test.js tests/unit/feriaInactiva.test.js && npm --prefix functions run verificar-compartido'`
  → todos `passed` y `verificar-compartido` sale 0.
- `verificar.sh vp-espejo-config-preservada final 'cd app && npm run test:unit'` → sin fallos.

Criterios de aceptación:
- Abrir y cerrar inscripciones desde Inscritos ya no borra la configuración de la API.
- Editar o desactivar una feria con espejo configurado funciona (lo cubren las pruebas de reglas de la Tarea 1).
- `functions/compartido/inscritos.js` queda idéntico byte a byte a `src/lib/inscritos.js`.

## Fuera de alcance

- Editar desde el panel la configuración del espejo de ferias normales (comunas, cupo, plazo, preguntas): backlog P1-5.
- Cambiar qué es público en el espejo (B-4 de la auditoría sin-feria) o el formulario público.
- Corregir datos de producción, desplegar, push a `main`.
- Cualquier cambio en la API.

PLAN_LISTO
