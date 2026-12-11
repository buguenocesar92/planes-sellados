# Plan: integrar feature/minimax-cuenta-derechos en feature/claude-integracion-20261121

Worktree: `/tmp/ai-worktrees/calify-fit-integra-cuenta-derechos` (rama local `integra/cuenta-derechos-20261121`,
creada desde `origin/feature/claude-integracion-20261121` = 157c62c). La rama a integrar ya fue aprobada por Codex
(ronda 4, HEAD 094ea9c). Este plan cubre SOLO la resolución de conflictos y la convivencia semántica de las dos líneas.

Node: `export PATH=$HOME/.nvm/versions/node/v22.23.4/bin:$PATH`. Dependencias ya instaladas (`npm ci`).

## Diagnóstico

`git merge --no-ff feature/minimax-cuenta-derechos` (base común b9e6289) deja 6 archivos en conflicto. La rama de
integración trajo el **contrato nuevo de la cuenta** (8905d52, e513880, 84c88ab, 2bfd109): el registro ya no abre sesión
(`register` devuelve `data:null`, después hay `login`), el login valida la contraseña, existe el cambio de contraseña
de cuenta (`PUT /api/v1/me/password`) y borradores en memoria (`clearDrafts`). La rama de cuenta-derechos trajo
exportación (`GET /api/v1/me/export`) y supresión (`DELETE /api/v1/me`) con vínculo bóveda↔cuenta (`user.id`).

1. `src/context/AppContext.tsx` (6 bloques):
   - imports (l.22-31): hay que conservar `hasDraft,parseDrafts,type Drafts` (HEAD) y TODO lo de la rama
     (`VAULT_DB_NAME`, `../services/account`, `AccountBindingConflictError`).
   - `bindAccount` (l.56-68): conservar `loginAfterRegister` y `REGISTER_LOGIN_NEUTRAL` de HEAD y la firma
     `bindAccount(accountId?:string|null)` de la rama.
   - `prepare`/`useEspacioSeguro` (l.228-240): forma de la rama (sincroniza solo si la cuenta coincide, quinto argumento
     de `useEspacioSeguro`) + desestructurar `getDraft,setDraft,clearDrafts` de HEAD.
   - `saveSettings`/`signIn`/`signUp`/`changeAccountPassword`/`signOut` (l.306-325): `saveSettings` con la firma de
     HEAD (`string|null`, sin `setError`). `signIn` y `signUp` llevan `assertNoPendingDeletion()` al inicio (rama) y
     `setSessionNotice(null)` (HEAD). **`signUp` sigue el contrato de HEAD** (`accountPasswordProblem`,
     `api.register` y luego `loginAfterRegister`) y ata la bóveda con el id de la RESPUESTA DEL LOGIN:
     `bindAccount(response.data.user.id)` — `register` devuelve `data:null` y no tiene `user`.
     `changeAccountPassword` (HEAD) re-ata con `bindAccount(session.user.id)` para no perder el vínculo de cuenta.
   - `eraseDemo`/`deleteAccount` (l.327-367): `eraseDemo` con `clearDrafts()` (HEAD) y todo el bloque de la rama
     (`accountBinding`, `exportAccount`, `eraseLocalAccount`, `resetAfterDeletion`, `deleteAccount`).
     `resetAfterDeletion` además llama a `clearDrafts()` y `setSessionNotice(null)`: tras suprimir la cuenta no puede
     quedar ningún borrador de salud en memoria ni un aviso de sesión viejo.
   - `value` del Provider (l.369-375): unión de ambos (HEAD: `setAudioEnabled` con llaves, `announcement,announce`,
     `changeAccountPassword,sessionNotice`, `getDraft,setDraft`; rama: `exportAccount,deleteAccount`).
2. `src/components/views/Goals.tsx` (2 bloques, l.15-23 y 48-58): importar `AccountPasswordForm` (HEAD) y
   `AccountDeleteDialog` (rama); `useApp()` con la unión de campos (`announce` + `exportAccount,deleteAccount`) y los
   estados de ambos (`connError`, `urlRef` de HEAD; `exportBusy/exportError/deleteOpen/deleteBusy/deleteError` de la
   rama). `updateEndpoint` es la versión de HEAD (rechazo en el formulario, `announce`); `exportAccountFile` y
   `confirmDeleteAccount` de la rama. En el JSX se renderizan los dos (formulario de contraseña de cuenta y diálogo de
   supresión); no se elimina ninguno.
3. `src/services/api.ts` (l.360-375): conservar `changeAccountPassword` (HEAD) **y** `forgetSession` (rama), como
   métodos separados. No cambiar `ACCOUNT_ROUTES`.
4. `src/styles/global.css` (l.178-204): conservar las reglas de ambos lados (unión; sin duplicar selectores idénticos).
5. `tests/support/fakeVaultServer.ts` (3 bloques + diferencias sin conflicto):
   - tipos: `FakeThrottlePath`/`FakeThrottle` (HEAD) **y** `RequestBarrier` (rama).
   - `accountPassword`: semántica de HEAD (`string|null`, `null` = el primer `register` o `login` fija la contraseña).
     Login: si `accountPassword!==null` y no coincide → 422 (HEAD); si es `null` y llega `password` string, se fija;
     responde `user.id = ACCOUNT_ID` (constante de la rama, `'1'`). Register: como HEAD (no abre sesión).
     Si algún test de la rama dependía del valor inicial `'cuenta-de-prueba'`, se adapta el test para fijar
     `server.accountPassword` o iniciar sesión con esa contraseña (sin quitar aserciones).
   - rutas: `PUT /api/v1/me/password` (HEAD) **y** `GET /api/v1/me/export` + `DELETE /api/v1/me` (rama). El DELETE
     compara contra `accountPassword` vigente (así un cambio de contraseña invalida la anterior).
   - throttle (HEAD) y barrera por petición (rama) conviven: `handle` sigue síncrono (lo usa `server.fetch`) y
     `handleAsync` de la rama (espera la barrera y llama a `handle`) lo usa Playwright (`e2e/support/sync.ts`).
   - el log guarda `body: null` SOLO para `/api/v1/me` (como en la rama). `PUT /api/v1/me/password` conserva su cuerpo
     en el log: `tests/api-contrato-cuenta.test.ts:83-85` verifica ese payload y no se toca.
   (Crítica de Antigravity gemini-4-hydrogen-high, 21-nov: objeción sobre `/me/password` aceptada y corregida aquí.)
6. `verificar.sh` (add/add): conservar la versión de HEAD sin cambios (es un artefacto por tarea; la verificación de
   esta integración se registra con `verificar.sh` de la skill). `package.json`/`package-lock.json` se fusionan solos
   (la rama agrega `jsdom`, `@testing-library/*` y el script `lint`): se aceptan tal cual llegan del merge.
7. Después de resolver, los tests de la rama (`tests/account*.test.ts*`, `tests/sync-suspension.test.ts`,
   `e2e/cuenta-derechos.e2e.ts`) deben pasar con el contrato nuevo. Si un test de la rama hace registro y espera
   sesión abierta, se adapta al flujo nuevo (registro + login) manteniendo todas sus aserciones de supresión/exportación.
   Igual para tests de HEAD. **No** se borra, salta (`skip`/`only`/`fixme`) ni debilita ningún test.

## Patrones de diseño (Refactoring Guru)

No. Es una resolución de conflictos de fusión: se conservan la fachada (`services/account.ts`) y el cliente
(`ApiClient`) tal como ya fueron aprobados en cada rama; no se introduce ninguna abstracción nueva.

## Tarea 1: concluir la fusión resolviendo los conflictos

Pasos:
1. `git -C /tmp/ai-worktrees/calify-fit-integra-cuenta-derechos merge --no-ff feature/minimax-cuenta-derechos -m "Integra feature/minimax-cuenta-derechos (aprobada por Codex, ronda 4)"`
2. Resolver los 6 archivos según el Diagnóstico. Ningún marcador `<<<<<<<`, `=======`, `>>>>>>>`, `|||||||` puede quedar.
3. `git add` de los archivos resueltos y `git commit --no-edit` (cierra el commit de fusión con dos padres:
   157c62c y 094ea9c). Prohibido `rebase`, `reset`, `--amend` posterior al merge o `push`.
4. Tras el commit de fusión: `npm ci --no-audit --no-fund` (la rama trae dependencias nuevas de test).
5. Si tras la fusión hay que adaptar tests o código para que la suite pase, va en commits normales posteriores al merge.

Test de aceptación: el mismo de la Tarea 2 más las suites completas.

Comandos y salida esperada:
- `grep -rnE '^(<<<<<<<|=======|>>>>>>>|\|\|\|\|\|\|\|)( |$)' src tests e2e verificar.sh` → sin salida (código 1).
- `git log --merges -1 --format=%P` → `157c62c83d0ef3d7b2d23e1bed69f4cdc6b888f6 094ea9c18e809cb8547fe913fe80bfc63ba5e4ee`.
- `git diff --quiet 157c62c HEAD -- verificar.sh` → código 0.
- `npm run check` → `0 errors`.

Registrar con `bash $S/verificar.sh integra-cuenta-derechos 1 '<comando>'`.

## Tarea 2: prueba de convivencia del contrato nuevo y la supresión

Crear `tests/integracion-cuenta-derechos.test.ts` con EXACTAMENTE este contenido (no modificarlo para que pase:
si falla, se corrige el código o el servidor de prueba):

```ts
import 'fake-indexeddb/auto';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { ApiClient } from '../src/services/api';
import { AccountRequestError, deleteAccount, type MarkStorage } from '../src/services/account';
import { ACCOUNT_ID, createFakeVaultServer, type FakeVaultServer } from './support/fakeVaultServer';

// Aceptación de la integración de feature/minimax-cuenta-derechos sobre la rama de integración:
// el contrato nuevo de la cuenta (registro sin sesión, login que valida la contraseña, cambio de
// contraseña) y la supresión de la cuenta tienen que convivir en el mismo servidor de prueba.
vi.mock('../src/services/vault/workerEngine', async () => ({ createWorkerEngine: (await import('./support/core')).directEngine }));
vi.setConfig({ testTimeout: 60_000, hookTimeout: 60_000 });

const API = 'https://api.prueba.test';
const EMAIL = 'persona@prueba.test';
const CUENTA_PASS = 'cuenta-segura-123';
const CUENTA_NUEVA = 'cuenta-nueva-segura-456';
let server: FakeVaultServer;
beforeEach(() => { server = createFakeVaultServer(); server.consent = true; vi.stubGlobal('fetch', server.fetch); });
afterEach(() => { vi.unstubAllGlobals(); });
const live = (): ApiClient => { const c = new ApiClient(); c.setConfig('live', API, 'cookie'); return c; };
const memoryStorage = (): MarkStorage => { const m = new Map<string, string>(); return { getItem: k => m.get(k) ?? null, setItem: (k, v) => { m.set(k, v); }, removeItem: k => { m.delete(k); } }; };
const binding = { boundAccountId: ACCOUNT_ID, sessionAccountId: ACCOUNT_ID };
const deletes = () => server.log.filter(e => e.method === 'DELETE' && e.path === '/api/v1/me');

async function registerAndLogin(c: ApiClient): Promise<string> {
  server.signedIn = false;
  const reg = await c.register('Persona', EMAIL, CUENTA_PASS);
  expect(reg.data).toBeNull();
  const res = await c.login(EMAIL, CUENTA_PASS);
  c.setToken(res.data.token);
  return res.data.user.id;
}

describe('integración: contrato nuevo de la cuenta + derechos de cuenta', () => {
  it('el login tras el registro devuelve la cuenta con la que se ata la bóveda', async () => {
    const c = live();
    expect(await registerAndLogin(c)).toBe(ACCOUNT_ID);
  });

  it('el login con otra contraseña sigue respondiendo 422 después del registro', async () => {
    const c = live();
    await registerAndLogin(c);
    server.signedIn = false;
    await expect(c.login(EMAIL, 'otra-clave-segura-99')).rejects.toMatchObject({ status: 422 });
  });

  it('suprime la cuenta con la contraseña del registro y no deja la contraseña en el registro de peticiones', async () => {
    const c = live();
    await registerAndLogin(c);
    const eraseLocal = vi.fn(async () => undefined);
    await deleteAccount({ mode: 'live', send: c.send, password: CUENTA_PASS, eraseLocal, eraseMock: async () => undefined, forgetSession: () => c.forgetSession(), storage: memoryStorage(), binding });
    expect(eraseLocal).toHaveBeenCalledTimes(1);
    expect(deletes().map(e => e.status)).toEqual([200]);
    expect(deletes()[0]?.body).toBeNull();
  });

  it('tras cambiar la contraseña, la anterior ya no suprime la cuenta y la nueva sí', async () => {
    const c = live();
    await registerAndLogin(c);
    await c.changeAccountPassword(CUENTA_PASS, CUENTA_NUEVA);
    const eraseLocal = vi.fn(async () => undefined);
    const options = { mode: 'live' as const, send: c.send, eraseLocal, eraseMock: async () => undefined, forgetSession: () => c.forgetSession(), binding };

    const old = deleteAccount({ ...options, password: CUENTA_PASS, storage: memoryStorage() });
    await expect(old).rejects.toBeInstanceOf(AccountRequestError);
    await expect(old).rejects.toMatchObject({ status: 422, code: 'current_password' });
    expect(eraseLocal).not.toHaveBeenCalled();

    await deleteAccount({ ...options, password: CUENTA_NUEVA, storage: memoryStorage() });
    expect(eraseLocal).toHaveBeenCalledTimes(1);
    expect(deletes().map(e => e.status)).toEqual([422, 200]);
  });

  it('la limitación de tasa del cambio de contraseña sigue funcionando junto a la supresión', async () => {
    const c = live();
    await registerAndLogin(c);
    server.throttle = { path: '/api/v1/me/password', retryAfter: 30 };
    await expect(c.changeAccountPassword(CUENTA_PASS, CUENTA_NUEVA)).rejects.toMatchObject({ status: 429 });
    expect(server.accountPassword).toBe(CUENTA_PASS);
  });
});
```

Comandos y salida esperada (registrar con `verificar.sh integra-cuenta-derechos 2 …`):
- `npx vitest run tests/integracion-cuenta-derechos.test.ts` → `5 passed`.
- `grep -nE "bindAccount\(response\.data\.user\.id\)" src/context/AppContext.tsx` → 2 líneas (signIn y signUp).
- `grep -nE "clearDrafts\(\)" src/context/AppContext.tsx` → al menos 2 (eraseDemo y resetAfterDeletion).
- `grep -rnE "\.(skip|only|fixme)\(" tests e2e | grep -v node_modules` → no aparece ninguna línea nueva respecto de
  157c62c ni de 094ea9c.

## Tarea final: suites completas (una a la vez, con ≥ 8 GB libres)

Registrar cada una con `bash $S/verificar.sh integra-cuenta-derechos final '<comando>'`:
- `npx vitest run` → todos los archivos `passed`, 0 fallidos.
- `npm run check` → `0 errors`.
- `npm run build` → termina con código 0.
- `npm run lint` → código 0.
- `E2E_PORT=4631 npx playwright test --project=chromium` (puerto propio: otros carriles usan 4517) → 0 `failed` (incluye `e2e/cuenta-derechos.e2e.ts` y `e2e/cuenta-contrato.e2e.ts`).

Antes de cada suite: `awk '/MemAvailable/{exit !($2>8000000)}' /proc/meminfo`.

## Fuera de alcance

- Cualquier cambio funcional nuevo fuera de lo necesario para que ambas líneas convivan.
- Commits de la bóveda (lápidas, 760d3f2..4ae668a) y las ramas `bugfix/minimax-boveda-*`, `bugfix/claude-panel-datos-reales`.
- Editar a mano `package.json`, `package-lock.json` (solo se aceptan los cambios que trae el merge), `playwright.config.ts`, `astro.config.*`, workflows, `docs/`, la skill y `.superpowers/` de otros slugs.
- `git push`, rebase, reset, reescribir historia, fusionar a `main`/`develop`.

PLAN_LISTO
