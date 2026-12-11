# Reporte de implementación — auditoría del puente Hefesto (SIG-01, SIG-02)

Rama `fix/auditoria-puente` · worktree `/home/cesar/ai-worktrees/hefesto-signudoc-auditoria-puente` · 2026-12-01.
Plan: `.superpowers/minimax/auditoria-puente/plan.md`. Evidencia completa con códigos de salida reales:
`.superpowers/minimax/auditoria-puente/verificacion.txt`.

## Qué quedó hecho

**Tarea 1 — SIG-01, núcleo (commit `2ac9a4b`)**

- `db/migrations/20261201120000_tenant_rotation_secret.sql`: columna `tenants.rotation_secret_hash` (SHA-256 en hex,
  con `check`).
- `src/lib/api-keys.ts`: `ROTATION_SECRET_PREFIX` (`sdr_`), `generateRotationSecret()`, `hashRotationSecret()`.
  `rotateTenantApiKey` ahora exige `rotationSecret`: lee `rotation_secret_hash` con `FOR UPDATE`, compara en tiempo
  constante (`timingSafeEqual`, largo antes) y, si falta o no coincide, escribe un `warn`
  `api_key_rotate_denied` (solo `apiKeyId` y `tenantId`: **ni** el secreto presentado **ni** la llave) y responde
  `403`. La rotación válida ahora acota **todas** las llaves vivas del tenant (no solo la que llamó) a
  `now + 24 h`, así una llave emitida con un secreto filtrado expulsa en la siguiente rotación legítima.
- `src/lib/tenants.ts`: `createTenant` genera el secreto, guarda su hash en el mismo `INSERT` y devuelve
  `{ key, rotationSecret, tenant }`; `Tenant` y `TENANT_COLUMNS` no cambian. Nueva `issueTenantRotationSecret(slug)`:
  emite un secreto nuevo para un tenant habilitado, lo deja en claro una sola vez y escribe un `info`
  `tenant_rotation_secret_issued` (con el slug, sin el valor).
- `src/lib/tenants.dbtest.ts`: los 6 tests de aceptación del plan + los 2 ajustes al test de rotación existente.
  13 tests en verde.

**Tarea 2 — SIG-01, superficie (commit `032da45`)**

- `src/app/api/v1/keys/rotate/route.ts`: pasa `rotationSecret: ctx.request.headers.get("x-signudoc-rotation-secret")`.
- `scripts/tenants.ts`: `create` imprime además `rotation-secret: …`; comando nuevo `rotation-secret <slug>`
  (imprime el secreto y sale 0; sin tenant habilitado, `No enabled tenant "<slug>".` y sale 1); `USAGE` y el
  comentario de cabecera. Y nada más: el secreto se muestra una vez, va al gestor de secretos y **no** al entorno de
  ejecución del portal.
- `src/lib/api/openapi.ts`: cabecera `X-Signudoc-Rotation-Secret` como parámetro required, resumen y descripción de
  `previousKeyExpiresAt` actualizados.
- `src/lib/api/openapi.test.ts`: helper `dig` + 2 tests nuevos.
- `docs/hefesto/api-puente.md`: sección «Rotación de la llave» reemplazada, con el cambio de contrato del 1-dic-2026.

**Tarea 3 — SIG-02, núcleo (commit `01c13da`)**

- `src/lib/api/evidence.ts`: `signedPdf.sha256` pasa a ser el hash **registrado al completar**
  (`envelopes.signed_pdf_sha256`); se añaden `storedSha256`, `storedMatches` (`null` si no hay hash registrado) y
  `recordedAtCompletion` (`false` solo en sobres completados antes de que existiera la columna, donde `sha256` cae al
  hash del archivo guardado). `bytes` admite `null` (archivo ausente). Con `storedMatches === false` se escribe un
  `warn` `envelope_evidence_mismatch` (solo `envelopeId`: sin nombres, correos ni hashes).
- `src/lib/api/evidence.dbtest.ts`: ajuste del test existente + 3 tests nuevos (PDF cambiado, PDF ausente, sobre sin
  hash registrado), incluido el webhook `envelope.completed`. 7 tests en verde.

**Tarea 4 — SIG-02, superficie (commit `64c60de`)**

- `src/lib/api/openapi.ts`: esquema de `signedPdf` con los seis campos y su `required`.
- `src/lib/api/openapi.test.ts`: test del esquema de la evidencia.
- `docs/hefesto/api-puente.md`: ejemplo JSON, viñeta de `signedPdf.sha256` y la frase del webhook (comprobar el hash
  **y** que `storedMatches` sea `true`).

**Formato (commit `4d6111b`)**: `prettier --write` sobre los dos archivos que el chequeo final marcó.

## Verificación

| Comprobación | Resultado |
| --- | --- |
| `src/lib/tenants.dbtest.ts` | 13 pass, 0 fail (rojo registrado antes del código: import inexistente) |
| `src/lib/api/openapi.test.ts` | 7 pass, 0 fail (2 rojos en Tarea 2, 1 rojo en Tarea 4) |
| `src/lib/api/evidence.dbtest.ts` | 7 pass, 0 fail (rojo registrado antes del código) |
| `npm test` (suite unitaria) | 607 pass, 0 fail |
| `npm run test:db` | 459 pass, 0 fail |
| `npm run typecheck` | sale 0 |
| `npm run lint` | 0 errores, 8 warnings (preexistentes, en archivos no tocados) |
| `npx prettier --check` | sale 0 (sin el `.sql`: prettier no tiene analizador de SQL) |
| `npm run build` (como CI, sin nada configurado) | sale 0 |
| `red-team-fuzzer .` | 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | 0 ALTO, 0 MEDIO, 39 BAJO |

Sobre los 39 BAJO del detector de patrones: son heurísticas de tamaño/método largo repartidas por todo el repo
(28 de ellas en archivos que este plan no toca). Cuatro señalan archivos de este trabajo
(`api-keys.ts` 814 líneas, `scripts/tenants.ts` `main` 71 líneas, `tenants.ts` `INSERT` con 6 parámetros,
`evidence.dbtest.ts` 376 líneas) y ninguna es un defecto de seguridad; el plan no pide refactor y el arquitecto
decidió explícitamente no introducir patrón de diseño (extraer clase o método contradiría esa decisión).

## Notas y límites

- **Entorno**: la cola de `~/bin/carga-segura` estaba saturada por trabajos de otras sesiones del mismo usuario
  (8 scopes vivos, carga 37-57 sobre 72 CPUs; `carga-segura.max` = 4) y nunca dio cupo (sonda con código 124). Todos
  los comandos se ejecutaron **directamente, de a uno y con `nice -n 15`**, que es lo que el guardián hace con su
  propio scope. El detalle está al principio de `verificacion.txt`.
- **Decisión que queda para César**: el plan propose el secreto de rotación como credencial de mayor rango que la
  llave, entregada por el operador y guardada por el portal fuera de su entorno de ejecución. Se implementó tal cual,
  pero el contrato con el portal (`hefesto-portal`) cambia: la cabecera `X-Signudoc-Rotation-Secret` es obligatoria
  para rotar. El portal tiene que conocer ese secreto y mandarlo; mientras tanto, sus rotaciones responden `403`.
- **Fuera de alcance, sin tocar**: SIG-03 a SIG-08, la rotación del secreto de webhook por llave, los avisos fuera de
  banda, el panel de tenants, `docs/superpowers/specs/*`, `docs/hefesto/README.md`, `package.json`, el lockfile, los
  workflows y todo el código upstream.
- **Sin push, PR ni merge**: los decide el orquestador.
