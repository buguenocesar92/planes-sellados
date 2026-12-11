# Plan (v3): panel con datos reales en modo conectado, tema claro y retoques de acceso y cuenta

Repo: `calify-fit` (PWA Astro 7 + React 19 + TypeScript 6, Vitest 5, Playwright 1.65). Rama `bugfix/claude-panel-datos-reales`
desde `feature/claude-integracion-20261121` (157c62c). Node 22: `PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH`
(verificado: `npm run build`, `vitest` y `playwright` corren con esa versión). Sin dependencias nuevas.

## Diagnóstico

1. **El panel en modo conectado pasa por el módulo de demostración.**
   - `src/context/AppContext.tsx:187-192`: `refresh` lee siempre `mock.dashboard()` y `mock.weightHistory()`, en los dos modos.
     `mock.dashboard()` (`src/services/mock.ts:49-54`) devuelve `isDemo:true` y el mensaje de la demo, y lee la clave `streak`
     que nada escribe. `refresh` corre tras `signIn`/`signUp` (`AppContext.tsx:248,250`) también con el espacio **bloqueado**:
     `healthStore.get` lanza `LockedError` («Espacio bloqueado.», `secureStore.ts:31-33`) y queda como error del contexto.
   - `AppContext.tsx:228`: `addWeight` escribe con `mock.addWeight` también en modo conectado.
   - `AppContext.tsx:25`: `defaultDashboard` lleva `isDemo:true` y se usa en modo conectado (`:153`, `:169`, `:247`, `:253`, `:255`).
   - `AppContext.tsx:68,98,152,255`: la pauta por defecto es `mockPlan` (`mock.ts:10`, `source:'demo'`, «Esta pantalla contiene
     ejemplos»), también en modo conectado: una cuenta real sin pauta ve la pauta de ejemplo con la etiqueta «EJEMPLO»
     (`src/components/views/Nutrition.tsx:21`). Al pasar de demo a conectado (`AppContext.tsx:247`), la pauta de ejemplo
     que estaba en memoria sigue a la vista.
   - Medido antes de planificar (copia desechable con las pruebas de este plan): en modo conectado los **números** del panel
     (minutos, pasos, peso) ya salían del almacén cifrado local, el mismo que se sincroniza (`mock.dashboard` lee
     `healthStore`); lo que es simulado es el rótulo `isDemo:true`, el mensaje de la demo, la racha `streak` inventada,
     la pauta de ejemplo y la ruta por el módulo `mock`. `tests/panel-datos-reales.test.ts` y el caso «sin datos» de
     `e2e/panel-conectado.e2e.ts` (busca «SIN PAUTA») fallan hoy; los otros dos casos E2E pasan y quedan como regresión.
   - **No hay endpoint que usar:** la API (`calify-fit-api` develop, `routes/api.php:177-205`) aún expone
     `/health/dashboard`, `/weight/history`, etc. en claro, pero la PWA los dejó a propósito al migrar a la bóveda cifrada
     (`tests/sync-cableado.test.ts:8-11` prohíbe `api.dashboard`, `api.weightHistory`, `api.getHabits`, `api.getNutritionPlan`
     en el contexto; `docs/CAMBIOS-DE-CONTRATO-PWA.md` no trae endpoint nuevo de panel). La fuente correcta en modo conectado
     es el espacio cifrado (`healthStore`), que la sincronización (`syncRuntime`, `AppContext.tsx:204-210`) mantiene al día.
   - Otros `mock.` en `src/` (`rg -n "mock\." src`): `src/services/api.ts` (todos detrás de `this.mode === 'mock'`) y
     `src/services/billing.ts:191,199,211,225` (detrás de `isMock()`). No se tocan; la prueba lo fija.
2. **El tema claro se ve oscuro: es la app, no la captura.** `src/styles/global.css` solo tiene `:root{color-scheme:dark;…}`
   y ninguna regla `prefers-color-scheme` (343 colores hex y 56 `rgba()` fijos); `src/layouts/AppLayout.astro:13-14`
   declara `theme-color #090A0F` y `<meta name="color-scheme" content="dark" />`. Medido: con `colorScheme:'light'`
   Playwright obtiene `getComputedStyle(html).colorScheme === 'dark'`. Los gráficos fijan colores en
   `src/components/MindCharts.tsx:10-15,29,45-46` y `src/components/views/Goals.tsx:59`. Ojo: Playwright corre **en claro
   por defecto**, así que toda la suite E2E existente pasará a correr sobre el tema claro.
3. **Enlaces pegados.** `src/components/AuthGate.tsx:30`: «Crear cuenta nueva»/«Ya tengo cuenta» y «Continuar sin sesión»
   son dos `button.text-link.auth-switch` seguidos; `.text-link{…padding:0;font-size:.75rem}` y
   `.auth-switch{margin:17px auto;display:flex}`: medido 18 px de alto y 0 px de separación (se leen «Crear cuenta
   nuevaContinuar sin sesión»).
4. **Error lejos de su campo.** `src/components/AccountPasswordForm.tsx:49-57`: los tres `<p role="alert">` de error van
   después del botón, al final del formulario (medido: 68 px bajo el campo a 1280 px y 228 px a 390 px).

5. **(v2, medido tras construir las Tareas 1-4 en `fc5fbaa`)** El tema claro dejó dos huecos: los estados interactivos de
   los botones siguen con colores oscuros (axe `color-contrast` en `.btn-soft` con foco: #0f1720 sobre #2a4c3c, 1.88:1;
   falla `e2e/sincronizacion.e2e.ts:103` y, medido, «Nuevo registro», «Iniciar sesión / Registro» y «Exportar copia
   cifrada» en hover y foco) y los campos de formulario siguen negros (fondo de luminancia 0.01) en «Mis metas» y en la
   puerta de acceso. Además quedó un archivo de depuración sin seguimiento, `e2e/debug-consent.e2e.ts`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un arreglo de causa: sacar la lectura del panel del módulo de
  demostración a un módulo de funciones puras sobre el almacén (inyectado como parámetro para probarlo), tokens de color
  para el tema y dos ajustes de marcado. No hay tres variantes que justifiquen una Strategy ni acoplamiento probado.

## Decisiones que el constructor debe respetar

- Las pruebas de este plan se copian **tal cual** (son la especificación). Si una no puede pasar por un error del propio
  plan, se escribe `.superpowers/minimax/panel-datos-reales/bloqueo.md` con el motivo y no se reescribe la prueba.
- Si una prueba **existente** falla por un cambio de este plan, se corrige el código, no la prueba. Única excepción
  autorizada: `tests/sync-cableado.test.ts:22`, que cambia como dice la Tarea 1.
- Nada de `localStorage`/`sessionStorage` nuevo, ni `<style>` en línea, ni atributos `style` nuevos (CSP sin `unsafe-inline`:
  `tests/csp-headers.test.ts` sigue verde). Sin dependencias nuevas.
- Commit local por tarea con `git commit --only -- <rutas>`, mensaje en español, **sin** líneas `Co-Authored-By` ni
  atribución a IA. No tocar `.superpowers/` salvo `verificacion.txt` y logs que escriben los scripts.

## Tarea 1 — Panel conectado desde el espacio cifrado, estado vacío honesto

Archivos: `src/services/localHealth.ts` (nuevo), `src/context/AppContext.tsx`, `src/components/views/Nutrition.tsx`,
`tests/panel-datos-reales.test.ts` (nuevo), `e2e/panel-conectado.e2e.ts` (nuevo), `tests/sync-cableado.test.ts` (una línea).

### Contrato de `src/services/localHealth.ts`

```ts
import type { DashboardData, HabitEntry, NutritionPlan, WeightEntry } from '../types/domain';
import type { HealthStore } from './vault/contract';
export type PanelStore = Pick<HealthStore, 'isUnlocked' | 'get' | 'set'>;
export type DataMode = 'mock' | 'live';
export function emptyDashboard(mode: DataMode): DashboardData;          // ceros, stepGoal:null, calories:null, cleanStreakDays:0, date:todayLocal(), isDemo: mode==='mock'
export async function readDashboard(store: PanelStore, mode: DataMode): Promise<DashboardData>;
export async function readWeights(store: PanelStore): Promise<WeightEntry[]>;
export async function appendWeight(store: PanelStore, weightKg: number): Promise<WeightEntry>;
export function defaultPlan(mode: DataMode): NutritionPlan;            // copia nueva en cada llamada
export function planIsEmpty(plan: NutritionPlan): boolean;             // !allowed.length && !restricted.length && !portions.trim()
```

- `emptyDashboard`: `message` neutro, el mismo en los dos modos: `'Cada paso cuenta a tu ritmo.'`.
- `readDashboard`: si `!store.isUnlocked()` devuelve `emptyDashboard(mode)` sin llamar a `get`. Si no, lee
  `activity:${todayLocal()}` (pasos y minutos solo si son números finitos ≥ 0; si no, 0), `profile.clinicianStepTarget`
  (número finito > 0; si no, `null`) y `habits` (lista; `cleanStreakDays = habitStreak(habits)` de `src/lib/habits.ts`).
  `calories:null`, `isDemo: mode==='mock'`. Otros errores de `get` se propagan (los muestra `refresh`).
- `readWeights`: bloqueado → `[]`. Si no, `get('weights', [])`; si no es lista → `[]`; filtra las entradas que no sean
  `{id:string, date:string /^\d{4}-\d{2}-\d{2}/, weightKg: número finito}`.
- `appendWeight`: rechaza (`throw new Error('El peso no es válido.')`) si `!Number.isFinite(weightKg) || weightKg <= 0`,
  sin escribir. Si no: `entry={id:uid(),date:todayLocal(),weightKg}`, `set('weights',[...await readWeights(store),entry])`,
  devuelve `entry`.
- `defaultPlan('mock')` = copia profunda de `mockPlan` (`import { mockPlan } from './mock'`). `defaultPlan('live')` =
  `{ title:'Tu pauta nutricional', notes:'Todavía no registras tu pauta. Transcríbela desde las indicaciones de tu nutricionista.', allowed:[], restricted:[], portions:'', source:'clinician' }` (copia nueva).

### Cambios en `src/context/AppContext.tsx`

- Quitar `defaultDashboard` y el import de `mock` y `mockPlan`; queda `import {mockTracks} from '../services/mock';` y
  `import {appendWeight,defaultPlan,emptyDashboard,readDashboard,readWeights} from '../services/localHealth';`.
- Declarar `settingsRef` y `sessionRef` **antes** de `refresh`, y `const currentMode=useCallback(()=>settingsRef.current.mode,[]);`.
- `refresh`: `const mode=settingsRef.current.mode; const [d,w]=await Promise.all([readDashboard(healthStore,mode),readWeights(healthStore)]); setDashboard(d); setWeights(w); setTracks(mockTracks); setError(null);` (mismo `catch`).
- `useEspacioSeguro(refresh,setDashboard,notify,prepare,currentMode)`: nuevo último parámetro `currentMode:()=>'mock'|'live'`;
  estado inicial `useState<NutritionPlan>(()=>defaultPlan('mock'))`; en `cargar`, `healthStore.get<NutritionPlan>('nutritionPlan',defaultPlan(currentMode()))`;
  en `lockNow`, `setNutritionPlan(defaultPlan(currentMode()))` y `setDashboard(()=>emptyDashboard(currentMode()))`.
- `useState<DashboardData>(()=>emptyDashboard('mock'))`; en el efecto de montaje, tras resolver la configuración:
  `settingsRef.current=saved;` y `setDashboard(emptyDashboard(saved.mode));`.
- `addWeight` exactamente: `const addWeight=async(weightKg:number):Promise<boolean>=>{try{const entry=await appendWeight(healthStore,weightKg);setWeights(w=>[...w,entry]);syncLoop.current?.notify();return true;}catch(e){setError(e instanceof Error?e.message:'No fue posible guardar el peso');return false;}};`
- `saveSettings`: tras `setSettingsState(s)` poner `settingsRef.current=s;`; rama demo `void refresh()`; rama conectada
  `setDashboard(emptyDashboard('live'));setWeights([]);setNutritionPlan(p=>p.source==='demo'?defaultPlan('live'):p);setError(null);`.
- `signOut`: `setDashboard(emptyDashboard(settingsRef.current.mode))`. `eraseDemo` (solo demo): `defaultPlan('mock')` y `emptyDashboard('mock')`.
- No llamar a ningún `api.*` de salud (las prohibiciones de `tests/sync-cableado.test.ts` siguen).

### Cambios en `src/components/views/Nutrition.tsx`

- `import {planIsEmpty} from '../../services/localHealth';`
- Etiqueta exacta: `{nutritionPlan.source==='demo'?'EJEMPLO':planIsEmpty(nutritionPlan)?'SIN PAUTA':'TRANSCRIPCIÓN PERSONAL'}`.
- En «Ajustar con profesional» y «Restricciones personales», si la lista a mostrar queda vacía:
  `<p className="micro muted">Sin indicaciones registradas.</p>`. Porciones: `Porciones: {nutritionPlan.portions.trim()||'sin indicar'}`.

### `tests/sync-cableado.test.ts`

Línea 22 pasa a: `expect(context).toContain('setWeights(w=>[...w,entry]);syncLoop.current?.notify();');` (nada más cambia).

### Test de aceptación: `tests/panel-datos-reales.test.ts` (copiar tal cual)

```ts
import { describe, it, expect } from 'vitest';
import { readFileSync, readdirSync, statSync } from 'node:fs';
import { join } from 'node:path';
import { appendWeight, defaultPlan, emptyDashboard, planIsEmpty, readDashboard, readWeights, type PanelStore } from '../src/services/localHealth';
import { todayLocal } from '../src/lib/date';

const read = (path: string) => readFileSync(path, 'utf8');
const files = (dir: string): string[] => readdirSync(dir).flatMap(f => { const p = join(dir, f); return statSync(p).isDirectory() ? files(p) : [p]; })
  .filter(p => /\.(ts|tsx|astro)$/.test(p));

/** Almacén en memoria con la misma forma que el espacio cifrado: bloqueado, `get`/`set` lanzan como la bóveda. */
interface MemoryStore extends PanelStore { data: Map<string, unknown>; unlocked: boolean }
function memoryStore(initial: Record<string, unknown> = {}, unlocked = true): MemoryStore {
  const store: MemoryStore = {
    data: new Map(Object.entries(initial)),
    unlocked,
    isUnlocked: () => store.unlocked,
    async get<T>(key: string, fallback: T): Promise<T> {
      if (!store.unlocked) throw new Error('Espacio bloqueado.');
      return store.data.has(key) ? store.data.get(key) as T : fallback;
    },
    async set<T>(key: string, value: T): Promise<void> {
      if (!store.unlocked) throw new Error('Espacio bloqueado.');
      store.data.set(key, value);
    },
  };
  return store;
}

describe('panel en modo conectado: datos del espacio cifrado, nunca simulados', () => {
  it('con datos: pasos, minutos, meta y racha salen del almacén y no se marca como demostración', async () => {
    const today = todayLocal();
    const store = memoryStore({
      [`activity:${today}`]: { steps: 4321, walkMinutes: 25 },
      profile: { clinicianStepTarget: 6000 },
      habits: [{ date: today, breadFree: true, alcoholFree: true }],
    });
    const d = await readDashboard(store, 'live');
    expect(d).toMatchObject({ steps: 4321, walkMinutes: 25, stepGoal: 6000, calories: null, cleanStreakDays: 1, date: today, isDemo: false });
    expect(d.message).not.toMatch(/demo|simulad|ejemplo|mock/i);
  });

  it('sin datos: estado vacío honesto, con ceros y sin meta', async () => {
    const d = await readDashboard(memoryStore(), 'live');
    expect(d).toEqual(emptyDashboard('live'));
    expect(d).toMatchObject({ steps: 0, walkMinutes: 0, stepGoal: null, calories: null, cleanStreakDays: 0, isDemo: false, date: todayLocal() });
    expect(await readWeights(memoryStore())).toEqual([]);
  });

  it('con el espacio bloqueado no lanza y no inventa nada', async () => {
    const locked = memoryStore({ weights: [{ id: 'w1', date: '2026-01-01', weightKg: 80 }] }, false);
    await expect(readDashboard(locked, 'live')).resolves.toEqual(emptyDashboard('live'));
    await expect(readWeights(locked)).resolves.toEqual([]);
  });

  it('valores dañados del almacén no llegan al panel', async () => {
    const today = todayLocal();
    const store = memoryStore({
      [`activity:${today}`]: { steps: 'mucho', walkMinutes: -3 },
      profile: { clinicianStepTarget: 'diez mil' },
      weights: [{ id: 'a', date: '2026-01-01', weightKg: 70 }, { id: 'b', date: 'x', weightKg: 'NaN' }, null, { id: 'c', date: '2026-01-02', weightKg: Number.POSITIVE_INFINITY }],
    });
    expect(await readDashboard(store, 'live')).toMatchObject({ steps: 0, walkMinutes: 0, stepGoal: null });
    expect(await readWeights(store)).toEqual([{ id: 'a', date: '2026-01-01', weightKg: 70 }]);
    expect(await readWeights(memoryStore({ weights: 'no-es-lista' }))).toEqual([]);
  });

  it('el modo demo conserva su marca', async () => {
    expect((await readDashboard(memoryStore(), 'mock')).isDemo).toBe(true);
    expect(emptyDashboard('mock').isDemo).toBe(true);
    expect(emptyDashboard('live').isDemo).toBe(false);
  });

  it('añadir peso lo guarda en el almacén y se acumula; un valor inválido no se guarda', async () => {
    const store = memoryStore();
    const a = await appendWeight(store, 70.5);
    expect(a).toMatchObject({ date: todayLocal(), weightKg: 70.5 });
    expect(typeof a.id).toBe('string');
    const b = await appendWeight(store, 70.1);
    expect(store.data.get('weights')).toEqual([a, b]);
    expect(await readWeights(store)).toEqual([a, b]);
    await expect(appendWeight(store, Number.NaN)).rejects.toThrow();
    await expect(appendWeight(store, 0)).rejects.toThrow();
    expect(store.data.get('weights')).toEqual([a, b]);
  });

  it('pauta por defecto: ejemplo solo en demo; en modo conectado, vacía y sin rotularse como ejemplo', () => {
    expect(defaultPlan('mock').source).toBe('demo');
    const live = defaultPlan('live');
    expect(live).toMatchObject({ allowed: [], restricted: [], portions: '' });
    expect(live.source).not.toBe('demo');
    expect(`${live.title} ${live.notes}`).not.toMatch(/ejemplo|demo|simulad/i);
    expect(planIsEmpty(live)).toBe(true);
    expect(planIsEmpty(defaultPlan('mock'))).toBe(false);
    expect(planIsEmpty({ ...live, portions: '  ' })).toBe(true);
    expect(planIsEmpty({ ...live, allowed: ['Verduras'] })).toBe(false);
    // Cada llamada entrega una copia: modificarla no cambia la siguiente.
    live.allowed.push('alterado');
    expect(defaultPlan('live').allowed).toEqual([]);
  });
});

describe('cableado: nada del módulo de demostración alcanza el modo conectado', () => {
  const context = read('src/context/AppContext.tsx');

  it('el contexto lee y escribe el panel en el espacio cifrado, según el modo vigente', () => {
    expect(context).not.toMatch(/\bmock\./);
    expect(context).not.toMatch(/import\s*\{[^}]*\bmock\b[^}]*\}\s*from\s*'\.\.\/services\/mock'/);
    expect(context).not.toContain('mockPlan');
    expect(context).not.toContain('defaultDashboard');
    expect(context).not.toContain('isDemo:true');
    expect(context).toContain("from '../services/localHealth'");
    expect(context).toContain('readDashboard(healthStore,');
    expect(context).toContain('readWeights(healthStore)');
    expect(context).toContain('appendWeight(healthStore,');
    expect(context).toContain('emptyDashboard(');
    expect(context).toContain('defaultPlan(');
  });

  it('solo api.ts y billing.ts llaman a mock.*, y siempre detrás de la comprobación del modo', () => {
    const callers = files('src').filter(p => /\bmock\./.test(read(p).replace(/\/\/.*$/gm, '').replace(/\/\*[\s\S]*?\*\//g, ''))).map(p => p.split(/[\\/]/).slice(-2).join('/')).sort();
    expect(callers).toEqual(['services/api.ts', 'services/billing.ts']);
    for (const path of ['src/services/api.ts', 'src/services/billing.ts']) {
      const lines = read(path).split('\n').filter(l => /\bmock\./.test(l) && !/^\s*(\/\/|\*)/.test(l));
      for (const line of lines) expect(line, `${path}: ${line.trim()}`).toMatch(/mode === 'mock'|isMock\(\)|^\s*\?\s*mock\.|^\s*const found = await mock\.billingOrder|try \{ await mock\.register/);
    }
  });

  it('la vista de nutrición distingue la pauta de ejemplo, la vacía y la transcrita', () => {
    const nutrition = read('src/components/views/Nutrition.tsx');
    expect(nutrition).toContain("nutritionPlan.source==='demo'?'EJEMPLO':planIsEmpty(nutritionPlan)?'SIN PAUTA':'TRANSCRIPCIÓN PERSONAL'");
    expect(nutrition).toContain('Sin indicaciones registradas.');
  });
});
```

### Test de aceptación: `e2e/panel-conectado.e2e.ts` (copiar tal cual)

```ts
import { test, expect, type Page } from '@playwright/test';
import { createFakeVaultServer, type FakeVaultServer } from '../tests/support/fakeVaultServer';
import { PASS, goTo, openFresh, todayTitle } from './support/app';
import { acceptConsent, addWeight, expectSynced, linkSecondDevice, newDevice, presetLive, signIn, switchToLive, syncNow, type Device } from './support/sync';

/** Panel en modo conectado: lo que muestra sale del espacio cifrado de la cuenta (el que se sincroniza), nunca del
 * módulo de demostración; sin datos, queda vacío; y ningún dato de salud se pide en claro al servidor. */

test.describe.configure({ mode: 'serial' });

let server: FakeVaultServer;
let a: Device;
let b: Device;

const walkMinutes = (page: Page) => page.locator('.walk-card .hero-number');
const weightStat = (page: Page) => page.locator('.mini-stat', { hasText: 'PESO REGISTRADO' }).locator('strong');
const PLAINTEXT_HEALTH = ['/api/v1/health/dashboard', '/api/v1/weight/history', '/api/v1/habits', '/api/v1/nutrition/plan', '/api/v1/journal', '/api/v1/panic/events'];
const plaintextHealthCalls = () => server.log.filter(e => PLAINTEXT_HEALTH.includes(e.path)).map(e => `${e.method} ${e.path}`);

test.beforeAll(async ({ browser }) => {
  test.setTimeout(180_000);
  server = createFakeVaultServer();
  a = await newDevice(browser, server);
  b = await newDevice(browser, server);
  await presetLive(b.context);
  await openFresh(a.page);
  await switchToLive(a.page);
  await signIn(a.page);
  await acceptConsent(a.page);
  await expectSynced(a.page);
});

test.afterAll(async () => {
  await a?.context.close();
  await b?.context.close();
});

test('modo conectado sin datos: el panel queda vacío, sin cifras ni pauta de ejemplo', async () => {
  await goTo(a.page, 'Hoy');
  await expect(todayTitle(a.page)).toBeVisible();
  await expect(walkMinutes(a.page)).toHaveText(/^0\s*min$/);
  await goTo(a.page, 'Mis metas');
  await expect(weightStat(a.page)).toHaveText(/^—\s*kg$/);
  await goTo(a.page, 'Nutrición');
  await expect(a.page.getByText('SIN PAUTA', { exact: true })).toBeVisible();
  await expect(a.page.getByText('EJEMPLO', { exact: true })).toHaveCount(0);
  await expect(a.page.getByText('Sin indicaciones registradas.').first()).toBeVisible();
  expect(plaintextHealthCalls()).toEqual([]);
});

test('con datos: el segundo dispositivo ve en el panel lo que registró el primero', async () => {
  test.setTimeout(150_000);
  await goTo(a.page, 'Hoy');
  await a.page.getByRole('button', { name: 'Registrar 10 min' }).click();
  await expect(walkMinutes(a.page)).toHaveText(/^10\s*min$/);
  await addWeight(a.page, '70.5');
  await expect(weightStat(a.page)).toHaveText(/^70\.5\s*kg$/);
  await syncNow(a.page);
  await expectSynced(a.page);
  await linkSecondDevice(b.page, PASS);
  await expect(walkMinutes(b.page)).toHaveText(/^10\s*min$/, { timeout: 30_000 });
  await goTo(b.page, 'Mis metas');
  await expect(weightStat(b.page)).toHaveText(/^70\.5\s*kg$/);
  expect(plaintextHealthCalls()).toEqual([]);
  expect(server.legacyCalls).toEqual([]);
});

test('tras recargar, el panel conectado vuelve a leer el espacio y no la demostración', async () => {
  test.setTimeout(120_000);
  await b.page.reload();
  // Tras recargar: primero se desbloquea el espacio y, como la sesión vive en memoria, después se vuelve a iniciar sesión.
  await expect(b.page.getByRole('heading', { name: 'Desbloquea tu espacio.' })).toBeVisible({ timeout: 20_000 });
  await b.page.getByLabel('Contraseña', { exact: true }).fill(PASS);
  await b.page.getByRole('button', { name: 'Desbloquear', exact: true }).click();
  await signIn(b.page);
  await expect(todayTitle(b.page)).toBeVisible({ timeout: 30_000 });
  await expect(walkMinutes(b.page)).toHaveText(/^10\s*min$/);
  await expect(b.page.getByText('MODO DEMOSTRACIÓN LOCAL')).toHaveCount(0);
  expect(plaintextHealthCalls()).toEqual([]);
});
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-datos-reales 1 --rojo 'PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH npx vitest run tests/panel-datos-reales.test.ts'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-datos-reales 1 'PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH npx vitest run tests/panel-datos-reales.test.ts tests/sync-cableado.test.ts tests/privacy-claims.test.ts tests/no-plaintext-health.test.ts && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH E2E_PORT=4547 npx playwright test e2e/panel-conectado.e2e.ts e2e/sincronizacion.e2e.ts e2e/funciones.e2e.ts'
```

Salida esperada: la primera, rojo (falta `src/services/localHealth`); la segunda, `Test Files 4 passed`, build completo y
`passed` en las tres E2E sin fallos.

Criterios: en modo conectado `dashboard.isDemo` nunca es `true`; sin datos, ceros y «SIN PAUTA»; con el espacio
bloqueado, `refresh` no deja «Espacio bloqueado.» como error; el modo demo sigue igual (pauta de ejemplo con «EJEMPLO»).

## Tarea 2 — Tema claro que respeta `prefers-color-scheme`

Archivos: `src/styles/global.css`, `src/layouts/AppLayout.astro`, `src/components/MindCharts.tsx`,
`src/components/views/Goals.tsx` (solo colores del gráfico), `tests/tema-claro.test.ts` (nuevo), `e2e/tema-claro.e2e.ts` (nuevo).

- `AppLayout.astro`: `<meta name="color-scheme" content="dark light" />` y dos `theme-color`:
  `<meta name="theme-color" content="#090A0F" media="(prefers-color-scheme: dark)" />` y
  `<meta name="theme-color" content="#F5F7F8" media="(prefers-color-scheme: light)" />` (formato exacto del test).
- `global.css`: el `:root` oscuro conserva `color-scheme:dark` y `--base:#090a0f` y suma `--text:#e9f2f4`. Pasar a tokens
  (`var(--…)`) los colores fijos de fondos, paneles (incluidos los `linear-gradient` de `.panel` y similares), bordes, texto,
  texto secundario, acentos de texto y estados (error, aviso, ok), y añadir al final
  `@media (prefers-color-scheme: light){:root{color-scheme:light;--base:#…;--panel:#…;--panel2:#…;--line:#…;--sub:#…;--text:#…;…}…}`
  con los valores claros y las reglas puntuales que haga falta reescribir dentro de ese bloque. Referencia de paleta clara
  (ajustable mientras pasen las pruebas): fondo `#f5f7f8`, panel `#ffffff`, panel2 `#eef2f4`, línea `#d3dbe2`,
  texto `#0f1720`, secundario `#4a5565`, acento de texto `#047857`, error `#b91c1c`, aviso `#92400e`.
  Contraste AA en **los dos** modos: texto 4.5:1, componentes de interfaz y foco 3:1. El oscuro no cambia de aspecto.
- Gráficos (`MindCharts.tsx`, `Goals.tsx:59`): ejes, cuadrícula, tooltip y textos sin hex fijos que rompan el claro:
  usar clases CSS sobre los elementos `.recharts-*` o leer los tokens con `getComputedStyle(document.documentElement)`;
  nada de atributos `style` nuevos. Las series pueden mantener su color si cumplen 3:1 contra el panel en ambos modos.
- El color nunca es el único portador de información (ya cumplido; no romperlo).

### Test de aceptación: `tests/tema-claro.test.ts` (copiar tal cual)

```ts
import { describe, it, expect } from 'vitest';
import { readFileSync } from 'node:fs';

const read = (path: string) => readFileSync(path, 'utf8');

/** Contenido entre llaves del primer bloque que abre `start` (llaves balanceadas), o null si no existe. */
function block(css: string, start: RegExp): string | null {
  const m = start.exec(css);
  if (!m) return null;
  const open = m.index + m[0].length - 1;
  let depth = 0;
  for (let i = open; i < css.length; i++) {
    if (css[i] === '{') depth++;
    else if (css[i] === '}') { depth--; if (depth === 0) return css.slice(open + 1, i); }
  }
  return null;
}
const token = (root: string, name: string): string => {
  const m = new RegExp(`${name}:\\s*(#[0-9a-fA-F]{6})\\b`).exec(root);
  if (!m?.[1]) throw new Error(`falta el token ${name} con un color #rrggbb`);
  return m[1];
};
const lum = (hex: string): number => {
  const [r, g, b] = [1, 3, 5].map(i => { const c = Number.parseInt(hex.slice(i, i + 2), 16) / 255; return c <= 0.03928 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4; }) as [number, number, number];
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
};
const contrast = (a: string, b: string): number => { const [hi, lo] = [lum(a), lum(b)].sort((x, y) => y - x) as [number, number]; return (hi + 0.05) / (lo + 0.05); };

describe('tema claro: la app respeta prefers-color-scheme', () => {
  const css = read('src/styles/global.css');
  const layout = read('src/layouts/AppLayout.astro');
  const light = block(css, /@media\s*\(prefers-color-scheme:\s*light\)\s*\{/);
  const lightRoot = light === null ? null : block(light, /:root\s*\{/);

  it('el documento declara los dos esquemas y un color de barra para cada uno', () => {
    expect(layout).toContain('<meta name="color-scheme" content="dark light" />');
    expect(layout).not.toContain('<meta name="color-scheme" content="dark" />');
    expect(layout).toMatch(/<meta name="theme-color" content="#[0-9A-Fa-f]{6}" media="\(prefers-color-scheme: light\)" \/>/);
    expect(layout).toMatch(/<meta name="theme-color" content="#[0-9A-Fa-f]{6}" media="\(prefers-color-scheme: dark\)" \/>/);
  });

  it('hay un bloque claro que cambia el esquema y redefine los tokens base', () => {
    expect(light, '@media (prefers-color-scheme: light)').not.toBeNull();
    expect(lightRoot, ':root dentro del bloque claro').not.toBeNull();
    expect(lightRoot).toMatch(/color-scheme:\s*light/);
    for (const name of ['--base', '--panel', '--panel2', '--line', '--sub', '--text']) token(lightRoot ?? '', name);
  });

  it('los tokens claros cumplen AA: texto y texto secundario a 4.5:1 sobre el fondo y los paneles', () => {
    const root = lightRoot ?? '';
    const [base, panel, panel2, text, sub] = ['--base', '--panel', '--panel2', '--text', '--sub'].map(n => token(root, n)) as [string, string, string, string, string];
    expect(lum(base), 'el fondo claro es claro').toBeGreaterThan(0.75);
    expect(lum(panel), 'el panel claro es claro').toBeGreaterThan(0.75);
    for (const bg of [base, panel, panel2]) {
      expect(contrast(text, bg), `--text sobre ${bg}`).toBeGreaterThanOrEqual(4.5);
      expect(contrast(sub, bg), `--sub sobre ${bg}`).toBeGreaterThanOrEqual(4.5);
    }
  });

  it('el tema oscuro sigue igual y también define --text', () => {
    const dark = block(css, /:root\s*\{/) ?? '';
    expect(dark).toMatch(/color-scheme:\s*dark/);
    expect(dark).toContain('--base:#090a0f');
    expect(contrast(token(dark, '--text'), token(dark, '--base'))).toBeGreaterThanOrEqual(4.5);
  });
});
```

### Test de aceptación: `e2e/tema-claro.e2e.ts` (copiar tal cual)

```ts
import AxeBuilder from '@axe-core/playwright';
import { test, expect, type Page } from '@playwright/test';
import { goTo, openFresh } from './support/app';
import { addWeight } from './support/sync';

/** Tema claro: con el sistema en claro la app se ve clara (antes seguía oscura) y el contraste se mide en el navegador. */

const WCAG = ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'];
const VIEWS = ['Hoy', 'Nutrición', 'Mente', 'Mis metas'] as const;
type RGBA = [number, number, number, number];

const parse = (css: string): RGBA => {
  const p = css.match(/[\d.]+/g)?.map(Number) ?? [];
  if (p.length < 3) throw new Error(`color no reconocido: ${css}`);
  return [p[0] ?? 0, p[1] ?? 0, p[2] ?? 0, p.length > 3 ? p[3] ?? 1 : 1];
};
const over = (fg: RGBA, bg: RGBA): RGBA => {
  const a = fg[3];
  return [fg[0] * a + bg[0] * (1 - a), fg[1] * a + bg[1] * (1 - a), fg[2] * a + bg[2] * (1 - a), 1];
};
const lum = ([r, g, b]: RGBA): number => {
  const f = (v: number) => { const c = v / 255; return c <= 0.03928 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4; };
  return 0.2126 * f(r) + 0.7152 * f(g) + 0.0722 * f(b);
};
const contrast = (a: RGBA, b: RGBA): number => { const [hi, lo] = [lum(a), lum(b)].sort((x, y) => y - x) as [number, number]; return (hi + 0.05) / (lo + 0.05); };

/** Fondo efectivo del primer elemento visible que calza con `selector`: compone los background-color de sus
 * ancestros (del documento hacia adentro) sobre el color de lienzo del esquema. Los degradados cuentan por su
 * parada más desfavorable: la más oscura en claro y la más clara en oscuro. */
async function background(page: Page, selector: string, scheme: 'light' | 'dark'): Promise<RGBA> {
  const chain = await page.evaluate(sel => {
    const el = Array.from(document.querySelectorAll<HTMLElement>(sel)).find(e => e.getBoundingClientRect().height > 0);
    if (!el) throw new Error(`no hay elemento visible para ${sel}`);
    const out: { color: string; stops: string[] }[] = [];
    for (let n: HTMLElement | null = el; n; n = n.parentElement) {
      const s = getComputedStyle(n);
      out.push({ color: s.backgroundColor, stops: s.backgroundImage.includes('gradient') ? s.backgroundImage.match(/rgba?\([^)]*\)/g) ?? [] : [] });
    }
    return out.reverse();
  }, selector);
  let acc: RGBA = scheme === 'light' ? [255, 255, 255, 1] : [18, 18, 18, 1];
  for (const { color, stops } of chain) {
    acc = over(parse(color), acc);
    if (stops.length) {
      const base = acc;
      const layered = stops.map(s => over(parse(s), base)).sort((x, y) => lum(x) - lum(y));
      acc = (scheme === 'light' ? layered[0] : layered[layered.length - 1]) ?? base;
    }
  }
  return acc;
}
const textColor = (page: Page, selector: string) => page.evaluate(sel => {
  const el = Array.from(document.querySelectorAll<HTMLElement>(sel)).find(e => e.getBoundingClientRect().height > 0);
  if (!el) throw new Error(`no hay elemento visible para ${sel}`);
  return getComputedStyle(el).color;
}, selector);

for (const scheme of ['light', 'dark'] as const) {
  test.describe(`esquema ${scheme === 'light' ? 'claro' : 'oscuro'}`, () => {
    test.use({ colorScheme: scheme, viewport: { width: 1280, height: 800 }, reducedMotion: 'reduce' });

    test('el fondo, los paneles y los títulos siguen el esquema del sistema', async ({ page }) => {
      await openFresh(page);
      expect(await page.evaluate(() => getComputedStyle(document.documentElement).colorScheme)).toBe(scheme);
      for (const view of VIEWS) {
        await goTo(page, view);
        const body = await background(page, 'body', scheme);
        const panel = await background(page, '.main-content .panel', scheme);
        const title = parse(await textColor(page, '.main-content h1'));
        if (scheme === 'light') {
          expect(lum(body), `${view}: fondo claro`).toBeGreaterThan(0.7);
          expect(lum(panel), `${view}: panel claro`).toBeGreaterThan(0.7);
          expect(lum(title), `${view}: título oscuro`).toBeLessThan(0.2);
        } else {
          expect(lum(body), `${view}: fondo oscuro`).toBeLessThan(0.05);
          expect(lum(panel), `${view}: panel oscuro`).toBeLessThan(0.1);
          expect(lum(title), `${view}: título claro`).toBeGreaterThan(0.6);
        }
        expect(contrast(title, body), `${view}: contraste del título`).toBeGreaterThanOrEqual(4.5);
      }
    });
  });
}

test.describe('tema claro: contraste medido', () => {
  test.use({ colorScheme: 'light', viewport: { width: 1280, height: 800 }, reducedMotion: 'reduce' });

  test('axe sin violaciones serias en las cuatro vistas y en la puerta de acceso', async ({ page }) => {
    test.setTimeout(150_000);
    await openFresh(page);
    const found: string[] = [];
    const scan = async (where: string) => {
      const { violations } = await new AxeBuilder({ page }).withTags(WCAG).analyze();
      for (const v of violations.filter(v => v.impact === 'serious' || v.impact === 'critical')) found.push(`${where}: ${v.id} → ${v.nodes.map(n => String(n.target)).join(', ')}`);
    };
    for (const view of VIEWS) { await goTo(page, view); await scan(view); }
    await page.getByRole('button', { name: 'Iniciar sesión', exact: true }).click();
    await expect(page.getByRole('heading', { name: 'Bienvenido de nuevo.' })).toBeVisible();
    await scan('acceso');
    expect(found).toEqual([]);
  });

  test('los ejes del gráfico de peso se leen sobre su panel', async ({ page }) => {
    await openFresh(page);
    await addWeight(page, '70.5');
    await addWeight(page, '70.1');
    const tick = page.locator('.recharts-cartesian-axis-tick-value').first();
    await expect(tick).toBeVisible();
    const fill = parse(await tick.evaluate(el => getComputedStyle(el).fill));
    const panel = await background(page, '.main-content .panel:has(.recharts-cartesian-axis-tick-value)', 'light');
    expect(contrast(fill, panel)).toBeGreaterThanOrEqual(4.5);
  });
});
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-datos-reales 2 --rojo 'PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH npx vitest run tests/tema-claro.test.ts'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-datos-reales 2 'PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH npx vitest run tests/tema-claro.test.ts tests/csp-headers.test.ts && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH E2E_PORT=4547 npx playwright test e2e/tema-claro.e2e.ts e2e/accesibilidad.e2e.ts e2e/wcag-aa.e2e.ts e2e/restaurar.e2e.ts'
```

Salida esperada: rojo la primera (4 fallos); la segunda, `Test Files 2 passed`, build y las cuatro E2E en verde
(axe en claro y oscuro, contrastes medidos de `wcag-aa.e2e.ts`, que ahora corren en claro).

## Tarea 3 — Enlaces de la puerta de acceso con área táctil y separación

Archivos: `src/components/AuthGate.tsx`, `src/styles/global.css`, `e2e/acceso-y-cuenta.e2e.ts` (nuevo, compartido con la Tarea 4).

- Envolver los dos botones de `AuthGate.tsx:30` en `<div className="auth-links">…</div>` (mismo texto, mismos manejadores).
- CSS: `.auth-links{display:flex;flex-direction:column;align-items:center;gap:8px;margin:17px 0 0}` y para
  `.auth-links .text-link{min-height:44px;min-width:44px;padding:0 12px;justify-content:center}` (sin `margin:auto`
  que los junte). Foco visible como el resto de `.text-link`.

### Test de aceptación: `e2e/acceso-y-cuenta.e2e.ts` (copiar tal cual; cubre Tareas 3 y 4)

```ts
import { test, expect, type Locator } from '@playwright/test';
import { createFakeVaultServer } from '../tests/support/fakeVaultServer';
import { goTo, openFresh } from './support/app';
import { ACCOUNT_PASS, newDevice, signIn, switchToLive } from './support/sync';

/** Retoques de la puerta de acceso y del formulario «Contraseña de la cuenta», a 1280 y a 390 px. */

type Box = { x: number; y: number; width: number; height: number };
async function box(l: Locator): Promise<Box> {
  const b = await l.boundingBox();
  if (!b) throw new Error('el elemento no tiene caja visible');
  return b;
}
/** Separación entre dos cajas: la vertical si están en filas distintas, la horizontal si comparten fila. Negativa = se pisan. */
function gap(a: Box, b: Box): number {
  const vertical = Math.max(b.y - (a.y + a.height), a.y - (b.y + b.height));
  const horizontal = Math.max(b.x - (a.x + a.width), a.x - (b.x + b.width));
  return Math.max(vertical, horizontal);
}

for (const viewport of [{ width: 1280, height: 800 }, { width: 390, height: 844 }]) {
  test.describe(`${viewport.width}×${viewport.height}`, () => {
    test.use({ viewport, reducedMotion: 'reduce' });

    test('«Crear cuenta nueva» / «Ya tengo cuenta» y «Continuar sin sesión» tienen área táctil propia y no quedan pegados', async ({ page }) => {
      await openFresh(page);
      await page.getByRole('button', { name: 'Iniciar sesión', exact: true }).click();
      await expect(page.getByRole('heading', { name: 'Bienvenido de nuevo.' })).toBeVisible();
      const cancel = page.getByRole('button', { name: 'Continuar sin sesión', exact: true });
      for (const name of ['Crear cuenta nueva', 'Ya tengo cuenta'] as const) {
        const toggle = page.getByRole('button', { name, exact: true });
        const [t, c] = [await box(toggle), await box(cancel)];
        for (const [label, b] of [[name, t], ['Continuar sin sesión', c]] as const) {
          expect(b.width, `${label}: ancho`).toBeGreaterThanOrEqual(44);
          expect(b.height, `${label}: alto`).toBeGreaterThanOrEqual(44);
        }
        expect(gap(t, c), `separación entre «${name}» y «Continuar sin sesión»`).toBeGreaterThanOrEqual(8);
        if (name === 'Crear cuenta nueva') {
          await toggle.click();
          await expect(page.getByRole('heading', { name: 'Crea tu espacio.' })).toBeVisible();
        }
      }
    });

    test('el error de la contraseña actual aparece junto a su campo y sigue descrito por aria-describedby', async ({ browser }) => {
      test.setTimeout(120_000);
      const server = createFakeVaultServer();
      const d = await newDevice(browser, server);
      try {
        await d.page.setViewportSize(viewport);
        await openFresh(d.page);
        await switchToLive(d.page);
        server.accountPassword = ACCOUNT_PASS;
        await signIn(d.page);
        await goTo(d.page, 'Mis metas');
        const form = d.page.getByRole('form', { name: 'Contraseña de la cuenta' });
        const current = form.getByLabel('Contraseña actual de la cuenta');
        await current.fill('equivocada-000x');
        await form.getByLabel('Nueva contraseña de la cuenta', { exact: true }).fill('cuenta-nueva-e2e-77');
        await form.getByLabel('Repetir la nueva contraseña de la cuenta').fill('cuenta-nueva-e2e-77');
        const submit = form.getByRole('button', { name: 'Cambiar contraseña de la cuenta' });
        await submit.click();
        const error = form.locator('#account-password-current-error');
        await expect(error).toHaveText('La contraseña actual no es correcta.');
        await expect(current).toHaveAttribute('aria-describedby', 'account-password-current-error');
        await expect(current).toHaveAccessibleDescription('La contraseña actual no es correcta.');
        await expect(current).toHaveAttribute('aria-invalid', 'true');
        await expect(current).toBeFocused();
        const [input, err, button] = [await box(current), await box(error), await box(submit)];
        expect(err.y, 'el error va debajo de su campo').toBeGreaterThanOrEqual(input.y + input.height - 1);
        expect(err.y - (input.y + input.height), 'y pegado a él, no al final del formulario').toBeLessThanOrEqual(24);
        expect(err.x < input.x + input.width && err.x + err.width > input.x, 'en la misma columna que su campo').toBe(true);
        expect(err.y + err.height, 'antes del botón de enviar').toBeLessThanOrEqual(button.y + 1);
      } finally { await d.context.close(); }
    });
  });
}
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-datos-reales 3 --rojo 'PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH E2E_PORT=4547 npx playwright test e2e/acceso-y-cuenta.e2e.ts --grep "área táctil"'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-datos-reales 3 'PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH E2E_PORT=4547 npx playwright test e2e/acceso-y-cuenta.e2e.ts --grep "área táctil" && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH E2E_PORT=4547 npx playwright test e2e/cuenta-contrato.e2e.ts'
```

Salida esperada: rojo la primera (alto 18 < 44, separación 0); la segunda, `2 passed` y `cuenta-contrato` en verde.

## Tarea 4 — El error de la contraseña actual junto a su campo

Archivos: `src/components/AccountPasswordForm.tsx`, `src/styles/global.css`, `tests/account-password-form.test.ts` (nuevo).

- Cada campo queda en `<div className="password-field"><label>…<input …/></label><p id="account-password-…-error" role="alert" className={…}>…</p></div>`,
  para los tres campos (actual, nueva y repetir: el mismo defecto). Los ids, `role="alert"`, `aria-invalid`,
  `aria-describedby` y el foco al primer campo con error no cambian. El aviso **general** (`generalRef`) se queda después
  del botón. El `<p>` va fuera del `<label>` (no cambia el nombre accesible).
- CSS: `.password-field{display:flex;flex-direction:column;gap:4px;min-width:0}` y, dentro, el `.error-line` sin el
  margen vertical de 12 px (p. ej. `.password-field .error-line{margin:0}`), de modo que el aviso quede a ≤ 24 px bajo
  el campo. La rejilla `.password-form` sigue con 3 columnas en escritorio y 1 en móvil; el botón sigue debajo.

### Test de aceptación: `tests/account-password-form.test.ts` (copiar tal cual)

```ts
import { describe, expect, it, vi } from 'vitest';
import { createElement } from 'react';
import { renderToStaticMarkup } from 'react-dom/server';

vi.mock('../src/context/AppContext', () => ({ useApp: () => ({ changeAccountPassword: vi.fn() }) }));
const { AccountPasswordForm } = await import('../src/components/AccountPasswordForm');
const html = renderToStaticMarkup(createElement(AccountPasswordForm));

/** Posición de `needle` en el marcado, exigiendo que aparezca exactamente una vez. */
function once(needle: string): number {
  const first = html.indexOf(needle);
  expect(first, `${needle} debe aparecer`).toBeGreaterThan(-1);
  expect(html.indexOf(needle, first + 1), `${needle} debe aparecer una sola vez`).toBe(-1);
  return first;
}

describe('Contraseña de la cuenta: cada aviso va junto a su campo', () => {
  it('el aviso de la contraseña actual va justo después de su campo, fuera de su etiqueta y antes del campo siguiente', () => {
    const input = once('autoComplete="current-password"');
    const error = once('id="account-password-current-error"');
    const next = once('Nueva contraseña de la cuenta<');
    expect(error).toBeGreaterThan(input);
    expect(error).toBeLessThan(next);
    expect(html.slice(input, error), 'el aviso queda fuera de la etiqueta: no cambia el nombre accesible del campo').toContain('</label>');
  });

  it('los avisos de la contraseña nueva y de la repetición también van junto a su campo, antes del botón', () => {
    const [newInput, repeatInput] = (() => {
      const first = html.indexOf('autoComplete="new-password"');
      const second = html.indexOf('autoComplete="new-password"', first + 1);
      expect(first).toBeGreaterThan(-1);
      expect(second).toBeGreaterThan(first);
      return [first, second];
    })();
    const nextError = once('id="account-password-next-error"');
    const repeatLabel = once('Repetir la nueva contraseña de la cuenta<');
    const repeatError = once('id="account-password-repeat-error"');
    const submit = once('Cambiar contraseña de la cuenta</button>');
    expect(nextError).toBeGreaterThan(newInput);
    expect(nextError).toBeLessThan(repeatLabel);
    expect(repeatError).toBeGreaterThan(repeatInput);
    expect(repeatError).toBeLessThan(submit);
  });

  it('los avisos conservan su rol de alerta', () => {
    for (const id of ['account-password-current-error', 'account-password-next-error', 'account-password-repeat-error']) {
      expect(html).toMatch(new RegExp(`<p id="${id}" role="alert"`));
    }
  });
});
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-datos-reales 4 --rojo 'PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH npx vitest run tests/account-password-form.test.ts'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-datos-reales 4 'PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH npx vitest run tests/account-password-form.test.ts && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH E2E_PORT=4547 npx playwright test e2e/acceso-y-cuenta.e2e.ts e2e/cuenta-contrato.e2e.ts'
```

Salida esperada: rojo la primera (2 fallos de orden); la segunda, `Test Files 1 passed`, y las E2E en verde (4 + las de contrato).

## Tarea 5 — Tema claro: campos de formulario y estados interactivos (v2)

Archivos: `src/styles/global.css` (solo dentro del bloque `@media (prefers-color-scheme: light)` o con tokens que el
oscuro defina con sus valores actuales), `e2e/tema-claro-controles.e2e.ts` (nuevo). Borrar `e2e/debug-consent.e2e.ts`
(sin seguimiento, no se commitea).

- En claro, `input`, `textarea`, `select` y la etiqueta de archivo: fondo claro (luminancia > 0.7), texto `--text`
  (≥ 4.5:1), placeholder ≥ 4.5:1, borde ≥ 3:1 y foco visible.
- En claro, los estados `:hover`, `:focus`, `:focus-visible`, `:active`, `.active` y `[aria-pressed="true"]` de `.btn`
  (todas sus variantes), `.text-link`, `.habit-button`, `.sound-item` y la navegación: texto ≥ 4.5:1 sobre su fondo y
  borde/foco ≥ 3:1. El oscuro no cambia de aspecto (`e2e/tema-claro.e2e.ts` en oscuro sigue verde).

### Test de aceptación: `e2e/tema-claro-controles.e2e.ts` (copiar tal cual)

```ts
import AxeBuilder from '@axe-core/playwright';
import { test, expect, type Page } from '@playwright/test';
import { goTo, openFresh } from './support/app';

/** Tema claro, segunda parte: campos de formulario claros y estados interactivos (hover y foco) de los botones
 * con contraste AA. Antes quedaban con los colores del tema oscuro. */

const WCAG = ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'];
type RGBA = [number, number, number, number];
const parse = (css: string): RGBA => {
  const p = css.match(/[\d.]+/g)?.map(Number) ?? [];
  if (p.length < 3) throw new Error(`color no reconocido: ${css}`);
  return [p[0] ?? 0, p[1] ?? 0, p[2] ?? 0, p.length > 3 ? p[3] ?? 1 : 1];
};
const over = (fg: RGBA, bg: RGBA): RGBA => { const a = fg[3]; return [fg[0] * a + bg[0] * (1 - a), fg[1] * a + bg[1] * (1 - a), fg[2] * a + bg[2] * (1 - a), 1]; };
const lum = ([r, g, b]: RGBA): number => {
  const f = (v: number) => { const c = v / 255; return c <= 0.03928 ? c / 12.92 : ((c + 0.055) / 1.055) ** 2.4; };
  return 0.2126 * f(r) + 0.7152 * f(g) + 0.0722 * f(b);
};
const contrast = (a: RGBA, b: RGBA): number => { const [hi, lo] = [lum(a), lum(b)].sort((x, y) => y - x) as [number, number]; return (hi + 0.05) / (lo + 0.05); };

/** Para cada campo visible: su color de texto y su fondo como cadena de colores (y paradas de degradado) del documento hacia adentro. */
async function fields(page: Page): Promise<{ name: string; color: string; chain: { color: string; stops: string[] }[] }[]> {
  return page.evaluate(() => Array.from(document.querySelectorAll<HTMLElement>('input:not([type=checkbox]):not([type=radio]):not([type=range]):not([type=file]), textarea, select'))
    .filter(el => { const b = el.getBoundingClientRect(); return b.width > 0 && b.height > 0 && getComputedStyle(el).visibility !== 'hidden'; })
    .map(el => {
      const chain: { color: string; stops: string[] }[] = [];
      for (let n: HTMLElement | null = el; n; n = n.parentElement) {
        const s = getComputedStyle(n);
        chain.push({ color: s.backgroundColor, stops: s.backgroundImage.includes('gradient') ? s.backgroundImage.match(/rgba?\([^)]*\)/g) ?? [] : [] });
      }
      return { name: el.getAttribute('aria-label') || el.id || el.getAttribute('name') || el.getAttribute('placeholder') || el.tagName, color: getComputedStyle(el).color, chain: chain.reverse() };
    }));
}
function effective(chain: { color: string; stops: string[] }[]): RGBA {
  let acc: RGBA = [255, 255, 255, 1];
  for (const { color, stops } of chain) {
    acc = over(parse(color), acc);
    if (stops.length) { const base = acc; acc = stops.map(s => over(parse(s), base)).sort((x, y) => lum(x) - lum(y))[0] ?? base; }
  }
  return acc;
}
async function expectLightFields(page: Page, where: string): Promise<void> {
  const list = await fields(page);
  expect(list.length, `${where}: hay campos que medir`).toBeGreaterThan(0);
  const bad: string[] = [];
  for (const f of list) {
    const bg = effective(f.chain);
    const fg = parse(f.color);
    if (lum(bg) <= 0.7 || contrast(fg, bg) < 4.5) bad.push(`${where} · ${f.name}: fondo lum ${lum(bg).toFixed(2)}, contraste ${contrast(fg, bg).toFixed(2)}`);
  }
  expect(bad).toEqual([]);
}
/** Pasa el puntero y luego el foco por cada botón .btn visible y corre axe sobre ese botón en cada estado. */
async function expectButtonStates(page: Page, where: string): Promise<string[]> {
  const found: string[] = [];
  const count = await page.locator('.main-content .btn:visible').count();
  expect(count, `${where}: hay botones que medir`).toBeGreaterThan(0);
  for (let i = 0; i < count; i++) {
    const button = page.locator('.main-content .btn:visible').nth(i);
    await button.evaluate(el => el.setAttribute('data-estado-medido', ''));
    const label = ((await button.textContent()) ?? '').trim().slice(0, 40);
    for (const state of ['hover', 'focus'] as const) {
      if (state === 'hover') await button.hover();
      else await button.focus();
      const { violations } = await new AxeBuilder({ page }).withTags(WCAG).include('[data-estado-medido]').analyze();
      for (const v of violations.filter(v => v.impact === 'serious' || v.impact === 'critical')) found.push(`${where} · ${label} (${state}): ${v.id}`);
    }
    await button.evaluate(el => el.removeAttribute('data-estado-medido'));
    await page.mouse.move(0, 0);
  }
  return found;
}

test.use({ colorScheme: 'light', viewport: { width: 1280, height: 800 }, reducedMotion: 'reduce' });

test('los campos de formulario son claros y legibles en tema claro', async ({ page }) => {
  await openFresh(page);
  await goTo(page, 'Mis metas');
  await expectLightFields(page, 'Mis metas');
  await page.getByRole('button', { name: 'Iniciar sesión', exact: true }).click();
  await expect(page.getByRole('heading', { name: 'Bienvenido de nuevo.' })).toBeVisible();
  await expectLightFields(page, 'acceso');
});

test('hover y foco de los botones mantienen el contraste AA en tema claro', async ({ page }) => {
  test.setTimeout(240_000);
  await openFresh(page);
  const found: string[] = [];
  for (const view of ['Hoy', 'Nutrición', 'Mente', 'Mis metas'] as const) {
    await goTo(page, view);
    found.push(...await expectButtonStates(page, view));
  }
  expect(found).toEqual([]);
});
```

### Verificación

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-datos-reales 5 --rojo 'PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH E2E_PORT=4547 npx playwright test e2e/tema-claro-controles.e2e.ts'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-datos-reales 5 'PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH E2E_PORT=4547 npx playwright test e2e/tema-claro-controles.e2e.ts e2e/tema-claro.e2e.ts e2e/sincronizacion.e2e.ts e2e/accesibilidad.e2e.ts e2e/wcag-aa.e2e.ts'
```

Salida esperada: rojo la primera (campos con luminancia 0.01 y `color-contrast` en hover/foco); la segunda, todas en verde.

## Tarea 6 — Integrar la base actualizada (`origin/feature/claude-integracion-20261121` en 71103aa, cuenta-derechos) (v3)

Estado de partida: las Tareas 1-5 están commiteadas (hasta `7f85b24`). Su verificación v1 (rojos incluidos) quedó
archivada en `.superpowers/minimax/panel-datos-reales/verificacion-v1.txt`; `verificacion.txt` empieza vacío.

1. `git fetch origin` y `git merge --no-ff origin/feature/claude-integracion-20261121` (sin rebase, sin squash, sin
   `git stash`). Medido por el arquitecto: hay conflictos en `src/context/AppContext.tsx` (7 bloques) y
   `src/styles/global.css` (1 bloque). Se resuelven conservando **los dos** comportamientos:
   - Imports: `import {photoVault,PHOTO_DB_NAME} from '../services/photoVault';`, `import {mockTracks} from '../services/mock';`
     y el de `../services/localHealth`; más todos los imports nuevos de la base (`account`, `VAULT_DB_NAME`, `LEGACY_DB_NAME`…).
   - `useEspacioSeguro(refresh,setDashboard,notify,prepare,accountIdOf,currentMode)`: los dos parámetros nuevos (el de la
     base y el de este plan), y la llamada pasa `()=>sessionRef.current?.user.id??null` y `currentMode`.
   - `settingsRef`/`sessionRef` declarados antes de `refresh` (este plan) y el cuerpo nuevo de `prepare` de la base.
   - Lo nuevo de la base que usa `mockPlan` o `defaultDashboard` (p. ej. `resetAfterDeletion`) pasa a
     `defaultPlan(settingsRef.current.mode)` y `emptyDashboard(settingsRef.current.mode)`: `tests/panel-datos-reales.test.ts`
     prohíbe `mockPlan`, `defaultDashboard`, `isDemo:true` y `mock.` en el contexto.
   - `global.css`: se conservan el bloque de tema claro de este plan y las reglas del diálogo de cuenta de la base; los
     elementos nuevos de la base (`.account-dialog*`, `.account-actions`) cumplen AA en claro y en oscuro.
   - Nada más de la base se modifica. Commit de fusión con mensaje en español.
2. Vuelve a registrar en verde, con `verificar.sh`, el comando verde de **cada** Tarea 1 a 5 tal como figura en su
   sección (sin `--rojo`: los rojos ya están en `verificacion-v1.txt`) y el de esta tarea:

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh panel-datos-reales 6 'PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH npx vitest run tests/panel-datos-reales.test.ts tests/sync-cableado.test.ts && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH E2E_PORT=4547 npx playwright test e2e/cuenta-derechos.e2e.ts e2e/panel-conectado.e2e.ts e2e/tema-claro.e2e.ts e2e/tema-claro-controles.e2e.ts'
```

Salida esperada: todo en verde. Después, la Verificación final completa sobre la rama integrada.

## Verificación final (con `verificar.sh panel-datos-reales final '<comando>'`, una por vez y en este orden)

Antes de cada suite: `awk '/MemAvailable/{exit !($2>8000000)}' /proc/meminfo` (≥ 8 GB libres; si no, esperar).

1. `PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH npm run check` → 0 errores.
2. `PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH npm test` → todos los archivos en verde (55 existentes + 3 nuevos).
3. `PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH PUBLIC_API_MODE=mock PUBLIC_BASE_PATH=/ npm run build && PATH=/home/cesar/.nvm/versions/node/v22.23.4/bin:$PATH E2E_PORT=4547 npx playwright test`
   → suite E2E chromium completa en verde (existentes + `panel-conectado`, `tema-claro`, `tema-claro-controles`, `acceso-y-cuenta`).
4. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` → sin hallazgos altos.

## Fuera de alcance

- Usar los endpoints en claro de la API (`/health/dashboard`, `/weight/history`, `/habits`, `/nutrition/plan`…): la PWA
  los dejó al pasar a la bóveda cifrada y no hay endpoint de panel nuevo en `docs/CAMBIOS-DE-CONTRATO-PWA.md`.
- `mockTracks`: son las pistas de audio originales empaquetadas, no datos de salud; siguen igual en los dos modos.
- `src/services/api.ts`, `src/services/billing.ts` y `src/services/mock.ts` (sus `mock.*` ya van detrás del modo).
- Selector manual de tema, `public/manifest.webmanifest` (no admite colores por esquema), rediseño de pantallas.
- `src/services/vault/**`, sincronización, `backend-kit/`, `vendor/`, CSP y cabeceras, `.github/`.
- Push, PR, merge y despliegue (los hace el arquitecto).

PLAN_LISTO
