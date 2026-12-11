# Integración de `feature/minimax-cuenta-derechos` en `feature/claude-integracion-20261121`

Rama: `integra/cuenta-derechos-20261121` (worktree `/tmp/ai-worktrees/calify-fit-integra-cuenta-derechos`).
Plan sellado: `.superpowers/minimax/integra-cuenta-derechos/plan.md`.

## Qué se hizo

### Tarea 1 — conclusión de la fusión

`git merge --no-ff feature/minimax-cuenta-derechos` dejó 6 archivos en conflicto; se resolvieron según el
Diagnóstico del plan, sin dejar ningún marcador:

| Archivo | Resolución |
|---|---|
| `src/context/AppContext.tsx` | Unión de ambos lados: imports (`drafts`, `account`, `VAULT_DB_NAME`, `AccountBindingConflictError`), `bindAccount(accountId?)`, `loginAfterRegister`, `prepare` de la rama con `useEspacioSeguro` de 5 argumentos, `saveSettings` con la firma de HEAD (`string\|null`), `signIn`/`signUp` con `assertNoPendingDeletion()` y `setSessionNotice(null)`, `signUp` con el contrato de HEAD (registro → login) atando la bóveda con `bindAccount(response.data.user.id)`, `changeAccountPassword` re-atando con `bindAccount(session.user.id)`, `eraseDemo` con `clearDrafts()`, `resetAfterDeletion` con `clearDrafts()` y `setSessionNotice(null)`, y el `value` del Provider con la unión de campos. |
| `src/components/views/Goals.tsx` | `AccountPasswordForm` (HEAD) + `AccountDeleteDialog` (rama); `useApp()` con la unión de campos y estados; `updateEndpoint` de HEAD (rechazo en el formulario) y `exportAccountFile`/`confirmDeleteAccount` de la rama. |
| `src/services/api.ts` | `changeAccountPassword` (HEAD) y `forgetSession` (rama) como métodos separados; `ACCOUNT_ROUTES` sin cambios. |
| `src/styles/global.css` | Unión de las reglas de ambos lados, sin selectores duplicados. |
| `tests/support/fakeVaultServer.ts` | `FakeThrottlePath`/`FakeThrottle` (HEAD) + `RequestBarrier` (rama); `accountPassword` con la semántica de HEAD (`string\|null`; `null` = la fija el primer `register` o `login`; login 422 si no coincide) y `user.id = ACCOUNT_ID`; rutas de HEAD (`PUT /api/v1/me/password`) y de la rama (`GET /api/v1/me/export`, `DELETE /api/v1/me`, que compara con la contraseña vigente); `handle` síncrono y `handleAsync` con la barrera; el log guarda `body: null` solo para `/api/v1/me`. |
| `verificar.sh` | Versión de HEAD sin cambios (artefacto por tarea). |

Commit de fusión: `a8c4e9b`, con los dos padres esperados (`157c62c` y `094ea9c`). Sin `rebase`, `reset`,
`--amend` ni `push`.

Adaptación posterior al merge (commit `3a01f2f`): `tests/account.test.ts` fijaba la contraseña de la cuenta
`"cuenta-de-prueba"` esperando que el servidor simulado la trajera de fábrica. Con el contrato nuevo la
contraseña la fija el primer registro o inicio de sesión, así que la prueba ahora la fija explícitamente
en el servidor (`server.accountPassword = "cuenta-de-prueba"`). No se quitó ninguna aserción.

### Tarea 2 — prueba de convivencia

`tests/integracion-cuenta-derechos.test.ts` con el contenido exacto del plan (5 casos). Para probar que no es
un test vacío se revirtió temporalmente la semántica fusionada del login (la rama sobrescribía siempre la
contraseña): el test «el login con otra contraseña sigue respondiendo 422 después del registro» falló, y se
restauró la implementación. La verificación en rojo quedó registrada en `verificacion.txt` (tarea 2, `rojo=1`).

## Verificaciones

Todo registrado con `verificar.sh` en `.superpowers/minimax/integra-cuenta-derechos/verificacion.txt`:

- Tarea 1: sin marcadores de conflicto (código 0), padres del merge correctos, `verificar.sh` idéntico a
  `157c62c`, `npm run check` con 0 errores.
- Tarea 2: `npx vitest run tests/integracion-cuenta-derechos.test.ts` → 5 passed;
  `bindAccount(response.data.user.id)` en 2 líneas (signIn y signUp); `clearDrafts()` en 2 líneas
  (eraseDemo y resetAfterDeletion); ningún `skip`/`only`/`fixme` nuevo.
- Final: `npx vitest run` → 61 archivos, 530 tests, 0 fallos; `npm run check` → 0 errores; `npm run build` →
  código 0; `npm run lint` → código 0; `E2E_PORT=4631 npx playwright test --project=chromium` → **89 passed
  (8,3 m), 0 fallos**; `red-team-fuzzer .` → exit 0 (0 ALTO, 1 MEDIO: falso positivo sobre una contraseña de
  prueba citada en el `plan.md` de otro slug); `universal-pattern-detector --with-semgrep .` → exit 0
  (0 ALTO, 0 MEDIO, 14 BAJO: todos «clase extensa»/«lista larga de parámetros» en archivos que ya venían de
  ambas ramas).

## Incidencia del E2E (entorno, no del código)

La primera corrida completa del E2E dejó 88 de 89: falló `e2e/boveda.e2e.ts:106` («si se cierra la app sin
confirmar la frase…») con la página atrapada en «Cifrando…» y el test agotando los 90 s. La captura de error
muestra ese botón, es decir, la derivación Argon2id no terminó a tiempo. El archivo `e2e/boveda.e2e.ts` no
cambió en esta fusión (`git diff 157c62c HEAD -- e2e/boveda.e2e.ts` sale vacío) y el archivo aislado pasa en
4,8 s (13/13 en verde). La causa es la carga del host: el `loadavg` llegó a 44/137/173 mientras otra sesión de
E2E corría en paralelo. La segunda corrida la cortó el propio arnés (exit 144, bloque cerrado en el log con ese
código real). La tercera, con el host más tranquilo, terminó **89 passed (8,3 m)**: la misma suite tardó 15,7 m
con la máquina saturada y 8,3 m sin competencia, lo que confirma el diagnóstico de carga y no un defecto del
código fusionado.

## Fuera de alcance respetado

No se tocaron `package.json`/`package-lock.json` a mano (se aceptaron los cambios del merge), ni
`playwright.config.ts`, `astro.config.*`, los workflows, `docs/` ni los `.superpowers/` de otros slugs. No
hubo `push`, `rebase`, `reset` ni reescritura de historia.
