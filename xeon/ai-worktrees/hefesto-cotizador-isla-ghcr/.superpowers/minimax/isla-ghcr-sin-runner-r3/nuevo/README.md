# Hefesto Scaffold — Laravel 13 + Filament 5 + Docker (FrankenPHP)

**Generador de sistemas Hefesto.** Este repositorio no es un sistema: es la plantilla desde
la que nacen los sistemas Hefesto, con la estructura, las prácticas de seguridad y los
candados (tests que fijan decisiones) ya resueltos, y el despliegue en una **isla Docker
rootless** del servidor (infra-contabo, rol `islas`).

Software propietario: ver [`LICENSE`](LICENSE).

## Generar un proyecto

El generador es un binario PHP, `bin/scaffold` (`./scaffold` es un shim que lo invoca).
Tiene tres modos que llegan al **mismo manifiesto validado** antes de tocar el disco, y un
`--dry-run` que imprime el plan completo sin escribir nada.

```bash
./scaffold new                                    # asistente (en una terminal)
./scaffold new "Mi Sistema" --shared=hefesto      # directo, con flags
./scaffold new --desde=/ruta/scaffold.json        # con manifiesto (la interfaz para agentes)
```

Forma completa:

```
./scaffold new <Nombre> --shared=hefesto [destino] [--port=8001]
                        [--frontend=livewire|inertia-react] [--db=mariadb|postgres]
                        [--preset=completo] [--con=a,b] [--desde=scaffold.json]
                        [--with-rust-wasm] [--with-go-gateway] [--with-polars]
                        [--no-up] [--no-git] [--no-assets] [--repos-locales[=DIR]]
                        [--dry-run] [-v]
```

- **`--shared=hefesto` es obligatorio.** El scaffold genera sólo sistemas Hefesto, pero la
  entidad se declara siempre: sumar otra tiene que ser una decisión escrita (paquete,
  paleta, repositorio), nunca un valor por omisión que mezcle una dentro de otra.
- **`--db`** elige el motor: `mariadb` (por omisión; funciones VECTOR nativas) o `postgres`
  (para graduar un MVP que nació en Supabase **sin cambiar de motor**). Cambia el compose de
  desarrollo y el de producción, el CI y las bases de pruebas (`tools/aplicar-motor-db.php`).
  Las migraciones se comprueban en **los dos** motores: `MigracionesPortablesTest` corre
  y revierte todas en el motor que no es el del proyecto (el CI levanta los dos).
- **`--with-rust-wasm`, `--with-go-gateway` y `--with-polars`** suman los presets opcionales
  `rust-wasm`, `go-gateway` y `polars`: cada uno copia su directorio del núcleo políglota
  (`core-rs/`, `gateway-go/`, `data-py/`) más su workflow al proyecto generado. Son
  **aditivos** (se suman a `--con` y a `opcionales` del manifiesto, sin pisar) y no instalan
  Rust, Go ni uv.
- **`--repos-locales`** resuelve los paquetes `hefesto/*` desde sus copias en disco
  (`DIR/hefesto-laravel-*`, por omisión el padre de este repo) con repositorios `path`, y
  sincroniza `composer.lock` con ellas: para generar y probar sin token. **Nunca** para un
  proyecto que se va a desplegar (`tools/repos-locales.php`).
- `--port` fija el bloque de puertos de desarrollo (app y BD, sólo en `127.0.0.1`); sin él se
  busca el primer bloque libre desde 8001. `--no-up`, `--no-git` y `--no-assets` apagan la
  post-generación; `-v` muestra el comando exacto de cada operación.

Desde el `Makefile`: `make new name="Mi Sistema" shared=hefesto [frontend=…] [db=…] [port=…]`.

`scaffold.json` (esquema en `presets/esquema.json`) es la única fuente de verdad de lo que se
genera y queda en la raíz del proyecto nuevo junto con `.scaffold-meta.json`. Sobre un
proyecto ya generado: `scaffold info --proyecto=<ruta>` y `scaffold add <opcional> --proyecto=<ruta>`
(por ejemplo, `scaffold add rust-wasm --proyecto=<ruta>`).

## Paquetes Hefesto

El proyecto consume `hefesto/laravel-shared` (RUT, coordenadas, privacidad Ley 21.719,
auditoría, correo) y `hefesto/laravel-ui` (componentes `<x-hefesto::…>`, tema del panel,
`HefestoPanel`), y en desarrollo `hefesto/laravel-candados`. Viven en repositorios
**privados** `github.com/buguenocesar92/hefesto-laravel-*`: `composer install` necesita un
token de solo lectura (en desarrollo, `COMPOSER_AUTH_FILE`; en la isla, `COMPOSER_GH_TOKEN`
de su `.env`, que llega al build como secreto de BuildKit). Detalle en
[`docs/PAQUETE-COMPARTIDO.md`](docs/PAQUETE-COMPARTIDO.md).

## Las tres capas

| Capa | Tecnología | Dónde |
|---|---|---|
| Landing pública (SEO) | Blade puro, sin JavaScript ni sesión | `/`, `config/sitio.php`, `resources/views/sitio/` |
| Consola de operador (opcional) | Inertia + React + TypeScript (`--frontend=inertia-react`) | `/consola`, `resources/js/consola/` |
| Panel privado | Filament 5 + Livewire 4 en modo SPA | `/admin`, `app/Filament/` |

Seguridad de fábrica: CSP con nonce por petición (spatie/laravel-csp), cabeceras de
endurecimiento, MFA obligatoria en el panel, cifrado de campos sensibles
(`EncryptedSeguro`), límites por IP, proxies de confianza acotados (`TRUSTED_PROXIES`) y
módulo ARCOP de privacidad.

## Desplegar: islas Docker rootless

Cada proyecto corre en su **isla**: un usuario sin privilegios con su propio dockerd
rootless y un único puerto en la red interna del borde. La imagen la publica el workflow
`imagen.yml` en GHCR, con la etiqueta del SHA de `main`, y el despliegue lo hace
`isla-desplegar` **desde el host de la isla** (la isla no tiene runner). Las migraciones
**nunca** se aplican solas (se revisa su SQL y se aplican a mano).
`./scaffold provision <slug> --uid=… --dominio=…` imprime la entrada de `islas_lista` y los
secretos que van en sops. Todo en [`README-despliegue.md`](README-despliegue.md).

## Día a día

```bash
make up          # levanta app, worker, base y redis (desarrollo)
make test        # Pest contra la base aislada sistema_test
make pint        # formato
make doctor      # diagnóstico del entorno
```

Tests desde un worktree o con otra sesión activa: `tools/dev/test-aislado.sh <nombre>`
(contenedor desechable con base propia; `TEST_AISLADO_MOTOR=postgres` en proyectos Postgres).

Los tests del generador viven en `tests/Generador/` y no viajan al proyecto generado:

```bash
php -d memory_limit=1G vendor/bin/pest --testsuite=Generador
```

### Suite en rojo por el entorno (no son defectos del código)

Diagnosticado el 2026-10-29 con la suite completa en MariaDB desechable (1064 pasan, 6 se saltan):

- **Sin archivo de entorno ni `APP_KEY`** (worktree o checkout recién creado): los tests que arrancan
  la app emiten un warning de `file_get_contents(...)` (los 9 casos de `.gitkeep` en `storage/*` y los de
  `ExclusionesTest`) y los de HTTP fallan con `MissingAppKeyException`. Los `.gitkeep` están versionados
  y no los ignora `.gitignore`. Se corrige con `cp .env.example .env && php artisan key:generate`.
- **`npm` 10 ya no es un rojo de entorno** (corregido en #43): el generador fijaba versiones de `vitest`/`vite`
  que rompían el Arborist de npm 10 (`Cannot read properties of null (reading 'edgesOut')`); ahora usa
  `vitest ^5.0.5` y `@types/node ^22.12` y `ComandoNewTest` («consola Inertia + React») pasa también con npm 10.
- **SQLite no es un motor soportado**: la migración de `personas` usa `REGEXP_REPLACE` en una columna
  generada (MariaDB/PostgreSQL). La suite corre solo en MariaDB o PostgreSQL, como el CI; el motor lo
  decide `DB_CONNECTION` en el entorno y `phpunit.xml` fija la base `sistema_test`.

## Tecnologías principales

- Laravel 13 sobre FrankenPHP/Octane (Docker multi-stage), colas con Redis.
- Filament 5 + Livewire 4 (SPA), roles y permisos con Shield (fijado en `~4.2.0`).
- MariaDB 11 o PostgreSQL 17.
- Pest 4, PHPStan nivel 8, Pint, Playwright (accesibilidad WCAG 2.2 AA, rendimiento, móvil).

## Estructura del Scaffold

```
hefesto-scaffold/
├── app/
│   ├── Filament/                 # Recursos y configuración de Filament
│   │   └── Resources/
│   │       └── OnboardingTourResource.php # CRUD del sistema de guías
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── OnboardingController.php # API para tours guiados
│   │   └── Middleware/
│   │       └── TwoFactorAuthentication.php # Middleware MFA
│   ├── Livewire/
│   │   └── VerificarMfa.php       # Controlador Livewire de doble factor
│   └── Models/
│       ├── OnboardingProgress.php # Progreso de guías del usuario
│       ├── OnboardingStep.php     # Pasos individuales del tour
│       └── OnboardingTour.php     # Tours definidos en base de datos
├── database/
│   └── migrations/
│       └── 2026_06_07_000001_create_onboarding_system_tables.php # Migración del onboarding
├── docker/
│   ├── docker-entrypoint.prod.sh # Entrypoint de producción (sin migraciones automáticas)
│   └── supervisord.conf          # Worker y planificador en desarrollo
├── docs/
│   └── manual/
│       └── MANUAL_USUARIO.md     # Plantilla de manual base Markdown
├── e2e/                          # Entorno de pruebas Playwright
│   ├── manual/
│   │   └── capturas.spec.ts      # Generación automática de capturas de pantalla
│   ├── tests/
│   │   ├── auth.setup.ts
│   │   └── helpers.ts
│   ├── build-manual.mjs          # Compilador a HTML / PDF (A4)
│   ├── manual.config.ts          # Configuración Playwright para fotos
│   └── playwright.config.ts      # Configuración Playwright para E2E
├── public/
│   └── js/
│       └── onboarding.js         # Core JS del tour interactivo (TTS + navegación)
├── resources/
│   └── views/
│       ├── livewire/
│       │   └── verificar-mfa.blade.php # Vista de verificación OTP
│       └── onboarding/
│           └── scripts.blade.php  # Scripts de inicialización del tour
├── tests/
│   └── Feature/
│       ├── EsquemaDiagramaTest.php # Test para evitar drifts de BD y esquemas
│       └── MigracionesPortablesTest.php # Migraciones en MariaDB y PostgreSQL
├── tools/
│   ├── aplicar-motor-db.php      # Cambia el árbol base de MariaDB a PostgreSQL
│   └── repos-locales.php         # hefesto/* desde copias locales (sólo desarrollo)
├── Dockerfile                    # Multi-stage build (Composer + Node + FrankenPHP)
├── docker-compose.yml            # Desarrollo
├── docker-compose.prod.yml       # Producción en la isla (autónomo)
├── docker-entrypoint.sh          # Arranque e inicialización en desarrollo
└── test-all.sh                   # Orquestador de pruebas y compilación de manuales
```

## Documentación

| Archivo | Qué cuenta |
|---|---|
| [`README-despliegue.md`](README-despliegue.md) | Despliegue en islas: contrato, primera vez, migraciones, respaldos |
| [`docs/PAQUETE-COMPARTIDO.md`](docs/PAQUETE-COMPARTIDO.md) | Los paquetes hefesto/* y cómo se cablean |
| [`docs/FRONTEND-INERTIA-REACT.md`](docs/FRONTEND-INERTIA-REACT.md) | La consola Inertia + React |
| [`CLAUDE.md`](CLAUDE.md) | Convenciones para agentes y personas |
| [`CHANGELOG.md`](CHANGELOG.md) | Historial |

## Capacidades actuales del scaffold

El scaffold ya no genera solamente una aplicación Laravel: genera un sistema completo,
auditable y preparado para que agentes lo operen mediante CLI.

### Arquitectura y generación

```bash
./scaffold architect --json                 # entrevista/recomendación para agentes
./scaffold architect --generar --json       # recomienda y genera el proyecto
./scaffold catalogo --json                  # catálogo de presets
./scaffold new "Portal" --shared=hefesto \
  --frontend=astro-react --db=mariadb \
  --con=python-fastapi,terreno
./scaffold new "Portal" --shared=hefesto --with-rust-wasm --with-polars
```

El recomendador decide entre los cascarones A–E de Aegis Factory según propósito,
criticidad, datos, exposición y operación:

- **A:** Laravel 13, Filament 5, FrankenPHP/Octane, MFA, ARCOP y privacidad.
- **B:** FastAPI para automatización, scraping, Playwright, BeautifulSoup, Celery y
  Redis, con límites, idempotencia y trazabilidad.
- **C:** Astro + React + Tailwind para sitios públicos estáticos, SEO y rutas dinámicas.
- **D:** cliente offline-first para terreno, cola IndexedDB cifrada y sincronización idempotente.
- **E:** MVP con PostgreSQL y Row-Level Security, listo para graduar a producción.

### API headless y CMS dinámico

Los recursos Filament se descubren automáticamente, pero solo se publican como API
versionada los que estén en `headless.allowed_resources`; vacío significa nada publicado,
`excluded_resources` resta aunque el recurso esté permitido y publicar es un cambio de
código. El sistema aplica una lista de campos segura (fail-closed), evita PII accidental
y soporta tokens SHA-256 con scopes `read:ssg` y `write:cms`:

```bash
php artisan hefesto:api-token create cloudflare-ssg --scopes=read:ssg --json
```

Astro consulta el esquema y genera `src/pages/[resource]/[slug].astro`; al crear, editar o
eliminar un registro, el outbox dispara un evento idempotente hacia GitHub
`repository_dispatch` y/o un Deploy Hook de Cloudflare Pages. El resultado queda siempre
versionado en GitHub y el despliegue lo compila automáticamente.

#### Quién administra los tokens: `manage_headless_api_token`

Ver, emitir y revocar tokens Headless API exige un único permiso, `manage_headless_api_token`.
Lo gobierna `HeadlessApiTokenPolicy`, y `view_any_user` no basta. `RolesSeeder` crea el permiso
pero no se lo da a nadie. Hasta que alguien lo asigne, solo `super_admin` opera los tokens.
Es lo seguro por omisión: una credencial de máquina que escribe en el CMS no se reparte sola.

No se lo des al rol `administrator`. `RolesSeeder::syncPermissions` reescribe sus permisos
cada vez que corre `env:provision`, y se lo quitaría en silencio. Dalo con un rol propio.
Puedes hacerlo desde la pantalla de Roles de Shield, donde aparece como permiso
personalizado, o así:

```php
use Spatie\Permission\Models\Role;

$rol = Role::firstOrCreate(['name' => 'operador_headless', 'guard_name' => 'web']);
$rol->givePermissionTo(['access_panel_admin', 'manage_headless_api_token']);
$usuario->assignRole('operador_headless'); // se suma a los roles que ya tenga
```

### Zero-Exposure

El panel `/admin` queda cerrado por defecto fuera de Tailscale. La API y el webhook CMS
requieren simultáneamente Bearer token, una IP VPN autorizada o un Service Token de
Cloudflare Access, además de HMAC con tolerancia temporal para webhooks. Las operaciones
de escritura requieren allowlist explícita. El backend no se publica directamente:
Cloudflare Tunnel limita el acceso al API headless y los servicios internos no exponen
puertos públicos.

### CLI agent-native y control plane Aegis

Todos los comandos relevantes tienen salida JSON para `cli-anything-hefesto`, agentes de
IA y automatizaciones:

```bash
cli-anything-hefesto questions --json
cli-anything-hefesto recommend --tipo=catalogo --json
cli-anything-hefesto generate --nombre="Mi Portal" --tipo=landing --json
./scaffold doctor --json
./scaffold test --all --json
./scaffold lint --strict --json
./scaffold security --sbom --sast --sca --json
./scaffold evidence --format=json
./scaffold upgrade --dry-run --json
```

`security` ejecuta secretos (gitleaks), SAST (semgrep `p/php` + `p/secrets`), SCA (composer/npm/pip-audit) y SBOM
CycloneDX; con `--sast`, si falta gitleaks o semgrep el resultado es `ok: false` y los lista en `missing`. Los workflows
incluyen PHPStan 8, Pint, Pest, Playwright/WCAG, Trivy, Gitleaks y pruebas de los
proyectos generados. `upgrade` exige `--dry-run` para evitar cambios silenciosos.

### Frontend y calidad visual

El preset Astro/React incluye perfiles institucional, comercial, premium e inmersivo,
Tailwind 4, componentes accesibles tipo shadcn, Radix Slot, Lucide, Motion, reduced-motion,
focus-visible, validación de WCAG, licencias, rendimiento y presupuesto de JavaScript.
Los recursos visuales se mantienen como código del proyecto para que sean auditables y
reproducibles, sin depender de un proveedor de UI en tiempo de ejecución.

### Operación segura

Cada proyecto genera `aegis.yaml`, CI/CD, Docker rootless, respaldo y evidencia de release.
Las migraciones se prueban en MariaDB y PostgreSQL; los secretos se inyectan desde el
secret manager y nunca se versionan. Para continuar el trabajo, revisar primero
[`docs/ARQUITECTURA-HEADLESS-ASTRO-CLI-ANYTHING.md`](docs/ARQUITECTURA-HEADLESS-ASTRO-CLI-ANYTHING.md),
[`docs/AEGIS-CONTROL-PLANE.md`](docs/AEGIS-CONTROL-PLANE.md) y los contratos en
[`schemas/openapi/headless-v1.json`](schemas/openapi/headless-v1.json).
