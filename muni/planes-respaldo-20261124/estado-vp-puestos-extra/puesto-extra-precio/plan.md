# Plan: puesto extra siempre con precio, autor y motivo

Spec: `docs/superpowers/specs/2026-11-24-puesto-extra-con-precio-design.md` (leerlo primero).
Rama: `bugfix/claude-puestos-extra-precio-20261124`. Worktree: `/tmp/ai-worktrees/vp-puestos-extra`. El PR va a `develop`.

Reglas que valen para todas las tareas:
- Trabajar en `app/`. Unitarios con `npx vitest run <archivo>`. Reglas y funciones van contra los emuladores de test (puertos de `app/firebase.test.json`); seguir cómo lo hacen `npm run test:reglas` y `npm run test:funciones`, pero acotando a los archivos de la tarea.
- **Aislamiento:** otras sesiones pueden estar corriendo emuladores. Antes de lanzar los tuyos, comprueba que los puertos de test (8385/9380/5380) estén libres. Si están ocupados, usa una copia de `firebase.test.json` fuera del repo con puertos libres y las variables `*_EMULATOR_HOST` que correspondan. Nunca mates procesos ajenos.
- **Código compartido:** toda edición de `app/src/lib/*.js` que esté en `ENTRADAS` (`functions/scripts/copiarCompartido.mjs:12`) se vuelve a copiar con ese script, y se comprueba con `--verificar`.
- No tocar las etiquetas ni `formatearNumeroPuesto`.
- No cambiar `CHANGELOG.md` si existe.
- Commit por tarea con `git commit --only -- <rutas>`, en español y sin atribución a IA.

## Diagnóstico

- Alta en el cliente: `agregarNuevoPuesto` (`app/src/hooks/useFirestore.js:1182`) hace `setDoc` en `ferias/{id}/puestos_extra/{sector_N}` con exactamente `{numero, sector, estado, createdAt, esExtra}`.
  - Lo usan `handleAgregarPuesto`/`handleCodigoSuccess` (`app/src/components/GestionPuestos.jsx:3322,3369`) y el reemplazo masivo (`:3514-3524`).
  - Hoy no se valida la cobertura de precio.
- Las reglas solo admiten esas 5 claves al crear (`app/firestore.rules:468`, `extraNuevoDisponible`; `puestos_extra` en `:1308-1320`).
- La matriz está en `ferias/{id}.precios[]`. Cada regla tiene `{sector, desde, hasta, paridad, residencia, prioridad, precio}` (`app/src/lib/matrizOficialNov2026.js:71`), y las filas `final` se materializan al `totalPuestos` (`:65`). El resolver está en `app/src/lib/precioDinamicoFeria.js:266` y `validarReglasPrecios` en `:329-362`.
- Tarifa versionada en el servidor: el patrón está en `app/functions/src/sectores/guardarSectores.js:20-123`:
  - `tx.getAll(usuarios/{uid}, feria, operaciones_admin/{key})`;
  - `tx.create(tarifas/{v}, {version, antes, despues, por, en})`;
  - historial e idempotencia.
- Sesión del servidor: `verificarSesionAdmin` (`functions/src/equivalencias/nucleo.js:30-37`). Permisos: `autorizar(perfil, accion, {feria, feriaId})` (`compartido/permisos.js:160`), con `agregar_puesto` y `editar_feria` (`src/lib/permisos.js:71-96`). Errores: `ErrorAdmin` y `aHttpsErrorAdmin` (`:91`).
- Exportación: `functions/src/index.js:123-132` (`onCall` con App Check y `LLAMABLE_ADMIN`). Cliente: `llamarFuncion` (`src/lib/funcionesCliente.js:49`) y `nuevaClaveIdempotencia` (`:90`).
- Aviso «Precios sin configurar»: `AvisoPreciosFaltantes` (`GestionFerias.jsx:468-501`). Hoy solo escanea `1..totalPuestos` (`precioVenta.js:249,277`).
- No hay canal de avisos ni de correo hacia los admins.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: sigue el patrón de callable transaccional que el repo ya tiene en `adminGuardarSectores`. No aparece una variante nueva que lo justifique.

## Tarea 1 — `preciosBaseParaExtra` (lib pura, compartida)

Archivos:
- `app/src/lib/preciosBaseParaExtra.js`, agregado a `ENTRADAS` en `copiarCompartido.mjs` y copiado a `functions/compartido/`.

```js
/**
 * Precios del último tramo de un sector para el número dado.
 * @returns {Array<{residencia: string|null, precio: number}>}  [] si no hay base heredable.
 */
export function preciosBaseParaExtra(precios, sector, numero) {}
```

Comportamiento:
- Considera solo las reglas de `sector` con prioridad 0 (o sin prioridad) que aplican a la paridad del número. `"todos"`, sin paridad, o `"par"`/`"impar"` cuando coincide.
- De esas, toma las de mayor `desde`.
- Devuelve `{residencia: regla.residencia ?? null, precio}` en el orden original.
- Si alguna de las elegidas tiene `precio` que no es un entero positivo, devuelve `[]`.

Test `app/tests/unit/preciosBaseParaExtra.test.js` (escribirlo primero):

```js
import { describe, it, expect } from "vitest";
import { preciosBaseParaExtra } from "../../src/lib/preciosBaseParaExtra.js";

const R = ["Residentes La Compañía", "Residentes Graneros", "Público General"];
const fila = (sector, desde, hasta, paridad, montos, prioridad = 0) =>
  montos.map((precio, i) => ({ sector, desde, hasta, paridad, residencia: R[i], prioridad, precio }));
const PRECIOS = [
  ...fila("Sector Tranque", 1, 196, "todos", [20000, 30000, 40000]),
  ...fila("Sector Tranque", 197, 233, "todos", [37000, 55000, 74000]),
  ...fila("Sector Molino", 1, 568, "impar", [10000, 15000, 20000]),
  ...fila("Sector Molino", 569, 1000, "impar", [37000, 55000, 74000]),
  ...fila("Sector Molino", 2, 707, "par", [11000, 16000, 21000]),
  ...fila("Sector Molino", 708, 1000, "par", [38000, 56000, 75000]),
];
const esperado = (montos) => montos.map((precio, i) => ({ residencia: R[i], precio }));

describe("preciosBaseParaExtra", () => {
  it("Tranque 234 hereda el último tramo (37.000/55.000/74.000)", () => {
    expect(preciosBaseParaExtra(PRECIOS, "Sector Tranque", 234)).toEqual(esperado([37000, 55000, 74000]));
  });
  it("Molino respeta la paridad: 1001 hereda el impar y 1002 el par", () => {
    expect(preciosBaseParaExtra(PRECIOS, "Sector Molino", 1001)).toEqual(esperado([37000, 55000, 74000]));
    expect(preciosBaseParaExtra(PRECIOS, "Sector Molino", 1002)).toEqual(esperado([38000, 56000, 75000]));
  });
  it("un sector sin reglas no tiene base", () => {
    expect(preciosBaseParaExtra(PRECIOS, "Sector Ambulantes", 5)).toEqual([]);
  });
  it("si el último tramo tiene un precio nulo no hay base", () => {
    const p = [{ sector: "Sector Molino", desde: 1, hasta: 10, precio: 5000 }, { sector: "Sector Molino", desde: 11, hasta: 20, precio: null }];
    expect(preciosBaseParaExtra(p, "Sector Molino", 21)).toEqual([]);
  });
  it("reglas simples sin residencia ni paridad", () => {
    const p = [{ sector: "Sector Tranque", desde: 1, hasta: "final", precio: 3000 }];
    expect(preciosBaseParaExtra(p, "Sector Tranque", 6)).toEqual([{ residencia: null, precio: 3000 }]);
  });
  it("ignora las reglas de prioridad mayor al elegir el tramo base", () => {
    const p = [...PRECIOS, ...fila("Sector Tranque", 220, 225, "todos", [99999, 99999, 99999], 1)];
    expect(preciosBaseParaExtra(p, "Sector Tranque", 234)).toEqual(esperado([37000, 55000, 74000]));
  });
});
```

Verificación: `cd app && npx vitest run tests/unit/preciosBaseParaExtra.test.js && node functions/scripts/copiarCompartido.mjs --verificar`. Salida esperada: 6 tests en verde y la verificación sale con 0.

## Tarea 2 — Callable `adminAgregarPuestoExtra` (transacción con Admin SDK)

Archivos:
- `app/functions/src/puestos/agregarPuestoExtra.js`, con la fábrica `crearAdminAgregarPuestoExtra({db, FieldValue, HttpsError, log, opciones})`.
- `app/functions/src/index.js`: exportar `adminAgregarPuestoExtra` igual que las demás callables admin (App Check, región, CORS, `LLAMABLE_ADMIN` si aplica). Para MFA, usar el mismo interruptor que la venta en terreno, porque la usa el vendedor. Si el patrón del repo obliga a otro, documentarlo en el commit.

Contrato:
- Entrada: `{feriaId, sector, motivo, idempotencyKey, precios?: Array<{residencia: string|null, precio: number}>}`.
- Salida: `{estado: "creado", puestoId, numero, reglaCreada: boolean, tarifaVersion: number|null, idempotentReplay: boolean}`.
- Errores: `HttpsError` con `details.codigo`, como `aHttpsErrorAdmin`.
  - `sin_permiso` (sin `agregar_puesto`);
  - `sector_inexistente`;
  - `motivo_invalido` (el motivo sin espacios queda fuera de 5..200);
  - `sin_precio_base` (sin cobertura y sin base heredable);
  - `sin_permiso_precio` (precios distintos de la base sin `editar_feria`);
  - `precio_invalido` (no es entero entre 1 y 10.000.000, o las residencias no calzan con la base);
  - `ya_tiene_precio` (vienen precios y el número ya está cubierto);
  - `puesto_existente`.

Pasos dentro de una sola `db.runTransaction`, con todas las lecturas antes de las escrituras:
1. Sesión: auth, App Check y MFA según `opciones()`, igual que `verificarSesionAdmin`.
2. Lecturas: `usuarios/{uid}`, `ferias/{feriaId}`, `ferias/{feriaId}/operaciones_admin/{idempotencyKey}` y los `puestos_extra` del sector. Si la operación ya existe, devolver su resultado guardado con `idempotentReplay: true`.
3. Autorización `agregar_puesto`. Validar el sector y el motivo.
4. `numero = max(totalPuestos del sector, mayor numero de sus extras) + 1`. `puestoId` sigue la regla actual de `agregarNuevoPuesto`: nombre del sector en minúsculas, espacios a `_`, sin `sector_`, y `_N`.
5. Cobertura: el número está cubierto si la resolución de precio que usa la venta en el servidor (`preciosDeVenta`/`resultadoPrecioDinamicoFeria`) da un monto para todas las residencias de la matriz del sector.
   - **Cubierto:** si vinieron `precios`, `ya_tiene_precio`. Si no, se sigue sin regla nueva.
   - **No cubierto:**
     - `base = preciosBaseParaExtra(...)` y `aplicar = data.precios ?? base`;
     - si `aplicar` está vacío, `sin_precio_base`;
     - si `data.precios` difiere de `base` (por residencia y monto), exigir `editar_feria`, o si no `sin_permiso_precio`;
     - las residencias de `data.precios` deben ser exactamente las de `base`; con `base` vacía, se permiten reglas sin residencia;
     - se crean las reglas `{sector, desde: numero, hasta: numero, paridad: "todos", ...(residencia ? {residencia} : {}), prioridad: 0, precio}`, se agregan a `feria.precios` y se exige `validarReglasPrecios` en verde;
     - `tarifaVersion = (feria.tarifaVersion ?? 0) + 1`, con `tx.update(feria, {precios, tarifaVersion})` y `tx.create(tarifas/{v}, {version, antes: {precios, preciosRubros}, despues: {precios, preciosRubros}, por: uid, en: serverTimestamp()})`.
6. `tx.create(puestos_extra/{puestoId}, {numero, sector, estado: "disponible", createdAt: ISO, esExtra: true, creadoPor: {uid, nombre: perfil.nombre ?? ""}, motivo})`.
7. `historial`: `{tipo: "puesto_agregado", descripcion, usuarioEmail, usuarioNombre, usuarioUid, timestamp: serverTimestamp(), detalles: {feriaId, feriaNombre, sector, puestoNumero, motivo, reglaCreada, tarifaVersion}}`.
8. `ferias/{feriaId}/avisos_admin/{auto}`: `{tipo: "puesto_extra", puestoId, sector, numero, precios: aplicados, creadoPor, motivo, en: serverTimestamp(), leidoPor: []}`. Con cobertura existente, `precios` son los montos que resuelve la matriz.
9. Se guarda el resultado en `operaciones_admin/{idempotencyKey}`.

Test `app/functions/tests/integracion/adminAgregarPuestoExtra.test.js` (escribirlo primero, completo):

```js
import { describe, it, expect, beforeEach } from "vitest";
import { FieldValue } from "firebase-admin/firestore";
import { HttpsError } from "firebase-functions/v2/https";
import { db, sembrarBase, leer, peticion, crearManejador, solicitud, codigoDe, FERIA, FERIA_BASE } from "./entorno.js";
import { crearAdminAgregarPuestoExtra } from "../../src/puestos/agregarPuestoExtra.js";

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

beforeEach(async () => {
  await sembrarBase({ feria: { precios: [...FERIA_BASE.precios, ...TRANQUE] } });
});

describe("adminAgregarPuestoExtra", () => {
  it("sin regla base en el sector rechaza y no crea nada", async () => {
    await sembrarBase({ feria: { precios: FERIA_BASE.precios } });
    expect(await codigoDe(llamar("vend", sol()))).toBe("sin_precio_base");
    expect(await extras()).toEqual([]);
    expect((await leer(`ferias/${FERIA}`)).tarifaVersion).toBeUndefined();
  });

  it("con el precio heredado crea el puesto, la regla y la versión de tarifa en una transacción", async () => {
    const r = await llamar("vend", sol());
    expect(r).toEqual({ estado: "creado", puestoId: "tranque_6", numero: 6, reglaCreada: true, tarifaVersion: 1, idempotentReplay: false });
    expect(await leer(`ferias/${FERIA}/puestos_extra/tranque_6`)).toMatchObject({
      numero: 6, sector: "Sector Tranque", estado: "disponible", esExtra: true,
      creadoPor: { uid: "vend", nombre: "Vendedora Uno" }, motivo: MOTIVO,
    });
    const feria = await leer(`ferias/${FERIA}`);
    expect(feria.tarifaVersion).toBe(1);
    expect(feria.precios).toContainEqual({ sector: "Sector Tranque", desde: 6, hasta: 6, paridad: "todos", prioridad: 0, precio: 3000 });
    const tarifa = await leer(`ferias/${FERIA}/tarifas/1`);
    expect(tarifa).toMatchObject({ version: 1, por: "vend" });
    expect(tarifa.despues.precios).toEqual(feria.precios);
    expect(tarifa.antes.precios).toEqual([...FERIA_BASE.precios, ...TRANQUE]);
  });

  it("el puesto creado se puede vender en el servidor", async () => {
    await llamar("vend", sol());
    const venta = crearManejador()(peticion({ uid: "vend", data: solicitud({ puestos: [{ id: "tranque_6", esExtra: true }], clave: "clave-0000000000000099" }) }));
    expect(await codigoDe(venta)).toBe("ok");
  });

  it("un vendedor no puede cambiar el precio heredado", async () => {
    expect(await codigoDe(llamar("vend", sol({ precios: [{ residencia: null, precio: 1000 }] })))).toBe("sin_permiso_precio");
    expect(await extras()).toEqual([]);
  });

  it("quien puede editar la feria fija otro precio", async () => {
    const r = await llamar("dev", sol({ precios: [{ residencia: null, precio: 4500 }] }));
    expect(r.reglaCreada).toBe(true);
    expect((await leer(`ferias/${FERIA}`)).precios).toContainEqual({ sector: "Sector Tranque", desde: 6, hasta: 6, paridad: "todos", prioridad: 0, precio: 4500 });
  });

  it("el motivo es obligatorio", async () => {
    expect(await codigoDe(llamar("vend", sol({ motivo: "   " })))).toBe("motivo_invalido");
  });

  it("sin permiso de agregar puestos se rechaza", async () => {
    expect(await codigoDe(llamar("adminSinVentas", sol()))).toBe("sin_permiso");
  });

  it("si el número ya está cubierto no crea regla ni versión", async () => {
    await sembrarBase({ feria: { precios: [...FERIA_BASE.precios, { sector: "Sector Tranque", desde: 1, hasta: "final", precio: 3000 }] } });
    const r = await llamar("vend", sol());
    expect(r).toMatchObject({ puestoId: "tranque_6", reglaCreada: false, tarifaVersion: null });
    expect((await leer(`ferias/${FERIA}`)).tarifaVersion).toBeUndefined();
  });

  it("si el número ya está cubierto no se aceptan precios", async () => {
    await sembrarBase({ feria: { precios: [...FERIA_BASE.precios, { sector: "Sector Tranque", desde: 1, hasta: "final", precio: 3000 }] } });
    expect(await codigoDe(llamar("dev", sol({ precios: [{ residencia: null, precio: 3000 }] })))).toBe("ya_tiene_precio");
  });

  it("es idempotente: la misma clave no crea dos puestos", async () => {
    const datos = sol();
    await llamar("vend", datos);
    const r2 = await llamar("vend", datos);
    expect(r2.idempotentReplay).toBe(true);
    expect(await extras()).toHaveLength(1);
  });

  it("los extras siguientes son consecutivos", async () => {
    await llamar("vend", sol());
    const r = await llamar("vend", sol());
    expect(r).toMatchObject({ puestoId: "tranque_7", numero: 7, tarifaVersion: 2 });
  });

  it("deja historial con autor y motivo, y un aviso informativo para los admins", async () => {
    await llamar("vend", sol());
    const h = (await historial()).filter((x) => x.tipo === "puesto_agregado");
    expect(h).toHaveLength(1);
    expect(h[0]).toMatchObject({ usuarioUid: "vend", detalles: { feriaId: FERIA, sector: "Sector Tranque", puestoNumero: 6, motivo: MOTIVO, reglaCreada: true, tarifaVersion: 1 } });
    const a = await avisos();
    expect(a).toHaveLength(1);
    expect(a[0]).toMatchObject({
      tipo: "puesto_extra", puestoId: "tranque_6", sector: "Sector Tranque", numero: 6,
      precios: [{ residencia: null, precio: 3000 }], creadoPor: { uid: "vend", nombre: "Vendedora Uno" }, motivo: MOTIVO, leidoPor: [],
    });
  });

  it("con residencias crea una regla por residencia con los montos del último tramo", async () => {
    const R = ["Residentes La Compañía", "Residentes Graneros", "Público General"];
    await sembrarBase({ feria: { precios: [...FERIA_BASE.precios, ...R.map((residencia, i) => ({ sector: "Sector Tranque", desde: 1, hasta: 5, paridad: "todos", residencia, prioridad: 0, precio: [37000, 55000, 74000][i] }))] } });
    await llamar("vend", sol());
    const nuevas = (await leer(`ferias/${FERIA}`)).precios.filter((p) => p.sector === "Sector Tranque" && p.desde === 6);
    expect(nuevas).toEqual(R.map((residencia, i) => ({ sector: "Sector Tranque", desde: 6, hasta: 6, paridad: "todos", residencia, prioridad: 0, precio: [37000, 55000, 74000][i] })));
  });

  it("sin segundo factor o sin App Check se rechaza", async () => {
    await expect(manejador()(peticion({ uid: "vend", mfa: false, data: sol() }))).rejects.toBeTruthy();
    await expect(manejador()(peticion({ uid: "vend", app: false, data: sol() }))).rejects.toBeTruthy();
    expect(await extras()).toEqual([]);
  });
});
```

Notas para el constructor:
- Si `FERIA_BASE` no se exporta desde `entorno.js`, exportarla. Ya es `export const`.
- Si la venta del extra exige datos de jornada o agenda que el fixture no trae, ajustar **solo** el fixture de esta prueba (`solicitud`/`sembrarBase`), nunca la aserción `"ok"`.
- Si el nombre de algún usuario del fixture difiere, usar el real.

Verificación: correr este archivo con el emulador de funciones (auth+firestore), igual que `npm run test:funciones` pero acotado. Salida esperada: 14 tests en verde.

## Tarea 3 — Reglas de Firestore

Archivos: `app/firestore.rules` y el test nuevo `app/tests/reglas/puestosExtraServidor.rules.test.js`, que sigue el patrón de los `*.rules.test.js` existentes.

Cambios:
- `puestos_extra`: **ningún cliente puede crear** (`allow create: if false`). Las actualizaciones existentes (vender, liberar o anular por los caminos actuales) tienen que seguir funcionando con extras que traen `creadoPor` y `motivo`: esas dos claves se conservan y no se pueden modificar.
- `ferias/{id}/avisos_admin/{aviso}`:
  - lectura: devs, o quien pueda `editar_feria` y opere la feria (reusar los helpers de reglas que ya usa la matriz);
  - `update`: solo cuando la única clave que cambia es `leidoPor` y el cambio agrega `request.auth.uid` (`leidoPor` resultante == anterior + [uid]);
  - `create` y `delete`: `false`.

Casos de test (todos obligatorios):
1. vendedor, admin y devs no pueden crear un `puestos_extra` desde el cliente;
2. un extra con `creadoPor` y `motivo` se puede vender o liberar por el camino actual del cliente, si existe ese camino en reglas;
3. nadie puede cambiar `creadoPor` ni `motivo` de un extra;
4. devs lee `avisos_admin`; un admin con `gestion_ferias` que opera la feria lo lee; un vendedor no;
5. un admin agrega su propio uid a `leidoPor`; no puede agregar otro uid, ni cambiar otro campo, ni borrar el aviso;
6. nadie crea un aviso desde el cliente.

Verificación: correr con el emulador el archivo nuevo y los tests de reglas existentes que tocan `puestos_extra` y `historial` (`grep -l "puestos_extra" app/tests/reglas/*.test.js`). Todo en verde.

## Tarea 4 — Diálogo «Agregar puesto» con precio, motivo y callable

Archivos:
- `app/src/lib/funcionesCliente.js`: wrapper `agregarPuestoExtra({feriaId, sector, motivo, precios})`, que llama a `llamarFuncion("adminAgregarPuestoExtra", {..., idempotencyKey: nuevaClaveIdempotencia()})`.
- `app/src/components/DialogoAgregarPuestoExtra.jsx`: props `{sector, numero, cubierto, preciosBase, puedeEditarPrecio, onConfirmar, onCancelar, enviando}`.
  - Muestra el sector y el número, además de una fila por residencia (o «Precio» si `residencia` es `null`) con el monto en CLP.
  - Los inputs son editables solo si `puedeEditarPrecio`; si no, quedan `readOnly` con el texto «Precio del último tramo del sector».
  - Si `cubierto`, no hay inputs de precio y aparece el texto «Este número ya tiene precio en la matriz.».
  - Si no está cubierto y `preciosBase` está vacío sin `puedeEditarPrecio`, se muestra «Este sector no tiene un precio base. Pide a un administrador que lo configure.» y el botón queda deshabilitado.
  - `textarea` «Motivo» obligatorio (5 a 200). El botón «Agregar puesto» queda deshabilitado hasta que el motivo sea válido.
  - Accesible: `role="dialog"`, `aria-modal`, `aria-labelledby`, cierre con Esc y foco atrapado, siguiendo el patrón del modal que ya usa el repo.
- `GestionPuestos.jsx`:
  - `handleAgregarPuesto` y `handleCodigoSuccess` abren el diálogo (el flujo de código de autorización se mantiene **antes** del diálogo) con `numero` calculado igual que hoy, `cubierto` según la matriz con la misma resolución del panel, `preciosBase = preciosBaseParaExtra(...)` y `puedeEditarPrecio = puede(perfil, "editar_feria")`.
  - Al confirmar se llama al wrapper y se muestran los errores por `codigo` con mensajes en español.
  - El reemplazo masivo (`:3514-3524`) llama al wrapper una vez por puesto, en secuencia, con `motivo: "Reemplazo de puestos eliminados"` y los precios base.
  - Se quita `agregarNuevoPuesto` de `useFirestore.js` y de todos sus usos.
  - El historial `puesto_agregado` del cliente para estos caminos se elimina: lo escribe el servidor.

Test `app/tests/unit/dialogoAgregarPuestoExtra.test.js` (render con `react-dom/server`, como los demás unitarios). Casos:
1. muestra «Sector Tranque» y «234», y tres filas con 37.000, 55.000 y 74.000;
2. con `puedeEditarPrecio=false` los inputs llevan `readonly`; con `true`, no;
3. con `cubierto=true` aparece «Este número ya tiene precio en la matriz.» y no hay inputs de precio;
4. sin base y sin permiso aparece el texto de falta de precio base y el botón queda `disabled`;
5. el botón queda `disabled` con motivo vacío;
6. tiene `role="dialog"` y `aria-modal="true"`.

Además, en `app/tests/unit/agregarPuestoSoloServidor.test.js`, leyendo las fuentes:
- `useFirestore.js` ya no contiene `agregarNuevoPuesto`;
- `GestionPuestos.jsx` usa `agregarPuestoExtra`.

Verificación: `cd app && npx vitest run tests/unit/dialogoAgregarPuestoExtra.test.js tests/unit/agregarPuestoSoloServidor.test.js` en verde, más los unitarios existentes que importan `GestionPuestos` (`grep -l GestionPuestos app/tests/unit/*.test.js`) en verde.

## Tarea 5 — Avisos a admins en el panel y extras sin precio en «Precios sin configurar»

Archivos:
- `app/src/lib/precioVenta.js`: `extrasSinPrecio(feria, extras)` devuelve la lista ordenada de `{sector, numero}` de los extras cuyo precio no resuelve, con la misma resolución del panel. Va al compartido si el archivo ya está en `ENTRADAS`.
- `AvisoPreciosFaltantes` (`GestionFerias.jsx:468-501`):
  - con extras sin precio, agrega una línea «Puestos extra sin precio: Sector Tranque #234, Sector Molino #1001…» (máximo 10 y «y N más»);
  - el aviso también aparece si solo faltan extras;
  - `GestionPuestos.jsx` muestra el mismo aviso arriba de la grilla del sector cuando hay extras sin precio.
- `app/src/components/AvisosAdminFeria.jsx`:
  - para quien tenga `puede(perfil, "editar_feria")`, lista los avisos `avisos_admin` de la feria activa (últimos 50 por `en` desc) **que no incluyan su uid en `leidoPor`**;
  - el formato es «{creadoPor.nombre} agregó {sector} #{numero} — {montos} — {motivo} — {fecha y hora}», con el botón «Marcar como visto» (`updateDoc` con `arrayUnion(uid)` en `leidoPor`);
  - `role="status"` y estado vacío sin render;
  - va en el encabezado de `GestionPuestos` o del panel de la feria, donde ya se ubican los avisos.

Tests:
- `app/tests/unit/extrasSinPrecio.test.js`:
  - una feria con Tranque 1-233 y extras 234 y 235 devuelve los dos en orden;
  - con una regla 234-234 devuelve solo el 235;
  - sin extras devuelve `[]`.
- `app/tests/unit/avisosAdminFeria.test.js` (render server):
  - con dos avisos y uno ya leído por el uid, muestra uno con nombre, sector y número, monto y motivo, y el botón «Marcar como visto»;
  - sin permiso `editar_feria` no renderiza nada.
- `app/tests/unit/avisoPreciosFaltantesExtras.test.js`: renderiza la línea de extras sin precio con el «y N más».

Verificación: `cd app && npx vitest run tests/unit/extrasSinPrecio.test.js tests/unit/avisosAdminFeria.test.js tests/unit/avisoPreciosFaltantesExtras.test.js` en verde, además de los unitarios existentes de `GestionFerias` y `precioVenta`.

## Verificación final

- `cd app && npm run test:unit` → verde. Es solo unitario, rápido y sin emuladores.
- Funciones: con el emulador, `adminAgregarPuestoExtra.test.js` y `adminGuardarSectores.test.js` en verde, más los tests de venta que tocan extras.
- Reglas: con el emulador, el archivo nuevo y los existentes que tocan `puestos_extra`, `historial` y `tarifas` en verde.
- `node functions/scripts/copiarCompartido.mjs --verificar` → 0.
- `cd app && npm run build` → 0.
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin altos ni medios.

## Fuera de alcance

- Etiquetas y prefijo «A-».
- Correo a los admins, porque no hay canal.
- Migrar los 15 extras ya creados en producción: ya tienen reglas cargadas a mano y no tienen `creadoPor`/`motivo`. Se aceptan sin esos campos.
- Despliegue, que lo hace la release con `workflow_dispatch`.
- Etiquetas de Dashboard y el posible error de TDZ en `Dashboard.jsx:286-314`, que se anota para otro carril.

PLAN_LISTO
