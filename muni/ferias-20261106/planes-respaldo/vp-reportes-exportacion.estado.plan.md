# Plan reescrito: correcciones de revisión para reportes

## Diagnóstico

El worktree está limpio en `HEAD=a4f9407`. Las tareas originales de implementación ya están presentes y no deben rehacerse:

- Núcleo de reportes: `app/src/lib/reporteVentas.js:17-25,154-179,349-353`; pruebas en `app/tests/unit/reporteVentas.test.js`.
- Exportación y minimización: `app/src/lib/reporteExportacion.js:98-153,242-273`; copia compartida configurada en `app/functions/scripts/copiarCompartido.mjs:12`.
- Funciones servidor/XLSX: `app/functions/src/reportes/reportes.js:55-188`, `nucleo.js:91-102`, `xlsx.js:174-196`.
- Cliente y pantalla: `app/src/lib/ventaServidorCliente.js:24-37`, `app/src/components/Reportes.jsx:32-59,354-495`.
- Las correcciones de `exists()`, orden de ferias, limpieza de contacto, `llamable` y fallback `tenantId` ya están aplicadas en los commits `2eca06e`, `53b4245`, `15a4f5a`.

Pendientes confirmados por `revision-3.md`:

1. `app/src/lib/reporteVentas.js:173` acepta `venta.rutParcial` sin comprobar que sea parcial; un RUT completo puede terminar en `hojaDetalle`.
2. `[REPETIDO]` `app/tests/unit/cabeceras.test.js:112-139` fue alterado para ocultar que `/reportes/**` no tiene bloque propio.
3. `app/tests/reglas/reportesExportacion.rules.test.js:30` siempre usa `e.db("admin")`, por lo que no prueba los demás roles.
4. No existe evidencia de navegador para escritorio/móvil, claro/oscuro, teclado y capturas. La revisión lo marca en `/home/cesar/.local/state/minimax-arquitecto/vp-reportes-20261106-ee3706252fad/vp-reportes-exportacion/revision-3.md:1-4`.

No se leyeron credenciales, `.env`, llaves, certificados ni archivos SOPS.

## Patrones de diseño (Refactoring Guru)

**No**: las correcciones son validaciones puntuales y pruebas de cobertura; añadir Strategy, Factory u otro patrón aumentaría la complejidad sin resolver variantes independientes.

## Cambios al plan

El plan anterior prohibía modificar `app/firebase.json`, pero también exigía restaurar `cabeceras.test.js` al estado base. Con `app/src/pages/reportes.astro` presente, el test base exige que exista `/reportes/**`; ambas condiciones son incompatibles.

Se cambia únicamente esa restricción: se permite agregar el bloque explícito `/reportes/**` en `app/firebase.json`, copiando exactamente las cabeceras del bloque existente `/historial/**`. No se modifica ningún criterio funcional ni se relajan pruebas.

## Tarea 1: Rechazar RUT completo en `rutParcial` `[PENDIENTE]`

**Archivos**

- Modificar `app/src/lib/reporteVentas.js:155-179`.
- Crear `app/tests/unit/reporteVentasRutParcial.test.js`.

**Qué cambiar**

Agregar junto a las constantes de validación:

```js
const RUT_PARCIAL = /^\d{1,3}(?:\.\d{3})*\.\*\*\*-[0-9K]$/i;
```

Dentro de `construirFila`, antes del `return`:

```js
const parcialGuardado = typeof venta.rutParcial === "string"
  && RUT_PARCIAL.test(venta.rutParcial)
  ? venta.rutParcial
  : "";
const parcialCalculado = rutParcial(unido.rutId) || (rut.ok ? rutParcial(rut.rutId) : "");
```

Reemplazar exactamente:

```js
rutParcial: venta.rutParcial || rutParcial(unido.rutId) || (rut.ok ? rutParcial(rut.rutId) : ""),
```

por:

```js
rutParcial: parcialGuardado || parcialCalculado,
```

Nunca aceptar como parcial una cadena sin `***`.

**Test completo**

```js
import { describe, it, expect } from "vitest";
import { filaDesdePuesto } from "../../src/lib/reporteVentas.js";

describe("RUT parcial de reportes", () => {
  it("descarta un rutParcial que contiene el RUT completo y lo recalcula", () => {
    const fila = filaDesdePuesto({
      id: "molino_7",
      coleccion: "puestos",
      comprador: null,
      datos: {
        numero: 7,
        sector: "Sector Molino",
        estado: "vendido",
        venta: {
          cupoFecha: "2026-11-02",
          tipoProcedencia: "Comuna",
          giro: "Bazar",
          usuarioVenta: "Vendedora Uno",
          montoVenta: 5000,
          pagado: true,
          nombrePersona: "Persona Sintética",
          rutParcial: "12.345.678-5",
          rut: "12.345.678-5",
        },
      },
    });

    expect(fila.rutParcial).toBe("12.345.***-5");
    expect(JSON.stringify(fila)).not.toContain("12.345.678-5");
  });
});
```

**Verificación**

```bash
cd app && npx vitest run tests/unit/reporteVentasRutParcial.test.js --reporter=dot
```

Salida esperada:

```text
1 passed
```

**Criterios de aceptación**

- Un `venta.rutParcial` completo nunca aparece en la fila ni en la exportación.
- Un parcial válido con `***` se conserva.
- El RUT se recalcula desde `rutId` o desde un `rut` validado.
- `app/tests/unit/reporteVentas.test.js` continúa pasando sin modificaciones.

## Tarea 2: Restaurar la prueba de cabeceras y declarar `/reportes/**` `[REPETIDO]`

**Archivos**

- Modificar `app/tests/unit/cabeceras.test.js:112-139`.
- Modificar `app/firebase.json`, agregando un bloque explícito para `/reportes/**`.

**Qué cambiar, paso a paso**

1. Restaurar el bloque de `cabeceras.test.js` al estado base, reemplazando la prueba actual por:

```js
it("toda página de la app (menos el formulario) tiene X-Frame-Options", () => {
  const paginas = readdirSync(new URL("../../src/pages", import.meta.url)).filter((archivo) =>
    archivo.endsWith(".astro"),
  );
  expect(paginas.length).toBeGreaterThan(0);
  for (const pagina of paginas) {
    if (pagina === "inscripcion.astro") continue; // va embebido: sin XFO
    // index.astro es la raíz (y el index); el resto, una carpeta con su nombre.
    if (pagina === "index.astro") {
      expect(sourcesConXfo()).toContain("/");
      expect(sourcesConXfo()).toContain("/index.html");
      continue;
    }
    const source = `/${pagina.replace(".astro", "")}/**`;
    expect(sourcesConXfo()).toContain(source);
  }
});
```

2. En `app/firebase.json`, copiar literalmente el objeto de `"/historial/**"` y cambiar solamente su propiedad `source`:

```json
{
  "source": "/reportes/**",
  "headers": [
    {
      "key": "Content-Security-Policy",
      "value": "copiar literalmente el valor actual de app/firebase.json:258"
    },
    {
      "key": "X-Frame-Options",
      "value": "DENY"
    }
  ]
}
```

No reescribir ni simplificar la CSP. El valor debe ser byte a byte igual al de `app/firebase.json:258`.

3. Insertar el objeto inmediatamente después del bloque general `"/!(inscripcion)/**"` y antes de los bloques específicos de páginas.

**Prueba TDD**

Rojo, después de restaurar el test y antes de agregar el bloque:

```bash
cd app && npx vitest run tests/unit/cabeceras.test.js --reporter=dot
```

Salida esperada: fallo indicando que falta `"/reportes/**"`.

Verde, después de agregar el bloque:

```bash
cd app && npx vitest run tests/unit/cabeceras.test.js --reporter=dot
```

Salida esperada:

```text
Test Files  1 passed
```

Comprobación de que el test quedó restaurado:

```bash
git diff --exit-code 12d0984 -- app/tests/unit/cabeceras.test.js
```

Salida esperada: sin salida y código `0`.

**Criterios de aceptación**

- `cabeceras.test.js` no contiene la relajación de las líneas 112-139.
- `/reportes/` recibe `X-Frame-Options: DENY`.
- `/reportes/` recibe `frame-ancestors 'none'`.
- No se cambia ninguna otra prueba existente.
- La CSP de `/reportes/**` es idéntica a la de `/historial/**`.

## Tarea 3: Probar reglas con cada rol `[PENDIENTE]`

**Archivos**

- Modificar `app/tests/reglas/reportesExportacion.rules.test.js:30`.

**Qué cambiar**

Reemplazar exactamente:

```js
await assertFails(addDoc(collection(e.db("admin"), "historial"), registro(uid, "reporte_exportado")));
```

por:

```js
await assertFails(addDoc(collection(e.db(uid), "historial"), registro(uid, "reporte_exportado")));
```

La colección, el UID de autenticación y `registro(uid, ...)` deben usar el mismo `uid` de cada iteración.

**Test completo resultante**

```js
import { describe, it, beforeAll, afterAll } from "vitest";
import { addDoc, collection, doc, getDoc, setDoc, serverTimestamp } from "firebase/firestore";
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { crearEntorno } from "../helpers/cierre.js";

let e;

const registro = (uid, tipo) => ({
  tipo,
  descripcion: "Exportación",
  usuarioEmail: `${uid}@prueba.invalid`,
  usuarioNombre: "Nombre",
  timestamp: serverTimestamp(),
  detalles: {
    filas: 1,
    filtro: "resumen|csv|2026-11-01|2026-11-30|sin_contacto",
  },
});

describe("reportes: lo que escribe la función no lo escribe el navegador", () => {
  beforeAll(async () => {
    e = await crearEntorno("reportes-exportacion");
  });

  afterAll(async () => {
    await e.env.cleanup();
  });

  it("nadie lee ni escribe limites_exportacion desde el cliente", async () => {
    await e.limpiar();
    await e.sembrar({ "limites_exportacion/admin": { marcas: [1] } });

    for (const uid of ["dev", "admin", "alcalde", "vend"]) {
      await assertFails(getDoc(doc(e.db(uid), "limites_exportacion", "admin")));
      await assertFails(setDoc(doc(e.db(uid), "limites_exportacion", uid), { marcas: [] }));
    }
  });

  it("ningún rol deja en la bitácora un reporte_exportado", async () => {
    await e.limpiar();

    await assertSucceeds(
      addDoc(
        collection(e.db("admin"), "historial"),
        registro("admin", "historial_exportado"),
      ),
    );

    for (const uid of ["dev", "admin", "alcalde"]) {
      await assertFails(
        addDoc(
          collection(e.db(uid), "historial"),
          registro(uid, "reporte_exportado"),
        ),
      );
    }
  });
});
```

**Verificación**

```bash
cd app && npx --yes firebase-tools@15.34.0 emulators:exec \
  --config firebase.test.json \
  --only firestore \
  --project demo-venta-puestos \
  "npx vitest run tests/reglas/reportesExportacion.rules.test.js --no-file-parallelism"
```

Salida esperada:

```text
Test Files  1 passed
Tests       2 passed
```

**Criterios de aceptación**

- Se ejecutan realmente las identidades `dev`, `admin`, `alcalde` y `vend`.
- Ningún cliente puede leer/escribir `limites_exportacion`.
- Ningún rol puede crear `reporte_exportado` desde Firestore.
- `historial_exportado` continúa permitido para `admin`.

## Tarea 4: Registrar evidencia de navegador `[PENDIENTE]`

**Archivos**

No crear archivos versionados. Crear únicamente, fuera del repo:

- `/tmp/claude-1000/vp-reportes-exportacion/browser-reportes/reportes-desktop-claro.png`
- `/tmp/claude-1000/vp-reportes-exportacion/browser-reportes/reportes-desktop-oscuro.png`
- `/tmp/claude-1000/vp-reportes-exportacion/browser-reportes/reportes-mobile-claro.png`
- `/tmp/claude-1000/vp-reportes-exportacion/browser-reportes/reportes-mobile-oscuro.png`
- La evidencia debe quedar registrada por el verificador en `verificacion.txt`.

**Recorrido exacto**

1. Construir la aplicación:

```bash
cd app && PUBLIC_USAR_EMULADORES=true npm run build
```

2. Servir `app/dist` mediante el emulador de Hosting.
3. Abrir:

```text
http://127.0.0.1:5055/reportes/?feria=f1
```

4. Usar datos sintéticos del emulador.
5. Verificar en Chromium:
   - escritorio `1440x900`, claro;
   - escritorio `1440x900`, oscuro;
   - móvil `390x844`, claro;
   - móvil `390x844`, oscuro.
6. Recorrer con Tab desde Feria, fechas y “Ver reporte” hasta agrupación, gráfico y exportación.
7. Enviar el formulario de exportación sin motivo y confirmar que `aria-invalid="true"` y `aria-describedby` apuntan al mensaje visible.
8. En móvil, enfocar la región de la tabla y desplazarla horizontalmente sin desbordar el documento.
9. Guardar las cuatro capturas fuera del repositorio y registrar estas líneas exactas en `verificacion.txt`:

```text
REPORTES_BROWSER|viewport=1440x900|tema=claro|captura=reportes-desktop-claro.png|resultado=OK
REPORTES_BROWSER|viewport=1440x900|tema=oscuro|captura=reportes-desktop-oscuro.png|resultado=OK
REPORTES_BROWSER|viewport=390x844|tema=claro|captura=reportes-mobile-claro.png|resultado=OK
REPORTES_BROWSER|viewport=390x844|tema=oscuro|captura=reportes-mobile-oscuro.png|resultado=OK
REPORTES_BROWSER|teclado|tab-order=filtros>ver-reporte>agrupacion>grafico>exportacion|resultado=OK
REPORTES_BROWSER|a11y|aria-invalid-describedby=OK|tabla-scroll-focusable=OK|resultado=OK
```

**Test completo de evidencia**

```bash
set -euo pipefail

evidencia_dir=/tmp/claude-1000/vp-reportes-exportacion/browser-reportes
evidencia_log=/tmp/claude-1000/vp-reportes-exportacion/verificacion.txt

for captura in \
  reportes-desktop-claro.png \
  reportes-desktop-oscuro.png \
  reportes-mobile-claro.png \
  reportes-mobile-oscuro.png
do
  test -s "$evidencia_dir/$captura"
  file "$evidencia_dir/$captura" | grep -F "PNG image data" >/dev/null
done

for marca in \
  "REPORTES_BROWSER|viewport=1440x900|tema=claro|captura=reportes-desktop-claro.png|resultado=OK" \
  "REPORTES_BROWSER|viewport=1440x900|tema=oscuro|captura=reportes-desktop-oscuro.png|resultado=OK" \
  "REPORTES_BROWSER|viewport=390x844|tema=claro|captura=reportes-mobile-claro.png|resultado=OK" \
  "REPORTES_BROWSER|viewport=390x844|tema=oscuro|captura=reportes-mobile-oscuro.png|resultado=OK" \
  "REPORTES_BROWSER|teclado|tab-order=filtros>ver-reporte>agrupacion>grafico>exportacion|resultado=OK" \
  "REPORTES_BROWSER|a11y|aria-invalid-describedby=OK|tabla-scroll-focusable=OK|resultado=OK"
do
  grep -Fqx "$marca" "$evidencia_log"
done

printf '%s\n' "BROWSER_REPORTES_OK"
```

**Verificación**

La salida esperada es:

```text
BROWSER_REPORTES_OK
```

**Criterios de aceptación**

- Existen cuatro capturas PNG, fuera del repositorio.
- `verificacion.txt` contiene las seis marcas exactas.
- El recorrido funciona en escritorio y móvil, claro y oscuro.
- El teclado alcanza todos los controles de reportes.
- Los mensajes de error están ligados a sus controles.
- La tabla sigue siendo usable con desplazamiento horizontal.
- Si alguna comprobación falla, modificar únicamente `app/src/components/Reportes.jsx` y su prueba específica; no ocultar el fallo en `verificacion.txt`.

## Fuera de alcance

- No rehacer las tareas originales ya implementadas en los commits `418bbca`, `4890f14`, `8885ba1`, `26c60ae` y `9b1e7c4`.
- No tocar `app/firestore.rules`.
- No agregar dependencias npm ni modificar lockfiles.
- No modificar `app/firebase.json` fuera del bloque `/reportes/**` de la Tarea 2.
- No debilitar ni eliminar pruebas existentes.
- No cambiar la exportación CSV/PDF histórica del Dashboard.
- No ampliar reportes a inscripciones, multi-feria, correo programado o almacenamiento externo.
- No desplegar funciones ni activar Blaze.
- No leer, imprimir, copiar ni registrar secretos o datos reales de personas.
- No versionar capturas, logs del emulador ni `verificacion.txt`.

PLAN_LISTO
# Plan reescrito: correcciones de revisión para reportes

## Diagnóstico

El worktree está limpio en `HEAD=a4f9407`. Las tareas originales de implementación ya están presentes y no deben rehacerse:

- Núcleo de reportes: `app/src/lib/reporteVentas.js:17-25,154-179,349-353`; pruebas en `app/tests/unit/reporteVentas.test.js`.
- Exportación y minimización: `app/src/lib/reporteExportacion.js:98-153,242-273`; copia compartida configurada en `app/functions/scripts/copiarCompartido.mjs:12`.
- Funciones servidor/XLSX: `app/functions/src/reportes/reportes.js:55-188`, `nucleo.js:91-102`, `xlsx.js:174-196`.
- Cliente y pantalla: `app/src/lib/ventaServidorCliente.js:24-37`, `app/src/components/Reportes.jsx:32-59,354-495`.
- Las correcciones de `exists()`, orden de ferias, limpieza de contacto, `llamable` y fallback `tenantId` ya están aplicadas en los commits `2eca06e`, `53b4245`, `15a4f5a`.

Pendientes confirmados por `revision-3.md`:

1. `app/src/lib/reporteVentas.js:173` acepta `venta.rutParcial` sin comprobar que sea parcial; un RUT completo puede terminar en `hojaDetalle`.
2. `[REPETIDO]` `app/tests/unit/cabeceras.test.js:112-139` fue alterado para ocultar que `/reportes/**` no tiene bloque propio.
3. `app/tests/reglas/reportesExportacion.rules.test.js:30` siempre usa `e.db("admin")`, por lo que no prueba los demás roles.
4. No existe evidencia de navegador para escritorio/móvil, claro/oscuro, teclado y capturas. La revisión lo marca en `/home/cesar/.local/state/minimax-arquitecto/vp-reportes-20261106-ee3706252fad/vp-reportes-exportacion/revision-3.md:1-4`.

No se leyeron credenciales, `.env`, llaves, certificados ni archivos SOPS.

## Patrones de diseño (Refactoring Guru)

**No**: las correcciones son validaciones puntuales y pruebas de cobertura; añadir Strategy, Factory u otro patrón aumentaría la complejidad sin resolver variantes independientes.

## Cambios al plan

El plan anterior prohibía modificar `app/firebase.json`, pero también exigía restaurar `cabeceras.test.js` al estado base. Con `app/src/pages/reportes.astro` presente, el test base exige que exista `/reportes/**`; ambas condiciones son incompatibles.

Se cambia únicamente esa restricción: se permite agregar el bloque explícito `/reportes/**` en `app/firebase.json`, copiando exactamente las cabeceras del bloque existente `/historial/**`. No se modifica ningún criterio funcional ni se relajan pruebas.

## Tarea 1: Rechazar RUT completo en `rutParcial` `[PENDIENTE]`

**Archivos**

- Modificar `app/src/lib/reporteVentas.js:155-179`.
- Crear `app/tests/unit/reporteVentasRutParcial.test.js`.

**Qué cambiar**

Agregar junto a las constantes de validación:

```js
const RUT_PARCIAL = /^\d{1,3}(?:\.\d{3})*\.\*\*\*-[0-9K]$/i;
```

Dentro de `construirFila`, antes del `return`:

```js
const parcialGuardado = typeof venta.rutParcial === "string"
  && RUT_PARCIAL.test(venta.rutParcial)
  ? venta.rutParcial
  : "";
const parcialCalculado = rutParcial(unido.rutId) || (rut.ok ? rutParcial(rut.rutId) : "");
```

Reemplazar exactamente:

```js
rutParcial: venta.rutParcial || rutParcial(unido.rutId) || (rut.ok ? rutParcial(rut.rutId) : ""),
```

por:

```js
rutParcial: parcialGuardado || parcialCalculado,
```

Nunca aceptar como parcial una cadena sin `***`.

**Test completo**

```js
import { describe, it, expect } from "vitest";
import { filaDesdePuesto } from "../../src/lib/reporteVentas.js";

describe("RUT parcial de reportes", () => {
  it("descarta un rutParcial que contiene el RUT completo y lo recalcula", () => {
    const fila = filaDesdePuesto({
      id: "molino_7",
      coleccion: "puestos",
      comprador: null,
      datos: {
        numero: 7,
        sector: "Sector Molino",
        estado: "vendido",
        venta: {
          cupoFecha: "2026-11-02",
          tipoProcedencia: "Comuna",
          giro: "Bazar",
          usuarioVenta: "Vendedora Uno",
          montoVenta: 5000,
          pagado: true,
          nombrePersona: "Persona Sintética",
          rutParcial: "12.345.678-5",
          rut: "12.345.678-5",
        },
      },
    });

    expect(fila.rutParcial).toBe("12.345.***-5");
    expect(JSON.stringify(fila)).not.toContain("12.345.678-5");
  });
});
```

**Verificación**

```bash
cd app && npx vitest run tests/unit/reporteVentasRutParcial.test.js --reporter=dot
```

Salida esperada:

```text
1 passed
```

**Criterios de aceptación**

- Un `venta.rutParcial` completo nunca aparece en la fila ni en la exportación.
- Un parcial válido con `***` se conserva.
- El RUT se recalcula desde `rutId` o desde un `rut` validado.
- `app/tests/unit/reporteVentas.test.js` continúa pasando sin modificaciones.

## Tarea 2: Restaurar la prueba de cabeceras y declarar `/reportes/**` `[REPETIDO]`

**Archivos**

- Modificar `app/tests/unit/cabeceras.test.js:112-139`.
- Modificar `app/firebase.json`, agregando un bloque explícito para `/reportes/**`.

**Qué cambiar, paso a paso**

1. Restaurar el bloque de `cabeceras.test.js` al estado base, reemplazando la prueba actual por:

```js
it("toda página de la app (menos el formulario) tiene X-Frame-Options", () => {
  const paginas = readdirSync(new URL("../../src/pages", import.meta.url)).filter((archivo) =>
    archivo.endsWith(".astro"),
  );
  expect(paginas.length).toBeGreaterThan(0);
  for (const pagina of paginas) {
    if (pagina === "inscripcion.astro") continue; // va embebido: sin XFO
    // index.astro es la raíz (y el index); el resto, una carpeta con su nombre.
    if (pagina === "index.astro") {
      expect(sourcesConXfo()).toContain("/");
      expect(sourcesConXfo()).toContain("/index.html");
      continue;
    }
    const source = `/${pagina.replace(".astro", "")}/**`;
    expect(sourcesConXfo()).toContain(source);
  }
});
```

2. En `app/firebase.json`, copiar literalmente el objeto de `"/historial/**"` y cambiar solamente su propiedad `source`:

```json
{
  "source": "/reportes/**",
  "headers": [
    {
      "key": "Content-Security-Policy",
      "value": "copiar literalmente el valor actual de app/firebase.json:258"
    },
    {
      "key": "X-Frame-Options",
      "value": "DENY"
    }
  ]
}
```

No reescribir ni simplificar la CSP. El valor debe ser byte a byte igual al de `app/firebase.json:258`.

3. Insertar el objeto inmediatamente después del bloque general `"/!(inscripcion)/**"` y antes de los bloques específicos de páginas.

**Prueba TDD**

Rojo, después de restaurar el test y antes de agregar el bloque:

```bash
cd app && npx vitest run tests/unit/cabeceras.test.js --reporter=dot
```

Salida esperada: fallo indicando que falta `"/reportes/**"`.

Verde, después de agregar el bloque:

```bash
cd app && npx vitest run tests/unit/cabeceras.test.js --reporter=dot
```

Salida esperada:

```text
Test Files  1 passed
```

Comprobación de que el test quedó restaurado:

```bash
git diff --exit-code 12d0984 -- app/tests/unit/cabeceras.test.js
```

Salida esperada: sin salida y código `0`.

**Criterios de aceptación**

- `cabeceras.test.js` no contiene la relajación de las líneas 112-139.
- `/reportes/` recibe `X-Frame-Options: DENY`.
- `/reportes/` recibe `frame-ancestors 'none'`.
- No se cambia ninguna otra prueba existente.
- La CSP de `/reportes/**` es idéntica a la de `/historial/**`.

## Tarea 3: Probar reglas con cada rol `[PENDIENTE]`

**Archivos**

- Modificar `app/tests/reglas/reportesExportacion.rules.test.js:30`.

**Qué cambiar**

Reemplazar exactamente:

```js
await assertFails(addDoc(collection(e.db("admin"), "historial"), registro(uid, "reporte_exportado")));
```

por:

```js
await assertFails(addDoc(collection(e.db(uid), "historial"), registro(uid, "reporte_exportado")));
```

La colección, el UID de autenticación y `registro(uid, ...)` deben usar el mismo `uid` de cada iteración.

**Test completo resultante**

```js
import { describe, it, beforeAll, afterAll } from "vitest";
import { addDoc, collection, doc, getDoc, setDoc, serverTimestamp } from "firebase/firestore";
import { assertFails, assertSucceeds } from "@firebase/rules-unit-testing";
import { crearEntorno } from "../helpers/cierre.js";

let e;

const registro = (uid, tipo) => ({
  tipo,
  descripcion: "Exportación",
  usuarioEmail: `${uid}@prueba.invalid`,
  usuarioNombre: "Nombre",
  timestamp: serverTimestamp(),
  detalles: {
    filas: 1,
    filtro: "resumen|csv|2026-11-01|2026-11-30|sin_contacto",
  },
});

describe("reportes: lo que escribe la función no lo escribe el navegador", () => {
  beforeAll(async () => {
    e = await crearEntorno("reportes-exportacion");
  });

  afterAll(async () => {
    await e.env.cleanup();
  });

  it("nadie lee ni escribe limites_exportacion desde el cliente", async () => {
    await e.limpiar();
    await e.sembrar({ "limites_exportacion/admin": { marcas: [1] } });

    for (const uid of ["dev", "admin", "alcalde", "vend"]) {
      await assertFails(getDoc(doc(e.db(uid), "limites_exportacion", "admin")));
      await assertFails(setDoc(doc(e.db(uid), "limites_exportacion", uid), { marcas: [] }));
    }
  });

  it("ningún rol deja en la bitácora un reporte_exportado", async () => {
    await e.limpiar();

    await assertSucceeds(
      addDoc(
        collection(e.db("admin"), "historial"),
        registro("admin", "historial_exportado"),
      ),
    );

    for (const uid of ["dev", "admin", "alcalde"]) {
      await assertFails(
        addDoc(
          collection(e.db(uid), "historial"),
          registro(uid, "reporte_exportado"),
        ),
      );
    }
  });
});
```

**Verificación**

```bash
cd app && npx --yes firebase-tools@15.34.0 emulators:exec \
  --config firebase.test.json \
  --only firestore \
  --project demo-venta-puestos \
  "npx vitest run tests/reglas/reportesExportacion.rules.test.js --no-file-parallelism"
```

Salida esperada:

```text
Test Files  1 passed
Tests       2 passed
```

**Criterios de aceptación**

- Se ejecutan realmente las identidades `dev`, `admin`, `alcalde` y `vend`.
- Ningún cliente puede leer/escribir `limites_exportacion`.
- Ningún rol puede crear `reporte_exportado` desde Firestore.
- `historial_exportado` continúa permitido para `admin`.

## Tarea 4: Registrar evidencia de navegador `[PENDIENTE]`

**Archivos**

No crear archivos versionados. Crear únicamente, fuera del repo:

- `/tmp/claude-1000/vp-reportes-exportacion/browser-reportes/reportes-desktop-claro.png`
- `/tmp/claude-1000/vp-reportes-exportacion/browser-reportes/reportes-desktop-oscuro.png`
- `/tmp/claude-1000/vp-reportes-exportacion/browser-reportes/reportes-mobile-claro.png`
- `/tmp/claude-1000/vp-reportes-exportacion/browser-reportes/reportes-mobile-oscuro.png`
- La evidencia debe quedar registrada por el verificador en `verificacion.txt`.

**Recorrido exacto**

1. Construir la aplicación:

```bash
cd app && PUBLIC_USAR_EMULADORES=true npm run build
```

2. Servir `app/dist` mediante el emulador de Hosting.
3. Abrir:

```text
http://127.0.0.1:5055/reportes/?feria=f1
```

4. Usar datos sintéticos del emulador.
5. Verificar en Chromium:
   - escritorio `1440x900`, claro;
   - escritorio `1440x900`, oscuro;
   - móvil `390x844`, claro;
   - móvil `390x844`, oscuro.
6. Recorrer con Tab desde Feria, fechas y “Ver reporte” hasta agrupación, gráfico y exportación.
7. Enviar el formulario de exportación sin motivo y confirmar que `aria-invalid="true"` y `aria-describedby` apuntan al mensaje visible.
8. En móvil, enfocar la región de la tabla y desplazarla horizontalmente sin desbordar el documento.
9. Guardar las cuatro capturas fuera del repositorio y registrar estas líneas exactas en `verificacion.txt`:

```text
REPORTES_BROWSER|viewport=1440x900|tema=claro|captura=reportes-desktop-claro.png|resultado=OK
REPORTES_BROWSER|viewport=1440x900|tema=oscuro|captura=reportes-desktop-oscuro.png|resultado=OK
REPORTES_BROWSER|viewport=390x844|tema=claro|captura=reportes-mobile-claro.png|resultado=OK
REPORTES_BROWSER|viewport=390x844|tema=oscuro|captura=reportes-mobile-oscuro.png|resultado=OK
REPORTES_BROWSER|teclado|tab-order=filtros>ver-reporte>agrupacion>grafico>exportacion|resultado=OK
REPORTES_BROWSER|a11y|aria-invalid-describedby=OK|tabla-scroll-focusable=OK|resultado=OK
```

**Test completo de evidencia**

```bash
set -euo pipefail

evidencia_dir=/tmp/claude-1000/vp-reportes-exportacion/browser-reportes
evidencia_log=/tmp/claude-1000/vp-reportes-exportacion/verificacion.txt

for captura in \
  reportes-desktop-claro.png \
  reportes-desktop-oscuro.png \
  reportes-mobile-claro.png \
  reportes-mobile-oscuro.png
do
  test -s "$evidencia_dir/$captura"
  file "$evidencia_dir/$captura" | grep -F "PNG image data" >/dev/null
done

for marca in \
  "REPORTES_BROWSER|viewport=1440x900|tema=claro|captura=reportes-desktop-claro.png|resultado=OK" \
  "REPORTES_BROWSER|viewport=1440x900|tema=oscuro|captura=reportes-desktop-oscuro.png|resultado=OK" \
  "REPORTES_BROWSER|viewport=390x844|tema=claro|captura=reportes-mobile-claro.png|resultado=OK" \
  "REPORTES_BROWSER|viewport=390x844|tema=oscuro|captura=reportes-mobile-oscuro.png|resultado=OK" \
  "REPORTES_BROWSER|teclado|tab-order=filtros>ver-reporte>agrupacion>grafico>exportacion|resultado=OK" \
  "REPORTES_BROWSER|a11y|aria-invalid-describedby=OK|tabla-scroll-focusable=OK|resultado=OK"
do
  grep -Fqx "$marca" "$evidencia_log"
done

printf '%s\n' "BROWSER_REPORTES_OK"
```

**Verificación**

La salida esperada es:

```text
BROWSER_REPORTES_OK
```

**Criterios de aceptación**

- Existen cuatro capturas PNG, fuera del repositorio.
- `verificacion.txt` contiene las seis marcas exactas.
- El recorrido funciona en escritorio y móvil, claro y oscuro.
- El teclado alcanza todos los controles de reportes.
- Los mensajes de error están ligados a sus controles.
- La tabla sigue siendo usable con desplazamiento horizontal.
- Si alguna comprobación falla, modificar únicamente `app/src/components/Reportes.jsx` y su prueba específica; no ocultar el fallo en `verificacion.txt`.

## Fuera de alcance

- No rehacer las tareas originales ya implementadas en los commits `418bbca`, `4890f14`, `8885ba1`, `26c60ae` y `9b1e7c4`.
- No tocar `app/firestore.rules`.
- No agregar dependencias npm ni modificar lockfiles.
- No modificar `app/firebase.json` fuera del bloque `/reportes/**` de la Tarea 2.
- No debilitar ni eliminar pruebas existentes.
- No cambiar la exportación CSV/PDF histórica del Dashboard.
- No ampliar reportes a inscripciones, multi-feria, correo programado o almacenamiento externo.
- No desplegar funciones ni activar Blaze.
- No leer, imprimir, copiar ni registrar secretos o datos reales de personas.
- No versionar capturas, logs del emulador ni `verificacion.txt`.

PLAN_LISTO
