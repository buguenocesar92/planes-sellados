## Diagnóstico

- La rama ya contiene las tareas funcionales de cuenta: `src/services/account.ts:1-148`, `src/services/api.ts:237-286`, `src/context/AppContext.tsx:190-208`, `src/components/AccountDeleteDialog.tsx:1-120` y `src/components/views/Goals.tsx:30-65`.
- Todo tráfico pasa por `ApiClient.send()` y las rutas de cuenta no están en `UNSIGNED_ROUTES`; por tanto `/api/v1/me/export` y `/api/v1/me` se firman mediante el gateway (`src/services/api.ts:14-15`, `src/services/api.ts:103-121`, `src/services/api.ts:181-195`, `src/services/api.ts:237-250`).
- La fachada ya distingue un fallo remoto (`AccountRequestError`) de un fallo de limpieza posterior (`AccountCleanupError`) en `src/services/account.ts:34-56` y `src/services/account.ts:121-140`.
- El `syncLoop` se detiene y espera la pasada en curso antes del borrado (`src/context/AppContext.tsx:194-200`, `src/services/vault/syncRuntime.ts:23-56`). El cambio local actual ya evita reanudarlo cuando recibe `AccountCleanupError` (`src/context/AppContext.tsx:18`, `src/context/AppContext.tsx:199-207`); debe conservarse.
- La limpieza local existente cubre fotos, bóveda vigente, bóveda legacy, ajustes, huellas de cuenta y Cache Storage (`src/context/AppContext.tsx:193`, `src/services/healthStore.ts:97-101`, `src/services/photoVault.ts:30-31`, `src/services/store.ts:15-28`, `src/services/account.ts:143-148`).
- La exportación se genera desde el objeto de la fachada usando `Blob` y `URL.createObjectURL` (`src/components/views/Goals.tsx:30-35`). El diálogo exige `/^ELIMINAR$/` y atrapa/restaura el foco (`src/components/AccountDeleteDialog.tsx:27-57`).
- Las tareas anteriores están cubiertas por `tests/account.test.ts`, `tests/account-ui-cableado.test.ts`, `tests/sync-suspension.test.ts` y `e2e/cuenta-derechos.e2e.ts`. La prueba Vitest focalizada actual pasa: `3 files passed`, `10 tests passed`.
- La revisión 1 ya fue corregida: `.prettierrc.json` no existe y `e2e/support/sync.ts:6` conserva `ORIGIN = 'http://127.0.0.1:4517'`.
- La revisión 2 ya fue corregida: el modo mock no llama `eraseLocal` ni `forgetSession`, y el E2E comprueba palabras incorrectas (`e2e/cuenta-derechos.e2e.ts:90-103`).
- El ítem repetido sigue siendo insuficiente: `tests/support/fakeVaultServer.ts:72-76`, `tests/support/fakeVaultServer.ts:355-362`, `e2e/support/sync.ts:17-23` y `e2e/cuenta-derechos.e2e.ts:279-314` bloquean cualquier `PUT/POST` y usan `waitForTimeout(750)`. Eso no identifica una escritura concreta de sincronización ni prueba la barrera mediante una promesa de llegada.
- Los endpoints reales de cuenta pertenecen al backend externo; este checkout no debe modificar `backend-kit` (`docs/superpowers/specs/2026-11-14-boveda-nucleo-design.md:342-372`).
- No se leyeron credenciales, tokens, claves, certificados ni archivos `.env`. El worktree tiene cambios locales del usuario; no deben descartarse.

## Patrones de diseño (Refactoring Guru)

**Sí** — Fachada (`Facade`).

`account.ts` ofrece una interfaz única para transporte firmado, exportación local, bóveda, fotos, sesión, datos legacy y cachés.

**REGLA DE CONVENIENCIA:** conveniente cuando una clase inyecta o referencia 6 o más dependencias distintas; con 5 o menos no conviene.

Consulta local realizada con `claude-arquitecto.sh patron facade`.

Enlace oficial: [Facade — Refactoring Guru](https://refactoring.guru/es/design-patterns/facade).

## Cambios al plan

No cambian los criterios de aceptación. Se conserva todo lo ya implementado y se reemplaza únicamente la barrera global `holdWrites()` por una barrera asociada a método y ruta, sin `waitForTimeout()`.

## Tarea 1: Fachada de cuenta y transporte firmado — ya cumplida

**Archivos exactos**

Ya creados o modificados; no rehacerlos:

- `src/services/account.ts`
- `src/services/api.ts`
- `tests/account.test.ts`
- `tests/support/fakeVaultServer.ts`

**Contrato que debe conservarse**

- `GET /api/v1/me/export` se ejecuta mediante `send()` sin query ni body.
- `DELETE /api/v1/me` se ejecuta mediante `send()` y sólo después de una respuesta 2xx comienza la limpieza local.
- `AccountCleanupError` sólo envuelve errores de `eraseLocal()`.
- En modo mock se ejecuta únicamente `eraseMock()`.
- `api.forgetSession()` no realiza una petición de red.

**Test TDD ya existente**

`tests/account.test.ts` prueba exportación, error remoto, modo mock, limpieza local posterior y reintento de firma del gateway.

**Comando**

```bash
npm test -- --run tests/account.test.ts
```

**Salida esperada**

```text
Test Files  1 passed
Tests       5 passed
```

**Criterios de aceptación**

- No hay `fetch()` fuera de `src/services/api.ts`.
- La firma v2 se reintenta una sola vez ante rechazo `401` del gateway.
- Un fallo remoto no toca el dispositivo.
- Un fallo de limpieza produce `AccountCleanupError`.

## Tarea 2: Integración UI y diálogo accesible — ya cumplida

**Archivos exactos**

No rehacer:

- `src/context/AppContext.tsx`
- `src/components/AccountDeleteDialog.tsx`
- `src/components/views/Goals.tsx`
- `src/styles/global.css`
- `tests/account-ui-cableado.test.ts`

**Contrato que debe conservarse**

- El botón live sólo aparece con `settings.mode === 'live' && session !== null`.
- El botón mock existente sigue usando `eraseDemo`.
- La confirmación válida es exactamente `/^ELIMINAR$/`.
- El botón definitivo permanece deshabilitado con palabra incorrecta o mientras `busy`.
- El diálogo usa `role="dialog"`, `aria-modal="true"`, `aria-describedby`, Escape, foco atrapado y controles de mínimo 44×44.
- La exportación se descarga únicamente desde `JSON.stringify(await exportAccount())` dentro de un `Blob`.

**Test TDD ya existente**

`tests/account-ui-cableado.test.ts` prueba el cableado de contexto, diálogo WCAG, confirmación textual, `URL.createObjectURL` y `prefers-reduced-motion`.

**Comando**

```bash
npm test -- --run tests/account-ui-cableado.test.ts
```

**Salida esperada**

```text
Test Files  1 passed
Tests       3 passed
```

**Criterios de aceptación**

- El servidor falla: el diálogo muestra el mensaje y no se borra el dispositivo.
- El servidor responde 2xx: se limpia bóveda, fotos, ajustes, sesión y cachés.
- El modo mock nunca llama `/api/v1/me`.
- No se incluyen datos de salud en URLs, logs o telemetría.

## Tarea 3: Sincronización suspendible — ya cumplida

**Archivos exactos**

No revertir:

- `src/services/vault/syncRuntime.ts`
- `tests/sync-suspension.test.ts`
- `src/context/AppContext.tsx`

**Contrato que debe conservarse**

`SyncLoop.suspend()` debe:

1. Marcar el loop como suspendido.
2. Cancelar temporizadores.
3. Esperar `this.running` si existe.
4. Impedir nuevas pasadas mientras esté suspendido.

`resume()` sólo debe usarse si el borrado remoto no llegó a completarse.

**Test TDD ya existente**

`tests/sync-suspension.test.ts` prueba que una pasada en curso se espera, que no arrancan nuevas pasadas suspendido y que un fallo no deja la suspensión colgada.

**Comando**

```bash
npm test -- --run tests/sync-suspension.test.ts
```

**Salida esperada**

```text
Test Files  1 passed
Tests       2 passed
```

## Tarea 4: Verificación registrada — ya cumplida

**Archivos exactos**

No modificar ni recrear:

- `verificar.sh`
- `package.json`
- `package-lock.json`
- `e2e/support/sync.ts`
- `.prettierrc.json`

`ORIGIN` debe permanecer exactamente en `e2e/support/sync.ts:6`:

```ts
export const ORIGIN = 'http://127.0.0.1:4517';
```

**Comando**

```bash
./verificar.sh
```

**Salida esperada**

Con Node.js `>=22.23.4`:

```text
npm run check       exit 0
Vitest              sin FAIL
Playwright          tests passed
Prettier            All matched files use Prettier code style!
npm run build       exit 0
```

El entorno actual tiene Node.js `22.23.2`; `npm run check` termina antes de analizar porque Astro exige `>=22.23.4`. No modificar configuración del repo para ocultar ese requisito.

## Tarea 5: No reanudar tras limpieza local posterior al DELETE

**Archivos exactos**

Conservar el cambio local actual en:

- `src/services/account.ts`
- `src/context/AppContext.tsx`
- `tests/account.test.ts`

No crear otra clase de error ni sustituirla por un booleano paralelo.

**Qué cambiar o verificar**

En `src/services/account.ts` deben existir exactamente estos contratos:

```ts
export class AccountCleanupError extends Error {
  constructor(message: string, public readonly reason: unknown) {
    super(message);
    this.name = 'AccountCleanupError';
  }
}
```

Y la limpieza local debe estar envuelta sólo después de recibir éxito remoto:

```ts
try {
  await options.eraseLocal();
} catch (error) {
  throw new AccountCleanupError(
    'No se pudo limpiar el dispositivo después de suprimir la cuenta.',
    error,
  );
}
```

En `src/context/AppContext.tsx`, el `catch` debe reanudar sólo errores que no sean `AccountCleanupError`:

```ts
catch (error) {
  if (!(error instanceof AccountCleanupError)) {
    syncLoop.current = loop;
    loop?.resume();
  }
  throw error;
}
```

No usar esta forma:

```ts
catch (error) {
  syncLoop.current = loop;
  loop?.resume();
  throw error;
}
```

**Test completo TDD adicional**

Debe permanecer en `tests/account.test.ts`:

```ts
it('si la limpieza local falla tras borrar la cuenta, el error lo distingue', async () => {
  const eraseLocal = vi.fn(async () => {
    throw new Error('IndexedDB bloqueado');
  });
  const forgetSession = vi.fn();

  await expect(
    deleteAccount({
      mode: 'live',
      send: vi.fn(async () => json({ success: true, data: null })),
      eraseLocal,
      eraseMock: vi.fn(async () => undefined),
      forgetSession,
    }),
  ).rejects.toBeInstanceOf(AccountCleanupError);

  expect(forgetSession).not.toHaveBeenCalled();
});
```

**Comando**

```bash
npm test -- --run tests/account.test.ts tests/account-ui-cableado.test.ts tests/sync-suspension.test.ts
```

**Salida esperada**

```text
Test Files  3 passed
Tests       10 passed
```

**Criterios de aceptación**

- Si falla el servidor, el loop se reanuda.
- Si el `DELETE` remoto tuvo éxito y falla `eraseLocal`, el loop permanece detenido.
- Nunca se intenta sincronizar una cuenta ya eliminada.
- `forgetSession()` no se llama si la limpieza local falló antes de terminar.

## Tarea 6: [REPETIDO] Barrera E2E determinista por petición

**Archivos exactos**

Modificar:

- `tests/support/fakeVaultServer.ts`
- `e2e/support/sync.ts`
- `e2e/cuenta-derechos.e2e.ts`

No modificar:

- `e2e/support/sync.ts:6` (`ORIGIN`)
- otros specs E2E
- el mecanismo `context.route`

### 6.1 Servidor falso

Eliminar el mecanismo global actual:

- `writeGate`
- `releaseWriteGate`
- `heldWrites`
- `holdWrites()`
- `releaseWrites()`
- `waitWrites()`
- `heldWrites()`

Añadir en `tests/support/fakeVaultServer.ts`:

```ts
export interface RequestBarrier {
  readonly reached: Promise<void>;
  release(): void;
}
```

Dentro de `createFakeVaultServer()`, añadir una sola barrera pendiente:

```ts
let nextBarrier: {
  method: string;
  path: string | RegExp;
  markReached: () => void;
  released: Promise<void>;
} | null = null;
```

Añadir exactamente una función pública con este contrato:

```ts
blockNext(
  method: 'PUT' | 'POST' | 'DELETE',
  path: string | RegExp,
): RequestBarrier;
```

La implementación debe:

1. Crear `reached` y `released` como promesas separadas.
2. Guardar en `nextBarrier` el método y la ruta.
3. Resolver `reached` cuando la petición coincidente llegue.
4. Resolver `released` sólo al llamar `release()`.
5. Hacer `release()` idempotente.

Añadir un handler asíncrono, sin cambiar el handler síncrono usado por Vitest:

```ts
async function handleAsync(req: FakeRequest): Promise<FakeResponse | null> {
  const barrier = nextBarrier;
  if (barrier !== null) {
    const pathname = new URL(req.url, 'http://fake.invalid').pathname;
    const matchesPath =
      typeof barrier.path === 'string'
        ? pathname === barrier.path
        : (() => {
            barrier.path.lastIndex = 0;
            return barrier.path.test(pathname);
          })();

    if (req.method.toUpperCase() === barrier.method && matchesPath) {
      nextBarrier = null;
      barrier.markReached();
      await barrier.released;
    }
  }
  return handle(req);
}
```

Exponer `handleAsync` y `blockNext` en el objeto retornado por `createFakeVaultServer()`.

### 6.2 Helper Playwright

En `e2e/support/sync.ts`, reemplazar:

```ts
if (req.method() === 'PUT' || req.method() === 'POST') {
  await server.waitWrites();
}
const res = link.offline ? null : server.handle({
  method: req.method(),
  url: req.url(),
  headers: req.headers(),
  body: req.postData(),
  bodyBytes: req.postDataBuffer(),
});
```

por:

```ts
const res = link.offline
  ? null
  : await server.handleAsync({
      method: req.method(),
      url: req.url(),
      headers: req.headers(),
      body: req.postData(),
      bodyBytes: req.postDataBuffer(),
    });
```

Así sólo se bloquea la petición configurada por el test; no se bloquean login, CSRF, consentimiento ni otras escrituras.

### 6.3 Test E2E completo para reemplazar el test repetido

En `e2e/cuenta-derechos.e2e.ts`, sustituir únicamente el test `"una sincronización en curso no puede escribir después del borrado"` por:

```ts
test('una sincronización en curso no puede escribir después del borrado', async ({
  browser,
}) => {
  const server = createFakeVaultServer();
  const device = await liveDevice(browser, server);
  const barrier = server.blockNext(
    'PUT',
    /^\/api\/v1\/vault\/records\/[0-9a-f-]+$/,
  );

  try {
    await goTo(device.page, 'Mis metas');
    await acceptConsent(device.page);
    await goTo(device.page, 'Hoy');

    await device.page
      .getByRole('button', { name: 'Registrar 10 min' })
      .click();

    // Esta promesa sólo se resuelve cuando una escritura real de sincronización
    // alcanzó PUT /api/v1/vault/records/{uuid}.
    await barrier.reached;

    const dialog = await openDeleteDialog(device.page);
    await dialog
      .getByLabel('Escribe ELIMINAR para confirmar')
      .fill('ELIMINAR');

    const confirm = dialog.getByRole('button', {
      name: 'Eliminar mi cuenta definitivamente',
    });

    const deletion = confirm.click();

    // Mientras la escritura concreta siga retenida, DELETE no puede llegar.
    await expect
      .poll(
        () =>
          server.log.filter(
            (entry) =>
              entry.method === 'DELETE' && entry.path === '/api/v1/me',
          ).length,
        { timeout: 1_000 },
      )
      .toBe(0);

    barrier.release();
    await deletion;

    await expect
      .poll(
        () =>
          server.log.filter(
            (entry) =>
              entry.method === 'DELETE' && entry.path === '/api/v1/me',
          ).length,
      )
      .toBe(1);

    await expect(createTitle(device.page)).toBeVisible();
    expect(server.accountDeleted()).toBe(true);

    const deleteIndex = server.log.findIndex(
      (entry) => entry.method === 'DELETE' && entry.path === '/api/v1/me',
    );
    const blockedWriteIndex = server.log.findIndex(
      (entry) =>
        entry.method === 'PUT' &&
        /^\/api\/v1\/vault\/records\/[0-9a-f-]+$/.test(entry.path),
    );

    expect(blockedWriteIndex).toBeGreaterThanOrEqual(0);
    expect(blockedWriteIndex).toBeLessThan(deleteIndex);

    const writesAfterDelete = server.log
      .slice(deleteIndex + 1)
      .filter(
        (entry) => entry.method === 'PUT' || entry.method === 'POST',
      );

    expect(writesAfterDelete).toEqual([]);
    expect(await secureRecordIds(device.page)).toEqual([]);
  } finally {
    barrier.release();
    await device.context.close();
  }
});
```

No añadir `page.waitForTimeout()`. No usar `page.route()` para fabricar la sincronización. La escritura debe llegar al servidor falso a través del gateway y quedar retenida por `handleAsync`.

**Comando**

```bash
npm run test:e2e -- e2e/cuenta-derechos.e2e.ts
```

**Salida esperada**

```text
6 passed
```

**Criterios de aceptación**

- El test espera `barrier.reached` antes de abrir el diálogo.
- La barrera sólo coincide con `PUT /api/v1/vault/records/{uuid}`.
- Mientras la barrera no se libera, no existe `DELETE /api/v1/me` en `server.log`.
- El `DELETE` aparece después del `PUT` retenido.
- No hay ningún `PUT` ni `POST` posterior al `DELETE`.
- No existen `holdWrites`, `waitWrites`, `releaseWrites` ni `waitForTimeout` en el test corregido.
- La petición DELETE conserva la firma v2 comprobada por la aserción existente:

```regex
^t=[1-9][0-9]*,n=[A-Za-z0-9_-]{22},s=[A-Za-z0-9_-]{32},e=[1-9][0-9]*,v2=[0-9a-f]{64}$
```

## Fuera de alcance

- No tocar `backend-kit`.
- No modificar `.github/workflows/*`, `tests/workflows-runner.test.ts` ni otros E2E.
- No cambiar `ORIGIN`, puertos, configuración de Playwright ni el protocolo de firma.
- No crear un cliente HTTP nuevo ni llamar `fetch()` desde React, `account.ts` o la prueba E2E.
- No rehacer las tareas 1–4 ya cumplidas.
- No conservar ni ampliar la barrera global `holdWrites()`.
- No introducir esperas temporales arbitrarias para probar concurrencia.
- No cambiar formatos `calify-fit-vault-v1`, `calify-fit-local-v1` ni backups legacy.
- No exportar contraseñas, claves de recuperación ni secretos.
- No leer, imprimir, copiar ni resumir `.env`, tokens, API keys, certificados, llaves, `auth.json` o archivos sops.
- No hacer `git reset`, `git checkout`, borrados destructivos, push ni cambios fuera de los archivos indicados.
- Mantener `.superpowers/` y cualquier otra modificación local no relacionada.

PLAN_LISTO
## Diagnóstico

- La rama ya contiene las tareas funcionales de cuenta: `src/services/account.ts:1-148`, `src/services/api.ts:237-286`, `src/context/AppContext.tsx:190-208`, `src/components/AccountDeleteDialog.tsx:1-120` y `src/components/views/Goals.tsx:30-65`.
- Todo tráfico pasa por `ApiClient.send()` y las rutas de cuenta no están en `UNSIGNED_ROUTES`; por tanto `/api/v1/me/export` y `/api/v1/me` se firman mediante el gateway (`src/services/api.ts:14-15`, `src/services/api.ts:103-121`, `src/services/api.ts:181-195`, `src/services/api.ts:237-250`).
- La fachada ya distingue un fallo remoto (`AccountRequestError`) de un fallo de limpieza posterior (`AccountCleanupError`) en `src/services/account.ts:34-56` y `src/services/account.ts:121-140`.
- El `syncLoop` se detiene y espera la pasada en curso antes del borrado (`src/context/AppContext.tsx:194-200`, `src/services/vault/syncRuntime.ts:23-56`). El cambio local actual ya evita reanudarlo cuando recibe `AccountCleanupError` (`src/context/AppContext.tsx:18`, `src/context/AppContext.tsx:199-207`); debe conservarse.
- La limpieza local existente cubre fotos, bóveda vigente, bóveda legacy, ajustes, huellas de cuenta y Cache Storage (`src/context/AppContext.tsx:193`, `src/services/healthStore.ts:97-101`, `src/services/photoVault.ts:30-31`, `src/services/store.ts:15-28`, `src/services/account.ts:143-148`).
- La exportación se genera desde el objeto de la fachada usando `Blob` y `URL.createObjectURL` (`src/components/views/Goals.tsx:30-35`). El diálogo exige `/^ELIMINAR$/` y atrapa/restaura el foco (`src/components/AccountDeleteDialog.tsx:27-57`).
- Las tareas anteriores están cubiertas por `tests/account.test.ts`, `tests/account-ui-cableado.test.ts`, `tests/sync-suspension.test.ts` y `e2e/cuenta-derechos.e2e.ts`. La prueba Vitest focalizada actual pasa: `3 files passed`, `10 tests passed`.
- La revisión 1 ya fue corregida: `.prettierrc.json` no existe y `e2e/support/sync.ts:6` conserva `ORIGIN = 'http://127.0.0.1:4517'`.
- La revisión 2 ya fue corregida: el modo mock no llama `eraseLocal` ni `forgetSession`, y el E2E comprueba palabras incorrectas (`e2e/cuenta-derechos.e2e.ts:90-103`).
- El ítem repetido sigue siendo insuficiente: `tests/support/fakeVaultServer.ts:72-76`, `tests/support/fakeVaultServer.ts:355-362`, `e2e/support/sync.ts:17-23` y `e2e/cuenta-derechos.e2e.ts:279-314` bloquean cualquier `PUT/POST` y usan `waitForTimeout(750)`. Eso no identifica una escritura concreta de sincronización ni prueba la barrera mediante una promesa de llegada.
- Los endpoints reales de cuenta pertenecen al backend externo; este checkout no debe modificar `backend-kit` (`docs/superpowers/specs/2026-11-14-boveda-nucleo-design.md:342-372`).
- No se leyeron credenciales, tokens, claves, certificados ni archivos `.env`. El worktree tiene cambios locales del usuario; no deben descartarse.

## Patrones de diseño (Refactoring Guru)

**Sí** — Fachada (`Facade`).

`account.ts` ofrece una interfaz única para transporte firmado, exportación local, bóveda, fotos, sesión, datos legacy y cachés.

**REGLA DE CONVENIENCIA:** conveniente cuando una clase inyecta o referencia 6 o más dependencias distintas; con 5 o menos no conviene.

Consulta local realizada con `claude-arquitecto.sh patron facade`.

Enlace oficial: [Facade — Refactoring Guru](https://refactoring.guru/es/design-patterns/facade).

## Cambios al plan

No cambian los criterios de aceptación. Se conserva todo lo ya implementado y se reemplaza únicamente la barrera global `holdWrites()` por una barrera asociada a método y ruta, sin `waitForTimeout()`.

## Tarea 1: Fachada de cuenta y transporte firmado — ya cumplida

**Archivos exactos**

Ya creados o modificados; no rehacerlos:

- `src/services/account.ts`
- `src/services/api.ts`
- `tests/account.test.ts`
- `tests/support/fakeVaultServer.ts`

**Contrato que debe conservarse**

- `GET /api/v1/me/export` se ejecuta mediante `send()` sin query ni body.
- `DELETE /api/v1/me` se ejecuta mediante `send()` y sólo después de una respuesta 2xx comienza la limpieza local.
- `AccountCleanupError` sólo envuelve errores de `eraseLocal()`.
- En modo mock se ejecuta únicamente `eraseMock()`.
- `api.forgetSession()` no realiza una petición de red.

**Test TDD ya existente**

`tests/account.test.ts` prueba exportación, error remoto, modo mock, limpieza local posterior y reintento de firma del gateway.

**Comando**

```bash
npm test -- --run tests/account.test.ts
```

**Salida esperada**

```text
Test Files  1 passed
Tests       5 passed
```

**Criterios de aceptación**

- No hay `fetch()` fuera de `src/services/api.ts`.
- La firma v2 se reintenta una sola vez ante rechazo `401` del gateway.
- Un fallo remoto no toca el dispositivo.
- Un fallo de limpieza produce `AccountCleanupError`.

## Tarea 2: Integración UI y diálogo accesible — ya cumplida

**Archivos exactos**

No rehacer:

- `src/context/AppContext.tsx`
- `src/components/AccountDeleteDialog.tsx`
- `src/components/views/Goals.tsx`
- `src/styles/global.css`
- `tests/account-ui-cableado.test.ts`

**Contrato que debe conservarse**

- El botón live sólo aparece con `settings.mode === 'live' && session !== null`.
- El botón mock existente sigue usando `eraseDemo`.
- La confirmación válida es exactamente `/^ELIMINAR$/`.
- El botón definitivo permanece deshabilitado con palabra incorrecta o mientras `busy`.
- El diálogo usa `role="dialog"`, `aria-modal="true"`, `aria-describedby`, Escape, foco atrapado y controles de mínimo 44×44.
- La exportación se descarga únicamente desde `JSON.stringify(await exportAccount())` dentro de un `Blob`.

**Test TDD ya existente**

`tests/account-ui-cableado.test.ts` prueba el cableado de contexto, diálogo WCAG, confirmación textual, `URL.createObjectURL` y `prefers-reduced-motion`.

**Comando**

```bash
npm test -- --run tests/account-ui-cableado.test.ts
```

**Salida esperada**

```text
Test Files  1 passed
Tests       3 passed
```

**Criterios de aceptación**

- El servidor falla: el diálogo muestra el mensaje y no se borra el dispositivo.
- El servidor responde 2xx: se limpia bóveda, fotos, ajustes, sesión y cachés.
- El modo mock nunca llama `/api/v1/me`.
- No se incluyen datos de salud en URLs, logs o telemetría.

## Tarea 3: Sincronización suspendible — ya cumplida

**Archivos exactos**

No revertir:

- `src/services/vault/syncRuntime.ts`
- `tests/sync-suspension.test.ts`
- `src/context/AppContext.tsx`

**Contrato que debe conservarse**

`SyncLoop.suspend()` debe:

1. Marcar el loop como suspendido.
2. Cancelar temporizadores.
3. Esperar `this.running` si existe.
4. Impedir nuevas pasadas mientras esté suspendido.

`resume()` sólo debe usarse si el borrado remoto no llegó a completarse.

**Test TDD ya existente**

`tests/sync-suspension.test.ts` prueba que una pasada en curso se espera, que no arrancan nuevas pasadas suspendido y que un fallo no deja la suspensión colgada.

**Comando**

```bash
npm test -- --run tests/sync-suspension.test.ts
```

**Salida esperada**

```text
Test Files  1 passed
Tests       2 passed
```

## Tarea 4: Verificación registrada — ya cumplida

**Archivos exactos**

No modificar ni recrear:

- `verificar.sh`
- `package.json`
- `package-lock.json`
- `e2e/support/sync.ts`
- `.prettierrc.json`

`ORIGIN` debe permanecer exactamente en `e2e/support/sync.ts:6`:

```ts
export const ORIGIN = 'http://127.0.0.1:4517';
```

**Comando**

```bash
./verificar.sh
```

**Salida esperada**

Con Node.js `>=22.23.4`:

```text
npm run check       exit 0
Vitest              sin FAIL
Playwright          tests passed
Prettier            All matched files use Prettier code style!
npm run build       exit 0
```

El entorno actual tiene Node.js `22.23.2`; `npm run check` termina antes de analizar porque Astro exige `>=22.23.4`. No modificar configuración del repo para ocultar ese requisito.

## Tarea 5: No reanudar tras limpieza local posterior al DELETE

**Archivos exactos**

Conservar el cambio local actual en:

- `src/services/account.ts`
- `src/context/AppContext.tsx`
- `tests/account.test.ts`

No crear otra clase de error ni sustituirla por un booleano paralelo.

**Qué cambiar o verificar**

En `src/services/account.ts` deben existir exactamente estos contratos:

```ts
export class AccountCleanupError extends Error {
  constructor(message: string, public readonly reason: unknown) {
    super(message);
    this.name = 'AccountCleanupError';
  }
}
```

Y la limpieza local debe estar envuelta sólo después de recibir éxito remoto:

```ts
try {
  await options.eraseLocal();
} catch (error) {
  throw new AccountCleanupError(
    'No se pudo limpiar el dispositivo después de suprimir la cuenta.',
    error,
  );
}
```

En `src/context/AppContext.tsx`, el `catch` debe reanudar sólo errores que no sean `AccountCleanupError`:

```ts
catch (error) {
  if (!(error instanceof AccountCleanupError)) {
    syncLoop.current = loop;
    loop?.resume();
  }
  throw error;
}
```

No usar esta forma:

```ts
catch (error) {
  syncLoop.current = loop;
  loop?.resume();
  throw error;
}
```

**Test completo TDD adicional**

Debe permanecer en `tests/account.test.ts`:

```ts
it('si la limpieza local falla tras borrar la cuenta, el error lo distingue', async () => {
  const eraseLocal = vi.fn(async () => {
    throw new Error('IndexedDB bloqueado');
  });
  const forgetSession = vi.fn();

  await expect(
    deleteAccount({
      mode: 'live',
      send: vi.fn(async () => json({ success: true, data: null })),
      eraseLocal,
      eraseMock: vi.fn(async () => undefined),
      forgetSession,
    }),
  ).rejects.toBeInstanceOf(AccountCleanupError);

  expect(forgetSession).not.toHaveBeenCalled();
});
```

**Comando**

```bash
npm test -- --run tests/account.test.ts tests/account-ui-cableado.test.ts tests/sync-suspension.test.ts
```

**Salida esperada**

```text
Test Files  3 passed
Tests       10 passed
```

**Criterios de aceptación**

- Si falla el servidor, el loop se reanuda.
- Si el `DELETE` remoto tuvo éxito y falla `eraseLocal`, el loop permanece detenido.
- Nunca se intenta sincronizar una cuenta ya eliminada.
- `forgetSession()` no se llama si la limpieza local falló antes de terminar.

## Tarea 6: [REPETIDO] Barrera E2E determinista por petición

**Archivos exactos**

Modificar:

- `tests/support/fakeVaultServer.ts`
- `e2e/support/sync.ts`
- `e2e/cuenta-derechos.e2e.ts`

No modificar:

- `e2e/support/sync.ts:6` (`ORIGIN`)
- otros specs E2E
- el mecanismo `context.route`

### 6.1 Servidor falso

Eliminar el mecanismo global actual:

- `writeGate`
- `releaseWriteGate`
- `heldWrites`
- `holdWrites()`
- `releaseWrites()`
- `waitWrites()`
- `heldWrites()`

Añadir en `tests/support/fakeVaultServer.ts`:

```ts
export interface RequestBarrier {
  readonly reached: Promise<void>;
  release(): void;
}
```

Dentro de `createFakeVaultServer()`, añadir una sola barrera pendiente:

```ts
let nextBarrier: {
  method: string;
  path: string | RegExp;
  markReached: () => void;
  released: Promise<void>;
} | null = null;
```

Añadir exactamente una función pública con este contrato:

```ts
blockNext(
  method: 'PUT' | 'POST' | 'DELETE',
  path: string | RegExp,
): RequestBarrier;
```

La implementación debe:

1. Crear `reached` y `released` como promesas separadas.
2. Guardar en `nextBarrier` el método y la ruta.
3. Resolver `reached` cuando la petición coincidente llegue.
4. Resolver `released` sólo al llamar `release()`.
5. Hacer `release()` idempotente.

Añadir un handler asíncrono, sin cambiar el handler síncrono usado por Vitest:

```ts
async function handleAsync(req: FakeRequest): Promise<FakeResponse | null> {
  const barrier = nextBarrier;
  if (barrier !== null) {
    const pathname = new URL(req.url, 'http://fake.invalid').pathname;
    const matchesPath =
      typeof barrier.path === 'string'
        ? pathname === barrier.path
        : (() => {
            barrier.path.lastIndex = 0;
            return barrier.path.test(pathname);
          })();

    if (req.method.toUpperCase() === barrier.method && matchesPath) {
      nextBarrier = null;
      barrier.markReached();
      await barrier.released;
    }
  }
  return handle(req);
}
```

Exponer `handleAsync` y `blockNext` en el objeto retornado por `createFakeVaultServer()`.

### 6.2 Helper Playwright

En `e2e/support/sync.ts`, reemplazar:

```ts
if (req.method() === 'PUT' || req.method() === 'POST') {
  await server.waitWrites();
}
const res = link.offline ? null : server.handle({
  method: req.method(),
  url: req.url(),
  headers: req.headers(),
  body: req.postData(),
  bodyBytes: req.postDataBuffer(),
});
```

por:

```ts
const res = link.offline
  ? null
  : await server.handleAsync({
      method: req.method(),
      url: req.url(),
      headers: req.headers(),
      body: req.postData(),
      bodyBytes: req.postDataBuffer(),
    });
```

Así sólo se bloquea la petición configurada por el test; no se bloquean login, CSRF, consentimiento ni otras escrituras.

### 6.3 Test E2E completo para reemplazar el test repetido

En `e2e/cuenta-derechos.e2e.ts`, sustituir únicamente el test `"una sincronización en curso no puede escribir después del borrado"` por:

```ts
test('una sincronización en curso no puede escribir después del borrado', async ({
  browser,
}) => {
  const server = createFakeVaultServer();
  const device = await liveDevice(browser, server);
  const barrier = server.blockNext(
    'PUT',
    /^\/api\/v1\/vault\/records\/[0-9a-f-]+$/,
  );

  try {
    await goTo(device.page, 'Mis metas');
    await acceptConsent(device.page);
    await goTo(device.page, 'Hoy');

    await device.page
      .getByRole('button', { name: 'Registrar 10 min' })
      .click();

    // Esta promesa sólo se resuelve cuando una escritura real de sincronización
    // alcanzó PUT /api/v1/vault/records/{uuid}.
    await barrier.reached;

    const dialog = await openDeleteDialog(device.page);
    await dialog
      .getByLabel('Escribe ELIMINAR para confirmar')
      .fill('ELIMINAR');

    const confirm = dialog.getByRole('button', {
      name: 'Eliminar mi cuenta definitivamente',
    });

    const deletion = confirm.click();

    // Mientras la escritura concreta siga retenida, DELETE no puede llegar.
    await expect
      .poll(
        () =>
          server.log.filter(
            (entry) =>
              entry.method === 'DELETE' && entry.path === '/api/v1/me',
          ).length,
        { timeout: 1_000 },
      )
      .toBe(0);

    barrier.release();
    await deletion;

    await expect
      .poll(
        () =>
          server.log.filter(
            (entry) =>
              entry.method === 'DELETE' && entry.path === '/api/v1/me',
          ).length,
      )
      .toBe(1);

    await expect(createTitle(device.page)).toBeVisible();
    expect(server.accountDeleted()).toBe(true);

    const deleteIndex = server.log.findIndex(
      (entry) => entry.method === 'DELETE' && entry.path === '/api/v1/me',
    );
    const blockedWriteIndex = server.log.findIndex(
      (entry) =>
        entry.method === 'PUT' &&
        /^\/api\/v1\/vault\/records\/[0-9a-f-]+$/.test(entry.path),
    );

    expect(blockedWriteIndex).toBeGreaterThanOrEqual(0);
    expect(blockedWriteIndex).toBeLessThan(deleteIndex);

    const writesAfterDelete = server.log
      .slice(deleteIndex + 1)
      .filter(
        (entry) => entry.method === 'PUT' || entry.method === 'POST',
      );

    expect(writesAfterDelete).toEqual([]);
    expect(await secureRecordIds(device.page)).toEqual([]);
  } finally {
    barrier.release();
    await device.context.close();
  }
});
```

No añadir `page.waitForTimeout()`. No usar `page.route()` para fabricar la sincronización. La escritura debe llegar al servidor falso a través del gateway y quedar retenida por `handleAsync`.

**Comando**

```bash
npm run test:e2e -- e2e/cuenta-derechos.e2e.ts
```

**Salida esperada**

```text
6 passed
```

**Criterios de aceptación**

- El test espera `barrier.reached` antes de abrir el diálogo.
- La barrera sólo coincide con `PUT /api/v1/vault/records/{uuid}`.
- Mientras la barrera no se libera, no existe `DELETE /api/v1/me` en `server.log`.
- El `DELETE` aparece después del `PUT` retenido.
- No hay ningún `PUT` ni `POST` posterior al `DELETE`.
- No existen `holdWrites`, `waitWrites`, `releaseWrites` ni `waitForTimeout` en el test corregido.
- La petición DELETE conserva la firma v2 comprobada por la aserción existente:

```regex
^t=[1-9][0-9]*,n=[A-Za-z0-9_-]{22},s=[A-Za-z0-9_-]{32},e=[1-9][0-9]*,v2=[0-9a-f]{64}$
```

## Fuera de alcance

- No tocar `backend-kit`.
- No modificar `.github/workflows/*`, `tests/workflows-runner.test.ts` ni otros E2E.
- No cambiar `ORIGIN`, puertos, configuración de Playwright ni el protocolo de firma.
- No crear un cliente HTTP nuevo ni llamar `fetch()` desde React, `account.ts` o la prueba E2E.
- No rehacer las tareas 1–4 ya cumplidas.
- No conservar ni ampliar la barrera global `holdWrites()`.
- No introducir esperas temporales arbitrarias para probar concurrencia.
- No cambiar formatos `calify-fit-vault-v1`, `calify-fit-local-v1` ni backups legacy.
- No exportar contraseñas, claves de recuperación ni secretos.
- No leer, imprimir, copiar ni resumir `.env`, tokens, API keys, certificados, llaves, `auth.json` o archivos sops.
- No hacer `git reset`, `git checkout`, borrados destructivos, push ni cambios fuera de los archivos indicados.
- Mantener `.superpowers/` y cualquier otra modificación local no relacionada.


## Enmienda del arquitecto (Claude, 2026-11-17): cierre de la Tarea 6

Las tareas 1 a 5 están aprobadas por la revisión 4. Esta ronda hace SOLO la Tarea 6 (barrera e2e determinista por petición), que quedó sin implementar en cuatro rondas. Lo exigido, sin alternativas:
1. `tests/support/fakeVaultServer.ts`: eliminar la barrera global (`writeGate`, `releaseWriteGate`, `heldWrites`, `holdWrites()`, `releaseWrites()`, `waitWrites()`) y agregar `handleAsync(...)` con una barrera por petición que el test controla (retener una petición concreta y liberarla).
2. `e2e/support/sync.ts`: quitar `await server.waitWrites()` y usar `await server.handleAsync(...)`.
3. `e2e/cuenta-derechos.e2e.ts` (test «una sincronización en curso no puede escribir después del borrado»): reemplazar `holdWrites`/`heldWrites`/`releaseWrites` y `page.waitForTimeout(750)` por la barrera por petición; ningún `waitForTimeout` en el archivo.
4. Registrar con verificar.sh, DESPUÉS de este cambio: el spec e2e completo, la suite de Vitest, la comprobación de tipos, lint y build.
No tocar el código de producción ya aprobado salvo que un test nuevo lo exija.


## Enmienda 2 del arquitecto (Claude, 2026-11-17): contraseña al eliminar la cuenta

Hallazgo de la prueba de integración: la PWA elimina la cuenta con `DELETE /api/v1/me` sin cuerpo, pero el API exige la contraseña actual de la cuenta: `calify-fit-api` `app/Http/Controllers/Api/V1/AccountController.php:119-121` (ref `origin/develop`) valida `'password' => ['required', 'string', 'current_password:web']` y responde 422 si falta o es incorrecta; también responde 403 si la cuenta tiene roles de backoffice. Contra el API real el borrado nunca funciona. Además de la Tarea 6:
1. El diálogo de eliminación pide la contraseña de la CUENTA (no la de la bóveda; son distintas) en un campo con label, `autocomplete="current-password"` y error descrito en texto. El valor viaja como `{"password": "..."}` en el cuerpo JSON del DELETE por el transporte firmado; nunca se guarda, no se registra y se borra del estado al cerrar el diálogo.
2. Errores del API mostrados en texto, sin borrar nada local: 422 (contraseña faltante o incorrecta), 429 (límite de intentos, respetar `Retry-After`), 403 (cuenta que no se elimina desde la app) y fallo de red.
3. El servidor falso de tests y e2e (`tests/support/fakeVaultServer.ts`, `e2e/support/`) debe exigir la contraseña igual que el API real. Tests Vitest y e2e: sin contraseña → error y nada borrado; incorrecta → error y nada borrado; correcta → borrado completo.
4. Accesibilidad: el foco va al campo al abrir y al mensaje de error al fallar; `Esc` cierra.

PLAN_LISTO
