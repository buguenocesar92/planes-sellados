# Calify & Fit sobre la Especificación Maestra v2026.11: adecuación y ruta a «calify arriba»

**Fecha:** 2026-11-14 · **Entidad:** Hefesto / KraftDo SpA (`buguenocesar92`) · **Alcance:** lectura de código y diseño; un ensayo en copia desechable. No se tocó ningún servidor, cuenta ni contenedor en marcha, ni se abrieron `.env`, llaves o sops.

**Marco.** Especificación Maestra Motor Hefesto v2026.11 (`motor-hefesto-especificacion-maestra-v2026.11.md`) **acotada** por el informe de factibilidad (`factibilidad-k3s-autoescalado-contabo-20261114.md`, Etapas 0–1): **un VPS, Docker Compose rootless en una isla de infra-contabo, sin K3s, Wazuh, Infisical ni autoescalado, operado por una persona.** Secretos: SOPS + age (como hoy) entregados como archivos `0400`.

**Código leído.** API: `calify-fit-api`, rama `feature/codex-sync-opaco` (`ffe3128`), en el worktree `/tmp/ai-worktrees/calify-fit-api-codex-calify-spec-1` (rama `feature/codex-calify-spec-1`, mismo commit). Piezas del scaffold en revisión: `/tmp/ai-worktrees/hefesto-scaffold-codex-despliegue-endurecido` (`f80e880`) y `/tmp/ai-worktrees/hefesto-scaffold-codex-gateway-spec` (`b2f8c6d`). Infra: `infra-contabo` en `origin/main`. Estado y PR: `calify-estado-y-ruta-20261114.md`.

**Versiones reales** (`composer.json`): PHP `^8.4`, `laravel/framework ^13.0`, `filament/filament ^5.10.1`, `laravel/octane ^2.15`, `laravel/sanctum ^4.4`, `spatie/laravel-data ^4.23`; imagen `dunglas/frankenphp:1.13.4-php8.5-alpine` (`Dockerfile:151`).

---

## Resumen en ocho líneas

1. La API ya separa bien lo de la PWA (`/api/v1/*`, Sanctum en modo SPA, consentimiento y bóveda opaca) del panel (Filament con candado VPN). Lo que falta es **de despliegue**, no de dominio.
2. El scaffold ya construyó las piezas que la spec pide al runtime (secretos por archivo, roles `api`/`backoffice`, `/healthz`/`/readyz`, compose endurecido): **se adoptan casi tal cual**. El plan sellable (Entregable 2) lo hace y se ensayó completo: 1227 tests en verde, PHPStan 8 limpio.
3. **Motor de base: recomiendo PostgreSQL ahora**, en un plan propio, antes de abrir al público (y, si se puede, antes del ensayo). Hoy no hay datos que migrar; después habría que mover datos de salud y blobs opacos con parada.
4. **Aislamiento por usuario, no por tenant.** Calify es B2C: cada persona es titular de sus datos y no hay organización. El tenant del gateway es una constante del despliegue; el aislamiento real lo da que toda consulta parte de `$request->user()`.
5. **Autenticación: se mantiene la cookie `__Host-` de Sanctum + CSRF**, no tokens en el navegador. Condición: la PWA y la API comparten sitio (`*.hefesto-studio.cl`). Las vistas previas `*.pages.dev` no pueden iniciar sesión.
6. **El gateway, tal como está, no deja pasar a la PWA.** Exige `X-Hefesto-Tenant` en todo `/api/v1` (también al preflight `OPTIONS`, que el navegador no deja personalizar) y no tiene rutas públicas previas a la sesión (`/csrf`, `/auth/login`). Hace falta un plan del gateway antes del ensayo.
7. **infra-contabo no tiene todavía** secretos como archivos, isla sin web pública, `cloudflared` ni despliegue con `/readyz`. El compose de Calify se diseñó para encajar en lo que sí tiene (`solo_vpn`, `ISLA_PUERTO_<NOMBRE>`, `HEFESTO_GW_IMAGEN`, respaldo con dump).
8. **Para el ensayo sin usuarios reales** bastan 6 planes y 7 tareas del dueño. **Para abrir al público** se suman 5 planes y la revisión criptográfica humana, los textos legales y el respaldo probado.

---

## 1. Clasificación de frontera

### 1.1 API pública para la PWA (`HEFESTO_ROL=api`, entra por túnel → gateway)

Todo bajo `Route::prefix('v1')->name('calify.')` en `routes/api.php:111-226`:

| Grupo | Rutas | Compuertas | Dónde |
|---|---|---|---|
| Previas a la sesión | `GET /csrf`, `POST /auth/register`, `POST /auth/login` | `sin-cache`, throttle con prefijo propio; `/csrf` exige el origen de la PWA (`CsrfController.php:23`, 400 si no) | `routes/api.php:115-123` |
| Cuenta | `POST /auth/logout`, `GET/DELETE /me`, `GET /me/export` | `auth:sanctum` + `throttle:60,1,calify-api` | `:125-133` |
| Consentimiento | `GET/POST/DELETE /consent` | sesión; tope `calify-consent` | `:137-143` |
| Datos de salud legibles | `/profile`, `/health/*`, `/weight*`, `/habits`, `/panic/*`, `/audio/playlists`, `/journal`, `/nutrition/plan`, `/meals/analyze` | sesión + `calify.consent`; escrituras + `calify.legacy-write` (409 tras migrar a la bóveda) | `:147-195` |
| Bóveda opaca | `GET/PUT /vault`, `POST /vault/migration`, `GET /vault/records`, `GET /vault/changes`, `GET/PUT/DELETE /vault/records/{record}` | sesión + `calify.consent`, topes propios (240/min lectura y escritura, 10/min encabezado) | `:208-225` |
| Sondas (nuevas, Entregable 2) | `GET /healthz`, `GET /readyz` | ninguna; solo `{"status":…}` | `bootstrap/app.php` (plan) |

Middleware relevante: `statefulApi()` (`bootstrap/app.php:123`), alias `calify.consent` y `calify.legacy-write` (`:137-140`). CORS solo `api/v1/*`, solo `FRONTEND_URL`, con credenciales (`config/cors.php:16-33`).

### 1.2 Backoffice privado solo por VPN (`HEFESTO_ROL=backoffice`)

- Panel Filament en `/admin` (`app/Providers/Filament/AdminPanelProvider.php:53`), con `EnsureVpnOrTunnelAccess::class.':admin'` y `DenyAdminViaCloudflare` al frente de su pila (`:212-214`). El candado VPN falla cerrado salvo `HEFESTO_ADMIN_VPN_ONLY=false` explícito (`app/Http/Middleware/EnsureVpnOrTunnelAccess.php:40-53`); `DenyAdminViaCloudflare` rechaza todo lo que traiga `CF-Connecting-IP` (`app/Http/Middleware/DenyAdminViaCloudflare.php:26`).
- Lo que el panel necesita fuera de `/admin`: `POST /logout` (`routes/web.php:52-58`), `GET /verificar-mfa` (`:74-82`) y los endpoints de Livewire.
- Con `HEFESTO_ROL=backoffice`, `FronteraDeRol` responde 404 a todo `/api/v1/*` (comprobado en el ensayo).

### 1.3 Lo que sobra para Calify

| Pieza | Dónde | Qué hacer |
|---|---|---|
| Onboarding guiado del andamio | `routes/api.php:40-47` | Fuera de la API pública (el rol `api` ya lo corta con 404). Retirar cuando se limpie el andamio. |
| Webhook de reconstrucción del CMS (Astro) | `routes/api.php:49-53`; `CmsRebuildWebhookController.php:23` (apagado por `headless.rebuild.enabled`) | Calify no tiene sitio Astro alimentado por el panel. Queda bajo `/api/v1` (pasa la frontera de rol): retirarlo en el plan del contrato público. |
| Headless API autodescubierta (`/api/v1/openapi.json`, `/schema`, `/resources/*`) | `routes/api.php:60-72` | Apagada con `HEFESTO_HEADLESS_API_ENABLED=false` (el compose lo fija). Comparte el prefijo `v1` con Calify: retirarla en el mismo plan. |
| Observabilidad antigua `/api/health/*` y `/api/observability/metrics` | `routes/api.php:83-93` | Reemplazada por `/healthz` y `/readyz`. El rol `api` ya la corta. |
| Landing pública Blade | `bootstrap/app.php:32` (`routes/sitio.php`) | La landing de Calify es la PWA en Pages. Solo la sirve el rol `backoffice` (detrás de la VPN). |
| Escrituras legibles de salud | `routes/api.php:155-195` | Ver §2: no forman parte del contrato público final. |

---

## 2. Contrato REST mínimo, en enteros

### 2.1 Por qué el aislamiento es por usuario y no por tenant

Calify es una aplicación para personas, no para organizaciones: **la persona es la titular de sus datos y la única que puede leerlos**. No hay clínica, coach ni grupo que comparta datos. Un `tenant_id` por persona sería el mismo número que `user_id` con otro nombre. Un tenant único para todo Calify no aislaría nada.

**Cómo se garantiza hoy, en código:**

- Toda consulta legible parte del usuario autenticado: `ResolvesPatient::patient()` toma `$request->user()` (`app/Http/Controllers/Api/V1/Concerns/ResolvesPatient.php:17-19`). Ninguna ruta legible lleva identificador de otro.
- La bóveda no tiene un solo método que busque sin la cuenta: todas las firmas públicas de `VaultStore` reciben `User` (`app/Support/Calify/Vault/VaultStore.php:36, 47, 88, 103, 146, 165, 200, 225`). La unicidad es `(user_id, record_id)`. Un UUID ajeno se comporta igual que uno libre.
- Candados: `tests/Feature/Calify/IsolationTest.php:30-80` (lectura, listas, escritura con el mismo id, 401 sin sesión) y `VaultIsolationTest.php`.

**Cómo encaja con el gateway, que exige tenant.** `X-Hefesto-Tenant` pasa a ser **una constante del despliegue** (un UUID de Calify en configuración, `CALIFY_TENANT_ID`). La PWA la envía; la API la compara y falla cerrado si no coincide. La clave de sesión v2 del gateway liga la firma a `(tenant, sesión, vencimiento)`. La API liga **esa sesión al usuario**: guarda `sesión → user_id + exp` en Redis al emitirla, y en cada petición compara el `X-Hefesto-Session` que escribió el gateway con el usuario de Sanctum. Si no coinciden, 403. **RLS de PostgreSQL por `user_id`** queda como defensa adicional opcional, no como mecanismo principal.

### 2.2 Contrato público (lo que queda abierto al público)

Todo número es entero. No hay `float` en el contrato.

| Método y ruta | Entrada | Salida (dentro de `{success, data, message}`) |
|---|---|---|
| `GET /api/v1/csrf` | — | `{token: string}` |
| `POST /api/v1/auth/register` | correo, contraseña, nombre | `SessionData` |
| `POST /api/v1/auth/login` | correo, contraseña | `SessionData` |
| `POST /api/v1/auth/logout` | — | — |
| `GET /api/v1/me` · `DELETE /api/v1/me` · `GET /api/v1/me/export` | — | cuenta · borrado · copia (incluye la bóveda sellada) |
| `GET/POST/DELETE /api/v1/consent` | `version: int` | estado y texto vigente |
| `GET/PUT /api/v1/vault` | encabezado opaco, `version: int` (`If-Match`), `generation: int ≤ 2^53−1` | encabezado + `ETag` |
| `POST /api/v1/vault/migration` | — | fecha de migración |
| `GET /api/v1/vault/records?cursor&limit` | `limit: int` | inventario sin bytes |
| `GET /api/v1/vault/changes?since&limit` | `since: int` (`seq`), `limit: int` | cambios con bytes, tope 100 o 1 MiB |
| `GET/PUT/DELETE /api/v1/vault/records/{uuid}` | bytes en base64, `If-Match`/`If-None-Match` | registro, `version: int`, `seq: int`, `size: int` |
| `POST /api/v1/gateway/session` (nuevo) | — | `{tenant, session, exp: int, key: hex}` (ver §3.8) |

**Fuera del contrato público.** Las quince rutas de datos legibles (`routes/api.php:147-195`) solo sirven al modo actual de la PWA y al ensayo. Reciben datos de salud legibles (Ley 21.719) y dos de sus formas usan `float`: `WeightEntryData::$weightKg` (`app/Data/Calify/WeightEntryData.php:18`) y `HealthProfileData::$currentWeightKg/$targetWeightKg` (`app/Data/Calify/HealthProfileData.php:24-25`). Antes de abrir al público hay dos caminos: cerrarlas (la cuenta escribe solo en la bóveda) o, si alguna se queda, pasarla a enteros (`weightGrams: int`). Recomiendo cerrarlas. El peso y lo demás viajan dentro de los bytes opacos y el servidor no los interpreta.

---

## 3. Brechas y su plan

### 3.1 Motor de base: PostgreSQL ahora (recomendado) o MariaDB como excepción escrita

**Hechos.**
- Hoy todo es MariaDB: desarrollo (`docker-compose.yml:99-104`), producción (`docker-compose.prod.yml:50-51, 116-129`), tests (`calify-fit-api-app-mariadb`), y un candado lo fija (`tests/Feature/Calify/SkeletonTest.php:59`, `tests/Feature/HigieneDeDespliegueTest.php`, y `DeploymentArtifactTest.php:27` con `DB_CONNECTION: mariadb`).
- La migración con `REGEXP_REPLACE` **ya tiene la rama de PostgreSQL**: `database/migrations/2026_08_18_120000_create_personas_table.php:87-89`.
- La bóveda amplía a `MEDIUMBLOB` solo en MySQL/MariaDB (`2026_11_14_100000_create_calify_vault_tables.php:62`). En PostgreSQL la columna es `bytea` sin tope, pero **PDO pgsql devuelve `bytea` como recurso de flujo, no como cadena**: `VaultStore` y `OpaqueFormat` tienen que leerlo con `stream_get_contents`. El plan de la bóveda lo dejó explícitamente sin probar.
- La imagen ya trae `pdo_pgsql` (`Dockerfile:168-170`), `test-aislado.sh` ya sabe correr con `TEST_AISLADO_MOTOR=postgres` (`tools/dev/test-aislado.sh:71-75`), y `tools/aplicar-motor-db.php` convierte el compose de desarrollo y el de la isla. La versión del scaffold también convierte el endurecido (commit `fc4c2da`).
- El respaldo del host soporta los dos motores: `mariadb-dump` y `pg_dump -Fc` (infra-contabo `roles/respaldos/files/respaldo:151-170`). Hay islas reales de cada tipo: `portal` con MariaDB y `control` con PostgreSQL (`group_vars/contabo/vars.yml:81-82, 123-126`).

| | Migrar a PostgreSQL ahora | MariaDB como excepción escrita |
|---|---|---|
| Datos a mover | Ninguno (no hay producción) | Ninguno hoy. Si se cambia después, hay que mover datos de salud y blobs opacos con parada y ensayo. |
| Trabajo | Un plan: contenedor de tests propio, lectura de `bytea`, conversión del compose endurecido, CI, rehacer la suite (1227 tests hoy) | Ninguno |
| Alineación | Spec, scaffold endurecido e isla `control` | Calify queda como la única API de Hefesto que se aparta del scaffold endurecido |
| RLS como defensa adicional | Posible | No existe |
| Riesgo | `bytea` como recurso (acotado y comprobable); diferencias de SQL en tests | Ninguno técnico inmediato; deuda de alineación permanente |

**Recomendación: PostgreSQL, en un plan propio (P2), antes de abrir al público y, si el calendario lo permite, antes del ensayo**, para ensayar con el motor final. Si el ensayo arranca en MariaDB, sus datos se descartan y no se migran. El compose del Entregable 2 deja los bloques `BD-INICIO/FIN` y `BD-SERVICIO-INICIO/FIN` para que la conversión sea mecánica.

### 3.2 Autenticación desde otro origen (Pages → API)

**Se mantiene el modo SPA de Sanctum con cookie** (`bootstrap/app.php:123`; `config/sanctum.php:20`): cookie `__Host-calify_session` solo del host de la API, `Secure`, `SameSite=Lax`, cifrada, y CSRF con el token que entrega `GET /api/v1/csrf` en el cuerpo (`VerifyPwaCsrfToken`). El arranque de producción se niega a levantar sin el prefijo `__Host-`, con `SESSION_DOMAIN` o sin `Secure` (`app/Support/Seguridad/ArranqueDeProduccion.php:91-116`).

Por qué no un token Bearer en el navegador: un token en `localStorage` lo lee cualquier XSS y vale hasta que se revoque. La cookie no la lee JavaScript, y la sesión rota y vence en el servidor. Es cierto que un XSS en la PWA ya es grave por sí mismo (ahí vive la clave de la bóveda), pero no hay motivo para sumarle el robo de la sesión.

**Condiciones y brechas:**
1. **Mismo sitio.** `calify.hefesto-studio.cl` y `api-calify.hefesto-studio.cl` comparten el dominio registrable, así que la cookie `Lax` viaja en `fetch` con `credentials: 'include'`. **Las vistas previas `*.calify-fit.pages.dev` no pueden iniciar sesión** contra la API (otro sitio). Para el ensayo, la PWA de ensayo necesita un dominio propio bajo `hefesto-studio.cl` (por ejemplo `ensayo-calify.hefesto-studio.cl`) y la API de ensayo el suyo.
2. **CORS** (`config/cors.php:27`): a `allowed_headers` le faltan `X-Hefesto-Tenant` y `X-Hefesto-Gateway-Signature`. Sin ellas el navegador bloquea las peticiones que pasan por el gateway. Lo resuelve el plan P4.
3. **Preflight en el gateway**: ver §3.8. Sin eso, ninguna petición con credenciales y cabeceras propias llega a la API.

### 3.3 Sin estado

| Estado | Hoy | En el compose endurecido |
|---|---|---|
| Sesiones | Configurable | `SESSION_DRIVER=redis` |
| Caché y colas | Configurable | `CACHE_STORE=redis`, `QUEUE_CONNECTION=redis` |
| Archivos | La API **no guarda archivos de personas**: solo el panel usa `Storage` (`app/Filament/Pages/Respaldos.php`, `SaludDelSistema.php`). La bóveda va en la base. | `FILESYSTEM_DISK=s3` (endpoint configurable: R2 o Contabo) |
| Disco del contenedor | `storage/` como volumen en `docker-compose.prod.yml` | Raíz de solo lectura; storage, cachés de arranque y Caddy en el tmpfs `/tmp` |
| Respaldo dentro de la app | `routes/console.php:20` lo apaga si ve `ISLA_SLUG` | **El compose pasa `ISLA_SLUG` al contenedor.** El del scaffold no lo hacía, así que en una isla la app habría seguido programando `backup:run`; conviene corregirlo también en el scaffold. |

### 3.4 Salud

`/healthz` (vivo: no toca base ni caché) y `/readyz` (base y caché responden, 503 si no), sin autenticación y solo con `{"status":…}`. Se adoptan del scaffold. Los healthchecks de `api` y `backoffice` preguntan a `/healthz`; el script de despliegue observa `/readyz`. Las rutas antiguas `/api/health/*` (`routes/api.php:83-93`) quedan cortadas en el rol `api`.

### 3.5 Logs JSON sin PII

- El canal `stderr` ya escribe JSON (`config/logging.php:32-37`). El compose fija `LOG_CHANNEL=stderr`, y el entrypoint arranca Octane con `--log-level=warn` para que FrankenPHP no reemplace los logs de la app.
- **Correo:** en producción el mailer `log` volcaría correos con datos personales a stderr. El compose fija `MAIL_MAILER=array` hasta que se decida un proveedor. **Brecha del dueño:** no hay proveedor de correo, y sin él no hay recuperación de contraseña de personas ni aviso de cuenta borrada.
- Ya están vetados en el código de la bóveda los logs de identificadores o bytes (`VaultArchitectureTest`). **Falta** un candado general: una petición completa de cada ruta de `/api/v1` no deja en el log correo, IP ni cuerpo. Va en el plan del contrato público (P9).

### 3.6 Dos roles de servicio + worker

Misma imagen, cuatro servicios: `api`, `backoffice`, `worker` (`queue:work redis --queue=default`) y `scheduler`. `FronteraDeRol` es middleware global antepuesto: lista blanca en `api`, todo menos `/api/v1/*` en `backoffice`, sin frontera en `completo` (omisión: desarrollo y tests). Un valor desconocido responde 404 a todo. Se ensayó con las rutas reales de Calify (§Entregable 2).

### 3.7 Secretos como archivos

- `App\Support\Despliegue\SecretosDeArchivo` (del scaffold): por cada `X_FILE` que apunte a `/run/secrets/`, deja el contenido en `X` (`$_SERVER`/`$_ENV`, sin `putenv`). Un archivo ausente, ilegible o vacío aborta el arranque nombrando la variable, nunca el valor. Corre antes de `Application::configure`.
- **Lo que falta en infra-contabo:** el rol `islas` escribe los secretos **dentro de `app.env`** (plantilla `roles/islas/templates/app.env.j2`, que mezcla `islas_secretos.<slug>`), y el contrato vigente usa `env_file` en todos los servicios (README de infra, `:1693`). Hace falta escribir un archivo `0400` por secreto bajo `ISLA_SECRETOS`. **Trampa de rootless:** el contenedor corre como `82`, `999` o `65532`, y en Docker rootless esos UID son subUID del host. Un archivo cuyo dueño sea el usuario de la isla aparece dentro del contenedor como `root:root 0400` y el proceso no lo puede leer. El rol tiene que darle cada archivo al subUID que corresponda (tabla en `README-despliegue.md`, sección nueva del Entregable 2).
- Las rotaciones (APP_KEY, DB, Redis, token del túnel) siguen siendo un procedimiento escrito con recordatorio, como dice la factibilidad. **`APP_KEY` no se rota a la ligera:** cifra los datos de salud legibles con el cast `encrypted` (README-despliegue, «Calify»).

### 3.8 Gateway: qué falta en él y qué necesita la API para emitir la clave de sesión

**En el gateway (`hefesto-scaffold`, `gateway-go`)**, hechos del README de la rama `gateway-spec`:
- `X-Hefesto-Tenant` es obligatorio bajo `/api/v1` (`gateway-go/README.md:51-52`). No hay manejo de `OPTIONS`: buscar `OPTIONS`/`MethodOptions` en `internal/` no da resultados. **El preflight CORS del navegador no lleva la cabecera del tenant**, así que responde `400 invalid_tenant` y la PWA queda bloqueada.
- Todos los factores configurados se evalúan con lógica Y (`README.md:181`), sin lista de rutas exentas. **`/api/v1/csrf`, `/auth/login` y `/auth/register` ocurren antes de que exista una sesión**, así que no pueden llevar firma v2. Con el factor de sesión encendido, nadie podría iniciar sesión.
- Para el ensayo, el compose usa como factor **solo `HEFESTO_GW_ALLOW_CIDRS` = la subred fija de `net-public-edge`**: solo lo que llega por el túnel. A eso suma tasa por IP con Redis dedicado, normalización de ruta y validación de tenant. Firma v2 cuando exista el plan P8.

**En la API, para emitir la clave de sesión v2** (`README.md:65-93`):
1. El mismo secreto que el gateway (`HEFESTO_GW_SESSION_SECRET_FILE`, al menos 32 bytes, distinto de los demás), montado como archivo en `api`.
2. `POST /api/v1/gateway/session` con `auth:sanctum` y tope propio. Genera una sesión aleatoria de 16 a 64 caracteres `[A-Za-z0-9_-]`, que **no** sea el id de sesión de Laravel, con `exp` corto (≤ 24 h y ≤ la vida de la sesión de Laravel). Deriva `clave = HMAC-SHA256(secreto, "hefesto-gw/session-key/v1\n" + tenant + "\n" + sesión + "\n" + exp)` y entrega `{tenant, session, exp, key}` en hexadecimal.
3. Guarda `sesión → user_id, exp` en Redis, y con un middleware en `api` exige que el `X-Hefesto-Session` que escribió el gateway pertenezca al usuario autenticado (403 si no) y que `X-Hefesto-Tenant` sea `CALIFY_TENANT_ID`.
4. El cierre de sesión borra la entrada. El gateway no puede revocar una clave antes de su `exp` (`README.md:92-93`), pero la API sí corta.
5. Los vectores se **calculan** con un script independiente, no se copian del README (allí hay uno de ejemplo en `:97-121`).

**Límite que hay que decir:** la firma v2 protege la integridad y evita la repetición frente a un intermediario. **No protege de un XSS**, que firma lo que quiera (`README.md:88-91`).

---

## 4. El compose endurecido de la isla de Calify

Archivo: `docker-compose.endurecido.yml` en la raíz de `calify-fit-api`. Su contenido completo y verificado está en el plan del Entregable 2 (Tarea 4). Se validó con `docker compose --env-file <isla falsa> -f docker-compose.endurecido.yml config --quiet` → `CONFIG_OK`, y lo fijan 22 tests.

```
PWA (Pages) ─https─▶ Cloudflare ─túnel saliente─▶ cloudflared ─▶ gateway ─▶ api            (net-public-edge, net-api-core)
VPN 10.77.0.0/24 ─▶ Caddy borde (solo_vpn: 403 fuera) ─▶ 172.31.251.1:ISLA_PUERTO_ADMIN ─▶ backoffice
worker · scheduler ─▶ db · redis                                                            (net-workers, net-data-vault)
gateway ─▶ redis-gw                                                                         (net-gateway-state)
```

| Servicio | Redes | Usuario | Puertos | Secretos (archivo) |
|---|---|---|---|---|
| `cloudflared` (`2025.11.1@sha256:89ee50ef…`, `--token-file` comprobado con `tunnel run --help`) | `net-public-edge`, `net-tunnel-egress` | 65532 | — | `tunnel_token` |
| `gateway` (`${HEFESTO_GW_IMAGEN}`) | `net-public-edge`, `net-api-core`, `net-gateway-state` | 65532 | — | `redis_password`, `key_secret` |
| `redis-gw` (`redis:7-alpine@sha256:7f7d30b7…`, `noeviction`, sin persistencia) | `net-gateway-state` | 999 | — | `redis_password` |
| `api` (`HEFESTO_ROL=api`) | `net-api-core`, `net-data-vault` | 82 | — | app_key, db, redis, aws×2 |
| `backoffice` (`HEFESTO_ROL=backoffice`, `APP_URL=${ADMIN_URL}`) | `net-private-admin`, `net-data-vault` | 82 | **`${ISLA_BIND_IP}:${ISLA_PUERTO_ADMIN}:8000`** (el único) | ídem |
| `worker`, `scheduler` | `net-workers`, `net-data-vault` | 82 | — | ídem |
| `db` (`mariadb:11.8@sha256:d36f18d6…`, `container_name: ${ISLA_SLUG}-db`) | `net-data-vault` | 999 | — | db_password, db_root_password |
| `redis` (`redis:7-alpine@…`, AOF) | `net-data-vault` | 999 | — | redis_password |

- **Redes internas:** `net-public-edge`, `net-api-core`, `net-gateway-state`, `net-data-vault` y `net-workers`. **Con salida:** `net-tunnel-egress` (solo `cloudflared`, la «red de salida mínima del túnel») y `net-private-admin` (solo `backoffice`: Docker no publica puertos desde una red interna). El gateway, la API, el worker y los datos no tienen salida. `net-observability` no se declara: no hay stack de observabilidad en esta etapa. Se agrega cuando exista.
- **Endurecimiento en todos:** `read_only`, `cap_drop: [ALL]`, `no-new-privileges`, tmpfs solo en `/tmp` (y `/run/mysqld` en la base) con `noexec,nosuid,nodev`, `cpus`/`mem_limit`/`pids_limit`, `restart: unless-stopped`, sin `env_file`, sin `docker.sock`. El `Dockerfile` copia el binario de FrankenPHP para descartar su capacidad de archivo (con `cap_drop: ALL` no arranca).
- **Proxies de confianza:** la API confía en `172.30.77.0/28,172.30.77.16/28` (túnel y gateway) para ver la IP real. Sin eso, todas las personas comparten la IP del túnel y el mismo límite de intentos. El gateway confía en la subred del túnel. El backoffice confía en `ISLA_SUBRED` (contrato de la isla).
- **Mecanismo `solo_vpn` de infra-contabo** (`roles/islas/templates/isla.caddy.j2:8-11`): `@fuera_de_vpn not remote_ip {{ islas_vpn_subred }}` → `respond 403`. `remote_ip` es el par directo, nunca `X-Forwarded-For`. La isla declara `puertos: {admin: {puerto, dominio, solo_vpn: true}}` y el rol escribe `ISLA_PUERTO_ADMIN` en `app.env` (`app.env.j2:4-6`). El borde llega por `172.31.251.1` (`roles/islas/defaults/main.yml:53-56`), con ufw que solo deja pasar desde `172.31.251.2`. Defensa en profundidad en la app: CIDR VPN `10.77.0.0/24` + rechazo de `CF-Connecting-IP`.

### 4.1 Respaldo cifrado de base y blobs

- **Los blobs de la bóveda viven en la base**, así que el dump los incluye. No hay archivos de personas en S3.
- El rol `respaldos` de infra-contabo hace restic cifrado hacia R2 de `~/datos` y los volúmenes de la isla, más el dump declarado en `respaldo.dumps` contra el contenedor `${ISLA_SLUG}-db` (`roles/respaldos/vars/main.yml:19-31`; `files/respaldo:145-170`). Tiene prueba de restauración mensual (`defaults:90-96`).
- **Está apagado** (`respaldos_activo: false`, `roles/respaldos/defaults/main.yml:4`), la prueba de restauración también, y **no hay copia local** escrita (solo una propuesta «NO VERIFICADO», README de infra `:786-800`).
- Para Calify: declarar `respaldo: {plan, dumps: [{contenedor: califyfitapi-db, motor: mariadb|postgres}]}`, encender el rol y **probar una restauración antes del primer usuario real**. El dueño decide dónde vive la llave de restic, fuera del VPS (factibilidad, decisión 12). Los secretos de `ISLA_SECRETOS` se respaldan en sops, no con restic.

### 4.2 Despliegue con `/readyz` y vuelta a la etiqueta anterior

`tools/despliegue/desplegar-endurecido.sh <sha>` (Entregable 2, Tarea 5) hace lo siguiente:
1. `up -d --wait --no-build` de la revisión ya construida.
2. Observa `/readyz` de `api` y `backoffice` durante la ventana (`CHEQUEOS` × `INTERVALO`, 6 × 10 s por omisión).
3. Si algo falla, vuelve a la última revisión sana (`$ISLA_DATOS/.ultima-revision-endurecida`) y sale con 1. Si no había revisión anterior, detiene `cloudflared`, `gateway`, `api` y `backoffice` y sale con 1. Si la vuelta atrás también falla, sale con 3.
4. **No migra.** Una revisión con migraciones solo admite vuelta atrás si la anterior entiende el esquema nuevo (factibilidad: «el rollback de código con esquema ya migrado es el caso que rompe»).

La limpieza semanal de la isla conserva 3 etiquetas (`roles/islas/defaults/main.yml:130-131`): son las revisiones a las que se puede volver. Engancharlo a `desplegar.yml` y `migrar.yml` es el plan P6, porque hoy esos workflows y `HigieneDeDespliegueTest.php:232-246` exigen `docker-compose.prod.yml`.

---

## 5. Lista ordenada de «calify arriba»

**Ensayo** = API y PWA de ensayo en internet, sin usuarios reales ni datos reales. **Público** = abrir el registro a personas.

### 5.1 Planes sellados necesarios

| # | Repo · slug propuesto | Qué entrega | Depende de | Ensayo | Público |
|---|---|---|---|---|---|
| P1 | `calify-fit-api` · `calify-despliegue-endurecido` | **Entregable 2**: secretos por archivo, `/healthz`/`/readyz`, roles `api`/`backoffice`, compose endurecido de la isla, script de despliegue con `/readyz` y vuelta atrás, guía | `feature/codex-sync-opaco` | **Bloquea** | Bloquea |
| P2 | `calify-fit-api` · `calify-postgres` | Motor PostgreSQL: contenedor de tests propio (`calify-fit-api-app-postgres`), `bytea` leído como flujo en la bóveda, conversión del compose endurecido (`aplicar-motor-db.php`, como el `fc4c2da` del scaffold), CI y candados que fijan `mariadb` | P1 | Recomendado | **Bloquea** |
| P3 | `hefesto-scaffold` · `gateway-preflight-y-publicas` | `OPTIONS` de preflight sin tenant ni firma (sin llegar al upstream, o hasta él sin credenciales); lista configurable de rutas previas a la sesión (`/api/v1/csrf`, `/api/v1/auth/*`) exentas de firma pero no de tasa ni de tenant | rama `gateway-spec` | **Bloquea** | Bloquea |
| P4 | `calify-fit-api` · `calify-gateway-tenant` | `CALIFY_TENANT_ID` + middleware que exige `X-Hefesto-Tenant` igual (fail-closed) en el rol `api`; CORS: `X-Hefesto-Tenant` y `X-Hefesto-Gateway-Signature` en `allowed_headers` | P1, P3 | **Bloquea** | Bloquea |
| P5 | `infra-contabo` · `isla-calify-tunel` | Isla `califyfitapi`: secretos como archivos en `ISLA_SECRETOS` con el subUID correcto, modo sin puerto web público (entrada por túnel), puerto `admin` con `solo_vpn: true`, variables nuevas en `app.env`, imagen del gateway (`HEFESTO_GW_IMAGEN`), cortafuegos de salida para `cloudflared`, `respaldo.dumps` | P1 | **Bloquea** | Bloquea |
| P6 | `calify-fit-api` · `calify-workflow-endurecido` | `desplegar.yml`/`migrar.yml` con el compose endurecido y el script de P1; actualizar `HigieneDeDespliegueTest`/`WorkflowDeDespliegueTest`; construir la imagen y verificar que no lleve `.env` ni `auth.json` | P1, P5 | **Bloquea** | Bloquea |
| P7 | `calify-fit` (PWA) · `pwa-api-ensayo` | Enviar `X-Hefesto-Tenant`; `PUBLIC_API_BASE_URL` del ensayo; arreglar o borrar el `pages.yml` roto | P4 | **Bloquea** | Bloquea |
| P8 | `calify-fit-api` + `calify-fit` · `gateway-sesion-v2` | `POST /api/v1/gateway/session`, enlace sesión↔usuario en Redis, secreto compartido por archivo, vectores calculados; la PWA firma v2; el gateway con factor de sesión encendido | P3, P4, P7 | — | **Bloquea** |
| P9 | `calify-fit-api` · `calify-contrato-publico` | Cerrar las rutas de datos legibles (o pasarlas a enteros), retirar Headless, webhook CMS, onboarding y la observabilidad antigua, y candado de logs sin PII por ruta | P2 | — | **Bloquea** |
| P10 | `calify-fit` · cliente de sincronización de la bóveda (ya en diseño) | La PWA usa `/vault*` | P8 | — | **Bloquea** |
| P11 | `calify-fit-api` · `calify-ci-verde` | Dejar verde el CI del esqueleto (Pint+Pest y E2E rojos también en dependabot) y fusionar el PR #6 (Laravel 13.42.0, CVE) | — | **Bloquea** (la API queda expuesta a internet) | Bloquea |

Orden sugerido para el ensayo: **P1 → (P11 en paralelo) → P3 → P4 → P5 → P6 → P7** (P2 entre P1 y P5 si se quiere ensayar con el motor final). Antes de fusionar a `main` falta además la cadena de PR (`calify-estado-y-ruta`, «Orden de fusión»): cambiar la base del PR #7 a `feature/backend-api` y publicar `feature/codex-sync-opaco`.

### 5.2 Lo que solo puede hacer el dueño

| Tarea | Ensayo | Público |
|---|---|---|
| **Token de Cloudflare Tunnel**: crear el túnel, guardar el token en sops y apuntar el nombre público de la API de ensayo a `http://gateway:8080` | **Bloquea** | Bloquea |
| **Dominios y DNS**: API de ensayo, PWA de ensayo como dominio propio en Pages bajo `hefesto-studio.cl` (las vistas previas `pages.dev` no inician sesión), dominio del panel resoluble desde la VPN | **Bloquea** | Bloquea |
| **VPS y la isla**: revisar recursos, aplicar infra-contabo (`make apply TAGS=firewall,islas`), registrar el runner, environment `produccion` con revisor y `DESPLIEGUE_ISLA=true` | **Bloquea** | Bloquea |
| **Secretos** en sops (APP_KEY, DB, Redis, gateway, túnel) y **bucket S3/R2** con sus llaves | **Bloquea** | Bloquea |
| **Primera puesta en marcha**: primer despliegue, revisar el SQL y correr `migrar.yml`, crear la cuenta de administración (con `CALIFY_REGISTRATION_ENABLED` solo el rato necesario) | **Bloquea** | Bloquea |
| **Texto del consentimiento de salud** publicado (`app/Console/Commands/PublishHealthConsentText.php`): para el ensayo basta un borrador marcado como tal | **Bloquea** (borrador) | Bloquea (texto final) |
| **Respaldo**: encender `respaldos` para la isla, decidir dónde vive la llave y **probar una restauración** | — | **Bloquea** |
| **Revisión criptográfica humana** de la bóveda (PWA #4 y servidor) y de la sesión v2 | — | **Bloquea** |
| **Textos legales**: política de privacidad y términos (Ley 21.719: base de licitud, finalidad, encargados como Cloudflare, Contabo y R2, jurisdicción de los datos) | — | **Bloquea** |
| **Proveedor de correo** (sin él, `MAIL_MAILER=array`: no hay recuperación de contraseña ni avisos) | — | **Bloquea** |
| **Pruebas en teléfono real** y auditoría humana de accesibilidad | — | **Bloquea** |
| **Webpay / Stripe**: cuentas y contrato, solo si se cobra desde el día uno (el plan de pagos aún no existe) | — | Solo si se cobra |

### 5.3 Riesgos que conviene tener presentes

- **Proceso del host que llega al puerto del panel:** cualquier proceso local puede abrir `172.31.251.1:<puerto>` por `lo` (riesgo residual documentado en `README-despliegue.md`, «Riesgo residual»). Con el panel, eso es más grave que con la web pública. Lo mitigan el CIDR VPN de la app (que confía en `ISLA_SUBRED`, donde ese proceso podría falsear `X-Forwarded-For`), la MFA y el rechazo de `CF-Connecting-IP`. Hay que revisarlo en P5.
- **Quien tenga el token del túnel lo levanta** (factibilidad H35): va en sops y como archivo `0400`, nunca en el `.env`.
- **El gateway sin firma (ensayo) no autentica peticiones**: solo filtra por origen (el túnel), tasa y forma. La autenticación sigue siendo Sanctum. Por eso P8 bloquea abrir al público.
- **Cloudflare ve el tráfico en claro** (termina TLS). Lo de salud que va en la bóveda viaja cifrado por la PWA. Lo de las rutas legibles, no. Es otra razón para P9 y debe constar en la política de privacidad.
