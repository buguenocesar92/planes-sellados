**Revisión de la ronda 3: contrato-cuenta-pwa**

Leí el código actual de las piezas del plan: `api.ts`, `AppContext.tsx`, `AuthGate.tsx`, `AccountPasswordForm.tsx`, `Goals.tsx`, `apiConfig.ts`, `accountPasswordPolicy.ts`, `fakeVaultServer.ts`, las tres pruebas de aceptación, `e2e/support/sync.ts` y `FUNCIONALIDADES.md`.

**Lo que está bien:**
- Las tres pruebas de aceptación (`tests/api-contrato-cuenta.test.ts`, `tests/authgate-demo.test.ts` y `e2e/cuenta-contrato.e2e.ts`) son las del plan palabra por palabra. Además se sumaron los dos casos que pidió la Enmienda 1.
- Los tres ítems de la revisión 1 siguen corregidos: `isGatewayUnauthorized` mira solo el campo `error`, la documentación dice «401 de la API» y `mock.ts` volvió a su versión original.
- El cliente cumple el contrato en lo que el plan pide:
  - Un solo reintento ante `403 gateway_session_mismatch`.
  - Un `401` de la API avisa que la sesión caducó y borra el token; un `401` del gateway no hace ninguna de las dos cosas.
  - `ApiError.fields` lleva el error de cada campo.
  - El registro llama a `register` y después a `login`, con mensaje neutro si ese login da 422.
  - El acceso de demostración no aparece en builds con API real.
- El patrón literal que cuenta `account-cableado` aparece exactamente 2 veces.
- No encontré problemas de seguridad (inyección, IDOR, SSRF ni secretos). El aviso MEDIO de red-team apunta a `plan.md`: es el valor de prueba de una contraseña en el plan, no un secreto.
- Según `verificacion.txt`, la última ronda quedó en verde: Vitest con 55 archivos y 453 tests, `check` y `build` sin errores, y Playwright con 78 de 78. El único fallo fue un timeout en `funciones.e2e.ts`, que pasó al repetir la corrida.

**Problemas:**

1. **`src/services/api.ts:292-301`: el mensaje de 429 de las rutas de cuenta depende de que el cuerpo sea JSON.**
   - El 429 se revisa después de `response.json()`. Si una ruta de cuenta recibe un 429 con cuerpo vacío o HTML (por ejemplo, desde nginx o un proxy), el `catch` lanza «La API devolvió una respuesta inválida.» en vez del mensaje con `Retry-After`. El plan (línea 58) exige ese mensaje para cualquier 429 en esas tres rutas.
   - Corrección: en `request()`, justo después del bloque de 401/419 y antes de leer el JSON, añadir:
     ```ts
     if (response.status === 429 && ACCOUNT_ROUTES.has(`${init.method} ${pathOnly(path)}`)) {
       let code: string | null = null;
       try { code = failureCode(await response.clone().json()); } catch { /* cuerpo no JSON: el mensaje no depende de él */ }
       throw new ApiError(tooManyAttemptsMessage(response.headers.get('Retry-After')), 429, code);
     }
     ```
     Después, borrar el bloque actual de las líneas 298-301.
   - Añadir en `tests/api-contrato-cuenta.test.ts`, dentro de «429 en las rutas de cuenta», un caso que use `vi.stubGlobal('fetch', …)` para que `/api/v1/auth/login` responda `new Response('Too Many Requests', { status: 429, headers: { 'retry-after': '7', 'content-type': 'text/plain' } })`. El caso debe esperar `rejects.toThrow('Demasiados intentos. Espera 7 segundos y vuelve a probar.')`.

2. **`e2e/support/sync.ts:60-65`: `syncNow` ahora ignora en silencio cualquier fallo, y lo usan todas las pruebas E2E.**
   - `isVisible()` no espera; consulta el estado una sola vez. Además, los dos `.catch(() => undefined)` tapan cualquier error. Si el botón «Sincronizar ahora» falta, no está habilitado o aún no se pintó, el paso «pasa» sin hacer clic. Las pruebas que lo usan quedan dependiendo del ciclo de sincronización en segundo plano: eso las vuelve inestables o las hace pasar sin probar nada. Esto cambia lo que afirman las demás pruebas, y el plan (línea 431) solo permitía ajustar el soporte sin cambiar lo que una prueba afirma.
   - Corrección: tolerar el fallo solo si la puerta de acceso está a la vista.
     ```ts
     export async function syncNow(page: Page): Promise<void> {
       const gate = page.getByRole('heading', { name: 'Bienvenido de nuevo.' });
       try {
         await goTo(page, 'Mis metas');
         await page.getByRole('button', { name: 'Sincronizar ahora' }).click({ timeout: 5_000 });
       } catch (error) {
         if (await gate.isVisible()) return; // el 401 ya devolvió a la puerta de acceso
         throw error;
       }
     }
     ```

3. **`verificacion.txt` (bloques posteriores a la línea 1013): faltan los escáneres sobre el último código.**
   - `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` se corrieron por última vez antes del commit `211c872`, que cambió `src/services/api.ts`.
   - Corrección: tras arreglar los puntos 1 y 2, volver a correr con `verificar.sh contrato-cuenta-pwa final` lo siguiente: `npx vitest run`, `npm run check`, `npm run build`, `npx playwright test --project=chromium`, `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`. Todos deben terminar con `exit=0`.

**Riesgo fuera de alcance (no bloquea):** `Retry-After` no está entre las cabeceras que el navegador deja leer en una respuesta de otro origen. Si `calify-fit-api` no la lista en `Access-Control-Expose-Headers`, en producción la PWA siempre mostrará «Espera un momento». Hay que comprobarlo en la API, no en este repo.

VEREDICTO: CAMBIOS
