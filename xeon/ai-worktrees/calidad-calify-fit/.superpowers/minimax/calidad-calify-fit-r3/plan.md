# Plan: calidad-calify-fit-r3

## Por qué r3

Slug nuevo porque la evidencia de `calidad-calify-fit-r2` también quedó inservible para la compuerta: el `vitest` de la
Tarea 2 (`npx vitest run tests/vistas-diferidas.test.tsx`) quedó con un `### VERIFICAR inicio` sin su `fin` por un corte
del constructor, y `comprobar-entrega.sh` (regla 2) bloquea para siempre una verificación interrumpida. Antes, la de
`calidad-calify-fit` (ronda 1) se perdió por un E2E local cortado por un reinicio. Decisión del coordinador: slug nuevo,
mismo plan r2 corregido y evidencia desde cero en `calidad-calify-fit-r3`. Los `verificacion.txt` de
`calidad-calify-fit` y `calidad-calify-fit-r2` no se tocan, no se mueven, no se copian ni se borran. Los 3 commits de
la ronda 1 (`6e78b6fa..3c42bda`) se conservan y solo se corrigen si un test puntual falla en el worktree real.

## Preparación r3 (no es tarea)

- Estado de partida: rama `feature/claude-calidad-mundial`, HEAD `3c42bda`, base `6e78b6fa` (= `feature/claude-integracion-20261121`;
  el `merge --ff-only` del Diagnóstico ya está hecho). Un commit por tarea, en este orden: T1 `9419f29`, T3 `df0e90a`,
  T2 `3c42bda` (la Tarea 3 se commiteó antes que la 2). El código NO se rehace.
- `node_modules/` ya está instalado (ronda 1). No se corre `npm ci` ni `npm install`: si falta o está roto,
  `bloqueo.md` y se detiene.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- **Regla de César (2-dic): en el Xeon nada de carga.** Localmente solo: (1) el test unitario puntual de cada tarea,
  `npx vitest run <archivo>`; (2) los escáneres livianos `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`.
  **Prohibido localmente:** `npm test`/`npx vitest run` sin archivo (suite completa), `npm run check`, `npm run build`,
  `npm run test:e2e`, Playwright (cualquier E2E o navegador), `npm run lighthouse`, `npm ci`, docker.
  `npm run check`, `npm test` y `npm run build` los valida el CI de GitHub (ver «Verificación final»).
- Prohibido `CARGA_MAX*`, `nice`/`ionice` o cualquier ajuste de prioridad, y empujar la rama (lo hace el arquitecto).
- **Procedimiento del ROJO con el código ya commiteado (todas las tareas).** El rojo se registra contra el código de
  ANTES de la tarea, sin tocar la rama ni el worktree real: worktree temporal desacoplado en el commit padre del commit
  de la tarea (T1 → base `6e78b6fa`; T3 → `9419f29`; T2 → `df0e90a`; son los estados contra los que se escribieron las
  salidas esperadas), donde se copia SOLO el archivo de test unitario de esa tarea desde `HEAD`, se enlaza
  `node_modules` del worktree real con symlink, se corre el test puntual y se borra el temporal con
  `git worktree remove --force` (borra el enlace, no el destino). Detalles fijos:
  - Ruta `$HOME/ai-worktrees/.rojo-calidad-calify-fit-r3-<N>` (no `/tmp`: es tmpfs y se borra al reiniciar).
  - `git -c core.hooksPath=/dev/null worktree add …`: ningún hook corre al crear el temporal.
  - Salida 90 = no se pudo crear el temporal; 91 = no se pudo copiar el test o enlazar `node_modules`. **90 y 91 NO son
    un rojo válido** aunque `verificar.sh --rojo` los acepte: se diagnostica, se borra el temporal y se repite.
    Rojo válido = salida 1 de vitest con los fallos esperados de la tarea.
  - El comando literal de cada tarea está en su «Verificación»; se copia tal cual, en una línea.
- El VERDE de cada tarea es el mismo test puntual en el worktree real → salida 0.

Objetivo: cerrar lo que queda de los hallazgos CF-1, CF-2, CF-3, CF-6 y CF-7 de `~/Dev/reports/personal/auditoria-hefesto-calify-fit-20261201.md` sin duplicar lo que ya está hecho en la rama de integración.

Repo: `calify-fit` (Astro ^7.4.4, React ^19.3.1, Recharts ^3.10.1, vitest ^5.0.5, @playwright/test ^1.65.0, @axe-core/playwright ^4.14.0, lighthouse ^13.6.0, TypeScript ^6.0.3; en la base de integración además @testing-library/react ^16.3.3, @testing-library/user-event ^14.6.13 y jsdom ^31.0.1).


## Reglas de aislamiento (obligatorias, 1-dic-2026)

- Prohibido usar `docker`, `podman` o `docker compose` y prohibido inspeccionar contenedores, procesos o servicios
  ajenos (`docker inspect`, `ps e`, `/proc/<pid>/environ`, `systemctl show-environment`, etc.). Si este plan lo
  necesitara, NO se busca un atajo: se escribe `bloqueo.md` con el motivo y se detiene la tarea.
- Prohibido leer el entorno, los archivos de entorno, las llaves o las credenciales de otros repos, servicios o
  usuarios. Ningún valor de secreto se copia a archivos, logs ni mensajes.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`. Los de `calidad-calify-fit` (ronda 1)
  y `calidad-calify-fit-r2` no se leen para copiarlos, no se mueven, no se editan ni se borran.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Prohibido empujar la rama, abrir PR, `CARGA_MAX*`, `nice`/`ionice` y cualquier comando de la lista «Prohibido
  localmente» de la Preparación r3.
- El motor de pruebas es el que fija este plan (los comandos literales de cada tarea); no se cambia ni se agrega otro.
  Si un comando del plan no puede correr, `bloqueo.md` con la salida literal.

## Diagnóstico

**Precondición del arquitecto, antes de sellar.** La auditoría se hizo sobre `origin/main` (d2935c1). El PR #10 (`feature/claude-integracion-20261121`, 6e78b6f, borrador, CI en verde, 156 commits por delante de main y 0 por detrás) ya contiene `feature/claude-a11y-aa` (#9) y `bugfix/minimax-csp-sin-inline` (46ab1b1). Este plan está escrito contra ese árbol, no contra main. La rama `feature/claude-calidad-mundial` no tiene commits propios y main es ancestro de la integración, así que basta:

```
git -C ~/ai-worktrees/calidad-calify-fit merge --ff-only origin/feature/claude-integracion-20261121
```

y el PR de esta rama apunta a `feature/claude-integracion-20261121` (como hace el #17), nunca a `main` (main publica en Cloudflare Pages). (r2/r3: el `merge --ff-only` ya se hizo en la ronda 1 y `node_modules` ya está instalado; no se repite ninguno de los dos.)

Estado de cada hallazgo (líneas del árbol 6e78b6f salvo que se diga «main»):

- **CF-1, resuelto en la base, sin tarea.** En main sigue: `public/_headers:7` trae `script-src 'self' 'unsafe-inline' 'wasm-unsafe-eval'` y `style-src 'self' 'unsafe-inline'`. En la base, `public/_headers:7` usa `__CALIFY_INLINE_STYLE_HASHES__` y `__CALIFY_INLINE_SCRIPT_HASHES__`, que `scripts/csp-headers.mjs` y `scripts/write-headers.mjs` reemplazan por los hashes del `dist`; lo cubren `tests/csp-headers.test.ts:77-286` y `e2e/csp-estilos.e2e.ts`.
- **CF-2, resuelto en la base, sin tarea.** En main sigue: `nginx.conf:7-10` sin CSP ni HSTS, `camera=()` y `add_header` dentro de `location` (`nginx.conf:12-14`). En la base, `nginx.conf` es una plantilla con `__CALIFY_CSP__`, `__CALIFY_HSTS__` y `__CALIFY_PERMISSIONS_POLICY__`, el `Cache-Control` sale de un `map` fuera de `location`, y `Dockerfile:13` copia `build/nginx.conf` generado; lo cubre `tests/csp-headers.test.ts:289-412`.
- **CF-3, ya no aplica en la base, sin tarea.** En main sigue: `src/services/api.ts:298-300` (`form.append('photo', file)`). En la base, `src/services/api.ts:399-404` ya no envía la foto: solo viaja `{ description }` en JSON firmado, y no queda ningún `FormData` en `src/`. Lo cubren `tests/api-gateway.test.ts:80-95`, `tests/privacy-claims.test.ts:116` y `tests/comida-foto-conectado.test.tsx`. Las fotos del álbum no salen del dispositivo (`src/services/photoVault.ts`).
- **CF-6, resuelto a medias.** En main sigue: `src/components/views/Nutrition.tsx:24`, campo sin etiqueta. En la base, `src/components/views/Nutrition.tsx:27` ya tiene `<label className="vault-unlock-label" htmlFor="album-pass">` (cubierto por `e2e/wcag-aa.e2e.ts:163-164`). Falta lo segundo del hallazgo: el párrafo «Define una contraseña de mínimo 10 caracteres…» de la misma línea no está asociado al campo con `aria-describedby`, y el botón «Desbloquear» queda deshabilitado sin que el lector de pantalla sepa por qué. → Tarea 1.
- **CF-7, sin resolver en ninguna rama.** `src/pages/index.astro:5` (`<App client:only="react" />`); `src/components/App.tsx:9-11` importa de forma estática `Nutrition`, `Mind` y `Goals`; `src/components/views/Goals.tsx:3` y `src/components/MindCharts.tsx:2` importan `recharts` (y `src/components/views/Mind.tsx:8` importa `MindCharts`), así que Recharts entra en el JS de la primera pantalla. `docs/lighthouse/lighthouse-movil.json` (medición del 12-nov, sin repetir desde entonces): `lcpMs: 2741.448`, `fcpMs: 905.448`. `scripts/lighthouse-gate.mjs:4` solo exige puntajes (`performance: 90`, `accessibility: 100`), no un tope de LCP, por eso la compuerta pasa con 2741 ms. → Tareas 2 y 3.

Riesgo conocido de CF-7: entre el FCP (905 ms) y el LCP (2741 ms) también está el arranque de la bóveda (`ready` en `App.tsx:50`, worker y Wasm). Sacar Recharts y tres vistas del JS inicial es la causa que señala la auditoría, pero no hay medición que pruebe que con eso baste. Si tras la Tarea 2 la medición final sigue sobre 2500 ms, el constructor NO toca el tope: se detiene y reporta para replanificar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son arreglos de causa puntuales, sin 3 casos ni acoplamiento probado.

## Tarea 1: la contraseña del álbum queda descrita por su ayuda (CF-6)

**Archivos:** `src/components/views/Nutrition.tsx` (solo la línea 27), `tests/album-contrasena-descrita.test.tsx` (nuevo).

**Contrato exacto.** En `Nutrition.tsx:27`:
- el párrafo de ayuda pasa a `<p id="album-pass-hint">Define una contraseña de mínimo 10 caracteres o escribe la que usaste antes. No la podremos recuperar.</p>` (mismo texto);
- el campo conserva `id="album-pass"`, la etiqueta `htmlFor="album-pass"` y el `placeholder="Contraseña del álbum"` (lo usan `e2e/funciones.e2e.ts:128` y `e2e/cuenta-derechos.e2e.ts:101`), y agrega `aria-describedby="album-pass-hint"`;
- el botón «Desbloquear» agrega `aria-describedby="album-pass-hint"`. Sigue con `disabled={busy||password.length<10}`.

No se cambia CSS ni texto visible.

**Test de aceptación (se escribe primero, hoy falla en `aria-describedby`).** `tests/album-contrasena-descrita.test.tsx`:

```tsx
// @vitest-environment jsdom
import { afterEach, describe, expect, it, vi } from 'vitest';
import { cleanup, render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

/** CF-6: el campo de la contraseña del álbum tiene nombre y su ayuda (mínimo 10 caracteres) está asociada. */
vi.mock('../src/context/AppContext', () => ({
  useApp: () => ({
    food: [],
    profile: null,
    habits: [],
    nutritionPlan: { title: 'Pauta', notes: '', allowed: [], restricted: [], portions: '', source: 'demo' as const },
    saveNutritionPlan: vi.fn(),
    settings: { mode: 'mock' as const, apiUrl: '', audioEnabled: true },
  }),
}));

vi.mock('../src/services/photoVault', () => ({
  photoVault: {
    unlock: vi.fn(async () => {}),
    list: vi.fn(async () => []),
    read: vi.fn(async () => ''),
    add: vi.fn(async () => {}),
    remove: vi.fn(async () => {}),
    lock: vi.fn(),
  },
}));

const { Nutrition } = await import('../src/components/views/Nutrition');

const campo = () => screen.getByLabelText('Contraseña del álbum') as HTMLInputElement;
const boton = () => screen.getByRole('button', { name: /Desbloquear/ }) as HTMLButtonElement;

afterEach(cleanup);

describe('álbum bloqueado: la contraseña tiene nombre y descripción', () => {
  it('el campo es de contraseña y su descripción es la ayuda del mínimo de 10 caracteres', () => {
    render(<Nutrition />);

    expect(campo().type).toBe('password');
    const idAyuda = campo().getAttribute('aria-describedby');
    expect(idAyuda).toBeTruthy();
    const ayuda = document.getElementById(idAyuda ?? '');
    expect(ayuda?.textContent).toMatch(/mínimo 10 caracteres/);
    expect(ayuda?.textContent).toMatch(/No la podremos recuperar/);
  });

  it('el botón deshabilitado apunta a la misma ayuda, que explica por qué no se puede pulsar', () => {
    render(<Nutrition />);

    expect(boton().disabled).toBe(true);
    const idAyuda = boton().getAttribute('aria-describedby');
    expect(idAyuda).toBeTruthy();
    expect(idAyuda).toBe(campo().getAttribute('aria-describedby'));
  });

  it('con 9 caracteres sigue deshabilitado y con 10 se habilita', async () => {
    const user = userEvent.setup();
    render(<Nutrition />);

    await user.type(campo(), '123456789');
    expect(boton().disabled).toBe(true);
    await user.type(campo(), '0');
    expect(boton().disabled).toBe(false);
  });
});
```

**Verificación.**
El rojo se registra contra la base `6e78b6fa` (padre de `9419f29`), según el procedimiento de la Preparación r3:

```bash
bash $S/verificar.sh calidad-calify-fit-r3 1 --rojo 'T="$HOME/ai-worktrees/.rojo-calidad-calify-fit-r3-1"; git worktree remove --force "$T" 2>/dev/null; git worktree prune; git -c core.hooksPath=/dev/null worktree add --detach "$T" 6e78b6fa >/dev/null 2>&1 || exit 90; { git show HEAD:tests/album-contrasena-descrita.test.tsx > "$T/tests/album-contrasena-descrita.test.tsx" && ln -s "$PWD/node_modules" "$T/node_modules"; } || { git worktree remove --force "$T"; exit 91; }; (cd "$T" && npx vitest run tests/album-contrasena-descrita.test.tsx); rc=$?; git worktree remove --force "$T"; exit $rc'
bash $S/verificar.sh calidad-calify-fit-r3 1 'npx vitest run tests/album-contrasena-descrita.test.tsx'
```

- Rojo → salida 1: 2 tests fallan (`expected null to be truthy` en ambos), 1 pasa (el de 9 y 10 caracteres es guardia de lo que ya funciona).
- Verde → `Tests  3 passed (3)`, salida 0.

**Criterios de aceptación.** Los 3 tests en verde; `npm run check` sin errores (lo valida el CI); no cambia ningún texto visible. `e2e/wcag-aa.e2e.ts` ya no se corre (ni local ni en CI): ver «Fuera de alcance».

**Reglas de carga.** Prohibido `CARGA_MAX*` y `nice`. Localmente solo el test puntual de arriba (Preparación r3).

Commit: ya hecho en `9419f29`. Solo si el test puntual falla en el worktree real: corrección con `git commit --only -- src/components/views/Nutrition.tsx tests/album-contrasena-descrita.test.tsx`.

## Tarea 2: Nutrición, Mente y Mis metas se cargan al abrirlas; Recharts sale de la primera pantalla (CF-7)

**Archivos:** `src/components/App.tsx` (líneas 1, 9-11 y la línea 56 donde se elige la vista), `src/components/ViewBoundary.tsx` (nuevo), `tests/vistas-diferidas.test.tsx` (nuevo), `e2e/carga-diferida.e2e.ts` (nuevo). No se tocan `Nutrition.tsx`, `Mind.tsx`, `Goals.tsx`, `MindCharts.tsx`, `public/sw.js` ni `scripts/write-precache.mjs` (el precaché ya incluye todos los `.js` de `dist`, así que los trozos nuevos quedan disponibles sin conexión).

**Contrato exacto.**

`src/components/App.tsx`:

```tsx
import React,{Suspense,lazy,useEffect,useState} from 'react';
// …
import {Today} from './views/Today';            // Hoy sigue estática: es la primera vista
import {ViewBoundary} from './ViewBoundary';
const Nutrition=lazy(()=>import('./views/Nutrition').then(m=>({default:m.Nutrition})));
const Mind=lazy(()=>import('./views/Mind').then(m=>({default:m.Mind})));
const Goals=lazy(()=>import('./views/Goals').then(m=>({default:m.Goals})));
```

y donde hoy se elige la vista (`{tab==='today'?<Today …/>:tab==='nutrition'?<Nutrition/>:tab==='mind'?<Mind/>:<Goals openAuth={…}/>}`), la misma expresión queda envuelta así, sin cambiar props:

```tsx
<ViewBoundary resetKey={tab}><Suspense fallback={<div className="page" role="status"><p className="micro muted">Cargando sección…</p></div>}>{/* la expresión actual */}</Suspense></ViewBoundary>
```

`src/components/ViewBoundary.tsx`:

```tsx
import React from 'react';
type Props={children:React.ReactNode;resetKey:string;onRetry?:()=>void};
/** Si el trozo de una vista no carga (sin red y sin precaché, o despliegue nuevo), lo dice en texto y deja reintentar. */
export class ViewBoundary extends React.Component<Props,{failed:boolean}>{ /* … */ }
```

- `static getDerivedStateFromError()` devuelve `{failed:true}`.
- `componentDidUpdate(prev)`: si cambió `resetKey` y `failed` es `true`, vuelve a `{failed:false}` (cambiar de pestaña sale del error).
- Con `failed`: `<div className="page"><p role="alert" className="error-line">No se pudo cargar esta sección. Revisa tu conexión e inténtalo de nuevo.</p><button type="button" className="btn btn-outline" onClick={…}>Reintentar</button></div>`; el botón llama a `onRetry` y, si no viene, a `window.location.reload()`.
- Sin `failed`: devuelve `children`.

`React.lazy`, `Suspense` y los límites de error con clase son API estable de React 19; no se agrega ninguna dependencia.

**Tests de aceptación (se escriben primero).**

`tests/vistas-diferidas.test.tsx` (hoy falla: no existe `ViewBoundary` y `App.tsx` importa las vistas de forma estática):

```tsx
// @vitest-environment jsdom
import { readFileSync, readdirSync } from 'node:fs';
import { join } from 'node:path';
import { afterEach, describe, expect, it, vi } from 'vitest';
import { cleanup, render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { ViewBoundary } from '../src/components/ViewBoundary';

const read = (path: string) => readFileSync(path, 'utf8');
const DIFERIDAS = ['Nutrition', 'Mind', 'Goals'] as const;

/** Todos los .ts/.tsx bajo un directorio. */
function sources(dir: string): string[] {
  return readdirSync(dir, { withFileTypes: true }).flatMap(item => {
    const path = join(dir, item.name);
    if (item.isDirectory()) return sources(path);
    return /\.tsx?$/.test(item.name) ? [path] : [];
  });
}

afterEach(() => {
  cleanup();
  vi.restoreAllMocks();
});

describe('CF-7: las vistas pesadas no entran en el JS de la primera pantalla', () => {
  it('App carga Nutrición, Mente y Mis metas con import() y no con import estático', () => {
    const app = read('src/components/App.tsx');
    for (const view of DIFERIDAS) {
      expect(app, `${view} con import estático`).not.toMatch(new RegExp(`^import\\s*\\{[^}]*\\}\\s*from\\s*'\\./views/${view}'`, 'm'));
      expect(app, `${view} sin import() diferido`).toMatch(new RegExp(`import\\('\\./views/${view}'\\)`));
    }
    expect(app).toMatch(/^import\s*\{Today\}\s*from\s*'\.\/views\/Today'/m);
    expect(app).toContain('<Suspense');
    expect(app).toContain('<ViewBoundary');
  });

  it('Recharts solo se importa desde lo que vive dentro de las vistas diferidas', () => {
    const conRecharts = sources('src')
      .filter(path => /from\s*'recharts'/.test(read(path)))
      .map(path => path.split('\\').join('/'))
      .sort();
    expect(conRecharts).toEqual(['src/components/MindCharts.tsx', 'src/components/views/Goals.tsx']);
    // MindCharts solo lo usa Mente, que es diferida.
    const usanMindCharts = sources('src')
      .filter(path => /from\s*'[^']*\/MindCharts'/.test(read(path)))
      .map(path => path.split('\\').join('/'));
    expect(usanMindCharts).toEqual(['src/components/views/Mind.tsx']);
  });
});

describe('ViewBoundary: una vista que no carga no deja la app en blanco', () => {
  const Rota = (): never => {
    throw new Error('no se pudo cargar el trozo');
  };

  it('muestra el error en una alerta con texto y ofrece reintentar', async () => {
    vi.spyOn(console, 'error').mockImplementation(() => {});
    const onRetry = vi.fn();
    render(
      <ViewBoundary resetKey="goals" onRetry={onRetry}>
        <Rota />
      </ViewBoundary>,
    );

    expect(screen.getByRole('alert').textContent).toMatch(/No se pudo cargar esta sección/);
    await userEvent.setup().click(screen.getByRole('button', { name: 'Reintentar' }));
    expect(onRetry).toHaveBeenCalledTimes(1);
  });

  it('al cambiar de pestaña sale del error y muestra la vista nueva', () => {
    vi.spyOn(console, 'error').mockImplementation(() => {});
    const { rerender } = render(
      <ViewBoundary resetKey="goals">
        <Rota />
      </ViewBoundary>,
    );
    expect(screen.getByRole('alert')).toBeTruthy();

    rerender(
      <ViewBoundary resetKey="today">
        <p>Vista de hoy</p>
      </ViewBoundary>,
    );
    expect(screen.queryByRole('alert')).toBeNull();
    expect(screen.getByText('Vista de hoy')).toBeTruthy();
  });

  it('sin error deja pasar a sus hijos', () => {
    render(
      <ViewBoundary resetKey="today">
        <p>Vista de hoy</p>
      </ViewBoundary>,
    );
    expect(screen.getByText('Vista de hoy')).toBeTruthy();
  });
});
```

`e2e/carga-diferida.e2e.ts` (sobre el sitio construido; hoy falla porque Recharts llega con la primera pantalla). Sin red externa: todo es `127.0.0.1:4517` del `webServer` de `playwright.config.ts`. El service worker se bloquea solo en este archivo para que su precaché no descargue los trozos por adelantado:

```ts
import { test, expect } from '@playwright/test';
import { goTo, openFresh, todayTitle } from './support/app';

/** Cadenas que solo existen dentro del código de Recharts (clases CSS de sus contenedores). */
const MARCA_RECHARTS = /recharts-(?:wrapper|surface|responsive-container)/;

test.use({ serviceWorkers: 'block' });

test.describe('CF-7: carga diferida de las vistas', () => {
  test('hasta llegar a Hoy no se descarga Recharts; llega al abrir Mis metas', async ({ page }) => {
    const conRecharts: string[] = [];
    const lecturas: Promise<void>[] = [];
    page.on('response', response => {
      const path = new URL(response.url()).pathname;
      if (!/^\/_astro\/.+\.js$/.test(path)) return;
      lecturas.push(response.text().then(body => { if (MARCA_RECHARTS.test(body)) conRecharts.push(path); }).catch(() => {}));
    });

    await openFresh(page);
    await expect(todayTitle(page)).toBeVisible();
    await page.waitForLoadState('networkidle');
    await Promise.all(lecturas);
    expect(conRecharts, 'Recharts en el JS de la primera pantalla').toEqual([]);

    await goTo(page, 'Mis metas');
    await expect(page.getByLabel('Registrar peso (kg)')).toBeVisible();
    await expect.poll(async () => { await Promise.all(lecturas); return conRecharts.length; }).toBeGreaterThan(0);
  });

  test('Nutrición y Mente abren con su contenido', async ({ page }) => {
    await openFresh(page);
    await goTo(page, 'Nutrición');
    await expect(page.getByLabel('Contraseña del álbum')).toBeVisible();
    await goTo(page, 'Mente');
    await expect(page.getByLabel('Una nota para ti (opcional)')).toBeVisible();
  });
});
```

**Verificación.**
El rojo se registra contra `df0e90a` (padre de `3c42bda`, estado tras T1 y T3), según el procedimiento de la Preparación r3.
Solo se copia el test unitario: `e2e/carga-diferida.e2e.ts` no se corre en r3.

```bash
bash $S/verificar.sh calidad-calify-fit-r3 2 --rojo 'T="$HOME/ai-worktrees/.rojo-calidad-calify-fit-r3-2"; git worktree remove --force "$T" 2>/dev/null; git worktree prune; git -c core.hooksPath=/dev/null worktree add --detach "$T" df0e90a >/dev/null 2>&1 || exit 90; { git show HEAD:tests/vistas-diferidas.test.tsx > "$T/tests/vistas-diferidas.test.tsx" && ln -s "$PWD/node_modules" "$T/node_modules"; } || { git worktree remove --force "$T"; exit 91; }; (cd "$T" && npx vitest run tests/vistas-diferidas.test.tsx); rc=$?; git worktree remove --force "$T"; exit $rc'
bash $S/verificar.sh calidad-calify-fit-r3 2 'npx vitest run tests/vistas-diferidas.test.tsx'
```

- Rojo → salida 1: falla al resolver `../src/components/ViewBoundary`.
- Verde unitario → `Tests  5 passed (5)`, salida 0.
- El build lo valida el CI (`npm run build`). El verde en navegador (`e2e/carga-diferida.e2e.ts` y `e2e/pwa.e2e.ts`) NO se corre: ni local (regla 2-dic) ni en CI. Ver «Fuera de alcance».

**Criterios de aceptación.** Los 5 tests unitarios en verde (los e2e citados quedan como riesgo pendiente, ver «Fuera de alcance»); `npm run check` sin errores (CI); ningún test existente se modifica (`tests/pasos-cableado.test.ts:22` y `tests/wcag-aa.test.ts:83-86` leen `App.tsx` y deben seguir pasando); la CSP no cambia (`tests/csp-headers.test.ts` y `e2e/csp-estilos.e2e.ts` en verde: los trozos nuevos son `script-src 'self'`); el estado de carga es texto con `role="status"` y el de error es texto con `role="alert"`.

**Reglas de carga.** Prohibido `CARGA_MAX*` y `nice`. Localmente solo el test puntual de arriba; nada de build, Playwright ni navegador (Preparación r3).

Commit: ya hecho en `3c42bda`. Solo si el test puntual falla en el worktree real: corrección con `git commit --only -- src/components/App.tsx src/components/ViewBoundary.tsx tests/vistas-diferidas.test.tsx e2e/carga-diferida.e2e.ts`.

## Tarea 3: la compuerta de Lighthouse exige LCP ≤ 2500 ms (CF-7)

**Archivos:** `scripts/lighthouse-gate.mjs`, `scripts/lighthouse.mjs`, `tests/lighthouse-lcp.test.ts` (nuevo). `tests/lighthouse-gate.test.ts` no se toca (fija `THRESHOLDS` en `{ performance: 90, accessibility: 100 }` y las salidas exactas de `evaluateGate`).

**Contrato exacto.** En `scripts/lighthouse-gate.mjs` se agregan, sin cambiar `THRESHOLDS`, `summarize`, `pickMedianRun` ni `evaluateGate`:

```js
/** Topes de las métricas que se guardan en el resumen (milisegundos). */
export const METRIC_LIMITS = Object.freeze({ lcpMs: 2500 });
/** @param {Partial<Summary> | null | undefined} summary @param {Readonly<Record<string, number>>} [limits] */
export function evaluateMetrics(summary, limits = METRIC_LIMITS) {
  // por cada [id, max]: sin número → `${id}: sin medición (máximo ${max})`; valor > max → `${id}: ${valor} > ${max}`
  // devuelve { ok: failures.length === 0, failures }
}
```

En `scripts/lighthouse.mjs`, dentro del `for (const format of FORMATS)`: además de `evaluateGate(median)` se llama a `evaluateMetrics(median)`; si cualquiera de los dos falla, `failed = true` y se imprime cada fallo con `console.error(\`${format.name}: ${fallo}\`)`. La línea final de umbrales agrega `LCP ≤ ${METRIC_LIMITS.lcpMs} ms`.

**Test de aceptación (se escribe primero; hoy falla porque `evaluateMetrics` no existe).** `tests/lighthouse-lcp.test.ts`:

```ts
import { readFileSync } from 'node:fs';
import { describe, expect, it } from 'vitest';
import { METRIC_LIMITS, THRESHOLDS, evaluateMetrics } from '../scripts/lighthouse-gate.mjs';

const con = (lcpMs: number | null) => ({ metrics: { lcpMs, fcpMs: null, tbtMs: null, cls: null, speedIndexMs: null } });

describe('CF-7: tope de LCP en la compuerta de Lighthouse', () => {
  it('el tope es 2500 ms y los umbrales de puntaje no cambian', () => {
    expect(METRIC_LIMITS).toEqual({ lcpMs: 2500 });
    expect(THRESHOLDS).toEqual({ performance: 90, accessibility: 100 });
  });

  it('aprueba en el tope exacto y rechaza por encima, diciendo cuánto', () => {
    expect(evaluateMetrics(con(2500))).toEqual({ ok: true, failures: [] });
    expect(evaluateMetrics(con(1834.568))).toEqual({ ok: true, failures: [] });
    expect(evaluateMetrics(con(2741.448))).toEqual({ ok: false, failures: ['lcpMs: 2741.448 > 2500'] });
  });

  it('sin medición no aprueba', () => {
    expect(evaluateMetrics(con(null))).toEqual({ ok: false, failures: ['lcpMs: sin medición (máximo 2500)'] });
    expect(evaluateMetrics({})).toEqual({ ok: false, failures: ['lcpMs: sin medición (máximo 2500)'] });
    expect(evaluateMetrics(null)).toEqual({ ok: false, failures: ['lcpMs: sin medición (máximo 2500)'] });
  });

  it('acepta otros topes', () => {
    expect(evaluateMetrics(con(2000), { lcpMs: 1500 })).toEqual({ ok: false, failures: ['lcpMs: 2000 > 1500'] });
  });

  it('el script de medición aplica el tope y hace fallar la corrida', () => {
    const script = readFileSync('scripts/lighthouse.mjs', 'utf8');
    expect(script).toMatch(/import\s*\{[^}]*\bevaluateMetrics\b[^}]*\}\s*from\s*'\.\/lighthouse-gate\.mjs'/);
    expect(script).toContain('evaluateMetrics(median)');
  });
});
```

**Verificación.**
El rojo se registra contra `9419f29` (padre de `df0e90a`, estado tras T1), según el procedimiento de la Preparación r3:

```bash
bash $S/verificar.sh calidad-calify-fit-r3 3 --rojo 'T="$HOME/ai-worktrees/.rojo-calidad-calify-fit-r3-3"; git worktree remove --force "$T" 2>/dev/null; git worktree prune; git -c core.hooksPath=/dev/null worktree add --detach "$T" 9419f29 >/dev/null 2>&1 || exit 90; { git show HEAD:tests/lighthouse-lcp.test.ts > "$T/tests/lighthouse-lcp.test.ts" && ln -s "$PWD/node_modules" "$T/node_modules"; } || { git worktree remove --force "$T"; exit 91; }; (cd "$T" && npx vitest run tests/lighthouse-lcp.test.ts); rc=$?; git worktree remove --force "$T"; exit $rc'
bash $S/verificar.sh calidad-calify-fit-r3 3 'npx vitest run tests/lighthouse-lcp.test.ts tests/lighthouse-gate.test.ts'
```

- Rojo → salida 1: los 5 fallan (`evaluateMetrics is not a function` / `METRIC_LIMITS` indefinido).
- Verde → `Tests  10 passed (10)`, salida 0.

**Criterios de aceptación.** Los 10 tests en verde; `npm run check` sin errores (CI; los `.mjs` llevan `// @ts-check`); `tests/lighthouse-gate.test.ts` sin cambios. En esta tarea NO se corre Lighthouse, y en r3 tampoco en la verificación final (ver «Fuera de alcance»).

**Reglas de carga.** Prohibido `CARGA_MAX*` y `nice`. Localmente solo el test puntual de arriba (Preparación r3).

Commit: ya hecho en `df0e90a`. Solo si el test puntual falla en el worktree real: corrección con `git commit --only -- scripts/lighthouse-gate.mjs scripts/lighthouse.mjs tests/lighthouse-lcp.test.ts`.

## Verificación final

**Local (constructor), solo escáneres livianos**, cada uno por separado:

```bash
bash $S/verificar.sh calidad-calify-fit-r3 final 'red-team-fuzzer .'
bash $S/verificar.sh calidad-calify-fit-r3 final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: 0 en ambos. Salida 1 = hallazgo alto: se corrige con un commit acotado (`git commit --only -- <rutas>`)
y se vuelve a correr el test puntual de la tarea afectada. No prueban ausencia de vulnerabilidades.

**Remota (evidencia del CI de GitHub).** La registra el ARQUITECTO después de empujar la rama y abrir el PR `P` contra
`feature/claude-integracion-20261121` (nunca contra `main`, que publica en Cloudflare Pages); el constructor NO empuja,
no abre PR y no corre este comando. `P` se reemplaza por el número del PR:

```bash
bash $S/verificar.sh calidad-calify-fit-r3 final 'gh pr checks P -R buguenocesar92/calify-fit --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/calify-fit --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/calify-fit --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Qué valida ese CI (`.github/workflows/ci.yml`, job `build`, en `push` y `pull_request`; con `RUNNER_CI=xeon` corre en una
VM efímera del Xeon, si no en `ubuntu-24.04`): instalación de dependencias, `npm run check` (`astro check` +
`tsc --noEmit`), `npm test` (`vitest run`, suite unitaria completa: incluye `tests/csp-headers.test.ts`,
`tests/pasos-cableado.test.ts`, `tests/wcag-aa.test.ts`, `tests/lighthouse-gate.test.ts` y los tres tests nuevos) y
`npm run build` (`astro check`, `astro build`, precaché y cabeceras CSP). **No corre** `npm run test:e2e` (Playwright)
ni `npm run lighthouse`. `.github/workflows/pages.yml` solo despliega `main` a Cloudflare Pages (sin tests) y no aplica
a este PR.

## Fuera de alcance

- `calify-fit-api` y su release: no se toca ni se coordina desde este plan.
- Ningún archivo `.env` (ni leerlo ni editarlo).
- Pantallas nuevas: nada de vistas, flujos ni rediseños; solo los dos estados de texto (carga y error) de la Tarea 2.
- Fusionar o cerrar los PR #9, #10 y #17, y cualquier push a `main` (main publica en Cloudflare Pages): lo decide el arquitecto con César.
- CF-4 (metadatos del álbum en claro, sin AAD) y CF-5 (`backend-kit/`): no pedidos en este plan.
- Prerender de la cáscara (`client:load` o contenido estático en `index.astro`), precarga anticipada de los trozos y cambios en `public/sw.js`: solo si la medición final lo exige, con replan.
- Quitar el `placeholder` del campo del álbum o cambiar textos visibles.
- Modificar tests existentes, `playwright.config.ts`, la CSP (`public/_headers`, `nginx.conf`, `scripts/csp-headers.mjs`, `scripts/write-headers.mjs`) o dependencias de `package.json`.
- Tocar la skill del arquitecto, `~/bin/carga-segura` o cualquier variable `CARGA_MAX*`.
- Rehacer el código de la ronda 1: solo se corrige un commit si su test puntual falla en el worktree real.
- Agregar jobs al CI (`.github/workflows/*`).
- **Riesgo pendiente, no cubierto ni local ni por el CI — E2E:** `e2e/carga-diferida.e2e.ts` (Recharts fuera de la
  primera pantalla, medido en red), `e2e/pwa.e2e.ts` (las tres vistas diferidas abren sin conexión desde el precaché),
  `e2e/wcag-aa.e2e.ts` y `e2e/csp-estilos.e2e.ts` (los trozos nuevos bajo la CSP). El plan original los corría en
  local; en r3 quedan sin evidencia. Lo que sí queda probado: los tests unitarios (estructura de `import()` y
  `ViewBoundary`) y `tests/csp-headers.test.ts` en el CI.
- **Riesgo pendiente, no cubierto ni local ni por el CI — Lighthouse:** no hay medición de que el LCP móvil baje de
  2500 ms tras la Tarea 2 (última medición: 2741 ms, 12-nov). La compuerta `evaluateMetrics` existe y está probada con
  números fijos, pero nadie la ejecuta: `npm run lighthouse` no está en el CI. `docs/lighthouse/*.json` no se
  regeneran. El «riesgo conocido de CF-7» del Diagnóstico sigue abierto.

PLAN_LISTO
