Sigo esperando al agente de búsqueda (pruebas existentes de borrado, 429, `Goals.tsx` y scripts de lint). Retomo al recibir su resultado.

# Crítica del plan `pr10-copilot-cambios`

Contrasté el plan con `src/services/account.ts`, `src/services/api.ts`, `src/context/AppContext.tsx`, `src/services/vault/syncRuntime.ts`, `src/lib/day.ts`, `tests/support/fakeVaultServer.ts`, `tests/vault-desbloqueo-sincroniza.test.ts`, `tests/rollover-panel.test.ts`, `Goals.tsx` y `package.json`. Lo que sí está bien: las rutas y APIs que usa existen, `failAccountDelete` ya acepta un 401 (`fakeVaultServer.ts:619`) y `server.gatewayLog` está expuesto (`:538`). Con Vitest 5, `restoreAllMocks` no borra los `vi.fn` del `app` falso de `tests/account-ui.test.tsx`. Ninguna prueba existente exige el texto exacto de un 429 sin `Retry-After` en exportar o borrar. La prueba de `tests/account.test.ts:658-662` que depende del `body: null` es justamente la que la Tarea 2 reemplaza.

## Objeciones

1. **La marca se borra después de un intento sin confirmar (contradice la Decisión 1).** La Tarea 1 dice «Cualquier otra excepción: limpiar la marca y relanzar en el acto». Puede pasar que el primer intento lance `network` (el `DELETE` pudo borrar la cuenta) y el segundo lance otra excepción: `gateway_session_reset` o `invalid_gateway_session` (`api.ts:194-195`), o `assertSecureUrl` (`:172`). En ese caso se borra la marca de una cuenta que quizás ya no existe. Lo mismo ocurre con `habiaMarca` cuando la primera excepción no es de red.
   - **Corrección:** «Cualquier otra excepción: si `habiaMarca || huboRedSinConfirmar`, la marca se conserva y se lanza `AccountRequestError(<mensaje network_unconfirmed>, 0, "network_unconfirmed")`. Si no, se limpia la marca y se relanza el error original.»
   - **Prueba que agregar:** primer intento `sinRed()`, segundo intento `throw new ApiError("x", 0, "gateway_session_reset")`. Debe rechazar con `code: "network_unconfirmed"`, dejar `deletionPending(storage) === true` y no llamar a `eraseLocal`. Repetir con una marca previa y el error `gateway_session_reset` en el primer intento.

2. **El aviso de sesión dice algo falso en el caso común.** `markDeletionPending` se ejecuta antes del `DELETE` (`account.ts:357`). Si una sesión simplemente vencida responde 401 al primer intento, `ApiClient.call` dispara `emitSessionExpired` antes de que `deleteAccount` vea la respuesta (`api.ts:277` → `:161`). En ese momento la marca sigue puesta, así que `onSessionExpired` muestra «Cierra y vuelve a abrir la app para terminar de limpiar este dispositivo». Después `deleteAccount` borra la marca (no hubo intento previo) y no hay nada que limpiar: la persona recibe una instrucción equivocada. `resetAfterDeletion` (`AppContext.tsx:376`) solo corrige el aviso cuando el borrado sale bien.
   - **Corrección:** en el `catch` de `deleteAccount` de `AppContext.tsx:383-386`, si el error no es `AccountCleanupError` y `!deletionPending()`, ejecutar `setSessionNotice(n=>n===null?null:avisoDeSesionCerrada(false))`.
   - **Prueba que agregar:** una prueba de comportamiento con `AppProvider` (el arnés de `vault-desbloqueo-sincroniza.test.ts`) con `server.failAccountDelete(401,"Unauthenticated.","unauthenticated")` y sin marca previa. Debe afirmar que `sessionNotice === "Tu sesión se cerró. Vuelve a iniciar sesión."`. La prueba actual que busca el texto `setSessionNotice(avisoDeSesionCerrada(deletionPending()))` en el código fuente no detecta este error.

3. **No queda definido qué cuenta como «403 de la API».** `send` convierte en respuesta con `success:false` todo fallo HTTP al pedir el CSRF o la clave del gateway (`api.ts:326-327`), y `call` puede devolver un 403 `gateway_session_mismatch` después de su único reintento (`:273-276`). Ninguno de los dos demuestra que la cuenta siga viva, pero con el plan actual los dos borrarían la marca.
   - **Corrección:** «Con intento previo sin confirmar, un 403 o 422 limpia la marca solo si el JSON trae `success === false`, un `code` de tipo string y `code !== "gateway_session_mismatch"`. Cualquier otro 403 o 422 conserva la marca y se trata como `network_unconfirmed`.»
   - **Prueba que agregar:** un caso más en el `it.each` de «no se toma como cuenta borrada» con `json({ success: false, code: "gateway_session_mismatch", message: "x" }, 403)`.

4. **Tarea 3: es falso que «dos registros seguidos no se pisen».** El problema son dos llamadas en el mismo ciclo, por ejemplo `addSteps(100); recordWalk(5)`, o un vuelco del podómetro junto a un toque:
   - Las dos ejecutan `await panelDelDia` y vuelven a leer `panel()` dentro de `registrarSobreHoy`.
   - Ese segundo `panel()` de la llamada 2 se evalúa antes de `dashRef.current=r.panel` de la llamada 1, porque esa asignación espera al `await` externo de la función asíncrona.
   - Resultado: la segunda llamada parte del panel viejo y persiste sin el registro de la primera.

   Ninguna prueba del plan cubre llamadas concurrentes sobre el panel de hoy.
   - **Corrección:** `registrarSobreHoy` recibe un quinto parámetro `fijar:(panel:T)=>void` y lo llama de forma síncrona, inmediatamente después de calcular `{...base,...actividad}`, sin ningún `await` entre leer `panel()` y `fijar`. En `AppContext`, `fijar` es `p=>{dashRef.current=p;}`.
   - **Prueba que agregar** en `rollover-panel.test.ts`: `let actual={...ayer,date:'2026-12-06',steps:0,walkMinutes:0}; const fijar=(p)=>{actual=p}; await Promise.all([registrarSobreHoy(()=>actual,'2026-12-06',async()=>null,p=>sumaDePasos(p,100),fijar), registrarSobreHoy(()=>actual,'2026-12-06',async()=>null,p=>registroDeCaminata(p,5),fijar)]); expect(actual).toMatchObject({steps:100,walkMinutes:5});`.
   - Ajustar a la nueva firma las pruebas literales de la Tarea 3 y las cadenas que busca la prueba de código fuente.

5. **La Tarea 3 rompe una prueba existente que el plan no menciona.** `tests/pasos-cableado.test.ts:20-21` exige `/addSteps[^;]*setSteps\(/`. Con el nuevo `addSteps` (que usa `sumaDePasos` y no llama a `setSteps`), esa prueba falla, y la regla «No tocar ninguna prueba existente salvo las que este plan nombra» (línea 44) deja al constructor sin salida.
   - **Corrección:** nombrar ese ajuste. La línea 21 pasa a `expect(context).toMatch(/const addSteps=[^\n]*sumaDePasos\(/);` y `tests/pasos-cableado.test.ts` entra en el commit de la Tarea 3.

6. **`avanzarDia` no tiene obligación explícita de ir en una sola línea.** La prueba «AppContext registra pasos y caminatas…» lee `avanzarDia` solo hasta el primer salto de línea. El plan exige una sola línea únicamente para `setSteps`, `addSteps` y `recordWalk`.
   - **Corrección:** «`const avanzarDia=useCallback(...)` va completa en una sola línea, incluido el `try/catch`.»

7. **«Literal» choca con «agregar `esperar`».** Las pruebas de la Tarea 1 se declaran literales, pero después se ordena agregarles `esperar`. Para que el constructor no tenga que decidir, nombrar las pruebas exactas que llevan `esperar: async () => undefined`:
   - «si se pierde la respuesta del DELETE…»
   - «respuesta perdida y luego 401…»
   - «un error de red pasajero…»
   - «AppContext no reanuda el loop…» (dentro del `deleteAccount` del callback)

   Sin `esperar`, la primera y la cuarta tardan 3 s reales cada una.

8. **Riesgo de datos que César debe confirmar explícitamente.** `fetchApi` lanza `network` también cuando falla el `GET /api/v1/csrf` o la emisión de la clave del gateway (`api.ts:228` y `:243`, ambas pasan por `:217-218`). En esos casos el `DELETE` nunca salió. Ejemplo: una persona sin conexión toca «borrar», agota los 3 intentos y la marca se conserva. Al reabrir la app, `resumePendingDeletion` borra el dispositivo aunque la cuenta siga viva, y se pierde todo lo que no estaba sincronizado, incluso lo anterior al intento de borrado.
   - **Corrección mínima:** antes de `markDeletionPending`, si `globalThis.navigator?.onLine === false`, lanzar `AccountRequestError("Sin conexión: no se intentó eliminar la cuenta.", 0, "offline")` sin poner la marca, y agregar su prueba.
   - Además, el informe de cierre debe decir explícitamente que un fallo de red real conserva la marca y borra el dispositivo al reabrir.

9. **Las pruebas que leen el código fuente no prueban el comportamiento.** Cubren `onSessionExpired`, el cableado de `setSteps`/`addSteps`/`recordWalk` y `avanzarDia`, y pasarían con una implementación que tuviera la cadena correcta y la lógica equivocada (por ejemplo, la carrera del punto 4 o el aviso del punto 2). Se pueden conservar, pero solo como complemento.
   - **Corrección:** en `vault-desbloqueo-sincroniza.test.ts`, después de `unlock` (sin marca), llamar `app.addSteps(100)` y `app.recordWalk(5)` en el mismo `act` y esperar 50 ms. Afirmar `app.dashboard.steps === 100`, `app.dashboard.walkMinutes === 5`, y que `healthStore.get('activity:'+todayLocal(), null)` sea `{steps:100,walkMinutes:5}`.

CRITICA: OBJECIONES

La crítica ya está terminada y entregada en el mensaje anterior. El agente de búsqueda respondió antes de que se activara este aviso y su resultado ya está incorporado; cancelé el aviso de respaldo.

Las 9 objeciones siguen en pie. Las que más pesan:

1. **El borrado de la marca contradice la Decisión 1.** Si un primer intento falla por red y el siguiente lanza otra excepción (por ejemplo `gateway_session_reset`), el plan borra la marca. Esa cuenta pudo haberse borrado igual en el servidor.
2. **El aviso de sesión dice algo falso.** Cuando el primer `DELETE` recibe un 401 por sesión vencida, la persona ve «Cierra y vuelve a abrir la app para terminar de limpiar este dispositivo», aunque no hay nada que limpiar.
3. **La Tarea 3 sigue perdiendo registros.** Si dos registros llegan en el mismo ciclo (por ejemplo `addSteps` y `recordWalk`), el segundo pisa al primero. El plan afirma que esto no ocurre, y ninguna prueba lo cubre.
4. **La Tarea 3 rompe una prueba que el plan no nombra:** `tests/pasos-cableado.test.ts:20-21`. Como el plan prohíbe tocar pruebas no nombradas, el constructor queda sin salida.
5. **Riesgo de datos que César debe confirmar.** Un fallo de red ocurrido antes de que salga el `DELETE` igual conserva la marca. Al reabrir la app se borra el dispositivo aunque la cuenta siga viva, y se pierde lo que no estaba sincronizado.

CRITICA: OBJECIONES
