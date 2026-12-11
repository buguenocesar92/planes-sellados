# Hefesto Portal

Portal de Hefesto: el sitio público, el área del cliente y el panel privado de
administración, en una sola aplicación Laravel. Este README describe **lo que hay
hoy en `develop`** (revisado el 2026-11-30, commit `3b062ed`).

## Estado

| Qué | Estado | Evidencia |
|---|---|---|
| Código | Rama `develop`, versión `1.0.0-rc.1` (`VERSION`) | `git log`, verificado 2026-11-30 |
| Producción | **Sin verificar.** El repositorio no tiene rama `main` y el despliegue está apagado (`DESPLIEGUE_ISLA=false`) | `gh api`, verificado 2026-11-30; el servidor no se consultó |
| Apertura al público | Bloqueada por diseño hasta que el abogado apruebe términos, privacidad y encargo (candado L19, sin interruptor) | `README-despliegue.md`, «Textos legales» |
| Sitio público en Astro + React | En revisión, sin fusionar (PR #31, borrador) | `gh pr list`, verificado 2026-11-30 |

Todo se construye y se prueba contra el registro de pruebas, Flow sandbox y un
n8n de pruebas.

### Hacia dónde va

La plataforma unificada de Hefesto (spec del 2026-11-30, decisión D1, aprobada)
deja a este portal como **solo sitio público**. La cuenta del cliente y su panel
pasarán a «Central», que será el único lugar donde vive la cuenta. El área `/app`
y la API `/api/v1/cliente` de este repositorio se migrarán allá más adelante. No
hay fecha. Mientras tanto siguen aquí y se mantienen.

## Qué hace

| Parte | Tecnología | Rutas |
|---|---|---|
| Sitio público (SEO) | Blade, sin JavaScript de framework | `/`, `/plataforma`, `/estudio`, `/precios`, `/legal/*`, `/contacto` y sus pares en inglés bajo `/en` |
| Cuenta | Blade + Livewire | `/registro`, `/ingresar`, `/recuperar-clave`, verificación de correo y segundo factor |
| Área del cliente | Inertia + React + TypeScript | `/app/**`: Mi sistema, Mis sistemas, alta, progreso, acciones, Estudio, Marca y Maquetas |
| Consola de operador | Inertia + React + TypeScript | `/consola/**` |
| Panel privado | Filament + Livewire | `/admin/**` (solo desde la red permitida en `ADMIN_ALLOWED_CIDRS`) |
| API pública | JSON, sin sesión | `/api/v1/publico`: recursos de solo lectura, `POST /contacto` y `POST /chat` |
| API del área de cliente | JSON, con cookie de sesión | `/api/v1/cliente`: sesión, segundo factor, perfil, Mi sistema y pedidos |
| Vista previa de maquetas | Blade en un origen aparte | `/v/*` en el host de `MAQUETAS_HOST` |

Los tipos TypeScript se generan desde las Data classes (`npm run types:generate`);
no se escriben a mano.

Varias funciones nacen apagadas y se encienden con `php artisan feature <nombre>
encendida`, sin redesplegar: `asistente-ia`, `marca`, `logo-generation`,
`maquetas`, `plantillas` y `plantillas-descargas` (`config/features.php`).

## Versiones

Leídas el 2026-11-30 de `composer.json`, `composer.lock`, `package.json`,
`package-lock.json`, `e2e/package.json` y `Dockerfile`. La columna «Instalada» es
la del archivo de bloqueo.

| Paquete | Pedida | Instalada |
|---|---|---|
| PHP | `^8.4` | 8.5.13 en la imagen (FrankenPHP 1.13.6, fijada por digest); 8.5 en el CI |
| laravel/framework | `^13.0` | v13.42.0 |
| filament/filament | `^5.10.1` | v5.11.0 |
| livewire/livewire | (por Filament) | v4.4.8 |
| inertiajs/inertia-laravel | `^3.3` | v3.5.1 |
| laravel/octane | `^2.15` | v2.19.1 |
| laravel/pennant | `^1.26` | v1.26.0 |
| spatie/laravel-data | `^4.23` | 4.23.0 |
| spatie/laravel-typescript-transformer | `^3.3` | 3.3.0 |
| spatie/laravel-csp | `^3.28` | 3.28.3 |
| bezhansalleh/filament-shield | `~4.2.0` | 4.2.0 |
| pestphp/pest | `^4.7` | v4.7.8 |
| larastan/larastan | `^3.10` | v3.10.0 (PHPStan 2.3.1) |
| react / react-dom | `^19.2` | 19.3.0 |
| @inertiajs/react | `^3.7` | 3.8.0 |
| typescript | `^5.9` | 5.9.3 |
| vite | `^8.3.5` | 8.3.5 |
| tailwindcss | `^4.3.3` | 4.3.3 |
| vitest | `^4.1.12` | 4.1.12 |
| @playwright/test (en `e2e/`) | `^1.63.0` | sin verificar (no se leyó `e2e/package-lock.json`) |
| Node | — | 26 en la imagen y en el job de Pest; 24 en los jobs de consola y E2E |

Servicios de desarrollo (`docker-compose.yml`): MariaDB 11.8.9, Redis 7,
PostgreSQL 17 para el registro de pruebas y ClamAV 1.5.4 (perfil `antivirus`).

## Instalar y correr

Hace falta Docker con Compose y, para las pruebas que leen el registro de
tenants, un checkout de `hefesto-registro` junto a este.

```bash
make init          # la primera vez: construye, levanta, migra y siembra
make up            # levanta app, worker, MariaDB y Redis (http://localhost:8231)
make test          # Pest con base aislada sistema_test (levanta el registro de pruebas)
make pint-test     # formato
docker compose exec app ./vendor/bin/phpstan analyse
npm run types:check
npm run test:js    # Vitest
make down
```

Desde un worktree, o con otra sesión usando el mismo checkout, las pruebas van
con `tools/dev/test-aislado.sh <nombre>` (base propia por corrida). `make help`
lista el resto.

## Pruebas

Contadas el 2026-11-30 sobre `3b062ed`, **sin ejecutarlas**. Es un conteo de
declaraciones en el código: un caso con varios juegos de datos cuenta una vez, así
que el número que informa Pest al correr es mayor.

| Batería | Casos | Cómo se contó |
|---|---|---|
| Pest (PHP) | 1938 en 274 archivos | `grep -rE "^\s*(it\|test)\(" tests --include=*.php \| wc -l` |
| Vitest (React) | 157 en 20 archivos | el mismo patrón sobre `resources/js`, archivos `*.test.ts` y `*.test.tsx` |
| Playwright (E2E) | 42 en 13 archivos | el mismo patrón sobre `e2e/tests`, archivos `*.spec.ts` |
| bats (guiones de `tools/dev`) | 11 en 1 archivo | `grep -c "^@test"` |

La última corrida completa anotada en el repositorio es la de la PR #33
(2026-11-21): 2704 pruebas pasaron y 80 se omitieron. No se repitió hoy.

## Documentación larga

| Documento | Para qué |
|---|---|
| [`README-despliegue.md`](README-despliegue.md) | Despliegue en la isla, CI, variables, interruptores, migraciones y operación |
| [`CHANGELOG.md`](CHANGELOG.md) | Qué cambió y por qué |
| [`docs/decisiones-pendientes.md`](docs/decisiones-pendientes.md) | Lo que falta decidir, con dueño |
| [`docs/env-pendiente.md`](docs/env-pendiente.md) | Lo que falta en la plantilla de entorno |
| [`docs/v0-pendiente-revision.md`](docs/v0-pendiente-revision.md) | Pantallas del cliente que esperan la revisión visual |
| [`docs/API-PUBLICA.md`](docs/API-PUBLICA.md) | Contrato de `/api/v1/publico` |
| [`docs/API-CLIENTE.md`](docs/API-CLIENTE.md) | Contrato de `/api/v1/cliente` |
| [`docs/AISLAMIENTO.md`](docs/AISLAMIENTO.md) | Qué datos ve cada cliente y qué no cubre el aislamiento |
| [`docs/CORREO-RESEND.md`](docs/CORREO-RESEND.md) | Correo del formulario de contacto |
| [`docs/FRONTEND-INERTIA-REACT.md`](docs/FRONTEND-INERTIA-REACT.md) | Cómo está armada la capa Inertia + React |
| [`docs/superpowers/specs/`](docs/superpowers/specs/) y [`plans/`](docs/superpowers/plans/) | Diseños y planes por tema |
| [`docs/migraciones/`](docs/migraciones/) | SQL revisable de cada migración |

## Origen

Generado el 2026-10-02 con el scaffold (rama `develop`, commit en
`.scaffold-meta.json`) y después se le aplicó la capa Inertia + React. Nació sin
paquetes compartidos de ninguna entidad: lo que esos paquetes aportaban y es
garantía de seguridad se reescribió localmente (tabla de abajo), y los módulos que
no son de Hefesto se retiraron.

## Garantías de seguridad reescritas localmente

| Garantía | Dónde | Test |
|---|---|---|
| Cifrado en reposo de datos sensibles | `app/Casts/EncryptedSeguro.php` | `EncryptedSeguroTest` |
| No arrancar en producción con credenciales del ejemplo | `app/Support/Seguridad/CredencialesDePlantilla.php` | `CandadoDeCredencialesDePlantillaTest` |
| MFA ni apagada ni regalada en producción | `app/Support/Seguridad/SegundoFactorEnProduccion.php` | `CandadosDeConfiguracionTest` |
| Trazas de error no salen del país | `app/Support/Errores/ReporteDeErrores.php` | `CandadosDelEcosistemaTest` |
| API exige segundo factor | grupo `api.autenticada` | `ApiExigeSegundoFactorTest` |
| Rotar la contraseña cierra las sesiones | `authenticateSessions()` | `RotarLaContrasenaCierraLasSesionesTest` |
| Pantallas autenticadas sin caché | `SinCacheParaAutenticados` | `PantallasAutenticadasSinCacheTest` |
| Policies del panel | `app/Policies/*` | `PoliciesDelPanelTest`, `PoliciesCubrenTodoTest` |
| Supresión de cuenta (Ley 21.719) | `User::anonimizar()` | `SupresionDeCuentaTest` |
| Aislamiento por tenant (la base es MariaDB: no hay RLS) | `app/Models/Concerns/AcotadoAlTenant.php` | `AislamientoPorTenantTest` |
| RLS del registro (propuesta; la aplica el registro) | `database/registry/politicas-rls.sql` | `PoliticasDelRegistroTest` |
| Conexión al registro verificada y con contraseña | `config/database.php` | `RegistroEndurecidoTest` |

## Dos bitácoras

El portal escribe en dos, y son de distinta naturaleza:

| Bitácora | Qué es | Para qué |
|---|---|---|
| `portal_audit` (`app/Models/PortalAudit.php`) | Cadena **append-only** con huellas HMAC encadenadas | El registro de referencia: acciones sensibles, con la cadena que no se puede reescribir sin romperla |
| `activity_log` (`spatie/laravel-activitylog`) | Registro de actividad de Eloquent (modelos, ingresos, respaldos) | El rastro de actividad ordinaria: quién cambió qué |

Una **tercera** está en camino: el módulo `Auditoria` de
`hefesto/laravel-shared` v0.2. No está instalado en este repositorio (verificado
2026-11-30 en `composer.json`); si `v0.2.0` ya se publicó queda sin verificar.
Cuando exista, hay que
decidir cuál es la bitácora de referencia: la recomendación es que **`portal_audit`
siga siéndolo** (es la única con cadena de huellas) y que el módulo compartido
sea el rastro **entre** sistemas, no dentro del portal.

## Aislamiento por tenant

El aislamiento (qué datos ve cada cliente, y el RLS del registro, que es
PostgreSQL y vive en otro repositorio) está documentado en
[`docs/AISLAMIENTO.md`](docs/AISLAMIENTO.md).

## Estructura

```
hefesto-portal/
├── app/
│   ├── Casts/
│   │   └── EncryptedSeguro.php     # Cifrado en reposo tolerante a filas viejas
│   ├── Http/
│   │   └── Middleware/
│   │       └── TwoFactorAuthentication.php # Middleware MFA
│   ├── Livewire/
│   │   └── VerificarMfa.php        # Verificación del segundo factor
│   └── Support/
│       ├── Errores/
│       │   └── ReporteDeErrores.php # Sentry solo a destino propio
│       └── Seguridad/
│           ├── CredencialesDePlantilla.php
│           └── SegundoFactorEnProduccion.php
├── resources/
│   └── views/
│       └── livewire/
│           └── verificar-mfa.blade.php # Vista de verificación OTP
├── tests/
│   └── Feature/
│       └── EsquemaDiagramaTest.php # Evita derivas entre BD y diagrama
├── Dockerfile                      # Multi-stage (Node + FrankenPHP)
├── docker-compose.yml              # Desarrollo
├── docker-compose.prod.yml         # Producción endurecida
└── docker-entrypoint.sh            # Arranque en desarrollo
```

## Correr Pest en local sin el contenedor app

```bash
# 1. Registro de pruebas (Postgres con el esquema real + fixture). Desde un worktree funciona igual.
./bin/registry-test-up            # HEFESTO_REGISTRO_DIR=/ruta/a/hefesto-registro si no es hermano del checkout principal
# 2. Camino normal: todo dentro de la red compose (resuelve registry-test, db y redis)
make up && make test
# 3. Sin el contenedor app, desde el host: resolver registry-test:5432 y qpdf
echo "registry-test localhost" > /tmp/hostaliases
socat TCP6-LISTEN:5432,ipv6only=0,fork,reuseaddr TCP:127.0.0.1:8233 &
sudo apt-get install -y qpdf
HOSTALIASES=/tmp/hostaliases DB_HOST=127.0.0.1 DB_PORT=8232 REDIS_HOST=<IP de hefesto-portal-app-redis> ./vendor/bin/pest
```

Sin estos preparativos fallaban 84 tests por problemas del entorno, no por la aplicación
(medido el 2026-10-29, PR #13; sin verificar hoy): 75 de `registry-test`, 8 por la ausencia
de `qpdf` y 1 porque `redis` no resuelve.
El camino normal con `make up && make test` mantiene todos esos servicios dentro de la red compose.
