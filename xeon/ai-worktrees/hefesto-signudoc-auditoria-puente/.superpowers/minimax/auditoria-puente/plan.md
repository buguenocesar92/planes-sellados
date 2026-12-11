# Auditoría hefesto-signudoc: rotación de llaves de tenant (SIG-01) y evidencia del PDF firmado (SIG-02)

- Rama: `fix/auditoria-puente`, creada desde `origin/feature/puente-hefesto` @ `8f99bb9a107c6a183d7988b26ea09710cedb21f2`
  (único lugar donde vive el código propio de Hefesto; `origin/main` = `origin/develop` = upstream NYLLON-SOFTWARE @ `4719e6e`).
  La rama `feature/puente-hefesto` **no se toca**.
- Worktree: `/home/cesar/ai-worktrees/hefesto-signudoc-auditoria-puente`.
- Informe: `~/Dev/reports/personal/auditoria-hefesto-hefesto-signudoc-20261201.md`.
- Hallazgos que cubre: **SIG-01** (MEDIA) y **SIG-02** (MEDIA). Ambos confirmados en la base (ver Diagnóstico).
- Todo el código que se toca es **propio** (rama del puente). No se modifica código upstream: `signing.ts`,
  `verify.ts`, `security/logging.ts` y `services/storage/*` solo se leen o se importan.

## Preparación única (antes de la Tarea 1; no es verificación)

Node: el repo exige `"node": "24.x"` (`package.json:6-8`). El Node por omisión del Xeon es 22.23.4; existe
`~/.nvm/versions/node/v24.22.0`. Todos los comandos de este plan anteponen ese Node con `env PATH=...`.
No hay `node_modules` en el worktree.

```sh
cd /home/cesar/ai-worktrees/hefesto-signudoc-auditoria-puente
~/bin/carga-segura signudoc-npm -- env PATH="$HOME/.nvm/versions/node/v24.22.0/bin:$PATH" npm ci
# Postgres desechable propio de este carril (puerto 55437, libre al escribir el plan; imagen ya presente en el Xeon)
~/bin/carga-segura signudoc-pg -- docker run -d --rm --name signudoc-puente-pg \
  -e POSTGRES_USER=signudoc -e POSTGRES_PASSWORD=signudoc -e POSTGRES_DB=signudoc_e2e \
  -p 127.0.0.1:55437:5432 postgres:17-alpine
```

Los tests de base (`*.dbtest.ts`) abren `E2E_DATABASE_URL` (`src/lib/db/test-database.ts:46-58`, exige `e2e` en el
nombre) y aplican todas las migraciones solas. Es el mismo esquema que usa CI (`.github/workflows/ci.yml:67-73`).
Si el contenedor ya existe (`docker ps` lo muestra), se reutiliza. Al terminar todo: `docker stop signudoc-puente-pg`.

Abreviaturas usadas en los comandos (escribirlas literalmente, sin exportar nada):
- `NODE24` = `env PATH="$HOME/.nvm/versions/node/v24.22.0/bin:$PATH"`
- `PGE2E` = `E2E_DATABASE_URL=postgres://signudoc:signudoc@127.0.0.1:55437/signudoc_e2e`

(Los comandos de cada tarea van escritos completos, sin abreviaturas.)

## Diagnóstico

### SIG-01: una llave de tenant filtrada se auto-rota y deja fuera al dueño — CONFIRMADO

- `src/app/api/v1/keys/rotate/route.ts:10` exige solo alcance `write`; `:21-25` llama `rotateTenantApiKey` con la
  llave que llama como única credencial.
- `src/lib/api-keys.ts:660-748` (`rotateTenantApiKey`): `:683-701` bloquea la fila de la llave que llama;
  `:726-734` emite la llave nueva con `expiresAt: null` (`:728`), sin vencimiento; `:735-744` deja la llave que llamó
  con vencimiento `min(actual, now + 24 h)`. No pide ningún segundo factor.
- Consecuencia: quien roba la llave `write` del portal llama `POST /api/v1/keys/rotate`, recibe una llave eterna que
  solo él conoce y la del portal muere en 24 h. Puede repetirlo desde la llave nueva. Solo queda un `api_key_created`
  en la auditoría (`src/lib/api-keys.ts:630-646`).
- La propia doc lo reconoce y lo acepta: `docs/hefesto/api-puente.md:37-39` («rotarla no basta (quien la tenga también
  puede rotar)»). Spec: `docs/superpowers/specs/2026-11-27-puente-hefesto-design.md:85-86`.
- Alta de tenant: `src/lib/tenants.ts:72-139` (`createTenant`) crea la primera llave sin vencimiento (`:119-127`);
  CLI en `scripts/tenants.ts:25-29` (uso) y `:54-64` (imprime la llave). Tabla: `db/migrations/20261127120000_tenants.sql:15-22`.
- Tests existentes: `src/lib/tenants.dbtest.ts:137-168` (rotación) llama `rotateTenantApiKey(principal, database)`;
  `:170-195` (llave sin tenant → 403).
- `authenticateApiKey(presented, database, now)` (`src/lib/api-keys.ts:467-470`): el `now` va en tercera posición.

**Decisión de diseño (propuesta; cambia el contrato del puente → decisión de César, ver final):**
un **secreto de rotación por tenant** (`sdr_` + 32 bytes base64url), credencial de mayor rango que la llave:
- Lo entrega el operador por CLI una sola vez (en `create` y con el comando nuevo `rotation-secret <slug>`, que también
  sirve para reemitirlo si se filtra). Se guarda solo su SHA-256 en `tenants.rotation_secret_hash`.
- **No es una llave de API**: no autentica ninguna ruta. El portal lo guarda en su gestor de secretos y **fuera del
  entorno de ejecución** (lo lee solo el proceso de rotación), así que filtrar el `.env` o un log del portal no lo
  filtra.
- `POST /api/v1/keys/rotate` exige la llave `write` **y** la cabecera `X-Signudoc-Rotation-Secret`. Sin ella, mal, de
  otro tenant, o tenant sin secreto → `403`, con un aviso `warn` en el log (sin el valor presentado).
- Una rotación válida deja **todas** las demás llaves vivas del tenant (no solo la que llamó) con vencimiento
  `≤ now + 24 h`. Así, si alguien llegó a emitirse una llave (p. ej. con un secreto filtrado), la siguiente rotación
  legítima lo expulsa.
- El tenant nunca queda sin forma de rotar: si pierde el secreto, el operador lo reemite por CLI; la vía de emergencia
  inmediata sigue siendo `disable` del tenant o la revocación por un administrador.
- Tenants creados antes de la migración quedan con `rotation_secret_hash = null` → la rotación por API responde `403`
  hasta que el operador corra `rotation-secret <slug>`. La rama no está fusionada ni desplegada
  (`docs/hefesto/contabo.md` marca el despliegue PENDIENTE), así que en la práctica no hay tenants que migrar.

### SIG-02: la evidencia hashea lo que hay hoy en el almacenamiento, no lo que se firmó — CONFIRMADO

- `src/lib/api/evidence.ts:53-72` (`hashStoredPdf`) descarga el objeto y calcula su SHA-256; `:85-93` no selecciona
  `signed_pdf_sha256`; `:100-103` y `:146` publican ese hash recalculado como `signedPdf.sha256`.
- Upstream sí registra el hash de lo firmado al completar: `src/lib/signing.ts:3338-3362`
  (`signed_pdf_sha256 = $6` ← `artifacts.signedPdf.sha256`), columna creada en
  `db/migrations/20261113090000_signature_evidence.sql:16-17`, y `/verify` la usa (`src/lib/verify.ts:107,113`).
- El webhook `envelope.completed` lleva la misma evidencia: `src/lib/webhooks/deliver.ts:135-141`.
- La doc del puente la presenta como prueba: `docs/hefesto/api-puente.md:110-111` («SHA-256 de los bytes
  **guardados**») y `:121-125` (el portal comprueba el PDF contra ese hash). OpenAPI: `src/lib/api/openapi.ts:679-688`.
- Consecuencia: quien puede escribir en el bucket reemplaza el PDF firmado y tanto `GET /evidence` como el webhook
  publican el hash del archivo manipulado como si fuera lo firmado; el hash registrado, que delataría el cambio, no se
  consulta.
- Test existente que fija el comportamiento actual: `src/lib/api/evidence.dbtest.ts:185-213` (`deepEqual` de
  `signedPdf` con `{bytes, path, sha256}`); helper `createCompletedEnvelope` en `:77-167`.

**Arreglo:** `signedPdf.sha256` pasa a ser el hash **registrado al completar** (`envelopes.signed_pdf_sha256`); se
añaden `storedSha256` (hash del archivo guardado hoy, `null` si falta), `storedMatches` (`true`/`false`; `null` si no
hay hash registrado) y `recordedAtCompletion` (`false` solo en sobres completados antes de que existiera la columna:
entonces `sha256` cae al hash del archivo guardado, marcado como tal). Si `storedMatches === false` se escribe un
`warn` de seguridad (`category: "envelope_evidence_mismatch"`). Cambio **aditivo** en la respuesta: los campos
existentes se mantienen con el mismo tipo salvo `bytes`, que pasa a admitir `null` (archivo ausente).
SIG-06 (no descargar el PDF en cada llamada) **no** entra: se sigue descargando para calcular `storedSha256`.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón de diseño? **No.** SIG-01 es una comprobación más de credencial dentro de una función
transaccional que ya existe (un `if` y un `UPDATE` más ancho) y un par de funciones auxiliares de generación y hash
que copian las de la llave (`generateApiKey`/`hashApiKey`, `src/lib/api-keys.ts:110-117`). SIG-02 cambia qué valor se
devuelve y añade tres campos en una función de lectura. No hay variantes intercambiables (Strategy), ni cadena de
verificadores que crezca (Chain of Responsibility), ni construcción compleja (Builder): introducir cualquiera sería
abstracción sin segundo caso de uso.

## Reglas para el constructor (todas las tareas)

- TDD estricto: primero el test **copiado tal cual** de este plan; se registra en rojo con
  `bash $S/verificar.sh auditoria-puente <N> --rojo '<comando>'`; luego el código mínimo; luego el mismo comando en
  verde con `bash $S/verificar.sh auditoria-puente <N> '<comando>'`. (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.)
- Los tests de aceptación de este plan **no se editan** para hacerlos pasar. Los únicos tests existentes que se
  modifican son los que el plan dice explícitamente (Tarea 1: `tenants.dbtest.ts:137-168`; Tarea 3:
  `evidence.dbtest.ts:185-213`), y solo como indica.
- Todo lo pesado (npm, suites, typecheck, lint, docker) por `~/bin/carga-segura <nombre> -- <comando>`, **un trabajo a la
  vez**. No exportar variables `CARGA_*` ni subir cupos.
- No tocar `.env*`, `.githooks`, `package.json`, `package-lock.json`, workflows de `.github/`, ni el plan.
- No push, merge, rebase, cherry-pick ni cambio de rama. Nada de `git add -A`: commit con
  `git commit --only -- <rutas>`, mensaje en español, **sin** atribución a IA ni `Co-Authored-By`.
- No tocar código upstream (todo lo que no aparece en la lista de archivos de cada tarea).
- Nada de credenciales en código, tests ni logs: el secreto de rotación y las llaves **nunca** se escriben en un log
  (ni el valor presentado en un intento fallido).
- No agregar tipos nuevos a `systemAuditEventTypes` (`src/lib/services/system-audit.ts:20-61`): la tabla tiene un
  `check` de eventos en migraciones upstream.
- `next dev` reescribe `AGENTS.md`: si aparece modificado, no commitearlo.

## Tarea 1: secreto de rotación del tenant y rotación que lo exige (SIG-01, núcleo)

Archivos:
- nuevo `db/migrations/20261201120000_tenant_rotation_secret.sql`
- `src/lib/api-keys.ts`
- `src/lib/tenants.ts`
- `src/lib/tenants.dbtest.ts` (tests nuevos + ajuste del test existente de `:137-168`)

Migración (contenido exacto):

```sql
-- Rotation secret of a tenant of the Hefesto bridge (audit SIG-01, 2026-12-01).
--
-- A tenant's API key alone can no longer rotate itself: POST /api/v1/keys/rotate
-- also needs this secret, which the operator hands over once
-- (scripts/tenants.ts create / rotation-secret) and the tenant keeps out of its
-- app's runtime environment. Only its SHA-256 is stored. It is not an API key
-- and authenticates nothing else.
--
-- Null (a tenant created before this migration) means rotation through the API
-- is refused until the operator runs `scripts/tenants.ts rotation-secret <slug>`.

alter table public.tenants
  add column if not exists rotation_secret_hash text
    check (rotation_secret_hash is null or rotation_secret_hash ~ '^[0-9a-f]{64}$');
```

`src/lib/api-keys.ts` (contratos exactos):

```ts
/** Prefix of a tenant's rotation secret. Never accepted as an API key. */
export const ROTATION_SECRET_PREFIX = "sdr_";

/** A new rotation secret: the fixed prefix, then 32 random bytes. */
export function generateRotationSecret(): string; // `${ROTATION_SECRET_PREFIX}${randomBytes(32).toString("base64url")}`

/** What is stored of a rotation secret: its SHA-256, in hex. */
export function hashRotationSecret(secret: string): string;

export async function rotateTenantApiKey(
  principal: {
    apiKey: Pick<ApiKeyPrincipal["apiKey"], "id">;
    /** The tenant's rotation secret as presented; required. */
    rotationSecret?: string | null;
    tenant: { id: string } | null;
    user: Pick<ApiKeyPrincipal["user"], "email">;
  },
  database: DbPool = getDb(),
  now: number = nowInSeconds(),
): Promise<{ id: string; key: string; prefix: string; previousKeyExpiresAt: number }>;
```

Comportamiento de `rotateTenantApiKey`, en este orden y dentro de la misma transacción:
1. Sin tenant → `ApiKeyError(…, 403)` (como hoy, `:676-678`).
2. Bloquea la llave que llama (`SELECT … FOR UPDATE`, como hoy `:683-705`); si no existe → 403.
3. Lee `rotation_secret_hash` de `tenants WHERE id = $1` (`FOR UPDATE`). Rechaza con
   `ApiKeyError("Rotating a tenant key needs the tenant's rotation secret.", 403)` si el hash guardado es `null`, o el
   presentado es `undefined`/`null`/vacío, o `timingSafeEqual(Buffer.from(guardado), Buffer.from(hashRotationSecret(presentado)))`
   es falso (ambos son 64 caracteres hex; comparar longitudes antes para no lanzar). Antes de lanzar, escribe
   `logSecurityEvent("warn", { category: "api_key_rotate_denied", message: "Tenant key rotation refused: missing or wrong rotation secret.", metadata: { apiKeyId, tenantId } })`
   (importado de `./security/logging.ts`, función existente en `src/lib/security/logging.ts:83`). **Nunca** el valor presentado.
4. Límite de llaves activas: igual que hoy (`:707-724`).
5. Emite la llave nueva con `insertTenantApiKey` y `expiresAt: null` (igual que hoy).
6. Reemplaza el `UPDATE` de `:741-744` por uno que acota **todas** las demás llaves vivas del tenant:
   ```sql
   UPDATE api_keys SET expires_at = $1
   WHERE tenant_id = $2 AND id <> $3 AND revoked_at IS NULL
     AND (expires_at IS NULL OR expires_at > $1)
   ```
   con `$1 = now + ROTATED_KEY_OVERLAP_SECONDS`, `$2 = tenant.id`, `$3 = issued.id`. `previousKeyExpiresAt` se calcula
   como hoy (`:735-739`).

`src/lib/tenants.ts`:
- `createTenant` genera el secreto con `generateRotationSecret()`, guarda `hashRotationSecret(secret)` en la columna
  nueva en el mismo `INSERT INTO tenants` y devuelve `{ key, rotationSecret, tenant }`. `Tenant` y `TENANT_COLUMNS`
  **no** cambian (el hash no sale nunca de la base; el test de `:70-72` compara la forma de `Tenant`).
- Nueva:
  ```ts
  /**
   * Issues a new rotation secret for an enabled tenant, replacing the old one,
   * and returns it in the clear, the only time it is seen. Null when there is
   * no enabled tenant by that slug.
   */
  export async function issueTenantRotationSecret(
    slug: string,
    database: DbExecutor = getDb(),
  ): Promise<string | null>;
  ```
  `UPDATE tenants SET rotation_secret_hash = $2 WHERE slug = $1 AND disabled_at IS NULL`; si `rowCount > 0` escribe
  `logSecurityEvent("info", { category: "tenant_rotation_secret_issued", message: "A tenant's rotation secret was issued.", metadata: { slug } })`
  y devuelve el secreto; si no, `null`.

Ajuste del test existente `src/lib/tenants.dbtest.ts:137-168` («rotating a tenant key issues a new one and retires
the old within a day»): solo dos líneas cambian:
- `:138` → `const { key: oldKey, rotationSecret } = await newTenant();`
- `:144` → `const rotated = await rotateTenantApiKey({ ...principal, rotationSecret }, database);`

Imports a añadir en `src/lib/tenants.dbtest.ts`: `createHash` en la línea de `node:crypto`
(`import { createHash, randomUUID } from "node:crypto";`) e `issueTenantRotationSecret` en el import de `./tenants.ts`.

Tests de aceptación (añadir al final de `src/lib/tenants.dbtest.ts`, tal cual; modelo: los tests de `:137-195` del
mismo archivo):

```ts
test("a new tenant gets a rotation secret that is not an API key", async () => {
  const { rotationSecret, tenant } = await newTenant();

  assert.match(rotationSecret, /^sdr_[A-Za-z0-9_-]{43}$/);
  assert.equal(await authenticateApiKey(rotationSecret, database), null);

  const stored = await database.query<{ hash: string | null }>(
    `select rotation_secret_hash as hash from public.tenants where id = $1`,
    [tenant.id],
  );

  assert.equal(
    stored.rows[0]?.hash,
    createHash("sha256").update(rotationSecret).digest("hex"),
  );
});

test("a leaked key alone cannot rotate, so its holder is never locked out", async (t) => {
  const { key, tenant } = await newTenant();
  const stolen = await authenticateApiKey(key, database);

  assert.ok(stolen);

  const warn = t.mock.method(console, "warn", () => undefined);
  const wrongSecret = `sdr_${"A".repeat(43)}`;

  for (const rotationSecret of [undefined, null, "", "sdr_wrong", wrongSecret]) {
    await assert.rejects(
      rotateTenantApiKey({ ...stolen, rotationSecret }, database),
      (error: unknown) =>
        error instanceof ApiKeyError && error.statusCode === 403,
    );
  }

  const logged = warn.mock.calls
    .map((call) => call.arguments.map(String).join(" "))
    .join("\n");

  assert.ok(logged.includes("api_key_rotate_denied"));
  assert.ok(!logged.includes(wrongSecret));
  assert.ok(!logged.includes(key));

  // 25 h later the original key still works and no other key was issued.
  const later = Math.floor(Date.now() / 1000) + 25 * 3600;

  assert.ok(await authenticateApiKey(key, database, later));

  const keys = await database.query(
    `select 1 from public.api_keys where tenant_id = $1`,
    [tenant.id],
  );

  assert.equal(keys.rowCount, 1);
});

test("another tenant's rotation secret does not rotate this tenant", async () => {
  const a = await newTenant("a");
  const b = await newTenant("b");
  const principal = await authenticateApiKey(a.key, database);

  assert.ok(principal);
  await assert.rejects(
    rotateTenantApiKey(
      { ...principal, rotationSecret: b.rotationSecret },
      database,
    ),
    (error: unknown) =>
      error instanceof ApiKeyError && error.statusCode === 403,
  );
});

test("a tenant without a rotation secret cannot rotate by API", async () => {
  const { key, rotationSecret, tenant } = await newTenant();

  await database.query(
    `update public.tenants set rotation_secret_hash = null where id = $1`,
    [tenant.id],
  );

  const principal = await authenticateApiKey(key, database);

  assert.ok(principal);

  for (const presented of [rotationSecret, "", null]) {
    await assert.rejects(
      rotateTenantApiKey({ ...principal, rotationSecret: presented }, database),
      (error: unknown) =>
        error instanceof ApiKeyError && error.statusCode === 403,
    );
  }
});

test("rotating with the secret retires every other key of the tenant within a day", async () => {
  const { key, rotationSecret } = await newTenant();
  const holder = await authenticateApiKey(key, database);

  assert.ok(holder);

  // Someone rotated first (say, with a secret that leaked) and holds `first`,
  // a key with no end of its own.
  const first = await rotateTenantApiKey(
    { ...holder, rotationSecret },
    database,
  );
  const now = Math.floor(Date.now() / 1000);

  // The rightful holder rotates again from the original key.
  const second = await rotateTenantApiKey(
    { ...holder, rotationSecret },
    database,
  );
  const later = now + 86400 + 10;

  assert.equal(await authenticateApiKey(first.key, database, later), null);
  assert.equal(await authenticateApiKey(key, database, later), null);
  assert.ok(await authenticateApiKey(second.key, database, later));
});

test("the operator can reissue a rotation secret and the old one stops working", async () => {
  const { key, rotationSecret: oldSecret, tenant } = await newTenant();
  const fresh = await issueTenantRotationSecret(tenant.slug, database);

  assert.ok(fresh);
  assert.notEqual(fresh, oldSecret);

  const principal = await authenticateApiKey(key, database);

  assert.ok(principal);
  await assert.rejects(
    rotateTenantApiKey({ ...principal, rotationSecret: oldSecret }, database),
    (error: unknown) =>
      error instanceof ApiKeyError && error.statusCode === 403,
  );

  const rotated = await rotateTenantApiKey(
    { ...principal, rotationSecret: fresh },
    database,
  );

  assert.ok(await authenticateApiKey(rotated.key, database));
  assert.equal(
    await issueTenantRotationSecret(uniqueSlug("missing"), database),
    null,
  );

  await disableTenant(tenant.slug, database);
  assert.equal(await issueTenantRotationSecret(tenant.slug, database), null);
});
```

Comando de verificación (rojo antes del código, verde después):

```sh
~/bin/carga-segura signudoc-t1 -- env PATH="$HOME/.nvm/versions/node/v24.22.0/bin:$PATH" E2E_DATABASE_URL=postgres://signudoc:signudoc@127.0.0.1:55437/signudoc_e2e node --disable-warning=MODULE_TYPELESS_PACKAGE_JSON --test --test-concurrency=1 src/lib/tenants.dbtest.ts
```

Salida esperada en verde: `# fail 0`, 13 tests (`# pass 13`). En rojo falla por los imports inexistentes / columna.

Criterios de aceptación: los 6 tests nuevos y los 7 existentes en verde; ningún log contiene una llave ni un secreto;
la rotación sin secreto no crea filas en `api_keys`.

Commit:
`git commit --only -- db/migrations/20261201120000_tenant_rotation_secret.sql src/lib/api-keys.ts src/lib/tenants.ts src/lib/tenants.dbtest.ts -m "Rotación de llaves de tenant exige un secreto de rotación (SIG-01): una llave filtrada ya no puede auto-rotarse ni dejar fuera al dueño"`

## Tarea 2: ruta, CLI, OpenAPI y documentación de la rotación (SIG-01, superficie)

Depende de la Tarea 1.

Archivos:
- `src/app/api/v1/keys/rotate/route.ts`
- `scripts/tenants.ts`
- `src/lib/api/openapi.ts` (entrada `"/keys/rotate"`, `:847-887`)
- `src/lib/api/openapi.test.ts` (helper `dig` y tests nuevos)
- `docs/hefesto/api-puente.md` (sección «Rotación de la llave», `:26-39`)

Cambios:
- Ruta: pasar `rotationSecret: ctx.request.headers.get("x-signudoc-rotation-secret")` en el objeto que va a
  `rotateTenantApiKey` (`route.ts:21-25`; `ctx` ya trae `request`, `src/lib/api/route.ts:43-47`). Actualizar el
  comentario `:5-8`: la rotación exige además el secreto de rotación del tenant, y deja todas las demás llaves del
  tenant con a lo más un día de vida.
- CLI `scripts/tenants.ts`:
  - `create` imprime además `rotation-secret: <secreto>` (después de `key:`).
  - Comando nuevo `rotation-secret <slug>`: llama `issueTenantRotationSecret`; imprime `rotation-secret: <secreto>` y
    sale 0; si devuelve `null`, `console.error(\`No enabled tenant "${slug}".\`)` y sale 1.
  - `USAGE` y el comentario de cabecera (`:1-10`) añaden la línea
    `scripts/tenants.ts rotation-secret <slug>` y dicen que el secreto se muestra una vez, va al gestor de secretos y
    **no** al entorno de ejecución del portal. La validación de `command` acepta los tres comandos.
- OpenAPI `"/keys/rotate".post`: añadir
  ```ts
  parameters: [
    {
      description:
        "The tenant's rotation secret (sdr_…), handed over by the operator. Keep it out of the app's runtime environment. Without it, or with a wrong one, the rotation is refused with 403.",
      in: "header",
      name: "X-Signudoc-Rotation-Secret",
      required: true,
      schema: { type: "string" },
    },
  ],
  ```
  y en `summary`: `"Rotate a tenant key (tenant keys and the tenant's rotation secret only; 403 otherwise)"`. La
  descripción de `previousKeyExpiresAt` (`:863-864`) pasa a
  `"When the key that called stops working: at most 24 hours from now. Every other key of the tenant ends then too."`
- Doc `docs/hefesto/api-puente.md`, reemplazar `:26-39` por (texto exacto):

  ````md
  ### Rotación de la llave

  `POST /keys/rotate` (alcance `write`, solo llaves de tenant) exige además la cabecera
  `X-Signudoc-Rotation-Secret` con el **secreto de rotación** del tenant (`sdr_…`). Sin ella, con uno equivocado o de
  otro tenant, responde `403 forbidden`; una llave de administrador también recibe `403`.

  El secreto de rotación lo entrega el operador una sola vez (`scripts/tenants.ts create` o
  `scripts/tenants.ts rotation-secret <slug>`, que también lo reemite si se pierde o se filtra). **No** es una llave de
  API y no abre ninguna otra ruta. Se guarda en el gestor de secretos del portal y **fuera** del entorno de ejecución de
  la aplicación: solo lo lee el proceso que rota. Así, una llave filtrada (log, `.env`) no basta para rotar y dejar
  fuera al portal.

  Devuelve una llave nueva **una sola vez** con el mismo alcance. La llave que llamó **y todas las demás llaves vivas
  del tenant** siguen sirviendo como máximo 24 h (`previousKeyExpiresAt`), para desplegar sin corte.

  ```sh
  curl -fsS -X POST "$BASE/keys/rotate" -H "Authorization: Bearer $SIGNUDOC_API_KEY" \
    -H "X-Signudoc-Rotation-Secret: $SIGNUDOC_ROTATION_SECRET"
  # 201 {"object":"api_key","id":"…","prefix":"sdk_…","key":"sdk_…","previousKeyExpiresAt":"2026-…Z"}
  ```

  Guardar `key` directo en el gestor de secretos del portal y redesplegar dentro de las 24 h. Si una llave se filtró,
  rotar con el secreto la deja sin efecto en 24 h; para cortarla **ya**, un administrador la revoca en Ajustes o se
  deshabilita el tenant. Si el que se filtró es el secreto de rotación, el operador lo reemite
  (`rotation-secret <slug>`) y después se rota.

  **Cambio de contrato (1-dic-2026, auditoría SIG-01):** antes bastaba la llave. Un tenant creado antes de esta
  versión no tiene secreto: su rotación por API responde `403` hasta que el operador corra `rotation-secret <slug>`.
  ````

Tests de aceptación (añadir a `src/lib/api/openapi.test.ts`, tal cual; modelo: el test de `:35-60` del mismo archivo,
que ya lee los `route.ts` de `V1_DIR`). `readFile` se importa de `node:fs/promises` junto a `readdir` en la línea 2
(`import { readdir, readFile } from "node:fs/promises";`); si el test existente de `:35` sigue importándolo
dinámicamente, se deja como está.

```ts
/** Walks plain objects by key; undefined as soon as a key is missing. */
function dig(value: unknown, ...keys: string[]): unknown {
  return keys.reduce<unknown>(
    (node, key) =>
      node !== null && typeof node === "object"
        ? (node as Record<string, unknown>)[key]
        : undefined,
    value,
  );
}

test("rotating a tenant key documents the required rotation secret header", () => {
  const document = buildOpenApiDocument("https://sign.example.com/api/v1");
  const parameters = dig(
    document,
    "paths",
    "/keys/rotate",
    "post",
    "parameters",
  ) as { in: string; name: string; required: boolean }[] | undefined;
  const header = parameters?.find(
    (parameter) => parameter.name === "X-Signudoc-Rotation-Secret",
  );

  assert.deepEqual(
    { in: header?.in, required: header?.required },
    { in: "header", required: true },
  );
});

test("the key rotation route passes the rotation secret header on", async () => {
  const source = await readFile(
    path.join(V1_DIR, "keys/rotate/route.ts"),
    "utf8",
  );

  assert.match(source, /headers\.get\(\s*"x-signudoc-rotation-secret"\s*\)/);
});
```

Comandos de verificación (en este orden; los dos registrados con `verificar.sh … 2`):

```sh
~/bin/carga-segura signudoc-t2 -- env PATH="$HOME/.nvm/versions/node/v24.22.0/bin:$PATH" node --disable-warning=MODULE_TYPELESS_PACKAGE_JSON --test src/lib/api/openapi.test.ts
~/bin/carga-segura signudoc-t2-tc -- env PATH="$HOME/.nvm/versions/node/v24.22.0/bin:$PATH" npm run typecheck
```

Esperado: `# fail 0` en el primero (los dos tests nuevos rojos antes del cambio); `typecheck` sale 0.

Criterios: la ruta pasa la cabecera; la CLI imprime el secreto solo por stdout y una sola vez; nada lo escribe en un
log; la doc declara el cambio de contrato.

Commit:
`git commit --only -- src/app/api/v1/keys/rotate/route.ts scripts/tenants.ts src/lib/api/openapi.ts src/lib/api/openapi.test.ts docs/hefesto/api-puente.md -m "Puente: la rotación por API pide X-Signudoc-Rotation-Secret, CLI rotation-secret y doc del cambio de contrato (SIG-01)"`

## Tarea 3: la evidencia publica el hash registrado al firmar y marca el archivo cambiado (SIG-02, núcleo)

Independiente de las Tareas 1–2.

Archivos:
- `src/lib/api/evidence.ts`
- `src/lib/api/evidence.dbtest.ts` (ajuste del test de `:185-213` + tests nuevos)

Contrato nuevo:

```ts
export type EnvelopeEvidence = {
  // auditChain, certificate, envelopeId, object: sin cambios
  signedPdf: {
    /** Size of the file stored now; null when it is missing. */
    bytes: number | null;
    path: string;
    /** True when sha256 is the hash recorded when the envelope completed. */
    recordedAtCompletion: boolean;
    /** The hash recorded at completion (envelopes.signed_pdf_sha256); the stored file's only for envelopes completed before hashes were recorded. */
    sha256: string;
    /** Whether the stored file still has the recorded hash; null when nothing was recorded. */
    storedMatches: boolean | null;
    /** SHA-256 of the file stored now; null when it is missing. */
    storedSha256: string | null;
  } | null;
};
```

Comportamiento de `getEnvelopeEvidence`:
- El `SELECT` (`:85-93`) añade `signed_pdf_sha256 AS "signedPdfSha256"` (y `EnvelopeRow` el campo `string | null`).
- Solo si `status === "completed"` y hay `signedPdfKey` (como hoy): `stored = await hashStoredPdf(...)`,
  `recorded = envelope.signedPdfSha256`.
  - `recorded === null && stored === null` → `signedPdf: null`.
  - si no: `sha256 = recorded ?? stored.sha256`, `recordedAtCompletion = recorded !== null`,
    `storedSha256 = stored?.sha256 ?? null`, `bytes = stored?.bytes ?? null`,
    `storedMatches = recorded === null ? null : stored?.sha256 === recorded`.
  - Si `storedMatches === false`: `logSecurityEvent("warn", { category: "envelope_evidence_mismatch", message: "The stored signed PDF no longer has the hash recorded when the envelope completed.", metadata: { envelopeId } })`
    (de `../security/logging.ts`). Sin nombres, correos ni hashes en el log.
- Actualizar el comentario de cabecera `:17-25`: el hash es el registrado al completar, no el del archivo guardado.
- `hashStoredPdf` se mantiene (SIG-06 fuera de alcance).

Ajuste del test existente `src/lib/api/evidence.dbtest.ts:185-213`: el `assert.deepEqual(evidence.signedPdf, {...})`
de `:195-199` pasa a ser exactamente:

```ts
  assert.deepEqual(evidence.signedPdf, {
    bytes: stored.bytes,
    path: `/api/v1/envelopes/${envelopeId}/files/signed`,
    recordedAtCompletion: true,
    sha256: stored.sha256,
    storedMatches: true,
    storedSha256: stored.sha256,
  });
```

Tests de aceptación (añadir al final de `src/lib/api/evidence.dbtest.ts`, tal cual; modelo y helpers:
`createCompletedEnvelope` `:77-167`, `storedSignedPdfSha256` `:169-183`, y el test de webhook `:242-271`):

```ts
async function recordedSignedPdf(envelopeId: string) {
  const row = await database.query<{ key: string; sha256: string | null }>(
    `select signed_pdf_key as key, signed_pdf_sha256 as sha256 from envelopes where id = $1`,
    [envelopeId],
  );

  assert.ok(row.rows[0]);

  return row.rows[0];
}

test("a swapped signed PDF keeps the recorded hash as evidence and is flagged", async (t) => {
  const { envelopeId, userId } = await createCompletedEnvelope();
  const recorded = await recordedSignedPdf(envelopeId);

  assert.match(recorded.sha256 ?? "", /^[0-9a-f]{64}$/);

  const forged = new TextEncoder().encode("%PDF-1.7\n% not what was signed\n");

  await storageService.putObject({
    body: forged,
    contentType: "application/pdf",
    key: recorded.key,
  });

  const warn = t.mock.method(console, "warn", () => undefined);
  const evidence = await getEnvelopeEvidence(envelopeId, userId, database);

  assert.deepEqual(evidence?.signedPdf, {
    bytes: forged.byteLength,
    path: `/api/v1/envelopes/${envelopeId}/files/signed`,
    recordedAtCompletion: true,
    sha256: recorded.sha256,
    storedMatches: false,
    storedSha256: createHash("sha256").update(forged).digest("hex"),
  });

  const logged = warn.mock.calls
    .map((call) => call.arguments.map(String).join(" "))
    .join("\n");

  assert.ok(logged.includes("envelope_evidence_mismatch"));
  assert.ok(logged.includes(envelopeId));

  const completed = await buildWebhookPayload(
    {
      auditCreatedAt: null,
      auditMetadata: null,
      createdAt: Math.floor(Date.now() / 1000),
      envelopeId,
      eventType: "envelope.completed",
      signerId: null,
    },
    database,
  );
  const sent = completed?.data.evidence as
    | { signedPdf: { sha256: string; storedMatches: boolean | null } | null }
    | undefined;

  assert.equal(sent?.signedPdf?.sha256, recorded.sha256);
  assert.equal(sent?.signedPdf?.storedMatches, false);
});

test("a missing signed PDF still reports the recorded hash, as not matching", async () => {
  const { envelopeId, userId } = await createCompletedEnvelope();
  const recorded = await recordedSignedPdf(envelopeId);

  await storageService.deleteObject(recorded.key);

  const evidence = await getEnvelopeEvidence(envelopeId, userId, database);

  assert.deepEqual(evidence?.signedPdf, {
    bytes: null,
    path: `/api/v1/envelopes/${envelopeId}/files/signed`,
    recordedAtCompletion: true,
    sha256: recorded.sha256,
    storedMatches: false,
    storedSha256: null,
  });
});

test("an envelope completed before hashes were recorded falls back to the stored file, marked as such", async () => {
  const { envelopeId, userId } = await createCompletedEnvelope();

  await database.query(
    `update envelopes set signed_pdf_sha256 = null where id = $1`,
    [envelopeId],
  );

  const stored = await storedSignedPdfSha256(userId, envelopeId);
  const evidence = await getEnvelopeEvidence(envelopeId, userId, database);

  assert.deepEqual(evidence?.signedPdf, {
    bytes: stored.bytes,
    path: `/api/v1/envelopes/${envelopeId}/files/signed`,
    recordedAtCompletion: false,
    sha256: stored.sha256,
    storedMatches: null,
    storedSha256: stored.sha256,
  });
});
```

Nota para el constructor: `buildWebhookPayload` usa el almacenamiento por omisión, que en este archivo apunta al mismo
directorio local (`:47-53`). `deleteObject` existe en la interfaz (`src/lib/services/storage/types.ts:34`) y el driver
local lo implementa (`local.ts:153`).

Comando de verificación (rojo antes, verde después):

```sh
~/bin/carga-segura signudoc-t3 -- env PATH="$HOME/.nvm/versions/node/v24.22.0/bin:$PATH" E2E_DATABASE_URL=postgres://signudoc:signudoc@127.0.0.1:55437/signudoc_e2e node --disable-warning=MODULE_TYPELESS_PACKAGE_JSON --test --test-concurrency=1 src/lib/api/evidence.dbtest.ts
```

Esperado en verde: `# fail 0`, `# pass 7`.

Criterios: `sha256` nunca toma el hash del archivo cuando hay hash registrado; el webhook `envelope.completed` lleva lo
mismo; el log de discrepancia no lleva datos personales.

Commit:
`git commit --only -- src/lib/api/evidence.ts src/lib/api/evidence.dbtest.ts -m "Evidencia del sobre usa el hash registrado al firmar y marca si el PDF guardado cambió (SIG-02)"`

## Tarea 4: OpenAPI y documentación de la evidencia (SIG-02, superficie)

Depende de la Tarea 3 y del helper `dig` de la Tarea 2.

Archivos:
- `src/lib/api/openapi.ts` (`signedPdf` de `"/envelopes/{id}/evidence"`, `:679-688`)
- `src/lib/api/openapi.test.ts`
- `docs/hefesto/api-puente.md` (sección «Evidencia», ejemplo `:84-106`, viñetas `:110-111` y `:121-125`)

OpenAPI, `signedPdf` exacto:

```ts
signedPdf: {
  description:
    "The signed PDF. sha256 is the hash recorded when the envelope completed (the one /verify knows), unless recordedAtCompletion is false (envelopes completed before hashes were recorded), when it is the stored file's. storedSha256 is the hash of the file stored now and storedMatches says whether it still agrees (null when nothing was recorded). Null until completed.",
  properties: {
    bytes: { type: ["integer", "null"] },
    path: { type: "string" },
    recordedAtCompletion: { type: "boolean" },
    sha256: { type: "string" },
    storedMatches: { type: ["boolean", "null"] },
    storedSha256: { type: ["string", "null"] },
  },
  required: [
    "sha256",
    "recordedAtCompletion",
    "storedSha256",
    "storedMatches",
    "bytes",
    "path",
  ],
  type: ["object", "null"],
},
```

Doc `docs/hefesto/api-puente.md`:
- En el JSON de ejemplo, `signedPdf` pasa a:
  ```json
  "signedPdf": {
    "sha256": "<hex registrado al completar>",
    "recordedAtCompletion": true,
    "storedSha256": "<hex del archivo guardado hoy>",
    "storedMatches": true,
    "bytes": 48213,
    "path": "/api/v1/envelopes/…/files/signed"
  },
  ```
- La viñeta de `:110-111` se reemplaza por:
  `- \`signedPdf.sha256\` es el SHA-256 **registrado cuando el sobre se completó** (el mismo que conoce \`/verify\`), no
  el del archivo que hay hoy en el almacenamiento. \`storedSha256\` es el del archivo guardado ahora y
  \`storedMatches\` dice si siguen coincidiendo: \`false\` significa que el PDF guardado cambió o falta, y el portal
  debe tratarlo como incidente (no reemplazar su copia). \`recordedAtCompletion: false\` solo aparece en sobres
  completados antes de que se registrara el hash: ahí \`sha256\` es el del archivo guardado y \`storedMatches\` es
  \`null\`. \`signedPdf\` es \`null\` hasta que el sobre se completa.`
- En `:121-125` (por qué el PDF no viaja en el webhook), la última frase pasa a decir que el portal comprueba que el
  SHA-256 del PDF descargado coincide con `data.evidence.signedPdf.sha256` **y** que `storedMatches` es `true`.

Test de aceptación (añadir a `src/lib/api/openapi.test.ts`, tal cual):

```ts
test("the evidence schema says which hash was recorded and whether the stored file matches", () => {
  const document = buildOpenApiDocument("https://sign.example.com/api/v1");
  const signedPdf = dig(
    document,
    "paths",
    "/envelopes/{id}/evidence",
    "get",
    "responses",
    "200",
    "content",
    "application/json",
    "schema",
    "properties",
    "signedPdf",
  );
  const expected = [
    "bytes",
    "path",
    "recordedAtCompletion",
    "sha256",
    "storedMatches",
    "storedSha256",
  ];

  assert.deepEqual(
    Object.keys((dig(signedPdf, "properties") ?? {}) as object).sort(),
    expected,
  );
  assert.deepEqual(
    [...((dig(signedPdf, "required") ?? []) as string[])].sort(),
    expected,
  );
});
```

Comandos de verificación (registrados con `verificar.sh … 4`):

```sh
~/bin/carga-segura signudoc-t4 -- env PATH="$HOME/.nvm/versions/node/v24.22.0/bin:$PATH" node --disable-warning=MODULE_TYPELESS_PACKAGE_JSON --test src/lib/api/openapi.test.ts
~/bin/carga-segura signudoc-t4-tc -- env PATH="$HOME/.nvm/versions/node/v24.22.0/bin:$PATH" npm run typecheck
```

Esperado: `# fail 0`; `typecheck` sale 0.

Commit:
`git commit --only -- src/lib/api/openapi.ts src/lib/api/openapi.test.ts docs/hefesto/api-puente.md -m "OpenAPI y doc del puente: la evidencia distingue hash registrado y archivo guardado (SIG-02)"`

## Verificación final

Registrar cada uno con `bash $S/verificar.sh auditoria-puente final '<comando>'`, uno a la vez:

```sh
~/bin/carga-segura signudoc-final-unit -- env PATH="$HOME/.nvm/versions/node/v24.22.0/bin:$PATH" npm test
~/bin/carga-segura signudoc-final-db -- env PATH="$HOME/.nvm/versions/node/v24.22.0/bin:$PATH" E2E_DATABASE_URL=postgres://signudoc:signudoc@127.0.0.1:55437/signudoc_e2e npm run test:db
~/bin/carga-segura signudoc-final-tc -- env PATH="$HOME/.nvm/versions/node/v24.22.0/bin:$PATH" npm run typecheck
~/bin/carga-segura signudoc-final-lint -- env PATH="$HOME/.nvm/versions/node/v24.22.0/bin:$PATH" npm run lint
~/bin/carga-segura signudoc-final-fmt -- env PATH="$HOME/.nvm/versions/node/v24.22.0/bin:$PATH" npx prettier --check db/migrations/20261201120000_tenant_rotation_secret.sql src/lib/api-keys.ts src/lib/tenants.ts src/lib/tenants.dbtest.ts src/app/api/v1/keys/rotate/route.ts scripts/tenants.ts src/lib/api/openapi.ts src/lib/api/openapi.test.ts src/lib/api/evidence.ts src/lib/api/evidence.dbtest.ts docs/hefesto/api-puente.md
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
```

Son los mismos pasos que CI (`.github/workflows/ci.yml:26-27` typecheck/lint; `:67-73` `test:db` con
`E2E_DATABASE_URL`). Si prettier no reconoce `.sql`, quitar ese archivo de la lista (no es un fallo). `npm run test:db`
corre toda la suite de base en serie; si falla un test **ajeno** a los archivos de este plan, no se toca: se anota
su nombre y el error en `.superpowers/minimax/auditoria-puente/bloqueo.md` y se sigue.

Al terminar: `docker stop signudoc-puente-pg`.

## Fuera de alcance

- SIG-03 (foco en la página de firma, código upstream), SIG-04 (máscara del RUT), SIG-05 (rangos SSRF upstream),
  SIG-06 (no descargar el PDF en cada `GET /evidence`), SIG-07 (timeout/redirect del driver S3), SIG-08 (idioma), y
  todo el apartado «Por confirmar» del informe.
- La rotación del secreto de webhook por llave (`POST /webhook-endpoints/{id}/rotate`): mismo patrón de «la llave basta»,
  pero quien tiene la llave ya puede registrar sus propios endpoints; no se toca aquí.
- Avisos fuera de banda (Telegram/correo) en cada rotación o discrepancia de evidencia: solo log `warn`; el canal lo
  decide César.
- Tipos nuevos de auditoría de sistema, panel web para tenants, cambios en `docs/superpowers/specs/*` (histórico) o en
  `docs/hefesto/README.md`.
- Cualquier cambio en código upstream, `package.json`, lockfile o workflows.
- Push, PR y merge (los decide el orquestador).

PLAN_LISTO
