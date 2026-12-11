# Plan v2: puesto extra siempre con precio, autor y motivo (replanificado tras #152 y el bloqueo)

Spec: `docs/superpowers/specs/2026-11-24-puesto-extra-con-precio-design.md` (leerlo primero; donde choque con este plan, manda este plan: #152 cambió quién agrega).
Rama: `bugfix/claude-puestos-extra-precio-20261124`. Worktree: `/home/cesar/ai-worktrees/vp-puestos-extra` (HEAD de partida `b2136a3a`, merge de develop con #152, bloqueo y sesión persistente). El PR va a `develop`.
Plan v1 (sellado el 24-nov contra `8c48f7a7`): `/home/cesar/Dev/reports/muni/planes-respaldo-20261124/estado-vp-puestos-extra/puesto-extra-precio/plan.md`.

**Ya hecho, no se rehace:** Tarea 1 del v1 (`preciosBaseParaExtra`, commit `030ee401`, más `25a6c578`) y Tarea 2 del v1 (callable `adminAgregarPuestoExtra`, commit `1751171a`). Este plan numera sus tareas desde la 3 para no pisar esos números.

Reglas que valen para todas las tareas:
- Trabajar en `app/`. Usar `git -C` o `env -C` (un hook bloquea `cd … &&`).
- **Emuladores** (el `/tmp/vp-puesto-extra/emu.sh` del v1 ya no existe). Se usa lo mismo que CI (`.github/workflows/ci-cd.yml:272,402`):
  - reglas: `env -C app npm run test:reglas -- <archivos>` (los argumentos reemplazan a `tests/reglas` vía `FILTROS`, `scripts/ci/relojDeMediodia.mjs`);
  - funciones acotadas: `env -C app node ../scripts/ci/relojDeMediodia.mjs 'npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore --project demo-venta-puestos "npm --prefix functions exec -- vitest run --root functions <archivos> --no-file-parallelism"'`.
  - En este equipo no está `libfaketime`: el script avisa y corre con el reloj real (las ventas fallan entre 03:00 y 04:00 UTC; no correr ahí).
  - **Aislamiento:** los puertos de test son 8385/9380/5380 (`app/firebase.test.json`). Antes de lanzar, `ss -ltn | grep -E ':(8385|9380|5380)\b'`; si están ocupados por otra sesión, usar una copia de `firebase.test.json` fuera del repo con otros puertos (`--config <copia>`). Nunca matar procesos ajenos.
- **Código compartido:** toda edición de `app/src/lib/*.js` que esté en `ENTRADAS` (`functions/scripts/copiarCompartido.mjs:12`; `preciosBaseParaExtra.js` ya está) se vuelve a copiar con `env -C app node functions/scripts/copiarCompartido.mjs` y se comprueba con `--verificar`.
- No tocar las etiquetas ni `formatearNumeroPuesto`. No cambiar `CHANGELOG.md`.
- Commit por tarea con `git commit --only -- <rutas>`, en español y sin atribución a IA.
- Los tests de aceptación de abajo se copian TAL CUAL. Si un fixture (no una aserción) no calza con el código real, se ajusta solo el fixture y se explica en el commit.

## Diagnóstico

Qué cambió en develop desde el v1 (`git log 8c48f7a7..b2136a3a`, 49 commits) y cómo afecta:

1. **#152 dejó agregar y quitar puestos solo a Superadmin (`devs`).**
   - `app/src/lib/permisos.js:85` `agregar_puesto: accion("Agregar puesto", ["devs"], "agregar_puestos")`, `:86` `eliminar_puesto` igual, y `:87` acción nueva `editar_matriz` (solo `devs`). `docs/PERMISOS-POR-ROL.md:39-42` lo documenta. `PERMISOS_FIJOS.vendedor` (`permisos.js:63`) sigue trayendo `agregar_puestos`, pero el rol manda.
   - La UI usa esa misma acción: `GestionPuestos.jsx:3551` (`handleAgregarPuesto`, `puede(perfil, "agregar_puesto")`) y `:4580` (el botón solo se pinta con `puede(perfil, "agregar_puesto")`). La matriz usa `editar_matriz` (`GestionFerias.jsx:509`, `functions/src/sectores/nucleo.js:80`).
   - Reglas: `app/firestore.rules:1350` `allow create: if esRol(['devs']) && escrituraPuesto(...)` en `puestos_extra`; `:1352` el borrado también solo `devs`.
   - **Consecuencia para la Tarea 2 ya commiteada:** la callable autoriza con `autorizar(perfil, "agregar_puesto", …)` (`functions/src/puestos/agregarPuestoExtra.js:191`), que es el permiso correcto y ya queda en solo `devs`; pero su test (`functions/tests/integracion/adminAgregarPuestoExtra.test.js`) llama como `vend` y **hoy está en rojo: 10 de 14** (`sin_permiso` donde esperaba otra cosa; comprobado el 26-nov con el comando de la Tarea 3).
   - El precio distinto del heredado se autoriza con `editar_feria` (`agregarPuestoExtra.js:223`), que #152 ya no usa para la matriz: debe ser `editar_matriz`. Hoy los dos chequeos (`agregar_puesto` y `editar_matriz`) los pasa solo `devs`, así que `sin_permiso_precio` queda como defensa en profundidad, inalcanzable con los roles actuales (no se le escribe test de integración; un test de fuente fija el permiso).
   - **MFA:** `functions/src/index.js:171-177` (y el encabezado `:34-37`) usa `VENTAS_EXIGIR_MFA` «porque la usa el vendedor en terreno». Eso ya no es cierto: la usa Superadmin desde el panel. Debe usar `opcionesAdmin` (`index.js:92`, `EXIGIR_MFA`), como `adminGuardarSectores` y el bloqueo (`index.js:163`). No hay razón en contrario: el vendedor ya no la llama.
   - La UI tiene una rama de código de autorización para `rol === "admin"` al agregar (`GestionPuestos.jsx:3559-3563` y `:3503-3515` en `handleCodigoSuccess`) que #152 dejó muerta: un admin ya no ve el botón.
2. **Bloqueo administrativo (#156/#160).**
   - El estado `bloqueado` lo escriben solo las funciones (`functions/src/bloqueo/operacion.js:80`) y **solo sobre puestos de la grilla** (`ferias/{f}/puestos/{sector_N}`, `operacion.js:44`), con `numero <= totalPuestos` (`src/lib/bloqueoPuestos.js:144`). Un extra (`numero > totalPuestos`, colección `puestos_extra`) no se bloquea.
   - El id de un extra (`slug_N`) es el mismo que tendría el puesto de grilla `N` del mismo sector. `adminGuardarSectores` impide achicar un sector por debajo del mayor puesto registrado (`functions/src/sectores/guardarSectores.js:61-65`), así que en estado válido no hay un `puestos/{id}` con el número del extra nuevo. Pero la callable no lo comprueba (`agregarPuestoExtra.js:210` solo mira `puestos_extra/{id}`): si existiera (dato heredado, script de emergencia), crearía un extra con el mismo id que un puesto bloqueado o vendido, y la venta y los compradores comparten `puestoId` entre las dos colecciones (`firestore.rules:1036`). Comprobado: con `puestos/tranque_6` bloqueado, hoy la callable responde `ok`.
   - Reglas del bloqueo: el veto a `bloqueado` va dentro de los caminos de `escrituraPuesto` (`firestore.rules:418-422`, `:889-890`) «para caber en el presupuesto de expresiones» (`docs/firestore-rules-budget-1000.md`). El `allow update` de `puestos_extra` (`:1351`) no debe anteponer chequeos caros: se agrega UNA condición barata (`diff().affectedKeys().hasAny([...])`) y se corre la suite de reglas que toca `puestos_extra` para comprobar que el lote de venta sigue cabiendo.
3. **Sesión persistente / revocación (`sesion_valida_desde`, #154/#162).** No toca este flujo: la callable usa Admin SDK y la regla nueva (`firestore.rules`, `sesionValidaIntacta`) aplica a `usuarios/{uid}`. Sin cambios.
4. **WIP salvado de T3/T4** (`/home/cesar/Dev/reports/muni/planes-respaldo-20261124/puestos-extra-wip/`): sirve casi textual.
   - `rastreados.patch`: la regla `allow create: if false` + inmutabilidad de `creadoPor`/`motivo` + `avisos_admin`; el traslado de `preciosResueltos` a `compartido/preciosBaseParaExtra.js` como `preciosResueltosDeExtra`/`extraCubierto` (para que el diálogo use el mismo cálculo que el servidor); el wrapper `agregarPuestoExtra` y `MENSAJES_PUESTO_EXTRA`/`mensajeErrorPuestoExtra` en `funcionesCliente.js`. Se puede aplicar como punto de partida (`git -C <wt> apply --3way`), pero los tests de abajo mandan.
   - `8-archivos.tgz`: los tests `puestosExtraServidor.rules.test.js`, `dialogoAgregarPuestoExtra.test.js` y `agregarPuestoSoloServidor.test.js`, ampliados abajo.
5. **Tests existentes que este plan cambia a propósito** (porque afirman lo que deja de ser cierto):
   - reglas que esperan que `devs` cree un extra desde el cliente: `tests/reglas/permisosSuperadmin.rules.test.js:87-90`, `tests/reglas/firestore.rules.test.js:175`, `tests/reglas/endurecimiento.rules.test.js:79`;
   - `tests/unit/historialPuestos.test.js:96-109` y `:137-147` (agregar abría un `ConfirmModal` y el navegador escribía `puesto_agregado`).
6. Avisos «Precios sin configurar»: `AvisoPreciosFaltantes` (`GestionFerias.jsx:469-501`, no exportado) solo escanea la matriz (`tramosSinPrecio`, `precioVenta.js:277`). `GestionFerias` no carga los extras de cada feria; `GestionPuestos` sí (`usePuestos`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es la corrección de una callable transaccional que ya sigue el patrón del repo (`adminGuardarSectores`, `functions/src/sectores/guardarSectores.js`), una regla de Firestore y un diálogo de presentación. No aparece una variante de comportamiento que justifique un patrón.

## Tarea 3 — Corrección de `adminAgregarPuestoExtra` tras #152 y el bloqueo

Constructor: opus (permisos, MFA y transacción del servidor).

Archivos:
- `app/functions/src/puestos/agregarPuestoExtra.js`
- `app/functions/src/index.js` (bloque `:171-177` y encabezado `:34-37`)
- `app/src/lib/preciosBaseParaExtra.js` y su copia `app/functions/compartido/preciosBaseParaExtra.js` (por `copiarCompartido.mjs`)
- tests: `app/functions/tests/integracion/adminAgregarPuestoExtra.test.js` (se reemplaza entero), `app/functions/tests/unit/agregarPuestoExtraIndex.test.js` (nuevo), `app/tests/unit/preciosResueltosDeExtra.test.js` (nuevo)

Cambios:
1. `index.js`: `crearAdminAgregarPuestoExtra({ db, FieldValue, HttpsError, log: logger, opciones: opcionesAdmin })`. Reescribir el comentario de `:171-172` y el párrafo `:34-37`: «la usa Superadmin desde el panel (#152); MFA por `EXIGIR_MFA` como las demás administrativas». La exportación con `LLAMABLE_ADMIN` no cambia.
2. `agregarPuestoExtra.js`:
   - el precio distinto del heredado exige `autorizar(perfil, "editar_matriz", { feria, feriaId })` (antes `editar_feria`, `:223`); el código de error sigue siendo `sin_permiso_precio`;
   - leer también `ferias/{feriaId}/puestos/{puestoId}` (el puesto de grilla con el mismo id) antes de cualquier escritura, junto con `puestos_extra/{puestoId}` (un `tx.getAll` de los dos en lugar del `tx.get` de `:210`); si cualquiera de los dos existe → `puesto_existente`. No crea ni regla ni versión;
   - mover `preciosResueltos` y `cubierto` (`:126-144`) a `src/lib/preciosBaseParaExtra.js` como `export function preciosResueltosDeExtra(feria, sector, numero)` y `export function extraCubierto(feria, sector, numero)` (el cuerpo es el del WIP, `rastreados.patch`), importarlas desde `../../compartido/preciosBaseParaExtra.js` y quitar de la callable los imports que sobren. Regenerar la copia compartida.
   - el comentario de cabecera de la callable no debe decir que la usa el vendedor.

Test `app/functions/tests/integracion/adminAgregarPuestoExtra.test.js` (reemplaza el actual; los 13 primeros casos ya pasan con el código actual, los dos de bloqueo están en rojo):

```js
import { describe, it, expect, beforeEach } from "vitest";
import { FieldValue } from "firebase-admin/firestore";
import { HttpsError } from "firebase-functions/v2/https";
import { db, sembrar, sembrarBase, leer, peticion, crearManejador, solicitud, codigoDe, FERIA, FERIA_BASE } from "./entorno.js";
import { crearAdminAgregarPuestoExtra } from "../../src/puestos/agregarPuestoExtra.js";

// Desde #152 (2026-11-24) agregar un puesto extra es solo de Superadmin (`devs`): lo agrega `dev` y el
// vendedor solo lo vende. El vendedor conserva `agregar_puestos` en sus permisos fijos y aun así no puede.
const TRANQUE = [{ sector: "Sector Tranque", desde: 1, hasta: 5, precio: 3000 }];
const MOTIVO = "Puesto adicional pedido en terreno";
let n = 0;
const clave = () => `clave-extra-${String(++n).padStart(10, "0")}`;
const sol = (extra = {}) => ({ feriaId: FERIA, sector: "Sector Tranque", motivo: MOTIVO, idempotencyKey: clave(), ...extra });
const manejador = ({ exigirMfa = true, exigirAppCheck = true } = {}) => crearAdminAgregarPuestoExtra({
  db, FieldValue, HttpsError, log: { info() {}, warn() {}, error() {} }, opciones: () => ({ exigirMfa, exigirAppCheck }),
});
const llamar = (uid, data, op) => manejador(op)(peticion({ uid, data }));
const extras = async () => (await db.collection(`ferias/${FERIA}/puestos_extra`).get()).docs.map((d) => ({ id: d.id, ...d.data() }));
const avisos = async () => (await db.collection(`ferias/${FERIA}/avisos_admin`).get()).docs.map((d) => d.data());
const historial = async () => (await db.collection("historial").get()).docs.map((d) => d.data());
const DEV = { uid: "dev", nombre: "Dev Uno" };

beforeEach(async () => {
  await sembrarBase({ feria: { precios: [...FERIA_BASE.precios, ...TRANQUE] } });
});

describe("adminAgregarPuestoExtra", () => {
  it("sin regla base en el sector rechaza y no crea nada", async () => {
    await sembrarBase({ feria: { precios: FERIA_BASE.precios } });
    expect(await codigoDe(llamar("dev", sol()))).toBe("sin_precio_base");
    expect(await extras()).toEqual([]);
    expect((await leer(`ferias/${FERIA}`)).tarifaVersion).toBeUndefined();
  });

  it("con el precio heredado crea el puesto, la regla y la versión de tarifa en una transacción", async () => {
    const r = await llamar("dev", sol());
    expect(r).toEqual({ estado: "creado", puestoId: "tranque_6", numero: 6, reglaCreada: true, tarifaVersion: 1, idempotentReplay: false });
    expect(await leer(`ferias/${FERIA}/puestos_extra/tranque_6`)).toMatchObject({
      numero: 6, sector: "Sector Tranque", estado: "disponible", esExtra: true, creadoPor: DEV, motivo: MOTIVO,
    });
    const feria = await leer(`ferias/${FERIA}`);
    expect(feria.tarifaVersion).toBe(1);
    expect(feria.precios).toContainEqual({ sector: "Sector Tranque", desde: 6, hasta: 6, paridad: "todos", prioridad: 0, precio: 3000 });
    const tarifa = await leer(`ferias/${FERIA}/tarifas/1`);
    expect(tarifa).toMatchObject({ version: 1, por: "dev" });
    expect(tarifa.despues.precios).toEqual(feria.precios);
    expect(tarifa.antes.precios).toEqual([...FERIA_BASE.precios, ...TRANQUE]);
  });

  it("el puesto creado lo vende un vendedor en el servidor", async () => {
    await llamar("dev", sol());
    const venta = crearManejador()(peticion({ uid: "vend", data: solicitud({ puestos: [{ id: "tranque_6", esExtra: true }], clave: "clave-0000000000000099" }) }));
    expect(await codigoDe(venta)).toBe("ok");
  });

  it("#152: solo Superadmin agrega; vendedor (con `agregar_puestos` fijo), admin de ferias y admin sin permiso no", async () => {
    for (const uid of ["vend", "adminFerias", "adminGraneros", "adminSinVentas", "alcalde"]) {
      expect(await codigoDe(llamar(uid, sol()))).toBe("sin_permiso");
    }
    expect(await extras()).toEqual([]);
    expect((await leer(`ferias/${FERIA}`)).tarifaVersion).toBeUndefined();
  });

  it("Superadmin fija otro precio en la misma llamada", async () => {
    const r = await llamar("dev", sol({ precios: [{ residencia: null, precio: 4500 }] }));
    expect(r.reglaCreada).toBe(true);
    expect((await leer(`ferias/${FERIA}`)).precios).toContainEqual({ sector: "Sector Tranque", desde: 6, hasta: 6, paridad: "todos", prioridad: 0, precio: 4500 });
  });

  it("el motivo es obligatorio", async () => {
    expect(await codigoDe(llamar("dev", sol({ motivo: "   " })))).toBe("motivo_invalido");
    expect(await extras()).toEqual([]);
  });

  it("si el número ya está cubierto no crea regla ni versión", async () => {
    await sembrarBase({ feria: { precios: [...FERIA_BASE.precios, { sector: "Sector Tranque", desde: 1, hasta: "final", precio: 3000 }] } });
    const r = await llamar("dev", sol());
    expect(r).toMatchObject({ puestoId: "tranque_6", reglaCreada: false, tarifaVersion: null });
    expect((await leer(`ferias/${FERIA}`)).tarifaVersion).toBeUndefined();
  });

  it("si el número ya está cubierto no se aceptan precios", async () => {
    await sembrarBase({ feria: { precios: [...FERIA_BASE.precios, { sector: "Sector Tranque", desde: 1, hasta: "final", precio: 3000 }] } });
    expect(await codigoDe(llamar("dev", sol({ precios: [{ residencia: null, precio: 3000 }] })))).toBe("ya_tiene_precio");
  });

  it("es idempotente: la misma clave no crea dos puestos", async () => {
    const datos = sol();
    await llamar("dev", datos);
    const r2 = await llamar("dev", datos);
    expect(r2.idempotentReplay).toBe(true);
    expect(await extras()).toHaveLength(1);
  });

  it("los extras siguientes son consecutivos", async () => {
    await llamar("dev", sol());
    const r = await llamar("dev", sol());
    expect(r).toMatchObject({ puestoId: "tranque_7", numero: 7, tarifaVersion: 2 });
  });

  it("deja historial con autor y motivo, y un aviso informativo para los admins", async () => {
    await llamar("dev", sol());
    const h = (await historial()).filter((x) => x.tipo === "puesto_agregado");
    expect(h).toHaveLength(1);
    expect(h[0]).toMatchObject({ usuarioUid: "dev", detalles: { feriaId: FERIA, sector: "Sector Tranque", puestoNumero: 6, motivo: MOTIVO, reglaCreada: true, tarifaVersion: 1 } });
    const a = await avisos();
    expect(a).toHaveLength(1);
    expect(a[0]).toMatchObject({
      tipo: "puesto_extra", puestoId: "tranque_6", sector: "Sector Tranque", numero: 6,
      precios: [{ residencia: null, precio: 3000 }], creadoPor: DEV, motivo: MOTIVO, leidoPor: [],
    });
  });

  it("con residencias crea una regla por residencia con los montos del último tramo", async () => {
    const R = ["Residentes La Compañía", "Residentes Graneros", "Público General"];
    await sembrarBase({ feria: { precios: [...FERIA_BASE.precios, ...R.map((residencia, i) => ({ sector: "Sector Tranque", desde: 1, hasta: 5, paridad: "todos", residencia, prioridad: 0, precio: [37000, 55000, 74000][i] }))] } });
    await llamar("dev", sol());
    const nuevas = (await leer(`ferias/${FERIA}`)).precios.filter((p) => p.sector === "Sector Tranque" && p.desde === 6);
    expect(nuevas).toEqual(R.map((residencia, i) => ({ sector: "Sector Tranque", desde: 6, hasta: 6, paridad: "todos", residencia, prioridad: 0, precio: [37000, 55000, 74000][i] })));
  });

  it("sin segundo factor o sin App Check se rechaza", async () => {
    await expect(manejador()(peticion({ uid: "dev", mfa: false, data: sol() }))).rejects.toBeTruthy();
    await expect(manejador()(peticion({ uid: "dev", app: false, data: sol() }))).rejects.toBeTruthy();
    expect(await extras()).toEqual([]);
  });

  it("bloqueo: no pisa un puesto de la grilla bloqueado con el mismo id (ni crea regla ni versión)", async () => {
    // Estado que `adminGuardarSectores` no debería permitir, pero que la callable no puede dar por imposible:
    // un `puestos/tranque_6` bloqueado más allá del total del sector. El extra comparte el id.
    await sembrar({
      [`ferias/${FERIA}/puestos/tranque_6`]: {
        numero: 6, sector: "Sector Tranque", estado: "bloqueado", bloqueado_admin: true, lote_bloqueo_id: "lote-1",
      },
    });
    expect(await codigoDe(llamar("dev", sol()))).toBe("puesto_existente");
    expect(await extras()).toEqual([]);
    expect((await leer(`ferias/${FERIA}`)).tarifaVersion).toBeUndefined();
    expect((await leer(`ferias/${FERIA}/puestos/tranque_6`)).estado).toBe("bloqueado");
  });

  it("bloqueo: tampoco crea el extra si el puesto de la grilla con ese id está vendido", async () => {
    await sembrar({
      [`ferias/${FERIA}/puestos/tranque_6`]: { numero: 6, sector: "Sector Tranque", estado: "vendido", venta: { ventaId: "v1" } },
    });
    expect(await codigoDe(llamar("dev", sol()))).toBe("puesto_existente");
    expect(await extras()).toEqual([]);
  });
});
```

Test `app/functions/tests/unit/agregarPuestoExtraIndex.test.js` (nuevo):

```js
// functions/tests/unit/agregarPuestoExtraIndex.test.js — plan puesto-extra-precio v2, Tarea 3.
// Desde #152 agregar un puesto extra es una acción de Superadmin, no del vendedor en terreno: el segundo
// factor lo decide el interruptor administrativo (`EXIGIR_MFA`, vía `opcionesAdmin`), no el de la venta.
import { describe, it, expect } from "vitest";
import { readFileSync } from "node:fs";

const index = readFileSync(new URL("../../src/index.js", import.meta.url), "utf8");
const handler = readFileSync(new URL("../../src/puestos/agregarPuestoExtra.js", import.meta.url), "utf8");
const bloque = index.match(/crearAdminAgregarPuestoExtra\(\{[\s\S]*?\}\);/)?.[0] ?? "";

describe("index.js publica adminAgregarPuestoExtra como función administrativa", () => {
  it("se exporta con LLAMABLE_ADMIN (App Check como las demás administrativas)", () => {
    expect(index).toMatch(/export const adminAgregarPuestoExtra = onCall\(LLAMABLE_ADMIN,/);
  });

  it("el segundo factor sale de `opcionesAdmin` (EXIGIR_MFA) y no de VENTAS_EXIGIR_MFA", () => {
    expect(bloque).not.toBe("");
    expect(bloque).toMatch(/opciones:\s*opcionesAdmin\b/);
    expect(bloque).not.toContain("VENTAS_EXIGIR_MFA");
  });

  it("ningún comentario de index.js sigue diciendo que la usa el vendedor en terreno", () => {
    expect(index).not.toMatch(/vendedor en\s+(\/\/\s*)?terreno/);
  });

  it("cambiar el precio heredado exige `editar_matriz` (la acción que #152 dejó a Superadmin), no `editar_feria`", () => {
    expect(handler).toMatch(/autorizar\(perfil, "editar_matriz"/);
    expect(handler).not.toContain('"editar_feria"');
    expect(handler).toMatch(/autorizar\(perfil, "agregar_puesto"/);
  });
});
```

Test `app/tests/unit/preciosResueltosDeExtra.test.js` (nuevo):

```js
// app/tests/unit/preciosResueltosDeExtra.test.js — plan puesto-extra-precio v2, Tarea 3.
// La cobertura de precio de un puesto extra se calcula con UNA función compartida (servidor y panel):
// `preciosResueltosDeExtra` (montos que la matriz resuelve hoy por residencia) y `extraCubierto`.
import { describe, it, expect } from "vitest";
import { preciosResueltosDeExtra, extraCubierto } from "../../src/lib/preciosBaseParaExtra.js";
import * as compartido from "../../functions/compartido/preciosBaseParaExtra.js";

const R = ["Residentes La Compañía", "Residentes Graneros", "Público General"];
const fila = (sector, desde, hasta, montos) =>
  montos.map((precio, i) => ({ sector, desde, hasta, paridad: "todos", residencia: R[i], prioridad: 0, precio }));

describe("preciosResueltosDeExtra / extraCubierto", () => {
  it("sector sin residencias: una fila `residencia: null` con el monto, o null si no cubre", () => {
    const feria = { precios: [{ sector: "Sector Tranque", desde: 1, hasta: 5, precio: 3000 }] };
    expect(preciosResueltosDeExtra(feria, "Sector Tranque", 3)).toEqual([{ residencia: null, precio: 3000 }]);
    expect(preciosResueltosDeExtra(feria, "Sector Tranque", 6)).toEqual([{ residencia: null, precio: null }]);
    expect(extraCubierto(feria, "Sector Tranque", 3)).toBe(true);
    expect(extraCubierto(feria, "Sector Tranque", 6)).toBe(false);
  });

  it("con residencias: una fila por residencia; cubierto solo si TODAS tienen monto", () => {
    const feria = { precios: fila("Sector Tranque", 1, 233, [37000, 55000, 74000]) };
    expect(preciosResueltosDeExtra(feria, "Sector Tranque", 233)).toEqual(
      R.map((residencia, i) => ({ residencia, precio: [37000, 55000, 74000][i] })),
    );
    expect(extraCubierto(feria, "Sector Tranque", 234)).toBe(false);
    const parcial = { precios: [...feria.precios, ...fila("Sector Tranque", 234, 234, [37000, 55000, 74000]).slice(0, 2)] };
    expect(extraCubierto(parcial, "Sector Tranque", 234)).toBe(false);
    const completa = { precios: [...feria.precios, ...fila("Sector Tranque", 234, 234, [37000, 55000, 74000])] };
    expect(extraCubierto(completa, "Sector Tranque", 234)).toBe(true);
  });

  it("feria sin matriz: no cubierto", () => {
    expect(extraCubierto({}, "Sector Tranque", 1)).toBe(false);
    expect(extraCubierto({ precios: [] }, "Sector Tranque", 1)).toBe(false);
  });

  it("la copia de functions/compartido exporta las mismas funciones", () => {
    expect(typeof compartido.preciosResueltosDeExtra).toBe("function");
    expect(typeof compartido.extraCubierto).toBe("function");
  });
});
```

Rojo comprobado el 26-nov (antes de implementar): integración 2 fallos / 13 verdes (`expected 'ok' to be 'puesto_existente'`, los dos de bloqueo); `agregarPuestoExtraIndex` 3 fallos / 1 verde (`opcionesAdmin`, comentario «vendedor en terreno», `editar_matriz`); `preciosResueltosDeExtra` 4 fallos (`preciosResueltosDeExtra is not a function`).

Verificación (los tres comandos, en este orden):
- `env -C app npx vitest run tests/unit/preciosResueltosDeExtra.test.js tests/unit/preciosBaseParaExtra.test.js && env -C app node functions/scripts/copiarCompartido.mjs --verificar` → 10 tests verdes y salida 0.
- `env -C app/functions npm run test:unit` → todo verde (incluye `agregarPuestoExtraIndex.test.js`, 4 tests).
- `env -C app node ../scripts/ci/relojDeMediodia.mjs 'npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore --project demo-venta-puestos "npm --prefix functions exec -- vitest run --root functions tests/integracion/adminAgregarPuestoExtra.test.js tests/integracion/adminGuardarSectores.test.js tests/integracion/bloqueoPuestos.test.js --no-file-parallelism"'` → 15 tests de `adminAgregarPuestoExtra` verdes, y `adminGuardarSectores` y `bloqueoPuestos` verdes (sin cambios respecto de la línea base).

Criterios de aceptación: los tres comandos salen con 0; `grep -n "VENTAS_EXIGIR_MFA" app/functions/src/index.js` ya no aparece en el bloque de la callable; `grep -n "editar_feria" app/functions/src/puestos/agregarPuestoExtra.js` vacío.

## Tarea 4 — Reglas: ningún cliente crea un extra; `creadoPor`/`motivo` inmutables; `avisos_admin`

Constructor: opus (reglas de seguridad y presupuesto de expresiones).

Archivos:
- `app/firestore.rules` (bloque `match /puestos_extra/{puestoId}` en `:1341-1354`; bloque nuevo `match /avisos_admin/{avisoId}` a continuación, dentro de `match /ferias/{feriaId}`)
- `app/tests/reglas/puestosExtraServidor.rules.test.js` (nuevo)
- `app/tests/reglas/permisosSuperadmin.rules.test.js`, `app/tests/reglas/firestore.rules.test.js`, `app/tests/reglas/endurecimiento.rules.test.js`, `app/tests/reglas/s1PorFeria.rules.test.js` (solo las líneas indicadas)

Cambios en `firestore.rules`:
- `puestos_extra`:
  - `allow create: if false;` con el comentario: lo crea solo `adminAgregarPuestoExtra` (Admin SDK) con precio, autor y motivo en una transacción; ni `devs` lo crea desde el navegador.
  - `allow update: if escrituraPuesto(feriaId, 'puestos_extra', puestoId) && !request.resource.data.diff(resource.data).affectedKeys().hasAny(['creadoPor', 'motivo']);` — el veto a `bloqueado` sigue dentro de `escrituraPuesto`; no anteponer nada más.
  - `allow delete` sin cambios (`devs`, no vendido/anulado/bloqueado).
  - No borrar `extraNuevoDisponible` ni tocar `escrituraPuesto`: la rama de `create` para `puestos_extra` queda inalcanzable pero inocua, y así no se mueven las expresiones de la venta.
- `avisos_admin` (texto del WIP):

```
      match /avisos_admin/{avisoId} {
        function gestionaAvisos() {
          return esRol(['devs'])
            || (esRol(['admin']) && permisoFeriaDelMunicipio() && mismoMunicipioVisible(feriaId));
        }
        allow read: if gestionaAvisos();
        allow update: if gestionaAvisos()
          && soloCambia(['leidoPor'])
          && request.resource.data.leidoPor == resource.data.get('leidoPor', []).concat([request.auth.uid]);
        allow create, delete: if false;
      }
```

Cambios en tests existentes (afirman que `devs` crea un extra desde el cliente, lo que deja de ser cierto):
- `permisosSuperadmin.rules.test.js:87-90`: el caso «3. devs lo crea» pasa a «3. ni devs lo crea desde el navegador: lo crea la función» con `await assertFails(crearExtra("dev")); expect(await e.leer(rutaExtra("tranque_6"))).toBeNull();`.
- `firestore.rules.test.js:175`: `assertSucceeds(setDoc(doc(db("dev"), "ferias/f1/puestos_extra", "molino_5"), extraNuevo))` → `assertFails(...)`; ajustar el comentario de `:169-170`.
- `endurecimiento.rules.test.js:79`: `assertSucceeds(setDoc(doc(db("dev"), …"molino_101"), extra101))` → `assertFails(...)`; ajustar el comentario de `:76`.
- `s1PorFeria.rules.test.js:138` (omitido en la versión 1 de este plan; lo detectó el constructor): `await assertSucceeds(setDoc(doc(dev, "ferias/f1/puestos_extra", "molino_1003"), disponible));` → `await assertFails(...)` con el mismo argumento; el título de `:120` termina en «; ni devs lo crea desde el navegador: lo crea la función» en vez de «; devs sí el disponible con la forma del mesón», y el comentario de `:134` dice que ni devs crea extras desde el cliente.

Test `app/tests/reglas/puestosExtraServidor.rules.test.js` (nuevo):

```js
// app/tests/reglas/puestosExtraServidor.rules.test.js
// Puesto extra siempre con precio, autor y motivo (plan puesto-extra-precio v2, Tarea 4):
//   - ningún cliente crea un `puestos_extra`: lo crea la función `adminAgregarPuestoExtra`;
//   - un extra con `creadoPor` y `motivo` se sigue vendiendo y liberando, y esas dos claves no se tocan;
//   - `ferias/{id}/avisos_admin`: lo lee quien edita la feria y solo se le agrega el propio uid a `leidoPor`.
import { beforeAll, beforeEach, afterAll, describe, it, expect } from "vitest";
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import {
  addDoc, arrayUnion, collection, deleteDoc, deleteField, doc, getDoc, getDocs, setDoc, updateDoc, writeBatch,
  serverTimestamp, Timestamp,
} from "firebase/firestore";
import { crearEntorno, sinJornadaPosible, FECHA } from "../helpers/cierre.js";

let e;
const EXTRA = "ferias/f1/puestos_extra/tranque_6";
const AVISO = "ferias/f1/avisos_admin/a1";
const CREADO_POR = { uid: "vend", nombre: "Nombre vend" };
const MOTIVO = "Puesto adicional pedido en terreno";
const extraDelServidor = (extra = {}) => ({
  numero: 6, sector: "Sector Tranque", estado: "disponible", createdAt: "2026-11-24T12:00:00.000Z", esExtra: true,
  creadoPor: CREADO_POR, motivo: MOTIVO, ...extra,
});
const aviso = (extra = {}) => ({
  tipo: "puesto_extra", puestoId: "tranque_6", sector: "Sector Tranque", numero: 6,
  precios: [{ residencia: null, precio: 3000 }], creadoPor: CREADO_POR, motivo: MOTIVO,
  en: Timestamp.fromDate(new Date("2026-11-24T12:00:00Z")), leidoPor: [], ...extra,
});
// La forma exacta que escribía `agregarNuevoPuesto` desde el navegador.
const extraDelCliente = (numero) => ({
  numero, sector: "Sector Tranque", estado: "disponible", createdAt: new Date().toISOString(), esExtra: true,
});

beforeAll(async () => { e = await crearEntorno("puestos-extra-servidor"); });
afterAll(async () => { await e?.env.cleanup(); });
beforeEach(async () => {
  await e.limpiar();
  await e.sembrar({
    "usuarios/adminFerias": {
      uid: "adminFerias", rol: "admin", nombre: "Nombre adminFerias", email: "adminFerias@prueba.invalid",
      activo: true, permisos: ["gestion_ferias"], feriasAsignadas: [],
    },
    [EXTRA]: extraDelServidor(),
    [AVISO]: aviso(),
  });
});

const VENTA_ID = "ventaExtraServidor";
// La venta del cliente: el puesto pasa a `vendido` (set con merge, como `updatePuesto`) y el cupo del día sube.
function vender(uid, puestoId = "tranque_6") {
  const d = e.db(uid);
  const lote = writeBatch(d);
  lote.set(doc(d, "ferias/f1/puestos_extra", puestoId), {
    numero: Number(puestoId.split("_").pop()), sector: "Sector Tranque", estado: "vendido",
    venta: { nombrePersona: "X", montoVenta: 3000, ventaId: VENTA_ID, cupoFecha: FECHA, vendedorUid: uid },
  }, { merge: true });
  lote.set(doc(d, "ferias/f1/cupos_diarios", FECHA), {
    vendidos: 1, actualizado: serverTimestamp(), puestoId, puestoExtra: true, puestos: { [`${puestoId}_${VENTA_ID}`]: true },
  });
  return lote.commit();
}

describe("puestos_extra: solo lo crea el servidor", () => {
  it("vendedor, admin y devs no pueden crear un puesto extra desde el cliente", async () => {
    for (const uid of ["vend", "admin", "adminFerias", "dev"]) {
      await assertFails(setDoc(doc(e.db(uid), "ferias/f1/puestos_extra", "tranque_7"), extraDelCliente(7)));
      await assertFails(setDoc(doc(e.db(uid), "ferias/f1/puestos_extra", "tranque_8"), {
        ...extraDelCliente(8), creadoPor: { uid, nombre: `Nombre ${uid}` }, motivo: MOTIVO,
      }));
    }
    expect(await e.leer("ferias/f1/puestos_extra/tranque_7")).toBeNull();
    expect(await e.leer("ferias/f1/puestos_extra/tranque_8")).toBeNull();
  });

  it("un set con merge sobre un extra que no existe (puesto fantasma) también se deniega", async () => {
    await assertFails(setDoc(doc(e.db("vend"), "ferias/f1/puestos_extra", "tranque_9"),
      { estado: "disponible", venta: null }, { merge: true }));
  });
});

describe("puestos_extra: un extra con autor y motivo sigue operando", () => {
  it.skipIf(sinJornadaPosible)("se vende por el camino del cliente y conserva `creadoPor` y `motivo`", async () => {
    await assertSucceeds(vender("vend"));
    const puesto = await e.leer(EXTRA);
    expect(puesto.estado).toBe("vendido");
    expect(puesto.creadoPor).toEqual(CREADO_POR);
    expect(puesto.motivo).toBe(MOTIVO);
  });

  it("se libera por el camino del cliente (set con merge, como `liberarPuesto`) y conserva `creadoPor` y `motivo`", async () => {
    await assertSucceeds(setDoc(doc(e.db("vend"), EXTRA), { estado: "disponible", venta: null }, { merge: true }));
    const puesto = await e.leer(EXTRA);
    expect(puesto).toMatchObject({ estado: "disponible", creadoPor: CREADO_POR, motivo: MOTIVO });
  });

  it("un extra anterior, sin `creadoPor` ni `motivo`, también se libera", async () => {
    await e.sembrar({ "ferias/f1/puestos_extra/tranque_7": extraDelCliente(7) });
    await assertSucceeds(setDoc(doc(e.db("vend"), "ferias/f1/puestos_extra", "tranque_7"),
      { estado: "disponible", venta: null }, { merge: true }));
  });

  it("nadie puede cambiar ni quitar `creadoPor` ni `motivo`", async () => {
    for (const uid of ["vend", "admin", "adminFerias", "dev"]) {
      const ref = doc(e.db(uid), EXTRA);
      await assertFails(updateDoc(ref, { motivo: "Otro motivo distinto" }));
      await assertFails(updateDoc(ref, { creadoPor: { uid, nombre: "Otra persona" } }));
      await assertFails(updateDoc(ref, { "creadoPor.nombre": "Otra persona" }));
      await assertFails(updateDoc(ref, { motivo: deleteField() }));
      await assertFails(updateDoc(ref, { creadoPor: deleteField() }));
      // Reescribir el documento entero (sin merge) las borraría.
      await assertFails(setDoc(ref, extraDelCliente(6)));
    }
    expect(await e.leer(EXTRA)).toMatchObject({ creadoPor: CREADO_POR, motivo: MOTIVO });
  });

  it("tampoco se le agregan a un extra que no las tenía", async () => {
    await e.sembrar({ "ferias/f1/puestos_extra/tranque_7": extraDelCliente(7) });
    const ref = doc(e.db("vend"), "ferias/f1/puestos_extra", "tranque_7");
    await assertFails(updateDoc(ref, { motivo: MOTIVO }));
    await assertFails(updateDoc(ref, { creadoPor: CREADO_POR }));
  });

  it.skipIf(sinJornadaPosible)("venderlo cambiando el motivo en la misma escritura se deniega", async () => {
    const d = e.db("vend");
    const lote = writeBatch(d);
    lote.set(doc(d, EXTRA), {
      numero: 6, sector: "Sector Tranque", estado: "vendido", motivo: "Motivo cambiado al vender",
      venta: { nombrePersona: "X", montoVenta: 3000, ventaId: VENTA_ID, cupoFecha: FECHA, vendedorUid: "vend" },
    }, { merge: true });
    lote.set(doc(d, "ferias/f1/cupos_diarios", FECHA), {
      vendidos: 1, actualizado: serverTimestamp(), puestoId: "tranque_6", puestoExtra: true, puestos: { [`tranque_6_${VENTA_ID}`]: true },
    });
    await assertFails(lote.commit());
  });
});

describe("avisos_admin: lectura", () => {
  it("devs lo lee", async () => {
    await assertSucceeds(getDoc(doc(e.db("dev"), AVISO)));
    await assertSucceeds(getDocs(collection(e.db("dev"), "ferias/f1/avisos_admin")));
  });

  it("un admin con `gestion_ferias` que opera la feria lo lee", async () => {
    await assertSucceeds(getDoc(doc(e.db("adminFerias"), AVISO)));
    await assertSucceeds(getDocs(collection(e.db("adminFerias"), "ferias/f1/avisos_admin")));
  });

  it("un vendedor no lo lee, aunque tenga la feria asignada", async () => {
    await assertFails(getDoc(doc(e.db("vend"), AVISO)));
    await assertFails(getDocs(collection(e.db("vend"), "ferias/f1/avisos_admin")));
  });

  it("un admin sin `gestion_ferias`, el alcalde y una visita sin sesión no lo leen", async () => {
    await assertFails(getDoc(doc(e.db("admin"), AVISO)));
    await assertFails(getDoc(doc(e.db("alcalde"), AVISO)));
    await assertFails(getDoc(doc(e.env.unauthenticatedContext().firestore(), AVISO)));
  });

  it("un admin con `gestion_ferias` de otro municipio no lo lee", async () => {
    await e.sembrar({
      "ferias/fg": { nombre: "Feria Graneros", activa: true, municipioId: "graneros" },
      "ferias/fg/avisos_admin/a1": aviso(),
      "usuarios/adminOtro": {
        uid: "adminOtro", rol: "admin", nombre: "Nombre adminOtro", email: "adminOtro@prueba.invalid",
        activo: true, permisos: ["gestion_ferias"], municipioId: "rancagua",
      },
      "usuarios/adminGraneros": {
        uid: "adminGraneros", rol: "admin", nombre: "Nombre adminGraneros", email: "adminGraneros@prueba.invalid",
        activo: true, permisos: ["gestion_ferias"], municipioId: "graneros",
      },
    });
    await assertFails(getDoc(doc(e.db("adminOtro"), "ferias/fg/avisos_admin/a1")));
    await assertSucceeds(getDoc(doc(e.db("adminGraneros"), "ferias/fg/avisos_admin/a1")));
  });
});

describe("avisos_admin: marcar como visto", () => {
  it("un admin agrega su propio uid a `leidoPor`", async () => {
    await assertSucceeds(updateDoc(doc(e.db("adminFerias"), AVISO), { leidoPor: arrayUnion("adminFerias") }));
    expect((await e.leer(AVISO)).leidoPor).toEqual(["adminFerias"]);
    // Un segundo lector se suma al final: el resultado es el anterior + [uid].
    await assertSucceeds(updateDoc(doc(e.db("dev"), AVISO), { leidoPor: arrayUnion("dev") }));
    expect((await e.leer(AVISO)).leidoPor).toEqual(["adminFerias", "dev"]);
  });

  it("no puede agregar el uid de otra persona", async () => {
    await assertFails(updateDoc(doc(e.db("adminFerias"), AVISO), { leidoPor: arrayUnion("dev") }));
    await assertFails(updateDoc(doc(e.db("adminFerias"), AVISO), { leidoPor: ["adminFerias", "dev"] }));
    await assertFails(updateDoc(doc(e.db("adminFerias"), AVISO), { leidoPor: ["dev", "adminFerias"] }));
  });

  it("no puede quitar a quien ya lo leyó", async () => {
    await e.sembrar({ [AVISO]: aviso({ leidoPor: ["dev"] }) });
    await assertFails(updateDoc(doc(e.db("adminFerias"), AVISO), { leidoPor: ["adminFerias"] }));
    await assertFails(updateDoc(doc(e.db("adminFerias"), AVISO), { leidoPor: [] }));
  });

  it("no puede cambiar otro campo, ni solo ni junto con `leidoPor`", async () => {
    const ref = doc(e.db("adminFerias"), AVISO);
    await assertFails(updateDoc(ref, { motivo: "Motivo reescrito" }));
    await assertFails(updateDoc(ref, { precios: [{ residencia: null, precio: 1 }] }));
    await assertFails(updateDoc(ref, { leidoPor: arrayUnion("adminFerias"), motivo: "Motivo reescrito" }));
    await assertFails(updateDoc(ref, { leidoPor: arrayUnion("adminFerias"), creadoPor: { uid: "x", nombre: "Otra" } }));
    expect(await e.leer(AVISO)).toMatchObject({ motivo: MOTIVO, leidoPor: [] });
  });

  it("no puede borrar el aviso (tampoco devs)", async () => {
    await assertFails(deleteDoc(doc(e.db("adminFerias"), AVISO)));
    await assertFails(deleteDoc(doc(e.db("dev"), AVISO)));
    expect(await e.leer(AVISO)).not.toBeNull();
  });

  it("un vendedor y un admin sin `gestion_ferias` no lo marcan", async () => {
    await assertFails(updateDoc(doc(e.db("vend"), AVISO), { leidoPor: arrayUnion("vend") }));
    await assertFails(updateDoc(doc(e.db("admin"), AVISO), { leidoPor: arrayUnion("admin") }));
  });
});

describe("avisos_admin: nadie crea un aviso desde el cliente", () => {
  it("ni el vendedor, ni el admin que edita la feria, ni devs", async () => {
    for (const uid of ["vend", "admin", "adminFerias", "dev"]) {
      await assertFails(setDoc(doc(e.db(uid), "ferias/f1/avisos_admin", `nuevo-${uid}`), aviso()));
      await assertFails(addDoc(collection(e.db(uid), "ferias/f1/avisos_admin"), aviso({ leidoPor: [uid] })));
    }
    let total = 0;
    await e.env.withSecurityRulesDisabled(async (ctx) => {
      total = (await getDocs(collection(ctx.firestore(), "ferias/f1/avisos_admin"))).size;
    });
    expect(total).toBe(1);
  });
});

describe("puestos_extra y el bloqueo administrativo", () => {
  it("ningún cliente (ni devs) marca un extra como `bloqueado`: eso es solo de las funciones", async () => {
    for (const uid of ["vend", "adminFerias", "dev"]) {
      await assertFails(setDoc(doc(e.db(uid), EXTRA), { estado: "bloqueado" }, { merge: true }));
      await assertFails(updateDoc(doc(e.db(uid), EXTRA), { estado: "bloqueado", bloqueado_admin: true }));
    }
    expect((await e.leer(EXTRA)).estado).toBe("disponible");
  });

  it("un extra que alguien dejó `bloqueado` (Admin SDK) no se vende, no se libera y no se borra desde el cliente", async () => {
    await e.sembrar({ [EXTRA]: extraDelServidor({ estado: "bloqueado", bloqueado_admin: true }) });
    await assertFails(setDoc(doc(e.db("vend"), EXTRA), { estado: "disponible", venta: null }, { merge: true }));
    await assertFails(deleteDoc(doc(e.db("dev"), EXTRA)));
    expect(await e.leer(EXTRA)).toMatchObject({ estado: "bloqueado", creadoPor: CREADO_POR, motivo: MOTIVO });
  });
});
```

Rojo comprobado el 26-nov contra las reglas actuales: 8 fallos / 14 verdes. Fallan los de creación (hoy `devs` crea), los de inmutabilidad de `creadoPor`/`motivo` y los de lectura/`leidoPor` de `avisos_admin` (hoy `false for 'get' @ L2110`). Los dos de bloqueo pasan ya y deben seguir pasando.

Verificación:
- `env -C app npm run test:reglas -- tests/reglas/puestosExtraServidor.rules.test.js tests/reglas/aceptacionS44.rules.test.js tests/reglas/bloqueoPuestos.rules.test.js tests/reglas/compradores.rules.test.js tests/reglas/compradoresSinCodigo.rules.test.js tests/reglas/cuposCodigos.rules.test.js tests/reglas/endurecimiento.rules.test.js tests/reglas/feriaInactiva.rules.test.js tests/reglas/firestore.rules.test.js tests/reglas/lecturasTenant.rules.test.js tests/reglas/pagoSinCodigo.rules.test.js tests/reglas/panelVentas.rules.test.js tests/reglas/permisosSuperadmin.rules.test.js tests/reglas/personasPorFeria.rules.test.js tests/reglas/presupuestoCodigo.rules.test.js tests/reglas/residualesS1S2.rules.test.js tests/reglas/reventaAnulado.rules.test.js tests/reglas/rf04Montos.rules.test.js tests/reglas/s1PorFeria.rules.test.js tests/reglas/sinCobroRespaldo.rules.test.js tests/reglas/sondaDiaServidor.rules.test.js tests/reglas/strixCierreS2.rules.test.js tests/reglas/strixRefuerzoS2.rules.test.js tests/reglas/ticketAutorizacion.rules.test.js tests/reglas/ticketVendedor.rules.test.js tests/reglas/ventaForma.rules.test.js tests/reglas/historial.rules.test.js tests/reglas/rf04Tarifas.rules.test.js`
  → 0 fallos. Son todos los archivos de reglas que tocan `puestos_extra` (salvo `mutacionesPresupuesto`), más `historial` y `rf04Tarifas`. Línea base medida el 26-nov: 25 archivos y 625 tests verdes en unos 4 minutos.
- Presupuesto de expresiones: `env -C app npm run test:reglas -- tests/reglas/mutacionesPresupuesto.rules.test.js` con `timeout 1500` → verde. Mide la holgura del lote de venta en `puestos_extra`, al que esta tarea le suma una condición. Si no termina en ese tiempo, anotarlo en `verificacion.txt` con la salida y no darlo por verde.

Criterios de aceptación: ningún `allow create` de `puestos_extra` distinto de `false`; los tres tests existentes cambiados solo en las líneas indicadas; la suite de arriba en verde.

## Tarea 5 — Panel: diálogo «Agregar puesto extra» con precio y motivo, y alta solo por la función

Constructor: sonnet (UI React acotada; la seguridad ya la dan las Tareas 3 y 4).

Archivos:
- `app/src/lib/funcionesCliente.js`: `export const agregarPuestoExtra = ({ feriaId, sector, motivo, precios, idempotencyKey = nuevaClaveIdempotencia() }) => llamarFuncion("adminAgregarPuestoExtra", { feriaId, sector, motivo, idempotencyKey, ...(Array.isArray(precios) && precios.length > 0 ? { precios } : {}) })`, más `MENSAJES_PUESTO_EXTRA` y `mensajeErrorPuestoExtra(error)` (texto del WIP, `rastreados.patch`). `sin_precio_base` dice «Pide a un administrador que lo configure.», igual que el servidor.
- `app/src/components/DialogoAgregarPuestoExtra.jsx` (nuevo). Props: `{ sector, numero, cubierto, preciosBase, puedeEditarPrecio, onConfirmar, onCancelar, enviando }`.
  - El título (`id` referenciado por `aria-labelledby`) es «Agregar puesto extra». Muestra el sector y el número.
  - Una fila por residencia de `preciosBase` con `<label>` = residencia, o «Precio» si es `null`, y un input con el monto (formato CLP con punto de miles). Si `puedeEditarPrecio`, se puede editar (entero entre 1 y 10.000.000); si no, el input lleva `readOnly` y el texto «Precio del último tramo del sector».
  - `cubierto`: sin inputs de precio y el texto «Este número ya tiene precio en la matriz.».
  - No cubierto y `preciosBase` vacío: sin permiso, el texto «Este sector no tiene un precio base. Pide a un administrador que lo configure.» y el botón deshabilitado; con permiso, una fila «Precio» vacía y editable.
  - `textarea` «Motivo» con `required`, de 5 a 200 caracteres. El botón «Agregar puesto» queda deshabilitado hasta que el motivo y los montos sean válidos, y mientras `enviando`.
  - `role="dialog"`, `aria-modal="true"`, foco atrapado, Esc cierra (`onCancelar`). Seguir el patrón de foco y teclado de `ConfirmModal.jsx`.
  - `onConfirmar({ motivo, precios })`: `precios` es `null` si `cubierto`; si no, las filas mostradas `[{ residencia, precio }]`.
- `app/src/components/GestionPuestos.jsx`:
  - `handleAgregarPuesto` (`:3550`): conserva el chequeo de `puede(perfil, "agregar_puesto")`. Quita la rama `rol === "admin"` con código de autorización (`:3559-3563`), muerta desde #152. Calcula `numero = ultimoNumero + 1` como hoy, `cubierto = extraCubierto(feria, selectedSector, numero)`, `preciosBase = preciosBaseParaExtra(feria?.precios, selectedSector, numero)` y `puedeEditarPrecio = puede(perfil, "editar_matriz")`, y abre el diálogo.
  - Al confirmar: `agregarPuestoExtra({ feriaId: currentFeriaId, sector: selectedSector, motivo, precios })`, con una sola clave de idempotencia por apertura del diálogo (reintentos del mismo diálogo, la misma clave). Si sale bien: cierra y muestra el snackbar «Puesto {numero} agregado al {sector}» con el `numero` que devuelve el servidor. Si falla: muestra `mensajeErrorPuestoExtra(error)` y deja el diálogo abierto.
  - `handleCodigoSuccess`: quitar la rama `accionPendiente.tipo === "agregar_puesto"` (`:3503-3515`).
  - Reemplazo masivo (`ejecutarEliminacionSeleccionados`, `:3695-3707`): una llamada por puesto, en secuencia, con `motivo: "Reemplazo de puestos eliminados"`. `precios` va `null` si el número está cubierto; si no, la base. Si la base está vacía, se corta con el mensaje de `sin_precio_base`.
  - Ningún camino escribe `registrarPuesto("puesto_agregado", …)`: lo escribe el servidor.
- `app/src/hooks/useFirestore.js`: quitar `agregarNuevoPuesto` (`:1203-1227`) y toda mención en los comentarios (`:3`, `:11`).
- `app/src/lib/plantillaFeria.js:95`: el comentario cita `agregarNuevoPuesto`; cambiarlo por «misma fórmula que el id que asigna `adminAgregarPuestoExtra`» (sin cambiar código).
- `app/tests/unit/historialPuestos.test.js`:
  - borrar el caso «agregar un puesto registra `puesto_agregado`…» (`:96-109`), que pasa a cubrirlo `agregarPuestoExtraPanel.test.js`;
  - en «la bitácora de puestos no lleva los datos del vecino» (`:137-147`), cambiar el clic de «Agregar nuevo puesto al Sector Molino» por el de «Eliminar último puesto extra del Sector Molino» y esperar `puesto_eliminado`;
  - quitar `agregar`/`agregarNuevoPuesto` del mock.
- Los demás unitarios que mockean `agregarNuevoPuesto` en `useFirestore.js` pueden quedarse como están: una clave de más en el mock no rompe. No tocarlos.

Tests (los tres nuevos):

`app/tests/unit/dialogoAgregarPuestoExtra.test.js`:

```js
// app/tests/unit/dialogoAgregarPuestoExtra.test.js — plan puesto-extra-precio v2, Tarea 5.
// El diálogo «Agregar puesto» muestra el precio que tendrá el puesto extra (el del último tramo del
// sector), solo deja cambiarlo a quien puede editar la matriz (`editar_matriz`) y exige el motivo.
import { describe, it, expect } from "vitest";
import * as React from "react";
import { renderToStaticMarkup } from "react-dom/server";
import DialogoAgregarPuestoExtra from "../../src/components/DialogoAgregarPuestoExtra.jsx";

globalThis.React = React;

const BASE = [
  { residencia: "Residentes La Compañía", precio: 37000 },
  { residencia: "Residentes Graneros", precio: 55000 },
  { residencia: "Público General", precio: 74000 },
];
const html = (props = {}) => renderToStaticMarkup(React.createElement(DialogoAgregarPuestoExtra, {
  sector: "Sector Tranque", numero: 234, cubierto: false, preciosBase: BASE, puedeEditarPrecio: false,
  onConfirmar: () => {}, onCancelar: () => {}, enviando: false, ...props,
}));
const inputs = (salida) => salida.match(/<input[^>]*>/g) ?? [];
const botonAgregar = (salida) => salida.match(/<button[^>]*>Agregar puesto<\/button>/)?.[0] ?? "";

describe("DialogoAgregarPuestoExtra", () => {
  it("muestra el sector, el número y una fila por residencia con su monto", () => {
    const salida = html();
    expect(salida).toContain("Sector Tranque");
    expect(salida).toContain("234");
    expect(inputs(salida)).toHaveLength(3);
    for (const residencia of BASE.map((b) => b.residencia)) expect(salida).toContain(residencia);
    for (const monto of ["37.000", "55.000", "74.000"]) expect(salida).toContain(monto);
  });

  it("sin residencia la fila se llama «Precio»", () => {
    const salida = html({ preciosBase: [{ residencia: null, precio: 3000 }] });
    expect(inputs(salida)).toHaveLength(1);
    expect(salida).toMatch(/<label[^>]*>Precio<\/label>/);
    expect(salida).toContain("3.000");
  });

  it("sin permiso para editar la feria los precios van de solo lectura; con permiso, no", () => {
    const sinPermiso = html({ puedeEditarPrecio: false });
    expect(inputs(sinPermiso)).toHaveLength(3);
    for (const input of inputs(sinPermiso)) expect(input).toMatch(/\sreadonly=""/);
    expect(sinPermiso).toContain("Precio del último tramo del sector");

    const conPermiso = html({ puedeEditarPrecio: true });
    expect(inputs(conPermiso)).toHaveLength(3);
    for (const input of inputs(conPermiso)) expect(input).not.toMatch(/readonly/);
  });

  it("si el número ya tiene precio lo dice y no pide precios", () => {
    const salida = html({ cubierto: true, preciosBase: [] });
    expect(salida).toContain("Este número ya tiene precio en la matriz.");
    expect(inputs(salida)).toHaveLength(0);
  });

  it("sin precio base y sin permiso avisa y no deja agregar", () => {
    const salida = html({ preciosBase: [], puedeEditarPrecio: false });
    expect(salida).toContain("Este sector no tiene un precio base. Pide a un administrador que lo configure.");
    expect(inputs(salida)).toHaveLength(0);
    expect(botonAgregar(salida)).toMatch(/\sdisabled=""/);
  });

  it("sin precio base y CON permiso: una fila «Precio» vacía y editable, y el botón deshabilitado", () => {
    const salida = html({ preciosBase: [], puedeEditarPrecio: true });
    expect(inputs(salida)).toHaveLength(1);
    expect(salida).toMatch(/<label[^>]*>Precio<\/label>/);
    expect(inputs(salida)[0]).not.toMatch(/readonly/);
    expect(salida).not.toContain("Pide a un administrador");
    expect(botonAgregar(salida)).toMatch(/\sdisabled=""/);
  });

  it("el botón «Agregar puesto» está deshabilitado con el motivo vacío", () => {
    const salida = html({ puedeEditarPrecio: true });
    expect(salida).toMatch(/<textarea[^>]*required=""/);
    expect(botonAgregar(salida)).not.toBe("");
    expect(botonAgregar(salida)).toMatch(/\sdisabled=""/);
  });

  it("es un diálogo modal con título", () => {
    const salida = html();
    expect(salida).toMatch(/role="dialog"/);
    expect(salida).toMatch(/aria-modal="true"/);
    const idTitulo = salida.match(/aria-labelledby="([^"]+)"/)?.[1];
    expect(idTitulo).toBeTruthy();
    expect(salida).toContain(`id="${idTitulo}"`);
  });
});
```

`app/tests/unit/agregarPuestoSoloServidor.test.js`:

```js
// app/tests/unit/agregarPuestoSoloServidor.test.js — plan puesto-extra-precio v2, Tarea 5.
// El puesto extra lo crea solo el servidor (`adminAgregarPuestoExtra`): el navegador ya no tiene el
// `setDoc` que lo creaba sin precio, el panel llama a la función y no escribe él la bitácora del alta.
import { describe, it, expect, vi } from "vitest";
import { readFileSync } from "node:fs";
import { resolve } from "node:path";
vi.mock("../../src/lib/firebase.js", () => ({ default: {}, db: {}, auth: { currentUser: null }, obtenerAppCheck: () => null }));

import { MENSAJES_PUESTO_EXTRA as MENSAJES_SERVIDOR } from "../../functions/src/puestos/agregarPuestoExtra.js";
import { MENSAJES_PUESTO_EXTRA, mensajeErrorPuestoExtra } from "../../src/lib/funcionesCliente.js";

const fuente = (ruta) => readFileSync(resolve(process.cwd(), ruta), "utf8");

describe("agregar un puesto extra pasa solo por el servidor", () => {
  it("useFirestore.js ya no contiene `agregarNuevoPuesto`", () => {
    expect(fuente("src/hooks/useFirestore.js")).not.toContain("agregarNuevoPuesto");
  });

  it("GestionPuestos.jsx usa `agregarPuestoExtra`, ya no `agregarNuevoPuesto`, ni escribe `puesto_agregado`", () => {
    const panel = fuente("src/components/GestionPuestos.jsx");
    expect(panel).toContain("agregarPuestoExtra");
    expect(panel).not.toContain("agregarNuevoPuesto");
    expect(panel).not.toMatch(/registrarPuesto\(\s*["']puesto_agregado["']/);
  });

  it("#152: el alta ya no pasa por el código de autorización del admin (solo Superadmin agrega)", () => {
    const panel = fuente("src/components/GestionPuestos.jsx");
    expect(panel).not.toMatch(/tipo:\s*["']agregar_puesto["']/);
    expect(panel).not.toMatch(/accionPendiente\.tipo === ["']agregar_puesto["']/);
  });

  it("el wrapper llama a la función `adminAgregarPuestoExtra` con clave de idempotencia", () => {
    const cliente = fuente("src/lib/funcionesCliente.js");
    expect(cliente).toMatch(/export (async )?function agregarPuestoExtra|export const agregarPuestoExtra/);
    expect(cliente).toContain('"adminAgregarPuestoExtra"');
    expect(cliente).toContain("nuevaClaveIdempotencia()");
  });

  it("hay un mensaje en español para cada código que puede devolver el servidor", () => {
    for (const codigo of Object.keys(MENSAJES_SERVIDOR).filter((c) => !["sin_app_check", "sin_mfa", "servicio"].includes(c))) {
      expect(MENSAJES_PUESTO_EXTRA[codigo], codigo).toEqual(expect.any(String));
    }
    expect(mensajeErrorPuestoExtra({ codigo: "sin_precio_base" })).toBe(MENSAJES_PUESTO_EXTRA.sin_precio_base);
    expect(mensajeErrorPuestoExtra({ details: { codigo: "puesto_existente" } })).toBe(MENSAJES_PUESTO_EXTRA.puesto_existente);
  });
});
```

`app/tests/unit/agregarPuestoExtraPanel.test.js` (jsdom, mismo andamiaje que `historialPuestos.test.js`):

```js
// @vitest-environment jsdom
// app/tests/unit/agregarPuestoExtraPanel.test.js — plan puesto-extra-precio v2, Tarea 5.
// Superadmin agrega un puesto extra desde el panel: se abre el diálogo con el precio heredado del último
// tramo, escribe el motivo y el panel llama a `adminAgregarPuestoExtra` (vía `agregarPuestoExtra`). El
// navegador no escribe `puesto_agregado` (lo escribe el servidor) y los errores se muestran en español.
import { describe, it, expect, vi, beforeEach, afterEach } from "vitest";
import * as React from "react";
import { render, cleanup, screen, waitFor, within } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

globalThis.React = React;

const m = vi.hoisted(() => ({
  registrar: vi.fn(async () => ({ success: true })),
  agregarExtra: vi.fn(async () => ({
    estado: "creado", puestoId: "molino_3", numero: 3, reglaCreada: true, tarifaVersion: 1, idempotentReplay: false,
  })),
}));

vi.mock("../../src/hooks/useAuth.js", () => ({
  useAuth: () => ({
    user: { uid: "u1", email: "devs@t.local" },
    nombre: "Devs Municipal",
    rol: "devs",
    puedeAutorizar: false,
  }),
}));

vi.mock("../../src/hooks/useFirestore.js", () => ({
  useCollaborativeSession: () => ({ activeSessions: [], updateMySession: vi.fn() }),
  usePuestos: () => ({
    puestos: [
      { id: "molino_1", numero: 1, sector: "Sector Molino", fila: 1, columna: 1, estado: "disponible" },
      { id: "molino_2", numero: 2, sector: "Sector Molino", fila: 1, columna: 2, estado: "disponible", esExtra: true },
    ],
    loading: false,
  }),
  useCupoDiario: () => ({ fecha: "2026-11-03", vendidos: 0, limite: 200 }),
  useReservas: () => ({}),
  useCompradores: () => ({}),
  leerComprador: async () => null,
  eliminarPuestoExtra: vi.fn(async () => ({ success: true })),
  updatePuesto: vi.fn(),
  registrarHistorial: (...a) => m.registrar(...a),
  liberarPuesto: vi.fn(async () => ({ success: true })),
  registrarVentasConCupo: vi.fn(),
  reservarPuestos: vi.fn(),
  liberarReservas: vi.fn(),
  modificarPuestoAutorizado: vi.fn(),
  anularPuestoAutorizado: vi.fn(),
}));

vi.mock("../../src/lib/firebase.js", () => ({ db: {}, auth: { currentUser: null } }));

// La feria: Molino con 1 puesto de grilla y precio para 1..2. El extra nuevo es el 3, sin precio en la matriz:
// hereda el del último tramo (3.000).
const FERIA = {
  nombre: "Feria sintética",
  sectores: [{ nombre: "Sector Molino", totalPuestos: 1 }],
  precios: [{ sector: "Sector Molino", desde: 1, hasta: 2, precio: 3000 }],
};
vi.mock("firebase/firestore", () => ({
  getDoc: async (ref) => ({ exists: () => true, id: "f1", data: () => (ref?.ruta === "ferias/f1" ? FERIA : {}) }),
  doc: (_db, ...partes) => ({ ruta: partes.join("/") }),
  setDoc: vi.fn(),
  updateDoc: vi.fn(),
  deleteDoc: vi.fn(),
  serverTimestamp: () => ({}),
}));

vi.mock("../../src/lib/funcionesCliente.js", async (importOriginal) => ({
  ...(await importOriginal()),
  agregarPuestoExtra: (...a) => m.agregarExtra(...a),
}));

const { default: GestionPuestos } = await import("../../src/components/GestionPuestos.jsx");
const { MENSAJES_PUESTO_EXTRA } = await import("../../src/lib/funcionesCliente.js");

const montar = async () => {
  const u = userEvent.setup();
  render(React.createElement(GestionPuestos, { feriaId: "f1" }));
  await screen.findByTitle(/Puesto 1 - Sector Molino - disponible/);
  return u;
};
const abrirDialogo = async (u) => {
  await u.click(screen.getByTitle("Agregar nuevo puesto al Sector Molino"));
  return screen.findByRole("dialog", { name: /Agregar puesto extra/ });
};
const MOTIVO = "Puesto pedido por la feria";

beforeEach(() => {
  m.registrar.mockClear();
  m.agregarExtra.mockClear();
});
afterEach(cleanup);

describe("agregar un puesto extra desde el panel (Superadmin)", () => {
  it("abre el diálogo con el sector, el número siguiente y el precio heredado", async () => {
    const u = await montar();
    const dialogo = await abrirDialogo(u);
    expect(within(dialogo).getAllByText(/Sector Molino/).length).toBeGreaterThan(0);
    expect(within(dialogo).getAllByText(/\b3\b/).length).toBeGreaterThan(0);
    expect(within(dialogo).getByLabelText("Precio").value).toMatch(/^3\.?000$/);
    expect(within(dialogo).getByRole("button", { name: "Agregar puesto" }).disabled).toBe(true);
  });

  it("con el motivo llama a la función con feria, sector, motivo y el precio del diálogo, y no escribe la bitácora", async () => {
    const u = await montar();
    const dialogo = await abrirDialogo(u);
    await u.type(within(dialogo).getByLabelText(/Motivo/), MOTIVO);
    await u.click(within(dialogo).getByRole("button", { name: "Agregar puesto" }));

    await waitFor(() => expect(m.agregarExtra).toHaveBeenCalledTimes(1));
    expect(m.agregarExtra.mock.calls[0][0]).toMatchObject({
      feriaId: "f1", sector: "Sector Molino", motivo: MOTIVO, precios: [{ residencia: null, precio: 3000 }],
    });
    expect(await screen.findByText(/Puesto 3 agregado al Sector Molino/)).toBeTruthy();
    await waitFor(() => expect(screen.queryByRole("dialog", { name: /Agregar puesto extra/ })).toBeNull());
    expect(m.registrar.mock.calls.map(([tipo]) => tipo)).not.toContain("puesto_agregado");
  });

  it("un rechazo del servidor se muestra con su mensaje en español", async () => {
    m.agregarExtra.mockRejectedValueOnce(Object.assign(new Error("x"), { codigo: "sin_precio_base" }));
    const u = await montar();
    const dialogo = await abrirDialogo(u);
    await u.type(within(dialogo).getByLabelText(/Motivo/), MOTIVO);
    await u.click(within(dialogo).getByRole("button", { name: "Agregar puesto" }));
    expect((await screen.findAllByText(MENSAJES_PUESTO_EXTRA.sin_precio_base)).length).toBeGreaterThan(0);
    expect(m.registrar.mock.calls.map(([tipo]) => tipo)).not.toContain("puesto_agregado");
  });

  it("Esc cierra el diálogo sin llamar a la función", async () => {
    const u = await montar();
    await abrirDialogo(u);
    await u.keyboard("{Escape}");
    await waitFor(() => expect(screen.queryByRole("dialog", { name: /Agregar puesto extra/ })).toBeNull());
    expect(m.agregarExtra).not.toHaveBeenCalled();
  });
});
```

Rojo comprobado el 26-nov: `dialogoAgregarPuestoExtra` no encuentra el módulo `DialogoAgregarPuestoExtra.jsx`. `agregarPuestoSoloServidor` da 5 fallos (`agregarNuevoPuesto` sigue, falta el wrapper). `agregarPuestoExtraPanel` monta el panel y falla en `Unable to find role="dialog" and name /Agregar puesto extra/` (4 fallos); con el código actual, la importación de `MENSAJES_PUESTO_EXTRA` desde el mock también falla, porque aún no existe.

Verificación:
- `env -C app npx vitest run tests/unit/dialogoAgregarPuestoExtra.test.js tests/unit/agregarPuestoSoloServidor.test.js tests/unit/agregarPuestoExtraPanel.test.js tests/unit/historialPuestos.test.js tests/unit/permisosManejadoresPuestos.test.js tests/unit/uiSoloSuperadmin.test.js` → todo verde (8 + 5 + 4 nuevos).
- `env -C app npm run test:unit` → todo verde.
- `env -C app npm run build` → salida 0.

Criterios de aceptación: `grep -rn "agregarNuevoPuesto" app/src` vacío; el panel no escribe `puesto_agregado`; capturas del diálogo en escritorio y móvil, claro y oscuro (chrome-devtools o playwright contra `npm run dev` con emuladores), adjuntas en `verificacion.txt` como rutas. Si no se pueden tomar, decirlo explícitamente.

## Tarea 6 — Extras sin precio en «Precios sin configurar» y avisos de alta para quien gestiona la feria

Constructor: sonnet.

Archivos:
- `app/src/lib/preciosBaseParaExtra.js` (+ copia compartida): `export function extrasSinPrecio(feria, extras)`. Toma solo los `esExtra === true` y devuelve `[{ sector, numero }]` de los que `!extraCubierto(feria, sector, numero)`, ordenados por sector (`localeCompare` `es-CL`) y número; con `extras` ausente devuelve `[]`.
- `app/src/components/AvisoPreciosFaltantes.jsx` (nuevo): se extrae el componente de `GestionFerias.jsx:469-501` sin cambiar su HTML actual. Props `{ feria, extras = [] }`.
  - Con extras sin precio agrega `<li>` «Puestos extra sin precio: Sector Tranque #234, Sector Tranque #235» (máximo 10, y «y N más»).
  - Se muestra también si solo faltan extras.
  - `GestionFerias.jsx` lo importa y lo usa como hoy (sin `extras`: esa pantalla no carga los extras de cada feria, y no se agregan lecturas).
- `GestionPuestos.jsx`: pinta `<AvisoPreciosFaltantes feria={feria} extras={puestos.filter((p) => p.esExtra)} />` arriba de la grilla, solo si `puede(perfil, "editar_feria")`.
- `app/src/components/AvisosAdminFeria.jsx` (nuevo, de presentación). Props `{ avisos, uid, puedeVer, onMarcarVisto }`.
  - Sin `puedeVer`, o sin avisos cuyo `leidoPor` no incluya `uid`, devuelve `null`.
  - Si no, un contenedor `role="status"` con una línea por aviso pendiente: «{creadoPor.nombre} agregó {sector} #{numero} — {montos en CLP separados por « / »} — {motivo} — {fecha y hora es-CL}», más un botón «Marcar como visto» que llama a `onMarcarVisto(aviso.id)`.
- `GestionPuestos.jsx`: con `puede(perfil, "editar_feria")`, suscribirse a `ferias/{currentFeriaId}/avisos_admin` (`orderBy("en", "desc")`, `limit(50)`) y pasar los avisos a `AvisosAdminFeria`, en el encabezado, junto a los avisos que ya muestra. «Marcar como visto» hace `updateDoc(doc(db, "ferias", currentFeriaId, "avisos_admin", id), { leidoPor: arrayUnion(uid) })` (la regla de la Tarea 4 exige justo eso). Sin permiso, no hay suscripción.

Tests (nuevos):

`app/tests/unit/extrasSinPrecio.test.js`:

```js
// app/tests/unit/extrasSinPrecio.test.js — plan puesto-extra-precio v2, Tarea 6.
// Los extras cuyo número la matriz no cubre (con el mismo cálculo que la venta en el servidor) aparecen en
// «Precios sin configurar»: es la red de seguridad para los 15 extras viejos que nacieron sin precio.
import { describe, it, expect } from "vitest";
import { extrasSinPrecio } from "../../src/lib/preciosBaseParaExtra.js";

const FERIA = {
  precios: [
    { sector: "Sector Tranque", desde: 1, hasta: 233, precio: 3000 },
    { sector: "Sector Molino", desde: 1, hasta: 1000, precio: 2000 },
  ],
};
const extra = (sector, numero) => ({ id: `${sector}_${numero}`, sector, numero, esExtra: true, estado: "disponible" });

describe("extrasSinPrecio", () => {
  it("devuelve los extras sin precio, ordenados por sector y número", () => {
    const extras = [extra("Sector Tranque", 235), extra("Sector Molino", 1001), extra("Sector Tranque", 234)];
    expect(extrasSinPrecio(FERIA, extras)).toEqual([
      { sector: "Sector Molino", numero: 1001 },
      { sector: "Sector Tranque", numero: 234 },
      { sector: "Sector Tranque", numero: 235 },
    ]);
  });

  it("con una regla 234-234 solo queda el 235", () => {
    const feria = { precios: [...FERIA.precios, { sector: "Sector Tranque", desde: 234, hasta: 234, precio: 3000 }] };
    expect(extrasSinPrecio(feria, [extra("Sector Tranque", 234), extra("Sector Tranque", 235)])).toEqual([
      { sector: "Sector Tranque", numero: 235 },
    ]);
  });

  it("ignora lo que no es un extra y acepta listas vacías o ausentes", () => {
    expect(extrasSinPrecio(FERIA, [{ sector: "Sector Tranque", numero: 999, esExtra: false }])).toEqual([]);
    expect(extrasSinPrecio(FERIA, [])).toEqual([]);
    expect(extrasSinPrecio(FERIA, undefined)).toEqual([]);
  });
});
```

`app/tests/unit/avisosAdminFeria.test.js`:

```js
// app/tests/unit/avisosAdminFeria.test.js — plan puesto-extra-precio v2, Tarea 6.
// Aviso informativo a quien gestiona la feria: un Superadmin agregó un puesto extra (quién, qué puesto,
// con qué precio, por qué y cuándo). Componente de presentación: los datos llegan por props.
import { describe, it, expect } from "vitest";
import * as React from "react";
import { renderToStaticMarkup } from "react-dom/server";
import AvisosAdminFeria from "../../src/components/AvisosAdminFeria.jsx";

globalThis.React = React;

const aviso = (id, extra = {}) => ({
  id, tipo: "puesto_extra", puestoId: "tranque_234", sector: "Sector Tranque", numero: 234,
  precios: [{ residencia: "Residentes Graneros", precio: 55000 }, { residencia: "Público General", precio: 74000 }],
  creadoPor: { uid: "dev", nombre: "Dev Uno" }, motivo: "Puesto pedido en terreno",
  en: new Date("2026-11-24T15:30:00Z"), leidoPor: [], ...extra,
});
const html = (props) => renderToStaticMarkup(React.createElement(AvisosAdminFeria, {
  uid: "adminFerias", puedeVer: true, onMarcarVisto: () => {}, ...props,
}));

describe("AvisosAdminFeria", () => {
  it("muestra solo los avisos que esa persona no ha visto, con autor, puesto, montos y motivo", () => {
    const salida = html({ avisos: [aviso("a1"), aviso("a2", { numero: 235, leidoPor: ["adminFerias"] })] });
    expect(salida).toMatch(/role="status"/);
    expect(salida).toContain("Dev Uno");
    expect(salida).toContain("Sector Tranque #234");
    expect(salida).not.toContain("#235");
    expect(salida).toContain("55.000");
    expect(salida).toContain("74.000");
    expect(salida).toContain("Puesto pedido en terreno");
    expect(salida.match(/>Marcar como visto</g)).toHaveLength(1);
  });

  it("sin permiso no renderiza nada", () => {
    expect(html({ puedeVer: false, avisos: [aviso("a1")] })).toBe("");
  });

  it("sin avisos pendientes no renderiza nada", () => {
    expect(html({ avisos: [] })).toBe("");
    expect(html({ avisos: [aviso("a1", { leidoPor: ["adminFerias"] })] })).toBe("");
  });
});
```

`app/tests/unit/avisoPreciosFaltantesExtras.test.js`:

```js
// app/tests/unit/avisoPreciosFaltantesExtras.test.js — plan puesto-extra-precio v2, Tarea 6.
// «Precios sin configurar» también nombra los puestos extra sin precio (máximo 10 y «y N más»), y aparece
// aunque solo falten extras.
import { describe, it, expect } from "vitest";
import * as React from "react";
import { renderToStaticMarkup } from "react-dom/server";
import AvisoPreciosFaltantes from "../../src/components/AvisoPreciosFaltantes.jsx";

globalThis.React = React;

const FERIA = { sectores: [{ nombre: "Sector Tranque", totalPuestos: 233 }], precios: [{ sector: "Sector Tranque", desde: 1, hasta: "final", precio: 3000 }] };
const extras = (n) => Array.from({ length: n }, (_, i) => ({ id: `tranque_${234 + i}`, sector: "Sector Tranque", numero: 234 + i, esExtra: true }));
const html = (props) => renderToStaticMarkup(React.createElement(AvisoPreciosFaltantes, { feria: FERIA, ...props }));

describe("AvisoPreciosFaltantes con puestos extra", () => {
  it("sin extras y con la matriz completa no renderiza nada (como antes)", () => {
    expect(html({})).toBe("");
    expect(html({ extras: [] })).toBe("");
  });

  it("aparece aunque solo falten extras y los nombra", () => {
    const feria = { ...FERIA, precios: [{ sector: "Sector Tranque", desde: 1, hasta: 233, precio: 3000 }] };
    const salida = html({ feria, extras: extras(2) });
    expect(salida).toContain("Precios sin configurar");
    expect(salida).toContain("Puestos extra sin precio: Sector Tranque #234, Sector Tranque #235");
  });

  it("muestra a lo más 10 y «y N más»", () => {
    const feria = { ...FERIA, precios: [{ sector: "Sector Tranque", desde: 1, hasta: 233, precio: 3000 }] };
    const salida = html({ feria, extras: extras(13) });
    expect(salida).toContain("Sector Tranque #243");
    expect(salida).not.toContain("Sector Tranque #244");
    expect(salida).toContain("y 3 más");
  });
});
```

Rojo comprobado el 26-nov: `extrasSinPrecio is not a function` (3 fallos); `AvisosAdminFeria.jsx` y `AvisoPreciosFaltantes.jsx` no existen.

Verificación:
- `env -C app npx vitest run tests/unit/extrasSinPrecio.test.js tests/unit/avisosAdminFeria.test.js tests/unit/avisoPreciosFaltantesExtras.test.js tests/unit/gestionFeriasAvisoIncompleta.test.js tests/unit/precioVenta.test.js && env -C app node functions/scripts/copiarCompartido.mjs --verificar` → verde y salida 0.
- `env -C app npm run test:unit` → todo verde.
- `env -C app npm run build` → 0.

## Tarea 7 — Tests preexistentes que contradicen las Tareas 5 y 6 (agregada por el arquitecto tras el bloqueo de la construcción)

Constructor: haiku. Solo se tocan estos cuatro archivos de test; el código de producción de las Tareas 5 y 6 no cambia.

1. `app/tests/unit/dialogoAgregarPuestoExtra.test.js:43`: React 19 serializa la prop como `readOnly=""`. La aserción pasa a
   `for (const input of inputs(sinPermiso)) expect(input).toMatch(/\sreadOnly=""/);`
   y las de `:48` y `:68` pasan a `.not.toMatch(/readonly/i)`. El componente sigue usando `readOnly={…}` (prop válida).
2. `app/tests/unit/gestionPuestosTicketVendedor.test.js:27-29`: desde #152 solo Superadmin agrega y lo crea la función, así que la rama del admin no existe:
   ```js
   it("agregar un puesto no pide código: solo Superadmin agrega (#152) y lo crea la función", () => {
     expect(cuerpo("handleAgregarPuesto")).not.toMatch(/if \(rol ===/);
   });
   ```
3. `app/tests/unit/uiSoloSuperadmin.test.js:165-166`: los avisos de alta y «Precios sin configurar» se muestran a quien gestiona la feria; agregar y quitar siguen con sus permisos. La primera aserción del caso pasa a:
   ```js
   it("GestionPuestos solo usa editar_feria para los avisos y solo muestra agregar o quitar puestos con su permiso", () => {
     expect(puestos.match(/puede\(perfil, "editar_feria"\)/g)).toHaveLength(1);
     expect(puestos).toContain('const gestionaFeria = puede(perfil, "editar_feria");');
     expect(puestos).not.toMatch(/gestionaFeria && \(\s*<button/);
   ```
   (las tres aserciones siguientes de `agregar_puesto`/`eliminar_puesto` quedan igual).
4. `app/tests/unit/preciosSinRespaldo.test.js:174-184`: la definición del aviso vive ahora en su archivo; los usos siguen en Gestión de Ferias:
   ```js
   describe("Gestión de Ferias: aviso visible", () => {
     const f = fuente("components/GestionFerias.jsx");
     const aviso = fuente("components/AvisoPreciosFaltantes.jsx");
     it("hay un aviso con la función de la librería, en la tarjeta y en el formulario", () => {
       expect(aviso).toMatch(/tramosSinPrecio\(/);
       expect(aviso).toMatch(/describirTramo\(/);
       expect(f).toContain("<AvisoPreciosFaltantes feria={feria}");
       expect(f).toContain("<AvisoPreciosFaltantes feria={formData}");
       expect(aviso).toContain("No se podrán vender hasta cargar su precio.");
       expect(aviso).toMatch(/const AvisoPreciosFaltantes[\s\S]{0,900}role="status"/);
     });
   });
   ```
   Si `AvisoPreciosFaltantes.jsx` usa `export function AvisoPreciosFaltantes` en vez de `const`, la última aserción se ajusta a `/(?:const|function) AvisoPreciosFaltantes[\s\S]{0,900}role="status"/`.

Verificación (todos en verde y luego la suite completa):
`env -C app npx vitest run tests/unit/dialogoAgregarPuestoExtra.test.js tests/unit/gestionPuestosTicketVendedor.test.js tests/unit/uiSoloSuperadmin.test.js tests/unit/preciosSinRespaldo.test.js`
y después `env -C app npm run test:unit` (0 fallos). No requiere rojo: son ajustes de tests a un comportamiento ya construido; registra con `verificar.sh puesto-extra-precio 7 '<comando>'`.
Commit: `git commit --only -- <los 4 archivos>` con mensaje «test(puestos-extra): los tests de #152 y del aviso siguen al alta por la función».

## Verificación final

- `env -C app npm run test:unit` → verde (línea base del 26-nov en `b2136a3a`: verde, ~12 min).
- `env -C app/functions npm run test:unit` → verde.
- `env -C app node functions/scripts/copiarCompartido.mjs --verificar` → 0.
- Funciones con emulador: `env -C app npm run test:funciones` → verde (suite completa de integración: venta de extras, sectores, bloqueo).
- Reglas: el comando de la Tarea 4 → verde.
- `env -C app npm run build` → 0.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` desde la raíz del worktree → sin hallazgos altos (salida distinta de 1); los medios se corrigen o se justifican en `verificacion.txt`.
- `git -C /home/cesar/ai-worktrees/vp-puestos-extra status --short` limpio salvo lo commiteado.

## Fuera de alcance

- Etiquetas, prefijo «A-» y `formatearNumeroPuesto`.
- Correo o Telegram a los admins: no hay canal (y Telegram/WhatsApp están descartados para MFA y avisos municipales).
- Migrar los 15 extras ya creados en producción sin `creadoPor`/`motivo`: se aceptan sin esos campos; la Tarea 6 los muestra si no tienen precio.
- Bloquear puestos extra (el bloqueo administrativo solo cubre la grilla) y cambiar `adminGuardarSectores`.
- Quitar la rama de código de autorización de admin para eliminar puestos (también muerta desde #152): otro carril.
- La rama `create` de `escrituraPuesto`/`extraNuevoDisponible` en las reglas (queda inalcanzable para `puestos_extra`; borrarla mueve el presupuesto de la venta).
- `GestionFerias` no carga extras para el aviso (evita N lecturas por feria).
- Despliegue, PR, push y CI: los hace la release.
- Etiquetas de Dashboard y el TDZ de `Dashboard.jsx` (ya arreglado en #158).

PLAN_LISTO
