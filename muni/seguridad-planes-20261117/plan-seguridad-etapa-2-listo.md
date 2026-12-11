# Plan: Seguridad ofrece passkey, autenticador y códigos de recuperación (etapa 2)

> **Nota para quien sella:** `171bd473` es un marcador. Antes de `sellar`, sustituirlo en
> TODO el archivo por el SHA completo (40 caracteres) de la punta de la rama
> `feature/claude-mfa-tres-metodos-20261116` cuando la etapa 1b (`mfa-etapa-1b`) quede aprobada:
> `sed -i "s/171bd473/$(git -C /tmp/ai-worktrees/seguridad-mfa-tres-metodos rev-parse HEAD)/g" <este plan>`
> y comprobar que `grep -c '171bd473' <este plan>` da 0. Las referencias archivo:línea de
> este plan se comprobaron contra `171bd473` (1b con sus cinco tareas commiteadas, sin la
> verificación final); si la 1b cambia algo más en una ronda de revisión, revisar las que apuntan a
> `config/muni-mfa.php`, `.github/workflows/imagen.yml`, `.env.example` y `CHANGELOG.md`.

## Diagnóstico

Tras la etapa 1 y la etapa 1b (base de esta etapa: el commit `171bd473`, punta de la 1b
en la rama `feature/claude-mfa-tres-metodos-20261116`; en los comandos va escrito entero porque
NO existe ninguna ref con nombre para esa punta), `seguridad-graneros` usa el segundo factor de
`muni-graneros/laravel-muni-mfa` v1.25.2 (`composer.json:30` exige `^1.25.2`), pero solo con el
código por correo. La 1b dejó además los topes del código como literales en `config/muni-mfa.php`
(30 al día, 5 fallos por código) y el rescate en 5 minutos; esta etapa no toca ese archivo. La
1.25.2 solo cambió `src/Http/Middleware/CerrarSesionesRevocadas.php` (el corte de sesiones ya no
se aplica a una petición que solo trae token personal): las interfaces, rutas, stubs de migración
y vistas que este plan usa son las mismas que en la versión anterior. El paquete ya trae
los otros métodos; lo que falta es lo que el paquete NO hace solo (README del paquete, «Adoptar
passkey, autenticador y códigos de recuperación», `vendor/muni-graneros/laravel-muni-mfa/README.md:186-214`):

1. **El modelo no implementa las interfaces.** `app/Models/User.php:18` es
   `class User extends Authenticatable implements FilamentUser`, con
   `use HasApiTokens, HasFactory, HasRoles, Notifiable;` (`:21`). `$hidden` (`:154-158`) no tiene
   `app_authentication_secret` y `casts()` (`:160-179`) no lo castea. Mientras el `User` no
   implemente `HasAppAuthentication` y `HasPasskeys`, el paquete no ofrece nada:
   `Muni\Mfa\Support\OfertaDeRespaldo::corresponde()` devuelve `false`
   (`vendor/muni-graneros/laravel-muni-mfa/src/Support/OfertaDeRespaldo.php:54`) y
   `Totp::registrado()` / `Recuperacion::registrado()` también.
2. **Faltan cuatro migraciones.** `database/migrations/` termina en
   `2026_11_14_090000_agregar_attribute_changes_a_activity_log.php`; de las del paquete solo están
   las dos del corte de sesiones (`2026_10_08_120000_agregar_sesiones_validas_desde_a_users.php` y
   `2026_10_16_120000_sesiones_validas_desde_en_microsegundos.php`). El paquete las trae como stubs
   en `vendor/muni-graneros/laravel-muni-mfa/database/migrations/` y las publicaría con estos
   nombres (`src/MuniMfaServiceProvider.php:267-271` y `:277`):
   `2026_11_04_000001_agregar_totp_a_users`, `2026_11_04_000002_crear_passkeys`,
   `2026_11_04_000003_crear_codigos_mfa_recuperacion`, `2026_11_12_000001_agregar_respaldo_ofrecido_a_users`.
   NO se usa `vendor:publish --tag=muni-mfa-migrations`: traería además copias de las tres
   migraciones viejas con otro prefijo de fecha (`src/MuniMfaServiceProvider.php:281`). El paquete
   no trae SQL de texto para estas cuatro (solo para las viejas, `database/sql/`); este repo guarda
   el SQL revisable de cada migración en `docs/migraciones/` (43 archivos; patrón en
   `docs/migraciones/2026-10-08-sesiones-validas-desde.sql.txt`), así que se escribe acá.
3. **Nadie llega a la página.** `route('mfa.metodos')` (`GET /mfa/metodos`) y `route('mfa.respaldo')`
   (`GET /mfa/respaldo`) ya existen desde la etapa 1 (`vendor/muni-graneros/laravel-muni-mfa/routes/web.php:41-50`,
   con el middleware de `config/muni-mfa.php:236-241`, clave `'middleware'` más `mfa.verificado`), pero
   `app/Providers/Filament/AdminPanelProvider.php` no tiene `->userMenuItems()`, y
   `->spaUrlExceptions(['*/consola*', '*/reporte-operacion/exportar*'])` (`:194`) no la excluye de
   `wire:navigate` (el panel va en `->spa()`, `:189`). La consola React tiene su propia barra con
   la sesión (`resources/js/consola/components/ui/Marco.tsx:217-258`: «Panel de administración»,
   tema, nombre y «Salir») y tampoco la enlaza; sus rutas salen de la lista blanca de
   `config/ziggy.php`, que no incluye `mfa.metodos`.
4. **Candado del esquema.** `tests/Feature/EsquemaDiagramaTest.php:12` enumera las columnas EXACTAS
   de `users` (`toEqualCanonicalizing`, `:76`): con dos columnas nuevas falla hasta actualizarlo.

Hechos verificados que el constructor debe respetar:

- **La pantalla de respaldo desvía el destino final.** Al acertar el código,
  `VerificarMfa::redirectAfterVerification()` (`vendor/.../src/Livewire/VerificarMfa.php:644-648`)
  manda UNA vez a `mfa.respaldo` a la cuenta con `users.mfa_respaldo_ofrecido_en` nulo y sin
  passkey ni autenticador; guarda el destino real en la sesión (`OfertaDeRespaldo::DESTINO`) y
  sella la columna. La migración sella a todas las cuentas que ya existen; las que se creen después
  nacen con nulo.
- **Cuentas de prueba y de demostración.** `database/factories/UserFactory.php:25-37` no conoce la
  columna: toda cuenta de factory sería «nueva» y los tests que afirman el destino tras verificar
  (`tests/Feature/Consola/AterrizajePorRolTest.php:88,105,119,223,232`,
  `tests/Feature/Consola/RegresoALaSalaTrasIngresarTest.php:52,63`,
  `tests/Feature/MfaDelPaqueteTest.php:147,160`, `tests/Feature/GateMfaLivewireTest.php:129`)
  recibirían `/mfa/respaldo`. Lo mismo las cuentas `@seguridad.test` que siembran
  `database/seeders/RolesSeeder.php:319-326` y `database/seeders/DemoContextoSeeder.php:243-252`
  en una base recién migrada: `e2e/tests/auth.setup.ts:48` espera llegar a `/admin`, `/dashboard`
  o `/consola` y se quedaría en `/mfa/respaldo`. **Decisión:** la factory y los dos seeders sellan
  la columna (una cuenta de factory o de demo es «una cuenta que ya existía»); la cuenta nueva de
  verdad se prueba con el estado `cuentaNueva()` de la factory. Las cuentas que crea una persona
  (`UserResource`, `app/Console/Commands/ProvisionEnvironment.php:89`) NO se sellan: son las que
  deben ver la oferta. `app/Console/Commands/CuentasDemo.php` solo lista y deshabilita: no se toca.
- **Patrulleros.** No entran al panel (`User::homePath()` devuelve `/`, `app/Models/User.php:122-124`;
  `DestinoTrasIngresar::para()` ignora cualquier enlace guardado, `app/Support/DestinoTrasIngresar.php:70-72`)
  y operan con token Sanctum, exento del segundo factor (`config/muni-mfa.php:220`, `'eximir_tokens_personales' => true`). Si un
  patrullero pasa el segundo factor en la web (solo ocurre si abre `/dashboard` o `/verificar-mfa`
  a mano), el paquete le ofrece el respaldo una vez; `/mfa/respaldo` no exige acceso al panel y
  «Ahora no, continuar» lo devuelve a `/`. **Decisión: no se hace nada especial**; se deja un test
  que fija ese comportamiento. `OfertaDeRespaldo` es `final` y no tiene punto de extensión por rol.
- **CSP.** Todas las rutas del paquete (`/verificar-mfa`, `/mfa/metodos`, `/mfa/respaldo` y las
  cuatro de passkey) usan el mismo grupo de `config/muni-mfa.php:236-241`, clave `'middleware'`, que incluye
  `AddCspHeaders::class.':'.PoliticaDelPanel::class`. `app/Support/Csp/PoliticaBase.php:58` ya
  permite `data:` en `img-src` (el QR del autenticador es una imagen `data:`), `:79` da
  `connect-src 'self'` (la ceremonia de passkey solo habla con el propio sistema) y
  `PoliticaDelPanel.php:48` da `'unsafe-eval'` (Alpine). **No hay que tocar la CSP.**
- **`webauthn.rp_id`** sale del host de `APP_URL` (`config/muni-mfa.php:45-48`) y el proveedor lo
  copia a `passkeys.relying_party.id` (`src/MuniMfaServiceProvider.php:98`). Con
  `APP_URL=https://seguridad.municipalidadgraneros.cl` vale `seguridad.municipalidadgraneros.cl` y
  el único origen aceptado es `https://seguridad.municipalidadgraneros.cl`. Una passkey queda atada
  a ese host: entrando por otro host (túnel a `127.0.0.1`, demo aislada, IP) el navegador rechaza
  la ceremonia; el autenticador, los códigos de recuperación y el correo siguen funcionando. No se
  agrega configuración: se documenta (Tarea 5).
- **Despliegue.** `.github/workflows/imagen.yml:735-760` (paso que imprime «Migraciones pendientes en la imagen nueva»): el despliegue corre
  `migrate:status --pending=3` sobre la imagen nueva; con migraciones pendientes y sin
  `APLICAR_MIGRACIONES=true` (`:311`, `env` del job de despliegue) se DETIENE y la base no se toca. Esta etapa trae cuatro
  migraciones: el despliegue que la lleve necesita esa variable encendida.
- **Orden y nombres de las migraciones.** Los cuatro nombres son los que publica el paquete y los
  mismos que tiene `dispositivos-graneros` en `origin/main` (contenido idéntico a los stubs). Quedan
  ANTES de `2026_11_14_090000_agregar_attribute_changes_a_activity_log.php` en el orden alfabético: no
  importa, Laravel aplica toda migración pendiente sea cual sea su fecha y ninguna depende de la
  otra. NO renombrarlas con una fecha posterior. Ningún archivo existente choca con esos nombres.
- **Producción hoy corre con `APP_URL=http://127.0.0.1:8050`** (`docs/DESPLIEGUE.md:105`, por túnel):
  ahí `rp_id` vale `127.0.0.1` y las passkeys no se pueden registrar (WebAuthn no acepta una IP); la
  página igual muestra el botón (la vista solo mira `instanceof HasPasskeys`). El desarrollo
  (`docker-compose.yml`, `APP_URL=http://localhost:8071`) sí las admite. No se oculta nada ni se
  agrega configuración: se documenta (Tarea 5).
- **El rescate no quita métodos.** `Muni\Mfa\Support\RescateDeCuenta` y `panel:codigo-de-rescate` no
  tocan `passkeys`, `app_authentication_secret` ni `mfa_recovery_codes`. Es del paquete: se documenta
  (Tarea 5), no se cambia.
- **Otras cuentas que crea el código.** `app/Support/Demo/DatosDeDemo.php:70` y
  `app/Console/Commands/PruebaDeCargaReverb.php:397` crean cuentas con contraseña al azar que nadie
  conoce: no inician sesión por la web, no se sellan y NO se tocan.
- `tests/Pest.php` trae `usuarioConRol()` (usa la factory) y `conSegundoFactorSuperado()`; los roles
  son `App\Support\Roles::{ADMINISTRADOR,OPERADOR,SUPERVISOR,JEFATURA,PATRULLERO}`. `phpunit.xml`
  fuerza `MFA_ENABLED=false`: por eso cada test de este plan enciende `muni-mfa.enabled` en su
  `beforeEach`. Sin sesión, `auth` manda a `/login` (`bootstrap/app.php:363`).
- `Filament\Actions\Action` ya está importado en `AdminPanelProvider.php:21`.
- Las funciones globales de los archivos de test de Pest comparten espacio de nombres: los nombres
  de las funciones auxiliares de este plan son únicos; no renombrarlas a `completarSegundoFactor`,
  `verificarPorCorreo` ni `cuentaConPanel`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es adoptar piezas que el paquete ya trae: dos interfaces con sus traits en el modelo, cuatro migraciones copiadas tal cual, un ítem de menú y un enlace. No hay lógica propia nueva que estructurar; la política por rol (Strategy vía `PoliticaDeMfa`) existe en el paquete y esta etapa no la sustituye.

## Tarea 1

Las cuatro migraciones, su SQL de texto y el candado del esquema.

**Archivos:**
`database/migrations/2026_11_04_000001_agregar_totp_a_users.php`,
`database/migrations/2026_11_04_000002_crear_passkeys.php`,
`database/migrations/2026_11_04_000003_crear_codigos_mfa_recuperacion.php`,
`database/migrations/2026_11_12_000001_agregar_respaldo_ofrecido_a_users.php`,
`docs/migraciones/2026-11-04-totp-en-users.sql.txt`,
`docs/migraciones/2026-11-04-passkeys.sql.txt`,
`docs/migraciones/2026-11-04-codigos-mfa-de-recuperacion.sql.txt`,
`docs/migraciones/2026-11-12-respaldo-ofrecido-en-users.sql.txt`,
`tests/Feature/EsquemaDiagramaTest.php`,
`tests/Feature/MfaEsquemaDeLosTresMetodosTest.php` (nuevo).

**Paso 1 (tests primero).** Crear `tests/Feature/MfaEsquemaDeLosTresMetodosTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Schema;

uses(RefreshDatabase::class);

/**
 * Las cuatro migraciones de laravel-muni-mfa para passkey, autenticador,
 * códigos de recuperación y la oferta de respaldo. Son copias EXACTAS de los
 * stubs del paquete, con el nombre con que el paquete las publicaría: así un
 * `vendor:publish` futuro no deja una segunda copia que intente crear la misma
 * tabla, y lo que se aplica en producción es lo que el paquete probó.
 */
dataset('migraciones del paquete', [
    'totp' => ['2026_11_04_000001_agregar_totp_a_users.php', 'agregar_totp_a_users.php.stub'],
    'passkeys' => ['2026_11_04_000002_crear_passkeys.php', 'crear_passkeys.php.stub'],
    'códigos de recuperación' => ['2026_11_04_000003_crear_codigos_mfa_recuperacion.php', 'crear_codigos_mfa_recuperacion.php.stub'],
    'respaldo ofrecido' => ['2026_11_12_000001_agregar_respaldo_ofrecido_a_users.php', 'agregar_respaldo_ofrecido_a_users.php.stub'],
]);

it('la migración es la del paquete, sin editar', function (string $archivo, string $stub) {
    $propia = database_path('migrations/'.$archivo);
    $delPaquete = base_path('vendor/muni-graneros/laravel-muni-mfa/database/migrations/'.$stub);

    expect(file_exists($propia))->toBeTrue("Falta database/migrations/{$archivo}")
        ->and(file_get_contents($propia))->toBe(file_get_contents($delPaquete));
})->with('migraciones del paquete');

it('trae las tablas y las columnas de los tres métodos', function () {
    expect(Schema::hasTable('passkeys'))->toBeTrue()
        ->and(Schema::hasTable('mfa_recovery_codes'))->toBeTrue()
        ->and(Schema::hasColumn('users', 'app_authentication_secret'))->toBeTrue()
        ->and(Schema::hasColumn('users', 'mfa_respaldo_ofrecido_en'))->toBeTrue();
});

it('las tablas nuevas tienen exactamente las columnas del paquete', function () {
    expect(Schema::getColumnListing('passkeys'))->toEqualCanonicalizing([
        'id', 'authenticatable_id', 'name', 'credential_id', 'data', 'last_used_at', 'created_at', 'updated_at',
    ])->and(Schema::getColumnListing('mfa_recovery_codes'))->toEqualCanonicalizing([
        'id', 'user_id', 'code_hash', 'used_at', 'created_at', 'updated_at',
    ]);
});

it('el secreto del autenticador cabe cifrado y las dos columnas nuevas de users admiten nulo', function () {
    $columnas = collect(Schema::getColumns('users'))->keyBy('name');

    expect($columnas['app_authentication_secret']['type_name'])->toBe('text')
        ->and($columnas['app_authentication_secret']['nullable'])->toBeTrue()
        ->and($columnas['mfa_respaldo_ofrecido_en']['nullable'])->toBeTrue();
});

it('el corte de sesiones sigue en microsegundos: las migraciones nuevas no lo tocan', function () {
    expect(Schema::getColumnType('users', 'sesiones_validas_desde'))->toBe('bigint');
});

it('cada migración nueva tiene su SQL de texto para revisar antes de producción', function (string $sql, string $migracion) {
    $ruta = base_path('docs/migraciones/'.$sql);

    expect(file_exists($ruta))->toBeTrue("Falta docs/migraciones/{$sql}");

    $contenido = (string) file_get_contents($ruta);

    expect($contenido)->toContain('-- Migración: '.$migracion)
        ->and($contenido)->toContain('Rollback')
        ->and($contenido)->toContain("INSERT INTO migrations (migration, batch) SELECT '{$migracion}'");
})->with([
    ['2026-11-04-totp-en-users.sql.txt', '2026_11_04_000001_agregar_totp_a_users'],
    ['2026-11-04-passkeys.sql.txt', '2026_11_04_000002_crear_passkeys'],
    ['2026-11-04-codigos-mfa-de-recuperacion.sql.txt', '2026_11_04_000003_crear_codigos_mfa_recuperacion'],
    ['2026-11-12-respaldo-ofrecido-en-users.sql.txt', '2026_11_12_000001_agregar_respaldo_ofrecido_a_users'],
]);
```

**Paso 2.** En `tests/Feature/EsquemaDiagramaTest.php`:

- Línea 12, la lista de `users` queda EXACTAMENTE así (se agregan las dos últimas):

```php
    'users' => ['id', 'name', 'email', 'email_verified_at', 'password', 'two_factor_code', 'two_factor_expires_at', 'direccion', 'latitud', 'longitud', 'remember_token', 'sesiones_validas_desde', 'app_authentication_secret', 'mfa_respaldo_ofrecido_en'],
```

- En `LLAVES_FORANEAS`, después de `'incidentes.persona_id' => 'personas',` agregar:

```php
    // Segundo factor (laravel-muni-mfa): las passkeys y los códigos de
    // recuperación se van con la cuenta (`cascadeOnDelete`).
    'passkeys.authenticatable_id' => 'users',
    'mfa_recovery_codes.user_id' => 'users',
```

- En `CLAVES_UNICAS`, después de `['personas', 'nro_documento'],` agregar:

```php
    // Dos filas con la misma credencial dejarían al azar de qué cuenta es la passkey.
    ['passkeys', 'credential_id'],
```

**Paso 3 (rojo).** Correr la verificación en rojo (abajo). Deben fallar los dos archivos.

**Paso 4.** Crear las cuatro migraciones COPIANDO los stubs, sin editarlos (ni `declare(strict_types=1)`, ni comentarios):

```bash
P=vendor/muni-graneros/laravel-muni-mfa/database/migrations
cp "$P/agregar_totp_a_users.php.stub" database/migrations/2026_11_04_000001_agregar_totp_a_users.php
cp "$P/crear_passkeys.php.stub" database/migrations/2026_11_04_000002_crear_passkeys.php
cp "$P/crear_codigos_mfa_recuperacion.php.stub" database/migrations/2026_11_04_000003_crear_codigos_mfa_recuperacion.php
cp "$P/agregar_respaldo_ofrecido_a_users.php.stub" database/migrations/2026_11_12_000001_agregar_respaldo_ofrecido_a_users.php
```

Contenido que deben tener (para comprobar a ojo; manda el stub):

`2026_11_04_000001_agregar_totp_a_users.php`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::table('users', function (Blueprint $table): void {
            $table->text('app_authentication_secret')->nullable();
        });
    }

    public function down(): void
    {
        Schema::table('users', function (Blueprint $table): void {
            $table->dropColumn('app_authentication_secret');
        });
    }
};
```

`2026_11_04_000002_crear_passkeys.php`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('passkeys', function (Blueprint $table): void {
            $table->id();
            $table->foreignId('authenticatable_id')->constrained('users')->cascadeOnDelete();
            $table->text('name');
            // Único: dos filas con la misma credencial dejarían al azar a qué
            // cuenta pertenece la passkey que se presenta.
            $table->string('credential_id', 255)->unique();
            $table->json('data');
            $table->timestamp('last_used_at')->nullable();
            $table->timestamps();
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('passkeys');
    }
};
```

`2026_11_04_000003_crear_codigos_mfa_recuperacion.php`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('mfa_recovery_codes', function (Blueprint $table): void {
            $table->id();
            $table->foreignId('user_id')->constrained('users')->cascadeOnDelete();
            $table->string('code_hash', 255);
            $table->timestamp('used_at')->nullable();
            $table->timestamps();
            $table->index(['user_id', 'used_at']);
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('mfa_recovery_codes');
    }
};
```

`2026_11_12_000001_agregar_respaldo_ofrecido_a_users.php`

```php
<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

/**
 * Cuándo se le ofreció a la cuenta agregar un método de respaldo (passkey o
 * aplicación autenticadora) al entrar. Nulo = todavía no se le ofreció.
 *
 * Las cuentas que ya existen quedan marcadas con la fecha de la migración: la
 * pantalla es solo para las cuentas que se creen después. Si la columna ya
 * está, no se toca nada (correrla de nuevo no marca a las cuentas nuevas).
 */
return new class extends Migration
{
    public function up(): void
    {
        if (Schema::hasColumn('users', 'mfa_respaldo_ofrecido_en')) {
            return;
        }

        Schema::table('users', function (Blueprint $table): void {
            $table->timestamp('mfa_respaldo_ofrecido_en')->nullable();
        });

        DB::table('users')->update(['mfa_respaldo_ofrecido_en' => now()]);
    }

    public function down(): void
    {
        if (! Schema::hasColumn('users', 'mfa_respaldo_ofrecido_en')) {
            return;
        }

        Schema::table('users', function (Blueprint $table): void {
            $table->dropColumn('mfa_respaldo_ofrecido_en');
        });
    }
};
```

**Paso 5.** Crear los cuatro SQL de texto, con este contenido literal.

`docs/migraciones/2026-11-04-totp-en-users.sql.txt`

```sql
-- Migración: 2026_11_04_000001_agregar_totp_a_users
-- Propósito: segundo factor con aplicación autenticadora (laravel-muni-mfa 1.25). Guarda el secreto
-- TOTP de cada cuenta en `users.app_authentication_secret`, SIEMPRE cifrado con la APP_KEY (cast
-- `encrypted` del modelo): por eso es TEXT y no un varchar corto.
--
-- Sin relleno: la columna es nullable y null significa «sin aplicación autenticadora». No toca datos.
-- Conteo de control (debe dar 0 tras aplicar):
--   SELECT COUNT(*) FROM users WHERE app_authentication_secret IS NOT NULL;
--
-- RIESGO: ALTER sobre `users`, tabla pequeña. Orden: en el MISMO despliegue que el código que hace
-- que `User` implemente `HasAppAuthentication`, o antes; nunca después (sin la columna, registrar un
-- autenticador falla al guardar el secreto). Con el código viejo la columna extra es inofensiva.
-- Rotar la APP_KEY deja ilegibles los secretos guardados: cada persona tendría que volver a
-- registrar su aplicación (el código por correo sigue funcionando).
--
-- Rollback:
--   alter table `users` drop column `app_authentication_secret`;
-- Escrito siguiendo la gramática de MariaDB de Laravel 13 (`text()->nullable()`), SIN ejecutarlo
-- contra una base. Revisar antes de aplicar en producción; no se aplica solo.

alter table `users` add `app_authentication_secret` text null;

-- Registro en `migrations`: correr este INSERT SOLO si el SQL de arriba se aplicó a mano.
-- Si el despliegue va a migrar (APLICAR_MIGRACIONES=true), NO correr ni este archivo ni este
-- INSERT: `migrate` aplica el cambio y registra la migración solo. Aplicar a mano sin
-- registrar deja la migración pendiente y el deploy la repite y falla («Duplicate column»).
INSERT INTO migrations (migration, batch) SELECT '2026_11_04_000001_agregar_totp_a_users', COALESCE(MAX(batch), 0) + 1 FROM migrations;
```

`docs/migraciones/2026-11-04-passkeys.sql.txt`

```sql
-- Migración: 2026_11_04_000002_crear_passkeys
-- Propósito: segundo factor con passkey (laravel-muni-mfa 1.25, sobre spatie/laravel-passkeys).
-- Una fila por passkey registrada: la llave PÚBLICA y el contador (`data`), nunca biometría ni
-- llave privada. `credential_id` es único: dos filas iguales dejarían al azar de qué cuenta es la
-- passkey que se presenta. Se borra con la cuenta (ON DELETE CASCADE).
--
-- Aditiva: tabla nueva, no toca tablas existentes ni datos.
-- Conteo de control (debe dar 0 tras aplicar):
--   SELECT COUNT(*) FROM passkeys;
--
-- RIESGO: bajo. Sin la tabla, el método passkey simplemente no se ofrece (no da error).
-- Orden: en el mismo despliegue que el código, o antes.
--
-- Rollback:
--   drop table if exists `passkeys`;
-- Escrito siguiendo la gramática de MariaDB de Laravel 13, SIN ejecutarlo contra una base.
-- Revisar antes de aplicar en producción; no se aplica solo.

create table `passkeys` (`id` bigint unsigned not null auto_increment primary key, `authenticatable_id` bigint unsigned not null, `name` text not null, `credential_id` varchar(255) not null, `data` json not null, `last_used_at` timestamp null, `created_at` timestamp null, `updated_at` timestamp null) default character set utf8mb4 collate 'utf8mb4_unicode_ci';
alter table `passkeys` add constraint `passkeys_authenticatable_id_foreign` foreign key (`authenticatable_id`) references `users` (`id`) on delete cascade;
alter table `passkeys` add unique `passkeys_credential_id_unique`(`credential_id`);

-- Registro en `migrations`: correr este INSERT SOLO si el SQL de arriba se aplicó a mano.
-- Si el despliegue va a migrar (APLICAR_MIGRACIONES=true), NO correr ni este archivo ni este
-- INSERT: `migrate` aplica el cambio y registra la migración solo. Aplicar a mano sin
-- registrar deja la migración pendiente y el deploy la repite y falla («Table already exists»).
INSERT INTO migrations (migration, batch) SELECT '2026_11_04_000002_crear_passkeys', COALESCE(MAX(batch), 0) + 1 FROM migrations;
```

`docs/migraciones/2026-11-04-codigos-mfa-de-recuperacion.sql.txt`

```sql
-- Migración: 2026_11_04_000003_crear_codigos_mfa_recuperacion
-- Propósito: códigos de recuperación del segundo factor (laravel-muni-mfa 1.25). Ocho por cuenta,
-- generados al registrar el primer método fuerte (passkey o autenticador). Se guarda solo el hash
-- (`code_hash`, bcrypt); el código en claro se muestra una vez y no queda en ninguna parte.
-- `used_at` marca el que ya se gastó. Se borran con la cuenta (ON DELETE CASCADE).
--
-- Aditiva: tabla nueva, no toca tablas existentes ni datos.
-- Conteo de control (debe dar 0 tras aplicar):
--   SELECT COUNT(*) FROM mfa_recovery_codes;
--
-- RIESGO: bajo. Sin la tabla, el método «código de recuperación» simplemente no se ofrece.
-- Orden: en el mismo despliegue que el código, o antes.
--
-- Rollback:
--   drop table if exists `mfa_recovery_codes`;
-- Escrito siguiendo la gramática de MariaDB de Laravel 13, SIN ejecutarlo contra una base.
-- Revisar antes de aplicar en producción; no se aplica solo.

create table `mfa_recovery_codes` (`id` bigint unsigned not null auto_increment primary key, `user_id` bigint unsigned not null, `code_hash` varchar(255) not null, `used_at` timestamp null, `created_at` timestamp null, `updated_at` timestamp null) default character set utf8mb4 collate 'utf8mb4_unicode_ci';
alter table `mfa_recovery_codes` add constraint `mfa_recovery_codes_user_id_foreign` foreign key (`user_id`) references `users` (`id`) on delete cascade;
alter table `mfa_recovery_codes` add index `mfa_recovery_codes_user_id_used_at_index`(`user_id`, `used_at`);

-- Registro en `migrations`: correr este INSERT SOLO si el SQL de arriba se aplicó a mano.
-- Si el despliegue va a migrar (APLICAR_MIGRACIONES=true), NO correr ni este archivo ni este
-- INSERT: `migrate` aplica el cambio y registra la migración solo. Aplicar a mano sin
-- registrar deja la migración pendiente y el deploy la repite y falla («Table already exists»).
INSERT INTO migrations (migration, batch) SELECT '2026_11_04_000003_crear_codigos_mfa_recuperacion', COALESCE(MAX(batch), 0) + 1 FROM migrations;
```

`docs/migraciones/2026-11-12-respaldo-ofrecido-en-users.sql.txt`

```sql
-- Migración: 2026_11_12_000001_agregar_respaldo_ofrecido_a_users
-- Propósito: pantalla «Agrega un método de respaldo» (laravel-muni-mfa 1.25).
-- `users.mfa_respaldo_ofrecido_en` guarda cuándo se le ofreció a la cuenta agregar una passkey o una
-- aplicación autenticadora. Nulo = todavía no se le ofreció: la verá UNA vez, justo después de pasar
-- el segundo factor.
--
-- NO es solo aditiva: trae un UPDATE que marca a TODAS las cuentas que ya existen, para que solo las
-- que se creen después vean la pantalla. Si la columna ya existe, la migración no hace nada.
-- Conteo de control (debe dar 0 tras aplicar):
--   SELECT COUNT(*) FROM users WHERE mfa_respaldo_ofrecido_en IS NULL;
--
-- RIESGO: ALTER y UPDATE sobre `users`, tabla pequeña. Orden: en el mismo despliegue que el código,
-- o antes. Si se aplicara DESPUÉS de crear cuentas con el código nuevo, esas cuentas también quedan
-- marcadas y no verán la pantalla (la página sigue en el menú, «Métodos de verificación»).
-- La migración escribe la hora de la aplicación (`now()` de PHP, zona de la app); el SQL de abajo
-- usa la hora del servidor de base de datos: la diferencia no importa, el valor solo se compara con
-- nulo.
--
-- Rollback:
--   alter table `users` drop column `mfa_respaldo_ofrecido_en`;
-- Escrito siguiendo la gramática de MariaDB de Laravel 13 (`timestamp()->nullable()`), SIN
-- ejecutarlo contra una base. Revisar antes de aplicar en producción; no se aplica solo.

alter table `users` add `mfa_respaldo_ofrecido_en` timestamp null;
update `users` set `mfa_respaldo_ofrecido_en` = CURRENT_TIMESTAMP;

-- Registro en `migrations`: correr este INSERT SOLO si el SQL de arriba se aplicó a mano.
-- Si el despliegue va a migrar (APLICAR_MIGRACIONES=true), NO correr ni este archivo ni este
-- INSERT: `migrate` aplica el cambio y registra la migración solo. Aplicar a mano sin
-- registrar deja la migración pendiente; al repetirla el deploy no falla (la migración ve la
-- columna y no hace nada), pero queda sin registrar hasta entonces.
INSERT INTO migrations (migration, batch) SELECT '2026_11_12_000001_agregar_respaldo_ofrecido_a_users', COALESCE(MAX(batch), 0) + 1 FROM migrations;
```

**Paso 6.** Commit:
`git commit --only -- database/migrations/2026_11_04_000001_agregar_totp_a_users.php database/migrations/2026_11_04_000002_crear_passkeys.php database/migrations/2026_11_04_000003_crear_codigos_mfa_recuperacion.php database/migrations/2026_11_12_000001_agregar_respaldo_ofrecido_a_users.php docs/migraciones/2026-11-04-totp-en-users.sql.txt docs/migraciones/2026-11-04-passkeys.sql.txt docs/migraciones/2026-11-04-codigos-mfa-de-recuperacion.sql.txt docs/migraciones/2026-11-12-respaldo-ofrecido-en-users.sql.txt tests/Feature/EsquemaDiagramaTest.php tests/Feature/MfaEsquemaDeLosTresMetodosTest.php`
(los archivos nuevos necesitan `git add` de esas mismas rutas antes). Mensaje:
`feat(mfa): agrega las migraciones de passkey, autenticador y códigos de recuperación`.

**Verificación:**

```bash
# Antes del paso 4 (debe fallar):
bash "$S/verificar.sh" mfa-etapa-2 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MfaEsquemaDeLosTresMetodosTest.php tests/Feature/EsquemaDiagramaTest.php'
# Después del paso 5:
bash "$S/verificar.sh" mfa-etapa-2 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MfaEsquemaDeLosTresMetodosTest.php tests/Feature/EsquemaDiagramaTest.php tests/Unit/MigracionesNoTocanRedisTest.php tests/Feature/AislamientoDominioTest.php'
bash "$S/verificar.sh" mfa-etapa-2 1 'test "$(ls database/migrations | grep -c -E "^2026_11_(04_00000[123]|12_000001)_")" = 4 && test "$(ls database/migrations | grep -c -i -E "passkey|totp|codigos_mfa|respaldo_ofrecido")" = 4'
bash "$S/verificar.sh" mfa-etapa-2 1 './vendor/bin/pint --test database/migrations tests/Feature/MfaEsquemaDeLosTresMetodosTest.php tests/Feature/EsquemaDiagramaTest.php'
```

El segundo patrón es `passkey|totp|codigos_mfa|respaldo_ofrecido` a propósito: ya existe
`2026_07_30_211000_agregar_respaldo_de_odometro_a_turno_vehiculos.php`, y un `respaldo` a secas la
contaría (daría 5). El comando detecta copias duplicadas con otro prefijo de fecha.

Si `pint --test` pide cambiar una de las cuatro migraciones, NO se edita la migración (dejaría de
ser igual al stub): escribir `bloqueo.md` con la salida.

## Tarea 2

El modelo `User` adopta los tres métodos; la factory y las cuentas sembradas nacen «ya ofrecidas».

**Archivos:** `app/Models/User.php`, `database/factories/UserFactory.php`,
`database/seeders/RolesSeeder.php`, `database/seeders/DemoContextoSeeder.php`,
`tests/Feature/MfaTresMetodosAdopcionTest.php` (nuevo),
`tests/Feature/MfaRespaldoCuentaNuevaTest.php` (nuevo),
`tests/Feature/CuentasSembradasSinOfertaDeRespaldoTest.php` (nuevo).

**Paso 1 (tests primero).** Crear `tests/Feature/MfaTresMetodosAdopcionTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Filament\Auth\MultiFactor\App\Contracts\HasAppAuthentication;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;
use Livewire\Livewire;
use Muni\Mfa\Livewire\MetodosDeVerificacion;
use Muni\Mfa\Support\CodigosDeRecuperacion;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Muni\Mfa\Support\SelectorDeMetodos;
use Spatie\LaravelPasskeys\Models\Concerns\HasPasskeys;

uses(RefreshDatabase::class);

/*
 * Seguridad ofrece los tres métodos de laravel-muni-mfa: passkey, aplicación
 * autenticadora y código por correo, más los códigos de recuperación. Lo que
 * tiene que cumplir el `User` para que el paquete los ofrezca, y lo que no se
 * puede perder al hacerlo: el secreto del autenticador nunca en claro ni a la
 * vista, y el corte de sesiones del rescate intacto.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    config()->set('muni-mfa.enabled', true);
});

/**
 * Los identificadores de los métodos que la pantalla del código le ofrece a la cuenta.
 *
 * @return list<string>
 */
function metodosOfrecidosA(User $usuario): array
{
    return array_values(array_map(
        fn ($metodo): string => $metodo->id(),
        app(SelectorDeMetodos::class)->disponibles($usuario),
    ));
}

/** Deja la sesión de la prueba con el segundo factor ya pasado por ESA cuenta. */
function conLaCuentaVerificada(User $usuario): void
{
    test()->actingAs($usuario);
    session()->put(MarcaDeVerificacion::CLAVE, (string) $usuario->getKey());
}

it('el User implementa las interfaces que el paquete exige para passkey y autenticador', function () {
    expect(new User)->toBeInstanceOf(HasAppAuthentication::class)
        ->toBeInstanceOf(HasPasskeys::class);
});

it('el secreto del autenticador va cifrado, oculto y no es asignable en masa', function () {
    // Aleatorio en cada corrida: la fuente de tests no guarda una semilla TOTP reutilizable.
    $secreto = base64_encode(random_bytes(20));
    $usuario = usuarioConRol(Roles::OPERADOR);

    $usuario->forceFill(['app_authentication_secret' => $secreto])->save();

    $crudo = DB::table('users')->where('id', $usuario->id)->value('app_authentication_secret');

    expect($crudo)->toBeString()
        ->and($crudo)->not->toBe($secreto)
        ->and($crudo)->not->toContain($secreto)
        ->and($usuario->fresh()->getAppAuthenticationSecret())->toBe($secreto)
        ->and((new User)->getCasts()['app_authentication_secret'] ?? null)->toBe('encrypted')
        ->and((new User)->getHidden())->toContain('app_authentication_secret', 'two_factor_code', 'password', 'remember_token')
        ->and($usuario->fresh()->toArray())->not->toHaveKey('app_authentication_secret')
        ->and((string) json_encode($usuario->fresh()))->not->toContain('app_authentication_secret')
        ->and((new User)->getFillable())->not->toContain('app_authentication_secret')
        ->and((new User)->getFillable())->not->toContain('mfa_respaldo_ofrecido_en');
});

it('el corte de sesiones sigue en microsegundos: entero, nunca datetime', function () {
    expect((new User)->getCasts()['sesiones_validas_desde'] ?? null)->toBe('integer');
});

it('una cuenta sin métodos fuertes sigue entrando solo con el correo', function () {
    expect(metodosOfrecidosA(usuarioConRol(Roles::OPERADOR)))->toBe(['email']);
});

it('una cuenta con autenticador ve la aplicación y el correo', function () {
    $usuario = usuarioConRol(Roles::SUPERVISOR);
    $usuario->forceFill(['app_authentication_secret' => base64_encode(random_bytes(20))])->save();

    expect(metodosOfrecidosA($usuario->fresh()))->toContain('totp')->toContain('email');
});

it('los códigos de recuperación se guardan solo como hash y habilitan el método de último recurso', function () {
    $usuario = usuarioConRol(Roles::JEFATURA);
    $usuario->forceFill(['app_authentication_secret' => base64_encode(random_bytes(20))])->save();

    $codigos = app(CodigosDeRecuperacion::class)->generar($usuario);
    $guardados = DB::table('mfa_recovery_codes')->where('user_id', $usuario->id)->orderBy('id')->pluck('code_hash')->all();

    expect($codigos)->toHaveCount(8)
        ->and($guardados)->toHaveCount(8)
        ->and(array_intersect($codigos, $guardados))->toBe([])
        ->and(Hash::check($codigos[0], $guardados[0]))->toBeTrue();

    $ofrecidos = metodosOfrecidosA($usuario->fresh());

    // El de último recurso va al final: es la salida de emergencia, no la primera opción.
    expect($ofrecidos)->toContain('recuperacion')
        ->and($ofrecidos[array_key_last($ofrecidos)])->toBe('recuperacion');
});

it('las passkeys y los códigos de recuperación se van con la cuenta', function () {
    $usuario = usuarioConRol(Roles::OPERADOR);
    app(CodigosDeRecuperacion::class)->generar($usuario, 2);
    DB::table('passkeys')->insert([
        'authenticatable_id' => $usuario->id,
        'name' => 'Llave de prueba',
        'credential_id' => 'credencial-de-prueba',
        'data' => '{}',
        'created_at' => now(),
        'updated_at' => now(),
    ]);

    expect($usuario->passkeys()->count())->toBe(1);

    $usuario->delete();

    expect(DB::table('passkeys')->where('authenticatable_id', $usuario->id)->count())->toBe(0)
        ->and(DB::table('mfa_recovery_codes')->where('user_id', $usuario->id)->count())->toBe(0);
});

it('con la política por omisión se puede quitar el autenticador: queda el correo', function () {
    $usuario = usuarioConRol(Roles::ADMINISTRADOR);
    $usuario->forceFill(['app_authentication_secret' => base64_encode(random_bytes(20))])->save();
    conLaCuentaVerificada($usuario);

    Livewire::test(MetodosDeVerificacion::class)->call('quitarTotp')->assertHasNoErrors();

    expect($usuario->fresh()->getAppAuthenticationSecret())->toBeNull()
        ->and(metodosOfrecidosA($usuario->fresh()))->toBe(['email']);
});

it('si la política exige autenticador, no se puede quitar el único que hay', function () {
    config()->set('muni-mfa.metodo_minimo', 'totp');
    $usuario = usuarioConRol(Roles::ADMINISTRADOR);
    $usuario->forceFill(['app_authentication_secret' => base64_encode(random_bytes(20))])->save();
    conLaCuentaVerificada($usuario);

    Livewire::test(MetodosDeVerificacion::class)->call('quitarTotp')->assertHasErrors('totp');

    expect($usuario->fresh()->getAppAuthenticationSecret())->not->toBeNull();
});

it('la página de métodos no deja operar sin el segundo factor, aunque se la monte directo', function () {
    $usuario = usuarioConRol(Roles::ADMINISTRADOR);
    $this->actingAs($usuario);

    // Sin la marca de sesión: `MetodosDeVerificacion::boot()` corta en cada petición.
    Livewire::test(MetodosDeVerificacion::class)->assertForbidden();
});
```

(El archivo NO importa `MetodoMfa`: la interfaz vive en `Muni\Mfa\Contratos\MetodoMfa` y el test no
la necesita; un `use` sin usar haría fallar `pint --test`.)

Crear `tests/Feature/MfaRespaldoCuentaNuevaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Notification;
use Livewire\Features\SupportTesting\Testable;
use Livewire\Livewire;
use Muni\Mfa\Livewire\MetodosDeVerificacion;
use Muni\Mfa\Livewire\VerificarMfa;
use Muni\Mfa\Support\CodigoPendiente;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Muni\Mfa\Support\OfertaDeRespaldo;

uses(RefreshDatabase::class);

/*
 * laravel-muni-mfa 1.25: la cuenta NUEVA que solo tiene el correo pasa una
 * vez, justo después de verificar, por «Agrega un método de respaldo»
 * (`/mfa/respaldo`, opcional). «Nueva» es la que tiene
 * `users.mfa_respaldo_ofrecido_en` en nulo.
 *
 * En Seguridad:
 * - la factory y las cuentas sembradas nacen selladas (son «cuentas que ya
 *   existían»); la cuenta nueva de verdad es `User::factory()->cuentaNueva()`
 *   o la que crea una persona desde Usuarios;
 * - el destino final (la sala, el panel o el enlace con que se llegó) NO se
 *   pierde por el desvío: queda en la sesión y «continuar» lleva ahí;
 * - el patrullero, que no entra al panel, tampoco queda atrapado.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    config()->set('muni-mfa.enabled', true);
    config()->set('muni-mfa.show_code', false);
    config()->set('muni-mfa.ofrecer_respaldo', true);
    Notification::fake();
    OfertaDeRespaldo::olvidarEsquema();
});

function cuentaNuevaConRol(string $rol): User
{
    $usuario = User::factory()->cuentaNueva()->create();
    $usuario->assignRole($rol);

    return $usuario;
}

/**
 * Pasa el segundo factor con el código por correo en la pantalla del paquete.
 * El código lo genera el paquete (en la base solo queda su huella).
 */
function pasarElSegundoFactorPorCorreo(User $usuario): Testable
{
    $usuario = $usuario->fresh();
    test()->actingAs($usuario);
    session()->forget(MarcaDeVerificacion::CLAVE);

    $codigo = CodigoPendiente::generar($usuario);

    return Livewire::actingAs($usuario)->test(VerificarMfa::class)
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors();
}

it('la factory crea cuentas a las que ya se les ofreció, y cuentaNueva() las deja sin ofrecer', function () {
    expect(User::factory()->create()->fresh()->getAttribute('mfa_respaldo_ofrecido_en'))->not->toBeNull()
        ->and(User::factory()->cuentaNueva()->create()->fresh()->getAttribute('mfa_respaldo_ofrecido_en'))->toBeNull();
});

it('una cuenta creada fuera de la factory nace sin ofrecer: es la que verá la pantalla', function () {
    // Contraseña al azar: la fuente de tests no guarda credenciales.
    $usuario = User::create(['name' => 'Recién Creada', 'email' => 'recien@ejemplo.cl', 'password' => bin2hex(random_bytes(16))]);

    expect($usuario->fresh()->getAttribute('mfa_respaldo_ofrecido_en'))->toBeNull();
});

it('una cuenta nueva pasa una sola vez por el respaldo y no pierde su destino', function (string $rol, string $destino) {
    $usuario = cuentaNuevaConRol($rol);

    pasarElSegundoFactorPorCorreo($usuario)->assertRedirect(route('mfa.respaldo'));

    expect($usuario->fresh()->getAttribute('mfa_respaldo_ofrecido_en'))->not->toBeNull()
        ->and(session(OfertaDeRespaldo::DESTINO))->toBe($destino)
        ->and(MarcaDeVerificacion::estaVerificada())->toBeTrue();

    // «Ahora no, continuar»: al destino de siempre, que salió de la sesión.
    Livewire::actingAs($usuario->fresh())->test(MetodosDeVerificacion::class)
        ->call('continuar')
        ->assertRedirect($destino);

    // La segunda vez ya se le ofreció: va directo.
    pasarElSegundoFactorPorCorreo($usuario)->assertRedirect($destino);
})->with([
    'operador' => [Roles::OPERADOR, '/consola/sala'],
    'supervisor' => [Roles::SUPERVISOR, '/consola/sala'],
    'jefatura' => [Roles::JEFATURA, '/admin'],
    'administrador' => [Roles::ADMINISTRADOR, '/admin'],
]);

it('el enlace con que llegó la cuenta nueva sobrevive al desvío por el respaldo', function () {
    $usuario = cuentaNuevaConRol(Roles::SUPERVISOR);
    test()->actingAs($usuario);
    session()->put('url.intended', url('/admin/incidentes'));

    $codigo = CodigoPendiente::generar($usuario);

    Livewire::actingAs($usuario)->test(VerificarMfa::class)
        ->set('code', $codigo)
        ->call('verificar')
        ->assertRedirect(route('mfa.respaldo'));

    expect(session(OfertaDeRespaldo::DESTINO))->toBe('/admin/incidentes');

    Livewire::actingAs($usuario->fresh())->test(MetodosDeVerificacion::class)
        ->call('continuar')
        ->assertRedirect('/admin/incidentes');
});

it('una cuenta que ya existía va directo a su destino', function () {
    $usuario = usuarioConRol(Roles::OPERADOR);

    pasarElSegundoFactorPorCorreo($usuario)->assertRedirect('/consola/sala');
});

it('una cuenta nueva que ya tiene autenticador no pasa por el respaldo', function () {
    $usuario = cuentaNuevaConRol(Roles::OPERADOR);
    $usuario->forceFill(['app_authentication_secret' => base64_encode(random_bytes(20))])->save();

    // Entra con el correo aunque tenga autenticador: el desvío no depende del método usado.
    $usuario = $usuario->fresh();
    test()->actingAs($usuario);
    $codigo = CodigoPendiente::generar($usuario);

    Livewire::actingAs($usuario)->test(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertRedirect('/consola/sala');
});

it('con MFA_OFRECER_RESPALDO apagado nadie pasa por el respaldo', function () {
    config()->set('muni-mfa.ofrecer_respaldo', false);
    $usuario = cuentaNuevaConRol(Roles::JEFATURA);

    pasarElSegundoFactorPorCorreo($usuario)->assertRedirect('/admin');

    expect($usuario->fresh()->getAttribute('mfa_respaldo_ofrecido_en'))->toBeNull();
});

it('el patrullero nuevo que verifica en la web no queda atrapado: el respaldo se abre sin panel y vuelve a la portada', function () {
    $patrullero = cuentaNuevaConRol(Roles::PATRULLERO);

    pasarElSegundoFactorPorCorreo($patrullero)->assertRedirect(route('mfa.respaldo'));

    expect(session(OfertaDeRespaldo::DESTINO))->toBe('/');

    // La pantalla no exige acceso al panel: se abre y ofrece seguir.
    $this->get(route('mfa.respaldo'))
        ->assertOk()
        ->assertSee('Agrega un método de respaldo')
        ->assertSee('Ahora no, continuar');

    Livewire::actingAs($patrullero->fresh())->test(MetodosDeVerificacion::class)
        ->call('continuar')
        ->assertRedirect('/');
});
```

Nota para ese archivo (verificado contra el paquete, no hay que adivinar): la propiedad pública es
`public string $metodo = 'email';` (`vendor/muni-graneros/laravel-muni-mfa/src/Livewire/VerificarMfa.php:54`)
y el gancho `updatedMetodo()` (`:161`) reutiliza el código vigente; `mount()` (`:140`) elige el método
más fuerte, por eso la cuenta con autenticador abre en `totp` y el test la pasa a `email`. El código
se escribe en `public mixed $code` (`:52`) y la acción es `verificar()` (`:296`).

Crear `tests/Feature/CuentasSembradasSinOfertaDeRespaldoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\CuentasDemo;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

/*
 * Las cuentas de demostración (`@seguridad.test`) son compartidas y las usan
 * las pruebas de navegador (`e2e/tests/auth.setup.ts`) y los guiones de la
 * demo: al entrar tienen que llegar a su pantalla, no a «Agrega un método de
 * respaldo». En una base recién migrada el seeder corre DESPUÉS de la
 * migración que sella a las cuentas existentes, así que las sella él.
 */
it('las cuentas de demostración nacen con el respaldo ya ofrecido', function () {
    $this->seed(RolesSeeder::class);

    $sinSellar = User::query()
        ->whereIn('email', CuentasDemo::correos())
        ->whereNull('mfa_respaldo_ofrecido_en')
        ->pluck('email')
        ->all();

    expect(User::query()->whereIn('email', CuentasDemo::correos())->count())->toBeGreaterThan(0)
        ->and($sinSellar)->toBe([]);
});

it('volver a sembrar no mueve la fecha de una cuenta ya sellada', function () {
    $this->seed(RolesSeeder::class);

    $correo = CuentasDemo::correos()[0];
    DB::table('users')->where('email', $correo)->update(['mfa_respaldo_ofrecido_en' => '2026-01-01 00:00:00']);

    $this->seed(RolesSeeder::class);

    expect((string) DB::table('users')->where('email', $correo)->value('mfa_respaldo_ofrecido_en'))
        ->toBe('2026-01-01 00:00:00');
});
```

(Verificado: `CuentasDemo::correos()` devuelve `array_values(self::cuentas())`, una lista desde 0
(`app/Support/CuentasDemo.php:79-82`); `testing` está en `CuentasDemo::ENTORNOS` y `tests/TestCase.php`
pone `config()->set('demo.clave', …)` en cada prueba, así que `RolesSeeder` SÍ siembra las cinco
cuentas `@seguridad.test` en los tests. No hace falta fijar nada más ni tocar el seeder para
acomodar el test.)

**Paso 2 (rojo).** Correr la verificación en rojo (abajo).

**Paso 3.** `app/Models/User.php`:

- Imports nuevos, en orden alfabético con los existentes:

```php
use Filament\Auth\MultiFactor\App\Concerns\InteractsWithAppAuthentication;
use Filament\Auth\MultiFactor\App\Contracts\HasAppAuthentication;
```

(antes de `use Filament\Models\Contracts\FilamentUser;`) y

```php
use Spatie\LaravelPasskeys\Models\Concerns\HasPasskeys;
use Spatie\LaravelPasskeys\Models\Concerns\InteractsWithPasskeys;
```

(antes de `use Spatie\Permission\Traits\HasRoles;`).

- La declaración de la clase y los traits quedan así:

```php
class User extends Authenticatable implements FilamentUser, HasAppAuthentication, HasPasskeys
{
    /** @use HasFactory<UserFactory> */
    use HasApiTokens, HasFactory, HasRoles, Notifiable;

    // Los tres métodos del segundo factor (laravel-muni-mfa): sin estas dos
    // interfaces el paquete solo ofrece el código por correo.
    use InteractsWithAppAuthentication;
    use InteractsWithPasskeys;
```

- `$hidden` queda:

```php
    protected $hidden = [
        'password',
        'remember_token',
        'two_factor_code',
        'app_authentication_secret',
    ];
```

- En `casts()`, después de `'sesiones_validas_desde' => 'integer',` agregar:

```php
            // El secreto del autenticador (TOTP) nunca en claro. El trait de
            // Filament ya lo castea y lo oculta; declararlo deja la regla a la vista.
            'app_authentication_secret' => 'encrypted',
```

- NO agregar `app_authentication_secret` ni `mfa_respaldo_ofrecido_en` a `$fillable`. NO castear
  `mfa_respaldo_ofrecido_en` (el paquete la lee y escribe en crudo).

**Paso 4.** `database/factories/UserFactory.php`: en `definition()`, después de
`'remember_token' => Str::random(10),` agregar:

```php
            // Una cuenta de factory es «una cuenta que ya existía»: no pasa por
            // «Agrega un método de respaldo» al verificar. La cuenta nueva de
            // verdad se pide con `cuentaNueva()`.
            'mfa_respaldo_ofrecido_en' => now(),
```

y, después del método `unverified()`:

```php
    /**
     * La cuenta recién creada, a la que todavía no se le ofreció agregar un
     * método de respaldo: al pasar el segundo factor por primera vez llega una
     * vez a `/mfa/respaldo` (laravel-muni-mfa).
     */
    public function cuentaNueva(): static
    {
        return $this->state(fn (array $attributes) => [
            'mfa_respaldo_ofrecido_en' => null,
        ]);
    }
```

**Paso 5.** `database/seeders/RolesSeeder.php`, en `sembrarUsuariosDemo()`, entre
`$usuario->password = $hash;` y `$usuario->save();`:

```php
            // Cuenta compartida de demostración: no pasa por «Agrega un método
            // de respaldo» (las pruebas de navegador esperan llegar a su
            // pantalla). Si ya estaba sellada, la fecha no se mueve.
            if ($usuario->getAttribute('mfa_respaldo_ofrecido_en') === null) {
                $usuario->forceFill(['mfa_respaldo_ofrecido_en' => now()]);
            }
```

`database/seeders/DemoContextoSeeder.php`, en `persona()`, el `forceFill` queda:

```php
        $usuario->forceFill([
            'name' => $nombre,
            'password' => $this->hashDeLasCuentas,
            // El elenco de la demo no pasa por «Agrega un método de respaldo».
            'mfa_respaldo_ofrecido_en' => $usuario->getAttribute('mfa_respaldo_ofrecido_en') ?? now(),
        ]);
```

**Paso 6.** NO se modifican `tests/Feature/Consola/AterrizajePorRolTest.php`,
`tests/Feature/Consola/RegresoALaSalaTrasIngresarTest.php`, `tests/Feature/MfaDelPaqueteTest.php`
ni `tests/Feature/GateMfaLivewireTest.php`: usan cuentas de factory, que nacen selladas, y deben
seguir pasando SIN cambios. Si alguno falla con un redirect a `/mfa/respaldo`, el error está en la
factory (paso 4), no en el test.

**Paso 7.** Commit (con `git add` previo de los tres tests nuevos):
`git commit --only -- app/Models/User.php database/factories/UserFactory.php database/seeders/RolesSeeder.php database/seeders/DemoContextoSeeder.php tests/Feature/MfaTresMetodosAdopcionTest.php tests/Feature/MfaRespaldoCuentaNuevaTest.php tests/Feature/CuentasSembradasSinOfertaDeRespaldoTest.php`.
Mensaje: `feat(mfa): el usuario admite passkey, autenticador y códigos de recuperación`.

**Verificación:**

```bash
# Antes del paso 3 (debe fallar):
bash "$S/verificar.sh" mfa-etapa-2 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MfaTresMetodosAdopcionTest.php tests/Feature/MfaRespaldoCuentaNuevaTest.php tests/Feature/CuentasSembradasSinOfertaDeRespaldoTest.php'
# Después del paso 5:
bash "$S/verificar.sh" mfa-etapa-2 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MfaTresMetodosAdopcionTest.php tests/Feature/MfaRespaldoCuentaNuevaTest.php tests/Feature/CuentasSembradasSinOfertaDeRespaldoTest.php'
bash "$S/verificar.sh" mfa-etapa-2 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/AterrizajePorRolTest.php tests/Feature/Consola/RegresoALaSalaTrasIngresarTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/GateMfaLivewireTest.php tests/Feature/SesionAMediasNoAtrapaTest.php tests/Feature/RescateDelSegundoFactorTest.php tests/Feature/CodigoDeRescateTest.php tests/Feature/MfaTopesDeIntentosTest.php tests/Feature/Auditoria/AMfaAtadaAlUsuarioTest.php tests/Feature/GateMfaBroadcastingTest.php tests/Feature/EsquemaDiagramaTest.php tests/Feature/TerrenoConCuentaRescatadaAutorizaSuCanalTest.php tests/Feature/ConfiguracionDelSegundoFactorTest.php tests/Feature/CerrarSesionesRevocadasTest.php'
bash "$S/verificar.sh" mfa-etapa-2 2 'git rev-parse --verify --quiet "171bd473^{commit}" >/dev/null && git diff --quiet 171bd473 -- tests/Feature/Consola/AterrizajePorRolTest.php tests/Feature/Consola/RegresoALaSalaTrasIngresarTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/GateMfaLivewireTest.php'
bash "$S/verificar.sh" mfa-etapa-2 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Models/User.php'
bash "$S/verificar.sh" mfa-etapa-2 2 'php -l database/factories/UserFactory.php && php -l database/seeders/RolesSeeder.php && php -l database/seeders/DemoContextoSeeder.php'
bash "$S/verificar.sh" mfa-etapa-2 2 './vendor/bin/pint --test app/Models/User.php database/factories/UserFactory.php database/seeders/RolesSeeder.php database/seeders/DemoContextoSeeder.php tests/Feature/MfaTresMetodosAdopcionTest.php tests/Feature/MfaRespaldoCuentaNuevaTest.php tests/Feature/CuentasSembradasSinOfertaDeRespaldoTest.php'
```

PHPStan se corre SOLO sobre `app/Models/User.php`: `phpstan.neon` analiza `app` y nada más, no hay
baseline, y `database/` nunca se analizó a nivel 8 (los errores que salieran ahí serían ajenos a
este cambio). No arreglar nada de `database/` por PHPStan.

Si PHPStan objeta los traits del paquete o de Filament en `User` (por ejemplo, tipos de retorno de
`InteractsWithPasskeys`), NO se agrega `@phpstan-ignore` ni se toca el baseline: escribir
`bloqueo.md` con el mensaje exacto.

## Tarea 3

El panel enlaza «Métodos de verificación» y la página se carga completa. Candados de acceso y de CSP.

**Archivos:** `app/Providers/Filament/AdminPanelProvider.php`,
`tests/Feature/MfaMetodosEnElPanelTest.php` (nuevo),
`tests/Feature/MfaMetodosProtegidosTest.php` (nuevo).

**Paso 1 (tests primero).** Crear `tests/Feature/MfaMetodosEnElPanelTest.php`:

```php
<?php

declare(strict_types=1);

use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Filament\Facades\Filament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Str;
use Muni\Mfa\Support\MarcaDeVerificacion;

uses(RefreshDatabase::class);

/*
 * «Métodos de verificación» es donde cada persona registra su passkey, su
 * aplicación autenticadora y sus códigos de recuperación. La sirve el paquete
 * fuera del panel: sin el enlace del menú de usuario nadie la encuentra, y
 * abierta con «wire:navigate» quedaría bajo la respuesta de la página anterior
 * (sus guiones en línea llevan el nonce de SU respuesta) y la ceremonia de la
 * passkey no arrancaría: se carga entera.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    config()->set('muni-mfa.enabled', true);
});

it('la página de métodos queda fuera de la navegación SPA del panel', function () {
    $excepciones = Filament::getPanel('admin')->getSpaUrlExceptions();

    expect(collect($excepciones)->contains(fn (string $patron): bool => Str::is($patron, route('mfa.metodos'))))->toBeTrue();
});

it('las excepciones de antes siguen: la consola y la descarga del histórico', function () {
    $excepciones = collect(Filament::getPanel('admin')->getSpaUrlExceptions());

    expect($excepciones->contains(fn (string $patron): bool => Str::is($patron, url('/consola/sala'))))->toBeTrue()
        ->and($excepciones->contains(fn (string $patron): bool => Str::is($patron, route('reporte.exportar', ['desde' => '2026-10-01', 'hasta' => '2026-10-01']))))->toBeTrue();
});

it('el menú de usuario del panel enlaza a los métodos de verificación, con carga completa', function (string $rol) {
    $usuario = usuarioConRol($rol);

    // La marca del segundo factor es el id de quien lo pasó, como texto.
    $this->actingAs($usuario)->withSession([MarcaDeVerificacion::CLAVE => (string) $usuario->id]);

    $panel = $this->get('/admin')->assertOk()->assertSee('Métodos de verificación');

    // Se inspecciona el enlace mismo, no el texto de la página: el orden en
    // que Filament escriba los atributos no decide si la prueba vigila o no.
    $dom = new DOMDocument;
    $erroresPrevios = libxml_use_internal_errors(true);
    $dom->loadHTML((string) $panel->getContent());
    libxml_clear_errors();
    libxml_use_internal_errors($erroresPrevios);

    $urlMetodos = route('mfa.metodos');
    $enlace = null;

    foreach ($dom->getElementsByTagName('a') as $candidato) {
        if ($candidato->getAttribute('href') === $urlMetodos) {
            $enlace = $candidato;
            break;
        }
    }

    expect($enlace)->not->toBeNull();

    $atributosSpa = [];

    foreach ($enlace->attributes as $atributo) {
        if ($atributo->name === 'wire:navigate' || str_starts_with($atributo->name, 'wire:navigate.')) {
            $atributosSpa[] = $atributo->name;
        }
    }

    expect($atributosSpa)->toBe([]);

    $this->get(route('mfa.metodos'))->assertOk()->assertSee('Métodos de verificación');
})->with([Roles::ADMINISTRADOR, Roles::JEFATURA, Roles::OPERADOR]);
```

Crear `tests/Feature/MfaMetodosProtegidosTest.php`:

```php
<?php

declare(strict_types=1);

use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Route;
use Muni\Mfa\Support\MarcaDeVerificacion;

uses(RefreshDatabase::class);

/*
 * Lo que no se afloja al ofrecer los tres métodos. Desde `/mfa/metodos` y
 * `/mfa/respaldo` se REGISTRA una passkey o un autenticador: con solo la
 * contraseña, quien robó una clave registraría su propio método en la cuenta
 * ajena y pasaría después el segundo factor con él. Por eso exigen sesión Y
 * segundo factor ya superado por ESA cuenta, y las rutas de passkey heredan el
 * mismo grupo (sin la cookie de «Recordarme» y con la CSP del panel).
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    config()->set('muni-mfa.enabled', true);
});

dataset('páginas de métodos', ['mfa.metodos', 'mfa.respaldo']);

it('sin sesión, la página manda al ingreso', function (string $ruta) {
    $this->get(route($ruta))->assertRedirect('/login');
    $this->assertGuest();
})->with('páginas de métodos');

it('con sesión pero sin segundo factor, la página responde 403', function (string $ruta) {
    $this->actingAs(usuarioConRol(Roles::ADMINISTRADOR));

    $this->get(route($ruta))->assertForbidden();
})->with('páginas de métodos');

it('la marca del segundo factor de OTRA cuenta no abre la página', function (string $ruta) {
    $otra = usuarioConRol(Roles::ADMINISTRADOR);
    $usuario = usuarioConRol(Roles::OPERADOR);

    $this->actingAs($usuario)
        ->withSession([MarcaDeVerificacion::CLAVE => (string) $otra->id])
        ->get(route($ruta))
        ->assertForbidden();
})->with('páginas de métodos');

it('un true en la marca de sesión no vale: tiene que ser el id de la cuenta', function () {
    $usuario = usuarioConRol(Roles::ADMINISTRADOR);

    $this->actingAs($usuario)
        ->withSession([MarcaDeVerificacion::CLAVE => true])
        ->get(route('mfa.metodos'))
        ->assertForbidden();
});

it('con el segundo factor apagado tampoco se abre: no se registran métodos sin haberlo pasado', function () {
    config()->set('muni-mfa.enabled', false);
    $this->actingAs(usuarioConRol(Roles::ADMINISTRADOR));

    $this->get(route('mfa.metodos'))->assertForbidden();
});

it('las rutas que registran una passkey también exigen el segundo factor', function () {
    $this->actingAs(usuarioConRol(Roles::ADMINISTRADOR));

    $this->get(route('mfa.passkey.register.options'))->assertForbidden();
    $this->postJson(route('mfa.passkey.register'), [])->assertForbidden();
});

it('un token personal de Sanctum no abre la página de métodos: la exención es de la API, no de esta página', function () {
    expect(config('muni-mfa.eximir_tokens_personales'))->toBeTrue();

    $patrullero = usuarioConRol(Roles::PATRULLERO);
    $token = $patrullero->createToken('terreno', ['terreno'])->plainTextToken;

    $respuesta = $this->withHeader('Authorization', "Bearer {$token}")->get(route('mfa.metodos'));

    expect($respuesta->getStatusCode())->toBeIn([302, 401, 403]);
    expect((string) $respuesta->getContent())->not->toContain('Aplicación autenticadora');
});

it('la página verificada sale con la política de contenido del panel y admite el QR', function (string $ruta) {
    $usuario = usuarioConRol(Roles::OPERADOR);

    $respuesta = $this->actingAs($usuario)
        ->withSession([MarcaDeVerificacion::CLAVE => (string) $usuario->id])
        ->get(route($ruta))
        ->assertOk();

    $politica = (string) $respuesta->headers->get('Content-Security-Policy');

    expect($politica)->toContain("'unsafe-eval'")
        ->and($politica)->toContain("object-src 'none'")
        ->and($politica)->toContain("connect-src 'self'")
        // El QR del autenticador es una imagen `data:`.
        ->and($politica)->toMatch('/img-src[^;]*\bdata:/')
        ->and($politica)->not->toContain('frame-ancestors');
})->with('páginas de métodos');

it('todas las rutas del segundo factor comparten el grupo: sesión, sin «Recordarme» y CSP del panel', function (string $nombre, bool $exigeVerificado) {
    $ruta = Route::getRoutes()->getByName($nombre);

    expect($ruta)->not->toBeNull("No existe la ruta {$nombre}");

    $middleware = collect($ruta->gatherMiddleware())->map(fn ($m): string => (string) $m);

    expect($middleware->all())->toContain('web', 'auth', 'sesion.no.recordada')
        ->and($middleware->contains(fn (string $m): bool => str_contains($m, 'PoliticaDelPanel')))->toBeTrue()
        ->and($middleware->contains('mfa.verificado'))->toBe($exigeVerificado);
})->with([
    'la pantalla del código' => ['mfa.verify', false],
    'el desafío de passkey' => ['mfa.passkey.options', false],
    'la verificación con passkey' => ['mfa.passkey.verify', false],
    'métodos de verificación' => ['mfa.metodos', true],
    'agrega un método de respaldo' => ['mfa.respaldo', true],
    'opciones para registrar una passkey' => ['mfa.passkey.register.options', true],
    'registrar una passkey' => ['mfa.passkey.register', true],
]);

it('la relying party de las passkeys es el host de APP_URL, sin esquema ni puerto', function () {
    $host = parse_url((string) config('app.url'), PHP_URL_HOST);

    expect(config('muni-mfa.webauthn.rp_id'))->toBe($host)
        ->and(config('passkeys.relying_party.id'))->toBe($host)
        ->and(config('muni-mfa.webauthn.origenes_permitidos'))->toBe([(string) config('app.url')]);
});

it('nadie publicó las vistas del paquete', function () {
    expect(file_exists(resource_path('views/vendor/muni-mfa')))->toBeFalse();
});
```

**Paso 2 (rojo).** Correr la verificación en rojo (abajo). En `MfaMetodosEnElPanelTest.php` deben
fallar el caso de la navegación SPA y los tres del menú. `MfaMetodosProtegidosTest.php` es un
candado: debe pasar ENTERO ya antes de tocar el proveedor (las rutas existen desde la etapa 1 y el
`User` adoptó las interfaces en la Tarea 2). Si algún caso de ese archivo falla, aplicar la sección
«Lo que nunca se afloja».

**Paso 3.** `app/Providers/Filament/AdminPanelProvider.php`:

- La llamada de la línea 194 queda (se agrega el tercer patrón y dos líneas al comentario de
  arriba, sin borrar las que hay):

```php
            // «Métodos de verificación» (laravel-muni-mfa) tampoco: trae su
            // propio layout y sus guiones en línea llevan el nonce de SU
            // respuesta; con wire:navigate la ceremonia de la passkey no arranca.
            ->spaUrlExceptions(['*/consola*', '*/reporte-operacion/exportar*', '*/mfa/metodos*'])
```

- Inmediatamente después de esa llamada (antes de `->navigationItems([`), agregar:

```php
            // Donde cada persona registra su passkey, su aplicación
            // autenticadora y sus códigos de recuperación: sin este enlace
            // nadie llega a la página. La sirve el paquete, fuera del panel y
            // detrás de `mfa.verificado`.
            ->userMenuItems([
                Action::make('metodos-de-verificacion')
                    ->label('Métodos de verificación')
                    ->icon('heroicon-o-shield-check')
                    ->url(fn (): string => route('mfa.metodos')),
            ])
```

- No agregar imports: `Filament\Actions\Action` ya está. No tocar `->middleware()` ni
  `->authMiddleware()`.

**Paso 4.** Commit (con `git add` previo de los dos tests):
`git commit --only -- app/Providers/Filament/AdminPanelProvider.php tests/Feature/MfaMetodosEnElPanelTest.php tests/Feature/MfaMetodosProtegidosTest.php`.
Mensaje: `feat(mfa): el panel enlaza la página de métodos de verificación`.

**Verificación:**

```bash
# Antes del paso 3:
bash "$S/verificar.sh" mfa-etapa-2 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MfaMetodosEnElPanelTest.php'
bash "$S/verificar.sh" mfa-etapa-2 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MfaMetodosProtegidosTest.php'
# Después del paso 3:
bash "$S/verificar.sh" mfa-etapa-2 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MfaMetodosEnElPanelTest.php tests/Feature/MfaMetodosProtegidosTest.php tests/Feature/DescargaDelHistoricoFueraDelSpaTest.php tests/Feature/Panel/MarcaMunicipalDelPanelTest.php tests/Feature/PantallaDelSegundoFactorConLaPoliticaDelPanelTest.php tests/Feature/ArquitecturaDelPanelTest.php'
bash "$S/verificar.sh" mfa-etapa-2 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Providers/Filament/AdminPanelProvider.php'
```

## Tarea 4

La consola (React) también enlaza «Métodos de verificación», en la barra común (`Marco.tsx`), que
usan el Escritorio, Eventos, Mi turno y la reproducción de incidentes.

OJO, límite conocido y aceptado en esta etapa: la SALA (`/consola/sala`, donde aterrizan operadores
y supervisores) NO usa `Marco.tsx` sino `BarraDeSala.tsx` (`resources/js/consola/pages/Sala.tsx:275`),
que no se toca. Desde la sala se llega en dos pasos: «Escritorio» (enlace de `BarraDeSala.tsx:258`) →
«Métodos de verificación» de la barra común; o «Panel» (`BarraDeSala.tsx:269`, otra pestaña) → menú de
usuario. Agregar el enlace a la barra de la sala es una decisión de diseño de César (barra densa, de
operación en vivo) y queda fuera; se documenta el camino en la Tarea 5.

**Archivos:** `config/ziggy.php`, `tests/Feature/Consola/ZiggyListaBlancaTest.php`,
`resources/js/consola/components/ui/Marco.tsx`, `resources/js/consola/components/ui/Marco.test.tsx`.
NO se toca `resources/js/consola/components/sala/BarraDeSala.tsx` (la barra de la sala ya lleva al
Escritorio y al panel, donde están el enlace y el ítem del menú). NO se crean pantallas ni
componentes nuevos.

**Paso 0.** Si no existe `node_modules/`: `npm ci --no-audit --no-fund`. Después,
`git status --porcelain -- package.json package-lock.json` debe salir vacío; si no, NO descartar nada: escribir `bloqueo.md` con el diff y detener esta tarea.
Si `npm ci` falla, escribir `bloqueo.md`: la etapa NO puede darse por terminada sin esta tarea (no se omite).

**Paso 1 (tests primero).**

`tests/Feature/Consola/ZiggyListaBlancaTest.php`:

- En el caso `'publica solo lo que la consola necesita'`, el filtro `$fueraDeLaLista` pasa de
  `in_array($nombre, ['salir', ...RUTAS_DEL_PANEL_PUBLICADAS], true)` a
  `in_array($nombre, ['salir', 'mfa.metodos', ...RUTAS_DEL_PANEL_PUBLICADAS], true)`.
- Al final del archivo, agregar:

```php
it('publica la página de métodos de verificación, y ninguna otra ruta del segundo factor', function () {
    // El enlace «Métodos de verificación» de la barra de la consola la
    // construye con `route()`. Solo ESA: ni la pantalla del código ni las
    // rutas de passkey le sirven al frontend, y publicarlas sería regalar
    // superficie.
    expect(config('ziggy.only'))->toContain('mfa.metodos');

    $delSegundoFactor = array_values(array_filter(
        config('ziggy.only'),
        fn (string $nombre): bool => str_starts_with($nombre, 'mfa.'),
    ));

    expect($delSegundoFactor)->toBe(['mfa.metodos']);

    /** @var array<string, mixed> $rutas */
    $rutas = ziggyDeLaConsola()['routes'] ?? [];

    expect(array_keys($rutas))->toContain('mfa.metodos');
});
```

`resources/js/consola/components/ui/Marco.test.tsx`:

- En el caso `'sigue marcando la página actual y el «Menú» va antes que los enlaces en el orden de tabulación'`,
  la lista esperada queda:

```ts
            expect(foco.slice(1)).toEqual(['Sala', 'Mi turno', 'Escritorio', 'Panel de administración', 'Métodos de verificación', '✓ Automático', 'Claro', 'Oscuro', 'Salir']);
```

- Dentro de `describe('Marco', () => {`, después del caso `'al cerrar sesión borra la clave del historial cifrado ANTES de pedir la salida'`, agregar:

```tsx
    it('enlaza «Métodos de verificación» para quien tiene sesión, con carga completa y área táctil de 44 px', () => {
        render(<Marco titulo="Escritorio">contenido</Marco>);

        const enlace = within(screen.getByRole('banner')).getByText('Métodos de verificación', { selector: 'a' });

        // La dirección sale de Ziggy (`mfa.metodos`), nunca escrita a mano.
        expect(enlace.getAttribute('href')).toBe('/mfa.metodos');
        expect(enlace.className).toContain('min-h-[44px]');
        expect(enlace.className).toContain('focus-visible:outline-2');
        // Misma pestaña: es una página del propio sistema.
        expect(enlace.hasAttribute('target')).toBe(false);
    });

    it('el enlace a los métodos no depende del acceso al panel', () => {
        permisos = [];
        render(<Marco titulo="Escritorio">contenido</Marco>);

        expect(screen.queryByText('Panel de administración', { selector: 'a' })).toBeNull();
        expect(screen.getByText('Métodos de verificación', { selector: 'a' })).toBeTruthy();
    });
```

- Si otro caso del archivo compara una lista EXACTA de enlaces de la barra, agregar
  `'Métodos de verificación'` en la posición que corresponde (después de «Panel de administración»
  cuando esté, antes del selector de tema). No quitar afirmaciones.

**Paso 2 (rojo).** Correr la verificación en rojo (abajo).

**Paso 3.** `config/ziggy.php`:

- En el docblock, después de la viñeta de «filament.admin.resources.incidentes.edit», agregar:

```php
| - «mfa.metodos»: la página «Métodos de verificación» de laravel-muni-mfa
|   (`/mfa/metodos`), donde cada persona registra su passkey, su aplicación
|   autenticadora y sus códigos de recuperación. La enlaza la barra de la
|   consola (`Marco.tsx`): operadores y supervisores aterrizan acá, no en el
|   panel. Sin parámetros, y exige sesión y segundo factor ya pasado. Esa ruta
|   concreta: ni «mfa.verify» ni las de passkey.
```

- En `'only'`, después de `'filament.admin.resources.incidentes.edit',` agregar `'mfa.metodos',`.

**Paso 4.** `resources/js/consola/components/ui/Marco.tsx`: inmediatamente después del bloque
`{irAlPanel ? ( ... ) : null}` (termina en la línea 229) y antes de `<SelectorDeTema />` (línea 231),
agregar este bloque literal. El valor de `className` es el mismo, carácter por carácter, del enlace
«Panel de administración» de la línea 225; la variable `usuario` ya existe en el componente (se usa
en la línea 233):

```tsx
                        {usuario ? (
                            /*
                             * `<a>` y no `<Link>`: la página es de laravel-muni-mfa
                             * (Blade + Livewire), no de Inertia. Se carga entera: sus
                             * guiones llevan el nonce de su propia respuesta, y la
                             * ceremonia de la passkey no arranca dentro de una visita
                             * de Inertia. Para toda persona con sesión, tenga o no
                             * acceso al panel: quien está en la consola ya pasó el
                             * segundo factor, que es lo que esa página exige.
                             */
                            <a
                                href={ruta('mfa.metodos')}
                                className="flex min-h-[44px] items-center rounded-consola-sm px-3 text-sm font-medium text-barra-suave hover:text-barra-txt focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-foco"
                            >
                                Métodos de verificación
                            </a>
                        ) : null}
```

No cambiar nada más del componente (ni el bloque de la sesión, ni «Salir», ni el orden).

**Paso 5.** Commit:
`git commit --only -- config/ziggy.php tests/Feature/Consola/ZiggyListaBlancaTest.php resources/js/consola/components/ui/Marco.tsx resources/js/consola/components/ui/Marco.test.tsx`.
Mensaje: `feat(consola): la barra enlaza los métodos de verificación`.

**Verificación:**

```bash
# Antes del paso 3:
bash "$S/verificar.sh" mfa-etapa-2 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/ZiggyListaBlancaTest.php'
bash "$S/verificar.sh" mfa-etapa-2 4 --rojo 'npm run test:js -- resources/js/consola/components/ui/Marco.test.tsx'
# Después del paso 4:
bash "$S/verificar.sh" mfa-etapa-2 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/ZiggyListaBlancaTest.php tests/Feature/Consola/VistaMuroTest.php tests/Feature/Consola/SalaTest.php tests/Feature/Consola/FronteraDeLaConsolaTest.php'
bash "$S/verificar.sh" mfa-etapa-2 4 'npm run test:js -- resources/js/consola/components/ui/Marco.test.tsx'
bash "$S/verificar.sh" mfa-etapa-2 4 'npx tsc --noEmit'
bash "$S/verificar.sh" mfa-etapa-2 4 'test -z "$(git status --porcelain -- package.json package-lock.json public/build)"'
```

`public/build` no se versiona ni se reconstruye en esta tarea: los tests de PHP de la consola no
dependen del bundle. Si alguno falla por el manifiesto de Vite, es ajeno (comprobarlo como dice la
Tarea 5) y va a `reporte.md`.

## Tarea 5

Documentación de despliegue, CHANGELOG y verificación completa.

**Archivos:** `docs/DESPLIEGUE.md`, `CHANGELOG.md`, `.env.example`.

1. `docs/DESPLIEGUE.md`: inmediatamente ANTES del encabezado
   `### Paso puntual: cifrado de texto libre en Privacidad (muni-shared ≥1.18.0)`, agregar esta sección literal:

```markdown
### Paso puntual: passkey, autenticador y códigos de recuperación (laravel-muni-mfa 1.25)

El segundo factor ofrece tres métodos (passkey, aplicación autenticadora y código por correo) más
códigos de recuperación. Trae cuatro migraciones, que siguen la regla de «Migraciones: nunca solas»:

| Migración | SQL | Qué agrega |
|---|---|---|
| `2026_11_04_000001_agregar_totp_a_users` | `docs/migraciones/2026-11-04-totp-en-users.sql.txt` | `users.app_authentication_secret` (TEXT, nullable): el secreto del autenticador, cifrado con la `APP_KEY` |
| `2026_11_04_000002_crear_passkeys` | `docs/migraciones/2026-11-04-passkeys.sql.txt` | tabla `passkeys` (llave pública y contador; `credential_id` único; se borra con la cuenta) |
| `2026_11_04_000003_crear_codigos_mfa_recuperacion` | `docs/migraciones/2026-11-04-codigos-mfa-de-recuperacion.sql.txt` | tabla `mfa_recovery_codes` (solo el hash de cada código) |
| `2026_11_12_000001_agregar_respaldo_ofrecido_a_users` | `docs/migraciones/2026-11-12-respaldo-ofrecido-en-users.sql.txt` | `users.mfa_respaldo_ofrecido_en`. **No es solo aditiva**: marca con la fecha a TODAS las cuentas que ya existen |

**Al desplegar:**

- El despliegue que lleve este cambio necesita `APLICAR_MIGRACIONES=true` para ESA corrida (y
  apagarla después). Sin la variable, el job ve las cuatro pendientes, se detiene y la base no se
  toca: sigue sirviendo la versión anterior.
- Las migraciones van en el MISMO despliegue que el código, nunca después: sin
  `app_authentication_secret`, registrar un autenticador falla al guardar el secreto.
- Las cuentas que ya existen no ven nada nuevo al entrar. Las que se creen después pasan UNA vez,
  tras el código, por «Agrega un método de respaldo» (opcional; «Ahora no, continuar»). Se apaga con
  `MFA_OFRECER_RESPALDO=false`.
- Cada persona registra sus métodos en «Métodos de verificación» (`/mfa/metodos`): menú de usuario
  del panel, o barra de la consola en Escritorio, Eventos y Mi turno. **La sala no tiene el enlace**:
  desde la sala se entra por «Escritorio» o por «Panel».
- **Las passkeys quedan atadas al host de `APP_URL`** (`muni-mfa.webauthn.rp_id`). Con
  `APP_URL=https://seguridad.municipalidadgraneros.cl` solo sirven entrando por ese dominio. Mientras
  el sistema se use por el túnel (`APP_URL=http://127.0.0.1:8050`, ver «Dónde corre hoy») las
  passkeys NO se pueden registrar: el navegador no acepta una dirección IP como identificador.
  El botón «passkey» se ve igual en la página (el paquete no lo oculta) y al pulsarlo responde
  «No se pudo completar la operación con la passkey»: no es una falla del sistema, es esta
  limitación; hasta publicar el dominio, el método fuerte que funciona es la aplicación autenticadora.
  La aplicación autenticadora, los códigos de recuperación y el correo no dependen del host.
  Cambiar `APP_URL` de dominio invalida las passkeys ya registradas (hay que registrarlas de nuevo);
  el autenticador sigue sirviendo.
- Rotar la `APP_KEY` deja ilegibles los secretos del autenticador: cada persona tendría que volver
  a registrarlo. El correo sigue funcionando, y el rescate (`panel:codigo-de-rescate`) también.
- Quitarle el segundo factor fuerte a una cuenta que perdió todo (teléfono y códigos): la persona
  entra con el código por correo, o con `panel:codigo-de-rescate`, y quita el método desde
  «Métodos de verificación».
- **El rescate NO quita los métodos registrados.** `panel:codigo-de-rescate` rota la contraseña,
  corta las sesiones y revoca los tokens, pero la passkey, el autenticador y los códigos de
  recuperación de la cuenta siguen ahí. Si el rescate es por una cuenta comprometida, después de
  entrar la persona revisa «Métodos de verificación», quita lo que no reconozca y genera códigos de
  recuperación nuevos.
- Con el segundo factor apagado (`MFA_ENABLED=false`) la página responde 403: no se registran
  métodos sin haber pasado el segundo factor.
```

2. `.env.example`: después de la línea `# MFA_OFRECER_RESPALDO=true` (fin del bloque `# MFA config`;
   la 1b borró `MFA_TOPE_DIARIO` y `MFA_FALLOS_POR_CODIGO`, que NO se vuelven a escribir:
   `tests/Feature/ConfiguracionDelSegundoFactorTest.php` lo prohíbe), y antes de la línea en blanco
   que precede a `# Respaldos`, agregar:

```
# Passkeys: quedan atadas al host de APP_URL (sin variable propia). Entrando por
# otro host, o por una dirección IP, el navegador no deja registrarlas ni usarlas;
# la aplicación autenticadora y el código por correo no dependen del host.
```

3. `CHANGELOG.md`, sección `## [Sin publicar]`:
   - Crear `### Agregado` ANTES del PRIMER `### Cambiado` de `## [Sin publicar]` (hoy la línea 8; esa
     sección tiene otro `### Cambiado` más abajo que no se toca; si `### Agregado` ya existe en
     `[Sin publicar]`, agregar al principio) con:
     «**El segundo factor ofrece passkey, aplicación autenticadora y códigos de recuperación**, además
     del código por correo, igual que los demás sistemas municipales. Cada persona los registra en
     «Métodos de verificación» (menú de usuario del panel y barra de la consola). Las cuentas nuevas
     pasan una vez, al entrar, por «Agrega un método de respaldo» (opcional; se apaga con
     `MFA_OFRECER_RESPALDO=false`); las que ya existen no ven nada distinto. **Al desplegar:** cuatro
     migraciones (`docs/DESPLIEGUE.md`, «Paso puntual: passkey, autenticador y códigos de
     recuperación»): el despliegue necesita `APLICAR_MIGRACIONES=true`. Las passkeys quedan atadas al
     host de `APP_URL`. Candados: `tests/Feature/MfaTresMetodosAdopcionTest.php`,
     `tests/Feature/MfaRespaldoCuentaNuevaTest.php`, `tests/Feature/MfaMetodosProtegidosTest.php`.»
   - En la entrada de `### Cambiado` «El segundo factor es el de `laravel-muni-mfa`», quitar SOLO la
     frase que dice que passkey, aplicación autenticadora y códigos de recuperación llegan en la
     entrega siguiente (la frase que empieza «Por ahora el método sigue siendo el código por correo»).
     El resto de esa entrada no se toca: en particular se conserva entera la frase de la 1b que
     empieza «Requiere `laravel-muni-mfa` **1.25.2 o posterior**» (topes fijos y rescate de 5
     minutos) y su lista de candados.

4. Commit: `git commit --only -- docs/DESPLIEGUE.md CHANGELOG.md .env.example`. Mensaje:
   `docs(mfa): documenta el despliegue de los tres métodos del segundo factor`.

5. Verificación completa:

```bash
bash "$S/verificar.sh" mfa-etapa-2 final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia'
bash "$S/verificar.sh" mfa-etapa-2 final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" mfa-etapa-2 final './vendor/bin/pint --test'
bash "$S/verificar.sh" mfa-etapa-2 final 'npm run test:js'
bash "$S/verificar.sh" mfa-etapa-2 final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|public/build/|node_modules/)")"'
bash "$S/verificar.sh" mfa-etapa-2 final 'test ! -e resources/views/vendor/muni-mfa && git rev-parse --verify --quiet "171bd473^{commit}" >/dev/null && git diff --quiet 171bd473 -- composer.json composer.lock package.json package-lock.json app/Support/Csp config/muni-mfa.php'
bash "$S/verificar.sh" mfa-etapa-2 final 'red-team-fuzzer --base 171bd473 .'
bash "$S/verificar.sh" mfa-etapa-2 final 'universal-pattern-detector --with-semgrep --base 171bd473 .'
```

   La suite completa puede tardar más de 15 minutos. Para decidir si un test que falla es ajeno a
   este cambio, correr ESE test en la copia limpia de la base:
   `/home/cesar/.local/share/seg-mfa/seg-test.sh /tmp/ai-worktrees/seguridad-assets-filament <ruta del test>`
   (worktree de `origin/develop` sin cambios; no escribir nada en él). Si allá también falla, es
   ajeno y va a `reporte.md` con su mensaje; si allá pasa, lo rompió este cambio y se arregla. Un
   test que falle porque una cuenta de factory tiene una columna más (`mfa_respaldo_ofrecido_en`) se
   arregla en el TEST (agregando la columna a lo esperado), nunca quitando la columna de la factory.
   Si `npm run test:js` no pudo correr por el bloqueo del paso 0 de la Tarea 4, se anota en
   `reporte.md` y esa línea de verificación se omite.

   `reporte.md` y `bloqueo.md` van en `.superpowers/minimax/mfa-etapa-2/` (carpeta ignorada por git).

### Criterios de aceptación (toda la etapa)

- `App\Models\User` implementa `HasAppAuthentication` y `HasPasskeys`; `app_authentication_secret`
  está en `$hidden`, castea `encrypted` y no es fillable.
- Existen las cuatro migraciones, idénticas a los stubs del paquete, y sus cuatro SQL de texto.
- El panel tiene el ítem «Métodos de verificación» sin `wire:navigate`; la consola, su enlace.
- No existe `resources/views/vendor/muni-mfa/`. `composer.json`, `composer.lock`, `package.json`,
  `package-lock.json`, `config/muni-mfa.php` y `app/Support/Csp/` no cambian respecto del commit base
  (`171bd473`, punta de la etapa 1b).
- `tests/Feature/Consola/AterrizajePorRolTest.php`, `tests/Feature/Consola/RegresoALaSalaTrasIngresarTest.php`,
  `tests/Feature/MfaDelPaqueteTest.php` y `tests/Feature/GateMfaLivewireTest.php` pasan sin haber
  sido modificados.
- Mensajes de commit en español, Conventional Commits, sin atribución a ninguna IA (ni
  `Co-Authored-By`, ni líneas de sesión).

## Tarea 6

Hallazgos de la auditoría independiente de las etapas 1 y 1b (veredicto APTO, dos puntos BAJOS que se
corrigen aquí). Esta tarea se ejecuta PRIMERO, antes de la Tarea 1.

**6.1 — El corte de Reverb del rescate depende de que el comando termine con código 0.**
`app/Providers/AppServiceProvider.php:995-1012` escucha `CommandFinished` y solo corta los WebSockets
si `panel:codigo-de-rescate` sale con 0. Si el comando lanza una excepción, o se interrumpe con
Ctrl+C DESPUÉS de que `Muni\Mfa\Support\RescateDeCuenta::cortar()` ya rotó la contraseña y escribió el
corte, los sockets de quien robó la cuenta siguen recibiendo eventos de `private-central` hasta que
se reconecten. En `origin/develop`, `app/Support/RescateDelSegundoFactor.php:106` cortaba Reverb
dentro del mismo flujo.

Corrección: el corte se engancha al MODELO, no al comando. En `app/Models/User.php`, `booted()`,
agregar un segundo listener de `updated`:

```php
        // Un rescate (o cualquier corte de sesiones) escribe `sesiones_validas_desde`:
        // se le pide a Reverb cerrar los sockets de la cuenta. Después del commit,
        // para que el socket que se reconecte ya encuentre la sesión cortada; si la
        // transacción se revierte, no se corta nada.
        static::updated(function (User $usuario): void {
            if (! $usuario->wasChanged('sesiones_validas_desde') || $usuario->sesiones_validas_desde === null) {
                return;
            }

            DB::afterCommit(fn () => app(CorteDeConexionesEnVivo::class)->cortar($usuario));
        });
```

(con `use Illuminate\Support\Facades\DB;` y `use App\Support\CorteDeConexionesEnVivo;`). Antes de
escribirlo, comprobar en `vendor/laravel/framework/src/Illuminate/Database/Concerns/ManagesTransactions.php`
que `afterCommit()` existe con esa firma y que, fuera de una transacción, ejecuta el callback en el
acto; si no, usar el mecanismo equivalente de esa versión y decirlo en `reporte.md`.

Y BORRAR el listener de `CommandFinished` de `AppServiceProvider.php` (con su comentario e imports
que queden sin uso), para que el corte no ocurra dos veces.

Test nuevo `tests/Feature/CorteDeReverbAlRescatarTest.php` (escribirlo primero):

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\CorteDeConexionesEnVivo;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;

uses(RefreshDatabase::class);

/**
 * El rescate le pide a Reverb cerrar los sockets de la cuenta en cuanto se
 * escribe el corte, aunque el comando falle después. Antes dependía de que
 * `panel:codigo-de-rescate` terminara con 0.
 */
beforeEach(function () {
    $this->corte = Mockery::spy(CorteDeConexionesEnVivo::class);
    app()->instance(CorteDeConexionesEnVivo::class, $this->corte);
});

it('escribir el corte de sesiones corta los sockets de la cuenta, una vez', function () {
    $usuario = User::factory()->create();

    $usuario->forceFill(['sesiones_validas_desde' => CerrarSesionesRevocadas::microsegundos(now())])->save();

    $this->corte->shouldHaveReceived('cortar')->once();
});

it('no corta si la transacción que escribía el corte se revierte', function () {
    $usuario = User::factory()->create();

    try {
        DB::transaction(function () use ($usuario) {
            $usuario->forceFill(['sesiones_validas_desde' => CerrarSesionesRevocadas::microsegundos(now())])->save();

            throw new RuntimeException('falla después del corte');
        });
    } catch (RuntimeException) {
    }

    $this->corte->shouldNotHaveReceived('cortar');
});

it('otros cambios de la cuenta no cortan los sockets', function () {
    $usuario = User::factory()->create();

    $usuario->forceFill(['name' => 'Otro nombre'])->save();

    $this->corte->shouldNotHaveReceived('cortar');
});

it('el rescate completo corta los sockets exactamente una vez', function () {
    $usuario = User::factory()->create();

    $this->artisan('panel:codigo-de-rescate', ['correo' => $usuario->email, '--force' => true]);

    $this->corte->shouldHaveReceived('cortar')->once();
});
```

Si `RefreshDatabase` envuelve cada test en una transacción y por eso `afterCommit` no ejecuta en el
primer y cuarto caso, ajustar SOLO la forma de comprobarlo (por ejemplo, `DatabaseTruncation` en este
archivo, o el mecanismo de Laravel para disparar los callbacks de commit en pruebas) sin quitar ningún
caso; si el comando no acepta `--force`, usar su forma no interactiva real (léela en
`vendor/muni-graneros/laravel-muni-mfa/src/Console/CodigoDeRescate.php`). Ajustar también, si existen,
los tests que esperaban el listener de `CommandFinished` (`git grep -n "CommandFinished" -- tests`).

**6.2 — Los topes del código ya no tienen prueba de integración propia.** Si
`tests/Feature/MfaTopesDeIntentosTest.php` ya prueba, contra la pantalla real del paquete, que tras 5
códigos erróneos el sexto intento se rechaza AUNQUE sea el correcto, no se agrega nada (decirlo en
`reporte.md` con el nombre del caso). Si no, agregar a ese archivo un caso con
`Livewire::test(\Muni\Mfa\Livewire\VerificarMfa::class)`: cinco `set('code', '<erróneo>')->call('verificar')`
y un sexto con el código correcto sembrado (`CodigoPendiente::huella()`), afirmando que la marca de
verificación sigue vacía (`MarcaDeVerificacion::estaVerificada()` false) y que hay un error de tope.

**Verificación:**

```bash
bash "$S/verificar.sh" mfa-etapa-2 6 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CorteDeReverbAlRescatarTest.php'
bash "$S/verificar.sh" mfa-etapa-2 6 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CorteDeReverbAlRescatarTest.php tests/Feature/CodigoDeRescateTest.php tests/Feature/RescateDelSegundoFactorTest.php tests/Feature/MfaTopesDeIntentosTest.php'
bash "$S/verificar.sh" mfa-etapa-2 6 'test -z "$(git grep -n "CommandFinished" -- app)"'
```

Commit en español: `fix(mfa): el rescate corta los sockets al escribir el corte, no al terminar el comando`.


## Precisiones de la crítica de Codex (mandan sobre el texto de las tareas)

- `$S` lo define el arnés del constructor (ruta de los scripts del arquitecto); no hay que definirlo.
- Rotar la `APP_KEY`: NO se afirma que el correo o el rescate sigan funcionando sin más. El cast
  `encrypted` lanza `DecryptException` al leer un secreto TOTP cifrado con otra clave. La
  documentación (Tarea 5) debe decir que, para rotarla sin dejar cuentas fuera, se usa
  `APP_PREVIOUS_KEYS` con la clave anterior (Laravel descifra con ella y cifra con la nueva), y que
  sin eso cada persona con autenticador queda sin poder entrar hasta un rescate. Comprobar en
  `vendor/laravel/framework` que `APP_PREVIOUS_KEYS` existe en esta versión antes de escribirlo.
- CSP: además de lo que ya pide la Tarea 3, el test debe afirmar la cabecera
  `Content-Security-Policy` de la política del panel en la respuesta REAL de cada una de las rutas
  nuevas del paquete que respondan HTML o JSON a un usuario con segundo factor superado (las GET y las
  POST de opciones de passkey), no solo que el middleware figure en la ruta.
- La ceremonia completa de passkey se prueba en la etapa 3 (navegador con autenticador virtual):
  esta etapa NO se despliega sola; el release a producción incluye la etapa 3 en verde.
- Acceso desde la sala: decisión del arquitecto, se queda en dos pasos («Escritorio» o «Panel» →
  «Métodos de verificación»); `BarraDeSala.tsx` no se toca. Dejarlo escrito en `docs/DESPLIEGUE.md`
  (Tarea 5) como comportamiento esperado.
- El test de la consola (`Marco.test.tsx`) espera `/mfa.metodos` a propósito: el mock de rutas de ese
  test devuelve `/${nombre}`. No cambiarlo.

## Lo que nunca se afloja

Lista cerrada. Si al adaptar un test el paquete 1.25.2 NO cumple alguno de estos puntos, NO se usa
`->todo()`, NO se borra ni se debilita la afirmación y NO se toca `vendor/`: se escribe
`.superpowers/minimax/mfa-etapa-2/bloqueo.md` con el test, la salida y el motivo, y se detiene esa
tarea.

1. El secreto TOTP (`users.app_authentication_secret`) se guarda cifrado, está en `$hidden`, no sale
   en `toArray()` ni en JSON y no es asignable en masa.
2. `/mfa/metodos` y `/mfa/respaldo` exigen sesión (sin sesión, al ingreso) Y segundo factor ya
   superado por ESA cuenta: sin la marca, con la marca de otra cuenta, con un `true` o con el
   segundo factor apagado, responden 403. Lo mismo las dos rutas que registran una passkey y el
   componente `MetodosDeVerificacion` montado directo.
3. Las siete rutas del paquete (`mfa.verify`, `mfa.passkey.options`, `mfa.passkey.verify`,
   `mfa.metodos`, `mfa.respaldo`, `mfa.passkey.register.options`, `mfa.passkey.register`) llevan
   `web`, `auth`, `sesion.no.recordada` y la CSP de `PoliticaDelPanel`. La CSP no se ensancha: no se
   agrega ningún origen, ni `frame-ancestors`, ni se toca `app/Support/Csp/`.
4. No se puede quitar el último método que cumple la política (`metodo_minimo`): la baja se rechaza
   y el método sigue registrado.
5. La exención del segundo factor sigue siendo solo para un `PersonalAccessToken` en las rutas de
   la API; un token no abre `/mfa/metodos`, y un `TransientToken` de sesión nunca se exime. No se
   agrega nada a `muni-mfa.exentas`.
6. Los códigos de recuperación se guardan solo como hash.
7. El destino tras «continuar» sale de la sesión (`OfertaDeRespaldo::DESTINO`), nunca del request, y
   el patrullero nunca termina en el panel ni en la consola.
8. Todo lo de la lista de la etapa 1 sigue valiendo: la marca de sesión es el id de la cuenta;
   `/broadcasting/auth` exige el segundo factor salvo el token con habilidad `terreno`; el rescate
   rota la contraseña, corta sesiones, revoca tokens y pide cortar los WebSockets; los topes (5 por
   minuto, 30 por día, 5 fallos por código), literales en `config/muni-mfa.php` y no ajustables
   desde el `.env`; el código de rescate vence a los 5 minutos; el segundo factor persistente en Livewire y `auth` +
   `mfa` en la subida temporal y la previsualización.

Lo único que se puede ajustar en un test de este plan sin bloqueo: nombres de propiedades internas
de los componentes Livewire del paquete (por ejemplo, la propiedad que elige el método), textos
visibles de la pantalla del paquete («Ahora no, continuar», «Agrega un método de respaldo») si la
vista real los escribe distinto, y el orden de las fuentes dentro de una directiva CSP. Cada ajuste
se lista en `reporte.md` con el antes y el después.

## Fuera de alcance

- Capturas (`docs/capturas/`), el manual y los guiones de la demo (`tools/demo/`).
- La suite Playwright completa y las pruebas de la ceremonia de passkey con un autenticador virtual
  (`WebAuthn.addVirtualAuthenticator`): necesitan navegador y van en la etapa 3. De `e2e/` no se
  toca ningún archivo en esta etapa.
- Cambios al paquete `laravel-muni-mfa` y a los demás repos; publicar vistas del paquete
  (`vendor:publish --tag=muni-mfa-views`); `vendor:publish --tag=muni-mfa-migrations`;
  `composer update` o cualquier cambio de dependencias (PHP o Node).
- Una política por rol (`PoliticaDeMfa` propia), `metodo_minimo` distinto de `null`, o exigir un
  método fuerte a algún rol: decisión del municipio, aparte.
- La CSP (`app/Support/Csp/`), `config/muni-mfa.php` y los workflows de `.github/`.
- `resources/js/consola/components/sala/BarraDeSala.tsx` (el enlace dentro de la sala es una decisión
  de diseño pendiente de César) y cualquier pantalla nueva de la consola.
- Ocultar el botón de passkey cuando `APP_URL` es una IP, y quitar métodos al rescatar una cuenta:
  son cambios del paquete `laravel-muni-mfa`.
- `app/Support/Demo/DatosDeDemo.php` y `app/Console/Commands/PruebaDeCargaReverb.php`.
- Reconstruir `public/build` y los assets de Filament en `public/`.
- `git push`, PR, merge, encender `APLICAR_MIGRACIONES`, despliegue y cualquier acción sobre
  producción o sobre la demo.

PLAN_LISTO
