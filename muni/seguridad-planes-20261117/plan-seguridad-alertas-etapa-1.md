# Plan: Seguridad — alertas técnicas, etapa 1: el sistema avisa antes que el usuario

Slug: `alertas-etapa-1`. Base: `<<BASE>>` (la punta de `develop` DESPUÉS del release del 17-nov-2026). Se construye en una rama nueva que parte de ese commit. El diagnóstico se leyó en `release/claude-integracion-20261117` (punta `590f2123`), que es lo que se despliega hoy: si al partir de `<<BASE>>` una línea citada se movió, manda el contenido citado, no el número.

Origen: bloque C del diseño `diseno-terreno-pruebas-actualizacion-monitoreo.md` (aprobado por el dueño, primera etapa). Restricción del dueño: sin ambiente de ensayo y sin presupuesto nuevo, **todo dentro de la aplicación** (el lector del log de Caddy y el sondeo externo del diseño original quedan fuera: ver «Fuera de alcance»).

## Diagnóstico

Incidente del 17-nov-2026 (`tests/Feature/CuposDeTerrenoSeparadosTest.php:22-33`): una patrulla volvió de 38 minutos sin cobertura, la app soltó 468 `POST /api/patrullero/ubicacion` en 8 segundos y 347 recibieron 429; en el log de Caddy quedaron 360 respuestas 429 (354 en `ubicacion`, 3 en `turno`, 3 en `turno/cerrar`). Nadie se enteró hasta que lo dijo el usuario. Lo que existe hoy y por qué no avisó:

### A. Qué mide el sistema hoy

- Spatie Health (`spatie/laravel-health` ^1.40, `composer.json:38`) corre cada minuto (`routes/console.php:262-265`) con las revisiones registradas en `AppServiceProvider::comprobacionesDeSalud()` (`app/Providers/AppServiceProvider.php:936-986`): base, Redis, caché, disco, Horizon, planificador, modo depuración, migraciones, OSRM, transcriptor y visión. Las propias viven en `app/Support/Salud/` (`MigracionesAlDiaCheck`, `OsrmCheck`, `TranscriptorCheck`, `VisionCheck`) y siguen el molde de `app/Support/Salud/OsrmCheck.php:29-72`: `extends Check`, `run(): Result`, sin estado, «no aplica» se dice con `ok()` y no con `skipped` (`:41-43`).
- `Health::clearChecks()->checks([...])` (`AppServiceProvider.php:938`) es obligatorio bajo Octane; `tests/Feature/SaludComprobadaTest.php:69-75` lo cobra. Las revisiones nuevas se agregan DENTRO de esa lista.
- Ninguna revisión cuenta respuestas 429 ni 5xx. El único código que toca el 429 de terreno arma la respuesta: los limitadores `terreno-rastro` (300 puntos/min, 30 lotes/min) y `terreno-acciones` (120/min) en `app/Providers/AppServiceProvider.php:548-560`, y el `render` de excepciones de `bootstrap/app.php:496-600`, que sólo reescribe 419/429 de la denuncia y del acceso.
- Las rutas de terreno tienen nombre: `api.terreno.*` (`routes/api.php:61-104`) y `api.patrullero.*` (`routes/api.php:129-139`, p. ej. `api.patrullero.ubicacion`, `api.patrullero.ubicacion.lote`, `api.patrullero.turno`, `api.patrullero.turno.cerrar`, `api.patrullero.panico`). No hay ningún `$middleware->api(...)` en `bootstrap/app.php` (`:199-363`): el grupo `api` es el de fábrica.
- Móviles callados: `avisos:sin-senal` (`app/Console/Commands/AvisarSenalPerdida.php:41-110`, cada 5 min, `routes/console.php:235-239`) avisa **a la sala** a los 20 min (`config/avisos.php:83`). No hay vista técnica. La frescura se deriva con `Vehiculo::estadoDeSenal()` (`app/Models/Vehiculo.php:151-160`) y `EstadoDeSenal::segundosDesde()` (`app/Enums/EstadoDeSenal.php:54-61`); el estado operativo del turno es `turnos.estado_despacho` (`app/Enums/EstadoDespacho.php:20-23`: `disponible`, `en_camino`, `en_sitio`, `fuera_servicio`; `app/Models/Turno.php:75-90`).
- Reverb: la única revisión mira configuración (`app/Filament/Pages/SaludDelSistema.php:201-233`), no si contesta. Reverb 1.11 trae `GET /up` (`vendor/laravel/reverb/src/Servers/Reverb/Factory.php:106`), ya usado por el healthcheck de Docker (`tests/Unit/HealthcheckDeReverbTest.php:23-32`). El servidor llega a Reverb por `broadcasting.connections.reverb.options.{scheme,host,port}` (`config/broadcasting.php:89-109`).
- Cola: `HorizonCheck` (`AppServiceProvider.php:956`) dice si Horizon corre. El latido real del worker (`App\Support\Salud\Latido`, `app/Support/Salud/Latido.php:28-93`) y los `failed_jobs` de 24 h sólo se ven abriendo la pantalla (`SaludDelSistema.php:120-153` y `:178-199`).

### B. Por dónde avisa hoy

- Sólo por correo, con UN tope de un aviso por hora **para todas las revisiones juntas** (`config/health.php:45-63`; `vendor/spatie/laravel-health/src/Notifications/CheckFailedNotification.php:28-61`: la llave del tope es por canal, no por revisión). Un aviso de disco tapa durante una hora cualquier otra falla, y nada avisa cuando el problema termina.
- El destinatario es `HEALTH_TO_ADDRESS` (`config/health.php:72`, por omisión `''`): **`config/health.php` no la exige**. `HEALTH_NOTIFICATIONS_ENABLED` vale `true` por omisión en la configuración (`config/health.php:43`) y `false` en el ejemplo (`.env.example:559-560`). Con la primera encendida y la segunda vacía, el sistema «avisa» a nadie y nada lo delata: `app:preflight-despliegue` no lo mira (`app/Console/Commands/PreflightDespliegue.php:73-97`). No se leyó ningún valor real: sólo nombres de variables y la configuración.
- En el panel: la franja «Los avisos no están saliendo» (`resources/views/partials/aviso-cola-caida.blade.php:1-76`), colgada de `PanelsRenderHook::PAGE_START` (`app/Providers/Filament/AdminPanelProvider.php:422-425`), y la página `SaludDelSistema` (`SaludDelSistema.php:64-77`). Su candado es `tests/Feature/AvisoDeColaCaidaTest.php:37-58`.
- Bitácora: `activity('<canal>')->event()->withProperties()->log()` (`app/Services/Incidentes/PapeleraDeIncidentes.php:35-40`), visible en el recurso de actividad del panel.
- No hay marca de «despliegue en curso»: ni en la configuración ni en `docker/docker-entrypoint.prod.sh:60-91`. Tampoco hay Telegram ni otro canal de mensajería en el VPS, y el dueño no ha decidido cuál usar.

### C. Decisiones de este plan

1. **De dónde sale el dato de 429/5xx.** Un middleware del grupo `api` (`ContarRespuestasDeTerreno`) mira el código de la respuesta ya armada y, sólo si es 429 o 5xx y la ruta se llama `api.patrullero.*` o `api.terreno.*`, incrementa un contador en la caché (Redis en producción): una llave por (clase, nombre de ruta, minuto), con vencimiento. La petición normal no paga nada (ni una operación de caché). No se guarda usuario, IP, token, cuerpo ni URL: sólo el nombre de la ruta y la clase del código. Se usa `Cache` y no `Redis::` porque la suite corre con `CACHE_STORE=array` (`phpunit.xml:26`).
2. **Umbrales iniciales** (todos en `config/alertas-tecnicas.php`, ajustables por variable):
   - 429: aviso desde **20** y falla desde **100** en 5 minutos. El 17-nov fueron 347 en 8 segundos con el cupo viejo; con el cupo de hoy (300/min, `AppServiceProvider.php:558`) la misma ráfaga de 468 deja 168 rechazos: 100 queda por debajo y el aviso habría salido. 20 es el valor del diseño: una app al día manda lotes (30/min) y no debería ver ni un 429.
   - 429 en ruta crítica (`api.patrullero.turno.cerrar`, `api.patrullero.panico`): falla desde **1**. El 17-nov hubo 3 en `turno/cerrar`: «Cerrar turno» rechazado es el síntoma que vio el usuario.
   - 5xx: aviso desde **2** y falla desde **5** en 5 minutos (valor del diseño; el 17-nov no hubo 5xx de terreno).
   - Móvil callado: **10** minutos con turno abierto y estado `disponible` o `en_camino`. La app reporta cada 15–20 s (`app/Enums/EstadoDeSenal.php:16`), la sala se entera a los 20 (`config/avisos.php:83`) y el 17-nov el silencio duró 38: con 10, el aviso técnico sale 26 minutos antes de que terminara. Un móvil = aviso (lo normal es una zona sin cobertura); **2 o más a la vez** = falla (apunta al servidor o a la red, no a una patrulla).
   - Trabajos fallidos: aviso desde 1 y falla desde 10 en 15 minutos; cola sin latido hace 5 minutos = falla (el mismo plazo que ya usa la franja, `aviso-cola-caida.blade.php:5-9`).
3. **Antirruido.** El avisador no manda nada por cada corrida: guarda por revisión el nivel avisado y una racha. Abre cuando el mismo nivel se repite **2 corridas seguidas** (2 minutos), cierra cuando «bien» se repite 2 corridas seguidas, y avisa UNA vez al abrir, UNA al agravarse (aviso → falla) y UNA al cerrar. Las revisiones que cambian en la misma corrida van en UN mensaje. El recordatorio por hora mientras siga abierta ya lo da el correo de Spatie Health (`config/health.php:62`), que no se toca.
4. **Silencio de despliegue.** Como no hay marca, se crea `alertas-tecnicas:silenciar {minutos}` (llave de caché con vencimiento, máximo 30 min) y `docker/docker-entrypoint.prod.sh` lo llama al arrancar (10 min por omisión). En silencio el avisador no abre, no cierra y no acumula racha.
5. **Canales.** Un contrato (`CanalDeAlerta`) y tres clases: bitácora (siempre), correo (el mismo destinatario y la misma clase `Notifiable` de Spatie Health; se envía en el acto y **no en cola**: la cola caída es una de las alertas) y mensajería, que queda **apagada y sin implementación**: encendida sólo deja una línea en el log y no sale a la red.
6. **Sin migración.** La memoria del avisador vive en la caché (si se pierde, una alerta abierta se vuelve a avisar una vez). El registro durable es la bitácora (`activity_log`, canal `alertas-tecnicas`). Así el despliegue no necesita `APLICAR_MIGRACIONES`.
7. **Nombres.** Ya existe «alertas» en la operación (`app/Filament/Widgets/AlertasDeLaSala.php`): todo lo nuevo se llama «alertas técnicas» (`config/alertas-tecnicas.php`, `App\Support\AlertasTecnicas`, `alertas-tecnicas:*`, `ALERTAS_TECNICAS_*`).

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- Los tests se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>` (MariaDB y Redis efímeros). Nunca `php artisan test` directo. El worktree necesita su `vendor/` (el mismo `composer.lock` de `<<BASE>>`).
- Cada verificación se registra con `bash "$S/verificar.sh" alertas-etapa-1 <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. **No se ensayaron**: este plan se escribió sin levantar contenedores ni correr suites (sólo `php -l` de cada bloque). Si un test falla por un detalle del test que contradice el código real de `<<BASE>>` (una firma, un nombre de ruta), se escribe `bloqueo.md` con el error literal; no se edita el test para que pase ni se le quita una afirmación.
- No se lee ni se modifica `.env`. `.env.example` SÍ se edita (es la plantilla versionada, sin valores). No se toca nada bajo `vendor/`, ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset` ni `stash`. Nunca `->skip()` ni `->todo()`.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- Si algo del plan resulta imposible, se escribe `.superpowers/minimax/alertas-etapa-1/bloqueo.md` con el error literal y se detiene esa tarea.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: son cuatro revisiones con el molde que ya trae Spatie Health, un contador en caché y un avisador con una interfaz de un método útil y dos implementaciones reales (bitácora y correo); la tercera clase es un interruptor apagado sin algoritmo. No hay tres variantes vivas ni un acoplamiento probado: nombrarlo Strategy u Observer sería adelantarse al canal de mensajería que el dueño todavía no decide.

## Tarea 1: contar los 429 y 5xx de la API de terreno y revisarlos por ventana

**Archivos:**

- Nuevo: `tests/Feature/AlertasTecnicas/ContadorDeRespuestasTest.php`
- Nuevo: `config/alertas-tecnicas.php`
- Nuevo: `app/Support/AlertasTecnicas/ContadorDeRespuestas.php`
- Nuevo: `app/Http/Middleware/ContarRespuestasDeTerreno.php`
- Nuevo: `app/Support/Salud/RespuestasDeTerrenoCheck.php`
- Modificar: `bootstrap/app.php` (una llamada `$middleware->api(prepend: ...)`)
- Modificar: `app/Providers/AppServiceProvider.php` (una entrada en `comprobacionesDeSalud()`)
- Modificar: `.env.example` (un bloque comentado con los nombres de las variables)

**Contrato:**

- `ContadorDeRespuestas::registrar(?string $ruta, int $codigo): void` — cuenta sólo 429 y 5xx, sólo rutas `api.patrullero.*` y `api.terreno.*`. Nunca lanza.
- `ContadorDeRespuestas::enVentana(): array{rechazos: array<string, int>, errores: array<string, int>}` — suma de los últimos `ventana_minutos` minutos por nombre de ruta; sólo rutas con conteo mayor que cero.
- `ContadorDeRespuestas::clave(string $clase, string $ruta, CarbonInterface $momento): string` — pública (el test comprueba su vencimiento).
- El middleware va PRIMERO en el grupo `api` para ver la respuesta final (el 429 de `throttle` y el 500 de una excepción llegan como respuesta al middleware de afuera).
- `RespuestasDeTerrenoCheck` (nombre de la revisión: `RespuestasDeTerreno`): `ok`, `warning` o `failed` según `config('alertas-tecnicas.respuestas')`.

**Paso 1 — el test, completo (crear `tests/Feature/AlertasTecnicas/ContadorDeRespuestasTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Enums\TipoVehiculo;
use App\Http\Middleware\ContarRespuestasDeTerreno;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\AlertasTecnicas\ContadorDeRespuestas;
use App\Support\Roles;
use App\Support\Salud\RespuestasDeTerrenoCheck;
use Carbon\CarbonImmutable;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Route;
use Laravel\Sanctum\Sanctum;
use Spatie\Health\Enums\Status;
use Spatie\Health\Facades\Health;

uses(RefreshDatabase::class);

/*
 * Producción, 17-nov-2026: 360 respuestas 429 de la API de terreno en minutos
 * y nadie se enteró hasta que lo dijo el usuario. El dato existía (el log de
 * Caddy) pero nada dentro del sistema lo contaba.
 *
 * El contrato de acá: cada 429 y cada 5xx de una ruta de terreno CON NOMBRE
 * suma uno en un contador por minuto que vence solo; la revisión de salud lee
 * la ventana y decide. No se guarda nada de la persona ni de la petición.
 */
beforeEach(function () {
    Cache::flush();
    $this->travelTo(CarbonImmutable::parse('2026-11-17 10:00:30'));
});

function registrarRespuestasDeTerreno(string $ruta, int $codigo, int $veces): void
{
    $contador = app(ContadorDeRespuestas::class);

    foreach (range(1, $veces) as $i) {
        $contador->registrar($ruta, $codigo);
    }
}

it('cuenta el 429 real de una ruta de terreno, con el nombre de la ruta y nada más', function () {
    $this->seed(RolesSeeder::class);

    $operador = User::factory()->create();
    $operador->assignRole(Roles::OPERADOR);

    $patrullero = User::factory()->create();
    $patrullero->assignRole(Roles::PATRULLERO);

    Turno::abrir(
        [[$patrullero, RolOcupante::Conductor]],
        Vehiculo::factory()->create(['tipo' => TipoVehiculo::Auto]),
        $operador,
    );

    Sanctum::actingAs($patrullero, ['terreno']);

    foreach (range(1, 120) as $i) {
        $this->getJson('/api/patrullero/turno')->assertOk();
    }

    expect(app(ContadorDeRespuestas::class)->enVentana())->toBe(['rechazos' => [], 'errores' => []]);

    $this->getJson('/api/patrullero/turno')->assertStatus(429);

    expect(app(ContadorDeRespuestas::class)->enVentana())
        ->toBe(['rechazos' => ['api.patrullero.turno' => 1], 'errores' => []]);
});

it('cuenta un 5xx de la API de terreno', function () {
    Route::middleware('api')
        ->get('/api/patrullero/prueba-de-error', fn () => abort(500))
        ->name('api.patrullero.prueba-de-error');
    Route::getRoutes()->refreshNameLookups();

    $this->getJson('/api/patrullero/prueba-de-error')->assertStatus(500);

    expect(app(ContadorDeRespuestas::class)->enVentana()['errores'])
        ->toBe(['api.patrullero.prueba-de-error' => 1]);
});

it('no cuenta lo que no es 429 ni 5xx, ni las rutas que no son de terreno', function () {
    $contador = app(ContadorDeRespuestas::class);

    foreach ([200, 204, 401, 403, 404, 422, 426] as $codigo) {
        $contador->registrar('api.patrullero.ubicacion', $codigo);
    }

    $contador->registrar('ingresar.post', 429);
    $contador->registrar('denuncia.registrar', 500);
    $contador->registrar(null, 429);

    expect($contador->enVentana())->toBe(['rechazos' => [], 'errores' => []])
        ->and(Cache::has(ContadorDeRespuestas::clave(ContadorDeRespuestas::RECHAZOS, 'api.patrullero.ubicacion', CarbonImmutable::now())))->toBeFalse();
});

it('no recibe nada de la persona: sólo el nombre de la ruta y el código', function () {
    $parametros = array_map(
        fn (ReflectionParameter $parametro): string => $parametro->getName(),
        (new ReflectionMethod(ContadorDeRespuestas::class, 'registrar'))->getParameters(),
    );

    expect($parametros)->toBe(['ruta', 'codigo']);

    $clave = ContadorDeRespuestas::clave(ContadorDeRespuestas::RECHAZOS, 'api.patrullero.ubicacion', CarbonImmutable::now());

    expect($clave)->toMatch('/^alertas-tecnicas:respuestas:rechazos:api\.patrullero\.ubicacion:\d{12}$/');
});

it('con 130 respuestas 429 en la ventana la revisión pasa a falla y dice ruta y conteo', function () {
    registrarRespuestasDeTerreno('api.patrullero.ubicacion', 429, 130);

    $resultado = RespuestasDeTerrenoCheck::new()->run();

    expect($resultado->status)->toBe(Status::failed())
        ->and($resultado->getNotificationMessage())->toContain('130')
        ->and($resultado->getNotificationMessage())->toContain('429')
        ->and($resultado->getNotificationMessage())->toContain('api.patrullero.ubicacion');
});

it('entre el aviso y la falla queda en aviso, y bajo el aviso queda bien', function () {
    registrarRespuestasDeTerreno('api.patrullero.ubicacion', 429, 19);

    expect(RespuestasDeTerrenoCheck::new()->run()->status)->toBe(Status::ok());

    registrarRespuestasDeTerreno('api.patrullero.ubicacion', 429, 1);

    expect(RespuestasDeTerrenoCheck::new()->run()->status)->toBe(Status::warning());

    registrarRespuestasDeTerreno('api.patrullero.ubicacion.lote', 429, 79);

    expect(RespuestasDeTerrenoCheck::new()->run()->status)->toBe(Status::warning());

    registrarRespuestasDeTerreno('api.patrullero.ubicacion.lote', 429, 1);

    expect(RespuestasDeTerrenoCheck::new()->run()->status)->toBe(Status::failed());
});

it('un solo 429 al cerrar turno o al pedir pánico ya es falla', function (string $ruta) {
    registrarRespuestasDeTerreno($ruta, 429, 1);

    $resultado = RespuestasDeTerrenoCheck::new()->run();

    expect($resultado->status)->toBe(Status::failed())
        ->and($resultado->getNotificationMessage())->toContain($ruta);
})->with(['api.patrullero.turno.cerrar', 'api.patrullero.panico']);

it('los 5xx avisan desde dos y fallan desde cinco', function () {
    registrarRespuestasDeTerreno('api.patrullero.turno', 500, 1);

    expect(RespuestasDeTerrenoCheck::new()->run()->status)->toBe(Status::ok());

    registrarRespuestasDeTerreno('api.patrullero.turno', 503, 1);

    expect(RespuestasDeTerrenoCheck::new()->run()->status)->toBe(Status::warning());

    registrarRespuestasDeTerreno('api.patrullero.turno', 500, 3);

    $resultado = RespuestasDeTerrenoCheck::new()->run();

    expect($resultado->status)->toBe(Status::failed())
        ->and($resultado->getNotificationMessage())->toContain('5xx');
});

it('los umbrales se leen de la configuración', function () {
    config()->set('alertas-tecnicas.respuestas.falla_429', 10);

    registrarRespuestasDeTerreno('api.patrullero.ubicacion', 429, 10);

    expect(RespuestasDeTerrenoCheck::new()->run()->status)->toBe(Status::failed());
});

it('pasada la ventana la revisión vuelve a estar bien', function () {
    registrarRespuestasDeTerreno('api.patrullero.ubicacion', 429, 130);

    expect(RespuestasDeTerrenoCheck::new()->run()->status)->toBe(Status::failed());

    $this->travel(6)->minutes();

    $resultado = RespuestasDeTerrenoCheck::new()->run();

    expect($resultado->status)->toBe(Status::ok())
        ->and(app(ContadorDeRespuestas::class)->enVentana())->toBe(['rechazos' => [], 'errores' => []]);
});

it('el contador no crece sin tope: una llave por ruta y minuto, y vence sola', function () {
    $clave = ContadorDeRespuestas::clave(ContadorDeRespuestas::RECHAZOS, 'api.patrullero.ubicacion', CarbonImmutable::now());

    registrarRespuestasDeTerreno('api.patrullero.ubicacion', 429, 1000);

    expect((int) Cache::get($clave))->toBe(1000);

    $this->travel((int) config('alertas-tecnicas.respuestas.ventana_minutos') + 3)->minutes();

    expect(Cache::has($clave))->toBeFalse();
});

it('si la caché falla al contar, la petición no se entera', function () {
    Cache::shouldReceive('add')->andThrow(new RuntimeException('caché caída'));

    app(ContadorDeRespuestas::class)->registrar('api.patrullero.ubicacion', 429);

    expect(true)->toBeTrue();
});

it('Octane: dos peticiones seguidas no comparten estado en memoria', function () {
    $peticion = Request::create('/api/patrullero/ubicacion', 'POST');
    $peticion->setRouteResolver(fn () => Route::getRoutes()->getByName('api.patrullero.ubicacion'));

    foreach (range(1, 2) as $i) {
        app(ContarRespuestasDeTerreno::class)->handle($peticion, fn () => new JsonResponse([], 429));
    }

    expect(app(ContadorDeRespuestas::class)->enVentana()['rechazos'])->toBe(['api.patrullero.ubicacion' => 2]);

    foreach ([ContadorDeRespuestas::class, ContarRespuestasDeTerreno::class, RespuestasDeTerrenoCheck::class] as $clase) {
        $estaticasPropias = array_filter(
            (new ReflectionClass($clase))->getProperties(),
            fn (ReflectionProperty $propiedad): bool => $propiedad->isStatic() && $propiedad->getDeclaringClass()->getName() === $clase,
        );

        expect($estaticasPropias)->toBe([], "{$clase} guarda estado estático entre peticiones");
    }
});

it('el middleware es el primero del grupo api y la revisión queda registrada', function () {
    $grupo = app('router')->getMiddlewareGroups()['api'];

    expect($grupo[0])->toBe(ContarRespuestasDeTerreno::class);

    expect(Health::registeredChecks()->map(fn ($revision) => $revision::class))
        ->toContain(RespuestasDeTerrenoCheck::class);
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" alertas-etapa-1 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/ContadorDeRespuestasTest.php'
```

Esperado: falla (las clases no existen).

**Paso 3 — `config/alertas-tecnicas.php` (crear, completo; lo usan todas las tareas):**

```php
<?php

declare(strict_types=1);

use App\Support\AlertasTecnicas\CanalDeBitacora;
use App\Support\AlertasTecnicas\CanalDeCorreo;
use App\Support\AlertasTecnicas\CanalDeMensajeria;
use App\Support\VariableDeEntorno;

/*
 * Alertas técnicas (etapa 1): que el sistema avise antes que el usuario.
 *
 * Los umbrales salen del incidente del 17-nov-2026 (ver docs/ALERTAS-TECNICAS.md)
 * y son un punto de partida: se revisan a las dos semanas con los datos reales.
 * `VariableDeEntorno::entero()` y no `(int) env()`: una variable declarada y
 * vacía no debe dejar un umbral en cero.
 */
return [

    /*
     * Respuestas 429 y 5xx de la API de terreno, por ventana.
     */
    'respuestas' => [
        'ventana_minutos' => 5,
        'aviso_429' => VariableDeEntorno::entero(env('ALERTAS_TECNICAS_429_AVISO'), 20),
        'falla_429' => VariableDeEntorno::entero(env('ALERTAS_TECNICAS_429_FALLA'), 100),
        // Un solo rechazo acá ya es falla: es «Cerrar turno» o el pánico.
        'rutas_criticas' => ['api.patrullero.turno.cerrar', 'api.patrullero.panico'],
        'falla_429_critica' => 1,
        'aviso_5xx' => 2,
        'falla_5xx' => VariableDeEntorno::entero(env('ALERTAS_TECNICAS_5XX_FALLA'), 5),
    ],

    /*
     * Móvil con turno abierto, disponible o en camino, que no reporta posición.
     */
    'moviles' => [
        'minutos_sin_reportar' => VariableDeEntorno::entero(env('ALERTAS_TECNICAS_MOVIL_CALLADO_MIN'), 10),
        // Desde cuántos a la vez deja de ser «una patrulla sin cobertura».
        'falla_desde' => 2,
    ],

    'reverb' => [
        'timeout_segundos' => 2,
    ],

    'cola' => [
        'latido_minutos' => 5,
        'fallidos_ventana_minutos' => 15,
        'fallidos_aviso' => 1,
        'fallidos_falla' => 10,
    ],

    'avisador' => [
        // Corridas seguidas (una por minuto) antes de abrir o cerrar.
        'confirmaciones' => VariableDeEntorno::entero(env('ALERTAS_TECNICAS_CONFIRMACIONES'), 2),
        'silencio_despliegue_minutos' => VariableDeEntorno::entero(env('ALERTAS_TECNICAS_SILENCIO_DESPLIEGUE_MIN'), 10),
        // Un resultado más viejo que esto no se procesa: es de otra corrida.
        'resultados_viejos_minutos' => 3,
    ],

    /*
     * Las salidas del avisador, en orden. Cada clase implementa
     * App\Support\AlertasTecnicas\CanalDeAlerta y decide sola si está activa.
     */
    'canales' => [
        CanalDeBitacora::class,
        CanalDeCorreo::class,
        CanalDeMensajeria::class,
    ],

    /*
     * Canal de mensajería: APAGADO y sin implementación. El dueño todavía no
     * decide el canal (ver docs/ALERTAS-TECNICAS.md). Encenderlo hoy no envía
     * nada: deja una línea en el log.
     */
    'mensajeria' => [
        'activa' => VariableDeEntorno::interruptor(env('ALERTAS_TECNICAS_MENSAJERIA_ACTIVA'), false),
        'destino' => (string) env('ALERTAS_TECNICAS_MENSAJERIA_DESTINO', ''),
    ],

    /*
     * Lo que lee la sala cuando una de estas revisiones está en alerta. Las que
     * no están en este mapa no se muestran en la franja (sólo en la bitácora,
     * el correo y «Salud del sistema»).
     */
    'frases_para_la_sala' => [
        'RespuestasDeTerreno' => 'La central está rechazando o fallando datos que mandan las patrullas.',
        'MovilesCallados' => 'Hay patrullas en turno que no están reportando su posición.',
        'ReverbVivo' => 'El tiempo real no responde: el mapa y los avisos no se actualizan solos. Recarga la página para ver lo último.',
    ],
];
```

**Paso 4 — `app/Support/AlertasTecnicas/ContadorDeRespuestas.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Support\AlertasTecnicas;

use Carbon\CarbonImmutable;
use Carbon\CarbonInterface;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Route;
use Throwable;

/**
 * Cuántas respuestas 429 y 5xx dio la API de terreno en los últimos minutos.
 *
 * Una llave de caché por (clase, nombre de ruta, minuto), con vencimiento: el
 * total de llaves está acotado por rutas x 2 x minutos de vida y ninguna queda
 * para siempre. Cada llave sólo se escribe durante su propio minuto y vive
 * varios más, así que el `add` + `increment` no puede caer sobre una llave que
 * venció entremedio.
 *
 * Sin datos personales: entra el NOMBRE de la ruta y el código. Nunca el
 * usuario, la IP, el token, la URL ni el cuerpo.
 *
 * Sin estado: bajo Octane esta clase se resuelve en cada petición.
 */
final class ContadorDeRespuestas
{
    public const RECHAZOS = 'rechazos';

    public const ERRORES = 'errores';

    /** Sólo se cuentan las rutas con nombre de la API de terreno. */
    private const PREFIJOS = ['api.patrullero.', 'api.terreno.'];

    public function registrar(?string $ruta, int $codigo): void
    {
        $clase = self::claseDe($codigo);

        if ($clase === null || $ruta === null || ! self::esDeTerreno($ruta)) {
            return;
        }

        // Contar no puede romper la respuesta: si la caché no está, el 429 sale
        // igual y la revisión de Redis es la que avisa.
        try {
            $clave = self::clave($clase, $ruta, CarbonImmutable::now());

            Cache::add($clave, 0, self::segundosDeVida());
            Cache::increment($clave);
        } catch (Throwable) {
            // Sin conteo. Nada más que hacer acá.
        }
    }

    /**
     * @return array{rechazos: array<string, int>, errores: array<string, int>}
     */
    public function enVentana(): array
    {
        $conteos = [self::RECHAZOS => [], self::ERRORES => []];
        $ahora = CarbonImmutable::now();
        $claves = [];

        foreach (self::rutasDeTerreno() as $ruta) {
            foreach ([self::RECHAZOS, self::ERRORES] as $clase) {
                for ($atras = 0; $atras < self::ventanaEnMinutos(); $atras++) {
                    $claves[self::clave($clase, $ruta, $ahora->subMinutes($atras))] = [$clase, $ruta];
                }
            }
        }

        if ($claves === []) {
            return $conteos;
        }

        try {
            $valores = Cache::many(array_keys($claves));
        } catch (Throwable) {
            return $conteos;
        }

        foreach ($valores as $clave => $valor) {
            $destino = $claves[$clave] ?? null;

            if ($destino === null || ! is_numeric($valor) || (int) $valor <= 0) {
                continue;
            }

            [$clase, $ruta] = $destino;
            $conteos[$clase][$ruta] = ($conteos[$clase][$ruta] ?? 0) + (int) $valor;
        }

        return $conteos;
    }

    public static function clave(string $clase, string $ruta, CarbonInterface $momento): string
    {
        // En UTC: el minuto no se repite ni se salta con el cambio de hora.
        $minuto = CarbonImmutable::instance($momento)->utc()->format('YmdHi');

        return "alertas-tecnicas:respuestas:{$clase}:{$ruta}:{$minuto}";
    }

    public static function ventanaEnMinutos(): int
    {
        return max(1, (int) config('alertas-tecnicas.respuestas.ventana_minutos'));
    }

    private static function segundosDeVida(): int
    {
        return (self::ventanaEnMinutos() + 2) * 60;
    }

    private static function claseDe(int $codigo): ?string
    {
        return match (true) {
            $codigo === 429 => self::RECHAZOS,
            $codigo >= 500 && $codigo <= 599 => self::ERRORES,
            default => null,
        };
    }

    private static function esDeTerreno(string $ruta): bool
    {
        foreach (self::PREFIJOS as $prefijo) {
            if (str_starts_with($ruta, $prefijo)) {
                return true;
            }
        }

        return false;
    }

    /**
     * @return list<string>
     */
    private static function rutasDeTerreno(): array
    {
        $nombres = array_map('strval', array_keys(Route::getRoutes()->getRoutesByName()));

        return array_values(array_filter($nombres, fn (string $nombre): bool => self::esDeTerreno($nombre)));
    }
}
```

**Paso 5 — `app/Http/Middleware/ContarRespuestasDeTerreno.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Http\Middleware;

use App\Support\AlertasTecnicas\ContadorDeRespuestas;
use Closure;
use Illuminate\Http\Request;
use Illuminate\Routing\Route;
use Symfony\Component\HttpFoundation\Response;

/**
 * Cuenta los 429 y 5xx de la API de terreno (ver ContadorDeRespuestas).
 *
 * Va PRIMERO en el grupo `api`: así ve la respuesta ya armada, también el 429
 * que lanza `throttle` y el 500 de una excepción, que al middleware de afuera
 * le llegan como respuesta. La petición que sale bien no paga nada: ni una
 * operación de caché.
 */
final class ContarRespuestasDeTerreno
{
    public function __construct(private readonly ContadorDeRespuestas $contador) {}

    public function handle(Request $request, Closure $next): Response
    {
        /** @var Response $respuesta */
        $respuesta = $next($request);

        $codigo = $respuesta->getStatusCode();

        if ($codigo === 429 || $codigo >= 500) {
            $ruta = $request->route();

            $this->contador->registrar($ruta instanceof Route ? $ruta->getName() : null, $codigo);
        }

        return $respuesta;
    }
}
```

**Paso 6 — `app/Support/Salud/RespuestasDeTerrenoCheck.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Salud;

use App\Support\AlertasTecnicas\ContadorDeRespuestas;
use Spatie\Health\Checks\Check;
use Spatie\Health\Checks\Result;

/**
 * ¿La API de terreno está rechazando (429) o fallando (5xx) más de la cuenta?
 *
 * El 17-nov-2026 hubo 360 respuestas 429 en minutos y el sistema no lo supo.
 * El mensaje lleva sólo nombres de ruta y conteos.
 *
 * Sin estado: bajo Octane la instancia vive en el singleton de `Health`.
 */
class RespuestasDeTerrenoCheck extends Check
{
    public function run(): Result
    {
        $conteos = app(ContadorDeRespuestas::class)->enVentana();
        $ventana = ContadorDeRespuestas::ventanaEnMinutos();

        $rechazos = array_sum($conteos[ContadorDeRespuestas::RECHAZOS]);
        $errores = array_sum($conteos[ContadorDeRespuestas::ERRORES]);

        /** @var list<string> $criticas */
        $criticas = (array) config('alertas-tecnicas.respuestas.rutas_criticas', []);
        $enCriticas = array_intersect_key($conteos[ContadorDeRespuestas::RECHAZOS], array_flip($criticas));

        $resultado = Result::make()->meta([
            'ventana_minutos' => $ventana,
            'rechazos_429' => $rechazos,
            'errores_5xx' => $errores,
        ]);

        if ($rechazos === 0 && $errores === 0) {
            return $resultado->shortSummary('sin rechazos ni errores')->ok();
        }

        $partes = [];

        if ($rechazos > 0) {
            $partes[] = "{$rechazos} respuestas 429 en {$ventana} min (".self::detalle($conteos[ContadorDeRespuestas::RECHAZOS]).')';
        }

        if ($errores > 0) {
            $partes[] = "{$errores} respuestas 5xx en {$ventana} min (".self::detalle($conteos[ContadorDeRespuestas::ERRORES]).')';
        }

        $mensaje = 'API de terreno: '.implode('; ', $partes).'.';

        if ($enCriticas !== []) {
            $mensaje .= ' Rechazos en rutas críticas: '.self::detalle($enCriticas).'.';
        }

        $resultado->shortSummary("{$rechazos} rechazos, {$errores} errores");

        $falla = $rechazos >= (int) config('alertas-tecnicas.respuestas.falla_429')
            || array_sum($enCriticas) >= (int) config('alertas-tecnicas.respuestas.falla_429_critica')
            || $errores >= (int) config('alertas-tecnicas.respuestas.falla_5xx');

        if ($falla) {
            return $resultado->failed($mensaje);
        }

        $aviso = $rechazos >= (int) config('alertas-tecnicas.respuestas.aviso_429')
            || $errores >= (int) config('alertas-tecnicas.respuestas.aviso_5xx');

        return $aviso ? $resultado->warning($mensaje) : $resultado->ok();
    }

    /**
     * Las tres rutas con más respuestas, «nombre: conteo».
     *
     * @param  array<string, int>  $porRuta
     */
    private static function detalle(array $porRuta): string
    {
        arsort($porRuta);

        $partes = [];

        foreach (array_slice($porRuta, 0, 3, true) as $ruta => $veces) {
            $partes[] = "{$ruta}: {$veces}";
        }

        return implode(', ', $partes);
    }
}
```

**Paso 7 — `bootstrap/app.php`:** inmediatamente después del bloque `$middleware->prependToPriorityList(before: AuthenticatesRequests::class, prepend: ExigirVersionMinimaDeTerreno::class);`, agregar (con el `use App\Http\Middleware\ContarRespuestasDeTerreno;` arriba, en orden alfabético):

```php
        /*
         * El contador de 429 y 5xx de la API de terreno (alertas técnicas).
         * PRIMERO del grupo: tiene que ver la respuesta final, también la que
         * arman `throttle` y el manejador de excepciones.
         */
        $middleware->api(prepend: [
            ContarRespuestasDeTerreno::class,
        ]);
```

**Paso 8 — `app/Providers/AppServiceProvider.php`:** dentro de `Health::clearChecks()->checks([ ... ])`, después de `VisionCheck::new(),` (con su `use App\Support\Salud\RespuestasDeTerrenoCheck;`):

```php
            // Alertas técnicas (etapa 1): lo que el 17-nov nadie contó. Los 429
            // y 5xx de la API de terreno, por ventana.
            RespuestasDeTerrenoCheck::new()->label('API de terreno: rechazos y errores'),
```

**Paso 9 — `.env.example`:** agregar al final del bloque «Salud: spatie/laravel-health» (después de la línea `HEALTH_SLACK_WEBHOOK_URL=` y antes del comentario de los latidos). Todas COMENTADAS: declaradas y vacías pisarían el valor por omisión.

```bash
# --- Alertas tecnicas (config/alertas-tecnicas.php, docs/ALERTAS-TECNICAS.md) ---
# Umbrales en una ventana de 5 minutos. Los valores son los de fabrica.
# ALERTAS_TECNICAS_429_AVISO=20
# ALERTAS_TECNICAS_429_FALLA=100
# ALERTAS_TECNICAS_5XX_FALLA=5
# Minutos sin posicion de un movil en turno (disponible o en camino).
# ALERTAS_TECNICAS_MOVIL_CALLADO_MIN=10
# Corridas seguidas (una por minuto) antes de abrir o cerrar una alerta.
# ALERTAS_TECNICAS_CONFIRMACIONES=2
# Minutos de silencio al arrancar el contenedor (despliegue). Maximo 30.
# ALERTAS_TECNICAS_SILENCIO_DESPLIEGUE_MIN=10
# Canal de mensajeria: APAGADO y sin implementacion. No encender.
# ALERTAS_TECNICAS_MENSAJERIA_ACTIVA=false
# ALERTAS_TECNICAS_MENSAJERIA_DESTINO=
```

**Paso 10 — verde y vecinos:**

```bash
bash "$S/verificar.sh" alertas-etapa-1 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/ContadorDeRespuestasTest.php'
bash "$S/verificar.sh" alertas-etapa-1 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CuposDeTerrenoSeparadosTest.php tests/Feature/VersionMinimaDeTerrenoTest.php tests/Feature/RastroPorLotesTest.php tests/Feature/SaludComprobadaTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" alertas-etapa-1 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/AlertasTecnicas app/Http/Middleware/ContarRespuestasDeTerreno.php app/Support/Salud/RespuestasDeTerrenoCheck.php config/alertas-tecnicas.php'
```

Esperado: `exit=0` en los tres. El archivo `config/alertas-tecnicas.php` nombra tres clases de canal que nacen en la Tarea 4: son sólo cadenas `::class` (PHP no las carga), pero PHPStan sí las reclama; si lo hace en esta tarea, se quita `config/alertas-tecnicas.php` de ESTE comando (el `final` lo analiza completo) y no se toca la configuración.

**Paso 11 — commit:**

```bash
git add -- tests/Feature/AlertasTecnicas/ContadorDeRespuestasTest.php config/alertas-tecnicas.php app/Support/AlertasTecnicas/ContadorDeRespuestas.php app/Http/Middleware/ContarRespuestasDeTerreno.php app/Support/Salud/RespuestasDeTerrenoCheck.php
git commit --only -- tests/Feature/AlertasTecnicas/ContadorDeRespuestasTest.php config/alertas-tecnicas.php app/Support/AlertasTecnicas/ContadorDeRespuestas.php app/Http/Middleware/ContarRespuestasDeTerreno.php app/Support/Salud/RespuestasDeTerrenoCheck.php bootstrap/app.php app/Providers/AppServiceProvider.php .env.example -m "feat(alertas): cuenta los 429 y 5xx de la API de terreno y los revisa por ventana"
```

**Aceptación:**

- Un 429 real de `/api/patrullero/turno` y un 500 de una ruta de terreno suman uno en su ruta; lo demás no suma.
- 130 respuestas 429 en la ventana → `failed`, con ruta y conteo en el mensaje; a los 6 minutos → `ok`.
- Las llaves vencen solas; el contador no lanza si la caché falla; ninguna clase nueva guarda estado estático.

## Tarea 2: móvil en turno que no reporta posición

**Archivos:**

- Nuevo: `tests/Feature/AlertasTecnicas/MovilesCalladosCheckTest.php`
- Nuevo: `app/Support/Salud/MovilesCalladosCheck.php`
- Modificar: `app/Providers/AppServiceProvider.php` (una entrada en `comprobacionesDeSalud()`)

**Contrato:**

- Cuenta los tramos de vehículo abiertos (`hasta` nulo) cuyo turno está `abierto` y con `estado_despacho` `disponible` o `en_camino`, con vehículo activo, cuyo silencio llega a `alertas-tecnicas.moviles.minutos_sin_reportar`.
- El silencio se mide con `EstadoDeSenal::segundosDesde()` desde **lo más reciente** entre `vehiculos.ultima_actualizacion` y `turno_vehiculos.desde`: esa es la gracia (un turno recién abierto con un móvil que no se usaba desde ayer no alerta hasta cumplir el plazo).
- `fuera_servicio` y `en_sitio` no alertan (fuera de servicio es una decisión de la patrulla; en sitio el equipo bajó del vehículo y la central ya sabe dónde está, mismo criterio que `AvisarSenalPerdida.php:57`).
- 0 callados → `ok`; 1 → `warning`; `falla_desde` o más → `failed`. El mensaje lleva códigos de móvil y conteos: nunca coordenadas, nombres ni correos.

**Paso 1 — el test, completo (crear `tests/Feature/AlertasTecnicas/MovilesCalladosCheckTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoDespacho;
use App\Enums\EstadoTurno;
use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use App\Support\Salud\MovilesCalladosCheck;
use Carbon\CarbonImmutable;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Health\Enums\Status;
use Spatie\Health\Facades\Health;

uses(RefreshDatabase::class);

/*
 * 17-nov-2026: un móvil en turno estuvo 38 minutos sin reportar posición. La
 * sala recibe su aviso a los 20 (`avisos:sin-senal`); quien mantiene el
 * servidor no recibía ninguno. Esta revisión es la vista técnica: cuántos
 * móviles que DEBERÍAN estar reportando no lo hacen, y cuáles (por código).
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    $this->travelTo(CarbonImmutable::parse('2026-11-17 10:00:30'));

    config()->set('alertas-tecnicas.moviles.minutos_sin_reportar', 10);
    config()->set('alertas-tecnicas.moviles.falla_desde', 2);
});

/**
 * Un turno abierto por el camino real, con un móvil cuya última posición fue
 * hace `$minutosCallado` minutos y un tramo abierto hace `$tramoHaceMinutos`.
 */
function patrullaCallada(int $minutosCallado, string $codigo, int $tramoHaceMinutos = 120): Turno
{
    $operador = User::factory()->create();
    $operador->assignRole(Roles::OPERADOR);

    $patrullero = User::factory()->create(['name' => 'Nombre Reservado '.$codigo]);
    $patrullero->assignRole(Roles::PATRULLERO);

    $vehiculo = Vehiculo::factory()->create([
        'codigo' => $codigo,
        'ultima_lat' => -34.0664123,
        'ultima_lng' => -70.7297456,
        'ultima_actualizacion' => now()->subMinutes($minutosCallado),
    ]);

    $turno = Turno::abrir([[$patrullero, RolOcupante::Conductor]], $vehiculo, $operador);
    $turno->tramoVigente()?->update(['desde' => now()->subMinutes($tramoHaceMinutos)]);

    return $turno;
}

it('con todos los móviles reportando, está bien', function () {
    patrullaCallada(1, 'M-01');
    patrullaCallada(9, 'M-02');

    $resultado = MovilesCalladosCheck::new()->run();

    expect($resultado->status)->toBe(Status::ok());
});

it('un móvil en turno sin posición hace N+1 minutos pasa a alerta, con su código', function () {
    patrullaCallada(1, 'M-01');
    patrullaCallada(11, 'M-07');

    $resultado = MovilesCalladosCheck::new()->run();

    expect($resultado->status)->toBe(Status::warning())
        ->and($resultado->getNotificationMessage())->toContain('M-07')
        ->and($resultado->getNotificationMessage())->not->toContain('M-01');
});

it('justo en el plazo ya cuenta, un minuto antes no', function () {
    patrullaCallada(9, 'M-09');

    expect(MovilesCalladosCheck::new()->run()->status)->toBe(Status::ok());

    $this->travel(1)->minutes();

    expect(MovilesCalladosCheck::new()->run()->status)->toBe(Status::warning());
});

it('dos o más móviles callados a la vez es falla: apunta al servidor, no a una patrulla', function () {
    patrullaCallada(12, 'M-03');
    patrullaCallada(25, 'M-04');

    $resultado = MovilesCalladosCheck::new()->run();

    expect($resultado->status)->toBe(Status::failed())
        ->and($resultado->getNotificationMessage())->toContain('M-03')
        ->and($resultado->getNotificationMessage())->toContain('M-04')
        ->and($resultado->getNotificationMessage())->toContain('2');
});

it('un turno fuera de servicio o en sitio no alerta', function (EstadoDespacho $estado) {
    $turno = patrullaCallada(45, 'M-05');
    $turno->update(['estado_despacho' => $estado]);

    expect(MovilesCalladosCheck::new()->run()->status)->toBe(Status::ok());
})->with([
    'fuera de servicio' => EstadoDespacho::FueraServicio,
    'en sitio' => EstadoDespacho::EnSitio,
]);

it('disponible y en camino sí alertan', function (EstadoDespacho $estado) {
    $turno = patrullaCallada(45, 'M-06');
    $turno->update(['estado_despacho' => $estado]);

    expect(MovilesCalladosCheck::new()->run()->status)->toBe(Status::warning());
})->with([
    'disponible' => EstadoDespacho::Disponible,
    'en camino' => EstadoDespacho::EnCamino,
]);

it('un turno cerrado o un móvil dado de baja no alertan', function () {
    $cerrado = patrullaCallada(45, 'M-08');
    $cerrado->update(['estado' => EstadoTurno::Cerrado]);

    $deBaja = patrullaCallada(45, 'M-10');
    $deBaja->tramoVigente()?->vehiculo?->update(['activo' => false]);

    expect(MovilesCalladosCheck::new()->run()->status)->toBe(Status::ok());
});

it('la gracia: un turno recién abierto no alerta aunque el móvil no se usara desde ayer', function () {
    patrullaCallada(60 * 20, 'M-11', tramoHaceMinutos: 3);

    expect(MovilesCalladosCheck::new()->run()->status)->toBe(Status::ok());

    $this->travel(8)->minutes();

    expect(MovilesCalladosCheck::new()->run()->status)->toBe(Status::warning());
});

it('el mensaje y los metadatos no llevan coordenadas, nombres ni correos', function () {
    $turno = patrullaCallada(30, 'M-12');
    patrullaCallada(30, 'M-13');

    $resultado = MovilesCalladosCheck::new()->run();
    $todo = $resultado->getNotificationMessage().' '.$resultado->getShortSummary().' '.json_encode($resultado->meta);

    expect($todo)->toContain('M-12')
        ->not->toContain('34.0664')
        ->not->toContain('70.7297')
        ->not->toContain('Nombre Reservado')
        ->not->toContain('@');

    foreach (User::query()->pluck('email') as $correo) {
        expect($todo)->not->toContain((string) $correo);
    }

    expect($turno->tramoVigente()?->vehiculo?->ultima_lat)->not->toBeNull();
});

it('queda registrada y no guarda estado estático', function () {
    expect(Health::registeredChecks()->map(fn ($revision) => $revision::class))
        ->toContain(MovilesCalladosCheck::class);

    $estaticasPropias = array_filter(
        (new ReflectionClass(MovilesCalladosCheck::class))->getProperties(),
        fn (ReflectionProperty $propiedad): bool => $propiedad->isStatic()
            && $propiedad->getDeclaringClass()->getName() === MovilesCalladosCheck::class,
    );

    expect($estaticasPropias)->toBe([]);
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" alertas-etapa-1 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/MovilesCalladosCheckTest.php'
```

**Paso 3 — `app/Support/Salud/MovilesCalladosCheck.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Salud;

use App\Enums\EstadoDeSenal;
use App\Enums\EstadoDespacho;
use App\Enums\EstadoTurno;
use App\Models\TurnoVehiculo;
use Spatie\Health\Checks\Check;
use Spatie\Health\Checks\Result;

/**
 * ¿Hay móviles en turno, disponibles o en camino, que no reportan posición?
 *
 * No reemplaza a `avisos:sin-senal` (que avisa a la sala a los 20 minutos, por
 * patrulla): esta es la vista técnica. Un móvil callado suele ser una zona sin
 * cobertura; varios a la vez apuntan al servidor o a la red.
 *
 * El silencio se mide desde lo más reciente entre la última posición y la
 * apertura del tramo: un turno recién abierto tiene su plazo completo.
 *
 * El mensaje lleva códigos de móvil y conteos. Nunca coordenadas ni personas.
 *
 * Sin estado: bajo Octane la instancia vive en el singleton de `Health`.
 */
class MovilesCalladosCheck extends Check
{
    private const MAXIMO_DE_CODIGOS = 10;

    public function run(): Result
    {
        $minutos = max(1, (int) config('alertas-tecnicas.moviles.minutos_sin_reportar'));
        $fallaDesde = max(2, (int) config('alertas-tecnicas.moviles.falla_desde'));

        // El criterio de «turno abierto» va escrito acá, igual que en
        // AvisarSenalPerdida: Larastan no resuelve el scope dentro del whereHas.
        $tramos = TurnoVehiculo::query()
            ->whereNull('hasta')
            ->whereHas('turno', fn ($consulta) => $consulta
                ->where('estado', EstadoTurno::Abierto->value)
                ->whereIn('estado_despacho', [EstadoDespacho::Disponible->value, EstadoDespacho::EnCamino->value]))
            ->with('vehiculo')
            ->get();

        $callados = [];

        foreach ($tramos as $tramo) {
            $vehiculo = $tramo->vehiculo;

            if ($vehiculo === null || ! $vehiculo->activo) {
                continue;
            }

            $ultima = $vehiculo->ultima_actualizacion;
            $desde = $ultima !== null && $ultima->greaterThan($tramo->desde) ? $ultima : $tramo->desde;

            $segundos = EstadoDeSenal::segundosDesde($desde);

            if ($segundos !== null && $segundos >= $minutos * 60) {
                $callados[] = (string) $vehiculo->codigo;
            }
        }

        sort($callados);
        $cuantos = count($callados);

        $resultado = Result::make()->meta([
            'en_turno' => $tramos->count(),
            'callados' => $cuantos,
            'minutos' => $minutos,
        ]);

        if ($cuantos === 0) {
            return $resultado->shortSummary('todos reportan')->ok();
        }

        $codigos = implode(', ', array_slice($callados, 0, self::MAXIMO_DE_CODIGOS));

        if ($cuantos > self::MAXIMO_DE_CODIGOS) {
            $codigos .= ' y '.($cuantos - self::MAXIMO_DE_CODIGOS).' más';
        }

        $resultado->shortSummary("{$cuantos} sin reportar");

        if ($cuantos >= $fallaDesde) {
            return $resultado->failed("{$cuantos} móviles en turno sin reportar posición hace {$minutos} min o más, a la vez: {$codigos}. Varios a la vez apuntan al servidor o a la red, no a una patrulla.");
        }

        return $resultado->warning("1 móvil en turno sin reportar posición hace {$minutos} min o más: {$codigos}.");
    }
}
```

**Paso 4 — `app/Providers/AppServiceProvider.php`:** debajo de la entrada de la Tarea 1 (con su `use App\Support\Salud\MovilesCalladosCheck;`):

```php
            // Móviles en turno (disponibles o en camino) que no reportan
            // posición: uno es aviso, varios a la vez es falla.
            MovilesCalladosCheck::new()->label('Móviles en turno sin reportar'),
```

**Paso 5 — verde y vecinos:**

```bash
bash "$S/verificar.sh" alertas-etapa-1 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/MovilesCalladosCheckTest.php'
bash "$S/verificar.sh" alertas-etapa-1 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AvisoDeSenalPerdidaTest.php tests/Feature/EstadoDeSenalTest.php tests/Feature/SaludComprobadaTest.php'
bash "$S/verificar.sh" alertas-etapa-1 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Salud/MovilesCalladosCheck.php'
```

**Paso 6 — commit:**

```bash
git add -- tests/Feature/AlertasTecnicas/MovilesCalladosCheckTest.php app/Support/Salud/MovilesCalladosCheck.php
git commit --only -- tests/Feature/AlertasTecnicas/MovilesCalladosCheckTest.php app/Support/Salud/MovilesCalladosCheck.php app/Providers/AppServiceProvider.php -m "feat(alertas): revisa los móviles en turno que no reportan posición"
```

**Aceptación:** N+1 minutos → alerta con el código; fuera de servicio y en sitio → no; dos a la vez → falla; la gracia se respeta; ni coordenadas ni nombres ni correos en el mensaje o los metadatos.

## Tarea 3: Reverb vivo de verdad y cola que entrega

**Archivos:**

- Nuevo: `tests/Feature/AlertasTecnicas/ReverbYColaCheckTest.php`
- Nuevo: `app/Support/Salud/ReverbVivoCheck.php`
- Nuevo: `app/Support/Salud/ColaDeAvisosCheck.php`
- Modificar: `app/Providers/AppServiceProvider.php` (dos entradas en `comprobacionesDeSalud()`)

**Contrato:**

- `ReverbVivoCheck`: con `broadcasting.default` distinto de `reverb` dice «no aplica» con `ok()` y no sale a la red. Si no, `GET {scheme}://{host}:{port}/up` con los valores de `broadcasting.connections.reverb.options`, 2 s de tope, sin reintentos; cualquier respuesta no exitosa o excepción es `failed`. El mensaje no lleva el host ni la clave. («Dos fallos seguidos» lo da el avisador de la Tarea 4.)
- `ColaDeAvisosCheck`: sin latido de la cola en `cola.latido_minutos` → `failed`; si no, `failed_jobs` de los últimos `cola.fallidos_ventana_minutos`: desde `fallidos_falla` → `failed`, desde `fallidos_aviso` → `warning`. No se lee el `payload` ni la excepción: sólo se cuenta.

**Paso 1 — el test, completo (crear `tests/Feature/AlertasTecnicas/ReverbYColaCheckTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Support\Salud\ColaDeAvisosCheck;
use App\Support\Salud\Latido;
use App\Support\Salud\ReverbVivoCheck;
use Carbon\CarbonImmutable;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\Request as PeticionSaliente;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Str;
use Spatie\Health\Enums\Status;
use Spatie\Health\Facades\Health;

uses(RefreshDatabase::class);

/*
 * Dos revisiones que hasta ahora sólo existían como texto en una pantalla que
 * hay que abrir: que Reverb CONTESTE (la de «Salud del sistema» sólo mira que
 * esté configurado) y que la cola esté entregando sin dejar trabajos en el
 * camino.
 */
beforeEach(function () {
    Cache::flush();
    $this->travelTo(CarbonImmutable::parse('2026-11-17 10:00:30'));

    config()->set('broadcasting.default', 'reverb');
    config()->set('broadcasting.connections.reverb.options.scheme', 'http');
    config()->set('broadcasting.connections.reverb.options.host', 'reverb');
    config()->set('broadcasting.connections.reverb.options.port', 8080);
    config()->set('broadcasting.connections.reverb.key', 'clave-reservada-de-prueba');
});

function trabajoFallidoHace(int $minutos): void
{
    DB::table('failed_jobs')->insert([
        'uuid' => (string) Str::uuid(),
        'connection' => 'redis',
        'queue' => 'default',
        'payload' => '{"reservado":"no se lee"}',
        'exception' => 'RuntimeException: reservado',
        'failed_at' => now()->subMinutes($minutos),
    ]);
}

it('Reverb que contesta en /up está bien, y se le pregunta por la red interna', function () {
    Http::fake(['reverb:8080/up' => Http::response(['health' => 'OK'])]);

    $resultado = ReverbVivoCheck::new()->run();

    expect($resultado->status)->toBe(Status::ok())
        ->and($resultado->getShortSummary())->toBe('contesta');

    Http::assertSent(fn (PeticionSaliente $peticion): bool => $peticion->url() === 'http://reverb:8080/up' && $peticion->method() === 'GET');
});

it('Reverb que no contesta es falla, y el mensaje no cuenta el host ni la clave', function () {
    Http::fake(fn () => throw new ConnectionException('sin ruta al host reverb'));

    $resultado = ReverbVivoCheck::new()->run();

    expect($resultado->status)->toBe(Status::failed())
        ->and($resultado->getNotificationMessage())->toContain('tiempo real')
        ->and($resultado->getNotificationMessage())->not->toContain('reverb:8080')
        ->and($resultado->getNotificationMessage())->not->toContain('clave-reservada-de-prueba');
});

it('Reverb que responde con error es falla', function () {
    Http::fake(['reverb:8080/up' => Http::response('', 502)]);

    expect(ReverbVivoCheck::new()->run()->status)->toBe(Status::failed());
});

it('con el tiempo real apagado no aplica y no sale a la red', function () {
    config()->set('broadcasting.default', 'null');
    Http::fake();

    $resultado = ReverbVivoCheck::new()->run();

    // `ok`, no `skipped`: spatie/laravel-health trata `skipped` como falla.
    expect($resultado->status)->toBe(Status::ok())
        ->and($resultado->getShortSummary())->toBe('no aplica: tiempo real apagado');

    Http::assertNothingSent();
});

it('sin host configurado es falla y no sale a la red', function () {
    config()->set('broadcasting.connections.reverb.options.host', '');
    Http::fake();

    expect(ReverbVivoCheck::new()->run()->status)->toBe(Status::failed());

    Http::assertNothingSent();
});

it('la cola con latido y sin trabajos fallidos está bien', function () {
    Latido::marcar(Latido::COLA);

    expect(ColaDeAvisosCheck::new()->run()->status)->toBe(Status::ok());
});

it('la cola sin latido es falla', function () {
    $resultado = ColaDeAvisosCheck::new()->run();

    expect($resultado->status)->toBe(Status::failed())
        ->and($resultado->getNotificationMessage())->toContain('cola');
});

it('un latido viejo también es falla', function () {
    Latido::marcar(Latido::COLA);

    $this->travel(6)->minutes();

    expect(ColaDeAvisosCheck::new()->run()->status)->toBe(Status::failed());
});

it('un trabajo fallido reciente es aviso, diez es falla, y los viejos no cuentan', function () {
    Latido::marcar(Latido::COLA);

    trabajoFallidoHace(40);

    expect(ColaDeAvisosCheck::new()->run()->status)->toBe(Status::ok());

    trabajoFallidoHace(2);

    $aviso = ColaDeAvisosCheck::new()->run();

    expect($aviso->status)->toBe(Status::warning())
        ->and($aviso->getNotificationMessage())->toContain('1')
        ->and($aviso->getNotificationMessage())->not->toContain('reservado');

    foreach (range(1, 9) as $i) {
        trabajoFallidoHace(1);
    }

    expect(ColaDeAvisosCheck::new()->run()->status)->toBe(Status::failed());
});

it('las dos quedan registradas y no guardan estado estático', function () {
    $registradas = Health::registeredChecks()->map(fn ($revision) => $revision::class);

    expect($registradas)->toContain(ReverbVivoCheck::class)->toContain(ColaDeAvisosCheck::class);

    foreach ([ReverbVivoCheck::class, ColaDeAvisosCheck::class] as $clase) {
        $estaticasPropias = array_filter(
            (new ReflectionClass($clase))->getProperties(),
            fn (ReflectionProperty $propiedad): bool => $propiedad->isStatic() && $propiedad->getDeclaringClass()->getName() === $clase,
        );

        expect($estaticasPropias)->toBe([]);
    }
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" alertas-etapa-1 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/ReverbYColaCheckTest.php'
```

**Paso 3 — `app/Support/Salud/ReverbVivoCheck.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Salud;

use Illuminate\Support\Facades\Http;
use Spatie\Health\Checks\Check;
use Spatie\Health\Checks\Result;
use Throwable;

/**
 * ¿Reverb contesta de verdad?
 *
 * «Salud del sistema» sólo mira que esté configurado. Acá se le pregunta a su
 * `GET /up` (Reverb 1.11), que responde desde el event loop: si no contesta,
 * el mapa y los avisos dejaron de actualizarse solos aunque el contenedor siga
 * arriba. Se pregunta por la red interna, con los mismos valores con que la
 * aplicación publica los eventos.
 *
 * Una petición por minuto, 2 segundos de tope, sin reintentos. El mensaje no
 * lleva el host ni ninguna credencial.
 *
 * Sin estado: bajo Octane la instancia vive en el singleton de `Health`.
 */
class ReverbVivoCheck extends Check
{
    private const MENSAJE_DE_FALLA = 'El tiempo real (Reverb) no contesta: el mapa y los avisos no se actualizan solos hasta recargar la página.';

    public function run(): Result
    {
        if (config('broadcasting.default') !== 'reverb') {
            // `ok`, no `skipped`: spatie/laravel-health trata `skipped` como falla.
            return Result::make()->shortSummary('no aplica: tiempo real apagado')->ok();
        }

        $esquema = (string) config('broadcasting.connections.reverb.options.scheme');
        $host = (string) config('broadcasting.connections.reverb.options.host');
        $puerto = (int) config('broadcasting.connections.reverb.options.port');

        $resultado = Result::make();

        if ($host === '' || $puerto <= 0 || ! in_array($esquema, ['http', 'https'], true)) {
            return $resultado->shortSummary('sin configurar')->failed(self::MENSAJE_DE_FALLA.' Falta la configuración del servidor de tiempo real.');
        }

        try {
            $respuesta = Http::timeout(max(1, (int) config('alertas-tecnicas.reverb.timeout_segundos')))
                ->retry(0)
                ->get("{$esquema}://{$host}:{$puerto}/up");
        } catch (Throwable) {
            return $resultado->shortSummary('caído')->failed(self::MENSAJE_DE_FALLA);
        }

        if ($respuesta->failed()) {
            return $resultado->shortSummary('caído')->failed(self::MENSAJE_DE_FALLA);
        }

        return $resultado->shortSummary('contesta')->ok();
    }
}
```

El destino sale sólo de la configuración del servidor (no hay entrada de usuario): no abre un vector de SSRF.

**Paso 4 — `app/Support/Salud/ColaDeAvisosCheck.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Salud;

use Illuminate\Support\Facades\DB;
use Spatie\Health\Checks\Check;
use Spatie\Health\Checks\Result;
use Throwable;

/**
 * ¿La cola está entregando, y sin dejar trabajos en el camino?
 *
 * `HorizonCheck` dice si Horizon corre. Esto mira dos cosas que hasta ahora
 * sólo se veían abriendo «Salud del sistema»: el latido que el worker deja al
 * iterar (`Latido`) y los `failed_jobs` recientes. Sólo se CUENTAN: el
 * `payload` y la excepción no se leen.
 *
 * Sin estado: bajo Octane la instancia vive en el singleton de `Health`.
 */
class ColaDeAvisosCheck extends Check
{
    public function run(): Result
    {
        $minutosDeLatido = max(1, (int) config('alertas-tecnicas.cola.latido_minutos'));
        $ventana = max(1, (int) config('alertas-tecnicas.cola.fallidos_ventana_minutos'));

        $resultado = Result::make();

        if (! Latido::estaVivo(Latido::COLA, $minutosDeLatido)) {
            return $resultado
                ->shortSummary('sin latido')
                ->failed("La cola no da señales hace más de {$minutosDeLatido} min: los avisos no están saliendo.");
        }

        try {
            $fallidos = DB::table('failed_jobs')->where('failed_at', '>=', now()->subMinutes($ventana))->count();
        } catch (Throwable) {
            return $resultado->shortSummary('sin dato')->warning('No se pudo revisar la lista de trabajos fallidos de la cola.');
        }

        $resultado->meta(['fallidos' => $fallidos, 'ventana_minutos' => $ventana]);

        if ($fallidos >= (int) config('alertas-tecnicas.cola.fallidos_falla')) {
            return $resultado->shortSummary("{$fallidos} fallidos")->failed("{$fallidos} trabajos de la cola fallaron en los últimos {$ventana} min.");
        }

        if ($fallidos >= (int) config('alertas-tecnicas.cola.fallidos_aviso')) {
            return $resultado->shortSummary("{$fallidos} fallidos")->warning("{$fallidos} trabajos de la cola fallaron en los últimos {$ventana} min.");
        }

        return $resultado->shortSummary('entregando')->ok();
    }
}
```

**Paso 5 — `app/Providers/AppServiceProvider.php`:** debajo de la entrada de la Tarea 2 (con sus dos `use`):

```php
            // Reverb preguntado de verdad (GET /up), no sólo configurado.
            ReverbVivoCheck::new()->label('Tiempo real (Reverb) contesta'),

            // La cola entrega: latido del worker y trabajos fallidos recientes.
            ColaDeAvisosCheck::new()->label('Cola de avisos entregando'),
```

**Paso 6 — verde y vecinos:**

```bash
bash "$S/verificar.sh" alertas-etapa-1 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/ReverbYColaCheckTest.php'
bash "$S/verificar.sh" alertas-etapa-1 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/SaludComprobadaTest.php tests/Feature/SaludOperativaTest.php tests/Feature/EndpointDeSaludTest.php tests/Feature/HealthcheckSinTercerosTest.php tests/Feature/OsrmCheckTest.php'
bash "$S/verificar.sh" alertas-etapa-1 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Salud/ReverbVivoCheck.php app/Support/Salud/ColaDeAvisosCheck.php'
```

**Paso 7 — commit:**

```bash
git add -- tests/Feature/AlertasTecnicas/ReverbYColaCheckTest.php app/Support/Salud/ReverbVivoCheck.php app/Support/Salud/ColaDeAvisosCheck.php
git commit --only -- tests/Feature/AlertasTecnicas/ReverbYColaCheckTest.php app/Support/Salud/ReverbVivoCheck.php app/Support/Salud/ColaDeAvisosCheck.php app/Providers/AppServiceProvider.php -m "feat(alertas): revisa que Reverb conteste y que la cola entregue"
```

**Aceptación:** Reverb se consulta en `/up` por la red interna y su caída es `failed`; apagado no sale a la red; la cola sin latido o con trabajos fallidos recientes cambia de estado; ningún mensaje lleva host, clave ni contenido de un trabajo.

## Tarea 4: el avisador — un contrato, dos salidas reales, histéresis, agrupación y silencio

**Archivos:**

- Nuevo: `tests/Feature/AlertasTecnicas/AvisadorTest.php`
- Nuevo: `app/Support/AlertasTecnicas/CanalDeAlerta.php`
- Nuevo: `app/Support/AlertasTecnicas/MensajeDeAlerta.php`
- Nuevo: `app/Support/AlertasTecnicas/Avisador.php`
- Nuevo: `app/Support/AlertasTecnicas/CanalDeBitacora.php`
- Nuevo: `app/Support/AlertasTecnicas/CanalDeCorreo.php`
- Nuevo: `app/Support/AlertasTecnicas/CanalDeMensajeria.php`
- Nuevo: `app/Notifications/AlertaTecnica.php`
- Nuevo: `app/Console/Commands/AvisarAlertasTecnicas.php`
- Nuevo: `app/Console/Commands/SilenciarAlertasTecnicas.php`
- Modificar: `routes/console.php` (una tarea programada)
- Modificar: `docker/docker-entrypoint.prod.sh` (una línea)

**Contrato:**

- `CanalDeAlerta`: `nombre(): string`, `activo(): bool`, `enviar(MensajeDeAlerta $mensaje): void`.
- `MensajeDeAlerta`: `tipo` (`ABIERTA`, `AGRAVADA`, `CERRADA`) y `revisiones` (lista de `revision`, `nivel`, `resumen`). **El constructor sanea cada resumen**: correos, coordenadas, direcciones IP, RUT y cadenas con forma de token se reemplazan, y se corta a 300 caracteres. Ningún canal recibe texto sin sanear.
- `Avisador::procesar(array $estados): list<MensajeDeAlerta>` — `$estados` es una lista de `['nombre' => string, 'estado' => 'ok'|'warning'|'failed'|'crashed'|'skipped', 'resumen' => string]`. `skipped` se ignora. Reglas:
  - por revisión se guarda `abierta` (nivel ya avisado: 0, 1 aviso, 2 falla), `candidato` y `racha`;
  - cuando el mismo nivel se repite `confirmaciones` corridas y difiere de `abierta`: a 0 → `CERRADA`; desde 0 → `ABIERTA`; mayor → `AGRAVADA`; de falla a aviso no se emite nada (sigue abierta);
  - todas las revisiones que cambian en una corrida van en UN mensaje por tipo;
  - en silencio (`Avisador::enSilencio()`) devuelve `[]` y no toca la memoria;
  - un canal que lanza no detiene a los demás (`report()` y sigue).
- `Avisador::abiertas(): array<string, int>` y `Avisador::frasesParaLaSala(): list<string>` (los usa la Tarea 5).
- `alertas-tecnicas:avisar`: lee el último resultado guardado por Spatie Health (`ResultStore::latestResults()`), lo ignora si es más viejo que `resultados_viejos_minutos` o si ya lo procesó (misma marca de tiempo), y llama a `procesar`.
- `alertas-tecnicas:silenciar {minutos?}`: silencio de 1 a 30 minutos (por omisión `silencio_despliegue_minutos`).
- El correo sale por `app(config('health.notifications.notifiable'))->notify(new AlertaTecnica(...))`: mismo destinatario que Spatie Health. `AlertaTecnica` **no** implementa `ShouldQueue`.
- La bitácora usa el canal `alertas-tecnicas` de `activity()`, sin causante.
- `CanalDeMensajeria::activo()` es el interruptor `alertas-tecnicas.mensajeria.activa`; `enviar()` sólo escribe una línea de advertencia en el log. No hay cliente HTTP en esa clase.

**Paso 1 — el test, completo (crear `tests/Feature/AlertasTecnicas/AvisadorTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Console\Commands\AvisarAlertasTecnicas;
use App\Notifications\AlertaTecnica;
use App\Support\AlertasTecnicas\Avisador;
use App\Support\AlertasTecnicas\CanalDeAlerta;
use App\Support\AlertasTecnicas\CanalDeBitacora;
use App\Support\AlertasTecnicas\CanalDeCorreo;
use App\Support\AlertasTecnicas\CanalDeMensajeria;
use App\Support\AlertasTecnicas\ContadorDeRespuestas;
use App\Support\AlertasTecnicas\MensajeDeAlerta;
use App\Support\Salud\RespuestasDeTerrenoCheck;
use Carbon\CarbonImmutable;
use Illuminate\Console\Scheduling\Schedule;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Notification;
use Spatie\Activitylog\Models\Activity;
use Spatie\Health\Checks\Result;
use Spatie\Health\ResultStores\ResultStore;

uses(RefreshDatabase::class);

/*
 * El avisador: UNA vez al entrar en alerta, UNA al agravarse, UNA al salir.
 * Nunca una vez por minuto. Y sólo con estados, nombres de revisión, códigos
 * de móvil y conteos (Ley 21.719): nada de coordenadas, personas ni tokens.
 */
beforeEach(function () {
    Cache::flush();
    Notification::fake();
    $this->travelTo(CarbonImmutable::parse('2026-11-17 10:00:30'));

    config()->set('health.notifications.enabled', true);
    config()->set('health.notifications.mail.to', 'alertas@example.test');
    config()->set('alertas-tecnicas.avisador.confirmaciones', 2);
    config()->set('alertas-tecnicas.mensajeria.activa', false);
});

/**
 * @return array{nombre: string, estado: string, resumen: string}
 */
function estadoDeRevision(string $nombre, string $estado, string $resumen = ''): array
{
    return ['nombre' => $nombre, 'estado' => $estado, 'resumen' => $resumen];
}

/**
 * @return array{nombre: string, estado: string, resumen: string}
 */
function estadoDesdeResultado(string $nombre, Result $resultado): array
{
    return estadoDeRevision($nombre, (string) $resultado->status->value, $resultado->getNotificationMessage());
}

function bitacoraDeAlertas(): int
{
    return Activity::query()->where('log_name', 'alertas-tecnicas')->count();
}

it('con 130 respuestas 429 emite UNA vez al abrir y UNA al normalizarse', function () {
    $contador = app(ContadorDeRespuestas::class);

    foreach (range(1, 130) as $i) {
        $contador->registrar('api.patrullero.ubicacion', 429);
    }

    $avisador = app(Avisador::class);
    $emitidos = [];

    // Tres corridas seguidas con la revisión en falla: avisa en la segunda y calla.
    foreach (range(1, 3) as $i) {
        $emitidos = [...$emitidos, ...$avisador->procesar([
            estadoDesdeResultado('RespuestasDeTerreno', RespuestasDeTerrenoCheck::new()->run()),
        ])];
    }

    expect($emitidos)->toHaveCount(1)
        ->and($emitidos[0]->tipo)->toBe(MensajeDeAlerta::ABIERTA)
        ->and($emitidos[0]->texto())->toContain('RespuestasDeTerreno')
        ->and($emitidos[0]->texto())->toContain('130');

    Notification::assertSentTimes(AlertaTecnica::class, 1);
    expect(bitacoraDeAlertas())->toBe(1)
        ->and(Avisador::abiertas())->toBe(['RespuestasDeTerreno' => 2]);

    // La ventana se vacía: tres corridas bien. Avisa el fin una sola vez.
    $this->travel(6)->minutes();

    $cierres = [];

    foreach (range(1, 3) as $i) {
        $cierres = [...$cierres, ...$avisador->procesar([
            estadoDesdeResultado('RespuestasDeTerreno', RespuestasDeTerrenoCheck::new()->run()),
        ])];
    }

    expect($cierres)->toHaveCount(1)
        ->and($cierres[0]->tipo)->toBe(MensajeDeAlerta::CERRADA);

    Notification::assertSentTimes(AlertaTecnica::class, 2);
    expect(bitacoraDeAlertas())->toBe(2)
        ->and(Avisador::abiertas())->toBe([]);
});

it('una revisión que parpadea no abre nada', function () {
    $avisador = app(Avisador::class);
    $emitidos = [];

    foreach (['failed', 'ok', 'failed', 'ok', 'warning', 'ok'] as $estado) {
        $emitidos = [...$emitidos, ...$avisador->procesar([estadoDeRevision('ReverbVivo', $estado, 'no contesta')])];
    }

    expect($emitidos)->toBe([]);
    Notification::assertNothingSent();
    expect(bitacoraDeAlertas())->toBe(0);
});

it('agrupa en un solo mensaje las revisiones que caen juntas', function () {
    $avisador = app(Avisador::class);
    $corrida = [
        estadoDeRevision('ReverbVivo', 'failed', 'El tiempo real no contesta.'),
        estadoDeRevision('ColaDeAvisos', 'failed', 'La cola no da señales hace más de 5 min.'),
        estadoDeRevision('Database', 'ok'),
    ];

    $avisador->procesar($corrida);
    $emitidos = $avisador->procesar($corrida);

    expect($emitidos)->toHaveCount(1)
        ->and($emitidos[0]->revisiones)->toHaveCount(2)
        ->and($emitidos[0]->texto())->toContain('ReverbVivo')
        ->and($emitidos[0]->texto())->toContain('ColaDeAvisos');

    Notification::assertSentTimes(AlertaTecnica::class, 1);
});

it('de aviso a falla emite AGRAVADA una vez; de falla a aviso no emite nada', function () {
    $avisador = app(Avisador::class);

    $avisador->procesar([estadoDeRevision('MovilesCallados', 'warning', '1 móvil: M-07.')]);
    $abierta = $avisador->procesar([estadoDeRevision('MovilesCallados', 'warning', '1 móvil: M-07.')]);

    $avisador->procesar([estadoDeRevision('MovilesCallados', 'failed', '2 móviles: M-07, M-09.')]);
    $agravada = $avisador->procesar([estadoDeRevision('MovilesCallados', 'failed', '2 móviles: M-07, M-09.')]);
    $repetida = $avisador->procesar([estadoDeRevision('MovilesCallados', 'failed', '2 móviles: M-07, M-09.')]);

    $avisador->procesar([estadoDeRevision('MovilesCallados', 'warning', '1 móvil: M-09.')]);
    $mejora = $avisador->procesar([estadoDeRevision('MovilesCallados', 'warning', '1 móvil: M-09.')]);

    expect($abierta[0]->tipo)->toBe(MensajeDeAlerta::ABIERTA)
        ->and($agravada[0]->tipo)->toBe(MensajeDeAlerta::AGRAVADA)
        ->and($agravada[0]->texto())->toContain('M-09')
        ->and($repetida)->toBe([])
        ->and($mejora)->toBe([])
        ->and(Avisador::abiertas())->toBe(['MovilesCallados' => 1]);
});

it('skipped no abre ni cierra', function () {
    $avisador = app(Avisador::class);

    foreach (range(1, 3) as $i) {
        expect($avisador->procesar([estadoDeRevision('Vision', 'skipped')]))->toBe([]);
    }
});

it('durante el silencio de despliegue no avisa, y al terminar exige confirmar de nuevo', function () {
    $this->artisan('alertas-tecnicas:silenciar', ['minutos' => 10])->assertSuccessful();

    $avisador = app(Avisador::class);

    foreach (range(1, 4) as $i) {
        expect($avisador->procesar([estadoDeRevision('ReverbVivo', 'failed', 'no contesta')]))->toBe([]);
    }

    $this->travel(11)->minutes();

    expect(Avisador::enSilencio())->toBeFalse()
        ->and($avisador->procesar([estadoDeRevision('ReverbVivo', 'failed', 'no contesta')]))->toBe([])
        ->and($avisador->procesar([estadoDeRevision('ReverbVivo', 'failed', 'no contesta')]))->toHaveCount(1);
});

it('el silencio nunca pasa de 30 minutos y por omisión dura lo configurado', function () {
    $this->artisan('alertas-tecnicas:silenciar', ['minutos' => 500])->assertSuccessful();

    $this->travel(29)->minutes();
    expect(Avisador::enSilencio())->toBeTrue();

    $this->travel(2)->minutes();
    expect(Avisador::enSilencio())->toBeFalse();

    config()->set('alertas-tecnicas.avisador.silencio_despliegue_minutos', 10);
    $this->artisan('alertas-tecnicas:silenciar')->assertSuccessful();

    $this->travel(9)->minutes();
    expect(Avisador::enSilencio())->toBeTrue();

    $this->travel(2)->minutes();
    expect(Avisador::enSilencio())->toBeFalse();
});

it('el mensaje no contiene coordenadas, correos, IP, RUT ni tokens aunque el resumen los traiga', function () {
    $sucio = 'Falló para juan.perez@municipalidadgraneros.cl en -34.0664123,-70.7297456 desde 190.45.12.7, '
        .'RUT 12.345.678-5, token 4f9c2a7d1b3e5f60718293a4b5c6d7e8f9012345.';

    $avisador = app(Avisador::class);
    $avisador->procesar([estadoDeRevision('RespuestasDeTerreno', 'failed', $sucio)]);
    $emitidos = $avisador->procesar([estadoDeRevision('RespuestasDeTerreno', 'failed', $sucio)]);

    $texto = $emitidos[0]->texto().' '.json_encode($emitidos[0]->revisiones);

    expect($texto)
        ->not->toContain('@')
        ->not->toContain('juan.perez')
        ->not->toContain('34.0664')
        ->not->toContain('70.7297')
        ->not->toContain('190.45.12.7')
        ->not->toContain('12.345.678-5')
        ->not->toContain('4f9c2a7d1b3e5f60718293a4b5c6d7e8f9012345')
        ->toContain('RespuestasDeTerreno');

    $registro = Activity::query()->where('log_name', 'alertas-tecnicas')->latest('id')->firstOrFail();
    $guardado = $registro->description.' '.json_encode($registro->properties);

    expect($guardado)->not->toContain('@')->not->toContain('34.0664')->not->toContain('190.45.12.7');

    Notification::assertSentTimes(AlertaTecnica::class, 1);
});

it('el resumen se corta: un mensaje no arrastra un volcado', function () {
    $mensaje = new MensajeDeAlerta(MensajeDeAlerta::ABIERTA, [
        ['revision' => 'Database', 'nivel' => 'falla', 'resumen' => str_repeat('x y ', 400)],
    ]);

    expect(mb_strlen($mensaje->revisiones[0]['resumen']))->toBeLessThanOrEqual(300);
});

it('sin destinatario el correo no sale, pero la bitácora sí registra', function () {
    config()->set('health.notifications.mail.to', '');

    expect(app(CanalDeCorreo::class)->activo())->toBeFalse();

    $avisador = app(Avisador::class);
    $avisador->procesar([estadoDeRevision('ReverbVivo', 'failed', 'no contesta')]);
    $avisador->procesar([estadoDeRevision('ReverbVivo', 'failed', 'no contesta')]);

    Notification::assertNothingSent();
    expect(bitacoraDeAlertas())->toBe(1);
});

it('con los avisos de salud apagados el correo tampoco sale', function () {
    config()->set('health.notifications.enabled', false);

    expect(app(CanalDeCorreo::class)->activo())->toBeFalse();
});

it('el canal de mensajería está apagado, y encendido tampoco sale a la red', function () {
    Http::fake();

    expect(app(CanalDeMensajeria::class)->activo())->toBeFalse();

    config()->set('alertas-tecnicas.mensajeria.activa', true);
    config()->set('alertas-tecnicas.mensajeria.destino', 'grupo-de-prueba');

    expect(app(CanalDeMensajeria::class)->activo())->toBeTrue();

    $avisador = app(Avisador::class);
    $avisador->procesar([estadoDeRevision('ReverbVivo', 'failed', 'no contesta')]);
    $emitidos = $avisador->procesar([estadoDeRevision('ReverbVivo', 'failed', 'no contesta')]);

    expect($emitidos)->toHaveCount(1);

    Http::assertNothingSent();
});

it('un canal que revienta no deja mudos a los demás', function () {
    config()->set('alertas-tecnicas.canales', [CanalQueRevientaDePrueba::class, CanalDeBitacora::class, CanalDeCorreo::class]);

    $avisador = app(Avisador::class);
    $avisador->procesar([estadoDeRevision('ReverbVivo', 'failed', 'no contesta')]);
    $emitidos = $avisador->procesar([estadoDeRevision('ReverbVivo', 'failed', 'no contesta')]);

    expect($emitidos)->toHaveCount(1)
        ->and(bitacoraDeAlertas())->toBe(1);

    Notification::assertSentTimes(AlertaTecnica::class, 1);
});

it('los tres canales cumplen el contrato y la lista de fábrica es bitácora, correo, mensajería', function () {
    expect(config('alertas-tecnicas.canales'))->toBe([CanalDeBitacora::class, CanalDeCorreo::class, CanalDeMensajeria::class]);

    foreach ((array) config('alertas-tecnicas.canales') as $clase) {
        expect(app($clase))->toBeInstanceOf(CanalDeAlerta::class);
    }

    expect(app(CanalDeBitacora::class)->activo())->toBeTrue()
        ->and(app(CanalDeCorreo::class)->activo())->toBeTrue();
});

it('el correo de alerta no va en cola: la cola caída es una de las alertas', function () {
    $alerta = new AlertaTecnica(new MensajeDeAlerta(MensajeDeAlerta::ABIERTA, [
        ['revision' => 'ColaDeAvisos', 'nivel' => 'falla', 'resumen' => 'La cola no da señales.'],
    ]));

    expect($alerta)->not->toBeInstanceOf(ShouldQueue::class)
        ->and($alerta->via(new stdClass))->toBe(['mail']);

    $correo = $alerta->toMail(new stdClass);

    expect($correo->subject)->toContain('ABIERTA')
        ->and(implode(' ', $correo->introLines))->toContain('ColaDeAvisos');
});

it('el comando lee el último resultado de salud y no cuenta dos veces la misma corrida', function () {
    $contador = app(ContadorDeRespuestas::class);

    foreach (range(1, 130) as $i) {
        $contador->registrar('api.patrullero.ubicacion', 429);
    }

    $guardar = function (): void {
        $revision = RespuestasDeTerrenoCheck::new();
        $resultado = $revision->run()->check($revision)->endedAt(now());

        app(ResultStore::class)->save(collect([$resultado]));
    };

    $guardar();

    // La misma corrida procesada tres veces cuenta una: no abre.
    $this->artisan('alertas-tecnicas:avisar')->assertSuccessful();
    $this->artisan('alertas-tecnicas:avisar')->assertSuccessful();
    $this->artisan('alertas-tecnicas:avisar')->assertSuccessful();

    Notification::assertNothingSent();

    $this->travel(1)->minutes();
    $guardar();

    $this->artisan('alertas-tecnicas:avisar')->assertSuccessful();

    Notification::assertSentTimes(AlertaTecnica::class, 1);
    expect(Avisador::abiertas())->toBe(['RespuestasDeTerreno' => 2]);
});

it('el comando ignora un resultado viejo y no falla si todavía no hay ninguno', function () {
    $this->artisan('alertas-tecnicas:avisar')->assertSuccessful();

    $revision = RespuestasDeTerrenoCheck::new();
    app(ResultStore::class)->save(collect([$revision->run()->check($revision)->endedAt(now())]));

    $this->travel(10)->minutes();

    $this->artisan('alertas-tecnicas:avisar')->assertSuccessful();

    expect(Cache::get(Avisador::CLAVE_DE_MEMORIA))->toBeNull();
});

it('el avisador está programado cada minuto, con nombre y gracia', function () {
    $evento = collect(app(Schedule::class)->events())
        ->first(fn ($evento): bool => str_contains((string) $evento->command, 'alertas-tecnicas:avisar'));

    expect($evento)->not->toBeNull()
        ->and($evento->expression)->toBe('* * * * *');

    expect((string) file_get_contents(base_path('routes/console.php')))
        ->toContain("->monitorName('avisador-de-alertas-tecnicas')");
});

it('el arranque del contenedor pide el silencio de despliegue sin poder abortarlo', function () {
    $arranque = (string) file_get_contents(base_path('docker/docker-entrypoint.prod.sh'));

    expect($arranque)->toContain('como_app php artisan alertas-tecnicas:silenciar || true');
});

it('Octane: nada del avisador guarda estado estático', function () {
    foreach ([Avisador::class, CanalDeBitacora::class, CanalDeCorreo::class, CanalDeMensajeria::class, MensajeDeAlerta::class, AvisarAlertasTecnicas::class] as $clase) {
        $estaticasPropias = array_filter(
            (new ReflectionClass($clase))->getProperties(),
            fn (ReflectionProperty $propiedad): bool => $propiedad->isStatic() && $propiedad->getDeclaringClass()->getName() === $clase,
        );

        expect($estaticasPropias)->toBe([], "{$clase} guarda estado estático");
    }
});

final class CanalQueRevientaDePrueba implements CanalDeAlerta
{
    public function nombre(): string
    {
        return 'revienta';
    }

    public function activo(): bool
    {
        return true;
    }

    public function enviar(MensajeDeAlerta $mensaje): void
    {
        throw new RuntimeException('canal caído a propósito');
    }
}
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" alertas-etapa-1 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/AvisadorTest.php'
```

**Paso 3 — `app/Support/AlertasTecnicas/CanalDeAlerta.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Support\AlertasTecnicas;

/**
 * Una salida del avisador.
 *
 * El mensaje ya llega saneado (ver MensajeDeAlerta): un canal no agrega datos
 * de personas, ubicaciones ni credenciales por su cuenta.
 */
interface CanalDeAlerta
{
    public function nombre(): string;

    /** Si hoy puede entregar. Un canal inactivo no se llama. */
    public function activo(): bool;

    public function enviar(MensajeDeAlerta $mensaje): void;
}
```

**Paso 4 — `app/Support/AlertasTecnicas/MensajeDeAlerta.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Support\AlertasTecnicas;

/**
 * Lo único que sale del sistema por una alerta técnica: el tipo y, por cada
 * revisión, su nombre, su nivel y un resumen.
 *
 * El constructor SANEA cada resumen. Los mensajes de las revisiones propias ya
 * llevan sólo estados, nombres, códigos de móvil y conteos; esto es el cinturón
 * para lo que escriba una revisión de terceros o una futura (Ley 21.719).
 */
final readonly class MensajeDeAlerta
{
    public const ABIERTA = 'ABIERTA';

    public const AGRAVADA = 'AGRAVADA';

    public const CERRADA = 'CERRADA';

    private const LARGO_MAXIMO = 300;

    public string $tipo;

    /** @var list<array{revision: string, nivel: string, resumen: string}> */
    public array $revisiones;

    /**
     * @param  list<array{revision: string, nivel: string, resumen: string}>  $revisiones
     */
    public function __construct(string $tipo, array $revisiones)
    {
        $this->tipo = $tipo;
        $this->revisiones = array_map(
            fn (array $revision): array => [
                'revision' => $revision['revision'],
                'nivel' => $revision['nivel'],
                'resumen' => self::sanear($revision['resumen']),
            ],
            $revisiones,
        );
    }

    /**
     * Una línea por revisión: «Nombre (nivel): resumen».
     *
     * @return list<string>
     */
    public function lineas(): array
    {
        return array_map(
            fn (array $revision): string => rtrim("{$revision['revision']} ({$revision['nivel']}): {$revision['resumen']}", ' :'),
            $this->revisiones,
        );
    }

    public function texto(): string
    {
        return "seguridad: {$this->tipo} — ".implode(' | ', $this->lineas());
    }

    public static function sanear(string $texto): string
    {
        $limpio = (string) preg_replace(
            [
                '/[A-Z0-9._%+\-]+@[A-Z0-9.\-]+\.[A-Z]{2,}/iu',
                '/\b\d{1,2}\.?\d{3}\.?\d{3}-[\dkK]\b/u',
                '/\b\d{1,3}(?:\.\d{1,3}){3}\b/u',
                '/-?\d{1,3}[.,]\d{4,}/u',
                '/[A-Za-z0-9_\-]{32,}/u',
            ],
            ['[correo]', '[rut]', '[ip]', '[coordenada]', '[token]'],
            $texto,
        );

        return mb_substr(trim($limpio), 0, self::LARGO_MAXIMO);
    }
}
```

**Paso 5 — `app/Support/AlertasTecnicas/Avisador.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Support\AlertasTecnicas;

use Illuminate\Support\Facades\Cache;
use Throwable;

/**
 * Convierte los resultados de las revisiones de salud en avisos: uno al abrir,
 * uno al agravarse y uno al cerrar. Nunca uno por minuto.
 *
 * Por revisión recuerda el nivel ya avisado (`abierta`: 0 nada, 1 aviso,
 * 2 falla), el nivel que se está viendo (`candidato`) y cuántas corridas
 * seguidas lleva (`racha`). Sólo cuando el mismo nivel se repite
 * `confirmaciones` corridas cambia lo avisado. Una revisión que parpadea no
 * abre ni cierra nada.
 *
 * La memoria vive en la caché, no en una propiedad: bajo Octane y entre el
 * planificador y la web no hay otra memoria compartida. Si la caché se pierde,
 * una alerta que seguía abierta se avisa de nuevo una vez.
 */
final class Avisador
{
    public const CLAVE_DE_MEMORIA = 'alertas-tecnicas:memoria';

    public const CLAVE_DE_SILENCIO = 'alertas-tecnicas:silencio';

    private const NIVELES = ['ok' => 0, 'warning' => 1, 'failed' => 2, 'crashed' => 2];

    private const NOMBRES_DE_NIVEL = [0 => 'bien', 1 => 'aviso', 2 => 'falla'];

    /**
     * @param  list<array{nombre: string, estado: string, resumen: string}>  $estados
     * @return list<MensajeDeAlerta>
     */
    public function procesar(array $estados): array
    {
        if (self::enSilencio()) {
            return [];
        }

        $confirmaciones = max(1, (int) config('alertas-tecnicas.avisador.confirmaciones'));
        $memoria = self::memoria();

        $grupos = [
            MensajeDeAlerta::ABIERTA => [],
            MensajeDeAlerta::AGRAVADA => [],
            MensajeDeAlerta::CERRADA => [],
        ];

        foreach ($estados as $estado) {
            $nivel = self::NIVELES[$estado['estado']] ?? null;

            // `skipped` y cualquier estado desconocido: ni abre ni cierra.
            if ($nivel === null) {
                continue;
            }

            $nombre = $estado['nombre'];
            $previa = $memoria[$nombre] ?? ['abierta' => 0, 'candidato' => 0, 'racha' => 0];

            $racha = $previa['candidato'] === $nivel ? $previa['racha'] + 1 : 1;
            $abierta = $previa['abierta'];

            if ($racha >= $confirmaciones && $nivel !== $abierta) {
                $tipo = match (true) {
                    $nivel === 0 => MensajeDeAlerta::CERRADA,
                    $abierta === 0 => MensajeDeAlerta::ABIERTA,
                    $nivel > $abierta => MensajeDeAlerta::AGRAVADA,
                    default => null,
                };

                if ($tipo !== null) {
                    $grupos[$tipo][] = [
                        'revision' => $nombre,
                        'nivel' => self::NOMBRES_DE_NIVEL[$nivel],
                        'resumen' => $nivel === 0 ? 'volvió a la normalidad' : $estado['resumen'],
                    ];
                }

                $abierta = $nivel;
            }

            $memoria[$nombre] = [
                'abierta' => $abierta,
                'candidato' => $nivel,
                'racha' => min($racha, $confirmaciones),
            ];
        }

        Cache::forever(self::CLAVE_DE_MEMORIA, $memoria);

        $mensajes = [];

        foreach ($grupos as $tipo => $revisiones) {
            if ($revisiones !== []) {
                $mensajes[] = new MensajeDeAlerta($tipo, $revisiones);
            }
        }

        foreach ($mensajes as $mensaje) {
            $this->emitir($mensaje);
        }

        return $mensajes;
    }

    public static function enSilencio(): bool
    {
        try {
            return Cache::has(self::CLAVE_DE_SILENCIO);
        } catch (Throwable) {
            return false;
        }
    }

    /**
     * Las revisiones con una alerta abierta y su nivel (1 aviso, 2 falla).
     *
     * @return array<string, int>
     */
    public static function abiertas(): array
    {
        $abiertas = [];

        foreach (self::memoria() as $nombre => $estado) {
            if ($estado['abierta'] > 0) {
                $abiertas[$nombre] = $estado['abierta'];
            }
        }

        return $abiertas;
    }

    /**
     * Lo que se le dice a la sala por cada alerta abierta que afecta la
     * operación (sólo las del mapa `frases_para_la_sala`).
     *
     * @return list<string>
     */
    public static function frasesParaLaSala(): array
    {
        /** @var array<string, string> $mapa */
        $mapa = (array) config('alertas-tecnicas.frases_para_la_sala', []);

        return array_values(array_intersect_key($mapa, self::abiertas()));
    }

    /**
     * @return array<string, array{abierta: int, candidato: int, racha: int}>
     */
    private static function memoria(): array
    {
        try {
            $guardada = Cache::get(self::CLAVE_DE_MEMORIA);
        } catch (Throwable) {
            return [];
        }

        if (! is_array($guardada)) {
            return [];
        }

        $memoria = [];

        foreach ($guardada as $nombre => $estado) {
            if (! is_string($nombre) || ! is_array($estado)) {
                continue;
            }

            $memoria[$nombre] = [
                'abierta' => (int) ($estado['abierta'] ?? 0),
                'candidato' => (int) ($estado['candidato'] ?? 0),
                'racha' => (int) ($estado['racha'] ?? 0),
            ];
        }

        return $memoria;
    }

    private function emitir(MensajeDeAlerta $mensaje): void
    {
        foreach ($this->canales() as $canal) {
            // Un canal caído no puede dejar mudos a los demás.
            try {
                if ($canal->activo()) {
                    $canal->enviar($mensaje);
                }
            } catch (Throwable $error) {
                report($error);
            }
        }
    }

    /**
     * @return list<CanalDeAlerta>
     */
    private function canales(): array
    {
        $canales = [];

        foreach ((array) config('alertas-tecnicas.canales', []) as $clase) {
            if (is_string($clase) && is_a($clase, CanalDeAlerta::class, true)) {
                $canales[] = app($clase);
            }
        }

        return $canales;
    }
}
```

**Paso 6 — los tres canales (crear):**

`app/Support/AlertasTecnicas/CanalDeBitacora.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\AlertasTecnicas;

/**
 * Deja la alerta en la bitácora del sistema (`activity_log`, canal
 * `alertas-tecnicas`), visible en el panel. Es el registro durable: siempre
 * está activo y no depende del correo ni de la cola.
 */
final class CanalDeBitacora implements CanalDeAlerta
{
    public const BITACORA = 'alertas-tecnicas';

    public function nombre(): string
    {
        return 'bitacora';
    }

    public function activo(): bool
    {
        return true;
    }

    public function enviar(MensajeDeAlerta $mensaje): void
    {
        activity(self::BITACORA)
            ->event(mb_strtolower($mensaje->tipo))
            ->withProperties(['revisiones' => $mensaje->revisiones])
            ->log($mensaje->texto());
    }
}
```

`app/Support/AlertasTecnicas/CanalDeCorreo.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\AlertasTecnicas;

use App\Notifications\AlertaTecnica;
use LogicException;
use Spatie\Health\Notifications\Notifiable;

/**
 * El correo técnico: el MISMO destinatario que ya usa Spatie Health
 * (`health.notifications.mail.to`, variable HEALTH_TO_ADDRESS) y su misma
 * clase `Notifiable`. No se inventa otra casilla ni otra variable.
 *
 * Inactivo si los avisos de salud están apagados o no hay destinatario: eso lo
 * delatan `DestinatarioDeAlertasCheck` y el preflight (Tarea 5).
 */
final class CanalDeCorreo implements CanalDeAlerta
{
    public function nombre(): string
    {
        return 'correo';
    }

    public function activo(): bool
    {
        return (bool) config('health.notifications.enabled') && self::hayDestinatario();
    }

    public function enviar(MensajeDeAlerta $mensaje): void
    {
        $destinatario = app((string) config('health.notifications.notifiable', Notifiable::class));

        // Sin `notify()` no hay correo: que se sepa (el avisador lo reporta) en
        // vez de quedar mudo.
        if (! $destinatario instanceof Notifiable) {
            throw new LogicException('alertas-tecnicas: el destinatario configurado para los avisos de salud no es el de Spatie Health.');
        }

        $destinatario->notify(new AlertaTecnica($mensaje));
    }

    public static function hayDestinatario(): bool
    {
        $destino = config('health.notifications.mail.to');

        if (is_string($destino)) {
            return trim($destino) !== '';
        }

        return is_array($destino) && array_filter($destino, fn (mixed $uno): bool => is_string($uno) && trim($uno) !== '') !== [];
    }
}
```

`app/Support/AlertasTecnicas/CanalDeMensajeria.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\AlertasTecnicas;

use Illuminate\Support\Facades\Log;

/**
 * El canal de mensajería: APAGADO y SIN IMPLEMENTACIÓN.
 *
 * El dueño todavía no decide el canal (la recomendación del diseño es un bot
 * municipal, no uno personal). Esta clase existe para que el contrato y el
 * interruptor queden en su sitio: encenderla hoy NO envía nada, sólo deja una
 * línea en el log. A propósito no hay acá ningún cliente HTTP.
 */
final class CanalDeMensajeria implements CanalDeAlerta
{
    public function nombre(): string
    {
        return 'mensajeria';
    }

    public function activo(): bool
    {
        return (bool) config('alertas-tecnicas.mensajeria.activa');
    }

    public function enviar(MensajeDeAlerta $mensaje): void
    {
        Log::warning('alertas-tecnicas: el canal de mensajería está encendido pero todavía no tiene implementación; no se envió nada.', [
            'tipo' => $mensaje->tipo,
            'revisiones' => count($mensaje->revisiones),
        ]);
    }
}
```

**Paso 7 — `app/Notifications/AlertaTecnica.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Notifications;

use App\Support\AlertasTecnicas\MensajeDeAlerta;
use Illuminate\Notifications\Messages\MailMessage;
use Illuminate\Notifications\Notification;

/**
 * El correo de una alerta técnica (abierta, agravada o cerrada).
 *
 * NO implementa `ShouldQueue` a propósito: la cola caída es una de las alertas
 * que este correo tiene que poder contar. Sale en el acto, desde el
 * planificador.
 */
final class AlertaTecnica extends Notification
{
    public function __construct(public readonly MensajeDeAlerta $mensaje) {}

    /**
     * @return list<string>
     */
    public function via(object $notifiable): array
    {
        return ['mail'];
    }

    public function toMail(object $notifiable): MailMessage
    {
        $correo = (new MailMessage)
            ->subject('[Seguridad Graneros] Alerta técnica '.$this->mensaje->tipo)
            ->line('Estado: '.$this->mensaje->tipo.'.');

        foreach ($this->mensaje->lineas() as $linea) {
            $correo->line($linea);
        }

        return $correo->line('El detalle está en el panel, en «Salud del sistema». Este correo sólo lleva estados y conteos.');
    }
}
```

**Paso 8 — los dos comandos (crear):**

`app/Console/Commands/AvisarAlertasTecnicas.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Support\AlertasTecnicas\Avisador;
use Carbon\CarbonImmutable;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\Cache;
use Spatie\Health\ResultStores\ResultStore;

/**
 * Lee el último resultado que guardó `health:check` y se lo pasa al avisador.
 *
 * Corre cada minuto, justo después de las comprobaciones de salud. No vuelve a
 * ejecutar ninguna revisión: lee lo guardado. Un resultado viejo (las
 * comprobaciones no corrieron) o ya procesado no se cuenta, para que la racha
 * del avisador signifique «corridas distintas» y no «veces que corrí yo».
 */
final class AvisarAlertasTecnicas extends Command
{
    private const CLAVE_DEL_ULTIMO = 'alertas-tecnicas:ultimo-procesado';

    protected $signature = 'alertas-tecnicas:avisar';

    protected $description = 'Avisa al abrir, agravarse o cerrarse una alerta técnica, a partir del último resultado de salud';

    public function handle(ResultStore $almacen, Avisador $avisador): int
    {
        $ultimos = $almacen->latestResults();

        if ($ultimos === null) {
            $this->info('Todavía no hay resultados de salud.');

            return self::SUCCESS;
        }

        $terminado = CarbonImmutable::instance($ultimos->finishedAt);
        $viejos = max(1, (int) config('alertas-tecnicas.avisador.resultados_viejos_minutos'));

        if ($terminado->lessThan(CarbonImmutable::now()->subMinutes($viejos))) {
            $this->warn('El último resultado de salud es viejo: no se procesa.');

            return self::SUCCESS;
        }

        $marca = $terminado->format('U.u');

        if (Cache::get(self::CLAVE_DEL_ULTIMO) === $marca) {
            $this->info('Ese resultado ya se procesó.');

            return self::SUCCESS;
        }

        $estados = [];

        foreach ($ultimos->storedCheckResults as $resultado) {
            $estados[] = [
                'nombre' => $resultado->name,
                'estado' => $resultado->status,
                'resumen' => (string) $resultado->notificationMessage,
            ];
        }

        $mensajes = $avisador->procesar($estados);

        Cache::put(self::CLAVE_DEL_ULTIMO, $marca, 86400);

        $this->info(count($mensajes) === 0 ? 'Sin cambios que avisar.' : 'Avisos emitidos: '.count($mensajes).'.');

        return self::SUCCESS;
    }
}
```

`app/Console/Commands/SilenciarAlertasTecnicas.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Support\AlertasTecnicas\Avisador;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\Cache;

/**
 * Silencia el avisador unos minutos. Lo llama el arranque del contenedor: un
 * despliegue reinicia Octane, Reverb y la cola, y sin esto cada despliegue
 * abriría y cerraría alertas.
 *
 * Tope de 30 minutos: un silencio no puede usarse para apagar las alertas. Las
 * revisiones siguen corriendo y guardando su resultado; sólo calla el aviso.
 */
final class SilenciarAlertasTecnicas extends Command
{
    private const MAXIMO_EN_MINUTOS = 30;

    protected $signature = 'alertas-tecnicas:silenciar {minutos? : Minutos de silencio, de 1 a 30}';

    protected $description = 'Silencia los avisos de alertas técnicas por unos minutos (despliegue)';

    public function handle(): int
    {
        $pedido = $this->argument('minutos');

        $minutos = is_numeric($pedido)
            ? (int) $pedido
            : (int) config('alertas-tecnicas.avisador.silencio_despliegue_minutos');

        $minutos = max(1, min(self::MAXIMO_EN_MINUTOS, $minutos));

        Cache::put(Avisador::CLAVE_DE_SILENCIO, true, $minutos * 60);

        $this->info("Avisos de alertas técnicas en silencio por {$minutos} min.");

        return self::SUCCESS;
    }
}
```

**Paso 9 — `routes/console.php`:** inmediatamente después del bloque `Schedule::command(RunHealthChecksCommand::class) ... ->graceTimeInMinutes(5);` (y antes de la purga del vigilante y del latido del planificador, que sigue siendo el ÚLTIMO):

```php
/*
 * El avisador de alertas técnicas: lee el resultado que acaba de guardar la
 * tarea de arriba y avisa sólo al abrir, agravarse o cerrarse una alerta.
 *
 * Va DESPUÉS de las comprobaciones de salud a propósito: el planificador corre
 * las tareas del mismo minuto en el orden del archivo.
 */
Schedule::command('alertas-tecnicas:avisar')
    ->everyMinute()
    ->withoutOverlapping()
    ->monitorName('avisador-de-alertas-tecnicas')
    ->graceTimeInMinutes(5);
```

**Paso 10 — `docker/docker-entrypoint.prod.sh`:** inmediatamente después de la línea `como_app php artisan filament:optimize || true`:

```bash
# Silencio de despliegue de las alertas tecnicas: este arranque reinicia Octane
# y, junto con el, Reverb y la cola. `|| true` a proposito: si falla, el
# sistema arranca igual y a lo sumo sale un aviso de mas.
como_app php artisan alertas-tecnicas:silenciar || true
```

**Paso 11 — verde y vecinos:**

```bash
bash "$S/verificar.sh" alertas-etapa-1 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/AvisadorTest.php'
bash "$S/verificar.sh" alertas-etapa-1 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TareasVigiladasTest.php tests/Feature/SaludComprobadaTest.php tests/Feature/ActivitylogV5EsquemaTest.php tests/Unit/EntrypointDeDesarrolloNoTocaProduccionTest.php tests/Feature/DocumentacionAlDiaTest.php'
bash "$S/verificar.sh" alertas-etapa-1 4 'bash -n docker/docker-entrypoint.prod.sh'
bash "$S/verificar.sh" alertas-etapa-1 4 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/AlertasTecnicas app/Notifications/AlertaTecnica.php app/Console/Commands/AvisarAlertasTecnicas.php app/Console/Commands/SilenciarAlertasTecnicas.php config/alertas-tecnicas.php'
```

**Paso 12 — commit:**

```bash
git add -- tests/Feature/AlertasTecnicas/AvisadorTest.php app/Support/AlertasTecnicas/CanalDeAlerta.php app/Support/AlertasTecnicas/MensajeDeAlerta.php app/Support/AlertasTecnicas/Avisador.php app/Support/AlertasTecnicas/CanalDeBitacora.php app/Support/AlertasTecnicas/CanalDeCorreo.php app/Support/AlertasTecnicas/CanalDeMensajeria.php app/Notifications/AlertaTecnica.php app/Console/Commands/AvisarAlertasTecnicas.php app/Console/Commands/SilenciarAlertasTecnicas.php
git commit --only -- tests/Feature/AlertasTecnicas/AvisadorTest.php app/Support/AlertasTecnicas/CanalDeAlerta.php app/Support/AlertasTecnicas/MensajeDeAlerta.php app/Support/AlertasTecnicas/Avisador.php app/Support/AlertasTecnicas/CanalDeBitacora.php app/Support/AlertasTecnicas/CanalDeCorreo.php app/Support/AlertasTecnicas/CanalDeMensajeria.php app/Notifications/AlertaTecnica.php app/Console/Commands/AvisarAlertasTecnicas.php app/Console/Commands/SilenciarAlertasTecnicas.php routes/console.php docker/docker-entrypoint.prod.sh -m "feat(alertas): avisador con histéresis, agrupación y silencio de despliegue"
```

**Aceptación:**

- 130 respuestas 429 → UN aviso de apertura (correo + bitácora); al vaciarse la ventana → UN aviso de cierre.
- Parpadeo: nada. Varias revisiones a la vez: un mensaje. Silencio: nada, máximo 30 minutos.
- El texto que sale (correo, bitácora) no lleva correos, coordenadas, IP, RUT ni tokens.
- El canal de mensajería no sale a la red ni encendido. Un canal roto no calla a los otros.

## Tarea 5: que se vea en el panel, que el destinatario no falte en silencio, y la documentación

**Archivos:**

- Nuevo: `tests/Feature/AlertasTecnicas/AlertasEnElPanelTest.php`
- Nuevo: `app/Support/Salud/DestinatarioDeAlertasCheck.php`
- Nuevo: `resources/views/partials/aviso-alerta-tecnica.blade.php`
- Nuevo: `docs/ALERTAS-TECNICAS.md`
- Modificar: `app/Providers/Filament/AdminPanelProvider.php` (el `renderHook` de `PAGE_START` incluye también el parcial nuevo)
- Modificar: `app/Filament/Pages/SaludDelSistema.php` (una revisión más: «Alertas técnicas»)
- Modificar: `app/Providers/AppServiceProvider.php` (una entrada en `comprobacionesDeSalud()`)
- Modificar: `app/Console/Commands/PreflightDespliegue.php` (una comprobación)
- Modificar: `tests/Feature/Console/PreflightDespliegueTest.php` (una línea en `beforeEach` y tres casos al final)
- Modificar: `CHANGELOG.md` (una entrada en `## [Sin publicar]` → `### Agregado`)

**Contrato:**

- **Franja**: `partials.aviso-alerta-tecnica` se dibuja en el mismo `PAGE_START` que `aviso-cola-caida`, sólo si `Avisador::frasesParaLaSala()` no está vacío. Misma estructura y componentes que la franja existente (un `<p>` con peso y no un encabezado; insignia con icono y texto; botón a «Salud del sistema»). No aparece en la pantalla de ingreso. Cuesta una lectura de caché por página.
- **«Salud del sistema»**: revisión «Alertas técnicas» — `bien` sin alertas abiertas, `atención` con avisos, `mal` con alguna falla; el detalle nombra las revisiones abiertas.
- **`DestinatarioDeAlertasCheck`** (nombre `DestinatarioDeAlertas`): `ok` si el correo de alertas puede salir (`CanalDeCorreo::activo()`), `warning` si no. El mensaje nombra las variables (`HEALTH_NOTIFICATIONS_ENABLED`, `HEALTH_TO_ADDRESS`) y nunca la dirección.
- **Preflight**: `app:preflight-despliegue` (sin `--solo-infra`) **falla** si los avisos de salud están encendidos y no hay destinatario (es el caso «se desplegó sin la variable»: `HEALTH_NOTIFICATIONS_ENABLED` vale `true` por omisión y `HEALTH_TO_ADDRESS` vacío). Si están apagados explícitamente, pasa y lo dice («APAGADO»). No imprime la dirección.
- **Documentación**: `docs/ALERTAS-TECNICAS.md` con el contenido de abajo.

**Paso 1 — el test, completo (crear `tests/Feature/AlertasTecnicas/AlertasEnElPanelTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\SaludDelSistema;
use App\Models\User;
use App\Support\AlertasTecnicas\Avisador;
use App\Support\Roles;
use App\Support\Salud\DestinatarioDeAlertasCheck;
use App\Support\Salud\Latido;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Laravel\Pennant\Feature;
use Spatie\Health\Enums\Status;
use Spatie\Health\Facades\Health;

uses(RefreshDatabase::class);

/*
 * La alerta técnica tiene que ir a buscar a quien está de turno, igual que la
 * franja de la cola caída: nadie abre «Salud del sistema» por costumbre. Y el
 * correo de alertas no puede quedar sin destinatario sin que nada lo diga.
 */
beforeEach(function () {
    Feature::activate('mapas-del-panel');

    config()->set('muni-mfa.enabled', false);
    config()->set('alertas-tecnicas.canales', []);
    config()->set('alertas-tecnicas.avisador.confirmaciones', 2);

    $this->seed(RolesSeeder::class);
    Cache::flush();

    // La franja de la cola caída no es lo que se mide acá.
    Latido::marcar(Latido::COLA);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);
});

function abrirAlertaTecnica(string $revision, string $estado = 'failed'): void
{
    $avisador = app(Avisador::class);
    $corrida = [['nombre' => $revision, 'estado' => $estado, 'resumen' => 'resumen de prueba']];

    $avisador->procesar($corrida);
    $avisador->procesar($corrida);
}

it('sin alertas abiertas el panel no dice nada', function () {
    $this->actingAs($this->operador)
        ->get('/admin')
        ->assertDontSee('problema técnico en curso');
});

it('con la API de terreno en alerta, el panel se lo dice a quien está de turno', function () {
    abrirAlertaTecnica('RespuestasDeTerreno');

    $this->actingAs($this->operador)
        ->get('/admin')
        ->assertSee('problema técnico en curso')
        ->assertSee('rechazando o fallando datos que mandan las patrullas')
        ->assertSee('/admin/salud-del-sistema');
});

it('una alerta que no afecta la operación no ocupa la franja', function () {
    abrirAlertaTecnica('UsedDiskSpace', 'warning');

    $this->actingAs($this->operador)
        ->get('/admin')
        ->assertDontSee('problema técnico en curso');
});

it('la pantalla de ingreso no cuenta el estado interno', function () {
    abrirAlertaTecnica('RespuestasDeTerreno');

    $this->get('/admin/login')
        ->assertDontSee('problema técnico en curso')
        ->assertDontSee('rechazando o fallando');
});

it('la franja no mete un encabezado por delante del h1 y no depende sólo del color', function () {
    abrirAlertaTecnica('MovilesCallados', 'warning');

    $franja = view('partials.aviso-alerta-tecnica')->render();

    expect($franja)->toContain('no están reportando su posición')
        ->toContain('En alerta')
        ->not->toMatch('/<h[1-6]\b/')
        ->not->toContain('role="alert"');
});

it('la franja no muestra el resumen técnico ni códigos: sólo la frase para la sala', function () {
    abrirAlertaTecnica('MovilesCallados', 'warning');

    expect(view('partials.aviso-alerta-tecnica')->render())->not->toContain('resumen de prueba');
});

it('«Salud del sistema» trae la revisión de alertas técnicas', function () {
    $this->actingAs($this->operador);

    $sin = collect(app(SaludDelSistema::class)->revisiones())->firstWhere('nombre', 'Alertas técnicas');

    expect($sin)->not->toBeNull()
        ->and($sin['estado'])->toBe('bien');

    abrirAlertaTecnica('MovilesCallados', 'warning');

    $conAviso = collect(app(SaludDelSistema::class)->revisiones())->firstWhere('nombre', 'Alertas técnicas');

    expect($conAviso['estado'])->toBe('atención')
        ->and($conAviso['detalle'])->toContain('MovilesCallados');

    abrirAlertaTecnica('ReverbVivo', 'failed');

    $conFalla = collect(app(SaludDelSistema::class)->revisiones())->firstWhere('nombre', 'Alertas técnicas');

    expect($conFalla['estado'])->toBe('mal')
        ->and($conFalla['detalle'])->toContain('ReverbVivo');
});

it('el destinatario de las alertas: bien si el correo puede salir', function () {
    config()->set('health.notifications.enabled', true);
    config()->set('health.notifications.mail.to', 'casilla.reservada@example.test');

    $resultado = DestinatarioDeAlertasCheck::new()->run();

    expect($resultado->status)->toBe(Status::ok())
        ->and($resultado->getShortSummary().$resultado->getNotificationMessage())->not->toContain('casilla.reservada');
});

it('el destinatario de las alertas: aviso si falta o si los avisos están apagados, nombrando la variable', function (bool $encendidos, string $destino, string $variable) {
    config()->set('health.notifications.enabled', $encendidos);
    config()->set('health.notifications.mail.to', $destino);

    $resultado = DestinatarioDeAlertasCheck::new()->run();

    expect($resultado->status)->toBe(Status::warning())
        ->and($resultado->getNotificationMessage())->toContain($variable)
        ->and($resultado->getNotificationMessage())->not->toContain('casilla.reservada');
})->with([
    'encendidos sin destinatario' => [true, '', 'HEALTH_TO_ADDRESS'],
    'encendidos con destinatario en blanco' => [true, '   ', 'HEALTH_TO_ADDRESS'],
    'apagados con destinatario' => [false, 'casilla.reservada@example.test', 'HEALTH_NOTIFICATIONS_ENABLED'],
]);

it('la revisión del destinatario queda registrada', function () {
    expect(Health::registeredChecks()->map(fn ($revision) => $revision::class))
        ->toContain(DestinatarioDeAlertasCheck::class);
});

it('la documentación nombra las variables, el interruptor apagado y lo que nunca viaja', function () {
    $documento = (string) file_get_contents(base_path('docs/ALERTAS-TECNICAS.md'));

    foreach ([
        'HEALTH_TO_ADDRESS',
        'HEALTH_NOTIFICATIONS_ENABLED',
        'ALERTAS_TECNICAS_429_AVISO',
        'ALERTAS_TECNICAS_429_FALLA',
        'ALERTAS_TECNICAS_5XX_FALLA',
        'ALERTAS_TECNICAS_MOVIL_CALLADO_MIN',
        'ALERTAS_TECNICAS_CONFIRMACIONES',
        'ALERTAS_TECNICAS_SILENCIO_DESPLIEGUE_MIN',
        'ALERTAS_TECNICAS_MENSAJERIA_ACTIVA',
        'ALERTAS_TECNICAS_MENSAJERIA_DESTINO',
        'alertas-tecnicas:silenciar',
        'Ley 21.719',
    ] as $esperado) {
        expect($documento)->toContain($esperado);
    }

    // Nombres de variables, nunca valores: ninguna línea asigna algo a una credencial.
    expect($documento)->not->toMatch('/^[A-Z_]*(TOKEN|SECRET|PASSWORD|CREDENCIAL)[A-Z_]*=\S+/m');

    $ejemplo = (string) file_get_contents(base_path('.env.example'));

    expect($ejemplo)->toContain('# ALERTAS_TECNICAS_MENSAJERIA_ACTIVA=false');
});
```

**Paso 2 — los casos del preflight** (modificar `tests/Feature/Console/PreflightDespliegueTest.php`):

En el `beforeEach` existente, después de las dos líneas de Reverb (`config()->set('reverb.apps.apps.0.options.host', ...)`), agregar:

```php
    // Alertas técnicas: avisos de salud encendidos y con destinatario, que es
    // lo que el preflight exige. Los casos de abajo lo cambian a propósito.
    config()->set('health.notifications.enabled', true);
    config()->set('health.notifications.mail.to', 'alertas@example.test');
```

Y al final del archivo, tres casos (no se toca ningún caso existente):

```php
it('falla cuando los avisos de salud están encendidos y no hay a quién avisar', function () {
    config()->set('health.notifications.enabled', true);
    config()->set('health.notifications.mail.to', '');

    $codigo = Artisan::call('app:preflight-despliegue');
    $salida = Artisan::output();

    expect($codigo)->toBe(1)
        ->and($salida)->toContain('HEALTH_TO_ADDRESS');
});

it('pasa y lo dice cuando el correo de alertas está apagado a propósito', function () {
    config()->set('health.notifications.enabled', false);
    config()->set('health.notifications.mail.to', '');

    $codigo = Artisan::call('app:preflight-despliegue');
    $salida = Artisan::output();

    expect($codigo)->toBe(0)
        ->and($salida)->toContain('APAGADO');
});

it('el preflight no imprime la dirección de las alertas, y con --solo-infra no la mira', function () {
    config()->set('health.notifications.mail.to', 'casilla.reservada@example.test');

    Artisan::call('app:preflight-despliegue');

    expect(Artisan::output())->not->toContain('casilla.reservada');

    config()->set('health.notifications.mail.to', '');

    expect(Artisan::call('app:preflight-despliegue', ['--solo-infra' => true]))->toBe(0);
});
```

**Paso 3 — rojo:**

```bash
bash "$S/verificar.sh" alertas-etapa-1 5 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/AlertasEnElPanelTest.php tests/Feature/Console/PreflightDespliegueTest.php'
```

**Paso 4 — `app/Support/Salud/DestinatarioDeAlertasCheck.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Salud;

use App\Support\AlertasTecnicas\CanalDeCorreo;
use Spatie\Health\Checks\Check;
use Spatie\Health\Checks\Result;

/**
 * ¿Las alertas técnicas tienen a quién llegar por correo?
 *
 * `config/health.php` no exige el destinatario: con la variable ausente el
 * sistema «avisa» a nadie y todo sigue pareciendo sano. Esta revisión lo deja
 * a la vista en `/salud`, en la bitácora y en «Salud del sistema». Es un aviso
 * y no una falla: el sistema despacha igual.
 *
 * Nombra las variables; nunca muestra la dirección.
 *
 * Sin estado: bajo Octane la instancia vive en el singleton de `Health`.
 */
class DestinatarioDeAlertasCheck extends Check
{
    public function run(): Result
    {
        $resultado = Result::make();

        if (! (bool) config('health.notifications.enabled')) {
            return $resultado
                ->shortSummary('correo apagado')
                ->warning('El correo de alertas técnicas está apagado (HEALTH_NOTIFICATIONS_ENABLED): las alertas sólo quedan en el panel y la bitácora.');
        }

        if (! CanalDeCorreo::hayDestinatario()) {
            return $resultado
                ->shortSummary('sin destinatario')
                ->warning('Las alertas técnicas no tienen a quién llegar: falta HEALTH_TO_ADDRESS.');
        }

        return $resultado->shortSummary('con destinatario')->ok();
    }
}
```

**Paso 5 — `app/Providers/AppServiceProvider.php`:** debajo de las entradas de la Tarea 3 (con su `use`):

```php
            // Que el correo de alertas no quede sin destinatario en silencio.
            DestinatarioDeAlertasCheck::new()->label('Destinatario de las alertas técnicas'),
```

**Paso 6 — `resources/views/partials/aviso-alerta-tecnica.blade.php` (crear):**

```blade
@php
    use App\Filament\Pages\SaludDelSistema;
    use App\Support\AlertasTecnicas\Avisador;

    /*
     * Sólo las alertas técnicas abiertas que afectan la operación, con la frase
     * escrita para la sala (config/alertas-tecnicas.php). Una lectura de caché.
     */
    $frases = Avisador::frasesParaLaSala();
@endphp

@if ($frases !== [])
    {{-- Sin `role="alert"` y sin encabezado, por los mismos motivos que
         `aviso-cola-caida`: es un estado, no un evento, y va antes del h1. --}}
    <div class="mb-4">
        <x-filament::section>
            <div class="flex items-start justify-between gap-3">
                <div>
                    <p class="text-sm font-semibold text-gray-950 dark:text-white">
                        El sistema tiene un problema técnico en curso
                    </p>

                    <ul class="mt-1 list-disc ps-5 text-sm text-gray-500 dark:text-gray-400">
                        @foreach ($frases as $frase)
                            <li>{{ $frase }}</li>
                        @endforeach
                    </ul>

                    <p class="mt-1 text-sm text-gray-500 dark:text-gray-400">
                        Ya se avisó a quien mantiene el servidor. Mientras tanto, coordina por radio.
                    </p>

                    <div class="mt-3">
                        <x-filament::button
                            tag="a"
                            :href="SaludDelSistema::getUrl()"
                            color="primary"
                            icon="heroicon-m-arrow-right"
                            icon-position="after"
                            size="sm"
                        >
                            Ver la salud del sistema
                        </x-filament::button>
                    </div>
                </div>

                {{-- Icono y texto además del color (WCAG 2.2, 1.4.1). --}}
                <x-filament::badge class="shrink-0" color="warning" icon="heroicon-m-exclamation-triangle">
                    En alerta
                </x-filament::badge>
            </div>
        </x-filament::section>
    </div>
@endif
```

**Paso 7 — `app/Providers/Filament/AdminPanelProvider.php`:** en el `renderHook` de `PanelsRenderHook::PAGE_START` que hoy incluye `partials.aviso-cola-caida`, la clausura pasa a ser:

```php
                fn (): string => Blade::render("@include('partials.aviso-cola-caida')@include('partials.aviso-alerta-tecnica')"),
```

**Paso 8 — `app/Filament/Pages/SaludDelSistema.php`:** en `revisiones()`, agregar `$this->alertasTecnicas(),` después de `$this->tiempoReal(),`, y el método (con `use App\Support\AlertasTecnicas\Avisador;`):

```php
    /**
     * Las alertas técnicas que el avisador tiene abiertas ahora.
     *
     * No vuelve a ejecutar ninguna revisión: lee lo que el avisador ya decidió
     * (una lectura de caché), así que esta pantalla no sale a la red.
     *
     * @return array{nombre: string, estado: string, detalle: string}
     */
    private function alertasTecnicas(): array
    {
        $abiertas = Avisador::abiertas();

        if ($abiertas === []) {
            return [
                'nombre' => 'Alertas técnicas',
                'estado' => 'bien',
                'detalle' => 'Ninguna alerta técnica abierta.',
            ];
        }

        return [
            'nombre' => 'Alertas técnicas',
            'estado' => max($abiertas) >= 2 ? 'mal' : 'atención',
            'detalle' => 'Abiertas: '.implode(', ', array_keys($abiertas)).'. Ya se avisó a quien mantiene el servidor.',
        ];
    }
```

**Paso 9 — `app/Console/Commands/PreflightDespliegue.php`:** en `handle()`, dentro del `if (! $this->option('solo-infra'))`, después de `$this->verificarStorage();`, agregar `$this->verificarDestinatarioDeAlertas();`, y el método (con `use App\Support\AlertasTecnicas\CanalDeCorreo;`). Actualizar también `$description` a `'Verifica base de datos, Redis, Reverb, almacenamiento y destinatario de alertas antes de reiniciar los contenedores.'`:

```php
    /**
     * El correo de las alertas técnicas: que tenga a quién llegar.
     *
     * `HEALTH_NOTIFICATIONS_ENABLED` vale `true` si la variable no está, y
     * `HEALTH_TO_ADDRESS` nace vacía: un despliegue sin esas dos variables deja
     * las alertas «encendidas» y mudas. Eso se corta acá, antes de reiniciar.
     * Apagarlas es una decisión válida, pero tiene que ser explícita: entonces
     * pasa y lo dice. Nunca se imprime la dirección.
     */
    private function verificarDestinatarioDeAlertas(): void
    {
        if (! (bool) config('health.notifications.enabled')) {
            $this->pasar('Alertas', 'correo de alertas APAGADO a propósito (HEALTH_NOTIFICATIONS_ENABLED=false): sólo quedan en el panel y la bitácora');

            return;
        }

        if (! CanalDeCorreo::hayDestinatario()) {
            $this->fallar('Alertas', 'los avisos de salud están encendidos pero HEALTH_TO_ADDRESS está vacía: las alertas no llegarían a nadie');

            return;
        }

        $this->pasar('Alertas', 'correo de alertas con destinatario');
    }
```

**Paso 10 — `docs/ALERTAS-TECNICAS.md` (crear, completo):** en el archivo los títulos son Markdown normal: cada `§` al inicio de línea se escribe como `#` (`§` → `#`, `§§` → `##`, `§§§` → `###`). Acá van con `§` sólo para que los títulos del documento no se confundan con las secciones de este plan. El resto se copia tal cual.

```markdown
§ Alertas técnicas (etapa 1)

Para quien mantiene el servidor. Objetivo: que el sistema avise antes que el usuario.

El 17-nov-2026 la API de terreno respondió 360 veces 429 en minutos y un móvil en turno estuvo 38 minutos sin reportar posición. Nadie se enteró hasta que lo dijo el usuario. Esta etapa cubre ese caso con lo que ya existe: revisiones de Spatie Health dentro de la aplicación, sin tocar el host.

§§ Qué se revisa (cada minuto)

| Revisión | De dónde sale el dato | Aviso | Falla |
|---|---|---|---|
| `RespuestasDeTerreno` | Contador en caché que suma cada 429 y 5xx de las rutas `api.patrullero.*` y `api.terreno.*` (sólo nombre de ruta y código), ventana de 5 min | 20 respuestas 429, o 2 respuestas 5xx | 100 respuestas 429, 5 respuestas 5xx, o **1** respuesta 429 al cerrar turno o en el pánico |
| `MovilesCallados` | Turnos abiertos en estado disponible o en camino, y la última posición de su móvil | 1 móvil callado 10 min o más | 2 o más a la vez |
| `ReverbVivo` | `GET /up` de Reverb por la red interna (2 s) | — | no contesta |
| `ColaDeAvisos` | Latido del worker y `failed_jobs` de 15 min | 1 trabajo fallido | sin latido 5 min, o 10 trabajos fallidos |
| `DestinatarioDeAlertas` | La configuración del correo de salud | correo apagado o sin destinatario | — |

Las revisiones que ya existían (base, Redis, disco, Horizon, planificador, OSRM, transcriptor, visión) también pasan por el avisador.

§§§ Por qué esos umbrales

- **429**: el 17-nov una patrulla que volvió de 38 minutos sin cobertura mandó 468 posiciones en 8 segundos y 347 fueron rechazadas. Con el cupo actual (300 por minuto) esa misma ráfaga deja 168 rechazos: el umbral de falla (100) queda por debajo. Una app al día manda lotes y no debería ver ningún 429, por eso el aviso parte en 20.
- **Rutas críticas**: ese día hubo 3 rechazos en «Cerrar turno». Uno solo ya es falla.
- **Móvil callado**: la app reporta cada 15 a 20 segundos y la sala recibe su propio aviso a los 20 minutos. Con 10 minutos, el aviso técnico del 17-nov habría salido 26 minutos antes de que terminara el silencio. No se alerta por turnos fuera de servicio ni en sitio, y un turno recién abierto tiene su plazo completo.

Son un punto de partida: revisarlos a las dos semanas con los datos reales.

§§ Cómo avisa (y cómo evita el ruido)

- Avisa **una vez al abrir**, **una al agravarse** (de aviso a falla) y **una al cerrar**. No avisa cada minuto.
- Abre y cierra sólo cuando el mismo estado se repite en **2 corridas seguidas** (2 minutos). Una revisión que parpadea no avisa.
- Las revisiones que cambian en la misma corrida van en **un solo mensaje**.
- Mientras una alerta sigue abierta, el recordatorio es el correo de Spatie Health, a lo más uno por hora.
- **Silencio de despliegue**: al arrancar el contenedor se llama `php artisan alertas-tecnicas:silenciar` (10 minutos por omisión, máximo 30). Durante el silencio las revisiones siguen corriendo y guardando su resultado; sólo calla el aviso. A mano: `php artisan alertas-tecnicas:silenciar 15`.

§§ Por dónde avisa

1. **Bitácora** del panel (canal `alertas-tecnicas`): siempre.
2. **Correo**: al mismo destinatario del correo de salud. Sale en el acto, no por la cola.
3. **Panel**: una franja para quien está de turno cuando la alerta afecta la operación, y la fila «Alertas técnicas» en «Salud del sistema».
4. **Mensajería: apagada y sin implementar.** Ver abajo.

§§ Qué nunca viaja en un aviso (Ley 21.719)

Sólo estados, nombres de revisión, nombres de ruta, códigos de móvil y conteos. Nunca coordenadas, nombres de personas, correos, RUT, direcciones IP, patentes ni tokens. Además de cómo están escritos los mensajes, todo resumen pasa por un saneador antes de salir.

§§ Variables (sólo nombres)

Obligatorias para que el correo de alertas llegue:

- `HEALTH_NOTIFICATIONS_ENABLED` — encendida.
- `HEALTH_TO_ADDRESS` — la casilla técnica. Va en el repositorio de secretos municipal, no en este.

Si los avisos están encendidos y falta el destinatario, `app:preflight-despliegue` **falla**. Si se apagan a propósito, el preflight pasa diciéndolo y la revisión `DestinatarioDeAlertas` queda en aviso.

Opcionales (traen valor de fábrica):

- `ALERTAS_TECNICAS_429_AVISO`, `ALERTAS_TECNICAS_429_FALLA`, `ALERTAS_TECNICAS_5XX_FALLA`
- `ALERTAS_TECNICAS_MOVIL_CALLADO_MIN`
- `ALERTAS_TECNICAS_CONFIRMACIONES`
- `ALERTAS_TECNICAS_SILENCIO_DESPLIEGUE_MIN`

§§ El canal de mensajería (pendiente de decisión del dueño)

El interruptor `ALERTAS_TECNICAS_MENSAJERIA_ACTIVA` existe y está **apagado**. `ALERTAS_TECNICAS_MENSAJERIA_DESTINO` nombra el destino (un grupo o canal), sin credencial. Encenderlo hoy **no envía nada**: la clase `CanalDeMensajeria` sólo deja una línea en el log.

Para activarlo hace falta, en este orden:

1. Que el dueño decida el canal. La recomendación del diseño es un bot y un grupo propios de la Municipalidad (no el bot personal que usa el CI), con la credencial en el repositorio de secretos municipal.
2. Un plan aparte que implemente `CanalDeMensajeria::enviar()` contra ese canal, con el host fijo en el código (el destino no lo decide una variable libre) y su variable de credencial.
3. Recién entonces, encender el interruptor.

§§ Qué no cubre esta etapa

- Lo que la aplicación no puede ver de sí misma: Octane caído, 502 o 503 del proxy, el sitio o el VPS abajo, el certificado por vencer. Eso necesita el lector del log de Caddy en el host y un sondeo desde afuera (etapas siguientes).
- Los 429 y 5xx de rutas sin nombre o que no son de terreno.
```

**Paso 11 — `CHANGELOG.md`:** agregar como PRIMERA viñeta de `## [Sin publicar]` → `### Agregado`:

```markdown
- **Alertas técnicas: el sistema avisa antes que el usuario.** Revisiones nuevas cada minuto: respuestas 429 y 5xx de la API de terreno por ventana, móviles en turno que no reportan posición, Reverb preguntado de verdad, cola entregando y destinatario de las alertas. Un avisador avisa una vez al abrir, una al agravarse y una al cerrar (bitácora del panel, correo técnico, franja para quien está de turno y fila en «Salud del sistema»); el canal de mensajería queda apagado y sin implementar. Sólo viajan estados, nombres y conteos. **Al desplegar:** definir `HEALTH_TO_ADDRESS` y `HEALTH_NOTIFICATIONS_ENABLED=true` en el repositorio de secretos: con los avisos encendidos y sin destinatario, `app:preflight-despliegue` falla. No hay migraciones. El arranque del contenedor silencia los avisos 10 minutos. Detalle y umbrales: `docs/ALERTAS-TECNICAS.md`. Candados: `tests/Feature/AlertasTecnicas/`.
```

**Paso 12 — verde y vecinos:**

```bash
bash "$S/verificar.sh" alertas-etapa-1 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas tests/Feature/Console/PreflightDespliegueTest.php'
bash "$S/verificar.sh" alertas-etapa-1 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AvisoDeColaCaidaTest.php tests/Feature/SaludDelSistemaTest.php tests/Feature/SaludComprobadaTest.php tests/Feature/EndpointDeSaludTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Unit/ChangelogTest.php'
bash "$S/verificar.sh" alertas-etapa-1 5 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Salud app/Support/AlertasTecnicas app/Filament/Pages/SaludDelSistema.php app/Console/Commands/PreflightDespliegue.php'
```

**Paso 13 — commit:**

```bash
git add -- tests/Feature/AlertasTecnicas/AlertasEnElPanelTest.php app/Support/Salud/DestinatarioDeAlertasCheck.php resources/views/partials/aviso-alerta-tecnica.blade.php docs/ALERTAS-TECNICAS.md
git commit --only -- tests/Feature/AlertasTecnicas/AlertasEnElPanelTest.php app/Support/Salud/DestinatarioDeAlertasCheck.php resources/views/partials/aviso-alerta-tecnica.blade.php docs/ALERTAS-TECNICAS.md app/Providers/Filament/AdminPanelProvider.php app/Filament/Pages/SaludDelSistema.php app/Providers/AppServiceProvider.php app/Console/Commands/PreflightDespliegue.php tests/Feature/Console/PreflightDespliegueTest.php CHANGELOG.md -m "feat(alertas): franja en el panel, destinatario exigido en el preflight y documentación"
```

**Aceptación:**

- Con una alerta operativa abierta, cualquier página del panel muestra la franja con la frase para la sala; la pantalla de ingreso no; sin alertas, nada.
- «Salud del sistema» trae «Alertas técnicas» con `bien`, `atención` o `mal`.
- Avisos encendidos sin destinatario → el preflight falla nombrando `HEALTH_TO_ADDRESS`; apagados a propósito → pasa diciéndolo; la revisión `DestinatarioDeAlertas` queda en aviso en los dos casos. Nunca se imprime la dirección.
- `docs/ALERTAS-TECNICAS.md` existe con los nombres de las variables y sin valores.

## Verificación final

Después del commit de la Tarea 5, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" alertas-etapa-1 final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" alertas-etapa-1 final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" alertas-etapa-1 final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" alertas-etapa-1 final './vendor/bin/pint --test'
bash "$S/verificar.sh" alertas-etapa-1 final 'red-team-fuzzer --base <<BASE>> .'
bash "$S/verificar.sh" alertas-etapa-1 final 'universal-pattern-detector --with-semgrep --base <<BASE>> .'
bash "$S/verificar.sh" alertas-etapa-1 final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|public/build/)")"'
```

- Las dos primeras son la suite de Pest en dos mitades por orden alfabético (`phpunit.xml:21` fija `memory_limit` en 512M y un solo proceso con toda la suite lo agota). `tests/Feature/AlertasTecnicas/` cae en la primera mitad.
- Antes de correr, reemplazar `<<BASE>>` por el commit real del que partió la rama (el mismo de `base.txt`).
- Si falla un test que no es de este cambio, se comprueba en un worktree limpio de `<<BASE>>` con el mismo comando; si allá también falla, se anota en `reporte.md` y no se toca.
- Si `pint --test` marca un archivo de este plan, se corrige con `./vendor/bin/pint <archivo>` y se deja en un commit `style(alertas): ...` aparte, sólo de esos archivos.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan. Del detector de patrones sólo obliga un hallazgo con `conveniencia.conveniente == true`.
- En `.superpowers/minimax/alertas-etapa-1/reporte.md`: `git log --oneline -6` y las últimas 30 líneas de `verificacion.txt`.
- UI: este plan no verifica la franja en un navegador. Queda para la revisión de rama: capturas del panel con la franja en escritorio y teléfono, claro y oscuro, recorrido con teclado y medición de contraste (`revisor-a11y`).
- Después de construir, comprobar que la skill y el arnés no cambiaron (`git -C ~/.claude/skills/minimax-con-arquitecto-claude status --porcelain` vacío).

## Lo que nunca se afloja

- **Nada de datos personales en un aviso, en una llave ni en un metadato.** Sólo estados, nombres de revisión, nombres de ruta, códigos de móvil y conteos. Nunca coordenadas, nombres, correos, RUT, IP, patentes, tokens, URL ni cuerpos de petición (Ley 21.719). El saneador de `MensajeDeAlerta` no se quita ni se relaja, y el contador no recibe nunca al usuario ni la petición.
- **El canal de mensajería no sale a la red.** `CanalDeMensajeria` no lleva cliente HTTP, credencial ni host. No se implementa «de paso» ni se usa el bot personal del CI: son entidades distintas.
- **El correo de alerta no va en cola** y usa el destinatario de Spatie Health: no se crea otra variable de destinatario ni se imprime la dirección en ningún lado.
- **El contador no puede romper ni frenar la API de terreno.** Sólo actúa con 429 y 5xx, nunca lanza y no altera la respuesta, las cabeceras ni el orden del resto de la pila (`ExigirVersionMinimaDeTerreno` sigue antes de autenticar).
- **Los limitadores no se tocan.** Ni `terreno-rastro`, ni `terreno-acciones`, ni sus mensajes, ni `bootstrap/app.php:496-600`.
- **Sin estado en memoria.** Ninguna clase nueva guarda propiedades estáticas ni cachés propias: bajo Octane todo lo compartido vive en la caché. Las revisiones se registran sólo dentro de `Health::clearChecks()->checks([...])`.
- **«No aplica» es `ok()`, no `skipped`.** `spatie/laravel-health` trata `skipped` como falla y `/salud` daría 503 fijo.
- **El silencio tiene tope (30 min)** y no detiene las revisiones: sólo calla el aviso.
- **La pantalla de ingreso no cuenta el estado interno.** La franja va en `PAGE_START`, nunca en `BODY_START`.
- **Sin migraciones.** Si algo pareciera necesitar una tabla, se escribe `bloqueo.md`.
- **Los tests no se debilitan.** Los cinco archivos nuevos se copian tal cual; de los existentes sólo cambia `PreflightDespliegueTest.php` (una línea de preparación y tres casos nuevos).
- **`avisos:sin-senal`, `HorizonCheck`, la franja de la cola caída y el correo de Spatie Health siguen como están.** Esto se suma; no los reemplaza.

## Fuera de alcance

- El **lector del log de Caddy en el host** (429, 5xx, 502 y 503 que la aplicación no ve de sí misma) y cualquier script, timer o cron del VPS.
- El **sondeo externo** de `/up` y del certificado desde el Xeon, y activar `/usr/local/sbin/latido.sh`.
- El **bot o canal de mensajería activo** (Telegram u otro): elegir el canal, crear la credencial, implementar `CanalDeMensajeria::enviar()` y encender el interruptor.
- Las **etapas C2 en adelante** del diseño: ajuste de umbrales a las dos semanas, aviso de prueba semanal, revisiones de respaldo y certificado enrutadas al avisador, la franja en la consola de sala Inertia/React (`/consola/sala`), porcentaje de 5xx sobre el total de peticiones.
- Contar respuestas de rutas que no son de terreno (el panel, la denuncia, el 500 de `/app/.env` visto en el log de Caddy) y de rutas sin nombre.
- Cambiar los cupos de la API de terreno, `avisos:sin-senal` o su umbral, y la app de terreno.
- El tope de un correo por hora de Spatie Health y su contenido; silenciar ese correo durante un despliegue.
- Una tabla propia de alertas, un historial más allá de la bitácora y una pantalla para reconocerlas o cerrarlas a mano.
- `git push`, PR, merge, despliegue y cualquier acción sobre producción o sobre el repositorio de secretos (definir `HEALTH_TO_ADDRESS` lo hace el dueño).
- Las marcas de conflicto que hoy trae `CHANGELOG.md` en la rama de integración: si siguen en `<<BASE>>`, se anotan en `reporte.md` y no se arreglan acá.

PLAN_LISTO
