## Diagnóstico

El objetivo original ya está implementado en `d77ba46` y debe conservarse:

- `app/src/lib/apiAuth.js:115-294`: cliente Firebase/Sanctum, caché solo en memoria, intercambio HTTP 200, logout e invalidación.
- `app/src/lib/notificarAsignacion.js:86-117` y `app/src/lib/panelFerias.js:63-125`: autenticación centralizada por alcance y reintento único ante 401.
- `app/src/lib/mfa.js:58-132`, `app/src/hooks/useAuth.js:283-284`, `app/src/components/AuthGuard.jsx:508-548`: MFA efectivo, enrolamiento SMS y cierre de sesión API.
- `app/scripts/preflightDatosReglas.mjs:139-326` y `.github/workflows/ci-cd.yml:391-406`: preflight bloqueante antes de publicar reglas.
- `app/tests/unit/paletaGuarda.test.js:28`: contiene una línea añadida fuera del alcance autorizado.

Problemas pendientes confirmados:

1. `app/src/lib/apiAuth.js:193-195`: una respuesta antigua del mismo UID puede ejecutar `cache = null` después de que una solicitud nueva ya guardó otro token. La generación evita entregar el token antiguo, pero no evita borrar la caché nueva.
2. `app/src/components/GestionPuestos.jsx:2194`: todavía ejecuta `throw new Error(resultado.error)` para `sin_sesion`, después de registrar la asignación y mostrar el aviso.
3. `app/tests/unit/paletaGuarda.test.js:28`: la línea de `EnrolamientoMfa.jsx` no pertenece a las rutas autorizadas y debe eliminarse.
4. `.superpowers/minimax/vp-auth-exchange/verificacion.txt:24219`: la comparación registrada corresponde a `4ab8bb6`, no al árbol actual `d77ba46`; hay que ejecutarla nuevamente al final.

## Patrones de diseño (Refactoring Guru)

**No** — es una corrección localizada de un cliente con caché en memoria; no existen variantes intercambiables ni una jerarquía que justifique Strategy, Factory Method u otro patrón.

## Cambios al plan

La revisión 2 cambia explícitamente el criterio del aviso de asignación: ningún código de error, incluido `sin_sesion`, puede abortar el flujo después de registrar la asignación. El resto de criterios se conserva.

## Re-plan v3 (arquitecto jefe, 6-nov) — decisión sobre `paletaGuarda.test.js`

Se **mantiene** la línea que declara `EnrolamientoMfa.jsx` como superficie oscura en `app/tests/unit/paletaGuarda.test.js`
(commit `80a2d22`): la pantalla de enrolamiento tiene fondo oscuro y quitarla mediría el contraste contra blanco (falso).
El ítem de la revisión que pedía quitarla queda **descartado por el arquitecto**. La tarea correspondiente se da por
cumplida sin cambios. Continúa con la tarea pendiente de verificación final (comparación de reglas sin fallos nuevos vs
`9201592`, `test:unit`, build, escáneres) desde el HEAD actual, con `verificacion.txt` nuevo (el historial ya movido).

## Tarea 1: impedir que una respuesta antigua borre una caché nueva

Archivos exactos:

- Modificar `app/src/lib/apiAuth.js`.
- Crear `app/tests/unit/apiAuthRace.test.js`.

Qué cambiar:

1. Añadir en la clausura de `crearAuthApi`, junto a `cache`, `enCurso` y `generacion`:

```js
let secuenciaSolicitud = 0;
```

2. En `encabezadoDeIntercambio`, justo antes de crear la promesa, asignar un identificador único:

```js
const solicitud = ++secuenciaSolicitud;
cache = null;
```

3. Pasar `solicitud` a `intercambiar`.
4. Al guardar una respuesta válida, guardar también el identificador:

```js
cache = { token, expiraMs, uid, solicitud };
```

5. En el `catch` de la promesa, reemplazar la limpieza incondicional por:

```js
if (cache?.solicitud === solicitud) cache = null;
```

No eliminar la comprobación existente de `generacionAlInicio !== generacion`: una respuesta posterior a `invalidar()` o `cerrarSesion()` debe seguir rechazándose con `ErrorAuthApi("sin_sesion", 401)`.

Test completo `app/tests/unit/apiAuthRace.test.js`:

```js
import { describe, it, expect, vi } from "vitest";
import { ALCANCE, crearAuthApi } from "../../src/lib/apiAuth.js";

const AHORA = Date.parse("2026-11-06T12:00:00Z");
const BASE = "https://api.test";
const N = { alcance: ALCANCE.NOTIFICAR };

const respuestaOk = (token) => ({
  ok: true,
  status: 200,
  json: async () => ({
    token,
    expires_at: new Date(AHORA + 480 * 60_000).toISOString(),
  }),
});

const esperar = async (condicion) => {
  for (let i = 0; i < 50; i += 1) {
    if (condicion()) return;
    await new Promise((resolver) => setTimeout(resolver, 0));
  }
  throw new Error("El fetch diferido no fue iniciado");
};

describe("apiAuth conserva la caché nueva ante una respuesta antigua", () => {
  it("no borra el token nuevo cuando el intercambio anterior termina tarde", async () => {
    const resolvers = [];
    const fetchImpl = vi.fn(() => new Promise((resolver) => resolvers.push(resolver)));
    const api = crearAuthApi({
      baseUrl: BASE,
      modo: "sanctum",
      obtenerIdToken: async () => "firebase-1",
      obtenerUid: () => "u1",
      fetchImpl,
      ahora: () => AHORA,
    });

    const solicitudAntigua = api.encabezadoAutorizacionApi(N);
    await esperar(() => resolvers.length === 1);

    api.invalidar();

    const solicitudNueva = api.encabezadoAutorizacionApi(N);
    await esperar(() => resolvers.length === 2);

    resolvers[1](respuestaOk("s-nuevo"));
    await expect(solicitudNueva).resolves.toEqual({ Authorization: "Bearer s-nuevo" });

    resolvers[0](respuestaOk("s-antiguo"));
    await expect(solicitudAntigua).rejects.toMatchObject({ codigo: "sin_sesion" });

    await expect(api.encabezadoAutorizacionApi(N))
      .resolves.toEqual({ Authorization: "Bearer s-nuevo" });
    expect(fetchImpl).toHaveBeenCalledTimes(2);
  });
});
```

Verificación TDD:

```bash
cd app && npx vitest run tests/unit/apiAuthRace.test.js
```

Salida esperada antes del cambio: `1 failed`.  
Salida esperada después del cambio: `1 passed`.

Criterios de aceptación:

- La respuesta antigua nunca se entrega.
- La respuesta antigua no elimina una caché creada por una solicitud posterior.
- La tercera llamada reutiliza `s-nuevo` y no hace un tercer `fetch`.
- Los tests existentes de `apiAuth.js` siguen pasando.
- No se imprimen tokens ni se añade almacenamiento persistente.

## Tarea 2: continuar el cierre de asignación ante cualquier fallo del aviso

Archivos exactos:

- Modificar `app/src/components/GestionPuestos.jsx`.
- Modificar únicamente el bloque final de `app/tests/unit/apiAuthIdentidad.test.js`.

Qué cambiar:

1. En `GestionPuestos.jsx`, eliminar completamente estas líneas:

```js
if (resultado.codigo === "sin_sesion") throw new Error(resultado.error);
```

2. Mantener el `setSnackbar(...)` existente.
3. Mantener `cancelarAsignacion();` después del bloque de notificación, para que se ejecute tanto con `ok: true` como con `ok: false`.
4. No cambiar el registro Firestore, el historial ni los mensajes visibles.

Reemplazar el último bloque de prueba de `apiAuthIdentidad.test.js` por este:

```js
describe("el aviso de asignación no aborta una asignación ya registrada", () => {
  it("no lanza ni siquiera ante sin_sesion y conserva cancelarAsignacion después del aviso", () => {
    const fuente = readFileSync(
      new URL("../../src/components/GestionPuestos.jsx", import.meta.url),
      "utf8",
    );
    const inicio = fuente.indexOf("const registrarAsignacion = async");
    const fin = fuente.indexOf("\n  // S54 (H3)", inicio);
    expect(inicio).toBeGreaterThanOrEqual(0);
    expect(fin).toBeGreaterThan(inicio);

    const flujo = fuente.slice(inicio, fin);
    expect(flujo).toContain("cancelarAsignacion();");
    expect(flujo).not.toContain("throw new Error(resultado.error)");
    expect(flujo).not.toMatch(
      /if\s*\(\s*resultado\.codigo\s*===\s*["']sin_sesion["']\s*\)/,
    );
  });
});
```

Verificación TDD:

```bash
cd app && npx vitest run tests/unit/apiAuthIdentidad.test.js
```

Salida esperada antes del cambio: `1 failed`.  
Salida esperada después del cambio: `todos los tests pasan`.

Criterios de aceptación:

- `sin_sesion`, `red`, `config`, `limite`, `respuesta_invalida` y cualquier otro error solo muestran advertencia.
- `registrarAsignacion` no lanza después de registrar la asignación.
- `cancelarAsignacion()` siempre se ejecuta.
- No se modifica ningún flujo de Firestore ni de historial.

## Tarea 3: restaurar el test de aceptación de paleta

Archivos exactos:

- Modificar `app/tests/unit/paletaGuarda.test.js`.

Qué cambiar:

Eliminar solamente esta línea de `SUPERFICIES`:

```js
  "src/components/EnrolamientoMfa.jsx": [{ fondo: "slate-800", motivo: "pantalla de inscripción del segundo factor: tarjeta from-slate-800, como el login" }],
```

No modificar otras superficies, umbrales ni helpers.

Test completo de regresión:

```bash
git diff --exit-code 4ab8bb6 -- app/tests/unit/paletaGuarda.test.js
```

Salida esperada antes del cambio: código `1`, mostrando la línea añadida.  
Salida esperada después del cambio: código `0`, sin salida.

Verificación funcional:

```bash
cd app && npx vitest run tests/unit/paletaGuarda.test.js
```

Salida esperada: todos los tests pasan.

Criterios de aceptación:

- `paletaGuarda.test.js` queda idéntico a `4ab8bb6`.
- No se modifican otros tests de aceptación.
- `EnrolamientoMfa.jsx` continúa cubierto por sus propios tests; no se añade una excepción global de paleta.

## Tarea 4: regenerar la verificación final contra la base correcta

Archivos exactos:

- No modificar archivos fuente.
- Actualizar únicamente la constancia generada por el verificador en `.superpowers/minimax/vp-auth-exchange/verificacion.txt`; no editarla manualmente.

Comando exacto:

```bash
bash .superpowers/minimax/vp-auth-exchange/comparar-fallos-reglas.sh
```

Salida esperada:

```text
OK: la lista de tests fallidos es idéntica a la base (83 fallos preexistentes).
ESTA rama no agrega ningún fallo nuevo a tests/reglas.
```

Debe mostrar el `HEAD` vigente al ejecutar el comando, no `4ab8bb6`, y terminar con código `0`.

Verificación final de las tareas nuevas:

```bash
cd app && npx vitest run \
  tests/unit/apiAuthRace.test.js \
  tests/unit/apiAuthIdentidad.test.js \
  tests/unit/apiAuth.test.js \
  tests/unit/apiAuthCableado.test.js \
  tests/unit/paletaGuarda.test.js
```

Salida esperada: todos los archivos y tests pasan.

## Fuera de alcance

- No tocar `app/firestore.rules`.
- No tocar `ferias-api-graneros` ni sus rutas.
- No reabrir el cableado ya realizado en `notificarAsignacion.js`, `panelFerias.js`, `Inscritos.jsx`, `DetalleInscrito.jsx` o `ReenviarVoucher.jsx`.
- No modificar la implementación MFA ya completada en `mfa.js`, `useAuth.js`, `AuthGuard.jsx` o `EnrolamientoMfa.jsx`.
- No modificar `preflightDatosReglas.mjs`, `verificarTarifas.mjs`, el workflow ni la documentación de deploy.
- No leer, crear ni modificar `.env`, llaves, certificados, `auth.json` o credenciales; solo mencionar variables por su nombre.
- No añadir dependencias.
- No modificar otros tests de aceptación.
- No cambiar la lógica de Firestore, historial, reservas, ventas o permisos.
- El diff de código debe quedar por debajo de 20 KB y limitado a las rutas de estas tareas.

PLAN_LISTO
## Diagnóstico

El objetivo original ya está implementado en `d77ba46` y debe conservarse:

- `app/src/lib/apiAuth.js:115-294`: cliente Firebase/Sanctum, caché solo en memoria, intercambio HTTP 200, logout e invalidación.
- `app/src/lib/notificarAsignacion.js:86-117` y `app/src/lib/panelFerias.js:63-125`: autenticación centralizada por alcance y reintento único ante 401.
- `app/src/lib/mfa.js:58-132`, `app/src/hooks/useAuth.js:283-284`, `app/src/components/AuthGuard.jsx:508-548`: MFA efectivo, enrolamiento SMS y cierre de sesión API.
- `app/scripts/preflightDatosReglas.mjs:139-326` y `.github/workflows/ci-cd.yml:391-406`: preflight bloqueante antes de publicar reglas.
- `app/tests/unit/paletaGuarda.test.js:28`: contiene una línea añadida fuera del alcance autorizado.

Problemas pendientes confirmados:

1. `app/src/lib/apiAuth.js:193-195`: una respuesta antigua del mismo UID puede ejecutar `cache = null` después de que una solicitud nueva ya guardó otro token. La generación evita entregar el token antiguo, pero no evita borrar la caché nueva.
2. `app/src/components/GestionPuestos.jsx:2194`: todavía ejecuta `throw new Error(resultado.error)` para `sin_sesion`, después de registrar la asignación y mostrar el aviso.
3. `app/tests/unit/paletaGuarda.test.js:28`: la línea de `EnrolamientoMfa.jsx` no pertenece a las rutas autorizadas y debe eliminarse.
4. `.superpowers/minimax/vp-auth-exchange/verificacion.txt:24219`: la comparación registrada corresponde a `4ab8bb6`, no al árbol actual `d77ba46`; hay que ejecutarla nuevamente al final.

## Patrones de diseño (Refactoring Guru)

**No** — es una corrección localizada de un cliente con caché en memoria; no existen variantes intercambiables ni una jerarquía que justifique Strategy, Factory Method u otro patrón.

## Cambios al plan

La revisión 2 cambia explícitamente el criterio del aviso de asignación: ningún código de error, incluido `sin_sesion`, puede abortar el flujo después de registrar la asignación. El resto de criterios se conserva.

## Tarea 1: impedir que una respuesta antigua borre una caché nueva

Archivos exactos:

- Modificar `app/src/lib/apiAuth.js`.
- Crear `app/tests/unit/apiAuthRace.test.js`.

Qué cambiar:

1. Añadir en la clausura de `crearAuthApi`, junto a `cache`, `enCurso` y `generacion`:

```js
let secuenciaSolicitud = 0;
```

2. En `encabezadoDeIntercambio`, justo antes de crear la promesa, asignar un identificador único:

```js
const solicitud = ++secuenciaSolicitud;
cache = null;
```

3. Pasar `solicitud` a `intercambiar`.
4. Al guardar una respuesta válida, guardar también el identificador:

```js
cache = { token, expiraMs, uid, solicitud };
```

5. En el `catch` de la promesa, reemplazar la limpieza incondicional por:

```js
if (cache?.solicitud === solicitud) cache = null;
```

No eliminar la comprobación existente de `generacionAlInicio !== generacion`: una respuesta posterior a `invalidar()` o `cerrarSesion()` debe seguir rechazándose con `ErrorAuthApi("sin_sesion", 401)`.

Test completo `app/tests/unit/apiAuthRace.test.js`:

```js
import { describe, it, expect, vi } from "vitest";
import { ALCANCE, crearAuthApi } from "../../src/lib/apiAuth.js";

const AHORA = Date.parse("2026-11-06T12:00:00Z");
const BASE = "https://api.test";
const N = { alcance: ALCANCE.NOTIFICAR };

const respuestaOk = (token) => ({
  ok: true,
  status: 200,
  json: async () => ({
    token,
    expires_at: new Date(AHORA + 480 * 60_000).toISOString(),
  }),
});

const esperar = async (condicion) => {
  for (let i = 0; i < 50; i += 1) {
    if (condicion()) return;
    await new Promise((resolver) => setTimeout(resolver, 0));
  }
  throw new Error("El fetch diferido no fue iniciado");
};

describe("apiAuth conserva la caché nueva ante una respuesta antigua", () => {
  it("no borra el token nuevo cuando el intercambio anterior termina tarde", async () => {
    const resolvers = [];
    const fetchImpl = vi.fn(() => new Promise((resolver) => resolvers.push(resolver)));
    const api = crearAuthApi({
      baseUrl: BASE,
      modo: "sanctum",
      obtenerIdToken: async () => "firebase-1",
      obtenerUid: () => "u1",
      fetchImpl,
      ahora: () => AHORA,
    });

    const solicitudAntigua = api.encabezadoAutorizacionApi(N);
    await esperar(() => resolvers.length === 1);

    api.invalidar();

    const solicitudNueva = api.encabezadoAutorizacionApi(N);
    await esperar(() => resolvers.length === 2);

    resolvers[1](respuestaOk("s-nuevo"));
    await expect(solicitudNueva).resolves.toEqual({ Authorization: "Bearer s-nuevo" });

    resolvers[0](respuestaOk("s-antiguo"));
    await expect(solicitudAntigua).rejects.toMatchObject({ codigo: "sin_sesion" });

    await expect(api.encabezadoAutorizacionApi(N))
      .resolves.toEqual({ Authorization: "Bearer s-nuevo" });
    expect(fetchImpl).toHaveBeenCalledTimes(2);
  });
});
```

Verificación TDD:

```bash
cd app && npx vitest run tests/unit/apiAuthRace.test.js
```

Salida esperada antes del cambio: `1 failed`.  
Salida esperada después del cambio: `1 passed`.

Criterios de aceptación:

- La respuesta antigua nunca se entrega.
- La respuesta antigua no elimina una caché creada por una solicitud posterior.
- La tercera llamada reutiliza `s-nuevo` y no hace un tercer `fetch`.
- Los tests existentes de `apiAuth.js` siguen pasando.
- No se imprimen tokens ni se añade almacenamiento persistente.

## Tarea 2: continuar el cierre de asignación ante cualquier fallo del aviso

Archivos exactos:

- Modificar `app/src/components/GestionPuestos.jsx`.
- Modificar únicamente el bloque final de `app/tests/unit/apiAuthIdentidad.test.js`.

Qué cambiar:

1. En `GestionPuestos.jsx`, eliminar completamente estas líneas:

```js
if (resultado.codigo === "sin_sesion") throw new Error(resultado.error);
```

2. Mantener el `setSnackbar(...)` existente.
3. Mantener `cancelarAsignacion();` después del bloque de notificación, para que se ejecute tanto con `ok: true` como con `ok: false`.
4. No cambiar el registro Firestore, el historial ni los mensajes visibles.

Reemplazar el último bloque de prueba de `apiAuthIdentidad.test.js` por este:

```js
describe("el aviso de asignación no aborta una asignación ya registrada", () => {
  it("no lanza ni siquiera ante sin_sesion y conserva cancelarAsignacion después del aviso", () => {
    const fuente = readFileSync(
      new URL("../../src/components/GestionPuestos.jsx", import.meta.url),
      "utf8",
    );
    const inicio = fuente.indexOf("const registrarAsignacion = async");
    const fin = fuente.indexOf("\n  // S54 (H3)", inicio);
    expect(inicio).toBeGreaterThanOrEqual(0);
    expect(fin).toBeGreaterThan(inicio);

    const flujo = fuente.slice(inicio, fin);
    expect(flujo).toContain("cancelarAsignacion();");
    expect(flujo).not.toContain("throw new Error(resultado.error)");
    expect(flujo).not.toMatch(
      /if\s*\(\s*resultado\.codigo\s*===\s*["']sin_sesion["']\s*\)/,
    );
  });
});
```

Verificación TDD:

```bash
cd app && npx vitest run tests/unit/apiAuthIdentidad.test.js
```

Salida esperada antes del cambio: `1 failed`.  
Salida esperada después del cambio: `todos los tests pasan`.

Criterios de aceptación:

- `sin_sesion`, `red`, `config`, `limite`, `respuesta_invalida` y cualquier otro error solo muestran advertencia.
- `registrarAsignacion` no lanza después de registrar la asignación.
- `cancelarAsignacion()` siempre se ejecuta.
- No se modifica ningún flujo de Firestore ni de historial.

## Tarea 3: restaurar el test de aceptación de paleta

Archivos exactos:

- Modificar `app/tests/unit/paletaGuarda.test.js`.

Qué cambiar:

Eliminar solamente esta línea de `SUPERFICIES`:

```js
  "src/components/EnrolamientoMfa.jsx": [{ fondo: "slate-800", motivo: "pantalla de inscripción del segundo factor: tarjeta from-slate-800, como el login" }],
```

No modificar otras superficies, umbrales ni helpers.

Test completo de regresión:

```bash
git diff --exit-code 4ab8bb6 -- app/tests/unit/paletaGuarda.test.js
```

Salida esperada antes del cambio: código `1`, mostrando la línea añadida.  
Salida esperada después del cambio: código `0`, sin salida.

Verificación funcional:

```bash
cd app && npx vitest run tests/unit/paletaGuarda.test.js
```

Salida esperada: todos los tests pasan.

Criterios de aceptación:

- `paletaGuarda.test.js` queda idéntico a `4ab8bb6`.
- No se modifican otros tests de aceptación.
- `EnrolamientoMfa.jsx` continúa cubierto por sus propios tests; no se añade una excepción global de paleta.

## Tarea 4: regenerar la verificación final contra la base correcta

Archivos exactos:

- No modificar archivos fuente.
- Actualizar únicamente la constancia generada por el verificador en `.superpowers/minimax/vp-auth-exchange/verificacion.txt`; no editarla manualmente.

Comando exacto:

```bash
bash .superpowers/minimax/vp-auth-exchange/comparar-fallos-reglas.sh
```

Salida esperada:

```text
OK: la lista de tests fallidos es idéntica a la base (83 fallos preexistentes).
ESTA rama no agrega ningún fallo nuevo a tests/reglas.
```

Debe mostrar el `HEAD` vigente al ejecutar el comando, no `4ab8bb6`, y terminar con código `0`.

Verificación final de las tareas nuevas:

```bash
cd app && npx vitest run \
  tests/unit/apiAuthRace.test.js \
  tests/unit/apiAuthIdentidad.test.js \
  tests/unit/apiAuth.test.js \
  tests/unit/apiAuthCableado.test.js \
  tests/unit/paletaGuarda.test.js
```

Salida esperada: todos los archivos y tests pasan.

## Fuera de alcance

- No tocar `app/firestore.rules`.
- No tocar `ferias-api-graneros` ni sus rutas.
- No reabrir el cableado ya realizado en `notificarAsignacion.js`, `panelFerias.js`, `Inscritos.jsx`, `DetalleInscrito.jsx` o `ReenviarVoucher.jsx`.
- No modificar la implementación MFA ya completada en `mfa.js`, `useAuth.js`, `AuthGuard.jsx` o `EnrolamientoMfa.jsx`.
- No modificar `preflightDatosReglas.mjs`, `verificarTarifas.mjs`, el workflow ni la documentación de deploy.
- No leer, crear ni modificar `.env`, llaves, certificados, `auth.json` o credenciales; solo mencionar variables por su nombre.
- No añadir dependencias.
- No modificar otros tests de aceptación.
- No cambiar la lógica de Firestore, historial, reservas, ventas o permisos.
- El diff de código debe quedar por debajo de 20 KB y limitado a las rutas de estas tareas.

PLAN_LISTO
