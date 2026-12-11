# req-portal (R6): portal Astro + React del módulo requerimientos

Rama `feature/req-portal` (sobre `feature/req-api`), worktree `/home/cesar/ai-worktrees/hefesto-req-portal`.
Spec: `docs/superpowers/specs/2026-11-26-modulo-requerimientos-design.md` (R6). v0 descartado por César: la
interfaz se diseña en código. **Parada obligatoria**: al terminar, las capturas se le muestran a César antes de
integrar; este carril no integra ni publica nada.

## Diagnóstico

- La API ya existe: `presets/modulos/requerimientos/routes/portal.php:14-17` monta `/api/requerimientos/v1` con
  `web` + `auth` + throttle. Autenticación por cookie de sesión y, en POST/PUT, cabecera `X-XSRF-TOKEN` con el valor
  (URL-decodificado) de la cookie `XSRF-TOKEN` (`README.md:174-176`, `securitySchemes` del OpenAPI).
- Contrato: `presets/modulos/requerimientos/resources/openapi/requerimientos-v1.json` (OpenAPI 3.1, `servers[0].url =
  /api/requerimientos/v1`). Esquemas: `Requerimiento`, `RequerimientoDetalle`, `Clarificacion`, `VistaPrevia`,
  `Comprobante`, `ComprobanteFirmado`, `Error` (`error` código estable o `message`), `ErrorDeValidacion`.
- `README.md:171-172`: «No trae interfaz: el portal Astro se sirve en el mismo origen, detrás del proxy». Por eso el
  portal es un sitio Astro **estático** con islas React que llaman a la API con `credentials: 'same-origin'`. No hay
  SSR, ni tokens en el cliente, ni otro host: la URL base es relativa y fija.
- El preset `presets/astro-react/archivos/frontend-astro/` define las convenciones a seguir: Astro `^6 || ^7`
  (`output: 'static'`, `trailingSlash: 'always'`, `build.format: 'directory'`), React 19.2, Tailwind 4 con
  `@tailwindcss/vite`, `src/styles/marca.css` (contrato de 20 primitivos `--marca-*` inyectados por entidad; **no
  hornea paleta**) y `src/styles/design-system.css` (tokens `--hf-*`, foco visible, reduced-motion). **No define modo
  oscuro**: el portal lo agrega (tarea 1).
- `<HefestoFlow />` no existe (spec, tabla de fase 0): R6 lo crea en el preset `astro-react` y el portal usa una copia
  idéntica, vigilada por un test de deriva.
- Estados (`Requerimiento.estado`): `borrador`, `en_clarificacion`, `aprobado_solicitante`, `en_construccion`,
  `desplegado_auditado`, `emergencia_fast_track`, `regularizacion_vencida`. El comprobante solo existe en
  `desplegado_auditado` (409/404 en otro caso).
- Versiones vigentes en npm (27-nov): astro 7.4.13, vitest 5.1.2, @testing-library/react 16.3.3, jsdom 31.0.1,
  openapi-typescript 7.13.0, @playwright/test 1.65.1. Comprueba con `npm view` antes de fijar rangos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**: State y Template Method.

Patrón: State
Patrón: Template Method

- **State** (asistente): el paso visible se deriva del `estado` del requerimiento, con 4 ramas (`describir`,
  `clarificar`, `aprobar`, final). REGLA DE CONVENIENCIA: «Conveniente cuando el objeto cambia de estado con 3 o más
  transiciones (switch/match de 3+ ramas)». Se cumple (4 ramas). Implementación liviana: una función pura
  `pasoDe(requerimiento)` y un componente por paso, no clases.
  ref: https://refactoring.guru/es/design-patterns/state
- **Template Method** (`HefestoFlow`): el componente fija la estructura accesible del flujo (lista de pasos,
  encabezado enfocable, región viva) y cada paso aporta solo su contenido. REGLA DE CONVENIENCIA: «Aplica Template
  Method sólo si se cumple alguna de las 2 condiciones de aplicabilidad». Se cumple la de varios clientes con el mismo
  esqueleto: el asistente del portal y el `@flow` del preset `astro-react` (spec, tabla de fase 0).
  ref: https://refactoring.guru/es/design-patterns/template-method
- `src/lib/api.ts` **no** es un Facade formal: tiene menos de 6 dependencias (regla de conveniencia de Facade); es un
  módulo de funciones.

## Reglas que aplican a todas las tareas

- Carpeta nueva: `presets/modulos/requerimientos/portal/` (Astro). Nada fuera de ella salvo `HefestoFlow.tsx` en el
  preset (tarea 3) y la sección del README del módulo (tarea 6).
- Tipos TS **generados** del OpenAPI con `openapi-typescript` en `src/lib/api.generated.ts`; `npm run api:check`
  falla si hay deriva. Nunca escribir los tipos de la API a mano.
- Accesibilidad WCAG 2.2 AA: label en cada campo, errores en texto unidos con `aria-describedby`, el estado nunca solo
  por color (texto + icono), foco visible, área táctil mínima 44×44 en botones, `prefers-reduced-motion`, contraste
  4.5:1 en claro y oscuro, `lang="es"`, enlace «Saltar al contenido principal».
- Seguridad: `codigo` se valida con `/^REQ-[0-9]{4}-[0-9]{4}$/` antes de armar cualquier URL (si no calza, la UI dice
  «Código no válido» y no hace fetch). `clarificacion` es entero. Nada de `dangerouslySetInnerHTML`. La descripción
  original nunca se vuelve a mostrar (la API no la devuelve): se muestra `descripcion_anonimizada`.
- Sin dependencias nuevas fuera de: las del preset, `openapi-typescript`, `vitest`, `@testing-library/react`,
  `@testing-library/user-event`, `@testing-library/jest-dom`, `jsdom`, `axe-core`, `@playwright/test`. Nada de Vue,
  jQuery, Svelte, librerías de UI completas ni CDN.
- Textos en español de Chile, tuteo neutro institucional («Describe lo que necesitas»).
- Commit local por tarea (`git commit --only -- <rutas>`), mensaje en español con el porqué. Sin push.

## Tarea 1: esqueleto del portal, tipos generados y modo oscuro

Crear `presets/modulos/requerimientos/portal/` con:
- `package.json` (`name: hefesto-requerimientos-portal`, `private`, `type: module`) con scripts `dev`, `build`,
  `preview`, `check` (`astro check && tsc --noEmit` o solo `tsc --noEmit` si `@astrojs/check` no está; no agregues
  dependencias para esto), `api:generate` (`openapi-typescript ../resources/openapi/requerimientos-v1.json -o
  src/lib/api.generated.ts`), `api:check` (genera a un temporal y compara; sale 1 si difiere), `test` (`vitest run`),
  `test:drift` (`node --test tests/drift.test.mjs`), `capturas` (tarea 6). `package-lock.json` versionado.
- `astro.config.mjs` igual al del preset más `base: '/requerimientos'`.
- `src/styles/marca.css` y `src/styles/design-system.css`: copias byte a byte de las del preset.
- `src/styles/portal.css`: modo oscuro. Redefine los `--hf-*` bajo `@media (prefers-color-scheme: dark)` en
  `:root:not(.light)` y bajo `:root.dark`, con valores neutros fijos (fondo ~#0f1115, superficie ~#171a21, texto
  ~#e8eaf0, atenuado ≥4.5:1 sobre la superficie, borde, y acento = `color-mix` del acento de marca con blanco para que
  mantenga ≥4.5:1). `color-scheme: light dark`. `body` con fondo explícito.
- `src/layouts/PortalLayout.astro`: `<html lang="es">`, meta viewport, title, skip-link a `#contenido-principal`,
  cabecera con el nombre «Requerimientos» y navegación (`Mis requerimientos` → `/requerimientos/`, `Nuevo` →
  `/requerimientos/nuevo/`) con `aria-current="page"` en la actual; `<main id="contenido-principal" tabindex="-1">`.
- `tests/drift.test.mjs`:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { readFileSync } from 'node:fs';

const preset = new URL('../../../../astro-react/archivos/frontend-astro/', import.meta.url);
const portal = new URL('../', import.meta.url);
const pares = [
  ['src/styles/marca.css', 'src/styles/marca.css'],
  ['src/styles/design-system.css', 'src/styles/design-system.css'],
  ['src/components/react/HefestoFlow.tsx', 'src/components/HefestoFlow.tsx'],
];
for (const [dePreset, dePortal] of pares) {
  test(`${dePortal} es idéntico al del preset astro-react`, () => {
    assert.equal(
      readFileSync(new URL(dePortal, portal), 'utf8'),
      readFileSync(new URL(dePreset, preset), 'utf8'),
    );
  });
}

test('el portal no fija host: la base de la API es relativa', () => {
  const api = readFileSync(new URL('src/lib/api.ts', portal), 'utf8');
  assert.match(api, /['"]\/api\/requerimientos\/v1['"]/);
  assert.doesNotMatch(api, /https?:\/\//);
});
```

(Los pares de HefestoFlow y `api.ts` quedan en rojo hasta las tareas 2 y 3; en esta tarea verifica los dos de CSS con
`--test-name-pattern`.)

Verificación: `cd presets/modulos/requerimientos/portal && npm ci && npm run api:check && node --test
--test-name-pattern='css' tests/drift.test.mjs && npm run build`.

## Tarea 2: cliente de la API

`src/lib/api.ts` exporta `CODIGO_RE`, `ApiError` (con `status`, `codigo?: string`, `campos?: Record<string,
string[]>`), `SesionExpirada extends ApiError`, y funciones tipadas con `api.generated.ts`: `listar()`,
`crear(datos)`, `detalle(codigo)`, `analizar(codigo)`, `responder(codigo, id, respuesta)`, `vistaPrevia(codigo)`,
`aprobar(codigo)`, `urlComprobantePdf(codigo)`. Base fija `'/api/requerimientos/v1'`. Todas: `credentials:
'same-origin'`, `Accept: application/json`; POST/PUT además `Content-Type: application/json` y `X-XSRF-TOKEN` con
`decodeURIComponent` de la cookie `XSRF-TOKEN` (si falta la cookie, primero `GET /sanctum/csrf-cookie` **no**: no hay
Sanctum; en su lugar lanza `SesionExpirada`). 401 y 419 → `SesionExpirada`. 422 → `ApiError` con `campos` desde
`errors`. Otro no-2xx → `ApiError` con `codigo = body.error` si existe. Código inválido → `ApiError(status 0, codigo
'codigo_invalido')` sin fetch. `src/lib/mensajes.ts` traduce `codigo`/status a un texto en español (al menos:
`codigo_invalido`, `gatekeeper_no_configurado`, 429, 503, 409, 403, red caída).

`tests/api.test.ts` (vitest, entorno jsdom):

```ts
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { ApiError, SesionExpirada, analizar, crear, detalle, responder } from '../src/lib/api';

const fetchMock = vi.fn();
beforeEach(() => {
  vi.stubGlobal('fetch', fetchMock);
  document.cookie = 'XSRF-TOKEN=abc%3D%3D; path=/';
});
afterEach(() => {
  fetchMock.mockReset();
  vi.unstubAllGlobals();
  document.cookie = 'XSRF-TOKEN=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/';
});
const json = (status: number, body: unknown) =>
  new Response(JSON.stringify(body), { status, headers: { 'Content-Type': 'application/json' } });

describe('api del portal', () => {
  it('POST manda la cookie de sesión y el XSRF decodificado a la ruta relativa', async () => {
    fetchMock.mockResolvedValue(json(201, { data: { codigo: 'REQ-2026-0001' } }));
    await crear({ departamento: 'Obras', sistema_destino: 'obras', descripcion: 'x'.repeat(30) });
    const [url, init] = fetchMock.mock.calls[0];
    expect(url).toBe('/api/requerimientos/v1/requerimientos');
    expect(init.method).toBe('POST');
    expect(init.credentials).toBe('same-origin');
    expect(new Headers(init.headers).get('X-XSRF-TOKEN')).toBe('abc==');
  });

  it('un código que no calza no llega a la red', async () => {
    await expect(detalle('../../admin')).rejects.toMatchObject({ codigo: 'codigo_invalido' });
    await expect(analizar('REQ-2026-0001/../x')).rejects.toBeInstanceOf(ApiError);
    expect(fetchMock).not.toHaveBeenCalled();
  });

  it('401 y 419 son sesión expirada', async () => {
    fetchMock.mockResolvedValueOnce(json(401, { message: 'Unauthenticated.' }));
    await expect(detalle('REQ-2026-0001')).rejects.toBeInstanceOf(SesionExpirada);
    fetchMock.mockResolvedValueOnce(json(419, { message: 'CSRF token mismatch.' }));
    await expect(analizar('REQ-2026-0001')).rejects.toBeInstanceOf(SesionExpirada);
  });

  it('422 trae los errores por campo', async () => {
    fetchMock.mockResolvedValue(json(422, { message: 'x', errors: { descripcion: ['Muy corta.'] } }));
    await expect(crear({ departamento: 'a', sistema_destino: 'b', descripcion: 'c' }))
      .rejects.toMatchObject({ status: 422, campos: { descripcion: ['Muy corta.'] } });
  });

  it('los errores de dominio exponen su código estable', async () => {
    fetchMock.mockResolvedValue(json(503, { error: 'gatekeeper_no_configurado' }));
    await expect(analizar('REQ-2026-0001')).rejects.toMatchObject({ status: 503, codigo: 'gatekeeper_no_configurado' });
  });

  it('la clarificación va por PUT con id entero', async () => {
    fetchMock.mockResolvedValue(json(200, { data: {} }));
    await responder('REQ-2026-0001', 7, 'Sí');
    const [url, init] = fetchMock.mock.calls[0];
    expect(url).toBe('/api/requerimientos/v1/requerimientos/REQ-2026-0001/clarificaciones/7');
    expect(init.method).toBe('PUT');
    expect(JSON.parse(init.body)).toEqual({ respuesta: 'Sí' });
  });

  it('sin cookie XSRF no intenta el POST', async () => {
    document.cookie = 'XSRF-TOKEN=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/';
    await expect(analizar('REQ-2026-0001')).rejects.toBeInstanceOf(SesionExpirada);
    expect(fetchMock).not.toHaveBeenCalled();
  });
});
```

Ajusta la forma exacta de las respuestas (`data` u objeto plano) a lo que diga el OpenAPI, no al test: si el contrato
no envuelve en `data`, cambia los mocks y deja escrito en el commit por qué.

Verificación: `npx vitest run tests/api.test.ts && node --test tests/drift.test.mjs --test-name-pattern='host'`.

## Tarea 3: `<HefestoFlow />` en el preset (Template Method)

`presets/astro-react/archivos/frontend-astro/src/components/react/HefestoFlow.tsx` y copia idéntica en
`portal/src/components/HefestoFlow.tsx`. API:

```ts
export interface PasoFlow { id: string; titulo: string; descripcion?: string }
export interface HefestoFlowProps {
  pasos: PasoFlow[];          // 2..6
  actual: string;             // id del paso visible
  etiqueta: string;           // nombre accesible del flujo (aria-label del <nav>)
  children: React.ReactNode;  // contenido del paso actual
  aviso?: string;             // texto para la región viva (role="status")
}
```

Estructura: `<nav aria-label={etiqueta}><ol>` con un `<li>` por paso; el actual con `aria-current="step"`; los
completos muestran «Completado» en texto (visualmente oculto está bien) además del icono; numeración visible
«Paso N de M». Debajo, `<section aria-labelledby>` con un `<h2 tabIndex={-1}>` del paso actual que **recibe el foco
cuando `actual` cambia** (no en el primer render). Región `role="status"` con `aviso`. Sin animación si
`prefers-reduced-motion`. En móvil (<640px) la lista se muestra compacta («Paso 2 de 3 · Responder preguntas»).

`portal/tests/hefesto-flow.test.tsx`:

```tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import axe from 'axe-core';
import { HefestoFlow } from '../src/components/HefestoFlow';

const pasos = [
  { id: 'describir', titulo: 'Describir' },
  { id: 'clarificar', titulo: 'Responder preguntas' },
  { id: 'aprobar', titulo: 'Revisar y aprobar' },
];

describe('HefestoFlow', () => {
  it('marca el paso actual y numera', () => {
    render(<HefestoFlow pasos={pasos} actual="clarificar" etiqueta="Nuevo requerimiento"><p>x</p></HefestoFlow>);
    const nav = screen.getByRole('navigation', { name: 'Nuevo requerimiento' });
    const actual = nav.querySelector('[aria-current="step"]');
    expect(actual?.textContent).toContain('Responder preguntas');
    expect(screen.getByText(/Paso 2 de 3/)).toBeTruthy();
    expect(screen.getByRole('heading', { level: 2, name: 'Responder preguntas' })).toBeTruthy();
    expect(nav.textContent).toContain('Completado');
  });

  it('mueve el foco al encabezado al cambiar de paso, no al montar', () => {
    const { rerender } = render(<HefestoFlow pasos={pasos} actual="describir" etiqueta="F"><p>a</p></HefestoFlow>);
    expect(document.activeElement).toBe(document.body);
    rerender(<HefestoFlow pasos={pasos} actual="aprobar" etiqueta="F"><p>b</p></HefestoFlow>);
    expect(document.activeElement).toBe(screen.getByRole('heading', { level: 2, name: 'Revisar y aprobar' }));
  });

  it('anuncia el aviso en una región viva', () => {
    render(<HefestoFlow pasos={pasos} actual="describir" etiqueta="F" aviso="Guardado"><p>a</p></HefestoFlow>);
    expect(screen.getByRole('status').textContent).toBe('Guardado');
  });

  it('no tiene violaciones axe', async () => {
    const { container } = render(<HefestoFlow pasos={pasos} actual="clarificar" etiqueta="F"><p>a</p></HefestoFlow>);
    const r = await axe.run(container, { rules: { 'color-contrast': { enabled: false } } });
    expect(r.violations).toEqual([]);
  });
});
```

Verificación: `npx vitest run tests/hefesto-flow.test.tsx && node --test tests/drift.test.mjs`.

## Tarea 4: asistente de 3 pasos (`/requerimientos/nuevo/`)

`src/pages/nuevo/index.astro` monta `<Asistente client:load />`. `src/components/Asistente.tsx` usa `HefestoFlow` con
los pasos de la tarea 3. El paso se deriva del estado (State): sin requerimiento o `borrador` → `describir`;
`en_clarificacion` con `clarificaciones_pendientes > 0` → `clarificar`; `en_clarificacion` con 0 pendientes →
`aprobar`; `aprobado_solicitante` o posterior → pantalla final con el código, la huella y el enlace al seguimiento.
Si la URL trae `?codigo=` válido, retoma ese requerimiento (`detalle`).

- **Describir**: campos `Departamento` (texto, máx. 80), `Sistema` (texto con `pattern` `^[a-z0-9][a-z0-9-]{0,62}$`
  y ayuda «En minúsculas, con guiones, p. ej. `obras-municipales`»), `Describe lo que necesitas` (textarea 20–8000,
  contador de caracteres en texto). Ayuda visible: «No incluyas RUT, nombres ni datos de vecinos: el texto se
  anonimiza antes de cualquier servicio externo». Validación en cliente con los mismos límites del OpenAPI; errores
  en texto bajo el campo (`aria-describedby`, `aria-invalid`) y foco al primer campo con error. Botón «Enviar a
  análisis»: `crear` y luego `analizar`; mientras tanto el botón queda `aria-disabled` con texto «Analizando…».
- **Clarificar**: una tarjeta por clarificación (`fieldset` + `legend` = `pregunta`, etiqueta del eje en texto, marca
  «Obligatoria» si `bloqueante`). `tipo: opcion` → radios; `texto` → textarea (máx. 500). «Guardar respuesta» llama a
  `responder` y refresca `detalle`. Las respondidas muestran la respuesta y «Cambiar».
- **Aprobar**: `vistaPrevia` muestra departamento, sistema, la descripción anonimizada, preguntas y respuestas y la
  `huella` (SHA-256, en `<code>` con botón «Copiar huella»). Casilla obligatoria «Confirmo que esta descripción es lo
  que necesito» y botón «Aprobar y sellar» (`aprobar`), deshabilitado mientras haya pendientes bloqueantes, con el
  motivo en texto.
- Errores: `SesionExpirada` → aviso «Tu sesión terminó. Vuelve a iniciar sesión» con enlace a `/login` (ruta fija,
  sin parámetro de retorno). Otros → `mensajes.ts` en un `role="alert"`.

`tests/asistente.test.tsx` (mockea `../src/lib/api` con `vi.mock`):

```tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import * as api from '../src/lib/api';
import { Asistente } from '../src/components/Asistente';

vi.mock('../src/lib/api', async (orig) => {
  const real = await orig<typeof import('../src/lib/api')>();
  return { ...real, crear: vi.fn(), analizar: vi.fn(), detalle: vi.fn(), responder: vi.fn(), vistaPrevia: vi.fn(), aprobar: vi.fn() };
});

const base = {
  codigo: 'REQ-2026-0007', departamento: 'Obras', sistema_destino: 'obras', canal_origen: 'portal_web',
  descripcion_anonimizada: 'Necesito registrar permisos de [PERSONA].', es_emergencia: false,
  fecha_limite_regularizacion: null, hash_integridad_sha256: null, version_actual: 1, aprobado_en: null,
  creado_en: '2026-11-27T12:00:00Z', pr: null,
};
const pregunta = { id: 3, eje_tecnico: 'rbac', pregunta: '¿Quién puede aprobar?', tipo: 'opcion',
  opciones: ['Jefatura', 'Cualquiera'], bloqueante: true, respuesta: null, respondido_en: null };

beforeEach(() => { vi.clearAllMocks(); window.history.replaceState({}, '', '/requerimientos/nuevo/'); });

describe('Asistente', () => {
  it('valida en cliente y enfoca el primer error sin llamar a la API', async () => {
    render(<Asistente />);
    await userEvent.click(screen.getByRole('button', { name: 'Enviar a análisis' }));
    expect(api.crear).not.toHaveBeenCalled();
    const dep = screen.getByLabelText('Departamento');
    expect(dep.getAttribute('aria-invalid')).toBe('true');
    expect(document.activeElement).toBe(dep);
  });

  it('crea, analiza y pasa a responder preguntas', async () => {
    vi.mocked(api.crear).mockResolvedValue({ ...base, estado: 'borrador', clarificaciones_pendientes: 0 } as never);
    vi.mocked(api.analizar).mockResolvedValue({ ...base, estado: 'en_clarificacion', clarificaciones_pendientes: 1, clarificaciones: [pregunta] } as never);
    vi.mocked(api.detalle).mockResolvedValue({ ...base, estado: 'en_clarificacion', clarificaciones_pendientes: 1, clarificaciones: [pregunta] } as never);
    render(<Asistente />);
    await userEvent.type(screen.getByLabelText('Departamento'), 'Obras');
    await userEvent.type(screen.getByLabelText(/Sistema/), 'obras');
    await userEvent.type(screen.getByLabelText('Describe lo que necesitas'), 'Necesito registrar permisos de obra menor.');
    await userEvent.click(screen.getByRole('button', { name: 'Enviar a análisis' }));
    await waitFor(() => expect(screen.getByRole('heading', { level: 2, name: 'Responder preguntas' })).toBeTruthy());
    expect(screen.getByRole('group', { name: /¿Quién puede aprobar\?/ })).toBeTruthy();
    expect(screen.getByText('Obligatoria')).toBeTruthy();
  });

  it('no deja aprobar con pendientes bloqueantes y sí cuando no hay', async () => {
    window.history.replaceState({}, '', '/requerimientos/nuevo/?codigo=REQ-2026-0007');
    vi.mocked(api.detalle).mockResolvedValue({ ...base, estado: 'en_clarificacion', clarificaciones_pendientes: 0,
      clarificaciones: [{ ...pregunta, respuesta: 'Jefatura', respondido_en: '2026-11-27T12:05:00Z' }] } as never);
    vi.mocked(api.vistaPrevia).mockResolvedValue({ codigo: base.codigo, departamento: 'Obras', sistema_destino: 'obras',
      descripcion_anonimizada: base.descripcion_anonimizada, clarificaciones: [{ eje_tecnico: 'rbac', pregunta: pregunta.pregunta, respuesta: 'Jefatura' }],
      clarificaciones_pendientes: 0, sellado: false, huella: 'a'.repeat(64) } as never);
    vi.mocked(api.aprobar).mockResolvedValue({ ...base, estado: 'aprobado_solicitante', hash_integridad_sha256: 'a'.repeat(64), clarificaciones_pendientes: 0 } as never);
    render(<Asistente />);
    await waitFor(() => expect(screen.getByText('a'.repeat(64))).toBeTruthy());
    const aprobar = screen.getByRole('button', { name: 'Aprobar y sellar' });
    await userEvent.click(aprobar);
    expect(api.aprobar).not.toHaveBeenCalled(); // falta la confirmación
    await userEvent.click(screen.getByLabelText('Confirmo que esta descripción es lo que necesito'));
    await userEvent.click(aprobar);
    await waitFor(() => expect(api.aprobar).toHaveBeenCalledWith('REQ-2026-0007'));
    expect(await screen.findByText(/REQ-2026-0007/)).toBeTruthy();
  });

  it('la sesión expirada ofrece volver a entrar sin parámetro de retorno', async () => {
    window.history.replaceState({}, '', '/requerimientos/nuevo/?codigo=REQ-2026-0007');
    vi.mocked(api.detalle).mockRejectedValue(new api.SesionExpirada(401));
    render(<Asistente />);
    const enlace = await screen.findByRole('link', { name: /iniciar sesión/i });
    expect(enlace.getAttribute('href')).toBe('/login');
  });

  it('un ?codigo= manipulado no se usa', async () => {
    window.history.replaceState({}, '', '/requerimientos/nuevo/?codigo=../../x');
    render(<Asistente />);
    expect(api.detalle).not.toHaveBeenCalled();
    expect(screen.getByRole('heading', { level: 2, name: 'Describir' })).toBeTruthy();
  });
});
```

Si el constructor de `SesionExpirada` necesita otra firma, ajústala en ambos lados y déjalo dicho en el commit.

Verificación: `npx vitest run tests/asistente.test.tsx && npm run build`.

## Tarea 5: mis requerimientos y seguimiento

- `src/pages/index.astro` → `<MisRequerimientos client:load />`: tabla accesible (`<table>` con `<caption>`
  «Mis requerimientos», encabezados `scope="col"`) con Código (enlace a `/requerimientos/ver/?codigo=…`), Sistema,
  Estado (`EstadoInsignia`), Preguntas pendientes, Creado (fecha `es-CL`). En <640px se muestra como lista de
  tarjetas con la misma información. Estado vacío: «Aún no tienes requerimientos» + enlace «Crear el primero».
  Estado de carga con texto «Cargando…» en `role="status"`.
- `src/components/EstadoInsignia.tsx`: texto legible por estado (`borrador` → «Borrador», `en_clarificacion` →
  «Con preguntas», `aprobado_solicitante` → «Aprobado», `en_construccion` → «En construcción», `desplegado_auditado`
  → «Desplegado», `emergencia_fast_track` → «Emergencia», `regularizacion_vencida` → «Regularización vencida») + icono
  `lucide-react` con `aria-hidden`; el color es solo apoyo.
- `src/pages/ver/index.astro` → `<Seguimiento client:load />`: lee `?codigo=`, valida con `CODIGO_RE` (si no calza:
  «Código no válido» y enlace a la lista). Muestra datos, `EstadoInsignia`, línea de estados como `<ol>` (el actual con
  `aria-current="step"`), clarificaciones con respuestas, la huella si existe, el PR si existe (`pr.url` solo si es
  `https://github.com/…`, si no, texto plano), aviso de plazo si `es_emergencia` con `fecha_limite_regularizacion`, y
  «Descargar comprobante (PDF)» (`urlComprobantePdf`) **solo** en `desplegado_auditado`. En `borrador` o
  `en_clarificacion`, enlace «Continuar» a `/requerimientos/nuevo/?codigo=…`.

`tests/seguimiento.test.tsx`:

```tsx
import { render, screen } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import * as api from '../src/lib/api';
import { Seguimiento } from '../src/components/Seguimiento';
import { MisRequerimientos } from '../src/components/MisRequerimientos';

vi.mock('../src/lib/api', async (orig) => {
  const real = await orig<typeof import('../src/lib/api')>();
  return { ...real, listar: vi.fn(), detalle: vi.fn() };
});
const base = { codigo: 'REQ-2026-0007', departamento: 'Obras', sistema_destino: 'obras', canal_origen: 'portal_web',
  descripcion_anonimizada: 'Texto', es_emergencia: false, fecha_limite_regularizacion: null,
  hash_integridad_sha256: 'b'.repeat(64), version_actual: 1, aprobado_en: '2026-11-27T13:00:00Z',
  creado_en: '2026-11-27T12:00:00Z', clarificaciones_pendientes: 0, pr: null, clarificaciones: [] };
const ir = (q: string) => window.history.replaceState({}, '', `/requerimientos/ver/${q}`);
beforeEach(() => vi.clearAllMocks());

describe('Seguimiento', () => {
  it('ofrece el comprobante solo con el requerimiento desplegado', async () => {
    ir('?codigo=REQ-2026-0007');
    vi.mocked(api.detalle).mockResolvedValue({ ...base, estado: 'desplegado_auditado' } as never);
    render(<Seguimiento />);
    const pdf = await screen.findByRole('link', { name: /Descargar comprobante/ });
    expect(pdf.getAttribute('href')).toBe('/api/requerimientos/v1/requerimientos/REQ-2026-0007/comprobante.pdf');
    expect(screen.getByText('Desplegado')).toBeTruthy();
  });

  it('no ofrece comprobante antes de desplegar y marca el paso actual', async () => {
    ir('?codigo=REQ-2026-0007');
    vi.mocked(api.detalle).mockResolvedValue({ ...base, estado: 'en_construccion' } as never);
    const { container } = render(<Seguimiento />);
    await screen.findAllByText('En construcción');
    expect(screen.queryByRole('link', { name: /Descargar comprobante/ })).toBeNull();
    expect(container.querySelector('[aria-current="step"]')?.textContent).toContain('En construcción');
  });

  it('no enlaza un PR fuera de github.com', async () => {
    ir('?codigo=REQ-2026-0007');
    vi.mocked(api.detalle).mockResolvedValue({ ...base, estado: 'en_construccion', pr: { url: 'javascript:alert(1)', numero: 1 } } as never);
    render(<Seguimiento />);
    await screen.findAllByText('En construcción');
    expect(document.querySelector('a[href^="javascript:"]')).toBeNull();
  });

  it('un código manipulado no llega a la API', () => {
    ir('?codigo=REQ-2026-0007%2F..%2Fadmin');
    render(<Seguimiento />);
    expect(screen.getByText('Código no válido')).toBeTruthy();
    expect(api.detalle).not.toHaveBeenCalled();
  });
});

describe('MisRequerimientos', () => {
  it('lista con estado en texto y enlace al seguimiento', async () => {
    vi.mocked(api.listar).mockResolvedValue([{ ...base, estado: 'en_clarificacion', clarificaciones_pendientes: 2 }] as never);
    render(<MisRequerimientos />);
    const enlace = await screen.findByRole('link', { name: 'REQ-2026-0007' });
    expect(enlace.getAttribute('href')).toBe('/requerimientos/ver/?codigo=REQ-2026-0007');
    expect(screen.getByText('Con preguntas')).toBeTruthy();
  });

  it('estado vacío invita a crear', async () => {
    vi.mocked(api.listar).mockResolvedValue([] as never);
    render(<MisRequerimientos />);
    expect(await screen.findByText('Aún no tienes requerimientos')).toBeTruthy();
    expect(screen.getByRole('link', { name: 'Crear el primero' }).getAttribute('href')).toBe('/requerimientos/nuevo/');
  });
});
```

Ajusta la forma de `pr` (campos) y de `listar()` (arreglo o `{data}`) al OpenAPI, no al test, y dilo en el commit.

Verificación: `npx vitest run && npm run build`.

## Tarea 6: capturas, axe en navegador real y documentación

- `tests/e2e/portal.spec.ts` + `playwright.config.ts` (chromium; `webServer`: `npm run build && npm run preview --
  --port 4329`; `baseURL` `http://127.0.0.1:4329`). Cada prueba intercepta `**/api/requerimientos/v1/**` con
  `page.route` y datos de ejemplo ficticios (sin RUT ni nombres reales), y pone la cookie `XSRF-TOKEN`. Para cada
  pantalla (lista con datos, lista vacía, asistente paso 1 con un error de validación, paso 2 con dos preguntas, paso 3
  con huella, seguimiento desplegado) × viewport (1280×800 y 390×844) × `colorScheme` (`light`, `dark`):
  1. corre `axe-core` inyectado (`page.addScriptTag({ path: require.resolve('axe-core') })`) con reglas WCAG 2.2 AA
     (`runOnly: ['wcag2a','wcag2aa','wcag21a','wcag21aa','wcag22aa']`), **incluido `color-contrast`**, y exige cero
     violaciones;
  2. guarda la captura de página completa en `../../../../.superpowers/minimax/req-portal/capturas/<pantalla>-<ancho>-<esquema>.png`.
  Además, una prueba de teclado: en el asistente, solo con `Tab`/`Shift+Tab`/`Espacio`/`Enter` se completa el paso 1
  y el foco termina en el encabezado del paso 2; el foco siempre es visible (el elemento enfocado tiene `outline`
  distinto de `none`).
- Paleta para las capturas: inyecta en `marca.css` (solo en la copia de prueba, no en el archivo versionado) los
  primitivos de la entidad `hefesto` con la misma herramienta que usa el preset (`tools/aplicar-frontend-astro-react.php`
  / `tools/paletas-de-entidad.php`); si esa herramienta no permite hacerlo aislado, usa un `marca.capturas.css` que
  Playwright agrega con `page.addStyleTag` y explica cómo en el README. No inventes una paleta nueva.
- Script `capturas` en `package.json`: `playwright test`.
- `presets/modulos/requerimientos/README.md`: sección «Portal» (qué pantallas hay, cómo se construye, que se sirve
  estático en el mismo origen bajo `/requerimientos/` detrás del proxy y que `/requerimientos/*` debe ir al `dist/` y
  `/api/requerimientos/v1/*` a Laravel; que no hay host configurable a propósito).
- `.gitignore` del portal: `node_modules/`, `dist/`, `test-results/`, `playwright-report/`, `.astro/`.

Verificación final (cada una con `verificar.sh … final`):
- `cd presets/modulos/requerimientos/portal && npm run api:check && npm run check && npx vitest run && node --test tests/drift.test.mjs && npm run build`
- `cd presets/modulos/requerimientos/portal && npx playwright install chromium && npm run capturas` (24 capturas en
  `.superpowers/minimax/req-portal/capturas/`, cero violaciones axe)
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- Integrar el portal al instalador del módulo (`module add`) o al proxy/Caddy de un proyecto: va después de que César
  vea las capturas.
- Emergencia (`POST …/emergencia`): requiere rol y MFA reciente; queda para un carril propio.
- Cambiar la API, el OpenAPI o cualquier archivo PHP del módulo. Si el contrato no alcanza para una pantalla, se
  reporta, no se cambia.
- Push, PR o CI.
- El aviso conocido de `data-py/src/hefesto_crud` (lecturas sin auth): viene de develop y se trata aparte.

PLAN_LISTO
