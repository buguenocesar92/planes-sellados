# Plan bitacora-municipio — la bitácora deja de leerse directo desde el navegador

Repo: venta-puestos (Municipalidad de Graneros). Worktree `/home/cesar/ai-worktrees/vp-bitacora-municipio`,
rama `bugfix/claude-bitacora-municipio-20261127` (base develop 83a742a5 + 4a703f87). Todas las rutas son
relativas a `app/` salvo que se diga otra cosa. Comandos con `env -C` (el hook bloquea `cd … &&`).

## Diagnóstico

Reproducido con un test de reglas (Tarea 1, `tests/reglas/historialMunicipio.rules.test.js`) contra el
emulador: **2 de 4 fallan hoy** («un admin del municipio A NO lee un registro del municipio B» y «el alcalde
del municipio A tampoco…»). Un admin con `municipioId: "municipio-a"` lee con el SDK el registro
`historial/hB` cuya feria (`fB`) es del `municipio-b`, por documento y por consulta.

- `firestore.rules:1989` — `match /historial/{eventoId} { allow read: if esRol(['devs', 'admin', 'alcalde']); … }`:
  no mira el municipio. La callable `bitacoraConsultar` sí filtra (`functions/src/bitacora/nucleo.js:262-292`,
  `municipioDelRegistro` + `visibleParaLector`): el municipio del registro **no está en el documento**, se
  deriva de `detalles.feriaId → ferias/{id}.municipioId` o, sin feria, de `usuarioUid → usuarios/{uid}`.
- Los escritores no guardan municipio: la regla de create (`firestore.rules:1997-2000`) cierra las claves con
  `hasOnly(['tipo','descripcion','usuarioEmail','usuarioNombre','usuarioUid','timestamp','detalles'])`, y
  `registrarHistorial` (`src/hooks/useFirestore.js:676-690`) y los escritores del servidor (registrarVenta,
  adminGuardarUsuario, reportes, bloqueo, sectores, equivalencias, plantillas, bitacora/exportar) tampoco.
  Una regla «admin/alcalde con municipio igual» NO se puede escribir: para una consulta de lista las reglas
  no pueden hacer `get()` de la feria de cada documento. **Decisión: lectura directa solo `devs`**; admin y
  alcalde leen únicamente por la callable. Registros viejos sin municipio: dejan de ser un problema de reglas
  (nadie salvo devs los lee directo); la callable ya los trata («sin feria ni usuario → visible para todos»,
  `nucleo.js:271`, criterio vigente, no se cambia acá).
- Lectores directos en el navegador (únicos; `grep 'collection(db, "historial")' src` → 486 y 678 escriben):
  - `src/hooks/useFirestore.js:765-790` `useHistorial(limite)`: `onSnapshot(query(historial, orderBy timestamp desc, limit))`.
    Lo usa `src/components/Historial.jsx:120` con 500 **siempre** (también con la bandera): alimenta los 4 KPI
    (`Historial.jsx:362-387`) y, sin bandera, la lista antigua (`:439-574`).
  - `src/hooks/useFirestore.js:756-763` `obtenerHistorialCompleto()`: `getDocs` de la colección entera; lo usa
    la exportación antigua `Historial.jsx:171-204`, que solo se muestra con `!busquedaNueva` (`:417`).
- Bandera: `.github/workflows/ci-cd.yml:548` `PUBLIC_FUNCIONES_ACTIVAS: "${{ … 'false' || vars.PUBLIC_FUNCIONES_ACTIVAS }}"`
  y la variable del repo `PUBLIC_FUNCIONES_ACTIVAS=true` (`gh variable list`, 2026-11-08). En producción la
  exportación antigua no corre, pero el `onSnapshot` de 500 sí, y cualquier admin/alcalde puede leer la
  colección entera desde la consola del navegador. `.env.example:27` la deja en `false`.
- Indicadores del Dashboard: `Dashboard.jsx` solo **escribe** (`registrarHistorial`, líneas 1131 y 2651);
  `Reportes.jsx` no lee `historial`. Los únicos «indicadores» que leen la bitácora son los 4 KPI de
  /historial («Acciones contadas/Total registros», «Ventas realizadas», «Cambios en usuarios», «Cambios en
  ferias»). Tras el cambio salen de la callable paginada (Tarea 2 y 3).
- Funciones: leen con Admin SDK (`functions/src/bitacora/lectura.js:26`), no les afectan las reglas. El E2E
  `e2e/zz-permisos-bitacora-reporte.spec.mjs:81-87` entra como admin con la bandera en `true`
  (`e2e/pila/arrancar.sh:356`) y ya lee por la callable.

### Transición (reglas y hosting se publican juntos: `ci-cd.yml:762` `deploy --only hosting,firestore:rules`)
- Reglas nuevas + hosting viejo (pestaña abierta o orden de publicación): el `onSnapshot` de admin/alcalde
  recibe `permission-denied` → `useHistorial` pone `error` y `loading=false` → con la bandera la sección de KPI
  no se pinta (`busquedaNueva && !error`, `Historial.jsx:428`) y la búsqueda por la callable sigue. Degrada
  sin romper. devs no cambia.
- Hosting nuevo + reglas viejas: el navegador ya no lee directo; nada depende de la regla. Seguro.
- `bitacoraConsultar` ya está desplegada (bandera en `true` desde 2026-11-08) y no cambia su contrato: no hay
  dependencia con el deploy de funciones. Rollback de solo reglas o solo hosting es seguro en ambos sentidos.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: el arreglo es endurecer una regla y cambiar la fuente de
datos de la pantalla a una callable que ya existe; la paginación del resumen es una función pura de ~25
líneas con una dependencia inyectada (`llamar`). Se consultó Facade
(https://refactoring.guru/es/design-patterns/facade), regla de conveniencia: «Conveniente cuando una clase
inyecta o referencia 6 o más dependencias distintas. Con 5 o menos no conviene.» — `cargarResumenBitacora`
tiene una sola dependencia, así que no conviene.

## Tarea 1 — Regla: la bitácora se lee directo solo como `devs`

Archivos a tocar:
- `firestore.rules:1989` → `allow read: if esRol(['devs']);` y, justo encima, un comentario de 3 líneas:
  «bitacora-municipio: admin y alcalde leen SOLO por la callable `bitacoraConsultar`, que atribuye cada
  registro a su municipio (feria o actor). El documento no trae municipio y una regla de lista no puede leer
  la feria de cada registro.» Nada más cambia en el bloque (create sigue igual, sin update/delete).
- Test nuevo `tests/reglas/historialMunicipio.rules.test.js` (contenido completo abajo).
- Tests PREEXISTENTES que fijan la lectura de admin/alcalde (cambio exacto):
  - `tests/reglas/firestore.rules.test.js:259` título → `"historial: crear solo a nombre propio; leer solo devs (admin y alcalde por la callable); nunca editar ni borrar"`;
    línea 275 `await assertSucceeds(getDocs(collection(db("alcalde"), "historial")));` →
    `await assertFails(getDocs(collection(db("alcalde"), "historial")));` y agregar debajo
    `await assertFails(getDocs(collection(db("admin"), "historial")));` y
    `await assertSucceeds(getDocs(collection(db("dev"), "historial")));`.
  - `tests/reglas/sesionRevocada.rules.test.js:33` `como("admin", T0)` → `como("dev", T0)` en la línea de
    `historial`; en el segundo `it`, agregar `await revocarEnServidor("dev", T0 + 60);` después de la línea 40
    y cambiar la línea 45 a `await assertFails(getDocs(collection(como("dev", T0), "historial")));          // esRol`
    (con admin ya fallaría sin revocación y la línea dejaría de probar la revocación).
  - Revisados y SIN cambio: `historial.rules.test.js:213` (lee como `dev`), `historialUsuarioNombre`,
    `pagoSinCodigo`, `sinCobroCoherencia` (leen con `withSecurityRulesDisabled`), `inscritosExportacion:80`,
    `ventasExportacion:81`, `reportesExportacion:28`, `bloqueoPuestos:201` (solo escriben).

Test de aceptación (archivo nuevo, completo):

```js
// app/tests/reglas/historialMunicipio.rules.test.js — bitacora-municipio T1; no modificar sin el arquitecto.
// La bitácora (`historial`) solo se lee directo como `devs`. admin y alcalde la leen por la
// callable `bitacoraConsultar`, que atribuye cada registro a su municipio (feria o actor).
// Antes, un admin del municipio A leía con el SDK los registros del municipio B.
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { addDoc, collection, doc, getDoc, getDocs, limit, orderBy, query, serverTimestamp, Timestamp } from "firebase/firestore";
import { beforeAll, beforeEach, afterAll, describe, it } from "vitest";
import { crearEntorno } from "../helpers/cierre.js";

let e;
beforeAll(async () => { e = await crearEntorno("historial-municipio"); });
afterAll(async () => { await e?.env.cleanup(); });

const REGISTRO_B = {
  tipo: "venta_registrada",
  descripcion: "Venta de 1 puesto (#7)",
  usuarioEmail: "vendb@prueba.invalid",
  usuarioNombre: "Vendedor B",
  usuarioUid: "vendB",
  timestamp: Timestamp.fromMillis(1_795_000_000_000),
  detalles: { feriaId: "fB", feriaNombre: "Feria B", puestoNumero: 7 },
};

beforeEach(async () => {
  await e.limpiar();
  await e.sembrar({
    "usuarios/adminA": { uid: "adminA", rol: "admin", activo: true, municipioId: "municipio-a", permisos: ["historial"], email: "admina@prueba.invalid" },
    "usuarios/alcaldeA": { uid: "alcaldeA", rol: "alcalde", activo: true, municipioId: "municipio-a", email: "alcaldea@prueba.invalid" },
    "usuarios/adminSin": { uid: "adminSin", rol: "admin", activo: true, permisos: ["historial"], email: "adminsin@prueba.invalid" },
    "usuarios/devA": { uid: "devA", rol: "devs", activo: true, municipioId: "municipio-a", email: "deva@prueba.invalid" },
    "usuarios/vendB": { uid: "vendB", rol: "vendedor", activo: true, municipioId: "municipio-b", feriasAsignadas: ["fB"] },
    "ferias/fA": { nombre: "Feria A", municipioId: "municipio-a", activa: true },
    "ferias/fB": { nombre: "Feria B", municipioId: "municipio-b", activa: true },
    "historial/hB": REGISTRO_B,
    "historial/hViejo": { ...REGISTRO_B, detalles: { puestoNumero: 1 }, usuarioUid: null },
  });
});

const como = (uid) => e.env.authenticatedContext(uid, { email: `${uid.toLowerCase()}@prueba.invalid` }).firestore();

describe("bitácora: lectura directa solo para devs", () => {
  it("un admin del municipio A NO lee un registro del municipio B (documento ni colección)", async () => {
    await assertFails(getDoc(doc(como("adminA"), "historial", "hB")));
    await assertFails(getDocs(collection(como("adminA"), "historial")));
    await assertFails(getDocs(query(collection(como("adminA"), "historial"), orderBy("timestamp", "desc"), limit(500))));
  });

  it("el alcalde del municipio A tampoco, ni un admin sin municipio, ni un registro viejo sin feria", async () => {
    await assertFails(getDoc(doc(como("alcaldeA"), "historial", "hB")));
    await assertFails(getDocs(collection(como("alcaldeA"), "historial")));
    await assertFails(getDoc(doc(como("adminSin"), "historial", "hB")));
    await assertFails(getDoc(doc(como("adminA"), "historial", "hViejo")));
  });

  it("devs sigue leyendo directo (documento y consulta ordenada)", async () => {
    await assertSucceeds(getDoc(doc(como("devA"), "historial", "hB")));
    await assertSucceeds(getDocs(query(collection(como("devA"), "historial"), orderBy("timestamp", "desc"), limit(500))));
  });

  it("la escritura de la bitácora no cambia: el admin sigue agregando a su nombre", async () => {
    await assertSucceeds(addDoc(collection(como("adminA"), "historial"), {
      tipo: "feria_creada",
      descripcion: "Feria creada",
      usuarioEmail: "admina@prueba.invalid",
      usuarioNombre: "Admin A",
      usuarioUid: "adminA",
      timestamp: serverTimestamp(),
      detalles: { feriaId: "fA", feriaNombre: "Feria A" },
    }));
  });
});
```

Comprobado por el arquitecto: con las reglas actuales, 2 failed | 2 passed (rojo por la razón correcta).

Comando de verificación (los filtros van como argumentos después de `--`; `FILTROS=` del entorno se ignora
y correría la suite entera):

```
env -C /home/cesar/ai-worktrees/vp-bitacora-municipio/app flock /home/cesar/ai-worktrees/.emu.lock npm run test:reglas -- tests/reglas/historialMunicipio.rules.test.js tests/reglas/firestore.rules.test.js tests/reglas/sesionRevocada.rules.test.js tests/reglas/historial.rules.test.js
```

Constructor: haiku

## Tarea 2 — `src/lib/resumenBitacora.js`: el resumen sale de la callable paginada

Módulo puro nuevo (sin imports de Firebase; NO entra en `functions/scripts/copiarCompartido.mjs` `ENTRADAS`,
es solo del navegador). Exporta:

- `export const LIMITE_RESUMEN = 500;` y `export const TAMANO_PAGINA_RESUMEN = 100;` (100 = `TAMANO_MAX` de
  `functions/src/bitacora/nucleo.js:21`).
- `export async function cargarResumenBitacora(llamar, { limite = LIMITE_RESUMEN } = {})`: bucle; en cada
  vuelta `const falta = limite - registros.length; const solicitud = { tamano: Math.min(TAMANO_PAGINA_RESUMEN, falta) };`
  y `if (cursor) solicitud.cursor = cursor;` (las claves en ese orden: `tamano` y después `cursor`);
  `const r = await llamar("bitacoraConsultar", solicitud);` agrega `Array.isArray(r?.registros) ? r.registros : []`;
  `cursor = typeof r?.siguienteCursor === "string" && r.siguienteCursor ? r.siguienteCursor : null;`
  termina cuando `!cursor` o se llegó a `limite`. Devuelve `{ registros: registros.slice(0, limite), completo }`
  con `completo = cursor === null && registros.length <= limite` (si se cortó por límite con cursor pendiente, o
  sobraron registros, `false`). Los errores de `llamar` se propagan tal cual (sin `try/catch`).
- `export function contarResumen(registros)`: lista no-array → `[]`; `tipo = typeof r?.tipo === "string" ? r.tipo : ""`;
  devuelve `{ total: lista.length, ventas: #tipo === "venta_registrada", usuarios: #tipo.startsWith("usuario_"), ferias: #tipo.startsWith("feria_") }`
  (mismos criterios que los KPI de hoy, `Historial.jsx:367-385`).

Archivos a tocar: `src/lib/resumenBitacora.js` (nuevo), `tests/unit/resumenBitacora.test.js` (nuevo).

Test de aceptación (archivo nuevo, completo):

```js
// app/tests/unit/resumenBitacora.test.js — bitacora-municipio T2; no modificar sin el arquitecto.
// El resumen de /historial (los 4 KPI) sale de la callable `bitacoraConsultar`, paginada,
// nunca de una lectura directa de Firestore: así respeta el municipio del lector.
import { describe, it, expect, vi } from "vitest";
import {
  LIMITE_RESUMEN, TAMANO_PAGINA_RESUMEN, cargarResumenBitacora, contarResumen,
} from "../../src/lib/resumenBitacora.js";

const reg = (id, tipo) => ({ id, tipo });
const pagina = (registros, siguienteCursor = null) => ({ registros, siguienteCursor, parcial: false });

describe("cargarResumenBitacora", () => {
  it("pide páginas de 100 a bitacoraConsultar siguiendo el cursor hasta que no hay más", async () => {
    const llamar = vi.fn()
      .mockResolvedValueOnce(pagina([reg("a", "venta_registrada"), reg("b", "feria_creada")], "c1"))
      .mockResolvedValueOnce(pagina([reg("c", "usuario_creado")], null));
    const r = await cargarResumenBitacora(llamar);
    expect(LIMITE_RESUMEN).toBe(500);
    expect(TAMANO_PAGINA_RESUMEN).toBe(100);
    expect(llamar).toHaveBeenCalledTimes(2);
    expect(llamar).toHaveBeenNthCalledWith(1, "bitacoraConsultar", { tamano: 100 });
    expect(llamar).toHaveBeenNthCalledWith(2, "bitacoraConsultar", { tamano: 100, cursor: "c1" });
    expect(r.registros.map((x) => x.id)).toEqual(["a", "b", "c"]);
    expect(r.completo).toBe(true);
  });

  it("se detiene en el límite (5 páginas de 100 = 500) aunque el servidor tenga más", async () => {
    let n = 0;
    const llamar = vi.fn(async () => {
      n += 1;
      return pagina(Array.from({ length: 100 }, (_, i) => reg(`p${n}-${i}`, "venta_registrada")), `c${n}`);
    });
    const r = await cargarResumenBitacora(llamar);
    expect(llamar).toHaveBeenCalledTimes(5);
    expect(r.registros).toHaveLength(500);
    expect(r.completo).toBe(false);
  });

  it("respeta un límite menor y recorta lo que sobra de la última página", async () => {
    const llamar = vi.fn(async () => pagina([reg("a", "x"), reg("b", "x"), reg("c", "x")], "c1"));
    const r = await cargarResumenBitacora(llamar, { limite: 2 });
    expect(llamar).toHaveBeenCalledTimes(1);
    expect(llamar).toHaveBeenCalledWith("bitacoraConsultar", { tamano: 2 });
    expect(r.registros.map((x) => x.id)).toEqual(["a", "b"]);
    expect(r.completo).toBe(false);
  });

  it("una respuesta sin registros (o deforme) termina sin romper", async () => {
    const llamar = vi.fn(async () => ({}));
    const r = await cargarResumenBitacora(llamar);
    expect(llamar).toHaveBeenCalledTimes(1);
    expect(r).toEqual({ registros: [], completo: true });
  });

  it("un error de la función se propaga (la pantalla decide no pintar el resumen)", async () => {
    const error = Object.assign(new Error("No tienes permiso para consultar la bitácora."), { codigo: "sin_permiso" });
    const llamar = vi.fn(async () => { throw error; });
    await expect(cargarResumenBitacora(llamar)).rejects.toBe(error);
  });
});

describe("contarResumen", () => {
  it("cuenta total, ventas registradas, cambios de usuarios y de ferias", () => {
    const registros = [
      reg("1", "venta_registrada"), reg("2", "venta_registrada"), reg("3", "venta_cancelada"),
      reg("4", "usuario_creado"), reg("5", "usuario_rol_cambiado"), reg("6", "feria_creada"),
    ];
    expect(contarResumen(registros)).toEqual({ total: 6, ventas: 2, usuarios: 2, ferias: 1 });
  });

  it("tolera tipos ausentes o que no son texto y una lista que no es lista", () => {
    expect(contarResumen([{ id: "x" }, { id: "y", tipo: 7 }, null])).toEqual({ total: 3, ventas: 0, usuarios: 0, ferias: 0 });
    expect(contarResumen(undefined)).toEqual({ total: 0, ventas: 0, usuarios: 0, ferias: 0 });
  });
});
```

Comprobado por el arquitecto: hoy falla con «Cannot find module '../../src/lib/resumenBitacora.js'».

Comando de verificación:

```
env -C /home/cesar/ai-worktrees/vp-bitacora-municipio/app npx vitest run tests/unit/resumenBitacora.test.js
```

Constructor: haiku

## Tarea 3 — /historial sin lecturas directas: KPI por la callable, fuera la lista y la exportación antiguas

Depende de la Tarea 2.

### `src/components/Historial.jsx`
- Imports: quitar `useMemo`, `useRef` si quedan sin uso; quitar la línea
  `import { obtenerHistorialCompleto, registrarHistorial, useHistorial } from "../hooks/useFirestore.js";`,
  `fechaCupo`, `exportarHistorial` y `TarjetaRegistroBitacora` (quedan sin uso). Agregar `useEffect`,
  `import { llamarFuncion } from "../lib/funcionesCliente.js";` e
  `import { LIMITE_RESUMEN, cargarResumenBitacora, contarResumen } from "../lib/resumenBitacora.js";`.
  Borrar la constante local `LIMITE_RESUMEN` (`:94-95`). **Conservar** `import { configTipo, tipoConfig } from "../lib/estiloTipoEvento.js";`
  (lo exige `tests/reglas/historialExportacion.rules.test.js:88`) y sus reexportaciones, `etiquetaRol`, y las
  exportaciones puras `filtros`, `filtrarPorTipo`, `filtrarHistorial` (las usan `historialPantalla.test.js` y
  `historialTipos.test.js`; moverlas queda fuera de alcance).
- Estado del resumen: `const puedeVer = Boolean(rol) && puede(perfil, "ver_historial");`
  `const [resumen, setResumen] = useState({ cargando: true, conteo: null, error: false });`
  `useEffect(() => { if (!busquedaNueva || !puedeVer) return undefined; let vigente = true; setResumen({ cargando: true, conteo: null, error: false }); cargarResumenBitacora(llamarFuncion).then(({ registros }) => { if (vigente) setResumen({ cargando: false, conteo: contarResumen(registros), error: false }); }).catch(() => { if (vigente) setResumen({ cargando: false, conteo: null, error: true }); }); return () => { vigente = false; }; }, [busquedaNueva, puedeVer]);`
  (el hook va ANTES de los `return` tempranos, como los demás hooks).
- Borrar: `useHistorial(LIMITE_RESUMEN)`, los estados `filtroActivo`, `busqueda`, `exportando`,
  `errorExportacion`, `exportandoRef`, los `useMemo` `historialFiltrado`/`historialAgrupado`, `formatearHora`,
  `formatearMonto`, `descargarCSV`, `exportarCSV`, el botón «Exportar CSV» del encabezado (`:417-430`), el
  bloque `errorExportacion` (`:433-437`) y TODO el bloque `{!busquedaNueva && (<>…</>)}` (`:451-575`).
- Carga: `if (!rol || loading)` → `if (!rol)` (mismo marcado «Cargando historial...»).
- Subtítulo fijo: «Registro de las acciones realizadas en el sistema» (sin la variante «últimas 500»).
- KPI: la sección `<section aria-labelledby="titulo-resumen-historial" className="mb-6">` con el mismo `<h2>`
  «Resumen de las últimas acciones (hasta {LIMITE_RESUMEN})» y la nota «No cambia con los filtros ni con la
  búsqueda de abajo.» se pinta si `busquedaNueva && !resumen.error`, ANTES de `<ConsultaBitacora>`. Dentro,
  la grilla `className="grid grid-cols-2 md:grid-cols-4 gap-4"` con `aria-busy={resumen.cargando ? "true" : undefined}`
  y los 4 bloques con el mismo marcado de hoy (número en `<p className="text-2xl font-bold …">` y rótulo en el
  `<p>` siguiente): «Acciones contadas» = `conteo.total`, «Ventas realizadas» = `conteo.ventas`, «Cambios en
  usuarios» = `conteo.usuarios`, «Cambios en ferias» = `conteo.ferias`; mientras `conteo === null` el número es
  `"…"` (el alto queda reservado: sin CLS). El rótulo «Total registros» desaparece.
- `<ConsultaBitacora habilitada={busquedaNueva} puedeExportar={rol === "devs" || rol === "admin"} />` sin cambios.
- Comentarios: reescribir el comentario de `:121-124` y las NOTAS 2, 4, 5, 7, 8 y 9 de la cabecera para que
  digan que la lista, la búsqueda y la exportación son de la callable y que los KPI cuentan los últimos
  `LIMITE_RESUMEN` registros que devuelve `bitacoraConsultar` (aislados por municipio). En TODO el archivo no
  debe quedar el texto `useHistorial` ni `obtenerHistorialCompleto` (lo comprueba el test nuevo).

### `src/hooks/useFirestore.js`
- Borrar `obtenerHistorialCompleto` (`:755-763`), `useHistorial` (`:765-790`) y los auxiliares que quedan sin
  uso: `normalizarRegistroHistorial`, `normalizarRegistros` (export), `normalizarSnapshotHistorial`,
  `ordenarHistorial` (`:715-753`). Comprobar con `grep -n` cada símbolo importado de `firebase/firestore`
  (`onSnapshot`, `getDocs`, `query`, `orderBy`, `limit`, `Timestamp`, `collection`) y quitar SOLO los que
  queden sin uso. Actualizar la línea 5 y la 66 del comentario de cabecera (quitar `u=useHistorial` / la nota
  de `useHistorial`, o marcarlas «retirado en bitacora-municipio»). `registrarHistorial` no cambia.

### Tests PREEXISTENTES que fijan el comportamiento (cambio exacto)
- `tests/unit/historialUnaLista.test.jsx`: borrar el `describe("(c) sin la búsqueda nueva, la lista antigua sigue igual")`
  (`:164-186`) y reemplazarlo por
  `describe("(c) sin la búsqueda nueva no hay lista: la bitácora solo se lee por la función", () => { it("sin la bandera: ni buscador antiguo, ni tarjetas, ni llamadas", () => { render(h(Historial)); expect(screen.queryByPlaceholderText("Buscar por descripción, usuario, feria...")).toBeNull(); expect(screen.getByText("Disponible al activar el plan Blaze")).toBeTruthy(); expect(llamarFuncionMock).not.toHaveBeenCalled(); expect(within(screen.getByRole("list", { name: "Resultados de la bitácora" })).queryAllByRole("listitem")).toHaveLength(0); }); });`.
  El `historialMock`/`useHistorial` del `vi.mock` puede quedar o quitarse; `(b)` no cambia.
- `tests/unit/historialResumen.test.jsx`: cabecera, agregar «bitacora-municipio: los KPI salen de la callable».
  En el `it("los KPI van en una sección…")` quitar `historialMock.mockReturnValue(...)` y cambiar las 4
  expectativas de número por `await waitFor(() => expect(numeroDe(resumen, "Acciones contadas")).toBe("1"));`,
  `"Ventas realizadas"` → `"1"`, `"Cambios en usuarios"` → `"0"`, `"Cambios en ferias"` → `"0"` (cuentan lo que
  devuelve `llamarFuncionMock`, que es `SERVIDOR` con 1 venta), y el comentario «Cuentan sobre los registros
  que devuelve la función». Importar `waitFor` de `@testing-library/react`.
  El `it("si los últimos registros no se pudieron leer…")`: reemplazar `historialMock.mockReturnValue(...)` y
  `llamarFuncionMock.mockResolvedValue(SERVIDOR)` por
  `llamarFuncionMock.mockImplementation(async (_n, datos) => { if (datos?.tamano === 100) throw new Error("x"); return SERVIDOR; });`
  y la última expectativa por `await waitFor(() => expect(screen.queryByRole("region", { name: TITULO_RESUMEN })).toBeNull());`.
  En el primer `it` quitar `historialMock.mockReturnValue(...)`.
  Reemplazar el `describe("sin la búsqueda nueva: todo queda como estaba")` por
  `describe("sin la búsqueda nueva: sin resumen ni lista directa", () => { it("no hay KPI ni subtítulo de «últimas 500»", () => { render(h(Historial)); expect(screen.queryByText(SUBTITULO_ANTIGUO)).toBeNull(); expect(screen.queryByRole("region", { name: TITULO_RESUMEN })).toBeNull(); expect(screen.queryByText("Total registros")).toBeNull(); expect(llamarFuncionMock).not.toHaveBeenCalled(); }); });`.
  Quitar `ULTIMOS`/`ANTIGUO`/`historialMock` si quedan sin uso.
- `tests/unit/consultaBitacora.test.js:198-203`: título → `"sin PUBLIC_FUNCIONES_ACTIVAS monta la búsqueda deshabilitada y no hay lista directa"`
  y la tercera expectativa → `expect(screen.queryByText("Registro de las últimas 500 acciones realizadas en el sistema")).toBeNull();`.
  Borrar las líneas 216-217 (`obtenerHistorialCompleto` del mock) y la clave `obtenerHistorialCompleto` del
  `vi.mock` (`:22`).
- `tests/unit/historialFiltros.test.jsx:260-266`: reemplazar el `it("sin la bandera, /historial conserva el buscador…")` por
  `it("sin la bandera, /historial no pinta ni el buscador antiguo ni botones de grupo", () => { render(h(Historial)); expect(screen.queryByPlaceholderText("Buscar por descripción, usuario, feria...")).toBeNull(); expect(screen.queryAllByRole("button", { name: "Todos" })).toHaveLength(0); expect(screen.queryByLabelText("Buscar en los registros cargados")).toBeNull(); });`.
  Quitar `historialMock.mockReturnValue(...)` de `:250` y la clave `obtenerHistorialCompleto` del `vi.mock` (`:28`).
- `tests/unit/a11yPantallasIntegradas.test.js:139-158`: borrar el `describe("Historial (exportación clásica)…")`
  completo (la exportación antigua ya no existe; el foco del botón de la búsqueda lo cubre el `describe` de
  `:113`). Quitar `obtenerHistorialCompleto` del `vi.mock` (`:24`) y el import de `Historial` (`:32`) si queda sin uso.
- `tests/unit/historialPantalla.test.js`: los `it` de `describe("S63: la bitácora dice quién autorizó")` y
  `it("los íconos de letras están escondidos…")` pasan a renderizar la tarjeta compartida:
  `const { default: TarjetaRegistroBitacora } = await import("../../src/components/TarjetaRegistroBitacora.jsx");`
  y `const renderTarjeta = (tipo, d = {}) => renderToStaticMarkup(React.createElement(TarjetaRegistroBitacora, { config: configTipo(tipo), descripcion: "Puesto(s) asignado(s)", momento: "09:00", usuarioNombre: "Operador", sector: d.sector, puestoNumero: d.puestoNumero, autorizadoPor: d.autorizadoPor, autorizacionId: d.autorizacionId }));`
  — reemplazar cada `renderHistorial([REGISTRO(tipo, detalles)])` de esos 4 `it` por `renderTarjeta(tipo, detalles)`;
  las expectativas no cambian. Los `it` del distintivo de rol (`renderHistorial([...], "alcalde"|"devs")`) quedan
  igual (el lateral se sigue pintando). Quitar `useHistorialMock` y la clave `useHistorial` del mock si quedan sin uso.
- `tests/unit/historialTipos.test.js`: borrar el import `normalizarRegistros` (`:58`) y el
  `describe("Historial: normalización de fechas")` (`:122-132`). `it("el tipo nuevo se ve en la lista y suma en el total de registros")`
  → título `"el tipo nuevo se pinta con su etiqueta en la tarjeta"` y cuerpo
  `const html = renderToStaticMarkup(React.createElement(TarjetaRegistroBitacora, { config: configTipo("inscripcion_asignada"), descripcion: "x", momento: "09:00", usuarioNombre: "Operador" })); expect(html).toContain(tipoConfig.inscripcion_asignada.label);`
  (importar `TarjetaRegistroBitacora` como arriba). En `it("el filtro incluye la exportación…")` borrar las 3
  líneas de `renderHistorial`/`html` (la línea extra «Feria f1 · 0 filas…» era de la lista antigua) y dejar
  las expectativas de etiqueta y de filtro. Quitar `renderHistorial`, `useHistorialMock`, `PERMISOS`,
  `Historial`, `useAuthMock` si quedan sin uso (el resto del archivo prueba GestionPuestos: no tocarlo).
- Revisados y SIN cambio (renderizan con `useHistorial` mockeado, que deja de usarse y no molesta):
  `permisosHistorial.test.js` («Exportar CSV» sigue saliendo del botón de la búsqueda deshabilitada),
  `historialSinCodigo.test.js`, `historialSinCodigos.test.js`, `menuMovilPantallas.test.js`,
  `a11yFormulariosPermisos.test.js`, `a11yFocoAnuncios.test.js`, `gestionFeriasCopia.test.js`,
  `tests/reglas/historialExportacion.rules.test.js:85-88`. Si alguno falla, corregir la causa en Historial.jsx,
  no relajar el test.

Test de aceptación (archivo nuevo, completo):

```jsx
// @vitest-environment jsdom
// app/tests/unit/historialSinLecturaDirecta.test.jsx — bitacora-municipio T3; no modificar sin el arquitecto.
// /historial ya no lee la colección `historial` desde el navegador: ni la lista de 500
// (`useHistorial` con onSnapshot) ni la exportación completa (`obtenerHistorialCompleto`).
// Todo pasa por las callables, que aíslan por municipio.
// (Con jsdom `import.meta.url` no es `file:`: las fuentes se leen desde `app/`, el cwd de vitest.)
import { describe, it, expect, vi, afterEach } from "vitest";
import { readFileSync } from "node:fs";
import { resolve } from "node:path";
import * as React from "react";
import { render, cleanup, screen, within, waitFor } from "@testing-library/react";

globalThis.React = React;
const h = React.createElement;

vi.mock("../../src/lib/firebase.js", () => ({ default: {}, db: {}, auth: { currentUser: null }, obtenerAppCheck: () => null }));
const { llamarFuncionMock, authMock } = vi.hoisted(() => ({ llamarFuncionMock: vi.fn(), authMock: vi.fn() }));
vi.mock("../../src/lib/funcionesCliente.js", () => ({ llamarFuncion: llamarFuncionMock }));
vi.mock("../../src/hooks/useAuth.js", () => ({ useAuth: () => authMock() }));
vi.mock("../../src/hooks/useFirestore.js", () => ({ registrarHistorial: vi.fn() }));

const { default: Historial } = await import("../../src/components/Historial.jsx");

afterEach(() => {
  cleanup();
  vi.unstubAllEnvs();
  llamarFuncionMock.mockReset();
  authMock.mockReset();
});

const comoAdmin = () => authMock.mockReturnValue({
  user: { email: "admin@prueba.invalid" }, rol: "admin", permisos: ["historial"], municipioId: "municipio-a", signOut: vi.fn(),
});
const REG = (id, tipo) => ({
  id, tipo, etiqueta: tipo, grupo: "ventas", descripcion: `Descripción ${id}`, usuarioNombre: "Operadora", usuarioUid: "u1",
  fecha: "2026-11-06T17:05:00.000Z", origen: "cliente", feriaId: "fA", feriaNombre: "Feria A", sector: null,
  puestoNumero: null, montoVenta: null, autorizadoPor: null, autorizacionId: null, filas: null, archivo: null,
  usuarioAfectadoNombre: null, resumen: null,
});
const numeroDe = (contenedor, rotulo) => within(contenedor).getByText(rotulo).previousElementSibling.textContent;
const TITULO_RESUMEN = "Resumen de las últimas acciones (hasta 500)";

describe("fuente: nada lee `historial` directo desde el navegador", () => {
  it("useFirestore.js ya no exporta useHistorial ni obtenerHistorialCompleto", () => {
    const fuente = readFileSync(resolve(process.cwd(), "src/hooks/useFirestore.js"), "utf8");
    expect(fuente).not.toMatch(/export\s+(async\s+)?function\s+useHistorial\b/);
    expect(fuente).not.toMatch(/export\s+(async\s+)?function\s+obtenerHistorialCompleto\b/);
    // La única referencia a la colección que queda es para ESCRIBIR (addDoc / lote.set).
    expect(fuente).not.toMatch(/getDocs\(\s*historialRef/);
    expect(fuente).not.toMatch(/query\(\s*historialRef/);
  });

  it("Historial.jsx no importa los lectores directos", () => {
    const fuente = readFileSync(resolve(process.cwd(), "src/components/Historial.jsx"), "utf8");
    expect(fuente).not.toMatch(/\buseHistorial\b/);
    expect(fuente).not.toMatch(/\bobtenerHistorialCompleto\b/);
  });
});

describe("con PUBLIC_FUNCIONES_ACTIVAS: los KPI salen de la callable", () => {
  it("el resumen pagina bitacoraConsultar de a 100 y cuenta lo que devuelve", async () => {
    vi.stubEnv("PUBLIC_FUNCIONES_ACTIVAS", "true");
    comoAdmin();
    llamarFuncionMock.mockImplementation(async (_nombre, datos) => {
      if (datos?.tamano === 100 && !datos.cursor) {
        return { registros: [REG("k1", "venta_registrada"), REG("k2", "venta_registrada")], siguienteCursor: "c1", parcial: false };
      }
      if (datos?.tamano === 100 && datos.cursor === "c1") {
        return { registros: [REG("k3", "feria_creada"), REG("k4", "usuario_creado")], siguienteCursor: null, parcial: false };
      }
      return { registros: [REG("h1", "venta_registrada")], siguienteCursor: null, parcial: false, opciones: { ferias: [], usuarios: [] } };
    });
    render(h(Historial));
    const seccion = await screen.findByRole("region", { name: TITULO_RESUMEN });
    await waitFor(() => expect(numeroDe(seccion, "Acciones contadas")).toBe("4"));
    expect(numeroDe(seccion, "Ventas realizadas")).toBe("2");
    expect(numeroDe(seccion, "Cambios en usuarios")).toBe("1");
    expect(numeroDe(seccion, "Cambios en ferias")).toBe("1");
    expect(llamarFuncionMock).toHaveBeenCalledWith("bitacoraConsultar", { tamano: 100 });
    expect(llamarFuncionMock).toHaveBeenCalledWith("bitacoraConsultar", { tamano: 100, cursor: "c1" });
  });

  it("si la callable falla, no se pinta un resumen vacío ni se cae la pantalla", async () => {
    vi.stubEnv("PUBLIC_FUNCIONES_ACTIVAS", "true");
    comoAdmin();
    llamarFuncionMock.mockImplementation(async (_nombre, datos) => {
      if (datos?.tamano === 100) throw Object.assign(new Error("No se pudo consultar la bitácora."), { codigo: "servicio" });
      return { registros: [REG("h1", "venta_registrada")], siguienteCursor: null, parcial: false, opciones: { ferias: [], usuarios: [] } };
    });
    render(h(Historial));
    await screen.findByText("Descripción h1");
    await waitFor(() => expect(screen.queryByRole("region", { name: TITULO_RESUMEN })).toBeNull());
    expect(screen.getByRole("heading", { name: "Historial de Actividades" })).toBeTruthy();
  });
});

describe("sin PUBLIC_FUNCIONES_ACTIVAS: no hay lista directa ni exportación del navegador", () => {
  it("solo queda la búsqueda deshabilitada; sin KPI, sin buscador antiguo y sin llamar a nadie", () => {
    comoAdmin();
    render(h(Historial));
    expect(screen.getByText("Disponible al activar el plan Blaze")).toBeTruthy();
    expect(screen.queryByPlaceholderText("Buscar por descripción, usuario, feria...")).toBeNull();
    expect(screen.queryByText("Total registros")).toBeNull();
    expect(screen.queryByText("Acciones contadas")).toBeNull();
    expect(screen.queryByText("Registro de las últimas 500 acciones realizadas en el sistema")).toBeNull();
    expect(screen.queryByText("Cargando historial...")).toBeNull();
    // El único «Exportar CSV» que puede haber es el de la búsqueda (deshabilitada).
    const seccion = screen.getByRole("region", { name: "Búsqueda en la bitácora" });
    for (const boton of screen.queryAllByRole("button", { name: "Exportar CSV" })) expect(seccion.contains(boton)).toBe(true);
    expect(llamarFuncionMock).not.toHaveBeenCalled();
  });
});
```

Comprobado por el arquitecto: hoy fallan los 5 (la fuente aún exporta `useHistorial`; el render pide
`useHistorial` del módulo).

Comando de verificación:

```
env -C /home/cesar/ai-worktrees/vp-bitacora-municipio/app npx vitest run tests/unit/historialSinLecturaDirecta.test.jsx tests/unit/resumenBitacora.test.js tests/unit/historialUnaLista.test.jsx tests/unit/historialResumen.test.jsx tests/unit/consultaBitacora.test.js tests/unit/historialFiltros.test.jsx tests/unit/a11yPantallasIntegradas.test.js tests/unit/historialPantalla.test.js tests/unit/historialTipos.test.js tests/unit/permisosHistorial.test.js tests/unit/historialSinCodigo.test.js tests/unit/historialSinCodigos.test.js tests/unit/menuMovilPantallas.test.js tests/unit/a11yFormulariosPermisos.test.js tests/unit/a11yFocoAnuncios.test.js tests/unit/gestionFeriasCopia.test.js tests/unit/gestionPuestosPersonasFeria.test.js tests/unit/integracionBoletaVentaId.test.js
```

Constructor: sonnet

## Verificación final

Archivos afectados: `app/firestore.rules`, `app/src/lib/resumenBitacora.js` (nuevo),
`app/src/components/Historial.jsx`, `app/src/hooks/useFirestore.js`, tests nuevos
`app/tests/reglas/historialMunicipio.rules.test.js`, `app/tests/unit/resumenBitacora.test.js`,
`app/tests/unit/historialSinLecturaDirecta.test.jsx`, y los preexistentes listados en las Tareas 1 y 3.
No se toca `src/lib` compartido con funciones (`resumenBitacora.js` no está en `ENTRADAS`), pero se corre la
comprobación igual por si un import lo arrastra.

```
env -C /home/cesar/ai-worktrees/vp-bitacora-municipio/app npm run test:unit
env -C /home/cesar/ai-worktrees/vp-bitacora-municipio/app node functions/scripts/copiarCompartido.mjs --verificar
env -C /home/cesar/ai-worktrees/vp-bitacora-municipio/app npm run build
env -C /home/cesar/ai-worktrees/vp-bitacora-municipio/app flock /home/cesar/ai-worktrees/.emu.lock npm run test:reglas -- tests/reglas/historialMunicipio.rules.test.js tests/reglas/firestore.rules.test.js tests/reglas/sesionRevocada.rules.test.js tests/reglas/historial.rules.test.js tests/reglas/historialExportacion.rules.test.js tests/reglas/historialOrigen.rules.test.js tests/reglas/historialReservado.rules.test.js tests/reglas/historialAutorizacion.rules.test.js tests/reglas/historialUsuarioNombre.rules.test.js
env -C /home/cesar/ai-worktrees/vp-bitacora-municipio red-team-fuzzer .
env -C /home/cesar/ai-worktrees/vp-bitacora-municipio universal-pattern-detector --with-semgrep .
```

Funciones: no se tocan (`bitacoraConsultar` mantiene su contrato); no hace falta `test:funciones`.

## Fuera de alcance

- Cambiar `bitacoraConsultar`/`bitacoraExportar` o el criterio de «registro sin feria ni usuario → visible
  para todos» (`nucleo.js:262-292`). Si César quiere que esos registros viejos solo los vean devs, es otro plan
  (cambia lo que ve un admin hoy).
- Guardar `municipioId` en cada registro de la bitácora (cambiaría la regla de create y todos los escritores).
- Borrar `exportarHistorial` de `src/lib/historial.js` y la rama de la regla de create que deja a admin/devs
  escribir `historial_exportado` desde el cliente (`firestore.rules:2011`): queda sin llamador en `src`, pero
  tiene tests propios (`historialExportacion.test.js`, reglas). Va a un plan de limpieza.
- Mover `filtros`/`filtrarPorTipo`/`filtrarHistorial` fuera de `Historial.jsx`.
- E2E (`npm run test:e2e:pila`), push, PR y despliegue. El E2E `zz-permisos-bitacora-reporte` ya entra con la
  bandera en `true` y debería seguir verde; correrlo en el cierre de rama.
- Documentos de ingeniería inversa (`docs/re/*`) que mencionan `useHistorial`: son históricos.

PLAN_LISTO
