# Plan: endurecimiento de la API de ferias (hallazgos de la auditoría del 2026-10-23)

Repo `/home/cesar/Dev/muni/ferias-api-graneros`, rama `feature/claude-api-inscripciones` (sobre lo ya construido del
plan `api-inscripciones`). Reglas: TDD con los tests de este plan EXACTOS primero; commit por tarea con
`git commit --only -- <rutas>`, español Conventional Commits (`security(...)`), sin Co-Authored-By, sin push; Pint y
PHPStan limpios (sin `PHPSTAN_HOOK_OMITIR`); verificación con
`2>&1 | tee -a .superpowers/minimax/api-endurecimiento/verificacion.txt`. Los contenedores ya están arriba
(`make up`; override local de red en `docker-compose.override.yml`, no versionado: no tocarlo). Tests:
`docker compose exec -T app ./vendor/bin/pest` o `./vendor/bin/pest` si la base de pruebas es alcanzable.

Fakes: si un test necesita que el doble falle, agregar a `tests/Fakes/RepositorioFeriasEnMemoria.php` la propiedad
pública `bool $lanzarEnEspejo = false` (lanza `RuntimeException` en `espejo()`) y `bool $lanzarEnCrear = false`.

## Tarea 1 — A1 (ALTO): sin enlaces ni Markdown del usuario en los correos oficiales

- `NormalizadorInscripcion`: `nombrePersona` debe cumplir `^[\p{L}\p{M}' .-]{3,120}$` (u) tras recortar espacios; si
  no, error "Ingresa tu nombre completo (solo letras, espacios, apóstrofo, punto o guion)." `giro`, `direccion`,
  `comunaOrigen`: quitar `[ ] ( ) < > * _ # \` | ~` y `http(s)://…` (reemplazar por vacío) antes de guardar.
- Notificaciones: todo valor de usuario que vaya a `greeting`/`line`/`subject` pasa por un helper
  `App\Ferias\TextoSeguro::paraCorreo(string): string` que escapa con barra invertida los caracteres Markdown
  `\ ` * _ { } [ ] ( ) # + - . ! | > <` y elimina saltos de línea. Ningún `action()` con URL de usuario.
- Tests EXACTOS — `tests/Feature/Ferias/CorreoSinInyeccionTest.php`:
```php
<?php
// tests/Feature/Ferias/CorreoSinInyeccionTest.php — no modificar sin el arquitecto.
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorAppCheck;
use App\Notifications\InscripcionRecibida;
use App\Notifications\PuestoAsignado;
use Illuminate\Notifications\AnonymousNotifiable;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\AppCheckFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;

beforeEach(function () {
    Cache::flush();
    $this->repo = new RepositorioFeriasEnMemoria;
    $this->repo->espejos = ['f1' => ['nombre' => 'Feria 1', 'abierta' => true, 'rubros' => []]];
    app()->instance(RepositorioFerias::class, $this->repo);
    app()->instance(VerificadorAppCheck::class, new AppCheckFalso(validos: ['token-ok']));
    Notification::fake();
});

it('un nombre con enlace Markdown se rechaza y no sale ningún correo', function () {
    enviarInscripcion(datosInscripcion(['nombrePersona' => '[Paga aqui](https://evil.example/p)']))
        ->assertStatus(422)->assertJsonPath('codigo', 'validacion');
    enviarInscripcion(datosInscripcion(['nombrePersona' => 'Ana https://evil.example']))->assertStatus(422);
    Notification::assertNothingSent();
});

it('acepta nombres reales con tildes, ñ, apóstrofo y guion', function () {
    enviarInscripcion(datosInscripcion(['nombrePersona' => "María José O'Higgins Núñez-Pérez"]))->assertCreated();
});

it('el correo nunca contiene un enlace que venga del input', function () {
    $html = (string) (new InscripcionRecibida('INS-ABC234', '[Feria](https://evil.example)', '[x](https://evil.example)'))
        ->toMail(new AnonymousNotifiable)->render();
    expect($html)->not->toContain('href="https://evil.example');

    $html2 = (string) (new PuestoAsignado('[F](https://evil.example)', '[x](https://evil.example)', [['sector' => '[S](https://evil.example)', 'numero' => 5]]))
        ->toMail(new AnonymousNotifiable)->render();
    expect($html2)->not->toContain('href="https://evil.example');
});
```
(Si los constructores de las notificaciones tienen otra firma, adaptarlos a esta: `InscripcionRecibida(string
$numero, string $feria, string $nombre)` y `PuestoAsignado(string $feria, string $nombre, array $puestos)`.)

## Tarea 2 — M2 (MEDIO): no revelar si un RUT ya está inscrito

- Duplicado → **201 con el mismo cuerpo y forma que un alta** (`numero` aleatorio nuevo, no guardado), y se encola
  `App\Notifications\IntentoDuplicado` al **correo ya guardado** de esa inscripción (texto: "Recibimos otro intento de
  inscripción con tu RUT en {feria}. Si no fuiste tú, avisa a la municipalidad." sin datos del intento).
  No se envía `InscripcionRecibida` al correo del intento.
- Reemplazar en `tests/Feature/Ferias/InscripcionesApiTest.php` SOLO el test `it('RUT duplicado en la misma feria', …)`
  por este (exacto):
```php
it('RUT duplicado: responde igual que un alta y avisa solo al correo original', function () {
    enviarInscripcion(datosInscripcion(['email' => 'ana@correo.cl']))->assertCreated();
    enviarInscripcion(datosInscripcion(['email' => 'otra@correo.cl']))
        ->assertCreated()
        ->assertJsonPath('ok', true)
        ->assertJsonPath('mensaje', 'Inscripción recibida. Te enviamos la confirmación a tu correo.')
        ->assertJsonMissingPath('codigo');
    expect($this->repo->inscripciones['f1']['123456785']['email'])->toBe('ana@correo.cl');
    Notification::assertSentOnDemandTimes(InscripcionRecibida::class, 1);
    Notification::assertSentOnDemand(\App\Notifications\IntentoDuplicado::class,
        fn ($n, $c, $to) => $to->routes['mail'] === 'ana@correo.cl');
    Notification::assertNotSentOnDemand(InscripcionRecibida::class,
        fn ($n, $c, $to) => $to->routes['mail'] === 'otra@correo.cl');
});
```
- La "ocupación" de un RUT ajeno se mitiga en la mesa (verificación de cédula al asignar) — fuera de este plan.

## Tarea 3 — M1 + B2 (IP real y límite atómico)

- `ipReal`: usar `CF-Connecting-IP` solo si `REMOTE_ADDR` está en los proxies confiables **y** el valor pasa
  `filter_var(…, FILTER_VALIDATE_IP)`; si no, `$request->ip()`. IPv6 → clave por prefijo /64.
- Clave del limitador: `hash_hmac('sha256', $clave, config('app.key'))`. Conteo atómico con `RateLimiter::attempt()`
  (o `increment` y comparar), 5/10 min y 20/día como antes.
- README-despliegue: Caddy del host debe aceptar el sitio solo desde rangos de Cloudflare (ya existe
  `origen-solo-cloudflare.sh` para el 443) y no reenviar `CF-Connecting-IP` si la conexión no viene de Cloudflare.
- Tests EXACTOS — `tests/Feature/Ferias/IpRealTest.php`:
```php
<?php
// tests/Feature/Ferias/IpRealTest.php — no modificar sin el arquitecto.
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorAppCheck;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\AppCheckFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;

const RUTS_IP = ['11.111.111-1', '22.222.222-2', '33.333.333-3', '44.444.444-4', '55.555.555-5', '12.345.678-5'];

beforeEach(function () {
    Cache::flush();
    $this->repo = new RepositorioFeriasEnMemoria;
    $this->repo->espejos = ['f1' => ['nombre' => 'Feria 1', 'abierta' => true, 'rubros' => []]];
    app()->instance(RepositorioFerias::class, $this->repo);
    app()->instance(VerificadorAppCheck::class, new AppCheckFalso(validos: ['token-ok']));
    Notification::fake();
});

it('CF-Connecting-IP basura no abre cubos nuevos', function () {
    foreach (RUTS_IP as $i => $rut) {
        $r = test()->withServerVariables(['REMOTE_ADDR' => '127.0.0.1'])
            ->withHeaders(['X-Firebase-AppCheck' => 'token-ok', 'CF-Connecting-IP' => "basura-{$i}"])
            ->postJson('/api/v1/inscripciones/f1', datosInscripcion(['rut' => $rut]));
    }
    $r->assertStatus(429);
});

it('IPv6 de un mismo /64 comparte límite', function () {
    foreach (RUTS_IP as $i => $rut) {
        $r = test()->withServerVariables(['REMOTE_ADDR' => '127.0.0.1'])
            ->withHeaders(['X-Firebase-AppCheck' => 'token-ok', 'CF-Connecting-IP' => '2001:db8:1:2::'.($i + 1)])
            ->postJson('/api/v1/inscripciones/f1', datosInscripcion(['rut' => $rut]));
    }
    $r->assertStatus(429);
});
```

## Tarea 4 — M3 + B1 (fallos sin fuga de datos y JWKS robusto)

- `config/sentry.php`: `'max_request_body_size' => 'none'`. `espejo()` y `crearInscripcion()` dentro de try/catch →
  503 `{ok:false, codigo:"servicio", mensaje:"Servicio no disponible. Intenta nuevamente en unos minutos."}`; fallo al
  encolar el correo tras escribir → se registra (sin PII) y se responde 201 igual.
- `VerificadorJwks`: token vacío o sin tres segmentos → falso sin red; fallo del JWKS se cachea 30 s; no cachear un
  JWKS sin `keys` no vacío; `kid` desconocido → una sola re-descarga forzada.
- Tests EXACTOS — `tests/Feature/Ferias/FallosSinFugaTest.php`:
```php
<?php
// tests/Feature/Ferias/FallosSinFugaTest.php — no modificar sin el arquitecto.
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorAppCheck;
use App\Ferias\Firebase\AppCheckJwks;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\AppCheckFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;

beforeEach(function () {
    Cache::flush();
    $this->repo = new RepositorioFeriasEnMemoria;
    $this->repo->espejos = ['f1' => ['nombre' => 'Feria 1', 'abierta' => true, 'rubros' => []]];
    app()->instance(RepositorioFerias::class, $this->repo);
    app()->instance(VerificadorAppCheck::class, new AppCheckFalso(validos: ['token-ok']));
    Notification::fake();
});

it('si Firestore falla al leer la feria responde 503 sin detalles', function () {
    $this->repo->lanzarEnEspejo = true;
    enviarInscripcion(datosInscripcion())->assertStatus(503)->assertJsonPath('codigo', 'servicio')
        ->assertJsonMissingPath('exception')->assertJsonMissingPath('trace');
});

it('si Firestore falla al escribir responde 503', function () {
    $this->repo->lanzarEnCrear = true;
    enviarInscripcion(datosInscripcion())->assertStatus(503)->assertJsonPath('codigo', 'servicio');
});

it('Sentry no adjunta cuerpos de petición', function () {
    expect(config('sentry.max_request_body_size'))->toBe('none');
});

it('App Check: token vacío o mal formado no sale a la red', function () {
    Http::fake();
    $v = app(AppCheckJwks::class);
    expect($v->verificar(''))->toBeFalse()->and($v->verificar('abc'))->toBeFalse();
    Http::assertNothingSent();
});

it('JWKS caído: falla cerrado y cachea el fallo', function () {
    Http::fake(['*' => Http::response('caído', 500)]);
    $v = app(AppCheckJwks::class);
    expect($v->verificar('a.b.c'))->toBeFalse()->and($v->verificar('a.b.c'))->toBeFalse();
    Http::assertSentCount(1);
});
```

## Tarea 5 — B3, B4, B5

- notificar-asignacion: exigir `activo === true` (estricto); log `info` con `uid`, `feria`, `hash_hmac` del rutId y
  resultado; limitar a 10/min por uid; si la inscripción ya tiene `notificadoEn`, responder 200 `{ok:true,
  yaNotificado:true}` sin reenviar (salvo `?forzar=1`); tras enviar, actualizar `notificadoEn` vía repositorio
  (agregar método `marcarNotificado(string $feriaId, string $rutId): void` al contrato y a los dos repositorios).
- `ApiExigeSegundoFactorTest`: excepción por **nombre exacto de ruta y método**, no por prefijo.
- Rutas: `->where('feriaId', '[A-Za-z0-9_-]{1,64}')->where('rutId', '[0-9]{7,8}[0-9K]')`. `FirestoreRest`:
  `rawurlencode` de cada segmento de ruta de documento.
- Tests EXACTOS — `tests/Feature/Ferias/RutasEstrictasTest.php`:
```php
<?php
// tests/Feature/Ferias/RutasEstrictasTest.php — no modificar sin el arquitecto.
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorIdToken;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Route;
use Tests\Fakes\IdTokenFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;

it('las únicas rutas api/v1 son estas dos POST', function () {
    $rutas = collect(Route::getRoutes())->filter(fn ($r) => str_starts_with($r->uri(), 'api/v1/'));
    expect($rutas->map(fn ($r) => $r->getName())->sort()->values()->all())
        ->toBe(['ferias.inscripciones.notificar-asignacion', 'ferias.inscripciones.store']);
    $rutas->each(fn ($r) => expect(array_diff($r->methods(), ['POST', 'OPTIONS']))->toBe([]));
});

it('ids con caracteres raros no llegan al repositorio', function () {
    test()->postJson('/api/v1/inscripciones/'.rawurlencode('f1?x=1'), [])->assertNotFound();
    test()->postJson('/api/v1/inscripciones/'.rawurlencode('..'), [])->assertNotFound();
    test()->postJson('/api/v1/inscripciones/f1/'.rawurlencode('../x').'/notificar-asignacion')->assertNotFound();
});

it('usuario con activo no booleano no notifica, y no se reenvía dos veces', function () {
    Notification::fake();
    $repo = new RepositorioFeriasEnMemoria;
    $repo->usuarios = ['uZ' => ['rol' => 'admin', 'activo' => 0], 'uA' => ['rol' => 'admin', 'activo' => true]];
    $repo->inscripciones['f1']['123456785'] = ['nombrePersona' => 'Ana', 'email' => 'ana@correo.cl', 'estado' => 'asignado',
        'puestosAsignados' => [['sector' => 'Sector Molino', 'numero' => 5]]];
    app()->instance(RepositorioFerias::class, $repo);
    app()->instance(VerificadorIdToken::class, new IdTokenFalso(['tok-z' => 'uZ', 'tok-a' => 'uA']));
    $url = '/api/v1/inscripciones/f1/123456785/notificar-asignacion';
    test()->withToken('tok-z')->postJson($url)->assertForbidden();
    test()->withToken('tok-a')->postJson($url)->assertOk();
    test()->withToken('tok-a')->postJson($url)->assertOk()->assertJsonPath('yaNotificado', true);
    Notification::assertSentOnDemandTimes(\App\Notifications\PuestoAsignado::class, 1);
});
```

## Verificación final
Suite completa Pest verde (incluida la del scaffold, con la base de pruebas del contenedor), PHPStan 0 errores,
`FirestoreRest` contra el emulador verde. Todo a `verificacion.txt`.

## Fuera de alcance
Doble opt-in por correo (decisión pendiente de César), cambios al scaffold u otros repos (el `max_request_body_size`
del scaffold y de 6 repos se propaga aparte), infraestructura del VPS.

PLAN_LISTO
