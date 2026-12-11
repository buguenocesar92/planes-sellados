# Plan `cifrado-local` — todo dato de salud local cifrado (Calify & Fit)

Spec: `docs/superpowers/specs/2026-11-11-calify-cierre-design.md`. Repo: `personal/calify-fit` (rama `main`, Astro 7 + React 19 + TS 6, Vitest 5).

**Entorno:** el Node del sistema es 22.23.2 y Astro 7 exige >= 22.23.4. Todos los comandos se corren con Node 24:
`npx -y node@24 ./node_modules/.bin/<bin>`. En los comandos, `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Los commits van en español, con `git commit --only -- <rutas>`, **sin**
`Co-Authored-By` ni atribución a IA.

## Diagnóstico

- `src/services/store.ts:4-9` — `getLocal`/`setLocal` guardan en `localStorage` **en claro** con prefijo `calify:v1:`.
- `src/context/AppContext.tsx:41-43` carga en claro `profile` (incluye `medicalNotes` y restricciones médicas),
  `journal`, `food`, `nutritionPlan`, `habits`; `:45-54` los escribe en claro, más `activity:<fecha>`.
- `src/services/mock.ts` (métodos `login`, `register`, `dashboard`, `panic`, `weightHistory`, `addWeight`,
  `getNutritionPlan`, `saveNutritionPlan`, `getHabits`, `saveHabit`) lee y escribe en claro `mockUsers`, `profile`,
  `activity:<fecha>`, `streak`, `lastPanic`, `weights`, `nutritionPlan`, `habits`.
- `src/services/store.ts:13-17` `exportLocal` exporta todo en texto plano; `Goals.tsx` lo ofrece sin alternativa cifrada.
- `src/services/photoVault.ts` ya tiene la primitiva correcta (PBKDF2-SHA256 310 000 + AES-GCM 256 en IndexedDB),
  pero solo para fotos.
- `docs/FUNCIONALIDADES.md` §5 documenta el hueco: diario, peso, comidas, pauta y perfil van sin cifrar.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un servicio de almacenamiento con una sola implementación que
  reemplaza llamadas directas a `localStorage`; no hay tres variantes ni acoplamiento probado que justifique una
  abstracción adicional (un `Facade`/`Proxy` formal sería ruido). Basta una clase `SecureStore` con instancia única exportada.

## Tarea 1 — `SecureStore` cifrado en IndexedDB

**Archivos:** `src/services/secureStore.ts` (nuevo), `tests/secure-store.test.ts` (nuevo, exacto como abajo),
`package.json` / `package-lock.json` (devDependency `fake-indexeddb@^6.2.8`).

**Contrato exacto (exportar la clase y una instancia):**

```ts
export const SECURE_ITERATIONS = 310_000;
export class WrongPassphraseError extends Error {}   // message: 'Contraseña incorrecta.'
export class LockedError extends Error {}            // message: 'Espacio bloqueado.'
export class TamperedRecordError extends Error {}    // message: 'Registro alterado o corrupto.'
export interface EncryptedExport { format: 'calify-fit-encrypted-v1'; exportedAt: string; kdf: { name: 'PBKDF2'; hash: 'SHA-256'; iterations: number; salt: string }; records: { key: string; iv: string; data: string }[] } // salt hex; iv y data en base64
export interface PlainExport { format: 'calify-fit-local-v1'; exportedAt: string; data: Record<string, unknown> }
export class SecureStore {
  constructor(dbName?: string);                       // default 'calify-secure-v1'
  isInitialized(): Promise<boolean>;                  // true si existe el registro de verificación
  unlock(passphrase: string): Promise<void>;          // < 10 caracteres → Error('La contraseña debe tener al menos 10 caracteres.')
  isUnlocked(): boolean;
  lock(): void;                                       // borra la clave y el caché en memoria
  get<T>(key: string, fallback: T): Promise<T>;       // bloqueado → LockedError; inexistente → fallback
  set<T>(key: string, value: T): Promise<void>;       // bloqueado → LockedError
  remove(key: string): Promise<void>;
  keys(): Promise<string[]>;                          // claves de datos (excluye metadatos), orden alfabético
  migrateLegacy(storage: Storage): Promise<number>;   // ver abajo
  exportEncrypted(): Promise<EncryptedExport>;
  exportPlain(): Promise<PlainExport>;
  changePassphrase(current: string, next: string): Promise<void>;
  eraseAll(): Promise<void>;                          // borra registros y metadatos y bloquea
}
export const secureStore: SecureStore;
```

**Reglas de implementación:**
- Base IndexedDB con dos object stores: `meta` (keyPath `id`: registros `kdf` con `salt` hex de 16 bytes aleatorios e
  `iterations`, y `check` con `iv` + `data`) y `records` (keyPath `key`: `{ key, iv: number[], data: ArrayBuffer }`).
  **La sal vive en IndexedDB, no en `localStorage`.**
- Clave: PBKDF2-SHA256 con `SECURE_ITERATIONS`, AES-GCM 256, `extractable: false`, solo en memoria.
- Cada `set` usa IV aleatorio de 12 bytes y **`additionalData` = `TextEncoder().encode(key)`** (un ciphertext copiado a
  otra clave no descifra → `TamperedRecordError`).
- Primer `unlock` (sin `check`): crea `kdf` y `check` (cifra `'calify-secure-v1'`). Siguientes: si no descifra el
  `check` → `WrongPassphraseError` y la instancia queda bloqueada.
- `migrateLegacy(storage)`: mueve cada clave `calify:v1:<k>` **salvo** `calify:v1:settings` y `calify:v1:session` a
  `set(k, JSON.parse(valor))`, borra la clave en claro y devuelve cuántas migró. Valores JSON inválidos se borran sin
  migrar. Requiere estar desbloqueado (`LockedError`).
- `changePassphrase`: verifica `current`, genera sal nueva, re-cifra todos los registros y el `check`; después de
  cambiar, la contraseña anterior lanza `WrongPassphraseError`.
- `exportPlain` devuelve `{ format, exportedAt, data: { <k>: valor } }` con todos los registros descifrados.

**Test de aceptación (escribir primero, exactamente así):** `tests/secure-store.test.ts`

```ts
import 'fake-indexeddb/auto';
import { describe, it, expect, beforeEach } from 'vitest';
import { SecureStore, WrongPassphraseError, LockedError, TamperedRecordError, SECURE_ITERATIONS } from '../src/services/secureStore';

let n = 0;
const fresh = () => new SecureStore(`test-secure-${++n}-${Math.random()}`);
const PASS = 'contraseña-larga-1';

function memoryStorage(initial: Record<string, string> = {}): Storage {
  const m = new Map(Object.entries(initial));
  return {
    get length() { return m.size; },
    key: (i: number) => [...m.keys()][i] ?? null,
    getItem: (k: string) => m.get(k) ?? null,
    setItem: (k: string, v: string) => { m.set(k, String(v)); },
    removeItem: (k: string) => { m.delete(k); },
    clear: () => m.clear(),
  } as Storage;
}

describe('SecureStore', () => {
  it('usa 310 000 iteraciones PBKDF2', () => { expect(SECURE_ITERATIONS).toBe(310_000); });

  it('rechaza contraseñas cortas y lee/escribe tras desbloquear', async () => {
    const s = fresh();
    expect(await s.isInitialized()).toBe(false);
    await expect(s.unlock('corta')).rejects.toThrow('al menos 10 caracteres');
    await s.unlock(PASS);
    expect(await s.isInitialized()).toBe(true);
    await s.set('profile', { displayName: 'Ana', medicalNotes: 'fractura craneal' });
    expect(await s.get('profile', null)).toEqual({ displayName: 'Ana', medicalNotes: 'fractura craneal' });
    expect(await s.get('missing', 42)).toBe(42);
  });

  it('bloqueado lanza LockedError y la contraseña incorrecta no desbloquea', async () => {
    const s = fresh();
    await s.unlock(PASS);
    await s.set('journal', [{ note: 'secreto' }]);
    s.lock();
    expect(s.isUnlocked()).toBe(false);
    await expect(s.get('journal', [])).rejects.toBeInstanceOf(LockedError);
    await expect(s.set('journal', [])).rejects.toBeInstanceOf(LockedError);
    await expect(s.unlock('otra-contraseña-mala')).rejects.toBeInstanceOf(WrongPassphraseError);
    expect(s.isUnlocked()).toBe(false);
    await s.unlock(PASS);
    expect(await s.get('journal', [])).toEqual([{ note: 'secreto' }]);
  });

  it('no guarda texto plano en IndexedDB', async () => {
    const s = fresh();
    await s.unlock(PASS);
    await s.set('journal', [{ note: 'TEXTO-SENSIBLE-XYZ' }]);
    const exp = await s.exportEncrypted();
    expect(exp.format).toBe('calify-fit-encrypted-v1');
    expect(exp.kdf).toMatchObject({ name: 'PBKDF2', hash: 'SHA-256', iterations: 310_000 });
    expect(exp.kdf.salt).toMatch(/^[0-9a-f]{32}$/);
    expect(JSON.stringify(exp)).not.toContain('TEXTO-SENSIBLE-XYZ');
    expect(exp.records.map(r => r.key)).toEqual(['journal']);
  });

  it('un ciphertext movido a otra clave no descifra (additionalData)', async () => {
    const dbName = `test-secure-tamper-${Math.random()}`;
    const s = new SecureStore(dbName);
    await s.unlock(PASS);
    await s.set('a', { v: 1 });
    await s.set('b', { v: 2 });
    const db: IDBDatabase = await new Promise((res, rej) => { const r = indexedDB.open(dbName); r.onsuccess = () => res(r.result); r.onerror = () => rej(r.error); });
    const recA: { key: string; iv: number[]; data: ArrayBuffer } = await new Promise((res, rej) => { const r = db.transaction('records').objectStore('records').get('a'); r.onsuccess = () => res(r.result); r.onerror = () => rej(r.error); });
    await new Promise<void>((res, rej) => { const t = db.transaction('records', 'readwrite'); t.objectStore('records').put({ ...recA, key: 'b' }); t.oncomplete = () => res(); t.onerror = () => rej(t.error); });
    db.close();
    s.lock();
    await s.unlock(PASS);
    await expect(s.get('b', null)).rejects.toBeInstanceOf(TamperedRecordError);
  });

  it('migra localStorage en claro y deja solo settings y session', async () => {
    const s = fresh();
    await s.unlock(PASS);
    const ls = memoryStorage({
      'calify:v1:settings': JSON.stringify({ mode: 'mock' }),
      'calify:v1:session': JSON.stringify({ x: 1 }),
      'calify:v1:profile': JSON.stringify({ displayName: 'Ana' }),
      'calify:v1:journal': JSON.stringify([{ note: 'n' }]),
      'calify:v1:activity:2026-11-11': JSON.stringify({ steps: 10, walkMinutes: 5 }),
      'calify:v1:broken': '{no json',
      'otra-app': 'x',
    });
    expect(await s.migrateLegacy(ls)).toBe(3);
    expect(await s.get('profile', null)).toEqual({ displayName: 'Ana' });
    expect(await s.get('activity:2026-11-11', null)).toEqual({ steps: 10, walkMinutes: 5 });
    const left = Array.from({ length: ls.length }, (_, i) => ls.key(i)).sort();
    expect(left).toEqual(['calify:v1:session', 'calify:v1:settings', 'otra-app']);
    expect(await s.keys()).toEqual(['activity:2026-11-11', 'journal', 'profile']);
  });

  it('cambia la contraseña re-cifrando todo', async () => {
    const s = fresh();
    await s.unlock(PASS);
    await s.set('weights', [{ weightKg: 90 }]);
    await expect(s.changePassphrase('mala-contraseña-x', 'nueva-contraseña-2')).rejects.toBeInstanceOf(WrongPassphraseError);
    await s.changePassphrase(PASS, 'nueva-contraseña-2');
    s.lock();
    await expect(s.unlock(PASS)).rejects.toBeInstanceOf(WrongPassphraseError);
    await s.unlock('nueva-contraseña-2');
    expect(await s.get('weights', [])).toEqual([{ weightKg: 90 }]);
  });

  it('exportPlain descifra y eraseAll borra todo', async () => {
    const s = fresh();
    await s.unlock(PASS);
    await s.set('food', [{ description: 'pollo' }]);
    const plain = await s.exportPlain();
    expect(plain.format).toBe('calify-fit-local-v1');
    expect(plain.data).toEqual({ food: [{ description: 'pollo' }] });
    await s.eraseAll();
    expect(s.isUnlocked()).toBe(false);
    expect(await s.isInitialized()).toBe(false);
  });
});
```

**Verificación:**
- `bash $S/verificar.sh cifrado-local 1 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/secure-store.test.ts'` (antes del código)
- `bash $S/verificar.sh cifrado-local 1 'npx -y node@24 ./node_modules/.bin/vitest run tests/secure-store.test.ts'` → 8 tests pasan.

## Tarea 2 — Ningún dato de salud vuelve a `localStorage`

**Archivos:** `src/services/store.ts`, `src/services/mock.ts`, `src/context/AppContext.tsx`, tests existentes que usan
`mock` (`tests/api-client.test.ts`, `tests/photo-vault.test.ts` si aplica), `tests/no-plaintext-health.test.ts` (nuevo, exacto).

- `store.ts` queda solo con acceso a `settings`: `getSettings(fallback)`, `setSettings(value)` y `clearSettings()`
  (o `getLocal`/`setLocal` restringidos), sin `exportLocal` (la exportación pasa a `secureStore`).
- `mock.ts` usa `await secureStore.get/set` para `mockUsers`, `profile`, `activity:<fecha>`, `streak`, `lastPanic`,
  `weights`, `nutritionPlan`, `habits`.
- `AppContext.tsx`: carga perfil, diario, comidas, pauta, hábitos y actividad desde `secureStore` **después** del
  desbloqueo, y escribe con `secureStore.set`. `settings` sigue en `localStorage`. Expone en el contexto:
  `locked: boolean`, `unlock(passphrase): Promise<void>` (desbloquea, corre `migrateLegacy(localStorage)` y carga
  datos), `lockNow(): void` (bloquea y limpia de memoria todo el estado de salud), `changePassphrase(cur, next)`,
  `exportEncrypted()`, `exportPlain()`. `eraseDemo` llama además `secureStore.eraseAll()`.
- Los tests existentes que dependían de `localStorage` para `mock` se adaptan desbloqueando un `secureStore` con
  `fake-indexeddb` (`import 'fake-indexeddb/auto'`). No se borran casos: se conserva lo que verifican.

**Test de aceptación (escribir primero, exacto):** `tests/no-plaintext-health.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { readFileSync, readdirSync, statSync } from 'node:fs';
import { join } from 'node:path';

function files(dir: string): string[] {
  return readdirSync(dir).flatMap(f => { const p = join(dir, f); return statSync(p).isDirectory() ? files(p) : [p]; })
    .filter(p => /\.(ts|tsx|astro)$/.test(p));
}

describe('sin datos de salud en claro', () => {
  const src = files('src').filter(p => !p.endsWith('secureStore.ts'));
  it('localStorage solo se usa en store.ts (settings) y photoVault/secureStore', () => {
    const offenders = src.filter(p => /localStorage\./.test(readFileSync(p, 'utf8')) && !/services[\\/](store|photoVault)\.ts$/.test(p));
    expect(offenders).toEqual([]);
  });
  it('store.ts solo persiste la clave settings', () => {
    const code = readFileSync('src/services/store.ts', 'utf8');
    const keys = [...code.matchAll(/calify:v1:([a-zA-Z]+)/g)].map(m => m[1]);
    expect(new Set(keys)).toEqual(new Set(['settings']));
  });
  it('nadie llama getLocal/setLocal con claves de salud', () => {
    const health = /(get|set)Local(<[^>]*>)?\(\s*['`](profile|journal|food|nutritionPlan|habits|weights|activity|streak|lastPanic|mockUsers)/;
    expect(src.filter(p => health.test(readFileSync(p, 'utf8')))).toEqual([]);
  });
});
```

**Verificación:** `--rojo` del test nuevo antes; luego
`bash $S/verificar.sh cifrado-local 2 'npx -y node@24 ./node_modules/.bin/vitest run'` → todos los archivos de test en verde.

## Tarea 3 — Pantalla de bloqueo, autobloqueo y exportación

**Archivos:** `src/components/LockScreen.tsx` (nuevo), `src/components/App.tsx`, `src/components/views/Goals.tsx`,
`src/styles/global.css`.

- `App.tsx` (`Shell`): tras `ready`, si `locked` → `<LockScreen/>` antes del onboarding. Un usuario nuevo (sin
  `isInitialized`) ve «Crea la contraseña de tu espacio» con dos campos (contraseña y repetir), mínimo 10 caracteres,
  y el aviso literal: «Si olvidas esta contraseña no hay forma de recuperar tus datos.». Usuario existente ve
  «Desbloquea tu espacio». Errores en texto en un `role="alert"`, asociados con `aria-describedby`. Inputs
  `type="password"`, `autocomplete="new-password"` / `"current-password"`, con `<label>` visible.
- Autobloqueo: tras **10 minutos** sin `pointerdown`/`keydown`, o al volver de `visibilitychange` hidden después de 10
  minutos, se llama `lockNow()`. Botón «Bloquear» (icono `Lock` de lucide + texto) en `header-right`.
- `Goals.tsx`: «Exportar copia cifrada» (descarga `exportEncrypted()` como `calify-fit-cifrado-AAAA-MM-DD.json`,
  por defecto) y «Exportar sin cifrar» que exige marcar un checkbox «Entiendo que el archivo queda legible» antes de
  habilitarse. Sección «Cambiar contraseña» (actual, nueva, repetir).
- Accesibilidad WCAG 2.2 AA: foco visible, foco inicial en el primer campo, área táctil ≥ 44×44 en botones, contraste
  4.5:1 en claro y oscuro con los tokens existentes de `global.css`.

**Verificación (final):**
- `bash $S/verificar.sh cifrado-local final 'npx -y node@24 ./node_modules/.bin/astro check && npx -y node@24 ./node_modules/.bin/tsc --noEmit'` → 0 errores.
- `bash $S/verificar.sh cifrado-local final 'npx -y node@24 ./node_modules/.bin/vitest run'` → todo verde.
- `bash $S/verificar.sh cifrado-local final 'npx -y node@24 ./node_modules/.bin/astro build && node scripts/write-precache.mjs'` → build OK.
- `bash $S/verificar.sh cifrado-local final 'red-team-fuzzer .'` y `bash $S/verificar.sh cifrado-local final 'universal-pattern-detector --with-semgrep .'` → salida 0.
- Verificación en navegador (`npx -y node@24 ./node_modules/.bin/astro preview` + Playwright MCP o chrome-devtools):
  crear contraseña, registrar diario, recargar, desbloquear, comprobar en DevTools que `localStorage` solo tiene
  `calify:v1:settings`. Registrar el resultado en `verificacion.txt`.

**Criterios de aceptación:** los tres tests nuevos verdes, ningún test previo eliminado, build y check limpios,
`docs/FUNCIONALIDADES.md` §5 actualizado (las filas de diario, peso, comidas, pauta y perfil pasan a «cifrado en el
dispositivo») y commit local por tarea.

## Fuera de alcance

- Unificar la contraseña del álbum de fotos (`photoVault`) con la del espacio: siguen separadas.
- Sincronización con el backend, cola offline, IA de fotos, podómetro, E2E de Playwright (planes posteriores).
- Cambiar el diseño visual existente fuera de la pantalla de bloqueo y de la sección de exportación.
- Push y despliegue: lo hace el arquitecto tras la revisión.

PLAN_LISTO
