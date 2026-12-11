# Plan — sesion-callables: la revocación de sesión también deja fuera a las callables

Rama `bugfix/claude-sesion-callables-20261127` (base `develop` 83a742a5). Worktree `/home/cesar/ai-worktrees/vp-sesion-callables`.
Zona sensible (autenticación / sesión): la aprobación del revisor queda provisional hasta `confirmar`.

Todas las rutas son relativas a la raíz del repo. Un hook bloquea `cd … &&`: usar `env -C`, `git -C` o rutas absolutas.

## Diagnóstico

**Qué pasa.** `usuarios/{uid}.sesion_valida_desde` (segundos) es la marca de revocación de sesión: la escriben
`sesionPropia` (`cerrar` / `sincronizar` tras un cambio de contraseña) y `adminGuardarUsuario` al desactivar. Solo la
comparan las reglas de Firestore:

- `app/firestore.rules:57-59` — `function sesionVigente(d) { return d.get('sesion_valida_desde', 0) <= request.auth.token.get('auth_time', 0); }`
- `app/firestore.rules:60` — `activo()` la exige; también `:158`, `:169`, `:214`, `:222`.

Ninguna callable la mira. `onCall` verifica la firma del ID token, no su revocación, así que un ID token emitido antes de
la revocación (dura hasta 1 hora) sigue autorizando en el servidor todo lo que el Admin SDK escribe o lee sin reglas:

| Lugar | Qué hace hoy |
|---|---|
| `app/functions/src/venta/nucleo.js:152-162` (`verificarSesion`) | uid, App Check y MFA; no mira `auth_time` |
| `app/functions/src/venta/nucleo.js:168-171` (`verificarPerfil`) | `autorizar(perfil, "vender", …)`; no mira la marca |
| `app/functions/src/usuarios/nucleo.js:113-126` (`verificarSesionAdmin`) | igual |
| `app/functions/src/reportes/nucleo.js:57-69` (`verificarSesion`) | igual |
| `app/functions/compartido/permisos.js:166-177` (`autorizar`) | activo, rol, permiso y feria; nada de sesión |
| Ídem en `bitacora/nucleo.js:112`, `equivalencias/nucleo.js:30`, `sectores/nucleo.js:59`, `plantillas/nucleo.js:85`, `bloqueo/nucleo.js:51` | igual |

**Reproducción (ejecutada el 2026-11-27 en el worktree; el defecto se reproduce):**

```bash
env -C app/functions node --input-type=module -e '
import * as V from "./src/venta/nucleo.js"; import * as U from "./src/usuarios/nucleo.js"; import * as R from "./src/reportes/nucleo.js"; import { autorizar } from "./compartido/permisos.js";
const token={auth_time:1000,firebase:{sign_in_second_factor:"phone"}}; const req={auth:{uid:"u",token},app:{}};
const perfil={rol:"devs",activo:true,sesion_valida_desde:999999};
console.log(V.verificarSesion(req,{exigirMfa:true,exigirAppCheck:true})); V.verificarPerfil(perfil,{},"f1"); console.log("venta pasa");
console.log(U.verificarSesionAdmin(req,{exigirMfa:true,exigirAppCheck:true}));
console.log(R.verificarSesion(req,{exigirAppCheck:true}), R.verificarAcceso(perfil,{municipioId:"g"},"f1"));
console.log(autorizar(perfil,"gestionar_usuarios"));'
```

Salida: `{ uid: 'u', email: null }`, `venta pasa`, `{ uid: 'u', email: null }`, las capacidades del reporte con
`puedeVer: true, puedeExportar: true` y `{ permitido: true }`. Un perfil revocado en 999999 con un token de
`auth_time=1000` pasa todo.

Además, con los tests de integración de este plan corridos contra los emuladores sobre el código actual (más solo el
helper), 21 de 50 fallan porque la callable responde con éxito o con un error de negocio en vez de rechazar la sesión
(venta registrada, reporte entregado, usuario desactivado, puestos bloqueados…).

**Efecto.** Tras «cerrar sesión», un cambio de contraseña o la desactivación de la cuenta, un token robado sigue
vendiendo (`registrarVenta`), exportando reportes con contacto de vecinos (`reporteExportar`), leyendo y exportando la
bitácora, y gestionando usuarios, sectores, plantillas y bloqueos, hasta que el ID token vence.

**Semántica a replicar (exacta, la de las reglas y de `app/tests/reglas/sesionRevocada.rules.test.js`):**

- Unidades: **segundos** en ambos lados (`sesionPropia.js:18-21` guarda `Math.floor(ms / 1000)`; `auth_time` del ID token viene en segundos). No hay milisegundos ni `Timestamp`.
- Comparación `marca <= auth_time`: el token del mismo segundo de la revocación **pasa**.
- Campo ausente en la ficha → vale 0 → todo token pasa (cuentas que nunca se revocaron: sin cambio de comportamiento).
- `auth_time` ausente en el token → vale 0 → no pasa una revocación vigente.
- Valor presente que no es número (texto, `null`, `Timestamp`, `NaN`): en las reglas la comparación de tipos distintos da error y deniega → aquí falla cerrado (`false`).
- Sin ficha: no hay marca; el rechazo lo da el permiso (`sin_permiso`), como hoy.

**Error devuelto.** Todas las callables ya tienen el código de sesión inválida `no_autorizado` → `HttpsError("unauthenticated")`
con `details.codigo = "no_autorizado"` (`ESTADO_HTTP*` de cada `nucleo.js`). Se reutiliza ese mismo, con un mensaje fijo
nuevo. No se crea ningún código.

**Dónde va el helper.** En `app/functions/src/sesion.js` (solo servidor). No va en `app/src/lib` → `functions/compartido`:
esa copia es para código puro que también usa el panel, y el panel no decide sesiones; así `copiarCompartido.mjs` y
`permisos.js` no se tocan. `autorizar()` no cambia de firma: sesión (`no_autorizado`) y permiso (`sin_permiso`) son
controles distintos con códigos distintos.

**Callables (las 16 de `app/functions/src/index.js`), caso por caso:**

| Callable | Manejador | Decisión |
|---|---|---|
| `registrarVenta` | `venta/registrarVenta.js` | Se comprueba dentro de la transacción, tras leer el perfil y antes del permiso y de la respuesta idempotente |
| `adminGuardarUsuario` | `usuarios/adminGuardarUsuario.js` | Tres puntos: alta (lectura previa, antes de tocar Auth), alta (transacción) y modificación (transacción, antes del replay) |
| `verificarCorreoPropio` | `usuarios/verificarCorreoPropio.js` | Se comprueba tras leer la ficha. Quien la usa acaba de iniciar sesión (va a inscribir el segundo factor): su token es posterior a cualquier marca |
| `reporteVentas`, `reporteExportar` | `reportes/reportes.js` | Se comprueba tras leer el perfil, antes de permisos, MFA y cupo de frecuencia |
| `bitacoraConsultar`, `bitacoraExportar` | `bitacora/consultar.js`, `bitacora/exportar.js` | Se comprueba tras `leerPerfil` |
| `adminGuardarEquivalencias` | `equivalencias/guardarEquivalencias.js` | En la transacción, tras leer el perfil |
| `adminGuardarSectores` | `sectores/guardarSectores.js` | En la transacción, tras leer el perfil |
| `adminGuardarPlantilla`, `adminCrearFeriaDesdePlantilla` | `plantillas/*.js` | En la transacción, tras leer el perfil |
| `adminPreverificarBloqueo`, `adminBloquearPuestos`, `adminDesbloquearPuestos` | `bloqueo/callables.js` | En el callback `autorizar`, con el perfil que lee la transacción (el de la traza no autoriza) |
| `adminRecalcularGrillaSectores` | `grilla/mantenerGrilla.js` | Tras leer el perfil |
| **`sesionPropia`** | `usuarios/sesionPropia.js` | **Excepción.** Es la que pone la marca, nunca la baja y no autoriza con la ficha. `sincronizar` con un token viejo solo sube la marca (más protección, no menos); rechazarlo retrasaría la revocación. `cerrar` con un token viejo solo cierra más sesiones. Ver «Decisiones para César» |

Los disparadores (`grillaPorFeria`, `resumenPor*`) y `resumenProgramado` no tienen sesión: no aplica.

**Tests preexistentes que fijan el comportamiento tocado (revisados uno por uno; ninguno necesita cambio, pero NO deben romperse):**

- `app/functions/tests/unit/autorizacionGuardia.test.js:11` — recorre todo `src/**.js` con `export function crear[A-Z]`. `src/sesion.js` no exporta ningún `crear*`: no entra. **No renombrar las funciones del helper a `crear…`.**
- `app/functions/tests/unit/autorizacionGuardia.test.js:19-25` — cuenta `onCall(` contra `= crear…(` en `index.js`. **`index.js` no se toca.**
- `app/functions/tests/unit/autorizacionPlantillas.test.js:31-32` — exige el literal `verificarGestor(perfil, "editar_feria")` / `"crear_feria"` en `plantillas/*.js`: no cambiar esas líneas ni el nombre `perfil`.
- `app/functions/tests/unit/autorizacionReportes.test.js:19-22` y `autorizacionBitacora.test.js:18` — leen `reportes/nucleo.js` y `bitacora/nucleo.js`: **los `nucleo.js` no se tocan.**
- `app/functions/tests/unit/reportesSinCobro.test.js:73-75` — exige en `reportes/reportes.js` el literal `({ id: doc.id, datos: doc.data() })` y prohíbe `.select(`.
- `app/tests/unit/maxPuestosPorInscrito.test.js:149-151` — exige en `venta/registrarVenta.js` los literales `const feria = feriaSnap.exists ? feriaSnap.data() : null;` y `N.verificarPuestosPorInscrito(N.actualesDelInscrito(snapsPuestosDelInscrito), puestos, feria, rutId);`: la línea nueva va ENTRE `const perfil = …` y `const feria = …` o justo después de `const feria`, sin alterar esas dos.
- `app/tests/unit/rolFiscalizador.test.js:57-58` — lee `usuarios/nucleo.js` (no se toca).
- `app/functions/tests/unit/sesionPropia.test.js:44-55` — `sincronizar` con ficha `sesion_valida_desde: SEG - 10` / `SEG + 100` y token `{}` (sin `auth_time`) debe seguir respondiendo `ok`: por eso `sesionPropia.js` **no** lleva la comprobación.
- `app/functions/tests/unit/usuariosFiscalizador.test.js:100-121` — el actor `dev` no tiene marca y el token no trae `auth_time` (0 <= 0 pasa): sigue verde.
- `app/functions/tests/unit/guardiaEmulador.test.js:50`, `equivalencias.test.js:98-101`, `reportes.test.js:162-167`, `app/tests/unit/indexFunciones.test.js:5`, `app/tests/unit/bitacoraDespliegue.test.js:41` — leen `index.js` (no se toca).
- Toda la suite `app/functions/tests/integracion/*` usa `peticion()` de `entorno.js:83-90`, cuyo token no trae `auth_time`, sobre fichas sin marca: 0 <= 0 pasa. **`entorno.js` no se toca.**
- `app/tests/unit/compartidoFunciones.test.js` — `functions/compartido` byte a byte igual a `src/lib`: no se toca ninguno de los dos.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No**: basta una función pura y una cláusula de guarda; se descarta Decorator (ver abajo). Refactorizaciones aplicadas:

- **Extract Function / eliminar Duplicate Code**: una sola función pura `sesionVigente(perfil, token)` con la semántica de la regla, en vez de repetir la comparación en 12 manejadores (o no tenerla).
- **Replace Nested Conditional with Guard Clauses**: `exigirSesionVigente(perfil, request, ErrorDelModulo)` es una cláusula de guarda de una línea, puesta justo después de leer la ficha y antes de autorizar.
- **Parameterize Function**: la clase de error del módulo llega por parámetro (todas tienen la firma `(codigo, mensaje)`), así el helper no importa los `nucleo.js` y cada callable conserva su contrato de errores.
- **Introduce Parameter Object** (ya existente): en `adminGuardarUsuario.js` el objeto `contexto` gana el campo `request`; no se agregan parámetros sueltos.
- Descartado **Decorator / envoltorio de `onCall`**: la ficha se lee dentro de la transacción de cada manejador (para que el permiso y la escritura vean la misma lectura); un envoltorio la leería fuera y duplicaría una lectura por llamada.

## Tarea 1 — Helper puro `sesionVigente` / `exigirSesionVigente`

Constructor: haiku

**Archivos a crear:** `app/functions/src/sesion.js`, `app/functions/tests/unit/sesionVigente.test.js`.

**Contrato de `app/functions/src/sesion.js`** (módulo puro, **sin ningún `import`**):

- `export const MENSAJE_SESION_REVOCADA = "Tu sesión se cerró. Vuelve a iniciar sesión.";`
- `export function sesionVigente(perfil, token)` → booleano. `desde` = `perfil.sesion_valida_desde` si `perfil` es un objeto y tiene la propiedad **propia** (`Object.hasOwn`), si no `0`. `authTime` = `token.auth_time` con el mismo criterio, si no `0`. Devuelve `typeof desde === "number" && typeof authTime === "number" && desde <= authTime` (`NaN` da `false` solo).
- `export function exigirSesionVigente(perfil, request, ErrorDelModulo)` → si `!sesionVigente(perfil, request?.auth?.token)`, `throw new ErrorDelModulo("no_autorizado", MENSAJE_SESION_REVOCADA)`.
- Comentario de cabecera: cita `app/firestore.rules` (`sesionVigente(d)`), las unidades (segundos) y que un valor no numérico falla cerrado. En los comentarios **no** escribir `exigirSesionVigente(` con paréntesis fuera de la definición.

**Test de aceptación (completo)** — `app/functions/tests/unit/sesionVigente.test.js`:

```js
// app/functions/tests/unit/sesionVigente.test.js — la revocación de sesión en las callables.
// Réplica de `sesionVigente(d)` de app/firestore.rules:
//   d.get('sesion_valida_desde', 0) <= request.auth.token.get('auth_time', 0)
// Ambos en SEGUNDOS. Mismos casos que app/tests/reglas/sesionRevocada.rules.test.js.
import { describe, it, expect } from "vitest";
import { sesionVigente, exigirSesionVigente, MENSAJE_SESION_REVOCADA } from "../../src/sesion.js";

const T0 = 1_795_000_000; // segundos

class ErrorDePrueba extends Error {
  constructor(codigo, mensaje) { super(mensaje); this.codigo = codigo; }
}
const peticion = (token) => ({ auth: { uid: "u1", token } });

describe("sesionVigente replica la regla de Firestore", () => {
  it("sin marca en la ficha, todo token pasa (la marca vale 0), también sin auth_time", () => {
    expect(sesionVigente({ rol: "vendedor" }, { auth_time: T0 })).toBe(true);
    expect(sesionVigente({ rol: "vendedor" }, {})).toBe(true);
    expect(sesionVigente({ rol: "vendedor" }, undefined)).toBe(true);
  });
  it("el token emitido antes de la marca queda rechazado", () => {
    expect(sesionVigente({ sesion_valida_desde: T0 + 60 }, { auth_time: T0 })).toBe(false);
    expect(sesionVigente({ sesion_valida_desde: T0 + 1 }, { auth_time: T0 })).toBe(false);
    expect(sesionVigente({ sesion_valida_desde: 999999 }, { auth_time: 1000 })).toBe(false);
  });
  it("el token del mismo segundo o posterior pasa (la regla usa <=)", () => {
    expect(sesionVigente({ sesion_valida_desde: T0 + 60 }, { auth_time: T0 + 60 })).toBe(true);
    expect(sesionVigente({ sesion_valida_desde: T0 + 60 }, { auth_time: T0 + 61 })).toBe(true);
  });
  it("un token sin auth_time no pasa una revocación vigente (auth_time vale 0)", () => {
    expect(sesionVigente({ sesion_valida_desde: T0 }, {})).toBe(false);
    expect(sesionVigente({ sesion_valida_desde: T0 }, undefined)).toBe(false);
    expect(sesionVigente({ sesion_valida_desde: T0 }, null)).toBe(false);
  });
  it("sin ficha no hay marca: decide el permiso, no la sesión", () => {
    expect(sesionVigente(null, { auth_time: T0 })).toBe(true);
    expect(sesionVigente(undefined, { auth_time: T0 })).toBe(true);
  });
  it.each([
    ["texto", String(T0)], ["null", null], ["NaN", Number.NaN], ["objeto (Timestamp)", { seconds: T0, nanoseconds: 0 }],
    ["booleano", true], ["lista", [T0]],
  ])("falla cerrado si la marca presente no es un número comparable: %s", (_nombre, marca) => {
    // En las reglas, comparar tipos distintos da error y la regla deniega.
    expect(sesionVigente({ sesion_valida_desde: marca }, { auth_time: T0 * 2 })).toBe(false);
  });
  it.each([["texto", String(T0)], ["null", null], ["NaN", Number.NaN], ["objeto", {}]])(
    "falla cerrado si auth_time presente no es un número comparable: %s", (_nombre, authTime) => {
      expect(sesionVigente({ rol: "vendedor" }, { auth_time: authTime })).toBe(false);
      expect(sesionVigente({ sesion_valida_desde: 0 }, { auth_time: authTime })).toBe(false);
    });
  it("no compara en milisegundos: una marca en ms deja fuera a un token en segundos", () => {
    expect(sesionVigente({ sesion_valida_desde: T0 * 1000 }, { auth_time: T0 + 3600 })).toBe(false);
  });
  it("solo cuenta la marca propia de la ficha, no una heredada del prototipo", () => {
    const ficha = Object.create({ sesion_valida_desde: T0 + 60 });
    expect(sesionVigente(ficha, { auth_time: T0 })).toBe(true);
  });
});

describe("exigirSesionVigente", () => {
  it("no lanza con la sesión vigente", () => {
    expect(() => exigirSesionVigente({ sesion_valida_desde: T0 }, peticion({ auth_time: T0 }), ErrorDePrueba)).not.toThrow();
    expect(() => exigirSesionVigente({ rol: "devs" }, peticion({}), ErrorDePrueba)).not.toThrow();
    expect(() => exigirSesionVigente(null, peticion({ auth_time: T0 }), ErrorDePrueba)).not.toThrow();
  });
  it("lanza el error del módulo con el código de sesión inválida y el mensaje fijo", () => {
    let error = null;
    try { exigirSesionVigente({ sesion_valida_desde: T0 + 60 }, peticion({ auth_time: T0 }), ErrorDePrueba); } catch (e) { error = e; }
    expect(error).toBeInstanceOf(ErrorDePrueba);
    expect(error.codigo).toBe("no_autorizado");
    expect(error.message).toBe(MENSAJE_SESION_REVOCADA);
  });
  it("una petición sin auth o sin token no pasa una revocación vigente", () => {
    for (const request of [undefined, null, {}, { auth: null }, { auth: { uid: "u1" } }]) {
      expect(() => exigirSesionVigente({ sesion_valida_desde: T0 }, request, ErrorDePrueba)).toThrow(MENSAJE_SESION_REVOCADA);
    }
  });
  it("el mensaje no lleva datos de la sesión ni de la ficha", () => {
    expect(MENSAJE_SESION_REVOCADA).toBe("Tu sesión se cerró. Vuelve a iniciar sesión.");
  });
});
```

**Verificación:**

```bash
env -C app/functions npx vitest run tests/unit/sesionVigente.test.js
```

Rojo esperado antes de crear el helper: `Cannot find module '../../src/sesion.js'`. Verde: 21 tests.

## Tarea 2 — Venta, reportes y gestión de usuarios rechazan la sesión revocada

Constructor: fable

**Archivos a tocar:** `app/functions/src/venta/registrarVenta.js`, `app/functions/src/reportes/reportes.js`,
`app/functions/src/usuarios/adminGuardarUsuario.js`. **Archivo a crear:** `app/functions/tests/integracion/sesionRevocada.test.js`.

En los tres: `import { exigirSesionVigente } from "../sesion.js";` (import con nombre, en una línea).

**Cambios exactos:**

1. `venta/registrarVenta.js` — dentro de la transacción, inmediatamente después de la línea 51
   (`const perfil = perfilSnap.exists ? perfilSnap.data() : null;`), agregar
   `exigirSesionVigente(perfil, request, N.ErrorVenta);`. Queda antes de `N.verificarPerfil` y antes del bloque de
   idempotencia (`if (opSnap.exists)`): un reintento con el token revocado no recibe la venta guardada.
2. `reportes/reportes.js` — en `reporteVentas` (tras la línea 81) y en `reporteExportar` (tras la línea 145),
   inmediatamente después de `const perfil = perfilSnap.exists ? perfilSnap.data() : null;`, agregar
   `exigirSesionVigente(perfil, request, ErrorReporte);`. Queda antes de `verificarAcceso`, de `verificarMfa` y de la
   transacción del límite de frecuencia (un rechazo no gasta cupo).
3. `usuarios/adminGuardarUsuario.js`:
   - `const contexto = { sesion, solicitud, opRef, requestHash };` (línea 269) → `{ request, sesion, solicitud, opRef, requestHash }`.
   - `crear({ sesion, … })` y `modificar({ sesion, … })` reciben también `request` en su desestructuración.
   - `crear`: mover `const actorLeido = actorSnap.exists ? actorSnap.data() : null;` a justo después del
     `db.getAll(actorRef, opRef)` (línea 106; hoy está en la 110) y, en la línea siguiente, `exigirSesionVigente(actorLeido, request, N.ErrorAdmin);`
     — antes de `replay(...)` y antes de crear o borrar nada en Auth.
   - `crear`, dentro de la transacción: tras `const actor = actorTx.exists ? actorTx.data() : null;` agregar
     `exigirSesionVigente(actor, request, N.ErrorAdmin);` (si lanza, el `catch` existente compensa borrando la cuenta recién creada).
   - `modificar`, dentro de la transacción: tras el `tx.getAll(...refs)` (línea 192) declarar
     `const actor = actorSnap.exists ? actorSnap.data() : null;` y `exigirSesionVigente(actor, request, N.ErrorAdmin);`
     **antes** de `replay(...)`; reutilizar `actor` en la reautorización del replay (línea 200) y quitar la declaración
     duplicada de la línea 206.

Resultado: exactamente 1 llamada en `registrarVenta.js`, 2 en `reportes.js` y 3 en `adminGuardarUsuario.js`; todas con la
forma `exigirSesionVigente(<ficha>, request, <ClaseDeError>);` (la guardia de la Tarea 3 lo exige). No tocar los `nucleo.js`,
`index.js` ni `sesionPropia.js`. Los logs existentes ya registran el rechazo con `codigo: "no_autorizado"` (sin datos personales).

**Test de aceptación (completo)** — `app/functions/tests/integracion/sesionRevocada.test.js`:

```js
// app/functions/tests/integracion/sesionRevocada.test.js — la revocación de sesión (`usuarios/{uid}.sesion_valida_desde`)
// también deja fuera a las callables: venta, reportes y gestión de usuarios contra el emulador.
// Mismos instantes que app/tests/reglas/sesionRevocada.rules.test.js. Datos ficticios.
import { describe, it, expect, beforeEach } from "vitest";
import { getAuth } from "firebase-admin/auth";
import { HttpsError } from "firebase-functions/v2/https";
import {
  db, FERIA, FieldValue, sinJornadaPosible, sembrarBase, sembrar, leer, contar, peticion, solicitud,
  crearManejador, crearManejadorAdmin, limpiarAuth,
} from "./entorno.js";
import { crearReporteVentas, crearReporteExportar } from "../../src/reportes/reportes.js";
import { MENSAJE_SESION_REVOCADA } from "../../src/sesion.js";

const T0 = 1_795_000_000; // segundos, como `auth_time` y `sesion_valida_desde`
const REVOCADA = T0 + 60;
/** Una petición cuyo ID token se emitió en `authTime` (segundos); `null` = token sin auth_time. */
const con = (authTime, opciones) => {
  const request = peticion(opciones);
  if (authTime !== null) request.auth.token.auth_time = authTime;
  return request;
};
const revocar = (uid, desde = REVOCADA) => db.doc(`usuarios/${uid}`).update({ sesion_valida_desde: desde });
const errorDe = async (promesa) => { try { await promesa; return null; } catch (e) { return e; } };
/** El rechazo por sesión revocada: el mismo código que «sin sesión» y el mensaje fijo. */
async function esperarRevocada(promesa) {
  const e = await errorDe(promesa);
  expect(e).not.toBeNull();
  expect(e.code).toBe("unauthenticated");
  expect(e.details).toEqual({ codigo: "no_autorizado" });
  expect(e.message).toBe(MENSAJE_SESION_REVOCADA);
}
const ok = it.skipIf(sinJornadaPosible);

describe("registrarVenta con la sesión revocada (emulador)", () => {
  beforeEach(async () => { await sembrarBase(); });

  it("rechaza el token anterior a la revocación y no escribe nada", async () => {
    await revocar("vend");
    const registros = [];
    await esperarRevocada(crearManejador({ registros })(con(T0, { data: solicitud() })));
    expect(await leer(`ferias/${FERIA}/puestos/molino_1`)).toBeNull();
    expect(await contar("historial")).toBe(0);
    expect(await contar("operaciones_venta")).toBe(0);
    expect(registros.some(([nivel, , d]) => nivel === "warn" && d?.codigo === "no_autorizado")).toBe(true);
  });

  it("rechaza un token sin auth_time si hay una revocación vigente", async () => {
    await revocar("vend");
    await esperarRevocada(crearManejador()(con(null, { data: solicitud() })));
    expect(await leer(`ferias/${FERIA}/puestos/molino_1`)).toBeNull();
  });

  it("con el token del instante de la revocación o posterior, el rechazo ya no es por sesión", async () => {
    await revocar("vend");
    for (const [authTime, clave] of [[REVOCADA, "clave-0000000000000011"], [REVOCADA + 1, "clave-0000000000000012"]]) {
      const e = await errorDe(crearManejador()(con(authTime, { data: solicitud({ clave, puestos: [{ id: `molino_${authTime - REVOCADA + 4}`, esExtra: false }] }) })));
      expect(e?.details?.codigo).not.toBe("no_autorizado");
    }
  });

  ok("acepta el token posterior a la revocación: la venta se registra", async () => {
    await revocar("vend");
    const r = await crearManejador()(con(REVOCADA + 1, { data: solicitud() }));
    expect(r).toMatchObject({ ok: true, idempotentReplay: false });
    expect((await leer(`ferias/${FERIA}/puestos/molino_1`)).estado).toBe("vendido");
  });

  ok("sin revocación, el token de siempre sigue vendiendo", async () => {
    const r = await crearManejador()(con(T0, { data: solicitud() }));
    expect(r).toMatchObject({ ok: true });
  });

  ok("un reintento idempotente con el token revocado no devuelve la venta guardada", async () => {
    const primera = await crearManejador()(con(T0, { data: solicitud() }));
    expect(primera.ok).toBe(true);
    await revocar("vend");
    await esperarRevocada(crearManejador()(con(T0, { data: solicitud() })));
  });
});

describe("reportes con la sesión revocada (emulador)", () => {
  const FILTROS = { feriaId: "fg", desde: "2026-11-01", hasta: "2026-11-30" };
  const EXPORTACION = { ...FILTROS, formato: "csv", tipo: "resumen", conContacto: false };
  const deps = (registros = []) => ({
    db, FieldValue, HttpsError, opciones: () => ({ exigirMfa: true, exigirAppCheck: true }),
    log: { info: (...a) => registros.push(a), warn: (...a) => registros.push(a), error: (...a) => registros.push(a) },
  });

  beforeEach(async () => {
    await sembrarBase();
    await sembrar({
      "ferias/fg/puestos/molino_1": {
        numero: 1, sector: "Sector Molino", estado: "vendido",
        venta: {
          cupoFecha: "2026-11-02", fechaVenta: "2026-11-02T13:00:00.000Z", giro: "Bazar", tipoProcedencia: "Comuna",
          usuarioVenta: "Vendedora Uno", vendedorUid: "vend", nombrePersona: "Persona Sintética", rutParcial: "12.345.***-5",
          pagado: true, montoVenta: 5000,
        },
      },
    });
  });

  it("reporteVentas rechaza el token anterior a la revocación y no gasta cupo de consultas", async () => {
    await revocar("adminGraneros");
    await esperarRevocada(crearReporteVentas(deps())(con(T0, { uid: "adminGraneros", data: FILTROS })));
    expect(await leer("limites_consulta_reportes/adminGraneros")).toBeNull();
  });

  it("reporteExportar rechaza el token anterior a la revocación: ni archivo ni bitácora", async () => {
    await revocar("adminGraneros");
    await esperarRevocada(crearReporteExportar(deps())(con(T0, { uid: "adminGraneros", data: EXPORTACION })));
    expect(await contar("historial")).toBe(0);
  });

  it("rechaza al alcalde revocado aunque no se le exija segundo factor", async () => {
    await sembrar({ "usuarios/alcaldeG": { uid: "alcaldeG", rol: "alcalde", activo: true, municipioId: "graneros", nombre: "Alcalde G", email: "alcaldeg@prueba.invalid" } });
    await revocar("alcaldeG");
    await esperarRevocada(crearReporteVentas(deps())(con(T0, { uid: "alcaldeG", mfa: false, data: FILTROS })));
  });

  it("acepta el token del instante de la revocación y el posterior", async () => {
    await revocar("adminGraneros");
    const reporte = await crearReporteVentas(deps())(con(REVOCADA, { uid: "adminGraneros", data: FILTROS }));
    expect(reporte).toMatchObject({ ok: true, totales: { ventas: 1, monto: 5000 } });
    const archivo = await crearReporteExportar(deps())(con(REVOCADA + 1, { uid: "adminGraneros", data: EXPORTACION }));
    expect(archivo.ok).toBe(true);
    expect(await contar("historial")).toBe(1);
  });

  it("sin revocación, el token de siempre sigue consultando", async () => {
    const reporte = await crearReporteVentas(deps())(con(T0, { uid: "adminGraneros", data: FILTROS }));
    expect(reporte.ok).toBe(true);
  });
});

describe("adminGuardarUsuario con la sesión revocada (emulador)", () => {
  const auth = getAuth();
  const NUEVO = { email: "nueva.persona@prueba.invalid", nombre: "Persona Nueva", rol: "admin", password: "clave-segura-123", permisos: ["ventas"], puedeAutorizar: false };
  const desactivar = (clave) => ({ accion: "desactivar", uid: "vend2", idempotencyKey: clave });
  const crear = (clave) => ({ accion: "crear", idempotencyKey: clave, datos: NUEVO });
  const cuentas = async () => (await auth.listUsers()).users.length;

  beforeEach(async () => { await sembrarBase(); await limpiarAuth(); });

  it("rechaza la modificación con el token anterior a la revocación: la ficha no cambia", async () => {
    await revocar("dev");
    const registros = [];
    await esperarRevocada(crearManejadorAdmin({ registros })(con(T0, { uid: "dev", data: desactivar("clave-sesion-0000000000000001") })));
    expect((await leer("usuarios/vend2")).activo).toBe(true);
    expect(await contar("historial")).toBe(0);
    expect(await contar("operaciones_admin")).toBe(0);
    expect(registros.some(([nivel, evento, d]) => nivel === "warn" && evento === "usuario_rechazado" && d.codigo === "no_autorizado")).toBe(true);
  });

  it("rechaza el alta con el token anterior a la revocación: no crea cuenta de Auth ni ficha", async () => {
    await revocar("dev");
    await esperarRevocada(crearManejadorAdmin()(con(T0, { uid: "dev", data: crear("clave-sesion-0000000000000002") })));
    expect(await cuentas()).toBe(0);
    expect((await db.collection("usuarios").where("email", "==", NUEVO.email).get()).size).toBe(0);
    expect(await contar("historial")).toBe(0);
  });

  it("un reintento idempotente con el token revocado no devuelve la respuesta guardada", async () => {
    const data = desactivar("clave-sesion-0000000000000003");
    expect(await crearManejadorAdmin()(con(T0, { uid: "dev", data }))).toMatchObject({ ok: true });
    await revocar("dev");
    await esperarRevocada(crearManejadorAdmin()(con(T0, { uid: "dev", data })));
  });

  it("acepta el token del instante de la revocación y el posterior", async () => {
    await revocar("dev");
    const r = await crearManejadorAdmin()(con(REVOCADA, { uid: "dev", data: desactivar("clave-sesion-0000000000000004") }));
    expect(r).toMatchObject({ ok: true, accion: "desactivar", uid: "vend2" });
    expect((await leer("usuarios/vend2")).activo).toBe(false);
    const alta = await crearManejadorAdmin()(con(REVOCADA + 1, { uid: "dev", data: crear("clave-sesion-0000000000000005") }));
    expect(alta).toMatchObject({ ok: true, accion: "crear" });
    expect(await cuentas()).toBe(1);
  });

  it("sin revocación, el token de siempre sigue gestionando usuarios", async () => {
    const r = await crearManejadorAdmin()(con(T0, { uid: "dev", data: desactivar("clave-sesion-0000000000000006") }));
    expect(r).toMatchObject({ ok: true });
  });
});
```

**Verificación** (emuladores con candado; solo Auth y Firestore, los manejadores van inyectados):

```bash
flock /home/cesar/ai-worktrees/.emu.lock env -C app node ../scripts/ci/relojDeMediodia.mjs 'npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore --project demo-venta-puestos "env -C functions npx vitest run tests/integracion/sesionRevocada.test.js --no-file-parallelism"'
env -C app/functions npx vitest run tests/unit
```

Rojo esperado antes del cambio: los tests «rechaza…» y «un reintento idempotente…» fallan con
`expected null not to be null` (la callable responde con éxito) o con otro código; los de «acepta» y «sin revocación» ya
pasan. Verde: 16 tests (3 de venta se omiten solo entre las 02:00 y las 04:01 UTC, `sinJornadaPosible`). La suite unitaria
de funciones (unos 10 s) debe quedar entera en verde.

## Tarea 3 — El resto de las callables y la guardia

Constructor: sonnet

**Archivos a tocar:** `app/functions/src/bitacora/consultar.js`, `app/functions/src/bitacora/exportar.js`,
`app/functions/src/equivalencias/guardarEquivalencias.js`, `app/functions/src/sectores/guardarSectores.js`,
`app/functions/src/plantillas/guardarPlantilla.js`, `app/functions/src/plantillas/crearFeriaDesdePlantilla.js`,
`app/functions/src/bloqueo/callables.js`, `app/functions/src/grilla/mantenerGrilla.js`,
`app/functions/src/usuarios/verificarCorreoPropio.js`.
**Archivos a crear:** `app/functions/tests/integracion/sesionRevocadaAdmin.test.js`, `app/functions/tests/unit/sesionGuardia.test.js`.

En todos: `import { exigirSesionVigente } from "../sesion.js";` y **una** llamada, inmediatamente después de la línea que
obtiene la ficha de quien llama y antes de cualquier permiso o respuesta idempotente:

| Archivo | Después de la línea | Línea nueva |
|---|---|---|
| `bitacora/consultar.js` | 26: `const perfil = await leerPerfil(db, uid);` | `exigirSesionVigente(perfil, request, ErrorBitacora);` |
| `bitacora/exportar.js` | 30: `const perfil = await leerPerfil(db, uid);` | `exigirSesionVigente(perfil, request, ErrorBitacora);` |
| `equivalencias/guardarEquivalencias.js` | 18: `const perfil = perfilSnap.exists ? perfilSnap.data() : null;` | `exigirSesionVigente(perfil, request, N.ErrorAdmin);` |
| `sectores/guardarSectores.js` | 38: `const perfil = perfilSnap.exists ? perfilSnap.data() : null;` | `exigirSesionVigente(perfil, request, N.ErrorSectores);` |
| `plantillas/guardarPlantilla.js` | 37: `const perfil = snaps[0].exists ? snaps[0].data() : null;` | `exigirSesionVigente(perfil, request, N.ErrorPlantilla);` |
| `plantillas/crearFeriaDesdePlantilla.js` | 37: `const perfil = snaps[0].exists ? snaps[0].data() : null;` | `exigirSesionVigente(perfil, request, N.ErrorPlantilla);` |
| `bloqueo/callables.js` | 29: `autorizar: (perfilTx, feria) => {` (primera línea del callback) | `exigirSesionVigente(perfilTx, request, N.ErrorBloqueo);` |
| `grilla/mantenerGrilla.js` | 79: ``const perfil = (await db.doc(`usuarios/${uid}`).get()).data();`` | `exigirSesionVigente(perfil, request, ErrorSectores);` |
| `usuarios/verificarCorreoPropio.js` | 68: `const ficha = fichaSnap.data();` | `exigirSesionVigente(ficha, request, N.ErrorAdmin);` |

Notas: en `bloqueo/callables.js` el perfil de la línea 22 es solo para la traza y NO lleva comprobación (la decide el de la
transacción); `bloqueo/operacion.js` y `scripts/gestionarBloqueo.mjs` no se tocan. En `verificarCorreoPropio.js` el orden
queda: límite de frecuencia → `sin_ficha` → sesión → `ficha_inactiva`. `usuarios/sesionPropia.js` no se toca (excepción
justificada en el diagnóstico y fijada por la guardia). Ningún comentario nuevo puede contener el texto
`exigirSesionVigente(`: la guardia cuenta las apariciones.

**Tests de aceptación (completos).**

`app/functions/tests/unit/sesionGuardia.test.js`:

```js
// app/functions/tests/unit/sesionGuardia.test.js — guardia: toda callable que lee la ficha de quien llama
// comprueba la revocación de sesión con `exigirSesionVigente` (src/sesion.js). Una callable nueva sin la
// comprobación, o una excepción sin justificar, rompe este test.
import { describe, it, expect } from "vitest";
import { readFileSync, readdirSync } from "node:fs";
import { join } from "node:path";
import { fileURLToPath } from "node:url";

const SRC = fileURLToPath(new URL("../../src/", import.meta.url));
const archivos = (dir) => readdirSync(dir, { withFileTypes: true }).flatMap((e) =>
  e.isDirectory() ? archivos(join(dir, e.name)) : e.name.endsWith(".js") ? [join(dir, e.name)] : []);
const relativo = (f) => f.slice(SRC.length).replaceAll("\\", "/");
const fuente = (nombre) => readFileSync(join(SRC, nombre), "utf8");
const veces = (texto, patron) => (texto.match(patron) ?? []).length;

/** Cuántas veces lee cada manejador la ficha de quien llama: una comprobación por lectura que autoriza. */
const COMPROBACIONES = Object.freeze({
  "venta/registrarVenta.js": 1,
  "usuarios/adminGuardarUsuario.js": 3, // alta: lectura previa y transacción; modificación: transacción
  "usuarios/verificarCorreoPropio.js": 1,
  "reportes/reportes.js": 2, // reporteVentas y reporteExportar
  "bitacora/consultar.js": 1,
  "bitacora/exportar.js": 1,
  "equivalencias/guardarEquivalencias.js": 1,
  "sectores/guardarSectores.js": 1,
  "plantillas/guardarPlantilla.js": 1,
  "plantillas/crearFeriaDesdePlantilla.js": 1,
  "bloqueo/callables.js": 1, // las tres callables comparten la fábrica
  "grilla/mantenerGrilla.js": 1,
});
/** Excepciones justificadas: `sesionPropia` es la que pone la marca y no autoriza con la ficha. */
const EXCEPCIONES = Object.freeze(["usuarios/sesionPropia.js"]);

describe("toda callable comprueba la revocación de sesión", () => {
  const manejadores = archivos(SRC).filter((f) => /export function crear[A-Z]\w*\s*\(/.test(readFileSync(f, "utf8"))).map(relativo).sort();

  it("la lista de manejadores es exactamente la esperada más las excepciones", () => {
    expect(manejadores).toEqual([...Object.keys(COMPROBACIONES), ...EXCEPCIONES].sort());
  });

  it.each(Object.entries(COMPROBACIONES))("%s llama a exigirSesionVigente %i vez/veces e importa src/sesion.js", (nombre, esperadas) => {
    const texto = fuente(nombre);
    expect(texto).toMatch(/import\s*\{[^}]*\bexigirSesionVigente\b[^}]*\}\s*from\s*["'](\.\.\/)+sesion\.js["']/);
    expect(veces(texto, /\bexigirSesionVigente\(/g)).toBe(esperadas);
  });

  it.each(Object.keys(COMPROBACIONES))("%s comprueba la sesión con la petición real, no con datos del cliente", (nombre) => {
    for (const llamada of fuente(nombre).match(/\bexigirSesionVigente\([^;]*;/g) ?? []) {
      expect(llamada).toMatch(/^exigirSesionVigente\(\w+, request, [\w.]+\);$/);
    }
  });

  it("las excepciones no importan el helper (si lo usan, salen de la lista)", () => {
    for (const nombre of EXCEPCIONES) expect(fuente(nombre)).not.toMatch(/exigirSesionVigente/);
  });

  it("el helper es puro: sin imports", () => {
    expect(fuente("sesion.js")).not.toMatch(/^\s*import\s/m);
  });

  it("cada callable de index.js sale de un manejador revisado por esta guardia", () => {
    const index = fuente("index.js");
    const importados = [...index.matchAll(/import\s*\{[^}]*\bcrear[A-Z]\w*[^}]*\}\s*from\s*["']\.\/([\w/]+\.js)["']/g)].map((m) => m[1]).sort();
    expect(importados).toEqual(manejadores);
  });
});
```

`app/functions/tests/integracion/sesionRevocadaAdmin.test.js`:

```js
// app/functions/tests/integracion/sesionRevocadaAdmin.test.js — la revocación de sesión en el resto de las
// callables que leen la ficha de quien llama: bitácora, equivalencias, sectores, plantillas, bloqueo, grilla y
// verificarCorreoPropio. Venta, reportes y usuarios están en sesionRevocada.test.js. Datos ficticios.
import { describe, it, expect, beforeEach } from "vitest";
import { HttpsError } from "firebase-functions/v2/https";
import { db, FERIA, FieldValue, sembrarBase, leer, contar, peticion, crearManejadorVerificarCorreo } from "./entorno.js";
import { crearBitacoraConsultar } from "../../src/bitacora/consultar.js";
import { crearBitacoraExportar } from "../../src/bitacora/exportar.js";
import { crearGuardarEquivalencias } from "../../src/equivalencias/guardarEquivalencias.js";
import { crearAdminGuardarSectores } from "../../src/sectores/guardarSectores.js";
import { crearGuardarPlantilla } from "../../src/plantillas/guardarPlantilla.js";
import { crearCrearFeriaDesdePlantilla } from "../../src/plantillas/crearFeriaDesdePlantilla.js";
import { crearAdminBloqueo } from "../../src/bloqueo/callables.js";
import { crearRecalcularGrillaSectores } from "../../src/grilla/mantenerGrilla.js";
import { MENSAJE_SESION_REVOCADA } from "../../src/sesion.js";

const T0 = 1_795_000_000; // segundos, como `auth_time` y `sesion_valida_desde`
const REVOCADA = T0 + 60;
const MOTIVO = "Bloqueo preventivo por ajuste de conteo físico";
const log = { info: () => {}, warn: () => {}, error: () => {} };
const deps = { db, FieldValue, HttpsError, log, opciones: () => ({ exigirMfa: true, exigirAppCheck: true }) };
const bloqueo = crearAdminBloqueo(deps);
const sector = (nombre, totalPuestos, color, etiqueta) => ({ nombreAnterior: nombre, nombre, totalPuestos, color, etiqueta, especiales: [] });

/** [nombre, manejador, datos de una solicitud con la forma válida, mfa]. Todas las llama `dev` (superadmin). */
const CASOS = [
  ["bitacoraConsultar", crearBitacoraConsultar(deps), {}],
  ["bitacoraExportar", crearBitacoraExportar({ ...deps, hoy: () => "2026-11-27" }), {}],
  ["adminGuardarEquivalencias", crearGuardarEquivalencias(deps), { feriaId: FERIA, equivalencias: {} }],
  ["adminGuardarSectores", crearAdminGuardarSectores(deps), {
    feriaId: FERIA, idempotencyKey: "clave-sectores-00000001", versionEsperada: 0, confirmarAdvertencias: false,
    sectores: [sector("Sector Molino", 20, "azul", "M"), sector("Sector Tranque", 5, "verde", "T")],
  }],
  ["adminGuardarPlantilla", crearGuardarPlantilla(deps), { feriaId: FERIA, nombre: "Base sintética", idempotencyKey: "clave-guardar-0000000001" }],
  ["adminCrearFeriaDesdePlantilla", crearCrearFeriaDesdePlantilla(deps), {
    origen: { tipo: "feria", id: FERIA }, nombre: "Feria copia", fechaInicio: "2027-03-07", idempotencyKey: "clave-crear-000000000001",
  }],
  ["adminPreverificarBloqueo", bloqueo.preverificar, { feriaId: FERIA, sector: "Sector Molino", puestosInput: "1-3" }],
  ["adminBloquearPuestos", bloqueo.bloquear, { feriaId: FERIA, sector: "Sector Molino", puestos: [1], motivo: MOTIVO }],
  ["adminDesbloquearPuestos", bloqueo.desbloquear, { feriaId: FERIA, sector: "Sector Molino", puestos: [1], motivo: MOTIVO }],
  ["adminRecalcularGrillaSectores", crearRecalcularGrillaSectores(deps), undefined],
  ["verificarCorreoPropio", crearManejadorVerificarCorreo(), undefined, false],
];

/** Una petición de `dev` cuyo ID token se emitió en `authTime` (segundos). */
const con = (authTime, data, mfa = true) => {
  const request = peticion({ uid: "dev", mfa, data });
  request.auth.token.auth_time = authTime;
  return request;
};
const revocar = (desde = REVOCADA) => db.doc("usuarios/dev").update({ sesion_valida_desde: desde });
const errorDe = async (promesa) => { try { await promesa; return null; } catch (e) { return e; } };
const instantanea = async () => JSON.stringify([
  await leer(`ferias/${FERIA}`), await contar("ferias"), await contar("historial"), await contar("plantillas_feria"),
  await contar("operaciones_admin"), await contar(`ferias/${FERIA}/puestos`), await contar(`ferias/${FERIA}/operaciones_admin`),
]);

describe.each(CASOS)("%s con la sesión revocada (emulador)", (_nombre, manejador, data, mfa) => {
  beforeEach(async () => { await sembrarBase(); });

  it("rechaza el token anterior a la revocación con el código de sesión inválida y no escribe nada", async () => {
    await revocar();
    const antes = await instantanea();
    const e = await errorDe(manejador(con(T0, data, mfa)));
    expect(e).not.toBeNull();
    expect(e.code).toBe("unauthenticated");
    expect(e.details).toMatchObject({ codigo: "no_autorizado" });
    expect(e.message).toBe(MENSAJE_SESION_REVOCADA);
    expect(await instantanea()).toBe(antes);
  });

  it("con el token del instante de la revocación o posterior, el rechazo ya no es por sesión", async () => {
    await revocar();
    for (const authTime of [REVOCADA, REVOCADA + 1]) {
      const e = await errorDe(manejador(con(authTime, data, mfa)));
      expect(e?.details?.codigo).not.toBe("no_autorizado");
      expect(e?.message).not.toBe(MENSAJE_SESION_REVOCADA);
    }
  });

  it("sin revocación, el token de siempre no se rechaza por sesión", async () => {
    const e = await errorDe(manejador(con(T0, data, mfa)));
    expect(e?.details?.codigo).not.toBe("no_autorizado");
  });
});

describe("las callables de gestión aceptan de verdad el token posterior (emulador)", () => {
  beforeEach(async () => { await sembrarBase(); });

  it("bitácora, equivalencias y bloqueo responden con éxito", async () => {
    await revocar();
    const porNombre = Object.fromEntries(CASOS.map(([nombre, manejador, data]) => [nombre, () => manejador(con(REVOCADA + 1, data))]));
    expect(await porNombre.bitacoraConsultar()).toMatchObject({ registros: [] });
    expect(await porNombre.adminGuardarEquivalencias()).toMatchObject({ ok: true });
    expect(await porNombre.adminPreverificarBloqueo()).toMatchObject({ sector: "Sector Molino", numeros: [1, 2, 3] });
    expect(await porNombre.adminBloquearPuestos()).toMatchObject({ totalLote: 1 });
  });
});
```

**Verificación:**

```bash
env -C app/functions npx vitest run tests/unit
flock /home/cesar/ai-worktrees/.emu.lock env -C app node ../scripts/ci/relojDeMediodia.mjs 'npx --yes firebase-tools@15.34.0 emulators:exec --config firebase.test.json --only auth,firestore --project demo-venta-puestos "env -C functions npx vitest run tests/integracion/sesionRevocada.test.js tests/integracion/sesionRevocadaAdmin.test.js --no-file-parallelism"'
```

Rojo esperado antes del cambio: en la guardia, `expected '…' to match /import\s*\{…exigirSesionVigente…/` para cada
manejador sin la comprobación; en integración, los 11 «rechaza el token anterior…» fallan (`expected null not to be null`,
o `not-found` / `invalid-argument` / `unavailable` en vez de `unauthenticated`). Verde: guardia 28 tests; integración 50
tests entre los dos archivos.

## Verificación final

Archivos afectados (12 de producción modificados, 1 creado; 4 de test creados):

- `app/functions/src/sesion.js` (nuevo)
- `app/functions/src/venta/registrarVenta.js`, `app/functions/src/reportes/reportes.js`, `app/functions/src/usuarios/adminGuardarUsuario.js`, `app/functions/src/usuarios/verificarCorreoPropio.js`
- `app/functions/src/bitacora/consultar.js`, `app/functions/src/bitacora/exportar.js`, `app/functions/src/equivalencias/guardarEquivalencias.js`, `app/functions/src/sectores/guardarSectores.js`
- `app/functions/src/plantillas/guardarPlantilla.js`, `app/functions/src/plantillas/crearFeriaDesdePlantilla.js`, `app/functions/src/bloqueo/callables.js`, `app/functions/src/grilla/mantenerGrilla.js`
- `app/functions/tests/unit/sesionVigente.test.js`, `app/functions/tests/unit/sesionGuardia.test.js`, `app/functions/tests/integracion/sesionRevocada.test.js`, `app/functions/tests/integracion/sesionRevocadaAdmin.test.js`

```bash
env -C app/functions npx vitest run tests/unit
env -C app npm run test:unit
env -C app node functions/scripts/copiarCompartido.mjs --verificar
env -C app npm run build
flock /home/cesar/ai-worktrees/.emu.lock env -C app npm run test:funciones
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
git -C . status --short
```

`test:funciones` corre la suite completa de integración de funciones (todas las callables tocadas tienen ahí sus tests
preexistentes: `registrarVenta*`, `reportes`, `adminGuardarUsuario`, `carrilD*`, `bitacora`, `bloqueoPuestos`, `plantillas*`,
`adminGuardarEquivalencias`, `adminGuardarSectores*`, `grillaSectores`, `verificarCorreoPropio`, `http`). No se tocan las
reglas: `test:reglas` no hace falta. `copiarCompartido --verificar` debe seguir diciendo «functions/compartido coincide con
src/lib» (no se toca `src/lib`).

## Decisiones para César

1. **`sesionPropia` queda como excepción completa.** Riesgo residual de `cerrar`: quien tenga un ID token ya revocado
   puede, durante la hora que le queda, volver a cerrar las sesiones del titular (molestia, sin acceso a datos). Cerrarlo
   exige una lectura previa de la ficha en `sesionPropia` y ajustar sus tests; se dejó fuera para no chocar con el carril
   `sesion-dos-ventanas`, que toca el cierre de sesión. Si se quiere, es un carril corto aparte.
2. **El panel no cierra la sesión solo** al recibir este rechazo: muestra el mensaje «Tu sesión se cerró. Vuelve a iniciar
   sesión.» (las reglas ya le deniegan Firestore a ese token). Forzar el cierre local es un cambio de frontend aparte.
3. **Trazas:** el rechazo se registra con `codigo: "no_autorizado"`, igual que «sin sesión»; no hay un motivo propio
   (`sesion_revocada`) para alertar sobre el uso de un token revocado. Agregarlo cambia el contrato de logs de 8 módulos.

## Fuera de alcance

- `app/firestore.rules` y `app/tests/reglas/*` (la regla es la referencia; no cambia).
- `app/src/lib/*`, `app/functions/compartido/*` y `copiarCompartido.mjs` (`autorizar()` no cambia de firma).
- Los `nucleo.js` de cada módulo, `app/functions/src/index.js`, `app/functions/tests/integracion/entorno.js`.
- `usuarios/sesionPropia.js`, `app/src/lib/cierreSesion.js`, `AuthGuard.jsx`, `useAuth.js` (decisiones 1 y 2).
- Dejar la marca al cambiar el rol de un usuario (`adminGuardarUsuario`: hoy solo al desactivar; «fuera de la especificación» según `usuariosFiscalizador.test.js:116`).
- `checkRevoked` / `verifyIdToken` contra Firebase Auth en cada llamada (una llamada de red más por invocación; la marca en la ficha ya se lee).
- La API municipal (Laravel) y su intercambio de token (`apiAuth.js`).
- Versión de `app/package.json`, CHANGELOG, push, PR y despliegue (los decide el coordinador).

PLAN_LISTO
