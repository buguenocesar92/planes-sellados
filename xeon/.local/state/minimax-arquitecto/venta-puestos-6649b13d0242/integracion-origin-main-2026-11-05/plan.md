## Diagnóstico

- `sesion` no está instalado. Las comprobaciones Git sí se ejecutaron: árbol limpio, rama `bugfix/minimax-cve-2026-10-27`, worktrees concurrentes preservados. No se editará ni se cambiará de rama en la raíz compartida.
- La rama local parte de `160e15b` y tiene 117 commits propios; `origin/main` tiene 416 commits no presentes localmente. El `git merge-tree` real detecta 59 colisiones de dos lados, no 42: 28 “changed in both” y 31 “added in both”. La cifra de la sesión quedó desactualizada.
- `origin/main` elimina `app/src/lib/precioPuesto.js`, mientras la rama local lo modificó para la matriz oficial. La implementación local contiene el resolver dinámico y el bloqueo de ventas sin precio en `app/src/lib/precioPuesto.js:19-24,32-49,84-116,147-164`; el código publicado contiene el contrato S26 en `app/src/lib/precioVenta.js`, usado por ventas, comprobantes e historial. Deben quedar ambos contratos mediante un único resolver, no dos algoritmos.
- El motor oficial ya está en `app/src/lib/precioDinamicoFeria.js:199-220,258-368`: prioridad, especificidad, ambigüedad, `null` como “no aplica” y normalización de reglas. La integración debe conservar sus 39 reglas, tres procedencias y categorías.
- `GestionPuestos` ejecuta actualmente el guardado protegido por precio en `app/src/components/GestionPuestos.jsx:1443-1555`. `VoucherModal` todavía estima importes en `app/src/components/VoucherModal.jsx:148-155`; el contrato publicado exige que comprobantes e historial usen únicamente importes registrados.
- La feria inactiva ya se rechaza con comparación estricta en `app/src/lib/cupoDiario.js:26-33`; las reglas también exigen `activa == true` para vender en `app/firestore.rules:169-179`. Deben conservarse además los cambios publicados de `GestionFerias` y `GestionPuestos`, que cierran reservas y hacen que el servidor sea la autoridad.
- La autenticación local contiene persistencia de sesión, MFA, revocación, vigilancia de inactividad y limpieza por UID en `app/src/hooks/useAuth.js:34-232` y `app/src/components/AuthGuard.jsx:331-414`. No debe sustituirse por la variante antigua de `origin/main`; solo deben incorporarse sus mejoras de auditoría y accesibilidad.
- La configuración de dependencias local aún declara `@grpc/grpc-js` 1.13.6 y no fuerza Vite 6.4.5 en `app/package.json`; `origin/main` contiene los cierres publicados `d41bc07` y `f6ef559`. La resolución final debe conservar Vite 6.4.5 y grpc-js 1.14.6 en sus respectivos locks.
- `seed/seed.mjs:188-287` contiene las ferias y la matriz oficial, incluyendo `activa: true`; `seed/lib/fichasPersonas.mjs:45-64` contiene agrupación local por feria/RUT. Debe incorporarse la auditoría de población de `origin/main` sin imprimir PII.
- No se encontró archivo de crítica o revisión anterior versionado. El comando `claude-arquitecto.sh` no está instalado; la regla del patrón se verificó contra la página oficial enlazada abajo.

## Patrones de diseño (Refactoring Guru)

**Sí**.

Patrón: **Adapter**.

Regla de conveniencia: úsalo cuando se necesita reutilizar un componente existente cuya interfaz no es compatible con el resto del código.

Aplicación: `precioVenta.js` será la interfaz canónica para ventas y comprobantes; delegará la decisión a `precioDinamicoFeria.js`. `precioPuesto.js` permanecerá como adaptador de compatibilidad para los consumidores locales de la matriz, sin duplicar reglas ni criterios.

Enlace oficial: [Adapter — Refactoring.Guru](https://refactoring.guru/design-patterns/adapter)

## Tarea 1: Integrar infraestructura, dependencias y CI

Archivos exactos a modificar:

- `.github/workflows/ci-cd.yml`
- `.gitignore`
- `README.md`
- `app/firebase.json`
- `app/package.json`
- `app/package-lock.json`
- `app/scripts/verificarBundle.mjs`
- `app/tests/unit/ci.test.js`
- `app/tests/unit/dependencias.test.js`
- `app/tests/unit/verificarBundle.test.js`
- `docs/ci-y-despliegue.md`
- `docs/deploy-produccion.md`
- `docs/re/2026-10-15-reverse-engineering-bundles.md`
- `seed/package.json`
- `seed/package-lock.json`, si existe en el árbol

Qué cambiar:

- Resolver los conflictos conservando simultáneamente:
  - triggers publicados para `main` y `develop`;
  - aislamiento local de runners y limpieza del workspace;
  - `persist-credentials: false`;
  - acciones fijadas a SHA;
  - separación de jobs de test, build y deploy;
  - nombres de variables `PUBLIC_*` sin imprimir valores.
- En `app/package.json` mantener exactamente:
  - `overrides.vite = "6.4.5"`;
  - `overrides.dompurify >= 3.4.17`;
  - `overrides.rollup >= 4.65.1`;
  - `overrides.postcss-selector-parser >= 6.1.5`;
  - engine Node `>=22.22.2`, si es el contrato de `origin/main`.
- En `seed/package.json` fijar `overrides["@grpc/grpc-js"] = "1.14.6"`.
- Regenerar ambos locks con npm; no editar versiones transitivas manualmente.
- Mantener en `verificarBundle.mjs` la política de informar solo presencia/nombres de variables `PUBLIC_API_FERIAS_URL`, `PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY` y `PUBLIC_FIREBASE_PROJECT_ID`.

Test TDD completo para `app/tests/unit/dependencias.test.js`:

```js
import { readFileSync } from "node:fs";
import { describe, expect, it } from "vitest";

const packageJson = JSON.parse(
  readFileSync(new URL("../../package.json", import.meta.url), "utf8"),
);
const lockJson = JSON.parse(
  readFileSync(new URL("../../package-lock.json", import.meta.url), "utf8"),
);

describe("dependencias de seguridad", () => {
  it("fija Vite al parche publicado", () => {
    expect(packageJson.overrides.vite).toBe("6.4.5");
    expect(lockJson.packages["node_modules/vite"].version).toBe("6.4.5");
  });

  it("mantiene los overrides mínimos de seguridad", () => {
    expect(packageJson.overrides.dompurify).toBe(">=3.4.17");
    expect(packageJson.overrides.rollup).toBe(">=4.65.1");
    expect(packageJson.overrides["postcss-selector-parser"]).toBe(">=6.1.5");
  });
});
```

Verificación exacta:

```bash
npm install --prefix app --package-lock-only --ignore-scripts
npm install --prefix seed --package-lock-only --ignore-scripts
npm --prefix app run test:unit -- tests/unit/dependencias.test.js tests/unit/ci.test.js tests/unit/verificarBundle.test.js
```

Salida esperada: proceso con código 0; todos los tests seleccionados pasan; ningún valor de variable sensible aparece en la salida.

Criterios de aceptación:

- `git diff --check` no informa errores.
- Los locks contienen Vite 6.4.5 y grpc-js 1.14.6.
- Ningún workflow usa credenciales persistentes ni imprime valores de secretos.
- Las pruebas de CI detectan regresiones de trigger, runner, aislamiento y orden test → build → deploy.

## Tarea 2: Unificar el resolver de precios y conservar la matriz oficial

Archivos exactos a crear o modificar:

- `app/src/lib/precioVenta.js` — crear desde el contrato de `origin/main`.
- `app/src/lib/precioPuesto.js`
- `app/src/lib/precioDinamicoFeria.js`
- `app/src/lib/paridad.js`
- `app/src/components/Dashboard.jsx`
- `app/src/components/GestionFerias.jsx`
- `app/src/components/GestionPuestos.jsx`
- `app/src/components/MatrizPrecios.jsx`
- `app/src/components/PresentacionGrid.jsx`
- `app/src/components/VoucherModal.jsx`
- `app/tests/unit/precioVenta.test.js`
- `app/tests/unit/precioPuesto.test.js`
- `app/tests/unit/precioDinamicoFeria.test.js`
- `app/tests/unit/precioDinamicoFeriaSinRespaldo.test.js`
- `app/tests/unit/matrizPreciosOficialCompleta.test.js`
- `app/tests/unit/matrizPreciosGenerica.test.js`
- `app/tests/unit/ventaSinPrecioBloqueada.test.js`
- `app/tests/unit/ventaSinPrecioGuardado.test.js`
- `app/tests/unit/asignacionMonto.test.js`
- `app/tests/unit/precioIntegracionMatriz.test.js`

Contratos obligatorios:

- `precioVenta(puesto, venta, feria)` debe:
  1. tomar el sector de `venta.sectorVenta || venta.sector || puesto.sector`;
  2. tomar número, giro/rubro y `venta.tipoProcedencia`;
  3. llamar a `resultadoPrecioDinamicoFeria`;
  4. devolver el precio solo si `resultado.aplica === true`;
  5. devolver `0` cuando no exista respaldo, para conservar el contrato S26 de “sin precio”.
- `precioPuestoConfigurado(puesto, feria, ventaOverride)` y `resultadoPrecioPuesto(...)` deben delegar al mismo resolver. No puede existir una segunda selección de reglas.
- `precioPuesto.js` debe conservar sus exports públicos:
  `precioPuesto`, `precioPuestoConfigurado`, `resultadoPrecioPuesto`, `armarPuestosAsignados`, `textoPrecio`, `guardarVentaConPrecio` y `MENSAJE_PUESTO_SIN_PRECIO`.
- `armarVenta` debe bloquear la escritura si `montoValido(montoVenta)` es falso.
- `totalComprobante` debe sumar únicamente `montoVenta` registrado; nunca estimar desde la matriz.
- La validación de edición de precio debe mantener exactamente:
  `/^(\d+|\d{1,3}(\.\d{3})+)$/.test(texto)`
  y aceptar únicamente enteros positivos.
- `paridad.js` debe conservar la paridad derivada de las reglas configuradas y añadir las marcas semánticas de accesibilidad de `origin/main`; no debe imponer Molino cuando existe configuración explícita.
- `Dashboard.jsx` y `VoucherModal.jsx` deben mostrar datos registrados. La matriz solo participa en una venta nueva o en una vista explícitamente estimativa.

Test TDD completo para `app/tests/unit/precioIntegracionMatriz.test.js`:

```js
import { describe, expect, it } from "vitest";
import {
  precioVenta,
  totalComprobante,
} from "../../src/lib/precioVenta.js";
import {
  precioPuestoConfigurado,
  resultadoPrecioPuesto,
} from "../../src/lib/precioPuesto.js";

const feria = {
  precios: [
    {
      sector: "A",
      numeroDesde: 1,
      numeroHasta: 10,
      giro: "artesania",
      rubro: "artesania",
      categoriaCliente: "local",
      precio: 12000,
      prioridad: 10,
    },
    {
      sector: "A",
      numeroDesde: 1,
      numeroHasta: 10,
      giro: "artesania",
      rubro: "artesania",
      categoriaCliente: "externo",
      precio: null,
      prioridad: 10,
    },
  ],
  preciosRubros: {},
};

const puesto = {
  sector: "A",
  numero: 3,
  giro: "artesania",
  rubro: "artesania",
};

describe("adaptador de precios matriz/S26", () => {
  it("usa la misma regla dinámica desde precioVenta y precioPuesto", () => {
    const venta = { tipoProcedencia: "local" };

    expect(precioVenta(puesto, venta, feria)).toBe(12000);
    expect(precioPuestoConfigurado(puesto, feria, venta)).toBe(12000);
  });

  it("distingue no aplica de una regla inexistente", () => {
    const noAplica = resultadoPrecioPuesto(
      puesto,
      feria,
      { tipoProcedencia: "externo" },
    );

    expect(noAplica.aplica).toBe(false);
    expect(noAplica.precio).toBeNull();
    expect(precioVenta(puesto, { tipoProcedencia: "externo" }, feria)).toBe(0);
  });

  it("no estima el comprobante con la matriz", () => {
    expect(
      totalComprobante([
        { montoVenta: 12000 },
        { montoVenta: null },
      ]),
    ).toBe(12000);
  });
});
```

Verificación exacta:

```bash
npm --prefix app run test:unit -- tests/unit/precioIntegracionMatriz.test.js tests/unit/precioVenta.test.js tests/unit/precioPuesto.test.js tests/unit/precioDinamicoFeria.test.js tests/unit/matrizPreciosOficialCompleta.test.js tests/unit/ventaSinPrecioBloqueada.test.js tests/unit/ventaSinPrecioGuardado.test.js
```

Salida esperada: código 0; todas las pruebas de precios pasan; se conserva la matriz oficial completa; una regla `precio: null` no se confunde con una regla inexistente.

Criterios de aceptación:

- No se pierde `precioPuesto.js` ni sus tests.
- No hay dos algoritmos de selección de reglas.
- La venta sin respaldo no ejecuta `updatePuesto`, `registrarVentasConCupo` ni escritura equivalente.
- El comprobante nunca introduce un importe calculado que no esté almacenado.
- Los componentes de precio compilan sin imports a módulos eliminados.

## Tarea 3: Integrar el estado de feria y las reglas Firestore

Archivos exactos a modificar:

- `app/src/lib/cupoDiario.js`
- `app/src/hooks/useFirestore.js`
- `app/src/components/GestionFerias.jsx`
- `app/src/components/GestionPuestos.jsx`
- `app/firestore.rules`
- `app/tests/helpers/cierre.js`
- `app/tests/reglas/firestore.rules.test.js`
- `app/tests/reglas/inscripciones.rules.test.js`
- `app/tests/reglas/panelVentas.rules.test.js`
- `app/tests/reglas/reservas.rules.test.js`
- `app/tests/unit/cupoDiario.test.js`
- `app/tests/unit/feriaInactiva.test.js`

Contrato exacto:

```js
feria?.activa === true
```

Solo ese valor permite ventas nuevas y reservas. `false`, `undefined`, ausencia del campo y cualquier string deben rechazar.

La actualización administrativa debe:

- usar `writeBatch`;
- guardar `{ activa: activar, updatedAt: Timestamp.now() }`;
- al desactivar, actualizar el espejo público con `{ abierta: false }`;
- al activar, no reabrir automáticamente el espejo público;
- validar de nuevo `activa === true` dentro de la transacción de `registrarVentasConCupo`.

Las reglas deben conservar la autoridad del servidor en:

- `app/firestore.rules:169-179`;
- las rutas de creación/actualización de ventas de `app/firestore.rules:423-447`;
- el espejo público de `app/firestore.rules:577-589`.

Test TDD completo para `app/tests/unit/cupoDiario.test.js`:

```js
import { describe, expect, it } from "vitest";
import { evaluarFeriaAbiertaALaVenta } from "../../src/lib/cupoDiario.js";

describe("estado de feria para ventas nuevas", () => {
  it.each([
    [undefined, false],
    [{}, false],
    [{ activa: false }, false],
    [{ activa: "true" }, false],
    [{ activa: true }, true],
  ])("acepta solo activa === true: %o", (feria, permitido) => {
    expect(evaluarFeriaAbiertaALaVenta(feria).permitido).toBe(permitido);
  });
});
```

Verificación exacta:

```bash
npm --prefix app run test:unit -- tests/unit/cupoDiario.test.js tests/unit/feriaInactiva.test.js
npm --prefix app run test:reglas
```

Salida esperada: código 0; todas las pruebas unitarias pasan; todas las pruebas de reglas pasan; los intentos de venta/reserva con feria inactiva son rechazados por cliente y servidor.

Criterios de aceptación:

- No se acepta `"true"` como booleano.
- No se reabre la inscripción pública al activar la feria.
- La decisión del servidor no depende de que el cliente haya mostrado correctamente el estado.
- `app/tests/helpers/cierre.js` conserva tanto la fecha dinámica local como la inyección opcional de reglas de `origin/main`.

## Tarea 4: Reconciliar autenticación, MFA, PII y componentes compartidos

Archivos exactos a modificar:

- `app/src/components/AuthGuard.jsx`
- `app/src/components/CodigoAutorizacionModal.jsx`
- `app/src/components/CodigoDinamicoDisplay.jsx`
- `app/src/components/GestionUsuarios.jsx`
- `app/src/components/Historial.jsx`
- `app/src/components/Inscritos.jsx`
- `app/src/hooks/useAuth.js`
- `app/src/hooks/useFirestore.js`
- `app/src/lib/apiFerias.js`
- `app/src/lib/inscritos.js`
- `app/src/lib/normasComprobante.js`
- `app/src/lib/paridad.js`
- `app/src/lib/personas.js`
- `app/src/lib/pdfPaginas.js`
- `app/tests/unit/apiFerias.test.js`
- `app/tests/unit/formularioInscripcionAppCheck.test.js`
- `app/tests/unit/historialTipos.test.js`
- `app/tests/unit/inscritos.test.js`
- `app/tests/unit/normasComprobante.test.js`
- `app/tests/unit/normasComprobanteLimites.test.js`
- `app/tests/unit/useAuthRol.test.js`
- `app/tests/unit/useAuthUid.test.js`
- `app/tests/unit/ventaFormAutollenado.test.js`

Qué cambiar:

- Mantener el retorno de `useAuth` con `sessionState`.
- Mantener persistencia de sesión, MFA, revocación, vigilancia de inactividad y limpieza por `uid`.
- Incorporar auditoría de inicio/cierre de `origin/main` sin sustituir limpieza por UID por búsquedas por nombre o correo.
- Mantener mensajes de error de autenticación sin incluir datos de identidad innecesarios.
- `notificarAsignacion` debe usar únicamente:
  `/api/v1/inscripciones/{feriaId}/notificar-asignacion`
  con cuerpo JSON:
  `{"inscripcionId":"..."}`.
  No debe incluir RUT en URL, query string ni cuerpo.
- Preservar las mejoras de accesibilidad de modales, historial, inscritos y paridad.

Test TDD completo para `app/tests/unit/apiFerias.test.js`:

```js
import { afterEach, describe, expect, it, vi } from "vitest";
import { notificarAsignacion } from "../../src/lib/apiFerias.js";

afterEach(() => {
  vi.unstubAllGlobals();
  vi.restoreAllMocks();
});

describe("notificarAsignacion", () => {
  it("envía el id de inscripción y nunca el RUT", async () => {
    const fetchMock = vi.fn().mockResolvedValue({
      ok: true,
      status: 201,
      json: async () => ({}),
    });
    vi.stubGlobal("fetch", fetchMock);

    await notificarAsignacion("feria-1", "inscripcion-9", "token-de-prueba");

    const [url, options] = fetchMock.mock.calls[0];
    expect(url).toBe(
      "/api/v1/inscripciones/feria-1/notificar-asignacion",
    );
    expect(url).not.toContain("rut");
    expect(options.body).toBe(
      JSON.stringify({ inscripcionId: "inscripcion-9" }),
    );
    expect(options.headers.Authorization).toBe("Bearer token-de-prueba");
  });
});
```

Verificación exacta:

```bash
npm --prefix app run test:unit -- tests/unit/apiFerias.test.js tests/unit/useAuthRol.test.js tests/unit/useAuthUid.test.js tests/unit/formularioInscripcionAppCheck.test.js tests/unit/historialTipos.test.js tests/unit/inscritos.test.js tests/unit/normasComprobante.test.js tests/unit/normasComprobanteLimites.test.js tests/unit/ventaFormAutollenado.test.js
```

Salida esperada: código 0; todos los tests pasan; no aparecen valores de tokens ni PII en la salida.

Criterios de aceptación:

- La sesión se identifica y limpia por UID.
- El MFA y la revocación siguen activos.
- Las funciones de autorización no se basan en datos controlados solo por el cliente.
- Las llamadas de asignación no filtran RUT.
- Los cambios de UI no rompen los tests de roles, UID, App Check, historial ni comprobantes.

## Tarea 5: Reconciliar seed, datos oficiales y auditoría de población

Archivos exactos a modificar:

- `seed/package.json`
- `seed/package-lock.json`
- `seed/seed.mjs`
- `seed/lib/fichasPersonas.mjs`
- `seed/poblar-personas.mjs`
- `seed/tests/fichasPersonas.test.mjs`

Qué cambiar:

- Conservar las ferias locales, la matriz oficial y los valores booleanos `activa`.
- Incorporar la agrupación por `feriaId` y `venta.rutId` de `origin/main`.
- Rechazar registros sin `rutId` coherente o con identificadores placeholder.
- Escribir solo los campos de contacto y `origen` definidos por el contrato de personas.
- Usar identificador de auditoría no predecible y registrar en `auditoria_poblados` únicamente metadatos operativos: feria, cantidad, estado, expiración y timestamp. Nunca guardar ni imprimir PII en la auditoría.
- Mantener la protección contra ejecución accidental sobre proyectos no permitidos y los modos de emulador existentes.
- No leer archivos `.env`, certificados, llaves ni credenciales.

Test TDD completo para `seed/tests/fichasPersonas.test.mjs`:

```js
import { describe, expect, it } from "vitest";
import { agruparFichasPorFeria } from "../lib/fichasPersonas.mjs";

describe("fichas de personas", () => {
  it("agrupa por feria y conserva solo el contrato de ficha", () => {
    const resultado = agruparFichasPorFeria([
      {
        feriaId: "feria-1",
        venta: {
          rutId: "rut-1",
          nombre: "Persona de prueba",
          email: "prueba@example.invalid",
          telefono: "+56000000000",
          puestoNumero: 4,
          origen: "venta",
          montoVenta: 999999,
        },
      },
    ]);

    const texto = JSON.stringify(resultado);

    expect(texto).toContain("feria-1");
    expect(texto).toContain("rut-1");
    expect(texto).toContain("origen");
    expect(texto).not.toContain("999999");
  });

  it("descarta fichas sin rutId", () => {
    const resultado = agruparFichasPorFeria([
      { feriaId: "feria-1", venta: { nombre: "sin identificador" } },
    ]);

    expect(JSON.stringify(resultado)).not.toContain("sin identificador");
  });
});
```

Verificación exacta:

```bash
npm --prefix seed test
```

Salida esperada: código 0; todos los tests de seed pasan; los casos que requieren emulador solo aparecen como omitidos si el entorno no lo tiene disponible; no se imprime PII ni contenido de credenciales.

Criterios de aceptación:

- La matriz oficial y `activa: true` de la feria oficial permanecen intactos.
- La auditoría no contiene RUT, nombre, correo, teléfono ni montos.
- `@grpc/grpc-js` queda resuelto a 1.14.6.
- La ejecución de seed sigue siendo explícita y segura.

## Tarea 6: Verificación integral y cierre sin publicar

Archivos a revisar, sin añadir cambios funcionales:

- Todos los archivos modificados por las tareas 1–5.
- Cualquier archivo adicional que `git merge-tree` marque como conflicto; no resolver conflictos con `git checkout --ours/--theirs` global.
- Las adiciones locales de la matriz, sesión, MFA, precios dinámicos y tests deben permanecer en el árbol.

Verificación exacta:

```bash
npm --prefix app run test:unit
npm --prefix app run test:reglas
npm --prefix app run build
npm --prefix seed test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
git diff --check
git status --short
```

Salida esperada:

- Todos los comandos terminan con código 0.
- `git diff --check` no informa whitespace inválido.
- `git status --short` queda vacío después de resolver y validar.
- No existen marcadores de conflicto:
  ```bash
  ! git grep -n -E '^(<<<<<<<|=======|>>>>>>>)' -- ':!*.lock'
  ```
- El diff se mantiene por debajo de 20 KB de cambios funcionales nuevos para esta integración; no se agregan refactors ajenos.
- No se ejecutan `git commit`, `git push`, apertura de PR ni eliminación de worktrees: quedan para una autorización posterior explícita.

## Fuera de alcance

- Leer, imprimir, copiar, resumir o modificar secretos, `.env`, archivos SOPS descifrados, certificados, llaves o `auth.json`.
- Cambiar `main`, `master` o `develop`.
- Hacer commit, push, merge final, publicar PR o eliminar worktrees.
- Cambiar configuración de Coolify o asumir una rama de despliegue distinta.
- Escribir en Firebase de producción, migrar datos reales o activar MFA productivo.
- Rediseñar la matriz oficial, alterar sus 39 reglas o añadir nuevas procedencias.
- Cambiar Webpay, APIs externas no relacionadas, reglas de negocio fuera de precios/ferias/sesión o dependencias no indicadas.
- Reemplazar el historial de cambios locales ajenos ni borrar trabajo de otras IAs.

PLAN_LISTO
## Diagnóstico

- `sesion` no está instalado. Las comprobaciones Git sí se ejecutaron: árbol limpio, rama `bugfix/minimax-cve-2026-10-27`, worktrees concurrentes preservados. No se editará ni se cambiará de rama en la raíz compartida.
- La rama local parte de `160e15b` y tiene 117 commits propios; `origin/main` tiene 416 commits no presentes localmente. El `git merge-tree` real detecta 59 colisiones de dos lados, no 42: 28 “changed in both” y 31 “added in both”. La cifra de la sesión quedó desactualizada.
- `origin/main` elimina `app/src/lib/precioPuesto.js`, mientras la rama local lo modificó para la matriz oficial. La implementación local contiene el resolver dinámico y el bloqueo de ventas sin precio en `app/src/lib/precioPuesto.js:19-24,32-49,84-116,147-164`; el código publicado contiene el contrato S26 en `app/src/lib/precioVenta.js`, usado por ventas, comprobantes e historial. Deben quedar ambos contratos mediante un único resolver, no dos algoritmos.
- El motor oficial ya está en `app/src/lib/precioDinamicoFeria.js:199-220,258-368`: prioridad, especificidad, ambigüedad, `null` como “no aplica” y normalización de reglas. La integración debe conservar sus 39 reglas, tres procedencias y categorías.
- `GestionPuestos` ejecuta actualmente el guardado protegido por precio en `app/src/components/GestionPuestos.jsx:1443-1555`. `VoucherModal` todavía estima importes en `app/src/components/VoucherModal.jsx:148-155`; el contrato publicado exige que comprobantes e historial usen únicamente importes registrados.
- La feria inactiva ya se rechaza con comparación estricta en `app/src/lib/cupoDiario.js:26-33`; las reglas también exigen `activa == true` para vender en `app/firestore.rules:169-179`. Deben conservarse además los cambios publicados de `GestionFerias` y `GestionPuestos`, que cierran reservas y hacen que el servidor sea la autoridad.
- La autenticación local contiene persistencia de sesión, MFA, revocación, vigilancia de inactividad y limpieza por UID en `app/src/hooks/useAuth.js:34-232` y `app/src/components/AuthGuard.jsx:331-414`. No debe sustituirse por la variante antigua de `origin/main`; solo deben incorporarse sus mejoras de auditoría y accesibilidad.
- La configuración de dependencias local aún declara `@grpc/grpc-js` 1.13.6 y no fuerza Vite 6.4.5 en `app/package.json`; `origin/main` contiene los cierres publicados `d41bc07` y `f6ef559`. La resolución final debe conservar Vite 6.4.5 y grpc-js 1.14.6 en sus respectivos locks.
- `seed/seed.mjs:188-287` contiene las ferias y la matriz oficial, incluyendo `activa: true`; `seed/lib/fichasPersonas.mjs:45-64` contiene agrupación local por feria/RUT. Debe incorporarse la auditoría de población de `origin/main` sin imprimir PII.
- No se encontró archivo de crítica o revisión anterior versionado. El comando `claude-arquitecto.sh` no está instalado; la regla del patrón se verificó contra la página oficial enlazada abajo.

## Patrones de diseño (Refactoring Guru)

**Sí**.

Patrón: **Adapter**.

Regla de conveniencia: úsalo cuando se necesita reutilizar un componente existente cuya interfaz no es compatible con el resto del código.

Aplicación: `precioVenta.js` será la interfaz canónica para ventas y comprobantes; delegará la decisión a `precioDinamicoFeria.js`. `precioPuesto.js` permanecerá como adaptador de compatibilidad para los consumidores locales de la matriz, sin duplicar reglas ni criterios.

Enlace oficial: [Adapter — Refactoring.Guru](https://refactoring.guru/design-patterns/adapter)

## Tarea 1: Integrar infraestructura, dependencias y CI

Archivos exactos a modificar:

- `.github/workflows/ci-cd.yml`
- `.gitignore`
- `README.md`
- `app/firebase.json`
- `app/package.json`
- `app/package-lock.json`
- `app/scripts/verificarBundle.mjs`
- `app/tests/unit/ci.test.js`
- `app/tests/unit/dependencias.test.js`
- `app/tests/unit/verificarBundle.test.js`
- `docs/ci-y-despliegue.md`
- `docs/deploy-produccion.md`
- `docs/re/2026-10-15-reverse-engineering-bundles.md`
- `seed/package.json`
- `seed/package-lock.json`, si existe en el árbol

Qué cambiar:

- Resolver los conflictos conservando simultáneamente:
  - triggers publicados para `main` y `develop`;
  - aislamiento local de runners y limpieza del workspace;
  - `persist-credentials: false`;
  - acciones fijadas a SHA;
  - separación de jobs de test, build y deploy;
  - nombres de variables `PUBLIC_*` sin imprimir valores.
- En `app/package.json` mantener exactamente:
  - `overrides.vite = "6.4.5"`;
  - `overrides.dompurify >= 3.4.17`;
  - `overrides.rollup >= 4.65.1`;
  - `overrides.postcss-selector-parser >= 6.1.5`;
  - engine Node `>=22.22.2`, si es el contrato de `origin/main`.
- En `seed/package.json` fijar `overrides["@grpc/grpc-js"] = "1.14.6"`.
- Regenerar ambos locks con npm; no editar versiones transitivas manualmente.
- Mantener en `verificarBundle.mjs` la política de informar solo presencia/nombres de variables `PUBLIC_API_FERIAS_URL`, `PUBLIC_APPCHECK_RECAPTCHA_SITE_KEY` y `PUBLIC_FIREBASE_PROJECT_ID`.

Test TDD completo para `app/tests/unit/dependencias.test.js`:

```js
import { readFileSync } from "node:fs";
import { describe, expect, it } from "vitest";

const packageJson = JSON.parse(
  readFileSync(new URL("../../package.json", import.meta.url), "utf8"),
);
const lockJson = JSON.parse(
  readFileSync(new URL("../../package-lock.json", import.meta.url), "utf8"),
);

describe("dependencias de seguridad", () => {
  it("fija Vite al parche publicado", () => {
    expect(packageJson.overrides.vite).toBe("6.4.5");
    expect(lockJson.packages["node_modules/vite"].version).toBe("6.4.5");
  });

  it("mantiene los overrides mínimos de seguridad", () => {
    expect(packageJson.overrides.dompurify).toBe(">=3.4.17");
    expect(packageJson.overrides.rollup).toBe(">=4.65.1");
    expect(packageJson.overrides["postcss-selector-parser"]).toBe(">=6.1.5");
  });
});
```

Verificación exacta:

```bash
npm install --prefix app --package-lock-only --ignore-scripts
npm install --prefix seed --package-lock-only --ignore-scripts
npm --prefix app run test:unit -- tests/unit/dependencias.test.js tests/unit/ci.test.js tests/unit/verificarBundle.test.js
```

Salida esperada: proceso con código 0; todos los tests seleccionados pasan; ningún valor de variable sensible aparece en la salida.

Criterios de aceptación:

- `git diff --check` no informa errores.
- Los locks contienen Vite 6.4.5 y grpc-js 1.14.6.
- Ningún workflow usa credenciales persistentes ni imprime valores de secretos.
- Las pruebas de CI detectan regresiones de trigger, runner, aislamiento y orden test → build → deploy.

## Tarea 2: Unificar el resolver de precios y conservar la matriz oficial

Archivos exactos a crear o modificar:

- `app/src/lib/precioVenta.js` — crear desde el contrato de `origin/main`.
- `app/src/lib/precioPuesto.js`
- `app/src/lib/precioDinamicoFeria.js`
- `app/src/lib/paridad.js`
- `app/src/components/Dashboard.jsx`
- `app/src/components/GestionFerias.jsx`
- `app/src/components/GestionPuestos.jsx`
- `app/src/components/MatrizPrecios.jsx`
- `app/src/components/PresentacionGrid.jsx`
- `app/src/components/VoucherModal.jsx`
- `app/tests/unit/precioVenta.test.js`
- `app/tests/unit/precioPuesto.test.js`
- `app/tests/unit/precioDinamicoFeria.test.js`
- `app/tests/unit/precioDinamicoFeriaSinRespaldo.test.js`
- `app/tests/unit/matrizPreciosOficialCompleta.test.js`
- `app/tests/unit/matrizPreciosGenerica.test.js`
- `app/tests/unit/ventaSinPrecioBloqueada.test.js`
- `app/tests/unit/ventaSinPrecioGuardado.test.js`
- `app/tests/unit/asignacionMonto.test.js`
- `app/tests/unit/precioIntegracionMatriz.test.js`

Contratos obligatorios:

- `precioVenta(puesto, venta, feria)` debe:
  1. tomar el sector de `venta.sectorVenta || venta.sector || puesto.sector`;
  2. tomar número, giro/rubro y `venta.tipoProcedencia`;
  3. llamar a `resultadoPrecioDinamicoFeria`;
  4. devolver el precio solo si `resultado.aplica === true`;
  5. devolver `0` cuando no exista respaldo, para conservar el contrato S26 de “sin precio”.
- `precioPuestoConfigurado(puesto, feria, ventaOverride)` y `resultadoPrecioPuesto(...)` deben delegar al mismo resolver. No puede existir una segunda selección de reglas.
- `precioPuesto.js` debe conservar sus exports públicos:
  `precioPuesto`, `precioPuestoConfigurado`, `resultadoPrecioPuesto`, `armarPuestosAsignados`, `textoPrecio`, `guardarVentaConPrecio` y `MENSAJE_PUESTO_SIN_PRECIO`.
- `armarVenta` debe bloquear la escritura si `montoValido(montoVenta)` es falso.
- `totalComprobante` debe sumar únicamente `montoVenta` registrado; nunca estimar desde la matriz.
- La validación de edición de precio debe mantener exactamente:
  `/^(\d+|\d{1,3}(\.\d{3})+)$/.test(texto)`
  y aceptar únicamente enteros positivos.
- `paridad.js` debe conservar la paridad derivada de las reglas configuradas y añadir las marcas semánticas de accesibilidad de `origin/main`; no debe imponer Molino cuando existe configuración explícita.
- `Dashboard.jsx` y `VoucherModal.jsx` deben mostrar datos registrados. La matriz solo participa en una venta nueva o en una vista explícitamente estimativa.

Test TDD completo para `app/tests/unit/precioIntegracionMatriz.test.js`:

```js
import { describe, expect, it } from "vitest";
import {
  precioVenta,
  totalComprobante,
} from "../../src/lib/precioVenta.js";
import {
  precioPuestoConfigurado,
  resultadoPrecioPuesto,
} from "../../src/lib/precioPuesto.js";

const feria = {
  precios: [
    {
      sector: "A",
      numeroDesde: 1,
      numeroHasta: 10,
      giro: "artesania",
      rubro: "artesania",
      categoriaCliente: "local",
      precio: 12000,
      prioridad: 10,
    },
    {
      sector: "A",
      numeroDesde: 1,
      numeroHasta: 10,
      giro: "artesania",
      rubro: "artesania",
      categoriaCliente: "externo",
      precio: null,
      prioridad: 10,
    },
  ],
  preciosRubros: {},
};

const puesto = {
  sector: "A",
  numero: 3,
  giro: "artesania",
  rubro: "artesania",
};

describe("adaptador de precios matriz/S26", () => {
  it("usa la misma regla dinámica desde precioVenta y precioPuesto", () => {
    const venta = { tipoProcedencia: "local" };

    expect(precioVenta(puesto, venta, feria)).toBe(12000);
    expect(precioPuestoConfigurado(puesto, feria, venta)).toBe(12000);
  });

  it("distingue no aplica de una regla inexistente", () => {
    const noAplica = resultadoPrecioPuesto(
      puesto,
      feria,
      { tipoProcedencia: "externo" },
    );

    expect(noAplica.aplica).toBe(false);
    expect(noAplica.precio).toBeNull();
    expect(precioVenta(puesto, { tipoProcedencia: "externo" }, feria)).toBe(0);
  });

  it("no estima el comprobante con la matriz", () => {
    expect(
      totalComprobante([
        { montoVenta: 12000 },
        { montoVenta: null },
      ]),
    ).toBe(12000);
  });
});
```

Verificación exacta:

```bash
npm --prefix app run test:unit -- tests/unit/precioIntegracionMatriz.test.js tests/unit/precioVenta.test.js tests/unit/precioPuesto.test.js tests/unit/precioDinamicoFeria.test.js tests/unit/matrizPreciosOficialCompleta.test.js tests/unit/ventaSinPrecioBloqueada.test.js tests/unit/ventaSinPrecioGuardado.test.js
```

Salida esperada: código 0; todas las pruebas de precios pasan; se conserva la matriz oficial completa; una regla `precio: null` no se confunde con una regla inexistente.

Criterios de aceptación:

- No se pierde `precioPuesto.js` ni sus tests.
- No hay dos algoritmos de selección de reglas.
- La venta sin respaldo no ejecuta `updatePuesto`, `registrarVentasConCupo` ni escritura equivalente.
- El comprobante nunca introduce un importe calculado que no esté almacenado.
- Los componentes de precio compilan sin imports a módulos eliminados.

## Tarea 3: Integrar el estado de feria y las reglas Firestore

Archivos exactos a modificar:

- `app/src/lib/cupoDiario.js`
- `app/src/hooks/useFirestore.js`
- `app/src/components/GestionFerias.jsx`
- `app/src/components/GestionPuestos.jsx`
- `app/firestore.rules`
- `app/tests/helpers/cierre.js`
- `app/tests/reglas/firestore.rules.test.js`
- `app/tests/reglas/inscripciones.rules.test.js`
- `app/tests/reglas/panelVentas.rules.test.js`
- `app/tests/reglas/reservas.rules.test.js`
- `app/tests/unit/cupoDiario.test.js`
- `app/tests/unit/feriaInactiva.test.js`

Contrato exacto:

```js
feria?.activa === true
```

Solo ese valor permite ventas nuevas y reservas. `false`, `undefined`, ausencia del campo y cualquier string deben rechazar.

La actualización administrativa debe:

- usar `writeBatch`;
- guardar `{ activa: activar, updatedAt: Timestamp.now() }`;
- al desactivar, actualizar el espejo público con `{ abierta: false }`;
- al activar, no reabrir automáticamente el espejo público;
- validar de nuevo `activa === true` dentro de la transacción de `registrarVentasConCupo`.

Las reglas deben conservar la autoridad del servidor en:

- `app/firestore.rules:169-179`;
- las rutas de creación/actualización de ventas de `app/firestore.rules:423-447`;
- el espejo público de `app/firestore.rules:577-589`.

Test TDD completo para `app/tests/unit/cupoDiario.test.js`:

```js
import { describe, expect, it } from "vitest";
import { evaluarFeriaAbiertaALaVenta } from "../../src/lib/cupoDiario.js";

describe("estado de feria para ventas nuevas", () => {
  it.each([
    [undefined, false],
    [{}, false],
    [{ activa: false }, false],
    [{ activa: "true" }, false],
    [{ activa: true }, true],
  ])("acepta solo activa === true: %o", (feria, permitido) => {
    expect(evaluarFeriaAbiertaALaVenta(feria).permitido).toBe(permitido);
  });
});
```

Verificación exacta:

```bash
npm --prefix app run test:unit -- tests/unit/cupoDiario.test.js tests/unit/feriaInactiva.test.js
npm --prefix app run test:reglas
```

Salida esperada: código 0; todas las pruebas unitarias pasan; todas las pruebas de reglas pasan; los intentos de venta/reserva con feria inactiva son rechazados por cliente y servidor.

Criterios de aceptación:

- No se acepta `"true"` como booleano.
- No se reabre la inscripción pública al activar la feria.
- La decisión del servidor no depende de que el cliente haya mostrado correctamente el estado.
- `app/tests/helpers/cierre.js` conserva tanto la fecha dinámica local como la inyección opcional de reglas de `origin/main`.

## Tarea 4: Reconciliar autenticación, MFA, PII y componentes compartidos

Archivos exactos a modificar:

- `app/src/components/AuthGuard.jsx`
- `app/src/components/CodigoAutorizacionModal.jsx`
- `app/src/components/CodigoDinamicoDisplay.jsx`
- `app/src/components/GestionUsuarios.jsx`
- `app/src/components/Historial.jsx`
- `app/src/components/Inscritos.jsx`
- `app/src/hooks/useAuth.js`
- `app/src/hooks/useFirestore.js`
- `app/src/lib/apiFerias.js`
- `app/src/lib/inscritos.js`
- `app/src/lib/normasComprobante.js`
- `app/src/lib/paridad.js`
- `app/src/lib/personas.js`
- `app/src/lib/pdfPaginas.js`
- `app/tests/unit/apiFerias.test.js`
- `app/tests/unit/formularioInscripcionAppCheck.test.js`
- `app/tests/unit/historialTipos.test.js`
- `app/tests/unit/inscritos.test.js`
- `app/tests/unit/normasComprobante.test.js`
- `app/tests/unit/normasComprobanteLimites.test.js`
- `app/tests/unit/useAuthRol.test.js`
- `app/tests/unit/useAuthUid.test.js`
- `app/tests/unit/ventaFormAutollenado.test.js`

Qué cambiar:

- Mantener el retorno de `useAuth` con `sessionState`.
- Mantener persistencia de sesión, MFA, revocación, vigilancia de inactividad y limpieza por `uid`.
- Incorporar auditoría de inicio/cierre de `origin/main` sin sustituir limpieza por UID por búsquedas por nombre o correo.
- Mantener mensajes de error de autenticación sin incluir datos de identidad innecesarios.
- `notificarAsignacion` debe usar únicamente:
  `/api/v1/inscripciones/{feriaId}/notificar-asignacion`
  con cuerpo JSON:
  `{"inscripcionId":"..."}`.
  No debe incluir RUT en URL, query string ni cuerpo.
- Preservar las mejoras de accesibilidad de modales, historial, inscritos y paridad.

Test TDD completo para `app/tests/unit/apiFerias.test.js`:

```js
import { afterEach, describe, expect, it, vi } from "vitest";
import { notificarAsignacion } from "../../src/lib/apiFerias.js";

afterEach(() => {
  vi.unstubAllGlobals();
  vi.restoreAllMocks();
});

describe("notificarAsignacion", () => {
  it("envía el id de inscripción y nunca el RUT", async () => {
    const fetchMock = vi.fn().mockResolvedValue({
      ok: true,
      status: 201,
      json: async () => ({}),
    });
    vi.stubGlobal("fetch", fetchMock);

    await notificarAsignacion("feria-1", "inscripcion-9", "token-de-prueba");

    const [url, options] = fetchMock.mock.calls[0];
    expect(url).toBe(
      "/api/v1/inscripciones/feria-1/notificar-asignacion",
    );
    expect(url).not.toContain("rut");
    expect(options.body).toBe(
      JSON.stringify({ inscripcionId: "inscripcion-9" }),
    );
    expect(options.headers.Authorization).toBe("Bearer token-de-prueba");
  });
});
```

Verificación exacta:

```bash
npm --prefix app run test:unit -- tests/unit/apiFerias.test.js tests/unit/useAuthRol.test.js tests/unit/useAuthUid.test.js tests/unit/formularioInscripcionAppCheck.test.js tests/unit/historialTipos.test.js tests/unit/inscritos.test.js tests/unit/normasComprobante.test.js tests/unit/normasComprobanteLimites.test.js tests/unit/ventaFormAutollenado.test.js
```

Salida esperada: código 0; todos los tests pasan; no aparecen valores de tokens ni PII en la salida.

Criterios de aceptación:

- La sesión se identifica y limpia por UID.
- El MFA y la revocación siguen activos.
- Las funciones de autorización no se basan en datos controlados solo por el cliente.
- Las llamadas de asignación no filtran RUT.
- Los cambios de UI no rompen los tests de roles, UID, App Check, historial ni comprobantes.

## Tarea 5: Reconciliar seed, datos oficiales y auditoría de población

Archivos exactos a modificar:

- `seed/package.json`
- `seed/package-lock.json`
- `seed/seed.mjs`
- `seed/lib/fichasPersonas.mjs`
- `seed/poblar-personas.mjs`
- `seed/tests/fichasPersonas.test.mjs`

Qué cambiar:

- Conservar las ferias locales, la matriz oficial y los valores booleanos `activa`.
- Incorporar la agrupación por `feriaId` y `venta.rutId` de `origin/main`.
- Rechazar registros sin `rutId` coherente o con identificadores placeholder.
- Escribir solo los campos de contacto y `origen` definidos por el contrato de personas.
- Usar identificador de auditoría no predecible y registrar en `auditoria_poblados` únicamente metadatos operativos: feria, cantidad, estado, expiración y timestamp. Nunca guardar ni imprimir PII en la auditoría.
- Mantener la protección contra ejecución accidental sobre proyectos no permitidos y los modos de emulador existentes.
- No leer archivos `.env`, certificados, llaves ni credenciales.

Test TDD completo para `seed/tests/fichasPersonas.test.mjs`:

```js
import { describe, expect, it } from "vitest";
import { agruparFichasPorFeria } from "../lib/fichasPersonas.mjs";

describe("fichas de personas", () => {
  it("agrupa por feria y conserva solo el contrato de ficha", () => {
    const resultado = agruparFichasPorFeria([
      {
        feriaId: "feria-1",
        venta: {
          rutId: "rut-1",
          nombre: "Persona de prueba",
          email: "prueba@example.invalid",
          telefono: "+56000000000",
          puestoNumero: 4,
          origen: "venta",
          montoVenta: 999999,
        },
      },
    ]);

    const texto = JSON.stringify(resultado);

    expect(texto).toContain("feria-1");
    expect(texto).toContain("rut-1");
    expect(texto).toContain("origen");
    expect(texto).not.toContain("999999");
  });

  it("descarta fichas sin rutId", () => {
    const resultado = agruparFichasPorFeria([
      { feriaId: "feria-1", venta: { nombre: "sin identificador" } },
    ]);

    expect(JSON.stringify(resultado)).not.toContain("sin identificador");
  });
});
```

Verificación exacta:

```bash
npm --prefix seed test
```

Salida esperada: código 0; todos los tests de seed pasan; los casos que requieren emulador solo aparecen como omitidos si el entorno no lo tiene disponible; no se imprime PII ni contenido de credenciales.

Criterios de aceptación:

- La matriz oficial y `activa: true` de la feria oficial permanecen intactos.
- La auditoría no contiene RUT, nombre, correo, teléfono ni montos.
- `@grpc/grpc-js` queda resuelto a 1.14.6.
- La ejecución de seed sigue siendo explícita y segura.

## Tarea 6: Verificación integral y cierre sin publicar

Archivos a revisar, sin añadir cambios funcionales:

- Todos los archivos modificados por las tareas 1–5.
- Cualquier archivo adicional que `git merge-tree` marque como conflicto; no resolver conflictos con `git checkout --ours/--theirs` global.
- Las adiciones locales de la matriz, sesión, MFA, precios dinámicos y tests deben permanecer en el árbol.

Verificación exacta:

```bash
npm --prefix app run test:unit
npm --prefix app run test:reglas
npm --prefix app run build
npm --prefix seed test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
git diff --check
git status --short
```

Salida esperada:

- Todos los comandos terminan con código 0.
- `git diff --check` no informa whitespace inválido.
- `git status --short` queda vacío después de resolver y validar.
- No existen marcadores de conflicto:
  ```bash
  ! git grep -n -E '^(<<<<<<<|=======|>>>>>>>)' -- ':!*.lock'
  ```
- El diff se mantiene por debajo de 20 KB de cambios funcionales nuevos para esta integración; no se agregan refactors ajenos.
- No se ejecutan `git commit`, `git push`, apertura de PR ni eliminación de worktrees: quedan para una autorización posterior explícita.

## Fuera de alcance

- Leer, imprimir, copiar, resumir o modificar secretos, `.env`, archivos SOPS descifrados, certificados, llaves o `auth.json`.
- Cambiar `main`, `master` o `develop`.
- Hacer commit, push, merge final, publicar PR o eliminar worktrees.
- Cambiar configuración de Coolify o asumir una rama de despliegue distinta.
- Escribir en Firebase de producción, migrar datos reales o activar MFA productivo.
- Rediseñar la matriz oficial, alterar sus 39 reglas o añadir nuevas procedencias.
- Cambiar Webpay, APIs externas no relacionadas, reglas de negocio fuera de precios/ferias/sesión o dependencias no indicadas.
- Reemplazar el historial de cambios locales ajenos ni borrar trabajo de otras IAs.

PLAN_LISTO
