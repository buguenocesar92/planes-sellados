# Plan: cambios que pidió Copilot cuenta 2 en calify-fit #10, más dos de UX

Repo `calify-fit` (Hefesto, PWA Astro + React + TypeScript), worktree `/home/cesar/ai-worktrees/calify-fit-pr10-cambios`, rama `bugfix/claude-pr10-copilot-cambios`, base `origin/feature/claude-integracion-20261121` = 37d0592. El PR irá hacia `feature/claude-integracion-20261121` (la rama del #10).

## Diagnóstico

Revisiones de Copilot cuenta 2 (`~/.local/state/minimax-arquitecto/calify-fit-claude-integracion-20261121-4a042cac7f3f/pr10-hito/revision-1.md` y `revision-2.md`), verificadas por el arquitecto contra el código:

1. **Respuesta perdida del borrado (C3, sensible).** `src/services/account.ts:344-405` (`deleteAccount`): marca el borrado pendiente, manda `DELETE /api/v1/me` y, si `send` lanza (error de red), en `:364-367` borra la marca y relanza. Si el servidor sí borró la cuenta y lo que se perdió fue la respuesta, el dispositivo queda con los datos de una cuenta borrada y nada lo retoma: la marca ya no está, así que `resumePendingDeletion` (`:197-215`, llamado desde `src/context/AppContext.tsx:242-243`) no limpia al arrancar. Además, un reintento posterior recibe 401 (la sesión de una cuenta borrada ya no vale) y `:372-379` lo trata como error común y vuelve a borrar la marca. Y la marca de hoy se pone **antes** del `DELETE` (`:357`), así que si la app se cierra con el `DELETE` en vuelo, `resumePendingDeletion` limpia el dispositivo al reabrir sin que el servidor haya confirmado nada.
2. **Prueba vacía de la contraseña en registros.** `tests/account.test.ts:641-662` afirma que el cuerpo del `DELETE` no se registra, pero `tests/support/fakeVaultServer.ts:240` fuerza `body: null` para `/api/v1/me`: la aserción es cierta por construcción del servidor falso.
3. **Cambio de día (PR #22, sin revisión previa).** `src/context/AppContext.tsx:309-311`: el panel cambia de día con un intervalo de 60 s (`:300-305`). En ese minuto, `setSteps` usa `prev.walkMinutes` de ayer, `addSteps` suma sobre `dashRef.current.steps` de ayer y `recordWalk` suma sobre `d.walkMinutes` de ayer, y los tres guardan en `activity:<hoy>`: los totales de ayer contaminan el día nuevo.
4. **Exportar no confirma nada (UX).** `src/components/views/Goals.tsx:45` (`exportAccountFile`) descarga el archivo y no muestra ningún mensaje: la persona no sabe si funcionó. Captura `~/Dev/reports/personal/calify-fit-10/exportar-exito-*`.
5. **El 429 de exportar no dice cuándo reintentar (UX).** La captura (`exportar-error-*`) se hizo con la API simulada en otro origen (`e2e/support/sync.ts:9`, puerto 4517, y la app en 4781) y una respuesta sin `Access-Control-Expose-Headers`: el navegador ocultó `Retry-After` y `retryHint` (`account.ts:298-303`) no tuvo de dónde leerlo. La API real expone la cabecera (`calify-fit-api/config/cors.php:43`, `'exposed_headers' => ['ETag', 'Retry-After']`), así que en producción el aviso sale. `backend-kit/config/cors.php:27-29` de este repo tiene `exposed_headers` vacío, pero `backend-kit/` no es la API desplegada (`README.md:79`: «controlador, rutas y migraciones Laravel (NO Laravel completo)», kit histórico): no se toca. Queda un respaldo de cliente: si llega un 429 sin `Retry-After` legible, el mensaje igual dice qué hacer.

## Decisiones (dev-8e, 9-dic; reemplazan las del 6-dic)

**Regla:** el dispositivo solo se limpia con **confirmación explícita del servidor**: un 2xx del `DELETE /api/v1/me`, o un 404/410 JSON con `success === false` y `code === "account_deleted"` (en el `DELETE` o en `GET /api/v1/me` después de reautenticar). Un 401, sea de la API o del gateway, **no** confirma nada: una sesión vencida también da 401, y tomarlo como borrado haría perder los datos cifrados del teléfono con la cuenta viva. (La decisión del 6-dic que tomaba el 401 como confirmación queda revocada.)

- **Dos marcas.** `DELETION_PENDING_KEY` (la de hoy) vuelve a significar solo «el servidor **confirmó** el borrado y falta terminar la limpieza local»: es lo único que hace limpiar el dispositivo al arrancar (`resumePendingDeletion`). La marca nueva `DELETION_UNCONFIRMED_KEY = "calify:v1:account-deletion-unconfirmed"` significa «se pidió el borrado y no hay confirmación»: **nunca** limpia el dispositivo por sí sola.
- `deleteAccount` pone la marca sin confirmar **antes** del `DELETE` (si no se puede guardar, no se intenta, como hoy con la marca actual) y la marca confirmada **solo** al recibir la confirmación explícita, justo antes de `eraseLocal`.
- Se reintenta **solo** el error de red real (`error instanceof ApiError && error.code === "network"`, `src/services/api.ts:217-218`): hasta 3 intentos, con esperas de 1 s y 2 s. Si los tres fallan, la marca sin confirmar se conserva y se lanza `network_unconfirmed`.
- **401** (de la API o del gateway), en cualquier intento: la marca sin confirmar **se conserva**, no se limpia nada y se lanza `AccountRequestError(MENSAJE_REAUTENTICAR, 401, "reauth_required")`. La persona inicia sesión de nuevo y la app comprueba la cuenta (abajo); para reintentar el borrado vuelve a confirmarlo con su contraseña.
- **403/422 de la API** (JSON `success === false`, `code` string distinto de `"gateway_session_mismatch"`): la cuenta sigue viva; se limpia la marca sin confirmar y se lanza como hoy.
- Cualquier otro error (excepción que no es de red: el `DELETE` no salió; 404 sin `account_deleted`, 429, 5xx, 403/422 que no son de la API): si hubo un intento sin confirmar (marca sin confirmar previa de otra llamada, o un error de red en esta), se conserva la marca y se lanza `network_unconfirmed`; si no, se limpia la marca y se lanza como hoy.
- **Al reautenticar:** con la marca sin confirmar puesta, `signIn` comprueba **dos veces**. Primero, antes del login, con `comprobarBorradoSinSesion`: `GET /api/v1/account/deletion-status`, la ruta pública del plan `account-deleted-410`. El gateway la deja pasar sin clave de sesión (`UNSIGNED_ROUTES`), así que funciona después de una recarga y con la clave vencida. Solo mira la cookie de este navegador: 410 `account_deleted` → se limpia el dispositivo y no se intenta el login; cualquier otra respuesta → se sigue con el login. Después, tras un login correcto, `confirmarBorradoPendiente` con `GET /api/v1/me` (ya con sesión y clave): 200 con el contrato y el mismo id → cuenta viva, se quita la marca y se avisa; 404/410 `account_deleted` → se limpia; cualquier otra cosa → la marca queda.
- Sin conexión (`globalThis.navigator?.onLine === false`): no se intenta nada ni se pone marca (`offline`).
- Mientras exista cualquiera de las dos marcas, la sincronización **queda suspendida** (no se sube nada a una cuenta que quizá ya no existe).
- **Condición de despliegue (bloqueante):** esta rama **no se publica a producción** hasta que `account-deleted-410` (`calify-fit-api`) esté desplegado en producción y respondiendo 410 `account_deleted`. Sin él, una respuesta perdida dejaría los datos de salud en el dispositivo sin vía de resolución (el reintento recibe 401 y a una cuenta borrada no se entra). Puede integrarse a `develop` antes; el merge a `main` y el despliegue esperan. Va en la fila de `planes-para-minimax.md` y en el informe de cierre.
- **Otros dispositivos (decisión de César, 9-dic; Tarea 5):** se limpian en su próxima conexión: la API pone lápida a todas las sesiones activas de la cuenta (`account-deleted-410`, Tarea 2) y este dispositivo pregunta a `GET /account/deletion-status` cuando su sesión deja de valer o al abrir la app sin sesión. **Límite declarado:** un dispositivo cuya cookie de sesión ya venció no manda credencial y no se le puede avisar; el texto obligatorio de la Tarea 5 lo dice y lo aprueba César antes del despliegue. Va en la fila y en el informe de cierre.

## Entorno

`node_modules/` ya está en el worktree: lo copió el arquitecto desde `calify-fit-pr10` con `package-lock.json` idéntico. No se instala ni se actualiza ninguna dependencia. La clave de la marca es `DELETION_PENDING_KEY = "calify:account-deletion-pending"` (`src/services/account.ts:91`, exportada) y `server.gatewayLog` ya está expuesto (`tests/support/fakeVaultServer.ts:538`).

## Docker permitido

No se usa Docker en este plan.

## Cómo se registra la evidencia

Cada comando de «Rojo» y «Verificación» se ejecuta tal cual, en serie y nunca dos a la vez:

- **Rojos:** `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh pr10-copilot-cambios <N> --rojo '<comando>'`.
- **Verificaciones:** `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh pr10-copilot-cambios <N> '<comando>'`.
- **Verificación final:** la registra el arquitecto.

Cada línea `~/bin/carga-segura p10-… -- …` de las tareas es el `<comando>` que va entre comillas simples dentro de `verificar.sh`, tal cual: `verificar.sh` registra la salida y el código en `verificacion.txt` y `carga-segura` reparte la carga (`p10-…` es solo la etiqueta del trabajo en su cola). Nunca se corre una sin la otra.

Reglas:
- Cada línea de un bloque es una llamada aparte con el mismo `<N>`.
- Ningún comando lleva comillas simples por dentro.
- `verificacion.txt` es de solo anexar. Nunca detener ni repetir a medias un `verificar.sh`.
- Orden de cada tarea: (a) escribir las pruebas; (b) registrar el rojo; (c) el código; (d) registrar la verificación; (e) commit.
- Commits con `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`, mensajes en español, sin atribución a IA, con los hooks normales (prohibido saltarlos u omitirlos por variable). Nunca rutas de `.superpowers/` en un commit.
- No tocar ninguna prueba existente salvo las que este plan nombra.

## Patrones de diseño (Refactoring Guru)

No aplica ningún patrón nuevo. Son correcciones dentro de funciones existentes (`deleteAccount`, `send`, los registros del panel) y un mensaje de estado.

**Lint de la rama (`npm run lint`, `scripts/lint-changed.mjs:45`, corre `prettier --check` sobre lo que cambia la rama):** corre en el worktree (un checkout con historial; `scripts/lint-changed.mjs:13-24` necesita `git merge-base`), nunca sobre un `git archive`, y con `LINT_BASE=37d0592` (la base de este plan) para no depender de qué ramas remotas estén al día. si falla por formato en un archivo que la rama hereda en estilo denso (comillas dobles con `singleQuote: true`, por ejemplo `src/services/account.ts`, `tests/account.test.ts`, `tests/account-ui.test.tsx`), se agrega ese archivo a `.prettierignore` según la regla de su encabezado y se incluye `.prettierignore` en el commit de la tarea. Un archivo **nuevo** de la rama no se agrega: se formatea. Los archivos ya formateados con Prettier que la rama toca (`tests/rollover-panel.test.ts`, `src/lib/day.ts`, `tests/vault-desbloqueo-sincroniza.test.ts`) se pasan por `npx prettier --write <archivo>` después de pegar el código literal (cambio solo de formato; ninguna aserción cambia).

## Tarea 1: el borrado de la cuenta sobrevive a una respuesta perdida

**Pruebas de aceptación.** Agregar dentro de `describe("fachada de cuenta", …)` de `tests/account.test.ts`, literal (usa `json`, `memoryStorage` y `MISMA_CUENTA` del mismo archivo; agregar `ApiError` al import de `../src/services/api` y `DELETION_PENDING_KEY`, `DELETION_UNCONFIRMED_KEY`, `deletionUnconfirmed`, `resumePendingDeletion`, `confirmarBorradoPendiente` y `comprobarBorradoSinSesion` al de `../src/services/account`):

```ts
  const UNAUTH = (status: number) =>
    json({ success: false, data: null, message: "Unauthenticated.", code: "unauthenticated" }, status);
  const sinRed = () => new ApiError("sin red", 0, "network");
  const BORRADA = (status: number) =>
    json({ success: false, data: null, message: "La cuenta fue eliminada.", code: "account_deleted" }, status);

  it("si se pierde la respuesta del DELETE, reintenta tres veces y conserva la marca sin limpiar el dispositivo", async () => {
    const client = new ApiClient();
    client.setConfig("live", API_URL);
    await client.login("persona@prueba.test", "cuenta-de-prueba");
    const storage = memoryStorage();
    const eraseLocal = vi.fn(async () => undefined);
    const forgetSession = vi.fn();
    // Ninguna respuesta llega: el cliente no sabe si el servidor borró la cuenta.
    // (La primera petición sí llega al servidor falso y lo borra; los reintentos no pasan de la red.)
    let primera = true;
    const sendPerdido = vi.fn(
      async (path: string, init: Parameters<typeof client.send>[1]) => {
        if (primera) {
          primera = false;
          await client.send(path, init);
        }
        throw sinRed();
      },
    );

    await expect(
      deleteAccount({
        mode: "live", binding: MISMA_CUENTA, send: sendPerdido, password: "cuenta-de-prueba",
        eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession, storage,
      }),
    ).rejects.toMatchObject({ code: "network_unconfirmed" });

    expect(sendPerdido).toHaveBeenCalledTimes(3);
    expect(server.accountDeleted()).toBe(true);
    expect(deletionUnconfirmed(storage)).toBe(true);
    expect(eraseLocal).not.toHaveBeenCalled();
    expect(forgetSession).not.toHaveBeenCalled();
  });

  it("respuesta perdida y luego 401 en la misma llamada: no limpia el dispositivo, conserva la marca sin confirmar y pide reautenticar", async () => {
    const client = new ApiClient();
    client.setConfig("live", API_URL);
    await client.login("persona@prueba.test", "cuenta-de-prueba");
    const storage = memoryStorage();
    const eraseLocal = vi.fn(async () => undefined);
    const forgetSession = vi.fn();
    let intentos = 0;
    const send = vi.fn(async (path: string, init: Parameters<typeof client.send>[1]) => {
      intentos += 1;
      if (intentos === 1) {
        await client.send(path, init);
        throw sinRed();
      }
      return UNAUTH(401);
    });

    await expect(
      deleteAccount({
        mode: "live", binding: MISMA_CUENTA, send, password: "cuenta-de-prueba",
        eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession, storage, esperar: async () => undefined,
      }),
    ).rejects.toMatchObject({ status: 401, code: "reauth_required" });

    expect(send).toHaveBeenCalledTimes(2);
    expect(eraseLocal).not.toHaveBeenCalled();
    expect(forgetSession).not.toHaveBeenCalled();
    expect(deletionUnconfirmed(storage)).toBe(true);
    expect(deletionPending(storage)).toBe(false);
  });

  it("respuesta perdida y luego 410 account_deleted: borrado confirmado y se limpia el dispositivo", async () => {
    const storage = memoryStorage();
    const eraseLocal = vi.fn(async () => undefined);
    const forgetSession = vi.fn();
    let intentos = 0;
    const send = vi.fn(async () => {
      intentos += 1;
      if (intentos === 1) throw sinRed();
      return BORRADA(410);
    });

    await deleteAccount({
      mode: "live", binding: MISMA_CUENTA, send, password: "cuenta-de-prueba",
      eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession, storage, esperar: async () => undefined,
    });

    expect(eraseLocal).toHaveBeenCalledOnce();
    expect(forgetSession).toHaveBeenCalledOnce();
    expect(deletionUnconfirmed(storage)).toBe(false);
    expect(deletionPending(storage)).toBe(false);
  });

  it("un error de red pasajero se reintenta y el borrado confirmado limpia el dispositivo", async () => {
    const storage = memoryStorage();
    const eraseLocal = vi.fn(async () => undefined);
    let intentos = 0;
    const send = vi.fn(async () => {
      intentos += 1;
      if (intentos === 1) throw sinRed();
      return json({ success: true, data: null });
    });

    await deleteAccount({
      mode: "live", binding: MISMA_CUENTA, send, password: "cuenta-de-prueba",
      eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(), storage,
    });

    expect(send).toHaveBeenCalledTimes(2);
    expect(eraseLocal).toHaveBeenCalledOnce();
    expect(deletionUnconfirmed(storage)).toBe(false);
  });

  it("un error que no es de red (el DELETE no salió) no se reintenta, limpia la marca y no borra nada", async () => {
    const storage = memoryStorage();
    const eraseLocal = vi.fn(async () => undefined);
    const send = vi.fn(async () => {
      throw new ApiError("x", 0, "gateway_session_reset");
    });

    await expect(
      deleteAccount({
        mode: "live", binding: MISMA_CUENTA, send, password: "cuenta-de-prueba",
        eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(), storage,
      }),
    ).rejects.toBeInstanceOf(ApiError);

    expect(send).toHaveBeenCalledTimes(1);
    expect(deletionUnconfirmed(storage)).toBe(false);
    expect(eraseLocal).not.toHaveBeenCalled();
  });

  it.each([
    ["el 401 de la API", () => UNAUTH(401)],
    ["el 401 del gateway", () => json({ error: "unauthorized" }, 401)],
  ])("con marca previa sin confirmar, %s no limpia nada: conserva la marca y pide reautenticar", async (_nombre, respuesta) => {
    const storage = memoryStorage();
    storage.setItem(DELETION_UNCONFIRMED_KEY, "1");
    const eraseLocal = vi.fn(async () => undefined);
    const forgetSession = vi.fn();

    await expect(
      deleteAccount({
        mode: "live", binding: MISMA_CUENTA, send: vi.fn(async () => respuesta()), password: "cuenta-de-prueba",
        eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession, storage,
      }),
    ).rejects.toMatchObject({ status: 401, code: "reauth_required" });

    expect(eraseLocal).not.toHaveBeenCalled();
    expect(forgetSession).not.toHaveBeenCalled();
    expect(deletionUnconfirmed(storage)).toBe(true);
    expect(deletionPending(storage)).toBe(false);
  });

  it.each([404, 410])("con marca previa sin confirmar, un %i account_deleted confirma el borrado y limpia el dispositivo", async (status) => {
    const storage = memoryStorage();
    storage.setItem(DELETION_UNCONFIRMED_KEY, "1");
    const eraseLocal = vi.fn(async () => undefined);
    const forgetSession = vi.fn();

    await deleteAccount({
      mode: "live", binding: MISMA_CUENTA, send: vi.fn(async () => BORRADA(status)), password: "cuenta-de-prueba",
      eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession, storage,
    });

    expect(eraseLocal).toHaveBeenCalledOnce();
    expect(forgetSession).toHaveBeenCalledOnce();
    expect(deletionUnconfirmed(storage)).toBe(false);
    expect(deletionPending(storage)).toBe(false);
  });

  it.each([
    ["un 404 de la API sin account_deleted", () => json({ success: false, code: "not_found", message: "x" }, 404)],
    ["un 410 sin account_deleted", () => json({ success: false, code: "gone", message: "x" }, 410)],
    ["un 404 en HTML de un proxy", () => new Response("<html>", { status: 404 })],
    ["un 429", () => json({ success: false, code: "too_many_requests", message: "Demasiadas solicitudes." }, 429)],
    ["un 503", () => json({ success: false, code: "unavailable", message: "Servicio no disponible." }, 503)],
    ["un 403 gateway_session_mismatch", () => json({ success: false, code: "gateway_session_mismatch", message: "x" }, 403)],
    ["un 403 sin code", () => json({ success: false, message: "x" }, 403)],
  ])("con marca previa, %s no se toma como cuenta borrada: no borra el dispositivo y conserva la marca", async (_nombre, respuesta) => {
    const storage = memoryStorage();
    storage.setItem(DELETION_UNCONFIRMED_KEY, "1");
    const eraseLocal = vi.fn(async () => undefined);

    await expect(
      deleteAccount({
        mode: "live", binding: MISMA_CUENTA, send: vi.fn(async () => respuesta()), password: "cuenta-de-prueba",
        eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(), storage,
      }),
    ).rejects.toMatchObject({ code: "network_unconfirmed" });

    expect(eraseLocal).not.toHaveBeenCalled();
    expect(deletionUnconfirmed(storage)).toBe(true);
  });

  it("respuesta perdida y luego un error que no es de red: conserva la marca y no borra el dispositivo", async () => {
    const storage = memoryStorage();
    const eraseLocal = vi.fn(async () => undefined);
    let intentos = 0;
    const send = vi.fn(async () => {
      intentos += 1;
      if (intentos === 1) throw sinRed();
      throw new ApiError("x", 0, "gateway_session_reset");
    });

    await expect(
      deleteAccount({
        mode: "live", binding: MISMA_CUENTA, send, password: "cuenta-de-prueba",
        eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(), storage,
        esperar: async () => undefined,
      }),
    ).rejects.toMatchObject({ code: "network_unconfirmed" });

    expect(send).toHaveBeenCalledTimes(2);
    expect(deletionUnconfirmed(storage)).toBe(true);
    expect(eraseLocal).not.toHaveBeenCalled();
  });

  it("con marca previa, un error que no es de red conserva la marca y no borra el dispositivo", async () => {
    const storage = memoryStorage();
    storage.setItem(DELETION_UNCONFIRMED_KEY, "1");
    const eraseLocal = vi.fn(async () => undefined);

    await expect(
      deleteAccount({
        mode: "live", binding: MISMA_CUENTA, send: vi.fn(async () => { throw new ApiError("x", 0, "gateway_session_reset"); }),
        password: "cuenta-de-prueba", eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(), storage,
      }),
    ).rejects.toMatchObject({ code: "network_unconfirmed" });

    expect(deletionUnconfirmed(storage)).toBe(true);
    expect(eraseLocal).not.toHaveBeenCalled();
  });

  it("sin conexión no se intenta borrar ni se pone la marca", async () => {
    vi.stubGlobal("navigator", { onLine: false });
    const storage = memoryStorage();
    const send = vi.fn(async () => json({ success: true, data: null }));

    try {
      await expect(
        deleteAccount({
          mode: "live", binding: MISMA_CUENTA, send, password: "cuenta-de-prueba",
          eraseLocal: vi.fn(async () => undefined), eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(), storage,
        }),
      ).rejects.toMatchObject({ code: "offline" });
    } finally {
      vi.unstubAllGlobals();
    }

    expect(send).not.toHaveBeenCalled();
    expect(deletionUnconfirmed(storage)).toBe(false);
  });

  it.each([
    ["un 422 de la API", () => json({ success: false, code: "validation_failed", message: "Contraseña incorrecta." }, 422), false],
    ["un 422 sin code", () => json({ success: false, message: "x" }, 422), true],
    ["un 422 gateway_session_mismatch", () => json({ success: false, code: "gateway_session_mismatch", message: "x" }, 422), true],
  ])("con marca previa, %s decide la marca según sea de la API", async (_nombre, respuesta, conserva) => {
    const storage = memoryStorage();
    storage.setItem(DELETION_UNCONFIRMED_KEY, "1");
    const eraseLocal = vi.fn(async () => undefined);

    await expect(
      deleteAccount({
        mode: "live", binding: MISMA_CUENTA, send: vi.fn(async () => respuesta()), password: "cuenta-de-prueba",
        eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(), storage,
      }),
    ).rejects.toMatchObject(conserva ? { code: "network_unconfirmed" } : { status: 422 });

    expect(eraseLocal).not.toHaveBeenCalled();
    expect(deletionUnconfirmed(storage)).toBe(conserva);
  });

  it("con marca previa, un 403 de la API confirma que la cuenta sigue viva y limpia la marca", async () => {
    const storage = memoryStorage();
    storage.setItem(DELETION_UNCONFIRMED_KEY, "1");
    const eraseLocal = vi.fn(async () => undefined);

    await expect(
      deleteAccount({
        mode: "live", binding: MISMA_CUENTA,
        send: vi.fn(async () => json({ success: false, code: "forbidden", message: "No permitido." }, 403)),
        password: "cuenta-de-prueba", eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(), storage,
      }),
    ).rejects.toMatchObject({ status: 403 });

    expect(eraseLocal).not.toHaveBeenCalled();
    expect(deletionUnconfirmed(storage)).toBe(false);
  });

  it("ApiClient real: borrado remoto real con la respuesta perdida y reintento con 401 no limpia el dispositivo", async () => {
    const client = new ApiClient();
    client.setConfig("live", API_URL);
    await client.login("persona@prueba.test", "cuenta-de-prueba");
    // Borrado remoto real cuya respuesta se perdió: el servidor ya suprimió la cuenta (y con ella la sesión).
    const primero = await client.send("/api/v1/me", { method: "DELETE", body: JSON.stringify({ password: "cuenta-de-prueba" }) });
    expect(primero.ok).toBe(true);
    expect(server.accountDeleted()).toBe(true);
    const storage = memoryStorage();
    storage.setItem(DELETION_UNCONFIRMED_KEY, "1");
    const eraseLocal = vi.fn(async () => undefined);

    await expect(
      deleteAccount({
        mode: "live", binding: MISMA_CUENTA, send: client.send, password: "cuenta-de-prueba",
        eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(), storage,
      }),
    ).rejects.toMatchObject({ status: 401, code: "reauth_required" });

    expect(eraseLocal).not.toHaveBeenCalled();
    expect(deletionUnconfirmed(storage)).toBe(true);
  });

  it("ApiClient real: si la API responde 410 account_deleted al reintento, se limpia el dispositivo", async () => {
    const client = new ApiClient();
    client.setConfig("live", API_URL);
    await client.login("persona@prueba.test", "cuenta-de-prueba");
    server.answerDeletedAccountWith(410);
    const primero = await client.send("/api/v1/me", { method: "DELETE", body: JSON.stringify({ password: "cuenta-de-prueba" }) });
    expect(primero.ok).toBe(true);
    const storage = memoryStorage();
    storage.setItem(DELETION_UNCONFIRMED_KEY, "1");
    const eraseLocal = vi.fn(async () => undefined);
    const forgetSession = vi.fn();

    await deleteAccount({
      mode: "live", binding: MISMA_CUENTA, send: client.send, password: "cuenta-de-prueba",
      eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession, storage,
    });

    expect(eraseLocal).toHaveBeenCalledOnce();
    expect(forgetSession).toHaveBeenCalledOnce();
    expect(deletionUnconfirmed(storage)).toBe(false);
    expect(deletionPending(storage)).toBe(false);
  });

  it("al arrancar, una marca sin confirmar nunca limpia el dispositivo; solo la marca confirmada lo hace", async () => {
    const sinConfirmar = memoryStorage();
    sinConfirmar.setItem(DELETION_UNCONFIRMED_KEY, "1");
    const cleanup = vi.fn(async () => undefined);
    expect(await resumePendingDeletion({ cleanup, forgetSession: vi.fn(), storage: sinConfirmar })).toBe(false);
    expect(cleanup).not.toHaveBeenCalled();
    expect(deletionUnconfirmed(sinConfirmar)).toBe(true);

    const confirmada = memoryStorage();
    confirmada.setItem(DELETION_PENDING_KEY, "1");
    expect(await resumePendingDeletion({ cleanup, forgetSession: vi.fn(), storage: confirmada })).toBe(true);
    expect(cleanup).toHaveBeenCalledOnce();
  });

  it.each([
    ["410 account_deleted", () => BORRADA(410), "borrada", true, false],
    ["404 account_deleted", () => BORRADA(404), "borrada", true, false],
    ["200: la cuenta sigue viva", () => json({ success: true, data: { user: { id: 1 } } }), "viva", false, false],
    ["204 sin cuerpo", () => new Response(null, { status: 204 }), "pendiente", false, true],
    ["200 en HTML de un proxy", () => new Response("<html>ok</html>", { status: 200, headers: { "Content-Type": "text/html" } }), "pendiente", false, true],
    ["200 sin el contrato", () => json({ ok: true }), "pendiente", false, true],
    ["200 de otra cuenta", () => json({ success: true, data: { user: { id: 2 } } }), "pendiente", false, true],
    ["401", () => UNAUTH(401), "pendiente", false, true],
    ["503", () => json({ success: false, code: "unavailable", message: "x" }, 503), "pendiente", false, true],
  ])("tras reautenticar, GET /me con %s decide la marca sin confirmar", async (_nombre, respuesta, resultado, limpia, queda) => {
    const storage = memoryStorage();
    storage.setItem(DELETION_UNCONFIRMED_KEY, "1");
    const eraseLocal = vi.fn(async () => undefined);
    const send = vi.fn(async () => respuesta());

    expect(await confirmarBorradoPendiente({ send, eraseLocal, forgetSession: vi.fn(), storage, idEsperado: 1 })).toBe(resultado);

    expect(send).toHaveBeenCalledWith("/api/v1/me", expect.objectContaining({ method: "GET" }));
    expect(eraseLocal).toHaveBeenCalledTimes(limpia ? 1 : 0);
    expect(deletionUnconfirmed(storage)).toBe(queda);
    expect(deletionPending(storage)).toBe(false);
  });

  it.each([
    ["410 account_deleted", () => BORRADA(410), "borrada", true],
    ["404 account_deleted", () => BORRADA(404), "borrada", true],
    ["401 (esta sesión no borró nada)", () => json({ success: false, data: null, message: "No autenticado.", code: "unauthenticated" }, 401), "pendiente", false],
    ["200 (nunca decide viva)", () => json({ success: true, data: { user: { id: 1 } } }), "pendiente", false],
    ["503", () => json({ success: false, code: "unavailable", message: "x" }, 503), "pendiente", false],
  ])("antes del login, GET /account/deletion-status con %s", async (_nombre, respuesta, resultado, limpia) => {
    const storage = memoryStorage();
    storage.setItem(DELETION_UNCONFIRMED_KEY, "1");
    const eraseLocal = vi.fn(async () => undefined);
    const send = vi.fn(async () => respuesta());

    expect(await comprobarBorradoSinSesion({ send, eraseLocal, forgetSession: vi.fn(), storage })).toBe(resultado);
    expect(send).toHaveBeenCalledWith("/api/v1/account/deletion-status", expect.objectContaining({ method: "GET" }));
    expect(eraseLocal).toHaveBeenCalledTimes(limpia ? 1 : 0);
    expect(deletionUnconfirmed(storage)).toBe(!limpia);
  });

  it("tras una recarga (ApiClient nuevo, sin clave del gateway en memoria), la ruta de estado llega sin pedir credenciales y confirma el borrado", async () => {
    server.answerDeletedAccountWith(410);
    server.markAccountDeleted();
    const client = new ApiClient();
    client.setConfig("live", API_URL);
    const storage = memoryStorage();
    storage.setItem(DELETION_UNCONFIRMED_KEY, "1");
    const eraseLocal = vi.fn(async () => undefined);
    const mark = server.log.length;

    expect(await comprobarBorradoSinSesion({ send: client.send, eraseLocal, forgetSession: vi.fn(), storage })).toBe("borrada");

    const pedidos = server.log.slice(mark).map((row) => `${row.method} ${row.path} ${row.status}`);
    expect(pedidos).toEqual(["GET /api/v1/account/deletion-status 410"]);
    expect(eraseLocal).toHaveBeenCalledOnce();
  });

  it("si no se puede escribir la marca sin confirmar, no se borra y eso no se vuelve una marca confirmada", async () => {
    const storage = memoryStorage();
    const setItem = storage.setItem;
    storage.setItem = (key: string, value: string) => {
      if (key === DELETION_UNCONFIRMED_KEY) throw new Error("cuota llena");
      setItem(key, value);
    };
    const send = vi.fn(async () => new Response(null, { status: 200 }));
    const cleanup = vi.fn(async () => undefined);

    await expect(
      deleteAccount({ mode: "live", binding: MISMA_CUENTA, send, password: "cuenta-de-prueba", eraseLocal: vi.fn(async () => undefined), eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(), storage }),
    ).rejects.toThrow();

    expect(send).not.toHaveBeenCalled();
    expect(deletionPending(storage)).toBe(false);
    expect(await resumePendingDeletion({ cleanup, forgetSession: vi.fn(), storage })).toBe(false);
    expect(cleanup).not.toHaveBeenCalled();
  });

  it("tras un 2xx, si falla guardar las marcas igual se limpia el dispositivo y se lanza AccountCleanupError", async () => {
    const storage = memoryStorage();
    const setItem = storage.setItem;
    storage.setItem = (key: string, value: string) => {
      if (key === DELETION_PENDING_KEY) throw new Error("cuota llena");
      setItem(key, value);
    };
    const eraseLocal = vi.fn(async () => undefined);
    const forgetSession = vi.fn();

    await expect(
      deleteAccount({ mode: "live", binding: MISMA_CUENTA, send: vi.fn(async () => new Response(null, { status: 200 })), password: "cuenta-de-prueba", eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession, storage }),
    ).rejects.toBeInstanceOf(AccountCleanupError);

    expect(eraseLocal).toHaveBeenCalledOnce();
    expect(forgetSession).toHaveBeenCalledOnce();
  });

  it("tras un 2xx, si fallan a la vez guardar la marca confirmada y borrar los datos, la marca sin confirmar se conserva y la comprobación se puede retomar", async () => {
    const storage = memoryStorage();
    const setItem = storage.setItem;
    storage.setItem = (key: string, value: string) => {
      if (key === DELETION_PENDING_KEY) throw new Error("cuota llena");
      setItem(key, value);
    };
    const eraseLocal = vi.fn(async () => { throw new Error("IndexedDB bloqueada"); });

    await expect(
      deleteAccount({ mode: "live", binding: MISMA_CUENTA, send: vi.fn(async () => new Response(null, { status: 200 })), password: "cuenta-de-prueba", eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(), storage }),
    ).rejects.toBeInstanceOf(AccountCleanupError);

    expect(storage.getItem(DELETION_PENDING_KEY)).toBeNull();
    expect(deletionUnconfirmed(storage)).toBe(true);

    // Al volver (otra carga de la app): la ruta de estado confirma y esta vez la limpieza termina.
    const eraseOk = vi.fn(async () => undefined);
    storage.setItem = setItem;
    const send = vi.fn(async () => json({ success: false, data: null, message: "La cuenta fue eliminada.", code: "account_deleted" }, 410));
    expect(await comprobarBorradoSinSesion({ send, eraseLocal: eraseOk, forgetSession: vi.fn(), storage })).toBe("borrada");
    expect(eraseOk).toHaveBeenCalledOnce();
    expect(deletionUnconfirmed(storage)).toBe(false);
  });

  it("sin intento previo sin confirmar, un 401 es una sesión vencida: no limpia nada, conserva la marca sin confirmar y pide reautenticar", async () => {
    const storage = memoryStorage();
    const eraseLocal = vi.fn(async () => undefined);

    await expect(
      deleteAccount({
        mode: "live", binding: MISMA_CUENTA, send: vi.fn(async () => UNAUTH(401)), password: "cuenta-de-prueba",
        eraseLocal, eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(), storage,
      }),
    ).rejects.toMatchObject({ status: 401, code: "reauth_required" });

    expect(eraseLocal).not.toHaveBeenCalled();
    expect(deletionUnconfirmed(storage)).toBe(true);
  });

  it("entre reintentos de red espera 1 s y luego 2 s", async () => {
    const esperar = vi.fn(async (_ms: number) => undefined);

    await expect(
      deleteAccount({
        mode: "live", binding: MISMA_CUENTA, send: vi.fn(async () => { throw sinRed(); }), password: "cuenta-de-prueba",
        eraseLocal: vi.fn(async () => undefined), eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(),
        storage: memoryStorage(), esperar,
      }),
    ).rejects.toMatchObject({ code: "network_unconfirmed" });

    expect(esperar.mock.calls.map(([ms]) => ms)).toEqual([1000, 2000]);
  });

  it("AppContext no reanuda el loop si el borrado quedó sin confirmar", async () => {
    const loop = { suspend: vi.fn(async () => undefined), resume: vi.fn() };
    const restore = vi.fn();

    await expect(
      deleteWithSyncSuspended(
        loop,
        () =>
          deleteAccount({
            mode: "live", binding: MISMA_CUENTA,
            send: vi.fn(async () => { throw sinRed(); }),
            password: "cuenta-de-prueba", eraseLocal: vi.fn(async () => undefined),
            eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(), storage: memoryStorage(),
          }),
        restore,
      ),
    ).rejects.toMatchObject({ code: "network_unconfirmed" });

    expect(loop.suspend).toHaveBeenCalledOnce();
    expect(restore).not.toHaveBeenCalled();
    expect(loop.resume).not.toHaveBeenCalled();
  });

  it.each([
    ["el 401 del gateway", () => json({ error: "unauthorized" }, 401)],
    ["el 401 de la API", () => UNAUTH(401)],
  ])("AppContext no reanuda el loop tras %s al borrar (la marca sin confirmar queda)", async (_nombre, respuesta) => {
    const loop = { suspend: vi.fn(async () => undefined), resume: vi.fn() };
    const restore = vi.fn();
    const storage = memoryStorage();

    await expect(
      deleteWithSyncSuspended(
        loop,
        () =>
          deleteAccount({
            mode: "live", binding: MISMA_CUENTA, send: vi.fn(async () => respuesta()),
            password: "cuenta-de-prueba", eraseLocal: vi.fn(async () => undefined),
            eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(), storage,
          }),
        restore,
      ),
    ).rejects.toMatchObject({ code: "reauth_required" });

    expect(deletionUnconfirmed(storage)).toBe(true);
    expect(loop.suspend).toHaveBeenCalledOnce();
    expect(restore).not.toHaveBeenCalled();
    expect(loop.resume).not.toHaveBeenCalled();
  });
```

**Cambios en el falso (Tarea 1), `tests/support/fakeVaultServer.ts`:**
- en `:345`, después de `accountDeleted = true;`, agregar `flags.signedIn = false;`: una cuenta suprimida ya no tiene sesión, y desde ahí toda ruta con sesión responde el 401 `unauthenticated` de la API (`:289,316`), como la API de hoy. Si otra prueba dependía de seguir con sesión tras borrar la cuenta, se ajusta esa aserción y se nombra en el commit;
- identidad de la sesión del navegador: `let sessionId = 1;` que sube en cada login correcto (`POST /api/v1/auth/login`) y con el método público nuevo `rotateSession(): void` (otra cookie: otro navegador o una sesión nueva); un `DELETE /api/v1/me` correcto guarda `deletedSessionId = sessionId`;
- método público nuevo `markAccountDeleted(): void` que deja el mismo estado que un `DELETE /api/v1/me` correcto (`accountDeleted = true`, `flags.signedIn = false`, `:345`, y `deletedSessionId = sessionId`), sin pasar por la red;
- ruta nueva `GET /api/v1/account/deletion-status`, agregada también a `FAKE_UNSIGNED` (`tests/support/fakeGateway.ts:7`: el falso no exige firma ni clave de sesión para ella, como el gateway real): con `accountDeleted && deletedAccountAnswer === 410 && sessionId === deletedSessionId`, `respond(410, { success: false, data: null, message: 'La cuenta fue eliminada.', code: 'account_deleted' })`; en cualquier otro caso, `respond(401, { success: false, data: null, message: 'No autenticado.', code: 'unauthenticated' })`. No mira `flags.signedIn`;
- ruta nueva `GET /api/v1/me` (hoy el falso no la atiende; `:331` solo tiene el `DELETE`): después de la comprobación del 410 de abajo, sin `flags.signedIn` responde el mismo 401 que el falso usa para una sesión ausente; con sesión, `ok({ user: { id: ACCOUNT_ID, name: 'Persona de prueba' } })`, igual que el login (`:299`);
- con `accountDeleted`, `POST /api/v1/auth/login` responde el mismo 422 de credenciales inválidas (`:294`): a una cuenta borrada no se entra, como en la API;
- estado nuevo `let deletedAccountAnswer: 401 | 410 = 401;` y método público `answerDeletedAccountWith(status: 401 | 410): void`. Con `accountDeleted && deletedAccountAnswer === 410 && sessionId === deletedSessionId` (como la API: solo a la sesión con que se borró), `DELETE /api/v1/me` y `GET /api/v1/me` responden, **antes** de la comprobación de sesión, `respond(410, { success: false, data: null, message: 'La cuenta fue eliminada.', code: 'account_deleted' })` (simula la API con el 410 del plan siguiente). Por omisión (401) nada cambia.

`server.failAccountDelete` (`tests/support/fakeVaultServer.ts:619`) ya acepta cualquier `status` numérico: no se cambia.

**Código, en `src/services/account.ts`:**
- Constante exportada `DELETION_UNCONFIRMED_KEY = "calify:v1:account-deletion-unconfirmed"` y funciones `markDeletionUnconfirmed(storage)`, `clearDeletionUnconfirmed(storage)` y `export function deletionUnconfirmed(storage = browserStorage()): boolean`, con el mismo manejo de errores que sus pares de la marca de hoy (`markDeletionPending`, `clearDeletionPending`, `deletionPending`) pero con **su propio** `WeakSet` de almacenamiento no confiable (`untrustedUnconfirmedStorage`, nunca `untrustedDeletionStorage`, `:101`): si no se puede escribir, `markDeletionUnconfirmed` lanza y marca como no confiable solo para `deletionUnconfirmed` (que entonces devuelve true: sincronización suspendida, nunca limpieza). Un fallo de la marca sin confirmar **no** hace que `deletionPending()` dé true ni que `resumePendingDeletion` limpie. El comentario de `DELETION_PENDING_KEY`/`markDeletionPending` (`:103`) y de `deletionPending` (`:126`) dice: «el servidor confirmó el borrado y falta la limpieza local; es lo único que limpia el dispositivo al arrancar». `resumePendingDeletion` no cambia (solo mira la marca confirmada); su comentario agrega que la marca sin confirmar nunca limpia.
- Mensaje exportado `MENSAJE_REAUTENTICAR = "Tu sesión se cerró. Inicia sesión de nuevo para comprobar si tu cuenta se eliminó; tus datos siguen en este dispositivo."`.
- Función privada `esCuentaBorrada(r: Response, cuerpo: unknown): boolean` = `(r.status === 404 || r.status === 410)` y cuerpo JSON con `success === false` y `code === "account_deleted"`.
- Función privada `confirmarYLimpiar(storage, options)` (el servidor YA confirmó: desde acá, todo fallo es de limpieza posterior): intenta `markDeletionPending(storage)` en su `try` (un fallo se recuerda, no corta); **siempre** sigue con `eraseLocal` y `forgetSession`. La marca sin confirmar se quita (`clearDeletionUnconfirmed`, en su `try`) **solo** si la confirmada quedó escrita **o** `eraseLocal` salió bien: nunca queda el dispositivo con datos y sin ninguna marca (si fallan las dos cosas, la sin confirmar sigue, la sincronización sigue suspendida y al volver se repite la comprobación con `comprobarBorradoSinSesion`). `clearDeletionPending` solo si `eraseLocal` salió bien. Si falló `eraseLocal` o cualquiera de las marcas, lanza `new AccountCleanupError("Tu cuenta se eliminó, pero no pudimos terminar de limpiar este dispositivo.", causa)`, que hace que `AppContext` (`:385`) llame `resetAfterDeletion()` y cierre el estado en memoria; la marca confirmada (si quedó escrita) queda para `resumePendingDeletion`.
- `deleteAccount` (modo live):
  1. `if (globalThis.navigator?.onLine === false) throw new AccountRequestError("Sin conexión: no se intentó eliminar la cuenta.", 0, "offline");` (antes de leer o poner marcas).
  2. `let habiaMarca = false; try { habiaMarca = storage?.getItem(DELETION_UNCONFIRMED_KEY) === "1"; } catch { /* sin marca legible */ }` (lectura cruda: `deletionUnconfirmed` devuelve true ante un almacenamiento no confiable).
  3. `markDeletionUnconfirmed(storage)` **en lugar de** `markDeletionPending` antes del `DELETE`.
  4. Hasta 3 intentos solo mientras `send` lance `ApiError` con `code === "network"`, esperando 1000 ms y 2000 ms con `options.esperar ?? ((ms) => new Promise((r) => setTimeout(r, ms)))` (`DeleteAccountOptions` gana `esperar?: (ms: number) => Promise<void>`); las pruebas «si se pierde la respuesta del DELETE…», «un error de red pasajero…» y «AppContext no reanuda el loop…» (dentro del `deleteAccount` del callback) agregan `esperar: async () => undefined` a su llamada, sin cambiar ninguna aserción; `huboRedSinConfirmar = true` en cada error de red. Si los 3 fallan: marca sin confirmar conservada y `new AccountRequestError("No pudimos confirmar si tu cuenta se eliminó. Tus datos siguen en este dispositivo; vuelve a intentarlo.", 0, "network_unconfirmed")`. Cualquier otra excepción: si `habiaMarca || huboRedSinConfirmar`, se conserva la marca y se lanza ese mismo `network_unconfirmed`; si no, `clearDeletionUnconfirmed` y se relanza el error original.
  5. Respuesta 2xx, o `esCuentaBorrada`: `confirmarYLimpiar`.
  6. Respuesta 401 (de la API o del gateway): la marca sin confirmar **se conserva** y se lanza `new AccountRequestError(MENSAJE_REAUTENTICAR, 401, "reauth_required")`. Nunca limpia.
  7. 403/422 de la API (JSON `success === false`, `code` string distinto de `"gateway_session_mismatch"`): `clearDeletionUnconfirmed` y se lanza `AccountRequestError` como hoy.
  8. Cualquier otra respuesta no-ok: si `habiaMarca || huboRedSinConfirmar`, marca conservada y `network_unconfirmed` (con el `status` de la respuesta); si no, `clearDeletionUnconfirmed` y se lanza como hoy.
- `export async function confirmarBorradoPendiente(options: { send: SignedSend; eraseLocal: () => Promise<void>; forgetSession: () => void; storage?: MarkStorage | null; idEsperado?: string | number }): Promise<"sin_marca" | "borrada" | "viva" | "pendiente">`: sin marca sin confirmar, `"sin_marca"` sin llamar a nada; si no, `GET /api/v1/me` con `send` (`{ method: "GET" }`).
  - `esCuentaBorrada` → `confirmarYLimpiar` y `"borrada"`.
  - **Viva solo con el contrato de la API:** status exactamente 200, cuerpo JSON con `success === true` y `data.user.id` string no vacío o número (`Session.user.id` es `string`, `src/types/domain.ts:30`; el falso usa `ACCOUNT_ID = '1'`), y, si viene `idEsperado`, `String(data.user.id) === String(idEsperado)`. Entonces `clearDeletionUnconfirmed` y `"viva"`.
  - Cualquier otra respuesta (204, 200 sin JSON o fuera del contrato, otro id, 401, 5xx) o excepción → `"pendiente"` (marca conservada).
- `export async function comprobarBorradoSinSesion(options: { send: SignedSend; eraseLocal: () => Promise<void>; forgetSession: () => void; storage?: MarkStorage | null }): Promise<"sin_marca" | "borrada" | "pendiente">`: sin marca sin confirmar, `"sin_marca"` sin llamar a nada; si no, `GET /api/v1/account/deletion-status` (`{ method: "GET" }`). `esCuentaBorrada` (410 o 404 con `account_deleted`) → `confirmarYLimpiar` y `"borrada"`; cualquier otra respuesta (401, 200, 5xx) o excepción → `"pendiente"`, sin tocar la marca. Nunca decide «viva».
- `src/services/api.ts`: `'GET /api/v1/account/deletion-status'` se agrega a `UNSIGNED_ROUTES` (`:17`, con el comentario: la sirve la API sin sesión, plan `account-deleted-410`) y a `SESSION_EXEMPT_ROUTES` (`:21`: su 401 significa «esta sesión no borró ninguna cuenta», no «la sesión caducó»).

**Código, en `src/context/AppContext.tsx`, `deleteWithSyncSuspended` (`:79-88`):** no restaura ni reanuda el loop cuando el error es `AccountCleanupError`, o `AccountRequestError` con `code` `"network_unconfirmed"` **o** `"reauth_required"`, **o** cuando al terminar queda cualquiera de las dos marcas (`deletionPending() || deletionUnconfirmed()`): un 401 del gateway no cierra la sesión de la API (`src/services/api.ts:155-160`) y el loop no puede arrancar con la marca puesta. Actualizar su comentario.

**Código, en `src/context/AppContext.tsx`, la suspensión dura mientras exista la marca:**
- En el efecto de sincronización (`:265`), la primera condición pasa a `if(settings.mode!=='live'||!session||locked||deletionPending()||deletionUnconfirmed()){syncLoop.current?.stop();syncLoop.current=null;return;}`.
- En `prepare` (`:232`), si `deletionPending()||deletionUnconfirmed()` no se llama a `syncOnceForAccount` (se sale antes, sin error).
- `signIn` y `signUp` siguen rechazando solo con `deletionPending()` (la confirmada, `:347`, `:349`): con la marca sin confirmar **se puede** iniciar sesión, que es justo lo que hace falta. En `signIn`, si `deletionUnconfirmed()`, **antes** de pedir el login: `const antes=await comprobarBorradoSinSesion({send:api.send,eraseLocal:eraseLocalAccount,forgetSession:()=>api.forgetSession()});` y si `antes==='borrada'` → `resetAfterDeletion()`, `setSessionNotice('Tu cuenta ya estaba eliminada: borramos sus datos de este dispositivo.')` y `return` sin login; cualquier otro resultado → se sigue con el login (la marca queda). Tras un login correcto, **después** del `setSessionNotice(null)` de hoy (`:347`) y antes de `refresh()`, si `deletionUnconfirmed()` sigue: `const r=await confirmarBorradoPendiente({send:api.send,eraseLocal:eraseLocalAccount,forgetSession:()=>api.forgetSession(),idEsperado:response.data.user.id});` y `r==='borrada'` → `resetAfterDeletion()`; `r==='viva'` → `setSessionNotice('Tu cuenta sigue activa: la eliminación no se completó. Si quieres eliminarla, vuelve a pedirlo en Ajustes.')`; `'pendiente'` → nada (la marca queda y la sincronización sigue suspendida).
- Si la sesión se cierra (cualquier 401 dispara `onSessionExpired`, `AppContext.tsx:282-285`) con la marca sin confirmar puesta, la persona pierde el botón de borrar; `signIn` la deja entrar y ahí se confirma (punto anterior): el aviso tiene que decirle que inicie sesión. En `src/services/account.ts` se exporta `export function avisoDeSesionCerrada(borradoSinConfirmar: boolean): string` que devuelve `MENSAJE_REAUTENTICAR` si `borradoSinConfirmar`, y si no `"Tu sesión se cerró. Vuelve a iniciar sesión."` (el texto de hoy). En `onSessionExpired` (`:284`), `setSessionNotice('Tu sesión se cerró. Vuelve a iniciar sesión.')` pasa a `setSessionNotice(avisoDeSesionCerrada(deletionUnconfirmed()))`. Pruebas, en `tests/account.test.ts`:
  ```ts
  it("el aviso de sesión cerrada dice cómo terminar un borrado pendiente", async () => {
    expect(avisoDeSesionCerrada(true)).toBe("Tu sesión se cerró. Inicia sesión de nuevo para comprobar si tu cuenta se eliminó; tus datos siguen en este dispositivo.");
    expect(avisoDeSesionCerrada(false)).toBe("Tu sesión se cerró. Vuelve a iniciar sesión.");
    const { readFile } = await import("node:fs/promises");
    const fuente = await readFile(new URL("../src/context/AppContext.tsx", import.meta.url), "utf8");
    expect(fuente).toContain("setSessionNotice(avisoDeSesionCerrada(deletionUnconfirmed()))");
  });
  ```
  (Agregar `avisoDeSesionCerrada` al import de `../src/services/account` del archivo.)
- En el `catch` de `deleteAccount` de `AppContext.tsx` (`:383-386`), si el error no es `AccountCleanupError` y `!deletionUnconfirmed()`, ejecutar `setSessionNotice(n=>n===null?null:avisoDeSesionCerrada(false))` (el 401 dispara `onSessionExpired` antes de que `deleteAccount` vea la respuesta; si al final no quedó marca, el aviso vuelve al texto normal).
- Decisión explícita: ni `network_unconfirmed` ni `reauth_required` llaman a `resetAfterDeletion()`. La persona sigue en la app con sus datos, ve el error y puede reintentar el borrado (o iniciar sesión, si se cerró); lo que registre mientras tanto no se sube mientras haya marca.

**Prueba de aceptación adicional**, en `tests/vault-desbloqueo-sincroniza.test.ts` (el único arnés que monta `AppProvider` en live con sesión y desbloqueo, `:83-191`), dentro de su `describe`, literal. Agregar al archivo `import { DELETION_PENDING_KEY, DELETION_UNCONFIRMED_KEY } from '../src/services/account';`. La marca se pone **después** de `signIn` y antes de `unlock` solo para aislar el efecto sobre la sincronización (`signIn` la permite y la confirmaría por su cuenta; eso lo prueba la prueba siguiente). `prepare` se comprueba por la red (`server.log`), no con un espía: `syncOnceForAccount` se llama dentro del mismo módulo y un `vi.spyOn` no lo vería.

```ts
  it.each([
    ['con la marca de borrado pendiente no arranca la sincronización', true],
    ['sin la marca de borrado pendiente arranca la sincronización (control)', false],
  ])('%s', async (_titulo, conMarca) => {
    const pass = passphrase();
    const a = device();
    await createSpace(a, pass);
    await a.store.set('food', ['manzana']);
    await a.sync.syncOnce();

    const storage = new MemoryStorage();
    storage.setItem('calify:v1:settings', JSON.stringify({ mode: 'live', apiUrl: 'http://localhost', audioEnabled: true }));
    const dom = fakeDom(storage);
    vi.stubGlobal('window', dom.window);
    vi.stubGlobal('document', dom.document);
    vi.stubGlobal('location', dom.window.location);
    vi.stubGlobal('localStorage', storage);
    vi.stubGlobal('IS_REACT_ACT_ENVIRONMENT', true);
    const header = server.header();
    if (!header) throw new Error('sin encabezado');
    await healthStore.adoptHeader(headerFromWire(header));
    const start = vi.spyOn(SyncLoop.prototype, 'start');

    await act(async () => {
      root = createRoot(dom.container);
      root.render(React.createElement(AppProvider, null, React.createElement(Probe)));
      await Promise.resolve();
    });
    if (!app) throw new Error('sin contexto');
    await act(async () => app?.signIn('persona@prueba.test', 'cuenta-segura-123'));
    if (conMarca) storage.setItem(DELETION_UNCONFIRMED_KEY, '1');
    const mark = server.log.length;
    await act(async () => app?.unlock(pass));
    await act(async () => new Promise(resolve => setTimeout(resolve, 50)));

    expect(app?.locked).toBe(false);
    const boveda = server.log.slice(mark).filter(row => row.path.startsWith('/api/v1/vault'));
    if (conMarca) {
      expect(start).not.toHaveBeenCalled();
      expect(boveda).toHaveLength(0);
    } else {
      expect(start).toHaveBeenCalledOnce();
      expect(boveda.length).toBeGreaterThan(0);
    }
    await act(async () => app?.lockNow());
  });

  it.each([
    ['cuenta borrada y misma sesión (410): limpia el dispositivo sin intentar el login', 'borrada'],
    ['cuenta viva: GET, login y GET, y avisa que la cuenta sigue activa', 'viva'],
    ['cuenta borrada pero otra sesión: no hay 410 y no se limpia nada', 'otra-sesion'],
  ])('con la marca sin confirmar, signIn confirma con GET /me: %s', async (_titulo, caso) => {
    const pass = passphrase();
    const a = device();
    await createSpace(a, pass);
    await a.sync.syncOnce();

    const storage = new MemoryStorage();
    storage.setItem('calify:v1:settings', JSON.stringify({ mode: 'live', apiUrl: 'http://localhost', audioEnabled: true }));
    storage.setItem(DELETION_UNCONFIRMED_KEY, '1');
    const dom = fakeDom(storage);
    vi.stubGlobal('window', dom.window);
    vi.stubGlobal('document', dom.document);
    vi.stubGlobal('location', dom.window.location);
    vi.stubGlobal('localStorage', storage);
    vi.stubGlobal('IS_REACT_ACT_ENVIRONMENT', true);
    const header = server.header();
    if (!header) throw new Error('sin encabezado');
    await healthStore.adoptHeader(headerFromWire(header));
    if (caso !== 'viva') {
      server.answerDeletedAccountWith(410);
      server.markAccountDeleted();
    }
    if (caso === 'otra-sesion') server.rotateSession();

    await act(async () => {
      root = createRoot(dom.container);
      root.render(React.createElement(AppProvider, null, React.createElement(Probe)));
      await Promise.resolve();
    });
    if (!app) throw new Error('sin contexto');
    const mark = server.log.length;
    await act(async () => {
      await app?.signIn('persona@prueba.test', 'cuenta-segura-123').catch(() => undefined);
    });

    const pedidos = server.log.slice(mark);
    const orden = pedidos
      .filter(row => row.path === '/api/v1/account/deletion-status' || (row.path === '/api/v1/me' && row.method === 'GET') || row.path === '/api/v1/auth/login')
      .map(row => `${row.method} ${row.path} ${row.status}`);
    expect(storage.getItem(DELETION_PENDING_KEY)).toBeNull();
    if (caso === 'borrada') {
      expect(orden).toEqual(['GET /api/v1/account/deletion-status 410']);
      expect(storage.getItem(DELETION_UNCONFIRMED_KEY)).toBeNull();
      expect(app?.sessionNotice).toBe('Tu cuenta ya estaba eliminada: borramos sus datos de este dispositivo.');
    } else if (caso === 'viva') {
      // La ruta de estado da 401 (esta sesión no borró nada) y no decide: decide el GET /me posterior al login.
      expect(orden.slice(0, 3)).toEqual(['GET /api/v1/account/deletion-status 401', 'POST /api/v1/auth/login 200', 'GET /api/v1/me 200']);
      expect(storage.getItem(DELETION_UNCONFIRMED_KEY)).toBeNull();
      expect(app?.sessionNotice).toBe('Tu cuenta sigue activa: la eliminación no se completó. Si quieres eliminarla, vuelve a pedirlo en Ajustes.');
    } else {
      expect(orden.some(linea => linea.endsWith(' 410'))).toBe(false);
      expect(storage.getItem(DELETION_UNCONFIRMED_KEY)).toBe('1');
      expect(app?.sessionNotice ?? '').not.toContain('eliminada');
    }
  });

  it('un 401 al borrar no borra el dispositivo: conserva la marca sin confirmar y el aviso pide iniciar sesión para comprobar', async () => {
    const pass = passphrase();
    const a = device();
    await createSpace(a, pass);
    await a.sync.syncOnce();

    const storage = new MemoryStorage();
    storage.setItem('calify:v1:settings', JSON.stringify({ mode: 'live', apiUrl: 'http://localhost', audioEnabled: true }));
    const dom = fakeDom(storage);
    vi.stubGlobal('window', dom.window);
    vi.stubGlobal('document', dom.document);
    vi.stubGlobal('location', dom.window.location);
    vi.stubGlobal('localStorage', storage);
    vi.stubGlobal('IS_REACT_ACT_ENVIRONMENT', true);
    const header = server.header();
    if (!header) throw new Error('sin encabezado');
    await healthStore.adoptHeader(headerFromWire(header));

    await act(async () => {
      root = createRoot(dom.container);
      root.render(React.createElement(AppProvider, null, React.createElement(Probe)));
      await Promise.resolve();
    });
    if (!app) throw new Error('sin contexto');
    await act(async () => app?.signIn('persona@prueba.test', 'cuenta-segura-123'));
    await act(async () => app?.unlock(pass));
    server.failAccountDelete(401, 'Unauthenticated.', 'unauthenticated');

    await act(async () => {
      await app?.deleteAccount('cuenta-segura-123').catch(() => undefined);
    });

    expect(app?.sessionNotice).toBe('Tu sesión se cerró. Inicia sesión de nuevo para comprobar si tu cuenta se eliminó; tus datos siguen en este dispositivo.');
    expect(storage.getItem(DELETION_UNCONFIRMED_KEY)).toBe('1');
    expect(storage.getItem(DELETION_PENDING_KEY)).toBeNull();
    expect(app?.locked).toBe(false);
  });

  it('pasos y caminata registrados en el mismo ciclo suman los dos, en el panel y en el almacén', async () => {
    const pass = passphrase();
    const a = device();
    await createSpace(a, pass);
    await a.sync.syncOnce();

    const storage = new MemoryStorage();
    storage.setItem('calify:v1:settings', JSON.stringify({ mode: 'live', apiUrl: 'http://localhost', audioEnabled: true }));
    const dom = fakeDom(storage);
    vi.stubGlobal('window', dom.window);
    vi.stubGlobal('document', dom.document);
    vi.stubGlobal('location', dom.window.location);
    vi.stubGlobal('localStorage', storage);
    vi.stubGlobal('IS_REACT_ACT_ENVIRONMENT', true);
    const header = server.header();
    if (!header) throw new Error('sin encabezado');
    await healthStore.adoptHeader(headerFromWire(header));

    await act(async () => {
      root = createRoot(dom.container);
      root.render(React.createElement(AppProvider, null, React.createElement(Probe)));
      await Promise.resolve();
    });
    if (!app) throw new Error('sin contexto');
    await act(async () => app?.signIn('persona@prueba.test', 'cuenta-segura-123'));
    await act(async () => app?.unlock(pass));

    await act(async () => {
      app?.addSteps(100);
      app?.recordWalk(5);
      await new Promise(resolve => setTimeout(resolve, 50));
    });

    expect(app?.dashboard.steps).toBe(100);
    expect(app?.dashboard.walkMinutes).toBe(5);
    expect(await healthStore.get('activity:' + todayLocal(), null)).toEqual({ steps: 100, walkMinutes: 5 });
    await act(async () => app?.lockNow());
  });

  it('con el panel de ayer, el primer registro del día nuevo avanza el panel y guarda en el registro de hoy sin tocar el de ayer', async () => {
    // Solo se simula el reloj (Date): los temporizadores siguen siendo reales.
    vi.setSystemTime(new Date(2026, 11, 5, 12, 0, 0));
    try {
      const pass = passphrase();
      const a = device();
      await createSpace(a, pass);
      await a.sync.syncOnce();

      const storage = new MemoryStorage();
      storage.setItem('calify:v1:settings', JSON.stringify({ mode: 'live', apiUrl: 'http://localhost', audioEnabled: true }));
      const dom = fakeDom(storage);
      vi.stubGlobal('window', dom.window);
      vi.stubGlobal('document', dom.document);
      vi.stubGlobal('location', dom.window.location);
      vi.stubGlobal('localStorage', storage);
      vi.stubGlobal('IS_REACT_ACT_ENVIRONMENT', true);
      const header = server.header();
      if (!header) throw new Error('sin encabezado');
      await healthStore.adoptHeader(headerFromWire(header));

      await act(async () => {
        root = createRoot(dom.container);
        root.render(React.createElement(AppProvider, null, React.createElement(Probe)));
        await Promise.resolve();
      });
      if (!app) throw new Error('sin contexto');
      await act(async () => app?.signIn('persona@prueba.test', 'cuenta-segura-123'));
      await act(async () => app?.unlock(pass));

      await act(async () => {
        app?.addSteps(100);
        app?.recordWalk(5);
        await new Promise(resolve => setTimeout(resolve, 50));
      });
      expect(app?.dashboard.date).toBe('2026-12-05');

      // Pasa la medianoche con la app abierta: el panel sigue en el 5 hasta el primer registro.
      vi.setSystemTime(new Date(2026, 11, 6, 9, 0, 0));
      await act(async () => {
        app?.addSteps(30);
        await new Promise(resolve => setTimeout(resolve, 50));
      });

      expect(app?.dashboard.date).toBe('2026-12-06');
      expect(app?.dashboard.steps).toBe(30);
      expect(app?.dashboard.walkMinutes).toBe(0);
      expect(await healthStore.get('activity:2026-12-06', null)).toEqual({ steps: 30, walkMinutes: 0 });
      expect(await healthStore.get('activity:2026-12-05', null)).toEqual({ steps: 100, walkMinutes: 5 });
      await act(async () => app?.lockNow());
    } finally {
      vi.useRealTimers();
    }
  });
```

Estas dos pruebas usan los nombres que expone `useApp()` (`deleteAccount`, `sessionNotice`, `addSteps`, `recordWalk`, `dashboard`); si alguno difiere, se usa el equivalente real sin cambiar lo que se afirma. Importar `todayLocal` desde donde lo exporta el repo (`src/lib/day.ts` o el módulo que lo define). **Las pruebas «pasos y caminata registrados en el mismo ciclo…» y «con el panel de ayer, el primer registro del día nuevo…» NO se agregan en la Tarea 1:** se agregan a `tests/vault-desbloqueo-sincroniza.test.ts` al empezar la Tarea 3, antes de su rojo (con el `AppContext` de hoy fallan, y la verificación de la Tarea 1 corre `npx vitest run` completo). La del cambio de día es la de integración que cubre el efecto real (las de `rollover-panel.test.ts` prueban la función pura y el cableado).

Si `app.locked` no existe con ese nombre en el contexto, se usa el campo equivalente que expone `useApp()` (el que `AppContext` saca de `useEspacioSeguro`), sin cambiar el resto. Esa prueba entra en el comando **Rojo** de la tarea con el filtro `-t "marca de borrado pendiente"`.

**Rojo:**
```
~/bin/carga-segura p10-1-rojo -- npx vitest run tests/account.test.ts tests/vault-desbloqueo-sincroniza.test.ts -t "respuesta del DELETE|respuesta perdida y luego|error de red pasajero|no es de red|no limpia nada|account_deleted|no se toma como cuenta borrada|ApiClient real|sesión vencida|borrado quedó sin confirmar|no reanuda el loop tras|marca de borrado pendiente|marca sin confirmar|entre reintentos de red|403 de la API confirma|decide la marca según sea de la API|aviso de sesión cerrada|sin conexión no se intenta|un 401 al borrar"
```

**Verificación:**
```
~/bin/carga-segura p10-1 -- npx vitest run
~/bin/carga-segura p10-1-tsc -- npx tsc --noEmit
~/bin/carga-segura p10-1-lint-rama -- env LINT_BASE=37d0592 npm run lint
~/bin/carga-segura p10-1-lint -- npm run lint:cuenta
~/bin/carga-segura p10-1-eslint -- npx eslint src/context/AppContext.tsx tests/support/fakeVaultServer.ts
```

**Commit:** `fix(cuenta): una respuesta perdida del borrado no deja datos de una cuenta borrada en el dispositivo` -- `src/services/account.ts src/context/AppContext.tsx tests/account.test.ts tests/vault-desbloqueo-sincroniza.test.ts` (más `tests/support/fakeVaultServer.ts` si se amplió).

## Tarea 2: la prueba de la contraseña mira lo que de verdad se registra

**Cambio en `tests/support/fakeVaultServer.ts:240`:** el registro guarda el cuerpo real de todas las rutas: `body: req.body` (se quita el caso especial de `/api/v1/me`). Si otra prueba dependía de ese `null`, se ajusta esa aserción y se nombra en el commit.

**Prueba de aceptación:** reemplazar la prueba «rechaza contraseña ausente o incorrecta y no registra su cuerpo» (`tests/account.test.ts:641-662`) por esta, literal:

```ts
  it("la contraseña de la cuenta solo viaja en el cuerpo del DELETE: ni en la URL, ni en cabeceras, ni en la consola, ni en el almacenamiento", async () => {
    // IndexedDB propio y vacío para esta prueba (la bóveda y el healthStore viven ahí): al final se vuelca entero.
    vi.stubGlobal("indexedDB", new IDBFactory());
    const client = new ApiClient();
    client.setConfig("live", API_URL);
    await client.login("persona@prueba.test", "cuenta-de-prueba");
    const consola = (["log", "info", "warn", "error", "debug"] as const).map((m) =>
      vi.spyOn(console, m).mockImplementation(() => undefined),
    );
    const secreto = "contraseña-equivocada-XYZ";

    const empty = await client.send("/api/v1/me", {
      method: "DELETE",
      body: JSON.stringify({ password: "" }),
    });
    expect(empty.status).toBe(422);

    // La contraseña equivocada entra por la fachada real (deleteAccount) con el cliente real y el
    // almacenamiento por omisión del navegador (sin `storage`): si la fachada la registrara o la
    // guardara, las comprobaciones de abajo lo verían.
    await expect(
      deleteAccount({
        mode: "live", binding: MISMA_CUENTA, send: client.send, password: secreto,
        eraseLocal: vi.fn(async () => undefined), eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(),
      }),
    ).rejects.toMatchObject({ status: 422 });
    expect(server.accountDeleted()).toBe(false);

    // Lo que capturó la red: el cuerpo del DELETE sí la lleva (la prueba no es vacía) …
    const deletes = server.log.filter((e) => e.method === "DELETE" && e.path === "/api/v1/me");
    expect(deletes.length).toBeGreaterThan(0);
    expect(deletes.some((e) => (e.body ?? "").includes(secreto))).toBe(true);
    // … y en nada más: ni en la ruta, la query ni las cabeceras de ninguna petición.
    for (const e of [...server.log, ...server.gatewayLog]) {
      expect(JSON.stringify({ path: e.path, query: e.query, headers: e.headers })).not.toContain(secreto);
      // El cuerpo solo puede llevarla en el propio DELETE /api/v1/me (el gateway lo reenvía tal cual).
      if (!(e.method === "DELETE" && e.path === "/api/v1/me")) expect(e.body ?? "").not.toContain(secreto);
    }
    // Ni la consola ni el almacenamiento del navegador la guardan.
    for (const spy of consola) {
      expect(JSON.stringify(spy.mock.calls)).not.toContain(secreto);
      spy.mockRestore();
    }
    const guardado = [localStorage, sessionStorage]
      .flatMap((s) => Object.keys(s).map((k) => `${k}=${s.getItem(k)}`))
      .join("\n");
    expect(guardado).not.toContain(secreto);
    // Ni IndexedDB: cada base, cada almacén, cada valor.
    const volcado: string[] = [];
    for (const { name } of await indexedDB.databases()) {
      if (!name) continue;
      const db = await new Promise<IDBDatabase>((ok, mal) => {
        const r = indexedDB.open(name);
        r.onsuccess = () => ok(r.result);
        r.onerror = () => mal(r.error);
      });
      for (const almacen of Array.from(db.objectStoreNames)) {
        const valores = await new Promise<unknown[]>((ok, mal) => {
          const r = db.transaction(almacen, "readonly").objectStore(almacen).getAll();
          r.onsuccess = () => ok(r.result);
          r.onerror = () => mal(r.error);
        });
        volcado.push(`${name}/${almacen}=${JSON.stringify(valores)}`);
      }
      db.close();
    }
    expect(volcado.join("\n")).not.toContain(secreto);
    vi.unstubAllGlobals();
  });
```

Si `server.gatewayLog` no está expuesto por `createFakeVaultServer`, se expone como getter de solo lectura (igual que `log`).

`tests/account.test.ts` gana `import { IDBFactory } from "fake-indexeddb";` entre sus imports. No se agrega `fake-indexeddb/auto`, que cambiaría el global para las demás pruebas del archivo (`:447` ya pone su propio `indexedDB` con `vi.stubGlobal`). `fake-indexeddb` ya está en `package.json:42`.

**Rojo** (con el `body: null` todavía en el servidor falso; debe fallar):
```
~/bin/carga-segura p10-2-rojo -- npx vitest run tests/account.test.ts -t "solo viaja en el cuerpo del DELETE"
```

**Verificación:**
```
~/bin/carga-segura p10-2 -- npx vitest run
~/bin/carga-segura p10-2-tsc -- npx tsc --noEmit
~/bin/carga-segura p10-2-lint-rama -- env LINT_BASE=37d0592 npm run lint
~/bin/carga-segura p10-2-eslint -- npx eslint tests/support/fakeVaultServer.ts tests/integracion-cuenta-derechos.test.ts tests/account.test.ts
~/bin/carga-segura p10-2-build -- npm run build
~/bin/carga-segura p10-2-e2e -- npx playwright test e2e/cuenta-derechos.e2e.ts e2e/privacidad.e2e.ts
```

**Ajuste obligatorio en `tests/integracion-cuenta-derechos.test.ts`:** la línea 54 (`expect(deletes()[0]?.body).toBeNull();`) pasa a `expect(deletes()[0]?.body ?? "").toContain(CUENTA_PASS);` y el título de esa prueba cambia «…no deja la contraseña en el registro de peticiones» por «…y la contraseña solo viaja en el cuerpo del DELETE».

**Commit:** `test(cuenta): la prueba de la contraseña revisa el cuerpo real y la consola, no un registro anulado` -- `tests/support/fakeVaultServer.ts tests/account.test.ts tests/integracion-cuenta-derechos.test.ts` más cualquier otra prueba que hubiera que ajustar, nombrada en el mensaje.

## Tarea 3: al cambiar de día, los registros parten de la actividad de hoy, no de los totales de ayer

**Diseño.**

- En `src/lib/day.ts`, funciones puras (sobre `ActividadDelDia`):
  - `registroDePasos(p, count)` → `{ steps: Math.max(0, Math.round(count)), walkMinutes: p.walkMinutes }`;
  - `sumaDePasos(p, delta)` → si `delta > 0`, `registroDePasos(p, p.steps + delta)`; si no, `{ steps: p.steps, walkMinutes: p.walkMinutes }`;
  - `registroDeCaminata(p, minutes)` → `{ steps: p.steps, walkMinutes: p.walkMinutes + minutes }`.
- Y el flujo testeable: `export async function registrarSobreHoy<T extends PanelDelDia>(panel: () => T, today: string, leer: (clave: string) => Promise<ActividadDelDia | null>, aplicar: (p: ActividadDelDia) => ActividadDelDia, fijar: (panel: T) => void): Promise<{ panel: T; clave: string; actividad: ActividadDelDia }>`:
  1. `const avanzado = await panelDelDia(panel(), today, leer);`
  2. vuelve a leer `panel()` **después** del `await`; si ya es de `today` (otra llamada lo avanzó mientras tanto) parte de ese, si no, de `avanzado`;
  3. `actividad = aplicar(base)`; `const nuevo = { ...base, ...actividad }`; **`fijar(nuevo)` de forma síncrona, sin ningún `await` entre leer `panel()` en el paso 2 y `fijar`** (dos llamadas en el mismo ciclo, como `addSteps(100); recordWalk(5)`, se encadenan: la segunda lee el panel que fijó la primera); devuelve `{ panel: nuevo, clave: \`activity:${today}\`, actividad }`.
- En `AppContext.tsx`:
  - junto a `dashRef` (`:292`), `const leerActividad=(clave:string)=>healthStore.get<ActividadDelDia|null>(clave,null);` (importar el tipo `ActividadDelDia` desde `../lib/day`); `avanzarDia` se declara después de `dashRef` y antes del efecto de `:296`;
  - `const avanzarDia=useCallback(async()=>{…},[])` (solo usa refs y `healthStore`), que hace lo de `revisar` (`:298-302`) **sin pisar un registro hecho durante la lectura**: se implementa como `const antes=dashRef.current.date;const r=await registrarSobreHoy(()=>dashRef.current,todayLocal(),leerActividad,p=>p,p=>{if(dashRef.current.date!==p.date)dashRef.current=p;});if(antes===r.panel.date)return;setDashboard(d=>d.date===r.panel.date?d:r.panel);` (con `aplicar=p=>p` no guarda nada; si otra llamada ya avanzó el panel, `fijar` no lo toca). Todo el cuerpo va en `try{…}catch(e){setError(e instanceof Error?e.message:'No se pudo leer el dato cifrado.')}`. **`const avanzarDia=useCallback(...)` va completa en una sola línea, incluido el `try/catch`** (la prueba de código fuente lee hasta el primer salto de línea). `revisar` la usa y el efecto la lleva en sus dependencias.
  - `setSteps`, `addSteps` y `recordWalk`: `void (async()=>{try{const r=await registrarSobreHoy(()=>dashRef.current,todayLocal(),leerActividad,p=>registroDePasos|sumaDePasos|registroDeCaminata(p,…),fijarPanel);persist(r.clave,r.actividad);setDashboard(d=>d.date===r.panel.date?{...d,<solo el campo que cambia>}:r.panel);syncLoop.current?.notify();}catch(e){setError(e instanceof Error?e.message:'No se pudo guardar el dato cifrado.');}})()`, con `const fijarPanel=(p:typeof dashRef.current)=>{dashRef.current=p;};` declarado junto a `leerActividad`. Una lectura que falla (espacio bloqueado, almacén dañado) no deja una promesa rechazada sin atender. `dashRef.current` se fija dentro de `registrarSobreHoy`, de forma síncrona y sin `await` desde la relectura del panel, así dos registros del mismo ciclo no se pisan (la prueba concurrente de `rollover-panel.test.ts` y la de comportamiento de `vault-desbloqueo-sincroniza.test.ts` lo cubren). `recordWalk` actualiza el mapa con el total guardado, literal: `setWalkMinutesByDate(m=>({...m,[r.panel.date]:r.actividad.walkMinutes}))`. Firmas públicas sin cambios. Estilo denso del archivo (está en `.prettierignore`), cada una de las tres en una sola línea.

**Pruebas de aceptación.** En `tests/rollover-panel.test.ts`, ampliar el import a `import { panelDelDia, registroDePasos, sumaDePasos, registroDeCaminata, registrarSobreHoy } from '../src/lib/day';` y agregar, literal:

```ts
describe('registros sobre el panel de hoy', () => {
  const ayer = { date: '2026-12-05', steps: 8000, walkMinutes: 40, message: 'x' };

  it('sobre el panel de ayer sin actividad guardada, el registro parte de cero y se guarda en la clave de hoy', async () => {
    const r = await registrarSobreHoy(() => ayer, '2026-12-06', async () => null, (p) => sumaDePasos(p, 100));
    expect(r.clave).toBe('activity:2026-12-06');
    expect(r.actividad).toEqual({ steps: 100, walkMinutes: 0 });
    expect(r.panel).toMatchObject({ date: '2026-12-06', steps: 100, walkMinutes: 0, message: 'x' });
  });

  it('si hoy ya había actividad guardada (otro dispositivo), el registro parte de ella', async () => {
    const leidas: string[] = [];
    const r = await registrarSobreHoy(() => ayer, '2026-12-06', async (k) => { leidas.push(k); return { steps: 300, walkMinutes: 10 }; }, (p) => registroDeCaminata(p, 5));
    expect(leidas).toEqual(['activity:2026-12-06']);
    expect(r.actividad).toEqual({ steps: 300, walkMinutes: 15 });
  });

  it('si otra llamada ya avanzó el panel mientras se leía, parte de ese panel y no pisa su registro', async () => {
    let actual: typeof ayer = ayer;
    const r = await registrarSobreHoy(() => actual, '2026-12-06', async () => {
      actual = { ...ayer, date: '2026-12-06', steps: 100, walkMinutes: 0 };
      return null;
    }, (p) => registroDeCaminata(p, 5));
    expect(r.actividad).toEqual({ steps: 100, walkMinutes: 5 });
  });

  it('con el panel ya de hoy no lee el almacén', async () => {
    const hoy = { ...ayer, date: '2026-12-06', steps: 50, walkMinutes: 3 };
    const leer = vi.fn(async () => null);
    const r = await registrarSobreHoy(() => hoy, '2026-12-06', leer, (p) => sumaDePasos(p, 10));
    expect(leer).not.toHaveBeenCalled();
    expect(r.actividad).toEqual({ steps: 60, walkMinutes: 3 });
  });

  it('sumaDePasos ignora deltas no positivos y registroDePasos no baja de cero', () => {
    const p = { steps: 50, walkMinutes: 3 };
    expect(sumaDePasos(p, 0)).toEqual(p);
    expect(sumaDePasos(p, -10)).toEqual(p);
    expect(registroDePasos(p, -7)).toEqual({ steps: 0, walkMinutes: 3 });
  });

  it('AppContext registra pasos y caminatas con registrarSobreHoy', async () => {
    const { readFile } = await import('node:fs/promises');
    const fuente = await readFile(new URL('../src/context/AppContext.tsx', import.meta.url), 'utf8');
    for (const [fn, pura] of [['setSteps', 'registroDePasos('], ['addSteps', 'sumaDePasos('], ['recordWalk', 'registroDeCaminata(']]) {
      const inicio = fuente.indexOf(`const ${fn}=`);
      expect(inicio, fn).toBeGreaterThan(-1);
      const linea = fuente.slice(inicio, fuente.indexOf('\n', inicio));
      expect(linea, fn).toContain('registrarSobreHoy(');
      expect(linea, fn).toContain(pura);
      expect(linea, fn).toContain('fijarPanel)');
      expect(linea, fn).toContain('persist(r.clave,r.actividad)');
      expect(linea, fn).toContain('catch(');
    }
    const inicio = fuente.indexOf('const avanzarDia=');
    expect(inicio, 'avanzarDia').toBeGreaterThan(-1);
    const avanzar = fuente.slice(inicio, fuente.indexOf('\n', inicio));
    expect(avanzar).toContain('registrarSobreHoy(');
    expect(avanzar).toContain('if(antes===r.panel.date)return;');
    expect(avanzar).toContain('setDashboard(d=>d.date===r.panel.date?d:r.panel)');
    expect(avanzar).toContain('leerActividad');
    const walk = fuente.slice(fuente.indexOf('const recordWalk='), fuente.indexOf('\n', fuente.indexOf('const recordWalk=')));
    expect(walk).toContain('setWalkMinutesByDate(m=>({...m,[r.panel.date]:r.actividad.walkMinutes}))');
    expect(avanzar).toContain('catch(');
  });

  it('dos registros en el mismo ciclo se encadenan y ninguno pisa al otro', async () => {
    let actual: typeof ayer = { ...ayer, date: '2026-12-06', steps: 0, walkMinutes: 0 };
    const fijar = (p: typeof ayer) => { actual = p; };
    await Promise.all([
      registrarSobreHoy(() => actual, '2026-12-06', async () => null, (p) => sumaDePasos(p, 100), fijar),
      registrarSobreHoy(() => actual, '2026-12-06', async () => null, (p) => registroDeCaminata(p, 5), fijar),
    ]);
    expect(actual).toMatchObject({ steps: 100, walkMinutes: 5 });
  });

  it('un avance de día no pisa un registro hecho mientras se leía', async () => {
    let actual: typeof ayer = ayer;
    const r = await registrarSobreHoy(() => actual, '2026-12-06', async () => {
      actual = { ...ayer, date: '2026-12-06', steps: 100, walkMinutes: 0 };
      return null;
    }, (p) => p);
    expect(r.panel).toMatchObject({ date: '2026-12-06', steps: 100, walkMinutes: 0 });
    expect(actual.date).toBe(r.panel.date);
  });
});
```

(Agregar `vi` al import de `vitest` del archivo. En las demás pruebas de este bloque, toda llamada a `registrarSobreHoy` con cuatro argumentos lleva como quinto `() => undefined`; ninguna aserción cambia.)

**Ajuste obligatorio en `tests/pasos-cableado.test.ts:20-21`:** exige `/addSteps[^;]*setSteps\(/`, que el nuevo `addSteps` ya no cumple. La línea 21 pasa a `expect(context).toMatch(/const addSteps=[^\n]*sumaDePasos\(/);` y el archivo entra en el commit de esta tarea.

**Rojo:**
```
~/bin/carga-segura p10-3-rojo -- npx vitest run tests/rollover-panel.test.ts
~/bin/carga-segura p10-3-rojo-app -- npx vitest run tests/vault-desbloqueo-sincroniza.test.ts -t "mismo ciclo|panel de ayer"
```

**Verificación:**
```
~/bin/carga-segura p10-3 -- npx vitest run
~/bin/carga-segura p10-3-tsc -- npx tsc --noEmit
~/bin/carga-segura p10-3-lint-rama -- env LINT_BASE=37d0592 npm run lint
~/bin/carga-segura p10-3-eslint -- npx eslint src/lib/day.ts src/context/AppContext.tsx tests/rollover-panel.test.ts
```

**Commit:** `fix(panel): al cambiar de día, pasos y caminatas parten de la actividad de hoy y no suman los totales de ayer` -- `src/lib/day.ts src/context/AppContext.tsx tests/rollover-panel.test.ts tests/pasos-cableado.test.ts tests/vault-desbloqueo-sincroniza.test.ts`.

## Tarea 4: exportar confirma en pantalla y el 429 dice cuándo reintentar

### 4a. Confirmación de la descarga

**Pruebas de aceptación** en `tests/account-ui.test.tsx` (usa el `app` falso del archivo; agregar `import { createElement } from "react";` si falta). `stamp()` es `new Date().toISOString().slice(0,10)` (`Goals.tsx:41`), así que el nombre tiene forma `calify-fit-exportacion-AAAA-MM-DD.json`:

```tsx
  describe("confirmación de la exportación", () => {
    const original = { create: URL.createObjectURL, revoke: URL.revokeObjectURL };
    beforeEach(() => {
      Object.assign(URL, { createObjectURL: vi.fn(() => "blob:prueba"), revokeObjectURL: vi.fn() });
      vi.spyOn(HTMLAnchorElement.prototype, "click").mockImplementation(() => undefined);
    });
    afterEach(() => {
      Object.assign(URL, { createObjectURL: original.create, revokeObjectURL: original.revoke });
      vi.restoreAllMocks();
    });
    const exportar = () => {
      fireEvent.click(screen.getByLabelText("Entiendo que el archivo queda legible"));
      fireEvent.click(screen.getByRole("button", { name: /Exportar mis datos/ }));
    };
    const archivo = { format: "calify-fit-account-export-v1", exportedAt: "2026-12-06T12:00:00.000Z", server: {}, device: {} };

    it("al exportar confirma en pantalla qué archivo se descargó", async () => {
      app.exportAccount.mockResolvedValueOnce(archivo);
      render(createElement(Goals));
      // La región viva ya está montada y vacía ANTES del clic (si se monta junto con el aviso, no se anuncia).
      const vaciasAntes = screen.getAllByRole("status").filter((r) => (r.textContent ?? "") === "");
      expect(vaciasAntes.length).toBeGreaterThan(0);
      exportar();
      const aviso = await screen.findByText(/^Descargamos calify-fit-exportacion-\d{4}-\d{2}-\d{2}\.json\. Queda legible: guárdalo en un lugar seguro\.$/);
      expect(vaciasAntes).toContain(aviso.closest('[role="status"]'));
      // La descarga ocurrió de verdad: se creó el blob, se pulsó el enlace con ese nombre y se liberó la URL.
      expect(URL.createObjectURL).toHaveBeenCalledOnce();
      const clic = vi.mocked(HTMLAnchorElement.prototype.click);
      expect(clic).toHaveBeenCalledOnce();
      const enlace = clic.mock.contexts[0] as HTMLAnchorElement;
      expect(enlace.download).toBe(aviso.textContent?.match(/calify-fit-exportacion-\d{4}-\d{2}-\d{2}\.json/)?.[0]);
      expect(enlace.href).toBe("blob:prueba");
      expect(URL.revokeObjectURL).toHaveBeenCalledWith("blob:prueba");
    });

    it("si la exportación falla no queda ningún aviso de descarga", async () => {
      app.exportAccount.mockRejectedValueOnce(new Error("Demasiadas solicitudes. Reintenta en 60 s."));
      render(createElement(Goals));
      exportar();
      expect(await screen.findByText("Demasiadas solicitudes. Reintenta en 60 s.")).toBeTruthy();
      expect(screen.queryByText(/^Descargamos /)).toBeNull();
    });

    it("al empezar otra exportación el aviso anterior desaparece", async () => {
      app.exportAccount.mockResolvedValueOnce(archivo);
      let soltar: (v: unknown) => void = () => undefined;
      app.exportAccount.mockImplementationOnce(() => new Promise((r) => { soltar = r; }));
      render(createElement(Goals));
      exportar();
      await screen.findByText(/^Descargamos /);
      fireEvent.click(screen.getByRole("button", { name: /Exportar mis datos/ }));
      expect(screen.queryByText(/^Descargamos /)).toBeNull();
      soltar(archivo);
      await screen.findByText(/^Descargamos /);
    });
  });
```

(Agregar `beforeEach` al import de `vitest` si falta. Si el checkbox ya queda marcado entre pruebas por el estado del módulo, el constructor ajusta solo el paso `exportar`, sin cambiar lo que se afirma.)

**Código, `src/components/views/Goals.tsx`:** estado `exportOk`; `exportAccountFile` lo limpia al empezar y, tras `download(nombre, …)`, lo fija en `Descargamos ${nombre}. Queda legible: guárdalo en un lugar seguro.` (el mismo `nombre` que se pasa a `download`). Se muestra en un `<p role="status" className="micro muted">` **siempre montado** dentro del bloque «Tus datos y tu cuenta», después del `exportError`, que solo cambia su contenido (vacío si no hay aviso), para que los lectores de pantalla lo anuncien (WCAG 4.1.3). Estilo denso del archivo.

### 4b. Respaldo cuando el 429 llega sin `Retry-After` legible

Diagnóstico 5: en producción la cabecera se expone; el respaldo cubre un proxy o un origen que la oculte.

**Prueba de aceptación** en `tests/account.test.ts` (dentro de `describe("fachada de cuenta", …)`), literal:

```ts
  it.each(["export", "delete"] as const)(
    "un 429 sin Retry-After legible igual dice qué hacer (%s)",
    async (cual) => {
      const r429 = () =>
        json({ success: false, data: null, message: "Demasiadas solicitudes.", code: "too_many_requests" }, 429);
      const accion =
        cual === "export"
          ? exportAccountData(vi.fn(async () => r429()), async () => ({}) as never, undefined, { binding: MISMA_CUENTA })
          : deleteAccount({
              mode: "live", binding: MISMA_CUENTA, send: vi.fn(async () => r429()), password: "cuenta-de-prueba",
              eraseLocal: vi.fn(async () => undefined), eraseMock: vi.fn(async () => undefined), forgetSession: vi.fn(),
              storage: memoryStorage(),
            });
      await expect(accion).rejects.toThrow("Demasiadas solicitudes. Espera un momento y vuelve a probar.");
    },
  );
```

Las pruebas existentes con `Retry-After` (p. ej. «un límite de intentos dice cuándo reintentar…», «conserva Retry-After…») siguen exigiendo « Reintenta en N s.» sin cambios.

**Código, `src/services/account.ts`, `retryHint` (`:299-304`):** si `status === 429` y no hay segundos válidos, devuelve ` Espera un momento y vuelve a probar.` (la misma redacción de `src/services/api.ts:70`, «Espera un momento y vuelve a probar.»); con segundos válidos, como hoy.

**Corrección del informe de capturas:** no aplica al constructor (el README de capturas lo corrige el arquitecto).

**Rojo** (antes del código; deben fallar al menos «confirma en pantalla» y «sin Retry-After legible»):
```
~/bin/carga-segura p10-4-rojo -- npx vitest run tests/account-ui.test.tsx tests/account.test.ts -t "confirma en pantalla|aviso anterior|sin Retry-After legible"
```

**Verificación:**
```
~/bin/carga-segura p10-4 -- npx vitest run
~/bin/carga-segura p10-4-tsc -- npx tsc --noEmit
~/bin/carga-segura p10-4-lint-rama -- env LINT_BASE=37d0592 npm run lint
~/bin/carga-segura p10-4-lint -- npm run lint:cuenta
~/bin/carga-segura p10-4-eslint -- npx eslint src/components/views/Goals.tsx tests/account-ui.test.tsx
```

**Commit:** `fix(cuenta): exportar confirma la descarga y el límite de intentos dice cuándo reintentar` -- `src/components/views/Goals.tsx src/services/account.ts tests/account-ui.test.tsx tests/account.test.ts`. `dist/` no se commitea.

## Tarea 5: un borrado hecho en otro dispositivo limpia este en su próxima conexión (decisión de César, 9-dic)

**Por qué.** César decidió que los otros dispositivos de la cuenta se limpien al sincronizar. La API (`account-deleted-410`, Tarea 2) pone lápida a **todas** las sesiones activas de la cuenta al borrarla: este dispositivo, con su propia sesión, recibe 410 `account_deleted` en `GET /api/v1/account/deletion-status`. Sin marca local (aquí nadie pidió el borrado), el 401 con que la API rechaza la sincronización dispara `onSessionExpired` (`src/services/api.ts:155-163`; también el 401 de `POST /gateway/session`, que pasa por `call`, `:264`/`:277`); ese es el momento de preguntar. Un 401 sigue sin limpiar nada: limpia solo el 410/404 `account_deleted` de la ruta de estado.

**Pruebas de aceptación.**

En `tests/account.test.ts`, dentro de `describe("fachada de cuenta", …)`, literal (agregar `comprobarBorradoDesdeOtroDispositivo` y `debeComprobarBorradoAlIniciar` al import de `../src/services/account`):

```ts
  it.each([
    ["410 account_deleted", () => BORRADA(410), "borrada", 1],
    ["404 account_deleted", () => BORRADA(404), "borrada", 1],
    ["401", () => json({ success: false, data: null, message: "No autenticado.", code: "unauthenticated" }, 401), "sigue", 0],
    ["200", () => json({ success: true, data: null }), "sigue", 0],
    ["503", () => json({ success: false, code: "unavailable", message: "x" }, 503), "sigue", 0],
  ])("sin marca local, GET /account/deletion-status con %s", async (_n, respuesta, resultado, borrados) => {
    const storage = memoryStorage();
    const eraseLocal = vi.fn(async () => undefined);
    const send = vi.fn(async () => respuesta());

    expect(await comprobarBorradoDesdeOtroDispositivo({ send, eraseLocal, forgetSession: vi.fn(), storage })).toBe(resultado);
    expect(send).toHaveBeenCalledWith("/api/v1/account/deletion-status", expect.objectContaining({ method: "GET" }));
    expect(eraseLocal).toHaveBeenCalledTimes(borrados);
  });

  it("si la petición falla por red, sigue y no borra nada", async () => {
    const eraseLocal = vi.fn(async () => undefined);
    const send = vi.fn(async () => { throw new TypeError("Failed to fetch"); });

    expect(await comprobarBorradoDesdeOtroDispositivo({ send, eraseLocal, forgetSession: vi.fn(), storage: memoryStorage() })).toBe("sigue");
    expect(eraseLocal).not.toHaveBeenCalled();
  });

  it.each([
    [{ mode: "live", haySesion: false, cuentaVinculada: "1" }, true],
    [{ mode: "live", haySesion: true, cuentaVinculada: "1" }, false],
    [{ mode: "live", haySesion: false, cuentaVinculada: null }, false],
    [{ mode: "mock", haySesion: false, cuentaVinculada: "1" }, false],
  ] as const)("al abrir la app, comprueba el borrado solo en live, sin sesión y con datos de una cuenta: %o", (estado, esperado) => {
    expect(debeComprobarBorradoAlIniciar(estado)).toBe(esperado);
  });
```

En `tests/vault-desbloqueo-sincroniza.test.ts`, junto a las pruebas de la Tarea 1 que montan `AppProvider` (mismo arnés), literal:

```ts
  it('dispositivo B con su sesión, A borra la cuenta, B sincroniza, recibe 410 y limpia', async () => {
    const pass = passphrase();
    const a = device();
    await createSpace(a, pass);
    await a.sync.syncOnce();

    const storage = new MemoryStorage();
    storage.setItem('calify:v1:settings', JSON.stringify({ mode: 'live', apiUrl: 'http://localhost', audioEnabled: true }));
    const dom = fakeDom(storage);
    vi.stubGlobal('window', dom.window);
    vi.stubGlobal('document', dom.document);
    vi.stubGlobal('location', dom.window.location);
    vi.stubGlobal('localStorage', storage);
    vi.stubGlobal('IS_REACT_ACT_ENVIRONMENT', true);
    const header = server.header();
    if (!header) throw new Error('sin encabezado');
    await healthStore.adoptHeader(headerFromWire(header));

    await act(async () => {
      root = createRoot(dom.container);
      root.render(React.createElement(AppProvider, null, React.createElement(Probe)));
      await Promise.resolve();
    });
    if (!app) throw new Error('sin contexto');
    await act(async () => app?.signIn('persona@prueba.test', 'cuenta-segura-123'));
    await act(async () => app?.unlock(pass));
    expect(app?.initialized).toBe(true);

    // A (otro dispositivo) borra la cuenta: la API pone lápida también a la sesión de B y la cierra.
    server.answerDeletedAccountWith(410);
    server.markAccountDeleted();
    const mark = server.log.length;

    await act(async () => {
      await app?.syncNow().catch(() => undefined);
      await new Promise(resolve => setTimeout(resolve, 0));
    });

    const pedidos = server.log.slice(mark).map(row => `${row.method} ${row.path} ${row.status}`);
    expect(pedidos).toContain('GET /api/v1/account/deletion-status 410');
    expect(app?.session).toBeNull();
    expect(app?.initialized).toBe(false);
    expect(app?.sessionNotice).toBe('Tu cuenta se eliminó desde otro dispositivo: borramos sus datos de este.');
    expect(storage.getItem(DELETION_UNCONFIRMED_KEY)).toBeNull();
  });

  it('B con su sesión: un 401 sin lápida (la sesión venció, la cuenta sigue) no limpia nada', async () => {
    const pass = passphrase();
    const a = device();
    await createSpace(a, pass);
    await a.sync.syncOnce();

    const storage = new MemoryStorage();
    storage.setItem('calify:v1:settings', JSON.stringify({ mode: 'live', apiUrl: 'http://localhost', audioEnabled: true }));
    const dom = fakeDom(storage);
    vi.stubGlobal('window', dom.window);
    vi.stubGlobal('document', dom.document);
    vi.stubGlobal('location', dom.window.location);
    vi.stubGlobal('localStorage', storage);
    vi.stubGlobal('IS_REACT_ACT_ENVIRONMENT', true);
    const header = server.header();
    if (!header) throw new Error('sin encabezado');
    await healthStore.adoptHeader(headerFromWire(header));

    await act(async () => {
      root = createRoot(dom.container);
      root.render(React.createElement(AppProvider, null, React.createElement(Probe)));
      await Promise.resolve();
    });
    if (!app) throw new Error('sin contexto');
    await act(async () => app?.signIn('persona@prueba.test', 'cuenta-segura-123'));
    await act(async () => app?.unlock(pass));

    server.rotateSession();
    await act(async () => {
      await app?.syncNow().catch(() => undefined);
      await new Promise(resolve => setTimeout(resolve, 0));
    });

    expect(server.log.some(row => row.path === '/api/v1/account/deletion-status' && row.status === 410)).toBe(false);
    expect(app?.initialized).toBe(true);
    expect(app?.sessionNotice).toBe('Tu sesión se cerró. Vuelve a iniciar sesión.');
  });
```

Si `server.rotateSession()` no deja la sesión anterior sin servicio (401 en la sincronización), el constructor agrega al falso `expireSession()` (`flags.signedIn = false`, sin tocar `accountDeleted`) y la usa en su lugar; no cambia ninguna aserción.

**Código:**
- `src/services/account.ts`:
  - `export async function comprobarBorradoDesdeOtroDispositivo(options: { send: SignedSend; eraseLocal: () => Promise<void>; forgetSession: () => void; storage?: MarkStorage | null }): Promise<"borrada" | "sigue">`: `GET /api/v1/account/deletion-status`; `esCuentaBorrada` → `confirmarYLimpiar` (escribe la marca confirmada antes de borrar, así una limpieza a medias se retoma con `resumePendingDeletion`) y `"borrada"`; cualquier otra respuesta o excepción de red → `"sigue"`, sin tocar marcas. `AccountCleanupError` se propaga.
  - `export function debeComprobarBorradoAlIniciar(estado: { mode: "live" | "mock"; haySesion: boolean; cuentaVinculada: string | null }): boolean` = `mode === "live" && !haySesion && cuentaVinculada !== null`.
- `src/context/AppContext.tsx`:
  - Una función local `comprobarOtroDispositivo` con un `useRef` de «en curso» (nunca dos a la vez): llama a `comprobarBorradoDesdeOtroDispositivo({ send: api.send, eraseLocal: eraseLocalAccount, forgetSession: () => api.forgetSession() })`; `"borrada"` → `resetAfterDeletion()` y luego `setSessionNotice('Tu cuenta se eliminó desde otro dispositivo: borramos sus datos de este.')`; `AccountCleanupError` → `resetAfterDeletion()` y `setSessionNotice('Tu cuenta se eliminó desde otro dispositivo, pero no pudimos terminar de limpiar este. Vuelve a abrir Calify para reintentar.')`; `"sigue"` → nada.
  - En el oyente de `onSessionExpired` (`:282-285`), en live: después de lo que hace hoy (y del aviso de la Tarea 1), si `!deletionUnconfirmed()` (con marca manda el flujo de la Tarea 1), `void comprobarOtroDispositivo()`. El aviso de hoy queda puesto hasta que la comprobación diga `"borrada"`.
  - Al abrir la app (efecto que ya lee `healthStore.boundAccountId()`, `:271`): si `debeComprobarBorradoAlIniciar({ mode: settingsRef.current.mode, haySesion: sessionRef.current !== null, cuentaVinculada: vinculado })` y `!deletionUnconfirmed()`, `void comprobarOtroDispositivo()`, una vez por carga.
- `src/services/api.ts`: nada nuevo (la ruta ya está en `UNSIGNED_ROUTES` y `SESSION_EXEMPT_ROUTES`, Tarea 1).
- **Texto obligatorio** (reemplaza el de «Límite conocido» de arriba; lo aprueba César antes del despliegue): en la pantalla de borrado, «Los demás dispositivos donde tengas la sesión abierta borran sus datos de Calify la próxima vez que se conecten. Si en alguno la sesión ya se había cerrado, bórralos desde ese dispositivo.» La misma idea va en la política de privacidad.

**Rojo:**
```
~/bin/carga-segura p10-5-rojo -- npx vitest run tests/account.test.ts tests/vault-desbloqueo-sincroniza.test.ts -t "sin marca local|al abrir la app|dispositivo B"
```

**Verificación:**
```
~/bin/carga-segura p10-5 -- npx vitest run
~/bin/carga-segura p10-5-tsc -- npx tsc --noEmit
~/bin/carga-segura p10-5-lint-rama -- env LINT_BASE=37d0592 npm run lint
~/bin/carga-segura p10-5-lint -- npm run lint:cuenta
```

**Commit:** `feat(cuenta): un borrado hecho en otro dispositivo limpia este en su próxima conexión` -- `src/services/account.ts src/context/AppContext.tsx tests/account.test.ts tests/vault-desbloqueo-sincroniza.test.ts`

## Verificación final (la registra el arquitecto)

```
~/bin/carga-segura p10-final -- npx vitest run
~/bin/carga-segura p10-build -- npm run build
~/bin/carga-segura p10-e2e -- npx playwright test
~/bin/carga-segura p10-tsc -- npx tsc --noEmit
~/bin/carga-segura p10-lint -- npm run lint:cuenta
~/bin/carga-segura p10-lint-rama -- env LINT_BASE=37d0592 npm run lint
~/bin/carga-segura p10-rtf -- red-team-fuzzer --base 37d0592 .
~/bin/carga-segura p10-upd -- universal-pattern-detector --with-semgrep .
```

La CI de GitHub (`.github/workflows/ci.yml:21-24`) corre solo `npm ci`, `npm run check`, `npm test` y `npm run build`: **no corre Playwright**. Las E2E locales de la Tarea 2 y de esta verificación final son la única evidencia de E2E; el informe de cierre se lo avisa a César.

## Fuera de alcance

- Dispositivos cuya cookie de sesión ya venció: no se les puede avisar (límite declarado, Tarea 5); una llave de dispositivo persistente sería otro plan, si César lo pide.

- Con el panel ya en el día de hoy, `registrarSobreHoy` no relee el almacén (prueba «con el panel ya de hoy no lee el almacén»): es el comportamiento actual de `setSteps`/`addSteps`/`recordWalk`, que no se cambia aquí. Este plan solo corrige el **cambio de día**; si la actividad de hoy de otro dispositivo llega por la sincronización mientras el panel ya está en hoy, la fusión es del ciclo de sincronización y de la regla de la spec de Health Connect (plan `hc-android`), no de este arreglo.

- La API (`calify-fit-api`): el `DELETE /api/v1/me` y su throttle no cambian en este plan.
- La IA de calorías por foto (spec de dev-24) y cualquier cambio en la foto de comida.
- Reescribir el estilo denso de `AppContext.tsx` o `Goals.tsx`.
- `calify-fit-api`: ya expone `Retry-After` por CORS (`config/cors.php:43`).
- El 410 `account_deleted` en `calify-fit-api` (otro plan, en la API): hoy la API revoca la sesión al borrar y responde 401; hasta que exista, una respuesta perdida deja los datos en el dispositivo con el aviso, nunca los borra sin confirmación.

PLAN_LISTO
