# Plan: la PWA recoge el contrato nuevo de cuenta de la API y oculta el acceso de demostración con API real

Repo: `calify-fit` (Astro 7 + React 19 + TypeScript 6, Vitest 5, Playwright 1.65). Rama `feature/claude-integracion-20261121`.
Fuente del contrato: `calify-fit-api`, rama `feature/claude-auditoria-fixes` (PR #22), `docs/CAMBIOS-DE-CONTRATO-PWA.md`.
Node: `export PATH=$HOME/.nvm/versions/node/v22.23.4/bin:$PATH`.

## Diagnóstico

- `src/services/api.ts:258-268` — `ApiClient.register` espera `Session` (`this.request<Session>`). La API ahora responde `200 { success:true, data:null, message:"Si los datos son válidos…" }` y NO abre sesión.
- `src/context/AppContext.tsx:227` — `signUp` hace `api.setToken(response.data.token)` con lo que devuelve `register`: con `data:null` revienta (`Cannot read properties of null`). Debe registrar y luego llamar a `api.login` con el mismo correo y contraseña; si ese login da `422`, mensaje neutro.
- `src/services/api.ts:28` — el `429` da un mensaje genérico; el contrato pide «Demasiados intentos. Espera un momento y vuelve a probar.» usando `Retry-After`, sin reintentar sola, en inicio de sesión, registro y cambio de contraseña.
- `src/services/api.ts:183-200` (`call`) — solo reintenta ante `419` (CSRF) y `401` del gateway (`{"error":"unauthorized"}`). Ante `403 gateway_session_mismatch` (claves del gateway emitidas antes del despliegue o antes de un cambio de contraseña) no pide clave nueva: el contrato exige pedirla (`POST /api/v1/gateway/session`) en cualquier ruta.
- `src/services/api.ts:213-216` — un `401` borra el token pero nadie avisa a la interfaz: con sesión por cookie la app sigue mostrando «Cerrar sesión (…)» y la bóveda queda en `signed_out` (`src/services/vault/syncClient.ts:258`). El contrato: ante `401` en cualquier petición, llevar a iniciar sesión (ahora también pasa cuando se cambió la contraseña en otro dispositivo).
- No existe `PUT /api/v1/me/password` en `ApiClient` ni pantalla para cambiar la contraseña de la CUENTA. `src/components/views/Goals.tsx:65` solo cambia la contraseña del ESPACIO cifrado (bóveda), que es otra.
- `src/services/api.ts:7-12` — `ApiError` no lleva los errores por campo del `422` de Laravel (`errors.current_password`, `errors.password`).
- Política de contraseñas de la API (registro y cambio): `Password::defaults()` = mínimo 12, letras y números, máximo 200. `src/components/AuthGate.tsx:21` solo exige `minLength=12` en registro conectado.
- Acceso de demostración: `src/components/AuthGate.tsx:20` (botón «Entrar en 1 clic» con `demo@calify.local`) y `:22` (aviso «Acceso de demostración a una API propia. No utilizar con datos clínicos reales…»). El aviso sale siempre, también en el build de producción (`.github/workflows/pages.yml:53-54`, `PUBLIC_API_MODE=live`, `PUBLIC_API_BASE_URL=https://api-calify.hefesto-studio.cl`). `src/services/apiConfig.ts:31-34` (`buildApiDefaults`) ya decide si el build trae API real.
- Soporte de pruebas: `tests/support/fakeVaultServer.ts:155` acepta cualquier login, no tiene `register` ni `me/password`. `e2e/support/sync.ts` (`newDevice`, `switchToLive`, `signIn`, `acceptConsent`, `syncNow`, `ACCOUNT_EMAIL`, `ACCOUNT_PASS`) y `e2e/support/app.ts` (`openFresh`, `goTo`, `PASS`) ya montan la app en modo conectado contra el servidor simulado.
- Regresiones a respetar: `tests/account-cableado.test.ts:12` exige que el patrón `if(settings.mode==='live'){await accountGuard.remember(password);await bindAccount();}` aparezca exactamente 2 veces en `AppContext.tsx` (signIn y signUp): mantener ese texto literal en las dos funciones. `tests/api-gateway.test.ts:183` fija el mensaje genérico de `apiFailureMessage(429, …)`: no cambiarlo (el mensaje nuevo solo aplica a las rutas de cuenta).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son ajustes de un cliente HTTP existente a un contrato nuevo y un formulario; un solo suscriptor para la sesión caducada (un callback basta), sin tres casos concretos ni acoplamiento probado que justifique Observer, Strategy o Adapter.

## Tarea 1: Servidor simulado y `ApiClient` con el contrato nuevo

**Archivos:** `tests/support/fakeVaultServer.ts`, `src/services/api.ts`, `src/services/accountPasswordPolicy.ts` (nuevo), `src/services/apiConfig.ts`, `tests/api-contrato-cuenta.test.ts` (nuevo).

**Servidor simulado (`tests/support/fakeVaultServer.ts`)** — sin romper las pruebas existentes:
- Estado nuevo: `accountPassword: string | null` (por omisión `null` = el login acepta cualquier contraseña, como hoy), `throttle: { path: '/api/v1/auth/login' | '/api/v1/auth/register' | '/api/v1/me/password'; retryAfter?: number } | null` (se consume en la primera petición a esa ruta: responde `429` antes de cualquier otra lógica), `registered: string[]` (correos recibidos en `register`).
- `POST /api/v1/auth/register` (sin firma, exige CSRF como las demás no-GET): guarda `body.email` en `registered`, NO cambia `flags.signedIn` (si estaba en `false`, sigue en `false`), no rota el CSRF y responde `200 { success:true, data:null, message:'Si los datos son válidos, la cuenta quedó creada. Inicia sesión para continuar.' }`. Si `accountPassword === null`, la fija en `body.password`.
- `throttle` (cualquiera de las tres rutas): lo consume y responde `429` con cabecera `retry-after` (si trae `retryAfter`) y cuerpo `{ success:false, data:null, message:'Demasiados intentos.', code:'too_many_requests' }`.
- `POST /api/v1/auth/login`: si `accountPassword !== null && body.password !== accountPassword`: `422 { message:'Credenciales inválidas', errors:{ email:['Credenciales inválidas'] } }`. Si no, lo de hoy.
- `PUT /api/v1/me/password` (firmada, exige sesión como cualquier ruta autenticada): si `accountPassword !== null && body.current_password !== accountPassword` → `422 { message:'La contraseña actual no es correcta.', errors:{ current_password:['La contraseña actual no es correcta.'] } }`; si `typeof body.password !== 'string'`, o no cumple 12–200 caracteres con al menos una letra y un número, o es igual a `current_password` → `422 { message:'La contraseña nueva no cumple la política o es igual a la actual.', errors:{ password:['La contraseña nueva no cumple la política o es igual a la actual.'] } }`; si no, `accountPassword = body.password` y `200 { success:true, data:null, message:'OK' }`.
- Exponer en el objeto devuelto: getter/setter `accountPassword`, getter/setter `throttle`, getter `registered` (copia).
- Limitación conocida del simulado: una sola cuenta y una sola contraseña global; «cerrar las demás sesiones» es garantía de la API (contrato, punto 3) y no se modela aquí.

**`src/services/accountPasswordPolicy.ts`** (nuevo, sin dependencias):
```ts
export const ACCOUNT_PASSWORD_MIN = 12;
export const ACCOUNT_PASSWORD_MAX = 200;
export const ACCOUNT_PASSWORD_HINT = 'Al menos 12 caracteres, con letras y números.';
/** Misma regla que Password::defaults() de la API (registro y cambio). Cuenta caracteres, no bytes. Null = válida. */
export function accountPasswordProblem(password: string): string | null
```
Mensajes exactos: menos de 12 → `'La contraseña de la cuenta debe tener al menos 12 caracteres.'`; más de 200 → `'La contraseña de la cuenta no puede superar los 200 caracteres.'`; sin `\p{L}` o sin `\p{N}` → `'La contraseña de la cuenta debe combinar letras y números.'`. Largo con `[...password].length`.

**`src/services/apiConfig.ts`**: agregar
```ts
/** El acceso de demostración (entrar en 1 clic, aviso «Acceso de demostración») solo existe en builds sin API real. */
export function demoAccessAllowed(env: ApiBuildEnv): boolean { return buildApiDefaults(env).mode === 'mock'; }
```
(El parámetro es obligatorio: los componentes llaman `demoAccessAllowed(apiBuildEnv())`.)

**`src/services/api.ts`**:
- `ApiError`: cuarto parámetro `public fields: Readonly<Record<string, string>> = {}` (primer mensaje de cada campo de `errors` del cuerpo). `request()` lo llena en las respuestas no-ok cuando `json.errors` es un objeto de arreglos de strings; ignora lo que no tenga esa forma.
- `export function tooManyAttemptsMessage(retryAfter: string | null): string`: si `retryAfter` es un entero decimal sin signo entre 1 y 3600 (`/^\d{1,4}$/`), `Demasiados intentos. Espera ${n} segundos y vuelve a probar.` (con `n === 1`: `Espera 1 segundo`); si no (nulo, vacío, 0, fecha HTTP, decimal, >3600): `'Demasiados intentos. Espera un momento y vuelve a probar.'`.
- Rutas de cuenta = `POST /api/v1/auth/login`, `POST /api/v1/auth/register`, `PUT /api/v1/me/password`. En `request()`, un `429` en esas rutas lanza `ApiError(tooManyAttemptsMessage(response.headers.get('Retry-After')), 429, code)`. Sin reintento automático. El resto de rutas conserva `apiFailureMessage(429, …)`.
- `register(name, email, password): Promise<ApiResponse<null>>`. En modo `mock`: valida con `mock.register` (como hoy) y devuelve `{ success:true, data:null, message:'Si los datos son válidos, la cuenta quedó creada. Inicia sesión para continuar.' }`. En `live`: `this.request<null>('/api/v1/auth/register', …)` con el mismo cuerpo de hoy.
- `changeAccountPassword(current: string, next: string): Promise<void>`: `mock` → `throw new ApiError('La contraseña de la cuenta se cambia en modo conectado.', 0)`; `live` → `this.request<null>('/api/v1/me/password', { method:'PUT', body: JSON.stringify({ current_password: current, password: next }) })`. No toca el token ni la clave del gateway (la sesión que cambia sigue abierta con su misma clave).
- `call()`: tras la primera respuesta y si no es reintento, un `403` en una ruta que no está en `UNSIGNED_ROUTES` cuyo código (`failureCode` sobre `response.clone().json()`) es `'gateway_session_mismatch'` → `this.gateway.invalidate()` y UN reintento (igual que el `401` del gateway). Nunca más de uno.
- Sesión caducada: `onSessionExpired(listener: () => void): () => void` (devuelve la función para desuscribirse; admite varios oyentes). Se emite (y se pone `this.token = null`) cuando: (a) la respuesta final de `call()` es `401` en cualquier ruta salvo `GET /api/v1/csrf`, `POST /api/v1/auth/login`, `POST /api/v1/auth/register` y `POST /api/v1/auth/logout`; (b) `issueGatewaySession` recibe `401`. Aplica igual a `request()` y a `send()` (la bóveda). Un `401` del gateway que se resolvió con el reintento no emite.
  **Enmienda 1 (tras `bloqueo.md` de la ronda 1):** un `401` del GATEWAY (`{"error":"unauthorized"}`, rechazo de la firma; `isGatewayUnauthorized`) que persiste después del reintento **no emite y no borra el token**: no es la sesión de la API, la bóveda lo clasifica y se recupera sola cuando el gateway vuelve a aceptar (lo exige `tests/gateway-rechazos-sync.test.ts`). Solo emiten (y borran el token) el `401` de la API (cuerpo con `code` distinto de `unauthorized` del gateway, p. ej. `unauthenticated`) en las rutas de la regla (a), y el `401` al emitir la clave del gateway (regla (b)). No se emite con el token conservado: emitir siempre implica cerrar la sesión. Se aceptan además los cambios ya hechos y explicados en `bloqueo.md`: el caso de `403 gateway_session_mismatch` de `tests/gateway-rechazos-sync.test.ts` pasa a probar el reintento con clave nueva (lo pide el contrato), y el ayudante `loginAfterRegister` en `AppContext.tsx` para respetar `tests/account-gateway-orden.test.ts`. Añadir en `tests/api-contrato-cuenta.test.ts` un caso: con `server.gatewayReject = { status: 401, error: 'unauthorized', signedOnly: true }` tras iniciar sesión, `send('/api/v1/vault')` devuelve 401 y el oyente de `onSessionExpired` NO se llama.

**Test de aceptación completo — `tests/api-contrato-cuenta.test.ts`** (escribirlo primero, tal cual):
```ts
import 'fake-indexeddb/auto';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { ApiClient, ApiError, tooManyAttemptsMessage } from '../src/services/api';
import { accountPasswordProblem } from '../src/services/accountPasswordPolicy';
import { demoAccessAllowed } from '../src/services/apiConfig';
import { createFakeVaultServer, type FakeVaultServer } from './support/fakeVaultServer';

vi.mock('../src/services/vault/workerEngine', async () => ({ createWorkerEngine: (await import('./support/core')).directEngine }));
vi.setConfig({ testTimeout: 60_000, hookTimeout: 60_000 });

const API = 'https://api.prueba.test';
const EMAIL = 'persona@prueba.test';
const PASS = 'cuenta-segura-123';
let server: FakeVaultServer;
beforeEach(() => { server = createFakeVaultServer(); server.consent = true; vi.stubGlobal('fetch', server.fetch); });
afterEach(() => { vi.unstubAllGlobals(); });
const live = (): ApiClient => { const c = new ApiClient(); c.setConfig('live', API, 'cookie'); return c; };
const issued = () => server.gatewayLog.filter(e => e.method === 'POST' && e.path === '/api/v1/gateway/session' && e.status === 200).length;

describe('registro: la API ya no abre sesión', () => {
  it('register devuelve data null, va sin firma del gateway y no inicia sesión por su cuenta', async () => {
    server.signedIn = false;
    const res = await live().register('Persona', EMAIL, PASS);
    expect(server.signedIn).toBe(false);
    expect(res.data).toBeNull();
    expect(server.log.map(e => `${e.method} ${e.path} ${e.status}`)).toEqual(['POST /api/v1/auth/register 200']);
    expect(server.log[0]?.headers['x-hefesto-gateway-signature']).toBeUndefined();
    expect(server.registered).toEqual([EMAIL]);
  });
  it('en modo demo también devuelve data null', async () => {
    const c = new ApiClient(); c.setConfig('mock', '');
    expect((await c.register('Persona', EMAIL, PASS)).data).toBeNull();
  });
  it('un login con otra contraseña responde 422 y no avisa sesión caducada', async () => {
    server.accountPassword = 'otra-clave-segura-99';
    const c = live();
    const expired = vi.fn();
    c.onSessionExpired(expired);
    await expect(c.login(EMAIL, PASS)).rejects.toMatchObject({ status: 422 });
    expect(expired).not.toHaveBeenCalled();
  });
});

describe('429 en las rutas de cuenta', () => {
  it('el mensaje usa Retry-After y no se reintenta solo', async () => {
    server.throttle = { path: '/api/v1/auth/login', retryAfter: 30 };
    await expect(live().login(EMAIL, PASS)).rejects.toThrow('Demasiados intentos. Espera 30 segundos y vuelve a probar.');
    expect(server.log.filter(e => e.path === '/api/v1/auth/login')).toHaveLength(1);
  });
  it('lo mismo en el registro y en el cambio de contraseña', async () => {
    server.throttle = { path: '/api/v1/auth/register', retryAfter: 12 };
    await expect(live().register('Persona', EMAIL, PASS)).rejects.toThrow('Demasiados intentos. Espera 12 segundos y vuelve a probar.');
    const c = live();
    await c.login(EMAIL, PASS);
    server.throttle = { path: '/api/v1/me/password' };
    await expect(c.changeAccountPassword(PASS, 'cuenta-nueva-456')).rejects.toThrow('Demasiados intentos. Espera un momento y vuelve a probar.');
    expect(server.log.filter(e => e.path === '/api/v1/me/password')).toHaveLength(1);
  });
  it('tooManyAttemptsMessage solo acepta segundos enteros razonables', () => {
    expect(tooManyAttemptsMessage('30')).toBe('Demasiados intentos. Espera 30 segundos y vuelve a probar.');
    expect(tooManyAttemptsMessage('1')).toBe('Demasiados intentos. Espera 1 segundo y vuelve a probar.');
    for (const raw of [null, '', '0', '-5', 'abc', '3601', '1.5', 'Wed, 21 Oct 2026 07:28:00 GMT'])
      expect(tooManyAttemptsMessage(raw)).toBe('Demasiados intentos. Espera un momento y vuelve a probar.');
  });
});

describe('PUT /api/v1/me/password', () => {
  it('va firmado, con CSRF y el cuerpo exacto; el servidor queda con la nueva', async () => {
    server.accountPassword = PASS;
    const c = live();
    await c.login(EMAIL, PASS);
    await c.changeAccountPassword(PASS, 'cuenta-nueva-456');
    const put = server.log.find(e => e.method === 'PUT' && e.path === '/api/v1/me/password');
    expect(put?.status).toBe(200);
    expect(JSON.parse(put?.body ?? '{}')).toEqual({ current_password: PASS, password: 'cuenta-nueva-456' });
    expect(put?.headers['x-hefesto-gateway-signature']).toMatch(/^t=/);
    expect(put?.headers['x-xsrf-token']).toBe(server.csrfToken);
    expect(server.accountPassword).toBe('cuenta-nueva-456');
  });
  it('un 422 entrega el error de cada campo en ApiError.fields', async () => {
    server.accountPassword = PASS;
    const c = live();
    await c.login(EMAIL, PASS);
    const wrong: unknown = await c.changeAccountPassword('equivocada-000', 'cuenta-nueva-456').catch((e: unknown) => e);
    expect(wrong).toBeInstanceOf(ApiError);
    expect((wrong as ApiError).status).toBe(422);
    expect((wrong as ApiError).fields).toEqual({ current_password: 'La contraseña actual no es correcta.' });
    const same: unknown = await c.changeAccountPassword(PASS, PASS).catch((e: unknown) => e);
    expect((same as ApiError).fields).toEqual({ password: 'La contraseña nueva no cumple la política o es igual a la actual.' });
    expect(server.accountPassword).toBe(PASS);
  });
  it('en modo demo no existe', async () => {
    const c = new ApiClient(); c.setConfig('mock', '');
    await expect(c.changeAccountPassword('a', 'b')).rejects.toThrow('La contraseña de la cuenta se cambia en modo conectado.');
  });
});

describe('403 gateway_session_mismatch', () => {
  it('pide una clave nueva del gateway y reintenta una sola vez', async () => {
    const c = live();
    await c.login(EMAIL, PASS);
    expect((await c.send('/api/v1/vault', { method: 'GET' })).status).toBe(404);
    const before = issued();
    let pending = 1;
    vi.stubGlobal('fetch', async (input: RequestInfo | URL, init: RequestInit = {}) => {
      const url = typeof input === 'string' ? input : input instanceof URL ? input.href : input.url;
      if (pending > 0 && new URL(url).pathname === '/api/v1/vault') {
        pending--;
        return new Response(JSON.stringify({ success: false, data: null, message: 'Clave del gateway vencida.', code: 'gateway_session_mismatch' }), { status: 403, headers: { 'content-type': 'application/json' } });
      }
      return server.fetch(input, init);
    });
    expect((await c.send('/api/v1/vault', { method: 'GET' })).status).toBe(404);
    expect(issued() - before).toBe(1);
  });
  it('si el rechazo persiste, devuelve el 403 sin entrar en bucle', async () => {
    const c = live();
    await c.login(EMAIL, PASS);
    server.gatewayReject = { status: 403, error: 'gateway_session_mismatch', signedOnly: true };
    expect((await c.send('/api/v1/vault', { method: 'GET' })).status).toBe(403);
    expect(server.gatewayLog.filter(e => e.method === 'GET' && e.path === '/api/v1/vault')).toHaveLength(2);
  });
});

describe('401 con sesión: avisa para volver a iniciar sesión', () => {
  it('avisa en request() y en send(), y deja de avisar al desuscribirse', async () => {
    const c = live();
    const expired = vi.fn();
    const off = c.onSessionExpired(expired);
    await c.login(EMAIL, PASS);
    expect((await c.send('/api/v1/vault', { method: 'GET' })).status).toBe(404);
    expect(expired).not.toHaveBeenCalled();
    server.signedIn = false;
    await expect(c.weightHistory()).rejects.toMatchObject({ status: 401 });
    expect(expired).toHaveBeenCalledTimes(1);
    expect((await c.send('/api/v1/vault', { method: 'GET' })).status).toBe(401);
    expect(expired).toHaveBeenCalledTimes(2);
    off();
    await c.weightHistory().catch(() => undefined);
    expect(expired).toHaveBeenCalledTimes(2);
  });
  it('avisa también cuando el 401 llega al pedir la clave del gateway', async () => {
    const c = live();
    const expired = vi.fn();
    c.onSessionExpired(expired);
    await c.login(EMAIL, PASS);
    server.signedIn = false; // aún no hay clave: la primera petición firmada pide una y recibe 401
    await expect(c.weightHistory()).rejects.toMatchObject({ status: 401 });
    expect(server.gatewayLog.some(e => e.path === '/api/v1/gateway/session' && e.status === 401)).toBe(true);
    expect(expired).toHaveBeenCalledTimes(1);
  });
});

describe('política de contraseña de la cuenta (Password::defaults de la API)', () => {
  it('exige 12 a 200 caracteres con letras y números', () => {
    expect(accountPasswordProblem('corta-1')).toBe('La contraseña de la cuenta debe tener al menos 12 caracteres.');
    expect(accountPasswordProblem('áéíóúáéíóú1')).toBe('La contraseña de la cuenta debe tener al menos 12 caracteres.');
    expect(accountPasswordProblem('solamente-letras')).toBe('La contraseña de la cuenta debe combinar letras y números.');
    expect(accountPasswordProblem('123456789012')).toBe('La contraseña de la cuenta debe combinar letras y números.');
    expect(accountPasswordProblem('a1'.repeat(101))).toBe('La contraseña de la cuenta no puede superar los 200 caracteres.');
    expect(accountPasswordProblem(PASS)).toBeNull();
    expect(accountPasswordProblem('ñandú-montaña-7')).toBeNull();
  });
});

describe('acceso de demostración según el build', () => {
  it('solo en builds sin API real', () => {
    expect(demoAccessAllowed({})).toBe(true);
    expect(demoAccessAllowed({ PUBLIC_API_MODE: 'mock', PUBLIC_API_BASE_URL: 'https://api-calify.hefesto-studio.cl' })).toBe(true);
    expect(demoAccessAllowed({ PUBLIC_API_MODE: 'live', PUBLIC_API_BASE_URL: 'https://api-calify.hefesto-studio.cl' })).toBe(false);
    expect(demoAccessAllowed({ PUBLIC_API_MODE: 'live', PUBLIC_API_BASE_URL: 'http://api.inseguro.test' })).toBe(true);
  });
});
```

**Verificación (rojo antes del código, verde después):**
```bash
bash $S/verificar.sh contrato-cuenta-pwa 1 --rojo 'npx vitest run tests/api-contrato-cuenta.test.ts'
bash $S/verificar.sh contrato-cuenta-pwa 1 'npx vitest run tests/api-contrato-cuenta.test.ts tests/api-gateway.test.ts tests/api-client.test.ts tests/account-gateway-orden.test.ts tests/gateway-session.test.ts tests/vault-sync.test.ts'
```
Salida esperada del verde: `Test Files  6 passed (6)` y ningún `failed`.

**Criterios:** todas las pruebas existentes de esos archivos siguen pasando sin cambiar sus aserciones; `apiFailureMessage(429, 'rate_limited')` conserva su texto.

## Tarea 2: Interfaz — registro, 429, sesión caducada, cambio de contraseña de la cuenta y demo oculta

**Archivos:** `src/context/AppContext.tsx`, `src/components/AuthGate.tsx`, `src/components/AccountPasswordForm.tsx` (nuevo), `src/components/views/Goals.tsx`, `docs/FUNCIONALIDADES.md`, `tests/authgate-demo.test.ts` (nuevo), `e2e/cuenta-contrato.e2e.ts` (nuevo).

**`AppContext.tsx`:**
- `signUp(name,email,password)` (mismo flujo en `mock` y en `live`: registrar y LUEGO `api.login`; nunca leer `data` de `register`): en `live`, si `accountPasswordProblem(password)` no es null, lanza `new Error(<ese mensaje>)` antes de tocar la red. Conserva el chequeo `SAME_PASSWORD_ERROR` de hoy. Luego `await api.register(...)`; luego `api.login(email,password)`; si ese login lanza `ApiError` con `status === 422`, lanza `new Error(REGISTER_LOGIN_NEUTRAL)` con `export const REGISTER_LOGIN_NEUTRAL = 'No pudimos iniciar sesión con esos datos. Si ya tienes cuenta, entra con tu contraseña.'` (exportada desde `src/services/accountPasswordPolicy.ts`); otros errores se relanzan tal cual. Después, lo mismo que `signIn`: `api.setToken(response.data.token);if(settings.mode==='live'){await accountGuard.remember(password);await bindAccount();}setSession(response.data);await refresh();` (texto literal: `tests/account-cableado.test.ts:12` lo cuenta 2 veces).
- `changeAccountPassword(current,next): Promise<void>` en el contexto (y en su tipo): exige `settings.mode==='live'` y sesión; valida `accountPasswordProblem(next)` (lanza `Error` con ese mensaje); si `await healthStore.opensWithPassword(next)` lanza `Error(SAME_PASSWORD_ERROR)`; llama `api.changeAccountPassword(current,next)`; al éxito `await accountGuard.remember(next); await bindAccount();`. Los `ApiError` se relanzan tal cual (la vista lee `fields`).
- `sessionNotice: string | null` en el contexto. `useEffect` que se suscribe a `api.onSessionExpired` (y se desuscribe al desmontar): si hay sesión abierta en modo `live` (usar una ref para no depender del cierre), `accountGuard.forget(); api.setToken(null); setSession(null); setSessionNotice('Tu sesión se cerró. Vuelve a iniciar sesión.')`. Varias emisiones seguidas dejan un solo aviso. `signIn`/`signUp` exitosos y `signOut` lo dejan en `null`.

**`AuthGate.tsx`:**
- `const demo = demoAccessAllowed(apiBuildEnv());`. Botón «Entrar en 1 clic…» solo con `isMock && demo`. El aviso `auth-notice` «Acceso de demostración a una API propia…» solo con `demo`. Los textos de modo demo de la tarjeta (eyebrow «SESIÓN MOCK LOCAL», «Modo demo activo: …») solo con `isMock && demo`; con build de API real la tarjeta usa siempre los textos conectados («CONEXIÓN A HEFESTO», «Se usará tu backend configurado en …»). Con build de API real el HTML de AuthGate no contiene `demo`, `mock` ni `demostración` (sin distinguir mayúsculas), aunque el modo guardado sea demo. (El indicador «DEMO LOCAL» de la cabecera en `App.tsx` queda: describe el modo local elegido, fuera de AuthGate.)
- Si `sessionNotice`, mostrarlo arriba del formulario en `<p role="status" className="auth-session-notice">`.
- En registro conectado: debajo del campo contraseña, `<p id="account-password-hint" className="micro muted">{ACCOUNT_PASSWORD_HINT}</p>` referenciado por `aria-describedby` del input. El error sigue en el `<p className="error-line" role="alert">` existente.

**`AccountPasswordForm.tsx`** (nuevo, solo se muestra en `Goals` cuando `settings.mode==='live' && session`), dentro del panel «Sincronización y privacidad», después de la fila de conexión:
- `<form aria-labelledby="account-password-title">` con `<h3 id="account-password-title">Contraseña de la cuenta</h3>` y el texto `{ACCOUNT_PASSWORD_HINT} Es distinta de la contraseña de tu espacio cifrado.`
- Campos con `<label>` visible, exactamente: «Contraseña actual de la cuenta» (`autoComplete="current-password"`), «Nueva contraseña de la cuenta» (`new-password`), «Repetir la nueva contraseña de la cuenta» (`new-password`). Botón `type="submit"` «Cambiar contraseña de la cuenta», con `aria-disabled` mientras envía (no `disabled`, patrón del repo).
- Validación local: repetición distinta → error en el campo repetir: «Las dos contraseñas nuevas no coinciden.»; `accountPasswordProblem` → error en el campo nueva. Los errores de `ApiError.fields.current_password` / `fields.password` van al campo respectivo; `SAME_PASSWORD_ERROR` va al campo nueva; un `429` u otro error, a un `<p role="alert">` general. Cada campo con error lleva `aria-invalid="true"` y `aria-describedby` hacia su `<p id=…>` de error; el foco va al primer campo con error.
- Éxito: limpia los tres campos y muestra `<p role="status">Cambiaste la contraseña de tu cuenta. Se cerraron las sesiones de tus otros dispositivos.</p>`.
- Estilos con las clases y tokens existentes (`password-form`, `export-block`, `error-line`); área táctil ≥ 24×24, contraste AA en claro y oscuro, como el resto de `Goals`.

**`docs/FUNCIONALIDADES.md`:** una viñeta en la sección de cuenta que describa: registro sin sesión automática (registro + inicio de sesión), política 12 caracteres con letras y números, cambio de contraseña de la cuenta (cierra las demás sesiones), vuelta a iniciar sesión ante 401, y que el acceso de demostración solo existe en builds sin API real.

**Test de aceptación completo — `tests/authgate-demo.test.ts`:**
```ts
import { afterEach, describe, expect, it, vi } from 'vitest';
import { createElement } from 'react';
import { renderToStaticMarkup } from 'react-dom/server';

const state = vi.hoisted(() => ({ env: {} as Record<string, string>, mode: 'mock' as 'mock' | 'live', notice: null as string | null }));
vi.mock('../src/services/apiConfig', async importOriginal => ({ ...(await importOriginal<typeof import('../src/services/apiConfig')>()), apiBuildEnv: () => state.env }));
vi.mock('../src/context/AppContext', () => ({
  useApp: () => ({ settings: { mode: state.mode, apiUrl: 'https://api-calify.hefesto-studio.cl', audioEnabled: true }, profile: null, signIn: vi.fn(), signUp: vi.fn(), sessionNotice: state.notice }),
}));
const { AuthGate } = await import('../src/components/AuthGate');
const html = () => renderToStaticMarkup(createElement(AuthGate));
afterEach(() => { state.env = {}; state.mode = 'mock'; state.notice = null; });

describe('AuthGate: acceso de demostración y aviso de sesión', () => {
  it('build sin API real y modo demo: botón de 1 clic y aviso de demostración', () => {
    const out = html();
    expect(out).toContain('Entrar en 1 clic');
    expect(out).toContain('Acceso de demostración');
  });
  it('build con API real: ni botón de 1 clic ni textos de demostración, en ningún modo', () => {
    state.env = { PUBLIC_API_MODE: 'live', PUBLIC_API_BASE_URL: 'https://api-calify.hefesto-studio.cl' };
    for (const mode of ['mock', 'live'] as const) {
      state.mode = mode;
      const out = html();
      expect(out).not.toContain('Entrar en 1 clic');
      expect(out).not.toMatch(/demostraci[oó]n|demo|mock/i);
      expect(out).not.toContain('demo@calify.local');
    }
  });
  it('muestra el aviso de sesión caducada como estado', () => {
    state.mode = 'live';
    state.notice = 'Tu sesión se cerró. Vuelve a iniciar sesión.';
    expect(html()).toMatch(/<p[^>]*role="status"[^>]*>Tu sesión se cerró\. Vuelve a iniciar sesión\.<\/p>/);
  });
});
```
(El literal `demo@calify.local` no debe quedar en el HTML; puede quedar en el código del manejador `quickDemo`.)

**Test de aceptación completo — `e2e/cuenta-contrato.e2e.ts`:**
```ts
import { test, expect, type Page } from '@playwright/test';
import { createFakeVaultServer, type FakeVaultServer } from '../tests/support/fakeVaultServer';
import { PASS, goTo, openFresh } from './support/app';
import { ACCOUNT_EMAIL, ACCOUNT_PASS, acceptConsent, newDevice, signIn, switchToLive, syncNow, type Device } from './support/sync';

test.describe.configure({ mode: 'serial' });
let server: FakeVaultServer;
let d: Device;

test.beforeEach(async ({ browser }) => {
  test.setTimeout(120_000);
  server = createFakeVaultServer();
  d = await newDevice(browser, server);
  await openFresh(d.page);
  await switchToLive(d.page);
  await expect(d.page.getByRole('heading', { name: 'Bienvenido de nuevo.' })).toBeVisible();
});
test.afterEach(async () => { await d?.context.close(); });

async function register(page: Page, password: string): Promise<void> {
  await page.getByRole('button', { name: 'Crear cuenta nueva' }).click();
  await expect(page.getByRole('heading', { name: 'Crea tu espacio.' })).toBeVisible();
  await page.getByLabel('Nombre', { exact: true }).fill('Persona de prueba');
  await page.getByLabel('Correo electrónico').fill(ACCOUNT_EMAIL);
  await page.locator('input[autocomplete="new-password"]').fill(password);
  await page.getByRole('button', { name: 'Crear cuenta', exact: true }).click();
}
const authCalls = () => server.log.filter(e => e.path.startsWith('/api/v1/auth/')).map(e => `${e.method} ${e.path} ${e.status}`);
const accountForm = (page: Page) => page.getByRole('form', { name: 'Contraseña de la cuenta' });

test('registrarse llama a register y luego a login con los mismos datos, y queda dentro', async () => {
  await register(d.page, ACCOUNT_PASS);
  await expect(d.page.getByRole('button', { name: 'Cerrar sesión (Persona de prueba)' }).first()).toBeVisible();
  expect(authCalls()).toEqual(['POST /api/v1/auth/register 200', 'POST /api/v1/auth/login 200']);
  const login = server.log.find(e => e.path === '/api/v1/auth/login');
  expect(JSON.parse(login?.body ?? '{}')).toMatchObject({ email: ACCOUNT_EMAIL, password: ACCOUNT_PASS });
});

test('una contraseña sin números no sale al servidor; la regla se anuncia junto al campo', async () => {
  await d.page.getByRole('button', { name: 'Crear cuenta nueva' }).click();
  await expect(d.page.locator('input[autocomplete="new-password"]')).toHaveAccessibleDescription('Al menos 12 caracteres, con letras y números.');
  await d.page.getByRole('button', { name: 'Ya tengo cuenta' }).click();
  await register(d.page, 'solamente-letras-largas');
  await expect(d.page.getByRole('alert')).toHaveText('La contraseña de la cuenta debe combinar letras y números.');
  expect(authCalls()).toEqual([]);
});

test('si el correo ya tenía cuenta con otra contraseña, el mensaje es neutro', async () => {
  server.accountPassword = 'otra-clave-distinta-1';
  await register(d.page, ACCOUNT_PASS);
  await expect(d.page.getByRole('alert')).toHaveText('No pudimos iniciar sesión con esos datos. Si ya tienes cuenta, entra con tu contraseña.');
  await expect(d.page.getByText(/ya ha sido registrado|ya existe|ya tiene cuenta/i)).toHaveCount(0);
});

test('429 al iniciar sesión: mensaje con Retry-After y un solo intento', async () => {
  server.throttle = { path: '/api/v1/auth/login', retryAfter: 30 };
  await signIn(d.page);
  await expect(d.page.getByRole('alert')).toHaveText('Demasiados intentos. Espera 30 segundos y vuelve a probar.');
  expect(authCalls()).toEqual(['POST /api/v1/auth/login 429']);
});

test('cambiar la contraseña de la cuenta: error en su campo y luego éxito', async () => {
  server.accountPassword = ACCOUNT_PASS;
  await signIn(d.page);
  await goTo(d.page, 'Mis metas');
  const form = accountForm(d.page);
  const current = form.getByLabel('Contraseña actual de la cuenta');
  await current.fill('equivocada-000x');
  await form.getByLabel('Nueva contraseña de la cuenta', { exact: true }).fill('cuenta-nueva-e2e-77');
  await form.getByLabel('Repetir la nueva contraseña de la cuenta').fill('cuenta-nueva-e2e-77');
  await form.getByRole('button', { name: 'Cambiar contraseña de la cuenta' }).click();
  await expect(current).toHaveAttribute('aria-invalid', 'true');
  await expect(current).toHaveAccessibleDescription(/La contraseña actual no es correcta\./);
  await expect(current).toBeFocused();
  await current.fill(ACCOUNT_PASS);
  await form.getByRole('button', { name: 'Cambiar contraseña de la cuenta' }).click();
  await expect(form.getByRole('status')).toHaveText('Cambiaste la contraseña de tu cuenta. Se cerraron las sesiones de tus otros dispositivos.');
  expect(server.accountPassword).toBe('cuenta-nueva-e2e-77');
  await expect(current).toHaveValue('');
});

test('la contraseña nueva de la cuenta no puede ser la del espacio cifrado', async () => {
  server.accountPassword = ACCOUNT_PASS;
  await signIn(d.page);
  await goTo(d.page, 'Mis metas');
  const form = accountForm(d.page);
  await form.getByLabel('Contraseña actual de la cuenta').fill(ACCOUNT_PASS);
  const next = form.getByLabel('Nueva contraseña de la cuenta', { exact: true });
  await next.fill(PASS);
  await form.getByLabel('Repetir la nueva contraseña de la cuenta').fill(PASS);
  await form.getByRole('button', { name: 'Cambiar contraseña de la cuenta' }).click();
  await expect(next).toHaveAttribute('aria-invalid', 'true');
  await expect(next).toHaveAccessibleDescription(/no puede ser la de tu cuenta/);
  expect(server.log.filter(e => e.path === '/api/v1/me/password')).toHaveLength(0);
});

test('en modo demo, crear cuenta registra y entra (sin API)', async ({ browser }) => {
  const demo = await newDevice(browser, createFakeVaultServer());
  try {
    await openFresh(demo.page);
    await demo.page.getByRole('button', { name: 'Iniciar sesión', exact: true }).click();
    await register(demo.page, 'demo-clave-1');
    await expect(demo.page.getByRole('button', { name: /^Cerrar sesión \(/ }).first()).toBeVisible();
  } finally { await demo.context.close(); }
});

test('un 401 con la sesión abierta lleva a iniciar sesión con aviso', async () => {
  await signIn(d.page);
  await acceptConsent(d.page);
  server.signedIn = false;
  await syncNow(d.page);
  await expect(d.page.getByRole('heading', { name: 'Bienvenido de nuevo.' })).toBeVisible({ timeout: 20_000 });
  await expect(d.page.getByRole('status').filter({ hasText: 'Tu sesión se cerró. Vuelve a iniciar sesión.' })).toBeVisible();
});
```
Si un selector del E2E choca con otro elemento de la app (por ejemplo, dos `role="alert"` visibles), se corrige el componente para que la pantalla tenga un solo mensaje de cada tipo, no el selector. Si un paso de `e2e/support` no aplica tal cual (p. ej. `acceptConsent` necesita otro estado), se ajusta el soporte sin cambiar lo que el test afirma.

**Verificación:**
```bash
bash $S/verificar.sh contrato-cuenta-pwa 2 --rojo 'npx vitest run tests/authgate-demo.test.ts'
bash $S/verificar.sh contrato-cuenta-pwa 2 'npx vitest run tests/authgate-demo.test.ts tests/api-contrato-cuenta.test.ts tests/account-cableado.test.ts && npm run build && npx playwright test e2e/cuenta-contrato.e2e.ts --project=chromium'
```
Salida esperada: Vitest `3 passed (3)` archivos; build sin errores; Playwright `8 passed`.

## Tarea 3: Verificación completa de la rama

Sin cambios de código salvo los que exijan las suites. Comandos (uno a la vez; esperar ≥ 8 GB libres con `awk '/MemAvailable/{exit !($2>8000000)}' /proc/meminfo`):
```bash
bash $S/verificar.sh contrato-cuenta-pwa 3 'npx vitest run'
bash $S/verificar.sh contrato-cuenta-pwa 3 'npm run check'
bash $S/verificar.sh contrato-cuenta-pwa 3 'npm run build'
bash $S/verificar.sh contrato-cuenta-pwa final 'npx playwright test --project=chromium'
```
Salida esperada: Vitest todos los archivos `passed` (ninguno `failed`); `npm run check` (astro check + `tsc --noEmit`) con `0 errors`; build OK; Playwright todos `passed`.
Commits locales en español, uno por tarea, con `git commit --only -- <rutas>`. Sin `Co-Authored-By` ni atribución a IA.

## Fuera de alcance

- Cualquier cambio en `calify-fit-api` (el contrato ya está escrito allá).
- Verificación de correo y recuperación de contraseña por correo (la API no la tiene).
- Ramas no integradas aquí: `bugfix/minimax-boveda-lapida`, `bugfix/minimax-boveda-contrasena-avisos`, `feature/minimax-cuenta-derechos`, `bugfix/minimax-csp-sin-inline`.
- Cambiar la contraseña del espacio cifrado (bóveda), el modo demo local de `Goals` («Demo / Local») y `src/services/mock.ts` salvo lo que pida la Tarea 1.
- `.github/workflows/*`, `public/_headers`, CSP, `Dockerfile`, `nginx.conf`.
- `AppContext.refresh` (`src/context/AppContext.tsx:174-178`) que sigue leyendo `mock.dashboard()`/`mock.weightHistory()` en modo conectado: hallazgo previo, se reporta aparte.
- Modelar varias cuentas o varias sesiones en el servidor simulado.
- Quitar el `Idempotency-Key` u otro rodeo de pagos (punto 4 del contrato: la PWA no cambia).

PLAN_LISTO
