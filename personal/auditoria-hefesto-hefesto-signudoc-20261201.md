# Auditoría hefesto-signudoc (1-dic-2026)
Rama y commit auditados: origin/develop @ 4719e6ece6690e015304522cc1c7ebecf25a5484 (Release 0.9.2, 26-nov-2026) + diff propio `origin/develop...origin/feature/puente-hefesto` @ 8f99bb9 · Stack: Next.js 16.4.6 + React 19.3 + TypeScript, Postgres (pg, SQL crudo parametrizado), better-auth 1.7, pdf-lib/@signpdf, Vercel Blob / disco / S3 (aws4fetch, rama propia), Resend; tests `node:test` (`*.test.ts`, `*.dbtest.ts` contra Postgres real) y Playwright · Qué hace el repo: fork de SignuDoc (NYLLON-SOFTWARE) — firma electrónica de PDF con sobres, firmantes por enlace, plantillas, API v1 con API keys, webhooks, Part 11; la rama propia lo convierte en "puente Hefesto" multi-tenant por API · Toca: auth sí / cobro no / datos personales sí (nombre, correo, IP, user agent, firmas manuscritas, RUT cifrado en la rama propia)

**Código propio vs. terceros (clave para leer este informe):** `origin/develop` = `origin/main` = `upstream/main` (NYLLON-SOFTWARE/SignuDoc, 0 commits propios; 573 commits, ~383 de "Claude" y ~120 de Kevin Rose upstream). Todo el código propio de Hefesto (8 commits de buguenocesar92, +4233/−34 en 50 archivos: tenants, API keys por tenant, webhooks aislados, evidencia, OTP+RUT, S3, Docker, cron) vive SOLO en `origin/feature/puente-hefesto` @ 8f99bb9 (sin fusionar a develop). Se auditó develop como base y el diff `origin/develop...origin/feature/puente-hefesto` como código propio (leído con `git show`, sin cambiar de rama). `origin/chore/deps-20261128` solo toca el lockfile. Las rutas `archivo:línea` marcadas **[propio]** son de 8f99bb9; las demás de 4719e6e (upstream).

Alcance leído: todo el diff propio salvo los `*.dbtest.ts`/`*.test.ts` y `openapi.ts` (rutas v1 nuevas, `api-keys.ts`, `tenants.ts`, migraciones, `webhooks/{endpoints,outbox,log,deliver}.ts`, `api/evidence.ts`, `api/envelopes.ts`, `envelope-view.ts`, `signer-national-id.ts`, `storage/s3.ts`, `Dockerfile`, `docker-compose.hefesto.yml`, `scripts/cron.mjs`, `docs/hefesto/contabo.md`). Upstream, de forma dirigida: `webhooks/safe-post.ts`, `services/private-address.ts`, `security/request.ts`, `security/route-controls.ts`, `signer-checks.ts`, envío/verificación de código por correo en `signing.ts` (≈1420-1750), `downloads.ts` (descarga del emisor y por token), `envelope-access.ts`, `templates.ts` (listado), `v1/templates`, `v1/envelopes/[id]/files`, `api-keys.ts` (hash/generación), muestreo de UI de firma (`signing-live-shell.tsx`) y `globals.css`.
No se leyó: el resto de `signing.ts` (3886 líneas: finalización, sello PAdES, LTV, proveedores de firma), `envelopes.ts` completo, `backup.ts`, `retention`, panel admin (`/api/admin/*`), better-auth/MFA de usuarios web, embed, bulk-send/CSV, `proxy.ts` más allá de lo que ya anotó el intento anterior, `scripts/tenants.ts`, docs `ley-19799.md`/`ley-21719.md`, e2e. Nada se verificó en navegador ni se ejecutó.

## Hallazgos

### [MEDIA] SIG-01 Una llave de tenant filtrada se auto-rota y deja al dueño legítimo fuera (toma del tenant) [propio]
- Categoría: seguridad
- Dónde: `src/app/api/v1/keys/rotate/route.ts:10` [propio] → `src/lib/api-keys.ts:660-745` (`rotateTenantApiKey`) [propio]: la nueva llave nace con `expiresAt: null` (`:728`) y la llave que llama queda con vencimiento a ≤24 h (`:741`).
- Vector: quien obtiene la llave `write` de un tenant (log del portal, `.env` filtrado) llama `POST /api/v1/keys/rotate`. Recibe una llave nueva sin vencimiento que solo él conoce; la llave del portal deja de funcionar en 24 h. Además puede repetir la rotación desde la llave nueva cada vez que quiera. El portal pierde el acceso y el atacante conserva lectura de todos los sobres, firmantes y PDF firmados del tenant. Rotar no requiere ningún segundo factor ni aviso fuera de banda (solo queda un `api_key_created` en la auditoría).
- Test que lo reproduce (`src/lib/tenants.dbtest.ts`, node:test):
  ```ts
  test("rotating with a leaked key does not lock the legitimate holder out", async () => {
    const { key, tenant } = await createTenant({ name: "T", slug: `t-${randomUUID().slice(0, 8)}` }, database);
    const victim = await authenticateApiKey(key, "write", database);
    const stolen = await rotateTenantApiKey(
      { apiKey: victim.apiKey, tenant: victim.tenant, user: victim.user }, database);
    // 25 h después la llave original ya no autentica: el dueño quedó fuera.
    const later = Math.floor(Date.now() / 1000) + 25 * 3600;
    await assert.doesNotReject(authenticateApiKey(key, "read", database, later)); // hoy FALLA
    assert.ok(stolen.key);
  });
  ```
  (ajustar la firma de `authenticateApiKey` si el `now` va en otra posición).
- Arreglo sugerido: rotación solo desde la CLI del operador (`scripts/tenants.ts rotate`) o exigir que la rotación se confirme con un segundo secreto del tenant; como mínimo, alertar por Telegram/correo al operador en cada `api_key_created` de tenant y limitar a una rotación por ventana.

### [MEDIA] SIG-02 La "evidencia" hashea lo que hay hoy en el almacenamiento, no lo que se firmó [propio]
- Categoría: seguridad (integridad de la evidencia)
- Dónde: `src/lib/api/evidence.ts:53-75` (`hashStoredPdf`) y `:88-102` [propio]; contraste con upstream, que guarda `envelopes.signed_pdf_sha256` al completar (`src/lib/signing.ts:3347-3359`) y lo usa en `/verify` (`src/lib/verify.ts:113-127`).
- Vector: quien pueda escribir en el bucket S3 (credencial `s3_firma_*` filtrada, operador, otra isla con acceso) reemplaza `signed_pdf_key` por otro PDF. `GET /api/v1/envelopes/{id}/evidence` y el `envelope.completed` posterior publican el SHA-256 del archivo manipulado como si fuera la prueba de lo firmado; el portal lo guarda como evidencia. El hash registrado en la base, que delataría el cambio, no se consulta ni se devuelve. La propia doc del puente presenta este hash como lo que "el receptor comprueba".
- Test que lo reproduce (`src/lib/api/evidence.dbtest.ts`):
  ```ts
  test("evidence reports the recorded hash and flags a swapped signed PDF", async () => {
    const { envelopeId, signedPdfKey, ownerId } = await completedEnvelope(); // helper existente del archivo
    await storage.putObject({ key: signedPdfKey, body: new TextEncoder().encode("%PDF-1.7 otro"), contentType: "application/pdf" });
    const ev = await getEnvelopeEvidence(envelopeId, ownerId, database, storage);
    const recorded = (await database.query(`select signed_pdf_sha256 from envelopes where id=$1`, [envelopeId])).rows[0].signed_pdf_sha256;
    assert.equal(ev!.signedPdf!.sha256, recorded); // hoy FALLA: devuelve el hash del archivo cambiado
  });
  ```
- Arreglo sugerido: devolver `envelopes.signed_pdf_sha256` como hash de evidencia y, si se recalcula el del almacenamiento, añadir `storedMatchesRecorded: boolean` (y alertar si es false). Bonus de rendimiento: así no hace falta bajar el PDF entero en cada `GET /evidence` (ver SIG-06).

### [MEDIA] SIG-03 Foco casi invisible en los campos de la página pública de firma (upstream)
- Categoría: accesibilidad (WCAG 2.4.7 / 1.4.11)
- Dónde: `src/components/signing/signing-live-shell.tsx:1832-1844`, `:1858-1871`, `:1886-1892`: `input`/`select` con `outline-none`; el único cambio al enfocar es `focus-within:bg-white` sobre un fondo `accent/0.07` (casi blanco); el borde no cambia. También `outline-none` en el diálogo (`src/components/ui/dialog.tsx:64`, contenedor, menor) y en el título de `signing-state-screen.tsx:51` (receptor programático de foco, aceptable).
- Vector: un firmante que navega con teclado no distingue qué campo tiene el foco en la página de firma (la pantalla pública más importante). No verificado en navegador: el contraste exacto entre `rgb(accent/0.07)` y blanco depende del tema.
- Test que lo reproduce (Playwright + axe no lo detecta; comparación visual):
  ```ts
  test("signing field shows a visible focus indicator", async ({ page }) => {
    await page.goto(signingUrl);
    const field = page.locator('[data-signing-field="true"]').first();
    const before = await field.screenshot();
    await field.locator("input").focus();
    const after = await field.screenshot();
    expect(pixelDiffRatio(before, after)).toBeGreaterThan(0.1); // hoy ~0: solo cambia el fondo levemente
  });
  ```
- Arreglo sugerido: `focus-within:ring-2 focus-within:ring-(--accent) focus-within:ring-offset-2` (o `outline` de 2px con contraste ≥3:1) en el contenedor del campo. Es código upstream: arreglar en el fork y proponerlo upstream.

### [BAJA] SIG-04 La máscara del RUT deja ~90 candidatos [propio]
- Categoría: seguridad / datos personales (Ley 21.719, minimización)
- Dónde: `src/lib/signer-national-id.ts:51` (`maskRut`) [propio], usado en `src/lib/api/envelope-view.ts` (`nationalIdMasked`) [propio].
- Vector: `12.345.***-5` muestra 5 de 8 dígitos y el DV; solo faltan 3 dígitos (1000 combinaciones) y el DV descarta ~10 de cada 11 → ~91 RUT posibles. Hoy solo lo ve el mismo tenant que lo envió (impacto bajo), pero viaja en cada `GET /envelopes` y queda en logs del portal; si el sobre se expone por otra vía, el RUT es casi reconstruible.
- Test que lo reproduce (`src/lib/signer-national-id.test.ts`):
  ```ts
  test("a masked RUT leaves many candidates", () => {
    const masked = maskRut("12345678-5");
    const candidates = Array.from({ length: 1000 }, (_, i) => `12345${String(i).padStart(3, "0")}`)
      .filter((b) => normalizeChileanRut(`${b}-5`) !== null && maskRut(`${b}-5`) === masked);
    assert.ok(candidates.length >= 1000); // hoy FALLA (~91)
  });
  ```
- Arreglo sugerido: no mostrar el DV ni los 5 primeros dígitos (p. ej. `**.***.678-*`), o no devolver el RUT en absoluto y exponer solo `hasNationalId: true`.

### [BAJA] SIG-05 Huecos menores en la lista de direcciones privadas del guard SSRF (upstream; superficie ampliada por el puente)
- Categoría: seguridad (SSRF, endurecimiento)
- Dónde: `src/lib/services/private-address.ts:10-55` (upstream). Usado por `src/lib/webhooks/safe-post.ts:76,116`. La rama propia abre el registro de webhooks a llaves de tenant (`src/app/api/v1/webhook-endpoints/route.ts` [propio]), antes solo admins.
- Vector: no se bloquean `64:ff9b::/96` (NAT64), `2002::/16` (6to4 que embebe IPv4 privada), `::a.b.c.d` (IPv4-compatible), `192.0.0.0/24`, `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`. En un host con NAT64/6to4, un tenant podría apuntar su webhook a una IPv6 que termina en una IPv4 interna (p. ej. la isla `firma-datos`). El resto del guard es sólido: DNS resuelto y fijado al conectar, sin redirecciones, solo https, respuesta truncada a 4 KB.
- Test que lo reproduce (`src/lib/services/private-address.test.ts`):
  ```ts
  for (const host of ["64:ff9b::a00:1", "2002:a00:1::1", "::10.0.0.1", "192.0.0.8"]) {
    test(`private: ${host}`, () => assert.equal(isPrivateAddress(host), true)); // hoy FALLA
  }
  ```
- Arreglo sugerido: decodificar NAT64/6to4/IPv4-compatible a su IPv4 y reevaluarla; añadir los rangos reservados de IANA que faltan.

### [BAJA] SIG-06 `GET /evidence` baja el PDF firmado completo a memoria en cada llamada [propio]
- Categoría: rendimiento
- Dónde: `src/lib/api/evidence.ts:53-61,102` [propio] (`storageService.getObject` + `arrayBuffer` + sha256). El contenedor `app` tiene `mem_limit: 1g` (`docker-compose.hefesto.yml`).
- Vector: un portal que reconcilia muchos sobres (o una llave con scope `read`) dispara N descargas completas desde S3 por petición, en serie con el límite de tasa de la API como único freno; con PDF grandes presiona la memoria del contenedor de 1 GB.
- Test: medir en `evidence.dbtest.ts` que `getEnvelopeEvidence` no llama `getObject` cuando `signed_pdf_sha256` existe (storage espía con contador; hoy cuenta 1).
- Arreglo sugerido: usar el hash registrado (SIG-02); si se quiere comprobar el almacenamiento, hacerlo en el job diario y con stream.

### [BAJA] SIG-07 Driver S3 sin timeout y siguiendo redirecciones [propio]
- Categoría: seguridad / rendimiento (endurecimiento)
- Dónde: `src/lib/services/storage/s3.ts:122` (`fetchImpl(request)` sin `signal` ni `redirect: "manual"`) [propio].
- Vector: si el S3 interno se cuelga, cada petición de firma/descarga queda colgada sin límite (agota workers de Next). Una redirección del endpoint (mal configurado o comprometido) sería seguida con la petición ya firmada SigV4. El endpoint lo fija el operador por env, así que no es SSRF desde el cliente.
- Test que lo reproduce (`src/lib/services/storage/s3.test.ts`): `fetch` falso que verifica `init.redirect === "manual"` y que `init.signal` existe; hoy ambos fallan.
- Arreglo sugerido: `fetchImpl(request, { redirect: "manual", signal: AbortSignal.timeout(30_000) })` y tratar 3xx como error.

### [BAJA] SIG-08 Interfaz pública solo en inglés (`<html lang="en">`) para firmantes chilenos (upstream)
- Categoría: accesibilidad / legal
- Dónde: `src/app/layout.tsx:30`; textos de la página de firma, correos y consentimiento en inglés.
- Vector: el lector de pantalla y el firmante reciben el consentimiento de firma electrónica en inglés; para un servicio orientado a Chile, el consentimiento informado (Ley 19.799 y deber de información de la Ley 21.719) debería estar en español. No es un defecto WCAG mientras el contenido sea efectivamente inglés.
- Test: Playwright `expect(page.locator("html")).toHaveAttribute("lang", /^es/)` en `/sign/<token>` (hoy falla).
- Arreglo sugerido: localizar al menos la página de firma, el consentimiento y los correos al español antes de abrir el puente a clientes.

## Por confirmar
- **IP del firmante en la evidencia fuera de Vercel.** `src/lib/security/request.ts:78-104`: fuera de Vercel se lee `x-forwarded-for` desde el final y, si no viene, se acepta `cf-connecting-ip`/`x-real-ip` tal como los manda el cliente. Detrás del túnel de Cloudflare (lo previsto en `docs/hefesto/contabo.md`) el borde reescribe esas cabeceras y está bien; pero cualquier camino que llegue al puerto 18010 sin pasar por el túnel (VPN, otro proxy) permite falsear la IP que queda en la auditoría y saltar límites por IP. Confirmar que solo cloudflared llega al puerto y, si es así, fijar `cf-connecting-ip` como única cabecera de confianza por variable.
- **Rutas públicas del túnel.** La lista de `contabo.md` está marcada PENDIENTE. Confirmar que `/api/auth/*`, `/setup`, `/api/admin/*` e `/api/internal/*` no quedan públicas, y que `/api/signing/*/verify` (check `account` de Part 11, que usa contraseña de usuario web) funciona sin exponer `/api/auth`.
- **Separación por tenant depende de `user_id` del dueño.** `envelope-access.ts:86-99` deja ver sobres ajenos a admins y a compañeros de equipo. Si un admin agrega el usuario de servicio de un tenant a un equipo en la UI, los miembros de ese equipo verían los sobres del tenant. Bloquear en `teams` la inclusión de usuarios con fila en `tenants` (no verificado si la UI lo permite).
- **`if-none-match: *` en el S3 elegido.** `s3.ts:216` confía en escrituras condicionales para no sobrescribir objetos (`keepExisting`). MinIO lo soporta en versiones recientes; SeaweedFS/Garage (aún sin elegir, `contabo.md`) hay que comprobarlo: si lo ignoran, una carrera podría sobrescribir un PDF firmado.
- **Cifrado en reposo de PDF y firmas.** No hay SSE en el driver S3; los PDF firmados y las imágenes de firma quedan en claro en `firma-datos`. Para Ley 21.719 conviene SSE del bucket o cifrado de disco de la isla.
- **`BETTER_AUTH_SECRET` como raíz única** de sesiones, cookies de verificación de firmante, HMAC de códigos, clave del sello, secretos de webhook y RUT (`contabo.md` lo reconoce). Una filtración compromete todo a la vez y la rotación es imposible sin migración. Valorar una `HEFESTO_DATA_KEY` aparte para RUT/secretos.
- **RUT declarado, no verificado.** El RUT lo aporta el tenant y el firmante nunca lo confirma; no debería presentarse como identidad acreditada del firmante (firma electrónica simple, Ley 19.799).

## Lo que está bien (breve)
- Tokens de firma/descarga: 32 bytes aleatorios (`randomBytes(32)`), guardados solo como SHA-256 (`src/lib/services/opaque-tokens.ts`); búsqueda por hash. El enlace de firma tiene vencimiento (`signing_token_expires_at`) y se anula al firmar/rechazar/anular (`signing_token_hash = NULL`, con `spent_signing_token_hash`).
- Código por correo: 6 dígitos, HMAC con secreto, comparación `timingSafeEqual`, 10 min de vida, 5 intentos por código y 5 envíos/hora por enlace (≈25 intentos/h); cookie de verificación HMAC atada al hash del token.
- Claves de almacenamiento: `normalizeStorageKey` rechaza `..`, `.` y segmentos vacíos (`src/lib/services/storage/types.ts:54`); claves construidas desde IDs del servidor; subidas pendientes restringidas a `uploads/<userId>/<uuid>.pdf`; importación verifica la cabecera `%PDF-`.
- Cabeceras: CSP, HSTS, XFO DENY salvo embed, `no-referrer` + `no-store` + `noindex` en rutas con token (`src/proxy.ts`).
- API v1: toda lectura de sobres/archivos/plantillas filtra por `user_id = actor.userId` (`downloads.ts:234-266`, `templates.ts:206-219`); API keys de 32 bytes, guardadas como SHA-256.
- Webhooks salientes (upstream): DNS resuelto y fijado en la conexión, rechazo de IP privadas/loopback/link-local, sin redirecciones, solo https, respuesta truncada; `WEBHOOK_ALLOW_PRIVATE_URLS` ignorado en Vercel y no definido en Contabo.
- Rama propia: aislamiento por tenant bien hecho en webhooks (`tenant_id IS NOT DISTINCT FROM` en todas las consultas, outbox enruta sobres de tenant solo a sus endpoints), cierra un IDOR real de `webhook-deliveries`; usuario de servicio sin fila en `account` ni rol admin; OTP forzado para firmantes de tenant; RUT validado (módulo 11) y cifrado AES-GCM en tabla aparte; evidencia sin PII; S3 sin secretos en logs; contenedor `read_only`, `cap_drop: ALL`, `no-new-privileges`, usuario `node`, puerto solo en 127.0.0.1; tests de base de datos para cada pieza.
