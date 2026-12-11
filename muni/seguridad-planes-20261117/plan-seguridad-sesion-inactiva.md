# Plan

Cerrar de verdad las sesiones web desatendidas: un tope de inactividad del lado del servidor que sólo se renueva con actividad humana (no con sondeos, `poll` de Livewire ni firmas de canales de Reverb), con aviso previo accesible en la consola React y en el panel Filament, plazo configurable, plazo propio o exención auditada para el puesto de sala, y todo detrás del interruptor Pennant `cierre-por-inactividad`, que nace apagado.

## Diagnóstico

**Qué pasa hoy (evidencia en el árbol, rama `feature/claude-sesion-inactiva-y-corte-en-vivo-20261118`).**

- La sesión es deslizante y dura lo que diga `SESSION_LIFETIME` (`.env.example:137`, 120 min; no existe `config/session.php`, rigen los valores por omisión del framework). Cualquier petición con la cookie la renueva.
- La sala la renueva a propósito y sin persona: `resources/js/consola/sala/useSesionViva.ts:1-9` («Mantiene viva la sesión mientras la sala está visible… equivale a un clic del operador») late cada 10 min (`:14`); además `sala/alDia.ts:18` (respaldo cada 60 s), `sala/useLlegadas.ts:13` (30 s) y `sala/contingencia.ts:20` (10 s sin Reverb) piden `/consola/sala/estado` y `/consola/sala/llegadas` solos.
- El panel hace lo mismo: `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php:54` (`->poll('30s')`). El propio `CHANGELOG.md:12` lo reconoce: «con la lista de incidentes del panel abierta y a la vista, la sesión no vence por inactividad (el refresco cuenta como actividad), igual que ya ocurre con la sala».
- La firma de canales (`/broadcasting/auth`) también pasa por el grupo `web` (`bootstrap/app.php:136`) y renueva la sesión en cada reconexión de Reverb.
- Resultado: un computador desatendido con la sala o la lista de incidentes abierta no se cierra nunca. No hay ningún concepto de «actividad humana» en el servidor.

**Con qué interactúa (comprobado leyendo el código instalado, no supuesto).**

- **Segundo factor** (`muni-graneros/laravel-muni-mfa` 1.25.2): la marca vive en la sesión (`vendor/muni-graneros/laravel-muni-mfa/src/Support/MarcaDeVerificacion.php:19`, `auth.two_factor_verified`). Invalidar la sesión al vencer se lleva la marca: quien vuelve pasa contraseña Y segundo factor. El paquete anota el instante del ingreso en `auth.ingreso_en` (`…/Http/Middleware/CerrarSesionesRevocadas.php:61`, listener de `Login` en `MuniMfaServiceProvider.php:195`): sirve como «primera actividad» de cada sesión sin registrar otro listener.
- **«Recordar sesión»**: no existe como sesión. `app/Http/Middleware/IgnorarCookieDeRecordar.php` descarta la cookie de Laravel antes de que ningún guard la vea, `RechazarSesionRecordada` cierra lo que venga de ella y la casilla de `app/Filament/Pages/Auth/Ingresar.php:107-113` sólo recuerda el CORREO. No hay camino por el que una sesión cerrada por inactividad reviva sola.
- **Dónde tiene que ir el middleware**: el grupo `web` (`bootstrap/app.php:242-246`, cubre `/consola`, `/livewire/update` y `/broadcasting/auth`) y, aparte, la pila del panel (`app/Providers/Filament/AdminPanelProvider.php:442-472`), que no hereda `web`. Y en la lista de prioridad ANTES de autenticar (`bootstrap/app.php:213-216` ya lo hace para otro middleware): sin eso Laravel sube `auth` por delante de lo agregado al final del grupo y la petición que cierra la sesión todavía se atiende autenticada (medido en el prototipo: sin la prioridad fallan 11 de los tests de este plan).
- **Carrera de sesión**: los drivers de sesión no bloquean; una petición lenta (un sondeo) que empezó antes de un latido y guarda después reescribe la sesión entera con su copia vieja. Por eso la marca de actividad se guarda en la sesión Y en la caché (clave aleatoria por sesión) y vale la más reciente.
- **La sala es un puesto atendido 24/7** y el muro (`/consola/muro`) es un televisor que nadie toca: cerrarles la sesión por «inactividad» dejaría la central a ciegas. Necesitan plazo propio o exención explícita, sin que la herede nadie más.
- **Candados que este cambio toca**: `tests/Feature/InterruptoresDeFeaturesTest.php:50` (toda feature declarada la lee algún código), `tests/Feature/DocumentacionAlDiaTest.php` (`.env.example` nombra toda variable que el sistema lee; medido: falla si faltan las tres nuevas), `tests/js/entrypoints-vite.test.js` (toda entrada de Vite la carga una vista o un provider), `tests/Feature/EntradasDeViteTest.php`.

**Qué falta**: (1) un registro de actividad humana y un middleware que cierre al pasar el plazo; (2) un latido explícito que el navegador mande sólo tras una entrada real; (3) el aviso previo en la consola y en el panel; (4) plazo/exención de sala auditados; (5) interruptor, configuración y runbook.

**Diseño (validado en un prototipo fuera del repo: los tests de este plan pasaron ahí, ver cada tarea).**

- Cuenta como actividad humana SÓLO: (a) el latido `POST /sesion/actividad`, que el guion manda tras `keydown`, `pointerdown` o `touchstart`, como mucho uno por minuto; (b) una navegación que el navegador declara iniciada por la persona (`Sec-Fetch-Mode: navigate` + `Sec-Fetch-User: ?1`, Fetch Metadata), para las páginas donde no hay guion (pantallas del paquete MFA, `/app-de-terreno`); (c) el ingreso. Todo lo demás (sondeos, `poll`, `/livewire/update`, `/broadcasting/auth`, `GET /sesion/actividad`) NO cuenta.
- Al vencer: traza en `activity('seguridad')` (sólo el plazo), `logout()` del guard `web`, sesión invalidada y la petición sigue como invitada, así que `auth` responde lo de siempre (redirección a `/login` o 401 JSON). Mismo patrón que `CerrarSesionesRevocadas`.
- Modelo de amenaza: el computador desatendido con el navegador legítimo. Un cliente modificado que falsifique latidos ya tiene la sesión; contra eso están el segundo factor y el corte de cuenta, no este plan.
- Los tokens de Sanctum de la app de terreno no tienen sesión web: no se tocan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Se apoya en la cadena de middleware que ya da Laravel (Chain of Responsibility del framework) y en dos clases de apoyo sin jerarquía; el reloj del navegador es una función con dependencias inyectadas, no un patrón nuevo.

## Tarea 1

**Servidor: configuración, interruptor, registro de actividad humana, middleware, latido y su cableado.**

Archivos nuevos:

- `app/Support/Sesion/PlazoDeInactividad.php`
- `app/Support/Sesion/ActividadHumana.php`
- `app/Http/Middleware/CerrarSesionPorInactividad.php`
- `app/Http/Controllers/Sesion/ActividadController.php`
- `tests/Feature/Sesion/CierrePorInactividadTest.php`

Archivos que cambian:

- `config/features.php`: después de `'consola-react' => false,` (línea 56) declarar `'cierre-por-inactividad' => false,` con su comentario (qué hace, que nace apagado, cómo se enciende: `php artisan feature cierre-por-inactividad encendida`, y que antes hay que decidir el plazo de la sala, ver `docs/DESPLIEGUE.md`).
- `config/seguridad.php`: antes de `'recuperaciones_por_hora'` (línea 51), con comentario:

```php
    'sesion_inactiva' => [
        // Minutos sin actividad humana que aguanta una sesión web.
        'minutos' => max(1, VariableDeEntorno::entero(env('SESION_INACTIVA_MINUTOS'), 15)),
        // Con cuántos segundos de anticipación se avisa en pantalla.
        'aviso_segundos' => max(30, VariableDeEntorno::entero(env('SESION_INACTIVA_AVISO_SEGUNDOS'), 120)),
        // El puesto de sala: cuentas cuyos roles son TODOS de esta lista.
        // `minutos` en 0 = exenta (queda trazada); mayor que 0 = plazo propio.
        'sala' => [
            'roles' => ['operador'],
            'minutos' => max(0, VariableDeEntorno::entero(env('SESION_INACTIVA_SALA_MINUTOS'), 0)),
        ],
    ],
```

- `.env.example`: junto a las `SEGURIDAD_*` (líneas 528-536) agregar `SESION_INACTIVA_MINUTOS=15`, `SESION_INACTIVA_AVISO_SEGUNDOS=120` y `SESION_INACTIVA_SALA_MINUTOS=0` con un comentario de una línea cada una (lo exige `DocumentacionAlDiaTest`). No leer ni tocar ningún `.env` real.
- `bootstrap/app.php`: importar el middleware; después del `web(prepend: [IgnorarCookieDeRecordar::class])` (líneas 269-271) agregar, con su comentario del porqué de la prioridad:

```php
        $middleware->web(append: [
            CerrarSesionPorInactividad::class,
        ]);

        $middleware->prependToPriorityList(
            before: AuthenticatesRequests::class,
            prepend: CerrarSesionPorInactividad::class,
        );
```

- `app/Providers/Filament/AdminPanelProvider.php`: en `->middleware([...])`, justo después de `CerrarSesionesRevocadas::class` (el panel no hereda `web`), agregar `CerrarSesionPorInactividad::class` (con `use`).
- `routes/web.php`: antes del `Route::post('/logout', …)` (línea 195), con `use App\Http\Controllers\Sesion\ActividadController;`:

```php
Route::middleware(['auth', 'sesion.no.recordada', 'mfa', 'throttle:sesion-actividad', 'sin-cache'])->group(function (): void {
    Route::get('/sesion/actividad', [ActividadController::class, 'estado'])->name('sesion.actividad');
    Route::post('/sesion/actividad', [ActividadController::class, 'marcar'])->name('sesion.actividad.marcar');
});
```

  (El POST lleva CSRF por el grupo `web`. No se agregan a `config/ziggy.php`: el navegador usa la ruta fija `/sesion/actividad`, igual que `/login`.)
- `app/Providers/AppServiceProvider.php`, en `boot()` junto a los demás limitadores (antes de `RateLimiter::for('terreno-token'`, línea 499; NO en el archivo de rutas, producción corre `route:cache`):

```php
        RateLimiter::for('sesion-actividad', fn (Request $request): Limit => Limit::perMinute(30)
            ->by('sesion-actividad:'.((string) $request->user()?->getAuthIdentifier() ?: (string) $request->ip())));
```

Implementación de referencia (pasó PHPStan nivel 8 y Pint en el prototipo; agregar los docblocks del estilo del repo, sin cambiar el comportamiento):

`app/Support/Sesion/PlazoDeInactividad.php`

```php
<?php

declare(strict_types=1);

namespace App\Support\Sesion;

use App\Models\User;
use Laravel\Pennant\Feature;

final class PlazoDeInactividad
{
    public const INTERRUPTOR = 'cierre-por-inactividad';

    public static function activo(): bool
    {
        return Feature::active('cierre-por-inactividad');
    }

    /** Segundos sin actividad humana que aguanta la sesión de esta cuenta; null = exenta. */
    public static function segundosPara(User $cuenta): ?int
    {
        if (! self::esPuestoDeSala($cuenta)) {
            return self::minutosGenerales() * 60;
        }

        $deSala = (int) config('seguridad.sesion_inactiva.sala.minutos', 0);

        return $deSala > 0 ? $deSala * 60 : null;
    }

    /**
     * Puesto de sala = la cuenta tiene algún rol y TODOS sus roles son de sala.
     * Un rol de más (supervisor, jefatura, administrador) la saca: el plazo
     * propio de la sala no se hereda por acumulación.
     */
    public static function esPuestoDeSala(User $cuenta): bool
    {
        $deSala = array_values(array_filter((array) config('seguridad.sesion_inactiva.sala.roles', []), is_string(...)));
        $roles = $cuenta->getRoleNames()->all();

        return $roles !== [] && $deSala !== [] && array_diff($roles, $deSala) === [];
    }

    public static function avisoSegundos(): int
    {
        return max(30, (int) config('seguridad.sesion_inactiva.aviso_segundos', 120));
    }

    private static function minutosGenerales(): int
    {
        return max(1, (int) config('seguridad.sesion_inactiva.minutos', 15));
    }
}
```

`app/Support/Sesion/ActividadHumana.php`

```php
<?php

declare(strict_types=1);

namespace App\Support\Sesion;

use Illuminate\Http\Request;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Str;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;

final class ActividadHumana
{
    public const CLAVE = 'auth.actividad_humana_en';

    public const CLAVE_DE_LA_LLAVE = 'auth.actividad_humana_llave';

    private const PREFIJO_DE_CACHE = 'actividad-humana:';

    /** Segundos que vive la copia en caché: de sobra para cualquier plazo configurable. */
    private const VIDA_EN_CACHE = 86_400;

    /** La última actividad humana de esta sesión (época, en segundos), o null si nunca se anotó. */
    public static function ultima(Request $request): ?int
    {
        $sesion = $request->session();
        $llave = $sesion->get(self::CLAVE_DE_LA_LLAVE);
        $ingreso = $sesion->get(CerrarSesionesRevocadas::CLAVE_INGRESO);

        $candidatas = array_filter([
            $sesion->get(self::CLAVE),
            is_string($llave) ? Cache::get(self::PREFIJO_DE_CACHE.$llave) : null,
            is_int($ingreso) ? intdiv($ingreso, 1_000_000) : null,
        ], is_int(...));

        return $candidatas === [] ? null : max($candidatas);
    }

    public static function marcar(Request $request): int
    {
        $sesion = $request->session();
        $ahora = now()->getTimestamp();
        $llave = $sesion->get(self::CLAVE_DE_LA_LLAVE);

        if (! is_string($llave) || $llave === '') {
            $llave = Str::random(40);
            $sesion->put(self::CLAVE_DE_LA_LLAVE, $llave);
        }

        $sesion->put(self::CLAVE, $ahora);
        Cache::put(self::PREFIJO_DE_CACHE.$llave, $ahora, self::VIDA_EN_CACHE);

        return $ahora;
    }
}
```

`app/Http/Middleware/CerrarSesionPorInactividad.php`

```php
<?php

declare(strict_types=1);

namespace App\Http\Middleware;

use App\Models\User;
use App\Support\Sesion\ActividadHumana;
use App\Support\Sesion\PlazoDeInactividad;
use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Symfony\Component\HttpFoundation\Response;

class CerrarSesionPorInactividad
{
    public const TRAZA_DE_CIERRE = 'Sesión cerrada por inactividad';

    public const TRAZA_DE_EXENCION = 'Sesión de puesto de sala exenta del cierre por inactividad';

    public const AVISO = 'Por seguridad, tu sesión se cerró por inactividad. Vuelve a ingresar.';

    private const CLAVE_DE_EXENCION_TRAZADA = 'auth.inactividad_exenta_trazada';

    public function handle(Request $request, Closure $next): Response
    {
        if ($request->hasSession()) {
            $this->cerrarSiVencio($request);
        }

        return $next($request);
    }

    private function cerrarSiVencio(Request $request): void
    {
        $guard = Auth::guard('web');
        $cuenta = $guard->user();

        if (! $cuenta instanceof User || ! PlazoDeInactividad::activo()) {
            return;
        }

        $plazo = PlazoDeInactividad::segundosPara($cuenta);

        if ($plazo === null) {
            $this->trazarExencion($request, $cuenta);

            return;
        }

        $ultima = ActividadHumana::ultima($request);

        if ($ultima === null) {
            ActividadHumana::marcar($request);

            return;
        }

        if (now()->getTimestamp() - $ultima < $plazo) {
            if (self::esNavegacionDeLaPersona($request)) {
                ActividadHumana::marcar($request);
            }

            return;
        }

        activity('seguridad')
            ->causedBy($cuenta)
            ->performedOn($cuenta)
            ->withProperties(['plazo_minutos' => intdiv($plazo, 60)])
            ->log(self::TRAZA_DE_CIERRE);

        $guard->logout();
        $request->session()->invalidate();
        $request->session()->regenerateToken();
        $request->session()->flash('status', self::AVISO);
    }

    /**
     * Una navegación que el navegador declara iniciada por un gesto de la
     * persona (`Sec-Fetch-User: ?1`, Fetch Metadata): un clic en un enlace o el
     * envío de un formulario. `fetch()`, los `poll` de Livewire, un
     * `location.reload()` de un guion y la firma de canales no la llevan.
     */
    private static function esNavegacionDeLaPersona(Request $request): bool
    {
        return $request->headers->get('Sec-Fetch-Mode') === 'navigate'
            && $request->headers->get('Sec-Fetch-User') === '?1';
    }

    private function trazarExencion(Request $request, User $cuenta): void
    {
        if ($request->session()->get(self::CLAVE_DE_EXENCION_TRAZADA) === true) {
            return;
        }

        $request->session()->put(self::CLAVE_DE_EXENCION_TRAZADA, true);

        activity('seguridad')
            ->causedBy($cuenta)
            ->performedOn($cuenta)
            ->withProperties(['roles' => $cuenta->getRoleNames()->all()])
            ->log(self::TRAZA_DE_EXENCION);
    }
}
```

`app/Http/Controllers/Sesion/ActividadController.php`

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Sesion;

use App\Models\User;
use App\Support\Sesion\ActividadHumana;
use App\Support\Sesion\PlazoDeInactividad;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;

class ActividadController
{
    public function estado(Request $request): JsonResponse
    {
        return $this->responder($request, marcar: false);
    }

    public function marcar(Request $request): JsonResponse
    {
        return $this->responder($request, marcar: true);
    }

    private function responder(Request $request, bool $marcar): JsonResponse
    {
        $cuenta = $request->user();
        $plazo = $cuenta instanceof User && PlazoDeInactividad::activo() ? PlazoDeInactividad::segundosPara($cuenta) : null;

        if ($plazo === null) {
            return response()->json(['aplica' => false, 'restante' => null, 'aviso' => null]);
        }

        $ultima = $marcar ? ActividadHumana::marcar($request) : (ActividadHumana::ultima($request) ?? ActividadHumana::marcar($request));

        return response()->json([
            'aplica' => true,
            'restante' => max(0, $plazo - (now()->getTimestamp() - $ultima)),
            'aviso' => min(PlazoDeInactividad::avisoSegundos(), intdiv($plazo, 2)),
        ]);
    }
}
```

Reglas:

- El literal `'cierre-por-inactividad'` tiene que aparecer entre comillas en `app/` (lo busca `InterruptoresDeFeaturesTest`): por eso `activo()` lo escribe y no usa la constante.
- La traza de cierre lleva sólo `plazo_minutos`; la de exención, sólo los nombres de los roles. Ni correo, ni IP, ni ruta (Ley 21.719). El `Logout` que dispara `logout()` ya deja su traza de `accesos` de siempre.
- No se toca `useSesionViva.ts` ni ningún sondeo: siguen manteniendo viva la sesión de Laravel, pero ya no cuentan como actividad humana.
- No hay migración.

Test de aceptación, completo: `tests/Feature/Sesion/CierrePorInactividadTest.php`

```php
<?php

declare(strict_types=1);

use App\Http\Middleware\CerrarSesionPorInactividad;
use App\Models\User;
use App\Support\Roles;
use App\Support\Sesion\ActividadHumana;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Testing\TestResponse;
use Laravel\Pennant\Feature;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

/*
 * Cierre de sesión por inactividad REAL (auditoría de seguridad): el sondeo de
 * la sala, los `poll` de Livewire y la firma de canales de Reverb mantenían la
 * sesión viva para siempre. Con el interruptor `cierre-por-inactividad`
 * encendido, lo ÚNICO que cuenta como actividad es el latido explícito
 * `POST /sesion/actividad`, que el navegador manda tras una entrada real.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();

    config()->set('seguridad.sesion_inactiva.minutos', 15);
    config()->set('seguridad.sesion_inactiva.sala.minutos', 0);

    $this->supervisor = usuarioConRol(Roles::SUPERVISOR);
});

/** El sondeo de la sala: la petición automática por excelencia. */
function sondeoDeLaSala(): TestResponse
{
    return test()->getJson(route('consola.sala.estado'));
}

it('apagado (como nace) no cierra nada: la sesión sigue tras horas sin actividad', function () {
    expect(Feature::active('cierre-por-inactividad'))->toBeFalse();

    $this->actingAs($this->supervisor);
    sondeoDeLaSala()->assertOk();

    $this->travel(3)->hours();

    sondeoDeLaSala()->assertOk();
    $this->assertAuthenticatedAs($this->supervisor);
});

it('encendido, el sondeo automático no mantiene viva la sesión', function () {
    Feature::activate('cierre-por-inactividad');
    $this->actingAs($this->supervisor);

    // Un sondeo cada 5 minutos, como una sala desatendida.
    sondeoDeLaSala()->assertOk();
    $this->travel(5)->minutes();
    sondeoDeLaSala()->assertOk();
    $this->travel(5)->minutes();
    sondeoDeLaSala()->assertOk();
    $this->travel(5)->minutes();

    sondeoDeLaSala()->assertUnauthorized();
    $this->assertGuest('web');
});

it('el latido humano sí la extiende, y sólo él', function () {
    Feature::activate('cierre-por-inactividad');
    $this->actingAs($this->supervisor);
    sondeoDeLaSala()->assertOk();

    $this->travel(10)->minutes();
    $this->postJson(route('sesion.actividad.marcar'))->assertOk()->assertJson(['aplica' => true, 'restante' => 900]);

    $this->travel(10)->minutes();
    sondeoDeLaSala()->assertOk();

    $this->travel(5)->minutes();
    sondeoDeLaSala()->assertUnauthorized();
});

it('consultar cuánto queda no cuenta como actividad', function () {
    Feature::activate('cierre-por-inactividad');
    $this->actingAs($this->supervisor);
    sondeoDeLaSala()->assertOk();

    $this->travel(14)->minutes();
    $this->getJson(route('sesion.actividad'))->assertOk()->assertExactJson(['aplica' => true, 'restante' => 60, 'aviso' => 120]);

    $this->travel(1)->minutes();
    $this->getJson(route('sesion.actividad'))->assertUnauthorized();
});

it('la firma de canales de Reverb no extiende la sesión y deja de firmar al vencer', function () {
    canalesQueDecidenDeVerdad();
    Feature::activate('cierre-por-inactividad');
    $this->actingAs($this->supervisor);

    $firmar = fn () => $this->postJson('/broadcasting/auth', ['channel_name' => 'private-central', 'socket_id' => '1234.5678']);

    $firmar()->assertOk();
    $this->travel(10)->minutes();
    $firmar()->assertOk();
    $this->travel(5)->minutes();

    expect($firmar()->status())->toBeIn([401, 403]);
    $this->assertGuest('web');
});

it('una navegación que la persona inició (Sec-Fetch-User) cuenta como actividad, también donde no hay reloj', function () {
    Feature::activate('cierre-por-inactividad');
    $this->actingAs($this->supervisor);
    $gesto = ['Sec-Fetch-Mode' => 'navigate', 'Sec-Fetch-User' => '?1'];

    $this->get('/admin')->assertOk();
    $this->travel(10)->minutes();
    $this->get('/admin', $gesto)->assertOk();
    $this->travel(10)->minutes();

    $this->get('/admin')->assertOk();

    // Pero no revive una sesión que ya venció.
    $this->travel(16)->minutes();

    $this->get('/admin', $gesto)->assertRedirect();
    $this->assertGuest('web');
});

it('una carga del panel sin gesto de la persona (recarga de un guion) no la extiende: vencida, manda a ingresar', function () {
    Feature::activate('cierre-por-inactividad');
    $this->actingAs($this->supervisor);

    $this->get('/admin')->assertOk();
    $this->travel(10)->minutes();
    $this->get('/admin')->assertOk();
    $this->travel(5)->minutes();

    $this->get('/admin')->assertRedirect();
    $this->assertGuest('web');
});

it('al vencer se va la marca del segundo factor, queda el aviso y la traza no lleva datos de la cuenta', function () {
    Feature::activate('cierre-por-inactividad');
    $this->actingAs($this->supervisor);
    sondeoDeLaSala()->assertOk();

    expect(session()->get(MarcaDeVerificacion::CLAVE))->toBe((string) $this->supervisor->id);

    $this->travel(16)->minutes();
    $this->get('/consola/sala')->assertRedirect('/login');

    expect(session()->get(MarcaDeVerificacion::CLAVE))->toBeNull()
        ->and(session()->get('status'))->toBe(CerrarSesionPorInactividad::AVISO);

    $traza = Activity::query()->where('description', CerrarSesionPorInactividad::TRAZA_DE_CIERRE)->sole();

    expect($traza->log_name)->toBe('seguridad')
        ->and($traza->causer_id)->toBe($this->supervisor->id)
        ->and($traza->properties->all())->toBe(['plazo_minutos' => 15])
        ->and((string) json_encode($traza->properties))->not->toContain('@');
});

it('el plazo general es configurable', function () {
    config()->set('seguridad.sesion_inactiva.minutos', 5);
    Feature::activate('cierre-por-inactividad');
    $this->actingAs($this->supervisor);
    sondeoDeLaSala()->assertOk();

    $this->travel(6)->minutes();

    sondeoDeLaSala()->assertUnauthorized();
});

it('el puesto de sala (sólo rol operador) queda exento por defecto, y la exención se traza una vez', function () {
    Feature::activate('cierre-por-inactividad');
    $operador = usuarioConRol(Roles::OPERADOR);
    $this->actingAs($operador);

    sondeoDeLaSala()->assertOk();
    $this->travel(8)->hours();
    sondeoDeLaSala()->assertOk();
    $this->getJson(route('sesion.actividad'))->assertOk()->assertExactJson(['aplica' => false, 'restante' => null, 'aviso' => null]);

    $trazas = Activity::query()->where('description', CerrarSesionPorInactividad::TRAZA_DE_EXENCION)->get();

    expect($trazas)->toHaveCount(1)
        ->and($trazas[0]->causer_id)->toBe($operador->id)
        ->and($trazas[0]->properties->all())->toBe(['roles' => [Roles::OPERADOR]]);
});

it('el puesto de sala puede tener un plazo propio en vez de la exención', function () {
    config()->set('seguridad.sesion_inactiva.sala.minutos', 30);
    Feature::activate('cierre-por-inactividad');
    $this->actingAs(usuarioConRol(Roles::OPERADOR));

    sondeoDeLaSala()->assertOk();
    $this->travel(20)->minutes();
    sondeoDeLaSala()->assertOk();
    $this->travel(11)->minutes();

    sondeoDeLaSala()->assertUnauthorized();
    expect(Activity::query()->where('description', CerrarSesionPorInactividad::TRAZA_DE_EXENCION)->exists())->toBeFalse();
});

it('la exención no se hereda: operador con otro rol, supervisor, jefatura y administrador usan el plazo general', function (array $roles) {
    Feature::activate('cierre-por-inactividad');
    $cuenta = User::factory()->create();
    $cuenta->syncRoles($roles);
    $this->actingAs($cuenta);

    $this->getJson(route('sesion.actividad'))->assertOk()->assertJson(['aplica' => true, 'restante' => 900]);
    $this->travel(16)->minutes();

    $this->getJson(route('sesion.actividad'))->assertUnauthorized();
})->with([
    'operador y supervisor' => [[Roles::OPERADOR, Roles::SUPERVISOR]],
    'supervisor' => [[Roles::SUPERVISOR]],
    'jefatura' => [[Roles::JEFATURA]],
    'administrador' => [[Roles::ADMINISTRADOR]],
]);

it('un latido que una petición lenta pisó en la sesión sobrevive en la caché', function () {
    Feature::activate('cierre-por-inactividad');
    $this->actingAs($this->supervisor);
    sondeoDeLaSala()->assertOk();
    $alEmpezar = session()->get(ActividadHumana::CLAVE);

    $this->travel(14)->minutes();
    $this->postJson(route('sesion.actividad.marcar'))->assertOk();

    // El sondeo que salió ANTES del latido y guarda después: reescribe la
    // sesión entera con la copia vieja (los drivers de sesión no bloquean).
    session()->put(ActividadHumana::CLAVE, $alEmpezar);

    $this->travel(5)->minutes();

    sondeoDeLaSala()->assertOk();
});

it('un ingreso nuevo no hereda la marca vieja que quedó en la sesión', function () {
    Feature::activate('cierre-por-inactividad');
    $this->actingAs($this->supervisor);

    session()->put(ActividadHumana::CLAVE, now()->subHours(5)->getTimestamp());
    session()->put(CerrarSesionesRevocadas::CLAVE_INGRESO, CerrarSesionesRevocadas::microsegundos(now()));

    sondeoDeLaSala()->assertOk();
});

it('el token de la app de terreno no tiene sesión web: no lo alcanza', function () {
    Feature::activate('cierre-por-inactividad');
    $patrullero = usuarioConRol(Roles::PATRULLERO);
    $credencial = $patrullero->createToken('telefono', ['terreno'])->plainTextToken;

    $this->travel(3)->hours();

    expect($this->withHeader('Authorization', "Bearer {$credencial}")->getJson('/api/patrullero/turno')->status())->not->toBe(401);
    expect(Cache::get('actividad-humana:'))->toBeNull();
});

it('sin sesión iniciada el latido responde 401 y no crea nada', function () {
    Feature::activate('cierre-por-inactividad');

    $this->postJson(route('sesion.actividad.marcar'))->assertUnauthorized();
    $this->getJson(route('sesion.actividad'))->assertUnauthorized();
});
```

Helpers usados y comprobados: `usuarioConRol()` (`tests/Pest.php:105`), `conSegundoFactorSuperado()` (`tests/Pest.php:329`), `canalesQueDecidenDeVerdad()` (`tests/Pest.php:167`), rutas `consola.sala.estado` (`routes/consola.php`), `Roles::*` (`app/Support/Roles.php:22-34`).

Verificación:

```
bash "$S/verificar.sh" sesion-inactiva 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Sesion/CierrePorInactividadTest.php'
bash "$S/verificar.sh" sesion-inactiva 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Sesion/CierrePorInactividadTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Feature/CerrarSesionesRevocadasTest.php tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php tests/Feature/GateMfaBroadcastingTest.php'
bash "$S/verificar.sh" sesion-inactiva 1 './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" sesion-inactiva 1 './vendor/bin/pint --test'
```

Commit: `feat(sesion): cierre por inactividad real en el servidor, tras el interruptor cierre-por-inactividad`

## Tarea 2

**El reloj del navegador (sin framework) y sus dos peticiones.**

Archivos nuevos: `resources/js/sesion/relojDeInactividad.ts`, `resources/js/sesion/apiDeActividad.ts`, `resources/js/sesion/relojDeInactividad.test.ts`, `resources/js/sesion/apiDeActividad.test.ts`.

Archivo que cambia: `vitest.config.ts`, en `include`, después de `'resources/js/geo/**/*.test.{ts,tsx}',` (línea 55):

```ts
            // El reloj del cierre por inactividad, compartido por la consola y el panel.
            'resources/js/sesion/**/*.test.{ts,tsx}',
```

Va en `resources/js/sesion/` y no dentro de `consola/` porque lo usan dos superficies (consola React y panel Filament) y no puede importar React.

Implementación de referencia (pasó `tsc --noEmit` y sus tests en el prototipo):

`resources/js/sesion/relojDeInactividad.ts`

```ts
/*
 * Reloj del cierre de sesión por inactividad, sin framework: lo usan la consola
 * (React, `AvisoDeInactividad.tsx`) y el panel (`sesion-inactiva-panel.ts`).
 *
 * El servidor es quien decide (`CerrarSesionPorInactividad`): este reloj sólo
 * (1) le cuenta que hubo una entrada REAL —tecla, puntero o toque— con un
 * latido `POST /sesion/actividad`, como mucho uno por minuto; y (2) avisa en
 * pantalla cuando falta poco, preguntándole antes al servidor cuánto queda de
 * verdad (otra pestaña pudo haber extendido la sesión).
 *
 * Los sondeos, los `poll` de Livewire y la firma de canales NO pasan por acá y
 * no cuentan: ésa es la corrección.
 */
export interface EstadoDeActividad {
    /** `false`: interruptor apagado o cuenta exenta. No hay nada que contar. */
    aplica: boolean;
    /** Segundos que le quedan a la sesión sin actividad humana. */
    restante: number | null;
    /** Con cuántos segundos de anticipación se avisa. */
    aviso: number | null;
}

/** `'sin-sesion'`: el servidor respondió 401/419. La sesión ya no existe. */
export type RespuestaDeActividad = EstadoDeActividad | 'sin-sesion';

export type VistaDelReloj = { aviso: false } | { aviso: true; segundos: number };

export interface DependenciasDelReloj {
    consultar: () => Promise<RespuestaDeActividad>;
    latir: () => Promise<RespuestaDeActividad>;
    alCambiar: (vista: VistaDelReloj) => void;
    alVencer: () => void;
    ahora?: () => number;
    documento?: Document;
}

export interface RelojDeInactividad {
    /** «Seguir conectado»: latido inmediato, sin esperar la ventana. */
    seguir: () => void;
    detener: () => void;
}

export const MINIMO_ENTRE_LATIDOS_MS = 60_000;
export const REINTENTO_TRAS_FALLO_MS = 15_000;
export const ENTRADAS_HUMANAS = ['keydown', 'pointerdown', 'touchstart'] as const;

export function iniciarRelojDeInactividad(dependencias: DependenciasDelReloj): RelojDeInactividad {
    const { consultar, latir, alCambiar, alVencer } = dependencias;
    const ahora = dependencias.ahora ?? (() => Date.now());
    const documento = dependencias.documento ?? document;

    let detenido = false;
    let aplica = false;
    let venceEn = 0;
    let avisoMs = 0;
    let avisando = false;
    let ultimoLatido = 0;
    let latiendo = false;
    let temporizador: ReturnType<typeof setTimeout> | null = null;
    let cuentaAtras: ReturnType<typeof setInterval> | null = null;
    let latidoEnCola: ReturnType<typeof setTimeout> | null = null;

    function soltarTemporizadores(): void {
        if (temporizador !== null) {
            clearTimeout(temporizador);
            temporizador = null;
        }

        if (cuentaAtras !== null) {
            clearInterval(cuentaAtras);
            cuentaAtras = null;
        }
    }

    function ocultarAviso(): void {
        if (avisando) {
            avisando = false;
            alCambiar({ aviso: false });
        }
    }

    function pintarAviso(): void {
        const segundos = Math.max(0, Math.ceil((venceEn - ahora()) / 1_000));

        avisando = true;
        alCambiar({ aviso: true, segundos });

        if (segundos === 0) {
            soltarTemporizadores();
            void preguntar();
        }
    }

    function programar(): void {
        soltarTemporizadores();

        const faltan = venceEn - ahora();

        if (faltan > avisoMs) {
            ocultarAviso();
            // Al llegar al umbral se le pregunta al servidor antes de avisar.
            temporizador = setTimeout(() => void preguntar(), faltan - avisoMs);

            return;
        }

        pintarAviso();

        if (faltan > 0) {
            cuentaAtras = setInterval(pintarAviso, 1_000);
        }
    }

    function aplicar(respuesta: RespuestaDeActividad): void {
        if (detenido) {
            return;
        }

        if (respuesta === 'sin-sesion') {
            detener();
            alVencer();

            return;
        }

        aplica = respuesta.aplica && respuesta.restante !== null;

        if (!aplica) {
            soltarTemporizadores();
            ocultarAviso();

            return;
        }

        venceEn = ahora() + (respuesta.restante ?? 0) * 1_000;
        avisoMs = (respuesta.aviso ?? 0) * 1_000;
        programar();
    }

    async function pedir(operacion: () => Promise<RespuestaDeActividad>): Promise<void> {
        try {
            aplicar(await operacion());
        } catch {
            // Sin red o con el servidor caído no se cierra nada desde acá: se
            // reintenta, y el aviso (si estaba) sigue con su cuenta local.
            if (!detenido && aplica) {
                if (temporizador !== null) {
                    clearTimeout(temporizador);
                }

                temporizador = setTimeout(() => void preguntar(), REINTENTO_TRAS_FALLO_MS);
            }
        }
    }

    function preguntar(): Promise<void> {
        return pedir(consultar);
    }

    function mandarLatido(): void {
        if (latidoEnCola !== null) {
            clearTimeout(latidoEnCola);
            latidoEnCola = null;
        }

        // Un clic es `pointerdown` Y `click`: con uno en vuelo no sale otro.
        if (latiendo) {
            return;
        }

        latiendo = true;
        ultimoLatido = ahora();
        void pedir(latir).finally(() => {
            latiendo = false;
        });
    }

    function alHaberEntrada(): void {
        if (detenido || !aplica) {
            return;
        }

        const desdeElUltimo = ahora() - ultimoLatido;

        // Con el aviso en pantalla cualquier entrada real es «sigo aquí».
        if (avisando || desdeElUltimo >= MINIMO_ENTRE_LATIDOS_MS) {
            mandarLatido();

            return;
        }

        // Dentro de la ventana: un solo latido al cerrarla, para que la última
        // entrada no quede hasta un minuto sin contarse.
        if (latidoEnCola === null) {
            latidoEnCola = setTimeout(mandarLatido, MINIMO_ENTRE_LATIDOS_MS - desdeElUltimo);
        }
    }

    function alCambiarVisibilidad(): void {
        // En segundo plano el navegador estrangula los temporizadores: al volver se pregunta.
        if (!detenido && aplica && documento.visibilityState === 'visible') {
            void preguntar();
        }
    }

    function detener(): void {
        detenido = true;
        soltarTemporizadores();

        if (latidoEnCola !== null) {
            clearTimeout(latidoEnCola);
            latidoEnCola = null;
        }

        ENTRADAS_HUMANAS.forEach((entrada) => documento.removeEventListener(entrada, alHaberEntrada, true));
        documento.removeEventListener('visibilitychange', alCambiarVisibilidad);
    }

    // Captura: la entrada cuenta aunque un componente detenga su propagación.
    ENTRADAS_HUMANAS.forEach((entrada) => documento.addEventListener(entrada, alHaberEntrada, { capture: true, passive: true }));
    documento.addEventListener('visibilitychange', alCambiarVisibilidad);

    ultimoLatido = ahora();
    void preguntar();

    return {
        seguir: () => {
            if (!detenido) {
                mandarLatido();
            }
        },
        detener,
    };
}

/** «2 minutos», «1 minuto», «45 segundos», «1 segundo». */
export function tiempoEnPalabras(segundos: number): string {
    if (segundos >= 60) {
        const minutos = Math.ceil(segundos / 60);

        return minutos === 1 ? '1 minuto' : `${minutos} minutos`;
    }

    return segundos === 1 ? '1 segundo' : `${segundos} segundos`;
}
```

`resources/js/sesion/apiDeActividad.ts`

```ts
/*
 * Las dos peticiones del reloj de inactividad. Mismo origen, con la cookie de
 * sesión y el `X-XSRF-TOKEN` de la cookie (como `consola/sala/api.ts`).
 */
import type { EstadoDeActividad, RespuestaDeActividad } from './relojDeInactividad';

export const URL_DE_ACTIVIDAD = '/sesion/actividad';

function tokenXsrf(): string {
    const coincidencia = document.cookie.match(/(?:^|; )XSRF-TOKEN=([^;]*)/);

    return coincidencia?.[1] ? decodeURIComponent(coincidencia[1]) : '';
}

async function pedir(metodo: 'GET' | 'POST'): Promise<RespuestaDeActividad> {
    const respuesta = await fetch(URL_DE_ACTIVIDAD, {
        method: metodo,
        credentials: 'same-origin',
        // El latido que sale justo antes de navegar tiene que llegar igual.
        keepalive: metodo === 'POST',
        headers: {
            Accept: 'application/json',
            'X-Requested-With': 'XMLHttpRequest',
            'X-XSRF-TOKEN': tokenXsrf(),
        },
    });

    if (respuesta.status === 401 || respuesta.status === 419) {
        return 'sin-sesion';
    }

    if (!respuesta.ok) {
        throw new Error(`El servidor respondió ${respuesta.status} al reloj de inactividad.`);
    }

    const datos = (await respuesta.json()) as Partial<EstadoDeActividad>;

    return {
        aplica: datos.aplica === true,
        restante: typeof datos.restante === 'number' ? datos.restante : null,
        aviso: typeof datos.aviso === 'number' ? datos.aviso : null,
    };
}

export const consultarActividad = (): Promise<RespuestaDeActividad> => pedir('GET');

export const latirActividad = (): Promise<RespuestaDeActividad> => pedir('POST');
```

Tests de aceptación, completos.

`resources/js/sesion/relojDeInactividad.test.ts`

```ts
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import {
    iniciarRelojDeInactividad,
    MINIMO_ENTRE_LATIDOS_MS,
    REINTENTO_TRAS_FALLO_MS,
    tiempoEnPalabras,
} from '@/sesion/relojDeInactividad';
import type { RespuestaDeActividad, VistaDelReloj } from '@/sesion/relojDeInactividad';

/** Un servidor de mentira: plazo de 15 min, aviso de 2, salvo que el caso diga otra cosa. */
function montar(inicial: RespuestaDeActividad = { aplica: true, restante: 900, aviso: 120 }) {
    const vistas: VistaDelReloj[] = [];
    const servidor = {
        respuesta: inicial as RespuestaDeActividad | Error,
        consultas: 0,
        latidos: 0,
    };
    const responder = async (): Promise<RespuestaDeActividad> => {
        if (servidor.respuesta instanceof Error) {
            throw servidor.respuesta;
        }

        return servidor.respuesta;
    };
    const alVencer = vi.fn();

    const reloj = iniciarRelojDeInactividad({
        consultar: () => {
            servidor.consultas += 1;

            return responder();
        },
        latir: () => {
            servidor.latidos += 1;

            return responder();
        },
        alCambiar: (vista) => vistas.push(vista),
        alVencer,
    });

    return { reloj, servidor, vistas, alVencer };
}

const avanzar = (ms: number) => vi.advanceTimersByTimeAsync(ms);
const tecla = () => document.dispatchEvent(new KeyboardEvent('keydown', { key: 'a' }));
const ultima = (vistas: VistaDelReloj[]) => vistas.at(-1);

beforeEach(() => {
    vi.useFakeTimers();
    vi.setSystemTime(new Date('2026-11-18T10:00:00-03:00'));
});

afterEach(() => {
    vi.useRealTimers();
});

describe('reloj de inactividad', () => {
    it('al partir le pregunta al servidor y no manda ningún latido por su cuenta', async () => {
        const { servidor, vistas, reloj } = montar();
        await avanzar(0);

        expect(servidor.consultas).toBe(1);
        expect(servidor.latidos).toBe(0);
        expect(vistas).toEqual([]);

        reloj.detener();
    });

    it('si no aplica (interruptor apagado o cuenta exenta) no avisa ni late, aunque haya entradas', async () => {
        const { servidor, vistas, reloj } = montar({ aplica: false, restante: null, aviso: null });
        await avanzar(0);

        tecla();
        await avanzar(3 * 60 * 60_000);

        expect(servidor.latidos).toBe(0);
        expect(servidor.consultas).toBe(1);
        expect(vistas).toEqual([]);

        reloj.detener();
    });

    it('sin entradas, al llegar al umbral pregunta de nuevo y muestra el aviso con la cuenta atrás', async () => {
        const { servidor, vistas, reloj } = montar();
        await avanzar(0);

        servidor.respuesta = { aplica: true, restante: 120, aviso: 120 };
        await avanzar(780_000);

        expect(servidor.consultas).toBe(2);
        expect(ultima(vistas)).toEqual({ aviso: true, segundos: 120 });

        await avanzar(30_000);

        expect(ultima(vistas)).toEqual({ aviso: true, segundos: 90 });
        expect(servidor.latidos).toBe(0);

        reloj.detener();
    });

    it('si otra pestaña extendió la sesión, al llegar al umbral no avisa', async () => {
        const { servidor, vistas, reloj } = montar();
        await avanzar(0);

        servidor.respuesta = { aplica: true, restante: 850, aviso: 120 };
        await avanzar(780_000);

        expect(servidor.consultas).toBe(2);
        expect(vistas).toEqual([]);

        reloj.detener();
    });

    it('una entrada real manda un latido, y como mucho uno por minuto', async () => {
        const { servidor, reloj } = montar();
        await avanzar(0);

        await avanzar(MINIMO_ENTRE_LATIDOS_MS);
        tecla();
        tecla();
        document.dispatchEvent(new Event('pointerdown'));
        await avanzar(0);

        expect(servidor.latidos).toBe(1);

        await avanzar(20_000);
        tecla();
        await avanzar(0);

        expect(servidor.latidos).toBe(1);

        reloj.detener();
    });

    it('la última entrada dentro de la ventana no se pierde: sale un latido al cerrarla', async () => {
        const { servidor, reloj } = montar();
        await avanzar(0);
        await avanzar(MINIMO_ENTRE_LATIDOS_MS);
        tecla();
        await avanzar(20_000);
        tecla();

        await avanzar(MINIMO_ENTRE_LATIDOS_MS - 20_000);

        expect(servidor.latidos).toBe(2);

        // Y sin más entradas no sale ninguno más.
        await avanzar(5 * MINIMO_ENTRE_LATIDOS_MS);

        expect(servidor.latidos).toBe(2);

        reloj.detener();
    });

    it('con el aviso en pantalla, «Seguir conectado» late de inmediato y lo cierra', async () => {
        const { servidor, vistas, reloj } = montar({ aplica: true, restante: 100, aviso: 120 });
        await avanzar(0);

        expect(ultima(vistas)).toEqual({ aviso: true, segundos: 100 });

        servidor.respuesta = { aplica: true, restante: 900, aviso: 120 };
        reloj.seguir();
        await avanzar(0);

        expect(servidor.latidos).toBe(1);
        expect(ultima(vistas)).toEqual({ aviso: false });

        reloj.detener();
    });

    it('con el aviso en pantalla, cualquier entrada real también vale como «sigo aquí»', async () => {
        const { servidor, vistas, reloj } = montar({ aplica: true, restante: 100, aviso: 120 });
        await avanzar(0);

        servidor.respuesta = { aplica: true, restante: 900, aviso: 120 };
        tecla();
        await avanzar(0);

        expect(servidor.latidos).toBe(1);
        expect(ultima(vistas)).toEqual({ aviso: false });

        reloj.detener();
    });

    it('un clic en «Seguir conectado» (puntero y clic) manda un solo latido', async () => {
        const { servidor, reloj } = montar({ aplica: true, restante: 100, aviso: 120 });
        await avanzar(0);

        document.dispatchEvent(new Event('pointerdown'));
        reloj.seguir();
        await avanzar(0);

        expect(servidor.latidos).toBe(1);

        reloj.detener();
    });

    it('al llegar a cero pregunta y, si el servidor ya cerró la sesión, avisa que venció una sola vez', async () => {
        const { servidor, vistas, alVencer, reloj } = montar({ aplica: true, restante: 3, aviso: 120 });
        await avanzar(0);

        servidor.respuesta = 'sin-sesion';
        await avanzar(3_000);

        expect(ultima(vistas)).toEqual({ aviso: true, segundos: 0 });
        expect(alVencer).toHaveBeenCalledTimes(1);

        await avanzar(60_000);
        tecla();
        await avanzar(0);

        expect(alVencer).toHaveBeenCalledTimes(1);
        expect(servidor.latidos).toBe(0);

        reloj.detener();
    });

    it('un fallo de red no cierra nada: reintenta', async () => {
        const { servidor, alVencer, reloj } = montar();
        await avanzar(0);

        servidor.respuesta = new Error('sin red');
        await avanzar(780_000);

        expect(servidor.consultas).toBe(2);
        expect(alVencer).not.toHaveBeenCalled();

        servidor.respuesta = { aplica: true, restante: 900, aviso: 120 };
        await avanzar(REINTENTO_TRAS_FALLO_MS);

        expect(servidor.consultas).toBe(3);

        reloj.detener();
    });

    it('al volver a primer plano pregunta cuánto queda', async () => {
        const { servidor, reloj } = montar();
        await avanzar(0);

        document.dispatchEvent(new Event('visibilitychange'));
        await avanzar(0);

        expect(servidor.consultas).toBe(2);

        reloj.detener();
    });

    it('detenido no escucha más entradas ni deja temporizadores', async () => {
        const { servidor, reloj } = montar();
        await avanzar(0);

        reloj.detener();
        await avanzar(MINIMO_ENTRE_LATIDOS_MS);
        tecla();
        await avanzar(60 * 60_000);

        expect(servidor.latidos).toBe(0);
        expect(servidor.consultas).toBe(1);
        expect(vi.getTimerCount()).toBe(0);
    });
});

describe('tiempoEnPalabras', () => {
    it('habla en minutos sobre el minuto y en segundos debajo, con singular', () => {
        expect(tiempoEnPalabras(120)).toBe('2 minutos');
        expect(tiempoEnPalabras(61)).toBe('2 minutos');
        expect(tiempoEnPalabras(60)).toBe('1 minuto');
        expect(tiempoEnPalabras(45)).toBe('45 segundos');
        expect(tiempoEnPalabras(1)).toBe('1 segundo');
        expect(tiempoEnPalabras(0)).toBe('0 segundos');
    });
});
```

`resources/js/sesion/apiDeActividad.test.ts`

```ts
import { afterEach, describe, expect, it, vi } from 'vitest';
import { consultarActividad, latirActividad, URL_DE_ACTIVIDAD } from '@/sesion/apiDeActividad';

type Llamada = { url: string; opciones: RequestInit & { headers: Record<string, string> } };

function servidorQueResponde(estado: number, cuerpo: unknown = {}): Llamada[] {
    const llamadas: Llamada[] = [];

    vi.stubGlobal('fetch', async (url: string, opciones: Llamada['opciones']) => {
        llamadas.push({ url, opciones });

        return { ok: estado >= 200 && estado < 300, status: estado, json: async () => cuerpo };
    });

    return llamadas;
}

afterEach(() => {
    vi.unstubAllGlobals();
    document.cookie = 'XSRF-TOKEN=; expires=Thu, 01 Jan 1970 00:00:00 GMT';
});

describe('api del reloj de inactividad', () => {
    it('consultar es un GET al mismo origen, con la cookie y sin keepalive', async () => {
        const llamadas = servidorQueResponde(200, { aplica: true, restante: 840, aviso: 120 });

        expect(await consultarActividad()).toEqual({ aplica: true, restante: 840, aviso: 120 });
        expect(llamadas).toHaveLength(1);
        expect(llamadas[0]!.url).toBe(URL_DE_ACTIVIDAD);
        expect(llamadas[0]!.opciones.method).toBe('GET');
        expect(llamadas[0]!.opciones.credentials).toBe('same-origin');
        expect(llamadas[0]!.opciones.keepalive).toBe(false);
    });

    it('el latido es un POST con el testigo CSRF de la cookie y keepalive', async () => {
        document.cookie = 'XSRF-TOKEN=testigo%3Dde-prueba';
        const llamadas = servidorQueResponde(200, { aplica: true, restante: 900, aviso: 120 });

        await latirActividad();

        expect(llamadas[0]!.opciones.method).toBe('POST');
        expect(llamadas[0]!.opciones.keepalive).toBe(true);
        expect(llamadas[0]!.opciones.headers['X-XSRF-TOKEN']).toBe('testigo=de-prueba');
        expect(llamadas[0]!.opciones.headers.Accept).toBe('application/json');
    });

    it.each([401, 419])('un %i es «sin sesión», no un error', async (estado) => {
        servidorQueResponde(estado);

        expect(await consultarActividad()).toBe('sin-sesion');
    });

    it('cualquier otro fallo lanza: el reloj reintenta en vez de cerrar', async () => {
        servidorQueResponde(503);

        await expect(latirActividad()).rejects.toThrow('503');
    });

    it('una respuesta con forma rara se lee como «no aplica»', async () => {
        servidorQueResponde(200, { aplica: 'si', restante: '900' });

        expect(await consultarActividad()).toEqual({ aplica: false, restante: null, aviso: null });
    });
});
```

Verificación:

```
bash "$S/verificar.sh" sesion-inactiva 2 --rojo 'npx vitest run resources/js/sesion/relojDeInactividad.test.ts resources/js/sesion/apiDeActividad.test.ts'
bash "$S/verificar.sh" sesion-inactiva 2 'npx vitest run resources/js/sesion/relojDeInactividad.test.ts resources/js/sesion/apiDeActividad.test.ts'
bash "$S/verificar.sh" sesion-inactiva 2 'npx tsc --noEmit'
```

(El rojo exige que la línea de `vitest.config.ts` ya esté: sin ella Vitest no encuentra los archivos y sale con «No test files found», que también es salida distinta de cero.)

Commit: `feat(sesion): reloj de inactividad del navegador, con latido sólo tras una entrada real`

## Tarea 3

**Consola React: el aviso «¿Sigues ahí?» para todas las pantallas de `/consola`.**

Archivos nuevos: `resources/js/consola/components/ui/AvisoDeInactividad.tsx`, `resources/js/consola/components/ui/AvisoDeInactividad.test.tsx`.

Archivo que cambia: `resources/js/consola/app.tsx` (línea 135). Importar el componente y montarlo junto a la página, fuera de `<App>` (no usa Inertia; así cubre la sala, el muro, el mapa y el escritorio sin tocar cada página):

```tsx
    setup({ el, App, props }) {
        createRoot(el).render(
            <>
                <App {...props} />
                <AvisoDeInactividad />
            </>,
        );
    },
```

Manda la skill `inertia-react-design`. Se reutiliza el `Modal` de la consola (`components/ui/Modal.tsx`: `<dialog>` nativo con foco atrapado, `Esc`, y registrado en `dialogoActivo` para que la franja de pánico de la sala se portee dentro) y `Boton`. No se agrega ninguna librería ni estilo nuevo: hereda claro/oscuro y el contraste ya verificados del `Modal`.

Accesibilidad (WCAG 2.2 AA): 2.2.1 tiempo ajustable (aviso previo; seguir es una acción simple: el botón, `Esc`, o cualquier tecla o toque); el foco entra a «Seguir conectado»; la cuenta atrás va en `role="timer"` con `aria-live="off"` (no interrumpe cada segundo); el botón conserva el tamaño táctil de `Boton`; sin animación propia.

Implementación de referencia:

```tsx
/*
 * «Tu sesión se cerrará en N minutos»: el aviso previo al cierre por
 * inactividad, para TODA la consola (lo monta `app.tsx` junto a la página).
 *
 * La cuenta la lleva `@/sesion/relojDeInactividad` contra el servidor; este
 * componente sólo la pinta sobre el `Modal` de la consola (foco atrapado, `Esc`
 * y la franja de pánico porteada dentro, como cualquier otro diálogo).
 *
 * WCAG 2.2.1 (tiempo ajustable): se avisa antes, y seguir es UNA acción simple
 * —el botón, `Esc` o cualquier tecla o toque—. La cuenta atrás no se anuncia
 * segundo a segundo (`aria-live="off"`): el lector lee el aviso al abrirse.
 */
import { useCallback, useEffect, useRef, useState } from 'react';
import { Boton } from '@/consola/components/ui/Boton';
import { Modal } from '@/consola/components/ui/Modal';
import { consultarActividad, latirActividad } from '@/sesion/apiDeActividad';
import { iniciarRelojDeInactividad, tiempoEnPalabras } from '@/sesion/relojDeInactividad';
import type { RelojDeInactividad, RespuestaDeActividad, VistaDelReloj } from '@/sesion/relojDeInactividad';

export interface PropsDeAvisoDeInactividad {
    consultar?: () => Promise<RespuestaDeActividad>;
    latir?: () => Promise<RespuestaDeActividad>;
    /** Qué hacer cuando el servidor ya cerró la sesión. Por omisión, recargar: el servidor manda a ingresar y recuerda la pantalla. */
    alVencer?: () => void;
}

const recargar = (): void => window.location.reload();

export function AvisoDeInactividad({ consultar = consultarActividad, latir = latirActividad, alVencer = recargar }: PropsDeAvisoDeInactividad) {
    const [vista, setVista] = useState<VistaDelReloj>({ aviso: false });
    const reloj = useRef<RelojDeInactividad | null>(null);
    const botonDeSeguir = useRef<HTMLButtonElement>(null);

    useEffect(() => {
        const iniciado = iniciarRelojDeInactividad({ consultar, latir, alCambiar: setVista, alVencer });
        reloj.current = iniciado;

        return () => iniciado.detener();
        // Una sola vez por montaje: las dependencias son las del arranque.
        // eslint-disable-next-line react-hooks/exhaustive-deps
    }, []);

    const seguir = useCallback(() => {
        // Se cierra ya: si el latido no llega, el reloj lo vuelve a abrir en su próximo segundo.
        setVista({ aviso: false });
        reloj.current?.seguir();
    }, []);

    return (
        <Modal
            abierto={vista.aviso}
            titulo="¿Sigues ahí?"
            alCerrar={seguir}
            cerrarAlTocarElFondo={false}
            primerFocoRef={botonDeSeguir}
            acciones={
                <Boton ref={botonDeSeguir} variante="primario" onClick={seguir}>
                    Seguir conectado
                </Boton>
            }
        >
            <p>
                Por seguridad, tu sesión se cerrará en{' '}
                <strong role="timer" aria-live="off">
                    {tiempoEnPalabras(vista.aviso ? vista.segundos : 0)}
                </strong>{' '}
                si no hay actividad.
            </p>
            <p>Cualquier tecla o toque la mantiene abierta.</p>
        </Modal>
    );
}
```

Si el repo no usa la regla de ESLint del comentario `eslint-disable-next-line`, quitar ese comentario.

Test de aceptación, completo: `resources/js/consola/components/ui/AvisoDeInactividad.test.tsx`

```tsx
/*
 * AvisoDeInactividad — el aviso previo al cierre por inactividad en la consola.
 *
 * El reloj se prueba en `resources/js/sesion/relojDeInactividad.test.ts`; acá,
 * lo que ve y hace la persona: el diálogo se abre con la cuenta, el foco cae en
 * «Seguir conectado», y seguir (botón o `Esc`) manda el latido y lo cierra.
 */
import { act, cleanup, fireEvent, render, screen } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { AvisoDeInactividad } from '@/consola/components/ui/AvisoDeInactividad';
import type { RespuestaDeActividad } from '@/sesion/relojDeInactividad';

function elDialogo(): HTMLDialogElement {
    const dialogo = document.querySelector('dialog');

    if (!dialogo) {
        throw new Error('El componente no renderizó ningún <dialog>.');
    }

    return dialogo;
}

/** Monta el aviso contra un servidor de mentira y deja pasar la primera consulta. */
async function montar(inicial: RespuestaDeActividad) {
    const servidor = { respuesta: inicial, latidos: 0 };
    const alVencer = vi.fn();

    render(
        <AvisoDeInactividad
            consultar={async () => servidor.respuesta}
            latir={async () => {
                servidor.latidos += 1;

                return servidor.respuesta;
            }}
            alVencer={alVencer}
        />,
    );

    await act(() => vi.advanceTimersByTimeAsync(0));

    return { servidor, alVencer };
}

beforeEach(() => {
    vi.useFakeTimers();
    vi.setSystemTime(new Date('2026-11-18T10:00:00-03:00'));
});

afterEach(() => {
    cleanup();
    vi.useRealTimers();
});

describe('AvisoDeInactividad', () => {
    it('con tiempo de sobra no muestra nada', async () => {
        await montar({ aplica: true, restante: 900, aviso: 120 });

        expect(elDialogo().open).toBe(false);
    });

    it('si el cierre por inactividad no aplica, no muestra nada nunca', async () => {
        await montar({ aplica: false, restante: null, aviso: null });
        await act(() => vi.advanceTimersByTimeAsync(3 * 60 * 60_000));

        expect(elDialogo().open).toBe(false);
    });

    it('cuando falta poco abre el aviso, dice cuánto queda y deja el foco en «Seguir conectado»', async () => {
        await montar({ aplica: true, restante: 120, aviso: 120 });

        expect(elDialogo().open).toBe(true);
        expect(screen.getByRole('heading', { name: '¿Sigues ahí?' })).toBeTruthy();
        expect(screen.getByRole('timer').textContent).toBe('2 minutos');
        expect(screen.getByRole('timer').getAttribute('aria-live')).toBe('off');
        expect(document.activeElement).toBe(screen.getByRole('button', { name: 'Seguir conectado' }));
    });

    it('la cuenta atrás baja sola', async () => {
        await montar({ aplica: true, restante: 50, aviso: 120 });

        expect(screen.getByRole('timer').textContent).toBe('50 segundos');

        await act(() => vi.advanceTimersByTimeAsync(5_000));

        expect(screen.getByRole('timer').textContent).toBe('45 segundos');
    });

    it('«Seguir conectado» manda un latido y cierra el aviso', async () => {
        const { servidor } = await montar({ aplica: true, restante: 100, aviso: 120 });
        servidor.respuesta = { aplica: true, restante: 900, aviso: 120 };

        fireEvent.click(screen.getByRole('button', { name: 'Seguir conectado' }));
        await act(() => vi.advanceTimersByTimeAsync(0));

        expect(servidor.latidos).toBe(1);
        expect(elDialogo().open).toBe(false);
    });

    it('`Esc` también es seguir: manda el latido y cierra', async () => {
        const { servidor } = await montar({ aplica: true, restante: 100, aviso: 120 });
        servidor.respuesta = { aplica: true, restante: 900, aviso: 120 };

        fireEvent.keyDown(elDialogo(), { key: 'Escape' });
        await act(() => vi.advanceTimersByTimeAsync(0));

        expect(servidor.latidos).toBe(1);
        expect(elDialogo().open).toBe(false);
    });

    it('si el latido no sirvió (sigue faltando poco), el aviso vuelve a abrirse', async () => {
        const { servidor } = await montar({ aplica: true, restante: 100, aviso: 120 });

        fireEvent.click(screen.getByRole('button', { name: 'Seguir conectado' }));
        await act(() => vi.advanceTimersByTimeAsync(1_000));

        expect(servidor.latidos).toBe(1);
        expect(elDialogo().open).toBe(true);
    });

    it('cuando el servidor ya cerró la sesión, avisa una vez para volver a ingresar', async () => {
        const { servidor, alVencer } = await montar({ aplica: true, restante: 2, aviso: 120 });
        servidor.respuesta = 'sin-sesion';

        await act(() => vi.advanceTimersByTimeAsync(2_000));

        expect(alVencer).toHaveBeenCalledTimes(1);
    });
});
```

Verificación:

```
bash "$S/verificar.sh" sesion-inactiva 3 --rojo 'npx vitest run resources/js/consola/components/ui/AvisoDeInactividad.test.tsx'
bash "$S/verificar.sh" sesion-inactiva 3 'npx vitest run resources/js/consola/components/ui resources/js/sesion'
bash "$S/verificar.sh" sesion-inactiva 3 'npx tsc --noEmit'
```

Commit: `feat(consola): aviso previo al cierre por inactividad, con «Seguir conectado»`

## Tarea 4

**Panel Filament: el mismo aviso con un `<dialog>` nativo, sin React.**

Archivos nuevos:

- `resources/views/partials/aviso-de-inactividad.blade.php`
- `resources/js/sesion/avisoDelPanel.ts`
- `resources/js/sesion-inactiva-panel.ts` (entrada de Vite)
- `resources/js/sesion/avisoDelPanel.test.ts`
- `tests/Feature/Sesion/AvisoDeInactividadEnElPanelTest.php`

Archivos que cambian:

- `vite.config.js`: en `input`, después de `'resources/js/filepond-accesible.js',` (línea 40), agregar `'resources/js/sesion-inactiva-panel.ts',` con un comentario SIN comillas simples dentro (los candados leen el bloque con una expresión regular sobre `'…'`).
- `app/Providers/Filament/AdminPanelProvider.php`: (a) en el `renderHook(PanelsRenderHook::HEAD_END, …)` que arma `$entradas` (línea 389), sumar `PlazoDeInactividad::activo() ? 'resources/js/sesion-inactiva-panel.ts' : null,` después de `'resources/js/filepond-accesible.js',`; (b) un hook nuevo:

```php
            ->renderHook(
                PanelsRenderHook::BODY_END,
                fn (): string => Blade::render("@include('partials.aviso-de-inactividad')"),
            )
```

  con `use App\Support\Sesion\PlazoDeInactividad;` en orden alfabético (Pint).
- `resources/css/filament/admin/theme.css`: al final, los estilos del diálogo (fuera de `@layer`, como el resto del archivo):

```css
/* Aviso previo al cierre por inactividad (partials/aviso-de-inactividad.blade.php). */
.aviso-de-inactividad {
    width: min(28rem, calc(100vw - 2rem));
    padding: 1.5rem;
    border: 1px solid var(--gray-200);
    border-radius: 0.75rem;
    background-color: #fff;
    color: var(--gray-950);
}

.aviso-de-inactividad::backdrop {
    background-color: rgb(0 0 0 / 0.5);
}

.aviso-de-inactividad__titulo {
    font-size: 1.125rem;
    font-weight: 600;
}

.aviso-de-inactividad__texto {
    margin-top: 0.5rem;
    font-size: 0.875rem;
    color: var(--gray-700);
}

.aviso-de-inactividad__acciones {
    display: flex;
    justify-content: flex-end;
    margin-top: 1.25rem;
}

.dark .aviso-de-inactividad {
    border-color: var(--gray-700);
    background-color: var(--gray-900);
    color: #fff;
}

.dark .aviso-de-inactividad__texto {
    color: var(--gray-300);
}
```

  (`--gray-*` son las variables que este archivo ya usa, p. ej. líneas 239 y 246. Texto `gray-700` sobre blanco y `gray-300` sobre `gray-900` superan 4.5:1.)

Manda la skill `blade-livewire-design`. React no entra al panel: el diálogo es HTML del servidor y lo mueve un guion sin framework. El panel navega en SPA (`wire:navigate`) y reemplaza el `<body>`: por eso el guion no guarda referencias, busca el diálogo por id cada vez y escucha el clic delegado en el documento.

Implementación de referencia:

`resources/views/partials/aviso-de-inactividad.blade.php`

```blade
@php
    use App\Support\Sesion\PlazoDeInactividad;

    $cuenta = auth()->user();
    $aplica = $cuenta instanceof \App\Models\User
        && PlazoDeInactividad::activo()
        && PlazoDeInactividad::segundosPara($cuenta) !== null;
@endphp

@if ($aplica)
    <dialog
        id="aviso-de-inactividad"
        class="aviso-de-inactividad"
        aria-labelledby="aviso-de-inactividad-titulo"
        aria-describedby="aviso-de-inactividad-texto"
    >
        <h2 id="aviso-de-inactividad-titulo" class="aviso-de-inactividad__titulo">¿Sigues ahí?</h2>

        <p id="aviso-de-inactividad-texto" class="aviso-de-inactividad__texto">
            Por seguridad, tu sesión se cerrará en
            <strong data-cuenta-atras role="timer" aria-live="off">unos minutos</strong>
            si no hay actividad. Cualquier tecla o toque la mantiene abierta.
        </p>

        <div class="aviso-de-inactividad__acciones">
            <x-filament::button type="button" color="primary" data-seguir-conectado>
                Seguir conectado
            </x-filament::button>
        </div>
    </dialog>
@endif
```

`resources/js/sesion/avisoDelPanel.ts`

```ts
/*
 * El aviso previo al cierre por inactividad en el panel (Filament), sin React:
 * un `<dialog>` nativo que escribe `partials/aviso-de-inactividad.blade.php`.
 *
 * El panel navega en modo SPA (`wire:navigate`): el `<body>` se reemplaza y con
 * él el `<dialog>`. Por eso acá NO se guarda ninguna referencia al elemento: se
 * busca por id cada vez, y el clic se escucha delegado en el documento.
 */
import { consultarActividad, latirActividad } from './apiDeActividad';
import { iniciarRelojDeInactividad, tiempoEnPalabras } from './relojDeInactividad';
import type { DependenciasDelReloj, RelojDeInactividad, VistaDelReloj } from './relojDeInactividad';

export const ID_DEL_AVISO = 'aviso-de-inactividad';

type Opciones = Partial<Pick<DependenciasDelReloj, 'consultar' | 'latir' | 'alVencer'>> & { documento?: Document };

export function montarAvisoDelPanel(opciones: Opciones = {}): RelojDeInactividad {
    const documento = opciones.documento ?? document;

    function pintar(vista: VistaDelReloj): void {
        const dialogo = documento.getElementById(ID_DEL_AVISO) as HTMLDialogElement | null;

        if (dialogo === null) {
            return;
        }

        if (!vista.aviso) {
            if (dialogo.open) {
                dialogo.close();
            }

            return;
        }

        const cuenta = dialogo.querySelector('[data-cuenta-atras]');

        if (cuenta !== null) {
            cuenta.textContent = tiempoEnPalabras(vista.segundos);
        }

        if (!dialogo.open) {
            dialogo.showModal();
            dialogo.querySelector<HTMLElement>('[data-seguir-conectado]')?.focus();
        }
    }

    const reloj = iniciarRelojDeInactividad({
        consultar: opciones.consultar ?? consultarActividad,
        latir: opciones.latir ?? latirActividad,
        alCambiar: pintar,
        alVencer: opciones.alVencer ?? (() => window.location.reload()),
        documento,
    });

    // El puntero y el teclado ya cuentan como entrada en el reloj; el `click`
    // cubre a quien activa el botón con una tecnología de apoyo que no los emite.
    documento.addEventListener('click', (evento) => {
        if (evento.target instanceof Element && evento.target.closest('[data-seguir-conectado]') !== null) {
            documento.querySelector<HTMLDialogElement>(`#${ID_DEL_AVISO}`)?.close();
            reloj.seguir();
        }
    });

    return reloj;
}
```

`resources/js/sesion-inactiva-panel.ts`

```ts
/*
 * Entrada de Vite del aviso de inactividad del PANEL. La carga
 * `AdminPanelProvider` sólo con el interruptor `cierre-por-inactividad`
 * encendido. Una sola vez por documento: en modo SPA el guion no se repite.
 */
import { montarAvisoDelPanel } from './sesion/avisoDelPanel';

montarAvisoDelPanel();
```

Tests de aceptación, completos.

`tests/Feature/Sesion/AvisoDeInactividadEnElPanelTest.php`

```php
<?php

declare(strict_types=1);

use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

/*
 * El aviso previo al cierre por inactividad en el panel: un `<dialog>` nativo
 * (sin React: una página es de Filament o de Inertia, nunca mitad y mitad) que
 * sólo se escribe si a esa cuenta le aplica el cierre.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
});

it('apagado, el panel no escribe el aviso', function () {
    $this->actingAs(usuarioConRol(Roles::SUPERVISOR))
        ->get('/admin')
        ->assertOk()
        ->assertDontSee('id="aviso-de-inactividad"', false);
});

it('encendido, el panel escribe el diálogo con nombre accesible, la cuenta sin anunciar y el botón de seguir', function () {
    Feature::activate('cierre-por-inactividad');

    $html = $this->actingAs(usuarioConRol(Roles::SUPERVISOR))->get('/admin')->assertOk()->getContent();

    expect($html)->toContain('<dialog')
        ->and($html)->toContain('id="aviso-de-inactividad"')
        ->and($html)->toContain('aria-labelledby="aviso-de-inactividad-titulo"')
        ->and($html)->toContain('id="aviso-de-inactividad-titulo"')
        ->and($html)->toContain('¿Sigues ahí?')
        ->and($html)->toContain('Seguir conectado')
        ->and($html)->toMatch('/<strong[^>]*data-cuenta-atras[^>]*role="timer"[^>]*aria-live="off"/')
        ->and($html)->toMatch('/<button[^>]*data-seguir-conectado/s')
        ->and(substr_count($html, 'id="aviso-de-inactividad"'))->toBe(1);
});

it('a una cuenta exenta (puesto de sala) no se le escribe', function () {
    Feature::activate('cierre-por-inactividad');
    config()->set('seguridad.sesion_inactiva.sala.minutos', 0);

    $this->actingAs(usuarioConRol(Roles::OPERADOR))
        ->get('/admin')
        ->assertOk()
        ->assertDontSee('id="aviso-de-inactividad"', false);
});

it('la pantalla de ingreso no lo lleva', function () {
    Feature::activate('cierre-por-inactividad');

    $this->get('/admin/login')
        ->assertOk()
        ->assertDontSee('id="aviso-de-inactividad"', false);
});

it('el guion del aviso sólo se carga con el interruptor encendido, y Vite lo compila', function () {
    $proveedor = (string) file_get_contents(app_path('Providers/Filament/AdminPanelProvider.php'));
    $vite = (string) file_get_contents(base_path('vite.config.js'));

    expect($proveedor)->toMatch('/PlazoDeInactividad::activo\(\)[^;]*resources\/js\/sesion-inactiva-panel\.ts/s')
        ->and($vite)->toContain("'resources/js/sesion-inactiva-panel.ts'");
});

it('el panel no monta React para el aviso', function () {
    $entrada = (string) file_get_contents(resource_path('js/sesion-inactiva-panel.ts'));
    $modulo = (string) file_get_contents(resource_path('js/sesion/avisoDelPanel.ts'));

    expect($entrada.$modulo)->not->toContain("from 'react")
        ->and($entrada.$modulo)->not->toContain('@inertiajs');
});
```

`resources/js/sesion/avisoDelPanel.test.ts`

```ts
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { ID_DEL_AVISO, montarAvisoDelPanel } from '@/sesion/avisoDelPanel';
import type { RespuestaDeActividad } from '@/sesion/relojDeInactividad';

/** El mismo marcado que escribe `partials/aviso-de-inactividad.blade.php`. */
function pintarElParcial(): HTMLDialogElement {
    document.body.innerHTML = `
        <main><button type="button" id="otro">Otra cosa</button></main>
        <dialog id="${ID_DEL_AVISO}" aria-labelledby="aviso-de-inactividad-titulo">
            <h2 id="aviso-de-inactividad-titulo">¿Sigues ahí?</h2>
            <p>Por seguridad, tu sesión se cerrará en <strong data-cuenta-atras role="timer" aria-live="off"></strong> si no hay actividad.</p>
            <button type="button" data-seguir-conectado>Seguir conectado</button>
        </dialog>`;

    const dialogo = document.getElementById(ID_DEL_AVISO) as HTMLDialogElement;

    // jsdom no implementa `showModal()` ni `close()`: lo mínimo para que `open` refleje el estado.
    dialogo.showModal = function (this: HTMLDialogElement): void {
        this.setAttribute('open', '');
    };
    dialogo.close = function (this: HTMLDialogElement): void {
        this.removeAttribute('open');
    };

    return dialogo;
}

async function montar(inicial: RespuestaDeActividad) {
    const servidor = { respuesta: inicial, latidos: 0 };
    const alVencer = vi.fn();

    const reloj = montarAvisoDelPanel({
        consultar: async () => servidor.respuesta,
        latir: async () => {
            servidor.latidos += 1;

            return servidor.respuesta;
        },
        alVencer,
    });

    await vi.advanceTimersByTimeAsync(0);

    return { servidor, alVencer, reloj };
}

beforeEach(() => {
    vi.useFakeTimers();
    vi.setSystemTime(new Date('2026-11-18T10:00:00-03:00'));
});

afterEach(() => {
    vi.useRealTimers();
    document.body.innerHTML = '';
});

describe('aviso de inactividad del panel', () => {
    it('con tiempo de sobra el diálogo queda cerrado', async () => {
        const dialogo = pintarElParcial();
        const { reloj } = await montar({ aplica: true, restante: 900, aviso: 120 });

        expect(dialogo.open).toBe(false);

        reloj.detener();
    });

    it('cuando falta poco lo abre, escribe la cuenta y enfoca «Seguir conectado»', async () => {
        const dialogo = pintarElParcial();
        const { reloj } = await montar({ aplica: true, restante: 120, aviso: 120 });

        expect(dialogo.open).toBe(true);
        expect(dialogo.querySelector('[data-cuenta-atras]')?.textContent).toBe('2 minutos');
        expect(document.activeElement).toBe(dialogo.querySelector('[data-seguir-conectado]'));

        await vi.advanceTimersByTimeAsync(70_000);

        expect(dialogo.querySelector('[data-cuenta-atras]')?.textContent).toBe('50 segundos');

        reloj.detener();
    });

    it('el clic en «Seguir conectado» manda un latido y lo cierra', async () => {
        const dialogo = pintarElParcial();
        const { servidor, reloj } = await montar({ aplica: true, restante: 100, aviso: 120 });
        servidor.respuesta = { aplica: true, restante: 900, aviso: 120 };

        dialogo.querySelector<HTMLButtonElement>('[data-seguir-conectado]')?.click();
        await vi.advanceTimersByTimeAsync(0);

        expect(servidor.latidos).toBe(1);
        expect(dialogo.open).toBe(false);

        reloj.detener();
    });

    it('un clic en cualquier otra parte no es «Seguir conectado»', async () => {
        pintarElParcial();
        const { servidor, reloj } = await montar({ aplica: true, restante: 900, aviso: 120 });

        document.getElementById('otro')?.click();
        await vi.advanceTimersByTimeAsync(0);

        expect(servidor.latidos).toBe(0);

        reloj.detener();
    });

    it('sobrevive a la navegación SPA: usa el diálogo que haya en el documento en ese momento', async () => {
        pintarElParcial();
        const { reloj } = await montar({ aplica: true, restante: 46, aviso: 120 });

        // `wire:navigate` reemplaza el <body>: el diálogo de antes ya no existe.
        const nuevo = pintarElParcial();
        await vi.advanceTimersByTimeAsync(1_000);

        expect(nuevo.open).toBe(true);
        expect(nuevo.querySelector('[data-cuenta-atras]')?.textContent).toBe('45 segundos');

        reloj.detener();
    });

    it('sin el diálogo en la página (el parcial no se emitió) no falla', async () => {
        document.body.innerHTML = '<main></main>';
        const { alVencer, reloj } = await montar({ aplica: true, restante: 100, aviso: 120 });

        await vi.advanceTimersByTimeAsync(5_000);

        expect(alVencer).not.toHaveBeenCalled();

        reloj.detener();
    });

    it('cuando el servidor ya cerró la sesión avisa para volver a ingresar', async () => {
        pintarElParcial();
        const { servidor, alVencer } = await montar({ aplica: true, restante: 2, aviso: 120 });
        servidor.respuesta = 'sin-sesion';

        await vi.advanceTimersByTimeAsync(2_000);

        expect(alVencer).toHaveBeenCalledTimes(1);
    });
});
```

Verificación:

```
bash "$S/verificar.sh" sesion-inactiva 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Sesion/AvisoDeInactividadEnElPanelTest.php'
bash "$S/verificar.sh" sesion-inactiva 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Sesion tests/Feature/EntradasDeViteTest.php tests/Feature/MapasDelPanelTest.php tests/Feature/AccesibilidadDelPanelTest.php tests/Feature/ModalesSinBurbujaNativaTest.php'
bash "$S/verificar.sh" sesion-inactiva 4 'npx vitest run resources/js/sesion'
bash "$S/verificar.sh" sesion-inactiva 4 'node --test tests/js/entrypoints-vite.test.js'
bash "$S/verificar.sh" sesion-inactiva 4 'npx tsc --noEmit'
```

Commit: `feat(panel): aviso previo al cierre por inactividad con diálogo nativo`

## Tarea 5

**Runbook, registro de cambios y guía del repo.**

- `docs/DESPLIEGUE.md`: sección nueva «Encender el cierre por inactividad (`cierre-por-inactividad`)», junto a «Encender la sala de operaciones». Debe decir: qué cuenta como actividad y qué no; las tres variables y sus valores por omisión; que nace apagado y cómo se enciende y se vuelve atrás (`php artisan feature cierre-por-inactividad encendida|apagada|por-defecto`, efecto en la petición siguiente, sin redeploy); **antes de encender**: decidir el plazo general, decidir si la sala queda exenta (`SESION_INACTIVA_SALA_MINUTOS=0`) o con plazo propio, y comprobar que la cuenta con que se abre el televisor del muro y cada puesto de sala tiene SÓLO el rol operador (con otro rol encima usa el plazo general y el televisor se cerraría); que la exención y cada cierre quedan en el registro de actividad (`seguridad`); que la app de terreno no cambia; qué ve la persona (aviso «¿Sigues ahí?» con la cuenta atrás y «Seguir conectado»); y la limitación conocida de las páginas sin guion (segundo factor, `/app-de-terreno`): ahí sólo cuentan las navegaciones.
- `CHANGELOG.md`, en `## [Sin publicar]` → `### Agregado`: una entrada en el formato del archivo (qué hace, «**Nace apagado: al desplegar no cambia nada.**», «**Al desplegar:** no hay migraciones; variables opcionales `SESION_INACTIVA_MINUTOS`, `SESION_INACTIVA_AVISO_SEGUNDOS`, `SESION_INACTIVA_SALA_MINUTOS`», «**Antes de encenderlo:** …», candados: los cinco archivos de test de este plan). Y corregir la frase «A saber: … la sesión no vence por inactividad» de la entrada de la sala (línea 12) agregando que deja de ser cierto con el interruptor encendido.
- `CLAUDE.md` del repo: en «Interruptores (Pennant)» una línea para `cierre-por-inactividad` (qué gobierna, dónde está el runbook); en «Consola de operador» cambiar «declara **17** entradas» (línea 372) por **18** nombrando `resources/js/sesion-inactiva-panel.ts`, y una viñeta: el aviso lo monta `app.tsx` para toda la consola y el reloj vive en `resources/js/sesion/` (lo comparte el panel, sin React).
- `resources/js/consola/sala/useSesionViva.ts`: sólo el comentario de cabecera, para que no mienta: su latido mantiene la sesión de Laravel, pero con `cierre-por-inactividad` encendido no cuenta como actividad humana. Sin cambio de código.

Verificación:

```
bash "$S/verificar.sh" sesion-inactiva 5 --rojo 'grep -q "cierre-por-inactividad" docs/DESPLIEGUE.md CHANGELOG.md CLAUDE.md'
bash "$S/verificar.sh" sesion-inactiva 5 'grep -l "cierre-por-inactividad" docs/DESPLIEGUE.md CHANGELOG.md CLAUDE.md | wc -l | grep -qx 3'
bash "$S/verificar.sh" sesion-inactiva 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DocumentacionAlDiaTest.php tests/Feature/EntradasDeViteTest.php'
bash "$S/verificar.sh" sesion-inactiva 5 'npx vitest run resources/js/consola/sala'
```

(El rojo: `grep -q` con varios archivos sale 0 si CUALQUIERA lo contiene; antes de esta tarea ninguno de los tres lo nombra, así que sale 1.)

Commit: `docs(sesion): runbook, registro de cambios y guía del cierre por inactividad`

## Tarea final

```
bash "$S/verificar.sh" sesion-inactiva final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" sesion-inactiva final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" sesion-inactiva final 'npm run test:js'
bash "$S/verificar.sh" sesion-inactiva final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" sesion-inactiva final 'npx tsc --noEmit'
bash "$S/verificar.sh" sesion-inactiva final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" sesion-inactiva final './vendor/bin/pint --test'
bash "$S/verificar.sh" sesion-inactiva final 'red-team-fuzzer .'
bash "$S/verificar.sh" sesion-inactiva final 'universal-pattern-detector --with-semgrep .'
bash "$S/verificar.sh" sesion-inactiva final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" preparar'
bash "$S/verificar.sh" sesion-inactiva final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" probar consola-sala.spec.ts consola-accesibilidad.spec.ts consola-marco-a11y.spec.ts consola-muro.spec.ts consola-sala-pwa.spec.ts panel-spa.spec.ts panel-modales.spec.ts panel-a11y-fase4.spec.ts'
bash "$S/verificar.sh" sesion-inactiva final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" bajar'
```

Los specs de Playwright corren con el interruptor apagado (como nace): cobran que montar el aviso en la consola y el gancho en el panel no rompen nada ni agregan hallazgos de axe. El aviso encendido lo cobran los tests de las tareas 3 y 4; su revisión en navegador real (claro y oscuro, escritorio y móvil, teclado) queda para el cierre de la rama, antes de encender el interruptor en producción.

## Fuera de alcance

- Encender el interruptor en producción y elegir los valores definitivos (plazo general, aviso, sala exenta o con plazo, qué roles son «puesto de sala»): decisión de César.
- Atar la exención de sala a un equipo o a una red (lista de IP de la central): este plan la ata al rol; el «puesto» físico es un plan aparte si se quiere.
- Exponer `cierre-por-inactividad` en la página «Interruptores del sistema» del panel (lista cerrada `InterruptoresAdministrables`): por ahora se maneja con `php artisan feature`.
- El reloj y el aviso en las pantallas del paquete `laravel-muni-mfa` (`/verificar-mfa`, «Métodos de verificación») y en `/app-de-terreno`: ahí sólo cuentan las navegaciones iniciadas por la persona. Llevarlo al paquete es un cambio en `muni-graneros/laravel-muni-mfa`.
- Cortar el WebSocket de Reverb al cerrar la sesión por inactividad desde el servidor: la pestaña se recarga sola al vencer (y con eso cae su socket); el corte del lado servidor es el plan `corte-en-vivo`.
- Los tokens de la app de terreno (30 días, `config/sanctum.php:53`) y cualquier tope de inactividad en el APK.
- Cambiar `SESSION_LIFETIME` o el driver de sesión, y retirar `useSesionViva` o los sondeos.
- Un spec nuevo de Playwright para el aviso con el interruptor encendido.
- Propagar el mecanismo a los demás sistemas municipales.

PLAN_LISTO
