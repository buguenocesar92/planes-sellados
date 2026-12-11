# Plan: permisos granulares del administrador como fuente única (UI + funciones) y gestión de usuarios por servidor

Slug: `vp-permisos-granulares`. Repo `muni-graneros/venta-puestos`. Base: rama `feature/claude-venta-servidor-20261106`
(worktree de referencia `/home/cesar/Dev/muni/.worktrees/vp-venta-servidor-20261106`, solo lectura). Trabaja en el
worktree que te asigne el arquitecto jefe, rama `feature/minimax-permisos-granulares-20261106` creada desde esa base.
Todas las rutas de este plan son relativas a la raíz del repo; `app/` es la app y `app/functions/` las funciones.

## Instrucciones al constructor (obligatorias)

- TDD por tarea: primero el test (rojo), luego lo mínimo para verde. Registra CADA verificación con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh vp-permisos-granulares <N|final> [--rojo] '<cmd>'`
  (el rojo con `--rojo`, el verde sin él).
- Commits por tarea con `git commit --only -- <rutas>`; si hay archivos nuevos, antes `git add <rutas exactas>`
  (nunca `git add -A` ni `git add .`). Mensajes en español, convencionales (`feat(permisos): …`, `test(reglas): …`),
  sin ninguna atribución a IA ni `Co-Authored-By`.
- No agregues dependencias. Si alguna hiciera falta, versión exacta con `npm view <paquete> version` y detente a avisar.
- No toques `.claude/`, `~/.claude/skills/**`, ni los scripts del arnés de revisión.
- Emulador: el puerto 8380 es de un contenedor ajeno. Copia los envoltorios de referencia a tu carpeta y ajusta `WT`:
  ```bash
  D=/tmp/claude-1000/vp-permisos-granulares; mkdir -p "$D"
  for f in emu-exec.sh funciones-emu.sh comparar-reglas.sh; do
    sed -e "s#^WT=.*#WT=$(git rev-parse --show-toplevel)#" -e "s#/tmp/claude-1000/vp-venta-servidor#$D#g" \
      /tmp/claude-1000/vp-venta-servidor/$f > "$D/$f"; done
  ```
  Todos usan `flock /tmp/claude-1000/emulador-ferias.lock` y una config temporal fuera del repo. Nunca edites
  `app/firebase.test.json` para cambiar puertos.
- Cualquier test existente que pase a fallar porque un `useAuth` simulado de **admin** no trae `permisos` se corrige
  SOLO agregando `permisos: [...PERMISOS]` (importado de `app/src/lib/permisos.js`) a ese mock. Nunca cambies una
  expectativa existente ni borres un test. Nombra esos archivos en el mensaje del commit.
- Datos personales: ni correo del usuario afectado, ni contraseña, ni RUT en logs, historial ni respuestas.

## Diagnóstico

- `app/src/components/GestionUsuarios.jsx:76-104` define `PERMISOS_DISPONIBLES` (los 8 permisos) y `:531-564`
  `permisosInfo`; `:567-569` solo los usa para pintar etiquetas. Ninguna pantalla los consulta.
- `app/src/components/GestionPuestos.jsx:13-17` lo declara: «este chunk SOLO mira `rol` … NO consulta el array
  `permisos[]`». Gates por rol en `:1752`, `:1862`, `:1966`, `:2689` (agregar puesto), `:2729` y `:2765` (eliminar
  puestos), `:3463` (abrir jornada), `:3613`, `:3957-3958` (sobrescribir/anular en el voucher).
- `app/src/components/GestionFerias.jsx:601` (asignar), `:688` (editar), `:915` (eliminar), `:965` (activar), y
  botones `:1346`, `:1388` (enlace Historial), `:1814`, `:1833`, `:1851`, `:1868`: todo por `rol`.
- `app/src/components/Historial.jsx:336` (exportar) y `:367` (acceso) y `:557` (botón Exportar CSV): por `rol`.
- `app/src/components/Dashboard.jsx:557` `puedeOperar = puedeOperarVenta(rol)` (`app/src/lib/accionesVenta.js:10`).
- `app/src/hooks/useAuth.js` lee la ficha `usuarios/{uid}` pero no expone `permisos` ni `municipioId`.
- Servidor: `app/functions/src/venta/nucleo.js:135-152` `verificarPerfil` autoriza `registrarVenta` solo por rol
  (`["devs","admin","vendedor"]`), tenant y feria asignada: un admin sin `ventas` vende por la función.
  `app/functions/src/index.js:46-53` exporta la única callable (`registrarVenta`).
- Reglas: `app/firestore.rules:974-983` `match /usuarios/{uid}`: devs crea/edita/borra desde el cliente y admin
  edita `feriasAsignadas`/`feriaAsignada` (`:980-982`). Solo `gestion_ferias`/`configurar_ferias` se exige y solo
  en ferias con municipio (`:94-114`). `configuracion/{docId}` (`:1718-1733`) solo admite `autorizacion`,
  `tarifas`, `minimizacion`.
- Gestión de usuarios: `GestionUsuarios.jsx:290-366` crea la cuenta Auth en el cliente (`crearCuentaAuth`,
  `app/src/lib/firebase.js:94`) y escribe `usuarios/{uid}` con `setDoc`/`updateDoc`/`deleteDoc` (`:324`, `:347`,
  `:382`, `:470`, `:501`); la bitácora la escribe el cliente (`registroHistorialUsuario`, `:136-151`). Asignación
  de vendedores: `GestionFerias.jsx:633-662` hace `updateDoc` sobre `usuarios/{id}`.
- Copia compartida: `app/functions/scripts/copiarCompartido.mjs:69` `ENTRADAS`; `app/tests/unit/compartidoFunciones.test.js:14`
  fija `toHaveLength(16)`.
- La bandera de build `PUBLIC_FUNCIONES_ACTIVAS` no existe aún (`.github/workflows/ci-cd.yml:195` solo trae
  `PUBLIC_VENTAS_SERVIDOR`). Las Rules no pueden leer variables de build: el interruptor equivalente del lado de
  las reglas es un documento (`configuracion/funciones.usuariosServidor`), igual que `ferias/{id}.ventaServidor`
  (`firestore.rules:185-189`) para la venta.

## Decisiones (para el arquitecto jefe)

1. **Denegar por defecto**: un `admin` sin el campo `permisos`, con un valor que no es lista, o con lista vacía no
   tiene ningún permiso granular. Es un cambio de comportamiento para admins existentes (ver riesgo en Fuera de alcance).
2. `vendedor` y `alcalde` tienen permisos **fijos** (su lista `permisos` se ignora); `devs` todos.
   vendedor = `ventas, sobrescribir_ventas, eliminar_ventas, agregar_puestos, eliminar_puestos`; alcalde = `historial`.
3. El alias heredado `configurar_ferias` cuenta como `gestion_ferias` (las reglas lo aceptan, `firestore.rules:100`).
4. Permiso y código de autorización son ortogonales: el permiso dice **si** puede; el código sigue pidiéndose donde ya
   se pide. Nada del flujo de código cambia.
5. `adminGuardarUsuario` es solo de devs, salvo la acción `asignarFeria` (admin con `gestion_ferias`, mismo
   municipio): sin ella, al apagar la escritura cliente de `usuarios/*` el admin perdería «Asignar vendedores».
6. Interruptor de reglas: `configuracion/funciones { usuariosServidor: bool }`, solo devs. Orden de puesta en
   marcha: desplegar funciones + build con `PUBLIC_FUNCIONES_ACTIVAS=true` → devs enciende `usuariosServidor`.
   Apagarlo (devs, desde la consola o el cliente) es el retorno.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**, es una tabla de datos congelada (`ACCIONES`) y funciones puras
  que la consultan; no hay jerarquía de objetos ni variación de algoritmo que justifique Strategy o Chain of Responsibility.

## Tarea 1 — `permisos.js` fuente única + uso en `registrarVenta` + tabla documentada

**Archivos**
- Nuevo `app/src/lib/permisos.js` (puro: sin imports, sin Firebase/React/`import.meta`).
- Nuevo `docs/PERMISOS-POR-ROL.md`.
- `app/functions/scripts/copiarCompartido.mjs` (`ENTRADAS` += `"permisos.js"`), `npm --prefix app/functions run copiar-compartido`
  → nuevo `app/functions/compartido/permisos.js`.
- `app/tests/unit/compartidoFunciones.test.js:14`: `toHaveLength(16)` → `toHaveLength(17)`.
- `app/functions/src/venta/nucleo.js`: `verificarPerfil` delega en `autorizar`.
- Tests: nuevo `app/tests/unit/permisos.test.js`, nuevo `app/functions/tests/unit/autorizacionGuardia.test.js`,
  `app/functions/tests/unit/nucleo.test.js` (ajuste de casos admin), `app/functions/tests/integracion/entorno.js`
  (usuarios) y `app/functions/tests/integracion/registrarVenta.test.js` (caso nuevo).

**Contrato exacto de `app/src/lib/permisos.js`**

```js
export const PERMISOS;            // frozen: ["gestion_ferias","gestion_puestos","ventas","historial","sobrescribir_ventas","eliminar_ventas","agregar_puestos","eliminar_puestos"]
export const ROLES;               // frozen: ["devs","admin","vendedor","alcalde"]
export const DESCRIPCION_PERMISOS;// frozen array de frozen {id,label,descripcion,requiereCodigo?}: MISMO contenido y orden que GestionUsuarios.jsx:76-104
export const PERMISOS_FIJOS;      // frozen { devs: PERMISOS, vendedor: [ventas,sobrescribir_ventas,eliminar_ventas,agregar_puestos,eliminar_puestos], alcalde: [historial] }
export const ACCIONES;            // frozen; cada valor frozen { etiqueta, roles (frozen), permiso: string|null }
export function perfilActivo(perfil): boolean          // objeto && (!("activo" in perfil) || perfil.activo === true)
export function permisosEfectivos(perfil): string[]     // en orden de PERMISOS; [] si inactivo/rol desconocido/no objeto
export function tienePermiso(perfil, permiso): boolean
export function rolPermite(perfil, accion): boolean     // perfilActivo && ACCIONES[accion].roles.includes(perfil.rol)
export function municipioDe(doc): string                // "municipioId" in d ? d.municipioId : ("tenantId" in d ? d.tenantId : "")
export function operaFeria(perfil, feria, feriaId): boolean // idéntico a nucleo.js:142-151 (feria objeto, vendedor asignado, tenant; devs global)
export function autorizar(perfil, accion, contexto?): { permitido: true } | { permitido: false, motivo: "inactivo"|"rol"|"permiso"|"feria", mensaje: string }
export function puede(perfil, accion, contexto?): boolean
export function motivoNoPuede(perfil, accion, contexto?): string | null
export function permisosFaltantes(perfil, acciones: string[]): string[] // labels de permisos que faltan SOLO en acciones cuyo rol sí se permite; únicos, orden de PERMISOS
export function textoPermisosFaltantes(labels: string[]): string        // "" si vacío
export function perfilDeSesion({ rol, permisos, feriasAsignadas, municipioId }): object | null
export function validarPermisos(lista): { ok: true, permisos: string[] } | { ok: false, mensaje: string }
export function tablaPermisosMarkdown(): string
```

`ACCIONES` (clave → etiqueta / roles / permiso), exacto:

| clave | etiqueta | roles | permiso |
|---|---|---|---|
| crear_feria | Crear feria | devs, admin | gestion_ferias |
| editar_feria | Editar feria, matriz de precios y agenda | devs, admin | gestion_ferias |
| activar_feria | Activar o desactivar feria | devs, admin | gestion_ferias |
| eliminar_feria | Eliminar feria | devs, admin | gestion_ferias |
| asignar_vendedores | Asignar vendedores a una feria | devs, admin | gestion_ferias |
| abrir_jornada | Abrir jornada de venta | devs, admin | gestion_puestos |
| vender | Vender puesto | devs, admin, vendedor | ventas |
| operar_venta | Marcar pago y gestionar una venta hecha | devs, admin, vendedor | ventas |
| sobrescribir_venta | Sobrescribir venta | devs, admin, vendedor | sobrescribir_ventas |
| anular_venta | Anular venta | devs, admin, vendedor | eliminar_ventas |
| agregar_puesto | Agregar puesto | devs, admin, vendedor | agregar_puestos |
| eliminar_puesto | Eliminar puesto | devs, admin, vendedor | eliminar_puestos |
| ver_historial | Ver historial | devs, admin, alcalde | historial |
| exportar_historial | Exportar historial (CSV) | devs, admin | historial |
| gestionar_usuarios | Gestionar usuarios y permisos | devs | null |

Reglas de `autorizar(perfil, accion, contexto)`, en este orden:
1. `ACCIONES[accion]` no existe (usar `Object.hasOwn`) → `throw new Error(\`Acción desconocida: ${accion}\`)`.
2. `!perfilActivo(perfil)` → `{permitido:false, motivo:"inactivo", mensaje:"Tu cuenta no está activa."}`.
3. rol no incluido → `{…, motivo:"rol", mensaje:"Tu rol no permite esta acción."}`.
4. permiso no nulo y `!tienePermiso` → `{…, motivo:"permiso", mensaje:\`Te falta el permiso «${label}». Pídeselo a un superadmin.\`}` (label de `DESCRIPCION_PERMISOS`).
5. si `contexto` es objeto y `Object.hasOwn(contexto, "feriaId")` y `!operaFeria(perfil, contexto.feria, contexto.feriaId)` → `{…, motivo:"feria", mensaje:"No tienes permiso para operar esta feria."}`.
6. `{ permitido: true }`.

`permisosEfectivos`: admin → `PERMISOS.filter(p => normalizados.has(p))` donde `normalizados` mapea `configurar_ferias`→`gestion_ferias`
y descarta desconocidos; si `perfil.permisos` no es array → `[]`. devs/vendedor/alcalde → copia de `PERMISOS_FIJOS[rol]`.

`textoPermisosFaltantes`: 1 → `Tu cuenta no tiene el permiso «A». Las acciones que lo requieren están deshabilitadas: pídeselo a un superadmin.`;
≥2 → `Tu cuenta no tiene los permisos «A», «B». Las acciones que los requieren están deshabilitadas: pídeselos a un superadmin.`

`perfilDeSesion`: rol no string vacío/nulo → `null`; si no `{ rol, permisos: Array.isArray(permisos) ? [...permisos] : [], activo: true, feriasAsignadas: Array.isArray(feriasAsignadas) ? [...feriasAsignadas] : [], municipioId: typeof municipioId === "string" ? municipioId : "" }`.

`validarPermisos`: no array → `{ok:false, mensaje:"Los permisos deben ser una lista."}`; algún elemento fuera de `PERMISOS`
(tras mapear el alias) → `{ok:false, mensaje:"Permiso desconocido."}`; si no `{ok:true, permisos}` únicos en orden de `PERMISOS`.

`tablaPermisosMarkdown()`: encabezado `| Acción | Superadmin (devs) | Admin | Vendedor | Alcalde |`, separador
`|---|---|---|---|---|`, una fila por acción en el orden de `ACCIONES`; celda: rol no permitido → `No`; devs → `Sí`;
admin → `Con «<label>»` si hay permiso, `Sí` si no; vendedor/alcalde → `Sí` si permiso nulo o en `PERMISOS_FIJOS[rol]`,
si no `No`. Líneas unidas con `"\n"`, sin salto final.

`docs/PERMISOS-POR-ROL.md`: título, una sección «Cómo leer la tabla» (permiso ≠ código; admin sin permisos marcados =
sin acceso a esas acciones; los permisos se cambian en Gestión de Usuarios, solo superadmin; la autorización real la
hace el servidor en las funciones y, para la escritura directa del navegador que aún existe, las reglas por rol) y la
tabla entre los marcadores `<!-- tabla-permisos:inicio -->` y `<!-- tabla-permisos:fin -->` (cada marcador en su
línea), copiada de la salida de `node -e 'import("./app/src/lib/permisos.js").then(m=>console.log(m.tablaPermisosMarkdown()))'`.

**Servidor**: en `app/functions/src/venta/nucleo.js` importa `autorizar` de `../../compartido/permisos.js` y deja:
```js
export function verificarPerfil(perfil, feria, feriaId) {
  const r = autorizar(perfil, "vender", { feria, feriaId });
  if (!r.permitido) throw new ErrorVenta("sin_permiso", r.motivo === "permiso" ? r.mensaje : MENSAJES.sin_permiso);
}
```

**Test 1 — `app/tests/unit/permisos.test.js`**

```js
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";
import {
  PERMISOS, ROLES, ACCIONES, DESCRIPCION_PERMISOS, PERMISOS_FIJOS,
  perfilActivo, permisosEfectivos, tienePermiso, rolPermite, autorizar, puede, motivoNoPuede, operaFeria,
  perfilDeSesion, permisosFaltantes, textoPermisosFaltantes, validarPermisos, tablaPermisosMarkdown,
} from "../../src/lib/permisos.js";

const admin = (permisos, extra = {}) => ({ rol: "admin", activo: true, permisos, ...extra });
const devs = { rol: "devs", activo: true };
const vend = { rol: "vendedor", activo: true, feriasAsignadas: ["f1"] };
const alcalde = { rol: "alcalde", activo: true };
const FERIA = { nombre: "Feria sintética" };

describe("catálogo de permisos", () => {
  it("los ocho permisos, en el orden de Gestión de Usuarios, con su descripción", () => {
    expect(PERMISOS).toEqual(["gestion_ferias", "gestion_puestos", "ventas", "historial", "sobrescribir_ventas", "eliminar_ventas", "agregar_puestos", "eliminar_puestos"]);
    expect(DESCRIPCION_PERMISOS.map((p) => p.id)).toEqual([...PERMISOS]);
    expect(DESCRIPCION_PERMISOS.map((p) => p.label)).toEqual(["Gestión de Ferias", "Gestión de Puestos", "Registrar Ventas", "Ver Historial", "Sobrescribir Ventas", "Eliminar Ventas", "Agregar Puestos", "Eliminar Puestos"]);
    expect(ROLES).toEqual(["devs", "admin", "vendedor", "alcalde"]);
  });
  it("cada acción tiene etiqueta, roles conocidos y un permiso conocido o null", () => {
    expect(Object.keys(ACCIONES)).toHaveLength(15);
    for (const [id, a] of Object.entries(ACCIONES)) {
      expect(a.etiqueta, id).toMatch(/\S/);
      for (const r of a.roles) expect(ROLES, id).toContain(r);
      expect(a.permiso === null || PERMISOS.includes(a.permiso), id).toBe(true);
    }
  });
  it("todo está congelado", () => {
    for (const v of [PERMISOS, ROLES, ACCIONES, ACCIONES.vender, ACCIONES.vender.roles, PERMISOS_FIJOS, PERMISOS_FIJOS.vendedor, DESCRIPCION_PERMISOS, DESCRIPCION_PERMISOS[0]]) {
      expect(Object.isFrozen(v)).toBe(true);
    }
  });
});

describe("permisosEfectivos", () => {
  it("devs todos; vendedor y alcalde fijos", () => {
    expect(permisosEfectivos(devs)).toEqual([...PERMISOS]);
    expect(permisosEfectivos(vend)).toEqual(["ventas", "sobrescribir_ventas", "eliminar_ventas", "agregar_puestos", "eliminar_puestos"]);
    expect(permisosEfectivos(alcalde)).toEqual(["historial"]);
  });
  it("admin: solo los marcados, únicos, en orden canónico; configurar_ferias cuenta como gestion_ferias; desconocidos fuera", () => {
    expect(permisosEfectivos(admin(["historial", "ventas", "ventas", "inventado"]))).toEqual(["ventas", "historial"]);
    expect(permisosEfectivos(admin(["configurar_ferias"]))).toEqual(["gestion_ferias"]);
  });
  it("admin sin lista, con lista no-array o vacía → ninguno (denegar por defecto)", () => {
    expect(permisosEfectivos({ rol: "admin", activo: true })).toEqual([]);
    expect(permisosEfectivos(admin("ventas"))).toEqual([]);
    expect(permisosEfectivos(admin([]))).toEqual([]);
  });
  it("vendedor y alcalde ignoran la lista de su ficha", () => {
    expect(permisosEfectivos({ ...vend, permisos: ["gestion_ferias"] })).not.toContain("gestion_ferias");
    expect(permisosEfectivos({ ...alcalde, permisos: [...PERMISOS] })).toEqual(["historial"]);
  });
  it("inactivo, activo null, rol desconocido o perfil nulo → ninguno; activo ausente = activo", () => {
    expect(permisosEfectivos({ ...devs, activo: false })).toEqual([]);
    expect(permisosEfectivos({ ...devs, activo: null })).toEqual([]);
    expect(permisosEfectivos({ rol: "superusuario", activo: true })).toEqual([]);
    expect(permisosEfectivos(null)).toEqual([]);
    expect(perfilActivo({ rol: "devs" })).toBe(true);
    expect(permisosEfectivos({ rol: "devs" })).toEqual([...PERMISOS]);
    expect(tienePermiso(admin(["ventas"]), "ventas")).toBe(true);
    expect(tienePermiso(admin(["ventas"]), "historial")).toBe(false);
  });
});

// [acción, devs, admin con el permiso, admin sin él, vendedor, alcalde]
const MATRIZ = [
  ["crear_feria", true, true, false, false, false],
  ["editar_feria", true, true, false, false, false],
  ["activar_feria", true, true, false, false, false],
  ["eliminar_feria", true, true, false, false, false],
  ["asignar_vendedores", true, true, false, false, false],
  ["abrir_jornada", true, true, false, false, false],
  ["vender", true, true, false, true, false],
  ["operar_venta", true, true, false, true, false],
  ["sobrescribir_venta", true, true, false, true, false],
  ["anular_venta", true, true, false, true, false],
  ["agregar_puesto", true, true, false, true, false],
  ["eliminar_puesto", true, true, false, true, false],
  ["ver_historial", true, true, false, false, true],
  ["exportar_historial", true, true, false, false, false],
  ["gestionar_usuarios", true, false, false, false, false],
];

describe("matriz rol × acción", () => {
  it.each(MATRIZ)("%s", (accion, d, adminCon, adminSin, v, a) => {
    const p = ACCIONES[accion].permiso;
    expect(puede(devs, accion)).toBe(d);
    expect(puede(admin(p ? [p] : [...PERMISOS]), accion)).toBe(adminCon);
    expect(puede(admin(p ? PERMISOS.filter((x) => x !== p) : []), accion)).toBe(adminSin);
    expect(puede(vend, accion)).toBe(v);
    expect(puede(alcalde, accion)).toBe(a);
    expect(puede({ rol: "devs", activo: false }, accion)).toBe(false);
  });
  it("la matriz cubre todas las acciones", () => {
    expect(MATRIZ.map((f) => f[0]).sort()).toEqual(Object.keys(ACCIONES).sort());
  });
});

describe("autorizar y motivos", () => {
  it("motivos y mensajes exactos", () => {
    expect(autorizar({ ...devs, activo: false }, "vender")).toEqual({ permitido: false, motivo: "inactivo", mensaje: "Tu cuenta no está activa." });
    expect(autorizar(null, "vender")).toEqual({ permitido: false, motivo: "inactivo", mensaje: "Tu cuenta no está activa." });
    expect(autorizar(alcalde, "vender")).toEqual({ permitido: false, motivo: "rol", mensaje: "Tu rol no permite esta acción." });
    expect(autorizar(admin([]), "crear_feria")).toEqual({ permitido: false, motivo: "permiso", mensaje: "Te falta el permiso «Gestión de Ferias». Pídeselo a un superadmin." });
    expect(autorizar(vend, "vender", { feria: FERIA, feriaId: "f2" })).toEqual({ permitido: false, motivo: "feria", mensaje: "No tienes permiso para operar esta feria." });
    expect(autorizar(vend, "vender", { feria: FERIA, feriaId: "f1" })).toEqual({ permitido: true });
    expect(autorizar(vend, "vender", { feria: null, feriaId: "f1" }).motivo).toBe("feria");
  });
  it("acción desconocida es un error de programación", () => {
    expect(() => autorizar(devs, "volar")).toThrow("Acción desconocida: volar");
    expect(() => autorizar(devs, "toString")).toThrow("Acción desconocida: toString");
  });
  it("motivoNoPuede y rolPermite", () => {
    expect(motivoNoPuede(devs, "crear_feria")).toBeNull();
    expect(motivoNoPuede(admin([]), "ver_historial")).toBe("Te falta el permiso «Ver Historial». Pídeselo a un superadmin.");
    expect(rolPermite(admin([]), "crear_feria")).toBe(true);
    expect(rolPermite(vend, "crear_feria")).toBe(false);
  });
  it("operaFeria: el mismo criterio de tenant y asignación que registrarVenta", () => {
    const feriaTenant = { ...FERIA, municipioId: "graneros" };
    expect(operaFeria(admin(["ventas"], { municipioId: "rancagua" }), feriaTenant, "f1")).toBe(false);
    expect(operaFeria(admin(["ventas"]), feriaTenant, "f1")).toBe(false);
    expect(operaFeria(admin(["ventas"], { municipioId: "graneros" }), feriaTenant, "f1")).toBe(true);
    expect(operaFeria(admin(["ventas"], { tenantId: "graneros" }), { ...FERIA, tenantId: "graneros" }, "f1")).toBe(true);
    expect(operaFeria(devs, feriaTenant, "f1")).toBe(true);
    expect(operaFeria(admin(["ventas"], { municipioId: "rancagua" }), FERIA, "f1")).toBe(true);
    expect(operaFeria(vend, FERIA, "f2")).toBe(false);
  });
});

describe("apoyo a la UI", () => {
  it("permisosFaltantes: solo acciones que el rol sí permite; únicos y en orden", () => {
    expect(permisosFaltantes(admin([]), ["ver_historial", "crear_feria", "editar_feria"])).toEqual(["Gestión de Ferias", "Ver Historial"]);
    expect(permisosFaltantes(vend, ["crear_feria"])).toEqual([]);
    expect(permisosFaltantes(devs, Object.keys(ACCIONES))).toEqual([]);
  });
  it("textoPermisosFaltantes: singular, plural y vacío", () => {
    expect(textoPermisosFaltantes([])).toBe("");
    expect(textoPermisosFaltantes(["Gestión de Ferias"])).toBe("Tu cuenta no tiene el permiso «Gestión de Ferias». Las acciones que lo requieren están deshabilitadas: pídeselo a un superadmin.");
    expect(textoPermisosFaltantes(["Gestión de Ferias", "Ver Historial"])).toBe("Tu cuenta no tiene los permisos «Gestión de Ferias», «Ver Historial». Las acciones que los requieren están deshabilitadas: pídeselos a un superadmin.");
  });
  it("perfilDeSesion arma el perfil desde useAuth", () => {
    expect(perfilDeSesion({ rol: "admin", permisos: ["ventas"], feriasAsignadas: [], municipioId: "graneros" })).toEqual({ rol: "admin", permisos: ["ventas"], activo: true, feriasAsignadas: [], municipioId: "graneros" });
    expect(perfilDeSesion({ rol: "admin" })).toEqual({ rol: "admin", permisos: [], activo: true, feriasAsignadas: [], municipioId: "" });
    expect(perfilDeSesion({ rol: null })).toBeNull();
  });
  it("validarPermisos", () => {
    expect(validarPermisos(["historial", "ventas", "ventas"])).toEqual({ ok: true, permisos: ["ventas", "historial"] });
    expect(validarPermisos(["configurar_ferias"])).toEqual({ ok: true, permisos: ["gestion_ferias"] });
    expect(validarPermisos(["root"])).toEqual({ ok: false, mensaje: "Permiso desconocido." });
    expect(validarPermisos("ventas")).toEqual({ ok: false, mensaje: "Los permisos deben ser una lista." });
  });
});

describe("tabla rol × permiso para el manual", () => {
  const tabla = tablaPermisosMarkdown();
  it("filas exactas", () => {
    const lineas = tabla.split("\n");
    expect(lineas[0]).toBe("| Acción | Superadmin (devs) | Admin | Vendedor | Alcalde |");
    expect(lineas[1]).toBe("|---|---|---|---|---|");
    expect(lineas).toHaveLength(2 + Object.keys(ACCIONES).length);
    expect(lineas).toContain("| Crear feria | Sí | Con «Gestión de Ferias» | No | No |");
    expect(lineas).toContain("| Vender puesto | Sí | Con «Registrar Ventas» | Sí | No |");
    expect(lineas).toContain("| Ver historial | Sí | Con «Ver Historial» | No | Sí |");
    expect(lineas).toContain("| Gestionar usuarios y permisos | Sí | No | No | No |");
  });
  it("docs/PERMISOS-POR-ROL.md trae la tabla vigente entre sus marcadores", () => {
    const doc = readFileSync(new URL("../../../docs/PERMISOS-POR-ROL.md", import.meta.url), "utf8");
    expect(doc).toContain(`<!-- tabla-permisos:inicio -->\n${tabla}\n<!-- tabla-permisos:fin -->`);
  });
});
```

**Test 2 — ajustes servidor**

`app/functions/tests/unit/nucleo.test.js`, en `describe("verificarPerfil")` reemplaza el `it("tenant: …")` por:
```js
  it("tenant: distinto → sin_permiso; igual, devs o feria sin tenant → pasa", () => {
    const feriaTenant = { ...FERIA, municipioId: "graneros" };
    const v = ["ventas"];
    expect(codigoDe(() => verificarPerfil({ rol: "admin", permisos: v, municipioId: "rancagua" }, feriaTenant, "f1"))).toBe("sin_permiso");
    expect(codigoDe(() => verificarPerfil({ rol: "admin", permisos: v }, feriaTenant, "f1"))).toBe("sin_permiso");
    expect(codigoDe(() => verificarPerfil({ rol: "admin", permisos: v, municipioId: "graneros" }, feriaTenant, "f1"))).toBe("ok");
    expect(codigoDe(() => verificarPerfil({ rol: "admin", permisos: v, tenantId: "graneros" }, { ...FERIA, tenantId: "graneros" }, "f1"))).toBe("ok");
    expect(codigoDe(() => verificarPerfil({ rol: "devs" }, feriaTenant, "f1"))).toBe("ok");
    expect(codigoDe(() => verificarPerfil({ rol: "admin", permisos: v, municipioId: "rancagua" }, FERIA, "f1"))).toBe("ok");
  });
  it("permiso granular: admin sin «ventas» no vende y el mensaje lo dice", () => {
    let error;
    try { verificarPerfil({ rol: "admin", permisos: ["historial"] }, FERIA, "f1"); } catch (e) { error = e; }
    expect(error.codigo).toBe("sin_permiso");
    expect(error.message).toBe("Te falta el permiso «Registrar Ventas». Pídeselo a un superadmin.");
    expect(codigoDe(() => verificarPerfil({ rol: "admin" }, FERIA, "f1"))).toBe("sin_permiso");
  });
```

`app/functions/tests/integracion/entorno.js`, en `USUARIOS`: agrega `permisos: ["ventas"]` a `adminOtro` y
`adminGraneros`, y agrega
`adminSinVentas: { rol: "admin", activo: true, municipioId: "graneros", permisos: ["historial"], nombre: "Admin Sin Ventas", email: "adminsinventas@prueba.invalid" },`.

`app/functions/tests/integracion/registrarVenta.test.js`, dentro del primer `describe`, agrega:
```js
  it("admin sin el permiso «ventas» → sin_permiso, sin escribir nada", async () => {
    expect(await codigoDe(crearManejador()(peticion({ uid: "adminSinVentas", data: solicitud() })))).toBe("sin_permiso");
    expect(await contar("historial")).toBe(0);
    expect(await leer(RUTA("molino_1"))).toBeNull();
  });
```

**Test 3 — guardia: toda callable autoriza con `permisos.js`** (`app/functions/tests/unit/autorizacionGuardia.test.js`)
```js
import { describe, it, expect } from "vitest";
import { readFileSync, readdirSync, existsSync } from "node:fs";
import { join, dirname } from "node:path";
import { fileURLToPath } from "node:url";

const SRC = fileURLToPath(new URL("../../src/", import.meta.url));
const archivos = (dir) => readdirSync(dir, { withFileTypes: true }).flatMap((e) =>
  e.isDirectory() ? archivos(join(dir, e.name)) : e.name.endsWith(".js") ? [join(dir, e.name)] : []);

describe("toda función callable autoriza con la fuente única de permisos", () => {
  const manejadores = archivos(SRC).filter((f) => /export function crear[A-Z]\w*\s*\(/.test(readFileSync(f, "utf8")));
  it("hay al menos un manejador", () => { expect(manejadores.length).toBeGreaterThan(0); });
  it.each(manejadores.map((f) => [f.slice(SRC.length), f]))("%s usa autorizar() de compartido/permisos.js", (_n, f) => {
    const nucleo = join(dirname(f), "nucleo.js");
    const textos = [readFileSync(f, "utf8"), existsSync(nucleo) ? readFileSync(nucleo, "utf8") : ""].join("\n");
    expect(textos).toMatch(/from\s+["'](\.\.\/)+compartido\/permisos\.js["']/);
    expect(textos).toMatch(/\bautorizar\(/);
  });
  it("cada onCall de index.js usa un manejador creado con crear*", () => {
    const index = readFileSync(join(SRC, "index.js"), "utf8");
    const llamadas = index.match(/onCall\(/g) ?? [];
    const fabricas = index.match(/=\s*crear[A-Z]\w*\(/g) ?? [];
    expect(llamadas.length).toBeGreaterThan(0);
    expect(fabricas.length).toBe(llamadas.length);
  });
});
```

**Verificación**
```bash
cd app && npx vitest run tests/unit/permisos.test.js tests/unit/compartidoFunciones.test.js   # rojo antes, verde después
npm --prefix app/functions run verificar-compartido   # "functions/compartido coincide con src/lib."
npm --prefix app/functions run test:unit              # verde
bash /tmp/claude-1000/vp-permisos-granulares/funciones-emu.sh   # integración verde (incluye adminSinVentas)
```
**Aceptación**: los 4 comandos en verde; `docs/PERMISOS-POR-ROL.md` existe con la tabla; `verificarPerfil` ya no
tiene lista de roles propia.

## Tarea 2 — función callable `adminGuardarUsuario`

**Archivos**
- Nuevo `app/src/lib/usuarioAdmin.js` (puro): mueve `TIPOS_USUARIO` y `registroHistorialUsuario` desde
  `GestionUsuarios.jsx:118-151` (el componente los **re-exporta**: `export { TIPOS_USUARIO, registroHistorialUsuario } from "../lib/usuarioAdmin.js";`
  para no romper `tests/unit/historialUsuarios.test.js`), y agrega `MENSAJES_USUARIO` y `validarUsuarioAdmin`.
  Importa solo `./permisos.js`.
- `copiarCompartido.mjs` `ENTRADAS` += `"usuarioAdmin.js"`; `compartidoFunciones.test.js` → `toHaveLength(18)`; recopiar.
- Nuevos `app/functions/src/usuarios/nucleo.js` y `app/functions/src/usuarios/adminGuardarUsuario.js`.
- `app/functions/src/index.js`: `import { getAuth } from "firebase-admin/auth";`, parámetro
  `ADMIN_EXIGIR_MFA = defineBoolean("ADMIN_EXIGIR_MFA", { default: true, description: "Exigir segundo factor para gestionar usuarios" })`
  y `export const adminGuardarUsuario = onCall({ region: REGION, enforceAppCheck: !enEmulador, cors: enEmulador ? true : [...ORIGENES], timeoutSeconds: 30, memory: "256MiB", maxInstances: 5 }, (request) => manejarAdmin(request));`
  con `const manejarAdmin = crearAdminGuardarUsuario({ db: getFirestore(), auth: getAuth(), FieldValue, HttpsError, log: logger, opciones: () => ({ exigirMfa: ADMIN_EXIGIR_MFA.value() !== false, exigirAppCheck: !enEmulador }) });`
- Tests: nuevos `app/tests/unit/usuarioAdmin.test.js`, `app/functions/tests/unit/usuariosNucleo.test.js`,
  `app/functions/tests/integracion/adminGuardarUsuario.test.js`; `entorno.js` (usuarios, `limpiarAuth`,
  `crearManejadorAdmin`); `http.test.js` (un caso).

**Contrato `app/src/lib/usuarioAdmin.js`**
```js
export const TIPOS_USUARIO;              // igual que hoy (7 tipos)
export function registroHistorialUsuario(tipo, { nombreUsuario, rolAntes, rolDespues }); // igual que hoy
export const MENSAJES_USUARIO = Object.freeze({
  obligatorios: "Por favor complete todos los campos obligatorios",
  password: "Por favor ingrese una contraseña",
  passwordCorta: "La contraseña debe tener al menos 6 caracteres",
  passwordLarga: "La contraseña no puede superar los 128 caracteres",
  email: "Por favor ingrese un correo electrónico válido",
  nombreLargo: "El nombre no puede superar los 120 caracteres",
  rol: "Rol no válido",
  permisos: "Permiso desconocido.",
  ferias: "Ferias asignadas no válidas",
  municipio: "Municipio no válido",
  campo: "Dato no permitido en el formulario",
});
export function validarUsuarioAdmin(datos, { modo }): { ok: true, valor } | { ok: false, campo: string|null, mensaje: string }
```
Claves permitidas: `crear` = `email, nombre, password, rol, permisos, feriasAsignadas, puedeAutorizar, municipioId`;
`actualizar` = `nombre, rol, permisos, feriasAsignadas, puedeAutorizar`. Orden de comprobación: no objeto plano →
`{campo:null, mensaje: obligatorios}`; clave ajena → `{campo:<clave>, mensaje: campo}`; `nombre` (y en crear `email`)
vacío tras `trim` → obligatorios; nombre > 120 → nombreLargo; email no cumple `/^[^\s@]+@[^\s@]+\.[^\s@]+$/` o > 254 → email;
crear: password ausente/"" → password, < 6 → passwordCorta, > 128 → passwordLarga; rol fuera de `ROLES` → rol; admin:
`validarPermisos(datos.permisos ?? [])` falla → permisos; vendedor: `feriasAsignadas` (por defecto `[]`) no array, > 50, o
algún id que no cumple `/^[A-Za-z0-9_-]{1,128}$/` → ferias; `puedeAutorizar` presente y no booleano → `{campo:"puedeAutorizar", mensaje: campo}`;
crear: `municipioId` presente, no "" y que no cumple `/^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$/` → municipio.
`valor` (orden de claves fijo): `{ [email,] nombre, rol, permisos, feriasAsignadas, feriaAsignada: null, puedeAutorizar [, password] [, municipioId] }`
con `email` en minúsculas y sin espacios, `nombre` con `trim`, `permisos` = validados si admin, si no `[]`;
`feriasAsignadas` únicas si vendedor, si no `[]`; `puedeAutorizar` = `rol === "alcalde" ? false : datos.puedeAutorizar === true`;
`municipioId` solo si no vacío.

**Contrato `app/functions/src/usuarios/nucleo.js`** (puro; importa `node:crypto`, `../../compartido/permisos.js`,
`../../compartido/usuarioAdmin.js`, `../../compartido/nombreUsuario.js`)
```js
export const ACCIONES_ADMIN = Object.freeze(["crear","actualizar","activar","desactivar","eliminar","asignarFeria"]);
export const ESTADO_HTTP_ADMIN = Object.freeze({ no_autorizado:"unauthenticated", sin_permiso:"permission-denied", autoproteccion:"failed-precondition", validacion:"invalid-argument", correo_en_uso:"already-exists", no_encontrado:"not-found", idempotencia_conflicto:"aborted", servicio:"unavailable" });
export const MENSAJES_ADMIN = Object.freeze({
  no_autorizado: "Inicia sesión para continuar.",
  sin_permiso: "No tienes permiso para gestionar usuarios.",
  autoproteccion: "No puedes quitarte el rol de superadmin ni desactivar o eliminar tu propia cuenta.",
  validacion: "Los datos del usuario no son válidos.",
  correo_en_uso: "Este correo electrónico ya está en uso",
  no_encontrado: "El usuario no existe.",
  idempotencia_conflicto: "Esta operación ya se usó con otros datos. Cierra el formulario y vuelve a intentarlo.",
  servicio: "El servicio de usuarios no está disponible. Intenta de nuevo en unos minutos.",
});
export class ErrorAdmin extends Error { constructor(codigo, mensaje = MENSAJES_ADMIN[codigo]); /* name "ErrorAdmin", this.codigo; SIN `code` */ }
export function verificarSesionAdmin(request, { exigirMfa, exigirAppCheck }): { uid, email }
  // sin uid → no_autorizado (mensaje por defecto); exigirAppCheck && !request.app → no_autorizado "La aplicación no pudo verificarse. Recarga la página.";
  // exigirMfa && !auth.token.firebase.sign_in_second_factor → no_autorizado "Se requiere verificación en dos pasos para administrar usuarios."
export function validarSolicitudAdmin(data): { accion, idempotencyKey, uid, feriaId, asignar, datos }
  // claves permitidas: accion, idempotencyKey, uid, datos, feriaId, asignar. accion ∈ ACCIONES_ADMIN; idempotencyKey /^[A-Za-z0-9_-]{16,128}$/;
  // crear: datos validados (modo crear), uid prohibido; actualizar: uid /^[A-Za-z0-9_-]{1,128}$/ + datos (modo actualizar);
  // activar|desactivar|eliminar: solo uid; asignarFeria: uid + feriaId /^[A-Za-z0-9_-]{1,128}$/ + asignar boolean.
  // Falla → ErrorAdmin("validacion", <mensaje del validador o "Dato no válido en la solicitud: <campo>.">). Campos ausentes valen null.
export function autorizarAdmin({ actor, actorUid, solicitud, objetivo, feria }): void   // lanza ErrorAdmin
  // accion !== "asignarFeria": autorizar(actor,"gestionar_usuarios") no permitido → sin_permiso (mensaje por defecto).
  //   Tenant: m = municipioDe(actor). Si m !== "": crear con valor.municipioId distinto de m → sin_permiso;
  //   otras acciones con municipioDe(objetivo) !== m → sin_permiso.
  //   Autoprotección: actorUid === solicitud.uid y (accion ∈ {desactivar, eliminar} o (accion === "actualizar" y datos.rol !== "devs")) → autoproteccion.
  // accion === "asignarFeria": r = autorizar(actor,"asignar_vendedores",{feria, feriaId: solicitud.feriaId});
  //   !r.permitido → sin_permiso con r.mensaje; objetivo.rol !== "vendedor" → validacion "Solo se asignan ferias a vendedores.";
  //   municipioDe(feria) !== "" && municipioDe(objetivo) !== municipioDe(feria) → validacion "El vendedor no pertenece al municipio de la feria."
export function idOperacionAdmin(uid, clave): string        // sha256(`${uid}:${clave}`) hex
export function hashSolicitudAdmin(solicitud): string       // sha256 de JSON con accion, uid, feriaId, asignar y datos SIN password
export function fichaNueva({ uid, valor, actorUid, municipioActor, ahoraIso }): object
  // { uid, email, nombre, rol, permisos, feriasAsignadas, feriaAsignada: null, puedeAutorizar, activo: true, fechaCreacion: ahoraIso, creadoPor: actorUid }
  // + municipioId = valor.municipioId ?? municipioActor (solo si no vacío). Nunca password.
export function cambiosFicha(solicitud, antes): object      // actualizar: valor sin email/password + actualizadoPor; activar/desactivar: { activo }; asignarFeria: { feriasAsignadas (agrega/quita sin duplicar, sobre la lista legacy normalizada `feriasAsignadas || [feriaAsignada]`), feriaAsignada: null }
export function tipoHistorialAdmin(accion, antes, despues): string
  // crear→usuario_creado; actualizar→(rol cambia ? usuario_rol_cambiado : usuario_editado); activar→usuario_activado;
  // desactivar→usuario_desactivado; eliminar→usuario_eliminado; asignarFeria→usuario_editado
export function documentoHistorialAdmin({ tipo, actor, actorUid, actorEmail, antes, despues, marca }): object
  // { tipo, descripcion, usuarioEmail: actorEmail, usuarioNombre: nombreUsuarioSeguro(actor?.nombre, actorEmail), usuarioUid: actorUid, timestamp: marca,
  //   detalles: { ...registroHistorialUsuario(tipo,{nombreUsuario, rolAntes, rolDespues}).detalles, permisosAntes, permisosDespues } }
  // descripcion = registroHistorialUsuario(...).descripcion. nombreUsuario = despues?.nombre ?? antes?.nombre. permisos* = arrays o null. Sin correo del afectado.
export function aHttpsErrorAdmin(error, HttpsError)        // como aHttpsError de venta: ErrorAdmin conocido → su estado y { codigo }; otro → unavailable/servicio
```

**Handler `crearAdminGuardarUsuario({ db, auth, FieldValue, HttpsError, log, opciones, ahora = () => Date.now() })`**
1. `verificarSesionAdmin`; 2. `validarSolicitudAdmin`; `opRef = db.doc(\`operaciones_admin/${idOperacionAdmin(uid, clave)}\`)`.
3. `crear`: lectura previa (sin transacción) de `usuarios/{actorUid}` y `opRef`; si `op` existe con el mismo hash → devuelve
   `{ ...op.respuesta, idempotentReplay: true }`; si hash distinto → `idempotencia_conflicto`. `autorizarAdmin` **antes** de
   crear nada en Auth. Luego `auth.createUser({ email, password })` (error `auth/email-already-exists` → `correo_en_uso`).
   Después transacción: relee actor y `opRef` (re-autoriza), `tx.create(usuarios/{uid}, fichaNueva(...))`,
   historial, `tx.set(opRef, { actorUid, accion, requestHash, respuesta, creadoEn })`. Si la transacción falla:
   `auth.deleteUser(uid)` en `try/catch` (si falla, `log.error("usuario_compensacion_fallida", { actorUid, uid })`) y relanza.
4. Resto de acciones: una transacción que lee `usuarios/{actorUid}`, `usuarios/{solicitud.uid}`, `opRef` y, en
   `asignarFeria`, `ferias/{feriaId}`; objetivo inexistente → `no_encontrado`; feria inexistente → `sin_permiso`
   ("No tienes permiso para operar esta feria."); replay/conflicto como arriba; `autorizarAdmin`; escribe
   (`tx.update` con `cambiosFicha`, o `tx.delete` en eliminar), historial y `opRef` en el mismo commit.
5. Tras el commit (no en replay): `desactivar`, `eliminar` o cambio de rol → `auth.revokeRefreshTokens(uid)`;
   `eliminar` → `auth.deleteUser(uid)` (ignora `auth/user-not-found`); fallos se registran sin PII y no rompen la respuesta.
6. Respuesta: `{ ok: true, accion, uid, idempotentReplay: false }` y en `eliminar` además `authEliminada: boolean`.
7. Logs: `log.info("usuario_gestionado", { accion, actorUid, uid })`; rechazos `log.warn("usuario_rechazado", { codigo, accion, actorUid })`;
   errores `log.error("usuario_error", { accion, actorUid, tipo, codigoFirestore })`. Nunca email, nombre ni password.
   `throw aHttpsErrorAdmin(error, HttpsError)`.

**Test 1 — `app/tests/unit/usuarioAdmin.test.js`**
```js
import { describe, it, expect } from "vitest";
import { validarUsuarioAdmin, MENSAJES_USUARIO as M, TIPOS_USUARIO, registroHistorialUsuario } from "../../src/lib/usuarioAdmin.js";
import * as componente from "../../src/components/GestionUsuarios.jsx";

const BASE = { email: " Ana.Perez@Muni.CL ", nombre: " Ana Pérez ", password: "secreta123", rol: "admin", permisos: ["historial", "ventas"], puedeAutorizar: true };
const err = (datos, modo = "crear") => validarUsuarioAdmin(datos, { modo });

describe("validarUsuarioAdmin", () => {
  it("crear admin: normaliza correo, nombre y permisos; nunca ferias", () => {
    expect(err(BASE)).toEqual({ ok: true, valor: { email: "ana.perez@muni.cl", nombre: "Ana Pérez", rol: "admin", permisos: ["ventas", "historial"], feriasAsignadas: [], feriaAsignada: null, puedeAutorizar: true, password: "secreta123" } });
  });
  it("vendedor: ferias únicas y sin permisos; alcalde nunca autoriza; municipio opcional", () => {
    expect(err({ ...BASE, rol: "vendedor", feriasAsignadas: ["f1", "f1", "f2"] }).valor).toMatchObject({ permisos: [], feriasAsignadas: ["f1", "f2"] });
    expect(err({ ...BASE, rol: "alcalde", puedeAutorizar: true }).valor.puedeAutorizar).toBe(false);
    expect(err({ ...BASE, municipioId: "graneros" }).valor.municipioId).toBe("graneros");
    expect("municipioId" in err({ ...BASE, municipioId: "" }).valor).toBe(false);
  });
  it.each([
    [{ ...BASE, email: "" }, M.obligatorios],
    [{ ...BASE, nombre: "   " }, M.obligatorios],
    [{ ...BASE, nombre: "x".repeat(121) }, M.nombreLargo],
    [{ ...BASE, email: "sin-arroba" }, M.email],
    [{ ...BASE, password: "" }, M.password],
    [{ ...BASE, password: "12345" }, M.passwordCorta],
    [{ ...BASE, password: "x".repeat(129) }, M.passwordLarga],
    [{ ...BASE, rol: "root" }, M.rol],
    [{ ...BASE, permisos: ["borrar_todo"] }, M.permisos],
    [{ ...BASE, rol: "vendedor", feriasAsignadas: ["../x"] }, M.ferias],
    [{ ...BASE, municipioId: "-malo" }, M.municipio],
    [{ ...BASE, puedeAutorizar: "si" }, M.campo],
    [{ ...BASE, password_hash: "x" }, M.campo],
    [null, M.obligatorios],
  ])("crear rechaza con el mensaje exacto (%#)", (datos, mensaje) => {
    const r = err(datos);
    expect(r.ok).toBe(false);
    expect(r.mensaje).toBe(mensaje);
  });
  it("actualizar: sin correo ni contraseña; los rechaza si vienen", () => {
    const { email, password, ...resto } = BASE;
    expect(err(resto, "actualizar")).toEqual({ ok: true, valor: { nombre: "Ana Pérez", rol: "admin", permisos: ["ventas", "historial"], feriasAsignadas: [], feriaAsignada: null, puedeAutorizar: true } });
    expect(err({ ...resto, password }, "actualizar")).toMatchObject({ ok: false, campo: "password", mensaje: M.campo });
    expect(err({ ...resto, email }, "actualizar")).toMatchObject({ ok: false, campo: "email" });
  });
});

describe("bitácora de usuarios movida a lib", () => {
  it("el componente re-exporta lo mismo", () => {
    expect(componente.TIPOS_USUARIO).toBe(TIPOS_USUARIO);
    expect(componente.registroHistorialUsuario).toBe(registroHistorialUsuario);
  });
});
```

**Test 2 — `app/functions/tests/unit/usuariosNucleo.test.js`**
```js
import { describe, it, expect } from "vitest";
import {
  ErrorAdmin, ESTADO_HTTP_ADMIN, MENSAJES_ADMIN, verificarSesionAdmin, validarSolicitudAdmin, autorizarAdmin,
  idOperacionAdmin, hashSolicitudAdmin, fichaNueva, cambiosFicha, tipoHistorialAdmin, documentoHistorialAdmin, aHttpsErrorAdmin,
} from "../../src/usuarios/nucleo.js";

const codigoDe = (fn) => { try { fn(); return "ok"; } catch (e) { return e.codigo ?? `otro:${e.message}`; } };
const CLAVE = "clave-admin-0000000000000001";
const NUEVO = { email: "nuevo@prueba.invalid", nombre: "Persona Nueva", password: "secreta123", rol: "admin", permisos: ["ventas"] };
const sol = (extra) => validarSolicitudAdmin({ idempotencyKey: CLAVE, ...extra });
const DEV = { rol: "devs", activo: true, nombre: "Dev" };
const DEV_G = { ...DEV, municipioId: "graneros" };
const ADMIN_F = { rol: "admin", activo: true, municipioId: "graneros", permisos: ["gestion_ferias"] };

describe("sesión", () => {
  const req = (firebase = { sign_in_second_factor: "phone" }, app = {}) => ({ auth: { uid: "dev", token: { email: "dev@prueba.invalid", firebase } }, app });
  it("exige uid, App Check y segundo factor según opciones", () => {
    expect(codigoDe(() => verificarSesionAdmin({}, { exigirMfa: false, exigirAppCheck: false }))).toBe("no_autorizado");
    expect(codigoDe(() => verificarSesionAdmin({ ...req(), app: undefined }, { exigirMfa: false, exigirAppCheck: true }))).toBe("no_autorizado");
    expect(codigoDe(() => verificarSesionAdmin(req({}), { exigirMfa: true, exigirAppCheck: false }))).toBe("no_autorizado");
    expect(verificarSesionAdmin(req(), { exigirMfa: true, exigirAppCheck: true })).toEqual({ uid: "dev", email: "dev@prueba.invalid" });
  });
});

describe("validarSolicitudAdmin", () => {
  it("formas válidas por acción", () => {
    expect(sol({ accion: "crear", datos: NUEVO })).toMatchObject({ accion: "crear", uid: null, datos: { email: "nuevo@prueba.invalid", permisos: ["ventas"] } });
    expect(sol({ accion: "desactivar", uid: "u1" })).toMatchObject({ accion: "desactivar", uid: "u1", datos: null });
    expect(sol({ accion: "asignarFeria", uid: "v1", feriaId: "f1", asignar: true })).toMatchObject({ feriaId: "f1", asignar: true });
  });
  it.each([
    [{ accion: "borrarTodo", uid: "u1" }],
    [{ accion: "crear", datos: NUEVO, uid: "u1" }],
    [{ accion: "actualizar", uid: "a/b", datos: { nombre: "X", rol: "devs" } }],
    [{ accion: "eliminar" }],
    [{ accion: "asignarFeria", uid: "v1", feriaId: "f1", asignar: "si" }],
    [{ accion: "activar", uid: "u1", extra: 1 }],
    [{ accion: "crear", datos: { ...NUEVO, permisos: ["root"] } }],
  ])("rechaza → validacion (%#)", (data) => {
    expect(codigoDe(() => sol(data))).toBe("validacion");
  });
  it("clave de idempotencia obligatoria y con forma", () => {
    expect(codigoDe(() => validarSolicitudAdmin({ accion: "activar", uid: "u1", idempotencyKey: "corta" }))).toBe("validacion");
  });
  it("el mensaje del validador compartido llega tal cual", () => {
    try { sol({ accion: "crear", datos: { ...NUEVO, password: "123" } }); } catch (e) { expect(e.message).toBe("La contraseña debe tener al menos 6 caracteres"); }
  });
});

describe("autorizarAdmin", () => {
  const s = (extra) => sol(extra);
  it("solo devs gestiona usuarios; admin con todos los permisos no", () => {
    expect(codigoDe(() => autorizarAdmin({ actor: DEV, actorUid: "dev", solicitud: s({ accion: "crear", datos: NUEVO }) }))).toBe("ok");
    const adminTodo = { rol: "admin", activo: true, permisos: ["gestion_ferias", "gestion_puestos", "ventas", "historial"] };
    expect(codigoDe(() => autorizarAdmin({ actor: adminTodo, actorUid: "a", solicitud: s({ accion: "crear", datos: NUEVO }) }))).toBe("sin_permiso");
    expect(codigoDe(() => autorizarAdmin({ actor: { ...DEV, activo: false }, actorUid: "dev", solicitud: s({ accion: "crear", datos: NUEVO }) }))).toBe("sin_permiso");
  });
  it("autoprotección: no quitarse devs, no desactivarse, no eliminarse", () => {
    for (const solicitud of [s({ accion: "desactivar", uid: "dev" }), s({ accion: "eliminar", uid: "dev" }), s({ accion: "actualizar", uid: "dev", datos: { nombre: "Dev", rol: "admin", permisos: [] } })]) {
      expect(codigoDe(() => autorizarAdmin({ actor: DEV, actorUid: "dev", solicitud, objetivo: DEV }))).toBe("autoproteccion");
    }
    expect(codigoDe(() => autorizarAdmin({ actor: DEV, actorUid: "dev", solicitud: s({ accion: "actualizar", uid: "dev", datos: { nombre: "Dev Nuevo", rol: "devs" } }), objetivo: DEV }))).toBe("ok");
  });
  it("tenant: devs con municipio solo gestiona su municipio; devs global gestiona todos", () => {
    const otro = { rol: "admin", municipioId: "rancagua" };
    expect(codigoDe(() => autorizarAdmin({ actor: DEV_G, actorUid: "dg", solicitud: s({ accion: "desactivar", uid: "x" }), objetivo: otro }))).toBe("sin_permiso");
    expect(codigoDe(() => autorizarAdmin({ actor: DEV_G, actorUid: "dg", solicitud: s({ accion: "desactivar", uid: "x" }), objetivo: { rol: "admin" } }))).toBe("sin_permiso");
    expect(codigoDe(() => autorizarAdmin({ actor: DEV_G, actorUid: "dg", solicitud: s({ accion: "crear", datos: { ...NUEVO, municipioId: "rancagua" } }) }))).toBe("sin_permiso");
    expect(codigoDe(() => autorizarAdmin({ actor: DEV, actorUid: "dev", solicitud: s({ accion: "desactivar", uid: "x" }), objetivo: otro }))).toBe("ok");
  });
  it("asignarFeria: admin con gestion_ferias del mismo municipio, solo a vendedores", () => {
    const feria = { nombre: "F", municipioId: "graneros" };
    const asignar = s({ accion: "asignarFeria", uid: "v", feriaId: "fg", asignar: true });
    const vendG = { rol: "vendedor", municipioId: "graneros" };
    expect(codigoDe(() => autorizarAdmin({ actor: ADMIN_F, actorUid: "a", solicitud: asignar, objetivo: vendG, feria }))).toBe("ok");
    expect(codigoDe(() => autorizarAdmin({ actor: { ...ADMIN_F, permisos: ["ventas"] }, actorUid: "a", solicitud: asignar, objetivo: vendG, feria }))).toBe("sin_permiso");
    expect(codigoDe(() => autorizarAdmin({ actor: { ...ADMIN_F, municipioId: "rancagua" }, actorUid: "a", solicitud: asignar, objetivo: vendG, feria }))).toBe("sin_permiso");
    expect(codigoDe(() => autorizarAdmin({ actor: ADMIN_F, actorUid: "a", solicitud: asignar, objetivo: { rol: "admin", municipioId: "graneros" }, feria }))).toBe("validacion");
    expect(codigoDe(() => autorizarAdmin({ actor: ADMIN_F, actorUid: "a", solicitud: asignar, objetivo: { rol: "vendedor" }, feria }))).toBe("validacion");
  });
});

describe("documentos y errores", () => {
  it("la clave no se guarda en claro y el hash no depende de la contraseña", () => {
    expect(idOperacionAdmin("dev", CLAVE)).toMatch(/^[0-9a-f]{64}$/);
    expect(idOperacionAdmin("dev", CLAVE)).not.toContain(CLAVE);
    const a = sol({ accion: "crear", datos: NUEVO });
    const b = sol({ accion: "crear", datos: { ...NUEVO, password: "otra-clave-1" } });
    expect(hashSolicitudAdmin(a)).toBe(hashSolicitudAdmin(b));
    expect(hashSolicitudAdmin(a)).not.toBe(hashSolicitudAdmin(sol({ accion: "crear", datos: { ...NUEVO, rol: "devs" } })));
  });
  it("fichaNueva: sin contraseña y con municipio heredado del actor", () => {
    const valor = sol({ accion: "crear", datos: NUEVO }).datos;
    const f = fichaNueva({ uid: "u9", valor, actorUid: "dg", municipioActor: "graneros", ahoraIso: "2026-11-06T12:00:00.000Z" });
    expect(f).toEqual({ uid: "u9", email: "nuevo@prueba.invalid", nombre: "Persona Nueva", rol: "admin", permisos: ["ventas"], feriasAsignadas: [], feriaAsignada: null, puedeAutorizar: false, activo: true, fechaCreacion: "2026-11-06T12:00:00.000Z", creadoPor: "dg", municipioId: "graneros" });
  });
  it("cambiosFicha de asignarFeria agrega y quita sin duplicar, normalizando el campo legado", () => {
    const asignar = sol({ accion: "asignarFeria", uid: "v", feriaId: "f2", asignar: true });
    expect(cambiosFicha(asignar, { feriaAsignada: "f1" })).toEqual({ feriasAsignadas: ["f1", "f2"], feriaAsignada: null });
    expect(cambiosFicha(asignar, { feriasAsignadas: ["f2"] })).toEqual({ feriasAsignadas: ["f2"], feriaAsignada: null });
    const quitar = sol({ accion: "asignarFeria", uid: "v", feriaId: "f1", asignar: false });
    expect(cambiosFicha(quitar, { feriasAsignadas: ["f1", "f2"] })).toEqual({ feriasAsignadas: ["f2"], feriaAsignada: null });
  });
  it("historial: tipo correcto, permisos antes/después y sin el correo del afectado", () => {
    expect(tipoHistorialAdmin("actualizar", { rol: "admin" }, { rol: "vendedor" })).toBe("usuario_rol_cambiado");
    expect(tipoHistorialAdmin("actualizar", { rol: "admin" }, { rol: "admin" })).toBe("usuario_editado");
    expect(tipoHistorialAdmin("asignarFeria", {}, {})).toBe("usuario_editado");
    const d = documentoHistorialAdmin({ tipo: "usuario_rol_cambiado", actor: DEV, actorUid: "dev", actorEmail: "dev@prueba.invalid",
      antes: { nombre: "Ana", email: "ana@prueba.invalid", rol: "admin", permisos: ["ventas"] }, despues: { nombre: "Ana", rol: "vendedor", permisos: [] }, marca: "M" });
    expect(d).toMatchObject({ tipo: "usuario_rol_cambiado", usuarioUid: "dev", usuarioEmail: "dev@prueba.invalid", timestamp: "M",
      detalles: { usuarioAfectadoNombre: "Ana", rolAntes: "admin", rolDespues: "vendedor", permisosAntes: ["ventas"], permisosDespues: [] } });
    expect(JSON.stringify(d)).not.toContain("ana@prueba.invalid");
  });
  it("errores: estado HTTP y details.codigo; desconocido → servicio", () => {
    class H extends Error { constructor(code, message, details) { super(message); this.code = code; this.details = details; } }
    const e = aHttpsErrorAdmin(new ErrorAdmin("autoproteccion"), H);
    expect([e.code, e.message, e.details]).toEqual(["failed-precondition", MENSAJES_ADMIN.autoproteccion, { codigo: "autoproteccion" }]);
    expect(aHttpsErrorAdmin(new Error("boom"), H).details).toEqual({ codigo: "servicio" });
    expect(new ErrorAdmin("validacion").code).toBeUndefined();
    expect(Object.keys(ESTADO_HTTP_ADMIN).sort()).toEqual(Object.keys(MENSAJES_ADMIN).sort());
  });
});
```

**Test 3 — integración `app/functions/tests/integracion/adminGuardarUsuario.test.js`**

En `entorno.js` agrega a `USUARIOS`:
`dev: { rol: "devs", activo: true, nombre: "Dev Uno", email: "dev@prueba.invalid" }`,
`devGraneros: { rol: "devs", activo: true, municipioId: "graneros", nombre: "Dev Graneros", email: "devgraneros@prueba.invalid" }`,
`adminFerias: { rol: "admin", activo: true, municipioId: "graneros", permisos: ["gestion_ferias"], nombre: "Admin Ferias", email: "adminferias@prueba.invalid" }`,
`vendGraneros: { rol: "vendedor", activo: true, municipioId: "graneros", feriasAsignadas: [], nombre: "Vendedor Graneros", email: "vendgraneros@prueba.invalid" }`;
en `sembrarBase` agrega `"ferias/fg": { ...FERIA_BASE, nombre: "Feria Graneros", municipioId: "graneros" }`; y exporta:
```js
export async function limpiarAuth() {
  const r = await fetch(`http://${process.env.FIREBASE_AUTH_EMULATOR_HOST}/emulator/v1/projects/${PROYECTO}/accounts`, { method: "DELETE" });
  if (!r.ok) throw new Error(`No se pudo limpiar Auth: ${r.status}`);
}
export function crearManejadorAdmin({ exigirMfa = true, exigirAppCheck = true, registros = [] } = {}) {
  const log = { info: (...a) => registros.push(["info", ...a]), warn: (...a) => registros.push(["warn", ...a]), error: (...a) => registros.push(["error", ...a]) };
  return crearAdminGuardarUsuario({ db, auth: getAuth(app), FieldValue, HttpsError, log, opciones: () => ({ exigirMfa, exigirAppCheck }) });
}
```
(con `import { getAuth } from "firebase-admin/auth";` y `import { crearAdminGuardarUsuario } from "../../src/usuarios/adminGuardarUsuario.js";`).

```js
import { describe, it, expect, beforeEach } from "vitest";
import { getAuth } from "firebase-admin/auth";
import { db, sembrarBase, leer, contar, peticion, codigoDe, limpiarAuth, crearManejadorAdmin } from "./entorno.js";

const auth = getAuth();
let n = 0;
const clave = () => `clave-admin-${String(++n).padStart(16, "0")}`;
const NUEVO = { email: " Nueva.Persona@Prueba.invalid ", nombre: "Persona Nueva", rol: "admin", password: "clave-segura-123", permisos: ["ventas", "historial"], puedeAutorizar: false };
const llamar = (uid, data, opciones) => crearManejadorAdmin(opciones)(peticion({ uid, data }));
const historial = async () => (await db.collection("historial").get()).docs.map((d) => d.data());
const cuentas = async () => (await auth.listUsers()).users.length;

describe("adminGuardarUsuario (emulador auth + firestore)", () => {
  beforeEach(async () => { await sembrarBase(); await limpiarAuth(); });

  it("devs crea: cuenta Auth, ficha normalizada sin contraseña e historial sin el correo ni la contraseña", async () => {
    const registros = [];
    const r = await llamar("dev", { accion: "crear", idempotencyKey: clave(), datos: NUEVO }, { registros });
    expect(r).toMatchObject({ ok: true, accion: "crear", idempotentReplay: false });
    expect((await auth.getUser(r.uid)).email).toBe("nueva.persona@prueba.invalid");
    const ficha = await leer(`usuarios/${r.uid}`);
    expect(ficha).toMatchObject({ uid: r.uid, email: "nueva.persona@prueba.invalid", nombre: "Persona Nueva", rol: "admin", activo: true, permisos: ["ventas", "historial"], feriasAsignadas: [], feriaAsignada: null, puedeAutorizar: false, creadoPor: "dev" });
    expect(ficha.password).toBeUndefined();
    const h = await historial();
    expect(h).toHaveLength(1);
    expect(h[0]).toMatchObject({ tipo: "usuario_creado", usuarioUid: "dev", detalles: { usuarioAfectadoNombre: "Persona Nueva", rolDespues: "admin", permisosDespues: ["ventas", "historial"] } });
    const textos = JSON.stringify(h) + JSON.stringify(registros);
    expect(textos).not.toContain("clave-segura-123");
    expect(textos).not.toContain("nueva.persona@prueba.invalid");
  });

  it("admin (aunque tenga permisos) no gestiona usuarios: sin_permiso y no se crea cuenta en Auth", async () => {
    expect(await codigoDe(llamar("adminGraneros", { accion: "crear", idempotencyKey: clave(), datos: NUEVO }))).toBe("sin_permiso");
    expect(await cuentas()).toBe(0);
    expect(await contar("historial")).toBe(0);
  });

  it("sin segundo factor o sin App Check → no_autorizado", async () => {
    const data = { accion: "crear", idempotencyKey: clave(), datos: NUEVO };
    expect(await codigoDe(crearManejadorAdmin()(peticion({ uid: "dev", mfa: false, data })))).toBe("no_autorizado");
    expect(await codigoDe(crearManejadorAdmin()(peticion({ uid: "dev", app: false, data })))).toBe("no_autorizado");
    expect(await cuentas()).toBe(0);
  });

  it("correo en uso → correo_en_uso sin ficha nueva", async () => {
    await auth.createUser({ email: "nueva.persona@prueba.invalid", password: "otra-clave-123" });
    expect(await codigoDe(llamar("dev", { accion: "crear", idempotencyKey: clave(), datos: NUEVO }))).toBe("correo_en_uso");
    expect((await db.collection("usuarios").where("email", "==", "nueva.persona@prueba.invalid").get()).size).toBe(0);
  });

  it("reintento con la misma clave → misma respuesta, una sola cuenta; otros datos → idempotencia_conflicto", async () => {
    const k = clave();
    const a = await llamar("dev", { accion: "crear", idempotencyKey: k, datos: NUEVO });
    const b = await llamar("dev", { accion: "crear", idempotencyKey: k, datos: NUEVO });
    expect(b).toMatchObject({ uid: a.uid, idempotentReplay: true });
    expect(await cuentas()).toBe(1);
    expect(await codigoDe(llamar("dev", { accion: "crear", idempotencyKey: k, datos: { ...NUEVO, rol: "devs" } }))).toBe("idempotencia_conflicto");
  });

  it("actualizar a vendedor: limpia permisos, pone ferias e historial usuario_rol_cambiado con permisos antes/después", async () => {
    await llamar("dev", { accion: "actualizar", uid: "adminGraneros", idempotencyKey: clave(), datos: { nombre: "Admin Graneros", rol: "vendedor", feriasAsignadas: ["f1"] } });
    expect(await leer("usuarios/adminGraneros")).toMatchObject({ rol: "vendedor", permisos: [], feriasAsignadas: ["f1"], feriaAsignada: null, actualizadoPor: "dev" });
    expect((await historial())[0]).toMatchObject({ tipo: "usuario_rol_cambiado", detalles: { rolAntes: "admin", rolDespues: "vendedor", permisosAntes: ["ventas"], permisosDespues: [] } });
  });

  it("autoprotección: devs no se quita devs, ni se desactiva, ni se elimina", async () => {
    for (const data of [
      { accion: "actualizar", uid: "dev", datos: { nombre: "Dev Uno", rol: "admin", permisos: [] } },
      { accion: "desactivar", uid: "dev" },
      { accion: "eliminar", uid: "dev" },
    ]) expect(await codigoDe(llamar("dev", { ...data, idempotencyKey: clave() }))).toBe("autoproteccion");
    expect(await leer("usuarios/dev")).toMatchObject({ rol: "devs", activo: true });
  });

  it("desactivar y activar dejan historial", async () => {
    await llamar("dev", { accion: "desactivar", uid: "vend", idempotencyKey: clave() });
    expect((await leer("usuarios/vend")).activo).toBe(false);
    await llamar("dev", { accion: "activar", uid: "vend", idempotencyKey: clave() });
    expect((await leer("usuarios/vend")).activo).toBe(true);
    expect((await historial()).map((h) => h.tipo).sort()).toEqual(["usuario_activado", "usuario_desactivado"]);
  });

  it("eliminar borra la ficha y la cuenta de Auth", async () => {
    const { uid } = await llamar("dev", { accion: "crear", idempotencyKey: clave(), datos: NUEVO });
    const r = await llamar("dev", { accion: "eliminar", uid, idempotencyKey: clave() });
    expect(r).toMatchObject({ ok: true, authEliminada: true });
    expect(await leer(`usuarios/${uid}`)).toBeNull();
    expect(await cuentas()).toBe(0);
  });

  it("uid inexistente → no_encontrado", async () => {
    expect(await codigoDe(llamar("dev", { accion: "desactivar", uid: "fantasma", idempotencyKey: clave() }))).toBe("no_encontrado");
  });

  it("tenant: devs de Graneros no toca a un admin de Rancagua", async () => {
    expect(await codigoDe(llamar("devGraneros", { accion: "desactivar", uid: "adminOtro", idempotencyKey: clave() }))).toBe("sin_permiso");
    expect((await leer("usuarios/adminOtro")).activo).toBe(true);
  });

  it("asignarFeria: admin con gestion_ferias asigna un vendedor de su municipio; sin el permiso no", async () => {
    await llamar("adminFerias", { accion: "asignarFeria", uid: "vendGraneros", feriaId: "fg", asignar: true, idempotencyKey: clave() });
    expect((await leer("usuarios/vendGraneros")).feriasAsignadas).toEqual(["fg"]);
    expect(await codigoDe(llamar("adminGraneros", { accion: "asignarFeria", uid: "vendGraneros", feriaId: "fg", asignar: false, idempotencyKey: clave() }))).toBe("sin_permiso");
    expect(await codigoDe(llamar("adminFerias", { accion: "asignarFeria", uid: "vend", feriaId: "fg", asignar: true, idempotencyKey: clave() }))).toBe("validacion");
    expect(await codigoDe(llamar("adminFerias", { accion: "asignarFeria", uid: "adminGraneros", feriaId: "fg", asignar: true, idempotencyKey: clave() }))).toBe("validacion");
  });

  it("validación: permiso desconocido → validacion con el mensaje exacto", async () => {
    let error;
    try { await llamar("dev", { accion: "crear", idempotencyKey: clave(), datos: { ...NUEVO, permisos: ["root"] } }); } catch (e) { error = e; }
    expect(error.details).toEqual({ codigo: "validacion" });
    expect(error.message).toBe("Permiso desconocido.");
    expect(await cuentas()).toBe(0);
  });
});
```

`app/functions/tests/integracion/http.test.js`, agrega dentro del `describe`:
```js
  it("adminGuardarUsuario está publicada y sin sesión responde 401 no_autorizado", async () => {
    const r = await fetch(FUNCION.replace(/registrarVenta$/, "adminGuardarUsuario"), {
      method: "POST", headers: { "Content-Type": "application/json" },
      body: JSON.stringify({ data: { accion: "activar", uid: "vend", idempotencyKey: "clave-admin-0000000000000099" } }),
    });
    expect(r.status).toBe(401);
    expect((await r.json()).error.details).toEqual({ codigo: "no_autorizado" });
  });
```

**Verificación**
```bash
cd app && npx vitest run tests/unit/usuarioAdmin.test.js tests/unit/compartidoFunciones.test.js tests/unit/historialUsuarios.test.js
npm --prefix app/functions run verificar-compartido
npm --prefix app/functions run test:unit
bash /tmp/claude-1000/vp-permisos-granulares/funciones-emu.sh
```
**Aceptación**: todo verde; `usuario_*` siguen saliendo con el mismo `descripcion` que antes; ningún log, historial
ni respuesta contiene contraseña ni correo del afectado; la cuenta Auth nunca se crea si el actor no está autorizado.

## Tarea 3 — reglas: interruptor `configuracion/funciones` y escritura de `usuarios/*` denegada al cliente

**Archivos**: `app/firestore.rules`, nuevo `app/tests/reglas/usuariosPorServidor.rules.test.js`.

Antes de tocar las reglas, guarda la línea base: con las reglas sin cambios corre
`bash /tmp/claude-1000/vp-permisos-granulares/comparar-reglas.sh` una vez tras copiar
`/tmp/claude-1000/vp-venta-servidor/fallos-base.txt` a `/tmp/claude-1000/vp-permisos-granulares/fallos-base.txt`;
si la lista actual difiere de esa copia, reemplaza `fallos-base.txt` por la lista actual de la rama base
(`fallos-actual.txt`) y anótalo en el commit. Esa es la línea base de la Tarea 6.

Cambios exactos (fuera del camino de venta; ninguna función usada por puestos, compradores, cupos ni historial cambia):
1. Dentro de `match /usuarios/{uid}`, antes de los `allow`:
   ```
   function usuariosPorServidor() {
     let ruta = /databases/$(database)/documents/configuracion/funciones;
     return exists(ruta) && get(ruta).data.get('usuariosServidor', false) == true;
   }
   ```
   y `allow create:`, `allow update:` y `allow delete:` empiezan con `!usuariosPorServidor() && ` (corte temprano).
   `get`/`list` no cambian.
2. En `match /configuracion/{docId}` agrega a la disyunción de `create, update`:
   `|| (docId == 'funciones' && request.resource.data.keys().hasOnly(['usuariosServidor', 'actualizado']) && request.resource.data.usuariosServidor is bool)`.
3. Comentario de 3–5 líneas sobre el interruptor (qué hace, quién lo enciende, que el Admin SDK no pasa por reglas).

**Test — `app/tests/reglas/usuariosPorServidor.rules.test.js`**
```js
import { beforeAll, beforeEach, afterAll, describe, it } from "vitest";
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { collection, deleteDoc, doc, getDoc, getDocs, setDoc, updateDoc } from "firebase/firestore";
import { crearEntorno } from "../helpers/cierre.js";

let e;
beforeAll(async () => { e = await crearEntorno("usuarios-servidor"); });
beforeEach(async () => { await e.limpiar(); });
afterAll(async () => { await e?.env.cleanup(); });

const NUEVO = { uid: "nuevo", email: "nuevo@prueba.invalid", nombre: "Persona Nueva", rol: "vendedor", activo: true, puedeAutorizar: false, feriasAsignadas: [] };
const interruptor = (valor) => e.sembrar({ "configuracion/funciones": { usuariosServidor: valor } });

describe("sin interruptor (hoy): todo igual", () => {
  it("devs crea, edita y borra usuarios desde el cliente", async () => {
    await assertSucceeds(setDoc(doc(e.db("dev"), "usuarios", "nuevo"), NUEVO));
    await assertSucceeds(updateDoc(doc(e.db("dev"), "usuarios", "nuevo"), { nombre: "Otro Nombre" }));
    await assertSucceeds(deleteDoc(doc(e.db("dev"), "usuarios", "nuevo")));
  });
  it("admin asigna ferias a un vendedor", async () => {
    await assertSucceeds(updateDoc(doc(e.db("admin"), "usuarios", "vend"), { feriasAsignadas: ["f1", "f2"] }));
  });
});

describe("usuariosServidor: true", () => {
  beforeEach(async () => { await interruptor(true); });
  it("devs ya no crea, edita ni borra usuarios desde el cliente", async () => {
    await assertFails(setDoc(doc(e.db("dev"), "usuarios", "nuevo"), NUEVO));
    await assertFails(updateDoc(doc(e.db("dev"), "usuarios", "vend"), { nombre: "Otro Nombre" }));
    await assertFails(deleteDoc(doc(e.db("dev"), "usuarios", "vend")));
  });
  it("admin ya no asigna ferias desde el cliente", async () => {
    await assertFails(updateDoc(doc(e.db("admin"), "usuarios", "vend"), { feriasAsignadas: ["f1", "f2"] }));
  });
  it("nadie se edita a sí mismo (ni el rol ni los permisos)", async () => {
    await assertFails(updateDoc(doc(e.db("admin"), "usuarios", "admin"), { permisos: ["gestion_ferias"] }));
    await assertFails(updateDoc(doc(e.db("vend"), "usuarios", "vend"), { rol: "devs" }));
  });
  it("la lectura no cambia", async () => {
    await assertSucceeds(getDoc(doc(e.db("vend"), "usuarios", "vend")));
    await assertSucceeds(getDocs(collection(e.db("dev"), "usuarios")));
    await assertFails(getDocs(collection(e.db("vend"), "usuarios")));
  });
});

describe("usuariosServidor: false explícito", () => {
  it("vuelve al comportamiento de hoy", async () => {
    await interruptor(false);
    await assertSucceeds(setDoc(doc(e.db("dev"), "usuarios", "nuevo"), NUEVO));
  });
});

describe("configuracion/funciones", () => {
  it("solo devs la escribe, solo con usuariosServidor booleano", async () => {
    await assertSucceeds(setDoc(doc(e.db("dev"), "configuracion", "funciones"), { usuariosServidor: true }));
    await assertFails(setDoc(doc(e.db("admin"), "configuracion", "funciones"), { usuariosServidor: false }));
    await assertFails(setDoc(doc(e.db("dev"), "configuracion", "funciones"), { usuariosServidor: "si" }));
    await assertFails(setDoc(doc(e.db("dev"), "configuracion", "funciones"), { usuariosServidor: true, ventaServidor: true }));
  });
  it("devs y admin la leen; vendedor no", async () => {
    await interruptor(true);
    await assertSucceeds(getDoc(doc(e.db("dev"), "configuracion", "funciones")));
    await assertSucceeds(getDoc(doc(e.db("admin"), "configuracion", "funciones")));
    await assertFails(getDoc(doc(e.db("vend"), "configuracion", "funciones")));
  });
});
```

**Verificación**
```bash
cd app && bash /tmp/claude-1000/vp-permisos-granulares/emu-exec.sh firestore "vitest run tests/reglas/usuariosPorServidor.rules.test.js tests/reglas/firestore.rules.test.js tests/reglas/authUid.rules.test.js --no-file-parallelism"
bash /tmp/claude-1000/vp-permisos-granulares/comparar-reglas.sh    # IDENTICAS
```
**Aceptación**: el test nuevo en verde (rojo antes); `comparar-reglas.sh` imprime `IDENTICAS` (ningún fallo nuevo
respecto de la línea base); `git diff app/firestore.rules` solo toca `match /usuarios/{uid}` y `match /configuracion/{docId}`
y comentarios.

## Tarea 4 — UI: las pantallas respetan los permisos

**Archivos**
- `app/src/hooks/useAuth.js`: estados `permisos` (array, `[]` por defecto) y `municipioId` (`""`), leídos de la ficha
  (`Array.isArray(datos.permisos) ? datos.permisos : []`; `typeof datos.municipioId === "string" ? … : ""`), limpiados en
  `limpiarFicha` y devueltos por el hook. Nada más cambia en el hook.
- Nuevo `app/src/components/AvisoPermisos.jsx`: `export default function AvisoPermisos({ id, faltantes })` → `null` si
  `textoPermisosFaltantes(faltantes)` es `""`; si no `<p id={id} role="status" className="mb-5 rounded-lg border border-amber-300 bg-amber-50 p-4 text-amber-900">{texto}</p>`
  (mismas clases que el aviso de `GestionUsuarios.jsx:814`, ya aceptadas por la guarda de paleta).
- `GestionFerias.jsx`, `GestionPuestos.jsx`, `Dashboard.jsx`, `Historial.jsx`: cada uno calcula
  `const perfil = perfilDeSesion({ rol, permisos, feriasAsignadas, municipioId })` con los campos de `useAuth()`.
  Regla de UI: si `!rolPermite(perfil, accion)` el control **se oculta** (como hoy para alcalde/vendedor); si el rol la
  permite pero falta el permiso, el control **se muestra deshabilitado** (`disabled`, `aria-describedby` al id del
  `AvisoPermisos`, `title={motivoNoPuede(perfil, accion)}`) y el aviso arriba lista los permisos faltantes
  (`permisosFaltantes(perfil, [acciones de esa pantalla])`). Además cada manejador empieza con
  `if (!puede(perfil, accion)) { <toast/snackbar error con motivoNoPuede>; return; }` (defensa ante UI vieja).
  - GestionFerias: `crear_feria` (botón «Crear Nueva Feria» del menú y los vacíos `:1514`, `:1529`), `editar_feria`
    (`abrirModal`), `activar_feria` (`handleToggleActiva`), `eliminar_feria` (`handleEliminar`), `asignar_vendedores`
    (`abrirModalAsignar`); enlace `/historial` (`:1388`) solo si `puede(perfil,"ver_historial")`; enlace `/usuarios`
    solo si `puede(perfil,"gestionar_usuarios")`. El código de autorización del admin se sigue pidiendo igual.
  - GestionPuestos: `agregar_puesto` (`handleAgregarPuesto`), `eliminar_puesto` (`handleEliminarPuestoExtra`,
    `handleEliminarSeleccionados`, botón de modo eliminar), `sobrescribir_venta`/`anular_venta`
    (`onSobrescribir`/`onEliminar` del `VoucherModal` `:3957-3958` pasan `undefined` si `!puede`; y los manejadores
    `:2488`, `:2538` con guarda), `abrir_jornada` (`:3463` botón y `handleAbrirJornada` `:1798`), `vender`
    (en `handlePuestoClick`, después del bloque `if (rol === "alcalde") {…}` de `:1966`: si el puesto no está vendido y
    `!puede(perfil,"vender")` → snackbar `{ message: motivoNoPuede(perfil,"vender"), type: "warning" }` y `return`).
  - Dashboard: `const puedeOperar = puede(perfil, "operar_venta")` en `:557` (deja `puedeOperarVenta` exportada en
    `accionesVenta.js` sin cambios); aviso con `permisosFaltantes(perfil, ["operar_venta"])`.
  - Historial: acceso `:367` → `if (rol && !puede(perfil, "ver_historial"))` (mismo texto de denegación);
    exportar `:336` y `:557` → `puede(perfil, "exportar_historial")`.
- `app/tests/unit/permisosPantallas.test.js` (nuevo) y `app/tests/unit/permisosHistorial.test.js` (nuevo).
- Mocks de admin existentes que fallen: solo agregar `permisos` (ver instrucciones).

**Test A — `app/tests/unit/permisosPantallas.test.js`**
```js
// @vitest-environment jsdom
import { describe, it, expect, vi, afterEach, beforeEach } from "vitest";
import * as React from "react";
import { readFileSync } from "node:fs";
import { render, cleanup, screen } from "@testing-library/react";
import { violaciones } from "../helpers/axe.js";

globalThis.React = React;

const sesion = vi.hoisted(() => ({ actual: null }));
vi.mock("../../src/hooks/useAuth.js", () => ({ useAuth: () => sesion.actual }));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: { currentUser: null } }));
vi.mock("firebase/firestore", async (original) => ({
  ...(await original()),
  collection: vi.fn(() => ({})),
  doc: vi.fn(() => ({})),
  getDocs: vi.fn(async () => ({
    docs: [{ id: "f1", data: () => ({ nombre: "Feria Sintética", activa: true, sectores: [], precios: [] }) }],
    forEach(fn) { this.docs.forEach(fn); },
  })),
  getDoc: vi.fn(async () => ({ exists: () => false, data: () => ({}) })),
  setDoc: vi.fn(), updateDoc: vi.fn(), deleteDoc: vi.fn(),
}));
vi.mock("../../src/hooks/useFirestore.js", () => ({
  useCodigoAutorizacion: () => ({ codigo: "", segundosRestantes: 0, error: null }),
  validarCodigoAutorizacion: vi.fn(), registrarHistorial: vi.fn(),
  actualizarFeriaConTarifa: vi.fn(), crearFeriaConTarifa: vi.fn(),
}));

const { default: GestionFerias } = await import("../../src/components/GestionFerias.jsx");
const { PERMISOS } = await import("../../src/lib/permisos.js");

const comoAdmin = (permisos) => {
  sesion.actual = { user: { uid: "a1", email: "a@prueba.invalid" }, rol: "admin", permisos, municipioId: "", feriasAsignadas: [], nombre: "Ana", puedeAutorizar: false, signOut: vi.fn() };
};
afterEach(cleanup);

describe("Gestión de Ferias respeta «Gestión de Ferias»", () => {
  it("admin sin el permiso: botones visibles pero deshabilitados, con el aviso que lo explica", async () => {
    comoAdmin(["ventas"]);
    render(React.createElement(GestionFerias));
    const crear = (await screen.findAllByRole("button", { name: /Crear Nueva Feria/ }))[0];
    expect(crear.disabled).toBe(true);
    const aviso = screen.getByText(/^Tu cuenta no tiene el permiso/);
    expect(aviso.getAttribute("role")).toBe("status");
    expect(aviso.textContent).toBe("Tu cuenta no tiene el permiso «Gestión de Ferias». Las acciones que lo requieren están deshabilitadas: pídeselo a un superadmin.");
    expect(aviso.id).not.toBe("");
    expect(crear.getAttribute("aria-describedby")).toBe(aviso.id);
    for (const b of await screen.findAllByRole("button", { name: /^Editar$/ })) expect(b.disabled).toBe(true);
    expect(screen.queryByRole("link", { name: /Historial/ })).toBeNull();
    expect(await violaciones(aviso)).toEqual([]);
  });
  it("admin con el permiso: habilitados y sin aviso", async () => {
    comoAdmin([...PERMISOS]);
    render(React.createElement(GestionFerias));
    const crear = (await screen.findAllByRole("button", { name: /Crear Nueva Feria/ }))[0];
    expect(crear.disabled).toBe(false);
    expect(screen.queryByText(/Tu cuenta no tiene/)).toBeNull();
  });
});

describe("cableado en pantallas grandes (fuente)", () => {
  const fuente = (f) => readFileSync(new URL(`../../src/components/${f}`, import.meta.url), "utf8");
  it("GestionPuestos consulta permisos.js para cada acción", () => {
    const f = fuente("GestionPuestos.jsx");
    expect(f).toMatch(/from\s+["']\.\.\/lib\/permisos\.js["']/);
    for (const a of ["vender", "agregar_puesto", "eliminar_puesto", "sobrescribir_venta", "anular_venta", "abrir_jornada"]) {
      expect(f, a).toContain(`puede(perfil, "${a}")`);
    }
    expect(f).not.toMatch(/\(rol === "admin" \|\| rol === "devs"\) && \(/);
  });
  it("Dashboard opera ventas con el permiso, no solo con el rol", () => {
    const f = fuente("Dashboard.jsx");
    expect(f).toContain('puede(perfil, "operar_venta")');
    expect(f).not.toContain("puedeOperarVenta(rol)");
  });
  it("useAuth expone permisos y municipioId", () => {
    const f = readFileSync(new URL("../../src/hooks/useAuth.js", import.meta.url), "utf8");
    expect(f).toMatch(/setPermisos\(/);
    expect(f).toMatch(/setMunicipioId\(/);
  });
});
```
El `id` del aviso se genera con `useId()` en cada pantalla y se pasa a `AvisoPermisos` y a los `aria-describedby`.

**Test B — `app/tests/unit/permisosHistorial.test.js`**
```js
import { describe, it, expect, vi } from "vitest";
import * as React from "react";

globalThis.React = React;
const { renderToStaticMarkup } = await import("react-dom/server");

const useAuthMock = vi.fn();
vi.mock("../../src/hooks/useAuth.js", () => ({ useAuth: () => useAuthMock() }));
vi.mock("../../src/hooks/useFirestore.js", () => ({
  useHistorial: () => ({ historial: [], loading: false, error: null }),
  registrarHistorial: vi.fn(),
}));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: { currentUser: null } }));
const { default: Historial } = await import("../../src/components/Historial.jsx");

const ver = (rol, permisos) => {
  useAuthMock.mockReturnValue({ user: { email: "o@prueba.invalid" }, nombre: "Operador", rol, permisos, puedeAutorizar: false, signOut: vi.fn() });
  return renderToStaticMarkup(React.createElement(Historial));
};
const DENEGADO = "No tienes permisos para ver el historial del sistema.";

describe("Historial respeta «Ver Historial»", () => {
  it("admin sin el permiso → acceso denegado", () => { expect(ver("admin", ["ventas"])).toContain(DENEGADO); });
  it("admin con el permiso → ve y puede exportar", () => {
    const html = ver("admin", ["historial"]);
    expect(html).not.toContain(DENEGADO);
    expect(html).toContain("Exportar CSV");
  });
  it("alcalde ve sin exportar; vendedor denegado; devs todo", () => {
    expect(ver("alcalde", [])).not.toContain("Exportar CSV");
    expect(ver("alcalde", [])).not.toContain(DENEGADO);
    expect(ver("vendedor", [])).toContain(DENEGADO);
    expect(ver("devs", [])).toContain("Exportar CSV");
  });
});
```

**Verificación**
```bash
cd app && npx vitest run tests/unit/permisosPantallas.test.js tests/unit/permisosHistorial.test.js   # rojo → verde
cd app && npm run test:unit    # verde completo (mocks de admin ajustados SOLO con permisos)
```
Además, verificación en vivo con el emulador (`PUBLIC_USAR_EMULADORES=true npm run dev` contra el emulador de la Tarea 1)
y chrome-devtools: capturas escritorio (1280) y móvil (390), claro y oscuro, de Gestión de Ferias con un admin sin
`gestion_ferias`; recorrido por teclado hasta el botón deshabilitado y el aviso. Guarda las capturas en
`/tmp/claude-1000/vp-permisos-granulares/capturas/` (no en el repo).

**Aceptación**: tests verdes; ningún `rol === "admin"` nuevo; admin con todos los permisos ve exactamente lo de hoy;
devs, vendedor y alcalde sin cambios visibles.

## Tarea 5 — Gestión de usuarios y asignación de vendedores por la función (bandera `PUBLIC_FUNCIONES_ACTIVAS`)

**Archivos**
- Nuevo `app/src/lib/funciones.js` (puro): `export const MENSAJE_SIN_SERVIDOR = "No se pudo conectar con el servidor.";`
  `export function funcionesActivas(bandera) { return bandera === "true"; }`
  `export function mensajeErrorFuncion(error) { const c = error?.details?.codigo; return typeof c === "string" && typeof error?.message === "string" && error.message !== "" ? error.message : MENSAJE_SIN_SERVIDOR; }`
  `export function nuevaClaveIdempotencia() { return globalThis.crypto.randomUUID().replaceAll("-", ""); }`
- Nuevo `app/src/lib/funcionesCliente.js`: `export async function llamarFuncion(nombre, datos)` con un `httpsCallable` por
  nombre en caché; misma preparación que `ventaServidorCliente.js:8-18` (App Check fuera de emuladores →
  `throw new Error(MENSAJE_SIN_APP_CHECK)`, región `REGION_FUNCIONES`, emulador en `PUBLIC_EMULADOR_FUNCTIONS_PORT || 5155`),
  timeout 30000; devuelve `data`. **No** modifiques `ventaServidorCliente.js`. Si otro plan ya creó estos dos archivos
  con este mismo contrato, reutilízalos y no los dupliques.
- `GestionUsuarios.jsx`: `PERMISOS_DISPONIBLES` pasa a ser `DESCRIPCION_PERMISOS` importado de `permisos.js`
  (borra la constante local); la validación de `handleSubmit` y `handleEditSubmit` usa `validarUsuarioAdmin`
  (snackbar `warning` con `r.mensaje`). Con `funcionesActivas(import.meta.env.PUBLIC_FUNCIONES_ACTIVAS)` (evaluado
  dentro de cada manejador, no a nivel de módulo):
  crear → `llamarFuncion("adminGuardarUsuario", { accion: "crear", idempotencyKey: nuevaClaveIdempotencia(), datos })`
  (sin `crearCuentaAuth`, sin `setDoc`, sin `registrarAccionUsuario`); editar (ambos caminos) → `accion: "actualizar"`;
  `toggleActivo` → `activar`/`desactivar`; `confirmarEliminar` → `eliminar` y solo muestra el aviso de
  `avisoDeEliminacion` si `respuesta.authEliminada !== true`. Errores → `showSnackbar(mensajeErrorFuncion(error), "error")`.
  Sin la bandera, el camino actual queda idéntico. El restablecimiento de contraseña no cambia.
- `GestionFerias.jsx:633-662` (asignar vendedores): con la bandera, por cada vendedor que cambia
  `llamarFuncion("adminGuardarUsuario", { accion: "asignarFeria", uid, feriaId, asignar, idempotencyKey: nuevaClaveIdempotencia() })`
  en vez de `updateDoc`; sin ella, igual que hoy.
- `.github/workflows/ci-cd.yml`, job `build`, `env:` debajo de `PUBLIC_VENTAS_SERVIDOR` (solo si no existe ya):
  `PUBLIC_FUNCIONES_ACTIVAS: "${{ github.event_name == 'pull_request' && 'false' || vars.PUBLIC_FUNCIONES_ACTIVAS }}"`.
- `docs/venta-servidor.md`: sección «Gestión de usuarios por servidor» con el orden de activación (Decisión 6), el
  parámetro `ADMIN_EXIGIR_MFA` y el retorno.

**Test — `app/tests/unit/usuariosPorFuncion.test.js`**
```js
// @vitest-environment jsdom
import { describe, it, expect, vi, afterEach, beforeEach } from "vitest";
import * as React from "react";
import { readFileSync } from "node:fs";
import { render, cleanup, screen, within } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

globalThis.React = React;

const fs = vi.hoisted(() => ({ getDocs: vi.fn(), setDoc: vi.fn(), updateDoc: vi.fn(), deleteDoc: vi.fn() }));
const fn = vi.hoisted(() => ({ llamarFuncion: vi.fn() }));
const alta = vi.hoisted(() => ({ crearCuentaAuth: vi.fn(async () => "uid-cliente") }));
vi.mock("firebase/firestore", () => ({
  getDocs: (...a) => fs.getDocs(...a), collection: (_db, n) => n, query: (r) => r, orderBy: () => ({}),
  updateDoc: (...a) => fs.updateDoc(...a), doc: (_db, col, id) => ({ col, id }), deleteDoc: (...a) => fs.deleteDoc(...a), setDoc: (...a) => fs.setDoc(...a),
}));
vi.mock("firebase/auth", () => ({ sendPasswordResetEmail: vi.fn() }));
vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: {}, crearCuentaAuth: (...a) => alta.crearCuentaAuth(...a) }));
vi.mock("../../src/lib/funcionesCliente.js", () => ({ llamarFuncion: (...a) => fn.llamarFuncion(...a) }));
vi.mock("../../src/hooks/useFirestore.js", () => ({ registrarHistorial: vi.fn() }));
vi.mock("../../src/hooks/useAuth.js", () => ({ useAuth: () => ({ user: { email: "devs@t.local" }, rol: "devs", signOut: vi.fn() }) }));

const { default: GestionUsuarios } = await import("../../src/components/GestionUsuarios.jsx");
const { mensajeErrorFuncion, funcionesActivas, MENSAJE_SIN_SERVIDOR } = await import("../../src/lib/funciones.js");

const USUARIO = { id: "u1", data: () => ({ nombre: "Persona Ficticia", email: "persona@t.local", rol: "admin", activo: true, permisos: ["ventas"] }) };
beforeEach(() => {
  fs.getDocs.mockImplementation(async (ref) => ({ docs: ref === "usuarios" ? [USUARIO] : [] }));
  fn.llamarFuncion.mockReset();
  alta.crearCuentaAuth.mockClear(); fs.setDoc.mockClear(); fs.updateDoc.mockClear();
});
afterEach(() => { cleanup(); vi.unstubAllEnvs(); });

async function crearAdmin(u) {
  await screen.findAllByText("Persona Ficticia");
  await u.click(screen.getAllByRole("button", { name: /Nuevo Usuario/ })[0]);
  const d = screen.getByRole("dialog", { name: "Nuevo Usuario" });
  await u.type(within(d).getByLabelText(/^Email/), "nueva@t.local");
  await u.type(within(d).getByLabelText(/^Nombre Completo/), "Nueva Persona");
  await u.type(within(d).getByLabelText(/^Contraseña/), "secreta123");
  await u.selectOptions(within(d).getByLabelText(/^Rol/), "admin");
  await u.click(within(d).getByLabelText(/Gestión de Ferias/));
  await u.click(within(d).getByRole("button", { name: "Crear" }));
}

describe("GestionUsuarios con PUBLIC_FUNCIONES_ACTIVAS=true", () => {
  it("crear usa adminGuardarUsuario y no escribe Firestore ni crea la cuenta en el cliente", async () => {
    vi.stubEnv("PUBLIC_FUNCIONES_ACTIVAS", "true");
    fn.llamarFuncion.mockResolvedValue({ ok: true, accion: "crear", uid: "u9" });
    const u = userEvent.setup();
    render(React.createElement(GestionUsuarios));
    await crearAdmin(u);
    expect(fn.llamarFuncion).toHaveBeenCalledTimes(1);
    const [nombre, datos] = fn.llamarFuncion.mock.calls[0];
    expect(nombre).toBe("adminGuardarUsuario");
    expect(datos).toMatchObject({ accion: "crear", datos: { email: "nueva@t.local", nombre: "Nueva Persona", rol: "admin", permisos: ["gestion_ferias"], password: "secreta123" } });
    expect(datos.idempotencyKey).toMatch(/^[A-Za-z0-9_-]{16,128}$/);
    expect(alta.crearCuentaAuth).not.toHaveBeenCalled();
    expect(fs.setDoc).not.toHaveBeenCalled();
  });
  it("el error del servidor se muestra con su mensaje", async () => {
    vi.stubEnv("PUBLIC_FUNCIONES_ACTIVAS", "true");
    fn.llamarFuncion.mockRejectedValue(Object.assign(new Error("Este correo electrónico ya está en uso"), { details: { codigo: "correo_en_uso" } }));
    const u = userEvent.setup();
    render(React.createElement(GestionUsuarios));
    await crearAdmin(u);
    expect(await screen.findByText("Este correo electrónico ya está en uso")).toBeTruthy();
  });
});

describe("sin la bandera, el camino de hoy", () => {
  it("crea la cuenta en el cliente y escribe usuarios/{uid}", async () => {
    vi.stubEnv("PUBLIC_FUNCIONES_ACTIVAS", "false");
    const u = userEvent.setup();
    render(React.createElement(GestionUsuarios));
    await crearAdmin(u);
    expect(alta.crearCuentaAuth).toHaveBeenCalledWith("nueva@t.local", "secreta123");
    expect(fs.setDoc).toHaveBeenCalled();
    expect(fn.llamarFuncion).not.toHaveBeenCalled();
  });
});

describe("piezas puras y cableado", () => {
  it("funcionesActivas y mensajeErrorFuncion", () => {
    expect(funcionesActivas("true")).toBe(true);
    expect(funcionesActivas(undefined)).toBe(false);
    expect(mensajeErrorFuncion({ message: "x", details: { codigo: "validacion" } })).toBe("x");
    expect(mensajeErrorFuncion(new Error("internal"))).toBe(MENSAJE_SIN_SERVIDOR);
  });
  it("GestionFerias asigna vendedores por la función con la bandera", () => {
    const f = readFileSync(new URL("../../src/components/GestionFerias.jsx", import.meta.url), "utf8");
    expect(f).toContain('accion: "asignarFeria"');
    expect(f).toMatch(/funcionesActivas\(import\.meta\.env\.PUBLIC_FUNCIONES_ACTIVAS\)/);
  });
  it("GestionUsuarios ya no define su propia lista de permisos", () => {
    const f = readFileSync(new URL("../../src/components/GestionUsuarios.jsx", import.meta.url), "utf8");
    expect(f).not.toMatch(/const PERMISOS_DISPONIBLES\s*=\s*\[/);
    expect(f).toContain("DESCRIPCION_PERMISOS");
  });
  it("el build recibe PUBLIC_FUNCIONES_ACTIVAS, apagado en los PR", () => {
    const wf = readFileSync(new URL("../../../.github/workflows/ci-cd.yml", import.meta.url), "utf8");
    expect(wf).toContain(`PUBLIC_FUNCIONES_ACTIVAS: "\${{ github.event_name == 'pull_request' && 'false' || vars.PUBLIC_FUNCIONES_ACTIVAS }}"`);
  });
});
```

**Verificación**
```bash
cd app && npx vitest run tests/unit/usuariosPorFuncion.test.js tests/unit/gestionUsuariosRolInicial.test.js tests/unit/gestionUsuariosSinPassword.test.js tests/unit/usuariosDialogos.test.js
cd app && npm run test:unit
```
Verificación en vivo (emulador con funciones, build con `PUBLIC_FUNCIONES_ACTIVAS=true`): crear un admin con dos
permisos, editarlo, desactivarlo y eliminarlo desde la pantalla; capturas escritorio/móvil, claro/oscuro, del modal
con el error «Este correo electrónico ya está en uso»; teclado completo y `Esc` cierra el modal.

**Aceptación**: tests verdes; sin la bandera el comportamiento es byte a byte el de hoy (los tests existentes de
GestionUsuarios siguen verdes sin tocar sus expectativas).

## Tarea 6 — Verificación final

Registra cada comando con `verificar.sh vp-permisos-granulares final '<cmd>'`:
```bash
cd app && npm run test:unit
npm --prefix app/functions run verificar-compartido
bash /tmp/claude-1000/vp-permisos-granulares/funciones-emu.sh            # unit + integración de funciones
bash /tmp/claude-1000/vp-permisos-granulares/comparar-reglas.sh          # IDENTICAS contra la línea base de la Tarea 3
cd app && npm run build
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
git diff --stat feature/claude-venta-servidor-20261106...HEAD
```
**Aceptación**: todos salen 0 (los escáneres: sin hallazgos altos; si los hay, se corrigen en la tarea que
corresponda); `comparar-reglas.sh` imprime `IDENTICAS`; el diff no toca funciones de reglas del camino de venta
(`escrituraPuesto`, `operaFeria`, `ventaValida`, `cupo*`, `historial`), ni `ventaServidorCliente.js`.

## Fuera de alcance

- Exigir los permisos granulares en las **reglas** de ferias, puestos, ventas y historial (escritura directa del
  navegador). Hasta que cada dominio pase a funciones, un admin sin un permiso todavía puede hacer esa escritura
  saltándose la UI; la garantía server-side completa existe hoy solo para la venta en ferias con `ventaServidor: true`
  y para la gestión de usuarios con `usuariosServidor: true`. No se agregan expresiones al camino de venta.
- Migrar o rellenar `permisos` de los admins existentes. **Riesgo**: con «denegar por defecto», un admin cuya ficha
  no tenga permisos marcados pierde los botones al publicar. Antes del despliegue, César o un devs debe revisar en
  Gestión de Usuarios a cada admin y marcarle sus permisos (la etiqueta «Sin permisos» los identifica).
- Pantalla `Inscritos.jsx` (sus permisos los decide la API Laravel) y `AuthGuard.jsx` (rutas por rol, sin cambio).
- Inscripción de MFA: con `ADMIN_EXIGIR_MFA=true` y SMS MFA aún apagado, un devs sin segundo factor no puede usar
  `adminGuardarUsuario`; por eso `usuariosServidor` se enciende solo después de que los devs tengan MFA (o con
  `ADMIN_EXIGIR_MFA=false` declarado a propósito y documentado).
- Endurecer el largo mínimo de contraseña (hoy 6) y proteger el último devs del sistema.
- Unificar `ventaServidorCliente.js` con `funcionesCliente.js`.
- Desplegar funciones, reglas o hosting; activar Blaze.

PLAN_LISTO
