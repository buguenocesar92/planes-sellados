## Datos de cliente: no

El plan solo habla de código de pruebas del repo `muni-graneros/venta-puestos`. No hay datos de clientes,
RUT ni correos reales: los valores del fixture («Ana Pérez», «11.111.111-1») son sintéticos y ya están
en el archivo de test versionado.

## Diagnóstico

- La implementación funcional ya está terminada y la suite está verde. La única cobertura débil
  pendiente está en `app/tests/unit/inscritosComuna.test.js:99-104`: inspecciona el código fuente,
  pero no monta `Inscritos`; por tanto, puede pasar aunque el panel no renderice la comuna.
- `app/src/components/Inscritos.jsx:571-575` (`celdaGiro`) es lo que pinta la comuna en el panel
  (`textoProcedencia(inscripcion)`), y se usa dos veces: en la celda de la tabla de escritorio
  (`app/src/components/Inscritos.jsx:800`) y en la tarjeta de móvil (`app/src/components/Inscritos.jsx:820`).
  Por eso el texto de la comuna aparece **dos veces** en el DOM.
- El encabezado de esa columna es un `<th scope="col">` (`app/src/components/Inscritos.jsx:786`), así que
  su rol accesible es `columnheader`, no `heading`: en el DOM **no existe** ningún elemento con rol
  `heading` y nombre «Giro, comuna y procedencia».
- El panel lee `{ user, rol }` de `useAuth` (`app/src/components/Inscritos.jsx:231-232`) y llama a
  `getDoc` de `firebase/firestore` para el espejo de la feria; un mock que no los exponga deja el panel
  en «No se pudieron mostrar los inscritos» y el test no ve la tabla.
- El `className = ""` del `ComboboxComuna` es parte de la firma autorizada del plan v1 y se conserva
  únicamente para el `<input>` mediante `className={ESTILO_INPUT}`. No es la Opción B. `ESTILO_OPCION`,
  `ESTILO_OPCION_ACTIVA` y sus variantes `dark:` siguen siendo constantes internas.
- No se requiere modificar producción, API, JSON de comunas, regex, SQL ni configuración.

## Patrones de diseño (Refactoring Guru)

**No.** La corrección añade una prueba de integración de DOM usando los mocks ya existentes; no introduce
una abstracción de producción que justifique un patrón de diseño.

## Por qué este plan se vuelve a sellar (ARQ_CRITICA_PLAN=0)

- La cadena de críticos del plan (`copilot → deepseek → opus`) **no respondió** en este carril: Copilot y
  DeepSeek están vetados por procedencia para un repo municipal (entra con la cuenta de la entidad, y el
  repo es `muni-graneros/venta-puestos`), y Opus no se llama en una sesión MiniMax
  (`_critico_opus` sale 6 con «sesion-minimax»). No hay crítico disponible en la cadena.
- La crítica la dio **Antigravity directo** (`agy2`, modelo `gemini-4-neon-high`, turno
  `flock ~/.cache/agy1.turno`, sin datos de cliente), como manda la regla de Antigravity en municipio:
  solo con código y planes, nunca con datos. Su primera pasada (**CRITICA: OBJECIONES**, 5 ítems) queda
  registrada en `anexo-1-critica-y-desviaciones.md` y los 5 ítems están corregidos en este plan.
- Una segunda pasada de confirmación **se pidió y no se pudo correr**: las dos cuentas de Antigravity
  quedaron sin cuota (HTTP 429, «Individual quota reached», reinicio en ~57 h). El plan se sella con la
  primera pasada corregida y sin segunda opinión externa; el revisor del carril (otra casa) es el que
  confirma el resultado.
- El bloque de test del plan anterior **no era ejecutable** contra el DOM real (cinco razones, abajo), así que
  el bloque se corrige antes de volver a sellar: el test que se construya será el del bloque de más abajo, sin
  desviaciones.

Motivos concretos por los que el bloque anterior no podía pasar tal cual (verificados contra el código):

1. `screen.findByText('Rancagua · Otra Comuna', { exact: true })` lanza «Found multiple elements»: la celda
   se pinta en la tabla de escritorio y en la tarjeta de móvil (`app/src/components/Inscritos.jsx:800` y `:820`).
2. `screen.getByRole('heading', { name: 'Giro, comuna y procedencia' })` no encuentra nada: el texto es el de
   un `<th scope="col">` (`app/src/components/Inscritos.jsx:786`), cuyo rol es `columnheader`.
3. El bloque no mockeaba `getDoc` (lo usa el panel para el espejo de la feria) ni exportaba
   `registrarHistorial` desde `useFirestore.js` (lo importa el panel), y mockeaba `role`/`isAdmin` cuando el
   panel lee `rol` (`app/src/components/Inscritos.jsx:231-232`): con ese mock el panel no llega a la tabla.
4. El bloque buscaba el callback de `onSnapshot` como el **último** argumento función, pero la firma de
   Firestore es `onSnapshot(ref, onNext, onError)`: ese último es el manejador de **error**
   (`app/src/components/Inscritos.jsx:306-315` y `:322-333`). Con ese mock el panel nunca pinta la tabla.
5. El bloque usaba JSX (`<Inscritos />`) en un archivo `.js`: el runner de Vitest incluye
   `tests/**/*.test.js` y no compila JSX en `.js`; el archivo del repo usa `React.createElement` con
   `globalThis.React` declarado.

## Tarea 1: Reforzar la prueba DOM de `Inscritos` y aclarar el contrato del combobox

### Archivos exactos

Modificar únicamente:

- `app/tests/unit/inscritosComuna.test.js`

No crear archivos ni modificar:

- `app/src/components/Inscritos.jsx`
- `app/src/components/ComboboxComuna.jsx`
- `app/src/lib/inscritos.js`
- `app/tests/unit/formularioInscripcionA11y.test.js`
- dependencias o configuración del proyecto

### Qué cambiar

El archivo conserva sus dos pruebas previas intactas (la de `textoProcedencia` y la de inspección de fuente) y
cambia **solo** el test DOM para que sea equivalente al bloque de abajo. El bloque sellado es el contenido
completo del archivo: se implementa tal cual, sin adaptaciones.

```jsx
// @vitest-environment jsdom
// app/tests/unit/inscritosComuna.test.js — no modificar sin el arquitecto.
import { describe, it, expect, beforeEach, afterEach, vi } from "vitest";
import { readFileSync } from "node:fs";
import { dirname, resolve } from "node:path";
import { fileURLToPath } from "node:url";
import * as React from "react";
import { render, cleanup, screen } from "@testing-library/react";
import { textoProcedencia } from "../../src/lib/inscritos.js";

globalThis.React = React;

// Bajo jsdom Vitest reescribe `new URL("…", import.meta.url)` a http://localhost y
// readFileSync no la acepta: la ruta se arma desde el archivo del test (patrón del repo).
const AQUI = dirname(fileURLToPath(import.meta.url));

const { inscripcion, onSnapshotMock, unsubscribeMock } = vi.hoisted(() => ({
  inscripcion: {
    id: "inscripcion-rancagua-otra",
    nombre: "Ana Pérez",
    nombrePersona: "Ana Pérez",
    rut: "11.111.111-1",
    giro: "Comercio",
    comunaOrigen: "Rancagua",
    tipoProcedencia: "Otra Comuna",
    estado: "pendiente",
  },
  onSnapshotMock: vi.fn(),
  unsubscribeMock: vi.fn(),
}));

vi.mock("../../src/lib/firebase.js", () => ({
  auth: { currentUser: { uid: "usuario-prueba" } },
  db: {},
}));

// El panel lee `{ user, rol }`: con `rol: "admin"` entra el operador que gestiona. El
// mock replica el contrato real de `useAuth` (app/src/hooks/useAuth.js).
vi.mock("../../src/hooks/useAuth.js", () => {
  const useAuth = vi.fn(() => ({
    user: { uid: "usuario-prueba" },
    rol: "admin",
    loading: false,
  }));

  return {
    default: useAuth,
    useAuth,
  };
});

vi.mock("../../src/hooks/useFirestore.js", () => {
  const state = Object.assign([inscripcion], {
    data: [inscripcion],
    documents: [inscripcion],
    loading: false,
    error: null,
  });

  const useFirestore = vi.fn(() => state);
  const registrarHistorial = vi.fn();

  return {
    default: useFirestore,
    useFirestore,
    registrarHistorial,
  };
});

vi.mock("firebase/firestore", () => ({
  collection: vi.fn(() => ({ tipo: "coleccion" })),
  doc: vi.fn(() => ({ tipo: "documento" })),
  getDoc: vi.fn(async () => ({
    exists: () => true,
    id: "feria-de-prueba",
    data: () => ({ nombre: "Feria de prueba" }),
  })),
  getDocs: vi.fn(async () => ({
    docs: [
      {
        id: inscripcion.id,
        data: () => ({ ...inscripcion }),
      },
    ],
  })),
  onSnapshot: onSnapshotMock,
  orderBy: vi.fn(() => ({ tipo: "orden" })),
  query: vi.fn(() => ({ tipo: "consulta" })),
  serverTimestamp: vi.fn(),
  setDoc: vi.fn(),
  updateDoc: vi.fn(),
  where: vi.fn(),
}));

// El panel se importa dinámicamente: el archivo se compila con el runtime clásico de JSX
// y necesita `globalThis.React` ya declarado cuando se evalúa el módulo.
const { default: Inscritos } = await import("../../src/components/Inscritos.jsx");

// La misma instantánea sirve para las dos suscripciones del panel: el espejo público
// de la feria (se lee con exists()/data()) y la lista de inscripciones (se recorre con
// forEach). Es la forma que usa el SDK.
const instantanea = () => ({
  docs: [{ id: inscripcion.id, data: () => ({ ...inscripcion }) }],
  forEach: (fn) => {
    fn({ id: inscripcion.id, data: () => ({ ...inscripcion }) });
  },
  exists: () => true,
  data: () => ({ abierta: true }),
  empty: false,
  size: 1,
});

beforeEach(() => {
  window.history.pushState({}, "", "/inscritos/feria-de-prueba");
  onSnapshotMock.mockReset();
  unsubscribeMock.mockReset();
  // El callback de éxito (onNext) es el PRIMER argumento función: en Firestore la firma es
  // onSnapshot(ref, onNext, onError) y el último argumento función es el de error.
  onSnapshotMock.mockImplementation((...args) => {
    const callback = args.find((argument) => typeof argument === "function");

    if (callback) {
      callback(instantanea());
    } else {
      const observer = args.find((argument) => typeof argument?.next === "function");
      observer?.next(instantanea());
    }

    return unsubscribeMock;
  });
});

afterEach(() => {
  cleanup();
  vi.clearAllMocks();
});

describe("panel de inscritos: muestra la comuna", () => {
  it("comuna y categoría, docs viejos y vacíos", () => {
    expect(textoProcedencia({ comunaOrigen: "Rancagua", tipoProcedencia: "Otra Comuna" })).toBe("Rancagua · Otra Comuna");
    expect(textoProcedencia({ tipoProcedencia: "Local" })).toBe("Local");
    expect(textoProcedencia({ comunaOrigen: " Ñuñoa " })).toBe("Ñuñoa");
    expect(textoProcedencia({})).toBe("—");
    expect(textoProcedencia(null)).toBe("—");
  });

  it("la celda del panel usa textoProcedencia", () => {
    const fuente = readFileSync(resolve(AQUI, "../../src/components/Inscritos.jsx"), "utf8");
    expect(fuente).toContain("textoProcedencia(inscripcion)");
    expect(fuente).not.toContain('{inscripcion.tipoProcedencia || "—"}');
    expect(fuente).toContain("Giro, comuna y procedencia");
  });

  it("monta el panel y muestra comuna y procedencia en el DOM", async () => {
    render(React.createElement(Inscritos));

    // La celda sale en la tabla de escritorio y en la tarjeta de móvil: son dos elementos.
    const celdas = await screen.findAllByText("Rancagua · Otra Comuna", { exact: true });
    expect(celdas).toHaveLength(2);

    // El encabezado de la columna es un <th scope="col">: su rol accesible es "columnheader".
    expect(screen.getByRole("columnheader", { name: "Giro, comuna y procedencia" })).toBeTruthy();
  });
});
```

No añadir regex, SQL, variables de entorno ni configuración. La única condición nueva es la aserción de DOM.

La redacción contractual corregida debe quedar explícita en el plan:

```text
Se conserva la firma existente `className = ""` del ComboboxComuna.
Ese prop solo se utiliza para el input y permite al formulario pasar
`className={ESTILO_INPUT}`. Esto no constituye la Opción B ni cuenta como
un prop nuevo de estilos.

No se agregan props nuevos para ESTILO_OPCION, ESTILO_OPCION_ACTIVA ni sus
variantes dark:; esos estilos permanecen internos al componente.
```

### Test TDD

El test rojo se produce **revirtiendo el fix de producción**, no borrando una aserción: se deja
`app/src/components/Inscritos.jsx:574` como `inscripcion.tipoProcedencia || "—"` (lo que había antes del
fix) y el test DOM tiene que fallar; después se restaura `textoProcedencia(inscripcion)` y el test pasa.
Ese rojo demuestra que la prueba detecta el comportamiento, en vez de pasar con cualquier código.

La edición de `app/src/components/Inscritos.jsx` es **temporal**: solo para confirmar el rojo. Se revierte
con `git checkout -- app/src/components/Inscritos.jsx` y se comprueba con `git status` que al cerrar la
tarea solo queda modificado `app/tests/unit/inscritosComuna.test.js`.

El test anterior debe demostrar simultáneamente:

1. Que `Inscritos` se monta en jsdom.
2. Que la inscripción llega mediante el mock de `onSnapshot`.
3. Que el DOM contiene exactamente `Rancagua · Otra Comuna`, en las dos vistas (tabla de escritorio y
   tarjeta de móvil): `expect(celdas).toHaveLength(2)`.
4. Que existe el encabezado de columna `Giro, comuna y procedencia`.
5. Que las dos pruebas previas (la de `textoProcedencia` y la de inspección de fuente) siguen pasando.

### Comando exacto y salida esperada

Prueba aislada:

```bash
cd app && npx vitest run tests/unit/inscritosComuna.test.js
```

Salida esperada:

```text
✓ tests/unit/inscritosComuna.test.js (3 tests)
Test Files  1 passed (1)
Tests       3 passed (3)
```

El archivo tiene **3** pruebas: las dos que ya existían (no se eliminan ni se debilitan) y la nueva de DOM.
La línea base del archivo eran 2 pruebas; el total de la suite sube en uno, no en dos.

Regresión unitaria completa:

```bash
cd app && npm run test:unit
```

Salida esperada: todos los archivos pasan; el total de pruebas subidas queda en:

```text
Test Files  215 passed (215)
Tests       1871 passed | 1 skipped (1872)
```

(La suite tiene una prueba omitida desde antes de este carril: el total de la línea base era
`1870 passed | 1 skipped (1871)` y con el test nuevo queda `1871 passed | 1 skipped (1872)`.)

Suite de reglas de Firestore (`cd app && npm run test:reglas`): **no es puerta de esta tarea** y no se puede
poner en verde desde acá. Se midió **en el árbol sin modificar** de este carril (base `71bd86e7`) y ya venía
en rojo: `app/tests/reglas/firestore.rules.test.js` falla con `evaluation error at L1042:34` de
`app/firestore.rules` (9 pruebas). Es un estado previo de la rama, ajeno a este cambio (aquí solo se toca un
test unitario del front). Queda registrado en `anexo-1-critica-y-desviaciones.md`.

Nota sobre los comandos que traía el plan anterior (`npm test -- --run ...`): **no son ejecutables** en este
repo. `npm test` es `npm run test:unit && npm run test:reglas`, así que npm pasa los argumentos extra solo
al segundo comando de la cadena: `npm run test:reglas --run tests/unit/inscritosComuna.test.js` termina en
`firebase-tools emulators:exec ... "vitest run tests/reglas --no-file-parallelism" tests/unit/inscritosComuna.test.js`
y el emulador responde «Error: Too many arguments» (salida 1). Se ejecutaron tal cual y la salida real está
en `anexo-1-critica-y-desviaciones.md`: el fallo era del comando, no del código.

### Criterios de aceptación verificables

- `app/tests/unit/inscritosComuna.test.js` monta `Inscritos` con `@testing-library/react`.
- El test verifica en el DOM `Rancagua · Otra Comuna`, en las dos vistas (tabla de escritorio y tarjeta
  de móvil): `expect(celdas).toHaveLength(2)`.
- El test verifica el encabezado de columna `Giro, comuna y procedencia`.
- `onSnapshot` entrega una inscripción con `comunaOrigen: 'Rancagua'` y `tipoProcedencia: 'Otra Comuna'`.
- Las dos pruebas previas del archivo no se eliminan ni se debilitan.
- No cambia la firma de `ComboboxComuna`.
- Se conserva `className = ""` para el input y `className={ESTILO_INPUT}` desde el formulario.
- No se eliminan ni se mueven las constantes internas `ESTILO_OPCION`, `ESTILO_OPCION_ACTIVA` ni sus variantes `dark:`.
- No se agregan dependencias.
- El test aislado y la suite completa terminan con código de salida `0`.

## Fuera de alcance

- Cambiar la firma de `ComboboxComuna`.
- Quitar, renombrar u ofuscar cualquier variante `dark:`.
- Tratar el `className` existente del input como la Opción B: se conserva y no cuenta como prop nuevo de estilos.
- Agregar props nuevos para `ESTILO_OPCION`, `ESTILO_OPCION_ACTIVA` o estilos de la lista, ayuda u opciones.
- Mover estilos internos del combobox al formulario.
- Modificar la regex o los umbrales de la guarda de paleta.
- Modificar `EXCLUIDOS`, `SUPERFICIES` o `PENDIENTES`.
- Cambiar la API o el contrato del JSON de comunas.
- Tocar el formulario de venta del cajero.
- Tocar la exportación CSV.
- Agregar dependencias.
- Modificar producción o ampliar el alcance más allá de la prueba DOM de `Inscritos`.
- Revertir los commits de la functionality que ya están en la base del carril
  (`69deb9d..d69935f`): están integrados en `develop` y en `main` por cherry-pick del slug
  `vp-hotfix-formulario` y esta rama no se mergea.

PLAN_LISTO
