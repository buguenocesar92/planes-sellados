No encontré nada que bloquee: el cambio cumple los criterios de aceptación del plan. Revisé el código y los tests de esta tarea, no las 200 rutas que trae el diff desde la base: esas vienen de planes anteriores de la misma rama, que ya se revisaron. La revisión 6 no dejó ítems pendientes.

**Tarea 1 — cliente de la API y servidor simulado**
- **Registro:** `register` devuelve `data:null` en los dos modos y ya no abre sesión. El 429 de login, registro y cambio de contraseña da el mensaje con `Retry-After` sin leer el cuerpo y sin reintentar (`src/services/api.ts:294-298`).
- **Errores por campo:** `ApiError.fields` toma solo el primer mensaje de cada campo y descarta lo que no tenga esa forma (`api.ts:47-57`).
- **`403 gateway_session_mismatch`:** pide una clave nueva y reintenta una sola vez (`api.ts:268-271`).
- **Sesión caducada:** solo la avisan el 401 de la API y el 401 al pedir la clave del gateway. El 401 del gateway no avisa ni borra el token (`api.ts:151-158`), como pide la enmienda 1, y tiene su test (`tests/api-contrato-cuenta.test.ts:164-197`).
- **Política de contraseña y demo:** `accountPasswordPolicy.ts` y `demoAccessAllowed` coinciden literalmente con el plan. El servidor simulado implementa `register`, `throttle`, `accountPassword` y `PUT /me/password` como se especificó.

**Tarea 2 — interfaz**
- **`signUp`** comprueba la política antes de tocar la red, registra y luego inicia sesión. Si ese login da 422, muestra el mensaje neutro. El patrón literal que cuenta `account-cableado` sigue apareciendo 2 veces (`AppContext.tsx:248,250`).
- **Contexto:** `changeAccountPassword` y `sessionNotice` (con la suscripción y la desuscripción) cumplen el plan.
- **`AuthGate`:** el botón de 1 clic y el aviso de demostración dependen de `demoAccessAllowed(apiBuildEnv())`. El aviso de sesión es `role="status"` y la regla de la contraseña está enlazada con `aria-describedby`.
- **`AccountPasswordForm`:** etiquetas exactas, `aria-invalid` y `aria-describedby` por campo, foco al primer error, `aria-disabled` mientras envía y mensaje de éxito. Va dentro del panel «Sincronización y privacidad», después de la fila de conexión, solo en modo conectado y con sesión (`Goals.tsx:62`).
- **Documentación:** la viñeta de `docs/FUNCIONALIDADES.md` cubre los cinco puntos que pide el plan.

**Tests:** los tres archivos contienen los tests del plan tal cual, más los casos añadidos por la enmienda y por la revisión 3 (el 429 sin cuerpo JSON y `syncNow` en modo demo). Prueban el comportamiento de verdad.

**Verificaciones (`verificacion.txt`):** solo leí la salida que registró MiniMax, no corrí nada.
- Los dos rojos se registraron.
- Tarea 1: 6/6 archivos en verde.
- Tarea 2: 3/3 en Vitest, build correcto y Playwright con 9 passed. El plan esperaba 8: el noveno es el test de `syncNow` que pidió la revisión 3, así que no lo cuento como discrepancia.
- Vitest completo: 55/55 archivos y 454 tests.
- `npm run check`: 0 errores.
- Playwright final en el puerto por omisión: 79 passed con exit=0.
- Escáneres: 0 ALTO. El MEDIO es un falso positivo en el propio `plan.md`.

**Seguridad y alcance:** no hay secretos nuevos en el código. Las credenciales de la demo ya existían. No hay vectores de inyección, SSRF ni IDOR, y no se tocaron `.github`, `_headers`, CSP, `Dockerfile` ni `nginx.conf`.

**Detalles menores, no bloquean:**
- `docs/FUNCIONALIDADES.md:163-164` repite la fila «Eliminar mis datos locales». Parece venir de antes de este cambio.
- Se perdió una consulta delegada: el subagente no tenía Bash. Por eso no comprobé con `git diff` que el cambio neto de `src/services/mock.ts` sea cero. El commit `211c872` dice que se revirtió a la versión original, pero no lo verifiqué.

VEREDICTO: APROBADO
