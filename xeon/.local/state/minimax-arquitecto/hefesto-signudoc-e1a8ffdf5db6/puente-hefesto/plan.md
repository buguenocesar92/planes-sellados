# Plan: puente Hefesto en SignuDoc (multi-tenant, S3, Docker)

Repo: `~/Dev/personal/hefesto-signudoc`, rama `feature/puente-hefesto` (desde `develop` = upstream `4719e6e`).
Spec: `docs/superpowers/specs/2026-11-27-puente-hefesto-design.md` (léelo entero antes de empezar; manda sobre
cualquier duda de diseño). Entidad Hefesto. Zona sensible (auth, multi-tenant, datos personales).

**Entorno de tests (obligatorio en cada comando):** `source .superpowers/minimax/puente-hefesto/entorno-test.sh`
(node 24, Postgres efímero `hefesto-signudoc-test-pg` en 127.0.0.1:55432, S3 SeaweedFS efímero
`hefesto-signudoc-test-s3` en 127.0.0.1:58333, `$T` = runner `node --test` secuencial). Ya están corriendo. Nunca
apuntar a otra base. Instalar paquetes **siempre** con `npm install --ignore-scripts`.

Estilo: el del repo (inglés, comentarios que explican el porqué, `node:test` + `node:assert/strict`, SQL a mano con
`pg` vía `queryOne/queryMany/withTransaction` de `src/lib/db/connection.ts`, tests de base en `*.dbtest.ts` con
`openTestDatabase()` + `replaceDbPoolForTests()` como `src/lib/api/route.dbtest.ts:1-50`). Migraciones nuevas en
`db/migrations/2026112712xxxx_*.sql`, idempotentes (`if not exists`) como las existentes.

## Diagnóstico

- `src/lib/services/storage/driver.ts:9` — solo `"blob" | "local"`; no hay S3. Interfaz a cumplir:
  `src/lib/services/storage/types.ts:37-58` (`StorageService`, con `keepExisting` = escritura condicional).
- `src/lib/api-keys.ts:462-546` — `authenticateApiKey` exige `row.role === "admin"` (línea ~512); `createApiKey`
  (`:177`) exige admin. No existe noción de tenant.
- `src/lib/api/envelopes.ts:151-158` — `ApiActor` sin tenant. `:82-91` `apiSignerSchema` sin RUT;
  `:229-240` copia `requireEmailCode` del cliente.
- `src/lib/api/route.ts:114-160` — `handleApi` arma `actor` desde el principal.
- `src/lib/api/envelope-view.ts:243,387` — las vistas de la API ya filtran por `e.user_id = actor.userId` (bien).
- **IDOR** `src/lib/webhooks/log.ts:128-160` — `listApiWebhookDeliveries` sin filtro: cualquier llave lee las
  entregas (con payload: nombres y correos) de toda la instalación.
- `db/migrations/20261118110000_webhooks.sql` — `webhook_endpoints` sin dueño; `src/lib/webhooks/outbox.ts:61-110`
  encola para todos los endpoints habilitados ⇒ un tenant recibiría eventos de otro.
- `src/lib/webhooks/deliver.ts:91-130` — `buildWebhookPayload` no trae evidencia; `src/lib/services/audit.ts:110,159,310`
  tiene `listAuditEventsForEnvelope`, `computeAuditRowHash`, `verifyAuditChain`.
- `src/lib/webhooks/endpoints.ts:78-90,161,306,376` — cifrado de secretos, alta, rotación y baja reutilizables;
  `safe-post.ts:37` `parseWebhookUrl` (SSRF) reutilizable.
- `src/lib/services/seal-identity.ts:80-112` — `secretKeyFor`, `encryptPrivateKey`, `decryptPrivateKey`.
- `src/lib/api/openapi.test.ts:36-59` — exige que **toda ruta** bajo `src/app/api/v1` esté descrita en
  `src/lib/api/openapi.ts` con sus métodos: cada ruta nueva va también al OpenAPI.
- `vercel.json` — crons (`/api/internal/{retention,backup,webhooks}`) que fuera de Vercel nadie llama. No hay Dockerfile.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. El driver S3 es una implementación más de la interfaz
  `StorageService` que ya existe (ya es el punto de extensión, elegido en `createStorageService`); el tenant es una
  columna y un filtro SQL, no una jerarquía. Agregar Strategy/Factory nuevos sería duplicar lo que el repo ya tiene.

## Tarea 1 — Driver de almacenamiento S3

Archivos: `package.json`/`package-lock.json` (`npm install --ignore-scripts --save-exact aws4fetch@1.0.20`, ya
auditado: MIT, sin dependencias ni scripts de instalación), `src/lib/services/storage/s3.ts` (nuevo),
`src/lib/services/storage/driver.ts`, `src/lib/services/storage.ts`, tests `src/lib/services/storage/s3.test.ts`
(unitario, `fetch` falso) y `src/lib/services/storage/s3.s3test.ts` (integración), script `"test:s3"` en
`package.json`: `node --disable-warning=MODULE_TYPELESS_PACKAGE_JSON --test "src/**/*.s3test.ts"`.

Contrato:
- `StorageDriver = "blob" | "local" | "s3"`. `resolveStorageDriver`: `STORAGE_DRIVER=s3` lo elige; el mensaje de error
  de valor desconocido nombra los tres. Sin `STORAGE_DRIVER` el comportamiento actual no cambia.
- `createS3StorageService({ env, fetch? })`: lee `S3_ENDPOINT` (obligatoria, `http(s)://`), `S3_BUCKET` (obligatoria),
  `S3_REGION` (por defecto `us-east-1`), `S3_ACCESS_KEY_ID` y `S3_SECRET_ACCESS_KEY` (obligatorias),
  `S3_FORCE_PATH_STYLE` (`1`/`true` ⇒ `endpoint/bucket/key`; si no, `bucket.endpoint/key`). Falta una obligatoria ⇒
  `Error` que nombra la variable **sin** mostrar su valor. Firma SigV4 con `AwsClient` de `aws4fetch`
  (`service: "s3"`). Claves pasan por `normalizeStorageKey` y cada segmento se codifica con `encodeURIComponent`.
- `putObject`: `PUT` con `content-type`; `keepExisting` ⇒ cabecera `If-None-Match: *`; respuesta 412 ⇒ se considera
  éxito (el objeto que ya estaba se conserva). Otro no-2xx ⇒ `Error` con el status (sin cuerpo de respuesta).
- `getObject` / `getObjectStream` / `headObject` / `deleteObject`: 404 ⇒ `StorageObjectNotFoundError` (get) o
  `exists:false` (head); `deleteObject` tolera 404. `bucketName` = `S3_BUCKET`. `contentLength`/`contentType`/`etag`
  desde cabeceras.
- `supportsDirectUploads` sigue siendo `true` solo para `blob` (con S3 el PDF va en el formulario, hasta 20 MB).
- Seguridad: el endpoint es del operador; nunca se construye desde datos de la petición.

Tests (`s3.test.ts`, escribir primero, deben fallar antes del código):
1. `resolveStorageDriver({STORAGE_DRIVER:"s3"}) === "s3"`; `"S3"` también; `"ftp"` lanza y el mensaje contiene `s3`.
2. Falta `S3_BUCKET` ⇒ lanza con mensaje que contiene `S3_BUCKET` y no contiene el valor de `S3_SECRET_ACCESS_KEY`.
3. Con `fetch` falso que registra las peticiones: `putObject({key:"a/b c.pdf", keepExisting:true})` con
   `S3_FORCE_PATH_STYLE=1` hace `PUT http://s3.test/bucket/a/b%20c.pdf`, lleva `if-none-match: *`, `authorization`
   que empieza con `AWS4-HMAC-SHA256`, y devuelve `{bucketName:"bucket", key:"a/b c.pdf"}`.
4. `fetch` falso responde 412 a un `putObject` con `keepExisting` ⇒ resuelve sin error.
5. `getObject` con 404 ⇒ rechaza con `StorageObjectNotFoundError`; `headObject` con 404 ⇒ `{exists:false}`;
   `deleteObject` con 404 ⇒ resuelve.
6. Clave `../x` ⇒ rechaza (vía `normalizeStorageKey`) sin llamar a `fetch`.

Test de integración (`s3.s3test.ts`): se salta (`test.skip` / `{ skip }`) si no hay `S3_TEST_ENDPOINT`. Crea un bucket
`signudoc-test-<uuid>` con `PUT` firmado, y comprueba: put + head + get (bytes idénticos) + stream (bytes idénticos);
segundo `putObject` con `keepExisting` y otro contenido ⇒ `getObject` devuelve el **primero**; `deleteObject` ⇒
`headObject.exists === false`. Credenciales de prueba `test`/`test` (SeaweedFS sin identidades acepta cualquiera).

Verificación:
```
source .superpowers/minimax/puente-hefesto/entorno-test.sh && $T src/lib/services/storage/*.test.ts && npm run test:s3
```
Esperado: `fail 0` en ambos, y el s3test con `pass` > 0 (no `skipped`).

## Tarea 2 — Tenants y llaves por tenant (con rotación)

Archivos: `db/migrations/20261127120000_tenants.sql`, `src/lib/tenants.ts` (nuevo), `src/lib/api-keys.ts`,
`src/lib/auth/api-key.ts` (si hace falta propagar), `src/lib/api/envelopes.ts` (`ApiActor`), `src/lib/api/route.ts`,
`scripts/tenants.ts` (CLI), ruta `src/app/api/v1/keys/rotate/route.ts`, `src/lib/api/openapi.ts`,
test `src/lib/tenants.dbtest.ts`.

Migración (exacta en lo esencial):
```sql
create table if not exists public.tenants (
  id text primary key,
  slug text not null unique check (slug ~ '^[a-z0-9][a-z0-9-]{1,38}[a-z0-9]$'),
  name text not null check (length(name) between 1 and 120),
  service_user_id text not null unique references public."user"(id) on delete restrict,
  created_at bigint not null,
  disabled_at bigint
);
alter table public.api_keys add column if not exists tenant_id text references public.tenants(id) on delete cascade;
create index if not exists api_keys_tenant_id_idx on public.api_keys (tenant_id);
```

Contrato:
- `createTenant({slug, name}, db?)` en una transacción: crea un `"user"` de servicio (rol `user`, `emailVerified`
  true, correo `tenant+<slug>@tenants.invalid`, nombre = `name`, **sin** fila en `account`, así no puede iniciar
  sesión), la fila `tenants`, y una primera llave `write` sin caducidad con `tenant_id`. Devuelve
  `{tenant, key}`; la llave en claro solo ahí. Slug inválido o repetido ⇒ `TenantError` 400/409.
- `disableTenant(slug)` pone `disabled_at`. `getTenantForUser(userId)`.
- `authenticateApiKey`: la consulta trae `k.tenant_id` y `t.disabled_at`. Una llave **con** tenant es válida si el
  tenant no está deshabilitado y `u.id = t.service_user_id` (no exige `role = 'admin'`); una llave **sin** tenant sigue
  exactamente como hoy. `ApiKeyPrincipal` agrega `tenant: { id: string; slug: string } | null`.
- `ApiActor` agrega `tenantId: string | null`; `handleApi` lo llena.
- `rotateTenantApiKey(principal)`: solo llaves de tenant (otra ⇒ `ApiKeyError` 403). En una transacción crea una llave
  nueva (mismo `scope`, `tenant_id`, `user_id`, nombre `"<nombre> (rotated)"` recortado a 80) y deja la que llamó con
  `expires_at = min(expires_at actual, now + 86400)`. Devuelve la nueva en claro una vez.
- `POST /api/v1/keys/rotate` (scope `write`) ⇒ `201 {object:"api_key", id, prefix, key, previousKeyExpiresAt}` con
  `cache-control: no-store`. Llave sin tenant ⇒ 403 `forbidden`.
- `scripts/tenants.ts`: `create <slug> <name…>` imprime slug, id y la llave (una vez, a stdout, nada más);
  `disable <slug>`. Usa `DATABASE_URL`. Se corre con `node --disable-warning=MODULE_TYPELESS_PACKAGE_JSON scripts/tenants.ts`.
- La web: el usuario de servicio no aparece como administrador ni puede crear llaves en Ajustes (es rol `user`).

Tests (`tenants.dbtest.ts`):
1. `createTenant` devuelve una llave que `authenticateApiKey` acepta, con `principal.tenant.slug` correcto y
   `principal.user.id === tenant.serviceUserId`.
2. Tras `disableTenant`, la misma llave ⇒ `authenticateApiKey` devuelve `null`.
3. Slug `"A_B"` ⇒ lanza `TenantError`; slug repetido ⇒ `TenantError` con status 409.
4. El usuario de servicio no tiene filas en `account` y su `role` es `user`.
5. Una llave de administrador sin tenant sigue autenticando y trae `tenant: null` (regresión).
6. `rotateTenantApiKey`: la nueva autentica; la vieja tiene `expires_at <= now+86400`; con `now` simulado
   `+86401` (`authenticateApiKey(vieja, db, now+86401)`) la vieja ⇒ `null` y la nueva sigue válida.
7. `rotateTenantApiKey` con principal sin tenant ⇒ `ApiKeyError` 403.

Verificación:
```
source .superpowers/minimax/puente-hefesto/entorno-test.sh && $T src/lib/tenants.dbtest.ts src/lib/api-keys.dbtest.ts src/lib/auth/api-key.dbtest.ts && $T src/lib/api/openapi.test.ts
```
Esperado: `fail 0`.

## Tarea 3 — Aislamiento de webhooks por tenant y endpoints del tenant

Archivos: `db/migrations/20261127121000_webhook_tenants.sql`, `src/lib/webhooks/outbox.ts`,
`src/lib/webhooks/endpoints.ts`, `src/lib/webhooks/log.ts`, `src/app/api/v1/webhook-deliveries/route.ts`, rutas nuevas
`src/app/api/v1/webhook-endpoints/route.ts` (GET, POST), `src/app/api/v1/webhook-endpoints/[id]/route.ts` (DELETE),
`src/app/api/v1/webhook-endpoints/[id]/rotate/route.ts` (POST), `src/lib/api/openapi.ts`, test
`src/lib/webhooks/tenant-webhooks.dbtest.ts`.

Migración: `alter table public.webhook_endpoints add column if not exists tenant_id text references public.tenants(id) on delete cascade;`
+ índice.

Contrato:
- `enqueueWebhookDeliveries`: el `INSERT … SELECT … FROM webhook_endpoints` agrega la condición
  ```sql
  AND (
    (webhook_endpoints.tenant_id IS NULL AND NOT EXISTS (
       SELECT 1 FROM tenants t JOIN envelopes e ON e.user_id = t.service_user_id WHERE e.id = $2))
    OR webhook_endpoints.tenant_id = (
       SELECT t.id FROM tenants t JOIN envelopes e ON e.user_id = t.service_user_id WHERE e.id = $2)
  )
  ```
  (sobre de tenant ⇒ solo endpoints de ese tenant; sobre normal ⇒ solo endpoints globales). Mantener `FOR KEY SHARE`.
- Funciones de endpoints con tenant: `createWebhookEndpoint`/`listWebhookEndpoints`/`getWebhookEndpoint`/
  `rotateWebhookSecret`/`deleteWebhookEndpoint` aceptan `tenantId: string | null`; con tenant filtran
  `tenant_id = $tenant` (con `null`, `tenant_id IS NULL`, para que Ajustes no vea ni toque los de tenants). Máximo
  **3** por tenant (el global sigue en 10). Un `id` de otro tenant ⇒ mismo error que inexistente (404).
- URL: se valida con `parseWebhookUrl` al registrar (https, sin privadas/loopback/link-local; es la función que ya usa
  Ajustes). Eventos con `parseWebhookEventTypes`.
- Rutas v1 (llave de tenant obligatoria; llave sin tenant ⇒ 403 `forbidden`): `GET` lista (sin secretos), `POST`
  `{url, events, description?}` ⇒ 201 con `secret` (`whsec_…`) una vez, `DELETE /{id}` ⇒ `{deleted:true}`,
  `POST /{id}/rotate` ⇒ 200 con el secreto nuevo (solape 24 h existente). Escrituras con scope `write`, `GET` con `read`.
  `no-store` en todas.
- `listApiWebhookDeliveries(query, tenantId, db)`: une `webhook_endpoints` y filtra `tenant_id = $tenant` (o
  `IS NULL` si la llave no tiene tenant). La ruta pasa `actor.tenantId`.

Tests (`tenant-webhooks.dbtest.ts`, dos tenants A y B creados con `createTenant`, un sobre de cada uno creado con
`createEnvelopeForApi` usando el actor de su llave — ver `src/lib/api/envelopes.dbtest.ts` para armar el PDF de prueba
con `pdf-lib` y el almacenamiento local temporal):
1. Endpoint de A y endpoint de B (URLs `https://a.example.com/h` y `https://b.example.com/h`; en el test
   `WEBHOOK_ALLOW_PRIVATE_URLS` no hace falta porque no se envía). `enqueueWebhookDeliveries` de un evento del sobre
   de A ⇒ existe entrega solo para el endpoint de A (0 filas para B).
2. Un endpoint global (tenant null) no recibe entregas de sobres de A; sí de un sobre de un admin normal.
3. `listApiWebhookDeliveries(…, tenantB)` no contiene ninguna entrega del sobre de A (IDOR cerrado);
   con `tenantA` sí.
4. `getWebhookEndpoint(idDeA, tenantB)` ⇒ null/404; `deleteWebhookEndpoint(idDeA, tenantB)` ⇒ error 404 y el endpoint
   de A sigue existiendo.
5. `createWebhookEndpoint` de un tenant con `http://x.example.com`, `https://127.0.0.1/`, `https://10.0.0.5/`,
   `https://169.254.169.254/` y `https://[::1]/` ⇒ los cinco rechazados.
6. Cuarto endpoint del mismo tenant ⇒ rechazado (máximo 3).
7. Regresión: `src/lib/webhooks/webhooks.dbtest.ts` completo sigue verde.

Verificación:
```
source .superpowers/minimax/puente-hefesto/entorno-test.sh && $T src/lib/webhooks/tenant-webhooks.dbtest.ts src/lib/webhooks/webhooks.dbtest.ts && $T src/lib/webhooks/*.test.ts src/lib/api/openapi.test.ts
```
Esperado: `fail 0`.

## Tarea 4 — Evidencia en `envelope.completed` y `GET /evidence`

Archivos: `src/lib/api/evidence.ts` (nuevo), `src/lib/webhooks/deliver.ts` (`buildWebhookPayload`),
`src/app/api/v1/envelopes/[id]/evidence/route.ts`, `src/lib/api/openapi.ts`, test `src/lib/api/evidence.dbtest.ts`.

Contrato:
- `getEnvelopeEvidence(envelopeId, ownerUserId | null, db)` ⇒ `null` si no existe o (con owner) no es suyo. Si no:
  ```ts
  {
    object: "envelope_evidence",
    envelopeId: string,
    signedPdf: { sha256: string; bytes: number; path: string } | null, // null si no está completado
    certificate: { path: string } | null,
    auditChain: { valid: boolean; headHash: string | null;
                  events: { sequence: number; type: string; createdAt: string; prevHash: string | null; rowHash: string | null }[] }
  }
  ```
  `signedPdf.sha256` se calcula sobre los bytes **guardados** del PDF firmado (leídos con el `StorageService`) y debe
  coincidir con lo que entrega `GET /api/v1/envelopes/{id}/files/signed`. `path` = las mismas rutas que
  `envelope.files` de la API. `valid` = `verifyAuditChain`. Los eventos **no** incluyen IP, user agent, correo, nombre
  ni metadata.
- `buildWebhookPayload`: si `eventType === "envelope.completed"`, agrega `data.evidence = getEnvelopeEvidence(id, null)`.
  El resto de eventos no cambia. El payload se congela en el primer intento como hoy.
- `GET /api/v1/envelopes/{id}/evidence` (read) ⇒ 200 con el objeto, 404 si no es del dueño de la llave.

Tests (`evidence.dbtest.ts`):
1. Sobre completado (seguir el camino de un test existente que completa un sobre; buscar en `src/lib/**/*.dbtest.ts`
   uno que llegue a `completed` y reutilizar sus ayudantes): `signedPdf.sha256` = SHA-256 de los bytes que devuelve
   el almacenamiento para el archivo firmado; `auditChain.valid === true`; `events.length >= 3`; ningún evento tiene
   claves distintas de las cinco del contrato.
2. Alterar `row_hash` de un evento con `UPDATE` ⇒ `valid === false`.
3. `getEnvelopeEvidence(id, otroUsuario)` ⇒ `null`.
4. `buildWebhookPayload` de una entrega `envelope.completed` ⇒ `data.evidence.signedPdf.sha256` igual al del punto 1;
   de una `signer.viewed` ⇒ sin `evidence`.
5. El JSON del payload no contiene el `email` del firmante dentro de `evidence` (`JSON.stringify(data.evidence)`
   no incluye el correo).

Verificación:
```
source .superpowers/minimax/puente-hefesto/entorno-test.sh && $T src/lib/api/evidence.dbtest.ts src/lib/webhooks/webhooks.dbtest.ts && $T src/lib/api/openapi.test.ts
```
Esperado: `fail 0`.

## Tarea 5 — OTP obligatorio y RUT cifrado para llaves de tenant

Archivos: `db/migrations/20261127122000_signer_national_ids.sql`, `src/lib/signer-national-id.ts` (nuevo),
`src/lib/api/envelopes.ts`, `src/lib/api/envelope-view.ts`, test `src/lib/signer-national-id.test.ts` y
`src/lib/api/tenant-envelopes.dbtest.ts`.

Migración:
```sql
create table if not exists public.signer_national_ids (
  signer_id text primary key references public.signers(id) on delete cascade,
  national_id_encrypted text not null,
  created_at bigint not null
);
```

Contrato:
- `normalizeChileanRut(value: string): string | null` — acepta `12.345.678-5`, `12345678-5`, `123456785`, `k`/`K`;
  devuelve `12345678-5` (sin puntos, DV en mayúscula) o `null` si el dígito verificador (módulo 11) no cuadra o el
  cuerpo no tiene 7–8 dígitos.
- `maskRut("12345678-5") === "12.345.***-5"`.
- `sealNationalId(rut, env)` / `openNationalId(value, env)` con `encryptPrivateKey`/`decryptPrivateKey` y
  `secretKeyFor("hefesto/signer-national-id/v1", env)`.
- `apiSignerSchema` agrega `nationalId: z.string().trim().max(20).optional()`; RUT inválido ⇒ 400
  `invalid_request` («nationalId is not a valid Chilean RUT»). Se acepta solo con llave de tenant (sin tenant ⇒ 400).
- En `createEnvelopeForApi`, con `actor.tenantId` no nulo: `requireEmailCode: true` para **todo** firmante (aunque el
  cliente mande `false`); después de `replaceDraftEnvelopeSigners`, por cada firmante con RUT se inserta
  `signer_national_ids` en la **misma transacción** (empatar por orden/`ref`).
- La vista de la API agrega al firmante `nationalIdMasked: string | null` (solo si hay fila); nunca el RUT completo ni
  el cifrado. Los webhooks reutilizan la vista: llevan solo el enmascarado (aceptable) — **no** agregar nada más.
- Teléfono: no se agrega ningún campo.

Tests:
- `signer-national-id.test.ts`: válidos `11.111.111-1`, `12.345.678-5`, `7.654.321-6`, `20.123.456-K` si es válido
  según módulo 11 (calcular en el test con una función de referencia independiente escrita en el propio test, no con
  la de producción); inválidos `12.345.678-9`, `1-9`, `abc`, `123456789012-3`. `maskRut`. `openNationalId(sealNationalId(x)) === x`;
  dos sellos del mismo RUT son distintos (IV aleatorio); con otro `BETTER_AUTH_SECRET` `openNationalId` ⇒ `null`.
- `tenant-envelopes.dbtest.ts`: con llave de tenant y firmante con `requireEmailCode:false` ⇒ en BD el firmante queda
  con verificación por correo exigida (leer la columna/tabla real que usa el repo; ver
  `src/lib/signer-email-code.dbtest.ts`); `nationalId` válido ⇒ fila en `signer_national_ids` cuyo
  `national_id_encrypted` **no contiene** el RUT en claro y la vista devuelve `nationalIdMasked`; RUT inválido ⇒
  error 400 y **no** queda sobre (todo o nada); tenant B no puede leer el sobre de A (`getApiEnvelope(userB, idA)` ⇒
  null) ni sus archivos/eventos/evidencia.

Verificación:
```
source .superpowers/minimax/puente-hefesto/entorno-test.sh && $T src/lib/signer-national-id.test.ts src/lib/api/tenant-envelopes.dbtest.ts src/lib/api/envelopes.dbtest.ts src/lib/signer-email-code.dbtest.ts
```
Esperado: `fail 0`.

## Tarea 6 — Imagen Docker, compose sin base y planificador

Archivos: `Dockerfile`, `.dockerignore`, `docker-compose.hefesto.yml`, `scripts/cron.mjs`. **No** tocar
`docker-compose.yml` (es el Postgres de desarrollo del upstream).

Contrato:
- `Dockerfile` multi-etapa sobre `node:24-bookworm-slim`: etapa `deps` (`npm ci --ignore-scripts`), etapa `build`
  (`NEXT_TELEMETRY_DISABLED=1 npm run build`), etapa final con `NODE_ENV=production`, `NEXT_TELEMETRY_DISABLED=1`,
  usuario `node` (no root), `EXPOSE 3000`, `HEALTHCHECK` con `node -e` contra `http://127.0.0.1:3000/` (sin curl), y
  `CMD ["sh","-c","node db/migrate.mjs && exec node_modules/.bin/next start -H 0.0.0.0 -p 3000"]`. Sin secretos en la
  imagen ni `ARG` de secretos.
- `.dockerignore`: `.git`, `node_modules`, `.next`, `.data`, `.env*` (pero no `.env.example`), `.superpowers`, `e2e`,
  `docs/images`.
- `docker-compose.hefesto.yml`: servicios `app` y `cron`, **ninguno** de base de datos ni S3. `env_file: app.env`
  (archivo no versionado), `environment: STORAGE_DRIVER: s3`. `app`: `read_only: true`, `tmpfs: [/tmp, /app/.next/cache]`,
  `cap_drop: [ALL]`, `security_opt: [no-new-privileges:true]`, `pids_limit`, `mem_limit`, puerto
  `127.0.0.1:${SIGNUDOC_PORT:-18010}:3000`. `cron`: misma imagen, `command: ["node","scripts/cron.mjs"]`, sin puertos.
- `scripts/cron.mjs` (sin dependencias): cada 5 min `GET ${CRON_TARGET_URL:-http://app:3000}/api/internal/webhooks` y a
  las 09:00 UTC `/api/internal/retention` (y `/api/internal/backup` solo si `BACKUP_BLOB_READ_WRITE_TOKEN` está
  definida), con `authorization: Bearer ${CRON_SECRET}`. Sin `CRON_SECRET` sale con código 1 y un mensaje que no
  imprime secretos. Registra solo ruta y status. Confirmar en `src/app/api/internal/*/route.ts` el método HTTP real
  que esperan y usar ese.

Verificación (construye y levanta contra Postgres/S3 **efímeros**, y limpia):
```
source .superpowers/minimax/puente-hefesto/entorno-test.sh && bash .superpowers/minimax/puente-hefesto/humo-docker.sh
```
`humo-docker.sh` lo escribe el constructor en esa ruta (archivo auxiliar permitido): `docker build -t hefesto-signudoc:test .`;
`docker run -d --name hefesto-signudoc-test-app --network host` con `DATABASE_URL` a una base nueva `signudoc_e2e_humo`
del contenedor `hefesto-signudoc-test-pg` (crearla con `docker exec … createdb`), `STORAGE_DRIVER=s3`,
`S3_ENDPOINT=$S3_TEST_ENDPOINT`, bucket de prueba creado antes, `S3_FORCE_PATH_STYLE=1`, credenciales `test`/`test`,
`BETTER_AUTH_SECRET` aleatorio (`openssl rand -hex 32`), `APP_URL=http://127.0.0.1:3999`, `PORT`/`-p 3999`
(sobrescribir el `CMD` con `-p 3999`), `EMAIL_DRIVER=capture`; espera hasta 90 s a que `curl -fsS
http://127.0.0.1:3999/api/v1/openapi.json` responda 200; imprime `HUMO_OK`; y **siempre** (trap) borra
`hefesto-signudoc-test-app` y la base `signudoc_e2e_humo`. Además `docker compose -f docker-compose.hefesto.yml config -q`
con un `app.env` vacío temporal. Esperado: `HUMO_OK` y salida 0.

## Tarea 7 — Documentación Hefesto

Archivos: `docs/hefesto/README.md`, `docs/hefesto/api-puente.md`, `docs/hefesto/ley-19799.md`,
`docs/hefesto/ley-21719.md`, `docs/hefesto/contabo.md`, y una sección corta al inicio de `README.md` que enlace a
`docs/hefesto/README.md` (sin borrar el README del upstream).

Contenido obligatorio:
- `README.md` de Hefesto: qué es el espejo, upstream y commit base, cómo actualizar desde upstream, cómo correr los
  tests con contenedores efímeros, y **tabla de todas las variables de entorno** que la app lee (sacarlas con
  `grep -rhoE "readEnv\(env, \"[A-Z0-9_]+\"|env\.[A-Z0-9_]{3,}|process\.env\.[A-Z0-9_]+" src db scripts next.config.ts | sort -u`
  y explicar cada una): nombre, obligatoria/opcional, para qué — **sin valores**. Incluir las nuevas `S3_*`,
  `STORAGE_DRIVER=s3`, `CRON_SECRET`, `CRON_TARGET_URL`, `SIGNUDOC_PORT`.
- `api-puente.md`: autenticación, rotación, cada ruta del puente y las existentes que usa el portal, con ejemplos
  `curl` contra `https://firma-staging.hefesto-studio.cl` y llave `$SIGNUDOC_API_KEY` (variable, nunca un valor),
  ejemplo de verificación de webhook (cabeceras, ventana 300 s, dedupe por `webhook-id`), objeto `evidence`, y por
  qué el PDF no viaja en el webhook (spec §5.3).
- `ley-19799.md`: el texto de la spec §6 tal cual en esencia: OTP + sello = **firma electrónica simple**; FEA exige
  prestador acreditado; no afirmar más de lo que el código hace (PAdES B-B con certificado autofirmado por defecto;
  B-T/B-LTA solo con TSA configurada; con `SEAL_P12_BASE64` de una CA, sello de la organización, que sigue sin ser
  firma del titular).
- `ley-21719.md`: datos de firmantes tratados (nombre, correo, RUT opcional cifrado, IP/UA en auditoría), no se recoge
  teléfono, base de licitud (ejecución de contrato, art. 13 b; tenant responsable, Hefesto encargado), retención
  (la que configura SignuDoc), riesgo residual (correo y nombre en claro), derechos ARCOP (vía el tenant).
- `contabo.md`: la propuesta de islas `firma` y `firma-datos` de la spec §5.6 con un bloque YAML de `islas_lista` al
  estilo de `~/Dev/personal/infra-contabo/docs/islas-hefesto-ejemplo.yml` (solo como propuesta, `PENDIENTE` donde falte
  un dato), secretos por `make isla-secretos`, staging igual en Contabo, y la advertencia: **nunca** los Postgres del
  Xeon (son municipales). Rutas públicas por túnel vs. solo VPN.

Verificación:
```
source .superpowers/minimax/puente-hefesto/entorno-test.sh && for f in README api-puente ley-19799 ley-21719 contabo; do test -s docs/hefesto/$f.md || exit 1; done && grep -q "S3_SECRET_ACCESS_KEY" docs/hefesto/README.md && grep -qi "firma electrónica simple" docs/hefesto/ley-19799.md && grep -qi "13" docs/hefesto/ley-21719.md && ! grep -rEn "sdk_[A-Za-z0-9_-]{43}|whsec_[A-Za-z0-9+/=]{20,}" docs/hefesto && echo DOCS_OK
```
Esperado: `DOCS_OK`.

## Verificación final

```
source .superpowers/minimax/puente-hefesto/entorno-test.sh && npm run typecheck && npm run lint && npm test && npm run test:db && npm run test:s3
```
Esperado: todo `fail 0` y salida 0 (línea base antes del cambio: 589 unitarios y 428 de base, todos verdes).
Más los escáneres de `verificar.sh final`.

## Fuera de alcance

- UI web de tenants (se administran por `scripts/tenants.ts`).
- Firma avanzada/cualificada propia o integración con un prestador chileno.
- Cambiar el núcleo de firma, sellado PAdES, OTP por correo o la cadena de auditoría existentes.
- Desplegar a Contabo o editar `~/Dev/personal/infra-contabo` (solo la propuesta en `docs/hefesto/contabo.md`).
- `docker-compose.yml`, `vercel.json`, `.github/workflows/*` del upstream.
- Actualizar dependencias existentes (los 7 avisos moderados de desarrollo quedan anotados, no se tocan).
- Cifrar correo y nombre del firmante.

PLAN_LISTO
