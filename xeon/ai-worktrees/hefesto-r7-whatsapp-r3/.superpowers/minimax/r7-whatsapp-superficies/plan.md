# Plan r7-whatsapp-superficies — acciones, vistas y policies de WhatsApp para las tres superficies

Repo hefesto-scaffold (Hefesto) · worktree `~/ai-worktrees/hefesto-r7-whatsapp` · rama `feature/r7-whatsapp-spec`
(sobre 61a7107; carril `r7-whatsapp` aprobado). Spec:
`docs/superpowers/specs/2026-11-29-r7-whatsapp-transaccional-design.md`, sección «Superficies (decisión 29-nov)».

Decisión de César: el dueño del negocio usa la app pública Inertia (guard de cliente), el staff de Hefesto usa
Filament tras VPN y las integraciones la API Sanctum. Los tres llaman a las MISMAS acciones del dominio. Este plan
deja esas acciones, su autorización y las vistas de solo lectura. **No** construye rutas, controladores ni pantallas.

Reglas del constructor:
- TDD. Los tests de aceptación **ya están commiteados** por el arquitecto
  (`tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php`, y `tests/Feature/PoliciesCubrenTodoTest.php` con el
  conteo de policies en 6). **No se editan**, ni ellos ni los demás de `tests/Feature/WhatsApp/`. Si un test
  parece imposible, escribir `bloqueo.md` con el motivo exacto.
- Pest SIEMPRE con `~/bin/carga-segura <nombre> -- bash .superpowers/minimax/r7-whatsapp/pest.sh <rutas>` (MariaDB
  propia del carril). Registrar cada verificación con `bash $S/verificar.sh r7-whatsapp-superficies <N|final> '<cmd>'`
  (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`).
- Commit por tarea con `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, en
  español, sin atribución a IA. Nunca push/PR/merge. No leer `.env`. No agregar dependencias de Composer.
- `declare(strict_types=1);` en todo PHP nuevo. Identificadores en inglés como el resto de `app/WhatsApp`;
  comentarios en español. PHPStan nivel 8 y `vendor/bin/pint` en verde.
- Nunca un número de teléfono, un parámetro de plantilla, un token o un secreto en un log, en el mensaje de una
  excepción ni en una vista.
- No tocar nada de `~/.claude/skills/` ni los scripts de revisión.

## Diagnóstico

- `app/WhatsApp/ConsentRegistry.php:44-50` — `grant(…, string $optInText, …)`: el texto aceptado es un argumento.
  Un formulario público (opt-in del cliente final) tendría que mandarlo o repetirlo en el controlador: el texto
  «que la persona vio» lo terminaría decidiendo la petición. No existe un texto de fábrica en
  `config/whatsapp.php:10-56`.
- `app/WhatsApp/ConsentRegistry.php` y `app/WhatsApp/WhatsAppNotifier.php` — servicios internos sin autorización:
  no hay ninguna Policy de `WhatsAppConsent` ni de `WhatsAppMessage` en `app/Policies/` (hoy hay 4 policies;
  `tests/Feature/PoliciesCubrenTodoTest.php:106` fija el número).
- `app/Models/WhatsAppConsent.php:97-106` y `app/Models/WhatsAppMessage.php` (casts) — `phone` cifrado se
  descifra al leer, `parameters` es `encrypted:array`, y los modelos llevan `phone_hash` e `ip_hash`. No hay
  ninguna vista de lectura: una pantalla o un endpoint tendría que serializar Eloquent (prohibido: el modelo nunca
  viaja a Inertia ni a la API).
- `app/WhatsApp/PhoneNumber.php:57-78` — solo `e164()`, `digits()` y `hash()`: no hay forma enmascarada.
- `app/Http/Controllers/Api/V1/WhatsAppWebhookController.php:114-258` — `extraer()`, `estadosDe()`, `bajasDe()` y
  `palabrasDeBaja()` deciden en el controlador qué mensaje entrante es una baja y calculan el seudónimo: regla de
  dominio dentro de un controlador. El resto del controlador (apagado, 1 MB, firma, JSON) sí es HTTP.
- `database/seeders/RolesSeeder.php:53-63` — los permisos propios se crean ahí y `administrator` se sincroniza
  con `syncPermissions([...])`: un permiso dado en otro lado se pierde al sembrar; hay que agregarlo **ahí**.
- Sin Filament ni Livewire en el carril (`git diff a62d497..HEAD --stat`): nada que mover de ahí. El webhook
  público no cambia de contrato.
- Sin multi-inquilino: un negocio por despliegue (spec, «Lo que ya existe»). Las policies deciden por permiso;
  no se agrega columna de tenant (ver «Fuera de alcance»).
- Rojo: el arquitecto no alcanzó a correrlo (la fila de `carga-segura` no le dio cupo en dos horas); el archivo pasa
  `php -l` y `pint`. El constructor lo confirma con el `--rojo` de la Tarea 1; si un test falla por un error del
  propio test (no por código que falta), escribir `bloqueo.md` con el detalle en vez de tocarlo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son casos de uso con una sola implementación cada uno (clases
  de acción con un `handle()`), dos policies por permiso y dos objetos de solo lectura. Nada varía en tiempo de
  ejecución, así que no hay Strategy ni Command con cola o deshacer; el Strategy que ya existe (`WhatsAppGateway`)
  no cambia. Mover la lectura del webhook a una clase del dominio es extraer una clase, no un patrón.

## Tarea 1 — Texto de aceptación del servidor, número enmascarado y vistas

Archivos:
- `config/whatsapp.php`: clave `'opt_in_text'` (texto fijo, **sin** `env()`), con `:negocio` como marcador:
  `'Acepto recibir por WhatsApp avisos de mis pedidos, citas, cobros y envíos de :negocio. Puedo darme de baja
  cuando quiera respondiendo BAJA. Los mensajes se envían con WhatsApp (Meta), que procesa datos fuera de Chile.'`
  (una sola línea). Comentario: es el texto que ve y acepta la persona; cambiarlo no altera los ya registrados
  (cada fila guarda el suyo y su hash).
- **Nuevo** `app/WhatsApp/OptInText.php`: `final class OptInText` con `current(): string` (reemplaza `:negocio`
  por `config('whatsapp.business_name')`; sin nombre de negocio → `\LogicException`) y `hash(): string`
  (`sha256` de `current()`).
- `app/WhatsApp/PhoneNumber.php`: `masked(): string` → `+` + un `•` por cada dígito menos los últimos cuatro +
  los últimos cuatro (`+56912345678` → `+•••••••5678`).
- **Nuevos** `app/WhatsApp/Data/ConsentView.php` y `app/WhatsApp/Data/MessageView.php`: `final readonly class`,
  propiedades públicas camelCase, `fromModel()` estático y `toArray()` con las claves **en este orden**:
  - `ConsentView`: `id, phone, source, optInText, grantedAt, active, revokedAt, revocationSource`.
  - `MessageView`: `id, reference, template, status, phone, attempts, lastErrorCode, createdAt, acceptedAt,
    sentAt, deliveredAt, readAt, failedAt` (`reference` = `idempotency_key`, `template` = `template_key`).
  - `phone` enmascarado (o `null` si la fila ya no tiene número); `source`/`revocationSource` como el valor del
    enum; fechas `->utc()->toIso8601String()` o `null`. **Nunca** `parameters`, `phone_hash`, `ip_hash`,
    `opt_in_text_hash`, `consent_id` ni `provider_message_id`.
  - Docblock: no extienden `Spatie\LaravelData\Data` porque el núcleo no trae el paquete; al llegar la capa Inertia
    pasan a extenderla con las mismas propiedades.

Tests de aceptación (ya escritos): «el texto de aceptación lo pone el servidor…», «sin nombre del negocio no hay
texto…», «el número se muestra enmascarado…».

Verificación:
```bash
bash $S/verificar.sh r7-whatsapp-superficies 1 --rojo '~/bin/carga-segura r7s-t1 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php'
bash $S/verificar.sh r7-whatsapp-superficies 1 '~/bin/carga-segura r7s-t1 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php --filter="texto de aceptación|se muestra enmascarado"'
bash $S/verificar.sh r7-whatsapp-superficies 1 '~/bin/carga-segura r7s-t1 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/EnvExampleCompletoTest.php'
```
Esperado: rojo; después 3 tests en verde y los previos sin fallos.

## Tarea 2 — Policies y permisos

Archivos:
- **Nuevos** `app/Policies/WhatsAppConsentPolicy.php` (`viewAny`, `view`, `create`, `revoke`) y
  `app/Policies/WhatsAppMessagePolicy.php` (`viewAny`, `view`), con el patrón de `app/Policies/SolicitudPolicy.php`
  (primer parámetro `Illuminate\Foundation\Auth\User as AuthUser`, `HandlesAuthorization`). Cada método devuelve
  `$authUser->can('<permiso>')` con el nombre **literal** (el candado `PoliciesCubrenTodoTest` los lee del
  archivo con la expresión `can\(\s*'([a-z_0-9]+)'`): `view_any_whatsapp_consent`, `view_whatsapp_consent`,
  `create_whatsapp_consent`, `revoke_whatsapp_consent`, `view_any_whatsapp_message`, `view_whatsapp_message`.
  Los métodos que reciben el modelo lo tipan (`WhatsAppConsent $consent`, `WhatsAppMessage $message`).
- Registro: comprobar que `Gate::getPolicyFor(WhatsAppConsent::class)` resuelve la policy por convención
  (`App\Models\X` → `App\Policies\XPolicy`); si no, registrarlas con `Gate::policy()` donde ya se registran las
  demás (`app/Providers/AppServiceProvider.php:275-282`).
- `database/seeders/RolesSeeder.php`: los seis permisos entran en la lista de permisos propios (`:53`) y en el
  `syncPermissions` de `administrator` (`:63`). `user` no recibe ninguno. Comentario: el staff los usa en solo
  lectura desde el panel; el guard del cliente siembra los suyos cuando exista (U7).

Tests de aceptación (ya escritos): `tests/Feature/PoliciesCubrenTodoTest.php` (6 policies, niega sin permiso y
concede con él) y «el seeder crea los permisos de WhatsApp…».

Verificación:
```bash
bash $S/verificar.sh r7-whatsapp-superficies 2 '~/bin/carga-segura r7s-t2 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/PoliciesDelPanelTest.php tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php --filter="toda policy|el seeder crea los permisos de WhatsApp|PoliciesDelPanel"'
```
Esperado: 0 failed (si `--filter` deja fuera `PoliciesDelPanelTest`, correrlo aparte: debe seguir verde).

## Tarea 3 — Acciones del dominio

Archivos nuevos en `app/WhatsApp/Actions/`, cada uno `final class` con un método `handle()` y dependencias por
constructor. El actor se tipa `Illuminate\Contracts\Auth\Authenticatable` (cualquier guard) y se autoriza con
`Gate::forUser($actor)->authorize(...)` **antes** de validar o tocar la base:

- `RecordPublicOptIn::handle(string $rawPhone, ConsentSource $source, ?string $ip = null, ?Model $subject = null): ConsentView`
  — sin actor (es el cliente final). Solo `ConsentSource::WebForm` y `Checkout`; otro origen →
  `\InvalidArgumentException`. El texto es `OptInText::current()`: **no hay parámetro de texto** (los nombres de
  los parámetros son exactamente `rawPhone, source, ip, subject`). Usa `ConsentRegistry::grant()`.
- `RecordAssistedOptIn::handle(Authenticatable $actor, string $rawPhone, ConsentSource $source, ?Model $subject = null): ConsentView`
  — autoriza `create` sobre `WhatsAppConsent::class`. Solo `PointOfSale`, `InPerson`, `Operator`. IP `null`.
- `RevokeConsent::handle(Authenticatable $actor, int $consentId): ConsentView` — `findOrFail`, autoriza `revoke`
  sobre la fila, revoca con `ConsentRegistry::revokeByHash($consent->phone_hash, ConsentSource::Operator)` y
  devuelve la vista de la fila refrescada. Revocar una ya revocada devuelve su vista sin cambiarla.
- `ListConsents::handle(Authenticatable $actor, int $perPage = 25, ?bool $active = null, ?string $phone = null): LengthAwarePaginator`
  — autoriza `viewAny`. Orden `granted_at` desc, `id` desc. `active` filtra por `revoked_at`. `phone` se
  normaliza con `PhoneNumber::fromInput()` (inválido → `\InvalidArgumentException`) y filtra por `phone_hash`.
  `perPage` acotado a 1..100. Los ítems del paginador son `ConsentView` (`->through()`).
- `ListMessages::handle(Authenticatable $actor, int $perPage = 25, ?string $status = null): LengthAwarePaginator`
  — autoriza `viewAny` sobre `WhatsAppMessage::class`. Orden `created_at` desc, `id` desc. `status` tiene que ser
  una de las constantes `WhatsAppMessage::STATUS_*` (otra → `\InvalidArgumentException`). Ítems `MessageView`.
- El tipo de retorno es `Illuminate\Contracts\Pagination\LengthAwarePaginator` con su genérico en el docblock.
- Ningún mensaje de excepción repite el número recibido.

Tests de aceptación (ya escritos): todos los de las secciones «Opt-in del cliente final», «Opt-in asistido»,
«Baja desde el negocio», «Vista de consentimientos» y «Vista de mensajes».

Verificación:
```bash
bash $S/verificar.sh r7-whatsapp-superficies 3 '~/bin/carga-segura r7s-t3 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php --filter="opt-in público|aceptar dos veces|orígenes públicos|número inválido|a nombre de otro|consentimiento asistido|dar de baja|da de baja|listar consentimientos|lista de consentimientos|vista de consentimiento|tamaño de página|buscar por un número|listar mensajes|lista de mensajes|estado que no existe"'
bash $S/verificar.sh r7-whatsapp-superficies 3 '~/bin/carga-segura r7s-t3 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/ConsentRegistryTest.php tests/Feature/WhatsApp/ConsentimientoVigenteUnicoTest.php'
```
Esperado: 0 failed.

## Tarea 4 — La lectura del webhook pasa al dominio

Archivos:
- **Nuevo** `app/WhatsApp/WebhookPayloadReader.php`: `final class` con
  `read(object $payload): array` (`@return array{0: list<array{id: string, status: string, timestamp: int, error_code: int|null}>, 1: list<string>}`).
  Recibe la lógica **tal cual** de `extraer()`, `estadosDe()`, `bajasDe()`, `palabrasDeBaja()` y `lista()` del
  controlador (mismo filtro por `phone_number_id`, mismas validaciones, mismas palabras de baja, seudónimo con
  `PhoneNumber::fromInput('+'.$from)->hash()`). Sin cambios de comportamiento.
- `app/Http/Controllers/Api/V1/WhatsAppWebhookController.php`: inyecta `WebhookPayloadReader` y llama
  `read($payload)`; conserva apagado/404, tope de 1 MB, firma, JSON y el `dispatch`. Ya no menciona
  `stop_keywords` ni `PhoneNumber`.

Tests de aceptación (ya escritos): «leer el cuerpo de Meta es del dominio, no del controlador», «el dominio de
WhatsApp no conoce ninguna superficie», y `tests/Feature/WhatsApp/WhatsAppWebhookTest.php` completo sin tocar.

Verificación:
```bash
bash $S/verificar.sh r7-whatsapp-superficies 4 '~/bin/carga-segura r7s-t4 -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php tests/Feature/WhatsApp/WhatsAppWebhookTest.php'
```
Esperado: 0 failed (el archivo de superficies completo en verde).

## Verificación final

Cada uno con `bash $S/verificar.sh r7-whatsapp-superficies final '<cmd>'`:

1. `~/bin/carga-segura r7s-final -- bash .superpowers/minimax/r7-whatsapp/pest.sh tests/Feature/WhatsApp/SuperficiesDelNegocioTest.php tests/Feature/WhatsApp/ConsentRegistryTest.php tests/Feature/WhatsApp/ConsentimientoVigenteUnicoTest.php tests/Feature/WhatsApp/EstadosDelProveedorTest.php tests/Feature/WhatsApp/PhoneNumberTest.php tests/Feature/WhatsApp/PurgeWhatsAppMessagesTest.php tests/Feature/WhatsApp/TemplateCatalogTest.php tests/Feature/WhatsApp/WhatsAppWebhookTest.php tests/Feature/WhatsApp/WhatsAppNotifierTest.php tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/PoliciesDelPanelTest.php tests/Feature/EnvExampleCompletoTest.php tests/Feature/ApiExigeSegundoFactorTest.php`
   → 0 fallidos. (Si correr varios archivos juntos choca por una clase declarada dos veces, correrlos en dos
   tandas y registrar ambas; no editar los tests.)
2. `~/bin/carga-segura r7s-phpstan -- vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors`.
3. `vendor/bin/pint --test app config database tests/Feature/WhatsApp` → sin archivos a corregir.
4. `~/bin/carga-segura r7s-fuzz -- red-team-fuzzer .` y `~/bin/carga-segura r7s-upd -- universal-pattern-detector --with-semgrep .` → salida 0.

Además: una línea en `CHANGELOG.md` junto a la de R7 (acciones, vistas y policies de WhatsApp; el texto de
aceptación lo pone el servidor).

## Fuera de alcance

- Rutas, controladores, páginas Inertia, endpoints de la API Sanctum y recursos Filament de WhatsApp: esperan el
  guard de cliente de U7 (otra sesión) y la parada de pantallas con César.
- Columna de tenant, credenciales por negocio o cualquier forma de multi-inquilino (pregunta 7 de la spec).
- `spatie/laravel-data`, `typescript-transformer` o cualquier dependencia nueva.
- Sembrar permisos para un guard que no sea `web`. Cambiar el driver, el job de envío, el catálogo o la retención.
- Al integrar R7 y R9 en develop, el conteo de `PoliciesCubrenTodoTest` es la suma de ambos carriles (lo ajusta
  quien integre). Push/PR/merge.

PLAN_LISTO
