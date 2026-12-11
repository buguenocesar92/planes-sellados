## Diagnóstico

- La implementación funcional ya está terminada y la suite está verde. La única cobertura débil pendiente está en `app/tests/unit/inscritosComuna.test.js:15-20`: inspecciona el código fuente, pero no monta `Inscritos`; por tanto, puede pasar aunque el panel no renderice la comuna.
- `app/tests/unit/inscritosPorConfirmar.test.js` ya contiene el patrón local de mocks y montaje de panel que debe reutilizarse.
- El `className = ""` del `ComboboxComuna` es parte de la firma autorizada del plan v1 y se conserva únicamente para el `<input>` mediante `className={ESTILO_INPUT}`. No es la Opción B. `ESTILO_OPCION`, `ESTILO_OPCION_ACTIVA` y sus variantes `dark:` siguen siendo constantes internas.
- No se requiere modificar producción, API, JSON de comunas, regex, SQL ni configuración.

## Patrones de diseño (Refactoring Guru)

**No.** La corrección añade una prueba de integración de DOM usando los mocks ya existentes; no introduce una abstracción de producción que justifique un patrón de diseño.

## Tarea 1: Reforzar la prueba DOM de `Inscritos` y aclarar el contrato del combobox

### Archivos exactos

Modificar únicamente:

- `app/tests/unit/inscritosComuna.test.js`

No crear archivos ni modificar:

- `app/src/components/Inscritos.jsx`
- `app/src/components/ComboboxComuna.jsx`
- `app/tests/unit/formularioInscripcionA11y.test.js`
- dependencias o configuración del proyecto

### Qué cambiar

Conservar intacta la prueba existente de inspección de fuente y añadir una prueba DOM real. Mantener el import de `Inscritos` que ya usa el archivo; si el export actual es default, debe quedar:

```js
import Inscritos from '../../src/components/Inscritos.jsx';
```

Añadir los mocks de `firebase.js`, `useAuth.js`, `useFirestore.js` y `firebase/firestore`. `onSnapshot` debe invocar el callback con una inscripción que contenga exactamente:

```js
{
  id: 'inscripcion-rancagua-otra',
  comunaOrigen: 'Rancagua',
  tipoProcedencia: 'Otra Comuna'
}
```

El test nuevo debe ser equivalente a este bloque completo, ajustando solo el tipo de export/import ya existente en el archivo:

```jsx
import { cleanup, render, screen } from '@testing-library/react';
import {
  afterEach,
  beforeEach,
  describe,
  expect,
  it,
  vi,
} from 'vitest';
import Inscritos from '../../src/components/Inscritos.jsx';

const {
  inscripcion,
  onSnapshotMock,
  unsubscribeMock,
} = vi.hoisted(() => ({
  inscripcion: {
    id: 'inscripcion-rancagua-otra',
    nombre: 'Ana Pérez',
    rut: '11.111.111-1',
    giro: 'Comercio',
    comunaOrigen: 'Rancagua',
    tipoProcedencia: 'Otra Comuna',
    estado: 'pendiente',
  },
  onSnapshotMock: vi.fn(),
  unsubscribeMock: vi.fn(),
}));

vi.mock('../../src/lib/firebase.js', () => ({
  db: {},
}));

vi.mock('../../src/hooks/useAuth.js', () => {
  const useAuth = vi.fn(() => ({
    user: { uid: 'usuario-prueba' },
    loading: false,
    isAdmin: true,
    role: 'admin',
  }));

  return {
    default: useAuth,
    useAuth,
  };
});

vi.mock('../../src/hooks/useFirestore.js', () => {
  const state = Object.assign([inscripcion], {
    data: [inscripcion],
    documents: [inscripcion],
    loading: false,
    error: null,
  });

  const useFirestore = vi.fn(() => state);

  return {
    default: useFirestore,
    useFirestore,
  };
});

vi.mock('firebase/firestore', () => ({
  collection: vi.fn(() => ({})),
  doc: vi.fn(() => ({})),
  getDocs: vi.fn(async () => ({
    docs: [
      {
        id: inscripcion.id,
        data: () => ({ ...inscripcion }),
      },
    ],
  })),
  onSnapshot: onSnapshotMock,
  orderBy: vi.fn(),
  query: vi.fn((...parts) => ({ parts })),
  serverTimestamp: vi.fn(),
  where: vi.fn(),
}));

describe('Inscritos: comuna y procedencia', () => {
  beforeEach(() => {
    onSnapshotMock.mockImplementation((...args) => {
      const callback = [...args]
        .reverse()
        .find((argument) => typeof argument === 'function');

      callback?.({
        docs: [
          {
            id: inscripcion.id,
            data: () => ({ ...inscripcion }),
          },
        ],
        empty: false,
        size: 1,
      });

      return unsubscribeMock;
    });
  });

  afterEach(() => {
    cleanup();
    vi.clearAllMocks();
  });

  it('monta el panel y muestra comuna y procedencia en el DOM', async () => {
    render(<Inscritos />);

    expect(
      await screen.findByText('Rancagua · Otra Comuna', { exact: true }),
    ).toBeInTheDocument();

    expect(
      screen.getByRole('heading', {
        name: 'Giro, comuna y procedencia',
      }),
    ).toBeInTheDocument();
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

El test anterior debe demostrar simultáneamente:

1. Que `Inscritos` se monta en jsdom.
2. Que la inscripción llega mediante el mock de `onSnapshot`.
3. Que el DOM contiene exactamente `Rancagua · Otra Comuna`.
4. Que existe el encabezado `Giro, comuna y procedencia`.
5. Que la prueba anterior de inspección de fuente sigue pasando.

### Comando exacto y salida esperada

Prueba aislada:

```bash
cd app && npm test -- --run tests/unit/inscritosComuna.test.js
```

Salida esperada:

```text
✓ tests/unit/inscritosComuna.test.js (2 tests)
Test Files  1 passed (1)
Tests       2 passed (2)
```

Regresión completa:

```bash
cd app && npm test -- --run
```

Salida esperada: todos los archivos pasan; el total aumenta en un test respecto de la línea base, quedando aproximadamente en:

```text
Test Files  215 passed (215)
Tests       1871 passed (1871)
```

### Criterios de aceptación verificables

- `app/tests/unit/inscritosComuna.test.js` monta `Inscritos` con `@testing-library/react`.
- El test verifica en el DOM `Rancagua · Otra Comuna`.
- El test verifica el encabezado `Giro, comuna y procedencia`.
- `onSnapshot` entrega una inscripción con `comunaOrigen: 'Rancagua'` y `tipoProcedencia: 'Otra Comuna'`.
- La prueba de fuente existente no se elimina ni se debilita.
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

PLAN_LISTO
## Diagnóstico

- La implementación funcional ya está terminada y la suite está verde. La única cobertura débil pendiente está en `app/tests/unit/inscritosComuna.test.js:15-20`: inspecciona el código fuente, pero no monta `Inscritos`; por tanto, puede pasar aunque el panel no renderice la comuna.
- `app/tests/unit/inscritosPorConfirmar.test.js` ya contiene el patrón local de mocks y montaje de panel que debe reutilizarse.
- El `className = ""` del `ComboboxComuna` es parte de la firma autorizada del plan v1 y se conserva únicamente para el `<input>` mediante `className={ESTILO_INPUT}`. No es la Opción B. `ESTILO_OPCION`, `ESTILO_OPCION_ACTIVA` y sus variantes `dark:` siguen siendo constantes internas.
- No se requiere modificar producción, API, JSON de comunas, regex, SQL ni configuración.

## Patrones de diseño (Refactoring Guru)

**No.** La corrección añade una prueba de integración de DOM usando los mocks ya existentes; no introduce una abstracción de producción que justifique un patrón de diseño.

## Tarea 1: Reforzar la prueba DOM de `Inscritos` y aclarar el contrato del combobox

### Archivos exactos

Modificar únicamente:

- `app/tests/unit/inscritosComuna.test.js`

No crear archivos ni modificar:

- `app/src/components/Inscritos.jsx`
- `app/src/components/ComboboxComuna.jsx`
- `app/tests/unit/formularioInscripcionA11y.test.js`
- dependencias o configuración del proyecto

### Qué cambiar

Conservar intacta la prueba existente de inspección de fuente y añadir una prueba DOM real. Mantener el import de `Inscritos` que ya usa el archivo; si el export actual es default, debe quedar:

```js
import Inscritos from '../../src/components/Inscritos.jsx';
```

Añadir los mocks de `firebase.js`, `useAuth.js`, `useFirestore.js` y `firebase/firestore`. `onSnapshot` debe invocar el callback con una inscripción que contenga exactamente:

```js
{
  id: 'inscripcion-rancagua-otra',
  comunaOrigen: 'Rancagua',
  tipoProcedencia: 'Otra Comuna'
}
```

El test nuevo debe ser equivalente a este bloque completo, ajustando solo el tipo de export/import ya existente en el archivo:

```jsx
import { cleanup, render, screen } from '@testing-library/react';
import {
  afterEach,
  beforeEach,
  describe,
  expect,
  it,
  vi,
} from 'vitest';
import Inscritos from '../../src/components/Inscritos.jsx';

const {
  inscripcion,
  onSnapshotMock,
  unsubscribeMock,
} = vi.hoisted(() => ({
  inscripcion: {
    id: 'inscripcion-rancagua-otra',
    nombre: 'Ana Pérez',
    rut: '11.111.111-1',
    giro: 'Comercio',
    comunaOrigen: 'Rancagua',
    tipoProcedencia: 'Otra Comuna',
    estado: 'pendiente',
  },
  onSnapshotMock: vi.fn(),
  unsubscribeMock: vi.fn(),
}));

vi.mock('../../src/lib/firebase.js', () => ({
  db: {},
}));

vi.mock('../../src/hooks/useAuth.js', () => {
  const useAuth = vi.fn(() => ({
    user: { uid: 'usuario-prueba' },
    loading: false,
    isAdmin: true,
    role: 'admin',
  }));

  return {
    default: useAuth,
    useAuth,
  };
});

vi.mock('../../src/hooks/useFirestore.js', () => {
  const state = Object.assign([inscripcion], {
    data: [inscripcion],
    documents: [inscripcion],
    loading: false,
    error: null,
  });

  const useFirestore = vi.fn(() => state);

  return {
    default: useFirestore,
    useFirestore,
  };
});

vi.mock('firebase/firestore', () => ({
  collection: vi.fn(() => ({})),
  doc: vi.fn(() => ({})),
  getDocs: vi.fn(async () => ({
    docs: [
      {
        id: inscripcion.id,
        data: () => ({ ...inscripcion }),
      },
    ],
  })),
  onSnapshot: onSnapshotMock,
  orderBy: vi.fn(),
  query: vi.fn((...parts) => ({ parts })),
  serverTimestamp: vi.fn(),
  where: vi.fn(),
}));

describe('Inscritos: comuna y procedencia', () => {
  beforeEach(() => {
    onSnapshotMock.mockImplementation((...args) => {
      const callback = [...args]
        .reverse()
        .find((argument) => typeof argument === 'function');

      callback?.({
        docs: [
          {
            id: inscripcion.id,
            data: () => ({ ...inscripcion }),
          },
        ],
        empty: false,
        size: 1,
      });

      return unsubscribeMock;
    });
  });

  afterEach(() => {
    cleanup();
    vi.clearAllMocks();
  });

  it('monta el panel y muestra comuna y procedencia en el DOM', async () => {
    render(<Inscritos />);

    expect(
      await screen.findByText('Rancagua · Otra Comuna', { exact: true }),
    ).toBeInTheDocument();

    expect(
      screen.getByRole('heading', {
        name: 'Giro, comuna y procedencia',
      }),
    ).toBeInTheDocument();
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

El test anterior debe demostrar simultáneamente:

1. Que `Inscritos` se monta en jsdom.
2. Que la inscripción llega mediante el mock de `onSnapshot`.
3. Que el DOM contiene exactamente `Rancagua · Otra Comuna`.
4. Que existe el encabezado `Giro, comuna y procedencia`.
5. Que la prueba anterior de inspección de fuente sigue pasando.

### Comando exacto y salida esperada

Prueba aislada:

```bash
cd app && npm test -- --run tests/unit/inscritosComuna.test.js
```

Salida esperada:

```text
✓ tests/unit/inscritosComuna.test.js (2 tests)
Test Files  1 passed (1)
Tests       2 passed (2)
```

Regresión completa:

```bash
cd app && npm test -- --run
```

Salida esperada: todos los archivos pasan; el total aumenta en un test respecto de la línea base, quedando aproximadamente en:

```text
Test Files  215 passed (215)
Tests       1871 passed (1871)
```

### Criterios de aceptación verificables

- `app/tests/unit/inscritosComuna.test.js` monta `Inscritos` con `@testing-library/react`.
- El test verifica en el DOM `Rancagua · Otra Comuna`.
- El test verifica el encabezado `Giro, comuna y procedencia`.
- `onSnapshot` entrega una inscripción con `comunaOrigen: 'Rancagua'` y `tipoProcedencia: 'Otra Comuna'`.
- La prueba de fuente existente no se elimina ni se debilita.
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

PLAN_LISTO
