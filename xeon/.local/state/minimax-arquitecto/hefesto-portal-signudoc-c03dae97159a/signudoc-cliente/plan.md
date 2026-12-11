# Plan: cliente SignuDoc en hefesto-portal (envío a firma y receptor de webhooks)

Repo: worktree `~/ai-worktrees/hefesto-portal-signudoc`, rama `feature/signudoc-cliente` desde `origin/develop`
(`3b062ed`). Entidad Hefesto. Laravel 13, PHP 8.4, Pest 4, Larastan nivel 8 (leer `composer.json`). Zona sensible
(endpoint público, criptografía, datos personales).

Contrato del servidor (ya diseñado y en construcción en `~/Dev/personal/hefesto-signudoc`, spec
`docs/superpowers/specs/2026-11-27-puente-hefesto-design.md` y `docs/api.md` de ese repo; **solo leer**, no tocar):
- API `https://<host>/api/v1`, `Authorization: Bearer sdk_…` (llave de **tenant** SignuDoc).
- `POST /envelopes` multipart: `file` (PDF) + `data` (JSON: `title`, `signers[{ref,name,email,nationalId?}]`,
  `fields[{signer,type:"signature",page,x,y,width,height}]`, `metadata`, `send:{expiresInDays,permittedUseConfirmed:true}`),
  cabecera `Idempotency-Key`. Responde el objeto `envelope` (`id`, `status`, `signers`, `files`).
- `GET /envelopes/{id}`, `GET /envelopes/{id}/files/signed` (PDF), `GET /envelopes/{id}/evidence`
  (`{signedPdf:{sha256,bytes,path}, certificate, auditChain:{valid, headHash, events}}`).
- Webhooks Standard Webhooks: cabeceras `webhook-id`, `webhook-timestamp` (segundos), `webhook-signature`
  = uno o más `v1,<base64(HMAC-SHA256(base64_decode(secreto sin "whsec_"), "{id}.{timestamp}.{cuerpo crudo}"))>`
  separados por espacio. Cuerpo `{type, timestamp, data:{envelope, owner, signer?, reason?, evidence?}}`.
  `envelope.completed` trae `data.evidence.signedPdf.sha256`. Eventos: `envelope.sent`, `signer.viewed`,
  `signer.signed`, `envelope.completed`, `envelope.declined`, `envelope.voided`, `envelope.expired`.

**Decisión del arquitecto:** el portal es **un** tenant de SignuDoc (llave y secreto de webhook en `.env`/sops); el
aislamiento entre clientes del portal lo da `AcotadoAlTenant` en el modelo local (como el resto del portal). Llaves
por cliente del portal quedan fuera de alcance (anotado).

**Entorno de tests (obligatorio):** `source .superpowers/minimax/signudoc-cliente/entorno-test.sh` (MariaDB efímera
`hefesto-signudoc-test-mariadb` en 127.0.0.1:53306; nunca la de desarrollo del portal). Pest con
`php -d memory_limit=1G vendor/bin/pest`. Si `composer` regenera `public/js/filament/**` o `public/css/filament/**`,
revertirlos con `git checkout -- public && git clean -fq -- public/js/filament` antes de commitear (no son del cambio).

## Diagnóstico

- `develop` **no tiene** modelos de cotización, contrato ni orden de servicio (`app/Models/*`: solo Studio, Plantillas,
  Marca, etc.; la rama `feature/agy-cotizaciones-in` es de plantillas). Se entrega la interfaz genérica
  `DocumentoFirmable` y se anota en el CHANGELOG/README que esos modelos la implementarán.
- Patrón de cliente HTTP con host fijo desde config y sin redirecciones: `app/Services/N8n/N8nClient.php:1-80`.
- Patrón de firma HMAC con `hash_equals`: `app/Services/N8n/Signer.php:60-90`.
- Acotado por tenant: `app/Models/Concerns/AcotadoAlTenant.php` (`tenant_uuid`, `scopeDelTenant`, `scopeDelTenantUuid`);
  `app/Registry/TenantContext.php:18-40`.
- Rutas sin sesión registradas en `bootstrap/app.php:39-62` (`then:`), p. ej. `/internal/health` con `throttle`.
- Disco privado sin `serve`: `config/filesystems.php:44-56` (`uploads`).
- Limitadores en `app/Providers/AppServiceProvider.php:462-590` (`RateLimiter::for`).
- Tests de arquitectura que pueden exigir cosas a modelos nuevos: `tests/Feature/AislamientoDeModelosTest.php`,
  `tests/Feature/AislamientoPorTenantTest.php`, `tests/Feature/PoliciesCubrenTodoTest.php` — leerlos y cumplirlos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Hay un solo proveedor de firma y una sola interfaz
  (`DocumentoFirmable`) que es un contrato de datos, no una jerarquía; menos de 3 casos concretos (ningún modelo la
  implementa todavía). Un Adapter/Strategy de «proveedores de firma» sería anticipación prematura.

## Tarea 1 — Configuración, cliente HTTP y contrato `DocumentoFirmable`

Archivos: `config/signudoc.php`, `app/Firma/DocumentoFirmable.php`, `app/Firma/Firmante.php`,
`app/Services/Firma/SignuDocClient.php`, `app/Services/Firma/SignuDocNoConfigurado.php`,
`app/Services/Firma/RespuestaInvalida.php`, `.env.example` (nombres sin valores), test
`tests/Unit/Firma/FirmanteTest.php` y `tests/Feature/Firma/SignuDocClientTest.php`.

Contrato:
- `config/signudoc.php`: `url` (`SIGNUDOC_URL`), `api_key` (`SIGNUDOC_API_KEY`), `webhook_secret`
  (`SIGNUDOC_WEBHOOK_SECRET`), `webhook_secret_anterior` (`SIGNUDOC_WEBHOOK_SECRET_ANTERIOR`, rotación),
  `tolerancia_segundos` 300, `max_cuerpo_webhook` 65536, `max_pdf_bytes` 20971520, `timeout` 20, `disco` `uploads`.
- `Firmante` (final readonly): `ref` (`/^[A-Za-z0-9._:-]{1,64}$/D`), `nombre` (1–120), `correo` (`filter_var`
  FILTER_VALIDATE_EMAIL), `rut` ?string. Constructor lanza `InvalidArgumentException` si algo no cuadra. **Sin
  teléfono** (minimización, Ley 21.719).
- `interface DocumentoFirmable`: `tenantUuid(): string`, `referenciaDeFirma(): string` (estable; va de
  `Idempotency-Key`), `tituloParaFirma(): string`, `pdfParaFirma(): string` (bytes), `firmantes(): list<Firmante>`
  (1..25).
- `SignuDocClient` (final, inyectable):
  - `crearSobre(DocumentoFirmable $doc): array` — valida que el PDF empiece con `%PDF-` y pese ≤ `max_pdf_bytes`
    (si no, `InvalidArgumentException` **sin** llamar a la red); arma los campos de firma: uno por firmante en la
    página 1, `x` 0.1, `y` = 0.80 − 0.07·i, `width` 0.3, `height` 0.05; `send` con `expiresInDays` 14 y
    `permittedUseConfirmed` true; `metadata` `{portal_ref, tenant_uuid}`; RUT como `nationalId` si viene.
    `Http::withToken()->withHeaders(['Idempotency-Key'=>…])->withoutRedirecting()->timeout()->attach('file',…)`.
  - `estado(string $envelopeId): array`, `evidencia(string $envelopeId): array`, `descargarFirmado(string $envelopeId): string`.
  - `$envelopeId` se valida con `/^[A-Za-z0-9-]{8,64}$/D` antes de ir a la URL (sin path traversal).
  - URL base solo de config; debe ser `https://` salvo `app()->environment('local','testing')`; vacía ⇒
    `SignuDocNoConfigurado`. No-2xx ⇒ `RespuestaInvalida` con el status (nunca el cuerpo ni la llave en el mensaje).
    Respuesta de `descargarFirmado` sin `%PDF-` ⇒ `RespuestaInvalida`.

Tests (escribir primero, con `Http::fake()` y `Http::preventStrayRequests()`):
1. `Firmante` rechaza correo inválido, `ref` con espacios, nombre vacío.
2. `crearSobre` envía `POST {url}/api/v1/envelopes` con `Authorization: Bearer <llave de prueba>`,
   `Idempotency-Key` = `referenciaDeFirma()`, parte `file` y `data` cuyo JSON tiene un campo `signature` por firmante
   y `send.permittedUseConfirmed === true`.
3. PDF sin `%PDF-` o de `max_pdf_bytes + 1` ⇒ excepción y `Http::assertNothingSent()`.
4. `SIGNUDOC_URL` vacía ⇒ `SignuDocNoConfigurado`; `http://` en entorno `production` ⇒ `SignuDocNoConfigurado`.
5. Respuesta 401 ⇒ `RespuestaInvalida` cuyo mensaje no contiene la llave.
6. `descargarFirmado('../../x')` ⇒ excepción sin petición; respuesta 302 no se sigue (`withoutRedirecting`) ⇒
   `RespuestaInvalida`.

Verificación:
```
source .superpowers/minimax/signudoc-cliente/entorno-test.sh && php -d memory_limit=1G vendor/bin/pest tests/Unit/Firma tests/Feature/Firma/SignuDocClientTest.php
```
Esperado: todos verdes.

## Tarea 2 — Modelo `SolicitudDeFirma` y servicio de envío

Archivos: migraciones `database/migrations/2026_11_27_120000_create_solicitudes_de_firma_table.php` y
`2026_11_27_120100_create_signudoc_webhooks_recibidos_table.php`, `app/Models/SolicitudDeFirma.php`,
`app/Enums/EstadoDeFirma.php`, `app/Services/Firma/EnviarAFirma.php`, factory si los tests lo necesitan, test
`tests/Feature/Firma/EnviarAFirmaTest.php`.

Esquema `solicitudes_de_firma`: `id`, `uuid` único, `tenant_uuid` (char 36, índice), `documento_type`/`documento_id`
nullable (morph, para cuando existan cotizaciones/contratos/órdenes), `referencia` (único por
`tenant_uuid`+`referencia`), `titulo`, `envelope_id` único nullable, `estado` (enum string:
`pendiente`, `enviada`, `vista`, `firmada_parcial`, `completada`, `rechazada`, `anulada`, `expirada`, `error`),
`pdf_sha256` char(64) nullable, `pdf_ruta` nullable, `evidencia` json nullable (solo la cadena de hashes: tipo,
secuencia, hora, hashes), `completada_at`, timestamps. **No** guarda correos, nombres ni RUT de firmantes (viven en
SignuDoc; minimización). `signudoc_webhooks_recibidos`: `webhook_id` string(64) único, `tipo`, `recibido_at`.

Contrato:
- `SolicitudDeFirma` usa `AcotadoAlTenant`; `estado` casteado a `EstadoDeFirma`; `evidencia` a `array`.
- `EnviarAFirma::enviar(DocumentoFirmable $doc): SolicitudDeFirma` — crea (o reutiliza por `tenant_uuid`+`referencia`,
  idempotente) la solicitud en `pendiente`, llama `crearSobre`, guarda `envelope_id` y `estado=enviada`. Si el cliente
  lanza, `estado=error` y se relanza.

Tests:
1. Con `Http::fake` del sobre ⇒ solicitud `enviada` con el `envelope_id` devuelto y `tenant_uuid` del documento.
2. Llamarlo dos veces con la misma referencia ⇒ una sola fila y el mismo `Idempotency-Key` en ambas peticiones.
3. `SolicitudDeFirma::query()->delTenantUuid(UUID_OTRO_TENANT)` no ve la solicitud de `UUID_DEMOINTERNO`.
4. La fila no contiene el correo ni el RUT del firmante (buscar el correo en `json_encode($solicitud->getAttributes())`).
5. Error 500 del servidor ⇒ `estado=error`.

Verificación:
```
source .superpowers/minimax/signudoc-cliente/entorno-test.sh && php -d memory_limit=1G vendor/bin/pest tests/Feature/Firma tests/Feature/AislamientoDeModelosTest.php tests/Feature/AislamientoPorTenantTest.php
```
Esperado: todos verdes.

## Tarea 3 — Receptor de webhook (HMAC, anti-replay, throttle) y job `GuardarPdfFirmado`

Archivos: `app/Services/Firma/VerificadorDeWebhook.php`, `app/Http/Controllers/Webhooks/SignuDocWebhookController.php`,
`app/Jobs/GuardarPdfFirmado.php`, `bootstrap/app.php` (ruta en `then:`), `app/Providers/AppServiceProvider.php`
(limitador `signudoc-webhook`), test `tests/Feature/Firma/WebhookDeSignuDocTest.php` y
`tests/Feature/Firma/GuardarPdfFirmadoTest.php`.

Contrato:
- Ruta `POST /webhooks/signudoc`, **sin** grupo `web` (sin sesión, sin CSRF, sin cookies), middleware
  `throttle:signudoc-webhook` (120/min por IP). Nombre `webhooks.signudoc`.
- `VerificadorDeWebhook::verificar(string $id, string $ts, string $firmas, string $cuerpo, ?int $ahora = null): bool`:
  falso si falta algo, si `$ts` no es entero o `abs($ahora - $ts) > tolerancia_segundos` (300), si no hay secreto
  configurado. Calcula `'v1,'.base64_encode(hash_hmac('sha256', "$id.$ts.$cuerpo", base64_decode(substr($secreto, 6), true), true))`
  para el secreto actual y el anterior (si existe) y acepta si **alguna** de las firmas recibidas (separadas por
  espacio) coincide con `hash_equals`. Secreto que no empieza con `whsec_` o no es base64 ⇒ falso.
- Controlador: cuerpo crudo `$request->getContent()`; > `max_cuerpo_webhook` ⇒ 413; firma inválida ⇒ 401 (cuerpo
  genérico, sin detalle); `webhook-id` ya visto (insert en `signudoc_webhooks_recibidos` con la restricción única,
  dentro de transacción) ⇒ 200 `{"duplicado":true}` sin reprocesar; JSON inválido ⇒ 400. Busca la solicitud por
  `data.envelope.id` (si no existe ⇒ 202, nada que hacer). Actualiza `estado` según el tipo (`signer.viewed`→`vista`,
  `signer.signed`→`firmada_parcial`, `envelope.declined`→`rechazada`, `envelope.voided`→`anulada`,
  `envelope.expired`→`expirada`, `envelope.sent`→`enviada`; nunca retrocede desde `completada`). En
  `envelope.completed` guarda `evidencia` (= `data.evidence.auditChain`, sin otros campos) y despacha
  `GuardarPdfFirmado($solicitud->id, data.evidence.signedPdf.sha256)`; sha256 que no sea hex de 64 ⇒ 400. Responde 202.
  Nunca registra el cuerpo ni las cabeceras de firma en logs.
- `GuardarPdfFirmado implements ShouldQueue` (`tries` 5, `backoff` [60, 300, 1800]): descarga con
  `descargarFirmado`, compara `hash_equals($esperado, hash('sha256', $pdf))`; si no coincide ⇒ `estado=error`,
  `$this->fail(...)` y **no** guarda. Si coincide ⇒ `Storage::disk(config('signudoc.disco'))->put("firmas/{tenant_uuid}/{uuid}.pdf", $pdf)`,
  `pdf_sha256`, `pdf_ruta`, `estado=completada`, `completada_at`. Idempotente si ya está `completada` con el mismo hash.

Tests (`WebhookDeSignuDocTest`, con un secreto de prueba `whsec_`+base64 de 32 bytes fijados en `config()` y un
ayudante que firma como el servidor):
1. Webhook válido `signer.viewed` ⇒ 202 y solicitud `vista`.
2. Firma alterada (un byte del cuerpo cambiado) ⇒ 401 y estado sin cambio.
3. Timestamp de hace 301 s ⇒ 401; de dentro de 299 s ⇒ aceptado.
4. Mismo `webhook-id` dos veces ⇒ el segundo 200 `duplicado` y el job no se despacha dos veces (`Queue::fake`).
5. Firma con el secreto **anterior** configurado ⇒ aceptada; con un secreto cualquiera ⇒ 401.
6. Cuerpo de 65537 bytes ⇒ 413. Sin cabeceras ⇒ 401.
7. `envelope.completed` ⇒ `Queue::assertPushed(GuardarPdfFirmado::class)` con el sha256; `evidencia` guardada sin
   claves fuera de la cadena.
8. La ruta no emite `Set-Cookie` y no exige token CSRF.
9. El limitador existe: 121 peticiones ⇒ la 121 es 429 (o probar `RateLimiter::limiter('signudoc-webhook')` no nulo
   y el middleware en la ruta).
10. Un evento de un sobre de una solicitud del tenant B no toca solicitudes del tenant A (control: dos solicitudes con
    envelope_id distintos, solo cambia la del envelope del evento).

`GuardarPdfFirmadoTest` (`Storage::fake('uploads')`, `Http::fake`):
1. Hash correcto ⇒ archivo en `firmas/<tenant>/<uuid>.pdf`, `estado=completada`, `pdf_sha256` correcto.
2. Hash distinto ⇒ no hay archivo y `estado=error`.
3. Respuesta que no es PDF ⇒ no hay archivo.

Verificación:
```
source .superpowers/minimax/signudoc-cliente/entorno-test.sh && php -d memory_limit=1G vendor/bin/pest tests/Feature/Firma
```
Esperado: todos verdes.

## Tarea 4 — Documentación del cliente

Archivos: `docs/firma-signudoc.md` (nuevo), `CHANGELOG.md` (entrada bajo «Sin publicar»), `.env.example`.

Contenido: variables (`SIGNUDOC_URL`, `SIGNUDOC_API_KEY`, `SIGNUDOC_WEBHOOK_SECRET`, `SIGNUDOC_WEBHOOK_SECRET_ANTERIOR`,
**sin valores**), cómo registrar el endpoint `https://<portal>/webhooks/signudoc` en SignuDoc
(`POST /api/v1/webhook-endpoints`), rotación de llave y de secreto, cómo implementar `DocumentoFirmable` en una
futura cotización/contrato/orden (los modelos no existen en `develop`: decirlo), y la nota legal: OTP + sello =
firma electrónica simple (Ley 19.799); para actos que exijan FEA se requiere prestador acreditado; datos de firmantes
no se guardan en el portal (Ley 21.719, minimización; base de licitud: ejecución del contrato con el cliente).

Verificación:
```
test -s docs/firma-signudoc.md && grep -q SIGNUDOC_WEBHOOK_SECRET .env.example && grep -qi "firma electrónica simple" docs/firma-signudoc.md && ! grep -nE "^SIGNUDOC_(API_KEY|WEBHOOK_SECRET)=.+" .env.example && echo DOCS_OK
```
Esperado: `DOCS_OK`.

## Verificación final

```
source .superpowers/minimax/signudoc-cliente/entorno-test.sh && ./vendor/bin/phpstan analyse --memory-limit=2G && ./vendor/bin/pint --test && php -d memory_limit=1G vendor/bin/pest
```
Esperado: PHPStan sin errores, Pint limpio, Pest sin fallas nuevas respecto de la línea base (anotar en
`verificacion.txt` la línea base de Pest de `develop` si hay fallas preexistentes ajenas, con sus nombres).

## Fuera de alcance

- Modelos de cotización, contrato u orden de servicio (no existen); UI/Filament para solicitudes de firma.
- Llaves de SignuDoc por cliente del portal.
- Cambiar el núcleo del portal, Inertia o el sitio Astro; tocar `hefesto-signudoc`.
- Desplegar; tocar `infra-contabo`.

PLAN_LISTO
