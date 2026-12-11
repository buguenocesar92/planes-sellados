# Plan: eliminar feria solo desde el servidor y solo sin historia (slug `eliminar-feria`)

Rama `bugfix/claude-eliminar-feria-20261127`, base `develop` 83a742a5. Rutas relativas a la raíz del repo. Un hook bloquea
encadenar un cambio de directorio con otro comando: usar `env -C`, `git -C` o rutas absolutas. Todo comando con emulador
va con `flock /home/cesar/ai-worktrees/.emu.lock` y acotado a los archivos de este plan. No correr `test:reglas` completo ni `test:funciones` completo.

## Diagnóstico

**Reproducido** contra el emulador (2026-11-27) con un test de reglas temporal: un admin **sin** «Gestión de Ferias»
(`permisos: []`) borró `ferias/feriaA`, que tenía un puesto `vendido`, un comprador, una inscripción y su espejo
público abierto. Después del borrado: el puesto, el comprador y la inscripción seguían en la base, **ningún rol los
podía leer** (ni `devs`: las lecturas exigen que la feria exista) y `inscripciones_publicas/feriaA` seguía con
`abierta: true`. El test de aceptación de la Tarea 2 falla hoy 3 de 4 con «Expected request to fail, but it succeeded».

Causa:

- `app/firestore.rules:1300` — `allow delete: if esRol(['devs']) || (esRol(['admin']) && mismoMunicipioPropio(feriaId));`
  Solo rol y municipio. No pide el permiso `gestion_ferias`, ni código, ni mira si hay ventas.
- `app/src/components/GestionFerias.jsx:1170` y `:1273` — `deleteDoc(doc(db, "ferias", feriaId))` tras un diálogo
  nativo del navegador. El modal de código del admin (`:1162-1166`) es solo interfaz. La nota 7 del propio archivo
  (`:31-33`) ya lo reconoce.
- Firestore no borra en cascada: quedan huérfanas todas las subcolecciones de `app/firestore.rules:1306-1697`
  (`compradores`, `inscripciones` + `privado/contacto`, `ventas_anuladas`, `sin_cobro`, `personas`, `fiscalizaciones`…).
- `docs/deploy-produccion.md:587` («Borrar una feria deja huérfana toda su subcolección») y
  `docs/personas-por-feria.md:62` lo anotan como herencia.

### Diseño elegido

1. **Las reglas niegan el borrado a todo cliente** (`allow delete: if false`). No se intenta expresar «sin vendidos»
   en reglas: una regla no puede consultar subcolecciones.
2. **Callable `adminEliminarFeria`** con el patrón de las demás (`LLAMABLE_ADMIN`, `opcionesAdmin`/`EXIGIR_MFA`, App
   Check de un solo uso, `autorizar()` de `compartido/permisos.js`, bitácora en la transacción).
3. **Permiso: la acción existente `eliminar_feria`** (`app/src/lib/permisos.js`: `devs` y `admin` con
   «Gestión de Ferias»). No se restringe a `devs`: lo que desde #152 es solo de superadmin es la estructura con efecto
   en la venta (matriz, sectores, puestos); aquí la función solo borra ferias que nunca se usaron, y quien puede crear
   una feria por error debe poder quitarla. La tabla de `docs/PERMISOS-POR-ROL.md` no cambia; `permisos.js` no se toca
   (no hace falta `copiarCompartido`). Municipio: el mismo criterio de `operaFeria` que usan las otras callables
   (`autorizar(perfil, "eliminar_feria", { feria, feriaId })`).
4. **Qué es «historia»** (cualquiera impide el borrado, también a `devs`): un puesto o puesto extra en estado
   `vendido`, `anulado` o `bloqueado`; cualquier documento en `compradores`, `inscripciones`, `ventas_anuladas`,
   `sin_cobro`, `personas`, `fiscalizaciones` u `operaciones_venta`; cualquier subcolección que la función no conozca;
   y restos huérfanos (un `inscripciones/{id}/privado/contacto` sin su inscripción: se detecta con
   `listCollections()` + `listDocuments()`, que devuelve documentos «faltantes»). `bloqueado` cuenta porque un bloqueo
   puede tapar un puesto anulado que conserva la venta: se desbloquea primero.
5. **Qué se borra de una feria vacía**: en UNA transacción (que relee perfil y feria y repite las consultas de
   historia: una venta concurrente lee la feria y hace reintentar) la feria, `inscripciones_publicas/{id}` y la
   entrada `feria_eliminada` de la bitácora. Después, fuera de la transacción, `recursiveDelete` de las subcolecciones
   sin personas: `tarifas`, `sectores_versiones`, `operaciones_admin`, `puestos`, `puestos_extra`, `reservas`,
   `cupos_diarios`, `publico`, `contadores`. Se borra primero la feria (compuerta atómica) y después los restos: el
   orden inverso podría dejar una feria viva sin su tarifa. Si la limpieza falla, la feria ya no existe, lo que queda
   no tiene datos de personas, y la respuesta dice `limpiezaCompleta: false` (log `feria_eliminada_limpieza_pendiente`).
   El rastro de tarifas de una feria que nunca vendió se borra a propósito: la bitácora conserva `tarifa_modificada`.
6. **Contrato de errores** (`details.codigo` → estado HTTP): `no_autorizado` (unauthenticated), `sin_permiso`
   (permission-denied), `validacion` (invalid-argument), `no_encontrada` (not-found), `feria_con_historia`
   (failed-precondition, con `details.motivos`), `servicio` (unavailable). El mensaje nombra categorías («tiene
   compradores»), nunca datos. Solicitud: solo `{ feriaId }`. Sin clave de idempotencia: repetir da `no_encontrada`.
7. **Panel**: `ConfirmModal` (ya existe, `role="alertdialog"`, foco en «Cancelar», Esc) en vez del diálogo nativo; el
   rechazo del servidor queda en un aviso `role="alert"` persistente con botón «Cerrar aviso» (un toast dura 3 s y no
   alcanza para leer el motivo). El modal de código del admin se conserva tal cual (fricción de interfaz; la
   autorización real es permiso + MFA + App Check en la función). La bitácora la escribe la función: el navegador deja
   de registrar `feria_eliminada`.

Toda la implementación de referencia de este plan se probó en el worktree y se retiró: integración 21/21, unitarios de
funciones 457/457, panel 8/8 y 45 archivos de tests de la pantalla, reglas 155/155 en los 6 archivos afectados.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **Sí**: Facade.
Patrón: Facade (https://refactoring.guru/es/design-patterns/facade). Regla de conveniencia: «Se aplica cuando necesites una interfaz limitada pero directa a un subsistema complejo.» El borrado toca la feria, ~12 subcolecciones y el espejo público; el panel solo ve una llamada.

- **Facade**: `adminEliminarFeria` es la única puerta del borrado; el panel no conoce subcolecciones ni el espejo.
- **Specification**: «feria sin historia» vive en un lugar (`SUBCOLECCIONES_CON_HISTORIA`, `ESTADOS_PUESTO_CON_HISTORIA`,
  `SUBCOLECCIONES_SIN_HISTORIA` de `ferias/nucleo.js`), lista blanca: lo desconocido cuenta como historia.
- **Functional core, imperative shell** (el del repo): `nucleo.js` puro + handler con dependencias inyectadas.
- **Guard clauses**: sesión → forma → permiso → existencia → municipio → historia, en ese orden.
- No se introduce Strategy/Command ni un «archivador»: archivar es decisión de César (ver Fuera de alcance).

## Tarea 1 — Callable `adminEliminarFeria` (funciones)

Constructor: fable

Archivos a crear:
- `app/functions/src/ferias/nucleo.js`
- `app/functions/src/ferias/eliminarFeria.js`
- `app/functions/tests/unit/eliminarFeria.test.js`
- `app/functions/tests/integracion/adminEliminarFeria.test.js`

Archivos a modificar:
- `app/functions/src/index.js` (import, fábrica y export; añadir una línea al comentario de cabecera).
- **Tests preexistentes que fijan la lista de callables** (cambio exacto abajo):
  `app/functions/tests/unit/guardiaEmulador.test.js` y `app/tests/unit/indexFunciones.test.js`.

Restricciones que imponen tests preexistentes de `index.js` (leen el código fuente):
- `app/functions/tests/unit/reportes.test.js:167` exige exactamente **11** apariciones del texto
  `enforceAppCheck: !enEmulador`: usar `LLAMABLE_ADMIN` y no escribir ese texto de nuevo, tampoco en comentarios.
- `app/functions/tests/unit/autorizacionGuardia.test.js:19-25` exige igual número de `onCall(` que de
  `= crear[A-Z]…(`: exactamente una asignación `= crearEliminarFeria(` y un `onCall(` nuevos (no escribir `onCall(`
  en comentarios). El mismo test (`:12-18`) exige que el archivo con `export function crearEliminarFeria(` importe
  `../../compartido/permisos.js` y llame a `autorizar(`.

Cambio en `app/functions/src/index.js` y en los dos tests preexistentes (diff validado):

```diff
diff --git a/app/functions/src/index.js b/app/functions/src/index.js
index 3949b86f..594b71a2 100644
--- a/app/functions/src/index.js
+++ b/app/functions/src/index.js
@@ -63,6 +63,7 @@ import { crearAdminGuardarSectores } from "./sectores/guardarSectores.js";
 import { crearAdminBloqueo } from "./bloqueo/callables.js";
 import { crearGuardarPlantilla } from "./plantillas/guardarPlantilla.js";
 import { crearCrearFeriaDesdePlantilla } from "./plantillas/crearFeriaDesdePlantilla.js";
+import { crearEliminarFeria } from "./ferias/eliminarFeria.js";
 import { crearBitacoraConsultar } from "./bitacora/consultar.js";
 import { crearBitacoraExportar } from "./bitacora/exportar.js";
 import { crearReporteVentas, crearReporteExportar } from "./reportes/reportes.js";
@@ -154,6 +155,13 @@ const crearFeria = crearCrearFeriaDesdePlantilla({
 export const adminGuardarPlantilla = onCall(LLAMABLE_ADMIN, (request) => guardar(request));
 export const adminCrearFeriaDesdePlantilla = onCall(LLAMABLE_ADMIN, (request) => crearFeria(request));
 
+// Eliminar feria: las reglas niegan el borrado al navegador; esta función solo borra ferias sin historia
+// (sin ventas, compradores ni inscripciones), con su espejo público y su bitácora.
+const eliminarFeria = crearEliminarFeria({
+  db, FieldValue, HttpsError, log: logger, opciones: opcionesAdmin,
+});
+export const adminEliminarFeria = onCall(LLAMABLE_ADMIN, (request) => eliminarFeria(request));
+
 // Bloqueo administrativo de puestos: el estado `bloqueado` lo escriben y lo quitan solo estas funciones.
 const dependenciasBloqueo = { db, FieldValue, HttpsError, log: logger, opciones: opcionesAdmin };
 const { preverificar: preverificarBloqueo } = crearAdminBloqueo(dependenciasBloqueo);
diff --git a/app/functions/tests/unit/guardiaEmulador.test.js b/app/functions/tests/unit/guardiaEmulador.test.js
index 12343f22..3c132403 100644
--- a/app/functions/tests/unit/guardiaEmulador.test.js
+++ b/app/functions/tests/unit/guardiaEmulador.test.js
@@ -15,12 +15,12 @@ vi.mock("firebase-functions/v2/https", () => ({
 const LLAMABLES = [
   "registrarVenta", "adminGuardarUsuario", "adminGuardarEquivalencias", "adminGuardarSectores",
   "adminGuardarPlantilla", "adminCrearFeriaDesdePlantilla", "bitacoraConsultar", "bitacoraExportar",
-  "reporteVentas", "reporteExportar", "verificarCorreoPropio", "sesionPropia",
+  "reporteVentas", "reporteExportar", "verificarCorreoPropio", "sesionPropia", "adminEliminarFeria",
 ];
 // Administración y exportación: App Check con protección de repetición (consumeAppCheckToken).
 const CONSUMEN_TOKEN = [
   "adminGuardarUsuario", "adminGuardarEquivalencias", "adminGuardarSectores",
-  "adminGuardarPlantilla", "adminCrearFeriaDesdePlantilla", "bitacoraExportar", "reporteExportar",
+  "adminGuardarPlantilla", "adminCrearFeriaDesdePlantilla", "bitacoraExportar", "reporteExportar", "adminEliminarFeria",
   // B-2: la consulta de reportes también (App Check estricto para el alcalde, que no tiene segundo factor).
   "reporteVentas",
   // Autorreparación del correo verificado: mismas opciones de App Check que adminGuardarUsuario.
diff --git a/app/tests/unit/indexFunciones.test.js b/app/tests/unit/indexFunciones.test.js
index ee9ca78c..8d2923db 100644
--- a/app/tests/unit/indexFunciones.test.js
+++ b/app/tests/unit/indexFunciones.test.js
@@ -13,7 +13,7 @@ describe("index.js de las funciones", () => {
     expect(veces("const db = ")).toBeLessThanOrEqual(1);
   });
   it("exporta cada función una sola vez, con región fija y App Check", () => {
-    for (const n of ["registrarVenta", "adminGuardarUsuario", "adminGuardarEquivalencias", "adminGuardarSectores", "adminPreverificarBloqueo", "adminBloquearPuestos", "adminDesbloquearPuestos", "adminRecalcularGrillaSectores"]) {
+    for (const n of ["registrarVenta", "adminGuardarUsuario", "adminGuardarEquivalencias", "adminGuardarSectores", "adminPreverificarBloqueo", "adminBloquearPuestos", "adminDesbloquearPuestos", "adminRecalcularGrillaSectores", "adminEliminarFeria"]) {
       expect(veces(`export const ${n} = onCall(`), n).toBe(1);
     }
     expect(idx).not.toMatch(/enforceAppCheck:\s*false/);
@@ -27,6 +27,10 @@ describe("index.js de las funciones", () => {
     expect(idx).toContain("export const adminRecalcularGrillaSectores = onCall(LLAMABLE_ADMIN,");
     expect(idx).toMatch(/LLAMABLE_ADMIN = \{\s*region: REGION, enforceAppCheck: !enEmulador, consumeAppCheckToken: !enEmulador/);
   });
+  it("adminEliminarFeria usa las opciones de las callables administrativas (App Check de un solo uso) y el MFA común", () => {
+    expect(idx).toContain("export const adminEliminarFeria = onCall(LLAMABLE_ADMIN,");
+    expect(idx).toMatch(/const eliminarFeria = crearEliminarFeria\(\{\s*db, FieldValue, HttpsError, log: logger, opciones: opcionesAdmin,\s*\}\);/);
+  });
   it("sin marcadores de conflicto", () => {
     expect(idx).not.toMatch(/^(<{7}|>{7}|={7})/m);
   });
```

Implementación de referencia validada — `app/functions/src/ferias/nucleo.js`:

```js
// Núcleo puro de la callable `adminEliminarFeria` (sin Firebase ni efectos).
//
// Sesión, forma de la solicitud, qué cuenta como «historia» de una feria y traducción de errores.
// Los errores propios llevan `codigo` y NUNCA `code`: dentro de una transacción de Firestore un
// error con `code` podría confundirse con uno reintentable del SDK.
//
// Datos personales (Ley 21.719): ningún mensaje lleva datos de compradores ni de inscritos; como
// mucho nombra QUÉ tipo de datos impide el borrado.

export const ESTADO_HTTP_ELIMINAR = Object.freeze({
  no_autorizado: "unauthenticated",
  sin_permiso: "permission-denied",
  validacion: "invalid-argument",
  no_encontrada: "not-found",
  feria_con_historia: "failed-precondition",
  servicio: "unavailable",
});

export const MENSAJES_ELIMINAR = Object.freeze({
  no_autorizado: "Inicia sesión para eliminar ferias.",
  sin_permiso: "No tienes permiso para eliminar esta feria.",
  validacion: "Los datos no son válidos.",
  no_encontrada: "La feria no existe o ya fue eliminada.",
  feria_con_historia: "No se puede eliminar la feria porque tiene datos asociados. Desactívala para dejar de usarla.",
  servicio: "El servicio no está disponible. Intenta de nuevo en unos minutos.",
});

/** Subcolecciones que se borran junto con una feria vacía: configuración y rastro técnico, sin personas. */
export const SUBCOLECCIONES_SIN_HISTORIA = Object.freeze([
  "tarifas", "sectores_versiones", "operaciones_admin", "puestos", "puestos_extra", "reservas", "cupos_diarios", "publico", "contadores",
]);

/** Subcolecciones cuyo solo contenido impide el borrado: ventas, personas e inscripciones. */
export const SUBCOLECCIONES_CON_HISTORIA = Object.freeze([
  "compradores", "inscripciones", "ventas_anuladas", "sin_cobro", "personas", "fiscalizaciones", "operaciones_venta",
]);

/** Un puesto (normal o extra) en uno de estos estados impide el borrado. */
export const ESTADOS_PUESTO_CON_HISTORIA = Object.freeze(["vendido", "anulado", "bloqueado"]);

const ETIQUETAS_MOTIVO = Object.freeze({
  puestos: "puestos vendidos, anulados o bloqueados",
  compradores: "compradores",
  inscripciones: "inscripciones",
  ventas_anuladas: "ventas anuladas",
  sin_cobro: "ventas sin cobro",
  personas: "fichas de personas",
  fiscalizaciones: "fiscalizaciones",
  operaciones_venta: "ventas registradas",
});
const OTROS = "otros datos asociados";

export class ErrorEliminarFeria extends Error {
  constructor(codigo, mensaje = MENSAJES_ELIMINAR[codigo], detalles = {}) {
    super(mensaje);
    this.name = "ErrorEliminarFeria";
    this.codigo = codigo;
    this.detalles = detalles;
  }
}

const CLAVES = ["feriaId"];
const FERIA_ID = /^[A-Za-z0-9_-]{1,128}$/;
const ID_COLECCION = /^[a-z][a-z0-9_]{0,63}$/;

const esObjetoPlano = (v) => {
  if (v === null || typeof v !== "object" || Array.isArray(v)) return false;
  const proto = Object.getPrototypeOf(v);
  return proto === Object.prototype || proto === null;
};

/** Sesión, App Check y segundo factor. Devuelve `{ uid, email }` del token. */
export function verificarSesionAdmin(request, { exigirMfa, exigirAppCheck }) {
  const auth = request?.auth;
  if (typeof auth?.uid !== "string" || auth.uid === "") throw new ErrorEliminarFeria("no_autorizado");
  if (exigirAppCheck && !request.app) {
    throw new ErrorEliminarFeria("no_autorizado", "La aplicación no pudo verificarse. Recarga la página.");
  }
  if (exigirAppCheck && request.app?.alreadyConsumed === true) {
    throw new ErrorEliminarFeria("no_autorizado", "La aplicación no pudo verificarse. Recarga la página.");
  }
  if (exigirMfa && !auth.token?.firebase?.sign_in_second_factor) {
    throw new ErrorEliminarFeria("no_autorizado", "Se requiere verificación en dos pasos para eliminar ferias.");
  }
  return { uid: auth.uid, email: auth.token?.email ?? null };
}

/** Forma exacta de la solicitud: solo `feriaId`. */
export function validarSolicitud(data) {
  if (!esObjetoPlano(data)) throw new ErrorEliminarFeria("validacion");
  for (const clave of Object.keys(data)) {
    if (!CLAVES.includes(clave)) throw new ErrorEliminarFeria("validacion");
  }
  if (typeof data.feriaId !== "string" || !FERIA_ID.test(data.feriaId)) {
    throw new ErrorEliminarFeria("validacion", "Dato no válido en la solicitud: feriaId.");
  }
  return { feriaId: data.feriaId };
}

/** Motivos únicos: primero los conocidos, en orden fijo; después los ids de colecciones no reconocidas. */
export function motivosOrdenados(motivos) {
  const vistos = new Set((Array.isArray(motivos) ? motivos : []).filter((m) => typeof m === "string" && ID_COLECCION.test(m)));
  const conocidos = Object.keys(ETIQUETAS_MOTIVO).filter((m) => vistos.has(m));
  const otros = [...vistos].filter((m) => !Object.hasOwn(ETIQUETAS_MOTIVO, m)).sort();
  return [...conocidos, ...otros];
}

/** «No se puede eliminar la feria porque tiene A, B y C. Desactívala…»: categorías, nunca datos. */
export function mensajeConHistoria(motivos) {
  const ordenados = motivosOrdenados(motivos);
  const etiquetas = [...new Set(ordenados.map((m) => ETIQUETAS_MOTIVO[m] ?? OTROS))];
  if (etiquetas.length === 0) return MENSAJES_ELIMINAR.feria_con_historia;
  const lista = etiquetas.length === 1 ? etiquetas[0] : `${etiquetas.slice(0, -1).join(", ")} y ${etiquetas.at(-1)}`;
  return `No se puede eliminar la feria porque tiene ${lista}. Desactívala para dejar de usarla.`;
}

/** El rechazo de una feria con historia, con sus motivos en `detalles.motivos`. */
export function errorConHistoria(motivos) {
  return new ErrorEliminarFeria("feria_con_historia", mensajeConHistoria(motivos), { motivos: motivosOrdenados(motivos) });
}

/** `ErrorEliminarFeria` → su estado y `details.codigo` (+ `motivos`); cualquier otro → «servicio», sin su mensaje. */
export function aHttpsErrorEliminar(error, HttpsError) {
  if (error instanceof ErrorEliminarFeria && ESTADO_HTTP_ELIMINAR[error.codigo]) {
    const motivos = Array.isArray(error.detalles?.motivos) ? { motivos: error.detalles.motivos } : {};
    return new HttpsError(ESTADO_HTTP_ELIMINAR[error.codigo], error.message, { codigo: error.codigo, ...motivos });
  }
  return new HttpsError("unavailable", MENSAJES_ELIMINAR.servicio, { codigo: "servicio" });
}
```

Implementación de referencia validada — `app/functions/src/ferias/eliminarFeria.js`:

```js
// Handler de la Cloud Function `adminEliminarFeria` (capa con efectos).
//
// Sin imports de la plataforma: las dependencias llegan por parámetro. Solo borra ferias SIN historia
// (sin ventas, compradores, inscripciones ni puestos vendidos, anulados o bloqueados). La feria, su
// espejo público y la bitácora van en UNA transacción que vuelve a comprobar la historia; lo que
// queda (configuración y rastro técnico, sin personas) se limpia después.
// Los logs llevan solo la feria, el uid y el código: nunca nombres ni datos de personas.
import { autorizar } from "../../compartido/permisos.js";
import { documentoHistorial } from "../plantillas/nucleo.js";
import * as N from "./nucleo.js";

const datosDe = (snap) => (snap.exists ? snap.data() : null);

// Primero el rol y el permiso: quien no los tiene no averigua si la feria existe. Después el municipio.
function autorizarEliminacion(perfil, feria, feriaId) {
  if (!autorizar(perfil, "eliminar_feria").permitido) throw new N.ErrorEliminarFeria("sin_permiso");
  if (!feria) throw new N.ErrorEliminarFeria("no_encontrada");
  if (!autorizar(perfil, "eliminar_feria", { feria, feriaId }).permitido) throw new N.ErrorEliminarFeria("sin_permiso");
}

export function crearEliminarFeria({ db, FieldValue, HttpsError, log, opciones }) {
  return async function eliminarFeria(request) {
    let uid = null;
    let feriaId = null;
    try {
      // 1. Sesión, App Check y segundo factor: antes de leer nada.
      const sesion = N.verificarSesionAdmin(request, opciones());
      uid = sesion.uid;
      ({ feriaId } = N.validarSolicitud(request?.data));
      const perfilRef = db.doc(`usuarios/${uid}`);
      const feriaRef = db.doc(`ferias/${feriaId}`);

      // 2. Permiso y municipio, antes de mirar el contenido de la feria.
      const [perfilPrevio, feriaPrevia] = await db.getAll(perfilRef, feriaRef);
      autorizarEliminacion(datosDe(perfilPrevio), datosDe(feriaPrevia), feriaId);

      // 3. Subcolecciones que la limpieza no borra: cualquier documento (o resto huérfano, como un
      //    `inscripciones/{id}/privado/contacto` sin su inscripción) impide el borrado. Se anotan y
      //    se rechazan en el paso 4, junto con los demás motivos.
      const previos = [];
      for (const coleccion of await feriaRef.listCollections()) {
        if (N.SUBCOLECCIONES_SIN_HISTORIA.includes(coleccion.id)) continue;
        const conDocumentos = !(await coleccion.select().limit(1).get()).empty;
        if (conDocumentos || (await coleccion.listDocuments()).length > 0) previos.push(coleccion.id);
      }

      // 4. La transacción vuelve a leer perfil y feria y a comprobar la historia: una venta o una
      //    inscripción que entre a la vez hace reintentar, y el reintento rechaza.
      await db.runTransaction(async (tx) => {
        const [perfilSnap, feriaSnap] = await tx.getAll(perfilRef, feriaRef);
        const perfil = datosDe(perfilSnap);
        const feria = datosDe(feriaSnap);
        autorizarEliminacion(perfil, feria, feriaId);
        const consultas = [
          ...["puestos", "puestos_extra"].map((c) => ["puestos",
            feriaRef.collection(c).where("estado", "in", [...N.ESTADOS_PUESTO_CON_HISTORIA]).select().limit(1)]),
          ...N.SUBCOLECCIONES_CON_HISTORIA.map((c) => [c, feriaRef.collection(c).select().limit(1)]),
        ];
        const snaps = await Promise.all(consultas.map(([, consulta]) => tx.get(consulta)));
        // Todos los motivos juntos (los del paso 3 y los de esta lectura): el panel los muestra de una vez.
        const motivos = [...previos, ...consultas.filter((_, i) => !snaps[i].empty).map(([motivo]) => motivo)];
        if (motivos.length > 0) throw N.errorConHistoria(motivos);

        const marca = FieldValue.serverTimestamp();
        const nombre = typeof feria.nombre === "string" && feria.nombre !== "" ? feria.nombre : "Sin nombre";
        tx.delete(feriaRef);
        tx.delete(db.doc(`inscripciones_publicas/${feriaId}`));
        tx.create(db.collection("historial").doc(), documentoHistorial({
          tipo: "feria_eliminada",
          descripcion: `Feria "${nombre}" eliminada`,
          perfil,
          uid,
          email: perfil.email ?? sesion.email ?? "",
          detalles: { feriaId, feriaNombre: nombre },
          marca,
        }));
      }, { maxAttempts: 5 });

      // 5. Limpieza de lo que no tiene historia. Si falla, la feria ya no existe y lo que queda no
      //    lleva datos de personas: se avisa en el log y en la respuesta, no se revierte nada.
      let limpiezaCompleta = true;
      try {
        for (const nombre of N.SUBCOLECCIONES_SIN_HISTORIA) await db.recursiveDelete(feriaRef.collection(nombre));
      } catch (error) {
        limpiezaCompleta = false;
        log.error("feria_eliminada_limpieza_pendiente", { feriaId, uid, tipo: error?.name ?? "desconocido" });
      }
      log.info("feria_eliminada", { feriaId, uid, limpiezaCompleta });
      return { ok: true, feriaId, limpiezaCompleta };
    } catch (error) {
      // Nunca el mensaje ni el cuerpo de la solicitud.
      if (error instanceof N.ErrorEliminarFeria) {
        log.warn("feria_eliminar_rechazada", { codigo: error.codigo, feriaId, uid, motivos: error.detalles?.motivos ?? null });
      } else {
        log.error("feria_eliminar_error", { feriaId, uid, tipo: error?.name ?? "desconocido", codigoFirestore: error?.code ?? null });
      }
      throw N.aHttpsErrorEliminar(error, HttpsError);
    }
  };
}
```

Test de aceptación — `app/functions/tests/unit/eliminarFeria.test.js`:

```js
// Núcleo puro de `adminEliminarFeria`: sesión, forma de la solicitud, motivos y traducción de errores.
import { describe, it, expect } from "vitest";
import {
  ESTADO_HTTP_ELIMINAR, MENSAJES_ELIMINAR, SUBCOLECCIONES_SIN_HISTORIA, SUBCOLECCIONES_CON_HISTORIA, ESTADOS_PUESTO_CON_HISTORIA,
  ErrorEliminarFeria, verificarSesionAdmin, validarSolicitud, motivosOrdenados, mensajeConHistoria, errorConHistoria, aHttpsErrorEliminar,
} from "../../src/ferias/nucleo.js";

class H extends Error { constructor(code, message, details) { super(message); this.code = code; this.details = details; } }
const sesion = ({ mfa = true, app = { appId: "x" }, uid = "u1" } = {}) => ({
  auth: uid === null ? undefined : { uid, token: { email: "u1@prueba.invalid", firebase: mfa ? { sign_in_second_factor: "phone" } : {} } },
  app: app ?? undefined,
});
const ESTRICTO = { exigirMfa: true, exigirAppCheck: true };
const codigo = (fn) => { try { fn(); return "ok"; } catch (e) { return e instanceof ErrorEliminarFeria ? e.codigo : `otro:${e?.message}`; } };

describe("verificarSesionAdmin", () => {
  it("devuelve uid y correo con sesión, App Check y segundo factor", () => {
    expect(verificarSesionAdmin(sesion(), ESTRICTO)).toEqual({ uid: "u1", email: "u1@prueba.invalid" });
  });
  it("rechaza sin sesión, sin App Check, con el token ya consumido y sin segundo factor", () => {
    expect(codigo(() => verificarSesionAdmin(sesion({ uid: null }), ESTRICTO))).toBe("no_autorizado");
    expect(codigo(() => verificarSesionAdmin(sesion({ app: null }), ESTRICTO))).toBe("no_autorizado");
    expect(codigo(() => verificarSesionAdmin(sesion({ app: { alreadyConsumed: true } }), ESTRICTO))).toBe("no_autorizado");
    expect(codigo(() => verificarSesionAdmin(sesion({ mfa: false }), ESTRICTO))).toBe("no_autorizado");
  });
  it("en el emulador (sin exigir App Check ni MFA) basta la sesión", () => {
    expect(verificarSesionAdmin(sesion({ mfa: false, app: null }), { exigirMfa: false, exigirAppCheck: false }).uid).toBe("u1");
  });
});

describe("validarSolicitud", () => {
  it("acepta solo { feriaId } con forma de id", () => {
    expect(validarSolicitud({ feriaId: "k7Xq2MvB9pL4nR8tY3wZ" })).toEqual({ feriaId: "k7Xq2MvB9pL4nR8tY3wZ" });
  });
  it.each([
    ["nada", undefined], ["una lista", ["f1"]], ["sin feriaId", {}], ["feriaId vacío", { feriaId: "" }],
    ["feriaId con ruta", { feriaId: "f1/puestos/p1" }], ["feriaId no texto", { feriaId: 7 }],
    ["clave extra", { feriaId: "f1", forzar: true }], ["feriaId de 129 caracteres", { feriaId: "a".repeat(129) }],
  ])("rechaza %s", (_n, data) => {
    expect(codigo(() => validarSolicitud(data))).toBe("validacion");
  });
});

describe("historia de la feria", () => {
  it("las listas de subcolecciones no se pisan y cubren las que tienen personas", () => {
    for (const c of SUBCOLECCIONES_CON_HISTORIA) expect(SUBCOLECCIONES_SIN_HISTORIA, c).not.toContain(c);
    for (const c of ["compradores", "inscripciones", "ventas_anuladas", "sin_cobro", "personas", "fiscalizaciones", "operaciones_venta"]) {
      expect(SUBCOLECCIONES_CON_HISTORIA, c).toContain(c);
    }
    expect([...ESTADOS_PUESTO_CON_HISTORIA].sort()).toEqual(["anulado", "bloqueado", "vendido"]);
  });
  it("motivosOrdenados quita repetidos y valores raros, y ordena: conocidos primero", () => {
    expect(motivosOrdenados(["inscripciones", "puestos", "zeta", "puestos", "compradores", "Cosa Rara", 7, "alfa"]))
      .toEqual(["puestos", "compradores", "inscripciones", "alfa", "zeta"]);
    expect(motivosOrdenados(null)).toEqual([]);
  });
  it("el mensaje nombra categorías, nunca ids ni datos", () => {
    expect(mensajeConHistoria(["puestos"])).toBe("No se puede eliminar la feria porque tiene puestos vendidos, anulados o bloqueados. Desactívala para dejar de usarla.");
    expect(mensajeConHistoria(["inscripciones", "compradores", "puestos"]))
      .toBe("No se puede eliminar la feria porque tiene puestos vendidos, anulados o bloqueados, compradores y inscripciones. Desactívala para dejar de usarla.");
    expect(mensajeConHistoria(["coleccion_nueva", "otra_mas"])).toBe("No se puede eliminar la feria porque tiene otros datos asociados. Desactívala para dejar de usarla.");
    expect(mensajeConHistoria([])).toBe(MENSAJES_ELIMINAR.feria_con_historia);
  });
  it("errorConHistoria lleva el código y los motivos ordenados", () => {
    const e = errorConHistoria(["inscripciones", "puestos"]);
    expect(e).toBeInstanceOf(ErrorEliminarFeria);
    expect(e.codigo).toBe("feria_con_historia");
    expect(e.detalles).toEqual({ motivos: ["puestos", "inscripciones"] });
    expect(e.code).toBeUndefined();
  });
});

describe("aHttpsErrorEliminar", () => {
  it("cada código del contrato sale con su estado y details.codigo", () => {
    for (const [c, estado] of Object.entries(ESTADO_HTTP_ELIMINAR)) {
      const s = aHttpsErrorEliminar(new ErrorEliminarFeria(c), H);
      expect([s.code, s.message, s.details.codigo], c).toEqual([estado, MENSAJES_ELIMINAR[c], c]);
    }
    expect(ESTADO_HTTP_ELIMINAR.feria_con_historia).toBe("failed-precondition");
  });
  it("feria_con_historia viaja con sus motivos", () => {
    const s = aHttpsErrorEliminar(errorConHistoria(["compradores"]), H);
    expect(s.details).toEqual({ codigo: "feria_con_historia", motivos: ["compradores"] });
  });
  it("un error cualquiera sale como «servicio», sin su mensaje", () => {
    const s = aHttpsErrorEliminar(new Error("detalle interno con datos"), H);
    expect([s.code, s.message, s.details]).toEqual(["unavailable", MENSAJES_ELIMINAR.servicio, { codigo: "servicio" }]);
  });
});
```

Test de aceptación — `app/functions/tests/integracion/adminEliminarFeria.test.js`:

```js
// `adminEliminarFeria` contra el emulador: solo se borran ferias sin historia, con permiso y del municipio.
import { describe, it, expect, beforeEach } from "vitest";
import { FieldValue } from "firebase-admin/firestore";
import { HttpsError } from "firebase-functions/v2/https";
import { db, limpiarFirestore, sembrar, leer, peticion, codigoDe } from "./entorno.js";
import { crearEliminarFeria } from "../../src/ferias/eliminarFeria.js";
import { SUBCOLECCIONES_SIN_HISTORIA } from "../../src/ferias/nucleo.js";

const PII = ["Persona Sintética", "12.345.678-5", "123456785", "+56 9 1234 5678", "persona@prueba.invalid"];
const VENTA = { nombrePersona: "Persona Sintética", rut: "12.345.678-5", telefono: "+56 9 1234 5678", ventaId: "v1", montoVenta: 5000 };
const USUARIOS = {
  devs: { rol: "devs", activo: true, nombre: "Dev", email: "devs@prueba.invalid" },
  gestor: { rol: "admin", activo: true, permisos: ["gestion_ferias"], municipioId: "graneros", nombre: "Gestora", email: "gestor@prueba.invalid" },
  sinPermiso: { rol: "admin", activo: true, permisos: ["ventas", "historial"], municipioId: "graneros", nombre: "Sin Permiso", email: "sp@prueba.invalid" },
  otroTenant: { rol: "admin", activo: true, permisos: ["gestion_ferias"], municipioId: "rancagua", nombre: "Otro", email: "otro@prueba.invalid" },
  inactivo: { rol: "admin", activo: false, permisos: ["gestion_ferias"], municipioId: "graneros", nombre: "Inactiva", email: "in@prueba.invalid" },
  vend: { rol: "vendedor", activo: true, feriasAsignadas: ["vacia"], nombre: "Vend", email: "vend@prueba.invalid" },
};
const FERIA = (nombre) => ({ nombre, activa: false, municipioId: "graneros", tarifaVersion: 1, sectores: [{ nombre: "Sector Molino", totalPuestos: 10 }] });
// Lo que tiene una feria recién configurada y nunca usada: nada de personas.
const RESTOS_SIN_HISTORIA = {
  "tarifas/1": { version: 1 },
  "sectores_versiones/1": { version: 1 },
  "operaciones_admin/op1": { tipo: "guardar_sectores" },
  "puestos/molino_2": { numero: 2, sector: "Sector Molino", estado: "disponible" },
  "puestos_extra/molino_11": { numero: 11, sector: "Sector Molino", estado: "disponible", esExtra: true },
  "reservas/molino_3": { uid: "vend", expira: new Date(Date.now() + 300000) },
  "cupos_diarios/2026-12-07": { vendidos: 0 },
  "publico/resumen": { puestos: { total: 10, vendidos: 0 } },
  "contadores/inscripciones": { total: 0 },
};

async function sembrarTodo() {
  await limpiarFirestore();
  const docs = {
    "ferias/vacia": FERIA("Feria de prueba"),
    "ferias/usada": { ...FERIA("Feria usada"), activa: true },
    "inscripciones_publicas/vacia": { nombre: "Feria de prueba", activa: false, abierta: false, municipioId: "graneros" },
    "inscripciones_publicas/usada": { nombre: "Feria usada", activa: true, abierta: true, municipioId: "graneros" },
    "ferias/usada/puestos/molino_1": { numero: 1, sector: "Sector Molino", estado: "vendido", venta: VENTA },
    "ferias/usada/compradores/puestos_molino_1": { nombrePersona: "Persona Sintética", rutId: "123456785" },
    "ferias/usada/inscripciones/i1": { estado: "asignado", nombrePersona: "Persona Sintética" },
  };
  for (const [uid, datos] of Object.entries(USUARIOS)) docs[`usuarios/${uid}`] = { uid, ...datos };
  for (const [ruta, datos] of Object.entries(RESTOS_SIN_HISTORIA)) docs[`ferias/vacia/${ruta}`] = datos;
  await sembrar(docs);
}
function manejador({ exigirMfa = true, exigirAppCheck = true, registros = [], db: dbUsado = db } = {}) {
  const log = { info: (...a) => registros.push(["info", ...a]), warn: (...a) => registros.push(["warn", ...a]), error: (...a) => registros.push(["error", ...a]) };
  return crearEliminarFeria({ db: dbUsado, FieldValue, HttpsError, log, opciones: () => ({ exigirMfa, exigirAppCheck }) });
}
const eliminar = (uid, feriaId = "vacia", extra = {}) => manejador(extra.opciones).call(null, peticion({ uid, data: { feriaId }, ...extra.peticion }));
const historial = async () => (await db.collection("historial").get()).docs.map((d) => d.data());
const tamano = async (ruta) => (await db.collection(ruta).get()).size;
const rechazo = async (promesa) => { try { await promesa; return null; } catch (e) { return e; } };

describe("adminEliminarFeria (emulador)", () => {
  beforeEach(sembrarTodo);

  it("una feria sin historia se borra con su espejo público y sus subcolecciones, y queda en la bitácora", async () => {
    const registros = [];
    const r = await manejador({ registros })(peticion({ uid: "gestor", data: { feriaId: "vacia" } }));
    expect(r).toEqual({ ok: true, feriaId: "vacia", limpiezaCompleta: true });
    expect(await leer("ferias/vacia")).toBeNull();
    expect(await leer("inscripciones_publicas/vacia")).toBeNull();
    for (const sub of SUBCOLECCIONES_SIN_HISTORIA) expect(await tamano(`ferias/vacia/${sub}`), sub).toBe(0);
    expect(await db.doc("ferias/vacia").listCollections()).toEqual([]);

    const entradas = await historial();
    expect(entradas).toHaveLength(1);
    expect(entradas[0]).toMatchObject({
      tipo: "feria_eliminada", descripcion: 'Feria "Feria de prueba" eliminada', usuarioUid: "gestor",
      usuarioEmail: "gestor@prueba.invalid", usuarioNombre: "Gestora", detalles: { feriaId: "vacia", feriaNombre: "Feria de prueba" },
    });
    expect(entradas[0].timestamp?.toMillis()).toBeGreaterThan(0);
    expect(registros.some(([nivel, evento, datos]) => nivel === "info" && evento === "feria_eliminada" && datos.feriaId === "vacia")).toBe(true);

    // La otra feria no se toca.
    expect(await leer("ferias/usada")).not.toBeNull();
    expect(await leer("inscripciones_publicas/usada")).not.toBeNull();
    expect((await leer("ferias/usada/puestos/molino_1")).estado).toBe("vendido");
  });

  it("una feria con un puesto vendido NO se borra: código claro, motivos y nada de datos de personas", async () => {
    const registros = [];
    const e = await rechazo(manejador({ registros })(peticion({ uid: "gestor", data: { feriaId: "usada" } })));
    expect(e?.code).toBe("failed-precondition");
    expect(e.details).toEqual({ codigo: "feria_con_historia", motivos: ["puestos", "compradores", "inscripciones"] });
    expect(e.message).toBe("No se puede eliminar la feria porque tiene puestos vendidos, anulados o bloqueados, compradores y inscripciones. Desactívala para dejar de usarla.");
    expect(await leer("ferias/usada")).not.toBeNull();
    expect(await leer("inscripciones_publicas/usada")).toMatchObject({ abierta: true });
    expect((await leer("ferias/usada/puestos/molino_1")).estado).toBe("vendido");
    expect(await leer("ferias/usada/compradores/puestos_molino_1")).not.toBeNull();
    expect(await leer("ferias/usada/inscripciones/i1")).not.toBeNull();
    expect(await historial()).toHaveLength(0);
    const texto = JSON.stringify([e.message, e.details, registros]);
    for (const dato of PII) expect(texto, dato).not.toContain(dato);
  });

  it("el superadmin tampoco borra una feria con historia", async () => {
    expect(await codigoDe(eliminar("devs", "usada"))).toBe("feria_con_historia");
    expect(await leer("ferias/usada")).not.toBeNull();
  });

  it.each([
    ["un puesto anulado", "puestos/molino_4", { estado: "anulado", venta: VENTA }, "puestos"],
    ["un puesto bloqueado", "puestos/molino_5", { estado: "bloqueado", bloqueado_admin: true }, "puestos"],
    ["un puesto extra vendido", "puestos_extra/molino_12", { estado: "vendido", esExtra: true, venta: VENTA }, "puestos"],
    ["un comprador", "compradores/puestos_molino_4", { rutId: "123456785" }, "compradores"],
    ["una inscripción", "inscripciones/i9", { estado: "pendiente" }, "inscripciones"],
    ["una venta anulada", "ventas_anuladas/a1", { venta: VENTA }, "ventas_anuladas"],
    ["una venta sin cobro", "sin_cobro/s1", { puestoId: "molino_4" }, "sin_cobro"],
    ["una ficha de persona", "personas/123456785", { nombre: "Persona Sintética" }, "personas"],
    ["una fiscalización", "fiscalizaciones/fz1", { resultado: "ok" }, "fiscalizaciones"],
    ["una venta registrada (idempotencia)", "operaciones_venta/op1", { estado: "confirmada" }, "operaciones_venta"],
    ["el contacto huérfano de una inscripción ya borrada", "inscripciones/i7/privado/contacto", { telefono: "+56 9 1234 5678" }, "inscripciones"],
    ["una subcolección que esta función no conoce", "coleccion_nueva/x1", { dato: 1 }, "coleccion_nueva"],
  ])("basta %s para que no se borre", async (_n, ruta, datos, motivo) => {
    await sembrar({ [`ferias/vacia/${ruta}`]: datos });
    const e = await rechazo(eliminar("gestor"));
    expect(e?.details?.codigo).toBe("feria_con_historia");
    expect(e.details.motivos).toEqual([motivo]);
    expect(await leer("ferias/vacia")).not.toBeNull();
    expect(await leer("inscripciones_publicas/vacia")).not.toBeNull();
    expect(await leer(`ferias/vacia/${ruta}`)).not.toBeNull();
    expect(await leer("ferias/vacia/tarifas/1")).not.toBeNull();
    expect(await historial()).toHaveLength(0);
  });

  it("permiso y municipio: sin «Gestión de Ferias», de otro municipio, inactiva o vendedor no borran nada", async () => {
    expect(await codigoDe(eliminar("sinPermiso"))).toBe("sin_permiso");
    expect(await codigoDe(eliminar("otroTenant"))).toBe("sin_permiso");
    expect(await codigoDe(eliminar("inactivo"))).toBe("sin_permiso");
    expect(await codigoDe(eliminar("vend"))).toBe("sin_permiso");
    expect(await codigoDe(eliminar("fantasma"))).toBe("sin_permiso");
    expect(await leer("ferias/vacia")).not.toBeNull();
    expect(await leer("inscripciones_publicas/vacia")).not.toBeNull();
    expect(await tamano("ferias/vacia/puestos_extra")).toBe(1);
    expect(await historial()).toHaveLength(0);
  });

  it("quien no tiene el permiso no averigua si la feria existe; quien lo tiene recibe no_encontrada", async () => {
    expect(await codigoDe(eliminar("sinPermiso", "no-existe"))).toBe("sin_permiso");
    const e = await rechazo(eliminar("gestor", "no-existe"));
    expect([e?.code, e?.details?.codigo]).toEqual(["not-found", "no_encontrada"]);
  });

  it("el superadmin borra una feria vacía de cualquier municipio, y repetir la llamada da no_encontrada", async () => {
    expect(await eliminar("devs")).toMatchObject({ ok: true, feriaId: "vacia" });
    expect(await leer("ferias/vacia")).toBeNull();
    expect(await codigoDe(eliminar("devs"))).toBe("no_encontrada");
    expect(await historial()).toHaveLength(1);
  });

  it("sesión: sin sesión, sin segundo factor, sin App Check o con el token ya consumido no se borra nada", async () => {
    const m = manejador();
    expect(await codigoDe(m({ data: { feriaId: "vacia" } }))).toBe("no_autorizado");
    expect(await codigoDe(m(peticion({ uid: "gestor", mfa: false, data: { feriaId: "vacia" } })))).toBe("no_autorizado");
    expect(await codigoDe(m(peticion({ uid: "gestor", app: false, data: { feriaId: "vacia" } })))).toBe("no_autorizado");
    expect(await codigoDe(m({ ...peticion({ uid: "gestor", data: { feriaId: "vacia" } }), app: { alreadyConsumed: true } }))).toBe("no_autorizado");
    expect(await leer("ferias/vacia")).not.toBeNull();
  });

  it("forma de la solicitud: solo { feriaId }", async () => {
    const m = manejador();
    for (const data of [undefined, {}, { feriaId: "vacia/puestos/molino_2" }, { feriaId: "vacia", forzar: true }, { feriaId: 7 }]) {
      expect(await codigoDe(m(peticion({ uid: "gestor", data }))), JSON.stringify(data)).toBe("validacion");
    }
    expect(await leer("ferias/vacia")).not.toBeNull();
  });

  it("si la limpieza posterior falla, la feria queda borrada, la respuesta lo dice y el log no lleva datos", async () => {
    const registros = [];
    const dbQueFalla = new Proxy(db, {
      get(objetivo, clave) {
        if (clave === "recursiveDelete") return async () => { throw new Error("caída simulada con datos Persona Sintética"); };
        const valor = Reflect.get(objetivo, clave);
        return typeof valor === "function" ? valor.bind(objetivo) : valor;
      },
    });
    const r = await manejador({ registros, db: dbQueFalla })(peticion({ uid: "gestor", data: { feriaId: "vacia" } }));
    expect(r).toEqual({ ok: true, feriaId: "vacia", limpiezaCompleta: false });
    expect(await leer("ferias/vacia")).toBeNull();
    expect(await leer("inscripciones_publicas/vacia")).toBeNull();
    expect(await historial()).toHaveLength(1);
    expect(registros.some(([nivel, evento]) => nivel === "error" && evento === "feria_eliminada_limpieza_pendiente")).toBe(true);
    expect(JSON.stringify(registros)).not.toContain("Persona Sintética");
  });
});
```

Verificación (rojo antes de implementar: «Cannot find module '../../src/ferias/nucleo.js'» y
`guardiaEmulador`/`indexFunciones` con `adminEliminarFeria` indefinida; comprobado en los unitarios):

```bash
env -C app/functions npx vitest run tests/unit
env -C app npx vitest run tests/unit/indexFunciones.test.js
flock /home/cesar/ai-worktrees/.emu.lock env -C app node ../scripts/ci/relojDeMediodia.mjs 'npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "npx --prefix functions vitest run --root functions tests/integracion/adminEliminarFeria.test.js --no-file-parallelism"'
```

## Tarea 2 — Las reglas niegan el borrado de ferias a todo cliente

Constructor: fable

Archivos a modificar:
- `app/firestore.rules:1300`.
- **Cinco tests de reglas preexistentes que hoy afirman que el borrado pasa** (comprobado: con la regla en `false`
  fallan exactamente estos cinco, en estas líneas, y ninguno más de los 6 archivos):
  `app/tests/reglas/ticketAutorizacion.rules.test.js:285-286`, `app/tests/reglas/strixRefuerzoS2.rules.test.js:321-322`,
  `app/tests/reglas/strixCierreS2.rules.test.js:230-232`, `app/tests/reglas/firestore.rules.test.js:232`,
  `app/tests/reglas/rf04Tarifas.rules.test.js:200`.

Archivo a crear: `app/tests/reglas/eliminarFeria.rules.test.js`.

No hay tests unitarios que fijen esa línea de las reglas: los 31 archivos de `app/tests/unit` que leen
`firestore.rules`, `deploy-produccion.md` o `PERMISOS-POR-ROL.md` pasan (361/361) con el cambio aplicado.

Cambio en la regla:

```diff
diff --git a/app/firestore.rules b/app/firestore.rules
index 668852f4..a6fc51b5 100644
--- a/app/firestore.rules
+++ b/app/firestore.rules
@@ -1297,7 +1297,10 @@ service cloud.firestore {
         && permisoConfiguracionFeria(feriaId) && clavesFeriaAutorizadas() && municipioFeriaPermitido() && configuracionFeriaBienFormada()
         && ventaServidorIntacto() && equivalenciasIntactas() && sectoresDelServidorIntactos() && citasPagoIntactas() && topesSectorIntacto()
         && sectoresSoloSuperadmin();
-      allow delete: if esRol(['devs']) || (esRol(['admin']) && mismoMunicipioPropio(feriaId));
+      // Ningún cliente borra una feria (auditoría 2026-11-27): borrarla dejaba huérfanos e ilegibles sus puestos
+      // vendidos, compradores e inscripciones. La borra la función `adminEliminarFeria` (Admin SDK), y solo si
+      // no tiene historia.
+      allow delete: if false;
 
       // Registro de fiscalización (fiscalizacion-qr): lo escribe solo la API con Admin SDK, en la misma
       // llamada que verifica el comprobante. Lo leen devs y admin que operan la feria. El rol
```

Cambio exacto en los cinco tests preexistentes (validado, 155/155 con la regla nueva):

```diff
diff --git a/app/tests/reglas/firestore.rules.test.js b/app/tests/reglas/firestore.rules.test.js
index 5de7154f..e63e81f0 100644
--- a/app/tests/reglas/firestore.rules.test.js
+++ b/app/tests/reglas/firestore.rules.test.js
@@ -229,7 +229,9 @@ describe("ferias y puestos (8.4)", () => {
   });
   it.skipIf(sinJornadaPosible)("admin y devs gestionan ferias y puestos", async () => {
     await assertSucceeds(addDoc(collection(db("admin"), "ferias"), { nombre: "Nueva" }));
-    await assertSucceeds(deleteDoc(doc(db("dev"), "ferias", "f2")));
+    // Ni devs ni admin borran una feria desde el navegador: lo hace la función adminEliminarFeria.
+    await assertFails(deleteDoc(doc(db("dev"), "ferias", "f2")));
+    await assertFails(deleteDoc(doc(db("admin"), "ferias", "f2")));
     // Una feria inactiva no admite ventas nuevas; se reactiva para probar la
     // escritura administrativa del puesto sin debilitar esa garantía.
     await assertSucceeds(updateDoc(doc(db("admin"), "ferias", "f1"), { activa: true }));
diff --git a/app/tests/reglas/rf04Tarifas.rules.test.js b/app/tests/reglas/rf04Tarifas.rules.test.js
index 7a7b114d..84c874cf 100644
--- a/app/tests/reglas/rf04Tarifas.rules.test.js
+++ b/app/tests/reglas/rf04Tarifas.rules.test.js
@@ -197,7 +197,10 @@ describe("RF-04: la creación de la feria también queda registrada", () => {
   // Falla hoy: borrar y recrear con el mismo id pasa sin rastro.
   it("borrar la feria y recrearla con el mismo id no borra ni reescribe el rastro", async () => {
     await actualizarFeriaConTarifa(FERIA, { precios: NUEVOS });
-    await assertSucceeds(deleteDoc(doc(db, "ferias", FERIA)));
+    // El navegador ya no borra ferias; el caso que se protege es el de una feria borrada por el servidor
+    // cuya limpieza de `tarifas` quedó a medias: el rastro sigue ahí y el id no se puede reutilizar.
+    await assertFails(deleteDoc(doc(db, "ferias", FERIA)));
+    await sinReglas((s) => deleteDoc(doc(s, "ferias", FERIA)));
     await assertFails(setDoc(doc(db, "ferias", FERIA), { nombre: "Recreada", precios: PRECIOS_INICIALES }));
     await assertFails(setDoc(doc(db, "ferias", FERIA), { nombre: "Recreada" }));
     const lote = writeBatch(db);
diff --git a/app/tests/reglas/strixCierreS2.rules.test.js b/app/tests/reglas/strixCierreS2.rules.test.js
index e28eefd1..6649bfb5 100644
--- a/app/tests/reglas/strixCierreS2.rules.test.js
+++ b/app/tests/reglas/strixCierreS2.rules.test.js
@@ -227,9 +227,9 @@ describe("S2 cierre: el código va atado a su operación y a su feria (punto 6)"
     await assertFails(loteAnular("vend", { codigo: "444444" }));
     expect((await e.leer("ferias/f1/puestos/v1")).estado).toBe("vendido");
   });
-  it("el borrado de una feria ya no depende de ningún código", async () => {
+  it("ningún código habilita el borrado de una feria desde el navegador", async () => {
     await e.sembrar({ "codigos_autorizacion/121212": codigoPara("f1", "v1", "cancelar") });
-    await assertSucceeds(deleteDoc(ref("admin", "ferias/f2")));
+    await assertFails(deleteDoc(ref("admin", "ferias/f2")));
   });
   it("el código se emite con una feria con forma de id", async () => {
     const d = e.db("autorizador");
diff --git a/app/tests/reglas/strixRefuerzoS2.rules.test.js b/app/tests/reglas/strixRefuerzoS2.rules.test.js
index ab2c8c21..e4492edc 100644
--- a/app/tests/reglas/strixRefuerzoS2.rules.test.js
+++ b/app/tests/reglas/strixRefuerzoS2.rules.test.js
@@ -318,8 +318,8 @@ describe("H2: el código sólo vale para la operación a la que está ligado", (
     expect((await leer("ferias/f1/puestos/v1")).estado).toBe("anulado");
     await assertFails(deleteDoc(v1("vend")));
   });
-  it("admin borra la feria sin ningún código", async () => {
-    await assertSucceeds(deleteDoc(ref("admin", "ferias/f1")));
+  it("admin no borra la feria desde el navegador, ni con un código vigente", async () => {
+    await assertFails(deleteDoc(ref("admin", "ferias/f1")));
   });
   it("un código con el vínculo mal formado no se crea", async () => {
     const d = e.db("autorizador");
diff --git a/app/tests/reglas/ticketAutorizacion.rules.test.js b/app/tests/reglas/ticketAutorizacion.rules.test.js
index 843b6648..34da5c13 100644
--- a/app/tests/reglas/ticketAutorizacion.rules.test.js
+++ b/app/tests/reglas/ticketAutorizacion.rules.test.js
@@ -282,8 +282,9 @@ describe("el borrado ya no pide código: lo deciden el rol y el estado", () => {
     await assertFails(deleteDoc(doc(e.db("alcalde"), "ferias/f1/puestos_extra", "d4")));
   });
 
-  it("borrar la feria tampoco pide código: lo decide el rol", async () => {
-    await assertSucceeds(deleteDoc(doc(e.db("admin"), "ferias", "f1")));
+  it("la feria no se borra desde el navegador, con o sin código: la borra la función adminEliminarFeria", async () => {
+    await assertFails(deleteDoc(doc(e.db("admin"), "ferias", "f1")));
+    await assertFails(deleteDoc(doc(e.db("dev"), "ferias", "f2")));
     await assertFails(deleteDoc(doc(e.db("vend"), "ferias", "f2")));
     await assertFails(deleteDoc(doc(e.db("alcalde"), "ferias", "f2")));
   });
```

Test de aceptación — `app/tests/reglas/eliminarFeria.rules.test.js`:

```js
// app/tests/reglas/eliminarFeria.rules.test.js
// Auditoría 2026-11-27: borrar una feria desde el navegador dejaba huérfanos (e ilegibles) los puestos vendidos,
// los compradores y las inscripciones. Ningún cliente borra `ferias/{id}`: lo hace la función `adminEliminarFeria`
// (Admin SDK), que solo borra ferias sin historia.
import { assertFails } from "@firebase/rules-unit-testing";
import { deleteDoc, doc } from "firebase/firestore";
import { afterAll, beforeAll, beforeEach, describe, expect, it } from "vitest";
import { crearEntorno } from "../helpers/cierre.js";

let e;
const usuario = (uid, extra) => ({ uid, nombre: `Nombre ${uid}`, email: `${uid}@prueba.invalid`, activo: true, feriasAsignadas: [], ...extra });
const feria = (uid, id) => doc(e.db(uid), "ferias", id);

beforeAll(async () => { e = await crearEntorno("eliminar-feria"); });
afterAll(async () => { await e?.env.cleanup(); });
beforeEach(async () => {
  await e.limpiar();
  await e.sembrar({
    "usuarios/adminA": usuario("adminA", { rol: "admin", municipioId: "municipio-a", permisos: ["gestion_ferias"] }),
    "usuarios/adminSinPermiso": usuario("adminSinPermiso", { rol: "admin", municipioId: "municipio-a", permisos: [] }),
    "ferias/feriaA": { nombre: "Feria A", activa: true, municipioId: "municipio-a" },
    "ferias/feriaA/puestos/molino_1": { numero: 1, sector: "Sector Molino", estado: "vendido", venta: { nombrePersona: "Persona Ficticia", ventaId: "v1" } },
    "ferias/feriaA/compradores/puestos_molino_1": { nombrePersona: "Persona Ficticia", rutId: "111111111" },
    "ferias/feriaVacia": { nombre: "Feria vacía", activa: false, municipioId: "municipio-a" },
  });
});

describe("ferias: ningún cliente borra una feria", () => {
  it("un admin con «Gestión de Ferias» no borra una feria con un puesto vendido, y la venta sigue ahí", async () => {
    await assertFails(deleteDoc(feria("adminA", "feriaA")));
    expect(await e.leer("ferias/feriaA")).not.toBeNull();
    expect((await e.leer("ferias/feriaA/puestos/molino_1"))?.estado).toBe("vendido");
  });

  it("un admin sin «Gestión de Ferias» tampoco", async () => {
    await assertFails(deleteDoc(feria("adminSinPermiso", "feriaA")));
    await assertFails(deleteDoc(feria("adminSinPermiso", "feriaVacia")));
  });

  it("una feria vacía tampoco se borra desde el navegador: ni admin ni devs", async () => {
    await assertFails(deleteDoc(feria("adminA", "feriaVacia")));
    await assertFails(deleteDoc(feria("dev", "feriaVacia")));
    await assertFails(deleteDoc(feria("dev", "feriaA")));
    expect(await e.leer("ferias/feriaVacia")).not.toBeNull();
  });

  it("vendedor y alcalde siguen sin borrar (control)", async () => {
    await assertFails(deleteDoc(feria("vend", "f1")));
    await assertFails(deleteDoc(feria("alcalde", "f1")));
  });
});
```

Verificación (rojo hoy: 3 de 4 con «Expected request to fail, but it succeeded»; comprobado):

```bash
flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:reglas -- tests/reglas/eliminarFeria.rules.test.js tests/reglas/ticketAutorizacion.rules.test.js tests/reglas/rf04Tarifas.rules.test.js tests/reglas/strixRefuerzoS2.rules.test.js tests/reglas/firestore.rules.test.js tests/reglas/strixCierreS2.rules.test.js
```

## Tarea 3 — El panel usa la callable y muestra el rechazo en texto

Constructor: sonnet

Archivo a modificar: `app/src/components/GestionFerias.jsx`. Archivo a crear:
`app/tests/unit/gestionFeriasEliminar.test.js`.

**Test preexistente que fija el comportamiento** (lee el código fuente):
`app/tests/unit/gestionFeriasNormas.test.js:42` — `expect(fuente.match(/confirm\(/g)).toHaveLength(4);` cuenta las
apariciones de `confirm(` en el archivo (dos reales y dos en comentarios, `:31` y `:67`). Cambiarlo a
`toHaveLength(1)`: desaparecen las dos reales y la nota 7 (`:31`) se reescribe sin ese literal. Queda solo la de la
nota 17 (`:67`). **No escribir `confirm(` en ningún comentario nuevo.**

Restricciones (seis tests de la pantalla mockean `../../src/lib/funcionesCliente.js` con exportaciones parciales:
`permisosManejadoresFerias`, `uiSoloSuperadmin`, `gestionFeriasSectores`, `a11yFormulariosPermisos`,
`usuariosPorFuncion`, `a11yFocoAnuncios`):
- No importar nada nuevo de `funcionesCliente.js` ni de `funciones.js`. Usar solo lo que el archivo ya importa:
  `llamarFuncion` y `funcionesActivas` (vía `copiasActivas()`). El mensaje de error se decide en el propio componente
  con `error.codigo` (lo pone `llamarFuncion`).
- Quitar `deleteDoc` del import de `firebase/firestore` (queda sin uso; el test nuevo exige que no aparezca).
- El texto del botón de confirmación es «Sí, eliminar» (no «Eliminar feria»: chocaría con el `aria-label` de los
  botones de la lista que busca `permisosManejadoresFerias.test.js:88`).
- No tocar `ConfirmModal.jsx`, `CodigoAutorizacionModal.jsx` ni `Toast.jsx`.

Cambio de referencia validado (8/8 en el test nuevo y 45 archivos de tests que tocan la pantalla o `ConfirmModal`,
con `gestionFeriasNormas` ajustado):

```diff
diff --git a/app/src/components/GestionFerias.jsx b/app/src/components/GestionFerias.jsx
index 352068db..e6553999 100644
--- a/app/src/components/GestionFerias.jsx
+++ b/app/src/components/GestionFerias.jsx
@@ -28,9 +28,9 @@
 //    `alcalde` no ve "Crear Nueva Feria", "Asignar vendedores", ni Activar/Editar/Eliminar ("Solo lectura").
 //    Toda la restricción es de UI: no hay verificación server-side en este chunk. Ese modal, además, NUNCA se ve
 //    (ver 17): en la práctica `admin` solo puede crear ferias en esta pantalla.
-// 7. Eliminar feria usa `confirm()` nativo del navegador, en el flujo directo y también en el autorizado.
-//    No borra las subcolecciones `puestos`/`puestos_extra` (quedan huérfanas) ni saca el id de
-//    `usuarios.feriasAsignadas`.
+// 7. Eliminar feria (2026-11-27): ya no borra desde el navegador. Confirma con ConfirmModal y llama a la función
+//    `adminEliminarFeria`, que solo borra ferias sin ventas ni inscripciones, con su espejo público, sus
+//    subcolecciones y la bitácora; las reglas niegan el borrado directo. No saca el id de `usuarios.feriasAsignadas`.
 // 8. Estado `showUserMenu` + listener `mousedown` que busca `.user-menu-container`: código muerto (ningún elemento usa
 //    esa clase ni abre el menú). Reproducido con su useEffect y deps `[showUserMenu]`.
 // 9. Estado `exportingFeriaId` se setea en los links CSV/PDF pero nunca se lee. La exportación real la hace Dashboard
@@ -89,7 +89,6 @@ import {
   query,
   setDoc,
   updateDoc,
-  deleteDoc,
   deleteField,
   serverTimestamp,
   where,
@@ -134,6 +133,7 @@ import { describirTramo, tramosSinPrecio } from "../lib/precioVenta.js";
 import { RegionToast } from "./Toast.jsx";
 import CampoFechaLlegada from "./CampoFechaLlegada.jsx";
 import CodigoAutorizacionModal from "./CodigoAutorizacionModal.jsx";
+import ConfirmModal from "./ConfirmModal.jsx";
 import AvisoPermisos from "./AvisoPermisos.jsx";
 import { funcionesActivas, nuevaClaveIdempotencia } from "../lib/funciones.js";
 import { llamarFuncion, guardarEquivalenciasFeria as guardarEquivalenciasServidor } from "../lib/funcionesCliente.js";
@@ -168,6 +168,8 @@ const guardarEquivalenciasFeria = (feriaId, equivalencias) => guardarEquivalenci
 // Duplicar, guardar como plantilla y crear desde plantilla: la bandera se lee al dibujar (un único
 // `funcionesActivas`, el de `funciones.js`, que recibe el valor de la bandera).
 const copiasActivas = () => funcionesActivas(import.meta.env.PUBLIC_FUNCIONES_ACTIVAS);
+const MENSAJE_ELIMINAR_SIN_FUNCIONES = "Eliminar ferias requiere las funciones del servidor, que no están activas en esta instalación.";
+const MENSAJE_ELIMINAR_FALLO = "No se pudo eliminar la feria. Intenta de nuevo en unos minutos.";
 
 /**
  * Tope de puestos por día de la feria: entero ≥ 0. Vacío o 0 = sin tope.
@@ -528,6 +530,9 @@ const GestionFerias = () => {
   const idAvisoFunciones = "aviso-funciones-plantillas";
   const [showAuthModal, setShowAuthModal] = useState(false);
   const [accionPendiente, setAccionPendiente] = useState(null);
+  // Eliminar feria: la confirmación es un diálogo propio y el rechazo del servidor queda escrito hasta que se cierra.
+  const [feriaPorEliminar, setFeriaPorEliminar] = useState(null);
+  const [errorEliminar, setErrorEliminar] = useState("");
   // S2 refuerzo (2026-10-29, H3): el código se genera para una feria; el ticket que da vale solo en ella.
   const [feriaCodigo, setFeriaCodigo] = useState("");
   // S63: quién emitió el código de las acciones que lo piden. Sin esto, editar
@@ -1164,22 +1169,32 @@ const GestionFerias = () => {
       setShowAuthModal(true);
       return;
     }
+    pedirConfirmacionEliminar(feriaId);
+  };
+
+  const pedirConfirmacionEliminar = (feriaId) => {
     const feria = ferias.find((f) => f.id === feriaId);
-    if (confirm("¿Estás seguro de eliminar esta feria? Esta acción no se puede deshacer.")) {
-      try {
-        await deleteDoc(doc(db, "ferias", feriaId));
-        mostrarToast("Feria eliminada correctamente", "success");
-        await registrarHistorial(
-          "feria_eliminada",
-          `Feria "${feria?.nombre || "Sin nombre"}" eliminada`,
-          user?.email || "",
-          user?.email?.split("@")[0] || "Admin",
-          { feriaId, feriaNombre: feria?.nombre },
-        );
-        cargarFerias();
-      } catch {
-        mostrarToast("Error al eliminar la feria", "error");
-      }
+    setErrorEliminar("");
+    setFeriaPorEliminar({ feriaId, nombre: feria?.nombre || "Sin nombre" });
+  };
+
+  // El borrado lo hace el servidor (`adminEliminarFeria`): comprueba el permiso, el municipio y que la feria no
+  // tenga ventas ni inscripciones, borra el espejo público y deja la bitácora. Las reglas niegan el borrado directo.
+  const confirmarEliminar = async () => {
+    const pendiente = feriaPorEliminar;
+    setFeriaPorEliminar(null);
+    if (!pendiente || sinPermiso("eliminar_feria")) return;
+    if (!copiasActivas()) {
+      setErrorEliminar(MENSAJE_ELIMINAR_SIN_FUNCIONES);
+      return;
+    }
+    try {
+      await llamarFuncion("adminEliminarFeria", { feriaId: pendiente.feriaId });
+      mostrarToast("Feria eliminada correctamente", "success");
+      cargarFerias();
+    } catch (error) {
+      const delContrato = typeof error?.codigo === "string" && error.codigo !== "servicio" && typeof error?.message === "string" && error.message !== "";
+      setErrorEliminar(delContrato ? error.message : MENSAJE_ELIMINAR_FALLO);
     }
   };
 
@@ -1267,23 +1282,7 @@ const GestionFerias = () => {
       setShowModal(true);
       mostrarToast(`Edición autorizada por ${autorizador.nombre}`, "success");
     } else if (tipo === "eliminar" && feriaId) {
-      const feriaAEliminar = ferias.find((f) => f.id === feriaId);
-      if (confirm("¿Estás seguro de eliminar esta feria? Esta acción no se puede deshacer.")) {
-        try {
-          await deleteDoc(doc(db, "ferias", feriaId));
-          mostrarToast("Feria eliminada correctamente", "success");
-          await registrarHistorial(
-            "feria_eliminada",
-            `Feria "${feriaAEliminar?.nombre || "Sin nombre"}" eliminada (autorizado por ${autorizador.nombre})`,
-            user?.email || "",
-            user?.email?.split("@")[0] || "Admin",
-            { feriaId, feriaNombre: feriaAEliminar?.nombre, ...detalleAutorizacion(autorizador) },
-          );
-          cargarFerias();
-        } catch {
-          mostrarToast("Error al eliminar la feria", "error");
-        }
-      }
+      pedirConfirmacionEliminar(feriaId);
     } else if (tipo === "toggle" && feria) {
       try {
         const activar = await cambiarActiva(feria);
@@ -1943,6 +1942,19 @@ const GestionFerias = () => {
             </div>
           )}
 
+          {errorEliminar && (
+            <div role="alert" className="mb-4 flex items-start justify-between gap-3 rounded-lg border border-red-300 bg-red-50 p-4 text-sm text-red-900">
+              <p>{errorEliminar}</p>
+              <button
+                type="button"
+                onClick={() => setErrorEliminar("")}
+                className="min-h-6 shrink-0 rounded font-semibold underline focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-red-900"
+              >
+                Cerrar aviso
+              </button>
+            </div>
+          )}
+
           <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 2xl:grid-cols-4 gap-5">
             {ferias.length === 0 || Boolean(mensajeDesactivadas) ? (
               <div className="col-span-full text-center py-12 bg-white rounded-xl border border-slate-200">
@@ -3075,6 +3087,18 @@ const GestionFerias = () => {
 
       <RegionToast toast={toast} />
 
+      {feriaPorEliminar && (
+        <ConfirmModal
+          title="Eliminar feria"
+          message={`Se eliminará la feria «${feriaPorEliminar.nombre}». Solo se pueden eliminar ferias sin ventas ni inscripciones.\n\nEsta acción no se puede deshacer.`}
+          confirmText="Sí, eliminar"
+          cancelText="Cancelar"
+          type="danger"
+          onConfirm={confirmarEliminar}
+          onCancel={() => setFeriaPorEliminar(null)}
+        />
+      )}
+
       {showCodigoModal && (
         <div className="fixed inset-0 bg-black/60 backdrop-blur-sm flex items-center justify-center z-50 p-4">
           <div className="bg-white rounded-2xl shadow-2xl max-w-sm w-full overflow-hidden">
```

Además del diff: borrar la línea `  deleteDoc,` del import de `firebase/firestore` (`:92`).

Accesibilidad (WCAG 2.2 AA, Decreto 1/2015): el aviso es `role="alert"`, persistente, texto `text-red-900` sobre
`bg-red-50` (contraste > 4.5:1), no depende solo del color (es texto), y su botón tiene foco visible y 24 px de alto
mínimo. El diálogo atrapa el foco, cierra con Esc y lo devuelve (lo hace `useDialogoModal`). La verificación visual en
navegador (claro/oscuro, móvil) queda para el cierre de rama: este plan solo la cubre con jsdom.

Test de aceptación — `app/tests/unit/gestionFeriasEliminar.test.js`:

```js
// @vitest-environment jsdom
// Eliminar feria: el panel no borra `ferias/{id}` desde el navegador. Confirma con el diálogo propio, llama a la
// función `adminEliminarFeria` y deja escrito el rechazo del servidor (p. ej. «tiene ventas») hasta que se cierra.
import { describe, it, expect, vi, afterEach, beforeEach } from "vitest";
import { readFileSync } from "node:fs";
import { resolve } from "node:path";
import * as React from "react";
import { render, cleanup, screen, within, act } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

globalThis.React = React;

const sesion = vi.hoisted(() => ({ actual: null }));
const modalCodigo = vi.hoisted(() => ({ props: null }));
const w = vi.hoisted(() => ({
  setDoc: vi.fn(), updateDoc: vi.fn(), deleteDoc: vi.fn(), registrarHistorial: vi.fn(), llamarFuncion: vi.fn(),
}));
const FERIA = { id: "f1", data: () => ({ nombre: "Feria Sintética", fechaInicio: "2026-12-08", activa: true, sectores: [], precios: [] }) };

vi.mock("../../src/hooks/useAuth.js", () => ({ useAuth: () => sesion.actual }));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: { currentUser: null } }));
vi.mock("firebase/firestore", async (original) => ({
  ...(await original()),
  collection: (_db, ruta) => ruta,
  doc: (_db, col, id) => ({ col, id }),
  getDocs: async (ref) => {
    const docs = ref === "ferias" ? [FERIA] : [];
    return { docs, forEach(fn) { docs.forEach(fn); } };
  },
  getDoc: async () => ({ exists: () => false, data: () => ({}) }),
  setDoc: (...a) => w.setDoc(...a), updateDoc: (...a) => w.updateDoc(...a), deleteDoc: (...a) => w.deleteDoc(...a),
}));
vi.mock("../../src/hooks/useFirestore.js", () => ({
  useCodigoAutorizacion: () => ({ codigo: "", segundosRestantes: 0, error: null }),
  validarCodigoAutorizacion: vi.fn(),
  registrarHistorial: (...a) => w.registrarHistorial(...a),
  actualizarFeriaConTarifa: vi.fn(),
  crearFeriaConTarifa: vi.fn(),
}));
vi.mock("../../src/components/CodigoAutorizacionModal.jsx", () => ({
  default: (props) => { modalCodigo.props = props; return React.createElement("div", { "data-testid": "modal-codigo" }); },
}));
// Cliente de funciones parcial, como en los demás tests de la pantalla: el panel solo puede usar lo que ya importaba.
vi.mock("../../src/lib/funcionesCliente.js", () => ({ MENSAJE_FUNCIONES_INACTIVAS: "Disponible al activar el plan Blaze", llamarFuncion: (...a) => w.llamarFuncion(...a) }));

const { default: GestionFerias } = await import("../../src/components/GestionFerias.jsx");
const { PERMISOS } = await import("../../src/lib/permisos.js");

const FUENTE = readFileSync(resolve(process.cwd(), "src/components/GestionFerias.jsx"), "utf8");
const RECHAZO = "No se puede eliminar la feria porque tiene puestos vendidos, anulados o bloqueados y compradores. Desactívala para dejar de usarla.";
const como = (rol, permisos = [...PERMISOS]) => {
  sesion.actual = { user: { uid: "a1", email: "a@prueba.invalid" }, rol, permisos, municipioId: "", feriasAsignadas: [], nombre: "Ana", puedeAutorizar: false, sessionState: "autenticada", signOut: vi.fn() };
};
const errorDeFuncion = (codigo, mensaje) => Object.assign(new Error(mensaje), { codigo, details: { codigo } });
async function abrirConfirmacion(u) {
  await u.click((await screen.findAllByRole("button", { name: "Eliminar feria" }))[0]);
  return screen.findByRole("alertdialog");
}

beforeEach(() => {
  vi.clearAllMocks();
  modalCodigo.props = null;
  vi.stubEnv("PUBLIC_FUNCIONES_ACTIVAS", "true");
  w.registrarHistorial.mockResolvedValue({ success: true });
  w.llamarFuncion.mockResolvedValue({ ok: true, feriaId: "f1", limpiezaCompleta: true });
  window.confirm = vi.fn(() => true);
});
afterEach(() => { cleanup(); vi.unstubAllEnvs(); });

describe("GestionFerias: eliminar feria pasa por el servidor", () => {
  it("el superadmin confirma en el diálogo propio y el panel llama a adminEliminarFeria, sin borrar desde el navegador", async () => {
    como("devs");
    const u = userEvent.setup();
    render(React.createElement(GestionFerias));
    const dialogo = await abrirConfirmacion(u);
    expect(window.confirm).not.toHaveBeenCalled();
    expect(within(dialogo).getByText(/Feria Sintética/)).toBeTruthy();
    expect(within(dialogo).getByText(/sin ventas ni inscripciones/)).toBeTruthy();
    expect(w.llamarFuncion).not.toHaveBeenCalled();

    await u.click(within(dialogo).getByRole("button", { name: "Sí, eliminar" }));
    await vi.waitFor(() => expect(w.llamarFuncion).toHaveBeenCalledTimes(1));
    expect(w.llamarFuncion.mock.calls[0]).toEqual(["adminEliminarFeria", { feriaId: "f1" }]);
    expect(w.deleteDoc).not.toHaveBeenCalled();
    // La bitácora la escribe la función: el navegador no registra `feria_eliminada`.
    expect(w.registrarHistorial).not.toHaveBeenCalledWith("feria_eliminada", expect.anything(), expect.anything(), expect.anything(), expect.anything());
    expect(await screen.findByText("Feria eliminada correctamente")).toBeTruthy();
    expect(screen.queryByRole("alertdialog")).toBeNull();
    expect(screen.queryByRole("alert")).toBeNull();
  });

  it("cancelar (o Esc) cierra el diálogo sin llamar a nada", async () => {
    como("devs");
    const u = userEvent.setup();
    render(React.createElement(GestionFerias));
    const dialogo = await abrirConfirmacion(u);
    await u.click(within(dialogo).getByRole("button", { name: "Cancelar" }));
    expect(screen.queryByRole("alertdialog")).toBeNull();
    await abrirConfirmacion(u);
    await u.keyboard("{Escape}");
    expect(screen.queryByRole("alertdialog")).toBeNull();
    expect(w.llamarFuncion).not.toHaveBeenCalled();
    expect(w.deleteDoc).not.toHaveBeenCalled();
  });

  it("si el servidor rechaza porque la feria tiene ventas, el motivo queda escrito en un aviso que no se va solo", async () => {
    w.llamarFuncion.mockRejectedValue(errorDeFuncion("feria_con_historia", RECHAZO));
    como("devs");
    const u = userEvent.setup();
    render(React.createElement(GestionFerias));
    await u.click(within(await abrirConfirmacion(u)).getByRole("button", { name: "Sí, eliminar" }));
    const aviso = await screen.findByRole("alert");
    expect(within(aviso).getByText(RECHAZO)).toBeTruthy();
    expect(screen.queryByText("Feria eliminada correctamente")).toBeNull();
    expect(w.deleteDoc).not.toHaveBeenCalled();
    // Sigue ahí pasado el tiempo de un toast (3 s) y se cierra con su botón.
    await act(async () => { await new Promise((r) => setTimeout(r, 3200)); });
    expect(screen.getByRole("alert")).toBeTruthy();
    await u.click(within(screen.getByRole("alert")).getByRole("button", { name: "Cerrar aviso" }));
    expect(screen.queryByRole("alert")).toBeNull();
  }, 15000);

  it("un fallo sin código del contrato muestra un mensaje genérico, no el texto interno", async () => {
    w.llamarFuncion.mockRejectedValue(errorDeFuncion("servicio", "detalle interno"));
    como("devs");
    const u = userEvent.setup();
    render(React.createElement(GestionFerias));
    await u.click(within(await abrirConfirmacion(u)).getByRole("button", { name: "Sí, eliminar" }));
    const aviso = await screen.findByRole("alert");
    expect(within(aviso).getByText("No se pudo eliminar la feria. Intenta de nuevo en unos minutos.")).toBeTruthy();
    expect(screen.queryByText(/detalle interno/)).toBeNull();
  });

  it("el admin pasa por el código de autorización y después por el mismo diálogo y la misma función", async () => {
    como("admin");
    const u = userEvent.setup();
    render(React.createElement(GestionFerias));
    await u.click((await screen.findAllByRole("button", { name: "Eliminar feria" }))[0]);
    expect(screen.getByTestId("modal-codigo")).toBeTruthy();
    expect(screen.queryByRole("alertdialog")).toBeNull();
    await act(async () => { await modalCodigo.props.onSuccess({ nombre: "Dev Ficticio", codigo: "123456" }); });
    expect(window.confirm).not.toHaveBeenCalled();
    const dialogo = await screen.findByRole("alertdialog");
    await u.click(within(dialogo).getByRole("button", { name: "Sí, eliminar" }));
    await vi.waitFor(() => expect(w.llamarFuncion).toHaveBeenCalledWith("adminEliminarFeria", { feriaId: "f1" }));
    expect(w.deleteDoc).not.toHaveBeenCalled();
  });

  it("si la cuenta pierde «Gestión de Ferias» con el diálogo abierto, confirmar no llama a la función", async () => {
    como("devs");
    const u = userEvent.setup();
    const { rerender } = render(React.createElement(GestionFerias));
    const dialogo = await abrirConfirmacion(u);
    como("admin", ["ventas"]);
    rerender(React.createElement(GestionFerias));
    await u.click(within(dialogo).getByRole("button", { name: "Sí, eliminar" }));
    expect(w.llamarFuncion).not.toHaveBeenCalled();
    expect(w.deleteDoc).not.toHaveBeenCalled();
  });

  it("sin las funciones activas no borra por otro camino: lo dice en el aviso", async () => {
    vi.stubEnv("PUBLIC_FUNCIONES_ACTIVAS", "false");
    como("devs");
    const u = userEvent.setup();
    render(React.createElement(GestionFerias));
    await u.click(within(await abrirConfirmacion(u)).getByRole("button", { name: "Sí, eliminar" }));
    const aviso = await screen.findByRole("alert");
    expect(within(aviso).getByText("Eliminar ferias requiere las funciones del servidor, que no están activas en esta instalación.")).toBeTruthy();
    expect(w.llamarFuncion).not.toHaveBeenCalled();
    expect(w.deleteDoc).not.toHaveBeenCalled();
  });

  it("el código de la pantalla ya no borra ferias ni usa confirm() nativo para eso", () => {
    expect(FUENTE).not.toMatch(/deleteDoc/);
    expect(FUENTE).not.toMatch(/confirm\("¿Estás seguro de eliminar esta feria/);
    expect(FUENTE).toContain('llamarFuncion("adminEliminarFeria", { feriaId: pendiente.feriaId })');
  });
});
```

Verificación (rojo hoy: 8 de 8, «Unable to find role="alertdialog"» y `deleteDoc` presente; comprobado):

```bash
env -C app npx vitest run tests/unit/gestionFeriasEliminar.test.js tests/unit/gestionFeriasNormas.test.js tests/unit/permisosManejadoresFerias.test.js tests/unit/uiSoloSuperadmin.test.js tests/unit/gestionFeriasSectores.test.js tests/unit/a11yFormulariosPermisos.test.js tests/unit/usuariosPorFuncion.test.js tests/unit/a11yFocoAnuncios.test.js tests/unit/gestionFeriasDialogo.test.js
```

## Tarea 4 — Documentación

Constructor: haiku

Archivos a modificar: `docs/deploy-produccion.md`, `docs/PERMISOS-POR-ROL.md`, `docs/personas-por-feria.md`.

1. `docs/deploy-produccion.md:586-587` — reemplazar la frase final «Borrar una feria deja huérfana toda su
   subcolección.» por: «Una feria ya no se puede borrar con inscripciones: la función `adminEliminarFeria` la rechaza
   (`feria_con_historia`), también si solo queda un `privado/contacto` huérfano (sección 16).»
2. `docs/deploy-produccion.md` — añadir al final la sección `## 16. Eliminar feria: solo desde el servidor`, con:
   - Qué cambia: las reglas niegan `delete` de `ferias/{id}` a todo cliente; la borra `adminEliminarFeria` (permiso
     «Gestión de Ferias» o superadmin, MFA, App Check), solo sin historia; la lista de qué cuenta como historia y qué
     se borra (puntos 4 y 5 del diseño de este plan); la tabla de códigos de error.
   - `### Orden de despliegue (obligatorio): funciones antes que reglas`. El job publica hosting y reglas y DESPUÉS
     las funciones (sección 1), así que va en **dos releases**, como la sección 15: **Release A** hasta el commit de la
     Tarea 1 (solo la función; comprobar con `firebase functions:list` que existe `adminEliminarFeria` y que
     `DEPLOY_FUNCTIONS` vale `true`). **Release B** con las Tareas 2 a 4 (reglas + panel, que van juntos en el paso
     «Desplegar»). El hosting necesita `PUBLIC_FUNCIONES_ACTIVAS=true`.
   - `### Qué rompe el orden inverso`: con reglas y panel antes que la función, eliminar una feria falla cerrado
     («No se pudo eliminar la feria…»); no se pierde ni se expone nada, pero no se puede eliminar hasta publicar la función.
   - `### Si la limpieza queda a medias`: la respuesta trae `limpiezaCompleta: false` y el log
     `feria_eliminada_limpieza_pendiente` con el id; los restos no tienen datos de personas y se borran con Admin SDK.
   - `### Reversa`: revertir el commit de las reglas vuelve a abrir el hallazgo; preferir corregir hacia adelante.
   - Nota: los registros de la bitácora de una feria eliminada solo los ven los superadmin (el municipio de un
     registro sale de su feria: `app/functions/src/bitacora/nucleo.js`, `municipioDelRegistro`).
   No usar el texto «Plan B», no escribir rutas `ci-cd.yml:<línea>`, claves ni correos de cuentas de servicio, y no
   tocar la sección 1 (`app/tests/unit/documentacionDespliegue.test.js` lo comprueba).
3. `docs/PERMISOS-POR-ROL.md` — **no tocar nada entre `<!-- tabla-permisos:inicio -->` y `<!-- tabla-permisos:fin -->`**
   (`app/tests/unit/permisos.test.js:190-193` y `app/tests/unit/rolFiscalizador.test.js:48` la comparan con
   `tablaPermisosMarkdown()`; la fila «Eliminar feria» no cambia). Añadir después de la tabla la sección
   `## Eliminar feria`: quién puede (superadmin, o administrador con «Gestión de Ferias» de su municipio), que lo
   autoriza el servidor (`adminEliminarFeria`, con verificación en dos pasos), que solo se eliminan ferias sin ventas,
   compradores, inscripciones ni puestos vendidos, anulados o bloqueados —tampoco un superadmin—, que para dejar de
   usar una feria con historia se desactiva, y que el código de autorización que el panel pide al administrador no
   reemplaza al permiso. En «Quién autoriza de verdad» (`:22-23`) añadir que el borrado de ferias ya no es una
   escritura directa del navegador.
4. `docs/personas-por-feria.md:62` — reemplazar «Al borrar una feria (admin), su subcolección `personas` queda
   huérfana y hay que borrarla aparte.» por «Una feria con fichas en `personas` no se puede eliminar
   (`adminEliminarFeria` la rechaza): las fichas se borran antes, por este mismo procedimiento.» Mantener los
   encabezados que exige `app/tests/unit/personasDocTratamiento.test.js`.

Verificación:

```bash
env -C app npx vitest run tests/unit/documentacionDespliegue.test.js tests/unit/permisos.test.js tests/unit/rolFiscalizador.test.js tests/unit/personasDocTratamiento.test.js
grep -n "## 16. Eliminar feria" docs/deploy-produccion.md && grep -n "## Eliminar feria" docs/PERMISOS-POR-ROL.md && ! grep -n "deja huérfana toda su subcolección" docs/deploy-produccion.md
```

## Verificación final

Archivos afectados: `app/firestore.rules`, `app/functions/src/index.js`, `app/functions/src/ferias/nucleo.js`,
`app/functions/src/ferias/eliminarFeria.js`, `app/src/components/GestionFerias.jsx`, los cuatro tests nuevos, los ocho
tests preexistentes ajustados (`guardiaEmulador`, `indexFunciones`, `gestionFeriasNormas`, `ticketAutorizacion`,
`strixRefuerzoS2`, `strixCierreS2`, `firestore.rules`, `rf04Tarifas`) y los tres documentos.

```bash
env -C app npm run test:unit
env -C app/functions npx vitest run tests/unit
env -C app node functions/scripts/copiarCompartido.mjs --verificar
env -C app npm run build
flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:reglas -- tests/reglas/eliminarFeria.rules.test.js tests/reglas/ticketAutorizacion.rules.test.js tests/reglas/rf04Tarifas.rules.test.js tests/reglas/strixRefuerzoS2.rules.test.js tests/reglas/firestore.rules.test.js tests/reglas/strixCierreS2.rules.test.js
flock /home/cesar/ai-worktrees/.emu.lock env -C app node ../scripts/ci/relojDeMediodia.mjs 'npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only firestore --project demo-venta-puestos "npx --prefix functions vitest run --root functions tests/integracion/adminEliminarFeria.test.js --no-file-parallelism"'
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
git status --short
```

`copiarCompartido --verificar` tiene que salir sin diferencias: este plan no toca `app/src/lib`. Tras construir,
comprobar que el constructor no editó nada fuera de la lista de archivos afectados. `npm run build`, `test:unit`
completo y los dos escáneres NO se corrieron al planificar (límite de recursos del carril).

## Fuera de alcance

- **Archivar en vez de borrar** (`archivada: true`) las ferias con historia: hoy la salida es «Desactívala». Archivar
  toca listados, reglas, resumen público y reportes; es decisión de César y no se construye aquí.
- Restringir `eliminar_feria` a `devs`: se mantiene el permiso existente; si César lo quiere, es un cambio de una
  línea en `ACCIONES` más tabla y copia compartida.
- Verificar en el servidor el código de autorización del admin, y registrar al autorizador en la bitácora de la
  eliminación (antes lo anotaba el navegador; un dato que manda el cliente sin verificar no entra a la bitácora).
- Pasar `feria_eliminada` a `escritor: "servidor"` en `tiposEvento.js` y sacarlo de `tipoHistorialValido`
  (`app/firestore.rules:1873`): el navegador todavía puede escribir ese tipo, igual que `feria_creada`.
- Quitar el id de la feria eliminada de `usuarios.feriasAsignadas` (queda una referencia inofensiva a una feria que no existe).
- Herramienta para borrar una feria CON historia (ciclo ARCOP, plazo de conservación) y script de baja de
  `privado/contacto`.
- Los diálogos nativos de `GestionUsuarios.jsx` (`docs/seguridad-heredada.md` 8.7) y la visibilidad por municipio
  de la bitácora de ferias eliminadas.
- Modo estricto de tenant (`tenantEstricto`) en `autorizar()`: ninguna callable lo aplica hoy.
- Push, PR, CI y despliegue.

PLAN_LISTO
