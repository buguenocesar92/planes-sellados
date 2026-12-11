# Auditoría hefesto-pos (1-dic-2026)

Rama y commit auditados: `origin/main` @ `81d6749191697efa72403c08a17284941f49a860` (worktree `~/ai-worktrees/auditoria-20261201/hefesto-pos`)
· Stack: Next.js 16.3.4 (App Router, `output: standalone`) + React 19.2 + Drizzle 0.45 sobre Postgres (`postgres` 3.4), sync a Odoo 19 por JSON-RPC. **No usa Supabase** (no hay RLS ni claves en el front que revisar).
· Qué hace: POS de un solo negocio y una sola caja (ventas, caja, fiados, inventario, compras, devoluciones) con todo el estado en una fila JSON y réplica asíncrona de ventas a Odoo.
· Toca: auth **sí** (bearer compartido) / cobro **sí** (caja y medios de pago, sin pasarela) / datos personales **sí** (RUT, correo, teléfono, límite de crédito de clientes y proveedores).

Alcance leído: `middleware.ts`, `app/api/pos/route.ts`, `app/api/health/route.ts`, `lib/pos.ts`, `lib/advanced.ts`, `lib/money.ts`, `lib/ip.ts`, `lib/auditoria.ts`, `lib/odoo/{config,sync (1-80 y grep),client (grep),sweep (grep),sweep-db}.ts`, `db/*`, `next.config.ts`, `docker/{docker-compose.yml,entrypoint.sh}`, `SECURITY.md`, `docs/runbook-piloto.md` (grep), `app/globals.css`, `app/page.tsx` y `components/operations.tsx` por grep dirigido (están minificados en pocas líneas larguísimas). Búsqueda de secretos en árbol e historial (`git log --all -S`).
No se leyó: `lib/odoo/{partners,products,sales,payments,stock,csp,secrets,types}.ts` completos, `components/ui/*` (shadcn sin uso aparente en la página), tests, workflows de CI, `scripts/*`. Nada se ejecutó ni se verificó en navegador.

## Hallazgos

### [ALTA] POS-01 Un solo token compartido sin identidad ni roles: cualquiera con acceso a la caja anula, descuenta, retira efectivo y sube límites de crédito sin rastro de quién
- Categoría: seguridad (auth y roles de caja, integridad de caja)
- Dónde: `middleware.ts:46-59` y `:160-169` (único control: `POS_BEARER_TOKEN`); `lib/pos.ts:193` (`cash` out por cualquier monto), `:194` (descuento libre hasta `subtotal-1`), `:195` (`void` de cualquier venta de la caja abierta con solo un motivo), `:198` (`customer.limit` editable), `:196`/`lib/advanced.ts:21` (ajustes y conteos de stock), `:201` (la bitácora `audit` guarda `action` y `detail`, sin actor).
- Vector: el cajero (o quien use el navegador con la extensión que inyecta el header, según `docs/runbook-piloto.md:176`) cobra una venta en efectivo, la anula con motivo «error» y se queda el efectivo: `expected()` (`lib/pos.ts:182`) ya no la cuenta y el cierre cuadra. Igual con un `cash out` o un descuento del 99 %. La bitácora no dice quién lo hizo, porque no existe un «quién». `SECURITY.md §2` lo declara riesgo aceptado del piloto, pero es exactamente la superficie de fraude típica de un POS y bloquea pasar a más de un empleado.
- Test que lo reproduce (node:test, como `tests/pos.test.mjs`):
  ```js
  import assert from 'node:assert/strict'; import {seed,act,expected} from '../lib/pos.ts';
  let s=seed(); const call=(a)=>{const n=structuredClone(s);act(n,{requestId:crypto.randomUUID(),...a});s=n};
  call({type:'open',opening:0});
  const p=s.products[0]; call({type:'sale',lines:[{id:p.id,qty:1}],method:'cash',received:p.price});
  call({type:'void',id:s.sales[0].id,reason:'x'});              // sin rol ni segundo factor
  assert.equal(expected(s,s.sessions[0]),0);                     // el efectivo desaparece del cuadre
  assert.ok(!('actor' in s.audit.at(-1)));                       // hoy pasa: no hay actor => defecto
  // Deseado: act(...) exige a.actor con rol 'supervisor' para void/cash-out/descuento>umbral/limit
  ```
- Arreglo sugerido: credenciales por empleado (sesión con cookie httpOnly en vez de bearer por extensión) con rol cajero/supervisor; `void`, `cash out`, descuento sobre umbral y cambio de `limit` exigen PIN de supervisor; `audit` registra actor y valor anterior.

### [ALTA] POS-02 Todo el negocio vive en una sola fila JSON que se lee, clona, serializa y transmite completa en cada operación
- Categoría: rendimiento (y disponibilidad de la caja)
- Dónde: `db/schema.ts:3-7` (`pos_stores.payload text`); `app/api/pos/route.ts:40-55` (`read()` hace INSERT…ON CONFLICT + SELECT del blob en cada GET y POST), `:58`/`:91` (`JSON.parse` completo), `lib/pos.ts:189` (`structuredClone` del estado entero y `processed.includes` lineal), `route.ts:130-134` (UPDATE del blob entero), `:71-74` y `:148-152` (la respuesta devuelve el estado completo); `lib/pos.ts:182` y `lib/advanced.ts:5-7` (`expected`, `balance`, `refunded` recorren todas las ventas y devoluciones históricas en cada venta). `processed`, `sales`, `movements` y `audit` crecen sin límite ni archivo.
- Vector: con ~200 ventas/día el payload pasa de cientos de KB a decenas de MB en meses; cada cobro descarga, parsea y reescribe todo, la latencia del botón «Cobrar» crece linealmente y el bloqueo optimista (`version`) choca con el barrido de Odoo (`lib/odoo/sweep-db.ts:17-24` escribe el mismo blob), devolviendo 409 al cajero en plena venta. No hay paginación posible.
- Test que lo reproduce:
  ```js
  import assert from 'node:assert/strict'; import {seed,act} from '../lib/pos.ts';
  let s=seed(); act(s,{requestId:'open-0001',type:'open',opening:0});
  s.products.forEach(p=>p.stock=1e5);
  for(let i=0;i<20000;i++) act(s,{requestId:'r-'+i.toString().padStart(6,'0'),type:'sale',lines:[{id:s.products[0].id,qty:1}],method:'card'});
  const t=performance.now(); act(s,{requestId:'last-sale',type:'sale',lines:[{id:s.products[0].id,qty:1}],method:'card'});
  assert.ok(performance.now()-t<50, 'una venta debería costar O(1), no O(historial)');
  assert.ok(JSON.stringify(s).length<1e6, 'el estado transmitido en cada POST no debería crecer sin límite');
  ```
- Arreglo sugerido: normalizar a tablas (`sales`, `sale_lines`, `sessions`, `movements`, `customers`, `audit`, `processed_requests` con índice único) con transacción por operación y `SELECT … FOR UPDATE` de la sesión de caja; GET paginado por vista.

### [MEDIA] POS-03 Datos personales de clientes y proveedores en claro y entregados completos en cada carga
- Categoría: seguridad (datos personales, Ley 21.719: minimización)
- Dónde: `db/schema.ts:6` (blob en texto plano); `lib/pos.ts:198` (`email`, `rut`, `limit`), `lib/advanced.ts:22` (proveedor: `rut`, `email`, `phone`, `contact`); `app/api/pos/route.ts:57-74` devuelve el estado completo (con todo el historial) a cada GET y `:148-152` a cada POST. La bitácora `lib/auditoria.ts` mitiga trazabilidad, no minimización.
- Vector: cualquier volcado de la base, respaldo de Postgres o del JSON de «respaldo» (`app/page.tsx:61`, `hefesto-respaldo.json`) contiene la PII sin cifrar; cada pantalla (incluida la de venta) recibe RUT y correo de todos los clientes aunque no los muestre. Agrava POS-01: no hay forma de restringir PII por rol.
- Test que lo reproduce:
  ```js
  // tests/integration/route.test.mjs, con el stub de DB existente
  const res = await GET(new Request('http://x/api/pos',{headers:{authorization:'Bearer t'}}));
  const {state} = await res.json();
  assert.equal(state.customers.some(c=>'rut' in c||'email' in c), false); // hoy falla: viajan siempre
  ```
- Arreglo sugerido: con POS-02, endpoints por vista que proyecten solo `id`, `name`, saldo; RUT/correo cifrados en columna (o pgcrypto) y servidos solo en la ficha del cliente.

### [MEDIA] POS-04 El barrido y el primer intento de sync con Odoo reescriben el blob y provocan 409 al cajero
- Categoría: rendimiento / integridad operativa
- Dónde: `app/api/pos/route.ts:143-146` (`after()` → `runSaleSync`), `lib/odoo/sweep.ts:75-105` (marca intentos con `write(expectedVersion, payload)`), `lib/odoo/sweep-db.ts:17-24`; el POST del cajero compara `r.version !== body.version` en `route.ts:99-107`.
- Vector: tras cada venta, el `after()` incrementa `version` al marcar `odoo_sync`; la siguiente operación del cajero, enviada con la versión que recibió en la respuesta, choca con 409 «Otra operación actualizó los datos» si el sync terminó entre medio. Con Odoo lento o caído, el barrido reintenta 8 veces por venta y repite el choque.
- Test que lo reproduce: en `tests/integration/sync-pendiente.test.mjs`, hacer POST de venta (v→v+1), dejar que corra el `after` con el `_sync-stub` exitoso, y luego POST de otra venta con `version: v+1`: hoy responde 409.
- Arreglo sugerido: guardar el estado de sync fuera del blob del POS (tabla `odoo_sync_queue`), de modo que no toque la `version` de la caja.

### [BAJA] POS-05 Mensajes de excepción internos se devuelven al cliente
- Categoría: seguridad (fuga de información)
- Dónde: `app/api/pos/route.ts:153-157` devuelve `e.message` de cualquier error, incluidos los de Postgres/Drizzle (`getDb`, UPDATE) y `JSON.parse`.
- Vector: un error de conexión o de SQL expone nombres de tabla, host o detalles del driver al navegador (siempre tras auth).
- Test que lo reproduce: con el `_db-stub` lanzando `new Error('connect ECONNREFUSED postgres:5432')`, `POST` debe responder un mensaje genérico; hoy devuelve el texto crudo con 400.
- Arreglo sugerido: distinguir errores de validación (clase `ValidationError` desde `check`) del resto; el resto → 500 genérico y log con `safeLog`.

### [BAJA] POS-06 Venta en espera acepta `customer` arbitrario y descuento sin tope
- Categoría: seguridad (validación de entrada)
- Dónde: `lib/advanced.ts:26` (`customer:a.customer||''` sin verificar que exista ni largo; `discount:cash(a.discount)` sin compararlo con el subtotal).
- Vector: basura persistida en el estado; al retomarse, la venta se revalida en `lib/pos.ts:194`, por lo que no hay impacto en dinero. Endurecimiento.
- Test: `act(s,{type:'hold',name:'x',lines:[{id:p.id,qty:1}],customer:'no-existe',discount:999999,requestId:'hold-0001'})` hoy no lanza.
- Arreglo sugerido: validar `customer` contra `s.customers` y `discount <= subtotal` también en `hold`.

### [MEDIA] POS-07 Accesibilidad: contraste insuficiente y textos de 8–10 px en casi toda la interfaz
- Categoría: accesibilidad (WCAG 1.4.3, 1.4.11)
- Dónde: `app/globals.css:2` `--muted:#7a8580` sobre blanco ≈ 3,8:1 (p, small, labels); `.nav-label #919b94` 9 px, `.breadcrumb #8d9790`, `.empty-cart #b3beb0` (≈ 1,9:1), `th #8d9788`, `.main-footer #9aa494`; tamaños 8–10 px en `small`, `.product>small`, `td small`, `.demo`.
- Vector: cajero con baja visión o pantalla con reflejo no lee precios secundarios, stock ni ayudas.
- Test (Playwright + axe): `expect((await new AxeBuilder({page}).withRules(['color-contrast']).analyze()).violations).toEqual([])` en `/` con datos semilla; hoy fallaría.
- Arreglo sugerido: oscurecer `--muted` a ≥ #5f6a65 y los grises sueltos; mínimo 12 px para texto informativo.

### [MEDIA] POS-08 Accesibilidad: foco poco visible, modales sin trampa de foco y botones de icono sin nombre
- Categoría: accesibilidad (WCAG 2.4.7, 2.4.11, 2.1.2, 4.1.2, 2.5.8)
- Dónde: `app/globals.css:2` foco de botones `#94b99d` (≈ 2,2:1 sobre blanco) y `:9` `input:focus,select:focus{outline:2px solid #c5d5b6}` (≈ 1,5:1) — ambos < 3:1; `app/page.tsx:64` y `components/operations.tsx:27` `role="dialog"` sin mover el foco al abrir, sin atraparlo ni devolverlo al cerrar; `components/operations.tsx:27` el modal de operaciones no cierra con `Esc` (el manejador de `app/page.tsx:21` solo cierra el `modal` de la página); botones solo-icono sin `aria-label`: `.modal-close` (`page.tsx:64`, `operations.tsx:27`), `.remove`, `+`/`−` de cantidad (`page.tsx:54`), cerrar alerta (`page.tsx:52`); `.remove{padding:0}` con icono de 15 px → área táctil < 24×24.
- Vector: usuario de teclado o lector de pantalla pierde el foco detrás del overlay y oye «botón» sin nombre.
- Test (Playwright): abrir «Nuevo producto», pulsar `Tab` 30 veces y `expect(await page.evaluate(()=>document.activeElement.closest('[role=dialog]'))).not.toBeNull()`; `await expect(page.getByRole('button',{name:/cerrar/i})).toBeVisible()`; hoy fallan.
- Arreglo sugerido: usar `<dialog>` nativo con `showModal()` (trampa y `Esc` gratis) o el `Dialog` de `components/ui`; `aria-label` en iconos; foco con contraste ≥ 3:1.

### [BAJA] POS-09 Accesibilidad: sin `prefers-reduced-motion` y toast sin región viva
- Categoría: accesibilidad (WCAG 2.3.3, 4.1.3)
- Dónde: `app/globals.css:2` transiciones y `transform:translateY(-2px)` en `.product:hover`, `:9` rotación de `.product-art svg`; ninguna regla `@media (prefers-reduced-motion)`. `app/page.tsx:52` `<div className="toast">` sin `role="status"`/`aria-live` (la confirmación «Venta registrada» no se anuncia).
- Test: Playwright `emulateMedia({reducedMotion:'reduce'})` y comprobar `getComputedStyle(product).transitionDuration==='0s'`; `expect(page.getByRole('status')).toContainText(...)` tras cobrar.
- Arreglo sugerido: bloque `@media (prefers-reduced-motion: reduce){*{transition:none!important;animation:none!important}}`; `role="status"` en el toast.

## Por confirmar
- `docker/docker-compose.yml:29`: `DATABASE_URL: postgres://hefesto:$(cat /run/secrets/postgres_password)@…` — Compose no ejecuta `$(…)` (y `$(` puede dar «Invalid interpolation format»); `entrypoint.sh` no lo resuelve. O este compose no es el de producción (el despliegue real va por `infra-contabo`) o la conexión falla. Revisar cuál se usa.
- CSP `script-src 'self'` sin nonce (`next.config.ts:12`): Next App Router emite scripts inline (`self.__next_f.push`); si la página hidrata en producción es que algo más lo resuelve. Verificar en navegador; si se añade `'unsafe-inline'` para arreglarlo, sería una regresión. `img-src https:` y `style-src 'unsafe-inline'` son amplios (BAJA).
- Modelo de acceso del navegador: según el runbook, la UI se usa con una extensión que inyecta `Authorization`. Esas extensiones suelen añadir el header a **todas** las peticiones al host, incluidas las que dispara otra web; el POST está cubierto por `originAllowed` (`route.ts:26-38`) y el GET no es legible cross-origin sin CORS, así que no se confirmó explotación, pero el token vive en una extensión del navegador del cajero. Se cierra con POS-01 (cookie httpOnly + SameSite).
- Rate limit en memoria por IP (`middleware.ts:142-148`): tras NAT del local, todas las cajas comparten cubo de 50/min; con varias réplicas no limita. Aceptado en `SECURITY.md`.
- CSV: `cell()` (`app/page.tsx:14`) neutraliza `= + @ -` al inicio, pero no `\t` ni `\r` (vectores OWASP de CSV injection). Impacto bajo.

## Lo que está bien (breve)
- Precios y costos los decide el servidor desde el catálogo (`lib/pos.ts:194`); el cliente solo manda `id` y `qty`. Montos en enteros con validación `Number.isSafeInteger` y aritmética de milésimas (`lib/money.ts`).
- Idempotencia por `requestId` y bloqueo optimista por `version` en el POST; anulaciones, devoluciones y abonos con reglas de consistencia (no anular con devoluciones ni con abonos, reembolso ≤ pagado por ese medio).
- Comparación del bearer en tiempo constante, rate limit con tope de memoria, IP tomada del último `X-Forwarded-For` (el que pone Caddy), `Origin` obligatorio en POST, límite de cuerpo 100 KB.
- Cliente Odoo con `redirect: 'manual'` y timeout; URL de Odoo solo desde env (sin SSRF por cliente); `safeLog` redacta PII en errores; bitácora de acceso a PII sin copiar datos.
- Sin secretos en el árbol ni en el historial (solo placeholders en `docs/superpowers/plans/2026-10-13-hefesto-pos-source.md:795-796`). Contenedor sin puertos publicados, usuario no root, Postgres en red interna, secretos por Docker secrets.
- Cabeceras: CSP restrictiva, `frame-ancestors 'none'`, HSTS, nosniff.
