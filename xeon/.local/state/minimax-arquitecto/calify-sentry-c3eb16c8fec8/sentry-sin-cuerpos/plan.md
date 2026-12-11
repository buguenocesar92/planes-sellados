# Plan: el reporte de errores (Sentry/GlitchTip) de calify-fit-api no manda cuerpos ni datos personales

Repo `calify-fit-api` (Hefesto), worktree `/home/cesar/ai-worktrees/calify-sentry`, rama `bugfix/claude-sentry-sin-cuerpos`, base `origin/develop` 2781858. Urgente (dev-8e, 6-dic).

## Diagnóstico

- El repo no tiene `config/sentry.php`: rige el de `vendor/sentry/sentry-laravel/config/sentry.php` (v4.27.0), que no fija `max_request_body_size`. El SDK (`vendor/sentry/sentry/src/Options.php:1366`, v4.30.0) usa por omisión `'medium'`: **los cuerpos de las peticiones (descripciones de comidas, contraseñas en el login o en `DELETE /api/v1/me`) viajan en cada evento de error**.
- `send_default_pii`, los `sql_bindings` y `enable_logs` se pueden encender por variables de entorno (`SENTRY_SEND_DEFAULT_PII`, `SENTRY_*_SQL_BINDINGS_ENABLED`, `SENTRY_ENABLE_LOGS`): un `.env` puede abrir la salida de datos personales.
- No hay `before_send`: cookies, cabeceras (`Authorization`, `Cookie`, la firma del gateway), la query y los datos de usuario (correo, IP) salen tal cual si el SDK los recoge.
- El mensaje de `Illuminate\Database\QueryException` trae el SQL con los valores sustituidos (un correo duplicado en el registro sale en el `value` de la excepción del evento); `sql_bindings=false` no lo tapa.
- Los canales de log `sentry`/`sentry_logs` siempre existen (`vendor/sentry/sentry-laravel/src/Sentry/Laravel/ServiceProvider.php:210-227`) y `config/logging.php:19` arma el stack desde `env('LOG_STACK')`: con `LOG_STACK=…,sentry`, el contexto de cada log sale en `extra`.
- `breadcrumbs.http_client_requests` y `tracing.http_client_requests` (activos por omisión) llevan las URL salientes con su query (tokens de Webpay).
- `bootstrap/app.php:181-187` solo engancha el reporte si el DSN es propio (`Hefesto\Shared\Errores\ReporteDeErrores::vaADestinoPropio`, GlitchTip autoalojado). Eso decide **adónde**; este plan decide **qué** sale.

## Datos de cliente: no

El plan no contiene datos de clientes ni secretos: solo valores de prueba inventados.

## Docker permitido

Solo `./tools/dev/test-aislado.sh` y `docker run --rm … calify-fit-api-test-git:local` (PHPStan y Pint), siempre envueltos en `~/bin/carga-segura` y de a uno.

Prohibido:
- `docker compose up/down/restart`, `docker stop/rm` y tocar contenedores ajenos (en el equipo hay contenedores municipales);
- subir `CARGA_MAX_TRABAJOS` y anidar `carga-segura`.

## Entorno

`vendor/` ya está en el worktree: lo copió el arquitecto desde `calify-legal`, con `composer.lock` idéntico. No se instala ni se cambia nada en `vendor/`.

## Cómo se registra la evidencia

Cada comando de «Rojo» y «Verificación» se ejecuta tal cual, en serie y nunca dos a la vez, con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`:

- **Rojos:** `bash $S/verificar.sh sentry-sin-cuerpos <N> --rojo '<comando>'`.
- **Verificaciones:** `bash $S/verificar.sh sentry-sin-cuerpos <N> '<comando>'`.
- **Verificación final:** la registra el arquitecto.

Reglas:
- Cada línea de un bloque es una llamada aparte con el mismo `<N>`.
- Ningún comando lleva comillas simples por dentro.
- `verificacion.txt` es de solo anexar. Nunca detener ni repetir a medias un `verificar.sh`.
- Orden: (a) crear la prueba; (b) registrar el rojo; (c) el código; (d) registrar la verificación; (e) commit.
- Commits con `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`, mensajes en español, sin atribución a IA, con los hooks normales (prohibido saltarlos u omitirlos por variable). Nunca rutas de `.superpowers/` en un commit.

## Patrones de diseño (Refactoring Guru)

No aplica ningún patrón. Es un archivo de configuración y una clase con un método estático que el SDK llama como `before_send`.

## Tarea 1: Sentry sin cuerpos, sin datos personales y sin interruptores por entorno

**Prueba de aceptación** (crear `tests/Feature/ReporteDeErroresSinDatosTest.php`, literal):

```php
<?php

use App\Support\Observability\LimpiezaDeEventos;
use Sentry\Event;
use Sentry\Options;
use Sentry\UserDataBag;

it('la configuración no manda cuerpos ni datos personales', function () {
    expect(config('sentry.max_request_body_size'))->toBe('never')
        ->and(config('sentry.send_default_pii'))->toBeFalse()
        ->and(config('sentry.enable_logs'))->toBeFalse()
        ->and(config('sentry.breadcrumbs.sql_bindings'))->toBeFalse()
        ->and(config('sentry.tracing.sql_bindings'))->toBeFalse()
        ->and(config('sentry.breadcrumbs.http_client_requests'))->toBeFalse()
        ->and(config('sentry.tracing.http_client_requests'))->toBeFalse()
        ->and(config('sentry.breadcrumbs.logs'))->toBeFalse()
        ->and(config('sentry.breadcrumbs.cache'))->toBeFalse()
        ->and(config('sentry.tracing.cache'))->toBeFalse()
        ->and(config('sentry.breadcrumbs.command_info'))->toBeFalse()
        ->and(config('sentry.tracing.redis_commands'))->toBeFalse()
        ->and(config('sentry.breadcrumbs.livewire'))->toBeFalse()
        ->and(config('sentry.breadcrumbs.notifications'))->toBeFalse()
        ->and(config('sentry.tracing.notifications'))->toBeFalse()
        ->and(config('sentry.before_send'))->toBe([LimpiezaDeEventos::class, 'antesDeEnviar'])
        ->and(config('sentry.before_send_transaction'))->toBe([LimpiezaDeEventos::class, 'antesDeEnviar']);
});

it('esas opciones no se pueden encender desde el entorno', function () {
    $fuente = (string) file_get_contents(config_path('sentry.php'));

    $ejemplo = (string) file_get_contents(base_path('.env.example'));

    foreach (['SENTRY_SEND_DEFAULT_PII', 'SENTRY_MAX_REQUEST_BODY_SIZE', 'SENTRY_ENABLE_LOGS', 'SQL_BINDINGS_ENABLED', 'HTTP_CLIENT_REQUESTS_ENABLED', 'SENTRY_BREADCRUMBS_LOGS_ENABLED', 'CACHE_ENABLED', 'SENTRY_BREADCRUMBS_COMMAND_JOBS_ENABLED', 'SENTRY_TRACE_REDIS_COMMANDS', 'SENTRY_BREADCRUMBS_LIVEWIRE_ENABLED', 'SENTRY_BREADCRUMBS_NOTIFICATIONS_ENABLED', 'SENTRY_TRACE_NOTIFICATIONS_ENABLED'] as $variable) {
        expect($fuente)->not->toContain($variable)
            ->and($ejemplo)->not->toContain($variable);
    }
});

it('cada opción fijada está escrita como literal en config/sentry.php, sin env()', function () {
    $fuente = (string) file_get_contents(config_path('sentry.php'));
    $fijas = ['send_default_pii', 'enable_logs', 'sql_bindings', 'http_client_requests', 'logs', 'cache', 'command_info', 'redis_commands', 'livewire', 'notifications'];

    foreach (preg_split('/\R/', $fuente) ?: [] as $linea) {
        foreach ($fijas as $clave) {
            if (preg_match("/^\s*'".preg_quote($clave, '/')."'\s*=>/", $linea) === 1) {
                expect(trim($linea), $clave)->toMatch("/^'".preg_quote($clave, '/')."'\s*=>\s*false,(\s*\/\/.*)?$/");
            }
        }
        if (preg_match("/^\s*'max_request_body_size'\s*=>/", $linea) === 1) {
            expect(trim($linea))->toBe("'max_request_body_size' => 'never',");
        }
    }
});

it('las conexiones de base de datos no ponen los valores en los mensajes de error', function () {
    foreach (array_keys(config('database.connections')) as $conexion) {
        expect(config("database.connections.{$conexion}.mask_bindings_in_exception_messages"), $conexion)->toBeTrue();
    }

});

it('un error de consulta real no lleva los valores en el mensaje', function () {
    try {
        \Illuminate\Support\Facades\DB::select('select * from tabla_inexistente_sentry where email = ?', ['ana@ejemplo.cl']);
    } catch (\Illuminate\Database\QueryException $e) {
        expect($e->getMessage())->not->toContain('ana@ejemplo.cl')
            ->and($e->getMessage())->toContain('email = ?');

        return;
    }

    expect(false)->toBeTrue('la consulta tenía que fallar');
});

it('el cliente que arma el proveedor recibe esas opciones', function () {
    $opciones = app(\Sentry\ClientBuilder::class)->getOptions();

    expect($opciones->getMaxRequestBodySize())->toBe('never')
        ->and($opciones->shouldSendDefaultPii())->toBeFalse()
        ->and($opciones->getBeforeSendCallback())->toBe([LimpiezaDeEventos::class, 'antesDeEnviar'])
        ->and($opciones->getBeforeSendTransactionCallback())->toBe([LimpiezaDeEventos::class, 'antesDeEnviar']);
});

it('el SDK de verdad pasa el evento por la limpieza antes de enviarlo', function () {
    $transporte = new class implements \Sentry\Transport\TransportInterface
    {
        /** @var list<Event> */
        public array $eventos = [];

        public function send(Event $event): \Sentry\Transport\Result
        {
            $this->eventos[] = $event;

            return new \Sentry\Transport\Result(\Sentry\Transport\ResultStatus::success(), $event);
        }

        public function close(?int $timeout = null): \Sentry\Transport\Result
        {
            return new \Sentry\Transport\Result(\Sentry\Transport\ResultStatus::success());
        }
    };
    $constructor = app(\Sentry\ClientBuilder::class);
    // Sin DSN: el cliente entrega igual el evento al transporte (Client.php:179-206) y no se
    // instalan los listeners globales de error que el SDK suma con DSN (IntegrationRegistry.php:150-152).
    $cliente = $constructor->setTransport($transporte)->getClient();
    // El procesador de RequestIntegration es estático y lo registró la primera instancia instalada:
    // la del hub de la app que arma ServiceProvider::boot() (:90), que usa LaravelRequestFetcher.
    // Ese fetcher lee la petición PSR-7 de esta clave del contenedor (LaravelRequestFetcher.php:30-34).
    // No cambiar este armado: si la prueba falla, el arreglo es en LimpiezaDeEventos, no aquí.
    app()->instance(\Sentry\Laravel\Http\LaravelRequestFetcher::CONTAINER_PSR7_INSTANCE_KEY, new \GuzzleHttp\Psr7\ServerRequest(
        'POST',
        'https://api.calify.test/api/v1/meals/analyze?token=abc',
        ['Content-Type' => 'application/json', 'Content-Length' => '58', 'X-Hefesto-Gateway-Signature' => 'firma'],
        '{"password":"secreto-123","description":"COMIDA-SENSIBLE"}',
    ));

    $hub = \Sentry\SentrySdk::getCurrentHub();
    $original = $hub->getClient();
    try {
        $hub->bindClient($cliente);
        \Sentry\captureException(new \RuntimeException('x'));
    } finally {
        $hub->bindClient($original ?? new \Sentry\Client(new \Sentry\Options, new class implements \Sentry\Transport\TransportInterface
        {
            public function send(Event $event): \Sentry\Transport\Result
            {
                return new \Sentry\Transport\Result(\Sentry\Transport\ResultStatus::skipped(), $event);
            }

            public function close(?int $timeout = null): \Sentry\Transport\Result
            {
                return new \Sentry\Transport\Result(\Sentry\Transport\ResultStatus::success());
            }
        }));
        app()->forgetInstance(\Sentry\Laravel\Http\LaravelRequestFetcher::CONTAINER_PSR7_INSTANCE_KEY);
    }

    expect($transporte->eventos)->toHaveCount(1);
    $enviado = $transporte->eventos[0];
    $migas = array_map(fn (\Sentry\Breadcrumb $b): array => [$b->getMessage(), $b->getMetadata()], $enviado->getBreadcrumbs());
    $todo = (string) json_encode([$enviado->getRequest(), $enviado->getUser()?->getMetadata(), $enviado->getExtra(), $migas, $enviado->getContexts()], JSON_UNESCAPED_UNICODE);
    expect($enviado->getRequest())->toHaveKey('url')
        ->and($enviado->getRequest()['url'])->toBe('https://api.calify.test/api/v1/meals/analyze')
        ->and($enviado->getRequest())->not->toHaveKey('data')
        ->and($todo)->not->toContain('firma')
        ->and($todo)->not->toContain('secreto-123')
        ->and($todo)->not->toContain('COMIDA-SENSIBLE')
        ->and($todo)->not->toContain('token=abc');
});

it('una transacción real del SDK también pasa por la limpieza', function () {
    $transporte = new class implements \Sentry\Transport\TransportInterface
    {
        /** @var list<Event> */
        public array $eventos = [];

        public function send(Event $event): \Sentry\Transport\Result
        {
            $this->eventos[] = $event;

            return new \Sentry\Transport\Result(\Sentry\Transport\ResultStatus::success(), $event);
        }

        public function close(?int $timeout = null): \Sentry\Transport\Result
        {
            return new \Sentry\Transport\Result(\Sentry\Transport\ResultStatus::success());
        }
    };
    $constructor = app(\Sentry\ClientBuilder::class);
    $constructor->getOptions()->setTracesSampleRate(1.0);
    $cliente = $constructor->setTransport($transporte)->getClient();
    app()->instance(\Sentry\Laravel\Http\LaravelRequestFetcher::CONTAINER_PSR7_INSTANCE_KEY, new \GuzzleHttp\Psr7\ServerRequest(
        'POST',
        'https://api.calify.test/api/v1/usuarios/ana%40ejemplo.cl/rut/12.345.678-5/comidas/42?token=abc',
        ['Content-Type' => 'application/json', 'X-Hefesto-Gateway-Signature' => 'firma'],
        '{"description":"COMIDA-SENSIBLE"}',
    ));

    $hub = \Sentry\SentrySdk::getCurrentHub();
    $original = $hub->getClient();
    try {
        $hub->bindClient($cliente);
        $hub->configureScope(fn (\Sentry\State\Scope $s) => $s->setUser(['id' => '7', 'email' => 'ana@ejemplo.cl']));
        $transaccion = $hub->startTransaction(\Sentry\Tracing\TransactionContext::make()->setName('POST /api/v1/usuarios/ana@ejemplo.cl/rut/12.345.678-5')->setOp('http.server'));
        $hub->setSpan($transaccion);
        $transaccion->finish();
    } finally {
        $hub->configureScope(fn (\Sentry\State\Scope $s) => $s->removeUser());
        $hub->setSpan(null);
        $hub->bindClient($original ?? new \Sentry\Client(new \Sentry\Options, $transporte));
        app()->forgetInstance(\Sentry\Laravel\Http\LaravelRequestFetcher::CONTAINER_PSR7_INSTANCE_KEY);
    }

    $transacciones = array_values(array_filter($transporte->eventos, fn (Event $e): bool => (string) $e->getType() === 'transaction'));
    expect($transacciones)->toHaveCount(1);
    $enviada = $transacciones[0];
    $todo = (string) json_encode([$enviada->getRequest(), $enviada->getTransaction(), $enviada->getUser()?->getMetadata(), $enviada->getUser()?->getEmail(), $enviada->getExtra(), $enviada->getContexts()], JSON_UNESCAPED_UNICODE);
    expect($enviada->getRequest()['url'] ?? null)->toBe('https://api.calify.test/api/v1/usuarios/[correo]/rut/[rut]/comidas/[id]')
        ->and($enviada->getTransaction())->toBe('POST /api/v1/usuarios/[correo]/rut/[rut]')
        ->and($todo)->not->toContain('12.345.678-5')
        ->and($todo)->not->toContain('ana%40ejemplo.cl')
        ->and($enviada->getRequest())->not->toHaveKey('data')
        ->and($enviada->getUser()?->getId())->toBe('7')
        ->and($todo)->not->toContain('ana@ejemplo.cl')
        ->and($todo)->not->toContain('token=abc')
        ->and($todo)->not->toContain('firma')
        ->and($todo)->not->toContain('COMIDA-SENSIBLE');
});

it('antes de enviar, el evento pierde cuerpo, cookies, cabeceras sensibles, query y datos de la persona', function () {
    $evento = Event::createEvent();
    $evento->setRequest([
        'url' => 'https://api.calify.test/api/v1/meals/analyze?token=abc#frag',
        'method' => 'POST',
        'query_string' => 'token=abc',
        'data' => ['description' => 'COMIDA-SENSIBLE', 'password' => 'secreto-123'],
        'cookies' => ['calify_session' => 'xyz'],
        'headers' => [
            'Authorization' => 'Bearer abc',
            'Cookie' => 'calify_session=xyz',
            'X-Hefesto-Gateway-Signature' => 'firma',
            'X-XSRF-TOKEN' => 'csrf',
            'Accept' => 'application/json',
            'User-Agent' => 'Prueba/1.0',
        ],
        'env' => ['REMOTE_ADDR' => '10.0.0.1'],
    ]);
    $evento->setUser(UserDataBag::createFromArray([
        'id' => '7',
        'email' => 'ana@ejemplo.cl',
        'ip_address' => '10.0.0.1',
        'username' => 'ana',
        'name' => 'Ana Pérez',
        'segment' => 'premium',
    ]));
    $evento->setExtra(['contexto' => ['email' => 'ana@ejemplo.cl']]);
    $evento->setContext('laravel', ['email' => 'ana@ejemplo.cl']);
    $evento->setBreadcrumb([new \Sentry\Breadcrumb('info', 'default', 'livewire', 'hydrate', ['email' => 'ana@ejemplo.cl'])]);

    $limpio = LimpiezaDeEventos::antesDeEnviar($evento, null);

    expect($limpio)->toBeInstanceOf(Event::class);
    $peticion = $limpio->getRequest();

    expect($peticion)->not->toHaveKey('data')
        ->and($peticion)->not->toHaveKey('cookies')
        ->and($peticion)->not->toHaveKey('query_string')
        ->and($peticion)->not->toHaveKey('env')
        ->and($peticion['url'])->toBe('https://api.calify.test/api/v1/meals/analyze')
        ->and($peticion['method'])->toBe('POST')
        ->and(array_change_key_case($peticion['headers']))->toBe(['accept' => 'application/json', 'user-agent' => 'Prueba/1.0'])
        ->and($limpio->getUser()?->getId())->toBe('7')
        ->and($limpio->getUser()?->getEmail())->toBeNull()
        ->and($limpio->getUser()?->getIpAddress())->toBeNull()
        ->and($limpio->getUser()?->getUsername())->toBeNull()
        ->and($limpio->getUser()?->getSegment())->toBeNull()
        ->and($limpio->getUser()?->getMetadata())->toBe([])
        ->and($limpio->getExtra())->toBe([])
        ->and($limpio->getContexts()['laravel'])->toBe(['omitido' => true]);

    expect($limpio->getBreadcrumbs())->toHaveCount(1)
        ->and($limpio->getBreadcrumbs()[0]->getMessage())->toBe('hydrate');
    $todo = (string) json_encode([$limpio->getRequest(), $limpio->getUser()?->getMetadata(), $limpio->getExtra(), $limpio->getContexts(), array_map(fn (\Sentry\Breadcrumb $b): array => $b->getMetadata(), $limpio->getBreadcrumbs())], JSON_UNESCAPED_UNICODE);
    foreach (['COMIDA-SENSIBLE', 'secreto-123', 'xyz', 'Bearer', 'firma', 'ana@ejemplo.cl', '10.0.0.1', 'token=abc', 'frag', 'Ana Pérez'] as $dato) {
        expect($todo)->not->toContain($dato);
    }
});

it('un usuario con id 0 conserva el id y pierde lo demás', function () {
    $evento = Event::createEvent();
    $evento->setUser(UserDataBag::createFromArray(['id' => 0, 'email' => 'ana@ejemplo.cl']));

    $usuario = LimpiezaDeEventos::antesDeEnviar($evento, null)?->getUser();
    // UserDataBag 4.30 guarda el id como ?string: el 0 entero llega como '0' y debe sobrevivir (no es «vacío»).
    expect($usuario?->getId())->toBe('0')
        ->and($usuario?->getEmail())->toBeNull();
});

it('un usuario con correo y sin id se quita entero', function () {
    $evento = Event::createEvent();
    $evento->setUser(UserDataBag::createFromArray(['email' => 'ana@ejemplo.cl', 'ip_address' => '10.0.0.1']));

    expect(LimpiezaDeEventos::antesDeEnviar($evento, null)?->getUser())->toBeNull();
});

it('el mensaje de una QueryException sale sin los valores de la consulta', function () {
    $sql = 'insert into users (email) values (?)';
    $pdo = new \PDOException('SQLSTATE[23505]: Unique violation: 7 ERROR: duplicate key DETAIL: Key (email)=(ANA@EJEMPLO.CL) already exists.');
    $excepcion = new \Illuminate\Database\QueryException('pgsql', $sql, ['ana@ejemplo.cl'], $pdo);
    $evento = Event::createEvent();
    $evento->setExceptions([new \Sentry\ExceptionDataBag($excepcion), new \Sentry\ExceptionDataBag($pdo)]);

    $limpio = LimpiezaDeEventos::antesDeEnviar($evento, \Sentry\EventHint::fromArray(['exception' => $excepcion]));

    $valores = array_map(fn (\Sentry\ExceptionDataBag $e): string => (string) $e->getValue(), $limpio?->getExceptions() ?? []);
    expect(strtolower((string) json_encode($valores, JSON_UNESCAPED_UNICODE)))->not->toContain('ana@ejemplo.cl')
        ->and($valores[0] ?? '')->toBe('SQLSTATE[0]: '.$sql)
        ->and($valores[1] ?? '')->toBe('SQLSTATE[0]: '.$sql);
});

it('un binding vacío no hace reescribir mensajes ajenos y los bindings no string no rompen', function () {
    $sql = 'update users set name = ?, age = ?, at = ? where id = ?';
    $consulta = new \Illuminate\Database\QueryException('pgsql', $sql, ['', 33, new \DateTimeImmutable('2026-12-06'), true], new \PDOException('SQLSTATE[42P01]'));
    $ajena = new \LogicException('mensaje ajeno sin datos');
    $paso = new \LogicException('paso 1 de 3');
    $envoltura = new \RuntimeException('envoltura', 0, $consulta);
    $evento = Event::createEvent();
    $evento->setExceptions([new \Sentry\ExceptionDataBag($ajena), new \Sentry\ExceptionDataBag($envoltura), new \Sentry\ExceptionDataBag($consulta), new \Sentry\ExceptionDataBag($paso)]);

    $limpio = LimpiezaDeEventos::antesDeEnviar($evento, \Sentry\EventHint::fromArray(['exception' => $envoltura]));

    $valores = array_map(fn (\Sentry\ExceptionDataBag $e): string => (string) $e->getValue(), $limpio?->getExceptions() ?? []);
    expect($valores[0])->toBe('mensaje ajeno sin datos')
        ->and($valores[1])->toBe('envoltura')
        ->and($valores[2])->toBe('SQLSTATE[0]: '.$sql)
        ->and($valores[3])->toBe('paso 1 de 3');
});

it('una QueryException envuelta en otra excepción también se limpia', function () {
    $sql = 'select * from users where email = ?';
    $consulta = new \Illuminate\Database\QueryException('pgsql', $sql, ['ana@ejemplo.cl'], new \PDOException('SQLSTATE[42P01]'));
    $envoltura = new \RuntimeException('Falló el registro: '.$consulta->getMessage(), 0, $consulta);
    $evento = Event::createEvent();
    $evento->setExceptions([new \Sentry\ExceptionDataBag($envoltura), new \Sentry\ExceptionDataBag($consulta)]);

    $limpio = LimpiezaDeEventos::antesDeEnviar($evento, \Sentry\EventHint::fromArray(['exception' => $envoltura]));

    $valores = array_map(fn (\Sentry\ExceptionDataBag $e): string => (string) $e->getValue(), $limpio?->getExceptions() ?? []);
    expect(strtolower((string) json_encode($valores, JSON_UNESCAPED_UNICODE)))->not->toContain('ana@ejemplo.cl')
        ->and($valores[0])->toBe('SQLSTATE[0]: '.$sql)
        ->and($valores[1])->toBe('SQLSTATE[0]: '.$sql);
});

it('un evento que viene de un log pierde el mensaje', function () {
    $evento = Event::createEvent();
    $evento->setLogger('monolog.production');
    $evento->setMessage('Registro fallido para ana@ejemplo.cl');

    $limpio = LimpiezaDeEventos::antesDeEnviar($evento, null);

    expect((string) $limpio?->getMessage())->not->toContain('ana@ejemplo.cl')
        ->and($limpio?->getMessage())->toBe('Mensaje de log omitido (monolog.production).');
});

it('un evento de excepción que pasa por un canal de log no recibe mensaje', function () {
    $evento = Event::createEvent();
    $evento->setLogger('monolog.production');
    $evento->setExceptions([new \Sentry\ExceptionDataBag(new \RuntimeException('fallo'))]);

    expect(LimpiezaDeEventos::antesDeEnviar($evento, null)?->getMessage())->toBeNull();
});

it('un evento sin logger conserva su mensaje', function () {
    $evento = Event::createEvent();
    $evento->setMessage('Fallo de cola sin datos');

    expect(LimpiezaDeEventos::antesDeEnviar($evento, null)?->getMessage())->toBe('Fallo de cola sin datos');
});

it('los frames del stacktrace pierden los argumentos de las funciones', function () {
    $bag = new \Sentry\ExceptionDataBag(new \RuntimeException('x'), new \Sentry\Stacktrace([new \Sentry\Frame('f', 'a.php', 1, null, null, ['password' => 'secreto-123'])]));
    $evento = Event::createEvent();
    $evento->setExceptions([$bag]);

    $limpio = LimpiezaDeEventos::antesDeEnviar($evento, null);

    foreach ($limpio?->getExceptions() ?? [] as $excepcion) {
        foreach ($excepcion->getStacktrace()?->getFrames() ?? [] as $frame) {
            expect($frame->getVars())->toBe([]);
        }
    }
    expect($limpio?->getExceptions()[0]->getStacktrace()?->getFrames())->toHaveCount(1);
});

it('correos y RUT se tapan en mensajes, excepciones, migas, tags y contextos', function () {
    $evento = Event::createEvent();
    $evento->setMessage('Fallo para ana@ejemplo.cl, RUT 12.345.678-5');
    $evento->setExceptions([new \Sentry\ExceptionDataBag(new \RuntimeException('No existe beto@ejemplo.cl (11111111-1)'))]);
    $evento->setBreadcrumb([new \Sentry\Breadcrumb('info', 'default', 'http', 'GET /buscar?correo=ana@ejemplo.cl', [])]);
    $evento->setTags(['cuenta' => 'ana@ejemplo.cl', 'ruta' => 'calify.me']);
    $evento->setContext('app', ['nota' => 'rut 9.876.543-K', 'version' => '1.2.3']);

    $limpio = LimpiezaDeEventos::antesDeEnviar($evento, null);

    $todo = (string) json_encode([
        $limpio?->getMessage(),
        array_map(fn (\Sentry\ExceptionDataBag $e): ?string => $e->getValue(), $limpio?->getExceptions() ?? []),
        array_map(fn (\Sentry\Breadcrumb $b): ?string => $b->getMessage(), $limpio?->getBreadcrumbs() ?? []),
        $limpio?->getTags(),
        $limpio?->getContexts(),
    ], JSON_UNESCAPED_UNICODE);
    foreach (['ana@ejemplo.cl', 'beto@ejemplo.cl', '12.345.678-5', '11111111-1', '9.876.543-K'] as $dato) {
        expect($todo)->not->toContain($dato);
    }
    expect($todo)->toContain('[correo]')->toContain('[rut]')
        ->and($limpio?->getTags()['ruta'] ?? null)->toBe('calify.me')
        ->and($limpio?->getContexts()['app']['version'] ?? null)->toBe('1.2.3');
});

it('la ruta de la url no lleva RUT, correos ni identificadores', function (string $url, string $esperada) {
    $evento = Event::createEvent();
    $evento->setRequest(['url' => $url, 'method' => 'GET']);

    expect(LimpiezaDeEventos::antesDeEnviar($evento, null)?->getRequest()['url'] ?? null)->toBe($esperada);
})->with([
    'rut con puntos' => ['https://api.calify.test/api/v1/pacientes/12.345.678-5', 'https://api.calify.test/api/v1/pacientes/[rut]'],
    'rut sin puntos y con K' => ['https://api.calify.test/api/v1/pacientes/9876543-k/comidas', 'https://api.calify.test/api/v1/pacientes/[rut]/comidas'],
    'correo codificado' => ['https://api.calify.test/api/v1/pacientes/ana%40ejemplo.cl', 'https://api.calify.test/api/v1/pacientes/[correo]'],
    'correo literal' => ['https://api.calify.test/api/v1/pacientes/ana@ejemplo.cl#x', 'https://api.calify.test/api/v1/pacientes/[correo]'],
    'id numérico' => ['https://api.calify.test/api/v1/meals/42', 'https://api.calify.test/api/v1/meals/[id]'],
    'uuid' => ['https://api.calify.test/api/v1/meals/550e8400-e29b-41d4-a716-446655440000', 'https://api.calify.test/api/v1/meals/[id]'],
    'ulid' => ['https://api.calify.test/api/v1/meals/01ARZ3NDEKTSV4RRFFQ69G5FAV', 'https://api.calify.test/api/v1/meals/[id]'],
    'teléfono' => ['https://api.calify.test/api/v1/contacto/+56912345678', 'https://api.calify.test/api/v1/contacto/[telefono]'],
    'nombre en el path' => ['https://api.calify.test/api/v1/buscar/Ana%20P%C3%A9rez', 'https://api.calify.test/api/v1/buscar/[nombre]'],
    'ruta sin datos queda igual' => ['https://api.calify.test/api/v1/meals/analyze', 'https://api.calify.test/api/v1/meals/analyze'],
    'versión de api queda igual' => ['https://api.calify.test/api/v2/health/activity/daily-total', 'https://api.calify.test/api/v2/health/activity/daily-total'],
]);

it('el nombre de la transacción pasa por el mismo saneo de ruta', function () {
    $evento = Event::createEvent();
    $evento->setTransaction('GET /api/v1/pacientes/12.345.678-5/comidas/42');

    expect(LimpiezaDeEventos::antesDeEnviar($evento, null)?->getTransaction())->toBe('GET /api/v1/pacientes/[rut]/comidas/[id]');
});

it('teléfonos y nombres se tapan en mensajes y excepciones, un patrón por caso', function (string $texto, string $dato, string $marcador) {
    $evento = Event::createEvent();
    $evento->setMessage($texto);
    $evento->setExceptions([new \Sentry\ExceptionDataBag(new \RuntimeException($texto))]);
    $evento->setContext('app', ['nota' => $texto]);
    $evento->setTags(['detalle' => $texto]);
    $evento->setExtra(['nota' => $texto]);

    $limpio = LimpiezaDeEventos::antesDeEnviar($evento, null);
    $todo = (string) json_encode([
        $limpio?->getMessage(),
        array_map(fn (\Sentry\ExceptionDataBag $e): ?string => $e->getValue(), $limpio?->getExceptions() ?? []),
        $limpio?->getContexts(),
        $limpio?->getTags(),
        $limpio?->getExtra(),
    ], JSON_UNESCAPED_UNICODE);

    expect($todo)->not->toContain($dato)
        ->and($limpio?->getMessage())->toContain($marcador)
        ->and($limpio?->getExceptions()[0]->getValue())->toContain($marcador)
        ->and($limpio?->getExtra())->toBe([]);
})->with([
    'celular con +56 y espacios' => ['Llamar al +56 9 1234 5678 mañana', '1234 5678', '[telefono]'],
    'celular sin prefijo' => ['Teléfono 912345678 inválido', '912345678', '[telefono]'],
    'celular con guiones' => ['tel 9-1234-5678', '1234-5678', '[telefono]'],
    'fijo con 56 y código de área' => ['Fono +56 2 2345 6789', '2345 6789', '[telefono]'],
    'internacional' => ['Contacto +54 11 4123 4567', '4123 4567', '[telefono]'],
    'nombre y apellido' => ['Paciente Ana Pérez sin comidas', 'Ana Pérez', '[nombre]'],
    'nombre compuesto con tildes y ñ' => ['Registro de José Ignacio Muñoz Núñez falló', 'Muñoz Núñez', '[nombre]'],
    'nombre en mayúsculas' => ['USUARIO ANA PÉREZ BLOQUEADO', 'ANA PÉREZ', '[nombre]'],
]);

it('el nombre, correo y usuario de la persona del evento se tapan como literales aunque no parezcan nombres', function () {
    $evento = Event::createEvent();
    // El nombre viene en mayúsculas con tilde y el mensaje en minúsculas: la comparación
    // sin mayúsculas tiene que plegar también É/é y Ñ/ñ (str_ireplace solo pliega ASCII).
    $evento->setUser(UserDataBag::createFromArray(['id' => '7', 'name' => 'ANA PÉREZ MUÑOZ', 'username' => 'anita_p', 'email' => 'Ana.Perez@Ejemplo.cl']));
    $evento->setMessage('fallo de ana pérez muñoz (anita_p)');
    $evento->setExceptions([new \Sentry\ExceptionDataBag(new \RuntimeException('cuenta anita_p sin plan, aviso a ana.perez@ejemplo.cl'))]);

    $limpio = LimpiezaDeEventos::antesDeEnviar($evento, null);

    expect($limpio?->getMessage())->toBe('fallo de [nombre] ([nombre])')
        ->and($limpio?->getExceptions()[0]->getValue())->toBe('cuenta [nombre] sin plan, aviso a [correo]')
        ->and($limpio?->getUser()?->getId())->toBe('7');
});

it('los mensajes técnicos habituales no se tapan', function (string $texto) {
    $evento = Event::createEvent();
    $evento->setExceptions([new \Sentry\ExceptionDataBag(new \RuntimeException($texto))]);

    expect(LimpiezaDeEventos::antesDeEnviar($evento, null)?->getExceptions()[0]->getValue())->toBe($texto);
})->with([
    'No query results for model [App\\Models\\Meal] 42',
    'Call to undefined method App\\Http\\Controllers\\MealController::foo()',
    'Undefined array key "kcal"',
    'SQLSTATE[23505]: Unique violation',
    'cURL error 28: Operation timed out after 30001 milliseconds',
]);

it('un evento sin petición ni usuario pasa sin errores', function () {
    $evento = Event::createEvent();

    expect(LimpiezaDeEventos::antesDeEnviar($evento, null))->toBe($evento);
});
```

**Rojo por mutación de la prueba de punta a punta** (después de tener el código en verde y **antes** del bloque de Verificación, que tiene que quedar último):
1. Comentar en `config/sentry.php` las dos líneas `'before_send' => …` y `'before_send_transaction' => …` (anteponer `// `).
2. Registrar: `bash $S/verificar.sh sentry-sin-cuerpos 1 --rojo '~/bin/carga-segura sentry-1-mut -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_sentry tests/Feature/ReporteDeErroresSinDatosTest.php --filter=SDK'` (falla porque la cabecera `X-Hefesto-Gateway-Signature` no está en la lista de saneo del SDK, `RequestIntegration.php:55-62`).
3. Descomentar las dos líneas y comprobar con `grep -c "^    .before_send" config/sentry.php`, que tiene que dar `2`.
4. Recién entonces, el bloque de Verificación completo. Si la firma de `TransportInterface`, `Result`, `ResultStatus`, `TransactionContext`, `Scope::setUser/removeUser` o `Hub::startTransaction` del vendor difiere de la prueba, se ajusta el armado de la prueba (la clase anónima y las llamadas al hub y al scope) a la firma real sin cambiar las aserciones. `Scope::setUser` de 4.30 acepta un arreglo (`vendor/sentry/sentry/src/State/Scope.php:254-262`).

**Antes del código:** leer `.ai/rules/index.md` y las reglas que cubran `config/sentry.php`, `app/Providers/AppServiceProvider.php` y `tests/**` (al menos `.ai/rules/configuracion.md`, `.ai/rules/tests.md`, `.ai/rules/octane.md`, `.ai/rules/middleware-del-panel.md` y `.ai/rules/proxies-y-limites-por-ip.md`).

**Código:**

- `config/sentry.php` nuevo: copia de `vendor/sentry/sentry-laravel/config/sentry.php` (con sus comentarios) y estos cambios:
  - `'send_default_pii' => false,` (constante, sin `env`);
  - `'max_request_body_size' => 'never',` (constante, agregar la clave; exactamente `'never'`, nunca `'none'` aunque el SDK lo acepte);
  - `'enable_logs' => false,` (constante);
  - `breadcrumbs.sql_bindings` y `tracing.sql_bindings` en `false` (constantes, sin `env`);
  - `breadcrumbs.http_client_requests` y `tracing.http_client_requests` en `false` (constantes, sin `env`);
  - `breadcrumbs.command_info` en `false` (constante): la miga `artisan.command` guarda la línea de comando completa (`Features/ConsoleIntegration.php:44-46,59-62,81-88`), que puede llevar correos o RUT;
  - `tracing.redis_commands` en `false` (constante): los spans de Redis llevan las claves del `RateLimiter`;
  - `breadcrumbs.livewire` en `false` (constante): `LivewirePackageIntegration.php:129-137,161-170,215-243` registra las propiedades públicas, los parámetros de `mount` y los argumentos de `call` del panel (correos, datos de cuenta);
  - `breadcrumbs.notifications` y `tracing.notifications` en `false` (constantes): `NotificationsIntegration.php:79-96` registra el destinatario literal de las notificaciones *on-demand* (correo o teléfono);
  - `breadcrumbs.cache` y `tracing.cache` en `false` (constantes, sin `env`): las migas y spans de caché llevan la clave, y las claves del `RateLimiter` suelen llevar correo o IP;
  - `breadcrumbs.logs` en `false` (constante, sin `env`): cada `Log::*` se volvía una miga con su contexto (`vendor/sentry/sentry-laravel/src/Sentry/Laravel/EventHandler.php:245-251`);
  - `'before_send' => [\App\Support\Observability\LimpiezaDeEventos::class, 'antesDeEnviar'],` y `'before_send_transaction'` igual;
  - encima de esas claves, un comentario corto: las trazas de Calify llevan datos de salud y de cuenta; estas opciones no se abren por entorno (Ley 21.719); ver `LimpiezaDeEventos`.
- `app/Providers/AppServiceProvider.php`, en `register()` (`:72`), al principio: la máscara de valores en cada conexión, sin tocar `config/database.php` (ese archivo solo define `default`, `:24-28`, y la unión de config de Laravel es superficial, `LoadConfiguration.php:122`: declarar una conexión ahí la reemplazaría entera):
  ```php
  // Los mensajes de QueryException no llevan los valores de la consulta (correos, datos de salud): ni en Sentry ni en laravel.log.
  foreach (array_keys((array) config('database.connections')) as $conexion) {
      config(["database.connections.{$conexion}.mask_bindings_in_exception_messages" => true]);
  }
  ```
  Laravel la lee en `vendor/laravel/framework/src/Illuminate/Database/Connection.php:871` y con ella `QueryException::formatMessage` (`QueryException.php:89`) no sustituye los valores. Fijarla en `register()` le gana a `DB_MASK_BINDINGS` del entorno (`vendor/laravel/framework/config/database.php:41,63,84,103`). `LimpiezaDeEventos` queda como segunda capa (el `DETAIL` de Postgres no lo tapa la máscara).
- `app/Support/Observability/LimpiezaDeEventos.php` (la limpieza vale igual para errores y transacciones: `before_send_transaction` apunta al mismo método; la prueba «una transacción real del SDK…» lo comprueba de punta a punta): `final class` con `public static function antesDeEnviar(\Sentry\Event $evento, ?\Sentry\EventHint $pista): ?\Sentry\Event` que:
  - en la petición (`getRequest()`), quita `data`, `cookies`, `query_string` y `env`; deja la `url` sin query ni fragmento y con la **ruta saneada** (abajo); deja en `headers` solo `Accept`, `Content-Type`, `Content-Length` y `User-Agent` (comparación sin mayúsculas); conserva `method`;
  - en el usuario: `$usuario = $evento->getUser(); $evento->setUser($usuario?->getId() !== null ? UserDataBag::createFromUserIdentifier($usuario->getId()) : null);`;
  - vacía `extra` (`$evento->setExtra([])`): ahí sale el contexto de los logs. Vaciarlo es más estricto que taparlo y cubre los datos extra con nombres o teléfonos;
  - **saneo de ruta** (método privado estático `rutaSegura(string $ruta): string`): separa por `/` y, para cada segmento no vacío, sobre `rawurldecode($segmento)`: si contiene `@` → `[correo]`; si es un RUT → `[rut]`; si es solo dígitos → `[id]`; si es un UUID (`/^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/i`) o un ULID (`/^[0-9A-HJKMNP-TV-Z]{26}$/i`) → `[id]`; si `tapar()` lo cambia (teléfono o nombre) → `[telefono]` o `[nombre]` según el marcador que deje; si no, el segmento original sin decodificar. `v1`/`v2` no son solo dígitos y quedan igual. Se aplica a la ruta de la `url` (con `parse_url`, reconstruyendo `esquema://host[:puerto]` + ruta) y al nombre de la transacción (`getTransaction()`/`setTransaction()`), solo a la parte desde el primer `/`, para conservar el método (`GET /…`);
  - tapa el contexto `laravel`: `if (array_key_exists('laravel', $evento->getContexts())) { $evento->setContext('laravel', ['omitido' => true]); }` (`Event.php:638-642` ignora un arreglo vacío y no hay forma de quitar un contexto): `LaravelContextIntegration.php:33` mete ahí `Context::all()` en cada evento y transacción;
  - **literales de la persona:** antes de reducir el usuario a su id, guarda `name`, `username` y `email` del `UserDataBag` original (los no vacíos y de 3 caracteres o más) como pares `[literal, marcador]`: `name` y `username` con `[nombre]`, `email` con `[correo]`. Se ordenan por largo descendente del literal y se reemplazan sin mayúsculas **con soporte UTF-8**: `preg_replace('/'.preg_quote($literal, '/').'/iu', $marcador, $texto)`. Nunca `str_ireplace`, que solo pliega ASCII y dejaría pasar «ana pérez» si el nombre es «ANA PÉREZ». `name` llega por `getMetadata()['name']` o por el getter que exista en 4.30 (el implementador lo confirma en `vendor/sentry/sentry/src/UserDataBag.php`);
  - **depurador** (método privado estático `tapar(string $texto, array $literales = []): string` con `@param list<array{0: string, 1: string}> $literales` (pares `[literal, marcador]`, ya ordenados)), en este orden: (a) los literales de la persona; (b) correos (`/[A-Z0-9._%+-]+@[A-Z0-9.-]+\.[A-Z]{2,}/i` → `[correo]`); (c) RUT chilenos con o sin puntos (`/\b\d{1,2}\.?\d{3}\.?\d{3}-[\dkK]\b/` → `[rut]`); (d) teléfonos (`[telefono]`): celular chileno `/(?<![\w\d])(?:\+?56[\s-]?)?9[\s-]?\d{4}[\s-]?\d{4}(?!\d)/` y cualquier número que empiece con `+` y tenga entre 8 y 15 dígitos con espacios o guiones `/\+\d(?:[\s-]?\d){7,14}(?!\d)/`; (e) nombres (`[nombre]`): dos o más palabras seguidas que empiezan con mayúscula, con tildes y ñ, separadas por espacios (`/(?<!\p{L})\p{Lu}[\p{Ll}\p{Lu}]+(?:[ \t]+\p{Lu}[\p{Ll}\p{Lu}]+)+(?!\p{L})/u`; con lookarounds de `\p{L}` y no con `\b`, que en PCRE sin `(*UCP)` corta en las letras con tilde). La regla (e) tapa también frases como «Paciente Ana Pérez» enteras: es a propósito (falla hacia tapar). No toca identificadores con `\`, `::`, `_` o `[]`, que es como se ven los mensajes técnicos; la prueba «los mensajes técnicos habituales no se tapan» lo fija y, si algún caso de ella falla con la regla, se ajusta la regla y no la prueba. Se aplica, **al final de la limpieza**, a: `getMessage()` (si no es null), el `getValue()` de cada `ExceptionDataBag`, el mensaje de cada miga, cada valor de `getTags()` (con `setTags`) y, recorriendo de forma recursiva, cada string de cada contexto de `getContexts()` (con `setContext` por contexto; un contexto que queda vacío se deja como `['omitido' => true]`). Es la red de seguridad para mensajes de excepciones arbitrarias (`RuntimeException('ana@…')`) que el resto de la limpieza no toca;
  - reconstruye cada miga sin metadata, como segunda capa ante integraciones que se agreguen después: `new \Sentry\Breadcrumb($b->getLevel(), $b->getType(), $b->getCategory(), $b->getMessage(), [], $b->getTimestamp())`, y reemplaza la lista con el setter de migas de `Event` (el implementador confirma su nombre en `vendor/sentry/sentry/src/Event.php`; la prueba usa `setBreadcrumb`);
  - en cada `ExceptionDataBag` de `$evento->getExceptions()`, cada frame de `getStacktrace()?->getFrames()` queda con `setVars([])` (`Frame.php:249`): `FrameBuilder.php:111,172-206` mete ahí los argumentos del backtrace y hoy solo los tapa `zend.exception_ignore_args` (`docker/php-seguridad.ini:34`), que depende de la imagen. Si la firma de `Frame`/`Stacktrace` del vendor difiere de la prueba, se ajusta el armado sin cambiar la aserción;
  - si la cadena de `$pista?->exception` (ella y sus `getPrevious()`) contiene una `Illuminate\Database\QueryException` `$consulta`, con `$texto = sprintf('SQLSTATE[%s]: %s', $consulta->errorInfo[0] ?? (string) $consulta->getCode(), $consulta->getSql())`:
    - se reescribe con `$texto` todo `ExceptionDataBag` cuyo `getType()` sea `QueryException`, una subclase suya (`is_a($tipo, QueryException::class, true)`) o `PDOException` (o subclase);
    - cualquier otro bag se reescribe con `$texto` solo si su valor contiene (sin mayúsculas, `stripos`) algún binding que cumpla exactamente `(is_string($b) || is_int($b) || is_float($b)) && (string) $b !== ''` (booleanos, `null`, `DateTimeInterface` y demás se ignoran; nunca un `TypeError`);
    - el resto queda intacto. El implementador confirma en `vendor/laravel/framework/src/Illuminate/Database/QueryException.php:58` la firma del constructor (lo usan las pruebas) y en `vendor/sentry/sentry/src/ExceptionDataBag.php:74` `setValue`;
  - si `$evento->getLogger() !== null && $evento->getMessage() !== null` (el evento sale de un canal de log: `SentryHandler.php:202`, `Monolog/Handler.php:63`), reemplaza el mensaje: `$evento->setMessage(sprintf('Mensaje de log omitido (%s).', $evento->getLogger()))`. Un evento sin logger conserva su mensaje;
  - devuelve el mismo evento (nunca `null`: no se descartan errores, se limpian).
  - PHPDoc de la clase con el porqué (máximo 7 líneas; incluye que las migas pierden su metadata y los frames sus argumentos), que diga que del usuario se conserva solo el id interno, como pseudónimo para correlacionar errores (Ley 21.719).

**Rojo** (antes del código; debe fallar):
```
~/bin/carga-segura sentry-1-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_sentry tests/Feature/ReporteDeErroresSinDatosTest.php
```

**Verificación** (en este orden: Pint con arreglo, pruebas, `pint --test`, PHPStan):
```
~/bin/carga-segura sentry-1-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint config/sentry.php app/Providers/AppServiceProvider.php app/Support/Observability/LimpiezaDeEventos.php tests/Feature/ReporteDeErroresSinDatosTest.php
~/bin/carga-segura sentry-1 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_sentry tests/Feature/ReporteDeErroresSinDatosTest.php tests/Feature/CandadosDelEcosistemaTest.php
~/bin/carga-segura sentry-1-pint-test -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test config/sentry.php app/Providers/AppServiceProvider.php app/Support/Observability/LimpiezaDeEventos.php tests/Feature/ReporteDeErroresSinDatosTest.php
~/bin/carga-segura sentry-1-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Observability/LimpiezaDeEventos.php app/Providers/AppServiceProvider.php
```
(`config/sentry.php` no pasa por PHPStan: `phpstan.neon:19-21` analiza solo `app` y `tools`, igual que la verificación final.)

**CHANGELOG.md:** inmediatamente después de la línea 10 (`- Devolución pendiente: …`), antes de la línea en blanco y fuera de cualquier subsección `###`, la línea exacta:

```text
- Reporte de errores: no manda cuerpos de petición, cookies, cabeceras sensibles, query, migas ni mensajes de log, datos de formularios del panel, destinatarios de notificaciones, correos, RUT, teléfonos ni nombres en mensajes, tags, contextos o en la ruta de la url y de la transacción, ni identificadores en la ruta, argumentos de funciones ni de artisan, claves de caché o de Redis, contexto de Laravel, valores de consultas SQL ni datos de la persona (solo su id interno), y esas opciones ya no se abren por entorno.
```

**Antes del commit** (los tres archivos son nuevos y `git commit --only` no acepta rutas sin seguimiento): `git add -- config/sentry.php app/Support/Observability/LimpiezaDeEventos.php tests/Feature/ReporteDeErroresSinDatosTest.php`.

**Commit:** `fix(errores): el reporte de errores no manda cuerpos ni datos personales y no se abre por entorno` -- `config/sentry.php app/Providers/AppServiceProvider.php app/Support/Observability/LimpiezaDeEventos.php tests/Feature/ReporteDeErroresSinDatosTest.php CHANGELOG.md`

## Verificación final (la registra el arquitecto)

```
~/bin/carga-segura sentry-final -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_sentry_final tests/Feature/ReporteDeErroresSinDatosTest.php tests/Feature/CandadosDelEcosistemaTest.php tests/Feature/Calify
~/bin/carga-segura sentry-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
~/bin/carga-segura sentry-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test
~/bin/carga-segura sentry-rtf -- red-team-fuzzer --base 2781858 .
~/bin/carga-segura sentry-upd -- universal-pattern-detector --with-semgrep .
```

## Fuera de alcance

- Adónde se reporta (`ReporteDeErrores::vaADestinoPropio`, paquete `hefesto/laravel-shared`): no cambia.
- Nombres de una sola palabra («Ana») o escritos en minúsculas, y datos de salud en texto libre, dentro de mensajes de excepciones arbitrarias: no se pueden detectar con fiabilidad por patrón. El depurador tapa correo, RUT, teléfonos, secuencias de dos o más palabras con mayúscula y los literales del usuario del evento; `extra` se vacía, las migas de log quedan apagadas y el mensaje de un evento de log se omite. Reemplazar todo mensaje de excepción por uno genérico se descartó porque deja a Sentry sin diagnóstico; queda como opción si César lo prefiere.
- `.env.example` no declara ninguna variable `SENTRY_*` (comprobado): no hay líneas que borrar; la prueba 2 lo fija.
- Las demás variables `SENTRY_*` (`sample_rate`, `traces_sample_rate`, `environment`, `release`, y las migas o spans no listados en la prueba 2) quedan abiertas por entorno a propósito: no transportan datos personales, y las migas igual pierden su metadata en `LimpiezaDeEventos`.
- Llevar esto al paquete compartido para los demás sistemas: decisión aparte.
- La suite completa corre en GitHub con `ci-github.sh` sobre el commit publicado.

## Crítica externa

Sellado con crítica externa: `.superpowers/minimax/sentry-sin-cuerpos/critica-otra-casa.md` (agy cuenta 1 directo, Google/Gemini, 2026-12-06 20:13, sobre el plan 7e46f999: `CRITICA: OK`). Rondas previas: `critica-otra-casa-r1.md`, `critica-otra-casa-r2.md` (Copilot 2) y `critica-otra-casa-r3-agy1.md` (agy).

Sus dos observaciones de forma son obligatorias para el constructor y no cambian ninguna prueba:
- en la reescritura de excepciones envolventes por bindings de `QueryException`, `mb_stripos` en lugar de `stripos`;
- `rutaSegura()` llama `tapar($decodificado, $literales)`, con los literales de la persona del evento.

Cambio posterior a la crítica: solo se incorporan las 2 observaciones de forma de agy como obligatorias (dev-8e lo acepta, 6-dic).

PLAN_LISTO
