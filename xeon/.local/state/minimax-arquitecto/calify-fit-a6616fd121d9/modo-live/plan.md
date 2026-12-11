# Plan `modo-live` — la PWA habla con la API real: CSRF por cuerpo, perfil, cuenta y exportación (Calify & Fit)

Spec: `docs/superpowers/specs/2026-11-11-calify-cierre-design.md` (decisiones 5 y 6). Repo: `personal/calify-fit`
(rama `main`). Contrato del servidor: `personal/calify-fit-api`, `.superpowers/minimax/backend-api/plan.md`
(decisiones 4, 5 y 9 y la tabla «Contrato HTTP»): **es la fuente; ante una diferencia manda ese plan y se avisa**.
**Requiere `cifrado-local` y `funciones-pwa` en `main`** (usa `normalizeProfile`, `normalizeJournal`,
`normalizePanicEvents`, `panicEvents`, `treatmentReminder`, `consentedAt`, `energy`, `cravings`). No requiere que el
backend esté desplegado: todo se prueba con `fetch` simulado.

**Entorno:** todo con Node 24: `npx -y node@24 ./node_modules/.bin/<bin>`.
`S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Commits en español, uno por tarea, con
`git commit --only -- <rutas>`, **sin** `Co-Authored-By` ni atribución a IA.

## Diagnóstico

- **La PWA no puede obtener el token CSRF como lo hace hoy.** `src/services/api.ts:11-15` (`readXsrfCookie`) lee
  `XSRF-TOKEN` de `document.cookie` y `api.ts:45-62` (`csrfHandshake`) llama a `/sanctum/csrf-cookie`. El backend
  entrega la sesión en una cookie **host-only** de `api-calify.hefesto-studio.cl` (`__Host-calify_session`,
  `HttpOnly`, `SameSite=Lax`) y **no emite** `XSRF-TOKEN`: desde `calify.hefesto-studio.cl` no hay cookie que leer.
  El token viaja en el cuerpo de `GET /api/v1/csrf` (`{ success, data: { token } }`) y se devuelve en la cabecera
  `X-XSRF-TOKEN` en toda petición que no sea `GET`; sin él o con uno viejo el servidor responde **419**.
- **Modo token obsoleto.** `api.ts:18,21,34-36,75` (`token`, `authMode`, `setToken`, `Authorization: Bearer`) y
  `src/context/AppContext.tsx:103-105` (`api.setToken`). El backend solo acepta cookie (`auth_mode=token` → 422) y
  `Session.token` llega vacío. `.github/workflows/pages.yml:34` aún define `PUBLIC_AUTH_MODE`.
- **Un 419 hoy cierra la sesión** (`api.ts:85-88` lo trata igual que un 401) en vez de renovar el token.
- **La sesión se pierde al recargar** (`AppContext.tsx:68`: `session` empieza en `null` y nadie pregunta al
  servidor), aunque la cookie siga viva: existe `GET /api/v1/me`.
- **Huecos del cliente** (`docs/FUNCIONALIDADES.md` §4): al iniciar sesión solo se piden panel, peso y audios
  (`AppContext.tsx:74-79`); no se traen perfil, diario, pauta, hábitos ni momentos de pausa, y `saveProfile`
  (`:88`) nunca llega al servidor. Faltan en `api.ts`: `GET/PUT /profile`, `GET /me`, `DELETE /me`,
  `GET /me/export`, `GET /journal`, `GET /panic/events`.
- **Derechos de la Ley 21.719 sin interfaz:** el servidor ofrece supresión (`DELETE /me`, pide la contraseña) y
  acceso/portabilidad (`GET /me/export`, formato `calify-fit-server-v1`), y `Goals.tsx` no los expone.
- `tests/api-client.test.ts` fija el comportamiento antiguo (su segundo test espera `/sanctum/csrf-cookie` y la
  cookie leída).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Queda **un solo** mecanismo de autenticación (cookie + token
  CSRF en memoria): se elimina la bifurcación cookie/token en vez de abstraerla con *Strategy*. El reintento ante
  419 es una rama dentro de `request` (pedir token, reintentar una vez), no una cadena de manejadores que justifique
  *Chain of Responsibility* ni un *Decorator* de `fetch`. La fusión local/servidor son cuatro funciones puras.

## Tarea 1 — `api.ts`: CSRF por cuerpo, solo cookie, y los endpoints que faltan

**Archivos:** `src/services/api.ts`, `src/context/AppContext.tsx` (solo quitar las tres llamadas a `api.setToken`),
`.github/workflows/pages.yml` (quitar la línea `PUBLIC_AUTH_MODE`), `tests/api-live.test.ts` (nuevo, exacto),
`tests/api-client.test.ts` (ver abajo).

**Contrato de `ApiClient`:**

```ts
export interface ServerExport { format: 'calify-fit-server-v1'; exportedAt: string; [key: string]: unknown }
setConfig(mode: 'mock' | 'live', apiUrl: string): void;      // descarta el token CSRF guardado
config(): { mode: 'mock' | 'live'; apiUrl: string };
// se ELIMINAN: readXsrfCookie, csrfHandshake, setToken, el campo token, authMode y la cabecera Authorization
me(): Promise<Session | null>;                                // GET /api/v1/me; 401 → null; demo → null
getProfile(): Promise<ApiResponse<HealthProfile>>;            // GET /api/v1/profile
saveProfile(p: HealthProfile): Promise<ApiResponse<HealthProfile>>;   // PUT /api/v1/profile, SIN consentedAt en el cuerpo
deleteAccount(password: string): Promise<ApiResponse<null>>;  // DELETE /api/v1/me con { password }
exportAccount(): Promise<ApiResponse<ServerExport>>;          // GET /api/v1/me/export
getJournal(): Promise<ApiResponse<JournalEntry[]>>;           // GET /api/v1/journal
panicEvents(): Promise<ApiResponse<PanicEvent[]>>;            // GET /api/v1/panic/events
triggerPanic(trigger: string, durationSeconds?: number);      // POST /api/v1/panic/trigger { trigger, duration_seconds? }
```

**Reglas:**
- **Token CSRF:** solo en memoria (campo privado), nunca en almacenamiento ni leído de una cookie. Antes de cada
  petición con método distinto de `GET`: si no hay token guardado, `GET {apiUrl}/api/v1/csrf` y tomar
  `data.token`; enviarlo en `X-XSRF-TOKEN`. Las peticiones `GET` no lo piden ni lo envían. Dos mutaciones
  simultáneas comparten **una** petición de token (promesa en curso). Si `/csrf` falla o no trae token, la mutación
  no se envía (`ApiError`; sin token: mensaje «La API no entregó el token CSRF.»).
- **419:** se descarta el token, se pide uno nuevo y la mutación se reintenta **una sola vez** con el mismo cuerpo.
  Un segundo 419 → `ApiError` con `status` 419 (sin bucle). El 419 ya no cierra la sesión.
- **401:** `ApiError` 401 sin reintento (lo interpreta el contexto). Otros errores: `message` del servidor.
- **Red:** un `GET` que falla por red (`status` 0) se reintenta una vez, como hoy; una mutación, nunca.
- Toda petición: `credentials: 'include'`, `cache: 'no-store'`, `Accept: application/json`,
  `X-Requested-With: XMLHttpRequest`; `Content-Type: application/json` solo si hay cuerpo que no sea `FormData`.
  `assertSecureUrl` se conserva (HTTPS o localhost) y se evalúa antes de cualquier `fetch`, también el de `/csrf`.
- `login` y `register` envían `auth_mode: 'cookie'`. `logout` y `deleteAccount` descartan el token al terminar
  (aunque fallen).
- `duration_seconds`: entero acotado a 0–86 400; si no se pasa duración, el campo no se envía.
- **Modo demo:** `me()` devuelve `null`; `getProfile`, `saveProfile`, `deleteAccount`, `exportAccount`, `getJournal`
  y `panicEvents` rechazan con «Disponible solo con la API configurada.» sin tocar la red. El resto, como hoy.
- El cliente sigue sin decidir a qué host se conecta más allá de `apiUrl` validada: ninguna ruta se arma con datos
  del usuario.
- `tests/api-client.test.ts`: **se elimina** el test «negocia /sanctum/csrf-cookie…» (comportamiento retirado; su
  reemplazo, más estricto, está en `api-live.test.ts`) y en el primero `setConfig('live', url, 'cookie')` pasa a dos
  argumentos. El test de modo demo se conserva intacto. Decirlo en el mensaje del commit.

**Test de aceptación (escribir primero, exacto):** `tests/api-live.test.ts`

```ts
import { describe, it, expect, afterEach, vi } from 'vitest';
import { ApiClient, ApiError } from '../src/services/api';
import { emptyProfile } from '../src/lib/profile';

const API = 'https://api-calify.hefesto-studio.cl';
interface Call { method: string; path: string; headers: Headers; body: unknown; credentials?: RequestCredentials; cache?: RequestCache }
type Reply = { status?: number; data?: unknown; message?: string; raw?: string } | Error;

/** fetch simulado: registra cada llamada y responde con lo que devuelva `route` (por omisión, 200 con data null). */
function fakeApi(route: (call: Call, n: number) => Reply | undefined) {
  const calls: Call[] = [];
  vi.stubGlobal('fetch', vi.fn(async (url: string, init: RequestInit = {}) => {
    const call: Call = { method: init.method ?? 'GET', path: url.replace(API, ''), headers: new Headers(init.headers), body: typeof init.body === 'string' ? JSON.parse(init.body) : init.body, credentials: init.credentials, cache: init.cache };
    calls.push(call);
    const reply = route(call, calls.filter(c => c.path === call.path && c.method === call.method).length) ?? {};
    if (reply instanceof Error) throw reply;
    const status = reply.status ?? 200;
    return new Response(reply.raw ?? JSON.stringify({ success: status < 400, data: reply.data ?? null, message: reply.message ?? 'OK' }), { status, headers: { 'Content-Type': 'application/json' } });
  }));
  return calls;
}
const live = () => { const client = new ApiClient(); client.setConfig('live', API); return client; };
const session = { token: '', user: { id: '7', name: 'César' } };
const paths = (calls: Call[]) => calls.map(c => `${c.method} ${c.path}`);

afterEach(() => { vi.unstubAllGlobals(); });

describe('modo live: CSRF por cuerpo y sesión por cookie host-only', () => {
  it('rechaza una API sin HTTPS fuera de localhost y no llega a llamar a la red', async () => {
    const calls = fakeApi(() => ({}));
    const client = new ApiClient(); client.setConfig('live', 'http://api.inseguro.cl');
    await expect(client.dashboard()).rejects.toThrow(/Usa HTTPS/);
    await expect(client.login('a@b.cl', 'PasswordSegura123!')).rejects.toThrow(/Usa HTTPS/);
    expect(calls).toHaveLength(0);
  });

  it('antes de una mutación pide el token a GET /api/v1/csrf y lo envía en X-XSRF-TOKEN, con credentials: include', async () => {
    const calls = fakeApi(call => call.path === '/api/v1/csrf' ? { data: { token: 'tok-1' } } : { data: session });
    const res = await live().login('cesar@example.cl', 'PasswordSegura123!');
    expect(res.data.user.name).toBe('César');
    expect(paths(calls)).toEqual(['GET /api/v1/csrf', 'POST /api/v1/auth/login']);
    expect(calls.every(c => c.credentials === 'include' && c.cache === 'no-store')).toBe(true);
    expect(calls[0]?.headers.get('X-XSRF-TOKEN')).toBeNull();
    expect(calls[1]?.headers.get('X-XSRF-TOKEN')).toBe('tok-1');
    expect(calls[1]?.headers.get('X-Requested-With')).toBe('XMLHttpRequest');
    expect(calls[1]?.headers.get('Accept')).toBe('application/json');
    expect(calls[1]?.body).toEqual({ email: 'cesar@example.cl', password: 'PasswordSegura123!', auth_mode: 'cookie' });
  });

  it('nunca lee document.cookie, no usa /sanctum/csrf-cookie y no envía Authorization', async () => {
    const cookieRead = vi.fn(() => 'XSRF-TOKEN=cookie-que-no-debe-usarse');
    vi.stubGlobal('document', Object.defineProperty({}, 'cookie', { get: cookieRead }));
    const calls = fakeApi(call => call.path === '/api/v1/csrf' ? { data: { token: 'tok-1' } } : { data: session });
    const client = live();
    await client.login('cesar@example.cl', 'PasswordSegura123!');
    await client.dashboard();
    expect(cookieRead).not.toHaveBeenCalled();
    expect(calls.some(c => c.path.includes('sanctum'))).toBe(false);
    expect(calls.every(c => c.headers.get('Authorization') === null)).toBe(true);
    expect(calls.every(c => c.headers.get('X-XSRF-TOKEN') !== 'cookie-que-no-debe-usarse')).toBe(true);
    expect('setToken' in client).toBe(false);
  });

  it('pide el token UNA vez y lo reutiliza; las lecturas GET no lo piden ni lo envían', async () => {
    const calls = fakeApi(call => call.path === '/api/v1/csrf' ? { data: { token: 'tok-1' } } : {});
    const client = live();
    await client.dashboard();
    expect(paths(calls)).toEqual(['GET /api/v1/health/dashboard']);
    expect(calls[0]?.headers.get('X-XSRF-TOKEN')).toBeNull();
    await client.addWeight(80);
    await client.saveActivity(500, 0);
    await client.saveHabit({ date: '2026-11-11', breadFree: true, alcoholFree: null });
    expect(paths(calls).filter(p => p === 'GET /api/v1/csrf')).toHaveLength(1);
    expect(calls.filter(c => c.method === 'POST').map(c => c.headers.get('X-XSRF-TOKEN'))).toEqual(['tok-1', 'tok-1', 'tok-1']);
  });

  it('dos mutaciones simultáneas comparten una sola petición de token', async () => {
    const calls = fakeApi(call => call.path === '/api/v1/csrf' ? { data: { token: 'tok-1' } } : {});
    const client = live();
    await Promise.all([client.addWeight(80), client.saveActivity(0, 10)]);
    expect(paths(calls).filter(p => p === 'GET /api/v1/csrf')).toHaveLength(1);
    expect(calls.filter(c => c.method === 'POST').map(c => c.headers.get('X-XSRF-TOKEN'))).toEqual(['tok-1', 'tok-1']);
  });

  it('ante un 419 pide un token nuevo y reintenta la mutación una sola vez', async () => {
    const calls = fakeApi((call, n) => {
      if (call.path === '/api/v1/csrf') return { data: { token: `tok-${n}` } };
      return call.headers.get('X-XSRF-TOKEN') === 'tok-1' ? { status: 419, message: 'CSRF token mismatch.' } : { data: { id: 'w1', date: '2026-11-11', weightKg: 80 } };
    });
    const client = live();
    const res = await client.addWeight(80);
    expect(res.data.weightKg).toBe(80);
    expect(paths(calls)).toEqual(['GET /api/v1/csrf', 'POST /api/v1/weight', 'GET /api/v1/csrf', 'POST /api/v1/weight']);
    expect(calls[3]?.headers.get('X-XSRF-TOKEN')).toBe('tok-2');
    expect(calls[3]?.body).toEqual({ weight_kg: 80 });
    await client.addWeight(81); // el token nuevo queda guardado
    expect(paths(calls).filter(p => p === 'GET /api/v1/csrf')).toHaveLength(2);
  });

  it('si el reintento también da 419 falla con ApiError 419, sin bucle', async () => {
    const calls = fakeApi((call, n) => call.path === '/api/v1/csrf' ? { data: { token: `tok-${n}` } } : { status: 419 });
    const error = await live().addWeight(80).catch(e => e as ApiError);
    expect(error).toBeInstanceOf(ApiError);
    expect((error as ApiError).status).toBe(419);
    expect(paths(calls)).toEqual(['GET /api/v1/csrf', 'POST /api/v1/weight', 'GET /api/v1/csrf', 'POST /api/v1/weight']);
  });

  it('un 401 no se reintenta y un 422 entrega el mensaje del servidor', async () => {
    const calls = fakeApi(call => call.path === '/api/v1/csrf' ? { data: { token: 'tok-1' } } : call.path === '/api/v1/weight' ? { status: 401 } : { status: 422, message: 'Credenciales inválidas.' });
    const client = live();
    await expect(client.addWeight(80)).rejects.toMatchObject({ status: 401 });
    expect(paths(calls)).toEqual(['GET /api/v1/csrf', 'POST /api/v1/weight']);
    await expect(client.login('a@b.cl', 'PasswordSegura123!')).rejects.toMatchObject({ status: 422, message: 'Credenciales inválidas.' });
  });

  it('si /api/v1/csrf no entrega token (400 fuera del origen) la mutación no se envía', async () => {
    const calls = fakeApi(call => call.path === '/api/v1/csrf' ? { status: 400, message: 'Origen no autorizado.' } : {});
    await expect(live().addWeight(80)).rejects.toMatchObject({ status: 400, message: 'Origen no autorizado.' });
    expect(paths(calls)).toEqual(['GET /api/v1/csrf']);
    const empty = fakeApi(call => call.path === '/api/v1/csrf' ? { data: {} } : {});
    await expect(live().addWeight(80)).rejects.toThrow('La API no entregó el token CSRF.');
    expect(paths(empty)).toEqual(['GET /api/v1/csrf']);
  });

  it('una lectura GET se reintenta una vez ante un fallo de red; una mutación no', async () => {
    const calls = fakeApi((call, n) => {
      if (call.path === '/api/v1/csrf') return { data: { token: 'tok-1' } };
      if (call.method === 'GET') return n === 1 ? new TypeError('Failed to fetch') : { data: [] };
      return new TypeError('Failed to fetch');
    });
    const client = live();
    expect((await client.weightHistory()).data).toEqual([]);
    await expect(client.addWeight(80)).rejects.toMatchObject({ status: 0 });
    expect(paths(calls)).toEqual(['GET /api/v1/weight/history', 'GET /api/v1/weight/history', 'GET /api/v1/csrf', 'POST /api/v1/weight']);
  });

  it('cerrar sesión o cambiar de servidor descarta el token guardado', async () => {
    const calls = fakeApi((call, n) => call.path === '/api/v1/csrf' ? { data: { token: `tok-${n}` } } : {});
    const client = live();
    await client.addWeight(80);
    await client.logout();
    await client.addWeight(81);
    expect(calls.filter(c => c.method === 'POST').map(c => c.headers.get('X-XSRF-TOKEN'))).toEqual(['tok-1', 'tok-1', 'tok-2']);
    client.setConfig('live', API);
    await client.addWeight(82);
    expect(paths(calls).filter(p => p === 'GET /api/v1/csrf')).toHaveLength(3);
  });
});

describe('modo live: perfil, cuenta y exportación', () => {
  const profile = { ...emptyProfile, displayName: 'César', acceptedDisclaimer: true, treatmentReminder: 'Pellet disuasivo activo', consentedAt: '2026-11-11T15:00:00+00:00' };

  it('me() devuelve la sesión vigente y null si no hay (401), sin lanzar', async () => {
    fakeApi(() => ({ data: session }));
    expect(await live().me()).toEqual(session);
    fakeApi(() => ({ status: 401 }));
    expect(await live().me()).toBeNull();
    fakeApi(() => ({ status: 500, message: 'Error interno' }));
    await expect(live().me()).rejects.toMatchObject({ status: 500 });
  });

  it('lee el perfil con GET y lo guarda con PUT sin enviar consentedAt', async () => {
    const calls = fakeApi(call => call.path === '/api/v1/csrf' ? { data: { token: 'tok-1' } } : { data: profile });
    const client = live();
    expect((await client.getProfile()).data.treatmentReminder).toBe('Pellet disuasivo activo');
    const saved = await client.saveProfile(profile);
    expect(saved.data.consentedAt).toBe('2026-11-11T15:00:00+00:00');
    expect(paths(calls)).toEqual(['GET /api/v1/profile', 'GET /api/v1/csrf', 'PUT /api/v1/profile']);
    const sent = calls[2]?.body as Record<string, unknown>;
    expect(sent).not.toHaveProperty('consentedAt');
    expect(sent).toMatchObject({ displayName: 'César', treatmentReminder: 'Pellet disuasivo activo', acceptedDisclaimer: true, medicalRestrictions: emptyProfile.medicalRestrictions });
    expect(calls[2]?.headers.get('X-XSRF-TOKEN')).toBe('tok-1');
    expect(calls[2]?.headers.get('Content-Type')).toBe('application/json');
  });

  it('elimina la cuenta con DELETE /api/v1/me y la contraseña en el cuerpo, y descarta el token', async () => {
    const calls = fakeApi((call, n) => call.path === '/api/v1/csrf' ? { data: { token: `tok-${n}` } } : {});
    const client = live();
    await client.deleteAccount('contraseña-larga-1');
    expect(paths(calls)).toEqual(['GET /api/v1/csrf', 'DELETE /api/v1/me']);
    expect(calls[1]?.body).toEqual({ password: 'contraseña-larga-1' });
    expect(calls[1]?.headers.get('X-XSRF-TOKEN')).toBe('tok-1');
    await client.addWeight(80);
    expect(calls[calls.length - 1]?.headers.get('X-XSRF-TOKEN')).toBe('tok-2');
  });

  it('una contraseña equivocada al eliminar la cuenta entrega el 422 del servidor', async () => {
    fakeApi(call => call.path === '/api/v1/csrf' ? { data: { token: 'tok-1' } } : { status: 422, message: 'La contraseña no es correcta.' });
    await expect(live().deleteAccount('equivocada')).rejects.toMatchObject({ status: 422, message: 'La contraseña no es correcta.' });
  });

  it('descarga la exportación del servidor con GET /api/v1/me/export', async () => {
    const calls = fakeApi(() => ({ data: { format: 'calify-fit-server-v1', exportedAt: '2026-11-11T15:00:00+00:00', journal: [] } }));
    const res = await live().exportAccount();
    expect(res.data.format).toBe('calify-fit-server-v1');
    expect(paths(calls)).toEqual(['GET /api/v1/me/export']);
  });

  it('lee el diario y los momentos de pausa, y envía la duración del pánico como duration_seconds', async () => {
    const calls = fakeApi(call => call.path === '/api/v1/csrf' ? { data: { token: 'tok-1' } } : call.method === 'GET' ? { data: [] } : { data: { id: 'p1' } });
    const client = live();
    await client.getJournal();
    await client.panicEvents();
    await client.triggerPanic('ansiedad / antojo', 42.6);
    await client.triggerPanic('ansiedad / antojo');
    await client.saveJournal({ id: 'j1', date: '2026-11-11', stress: 3, sleep: 4, mood: 'Bien', tags: [], note: '', energy: 4, cravings: 2 });
    expect(paths(calls)).toEqual(['GET /api/v1/journal', 'GET /api/v1/panic/events', 'GET /api/v1/csrf', 'POST /api/v1/panic/trigger', 'POST /api/v1/panic/trigger', 'POST /api/v1/journal']);
    expect(calls[3]?.body).toEqual({ trigger: 'ansiedad / antojo', duration_seconds: 43 });
    expect(calls[4]?.body).toEqual({ trigger: 'ansiedad / antojo' });
    expect(calls[5]?.body).toMatchObject({ energy: 4, cravings: 2 });
  });

  it('en modo demo las operaciones de cuenta no existen y no tocan la red', async () => {
    const calls = fakeApi(() => ({}));
    const client = new ApiClient(); client.setConfig('mock', '');
    expect(await client.me()).toBeNull();
    for (const op of [() => client.deleteAccount('x'), () => client.exportAccount(), () => client.getProfile(), () => client.saveProfile(profile), () => client.getJournal(), () => client.panicEvents()])
      await expect(op()).rejects.toThrow('Disponible solo con la API configurada.');
    expect(calls).toHaveLength(0);
  });
});
```

**Verificación:**
- `bash $S/verificar.sh modo-live 1 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/api-live.test.ts'`
- `bash $S/verificar.sh modo-live 1 'npx -y node@24 ./node_modules/.bin/vitest run tests/api-live.test.ts tests/api-client.test.ts'` → 18 + 2 tests pasan.
- `bash $S/verificar.sh modo-live 1 'npx -y node@24 ./node_modules/.bin/astro check && npx -y node@24 ./node_modules/.bin/tsc --noEmit'` → 0 errores.

## Tarea 2 — El contexto restaura la sesión y fusiona lo del servidor con lo cifrado en el dispositivo

**Archivos:** `src/lib/sync.ts` (nuevo), `src/context/AppContext.tsx`, `tests/sync.test.ts` (nuevo, exacto),
`tests/live-cableado.test.ts` (nuevo, exacto; en esta tarea quedan verdes sus dos primeros bloques).

**Contrato:**

```ts
// src/lib/sync.ts (puro)
export function mergeByDate<T extends { date: string }>(local: T[], remote: T[]): T[];              // mismo día: gana el servidor; orden ascendente
export function mergeById<T extends { id: string; date: string }>(local: T[], remote: T[]): T[];    // mismo id: gana el servidor; orden por fecha
export function chooseProfile(local: HealthProfile | null, remote: HealthProfile | null): { profile: HealthProfile | null; pushLocal: boolean };
export function choosePlan<T extends { allowed: string[]; restricted: string[]; portions: string }>(local: T, remote: T | null): T;

// AppContext (añadir al valor del contexto)
exportServer: () => Promise<ServerExport>;            // api.exportAccount() → data
deleteAccount: (password: string) => Promise<void>;   // api.deleteAccount(password) y cierra la sesión local
```

- `chooseProfile`: si el del servidor tiene `acceptedDisclaimer` verdadero, gana el servidor; si no (el servidor
  devuelve un perfil por omisión mientras no se guarde uno), se conserva el local y `pushLocal` es verdadero cuando
  hay ambos. `choosePlan`: la pauta del servidor gana solo si trae contenido (`allowed`, `restricted` o `portions`).
- **Sesión restaurada:** al quedar `ready` en modo `live`, `api.me()`; si hay sesión → `setSession`. Un error de red
  no rompe el arranque (queda sin sesión y con `error` visible).
- **Hidratación** (`hydrateFromServer`, se ejecuta cuando hay sesión, el modo es `live` **y el espacio está
  desbloqueado**; también tras `signIn`/`signUp`): `Promise.allSettled` de `api.getProfile()`, `api.getJournal()`,
  `api.getNutritionPlan()`, `api.getHabits()`, `api.panicEvents()`. Cada respuesta pasa por su normalizador
  (`normalizeProfile`, `normalizeJournal`, `normalizePanicEvents`; lo que venga del servidor es dato no confiable
  hasta validarlo), se fusiona con lo local (`chooseProfile`, `mergeByDate` para diario y hábitos, `choosePlan`,
  `mergeById` para pausas) y el resultado se guarda con `secureStore` y en el estado. Si `pushLocal`, se hace
  `api.saveProfile(local)` y se guarda lo que devuelva (trae `consentedAt`). Una llamada que falle deja ese dato
  como estaba y pone un `error` legible; las demás siguen.
- `saveProfile` en `live`: además de guardar cifrado, `api.saveProfile(p)`; al responder, se guarda el perfil devuelto
  normalizado (para conservar `consentedAt`). Si falla: queda guardado localmente y `error` «No se pudo sincronizar
  el perfil.»
- Un `ApiError` 401 en `refresh` o en la hidratación deja `session` en `null` (se pedirá iniciar sesión).
- `lockNow` no cierra la sesión del servidor; `signOut` no borra los datos cifrados del dispositivo.
- **No** se suben en bloque las entradas que solo existen en el dispositivo (no hay cola de reenvío): se conservan
  localmente y se sincronizan cuando se vuelvan a guardar.

**Test de aceptación 1 (escribir primero, exacto):** `tests/sync.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { mergeByDate, mergeById, chooseProfile, choosePlan } from '../src/lib/sync';
import { emptyProfile } from '../src/lib/profile';

describe('fusión de datos locales con los del servidor', () => {
  it('por fecha: gana el servidor en el mismo día y se conserva lo que solo está en el dispositivo', () => {
    const local = [{ date: '2026-11-09', v: 'local-9' }, { date: '2026-11-10', v: 'local-10' }];
    const remote = [{ date: '2026-11-11', v: 'srv-11' }, { date: '2026-11-10', v: 'srv-10' }];
    expect(mergeByDate(local, remote)).toEqual([{ date: '2026-11-09', v: 'local-9' }, { date: '2026-11-10', v: 'srv-10' }, { date: '2026-11-11', v: 'srv-11' }]);
    expect(mergeByDate(local, [])).toEqual(local);
    expect(mergeByDate([], remote).map(e => e.date)).toEqual(['2026-11-10', '2026-11-11']);
  });
  it('por id: une sin duplicar, gana el servidor y ordena por fecha', () => {
    const local = [{ id: 'a', date: '2026-11-09T12:00:00.000Z', n: 1 }, { id: 'b', date: '2026-11-10T12:00:00.000Z', n: 1 }];
    const remote = [{ id: 'c', date: '2026-11-08T12:00:00+00:00', n: 2 }, { id: 'b', date: '2026-11-10T12:00:00+00:00', n: 2 }];
    expect(mergeById(local, remote).map(e => `${e.id}${e.n}`)).toEqual(['c2', 'a1', 'b2']);
  });
  it('no muta sus entradas', () => {
    const local = [{ date: '2026-11-10', v: 'l' }]; const remote = [{ date: '2026-11-10', v: 'r' }];
    mergeByDate(local, remote);
    expect(local).toEqual([{ date: '2026-11-10', v: 'l' }]);
    expect(remote).toEqual([{ date: '2026-11-10', v: 'r' }]);
  });
});

describe('qué perfil vale al iniciar sesión', () => {
  const local = { ...emptyProfile, displayName: 'Ana', acceptedDisclaimer: true, treatmentReminder: 'local' };
  const server = { ...emptyProfile, displayName: 'Ana', acceptedDisclaimer: true, treatmentReminder: 'servidor', consentedAt: '2026-11-11T15:00:00+00:00' };
  const serverEmpty = { ...emptyProfile, displayName: 'Ana', medicalRestrictions: { lowImpactOnly: false, avoidHighIntensity: false, avoidLifting: false, dietaryPlan: false, avoidAlcohol: false, avoidBread: false } };
  it('si el servidor ya tiene un perfil consentido, gana el servidor', () => {
    expect(chooseProfile(local, server)).toEqual({ profile: server, pushLocal: false });
    expect(chooseProfile(null, server)).toEqual({ profile: server, pushLocal: false });
  });
  it('si el servidor aún no tiene perfil guardado, se conserva el local y se sube', () => {
    expect(chooseProfile(local, serverEmpty)).toEqual({ profile: local, pushLocal: true });
  });
  it('sin perfil local ni perfil consentido en el servidor no hay perfil: se muestra la bienvenida', () => {
    expect(chooseProfile(null, serverEmpty)).toEqual({ profile: null, pushLocal: false });
    expect(chooseProfile(null, null)).toEqual({ profile: null, pushLocal: false });
    expect(chooseProfile(local, null)).toEqual({ profile: local, pushLocal: false });
  });
});

describe('qué pauta vale al iniciar sesión', () => {
  const local = { title: 'Mi pauta', notes: '', allowed: ['Agua'], restricted: [], portions: '', source: 'clinician' as const };
  const serverDefault = { title: 'Mi pauta nutricional', notes: 'Transcribe aquí las indicaciones de tu nutricionista.', allowed: [], restricted: [], portions: '', source: 'clinician' as const };
  it('la pauta por omisión del servidor (vacía) no pisa la local', () => {
    expect(choosePlan(local, serverDefault)).toBe(local);
    expect(choosePlan(local, null)).toBe(local);
  });
  it('una pauta del servidor con contenido gana', () => {
    const saved = { ...serverDefault, restricted: ['Alcohol'] };
    expect(choosePlan(local, saved)).toBe(saved);
    expect(choosePlan(local, { ...serverDefault, portions: '3 comidas' }).portions).toBe('3 comidas');
  });
});
```

**Test de aceptación 2 (exacto):** `tests/live-cableado.test.ts`

```ts
import { describe, it, expect } from 'vitest';
import { existsSync, readFileSync, readdirSync, statSync } from 'node:fs';
import { join } from 'node:path';

const read = (path: string) => (existsSync(path) ? readFileSync(path, 'utf8') : '');
function files(dir: string): string[] {
  return readdirSync(dir).flatMap(f => { const p = join(dir, f); return statSync(p).isDirectory() ? files(p) : [p]; }).filter(p => /\.(ts|tsx|astro)$/.test(p));
}

describe('modo live sin token legible ni cookie leída por la PWA', () => {
  it('ningún archivo de src lee document.cookie, usa bearer o el handshake antiguo', () => {
    const offenders = files('src').filter(p => /document\.cookie|XSRF-TOKEN=|sanctum\/csrf-cookie|Authorization|setToken\(|PUBLIC_AUTH_MODE/.test(readFileSync(p, 'utf8')));
    expect(offenders).toEqual([]);
  });
  it('el despliegue ya no define PUBLIC_AUTH_MODE', () => {
    expect(read('.github/workflows/pages.yml')).not.toContain('PUBLIC_AUTH_MODE');
  });
});

describe('cableado del contexto en modo live', () => {
  const context = read('src/context/AppContext.tsx');
  it('restaura la sesión con /me y fusiona lo del servidor con lo local', () => {
    expect(context).toContain('api.me()');
    for (const call of ['api.getProfile()', 'api.getJournal()', 'api.panicEvents()', 'api.getNutritionPlan()', 'api.getHabits()']) expect(context).toContain(call);
    for (const fn of ['chooseProfile(', 'choosePlan(', 'mergeByDate(', 'mergeById(', 'normalizeProfile(', 'normalizeJournal(', 'normalizePanicEvents(']) expect(context).toContain(fn);
    expect(context).toContain('api.saveProfile(');
  });
  it('expone la exportación y la eliminación de la cuenta', () => {
    expect(context).toContain('api.exportAccount()');
    expect(context).toContain('api.deleteAccount(');
  });
});

describe('cableado de Mis metas en modo live', () => {
  const goals = read('src/components/views/Goals.tsx');
  it('ofrece descargar los datos del servidor y eliminar la cuenta con contraseña y confirmación', () => {
    expect(goals).toContain('Descargar mis datos del servidor');
    expect(goals).toContain('calify-fit-servidor-');
    expect(goals).toContain('Eliminar mi cuenta y mis datos del servidor');
    expect(goals).toContain('Entiendo que esto borra mi cuenta y mis datos del servidor y no se puede deshacer');
    expect(goals).toContain('autoComplete="current-password"');
  });
});
```

**Verificación:**
- `bash $S/verificar.sh modo-live 2 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/sync.test.ts tests/live-cableado.test.ts'`
- `bash $S/verificar.sh modo-live 2 'npx -y node@24 ./node_modules/.bin/vitest run tests/sync.test.ts'` → 8 tests pasan.
- `bash $S/verificar.sh modo-live 2 'npx -y node@24 ./node_modules/.bin/vitest run tests/live-cableado.test.ts -t "modo live sin token|cableado del contexto"'` → 4 tests pasan.

## Tarea 3 — Mis metas: descargar los datos del servidor y eliminar la cuenta; cierre

**Archivos:** `src/components/views/Goals.tsx`, `src/styles/global.css`, `docs/FUNCIONALIDADES.md`,
`docs/ARQUITECTURA-CLOUDFLARE-COOLIFY.md` (solo el fragmento que describe `csrfHandshake`).

Solo visibles en modo `live` con sesión iniciada, dentro de «Sincronización y privacidad»:

- **«Descargar mis datos del servidor»**: exige marcar «Entiendo que el archivo queda legible» (la exportación del
  servidor va en claro); descarga `calify-fit-servidor-AAAA-MM-DD.json` con `JSON.stringify(await exportServer(),
  null, 2)`. Errores en `role="alert"`.
- **«Eliminar mi cuenta y mis datos del servidor»**: formulario con «Contraseña de tu cuenta» (`type="password"`,
  `autoComplete="current-password"`, con `<label>`), la casilla «Entiendo que esto borra mi cuenta y mis datos del
  servidor y no se puede deshacer» y el botón `btn-danger`, deshabilitado hasta marcarla. Al enviar →
  `deleteAccount(password)`. Éxito: `role="status"` «Tu cuenta y tus datos del servidor fueron eliminados. Los
  datos cifrados de este dispositivo siguen aquí hasta que los borres.» y la sesión queda cerrada. Error (422
  contraseña incorrecta, 403, red): el mensaje del servidor en `role="alert"` asociado al campo con
  `aria-describedby`, y **no** se cierra la sesión. La contraseña no se guarda en ningún lado y el campo se limpia.
- Textos de `Goals.tsx:29,32` que hablan de «tokens efímeros» se actualizan a lo real: sesión por cookie HttpOnly
  del servidor y token CSRF solo en memoria.
- Accesibilidad: etiquetas visibles, foco visible, botones de 44×44 px, contraste 4.5:1.
- `docs/FUNCIONALIDADES.md`: §3.2 (solo cookie; el CSRF llega por `/api/v1/csrf`; la sesión sobrevive a recargar),
  §4 «Huecos del cliente» (los que se cierran y el que queda: sin cola de reenvío) y §7.

**Verificación (final):**
- `bash $S/verificar.sh modo-live 3 --rojo 'npx -y node@24 ./node_modules/.bin/vitest run tests/live-cableado.test.ts -t "cableado de Mis metas"'`
- `bash $S/verificar.sh modo-live final 'npx -y node@24 ./node_modules/.bin/vitest run'` → todo verde (`api-live` 18, `sync` 8, `live-cableado` 5 y todos los anteriores).
- `bash $S/verificar.sh modo-live final 'npx -y node@24 ./node_modules/.bin/astro check && npx -y node@24 ./node_modules/.bin/tsc --noEmit'` → 0 errores.
- `bash $S/verificar.sh modo-live final 'npx -y node@24 ./node_modules/.bin/astro build && node scripts/write-precache.mjs'` → build OK.
- Si `pasos-e2e` ya está en `main`: `bash $S/verificar.sh modo-live final 'npx -y node@24 ./node_modules/.bin/playwright test'` → sin regresiones (el modo demo no cambia).
- `bash $S/verificar.sh modo-live final 'red-team-fuzzer .'` y `bash $S/verificar.sh modo-live final 'universal-pattern-detector --with-semgrep .'` → salida 0.

**Criterios de aceptación del plan:** ningún archivo de `src` lee `document.cookie` ni envía `Authorization`; el
token CSRF se pide una vez y se renueva ante 419 con un único reintento; perfil, diario, pauta, hábitos y pausas se
fusionan al iniciar sesión sin perder lo local; exportación y eliminación de cuenta operables con teclado; el modo
demo se comporta igual que antes; un commit local por tarea.

## Fuera de alcance

- Cualquier cambio en `personal/calify-fit-api` (si el contrato real difiere, se detiene y se avisa: no se adapta el
  servidor desde aquí).
- Cola de reenvío sin conexión y subida en bloque de lo que solo existe en el dispositivo.
- Prueba contra el backend desplegado, CORS y dominios reales (plan `produccion`: humo con la API en
  `api-calify.hefesto-studio.cl`).
- Análisis de foto con IA (plan `ia-foto`); `analyzeMeal` solo hereda el nuevo manejo de CSRF.
- Recuperación de contraseña de la cuenta, verificación de correo y MFA del paciente.
- Borrar los datos cifrados del dispositivo al eliminar la cuenta: es una acción separada que ya existe en demo.
- Push y despliegue: los hace el arquitecto tras la revisión.

PLAN_LISTO
