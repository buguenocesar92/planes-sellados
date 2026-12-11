# Plan: internacionalización del núcleo (es-CL base; en, pt-BR, es-419 sin tocar código)

Spec: `docs/superpowers/specs/2026-12-01-mejora-i18n-nucleo-design.md` (inventario §2, decisiones §3, alcance §5-§6).
Entidad Hefesto. Base `origin/develop` a62d497a. Rama `feature/mejoras-nucleo-specs`, worktree `~/ai-worktrees/hefesto-mejoras`.
En el mismo worktree trabajan otros carriles (`mejora-brecha-erp`, `mejora-rendimiento-nucleo`, `mejora-phpstan-baseline`,
`mejora-primer-uso`): no tocar sus carpetas ni sus archivos; commitear siempre con `git commit --only -- <rutas>`.

## Diagnóstico

- **No hay traducción en ninguna parte.** `grep -rlE "__\(" app resources/views` → 0 archivos. `lang/` solo tiene
  `lang/es/{auth,pagination,passwords,validation}.php` del framework (validation: 139 líneas con `=>`) y `lang/vendor/backup/*`.
  No existen `lang/en`, `lang/pt_BR` ni `lang/es_CL`.
- **Locale y zona** (`config/app.php`): `:21` `timezone` = `env('APP_TIMEZONE', 'America/Santiago')` (almacenamiento, no se
  toca), `:23` `locale` = `env('APP_LOCALE', 'es')`, `:25` `fallback_locale` = `env('APP_FALLBACK_LOCALE', 'es')`, `:27` faker
  `es_ES`. `.env.example:5,8,11,12` repite esos valores.
- **Tests que fijan el locale actual** (hay que actualizarlos en la Tarea 1, no son regresión):
  - `tests/Feature/ConfiguracionPresenteTest.php:19` exige `config('app.locale') === 'es'` y `:30-33` el texto
    `env('APP_LOCALE', 'es')` y `APP_LOCALE=es` en `.env.example`;
  - `tests/Feature/Sitio/PortadaTest.php:30` exige `<html lang="es"`.
- **`<html lang>` escrito a mano**: `resources/views/layouts/app.blade.php:2` y `resources/views/components/sitio/layout.blade.php:8`
  (`lang="es"`). `layouts/app.blade.php:6` además trae `$title ?? 'Seguridad'` en duro.
- **Middleware**: grupo `web` en `bootstrap/app.php:60-73` (`prepend` y `append`), grupo `sitio` en `bootstrap/app.php:96`
  y siguientes (sin sesión), panel en `app/Providers/Filament/AdminPanelProvider.php:211-240` (`->middleware([...])`, después de
  `AuthenticateSession` en `:220`). Las peticiones de Livewire (`/livewire/update`) pasan por `web`, no por el middleware del panel.
- **Lo que el panel arma al arrancar** (antes de cualquier middleware) en `AdminPanelProvider.php`: `:72` `->brandName('Administración')`,
  `:119` `->departamento('Panel de administración')`, `:144` «Ayuda» dentro del heredoc `Blade::render`, `:206-207` la credencial ARCOP
  (`etiqueta:`/`ayuda:`). Si se llama `__()` ahí, queda congelado en el locale de arranque: van en closures.
- **Etiquetas estáticas de Filament**: `UserResource.php:37,39,41` (`$navigationGroup`, `$navigationLabel`, `$modelLabel`),
  `SaludDelSistema.php:36,38`, `Respaldos.php:31,33`, y los demás Resources (`ActivityResource.php:21,27`, `HeadlessApiTokenResource.php:32`,
  `OnboardingTourResource.php:37`). Una propiedad estática no puede llamar a `__()`: se reemplazan por `getNavigationLabel()`,
  `getNavigationGroup()`, `getModelLabel()`, `getPluralModelLabel()` y `getTitle()`.
- **Cadenas en duro en alcance**: 264 en 35 archivos por el inventario de la spec §2.2; el escáner de la Tarea 4, corrido el 1-dic
  sobre el árbol actual (fuera de Pest, con un stub de `Finder`), da 113 / 118 / 55 / 9 hallazgos para las Tareas 4 / 5 / 6 / 7. Las grandes: `SaludDelSistema.php` 58,
  `OnboardingTourResource.php` 25 (+ 16 y 8 en sus RelationManagers), `UserResource.php` 20, `HeadlessApiTokenResource.php` 20 (+7 en
  `ListHeadlessApiTokens.php`), `respaldos.blade.php` 14, `verificar-mfa.blade.php` 13, `ActivityResource.php` 13.
- **Formato fijo** (spec §2.3): `ActivityResource.php:52`, `HeadlessApiTokenResource.php:83,84`, `UserResource.php:139`,
  `ProgressRelationManager.php:28` (`->dateTime('d-m-Y …')`/`'d/m/Y H:i'`), `MovimientoReciente.php:67` (`->format('d/m/Y H:i')`),
  `ActividadReciente.php:83` (`translatedFormat('D j')`), `actividad-reciente.blade.php:15` (`number_format(..., ',', '.')`) y
  `:59,79` (`translatedFormat('l j \d\e F')`). `app/Helpers/RutHelper.php:43` **se queda** (el RUT es chileno).
- **Mensajes al usuario fuera de Filament**: `app/Http/Middleware/AcotarVidaDeSesion.php:96`, `EnsureVpnOrTunnelAccess.php:85,123`,
  `app/Rules/RutValido.php:17`, `app/Livewire/VerificarMfa.php:192,261` (+4 más), asuntos de `app/Notifications/Auth/*.php`
  (`MfaCodeNotification.php:21` `'Tu código de verificación · '.config('app.name')`, `BienvenidaUsuarioNotification.php:17`
  `'Tu cuenta en '.config('app.name')`).
- **APIs reales verificadas** (Laravel 13.44 y Filament 5 de un vendor local, más context7):
  - `Illuminate\Support\Number::useLocale()`, `useCurrency()`, `defaultLocale()`, `defaultCurrency()` (`Number.php:437-468`);
  - `Application::setLocale()` escribe `config('app.locale')` y dispara `LocaleUpdated`, que Carbon escucha
    (`nesbot/carbon/src/Carbon/Laravel/ServiceProvider.php:66`). Por eso el resolutor **no** lee `app.locale` sino
    `regional.locale`: si leyera `app.locale`, bajo Octane la preferencia de un usuario quedaría pegada a la petición siguiente;
  - `Filament\Support\Facades\FilamentTimezone::set()/get()`; `TextColumn::isoDate()/isoDateTime(format, timezone)`;
  - `NotificationFake::assertSentTo` pasa `($notification, $channels, $notifiable, $locale)`; `NotificationSender` usa
    `HasLocalePreference::preferredLocale()`.
- **ICU 74.2 local** (la imagen Docker puede traer otra versión, por eso los tests normalizan espacios duros y no fijan negativos):
  `es_CL@currency=CLP` → `$1.234.567` y `FRACTION_DIGITS` 0; `en@currency=USD` (123456 7/100) → `$12,345.67`;
  `pt_BR@currency=BRL` → `R$ 12.345,67` (con U+00A0); `es_419@currency=USD` → `USD 12,345.67`. `format(PHP_INT_MAX, TYPE_INT64)` con CLP
  → `$9.223.372.036.854.775.807`, exacto.
- **Carbon** `isoFormat` (2026-12-01 15:30 America/Santiago): `es_CL`/`es`/`es_419` `L LT` → `01/12/2026 15:30`, `LL` → `1 de diciembre de 2026`;
  `en` → `12/01/2026 3:30 PM` y `December 1, 2026`; `pt_BR` → `01/12/2026 15:30` y `1 de dezembro de 2026`. Santiago el 1-dic está en UTC-3.
- **Base de datos de tests**: `phpunit.xml:31` fuerza `DB_DATABASE=sistema_test`; en local se verifica con SQLite en memoria
  (`DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`). La migración nueva tiene que ser portable (MariaDB, Postgres, SQLite).
- `tests/` no lo analiza PHPStan (`phpstan.neon:27`); `app/` sí, a nivel 8.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: la precedencia usuario → tenant → configuración son tres `??` y el formato por locale lo resuelve ICU, sin `match` propio.
- **Chain of Responsibility**, revisada con `claude-arquitecto.sh patron chain-of-responsibility`. La regla de conveniencia dice:
  «Conveniente cuando la complejidad ciclomática supera las 10 ramas: reemplaza los condicionales por polimorfismo (handlers o cadena de
  responsabilidad).» `ResolutorRegional` tiene 3 fuentes por campo y ninguna rama de negocio: no llega al umbral.
- **Strategy**, revisada con `claude-arquitecto.sh patron strategy`. La regla dice: «Conveniente cuando un switch/match evalúa tipos o
  estados con 3 o más ramas, o hay un mapa de reglas de negocio con 3+ entradas. Con 2 ramas no conviene: un if basta.» `Formato` no
  tiene un `match` por locale ni por moneda: los decimales y separadores salen de `NumberFormatter`. No aplica.
- `PreferenciaRegionalDelTenant` es una interfaz de extensión (el módulo `comun` la enlazará), no un patrón; `ConfiguracionRegional` es
  un objeto de valor.

## Global

- Clases nuevas en `app/Support/Regional/` (namespace `App\Support\Regional`) y `app/Http/Middleware/AplicarConfiguracionRegional.php`.
- Catálogos: `lang/es/*.php` es el maestro; `lang/en/*.php` y `lang/pt_BR/*.php` con **las mismas claves y marcadores**;
  `lang/es_CL/chile.php` es el único archivo de `es_CL`; **no** se crea `lang/es_419`. Claves en `snake_case` con puntos.
- Grupos y claves que los tests nombran (el resto de las claves de cada grupo las decide el constructor con ese mismo estilo):

| Clave | es | en | pt_BR |
|---|---|---|---|
| `panel.grupos.administracion` | Administración | Administration | Administração |
| `panel.marca` | Administración | Administration | Administração |
| `panel.departamento` | Panel de administración | Administration panel | Painel de administração |
| `panel.ayuda` | Ayuda | Help | Ajuda |
| `usuarios.navegacion.etiqueta` | Usuarios | Users | Usuários |
| `usuarios.modelo.singular` / `.plural` | usuario / usuarios | user / users | usuário / usuários |
| `actividad.navegacion.etiqueta` | Auditoría | Audit log | Auditoria |
| `tokens.navegacion.etiqueta` | Tokens Headless API | Headless API tokens | Tokens da Headless API |
| `onboarding.navegacion.etiqueta` | Onboarding | Onboarding | Onboarding |
| `salud.navegacion.etiqueta` | Salud del sistema | System health | Saúde do sistema |
| `respaldos.navegacion.etiqueta` | Respaldos | Backups | Cópias de segurança |
| `correos.mfa.asunto` | Tu código de verificación · :app | Your verification code · :app | Seu código de verificação · :app |
| `correos.bienvenida.asunto` | Tu cuenta en :app | Your account at :app | Sua conta em :app |
| `sitio.saltar_al_contenido` | Saltar al contenido | Skip to content | Pular para o conteúdo |
| `validation.required` | El campo :attribute es obligatorio. | The :attribute field is required. | O campo :attribute é obrigatório. |

- `lang/es_CL/chile.php` tiene exactamente dos claves: `aviso_datos_personales` = «Los datos personales que se entregan en este sistema
  se tratan según la Ley 21.719, solo para el trámite que los pide.» (texto actual de `components/sitio/pie.blade.php:25`) y
  `rut_invalido` = «El campo :attribute no es un RUT/RUN válido.» (texto actual de `RutValido.php:17`). Se leen siempre con
  `__('chile.<clave>', [], 'es_CL')`.
- El texto en español **no cambia**: cada cadena migrada pasa tal cual a `lang/es`. Los tests existentes que afirman textos en español
  tienen que seguir verdes sin tocarlos (salvo los dos de §Diagnóstico).
- Lo que se **persiste** (descripciones de `activity()->log(...)`, logs) no se traduce: el escáner salta `log`, `logger` y los métodos de
  `Log::`. Nada de escapes por comentario; la lista `EscanerDeCadenas::PERMITIDAS` es solo para marcas y nombres propios: no se le
  agregan frases en español para pasar el test.
- PHPStan nivel 8 sin baseline nuevo ni `@phpstan-ignore`. Commits en español, `git commit --only -- <rutas>`, sin atribución a IA.
- Carga: todo lo pesado (composer, pest, phpstan) por `~/bin/carga-segura`. No subir `CARGA_MAX_TRABAJOS`/`CARGA_MAX_HOLGADO`.
  Nunca `pkill -f`/`pgrep -f`. Nada de docker en local. Si falta `vendor/`, comprobar que no haya otro `composer` en este worktree
  y correr `~/bin/carga-segura mejoras-composer -- composer install --no-interaction --no-progress` (no cuenta como tarea).
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Prefijo de los comandos de Pest locales: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`.
- Tests nuevos en `tests/Feature/I18n/` (Pest los toma por `tests/Pest.php:16`, `->in('Feature', ...)`); la clase de apoyo
  `tests/Feature/I18n/EscanerDeCadenas.php` (namespace `Tests\Feature\I18n`) se autocarga por `autoload-dev` `Tests\\`.
- **Estado del rojo: sin confirmar.** El 1-dic, por orden de César (seguridad-graneros con prioridad hasta ~22:15), no se corrió Pest ni
  composer en este carril y `vendor/` todavía no existía. Antes de sellar hay que correr los seis pasos `--rojo` y ver cada uno fallar
  por la razón esperada (clase o archivo inexistente, catálogos ausentes, cadenas encontradas).
- **Rojo y `vendor/` (crítica Opus).** El constructor corre primero `composer install` por `~/bin/carga-segura mejoras-composer -- composer install --no-interaction --no-progress`.
  Cada paso `--rojo` debe fallar por la razón declarada en su tarea; si falla por otra (autoload roto, `vendor/` incompleto, error de sintaxis
  del propio test), no se sigue: se escribe en `bloqueo.md` y se reporta.

## Tarea 1 — Configuración regional por usuario, tenant y proyecto

**Archivos:**
- `config/regional.php`:
```php
return [
    // Locale del proyecto. NO es `app.locale`: ese lo pisa App::setLocale en cada petición (ver el plan, §Diagnóstico).
    'locale' => env('APP_LOCALE', 'es_CL'),
    'soportados' => ['es_CL', 'es_419', 'en', 'pt_BR'],
    // Zona de PRESENTACIÓN. El almacenamiento sigue en app.timezone.
    'zona' => env('REGIONAL_ZONA', env('APP_TIMEZONE', 'America/Santiago')),
    'moneda' => env('REGIONAL_MONEDA', 'CLP'),
    'monedas' => ['CLP', 'USD', 'EUR', 'BRL', 'ARS', 'PEN', 'COP', 'MXN', 'UYU'],
];
```
- `config/app.php:23` → `env('APP_LOCALE', 'es_CL')`; `:25` queda `env('APP_FALLBACK_LOCALE', 'es')`. `.env.example`: `APP_LOCALE=es_CL`
  y dos líneas nuevas `REGIONAL_ZONA=America/Santiago` y `REGIONAL_MONEDA=CLP` con un comentario de una línea cada una (nunca una
  línea vacía: `env()` devolvería `''` y no caería al valor por omisión).
- `app/Support/Regional/ConfiguracionRegional.php`: `final readonly class` con `public string $locale`, `public string $zona`,
  `public string $moneda` y `langHtml(): string` = `str_replace('_', '-', $this->locale)`.
- `app/Support/Regional/PreferenciaRegionalDelTenant.php`: interface, `regional(): array` con docblock
  `@return array{locale?: string|null, zona?: string|null, moneda?: string|null}`.
- `app/Support/Regional/ResolutorRegional.php`: `resolver(?Authenticatable $usuario = null): ConfiguracionRegional`.
  - locale: `users.locale` válido ?? locale del tenant válido ?? `config('regional.locale')` válido ?? `'es_CL'`;
  - zona: `users.timezone` válida ?? zona del tenant válida ?? `config('regional.zona')` válida ?? `config('app.timezone')`;
  - moneda: moneda del tenant válida ?? `config('regional.moneda')` válida ?? `'CLP'` (el usuario no elige moneda);
  - válido = `in_array(..., config('regional.soportados'), true)`, `in_array(..., \DateTimeZone::listIdentifiers(), true)`,
    `in_array(..., config('regional.monedas'), true)`. El tenant se lee solo si `app()->bound(PreferenciaRegionalDelTenant::class)`.
  - El usuario se lee con `$usuario instanceof \App\Models\User` y sus atributos `locale`/`timezone`.
- `app/Support/Regional/AplicadorRegional.php`: `aplicar(ConfiguracionRegional $c): void` llama, en este orden, `app()->setLocale($c->locale)`,
  `\Carbon\Carbon::setLocale($c->locale)`, `Number::useLocale($c->locale)`, `Number::useCurrency($c->moneda)`, `FilamentTimezone::set($c->zona)`.
- `app/Http/Middleware/AplicarConfiguracionRegional.php`: `handle(Request $request, Closure $next, string $modo = 'con-usuario')`. Con
  `'con-usuario'` resuelve con `$request->user()`; con `'sin-usuario'` resuelve con `resolver(null)` (nunca toca la sesión ni la
  autenticación). Aplica **en cada petición** (también sin usuario: así una petición anónima borra lo que dejó la anterior bajo Octane).
- Registro del middleware (Octane: ningún grupo de rutas puede quedar sin él, o heredaría el locale de la petición anterior del worker):
  - `bootstrap/app.php` en `$middleware->web(append: [...])` (al final), modo por omisión;
  - `bootstrap/app.php:26-35` (bloque de `withRouting`/middleware): `$middleware->api(append: [AplicarConfiguracionRegional::class.':sin-usuario'])`
    (la API no tiene sesión; el idioma es el del proyecto). Se descarta el listener de `RequestReceived` de Octane: un solo mecanismo;
  - grupo `sitio` (antes de `cache.headers`, que sigue último): `AplicarConfiguracionRegional::class.':sin-usuario'`. El sitio se
    cachea públicamente (`cache.headers`): si leyera al usuario, un usuario con `pt_BR` dejaría su idioma en la caché de todos;
  - `AdminPanelProvider.php` en `->middleware([...])` justo después de `AuthenticateSession::class` (modo por omisión).
- `AppServiceProvider::boot()`: `app(AplicadorRegional::class)->aplicar(app(ResolutorRegional::class)->resolver())` para cola y consola.
- Migración `database/migrations/2026_12_01_120000_agregar_preferencias_regionales_a_users.php`: `string('locale', 12)->nullable()` y
  `string('timezone', 64)->nullable()`; `down()` las quita. Sin `->after()`.
- `app/Models/User.php`: `@property string|null $locale` y `@property string|null $timezone` en el docblock; **no** van a `$fillable`;
  implementa `Illuminate\Contracts\Translation\HasLocalePreference` con `preferredLocale(): ?string` que devuelve `$this->locale` solo si
  está en `config('regional.soportados')`, si no `null`.
- `<html lang="{{ str_replace('_', '-', app()->getLocale()) }}">` en `resources/views/layouts/app.blade.php:2` y
  `resources/views/components/sitio/layout.blade.php:8`.
- Actualizar `tests/Feature/ConfiguracionPresenteTest.php:19,30,32` (`'es_CL'`, `env('APP_LOCALE', 'es_CL')`, `APP_LOCALE=es_CL`; el
  fallback `es` no cambia) y `tests/Feature/Sitio/PortadaTest.php:30` (`<html lang="es-CL"`).

### Test de aceptación — `tests/Feature/I18n/ConfiguracionRegionalTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Regional\ConfiguracionRegional;
use App\Support\Regional\PreferenciaRegionalDelTenant;
use App\Support\Regional\ResolutorRegional;
use Carbon\Carbon;
use Filament\Support\Facades\FilamentTimezone;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Number;
use Livewire\Livewire;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

beforeEach(function () {
    Livewire::flushState();
    config([
        'regional.locale' => 'es_CL',
        'regional.zona' => 'America/Santiago',
        'regional.moneda' => 'CLP',
    ]);
    $estado = fn () => response()->json([
        'app' => app()->getLocale(),
        'carbon' => Carbon::getLocale(),
        'number' => Number::defaultLocale(),
        'moneda' => Number::defaultCurrency(),
        'zona' => FilamentTimezone::get(),
    ]);
    Route::middleware('web')->get('/_prueba-regional', $estado);
    Route::middleware('api')->get('/_prueba-regional-api', $estado);
});

function tenantRegionalDePrueba(array $valores): void
{
    app()->instance(PreferenciaRegionalDelTenant::class, new class($valores) implements PreferenciaRegionalDelTenant
    {
        public function __construct(private array $valores) {}

        public function regional(): array
        {
            return $this->valores;
        }
    });
}

it('sin usuario ni tenant usa la configuración del proyecto', function () {
    $r = app(ResolutorRegional::class)->resolver();

    expect($r)->toBeInstanceOf(ConfiguracionRegional::class)
        ->and([$r->locale, $r->zona, $r->moneda, $r->langHtml()])
        ->toBe(['es_CL', 'America/Santiago', 'CLP', 'es-CL']);
});

it('el usuario manda sobre el tenant y el tenant sobre el proyecto; la moneda no la elige el usuario', function () {
    tenantRegionalDePrueba(['locale' => 'es_419', 'zona' => 'America/Lima', 'moneda' => 'PEN']);
    $sinPreferencia = User::factory()->create();
    $conPreferencia = User::factory()->create();
    $conPreferencia->forceFill(['locale' => 'pt_BR', 'timezone' => 'America/Sao_Paulo'])->save();

    $t = app(ResolutorRegional::class)->resolver($sinPreferencia);
    $u = app(ResolutorRegional::class)->resolver($conPreferencia->fresh());

    expect([$t->locale, $t->zona, $t->moneda])->toBe(['es_419', 'America/Lima', 'PEN'])
        ->and([$u->locale, $u->zona, $u->moneda])->toBe(['pt_BR', 'America/Sao_Paulo', 'PEN']);
});

it('ignora valores fuera de las listas blancas', function () {
    tenantRegionalDePrueba(['locale' => 'fr_FR', 'zona' => 'Marte/Olimpo', 'moneda' => 'XXX']);
    $u = User::factory()->create();
    $u->forceFill(['locale' => '../../etc', 'timezone' => 'No/Existe'])->save();

    $r = app(ResolutorRegional::class)->resolver($u->fresh());

    expect([$r->locale, $r->zona, $r->moneda])->toBe(['es_CL', 'America/Santiago', 'CLP']);
});

it('las preferencias no se asignan en masa y preferredLocale solo devuelve un locale soportado', function () {
    $u = User::factory()->create();
    $u->fill(['locale' => 'en', 'timezone' => 'UTC']);
    expect($u->locale)->toBeNull()->and($u->timezone)->toBeNull()
        ->and($u->preferredLocale())->toBeNull();

    $u->forceFill(['locale' => 'pt_BR'])->save();
    expect($u->fresh()->preferredLocale())->toBe('pt_BR');

    $u->forceFill(['locale' => 'xx'])->save();
    expect($u->fresh()->preferredLocale())->toBeNull();
});

it('el middleware aplica locale, Carbon, Number y zona del usuario en la petición', function () {
    $u = User::factory()->create();
    $u->forceFill(['locale' => 'pt_BR', 'timezone' => 'America/Sao_Paulo'])->save();

    $this->actingAs($u->fresh())->get('/_prueba-regional')->assertExactJson([
        'app' => 'pt_BR',
        'carbon' => 'pt_BR',
        'number' => 'pt_BR',
        'moneda' => 'CLP',
        'zona' => 'America/Sao_Paulo',
    ]);
});

it('una petición con preferencia no contamina la siguiente (Octane)', function () {
    $u = User::factory()->create();
    $u->forceFill(['locale' => 'en', 'timezone' => 'UTC'])->save();

    $this->actingAs($u->fresh())->get('/_prueba-regional')->assertJson(['app' => 'en', 'zona' => 'UTC']);
    app('auth')->forgetGuards();

    $this->get('/_prueba-regional')->assertExactJson([
        'app' => 'es_CL',
        'carbon' => 'es_CL',
        'number' => 'es_CL',
        'moneda' => 'CLP',
        'zona' => 'America/Santiago',
    ]);
});

it('una petición web con preferencia no contamina a la siguiente petición de la API (Octane)', function () {
    $u = User::factory()->create();
    $u->forceFill(['locale' => 'pt_BR', 'timezone' => 'America/Sao_Paulo'])->save();

    $this->actingAs($u->fresh())->get('/_prueba-regional')->assertJson(['app' => 'pt_BR']);
    app('auth')->forgetGuards();

    $this->getJson('/_prueba-regional-api')->assertExactJson([
        'app' => 'es_CL',
        'carbon' => 'es_CL',
        'number' => 'es_CL',
        'moneda' => 'CLP',
        'zona' => 'America/Santiago',
    ]);
    expect(app()->getLocale())->toBe('es_CL')->and(Number::defaultLocale())->toBe('es_CL');
});

it('el panel aplica el middleware: el html sale en el idioma del usuario', function () {
    // Mismas exenciones que tests/Feature/AccesoPanelesTest.php: phpunit.xml:30 fija HEFESTO_ADMIN_VPN_ONLY=false (sin VPN)
    // y la sesión marca el segundo factor como verificado.
    $this->withSession(['auth.two_factor_verified' => true]);
    $u = User::factory()->create();
    $u->assignRole(Role::create(['name' => 'super_admin', 'guard_name' => 'web']));
    $u->forceFill(['locale' => 'pt_BR'])->save();

    $this->actingAs($u->fresh())->get('/admin')->assertOk()->assertSee('<html lang="pt-BR"', false);
});

it('el sitio público ignora al usuario autenticado: usa el idioma del proyecto (caché pública)', function () {
    config(['regional.locale' => 'es_CL']);
    $u = User::factory()->create();
    $u->forceFill(['locale' => 'pt_BR'])->save();

    $this->actingAs($u->fresh())->get('/')->assertOk()->assertSee('<html lang="es-CL"', false);
});

it('el html de la portada declara el idioma del proyecto', function (string $locale, string $lang) {
    config(['regional.locale' => $locale]);

    $this->get('/')->assertOk()->assertSee('<html lang="'.$lang.'"', false);
})->with([
    ['es_CL', 'es-CL'],
    ['en', 'en'],
    ['pt_BR', 'pt-BR'],
]);
```

### Pasos

1. Rojo (sin confirmar el 1-dic): `bash $S/verificar.sh mejora-i18n-nucleo 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/I18n/ConfiguracionRegionalTest.php'`
2. Implementar los archivos de la tarea.
3. Verde: `bash $S/verificar.sh mejora-i18n-nucleo 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/I18n/ConfiguracionRegionalTest.php'`
4. Regresión de lo tocado: `bash $S/verificar.sh mejora-i18n-nucleo 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/ConfiguracionPresenteTest.php tests/Feature/EnvExampleCompletoTest.php tests/Feature/Sitio tests/Feature/CabecerasSeguridadPanelTest.php tests/Feature/AccesoPanelesTest.php'`
5. PHPStan completo: `bash $S/verificar.sh mejora-i18n-nucleo 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
6. `bash $S/verificar.sh mejora-i18n-nucleo 1 './vendor/bin/pint --test app/Support/Regional app/Http/Middleware/AplicarConfiguracionRegional.php app/Models/User.php config/regional.php tests/Feature/I18n'`
7. Commit: `feat(i18n): locale, zona y moneda por usuario, tenant y proyecto, aplicados en cada petición`.

## Tarea 2 — Formato de dinero, números y fechas con ICU

**Archivos:**
- `app/Support/Regional/Formato.php`, clase `final` con métodos estáticos:
  - `dinero(int $menor, ?string $moneda = null, ?string $locale = null): string`. Moneda por omisión `Number::defaultCurrency()`, locale
    por omisión `app()->getLocale()`. Moneda fuera de `config('regional.monedas')` → `\InvalidArgumentException`. Usa
    `new \NumberFormatter("{$locale}@currency={$moneda}", \NumberFormatter::CURRENCY)`; los decimales salen de
    `getAttribute(\NumberFormatter::FRACTION_DIGITS)`. Con 0 decimales formatea el entero con `\NumberFormatter::TYPE_INT64` (exacto
    hasta `PHP_INT_MAX`); con decimales, si `abs($menor) > intdiv(2 ** 53, 10 ** $decimales)` lanza `\OverflowException` (el cociente
    `$menor / 10 ** $decimales` es un float y pierde precisión pasado ese tope), si no formatea `$menor / 10 ** $decimales`.
    `$menor` es siempre la unidad menor: para CLP el peso, para USD/BRL el centavo. Si ICU devuelve `false`, `\RuntimeException`.
  - `numero(int|float $valor, int $decimales = 0, ?string $locale = null): string` con `\NumberFormatter::DECIMAL`, mínimo y máximo de
    decimales iguales a `$decimales`; un `int` con 0 decimales va por `TYPE_INT64`.
  - `fecha(CarbonInterface $momento, string $formato = 'LL', ?string $locale = null, ?string $zona = null): string` =
    `$momento->copy()->setTimezone($zona ?? FilamentTimezone::get())->locale($locale ?? app()->getLocale())->isoFormat($formato)`.
    No muta el original.
  - `fechaHora(CarbonInterface $momento, ?string $locale = null, ?string $zona = null): string` = `fecha($momento, 'L LT', ...)`.
- Reemplazos en el panel:
  - `ActivityResource.php:52`, `HeadlessApiTokenResource.php:83,84`, `ProgressRelationManager.php:28` → `->isoDateTime('L LT')`;
    `UserResource.php:139` → `->isoDate('L')`;
  - `MovimientoReciente.php:67` → `Formato::fechaHora($registro->created_at)` (respetando el `?->` actual);
  - `ActividadReciente.php:79-83` → `Formato::fecha($fecha, 'ddd D', zona: config('app.timezone'))`: los días del gráfico son días de
    calendario de `app.timezone` (`$desde` y `DATE(created_at)` se calculan ahí); convertirlos a la zona del usuario movería la etiqueta un día;
  - `actividad-reciente.blade.php:15` → `Formato::numero($this->total)` (el texto que lo rodea se migra en la Tarea 5);
    `:59,79` → `Formato::fecha($dia['fecha'], 'dddd LL', zona: config('app.timezone'))` (mismo motivo).

### Test de aceptación — `tests/Feature/I18n/FormatoTest.php`

```php
<?php

declare(strict_types=1);

use App\Support\Regional\Formato;
use Carbon\Carbon;
use Filament\Support\Facades\FilamentTimezone;
use Illuminate\Support\Number;
use Symfony\Component\Finder\Finder;

function i18nSinEspaciosDuros(string $texto): string
{
    return str_replace(["\u{00A0}", "\u{202F}"], ' ', $texto);
}

it('formatea dinero en unidades menores según moneda y locale', function (int $menor, string $moneda, string $locale, string $esperado) {
    expect(i18nSinEspaciosDuros(Formato::dinero($menor, $moneda, $locale)))->toBe($esperado);
})->with([
    'CLP en es_CL' => [1234567, 'CLP', 'es_CL', '$1.234.567'],
    'USD en en' => [1234567, 'USD', 'en', '$12,345.67'],
    'BRL en pt_BR' => [1234567, 'BRL', 'pt_BR', 'R$ 12.345,67'],
]);

it('en es_419 agrupa con coma y muestra la moneda', function () {
    $texto = i18nSinEspaciosDuros(Formato::dinero(1234567, 'USD', 'es_419'));

    expect($texto)->toContain('12,345.67')->and($texto)->toContain('US');
});

it('un monto negativo conserva signo y cifras', function () {
    $texto = Formato::dinero(-1500, 'CLP', 'es_CL');

    expect($texto)->toContain('-')->and($texto)->toContain('1.500');
});

it('los pesos chilenos son exactos hasta el máximo de un bigint', function () {
    expect(Formato::dinero(PHP_INT_MAX, 'CLP', 'es_CL'))->toBe('$9.223.372.036.854.775.807');
});

it('con decimales no pierde precisión en silencio', function () {
    Formato::dinero(intdiv(2 ** 53, 100) + 1, 'USD', 'en');
})->throws(OverflowException::class);

it('con decimales acepta el máximo exacto', function () {
    expect(Formato::dinero(intdiv(2 ** 53, 100), 'USD', 'en'))->toStartWith('$');
});

it('las etiquetas de día del gráfico no se corren por la zona del usuario', function () {
    config(['app.timezone' => 'America/Santiago']);
    FilamentTimezone::set('America/Lima'); // Lima va 2 h detrás de Santiago en diciembre: medianoche de Santiago sería el día anterior
    $dia = Carbon::parse('2026-12-01 00:00:00', 'America/Santiago');

    $conZonaDelProyecto = Formato::fecha($dia, 'ddd D', 'es_CL', config('app.timezone'));
    $conZonaDelUsuario = Formato::fecha($dia, 'ddd D', 'es_CL');

    expect($conZonaDelProyecto)->toEndWith(' 1')->and($conZonaDelUsuario)->toEndWith(' 30');
    foreach ([app_path('Filament/Widgets/ActividadReciente.php'), resource_path('views/filament/widgets/actividad-reciente.blade.php')] as $archivo) {
        expect(file_get_contents($archivo))->toContain("zona: config('app.timezone')");
    }
});

it('rechaza monedas fuera de la lista', function (string $moneda) {
    Formato::dinero(100, $moneda, 'es_CL');
})->with(['XXX', 'clp', ''])->throws(InvalidArgumentException::class);

it('sin argumentos usa la moneda y el locale de la petición', function () {
    app()->setLocale('es_CL');
    Number::useCurrency('CLP');

    expect(Formato::dinero(1500))->toBe('$1.500');
});

it('formatea números con los separadores del locale', function () {
    expect(Formato::numero(1284, 0, 'es_CL'))->toBe('1.284')
        ->and(Formato::numero(1284, 0, 'en'))->toBe('1,284')
        ->and(Formato::numero(1234.5, 2, 'pt_BR'))->toBe('1.234,50')
        ->and(Formato::numero(PHP_INT_MAX, 0, 'es_CL'))->toBe('9.223.372.036.854.775.807');
});

it('formatea fechas con isoFormat por locale y zona sin mutar el original', function () {
    $momento = Carbon::parse('2026-12-01 15:30:00', 'America/Santiago');

    expect(Formato::fecha($momento, 'LL', 'es_CL', 'America/Santiago'))->toBe('1 de diciembre de 2026')
        ->and(Formato::fecha($momento, 'LL', 'en', 'America/Santiago'))->toBe('December 1, 2026')
        ->and(Formato::fecha($momento, 'LL', 'pt_BR', 'America/Santiago'))->toBe('1 de dezembro de 2026')
        ->and(Formato::fechaHora($momento, 'es_CL', 'America/Santiago'))->toBe('01/12/2026 15:30')
        ->and(Formato::fechaHora($momento, 'en', 'America/Santiago'))->toBe('12/01/2026 3:30 PM')
        ->and(Formato::fechaHora($momento, 'es_CL', 'UTC'))->toBe('01/12/2026 18:30')
        ->and(Formato::fechaHora($momento, 'es_419', 'America/Lima'))->toBe('01/12/2026 13:30')
        ->and($momento->timezone->getName())->toBe('America/Santiago')
        ->and($momento->format('H:i'))->toBe('15:30');
});

it('el panel no formatea fechas ni números con patrones fijos', function () {
    $prohibido = '/->dateTime\(\s*[\'"]|->date\(\s*[\'"]|->format\(\s*[\'"][dDjlmnMY]|number_format\(|translatedFormat\(/';
    $hallazgos = [];
    $archivos = Finder::create()->files()
        ->in([app_path('Filament'), resource_path('views/filament')])
        ->name('*.php')
        ->notName('componentes.blade.php');

    foreach ($archivos as $archivo) {
        foreach (file($archivo->getRealPath()) ?: [] as $n => $linea) {
            if (preg_match($prohibido, $linea) === 1) {
                $hallazgos[] = $archivo->getRelativePathname().':'.($n + 1);
            }
        }
    }

    expect($hallazgos)->toBe([]);
});
```

### Pasos

Rojo (sin confirmar), verde, PHPStan completo y Pint como en la Tarea 1, con `verificar.sh mejora-i18n-nucleo 2` sobre
`tests/Feature/I18n/FormatoTest.php`. Regresión: `bash $S/verificar.sh mejora-i18n-nucleo 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/WidgetActividadTest.php tests/Feature/EscritorioTest.php tests/Feature/UserResourceEliminacionTest.php'`.
Commit: `feat(i18n): dinero, números y fechas con ICU según locale, moneda y zona`.

## Tarea 3 — Catálogos con paridad y textos legales en es_CL

**Archivos:**
- `lang/en/{auth,pagination,passwords,validation}.php`: `php artisan lang:publish` (los de fábrica de Laravel 13 en inglés).
- `lang/es/*.php`: se completan con las claves que tenga `lang/en` y le falten (mismo orden); los textos que ya están no cambian.
- `lang/pt_BR/{auth,pagination,passwords,validation}.php`: traducción completa, con las mismas claves y marcadores que `lang/es`.
  `validation.attributes` y `validation.custom` son por idioma y la paridad no los exige.
- `lang/es_CL/chile.php` con las dos claves de §Global.
- `app/Rules/RutValido.php:17` → `$fail(__('chile.rut_invalido', [], 'es_CL'))`.
- `resources/views/components/sitio/pie.blade.php:25` → `{{ __('chile.aviso_datos_personales', [], 'es_CL') }}` y el `<p>` con
  `lang="es-CL"` (WCAG 3.1.2: el idioma de una parte que difiere del de la página).

### Test de aceptación — `tests/Feature/I18n/ParidadDeCatalogosTest.php`

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Arr;

/** @return list<string> */
function i18nGruposMaestros(): array
{
    $grupos = array_map(fn (string $f): string => basename($f, '.php'), glob(lang_path('es/*.php')) ?: []);
    sort($grupos);

    return $grupos;
}

/** @return array<string, string> */
function i18nClavesDe(string $locale, string $grupo): array
{
    $ruta = lang_path("{$locale}/{$grupo}.php");
    if (! is_file($ruta)) {
        return [];
    }
    $datos = require $ruta;
    $planas = array_filter(Arr::dot(is_array($datos) ? $datos : []), 'is_string');

    return array_filter(
        $planas,
        fn (string $clave): bool => ! ($grupo === 'validation' && preg_match('/^(attributes|custom)\./', $clave) === 1),
        ARRAY_FILTER_USE_KEY,
    );
}

/** @return list<string> */
function i18nMarcadores(string $texto): array
{
    preg_match_all('/:[a-zA-Z_]+/', $texto, $m);
    $marcadores = array_values(array_unique($m[0]));
    sort($marcadores);

    return $marcadores;
}

it('en y pt_BR traen los mismos archivos que es', function () {
    expect(i18nGruposMaestros())->not->toBeEmpty();

    foreach (['en', 'pt_BR'] as $locale) {
        $otros = array_map(fn (string $f): string => basename($f, '.php'), glob(lang_path("{$locale}/*.php")) ?: []);
        sort($otros);
        expect($otros)->toBe(i18nGruposMaestros(), "lang/{$locale} no calza con lang/es");
    }
});

it('cada grupo tiene las mismas claves, sin vacíos y con los mismos marcadores en es, en y pt_BR', function () {
    foreach (i18nGruposMaestros() as $grupo) {
        $maestro = i18nClavesDe('es', $grupo);
        foreach (['en', 'pt_BR'] as $locale) {
            $otro = i18nClavesDe($locale, $grupo);
            expect([
                'faltan' => array_values(array_diff(array_keys($maestro), array_keys($otro))),
                'sobran' => array_values(array_diff(array_keys($otro), array_keys($maestro))),
            ])->toBe(['faltan' => [], 'sobran' => []], "{$locale}/{$grupo}.php");

            foreach ($maestro as $clave => $texto) {
                expect(trim($otro[$clave]))->not->toBe('', "{$locale}/{$grupo}.{$clave} vacío")
                    ->and(i18nMarcadores($otro[$clave]))->toBe(i18nMarcadores($texto), "{$locale}/{$grupo}.{$clave} cambió sus marcadores");
            }
        }
    }
});

it('es_CL solo trae los textos legales chilenos y es_419 no tiene carpeta propia', function () {
    $archivos = array_map('basename', glob(lang_path('es_CL/*')) ?: []);

    expect($archivos)->toBe(['chile.php'])
        ->and(array_keys(require lang_path('es_CL/chile.php')))->toEqualCanonicalizing(['aviso_datos_personales', 'rut_invalido'])
        ->and(is_dir(lang_path('es_419')))->toBeFalse();

    foreach (['es', 'en', 'pt_BR'] as $locale) {
        expect(is_file(lang_path("{$locale}/chile.php")))->toBeFalse("chile.php no va en lang/{$locale}");
    }
});

it('es_CL y es_419 caen a es; en y pt_BR traen lo suyo', function (string $locale, string $esperado) {
    expect(config('app.fallback_locale'))->toBe('es');
    app()->setLocale($locale);

    expect(__('validation.required', ['attribute' => 'nombre']))->toBe($esperado);
})->with([
    ['es_CL', 'El campo nombre es obligatorio.'],
    ['es_419', 'El campo nombre es obligatorio.'],
    ['en', 'The nombre field is required.'],
    ['pt_BR', 'O campo nombre é obrigatório.'],
]);

it('los textos legales chilenos se leen en es_CL aunque la petición esté en otro idioma', function () {
    app()->setLocale('pt_BR');

    expect(__('chile.aviso_datos_personales', [], 'es_CL'))
        ->toBe('Los datos personales que se entregan en este sistema se tratan según la Ley 21.719, solo para el trámite que los pide.');

    $v = validator(['rut' => '11.111.111-2'], ['rut' => [new App\Rules\RutValido]]);
    expect($v->errors()->first('rut'))->toBe('El campo rut no es un RUT/RUN válido.');
});
```

### Pasos

Rojo (sin confirmar), verde, PHPStan completo y Pint como en la Tarea 1, con `verificar.sh mejora-i18n-nucleo 3` sobre
`tests/Feature/I18n/ParidadDeCatalogosTest.php`. Regresión: `bash $S/verificar.sh mejora-i18n-nucleo 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Unit/RutValidoTest.php tests/Feature/Sitio'`.
Commit: `feat(i18n): catálogos en, pt_BR y es con paridad comprobada; textos legales chilenos fijos en es_CL`.

## Tarea 4 — Filament Resources

**Archivos:**
- `tests/Feature/I18n/EscanerDeCadenas.php` (apoyo de test, completo abajo).
- `app/Filament/Resources/{UserResource,ActivityResource,HeadlessApiTokenResource,OnboardingTourResource}.php` y todo lo que cuelga de
  `app/Filament/Resources/**` (Pages, RelationManagers): cada texto de interfaz a `__('<grupo>.<clave>')` en los grupos `usuarios`,
  `actividad`, `tokens`, `onboarding` y `panel` (grupo de navegación). Las propiedades estáticas de §Diagnóstico pasan a los métodos
  `getNavigationLabel()`, `getNavigationGroup()`, `getModelLabel()`, `getPluralModelLabel()`. Las claves nuevas van a `lang/es`, `lang/en`
  y `lang/pt_BR` a la vez (la paridad de la Tarea 3 lo vigila).

### Apoyo — `tests/Feature/I18n/EscanerDeCadenas.php`

```php
<?php

declare(strict_types=1);

namespace Tests\Feature\I18n;

use PhpToken;
use Symfony\Component\Finder\Finder;

/**
 * Candado de internacionalización: texto para personas que quedó escrito en el
 * código en vez de salir del catálogo (`__()`).
 *
 * Heurística simple y sin escape por comentario: un literal que no es para
 * personas (clave, clase CSS, ruta, formato, SQL) no se marca; uno que sí lo es
 * va al catálogo. Lo que se persiste o va al registro técnico va en llamadas
 * que el escáner salta (LLAMADAS_SIN_INTERFAZ).
 */
final class EscanerDeCadenas
{
    /** Marcas y nombres propios que no se traducen. Nada de frases en español acá. */
    public const PERMITIDAS = ['Hefesto', 'Filament', 'Tailscale', 'Cloudflare', 'Redis', 'MariaDB', 'PostgreSQL', 'SQLite', 'Octane', 'FrankenPHP', 'Inter', 'Organization', 'WebSite', 'WebPage'];

    private const LLAMADAS_SIN_INTERFAZ = ['log', 'logger', 'info', 'debug', 'notice', 'warning', 'error', 'critical', 'alert', 'emergency'];

    /**
     * @param  list<string>  $rutas  archivos o carpetas
     * @param  list<string>  $excluir  nombres de archivo a saltar
     * @return list<string>
     */
    public static function enRutas(array $rutas, array $excluir = []): array
    {
        $archivos = [];
        foreach ($rutas as $ruta) {
            if (is_file($ruta)) {
                $archivos[] = $ruta;

                continue;
            }
            foreach (Finder::create()->files()->in($ruta)->name('*.php')->sortByName() as $archivo) {
                $archivos[] = (string) $archivo->getRealPath();
            }
        }

        $hallazgos = [];
        foreach ($archivos as $archivo) {
            if (in_array(basename($archivo), $excluir, true)) {
                continue;
            }
            $codigo = (string) file_get_contents($archivo);
            $nuevos = str_ends_with($archivo, '.blade.php')
                ? self::textoDeBlade($codigo, $archivo)
                : self::literalesDePhp($codigo, $archivo);
            array_push($hallazgos, ...$nuevos);
        }

        return $hallazgos;
    }

    public static function esTextoHumano(string $texto): bool
    {
        $t = trim(html_entity_decode($texto, ENT_QUOTES | ENT_HTML5, 'UTF-8'));
        if ($t === '' || in_array($t, self::PERMITIDAS, true)) {
            return false;
        }
        if (preg_match('/\p{Ll}{3,}/u', $t) !== 1) {
            return false;
        }
        if (preg_match('/[<>={}\[\]]|^@/u', $t) === 1) {
            return false; // marcado, arreglos o directivas: no es texto suelto
        }
        if (! preg_match('/\s/u', $t)) {
            return preg_match('/^\p{Lu}\p{Ll}+[.:!?…]?$/u', $t) === 1;
        }
        if (str_contains($t, '\\') || preg_match('/^(select|insert|update|delete|with|pragma|show)\b|\b(count|sum|date|max|min|avg|coalesce)\s*\(/i', $t) === 1) {
            return false;
        }
        foreach (preg_split('/\s+/u', $t) ?: [] as $palabra) {
            $esClaseCss = preg_match('/^[a-z0-9!]+(?:[-:\/.\[\]%][a-z0-9\[\]%.()#,]+)+$/', $palabra) === 1
                || preg_match('/^(flex|grid|hidden|block|inline|relative|absolute|sticky|truncate|underline|italic|uppercase|rounded|border|shadow|transition|group|peer|dark)$/', $palabra) === 1;
            if (! $esClaseCss) {
                return true;
            }
        }

        return false;
    }

    /** @return list<string> */
    private static function literalesDePhp(string $codigo, string $ruta): array
    {
        $hallazgos = [];
        $tokens = PhpToken::tokenize($codigo);
        foreach ($tokens as $i => $token) {
            if (! $token->is([T_CONSTANT_ENCAPSED_STRING, T_ENCAPSED_AND_WHITESPACE])) {
                continue;
            }
            $texto = $token->is(T_CONSTANT_ENCAPSED_STRING) ? stripcslashes(substr($token->text, 1, -1)) : $token->text;
            if (str_contains($texto, '<') && str_contains($texto, '>')) {
                array_push($hallazgos, ...self::textoDeBlade($texto, $ruta));

                continue;
            }
            if (! self::esTextoHumano($texto)) {
                continue;
            }
            if (in_array(self::llamadaQueLoRecibe($tokens, $i), self::LLAMADAS_SIN_INTERFAZ, true)) {
                continue;
            }
            $hallazgos[] = basename($ruta).':'.$token->line.': '.trim($texto);
        }

        return $hallazgos;
    }

    /** @param  list<PhpToken>  $tokens */
    private static function llamadaQueLoRecibe(array $tokens, int $i): ?string
    {
        $j = $i - 1;
        if ($tokens[$i]->is(T_ENCAPSED_AND_WHITESPACE)) {
            while ($j > 0 && $tokens[$j]->text !== '"' && ! $tokens[$j]->is(T_START_HEREDOC)) {
                $j--;
            }
            $j--;
        }
        while ($j > 0 && $tokens[$j]->is([T_WHITESPACE, T_COMMENT])) {
            $j--;
        }
        if ($j < 1 || $tokens[$j]->text !== '(') {
            return null;
        }
        $j--;
        while ($j > 0 && $tokens[$j]->is(T_WHITESPACE)) {
            $j--;
        }
        $partes = explode('\\', $tokens[$j]->text);

        return strtolower((string) end($partes));
    }

    /** @return list<string> */
    private static function textoDeBlade(string $blade, string $ruta): array
    {
        $hallazgos = [];
        $blade = (string) preg_replace('/\{\{--.*?--\}\}|<!--.*?-->|<script\b.*?<\/script>|<style\b.*?<\/style>/s', ' ', $blade);

        foreach (['/@php(.*?)@endphp/s', '/\{!!(.*?)!!\}/s', '/\{\{(.*?)\}\}/s'] as $patron) {
            $blade = (string) preg_replace_callback($patron, function (array $m) use (&$hallazgos, $ruta): string {
                array_push($hallazgos, ...self::literalesDePhp('<?php '.$m[1].';', $ruta));

                return ' ';
            }, $blade);
        }

        $blade = (string) preg_replace('/@\w+\s*(\((?:[^()]|(?1))*\))?/', ' ', $blade);

        $blade = (string) preg_replace_callback('/<(?:[^>"\']|"[^"]*"|\'[^\']*\')+>/s', function (array $m) use (&$hallazgos, $ruta): string {
            if (preg_match_all('/\s(?:placeholder|aria-label|title|alt|label|heading|description|tooltip)="([^"]*)"/', $m[0], $literales) > 0) {
                foreach ($literales[1] as $valor) {
                    if (self::esTextoHumano($valor)) {
                        $hallazgos[] = basename($ruta).': atributo «'.trim($valor).'»';
                    }
                }
            }
            if (preg_match_all('/\s:[\w.\-]+="([^"]*)"/', $m[0], $ligados) > 0) {
                foreach ($ligados[1] as $expresion) {
                    array_push($hallazgos, ...self::literalesDePhp('<?php '.html_entity_decode($expresion, ENT_QUOTES).';', $ruta));
                }
            }

            return "\n";
        }, $blade);

        foreach (preg_split('/\R/u', $blade) ?: [] as $linea) {
            if (self::esTextoHumano($linea)) {
                $hallazgos[] = basename($ruta).': «'.trim($linea).'»';
            }
        }

        return $hallazgos;
    }
}
```

### Test de aceptación — `tests/Feature/I18n/CadenasDeResourcesTest.php`

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\ActivityResource;
use App\Filament\Resources\HeadlessApiTokenResource;
use App\Filament\Resources\OnboardingTourResource;
use App\Filament\Resources\UserResource;
use Illuminate\Support\Facades\Lang;
use Tests\Feature\I18n\EscanerDeCadenas;

it('el escáner reconoce texto humano y deja pasar claves, clases y formatos', function () {
    foreach (['Nombre', 'Usuario eliminado', 'No se pudo eliminar', 'Últimos 14 días', 'descarga de respaldo'] as $humano) {
        expect(EscanerDeCadenas::esTextoHumano($humano))->toBeTrue($humano);
    }
    foreach (['usuarios.campos.nombre', 'mt-10 rounded-lg', 'd-m-Y H:i', 'L LT', 'heroicon-o-user', 'America/Santiago', 'App\\Models\\User', 'select 1 as ok', 'DATE(created_at) as dia, COUNT(*) as total', 'roles.name', 'Hefesto', "@include('onboarding.scripts', ['system' => 'admin'])", '<link rel="stylesheet" href="'] as $tecnico) {
        expect(EscanerDeCadenas::esTextoHumano($tecnico))->toBeFalse($tecnico);
    }
});

it('los Resources de Filament no tienen texto en duro', function () {
    expect(EscanerDeCadenas::enRutas([app_path('Filament/Resources')]))->toBe([]);
});

it('la navegación de usuarios sale del catálogo del idioma activo', function (string $locale, string $etiqueta, string $grupo, string $modelo) {
    app()->setLocale($locale);

    expect(UserResource::getNavigationLabel())->toBe($etiqueta)
        ->and(UserResource::getNavigationGroup())->toBe($grupo)
        ->and(UserResource::getModelLabel())->toBe($modelo);
})->with([
    ['es_CL', 'Usuarios', 'Administración', 'usuario'],
    ['es_419', 'Usuarios', 'Administración', 'usuario'],
    ['en', 'Users', 'Administration', 'user'],
    ['pt_BR', 'Usuários', 'Administração', 'usuário'],
]);

it('cada Resource toma su etiqueta de navegación del catálogo en los tres idiomas', function (string $resource, string $grupo) {
    foreach (['es', 'en', 'pt_BR'] as $locale) {
        expect(Lang::hasForLocale("{$grupo}.navegacion.etiqueta", $locale))->toBeTrue("{$locale}: {$grupo}.navegacion.etiqueta");
        app()->setLocale($locale);
        expect($resource::getNavigationLabel())->toBe(__("{$grupo}.navegacion.etiqueta"));
    }
})->with([
    [UserResource::class, 'usuarios'],
    [ActivityResource::class, 'actividad'],
    [HeadlessApiTokenResource::class, 'tokens'],
    [OnboardingTourResource::class, 'onboarding'],
]);
```

### Pasos

Rojo (sin confirmar), verde, PHPStan completo y Pint (`tests/Feature/I18n app/Filament/Resources lang`) como en la Tarea 1, con
`verificar.sh mejora-i18n-nucleo 4` sobre `tests/Feature/I18n/CadenasDeResourcesTest.php`. Además, en verde, la paridad:
`bash $S/verificar.sh mejora-i18n-nucleo 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/I18n/ParidadDeCatalogosTest.php tests/Feature/UserResourceEliminacionTest.php tests/Feature/OnboardingControllerTest.php tests/Feature/PoliciesDeOnboardingTest.php tests/Feature/ConvencionPermisosPanelTest.php'`.
Commit: `feat(i18n): los Resources del panel salen del catálogo`.

## Tarea 5 — Escritorio y páginas de operación del panel

**Archivos:**
- `app/Filament/Pages/SaludDelSistema.php` (58 cadenas) y `resources/views/filament/pages/salud-del-sistema.blade.php` → grupo `salud`.
  Las interpolaciones pasan a marcadores (`'Quedan {$gigas} GB libres ({$porcentaje} %).'` → `__('salud.disco.libre', ['gigas' => Formato::numero(...), 'porcentaje' => ...])`).
- `app/Filament/Pages/Respaldos.php` y `resources/views/filament/pages/respaldos.blade.php` → grupo `respaldos`. La descripción de
  auditoría `'descarga de respaldo'` (se persiste) **no** se traduce: queda dentro de `->log(...)`.
- `app/Filament/Widgets/*.php` y `resources/views/filament/widgets/*.blade.php` → grupo `escritorio`, con `trans_choice` para
  «N pendiente(s)» (`requiere-tu-atencion.blade.php:15`).
- `$title` y `$navigationLabel` estáticos de `SaludDelSistema` y `Respaldos` → `getTitle()` y `getNavigationLabel()`.
- `app/Providers/Filament/AdminPanelProvider.php`: `->brandName(fn (): string => __('panel.marca'))`; «Ayuda» del heredoc → `{{ __('panel.ayuda') }}`;
  `->departamento(...)` y la credencial ARCOP con closures si sus firmas aceptan `Closure` (leer la firma en `vendor/`); si alguna solo
  acepta `string`, se pasa `__('panel.…')` y se deja escrito en `reporte.md` que ese texto queda en el locale por omisión del proyecto
  (límite del paquete, fuera de este repo).
- `Componentes.php` y `componentes.blade.php` quedan fuera (página solo de desarrollo).

### Test de aceptación — `tests/Feature/I18n/CadenasDelEscritorioTest.php`

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Respaldos;
use App\Filament\Pages\SaludDelSistema;
use Filament\Facades\Filament;
use Illuminate\Support\Facades\Lang;
use Tests\Feature\I18n\EscanerDeCadenas;

it('páginas, widgets, sus vistas y el proveedor del panel no tienen texto en duro', function () {
    $hallazgos = EscanerDeCadenas::enRutas([
        app_path('Filament/Pages'),
        app_path('Filament/Widgets'),
        resource_path('views/filament'),
        app_path('Providers/Filament/AdminPanelProvider.php'),
    ], ['Componentes.php', 'componentes.blade.php']);

    expect($hallazgos)->toBe([]);
});

it('salud y respaldos traducen su navegación', function (string $locale, string $salud, string $respaldos) {
    app()->setLocale($locale);

    expect(SaludDelSistema::getNavigationLabel())->toBe($salud)
        ->and(Respaldos::getNavigationLabel())->toBe($respaldos);
})->with([
    ['es_CL', 'Salud del sistema', 'Respaldos'],
    ['en', 'System health', 'Backups'],
    ['pt_BR', 'Saúde do sistema', 'Cópias de segurança'],
]);

it('la marca del panel se evalúa en el idioma de la petición, no en el de arranque', function (string $locale, string $marca) {
    app()->setLocale($locale);

    expect((string) Filament::getPanel('admin')->getBrandName())->toBe($marca);
})->with([
    ['es_CL', 'Administración'],
    ['en', 'Administration'],
    ['pt_BR', 'Administração'],
]);

it('el conteo de pendientes usa plural del catálogo', function () {
    foreach (['es', 'en', 'pt_BR'] as $locale) {
        expect(Lang::hasForLocale('escritorio.atencion.pendientes', $locale))->toBeTrue($locale);
    }
    app()->setLocale('en');
    expect(trans_choice('escritorio.atencion.pendientes', 1, ['n' => 1]))->not->toBe(trans_choice('escritorio.atencion.pendientes', 2, ['n' => 2]));
});
```

### Pasos

Rojo (sin confirmar), verde, PHPStan completo y Pint como en la Tarea 1, con `verificar.sh mejora-i18n-nucleo 5` sobre
`tests/Feature/I18n/CadenasDelEscritorioTest.php`. Regresión:
`bash $S/verificar.sh mejora-i18n-nucleo 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/I18n/ParidadDeCatalogosTest.php tests/Feature/SaludDelSistemaTest.php tests/Feature/RespaldosTest.php tests/Feature/RespaldoVigiladoTest.php tests/Feature/EscritorioTest.php tests/Feature/WidgetActividadTest.php tests/Feature/PermisosPorWidgetTest.php tests/Feature/EstaticosDelPanelTest.php tests/Feature/PoliticaDeContenidoTest.php tests/Feature/GridsDeLasVistasTienenColumnaMovilTest.php'`.
Commit: `feat(i18n): escritorio, salud del sistema y respaldos salen del catálogo`.

## Tarea 6 — Acceso, segundo factor y correos de cuenta

**Archivos:**
- `app/Livewire/VerificarMfa.php` y `resources/views/livewire/verificar-mfa.blade.php` → grupo `mfa` (incluye `:minutos` en el mensaje de
  `:192`).
- `app/Notifications/Auth/*.php`: asuntos a `__('correos.<tipo>.asunto', ['app' => config('app.name')])`; `resources/views/emails/auth/*.blade.php`
  → grupo `correos`. El Markdown se conserva (encabezados `#`, botones `@component`).
- `app/Http/Middleware/AcotarVidaDeSesion.php:96` y `EnsureVpnOrTunnelAccess.php:85,123` → grupo `acceso`.
- `RutValido` ya quedó en la Tarea 3.

### Test de aceptación — `tests/Feature/I18n/CadenasDeAccesoYCorreosTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Notifications\Auth\MfaCodeNotification;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Lang;
use Illuminate\Support\Facades\Notification;
use Tests\Feature\I18n\EscanerDeCadenas;

uses(RefreshDatabase::class);

it('MFA, correos de cuenta y mensajes de acceso no tienen texto en duro', function () {
    $hallazgos = EscanerDeCadenas::enRutas([
        app_path('Livewire/VerificarMfa.php'),
        resource_path('views/livewire/verificar-mfa.blade.php'),
        app_path('Notifications/Auth'),
        resource_path('views/emails/auth'),
        app_path('Http/Middleware/AcotarVidaDeSesion.php'),
        app_path('Http/Middleware/EnsureVpnOrTunnelAccess.php'),
        app_path('Rules/RutValido.php'),
    ]);

    expect($hallazgos)->toBe([]);
});

it('el asunto del correo del código sale en el idioma activo', function (string $locale, string $asunto) {
    config(['app.name' => 'Sistema']);
    app()->setLocale($locale);
    $u = User::factory()->make(['name' => 'Ana']);

    expect((new MfaCodeNotification('123456'))->toMail($u)->subject)->toContain($asunto);
})->with([
    ['es_CL', 'Tu código de verificación · Sistema'],
    ['en', 'Your verification code · Sistema'],
    ['pt_BR', 'Seu código de verificação · Sistema'],
]);

it('los correos encolados salen en el idioma de quien los recibe', function () {
    Notification::fake();
    $u = User::factory()->create();
    $u->forceFill(['locale' => 'pt_BR'])->save();

    $u->fresh()->notify(new MfaCodeNotification('123456'));

    Notification::assertSentTo($u, MfaCodeNotification::class, fn ($n, $canales, $destinatario, $locale) => $locale === 'pt_BR'
        && str_contains(app()->withLocale($locale, fn () => (string) $n->toMail($destinatario)->subject), 'Seu código'));
});

it('las claves de acceso, MFA y correos existen en los tres idiomas', function (string $clave) {
    foreach (['es', 'en', 'pt_BR'] as $locale) {
        expect(Lang::hasForLocale($clave, $locale))->toBeTrue("{$locale}: {$clave}");
    }
})->with([
    'correos.mfa.asunto',
    'correos.bienvenida.asunto',
    'correos.restablecer.asunto',
    'acceso.sesion.reingresar',
    'acceso.vpn.token_invalido',
    'acceso.vpn.solo_vpn',
    'mfa.titulo',
    'mfa.verificar',
    'mfa.reenviar',
]);
```

### Pasos

Rojo (sin confirmar), verde, PHPStan completo y Pint como en la Tarea 1, con `verificar.sh mejora-i18n-nucleo 6` sobre
`tests/Feature/I18n/CadenasDeAccesoYCorreosTest.php`. Regresión (los textos en español no cambian, así que estos siguen verdes sin tocarlos):
`bash $S/verificar.sh mejora-i18n-nucleo 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/I18n/ParidadDeCatalogosTest.php tests/Feature/CorreosDeCuentaTest.php tests/Feature/CorreoRestablecerContrasenaTest.php tests/Feature/EstiloDeVerificarMfaTest.php tests/Feature/CampoDelSegundoFactorTest.php tests/Feature/MfaBordesDelMontajeTest.php tests/Feature/MfaCodeNotificationSeEnviaTest.php tests/Feature/MfaCodigoEnPantallaTest.php tests/Feature/MfaCorreoEnmascaradoTest.php tests/Feature/MfaExencionesTest.php tests/Feature/MfaFuerzaBrutaTest.php tests/Feature/MfaLimiteReenvioTest.php tests/Feature/MfaProtegeAccionesTest.php tests/Feature/MfaReenvioDeCodigoTest.php tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/RecordarmeNoSaltaLaContrasenaTest.php'`.
Commit: `feat(i18n): segundo factor, correos de cuenta y mensajes de acceso en el idioma de cada persona`.

## Tarea 7 — Sitio público Blade

**Archivos:**
- `resources/views/components/sitio/{cabecera,layout,pie}.blade.php`, `resources/views/sitio/portada.blade.php` y
  `resources/views/layouts/app.blade.php` (`$title ?? 'Seguridad'` → `$title ?? config('app.name')`) → grupo `sitio`. El aviso Ley 21.719
  ya quedó en `chile` (Tarea 3). El contenido que viene de `config('sitio.*')` no se toca.

### Test de aceptación — `tests/Feature/I18n/CadenasDelSitioTest.php`

```php
<?php

declare(strict_types=1);

use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;
use Tests\Feature\I18n\EscanerDeCadenas;

uses(RefreshDatabase::class);

beforeEach(fn () => Livewire::flushState());

it('el sitio público y el layout no tienen texto en duro', function () {
    $hallazgos = EscanerDeCadenas::enRutas([
        resource_path('views/components/sitio'),
        resource_path('views/sitio'),
        resource_path('views/layouts/app.blade.php'),
    ]);

    expect($hallazgos)->toBe([]);
});

it('la portada sale en el idioma del proyecto y el aviso legal sigue en es_CL', function (string $locale, string $saltar, string $noDebe) {
    config(['regional.locale' => $locale]);

    $this->get('/')->assertOk()
        ->assertSee($saltar)
        ->assertDontSee($noDebe)
        ->assertSee('Los datos personales que se entregan en este sistema se tratan según la Ley 21.719', false)
        ->assertSee('<p lang="es-CL"', false);
})->with([
    ['en', 'Skip to content', 'Saltar al contenido'],
    ['pt_BR', 'Pular para o conteúdo', 'Saltar al contenido'],
    ['es_CL', 'Saltar al contenido', 'Skip to content'],
]);
```

### Pasos

Rojo (sin confirmar), verde, PHPStan completo y Pint como en la Tarea 1, con `verificar.sh mejora-i18n-nucleo 7` sobre
`tests/Feature/I18n/CadenasDelSitioTest.php`. Regresión: `bash $S/verificar.sh mejora-i18n-nucleo 7 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/I18n tests/Feature/Sitio'`.
Commit: `feat(i18n): el sitio público sale del catálogo y declara el idioma del aviso legal`.

## Verificación final

- `bash $S/verificar.sh mejora-i18n-nucleo final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/I18n'`
- `bash $S/verificar.sh mejora-i18n-nucleo final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest --parallel'` (suite completa: los textos en español no cambian)
- `bash $S/verificar.sh mejora-i18n-nucleo final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh mejora-i18n-nucleo final 'red-team-fuzzer .'`
- `bash $S/verificar.sh mejora-i18n-nucleo final 'universal-pattern-detector --with-semgrep .'`

La suite con MariaDB y Postgres la corre el CI del PR; en local no hay docker por la pausa de carga. La verificación visual del panel en
`en` y `pt_BR` (escritorio y móvil, claro y oscuro) queda para la revisión con César: este carril no cambia estructura ni estilos.

## Fuera de alcance

- La app pública React (Inertia): su i18n va con los tipos TS, otro carril.
- Selector de idioma y zona en el perfil (`->profile()`): cambia una pantalla existente, **requiere parada con César**.
- Comandos Artisan, logs, mensajes de arranque y de despliegue, `Support/Observability`, `Geocoder`: van al operador y quedan en español.
- Errores de la Headless API (`AutoFilamentApiController.php:330`) y `BuscadoresController` (protocolo).
- Página `Componentes` (solo desarrollo) y `AvatarLocalProvider`.
- Paquetes de otros repos (`hefesto/laravel-ui`, `hefesto/laravel-shared`, plugin ARCOP, Filament Shield) y `packages/hefesto-php`
  (`money_clp` con `prefix('$')` en `FilamentMapper.php:88`).
- `Dinero` del módulo `comun` (carril `nucleo-comun`), almacenamiento horario en UTC, multimoneda por fila, `faker_locale`,
  negociación por `Accept-Language`.
- `app/Helpers/RutHelper.php:43` (formato del RUT, chileno por definición).
- Docker, navegador, subir el cupo de carga-segura, `pkill -f`, push y PR.
- Correos encolados: solo cambia el traductor (el idioma del destinatario vía `preferredLocale()`). Las fechas y los montos que lleven
  usan la zona del proyecto y `Number` del worker, no la preferencia del destinatario; aplicarla en la cola es otro carril.

## Crítica Opus (solo lectura)

1-dic, subagente Opus de solo lectura: CAMBIOS (10 objeciones: fuga de locale en Octane por api, middleware del panel sin test, días del gráfico en zona del usuario, precisión de dinero, correos, caché pública del sitio); aplicadas.

## Regla de evidencia (dev-8a, 2-dic)

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

> Crítica del plan omitida al sellar (ARQ_CRITICA_PLAN=0): el plan ya trae la crítica Opus de solo lectura anotada arriba.


## Enmienda del arquitecto (2-dic, regla «sin carga en el Xeon»)

Orden de César (2-dic 02:30): en el Xeon solo se construye código; la verificación pesada la hace el CI del PR en GitHub. Esta enmienda manda sobre cualquier comando de verificación anterior del plan:

1. **Tests con base de datos (Feature con `RefreshDatabase`) no se ejecutan localmente.** SQLite en memoria no sirve en este repo (`database/migrations/2026_08_18_120000_create_personas_table.php` usa `REGEXP_REPLACE` en columnas generadas) y Docker sigue prohibido. Se escriben literales tal como el plan los fija y se commitean; su rojo y su verde los da el CI del PR (MariaDB 11). El paso «rojo» local de esos tests se omite y no es motivo de bloqueo.
2. **Verificación local por tarea**, siempre con `verificar.sh <slug> <N> '<comando>'` y por `~/bin/carga-segura`:
   - `php -l <archivo>` de cada archivo PHP tocado en la tarea;
   - `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress <archivos PHP tocados en la tarea>` (solo esos archivos);
   - los tests Unit sin base de datos de la tarea, si existen: `./vendor/bin/pest <archivo de test>`.
   Prohibido localmente: la suite completa, PHPStan sobre todo el repo, E2E/Playwright, `npm run build`, Docker, `composer update` salvo que la tarea sea justamente actualizar dependencias, y subir `CARGA_MAX*`.
3. **El constructor no hace push ni abre PR.** La evidencia final la registra el carril: empuja la rama, abre o actualiza el PR a `develop` y anexa `verificar.sh <slug> final` con el comando literal acordado por coordinación: `gh pr checks <N> -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view <N> -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks <N> -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"`. Un verde exige todos los checks en pass/skipping y `headRefOid` igual al HEAD revisado.
4. **Si el CI del PR falla**, el carril deja el log de los jobs fallidos en `.superpowers/minimax/<slug>/ci-fallo.txt`. En la ronda siguiente el constructor lo lee primero y corrige la causa; no se edita `verificacion.txt` a mano (solo se anexa con verificar.sh).
5. Los criterios de aceptación de fondo del plan no cambian: solo cambia dónde se ejecutan los tests.

PLAN_LISTO
