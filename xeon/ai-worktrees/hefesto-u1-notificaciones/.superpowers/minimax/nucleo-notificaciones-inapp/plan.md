# Plan nucleo-notificaciones-inapp — dominio de notificaciones (bandeja, preferencias, críticos), adaptador Filament del personal y API JSON con alcances

Worktree `~/ai-worktrees/hefesto-u1-notificaciones` · rama `feature/nucleo-notificaciones-inapp` · base `origin/develop` @ `a62d497`.
Spec: `docs/superpowers/specs/2026-11-29-nucleo-notificaciones-inapp-design.md` (manda sobre este plan si difieren en intención;
este plan manda en nombres exactos).
`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`
`P='bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh'` (Pest del carril, con MariaDB propia; ver «Preparación»).

Versiones leídas en `composer.json` / `composer.lock`: PHP ^8.4, `laravel/framework` ^13 (lock v13.42), `filament/filament`
^5.10.1 (`filament/notifications` v5.11.0 en el lock), `livewire/livewire` v4.4.8, `bezhansalleh/filament-shield` ~4.2.0,
`pestphp/pest` ^4.7. **No están instalados** `laravel/sanctum`, `spatie/laravel-data` ni `inertiajs/inertia-laravel`: este
carril **no agrega dependencias**.

## Diagnóstico

- `SystemNotification::via()` devuelve `['mail']` fijo (`app/Notifications/SystemNotification.php:21-24`). Tres subclases:
  `Auth/MfaCodeNotification.php:11` (la envía `app/Livewire/VerificarMfa.php:148`), `Auth/RestablecerContrasenaNotification.php:17`
  (la envía `app/Models/User.php:57` y la construye el contenedor en `app/Providers/AppServiceProvider.php:82`) y
  `Auth/BienvenidaUsuarioNotification.php:12` (nadie la envía; implementa `ShouldQueue`). Ninguna sobrescribe `via()`.
- No existe la tabla `notifications` (`database/migrations/` no la trae) ni ninguna preferencia.
- `AdminPanelProvider::panel()` (`app/Providers/Filament/AdminPanelProvider.php:49-251`) no llama a `databaseNotifications()`; el
  perfil se enciende con `->profile(isSimple: false)` (`:71`).
- API real de Filament 5 (leída en `vendor/`, no de memoria):
  - `Panel::databaseNotifications(bool|Closure $condition = true, string|Closure|null $livewireComponent = null, bool|Closure $isLazy = true, DatabaseNotificationsPosition|Closure|null $position = null)`
    y `Panel::databaseNotificationsPolling(string|Closure|null $interval)` (`vendor/filament/filament/src/Panel/Concerns/HasNotifications.php:25,52`);
    `getDatabaseNotificationsPollingInterval(): ?string` (`:77`), `hasDatabaseNotifications()` (`:59`),
    `getDatabaseNotificationsLivewireComponent()` (`:72`).
  - `Filament\Livewire\DatabaseNotifications` (`vendor/filament/filament/src/Livewire/DatabaseNotifications.php`) extiende
    `Filament\Notifications\Livewire\DatabaseNotifications`, cuyo `getNotificationsQuery()` filtra
    `->where('data->format', 'filament')` (`vendor/filament/notifications/src/Livewire/DatabaseNotifications.php:113-123`). Marcar,
    desmarcar, borrar y vaciar (`:46-97`) pasan **todos** por `getNotificationsQuery()`: sobrescribir ese método alcanza para aislar.
    `getNotification(DatabaseNotification $n): Notification` (`:196-200`) y `getBroadcastChannel(): ?string` (`:176-193`) son
    sobrescribibles. La vista (`vendor/filament/notifications/resources/views/database-notifications.blade.php`) ya trae modal
    lateral con foco atrapado y lista con «sin leer» oculto; **no** trae región `aria-live`.
  - `Filament\Auth\Pages\EditProfile::content(Schema $schema): Schema` (`vendor/filament/filament/src/Auth/Pages/EditProfile.php:529`)
    es sobrescribible; existen `Filament\Schemas\Components\Livewire` y `Section`. `Panel::profile(?string $page, bool $isSimple)`
    (`vendor/filament/filament/src/Panel/Concerns/HasAuth.php:269`).
- Candados que condicionan el diseño:
  - `tests/Feature/PoliciesCubrenTodoTest.php:91-104` recorre `app/Policies/*.php`, exige **4** policies y que cada una decida por
    permiso de Shield → la policy de pertenencia va en `app/Notificaciones/Politicas/`, **no** en `app/Policies/`.
  - `tests/Feature/ArquitecturaDelPanelTest.php:57` exige `HasPageShield` en toda página del panel → las preferencias **no** son una
    `Page`: son un componente Livewire dentro del perfil.
  - `tests/Feature/ApiExigeSegundoFactorTest.php:55-64` exige `mfa` en toda ruta `api/*`.
  - `tests/Feature/SecretosFueraDeLaColaTest.php:23-31`: el código MFA y el testigo de restablecimiento no se encolan.
  - `tests/Feature/EnvExampleCompletoTest.php`: toda clave `env()` de `config/` está en `.env.example`.
  - `tests/Feature/RetencionDeDatosTest.php`: lo que guarda datos personales se poda solo (`routes/console.php:69-77`).
  - `tests/Feature/MigracionesPortablesTest.php`: las migraciones corren y se revierten en MariaDB y PostgreSQL.
  - `.ai/rules/policies.md`: el `Gate::before` de `super_admin` responde antes que la policy → el aislamiento va **en la consulta**.
  - `.ai/rules/octane.md`: nada de estado por petición en propiedades estáticas ni singletons.
  - `app/Http/Middleware/FronteraDeRol.php:33-38`: el rol `api` solo atiende `/api/v1/*`.
- El núcleo no tiene tenant, guard de cliente ni Sanctum (los trae U7). El dominio se escribe contra contratos y se prueba con
  un resolvedor de tenant y un segundo guard de prueba.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Se consultaron Adapter y Strategy (`claude-arquitecto.sh patron <nombre>`)
  y ninguno cumple su regla de conveniencia: no hay llamadas a APIs externas sin capa propia, ni una familia de algoritmos
  intercambiables en ejecución. Lo que hay es más simple y ya lo trae el framework:
  - `CampanaDelPanel` es una **subclase** del componente de Filament que sobrescribe tres métodos; cumple el papel de
    adaptador entre Filament y el dominio, pero no agrega ninguna clase de patrón.
  - `ResuelveTenant` es una interfaz de un método con una sola implementación hoy (`SinTenant`); U7 enlaza la suya en el
    contenedor. Es inyección de dependencias, no una Strategy.
  - Cada Action es una clase invocable de un solo método y los objetos de valor (`MensajeEnApp`, `Destinatario`,
    `TipoDeNotificacion`) son clases inmutables que se validan al construirse.
  - Sin Observer propio (se usa el canal de notificaciones de Laravel), sin Factory de canales (dos casos en un `enum`) y sin
    Repository (Eloquent con una sola consulta con nombre, `Notificacion::de()`).

## Contrato (nombres exactos)

### Configuración: `config/notificaciones.php`

```php
<?php

use App\Http\Middleware\RequestContextMiddleware;   // el `use` va en el archivo, como en `config/headless.php` o `config/csp.php`: sin él la clase no resuelve y las siete rutas fallan

return [
    'sondeo_segundos' => (int) env('NOTIFICACIONES_SONDEO_SEGUNDOS', 60),   // 0 = sin sondeo; mínimo efectivo 30
    'retencion' => [
        'leidas_dias' => (int) env('NOTIFICACIONES_RETENCION_LEIDAS_DIAS', 90),
        'maximo_dias' => (int) env('NOTIFICACIONES_RETENCION_MAXIMA_DIAS', 365),
    ],
    'api' => [
        'middleware' => [RequestContextMiddleware::class, 'web', 'auth:web', 'mfa', 'sin-cache'],   // guard explícito: con un segundo guard, `auth` a secas sigue al guard por omisión
        'por_minuto' => 60,
    ],
    'tipos' => [
        'seguridad.codigo_mfa' => ['etiqueta' => 'Código de verificación', 'descripcion' => 'El código para entrar con el segundo factor.', 'canales' => ['mail'], 'por_omision' => ['mail'], 'critica' => true],
        'seguridad.restablecer_contrasena' => ['etiqueta' => 'Restablecer la contraseña', 'descripcion' => 'El enlace para elegir una contraseña nueva.', 'canales' => ['mail'], 'por_omision' => ['mail'], 'critica' => true],
        'cuenta.bienvenida' => ['etiqueta' => 'Bienvenida', 'descripcion' => 'El aviso de que tu cuenta fue creada.', 'canales' => ['mail'], 'por_omision' => ['mail'], 'critica' => true],
        'privacidad.aviso' => ['etiqueta' => 'Avisos sobre tus datos personales', 'descripcion' => 'Respuestas a tus solicitudes sobre tus datos y avisos de seguridad que la ley obliga a enviarte.', 'canales' => ['mail', 'en_app'], 'por_omision' => ['mail', 'en_app'], 'critica' => true],
        'tareas.terminada' => ['etiqueta' => 'Tareas en segundo plano terminadas', 'descripcion' => 'Cuando termina una importación o una exportación que dejaste corriendo.', 'canales' => ['en_app', 'mail'], 'por_omision' => ['en_app'], 'critica' => false],
    ],
];
```

Las tres variables van **documentadas** en `.env.example` (comentadas con su valor por omisión y una línea de para qué).

### Dominio: `app/Notificaciones/` (namespace `App\Notificaciones`)

Ningún archivo de este directorio contiene `Filament\`, `Inertia\` ni `Illuminate\Http\Request`.

```php
enum Canal: string { case Correo = 'mail'; case EnApp = 'en_app';
    public function driver(): string; }                       // 'mail' | CanalEnApp::class

final readonly class TipoDeNotificacion {                     // lo arma CatalogoDeTipos desde la configuración
    /** @param list<Canal> $canales  @param list<Canal> $porOmision */
    public function __construct(public string $clave, public string $etiqueta, public string $descripcion,
        public array $canales, public array $porOmision, public bool $critica);
    public function admite(Canal $canal): bool; }

final class CatalogoDeTipos {                                 // lee config('notificaciones.tipos') ENTERO en cada llamada (las claves llevan punto: nunca config("notificaciones.tipos.$clave")); sin estado
    /** @return array<string, TipoDeNotificacion> en el orden de la configuración */
    public function todos(): array;
    public function existe(string $clave): bool;
    public function obtener(string $clave): TipoDeNotificacion;   // lanza Excepciones\TipoDesconocido
    /** @return list<TipoDeNotificacion> los no críticos */
    public function configurables(): array; }

namespace App\Notificaciones\Excepciones;
final class TipoDesconocido extends \InvalidArgumentException {}
final class PreferenciaNoEditable extends \DomainException {}

namespace App\Notificaciones\Contratos;
interface ResuelveTenant { public function tenantDe(\Illuminate\Database\Eloquent\Model $persona): ?string; }

namespace App\Notificaciones;
final class SinTenant implements Contratos\ResuelveTenant { public function tenantDe(Model $persona): ?string { return null; } }

final readonly class Destinatario {
    public function __construct(public Model $persona, public ?string $tenantId = null);  // tenant: null o /^[A-Za-z0-9_.:-]{1,64}$/, si no InvalidArgumentException
    public static function de(Model $persona): self;          // tenant = app(ResuelveTenant::class)->tenantDe($persona)
    public function tipo(): string;                           // $persona->getMorphClass()
    public function id(): int|string; }                       // $persona->getKey(). Hoy las tablas guardan la clave como entero sin signo (ver Migraciones y Fuera de alcance)

final readonly class MensajeEnApp {
    public const array NIVELES = ['info', 'exito', 'aviso', 'error'];
    public function __construct(public string $titulo, public ?string $cuerpo = null, public ?string $url = null, public string $nivel = 'info');
    /** @return array{titulo: string, cuerpo: ?string, url: ?string, nivel: string} */
    public function aArreglo(): array;
    /** @param array<string, mixed> $datos */
    public static function desdeArreglo(array $datos): self; }
```

Reglas de `MensajeEnApp` (todas lanzan `InvalidArgumentException`; se comparan con `mb_strlen`, tras `trim`):
1. `titulo` vacío o de más de 120 caracteres → `El título es obligatorio y admite hasta 120 caracteres.`
2. `cuerpo` de más de 500 → `El cuerpo admite hasta 500 caracteres.`
3. `nivel` fuera de `NIVELES` → `Nivel desconocido.`
4. `url` no nula que no calce `#^/(?!/)[A-Za-z0-9/_.~-]{0,2047}$#` → `La dirección tiene que ser una ruta interna.`
   Solo la ruta: **sin** consulta (`?`), sin fragmento (`#`), sin `%`, sin `@`. Así una dirección no puede llevar un testigo
   ni un dato personal a la base, a la cola o a la API.
5. `titulo` o `cuerpo` con un correo (`/[^\s@]+@[^\s@]+\.[^\s@]+/u`) o un RUT (`/\b\d{1,2}\.?\d{3}\.?\d{3}-[\dkK]\b/u`) →
   `El mensaje no puede llevar datos personales (correo o RUT).`
6. `titulo` o `cuerpo` que contenga `://` o calce `/\bwww\./iu` → `El mensaje no puede llevar enlaces: usa la dirección interna.`
7. `desdeArreglo`: `titulo` y `nivel` tienen que ser cadenas, y `cuerpo` y `url` cadena o nulo; si falta `titulo` o un tipo no
   calza → `InvalidArgumentException` (`Mensaje con forma inválida.`), **nunca** `TypeError`. Las claves de más se ignoran.

```php
namespace App\Notificaciones\Modelos;
final class Notificacion extends \Illuminate\Notifications\DatabaseNotification {   // tabla notifications
    /** LA consulta del dominio. @return Builder<self> */
    public static function de(\App\Notificaciones\Destinatario $d): Builder;
    /** Sirve para las filas propias (formato hefesto.v1) y para las que escribe Filament (format filament). */
    public function comoMensaje(): \App\Notificaciones\MensajeEnApp|null; }
final class PreferenciaDeNotificacion extends Model {         // tabla notification_preferences; casts: activo => boolean
    protected $fillable = ['notifiable_type', 'notifiable_id', 'tipo', 'canal', 'activo']; }
```

- `Notificacion::de($d)`: `where('notifiable_type', $d->tipo())->where('notifiable_id', $d->id())` y, si `$d->tenantId === null`,
  `whereNull('tenant_id')`; si no, `where('tenant_id', $d->tenantId)`. **Estricto.** Sin orden (cada llamador lo pone).
- `comoMensaje()`: con `data['formato'] === 'hefesto.v1'` → `MensajeEnApp::desdeArreglo($data)`. Con `data['format'] === 'filament'`
  → título y cuerpo con `strip_tags`, recortados a 120 y 500, `url` nula y nivel desde `status`
  (`success`→`exito`, `warning`→`aviso`, `danger`→`error`, otro→`info`); si el título queda vacío, `Notificación`.
  Cualquier otro formato, o un arreglo que `MensajeEnApp` rechaza (captura `InvalidArgumentException`; `desdeArreglo` valida los
  tipos, regla 7) → `null` (la fila no se muestra; no se lanza). `data` que no sea arreglo → `null`.

```php
namespace App\Notificaciones;
final class CanalEnApp {                                      // canal de notificaciones de Laravel (se usa por nombre de clase)
    public function send(object $notifiable, \Illuminate\Notifications\Notification $notification): void; }
```

- `CanalEnApp::send`: exige `$notifiable instanceof Model` y `$notification instanceof \App\Notifications\SystemNotification`
  (si no, `LogicException`). Crea la fila con `id` = `$notification->id` (o un UUID nuevo si viene vacío), `type` =
  `$notification->tipo()`, `notifiable_type`/`notifiable_id` de la persona, `tenant_id` = `$notification->tenant()`,
  `data` = `['formato' => 'hefesto.v1'] + $notification->enApp($notifiable)->aArreglo()`, `read_at` nulo.

```php
final class ResolutorDeCanales {
    public function __construct(private CatalogoDeTipos $catalogo);
    /** @return list<Canal> */
    public function canalesPara(object $notifiable, string $tipo): array;
    /** @return list<string> lo que devuelve via() */
    public function driversPara(object $notifiable, string $tipo): array; }
```

- `canalesPara`: `$t = obtener($tipo)`. Si `$t->critica` → `$t->canales`, **sin consultar preferencias**. Si no: una sola
  consulta de las filas de `notification_preferences` de esa persona y ese tipo (ninguna si `$notifiable` no es `Model`), y por
  cada canal de `$t->canales`, en ese orden: activo = la fila si existe; si no, `in_array($canal, $t->porOmision)`.
  Sin caché en propiedades (Octane).

```php
trait RecibeNotificaciones {                                  // lo usan User hoy y la cuenta de cliente en U7
    public static function bootRecibeNotificaciones(): void;  // en `deleted`: borra sus notificaciones (todas, sin mirar tenant) y sus preferencias
    /** @return MorphMany<PreferenciaDeNotificacion, $this> */
    public function preferenciasDeNotificacion(): MorphMany; }

namespace App\Notificaciones\Avisos;
final class AvisoEnApp extends \App\Notifications\SystemNotification implements ShouldQueue {
    public function __construct(private readonly string $tipo, private readonly MensajeEnApp $mensaje, private readonly ?string $tenantId = null);
    public function tipo(): string; public function tenant(): ?string;
    public function enApp(object $notifiable): MensajeEnApp;
    public function toMail(object $notifiable): MailMessage; }   // vista nueva resources/views/emails/aviso.blade.php
```

- El constructor de `AvisoEnApp` lanza `TipoDesconocido` si el tipo no existe e `InvalidArgumentException` con
  `El tipo «<clave>» no admite la bandeja.` si el tipo no admite `Canal::EnApp`; valida el tenant como `Destinatario`.
- **El texto no es Markdown.** La vista del correo es Markdown, así que `toMail` le pasa el título y el cuerpo ya escapados con
  `AvisoEnApp::sinMarkdown(string $texto): string` (pública y estática): antepone `\` a cada uno de
  ``\ ` * _ { } [ ] ( ) # + - . ! | < > ~``. Sin eso, `[texto](/otra)` o `![x](/img)` se volverían un enlace o una imagen.
- `toMail`: asunto `<título> · <config('app.name')>` (sin escapar: el asunto no es Markdown), con `$this->correo(...)`. `emails/aviso.blade.php`: markdown con el título, el cuerpo y, si hay `url`, un botón «Ver en el sistema» a `url($url)`.
  Mismo estilo que `resources/views/emails/auth/bienvenida.blade.php`. Nada más viaja a la vista.
  El título y el cuerpo llegan a la vista **ya pasados por `sinMarkdown()`** y se imprimen con `{!! !!}` (con `{{ }}` saldrían
  doblemente escapados); la seguridad descansa en `sinMarkdown()`, que escapa `<` y `>`, y la cubre el test del correo.

Cambios a `App\Notifications\SystemNotification` (`app/Notifications/SystemNotification.php`):

```php
abstract public function tipo(): string;                       // clave del catálogo
final public function via(object $notifiable): array { return app(ResolutorDeCanales::class)->driversPara($notifiable, $this->tipo()); }
public function tenant(): ?string { return null; }
public function enApp(object $notifiable): MensajeEnApp { throw new \LogicException(static::class.' no se muestra en la bandeja.'); }
```

`MfaCodeNotification::tipo()` → `seguridad.codigo_mfa`; `RestablecerContrasenaNotification` → `seguridad.restablecer_contrasena`;
`BienvenidaUsuarioNotification` → `cuenta.bienvenida`. `App\Models\User` suma `use RecibeNotificaciones;`.

### Acciones: `App\Notificaciones\Acciones\*` (clases `final` con `__invoke`)

```php
Notificar::__invoke(Model $persona, string $tipo, MensajeEnApp $mensaje, ?string $tenantId = null): void
ListarNotificaciones::__invoke(Destinatario $d, bool $soloNoLeidas = false, int $porPagina = 20): \Illuminate\Contracts\Pagination\Paginator
ContarNoLeidas::__invoke(Destinatario $d): int
MarcarLeida::__invoke(Destinatario $d, string $id): bool
MarcarTodasLeidas::__invoke(Destinatario $d): int
EliminarNotificacion::__invoke(Destinatario $d, string $id): bool
VerPreferencias::__invoke(Model $persona): array
CambiarPreferencia::__invoke(Model $persona, string $tipo, Canal $canal, bool $activo): void
```

- `Notificar`: `$persona->notify(new AvisoEnApp($tipo, $mensaje, $tenantId ?? app(ResuelveTenant::class)->tenantDe($persona)))`;
  si la persona no tiene `notify()`, `LogicException`. **Es la interfaz de U4.**
- `ListarNotificaciones`: `Notificacion::de($d)` + `whereNull('read_at')` si `$soloNoLeidas` +
  `orderByDesc('created_at')->orderByDesc('id')->simplePaginate(max(1, min(50, $porPagina)))`.
- `MarcarLeida` / `EliminarNotificacion`: si `! Str::isUuid($id)` → `false` sin consultar. Si no,
  `$fila = Notificacion::de($d)->whereKey($id)->first()`; sin fila, o si `NotificacionPolicy::pertenece($d, $fila)` es falso →
  `false`. Si no, `MarcarLeida` pone `read_at = now()` solo si estaba nulo y devuelve `true` (también si ya estaba leída);
  `EliminarNotificacion` borra y devuelve `true`.
- `MarcarTodasLeidas`: `Notificacion::de($d)->whereNull('read_at')->update(['read_at' => now()])`.
- `VerPreferencias` devuelve, por cada tipo del catálogo y en su orden:
  `['tipo' => clave, 'etiqueta' => ..., 'descripcion' => ..., 'critica' => bool, 'canales' => ['<canal>' => ['activo' => bool, 'editable' => bool], ...]]`
  con **solo** los canales que el tipo admite; `activo` es el valor efectivo (el de `ResolutorDeCanales`) y `editable` es `! critica`.
  Una sola consulta de preferencias para toda la lista.
- `CambiarPreferencia`: `obtener($tipo)` (propaga `TipoDesconocido`); si es crítica o no admite el canal →
  `PreferenciaNoEditable` (`Este aviso no se puede desactivar: es de seguridad o legal.` / `Este aviso no se envía por ese canal.`);
  si no, `updateOrCreate` por (`notifiable_type`, `notifiable_id`, `tipo`, `canal`).

`App\Notificaciones\Politicas\NotificacionPolicy` (segunda capa; **no** es donde vive el aislamiento; clase **no** `final`):

```php
/** La regla, sin Gate: misma clase morfológica, misma clave (comparadas como cadena) y mismo tenant (===). */
public function pertenece(Destinatario $d, Notificacion $n): bool;
public function view(Authenticatable $persona, Notificacion $n): bool;    // los tres: $persona es Model y
public function update(Authenticatable $persona, Notificacion $n): bool;  // $this->pertenece(Destinatario::de($persona), $n)
public function delete(Authenticatable $persona, Notificacion $n): bool;
```

`MarcarLeida` y `EliminarNotificacion` **la usan**: tras ubicar la fila con la consulta del dominio, llaman a
`app(NotificacionPolicy::class)->pertenece($d, $fila)` y devuelven `false` si dice que no. Se llama al método y no a `Gate`,
porque el `Gate::before` de `super_admin` respondería `true` sin mirar. Así un cambio futuro que rompa la consulta no deja la
bandeja abierta, y la policy no es código muerto.

`AppServiceProvider::register()`: `$this->app->bind(ResuelveTenant::class, SinTenant::class);`.
`AppServiceProvider::boot()`: `Gate::policy(Notificacion::class, NotificacionPolicy::class);` (junto a `:275-282`) y
`RateLimiter::for('notificaciones', fn (Request $r) => Limit::perMinute(max(1, (int) config('notificaciones.api.por_minuto', 60)))->by(($r->user() ? $r->user()::class.':'.$r->user()->getAuthIdentifier() : 'ip:'.$r->ip())))`.

### Migraciones (portables: sin SQL crudo, sin `->after()`, con `down()`)

`database/migrations/2026_11_30_000001_create_notifications_table.php`:
`uuid('id')->primary()`, `string('type')`, `morphs('notifiable')` **sin** su índice automático si se puede
(`$table->string('notifiable_type'); $table->unsignedBigInteger('notifiable_id');`), `string('tenant_id', 64)->nullable()`,
`json('data')`, `timestamp('read_at')->nullable()`, `timestamps()`. Índices con nombre:
`notifications_bandeja_idx` (`notifiable_type`, `notifiable_id`, `tenant_id`, `read_at`),
`notifications_lista_idx` (`notifiable_type`, `notifiable_id`, `created_at`), `notifications_poda_idx` (`created_at`).

`database/migrations/2026_11_30_000002_create_notification_preferences_table.php`:
`id()`, `string('notifiable_type')`, `unsignedBigInteger('notifiable_id')`, `string('tipo', 64)`, `string('canal', 16)`,
`boolean('activo')`, `timestamps()`; `unique(['notifiable_type', 'notifiable_id', 'tipo', 'canal'], 'notification_preferences_unica')`.

### API: `/api/v1/notificaciones`

- `App\Http\RutasDeNotificaciones::registrar(): void` declara, **relativas al grupo que lo llama** y sin middleware
  de autenticación propio:

  | Método | URI | Nombre | Acción del controlador | Middleware |
  |---|---|---|---|---|
  | GET | `/` | `indice` | `index` | `alcance:notificaciones:read` |
  | GET | `/no-leidas` | `no-leidas` | `noLeidas` | `alcance:notificaciones:read` |
  | POST | `/leidas` | `marcar-todas` | `marcarTodas` | `alcance:notificaciones:write` |
  | GET | `/preferencias` | `preferencias.ver` | `preferencias` | `alcance:notificaciones:read` |
  | PUT | `/preferencias` | `preferencias.cambiar` | `cambiarPreferencia` | `alcance:notificaciones:write` |
  | POST | `/{id}/leida` | `marcar` | `marcar` | `alcance:notificaciones:write` |
  | DELETE | `/{id}` | `eliminar` | `eliminar` | `alcance:notificaciones:write` |

  `{id}` con `->whereUuid('id')`. Las rutas literales van antes que `{id}`.
- `routes/api.php` (al final del archivo):
  ```php
  Route::middleware([...(array) config('notificaciones.api.middleware'), 'throttle:notificaciones'])
      ->prefix((string) config('headless.api_version', 'v1').'/notificaciones')
      ->name('api.v1.notificaciones.')
      ->group(static fn () => RutasDeNotificaciones::registrar());
  ```
- `App\Http\Controllers\Api\V1\NotificacionesController`: cada método arma el destinatario con un único método privado y
  llama a la Action. `$request->user()` es `User|null` para larastan (`composer.json:36`) y `Destinatario::de()` pide `Model`:
  hay que estrechar el tipo, sin `@var`, sin `assert()` y sin `@phpstan-ignore`:
  ```php
  private function destinatario(Request $request): Destinatario
  {
      $persona = $request->user();
      abort_unless($persona instanceof Model, 401);   // Illuminate\Database\Eloquent\Model

      return Destinatario::de($persona);
  }
  ```
  **No lee** `tenant`, `tenant_id`, `user_id` ni ningún identificador de persona de la petición.
  - `index`: `no_leidas` (booleano opcional), `por_pagina` (entero 1–50 opcional). Responde
    `{"data": [...], "meta": {"no_leidas": <int>, "siguiente": <url|null>}}`. Las filas cuyo `comoMensaje()` es `null` se omiten.
  - `noLeidas`: `{"no_leidas": <int>}`. `marcarTodas`: `{"marcadas": <int>}`.
  - `marcar` / `eliminar`: 204, o **404** si la Action devuelve `false`.
  - `preferencias`: `{"data": <VerPreferencias>}`.
  - `cambiarPreferencia`: valida `tipo` (string, requerido, máx. 64), `canal` (`in:mail,en_app`), `activo` (boolean, requerido);
    204. `TipoDesconocido` y `PreferenciaNoEditable` → 422 con `errors.tipo` = mensaje de la excepción.
- `App\Http\Resources\NotificacionResource`: exactamente
  `id`, `tipo`, `titulo`, `cuerpo`, `url`, `nivel`, `leida_en` (ISO 8601 o `null`), `creada_en` (ISO 8601). `tipo` es la columna
  `type` **solo si** es una clave del catálogo; si no (las filas que escribe Filament guardan ahí el nombre de una clase PHP),
  es la cadena `externa`. Nunca sale un nombre de clase por la API.
- `App\Http\Middleware\ExigeAlcance` (alias `alcance` en `bootstrap/app.php`, dentro de `$middleware->alias([...])`, `:136-147`): sin persona autenticada → 401.
  Si la persona tiene el método `currentAccessToken` y devuelve algo no nulo, exige `$token->can($alcance)`; si no → 403 JSON
  `{"message": "El token no tiene el alcance requerido."}`. Sin ese método, o con token nulo (sesión propia), deja pasar.

### Adaptador Filament y preferencias

- `App\Filament\Livewire\CampanaDelPanel extends \Filament\Livewire\DatabaseNotifications`:
  - `getNotificationsQuery(): Builder|Relation` → sin persona `abort(401)`; si no,
    `Notificacion::de(Destinatario::de($persona))->orderByDesc('created_at')->orderByDesc('id')`.
  - `getNotification(DatabaseNotification $n): Notification` → si `($n->data['format'] ?? null) === 'filament'`, el del padre.
    Si no, con `$m = Notificacion::comoMensaje()` (rehidratar si `$n` no es `Notificacion`): `Notification::make($n->getKey())`
    con `->title(e($m->titulo))`, `->body($m->cuerpo === null ? null : e($m->cuerpo))`, estado según nivel
    (`info()`, `success()`, `warning()`, `danger()`), fecha como el padre, y si hay `url` una acción
    `Action::make('ver')->label('Ver')->url($m->url)->markAsRead()`. Si `$m` es `null`: título `Notificación`, sin cuerpo.
  - `getBroadcastChannel(): ?string` → `null`.
  - Los cuatro métodos que se sobrescriben o agregan llevan `#[Unexposed]`
    (`Filament\Support\Components\Attributes\Unexposed`), como los del padre: no se llaman desde el navegador
    (`vendor/filament/support/src/Livewire/MethodAccess.php:39-58`).
  - `textoParaLectores(): string` → `Sin notificaciones nuevas` (0), `1 notificación sin leer` (1), `<n> notificaciones sin leer`.
  - `render(): View` → `resources/views/filament/livewire/campana-del-panel.blade.php`: un `<div>` raíz con
    `@include('filament-notifications::database-notifications')` y, hermano,
    `<span class="fi-sr-only" role="status" aria-live="polite" aria-atomic="true">{{ $this->textoParaLectores() }}</span>`.
- `AdminPanelProvider` (tras `->unsavedChangesAlerts()`, `:93`):
  ```php
  ->databaseNotifications(livewireComponent: CampanaDelPanel::class)
  ->databaseNotificationsPolling(static function (): ?string {
      $s = (int) config('notificaciones.sondeo_segundos', 60);
      return $s <= 0 ? null : max(30, $s).'s';
  })
  ```
  y `->profile(MiPerfil::class, isSimple: false)` en lugar de `->profile(isSimple: false)` (`:71`).
- `App\Filament\Pages\Auth\MiPerfil extends \Filament\Auth\Pages\EditProfile`: sobrescribe `content(Schema $schema): Schema` para
  agregar, después de lo que ya devuelve el padre, `Section::make('Notificaciones')` con
  `Filament\Schemas\Components\Livewire::make(PreferenciasDeNotificaciones::class)`. No cambia nada más del perfil.
- `App\Livewire\PreferenciasDeNotificaciones` (componente de clase; vista `resources/views/livewire/preferencias-de-notificaciones.blade.php`):
  - `filas(): array` → `VerPreferencias` de `auth()->user()` (sin persona → `abort(401)`).
  - `cambiar(string $tipo, string $canal, bool $activo): void` → `Canal::tryFrom($canal)` nulo o
    `TipoDesconocido`/`PreferenciaNoEditable` → `addError('preferencias', <mensaje>)`; si no, `CambiarPreferencia` y
    `$this->guardado = 'Preferencia guardada.'`.
  - Vista: un `<fieldset>` por tipo con `<legend>` (etiqueta) y la descripción; una casilla `<input type="checkbox">` por canal con
    su `<label for>` («Por correo», «En el sistema»), `wire:change="cambiar('<tipo>', '<canal>', $event.target.checked)"`; las de un
    tipo crítico llevan `disabled` y el texto visible `Siempre activa: es un aviso de seguridad o legal.`; región
    `role="status" aria-live="polite"` con `$guardado` y el error de `preferencias` en texto. Casillas de 24×24 px como mínimo.
    Tailwind y componentes de Filament o del kit ya publicados; **no** se toca `hefesto-laravel-ui`.
- Traducciones: si `lang/vendor/filament-notifications/es` y `lang/vendor/filament-panels/es` no traen los textos de la campana
  en español, el paquete ya los incluye (`vendor/filament/*/resources/lang/es`): no se copian.

### Retención

- `App\Console\Commands\DepurarNotificaciones`, firma `notificaciones:depurar`: borra por lotes de 1000 (`chunkById` sobre `id` no
  sirve con UUID ordenado al azar: usar bucle `limit(1000)->delete()` hasta 0) las leídas con
  `read_at < now()->subDays(leidas_dias)` y cualquiera con `created_at < now()->subDays(maximo_dias)`. Con un plazo ≤ 0 esa regla
  no borra nada. Imprime `Notificaciones borradas: <n>` y sale 0. El tamaño del lote es la constante pública
  `DepurarNotificaciones::LOTE = 1000` y **toda** sentencia `DELETE` sobre `notifications` que emite el comando lleva ese
  `LIMIT`: un `->delete()` sin `limit()` sobre una tabla grande bloquea la bandeja y, si se corta por tiempo, la poda de datos
  personales no corre nunca. Cada regla hace su propio bucle (`do { $n = $consulta->limit(self::LOTE)->delete(); } while ($n > 0)`).
- `routes/console.php`: `Schedule::command('notificaciones:depurar')->dailyAt('03:10')->withoutOverlapping();` con su comentario
  de porqué, como los de `:60-77`.

## Preparación (no se commitea salvo `pest.sh` y las ayudas)

- `vendor/` no existe en el worktree y el `composer.lock` es **idéntico** al de `~/ai-worktrees/hefesto-ci-guardia-token`
  (comprobar con `cmp`). Copiarlo: `~/bin/carga-segura u1-vendor -- cp -a ~/ai-worktrees/hefesto-ci-guardia-token/vendor ./vendor`.
  Si el `cmp` difiere, `composer install` por `carga-segura`. `vendor/` está en `.gitignore`.
- `.superpowers/minimax/nucleo-notificaciones-inapp/pest.sh` (ya escrito y versionado): corre Pest en la imagen
  `hefesto-scaffold-app:release-20261122` contra una MariaDB 11 desechable y propia del carril (contenedor
  `u1-notif-mariadb-test`, 127.0.0.1:33731). Su clave y la `APP_KEY` se generan solas y viven fuera del repo
  (`~/.local/state/hefesto-u1-notificaciones/`). **No usar `sistema_test` ni `make test`.** Levanta además un PostgreSQL 17
  desechable (`u1-notif-pg-test`, 127.0.0.1:33732) y declara `PORTABILIDAD_MARIADB_*` y `PORTABILIDAD_PGSQL_*` contra bases
  `sistema_portabilidad_test` propias: sin eso `MigracionesPortablesTest` se **salta** los dos motores
  (`tests/Feature/MigracionesPortablesTest.php:89-94`) y la portabilidad quedaría en verde sin haberse probado. Al terminar el
  carril: `docker stop u1-notif-mariadb-test u1-notif-pg-test`. El script se niega (salida 4) si su directorio de estado o
  alguno de sus tres archivos es un enlace simbólico, y lo comprueba **antes** de crear, cambiar permisos o escribir.
  **El constructor no edita `pest.sh`.**
- Ayudas de test `tests/Feature/Notificaciones/ayudas.php` (se cargan con `require_once __DIR__.'/ayudas.php';`, todo dentro de
  `if (! function_exists('conTenant')) { ... }`):

```php
<?php

use App\Models\User;
use App\Notificaciones\Acciones\Notificar;
use App\Notificaciones\Contratos\ResuelveTenant;
use App\Notificaciones\MensajeEnApp;
use App\Notificaciones\Modelos\Notificacion;
use App\Notificaciones\RecibeNotificaciones;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Foundation\Auth\User as Autenticable;
use Illuminate\Notifications\Notifiable;
use Illuminate\Support\Str;

if (! function_exists('conTenant')) {
    /** Resolvedor de prueba: el tenant lo fija el test, nunca la petición. */
    final class TenantDePrueba implements ResuelveTenant
    {
        public function __construct(public ?string $tenant) {}

        public function tenantDe(Model $persona): ?string
        {
            return $this->tenant;
        }
    }

    /**
     * Una cuenta de OTRO guard sobre la misma tabla `users`: misma clave que una persona del staff,
     * distinta clase morfológica. Es el peor caso de choque entre guards.
     */
    class ClienteDePrueba extends Autenticable
    {
        use Notifiable, RecibeNotificaciones;

        protected $table = 'users';

        protected $guarded = [];
    }

    /** Una persona que entra con un token de acceso. Expone lo mismo que Sanctum (`currentAccessToken()->can()`). */
    class PersonaConToken extends User
    {
        protected $table = 'users';

        /** @var list<string> */
        public array $alcances = [];

        /** Sesión propia de un modelo que SABE de tokens (el caso de Sanctum con cookie): no hay token. */
        public bool $sinToken = false;

        public function getMorphClass(): string
        {
            return (new User)->getMorphClass();
        }

        public function currentAccessToken(): ?object
        {
            if ($this->sinToken) {
                return null;
            }

            return new class($this->alcances)
            {
                /** @param list<string> $alcances */
                public function __construct(private array $alcances) {}

                public function can(string $alcance): bool
                {
                    return in_array($alcance, $this->alcances, true);
                }
            };
        }
    }

    function conTenant(?string $tenant): void
    {
        app()->instance(ResuelveTenant::class, new TenantDePrueba($tenant));
    }

    function mensaje(string $titulo = 'Importación terminada', ?string $cuerpo = '118 filas importadas, 3 con errores.', ?string $url = '/admin', string $nivel = 'info'): MensajeEnApp
    {
        return new MensajeEnApp($titulo, $cuerpo, $url, $nivel);
    }

    /** Avisa por el dominio y devuelve la fila creada (el título tiene que ser único en el test). */
    function avisar(Model $persona, string $titulo, ?string $tenant = null, string $tipo = 'tareas.terminada'): Notificacion
    {
        app(Notificar::class)($persona, $tipo, mensaje($titulo), $tenant);

        return Notificacion::query()
            ->where('notifiable_type', $persona->getMorphClass())
            ->where('notifiable_id', $persona->getKey())
            ->get()
            ->firstOrFail(fn (Notificacion $n): bool => ($n->data['titulo'] ?? null) === $titulo);
    }

    /** Inserta una fila con fechas a mano (para la poda). */
    function filaAntigua(Model $persona, ?string $leidaHaceDias, int $creadaHaceDias): string
    {
        $id = (string) Str::uuid();
        Notificacion::query()->insert([
            'id' => $id,
            'type' => 'tareas.terminada',
            'notifiable_type' => $persona->getMorphClass(),
            'notifiable_id' => $persona->getKey(),
            'tenant_id' => null,
            'data' => json_encode(['formato' => 'hefesto.v1', 'titulo' => 'Vieja', 'cuerpo' => null, 'url' => null, 'nivel' => 'info']),
            'read_at' => $leidaHaceDias === null ? null : now()->subDays((int) $leidaHaceDias),
            'created_at' => now()->subDays($creadaHaceDias),
            'updated_at' => now()->subDays($creadaHaceDias),
        ]);

        return $id;
    }

    function clienteDe(User $persona): ClienteDePrueba
    {
        return ClienteDePrueba::query()->findOrFail($persona->getKey());
    }

    /** @param list<string> $alcances */
    function conToken(User $persona, array $alcances): PersonaConToken
    {
        $p = PersonaConToken::query()->findOrFail($persona->getKey());
        $p->alcances = $alcances;

        return $p;
    }
}
```

Todos los tests del carril usan `uses(RefreshDatabase::class);` y viven en `tests/Feature/Notificaciones/`.

### Carga del Xeon (regla del carril, sin excepción)

Todo lo pesado (Pest, PHPStan, `cp` de `vendor/`, `composer`) va por `~/bin/carga-segura`, **un trabajo a la vez y sin anidar**.
**Prohibido** definir, exportar o anteponer `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO` (ni ninguna otra `CARGA_MAX*`) en un
comando, en un script o en el entorno: el cupo es el del host. Si `carga-segura` hace esperar, se espera. El arquitecto busca
`CARGA_MAX` en `verificacion.txt` al revisar y rechaza la entrega si aparece. Tampoco se toca la skill del arquitecto, ni
`verificar.sh`, ni `pest.sh`, para hacer pasar una verificación.

## Tarea 1 — Configuración, catálogo, objetos de valor, tablas y modelos

Archivos: `config/notificaciones.php`, `.env.example`, `app/Notificaciones/{Canal,TipoDeNotificacion,CatalogoDeTipos,SinTenant,Destinatario,MensajeEnApp}.php`,
`app/Notificaciones/Excepciones/*`, `app/Notificaciones/Contratos/ResuelveTenant.php`, `app/Notificaciones/Modelos/*`, las dos
migraciones, `AppServiceProvider::register()` (solo el `bind` de `ResuelveTenant`), `tests/Feature/Notificaciones/ayudas.php`.
En esta tarea `Canal::driver()` de `EnApp` puede devolver la cadena `App\Notificaciones\CanalEnApp` aunque la clase llegue en la Tarea 2.

Test `tests/Feature/Notificaciones/CatalogoYEsquemaTest.php`:

```php
<?php

use App\Models\User;
use App\Notificaciones\Canal;
use App\Notificaciones\CatalogoDeTipos;
use App\Notificaciones\Contratos\ResuelveTenant;
use App\Notificaciones\Destinatario;
use App\Notificaciones\Excepciones\TipoDesconocido;
use App\Notificaciones\MensajeEnApp;
use App\Notificaciones\Modelos\Notificacion;
use App\Notificaciones\SinTenant;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Schema;

require_once __DIR__.'/ayudas.php';

uses(RefreshDatabase::class);

it('el catálogo trae los cinco tipos del núcleo, en orden', function () {
    $tipos = app(CatalogoDeTipos::class)->todos();

    expect(array_keys($tipos))->toBe([
        'seguridad.codigo_mfa', 'seguridad.restablecer_contrasena', 'cuenta.bienvenida', 'privacidad.aviso', 'tareas.terminada',
    ]);
    expect($tipos['seguridad.codigo_mfa']->critica)->toBeTrue()
        ->and($tipos['seguridad.codigo_mfa']->canales)->toBe([Canal::Correo])
        ->and($tipos['seguridad.restablecer_contrasena']->canales)->toBe([Canal::Correo])
        ->and($tipos['privacidad.aviso']->critica)->toBeTrue()
        ->and($tipos['privacidad.aviso']->canales)->toBe([Canal::Correo, Canal::EnApp])
        ->and($tipos['tareas.terminada']->critica)->toBeFalse()
        ->and($tipos['tareas.terminada']->canales)->toBe([Canal::EnApp, Canal::Correo])
        ->and($tipos['tareas.terminada']->porOmision)->toBe([Canal::EnApp])
        ->and($tipos['tareas.terminada']->etiqueta)->toBe('Tareas en segundo plano terminadas')
        ->and($tipos['tareas.terminada']->admite(Canal::Correo))->toBeTrue()
        ->and($tipos['seguridad.codigo_mfa']->admite(Canal::EnApp))->toBeFalse();
});

it('solo lo no crítico es configurable', function () {
    $claves = array_map(fn ($t): string => $t->clave, app(CatalogoDeTipos::class)->configurables());

    expect($claves)->toBe(['tareas.terminada']);
});

it('un tipo que no existe se rechaza', function () {
    expect(app(CatalogoDeTipos::class)->existe('no.existe'))->toBeFalse();
    app(CatalogoDeTipos::class)->obtener('no.existe');
})->throws(TipoDesconocido::class);

it('un sistema generado suma sus tipos por configuración', function () {
    // La clave lleva un punto: config()->set('notificaciones.tipos.pedidos.nuevo', …) la ANIDARÍA. Se reemplaza el arreglo entero.
    config()->set('notificaciones.tipos', config('notificaciones.tipos') + ['pedidos.nuevo' => [
        'etiqueta' => 'Pedido nuevo', 'descripcion' => 'Llegó un pedido.', 'canales' => ['en_app'], 'por_omision' => ['en_app'], 'critica' => false,
    ]]);

    expect(app(CatalogoDeTipos::class)->obtener('pedidos.nuevo')->canales)->toBe([Canal::EnApp]);
});

it('ningún secreto de seguridad admite la bandeja', function () {
    foreach (app(CatalogoDeTipos::class)->todos() as $clave => $tipo) {
        if (str_starts_with($clave, 'seguridad.')) {
            expect($tipo->admite(Canal::EnApp))->toBeFalse("{$clave} guardaría un secreto en la tabla notifications");
        }
    }
});

it('el dominio no depende de Filament, de Inertia ni de la petición', function () {
    $archivos = iterator_to_array(new RegexIterator(
        new RecursiveIteratorIterator(new RecursiveDirectoryIterator(app_path('Notificaciones'))), '/\.php$/'
    ));

    expect($archivos)->not->toBeEmpty();

    foreach ($archivos as $archivo) {
        $codigo = (string) file_get_contents((string) $archivo);
        // toContain es variádico: el archivo va en el mensaje de toBeFalse, no como segundo argumento.
        foreach (['Filament\\', 'Inertia\\', 'Illuminate\\Http\\Request'] as $prohibido) {
            expect(str_contains($codigo, $prohibido))->toBeFalse("{$archivo} menciona {$prohibido}");
        }
    }
});

it('sin resolvedor propio no hay tenant', function () {
    $persona = User::factory()->create();

    expect(app(ResuelveTenant::class))->toBeInstanceOf(SinTenant::class);

    $d = Destinatario::de($persona);

    expect($d->tenantId)->toBeNull()
        ->and($d->tipo())->toBe($persona->getMorphClass())
        ->and($d->id())->toBe($persona->getKey());
});

it('el tenant del destinatario sale del resolvedor', function () {
    conTenant('acme');

    expect(Destinatario::de(User::factory()->create())->tenantId)->toBe('acme');
});

it('un tenant con forma rara se rechaza', function (string $tenant) {
    new Destinatario(User::factory()->create(), $tenant);
})->with(['', 'con espacio', "acme'--", str_repeat('a', 65)])->throws(InvalidArgumentException::class);

it('el mensaje guarda cuatro campos y nada más', function () {
    $m = new MensajeEnApp('Importación terminada', '118 filas importadas, 3 con errores.', '/admin/importaciones/42', 'aviso');

    expect($m->aArreglo())->toBe([
        'titulo' => 'Importación terminada',
        'cuerpo' => '118 filas importadas, 3 con errores.',
        'url' => '/admin/importaciones/42',
        'nivel' => 'aviso',
    ]);
    expect(MensajeEnApp::desdeArreglo(['formato' => 'hefesto.v1', 'colado' => 'x'] + $m->aArreglo())->aArreglo())->toBe($m->aArreglo());
});

it('acepta rutas internas', function (?string $url) {
    expect((new MensajeEnApp('Listo', null, $url))->url)->toBe($url);
})->with([null, '/', '/admin/importaciones/42', '/a-b_c/d.e~f']);

it('rechaza una dirección que no sea una ruta interna', function (string $url) {
    new MensajeEnApp('Listo', null, $url);
})->with([
    'https://malo.example/x', '//malo.example', '/\\malo.example', 'javascript:alert(1)', 'admin', '/con espacio', '',
    '/a?b=1', '/restablecer?testigo', '/a#c', '/personas/ana@correo-falso.cl', '/a%2Fb',
])->throws(InvalidArgumentException::class, 'La dirección tiene que ser una ruta interna.');

it('rechaza enlaces en el texto', function (string $titulo, ?string $cuerpo) {
    new MensajeEnApp($titulo, $cuerpo);
})->with([
    ['Entra a https://malo.example', null],
    ['Listo', 'Mira [esto](http://malo.example/x)'],
    ['Listo', 'Visita www.malo.example'],
])->throws(InvalidArgumentException::class, 'El mensaje no puede llevar enlaces: usa la dirección interna.');

it('desdeArreglo rechaza formas inválidas sin reventar', function (array $datos) {
    MensajeEnApp::desdeArreglo($datos);
})->with([
    'título arreglo' => [['titulo' => ['x'], 'cuerpo' => null, 'url' => null, 'nivel' => 'info']],
    'sin título' => [['cuerpo' => 'algo', 'url' => null, 'nivel' => 'info']],
    'cuerpo numérico' => [['titulo' => 'Listo', 'cuerpo' => 5, 'url' => null, 'nivel' => 'info']],
    'nivel nulo' => [['titulo' => 'Listo', 'cuerpo' => null, 'url' => null, 'nivel' => null]],
])->throws(InvalidArgumentException::class);

it('rechaza datos personales en el texto', function (string $titulo, ?string $cuerpo) {
    new MensajeEnApp($titulo, $cuerpo);
})->with([
    ['Importaste a ana@correo-falso.cl', null],
    ['Listo', 'Falló la fila de 12.345.678-5'],
    ['Listo', 'RUT 12345678-k con error'],
])->throws(InvalidArgumentException::class, 'El mensaje no puede llevar datos personales (correo o RUT).');

it('rechaza títulos, cuerpos y niveles fuera de regla', function (string $titulo, ?string $cuerpo, string $nivel) {
    new MensajeEnApp($titulo, $cuerpo, null, $nivel);
})->with([
    ['', null, 'info'],
    ['   ', null, 'info'],
    [str_repeat('a', 121), null, 'info'],
    ['Listo', str_repeat('a', 501), 'info'],
    ['Listo', null, 'critico'],
])->throws(InvalidArgumentException::class);

it('acepta los límites exactos', function () {
    $m = new MensajeEnApp(str_repeat('á', 120), str_repeat('é', 500), null, 'error');

    expect(mb_strlen($m->titulo))->toBe(120)->and(mb_strlen((string) $m->cuerpo))->toBe(500);
});

it('las tablas traen el tenant y los índices de la bandeja', function () {
    expect(Schema::hasColumns('notifications', ['id', 'type', 'notifiable_type', 'notifiable_id', 'tenant_id', 'data', 'read_at', 'created_at']))->toBeTrue();
    expect(Schema::hasColumns('notification_preferences', ['notifiable_type', 'notifiable_id', 'tipo', 'canal', 'activo']))->toBeTrue();

    $indices = collect(Schema::getIndexes('notifications'))->pluck('columns')->all();

    expect($indices)->toContain(['notifiable_type', 'notifiable_id', 'tenant_id', 'read_at'])
        ->and($indices)->toContain(['notifiable_type', 'notifiable_id', 'created_at'])
        ->and($indices)->toContain(['created_at']);

    $unicos = collect(Schema::getIndexes('notification_preferences'))->where('unique', true)->pluck('columns')->all();

    expect($unicos)->toContain(['notifiable_type', 'notifiable_id', 'tipo', 'canal']);
});

it('data es JSON de verdad (Postgres no consulta rutas sobre text)', function () {
    $migracion = collect(glob(database_path('migrations/*_create_notifications_table.php')) ?: [])->first();

    expect($migracion)->not->toBeNull()
        ->and((string) file_get_contents((string) $migracion))->toContain("json('data')");
});

it('la consulta del dominio filtra por persona, clase y tenant', function () {
    $ana = User::factory()->create();
    $sql = Notificacion::de(new Destinatario($ana, 'acme'))->toSql();
    $sinTenant = Notificacion::de(new Destinatario($ana))->toSql();

    expect($sql)->toContain('notifiable_type')->toContain('notifiable_id')->toContain('tenant_id')
        ->and(strtolower($sinTenant))->toContain('is null');
});
```

Verificación:
- `bash $S/verificar.sh nucleo-notificaciones-inapp 1 --rojo '~/bin/carga-segura u1-t1 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones/CatalogoYEsquemaTest.php'`
- `bash $S/verificar.sh nucleo-notificaciones-inapp 1 '~/bin/carga-segura u1-t1 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones/CatalogoYEsquemaTest.php tests/Feature/EnvExampleCompletoTest.php tests/Feature/ConfiguracionPresenteTest.php tests/Feature/SupresionCoherenteConElEsquemaTest.php'`
- `bash $S/verificar.sh nucleo-notificaciones-inapp 1 'set -o pipefail; ~/bin/carga-segura u1-t1-portable -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/MigracionesPortablesTest.php 2>&1 | tee /dev/stderr | { ! grep -q "Sin host para"; }'`
  (las migraciones nuevas corren y se revierten en MariaDB **y** en PostgreSQL; si algún motor se salta, el comando falla).

## Tarea 2 — Canales, preferencias, lo crítico y la interfaz `Notificar`

Archivos: `app/Notificaciones/{CanalEnApp,ResolutorDeCanales,RecibeNotificaciones}.php`, `app/Notificaciones/Avisos/AvisoEnApp.php`,
`app/Notificaciones/Acciones/{Notificar,VerPreferencias,CambiarPreferencia}.php`, `app/Notifications/SystemNotification.php` y sus
tres subclases (solo `tipo()`), `app/Models/User.php` (solo el trait), `resources/views/emails/aviso.blade.php`.

Test `tests/Feature/Notificaciones/CanalesYPreferenciasTest.php`:

```php
<?php

use App\Models\User;
use App\Notificaciones\Acciones\CambiarPreferencia;
use App\Notificaciones\Acciones\Notificar;
use App\Notificaciones\Acciones\VerPreferencias;
use App\Notificaciones\Avisos\AvisoEnApp;
use App\Notificaciones\Canal;
use App\Notificaciones\CanalEnApp;
use App\Notificaciones\CatalogoDeTipos;
use App\Notificaciones\Excepciones\PreferenciaNoEditable;
use App\Notificaciones\Excepciones\TipoDesconocido;
use App\Notificaciones\Modelos\Notificacion;
use App\Notificaciones\Modelos\PreferenciaDeNotificacion;
use App\Notificaciones\ResolutorDeCanales;
use App\Notifications\Auth\BienvenidaUsuarioNotification;
use App\Notifications\Auth\MfaCodeNotification;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use App\Notifications\SystemNotification;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;

require_once __DIR__.'/ayudas.php';

uses(RefreshDatabase::class);

/** Escribe una preferencia saltándose el dominio, como haría alguien con acceso a la base. */
function preferenciaAMano(User $persona, string $tipo, string $canal, bool $activo): void
{
    PreferenciaDeNotificacion::query()->create([
        'notifiable_type' => $persona->getMorphClass(), 'notifiable_id' => $persona->getKey(),
        'tipo' => $tipo, 'canal' => $canal, 'activo' => $activo,
    ]);
}

it('via() es final y lo decide el resolutor', function () {
    expect((new ReflectionMethod(SystemNotification::class, 'via'))->isFinal())->toBeTrue();
});

it('cada notificación del sistema declara un tipo del catálogo', function () {
    $catalogo = app(CatalogoDeTipos::class);

    expect($catalogo->existe((new MfaCodeNotification('123456'))->tipo()))->toBeTrue()
        ->and((new MfaCodeNotification('123456'))->tipo())->toBe('seguridad.codigo_mfa')
        ->and((new RestablecerContrasenaNotification('testigo'))->tipo())->toBe('seguridad.restablecer_contrasena')
        ->and((new BienvenidaUsuarioNotification)->tipo())->toBe('cuenta.bienvenida');

    // Ninguna subclase queda fuera: se recorren los archivos, no una lista a mano.
    $clases = collect(glob(app_path('Notifications/Auth/*.php')) ?: [])
        ->map(fn (string $ruta): string => 'App\\Notifications\\Auth\\'.basename($ruta, '.php'));

    expect($clases)->not->toBeEmpty();

    foreach ($clases as $clase) {
        $tipo = (new ReflectionClass($clase))->newInstanceWithoutConstructor()->tipo();
        expect($catalogo->existe($tipo))->toBeTrue("{$clase} declara un tipo que no está en el catálogo");
    }
});

it('el código del segundo factor sale por correo aunque la persona lo haya apagado todo', function () {
    $ana = User::factory()->create();
    preferenciaAMano($ana, 'seguridad.codigo_mfa', 'mail', false);
    preferenciaAMano($ana, 'seguridad.codigo_mfa', 'en_app', true);

    expect((new MfaCodeNotification('123456'))->via($ana))->toBe(['mail'])
        ->and((new RestablecerContrasenaNotification('testigo'))->via($ana))->toBe(['mail']);
});

it('lo crítico no consulta las preferencias', function () {
    $ana = User::factory()->create();
    DB::enableQueryLog();
    DB::flushQueryLog();

    app(ResolutorDeCanales::class)->canalesPara($ana, 'seguridad.codigo_mfa');

    expect(DB::getQueryLog())->toBe([]);
});

it('el aviso de privacidad llega por correo y por la bandeja aunque haya filas que digan que no', function () {
    $ana = User::factory()->create();
    preferenciaAMano($ana, 'privacidad.aviso', 'mail', false);
    preferenciaAMano($ana, 'privacidad.aviso', 'en_app', false);

    expect(app(ResolutorDeCanales::class)->canalesPara($ana, 'privacidad.aviso'))->toBe([Canal::Correo, Canal::EnApp]);

    Notification::fake();
    app(Notificar::class)($ana, 'privacidad.aviso', mensaje('Respondimos tu solicitud'));

    Notification::assertSentTo($ana, AvisoEnApp::class, fn (AvisoEnApp $n, array $canales): bool => $canales === ['mail', CanalEnApp::class]);
});

it('lo crítico no se puede cambiar por el dominio', function (string $tipo) {
    $ana = User::factory()->create();

    try {
        app(CambiarPreferencia::class)($ana, $tipo, Canal::Correo, false);
        $this->fail('Se aceptó apagar un aviso crítico');
    } catch (PreferenciaNoEditable $e) {
        expect($e->getMessage())->toBe('Este aviso no se puede desactivar: es de seguridad o legal.');
    }

    expect(PreferenciaDeNotificacion::query()->count())->toBe(0);
})->with(['seguridad.codigo_mfa', 'seguridad.restablecer_contrasena', 'cuenta.bienvenida', 'privacidad.aviso']);

it('un tipo desconocido no se puede configurar', function () {
    app(CambiarPreferencia::class)(User::factory()->create(), 'no.existe', Canal::Correo, true);
})->throws(TipoDesconocido::class);

it('no se enciende un canal que el tipo no admite', function () {
    config()->set('notificaciones.tipos', config('notificaciones.tipos') + ['prueba.solo_bandeja' => [
        'etiqueta' => 'Prueba', 'descripcion' => 'Prueba.', 'canales' => ['en_app'], 'por_omision' => ['en_app'], 'critica' => false,
    ]]);

    app(CambiarPreferencia::class)(User::factory()->create(), 'prueba.solo_bandeja', Canal::Correo, true);
})->throws(PreferenciaNoEditable::class, 'Este aviso no se envía por ese canal.');

it('sin elegir nada vale lo que dice el tipo, y cada cambio se respeta', function () {
    $ana = User::factory()->create();
    $r = app(ResolutorDeCanales::class);

    expect($r->canalesPara($ana, 'tareas.terminada'))->toBe([Canal::EnApp])
        ->and($r->driversPara($ana, 'tareas.terminada'))->toBe([CanalEnApp::class]);

    app(CambiarPreferencia::class)($ana, 'tareas.terminada', Canal::Correo, true);
    expect($r->canalesPara($ana, 'tareas.terminada'))->toBe([Canal::EnApp, Canal::Correo])
        ->and($r->driversPara($ana, 'tareas.terminada'))->toBe([CanalEnApp::class, 'mail']);

    app(CambiarPreferencia::class)($ana, 'tareas.terminada', Canal::EnApp, false);
    expect($r->canalesPara($ana, 'tareas.terminada'))->toBe([Canal::Correo]);

    app(CambiarPreferencia::class)($ana, 'tareas.terminada', Canal::Correo, false);
    expect($r->canalesPara($ana, 'tareas.terminada'))->toBe([]);

    // Cambiar dos veces lo mismo no duplica filas.
    app(CambiarPreferencia::class)($ana, 'tareas.terminada', Canal::Correo, false);
    expect(PreferenciaDeNotificacion::query()->count())->toBe(2);
});

it('las preferencias de una persona no tocan a otra', function () {
    $ana = User::factory()->create();
    $beto = User::factory()->create();

    app(CambiarPreferencia::class)($ana, 'tareas.terminada', Canal::EnApp, false);

    expect(app(ResolutorDeCanales::class)->canalesPara($beto, 'tareas.terminada'))->toBe([Canal::EnApp]);
});

it('resolver los canales cuesta una sola consulta', function () {
    $ana = User::factory()->create();
    app(CambiarPreferencia::class)($ana, 'tareas.terminada', Canal::Correo, true);
    DB::enableQueryLog();
    DB::flushQueryLog();

    app(ResolutorDeCanales::class)->canalesPara($ana, 'tareas.terminada');

    expect(count(DB::getQueryLog()))->toBe(1);
});

it('Notificar deja una fila neutra en la bandeja', function () {
    $ana = User::factory()->create();

    $fila = avisar($ana, 'Importación terminada');

    expect($fila->type)->toBe('tareas.terminada')
        ->and($fila->tenant_id)->toBeNull()
        ->and($fila->read_at)->toBeNull()
        ->and($fila->notifiable_type)->toBe($ana->getMorphClass())
        ->and((int) $fila->notifiable_id)->toBe($ana->getKey());

    $datos = $fila->data;
    ksort($datos);
    expect($datos)->toBe([
        'cuerpo' => '118 filas importadas, 3 con errores.',
        'formato' => 'hefesto.v1',
        'nivel' => 'info',
        'titulo' => 'Importación terminada',
        'url' => '/admin',
    ]);
});

it('la fila no guarda el correo ni el nombre de la persona', function () {
    $ana = User::factory()->create(['name' => 'Ana Prueba Única', 'email' => 'ana.unica@correo-falso.cl']);
    avisar($ana, 'Exportación lista');

    $crudo = (string) json_encode(DB::table('notifications')->get());

    expect($crudo)->not->toContain('ana.unica@correo-falso.cl')->and($crudo)->not->toContain('Ana Prueba Única');
});

it('el tenant viaja explícito desde un job, o sale del resolvedor', function () {
    $ana = User::factory()->create();

    expect(avisar($ana, 'Con tenant explícito', 'acme')->tenant_id)->toBe('acme');

    conTenant('beta');
    expect(avisar($ana, 'Con tenant del resolvedor')->tenant_id)->toBe('beta');
});

it('con la bandeja apagada no se guarda nada', function () {
    $ana = User::factory()->create();
    app(CambiarPreferencia::class)($ana, 'tareas.terminada', Canal::EnApp, false);

    app(Notificar::class)($ana, 'tareas.terminada', mensaje('No debería quedar'));

    expect(Notificacion::query()->count())->toBe(0);
});

it('los secretos de seguridad nunca llegan a la bandeja', function () {
    $ana = User::factory()->create();

    $ana->notify(new MfaCodeNotification('654321'));
    $ana->notify(new RestablecerContrasenaNotification('testigo-secreto-unico'));

    expect(Notificacion::query()->count())->toBe(0);
    expect((string) json_encode(DB::table('notifications')->get()))->not->toContain('654321')->not->toContain('testigo-secreto-unico');
});

it('un aviso de bandeja no se puede armar con un tipo de seguridad ni con uno inventado', function (string $tipo, string $excepcion) {
    expect(fn () => new AvisoEnApp($tipo, mensaje()))->toThrow($excepcion);
})->with([
    ['seguridad.codigo_mfa', InvalidArgumentException::class],
    ['seguridad.restablecer_contrasena', InvalidArgumentException::class],
    ['no.existe', TipoDesconocido::class],
]);

it('el correo del aviso lleva el título y ningún dato de más', function () {
    $ana = User::factory()->create(['email' => 'ana.unica@correo-falso.cl']);
    $correo = (new AvisoEnApp('tareas.terminada', mensaje('Importación terminada')))->toMail($ana);

    expect($correo->subject)->toContain('Importación terminada');
    expect((string) $correo->render())->toContain('118 filas importadas, 3 con errores.')
        ->not->toContain('ana.unica@correo-falso.cl');
});

it('el correo no convierte el texto en enlaces, imágenes ni formato', function () {
    $ana = User::factory()->create();
    $mensaje = new App\Notificaciones\MensajeEnApp('[clic aquí](/otra) *ya*', '![x](/logo.png) <b>negrita</b> `código` # no es título', '/admin');

    $html = (string) (new AvisoEnApp('tareas.terminada', $mensaje))->toMail($ana)->render();

    expect($html)->not->toContain('href="/otra"')
        ->and($html)->not->toContain('src="/logo.png"')
        ->and($html)->not->toContain('<b>negrita</b>')
        ->and($html)->not->toContain('<em>ya</em>')
        ->and($html)->not->toContain('<code>código</code>')
        ->and($html)->toContain('clic aquí')
        ->and($html)->toContain(url('/admin'));

    expect(AvisoEnApp::sinMarkdown('[a](b) *c* _d_ `e` <f> #g'))->toBe('\\[a\\]\\(b\\) \\*c\\* \\_d\\_ \\`e\\` \\<f\\> \\#g');
});

it('VerPreferencias describe cada tipo con su valor efectivo', function () {
    $ana = User::factory()->create();
    app(CambiarPreferencia::class)($ana, 'tareas.terminada', Canal::Correo, true);

    $filas = collect(app(VerPreferencias::class)($ana))->keyBy('tipo');

    expect($filas->keys()->all())->toBe(array_keys(app(CatalogoDeTipos::class)->todos()));
    expect($filas['tareas.terminada'])->toBe([
        'tipo' => 'tareas.terminada',
        'etiqueta' => 'Tareas en segundo plano terminadas',
        'descripcion' => 'Cuando termina una importación o una exportación que dejaste corriendo.',
        'critica' => false,
        'canales' => ['en_app' => ['activo' => true, 'editable' => true], 'mail' => ['activo' => true, 'editable' => true]],
    ]);
    expect($filas['seguridad.codigo_mfa']['canales'])->toBe(['mail' => ['activo' => true, 'editable' => false]])
        ->and($filas['seguridad.codigo_mfa']['critica'])->toBeTrue();
});

it('al borrar una cuenta se van sus notificaciones y sus preferencias, y solo las suyas', function () {
    $ana = User::factory()->create();
    $beto = User::factory()->create();
    avisar($ana, 'De Ana');
    avisar($ana, 'De Ana en acme', 'acme');
    avisar($beto, 'De Beto');
    app(CambiarPreferencia::class)($ana, 'tareas.terminada', Canal::Correo, true);
    app(CambiarPreferencia::class)($beto, 'tareas.terminada', Canal::Correo, true);

    $ana->delete();

    expect(Notificacion::query()->pluck('notifiable_id')->map(fn ($id): int => (int) $id)->all())->toBe([$beto->getKey()])
        ->and(PreferenciaDeNotificacion::query()->pluck('notifiable_id')->map(fn ($id): int => (int) $id)->all())->toBe([$beto->getKey()]);
});
```

Verificación:
- `bash $S/verificar.sh nucleo-notificaciones-inapp 2 --rojo '~/bin/carga-segura u1-t2 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones/CanalesYPreferenciasTest.php'`
- `bash $S/verificar.sh nucleo-notificaciones-inapp 2 '~/bin/carga-segura u1-t2 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones tests/Feature/MfaCodeNotificationSeEnviaTest.php tests/Feature/MfaReenvioDeCodigoTest.php tests/Feature/CorreosDeCuentaTest.php tests/Feature/CorreoRestablecerContrasenaTest.php tests/Feature/SecretosFueraDeLaColaTest.php tests/Feature/UserResourceEliminacionTest.php'`

## Tarea 3 — Acciones de la bandeja, policy y aislamiento por persona, tenant y guard

Archivos: `app/Notificaciones/Acciones/{ListarNotificaciones,ContarNoLeidas,MarcarLeida,MarcarTodasLeidas,EliminarNotificacion}.php`,
`app/Notificaciones/Politicas/NotificacionPolicy.php`, `AppServiceProvider::boot()` (solo `Gate::policy`).

Test `tests/Feature/Notificaciones/AislamientoTest.php`:

```php
<?php

use App\Models\User;
use App\Notificaciones\Acciones\ContarNoLeidas;
use App\Notificaciones\Acciones\EliminarNotificacion;
use App\Notificaciones\Acciones\ListarNotificaciones;
use App\Notificaciones\Acciones\MarcarLeida;
use App\Notificaciones\Acciones\MarcarTodasLeidas;
use App\Notificaciones\Destinatario;
use App\Notificaciones\Modelos\Notificacion;
use App\Notificaciones\Politicas\NotificacionPolicy;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Gate;
use Spatie\Permission\Models\Role;

require_once __DIR__.'/ayudas.php';

uses(RefreshDatabase::class);

/** @return list<string> títulos que ve ese destinatario */
function titulosDe(Destinatario $d): array
{
    return collect(app(ListarNotificaciones::class)($d)->items())
        ->map(fn (Notificacion $n): string => (string) $n->data['titulo'])
        ->sort()->values()->all();
}

beforeEach(function () {
    $this->ana = User::factory()->create();
    $this->beto = User::factory()->create();
});

it('cada persona ve solo lo suyo', function () {
    avisar($this->ana, 'De Ana');
    avisar($this->beto, 'De Beto');

    expect(titulosDe(Destinatario::de($this->ana)))->toBe(['De Ana'])
        ->and(titulosDe(Destinatario::de($this->beto)))->toBe(['De Beto'])
        ->and(app(ContarNoLeidas::class)(Destinatario::de($this->ana)))->toBe(1);
});

it('IDOR entre personas: no se marca ni se borra la notificación de otro', function () {
    $deBeto = avisar($this->beto, 'De Beto');
    $ana = Destinatario::de($this->ana);

    expect(app(MarcarLeida::class)($ana, $deBeto->getKey()))->toBeFalse()
        ->and(app(EliminarNotificacion::class)($ana, $deBeto->getKey()))->toBeFalse()
        ->and(app(MarcarTodasLeidas::class)($ana))->toBe(0);

    expect($deBeto->fresh())->not->toBeNull()
        ->and($deBeto->fresh()->read_at)->toBeNull();
});

it('lo propio sí se marca y se borra', function () {
    $una = avisar($this->ana, 'Una');
    $otra = avisar($this->ana, 'Otra');
    $ana = Destinatario::de($this->ana);

    expect(app(MarcarLeida::class)($ana, $una->getKey()))->toBeTrue()
        ->and($una->fresh()->read_at)->not->toBeNull()
        ->and(app(MarcarLeida::class)($ana, $una->getKey()))->toBeTrue()   // repetir no falla
        ->and(app(ContarNoLeidas::class)($ana))->toBe(1)
        ->and(app(MarcarTodasLeidas::class)($ana))->toBe(1)
        ->and(app(ContarNoLeidas::class)($ana))->toBe(0)
        ->and(app(EliminarNotificacion::class)($ana, $otra->getKey()))->toBeTrue()
        ->and(Notificacion::query()->whereKey($otra->getKey())->exists())->toBeFalse();
});

it('IDOR entre tenants: la misma persona en otro tenant no ve ni toca lo de este', function () {
    $acme = avisar($this->ana, 'En acme', 'acme');
    $beta = avisar($this->ana, 'En beta', 'beta');
    $personal = avisar($this->ana, 'Sin tenant');

    $enAcme = new Destinatario($this->ana, 'acme');
    $enBeta = new Destinatario($this->ana, 'beta');
    $sinTenant = new Destinatario($this->ana);

    expect(titulosDe($enAcme))->toBe(['En acme'])
        ->and(titulosDe($enBeta))->toBe(['En beta'])
        ->and(titulosDe($sinTenant))->toBe(['Sin tenant']);

    expect(app(MarcarLeida::class)($enAcme, $beta->getKey()))->toBeFalse()
        ->and(app(EliminarNotificacion::class)($enAcme, $beta->getKey()))->toBeFalse()
        ->and(app(MarcarLeida::class)($enAcme, $personal->getKey()))->toBeFalse()
        ->and(app(MarcarLeida::class)($sinTenant, $acme->getKey()))->toBeFalse()
        ->and(app(MarcarTodasLeidas::class)($enAcme))->toBe(1);

    expect($beta->fresh()->read_at)->toBeNull()
        ->and($personal->fresh()->read_at)->toBeNull()
        ->and($acme->fresh()->read_at)->not->toBeNull();
});

it('el tenant activo sale del resolvedor y no de quien llama', function () {
    avisar($this->ana, 'En acme', 'acme');
    avisar($this->ana, 'En beta', 'beta');

    conTenant('beta');

    expect(titulosDe(Destinatario::de($this->ana)))->toBe(['En beta']);
});

it('IDOR entre guards: una cuenta de cliente con la misma clave no ve ni toca lo del staff', function () {
    $delStaff = avisar($this->ana, 'Del staff');
    $cliente = clienteDe($this->ana);          // misma fila, misma clave, otra clase
    $delCliente = avisar($cliente, 'Del cliente');

    expect($cliente->getKey())->toBe($this->ana->getKey())
        ->and($cliente->getMorphClass())->not->toBe($this->ana->getMorphClass());

    expect(titulosDe(Destinatario::de($cliente)))->toBe(['Del cliente'])
        ->and(titulosDe(Destinatario::de($this->ana)))->toBe(['Del staff'])
        ->and(app(MarcarLeida::class)(Destinatario::de($cliente), $delStaff->getKey()))->toBeFalse()
        ->and(app(EliminarNotificacion::class)(Destinatario::de($this->ana), $delCliente->getKey()))->toBeFalse()
        ->and($delStaff->fresh()->read_at)->toBeNull()
        ->and($delCliente->fresh())->not->toBeNull();
});

it('ni el super_admin lee o toca bandejas ajenas', function () {
    Role::findOrCreate('super_admin', 'web');
    $jefa = User::factory()->create();
    $jefa->assignRole('super_admin');
    $deAna = avisar($this->ana, 'De Ana');

    expect(titulosDe(Destinatario::de($jefa)))->toBe([])
        ->and(app(MarcarLeida::class)(Destinatario::de($jefa), $deAna->getKey()))->toBeFalse()
        ->and(app(EliminarNotificacion::class)(Destinatario::de($jefa), $deAna->getKey()))->toBeFalse()
        ->and($deAna->fresh()->read_at)->toBeNull();
});

it('la policy decide por pertenencia, clase y tenant', function () {
    $deAna = avisar($this->ana, 'De Ana');
    $enAcme = avisar($this->ana, 'De Ana en acme', 'acme');
    $policy = new NotificacionPolicy;

    expect(Gate::getPolicyFor(Notificacion::class))->toBeInstanceOf(NotificacionPolicy::class);

    foreach (['view', 'update', 'delete'] as $metodo) {
        expect($policy->{$metodo}($this->ana, $deAna))->toBeTrue("{$metodo}: lo propio")
            ->and($policy->{$metodo}($this->beto, $deAna))->toBeFalse("{$metodo}: lo de otra persona")
            ->and($policy->{$metodo}(clienteDe($this->ana), $deAna))->toBeFalse("{$metodo}: otro guard con la misma clave")
            ->and($policy->{$metodo}($this->ana, $enAcme))->toBeFalse("{$metodo}: otro tenant");
    }

    conTenant('acme');
    expect($policy->view($this->ana, $enAcme))->toBeTrue()
        ->and($policy->view($this->ana, $deAna))->toBeFalse();
});

it('las acciones consultan la policy además de la consulta', function () {
    $propia = avisar($this->ana, 'De Ana');
    app()->bind(NotificacionPolicy::class, fn () => new class extends NotificacionPolicy
    {
        public function pertenece(Destinatario $d, Notificacion $n): bool
        {
            return false;
        }
    });

    expect(app(MarcarLeida::class)(Destinatario::de($this->ana), $propia->getKey()))->toBeFalse()
        ->and(app(EliminarNotificacion::class)(Destinatario::de($this->ana), $propia->getKey()))->toBeFalse()
        ->and($propia->fresh())->not->toBeNull()
        ->and($propia->fresh()->read_at)->toBeNull();
});

it('pertenece compara clase, clave y tenant', function () {
    $deAna = avisar($this->ana, 'De Ana');
    $policy = new NotificacionPolicy;

    expect($policy->pertenece(new Destinatario($this->ana), $deAna))->toBeTrue()
        ->and($policy->pertenece(new Destinatario($this->beto), $deAna))->toBeFalse()
        ->and($policy->pertenece(new Destinatario($this->ana, 'acme'), $deAna))->toBeFalse()
        ->and($policy->pertenece(new Destinatario(clienteDe($this->ana)), $deAna))->toBeFalse();
});

it('un identificador que no es UUID no llega a la base', function (string $id) {
    avisar($this->ana, 'De Ana');
    DB::enableQueryLog();
    DB::flushQueryLog();

    expect(app(MarcarLeida::class)(Destinatario::de($this->ana), $id))->toBeFalse()
        ->and(app(EliminarNotificacion::class)(Destinatario::de($this->ana), $id))->toBeFalse()
        ->and(DB::getQueryLog())->toBe([]);
})->with(['1', "' OR 1=1 --", '../x', '']);

it('solo no leídas, orden y tope de página', function () {
    $this->travelTo(now()->setTime(10, 0));
    $vieja = avisar($this->ana, 'Vieja');
    $this->travelTo(now()->addMinute());
    avisar($this->ana, 'Nueva');
    app(MarcarLeida::class)(Destinatario::de($this->ana), $vieja->getKey());

    $d = Destinatario::de($this->ana);
    $todas = app(ListarNotificaciones::class)($d);
    $pendientes = app(ListarNotificaciones::class)($d, true);

    expect(collect($todas->items())->map(fn (Notificacion $n): string => $n->data['titulo'])->all())->toBe(['Nueva', 'Vieja'])
        ->and(collect($pendientes->items())->map(fn (Notificacion $n): string => $n->data['titulo'])->all())->toBe(['Nueva'])
        ->and(app(ListarNotificaciones::class)($d, false, 500)->perPage())->toBe(50)
        ->and(app(ListarNotificaciones::class)($d, false, 0)->perPage())->toBe(1);
});

it('listar veinte no hace una consulta por fila', function () {
    foreach (range(1, 20) as $i) {
        avisar($this->ana, "Aviso {$i}");
    }
    $d = Destinatario::de($this->ana);
    DB::enableQueryLog();
    DB::flushQueryLog();

    $pagina = app(ListarNotificaciones::class)($d);
    foreach ($pagina->items() as $n) {
        $n->comoMensaje();
    }
    app(ContarNoLeidas::class)($d);

    expect(count($pagina->items()))->toBe(20)
        ->and(count(DB::getQueryLog()))->toBeLessThanOrEqual(2);
});

it('comoMensaje entiende las filas propias y las de Filament, y calla ante lo desconocido', function () {
    $propia = avisar($this->ana, 'Propia');
    expect($propia->comoMensaje()?->titulo)->toBe('Propia');

    $deFilament = filaAntigua($this->ana, null, 0);
    DB::table('notifications')->where('id', $deFilament)->update([
        'data' => json_encode(['format' => 'filament', 'title' => '<b>Importación</b> lista', 'body' => '<script>x</script>3 filas', 'status' => 'warning']),
    ]);
    $m = Notificacion::query()->findOrFail($deFilament)->comoMensaje();
    expect($m?->titulo)->toBe('Importación lista')->and($m?->cuerpo)->toBe('x3 filas')->and($m?->nivel)->toBe('aviso')->and($m?->url)->toBeNull();

    $rara = filaAntigua($this->ana, null, 0);
    DB::table('notifications')->where('id', $rara)->update(['data' => json_encode(['otra' => 'cosa'])]);
    expect(Notificacion::query()->findOrFail($rara)->comoMensaje())->toBeNull();

    // Una fila propia corrupta (tipos que no calzan) tampoco revienta: se calla.
    foreach ([
        ['formato' => 'hefesto.v1', 'titulo' => ['arreglo'], 'cuerpo' => null, 'url' => null, 'nivel' => 'info'],
        ['formato' => 'hefesto.v1', 'cuerpo' => 'sin título', 'url' => null, 'nivel' => 'info'],
        ['formato' => 'hefesto.v1', 'titulo' => 'Con dirección externa', 'cuerpo' => null, 'url' => 'https://malo.example', 'nivel' => 'info'],
        ['format' => 'filament', 'title' => ['arreglo'], 'body' => 7],
    ] as $datos) {
        $corrupta = filaAntigua($this->ana, null, 0);
        DB::table('notifications')->where('id', $corrupta)->update(['data' => json_encode($datos)]);
        $fila = Notificacion::query()->findOrFail($corrupta);
        expect(in_array($fila->comoMensaje()?->titulo, [null, 'Notificación'], true))->toBeTrue(json_encode($datos));
    }
});
```

Verificación:
- `bash $S/verificar.sh nucleo-notificaciones-inapp 3 --rojo '~/bin/carga-segura u1-t3 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones/AislamientoTest.php'`
- `bash $S/verificar.sh nucleo-notificaciones-inapp 3 '~/bin/carga-segura u1-t3 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/GateBeforeUnicoTest.php tests/Feature/PoliciesDelPanelTest.php'`

## Tarea 4 — API JSON con alcances

Archivos: `app/Http/RutasDeNotificaciones.php`, `app/Http/Controllers/Api/V1/NotificacionesController.php`,
`app/Http/Resources/NotificacionResource.php`, `app/Http/Middleware/ExigeAlcance.php`, `bootstrap/app.php` (solo el alias
`alcance`), `routes/api.php` (solo el grupo nuevo, al final), `AppServiceProvider::boot()` (solo el `RateLimiter::for`).

Test `tests/Feature/Notificaciones/ApiDeNotificacionesTest.php`:

```php
<?php

use App\Models\User;
use App\Notificaciones\Acciones\CambiarPreferencia;
use App\Notificaciones\Canal;
use App\Http\Middleware\RequestContextMiddleware;
use App\Http\RutasDeNotificaciones;
use App\Notificaciones\Modelos\Notificacion;
use App\Notificaciones\Modelos\PreferenciaDeNotificacion;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Route;
use Spatie\Permission\Models\Role;

require_once __DIR__.'/ayudas.php';

uses(RefreshDatabase::class);

const API = '/api/v1/notificaciones';
const API_CLIENTE = '/_prueba/cliente/notificaciones';

beforeEach(function () {
    config()->set('mfa.enabled', true);

    // Un segundo guard, como el que traerá la cuenta de cliente (U7), con las MISMAS rutas montadas bajo él.
    config()->set('auth.providers.clientes', ['driver' => 'eloquent', 'model' => ClienteDePrueba::class]);
    config()->set('auth.guards.cliente', ['driver' => 'session', 'provider' => 'clientes']);
    Route::middleware(['web', 'auth:cliente', 'throttle:notificaciones'])
        ->prefix('_prueba/cliente/notificaciones')
        ->name('prueba.cliente.notificaciones.')
        ->group(static fn () => RutasDeNotificaciones::registrar());
    Route::getRoutes()->refreshNameLookups();
    Route::getRoutes()->refreshActionLookups();

    $this->ana = User::factory()->create(['email' => 'ana.unica@correo-falso.cl']);
    $this->beto = User::factory()->create();
});

/** La sesión de una persona del staff que ya pasó el segundo factor. */
function comoStaff(User $persona)
{
    return test()->actingAs($persona, 'web')->withSession(['auth.two_factor_verified' => true]);
}

it('sin sesión no hay nada', function () {
    $this->getJson(API)->assertUnauthorized();
    $this->postJson(API.'/leidas')->assertUnauthorized();
});

it('con contraseña pero sin segundo factor tampoco', function () {
    avisar($this->ana, 'De Ana');

    $this->actingAs($this->ana, 'web')->get(API)->assertRedirect(route('mfa.verify'));
});

it('toda ruta de notificaciones lleva segundo factor, sin caché y tope de peticiones', function () {
    $rutas = collect(Route::getRoutes())->filter(fn ($r): bool => str_starts_with($r->uri(), 'api/v1/notificaciones'));

    expect($rutas)->toHaveCount(7);

    foreach ($rutas as $ruta) {
        expect($ruta->gatherMiddleware())->toContain('mfa')->toContain('sin-cache')->toContain('auth:web')->toContain('throttle:notificaciones')
            ->toContain(RequestContextMiddleware::class);
    }

    // La configuración guarda el nombre completo de una clase que existe (un `::class` sin su `use` daría otra cadena).
    expect(config('notificaciones.api.middleware'))->toContain(RequestContextMiddleware::class)
        ->and(class_exists((string) config('notificaciones.api.middleware.0')))->toBeTrue();
});

it('la lista trae lo propio, con ocho campos y nada más', function () {
    avisar($this->ana, 'De Ana');
    avisar($this->beto, 'De Beto');

    $respuesta = comoStaff($this->ana)->getJson(API)->assertOk();

    $respuesta->assertJsonCount(1, 'data')->assertJsonPath('data.0.titulo', 'De Ana')->assertJsonPath('meta.no_leidas', 1);
    expect(array_keys($respuesta->json('data.0')))->toBe(['id', 'tipo', 'titulo', 'cuerpo', 'url', 'nivel', 'leida_en', 'creada_en'])
        ->and($respuesta->json('data.0.tipo'))->toBe('tareas.terminada')
        ->and($respuesta->json('data.0.leida_en'))->toBeNull()
        ->and($respuesta->getContent())->not->toContain('De Beto')
        ->and($respuesta->getContent())->not->toContain('ana.unica@correo-falso.cl')
        ->and($respuesta->getContent())->not->toContain('notifiable');
    expect((string) $respuesta->headers->get('Cache-Control'))->toContain('no-store');
});

it('filtra las no leídas y respeta el tope de página', function () {
    $leida = avisar($this->ana, 'Leída');
    avisar($this->ana, 'Pendiente');
    comoStaff($this->ana)->postJson(API.'/'.$leida->getKey().'/leida')->assertNoContent();

    comoStaff($this->ana)->getJson(API.'?no_leidas=1')->assertOk()->assertJsonCount(1, 'data')->assertJsonPath('data.0.titulo', 'Pendiente');
    comoStaff($this->ana)->getJson(API.'/no-leidas')->assertOk()->assertExactJson(['no_leidas' => 1]);
    comoStaff($this->ana)->getJson(API.'?por_pagina=51')->assertUnprocessable();
    comoStaff($this->ana)->getJson(API.'?por_pagina=1')->assertOk()->assertJsonCount(1, 'data');
});

it('IDOR entre personas: marcar o borrar la de otro responde 404 y no cambia nada', function () {
    $deBeto = avisar($this->beto, 'De Beto');

    comoStaff($this->ana)->postJson(API.'/'.$deBeto->getKey().'/leida')->assertNotFound();
    comoStaff($this->ana)->deleteJson(API.'/'.$deBeto->getKey())->assertNotFound();
    comoStaff($this->ana)->postJson(API.'/leidas')->assertOk()->assertExactJson(['marcadas' => 0]);

    expect($deBeto->fresh())->not->toBeNull()->and($deBeto->fresh()->read_at)->toBeNull();
});

it('IDOR por identificador: la petición no elige a la persona, la elige la sesión', function () {
    $deAna = avisar($this->ana, 'De Ana');
    $deBeto = avisar($this->beto, 'De Beto');
    $ajena = [
        'user_id' => $this->beto->getKey(), 'usuario_id' => $this->beto->getKey(), 'persona_id' => $this->beto->getKey(),
        'notifiable_id' => $this->beto->getKey(), 'notifiable_type' => $this->beto->getMorphClass(),
        'destinatario' => $this->beto->getKey(),
    ];
    $consulta = '?'.http_build_query($ajena);
    $cabeceras = ['X-User-Id' => (string) $this->beto->getKey(), 'X-Notifiable-Id' => (string) $this->beto->getKey()];

    comoStaff($this->ana)->withHeaders($cabeceras)->getJson(API.$consulta)->assertOk()
        ->assertJsonCount(1, 'data')->assertJsonPath('data.0.titulo', 'De Ana')->assertJsonPath('meta.no_leidas', 1);
    comoStaff($this->ana)->withHeaders($cabeceras)->getJson(API.'/no-leidas'.$consulta)->assertOk()->assertExactJson(['no_leidas' => 1]);

    comoStaff($this->ana)->withHeaders($cabeceras)->postJson(API.'/'.$deBeto->getKey().'/leida'.$consulta, $ajena)->assertNotFound();
    comoStaff($this->ana)->withHeaders($cabeceras)->deleteJson(API.'/'.$deBeto->getKey().$consulta, $ajena)->assertNotFound();
    comoStaff($this->ana)->withHeaders($cabeceras)->postJson(API.'/leidas'.$consulta, $ajena)->assertOk()->assertExactJson(['marcadas' => 1]);

    expect($deBeto->fresh())->not->toBeNull()
        ->and($deBeto->fresh()->read_at)->toBeNull()
        ->and($deAna->fresh()->read_at)->not->toBeNull();

    comoStaff($this->ana)->withHeaders($cabeceras)
        ->putJson(API.'/preferencias'.$consulta, [...$ajena, 'tipo' => 'tareas.terminada', 'canal' => 'en_app', 'activo' => false])
        ->assertNoContent();

    $preferencia = PreferenciaDeNotificacion::query()->sole();
    expect((int) $preferencia->notifiable_id)->toBe($this->ana->getKey())
        ->and($preferencia->notifiable_type)->toBe($this->ana->getMorphClass());

    comoStaff($this->ana)->withHeaders($cabeceras)->getJson(API.'/preferencias'.$consulta)->assertOk()
        ->assertJsonPath('data.4.canales.en_app.activo', false);
    comoStaff($this->beto)->getJson(API.'/preferencias')->assertOk()->assertJsonPath('data.4.canales.en_app.activo', true);
});

it('lo propio se marca, se marca todo y se borra', function () {
    $una = avisar($this->ana, 'Una');
    avisar($this->ana, 'Otra');

    comoStaff($this->ana)->postJson(API.'/'.$una->getKey().'/leida')->assertNoContent();
    expect($una->fresh()->read_at)->not->toBeNull();

    comoStaff($this->ana)->postJson(API.'/leidas')->assertOk()->assertExactJson(['marcadas' => 1]);
    comoStaff($this->ana)->deleteJson(API.'/'.$una->getKey())->assertNoContent();
    expect(Notificacion::query()->whereKey($una->getKey())->exists())->toBeFalse();
});

it('un identificador que no es UUID no encuentra ruta', function () {
    comoStaff($this->ana)->postJson(API.'/1/leida')->assertNotFound();
    comoStaff($this->ana)->deleteJson(API.'/abc')->assertNotFound();
});

it('IDOR entre tenants: el tenant sale del resolvedor y lo que mande la petición se ignora', function () {
    $acme = avisar($this->ana, 'En acme', 'acme');
    $beta = avisar($this->ana, 'En beta', 'beta');
    conTenant('acme');

    $respuesta = comoStaff($this->ana)
        ->withHeaders(['X-Tenant' => 'beta', 'X-Tenant-Id' => 'beta'])
        ->getJson(API.'?tenant=beta&tenant_id=beta')
        ->assertOk();

    $respuesta->assertJsonCount(1, 'data')->assertJsonPath('data.0.titulo', 'En acme');

    comoStaff($this->ana)->postJson(API.'/'.$beta->getKey().'/leida', ['tenant' => 'beta', 'tenant_id' => 'beta'])->assertNotFound();
    comoStaff($this->ana)->deleteJson(API.'/'.$beta->getKey().'?tenant=beta')->assertNotFound();

    expect($beta->fresh()->read_at)->toBeNull()->and($acme->fresh())->not->toBeNull();
});

it('ninguna ruta de notificaciones declara un parámetro de tenant ni de persona', function () {
    $parametros = collect(Route::getRoutes())
        ->filter(fn ($r): bool => str_contains($r->uri(), 'notificaciones'))
        ->flatMap(fn ($r): array => $r->parameterNames())
        ->unique()->values()->all();

    expect($parametros)->toBe(['id']);
});

// Dos tests y no uno: actingAs() no limpia el otro guard, así que en un mismo test la segunda petición
// seguiría viendo a la persona del staff en `web` y el 401 no probaría nada.
it('IDOR entre guards: la sesión del staff no entra por la puerta del cliente', function () {
    avisar($this->ana, 'Del staff');

    comoStaff($this->ana)->getJson(API_CLIENTE)->assertUnauthorized();
    comoStaff($this->ana)->postJson(API_CLIENTE.'/leidas')->assertUnauthorized();
});

it('IDOR entre guards: la sesión del cliente no entra por la puerta del staff', function () {
    avisar($this->ana, 'Del staff');
    $cliente = clienteDe($this->ana);

    $this->actingAs($cliente, 'cliente')->getJson(API)->assertUnauthorized();
    $this->actingAs($cliente, 'cliente')->withSession(['auth.two_factor_verified' => true])->getJson(API)->assertUnauthorized();
    $this->actingAs($cliente, 'cliente')->postJson(API.'/leidas')->assertUnauthorized();
});

it('IDOR entre guards: un cliente con la misma clave no ve ni toca lo del staff', function () {
    $delStaff = avisar($this->ana, 'Del staff');
    $cliente = clienteDe($this->ana);
    $delCliente = avisar($cliente, 'Del cliente');
    $otroCliente = clienteDe($this->beto);
    $delOtro = avisar($otroCliente, 'Del otro cliente');

    $respuesta = $this->actingAs($cliente, 'cliente')->getJson(API_CLIENTE)->assertOk();
    $respuesta->assertJsonCount(1, 'data')->assertJsonPath('data.0.titulo', 'Del cliente');

    $this->actingAs($cliente, 'cliente')->postJson(API_CLIENTE.'/'.$delStaff->getKey().'/leida')->assertNotFound();
    $this->actingAs($cliente, 'cliente')->deleteJson(API_CLIENTE.'/'.$delStaff->getKey())->assertNotFound();
    $this->actingAs($cliente, 'cliente')->postJson(API_CLIENTE.'/'.$delOtro->getKey().'/leida')->assertNotFound();

    comoStaff($this->ana)->getJson(API)->assertOk()->assertJsonCount(1, 'data')->assertJsonPath('data.0.titulo', 'Del staff');
    comoStaff($this->ana)->deleteJson(API.'/'.$delCliente->getKey())->assertNotFound();

    expect($delStaff->fresh()->read_at)->toBeNull()
        ->and($delOtro->fresh()->read_at)->toBeNull()
        ->and($delCliente->fresh())->not->toBeNull();
});

it('las preferencias de un cliente y las del staff con la misma clave no se mezclan', function () {
    $cliente = clienteDe($this->ana);

    $this->actingAs($cliente, 'cliente')
        ->putJson(API_CLIENTE.'/preferencias', ['tipo' => 'tareas.terminada', 'canal' => 'en_app', 'activo' => false])
        ->assertNoContent();

    comoStaff($this->ana)->getJson(API.'/preferencias')->assertOk()
        ->assertJsonPath('data.4.tipo', 'tareas.terminada')
        ->assertJsonPath('data.4.canales.en_app.activo', true);
    expect(PreferenciaDeNotificacion::query()->sole()->notifiable_type)->toBe($cliente->getMorphClass());
});

it('ni el super_admin toca la bandeja de otra persona por la API', function () {
    Role::findOrCreate('super_admin', 'web');
    $jefa = User::factory()->create();
    $jefa->assignRole('super_admin');
    $deAna = avisar($this->ana, 'De Ana');

    comoStaff($jefa)->getJson(API)->assertOk()->assertJsonCount(0, 'data');
    comoStaff($jefa)->postJson(API.'/'.$deAna->getKey().'/leida')->assertNotFound();
    comoStaff($jefa)->deleteJson(API.'/'.$deAna->getKey())->assertNotFound();
});

it('las preferencias se leen y se cambian', function () {
    comoStaff($this->ana)->getJson(API.'/preferencias')->assertOk()
        ->assertJsonCount(5, 'data')
        ->assertJsonPath('data.0.tipo', 'seguridad.codigo_mfa')
        ->assertJsonPath('data.0.critica', true)
        ->assertJsonPath('data.0.canales.mail.editable', false)
        ->assertJsonPath('data.4.canales.mail.activo', false);

    comoStaff($this->ana)->putJson(API.'/preferencias', ['tipo' => 'tareas.terminada', 'canal' => 'mail', 'activo' => true])->assertNoContent();

    comoStaff($this->ana)->getJson(API.'/preferencias')->assertJsonPath('data.4.canales.mail.activo', true);
});

it('lo crítico no se silencia por la API', function (array $cuerpo, string $campo) {
    comoStaff($this->ana)->putJson(API.'/preferencias', $cuerpo)->assertUnprocessable()->assertJsonValidationErrors([$campo]);

    expect(PreferenciaDeNotificacion::query()->count())->toBe(0);
})->with([
    'MFA' => [['tipo' => 'seguridad.codigo_mfa', 'canal' => 'mail', 'activo' => false], 'tipo'],
    'restablecer' => [['tipo' => 'seguridad.restablecer_contrasena', 'canal' => 'mail', 'activo' => false], 'tipo'],
    'privacidad' => [['tipo' => 'privacidad.aviso', 'canal' => 'en_app', 'activo' => false], 'tipo'],
    'tipo inventado' => [['tipo' => 'no.existe', 'canal' => 'mail', 'activo' => true], 'tipo'],
    'canal inventado' => [['tipo' => 'tareas.terminada', 'canal' => 'sms', 'activo' => true], 'canal'],
    'sin activo' => [['tipo' => 'tareas.terminada', 'canal' => 'mail'], 'activo'],
]);

it('un token solo hace lo que su alcance permite', function () {
    $propia = avisar($this->ana, 'De Ana');
    $sesion = ['auth.two_factor_verified' => true];

    $soloLectura = conToken($this->ana, ['notificaciones:read']);
    $this->actingAs($soloLectura, 'web')->withSession($sesion)->getJson(API)->assertOk()->assertJsonCount(1, 'data');
    $this->actingAs($soloLectura, 'web')->withSession($sesion)->getJson(API.'/preferencias')->assertOk();
    $this->actingAs($soloLectura, 'web')->withSession($sesion)->postJson(API.'/'.$propia->getKey().'/leida')->assertForbidden();
    $this->actingAs($soloLectura, 'web')->withSession($sesion)->postJson(API.'/leidas')->assertForbidden();
    $this->actingAs($soloLectura, 'web')->withSession($sesion)->deleteJson(API.'/'.$propia->getKey())->assertForbidden();
    $this->actingAs($soloLectura, 'web')->withSession($sesion)
        ->putJson(API.'/preferencias', ['tipo' => 'tareas.terminada', 'canal' => 'mail', 'activo' => true])->assertForbidden();
    expect($propia->fresh()->read_at)->toBeNull();

    $sinAlcance = conToken($this->ana, ['otra:cosa']);
    $this->actingAs($sinAlcance, 'web')->withSession($sesion)->getJson(API)->assertForbidden();
    $this->actingAs($sinAlcance, 'web')->withSession($sesion)->getJson(API.'/no-leidas')->assertForbidden();

    $soloEscritura = conToken($this->ana, ['notificaciones:write']);
    $this->actingAs($soloEscritura, 'web')->withSession($sesion)->getJson(API)->assertForbidden();
    $this->actingAs($soloEscritura, 'web')->withSession($sesion)->postJson(API.'/'.$propia->getKey().'/leida')->assertNoContent();
    expect($propia->fresh()->read_at)->not->toBeNull();
});

it('una sesión propia de un modelo que sabe de tokens pasa sin alcance (token nulo)', function () {
    $propia = avisar($this->ana, 'De Ana');
    $enSesion = conToken($this->ana, []);
    $enSesion->sinToken = true;
    $sesion = ['auth.two_factor_verified' => true];

    $this->actingAs($enSesion, 'web')->withSession($sesion)->getJson(API)->assertOk()->assertJsonCount(1, 'data');
    $this->actingAs($enSesion, 'web')->withSession($sesion)->postJson(API.'/'.$propia->getKey().'/leida')->assertNoContent();
});

it('un token con alcance tampoco cruza a otra persona', function () {
    $deBeto = avisar($this->beto, 'De Beto');
    $conTodo = conToken($this->ana, ['notificaciones:read', 'notificaciones:write']);

    $this->actingAs($conTodo, 'web')->withSession(['auth.two_factor_verified' => true])
        ->postJson(API.'/'.$deBeto->getKey().'/leida')->assertNotFound();
});

it('el tope de peticiones es por persona', function () {
    config()->set('notificaciones.api.por_minuto', 3);

    foreach (range(1, 3) as $i) {
        comoStaff($this->ana)->getJson(API.'/no-leidas')->assertOk();
    }
    comoStaff($this->ana)->getJson(API.'/no-leidas')->assertTooManyRequests();
    comoStaff($this->beto)->getJson(API.'/no-leidas')->assertOk();
});

it('una notificación escrita por Filament no expone su clase PHP', function () {
    Filament\Notifications\Notification::make()->title('Nativa de Filament')->sendToDatabase($this->ana);

    $respuesta = comoStaff($this->ana)->getJson(API)->assertOk();

    $respuesta->assertJsonCount(1, 'data')->assertJsonPath('data.0.tipo', 'externa')->assertJsonPath('data.0.titulo', 'Nativa de Filament');
    expect($respuesta->getContent())->not->toContain('Filament');
});

it('una fila con formato desconocido no rompe la lista', function () {
    avisar($this->ana, 'Buena');
    $rara = filaAntigua($this->ana, null, 0);
    Illuminate\Support\Facades\DB::table('notifications')->where('id', $rara)->update(['data' => json_encode(['otra' => 'cosa'])]);

    comoStaff($this->ana)->getJson(API)->assertOk()->assertJsonCount(1, 'data')->assertJsonPath('data.0.titulo', 'Buena');
});
```

Notas para el constructor:
- En los tests las rutas del cliente se registran en `beforeEach`; por eso el candado «7 rutas» filtra por `api/v1/notificaciones`.
- `comoStaff()` devuelve el `TestCase` con la sesión; si Pest exige tipo de retorno, usar `Illuminate\Foundation\Testing\TestCase`.
- `actingAs($persona, 'cliente')` cambia el guard por omisión de la aplicación (`shouldUse`). Por eso el grupo del núcleo lleva
  `auth:web` explícito y los tests autentican siempre con el guard nombrado: es también lo correcto en producción en cuanto
  exista un segundo guard. `TwoFactorAuthentication` usa `Auth::user()`; va después de `auth:web`, que ya fijó el guard.
- `ExigeAlcance` y el controlador leen a la persona con `$request->user()` (el guard que autenticó la ruta), nunca con un guard fijo.
- `$request->user()` puede ser `null` para PHPStan nivel 8: el controlador lo estrecha en `destinatario()` (ver «Contrato») y
  `ExigeAlcance` responde 401 antes de usarlo. Ningún método pasa `$request->user()` directo a algo que pide `Model`.
- El controlador no llama a `$request->input()`, `->query()`, `->get()`, `->all()` ni `->header()` con nombres de persona o de
  tenant; lo único que valida es `no_leidas`, `por_pagina`, `tipo`, `canal` y `activo`. El test «la petición no elige a la persona» lo fija.

Verificación:
- `bash $S/verificar.sh nucleo-notificaciones-inapp 4 --rojo '~/bin/carga-segura u1-t4 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones/ApiDeNotificacionesTest.php'`
- `bash $S/verificar.sh nucleo-notificaciones-inapp 4 '~/bin/carga-segura u1-t4 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/PantallasAutenticadasSinCacheTest.php tests/Feature/HeadlessBoundarySecurityTest.php tests/Feature/HeadlessApiAutoEndpointsTest.php tests/Feature/OnboardingControllerTest.php tests/Feature/ProxiesDeConfianzaTest.php'`

## Tarea 5 — Adaptador Filament: campana del panel y preferencias en el perfil

Archivos: `app/Filament/Livewire/CampanaDelPanel.php`, `resources/views/filament/livewire/campana-del-panel.blade.php`,
`app/Filament/Pages/Auth/MiPerfil.php`, `app/Livewire/PreferenciasDeNotificaciones.php`,
`resources/views/livewire/preferencias-de-notificaciones.blade.php`, `app/Providers/Filament/AdminPanelProvider.php`.
Antes de escribir vistas: leer `.claude/skills/blade-livewire-design/SKILL.md` y `.ai/rules/frontend-y-assets.md`.

Test `tests/Feature/Notificaciones/CampanaDelPanelTest.php`:

```php
<?php

use App\Filament\Livewire\CampanaDelPanel;
use App\Filament\Pages\Auth\MiPerfil;
use App\Livewire\PreferenciasDeNotificaciones;
use App\Models\User;
use App\Notificaciones\Acciones\Notificar;
use App\Notificaciones\MensajeEnApp;
use App\Notificaciones\Modelos\Notificacion;
use App\Notificaciones\Modelos\PreferenciaDeNotificacion;
use Filament\Facades\Filament;
use Filament\Notifications\Notification as AvisoDeFilament;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;
use Spatie\Permission\Models\Role;

require_once __DIR__.'/ayudas.php';

uses(RefreshDatabase::class);

beforeEach(function () {
    Filament::setCurrentPanel(Filament::getPanel('admin'));
    $this->ana = User::factory()->create();
    $this->beto = User::factory()->create();
});

it('el panel enciende la campana con el adaptador y sondeo acotado', function () {
    $panel = Filament::getPanel('admin');

    expect($panel->hasDatabaseNotifications())->toBeTrue()
        ->and($panel->getDatabaseNotificationsLivewireComponent())->toBe(CampanaDelPanel::class)
        ->and($panel->getDatabaseNotificationsPollingInterval())->toBe('60s')
        ->and($panel->getProfilePage())->toBe(MiPerfil::class);

    config()->set('notificaciones.sondeo_segundos', 5);
    expect($panel->getDatabaseNotificationsPollingInterval())->toBe('30s');

    config()->set('notificaciones.sondeo_segundos', 120);
    expect($panel->getDatabaseNotificationsPollingInterval())->toBe('120s');

    config()->set('notificaciones.sondeo_segundos', 0);
    expect($panel->getDatabaseNotificationsPollingInterval())->toBeNull();
});

it('la campana no abre canal de difusión: solo sondeo', function () {
    expect(Livewire::actingAs($this->ana)->test(CampanaDelPanel::class)->instance()->getBroadcastChannel())->toBeNull();
});

it('la campana muestra lo propio y nada ajeno', function () {
    avisar($this->ana, 'Importación de Ana');
    avisar($this->beto, 'Exportación de Beto');

    Livewire::actingAs($this->ana)->test(CampanaDelPanel::class)
        ->assertSee('Importación de Ana')
        ->assertDontSee('Exportación de Beto');
});

it('IDOR por la campana: marcar, desmarcar, cerrar o vaciar no alcanza lo ajeno', function () {
    $propia = avisar($this->ana, 'De Ana');
    $deBeto = avisar($this->beto, 'De Beto');
    $leidaDeBeto = avisar($this->beto, 'Leída de Beto');
    Notificacion::query()->whereKey($leidaDeBeto->getKey())->update(['read_at' => now()]);

    Livewire::actingAs($this->ana)->test(CampanaDelPanel::class)
        ->call('markNotificationAsRead', $deBeto->getKey())
        ->call('markNotificationAsUnread', $leidaDeBeto->getKey())
        ->call('removeNotification', $deBeto->getKey())
        ->call('markAllNotificationsAsRead')
        ->call('clearNotifications');

    expect($deBeto->fresh())->not->toBeNull()
        ->and($deBeto->fresh()->read_at)->toBeNull()
        ->and($leidaDeBeto->fresh()->read_at)->not->toBeNull()
        ->and(Notificacion::query()->whereKey($propia->getKey())->exists())->toBeFalse()
        ->and(Notificacion::query()->count())->toBe(2);
});

it('la campana respeta el tenant activo', function () {
    avisar($this->ana, 'En acme', 'acme');
    avisar($this->ana, 'En beta', 'beta');
    conTenant('acme');

    Livewire::actingAs($this->ana)->test(CampanaDelPanel::class)
        ->assertSee('En acme')
        ->assertDontSee('En beta')
        ->call('clearNotifications');

    expect(Notificacion::query()->pluck('tenant_id')->all())->toBe(['beta']);
});

it('las notificaciones que Filament escribe por su cuenta se ven sin tenant y se ocultan con tenant', function () {
    AvisoDeFilament::make()->title('Nativa de Filament')->sendToDatabase($this->ana);

    Livewire::actingAs($this->ana)->test(CampanaDelPanel::class)->assertSee('Nativa de Filament');

    conTenant('acme');
    Livewire::actingAs($this->ana)->test(CampanaDelPanel::class)->assertDontSee('Nativa de Filament');
});

it('el contenido se muestra como texto, no como HTML', function () {
    app(Notificar::class)($this->ana, 'tareas.terminada', new MensajeEnApp('<script>alert(1)</script> lista', '<img src=x onerror=alert(2)> cuerpo', '/admin'));

    Livewire::actingAs($this->ana)->test(CampanaDelPanel::class)
        ->assertDontSeeHtml('<script>alert(1)</script>')
        ->assertDontSeeHtml('<img src=x onerror=alert(2)>')
        ->assertSee('lista');
});

it('anuncia a los lectores de pantalla cuántas hay sin leer', function () {
    $componente = Livewire::actingAs($this->ana)->test(CampanaDelPanel::class);
    $componente->assertSeeHtml('role="status"')->assertSeeHtml('aria-live="polite"')->assertSee('Sin notificaciones nuevas');
    expect($componente->instance()->textoParaLectores())->toBe('Sin notificaciones nuevas');

    avisar($this->ana, 'Una');
    expect(Livewire::actingAs($this->ana)->test(CampanaDelPanel::class)->assertSee('1 notificación sin leer')->instance()->textoParaLectores())
        ->toBe('1 notificación sin leer');

    avisar($this->ana, 'Dos');
    Livewire::actingAs($this->ana)->test(CampanaDelPanel::class)->assertSee('2 notificaciones sin leer');
});

it('una fila con formato desconocido no rompe la campana', function () {
    $rara = filaAntigua($this->ana, null, 0);
    Illuminate\Support\Facades\DB::table('notifications')->where('id', $rara)->update(['data' => json_encode(['otra' => 'cosa'])]);

    Livewire::actingAs($this->ana)->test(CampanaDelPanel::class)->assertOk()->assertSee('Notificación');
});

it('las preferencias muestran cada tipo con su casilla y lo crítico bloqueado y explicado', function () {
    Livewire::actingAs($this->ana)->test(PreferenciasDeNotificaciones::class)
        ->assertSee('Tareas en segundo plano terminadas')
        ->assertSee('Código de verificación')
        ->assertSee('Avisos sobre tus datos personales')
        ->assertSee('Por correo')
        ->assertSee('En el sistema')
        ->assertSee('Siempre activa: es un aviso de seguridad o legal.')
        ->assertSeeHtml('<fieldset')
        ->assertSeeHtml('<legend')
        ->assertSeeHtml('disabled')
        ->assertSeeHtml('aria-live="polite"');
});

it('cada casilla tiene su etiqueta', function () {
    $html = Livewire::actingAs($this->ana)->test(PreferenciasDeNotificaciones::class)->html();

    preg_match_all('/<input[^>]*type="checkbox"[^>]*id="([^"]+)"/', $html, $casillas);
    expect($casillas[1])->not->toBeEmpty();

    foreach ($casillas[1] as $id) {
        expect($html)->toContain('for="'.$id.'"');
    }
});

it('cambiar una preferencia la guarda para quien está en sesión', function () {
    Livewire::actingAs($this->ana)->test(PreferenciasDeNotificaciones::class)
        ->call('cambiar', 'tareas.terminada', 'mail', true)
        ->assertHasNoErrors()
        ->assertSee('Preferencia guardada.');

    $fila = PreferenciaDeNotificacion::query()->sole();
    expect((int) $fila->notifiable_id)->toBe($this->ana->getKey())
        ->and($fila->tipo)->toBe('tareas.terminada')->and($fila->canal)->toBe('mail')->and($fila->activo)->toBeTrue();
});

it('una llamada manipulada no silencia lo crítico ni inventa tipos o canales', function (string $tipo, string $canal) {
    Livewire::actingAs($this->ana)->test(PreferenciasDeNotificaciones::class)
        ->call('cambiar', $tipo, $canal, false)
        ->assertHasErrors('preferencias');

    expect(PreferenciaDeNotificacion::query()->count())->toBe(0);
})->with([
    ['seguridad.codigo_mfa', 'mail'],
    ['seguridad.restablecer_contrasena', 'mail'],
    ['privacidad.aviso', 'mail'],
    ['privacidad.aviso', 'en_app'],
    ['no.existe', 'mail'],
    ['tareas.terminada', 'sms'],
]);

it('sin sesión las preferencias no se muestran ni se cambian', function () {
    Livewire::test(PreferenciasDeNotificaciones::class)->assertStatus(401);
});

it('el perfil del panel trae la sección de notificaciones', function () {
    Role::findOrCreate('super_admin', 'web');
    $this->ana->assignRole('super_admin');

    $this->actingAs($this->ana)->withSession(['auth.two_factor_verified' => true])
        ->get(Filament::getPanel('admin')->getProfileUrl())
        ->assertOk()
        ->assertSee('Notificaciones')
        ->assertSeeLivewire(PreferenciasDeNotificaciones::class);
});
```

Notas para el constructor:
- Nombres de métodos del panel usados por el test (`getProfilePage`, `getProfileUrl`): comprobarlos en
  `vendor/filament/filament/src/Panel/Concerns/HasAuth.php` antes de dar el rojo por bueno; si el nombre real difiere, se ajusta
  **el nombre** en el test (no la aserción) y se anota en el commit.
- `assertStatus(401)` de un componente sin sesión: si `Livewire::test` propaga la excepción en vez de devolver el estado, usar
  `expect(fn () => Livewire::test(PreferenciasDeNotificaciones::class))->toThrow(HttpException::class)`. Misma regla: se ajusta la
  forma, no lo que se comprueba.
- La campana y las preferencias viven dentro del panel: heredan MFA y vida de sesión por
  `Livewire::addPersistentMiddleware` (`AppServiceProvider.php:241`). No agregar exenciones.
- No se agrega ninguna `Page` ni `Widget` al panel (los candados de permisos no cambian).

Verificación:
- `bash $S/verificar.sh nucleo-notificaciones-inapp 5 --rojo '~/bin/carga-segura u1-t5 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones/CampanaDelPanelTest.php'`
- `bash $S/verificar.sh nucleo-notificaciones-inapp 5 '~/bin/carga-segura u1-t5 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones tests/Feature/ArquitecturaDelPanelTest.php tests/Feature/ConvencionPermisosPanelTest.php tests/Feature/NingunPermisoHuerfanoTest.php tests/Feature/PanelComoUnaSolaAplicacionTest.php tests/Feature/AccesoPanelesTest.php tests/Feature/CabecerasSeguridadPanelTest.php tests/Feature/PoliticaDeContenidoTest.php tests/Feature/SinCdnDeTercerosTest.php tests/Feature/DisenoConsistenteTest.php tests/Feature/GridsDeLasVistasTienenColumnaMovilTest.php tests/Feature/EscritorioTest.php'`

## Tarea 6 — Retención: poda agendada

Archivos: `app/Console/Commands/DepurarNotificaciones.php`, `routes/console.php`, `tests/Feature/RetencionDeDatosTest.php` (un caso nuevo).

Test `tests/Feature/Notificaciones/RetencionTest.php`:

```php
<?php

use App\Console\Commands\DepurarNotificaciones;
use App\Models\User;
use App\Notificaciones\Modelos\Notificacion;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

require_once __DIR__.'/ayudas.php';

uses(RefreshDatabase::class);

beforeEach(function () {
    // Hora fija y lejos de la medianoche: la poda no puede depender del día en que corre la suite.
    $this->travelTo(now()->setDate(2026, 12, 15)->setTime(12, 0));
    $this->ana = User::factory()->create();
});

it('borra las leídas viejas y cualquiera demasiado vieja, y deja el resto', function () {
    $leidaVieja = filaAntigua($this->ana, '91', 100);
    $leidaReciente = filaAntigua($this->ana, '89', 100);
    $pendienteVieja = filaAntigua($this->ana, null, 200);
    $pendienteVencida = filaAntigua($this->ana, null, 366);
    $leidaVencida = filaAntigua($this->ana, '10', 400);
    $nueva = filaAntigua($this->ana, null, 0);

    $this->artisan('notificaciones:depurar')->expectsOutputToContain('Notificaciones borradas: 3')->assertSuccessful();

    expect(Notificacion::query()->pluck('id')->sort()->values()->all())
        ->toBe(collect([$leidaReciente, $pendienteVieja, $nueva])->sort()->values()->all());
    expect(Notificacion::query()->whereKey([$leidaVieja, $pendienteVencida, $leidaVencida])->count())->toBe(0);
});

it('los plazos salen de la configuración', function () {
    config()->set('notificaciones.retencion.leidas_dias', 5);
    config()->set('notificaciones.retencion.maximo_dias', 30);
    filaAntigua($this->ana, '6', 10);
    filaAntigua($this->ana, null, 31);
    $queda = filaAntigua($this->ana, '4', 10);

    $this->artisan('notificaciones:depurar')->assertSuccessful();

    expect(Notificacion::query()->pluck('id')->all())->toBe([$queda]);
});

it('un plazo en cero apaga esa regla, no borra todo', function () {
    config()->set('notificaciones.retencion.leidas_dias', 0);
    config()->set('notificaciones.retencion.maximo_dias', 0);
    filaAntigua($this->ana, '500', 900);

    $this->artisan('notificaciones:depurar')->expectsOutputToContain('Notificaciones borradas: 0')->assertSuccessful();

    expect(Notificacion::query()->count())->toBe(1);
});

it('borra por lotes acotados: ninguna sentencia de borrado va sin tope', function () {
    expect(DepurarNotificaciones::LOTE)->toBe(1000);

    foreach (range(1, DepurarNotificaciones::LOTE + 5) as $i) {
        filaAntigua($this->ana, '200', 300);
    }
    $queda = filaAntigua($this->ana, null, 0);

    /** @var list<string> $borrados */
    $borrados = [];
    DB::listen(function (QueryExecuted $consulta) use (&$borrados): void {
        if (preg_match('/^\s*delete\b.*\bnotifications\b/is', $consulta->sql) === 1) {
            $borrados[] = $consulta->sql;
        }
    });

    $this->artisan('notificaciones:depurar')->expectsOutputToContain('Notificaciones borradas: 1005')->assertSuccessful();

    // 1005 filas con lotes de 1000 son, como mínimo, dos sentencias con filas; un único DELETE sin tope dejaría una sola.
    expect(count($borrados))->toBeGreaterThanOrEqual(2);
    foreach ($borrados as $sql) {
        expect($sql)->toMatch('/\blimit\b/i');
    }
    expect(Notificacion::query()->pluck('id')->all())->toBe([$queda]);
});

it('la poda de notificaciones corre sola todos los días', function () {
    $evento = collect(app(Schedule::class)->events())
        ->first(fn ($e): bool => str_contains((string) $e->command, 'notificaciones:depurar'));

    expect($evento)->not->toBeNull('Sin poda, la bandeja guarda datos personales sin plazo')
        ->and($evento->expression)->toBe('10 3 * * *');
});
```

Caso nuevo en `tests/Feature/RetencionDeDatosTest.php` (mismo estilo que los de `:14-27`):

```php
it('las notificaciones de la bandeja se podan solas', function () {
    $comandos = collect(app(Schedule::class)->events())
        ->map(fn ($evento): string => (string) $evento->command);

    expect($comandos->filter(fn (string $c): bool => str_contains($c, 'notificaciones:depurar')))
        ->not->toBeEmpty('Sin poda, la bandeja guarda datos personales sin plazo');
});
```

Verificación:
- `bash $S/verificar.sh nucleo-notificaciones-inapp 6 --rojo '~/bin/carga-segura u1-t6 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones/RetencionTest.php'`
- `bash $S/verificar.sh nucleo-notificaciones-inapp 6 '~/bin/carga-segura u1-t6 -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature/Notificaciones tests/Feature/RetencionDeDatosTest.php tests/Feature/ConsoleCommandsTest.php tests/Feature/EnvExampleCompletoTest.php'`

## Verificación final y parada con César

En este orden, cada uno con `bash $S/verificar.sh nucleo-notificaciones-inapp final '<cmd>'`:

1. `~/bin/carga-segura u1-final-pest -- bash .superpowers/minimax/nucleo-notificaciones-inapp/pest.sh tests/Feature`
   (la suite Feature completa: este carril toca `SystemNotification`, `User`, `AppServiceProvider`, `AdminPanelProvider`, `routes/api.php` y `bootstrap/app.php`).
2. `~/bin/carga-segura u1-final-generador -- php -d memory_limit=2G vendor/bin/pest tests/Generador`
   (el generador copia `app/` a cada sistema nuevo: nada del carril puede romper `scaffold new`).
3. `~/bin/carga-segura u1-final-phpstan -- php -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   (nivel 8, configuración del repo; sin `ignoreErrors` nuevos ni `@phpstan-ignore` salvo los que ya trae el padre de Filament).
4. `git diff --name-only --diff-filter=d origin/develop... -- "*.php" | xargs -r vendor/bin/pint --test`
5. `red-team-fuzzer .`
6. `universal-pattern-detector --with-semgrep .`

Salida 1 de un escáner = hallazgo alto: se corrige y se vuelve a correr. No prueban ausencia de vulnerabilidades.

Después de construir:
- `git status --short` limpio salvo lo commiteado; `vendor/` y `.env` no entran. La skill del arquitecto no fue tocada.
- Commits locales por tarea (`git commit --only -- <rutas>`), mensajes en español con el porqué, **sin atribución a IA**. Sin push.
- `docker stop u1-notif-mariadb-test u1-notif-pg-test`.
- **Parada con César (no la da por hecha el constructor).** Antes de fusionar a `develop`: levantar el stack de este worktree,
  correr `cd e2e && npx playwright test accesibilidad movil interaccion` con la campana abierta y el perfil sumados a
  `e2e/tests/accesibilidad.spec.ts`, y sacar capturas de la campana y de la sección «Notificaciones» del perfil en escritorio y
  móvil, claro y oscuro, en los estados vacío, con pendientes, foco visible y deshabilitado. Hasta que César las vea, la rama no
  se fusiona. Lo que **no** queda probado por la suite PHP: foco atrapado y `Esc` en el navegador real, contraste por píxel,
  área táctil y que el lector de pantalla anuncie la región viva.

## Fuera de alcance

- La campana y las preferencias de la **app del cliente en Inertia + React + TS**, su Data class (`spatie/laravel-data`) y los
  tipos TS generados: carril **U1b** `nucleo-notificaciones-campana-cliente`, que depende de U7 y lleva su propia parada con César.
- Instalar `laravel/sanctum`, crear el guard de cliente, el modelo de tenant o la membresía (U7). Montar estas rutas bajo
  `auth:sanctum` o bajo el guard de cliente. Cookies y sesiones separadas por guard en la configuración de sesión.
- `composer.json`, `composer.lock`, `package.json`: sin dependencias nuevas.
- Broadcast (Reverb/Echo), push del navegador, WhatsApp o SMS como canal, resumen diario, horarios de silencio.
- Conectar el correo de bienvenida (U2) y el importador (U4); U4 solo consume `Notificar`.
- El kit `hefesto-laravel-ui` (lo lleva otra sesión) y cualquier preset (`presets/**`), incluido `inertia-react`.
- Incluir las notificaciones en la exportación total y en el ciclo ARCOP (R5).
- `ci.yml` y cualquier workflow; `tests/Pest.php`; `phpstan.neon`; `config/filament-shield.php`; `database/seeders/RolesSeeder.php`.
- Personas con clave UUID o de texto: las dos tablas guardan `notifiable_id` como `unsignedBigInteger` (como `users` y como
  la cuenta de cliente de U7, que vive en `users`). Si un sistema usa otra clave, cambia esas dos columnas en una migración suya.
- Migrar notificaciones históricas (no hay) y cambiar los avisos efímeros de `UserResource`/`HeadlessApiTokenResource`.

## Decisiones del arquitecto (29-nov), integradas

- Arquitectura de César del 29-nov noche: dominio único sin Filament → Tareas 1–3; Filament como adaptador → Tarea 5; API con
  alcances `notificaciones:read|write` → Tarea 4; campana Inertia → U1b (Fuera de alcance).
- El aislamiento vive en `Notificacion::de(Destinatario)` y no en la policy (el `Gate::before` de `super_admin` se la salta) → Tareas 1 y 3.
- Guards separados por clase morfológica, probados con una cuenta de otro guard sobre la misma tabla y la misma clave → Tareas 3 y 4.
- Tenant por contrato (`ResuelveTenant`, hoy `SinTenant`), estricto y nunca leído de la petición → Tareas 1, 3 y 4.
- Lo crítico ignora preferencias, no se puede cambiar y los secretos no admiten la bandeja → Tarea 2 (y API y Livewire en 4 y 5).
- Contenido mínimo: cuatro campos, ruta interna, sin correo ni RUT, texto plano → Tareas 1, 2 y 5.
- Preferencias dentro del perfil y no como `Page`, por `ArquitecturaDelPanelTest` → Tarea 5.
- Policy fuera de `app/Policies/`, por `PoliciesCubrenTodoTest` → Tarea 3.
- Sondeo de 60 s con mínimo de 30 s, sin broadcast, e índices compuestos → Tareas 1 y 5.
- Poda diaria (90 días leídas, 365 cualquiera) y borrado al eliminar la cuenta → Tareas 2 y 6.
- Sanctum no se instala acá: el alcance se prueba con una persona que expone `currentAccessToken()->can()` → Tarea 4.

## Crítica de Codex (29-nov, VEREDICTO: CAMBIOS) — las doce objeciones, aplicadas

1. Claves con punto en `config()->set` → los tests reemplazan `notificaciones.tipos` entero; el catálogo lee el arreglo entero.
2. Claves UUID → `unsignedBigInteger` es una decisión explícita (Fuera de alcance).
3. Clase PHP de Filament en `tipo` → la API responde `externa`; test nuevo.
4. Policy muerta → `pertenece()` la usan `MarcarLeida` y `EliminarNotificacion`; dos tests nuevos.
5. Sesión con `currentAccessToken()` nulo → test nuevo.
6. `actingAs` no limpia el otro guard → el test de guards se partió en dos.
7. Portabilidad saltada → `pest.sh` declara los dos motores y el comando falla si alguno se salta.
8. Markdown en el correo → `sinMarkdown()` y regla 6 (sin enlaces en el texto); test nuevo.
9. PII o testigo en la dirección → `url` es solo la ruta (sin `?`, `#`, `%`, `@`); casos nuevos.
10. `TypeError` en `comoMensaje()` → `desdeArreglo` valida tipos (regla 7); casos nuevos.
11. Enlaces simbólicos en el estado de `pest.sh` → el script se niega si encuentra uno.
12. Referencia falsa a `bootstrap/app.php` → corregida a `:136-147`.

## Crítica de Codex (30-nov, segunda ronda, VEREDICTO: CAMBIOS) — cinco objeciones, las cinco válidas y aplicadas

1. `RequestContextMiddleware::class` sin `use` en `config/notificaciones.php` → **válida** (el contrato mostraba el arreglo sin
   la importación; `routes/api.php:7` y `config/headless.php` sí la traen). El contrato lleva el `use` y el test de las siete
   rutas exige la clase en `gatherMiddleware()` y que la cadena de la configuración sea una clase que existe → Tareas 1 y 4.
2. `Destinatario::de($request->user())` con `User|null` → **válida** (larastan en `composer.json:36`, nivel 8 en
   `phpstan.neon:5`). El controlador estrecha con `destinatario()` y `abort_unless(... instanceof Model, 401)` → Tarea 4.
3. Los tests de IDOR no falsificaban la persona → **válida**. Test nuevo «la petición no elige a la persona» con `user_id`,
   `notifiable_id`, `notifiable_type` y cabeceras ajenas en las siete rutas → Tarea 4.
4. «Borra más de un lote» pasaba con un `DELETE` sin tope → **válida**. El test cuenta las sentencias de borrado y exige
   `LIMIT` en todas; el lote es `DepurarNotificaciones::LOTE` → Tarea 6.
5. `pest.sh:13` hacía `chmod 700` antes de rechazar el enlace simbólico → **válida**. El script comprueba primero y recién
   después crea y cambia permisos (arreglado por el arquitecto en el mismo commit; no es tarea del constructor).

## Hallazgos de crítica descartados

Ninguno en la segunda ronda: las cinco objeciones se comprobaron contra el código y el plan, y las cinco eran ciertas. De la
primera ronda sigue vigente la única que no se aplicó como pedía Codex: claves UUID o de texto en `notifiable_id` (objeción 2
de la primera ronda) queda como decisión explícita en «Fuera de alcance», no como cambio de esquema.

PLAN_LISTO
