# Auditoría arcop-open-gen-auditor-sistema-completo (1-dic-2026)
Rama y commit auditados: `origin/develop` = `origin/main` · `96734e2d50c1b03dadecb246956c6d8f019a1891` (5-nov-2026), worktree `~/ai-worktrees/auditoria-20261201/arcop-open-gen-auditor-sistema-completo` · Stack: monorepo con (a) `apps/gen-auditor`: Express 5 + React 19/Vite + PostgreSQL/Supabase (RLS, funciones `SECURITY DEFINER`), JWT de Supabase con MFA `aal2`, PDF con pdfkit firmado Ed25519, escáner pasivo HTTPS y worker activo con Nmap; (b) `packages/arcop-open`: servicio Express 5 de solicitudes ARCOP y consentimientos (OIDC, RLS, PII cifrada AES-GCM); (c) en la raíz, una copia del paquete Laravel `laravel-arcop-panel` (Blade) · Qué hace: plataforma de auditoría de seguridad externa (dominios verificados por DNS, hallazgos, remediación con verificación por otra persona, reportes firmados) + servicio ARCOP de la Ley 21.719 con puente de eventos firmado entre ambos · Toca: auth sí (JWT/MFA) / cobro no / datos personales sí (identidad de titulares, consentimientos, solicitudes ARCOP)

**¿Copia de `hefesto-arcop-open-gen-auditor`?** Sí. Ambos repos nacen el 17-oct-2026 de un zip distinto (raíces `162c79c` y `ac3b348`, sin historia común). Este repo es el **superconjunto vigente**: tiene los mismos 117 archivos más 11 (puente ARCOP→Gen-Auditor `server/bridge.js` y SQL `006a/006b`, ciclo de remediación `004_assets_remediation.sql`, consentimientos de ARCOP `consents.js`/`002_consents_evidencia.sql` y sus tests), y elimina el `PATCH /findings/:id` que en la otra copia permite cerrar un hallazgo sin verificación. La otra copia solo tiene de más un arreglo de PHPStan en `AccionesController.php` (8 líneas). Se auditó a fondo este.

Alcance leído: `apps/gen-auditor/server/{app,bridge,db,domain,index,report,scanner,active-worker}.js` completos; políticas RLS y `has_role` de `sql/001_gen_auditor.sql`, RLS y FKs de `sql/004_assets_remediation.sql` (tabla `remediation_plans`/`remediation_steps`, bucle de políticas); `packages/arcop-open/src/{server,service,consents,workflow,crypto}.js` completos, `members`/`allowed` de `sql/schema.sql`, comprobación de rol de `record_consent_action`; `packages/arcop-open/web/panel.js` (render y `postMessage`); `apps/gen-auditor/web/{main.jsx,style.css}` por búsqueda dirigida (sumideros XSS, diálogos, foco, etiquetas); `body-parser` 2.4.0 instalado (`lib/read.js`) para confirmar CA-1; historial completo con patrones de secretos (sin coincidencias).
No se leyó: cuerpo de las funciones SQL `close_finding`/`reopen_finding`/`advance_finding`/`record_finding`/`apply_arcop_event` ni `006a/006b` completos; `scripts/*.mjs`; `tests/`; la copia PHP del panel en `src/`, `routes/`, `resources/` (es una versión anterior de `hefesto-laravel-arcop-panel`, que tiene su propio informe: `auditoria-hefesto-hefesto-laravel-arcop-panel-20261201.md`; las 4 piezas comparadas difieren). Nada se ejecutó ni se verificó en navegador.

Resumen: el diseño es sólido: aislamiento por tenant en la base (`has_role` exige `t = app.tenant_id` y membresía activa, FKs compuestas `(tenant_id, id)`), rol de runtime sin `BYPASSRLS` comprobado al arrancar, JWT con `issuer`/`audience`/algoritmos fijos, MFA por omisión, SQL siempre parametrizado (los dos `format`/plantillas usan nombres de una lista fija), **ejecución de comandos solo con `execFile` sin shell sobre IPs públicas aprobadas** y **SSRF cerrado** (dominio verificado por TXT, IP pública fijada en el socket, sin seguir redirecciones). No hay LLM ni envío de datos a terceros. No encontré nada CRÍTICO ni ALTO. Los hallazgos son: el puente firmado no funciona montado en la app, evidencia de consentimiento falsa (IP del operador), un control de separación de funciones que el cliente puede rellenar, dos defectos funcionales y accesibilidad.

## Hallazgos

### [MEDIA] CA-1 El receptor del puente ARCOP rechaza todos los eventos legítimos: el cuerpo crudo nunca llega a la verificación de firma
- Categoría: seguridad (falla cerrada; integridad del flujo ARCOP)
- Dónde: `apps/gen-auditor/server/app.js:19` (`app.use(express.json({limit:'64kb'}))` global, montado antes) → `app.js:263-264` (segundo `express.json({verify: r.rawBody=buf})` en la ruta) → `bridge.js:62` (`verifyBridgeSignature(source, req.rawBody || Buffer.alloc(0), …)`). En body-parser 2.4.0 (`lib/read.js:46-49`) un segundo parser sale sin leer si el cuerpo ya se consumió, así que `verify` no corre y `rawBody` queda `undefined`.
- Vector: ARCOP Open envía un evento correctamente firmado (Ed25519) con `Content-Type: application/json`; Gen-Auditor verifica la firma contra un buffer vacío y responde 401 `signature_rejected`. Ningún cambio de estado de solicitudes/consentimientos ARCOP se proyecta en Gen-Auditor: un retiro de consentimiento o una supresión registrados en ARCOP no aparecen en el tablero de cumplimiento (Ley 21.719, trazabilidad). `bridge.test.js` prueba `bridgeRouter` suelto, no a través de `createApp`, por eso no lo detecta.
- Test que lo reproduce (node:test + supertest):
```js
test('el puente acepta un evento firmado a través de createApp', async () => {
  const { publicKey, privateKey } = generateKeyPairSync('ed25519');
  const raw = publicKey.export({ type: 'spki', format: 'der' }).subarray(-32).toString('base64');
  const app = createApp({ pool, verifyToken: async () => ({}), config: { appOrigin: 'https://x', supabaseUrl: 'https://s', env: { ARCOP_BRIDGE_KEYS: JSON.stringify([{ source: 'arcop', key: raw }]) } } });
  const body = JSON.stringify({ entity_type: 'request', action: 'received', seq: 1, tenant_id: TENANT });
  const sig = sign(null, Buffer.from(body), privateKey).toString('base64');
  const res = await request(app).post('/internal/arcop/events').set('content-type', 'application/json')
    .set('x-arcop-source', 'arcop').set('x-arcop-signature', 'ed25519:' + sig).send(body);
  assert.notEqual(res.status, 401); // hoy: 401 signature_rejected
});
```
- Arreglo sugerido: montar la ruta `/internal/arcop/events` (con `express.raw`/`json` con `verify`) **antes** del `express.json` global, o capturar `rawBody` en el parser global con `verify`.

### [MEDIA] CA-2 Gen-Auditor registra como evidencia del consentimiento la IP y el user-agent del operador (y del proxy), no los del titular
- Categoría: seguridad (Ley 21.719: licitud y prueba del consentimiento; minimización)
- Dónde: `apps/gen-auditor/server/app.js:240-241` (`ip_ciphertext = encrypt(req.ip…)`, `user_agent_ciphertext = encrypt(req.get('user-agent')…)` en `POST /api/v1/consents`, que hace un funcionario con rol `owner`/`privacy`); `app.js:17` (`trust proxy` en `false`, así que detrás de un proxy `req.ip` es la IP del proxy). El propio `packages/arcop-open/src/consents.js:19` prohíbe exactamente esto (`ip_de_operador_no_es_del_titular`).
- Vector: un funcionario registra el consentimiento de un titular; el registro guarda IP/UA del funcionario como si fueran del titular. En una fiscalización o reclamo el sistema exhibe una «prueba» de captura que no corresponde a la persona, y además trata datos del funcionario sin finalidad.
- Test que lo reproduce (node:test):
```js
test('el consentimiento ingresado por un operador no guarda su IP como evidencia del titular', async () => {
  await api.post('/api/v1/consents').set(auth(owner)).set('x-tenant-id', T)
    .send({ client_id: C, identity: '12.345.678-5', purpose: 'Boletín', legal_text: 'x'.repeat(30), legal_version: 'v1' });
  const [row] = (await adminDb.query('SELECT ip_ciphertext, user_agent_ciphertext FROM gen_auditor.consents')).rows;
  assert.equal(row.ip_ciphertext, null);
});
```
- Arreglo sugerido: no capturar IP/UA en este endpoint (o recibirlos explícitos con `capture_method` como en `arcop-open`), y marcar la evidencia como «declarada».

### [MEDIA] CA-3 La pausa de un plan de remediación acepta cualquier `approved_by` que mande el cliente, incluido uno mismo
- Categoría: seguridad (separación de funciones / integridad de la evidencia de auditoría)
- Dónde: `apps/gen-auditor/server/app.js:170-171` (`approved_by: uuid` del cuerpo → `pause_approved_by=$3`); `sql/004_assets_remediation.sql:291,305-306` solo exige que no sea nulo y que exista en `auth.users` (cualquier usuario de cualquier tenant). Igual en `app.js:215-217` con `requested_by` de la aceptación de riesgo.
- Vector: un usuario `security` pausa el reloj de SLA de un hallazgo crítico vencido declarando como aprobador al `owner` (o a sí mismo, o a un usuario de otro cliente); la bitácora y los reportes muestran una aprobación que nunca ocurrió. Sin cruce de tenants de datos, pero sí falsificación de evidencia.
- Test que lo reproduce (node:test):
```js
test('pausar exige que el aprobador sea otro miembro activo del tenant', async () => {
  const res = await api.patch(`/api/v1/plans/${planId}`).set(auth(security)).set('x-tenant-id', T)
    .send({ action: 'pause', reason: 'esperando ventana de cambio', approved_by: security.sub });
  assert.equal(res.status, 409); // hoy: 200 paused:true
});
```
- Arreglo sugerido: no aceptar `approved_by` del cliente: registrar la pausa como solicitud y que la apruebe otro miembro `owner` con su propio JWT (o validar en SQL `pause_approved_by <> actor_id()` y membresía activa en el tenant).

### [BAJA] CA-4 Retirar un activo siempre falla (404 o 500) y deja la transacción revertida
- Categoría: seguridad (funcional: el inventario no puede sacar activos del alcance escaneable)
- Dónde: `apps/gen-auditor/server/app.js:130-131`: `const [r]=await rows(...)` y luego `if(!r.length)`; con fila, `r.length` es `undefined` → lanza `not_found` y `context()` hace ROLLBACK; sin fila, `r` es `undefined` → `TypeError` → 500.
- Vector: un `owner` intenta retirar un activo dado de baja; la API responde 404 y el activo sigue «escaneable» y contando en exposición/cumplimiento.
- Test que lo reproduce:
```js
test('retirar un activo existente responde 200 y lo marca retirado', async () => {
  const res = await api.post(`/api/v1/assets/${assetId}/retire`).set(auth(owner)).set('x-tenant-id', T).send({ reason: 'servidor dado de baja' });
  assert.equal(res.status, 200);
});
```
- Arreglo sugerido: `if(!r) throw fail('not_found',404)`.

### [BAJA] CA-5 Un plan con pasos nunca se puede entregar: no hay endpoint para completar pasos
- Categoría: seguridad (funcional del ciclo de remediación)
- Dónde: `app.js:161` inserta `remediation_steps` sin `completed_at`; `app.js:184-185` bloquea la entrega si queda alguno sin completar; ningún endpoint escribe `completed_at`/`completed_by` (búsqueda en `app.js`).
- Vector: el auditor crea un plan con 3 pasos; el hallazgo queda atascado en `in_progress` y solo se puede «cerrar» por aceptación de riesgo o falso positivo, que es justo lo que el diseño quiere evitar.
- Test que lo reproduce: crear plan con `steps:[{description:'aplicar HSTS'}]`, aprobar, `POST /plans/:id/submit` → hoy 409 `steps_incomplete` sin forma de avanzar.
- Arreglo sugerido: `POST /plans/:id/steps/:position/complete` con evidencia, o función SQL equivalente.

### [BAJA] CA-6 La referencia del titular no se normaliza igual en los dos productos
- Categoría: seguridad (Ley 21.719: ejercicio de derechos sobre el mismo titular)
- Dónde: `apps/gen-auditor/server/domain.js:65` (`identity.trim().toUpperCase()`) vs `packages/arcop-open/src/crypto.js:3` y `service.js:16`, `consents.js:21` (sin normalizar). Ninguno normaliza el RUT (puntos, guion, DV en minúscula).
- Vector: «12.345.678-k», «12345678K» y « 12345678-K» producen `subject_ref` distintos; una solicitud de supresión no encuentra los consentimientos del mismo titular, y la correlación del puente (`subject_correlation`) falla.
- Test que lo reproduce: `assert.equal(reference(T,'12.345.678-k',K), reference(T,'12345678K',K))` → hoy falla.
- Arreglo sugerido: una función común `canonicalIdentity()` (RUT sin puntos ni guion, DV en mayúscula; correo en minúsculas) usada en ambos lados antes del HMAC.

### [MEDIA] CA-7 Los diálogos de Gen-Auditor no atrapan el foco ni cierran con Esc
- Categoría: accesibilidad (WCAG 2.1.2, 2.4.3)
- Dónde: `apps/gen-auditor/web/main.jsx` tiene 4 `role="dialog"` con `aria-modal`, pero ningún `onKeyDown` en todo el archivo (0 coincidencias) ni lógica de trampa de foco.
- Vector: un usuario de teclado abre «nuevo dominio/activo» y el Tab sale al contenido de atrás; Esc no cierra.
- Test que lo reproduce (Playwright):
```ts
test('el diálogo atrapa el foco y cierra con Esc', async ({ page }) => {
  await page.goto('/?demo=1'); await page.getByRole('button', { name: /nuevo/i }).first().click();
  const dlg = page.getByRole('dialog');
  for (let i = 0; i < 25; i++) await page.keyboard.press('Tab');
  expect(await dlg.evaluate(d => d.contains(document.activeElement))).toBe(true);
  await page.keyboard.press('Escape'); await expect(dlg).toBeHidden();
});
```
- Arreglo sugerido: usar `<dialog>` nativo con `showModal()` (trampa y Esc incluidos) o un hook de trampa de foco con devolución del foco al disparador.

### [MEDIA] CA-8 Indicador de foco con contraste insuficiente y texto de 9–10 px
- Categoría: accesibilidad (WCAG 1.4.11 / 2.4.7; legibilidad)
- Dónde: `apps/gen-auditor/web/style.css`: `button:focus-visible,input:focus-visible,…{outline:3px solid #4fd1c580}` (turquesa al 50 % de opacidad; sobre fondo claro queda muy por debajo de 3:1); 55 reglas con `font-size:9px`/`10px`.
- Vector: un usuario de teclado con baja visión no distingue dónde está el foco en la interfaz clara.
- Test que lo reproduce: Playwright que enfoca un botón y mide el contraste del color de `outline` contra el fondo con `getComputedStyle` → < 3:1. (No medido en navegador.)
- Arreglo sugerido: outline opaco de color oscuro (p. ej. `#0f766e`) con `outline-offset`, y tamaño mínimo 12 px.

## Por confirmar
- `style.css` tiene `outline:none` en `.search input` y en el input de `.add-domain`; si esas reglas van después de la regla global `input:focus-visible` (misma especificidad), esos campos quedan sin foco visible. No se verificó el orden efectivo en navegador.
- Las funciones `SECURITY DEFINER` de cierre/reapertura (`close_finding`, `reopen_finding`) y `integration.apply_arcop_event` (anti-replay por secuencia, cuarentena de tenants) no se leyeron; el README afirma que validan revisor distinto y evidencia posterior. Si CA-1 se arregla, conviene auditar `apply_arcop_event` antes de exponer `/internal/arcop/events`, que hoy no tiene límite de tasa.
- La copia PHP del panel (`src/`, `routes/arcop.php`) es anterior a `hefesto-laravel-arcop-panel`; probablemente arrastra ARCOP-01 a ARCOP-08 de ese informe. Si nadie la consume desde este repo, conviene borrarla.
- El escaneo pasivo corre dentro de la petición HTTP (hasta 5 s de DNS + 8 s de HTTPS, `app.js:83`) con `requestTimeout` de 15 s: con DNS lento la petición se corta y la fila queda en `running`. Rendimiento aceptable para el volumen actual; mejor en cola.

## Lo que está bien (breve)
- Aislamiento por tenant en la base: `has_role(t, …)` exige `t = app.tenant_id` y membresía activa; FKs compuestas `(tenant_id, id)`; `context()` valida membresía antes de cada consulta.
- Arranque se niega si el rol de BD es superusuario o `BYPASSRLS` (`index.js:12`, `active-worker.js:6`, `arcop-open/src/server.js:5`); TLS a la BD con CA obligatoria.
- JWT con JWKS, `issuer`, `audience` y algoritmos fijos; MFA `aal2` exigida por omisión en ambos servicios.
- Ejecución de Nmap: `execFile` sin shell, binario y argumentos fijos, IPs públicas que deben estar en la autorización vigente, timeout y `env` mínimo (`scanner.js:34-41`, `active-worker.js:11`). No hay ejecución sobre repos ajenos ni rutas de archivo controladas por el usuario (sin path traversal).
- SSRF: dominio verificado por TXT hace < 24 h, IP pública fijada en el `lookup` del socket con SNI, sin redirecciones (`scanner.js:14-33`).
- PII cifrada AES-256-GCM con el tenant como AAD; referencias de titular por HMAC; logs solo con códigos de error; listados de ARCOP sin PII; panel ARCOP renderiza con `textContent` y `postMessage` con origen y `source` verificados.
- Sin LLM ni envío de datos a servicios externos (solo JWKS de Supabase/OIDC y el dominio verificado). Sin secretos en el árbol ni en el historial.
