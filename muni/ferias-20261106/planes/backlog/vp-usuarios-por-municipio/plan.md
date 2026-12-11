# Plan: listado y lectura de `usuarios` acotados por municipio (P2-8)

Instrucciones al constructor (obligatorias):
- Worktree nuevo desde `origin/main` (a950f1e):
  `git -C /home/cesar/Dev/muni/venta-puestos fetch origin && git -C /home/cesar/Dev/muni/venta-puestos worktree add -b feature/claude-usuarios-por-municipio-20261108 /home/cesar/Dev/muni/.worktrees/vp-usuarios-por-municipio-20261108 origin/main`.
  Comprueba `git rev-parse --show-toplevel` antes de operar; `npm ci` en `app/` y en `app/functions/`.
- `/home/cesar/Dev/scripts/sesion tomar . "vp-usuarios-por-municipio"` al empezar y `sesion soltar .` al terminar.
- Todas las verificaciones se corren desde la raíz del worktree con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-usuarios-por-municipio <N|final> [--rojo] '<cmd>'`
  (primero el `--rojo`, con el test nuevo fallando).
- Emulador: si el 8385 está ocupado (`ss -ltn | grep -q ':8385 '`), desde `app/` corre `node ../scripts/ci/puertosLibres.mjs`
  antes del comando y `git checkout -- firebase.test.json` al terminar. **Ese JSON reescrito no se commitea.**
- Haz un commit por tarea con `git add <rutas exactas>` y mensajes convencionales en español, sin atribución a IA.
  Está prohibido tocar `mismoMunicipio`, `operaFeria`, el camino de venta, `app/functions/**` y `.github/**`.

## Diagnóstico
Rutas relativas a `app/` en `origin/main`.
1. `firestore.rules:1037` `allow get: if (autenticado() && request.auth.uid == uid) || esRol(['devs', 'admin']);` y
   `:1038` `allow list: if esRol(['devs', 'admin']);`: un admin de cualquier municipio lee y lista **todas** las fichas
   (correo, rol, permisos y ferias asignadas). Esto bloquea sumar un 2.º municipio.
2. Las piezas que ya existen y se reutilizan:
   - `firestore.rules:61-66` `municipioUsuario()` (usa `municipioId`; si no hay, `tenantId`; si no, `''`).
   - `:68-71` `tenantEstricto()`, que lee `configuracion/minimizacion.tenantEstricto` y hoy está en `true` en
     producción (`ops/fase2-aplicada-20261108.md`, paso 2).
   - `:76-80` `listaDelMunicipio()`: es el precedente de ferias. Un listado se evalúa contra la consulta con
     `resource.data.municipioId == m`.
   - `:1030-1035` `municipioDe`/`adminAsignaFeria`: «ambos sin municipio cuenta como el mismo». Es el criterio que ya
     aplica la escritura (M-3).
3. Consultas del cliente:
   - `src/components/GestionUsuarios.jsx:226` hace `query(collection(db, "usuarios"), orderBy("fechaCreacion", "desc"))`
     sin filtro, y la carga ocurre en `:200-202` con `useEffect(..., [])` sin esperar la sesión. La pantalla es solo
     para devs (`:665`; `src/lib/permisos.js:83`, `gestionar_usuarios: ["devs"]`).
   - `src/components/GestionFerias.jsx:618-631`: `cargarUsuarios` hace `getDocs(collection(db, "usuarios"))` sin
     filtro. Es la lectura real del **admin**, en el modal «Asignar vendedores» (`:683`, `:772`, `:1151`). `rol` y
     `municipioId` ya llegan de `useAuth` (`:492`).
   - Las demás lecturas de `usuarios` en `src/` son `get` de la ficha propia (`hooks/useAuth.js:104,176`,
     `AuthGuard.jsx:376`, `hooks/useFirestore.js:434`, `lib/plantillasCliente.js:17`) y no cambian.
4. Índices: `firestore.indexes.json:189-200` solo trae el override de campo único `usuarios.fechaCreacion`.
   `where(municipioId ==)` combinado con `orderBy(fechaCreacion)` exigiría un índice compuesto. Por eso el admin se
   consulta **sin orderBy**, y solo devs ordena.
5. Servidor: `functions/src/usuarios/nucleo.js:112-140` (`autorizarAdmin`) ya acota por municipio la escritura (B-1/M-3).
   No cambia.
6. Preflight: `scripts/preflightDatosReglas.mjs:203-265`. Una ficha que solo tiene `tenantId` (sin `municipioId`) no
   sale en un listado filtrado por `municipioId`, y hoy nadie lo avisa.
7. Presupuesto de reglas: el `list` se evalúa **una vez por consulta**, no por documento.
   - Accesos: `usuarios/{self}` (`exists` y `get` del mismo documento cuentan 1 acceso) y, solo si el admin no tiene
     municipio, `configuracion/minimizacion` (el ternario corta antes). Son 2 accesos o menos de los 10 permitidos.
   - Expresiones: menos de 40 de las 1000. No toca el camino de venta, que es el que está cerca del tope.
8. Compatibilidad:
   - `tests/reglas/firestore.rules.test.js:110` espera que el `admin` sin municipio liste sin filtro. Fuera del modo
     estricto lo sigue haciendo.
   - Producción hoy: 0 fichas `admin`; las 5 fichas tienen municipio (preflight `--estricto`: 0 errores).

## Patrones de diseño (Refactoring Guru)
- ¿Amerita patrón? No: es un predicado de reglas, una función pura que arma la consulta (con las funciones de Firestore inyectadas, como `consultaListadoFerias`) y un aviso más del preflight; no hay tres variantes ni acoplamiento probado.

## Tarea 1 — Reglas: `get`/`list` de `usuarios` del admin acotados por municipio
Archivo: `app/firestore.rules`, solo dentro de `match /usuarios/{uid}` (`:1016-1044`).

Agrega esta función después de `adminAsignaFeria` y cambia exactamente las dos líneas `allow get` y `allow list`:
```
      // vp-usuarios-por-municipio (P2-8): el admin con municipio solo ve fichas de SU municipio. `get` compara
      // el `municipioId` del documento; `list` solo pasa con `where('municipioId', '==', <el propio>)` (se evalúa
      // contra la consulta, como `listaDelMunicipio`). Sin municipio: global por compatibilidad, salvo en modo
      // estricto. Una ficha con solo `tenantId` no la ve un admin con municipio (el preflight lo avisa).
      // devs es global. Presupuesto: <=2 accesos (ficha propia + minimizacion solo si m == '').
      function adminDelMunicipio() {
        let m = municipioUsuario();
        return esRol(['admin']) && (m == '' ? !tenantEstricto() : resource.data.municipioId == m);
      }

      allow get: if (autenticado() && request.auth.uid == uid) || esRol(['devs']) || adminDelMunicipio();
      allow list: if esRol(['devs']) || adminDelMunicipio();
```
Si el emulador no acepta `resource.data.municipioId == m` contra la consulta, **no debilites el test**: detente y
reporta con el log.

Test nuevo (completo; falla antes porque hoy `adminA` lista sin filtro y lee fichas de otro municipio):
```js
// app/tests/reglas/usuariosTenant.rules.test.js — aceptación vp-usuarios-por-municipio T1; no modificar sin el arquitecto.
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { collection, doc, getDoc, getDocs, orderBy, query, where } from "firebase/firestore";
import { afterAll, beforeAll, beforeEach, describe, expect, it } from "vitest";
import { crearEntorno } from "../helpers/cierre.js";

let e;
beforeAll(async () => { e = await crearEntorno("usuarios-tenant"); });
afterAll(async () => { await e?.env.cleanup(); });

const A = "municipio-a";
const B = "municipio-b";
beforeEach(async () => {
  await e.limpiar(); // dev/admin/autorizador/alcalde/vend/otro, todos sin municipio
  await e.sembrar({
    "usuarios/adminA": { uid: "adminA", rol: "admin", activo: true, permisos: ["gestion_ferias"], municipioId: A, fechaCreacion: "2026-11-01T00:00:00.000Z" },
    "usuarios/adminTenant": { uid: "adminTenant", rol: "admin", activo: true, permisos: ["gestion_ferias"], tenantId: A },
    "usuarios/alcaldeA": { uid: "alcaldeA", rol: "alcalde", activo: true, municipioId: A },
    "usuarios/vendA": { uid: "vendA", rol: "vendedor", activo: true, feriasAsignadas: [], municipioId: A },
    "usuarios/vendB": { uid: "vendB", rol: "vendedor", activo: true, feriasAsignadas: [], municipioId: B },
    "usuarios/devB": { uid: "devB", rol: "devs", activo: true, municipioId: B },
  });
});

const usuarios = (uid) => collection(e.db(uid), "usuarios");
const delMunicipio = (uid, m) => query(usuarios(uid), where("municipioId", "==", m));
const ficha = (uid, id) => getDoc(doc(e.db(uid), "usuarios", id));
const estricto = (valor = true) => e.sembrar({ "configuracion/minimizacion": { tenantEstricto: valor } });
const ids = (snap) => snap.docs.map((d) => d.id).sort();

describe("admin con municipio", () => {
  it("lista solo su municipio y solo con el filtro propio", async () => {
    expect(ids(await assertSucceeds(getDocs(delMunicipio("adminA", A))))).toEqual(["adminA", "alcaldeA", "vendA"]);
    // municipioUsuario(): sin municipioId vale tenantId; la ficha con solo tenantId no sale en el listado.
    expect(ids(await assertSucceeds(getDocs(delMunicipio("adminTenant", A))))).toEqual(["adminA", "alcaldeA", "vendA"]);
  });

  it("sin filtro, con el de otro municipio o filtrando por otro campo: se niega", async () => {
    await assertFails(getDocs(usuarios("adminA")));
    await assertFails(getDocs(delMunicipio("adminA", B)));
    await assertFails(getDocs(query(usuarios("adminA"), where("rol", "==", "vendedor"))));
    await assertFails(getDocs(query(usuarios("adminA"), orderBy("fechaCreacion", "desc"))));
  });

  it("get: la propia y las de su municipio sí; otro municipio, sin municipio o solo tenantId no", async () => {
    await assertSucceeds(ficha("adminA", "adminA"));
    await assertSucceeds(ficha("adminA", "vendA"));
    await assertFails(ficha("adminA", "vendB"));
    await assertFails(ficha("adminA", "vend"));
    await assertFails(ficha("adminA", "adminTenant"));
    await assertSucceeds(ficha("adminTenant", "vendA"));
    await assertSucceeds(ficha("adminTenant", "adminTenant"));
  });
});

describe("compatibilidad sin municipio y modo estricto", () => {
  it("sin modo estricto, el admin sin municipio lista y lee todo (compatibilidad)", async () => {
    await assertSucceeds(getDocs(usuarios("admin")));
    await assertSucceeds(ficha("admin", "vendB"));
    await assertSucceeds(ficha("admin", "vend"));
  });

  it("modo estricto: el admin sin municipio no lista ni lee otras fichas; la propia sí", async () => {
    await estricto();
    await assertFails(getDocs(usuarios("admin")));
    await assertFails(ficha("admin", "vendB"));
    await assertFails(ficha("admin", "vend"));
    await assertSucceeds(ficha("admin", "admin"));
    expect(ids(await assertSucceeds(getDocs(delMunicipio("adminA", A))))).toEqual(["adminA", "alcaldeA", "vendA"]);
    await assertFails(ficha("adminA", "vendB"));
  });

  it("tenantEstricto: false equivale a no tenerlo", async () => {
    await estricto(false);
    await assertSucceeds(getDocs(usuarios("admin")));
  });
});

describe("devs global; alcalde y vendedor no listan", () => {
  it("devs lista sin filtro y ordenado, con o sin municipio propio, y lee cualquier ficha", async () => {
    await estricto();
    await assertSucceeds(getDocs(usuarios("dev")));
    await assertSucceeds(getDocs(query(usuarios("dev"), orderBy("fechaCreacion", "desc"))));
    await assertSucceeds(getDocs(usuarios("devB")));
    await assertSucceeds(ficha("devB", "vendA"));
    await assertSucceeds(ficha("dev", "adminTenant"));
  });

  it("alcalde y vendedor no listan ni con su filtro; leen solo su ficha", async () => {
    await assertFails(getDocs(delMunicipio("alcaldeA", A)));
    await assertFails(getDocs(delMunicipio("vendA", A)));
    await assertFails(ficha("alcaldeA", "vendA"));
    await assertSucceeds(ficha("vendA", "vendA"));
    await assertSucceeds(ficha("alcaldeA", "alcaldeA"));
  });
});
```
Verificación:
- Rojo: `verificar.sh vp-usuarios-por-municipio 1 --rojo 'cd app && npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "npx vitest run tests/reglas/usuariosTenant.rules.test.js --no-file-parallelism"'`.
- Verde: el mismo comando sin `--rojo`. Salida esperada: 8 tests en verde.
- Regresión: `verificar.sh vp-usuarios-por-municipio 1 'cd app && npm run test:reglas'`. Toda la suite de reglas en
  verde, incluidas `firestore.rules.test.js`, `authUid`, `usuariosPorServidor`, `listadoTenant` y las de presupuesto.

Criterios de aceptación:
- `git diff origin/main -- app/firestore.rules` solo toca el bloque `match /usuarios/{uid}`.
- Las reglas de escritura de `usuarios` quedan iguales.

## Tarea 2 — Cliente: una sola consulta del listado de usuarios
Archivos:
- `app/src/lib/usuariosListado.js` (nuevo).
- `app/src/components/GestionUsuarios.jsx`.
- `app/src/components/GestionFerias.jsx`.

Contrato de `usuariosListado.js` (módulo puro, sin imports):
```js
/**
 * Consulta del listado de `usuarios` del panel, con el criterio de las reglas (vp-usuarios-por-municipio).
 * devs: global (la colección); con `ordenarPorCreacion`, `orderBy("fechaCreacion", "desc")`.
 * admin con municipio: `where("municipioId", "==", municipioId)`, NUNCA con orderBy (no hay índice compuesto).
 * admin sin municipio: la colección (compatibilidad; las reglas la niegan en modo estricto).
 * Cualquier otro rol (o sin rol): null, porque las reglas no le dejan listar.
 * @param {*} db
 * @param {{ rol: string|null|undefined, municipioId: unknown }} sesion
 * @param {{ collection: Function, query: Function, where: Function, orderBy?: Function }} fs
 * @param {{ ordenarPorCreacion?: boolean }} [opciones]
 */
export function consultaListadoUsuarios(db, sesion, fs, { ordenarPorCreacion = false } = {}) { ... }
```
Cambios en las pantallas:
- `GestionUsuarios.jsx`: importa la función.
  - `cargarUsuarios` hace `const consulta = consultaListadoUsuarios(db, { rol, municipioId }, { collection, query: (...a) => query(...a), where: (...a) => where(...a), orderBy: (...a) => orderBy(...a) }, { ordenarPorCreacion: true });`.
    Con `null` → `setUsuarios([])`, sin consultar.
  - El efecto de carga queda **literalmente** así:
    `useEffect(() => {\n    if (sessionState !== ESTADOS_SESION.AUTENTICADA) return;\n    cargarUsuarios();\n  }, [sessionState, rol, municipioId]);`
- `GestionFerias.jsx`: `cargarUsuarios` usa `consultaListadoUsuarios(db, { rol, municipioId }, { collection, query: (...a) => query(...a), where: (...a) => where(...a) })`.
  Con `null`, devuelve `[]` sin consultar. El filtro `.filter((u) => u.activo)` sigue igual. Actualiza la nota 10 de la
  cabecera (`:38`): «trae las fichas que las reglas dejan listar (devs: todas; admin: su municipio)».

Test nuevo (completo):
```js
// app/tests/unit/listadoUsuariosTenant.test.js — aceptación vp-usuarios-por-municipio T2; no modificar sin el arquitecto.
import { describe, it, expect, vi } from "vitest";
import { readFileSync } from "node:fs";
import { spawnSync } from "node:child_process";
import { fileURLToPath } from "node:url";
import { consultaListadoUsuarios } from "../../src/lib/usuariosListado.js";

const fs = () => ({
  collection: vi.fn((db, nombre) => ({ tipo: "coleccion", db, nombre })),
  where: vi.fn((campo, op, valor) => ({ tipo: "where", campo, op, valor })),
  orderBy: vi.fn((campo, dir) => ({ tipo: "orderBy", campo, dir })),
  query: vi.fn((base, ...filtros) => ({ tipo: "query", base, filtros })),
});
const COL = { tipo: "coleccion", db: "DB", nombre: "usuarios" };

describe("consultaListadoUsuarios", () => {
  it("devs es global: la colección; ordenada solo si se pide; el municipio no importa", () => {
    const f = fs();
    expect(consultaListadoUsuarios("DB", { rol: "devs", municipioId: "m1" }, f)).toEqual(COL);
    expect(f.where).not.toHaveBeenCalled();
    expect(consultaListadoUsuarios("DB", { rol: "devs", municipioId: "m1" }, f, { ordenarPorCreacion: true })).toEqual({
      tipo: "query", base: COL, filtros: [{ tipo: "orderBy", campo: "fechaCreacion", dir: "desc" }],
    });
    expect(f.where).not.toHaveBeenCalled();
  });

  it("admin con municipio: solo where municipioId == el propio, nunca orderBy", () => {
    const f = fs();
    expect(consultaListadoUsuarios("DB", { rol: "admin", municipioId: "m1" }, f, { ordenarPorCreacion: true })).toEqual({
      tipo: "query", base: COL, filtros: [{ tipo: "where", campo: "municipioId", op: "==", valor: "m1" }],
    });
    expect(f.orderBy).not.toHaveBeenCalled();
  });

  it("admin sin municipio (compatibilidad): la colección sin filtro ni orden", () => {
    for (const sin of ["", undefined, null, 7]) {
      const f = fs();
      expect(consultaListadoUsuarios("DB", { rol: "admin", municipioId: sin }, f, { ordenarPorCreacion: true })).toEqual(COL);
      expect(f.where).not.toHaveBeenCalled();
      expect(f.orderBy).not.toHaveBeenCalled();
    }
  });

  it("alcalde, vendedor o sin rol: null y no toca Firestore", () => {
    for (const rol of ["alcalde", "vendedor", null, undefined, "jefe"]) {
      const f = fs();
      expect(consultaListadoUsuarios("DB", { rol, municipioId: "m1" }, f)).toBeNull();
      expect(f.collection).not.toHaveBeenCalled();
    }
  });
});

describe("el panel lista usuarios solo con la consulta acotada", () => {
  const fuente = (ruta) => readFileSync(new URL(`../../src/${ruta}`, import.meta.url), "utf8");

  it("GestionUsuarios ordena por creación, usa la consulta acotada y espera la sesión", () => {
    const s = fuente("components/GestionUsuarios.jsx");
    expect(s).toMatch(/consultaListadoUsuarios\(\s*db\s*,\s*\{\s*rol\s*,\s*municipioId\s*\}/);
    expect(s).toMatch(/ordenarPorCreacion:\s*true/);
    expect(s).toMatch(/useEffect\(\(\) => \{\s*if \(sessionState !== ESTADOS_SESION\.AUTENTICADA\) return;\s*cargarUsuarios\(\);\s*\}, \[sessionState, rol, municipioId\]\);/);
  });

  it("GestionFerias usa la consulta acotada", () => {
    expect(fuente("components/GestionFerias.jsx")).toMatch(/consultaListadoUsuarios\(\s*db\s*,\s*\{\s*rol\s*,\s*municipioId\s*\}/);
  });

  it("ningún archivo de src arma collection(db, \"usuarios\") a mano", () => {
    const r = spawnSync("git", ["grep", "-nE", "(^|[^.A-Za-z_])collection\\(\\s*db\\s*,\\s*[\"']usuarios[\"']", "--", "src"], {
      cwd: fileURLToPath(new URL("../../", import.meta.url)), encoding: "utf8",
    });
    expect([0, 1]).toContain(r.status);
    expect(r.stdout.trim()).toBe("");
  });
});
```
Verificación:
- Rojo: `verificar.sh vp-usuarios-por-municipio 2 --rojo 'cd app && npx vitest run tests/unit/listadoUsuariosTenant.test.js'`.
- Verde: `verificar.sh vp-usuarios-por-municipio 2 'cd app && npx vitest run tests/unit/listadoUsuariosTenant.test.js tests/unit/listadoFeriasTenant.test.js && npm run build'`.

Criterios de aceptación:
- Los 7 tests en verde y el build sin errores.
- No se crea ningún índice compuesto: `firestore.indexes.json` queda igual.

## Tarea 3 — Preflight: avisar las fichas que no saldrán en el listado
Archivo: `app/scripts/preflightDatosReglas.mjs`, dentro del bucle de usuarios (`:203-265`), después de las
comprobaciones de tenant. Es un **aviso**, no un error.
```js
// vp-usuarios-por-municipio: el listado del admin filtra por `municipioId`; con solo `tenantId` la ficha no sale.
if (rol !== "devs" && !("municipioId" in datos) && typeof datos.tenantId === "string" && datos.tenantId !== "") {
  avisos.push(problema("usuarios", id, "usuario_fuera_del_listado", ["tenantId"]));
}
```
Test nuevo (completo):
```js
// app/tests/unit/preflightUsuariosListado.test.js — aceptación vp-usuarios-por-municipio T3; no modificar sin el arquitecto.
import { describe, it, expect } from "vitest";
import { formatearInforme, validarDatosReglas } from "../../scripts/preflightDatosReglas.mjs";

const U = (id, datos) => ({ id, datos });
const F = (id, datos) => ({ id, datos });
const claves = (lista) => lista.map((p) => `${p.coleccion}/${p.id}:${p.problema}`);

describe("preflight: fichas fuera del listado por municipio", () => {
  const r = validarDatosReglas({
    usuarios: [
      U("adm-t", { rol: "admin", tenantId: "graneros" }),
      U("v-t", { rol: "vendedor", feriasAsignadas: ["f-gra"], tenantId: "graneros" }),
      U("dev-t", { rol: "devs", tenantId: "graneros" }),
      U("adm-m", { rol: "admin", municipioId: "graneros" }),
      U("adm-ambos", { rol: "admin", municipioId: "graneros", tenantId: "graneros" }),
      U("inactivo-t", { rol: "admin", activo: false, tenantId: "graneros" }),
    ],
    ferias: [F("f-gra", { nombre: "B", activa: true, municipioId: "graneros" })],
  });

  it("avisa solo a los activos que no son devs y tienen tenantId sin municipioId", () => {
    expect(claves(r.avisos).filter((c) => c.endsWith(":usuario_fuera_del_listado")).sort()).toEqual([
      "usuarios/adm-t:usuario_fuera_del_listado",
      "usuarios/v-t:usuario_fuera_del_listado",
    ]);
    expect(r.avisos.find((p) => p.id === "adm-t").campos).toEqual(["tenantId"]);
  });

  it("es un aviso: no agrega errores", () => {
    expect(claves(r.errores).filter((c) => c.endsWith(":usuario_fuera_del_listado"))).toEqual([]);
  });

  it("el informe no imprime el valor del municipio", () => {
    expect(formatearInforme(r).join("\n")).not.toContain("graneros");
  });
});
```
Verificación:
- Rojo: `verificar.sh vp-usuarios-por-municipio 3 --rojo 'cd app && npx vitest run tests/unit/preflightUsuariosListado.test.js'`.
- Verde: `verificar.sh vp-usuarios-por-municipio 3 'cd app && npx vitest run tests/unit/preflightUsuariosListado.test.js tests/unit/preflightDatosReglas.test.js'`.

## Tarea final
- `verificar.sh vp-usuarios-por-municipio final 'cd app && npm run test:unit'`
- `verificar.sh vp-usuarios-por-municipio final 'cd app && npm run test:reglas'` (con la misma nota del 8385).
- `verificar.sh vp-usuarios-por-municipio final 'cd app && npm run build'`
- `git status` limpio y `firebase.test.json` sin cambios.

## Fuera de alcance
- Limitar al admin a listar **solo vendedores** (más minimización, filtro `rol`): sería otra decisión.
- Funciones (`adminGuardarUsuario`, que ya acota por municipio), la API (`DirectorioUsuariosFirestore`) y la escritura
  de `usuarios`.
- Hacer un backfill de `municipioId` en fichas que solo tienen `tenantId` (el preflight solo lo avisa) y el caso de un
  devs sin municipio que crea fichas sin municipio (`fichaNueva`, `nucleo.js:178-194`).
- El despliegue a producción (lo hace el CI de `main` tras el merge) y probarlo con una sesión real.

PLAN_LISTO
