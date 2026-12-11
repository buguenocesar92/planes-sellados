# Auditoría ordenia (1-dic-2026)
Rama y commit auditados: `origin/main` @ `8dd1810` (worktree `~/ai-worktrees/auditoria-20261201/ordenia`). El remoto de
`~/Dev/personal/ordenia` es `buguenocesar92/ordenia-docker-coolify-supabase`: **es el mismo repo y el mismo árbol** que
`ordenia-docker-coolify-supabase` (`git ls-tree` idéntico).
· Stack: Next.js 16.4.3 (App Router, standalone) + React 19.2 + Supabase Auth (`@supabase/ssr`) + Postgres vía Drizzle/`pg`
(conexión directa `DATABASE_URL`, no PostgREST) + gateway WhatsApp Cloud API y bridge Bitwarden en Node.
· Qué hace: captura notas/tareas/eventos por web o WhatsApp, las clasifica (reglas o n8n con IA) y envía credenciales a
Bitwarden.
· Toca: auth sí / cobro no / datos personales sí (teléfono, textos libres que incluyen salud y agenda, credenciales en tránsito).

Alcance leído: `proxy.ts`, `app/auth.ts`, `lib/**`, `db/**`, `supabase/migrations/001_ordenia.sql`, todas las rutas
`app/api/*/route.ts`, `app/login/*`, `app/auth/confirm`, `app/reset-password`, `app/organizer.ts`, `app/classify.ts`,
`app/folders.ts`, `integrations/*.mjs`, Dockerfiles y compose, `scripts/*.mjs`, `next.config.ts`, `globals.css`, y
lectura dirigida de `dashboard.tsx`, `secure-capture.tsx`, `connections-panel.tsx`. Historial: barrido de patrones de
secretos en `git log -p --all`.
No se leyó: el flujo n8n de clasificación (no está en el repo), `category-browser.tsx` en detalle, `tests/*`, guías
`.md`. Nada se verificó en navegador ni ejecutando.

## Hallazgos

### [MEDIA] ORD-01 Sin límite de uso en endpoints autenticados que consumen IA/recursos, con registro abierto
- Categoría: seguridad (abuso/costo) y rendimiento
- Dónde: `app/api/classify/route.ts:2` → `app/organizer.ts:12` (llamada a `N8N_CLASSIFY_URL` hasta 20 s por petición);
  `app/api/connections/route.ts:4` (genera código y escribe en cada POST); `app/api/entries/route.ts:9` (30 filas por
  POST sin tope total); `app/api/vault/route.ts:2` (cada POST lanza un `bw create item` en el bridge);
  `app/login/actions.ts:5` (registro libre con `signUp`).
- Vector: cualquiera crea una cuenta (registro abierto) y lanza miles de POST a `/api/classify`: cada uno es una llamada
  al LLM vía n8n (costo y saturación del worker), o llena la base con `/api/entries` sin cuota por usuario. No hay
  throttle en el proxy ni en las rutas.
- Test que lo reproduce (node:test contra una instancia de prueba con sesión válida en `COOKIE`):
  ```js
  test('classify limita peticiones por usuario', async () => {
    const r = await Promise.all(Array.from({length: 40}, () => fetch(BASE+'/api/classify', {method:'POST',
      headers:{cookie:COOKIE, origin:BASE, 'content-type':'application/json'}, body:JSON.stringify({text:'comprar pan'})})));
    assert.ok(r.some(x => x.status === 429)); // hoy: todas 200
  });
  ```
- Arreglo sugerido: rate limit por `userId` (p. ej. Redis/Upstash o tabla con ventana) en `/api/classify`, `/api/vault`,
  `/api/connections` y cuota de filas por usuario; evaluar confirmación de correo obligatoria antes de habilitar IA.

### [MEDIA] ORD-02 Login por server action: el límite por IP de Supabase Auth ve la IP del servidor, no la del atacante
- Categoría: seguridad (fuerza bruta / denegación)
- Dónde: `app/login/actions.ts:4-8` (`signInWithPassword`, `signUp`, `resetPasswordForEmail` se ejecutan en el servidor
  Next con `lib/supabase/server.ts:5`).
- Vector: GoTrue aplica sus límites por IP de origen. Como todas las llamadas salen del contenedor `web`, (a) un atacante
  sin cuenta que hace fuerza bruta de contraseñas comparte cubo con todos los usuarios legítimos y al agotarlo bloquea el
  login de todos, o (b) si el límite se relaja para evitarlo, no queda ningún freno real. La app no tiene throttle propio.
  Tampoco hay MFA disponible.
- Test que lo reproduce:
  ```js
  test('login con contraseña errónea se frena por IP de cliente', async () => {
    for (let i=0;i<20;i++) await postForm(BASE+'/login', {email:'v@x.cl', password:'malaclave'+i, mode:'login'}, {'x-real-ip':'203.0.113.9'});
    const legit = await postForm(BASE+'/login', {email:'ok@x.cl', password:PASS, mode:'login'}, {'x-real-ip':'198.51.100.7'});
    assert.match(legit.headers.get('location'), /^\/$/); // hoy: o pasa la fuerza bruta o se bloquea al usuario legítimo
  });
  ```
- Arreglo sugerido: throttle propio por IP de cliente + correo en `authenticate` (y en reset/signup), o login desde el
  navegador directo contra Supabase; habilitar MFA TOTP de Supabase para cuentas.

### [MEDIA] ORD-03 Datos personales sensibles en claro, sin supresión al borrar la cuenta (Ley 21.719)
- Categoría: seguridad (datos personales)
- Dónde: `supabase/migrations/001_ordenia.sql:3-14` (`entries.original`/`title` en texto plano; `connections.phone` en
  claro; `user_id text` sin FK a `auth.users` ni `ON DELETE CASCADE`); `app/classify.ts:13` crea categorías de salud
  («Salud / Citas»); `app/organizer.ts:12` envía el texto completo a n8n/IA sin pseudonimizar.
- Vector: los textos libres contienen datos de salud y agenda (categoría sensible). Al eliminar un usuario en Supabase,
  sus `entries`, `rules`, `connections` (teléfono) y `deliveries` quedan huérfanos para siempre; no hay endpoint de
  exportación ni borrado de cuenta (derechos ARCOP). Cualquier acceso a la base (backup, pooler) los expone en claro.
- Test que lo reproduce (SQL sobre base de prueba):
  ```js
  test('borrar usuario borra sus datos', async () => {
    await db.query("delete from auth.users where id=$1", [UID]);
    const {rowCount} = await db.query("select 1 from ordenia.entries where user_id=$1", [UID]);
    assert.equal(rowCount, 0); // hoy: quedan todas las filas
  });
  ```
- Arreglo sugerido: `user_id uuid references auth.users(id) on delete cascade` en las cuatro tablas, endpoint de borrado
  y exportación de cuenta, y cifrado de `original`/`phone` (pgsodium/Vault o cifrado en la app). Documentar base de
  licitud y si n8n/IA es un tercero.

### [MEDIA] ORD-04 Contraste insuficiente generalizado e indicador de foco por debajo de 3:1
- Categoría: accesibilidad (WCAG 1.4.3, 1.4.11, 2.4.7 / 2.4.13)
- Dónde: `app/globals.css:2` — texto `p` `#8c9a90` sobre `#fff` = 2,94:1; placeholders `#abb4ad` = 2,13:1; `.entry small`
  `#a0aba0` = 2,38:1; `.input-tools>span`/`.count` `#9aa69c` = 2,53:1; `.examples` `#94a087` sobre `#f2f6eb` = 2,51:1;
  footer `#a9b5a6` = 2,03:1; botón borrar `.delete` `#b9c1b6` = 1,85:1; borde del checkbox `#d5dfd1` = 1,37:1; contorno
  de foco `#8ec6ac` sobre blanco = 1,94:1. Además `.inputbox textarea{outline:0}` y `.search input{outline:0}` quitan el
  foco visible del campo principal de captura y del buscador. Tamaños de 8–9 px en `.eyebrow`, `.pill`, `.examples`.
- Vector: usuarios con baja visión no leen la mayor parte del texto secundario y usuarios de teclado no ven dónde está
  el foco en el campo de captura.
- Test que lo reproduce (Playwright + axe):
  ```js
  test('sin violaciones de contraste', async ({page}) => {
    await login(page); const r = await new AxeBuilder({page}).withRules(['color-contrast']).analyze();
    expect(r.violations).toEqual([]); // hoy: múltiples nodos
  });
  ```
- Arreglo sugerido: tokens de texto secundario ≥ `#5f6f65` sobre blanco, foco `#225b47` (≥3:1), quitar `outline:0` o
  reemplazar por `:focus-visible` con contorno visible; tamaño mínimo 12 px.

### [MEDIA] ORD-05 Modales sin trampa de foco ni foco inicial; el de revisión y el de reclasificar no cierran con Esc
- Categoría: accesibilidad (WCAG 2.1.2, 2.4.3)
- Dónde: `app/dashboard.tsx:31` (diálogos «Démosle su lugar» y reclasificar: `role="dialog"` sin manejador de `Escape`,
  sin mover el foco al abrir ni devolverlo al cerrar); `app/secure-capture.tsx:3` (tiene `Escape`, pero no atrapa el foco).
- Vector: con teclado o lector de pantalla, el foco queda detrás del overlay y se tabula por la página oculta.
- Test que lo reproduce (Playwright):
  ```js
  test('modal de revisión atrapa foco y cierra con Esc', async ({page}) => {
    await login(page); await page.fill('textarea','comprar pan'); await page.click('text=Organizar');
    await expect(page.getByRole('dialog')).toBeFocused({timeout:1000}).catch(()=>{});
    for (let i=0;i<30;i++) await page.keyboard.press('Tab');
    expect(await page.evaluate(()=>!!document.activeElement?.closest('[role=dialog]'))).toBe(true);
    await page.keyboard.press('Escape'); await expect(page.getByRole('dialog')).toHaveCount(0);
  });
  ```
- Arreglo sugerido: usar `<dialog>` nativo con `showModal()` (trampa de foco y Esc incluidos) o un hook de foco común.

### [BAJA] ORD-06 Sin cabeceras de seguridad (CSP, HSTS, anti-framing)
- Categoría: seguridad
- Dónde: `next.config.ts:2` (solo `poweredByHeader:false`); `proxy.ts:11` solo añade `Cache-Control`.
- Vector: la app autenticada puede incrustarse en un iframe ajeno (clickjacking sobre «Eliminar», «Desvincular») y no hay
  CSP de defensa en profundidad para un futuro XSS. (No se encontró `dangerouslySetInnerHTML`; React escapa todo.)
- Test: `expect((await fetch(BASE+'/login')).headers.get('content-security-policy')).toMatch(/frame-ancestors 'none'/)`.
- Arreglo sugerido: `headers()` en `next.config.ts` con CSP con nonce, `frame-ancestors 'none'`, HSTS,
  `X-Content-Type-Options`, `Referrer-Policy`.

### [BAJA] ORD-07 Mensaje arbitrario reflejado en /login y /reset-password
- Categoría: seguridad (suplantación de contenido)
- Dónde: `app/login/page.tsx:3` y `app/reset-password/page.tsx:3` muestran `searchParams.message`; `app/login/actions.ts:8`
  arma el mensaje desde `error.message`.
- Vector: un enlace `…/login?message=Tu cuenta fue suspendida, llama al +56…` muestra texto del atacante dentro del sitio
  legítimo (phishing). No es XSS (React escapa).
- Test: `expect(await (await fetch(BASE+'/login?message=PWNED')).text()).not.toContain('PWNED')`.
- Arreglo sugerido: pasar un código (`?m=confirm`) y mapearlo a textos fijos en el servidor.

### [BAJA] ORD-08 Cambio de contraseña sin reautenticación
- Categoría: seguridad (sesión)
- Dónde: `app/login/actions.ts:10` (`updatePassword` solo exige sesión); `app/reset-password/page.tsx:3`.
- Vector: quien obtiene una sesión abierta (equipo compartido) cambia la contraseña sin conocer la actual y se apropia de
  la cuenta.
- Test: con sesión normal (no de recuperación) POST al action con nueva clave → hoy redirige a `/` con éxito.
- Arreglo sugerido: activar «Secure password change» en Supabase Auth (exige reautenticación reciente) o pedir la
  contraseña actual / `reauthenticate()`.

### [BAJA] ORD-09 Gateway WhatsApp: verify token comparado en tiempo no constante y procesamiento síncrono del webhook
- Categoría: seguridad (endurecimiento) y rendimiento
- Dónde: `integrations/whatsapp-gateway.mjs:6` (`hub.verify_token===E.META_VERIFY_TOKEN`; el bucle `await deliver(m)` hace
  descarga de audio + transcripción 30 s + ingest 30 s + LLM 20 s antes de responder 200 a Meta).
- Vector: Meta reintenta webhooks lentos; un lote con varios mensajes supera fácilmente el tiempo y provoca reentregas y
  503 en cascada (el dedupe por `messageId` evita duplicados en la base, pero no la carga). Además, cualquier número no
  vinculado que escribe recibe respuesta (`app/api/ingest/route.ts:2`, «Vincula tu número…»): spam de salida.
- Test: simular POST firmado con 5 mensajes y un `ORDENIA_URL` que tarda 10 s → hoy la respuesta tarda >50 s.
- Arreglo sugerido: responder 200 tras validar la firma y encolar `deliver`; `timingSafeEqual` sobre digest para el
  verify token; no contestar (o contestar una vez) a números no vinculados.

### [BAJA] ORD-10 El bridge Bitwarden pasa todo su entorno (token y sesiones de todos los usuarios) al proceso `bw`
- Categoría: seguridad (mínimo privilegio)
- Dónde: `integrations/bitwarden-bridge.mjs:8` (`env:{...process.env, BITWARDENCLI_APPDATA_DIR, BW_SESSION}`).
- Vector: el hijo `bw` recibe `BRIDGE_TOKEN` y `BW_USERS_JSON` con las sesiones desbloqueadas de todos los usuarios; un
  fallo o plugin del CLI que vuelque el entorno expone todas las bóvedas.
- Test: con `BW_BINARY` apuntando a un script que imprime `process.env` a un archivo, verificar que no contiene
  `BW_USERS_JSON` (hoy sí).
- Arreglo sugerido: construir el `env` del hijo con solo `PATH`, `HOME`, `BITWARDENCLI_APPDATA_DIR`, `BW_SESSION`.

### [BAJA] ORD-11 La app usa el rol dueño de Postgres (salta RLS); la seguridad entre usuarios depende solo del filtro en código
- Categoría: seguridad (defensa en profundidad)
- Dónde: `db/index.ts:4` (`DATABASE_URL` = usuario `postgres` del pooler según `.env.example:7`); RLS activado sin
  políticas en `001_ordenia.sql:15-19`.
- Vector: hoy todas las consultas filtran por `userId` de la sesión (verificado en cada ruta), pero un olvido futuro en
  una ruta nueva expone datos de todos sin que RLS lo frene.
- Arreglo sugerido: rol de app sin `BYPASSRLS` + políticas `user_id = current_setting('app.user_id')` fijadas por
  transacción, o al menos un test que recorra todas las rutas con dos usuarios.

### [BAJA] ORD-12 Rendimiento: listados sin paginar y escaneo completo de entradas en cada escritura
- Categoría: rendimiento
- Dónde: `app/api/entries/route.ts:8` (GET devuelve todas las entradas del usuario, sin límite); `app/folders.ts:2`
  (`folderResolver` lee la categoría de **todas** las entradas del usuario en cada POST/PATCH de entries y en cada
  `organize`, incluido el webhook de WhatsApp); `app/globals.css:1` (`@import` de Google Fonts encadenado, bloquea el
  render y retrasa LCP); `app/dashboard.tsx` es un único componente cliente de 16 KB que carga todo al montar.
- Vector: con miles de entradas, cada mensaje de WhatsApp y cada guardado hace un `select` completo; el dashboard
  transfiere todo el historial.
- Test: sembrar 20 000 entradas y medir que `GET /api/entries` devuelve ≤ N filas con cursor (hoy devuelve 20 000).
- Arreglo sugerido: paginación por cursor `(created_at,id)`; `select distinct category` (o tabla de carpetas) en
  `folderResolver`; fuentes con `next/font`.

### [BAJA] ORD-13 Botones sin nombre accesible y áreas táctiles menores a 24×24
- Categoría: accesibilidad (WCAG 4.1.2, 2.5.8)
- Dónde: `app/dashboard.tsx:24` botones «×» de alerta/aviso sin `aria-label`; flecha «↗» de las colecciones sin nombre;
  `globals.css:2` `.check` 16×16 px y `.row-action` con `padding:4px` (≈ 25 px de alto pero 17 px de ancho de glifo).
- Arreglo sugerido: `aria-label` en todos los botones de icono y `min-width/min-height:24px` (44 px en móvil).

## Por confirmar
- Flujo n8n de clasificación (no está en el repo): si delimita el texto del usuario y re-afirma la regla tras él, y si
  n8n/el LLM es un tercero (transferencia de datos de salud sin pseudonimizar). El código de la app sí valida la salida
  (`organizer.ts:12`: tipos, longitudes, detección de credenciales), por lo que el daño de una inyección queda acotado a
  los datos del propio usuario.
- Límites de GoTrue configurados en la instancia Supabase de Coolify (afecta la severidad de ORD-02).
- `git log -p --all` muestra cadenas `postgresql://usuario:clave-s…` en un `restaurar.sh` de otra referencia: parecen
  marcadores de test, no secretos reales; confirmar.
- `public/guia-integraciones.md` publica la guía de despliegue en la web (sin secretos; solo divulga arquitectura).

## Lo que está bien (breve)
- Todas las rutas de datos filtran por `userId` de la sesión (incluido PATCH/DELETE con `and(id, userId)`): no se
  encontró IDOR.
- Esquema `ordenia` con `REVOKE` a `anon`/`authenticated` y RLS activado: la publishable key no da acceso por PostgREST.
  Ninguna clave privada va al cliente (sin `NEXT_PUBLIC_*`).
- CSRF: el proxy exige `Origin` igual a `APP_URL` en métodos de escritura (excepto `/api/ingest`, que va con Bearer).
- `/api/ingest` compara el Bearer vía SHA-256; webhook de Meta con HMAC `timingSafeEqual`; dedupe transaccional por
  `messageId`; vinculación por código aleatorio de 64 bits hasheado, con caducidad e índice único de teléfono verificado.
- El servidor nunca hace fetch a una URL elegida por el cliente (bridge, n8n y Graph vienen de variables de entorno; el
  host de medios de Meta se valida contra lista).
- Bridge Bitwarden escucha en 127.0.0.1, usa `spawn` sin shell y limita tamaño.
