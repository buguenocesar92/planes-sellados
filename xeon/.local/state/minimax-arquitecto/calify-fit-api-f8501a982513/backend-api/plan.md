# Plan `backend-api` — API Laravel de Calify & Fit (repo nuevo `calify-fit-api`)

Spec: `docs/superpowers/specs/2026-11-11-calify-cierre-design.md` (etapa `backend-api`). Entidad: KraftDo/Hefesto,
cuenta GitHub `buguenocesar92`. **Nada de `~/Dev/muni` se lee, copia ni toca.**

**Dónde se trabaja.** Este plan vive en el repo del frontend (`/home/cesar/Dev/personal/calify-fit`) porque el backend
todavía no existe. **El constructor trabaja en `/home/cesar/Dev/personal/calify-fit-api`** (lo crea la Tarea 1) y **no
modifica ningún archivo de `calify-fit`** (hay otra sesión con cambios sin commitear ahí). Tras la Tarea 1 el
coordinador copia este plan a `calify-fit-api/.superpowers/minimax/backend-api/plan.md` y lo re-sella allí (el estado
del arquitecto se indexa por la ruta del repo).

**Entorno y comandos.** `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Dentro de `calify-fit-api`:

- Stack de desarrollo: `COMPOSER_AUTH_FILE=$HOME/.config/composer/auth.json make up` (los paquetes `hefesto/*` son
  privados; el archivo existe en el host, **no se copia al repo ni se imprime**).
- Un archivo de test: `tools/dev/test-aislado.sh backend-api <ruta-del-test>` (contenedor desechable con base propia;
  no pisa a otras sesiones). Suite completa: `make test`.
- PHPStan: `docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G`. Formato: `make pint-test`.
- Toda verificación se registra con `bash $S/verificar.sh backend-api <N|final> [--rojo] '<comando>'`.
- Commits en español, uno por tarea, con `git commit --only -- <rutas>`, **sin** `Co-Authored-By` ni atribución a IA.
- Código y nombres en inglés; mensajes al usuario y descripciones de test en español.
- Antes de escribir código de Laravel/Sanctum/Filament/spatie: consultar `context7`/Boost y el `vendor/` instalado.
  **No se afirma ninguna firma de memoria.** Donde este plan dice «comprobar en vendor», es obligatorio.

**Regla sobre los candados del scaffold.** El proyecto generado trae ~150 tests que fijan decisiones de seguridad. La
suite completa debe quedar en verde. **No se borra ni se relaja ningún candado**, con una única excepción escrita en la
Tarea 2 (`ApiExigeSegundoFactorTest`). Si otro candado choca con este plan, el constructor **se detiene y lo reporta**
con el nombre del test y el mensaje; no lo edita.

**Tests literales.** Los tests de cada tarea se escriben primero y exactamente como están. Si un helper de test del
framework no existe con esa firma en la versión instalada, se ajusta solo esa línea, sin debilitar la aserción, y se
anota en `verificacion.txt`.

## Diagnóstico

Versiones reales (leídas, no supuestas):

- Generador: `/home/cesar/Dev/personal/hefesto-scaffold` (repo `buguenocesar92/hefesto-scaffold`). Los directorios
  `~/Dev/scaffold-cli`, `~/Dev/scaffold-inertia` y `~/Dev/scaffold-laravel-filament-pwa` son cascarones: solo contienen
  `docker/mariadb-init/`, sin README, `composer.json` ni binario. No sirven para generar.
- El checkout local del scaffold está en `feature/headless-api-openapi-contract`, con cambios sin commitear y **muy por
  detrás de `origin/main`** (`1d6cb12`; `git diff --stat origin/main HEAD` = 191 archivos, 16 308 líneas menos). Se
  genera desde `origin/main` exportado, sin mover ese checkout.
- `composer.json` de `origin/main`: `php ^8.4`, `laravel/framework ^13.0`, `filament/filament ^5.10.1`,
  `bezhansalleh/filament-shield ~4.2.0`, `pestphp/pest ^4.7`, `larastan/larastan ^3.10`. `composer.lock` del checkout
  local (referencia): Laravel 13.30.1, Filament 5.11.0, Livewire 4.4.8, Pest 4.7.8, PHPStan 2.3.1, Larastan 3.10.0,
  Octane 2.19.1. Imagen: `dunglas/frankenphp:1.13.1-php8.5-alpine`. `phpstan.neon`: `level: 8`.
- El scaffold **no trae** `laravel/sanctum`, `spatie/laravel-data` ni `spatie/laravel-typescript-transformer`. El preset
  `inertia-react` (`tools/aplicar-frontend-inertia-react.php:120-129`) fija `spatie/laravel-data ^4.23` y
  `spatie/laravel-typescript-transformer ^3.3`; `hefesto-portal/composer.lock` los tiene en 4.23.0 y 3.3.0. Sanctum
  v4.3.3 está instalado en `hefesto-laravel-mfa`; su compatibilidad con Laravel 13 la resuelve Composer (no se fija a mano).
- Comando real (`./scaffold new --help`): `new <nombre> [<destino>] --shared=hefesto [--frontend=livewire|inertia-react]
  [--db=mariadb|postgres] [--preset=completo] [--con=…] [--port=…] [--no-up] [--no-git] [--no-assets]
  [--repos-locales[=DIR]] [--desde=scaffold.json] [--dry-run] [--json]`. `presets/esquema.json` admite además
  `frontend: astro-react`. Los flags `--shared=hefesto --frontend=inertia-react --db=postgres` que sugiere
  `docs/HEFESTO-INTEGRATION.md:7` existen, pero no son los correctos aquí (ver decisiones).
- Dry-run ejecutado desde `origin/main`: `Slug: calify-fit-api`, `Destino: /home/cesar/Dev/personal/calify-fit-api`,
  `Base: mariadb`, puertos `app=8021 db=8022`.

Lo que hay que integrar del `backend-kit` y por qué no se copia tal cual:

- `backend-kit/app/Http/Controllers/Api/V1/CalifyController.php:23-65` — login y registro duales cookie/token; el token
  bearer vive en JS. Se elimina el modo token.
- `CalifyController.php:214-246` — `journal` usa el `id` que manda el cliente como clave primaria (`updateOrInsert`
  con `'id' => $v['id']`): un cliente puede provocar colisión con la fila de otro usuario. Además no acepta
  `energy` ni `cravings` y no hay lectura.
- `CalifyController.php:79-96` — `dashboard` devuelve `stepGoal: null` y `cleanStreakDays: 0` fijos.
- `CalifyController.php:309-340` y migración `2026_10_29_000001_create_calify_tables.php:28-36,62-69` — hábitos
  (sin alcohol / sin pan), estrés, sueño y ánimo se guardan **en claro**.
- `backend-kit/routes/api.php:8-24` — sin perfil, sin historial de pánico, sin lectura del diario, sin borrado ni
  exportación. `docs/FUNCIONALIDADES.md` §4 lo lista como huecos.
- `backend-kit/config/cors.php:14` — origen por omisión `https://calify.cesarbugueno.dev` (no es el dominio real).
- `backend-kit/app/Http/Middleware/RestrictAdminToTailscale.php:18-22` — asume CGNAT de Tailscale y lee `env()` en
  tiempo de petición. `backend-kit/compose.coolify-tunnel.yaml` usa `cloudflared` y PostgreSQL. **No se usan** (ver
  decisiones 1 y 6).
- `src/services/api.ts:13-17,71-72` — la PWA lee `XSRF-TOKEN` de `document.cookie` y lo manda en `X-XSRF-TOKEN`.
  `src/types/domain.ts` todavía no tiene `energy`, `cravings` ni `treatmentReminder` (los añade la etapa `funciones-pwa`).

Lo que el scaffold ya resuelve y este plan reutiliza:

- `routes/api.php` del scaffold monta la Headless API en `api/v1/{openapi.json,schema,resources/…}` y
  `api/health/{live,ready}`. No colisionan con las rutas de Calify, pero la Headless API expone por token cualquier
  `Resource` de Filament: los datos de salud no deben tener `Resource`.
- `tests/Feature/ApiExigeSegundoFactorTest.php` (tercer test): toda ruta `api/*` debe llevar el middleware `mfa`.
- `app/Http/Middleware/EnsureVpnOrTunnelAccess.php` + `config/headless.php` (`HEFESTO_ADMIN_VPN_ONLY`,
  `HEFESTO_VPN_CIDRS`): frontera de red del panel configurable por entorno y cerrada por omisión.
- `config/proxies.php` + `App\Support\Seguridad\ProxiesDeConfianza`: `TRUSTED_PROXIES` falla cerrado y rechaza rangos
  más anchos que /16.
- `Dockerfile` (FrankenPHP/Octane multi-stage) y `docker-compose.prod.yml` (isla rootless: un solo `ports:` en
  `${ISLA_BIND_IP}:${ISLA_PUERTO}:8000`, Redis con `--requirepass`), `desplegar.yml`, `migrar.yml`.
- `Hefesto\Shared\Casts\EncryptedSeguro` (paquete `hefesto/laravel-shared`): ante un fallo de descifrado **devuelve el
  valor crudo**.

### Decisiones de arquitectura (tomadas por el arquitecto y el coordinador)

1. **Despliegue = isla Docker rootless en Contabo** (rol `islas` de `infra-contabo`, patrón `hefesto-portal`). Borde:
   Cloudflare proxy → Caddy `vps-ingress` → isla. **Sin Coolify, sin Cloudflare Tunnel, sin Tailscale.** El panel se
   restringe por CIDR configurable (`HEFESTO_VPN_CIDRS=10.77.0.0/24`, WireGuard).
2. **Comando de generación:** `--frontend=livewire` (valor por omisión). `astro-react` añadiría `frontend-astro/`, un
   workflow de Cloudflare Pages y sidecars `cloudflared`/`tailscale`: el frontend ya existe en otro repo y el túnel no
   se usa. `inertia-react` añadiría una consola `/consola` que nadie pidió.
3. **Base de datos: MariaDB 11.** Es el motor por omisión del scaffold, el del stack de César y el que respalda el rol
   `islas`. `--db=postgres` existe «para graduar un MVP que nació en Supabase sin cambiar de motor»: Calify no nació en
   Supabase y no hay datos que migrar. El PostgreSQL del kit venía de un compose que ya no se usa. Las migraciones
   usan tipos portables y `MigracionesPortablesTest` las corre en ambos motores.
4. **Sesión host-only.** `SESSION_DOMAIN` vacío (nunca `.hefesto-studio.cl`: lo comparten ~50 MVPs y un XSS en
   cualquiera podría fijar o pisar la cookie). Cookie `__Host-calify_session`, `Secure`, `HttpOnly`, `SameSite=Lax`,
   `path=/`. Como la PWA no puede leer una cookie de otro host, **el token CSRF se entrega en el cuerpo de
   `GET /api/v1/csrf`** y la PWA lo devuelve en `X-XSRF-TOKEN` (en claro, sin cifrar).
5. **Solo cookie.** No hay tokens bearer para la PWA: `auth_mode=token` responde 422. `auth:sanctum` autentica por la
   sesión del guard `web`; el modelo `User` no necesita `HasApiTokens`.
6. **Cifrado: cast nativo `encrypted` / `encrypted:array`, no `EncryptedSeguro`.** La base nace vacía: no hay texto
   plano heredado que tolerar, y con datos de salud se quiere que un ciphertext manipulado o escrito con otra
   `APP_KEY` **falle**, no que se devuelva crudo. Se cifra todo lo que describe salud (peso, diario completo, pánico,
   comidas, pauta, hábitos, perfil). Quedan en claro `user_id`, fechas, y `steps`/`walk_minutes` (se incrementan de
   forma atómica con bloqueo de fila y son el dato menos sensible).
7. **Cuentas de paciente ≠ cuentas del panel.** El login de la API rechaza a cualquier usuario con rol (los del
   panel pasan por MFA en `/admin`). La API nunca escribe `auth.two_factor_verified` en la sesión.
8. **Registro cerrado por omisión** (`CALIFY_REGISTRATION_ENABLED=false`): es una app personal; se abre solo para crear
   la cuenta.
9. **Contratos nuevos asumidos** (la etapa `funciones-pwa` debe alinearse): `JournalEntry.energy` y
   `JournalEntry.cravings` = entero 1–5 o `null`, opcionales en la entrada; `HealthProfile.treatmentReminder` = texto
   de hasta 300 caracteres; `HealthProfile.consentedAt` = fecha ISO puesta por el servidor la primera vez que
   `acceptedDisclaimer` es `true` (base de licitud, Ley 21.719); `POST /panic/trigger` acepta `duration_seconds` opcional.
10. **`ShouldQueue`:** la notificación de cuenta eliminada va en cola. El job de análisis de comida es de la etapa
    `ia-foto`; aquí `meals/analyze` guarda el registro en `review` y descarta la foto.

### Contrato HTTP (todas bajo `/api/v1`, nombre de ruta `calify.*`, sobre `{success, data, message}`)

| Método | Ruta | Middleware extra | `data` |
|---|---|---|---|
| GET | `/csrf` | `throttle:30,1` | `{ token }` |
| POST | `/auth/register` | `throttle:3,1` | `Session` |
| POST | `/auth/login` | `throttle:5,1` | `Session` |
| POST | `/auth/logout` | auth | `null` |
| GET | `/me` | auth | `Session` |
| DELETE | `/me` | auth, `throttle:3,1` | `null` |
| GET | `/me/export` | auth, `throttle:5,1` | exportación |
| GET | `/health/dashboard` | auth | `DashboardData` |
| POST | `/health/activity` | auth | `{ steps, walkMinutes }` |
| POST | `/meals/analyze` | auth, `throttle:10,1` | `MealAnalysis` |
| POST | `/panic/trigger` | auth | `{ id }` |
| GET | `/panic/events` | auth | `PanicEvent[]` |
| GET | `/audio/playlists` | auth | `Track[]` (vacío) |
| GET | `/weight/history` | auth | `WeightEntry[]` |
| POST | `/weight` | auth | `WeightEntry` |
| GET | `/journal` | auth | `JournalEntry[]` |
| POST | `/journal` | auth | `JournalEntry` |
| GET, POST | `/nutrition/plan` | auth | `NutritionPlan` |
| GET, POST | `/habits` | auth | `HabitEntry[]` / `HabitEntry` |
| GET, PUT | `/profile` | auth | `HealthProfile` |

«auth» = `auth:sanctum` + `throttle:60,1`. **Todas** llevan `sin-cache`. Ninguna ruta recibe un identificador de
registro en la URL: cada consulta parte de `$request->user()`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son controladores delgados sobre modelos Eloquent con una sola
  implementación de cada cosa. No hay tres variantes de nada: un solo modo de autenticación (se elimina el dual
  cookie/token en vez de abstraerlo con *Strategy*), un solo almacén, un solo formato de exportación. Un *Repository*
  sobre Eloquent duplicaría la capa sin segundo consumidor; un *Facade* para la respuesta es un método estático de
  cinco líneas (`ApiResponse::ok`). Las Data classes de spatie son DTO por convención del stack, no un patrón añadido.
  La política única `HealthRecordPolicy` registrada para ocho modelos es reutilización directa, no *Template Method*.

## Tarea 1 — Repo privado, esqueleto generado y CI

**Directorio:** se crea `/home/cesar/Dev/personal/calify-fit-api`. Rama inicial `main`; el trabajo de las tareas 2–6
va en `feature/backend-api`, creada desde `develop`.

**Pasos (en este orden):**

1. Generar desde `origin/main` del scaffold sin mover su checkout:

   ```bash
   SCAF="$(mktemp -d)/hefesto-scaffold" && mkdir -p "$SCAF"
   git -C /home/cesar/Dev/personal/hefesto-scaffold fetch origin main
   git -C /home/cesar/Dev/personal/hefesto-scaffold archive origin/main | tar -x -C "$SCAF"
   ln -s /home/cesar/Dev/personal/hefesto-scaffold/vendor "$SCAF/vendor"   # el generador solo necesita symfony/console
   "$SCAF/scaffold" new "Calify Fit API" /home/cesar/Dev/personal --shared=hefesto --db=mariadb --no-up --no-git --dry-run
   "$SCAF/scaffold" new "Calify Fit API" /home/cesar/Dev/personal --shared=hefesto --db=mariadb --no-up --no-git
   ```

   El dry-run debe decir `Slug: calify-fit-api` y `Destino: /home/cesar/Dev/personal/calify-fit-api`. **No** se usa
   `--repos-locales` (el proyecto se va a desplegar). No se inventan flags.
2. `cd /home/cesar/Dev/personal/calify-fit-api && git init -b main` y commit inicial («Esqueleto generado con
   hefesto-scaffold (origin/main 1d6cb12)»). Antes de commitear: `git status` no debe listar `.env`, `auth.json` ni `vendor/`.
3. `COMPOSER_AUTH_FILE=$HOME/.config/composer/auth.json make up`, luego `make test` y PHPStan: la línea base del
   esqueleto debe estar en verde **antes** de tocar nada. Si no lo está, detenerse y reportar.
4. Dependencias (dentro del contenedor `app`, sin fijar versiones a mano más allá de las del preset del scaffold):
   `composer require laravel/sanctum spatie/laravel-data:^4.23 spatie/laravel-typescript-transformer:^3.3`. Publicar la
   configuración y la migración de Sanctum con el comando que documente la versión instalada (comprobar en
   `vendor/laravel/sanctum`). Registrar las versiones resueltas (`composer show laravel/sanctum spatie/laravel-data
   spatie/laravel-typescript-transformer`) en `verificacion.txt`.
5. Configuración:
   - `config/calify.php`: `frontend_url` (`env('FRONTEND_URL', 'https://calify.hefesto-studio.cl')`),
     `frontend_dev_url` (`env('FRONTEND_DEV_URL')`), `registration_enabled` (`(bool) env('CALIFY_REGISTRATION_ENABLED', false)`).
   - `config/cors.php`: `paths => ['api/v1/*']`; `allowed_methods => ['GET','POST','PUT','DELETE','OPTIONS']`;
     `allowed_origins` = `frontend_url` más `frontend_dev_url` si existe (leídos con `env()` igual que arriba; la
     configuración no puede llamar a `config()`); `allowed_origins_patterns => []`; `allowed_headers =>
     ['Content-Type','X-Requested-With','Accept','Origin','X-XSRF-TOKEN']`; `exposed_headers => []`; `max_age => 7200`;
     `supports_credentials => true`. El archivo no menciona `cesarbugueno.dev`.
   - `config/sanctum.php`: `stateful` desde `SANCTUM_STATEFUL_DOMAINS` con valor por omisión
     `calify.hefesto-studio.cl`; `guard => ['web']`.
   - `.env.example`: añadir `FRONTEND_URL`, `FRONTEND_DEV_URL`, `SANCTUM_STATEFUL_DOMAINS`,
     `CALIFY_REGISTRATION_ENABLED=false`; fijar `HEFESTO_HEADLESS_API_ENABLED=false`, `HEFESTO_ADMIN_VPN_ONLY=true`,
     `HEFESTO_VPN_CIDRS=10.77.0.0/24`. Sin valores secretos. `EnvExampleCompletoTest` debe seguir en verde.
6. Repo remoto (la cuenta activa de `gh` es `muni-graneros`; **nunca `gh auth switch`**):

   ```bash
   GH_TOKEN="$(gh auth token --user buguenocesar92)" gh repo create buguenocesar92/calify-fit-api --private \
     --description "API de Calify & Fit (Laravel + Sanctum + Filament)"
   git remote add origin git@github.com:buguenocesar92/calify-fit-api.git
   ```

   `desplegar.yml` se dispara con `push` a `main` y la isla aún no existe (su job espera un runner propio que no
   hay, así que quedaría en cola). Orden: `git push -u origin main`; **inmediatamente** `GH_TOKEN=… gh workflow
   disable desplegar.yml -R buguenocesar92/calify-fit-api` y lo mismo con `migrar.yml`; `gh run list` y cancelar
   cualquier ejecución de despliegue que haya quedado. Después crear `develop` desde `main` y publicarla. El hook
   `pre-push` (strix-guard) **no se salta con `--no-verify`**: si bloquea por el pin, reportarlo.
   Si el constructor no tiene red, deja el repo local listo y el coordinador ejecuta este paso.
7. CI: el `ci.yml` del scaffold (Pint, PHPStan, `composer audit`, Pest con MariaDB + PostgreSQL + Redis, Trivy,
   gitleaks) se conserva sin cambios. Necesita el secreto `COMPOSER_GH_TOKEN` (token de solo lectura sobre
   `hefesto-laravel-*`); **no se usa el token de `gh` como secreto**. Si el secreto no está, se reporta como pendiente.

**Archivos:** todo el árbol generado; `composer.json`, `composer.lock`, `config/calify.php`, `config/cors.php`,
`config/sanctum.php`, migración de Sanctum, `.env.example`, `tests/Feature/Calify/SkeletonTest.php` (nuevo, exacto).

**Test de aceptación:** `tests/Feature/Calify/SkeletonTest.php`

```php
<?php

it('trae las dependencias de la API', function () {
    $composer = json_decode((string) file_get_contents(base_path('composer.json')), true);

    expect($composer['require'])->toHaveKeys([
        'laravel/sanctum',
        'spatie/laravel-data',
        'spatie/laravel-typescript-transformer',
        'filament/filament',
    ]);
});

it('CORS solo admite el origen de la PWA y con credenciales', function () {
    expect(config('cors.paths'))->toBe(['api/v1/*'])
        ->and(config('cors.supports_credentials'))->toBeTrue()
        ->and(config('cors.allowed_origins_patterns'))->toBe([])
        ->and(config('cors.allowed_origins'))->toContain('https://calify.hefesto-studio.cl')
        ->and(config('cors.allowed_origins'))->not->toContain('*')
        ->and(config('cors.allowed_headers'))->toContain('X-XSRF-TOKEN')
        ->and((string) file_get_contents(config_path('cors.php')))->not->toContain('cesarbugueno.dev');
});

it('una petición de otro origen no recibe permiso de CORS', function () {
    config()->set('cors.allowed_origins', ['https://calify.hefesto-studio.cl']);

    $ajeno = $this->withHeaders([
        'Origin' => 'https://calify.cesarbugueno.dev',
        'Access-Control-Request-Method' => 'POST',
    ])->options('/api/v1/auth/login');

    expect($ajeno->headers->get('Access-Control-Allow-Origin'))->not->toBe('https://calify.cesarbugueno.dev')
        ->and($ajeno->headers->get('Access-Control-Allow-Origin'))->not->toBe('*');

    $propio = $this->withHeaders([
        'Origin' => 'https://calify.hefesto-studio.cl',
        'Access-Control-Request-Method' => 'POST',
    ])->options('/api/v1/auth/login');

    expect($propio->headers->get('Access-Control-Allow-Origin'))->toBe('https://calify.hefesto-studio.cl')
        ->and($propio->headers->get('Access-Control-Allow-Credentials'))->toBe('true');
});

it('el registro nace cerrado y Sanctum solo conoce el dominio de la PWA', function () {
    $ejemplo = (string) file_get_contents(base_path('.env.example'));

    expect($ejemplo)->toContain('CALIFY_REGISTRATION_ENABLED=false')
        ->and($ejemplo)->toContain('HEFESTO_HEADLESS_API_ENABLED=false')
        ->and($ejemplo)->toContain('HEFESTO_ADMIN_VPN_ONLY=true')
        ->and($ejemplo)->toContain('HEFESTO_VPN_CIDRS=10.77.0.0/24')
        ->and($ejemplo)->not->toMatch('/^SESSION_DOMAIN=\.\S+/m')
        ->and(config('sanctum.guard'))->toBe(['web']);
});

it('la base del proyecto es MariaDB', function () {
    $manifiesto = json_decode((string) file_get_contents(base_path('scaffold.json')), true);

    expect($manifiesto['entidad'])->toBe('hefesto')
        ->and($manifiesto['db'] ?? 'mariadb')->toBe('mariadb')
        ->and($manifiesto['frontend'] ?? 'livewire')->toBe('livewire');
});
```

**Verificación:**

- `bash $S/verificar.sh backend-api 1 --rojo 'cd /home/cesar/Dev/personal/calify-fit-api && tools/dev/test-aislado.sh backend-api tests/Feature/Calify/SkeletonTest.php'` (antes de la configuración).
- `bash $S/verificar.sh backend-api 1 'cd /home/cesar/Dev/personal/calify-fit-api && tools/dev/test-aislado.sh backend-api tests/Feature/Calify/SkeletonTest.php'` → 5 tests pasan.
- `bash $S/verificar.sh backend-api 1 'cd /home/cesar/Dev/personal/calify-fit-api && make test'` → suite completa del scaffold en verde.
- `bash $S/verificar.sh backend-api 1 'cd /home/cesar/Dev/personal/calify-fit-api && docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G'` → `[OK] No errors`.
- `bash $S/verificar.sh backend-api 1 'GH_TOKEN="$(gh auth token --user buguenocesar92)" gh repo view buguenocesar92/calify-fit-api --json visibility,defaultBranchRef -q ".visibility + \" \" + .defaultBranchRef.name"'` → `PRIVATE main`.

## Tarea 2 — Sesión host-only, CSRF en el cuerpo y autenticación

**Archivos:** `bootstrap/app.php`, `config/sanctum.php`, `app/Http/Middleware/VerifyPwaCsrfToken.php` (nuevo),
`app/Http/Controllers/Api/V1/AuthController.php` (nuevo), `app/Http/Controllers/Api/V1/CsrfController.php` (nuevo),
`app/Support/ApiResponse.php` (nuevo), `app/Data/Calify/SessionData.php` y `SessionUserData.php` (nuevos),
`routes/api.php`, `tests/Pest.php`, `tests/Feature/ApiExigeSegundoFactorTest.php` (una línea),
`tests/Feature/Calify/SessionAndCsrfTest.php` y `tests/Feature/Calify/AuthTest.php` (nuevos, exactos).

**Reglas de implementación:**

- `bootstrap/app.php`: activar el modo SPA de Sanctum en el grupo `api` (`statefulApi()`; comprobar en vendor). No se
  toca nada más de ese archivo.
- `config/sanctum.php` → `middleware.validate_csrf_token` apunta a `App\Http\Middleware\VerifyPwaCsrfToken`
  (comprobar el nombre exacto de la clave en `vendor/laravel/sanctum/config/sanctum.php`).
- `VerifyPwaCsrfToken` es una clase **independiente** (no hereda del middleware CSRF del framework, que se salta en
  tests y espera el token cifrado): los métodos `GET`, `HEAD` y `OPTIONS` pasan; en el resto compara con
  `hash_equals` el token de la sesión contra la cabecera `X-XSRF-TOKEN` (texto en claro) y responde **419** si falta o
  no coincide. No emite la cookie `XSRF-TOKEN`.
- `GET /api/v1/csrf`: si la petición no trae sesión (no viene del origen de la PWA) → 400 `Origen no autorizado.`;
  si la trae → `{ token: <token de la sesión> }`.
- `ApiResponse::ok(mixed $data, string $message = 'OK'): JsonResponse` → `{success: true, data, message}`.
- Login: valida `email`, `password`, `auth_mode` (`nullable|in:cookie`). Sin sesión → 400. Credenciales inválidas,
  correo desconocido **o usuario con algún rol** → 422 con `errors.email = ['Credenciales inválidas.']` (mismo mensaje
  en los tres casos). Éxito: `Auth::guard('web')->login($user)`, regenerar el id de sesión, responder
  `Session { token: '', user: { id: string, name } }`. **Nunca** escribe `auth.two_factor_verified`.
- Registro: si `config('calify.registration_enabled')` es falso → 403 `El registro está cerrado.`. Valida `name`
  (≤100), `email` (`email:rfc`, ≤190, único), `password` (12–200), `auth_mode` (`nullable|in:cookie`). Crea el usuario
  sin rol e inicia sesión igual que el login.
- Logout: cierra el guard `web`, invalida la sesión y regenera el token.
- `GET /api/v1/me`: devuelve `Session` del usuario autenticado.
- Rutas: se **añaden** al final de `routes/api.php` en un grupo `prefix('v1')->name('calify.')` con `sin-cache`; no se
  modifica ninguna ruta existente.
- `tests/Feature/ApiExigeSegundoFactorTest.php`, tercer test: añadir **solo** esta línea a la cadena, antes del
  `->reject` existente: `->reject(fn ($ruta): bool => str_starts_with((string) $ruta->getName(), 'calify.'))`, con un
  comentario que diga por qué (cuentas de paciente sin acceso al panel; el candado equivalente es
  `AuthTest` → «toda ruta calify exige sesión»). Ningún otro cambio en ese archivo.
- Añadir al final de `tests/Pest.php`:

  ```php
  const CALIFY_ORIGIN = 'https://calify.hefesto-studio.cl';
  const CALIFY_CSRF = 'csrf-de-prueba';

  /** @return array<string, string> Cabeceras de una petición hecha desde la PWA con el token CSRF de prueba. */
  function pwa(): array
  {
      return [
          'Origin' => CALIFY_ORIGIN,
          'Referer' => CALIFY_ORIGIN.'/',
          'X-XSRF-TOKEN' => CALIFY_CSRF,
          'Accept' => 'application/json',
      ];
  }
  ```

**Test de aceptación 1:** `tests/Feature/Calify/SessionAndCsrfTest.php`

```php
<?php

use App\Http\Middleware\VerifyPwaCsrfToken;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Hash;
use Laravel\Sanctum\Http\Middleware\EnsureFrontendRequestsAreStateful;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('sanctum.stateful', ['calify.hefesto-studio.cl']);
    config()->set('session.cookie', '__Host-calify_session');
    config()->set('session.domain', null);
    config()->set('session.secure', true);
    config()->set('session.path', '/');
    config()->set('session.same_site', 'lax');
});

it('entrega el token CSRF en el cuerpo y la cookie de sesión es host-only', function () {
    $r = $this->withHeaders(pwa())->getJson('/api/v1/csrf')->assertOk()->assertJsonPath('success', true);

    expect($r->json('data.token'))->toBeString()->not->toBe('')
        ->and($r->json('data.token'))->toBe(session()->token());

    $cookies = collect($r->headers->getCookies());
    $sesion = $cookies->first(fn ($c) => $c->getName() === '__Host-calify_session');

    expect($sesion)->not->toBeNull()
        ->and($sesion->getDomain())->toBeNull()
        ->and($sesion->getPath())->toBe('/')
        ->and($sesion->isHttpOnly())->toBeTrue()
        ->and($sesion->isSecure())->toBeTrue()
        ->and($sesion->getSameSite())->toBe('lax')
        ->and($cookies->map(fn ($c) => $c->getName())->all())->not->toContain('XSRF-TOKEN');
});

it('fuera del origen de la PWA no hay sesión ni token', function () {
    $this->getJson('/api/v1/csrf')->assertStatus(400);
    $this->withHeaders(['Origin' => 'https://otro.hefesto-studio.cl', 'Referer' => 'https://otro.hefesto-studio.cl/'])
        ->getJson('/api/v1/csrf')->assertStatus(400);
});

it('una mutación sin token CSRF da 419 y con token pasa', function () {
    $user = User::factory()->create(['email' => 'ana@example.com', 'password' => Hash::make('contraseña-larga-1')]);
    $cuerpo = ['email' => 'ana@example.com', 'password' => 'contraseña-larga-1', 'auth_mode' => 'cookie'];
    $sinToken = array_diff_key(pwa(), ['X-XSRF-TOKEN' => true]);

    $this->withSession(['_token' => CALIFY_CSRF])->withHeaders($sinToken)
        ->postJson('/api/v1/auth/login', $cuerpo)->assertStatus(419);

    $this->withSession(['_token' => CALIFY_CSRF])->withHeaders([...$sinToken, 'X-XSRF-TOKEN' => 'otro-token'])
        ->postJson('/api/v1/auth/login', $cuerpo)->assertStatus(419);

    $this->assertGuest('web');

    $this->withSession(['_token' => CALIFY_CSRF])->withHeaders(pwa())
        ->postJson('/api/v1/auth/login', $cuerpo)->assertOk();

    $this->assertAuthenticatedAs($user, 'web');
});

it('el grupo api es stateful y valida CSRF con el middleware propio', function () {
    expect(app('router')->getMiddlewareGroups()['api'])->toContain(EnsureFrontendRequestsAreStateful::class)
        ->and(config('sanctum.middleware.validate_csrf_token'))->toBe(VerifyPwaCsrfToken::class);
});

it('X-Forwarded-For de un proxy no confiable no cambia la IP del throttle', function () {
    foreach (range(1, 5) as $i) {
        $this->withSession(['_token' => CALIFY_CSRF])
            ->withServerVariables(['REMOTE_ADDR' => '198.51.100.7'])
            ->withHeaders([...pwa(), 'X-Forwarded-For' => "203.0.113.{$i}"])
            ->postJson('/api/v1/auth/login', ['email' => 'nadie@example.com', 'password' => 'x'])
            ->assertStatus(422);
    }

    $this->withSession(['_token' => CALIFY_CSRF])
        ->withServerVariables(['REMOTE_ADDR' => '198.51.100.7'])
        ->withHeaders([...pwa(), 'X-Forwarded-For' => '203.0.113.99'])
        ->postJson('/api/v1/auth/login', ['email' => 'nadie@example.com', 'password' => 'x'])
        ->assertStatus(429);
});

it('los proxies de confianza no incluyen rangos privados enteros', function () {
    $proxies = (array) config('proxies.confiables');

    expect($proxies)->not->toContain('*')
        ->and($proxies)->not->toContain('10.0.0.0/8')
        ->and($proxies)->not->toContain('172.16.0.0/12')
        ->and($proxies)->not->toContain('0.0.0.0/0');
});
```

**Test de aceptación 2:** `tests/Feature/Calify/AuthTest.php`

```php
<?php

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Route;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('sanctum.stateful', ['calify.hefesto-studio.cl']);
    config()->set('calify.registration_enabled', true);
});

function desdeLaPwa(mixed $test): mixed
{
    return $test->withSession(['_token' => CALIFY_CSRF])->withHeaders(pwa());
}

it('inicia sesión por cookie y no entrega token', function () {
    $user = User::factory()->create(['name' => 'Ana', 'email' => 'ana@example.com', 'password' => Hash::make('contraseña-larga-1')]);

    desdeLaPwa($this)->postJson('/api/v1/auth/login', ['email' => 'ana@example.com', 'password' => 'contraseña-larga-1', 'auth_mode' => 'cookie'])
        ->assertOk()
        ->assertJsonPath('success', true)
        ->assertJsonPath('data.token', '')
        ->assertJsonPath('data.user.id', (string) $user->id)
        ->assertJsonPath('data.user.name', 'Ana');

    $this->assertAuthenticatedAs($user, 'web');
    expect(session('auth.two_factor_verified'))->toBeNull();
});

it('sin sesión del origen de la PWA no se puede iniciar sesión', function () {
    User::factory()->create(['email' => 'ana@example.com', 'password' => Hash::make('contraseña-larga-1')]);

    $this->postJson('/api/v1/auth/login', ['email' => 'ana@example.com', 'password' => 'contraseña-larga-1'])
        ->assertStatus(400);
    $this->assertGuest('web');
});

it('responde igual ante contraseña mala, correo desconocido y cuenta del panel', function () {
    User::factory()->create(['email' => 'ana@example.com', 'password' => Hash::make('contraseña-larga-1')]);
    Role::findOrCreate('operador', 'web');
    $admin = User::factory()->create(['email' => 'admin@example.com', 'password' => Hash::make('contraseña-larga-2')]);
    $admin->assignRole('operador');

    foreach ([
        ['ana@example.com', 'mala'],
        ['nadie@example.com', 'contraseña-larga-1'],
        ['admin@example.com', 'contraseña-larga-2'],
    ] as [$email, $password]) {
        desdeLaPwa($this)->postJson('/api/v1/auth/login', ['email' => $email, 'password' => $password])
            ->assertStatus(422)
            ->assertJsonPath('errors.email.0', 'Credenciales inválidas.');
        $this->assertGuest('web');
    }
});

it('no existe el modo token', function () {
    User::factory()->create(['email' => 'ana@example.com', 'password' => Hash::make('contraseña-larga-1')]);

    desdeLaPwa($this)->postJson('/api/v1/auth/login', ['email' => 'ana@example.com', 'password' => 'contraseña-larga-1', 'auth_mode' => 'token'])
        ->assertStatus(422)
        ->assertJsonValidationErrors('auth_mode');
});

it('registra una cuenta de paciente sin rol y con la contraseña cifrada', function () {
    desdeLaPwa($this)->postJson('/api/v1/auth/register', ['name' => 'Ana', 'email' => 'ana@example.com', 'password' => 'contraseña-larga-1', 'auth_mode' => 'cookie'])
        ->assertOk()
        ->assertJsonPath('data.token', '')
        ->assertJsonPath('data.user.name', 'Ana');

    $user = User::where('email', 'ana@example.com')->firstOrFail();

    expect(Hash::check('contraseña-larga-1', $user->password))->toBeTrue()
        ->and($user->roles()->count())->toBe(0);
    $this->assertAuthenticatedAs($user, 'web');
});

it('valida el registro', function () {
    User::factory()->create(['email' => 'ana@example.com']);

    desdeLaPwa($this)->postJson('/api/v1/auth/register', ['name' => 'Ana', 'email' => 'otra@example.com', 'password' => 'corta'])
        ->assertStatus(422)->assertJsonValidationErrors('password');
    desdeLaPwa($this)->postJson('/api/v1/auth/register', ['name' => 'Ana', 'email' => 'ana@example.com', 'password' => 'contraseña-larga-1'])
        ->assertStatus(422)->assertJsonValidationErrors('email');
});

it('el registro cerrado responde 403 y no crea nada', function () {
    config()->set('calify.registration_enabled', false);

    desdeLaPwa($this)->postJson('/api/v1/auth/register', ['name' => 'Ana', 'email' => 'ana@example.com', 'password' => 'contraseña-larga-1'])
        ->assertStatus(403);

    expect(User::count())->toBe(0);
});

it('limita los intentos de registro a 3 por minuto', function () {
    foreach (range(1, 3) as $i) {
        desdeLaPwa($this)->postJson('/api/v1/auth/register', ['name' => 'A', 'email' => "a{$i}@example.com", 'password' => 'corta'])
            ->assertStatus(422);
    }

    desdeLaPwa($this)->postJson('/api/v1/auth/register', ['name' => 'A', 'email' => 'a4@example.com', 'password' => 'corta'])
        ->assertStatus(429);
});

it('devuelve la sesión actual y la cierra', function () {
    $user = User::factory()->create(['name' => 'Ana']);

    $this->getJson('/api/v1/me')->assertStatus(401);

    $this->actingAs($user)->getJson('/api/v1/me')
        ->assertOk()
        ->assertJsonPath('data.token', '')
        ->assertJsonPath('data.user.id', (string) $user->id)
        ->assertJsonPath('data.user.name', 'Ana');

    desdeLaPwa($this)->actingAs($user)->postJson('/api/v1/auth/logout')
        ->assertOk()
        ->assertJsonPath('success', true);

    $this->assertGuest('web');
});

it('toda ruta calify exige sesión, salvo csrf, login y registro, y ninguna se cachea', function () {
    $publicas = ['calify.csrf', 'calify.auth.login', 'calify.auth.register'];
    $rutas = collect(Route::getRoutes())->filter(fn ($r): bool => str_starts_with((string) $r->getName(), 'calify.'));

    expect($rutas->count())->toBeGreaterThanOrEqual(6);

    $sinSesion = $rutas
        ->reject(fn ($r): bool => in_array($r->getName(), $publicas, true))
        ->reject(fn ($r): bool => in_array('auth:sanctum', $r->gatherMiddleware(), true))
        ->map(fn ($r): string => (string) $r->getName())->values()->all();

    $cacheables = $rutas
        ->reject(fn ($r): bool => in_array('sin-cache', $r->gatherMiddleware(), true))
        ->map(fn ($r): string => (string) $r->getName())->values()->all();

    $sinLimite = $rutas
        ->reject(fn ($r): bool => collect($r->gatherMiddleware())->contains(fn ($m): bool => is_string($m) && str_starts_with($m, 'throttle:')))
        ->map(fn ($r): string => (string) $r->getName())->values()->all();

    expect($sinSesion)->toBe([])
        ->and($cacheables)->toBe([])
        ->and($sinLimite)->toBe([])
        ->and($rutas->every(fn ($r): bool => str_starts_with($r->uri(), 'api/v1/')))->toBeTrue();
});
```

**Verificación:**

- `--rojo` de ambos archivos antes del código.
- `bash $S/verificar.sh backend-api 2 'cd /home/cesar/Dev/personal/calify-fit-api && tools/dev/test-aislado.sh backend-api tests/Feature/Calify/SessionAndCsrfTest.php tests/Feature/Calify/AuthTest.php'` → 6 + 10 tests pasan.
- `bash $S/verificar.sh backend-api 2 'cd /home/cesar/Dev/personal/calify-fit-api && make test'` → suite completa en verde (incluido `ApiExigeSegundoFactorTest`).
- `bash $S/verificar.sh backend-api 2 'cd /home/cesar/Dev/personal/calify-fit-api && docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G'` → `[OK] No errors`.

## Tarea 3 — Esquema cifrado, modelos, política y endpoints de actividad, peso, hábitos, pánico y audio

**Archivos:** `database/migrations/<fecha>_create_calify_tables.php` (nuevo), `app/Models/{DailyActivity,WeightEntry,
JournalEntry,PanicEvent,MealRecord,NutritionPlan,HabitEntry,HealthProfile}.php` (nuevos), `app/Models/User.php`
(relaciones), `app/Policies/HealthRecordPolicy.php` (nuevo), `app/Providers/AppServiceProvider.php` (registro de la
política), `app/Data/Calify/{DashboardData,ActivityTotalsData,WeightEntryData,HabitEntryData,PanicEventData,
TrackData}.php` (nuevos), `app/Http/Controllers/Api/V1/{HealthController,WeightController,HabitController,
PanicController,AudioController}.php` (nuevos), `routes/api.php`, `tests/Feature/Calify/HealthEndpointsTest.php`
(nuevo, exacto).

**Esquema** (una sola migración; `user_id` con `constrained()->cascadeOnDelete()` en todas; tipos portables):

| Tabla | Columnas | Índices |
|---|---|---|
| `calify_daily_activity` | `id`, `user_id`, `recorded_at` date, `steps` uint, `walk_minutes` uint, timestamps | único (`user_id`,`recorded_at`) |
| `calify_weights` | `id` uuid, `user_id`, `weight_kg` text **cifrado**, `recorded_at` date, timestamps | (`user_id`,`recorded_at`) |
| `calify_journal` | `id` uuid, `user_id`, `recorded_at` date, `payload` text **cifrado**, timestamps | único (`user_id`,`recorded_at`) |
| `calify_panic_events` | `id` uuid, `user_id`, `payload` text **cifrado**, timestamps | (`user_id`,`created_at`) |
| `calify_meal_records` | `id` uuid, `user_id`, `payload` text **cifrado**, `status` string(32), timestamps | (`user_id`,`created_at`) |
| `calify_nutrition_plans` | `id`, `user_id` único, `payload` text **cifrado**, `source` string(32), timestamps | — |
| `calify_habits` | `id`, `user_id`, `recorded_at` date, `payload` text **cifrado**, timestamps | único (`user_id`,`recorded_at`) |
| `calify_profiles` | `id`, `user_id` único, `payload` text **cifrado**, timestamps | — |

**Reglas de implementación:**

- Modelos: `weight_kg` con cast `encrypted`; cada `payload` con `encrypted:array`. Los modelos con uuid usan el trait
  de uuid de Eloquent (comprobar en vendor). **Ningún modelo de salud usa `LogsActivity`** (escribiría salud en claro
  en `activity_log`). Las tareas 4 y 5 usan estos mismos modelos: no se crean otros.
- `User`: relaciones `dailyActivities`, `weights`, `journalEntries`, `panicEvents`, `mealRecords`, `nutritionPlan`,
  `habits`, `healthProfile`. No se toca nada más del modelo.
- `HealthRecordPolicy`: `viewAny` → `false`; `view`, `update`, `delete` → `$user->id === $record->user_id`. Se
  registra para los ocho modelos con `Gate::policy`.
- Los controladores consultan siempre a través de las relaciones de `$request->user()`; no se usa `DB::table` salvo
  en el incremento atómico de actividad (transacción + `lockForUpdate`, igual que el kit:
  `CalifyController.php:107-129`).
- `POST /health/activity`: `steps_delta` entero 0–100 000, `walk_minutes_delta` entero 0–1 440; topes acumulados
  250 000 pasos y 1 440 minutos por día. Son límites de integridad, no prescripciones.
- `GET /health/dashboard`: `steps`/`walkMinutes` de hoy; `stepGoal` = `clinicianStepTarget` del perfil o `null`;
  `calories: null`; `cleanStreakDays` = días consecutivos con `alcoholFree === true` contados hacia atrás desde hoy (si
  hoy no tiene registro, desde ayer); `message: 'Actividad ingresada manualmente'`; `date` = hoy (`Y-m-d`, zona de la
  app); `isDemo: false`.
- `POST /weight`: `weight_kg` numérico 20–400 → `WeightEntry { id, date, weightKg }`. `GET /weight/history`: orden
  ascendente por fecha, máximo 365.
- `POST /habits`: `date` (`Y-m-d`), `breadFree` y `alcoholFree` booleanos o `null`; un registro por día (se
  actualiza). `GET /habits`: descendente, máximo 365.
- `POST /panic/trigger`: `trigger` ≤200, `duration_seconds` opcional entero 0–86 400 → `{ id }`.
  `GET /panic/events`: `PanicEvent { id, date (ISO 8601), trigger, durationSeconds }`, descendente, máximo 200.
- `GET /audio/playlists`: lista vacía (la PWA usa sus audios locales).
- Las respuestas se construyen con las Data classes (propiedades en camelCase, idénticas a `src/types/domain.ts`).

**Test de aceptación:** `tests/Feature/Calify/HealthEndpointsTest.php`

```php
<?php

use App\Models\User;
use App\Models\WeightEntry;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Str;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->travelTo(Carbon::parse('2026-11-11 12:00:00', config('app.timezone')));
    $this->user = User::factory()->create(['name' => 'Ana']);
});

it('acumula la actividad del día y la muestra en el panel', function () {
    $this->actingAs($this->user)->postJson('/api/v1/health/activity', ['steps_delta' => 1200, 'walk_minutes_delta' => 15])
        ->assertOk()->assertJsonPath('data.steps', 1200)->assertJsonPath('data.walkMinutes', 15);
    $this->actingAs($this->user)->postJson('/api/v1/health/activity', ['steps_delta' => 300, 'walk_minutes_delta' => 5])
        ->assertOk()->assertJsonPath('data.steps', 1500)->assertJsonPath('data.walkMinutes', 20);

    $this->actingAs($this->user)->getJson('/api/v1/health/dashboard')
        ->assertOk()
        ->assertJsonPath('success', true)
        ->assertJsonPath('data.steps', 1500)
        ->assertJsonPath('data.walkMinutes', 20)
        ->assertJsonPath('data.stepGoal', null)
        ->assertJsonPath('data.calories', null)
        ->assertJsonPath('data.cleanStreakDays', 0)
        ->assertJsonPath('data.date', '2026-11-11')
        ->assertJsonPath('data.isDemo', false);

    expect(DB::table('calify_daily_activity')->count())->toBe(1);
});

it('aplica los límites de integridad de la actividad', function () {
    $this->actingAs($this->user)->postJson('/api/v1/health/activity', ['steps_delta' => 100001, 'walk_minutes_delta' => 0])
        ->assertStatus(422)->assertJsonValidationErrors('steps_delta');
    $this->actingAs($this->user)->postJson('/api/v1/health/activity', ['steps_delta' => -1, 'walk_minutes_delta' => 1441])
        ->assertStatus(422)->assertJsonValidationErrors(['steps_delta', 'walk_minutes_delta']);

    foreach (range(1, 3) as $i) {
        $r = $this->actingAs($this->user)->postJson('/api/v1/health/activity', ['steps_delta' => 100000, 'walk_minutes_delta' => 700]);
    }

    $r->assertOk()->assertJsonPath('data.steps', 250000)->assertJsonPath('data.walkMinutes', 1440);
});

it('cuenta la racha de días sin alcohol hacia atrás desde hoy', function () {
    foreach (['2026-11-11' => true, '2026-11-10' => true, '2026-11-09' => true, '2026-11-08' => false, '2026-11-07' => true] as $date => $free) {
        $this->actingAs($this->user)->postJson('/api/v1/habits', ['date' => $date, 'breadFree' => null, 'alcoholFree' => $free])->assertOk();
    }

    $this->actingAs($this->user)->getJson('/api/v1/health/dashboard')->assertJsonPath('data.cleanStreakDays', 3);
});

it('si hoy no hay registro, la racha se cuenta desde ayer', function () {
    foreach (['2026-11-10', '2026-11-09'] as $date) {
        $this->actingAs($this->user)->postJson('/api/v1/habits', ['date' => $date, 'breadFree' => true, 'alcoholFree' => true])->assertOk();
    }

    $this->actingAs($this->user)->getJson('/api/v1/health/dashboard')->assertJsonPath('data.cleanStreakDays', 2);
});

it('registra el peso cifrado y devuelve el historial en orden', function () {
    $r = $this->actingAs($this->user)->postJson('/api/v1/weight', ['weight_kg' => 92.4])
        ->assertOk()
        ->assertJsonPath('data.weightKg', 92.4)
        ->assertJsonPath('data.date', '2026-11-11');

    expect(Str::isUuid($r->json('data.id')))->toBeTrue()
        ->and((string) DB::table('calify_weights')->value('weight_kg'))->not->toContain('92.4');

    $this->travelTo(Carbon::parse('2026-11-12 12:00:00', config('app.timezone')));
    $this->actingAs($this->user)->postJson('/api/v1/weight', ['weight_kg' => 91.8])->assertOk();

    $this->actingAs($this->user)->getJson('/api/v1/weight/history')
        ->assertOk()
        ->assertJsonCount(2, 'data')
        ->assertJsonPath('data.0.weightKg', 92.4)
        ->assertJsonPath('data.0.date', '2026-11-11')
        ->assertJsonPath('data.1.weightKg', 91.8);

    $this->actingAs($this->user)->postJson('/api/v1/weight', ['weight_kg' => 19])->assertStatus(422);
    $this->actingAs($this->user)->postJson('/api/v1/weight', ['weight_kg' => 401])->assertStatus(422);
});

it('guarda un hábito por día, cifrado, y lo actualiza', function () {
    $this->actingAs($this->user)->postJson('/api/v1/habits', ['date' => '2026-11-11', 'breadFree' => true, 'alcoholFree' => null])
        ->assertOk()
        ->assertJsonPath('data.date', '2026-11-11')
        ->assertJsonPath('data.breadFree', true)
        ->assertJsonPath('data.alcoholFree', null);
    $this->actingAs($this->user)->postJson('/api/v1/habits', ['date' => '2026-11-11', 'breadFree' => false, 'alcoholFree' => true])->assertOk();
    $this->actingAs($this->user)->postJson('/api/v1/habits', ['date' => '2026-11-10', 'breadFree' => true, 'alcoholFree' => true])->assertOk();

    $this->actingAs($this->user)->getJson('/api/v1/habits')
        ->assertOk()
        ->assertJsonCount(2, 'data')
        ->assertJsonPath('data.0.date', '2026-11-11')
        ->assertJsonPath('data.0.breadFree', false)
        ->assertJsonPath('data.0.alcoholFree', true)
        ->assertJsonPath('data.1.date', '2026-11-10');

    $crudo = (string) DB::table('calify_habits')->orderBy('id')->value('payload');
    expect($crudo)->not->toContain('alcoholFree')->and($crudo)->not->toContain('breadFree');

    $this->actingAs($this->user)->postJson('/api/v1/habits', ['date' => '11-11-2026', 'breadFree' => true])->assertStatus(422);
});

it('registra los momentos de pánico cifrados y devuelve el historial', function () {
    $r = $this->actingAs($this->user)->postJson('/api/v1/panic/trigger', ['trigger' => 'ansiedad / antojo', 'duration_seconds' => 95])
        ->assertOk();
    expect(Str::isUuid($r->json('data.id')))->toBeTrue();

    $this->travelTo(Carbon::parse('2026-11-11 13:00:00', config('app.timezone')));
    $this->actingAs($this->user)->postJson('/api/v1/panic/trigger', ['trigger' => 'insomnio'])->assertOk();

    $this->actingAs($this->user)->getJson('/api/v1/panic/events')
        ->assertOk()
        ->assertJsonCount(2, 'data')
        ->assertJsonPath('data.0.trigger', 'insomnio')
        ->assertJsonPath('data.0.durationSeconds', 0)
        ->assertJsonPath('data.1.trigger', 'ansiedad / antojo')
        ->assertJsonPath('data.1.durationSeconds', 95)
        ->assertJsonPath('data.1.id', $r->json('data.id'));

    expect((string) DB::table('calify_panic_events')->pluck('payload')->implode('|'))->not->toContain('ansiedad');

    $this->actingAs($this->user)->postJson('/api/v1/panic/trigger', ['trigger' => str_repeat('a', 201)])->assertStatus(422);
});

it('la lista de audios del servidor está vacía', function () {
    $this->actingAs($this->user)->getJson('/api/v1/audio/playlists')->assertOk()->assertExactJson(['success' => true, 'data' => [], 'message' => 'OK']);
});

it('la política solo deja ver un registro a su dueño', function () {
    $otro = User::factory()->create();
    $this->actingAs($this->user)->postJson('/api/v1/weight', ['weight_kg' => 92.4])->assertOk();
    $registro = WeightEntry::query()->firstOrFail();

    expect($this->user->can('view', $registro))->toBeTrue()
        ->and($this->user->can('delete', $registro))->toBeTrue()
        ->and($otro->can('view', $registro))->toBeFalse()
        ->and($otro->can('update', $registro))->toBeFalse()
        ->and($otro->can('delete', $registro))->toBeFalse()
        ->and($otro->can('viewAny', WeightEntry::class))->toBeFalse();
});

it('nada de salud queda en el registro de actividad', function () {
    $this->actingAs($this->user)->postJson('/api/v1/panic/trigger', ['trigger' => 'CENTINELA-SALUD-XYZ'])->assertOk();
    $this->actingAs($this->user)->postJson('/api/v1/weight', ['weight_kg' => 92.4])->assertOk();

    expect(json_encode(DB::table('activity_log')->get()))->not->toContain('CENTINELA-SALUD-XYZ');
});
```

**Verificación:**

- `--rojo` antes del código.
- `bash $S/verificar.sh backend-api 3 'cd /home/cesar/Dev/personal/calify-fit-api && tools/dev/test-aislado.sh backend-api tests/Feature/Calify/HealthEndpointsTest.php'` → 10 tests pasan.
- `bash $S/verificar.sh backend-api 3 'cd /home/cesar/Dev/personal/calify-fit-api && make test'` → verde (incluido `MigracionesPortablesTest`).
- `bash $S/verificar.sh backend-api 3 'cd /home/cesar/Dev/personal/calify-fit-api && docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G'` → `[OK] No errors`.

## Tarea 4 — Diario (energía y antojos), pauta, comidas, perfil y prueba de IDOR

**Archivos:** `app/Data/Calify/{JournalEntryData,NutritionPlanData,MealAnalysisData,HealthProfileData,
MedicalRestrictionsData}.php` (nuevos), `app/Http/Controllers/Api/V1/{JournalController,NutritionPlanController,
MealController,ProfileController}.php` (nuevos), `routes/api.php`, `tests/Feature/Calify/RecordsEndpointsTest.php` y
`tests/Feature/Calify/IsolationTest.php` (nuevos, exactos).

**Reglas de implementación:**

- `POST /journal`: `id` (uuid, se valida pero **no** se usa como clave: el servidor genera la suya), `date` (`Y-m-d`),
  `stress` y `sleep` enteros 1–5, `mood` en `Calma|Bien|Cansancio|Ansiedad|Motivación`, `energy` y `cravings`
  opcionales (entero 1–5 o `null`), `tags` (≤10 elementos de ≤50), `note` (≤600, opcional). Un registro por usuario y
  día: si existe se actualiza y **conserva su id**. Todo menos la fecha va en `payload` cifrado.
  `GET /journal`: descendente por fecha, máximo 365.
- `GET /nutrition/plan` sin pauta guardada: `{ title: 'Mi pauta nutricional', notes: 'Transcribe aquí las
  indicaciones de tu nutricionista.', allowed: [], restricted: [], portions: '', source: 'clinician' }`.
  `POST`: `title` ≤120 requerido, `notes` y `portions` ≤800, `allowed` y `restricted` ≤50 elementos de ≤200,
  `source` en `demo|clinician` (por omisión `clinician`). Una por usuario.
- `POST /meals/analyze` (multipart): `description` ≤2000 opcional, `photo` imagen ≤8 MB opcional; al menos uno. La
  foto **se valida y se descarta** (no se escribe en ningún disco). Guarda el registro con `status: 'review'` y
  responde `MealAnalysis { id, createdAt (ISO 8601), description, status: 'review', explanation: 'Pendiente de
  revisión profesional. No hay análisis automático.', proteinHint: 'Compara con tu pauta registrada.' }`. Sin
  descripción, `description` = `'Foto pendiente de revisión'`. No se llama a ningún modelo de IA (etapa `ia-foto`).
- `GET /profile` sin perfil: `displayName` = nombre del usuario; `heightCm`, `currentWeightKg`, `targetWeightKg`,
  `clinicianApprovedDeficitKcal`, `clinicianStepTarget` = `null`; `medicalNotes: ''`; las seis restricciones en
  `false`; `acceptedDisclaimer: false`; `treatmentReminder: ''`; `consentedAt: null`.
  `PUT /profile`: `displayName` ≤100 requerido; `heightCm` 80–250; `currentWeightKg` y `targetWeightKg` 20–400;
  `clinicianApprovedDeficitKcal` 0–2000; `clinicianStepTarget` 0–100 000 (todos anulables); `medicalNotes` ≤2000;
  `medicalRestrictions` con sus seis booleanos requeridos; `acceptedDisclaimer` booleano; `treatmentReminder` ≤300.
  `consentedAt` lo pone el servidor la primera vez que `acceptedDisclaimer` es `true`, **no** se acepta del cliente y
  no cambia en guardados posteriores.

**Test de aceptación 1:** `tests/Feature/Calify/RecordsEndpointsTest.php`

```php
<?php

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\UploadedFile;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Storage;
use Illuminate\Support\Str;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->travelTo(Carbon::parse('2026-11-11 12:00:00', config('app.timezone')));
    $this->user = User::factory()->create(['name' => 'Ana']);
});

function entradaDeDiario(array $extra = []): array
{
    return array_merge([
        'id' => '0b9f3c1e-6a53-4f0e-9d0a-1c2d3e4f5a6b',
        'date' => '2026-11-11',
        'stress' => 4,
        'sleep' => 2,
        'mood' => 'Ansiedad',
        'tags' => ['trabajo', 'dolor de cabeza'],
        'note' => 'NOTA-SENSIBLE-XYZ',
    ], $extra);
}

function perfilCompleto(array $extra = []): array
{
    return array_merge([
        'displayName' => 'Ana',
        'heightCm' => 170,
        'currentWeightKg' => 92.4,
        'targetWeightKg' => 80.5,
        'clinicianApprovedDeficitKcal' => 300,
        'clinicianStepTarget' => 6000,
        'medicalNotes' => 'FRACTURA-CRANEAL-XYZ',
        'medicalRestrictions' => [
            'lowImpactOnly' => true,
            'avoidHighIntensity' => true,
            'avoidLifting' => true,
            'dietaryPlan' => true,
            'avoidAlcohol' => true,
            'avoidBread' => false,
        ],
        'acceptedDisclaimer' => true,
        'treatmentReminder' => 'Pellet disuasivo activo',
    ], $extra);
}

it('guarda el diario con energía y antojos, cifrado', function () {
    $r = $this->actingAs($this->user)->postJson('/api/v1/journal', entradaDeDiario(['energy' => 4, 'cravings' => 2]))
        ->assertOk()
        ->assertJsonPath('data.date', '2026-11-11')
        ->assertJsonPath('data.stress', 4)
        ->assertJsonPath('data.sleep', 2)
        ->assertJsonPath('data.mood', 'Ansiedad')
        ->assertJsonPath('data.energy', 4)
        ->assertJsonPath('data.cravings', 2)
        ->assertJsonPath('data.tags', ['trabajo', 'dolor de cabeza'])
        ->assertJsonPath('data.note', 'NOTA-SENSIBLE-XYZ');

    expect(Str::isUuid($r->json('data.id')))->toBeTrue();

    $crudo = (string) DB::table('calify_journal')->value('payload');
    expect($crudo)->not->toContain('NOTA-SENSIBLE-XYZ')
        ->and($crudo)->not->toContain('Ansiedad')
        ->and($crudo)->not->toContain('trabajo');
});

it('acepta el diario sin energía ni antojos, como lo envía la PWA actual', function () {
    $this->actingAs($this->user)->postJson('/api/v1/journal', entradaDeDiario())
        ->assertOk()
        ->assertJsonPath('data.energy', null)
        ->assertJsonPath('data.cravings', null);
});

it('hay un diario por día: se actualiza y conserva su id', function () {
    $primero = $this->actingAs($this->user)->postJson('/api/v1/journal', entradaDeDiario())->json('data.id');
    $segundo = $this->actingAs($this->user)->postJson('/api/v1/journal', entradaDeDiario([
        'id' => 'aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee', 'mood' => 'Calma', 'note' => 'mejor',
    ]))->assertOk()->json('data.id');
    $this->actingAs($this->user)->postJson('/api/v1/journal', entradaDeDiario(['date' => '2026-11-10', 'mood' => 'Bien']))->assertOk();

    expect($segundo)->toBe($primero)->and(DB::table('calify_journal')->count())->toBe(2);

    $this->actingAs($this->user)->getJson('/api/v1/journal')
        ->assertOk()
        ->assertJsonCount(2, 'data')
        ->assertJsonPath('data.0.date', '2026-11-11')
        ->assertJsonPath('data.0.mood', 'Calma')
        ->assertJsonPath('data.0.note', 'mejor')
        ->assertJsonPath('data.1.date', '2026-11-10');
});

it('valida el diario', function (array $extra, string $campo) {
    $this->actingAs($this->user)->postJson('/api/v1/journal', entradaDeDiario($extra))
        ->assertStatus(422)->assertJsonValidationErrors($campo);
})->with([
    'estrés fuera de rango' => [['stress' => 6], 'stress'],
    'sueño fuera de rango' => [['sleep' => 0], 'sleep'],
    'ánimo desconocido' => [['mood' => 'Eufórico'], 'mood'],
    'energía fuera de rango' => [['energy' => 9], 'energy'],
    'antojos fuera de rango' => [['cravings' => 0], 'cravings'],
    'nota larga' => [['note' => str_repeat('a', 601)], 'note'],
    'fecha mal formada' => [['date' => '11/11/2026'], 'date'],
    'id que no es uuid' => [['id' => '1'], 'id'],
]);

it('devuelve la pauta por omisión y luego la guardada, cifrada', function () {
    $this->actingAs($this->user)->getJson('/api/v1/nutrition/plan')
        ->assertOk()
        ->assertJsonPath('data.title', 'Mi pauta nutricional')
        ->assertJsonPath('data.allowed', [])
        ->assertJsonPath('data.restricted', [])
        ->assertJsonPath('data.portions', '')
        ->assertJsonPath('data.source', 'clinician');

    $pauta = ['title' => 'Pauta noviembre', 'notes' => 'PAUTA-SENSIBLE-XYZ', 'allowed' => ['pollo', 'verduras'], 'restricted' => ['alcohol'], 'portions' => '1 taza', 'source' => 'clinician'];

    $this->actingAs($this->user)->postJson('/api/v1/nutrition/plan', $pauta)->assertOk()->assertJsonPath('data', $pauta);
    $this->actingAs($this->user)->postJson('/api/v1/nutrition/plan', array_merge($pauta, ['title' => 'Pauta diciembre']))->assertOk();
    $this->actingAs($this->user)->getJson('/api/v1/nutrition/plan')
        ->assertOk()
        ->assertJsonPath('data.title', 'Pauta diciembre')
        ->assertJsonPath('data.allowed', ['pollo', 'verduras']);

    expect(DB::table('calify_nutrition_plans')->count())->toBe(1);
    $crudo = (string) DB::table('calify_nutrition_plans')->value('payload');
    expect($crudo)->not->toContain('PAUTA-SENSIBLE-XYZ')->and($crudo)->not->toContain('alcohol');

    $this->actingAs($this->user)->postJson('/api/v1/nutrition/plan', array_merge($pauta, ['title' => '']))->assertStatus(422);
    $this->actingAs($this->user)->postJson('/api/v1/nutrition/plan', array_merge($pauta, ['source' => 'ia']))->assertStatus(422);
});

it('registra una comida en revisión y no guarda la foto', function () {
    Storage::fake('local');
    Storage::fake('public');

    $r = $this->actingAs($this->user)->post('/api/v1/meals/analyze', [
        'description' => 'COMIDA-SENSIBLE-XYZ',
        'photo' => UploadedFile::fake()->image('plato.jpg', 800, 600),
    ], ['Accept' => 'application/json'])
        ->assertOk()
        ->assertJsonPath('data.description', 'COMIDA-SENSIBLE-XYZ')
        ->assertJsonPath('data.status', 'review')
        ->assertJsonPath('data.explanation', 'Pendiente de revisión profesional. No hay análisis automático.')
        ->assertJsonPath('data.proteinHint', 'Compara con tu pauta registrada.');

    expect(Str::isUuid($r->json('data.id')))->toBeTrue()
        ->and($r->json('data.createdAt'))->toBeString()
        ->and($r->json('data'))->not->toHaveKey('imagePreview')
        ->and(Storage::disk('local')->allFiles())->toBe([])
        ->and(Storage::disk('public')->allFiles())->toBe([])
        ->and((string) DB::table('calify_meal_records')->value('payload'))->not->toContain('COMIDA-SENSIBLE-XYZ')
        ->and(DB::table('calify_meal_records')->value('status'))->toBe('review');
});

it('una comida necesita texto o foto, y la foto debe ser una imagen', function () {
    $this->actingAs($this->user)->post('/api/v1/meals/analyze', ['description' => ''], ['Accept' => 'application/json'])
        ->assertStatus(422);

    $this->actingAs($this->user)->post('/api/v1/meals/analyze', [
        'description' => '',
        'photo' => UploadedFile::fake()->image('plato.jpg'),
    ], ['Accept' => 'application/json'])->assertOk()->assertJsonPath('data.description', 'Foto pendiente de revisión');

    $this->actingAs($this->user)->post('/api/v1/meals/analyze', [
        'description' => 'x',
        'photo' => UploadedFile::fake()->create('script.php', 10, 'application/x-php'),
    ], ['Accept' => 'application/json'])->assertStatus(422)->assertJsonValidationErrors('photo');
});

it('devuelve el perfil por omisión', function () {
    $this->actingAs($this->user)->getJson('/api/v1/profile')
        ->assertOk()
        ->assertJsonPath('data.displayName', 'Ana')
        ->assertJsonPath('data.heightCm', null)
        ->assertJsonPath('data.clinicianStepTarget', null)
        ->assertJsonPath('data.medicalNotes', '')
        ->assertJsonPath('data.medicalRestrictions.avoidAlcohol', false)
        ->assertJsonPath('data.acceptedDisclaimer', false)
        ->assertJsonPath('data.treatmentReminder', '')
        ->assertJsonPath('data.consentedAt', null);
});

it('guarda el perfil cifrado con el recordatorio de tratamiento y fecha el consentimiento', function () {
    $r = $this->actingAs($this->user)->putJson('/api/v1/profile', perfilCompleto(['consentedAt' => '1999-01-01T00:00:00+00:00']))
        ->assertOk()
        ->assertJsonPath('data.displayName', 'Ana')
        ->assertJsonPath('data.heightCm', 170)
        ->assertJsonPath('data.currentWeightKg', 92.4)
        ->assertJsonPath('data.targetWeightKg', 80.5)
        ->assertJsonPath('data.clinicianStepTarget', 6000)
        ->assertJsonPath('data.medicalNotes', 'FRACTURA-CRANEAL-XYZ')
        ->assertJsonPath('data.medicalRestrictions.avoidAlcohol', true)
        ->assertJsonPath('data.medicalRestrictions.avoidBread', false)
        ->assertJsonPath('data.acceptedDisclaimer', true)
        ->assertJsonPath('data.treatmentReminder', 'Pellet disuasivo activo');

    $consentido = $r->json('data.consentedAt');
    expect($consentido)->toBeString()->and($consentido)->toStartWith('2026-11-11');

    $crudo = (string) DB::table('calify_profiles')->value('payload');
    expect($crudo)->not->toContain('FRACTURA-CRANEAL-XYZ')->and($crudo)->not->toContain('Pellet');

    $this->travelTo(Carbon::parse('2026-11-20 12:00:00', config('app.timezone')));
    $this->actingAs($this->user)->putJson('/api/v1/profile', perfilCompleto(['treatmentReminder' => 'Control el 30']))
        ->assertOk()
        ->assertJsonPath('data.consentedAt', $consentido)
        ->assertJsonPath('data.treatmentReminder', 'Control el 30');

    expect(DB::table('calify_profiles')->count())->toBe(1);

    $this->actingAs($this->user)->getJson('/api/v1/health/dashboard')->assertJsonPath('data.stepGoal', 6000);
});

it('valida el perfil', function (array $extra, string $campo) {
    $this->actingAs($this->user)->putJson('/api/v1/profile', perfilCompleto($extra))
        ->assertStatus(422)->assertJsonValidationErrors($campo);
})->with([
    'estatura imposible' => [['heightCm' => 20], 'heightCm'],
    'peso imposible' => [['currentWeightKg' => 500], 'currentWeightKg'],
    'déficit excesivo' => [['clinicianApprovedDeficitKcal' => 5000], 'clinicianApprovedDeficitKcal'],
    'meta de pasos excesiva' => [['clinicianStepTarget' => 100001], 'clinicianStepTarget'],
    'recordatorio largo' => [['treatmentReminder' => str_repeat('a', 301)], 'treatmentReminder'],
    'notas largas' => [['medicalNotes' => str_repeat('a', 2001)], 'medicalNotes'],
    'sin nombre' => [['displayName' => ''], 'displayName'],
]);
```

**Test de aceptación 2:** `tests/Feature/Calify/IsolationTest.php`

```php
<?php

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->travelTo(Carbon::parse('2026-11-11 12:00:00', config('app.timezone')));
    $this->ana = User::factory()->create(['name' => 'Ana']);
    $this->beto = User::factory()->create(['name' => 'Beto']);

    $restricciones = ['lowImpactOnly' => true, 'avoidHighIntensity' => true, 'avoidLifting' => true, 'dietaryPlan' => true, 'avoidAlcohol' => true, 'avoidBread' => true];

    $this->actingAs($this->ana);
    $this->postJson('/api/v1/health/activity', ['steps_delta' => 4321, 'walk_minutes_delta' => 33])->assertOk();
    $this->postJson('/api/v1/weight', ['weight_kg' => 92.4])->assertOk();
    $this->postJson('/api/v1/habits', ['date' => '2026-11-11', 'breadFree' => true, 'alcoholFree' => true])->assertOk();
    $this->postJson('/api/v1/panic/trigger', ['trigger' => 'SECRETO-DE-ANA'])->assertOk();
    $this->postJson('/api/v1/journal', ['id' => '0b9f3c1e-6a53-4f0e-9d0a-1c2d3e4f5a6b', 'date' => '2026-11-11', 'stress' => 5, 'sleep' => 1, 'mood' => 'Ansiedad', 'tags' => [], 'note' => 'SECRETO-DE-ANA'])->assertOk();
    $this->postJson('/api/v1/nutrition/plan', ['title' => 'SECRETO-DE-ANA', 'notes' => '', 'allowed' => [], 'restricted' => [], 'portions' => '', 'source' => 'clinician'])->assertOk();
    $this->postJson('/api/v1/meals/analyze', ['description' => 'SECRETO-DE-ANA'])->assertOk();
    $this->putJson('/api/v1/profile', ['displayName' => 'Ana', 'heightCm' => 170, 'currentWeightKg' => 92.4, 'targetWeightKg' => 80.5, 'clinicianApprovedDeficitKcal' => 300, 'clinicianStepTarget' => 6000, 'medicalNotes' => 'SECRETO-DE-ANA', 'medicalRestrictions' => $restricciones, 'acceptedDisclaimer' => true, 'treatmentReminder' => 'SECRETO-DE-ANA'])->assertOk();
});

it('un usuario no lee ningún dato de otro', function (string $ruta) {
    $respuesta = $this->actingAs($this->beto)->getJson($ruta)->assertOk();

    expect($respuesta->getContent())->not->toContain('SECRETO-DE-ANA')
        ->and($respuesta->getContent())->not->toContain('92.4')
        ->and($respuesta->getContent())->not->toContain('4321');
})->with([
    '/api/v1/health/dashboard',
    '/api/v1/weight/history',
    '/api/v1/habits',
    '/api/v1/panic/events',
    '/api/v1/journal',
    '/api/v1/nutrition/plan',
    '/api/v1/profile',
    '/api/v1/me',
]);

it('las listas de otro usuario llegan vacías y su panel en cero', function () {
    $this->actingAs($this->beto);

    $this->getJson('/api/v1/weight/history')->assertJsonCount(0, 'data');
    $this->getJson('/api/v1/habits')->assertJsonCount(0, 'data');
    $this->getJson('/api/v1/panic/events')->assertJsonCount(0, 'data');
    $this->getJson('/api/v1/journal')->assertJsonCount(0, 'data');
    $this->getJson('/api/v1/health/dashboard')
        ->assertJsonPath('data.steps', 0)
        ->assertJsonPath('data.stepGoal', null)
        ->assertJsonPath('data.cleanStreakDays', 0);
    $this->getJson('/api/v1/profile')->assertJsonPath('data.displayName', 'Beto')->assertJsonPath('data.medicalNotes', '');
});

it('escribir con el mismo día o el mismo id no toca los registros de otro', function () {
    $this->actingAs($this->beto);
    $this->postJson('/api/v1/journal', ['id' => '0b9f3c1e-6a53-4f0e-9d0a-1c2d3e4f5a6b', 'date' => '2026-11-11', 'stress' => 1, 'sleep' => 5, 'mood' => 'Calma', 'tags' => [], 'note' => 'de beto'])->assertOk();
    $this->postJson('/api/v1/habits', ['date' => '2026-11-11', 'breadFree' => false, 'alcoholFree' => false])->assertOk();
    $this->postJson('/api/v1/health/activity', ['steps_delta' => 10, 'walk_minutes_delta' => 1])->assertOk()->assertJsonPath('data.steps', 10);
    $this->postJson('/api/v1/nutrition/plan', ['title' => 'de beto', 'notes' => '', 'allowed' => [], 'restricted' => [], 'portions' => '', 'source' => 'clinician'])->assertOk();

    expect(DB::table('calify_journal')->count())->toBe(2)
        ->and(DB::table('calify_habits')->count())->toBe(2)
        ->and(DB::table('calify_daily_activity')->count())->toBe(2)
        ->and(DB::table('calify_nutrition_plans')->count())->toBe(2);

    $this->actingAs($this->ana);
    $this->getJson('/api/v1/journal')->assertJsonCount(1, 'data')->assertJsonPath('data.0.note', 'SECRETO-DE-ANA')->assertJsonPath('data.0.mood', 'Ansiedad');
    $this->getJson('/api/v1/habits')->assertJsonPath('data.0.alcoholFree', true);
    $this->getJson('/api/v1/health/dashboard')->assertJsonPath('data.steps', 4321);
    $this->getJson('/api/v1/nutrition/plan')->assertJsonPath('data.title', 'SECRETO-DE-ANA');
});

it('sin sesión todo responde 401', function (string $metodo, string $ruta) {
    auth()->forgetGuards();

    $this->json($metodo, $ruta)->assertStatus(401);
})->with([
    ['GET', '/api/v1/me'],
    ['DELETE', '/api/v1/me'],
    ['GET', '/api/v1/me/export'],
    ['POST', '/api/v1/auth/logout'],
    ['GET', '/api/v1/health/dashboard'],
    ['POST', '/api/v1/health/activity'],
    ['POST', '/api/v1/meals/analyze'],
    ['POST', '/api/v1/panic/trigger'],
    ['GET', '/api/v1/panic/events'],
    ['GET', '/api/v1/audio/playlists'],
    ['GET', '/api/v1/weight/history'],
    ['POST', '/api/v1/weight'],
    ['GET', '/api/v1/journal'],
    ['POST', '/api/v1/journal'],
    ['GET', '/api/v1/nutrition/plan'],
    ['POST', '/api/v1/nutrition/plan'],
    ['GET', '/api/v1/habits'],
    ['POST', '/api/v1/habits'],
    ['GET', '/api/v1/profile'],
    ['PUT', '/api/v1/profile'],
]);
```

`DELETE /api/v1/me` y `GET /api/v1/me/export` se implementan en la Tarea 5; en esta tarea sus dos casos del dataset
«sin sesión» quedan en rojo y se registran como pendientes de la 5 (o se declaran ya las rutas con el controlador
vacío protegido por `auth:sanctum`; el constructor elige y lo anota).

**Verificación:**

- `--rojo` de ambos archivos antes del código.
- `bash $S/verificar.sh backend-api 4 'cd /home/cesar/Dev/personal/calify-fit-api && tools/dev/test-aislado.sh backend-api tests/Feature/Calify/RecordsEndpointsTest.php tests/Feature/Calify/IsolationTest.php'` → todo verde salvo, a lo sumo, los dos casos de `/me` indicados.
- `make test` y PHPStan como en la Tarea 3.

## Tarea 5 — Borrado total, exportación y panel privado

**Archivos:** `app/Http/Controllers/Api/V1/AccountController.php` (nuevo),
`app/Notifications/AccountDeletedNotification.php` (nuevo), `app/Http/Middleware/DenyAdminViaCloudflare.php` (nuevo),
`app/Providers/Filament/AdminPanelProvider.php` (una línea en `->middleware([...])`), `routes/api.php`,
`tests/Feature/Calify/AccountPrivacyTest.php` y `tests/Feature/Calify/PrivatePanelTest.php` (nuevos, exactos).

**Reglas de implementación:**

- `DELETE /api/v1/me` (Ley 21.719, derecho de supresión): exige `password` y la valida contra la del usuario
  (regla `current_password` del guard `web`; comprobar en vendor). En una transacción: borra el usuario (las ocho
  tablas `calify_*` caen por `cascadeOnDelete`), sus filas en `sessions`, en `password_reset_tokens` (por correo) y
  **todas** las filas de `activity_log` donde sea sujeto o causante. Después deja **una** fila de traza sin datos
  personales: `log_name = 'privacidad'`, `description = 'calify.account_deleted'`, sin sujeto, sin causante y con
  propiedades vacías. Cierra la sesión. Envía `AccountDeletedNotification` (implementa `ShouldQueue`) al correo del
  usuario como notificación bajo demanda. Si el usuario tiene algún rol → 403 (las cuentas del panel no se borran por aquí).
- `GET /api/v1/me/export` (derecho de acceso y portabilidad): `data = { format: 'calify-fit-server-v1', exportedAt,
  user: { name, email }, profile, activity: [{ date, steps, walkMinutes }], weights, journal, habits, panicEvents,
  meals: [{ id, createdAt, description, status }], nutritionPlan }`, todo descifrado y **solo** del usuario
  autenticado. Respuesta con `Cache-Control: no-store` (lo pone `sin-cache`).
- `DenyAdminViaCloudflare`: si la petición trae la cabecera `CF-Connecting-IP` → 403. El tráfico público entra por
  Cloudflare y la trae siempre; el de la VPN no pasa por Cloudflare. Se registra en el panel **inmediatamente
  después** de `EnsureVpnOrTunnelAccess::class.':admin'`. Es defensa en profundidad: la frontera real es el CIDR.
  No se asume Tailscale: el rango sale de `HEFESTO_VPN_CIDRS`.
- **No se crea ningún `Resource`, página ni widget de Filament sobre los modelos de salud**, y
  `config('headless.extra_models')` queda vacío: el panel administra cuentas y operación, no lee salud.

**Test de aceptación 1:** `tests/Feature/Calify/AccountPrivacyTest.php`

```php
<?php

use App\Models\User;
use App\Notifications\AccountDeletedNotification;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Notification;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

const TABLAS_CALIFY = [
    'calify_daily_activity', 'calify_weights', 'calify_journal', 'calify_panic_events',
    'calify_meal_records', 'calify_nutrition_plans', 'calify_habits', 'calify_profiles',
];

function sembrar(mixed $test, User $user, string $marca): void
{
    $restricciones = ['lowImpactOnly' => true, 'avoidHighIntensity' => true, 'avoidLifting' => true, 'dietaryPlan' => true, 'avoidAlcohol' => true, 'avoidBread' => true];

    $test->actingAs($user);
    $test->postJson('/api/v1/health/activity', ['steps_delta' => 100, 'walk_minutes_delta' => 5])->assertOk();
    $test->postJson('/api/v1/weight', ['weight_kg' => 92.4])->assertOk();
    $test->postJson('/api/v1/habits', ['date' => '2026-11-11', 'breadFree' => true, 'alcoholFree' => true])->assertOk();
    $test->postJson('/api/v1/panic/trigger', ['trigger' => $marca, 'duration_seconds' => 30])->assertOk();
    $test->postJson('/api/v1/journal', ['id' => '0b9f3c1e-6a53-4f0e-9d0a-1c2d3e4f5a6b', 'date' => '2026-11-11', 'stress' => 3, 'sleep' => 3, 'mood' => 'Bien', 'tags' => ['a'], 'note' => $marca])->assertOk();
    $test->postJson('/api/v1/nutrition/plan', ['title' => $marca, 'notes' => '', 'allowed' => ['pollo'], 'restricted' => [], 'portions' => '', 'source' => 'clinician'])->assertOk();
    $test->postJson('/api/v1/meals/analyze', ['description' => $marca])->assertOk();
    $test->putJson('/api/v1/profile', ['displayName' => $user->name, 'heightCm' => 170, 'currentWeightKg' => 92.4, 'targetWeightKg' => 80.5, 'clinicianApprovedDeficitKcal' => 300, 'clinicianStepTarget' => 6000, 'medicalNotes' => $marca, 'medicalRestrictions' => $restricciones, 'acceptedDisclaimer' => true, 'treatmentReminder' => $marca])->assertOk();
}

beforeEach(function () {
    $this->travelTo(Carbon::parse('2026-11-11 12:00:00', config('app.timezone')));
    $this->ana = User::factory()->create(['name' => 'Ana', 'email' => 'ana@example.com', 'password' => Hash::make('contraseña-larga-1')]);
    $this->beto = User::factory()->create(['name' => 'Beto', 'email' => 'beto@example.com', 'password' => Hash::make('contraseña-larga-2')]);
    sembrar($this, $this->ana, 'DATO-DE-ANA');
    sembrar($this, $this->beto, 'DATO-DE-BETO');
});

it('exporta todos los datos propios y ninguno ajeno', function () {
    $r = $this->actingAs($this->ana)->getJson('/api/v1/me/export')
        ->assertOk()
        ->assertJsonPath('success', true)
        ->assertJsonPath('data.format', 'calify-fit-server-v1')
        ->assertJsonPath('data.user.name', 'Ana')
        ->assertJsonPath('data.user.email', 'ana@example.com')
        ->assertJsonPath('data.profile.medicalNotes', 'DATO-DE-ANA')
        ->assertJsonPath('data.profile.treatmentReminder', 'DATO-DE-ANA')
        ->assertJsonPath('data.activity.0.steps', 100)
        ->assertJsonPath('data.weights.0.weightKg', 92.4)
        ->assertJsonPath('data.journal.0.note', 'DATO-DE-ANA')
        ->assertJsonPath('data.habits.0.alcoholFree', true)
        ->assertJsonPath('data.panicEvents.0.trigger', 'DATO-DE-ANA')
        ->assertJsonPath('data.panicEvents.0.durationSeconds', 30)
        ->assertJsonPath('data.meals.0.description', 'DATO-DE-ANA')
        ->assertJsonPath('data.nutritionPlan.title', 'DATO-DE-ANA');

    expect($r->json('data.exportedAt'))->toBeString()
        ->and($r->getContent())->not->toContain('DATO-DE-BETO')
        ->and($r->getContent())->not->toContain('beto@example.com')
        ->and($r->getContent())->not->toContain('password')
        ->and((string) $r->headers->get('Cache-Control'))->toContain('no-store');
});

it('no borra la cuenta sin la contraseña correcta', function () {
    $this->actingAs($this->ana)->deleteJson('/api/v1/me', [])->assertStatus(422)->assertJsonValidationErrors('password');
    $this->actingAs($this->ana)->deleteJson('/api/v1/me', ['password' => 'equivocada'])->assertStatus(422)->assertJsonValidationErrors('password');

    expect(User::whereKey($this->ana->id)->exists())->toBeTrue()
        ->and(DB::table('calify_journal')->where('user_id', $this->ana->id)->count())->toBe(1);
});

it('borra la cuenta y todo rastro suyo, sin tocar a los demás', function () {
    Notification::fake();
    DB::table('sessions')->insert(['id' => 'sesion-de-ana', 'user_id' => $this->ana->id, 'ip_address' => '198.51.100.7', 'user_agent' => 'pwa', 'payload' => 'x', 'last_activity' => now()->timestamp]);
    DB::table('sessions')->insert(['id' => 'sesion-de-beto', 'user_id' => $this->beto->id, 'ip_address' => '198.51.100.8', 'user_agent' => 'pwa', 'payload' => 'x', 'last_activity' => now()->timestamp]);
    DB::table('password_reset_tokens')->insert(['email' => 'ana@example.com', 'token' => 'x', 'created_at' => now()]);
    activity()->causedBy($this->ana)->performedOn($this->ana)->log('algo de ana');
    activity()->causedBy($this->beto)->log('algo de beto');

    $this->actingAs($this->ana)->deleteJson('/api/v1/me', ['password' => 'contraseña-larga-1'])
        ->assertOk()
        ->assertJsonPath('success', true);

    $this->assertGuest('web');
    expect(User::whereKey($this->ana->id)->exists())->toBeFalse();

    foreach (TABLAS_CALIFY as $tabla) {
        expect(DB::table($tabla)->where('user_id', $this->ana->id)->count())->toBe(0, "quedaron filas de Ana en {$tabla}")
            ->and(DB::table($tabla)->where('user_id', $this->beto->id)->count())->toBeGreaterThanOrEqual(1, "se borraron filas de Beto en {$tabla}");
    }

    expect(DB::table('sessions')->where('user_id', $this->ana->id)->count())->toBe(0)
        ->and(DB::table('sessions')->where('user_id', $this->beto->id)->count())->toBe(1)
        ->and(DB::table('password_reset_tokens')->where('email', 'ana@example.com')->count())->toBe(0)
        ->and(DB::table('activity_log')->where('causer_id', $this->ana->id)->where('causer_type', User::class)->count())->toBe(0)
        ->and(DB::table('activity_log')->where('subject_id', $this->ana->id)->where('subject_type', User::class)->count())->toBe(0)
        ->and(DB::table('activity_log')->where('causer_id', $this->beto->id)->count())->toBeGreaterThanOrEqual(1);

    $registro = json_encode(DB::table('activity_log')->get());
    expect($registro)->not->toContain('ana@example.com')->and($registro)->not->toContain('DATO-DE-ANA');

    $traza = DB::table('activity_log')->where('description', 'calify.account_deleted')->get();
    expect($traza)->toHaveCount(1)
        ->and($traza[0]->log_name)->toBe('privacidad')
        ->and($traza[0]->causer_id)->toBeNull()
        ->and($traza[0]->subject_id)->toBeNull();

    Notification::assertSentOnDemand(
        AccountDeletedNotification::class,
        fn ($notification, array $channels, object $notifiable): bool => $notifiable->routes['mail'] === 'ana@example.com',
    );
});

it('la notificación de borrado va en cola', function () {
    expect(new AccountDeletedNotification)->toBeInstanceOf(ShouldQueue::class);
});

it('una cuenta del panel no se borra por la API', function () {
    Role::findOrCreate('operador', 'web');
    $this->ana->assignRole('operador');

    $this->actingAs($this->ana)->deleteJson('/api/v1/me', ['password' => 'contraseña-larga-1'])->assertStatus(403);

    expect(User::whereKey($this->ana->id)->exists())->toBeTrue();
});
```

**Test de aceptación 2:** `tests/Feature/Calify/PrivatePanelTest.php`

```php
<?php

use App\Http\Middleware\DenyAdminViaCloudflare;
use App\Models\DailyActivity;
use App\Models\HabitEntry;
use App\Models\HealthProfile;
use App\Models\JournalEntry;
use App\Models\MealRecord;
use App\Models\NutritionPlan;
use App\Models\PanicEvent;
use App\Models\WeightEntry;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('headless.vpn_only_admin', true);
    config()->set('headless.vpn_cidrs', ['10.77.0.0/24']);
});

it('el panel responde desde la VPN configurada', function () {
    $r = $this->withServerVariables(['REMOTE_ADDR' => '10.77.0.5'])->get('/admin/login');

    expect($r->status())->not->toBe(403);
});

it('el panel rechaza todo lo que no viene del rango configurado', function (string $ip) {
    $this->withServerVariables(['REMOTE_ADDR' => $ip])->get('/admin/login')->assertStatus(403);
    $this->withServerVariables(['REMOTE_ADDR' => $ip])->get('/admin')->assertStatus(403);
})->with([
    'internet' => '203.0.113.9',
    'otra red privada' => '10.78.0.5',
    'CGNAT de Tailscale, que aquí no se usa' => '100.64.0.5',
    'bridge de Docker' => '172.18.0.1',
]);

it('el panel rechaza lo que entra por Cloudflare aunque la IP parezca de la VPN', function () {
    $this->withServerVariables(['REMOTE_ADDR' => '10.77.0.5'])
        ->withHeaders(['CF-Connecting-IP' => '203.0.113.9'])
        ->get('/admin/login')
        ->assertStatus(403);
});

it('el panel monta el rechazo por Cloudflare', function () {
    expect(Filament::getPanel('admin')->getMiddleware())->toContain(DenyAdminViaCloudflare::class);
});

it('el panel y la Headless API no exponen ningún modelo de salud', function () {
    $salud = [
        DailyActivity::class, WeightEntry::class, JournalEntry::class, PanicEvent::class,
        MealRecord::class, NutritionPlan::class, HabitEntry::class, HealthProfile::class,
    ];
    $modelos = collect(Filament::getPanel('admin')->getResources())->map(fn (string $r): string => $r::getModel())->all();

    expect(array_values(array_intersect($modelos, $salud)))->toBe([])
        ->and(array_values(array_intersect((array) config('headless.extra_models'), $salud)))->toBe([]);

    foreach (glob(app_path('Filament').'/{,*/,*/*/}*.php', GLOB_BRACE) ?: [] as $archivo) {
        expect((string) file_get_contents($archivo))->not->toMatch('/App\\\\Models\\\\(DailyActivity|WeightEntry|JournalEntry|PanicEvent|MealRecord|NutritionPlan|HabitEntry|HealthProfile)\b/', $archivo);
    }
});

it('una cuenta de paciente no entra al panel ni desde la VPN', function () {
    $paciente = \App\Models\User::factory()->create();

    $r = $this->actingAs($paciente)->withServerVariables(['REMOTE_ADDR' => '10.77.0.5'])->get('/admin');

    expect($r->status())->not->toBe(200);
});
```

**Verificación:**

- `--rojo` de ambos archivos antes del código.
- `bash $S/verificar.sh backend-api 5 'cd /home/cesar/Dev/personal/calify-fit-api && tools/dev/test-aislado.sh backend-api tests/Feature/Calify'` → toda la carpeta `Calify` en verde (incluidos los dos casos de `/me` de la Tarea 4).
- `make test` y PHPStan como en la Tarea 3.

## Tarea 6 — Tipos generados, artefacto de despliegue en isla y cierre

**Archivos:** `app/Providers/TypeScriptTransformerServiceProvider.php` (nuevo), `bootstrap/providers.php`,
`resources/types/generated.d.ts` (generado y versionado), `docker-compose.prod.yml` y `Dockerfile` (solo si la
verificación lo exige), `README-despliegue.md` (sección «Calify»), `README.md` (sección «API de Calify»),
`tests/Feature/Calify/GeneratedTypesTest.php` y `tests/Feature/Calify/DeploymentArtifactTest.php` (nuevos, exactos).

**Tipos:**

- `TypeScriptTransformerServiceProvider` sigue el patrón real del scaffold
  (`presets/inertia-react/archivos/app/Providers/TypeScriptTransformerServiceProvider.php` en `hefesto-scaffold`):
  extiende `TypeScriptTransformerApplicationServiceProvider`, registra `LaravelDataTypeScriptTransformerExtension`,
  `transformDirectories(app_path('Data'))`, `outputDirectory(resource_path('types'))`,
  `writer(new GlobalNamespaceWriter('generated.d.ts'))`. Se genera con `php artisan typescript:transform`.
  El archivo resultante declara `App.Data.Calify.*` y es el que lee `calify-fit/scripts/sync-types.mjs`
  (`<backend>/resources/types/generated.d.ts`).
- Las uniones literales (`mood`, `status`, `source`, `kind`) deben salir como uniones de literales, no como `string`:
  usar el mecanismo que ofrezca la versión instalada (enum respaldado o atributo de tipo literal; **comprobar en
  `vendor/spatie/typescript-transformer`**). El criterio es el test y el chequeo `tsc` de abajo.
- Chequeo de compatibilidad con la PWA (no se commitea nada en `calify-fit`): crear en un directorio temporal
  `compat.ts` con este contenido y compilarlo con el TypeScript del frontend.

  ```ts
  /// <reference path="/home/cesar/Dev/personal/calify-fit-api/resources/types/generated.d.ts" />
  import type { DashboardData, MealAnalysis, JournalEntry, Track, WeightEntry, NutritionPlan, HabitEntry, PanicEvent, Session, HealthProfile } from '/home/cesar/Dev/personal/calify-fit/src/types/domain';

  type Assert<T extends true> = T;
  type Extends<A, B> = [A] extends [B] ? true : false;

  export type Checks = [
    Assert<Extends<App.Data.Calify.DashboardData, DashboardData>>,
    Assert<Extends<App.Data.Calify.MealAnalysisData, MealAnalysis>>,
    Assert<Extends<App.Data.Calify.JournalEntryData, JournalEntry>>,
    Assert<Extends<App.Data.Calify.TrackData, Track>>,
    Assert<Extends<App.Data.Calify.WeightEntryData, WeightEntry>>,
    Assert<Extends<App.Data.Calify.NutritionPlanData, NutritionPlan>>,
    Assert<Extends<App.Data.Calify.HabitEntryData, HabitEntry>>,
    Assert<Extends<App.Data.Calify.PanicEventData, PanicEvent>>,
    Assert<Extends<App.Data.Calify.SessionData, Session>>,
    Assert<Extends<App.Data.Calify.HealthProfileData, HealthProfile>>,
  ];
  ```

**Artefacto de despliegue (isla Docker rootless, patrón `hefesto-portal`):**

- Se conservan el `Dockerfile` (FrankenPHP/Octane) y el `docker-compose.prod.yml` del scaffold: un único `ports:` en
  `${ISLA_BIND_IP}:${ISLA_PUERTO}:8000` (la red del ingress), base y Redis sin puertos, Redis con `--requirepass`.
  No se añade `cloudflared`, `tailscale` ni ningún otro servicio. Solo se modifican si `docker build` o
  `docker compose config` fallan, y se anota la causa.
- `README-despliegue.md`, sección «Calify»: lista **solo los nombres** de las variables que van en sops con
  `infra-contabo/scripts/isla-secretos.sh` (`APP_KEY`, `DB_PASSWORD`, `DB_ROOT_PASSWORD`, `REDIS_PASSWORD`,
  `COMPOSER_GH_TOKEN`) y los valores no secretos de producción: `APP_URL=https://api-calify.hefesto-studio.cl`,
  `FRONTEND_URL=https://calify.hefesto-studio.cl`, `SANCTUM_STATEFUL_DOMAINS=calify.hefesto-studio.cl`,
  `SESSION_COOKIE=__Host-calify_session`, `SESSION_DOMAIN=` (vacío), `SESSION_SECURE_COOKIE=true`,
  `SESSION_SAME_SITE=lax`, `SESSION_ENCRYPT=true`, `TRUSTED_PROXIES=<subred de la isla, nunca 10.0.0.0/8>`,
  `HEFESTO_ADMIN_VPN_ONLY=true`, `HEFESTO_VPN_CIDRS=10.77.0.0/24`, `HEFESTO_HEADLESS_API_ENABLED=false`,
  `CALIFY_REGISTRATION_ENABLED=false`, `MFA_ENABLED=true`. `ANTHROPIC_API_KEY` **no** se incluye (es de `ia-foto`).
  Ningún valor secreto en el repo, en logs ni en ejemplos.
- `README.md`, sección «API de Calify»: tabla de endpoints de este plan, el flujo CSRF (`GET /api/v1/csrf` →
  `X-XSRF-TOKEN`), qué se cifra y qué no, y los contratos nuevos (`energy`, `cravings`, `treatmentReminder`,
  `consentedAt`, `duration_seconds`). `EstructuraDelReadmeTest` debe seguir en verde.

**Test de aceptación 1:** `tests/Feature/Calify/GeneratedTypesTest.php`

```php
<?php

use Illuminate\Support\Facades\Artisan;

it('generated.d.ts coincide con lo que producen las Data classes', function () {
    $ruta = resource_path('types/generated.d.ts');

    expect(file_exists($ruta))->toBeTrue("no existe {$ruta}: corré `php artisan typescript:transform` y commiteá el resultado");

    $versionado = (string) file_get_contents($ruta);

    try {
        expect(Artisan::call('typescript:transform'))->toBe(0, Artisan::output());
        $regenerado = (string) file_get_contents($ruta);
    } finally {
        file_put_contents($ruta, $versionado);
    }

    expect($regenerado)->toBe($versionado, 'resources/types/generated.d.ts quedó desincronizado de app/Data.');
});

it('declara cada contrato que consume la PWA', function (string $tipo) {
    $tipos = (string) file_get_contents(resource_path('types/generated.d.ts'));

    expect($tipos)->toContain('declare namespace App {')
        ->and($tipos)->toContain('namespace Calify {')
        ->and($tipos)->toContain("export type {$tipo} = {");
})->with([
    'SessionData', 'SessionUserData', 'DashboardData', 'ActivityTotalsData', 'MealAnalysisData', 'JournalEntryData',
    'TrackData', 'WeightEntryData', 'NutritionPlanData', 'HabitEntryData', 'PanicEventData', 'HealthProfileData',
    'MedicalRestrictionsData',
]);

it('los campos llevan el nombre y el tipo de src/types/domain.ts', function (string $patron) {
    $tipos = (string) file_get_contents(resource_path('types/generated.d.ts'));

    expect($tipos)->toMatch($patron);
})->with([
    '/\bstepGoal\??:\s*number\s*\|\s*null/',
    '/\bcalories\??:\s*number\s*\|\s*null/',
    '/\bcleanStreakDays:\s*number/',
    '/\bwalkMinutes:\s*number/',
    '/\bisDemo:\s*boolean/',
    '/\bweightKg:\s*number/',
    '/\bbreadFree\??:\s*boolean\s*\|\s*null/',
    '/\balcoholFree\??:\s*boolean\s*\|\s*null/',
    '/\benergy\??:\s*number\s*\|\s*null/',
    '/\bcravings\??:\s*number\s*\|\s*null/',
    '/\btags:\s*(string\[\]|Array<string>)/',
    '/\ballowed:\s*(string\[\]|Array<string>)/',
    '/\bdurationSeconds:\s*number/',
    '/\bproteinHint:\s*string/',
    '/\btreatmentReminder:\s*string/',
    '/\bconsentedAt\??:\s*string\s*\|\s*null/',
    '/\bclinicianStepTarget\??:\s*number\s*\|\s*null/',
    '/\bavoidAlcohol:\s*boolean/',
    '/\bacceptedDisclaimer:\s*boolean/',
]);

it('las uniones literales no se degradan a string', function (string $literal) {
    $tipos = (string) file_get_contents(resource_path('types/generated.d.ts'));

    expect($tipos)->toMatch('/["\']'.preg_quote($literal, '/').'["\']/');
})->with(['Calma', 'Bien', 'Cansancio', 'Ansiedad', 'Motivación', 'review', 'aligned', 'not_aligned', 'demo', 'clinician', 'zen', 'binaural', 'meditacion']);

it('ningún controlador de la API devuelve un modelo Eloquent', function () {
    foreach (glob(app_path('Http/Controllers/Api/V1/*.php')) ?: [] as $archivo) {
        $codigo = (string) file_get_contents($archivo);

        expect($codigo)->not->toMatch('/->toArray\(\)\s*\)/', $archivo)
            ->and($codigo)->not->toMatch('/response\(\)->json\(\s*\$\w+(->\w+\(\))?\s*\)/', $archivo)
            ->and($codigo)->toContain('ApiResponse::ok(', $archivo);
    }
});
```

**Test de aceptación 2:** `tests/Feature/Calify/DeploymentArtifactTest.php`

```php
<?php

it('ningún compose ni el Dockerfile traen túnel ni Tailscale', function () {
    foreach ([...(glob(base_path('docker-compose*.yml')) ?: []), ...(glob(base_path('compose*.y*ml')) ?: []), base_path('Dockerfile')] as $archivo) {
        $contenido = strtolower((string) file_get_contents($archivo));

        expect($contenido)->not->toContain('cloudflared', $archivo)->and($contenido)->not->toContain('tailscale', $archivo);
    }
});

it('en producción solo la app publica un puerto, y lo hace en la IP de la isla', function () {
    $compose = (string) file_get_contents(base_path('docker-compose.prod.yml'));
    $sinComentarios = (string) preg_replace('/^\s*#.*$/m', '', $compose);

    expect(preg_match_all('/^\s+ports:\s*$/m', $sinComentarios))->toBe(1)
        ->and($sinComentarios)->toMatch('/-\s*"\$\{ISLA_BIND_IP[^}]*\}:\$\{ISLA_PUERTO[^}]*\}:8000"/')
        ->and($sinComentarios)->not->toMatch('/-\s*"?0\.0\.0\.0:/')
        ->and($sinComentarios)->not->toMatch('/-\s*"?(3306|5432|6379):/');
});

it('Redis exige contraseña y la base no trae credenciales de plantilla', function () {
    $compose = (string) file_get_contents(base_path('docker-compose.prod.yml'));

    expect($compose)->toContain('--requirepass')
        ->and($compose)->toContain('${REDIS_PASSWORD:?')
        ->and($compose)->toContain('${DB_PASSWORD:?')
        ->and($compose)->toContain('DB_CONNECTION: mariadb');
});

it('la imagen corre FrankenPHP con Octane', function () {
    $dockerfile = (string) file_get_contents(base_path('Dockerfile'));
    $compose = (string) file_get_contents(base_path('docker-compose.prod.yml'));

    expect($dockerfile)->toMatch('/^FROM dunglas\/frankenphp:\d+\.\d+\.\d+-php8\.\d+/m')
        ->and($compose)->toContain('OCTANE_SERVER: frankenphp');
});

it('la guía de despliegue nombra los secretos sin traer ninguno', function () {
    $guia = (string) file_get_contents(base_path('README-despliegue.md'));

    foreach (['isla-secretos.sh', 'SESSION_COOKIE=__Host-calify_session', 'HEFESTO_VPN_CIDRS=10.77.0.0/24', 'TRUSTED_PROXIES', 'REDIS_PASSWORD', 'CALIFY_REGISTRATION_ENABLED=false', 'api-calify.hefesto-studio.cl'] as $esperado) {
        expect($guia)->toContain($esperado);
    }

    expect($guia)->not->toContain('ANTHROPIC_API_KEY')
        ->and($guia)->not->toMatch('/^SESSION_DOMAIN=\.\S+/m')
        ->and($guia)->not->toMatch('/(APP_KEY|DB_PASSWORD|DB_ROOT_PASSWORD|REDIS_PASSWORD|COMPOSER_GH_TOKEN)=\S{8,}/')
        ->and($guia)->not->toContain('10.0.0.0/8');
});
```

**Verificación (final):**

- `--rojo` de ambos archivos antes del código.
- `bash $S/verificar.sh backend-api 6 'cd /home/cesar/Dev/personal/calify-fit-api && tools/dev/test-aislado.sh backend-api tests/Feature/Calify/GeneratedTypesTest.php tests/Feature/Calify/DeploymentArtifactTest.php'` → verde.
- `bash $S/verificar.sh backend-api final 'D=$(mktemp -d) && cp <ruta-del-compat.ts> $D/compat.ts && npx -y node@24 /home/cesar/Dev/personal/calify-fit/node_modules/.bin/tsc --noEmit --strict --skipLibCheck --target es2022 --moduleResolution bundler --module esnext $D/compat.ts'` → 0 errores.
- `bash $S/verificar.sh backend-api final 'cd /home/cesar/Dev/personal/calify-fit-api && DOCKER_BUILDKIT=1 COMPOSER_GH_TOKEN="$(gh auth token --user buguenocesar92)" docker build --secret id=composer_auth,env=COMPOSER_GH_TOKEN -t calify-fit-api:verificacion .'` → imagen construida (el token no se imprime ni queda en capas; `HigieneDeDespliegueTest` lo vigila). Si el `Dockerfile` espera otro id de secreto, usar el que declara.
- `bash $S/verificar.sh backend-api final 'cd /home/cesar/Dev/personal/calify-fit-api && E=$(mktemp) && printf "DB_PASSWORD=x\nDB_ROOT_PASSWORD=x\nREDIS_PASSWORD=x\n" > $E && ISLA_SLUG=calify-fit-api ISLA_ENV_FILE=$E ISLA_DATOS=/tmp/isla ISLA_BIND_IP=127.0.0.1 ISLA_PUERTO=18021 DB_PASSWORD=x DB_ROOT_PASSWORD=x REDIS_PASSWORD=x COMPOSER_GH_TOKEN=x docker compose -f docker-compose.prod.yml config -q'` → salida 0.
- `bash $S/verificar.sh backend-api final 'cd /home/cesar/Dev/personal/calify-fit-api && make test'` → suite completa en verde.
- `bash $S/verificar.sh backend-api final 'cd /home/cesar/Dev/personal/calify-fit-api && docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G'` → `[OK] No errors` (nivel 8, sin añadir `ignoreErrors` ni bajar el nivel).
- `bash $S/verificar.sh backend-api final 'cd /home/cesar/Dev/personal/calify-fit-api && make pint-test'` → sin diferencias.
- `bash $S/verificar.sh backend-api final 'cd /home/cesar/Dev/personal/calify-fit-api && docker compose exec -T app composer audit --no-dev --format=plain'` → sin avisos.
- `bash $S/verificar.sh backend-api final 'cd /home/cesar/Dev/personal/calify-fit-api && red-team-fuzzer .'` y `bash $S/verificar.sh backend-api final 'cd /home/cesar/Dev/personal/calify-fit-api && universal-pattern-detector --with-semgrep .'` → salida 0.

**Criterios de aceptación:** los diez archivos de test de `tests/Feature/Calify/` en verde; la suite del scaffold en
verde con un único candado modificado (la línea de `ApiExigeSegundoFactorTest`); PHPStan nivel 8 limpio;
`generated.d.ts` versionado y compatible con `domain.ts`; imagen construida; un commit local por tarea en
`feature/backend-api`; ningún archivo de `calify-fit` ni de `hefesto-scaffold` modificado.

## Fuera de alcance

- **Cambios en la PWA** (`calify-fit`): pedir el token a `GET /api/v1/csrf` en vez de leer la cookie `XSRF-TOKEN`,
  dejar de llamar a `/sanctum/csrf-cookie`, quitar el modo token, restaurar la sesión con `GET /api/v1/me`, consumir
  `GET /journal`, `/panic/events`, `/profile`, borrado y exportación, y `npm run sync:types -- ../calify-fit-api`.
  Hasta entonces el modo `live` de la PWA **no** inicia sesión contra esta API.
- Análisis de comida con IA, cola de visión y `ANTHROPIC_API_KEY` (etapa `ia-foto`).
- Despliegue real: alta de la isla en `infra-contabo`, secretos en sops, DNS, Caddy, `desplegar.yml`/`migrar.yml`,
  smoke test (etapa `produccion`). Aquí solo se deja el artefacto verificable en local.
- Segundo factor para la cuenta de paciente, recuperación y cambio de contraseña por la API.
- Cola de sincronización offline y resolución de conflictos entre dispositivos.
- Almacenamiento de fotos en el servidor (las fotos corporales nunca salen del dispositivo).
- Purga de datos borrados dentro de los respaldos ya hechos (se rige por la retención del rol `islas`).
- Recursos de Filament sobre datos de salud, consola Inertia, landing a medida.
- Push de `feature/backend-api`, PR y merge: los hace el arquitecto tras la revisión.

PLAN_LISTO
