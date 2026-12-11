# Plan

Que un fallo de la cola de avisos no pase inadvertido: medir cuánto espera un aviso listo en la cola `avisos`, exponerlo (junto con Horizon en pausa o caído) en un punto de salud propio para un sondeo externo, y abrir una alerta técnica —con antirrebote— cuando el botón «Emergencia» de `/denuncia` agota su cupo global. Todo sale por el avisador de alertas técnicas que ya existe; el destino del correo sigue siendo configuración.

## Diagnóstico

Leído en `feature/claude-vigilancia-de-avisos-20261118` (punta `63c21b78`). Si una línea citada se movió, manda el contenido citado, no el número.

### A. Lo que ya está hecho (plan `alertas-etapa-1`, del 17-nov: implementado completo)

- Las cinco revisiones de ese plan existen y están registradas: `app/Providers/AppServiceProvider.php:1048-1063` (`RespuestasDeTerrenoCheck`, `MovilesCalladosCheck`, `ReverbVivoCheck`, `ColaDeAvisosCheck`, `DestinatarioDeAlertasCheck`), dentro de `Health::clearChecks()->checks([...])` (`:1000`).
- El avisador existe: `app/Support/AlertasTecnicas/Avisador.php:38-108` avisa UNA vez al abrir, UNA al agravarse y UNA al cerrar, y sólo cuando el mismo nivel se repite `confirmaciones` corridas (2 por omisión, `config/alertas-tecnicas.php:56`). Lo alimenta `alertas-tecnicas:avisar` cada minuto con el último resultado de `health:check` (`app/Console/Commands/AvisarAlertasTecnicas.php:29-73`, `routes/console.php:262-278`). **Toda revisión registrada en Spatie Health pasa sola por el avisador**: no hace falta código de envío nuevo.
- Canales (`config/alertas-tecnicas.php:66-70`): bitácora (siempre), correo (`app/Support/AlertasTecnicas/CanalDeCorreo.php:26-29`: activo sólo con `health.notifications.enabled` y con destinatario) y mensajería (apagada, sin implementar). Además, la franja del panel para quien está de turno lee `Avisador::frasesParaLaSala()` (`Avisador.php:143-149`, `resources/views/partials/aviso-alerta-tecnica.blade.php:9`): sólo muestra las revisiones del mapa `frases_para_la_sala` (`config/alertas-tecnicas.php:87-91`).
- El destinatario es `HEALTH_TO_ADDRESS` (`config/health.php:72`, vacío por omisión). **Hoy no está definido en producción (decisión pendiente del dueño)**: `DestinatarioDeAlertasCheck` y el preflight lo avisan sin fallar (`docs/ALERTAS-TECNICAS.md:53-55`). No se leyó ningún `.env`.
- Salud por HTTP: `/up` responde 204 sin cuerpo, dentro del grupo `web` (`bootstrap/app.php:53`); `/salud` sirve el JSON guardado de Spatie Health con cabeceras de seguridad, `throttle:30,1` y `ExigirTokenDeSalud` (`bootstrap/app.php:74-80`), que falla CERRADO (404 sin secreto o con secreto incorrecto, comparación con `hash_equals`; `app/Http/Middleware/ExigirTokenDeSalud.php:42-58`). Candado: `tests/Feature/EndpointDeSaludTest.php`.

### B. Lo que falta (este plan)

1. **Nadie mide cuánto espera un aviso listo.** Los avisos del CAD (pánico, denuncia nueva, asignación, escalamiento) viajan por la cola `avisos` (`app/Listeners/AvisarDelIncidente.php:32`, `app/Notifications/Avisos/AvisoDelCad.php:79-81` y `:94`), que atiende `supervisor-1` (`config/horizon.php:252`). Lo que hoy la mira:
   - `ColaDeAvisosCheck` (`app/Support/Salud/ColaDeAvisosCheck.php:26-35`): el latido del worker con un plazo de **5 minutos** (`config/alertas-tecnicas.php:48`) y los `failed_jobs`. El latido lo deja CUALQUIER worker al iterar (`AppServiceProvider.php:410`, evento `Looping`), también los de `transcripcion` y `vision`: con `supervisor-1` muerto y los otros vivos, el latido sigue fresco.
   - `HorizonCheck` de Spatie (`vendor/spatie/laravel-health/src/Checks/Checks/HorizonCheck.php:41-53`): sin maestro falla, **en pausa sólo da `warning`**, y mira la foto guardada (una por minuto).
   - `config/horizon.php:116-120` declara `'redis:avisos' => 30`, pero eso sólo dispara el evento `LongWaitDetected` de Horizon, que nadie escucha (`grep -rn LongWaitDetected app routes bootstrap` no devuelve nada, y no hay `Horizon::routeMailNotificationsTo`). Además es una estimación (tamaño × duración media), no la espera real.
   - Resultado: un pánico encolado hace un minuto con los workers ocupados o el supervisor colgado no enciende nada hasta que el latido cumple 5 minutos, y a veces nunca.
2. **No hay un punto de salud para un sondeo externo que sirva para esto.** `/up` no mira nada. `/salud` sirve la foto que guarda `health:check`, y el planificador corre en el MISMO contenedor que Horizon (`docker/supervisord.conf:32` y `:45`, servicio `worker` de `docker-compose.prod.yml:83`): si ese contenedor muere, no hay revisión nueva, no hay avisador, y `/salud` sigue sirviendo la última foto buena. Además su secreto abre el diagnóstico completo, que es más de lo que debe llevar un sondeo que vive fuera del servidor.
3. **El cupo global del botón «Emergencia» se agota en silencio.** `RateLimiter::for('emergencia-ciudadana')` (`AppServiceProvider.php:784-796`) tiene dos límites, por conexión (`:789-791`) y global por minuto (`:792-794`), y los dos responden con la MISMA función, `EmergenciaCiudadanaController::saturado()` (`app/Http/Controllers/EmergenciaCiudadanaController.php:87-109`). Esa función también la usa el interruptor apagado (`app/Http/Requests/EnviarEmergenciaRequest.php:43-52`). No registra nada: el vecino siguiente recibe «llama al número» y nadie de la municipalidad se entera. `ContadorDeRespuestas` no sirve: sólo cuenta rutas `api.patrullero.*` y `api.terreno.*` (`app/Support/AlertasTecnicas/ContadorDeRespuestas.php`), y aunque contara esta ruta no distinguiría el cupo global del de una conexión.

### C. Decisiones de este plan

1. **La espera se lee con la API pública del framework**: `Illuminate\Queue\RedisQueue::pendingSize()` y `creationTimeOfOldestPendingJob()` (`vendor/laravel/framework/src/Illuminate/Queue/RedisQueue.php:131-134` y `:329-340`), que devuelven cuántos trabajos hay LISTOS y el `createdAt` del primero de la lista. El `RedisQueue` de Horizon hereda el payload con `createdAt` (`vendor/laravel/horizon/src/RedisQueue.php:95-102`, `vendor/laravel/framework/src/Illuminate/Queue/Queue.php:195`). Sólo se lee esa fecha: el contenido del trabajo no se mira ni se devuelve. No cuenta los reservados (ya los tomó un worker) ni los diferidos. **Límite conocido**: un trabajo reintentado conserva su `createdAt`; si justo está en la cabeza de la lista cuando se mide, la espera sale sobrestimada por un instante. Para la alerta lo absorbe el avisador (2 corridas seguidas); para el sondeo, el runbook pide dos fallas seguidas.
2. **Umbral: 30 s por omisión**, configurable (`ALERTAS_TECNICAS_AVISOS_ESPERA_SEG`), el mismo número que ya declara `config/horizon.php:118`.
3. **Dos consumidores de la misma lectura** (`App\Support\Salud\VigilanciaDeAvisos`):
   - la revisión `EsperaDeAvisosCheck` (nombre `EsperaDeAvisos`), registrada en Spatie Health: falla con espera ≥ límite, aviso si no pudo medir. Va sola al avisador, a `/salud`, a «Salud del sistema» y —con su frase— a la franja del panel. **No repite lo de Horizon**: eso ya lo dice `HorizonCheck` y dos alertas por la misma causa son ruido;
   - el punto `GET /salud/avisos`, que SÍ junta espera + Horizon (caído o en pausa) y **se calcula en el momento, en el contenedor web**: dos o tres lecturas de Redis por consulta, sin base de datos y sin guardar nada.
4. **Protección del punto nuevo**: la misma pila que `/salud` (cabeceras, nonce, CSP, `throttle:30,1`, sin sesión) y `ExigirTokenDeSalud`, pero con **secreto propio** (`ALERTAS_TECNICAS_SONDEO_TOKEN`) y **mínimo 32 caracteres**. Sin secreto, con uno corto o con el de `/salud`, responde 404. El middleware recibe la clave de configuración y el largo mínimo como parámetros; sin parámetros se comporta como hoy. No es una función de riesgo con interruptor Pennant: nace cerrada por configuración (sin la variable, la ruta no existe para el mundo).
5. **Cupo de emergencia**: el límite GLOBAL pasa a responder con `EmergenciaCiudadanaController::cupoGlobalAgotado()`, que cuenta el rechazo y devuelve exactamente lo de `saturado()`. El contador (`CupoDeEmergenciaAgotado`) sigue el molde de `ContadorDeRespuestas`: una llave de caché por minuto, con vencimiento, sin nada de la petición. La revisión `CupoDeEmergenciaCheck` (nombre `CupoDeEmergencia`) falla con 1 rechazo o más en una ventana de 5 minutos, y dice «no aplica» con el interruptor `boton-de-emergencia` apagado. **El antirrebote es el del avisador**: una alerta al abrir y una al cerrar, no una por rechazo; la ventana de 5 minutos mantiene la revisión en falla las corridas que el avisador necesita para confirmarla. La alerta sale entre 1 y 2 minutos después del primer rechazo. No se manda nada desde la petición del vecino (un correo ahí la haría más lenta justo cuando el canal está saturado).
6. **Las dos revisiones nuevas llevan frase para la sala.** Con el correo sin destinatario, la franja del panel es hoy la única vía por la que una persona se entera.
7. **Sin migración, sin dependencias nuevas, sin UI nueva.** La franja ya existe; sólo se agregan dos frases a la configuración.

### D. Qué queda mudo aunque este plan esté desplegado (decirlo, no esconderlo)

- **El correo**: mientras `HEALTH_TO_ADDRESS` no esté definida, ninguna alerta sale del sistema. Las dos revisiones nuevas sólo se ven en la bitácora, en la franja del panel Filament y en «Salud del sistema». La consola de sala React (`/consola/sala`) no muestra la franja.
- **El sondeo**: `GET /salud/avisos` responde 404 hasta que alguien defina `ALERTAS_TECNICAS_SONDEO_TOKEN`, y no sirve de nada hasta que un equipo municipal fuera del VPS lo consulte cada minuto. Eso es un paso de runbook (Tarea 4), no código de este repo.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una terminal, en la raíz del worktree. Definir una vez: `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Tests SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>`; nunca `php artisan test` ni la suite entera en un proceso. Cada verificación se registra con `bash "$S/verificar.sh" vigilancia-de-avisos <N|final> [--rojo] '<comando>'`, de a una y en primer plano; el `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. Se ensayaron completos en una copia del repo fuera del worktree (ver el informe del redactor): pasan con el código de este plan. Si uno falla, el defecto está en la implementación o en algo que cambió en la rama: se escribe `.superpowers/minimax/vigilancia-de-avisos/bloqueo.md` con el error literal; no se edita el test ni se le quita una afirmación. Nunca `->skip()` ni `->todo()` (el único `markTestSkipped` es el del test contra Redis real, igual que `tests/Feature/DevolucionDeCupoTest.php:79-84`).
- No se lee ni se modifica `.env`. `.env.example` SÍ se edita. No se toca `vendor/`, `phpunit.xml` ni el arnés. Sin `git fetch`, `rebase`, `reset` ni `stash`.
- Un commit por tarea, en español, Conventional Commits, sin atribución a ninguna IA, con `git add -- <rutas nuevas>` y `git commit --only -- <rutas>`.
- Los nombres de las funciones auxiliares de los tests (`colaDeAvisosCon`, `maestrosDeHorizon`, `sondeoConLaCola`, `sondeoConHorizon`, `avisoParaElCupo`, `enviarEmergenciaDesde`) no existen hoy en `tests/`: no renombrarlas ni reutilizar nombres de otros archivos (en Pest son globales).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos revisiones con el molde que ya trae Spatie Health, un lector de la cola y un contador en caché; el envío y el antirrebote ya los resuelve el avisador existente, y no aparece ninguna variante nueva que justifique nombrar un patrón.

## Tarea 1

**Medir la espera de la cola `avisos` y volverla revisión de salud.**

Archivos:

- Nuevo: `tests/Feature/AlertasTecnicas/VigilanciaDeAvisosTest.php`
- Nuevo: `app/Support/Salud/VigilanciaDeAvisos.php`
- Nuevo: `app/Support/Salud/EsperaDeAvisosCheck.php`
- Modificar: `config/alertas-tecnicas.php`, `app/Providers/AppServiceProvider.php`, `.env.example`

Reglas: sólo se lee la fecha del primer trabajo; el mensaje lleva conteo y segundos, nada del trabajo. Sin estado estático. «No aplica» es `ok()`, nunca `skipped`. Si Redis no contesta, la lectura es `sin_dato` (aviso), nunca «bien». Con `queue.default` distinto de `redis` no aplica y no se consulta nada (así la revisión no depende de Redis en las pruebas ajenas).

Paso 1 — el test, completo (`tests/Feature/AlertasTecnicas/VigilanciaDeAvisosTest.php`):

```php
<?php

declare(strict_types=1);

use App\Support\AlertasTecnicas\Avisador;
use App\Support\AlertasTecnicas\MensajeDeAlerta;
use App\Support\Salud\EsperaDeAvisosCheck;
use App\Support\Salud\VigilanciaDeAvisos;
use Carbon\CarbonImmutable;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Queue\RedisQueue;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\Redis;
use Laravel\Horizon\Contracts\MasterSupervisorRepository;
use Spatie\Health\Enums\Status;
use Spatie\Health\Facades\Health;

uses(RefreshDatabase::class);

/*
 * Un pánico o una denuncia nueva viajan por la cola `avisos`. Si esa cola se
 * queda parada -Horizon en pausa, el supervisor muerto, los workers ocupados-
 * la central se ve igual que en una noche tranquila. `ColaDeAvisosCheck` mira
 * el latido (5 minutos) y `HorizonCheck` si Horizon corre; ninguna mide cuánto
 * lleva esperando un aviso que ya está listo.
 */
beforeEach(function () {
    Cache::flush();
    $this->travelTo(CarbonImmutable::parse('2026-11-18 10:00:30'));

    config()->set('queue.default', 'redis');
    config()->set('alertas-tecnicas.avisos.espera_segundos', 30);
    config()->set('alertas-tecnicas.canales', []);
    config()->set('alertas-tecnicas.avisador.confirmaciones', 2);
});

/**
 * La cola `avisos` con `$pendientes` trabajos listos; el primero se encoló
 * hace `$segundos`. Sin Redis: se reemplaza la conexión por un doble.
 */
function colaDeAvisosCon(int $pendientes, ?int $segundos): void
{
    $cola = Mockery::mock(RedisQueue::class);
    $cola->shouldReceive('pendingSize')->with('avisos')->andReturn($pendientes);
    $cola->shouldReceive('creationTimeOfOldestPendingJob')->with('avisos')
        ->andReturn($segundos === null ? null : now()->subSeconds($segundos)->getTimestamp());

    Queue::shouldReceive('connection')->with('redis')->andReturn($cola);
}

/**
 * @param  list<string>  $estados  el `status` de cada maestro de Horizon
 */
function maestrosDeHorizon(array $estados): void
{
    $repositorio = Mockery::mock(MasterSupervisorRepository::class);
    $repositorio->shouldReceive('all')->andReturn(array_map(
        fn (string $estado): object => (object) ['name' => 'maestro-de-prueba', 'status' => $estado],
        $estados,
    ));

    app()->instance(MasterSupervisorRepository::class, $repositorio);
}

it('con la cola vacía no hay espera', function () {
    colaDeAvisosCon(0, null);

    $lectura = app(VigilanciaDeAvisos::class)->espera();

    expect($lectura)->toBe(['estado' => 'bien', 'pendientes' => 0, 'espera_segundos' => 0, 'limite_segundos' => 30])
        ->and(EsperaDeAvisosCheck::new()->run()->status)->toBe(Status::ok());
});

it('un aviso que espera menos del límite está bien', function () {
    colaDeAvisosCon(1, 29);

    $resultado = EsperaDeAvisosCheck::new()->run();

    expect($resultado->status)->toBe(Status::ok())
        ->and($resultado->meta)->toBe(['pendientes' => 1, 'espera_segundos' => 29, 'limite_segundos' => 30]);
});

it('un aviso que lleva el límite o más esperando es falla, con conteo y segundos', function () {
    colaDeAvisosCon(3, 45);

    $resultado = EsperaDeAvisosCheck::new()->run();

    expect($resultado->status)->toBe(Status::failed())
        ->and($resultado->getNotificationMessage())->toContain('3 en espera')
        ->and($resultado->getNotificationMessage())->toContain('45 s')
        ->and($resultado->getNotificationMessage())->toContain('30 s');
});

it('justo en el límite ya es falla', function () {
    colaDeAvisosCon(1, 30);

    expect(EsperaDeAvisosCheck::new()->run()->status)->toBe(Status::failed());
});

it('el límite se lee de la configuración', function () {
    config()->set('alertas-tecnicas.avisos.espera_segundos', 120);
    colaDeAvisosCon(1, 45);

    expect(EsperaDeAvisosCheck::new()->run()->status)->toBe(Status::ok())
        ->and(VigilanciaDeAvisos::limiteEnSegundos())->toBe(120);
});

it('si Redis no contesta no se inventa un «bien»: queda sin dato y en aviso', function () {
    Queue::shouldReceive('connection')->with('redis')->andThrow(new RuntimeException('sin Redis'));

    $resultado = EsperaDeAvisosCheck::new()->run();

    expect(app(VigilanciaDeAvisos::class)->espera()['estado'])->toBe('sin_dato')
        ->and($resultado->status)->toBe(Status::warning())
        ->and($resultado->getNotificationMessage())->not->toContain('sin Redis');
});

it('con la cola fuera de Redis no aplica y no se consulta nada', function () {
    config()->set('queue.default', 'sync');
    Queue::shouldReceive('connection')->never();

    $resultado = EsperaDeAvisosCheck::new()->run();

    expect($resultado->status)->toBe(Status::ok())
        ->and($resultado->getShortSummary())->toBe('no aplica: la cola no va por Redis');
});

it('Horizon sin maestro es «caído», en pausa es «en pausa» y corriendo está bien', function () {
    $vigilancia = app(VigilanciaDeAvisos::class);

    maestrosDeHorizon([]);
    expect($vigilancia->horizon())->toBe('horizon_caido');

    maestrosDeHorizon(['paused']);
    expect($vigilancia->horizon())->toBe('horizon_en_pausa');

    maestrosDeHorizon(['running']);
    expect($vigilancia->horizon())->toBe('bien');
});

it('la lectura completa dice primero lo de Horizon y conserva los números', function () {
    colaDeAvisosCon(2, 50);
    maestrosDeHorizon(['paused']);

    expect(app(VigilanciaDeAvisos::class)->revisar())
        ->toBe(['estado' => 'horizon_en_pausa', 'pendientes' => 2, 'espera_segundos' => 50, 'limite_segundos' => 30]);

    maestrosDeHorizon(['running']);

    expect(app(VigilanciaDeAvisos::class)->revisar()['estado'])->toBe('espera');
});

it('la espera sostenida avisa UNA vez al abrir y UNA al normalizarse', function () {
    colaDeAvisosCon(4, 90);

    $avisador = app(Avisador::class);
    $emitidos = [];

    foreach (range(1, 4) as $i) {
        $resultado = EsperaDeAvisosCheck::new()->run();
        $emitidos = [...$emitidos, ...$avisador->procesar([
            ['nombre' => 'EsperaDeAvisos', 'estado' => (string) $resultado->status->value, 'resumen' => $resultado->getNotificationMessage()],
        ])];
    }

    expect($emitidos)->toHaveCount(1)
        ->and($emitidos[0]->tipo)->toBe(MensajeDeAlerta::ABIERTA)
        ->and($emitidos[0]->texto())->toContain('EsperaDeAvisos')
        ->and(Avisador::abiertas())->toBe(['EsperaDeAvisos' => 2])
        ->and(Avisador::frasesParaLaSala())->toBe(['Los avisos están saliendo con retraso. Mira la lista de incidentes sin esperar el aviso.']);
});

it('la revisión queda registrada con su nombre y no guarda estado estático', function () {
    $revision = Health::registeredChecks()->first(fn ($una) => $una instanceof EsperaDeAvisosCheck);

    expect($revision)->not->toBeNull()
        ->and($revision->getName())->toBe('EsperaDeAvisos');

    foreach ([EsperaDeAvisosCheck::class, VigilanciaDeAvisos::class] as $clase) {
        $estaticasPropias = array_filter(
            (new ReflectionClass($clase))->getProperties(),
            fn (ReflectionProperty $propiedad): bool => $propiedad->isStatic() && $propiedad->getDeclaringClass()->getName() === $clase,
        );

        expect($estaticasPropias)->toBe([]);
    }
});

/*
 * Contra un Redis de verdad: que el trabajo que encola Horizon traiga la
 * fecha que se lee. El CI lo levanta (redis:7) y el arnés local también; sin
 * Redis alcanzable se marca omitido a la vista, nunca pasa en silencio.
 */
it('en Redis: un trabajo real encolado en `avisos` se mide desde que se encoló', function () {
    try {
        Redis::connection((string) config('queue.connections.redis.connection'))->ping();
    } catch (Throwable $sinRedis) {
        $this->markTestSkipped('Sin Redis alcanzable ('.$sinRedis::class.'): este candado corre en el CI y en el arnés local.');
    }

    $cola = Queue::connection('redis');
    \assert($cola instanceof RedisQueue);

    $llaves = ['queues:avisos', 'queues:avisos:notify', 'queues:avisos:delayed', 'queues:avisos:reserved'];
    $cola->getConnection()->del(...$llaves);

    try {
        expect(app(VigilanciaDeAvisos::class)->espera()['estado'])->toBe('bien');

        $cola->push(fn () => null, '', 'avisos');

        $this->travel(20)->seconds();
        $cola->push(fn () => null, '', 'avisos');

        expect(app(VigilanciaDeAvisos::class)->espera())
            ->toBe(['estado' => 'bien', 'pendientes' => 2, 'espera_segundos' => 20, 'limite_segundos' => 30]);

        $this->travel(15)->seconds();

        expect(app(VigilanciaDeAvisos::class)->espera())
            ->toBe(['estado' => 'espera', 'pendientes' => 2, 'espera_segundos' => 35, 'limite_segundos' => 30])
            ->and(EsperaDeAvisosCheck::new()->run()->status)->toBe(Status::failed());
    } finally {
        $cola->getConnection()->del(...$llaves);
    }
});
```

Paso 2 — `app/Support/Salud/VigilanciaDeAvisos.php` (crear):

```php
<?php

declare(strict_types=1);

namespace App\Support\Salud;

use Carbon\CarbonImmutable;
use Illuminate\Queue\RedisQueue;
use Illuminate\Support\Facades\Queue;
use Laravel\Horizon\Contracts\MasterSupervisorRepository;
use Throwable;

/**
 * ¿Los avisos del CAD (pánico, denuncia nueva, escalamiento) están saliendo a
 * tiempo? Mira la cola `avisos` AHORA, sin depender del planificador.
 *
 * Dos lecturas, las dos contra Redis y las dos baratas:
 *  - `espera()`: cuántos trabajos hay listos y hace cuánto espera el primero
 *    (`createdAt` del trabajo en la cabeza de la lista). No cuenta los
 *    reservados (ya los tomó un worker) ni los diferidos (aún no les toca).
 *  - `horizon()`: si hay un maestro de Horizon y si está en pausa. Es el mismo
 *    dato que lee `HorizonCheck`, pero preguntado en el momento.
 *
 * Sólo se LEE la fecha de creación: el contenido del trabajo no se mira, no se
 * devuelve y no se registra (Ley 21.719).
 *
 * Sin estado: bajo Octane se resuelve en cada petición.
 */
final class VigilanciaDeAvisos
{
    public const BIEN = 'bien';

    public const NO_APLICA = 'no_aplica';

    public const ESPERA = 'espera';

    public const HORIZON_CAIDO = 'horizon_caido';

    public const HORIZON_EN_PAUSA = 'horizon_en_pausa';

    public const SIN_DATO = 'sin_dato';

    public static function cola(): string
    {
        return (string) config('alertas-tecnicas.avisos.cola', 'avisos');
    }

    public static function limiteEnSegundos(): int
    {
        return max(1, (int) config('alertas-tecnicas.avisos.espera_segundos', 30));
    }

    /**
     * Todo junto, para el sondeo: lo primero que esté mal, en orden de gravedad.
     *
     * @return array{estado: string, pendientes: int|null, espera_segundos: int|null, limite_segundos: int}
     */
    public function revisar(): array
    {
        $espera = $this->espera();

        if ($espera['estado'] === self::NO_APLICA) {
            return $espera;
        }

        $horizon = $this->horizon();

        if ($horizon !== self::BIEN) {
            return [...$espera, 'estado' => $horizon];
        }

        return $espera;
    }

    /**
     * @return array{estado: string, pendientes: int|null, espera_segundos: int|null, limite_segundos: int}
     */
    public function espera(): array
    {
        $limite = self::limiteEnSegundos();
        $sinDato = ['estado' => self::SIN_DATO, 'pendientes' => null, 'espera_segundos' => null, 'limite_segundos' => $limite];

        // Con la cola en `sync` (pruebas, un entorno local sin Redis) los
        // avisos salen en la misma petición: no hay espera que medir.
        if (config('queue.default') !== 'redis') {
            return [...$sinDato, 'estado' => self::NO_APLICA];
        }

        try {
            $conexion = Queue::connection('redis');

            if (! $conexion instanceof RedisQueue) {
                return $sinDato;
            }

            $pendientes = (int) $conexion->pendingSize(self::cola());
            $creado = $conexion->creationTimeOfOldestPendingJob(self::cola());
        } catch (Throwable) {
            return $sinDato;
        }

        $segundos = is_numeric($creado)
            ? max(0, CarbonImmutable::now()->getTimestamp() - (int) $creado)
            : 0;

        return [
            'estado' => $pendientes > 0 && $segundos >= $limite ? self::ESPERA : self::BIEN,
            'pendientes' => $pendientes,
            'espera_segundos' => $pendientes > 0 ? $segundos : 0,
            'limite_segundos' => $limite,
        ];
    }

    public function horizon(): string
    {
        try {
            $maestros = app(MasterSupervisorRepository::class)->all();
        } catch (Throwable) {
            return self::SIN_DATO;
        }

        if ($maestros === []) {
            return self::HORIZON_CAIDO;
        }

        foreach ($maestros as $maestro) {
            if (($maestro->status ?? null) === 'paused') {
                return self::HORIZON_EN_PAUSA;
            }
        }

        return self::BIEN;
    }
}
```

Paso 3 — `app/Support/Salud/EsperaDeAvisosCheck.php` (crear):

```php
<?php

declare(strict_types=1);

namespace App\Support\Salud;

use Spatie\Health\Checks\Check;
use Spatie\Health\Checks\Result;

/**
 * ¿Hay avisos del CAD esperando en la cola más de lo tolerable?
 *
 * `ColaDeAvisosCheck` mira el latido del worker (5 min) y los fallidos;
 * `HorizonCheck`, si Horizon corre o está en pausa. Ninguna mide lo que le
 * importa a la sala: un pánico encolado hace más de 30 s que nadie tomó.
 *
 * Sólo cuenta y mide tiempo: el mensaje no lleva nada del trabajo.
 *
 * Sin estado: bajo Octane la instancia vive en el singleton de `Health`.
 */
class EsperaDeAvisosCheck extends Check
{
    public function run(): Result
    {
        $lectura = app(VigilanciaDeAvisos::class)->espera();
        $resultado = Result::make();

        if ($lectura['estado'] === VigilanciaDeAvisos::NO_APLICA) {
            // `ok`, no `skipped`: spatie/laravel-health trata `skipped` como falla.
            return $resultado->shortSummary('no aplica: la cola no va por Redis')->ok();
        }

        if ($lectura['estado'] === VigilanciaDeAvisos::SIN_DATO) {
            return $resultado->shortSummary('sin dato')->warning('No se pudo medir la espera de la cola de avisos.');
        }

        $pendientes = (int) $lectura['pendientes'];
        $segundos = (int) $lectura['espera_segundos'];
        $limite = $lectura['limite_segundos'];

        $resultado->meta(['pendientes' => $pendientes, 'espera_segundos' => $segundos, 'limite_segundos' => $limite]);

        if ($lectura['estado'] === VigilanciaDeAvisos::ESPERA) {
            return $resultado
                ->shortSummary("{$pendientes} en espera, {$segundos} s")
                ->failed("La cola de avisos tiene {$pendientes} en espera y el más antiguo lleva {$segundos} s (límite {$limite} s): los avisos están llegando tarde.");
        }

        return $resultado->shortSummary($pendientes === 0 ? 'sin espera' : "{$pendientes} en espera, {$segundos} s")->ok();
    }
}
```

Paso 4 — `config/alertas-tecnicas.php`: inmediatamente ANTES de la clave `'avisador' => [`, agregar:

```php
    /*
     * La cola `avisos` (pánico, denuncia nueva, escalamiento): cuántos segundos
     * puede esperar un aviso listo antes de que sea una falla. Lo leen la
     * revisión `EsperaDeAvisos` y el sondeo `GET /salud/avisos`.
     */
    'avisos' => [
        'cola' => 'avisos',
        'espera_segundos' => VariableDeEntorno::entero(env('ALERTAS_TECNICAS_AVISOS_ESPERA_SEG'), 30),
    ],

```

y en `'frases_para_la_sala'`, antes de la línea `'ReverbVivo' => ...`:

```php
        'EsperaDeAvisos' => 'Los avisos están saliendo con retraso. Mira la lista de incidentes sin esperar el aviso.',
```

Paso 5 — `app/Providers/AppServiceProvider.php`: `use App\Support\Salud\EsperaDeAvisosCheck;` (en orden alfabético, después de `DestinatarioDeAlertasCheck`) y, dentro de `Health::clearChecks()->checks([...])`, después de `ColaDeAvisosCheck::new()->label('Cola de avisos entregando'),`:

```php

            // Un aviso listo que nadie toma hace más de 30 s (configurable).
            EsperaDeAvisosCheck::new()->label('Avisos esperando en la cola'),
```

Paso 6 — `.env.example`: en el bloque «Alertas tecnicas», inmediatamente ANTES de la línea `# Canal de mensajeria: APAGADO y sin implementacion. No encender.`, agregar (comentada: declarada y vacía pisaría el valor por omisión):

```bash
# Segundos que un aviso listo puede esperar en la cola `avisos` antes de ser
# falla (revision EsperaDeAvisos y sondeo GET /salud/avisos).
# ALERTAS_TECNICAS_AVISOS_ESPERA_SEG=30
```

Verificación:

```bash
bash "$S/verificar.sh" vigilancia-de-avisos 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/VigilanciaDeAvisosTest.php'
bash "$S/verificar.sh" vigilancia-de-avisos 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/VigilanciaDeAvisosTest.php'
bash "$S/verificar.sh" vigilancia-de-avisos 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/SaludComprobadaTest.php tests/Feature/AlertasTecnicas/AlertasEnElPanelTest.php tests/Feature/AlertasTecnicas/AvisadorTest.php tests/Feature/AlertasTecnicas/ReverbYColaCheckTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Feature/SaludDelSistemaTest.php tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" vigilancia-de-avisos 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Salud/VigilanciaDeAvisos.php app/Support/Salud/EsperaDeAvisosCheck.php app/Providers/AppServiceProvider.php config/alertas-tecnicas.php'
bash "$S/verificar.sh" vigilancia-de-avisos 1 './vendor/bin/pint --test app/Support/Salud config/alertas-tecnicas.php app/Providers/AppServiceProvider.php tests/Feature/AlertasTecnicas/VigilanciaDeAvisosTest.php'
```

Esperado: el `--rojo` falla (las clases no existen); los demás `exit=0`.

Commit: `feat(alertas): mide la espera de la cola de avisos y la revisa cada minuto`

(rutas: los tres archivos nuevos, `config/alertas-tecnicas.php`, `app/Providers/AppServiceProvider.php`, `.env.example`)

## Tarea 2

**`GET /salud/avisos`: el punto que consulta un sondeo externo.**

Archivos:

- Nuevo: `tests/Feature/SaludDeAvisosTest.php`
- Nuevo: `app/Http/Controllers/SaludDeAvisosController.php`
- Modificar: `app/Http/Middleware/ExigirTokenDeSalud.php`, `bootstrap/app.php`, `config/alertas-tecnicas.php`, `.env.example`

Reglas: se calcula en el momento (no lee la foto de Spatie Health). 200 sólo con `bien` o `no_aplica`; todo lo demás, 503. El cuerpo son exactamente cuatro claves (`estado`, `pendientes`, `espera_segundos`, `limite_segundos`): ni mensajes de excepción, ni hosts, ni nada del trabajo. Sin sesión ni cookies (no va en el grupo `web`). Falla cerrado: 404 sin secreto, con secreto incorrecto, con el de `/salud` o con uno configurado de menos de 32 caracteres. `/salud` y `/up` no cambian de comportamiento.

Paso 1 — el test, completo (`tests/Feature/SaludDeAvisosTest.php`):

```php
<?php

declare(strict_types=1);

use App\Http\Middleware\ExigirTokenDeSalud;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Queue\RedisQueue;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Queue;
use Illuminate\Support\Facades\Route;
use Laravel\Horizon\Contracts\MasterSupervisorRepository;

uses(RefreshDatabase::class);

/*
 * `GET /salud/avisos`: lo que un sondeo EXTERNO consulta una vez por minuto
 * para saber si los avisos del CAD están saliendo. Se calcula en el momento y
 * en el contenedor web: si el contenedor del worker muere, tampoco corre
 * `health:check` y la foto de `/salud` queda vieja.
 *
 * Con secreto propio (no el de `/salud`), cerrado por omisión y sin un solo
 * dato de los trabajos ni de personas.
 */
const TOKEN_DEL_SONDEO = 'sondeo-de-prueba-0123456789-abcdefghij-0123456789';

beforeEach(function () {
    Cache::flush();

    config()->set('queue.default', 'redis');
    config()->set('alertas-tecnicas.sondeo.token', TOKEN_DEL_SONDEO);
    config()->set('alertas-tecnicas.avisos.espera_segundos', 30);
    config()->set('health.secret_token', 'el-token-del-diagnostico-completo');
});

/**
 * @param  list<string>  $maestros  el `status` de cada maestro de Horizon
 */
function sondeoConLaCola(int $pendientes, ?int $segundos, array $maestros = ['running']): void
{
    $cola = Mockery::mock(RedisQueue::class);
    $cola->shouldReceive('pendingSize')->with('avisos')->andReturn($pendientes);
    $cola->shouldReceive('creationTimeOfOldestPendingJob')->with('avisos')
        ->andReturn($segundos === null ? null : now()->subSeconds($segundos)->getTimestamp());

    Queue::shouldReceive('connection')->with('redis')->andReturn($cola);

    sondeoConHorizon($maestros);
}

/**
 * @param  list<string>  $maestros
 */
function sondeoConHorizon(array $maestros): void
{
    $repositorio = Mockery::mock(MasterSupervisorRepository::class);
    $repositorio->shouldReceive('all')->andReturn(array_map(
        fn (string $estado): object => (object) ['name' => 'maestro-de-prueba', 'status' => $estado],
        $maestros,
    ));

    app()->instance(MasterSupervisorRepository::class, $repositorio);
}

it('sin token, con el token equivocado o con el de /salud, la ruta no existe', function (array $cabeceras) {
    sondeoConLaCola(0, null);

    $this->getJson('/salud/avisos', $cabeceras)->assertNotFound();
})->with([
    'sin token' => [[]],
    'token equivocado' => [['X-Secret-Token' => 'otro']],
    'el token del diagnóstico completo' => [['X-Secret-Token' => 'el-token-del-diagnostico-completo']],
]);

it('sin secreto configurado se cierra, no se abre', function (mixed $configurado) {
    config()->set('alertas-tecnicas.sondeo.token', $configurado);
    sondeoConLaCola(0, null);

    $this->getJson('/salud/avisos', ['X-Secret-Token' => (string) $configurado])->assertNotFound();
})->with([
    'nulo' => [null],
    'vacío' => [''],
    'corto (menos de 32)' => ['corto-pero-configurado'],
]);

it('el token del sondeo no abre el diagnóstico completo', function () {
    $this->getJson('/salud', ['X-Secret-Token' => TOKEN_DEL_SONDEO])->assertNotFound();
});

it('con los avisos saliendo responde 200 y sólo estado y números', function () {
    sondeoConLaCola(1, 4);

    $respuesta = $this->getJson('/salud/avisos', ['X-Secret-Token' => TOKEN_DEL_SONDEO]);

    $respuesta->assertOk()
        ->assertExactJson(['estado' => 'bien', 'pendientes' => 1, 'espera_segundos' => 4, 'limite_segundos' => 30])
        ->assertHeader('X-Content-Type-Options', 'nosniff');

    expect((string) $respuesta->headers->get('Cache-Control'))->toContain('no-store')
        ->and($respuesta->headers->getCookies())->toBe([]);
});

it('responde 503 cuando un aviso espera más del límite', function () {
    sondeoConLaCola(5, 31);

    $this->getJson('/salud/avisos', ['X-Secret-Token' => TOKEN_DEL_SONDEO])
        ->assertStatus(503)
        ->assertExactJson(['estado' => 'espera', 'pendientes' => 5, 'espera_segundos' => 31, 'limite_segundos' => 30]);
});

it('responde 503 con Horizon en pausa o caído, aunque la cola esté vacía', function (array $maestros, string $estado) {
    sondeoConLaCola(0, null, $maestros);

    $this->getJson('/salud/avisos', ['X-Secret-Token' => TOKEN_DEL_SONDEO])
        ->assertStatus(503)
        ->assertJsonPath('estado', $estado);
})->with([
    'en pausa' => [['paused'], 'horizon_en_pausa'],
    'caído' => [[], 'horizon_caido'],
]);

it('responde 503 si no puede leer la cola: sin dato no es «bien»', function () {
    Queue::shouldReceive('connection')->with('redis')->andThrow(new RuntimeException('host-interno:6379 sin respuesta'));
    sondeoConHorizon(['running']);

    $respuesta = $this->getJson('/salud/avisos', ['X-Secret-Token' => TOKEN_DEL_SONDEO]);

    $respuesta->assertStatus(503)->assertJsonPath('estado', 'sin_dato');

    expect((string) $respuesta->getContent())->not->toContain('host-interno');
});

it('la ruta lleva cabeceras, tope y secreto propio, y no abre sesión', function () {
    $ruta = Route::getRoutes()->getByName('salud.avisos');

    expect($ruta)->not->toBeNull();

    $middleware = $ruta->gatherMiddleware();

    expect($middleware)->toContain(ExigirTokenDeSalud::class.':alertas-tecnicas.sondeo.token,32')
        ->toContain('throttle:30,1')
        ->not->toContain('web');
});

it('el tope corta la fuerza bruta del token', function () {
    foreach (range(1, 30) as $i) {
        $this->getJson('/salud/avisos', ['X-Secret-Token' => 'intento-'.$i])->assertNotFound();
    }

    $this->getJson('/salud/avisos', ['X-Secret-Token' => 'intento-31'])->assertStatus(429);
});

it('/salud y /up siguen como estaban', function () {
    $this->getJson('/salud', ['X-Secret-Token' => 'el-token-del-diagnostico-completo'])->assertSuccessful();
    $this->get('/up')->assertNoContent();
});
```

Paso 2 — `app/Http/Controllers/SaludDeAvisosController.php` (crear):

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers;

use App\Support\Salud\VigilanciaDeAvisos;
use Illuminate\Http\JsonResponse;

/**
 * `GET /salud/avisos`: lo que consulta un sondeo externo una vez por minuto.
 *
 * Se calcula en el momento y en el contenedor web: el planificador y Horizon
 * viven en OTRO contenedor (`worker`), y si ese contenedor muere tampoco corre
 * `health:check`, así que la foto guardada que sirve `/salud` no sirve para
 * esto.
 *
 * 200 = los avisos están saliendo; 503 = no. El cuerpo lleva un estado y tres
 * números: nada de los trabajos, nada de personas.
 */
class SaludDeAvisosController extends Controller
{
    public function __invoke(VigilanciaDeAvisos $vigilancia): JsonResponse
    {
        $lectura = $vigilancia->revisar();

        $bien = in_array($lectura['estado'], [VigilanciaDeAvisos::BIEN, VigilanciaDeAvisos::NO_APLICA], true);

        return response()
            ->json($lectura, $bien ? 200 : 503)
            ->header('Cache-Control', 'private, no-store');
    }
}
```

Paso 3 — `app/Http/Middleware/ExigirTokenDeSalud.php`: reemplazar la firma de `handle()` y su primer bloque (hoy `:42-49`) por lo siguiente; el resto del método (la comparación con `hash_equals` y el `return`) queda igual:

```php
    /**
     * `$clave` y `$largoMinimo` llegan como parámetros del middleware
     * (`ExigirTokenDeSalud::class.':alertas-tecnicas.sondeo.token,32'`): otra
     * ruta de salud puede tener SU secreto, sin compartir el de `/salud`. Sin
     * parámetros se comporta como siempre.
     */
    public function handle(Request $peticion, Closure $siguiente, string $clave = 'health.secret_token', string $largoMinimo = '1'): Response
    {
        $esperado = config($clave);

        // Sin secreto configurado -o más corto que lo exigido- NO se abre: se
        // cierra. Ver el docblock.
        if (! is_string($esperado) || $esperado === '' || strlen($esperado) < max(1, (int) $largoMinimo)) {
            abort(404);
        }
```

Paso 4 — `bootstrap/app.php`: agregar `use App\Http\Controllers\SaludDeAvisosController;` (primera línea de los `use`, antes de `use App\Http\Middleware\CabecerasDeEndurecimiento;`) e, inmediatamente después de `])->get('/salud', HealthCheckJsonResultsController::class);`:

```php

            /*
             * El sondeo de la cola de avisos, para un monitor EXTERNO. Mismas
             * cabeceras y mismo tope que `/salud`, pero con su propio secreto
             * (mínimo 32 caracteres): quien sondea desde afuera no recibe la
             * llave del diagnóstico completo. Se calcula en el momento (ver
             * SaludDeAvisosController).
             */
            Route::middleware([
                CabecerasDeEndurecimiento::class,
                NoncePorPeticion::class,
                AddCspHeaders::class,
                'throttle:30,1',
                ExigirTokenDeSalud::class.':alertas-tecnicas.sondeo.token,32',
            ])->get('/salud/avisos', SaludDeAvisosController::class)->name('salud.avisos');
```

Paso 5 — `config/alertas-tecnicas.php`: después del bloque `'avisos' => [...]` de la Tarea 1 y antes de `'avisador' => [`:

```php
    /*
     * El secreto del sondeo externo (`GET /salud/avisos`, cabecera
     * X-Secret-Token). Propio y distinto del de `/salud`: quien sondea desde
     * afuera no necesita poder leer el diagnóstico completo. Vacío o de menos
     * de 32 caracteres = la ruta responde 404.
     */
    'sondeo' => [
        'token' => (string) env('ALERTAS_TECNICAS_SONDEO_TOKEN', ''),
    ],

```

Paso 6 — `.env.example`: después de la línea `# ALERTAS_TECNICAS_AVISOS_ESPERA_SEG=30` de la Tarea 1:

```bash
# Secreto del sondeo externo `GET /salud/avisos` (cabecera X-Secret-Token).
# Propio: NO reutilizar HEALTH_SECRET_TOKEN. Sin el, o con menos de 32
# caracteres, la ruta responde 404. Generarlo con: openssl rand -hex 32
# ALERTAS_TECNICAS_SONDEO_TOKEN=
```

Verificación:

```bash
bash "$S/verificar.sh" vigilancia-de-avisos 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/SaludDeAvisosTest.php'
bash "$S/verificar.sh" vigilancia-de-avisos 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/SaludDeAvisosTest.php'
bash "$S/verificar.sh" vigilancia-de-avisos 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EndpointDeSaludTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Feature/Consola/LimitadorDeLaConsolaSobreviveALaCacheDeRutasTest.php tests/Feature/InertiaVaSoloDondeCorrespondeTest.php tests/Feature/ConfiguracionDeProduccionTest.php tests/Feature/LimitadoresSinLlaveRepetidaTest.php'
bash "$S/verificar.sh" vigilancia-de-avisos 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/SaludDeAvisosController.php app/Http/Middleware/ExigirTokenDeSalud.php config/alertas-tecnicas.php'
bash "$S/verificar.sh" vigilancia-de-avisos 2 './vendor/bin/pint --test app/Http/Controllers/SaludDeAvisosController.php app/Http/Middleware/ExigirTokenDeSalud.php bootstrap/app.php config/alertas-tecnicas.php tests/Feature/SaludDeAvisosTest.php'
```

Commit: `feat(salud): agrega el sondeo de la cola de avisos con secreto propio`

(rutas: los dos archivos nuevos, `app/Http/Middleware/ExigirTokenDeSalud.php`, `bootstrap/app.php`, `config/alertas-tecnicas.php`, `.env.example`)

## Tarea 3

**Alerta técnica, con antirrebote, cuando el botón «Emergencia» agota su cupo global.**

Archivos:

- Nuevo: `tests/Feature/AlertasTecnicas/CupoDeEmergenciaTest.php`
- Nuevo: `app/Support/AlertasTecnicas/CupoDeEmergenciaAgotado.php`
- Nuevo: `app/Support/Salud/CupoDeEmergenciaCheck.php`
- Modificar: `app/Http/Controllers/EmergenciaCiudadanaController.php`, `app/Providers/AppServiceProvider.php`, `config/alertas-tecnicas.php`

Reglas: sólo cuenta el cupo GLOBAL; el cupo por conexión y el interruptor apagado siguen pasando por `saturado()` y no cuentan. Lo que recibe el vecino no cambia en nada (mismo 429, mismo cuerpo, mismas cabeceras). El contador no recibe la petición: ni IP, ni huella, ni coordenadas, ni teléfono. Nunca lanza. No se cambia el orden de los límites, sus llaves ni sus cupos (`LimitadoresSinLlaveRepetidaTest` y `EmergenciaCiudadanaTest` siguen verdes).

Paso 1 — el test, completo (`tests/Feature/AlertasTecnicas/CupoDeEmergenciaTest.php`):

```php
<?php

declare(strict_types=1);

use App\Http\Requests\EnviarEmergenciaRequest;
use App\Models\Incidente;
use App\Support\AlertasTecnicas\Avisador;
use App\Support\AlertasTecnicas\CupoDeEmergenciaAgotado;
use App\Support\AlertasTecnicas\MensajeDeAlerta;
use App\Support\Salud\CupoDeEmergenciaCheck;
use Carbon\CarbonImmutable;
use Database\Seeders\TiposIncidenteSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Testing\TestResponse;
use Laravel\Pennant\Feature;
use Spatie\Health\Enums\Status;
use Spatie\Health\Facades\Health;

uses(RefreshDatabase::class);

/*
 * El botón «Emergencia» de la denuncia tiene un cupo global por minuto.
 * Agotado, el vecino siguiente recibe «llama al número»... y nadie de la
 * municipalidad se enteraba. Ahora cada rechazo por cupo GLOBAL se cuenta
 * (sólo se cuenta: nada de la petición) y una revisión lo vuelve alerta, con
 * el antirrebote del avisador: una al abrir, una al cerrar.
 */
beforeEach(function () {
    Cache::flush();
    $this->withoutVite();
    $this->seed(TiposIncidenteSeeder::class);
    $this->travelTo(CarbonImmutable::parse('2026-11-18 10:00:30'));

    config()->set('denuncia.emergencia.por_hora_por_ip', 50);
    config()->set('denuncia.emergencia.global_por_minuto', 2);
    config()->set('denuncia.emergencia.telefono', '1511');
    config()->set('alertas-tecnicas.emergencia.ventana_minutos', 5);
    config()->set('alertas-tecnicas.canales', []);
    config()->set('alertas-tecnicas.avisador.confirmaciones', 2);
});

/**
 * @return array<string, mixed>
 */
function avisoParaElCupo(): array
{
    return [
        'latitud' => -34.0672,
        'longitud' => -70.7271,
        'precision' => 35,
        'telefono' => null,
        'direccion' => null,
        'pagina_web' => '',
        'formulario_emitido_en' => EnviarEmergenciaRequest::testigoDeTiempo(now()->subSeconds(5)),
    ];
}

function enviarEmergenciaDesde(string $ip): TestResponse
{
    return test()->withServerVariables(['REMOTE_ADDR' => $ip])->postJson('/denuncia/emergencia', avisoParaElCupo());
}

it('agotado el cupo global, el rechazo queda contado y el vecino sigue recibiendo el teléfono', function () {
    enviarEmergenciaDesde('198.51.100.1')->assertOk();
    enviarEmergenciaDesde('198.51.100.2')->assertOk();

    expect(app(CupoDeEmergenciaAgotado::class)->enVentana())->toBe(0);

    $tercera = enviarEmergenciaDesde('198.51.100.3');

    $tercera->assertStatus(429)->assertJsonPath('telefono', '1511');

    expect($tercera->json('message'))->toContain('1511')
        ->and(app(CupoDeEmergenciaAgotado::class)->enVentana())->toBe(1);

    enviarEmergenciaDesde('198.51.100.4')->assertStatus(429);

    expect(app(CupoDeEmergenciaAgotado::class)->enVentana())->toBe(2);
});

it('el cupo por conexión agotado NO cuenta: es una sola conexión, no la comuna', function () {
    config()->set('denuncia.emergencia.por_hora_por_ip', 1);
    config()->set('denuncia.emergencia.global_por_minuto', 200);

    enviarEmergenciaDesde('198.51.100.1')->assertOk();
    enviarEmergenciaDesde('198.51.100.1')->assertStatus(429);
    enviarEmergenciaDesde('198.51.100.1')->assertStatus(429);

    expect(app(CupoDeEmergenciaAgotado::class)->enVentana())->toBe(0)
        ->and(CupoDeEmergenciaCheck::new()->run()->status)->toBe(Status::ok());
});

it('el interruptor apagado tampoco cuenta, y la revisión dice que no aplica', function () {
    config()->set('denuncia.emergencia.global_por_minuto', 200);
    Feature::deactivate('boton-de-emergencia');

    enviarEmergenciaDesde('198.51.100.1')->assertStatus(429);

    expect(app(CupoDeEmergenciaAgotado::class)->enVentana())->toBe(0)
        ->and(Incidente::count())->toBe(0);

    // Aunque quedaran rechazos contados de antes de apagarlo.
    app(CupoDeEmergenciaAgotado::class)->registrar();

    $resultado = CupoDeEmergenciaCheck::new()->run();

    expect($resultado->status)->toBe(Status::ok())
        ->and($resultado->getShortSummary())->toBe('no aplica: botón apagado');
});

it('un rechazo en la ventana ya es falla, con el conteo y sin nada de la petición', function () {
    enviarEmergenciaDesde('198.51.100.1')->assertOk();
    enviarEmergenciaDesde('198.51.100.2')->assertOk();
    enviarEmergenciaDesde('198.51.100.3')->assertStatus(429);

    $resultado = CupoDeEmergenciaCheck::new()->run();
    $todo = $resultado->getNotificationMessage().' '.$resultado->getShortSummary().' '.json_encode($resultado->meta);

    expect($resultado->status)->toBe(Status::failed())
        ->and($resultado->getNotificationMessage())->toContain('1 avisos rechazados')
        ->and($todo)->not->toContain('198.51.100')
        ->not->toContain('34.0672')
        ->not->toContain('70.7271')
        ->and(MensajeDeAlerta::sanear($resultado->getNotificationMessage()))->toBe($resultado->getNotificationMessage());
});

it('pasada la ventana vuelve a estar bien, y la llave vence sola', function () {
    $clave = CupoDeEmergenciaAgotado::clave(CarbonImmutable::now());

    foreach (range(1, 40) as $i) {
        app(CupoDeEmergenciaAgotado::class)->registrar();
    }

    expect((int) Cache::get($clave))->toBe(40)
        ->and($clave)->toMatch('/^alertas-tecnicas:cupo-emergencia:\d{12}$/')
        ->and(CupoDeEmergenciaCheck::new()->run()->status)->toBe(Status::failed());

    $this->travel(5)->minutes();

    expect(CupoDeEmergenciaCheck::new()->run()->status)->toBe(Status::ok());

    $this->travel(3)->minutes();

    expect(Cache::has($clave))->toBeFalse();
});

it('antirrebote: cuarenta rechazos dan UNA alerta al abrir y UNA al cerrar', function () {
    foreach (range(1, 40) as $i) {
        app(CupoDeEmergenciaAgotado::class)->registrar();
    }

    $avisador = app(Avisador::class);
    $corrida = function () use ($avisador): array {
        $resultado = CupoDeEmergenciaCheck::new()->run();

        return $avisador->procesar([
            ['nombre' => 'CupoDeEmergencia', 'estado' => (string) $resultado->status->value, 'resumen' => $resultado->getNotificationMessage()],
        ]);
    };

    $emitidos = [];

    // Una corrida por minuto mientras dura la ventana, con rechazos nuevos entremedio.
    foreach (range(1, 4) as $i) {
        $emitidos = [...$emitidos, ...$corrida()];
        app(CupoDeEmergenciaAgotado::class)->registrar();
        $this->travel(1)->minutes();
    }

    expect($emitidos)->toHaveCount(1)
        ->and($emitidos[0]->tipo)->toBe(MensajeDeAlerta::ABIERTA)
        ->and($emitidos[0]->texto())->toContain('CupoDeEmergencia')
        ->and(Avisador::frasesParaLaSala())->toBe(['El botón de emergencia de la denuncia llegó a su tope y está rechazando avisos de vecinos.']);

    $this->travel(6)->minutes();

    $cierres = [];

    foreach (range(1, 3) as $i) {
        $cierres = [...$cierres, ...$corrida()];
        $this->travel(1)->minutes();
    }

    expect($cierres)->toHaveCount(1)
        ->and($cierres[0]->tipo)->toBe(MensajeDeAlerta::CERRADA)
        ->and(Avisador::abiertas())->toBe([]);
});

it('si la caché falla al contar, el vecino recibe igual «llama al número»', function () {
    Cache::shouldReceive('add')->andThrow(new RuntimeException('caché caída'));

    app(CupoDeEmergenciaAgotado::class)->registrar();

    expect(true)->toBeTrue();
});

it('la revisión queda registrada con su nombre y nada guarda estado estático', function () {
    $revision = Health::registeredChecks()->first(fn ($una) => $una instanceof CupoDeEmergenciaCheck);

    expect($revision)->not->toBeNull()
        ->and($revision->getName())->toBe('CupoDeEmergencia');

    foreach ([CupoDeEmergenciaCheck::class, CupoDeEmergenciaAgotado::class] as $clase) {
        $estaticasPropias = array_filter(
            (new ReflectionClass($clase))->getProperties(),
            fn (ReflectionProperty $propiedad): bool => $propiedad->isStatic() && $propiedad->getDeclaringClass()->getName() === $clase,
        );

        expect($estaticasPropias)->toBe([]);
    }
});
```

Paso 2 — `app/Support/AlertasTecnicas/CupoDeEmergenciaAgotado.php` (crear):

```php
<?php

declare(strict_types=1);

namespace App\Support\AlertasTecnicas;

use Carbon\CarbonImmutable;
use Carbon\CarbonInterface;
use Illuminate\Support\Facades\Cache;
use Throwable;

/**
 * Cuántos avisos del botón «Emergencia» de la denuncia se rechazaron porque se
 * agotó el cupo GLOBAL (no el de una conexión) en los últimos minutos.
 *
 * Mismo molde que `ContadorDeRespuestas`: una llave de caché por minuto, con
 * vencimiento. No entra nada de la petición: ni IP, ni huella, ni coordenadas,
 * ni teléfono. Sólo «hubo un rechazo en este minuto».
 *
 * Sin estado: bajo Octane se resuelve en cada petición.
 */
final class CupoDeEmergenciaAgotado
{
    public function registrar(): void
    {
        // Contar no puede romper la respuesta «llama al número».
        try {
            $clave = self::clave(CarbonImmutable::now());

            Cache::add($clave, 0, (self::ventanaEnMinutos() + 2) * 60);
            Cache::increment($clave);
        } catch (Throwable) {
            // Sin conteo. Nada más que hacer acá.
        }
    }

    public function enVentana(): int
    {
        $ahora = CarbonImmutable::now();
        $claves = [];

        for ($atras = 0; $atras < self::ventanaEnMinutos(); $atras++) {
            $claves[] = self::clave($ahora->subMinutes($atras));
        }

        try {
            $valores = Cache::many($claves);
        } catch (Throwable) {
            return 0;
        }

        $total = 0;

        foreach ($valores as $valor) {
            if (is_numeric($valor) && (int) $valor > 0) {
                $total += (int) $valor;
            }
        }

        return $total;
    }

    public static function clave(CarbonInterface $momento): string
    {
        // En UTC: el minuto no se repite ni se salta con el cambio de hora.
        return 'alertas-tecnicas:cupo-emergencia:'.CarbonImmutable::instance($momento)->utc()->format('YmdHi');
    }

    public static function ventanaEnMinutos(): int
    {
        return max(1, (int) config('alertas-tecnicas.emergencia.ventana_minutos', 5));
    }
}
```

Paso 3 — `app/Support/Salud/CupoDeEmergenciaCheck.php` (crear):

```php
<?php

declare(strict_types=1);

namespace App\Support\Salud;

use App\Http\Controllers\EmergenciaCiudadanaController;
use App\Support\AlertasTecnicas\CupoDeEmergenciaAgotado;
use Laravel\Pennant\Feature;
use Spatie\Health\Checks\Check;
use Spatie\Health\Checks\Result;

/**
 * ¿El botón «Emergencia» de la denuncia está rechazando avisos porque se agotó
 * su cupo global?
 *
 * Agotado el cupo, el vecino siguiente recibe «llama al número» y hasta ahora
 * nadie de la municipalidad se enteraba. Un solo rechazo en la ventana ya es
 * falla: o hay una emergencia masiva real o alguien está abusando del botón, y
 * las dos cosas las tiene que saber una persona.
 *
 * Con el interruptor `boton-de-emergencia` apagado no aplica: nadie está
 * perdiendo un aviso por el cupo, se rechazan todos a propósito.
 *
 * Sin estado: bajo Octane la instancia vive en el singleton de `Health`.
 */
class CupoDeEmergenciaCheck extends Check
{
    public function run(): Result
    {
        $resultado = Result::make();

        if (! Feature::active(EmergenciaCiudadanaController::INTERRUPTOR)) {
            return $resultado->shortSummary('no aplica: botón apagado')->ok();
        }

        $rechazos = app(CupoDeEmergenciaAgotado::class)->enVentana();
        $ventana = CupoDeEmergenciaAgotado::ventanaEnMinutos();

        $resultado->meta(['rechazos' => $rechazos, 'ventana_minutos' => $ventana]);

        if ($rechazos === 0) {
            return $resultado->shortSummary('sin rechazos')->ok();
        }

        return $resultado
            ->shortSummary("{$rechazos} rechazados")
            ->failed("El botón de emergencia de la denuncia agotó su cupo global: {$rechazos} avisos rechazados en los últimos {$ventana} min. Los vecinos están recibiendo «llama al número».");
    }
}
```

Paso 4 — `app/Http/Controllers/EmergenciaCiudadanaController.php`: `use App\Support\AlertasTecnicas\CupoDeEmergenciaAgotado;` (después de `use App\Services\Publico\RegistroDeDenunciaCiudadana;`) y, entre `saturado()` y `avisoDeSaturacion()`:

```php
    /**
     * Lo mismo que `saturado()`, pero sólo para el cupo GLOBAL: además deja
     * contado el rechazo para la alerta técnica (`CupoDeEmergenciaCheck`). El
     * cupo por conexión y el interruptor apagado NO pasan por acá.
     *
     * @param  array<string, mixed>  $cabeceras
     */
    public static function cupoGlobalAgotado(Request $request, array $cabeceras): Response
    {
        app(CupoDeEmergenciaAgotado::class)->registrar();

        return self::saturado($request, $cabeceras);
    }

```

Paso 5 — `app/Providers/AppServiceProvider.php`:

- en `RateLimiter::for('emergencia-ciudadana', ...)`, SÓLO en el límite global (el de `->by('emergencia-global')`), cambiar `->response($saturado),` por `->response(EmergenciaCiudadanaController::cupoGlobalAgotado(...)),`. El límite por conexión sigue con `$saturado`.
- `use App\Support\Salud\CupoDeEmergenciaCheck;` (después de `ColaDeAvisosCheck`) y, en la lista de revisiones, después de la entrada de `EsperaDeAvisosCheck` de la Tarea 1:

```php

            // El botón «Emergencia» rechazando avisos por cupo global agotado.
            CupoDeEmergenciaCheck::new()->label('Cupo del botón de emergencia'),
```

Paso 6 — `config/alertas-tecnicas.php`: después del bloque `'sondeo' => [...]` y antes de `'avisador' => [`:

```php
    /*
     * Rechazos del botón «Emergencia» por cupo global agotado. La ventana debe
     * ser mayor que `avisador.confirmaciones`: un solo minuto con rechazos
     * tiene que seguir a la vista las corridas que hacen falta para avisar.
     */
    'emergencia' => [
        'ventana_minutos' => 5,
    ],

```

y en `'frases_para_la_sala'`, después de la línea de `'EsperaDeAvisos'`:

```php
        'CupoDeEmergencia' => 'El botón de emergencia de la denuncia llegó a su tope y está rechazando avisos de vecinos.',
```

Verificación:

```bash
bash "$S/verificar.sh" vigilancia-de-avisos 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/CupoDeEmergenciaTest.php'
bash "$S/verificar.sh" vigilancia-de-avisos 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/CupoDeEmergenciaTest.php'
bash "$S/verificar.sh" vigilancia-de-avisos 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/EmergenciaCiudadanaTest.php tests/Feature/Publico/BotonDeEmergenciaApagableTest.php tests/Feature/Publico/RegistroDeEmergenciaTest.php tests/Feature/LimitadoresSinLlaveRepetidaTest.php tests/Feature/SaludComprobadaTest.php tests/Feature/AlertasTecnicas/AlertasEnElPanelTest.php tests/Feature/AlertasTecnicas/VigilanciaDeAvisosTest.php'
bash "$S/verificar.sh" vigilancia-de-avisos 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/AlertasTecnicas/CupoDeEmergenciaAgotado.php app/Support/Salud/CupoDeEmergenciaCheck.php app/Http/Controllers/EmergenciaCiudadanaController.php app/Providers/AppServiceProvider.php config/alertas-tecnicas.php'
bash "$S/verificar.sh" vigilancia-de-avisos 3 './vendor/bin/pint --test app/Support/AlertasTecnicas app/Support/Salud app/Http/Controllers/EmergenciaCiudadanaController.php app/Providers/AppServiceProvider.php config/alertas-tecnicas.php tests/Feature/AlertasTecnicas/CupoDeEmergenciaTest.php'
```

Commit: `feat(alertas): avisa cuando el botón de emergencia agota su cupo global`

(rutas: los tres archivos nuevos, `app/Http/Controllers/EmergenciaCiudadanaController.php`, `app/Providers/AppServiceProvider.php`, `config/alertas-tecnicas.php`)

## Tarea 4

**Documentación, runbook del sondeo externo y registro de cambios.**

Archivos:

- Nuevo: `tests/Feature/AlertasTecnicas/VigilanciaDocumentadaTest.php`
- Modificar: `docs/ALERTAS-TECNICAS.md`, `docs/DESPLIEGUE.md`, `CHANGELOG.md`

Reglas: sólo nombres de variables, nunca valores. No se escribe ningún host, casilla ni secreto real. El runbook dice con claridad lo que queda pendiente de decisión del dueño; no lo inventa.

Paso 1 — el test, completo (`tests/Feature/AlertasTecnicas/VigilanciaDocumentadaTest.php`):

```php
<?php

declare(strict_types=1);

/*
 * La vigilancia de la cola de avisos sólo sirve si quien opera sabe que
 * existe, cómo se abre el sondeo y qué sigue mudo. Este candado cuida que la
 * documentación no se quede atrás del código.
 */
it('la documentación explica el sondeo, sus estados, las variables y lo que queda mudo', function () {
    $documento = (string) file_get_contents(base_path('docs/ALERTAS-TECNICAS.md'));

    foreach ([
        'EsperaDeAvisos',
        'CupoDeEmergencia',
        '/salud/avisos',
        'ALERTAS_TECNICAS_AVISOS_ESPERA_SEG',
        'ALERTAS_TECNICAS_SONDEO_TOKEN',
        'horizon_en_pausa',
        'horizon_caido',
        'sin_dato',
        'boton-de-emergencia',
        'Qué queda mudo hoy',
        'HEALTH_TO_ADDRESS',
        'pendiente de decisión del dueño',
    ] as $esperado) {
        expect($documento)->toContain($esperado);
    }

    // Nombres de variables, nunca valores: ninguna línea asigna algo a una credencial.
    expect($documento)->not->toMatch('/^[A-Z_]*(TOKEN|SECRET|PASSWORD|CREDENCIAL)[A-Z_]*=\S+/m');
});

it('el despliegue, el ejemplo de entorno y el registro de cambios nombran el sondeo', function () {
    expect((string) file_get_contents(base_path('docs/DESPLIEGUE.md')))->toContain('/salud/avisos')
        ->and((string) file_get_contents(base_path('.env.example')))->toContain('# ALERTAS_TECNICAS_SONDEO_TOKEN=')
        ->toContain('# ALERTAS_TECNICAS_AVISOS_ESPERA_SEG=30')
        ->and((string) file_get_contents(base_path('CHANGELOG.md')))->toContain('/salud/avisos')
        ->toContain('CupoDeEmergencia');
});
```

Paso 2 — `docs/ALERTAS-TECNICAS.md`:

a) En la tabla «Qué se revisa», antes de la fila de `DestinatarioDeAlertas`, agregar estas dos filas:

```markdown
| `EsperaDeAvisos` | La cola `avisos` en Redis: cuántos trabajos hay listos y hace cuánto se encoló el primero (sólo la fecha; el contenido no se lee) | no se pudo medir | un aviso listo lleva 30 s o más sin que nadie lo tome |
| `CupoDeEmergencia` | Contador en caché de los avisos del botón «Emergencia» rechazados por cupo **global** agotado, ventana de 5 min (sólo el conteo). Con el interruptor `boton-de-emergencia` apagado no aplica | — | 1 rechazo |
```

b) Inmediatamente ANTES del título de segundo nivel «Qué nunca viaja en un aviso (Ley 21.719)», insertar las dos secciones de abajo. En este plan van con **4 espacios de sangría** en cada línea (para no confundir sus títulos con los del plan): al copiarlas al documento hay que **quitar esos 4 espacios de cada línea**. Sus dos títulos («Sondeo externo de la cola de avisos…» y «Qué queda mudo hoy») son de segundo nivel (`##`), el del runbook es de tercero (`###`), y el bloque de `curl` queda como bloque de código `bash`:

````markdown
    ## Sondeo externo de la cola de avisos (`GET /salud/avisos`)

    Las revisiones de arriba corren en el planificador, que vive en el mismo contenedor que Horizon. Si ese contenedor muere, tampoco corre `health:check`: no hay revisión, no hay avisador y `/salud` sirve una foto vieja. Por eso existe un punto que **se calcula en el momento, en el contenedor web**, para que lo consulte alguien desde fuera del servidor.

    ```bash
    curl -s -o /dev/null -w '%{http_code}\n' -H "X-Secret-Token: $ALERTAS_TECNICAS_SONDEO_TOKEN" https://<host>/salud/avisos
    ```

    | Código | `estado` | Qué significa |
    |---|---|---|
    | 200 | `bien` | Horizon corre y ningún aviso listo espera 30 s o más |
    | 200 | `no_aplica` | La cola no va por Redis (no debería verse en producción) |
    | 503 | `espera` | Un aviso listo lleva 30 s o más en la cola `avisos` |
    | 503 | `horizon_en_pausa` | Horizon está en pausa: nada sale hasta `horizon:continue` |
    | 503 | `horizon_caido` | No hay ningún maestro de Horizon corriendo |
    | 503 | `sin_dato` | No se pudo leer Redis: no se puede afirmar que estén saliendo |
    | 404 | — | Falta el secreto, es incorrecto, o el configurado tiene menos de 32 caracteres |

    El cuerpo lleva `estado`, `pendientes`, `espera_segundos` y `limite_segundos`. Nada de los trabajos ni de personas.

    - **Secreto propio**: `ALERTAS_TECNICAS_SONDEO_TOKEN`, distinto de `HEALTH_SECRET_TOKEN` (quien sondea desde afuera no recibe la llave del diagnóstico completo). Mínimo 32 caracteres; generarlo con `openssl rand -hex 32` y guardarlo en el repositorio de secretos municipal. **Sin la variable la ruta responde 404**: nace cerrada.
    - **Tope**: 30 consultas por minuto por conexión. Un sondeo por minuto sobra.
    - **Qué mide y qué no**: la espera es la edad del primer trabajo listo de la cola. No cuenta los que ya tomó un worker ni los diferidos. Un trabajo reintentado conserva su fecha original: si el sondeo lo encuentra en la cabeza de la cola puede dar un 503 suelto; por eso quien sondea debe alertar con **dos fallas seguidas**, no con una.

    ### Runbook: quién sondea (pendiente de decisión del dueño)

    Este repositorio no puede sondearse a sí mismo desde afuera. Falta decidir **qué equipo municipal, fuera del VPS, corre el sondeo cada minuto y a quién avisa**. Requisitos de quien lo haga:

    1. Estar fuera del VPS de producción (si está adentro, cae junto con lo que vigila) y ser un equipo o servicio **de la Municipalidad** (no uno personal ni de otra entidad).
    2. Consultar una vez por minuto con el secreto en la cabecera, por HTTPS, y alertar ante dos respuestas seguidas distintas de 200 (incluye el tiempo de espera agotado: el sitio caído también es una falla).
    3. Guardar el secreto fuera de este repositorio y no escribirlo en sus registros.

    Mientras no exista, la vigilancia de la cola depende sólo de las revisiones internas.

    ## Qué queda mudo hoy

    - **El correo de alertas**: `HEALTH_TO_ADDRESS` no está definida en producción (decisión pendiente del dueño). Hasta que lo esté, **ninguna alerta técnica sale del sistema**: ni las de esta página ni el correo de Spatie Health. Lo que sí funciona sin ella: la bitácora del panel (canal `alertas-tecnicas`), la franja para quien está de turno (incluye `EsperaDeAvisos` y `CupoDeEmergencia`) y «Salud del sistema». Es decir, hoy se entera quien tiene el panel abierto, y nadie más.
    - **El sondeo externo**: mientras no se defina `ALERTAS_TECNICAS_SONDEO_TOKEN` ni quién sondea, si el contenedor del worker muere completo no avisa nadie: la franja «Los avisos no están saliendo» del panel es lo único que lo muestra.
    - **Mensajería**: apagada y sin implementar (ver abajo).
````

c) En «Variables (sólo nombres)», después de la línea de `ALERTAS_TECNICAS_SILENCIO_DESPLIEGUE_MIN`, agregar:

```markdown
- `ALERTAS_TECNICAS_AVISOS_ESPERA_SEG` — segundos que un aviso listo puede esperar en la cola (30).

Para abrir el sondeo externo (sin ella la ruta responde 404):

- `ALERTAS_TECNICAS_SONDEO_TOKEN` — secreto propio de `GET /salud/avisos`, mínimo 32 caracteres. Va en el repositorio de secretos municipal.
```

Paso 3 — `docs/DESPLIEGUE.md`, tabla de «Observabilidad: qué mirar y dónde»: antes de la fila de `/up`, agregar:

```markdown
| `/salud/avisos` | 200 si los avisos del CAD están saliendo, 503 si no (espera de la cola `avisos`, Horizon en pausa o caído). Calculado en el momento | Un sondeo externo cada minuto, con `X-Secret-Token` propio (`ALERTAS_TECNICAS_SONDEO_TOKEN`); ver `docs/ALERTAS-TECNICAS.md` |
```

Paso 4 — `CHANGELOG.md`: primera entrada de `## [Sin publicar]` → `### Agregado`:

```markdown
- **Un fallo de la cola de avisos ya no pasa inadvertido.** Revisión nueva `EsperaDeAvisos`: falla cuando un aviso listo (pánico, denuncia nueva, escalamiento) lleva 30 s o más en la cola `avisos` sin que nadie lo tome (`ALERTAS_TECNICAS_AVISOS_ESPERA_SEG`). Punto nuevo `GET /salud/avisos` para un sondeo externo: 200 si los avisos están saliendo, 503 si hay espera, Horizon está en pausa o caído, o no se pudo leer Redis; se calcula en el momento y sólo devuelve un estado y tres números. Revisión nueva `CupoDeEmergencia`: cuando el botón «Emergencia» de la denuncia agota su cupo global y empieza a rechazar avisos, se abre UNA alerta (y una al normalizarse), no una por rechazo; no cuenta el cupo por conexión ni el interruptor apagado. Las dos revisiones salen por el avisador de alertas técnicas (bitácora, correo, franja para quien está de turno). **Al desplegar:** no hay migraciones. El sondeo nace cerrado: `GET /salud/avisos` responde 404 hasta definir `ALERTAS_TECNICAS_SONDEO_TOKEN` (secreto propio, mínimo 32 caracteres, distinto de `HEALTH_SECRET_TOKEN`) en el repositorio de secretos. **Pendiente del dueño:** quién corre el sondeo desde fuera del VPS, y `HEALTH_TO_ADDRESS`: sin ella las alertas sólo se ven en el panel. Detalle y runbook: `docs/ALERTAS-TECNICAS.md`. Candados: `tests/Feature/AlertasTecnicas/VigilanciaDeAvisosTest.php`, `tests/Feature/SaludDeAvisosTest.php`, `tests/Feature/AlertasTecnicas/CupoDeEmergenciaTest.php`, `tests/Feature/AlertasTecnicas/VigilanciaDocumentadaTest.php`.
```

Verificación:

```bash
bash "$S/verificar.sh" vigilancia-de-avisos 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/VigilanciaDocumentadaTest.php'
bash "$S/verificar.sh" vigilancia-de-avisos 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/VigilanciaDocumentadaTest.php'
bash "$S/verificar.sh" vigilancia-de-avisos 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/AlertasTecnicas/AlertasEnElPanelTest.php tests/Feature/DocumentacionAlDiaTest.php'
bash "$S/verificar.sh" vigilancia-de-avisos 4 './vendor/bin/pint --test tests/Feature/AlertasTecnicas/VigilanciaDocumentadaTest.php'
```

Commit: `docs(alertas): documenta el sondeo de avisos, el cupo de emergencia y lo que queda mudo`

(rutas: el test nuevo, `docs/ALERTAS-TECNICAS.md`, `docs/DESPLIEGUE.md`, `CHANGELOG.md`)

## Tarea final

Cada comando por separado y en primer plano:

```bash
bash "$S/verificar.sh" vigilancia-de-avisos final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" vigilancia-de-avisos final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" vigilancia-de-avisos final 'npm run test:js'
bash "$S/verificar.sh" vigilancia-de-avisos final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" vigilancia-de-avisos final 'npx tsc --noEmit'
bash "$S/verificar.sh" vigilancia-de-avisos final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" vigilancia-de-avisos final './vendor/bin/pint --test'
bash "$S/verificar.sh" vigilancia-de-avisos final 'red-team-fuzzer .'
bash "$S/verificar.sh" vigilancia-de-avisos final 'universal-pattern-detector --with-semgrep .'
```

Este plan no toca UI pública ni de consola (ni Blade, ni React, ni CSS): la franja del panel ya existe y sólo recibe dos frases nuevas por configuración, cubiertas por los tests de Pest. No hay specs de Playwright que correr.

Después de la última verificación, comprobar que la skill no cambió: `git -C /home/cesar/.claude/skills/minimax-con-arquitecto-claude status --short` no debe listar nada nuevo de esta sesión.

## Fuera de alcance

- **Quién corre el sondeo externo y a quién avisa** (un equipo municipal fuera del VPS): decisión del dueño; este plan deja el punto, el secreto como configuración y el runbook. No se crea ningún script, timer ni cron en el VPS, en el Xeon ni en otro equipo.
- **Definir `HEALTH_TO_ADDRESS`, `HEALTH_NOTIFICATIONS_ENABLED` y `ALERTAS_TECNICAS_SONDEO_TOKEN`** en el repositorio de secretos: lo hace el dueño. Hasta entonces el correo queda mudo y `/salud/avisos` responde 404.
- **El canal de mensajería** (Telegram u otro): sigue apagado y sin implementar.
- **La franja de alertas en la consola de sala React** (`/consola/sala`): hoy sólo la muestra el panel Filament.
- **Vigilar el estado de cada supervisor de Horizon por separado** (por ejemplo `supervisor-1` en pausa con el maestro corriendo): la espera de la cola lo delata cuando hay un aviso esperando; leer el repositorio de supervisores queda para otro plan.
- **Las otras colas** (`default`, `transcripcion`, `transcripcion-urgente`, `vision`) y la espera de trabajos reservados o diferidos.
- **Escuchar `LongWaitDetected` de Horizon** o cambiar `config/horizon.php` (supervisores, procesos, `waits`).
- **Cambiar los cupos del botón «Emergencia»**, el orden de sus límites, su respuesta al vecino o el interruptor `boton-de-emergencia`; apagar el botón automáticamente ante un abuso.
- **Alertar por el cupo por conexión agotado** y por las demás puertas públicas (`/denuncia`, `/consultar`).
- **Los latidos salientes** (`HORIZON_HEARTBEAT_URL`, `SCHEDULE_HEARTBEAT_URL`): siguen vacíos a propósito.
- **Endurecer el preflight** para que falle sin destinatario o sin secreto de sondeo.
- `git push`, PR, merge, despliegue y cualquier acción sobre producción.

PLAN_LISTO
