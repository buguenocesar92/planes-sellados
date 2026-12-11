# Plan: listado de ferias e inscripciones acotado por municipio y modo estricto de tenant (vp-listado-ferias-tenant)

Instrucciones al constructor (obligatorias):
- **Front** (`muni-graneros/venta-puestos`): worktree nuevo desde la rama de integración
  `release/ferias-front-20261106` (HEAD `e4d90c2`):
  `git -C /home/cesar/Dev/muni/venta-puestos worktree add -b feature/claude-listado-ferias-tenant-20261107 /home/cesar/Dev/muni/.worktrees/vp-listado-tenant-20261107 e4d90c2`.
  Comprueba `git -C /home/cesar/Dev/muni/.worktrees/vp-listado-tenant-20261107 rev-parse --show-toplevel` antes de
  cualquier operación. `npm ci` en `app/` y `app/functions/`.
- **API** (Laravel, solo Tarea 4): worktree nuevo desde `feature/claude-api-sincronizacion-20261107` (HEAD `5ea9f0e`):
  `git -C /home/cesar/Dev/muni/.worktrees/api-sincronizacion-20261107 worktree add -b feature/claude-api-tenant-estricto-20261107 /home/cesar/Dev/muni/.worktrees/api-tenant-estricto-20261107 5ea9f0e`
  y `composer install --no-interaction` (lockfile; sin dependencias nuevas).
- En cada worktree: `/home/cesar/Dev/scripts/sesion estado .` y `sesion tomar . "vp-listado-ferias-tenant"`; al
  terminar `sesion soltar .`. Nunca `reset`/`checkout` en checkouts ajenos.
- Emulador: copia `/tmp/claude-1000/integracion-front/{emu-exec.sh,comparar-reglas.sh,funciones-emu.sh}` a
  `/tmp/claude-1000/vp-listado-ferias-tenant/`, cambia `WT=` por el worktree del front y `D`/`TMPCFG` por rutas bajo
  `/tmp/claude-1000/vp-listado-ferias-tenant/`. Antes de tocar nada genera la línea base sobre `e4d90c2`
  (`bash .../comparar-reglas.sh` con `fallos-base.txt` vacío; si la base trae fallos, cópialos a `fallos-base.txt`).
  Todo emulador bajo `flock /tmp/claude-1000/emulador-ferias.lock` (los scripts ya lo hacen). 8380 es ajeno.
- Registra CADA verificación (primero `--rojo` con el test nuevo fallando, después verde), desde la raíz del worktree
  del front: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-listado-ferias-tenant <N|final> [--rojo] '<cmd>'`.
  Los comandos de la API van como `'cd /home/cesar/Dev/muni/.worktrees/api-tenant-estricto-20261107 && <cmd>'`.
- Commits por tarea y por repo: `git add <rutas nuevas exactas>` y `git commit --only -- <rutas>`; mensajes en español,
  convencionales (`feat(reglas): …`, `feat(panel): …`, `feat(preflight): …`, `feat(ferias): …`), sin atribución a IA ni
  `Co-Authored-By`. No se agregan dependencias; si hiciera falta una, versión exacta con `npm view <pkg> version`.
- Los tests marcados «aceptación … no modificar sin el arquitecto» que este plan cambia están autorizados SOLO en lo
  que dice cada tarea. Prohibido tocar: `.github/workflows/ci-cd.yml`, `app/functions/**`, `mismoMunicipio`,
  `operaFeria`, las reglas de `puestos`/`puestos_extra`/`compradores`/`personas`/ventas (camino de venta) y la skill
  del arquitecto.
- Logs e informes: solo ids, códigos y nombres de campo; nunca valores de datos personales.
- Si la Tarea 4 (otro repo) no entra en la revisión del arnés (indexado por ruta del repo), avisa al arquitecto jefe
  para sellarla como plan aparte; no la mezcles con commits del front.

## Diagnóstico

Rutas del front relativas a `/home/cesar/Dev/muni/.worktrees/vp-integracion-front-20261106/app` (= `e4d90c2`).

1. Reglas, `app/firestore.rules`:
   - `municipioUsuario()` (:61-66): `municipioId` manda aunque esté vacío; si no está, `tenantId`; si ninguno, `''`.
   - `mismoMunicipio` (:70-83): feria sin tenant ⇒ `true` (compatibilidad). Lo usa el camino de venta: **no se toca**.
   - `leeFeria` (:129-139) y `allow get` de `ferias` (:1051).
   - `allow list` de `ferias` (:1052): `esRol(['devs']) || (esRol(['admin','alcalde']) && municipioUsuario() == '')`
     ⇒ con municipio no se lista nunca, ni filtrado (comentario :1045-1050).
   - `allow create` de `ferias` (:1053-1055) con `puedeCrearFeria()` (:102-106) y `municipioFeriaPermitido()` (:86-90).
   - `match /inscripciones/{inscripcionId}` (:1218): `allow read: if esRol(['devs', 'admin']);` (:1225) **sin tenant**:
     un admin de otro municipio lee las inscripciones de cualquier feria.
   - Espejo `inscripciones_publicas` (:1506-1511): `allow list: if esRol(['devs', 'admin', 'alcalde']);` sin tenant.
   - `configuracion/{docId}` (:1755-1774): ramas `autorizacion`, `tarifas`, `minimizacion`, `funciones`; no existe
     `tenant`.
2. Panel:
   - `src/components/GestionFerias.jsx:569-576`: `cargarFeriasSegunRol(..., { leerTodas: getDocs(collection(db, "ferias")) })`
     sin filtro; `municipioId` ya llega de `useAuth` (:473).
   - `src/components/GestionUsuarios.jsx:202-208`: `cargarFerias` con `getDocs(collection(db, "ferias"))` sin filtro;
     `useAuth` (:156) no toma `municipioId`.
   - `src/components/Inscritos.jsx:322`: `query(collection(db, "ferias", feriaId, "inscripciones"), orderBy("creadoEn","desc"))`
     — subcolección de UNA feria; el aislamiento se resuelve en la regla (`mismoMunicipioPropio`), no con un `where`
     (las inscripciones no llevan `municipioId`).
   - `src/hooks/useAuth.js:131`: `setMunicipioId(typeof datosUsuario.municipioId === "string" ? … : "")` ignora
     `tenantId`, a diferencia de `municipioUsuario()`: un usuario con solo `tenantId` mandaría la consulta sin filtro y
     las reglas la negarían.
   - `src/lib/ferias.js:15-20` `cargarFeriasSegunRol` (vendedor: `get` por id; resto: `leerTodas`).
   - No hay más listados de `ferias`/`inscripciones_publicas` en `src/` (grep de `collection(db, "ferias")`).
3. Índices: un `where` de igualdad sobre un solo campo usa el índice simple automático; `GestionFerias` y
   `GestionUsuarios` no ordenan ⇒ **no hace falta índice compuesto** (`firestore.indexes.json` no cambia).
4. Preflight `scripts/preflightDatosReglas.mjs`: `COLECCIONES` (:28) solo `usuarios`/`ferias`;
   `validarDatosReglas` (:142) marca `listado_ferias_bloqueado` a todo admin/alcalde con tenant (:236-240) y
   `sin_acceso_ferias_con_municipio` (:241-243). Con el listado filtrado, el primer error deja de ser cierto y **es lo
   que hoy bloquea `--aplicar` del backfill** (`planes/vp-backfill-tenant/plan.md`, diagnóstico 5). Su espejo en
   emulador: `tests/reglas/preflightCoherencia.rules.test.js:28-31`; unitario: `tests/unit/preflightDatosReglas.test.js:87-96`.
5. API (`/home/cesar/Dev/muni/.worktrees/api-sincronizacion-20261107`):
   - `app/Ferias/FormularioSinFeria.php:96-113` `feriaDelTenant`: documento sin `tenantId`/`municipioId` ⇒ pertenece.
   - `app/Ferias/AccesoAFeria.php:42-91` `opera`: usuario sin tenant hereda `FERIAS_TENANT_ID` (:83-88); feria sin
     tenant ⇒ `PermisosFerias::operaFeria` devuelve `true` (`app/Ferias/Permisos/PermisosFerias.php:173`).
     `PermisosFerias` es el contrato de paridad con el front: **no se toca**.
   - `app/Ferias/UsuarioOperativo.php:42-136` `desdeFirebase($uid, $documento, $tenantId)`: sin tenant declarado ⇒
     acepta con `tenantDelDespliegue`. Único llamador: `app/Ferias/Firebase/DirectorioUsuariosFirestore.php:24-28`.
   - `config/ferias.php:29` `tenant_id`; interruptores con `VariableDeEntorno::interruptor` (:52, :58).
     `.env.example:236` `# FERIAS_TENANT_ID=municipio-id`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, son un predicado de reglas, una función pura que arma la consulta
  (con las funciones de Firestore inyectadas) y una bandera booleana en tres puntos ya existentes de la API.

## Tarea 1 — Reglas: listado filtrado por el municipio propio, inscripciones por tenant y modo estricto [front]

Archivo `app/firestore.rules` (solo estos cambios; nada en el camino de venta):

1. Junto a `municipioUsuario()` (tras :66), funciones nuevas:
   ```
   // vp-listado-ferias-tenant: bandera `configuracion/tenant.estricto` (solo devs). Apagada si el documento no existe.
   function tenantEstricto() {
     let ruta = /databases/$(database)/documents/configuracion/tenant;
     return exists(ruta) && get(ruta).data.get('estricto', false) == true;
   }
   // El mismo criterio de `mismoMunicipio` para el documento: municipioId y, si no está, tenantId.
   function municipioDeDoc(datos) { return datos.get('municipioId', datos.get('tenantId', '')); }
   // Listado de ferias/espejos: con municipio, solo la consulta filtrada por el propio (se evalúa contra la
   // consulta); sin municipio, listado global (compatibilidad) salvo en modo estricto. devs, siempre.
   function listaDelMunicipio() {
     let m = municipioUsuario();
     return esRol(['devs'])
       || (esRol(['admin', 'alcalde']) && (m == '' ? !tenantEstricto() : resource.data.municipioId == m));
   }
   // Documento sin tenant en modo estricto: solo devs (para repararlo). Corte barato: con tenant no lee la bandera.
   function visibleEnModoEstricto(datos) {
     return municipioDeDoc(datos) != '' || esRol(['devs']) || !tenantEstricto();
   }
   ```
2. `ferias`: `allow get: if leeFeria(feriaId) && visibleEnModoEstricto(resource.data);`,
   `allow list: if listaDelMunicipio();` (actualiza el comentario :1045-1050), y al final del `allow create` (:1053-1055)
   `&& (request.resource.data.get('municipioId', '') != '' || !tenantEstricto())`. `update`/`delete` no cambian.
3. `ferias/{feriaId}/inscripciones/{inscripcionId}` (:1225):
   `allow read: if esRol(['devs', 'admin']) && mismoMunicipioPropio(feriaId) && visibleEnModoEstricto(get(rutaFeria(feriaId)).data);`
4. `inscripciones_publicas` (:1508): `allow list: if listaDelMunicipio();` (`get: true` no cambia).
5. `configuracion/{docId}` (:1758-1772): rama nueva
   `|| (docId == 'tenant' && request.resource.data.keys().hasOnly(['estricto', 'actualizado']) && request.resource.data.estricto is bool)`
   y una línea en el comentario de cabecera del bloque: «`tenant`: `estricto` (bool) — modo estricto de tenant».

Si el emulador no logra probar `resource.data.municipioId == m` contra la consulta (m sale de un `get`), **no
debilites el test**: detente y reporta al arquitecto con el log.

Test nuevo `app/tests/reglas/listadoTenant.rules.test.js` (completo; falla antes: el listado filtrado del admin con
municipio se niega y `configuracion/tenant` no existe):

```js
// app/tests/reglas/listadoTenant.rules.test.js — aceptación vp-listado-ferias-tenant T1; no modificar sin el arquitecto.
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { collection, doc, getDoc, getDocs, orderBy, query, serverTimestamp, setDoc, Timestamp, where } from "firebase/firestore";
import { afterAll, beforeAll, beforeEach, describe, expect, it } from "vitest";
import { crearEntorno } from "../helpers/cierre.js";

let e;
beforeAll(async () => { e = await crearEntorno("listado-tenant"); });
afterAll(async () => { await e?.env.cleanup(); });

const A = "municipio-a";
const ahora = Timestamp.fromMillis(Date.UTC(2026, 10, 7, 12));
beforeEach(async () => {
  await e.limpiar(); // dev/admin/alcalde/vend sin municipio; ferias f1/f2 sin municipio
  await e.sembrar({
    "usuarios/adminA": { uid: "adminA", rol: "admin", activo: true, permisos: ["gestion_ferias"], municipioId: A },
    "usuarios/adminTenant": { uid: "adminTenant", rol: "admin", activo: true, tenantId: A },
    "usuarios/alcaldeA": { uid: "alcaldeA", rol: "alcalde", activo: true, municipioId: A },
    "usuarios/vendA": { uid: "vendA", rol: "vendedor", activo: true, feriasAsignadas: ["feriaA"], municipioId: A },
    "ferias/feriaA": { nombre: "A", activa: true, municipioId: A },
    "ferias/feriaB": { nombre: "B", activa: true, municipioId: "municipio-b" },
    "ferias/feriaA/inscripciones/iA": { estado: "pendiente", creadoEn: ahora },
    "ferias/feriaB/inscripciones/iB": { estado: "pendiente", creadoEn: ahora },
    "ferias/f1/inscripciones/iLegacy": { estado: "pendiente", creadoEn: ahora },
    "inscripciones_publicas/feriaA": { nombre: "A", municipioId: A },
    "inscripciones_publicas/feriaB": { nombre: "B", municipioId: "municipio-b" },
  });
});

const ferias = (uid) => collection(e.db(uid), "ferias");
const delMunicipio = (uid, m) => query(ferias(uid), where("municipioId", "==", m));
const inscripciones = (uid, feriaId) =>
  query(collection(e.db(uid), "ferias", feriaId, "inscripciones"), orderBy("creadoEn", "desc"));
const estricto = (valor = true) => e.sembrar({ "configuracion/tenant": { estricto: valor } });
const ids = (snap) => snap.docs.map((d) => d.id).sort();

describe("listado de ferias acotado por municipio", () => {
  it("admin y alcalde con municipio listan con el filtro propio y reciben solo sus ferias", async () => {
    expect(ids(await assertSucceeds(getDocs(delMunicipio("adminA", A))))).toEqual(["feriaA"]);
    expect(ids(await assertSucceeds(getDocs(delMunicipio("alcaldeA", A))))).toEqual(["feriaA"]);
    // municipioUsuario(): sin municipioId vale tenantId.
    expect(ids(await assertSucceeds(getDocs(delMunicipio("adminTenant", A))))).toEqual(["feriaA"]);
  });

  it("con municipio, sin filtro o con el de otro municipio, el listado se niega", async () => {
    await assertFails(getDocs(ferias("adminA")));
    await assertFails(getDocs(delMunicipio("adminA", "municipio-b")));
    await assertFails(getDocs(ferias("alcaldeA")));
    await assertFails(getDocs(delMunicipio("alcaldeA", "municipio-b")));
  });

  it("compatibilidad: sin municipio y sin modo estricto, admin y alcalde listan sin filtro; devs siempre", async () => {
    await assertSucceeds(getDocs(ferias("admin")));
    await assertSucceeds(getDocs(ferias("alcalde")));
    await assertSucceeds(getDocs(ferias("dev")));
  });

  it("el vendedor no lista ferias, ni con el filtro de su municipio", async () => {
    await assertFails(getDocs(delMunicipio("vendA", A)));
  });

  it("el espejo público sigue el mismo criterio de listado", async () => {
    const espejos = (uid) => collection(e.db(uid), "inscripciones_publicas");
    expect(ids(await assertSucceeds(getDocs(query(espejos("adminA"), where("municipioId", "==", A)))))).toEqual(["feriaA"]);
    await assertFails(getDocs(espejos("adminA")));
    await assertFails(getDocs(query(espejos("adminA"), where("municipioId", "==", "municipio-b"))));
    await assertSucceeds(getDocs(espejos("admin")));
  });
});

describe("inscripciones del panel: solo las del municipio propio", () => {
  it("admin con municipio lee las de su feria y no las de otro municipio", async () => {
    expect(ids(await assertSucceeds(getDocs(inscripciones("adminA", "feriaA"))))).toEqual(["iA"]);
    await assertFails(getDocs(inscripciones("adminA", "feriaB")));
    await assertFails(getDoc(doc(e.db("adminA"), "ferias/feriaB/inscripciones/iB")));
  });

  it("sin modo estricto, las de una feria sin municipio siguen legibles (compatibilidad)", async () => {
    await assertSucceeds(getDocs(inscripciones("adminA", "f1")));
    await assertSucceeds(getDocs(inscripciones("admin", "f1")));
  });
});

describe("modo estricto: configuracion/tenant.estricto", () => {
  it("solo devs escribe la bandera, con forma exacta", async () => {
    await assertSucceeds(setDoc(doc(e.db("dev"), "configuracion/tenant"), { estricto: true, actualizado: serverTimestamp() }));
    await assertFails(setDoc(doc(e.db("adminA"), "configuracion/tenant"), { estricto: false, actualizado: serverTimestamp() }));
    await assertFails(setDoc(doc(e.db("dev"), "configuracion/tenant"), { estricto: "true" }));
    await assertFails(setDoc(doc(e.db("dev"), "configuracion/tenant"), { estricto: true, otro: 1 }));
  });

  it("encendido: sin municipio ya no se lista sin filtro (salvo devs) y el listado filtrado sigue", async () => {
    await estricto();
    await assertFails(getDocs(ferias("admin")));
    await assertFails(getDocs(ferias("alcalde")));
    await assertSucceeds(getDocs(ferias("dev")));
    expect(ids(await assertSucceeds(getDocs(delMunicipio("adminA", A))))).toEqual(["feriaA"]);
  });

  it("encendido: la feria sin municipio y sus inscripciones se niegan a todos menos devs", async () => {
    await estricto();
    await assertFails(getDoc(doc(e.db("adminA"), "ferias/f1")));
    await assertFails(getDoc(doc(e.db("admin"), "ferias/f1")));
    await assertSucceeds(getDoc(doc(e.db("dev"), "ferias/f1")));
    await assertSucceeds(getDoc(doc(e.db("adminA"), "ferias/feriaA")));
    await assertFails(getDocs(inscripciones("admin", "f1")));
    await assertSucceeds(getDocs(inscripciones("dev", "f1")));
    expect(ids(await assertSucceeds(getDocs(inscripciones("adminA", "feriaA"))))).toEqual(["iA"]);
  });

  it("encendido: no se crea una feria sin municipio; con el propio sí", async () => {
    await assertSucceeds(setDoc(doc(e.db("admin"), "ferias", "nuevaCompat"), { nombre: "Nueva", activa: true }));
    await estricto();
    await assertFails(setDoc(doc(e.db("admin"), "ferias", "nuevaSin"), { nombre: "Nueva", activa: true }));
    await assertSucceeds(setDoc(doc(e.db("adminA"), "ferias", "nuevaA"), { nombre: "Nueva", activa: true, municipioId: A }));
  });

  it("apagado explícito (estricto: false) equivale a no tener el documento", async () => {
    await estricto(false);
    await assertSucceeds(getDocs(ferias("admin")));
    await assertSucceeds(getDoc(doc(e.db("admin"), "ferias/f1")));
  });
});
```

Verificación:
- `verificar.sh vp-listado-ferias-tenant 1 --rojo 'cd app && bash /tmp/claude-1000/vp-listado-ferias-tenant/emu-exec.sh firestore "vitest run tests/reglas/listadoTenant.rules.test.js --no-file-parallelism"'` → falla.
- Mismo comando sin `--rojo` → 12 tests verdes.
- `verificar.sh vp-listado-ferias-tenant 1 'bash /tmp/claude-1000/vp-listado-ferias-tenant/comparar-reglas.sh'` →
  `IDENTICAS` (incluye `aislamientoTenant`, `preflightCoherencia` y los de presupuesto: ningún fallo nuevo).

Criterios: los 12 tests verdes; `comparar-reglas.sh` sin fallos nuevos; `git diff e4d90c2 -- app/firestore.rules`
solo toca las 5 zonas descritas (ninguna función del camino de venta).

## Tarea 2 — Preflight: el listado filtrado ya no bloquea y chequeo de modo estricto [front]

Archivos: `app/scripts/preflightDatosReglas.mjs`, `app/tests/unit/preflightDatosReglas.test.js`,
`app/tests/reglas/preflightCoherencia.rules.test.js`, test nuevo `app/tests/unit/preflightTenantEstricto.test.js`.

Contrato:
```js
const COLECCIONES = new Set(["usuarios", "ferias", "inscripciones_publicas"]);
/**
 * @param {{ usuarios?: Doc[], ferias?: Doc[], espejos?: Doc[] }} datos
 * @param {{ estricto?: boolean }} [opciones]  estricto = lo que exigirá `configuracion/tenant.estricto` + FERIAS_TENANT_ESTRICTO
 */
export function validarDatosReglas({ usuarios = [], ferias = [], espejos = [] } = {}, { estricto = false } = {}) {}
```
Cambios de comportamiento (el resto, igual):
- Se elimina el código `listado_ferias_bloqueado`. En su lugar, admin/alcalde activo **con** tenant y al menos una
  feria con `tenantDe(datos) === ""` ⇒ error `ferias_sin_municipio_fuera_del_listado` (`campos: [campoTenant]`): su
  listado filtrado no la traería. `sin_acceso_ferias_con_municipio` no cambia.
- Con `estricto: true`: cada feria con `tenantDe === ""` ⇒ error `("ferias", id, "feria_sin_municipio", ["municipioId"])`;
  cada espejo con `tenantDe === ""` ⇒ `("inscripciones_publicas", id, "espejo_sin_municipio", ["municipioId"])`;
  cada usuario **activo** (cualquier rol, devs incluido: la API estricta no los acepta) con `tenantDe === ""` ⇒
  `("usuarios", id, "usuario_sin_municipio", ["municipioId"])`. Sin `estricto`, `espejos` se ignora. `conteos` no
  cambia de forma.
- CLI: `node scripts/preflightDatosReglas.mjs <projectId> [--estricto]`; con `--estricto` lee también
  `inscripciones_publicas` con máscara `["municipioId", "tenantId"]` y llama con `{ estricto: true }`. Sin la opción, el
  comportamiento del job de CI (`ci-cd.yml:402`) es el de antes salvo el cambio de código de arriba.

Cambios autorizados en tests existentes:
- `tests/unit/preflightDatosReglas.test.js:90-91`: `"usuarios/adm-t:listado_ferias_bloqueado"` y
  `"usuarios/alc-t:listado_ferias_bloqueado"` pasan a `…:ferias_sin_municipio_fuera_del_listado` (el orden con
  `.sort()` se mantiene correcto: reordénalos si el sort lo exige). Nada más.
- `tests/reglas/preflightCoherencia.rules.test.js:28-31`: el `it` pasa a
  ```js
  it("ferias_sin_municipio_fuera_del_listado: el listado acotado de un admin con municipio no trae las ferias sin municipio", async () => {
    await assertFails(getDocs(collection(e.db("adminT"), "ferias")));
    const r = await assertSucceeds(getDocs(query(collection(e.db("adminT"), "ferias"), where("municipioId", "==", "graneros"))));
    expect(r.docs.map((d) => d.id)).toEqual([]);
    await assertSucceeds(getDocs(collection(e.db("admin1"), "ferias")));
  });
  ```
  (agrega `query`, `where` al import de `firebase/firestore` y `expect` al de `vitest`).

Test nuevo (completo; falla antes porque el código nuevo no existe y `adm-t` sigue dando `listado_ferias_bloqueado`):

```js
// app/tests/unit/preflightTenantEstricto.test.js — aceptación vp-listado-ferias-tenant T2; no modificar sin el arquitecto.
import { describe, it, expect } from "vitest";
import { urlColeccion, validarDatosReglas } from "../../scripts/preflightDatosReglas.mjs";

const U = (id, datos) => ({ id, datos });
const F = (id, datos) => ({ id, datos, tipos: {} });
const claves = (lista) => lista.map((p) => `${p.coleccion}/${p.id}:${p.problema}:${p.campos.join(",")}`).sort();
const FERIA_SIN = F("f-sin", { nombre: "A", activa: true });
const FERIA_GRA = F("f-gra", { nombre: "B", activa: true, municipioId: "graneros" });

describe("preflight con listado acotado por municipio", () => {
  it("admin y alcalde con municipio no son error si todas las ferias tienen municipio", () => {
    const r = validarDatosReglas({
      usuarios: [U("adm-t", { rol: "admin", activo: true, municipioId: "graneros" }), U("alc-t", { rol: "alcalde", activo: true, tenantId: "graneros" })],
      ferias: [FERIA_GRA],
    });
    expect(r.errores).toEqual([]);
  });

  it("con una feria sin municipio, el admin con municipio no la vería en su listado", () => {
    const r = validarDatosReglas({
      usuarios: [U("adm-t", { rol: "admin", activo: true, municipioId: "graneros" }), U("alc-t", { rol: "alcalde", activo: true, tenantId: "graneros" })],
      ferias: [FERIA_SIN, FERIA_GRA],
    });
    expect(claves(r.errores)).toEqual([
      "usuarios/adm-t:ferias_sin_municipio_fuera_del_listado:municipioId",
      "usuarios/alc-t:ferias_sin_municipio_fuera_del_listado:tenantId",
    ]);
    expect(JSON.stringify(r)).not.toContain("listado_ferias_bloqueado");
  });
});

describe("preflight en modo estricto", () => {
  const datos = {
    usuarios: [
      U("dev", { rol: "devs", activo: true }),
      U("adm", { rol: "admin", activo: true, municipioId: "graneros" }),
      U("ven", { rol: "vendedor", activo: true, feriasAsignadas: ["f-gra"], municipioId: "" }),
      U("ina", { rol: "admin", activo: false }),
    ],
    ferias: [FERIA_SIN, FERIA_GRA],
    espejos: [F("e-sin", { nombre: "A" }), F("f-gra", { municipioId: "graneros" }), F("e-vacio", { municipioId: "", tenantId: "graneros" })],
  };

  it("ferias, espejos y usuarios activos sin municipio son error; los inactivos no", () => {
    expect(claves(validarDatosReglas(datos, { estricto: true }).errores)).toEqual([
      "ferias/f-sin:feria_sin_municipio:municipioId",
      "inscripciones_publicas/e-sin:espejo_sin_municipio:municipioId",
      "inscripciones_publicas/e-vacio:espejo_sin_municipio:municipioId",
      "usuarios/adm:ferias_sin_municipio_fuera_del_listado:municipioId",
      "usuarios/dev:usuario_sin_municipio:municipioId",
      "usuarios/ven:usuario_sin_municipio:municipioId",
    ]);
  });

  it("sin la opción, los espejos no se miran y la falta de municipio no es error", () => {
    expect(claves(validarDatosReglas(datos).errores)).toEqual([
      "usuarios/adm:ferias_sin_municipio_fuera_del_listado:municipioId",
    ]);
  });

  it("datos completos tras el backfill: modo estricto en verde", () => {
    const r = validarDatosReglas({
      usuarios: [U("dev", { rol: "devs", activo: true, municipioId: "graneros" }), U("adm", { rol: "admin", activo: true, municipioId: "graneros" })],
      ferias: [FERIA_GRA],
      espejos: [F("f-gra", { municipioId: "graneros" })],
    }, { estricto: true });
    expect(r.errores).toEqual([]);
  });

  it("la lectura REST admite el espejo público y sigue rechazando colecciones ajenas", () => {
    expect(urlColeccion("ferias-graneros", "inscripciones_publicas", { campos: ["municipioId", "tenantId"] })).toBe(
      "https://firestore.googleapis.com/v1/projects/ferias-graneros/databases/(default)/documents/inscripciones_publicas?pageSize=300&mask.fieldPaths=municipioId&mask.fieldPaths=tenantId",
    );
    expect(() => urlColeccion("ferias-graneros", "configuracion")).toThrow();
  });
});
```

Verificación:
- `verificar.sh vp-listado-ferias-tenant 2 --rojo 'cd app && npx vitest run tests/unit/preflightTenantEstricto.test.js'` → falla.
- `verificar.sh vp-listado-ferias-tenant 2 'cd app && npx vitest run tests/unit/preflightTenantEstricto.test.js tests/unit/preflightDatosReglas.test.js'` → verde.
- `verificar.sh vp-listado-ferias-tenant 2 'cd app && bash /tmp/claude-1000/vp-listado-ferias-tenant/emu-exec.sh firestore "vitest run tests/reglas/preflightCoherencia.rules.test.js --no-file-parallelism"'` → verde.

Criterios: `grep -rn listado_ferias_bloqueado app/scripts app/tests` vacío; el informe sigue sin imprimir valores.

## Tarea 3 — Panel: toda consulta de listado de ferias va filtrada por el municipio del perfil [front]

Archivos: `app/src/lib/ferias.js`, `app/src/components/GestionFerias.jsx`, `app/src/components/GestionUsuarios.jsx`,
`app/src/hooks/useAuth.js`, test nuevo `app/tests/unit/listadoFeriasTenant.test.js`.

Contratos (en `src/lib/ferias.js`):
```js
/** Mismo criterio que `municipioUsuario()` de las reglas: municipioId manda aunque esté vacío; si no, tenantId. */
export function municipioDeSesion(datosUsuario) {} // → string ("" si no hay o no es texto)

/**
 * Consulta del listado de ferias del panel. Con municipio: `where("municipioId", "==", municipioId)` (lo único que las
 * reglas dejan listar a admin/alcalde con municipio). Sin municipio (""/no texto): la colección sin filtro
 * (compatibilidad; las reglas la niegan en modo estricto).
 * @param {{ collection: Function, query: Function, where: Function }} fs  funciones de firebase/firestore (inyectadas)
 */
export function consultaListadoFerias(db, municipioId, fs) {}
```
Uso:
- `GestionFerias.jsx` `leerTodas`: `getDocs(consultaListadoFerias(db, municipioId, { collection, query, where }))`
  (agrega `query`/`where` al import de `firebase/firestore` si faltan).
- `GestionUsuarios.jsx`: `const { user, rol, nombre, signOut, municipioId } = useAuth();` y en `cargarFerias`
  `getDocs(consultaListadoFerias(db, municipioId, { collection, query, where }))`. Si un comentario de cabecera lista
  los imports del chunk (:36-37), actualízalo.
- `useAuth.js:131`: `setMunicipioId(municipioDeSesion(datosUsuario));` (import desde `../lib/ferias.js`).
- Vendedor: sin cambios (`leerPorId`).

Test nuevo (completo; falla antes porque las funciones no existen y los componentes consultan sin filtro):

```js
// app/tests/unit/listadoFeriasTenant.test.js — aceptación vp-listado-ferias-tenant T3; no modificar sin el arquitecto.
import { describe, it, expect, vi } from "vitest";
import { readFileSync } from "node:fs";
import { spawnSync } from "node:child_process";
import { fileURLToPath } from "node:url";
import { consultaListadoFerias, municipioDeSesion } from "../../src/lib/ferias.js";

const fs = () => ({
  collection: vi.fn((db, nombre) => ({ tipo: "coleccion", db, nombre })),
  where: vi.fn((campo, op, valor) => ({ tipo: "where", campo, op, valor })),
  query: vi.fn((base, ...filtros) => ({ tipo: "query", base, filtros })),
});

describe("consultaListadoFerias", () => {
  it("con municipio filtra por municipioId == el del perfil", () => {
    const f = fs();
    expect(consultaListadoFerias("DB", "municipio-graneros", f)).toEqual({
      tipo: "query",
      base: { tipo: "coleccion", db: "DB", nombre: "ferias" },
      filtros: [{ tipo: "where", campo: "municipioId", op: "==", valor: "municipio-graneros" }],
    });
    expect(f.where).toHaveBeenCalledTimes(1);
  });

  it("sin municipio (compatibilidad) devuelve la colección sin filtro", () => {
    for (const sin of ["", undefined, null, 7]) {
      const f = fs();
      expect(consultaListadoFerias("DB", sin, f)).toEqual({ tipo: "coleccion", db: "DB", nombre: "ferias" });
      expect(f.where).not.toHaveBeenCalled();
      expect(f.query).not.toHaveBeenCalled();
    }
  });
});

describe("municipioDeSesion", () => {
  it("imita a municipioUsuario() de las reglas", () => {
    expect(municipioDeSesion({ municipioId: "m1", tenantId: "m2" })).toBe("m1");
    expect(municipioDeSesion({ municipioId: "", tenantId: "m2" })).toBe("");
    expect(municipioDeSesion({ tenantId: "m2" })).toBe("m2");
    expect(municipioDeSesion({ municipioId: 7 })).toBe("");
    expect(municipioDeSesion({})).toBe("");
    expect(municipioDeSesion(null)).toBe("");
  });
});

describe("el panel lista ferias solo con la consulta acotada", () => {
  const fuente = (ruta) => readFileSync(new URL(`../../src/${ruta}`, import.meta.url), "utf8");

  it.each(["components/GestionFerias.jsx", "components/GestionUsuarios.jsx"])("%s no lista la colección ferias sin filtro", (ruta) => {
    const s = fuente(ruta);
    expect(s).not.toMatch(/getDocs\(\s*collection\(\s*db\s*,\s*["']ferias["']\s*\)\s*\)/);
    expect(s).toMatch(/getDocs\(\s*consultaListadoFerias\(\s*db\s*,\s*municipioId\s*,/);
  });

  it("ningún otro archivo de src lista la colección ferias o el espejo sin filtro", () => {
    const r = spawnSync("git", ["grep", "-nE", "getDocs\\(\\s*collection\\(\\s*db\\s*,\\s*[\"'](ferias|inscripciones_publicas)[\"']\\s*\\)", "--", "src"], {
      cwd: fileURLToPath(new URL("../../", import.meta.url)), encoding: "utf8",
    });
    expect([0, 1]).toContain(r.status); // 1 = sin coincidencias
    expect(r.stdout.trim()).toBe("");
  });

  it("useAuth toma el municipio con el mismo criterio que las reglas", () => {
    expect(fuente("hooks/useAuth.js")).toMatch(/setMunicipioId\(\s*municipioDeSesion\(\s*datosUsuario\s*\)\s*\)/);
  });
});
```
Verificación:
- `verificar.sh vp-listado-ferias-tenant 3 --rojo 'cd app && npx vitest run tests/unit/listadoFeriasTenant.test.js'` → falla.
- `verificar.sh vp-listado-ferias-tenant 3 'cd app && npx vitest run tests/unit/listadoFeriasTenant.test.js tests/unit/gestionFeriasCarga.test.js'` → verde.
- `verificar.sh vp-listado-ferias-tenant 3 'cd app && npm run test:unit'` → 0 fallos.

Criterios: el listado de admin/alcalde con municipio sale filtrado; sin municipio, igual que hoy; mensajes de error
existentes («Error al cargar las ferias») sin cambios; sin índices nuevos.

## Tarea 4 — API: `FERIAS_TENANT_ESTRICTO` rechaza ferias, espejos y usuarios sin tenant [API]

Worktree `/home/cesar/Dev/muni/.worktrees/api-tenant-estricto-20261107`. Archivos: `config/ferias.php`,
`.env.example`, `app/Ferias/FormularioSinFeria.php`, `app/Ferias/AccesoAFeria.php`, `app/Ferias/UsuarioOperativo.php`,
`app/Ferias/Firebase/DirectorioUsuariosFirestore.php`, test nuevo `tests/Unit/Ferias/TenantEstrictoTest.php`.
`PermisosFerias` y `tests/Fakes/*` no se tocan.

Contratos:
- `config/ferias.php` tras `tenant_id`:
  `'tenant_estricto' => VariableDeEntorno::interruptor(env('FERIAS_TENANT_ESTRICTO'), false),` con comentario
  «Modo estricto: rechaza ferias, espejos y usuarios sin municipioId/tenantId. Se enciende después del backfill y del
  preflight --estricto en verde». `.env.example` tras :236: `# FERIAS_TENANT_ESTRICTO=false`.
- `FormularioSinFeria::feriaDelTenant(array ...$documentos): bool`: con `config('ferias.tenant_estricto') === true`,
  un documento sin ningún campo de tenant no nulo (`tenantId`/`municipioId` ausentes o `null`) ⇒ `false`. Lo demás igual.
- `AccesoAFeria::opera(?array $usuario, string $feriaId, ?array $feria = null): bool`: con estricto, tras normalizar
  vacíos a ausentes, usuario sin `municipioId` ni `tenantId` ⇒ `false` (también cuando `$feria === null`; ya no
  hereda `FERIAS_TENANT_ID`), y feria leída sin tenant (`municipioId` y `tenantId` ausentes, `null` o `''`) ⇒ `false`,
  para cualquier rol. Sin estricto, comportamiento idéntico al actual.
- `UsuarioOperativo::desdeFirebase(string $uid, array $documento, ?string $tenantId = null, bool $tenantEstricto = false): ?self`:
  con `$tenantEstricto` y sin tenant declarado (`$documentoTenant === null`) ⇒ `null`.
- `DirectorioUsuariosFirestore::buscar`: pasa `tenantEstricto: config('ferias.tenant_estricto') === true`.

Test nuevo (completo; falla antes: la clave de config no existe y el parámetro con nombre `tenantEstricto` tampoco):

```php
<?php

// tests/Unit/Ferias/TenantEstrictoTest.php — aceptación vp-listado-ferias-tenant T4; no modificar sin el arquitecto.

declare(strict_types=1);

use App\Ferias\AccesoAFeria;
use App\Ferias\Firebase\DirectorioUsuariosFirestore;
use App\Ferias\FormularioSinFeria;
use App\Ferias\UsuarioOperativo;
use Tests\Fakes\RepositorioFeriasEnMemoria;
use Tests\TestCase;

uses(TestCase::class);

beforeEach(function (): void {
    config()->set('ferias.tenant_id', 'municipio-graneros');
});

it('el modo estricto viene apagado por omisión y se lee de FERIAS_TENANT_ESTRICTO como interruptor', function (): void {
    expect(config('ferias.tenant_estricto'))->toBeFalse()
        ->and(file_get_contents(config_path('ferias.php')))
        ->toContain("'tenant_estricto' => VariableDeEntorno::interruptor(env('FERIAS_TENANT_ESTRICTO'), false)")
        ->and(file_get_contents(base_path('.env.example')))->toContain('# FERIAS_TENANT_ESTRICTO=false');
});

it('feriaDelTenant: sin estricto la feria sin tenant pertenece; con estricto no', function (): void {
    config()->set('ferias.tenant_estricto', false);
    expect(FormularioSinFeria::feriaDelTenant(['nombre' => 'A']))->toBeTrue()
        ->and(FormularioSinFeria::feriaDelTenant(['nombre' => 'A'], ['municipioId' => 'municipio-graneros']))->toBeTrue();

    config()->set('ferias.tenant_estricto', true);
    expect(FormularioSinFeria::feriaDelTenant(['nombre' => 'A']))->toBeFalse()
        ->and(FormularioSinFeria::feriaDelTenant(['municipioId' => null, 'tenantId' => null]))->toBeFalse()
        ->and(FormularioSinFeria::feriaDelTenant(['municipioId' => '']))->toBeFalse()
        ->and(FormularioSinFeria::feriaDelTenant(['municipioId' => 'municipio-graneros']))->toBeTrue()
        ->and(FormularioSinFeria::feriaDelTenant(['tenantId' => ' Municipio-Graneros ']))->toBeTrue()
        ->and(FormularioSinFeria::feriaDelTenant(['municipioId' => 'municipio-graneros'], ['nombre' => 'espejo sin tenant']))->toBeFalse()
        ->and(FormularioSinFeria::feriaDelTenant(['municipioId' => 'otro']))->toBeFalse();
});

it('AccesoAFeria: con estricto, ni usuario ni feria sin tenant operan', function (): void {
    $admin = ['rol' => 'admin', 'activo' => true];
    $adminConTenant = $admin + ['municipioId' => 'municipio-graneros'];
    $devsConTenant = ['rol' => 'devs', 'activo' => true, 'tenantId' => 'municipio-graneros'];
    $feriaSin = ['nombre' => 'A'];
    $feriaCon = ['nombre' => 'B', 'municipioId' => 'municipio-graneros'];

    config()->set('ferias.tenant_estricto', false);
    expect(AccesoAFeria::opera($admin, 'f1', $feriaCon))->toBeTrue()
        ->and(AccesoAFeria::opera($adminConTenant, 'f1', $feriaSin))->toBeTrue()
        ->and(AccesoAFeria::opera($admin, 'f1'))->toBeTrue();

    config()->set('ferias.tenant_estricto', true);
    expect(AccesoAFeria::opera($admin, 'f1', $feriaCon))->toBeFalse()
        ->and(AccesoAFeria::opera($admin, 'f1'))->toBeFalse()
        ->and(AccesoAFeria::opera($admin + ['municipioId' => ''], 'f1', $feriaCon))->toBeFalse()
        ->and(AccesoAFeria::opera($adminConTenant, 'f1', $feriaSin))->toBeFalse()
        ->and(AccesoAFeria::opera($adminConTenant, 'f1', ['nombre' => 'C', 'municipioId' => '', 'tenantId' => null]))->toBeFalse()
        ->and(AccesoAFeria::opera($devsConTenant, 'f1', $feriaSin))->toBeFalse()
        ->and(AccesoAFeria::opera($adminConTenant, 'f1', $feriaCon))->toBeTrue()
        ->and(AccesoAFeria::opera($adminConTenant, 'f1'))->toBeTrue()
        ->and(AccesoAFeria::opera($adminConTenant, 'f1', ['nombre' => 'D', 'municipioId' => 'otro']))->toBeFalse();
});

it('UsuarioOperativo: con estricto, un usuario sin tenant no es operativo', function (): void {
    $doc = ['uid' => 'u1', 'rol' => 'admin', 'activo' => true];

    expect(UsuarioOperativo::desdeFirebase('u1', $doc, 'municipio-graneros'))->not->toBeNull()
        ->and(UsuarioOperativo::desdeFirebase('u1', $doc, 'municipio-graneros', tenantEstricto: true))->toBeNull()
        ->and(UsuarioOperativo::desdeFirebase('u1', $doc + ['municipioId' => ''], 'municipio-graneros', tenantEstricto: true))->toBeNull()
        ->and(UsuarioOperativo::desdeFirebase('u1', $doc + ['municipioId' => 'municipio-graneros'], 'municipio-graneros', tenantEstricto: true)?->tenantId)->toBe('municipio-graneros')
        ->and(UsuarioOperativo::desdeFirebase('u1', $doc + ['tenantId' => 'municipio-graneros'], 'municipio-graneros', tenantEstricto: true)?->tenantId)->toBe('municipio-graneros');
});

it('DirectorioUsuariosFirestore aplica la bandera de la config', function (): void {
    $repo = new RepositorioFeriasEnMemoria;
    $repo->usuarios['u-sin'] = ['rol' => 'admin', 'activo' => true];
    $repo->usuarios['u-con'] = ['rol' => 'admin', 'activo' => true, 'municipioId' => 'municipio-graneros'];
    $directorio = new DirectorioUsuariosFirestore($repo);

    config()->set('ferias.tenant_estricto', false);
    expect($directorio->buscar('u-sin'))->not->toBeNull();

    config()->set('ferias.tenant_estricto', true);
    expect($directorio->buscar('u-sin'))->toBeNull()
        ->and($directorio->buscar('u-con'))->not->toBeNull();
});
```
(Si `RepositorioFeriasEnMemoria::usuario()` no inyecta `uid` en el documento, agrega `'uid' => '<id>'` a los dos
documentos sembrados; es el único ajuste permitido.)

Verificación (con el prefijo `cd /home/cesar/Dev/muni/.worktrees/api-tenant-estricto-20261107 && …`):
- `verificar.sh vp-listado-ferias-tenant 4 --rojo '… && ./vendor/bin/pest tests/Unit/Ferias/TenantEstrictoTest.php'` → falla.
- `verificar.sh vp-listado-ferias-tenant 4 '… && ./vendor/bin/pest tests/Unit/Ferias tests/Feature/Ferias tests/Feature/Sanctum'` → verde.
- `verificar.sh vp-listado-ferias-tenant 4 '… && ./vendor/bin/phpstan analyse --memory-limit=2G'` → 0 errores.

Criterios: con `FERIAS_TENANT_ESTRICTO` sin definir, ningún test existente cambia (incluidos
`TenantDelUsuarioTest`, `ConfiguracionFeriaTenantLegadoTest`, `PermisosFeriasContratoTest`).

## Tarea 5 — Verificación final

Front, desde la raíz de `/home/cesar/Dev/muni/.worktrees/vp-listado-tenant-20261107`, todo con
`verificar.sh vp-listado-ferias-tenant final '<cmd>'`:
1. `cd app && npm run test:unit` → 0 fallos.
2. `npm --prefix app/functions run test:unit && bash /tmp/claude-1000/vp-listado-ferias-tenant/funciones-emu.sh` → 0 fallos
   (no se tocó `functions/`; es regresión).
3. `bash /tmp/claude-1000/vp-listado-ferias-tenant/comparar-reglas.sh` → `IDENTICAS` respecto de la línea base de
   `e4d90c2` (los tests nuevos de T1/T2 cuentan como verdes, no como fallos).
4. Build con los rellenos de PR de `ci-cd.yml` (`PUBLIC_*` del job `build` en `pull_request`):
   `cd app && npx astro build && test -f dist/index.html && node scripts/verificarBundle.mjs dist` → OK.
5. `git diff --check e4d90c2..HEAD` vacío; `git diff --stat e4d90c2..HEAD` solo con los archivos de T1-T3.
6. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → salida 0.

API, con `'cd /home/cesar/Dev/muni/.worktrees/api-tenant-estricto-20261107 && …'`:
7. `php artisan test --compact` → 0 fallos; `./vendor/bin/phpstan analyse --memory-limit=2G` → 0 errores.
8. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → salida 0; `git diff --stat 5ea9f0e..HEAD`
   solo con los archivos de T4.

## Orden de puesta en marcha (no lo ejecuta el constructor; queda para el runbook)

1. Integrar esta rama en `release/ferias-front-20261106` y desplegar reglas + hosting (el preflight de CI pasa: hoy
   ningún usuario tiene tenant). Desplegar la API con `FERIAS_TENANT_ESTRICTO` sin definir.
2. Backfill (`vp-backfill-tenant`) **rebasado sobre esta rama** (su simulación importa `validarDatosReglas`; con la
   versión vieja `--aplicar` se niega) y fuera del horario de venta: una pestaña abierta con el perfil anterior
   consulta sin filtro y recibirá «Error al cargar las ferias» hasta recargar.
3. `node scripts/preflightDatosReglas.mjs ferias-graneros --estricto` → 0 errores (ferias, espejos y usuarios activos
   con municipio).
4. Encender: `configuracion/tenant` `{ estricto: true, actualizado }` (devs) y `FERIAS_TENANT_ESTRICTO=true` en la API.
   Reversión: `estricto: false` y quitar la variable.

## Fuera de alcance

- Ejecutar el backfill, desplegar, encender las banderas, push, PR o merges.
- Filtrar por municipio el listado de `usuarios` (`GestionUsuarios`, `GestionFerias.cargarUsuarios`) y la regla
  `allow list` de `usuarios` (deuda: hoy un admin lista todos los usuarios del proyecto).
- `mismoMunicipio`, `operaFeria` y todo el camino de venta (presupuesto de 1.000 expresiones): en modo estricto una
  escritura de venta sobre una feria sin tenant no se corta en las reglas; queda cubierto porque la feria ya no se
  puede leer ni crear sin tenant y el preflight `--estricto` exige que no exista ninguna.
- `update` de `ferias` en modo estricto (quitar el municipio a una feria existente); la API y el preflight lo detectan.
- Pantalla para la bandera `configuracion/tenant` (se escribe desde la consola como las demás de `configuracion`).
- `PermisosFerias` y su contrato de paridad, `tests/Fakes/DirectorioUsuariosFalso.php` y `ArranqueDeProduccion`.
- Índices compuestos (no hacen falta: igualdad sobre un solo campo).

PLAN_LISTO
