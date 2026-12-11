# Plan: Health Connect en Android (contenedor Capacitor, plugin propio de solo lectura, fusión por día en la bóveda)

Repo `calify-fit` (Hefesto, PWA Astro 7 + React 19 + TypeScript), worktree `/home/cesar/ai-worktrees/calify-fit-hc-android`, rama `feature/claude-hc-android`, base `origin/feature/claude-integracion-20261121` = 37d0592 (la rama del PR #10). Spec: `docs/superpowers/specs/2026-12-06-health-connect-healthkit-design.md` (rama `docs/claude-calify-health-connect`, commit c345171), **aprobada por César el 6-dic** con D1 (app en Play con Capacitor), D2 (pasos y kcal; peso como permiso opcional), D3 (solo lectura). D4 (texto del consentimiento) queda abierta para el abogado. Es el **Plan 1** de la §12 de la spec.

**Zona sensible: sí** (datos de salud, Ley 21.719; código nativo con acceso a Health Connect). No lo construye MiniMax: Codex o sonnet, y revisa otra casa.

**Depende de:** `pr10-copilot-cambios` (mismo repo). Ese plan cambia `registrarSobreHoy`, `registroDePasos`, `sumaDePasos` y `registroDeCaminata` en `src/lib/day.ts` y el cableado de `setSteps`/`addSteps`/`recordWalk` en `src/context/AppContext.tsx`. Este plan se construye **después** de que ese esté integrado en `feature/claude-integracion-20261121`, y se trae con merge normal (`git merge origin/feature/claude-integracion-20261121`), nunca rebase. Si al empezar `src/lib/day.ts` no exporta `registrarSobreHoy`, el constructor se detiene y escribe `bloqueo.md` con «falta pr10-copilot-cambios en la base».

**No depende de `hc-actividad-diaria`** (API): la PWA ya no usa la ruta heredada de actividad. `saveActivity` (`src/services/api.ts:388-391`) no tiene ninguna llamada en `src/`. Los pasos solo se guardan en el registro `activity:<fecha>` de la bóveda (`src/context/AppContext.tsx:309-311`). Health Connect escribe ahí mismo.

## Diagnóstico

- **Registro diario.** `activity:<fecha>` guarda `{ steps, walkMinutes }`. Lo escriben `setSteps`, `addSteps` y `recordWalk` (`src/context/AppContext.tsx:309-311`). Lo lee `readDashboard` (`src/services/localHealth.ts:42-58`), que deja `calories: null` fijo (`:39`, `:57`). `DashboardData.calories` ya es `number | null` (`src/types/domain.ts:18`).
- **Escrituras en serie.** `escrituraEnSerie` (`src/services/localHealth.ts:24-36`, no exportada) serializa las escrituras por clave: dentro de la pestaña con una cola de promesas, y entre pestañas con `navigator.locks`. `appendWeight` (`:70-80`) la usa y recarga con `store.refresh()` antes de leer. La importación sigue el mismo patrón.
- **Tipos del día.** `ActividadDelDia` es `{ steps, walkMinutes }` (`src/lib/day.ts:13-16`). Las funciones `registroDePasos`/`sumaDePasos`/`registroDeCaminata` de `pr10-copilot-cambios` devuelven solo esos dos campos, así que un registro manual sobre un día importado borraría `kcal` y `source`.
- **Conteo actual.** Solo hay conteo estimado por acelerómetro con la app abierta (`src/lib/pedometer.ts:1-2`, montado en `src/components/views/Today.tsx:26`).
- **Peso.** `addWeight` (`AppContext.tsx:312`) lo agrega con `appendWeight`. El tipo es `WeightEntry { id, date, weightKg }` (`domain.ts:25`).
- **Consentimiento de salud.** `api.consentStatus()` (`src/services/api.ts:448-450`) devuelve `ConsentStatusData`, que trae `active`.
- **Sitio estático.** `astro.config.mjs:7` usa `output: 'static'` y `outDir` por omisión `dist`; `site` por omisión es `https://calify.cesarbugueno.dev` (`:8`).
- **CSP.** Va como cabecera HTTP, generada en el build (`scripts/write-headers.mjs:22-39` → `dist/_headers` y el nginx). Dentro de un WebView empaquetado no hay cabeceras HTTP: hace falta una `<meta http-equiv="Content-Security-Policy">` generada desde **la misma** política.
- **Versiones verificadas por el arquitecto** (npm y Maven de Google, 6-dic):
  - `@capacitor/core`, `@capacitor/android` y `@capacitor/cli` en 9.1.0; `@capacitor/cli` exige `node >=24.0.0`.
  - La plantilla Android de Capacitor 9.1.0 trae AGP 9.4.1, Gradle 9.8.2, `compileSdkVersion = 37`, `targetSdkVersion = 37`, `minSdkVersion = 26`, Java 21, `android:allowBackup="true"` y `INTERNET`.
  - `androidx.health.connect:connect-client` estable es 1.1.0 (exige `compileSdk >= 36`; la spec §8 lo cita).
- **Entorno local:** JDK 21 en `/usr/lib/jvm/java-21-openjdk-amd64` (el `java` por omisión es 25). Node 24.22.0 está en nvm (el que se usa por omisión es 22). El SDK de Android está en `~/Android/Sdk`, con `platforms/android-36`, `build-tools` 35.0.0/36.0.0 y `cmdline-tools/latest`. **Falta `platforms;android-37`**.

## Decisiones del arquitecto (dentro de la spec)

- **Modelo del registro.** `activity:<fecha>` pasa a `{ steps, walkMinutes, kcal?: number | null, source?: 'manual' | 'health-connect', hc?: { steps: number; kcal: number | null } }`. Un registro viejo sin `source` cuenta como `manual`. `hc` solo existe mientras hay una elección pendiente.
- **Fusión por día (spec §5).** La función pura `fusionarDiaDeHealthConnect(actual, hc)` funciona así:
  - Si no hay registro, o si el registro es de Health Connect, o si `actual.steps <= hc.steps`: quedan `steps = hc.steps`, `kcal = hc.kcal` y `source = 'health-connect'`. Se conserva `walkMinutes` y se quita `hc`.
  - Si el registro es manual y `actual.steps > hc.steps`: se conservan los pasos manuales, `kcal = hc.kcal`, `source = 'manual'` y `hc = { steps, kcal }`. Eso deja una elección pendiente: la persona ve las dos cifras y elige con `elegirFuenteDelDia`.
  - Nunca se suman pasos.
  - Es idempotente: aplicarla dos veces con el mismo `hc` da el mismo registro.
- **Registro manual sobre un día importado.** `registroDePasos`/`sumaDePasos` conservan los campos extra (`...p`), marcan `source: 'manual'` y quitan `hc`. `registroDeCaminata` conserva todo y no cambia `source`, porque los minutos de caminata no vienen de Health Connect.
- **Topes:** iguales a los de la API (`HealthController`): pasos entero 0..250000 y kcal entero 0..20000 o `null`. Un día fuera de tope se descarta entero y se cuenta en `descartados`.
- **Ventana de fechas:** de `hoy−30` a `hoy` en la zona del teléfono. Es la ventana por omisión de Health Connect (spec §4).
- **Peso:** solo se **propone**. Se toma el registro más reciente de la ventana, con peso entre 20 y 400 kg. Si ya hay un `WeightEntry` con la misma fecha y el mismo peso redondeado a 0,1 kg, no se propone. La persona confirma con «Usar este peso», que llama a `addWeight`, o con «Descartar». No se guarda nada sin confirmación.
- **Consentimiento:** antes de cualquier llamada al puente se pregunta `consentimientoActivo()` (`api.consentStatus()` → `data.active`). Si da false, no se llama ni a `isAvailable`. Solo modo `live`.
- **Puente** (spec §5), con nombre de plugin `CalifyHealthConnect`:
  - `isAvailable()` devuelve `{ available, reason? }`;
  - `requestPermissions({ types })` devuelve `{ granted }`;
  - `readDailyAggregates({ from, to })` devuelve `{ days: { date, steps, kcal }[] }`;
  - `readWeights({ from, to })` devuelve `{ weights: { date, weightKg }[] }`;
  - `revoke()` abre los ajustes de Health Connect.
  - Los tipos son `'steps' | 'calories' | 'weight'`.
  - En la web (fuera de Capacitor), `isAvailable` devuelve `{ available: false, reason: 'web' }` y ningún otro método se llama.
- **Origen del WebView.** `server.androidScheme = 'https'` y `server.hostname = 'calify.cesarbugueno.dev'`, el host del `site`. Así el origen del WebView es el mismo de la PWA publicada y las cookies de sesión, CORS y el gateway se comportan igual que en la web. El contenedor sirve la PWA **empaquetada**: no hay `server.url`, ni `cleartext`, ni `allowNavigation`.
- **Identificador de la app:** `cl.hefesto.calify`. César puede cambiarlo antes de la primera subida a Play; después ya no se puede cambiar.
- **Respaldo del dispositivo:** `android:allowBackup="false"` y `android:fullBackupContent="false"`. La bóveda no sale en respaldos de Google (spec §10).
- **El plugin no hace red.** El código Kotlin del plugin no importa `java.net`, `okhttp`, `HttpURLConnection` ni `URL`. El manifiesto declara solo `INTERNET`, que usa el WebView, más los permisos de Health Connect. Lo verifican un test de manifiesto y un test de fuentes.

## Datos de cliente: no

El plan no contiene datos de clientes ni secretos. Usa solo valores de prueba inventados.

## Docker permitido

No se usa Docker en este plan.

## Entorno

- `node_modules/` ya está en el worktree: lo copió el arquitecto desde `calify-fit-pr10-cambios` y el `package-lock.json` es idéntico. Este plan **sí agrega dependencias**, solo las tres de Capacitor en versión exacta (Tarea 4). Se instalan con Node 24: `source ~/.nvm/nvm.sh && nvm use 24.22.0` antes de cualquier comando `npm`/`npx` de la Tarea 4. Las Tareas 1 a 3 corren con el Node por omisión.
- Gradle corre con `JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64` y `ANDROID_HOME=$HOME/Android/Sdk`. Antes de la primera compilación: `~/bin/carga-segura hc-sdk -- $HOME/Android/Sdk/cmdline-tools/latest/bin/sdkmanager "platforms;android-37"`. Si AGP pide otra versión de `build-tools`, se instala con el mismo comando y se deja escrito en el informe.
- Antes del código, leer las reglas del repo que cubran lo que se toca (`AGENTS.md`/`CLAUDE.md` del repo si existen).

## Cómo se registra la evidencia

Cada comando de «Rojo» y «Verificación» se ejecuta tal cual, en serie y nunca dos a la vez, con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`:

- **Rojos:** `bash $S/verificar.sh hc-android <N> --rojo '<comando>'`.
- **Verificaciones:** `bash $S/verificar.sh hc-android <N> '<comando>'`.
- **Verificación final:** la registra el arquitecto.

Reglas:
- Cada línea de un bloque es una llamada aparte con el mismo `<N>`.
- Ningún comando lleva comillas simples por dentro.
- `verificacion.txt` es de solo anexar. Nunca se detiene ni se repite a medias un `verificar.sh`.
- Orden de cada tarea: (a) escribir las pruebas; (b) registrar el rojo; (c) el código; (d) registrar la verificación; (e) commit.
- Los archivos nuevos se agregan con `git add -- <rutas nuevas>` antes del commit.
- Commits con `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`, mensajes en español, sin atribución a IA y con los hooks normales (prohibido saltarlos u omitirlos por variable). Nunca rutas de `.superpowers/` en un commit (el `.gitignore` no las excluye: cuidado con `git add`).
- No tocar ninguna prueba existente salvo las que este plan nombra.
- Formato: `src/lib/day.ts`, `tests/*.test.ts` nuevos y los `.tsx` nuevos se formatean con `npx prettier --write <archivo>`. `src/context/AppContext.tsx`, `src/services/localHealth.ts` y `Today.tsx` siguen el estilo denso del archivo; si `npm run lint` falla por formato en un archivo heredado, se agrega a `.prettierignore` según la regla de su encabezado.

## Patrones de diseño (Refactoring Guru)

- **Adapter** (https://refactoring.guru/design-patterns/adapter), en dos lugares:
  - El puente `PuenteDeSalud` adapta el plugin nativo de Capacitor a una interfaz TypeScript propia.
  - `FuenteDeSalud` en Kotlin adapta `HealthConnectClient` a una interfaz mínima que se puede probar.
  - Regla de conveniencia: «úsalo cuando quieras usar una clase existente cuya interfaz no es compatible con el resto de tu código». La lógica (validar, fusionar, recortar) queda en código puro con pruebas, y el adaptador fino es lo único que toca el SDK.
- No se agrega ningún otro patrón: la fusión es una función pura.

## Tarea 1: fusión por día, registro manual que conserva el origen y calorías en el panel

**Pruebas de aceptación** (crear `tests/health-connect-fusion.test.ts`, literal):

```ts
import { describe, expect, it } from 'vitest';
import { elegirFuenteDelDia, fusionarDiaDeHealthConnect, registroDeCaminata, registroDePasos, sumaDePasos, validarAgregado } from '../src/lib/day';
import { readDashboard, type PanelStore } from '../src/services/localHealth';
import { todayLocal } from '../src/lib/date';

function memoria(inicial: Record<string, unknown> = {}): PanelStore & { data: Map<string, unknown> } {
  const data = new Map(Object.entries(inicial));
  return {
    data,
    isUnlocked: () => true,
    get: async <T,>(k: string, f: T) => (data.has(k) ? (data.get(k) as T) : f),
    set: async <T,>(k: string, v: T) => {
      data.set(k, v);
    },
    refresh: async () => undefined,
  };
}

describe('fusión de un día de Health Connect', () => {
  const hc = { steps: 8000, kcal: 2100 };

  it('sin registro previo, el día queda con lo de Health Connect', () => {
    expect(fusionarDiaDeHealthConnect(null, hc)).toEqual({ steps: 8000, walkMinutes: 0, kcal: 2100, source: 'health-connect' });
  });

  it('si el manual es menor o igual, Health Connect lo reemplaza y conserva los minutos de caminata', () => {
    expect(fusionarDiaDeHealthConnect({ steps: 500, walkMinutes: 20 }, hc)).toEqual({ steps: 8000, walkMinutes: 20, kcal: 2100, source: 'health-connect' });
    expect(fusionarDiaDeHealthConnect({ steps: 8000, walkMinutes: 0, source: 'manual' }, hc)).toEqual({ steps: 8000, walkMinutes: 0, kcal: 2100, source: 'health-connect' });
  });

  it('si el manual es mayor, no suma ni reemplaza: deja la elección pendiente con las dos cifras', () => {
    expect(fusionarDiaDeHealthConnect({ steps: 9000, walkMinutes: 5 }, hc)).toEqual({ steps: 9000, walkMinutes: 5, kcal: 2100, source: 'manual', hc: { steps: 8000, kcal: 2100 } });
  });

  it('un día que ya vino de Health Connect se reemplaza con el valor nuevo aunque sea menor', () => {
    expect(fusionarDiaDeHealthConnect({ steps: 9000, walkMinutes: 0, kcal: 2500, source: 'health-connect' }, { steps: 7000, kcal: null })).toEqual({ steps: 7000, walkMinutes: 0, kcal: null, source: 'health-connect' });
  });

  it('es idempotente: importar dos veces el mismo día deja el mismo registro', () => {
    for (const actual of [null, { steps: 500, walkMinutes: 20 }, { steps: 9000, walkMinutes: 5 }]) {
      const una = fusionarDiaDeHealthConnect(actual, hc);
      expect(fusionarDiaDeHealthConnect(una, hc)).toEqual(una);
    }
  });

  it('elegir la fuente resuelve la elección pendiente', () => {
    const pendiente = fusionarDiaDeHealthConnect({ steps: 9000, walkMinutes: 5 }, hc);
    expect(elegirFuenteDelDia(pendiente, 'health-connect')).toEqual({ steps: 8000, walkMinutes: 5, kcal: 2100, source: 'health-connect' });
    expect(elegirFuenteDelDia(pendiente, 'manual')).toEqual({ steps: 9000, walkMinutes: 5, kcal: 2100, source: 'manual' });
    const sinPendiente = { steps: 1, walkMinutes: 0, source: 'manual' as const };
    expect(elegirFuenteDelDia(sinPendiente, 'health-connect')).toBe(sinPendiente);
  });
});

describe('registro manual sobre un día importado', () => {
  const importado = { steps: 8000, walkMinutes: 5, kcal: 2100, source: 'health-connect' as const, hc: { steps: 1, kcal: null } };

  it('pasos manuales conservan las kcal, pasan a manual y quitan la elección pendiente', () => {
    expect(registroDePasos(importado, 9500)).toEqual({ steps: 9500, walkMinutes: 5, kcal: 2100, source: 'manual' });
    expect(sumaDePasos(importado, 100)).toEqual({ steps: 8100, walkMinutes: 5, kcal: 2100, source: 'manual' });
  });

  it('un delta no positivo no cambia nada', () => {
    expect(sumaDePasos(importado, 0)).toEqual(importado);
  });

  it('la caminata conserva todo y no cambia el origen', () => {
    expect(registroDeCaminata(importado, 10)).toEqual({ ...importado, walkMinutes: 15 });
  });
});

describe('validación de un agregado diario', () => {
  const hoy = '2026-12-07';

  it('acepta los topes exactos y la ventana de 30 días', () => {
    expect(validarAgregado({ date: '2026-11-07', steps: 250000, kcal: 20000 }, hoy)).toEqual({ date: '2026-11-07', steps: 250000, kcal: 20000 });
    expect(validarAgregado({ date: hoy, steps: 0, kcal: null }, hoy)).toEqual({ date: hoy, steps: 0, kcal: null });
  });

  it.each([
    ['fecha fuera de la ventana', { date: '2026-11-06', steps: 1, kcal: 1 }],
    ['fecha futura', { date: '2026-12-08', steps: 1, kcal: 1 }],
    ['fecha mal formada', { date: '07/12/2026', steps: 1, kcal: 1 }],
    ['pasos sobre el tope', { date: hoy, steps: 250001, kcal: 1 }],
    ['pasos negativos', { date: hoy, steps: -1, kcal: 1 }],
    ['pasos no enteros', { date: hoy, steps: 1.5, kcal: 1 }],
    ['kcal sobre el tope', { date: hoy, steps: 1, kcal: 20001 }],
    ['kcal no numéricas', { date: hoy, steps: 1, kcal: '100' }],
    ['no es objeto', 'x'],
    ['campos de más', { date: hoy, steps: 1, kcal: 1, origen: 'com.ejemplo' }],
  ])('descarta: %s', (_n, crudo) => {
    expect(validarAgregado(crudo, hoy)).toBeNull();
  });
});

describe('panel con calorías', () => {
  it('readDashboard muestra las kcal del día cuando existen y null cuando no', async () => {
    const hoy = todayLocal();
    expect((await readDashboard(memoria({ [`activity:${hoy}`]: { steps: 10, walkMinutes: 0, kcal: 1800, source: 'health-connect' } }), 'live')).calories).toBe(1800);
    expect((await readDashboard(memoria({ [`activity:${hoy}`]: { steps: 10, walkMinutes: 0 } }), 'live')).calories).toBeNull();
    expect((await readDashboard(memoria({ [`activity:${hoy}`]: { steps: 10, walkMinutes: 0, kcal: -5 } }), 'live')).calories).toBeNull();
  });
});
```

**Código:**
- `src/lib/day.ts`:
  - `ActividadDelDia` gana los campos opcionales `kcal?: number | null`, `source?: 'manual' | 'health-connect'` y `hc?: { steps: number; kcal: number | null }`, cada uno con un comentario de una línea.
  - Se exporta `AgregadoDiario = { date: string; steps: number; kcal: number | null }`.
  - Funciones nuevas: `fusionarDiaDeHealthConnect(actual: ActividadDelDia | null, hc: { steps: number; kcal: number | null }): ActividadDelDia` y `elegirFuenteDelDia(actual: ActividadDelDia, fuente: 'manual' | 'health-connect'): ActividadDelDia`. Si `actual.hc` no existe, la segunda devuelve la misma referencia.
  - `validarAgregado(crudo: unknown, hoy: string): AgregadoDiario | null`. Exige claves exactamente `date`, `steps` y `kcal`, fecha `AAAA-MM-DD` entre `hoy−30` y `hoy` (comparación de texto, después de calcular `hoy−30` con `Date` en UTC sobre el texto de la fecha) y los topes de las Decisiones.
  - `registroDePasos`/`sumaDePasos` (de `pr10-copilot-cambios`) pasan a `({ ...p, steps, source: 'manual' })` sin `hc`, que se quita con desestructuración. `sumaDePasos` con delta no positivo devuelve `p` tal cual. `registroDeCaminata` pasa a `({ ...p, walkMinutes: p.walkMinutes + minutes })`.
  - Constantes exportadas: `MAX_PASOS_DIA = 250000`, `MAX_KCAL_DIA = 20000`, `DIAS_DE_HEALTH_CONNECT = 30`.
- `src/services/localHealth.ts`, `readDashboard`: `calories` sale de `record.kcal` si es un entero finito entre 0 y `MAX_KCAL_DIA`; si no, `null`.
- Las pruebas de `tests/rollover-panel.test.ts` que comparan `registroDePasos`/`sumaDePasos` con `toEqual({ steps, walkMinutes })` (de `pr10-copilot-cambios`) pasan a esperar además `source: 'manual'`. Ese archivo entra en el commit y el ajuste se nombra en el mensaje. Ninguna otra aserción cambia.

**Rojo:**
```
~/bin/carga-segura hca-1-rojo -- npx vitest run tests/health-connect-fusion.test.ts
```

**Verificación:**
```
~/bin/carga-segura hca-1 -- npx vitest run
~/bin/carga-segura hca-1-tsc -- npx tsc --noEmit
~/bin/carga-segura hca-1-lint -- npm run lint
~/bin/carga-segura hca-1-eslint -- npx eslint src/lib/day.ts src/services/localHealth.ts tests/health-connect-fusion.test.ts
```

**Commit:** `feat(salud): fusión por día con Health Connect sin contar dos veces, y calorías del día en el panel` -- `src/lib/day.ts src/services/localHealth.ts tests/health-connect-fusion.test.ts tests/rollover-panel.test.ts`.

## Tarea 2: importación desde el puente, con consentimiento, topes y escritura en serie

**Pruebas de aceptación** (crear `tests/health-connect-importacion.test.ts`, literal):

```ts
import { describe, expect, it, vi } from 'vitest';
import { importarDesdeHealthConnect, puenteDeSalud, type PuenteDeSalud } from '../src/services/healthConnect';
import type { PanelStore } from '../src/services/localHealth';

const HOY = '2026-12-07';

function memoria(inicial: Record<string, unknown> = {}): PanelStore & { data: Map<string, unknown>; escrituras: string[] } {
  const data = new Map(Object.entries(inicial));
  const escrituras: string[] = [];
  return {
    data,
    escrituras,
    isUnlocked: () => true,
    get: async <T,>(k: string, f: T) => (data.has(k) ? (data.get(k) as T) : f),
    set: async <T,>(k: string, v: T) => {
      escrituras.push(k);
      data.set(k, v);
    },
    refresh: async () => undefined,
  };
}

function puente(dias: unknown[], pesos: unknown[] = [], disponible = true): PuenteDeSalud & { [k: string]: ReturnType<typeof vi.fn> } {
  return {
    isAvailable: vi.fn(async () => ({ available: disponible })),
    requestPermissions: vi.fn(async () => ({ granted: ['steps', 'calories', 'weight'] })),
    readDailyAggregates: vi.fn(async () => ({ days: dias })),
    readWeights: vi.fn(async () => ({ weights: pesos })),
    revoke: vi.fn(async () => undefined),
  } as never;
}

describe('importación desde Health Connect', () => {
  it('sin consentimiento de salud no toca el puente ni el almacén', async () => {
    const p = puente([{ date: HOY, steps: 100, kcal: 10 }]);
    const store = memoria();

    const r = await importarDesdeHealthConnect({ puente: p, store, hoy: HOY, consentimientoActivo: async () => false, pesos: [] });

    expect(r.estado).toBe('sin_consentimiento');
    expect(p.isAvailable).not.toHaveBeenCalled();
    expect(p.readDailyAggregates).not.toHaveBeenCalled();
    expect(store.escrituras).toEqual([]);
  });

  it('si Health Connect no está disponible no lee nada', async () => {
    const p = puente([], [], false);
    const r = await importarDesdeHealthConnect({ puente: p, store: memoria(), hoy: HOY, consentimientoActivo: async () => true, pesos: [] });

    expect(r.estado).toBe('no_disponible');
    expect(p.readDailyAggregates).not.toHaveBeenCalled();
  });

  it('pide exactamente los últimos 30 días y guarda cada día válido con la fusión', async () => {
    const p = puente([
      { date: '2026-12-06', steps: 7000, kcal: 2000 },
      { date: HOY, steps: 3000, kcal: null },
    ]);
    const store = memoria({ 'activity:2026-12-06': { steps: 9000, walkMinutes: 4 } });

    const r = await importarDesdeHealthConnect({ puente: p, store, hoy: HOY, consentimientoActivo: async () => true, pesos: [] });

    expect(p.readDailyAggregates).toHaveBeenCalledWith({ from: '2026-11-07', to: HOY });
    expect(r).toMatchObject({ estado: 'importado', dias: 2, descartados: 0, conflictos: ['2026-12-06'] });
    expect(store.data.get(`activity:${HOY}`)).toEqual({ steps: 3000, walkMinutes: 0, kcal: null, source: 'health-connect' });
    expect(store.data.get('activity:2026-12-06')).toEqual({ steps: 9000, walkMinutes: 4, kcal: 2000, source: 'manual', hc: { steps: 7000, kcal: 2000 } });
  });

  it('descarta lo que no valida, sin escribirlo, y lo cuenta', async () => {
    const p = puente([
      { date: HOY, steps: 999999, kcal: 1 },
      { date: '2026-10-01', steps: 1, kcal: 1 },
      { date: HOY, steps: 1, kcal: 1, dataOrigin: 'com.reloj' },
      'basura',
    ]);
    const store = memoria();

    const r = await importarDesdeHealthConnect({ puente: p, store, hoy: HOY, consentimientoActivo: async () => true, pesos: [] });

    expect(r).toMatchObject({ estado: 'importado', dias: 0, descartados: 4 });
    expect(store.escrituras).toEqual([]);
  });

  it('una respuesta del puente que no es una lista no rompe y no escribe', async () => {
    const p = puente([]);
    p.readDailyAggregates.mockResolvedValueOnce({ days: 'x' } as never);
    const store = memoria();

    const r = await importarDesdeHealthConnect({ puente: p, store, hoy: HOY, consentimientoActivo: async () => true, pesos: [] });

    expect(r).toMatchObject({ estado: 'importado', dias: 0, descartados: 0 });
    expect(store.escrituras).toEqual([]);
  });

  it('dos días con la misma fecha: gana el último y se escribe una sola vez por fecha', async () => {
    const p = puente([
      { date: HOY, steps: 100, kcal: 1 },
      { date: HOY, steps: 200, kcal: 2 },
    ]);
    const store = memoria();

    await importarDesdeHealthConnect({ puente: p, store, hoy: HOY, consentimientoActivo: async () => true, pesos: [] });

    expect(store.escrituras.filter(k => k === `activity:${HOY}`)).toHaveLength(1);
    expect(store.data.get(`activity:${HOY}`)).toMatchObject({ steps: 200, kcal: 2 });
  });

  it('propone el peso más reciente y no lo guarda', async () => {
    const p = puente([], [
      { date: '2026-12-01', weightKg: 80.04 },
      { date: '2026-12-05', weightKg: 79.46 },
      { date: '2026-12-06', weightKg: 900 },
    ]);
    const store = memoria();

    const r = await importarDesdeHealthConnect({ puente: p, store, hoy: HOY, consentimientoActivo: async () => true, pesos: [] });

    expect(r.pesoPropuesto).toEqual({ date: '2026-12-05', weightKg: 79.5 });
    expect(store.escrituras).toEqual([]);
  });

  it('no propone un peso que ya está registrado ese día', async () => {
    const p = puente([], [{ date: '2026-12-05', weightKg: 79.46 }]);

    const r = await importarDesdeHealthConnect({ puente: p, store: memoria(), hoy: HOY, consentimientoActivo: async () => true, pesos: [{ id: 'a', date: '2026-12-05', weightKg: 79.5 }] });

    expect(r.pesoPropuesto).toBeNull();
  });

  it('si el puente falla, devuelve error sin escribir y sin lanzar', async () => {
    const p = puente([]);
    p.readDailyAggregates.mockRejectedValueOnce(new Error('SecurityException: sin permiso'));
    const store = memoria();

    const r = await importarDesdeHealthConnect({ puente: p, store, hoy: HOY, consentimientoActivo: async () => true, pesos: [] });

    expect(r.estado).toBe('error');
    expect(r.mensaje).toBe('No pudimos leer Health Connect. Revisa los permisos e intenta de nuevo.');
    expect(store.escrituras).toEqual([]);
  });

  it('fuera de la app nativa el puente dice que no está disponible', async () => {
    await expect(puenteDeSalud().isAvailable()).resolves.toEqual({ available: false, reason: 'web' });
  });
});
```

**Código:**
- `src/services/healthConnect.ts` (nuevo):
  - Exporta `TipoDeSalud = 'steps' | 'calories' | 'weight'` y la interfaz `PuenteDeSalud` de las Decisiones.
  - `puenteDeSalud(): PuenteDeSalud`. Si `Capacitor.isNativePlatform()` (de `@capacitor/core`, que entra en la Tarea 4), devuelve `registerPlugin<PuenteDeSalud>('CalifyHealthConnect')`. Si no, devuelve un puente web cuyo `isAvailable` responde `{ available: false, reason: 'web' }` y cuyos demás métodos lanzan `Error('Health Connect solo existe en la app de Android.')`.
  - **Hasta la Tarea 4**, `@capacitor/core` no está instalado. En esta tarea `puenteDeSalud()` devuelve **siempre** el puente web, con un comentario `// La Tarea 4 conecta el plugin nativo.`, y la Tarea 4 lo cambia.
  - `importarDesdeHealthConnect({ puente, store, hoy, consentimientoActivo, pesos }): Promise<ResultadoDeImportacion>`. El resultado es `{ estado: 'sin_consentimiento' | 'no_disponible' | 'importado' | 'error'; dias: number; descartados: number; conflictos: string[]; pesoPropuesto: { date: string; weightKg: number } | null; mensaje?: string }`. Pasos, en este orden:
    1. Consentimiento.
    2. `isAvailable`.
    3. `readDailyAggregates({ from: hoy−30, to: hoy })`.
    4. Si `days` no es un arreglo, se usa `[]`.
    5. Validar con `validarAgregado`.
    6. Deduplicar por fecha: gana el último.
    7. Por cada fecha, `guardarDiaImportado(store, fecha, agregado)`.
    8. `readWeights` con la misma ventana; se toma el registro válido más reciente (20..400 kg, peso redondeado a 0,1) y se compara contra `pesos`.
    - Cualquier excepción del puente da `{ estado: 'error', mensaje: 'No pudimos leer Health Connect. Revisa los permisos e intenta de nuevo.' }` (el mensaje del sistema no se muestra ni se registra en consola). `conflictos` lista las fechas que quedaron con `hc` pendiente.
- `src/services/localHealth.ts`: se exporta `guardarDiaImportado(store: PanelStore, fecha: string, agregado: AgregadoDiario): Promise<ActividadDelDia>`. Usa `escrituraEnSerie(store, 'activity:'+fecha, …)` con `store.refresh()` antes de leer, igual que `appendWeight`, y escribe `fusionarDiaDeHealthConnect(actual, agregado)`, donde `actual` es lo leído si es un objeto con `steps` y `walkMinutes` numéricos, y si no `null`.

**Rojo:**
```
~/bin/carga-segura hca-2-rojo -- npx vitest run tests/health-connect-importacion.test.ts
```

**Verificación:**
```
~/bin/carga-segura hca-2 -- npx vitest run
~/bin/carga-segura hca-2-tsc -- npx tsc --noEmit
~/bin/carga-segura hca-2-lint -- npm run lint
~/bin/carga-segura hca-2-eslint -- npx eslint src/services/healthConnect.ts src/services/localHealth.ts tests/health-connect-importacion.test.ts
```

**Commit:** `feat(salud): importar los totales diarios de Health Connect a la bóveda, solo con consentimiento y con topes` -- `src/services/healthConnect.ts src/services/localHealth.ts tests/health-connect-importacion.test.ts`.

## Tarea 3: pantalla de Health Connect en «Hoy»

**Pruebas de aceptación** (crear `tests/health-connect-panel.test.tsx`, literal):

```tsx
import { afterEach, describe, expect, it, vi } from 'vitest';
import { cleanup, fireEvent, render, screen } from '@testing-library/react';
import { createElement } from 'react';
import { HealthConnectPanel } from '../src/components/HealthConnectPanel';

afterEach(cleanup);

const base = {
  disponible: true,
  conectado: false,
  ocupado: false,
  estado: null as string | null,
  conflictos: [] as { date: string; manual: number; healthConnect: number }[],
  pesoPropuesto: null as { date: string; weightKg: number } | null,
  conectar: vi.fn(),
  sincronizar: vi.fn(),
  elegir: vi.fn(),
  usarPeso: vi.fn(),
  descartarPeso: vi.fn(),
  desconectar: vi.fn(),
};

describe('panel de Health Connect', () => {
  it('fuera de la app de Android no se muestra nada', () => {
    const { container } = render(createElement(HealthConnectPanel, { ...base, disponible: false }));
    expect(container.textContent).toBe('');
  });

  it('sin conectar ofrece conectar y explica qué se lee', () => {
    render(createElement(HealthConnectPanel, base));
    fireEvent.click(screen.getByRole('button', { name: 'Conectar Health Connect' }));
    expect(base.conectar).toHaveBeenCalledOnce();
    expect(screen.getByText('Calify lee tus pasos, calorías y, si lo permites, tu peso. No escribe nada en Health Connect.')).toBeTruthy();
  });

  it('conectado permite sincronizar y desconectar, y anuncia el estado', () => {
    render(createElement(HealthConnectPanel, { ...base, conectado: true, estado: 'Importamos 3 días desde Health Connect.' }));
    fireEvent.click(screen.getByRole('button', { name: 'Sincronizar ahora' }));
    fireEvent.click(screen.getByRole('button', { name: 'Desconectar en ajustes de Health Connect' }));
    expect(base.sincronizar).toHaveBeenCalledOnce();
    expect(base.desconectar).toHaveBeenCalledOnce();
    expect(screen.getByText('Importamos 3 días desde Health Connect.').closest('[role="status"]')).not.toBeNull();
  });

  it('mientras sincroniza, el botón queda deshabilitado con aria-busy', () => {
    render(createElement(HealthConnectPanel, { ...base, conectado: true, ocupado: true }));
    const boton = screen.getByRole('button', { name: 'Sincronizando…' }) as HTMLButtonElement;
    expect(boton.disabled).toBe(true);
    expect(boton.getAttribute('aria-busy')).toBe('true');
  });

  it('un día con dos cifras pide elegir, con el texto completo en cada botón', () => {
    render(createElement(HealthConnectPanel, { ...base, conectado: true, conflictos: [{ date: '2026-12-06', manual: 9000, healthConnect: 8000 }] }));
    fireEvent.click(screen.getByRole('button', { name: 'Usar 8.000 pasos de Health Connect para el 2026-12-06' }));
    fireEvent.click(screen.getByRole('button', { name: 'Mantener 9.000 pasos anotados para el 2026-12-06' }));
    expect(base.elegir).toHaveBeenNthCalledWith(1, '2026-12-06', 'health-connect');
    expect(base.elegir).toHaveBeenNthCalledWith(2, '2026-12-06', 'manual');
  });

  it('el peso propuesto solo se guarda si la persona lo confirma', () => {
    render(createElement(HealthConnectPanel, { ...base, conectado: true, pesoPropuesto: { date: '2026-12-05', weightKg: 79.5 } }));
    expect(screen.getByText('Health Connect tiene un peso de 79,5 kg del 2026-12-05.')).toBeTruthy();
    fireEvent.click(screen.getByRole('button', { name: 'Usar este peso' }));
    fireEvent.click(screen.getByRole('button', { name: 'Descartar' }));
    expect(base.usarPeso).toHaveBeenCalledOnce();
    expect(base.descartarPeso).toHaveBeenCalledOnce();
  });

  it('AppContext importa al desbloquear en modo conectado y expone las acciones', async () => {
    const { readFile } = await import('node:fs/promises');
    const fuente = await readFile(new URL('../src/context/AppContext.tsx', import.meta.url), 'utf8');
    expect(fuente).toContain('importarDesdeHealthConnect(');
    expect(fuente).toContain('consentimientoActivo:');
    expect(fuente).toMatch(/settings\.mode!=='live'[^\n]*importarDesdeHealthConnect|importarDesdeHealthConnect[^\n]*settings\.mode!=='live'/);
    const today = await readFile(new URL('../src/components/views/Today.tsx', import.meta.url), 'utf8');
    expect(today).toContain('<HealthConnectPanel');
  });
});
```

**Código:**
- `src/components/HealthConnectPanel.tsx` (nuevo, formateado con Prettier). Es presentacional, con las props de la prueba. Si `!disponible`, devuelve `null`. Muestra:
  - un título «Health Connect»;
  - el texto de qué se lee;
  - el botón «Conectar Health Connect», o los botones «Sincronizar ahora» / «Sincronizando…» (`disabled` y `aria-busy` cuando `ocupado`) y «Desconectar en ajustes de Health Connect»;
  - un `<p role="status" className="micro muted">` **siempre montado** con `estado ?? ''`;
  - por cada conflicto, dos botones con el texto completo de la prueba (números con `toLocaleString('es-CL')`);
  - la propuesta de peso con «Usar este peso» y «Descartar» (número con `toLocaleString('es-CL', { maximumFractionDigits: 1 })`).

  Usa las clases `btn btn-primary`/`btn btn-outline` existentes. Los botones tienen área táctil ≥ 44×44 px, por la regla de terreno de la PWA móvil (clase `btn`; si mide menos, se agrega `min-height: 44px` en la hoja de estilos donde viven las clases `btn`). El color nunca es lo único que informa.
- `src/context/AppContext.tsx` (estilo denso):
  - estado `salud` con `{ disponible, conectado, ocupado, estado, conflictos, pesoPropuesto }`;
  - `const puenteSalud=useMemo(()=>puenteDeSalud(),[])`;
  - `sincronizarSalud()`, que con `settings.mode!=='live'||locked` no hace nada y si no llama a `importarDesdeHealthConnect({puente:puenteSalud,store:healthStore,hoy:todayLocal(),consentimientoActivo:async()=>(await api.consentStatus()).data?.active===true,pesos:weights})`, recarga el panel con `readDashboard` (que deja `dashRef.current` al día) y arma `conflictos` leyendo `activity:<fecha>` de cada fecha del resultado;
  - `conectarSalud()` = `requestPermissions({types:['steps','calories','weight']})` y luego `sincronizarSalud()`;
  - `elegirFuenteSalud(fecha,fuente)`, que con `escrituraEnSerie` vía una función exportada nueva `elegirFuenteGuardada(store,fecha,fuente)` en `localHealth.ts` aplica `elegirFuenteDelDia` y refresca;
  - `usarPesoSalud()` = `addWeight(pesoPropuesto.weightKg)` y limpia la propuesta;
  - `descartarPesoSalud()`;
  - `desconectarSalud()` = `puenteSalud.revoke()`.
  - Al desbloquear en `live`, un efecto llama `sincronizarSalud()` una sola vez por desbloqueo y solo si `disponible`; `disponible` se obtiene una vez con `isAvailable()`, que en la web es `false`.
  - `conectado` es true después de un `requestPermissions` con algún permiso concedido, o si una importación terminó en `'importado'`.
  - Todo lo expuesto en el `Context.Provider` (`:391`) y en su tipo.
  - Errores con el patrón `setError(...)` del archivo.
- `src/components/views/Today.tsx`: monta `<HealthConnectPanel …/>` dentro de la tarjeta de caminata, después del bloque `pedometer`, con las props desde `useApp()`.

**Rojo:**
```
~/bin/carga-segura hca-3-rojo -- npx vitest run tests/health-connect-panel.test.tsx
```

**Verificación:**
```
~/bin/carga-segura hca-3 -- npx vitest run
~/bin/carga-segura hca-3-tsc -- npx tsc --noEmit
~/bin/carga-segura hca-3-lint -- npm run lint
~/bin/carga-segura hca-3-eslint -- npx eslint src/components/HealthConnectPanel.tsx src/context/AppContext.tsx src/components/views/Today.tsx src/services/localHealth.ts tests/health-connect-panel.test.tsx
~/bin/carga-segura hca-3-build -- npm run build
```

**Commit:** `feat(salud): conectar, sincronizar y resolver dudas de Health Connect desde «Hoy»` -- `src/components/HealthConnectPanel.tsx src/context/AppContext.tsx src/components/views/Today.tsx src/services/localHealth.ts tests/health-connect-panel.test.tsx` (más la hoja de estilos si se tocó).

## Tarea 4: contenedor Capacitor Android con plugin propio de solo lectura

**Pruebas de aceptación web** (crear `tests/android-contenedor.test.ts`, literal):

```ts
import { describe, expect, it } from 'vitest';
import { readFileSync, readdirSync, statSync } from 'node:fs';
import { join } from 'node:path';
import config from '../capacitor.config';
import { cspComoMeta } from '../scripts/csp-nativo.mjs';

const manifiesto = readFileSync('android/app/src/main/AndroidManifest.xml', 'utf8');
const fuentes = (dir: string): string[] => readdirSync(dir).flatMap(f => { const p = join(dir, f); return statSync(p).isDirectory() ? fuentes(p) : [p]; });
const plugin = fuentes('android/app/src/main/java/cl/hefesto/calify/healthconnect');

describe('contenedor Android', () => {
  it('sirve la PWA empaquetada con el mismo origen que la web y sin cargar URLs remotas', () => {
    expect(config.appId).toBe('cl.hefesto.calify');
    expect(config.webDir).toBe('dist');
    expect(config.server?.androidScheme).toBe('https');
    expect(config.server?.hostname).toBe('calify.cesarbugueno.dev');
    expect(config.server?.url).toBeUndefined();
    expect(config.server?.cleartext).toBeFalsy();
    expect(config.server?.allowNavigation).toBeUndefined();
  });

  it('el manifiesto pide solo lectura de pasos, calorías y peso, sin respaldo y sin tráfico en claro', () => {
    const permisos = [...manifiesto.matchAll(/<uses-permission\s+android:name="([^"]+)"/g)].map(m => m[1]).sort();
    expect(permisos).toEqual([
      'android.permission.INTERNET',
      'android.permission.health.READ_STEPS',
      'android.permission.health.READ_TOTAL_CALORIES_BURNED',
      'android.permission.health.READ_WEIGHT',
    ]);
    expect(manifiesto).not.toMatch(/WRITE_|READ_HEART|READ_SLEEP|READ_EXERCISE|LOCATION|READ_HEALTH_DATA_IN_BACKGROUND/);
    expect(manifiesto).toContain('android:allowBackup="false"');
    expect(manifiesto).toContain('android:fullBackupContent="false"');
    expect(manifiesto).not.toContain('usesCleartextTraffic="true"');
    expect(manifiesto).toContain('<package android:name="com.google.android.apps.healthdata"');
  });

  it('declara la pantalla de justificación para Android 13 o anterior y para Android 14 o posterior', () => {
    expect(manifiesto).toContain('androidx.health.ACTION_SHOW_PERMISSIONS_RATIONALE');
    expect(manifiesto).toContain('android.intent.action.VIEW_PERMISSION_USAGE');
    expect(manifiesto).toContain('android.intent.category.HEALTH_PERMISSIONS');
    expect(manifiesto).toContain('android:permission="android.permission.START_VIEW_PERMISSION_USAGE"');
  });

  it('el código del plugin no hace red', () => {
    expect(plugin.length).toBeGreaterThan(0);
    for (const archivo of plugin) {
      expect(readFileSync(archivo, 'utf8'), archivo).not.toMatch(/java\.net|okhttp|HttpURLConnection|\bURL\(|retrofit|ktor/i);
    }
  });

  it('las dependencias nativas son solo las de Capacitor y Health Connect', () => {
    const gradle = readFileSync('android/app/build.gradle', 'utf8');
    expect(gradle).toContain('androidx.health.connect:connect-client:1.1.0');
    const externas = [...gradle.matchAll(/implementation\s+['"]([^'"]+)['"]/g)].map(m => m[1]).filter(d => !d.startsWith('androidx.') && !d.startsWith('com.capacitorjs') && !d.startsWith('org.jetbrains.kotlin'));
    expect(externas).toEqual([]);
  });

  it('la CSP de la web viaja como meta en el HTML empaquetado, sin las directivas que una meta no admite', () => {
    const headers = "/*\n  Content-Security-Policy: default-src 'self'; frame-ancestors 'none'; script-src 'self' 'sha256-abc'; report-uri /csp\n  X-Frame-Options: DENY\n";
    const html = '<!doctype html><html><head><meta charset="utf-8"><title>x</title></head><body></body></html>';
    const salida = cspComoMeta(html, headers);
    expect(salida).toContain('<meta http-equiv="Content-Security-Policy" content="default-src \'self\'; script-src \'self\' \'sha256-abc\'">');
    expect(salida.indexOf('http-equiv')).toBeLessThan(salida.indexOf('<title>'));
    expect(() => cspComoMeta(html, '/*\n  X-Frame-Options: DENY\n')).toThrow('Falta la CSP en _headers');
  });
});
```

**Pruebas de aceptación Kotlin** (crear `android/app/src/test/java/cl/hefesto/calify/healthconnect/LectorDeSaludTest.kt`, literal):

```kotlin
package cl.hefesto.calify.healthconnect

import kotlinx.coroutines.runBlocking
import org.junit.Assert.assertEquals
import org.junit.Assert.assertTrue
import org.junit.Test
import java.time.LocalDate

class LectorDeSaludTest {
    private val hoy = LocalDate.of(2026, 12, 7)

    private class FuenteFalsa(
        val dias: List<AgregadoCrudo> = emptyList(),
        val pesos: List<PesoCrudo> = emptyList(),
        val concedidos: Set<TipoDeSalud> = TipoDeSalud.entries.toSet(),
    ) : FuenteDeSalud {
        var pedidoDesde: LocalDate? = null
        var pedidoHasta: LocalDate? = null
        var leyoPesos = false
        override suspend fun permisosConcedidos(): Set<TipoDeSalud> = concedidos
        override suspend fun agregadosPorDia(desde: LocalDate, hasta: LocalDate): List<AgregadoCrudo> {
            pedidoDesde = desde; pedidoHasta = hasta; return dias
        }
        override suspend fun pesos(desde: LocalDate, hasta: LocalDate): List<PesoCrudo> { leyoPesos = true; return pesos }
    }

    @Test fun recortaLaVentanaATreintaDiasYNoPideElFuturo() = runBlocking {
        val fuente = FuenteFalsa()
        LectorDeSalud(fuente).dias(LocalDate.of(2026, 1, 1), LocalDate.of(2026, 12, 31), hoy)
        assertEquals(LocalDate.of(2026, 11, 7), fuente.pedidoDesde)
        assertEquals(hoy, fuente.pedidoHasta)
    }

    @Test fun redondeaKcalYDescartaFueraDeTope() = runBlocking {
        val fuente = FuenteFalsa(dias = listOf(
            AgregadoCrudo(LocalDate.of(2026, 12, 6), 7000L, 2100.6),
            AgregadoCrudo(LocalDate.of(2026, 12, 5), 300000L, 100.0),
            AgregadoCrudo(LocalDate.of(2026, 12, 4), 100L, 25000.0),
            AgregadoCrudo(LocalDate.of(2026, 12, 3), null, null),
        ))
        val dias = LectorDeSalud(fuente).dias(LocalDate.of(2026, 11, 7), hoy, hoy)
        assertEquals(listOf(
            DiaDeSalud("2026-12-06", 7000, 2101),
            DiaDeSalud("2026-12-04", 100, null),
            DiaDeSalud("2026-12-03", 0, null),
        ), dias)
    }

    @Test fun sinPermisoDePasosNoLeeNada() = runBlocking {
        val fuente = FuenteFalsa(dias = listOf(AgregadoCrudo(hoy, 10L, 1.0)), concedidos = setOf(TipoDeSalud.CALORIES))
        assertEquals(emptyList<DiaDeSalud>(), LectorDeSalud(fuente).dias(hoy, hoy, hoy))
        assertEquals(null, fuente.pedidoDesde)
    }

    @Test fun sinPermisoDeCaloriasLasDejaEnNull() = runBlocking {
        val fuente = FuenteFalsa(dias = listOf(AgregadoCrudo(hoy, 10L, 500.0)), concedidos = setOf(TipoDeSalud.STEPS))
        assertEquals(listOf(DiaDeSalud("2026-12-07", 10, null)), LectorDeSalud(fuente).dias(hoy, hoy, hoy))
    }

    @Test fun pesoSoloConPermisoYDentroDeRango() = runBlocking {
        val sinPermiso = FuenteFalsa(pesos = listOf(PesoCrudo(hoy, 80.0)), concedidos = setOf(TipoDeSalud.STEPS))
        assertEquals(emptyList<PesoDeSalud>(), LectorDeSalud(sinPermiso).pesos(hoy, hoy, hoy))
        assertTrue(!sinPermiso.leyoPesos)
        val conPermiso = FuenteFalsa(pesos = listOf(PesoCrudo(hoy, 80.04), PesoCrudo(hoy.minusDays(1), 5.0)))
        assertEquals(listOf(PesoDeSalud("2026-12-07", 80.0)), LectorDeSalud(conPermiso).pesos(hoy, hoy, hoy))
    }
}
```

**Código:**
- Dependencias, con Node 24 y versión exacta:
  - `npm install --save-exact @capacitor/core@9.1.0 @capacitor/android@9.1.0`;
  - `npm install --save-exact -D @capacitor/cli@9.1.0`.

  Son las únicas dependencias nuevas. Antes del commit, `npm audit --omit=dev` no tiene que sumar avisos altos nuevos respecto de la base (el informe deja la salida).
- `capacitor.config.ts` (nuevo, literal):
  ```ts
  import type { CapacitorConfig } from '@capacitor/cli';

  // Contenedor nativo de la PWA (spec Health Connect §3). Sirve la PWA empaquetada (dist/), nunca una URL remota.
  // hostname = host del sitio publicado: el WebView tiene el mismo origen que la web (cookies, CORS y gateway iguales).
  const config: CapacitorConfig = {
    appId: 'cl.hefesto.calify',
    appName: 'Calify Fit',
    webDir: 'dist',
    server: { androidScheme: 'https', hostname: 'calify.cesarbugueno.dev' },
  };

  export default config;
  ```
- `scripts/csp-nativo.mjs` (nuevo):
  - `export function cspComoMeta(html, headersTexto)` toma la `Content-Security-Policy` de `_headers`. Si no la encuentra, lanza `Error('Falta la CSP en _headers')`.
  - Quita las directivas que una `<meta>` no admite (`frame-ancestors`, `report-uri`, `report-to`, `sandbox`).
  - Inserta `<meta http-equiv="Content-Security-Policy" content="…">` justo después de `<meta charset…>` dentro de `<head>`, escapando `"` como `&quot;`.
  - Como script, aplica la función a todo `dist/**/*.html` con `dist/_headers`.
- `package.json`: script nuevo `"build:android": "npm run build && node scripts/csp-nativo.mjs && npx cap sync android"`.
- `npx cap add android` (con `dist/` construido) crea `android/`. Sobre la plantilla:
  - `android/variables.gradle`: `minSdkVersion = 28` (spec §8: la app de Health Connect exige API 28). Lo demás queda igual.
  - `android/app/build.gradle`: `implementation "androidx.health.connect:connect-client:1.1.0"`. Kotlin para el plugin: con AGP 9.4.1 el soporte de Kotlin viene integrado. Si `./gradlew` no compila los `.kt` sin plugin, se agrega `org.jetbrains.kotlin.android` en la versión que pida AGP (el mensaje de error lo dice) y se deja escrito en el informe. **No se agregan otras dependencias.**
  - `android/app/src/main/AndroidManifest.xml`:
    - `android:allowBackup="false"` y `android:fullBackupContent="false"` en `<application>`;
    - los tres `<uses-permission android:name="android.permission.health.READ_…"/>`;
    - `<queries><package android:name="com.google.android.apps.healthdata"/></queries>`;
    - la actividad `cl.hefesto.calify.healthconnect.JustificacionActivity` con `intent-filter` `androidx.health.ACTION_SHOW_PERMISSIONS_RATIONALE`;
    - un `<activity-alias android:name="VerUsoDePermisos" android:targetActivity=".healthconnect.JustificacionActivity" android:exported="true" android:permission="android.permission.START_VIEW_PERMISSION_USAGE">` con `intent-filter` `android.intent.action.VIEW_PERMISSION_USAGE` y categoría `android.intent.category.HEALTH_PERMISSIONS`.
  - `android/app/src/main/res/values/strings.xml` gana:
    - `justificacion_texto`: «Calify lee de Health Connect tus pasos, tus calorías totales del día y, si lo permites, tu peso. Los guarda cifrados en tu dispositivo y no escribe nada en Health Connect. Puedes retirar el permiso cuando quieras.»;
    - `politica_privacidad_url`: `https://calify.cesarbugueno.dev/`. César la cambia por la URL de la política publicada antes de subir a Play (spec §8): tiene que ser la misma que muestra Health Connect.
- Kotlin, paquete `cl.hefesto.calify.healthconnect` (`android/app/src/main/java/cl/hefesto/calify/healthconnect/`):
  - `Modelo.kt`: `enum class TipoDeSalud { STEPS, CALORIES, WEIGHT }` (con `fun desdeWeb(s: String): TipoDeSalud?` para `steps|calories|weight`), y las clases de datos `AgregadoCrudo(fecha: LocalDate, pasos: Long?, kcal: Double?)`, `PesoCrudo(fecha: LocalDate, kg: Double)`, `DiaDeSalud(date: String, steps: Int, kcal: Int?)` y `PesoDeSalud(date: String, weightKg: Double)`.
  - `FuenteDeSalud.kt`: la interfaz de la prueba (`permisosConcedidos`, `agregadosPorDia`, `pesos`, todas `suspend`).
  - `LectorDeSalud.kt` es la lógica pura que cubre la prueba:
    - recorta el rango a `[hoy−30, hoy]`;
    - sin `STEPS` concedido devuelve vacío y no llama a la fuente;
    - convierte `pasos` null en 0;
    - descarta un día con pasos fuera de 0..250000;
    - con kcal fuera de 0..20000, o sin `CALORIES`, deja kcal en `null`;
    - redondea kcal con `Math.round`;
    - ordena por fecha descendente;
    - los pesos se leen solo con `WEIGHT` concedido, entre 20 y 400 kg, y se redondean a 0,1.
  - `FuenteHealthConnect.kt` implementa `FuenteDeSalud` sobre `HealthConnectClient.getOrCreate(context)`:
    - `permisosConcedidos()` traduce `permissionController.getGrantedPermissions()` con `HealthPermission.getReadPermission(StepsRecord::class)` y sus equivalentes;
    - `agregadosPorDia` usa `aggregateGroupByPeriod` con `StepsRecord.COUNT_TOTAL` y `TotalCaloriesBurnedRecord.ENERGY_TOTAL` (`inKilocalories`), `TimeRangeFilter.between(LocalDateTime, LocalDateTime)` en la zona del teléfono y `Period.ofDays(1)`;
    - `pesos` usa `readRecords(ReadRecordsRequest(WeightRecord::class, …))` y toma `weight.inKilograms`;
    - no guarda nada y no registra valores en `Log`.

    El implementador confirma estas firmas en la documentación de `connect-client` 1.1.0 (https://developer.android.com/health-and-fitness/guides/health-connect/develop/aggregate-data y `read-data`). Si alguna difiere, ajusta el adaptador sin tocar `LectorDeSalud` ni su prueba.
  - `HealthConnectPlugin.kt`: `@CapacitorPlugin(name = "CalifyHealthConnect")` con los cinco métodos del puente:
    - `isAvailable` usa `HealthConnectClient.getSdkStatus(context) == HealthConnectClient.SDK_AVAILABLE`, con `reason` `no_instalado` o `actualizar` en los otros estados;
    - `requestPermissions` arma el `Intent` con `PermissionController.createRequestPermissionResultContract()` y llama a `startActivityForResult(call, intent, "permisosResultado")`, con un `@ActivityCallback`;
    - `readDailyAggregates` y `readWeights` validan `from`/`to` como `LocalDate` y rechazan con `call.reject("fechas_invalidas")`; delegan en `LectorDeSalud` dentro de una corrutina con `Dispatchers.IO` y resuelven `{ days: [...] }` / `{ weights: [...] }`;
    - `revoke` abre `HealthConnectClient.getHealthConnectManageDataIntent(context)` o, si no existe, `Intent(HealthConnectClient.ACTION_HEALTH_CONNECT_SETTINGS)`.

    Los errores se rechazan con códigos fijos (`sin_permiso`, `no_disponible`, `fallo_lectura`), sin el mensaje de la excepción.
  - `JustificacionActivity.kt`: actividad mínima (`ComponentActivity`) que muestra `justificacion_texto` y un botón «Ver la política de privacidad» que abre `politica_privacidad_url` con `Intent.ACTION_VIEW`.
  - `MainActivity` (Java, de la plantilla) registra el plugin con `registerPlugin(HealthConnectPlugin.class)` antes de `super.onCreate`.
- `src/services/healthConnect.ts`: `puenteDeSalud()` usa `Capacitor.isNativePlatform()` y `registerPlugin` de `@capacitor/core`, como dicen las Decisiones. La prueba «fuera de la app nativa…» sigue pasando en vitest, porque ahí no hay plataforma nativa.
- `.gitignore`: se respeta el `android/.gitignore` de la plantilla (build, `.gradle`, `local.properties`). No se commitean `android/app/build/`, `android/build/` ni `local.properties`.

**Rojo** (antes del código):
```
~/bin/carga-segura hca-4-rojo -- npx vitest run tests/android-contenedor.test.ts
```

**Verificación:**
```
~/bin/carga-segura hca-4 -- npx vitest run
~/bin/carga-segura hca-4-tsc -- npx tsc --noEmit
~/bin/carga-segura hca-4-lint -- npm run lint
~/bin/carga-segura hca-4-build -- bash -c "source ~/.nvm/nvm.sh && nvm use 24.22.0 >/dev/null && npm run build:android"
~/bin/carga-segura hca-4-gradle -- env JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ANDROID_HOME=/home/cesar/Android/Sdk ./android/gradlew -p android testDebugUnitTest assembleDebug lintDebug
~/bin/carga-segura hca-4-audit -- npm audit --omit=dev --audit-level=high
```

**Commit:** `feat(android): contenedor Capacitor con plugin propio que solo lee pasos, calorías y peso de Health Connect` -- `capacitor.config.ts scripts/csp-nativo.mjs package.json package-lock.json src/services/healthConnect.ts tests/android-contenedor.test.ts android/` (los archivos nuevos con `git add` antes; nunca `android/app/build`, `android/build` ni `local.properties`).

## Verificación final (la registra el arquitecto)

```
~/bin/carga-segura hca-final -- npx vitest run
~/bin/carga-segura hca-final-tsc -- npx tsc --noEmit
~/bin/carga-segura hca-final-lint -- npm run lint
~/bin/carga-segura hca-final-build -- bash -c "source ~/.nvm/nvm.sh && nvm use 24.22.0 >/dev/null && npm run build:android"
~/bin/carga-segura hca-final-gradle -- env JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64 ANDROID_HOME=/home/cesar/Android/Sdk ./android/gradlew -p android testDebugUnitTest assembleDebug lintDebug
~/bin/carga-segura hca-final-e2e -- npx playwright test
~/bin/carga-segura hca-rtf -- red-team-fuzzer --base 37d0592 .
~/bin/carga-segura hca-upd -- universal-pattern-detector --with-semgrep .
```

La CI de GitHub (`.github/workflows/ci.yml:21-24`) no corre Gradle ni Playwright. El informe de cierre se lo avisa a César.

## Fuera de alcance

- **Probar la app en un dispositivo o emulador** (iniciar sesión, conceder permisos en la hoja real de Health Connect, importar). Lo hace César, o un plan siguiente, antes de subir a Play. Ahí se confirma que `server.hostname` deja la sesión y el gateway funcionando dentro del WebView. Si no funciona, el arreglo es de ese plan.
- **Publicar en Play:** cuenta de desarrollador, firma, «Health apps declaration», Data safety, la URL definitiva de la política (`politica_privacidad_url`) y el identificador definitivo de la app (spec §8).
- **El texto nuevo del consentimiento `calify-salud`** que menciona Health Connect (D4, abogado). La app no pide un consentimiento propio de Health Connect: usa el de salud vigente.
- **Lectura en segundo plano** (`READ_HEALTH_DATA_IN_BACKGROUND`), **escritura** (`WRITE_NUTRITION`, D3) y HealthKit (D5).
- **Cuentas no migradas a la bóveda:** la PWA ya no escribe actividad por la ruta heredada. La ruta `daily-total` de la API (`hc-actividad-diaria`) queda disponible, pero este plan no la usa.
- Actualizar `docs/FUNCIONALIDADES.md:90,99,303`: se hace cuando la app se publique (spec §12).

PLAN_LISTO
