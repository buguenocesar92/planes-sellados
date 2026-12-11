# Plan `funciones-pwa` — cerrar los ❌/🟡 de frontend (Calify & Fit)

Spec: `docs/superpowers/specs/2026-11-11-calify-cierre-design.md`. Catálogo: `docs/FUNCIONALIDADES.md`. Repo:
`personal/calify-fit` (rama `main`, Astro 7 + React 19 + TS 6 + Vitest 5; código compacto en líneas largas: seguir ese estilo).
Se construye **encima** de `cifrado-local` (ya en `main`): todo dato nuevo se guarda con `secureStore.get/set`
(`src/services/secureStore.ts`); **nada** nuevo va a `localStorage`.

**Entorno:** Node del sistema 22.23.2; Astro 7 exige más. Todos los comandos con Node 24:
`npx -y node@24 ./node_modules/.bin/<bin>`. `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Commits en
español, uno por tarea, con `git commit --only -- <rutas>`, **sin** `Co-Authored-By` ni atribución a IA. Memoria
limitada: si Vitest se cae, `--pool=forks --poolOptions.forks.singleFork`.

**Contrato con el backend** (`personal/calify-fit-api`, plan `backend-api`, decisión 9): los nombres y rangos de este
plan son los del servidor y no se cambian: `JournalEntry.energy` y `JournalEntry.cravings` = entero **1–5** o `null`;
`HealthProfile.treatmentReminder` = texto de hasta **300** caracteres; `HealthProfile.consentedAt` = fecha ISO o `null`,
la pone **solo el servidor** (en el dispositivo queda `null` y se conserva tal cual si llega); `PanicEvent { id, date
(ISO 8601), trigger, durationSeconds }` con `durationSeconds` 0–86 400. La conexión con la API (CSRF, perfil, cuenta)
es del plan `modo-live`, no de este.

## Diagnóstico

- **Perfil no editable.** `src/components/App.tsx:32` muestra `<Onboarding/>` solo mientras `profile` es `null`;
  `saveProfile` (`src/context/AppContext.tsx:88`) solo se llama desde `Onboarding.tsx:15`. `Goals.tsx` no tiene
  formulario de perfil. `emptyProfile` vive en `AppContext.tsx:11` (archivo con React: no se puede probar aislado) y el
  perfil se carga sin validar (`AppContext.tsx:39`): un perfil guardado antes de este plan no tendrá los campos nuevos.
- **Estado emocional fijo.** `src/components/views/Today.tsx:17` pinta `<strong>—</strong>` siempre; `journal` existe en
  el contexto y no se usa ahí.
- **Pánico sin historial ni recordatorio.** `src/components/PanicOverlay.tsx:8` llama `api.triggerPanic`, que en demo
  termina en `src/services/mock.ts:41` y **sobrescribe** un único `lastPanic`. `PanicOverlay.tsx:6` no lee `profile`.
  `HealthProfile` (`src/types/domain.ts:5-15`) no tiene `treatmentReminder`.
- **Espacio de calma sin trampa de foco** (medido en Chromium el 2026-11-11 contra el build actual): al abrirlo el foco
  queda fuera del `role="dialog"` (`PanicOverlay.tsx:12`), `Tab` sale del diálogo y al cerrar con `Esc` el foco no
  vuelve al botón que lo abrió. Incumple WCAG 2.4.3 y la regla «lo que se abre atrapa el foco».
- **Mente sin gráficas.** `src/components/views/Mind.tsx` no importa `recharts` (sí lo hace `Goals.tsx:3`).
  `JournalEntry` (`domain.ts:18`) no tiene `energy` ni `cravings`; el diario se carga sin validar (`AppContext.tsx:40`).
  Además `Mind.tsx:12` marca el ánimo y las etiquetas elegidas **solo con color** (`mood-option selected`, `chip
  active`, sin `aria-pressed`: medido, `aria-pressed` es `null`) y conserva un texto falso desde `cifrado-local`:
  «El diario del modo demo se almacena localmente; no está cifrado».
- **Proyección sin caminatas.** `src/lib/projection.ts:2-7` solo usa el déficit; los minutos se guardan por día en
  `activity:<fecha>` (`AppContext.tsx:90`) y nadie los lee hacia atrás.
- **Álbum sin time-lapse.** `src/components/views/Nutrition.tsx:22` solo compara primera y última foto. En
  `Nutrition.tsx:19` queda otro texto falso: «En demo, esta pauta se almacena sin cifrar en este navegador».
- No hay infraestructura de pruebas de componentes (ni jsdom ni Testing Library): la lógica va a `src/lib` con tests
  unitarios; el cableado se comprueba leyendo el código fuente (como `tests/no-plaintext-health.test.ts`) y el
  comportamiento en navegador lo cubren los E2E del plan `pasos-e2e`, que usan los textos del «Contrato de UI».

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son seis funciones independientes que añaden módulos puros en
  `src/lib` (normalizar, contar, promediar, proyectar) y componentes de presentación sobre el contexto y el
  `secureStore` existentes. No hay familias de algoritmos intercambiables (un *Strategy* para la proyección sería una
  sola variante más un parámetro), ni objetos con estados que justifiquen *State* (el time-lapse es un índice y un
  booleano), ni una jerarquía que pida *Template Method*. Funciones puras y componentes simples bastan.

## Contrato de UI (lo usan los E2E de `pasos-e2e`; textos exactos, no cambiarlos)

| Dónde | Elemento | Contrato |
|---|---|---|
| Mis metas | Botón | «Editar mi perfil» (abre el editor; tras guardar el editor **sigue abierto**) |
| Editor | Etiquetas | «Cómo quieres que te llamemos», «Peso actual (kg)», «Estatura (cm)», «Meta de peso indicada por profesional (kg)», «Meta de pasos autorizada», «Déficit autorizado (kcal/día)», «Notas médicas generales (evita datos identificatorios)», «Recordatorio de mi tratamiento actual» |
| Editor | Botón y estado | «Guardar perfil»; `role="status"` con «Perfil guardado y cifrado en este dispositivo.» |
| Editor | Error | texto de `validateProfile` bajo el campo, `aria-invalid="true"` y `aria-describedby` en el campo |
| Hoy | Tarjeta | `.mini-stat` con «ESTADO EMOCIONAL»; su `<strong>` es el ánimo o «—»; si es de hoy el párrafo empieza con «Hoy» |
| Mente | Diario | deslizadores `id="energy"` «Nivel de energía» y `id="cravings"` «Intensidad de antojos», ambos `min=1 max=5`; botones de ánimo y etiquetas con `aria-pressed` |
| Mente | Pausas | `<section aria-label="Momentos de pausa">`; `data-testid="panic-week-count"` con solo el número; cada evento es un `<li>` |
| Mente | Patrones | `<section aria-label="Tus patrones">`; vacío: «Las gráficas aparecen cuando tengas al menos 3 registros.»; gráfica en un contenedor `role="img"` con `aria-label` que empieza por «Evolución de estrés, sueño, energía y antojos»; **un solo** `<details>` con `<summary>Ver los datos en tabla</summary>`; primera tabla con `<caption>` que empieza por «Registros del diario»; texto «una coincidencia no demuestra causa» |
| Espacio de calma | Recordatorio | `<h3>Tu recordatorio de tratamiento</h3>` + el texto; **no se renderiza** si el recordatorio está vacío |
| Mis metas | Proyección | `<section aria-label="Proyección ilustrativa">`; `data-testid="weeks-deficit"` y `data-testid="weeks-walks"` con solo el número (o «—»); textos «kcal por minuto» (número con coma decimal, 2 decimales) y «No es una indicación para caminar más» |
| Nutrición | Time-lapse | `role="group" aria-label="Secuencia de fotos"`; botones «Anterior», «Siguiente», «Reproducir secuencia» / «Pausar secuencia»; `input range` «Posición en la secuencia» (`min=0`, `max=n-1`); `select` «Velocidad» con valores `slow`, `normal`, `fast`; `data-testid="timelapse-status"` con «Foto i de n · etiqueta · fecha» |

## Tarea 1 — Perfil editable después de la bienvenida

**Archivos:** `src/types/domain.ts`, `src/lib/profile.ts` (nuevo), `src/components/ProfileEditor.tsx` (nuevo),
`src/context/AppContext.tsx`, `src/components/views/Goals.tsx`, `src/styles/global.css`, `tests/profile.test.ts`
(nuevo, exacto), `tests/funciones-cableado.test.ts` (nuevo: en esta tarea solo el bloque «cableado T1» del anexo).

**Contrato:**

```ts
// src/types/domain.ts — HealthProfile gana dos campos (después de medicalNotes)
treatmentReminder: string;          // hasta 300 caracteres, lo escribe la persona
consentedAt: string | null;         // lo fija el servidor; en el dispositivo nace null y nunca se edita

// src/lib/profile.ts
export const TREATMENT_REMINDER_MAX = 300;
export const MEDICAL_NOTES_MAX = 2000;
export const emptyProfile: HealthProfile;                       // se MUEVE aquí desde AppContext (que lo re-exporta)
export function normalizeProfile(raw: unknown): HealthProfile | null;
export type ProfileErrors = Partial<Record<keyof HealthProfile, string>>;
export function validateProfile(p: HealthProfile): ProfileErrors;
```

- `normalizeProfile`: `null` si `raw` no es un objeto o `displayName` no es un texto con contenido. Si lo es: recorta
  `displayName`; los cinco numéricos quedan como número finito o `null` (un texto `'165'` es `null`: no se adivina);
  cada restricción conserva su booleano y, si falta o no es booleano, toma el valor de `emptyProfile`; `medicalNotes`
  y `treatmentReminder` texto o `''`, recortados a sus topes; `consentedAt` texto no vacío o `null`;
  `acceptedDisclaimer` solo `true` si es exactamente `true`.
- `validateProfile`: mensajes exactos del test. Rangos (subconjunto de los del servidor): nombre 1–100, peso y meta
  20–400, estatura 80–250, pasos entero 1–50 000, déficit 1–2 000, recordatorio ≤300, notas ≤2 000. `null` es válido.
- `AppContext.tsx`: `emptyProfile` se importa de `lib/profile` y se re-exporta; en `unlock` el perfil leído pasa por
  `normalizeProfile` (`:39`). `saveProfile` no cambia de firma.
- `ProfileEditor.tsx`: formulario con borrador local iniciado en el perfil actual; `onSubmit` → `validateProfile`; con
  errores no guarda, los muestra y enfoca el primer campo inválido; sin errores → `saveProfile({...borrador,
  acceptedDisclaimer: profile.acceptedDisclaimer, consentedAt: profile.consentedAt})`. Incluye las seis restricciones
  (mismas etiquetas que `Onboarding.tsx:13`) y el recordatorio (`<textarea maxLength={300}>` con contador
  «n / 300» y la ayuda «Escríbelo con tus palabras a partir de lo que te indicó tu equipo médico. Aparecerá en tu
  espacio de calma.»). Aviso fijo: «La app no prescribe: anota solo lo que ya te indicó un profesional.»
- `Goals.tsx`: panel «Mi perfil y metas autorizadas» antes de «Sincronización y privacidad», con resumen y el botón
  «Editar mi perfil» (`aria-expanded`, `aria-controls`).
- Todo texto del perfil se pinta como texto de React (nunca `dangerouslySetInnerHTML`).

**Test de aceptación (escribir primero, exacto):** `tests/profile.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { emptyProfile, normalizeProfile, validateProfile, TREATMENT_REMINDER_MAX, MEDICAL_NOTES_MAX } from '../src/lib/profile';

const legacy = {
  displayName: 'Ana', heightCm: 165, currentWeightKg: 82.5, targetWeightKg: 75,
  clinicianApprovedDeficitKcal: 300, clinicianStepTarget: 4000, medicalNotes: 'solo caminata',
  medicalRestrictions: { lowImpactOnly: true, avoidHighIntensity: true, avoidLifting: false, dietaryPlan: true, avoidAlcohol: true, avoidBread: false },
  acceptedDisclaimer: true,
};

describe('normalizeProfile', () => {
  it('completa un perfil antiguo sin treatmentReminder ni consentedAt y no pierde ningún dato', () => {
    expect(normalizeProfile(legacy)).toEqual({ ...legacy, treatmentReminder: '', consentedAt: null });
    expect(normalizeProfile({ ...legacy, treatmentReminder: 'Pellet disuasivo activo', consentedAt: '2026-11-11T15:00:00+00:00' })).toMatchObject({ treatmentReminder: 'Pellet disuasivo activo', consentedAt: '2026-11-11T15:00:00+00:00' });
  });
  it('devuelve null si no hay un perfil utilizable', () => {
    for (const raw of [null, undefined, 'x', 7, [], {}, { displayName: 3 }, { displayName: '   ' }]) expect(normalizeProfile(raw)).toBeNull();
  });
  it('sanea tipos sin inventar datos de salud', () => {
    const p = normalizeProfile({ displayName: '  Ana  ', heightCm: '165', currentWeightKg: Number.NaN, medicalRestrictions: { avoidBread: false, avoidLifting: 'no' }, treatmentReminder: 'x'.repeat(400), medicalNotes: 9, consentedAt: 12345 });
    expect(p).toEqual({
      ...emptyProfile, displayName: 'Ana', heightCm: null, currentWeightKg: null,
      medicalRestrictions: { ...emptyProfile.medicalRestrictions, avoidBread: false },
      treatmentReminder: 'x'.repeat(TREATMENT_REMINDER_MAX), medicalNotes: '',
    });
  });
  it('el perfil vacío trae el recordatorio vacío y sin consentimiento; los topes son los del backend', () => {
    expect(emptyProfile.treatmentReminder).toBe('');
    expect(emptyProfile.consentedAt).toBeNull();
    expect(TREATMENT_REMINDER_MAX).toBe(300);
    expect(MEDICAL_NOTES_MAX).toBe(2000);
  });
});

describe('validateProfile', () => {
  const ok = { ...emptyProfile, displayName: 'Ana', acceptedDisclaimer: true };
  it('un perfil mínimo (solo nombre) es válido', () => { expect(validateProfile(ok)).toEqual({}); });
  it('acepta los valores límite', () => {
    expect(validateProfile({ ...ok, currentWeightKg: 20, targetWeightKg: 400, heightCm: 80, clinicianStepTarget: 50000, clinicianApprovedDeficitKcal: 2000, treatmentReminder: 'x'.repeat(300), medicalNotes: 'x'.repeat(2000), displayName: 'x'.repeat(100) })).toEqual({});
  });
  it('explica cada error en texto', () => {
    expect(validateProfile({ ...ok, displayName: '  ', currentWeightKg: 19.9, targetWeightKg: 401, heightCm: 251, clinicianStepTarget: 0, clinicianApprovedDeficitKcal: 2001, treatmentReminder: 'x'.repeat(301), medicalNotes: 'x'.repeat(2001) })).toEqual({
      displayName: 'Indica cómo quieres que te llamemos.',
      currentWeightKg: 'El peso debe estar entre 20 y 400 kg.',
      targetWeightKg: 'La meta de peso debe estar entre 20 y 400 kg.',
      heightCm: 'La estatura debe estar entre 80 y 250 cm.',
      clinicianStepTarget: 'La meta de pasos debe ser un número entero entre 1 y 50.000.',
      clinicianApprovedDeficitKcal: 'El déficit autorizado debe estar entre 1 y 2.000 kcal por día.',
      treatmentReminder: 'El recordatorio admite hasta 300 caracteres.',
      medicalNotes: 'Las notas médicas admiten hasta 2.000 caracteres.',
    });
  });
  it('el nombre admite hasta 100 caracteres', () => {
    expect(validateProfile({ ...ok, displayName: 'x'.repeat(101) })).toEqual({ displayName: 'El nombre admite hasta 100 caracteres.' });
  });
  it('la meta de pasos debe ser entera', () => {
    expect(validateProfile({ ...ok, clinicianStepTarget: 4000.5 })).toHaveProperty('clinicianStepTarget');
  });
});
```

**Verificación:**
- `bash $S/verificar.sh funciones-pwa 1 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/profile.test.ts tests/funciones-cableado.test.ts'`
- `bash $S/verificar.sh funciones-pwa 1 'npx -y node@24 ./node_modules/.bin/vitest run tests/profile.test.ts tests/funciones-cableado.test.ts'` → 9 + 1 tests pasan.
- `bash $S/verificar.sh funciones-pwa 1 'npx -y node@24 ./node_modules/.bin/astro check && npx -y node@24 ./node_modules/.bin/tsc --noEmit'` → 0 errores.

**Criterios:** un perfil guardado antes de este plan abre sin errores y sin perder datos; el editor valida con texto y
`aria-invalid`; `docs/FUNCIONALIDADES.md` §3.1 deja de decir que el perfil no se puede editar.

## Tarea 2 — Diario con energía y antojos; «Estado emocional» real en Hoy

**Archivos:** `src/types/domain.ts`, `src/lib/journal.ts` (nuevo), `src/context/AppContext.tsx`,
`src/components/views/Mind.tsx`, `src/components/views/Today.tsx`, `tests/journal.test.ts` (nuevo, exacto),
`tests/funciones-cableado.test.ts` (añadir el bloque «cableado T2»).

**Contrato:**

```ts
// src/types/domain.ts — JournalEntry gana (al final)
energy: number | null;    // 1–5; null en entradas anteriores a este plan
cravings: number | null;  // 1–5 (1 = sin antojos, 5 = muy intensos); null en entradas anteriores

// src/lib/journal.ts
export const MOODS: Mood[];   // ['Calma','Bien','Cansancio','Ansiedad','Motivación'] (Mind.tsx lo importa de aquí)
export function normalizeJournal(raw: unknown): JournalEntry[];
export function latestEntry(journal: JournalEntry[]): JournalEntry | null;
export interface EmotionalSummary { mood: Mood; date: string; isToday: boolean; stress: number; sleep: number }
export function emotionalSummary(journal: JournalEntry[], today: string): EmotionalSummary | null;
```

- `normalizeJournal` (migración tolerante): lo que no es arreglo → `[]`. Una entrada se conserva solo si tiene `date`
  `AAAA-MM-DD…` (se recorta a 10), `stress` y `sleep` numéricos finitos y `mood` válido; `stress`/`sleep` se redondean
  y acotan a 1–5; `energy` y `cravings`: número finito → redondeado y acotado a 1–5, cualquier otra cosa → **`null`
  (nunca se inventa un valor)**; `tags` solo textos; `note` texto ≤600 o `''`; `id` texto o `legacy-<fecha>`. Devuelve
  orden ascendente por fecha. No reescribe el almacén: la entrada vieja se normaliza al leer y se guarda con el
  formato nuevo la próxima vez que se guarde el diario.
- `latestEntry`: la de fecha mayor; con fechas iguales, la última del arreglo.
- `AppContext.tsx`: en `unlock`, `normalizeJournal(...)` sobre lo leído (`:40`). `saveJournal` no cambia de firma (el
  tipo `Omit<JournalEntry,'id'|'date'>` ya incluye los campos nuevos).
- `Mind.tsx`: dos deslizadores nuevos con el mismo marcado que los existentes: «Nivel de energía» (`id="energy"`,
  1–5, extremos «Muy baja» / «Alta», inicial 3) e «Intensidad de antojos» (`id="cravings"`, 1–5, extremos «Sin
  antojos» / «Muy intensos», inicial 1). Botones de ánimo y de etiqueta con `aria-pressed={…}`. El historial añade
  «· Energía n/5 · Antojos n/5» solo si no son `null`. Reemplazar el texto falso por «Tu diario se guarda cifrado en
  este dispositivo.»
- `Today.tsx:17`: `const estado = emotionalSummary(journal, dashboard.date)`; `<strong>{estado?.mood ?? '—'}</strong>`;
  párrafo: de hoy → «Hoy · Estrés n/5 · Sueño n/5»; de otro día → «Último registro: {fmtDate}»; sin diario → nada.
  El enlace dice «Actualizar mi estado» si hay registro de hoy, «Registrar mi estado» si no.

**Test de aceptación (escribir primero, exacto):** `tests/journal.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { normalizeJournal, latestEntry, emotionalSummary } from '../src/lib/journal';

const old = { id: 'a', date: '2026-11-09', stress: 4, sleep: 2, mood: 'Ansiedad', tags: ['#ansiedad_noche'], note: 'noche difícil' };

describe('normalizeJournal (migración tolerante)', () => {
  it('una entrada antigua queda con energy y cravings en null, sin inventar valores', () => {
    expect(normalizeJournal([old])).toEqual([{ ...old, energy: null, cravings: null }]);
  });
  it('conserva y acota los campos nuevos al rango 1–5 del backend', () => {
    const [e] = normalizeJournal([{ ...old, energy: 9, cravings: -3 }]);
    expect(e).toMatchObject({ energy: 5, cravings: 1 });
    const [f] = normalizeJournal([{ ...old, energy: 2.4, cravings: 3.6 }]);
    expect(f).toMatchObject({ energy: 2, cravings: 4 });
    const [g] = normalizeJournal([{ ...old, energy: '3', cravings: Number.NaN }]);
    expect(g).toMatchObject({ energy: null, cravings: null });
  });
  it('descarta lo que no es una entrada válida y no falla con basura', () => {
    expect(normalizeJournal(null)).toEqual([]);
    expect(normalizeJournal({ a: 1 })).toEqual([]);
    expect(normalizeJournal([null, 3, 'x', {}, { ...old, date: 'ayer' }, { ...old, mood: 'Euforia' }, { ...old, stress: 'alto' }, { ...old, sleep: undefined }])).toEqual([]);
  });
  it('sanea etiquetas, nota e id, y ordena por fecha ascendente', () => {
    const r = normalizeJournal([
      { date: '2026-11-11', stress: 7, sleep: 0, mood: 'Bien', tags: ['#gratitud', 5, null], note: 'x'.repeat(700) },
      { ...old, tags: 'no-lista', note: 12 },
    ]);
    expect(r.map(e => e.date)).toEqual(['2026-11-09', '2026-11-11']);
    expect(r[0]).toMatchObject({ id: 'a', tags: [], note: '' });
    expect(r[1]).toMatchObject({ id: 'legacy-2026-11-11', stress: 5, sleep: 1, tags: ['#gratitud'] });
    expect(r[1]?.note).toHaveLength(600);
  });
});

describe('estado emocional de Hoy', () => {
  const journal = normalizeJournal([
    { ...old, id: 'b', date: '2026-11-10', mood: 'Bien', stress: 2, sleep: 4 },
    old,
  ]);
  it('sin diario no hay estado', () => {
    expect(latestEntry([])).toBeNull();
    expect(emotionalSummary([], '2026-11-11')).toBeNull();
  });
  it('toma la entrada de fecha más reciente aunque el arreglo venga desordenado', () => {
    expect(latestEntry([...journal].reverse())?.id).toBe('b');
  });
  it('resume el último ánimo real y dice si es de hoy', () => {
    expect(emotionalSummary(journal, '2026-11-11')).toEqual({ mood: 'Bien', date: '2026-11-10', isToday: false, stress: 2, sleep: 4 });
    expect(emotionalSummary(journal, '2026-11-10')).toMatchObject({ mood: 'Bien', isToday: true });
  });
});
```

**Verificación:**
- `bash $S/verificar.sh funciones-pwa 2 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/journal.test.ts'`
- `bash $S/verificar.sh funciones-pwa 2 'npx -y node@24 ./node_modules/.bin/vitest run tests/journal.test.ts tests/funciones-cableado.test.ts'` → 7 + 3 tests pasan.

**Criterios:** un diario guardado antes de este plan se ve completo, con energía y antojos vacíos; Hoy muestra el
ánimo real; `docs/FUNCIONALIDADES.md` §3.3 y §3.7 actualizados.

## Tarea 3 — Historial de momentos de pausa y recordatorio de tratamiento en el espacio de calma

**Archivos:** `src/lib/panic.ts` (nuevo), `src/lib/focusTrap.ts` (nuevo), `src/context/AppContext.tsx`,
`src/components/PanicOverlay.tsx`, `src/components/views/Mind.tsx`, `src/styles/global.css`, `tests/panic.test.ts`
(nuevo, exacto), `tests/funciones-cableado.test.ts` (añadir «cableado T3»).

**Contrato:**

```ts
// src/lib/panic.ts — PanicEvent (domain.ts:24) NO cambia: { id, date (ISO 8601), trigger, durationSeconds }
export const PANIC_HISTORY_MAX = 500;
export function normalizePanicEvents(raw: unknown): PanicEvent[];        // descarta basura, duración 0–86 400, orden por fecha
export function addPanicEvent(events: PanicEvent[], event: PanicEvent): PanicEvent[];   // sin mutar; últimos 500
export function setPanicDuration(events: PanicEvent[], id: string, seconds: number): PanicEvent[];
export function localDay(date: string): string;                          // 'AAAA-MM-DD' local de un ISO (o el día tal cual)
export function weekStart(day: string): string;                          // lunes de esa semana
export function weeklyPanicCounts(events: PanicEvent[], today: string, weeks?: number): { weekStart: string; count: number }[]; // 8 por omisión, de la más antigua a la actual, con ceros
export function panicCountThisWeek(events: PanicEvent[], today: string): number;
// src/lib/focusTrap.ts
export function nextFocusIndex(current: number, total: number, shift: boolean): number;

// AppContext (añadir al valor del contexto)
panicEvents: PanicEvent[];
logPanic: (trigger: string) => string;                    // crea el evento (durationSeconds 0), lo guarda y devuelve su id
finishPanic: (id: string, durationSeconds: number) => void;
```

- Almacén: clave `panicEvents` en `secureStore`. En `unlock`: `normalizePanicEvents(await secureStore.get('panicEvents',
  null))`; si no existe y hay un `lastPanic` heredado (`mock.ts:41`), se siembra con ese único evento. `lockNow` y
  `eraseDemo` vacían `panicEvents` de memoria.
- `logPanic`: `{ id: uid(), date: new Date().toISOString(), trigger, durationSeconds: 0 }` → `addPanicEvent` →
  `persist('panicEvents', …)`. `finishPanic`: `setPanicDuration` → `persist`; en modo `live` además
  `void api.triggerPanic(trigger, durationSeconds).catch(() => {})` (un solo aviso al servidor, al cerrar; la firma de
  `api.triggerPanic` gana el segundo parámetro opcional `durationSeconds`, que en `live` viaja como
  `duration_seconds`). En demo **no** se llama a la API: el historial cifrado es la fuente.
- `PanicOverlay.tsx`: al montar `logPanic('ansiedad / antojo')` (una vez); al cerrar (X o `Esc`)
  `finishPanic(id, 60 - time)`. **Foco:** al abrir, guardar `document.activeElement` y enfocar el botón de cerrar;
  `Tab`/`Shift+Tab` recorren solo los enfocables del diálogo usando `nextFocusIndex`; al cerrar, devolver el foco al
  elemento guardado. **Recordatorio:** si `profile.treatmentReminder.trim()` no está vacío, bajo las alternativas:
  `<aside className="panic-reminder" aria-labelledby="panic-reminder-title"><h3 id="panic-reminder-title">Tu
  recordatorio de tratamiento</h3><p>{texto}</p><small>Lo escribiste tú a partir de la indicación de tu equipo
  médico.</small></aside>`; vacío → no se renderiza nada (en un momento de angustia no se pide configurar).
- `Mind.tsx`: `<Panel aria-label="Momentos de pausa">` con: «Esta semana» + número (`data-testid`), tabla de las
  últimas 8 semanas («Semana del {fmtDate}» / cantidad, `<caption>`), lista `<ul>` de los últimos 10 eventos, más
  reciente primero («{fecha} · {hora local HH:MM} · {n} s de respiración»). Texto fijo: «Pedir una pausa es cuidarte.
  Este registro es solo tuyo; puedes mostrárselo a tu equipo si te ayuda.» Sin eventos: «Aún no has usado tu espacio
  de calma.» Sin colores de alarma ni lenguaje de fracaso.

**Test de aceptación (escribir primero, exacto):** `tests/panic.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { normalizePanicEvents, addPanicEvent, setPanicDuration, localDay, weekStart, weeklyPanicCounts, panicCountThisWeek, PANIC_HISTORY_MAX } from '../src/lib/panic';
import { nextFocusIndex } from '../src/lib/focusTrap';

/** `date` es ISO 8601 (igual que `GET /panic/events`). Mediodía UTC: mismo día local en cualquier zona de −11 a +11. */
const ev = (id: string, day: string, durationSeconds = 60) => ({ id, date: `${day}T12:00:00.000Z`, trigger: 'ansiedad / antojo', durationSeconds });

describe('historial de momentos de pausa', () => {
  it('normaliza: descarta basura, acota la duración y ordena por fecha', () => {
    const r = normalizePanicEvents([ev('b', '2026-11-10'), null, 'x', { id: 'z' }, { id: 'y', date: 'ayer' }, { id: 'a', date: '2026-11-09T12:00:00.000Z', trigger: 9, durationSeconds: -5, extra: 'se descarta' }]);
    expect(r).toEqual([
      { id: 'a', date: '2026-11-09T12:00:00.000Z', trigger: 'ansiedad / antojo', durationSeconds: 0 },
      ev('b', '2026-11-10'),
    ]);
    expect(normalizePanicEvents(undefined)).toEqual([]);
    expect(normalizePanicEvents([{ ...ev('c', '2026-11-10'), durationSeconds: 999999 }])[0]?.durationSeconds).toBe(86400);
  });
  it('agrega sin mutar y conserva solo los últimos 500', () => {
    const base = [ev('a', '2026-11-09')];
    const next = addPanicEvent(base, ev('b', '2026-11-10', 0));
    expect(base).toHaveLength(1);
    expect(next.map(e => e.id)).toEqual(['a', 'b']);
    let many = [] as ReturnType<typeof normalizePanicEvents>;
    for (let i = 0; i < PANIC_HISTORY_MAX + 5; i++) many = addPanicEvent(many, ev(`e${i}`, '2026-11-10'));
    expect(many).toHaveLength(500);
    expect(many[0]?.id).toBe('e5');
  });
  it('fija la duración, acotada entre 0 y 86 400 s, solo en el evento indicado', () => {
    const list = [ev('a', '2026-11-09', 0), ev('b', '2026-11-10', 0)];
    expect(setPanicDuration(list, 'b', 42.4).map(e => e.durationSeconds)).toEqual([0, 42]);
    expect(setPanicDuration(list, 'a', 999999)[0]?.durationSeconds).toBe(86400);
    expect(setPanicDuration(list, 'a', -3)[0]?.durationSeconds).toBe(0);
    expect(setPanicDuration(list, 'no-existe', 10)).toEqual(list);
  });
  it('obtiene el día local de una fecha ISO o de un día suelto', () => {
    expect(localDay('2026-11-11')).toBe('2026-11-11');
    expect(localDay('2026-11-11T12:00:00.000Z')).toBe('2026-11-11');
    expect(localDay('2026-11-11T12:00:00+00:00')).toBe('2026-11-11');
  });
  it('la semana empieza el lunes', () => {
    expect(weekStart('2026-11-11')).toBe('2026-11-09'); // miércoles
    expect(weekStart('2026-11-09')).toBe('2026-11-09'); // lunes
    expect(weekStart('2026-11-08')).toBe('2026-11-02'); // domingo
    expect(weekStart('2026-03-01')).toBe('2026-02-23'); // cruza de mes
  });
  it('cuenta por semana, con las semanas vacías en 0 y sin eventos futuros ni fuera de ventana', () => {
    const list = [ev('1', '2026-09-01'), ev('2', '2026-10-26'), ev('3', '2026-11-08'), ev('4', '2026-11-09'), ev('5', '2026-11-11'), ev('6', '2026-11-12')];
    expect(weeklyPanicCounts(list, '2026-11-11', 4)).toEqual([
      { weekStart: '2026-10-19', count: 0 },
      { weekStart: '2026-10-26', count: 1 },
      { weekStart: '2026-11-02', count: 1 },
      { weekStart: '2026-11-09', count: 2 },
    ]);
    expect(weeklyPanicCounts(list, '2026-11-11')).toHaveLength(8);
    expect(panicCountThisWeek(list, '2026-11-11')).toBe(2);
    expect(panicCountThisWeek([], '2026-11-11')).toBe(0);
  });
});

describe('trampa de foco del espacio de calma', () => {
  it('Tab avanza y vuelve al inicio; Shift+Tab retrocede y vuelve al final', () => {
    expect(nextFocusIndex(0, 4, false)).toBe(1);
    expect(nextFocusIndex(3, 4, false)).toBe(0);
    expect(nextFocusIndex(0, 4, true)).toBe(3);
    expect(nextFocusIndex(2, 4, true)).toBe(1);
  });
  it('si el foco está fuera del diálogo entra por el primero o el último', () => {
    expect(nextFocusIndex(-1, 4, false)).toBe(0);
    expect(nextFocusIndex(-1, 4, true)).toBe(3);
  });
  it('sin elementos enfocables devuelve -1', () => { expect(nextFocusIndex(0, 0, false)).toBe(-1); });
});
```

**Verificación:**
- `bash $S/verificar.sh funciones-pwa 3 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/panic.test.ts'`
- `bash $S/verificar.sh funciones-pwa 3 'npx -y node@24 ./node_modules/.bin/vitest run tests/panic.test.ts tests/funciones-cableado.test.ts tests/no-plaintext-health.test.ts'` → 9 + 4 + 3 tests pasan.

**Criterios:** cada apertura queda en el historial cifrado; el recordatorio aparece solo si existe; el diálogo
atrapa y devuelve el foco; `docs/FUNCIONALIDADES.md` §3.4 actualizado (los dos ❌ pasan a ✅).

## Tarea 4 — Gráficas de Mente: estrés y sueño contra antojos y energía

**Archivos:** `src/lib/correlations.ts` (nuevo), `src/components/MindCharts.tsx` (nuevo),
`src/components/views/Mind.tsx`, `src/styles/global.css`, `tests/correlations.test.ts` (nuevo, exacto),
`tests/funciones-cableado.test.ts` (añadir «cableado T4»).

**Contrato:**

```ts
export const MIN_ENTRIES_FOR_CHARTS = 3;
export interface JournalPoint { date: string; stress: number; sleep: number; energy: number | null; cravings: number | null }
export function journalSeries(journal: JournalEntry[], today: string, days?: number): JournalPoint[]; // ventana de 30 días que termina hoy, ascendente
export interface LevelAverage { level: number; n: number; average: number | null }
export function averageByLevel(journal: JournalEntry[], by: 'stress' | 'sleep', metric: 'energy' | 'cravings'): LevelAverage[]; // niveles 1..5; ignora null; 2 decimales
```

- `MindCharts.tsx` (recharts, ya instalado; mismo estilo que `Goals.tsx:27`), dentro de `<Panel aria-label="Tus
  patrones">`. Con menos de 3 puntos en `journalSeries`: solo el texto del contrato. Con 3 o más:
  1. Línea temporal de los cuatro valores (escala fija 1–5). `null` no se dibuja (`connectNulls={false}`).
  2. Barras «Antojos promedio según tu nivel de estrés» (`averageByLevel(journal,'stress','cravings')`).
  3. Barras «Energía promedio según tu calidad de sueño» (`averageByLevel(journal,'sleep','energy')`).
  Cada gráfica: contenedor con alto fijo (clase `chart-wrap` existente: sin CLS), `role="img"` y `aria-label`
  descriptivo; `accessibilityLayer={false}` (el SVG no debe ser enfocable dentro de un `role="img"`) e
  `isAnimationActive={false}` en cada serie. **El color no es el único portador:** cada línea tiene trazo distinto
  (continua, `6 4`, `2 4`, `10 4 2 4`) y marcador distinto, y leyenda con texto; las barras llevan el valor como
  etiqueta. Colores con contraste ≥3:1 sobre `--panel` (#11131c): `#10B981`, `#F59E0B`, `#60A5FA`, `#FB7185`.
- **Alternativa accesible:** un único `<details>` con tres `<table>` (`<caption>`, `<th scope="col">`): «Registros
  del diario (últimos 30 días)» con una fila por día (fecha, estrés, sueño, energía, antojos; `null` = «sin dato») y
  las dos de promedios (nivel, promedio, n.º de registros; sin datos = «sin registros»).
- Texto fijo visible: «Son tus propios registros. Sirven para conversar con tu equipo; una coincidencia no demuestra
  causa.» La app no interpreta ni aconseja a partir de las gráficas.

**Test de aceptación (escribir primero, exacto):** `tests/correlations.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { journalSeries, averageByLevel, MIN_ENTRIES_FOR_CHARTS } from '../src/lib/correlations';
import type { JournalEntry } from '../src/types/domain';

const e = (date: string, stress: number, sleep: number, energy: number | null, cravings: number | null): JournalEntry =>
  ({ id: date, date, stress, sleep, mood: 'Bien', tags: [], note: '', energy, cravings });

const journal = [
  e('2026-11-04', 1, 2, 2, 1),
  e('2026-11-06', 1, 2, 3, 2),
  e('2026-11-08', 4, 5, 5, 5),
  e('2026-11-10', 4, 3, null, null),
  e('2026-11-11', 5, 3, 1, 4),
  e('2026-11-12', 2, 2, 2, 2),
];

describe('series del diario para las gráficas de Mente', () => {
  it('toma solo la ventana de días que termina hoy, en orden ascendente', () => {
    const s = journalSeries([...journal].reverse(), '2026-11-11', 7);
    expect(s.map(p => p.date)).toEqual(['2026-11-06', '2026-11-08', '2026-11-10', '2026-11-11']);
    expect(s[0]).toEqual({ date: '2026-11-06', stress: 1, sleep: 2, energy: 3, cravings: 2 });
  });
  it('las entradas antiguas conservan null en energía y antojos (no se grafican como 0)', () => {
    expect(journalSeries(journal, '2026-11-11', 7)[2]).toEqual({ date: '2026-11-10', stress: 4, sleep: 3, energy: null, cravings: null });
  });
  it('por defecto la ventana es de 30 días', () => {
    expect(journalSeries(journal, '2026-11-11').map(p => p.date)).toEqual(['2026-11-04', '2026-11-06', '2026-11-08', '2026-11-10', '2026-11-11']);
    expect(journalSeries([], '2026-11-11')).toEqual([]);
  });
});

describe('promedios cruzados', () => {
  it('antojos promedio por nivel de estrés: ignora null y marca niveles sin datos', () => {
    expect(averageByLevel(journal.slice(0, 5), 'stress', 'cravings')).toEqual([
      { level: 1, n: 2, average: 1.5 },
      { level: 2, n: 0, average: null },
      { level: 3, n: 0, average: null },
      { level: 4, n: 1, average: 5 },
      { level: 5, n: 1, average: 4 },
    ]);
  });
  it('energía promedio por calidad de sueño, con dos decimales', () => {
    const r = averageByLevel(journal.slice(0, 5), 'sleep', 'energy');
    expect(r[1]).toEqual({ level: 2, n: 2, average: 2.5 });
    expect(r[2]).toEqual({ level: 3, n: 1, average: 1 });
    expect(r[4]).toEqual({ level: 5, n: 1, average: 5 });
    expect(averageByLevel([e('a', 3, 3, 1, 1), e('b', 3, 3, 2, 1), e('c', 3, 3, 2, 1)], 'stress', 'energy')[2]).toEqual({ level: 3, n: 3, average: 1.67 });
  });
  it('exige al menos 3 registros con datos para graficar', () => { expect(MIN_ENTRIES_FOR_CHARTS).toBe(3); });
});
```

**Verificación:**
- `bash $S/verificar.sh funciones-pwa 4 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/correlations.test.ts'`
- `bash $S/verificar.sh funciones-pwa 4 'npx -y node@24 ./node_modules/.bin/vitest run tests/correlations.test.ts tests/funciones-cableado.test.ts'` → 6 + 5 tests pasan.

**Criterios:** entradas antiguas no aparecen como 0; la tabla dice lo mismo que la gráfica;
`docs/FUNCIONALIDADES.md` §3.7 actualizado.

## Tarea 5 — Caminatas en la proyección de peso

**Archivos:** `src/lib/projection.ts`, `src/context/AppContext.tsx`, `src/components/views/Goals.tsx`,
`tests/projection-walks.test.ts` (nuevo, exacto; `tests/projection.test.ts` no se toca),
`tests/funciones-cableado.test.ts` (añadir «cableado T5»).

**Contrato** (se añade a `projection.ts`; `projectWeeks` no cambia):

```ts
export const KCAL_PER_KG = 7700;      // la simplificación que ya usa projectWeeks
/** MET de caminar despacio (~3 km/h, valor de referencia del Compendium of Physical Activities). Es un supuesto
 *  general de población, NO una medición de la persona ni una indicación de intensidad. */
export const SLOW_WALK_MET = 2.8;
/** kcal NETAS por minuto = (MET − 1) × 3,5 × kg / 200, a 2 decimales. Se resta 1 MET (el gasto en reposo) porque
 *  solo el gasto adicional suma al déficit. null si el peso no está entre 20 y 400 kg o MET ≤ 1. */
export function estimateWalkKcalPerMinute(weightKg: number | null, met?: number): number | null;
/** Promedio diario de minutos en la ventana de `days` días que termina hoy (14 por omisión). Los días sin registro
 *  cuentan 0; valores inválidos o negativos se ignoran; tope 1 440 por día. Un decimal. */
export function averageWalkMinutes(byDate: Record<string, number>, today: string, days?: number): number;
export interface WalkProjection { weeksDeficitOnly: number; weeksWithWalks: number; walkKcalPerDay: number }
/** null en los mismos casos que projectWeeks: sin déficit autorizado NO hay proyección, haya o no caminatas.
 *  kcalPerMinute es un parámetro explícito: quien llama decide y muestra el supuesto. */
export function projectWeeksWithWalks(current: number | null, target: number | null, clinicianDeficit: number | null, walk: { avgMinutesPerDay: number; kcalPerMinute: number }): WalkProjection | null;
```

- `walkKcalPerDay = round(min(1440, max(0, minutos)) × min(15, max(0, kcal)))`; no finito → 0.
  `weeksWithWalks = ⌈(current − target) × 7700 / ((déficit + walkKcalPerDay) × 7)⌉`.
- `AppContext.tsx`: nuevo `walkMinutesByDate: Record<string, number>`; en `unlock` se arma con
  `secureStore.keys()` filtrando `activity:` y leyendo cada registro; `recordWalk` (`:90`) actualiza la fecha de hoy;
  `lockNow`/`eraseDemo` lo vacían.
- `Goals.tsx`: `<Panel aria-label="Proyección ilustrativa">` bajo los indicadores: «Solo con el déficit autorizado:
  {n} semanas» y «Con tus caminatas registradas: {m} semanas», y el detalle «Promedio de los últimos 14 días:
  {x} min por día · supuesto: {k} kcal por minuto de caminata suave (estimación general para tu peso, no una
  medición)». Peso usado: `profile.currentWeightKg`. Avisos fijos: «Si tu déficit autorizado ya considera tu
  actividad, usa la primera cifra.» y «No es una indicación para caminar más: la actividad la define tu equipo
  médico.» Sin déficit autorizado: ambos números «—» y «Requiere un déficit ya autorizado por un profesional.»
  El indicador «TIEMPO ILUSTRATIVO» existente (`Goals.tsx:26`) no cambia.

**Test de aceptación (escribir primero, exacto):** `tests/projection-walks.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { projectWeeks, projectWeeksWithWalks, estimateWalkKcalPerMinute, averageWalkMinutes, SLOW_WALK_MET, KCAL_PER_KG } from '../src/lib/projection';

describe('estimación de gasto de la caminata suave (parámetro explícito)', () => {
  it('documenta sus constantes', () => { expect(SLOW_WALK_MET).toBe(2.8); expect(KCAL_PER_KG).toBe(7700); });
  it('kcal netas por minuto = (MET − 1) × 3,5 × kg / 200', () => {
    expect(estimateWalkKcalPerMinute(80)).toBe(2.52);
    expect(estimateWalkKcalPerMinute(100)).toBe(3.15);
    expect(estimateWalkKcalPerMinute(80, 3)).toBe(2.8);
  });
  it('sin peso válido no estima', () => {
    for (const w of [null, 0, -5, Number.NaN, 19, 401]) expect(estimateWalkKcalPerMinute(w)).toBeNull();
    expect(estimateWalkKcalPerMinute(80, 1)).toBeNull();
  });
});

describe('promedio de caminata registrada', () => {
  const byDate = { '2026-11-11': 30, '2026-11-10': 40, '2026-10-28': 14, '2026-10-01': 100, '2026-11-12': 500 };
  it('promedia la ventana que termina hoy; los días sin registro cuentan 0', () => {
    expect(averageWalkMinutes(byDate, '2026-11-11', 14)).toBe(5); // 70 / 14: el 28-oct queda fuera (ventana 29-oct a 11-nov)
    expect(averageWalkMinutes(byDate, '2026-11-11', 15)).toBe(5.6); // 84 / 15
    expect(averageWalkMinutes(byDate, '2026-11-11')).toBe(5);
  });
  it('ignora valores inválidos o negativos y acota a 1440 min por día', () => {
    expect(averageWalkMinutes({ '2026-11-11': -20, '2026-11-10': Number.NaN, '2026-11-09': 5000 }, '2026-11-11', 2)).toBe(0);
    expect(averageWalkMinutes({ '2026-11-11': 5000 }, '2026-11-11', 1)).toBe(1440);
    expect(averageWalkMinutes({}, '2026-11-11')).toBe(0);
  });
});

describe('proyección ilustrativa con caminatas', () => {
  it('sin déficit autorizado no proyecta, aunque haya caminatas', () => {
    expect(projectWeeksWithWalks(90, 80, null, { avgMinutesPerDay: 60, kcalPerMinute: 2.5 })).toBeNull();
    expect(projectWeeksWithWalks(70, 75, 250, { avgMinutesPerDay: 60, kcalPerMinute: 2.5 })).toBeNull();
  });
  it('suma el gasto estimado de la caminata al déficit autorizado', () => {
    expect(projectWeeksWithWalks(80, 79, 250, { avgMinutesPerDay: 20, kcalPerMinute: 2.5 })).toEqual({ weeksDeficitOnly: 5, weeksWithWalks: 4, walkKcalPerDay: 50 });
  });
  it('sin caminatas coincide con la proyección por déficit', () => {
    const r = projectWeeksWithWalks(90, 80, 300, { avgMinutesPerDay: 0, kcalPerMinute: 2.5 });
    expect(r).toEqual({ weeksDeficitOnly: projectWeeks(90, 80, 300), weeksWithWalks: projectWeeks(90, 80, 300), walkKcalPerDay: 0 });
    expect(r?.weeksDeficitOnly).toBe(37);
  });
  it('trata parámetros inválidos de caminata como 0 y acota los extremos', () => {
    expect(projectWeeksWithWalks(80, 79, 250, { avgMinutesPerDay: Number.NaN, kcalPerMinute: 2.5 })?.walkKcalPerDay).toBe(0);
    expect(projectWeeksWithWalks(80, 79, 250, { avgMinutesPerDay: -10, kcalPerMinute: 2.5 })?.walkKcalPerDay).toBe(0);
    expect(projectWeeksWithWalks(80, 79, 250, { avgMinutesPerDay: 30, kcalPerMinute: -1 })?.walkKcalPerDay).toBe(0);
    expect(projectWeeksWithWalks(80, 79, 250, { avgMinutesPerDay: 9999, kcalPerMinute: 99 })?.walkKcalPerDay).toBe(21600); // 1440 min × 15 kcal
  });
  it('nunca alarga la proyección', () => {
    const r = projectWeeksWithWalks(95, 80, 400, { avgMinutesPerDay: 35, kcalPerMinute: 2.9 });
    expect(r && r.weeksWithWalks <= r.weeksDeficitOnly).toBe(true);
  });
});
```

**Verificación:**
- `bash $S/verificar.sh funciones-pwa 5 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/projection-walks.test.ts'`
- `bash $S/verificar.sh funciones-pwa 5 'npx -y node@24 ./node_modules/.bin/vitest run tests/projection-walks.test.ts tests/projection.test.ts tests/funciones-cableado.test.ts'` → 10 + 5 + 6 tests pasan.

**Criterios:** la proyección nunca aparece sin déficit autorizado, nunca sugiere caminar más y muestra su supuesto;
`docs/FUNCIONALIDADES.md` §3.6 actualizado.

## Tarea 6 — Vista time-lapse del álbum y cierre

**Archivos:** `src/lib/timelapse.ts` (nuevo), `src/components/TimeLapse.tsx` (nuevo),
`src/components/views/Nutrition.tsx`, `src/styles/global.css`, `docs/FUNCIONALIDADES.md`, `tests/timelapse.test.ts`
(nuevo, exacto), `tests/funciones-cableado.test.ts` (añadir «cableado T6»).

**Contrato:**

```ts
export const TIMELAPSE_SPEEDS = [{ id: 'slow', label: 'Lenta', ms: 3000 }, { id: 'normal', label: 'Normal', ms: 1500 }, { id: 'fast', label: 'Rápida', ms: 800 }] as const;
export type TimelapseSpeed = (typeof TIMELAPSE_SPEEDS)[number]['id'];
export const REDUCED_MOTION_MIN_MS = 3000;
export function clampIndex(index: number, total: number): number;
export function stepIndex(index: number, total: number, delta: 1 | -1): number;   // no da la vuelta
export function isLastFrame(index: number, total: number): boolean;
export function frameIntervalMs(speed: TimelapseSpeed, reducedMotion: boolean): number;
```

- `TimeLapse.tsx`, props `{ photos: PhotoMeta[]; urls: Record<string, string> }`; `Nutrition.tsx` lo muestra con 2 o
  más fotos, bajo el comparador. Las fotos siguen descifrándose solo en memoria (los `urls` que `Nutrition.tsx:9` ya
  crea y revoca); el componente no guarda ni envía nada.
- **Nunca se reproduce solo.** «Reproducir secuencia» avanza con `frameIntervalMs` hasta la última foto y se detiene
  (sin bucle); «Pausar secuencia» la detiene (WCAG 2.2.2). Si está en la última foto, reproducir empieza desde la
  primera. Cambiar la posición a mano pausa.
- `prefers-reduced-motion: reduce` (leer con `window.matchMedia` y escuchar cambios): sin transición entre fotos y
  ninguna foto dura menos de 3 s. El fundido (`opacity`, ≤300 ms) va en CSS solo dentro de
  `@media (prefers-reduced-motion: no-preference)`.
- Marco con `aspect-ratio` fijo (sin CLS); `<img alt="Fotografía {i} de {n}: {etiqueta}, {fecha}">`. El estado
  (`data-testid="timelapse-status"`) lleva `aria-live="polite"` en pausa y `aria-live="off"` reproduciendo. Controles
  de 44×44 px mínimo, foco visible, todo operable con teclado.
- `Nutrition.tsx:19`: reemplazar el texto falso por «Tu pauta se guarda cifrada en este dispositivo. No subas
  documentos clínicos identificables.»
- `docs/FUNCIONALIDADES.md`: §3.5 (time-lapse ✅), §6 (filas de recordatorio, gráficas, time-lapse y proyección) y §7
  (lista de tests y conteo reales).

**Test de aceptación (escribir primero, exacto):** `tests/timelapse.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { TIMELAPSE_SPEEDS, clampIndex, stepIndex, isLastFrame, frameIntervalMs, REDUCED_MOTION_MIN_MS } from '../src/lib/timelapse';

describe('secuencia time-lapse del álbum', () => {
  it('ofrece tres velocidades, ninguna más rápida que 800 ms por foto', () => {
    expect(TIMELAPSE_SPEEDS.map(s => s.id)).toEqual(['slow', 'normal', 'fast']);
    expect(TIMELAPSE_SPEEDS.map(s => s.ms)).toEqual([3000, 1500, 800]);
    expect(Math.min(...TIMELAPSE_SPEEDS.map(s => s.ms))).toBeGreaterThanOrEqual(800);
  });
  it('acota el índice al rango de fotos', () => {
    expect(clampIndex(-2, 5)).toBe(0);
    expect(clampIndex(9, 5)).toBe(4);
    expect(clampIndex(2.7, 5)).toBe(2);
    expect(clampIndex(3, 0)).toBe(0);
    expect(clampIndex(Number.NaN, 5)).toBe(0);
  });
  it('avanza y retrocede sin salirse; no da la vuelta', () => {
    expect(stepIndex(0, 3, 1)).toBe(1);
    expect(stepIndex(2, 3, 1)).toBe(2);
    expect(stepIndex(0, 3, -1)).toBe(0);
    expect(stepIndex(2, 3, -1)).toBe(1);
  });
  it('detecta la última foto para detener la reproducción', () => {
    expect(isLastFrame(2, 3)).toBe(true);
    expect(isLastFrame(1, 3)).toBe(false);
    expect(isLastFrame(0, 0)).toBe(true);
    expect(isLastFrame(0, 1)).toBe(true);
  });
  it('con prefers-reduced-motion nunca cambia de foto antes de 3 s', () => {
    expect(REDUCED_MOTION_MIN_MS).toBe(3000);
    expect(frameIntervalMs('fast', false)).toBe(800);
    expect(frameIntervalMs('normal', false)).toBe(1500);
    expect(frameIntervalMs('fast', true)).toBe(3000);
    expect(frameIntervalMs('normal', true)).toBe(3000);
    expect(frameIntervalMs('slow', true)).toBe(3000);
  });
});
```

**Verificación (final):**
- `bash $S/verificar.sh funciones-pwa 6 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/timelapse.test.ts'`
- `bash $S/verificar.sh funciones-pwa final 'npx -y node@24 ./node_modules/.bin/vitest run'` → todos los archivos en verde (los 6 previos + `profile`, `journal`, `panic`, `correlations`, `projection-walks`, `timelapse`, `funciones-cableado`).
- `bash $S/verificar.sh funciones-pwa final 'npx -y node@24 ./node_modules/.bin/astro check && npx -y node@24 ./node_modules/.bin/tsc --noEmit'` → 0 errores.
- `bash $S/verificar.sh funciones-pwa final 'npx -y node@24 ./node_modules/.bin/astro build && node scripts/write-precache.mjs'` → build OK.
- `bash $S/verificar.sh funciones-pwa final 'red-team-fuzzer .'` y `bash $S/verificar.sh funciones-pwa final 'universal-pattern-detector --with-semgrep .'` → salida 0.
- Verificación en navegador (`astro preview` + Playwright MCP o chrome-devtools), registrada en `verificacion.txt`:
  editar el perfil y ver el recordatorio en el espacio de calma; Hoy con el ánimo del diario; dos pausas → «Esta
  semana: 2»; tiempo-lapse con 3 fotos; capturas de las vistas tocadas en escritorio y móvil.

**Criterios de aceptación del plan:** todos los tests nuevos verdes y ninguno previo eliminado ni debilitado;
`tests/no-plaintext-health.test.ts` verde (nada nuevo en `localStorage`); build y check limpios; el «Contrato de UI»
cumplido al pie de la letra; un commit local por tarea.

## Anexo — `tests/funciones-cableado.test.ts` completo

Cada tarea añade **su** bloque `describe` (más la cabecera en la Tarea 1). Archivo final:

```ts
import { describe, it, expect } from 'vitest';
import { existsSync, readFileSync } from 'node:fs';

const read = (path: string) => (existsSync(path) ? readFileSync(path, 'utf8') : '');

describe('cableado T1: perfil editable', () => {
  it('el contexto normaliza el perfil al cargarlo y Mis metas ofrece el editor', () => {
    expect(read('src/context/AppContext.tsx')).toContain('normalizeProfile(');
    expect(read('src/components/views/Goals.tsx')).toContain('<ProfileEditor');
    const editor = read('src/components/ProfileEditor.tsx');
    expect(editor).toContain('validateProfile(');
    expect(editor).toContain('Recordatorio de mi tratamiento actual');
    expect(editor).toContain('aria-invalid');
    expect(editor).not.toContain('dangerouslySetInnerHTML');
  });
});

describe('cableado T2: diario con energía y antojos, y estado emocional', () => {
  it('el diario se normaliza al cargar y el formulario pide los dos campos nuevos', () => {
    expect(read('src/context/AppContext.tsx')).toContain('normalizeJournal(');
    const mind = read('src/components/views/Mind.tsx');
    expect(mind).toContain('id="energy"');
    expect(mind).toContain('id="cravings"');
    expect(mind).toContain('aria-pressed');
    expect(mind).not.toContain('no está cifrado');
  });
  it('Hoy muestra el último ánimo real', () => {
    expect(read('src/components/views/Today.tsx')).toContain('emotionalSummary(');
  });
});

describe('cableado T3: historial de pausas y recordatorio de tratamiento', () => {
  it('el evento se guarda cifrado desde el contexto y el espacio de calma muestra el recordatorio', () => {
    expect(read('src/context/AppContext.tsx')).toContain("'panicEvents'");
    const overlay = read('src/components/PanicOverlay.tsx');
    expect(overlay).toContain('logPanic(');
    expect(overlay).toContain('finishPanic(');
    expect(overlay).toContain('treatmentReminder');
    expect(overlay).toContain('nextFocusIndex(');
    expect(overlay).not.toContain('dangerouslySetInnerHTML');
    expect(read('src/components/views/Mind.tsx')).toContain('weeklyPanicCounts(');
  });
});

describe('cableado T4: gráficas de Mente con alternativa accesible', () => {
  it('las gráficas traen tabla con caption y no dependen del teclado dentro del SVG', () => {
    const charts = read('src/components/MindCharts.tsx');
    expect(charts).toContain('journalSeries(');
    expect(charts).toContain('averageByLevel(');
    expect(charts).toContain('<caption');
    expect(charts).toContain('scope="col"');
    expect(charts).toContain('accessibilityLayer={false}');
    expect(charts).toContain('isAnimationActive={false}');
    expect(read('src/components/views/Mind.tsx')).toContain('<MindCharts');
  });
});

describe('cableado T5: caminatas en la proyección', () => {
  it('Mis metas usa la proyección con caminatas y declara su supuesto', () => {
    const goals = read('src/components/views/Goals.tsx');
    expect(goals).toContain('projectWeeksWithWalks(');
    expect(goals).toContain('estimateWalkKcalPerMinute(');
    expect(goals).toContain('No es una indicación para caminar más');
    expect(read('src/context/AppContext.tsx')).toContain('walkMinutesByDate');
  });
});

describe('cableado T6: time-lapse del álbum', () => {
  it('el álbum incluye la secuencia y respeta prefers-reduced-motion', () => {
    const lapse = read('src/components/TimeLapse.tsx');
    expect(lapse).toContain('prefers-reduced-motion');
    expect(lapse).toContain('frameIntervalMs(');
    const nutrition = read('src/components/views/Nutrition.tsx');
    expect(nutrition).toContain('<TimeLapse');
    expect(nutrition).not.toContain('se almacena sin cifrar');
  });
});
```

## Fuera de alcance

- Conexión con la API: CSRF por cuerpo, sincronizar perfil/diario/pausas, exportar y eliminar la cuenta (plan
  `modo-live`). Aquí `api.ts` solo gana el parámetro opcional `durationSeconds` en `triggerPanic`.
- Podómetro, Playwright E2E, axe y Lighthouse (plan `pasos-e2e`). Los contrastes insuficientes ya existentes en la
  barra lateral, la miga de pan y el botón de pausa se corrigen allá; **lo nuevo de este plan sí debe nacer con
  contraste 4.5:1 (texto) y 3:1 (UI)**.
- Tema claro: la app es solo oscura hoy; no se añade aquí.
- Unificar la contraseña del álbum con la del espacio; mover la sal del álbum fuera de `localStorage`.
- Interpretar las gráficas, calcular correlaciones o dar consejos a partir de los datos.
- Análisis de foto con IA, backend, push y despliegue.

PLAN_LISTO
