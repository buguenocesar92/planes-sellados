# Plan r9-multicourier-superficies — acciones, vistas y policies de envíos para las tres superficies

Repo hefesto-scaffold (Hefesto) · worktree `~/ai-worktrees/hefesto-r9-multicourier` · rama
`feature/r9-multicourier-spec` (sobre 3fe69c1; carriles `r9-multicourier` y `r9-depurado` aprobados). Spec:
`docs/superpowers/specs/2026-11-29-r9-multicourier-design.md`, sección «Superficies (decisión 29-nov)».

Decisión de César: el dueño del negocio usa la app pública Inertia (guard de cliente), el staff de Hefesto usa
Filament tras VPN y las integraciones (tienda, POS, móvil) la API Sanctum. Los tres llaman a las MISMAS acciones
del dominio. Este plan deja esas acciones, su autorización y las vistas de solo lectura. **No** construye rutas
nuevas, controladores nuevos ni pantallas.

Reglas del constructor:
- TDD. Los tests de aceptación **ya están commiteados** por el arquitecto
  (`tests/Feature/Shipping/ShippingSurfacesTest.php`, y `tests/Feature/PoliciesCubrenTodoTest.php` con el conteo
  de policies en 6). **No se editan**, ni ellos ni los demás de `tests/Feature/Shipping/` ni `tests/Support/Shipping/`.
  Si un test parece imposible, escribir `bloqueo.md` con el motivo exacto.
- Pest SIEMPRE con `~/bin/carga-segura <nombre> -- bash .superpowers/minimax/r9-multicourier/pest.sh <rutas>`
  (MariaDB propia del carril). Registrar cada verificación con
  `bash $S/verificar.sh r9-multicourier-superficies <N|final> '<cmd>'`
  (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`).
- Commit por tarea con `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, en
  español, sin atribución a IA. Nunca push/PR/merge. No leer `.env`. No agregar dependencias de Composer.
- `declare(strict_types=1);` en todo PHP nuevo. Identificadores en inglés como el resto de `app/Shipping`;
  comentarios en español. PHPStan nivel 8 y `vendor/bin/pint` en verde.
- Nunca credenciales del courier, el token del webhook ni datos del destinatario en un log, en el mensaje de una
  excepción ni en una vista.
- No tocar nada de `~/.claude/skills/` ni los scripts de revisión.

## Diagnóstico

- `app/Shipping/ShippingService.php:36,56` — `quote(CourierAccount $account, …)` y
  `requestShipment(CourierAccount $account, …)` reciben la cuenta ya resuelta y no autorizan a nadie: una
  superficie tendría que buscar la cuenta por el ULID de la petición sin ninguna comprobación (IDOR sobre cuentas
  de courier; cotizar y emitir gastan el saldo de esa cuenta). No hay policies de envíos en `app/Policies/` (hoy
  hay 4; `tests/Feature/PoliciesCubrenTodoTest.php:106` fija el número).
- `app/Shipping/ShippingService.php:56,96-99` — `?Rate $rate` llega del llamador y su `priceClp` se guarda en
  `shipments.price_clp`: desde una pantalla o la API, el precio lo pondría la petición.
- `app/Models/Shipping/Shipment.php` (casts `EncryptedSeguro` de `recipient_*` y `address_*`; columnas
  `label_path`, `label_source_url`, `external_id`) y `app/Models/Shipping/CourierAccount.php:50-53` (`credentials`,
  `webhook_token_hash`, ocultos solo en `toArray()`): no hay vistas de lectura; el modelo no puede viajar.
- `app/Shipping/ShipmentStatusUpdater.php:35` — `tracking_url` es el texto que devuelve el courier
  (`app/Shipping/Drivers/ShipitDriver.php:399`, `EnviameDriver.php:428`), sin validar esquema: pintado como enlace
  admite `javascript:`.
- `app/Shipping/Data/Rate.php:10-19` — DTO sin forma serializable estable.
- `app/Http/Controllers/Api/V1/CourierWebhookController.php:56-84` — el controlador saca el id externo con el
  driver, busca el envío, inserta el recibo de deduplicación y despacha `SyncShipmentStatus`: orquestación del
  dominio en un controlador. Lo de antes (`:32-54`: tamaño, cuenta, token, JSON) sí es HTTP.
- La etiqueta se guarda en el disco privado (`app/Shipping/Jobs/DownloadShipmentLabel.php:106-108`,
  `config/shipping.php:46`) y no hay forma de entregarla con autorización.
- `database/seeders/RolesSeeder.php:53-63` — permisos propios y `syncPermissions` de `administrator`: los nuevos
  entran **ahí**.
- Sin Filament ni Livewire en el carril (`git diff a62d497..HEAD --stat`). El webhook público no cambia de contrato.
- Sin multi-inquilino: un negocio por despliegue; las policies deciden por permiso (ver «Fuera de alcance»).
- Rojo confirmado por el arquitecto (29-nov) con
  `bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/ShippingSurfacesTest.php tests/Feature/PoliciesCubrenTodoTest.php`
  → `Tests: 27 failed, 1 passed` (clases de acción y vistas inexistentes, 4 policies en vez de 6, permisos sin sembrar;
  el que pasa es la frontera del dominio, que ya se cumple y queda como candado).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son casos de uso con una sola implementación (clases de acción
  con un `handle()` que autorizan y delegan en `ShippingService`), dos policies por permiso y objetos de solo
  lectura. Nada varía en tiempo de ejecución; el Strategy que ya existe (`CourierDriver`) no cambia. Sacar la
  orquestación del webhook a una clase del dominio es extraer una clase, no un patrón.

## Tarea 1 — Vistas de solo lectura

Archivos (todos `final readonly class` en `app/Shipping/Data/`, propiedades públicas camelCase, `toArray()` con
las claves **en este orden**):
- **Nuevo** `ShipmentView` con `fromModel(Shipment $shipment)` (usa la relación `courierAccount`): `ulid,
  accountUlid, reference, channel, status, courierStatus, courier, service, priceClp, trackingNumber, trackingUrl,
  hasLabel, recipientName, communeName, statusChangedAt, createdAt`. `channel` y `status` como valor del enum;
  `trackingUrl` solo si empieza por `https://` y `filter_var(..., FILTER_VALIDATE_URL)` lo acepta, si no `null`;
  `hasLabel` = `label_path !== null && pii_purged_at === null`; `recipientName` nulo si el envío está depurado;
  fechas `->utc()->toIso8601String()` o `null`. **Nunca** id interno, `external_id`, teléfono, correo, dirección,
  `label_path` ni `label_source_url`.
- **Nuevo** `CourierAccountView` con `fromModel(CourierAccount $account)`: `ulid, label, driver, enabled,
  webhookConfigured` (`webhook_token_hash !== null`). Nunca credenciales ni el hash.
- **Nuevo** `LabelFile`: `disk, path, filename` (sin `toArray()`: no se serializa a una pantalla).
- `Rate`: agregar `toArray()` → `courier, service, priceClp, days, serviceCode`. No cambiar su constructor.
- Docblock en las vistas: no extienden `Spatie\LaravelData\Data` porque el núcleo no trae el paquete; al llegar la
  capa Inertia pasan a extenderla con las mismas propiedades.

Verificación (las vistas se prueban a través de las acciones de la Tarea 3; acá, rojo y que nada previo se rompa):
```bash
bash $S/verificar.sh r9-multicourier-superficies 1 --rojo '~/bin/carga-segura r9s-t1 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/ShippingSurfacesTest.php'
bash $S/verificar.sh r9-multicourier-superficies 1 '~/bin/carga-segura r9s-t1 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/ShippingFoundationTest.php tests/Feature/Shipping/ShippingModelsTest.php'
```

## Tarea 2 — Policies y permisos

Archivos:
- **Nuevos** `app/Policies/ShipmentPolicy.php` (`viewAny`, `view`, `create`, `downloadLabel`) y
  `app/Policies/CourierAccountPolicy.php` (`viewAny`, `view`, `use`), con el patrón de
  `app/Policies/SolicitudPolicy.php` (primer parámetro `Illuminate\Foundation\Auth\User as AuthUser`,
  `HandlesAuthorization`). Cada método devuelve `$authUser->can('<permiso>')` con el nombre **literal** (el
  candado `PoliciesCubrenTodoTest` los lee del archivo con `can\(\s*'([a-z_0-9]+)'`): `view_any_shipment`,
  `view_shipment`, `create_shipment`, `download_label_shipment`, `view_any_courier_account`,
  `view_courier_account`, `use_courier_account`. Los que reciben modelo lo tipan (`Shipment $shipment`,
  `CourierAccount $account`).
- Registro: los modelos viven en `App\Models\Shipping\`; comprobar que `Gate::getPolicyFor(Shipment::class)` y
  `Gate::getPolicyFor(CourierAccount::class)` resuelven estas policies; si la convención no las encuentra,
  registrarlas con `Gate::policy()` donde ya se registran las demás (`app/Providers/AppServiceProvider.php`, junto
  a `Gate::policy(Activity::class, …)`).
- `database/seeders/RolesSeeder.php`: los siete permisos entran en la lista de permisos propios (`:53`) y en el
  `syncPermissions` de `administrator` (`:63`). `user` no recibe ninguno.

Tests de aceptación (ya escritos): `tests/Feature/PoliciesCubrenTodoTest.php` (6 policies) y «el seeder crea los
permisos de envíos…».

Verificación:
```bash
bash $S/verificar.sh r9-multicourier-superficies 2 '~/bin/carga-segura r9s-t2 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/PoliciesDelPanelTest.php'
bash $S/verificar.sh r9-multicourier-superficies 2 '~/bin/carga-segura r9s-t2 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/ShippingSurfacesTest.php --filter="el seeder crea los permisos de envíos"'
```
Esperado: 0 failed.

## Tarea 3 — Acciones del dominio

Archivos nuevos en `app/Shipping/Actions/`, cada uno `final class` con un método `handle()` y dependencias por
constructor. El actor se tipa `Illuminate\Contracts\Auth\Authenticatable` (cualquier guard) y se autoriza con
`Gate::forUser($actor)->authorize(...)` **antes** de llamar al courier o escribir. Cuentas y envíos se buscan por
`ulid` dentro de la acción; si el texto no es un ULID (`Str::isUlid`) o no existe → `ModelNotFoundException`
(sin consultar con texto arbitrario).

- `QuoteShipment::handle(Authenticatable $actor, string $accountUlid, Shippable $order, bool $toBranch = false): array`
  (`@return list<Rate>`) — autoriza `use` sobre la cuenta; delega en `ShippingService::quote()`.
- `RequestShipment::handle(Authenticatable $actor, string $accountUlid, Model&Shippable $order, ShippingChannel $channel, ?string $courier = null, ?string $service = null): ShipmentView`
  — los parámetros se llaman **exactamente** `actor, accountUlid, order, channel, courier, service` (no hay
  parámetro de precio ni de `Rate`). Autoriza `use` sobre la cuenta **y** `create` sobre `Shipment::class`. Si
  viene `courier`/`service`: vuelve a cotizar con `ShippingService::quote()` y usa el `Rate` cuyo `courier` y
  `service` coinciden; si ninguno coincide (o viene solo uno de los dos) → `\InvalidArgumentException` y no se
  emite. Sin elección: no cotiza y emite con `rate = null`. Delega en `ShippingService::requestShipment()`.
- `ListShipments::handle(Authenticatable $actor, int $perPage = 25, ?ShipmentStatus $status = null, ?string $accountUlid = null): LengthAwarePaginator`
  — autoriza `viewAny`. `with('courierAccount')`, orden `created_at` desc, `id` desc; `perPage` acotado a 1..100;
  ítems `ShipmentView` (`->through()`). Retorno `Illuminate\Contracts\Pagination\LengthAwarePaginator` con genérico
  en el docblock.
- `ShowShipment::handle(Authenticatable $actor, string $ulid): ShipmentView` — autoriza `view` sobre la fila.
- `GetShipmentLabel::handle(Authenticatable $actor, string $ulid): LabelFile` — autoriza `downloadLabel` sobre la
  fila; sin `label_path` o con `pii_purged_at` → `ModelNotFoundException`. `disk` = `config('shipping.labels.disk')`,
  `filename` = `etiqueta-<reference>.pdf`.
- `ListCourierAccounts::handle(Authenticatable $actor): array` (`@return list<CourierAccountView>`) — autoriza
  `viewAny` sobre `CourierAccount::class`; orden por `id`.

Tests de aceptación (ya escritos): secciones «Cotizar», «Emitir», «Ver envíos», «Etiqueta» y «Cuentas de courier».

Verificación:
```bash
bash $S/verificar.sh r9-multicourier-superficies 3 '~/bin/carga-segura r9s-t3 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/ShippingSurfacesTest.php --filter="cotizar|cotiza|cuenta que no existe|emitir|precio del envío|opción|listar y ver|vista de un envío|URL de seguimiento|depurado|lista de envíos|envío que no existe|etiqueta|lista de cuentas"'
bash $S/verificar.sh r9-multicourier-superficies 3 '~/bin/carga-segura r9s-t3 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/ShippingServiceTest.php'
```
Esperado: 0 failed.

## Tarea 4 — La orquestación del webhook pasa al dominio

Archivos:
- **Nuevo** `app/Shipping/WebhookOutcome.php`: enum `Accepted`, `Duplicate`, `Ignored`.
- **Nuevo** `app/Shipping/Actions/ReceiveCourierWebhook.php`:
  `handle(CourierAccount $account, array $payload, string $rawBody): WebhookOutcome` (`@param array<string, mixed> $payload`).
  Recibe **tal cual** lo que hoy hace el controlador en `:56-84`: id externo con el driver de la cuenta (sin id →
  `Ignored`), envío de **esa** cuenta con ese id externo (no hay → `Ignored`), recibo con
  `dedupe_key = sha256(account_id|rawBody)` por `insertOrIgnore` (ya estaba → `Duplicate`), despacho de
  `SyncShipmentStatus` (→ `Accepted`). Sin cambios de comportamiento.
- `app/Http/Controllers/Api/V1/CourierWebhookController.php`: conserva tamaño máximo, cuenta por ULID habilitada,
  token en tiempo constante y JSON; llama a la acción y traduce el resultado a las **mismas** respuestas de hoy
  (`Accepted`/`Ignored` → 202 `{"status":"accepted"}`, `Duplicate` → 200 `{"status":"duplicate"}`). Ya no menciona
  `CourierWebhookReceipt`, `SyncShipmentStatus` ni `Shipment::`.

Tests de aceptación (ya escritos): «recibir el aviso del courier es del dominio…», «el dominio de envíos no conoce
ninguna superficie», y `tests/Feature/Shipping/CourierWebhookTest.php` completo sin tocar.

Verificación:
```bash
bash $S/verificar.sh r9-multicourier-superficies 4 '~/bin/carga-segura r9s-t4 -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping/ShippingSurfacesTest.php tests/Feature/Shipping/CourierWebhookTest.php'
```
Esperado: 0 failed (el archivo de superficies completo en verde).

## Verificación final

Cada uno con `bash $S/verificar.sh r9-multicourier-superficies final '<cmd>'`:

1. `~/bin/carga-segura r9s-final -- bash .superpowers/minimax/r9-multicourier/pest.sh tests/Feature/Shipping tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/PoliciesDelPanelTest.php tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/EnvExampleCompletoTest.php`
   → 0 failed.
2. `~/bin/carga-segura r9s-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` → `[OK] No errors`.
3. `./vendor/bin/pint --test app config database routes tests/Feature/Shipping tests/Support/Shipping` → sin cambios.
4. `~/bin/carga-segura seg-r9s-fuzzer -- red-team-fuzzer .` y
   `~/bin/carga-segura seg-r9s-upd -- universal-pattern-detector --with-semgrep .` → salida 0 (un hallazgo alto se
   corrige, no se silencia).

Además: una línea en `CHANGELOG.md` junto a la de R9 si existe la sección (acciones, vistas y policies de envíos;
el precio lo pone la cotización del servidor).

## Fuera de alcance

- Rutas, controladores, páginas Inertia, endpoints de la API Sanctum y recursos Filament de envíos: esperan el
  guard de cliente de U7 (otra sesión) y la parada de pantallas con César.
- Alta y edición de cuentas de courier desde una pantalla (acción y pantalla nuevas, después de U7).
- Columna de tenant en `courier_accounts` o cualquier forma de multi-inquilino (pregunta 5 de la spec).
- `spatie/laravel-data`, `typescript-transformer` o cualquier dependencia nueva. Permisos para otro guard.
- Cambiar drivers, jobs, estados, depuración o el contrato del webhook.
- Al integrar R7 y R9 en develop, el conteo de `PoliciesCubrenTodoTest` es la suma de ambos carriles (lo ajusta
  quien integre). Push/PR/merge.

PLAN_LISTO
