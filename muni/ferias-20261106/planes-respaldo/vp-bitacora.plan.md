# Plan: Bitácora consultable con función callable, catálogo de tipos y exportación auditada

Slug: `vp-bitacora`. Sistema: `muni-graneros/venta-puestos` (frente Municipalidad de Graneros).

## Instrucciones al constructor

- **Worktree propio** (no trabajes en el de otro slug):
  `git -C /home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106 worktree add -b feature/claude-vp-bitacora-20261106 /home/cesar/Dev/muni/.worktrees/vp-bitacora-20261106 feature/claude-venta-servidor-20261106`
  (base: `12d0984`). Antes de nada: `/home/cesar/Dev/scripts/sesion tomar /home/cesar/Dev/muni/.worktrees/vp-bitacora-20261106 "vp-bitacora"`;
  al terminar `sesion soltar`. Comprueba con `git -C <wt> rev-parse --show-toplevel` que estás en el worktree nuevo
  antes de cualquier operación destructiva.
- `npm ci` en `app/` y en `app/functions/` del worktree nuevo (versiones del lockfile; si necesitas una dependencia
  nueva, versión exacta verificada con `npm view <pkg> version`; este plan **no** agrega dependencias).
- **Scripts de emulador** (fuera del repo): copia `/tmp/claude-1000/vp-venta-servidor/{emu-exec.sh,funciones-emu.sh,comparar-reglas.sh}`
  a `/tmp/claude-1000/vp-bitacora/` y cambia en las tres `WT=` por `/home/cesar/Dev/muni/.worktrees/vp-bitacora-20261106`,
  `TMPCFG`/`D` por rutas bajo `/tmp/claude-1000/vp-bitacora/`. Todo emulador corre bajo
  `flock /tmp/claude-1000/emulador-ferias.lock` (los scripts ya lo hacen). El 8380 es de un contenedor ajeno: no lo toques.
- **Línea base de reglas** (antes de la Tarea 1, sobre `12d0984` sin cambios): corre la suite de reglas con
  `emu-exec.sh` y guarda los FAIL en `/tmp/claude-1000/vp-bitacora/fallos-base.txt` (mismo formato que
  `/tmp/claude-1000/vp-venta-servidor/fallos-base.txt`). La Tarea 6 compara contra esa base.
- Registra **cada** verificación (rojo y verde) desde la raíz del worktree con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-bitacora <N|final> [--rojo] '<cmd>'`.
- TDD por tarea: escribe el test, regístralo en rojo (`--rojo`), implementa lo mínimo, regístralo en verde, commit.
- Commits: `git add <rutas nuevas exactas>` y luego `git commit --only -- <rutas>`; mensajes en español,
  convencionales (`feat(bitacora): …`, `test(reglas): …`, `ci(indices): …`), **sin** atribución a IA ni `Co-Authored-By`.
- No toques `app/firestore.rules` (otras sesiones lo editan y el camino de venta está sobre el presupuesto de 1.000
  expresiones). No toques la skill ni sus scripts.
- Textos de UI y errores: exactamente los de este plan (español, con tildes).

## Diagnóstico

Leído en `/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106` (HEAD `12d0984`).

1. **Escritura de la bitácora hoy (cliente).** `app/src/hooks/useFirestore.js:612` `registrarHistorial(tipo, descripcion,
   usuarioEmail, usuarioNombre, detalles)` hace `addDoc(collection(db,"historial"), …)` con `timestamp: serverTimestamp()`
   (el brief cita :645, que es el bloque de reintento sin autorizador, :630-650). Hay 25 llamadas en `src/`. Además la
   venta por lote escribe su registro en el mismo batch (`useFirestore.js:449`). El servidor solo escribe
   `venta_registrada` desde `app/functions/src/venta/registrarVenta.js:102-103` con
   `nucleo.js:329 documentoHistorial` (sin marca de origen).
2. **Reglas de `historial`** (`app/firestore.rules:1600-1625`): `read` para `devs/admin/alcalde` **sin aislamiento por
   municipio**; `create` con catálogo cerrado `tipoHistorialValido` (:1489-1505), claves cerradas (`hasOnly` :1610,
   sin `origen` ni `municipioId`), detalle cerrado `detalleHistorialValido` (:1559-…); **sin `update` ni `delete`**
   (denegados; ya probado en `tests/reglas/historial.rules.test.js:169-170`). El `create` de `historial` va en el batch
   de la venta: cualquier expresión nueva ahí cuenta en el presupuesto ya excedido → **no se toca la regla**.
3. **Pantalla actual** `app/src/components/Historial.jsx`: catálogo de UI `tipoConfig` (:63-177) con etiqueta, ícono y
   color; `TIPO_POR_DEFECTO` (:180); `configTipo` (:188); `filtros` por grupo (:208-253); `useHistorial(500)` (:286) con
   `onSnapshot` directo a Firestore (`useFirestore.js:701`), filtros solo en memoria sobre los 500 últimos (texto en
   :555); exportación con `obtenerHistorialCompleto()` (`useFirestore.js:692`, lee la colección **entera**) y auditoría
   escrita desde el cliente (`exportarCSV` :335, `lib/historial.js:79-95`). No hay filtro por feria, usuario ni fechas,
   ni paginación.
4. **Catálogo duplicado**: la lista de la regla (:1489) y `tipoConfig` se comparan en
   `tests/unit/historialCatalogo.test.js:37-41` (igualdad exacta de claves). No hay tipos para agenda, sectores,
   permisos ni códigos de autorización.
5. **Permiso `historial`**: existe en `GestionUsuarios.jsx:90` (`PERMISOS_DISPONIBLES`) pero nadie lo consulta
   (`catalogo-funcional.md:352`). El aislamiento por municipio de las reglas es `mismoMunicipio` (`firestore.rules:70-84`):
   feria sin municipio = visible para todos; con municipio = solo devs o el mismo `municipioId|tenantId`; su gemelo
   en funciones es `nucleo.js:136 verificarPerfil`.
6. **CSV**: `lib/historial.js:31-36` formatea con `toLocaleDateString("es-CL")` **sin zona horaria**: en Cloud Functions
   (UTC) las fechas saldrían corridas → el CSV se sigue armando en el navegador con `filasCSVHistorial` (:49).
7. **Funciones**: `app/functions/src/index.js` exporta solo `registrarVenta` (`enforceAppCheck: !enEmulador`, MFA por
   `VENTAS_EXIGIR_MFA`). Patrón: núcleo puro + handler con dependencias inyectadas
   (`crearRegistrarVenta({ db, FieldValue, HttpsError, log, opciones })`). Código puro compartido por copia verificada:
   `functions/scripts/copiarCompartido.mjs:12 ENTRADAS`; `tests/unit/compartidoFunciones.test.js:14` fija el cierre en 16.
   Cliente callable: `app/src/lib/ventaServidorCliente.js` (específico de `registrarVenta`; no hay `funcionesCliente.js`
   ni bandera `PUBLIC_FUNCIONES_ACTIVAS`, `grep` vacío).
8. **Índices**: `app/firestore.indexes.json:84-97` solo tiene el override simple de `historial.timestamp`; ningún
   compuesto para `historial`. El emulador **no exige** índices compuestos (un faltante solo falla en producción).
   El deploy publica `--only hosting,firestore:rules` (`.github/workflows/ci-cd.yml:405`); los índices **no** se
   despliegan por decisión documentada (`ci-cd.yml:398-400`); funciones solo con `vars.DEPLOY_FUNCTIONS == 'true'` (:424).
9. **Hash encadenado — evaluación (decisión: no en este slug).** (a) Una cadena global obliga a leer y escribir un
   documento «cabeza» en **cada** transacción que escribe bitácora, incluida `registrarVenta`: punto caliente (≈1
   escritura/s sostenida por documento) en el camino crítico de la venta. (b) Las 25 escrituras del cliente no pueden
   participar sin agregar `hashing.sha256` a la regla de `historial`, que va en el batch de la venta (presupuesto
   excedido). (c) Quien tiene Admin SDK o consola puede recalcular la cadena completa: sin un ancla **fuera** de
   Firestore no prueba nada frente al único atacante que las reglas no detienen. Lo que sí se hace: (i) reglas sin
   `update`/`delete` (ya vigente, se fija con test); (ii) marca `origen: "funcion"` en todo registro escrito por el
   Admin SDK — el cliente **no puede** escribirla (`hasOnly` :1610), así que distingue lo atestiguado por el servidor
   de lo escrito por el navegador sin costo de expresiones; (iii) se documenta la alternativa correcta (sello diario
   anclado fuera de Firestore) como trabajo futuro.

Decisiones tomadas (para el arquitecto jefe):
- **Quién lee**: `devs`; `alcalde` (rol de fiscalización de solo lectura, hoy ya lee la bitácora y la UI no le
  asigna permisos); `admin` **solo con** `historial` en `permisos`. **Quién exporta**: `devs` o `admin` con `historial`.
  Los admins actuales sin ese permiso dejan de ver la búsqueda nueva (la lista antigua sigue igual) → hay que marcárselo.
- **Municipio del registro**: el de su feria (`detalles.feriaId`); si no tiene feria, el de quien actuó
  (`usuarios/{usuarioUid}`); sin ninguno de los dos, `""` (visible para todos, como `mismoMunicipio`); si la feria o el
  usuario ya no existen, desconocido (`null`, solo `devs`). Visible si `devs`, o municipio `""`, o igual al del lector.
- **Paginación**: cursor = id del último documento **revisado** (no del último devuelto); filtro de municipio después
  de la consulta, con tope de 1.000 documentos revisados por página (`parcial: true` si se alcanza).
- **Escritura «solo desde funciones»**: los 4 tipos nuevos son `escritor: "servidor"` (la regla no los acepta); los
  38 actuales siguen `cliente` hasta que cada flujo migre a su función (fuera de alcance; no se puede cerrar el
  `create` del cliente sin Blaze).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, son funciones puras pequeñas y dos handlers que repiten la
  inyección de dependencias que ya usa `crearRegistrarVenta`; no hay tres variantes intercambiables ni acoplamiento
  probado que justifique Strategy, Builder o Facade.

## Tarea 1 — Catálogo puro `tiposEvento.js` y la pantalla lo usa

**Archivos**
- Nuevo `app/src/lib/tiposEvento.js` (puro, sin imports).
- `app/src/components/Historial.jsx`: `tipoConfig`, `TIPO_POR_DEFECTO` y `filtros` se derivan del catálogo.
- `app/functions/scripts/copiarCompartido.mjs`: agrega `"tiposEvento.js"` al final de `ENTRADAS`; luego
  `npm --prefix app/functions run copiar-compartido` (crea `app/functions/compartido/tiposEvento.js`).
- `app/tests/unit/compartidoFunciones.test.js:14`: `toHaveLength(16)` → `toHaveLength(17)`.
- `app/tests/unit/historialCatalogo.test.js:36-41`: el test «la lista de tipos de la regla es la de `tipoConfig`» pasa
  a comparar la regla con `tiposEscritosPorCliente()` (importado de `../../src/lib/tiposEvento.js`); el resto igual.
- Nuevo test `app/tests/unit/tiposEvento.test.js`.

**Contrato exacto de `tiposEvento.js`**
```js
export const GRUPOS_EVENTO; // Object.freeze([...]) de Object.freeze({ id, etiqueta }) en este orden:
// ventas «Ventas», puestos «Puestos», ferias «Ferias», usuarios «Usuarios», sesiones «Sesiones»,
// inscripciones «Inscripciones», auditoria «Auditoría»
export const TIPOS_EVENTO; // Object.freeze({ [tipo]: Object.freeze({ etiqueta, grupo, escritor: "cliente"|"servidor" }) })
export const ETIQUETA_NO_CATALOGADO = "Actividad no catalogada";
export function esTipoEvento(tipo)        // boolean; usa Object.hasOwn (no acepta "constructor", "toString", no-strings)
export function etiquetaTipo(tipo)        // etiqueta o ETIQUETA_NO_CATALOGADO
export function grupoDeTipo(tipo)         // id del grupo o null
export function tiposDeGrupo(grupoId)     // tipos del grupo en el orden de TIPOS_EVENTO; [] si el grupo no existe
export function tiposEscritosPorCliente() // tipos con escritor "cliente", orden de TIPOS_EVENTO
export function resumenCambio(detalles)   // string|null — ver abajo
```
Contenido de `TIPOS_EVENTO` (etiqueta = la `label` actual de `tipoConfig`; grupo = el de `filtros` actual):
- `escritor: "cliente"` (los 38 de la regla :1490-1504, sin cambiar etiquetas): venta_registrada «Venta», venta_cancelada
  «Cancelación», venta_modificada «Venta modificada», pago_verificado, precio_modificado, pago_desmarcado,
  informe_social_marcado, informe_social_quitado, justificacion_guardada, venta_retirada, venta_restaurada,
  ventas_exportadas (grupo ventas); puesto_agregado, puesto_eliminado (puestos); feria_creada, feria_editada,
  feria_eliminada, feria_activada, feria_desactivada, tarifa_modificada (ferias); usuario_creado, usuario_editado,
  usuario_rol_cambiado, usuario_eliminado, usuario_activado, usuario_desactivado, usuario_restablecimiento_enviado,
  vendedor_asignado, vendedor_desasignado (usuarios); sesion_iniciada, sesion_cerrada (sesiones);
  inscripciones_abiertas, inscripciones_cerradas, inscripcion_rechazada, inscripcion_pendiente, inscripcion_asignada,
  inscritos_exportados (inscripciones); historial_exportado (auditoria). Copia cada etiqueta literal de `tipoConfig`.
- `escritor: "servidor"` (nuevos; los emitirán las funciones de otros slugs):
  `agenda_modificada` «Agenda de pagos modificada» (ferias), `sectores_modificados` «Sectores modificados» (ferias),
  `usuario_permisos_cambiados` «Permisos cambiados» (usuarios), `codigo_autorizacion_emitido`
  «Código de autorización emitido» (auditoria).

`resumenCambio(detalles)`: `null` si `detalles` no es objeto plano. Partes, en este orden, unidas con `" · "`:
- si `montoAnterior` y `montoNuevo` son números finitos: `Monto: ${clp(montoAnterior)} → ${clp(montoNuevo)}` con
  `clp = (n) => new Intl.NumberFormat("es-CL", { style: "currency", currency: "CLP" }).format(n)`;
- si `rolAntes` y `rolDespues` son strings no vacíos: `Rol: ${rolAntes} → ${rolDespues}`;
- si `tarifaVersion` es entero ≥ 0: `Tarifa versión ${tarifaVersion}`.
Sin partes → `null`. Ninguna otra clave se lee.

**Historial.jsx**: conserva las exportaciones `tipoConfig`, `configTipo`, `filtros`, `filtrarPorTipo`, `filtrarHistorial`,
`etiquetaRol`. Mueve íconos y colores a un `const ESTILO_TIPO = { [tipo]: { icon, color, bgColor } }` (los actuales,
idénticos) y agrega para los nuevos: agenda_modificada `{ icon: "Ag", color: "text-indigo-600", bgColor: "bg-indigo-100" }`,
sectores_modificados `{ icon: "Se", color: "text-indigo-600", bgColor: "bg-indigo-100" }`, usuario_permisos_cambiados
`{ icon: "Pe", color: "text-indigo-600", bgColor: "bg-indigo-100" }`, codigo_autorizacion_emitido
`{ icon: "Co", color: "text-aviso", bgColor: "bg-amber-100" }`. Luego
`tipoConfig = Object.freeze(Object.fromEntries(Object.keys(TIPOS_EVENTO).map((t) => [t, { ...ESTILO_TIPO[t], label: etiquetaTipo(t) }])))`,
`TIPO_POR_DEFECTO.label = ETIQUETA_NO_CATALOGADO`, y
`filtros = [{ id: "todos", label: "Todos", tipos: [] }, ...GRUPOS_EVENTO.map((g) => ({ id: g.id, label: g.etiqueta, tipos: tiposDeGrupo(g.id) }))]`.

**Test completo** `app/tests/unit/tiposEvento.test.js`:
```js
// app/tests/unit/tiposEvento.test.js — vp-bitacora (Tarea 1).
// Un solo catálogo de tipos de la bitácora: lo usan la pantalla, las funciones (copia
// verificada en functions/compartido) y, para los que escribe el navegador, la regla.
import { describe, it, expect, vi } from "vitest";
import { readFileSync } from "node:fs";
import * as React from "react";
import {
  TIPOS_EVENTO, GRUPOS_EVENTO, ETIQUETA_NO_CATALOGADO, esTipoEvento, etiquetaTipo, grupoDeTipo,
  tiposDeGrupo, tiposEscritosPorCliente, resumenCambio,
} from "../../src/lib/tiposEvento.js";

globalThis.React = React;
vi.mock("../../src/lib/firebase.js", () => ({ default: {}, db: {}, auth: { currentUser: null }, obtenerAppCheck: () => null }));
const { tipoConfig, filtros } = await import("../../src/components/Historial.jsx");

const REGLAS = readFileSync(new URL("../../firestore.rules", import.meta.url), "utf8");
const tiposDeLaRegla = () => {
  const bloque = REGLAS.match(/function tipoHistorialValido[\s\S]*?tipo in \[([^\]]*)\]/);
  return [...bloque[1].matchAll(/'([^']+)'/g)].map((m) => m[1]);
};
const SOLO_SERVIDOR = ["agenda_modificada", "sectores_modificados", "usuario_permisos_cambiados", "codigo_autorizacion_emitido"];

describe("catálogo puro de tipos de evento", () => {
  it("los tipos que escribe el navegador son exactamente los que acepta la regla", () => {
    expect([...tiposEscritosPorCliente()].sort()).toEqual(tiposDeLaRegla().sort());
  });

  it("los tipos nuevos los escribe solo el servidor y la regla no los acepta", () => {
    for (const t of SOLO_SERVIDOR) {
      expect(TIPOS_EVENTO[t]?.escritor, t).toBe("servidor");
      expect(tiposDeLaRegla(), t).not.toContain(t);
    }
    expect(Object.keys(TIPOS_EVENTO)).toHaveLength(tiposDeLaRegla().length + SOLO_SERVIDOR.length);
  });

  it("cada tipo tiene etiqueta con mayúscula inicial, grupo existente, escritor válido y está congelado", () => {
    const grupos = GRUPOS_EVENTO.map((g) => g.id);
    expect(grupos).toEqual(["ventas", "puestos", "ferias", "usuarios", "sesiones", "inscripciones", "auditoria"]);
    for (const [t, d] of Object.entries(TIPOS_EVENTO)) {
      expect(d.etiqueta, t).toBe(d.etiqueta.charAt(0).toUpperCase() + d.etiqueta.slice(1).toLowerCase());
      expect(grupos, t).toContain(d.grupo);
      expect(["cliente", "servidor"], t).toContain(d.escritor);
      expect(Object.isFrozen(d), t).toBe(true);
    }
    expect(Object.isFrozen(TIPOS_EVENTO)).toBe(true);
    expect(Object.isFrozen(GRUPOS_EVENTO)).toBe(true);
  });

  it("conserva las etiquetas que la pantalla ya mostraba", () => {
    expect(etiquetaTipo("venta_registrada")).toBe("Venta");
    expect(etiquetaTipo("venta_cancelada")).toBe("Cancelación");
    expect(etiquetaTipo("inscritos_exportados")).toBe("Padrón exportado");
    expect(etiquetaTipo("historial_exportado")).toBe("Historial exportado");
    expect(etiquetaTipo("tipo_inventado")).toBe(ETIQUETA_NO_CATALOGADO);
    expect(ETIQUETA_NO_CATALOGADO).toBe("Actividad no catalogada");
  });

  it("ningún grupo pasa de 30 tipos (límite de `in` en Firestore) y cada tipo está en un solo grupo", () => {
    const todos = GRUPOS_EVENTO.flatMap((g) => tiposDeGrupo(g.id));
    for (const g of GRUPOS_EVENTO) expect(tiposDeGrupo(g.id).length, g.id).toBeLessThanOrEqual(30);
    expect(new Set(todos).size).toBe(todos.length);
    expect([...todos].sort()).toEqual(Object.keys(TIPOS_EVENTO).sort());
    expect(grupoDeTipo("precio_modificado")).toBe("ventas");
    expect(tiposDeGrupo("nada")).toEqual([]);
  });

  it("no acepta claves heredadas del prototipo ni valores que no son texto", () => {
    for (const malo of ["constructor", "toString", "__proto__", 5, null, undefined]) {
      expect(esTipoEvento(malo), String(malo)).toBe(false);
      expect(grupoDeTipo(malo), String(malo)).toBeNull();
    }
    expect(tiposDeGrupo("constructor")).toEqual([]);
    expect(esTipoEvento("venta_registrada")).toBe(true);
  });

  it("la pantalla usa el catálogo: mismas claves, mismas etiquetas y filtros por grupo", () => {
    expect(Object.keys(tipoConfig).sort()).toEqual(Object.keys(TIPOS_EVENTO).sort());
    for (const t of Object.keys(TIPOS_EVENTO)) {
      expect(tipoConfig[t].label, t).toBe(etiquetaTipo(t));
      expect(tipoConfig[t].icon, t).toBeTruthy();
      expect(tipoConfig[t].bgColor, t).toBeTruthy();
    }
    expect(filtros[0]).toEqual({ id: "todos", label: "Todos", tipos: [] });
    for (const g of GRUPOS_EVENTO) {
      expect(filtros.find((f) => f.id === g.id), g.id).toEqual({ id: g.id, label: g.etiqueta, tipos: tiposDeGrupo(g.id) });
    }
  });

  it("resumenCambio arma el antes/después sin leer datos personales", () => {
    expect(resumenCambio({ montoAnterior: 5000, montoNuevo: 7000 })).toBe("Monto: $5.000 → $7.000");
    expect(resumenCambio({ rolAntes: "vendedor", rolDespues: "admin" })).toBe("Rol: vendedor → admin");
    expect(resumenCambio({ tarifaVersion: 3 })).toBe("Tarifa versión 3");
    expect(resumenCambio({ montoAnterior: 5000, montoNuevo: 7000, tarifaVersion: 2 })).toBe("Monto: $5.000 → $7.000 · Tarifa versión 2");
    expect(resumenCambio({ rut: "12.345.678-5", telefono: "+56 9 1234 5678" })).toBeNull();
    expect(resumenCambio({ montoAnterior: "5000", montoNuevo: 7000 })).toBeNull();
    expect(resumenCambio(null)).toBeNull();
    expect(resumenCambio([1, 2])).toBeNull();
  });
});
```

**Verificación**
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-bitacora 1 --rojo 'cd app && npx vitest run tests/unit/tiposEvento.test.js'` (falla: no existe el módulo).
- Verde: `… verificar.sh vp-bitacora 1 'cd app && npx vitest run tests/unit/tiposEvento.test.js tests/unit/historialCatalogo.test.js tests/unit/historialPantalla.test.js tests/unit/historialTipos.test.js tests/unit/compartidoFunciones.test.js && npm --prefix functions run verificar-compartido'`
  → todos los tests pasan; última línea `functions/compartido coincide con src/lib.`

**Criterios de aceptación**: un solo catálogo; las etiquetas visibles no cambian; `functions/compartido/tiposEvento.js`
es byte a byte igual; los tests de historial existentes siguen verdes sin tocar sus expectativas (salvo los dos
cambios listados). Commit: `feat(bitacora): catálogo puro de tipos de evento compartido con las funciones`.

## Tarea 2 — Núcleo puro de la bitácora e índices compuestos

**Archivos**
- Nuevo `app/functions/src/bitacora/nucleo.js` (puro: solo importa `../../compartido/tiposEvento.js`,
  `../../compartido/cupoDiario.js` (`fechaCupo`) y `../../compartido/nombreUsuario.js` (`nombreUsuarioSeguro`)).
- `app/firestore.indexes.json`: agrega 7 índices compuestos de `historial` (abajo), sin tocar los existentes.
- Nuevo test `app/functions/tests/unit/bitacora.test.js`.

**Contrato exacto de `nucleo.js`**
```js
export const TAMANO_DEFECTO = 50, TAMANO_MAX = 100, LOTE = 100, MAX_ESCANEO_PAGINA = 1000,
  MAX_EXPORTACION = 5000, MAX_ESCANEO_EXPORTACION = 20000;
export const ESTADO_HTTP = Object.freeze({ no_autorizado: "unauthenticated", sin_permiso: "permission-denied",
  validacion: "invalid-argument", sin_registros: "not-found", indice_pendiente: "failed-precondition", servicio: "unavailable" });
export const MENSAJES = Object.freeze({
  no_autorizado: "Inicia sesión para consultar la bitácora.",
  sin_app_check: "La aplicación no pudo verificarse. Recarga la página.",
  sin_mfa: "Se requiere verificación en dos pasos para consultar la bitácora.",
  sin_permiso: "No tienes permiso para consultar la bitácora.",
  sin_permiso_exportar: "No tienes permiso para exportar la bitácora.",
  sin_registros: "No hay registros para exportar con estos filtros.",
  indice_pendiente: "La bitácora se está preparando (índices en construcción). Inténtalo en unos minutos.",
  servicio: "No se pudo consultar la bitácora. Inténtalo nuevamente.",
});
export class ErrorBitacora extends Error { constructor(codigo, mensaje = MENSAJES[codigo]) /* name "ErrorBitacora", this.codigo */ }
export function verificarSesion(request, { exigirMfa, exigirAppCheck }) // → { uid }; códigos no_autorizado con
  // MENSAJES.no_autorizado | sin_app_check | sin_mfa (mismo orden que venta/nucleo.js:123)
export function validarConsulta(data) // ver reglas abajo → objeto normalizado
export function inicioDelDiaChile(fecha) // "YYYY-MM-DD" → ms UTC del primer instante de ese día en America/Santiago
export function planConsulta(consulta) // → { igualdades: [campo, op, valor][], desdeMs: number|null, hastaMs: number|null }
export function camposIndice(plan)     // → campos de igualdad en orden (sin timestamp)
export function municipioDe(doc)       // "municipioId" in doc ? doc.municipioId : ("tenantId" in doc ? doc.tenantId : "")
export function verificarLector(perfil) // → { rol, esDevs, municipio, puedeExportar } | ErrorBitacora("sin_permiso")
export function verificarExportador(lector) // lanza ErrorBitacora("sin_permiso", MENSAJES.sin_permiso_exportar) si !puedeExportar
export function municipioDelRegistro(datos, ferias /* Map id→doc */, usuarios /* Map uid→doc */) // string|null
export function visibleParaLector(lector, municipio) // boolean
export function proyectarRegistro(id, datos)       // ítem de la pantalla (lista blanca, sin correo)
export function proyectarParaExportar(id, datos)   // fila para filasCSVHistorial del navegador
export function describirFiltro(consulta)          // "todos" | "feria=…;tipo=…|grupo=…;usuario=…;desde=…;hasta=…" (≤200)
export function documentoAuditoriaExportacion({ perfil, uid, filas, filtro, fecha, marca })
export function aHttpsError(error, HttpsError)
```
Reglas:
- `validarConsulta(data)`: `undefined`/`null` → `{}`. No objeto plano (o array) → `validacion` con mensaje
  `Revisa los filtros de la bitácora: consulta no es válido.` Claves permitidas: `feriaId, tipo, grupo, usuarioUid,
  desde, hasta, cursor, tamano, conOpciones`; otra clave `k` → `Revisa los filtros de la bitácora: ${k} no es válido.`
  (mismo formato para todo error de campo). `""` y `null` = ausente. `feriaId` `/^[A-Za-z0-9_-]{1,128}$/`; `tipo`
  `esTipoEvento`; `grupo` id de `GRUPOS_EVENTO` (con `Object.hasOwn`/`some`); `tipo` y `grupo` juntos → error de campo
  `grupo`; `usuarioUid` `/^[A-Za-z0-9]{1,128}$/`; `cursor` `/^[A-Za-z0-9_-]{1,128}$/`; `desde`/`hasta`
  `/^\d{4}-\d{2}-\d{2}$/` y fecha real (`new Date(Date.UTC(a,m-1,d)).toISOString().slice(0,10) === valor`);
  `desde > hasta` → error de campo `hasta`; `tamano` entero 1..100 (defecto 50); `conOpciones` booleano (defecto false).
  Devuelve siempre las 9 claves (`null` las ausentes).
- `inicioDelDiaChile(fecha)`: prueba `h` en `[3, 4]`: candidato `Date.UTC(a, m-1, d, h)`; vale el que cumpla
  `fechaCupo(new Date(c)) === fecha && fechaCupo(new Date(c - 1)) !== fecha`; si ninguno, prueba `[0..6]` igual; si
  nada, `throw new Error("No se pudo calcular el inicio del día en Chile.")`.
- `planConsulta`: igualdades en orden canónico `tipo` (`["tipo","==",t]` o `["tipo","in",tiposDeGrupo(g)]`),
  `["detalles.feriaId","==",f]`, `["usuarioUid","==",u]`; `desdeMs = inicioDelDiaChile(desde)`;
  `hastaMs = inicioDelDiaChile(día siguiente a hasta)` (exclusivo).
- `verificarLector`: `!perfil` o `perfil.activo === false` → sin_permiso. `rol === "devs"` → lee y exporta;
  `rol === "alcalde"` → lee, no exporta; `rol === "admin"` con `Array.isArray(permisos) && permisos.includes("historial")`
  → lee y exporta; cualquier otro caso → sin_permiso. `municipio = municipioDe(perfil)` (string; si no es string, `""`).
- `municipioDelRegistro`: si `datos.detalles?.feriaId` es string → `ferias.has(id) ? municipioDe(ferias.get(id)) : null`;
  si no, si `datos.usuarioUid` es string → `usuarios.has(uid) ? municipioDe(usuarios.get(uid)) : null`; si no, `""`.
- `visibleParaLector(lector, m)`: `lector.esDevs || m === "" || (m !== null && m === lector.municipio)`.
  (Igual que `mismoMunicipio`: un lector sin municipio NO ve lo de un municipio.)
- `proyectarRegistro(id, datos)` devuelve exactamente: `{ id, tipo, etiqueta, grupo, descripcion, usuarioNombre,
  usuarioUid, fecha, origen, feriaId, feriaNombre, sector, puestoNumero, montoVenta, autorizadoPor, autorizacionId,
  filas, archivo, usuarioAfectadoNombre, resumen }` — `tipo` string o `""`; `descripcion`/`usuarioNombre` string (≤500/≤120)
  o `""`; `fecha` ISO (`timestamp.toDate()` si existe, `Date` si es Date, si no `null`); `origen` `"servidor"` si
  `datos.origen === "funcion"`, si no `"cliente"`; campos de `detalles` (texto ≤200 o número finito) o `null`;
  `resumen = resumenCambio(datos.detalles)`. **Nunca** `usuarioEmail` ni otra clave de `detalles`.
- `proyectarParaExportar(id, datos)` → `{ id, tipo, usuarioNombre, usuarioEmail, timestamp /* ISO|null */, detalles:
  { feriaId, feriaNombre, sector, puestoNumero, montoVenta, filas, fecha, archivo } }` (mismas columnas que
  `CABECERA_HISTORIAL`, `null` lo ausente; nada más de `detalles`).
- `documentoAuditoriaExportacion` → `{ tipo: "historial_exportado", descripcion: "Historial de actividades exportado",
  usuarioEmail: perfil.email ?? "", usuarioNombre: nombreUsuarioSeguro(perfil?.nombre, perfil?.email ?? ""), usuarioUid: uid,
  timestamp: marca, origen: "funcion", detalles: { filas, filtro, fecha, archivo: `historial_${fecha}.csv` } }`.
- `aHttpsError`: `ErrorBitacora` con código en `ESTADO_HTTP` → `new HttpsError(ESTADO_HTTP[c], error.message, { codigo: c })`;
  error con `code === 9` o `code === "failed-precondition"` → `failed-precondition`, `MENSAJES.indice_pendiente`,
  `{ codigo: "indice_pendiente" }`; resto → `unavailable`, `MENSAJES.servicio`, `{ codigo: "servicio" }`.

**Índices** (agregar a `indexes` de `app/firestore.indexes.json`, `collectionGroup: "historial"`,
`queryScope: "COLLECTION"`, campos de igualdad `ASCENDING` + `timestamp` `DESCENDING`):
`[tipo]`, `[detalles.feriaId]`, `[usuarioUid]`, `[tipo, detalles.feriaId]`, `[tipo, usuarioUid]`,
`[detalles.feriaId, usuarioUid]`, `[tipo, detalles.feriaId, usuarioUid]`.

**Test completo** `app/functions/tests/unit/bitacora.test.js`:
```js
// vp-bitacora (Tarea 2): núcleo puro de bitacoraConsultar / bitacoraExportar.
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";
import * as B from "../../src/bitacora/nucleo.js";
import { tiposDeGrupo } from "../../compartido/tiposEvento.js";
import { fechaCupo } from "../../compartido/cupoDiario.js";

const INDICES = JSON.parse(readFileSync(new URL("../../../firestore.indexes.json", import.meta.url), "utf8"));
const codigo = (fn) => { try { fn(); return "ok"; } catch (e) { return e.codigo ?? `sin-codigo:${e.message}`; } };
const req = ({ uid = "u1", mfa = true, app = true } = {}) => ({
  auth: uid ? { uid, token: { firebase: mfa ? { sign_in_second_factor: "phone" } : {} } } : undefined,
  app: app ? {} : undefined,
});
const ESTRICTO = { exigirMfa: true, exigirAppCheck: true };

describe("verificarSesion", () => {
  it("exige sesión, App Check y segundo factor, con mensajes en español", () => {
    expect(() => B.verificarSesion(req({ uid: null }), ESTRICTO)).toThrow("Inicia sesión para consultar la bitácora.");
    expect(() => B.verificarSesion(req({ app: false }), ESTRICTO)).toThrow("La aplicación no pudo verificarse. Recarga la página.");
    expect(() => B.verificarSesion(req({ mfa: false }), ESTRICTO)).toThrow("Se requiere verificación en dos pasos para consultar la bitácora.");
    expect(codigo(() => B.verificarSesion(req({ mfa: false }), ESTRICTO))).toBe("no_autorizado");
    expect(B.verificarSesion(req({ mfa: false, app: false }), { exigirMfa: false, exigirAppCheck: false })).toEqual({ uid: "u1" });
  });
});

describe("validarConsulta", () => {
  const VACIA = { feriaId: null, tipo: null, grupo: null, usuarioUid: null, desde: null, hasta: null, cursor: null, tamano: 50, conOpciones: false };
  it("sin datos: todo nulo y tamaño por defecto; vacíos cuentan como ausentes", () => {
    expect(B.validarConsulta(undefined)).toEqual(VACIA);
    expect(B.validarConsulta(null)).toEqual(VACIA);
    expect(B.validarConsulta({ feriaId: "", tipo: null, desde: "" })).toEqual(VACIA);
  });
  it("acepta una consulta completa", () => {
    expect(B.validarConsulta({ feriaId: "f1", tipo: "venta_registrada", usuarioUid: "abc123", desde: "2026-11-01", hasta: "2026-11-06", cursor: "h01", tamano: 20, conOpciones: true }))
      .toEqual({ feriaId: "f1", tipo: "venta_registrada", grupo: null, usuarioUid: "abc123", desde: "2026-11-01", hasta: "2026-11-06", cursor: "h01", tamano: 20, conOpciones: true });
  });
  it.each([
    [{ x: 1 }], [{ tipo: "tipo_inventado" }], [{ tipo: "constructor" }], [{ grupo: "nada" }], [{ grupo: "toString" }],
    [{ tipo: "venta_registrada", grupo: "ventas" }], [{ feriaId: "a/b" }], [{ usuarioUid: "a b" }], [{ cursor: "../x" }],
    [{ tamano: 0 }], [{ tamano: 101 }], [{ tamano: 2.5 }], [{ tamano: "5" }], [{ desde: "2026-13-01" }], [{ desde: "2026-02-30" }],
    [{ hasta: "06-11-2026" }], [{ desde: "2026-11-07", hasta: "2026-11-06" }], [{ conOpciones: "si" }], [[]], ["texto"],
  ])("rechaza %j con validacion", (data) => {
    expect(codigo(() => B.validarConsulta(data))).toBe("validacion");
  });
  it("el mensaje nombra el filtro", () => {
    expect(() => B.validarConsulta({ tipo: "x" })).toThrow("Revisa los filtros de la bitácora: tipo no es válido.");
    expect(() => B.validarConsulta({ otra: 1 })).toThrow("Revisa los filtros de la bitácora: otra no es válido.");
  });
});

describe("inicioDelDiaChile", () => {
  it("verano UTC-3 e invierno UTC-4", () => {
    expect(B.inicioDelDiaChile("2026-11-06")).toBe(Date.UTC(2026, 10, 6, 3));
    expect(B.inicioDelDiaChile("2026-07-01")).toBe(Date.UTC(2026, 6, 1, 4));
  });
  it("todos los días de 2026, incluidos los cambios de hora, empiezan donde cambia la fecha de Chile", () => {
    for (let ms = Date.UTC(2026, 0, 1); ms < Date.UTC(2027, 0, 1); ms += 86400000) {
      const fecha = new Date(ms).toISOString().slice(0, 10);
      const inicio = B.inicioDelDiaChile(fecha);
      expect(fechaCupo(new Date(inicio)), fecha).toBe(fecha);
      expect(fechaCupo(new Date(inicio - 1)), fecha).not.toBe(fecha);
    }
  });
});

describe("planConsulta e índices", () => {
  it("sin filtros: solo el orden por fecha", () => {
    expect(B.planConsulta(B.validarConsulta({}))).toEqual({ igualdades: [], desdeMs: null, hastaMs: null });
  });
  it("orden canónico tipo, feria, usuario; el grupo va como `in`", () => {
    expect(B.planConsulta(B.validarConsulta({ usuarioUid: "u1", feriaId: "f1", grupo: "ventas" })).igualdades).toEqual([
      ["tipo", "in", tiposDeGrupo("ventas")], ["detalles.feriaId", "==", "f1"], ["usuarioUid", "==", "u1"],
    ]);
    expect(B.planConsulta(B.validarConsulta({ tipo: "venta_registrada" })).igualdades).toEqual([["tipo", "==", "venta_registrada"]]);
  });
  it("el rango es de días de Chile y `hasta` incluye el día completo", () => {
    const p = B.planConsulta(B.validarConsulta({ desde: "2026-11-01", hasta: "2026-11-06" }));
    expect(p.desdeMs).toBe(B.inicioDelDiaChile("2026-11-01"));
    expect(p.hastaMs).toBe(B.inicioDelDiaChile("2026-11-07"));
  });
  const compuestos = INDICES.indexes
    .filter((i) => i.collectionGroup === "historial" && i.queryScope === "COLLECTION")
    .map((i) => i.fields.map((f) => `${f.fieldPath}:${f.order}`).join(","));
  it("cada combinación de filtros tiene su índice compuesto exacto (el emulador no los exige)", () => {
    for (const t of [{}, { tipo: "venta_registrada" }, { grupo: "ventas" }])
      for (const f of [{}, { feriaId: "f1" }])
        for (const u of [{}, { usuarioUid: "u1" }])
          for (const r of [{}, { desde: "2026-11-01", hasta: "2026-11-06" }]) {
            const campos = B.camposIndice(B.planConsulta(B.validarConsulta({ ...t, ...f, ...u, ...r })));
            if (campos.length === 0) continue;
            const esperado = [...campos.map((c) => `${c}:ASCENDING`), "timestamp:DESCENDING"].join(",");
            expect(compuestos, esperado).toContain(esperado);
          }
    expect(compuestos).toHaveLength(7);
  });
  it("sin igualdades basta el índice simple descendente de timestamp", () => {
    const ov = INDICES.fieldOverrides.find((o) => o.collectionGroup === "historial" && o.fieldPath === "timestamp");
    expect(ov.indexes).toContainEqual({ order: "DESCENDING", queryScope: "COLLECTION" });
  });
});

describe("verificarLector y verificarExportador", () => {
  it.each([
    [{ rol: "devs", activo: true }, { rol: "devs", esDevs: true, municipio: "", puedeExportar: true }],
    [{ rol: "alcalde" }, { rol: "alcalde", esDevs: false, municipio: "", puedeExportar: false }],
    [{ rol: "admin", permisos: ["historial"], municipioId: "graneros" }, { rol: "admin", esDevs: false, municipio: "graneros", puedeExportar: true }],
    [{ rol: "admin", permisos: ["ventas", "historial"], tenantId: "rancagua" }, { rol: "admin", esDevs: false, municipio: "rancagua", puedeExportar: true }],
  ])("%j puede leer", (perfil, esperado) => {
    expect(B.verificarLector(perfil)).toEqual(esperado);
  });
  it.each([[null], [{ rol: "vendedor", permisos: ["historial"] }], [{ rol: "admin", permisos: [] }], [{ rol: "admin" }],
    [{ rol: "admin", permisos: "historial" }], [{ rol: "devs", activo: false }], [{ rol: "otro" }]])("%j no puede leer", (perfil) => {
    expect(codigo(() => B.verificarLector(perfil))).toBe("sin_permiso");
  });
  it("exportar: devs o admin con `historial`; el alcalde no", () => {
    expect(() => B.verificarExportador(B.verificarLector({ rol: "alcalde" }))).toThrow("No tienes permiso para exportar la bitácora.");
    expect(codigo(() => B.verificarExportador(B.verificarLector({ rol: "alcalde" })))).toBe("sin_permiso");
    expect(codigo(() => B.verificarExportador(B.verificarLector({ rol: "devs" })))).toBe("ok");
    expect(codigo(() => B.verificarExportador(B.verificarLector({ rol: "admin", permisos: ["historial"] })))).toBe("ok");
  });
});

describe("aislamiento por municipio", () => {
  const ferias = new Map([["fG", { municipioId: "graneros" }], ["fR", { municipioId: "rancagua" }], ["fL", {}], ["fT", { tenantId: "graneros" }]]);
  const usuarios = new Map([["uG", { municipioId: "graneros" }], ["uR", { municipioId: "rancagua" }], ["uL", {}]]);
  it("municipioDelRegistro: por la feria; sin feria, por quien actuó; null si ya no existen", () => {
    expect(B.municipioDelRegistro({ detalles: { feriaId: "fG" }, usuarioUid: "uR" }, ferias, usuarios)).toBe("graneros");
    expect(B.municipioDelRegistro({ detalles: { feriaId: "fT" } }, ferias, usuarios)).toBe("graneros");
    expect(B.municipioDelRegistro({ detalles: { feriaId: "fL" } }, ferias, usuarios)).toBe("");
    expect(B.municipioDelRegistro({ detalles: { feriaId: "borrada" } }, ferias, usuarios)).toBeNull();
    expect(B.municipioDelRegistro({ usuarioUid: "uR" }, ferias, usuarios)).toBe("rancagua");
    expect(B.municipioDelRegistro({ usuarioUid: "uL" }, ferias, usuarios)).toBe("");
    expect(B.municipioDelRegistro({ usuarioUid: "noexiste" }, ferias, usuarios)).toBeNull();
    expect(B.municipioDelRegistro({}, ferias, usuarios)).toBe("");
  });
  it("visibleParaLector sigue a mismoMunicipio de las reglas", () => {
    const g = { esDevs: false, municipio: "graneros" };
    const sin = { esDevs: false, municipio: "" };
    expect(B.visibleParaLector({ esDevs: true, municipio: "" }, null)).toBe(true);
    expect(B.visibleParaLector(g, "graneros")).toBe(true);
    expect(B.visibleParaLector(g, "")).toBe(true);
    expect(B.visibleParaLector(g, "rancagua")).toBe(false);
    expect(B.visibleParaLector(g, null)).toBe(false);
    expect(B.visibleParaLector(sin, "")).toBe(true);
    expect(B.visibleParaLector(sin, "rancagua")).toBe(false);
    expect(B.visibleParaLector(sin, null)).toBe(false);
  });
});

describe("proyecciones", () => {
  it("proyectarRegistro: lista blanca, sin correo ni datos del vecino, con origen y resumen", () => {
    const datos = {
      tipo: "venta_modificada", descripcion: "Venta corregida: puesto #7", usuarioEmail: "op@muni.cl", usuarioNombre: "Operadora",
      usuarioUid: "u1", timestamp: { toDate: () => new Date("2026-11-06T17:05:00.000Z") }, origen: "funcion",
      detalles: { feriaId: "f1", feriaNombre: "Feria", sector: "Sector Molino", puestoNumero: 7, montoAnterior: 5000, montoNuevo: 7000,
        autorizadoPor: "Jefa", autorizacionId: "123456", rut: "12.345.678-5", telefono: "+56 9 1234 5678" },
    };
    expect(B.proyectarRegistro("h1", datos)).toEqual({
      id: "h1", tipo: "venta_modificada", etiqueta: "Venta modificada", grupo: "ventas", descripcion: "Venta corregida: puesto #7",
      usuarioNombre: "Operadora", usuarioUid: "u1", fecha: "2026-11-06T17:05:00.000Z", origen: "servidor",
      feriaId: "f1", feriaNombre: "Feria", sector: "Sector Molino", puestoNumero: 7, montoVenta: null, autorizadoPor: "Jefa",
      autorizacionId: "123456", filas: null, archivo: null, usuarioAfectadoNombre: null, resumen: "Monto: $5.000 → $7.000",
    });
    const texto = JSON.stringify(B.proyectarRegistro("h1", datos));
    for (const pii of ["op@muni.cl", "12.345.678-5", "+56 9 1234 5678"]) expect(texto).not.toContain(pii);
  });
  it("tolera registros legados incompletos y tipos fuera del catálogo", () => {
    expect(B.proyectarRegistro("h2", { tipo: "otro_tipo", timestamp: new Date("2026-11-06T00:00:00Z") })).toMatchObject({
      id: "h2", etiqueta: "Actividad no catalogada", grupo: null, descripcion: "", usuarioNombre: "", usuarioUid: null,
      fecha: "2026-11-06T00:00:00.000Z", origen: "cliente", feriaId: null, resumen: null,
    });
    expect(B.proyectarRegistro("h3", {}).fecha).toBeNull();
  });
  it("proyectarParaExportar conserva solo las columnas del CSV actual", () => {
    expect(B.proyectarParaExportar("h1", {
      tipo: "venta_registrada", usuarioNombre: "Op", usuarioEmail: "op@muni.cl", timestamp: new Date("2026-11-06T17:05:00Z"),
      detalles: { feriaId: "f1", feriaNombre: "F", sector: "S", puestoNumero: 3, montoVenta: 5000, rut: "1-9" },
    })).toEqual({
      id: "h1", tipo: "venta_registrada", usuarioNombre: "Op", usuarioEmail: "op@muni.cl", timestamp: "2026-11-06T17:05:00.000Z",
      detalles: { feriaId: "f1", feriaNombre: "F", sector: "S", puestoNumero: 3, montoVenta: 5000, filas: null, fecha: null, archivo: null },
    });
  });
});

describe("auditoría y errores", () => {
  it("describirFiltro resume los filtros en orden fijo", () => {
    expect(B.describirFiltro(B.validarConsulta({}))).toBe("todos");
    expect(B.describirFiltro(B.validarConsulta({ feriaId: "f1", grupo: "ventas", usuarioUid: "u1", desde: "2026-11-01", hasta: "2026-11-06" })))
      .toBe("feria=f1;grupo=ventas;usuario=u1;desde=2026-11-01;hasta=2026-11-06");
    expect(B.describirFiltro(B.validarConsulta({ tipo: "venta_registrada" }))).toBe("tipo=venta_registrada");
  });
  it("documentoAuditoriaExportacion lleva origen funcion y las claves de la bitácora", () => {
    const marca = Symbol("marca");
    expect(B.documentoAuditoriaExportacion({ perfil: { nombre: "Admin G", email: "ag@muni.cl" }, uid: "ag", filas: 12, filtro: "todos", fecha: "2026-11-06", marca })).toEqual({
      tipo: "historial_exportado", descripcion: "Historial de actividades exportado", usuarioEmail: "ag@muni.cl", usuarioNombre: "Admin G",
      usuarioUid: "ag", timestamp: marca, origen: "funcion",
      detalles: { filas: 12, filtro: "todos", fecha: "2026-11-06", archivo: "historial_2026-11-06.csv" },
    });
  });
  it("aHttpsError: códigos propios, índice pendiente y error genérico sin filtrar el mensaje interno", () => {
    class H extends Error { constructor(c, m, d) { super(m); this.code = c; this.details = d; } }
    const v = B.aHttpsError(new B.ErrorBitacora("validacion", "x"), H);
    expect([v.code, v.message, v.details]).toEqual(["invalid-argument", "x", { codigo: "validacion" }]);
    expect(B.aHttpsError(new B.ErrorBitacora("sin_permiso"), H).code).toBe("permission-denied");
    expect(B.aHttpsError(new B.ErrorBitacora("no_autorizado"), H).code).toBe("unauthenticated");
    expect(B.aHttpsError(new B.ErrorBitacora("sin_registros"), H).code).toBe("not-found");
    const i = B.aHttpsError(Object.assign(new Error("The query requires an index. https://console.firebase.google.com/..."), { code: 9 }), H);
    expect([i.code, i.message, i.details]).toEqual(["failed-precondition", "La bitácora se está preparando (índices en construcción). Inténtalo en unos minutos.", { codigo: "indice_pendiente" }]);
    const s = B.aHttpsError(new Error("detalle interno"), H);
    expect([s.code, s.message, s.details]).toEqual(["unavailable", "No se pudo consultar la bitácora. Inténtalo nuevamente.", { codigo: "servicio" }]);
  });
});
```

**Verificación**
- Rojo: `… verificar.sh vp-bitacora 2 --rojo 'cd app/functions && npx vitest run tests/unit/bitacora.test.js'`
- Verde: `… verificar.sh vp-bitacora 2 'cd app/functions && npm run test:unit && node -e "JSON.parse(require(\"fs\").readFileSync(\"../firestore.indexes.json\",\"utf8\"))"'`
  → `bitacora.test.js` y `nucleo.test.js` en verde; JSON válido.

**Criterios**: núcleo sin imports de Firebase; 7 índices exactos; `nucleo.test.js` de la venta intacto.
Commit: `feat(bitacora): núcleo puro de consulta, permisos por municipio e índices compuestos`.

## Tarea 3 — Handlers `bitacoraConsultar` y `bitacoraExportar` (emulador) y marca de origen en la venta

**Archivos**
- Nuevo `app/functions/src/bitacora/lectura.js`: `export async function recorrerBitacora({ db, plan, cursor, lector, maxItems, maxEscaneo })`
  → `{ docs: [{ id, datos }], siguienteCursor: string|null, escaneados: number, parcial: boolean }`.
  - Consulta base: `db.collection("historial")`, cada igualdad con `.where(campo, op, valor)` en el orden del plan,
    `desdeMs` → `.where("timestamp", ">=", new Date(desdeMs))`, `hastaMs` → `.where("timestamp", "<", new Date(hastaMs))`,
    `.orderBy("timestamp", "desc")`.
  - Si `cursor`: `const s = await db.doc(`historial/${cursor}`).get()`; si no existe →
    `ErrorBitacora("validacion", "Revisa los filtros de la bitácora: cursor no es válido.")`; si existe, `startAfter(s)`.
  - Bucle: `lote = Math.min(LOTE, maxEscaneo - escaneados)`; `snap = await q.limit(lote).startAfter(ultimo?)…get()`.
    Si el lector **no** es devs: junta los `detalles.feriaId` y `usuarioUid` del lote que no estén en caché y los lee
    con **un** `db.getAll(...refs)` (solo si hay refs) → `Map`s. Por cada doc: `escaneados++`, `ultimo = doc`; si
    `visibleParaLector(lector, municipioDelRegistro(datos, ferias, usuarios))` (o lector devs) lo agrega; si se llega a
    `maxItems`, corta. Termina cuando hay `maxItems`, o `escaneados >= maxEscaneo`, o el lote vino incompleto.
  - `agotado` = el último lote vino con menos de `lote` docs **y** se recorrieron todos. `siguienteCursor = agotado ? null : ultimo?.id ?? null`.
    `parcial = !agotado && docs.length < maxItems`.
- Nuevo `app/functions/src/bitacora/consultar.js`: `export function crearBitacoraConsultar({ db, HttpsError, log, opciones })`
  → `async (request)`: `verificarSesion` → `validarConsulta(request.data)` → lee `usuarios/{uid}` → `verificarLector`
  → si hay `feriaId` y el lector no es devs: lee `ferias/{feriaId}`; si no existe o
  `!visibleParaLector(lector, municipioDe(feria))` → `ErrorBitacora("sin_permiso")` → `recorrerBitacora({ maxItems:
  tamano, maxEscaneo: MAX_ESCANEO_PAGINA })` → respuesta `{ registros: docs.map(proyectarRegistro), siguienteCursor,
  parcial }` + si `conOpciones`: `opciones: { ferias, usuarios }` (lee `ferias` y `usuarios` completos; filtra con
  `visibleParaLector(lector, municipioDe(doc))`; `ferias: [{ id, nombre }]`, `usuarios: [{ uid, nombre }]` con
  `nombre = nombreUsuarioSeguro(d.nombre, d.email ?? "")`; ambos ordenados por `nombre.localeCompare(b.nombre, "es")`;
  si `conOpciones` es false, la clave `opciones` **no** existe). Log `log.info("bitacora_consultada", { uid, filtros:
  describirFiltro(consulta), devueltos, escaneados })`; errores: `ErrorBitacora` → `log.warn("bitacora_rechazada", {
  codigo, uid })`, otro → `log.error("bitacora_error", { uid, tipo: error?.name, codigoFirestore: error?.code ?? null })`;
  siempre `throw aHttpsError(error, HttpsError)`. Nunca se loguea el cuerpo ni los registros.
- Nuevo `app/functions/src/bitacora/exportar.js`: `export function crearBitacoraExportar({ db, FieldValue, HttpsError, log, opciones, hoy = () => fechaCupo() })`:
  sesión → `validarConsulta`; si trae `cursor` o `conOpciones: true` → `validacion` (campo `cursor`/`conOpciones`) →
  perfil → `verificarLector` → `verificarExportador` → mismo control de `feriaId` → `recorrerBitacora({ maxItems:
  MAX_EXPORTACION, maxEscaneo: MAX_ESCANEO_EXPORTACION })` → 0 docs → `ErrorBitacora("sin_registros")` (sin auditoría)
  → escribe `db.collection("historial").doc().set(documentoAuditoriaExportacion({ perfil, uid, filas: n, filtro:
  describirFiltro(consulta), fecha: hoy(), marca: FieldValue.serverTimestamp() }))` **antes** de responder →
  `{ registros: docs.map(proyectarParaExportar), filas: n, truncado: siguienteCursor !== null, archivo: `historial_${hoy()}.csv` }`.
- `app/functions/src/index.js`: agrega
  `const EXIGIR_MFA = defineBoolean("EXIGIR_MFA", { default: true, description: "Exigir segundo factor en las funciones administrativas" });`,
  `const opcionesAdmin = () => ({ exigirMfa: EXIGIR_MFA.value() !== false, exigirAppCheck: !enEmulador });` y
  ```js
  export const bitacoraConsultar = onCall(
    { region: REGION, enforceAppCheck: !enEmulador, cors: enEmulador ? true : [...ORIGENES], timeoutSeconds: 60, memory: "256MiB", maxInstances: 5 },
    (request) => consultar(request),
  );
  export const bitacoraExportar = onCall(
    { region: REGION, enforceAppCheck: !enEmulador, cors: enEmulador ? true : [...ORIGENES], timeoutSeconds: 120, memory: "512MiB", maxInstances: 2 },
    (request) => exportarBitacora(request),
  );
  ```
  (`consultar`/`exportarBitacora` creados con `crearBitacoraConsultar`/`crearBitacoraExportar` y `opcionesAdmin`).
  Actualiza el comentario de cabecera para listar las tres funciones.
- `app/functions/src/venta/nucleo.js:339`: `documentoHistorial` agrega `origen: "funcion"` (después de `timestamp`).
  Ajusta `app/functions/tests/unit/nucleo.test.js:301-305` (agrega `origen: "funcion"` al `toEqual`) y
  `app/functions/tests/integracion/registrarVenta.test.js:28` (agrega `origen: "funcion"` al `toMatchObject`).
- Nuevo test `app/functions/tests/integracion/bitacora.test.js`.

**Test completo** `app/functions/tests/integracion/bitacora.test.js`:
```js
// vp-bitacora (Tarea 3): bitacoraConsultar y bitacoraExportar contra el emulador de Firestore.
import { describe, it, expect, beforeEach } from "vitest";
import { FieldValue } from "firebase-admin/firestore";
import { HttpsError } from "firebase-functions/v2/https";
import { db, limpiarFirestore, sembrar, peticion, codigoDe } from "./entorno.js";
import { crearBitacoraConsultar } from "../../src/bitacora/consultar.js";
import { crearBitacoraExportar } from "../../src/bitacora/exportar.js";

const registrosLog = [];
const log = { info: (...a) => registrosLog.push(a), warn: (...a) => registrosLog.push(a), error: (...a) => registrosLog.push(a) };
const opciones = () => ({ exigirMfa: true, exigirAppCheck: true });
const consultar = crearBitacoraConsultar({ db, HttpsError, log, opciones });
const exportar = crearBitacoraExportar({ db, FieldValue, HttpsError, log, opciones, hoy: () => "2026-11-06" });

const T0 = Date.UTC(2026, 10, 6, 15, 0); // 12:00 del 6-nov en Chile (UTC-3)
const h = (n, extra = {}) => ({
  tipo: "venta_registrada", descripcion: `Evento ${n}`, usuarioEmail: "x@prueba.invalid", usuarioNombre: "Op",
  usuarioUid: "uG", timestamp: new Date(T0 - n * 60000), detalles: { feriaId: "fG", feriaNombre: "Feria Graneros" }, ...extra,
});
const USUARIOS = {
  dev: { rol: "devs", activo: true, nombre: "Dev", email: "dev@prueba.invalid" },
  alcalde: { rol: "alcalde", activo: true, municipioId: "graneros", nombre: "Alcalde", email: "alcalde@prueba.invalid" },
  adminG: { rol: "admin", activo: true, permisos: ["historial"], municipioId: "graneros", nombre: "Admin Graneros", email: "ag@prueba.invalid" },
  adminSin: { rol: "admin", activo: true, permisos: ["ventas"], municipioId: "graneros", nombre: "Admin Sin", email: "as@prueba.invalid" },
  adminR: { rol: "admin", activo: true, permisos: ["historial"], municipioId: "rancagua", nombre: "Admin Rancagua", email: "ar@prueba.invalid" },
  vend: { rol: "vendedor", activo: true, feriasAsignadas: ["fG"], nombre: "Vendedora", email: "vend@prueba.invalid" },
  uG: { rol: "vendedor", activo: true, municipioId: "graneros", nombre: "Operadora G", email: "og@prueba.invalid" },
  uR: { rol: "vendedor", activo: true, municipioId: "rancagua", nombre: "Operador R", email: "or@prueba.invalid" },
};
// h01 … h12, del más nuevo al más viejo.
const HISTORIAL = {
  h01: h(1),
  h02: h(2, { tipo: "venta_cancelada" }),
  h03: h(3, { usuarioUid: "uR", detalles: { feriaId: "fR", feriaNombre: "Feria Rancagua" } }),
  h04: h(4, { detalles: { feriaId: "fL", feriaNombre: "Feria legado" } }),
  h05: h(5, { tipo: "usuario_rol_cambiado", detalles: { rolAntes: "vendedor", rolDespues: "admin", usuarioAfectadoNombre: "Op" } }),
  h06: h(6, { tipo: "usuario_rol_cambiado", usuarioUid: "uR", detalles: { rolAntes: "vendedor", rolDespues: "admin" } }),
  h07: h(7, { origen: "funcion" }),
  h08: h(8, { detalles: { feriaId: "fG", rut: "12.345.678-5" } }),
  h09: h(9, { detalles: { feriaId: "borrada" } }),
  h10: h(10, { tipo: "precio_modificado", detalles: { feriaId: "fG", montoAnterior: 5000, montoNuevo: 7000 } }),
  h11: h(11, { usuarioUid: "adminG" }),
  h12: h(60 * 24, { descripcion: "Evento de ayer" }), // 12:00 del 5-nov en Chile
};
async function sembrarTodo() {
  await limpiarFirestore();
  const docs = {
    "ferias/fG": { nombre: "Feria Graneros", municipioId: "graneros", activa: true },
    "ferias/fR": { nombre: "Feria Rancagua", municipioId: "rancagua", activa: true },
    "ferias/fL": { nombre: "Feria legado", activa: true },
  };
  for (const [uid, d] of Object.entries(USUARIOS)) docs[`usuarios/${uid}`] = { uid, ...d };
  for (const [id, d] of Object.entries(HISTORIAL)) docs[`historial/${id}`] = d;
  await sembrar(docs);
}
const ids = (r) => r.registros.map((x) => x.id);
const pedir = (uid, data, extra = {}) => consultar(peticion({ uid, data, ...extra }));
const auditorias = async () => (await db.collection("historial").where("tipo", "==", "historial_exportado").get()).docs.map((d) => d.data());

describe("bitacoraConsultar (emulador)", () => {
  beforeEach(sembrarTodo);

  it("sesión, App Check y segundo factor antes de leer", async () => {
    expect(await codigoDe(consultar({ data: {} }))).toBe("no_autorizado");
    expect(await codigoDe(pedir("dev", {}, { mfa: false }))).toBe("no_autorizado");
    expect(await codigoDe(pedir("dev", {}, { app: false }))).toBe("no_autorizado");
  });

  it("lee devs, alcalde y admin con `historial`; nadie más", async () => {
    for (const uid of ["vend", "adminSin", "uG", "noexiste"]) expect(await codigoDe(pedir(uid, {})), uid).toBe("sin_permiso");
    for (const uid of ["dev", "alcalde", "adminG"]) expect(await codigoDe(pedir(uid, {})), uid).toBe("ok");
  });

  it("devs ve todo, del más nuevo al más viejo, sin cursor al final", async () => {
    const r = await pedir("dev", {});
    expect(ids(r)).toEqual(Object.keys(HISTORIAL));
    expect(r.siguienteCursor).toBeNull();
    expect(r.parcial).toBe(false);
    expect(r).not.toHaveProperty("opciones");
  });

  it("municipio: Graneros no ve lo de Rancagua ni lo que no se puede atribuir", async () => {
    expect(ids(await pedir("adminG", {}))).toEqual(["h01", "h02", "h04", "h05", "h07", "h08", "h10", "h11", "h12"]);
    expect(ids(await pedir("alcalde", {}))).toEqual(["h01", "h02", "h04", "h05", "h07", "h08", "h10", "h11", "h12"]);
    expect(ids(await pedir("adminR", {}))).toEqual(["h03", "h04", "h06"]);
  });

  it("filtrar por una feria de otro municipio (o borrada) es sin_permiso", async () => {
    expect(await codigoDe(pedir("adminG", { feriaId: "fR" }))).toBe("sin_permiso");
    expect(await codigoDe(pedir("adminG", { feriaId: "borrada" }))).toBe("sin_permiso");
    expect(ids(await pedir("dev", { feriaId: "fR" }))).toEqual(["h03"]);
  });

  it("filtros por tipo, grupo, usuario, feria y días de Chile", async () => {
    expect(ids(await pedir("dev", { tipo: "venta_cancelada" }))).toEqual(["h02"]);
    expect(ids(await pedir("dev", { grupo: "usuarios" }))).toEqual(["h05", "h06"]);
    expect(ids(await pedir("dev", { usuarioUid: "uR" }))).toEqual(["h03", "h06"]);
    expect(ids(await pedir("dev", { desde: "2026-11-05", hasta: "2026-11-05" }))).toEqual(["h12"]);
    expect(ids(await pedir("dev", { desde: "2026-11-06" }))).toHaveLength(11);
    expect(ids(await pedir("adminG", { feriaId: "fG", grupo: "ventas" }))).toEqual(["h01", "h02", "h07", "h08", "h10", "h11", "h12"]);
    expect(await codigoDe(pedir("dev", { tipo: "inventado" }))).toBe("validacion");
  });

  it("paginación por cursor sin repetir ni saltar, también con el filtro de municipio", async () => {
    for (const [uid, total] of [["dev", 12], ["adminG", 9]]) {
      const vistos = [];
      let cursor = null;
      let vueltas = 0;
      do {
        const r = await pedir(uid, cursor ? { tamano: 4, cursor } : { tamano: 4 });
        expect(r.registros.length).toBeLessThanOrEqual(4);
        vistos.push(...ids(r));
        cursor = r.siguienteCursor;
        vueltas += 1;
      } while (cursor && vueltas < 10);
      expect(vistos, uid).toHaveLength(total);
      expect(new Set(vistos).size, uid).toBe(total);
    }
    expect(await codigoDe(pedir("dev", { cursor: "noexiste" }))).toBe("validacion");
  });

  it("la respuesta no lleva correos ni datos del vecino; marca el origen y resume el cambio", async () => {
    const r = await pedir("dev", {});
    const texto = JSON.stringify(r) + JSON.stringify(registrosLog);
    for (const pii of ["@prueba.invalid", "12.345.678-5"]) expect(texto).not.toContain(pii);
    const porId = Object.fromEntries(r.registros.map((x) => [x.id, x]));
    expect(porId.h07.origen).toBe("servidor");
    expect(porId.h01.origen).toBe("cliente");
    expect(porId.h10.resumen).toBe("Monto: $5.000 → $7.000");
    expect(porId.h05.resumen).toBe("Rol: vendedor → admin");
    expect(porId.h01.fecha).toBe(new Date(T0 - 60000).toISOString());
  });

  it("conOpciones: ferias y usuarios del municipio del lector, solo id/uid y nombre", async () => {
    const r = await pedir("adminG", { conOpciones: true, tamano: 1 });
    expect(r.opciones.ferias).toEqual([{ id: "fG", nombre: "Feria Graneros" }, { id: "fL", nombre: "Feria legado" }]);
    expect(r.opciones.usuarios.map((u) => u.uid).sort()).toEqual(["adminG", "adminSin", "alcalde", "dev", "uG", "vend"]);
    for (const u of r.opciones.usuarios) expect(Object.keys(u).sort()).toEqual(["nombre", "uid"]);
    expect(JSON.stringify(r.opciones)).not.toContain("@");
  });
});

describe("bitacoraExportar (emulador)", () => {
  beforeEach(sembrarTodo);

  it("exporta devs o admin con `historial`; alcalde y admin sin permiso no", async () => {
    expect(await codigoDe(exportar(peticion({ uid: "alcalde", data: {} })))).toBe("sin_permiso");
    expect(await codigoDe(exportar(peticion({ uid: "adminSin", data: {} })))).toBe("sin_permiso");
    expect(await codigoDe(exportar(peticion({ uid: "dev", data: {}, mfa: false })))).toBe("no_autorizado");
    expect(await auditorias()).toHaveLength(0);
  });

  it("deja la auditoría con origen funcion y devuelve solo las filas del municipio", async () => {
    const r = await exportar(peticion({ uid: "adminG", data: { grupo: "ventas" } }));
    expect(r.registros.map((x) => x.id)).toEqual(["h01", "h02", "h04", "h07", "h08", "h10", "h11", "h12"]);
    expect(r).toMatchObject({ filas: 8, truncado: false, archivo: "historial_2026-11-06.csv" });
    expect(r.registros[0].usuarioEmail).toBe("x@prueba.invalid");
    expect(JSON.stringify(r)).not.toContain("12.345.678-5");
    const a = await auditorias();
    expect(a).toHaveLength(1);
    expect(a[0]).toMatchObject({ usuarioUid: "adminG", origen: "funcion", descripcion: "Historial de actividades exportado",
      detalles: { filas: 8, filtro: "grupo=ventas", fecha: "2026-11-06", archivo: "historial_2026-11-06.csv" } });
    expect(a[0].timestamp.toMillis()).toBeGreaterThan(Date.now() - 120000);
  });

  it("sin registros no exporta ni audita; cursor y conOpciones no se aceptan", async () => {
    expect(await codigoDe(exportar(peticion({ uid: "dev", data: { tipo: "feria_eliminada" } })))).toBe("sin_registros");
    expect(await codigoDe(exportar(peticion({ uid: "dev", data: { cursor: "h01" } })))).toBe("validacion");
    expect(await codigoDe(exportar(peticion({ uid: "dev", data: { conOpciones: true } })))).toBe("validacion");
    expect(await auditorias()).toHaveLength(0);
  });
});
```
Nota: `peticion` de `entorno.js` acepta `{ uid, mfa, app, data }`; `peticion({ uid: "noexiste" })` produce un usuario sin
documento → `sin_permiso`.

**Verificación**
- Rojo: `… verificar.sh vp-bitacora 3 --rojo 'bash /tmp/claude-1000/vp-bitacora/funciones-emu.sh'` (falla: no existen los handlers).
- Verde: `… verificar.sh vp-bitacora 3 'bash /tmp/claude-1000/vp-bitacora/funciones-emu.sh'` → unit + integración de
  funciones en verde (incluidos `registrarVenta.test.js` y `http.test.js`).

**Criterios**: todo filtro y la paginación en el servidor; ni correos (salvo la exportación, como hoy) ni PII en
respuestas y logs; la auditoría de exportación la escribe la función antes de devolver datos; `registrarVenta`
marca `origen: "funcion"`. Commit: `feat(bitacora): funciones bitacoraConsultar y bitacoraExportar con aislamiento por municipio`.

## Tarea 4 — Pipeline (índices y bandera), reglas fijadas por test y documentación

**Archivos**
- `.github/workflows/ci-cd.yml`:
  - job `build`, bloque `env` (junto a `PUBLIC_VENTAS_SERVIDOR`, :195):
    `PUBLIC_FUNCIONES_ACTIVAS: "${{ github.event_name == 'pull_request' && 'false' || vars.PUBLIC_FUNCIONES_ACTIVAS }}"`.
  - job `deploy`, paso nuevo **después** de «Desplegar» y de «Constancia de reglas aplicadas», **antes** de «Borrar
    credencial temporal» (puede ir antes o después de «Desplegar funciones»):
    ```yaml
          - name: Desplegar índices de Firestore
            # Apagado por defecto: solo con la variable de repo DEPLOY_INDEXES en 'true'. Sin --force: un índice que
            # existe en la consola y no en firestore.indexes.json NO se borra. Ver docs/bitacora.md.
            if: vars.DEPLOY_INDEXES == 'true'
            env:
              FIREBASE_PROJECT_ID: "${{ secrets.FIREBASE_PROJECT_ID }}"
              GOOGLE_APPLICATION_CREDENTIALS: "${{ runner.temp }}/firebase-service-account.json"
            run: |
              set -euo pipefail
              test -s "$GOOGLE_APPLICATION_CREDENTIALS"
              npx --yes firebase-tools@15.34.0 deploy --only firestore:indexes \
                --project "$FIREBASE_PROJECT_ID" \
                --non-interactive
    ```
    Antes de escribirlo, **verifica** en el código de firebase-tools 15.34.0 (`npx --yes firebase-tools@15.34.0 --version`
    y luego `grep -rn "force" $(npm root -g … o la caché de npx)/firebase-tools/lib/deploy/firestore/`) que sin `--force`
    no borra índices remotos ausentes del archivo; pega la evidencia (ruta:línea) en `docs/bitacora.md`. Si el
    comportamiento fuese otro, **detente** y repórtalo (no lo cambies por tu cuenta).
- Nuevo `docs/bitacora.md` (raíz del repo): qué hace la bitácora, quién la lee y exporta (permiso `historial`), las
  dos funciones y sus códigos de error, la bandera `PUBLIC_FUNCIONES_ACTIVAS`, el parámetro `EXIGIR_MFA`, la
  activación (Blaze → `DEPLOY_FUNCTIONS=true` → índices → `PUBLIC_FUNCIONES_ACTIVAS=true`), **cómo publicar los
  índices**: (1) recomendado: una vez, a mano, por la persona responsable con
  `npx --yes firebase-tools@15.34.0 deploy --only firestore:indexes --project ferias-graneros` (sin `--force`),
  esperar en la consola a que los 7 índices de `historial` estén «Habilitado»; (2) o `DEPLOY_INDEXES=true` en el
  repo para que el pipeline los publique en cada deploy; mientras se construyen, la función responde
  `indice_pendiente`. La decisión sobre el hash encadenado (texto del Diagnóstico punto 9, con la frase
  «hash encadenado») y la marca `origen`. Rollback: `PUBLIC_FUNCIONES_ACTIVAS=false` (la lista antigua sigue).
- Nuevo test de reglas `app/tests/reglas/historialOrigen.rules.test.js` (caracterización: pasa antes y después; fija
  la garantía en la que se apoya `origen`).
- Nuevo test `app/tests/unit/bitacoraDespliegue.test.js`.

**Test completo** `app/tests/unit/bitacoraDespliegue.test.js`:
```js
// vp-bitacora (Tarea 4): índices, bandera de build, exports de las funciones y documentación.
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";

const leer = (ruta) => readFileSync(new URL(ruta, import.meta.url), "utf8");
const WORKFLOW = leer("../../../.github/workflows/ci-cd.yml");

function bloqueJob(texto, nombre) {
  const cab = new RegExp(`^  ${nombre}:[ \\t]*$`, "m").exec(texto);
  if (!cab) return "";
  const resto = texto.slice(cab.index + cab[0].length);
  const fin = resto.search(/^  [A-Za-z_][\w-]*:[ \t]*$/m);
  return cab[0] + (fin === -1 ? resto : resto.slice(0, fin));
}
const pasos = (bloque) => bloque.split(/^      - (?=name:|uses:)/m).slice(1);

describe("bitácora: pipeline, funciones y documentación", () => {
  it("los índices se publican solo con DEPLOY_INDEXES, sin --force, después de las reglas y antes de borrar la credencial", () => {
    const ps = pasos(bloqueJob(WORKFLOW, "deploy"));
    const i = ps.findIndex((p) => p.startsWith("name: Desplegar índices de Firestore\n"));
    expect(i).toBeGreaterThan(-1);
    const paso = ps[i];
    expect(paso).toContain("if: vars.DEPLOY_INDEXES == 'true'");
    expect(paso).toContain("firebase-tools@15.34.0 deploy --only firestore:indexes");
    expect(paso).toContain("--non-interactive");
    expect(paso).not.toMatch(/--force|continue-on-error|\|\| true/);
    const iReglas = ps.findIndex((p) => p.startsWith("name: Desplegar\n"));
    const iBorrar = ps.findIndex((p) => p.startsWith("name: Borrar credencial temporal\n"));
    expect(i).toBeGreaterThan(iReglas);
    expect(i).toBeLessThan(iBorrar);
    expect(WORKFLOW.match(/deploy --only firestore:indexes/g)).toHaveLength(1);
  });

  it("el build recibe PUBLIC_FUNCIONES_ACTIVAS, apagado en los PR", () => {
    expect(bloqueJob(WORKFLOW, "build")).toContain(
      `PUBLIC_FUNCIONES_ACTIVAS: "\${{ github.event_name == 'pull_request' && 'false' || vars.PUBLIC_FUNCIONES_ACTIVAS }}"`,
    );
  });

  it("index.js exporta las dos funciones con la región fija, App Check y EXIGIR_MFA por defecto", () => {
    const idx = leer("../../functions/src/index.js");
    for (const n of ["bitacoraConsultar", "bitacoraExportar"]) {
      expect(idx, n).toMatch(new RegExp(`export const ${n} = onCall\\(\\s*\\{ region: REGION, enforceAppCheck: !enEmulador`));
    }
    expect(idx).toContain('defineBoolean("EXIGIR_MFA", { default: true');
  });

  it("la documentación cubre activación, índices, permisos y la decisión del hash encadenado", () => {
    const doc = leer("../../../docs/bitacora.md");
    for (const t of ["PUBLIC_FUNCIONES_ACTIVAS", "DEPLOY_INDEXES", "firestore:indexes", "--force", "bitacoraConsultar",
      "bitacoraExportar", "historial", "hash encadenado", "origen", "EXIGIR_MFA", "Blaze", "indice_pendiente"]) {
      expect(doc, t).toContain(t);
    }
  });
});
```

**Test completo** `app/tests/reglas/historialOrigen.rules.test.js`:
```js
// vp-bitacora (Tarea 4): caracterización. La pantalla nueva distingue los registros que escribió
// el servidor por `origen: "funcion"`. Eso solo vale si el navegador NO puede escribir esa marca
// ni los tipos reservados al servidor. Ninguno de los dos cambia la regla (presupuesto de la venta).
import { describe, it, beforeAll, afterAll } from "vitest";
import { addDoc, collection, serverTimestamp } from "firebase/firestore";
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { crearEntorno } from "../helpers/cierre.js";
import { TIPOS_EVENTO } from "../../src/lib/tiposEvento.js";

let e;
beforeAll(async () => { e = await crearEntorno("bitacora-origen"); });
afterAll(async () => { await e.env.cleanup(); });

const registro = (extra = {}) => ({
  tipo: "venta_registrada", descripcion: "Venta de 1 puesto (#1)", usuarioEmail: "vend@prueba.invalid",
  usuarioNombre: "Nombre vend", usuarioUid: "vend", timestamp: serverTimestamp(),
  detalles: { feriaId: "f1", puestoNumero: 1, sector: "Sector Molino" }, ...extra,
});
const escribir = (extra) => addDoc(collection(e.db("vend"), "historial"), registro(extra));
const SOLO_SERVIDOR = Object.entries(TIPOS_EVENTO).filter(([, d]) => d.escritor === "servidor").map(([t]) => t);

describe("bitácora: lo que solo escribe el servidor", () => {
  it("control: el registro normal del navegador pasa", async () => {
    await e.limpiar();
    await assertSucceeds(escribir());
  });

  it("el navegador no puede marcar `origen` (ni como funcion ni con otro valor)", async () => {
    await e.limpiar();
    await assertFails(escribir({ origen: "funcion" }));
    await assertFails(escribir({ origen: "cliente" }));
  });

  it("el navegador no puede escribir los tipos reservados al servidor", async () => {
    await e.limpiar();
    for (const tipo of SOLO_SERVIDOR) await assertFails(escribir({ tipo }), tipo);
  });

  it("nadie puede marcar `municipioId` en un registro desde el navegador", async () => {
    await e.limpiar();
    await assertFails(escribir({ municipioId: "graneros" }));
  });
});
```

**Verificación**
- Rojo: `… verificar.sh vp-bitacora 4 --rojo 'cd app && npx vitest run tests/unit/bitacoraDespliegue.test.js'`
- Verde: `… verificar.sh vp-bitacora 4 'cd app && npx vitest run tests/unit/bitacoraDespliegue.test.js tests/unit/despliegueFunciones.test.js tests/unit/ci.test.js && bash /tmp/claude-1000/vp-bitacora/emu-exec.sh firestore "vitest run tests/reglas/historialOrigen.rules.test.js tests/reglas/historial.rules.test.js --no-file-parallelism"'`
  → verde; `despliegueFunciones.test.js` sigue verde (no se agrega otro `deploy --only …functions`).

**Criterios**: nada se publica sin `DEPLOY_INDEXES`; ningún `--force`; doc con la evidencia de firebase-tools.
Commit: `ci(indices): publicación opcional de índices y bandera PUBLIC_FUNCIONES_ACTIVAS para la bitácora`.

## Tarea 5 — Pantalla: búsqueda en la bitácora (cliente callable único, filtros, cursor, exportación)

**Archivos**
- Nuevo `app/src/lib/funcionesCliente.js`:
  ```js
  // Cliente único de las funciones callable (ADR-001 §4). Fuera de emuladores exige App Check en cada llamada.
  export async function llamarFuncion(nombre, datos, { timeout = 30000 } = {})
  ```
  Igual que `ventaServidorCliente.js:8-18` (`getFunctions(baseFirebase.default, REGION_FUNCIONES)`, emulador con
  `PUBLIC_USAR_EMULADORES` y `PUBLIC_EMULADOR_FUNCTIONS_PORT`), con la instancia de `getFunctions` en caché y un
  `Map` de callables por clave `${nombre}:${timeout}`. Si no es emulador y `!baseFirebase.obtenerAppCheck()` →
  `throw new Error(MENSAJE_SIN_APP_CHECK)` (en cada llamada). Devuelve `data`. No se toca `ventaServidorCliente.js`.
- Nuevo `app/src/lib/bitacoraConsulta.js` (puro):
  ```js
  export const FILTROS_VACIOS = Object.freeze({ feriaId: "", evento: "", usuarioUid: "", desde: "", hasta: "" });
  export const TAMANO_PAGINA = 50;
  export const MENSAJE_ERROR_BITACORA = "No se pudo consultar la bitácora. Inténtalo nuevamente.";
  export const CODIGOS_BITACORA = Object.freeze(["no_autorizado", "sin_permiso", "validacion", "sin_registros", "indice_pendiente", "servicio"]);
  export function solicitudDesdeFiltros(filtros, { cursor = null, conOpciones = false } = {})
    // claves no vacías en el orden feriaId, tipo|grupo, usuarioUid, desde, hasta; evento "tipo:x" → tipo, "grupo:x" → grupo;
    // luego cursor (si hay), conOpciones: true (si true) y siempre tamano: TAMANO_PAGINA al final
  export function solicitudExportacion(filtros) // igual sin cursor, conOpciones ni tamano
  export function mensajeErrorBitacora(error)   // error.message si details.codigo ∈ CODIGOS_BITACORA y message no vacío; si no, MENSAJE_ERROR_BITACORA
  export function fechaHoraChile(iso)           // Intl.DateTimeFormat("es-CL", { timeZone: "America/Santiago", day: "2-digit",
                                                // month: "2-digit", year: "numeric", hour: "2-digit", minute: "2-digit" }); null/inválida → "Sin fecha"
  export function opcionesTipoEvento()          // [{ grupo: { id, etiqueta }, opciones: [{ valor: "grupo:<id>", etiqueta: "Todos: <Etiqueta>" },
                                                //   ...tiposDeGrupo(id).map(t => ({ valor: `tipo:${t}`, etiqueta: etiquetaTipo(t) }))] }]
  ```
- Nuevo `app/src/components/ConsultaBitacora.jsx`, props `{ habilitada, puedeExportar, llamar = llamarFuncion,
  descargar = descargarCsv }` (`descargarCsv(contenido, archivo)` local al archivo, igual a `Historial.jsx:315-330`):
  - `<section aria-labelledby="titulo-busqueda-bitacora">` con `<h2 id="titulo-busqueda-bitacora">Búsqueda en la bitácora</h2>`.
  - `habilitada === false`: `<p>Disponible al activar el plan Blaze</p>` y el formulario dentro de `<fieldset disabled>`;
    **no** llama a `llamar`.
  - Formulario `<form role="search" aria-label="Filtros de la bitácora">` con `<label htmlFor>` visibles:
    «Feria» (`<select>`, primera opción `""` «Todas las ferias», luego `opciones.ferias`), «Tipo de evento» (`""`
    «Todos los tipos», luego un `<optgroup label={grupo.etiqueta}>` por grupo con `opcionesTipoEvento()`), «Usuario»
    (`""` «Todos los usuarios», luego `opciones.usuarios`), «Desde» y «Hasta» (`<input type="date">`). Botones
    `type="submit"` «Buscar» y `type="button"` «Limpiar filtros» (vuelve a `FILTROS_VACIOS` y busca).
  - Al montar (habilitada): `llamar("bitacoraConsultar", solicitudDesdeFiltros(FILTROS_VACIOS, { conOpciones: true }))`
    (dos argumentos exactos), guarda `opciones`. «Buscar»: guarda los filtros como **aplicados**, reinicia la lista y
    llama con `solicitudDesdeFiltros(filtros)`. «Cargar más» (visible solo si hay `siguienteCursor`): agrega a la
    lista con `solicitudDesdeFiltros(aplicados, { cursor })`. Una llamada a la vez (botones deshabilitados mientras).
  - Estado: `<p role="status">` con «Cargando bitácora...» mientras carga; si no, «1 registro cargado» o
    «{n} registros cargados». Sin resultados: «No hay registros con estos filtros.». `parcial`: «Se revisaron muchos
    registros sin completar la página. Usa «Cargar más» para seguir buscando.». Error: `<p role="alert">` con
    `mensajeErrorBitacora(error)`.
  - Lista `<ul aria-label="Resultados de la bitácora">`; cada `<li>`: etiqueta (texto), `descripcion`,
    `usuarioNombre`, `fechaHoraChile(fecha)`, `feriaNombre` si hay, `resumen` si hay, «Autorizado por {autorizadoPor}»
    + « (según el código {autorizacionId})» si hay, y «Registrado por el servidor» si `origen === "servidor"`
    (todo en texto; nunca solo color). Íconos decorativos con `aria-hidden="true"`.
  - Exportar (solo si `puedeExportar`): botón «Exportar CSV» («Registrando exportación...» mientras) →
    `llamar("bitacoraExportar", solicitudExportacion(aplicados), { timeout: 120000 })` →
    `descargar(filasCSVHistorial(r.registros), r.archivo)`; si `r.truncado`: texto «Se exportaron los primeros 5.000
    registros. Acota los filtros para exportar el resto.»; error → `role="alert"` con `mensajeErrorBitacora`.
  - Estilo del panel actual (`bg-white rounded-xl shadow-sm border border-slate-200`), controles ≥ 24×24 px
    (`py-2`), foco visible (`focus-visible:ring-2 focus-visible:ring-amber-500`), sin animaciones nuevas.
- `app/src/components/Historial.jsx`: importa `ConsultaBitacora` y la monta justo antes de la tarjeta de búsqueda/filtros
  actual (la `div` que contiene el input «Buscar por descripción…»):
  `<ConsultaBitacora habilitada={import.meta.env.PUBLIC_FUNCIONES_ACTIVAS === "true"} puedeExportar={rol === "devs" || rol === "admin"} />`.
  La lista de los últimos 500 se mantiene igual.
- Nuevos tests `app/tests/unit/funcionesCliente.test.js` y `app/tests/unit/consultaBitacora.test.js`.

**Test completo** `app/tests/unit/funcionesCliente.test.js`:
```js
// vp-bitacora (Tarea 5): cliente único de funciones callable.
import { describe, it, expect, vi } from "vitest";

const { llamable } = vi.hoisted(() => ({ llamable: vi.fn(async (d) => ({ data: { eco: d } })) }));
vi.mock("firebase/functions", () => ({
  getFunctions: vi.fn(() => ({ instancia: true })),
  httpsCallable: vi.fn(() => llamable),
  connectFunctionsEmulator: vi.fn(),
}));
vi.mock("../../src/lib/firebase.js", () => ({ default: { app: true }, obtenerAppCheck: vi.fn(() => ({})) }));

const fns = await import("firebase/functions");
const base = await import("../../src/lib/firebase.js");
const { llamarFuncion } = await import("../../src/lib/funcionesCliente.js");
const { MENSAJE_SIN_APP_CHECK } = await import("../../src/lib/ventaServidor.js");

describe("llamarFuncion", () => {
  it("llama por nombre en la región de las funciones, devuelve `data` y reutiliza el callable", async () => {
    expect(await llamarFuncion("bitacoraConsultar", { tamano: 5 })).toEqual({ eco: { tamano: 5 } });
    await llamarFuncion("bitacoraConsultar", {});
    expect(fns.getFunctions).toHaveBeenCalledTimes(1);
    expect(fns.getFunctions).toHaveBeenCalledWith({ app: true }, "southamerica-west1");
    expect(fns.httpsCallable).toHaveBeenCalledTimes(1);
    expect(fns.httpsCallable).toHaveBeenCalledWith({ instancia: true }, "bitacoraConsultar", { timeout: 30000 });
    expect(fns.connectFunctionsEmulator).not.toHaveBeenCalled();
  });

  it("otro plazo es otro callable", async () => {
    await llamarFuncion("bitacoraExportar", {}, { timeout: 120000 });
    expect(fns.httpsCallable).toHaveBeenLastCalledWith({ instancia: true }, "bitacoraExportar", { timeout: 120000 });
  });

  it("sin App Check fuera del emulador no llama", async () => {
    base.obtenerAppCheck.mockReturnValueOnce(null);
    llamable.mockClear();
    await expect(llamarFuncion("bitacoraConsultar", {})).rejects.toThrow(MENSAJE_SIN_APP_CHECK);
    expect(llamable).not.toHaveBeenCalled();
  });
});
```

**Test completo** `app/tests/unit/consultaBitacora.test.js`:
```js
// @vitest-environment jsdom
// vp-bitacora (Tarea 5): búsqueda en la bitácora por la función callable.
import { describe, it, expect, vi, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, waitFor, fireEvent } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { violaciones } from "../helpers/axe.js";

globalThis.React = React;
const h = React.createElement;
vi.mock("../../src/lib/firebase.js", () => ({ default: {}, db: {}, auth: { currentUser: null }, obtenerAppCheck: () => null }));
vi.mock("../../src/hooks/useAuth.js", () => ({ useAuth: () => ({ user: { email: "dev@prueba.invalid" }, rol: "devs", signOut: vi.fn() }) }));
vi.mock("../../src/hooks/useFirestore.js", () => ({
  useHistorial: () => ({ historial: [], loading: false, error: null }),
  obtenerHistorialCompleto: vi.fn(),
  registrarHistorial: vi.fn(),
}));

const { default: ConsultaBitacora } = await import("../../src/components/ConsultaBitacora.jsx");
const { default: Historial } = await import("../../src/components/Historial.jsx");
const { solicitudDesdeFiltros, solicitudExportacion, mensajeErrorBitacora, fechaHoraChile, FILTROS_VACIOS } = await import(
  "../../src/lib/bitacoraConsulta.js"
);

afterEach(cleanup);

const REG = (id, extra = {}) => ({
  id, tipo: "venta_registrada", etiqueta: "Venta", grupo: "ventas", descripcion: `Venta ${id}`, usuarioNombre: "Operadora G",
  usuarioUid: "uG", fecha: "2026-11-06T17:05:00.000Z", origen: "cliente", feriaId: "fG", feriaNombre: "Feria Graneros",
  sector: null, puestoNumero: null, montoVenta: null, autorizadoPor: null, autorizacionId: null, filas: null, archivo: null,
  usuarioAfectadoNombre: null, resumen: null, ...extra,
});
const OPCIONES = { ferias: [{ id: "fG", nombre: "Feria Graneros" }], usuarios: [{ uid: "uG", nombre: "Operadora G" }] };
const pagina = (registros, extra = {}) => ({ registros, siguienteCursor: null, parcial: false, opciones: OPCIONES, ...extra });

describe("bitacoraConsulta (puro)", () => {
  it("solicitudDesdeFiltros omite lo vacío y separa tipo de grupo", () => {
    expect(solicitudDesdeFiltros(FILTROS_VACIOS)).toEqual({ tamano: 50 });
    expect(solicitudDesdeFiltros({ feriaId: "fG", evento: "grupo:ventas", usuarioUid: "uG", desde: "2026-11-01", hasta: "2026-11-06" }, { cursor: "h04", conOpciones: true }))
      .toEqual({ feriaId: "fG", grupo: "ventas", usuarioUid: "uG", desde: "2026-11-01", hasta: "2026-11-06", cursor: "h04", conOpciones: true, tamano: 50 });
    expect(solicitudDesdeFiltros({ ...FILTROS_VACIOS, evento: "tipo:venta_cancelada" })).toEqual({ tipo: "venta_cancelada", tamano: 50 });
    expect(solicitudExportacion({ ...FILTROS_VACIOS, feriaId: "fG" })).toEqual({ feriaId: "fG" });
  });
  it("mensajeErrorBitacora: el mensaje del servidor solo con un código conocido", () => {
    expect(mensajeErrorBitacora({ details: { codigo: "sin_permiso" }, message: "No tienes permiso para consultar la bitácora." }))
      .toBe("No tienes permiso para consultar la bitácora.");
    expect(mensajeErrorBitacora({ details: { codigo: "raro" }, message: "stack interno" })).toBe("No se pudo consultar la bitácora. Inténtalo nuevamente.");
    expect(mensajeErrorBitacora(new Error("x"))).toBe("No se pudo consultar la bitácora. Inténtalo nuevamente.");
  });
  it("fechaHoraChile usa la hora de Chile, no la del navegador", () => {
    const t = fechaHoraChile("2026-11-06T17:05:00.000Z");
    expect(t).toContain("06-11-2026");
    expect(t).toContain("14:05");
    expect(fechaHoraChile(null)).toBe("Sin fecha");
    expect(fechaHoraChile("no-es-fecha")).toBe("Sin fecha");
  });
});

describe("ConsultaBitacora", () => {
  it("sin la bandera: deshabilitada, con el texto del ADR y sin llamar al servidor", async () => {
    const llamar = vi.fn();
    const { container } = render(h(ConsultaBitacora, { habilitada: false, puedeExportar: true, llamar }));
    expect(screen.getByRole("heading", { name: "Búsqueda en la bitácora" })).toBeTruthy();
    expect(screen.getByText("Disponible al activar el plan Blaze")).toBeTruthy();
    expect(screen.getByRole("button", { name: "Buscar" }).closest("fieldset").disabled).toBe(true);
    expect(llamar).not.toHaveBeenCalled();
    expect(await violaciones(container)).toEqual([]);
  });

  it("carga con opciones, muestra el registro en texto y pagina con «Cargar más»", async () => {
    const llamar = vi.fn()
      .mockResolvedValueOnce(pagina([REG("h01", { origen: "servidor", resumen: "Monto: $5.000 → $7.000", autorizadoPor: "Jefa", autorizacionId: "123456" })], { siguienteCursor: "h01" }))
      .mockResolvedValueOnce({ registros: [REG("h02")], siguienteCursor: null, parcial: false });
    const { container } = render(h(ConsultaBitacora, { habilitada: true, puedeExportar: false, llamar }));
    await screen.findByText("Venta h01");
    expect(llamar).toHaveBeenNthCalledWith(1, "bitacoraConsultar", { conOpciones: true, tamano: 50 });
    expect(screen.getByText("Registrado por el servidor")).toBeTruthy();
    expect(screen.getByText("Monto: $5.000 → $7.000")).toBeTruthy();
    expect(screen.getByText(/Autorizado por Jefa/)).toBeTruthy();
    expect(screen.getByRole("option", { name: "Feria Graneros" })).toBeTruthy();
    expect(screen.getByRole("option", { name: "Operadora G" })).toBeTruthy();
    expect(screen.queryByRole("button", { name: "Exportar CSV" })).toBeNull();
    expect(await violaciones(container)).toEqual([]);
    await userEvent.click(screen.getByRole("button", { name: "Cargar más" }));
    await screen.findByText("Venta h02");
    expect(llamar).toHaveBeenNthCalledWith(2, "bitacoraConsultar", { cursor: "h01", tamano: 50 });
    expect(screen.getByText("Venta h01")).toBeTruthy();
    expect(screen.queryByRole("button", { name: "Cargar más" })).toBeNull();
    expect(screen.getByRole("status").textContent).toBe("2 registros cargados");
  });

  it("«Buscar» manda los filtros elegidos y reinicia la lista", async () => {
    const llamar = vi.fn()
      .mockResolvedValueOnce(pagina([REG("h01")]))
      .mockResolvedValueOnce({ registros: [REG("h09")], siguienteCursor: null, parcial: false });
    render(h(ConsultaBitacora, { habilitada: true, puedeExportar: false, llamar }));
    await screen.findByText("Venta h01");
    await userEvent.selectOptions(screen.getByLabelText("Feria"), "fG");
    await userEvent.selectOptions(screen.getByLabelText("Tipo de evento"), "grupo:ventas");
    await userEvent.selectOptions(screen.getByLabelText("Usuario"), "uG");
    fireEvent.change(screen.getByLabelText("Desde"), { target: { value: "2026-11-01" } });
    await userEvent.click(screen.getByRole("button", { name: "Buscar" }));
    await screen.findByText("Venta h09");
    expect(llamar).toHaveBeenLastCalledWith("bitacoraConsultar", { feriaId: "fG", grupo: "ventas", usuarioUid: "uG", desde: "2026-11-01", tamano: 50 });
    expect(screen.queryByText("Venta h01")).toBeNull();
    expect(screen.getByRole("status").textContent).toBe("1 registro cargado");
  });

  it("errores, vacío y página parcial se dicen en texto", async () => {
    const error = vi.fn().mockRejectedValue({ details: { codigo: "sin_permiso" }, message: "No tienes permiso para consultar la bitácora." });
    render(h(ConsultaBitacora, { habilitada: true, puedeExportar: false, llamar: error }));
    expect((await screen.findByRole("alert")).textContent).toBe("No tienes permiso para consultar la bitácora.");
    cleanup();
    render(h(ConsultaBitacora, { habilitada: true, puedeExportar: false, llamar: vi.fn().mockResolvedValue(pagina([])) }));
    expect(await screen.findByText("No hay registros con estos filtros.")).toBeTruthy();
    cleanup();
    render(h(ConsultaBitacora, { habilitada: true, puedeExportar: false, llamar: vi.fn().mockResolvedValue(pagina([], { siguienteCursor: "h99", parcial: true })) }));
    expect(await screen.findByText("Se revisaron muchos registros sin completar la página. Usa «Cargar más» para seguir buscando.")).toBeTruthy();
  });

  it("exportar: llama a bitacoraExportar con los filtros aplicados, arma el CSV y lo descarga", async () => {
    const descargar = vi.fn();
    const llamar = vi.fn(async (nombre) => (nombre === "bitacoraConsultar"
      ? pagina([REG("h01")])
      : {
        registros: [{ id: "h01", tipo: "venta_registrada", usuarioNombre: "Op", usuarioEmail: "op@muni.cl", timestamp: "2026-11-06T17:05:00.000Z",
          detalles: { feriaId: "fG", feriaNombre: "Feria Graneros", sector: null, puestoNumero: null, montoVenta: 5000, filas: null, fecha: null, archivo: null } }],
        filas: 1, truncado: true, archivo: "historial_2026-11-06.csv",
      }));
    render(h(ConsultaBitacora, { habilitada: true, puedeExportar: true, llamar, descargar }));
    await screen.findByText("Venta h01");
    await userEvent.click(screen.getByRole("button", { name: "Exportar CSV" }));
    await waitFor(() => expect(descargar).toHaveBeenCalledTimes(1));
    expect(llamar).toHaveBeenLastCalledWith("bitacoraExportar", {}, { timeout: 120000 });
    const [contenido, archivo] = descargar.mock.calls[0];
    expect(archivo).toBe("historial_2026-11-06.csv");
    expect(contenido.startsWith("﻿Fecha,Hora,Tipo")).toBe(true);
    expect(contenido).toContain("op@muni.cl");
    expect(screen.getByText("Se exportaron los primeros 5.000 registros. Acota los filtros para exportar el resto.")).toBeTruthy();
  });
});

describe("pantalla /historial", () => {
  it("sin PUBLIC_FUNCIONES_ACTIVAS monta la búsqueda deshabilitada y conserva la lista de los últimos 500", () => {
    render(h(Historial));
    expect(screen.getByRole("heading", { name: "Búsqueda en la bitácora" })).toBeTruthy();
    expect(screen.getByText("Disponible al activar el plan Blaze")).toBeTruthy();
    expect(screen.getByText("Registro de las últimas 500 acciones realizadas en el sistema")).toBeTruthy();
  });
});
```

**Verificación**
- Rojo: `… verificar.sh vp-bitacora 5 --rojo 'cd app && npx vitest run tests/unit/funcionesCliente.test.js tests/unit/consultaBitacora.test.js'`
- Verde: `… verificar.sh vp-bitacora 5 'cd app && npx vitest run tests/unit/funcionesCliente.test.js tests/unit/consultaBitacora.test.js tests/unit/historialPantalla.test.js tests/unit/historialTipos.test.js tests/unit/historialExportacion.test.js tests/unit/tiposEvento.test.js'`
- UI en vivo (obligatorio, capturas a `/tmp/claude-1000/vp-bitacora/capturas/`): `npm run dev` con emuladores y
  `PUBLIC_FUNCIONES_ACTIVAS=true` (y otra pasada sin la bandera); escritorio 1280 px y móvil 390 px, claro y oscuro;
  recorrido completo con teclado (Tab/Shift+Tab por filtros, Buscar, Cargar más, Exportar), foco visible en cada
  control, estados normal/hover/foco/deshabilitado. Registra el comando de captura con `verificar.sh vp-bitacora 5`.

**Criterios**: sin bandera la pantalla actual no cambia salvo la sección deshabilitada; con bandera todo pasa por
`llamarFuncion`; axe sin violaciones; textos exactos. Commit: `feat(bitacora): búsqueda con filtros, cursor y exportación por función callable`.

## Tarea 6 — Verificación final

Desde la raíz del worktree, cada comando con `verificar.sh vp-bitacora final '<cmd>'`:
1. `cd app && npm run test:unit` → todo verde.
2. `npm --prefix app/functions run verificar-compartido` → `functions/compartido coincide con src/lib.`
3. `bash /tmp/claude-1000/vp-bitacora/funciones-emu.sh` → unit + integración de funciones en verde.
4. `bash /tmp/claude-1000/vp-bitacora/comparar-reglas.sh` → `IDENTICAS` (mismos FAIL que la base; ninguno nuevo; los
   tests de `historialOrigen.rules.test.js` pasan).
5. `cd app && npm run build` → sin errores.
6. `red-team-fuzzer .` → salida 0 (salida 1 = hallazgo alto: corregir y repetir).
7. `universal-pattern-detector --with-semgrep .` → salida 0.
8. `git -C /home/cesar/Dev/muni/.worktrees/vp-bitacora-20261106 diff --stat feature/claude-venta-servidor-20261106...HEAD`
   → solo las rutas de este plan; **no** aparece `app/firestore.rules`.

Criterio: los 8 en verde y registrados en `verificacion.txt`. Si algo de la base ya fallaba, se reporta con evidencia
(no se arregla aquí).

## Fuera de alcance

- Migrar las 25 escrituras de `registrarHistorial` del navegador a funciones y cerrar el `create` del cliente en la
  regla de `historial` (se hará por flujo, con cada función `admin<Accion>`; aquí solo se reservan los 4 tipos nuevos).
- Cerrar la lectura directa de `historial` en las reglas y retirar `useHistorial`/`obtenerHistorialCompleto` (la lista
  de los 500 últimos sigue mientras Blaze no esté activo).
- Emitir los tipos nuevos (`agenda_modificada`, `sectores_modificados`, `usuario_permisos_cambiados`,
  `codigo_autorizacion_emitido`): les toca a los slugs de agenda/sectores, permisos y códigos.
- Hash encadenado y sello diario anclado fuera de Firestore (evaluado y descartado para este slug; ver Diagnóstico 9).
- Backfill de `municipioId`/`origen` en registros antiguos; búsqueda de texto libre en el servidor.
- Asignar el permiso `historial` a los admins actuales (operación de datos; se avisa en `docs/bitacora.md`).
- Publicar índices, funciones o activar Blaze/banderas en producción.
- Cambiar `ventaServidorCliente.js` para que use `funcionesCliente.js`.

PLAN_LISTO
