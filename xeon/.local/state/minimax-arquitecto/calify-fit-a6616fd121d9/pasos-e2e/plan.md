# Plan `pasos-e2e` — podómetro estimado, Playwright E2E, PWA sin conexión y Lighthouse medido (Calify & Fit)

Spec: `docs/superpowers/specs/2026-11-11-calify-cierre-design.md` (decisión 3). Repo: `personal/calify-fit` (rama
`main`, Astro 7 + React 19 + TS 6 + Vitest 5). **Requiere `cifrado-local` y `funciones-pwa` ya en `main`:** los E2E
usan los textos del «Contrato de UI» de `funciones-pwa`.

**Entorno:** Node del sistema 22.23.2; todo con Node 24: `npx -y node@24 ./node_modules/.bin/<bin>`.
`S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Commits en español, uno por tarea, con
`git commit --only -- <rutas>`, **sin** `Co-Authored-By` ni atribución a IA. **Memoria limitada: Playwright siempre
con un solo worker** (está fijado en la configuración; no subirlo).

**Puertos:** vista previa de los E2E en `127.0.0.1:4517`, Lighthouse en `127.0.0.1:4518`. No usar 4321, 4322 ni 4399:
otras sesiones los ocupan. `reuseExistingServer` queda en `false` a propósito: si el puerto está tomado, el fallo
debe verse.

**Regla de los E2E:** los archivos de `e2e/` de este plan se copian **tal cual**. Si un E2E falla, se corrige la
aplicación, no la prueba: prohibido `test.skip`, `test.fixme`, `disableRules`, `exclude` de axe, bajar umbrales o
subir tiempos de espera para que pase. Única excepción: en `e2e/funciones.e2e.ts`, si un texto del «Contrato de UI»
quedó distinto en `main`, se ajusta **el selector** (nunca la aserción) y se deja anotado en `verificacion.txt`.

## Diagnóstico

Medido el 2026-11-11 en Chromium contra el build de `main` (`astro preview`), con los mismos pasos que los specs de
este plan:

- **Pasos solo manuales.** `src/components/views/Today.tsx:15`: botón «500 pasos» y el texto «Entrada manual; no hay
  conteo automático en navegador». `setSteps` (`src/context/AppContext.tsx:89`) calcula con `dashboard` capturado en
  el cierre: llamado desde un `listener` sumaría sobre un valor viejo. Una PWA no accede a Health Connect ni a
  HealthKit; `DeviceMotionEvent` sí existe, y en el Chromium probado `DeviceMotionEvent.requestPermission` **también
  es una función** (no es exclusivo de iOS): hay que llamarlo siempre que exista, dentro de un gesto.
- **Sin E2E.** `package.json` no tiene `@playwright/test`; `scripts/verificar-navegador-cifrado.mjs` es un guion
  suelto. `docs/FUNCIONALIDADES.md` §3.9 dice «sin probar en un navegador real» y §7 «sin pruebas: service worker,
  modo sin conexión, accesibilidad automatizada».
- **Ya funciona (los specs lo fijan como regresión):** crear contraseña → bienvenida → diario → recargar →
  contraseña incorrecta («Contraseña incorrecta.» en `role="alert"`) → desbloquear y ver la nota; `localStorage`
  solo con `calify:v1:settings` tras «Guardar conexión»; la base cifrada no contiene la nota en claro; el service
  worker (`public/sw.js`) queda activo, controla la página y precarga `/`, `/index.html`, el JS y CSS de `_astro`,
  el manifest, los íconos y los tres audios; con `context.setOffline(true)` la app recarga, desbloquea y sirve el
  audio (200); autobloqueo a los 10 min con `page.clock` (`App.tsx:15-29`); foco inicial y anillo de foco de 2 px.
- **La app contacta a terceros.** `src/styles/global.css:1` importa Inter y JetBrains Mono desde
  `fonts.googleapis.com` / `fonts.gstatic.com`: cada apertura de una app de salud entrega la IP a Google, bloquea el
  render y falla sin conexión. `public/_headers` los permite en la CSP.
- **axe (WCAG 2.2 AA), violaciones serias, iguales en claro y oscuro:**
  - `color-contrast`: `.brand small` (#667284 sobre #0e1017 = 3.89:1), `.side-section-label` (#6d788c),
    `.breadcrumb > span` (3.98:1 en móvil) y `.btn-panic` (texto blanco sobre #ed4b53).
  - `label-content-name-mismatch`: `.brand` (`App.tsx:35`, `aria-label="Calify Fit inicio"` no contiene el texto visible).
- **Reflow:** en 320 px la vista Nutrición desborda (326 > 320).
- **Teclado:** el espacio de calma no atrapaba ni devolvía el foco, y el ánimo elegido no tenía `aria-pressed`
  (ambos los corrige `funciones-pwa`; el E2E de teclado de aquí lo exige).
- **Solo existe tema oscuro.** `global.css:3` fija los colores en `:root` y no hay `prefers-color-scheme`: con el
  sistema en claro la app se ve igual. Los E2E corren en ambos esquemas para que el día que exista tema claro quede
  cubierto; **este plan no crea un tema claro**, solo declara `color-scheme: dark` para que los controles nativos no
  salgan claros sobre fondo oscuro.
- **Lighthouse nunca se midió.** `dist/_astro` pesa ~650 KB de JS sin comprimir (`App` 436 KB con recharts incluido,
  `client` 208 KB), `App.tsx:7-10` importa las cuatro vistas de forma estática y la primera pantalla (bloqueo) no
  necesita ninguna. `astro preview` no comprime; Cloudflare Pages sí.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** El podómetro es un reductor puro (`feed(estado, muestra)`) más un
  hook que lo conecta al evento del navegador: hay un solo algoritmo y una sola fuente de datos, así que un
  *Strategy* o un *Adapter* sobre «proveedores de pasos» abstraería una única implementación (Health Connect quedó
  fuera por decisión del spec). Los E2E son guiones con funciones de apoyo compartidas (`e2e/support/app.ts`); un
  *Page Object* formal para seis pantallas sería más código que los propios tests. La compuerta de Lighthouse son tres
  funciones puras.

## Tarea 1 — Lib pura del podómetro estimado

**Archivos:** `src/lib/pedometer.ts` (nuevo), `tests/pedometer.test.ts` (nuevo, exacto).

**Contrato e implementación de referencia** (los tests de abajo pasan con este código, verificado; se puede escribir
distinto mientras pasen sin tocarlos y `PEDOMETER` conserve estos valores):

```ts
/** Podómetro ESTIMADO a partir del acelerómetro (DeviceMotionEvent.accelerationIncludingGravity).
 * Es una estimación: no mide distancia ni ritmo, no corre con la app cerrada y no sirve como dato clínico. */
export interface MotionSample { t: number; x: number; y: number; z: number } // t en ms; x, y, z en m/s² con gravedad
export interface PedometerState { steps: number; lastT: number | null; gravity: number; smooth: number; rising: boolean; lastPeakAt: number | null; run: number }
export const PEDOMETER = {
  gravityTauMs: 1000, // pasa-bajos que estima la gravedad (se resta: queda el movimiento)
  smoothTauMs: 80,    // suavizado: atenúa vibración por sobre ~4 Hz
  thresholdMs2: 0.8,  // un pico bajo este valor no es un paso
  minStepMs: 300,     // dos pasos no pueden estar a menos de 300 ms (tope ~3,3 pasos/s)
  maxStepMs: 2000,    // más de 2 s entre picos corta la racha
  minRun: 4,          // los pasos se acreditan recién al cuarto pico seguido (descarta sacudidas sueltas)
  maxGapMs: 1000,     // hueco entre muestras que reinicia los filtros (pestaña en segundo plano)
} as const;
export const initialPedometer: PedometerState = { steps: 0, lastT: null, gravity: 0, smooth: 0, rising: false, lastPeakAt: null, run: 0 };

export function feed(st: PedometerState, s: MotionSample): PedometerState {
  if (![s.t, s.x, s.y, s.z].every(Number.isFinite)) return st;
  const m = Math.hypot(s.x, s.y, s.z);
  if (st.lastT === null) return { ...st, lastT: s.t, gravity: m };
  const dt = s.t - st.lastT;
  if (dt <= 0) return st;
  if (dt > PEDOMETER.maxGapMs) return { ...initialPedometer, steps: st.steps, lastT: s.t, gravity: m };
  const gravity = st.gravity + (m - st.gravity) * (dt / (PEDOMETER.gravityTauMs + dt));
  const smooth = st.smooth + (m - gravity - st.smooth) * (dt / (PEDOMETER.smoothTauMs + dt));
  let { steps, lastPeakAt, run } = st;
  // st.smooth fue un máximo local (venía subiendo y ahora baja) en el instante st.lastT
  if (st.rising && smooth < st.smooth && st.smooth >= PEDOMETER.thresholdMs2 && (lastPeakAt === null || st.lastT - lastPeakAt >= PEDOMETER.minStepMs)) {
    run = lastPeakAt !== null && st.lastT - lastPeakAt <= PEDOMETER.maxStepMs ? run + 1 : 1;
    lastPeakAt = st.lastT;
    if (run === PEDOMETER.minRun) steps += PEDOMETER.minRun; else if (run > PEDOMETER.minRun) steps += 1;
  }
  return { steps, lastT: s.t, gravity, smooth, rising: smooth > st.smooth ? true : smooth < st.smooth ? false : st.rising, lastPeakAt, run };
}
export function countSteps(samples: MotionSample[]): number { return samples.reduce(feed, initialPedometer).steps; }
```

Por qué así: se usa la **magnitud** de la aceleración (no depende de cómo se sostiene el teléfono); los filtros usan
constantes de tiempo y el `dt` real (no dependen de si el sensor entrega 20, 60 o 100 Hz); el paso se acredita recién
al cuarto pico seguido (una sacudida suelta no cuenta).

**Test de aceptación (escribir primero, exacto):** `tests/pedometer.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { PEDOMETER, initialPedometer, feed, countSteps, type MotionSample } from '../src/lib/pedometer';

const G = 9.81;
/** Ruido determinista en [-1, 1] (LCG): las series son idénticas en cada corrida. */
function noise(seed: number) { let s = seed; return () => { s = (s * 1664525 + 1013904223) % 4294967296; return (s / 4294967296) * 2 - 1; }; }
/** Caminata sintética: oscilación sinusoidal sobre la gravedad en un eje. */
function walk(opts: { seconds: number; hz: number; stepHz: number; amplitude: number; axis?: 'x' | 'y' | 'z'; startMs?: number; noiseAmp?: number }): MotionSample[] {
  const { seconds, hz, stepHz, amplitude, axis = 'z', startMs = 0, noiseAmp = 0 } = opts;
  const rnd = noise(42); const out: MotionSample[] = [];
  for (let i = 0; i < seconds * hz; i++) {
    const t = (i * 1000) / hz;
    const v = G + amplitude * Math.sin(2 * Math.PI * stepHz * (t / 1000)) + noiseAmp * rnd();
    out.push({ t: startMs + t, x: axis === 'x' ? v : 0, y: axis === 'y' ? v : 0, z: axis === 'z' ? v : 0 });
  }
  return out;
}
const still = (seconds: number, hz = 50, noiseAmp = 0.15) => walk({ seconds, hz, stepHz: 1, amplitude: 0, noiseAmp });

describe('podómetro estimado: detección de picos', () => {
  it('expone sus parámetros documentados', () => {
    expect(PEDOMETER).toEqual({ gravityTauMs: 1000, smoothTauMs: 80, thresholdMs2: 0.8, minStepMs: 300, maxStepMs: 2000, minRun: 4, maxGapMs: 1000 });
    expect(initialPedometer.steps).toBe(0);
  });
  it('cuenta una caminata regular de 30 s a 1,8 pasos/s (54 ciclos) con error de a lo más 2', () => {
    const n = countSteps(walk({ seconds: 30, hz: 50, stepHz: 1.8, amplitude: 3 }));
    expect(n).toBeGreaterThanOrEqual(52); expect(n).toBeLessThanOrEqual(54);
  });
  it('detecta la caminata suave de recuperación (1,4 pasos/s, amplitud baja) con ruido', () => {
    const n = countSteps(walk({ seconds: 30, hz: 50, stepHz: 1.4, amplitude: 1.5, noiseAmp: 0.1 }));
    expect(n).toBeGreaterThanOrEqual(40); expect(n).toBeLessThanOrEqual(42);
  });
  it('no depende de la orientación del teléfono ni de la frecuencia de muestreo', () => {
    for (const axis of ['x', 'y'] as const) {
      const n = countSteps(walk({ seconds: 30, hz: 50, stepHz: 1.8, amplitude: 3, axis }));
      expect(n).toBeGreaterThanOrEqual(52); expect(n).toBeLessThanOrEqual(54);
    }
    for (const hz of [20, 60, 100]) {
      const n = countSteps(walk({ seconds: 30, hz, stepHz: 1.8, amplitude: 3 }));
      expect(n).toBeGreaterThanOrEqual(52); expect(n).toBeLessThanOrEqual(54);
    }
  });
  it('un teléfono quieto, con ruido de sensor, cuenta 0', () => { expect(countSteps(still(60))).toBe(0); });
  it('una o dos sacudidas sueltas no cuentan (hacen falta 4 picos seguidos)', () => {
    const shake = (at: number): MotionSample[] => Array.from({ length: 5 }, (_, i) => ({ t: at + i * 20, x: 0, y: 0, z: G + 8 }));
    const base = still(10, 50, 0);
    const withShakes = [...base, ...shake(3010), ...shake(5010)].sort((a, b) => a.t - b.t);
    expect(countSteps(withShakes)).toBe(0);
  });
  it('la vibración rápida (12 Hz, p. ej. un vehículo) no se cuenta como pasos', () => {
    expect(countSteps(walk({ seconds: 20, hz: 100, stepHz: 12, amplitude: 3 }))).toBe(0);
  });
  it('tras una pausa retoma el conteo y un hueco largo de muestras no inventa pasos', () => {
    const a = walk({ seconds: 10, hz: 50, stepHz: 2, amplitude: 3 });
    const b = walk({ seconds: 10, hz: 50, stepHz: 2, amplitude: 3, startMs: 25000 }); // 15 s sin muestras
    const n = countSteps([...a, ...b]);
    expect(n).toBeGreaterThanOrEqual(36); expect(n).toBeLessThanOrEqual(40);
    const quiet = walk({ seconds: 10, hz: 50, stepHz: 2, amplitude: 0, startMs: 10000 });
    const m = countSteps([...a, ...quiet, ...walk({ seconds: 10, hz: 50, stepHz: 2, amplitude: 3, startMs: 20000 })]);
    expect(m).toBeGreaterThanOrEqual(36); expect(m).toBeLessThanOrEqual(40);
  });
  it('ignora muestras inválidas o fuera de orden sin alterar el estado', () => {
    const st = walk({ seconds: 5, hz: 50, stepHz: 1.8, amplitude: 3 }).reduce(feed, initialPedometer);
    expect(feed(st, { t: Number.NaN, x: 0, y: 0, z: G })).toBe(st);
    expect(feed(st, { t: (st.lastT ?? 0) + 20, x: Number.POSITIVE_INFINITY, y: 0, z: G })).toBe(st);
    expect(feed(st, { t: (st.lastT ?? 0) - 500, x: 0, y: 0, z: G })).toBe(st);
    expect(feed(st, { t: st.lastT ?? 0, x: 0, y: 0, z: G })).toBe(st);
  });
  it('feed es puro: no muta el estado recibido y el conteo nunca baja', () => {
    const frozen = Object.freeze({ ...initialPedometer });
    let st = frozen as typeof initialPedometer; let prev = 0;
    for (const s of walk({ seconds: 10, hz: 50, stepHz: 1.8, amplitude: 3 })) { st = feed(st, s); expect(st.steps).toBeGreaterThanOrEqual(prev); prev = st.steps; }
    expect(frozen.steps).toBe(0);
    expect(st.steps).toBeGreaterThan(10);
  });
});
```

**Verificación:**
- `bash $S/verificar.sh pasos-e2e 1 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/pedometer.test.ts'`
- `bash $S/verificar.sh pasos-e2e 1 'npx -y node@24 ./node_modules/.bin/vitest run tests/pedometer.test.ts'` → 10 tests pasan.

## Tarea 2 — Podómetro opt-in en Hoy

**Archivos:** `src/hooks/usePedometer.ts` (nuevo), `src/context/AppContext.tsx`, `src/components/App.tsx`,
`src/components/views/Today.tsx`, `src/styles/global.css`, `public/_headers`, `tests/pasos-cableado.test.ts` (nuevo, exacto).

**Contrato:**

```ts
// src/hooks/usePedometer.ts
export type PedometerStatus = 'idle' | 'active' | 'denied' | 'unsupported';
export interface PedometerControls { status: PedometerStatus; sessionSteps: number; start: () => Promise<void>; stop: (options?: { flush?: boolean }) => void }
export function usePedometer(onSteps: (delta: number) => void): PedometerControls;

// AppContext (añadir al valor del contexto)
addSteps: (delta: number) => void;
```

- `start()` se llama **directamente en el `onClick`** (gesto del usuario) y su primer `await` es el permiso:
  sin `window.DeviceMotionEvent` → `'unsupported'`; si `typeof DeviceMotionEvent.requestPermission === 'function'`
  → `await requestPermission()` (cualquier valor distinto de `'granted'`, o un rechazo, → `'denied'`). Concedido:
  `addEventListener('devicemotion', …)` y `'active'`. Nunca se pide el permiso al cargar la página.
- Cada evento: si `accelerationIncludingGravity` trae `x`, `y`, `z` numéricos → `feed(estado, { t:
  performance.now(), x, y, z })`, con el estado en un `ref` (no un `setState` por muestra). `sessionSteps` se
  actualiza solo cuando cambia el conteo.
- **Vuelco:** los pasos nuevos se acumulan y se entregan con `onSteps(delta)` cada 5 s y al detener con
  `stop()` (por omisión `flush: true`). `stop({ flush: false })` descarta lo pendiente. `stop` quita el listener,
  libera el Wake Lock y vuelve a `'idle'`.
- **Pantalla encendida:** al activar, `navigator.wakeLock?.request('screen')` dentro de `try/catch` (si falla, se
  sigue sin él); se libera al detener y se vuelve a pedir al volver la pestaña a visible mientras esté activo.
- `App.tsx` (`Shell`): `const pedometer = usePedometer(addSteps)` y se pasa a `<Today pedometer={pedometer}/>`: vive
  en `Shell` para seguir contando al cambiar de pestaña de la app. Efecto: si `locked` pasa a `true` →
  `pedometer.stop({ flush: false })` (con el espacio bloqueado no se puede escribir; se pierden a lo más 5 s).
- `AppContext.tsx`: `const dashRef = useRef(dashboard); dashRef.current = dashboard;` y
  `const addSteps = (delta: number) => { if (delta > 0) setSteps(dashRef.current.steps + delta); };` — **la misma
  ruta que el botón manual** (persistencia cifrada en `activity:<fecha>` y `api.saveActivity` en `live`). De paso
  `setSteps` usa `dashRef.current` en vez del `dashboard` del cierre (`:89`).
- `Today.tsx` (tarjeta de caminata, bajo los botones): botón «Activar conteo estimado» ↔ «Detener conteo estimado»
  (sin `aria-pressed`: el nombre ya dice la acción), y un `<p role="status">` con: activo → «Conteo estimado, solo
  con la app abierta» + `<span data-testid="pedometer-session">Estimados en esta sesión: {n} pasos</span>`; denegado
  → «No se concedió el permiso de movimiento. Puedes seguir registrando tus pasos a mano.»; sin soporte → «Este
  dispositivo o navegador no entrega datos de movimiento. Puedes seguir registrando tus pasos a mano.» El texto fijo
  de `:15` pasa a: «El conteo estimado es opcional, impreciso y solo funciona con la app abierta. No reemplaza un
  podómetro ni mide tu ritmo.» El botón manual «500 pasos» se conserva.
- **Privacidad:** la señal del acelerómetro no se guarda ni se envía; solo el número de pasos entra al registro
  cifrado del día. El hook no importa `secureStore`, `api` ni almacenamiento del navegador.
- `public/_headers`: `Permissions-Policy` añade `accelerometer=(self), gyroscope=(self)` (el resto igual).

**Test de aceptación (escribir primero, exacto):** `tests/pasos-cableado.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { existsSync, readFileSync } from 'node:fs';

const read = (path: string) => (existsSync(path) ? readFileSync(path, 'utf8') : '');

describe('cableado del podómetro estimado', () => {
  const hook = read('src/hooks/usePedometer.ts');
  it('usa la lib pura y pide el permiso de iOS solo si existe', () => {
    expect(hook).toContain("from '../lib/pedometer'");
    expect(hook).toContain('feed(');
    expect(hook).toContain('requestPermission');
    expect(hook).toContain("'devicemotion'");
    expect(hook).toContain('accelerationIncludingGravity');
  });
  it('no guarda ni envía la señal del sensor: solo entrega pasos', () => {
    expect(hook).not.toMatch(/secureStore|localStorage|sessionStorage|indexedDB|fetch\(|api\./);
  });
  it('los pasos estimados entran por la misma ruta que setSteps', () => {
    const context = read('src/context/AppContext.tsx');
    expect(context).toMatch(/addSteps\s*=/);
    expect(context).toMatch(/addSteps[^;]*setSteps\(/);
    expect(read('src/components/App.tsx')).toContain('usePedometer(');
  });
  it('Hoy lo ofrece como opción etiquetada como estimación', () => {
    const today = read('src/components/views/Today.tsx');
    expect(today).toContain('Activar conteo estimado');
    expect(today).toContain('Detener conteo estimado');
    expect(today).toContain('Conteo estimado, solo con la app abierta');
    expect(today).toContain('data-testid="pedometer-session"');
    expect(today).not.toContain('no hay conteo automático en navegador');
  });
  it('la política de permisos permite el acelerómetro solo al propio origen', () => {
    expect(read('public/_headers')).toMatch(/Permissions-Policy:[^\n]*accelerometer=\(self\)[^\n]*gyroscope=\(self\)/);
  });
});
```

**Verificación:**
- `bash $S/verificar.sh pasos-e2e 2 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/pasos-cableado.test.ts'`
- `bash $S/verificar.sh pasos-e2e 2 'npx -y node@24 ./node_modules/.bin/vitest run'` → todo verde (incluye `no-plaintext-health`).
- `bash $S/verificar.sh pasos-e2e 2 'npx -y node@24 ./node_modules/.bin/astro check && npx -y node@24 ./node_modules/.bin/tsc --noEmit'` → 0 errores.

**Criterios:** el conteo es opt-in por sesión (no se recuerda entre cargas), siempre etiquetado como estimación, y
nada cambia para quien no lo activa.

## Tarea 3 — Playwright: infraestructura y recorridos del espacio cifrado, las funciones y los pasos

**Archivos:** `package.json` / `package-lock.json` (devDependencies `@playwright/test@^1.65.0` y
`@axe-core/playwright@^4.14.0`; scripts `"test:e2e": "playwright test"` y `"lighthouse": "node scripts/lighthouse.mjs"`),
`playwright.config.ts` (nuevo, exacto), `tsconfig.json` (`include` añade `"e2e/**/*"` y `"playwright.config.ts"`),
`.gitignore` (`test-results/`, `playwright-report/`), `e2e/support/app.ts`, `e2e/cifrado.e2e.ts`,
`e2e/funciones.e2e.ts`, `e2e/pasos.e2e.ts` (nuevos, exactos). Se elimina `scripts/verificar-navegador-cifrado.mjs`
(sus 32 comprobaciones quedan cubiertas por `cifrado.e2e.ts` y `pwa.e2e.ts`; decirlo en el commit).

- Los specs se llaman `*.e2e.ts` para que **Vitest no los recoja** (su patrón es `*.test.*` / `*.spec.*`).
- Navegador: `npx -y node@24 ./node_modules/.bin/playwright install chromium` (una vez).
- Los E2E corren contra el sitio **construido**: antes de `playwright test` siempre `astro build` +
  `node scripts/write-precache.mjs` (el service worker solo se registra en producción, `App.tsx:17`).

`playwright.config.ts`:

```ts
import { defineConfig, devices } from '@playwright/test';

/** E2E contra el sitio YA construido (`astro build` + `scripts/write-precache.mjs`), servido con `astro preview`.
 * Puerto propio (4517) para no chocar con otras sesiones; un solo worker por memoria. */
const PORT = 4517;
export default defineConfig({
  testDir: './e2e',
  testMatch: '**/*.e2e.ts',
  fullyParallel: false,
  workers: 1,
  retries: 0,
  forbidOnly: true,
  timeout: 90_000,
  expect: { timeout: 10_000 },
  reporter: [['list']],
  outputDir: 'test-results',
  use: {
    baseURL: `http://127.0.0.1:${PORT}`,
    locale: 'es-CL',
    timezoneId: 'America/Santiago',
    serviceWorkers: 'allow',
    trace: 'retain-on-failure',
  },
  projects: [{ name: 'chromium', use: { ...devices['Desktop Chrome'] } }],
  webServer: {
    command: `npx -y node@24 ./node_modules/.bin/astro preview --host 127.0.0.1 --port ${PORT}`,
    url: `http://127.0.0.1:${PORT}/`,
    reuseExistingServer: false,
    timeout: 120_000,
  },
});
```

`e2e/support/app.ts`:

```ts
import { expect, type Locator, type Page } from '@playwright/test';

export const PASS = 'clave-e2e-segura-1';
export const NAME = 'Zulema';
export const NOTE = 'NOTA-E2E-SECRETA-7731';
export const DISCLAIMER = 'Entiendo que esta app no reemplaza indicaciones médicas ni sirve para urgencias.';

export const createTitle = (page: Page) => page.getByRole('heading', { name: 'Crea la contraseña de tu espacio.' });
export const lockTitle = (page: Page) => page.getByRole('heading', { name: 'Desbloquea tu espacio.' });
export const todayTitle = (page: Page) => page.getByRole('heading', { name: /Tu día/ });
export const passwordField = (page: Page) => page.getByLabel('Contraseña', { exact: true });
export const lockButton = (page: Page) => page.getByRole('button', { name: 'Bloquear', exact: true });
/** Botón de navegación visible: barra lateral en escritorio, barra inferior en móvil. */
export const navButton = (page: Page, label: 'Hoy' | 'Nutrición' | 'Mente' | 'Mis metas'): Locator =>
  page.locator('nav button:visible', { hasText: label }).first();
export async function goTo(page: Page, label: 'Hoy' | 'Nutrición' | 'Mente' | 'Mis metas'): Promise<void> { await navButton(page, label).click(); }

/** Primera visita: crea la contraseña del espacio cifrado. */
export async function createSpace(page: Page, pass = PASS): Promise<void> {
  await expect(createTitle(page)).toBeVisible();
  await passwordField(page).fill(pass);
  await page.getByLabel('Repetir contraseña').fill(pass);
  await page.getByRole('button', { name: 'Crear contraseña y continuar' }).click();
}

/** Bienvenida de 3 pasos con el mínimo obligatorio (nombre y descargo). */
export async function completeOnboarding(page: Page, name = NAME): Promise<void> {
  await page.getByLabel('Cómo quieres que te llamemos').fill(name);
  await page.getByRole('button', { name: 'Continuar' }).click();
  await expect(page.getByRole('heading', { name: 'La seguridad primero.' })).toBeVisible();
  await page.getByRole('button', { name: 'Continuar' }).click();
  await expect(page.getByRole('heading', { name: 'Metas sin presión.' })).toBeVisible();
  await page.getByLabel(DISCLAIMER).check();
  await page.getByRole('button', { name: 'Entrar a mi espacio' }).click();
  await expect(todayTitle(page)).toBeVisible();
}

/** Abre la app desde cero y la deja en Hoy con el espacio creado. */
export async function openFresh(page: Page): Promise<void> {
  await page.goto('/');
  await createSpace(page);
  await completeOnboarding(page);
}

export async function unlockSpace(page: Page, pass = PASS): Promise<void> {
  await expect(lockTitle(page)).toBeVisible();
  await passwordField(page).fill(pass);
  await page.getByRole('button', { name: 'Desbloquear', exact: true }).click();
  await expect(todayTitle(page)).toBeVisible();
}

/** Guarda el diario del día (deja la vista en Mente) y espera a verlo en el historial. */
export async function saveJournal(page: Page, note = NOTE, mood?: 'Calma' | 'Bien' | 'Cansancio' | 'Ansiedad' | 'Motivación'): Promise<void> {
  await goTo(page, 'Mente');
  if (mood) await page.getByRole('button', { name: mood, exact: true }).click();
  await page.getByLabel('Una nota para ti (opcional)').fill(note);
  await page.getByRole('button', { name: 'Guardar mi estado' }).click();
  await expect(page.locator('.history-item', { hasText: note })).toBeVisible();
}

/** Claves de los registros cifrados. Llamar SOLO después de crear el espacio: abrir la base antes
 * de que la app la cree dejaría una base vacía sin almacenes. */
export async function secureRecordKeys(page: Page): Promise<string[]> {
  return page.evaluate(() => new Promise<string[]>((resolve, reject) => {
    const open = indexedDB.open('calify-secure-v1');
    open.onerror = () => reject(open.error);
    open.onsuccess = () => {
      const db = open.result;
      if (!db.objectStoreNames.contains('records')) { db.close(); resolve([]); return; }
      const req = db.transaction('records').objectStore('records').getAllKeys();
      req.onsuccess = () => { db.close(); resolve(req.result.map(String).sort()); };
      req.onerror = () => { db.close(); reject(req.error); };
    };
  }));
}

/** Todo lo que hay en la base cifrada (metadatos y registros) como texto, con los bytes cifrados
 * decodificados byte a byte: sirve para comprobar que un texto en claro NO está guardado. */
export async function secureStoreDump(page: Page): Promise<string> {
  return page.evaluate(() => new Promise<string>((resolve, reject) => {
    const open = indexedDB.open('calify-secure-v1');
    open.onerror = () => reject(open.error);
    open.onsuccess = () => {
      const db = open.result;
      const tx = db.transaction(['meta', 'records']);
      const meta = tx.objectStore('meta').getAll();
      const records = tx.objectStore('records').getAll();
      tx.onerror = () => { db.close(); reject(tx.error); };
      tx.oncomplete = () => {
        db.close();
        const rows = [...meta.result, ...records.result] as Record<string, unknown>[];
        resolve(rows.map(row => Object.values(row).map(v => v instanceof ArrayBuffer
          ? Array.from(new Uint8Array(v), b => String.fromCharCode(b)).join('')
          : JSON.stringify(v)).join(' ')).join('\n'));
      };
    };
  }));
}

export async function localStorageKeys(page: Page): Promise<string[]> {
  return page.evaluate(() => Object.keys(localStorage).sort());
}

export async function waitForServiceWorker(page: Page): Promise<void> {
  await page.evaluate(async () => { await navigator.serviceWorker.ready; });
  await page.waitForFunction(() => navigator.serviceWorker.controller !== null, null, { timeout: 20_000 });
}

/** Pulsa Tab hasta que `target` reciba el foco: prueba que se llega solo con teclado. */
export async function tabTo(page: Page, target: Locator, max = 80): Promise<void> {
  for (let i = 0; i < max; i++) {
    if (await target.evaluate(el => el === document.activeElement)) return;
    await page.keyboard.press('Tab');
  }
  await expect(target, 'debe alcanzarse con la tecla Tab').toBeFocused();
}

/** Mueve un deslizador (input range) con el teclado hasta `value`; `fill` no sirve en un range. */
export async function setSlider(slider: Locator, value: number): Promise<void> {
  const min = Number(await slider.getAttribute('min') ?? '0');
  await slider.focus();
  await slider.press('Home');
  for (let i = 0; i < value - min; i++) await slider.press('ArrowRight');
  await expect(slider).toHaveValue(String(value));
}

/** El elemento enfocado por teclado muestra un anillo de foco de al menos 2 px. */
export async function expectFocusRing(target: Locator): Promise<void> {
  const ring = await target.evaluate(el => { const s = getComputedStyle(el); return { style: s.outlineStyle, width: Number.parseFloat(s.outlineWidth) }; });
  expect(ring.style, 'foco visible: outline-style').not.toBe('none');
  expect(ring.width, 'foco visible: outline-width').toBeGreaterThanOrEqual(2);
}
```

`e2e/cifrado.e2e.ts`:

```ts
import { readFile } from 'node:fs/promises';
import { test, expect } from '@playwright/test';
import { NAME, NOTE, PASS, goTo, lockButton, lockTitle, localStorageKeys, openFresh, passwordField, saveJournal, secureRecordKeys, secureStoreDump, todayTitle, unlockSpace } from './support/app';

test.describe('espacio cifrado', () => {
  test('crear contraseña → bienvenida → diario → recargar → desbloquear y ver el dato', async ({ page }) => {
    await openFresh(page);
    await saveJournal(page, NOTE, 'Motivación');
    await expect.poll(() => secureRecordKeys(page)).toEqual(expect.arrayContaining(['journal', 'profile']));

    await page.reload();
    await expect(lockTitle(page)).toBeVisible();
    await expect(passwordField(page)).toBeFocused();
    await expect(passwordField(page)).toHaveAttribute('autocomplete', 'current-password');
    await expect(page.getByLabel('Repetir contraseña')).toHaveCount(0);
    await expect(page.getByText(NOTE)).toHaveCount(0);

    await passwordField(page).fill('otra-clave-incorrecta');
    await page.getByRole('button', { name: 'Desbloquear', exact: true }).click();
    await expect(page.getByRole('alert')).toHaveText('Contraseña incorrecta.');
    await expect(lockTitle(page)).toBeVisible();

    await unlockSpace(page, PASS);
    await goTo(page, 'Mente');
    const entry = page.locator('.history-item', { hasText: NOTE });
    await expect(entry).toBeVisible();
    await expect(entry).toContainText('Motivación');
  });

  test('una contraseña corta o que no coincide se explica en texto y no crea el espacio', async ({ page }) => {
    await page.goto('/');
    await passwordField(page).fill('corta');
    await page.getByLabel('Repetir contraseña').fill('corta');
    await page.getByRole('button', { name: 'Crear contraseña y continuar' }).click();
    await expect(page.getByRole('alert')).toHaveText('La contraseña debe tener al menos 10 caracteres.');
    await passwordField(page).fill(PASS);
    await page.getByLabel('Repetir contraseña').fill(`${PASS}-distinta`);
    await page.getByRole('button', { name: 'Crear contraseña y continuar' }).click();
    await expect(page.getByRole('alert')).toHaveText('Las dos contraseñas no coinciden.');
    await expect(page.getByText('Si olvidas esta contraseña no hay forma de recuperar tus datos.')).toBeVisible();
  });

  test('localStorage solo guarda calify:v1:settings y ningún dato de salud queda en claro', async ({ page }) => {
    await openFresh(page);
    await saveJournal(page, NOTE);
    await goTo(page, 'Mis metas');
    await page.getByRole('button', { name: 'Guardar conexión' }).click();
    await expect.poll(() => localStorageKeys(page)).toEqual(['calify:v1:settings']);

    const plain = await page.evaluate(() => JSON.stringify(localStorage) + JSON.stringify(sessionStorage));
    expect(plain).not.toContain(NOTE);
    expect(plain).not.toContain(NAME);
    expect(await page.evaluate(() => Object.keys(sessionStorage))).toEqual([]);

    await expect.poll(() => secureRecordKeys(page)).toEqual(expect.arrayContaining(['journal', 'profile']));
    const dump = await secureStoreDump(page);
    expect(dump.length).toBeGreaterThan(100);
    expect(dump).not.toContain(NOTE);
    expect(dump).not.toContain(NAME);
  });

  test('la copia cifrada no lleva texto en claro y la copia legible exige confirmación', async ({ page }) => {
    await openFresh(page);
    await saveJournal(page, NOTE);
    await goTo(page, 'Mis metas');

    const [encrypted] = await Promise.all([page.waitForEvent('download'), page.getByRole('button', { name: 'Exportar copia cifrada' }).click()]);
    expect(encrypted.suggestedFilename()).toMatch(/^calify-fit-cifrado-\d{4}-\d{2}-\d{2}\.json$/);
    const encryptedText = await readFile(await encrypted.path(), 'utf8');
    const parsed = JSON.parse(encryptedText) as { format: string; kdf: { name: string; hash: string; iterations: number } };
    expect(parsed.format).toBe('calify-fit-encrypted-v1');
    expect(parsed.kdf).toMatchObject({ name: 'PBKDF2', hash: 'SHA-256', iterations: 310000 });
    expect(encryptedText).not.toContain(NOTE);
    expect(encryptedText).not.toContain(NAME);

    const plainButton = page.getByRole('button', { name: 'Exportar sin cifrar' });
    await expect(plainButton).toBeDisabled();
    await page.getByLabel('Entiendo que el archivo queda legible').check();
    const [plain] = await Promise.all([page.waitForEvent('download'), plainButton.click()]);
    expect(plain.suggestedFilename()).toMatch(/^calify-fit-plano-\d{4}-\d{2}-\d{2}\.json$/);
    const plainText = await readFile(await plain.path(), 'utf8');
    expect((JSON.parse(plainText) as { format: string }).format).toBe('calify-fit-local-v1');
    expect(plainText).toContain(NOTE);
  });

  test('el botón Bloquear cierra el espacio y saca los datos de la pantalla', async ({ page }) => {
    await openFresh(page);
    await saveJournal(page, NOTE);
    await lockButton(page).click();
    await expect(lockTitle(page)).toBeVisible();
    await expect(page.getByText(NOTE)).toHaveCount(0);
    await unlockSpace(page);
    await expect(todayTitle(page)).toBeVisible();
  });
});
```

`e2e/funciones.e2e.ts`:

```ts
import { test, expect } from '@playwright/test';
import { NOTE, goTo, lockButton, lockTitle, openFresh, saveJournal, secureStoreDump, setSlider, todayTitle, unlockSpace } from './support/app';

const REMINDER = 'RECORDATORIO-E2E: mi tratamiento sigue activo, hablar con mi equipo antes de decidir.';
/** PNG válido de 1×1 px para el álbum. */
const PNG = Buffer.from('iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNkYPhfDwAChwGA60e6kgAAAABJRU5ErkJggg==', 'base64');

test.describe('funciones de la PWA sobre el espacio cifrado', () => {
  test('Hoy muestra el último ánimo real del diario, también tras recargar', async ({ page }) => {
    await openFresh(page);
    const tile = page.locator('.mini-stat', { hasText: 'ESTADO EMOCIONAL' });
    await expect(tile.locator('strong')).toHaveText('—');
    await saveJournal(page, NOTE, 'Motivación');
    await goTo(page, 'Hoy');
    await expect(tile.locator('strong')).toHaveText('Motivación');
    await expect(tile).toContainText('Hoy');
    await page.reload();
    await unlockSpace(page);
    await expect(tile.locator('strong')).toHaveText('Motivación');
  });

  test('el perfil se edita después de la bienvenida y el recordatorio aparece en el espacio de calma', async ({ page }) => {
    await openFresh(page);
    await goTo(page, 'Mis metas');
    await page.getByRole('button', { name: 'Editar mi perfil' }).click();
    await page.getByLabel('Meta de pasos autorizada').fill('0');
    await page.getByRole('button', { name: 'Guardar perfil' }).click();
    await expect(page.getByText('La meta de pasos debe ser un número entero entre 1 y 50.000.')).toBeVisible();
    await expect(page.getByLabel('Meta de pasos autorizada')).toHaveAttribute('aria-invalid', 'true');

    await page.getByLabel('Meta de pasos autorizada').fill('4000');
    await page.getByLabel('Recordatorio de mi tratamiento actual').fill(REMINDER);
    await page.getByRole('button', { name: 'Guardar perfil' }).click();
    await expect(page.getByRole('status').filter({ hasText: 'Perfil guardado y cifrado en este dispositivo.' })).toBeVisible();

    await goTo(page, 'Hoy');
    await expect(page.locator('.ring-center')).toContainText('4.000');
    await page.getByRole('button', { name: 'Necesito una pausa' }).click();
    const dialog = page.getByRole('dialog');
    await expect(dialog.getByRole('heading', { name: 'Tu recordatorio de tratamiento' })).toBeVisible();
    await expect(dialog).toContainText(REMINDER);
    await page.keyboard.press('Escape');

    expect(await secureStoreDump(page)).not.toContain('RECORDATORIO-E2E');
    await page.reload();
    await unlockSpace(page);
    await goTo(page, 'Mis metas');
    await page.getByRole('button', { name: 'Editar mi perfil' }).click();
    await expect(page.getByLabel('Recordatorio de mi tratamiento actual')).toHaveValue(REMINDER);
    await expect(page.getByLabel('Meta de pasos autorizada')).toHaveValue('4000');
  });

  test('sin recordatorio escrito el espacio de calma no muestra el bloque', async ({ page }) => {
    await openFresh(page);
    await page.getByRole('button', { name: 'Necesito una pausa' }).click();
    await expect(page.getByRole('dialog')).toBeVisible();
    await expect(page.getByRole('heading', { name: 'Tu recordatorio de tratamiento' })).toHaveCount(0);
  });

  test('cada pausa queda en el historial con su conteo semanal', async ({ page }) => {
    await openFresh(page);
    for (let i = 0; i < 2; i++) {
      await page.getByRole('button', { name: 'Necesito una pausa' }).click();
      await expect(page.getByRole('dialog')).toBeVisible();
      await page.keyboard.press('Escape');
      await expect(page.getByRole('dialog')).toHaveCount(0);
    }
    await goTo(page, 'Mente');
    const history = page.getByRole('region', { name: 'Momentos de pausa' });
    await expect(history.getByTestId('panic-week-count')).toHaveText('2');
    await expect(history.getByRole('listitem')).toHaveCount(2);
    await lockButton(page).click();
    await expect(lockTitle(page)).toBeVisible();
    await unlockSpace(page);
    await goTo(page, 'Mente');
    await expect(page.getByRole('region', { name: 'Momentos de pausa' }).getByTestId('panic-week-count')).toHaveText('2');
  });

  test('con tres días de diario Mente cruza estrés y sueño con antojos y energía, con tabla alternativa', async ({ page }) => {
    await page.clock.install({ time: new Date('2026-11-09T10:00:00') });
    await openFresh(page);
    await goTo(page, 'Mente');
    await expect(page.getByText('Las gráficas aparecen cuando tengas al menos 3 registros.')).toBeVisible();
    const days = [['2026-11-09', 2, 1], ['2026-11-10', 4, 5], ['2026-11-11', 3, 2]] as const;
    for (const [day, energy, cravings] of days) {
      await page.clock.setSystemTime(new Date(`${day}T10:00:00`));
      await page.locator('body').dispatchEvent('pointerdown');
      await setSlider(page.getByLabel('Nivel de energía'), energy);
      await setSlider(page.getByLabel('Intensidad de antojos'), cravings);
      await page.getByLabel('Una nota para ti (opcional)').fill(`dia ${day}`);
      await page.getByRole('button', { name: 'Guardar mi estado' }).click();
      await expect(page.locator('.history-item', { hasText: `dia ${day}` })).toBeVisible();
    }
    const charts = page.getByRole('region', { name: 'Tus patrones' });
    await expect(charts.getByRole('img', { name: /Evolución de estrés, sueño, energía y antojos/ })).toBeVisible();
    await charts.getByText('Ver los datos en tabla').first().click();
    const table = charts.getByRole('table', { name: /Registros del diario/ });
    await expect(table.getByRole('row')).toHaveCount(4); // encabezado + 3 días
    await expect(table.getByRole('row').nth(2)).toContainText('4'); // energía del 10-nov
    await expect(charts).toContainText('una coincidencia no demuestra causa');
  });

  test('la proyección muestra el efecto de las caminatas registradas y su supuesto', async ({ page }) => {
    await openFresh(page);
    await goTo(page, 'Mis metas');
    await page.getByRole('button', { name: 'Editar mi perfil' }).click();
    await page.getByLabel('Peso actual (kg)').fill('80');
    await page.getByLabel('Meta de peso indicada por profesional (kg)').fill('75');
    await page.getByLabel('Déficit autorizado (kcal/día)').fill('250');
    await page.getByRole('button', { name: 'Guardar perfil' }).click();
    const projection = page.getByRole('region', { name: 'Proyección ilustrativa' });
    await expect(projection.getByTestId('weeks-deficit')).toHaveText('22'); // ⌈5 × 7700 / (250 × 7)⌉
    await expect(projection.getByTestId('weeks-walks')).toHaveText('22');   // sin caminatas registradas

    await goTo(page, 'Hoy');
    for (let i = 0; i < 14; i++) await page.getByRole('button', { name: 'Registrar 10 min' }).click(); // 140 min hoy → 10 min/día en 14 días
    await goTo(page, 'Mis metas');
    // 10 min × 2,52 kcal = 25 kcal/día → ⌈38500 / (275 × 7)⌉ = 20
    await expect(page.getByRole('region', { name: 'Proyección ilustrativa' }).getByTestId('weeks-walks')).toHaveText('20');
    await expect(page.getByRole('region', { name: 'Proyección ilustrativa' })).toContainText('2,52 kcal por minuto');
    await expect(page.getByRole('region', { name: 'Proyección ilustrativa' })).toContainText('No es una indicación para caminar más');
  });

  test('el álbum ofrece una secuencia time-lapse con controles y respeta reduced-motion', async ({ page }) => {
    await page.emulateMedia({ reducedMotion: 'reduce' });
    await openFresh(page);
    await goTo(page, 'Nutrición');
    await page.getByPlaceholder('Contraseña del álbum').fill('album-e2e-clave-1');
    await page.getByRole('button', { name: 'Desbloquear' }).click();
    for (const label of ['Primera', 'Segunda', 'Tercera']) {
      await page.locator('.file-drop input[type="file"]').setInputFiles({ name: `${label}.png`, mimeType: 'image/png', buffer: PNG });
      await page.getByLabel('Etiqueta de la foto').fill(label);
      await page.getByRole('button', { name: 'Cifrar y guardar' }).click();
      await expect(page.locator('.photo-tile', { hasText: label })).toBeVisible();
    }
    const lapse = page.getByRole('group', { name: 'Secuencia de fotos' });
    const status = lapse.getByTestId('timelapse-status');
    await expect(status).toContainText('Foto 1 de 3');
    await expect(lapse.getByRole('button', { name: 'Anterior' })).toBeDisabled();
    await lapse.getByRole('button', { name: 'Siguiente' }).click();
    await expect(status).toContainText('Foto 2 de 3');
    await expect(status).toContainText('Segunda');
    await setSlider(lapse.getByLabel('Posición en la secuencia'), 2);
    await expect(status).toContainText('Foto 3 de 3');
    await expect(lapse.getByRole('button', { name: 'Siguiente' })).toBeDisabled();
    await setSlider(lapse.getByLabel('Posición en la secuencia'), 0);

    // reduced-motion: nada se mueve solo; al reproducir, cada foto dura al menos 3 s
    await page.waitForTimeout(1200);
    await expect(status).toContainText('Foto 1 de 3');
    await lapse.getByLabel('Velocidad').selectOption('fast');
    await lapse.getByRole('button', { name: 'Reproducir secuencia' }).click();
    await expect(lapse.getByRole('button', { name: 'Pausar secuencia' })).toBeVisible();
    await page.waitForTimeout(1500);
    await expect(status).toContainText('Foto 1 de 3');
    await expect(status).toContainText('Foto 2 de 3', { timeout: 4000 });
    await lapse.getByRole('button', { name: 'Pausar secuencia' }).click();
    await expect(lapse.getByRole('button', { name: 'Reproducir secuencia' })).toBeVisible();
    await expect(todayTitle(page)).toHaveCount(0);
  });
});
```

`e2e/pasos.e2e.ts`:

```ts
import { test, expect, type Page } from '@playwright/test';
import { lockButton, openFresh, secureRecordKeys, todayTitle, unlockSpace } from './support/app';

type Permission = 'granted' | 'denied';
/** Simula iOS: DeviceMotionEvent.requestPermission existe y responde lo indicado. Cuenta las llamadas. */
async function stubMotionPermission(page: Page, answer: Permission): Promise<void> {
  await page.addInitScript(value => {
    const w = window as unknown as { __motionPermissionCalls: number };
    w.__motionPermissionCalls = 0;
    (DeviceMotionEvent as unknown as { requestPermission: () => Promise<string> }).requestPermission = () => { w.__motionPermissionCalls += 1; return Promise.resolve(value); };
  }, answer);
}
const permissionCalls = (page: Page) => page.evaluate(() => (window as unknown as { __motionPermissionCalls: number }).__motionPermissionCalls);

/** Emite una caminata sintética en tiempo real: gravedad + oscilación de 1,8 pasos por segundo. */
async function emitWalk(page: Page, ms: number): Promise<void> {
  await page.evaluate(duration => new Promise<void>(resolve => {
    const start = performance.now();
    const timer = window.setInterval(() => {
      const t = performance.now() - start;
      if (t >= duration) { window.clearInterval(timer); resolve(); return; }
      const z = 9.81 + 3 * Math.sin(2 * Math.PI * 1.8 * (t / 1000));
      window.dispatchEvent(new DeviceMotionEvent('devicemotion', { accelerationIncludingGravity: { x: 0, y: 0, z }, interval: 20 }));
    }, 20);
  }), ms);
}
const ringSteps = async (page: Page) => Number((await page.locator('.ring-center strong').textContent() ?? '').replace(/\D/g, ''));
const sessionSteps = async (page: Page) => Number((await page.getByTestId('pedometer-session').textContent() ?? '').replace(/\D/g, ''));

test.describe('podómetro estimado (opt-in)', () => {
  test('sin activarlo no cuenta; activado estima, lo etiqueta y suma a los pasos del día', async ({ page }) => {
    await stubMotionPermission(page, 'granted');
    await openFresh(page);
    await expect(page.getByText('El conteo estimado es opcional, impreciso y solo funciona con la app abierta.')).toBeVisible();

    await emitWalk(page, 3000);
    expect(await ringSteps(page)).toBe(0);
    expect(await permissionCalls(page), 'el permiso no se pide sin un gesto').toBe(0);

    await page.getByRole('button', { name: 'Activar conteo estimado' }).click();
    await expect(page.getByText('Conteo estimado, solo con la app abierta')).toBeVisible();
    expect(await permissionCalls(page)).toBe(1);

    await emitWalk(page, 8000); // ~14 ciclos
    await expect.poll(() => sessionSteps(page), { timeout: 15_000 }).toBeGreaterThanOrEqual(8);

    await page.getByRole('button', { name: 'Detener conteo estimado' }).click();
    await expect(page.getByRole('button', { name: 'Activar conteo estimado' })).toBeVisible();
    await expect.poll(() => ringSteps(page)).toBeGreaterThanOrEqual(8);
    const counted = await ringSteps(page);
    expect(counted).toBeLessThanOrEqual(16);

    await emitWalk(page, 3000); // detenido: ya no suma
    expect(await ringSteps(page)).toBe(counted);

    // los pasos estimados quedan en el registro cifrado del día y sobreviven al bloqueo
    await expect.poll(async () => (await secureRecordKeys(page)).some(key => key.startsWith('activity:'))).toBe(true);
    await lockButton(page).click();
    await unlockSpace(page);
    await expect(todayTitle(page)).toBeVisible();
    await expect.poll(() => ringSteps(page)).toBe(counted);
    expect(await page.evaluate(() => Object.keys(localStorage).filter(key => key !== 'calify:v1:settings'))).toEqual([]);
  });

  test('si el permiso se niega lo dice en texto y el registro manual sigue funcionando', async ({ page }) => {
    await stubMotionPermission(page, 'denied');
    await openFresh(page);
    await page.getByRole('button', { name: 'Activar conteo estimado' }).click();
    await expect(page.getByRole('status').filter({ hasText: 'No se concedió el permiso de movimiento.' })).toBeVisible();
    await expect(page.getByRole('button', { name: 'Activar conteo estimado' })).toBeVisible();
    await emitWalk(page, 3000);
    expect(await ringSteps(page)).toBe(0);
    await page.getByRole('button', { name: '500 pasos' }).click();
    await expect.poll(() => ringSteps(page)).toBe(500);
  });
});
```

**Verificación:**
- `bash $S/verificar.sh pasos-e2e 3 'npx -y node@24 ./node_modules/.bin/astro build && node scripts/write-precache.mjs && npx -y node@24 ./node_modules/.bin/playwright test e2e/cifrado.e2e.ts e2e/funciones.e2e.ts e2e/pasos.e2e.ts'` → 5 + 7 + 2 tests pasan, 1 worker.
- `bash $S/verificar.sh pasos-e2e 3 'npx -y node@24 ./node_modules/.bin/vitest run'` → mismo número de tests que antes (Vitest no recoge `e2e/`).
- `bash $S/verificar.sh pasos-e2e 3 'npx -y node@24 ./node_modules/.bin/astro check && npx -y node@24 ./node_modules/.bin/tsc --noEmit'` → 0 errores.

**Criterios:** los tres archivos en verde sin tocar las aserciones; si `funciones.e2e.ts` destapa un fallo real de
`funciones-pwa`, se corrige en la app y se anota.

## Tarea 4 — PWA: manifest, service worker, sin conexión, autobloqueo y cero terceros

**Archivos:** `e2e/pwa.e2e.ts` (nuevo, exacto), `src/styles/global.css`, `package.json` / `package-lock.json`,
`public/_headers`, y solo si un test lo exige `public/sw.js` o `public/manifest.webmanifest`.

- **Fuentes autoalojadas** (el test «no contacta a ningún tercero» está rojo hoy): quitar el `@import` de Google
  Fonts de `global.css:1`; instalar `@fontsource-variable/inter` y `@fontsource-variable/jetbrains-mono` (licencia
  OFL; comprobar con `npm view` nombre y versión vigentes, y en `node_modules` el nombre exacto de la familia que
  declaran, p. ej. `'Inter Variable'`) e importarlas desde `src/layouts/AppLayout.astro`; ajustar las familias en
  `global.css:3` (`:root` y `--mono`) dejando `system-ui` / `monospace` de respaldo. Vite las emite a `dist/_astro`:
  el patrón de `scripts/write-precache.mjs` ya incluye `woff2`, así que quedan precargadas para el modo sin conexión.
- `public/_headers`: la CSP queda sin terceros: `style-src 'self' 'unsafe-inline'; font-src 'self'` (se eliminan
  `https://fonts.googleapis.com` y `https://fonts.gstatic.com`).
- No se cambia la estrategia del service worker si los tests pasan (hoy pasan).

`e2e/pwa.e2e.ts`:

```ts
import { test, expect } from '@playwright/test';
import { NOTE, goTo, lockButton, lockTitle, openFresh, saveJournal, secureRecordKeys, todayTitle, unlockSpace, waitForServiceWorker } from './support/app';

test.describe('PWA instalable y sin conexión', () => {
  test('el manifest es válido y sus íconos existen', async ({ page, request }) => {
    await page.goto('/');
    const href = await page.locator('link[rel="manifest"]').getAttribute('href');
    expect(href).toBeTruthy();
    const manifestUrl = new URL(href ?? '', page.url()).href;
    const response = await request.get(manifestUrl);
    expect(response.ok()).toBe(true);
    const manifest = await response.json() as { name: string; short_name: string; display: string; lang: string; start_url: string; scope: string; theme_color: string; icons: { src: string; sizes: string; type: string }[] };
    expect(manifest).toMatchObject({ short_name: 'Calify Fit', display: 'standalone', lang: 'es-CL', start_url: './', scope: './' });
    expect(manifest.name.length).toBeGreaterThan(0);
    expect(manifest.theme_color).toMatch(/^#[0-9a-fA-F]{6}$/);
    expect(manifest.icons.map(icon => icon.sizes).sort()).toEqual(['192x192', '512x512']);
    for (const icon of manifest.icons) {
      const res = await request.get(new URL(icon.src, manifestUrl).href);
      expect(res.ok(), `ícono ${icon.src}`).toBe(true);
      expect(res.headers()['content-type']).toContain('image/png');
    }
  });

  test('el service worker queda registrado, controla la página y precarga la app y los audios', async ({ page }) => {
    await page.goto('/');
    await waitForServiceWorker(page);
    const sw = await page.evaluate(async () => {
      const registration = await navigator.serviceWorker.getRegistration();
      const names = await caches.keys();
      const paths: string[] = [];
      for (const name of names) for (const req of await (await caches.open(name)).keys()) paths.push(new URL(req.url).pathname);
      return { script: registration?.active?.scriptURL ?? '', scope: registration?.scope ?? '', names, paths };
    });
    expect(new URL(sw.script).pathname).toBe('/sw.js');
    expect(new URL(sw.scope).pathname).toBe('/');
    expect(sw.names.length).toBe(1);
    expect(sw.paths).toEqual(expect.arrayContaining(['/', '/index.html', '/manifest.webmanifest', '/icons/icon-192.png', '/audio/zen-bowl.wav', '/audio/binaural.wav', '/audio/meditacion.wav']));
    expect(sw.paths.some(p => /^\/_astro\/.+\.js$/.test(p)), 'JS de la app en el precaché').toBe(true);
    expect(sw.paths.some(p => /^\/_astro\/.+\.css$/.test(p)), 'CSS de la app en el precaché').toBe(true);
    expect(sw.paths.filter(p => p.includes('/api/'))).toEqual([]);
  });

  test('sin conexión, tras la primera carga, la app abre, desbloquea y muestra el dato', async ({ page, context }) => {
    await openFresh(page);
    await saveJournal(page, NOTE);
    await expect.poll(() => secureRecordKeys(page)).toContain('journal');
    await waitForServiceWorker(page);

    await context.setOffline(true);
    try {
      await page.reload();
      await unlockSpace(page);
      for (const tab of ['Nutrición', 'Mis metas', 'Mente'] as const) await goTo(page, tab);
      await expect(page.locator('.history-item', { hasText: NOTE })).toBeVisible();
      const audio = await page.evaluate(async () => { const res = await fetch('audio/zen-bowl.wav'); return { status: res.status, bytes: (await res.arrayBuffer()).byteLength }; });
      expect(audio.status).toBe(200);
      expect(audio.bytes).toBeGreaterThan(1000);
    } finally {
      await context.setOffline(false);
    }
  });

  test('la app no contacta a ningún tercero (ni fuentes ni analítica)', async ({ page, baseURL }) => {
    const own = new URL(baseURL ?? '').origin;
    const external = new Set<string>();
    page.on('request', request => {
      const url = new URL(request.url());
      if (url.protocol !== 'data:' && url.protocol !== 'blob:' && url.origin !== own) external.add(url.origin);
    });
    await openFresh(page);
    for (const tab of ['Nutrición', 'Mente', 'Mis metas', 'Hoy'] as const) await goTo(page, tab);
    await page.getByRole('button', { name: 'Necesito una pausa' }).click();
    await expect(page.getByRole('dialog')).toBeVisible();
    await page.keyboard.press('Escape');
    await page.waitForLoadState('networkidle');
    expect([...external]).toEqual([]);
  });
});

test.describe('autobloqueo', () => {
  test('se bloquea a los 10 minutos sin actividad (reloj simulado) y vuelve con la contraseña', async ({ page }) => {
    await page.clock.install({ time: new Date('2026-11-11T10:00:00') });
    await openFresh(page);
    await saveJournal(page, NOTE);

    await page.clock.fastForward('09:00');
    await expect(lockButton(page)).toBeVisible();
    await expect(page.locator('.history-item', { hasText: NOTE })).toBeVisible();

    await page.clock.fastForward('01:30');
    await expect(lockTitle(page)).toBeVisible();
    await expect(page.getByText(NOTE)).toHaveCount(0);

    await unlockSpace(page);
    await goTo(page, 'Mente');
    await expect(page.locator('.history-item', { hasText: NOTE })).toBeVisible();
  });

  test('la actividad reinicia el contador de inactividad', async ({ page }) => {
    await page.clock.install({ time: new Date('2026-11-11T10:00:00') });
    await openFresh(page);
    await page.clock.fastForward('09:00');
    await goTo(page, 'Mente');
    await page.clock.fastForward('09:00');
    await expect(lockButton(page)).toBeVisible();
    await expect(todayTitle(page)).toHaveCount(0);
    await page.clock.fastForward('01:30');
    await expect(lockTitle(page)).toBeVisible();
  });
});
```

**Verificación:**
- `bash $S/verificar.sh pasos-e2e 4 --rojo 'npx -y node@24 ./node_modules/.bin/astro build && node scripts/write-precache.mjs && npx -y node@24 ./node_modules/.bin/playwright test e2e/pwa.e2e.ts -g "no contacta"'` (antes de autoalojar las fuentes)
- `bash $S/verificar.sh pasos-e2e 4 'npx -y node@24 ./node_modules/.bin/astro build && node scripts/write-precache.mjs && npx -y node@24 ./node_modules/.bin/playwright test e2e/pwa.e2e.ts'` → 6 tests pasan.
- `bash $S/verificar.sh pasos-e2e 4 'grep -rn "fonts.googleapis\|fonts.gstatic" src public dist; test $? -eq 1'` → sin coincidencias.

**Criterios:** la app abre, desbloquea y reproduce audio sin red; ninguna petición sale del propio origen;
`docs/FUNCIONALIDADES.md` §3.9 pasa a «✅ probado en Chromium».

## Tarea 5 — Accesibilidad: teclado y axe en todas las vistas, claro y oscuro, escritorio y móvil

**Archivos:** `e2e/accesibilidad.e2e.ts` (nuevo, exacto), `src/styles/global.css`, `src/components/App.tsx`,
`src/layouts/AppLayout.astro`, y los componentes donde axe encuentre algo.

Correcciones mínimas ya diagnosticadas (después, lo que el spec destape):
- Contraste ≥4.5:1 sobre su fondo real: `.brand small` y `.side-section-label` (p. ej. `#8b98ac`, que da ~6.5:1
  sobre `#0e1017`; comprobar), `.breadcrumb > span`, y `.btn-panic` (oscurecer el fondo hasta que el texto blanco
  llegue a 4.5:1, p. ej. `#c8323b`; comprobar, y mantener 3:1 del botón contra el panel).
- `.brand` (`App.tsx:35`): el nombre accesible debe contener el texto visible: quitar el `aria-label` o dejarlo en
  «CALIFY & FIT, ir a Hoy».
- Reflow a 320 px en Nutrición: encontrar el elemento que desborda (candidatos: `.vault-unlock`, `.photo-strip`,
  `.plan-editbar`) y permitirle envolver o encoger (`min-width:0`, `flex-wrap`), sin `overflow-x:hidden` en `body`.
- `AppLayout.astro`: `<meta name="color-scheme" content="dark">`; `global.css` `:root{color-scheme:dark}`.
- Las vistas nuevas de `funciones-pwa` (editor de perfil, gráficas, tablas, time-lapse, momentos de pausa) y el
  bloque del podómetro pasan por el mismo recorrido.
- Objetivo táctil: lo que axe marque en `target-size` (24×24) se corrige; además los botones nuevos de este plan
  miden 44×44 como mínimo.

`e2e/accesibilidad.e2e.ts`:

```ts
import AxeBuilder from '@axe-core/playwright';
import { test, expect, type Page } from '@playwright/test';
import { DISCLAIMER, NAME, NOTE, PASS, createSpace, createTitle, expectFocusRing, goTo, lockButton, lockTitle, navButton, passwordField, tabTo, todayTitle } from './support/app';

const WCAG = ['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa', 'wcag22aa'];

/** Violaciones serias o críticas de axe en la vista actual, listas para leer en el informe. */
async function seriousViolations(page: Page, view: string): Promise<string[]> {
  const { violations } = await new AxeBuilder({ page }).withTags(WCAG).analyze();
  return violations
    .filter(v => v.impact === 'serious' || v.impact === 'critical')
    .map(v => `${view}: ${v.id} [${v.impact}] ×${v.nodes.length} → ${v.nodes.slice(0, 4).map(n => String(n.target)).join(' | ')}`);
}
/** Reflow (WCAG 1.4.10): la vista no debe desbordar en horizontal. */
async function overflow(page: Page, view: string): Promise<string[]> {
  const [scroll, inner] = await page.evaluate(() => [document.documentElement.scrollWidth, window.innerWidth] as const);
  return scroll > inner + 1 ? [`${view}: desborde horizontal ${scroll}px > ${inner}px`] : [];
}

/** Recorre todas las vistas y devuelve los hallazgos. Deja tres días de diario (reloj simulado)
 * para que las gráficas de Mente y su tabla alternativa existan al analizarlas. */
async function walkViews(page: Page): Promise<string[]> {
  const found: string[] = [];
  const check = async (view: string) => { found.push(...await seriousViolations(page, view), ...await overflow(page, view)); };

  await page.clock.install({ time: new Date('2026-11-09T10:00:00') });
  await page.goto('/');
  await expect(createTitle(page)).toBeVisible();
  await check('bloqueo/crear');
  await createSpace(page);

  await page.getByLabel('Cómo quieres que te llamemos').fill(NAME);
  await check('bienvenida/1');
  await page.getByRole('button', { name: 'Continuar' }).click();
  await expect(page.getByRole('heading', { name: 'La seguridad primero.' })).toBeVisible();
  await check('bienvenida/2');
  await page.getByRole('button', { name: 'Continuar' }).click();
  await expect(page.getByRole('heading', { name: 'Metas sin presión.' })).toBeVisible();
  await check('bienvenida/3');
  await page.getByLabel(DISCLAIMER).check();
  await page.getByRole('button', { name: 'Entrar a mi espacio' }).click();
  await expect(todayTitle(page)).toBeVisible();
  await check('hoy');

  await page.getByRole('button', { name: 'Nuevo registro' }).click();
  await check('hoy/registro de comida');

  await page.getByRole('button', { name: 'Necesito una pausa' }).click();
  await expect(page.getByRole('dialog')).toBeVisible();
  await check('espacio de calma');
  await page.keyboard.press('Escape');
  await expect(page.getByRole('dialog')).toHaveCount(0);

  await goTo(page, 'Nutrición');
  await expect(page.getByRole('heading', { name: /Nutrición/ })).toBeVisible();
  await page.getByRole('button', { name: 'Editar mi pauta' }).click();
  await check('nutrición');

  await goTo(page, 'Mente');
  for (const [i, day] of ['2026-11-09', '2026-11-10', '2026-11-11'].entries()) {
    await page.clock.setSystemTime(new Date(`${day}T10:00:00`));
    await page.locator('body').dispatchEvent('pointerdown'); // actividad: evita el autobloqueo tras el salto de fecha
    await page.getByLabel('Una nota para ti (opcional)').fill(`${NOTE} ${i}`);
    await page.getByRole('button', { name: 'Guardar mi estado' }).click();
    await expect(page.locator('.history-item', { hasText: `${NOTE} ${i}` })).toBeVisible();
  }
  await page.getByText('Ver los datos en tabla').first().click();
  await expect(page.getByRole('table').first()).toBeVisible();
  await check('mente (diario, gráficas y tabla)');

  await goTo(page, 'Mis metas');
  await expect(page.getByRole('heading', { name: /Tu progreso/ })).toBeVisible();
  await page.getByRole('button', { name: 'Editar mi perfil' }).click();
  await expect(page.getByLabel('Recordatorio de mi tratamiento actual')).toBeVisible();
  await check('mis metas (perfil en edición)');

  await lockButton(page).click();
  await expect(lockTitle(page)).toBeVisible();
  await check('bloqueo/desbloquear');
  return found;
}

const viewports = [
  { name: 'escritorio 1280×800', size: { width: 1280, height: 800 } },
  { name: 'móvil 390×844', size: { width: 390, height: 844 } },
  { name: 'móvil angosto 320×640', size: { width: 320, height: 640 } },
] as const;

for (const colorScheme of ['dark', 'light'] as const) {
  for (const viewport of viewports) {
    test.describe(`axe · ${colorScheme === 'dark' ? 'oscuro' : 'claro'} · ${viewport.name}`, () => {
      test.use({ colorScheme, viewport: viewport.size, reducedMotion: 'reduce' });
      test('ninguna vista tiene violaciones serias ni desborde horizontal', async ({ page }) => {
        test.setTimeout(180_000);
        const found = await walkViews(page);
        expect(found, found.join('\n')).toEqual([]);
      });
    });
  }
}

test.describe('recorrido solo con teclado', () => {
  test('crear el espacio, completar la bienvenida, guardar el diario y usar el espacio de calma', async ({ page }) => {
    await page.goto('/');
    await expect(createTitle(page)).toBeVisible();
    await expect(passwordField(page)).toBeFocused();
    await page.keyboard.type(PASS);
    await page.keyboard.press('Tab');
    await expect(page.getByLabel('Repetir contraseña')).toBeFocused();
    await page.keyboard.type(PASS);
    await page.keyboard.press('Enter');

    const name = page.getByLabel('Cómo quieres que te llamemos');
    await expect(name).toBeVisible();
    await tabTo(page, name);
    await expectFocusRing(name);
    await page.keyboard.type(NAME);
    const next = page.getByRole('button', { name: 'Continuar' });
    await tabTo(page, next);
    await expectFocusRing(next);
    await page.keyboard.press('Enter');
    await expect(page.getByRole('heading', { name: 'La seguridad primero.' })).toBeVisible();
    await tabTo(page, next);
    await page.keyboard.press('Enter');
    await expect(page.getByRole('heading', { name: 'Metas sin presión.' })).toBeVisible();
    const disclaimer = page.getByLabel(DISCLAIMER);
    await tabTo(page, disclaimer);
    await expectFocusRing(disclaimer);
    await page.keyboard.press('Space');
    await expect(disclaimer).toBeChecked();
    await tabTo(page, page.getByRole('button', { name: 'Entrar a mi espacio' }));
    await page.keyboard.press('Enter');
    await expect(todayTitle(page)).toBeVisible();

    const mind = navButton(page, 'Mente');
    await tabTo(page, mind);
    await expectFocusRing(mind);
    await page.keyboard.press('Enter');
    const stress = page.getByLabel('Nivel de estrés');
    await tabTo(page, stress);
    await expectFocusRing(stress);
    await page.keyboard.press('ArrowRight');
    await expect(page.locator('.slider-field', { has: stress }).locator('strong')).toHaveText('4 / 5');
    const mood = page.getByRole('button', { name: 'Motivación', exact: true });
    await tabTo(page, mood);
    await page.keyboard.press('Enter');
    await expect(mood).toHaveAttribute('aria-pressed', 'true');
    await expect(page.getByRole('button', { name: 'Calma', exact: true })).toHaveAttribute('aria-pressed', 'false');
    const note = page.getByLabel('Una nota para ti (opcional)');
    await tabTo(page, note);
    await page.keyboard.type(NOTE);
    await tabTo(page, page.getByRole('button', { name: 'Guardar mi estado' }));
    await page.keyboard.press('Enter');
    const entry = page.locator('.history-item', { hasText: NOTE });
    await expect(entry).toBeVisible();
    await expect(entry).toContainText('Motivación');
    await expect(entry).toContainText('Estrés 4/5');

    await tabTo(page, navButton(page, 'Hoy'));
    await page.keyboard.press('Enter');
    const pause = page.getByRole('button', { name: 'Necesito una pausa' });
    await tabTo(page, pause);
    await page.keyboard.press('Enter');
    const dialog = page.getByRole('dialog');
    await expect(dialog).toBeVisible();
    const focusInside = () => dialog.evaluate(el => el.contains(document.activeElement));
    await expect.poll(focusInside, { message: 'al abrir, el foco entra al espacio de calma' }).toBe(true);
    for (let i = 0; i < 12; i++) {
      await page.keyboard.press(i % 3 === 2 ? 'Shift+Tab' : 'Tab');
      expect(await focusInside(), `el foco sigue dentro del diálogo tras ${i + 1} pulsaciones`).toBe(true);
    }
    await page.keyboard.press('Escape');
    await expect(dialog).toHaveCount(0);
    await expect(pause, 'al cerrar, el foco vuelve al botón que abrió el diálogo').toBeFocused();

    const lock = lockButton(page);
    await tabTo(page, lock);
    await page.keyboard.press('Enter');
    await expect(lockTitle(page)).toBeVisible();
    await expect(passwordField(page)).toBeFocused();
    await page.keyboard.type(PASS);
    await page.keyboard.press('Enter');
    await expect(todayTitle(page)).toBeVisible();
  });
});
```

**Verificación:**
- `bash $S/verificar.sh pasos-e2e 5 --rojo 'npx -y node@24 ./node_modules/.bin/astro build && node scripts/write-precache.mjs && npx -y node@24 ./node_modules/.bin/playwright test e2e/accesibilidad.e2e.ts -g "axe"'` (antes de corregir)
- `bash $S/verificar.sh pasos-e2e 5 'npx -y node@24 ./node_modules/.bin/astro build && node scripts/write-precache.mjs && npx -y node@24 ./node_modules/.bin/playwright test e2e/accesibilidad.e2e.ts'` → 7 tests pasan (6 combinaciones de axe + teclado).
- Capturas de Hoy, Mente y Mis metas en 1280 y 390 px tras los cambios de color, guardadas en `test-results/` y
  mencionadas en `verificacion.txt` (revisión visual: los ajustes de contraste no deben romper la jerarquía).

**Criterios:** cero violaciones serias o críticas de axe (WCAG 2.0/2.1/2.2 A y AA) en las 11 paradas del recorrido,
en los 6 escenarios; sin desborde horizontal a 320 px; recorrido completo solo con teclado, con foco visible, foco
atrapado en el diálogo y devuelto al cerrarlo.

## Tarea 6 — Lighthouse medido con compuerta (Performance ≥ 90, Accessibility 100) y cierre

**Archivos:** `package.json` / `package-lock.json` (devDependency `lighthouse@^13.6.0`, requiere Node ≥ 22.19: se
corre con Node 24), `scripts/lighthouse-gate.mjs` (nuevo), `scripts/lighthouse.mjs` (nuevo),
`tests/lighthouse-gate.test.ts` (nuevo, exacto), `docs/lighthouse/lighthouse-movil.json` y
`docs/lighthouse/lighthouse-escritorio.json` (los genera el script), `src/components/App.tsx`,
`docs/FUNCIONALIDADES.md`.

**`scripts/lighthouse-gate.mjs`** (puro, sin dependencias; implementación de referencia verificada contra el test):

```js
// @ts-check
/** Umbrales de la compuerta de Lighthouse (puntajes 0-100). */
export const THRESHOLDS = Object.freeze({ performance: 90, accessibility: 100 });
const pct = v => (typeof v === 'number' && Number.isFinite(v) ? Math.round(v * 100) : null);
const num = (lhr, id) => { const v = lhr?.audits?.[id]?.numericValue; return typeof v === 'number' && Number.isFinite(v) ? Math.round(v * 1000) / 1000 : null; };
/** Reduce un informe de Lighthouse (lhr) a lo que se guarda en docs/: sin capturas ni detalles. */
export function summarize(lhr) {
  const scores = {};
  for (const [id, cat] of Object.entries(lhr?.categories ?? {})) scores[id] = pct(cat?.score);
  const failedAudits = Object.values(lhr?.audits ?? {})
    .filter(a => typeof a?.score === 'number' && a.score < 1 && !['informative', 'manual', 'notApplicable'].includes(a.scoreDisplayMode))
    .map(a => ({ id: a.id, title: a.title, score: a.score }))
    .sort((a, b) => a.id.localeCompare(b.id));
  return {
    url: lhr?.finalDisplayedUrl ?? lhr?.requestedUrl ?? null,
    fetchTime: lhr?.fetchTime ?? null,
    lighthouseVersion: lhr?.lighthouseVersion ?? null,
    formFactor: lhr?.configSettings?.formFactor ?? null,
    scores,
    metrics: { lcpMs: num(lhr, 'largest-contentful-paint'), fcpMs: num(lhr, 'first-contentful-paint'), tbtMs: num(lhr, 'total-blocking-time'), cls: num(lhr, 'cumulative-layout-shift'), speedIndexMs: num(lhr, 'speed-index') },
    failedAudits,
  };
}
/** De varias corridas, la de rendimiento mediano (con número par, la inferior de las dos centrales). */
export function pickMedianRun(summaries) {
  if (!summaries.length) return null;
  const sorted = [...summaries].sort((a, b) => (a.scores.performance ?? -1) - (b.scores.performance ?? -1));
  return sorted[Math.floor((sorted.length - 1) / 2)];
}
export function evaluateGate(summary, thresholds = THRESHOLDS) {
  const failures = [];
  for (const [id, min] of Object.entries(thresholds)) {
    const score = summary?.scores?.[id];
    if (typeof score !== 'number') failures.push(`${id}: sin puntaje (mínimo ${min})`);
    else if (score < min) failures.push(`${id}: ${score} < ${min}`);
  }
  return { ok: failures.length === 0, failures };
}
```

**`scripts/lighthouse.mjs`** (se corre con `npx -y node@24 scripts/lighthouse.mjs`):
1. Exige `dist/index.html` y `dist/precache.json` (si faltan: salida 2, «corre el build primero»).
2. Levanta un servidor estático propio de `dist/` en `127.0.0.1:4518` con `node:http` + `node:zlib` (gzip para
   `html, js, css, json, svg, webmanifest`; `Cache-Control: public, max-age=31536000, immutable` solo para
   `/_astro/`; sin listado de directorios y rechazando rutas con `..`). Motivo: `astro preview` no comprime y
   Cloudflare Pages sí; medir sin compresión castigaría un problema que producción no tiene.
3. Para `movil` (configuración por omisión de Lighthouse) y `escritorio` (`--preset=desktop`): corre el CLI
   `node_modules/lighthouse/cli/index.js <url> --output=json --output-path=<temporal> --quiet
   --only-categories=performance,accessibility,best-practices --chrome-flags="<LH_CHROME_FLAGS, por omisión
   --headless=new>"` con `CHROME_PATH` = `chromium.executablePath()` de `@playwright/test`, `LH_RUNS` veces (3 por
   omisión), **una corrida a la vez**; `summarize` cada informe y `pickMedianRun`.
4. Escribe `docs/lighthouse/lighthouse-<movil|escritorio>.json` con el resumen de la corrida mediana más
   `runs` (los puntajes de rendimiento de todas las corridas). No se guardan capturas ni el informe completo.
5. Imprime una tabla (puntajes, LCP, CLS, TBT) y `evaluateGate` por formato; apaga el servidor **siempre**
   (`finally`); salida 1 si algún formato no pasa, 0 si pasan ambos.

**Rendimiento (solo lo que la medición pida para llegar a 90 en móvil):**
- `App.tsx:7-10`: cargar `Today`, `Nutrition`, `Mind` y `Goals` con `React.lazy` + `<Suspense>` (respaldo: el
  `app-loading` existente, con alto reservado para no mover el diseño). La pantalla de bloqueo y la bienvenida
  quedan en el trozo inicial; recharts sale del arranque. Comprobar en `dist/_astro` que hay trozos separados y que
  **todos** siguen en `precache.json` (el E2E sin conexión de la Tarea 4 recorre las cuatro vistas y lo demuestra).
- Las fuentes ya quedaron autoalojadas con `font-display: swap` (Tarea 4).
- Si aun así no llega: `<link rel="modulepreload">` del trozo de entrada o diferir recharts dentro de las vistas.
  **No** se baja el umbral ni se cambia la configuración de Lighthouse; si con todo no se alcanza, se reporta el
  número real y la causa (bloqueo de construcción, salida 3 del flujo), no se maquilla.

**Test de aceptación (escribir primero, exacto):** `tests/lighthouse-gate.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { THRESHOLDS, summarize, pickMedianRun, evaluateGate } from '../scripts/lighthouse-gate.mjs';

const lhr = (performance: number | null, accessibility: number | null) => ({
  requestedUrl: 'http://127.0.0.1:4518/', finalDisplayedUrl: 'http://127.0.0.1:4518/', fetchTime: '2026-11-12T03:00:00.000Z', lighthouseVersion: '13.6.0',
  configSettings: { formFactor: 'mobile' },
  categories: { performance: { score: performance }, accessibility: { score: accessibility }, 'best-practices': { score: 0.96 } },
  audits: {
    'largest-contentful-paint': { id: 'largest-contentful-paint', title: 'LCP', score: 0.95, scoreDisplayMode: 'numeric', numericValue: 1834.5678, details: { items: ['pesado'] } },
    'cumulative-layout-shift': { id: 'cumulative-layout-shift', title: 'CLS', score: 1, scoreDisplayMode: 'numeric', numericValue: 0.0123456 },
    'total-blocking-time': { id: 'total-blocking-time', title: 'TBT', score: 1, scoreDisplayMode: 'numeric', numericValue: 40 },
    'color-contrast': { id: 'color-contrast', title: 'Contraste', score: 0, scoreDisplayMode: 'binary', details: { items: [1, 2] } },
    'final-screenshot': { id: 'final-screenshot', title: 'Captura', score: null, scoreDisplayMode: 'informative', details: { data: 'data:image/jpeg;base64,AAAA' } },
    'unused-javascript': { id: 'unused-javascript', title: 'JS sin usar', score: 0.5, scoreDisplayMode: 'informative' },
  },
});

describe('compuerta de Lighthouse', () => {
  it('los umbrales son Performance 90 y Accessibility 100', () => { expect(THRESHOLDS).toEqual({ performance: 90, accessibility: 100 }); });
  it('resume el informe sin capturas ni detalles', () => {
    const s = summarize(lhr(0.934, 1));
    expect(s).toEqual({
      url: 'http://127.0.0.1:4518/', fetchTime: '2026-11-12T03:00:00.000Z', lighthouseVersion: '13.6.0', formFactor: 'mobile',
      scores: { performance: 93, accessibility: 100, 'best-practices': 96 },
      metrics: { lcpMs: 1834.568, fcpMs: null, tbtMs: 40, cls: 0.012, speedIndexMs: null },
      failedAudits: [{ id: 'color-contrast', title: 'Contraste', score: 0 }, { id: 'largest-contentful-paint', title: 'LCP', score: 0.95 }],
    });
    expect(JSON.stringify(s)).not.toContain('base64');
    expect(JSON.stringify(s)).not.toContain('pesado');
  });
  it('aprueba en el umbral exacto y rechaza por debajo, explicando cuál', () => {
    expect(evaluateGate(summarize(lhr(0.9, 1)))).toEqual({ ok: true, failures: [] });
    expect(evaluateGate(summarize(lhr(0.894, 1)))).toEqual({ ok: false, failures: ['performance: 89 < 90'] });
    expect(evaluateGate(summarize(lhr(0.95, 0.99)))).toEqual({ ok: false, failures: ['accessibility: 99 < 100'] });
    expect(evaluateGate(summarize(lhr(0.5, 0.5))).failures).toHaveLength(2);
  });
  it('una categoría sin puntaje (Lighthouse falló) no aprueba', () => {
    expect(evaluateGate(summarize(lhr(null, 1)))).toEqual({ ok: false, failures: ['performance: sin puntaje (mínimo 90)'] });
    expect(evaluateGate(summarize({}))).toEqual({ ok: false, failures: ['performance: sin puntaje (mínimo 90)', 'accessibility: sin puntaje (mínimo 100)'] });
  });
  it('de varias corridas elige la de rendimiento mediano', () => {
    const runs = [lhr(0.97, 1), lhr(0.88, 1), lhr(0.92, 1)].map(summarize);
    expect(pickMedianRun(runs)?.scores.performance).toBe(92);
    expect(pickMedianRun(runs.slice(0, 2))?.scores.performance).toBe(88);
    expect(pickMedianRun([])).toBeNull();
  });
});
```

**Verificación (final):**
- `bash $S/verificar.sh pasos-e2e 6 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/lighthouse-gate.test.ts'`
- `bash $S/verificar.sh pasos-e2e final 'npx -y node@24 ./node_modules/.bin/vitest run'` → todo verde.
- `bash $S/verificar.sh pasos-e2e final 'npx -y node@24 ./node_modules/.bin/astro check && npx -y node@24 ./node_modules/.bin/tsc --noEmit'` → 0 errores.
- `bash $S/verificar.sh pasos-e2e final 'npx -y node@24 ./node_modules/.bin/astro build && node scripts/write-precache.mjs && npx -y node@24 ./node_modules/.bin/playwright test'` → 5 + 7 + 2 + 6 + 7 = 27 tests pasan, 1 worker.
- `bash $S/verificar.sh pasos-e2e final 'npx -y node@24 scripts/lighthouse.mjs'` → salida 0; `docs/lighthouse/*.json` con `scores.performance ≥ 90` y `scores.accessibility = 100` en móvil y escritorio.
- `bash $S/verificar.sh pasos-e2e final 'red-team-fuzzer .'` y `bash $S/verificar.sh pasos-e2e final 'universal-pattern-detector --with-semgrep .'` → salida 0.
- `bash $S/verificar.sh pasos-e2e final 'npm audit --omit=dev --audit-level=high'` → sin vulnerabilidades altas en dependencias de producción (las dos fuentes son las únicas nuevas).

**Criterios de aceptación del plan:** 27 E2E verdes con las aserciones intactas; Lighthouse medido y guardado con
los umbrales cumplidos; `docs/FUNCIONALIDADES.md` actualizado con hechos: §3.3 (conteo estimado 🟡 «estimado, solo
con la app abierta»), §3.9 (probado), §6 («Medir pasos diarios»), §7 (E2E, axe y Lighthouse con sus números reales y
la fecha) y una nota del límite: sin Health Connect/HealthKit y sin conteo con la pantalla apagada.

## Tarea 7 — Deuda de `funciones-pwa`: cambio de día, pausa al autobloquear y selección sin depender del color

**Archivos:** `src/lib/day.ts` (nuevo), `tests/day-rollover.test.ts` (nuevo, exacto), `src/context/AppContext.tsx`,
`src/components/PanicOverlay.tsx`, `src/components/views/Mind.tsx`, `src/styles/global.css`, `tests/e2e/` (un caso nuevo).

1. **Cambio de día sin recargar.** Función pura en `src/lib/day.ts`:
   ```ts
   export function rolloverDashboard<T extends { date: string; steps: number; walkMinutes: number }>(
     d: T, today: string, activity: { steps: number; walkMinutes: number } | null): T
   // si d.date === today devuelve d (misma referencia); si no, {...d, date: today, steps: activity?.steps ?? 0, walkMinutes: activity?.walkMinutes ?? 0}
   ```
   `AppContext` comprueba `todayLocal()` cada 60 s y en `visibilitychange` visible; si cambió, lee `activity:<hoy>` de
   `secureStore` y aplica `rolloverDashboard`. Todas las vistas que filtran «hoy» usan `dashboard.date`.
2. **Pausa al autobloquear.** Si `lockNow()` ocurre con el espacio de calma abierto, antes de limpiar la memoria se
   guarda el evento con la duración real transcurrida (segundos desde que se abrió, ≥ 1), no 0.
3. **Selección no solo por color (WCAG 1.4.1).** Los botones de ánimo y etiquetas en Mente y los de hábitos en Hoy
   muestran, cuando están seleccionados, un icono `Check` visible (además de `aria-pressed`) y un borde de 2 px;
   sin selección, sin icono.

**Test de aceptación (escribir primero, exacto):** `tests/day-rollover.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { rolloverDashboard } from '../src/lib/day';

const base = { date: '2026-11-11', steps: 5000, walkMinutes: 30, message: 'x' };

describe('rolloverDashboard', () => {
  it('no cambia nada el mismo día', () => {
    expect(rolloverDashboard(base, '2026-11-11', { steps: 1, walkMinutes: 1 })).toBe(base);
  });
  it('al cambiar de día reinicia con la actividad del nuevo día o cero', () => {
    expect(rolloverDashboard(base, '2026-11-12', null)).toEqual({ ...base, date: '2026-11-12', steps: 0, walkMinutes: 0 });
    expect(rolloverDashboard(base, '2026-11-12', { steps: 120, walkMinutes: 2 })).toEqual({ ...base, date: '2026-11-12', steps: 120, walkMinutes: 2 });
  });
  it('conserva los demás campos', () => {
    expect(rolloverDashboard(base, '2026-11-12', null).message).toBe('x');
  });
});
```

Caso E2E adicional (en el spec de funciones de la Tarea 3): abrir el espacio de calma, adelantar el reloj simulado
10 min para forzar el autobloqueo, desbloquear y comprobar que el historial muestra una pausa con duración > 0; y
que un botón de ánimo seleccionado contiene un `svg` visible.

**Verificación:** `--rojo` del test nuevo antes; luego
`bash $S/verificar.sh pasos-e2e 7 'npx -y node@24 ./node_modules/.bin/vitest run'` → todo verde, y el E2E de la Tarea 3 en verde.

## Fuera de alcance

- Health Connect / HealthKit, app nativa, conteo con la app cerrada o la pantalla apagada, distancia, ritmo y
  frecuencia cardíaca.
- Tema claro (ver Diagnóstico): requiere su propio plan de diseño; aquí solo se declara `color-scheme: dark`.
- E2E del modo `live` contra un backend real (plan `modo-live` lo cubre con `fetch` simulado; el humo real es de
  `produccion`).
- Firefox y WebKit en Playwright (solo Chromium, por memoria); la prueba en iPhone real del permiso de movimiento
  queda como verificación manual de César.
- Añadir los E2E o Lighthouse a GitHub Actions (`.github/workflows/`): se corren en local; llevarlos al CI se decide
  aparte por su costo.
- Mover la sal del álbum (`calify:photos-salt`) fuera de `localStorage`: aparece solo al usar el álbum y no es un
  dato de salud; queda anotado como deuda.
- Push y despliegue: los hace el arquitecto tras la revisión.

PLAN_LISTO
