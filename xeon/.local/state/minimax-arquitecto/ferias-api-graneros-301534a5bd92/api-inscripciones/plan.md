# Plan: API de inscripciones de ferias (Laravel 13, TDD) — `ferias-api-graneros`

Repo: `/home/cesar/Dev/muni/ferias-api-graneros` (generado con el scaffold municipal), rama
`feature/claude-api-inscripciones` (desde `develop`). Se despliega en el VPS municipal (isla Docker detrás del Caddy
del host, Cloudflare naranja). Diseño general: `/tmp/ai-worktrees/venta-puestos-clon-firebase/docs/superpowers/specs/2026-10-23-inscripciones-online-design.md`.

Qué hace la API (y nada más):
1. `POST /api/v1/inscripciones/{feriaId}` (público): verifica el token de **App Check** de Firebase, limita por IP,
   valida (RUT con DV), escribe en Firestore (`ferias/{feriaId}/inscripciones/{rutId}`) solo si la feria tiene
   `inscripciones_publicas/{feriaId}.abierta == true` y el RUT no está inscrito, y encola el correo de confirmación.
2. `POST /api/v1/inscripciones/{feriaId}/{rutId}/notificar-asignacion` (funcionarios): verifica el **ID token de
   Firebase** (Bearer), exige `usuarios/{uid}` con `rol` devs|admin y `activo != false`, y encola el correo "puesto
   asignado" si la inscripción está `asignado`.
No hay base de datos propia para estos datos: Firestore es la fuente. No se guarda PII en MariaDB ni en logs.

Reglas para el constructor:
- TDD estricto: los tests de este plan se copian EXACTOS primero (rojo), luego el código (verde). Commit local por
  tarea con `git commit --only -- <rutas>`, mensaje en español Conventional Commits, SIN Co-Authored-By, sin push.
- El pre-commit corre Pint y PHPStan (nivel del repo, debe quedar 0 errores). No usar `PHPSTAN_HOOK_OMITIR`.
- Verificación: `2>&1 | tee -a .superpowers/minimax/api-inscripciones/verificacion.txt`. Tests:
  `./vendor/bin/pest` (local, PHP 8.4) y `./vendor/bin/phpstan analyse --memory-limit=2G`.
- Seguir las convenciones del scaffold (comentarios en español con el porqué, `declare(strict_types=1)` si el repo lo
  usa, Form Requests, Notifications `ShouldQueue`). No tocar el panel Filament ni la landing salvo lo indicado.
- Sin dependencias nuevas salvo las de este plan. `firebase/php-jwt` ya viene vía `laravel-muni-shared`; si no
  está como dependencia directa, agregarla a `composer.json` con la versión ya resuelta en `composer.lock`.
  Para Firestore REST: `google/auth` (versión estable actual que resuelva con el resto; fijarla).

## Diagnóstico

- `routes/api.php` del scaffold mete todo bajo `['web','auth','mfa','sin-cache']`, y
  `tests/Feature/ApiExigeSegundoFactorTest.php` vigila que toda ruta `api/*` exija segundo factor. Las rutas públicas
  de esta API son una excepción deliberada: van en `routes/ferias.php`, registradas en `bootstrap/app.php` con su
  propio grupo (`api` stateless, sin sesión ni CSRF), prefijo `api/v1`, y el test del scaffold se ajusta para
  **excluir explícitamente y solo** `api/v1/inscripciones*` (con comentario del porqué). Leer ese test antes.
- Correo: `config/mail.php` + `laravel-muni-shared` aportan el mailer `graph` (Microsoft Graph, remitente
  `no-reply@municipalidadgraneros.cl`). Usarlo tal cual (`MAIL_MAILER=graph` en producción); en tests `Notification::fake()`.
- Producción: `docker-compose.prod.yml` publica la app en `127.0.0.1:8000:8000`. Esta isla usa `127.0.0.1:8070:8000`.
- Proxy: Cloudflare → Caddy del host → contenedor. La IP real del cliente viene en `CF-Connecting-IP`; confiar en ella
  solo detrás de los proxies confiables (`TRUSTED_PROXIES` del scaffold).

## Tarea 1 — Contratos, fakes y validación (dominio puro)

Archivos: `app/Ferias/Contratos/{VerificadorAppCheck,VerificadorIdToken,RepositorioFerias}.php`,
`app/Ferias/Rut.php`, `app/Ferias/NormalizadorInscripcion.php`, `tests/Fakes/{AppCheckFalso,IdTokenFalso,RepositorioFeriasEnMemoria}.php`,
`tests/Unit/Ferias/RutTest.php`, `tests/Unit/Ferias/NormalizadorInscripcionTest.php`.

Contratos (firmas exactas):
```php
interface VerificadorAppCheck { public function verificar(string $token): bool; }
interface VerificadorIdToken { /** @return string|null uid */ public function verificar(string $idToken): ?string; }
interface RepositorioFerias {
    /** @return array<string,mixed>|null espejo público de la feria */
    public function espejo(string $feriaId): ?array;
    /** Crea la inscripción solo si no existe. false si ya existía. creadoEn lo pone el servidor de Firestore. */
    public function crearInscripcion(string $feriaId, string $rutId, array $doc): bool;
    /** @return array<string,mixed>|null */
    public function inscripcion(string $feriaId, string $rutId): ?array;
    /** @return array<string,mixed>|null */
    public function usuario(string $uid): ?array;
}
```
Fakes (API usada por los tests de la Tarea 3): `new AppCheckFalso(validos: ['token-ok'])`;
`new IdTokenFalso(['tok-a' => 'uA'])`; `RepositorioFeriasEnMemoria` con propiedades públicas
`array $espejos = []` (feriaId → espejo), `array $inscripciones = []` (feriaId → rutId → doc), `array $usuarios = []`.

Tests EXACTOS:
```php
<?php
// tests/Unit/Ferias/RutTest.php — no modificar sin el arquitecto.
use App\Ferias\Rut;

it('normaliza y valida el dígito verificador', function () {
    expect(Rut::normalizar('12.345.678-5'))->toBe('123456785')
        ->and(Rut::normalizar(' 7.654.321-6 '))->toBe('76543216')
        ->and(Rut::normalizar('12.345.670-k'))->toBe('12345670K')
        ->and(Rut::normalizar('12.345.678-9'))->toBeNull()
        ->and(Rut::normalizar('123'))->toBeNull()
        ->and(Rut::normalizar(''))->toBeNull();
});

it('formatea desde el id normalizado', function () {
    expect(Rut::formatear('123456785'))->toBe('12.345.678-5')
        ->and(Rut::formatear('12345670K'))->toBe('12.345.670-K');
});
```
```php
<?php
// tests/Unit/Ferias/NormalizadorInscripcionTest.php — no modificar sin el arquitecto.
use App\Ferias\NormalizadorInscripcion;

$base = [
    'nombrePersona' => '  Ana Prueba Soto ', 'rut' => '12.345.678-5', 'telefono' => '9 1234 5678',
    'email' => ' Ana@Correo.CL ', 'edad' => '34', 'genero' => 'Femenino', 'giro' => 'Repostería',
    'tipoProcedencia' => 'Local', 'direccion' => 'Calle 1 #23', 'comunaOrigen' => 'Rancagua', 'consentimiento' => true,
];

it('normaliza a un doc listo para Firestore', function () use ($base) {
    [$doc, $errores] = NormalizadorInscripcion::procesar($base);
    expect($errores)->toBe([])->and($doc)->toBe([
        'nombrePersona' => 'Ana Prueba Soto', 'rut' => '12.345.678-5', 'rutId' => '123456785',
        'telefono' => '+56 9 1234 5678', 'email' => 'ana@correo.cl', 'edad' => 34, 'genero' => 'Femenino',
        'giro' => 'Repostería', 'tipoProcedencia' => 'Local', 'direccion' => 'Calle 1 #23',
        'consentimiento' => true, 'consentimientoVersion' => 'v1', 'estado' => 'pendiente',
    ]);
});

it('otra comuna guarda comunaOrigen; opcionales vacíos se omiten', function () use ($base) {
    [$doc] = NormalizadorInscripcion::procesar([...$base, 'tipoProcedencia' => 'Otra Comuna', 'edad' => '', 'genero' => '']);
    expect($doc)->toHaveKey('comunaOrigen', 'Rancagua')->not->toHaveKeys(['direccion', 'edad', 'genero']);
});

it('errores por campo con mensajes en texto', function () use ($base) {
    [$doc, $errores] = NormalizadorInscripcion::procesar([...$base, 'nombrePersona' => 'A', 'rut' => '12.345.678-9',
        'telefono' => '123', 'email' => 'x', 'edad' => '15', 'giro' => '', 'consentimiento' => false]);
    expect($doc)->toBeNull()->and($errores)->toBe([
        'nombrePersona' => 'Ingresa tu nombre completo (mínimo 3 caracteres).',
        'rut' => 'RUT inválido. Revisa el número y el dígito verificador.',
        'telefono' => 'Teléfono inválido. Usa un celular: 9 1234 5678.',
        'email' => 'Correo electrónico inválido.',
        'edad' => 'La edad debe estar entre 18 y 100 años.',
        'giro' => 'Indica el giro o rubro.',
        'consentimiento' => 'Debes aceptar el tratamiento de tus datos para inscribirte.',
    ]);
});

it('recorta largos y no acepta campos desconocidos', function () use ($base) {
    [$doc] = NormalizadorInscripcion::procesar([...$base, 'nombrePersona' => str_repeat('N', 200), 'rol' => 'devs', 'estado' => 'asignado']);
    expect(mb_strlen($doc['nombrePersona']))->toBe(120)->and($doc)->not->toHaveKey('rol')->and($doc['estado'])->toBe('pendiente');
});
```
Reglas del normalizador (idénticas a `app/src/lib/inscripcion.js` del clon): teléfono acepta `912345678`,
`9 1234 5678`, `+56912345678`, `+56 9 1234 5678` → `+56 9 XXXX XXXX`; email minúsculas y trim, regex simple
`^[^@\s]+@[^@\s]+\.[^@\s]+$`; edad entero 18–100 opcional; largos máx: nombre 120, giro 80, dirección 150, comuna 60,
género 30, procedencia 30; `direccion` solo si procedencia `Local`, `comunaOrigen` solo si `Otra Comuna`.

## Tarea 2 — Verificadores JWT (App Check e ID token) con JWKS

Archivos: `app/Ferias/Firebase/AppCheckJwks.php` (implementa VerificadorAppCheck),
`app/Ferias/Firebase/IdTokenJwks.php` (implementa VerificadorIdToken), `config/ferias.php`, tests
`tests/Unit/Ferias/VerificadoresJwtTest.php` (los escribe el constructor, ver criterios).

- Con `firebase/php-jwt`, claves públicas desde JWKS cacheadas 6 h (`Cache::remember`), `Http` de Laravel para bajar:
  - App Check: JWKS `https://firebaseappcheck.googleapis.com/v1/jwks`; RS256; `iss` ==
    `https://firebaseappcheck.googleapis.com/{FIREBASE_PROJECT_NUMBER}`; `aud` (array) contiene
    `projects/{FIREBASE_PROJECT_NUMBER}`; `exp` vigente.
  - ID token: JWKS `https://www.googleapis.com/service_accounts/v1/jwk/securetoken@system.gserviceaccount.com`; RS256;
    `iss` == `https://securetoken.google.com/{FIREBASE_PROJECT_ID}`; `aud` == `FIREBASE_PROJECT_ID`; `sub` no vacío;
    `exp` vigente, `iat` no futuro; devuelve `sub`.
- Cualquier excepción → `false`/`null` (nunca 500). Leeway 60 s.
- `config/ferias.php`: `project_id` (env `FIREBASE_PROJECT_ID`, default `ferias-graneros`), `project_number`
  (env `FIREBASE_PROJECT_NUMBER`, default `806399320643`), `credenciales` (env `FIREBASE_CREDENTIALS`, ruta al JSON de
  la cuenta de servicio), `cors_origenes` (env `FERIAS_CORS_ORIGENES`, coma; default
  `https://ferias.municipalidadgraneros.cl,https://ferias-graneros.web.app`), `limite_por_ip_10min` (5),
  `limite_por_ip_dia` (20), `tiempo_minimo_ms` (4000).
- Tests (criterio de aceptación, escritos por el constructor): generar un par RSA en el test, `Http::fake()` del JWKS
  con esa clave (`kid`), y cubrir: token válido → ok; firma con otra clave → falla; `aud` o `iss` incorrectos → falla;
  vencido → falla; JWKS caído → falla sin excepción. Para App Check y para ID token.
- Bind en un service provider: contratos → implementaciones reales. `RepositorioFerias` → Tarea 4.

## Tarea 3 — Endpoints, rate limit, CORS y correos (feature tests EXACTOS)

Archivos: `routes/ferias.php`, `bootstrap/app.php` (registro), `app/Http/Controllers/Ferias/InscripcionController.php`,
`app/Notifications/{InscripcionRecibida,PuestoAsignado}.php` (`ShouldQueue`, mail en español, sin RUT completo),
`config/cors.php` (paths `api/v1/*`, orígenes de `config('ferias.cors_origenes')`, métodos POST/OPTIONS, headers
`Content-Type, X-Firebase-AppCheck, Authorization`), ajuste de `tests/Feature/ApiExigeSegundoFactorTest.php`.

Contrato HTTP (lo consume el formulario público y el panel del clon):
- `POST /api/v1/inscripciones/{feriaId}` JSON `{nombrePersona, rut, telefono, email, edad?, genero?, giro,
  tipoProcedencia?, direccion?, comunaOrigen?, consentimiento, sitioWeb, abiertoEn}` + header `X-Firebase-AppCheck`.
  - 201 `{ok:true, numero:"INS-XXXXXX", mensaje:"Inscripción recibida. Te enviamos la confirmación a tu correo."}`
  - 401 `{ok:false, codigo:"appcheck", mensaje:"No pudimos verificar el formulario. Recarga la página e intenta de nuevo."}`
  - 403 `{ok:false, codigo:"cerrada", mensaje:"Las inscripciones para esta feria no están abiertas."}`
  - 409 `{ok:false, codigo:"duplicada", mensaje:"Ya existe una inscripción con este RUT para esta feria."}`
  - 422 `{ok:false, codigo:"validacion", errores:{campo:mensaje}}`
  - 429 `{ok:false, codigo:"limite", mensaje:"Demasiados intentos. Espera unos minutos e intenta de nuevo."}`
  - Honeypot (`sitioWeb` no vacío) o `now_ms - abiertoEn < tiempo_minimo_ms`: responde 201 idéntico (con número falso)
    y NO escribe ni envía nada.
  - `numero`: `INS-` + 6 caracteres `[A-Z0-9]` aleatorios (sin 0/O/1/I), se guarda en el doc como `numero`.
  - El rate limit cuenta solo envíos que pasan App Check. Clave por IP real (`CF-Connecting-IP` si viene de proxy
    confiable, si no `request()->ip()`).
- `POST /api/v1/inscripciones/{feriaId}/{rutId}/notificar-asignacion` con `Authorization: Bearer <ID token>`:
  401 sin token o inválido; 403 si el usuario no es devs/admin activo; 404 si no existe la inscripción; 409
  `{codigo:"no_asignada"}` si `estado != asignado`; 200 `{ok:true}` y encola `PuestoAsignado`.
- Logs: nunca nombre, RUT, teléfono ni correo. Solo feriaId, resultado y código.

Test EXACTO — `tests/Feature/Ferias/InscripcionesApiTest.php`:
```php
<?php
// tests/Feature/Ferias/InscripcionesApiTest.php — no modificar sin el arquitecto.
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Contratos\VerificadorAppCheck;
use App\Ferias\Contratos\VerificadorIdToken;
use App\Notifications\InscripcionRecibida;
use App\Notifications\PuestoAsignado;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\AppCheckFalso;
use Tests\Fakes\IdTokenFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;

beforeEach(function () {
    Cache::flush();
    $this->repo = new RepositorioFeriasEnMemoria;
    $this->repo->espejos = [
        'f1' => ['nombre' => 'Feria 1', 'abierta' => true, 'rubros' => ['Bazar']],
        'f2' => ['nombre' => 'Feria 2', 'abierta' => false, 'rubros' => []],
    ];
    app()->instance(RepositorioFerias::class, $this->repo);
    app()->instance(VerificadorAppCheck::class, new AppCheckFalso(validos: ['token-ok']));
    Notification::fake();
});

function datosInscripcion(array $extra = []): array
{
    return array_merge([
        'nombrePersona' => 'Ana Prueba Soto', 'rut' => '12.345.678-5', 'telefono' => '9 1234 5678',
        'email' => 'ana@correo.cl', 'edad' => 34, 'genero' => 'Femenino', 'giro' => 'Bazar',
        'tipoProcedencia' => 'Local', 'direccion' => 'Calle 1', 'consentimiento' => true,
        'sitioWeb' => '', 'abiertoEn' => now()->getTimestampMs() - 10_000,
    ], $extra);
}

function enviarInscripcion(array $datos, string $feria = 'f1', ?string $token = 'token-ok')
{
    $headers = ['Origin' => 'https://ferias.municipalidadgraneros.cl'];
    if ($token !== null) {
        $headers['X-Firebase-AppCheck'] = $token;
    }

    return test()->withHeaders($headers)->postJson("/api/v1/inscripciones/{$feria}", $datos);
}

it('crea la inscripción normalizada y encola el correo', function () {
    enviarInscripcion(datosInscripcion())
        ->assertCreated()
        ->assertJsonPath('ok', true)
        ->assertJsonPath('mensaje', 'Inscripción recibida. Te enviamos la confirmación a tu correo.');

    $doc = $this->repo->inscripciones['f1']['123456785'];
    expect($doc)->toMatchArray([
        'nombrePersona' => 'Ana Prueba Soto', 'rut' => '12.345.678-5', 'rutId' => '123456785',
        'telefono' => '+56 9 1234 5678', 'email' => 'ana@correo.cl', 'edad' => 34, 'giro' => 'Bazar',
        'tipoProcedencia' => 'Local', 'direccion' => 'Calle 1', 'consentimiento' => true,
        'consentimientoVersion' => 'v1', 'estado' => 'pendiente',
    ])->and($doc['numero'])->toMatch('/^INS-[A-HJ-NP-Z2-9]{6}$/')
        ->and($doc)->not->toHaveKeys(['sitioWeb', 'abiertoEn', 'comunaOrigen']);

    Notification::assertSentOnDemand(InscripcionRecibida::class,
        fn ($n, $canales, $notificable) => $notificable->routes['mail'] === 'ana@correo.cl');
});

it('rechaza sin App Check o con token inválido', function () {
    enviarInscripcion(datosInscripcion(), token: null)->assertStatus(401)->assertJsonPath('codigo', 'appcheck');
    enviarInscripcion(datosInscripcion(), token: 'falso')->assertStatus(401);
    expect($this->repo->inscripciones)->toBe([]);
    Notification::assertNothingSent();
});

it('feria cerrada o inexistente', function () {
    enviarInscripcion(datosInscripcion(), 'f2')->assertStatus(403)->assertJsonPath('codigo', 'cerrada');
    enviarInscripcion(datosInscripcion(), 'f9')->assertStatus(403);
    expect($this->repo->inscripciones)->toBe([]);
});

it('RUT duplicado en la misma feria', function () {
    enviarInscripcion(datosInscripcion())->assertCreated();
    enviarInscripcion(datosInscripcion(['email' => 'otra@correo.cl']))
        ->assertStatus(409)->assertJsonPath('codigo', 'duplicada')
        ->assertJsonPath('mensaje', 'Ya existe una inscripción con este RUT para esta feria.');
    Notification::assertSentOnDemandTimes(InscripcionRecibida::class, 1);
});

it('valida con mensajes en texto', function () {
    enviarInscripcion(datosInscripcion(['rut' => '12.345.678-9', 'email' => 'x', 'consentimiento' => false]))
        ->assertStatus(422)
        ->assertJsonPath('codigo', 'validacion')
        ->assertJsonPath('errores.rut', 'RUT inválido. Revisa el número y el dígito verificador.')
        ->assertJsonPath('errores.email', 'Correo electrónico inválido.')
        ->assertJsonPath('errores.consentimiento', 'Debes aceptar el tratamiento de tus datos para inscribirte.');
    expect($this->repo->inscripciones)->toBe([]);
});

it('honeypot y envío demasiado rápido: finge éxito y no guarda ni envía', function () {
    enviarInscripcion(datosInscripcion(['sitioWeb' => 'http://spam']))->assertCreated()->assertJsonPath('ok', true);
    enviarInscripcion(datosInscripcion(['abiertoEn' => now()->getTimestampMs() - 1000]))->assertCreated();
    expect($this->repo->inscripciones)->toBe([]);
    Notification::assertNothingSent();
});

it('limita por IP: el sexto envío en 10 minutos recibe 429', function () {
    $ruts = ['11.111.111-1', '22.222.222-2', '33.333.333-3', '44.444.444-4', '55.555.555-5', '12.345.678-5'];
    foreach (array_slice($ruts, 0, 5) as $rut) {
        enviarInscripcion(datosInscripcion(['rut' => $rut]))->assertCreated();
    }
    enviarInscripcion(datosInscripcion(['rut' => $ruts[5]]))->assertStatus(429)->assertJsonPath('codigo', 'limite');
    expect($this->repo->inscripciones['f1'])->toHaveCount(5);
});

it('CORS solo para el sitio de ferias', function () {
    test()->withHeaders(['Origin' => 'https://ferias.municipalidadgraneros.cl', 'Access-Control-Request-Method' => 'POST'])
        ->options('/api/v1/inscripciones/f1')
        ->assertHeader('Access-Control-Allow-Origin', 'https://ferias.municipalidadgraneros.cl');
    test()->withHeaders(['Origin' => 'https://malo.example', 'Access-Control-Request-Method' => 'POST'])
        ->options('/api/v1/inscripciones/f1')
        ->assertHeaderMissing('Access-Control-Allow-Origin');
});

it('no hay endpoints de lectura de inscripciones', function () {
    test()->getJson('/api/v1/inscripciones/f1')->assertStatus(405);
    test()->getJson('/api/v1/inscripciones/f1/123456785')->assertNotFound();
});

it('notificar asignación: solo devs/admin activo con ID token válido', function () {
    app()->instance(VerificadorIdToken::class, new IdTokenFalso(['tok-a' => 'uA', 'tok-v' => 'uV', 'tok-x' => 'uX']));
    $this->repo->usuarios = [
        'uA' => ['rol' => 'admin', 'activo' => true],
        'uV' => ['rol' => 'vendedor', 'activo' => true],
        'uX' => ['rol' => 'devs', 'activo' => false],
    ];
    $this->repo->inscripciones['f1']['123456785'] = [
        'nombrePersona' => 'Ana', 'email' => 'ana@correo.cl', 'estado' => 'asignado',
        'puestosAsignados' => [['sector' => 'Sector Molino', 'numero' => 5]],
    ];
    $url = '/api/v1/inscripciones/f1/123456785/notificar-asignacion';

    test()->postJson($url)->assertUnauthorized();
    test()->withToken('falso')->postJson($url)->assertUnauthorized();
    test()->withToken('tok-v')->postJson($url)->assertForbidden();
    test()->withToken('tok-x')->postJson($url)->assertForbidden();
    test()->withToken('tok-a')->postJson('/api/v1/inscripciones/f1/999999999/notificar-asignacion')->assertNotFound();
    test()->withToken('tok-a')->postJson($url)->assertOk()->assertJsonPath('ok', true);
    Notification::assertSentOnDemandTimes(PuestoAsignado::class, 1);

    $this->repo->inscripciones['f1']['123456785']['estado'] = 'pendiente';
    test()->withToken('tok-a')->postJson($url)->assertStatus(409)->assertJsonPath('codigo', 'no_asignada');
});
```
Correos (contenido): `InscripcionRecibida` — asunto "Inscripción recibida — {feria}", saludo con nombre, número
`INS-…`, feria, "La municipalidad revisará tu inscripción y te avisará cuando se te asigne un puesto.", sin RUT ni
teléfono. `PuestoAsignado` — asunto "Puesto asignado — {feria}", sector y número de cada puesto, indicaciones
genéricas ("Acércate a la municipalidad para completar el pago."). Ambas `ShouldQueue`, canal `mail`.

## Tarea 4 — Repositorio Firestore por REST (`app/Ferias/Firebase/FirestoreRest.php`)

Implementa `RepositorioFerias` contra `https://firestore.googleapis.com/v1/projects/{project_id}/databases/(default)/documents`
con OAuth de la cuenta de servicio (`google/auth`, scope `https://www.googleapis.com/auth/datastore`, token cacheado
hasta 5 min antes de vencer). Si existe `FIRESTORE_EMULATOR_HOST`, usa `http://{host}/v1/…` con `Authorization: Bearer owner`.
- `espejo`, `inscripcion`, `usuario`: GET del doc y decodificación de tipos (`stringValue`, `integerValue`→int,
  `doubleValue`, `booleanValue`, `nullValue`, `timestampValue`→string ISO, `arrayValue`, `mapValue`). 404 → null.
- `crearInscripcion`: `POST …/documents:commit` con un write `{update:{name, fields}, updateTransforms:[{fieldPath:
  "creadoEn", setToServerValue:"REQUEST_TIME"}], currentDocument:{exists:false}}`. `FAILED_PRECONDITION` /
  `ALREADY_EXISTS` (409/400 según emulador) → `false`. Otros errores → excepción (el controlador responde 503
  `{codigo:"servicio"}` sin detalles).
- Test de integración `tests/Feature/Ferias/FirestoreRestTest.php` (escrito por el constructor) marcado
  `->skip(! getenv('FIRESTORE_EMULATOR_HOST'))`: crea espejo e inscripción en el emulador (projectId
  `demo-ferias-api`), verifica decodificación, `crearInscripcion` true y luego false para el mismo RUT, y que
  `creadoEn` quede como timestamp. Correrlo con
  `FIRESTORE_EMULATOR_HOST=127.0.0.1:8181 FIREBASE_PROJECT_ID=demo-ferias-api ./vendor/bin/pest --filter=FirestoreRest`
  (hay un emulador de otra sesión en 8181: usar SOLO el projectId `demo-ferias-api`, no borrar nada ajeno).

## Tarea 5 — Docker, producción y CI/CD

- `docker-compose.prod.yml`: app en `127.0.0.1:8070:8000`. Credenciales de Firebase como secreto montado de solo
  lectura (`/run/secrets/firebase-sa.json`, archivo en el host fuera del repo), `FIREBASE_CREDENTIALS` apuntando ahí.
  Worker de colas del scaffold activo (los correos son `ShouldQueue`).
- `.env.example`: agregar `FIREBASE_PROJECT_ID`, `FIREBASE_PROJECT_NUMBER`, `FIREBASE_CREDENTIALS`,
  `FERIAS_CORS_ORIGENES`, `MAIL_MAILER=graph` (comentado cómo configurarlo con `correo:configurar`). Sin valores secretos.
- `README-despliegue.md`: sección "Isla ferias-api" con: usuario Unix y Docker rootless (como las demás islas),
  bloque Caddy del host para `api-ferias.municipalidadgraneros.cl` → `127.0.0.1:8070` (mismo estilo que
  `web-graneros/deploy/Caddyfile.servidor`), DNS en Cloudflare nube naranja, `TRUSTED_PROXIES`, dónde poner
  `firebase-sa.json` (0600, propiedad del usuario de la isla), `RUTA_DESPLIEGUE`/`URL_SALUD`, y advertencia: la cuenta
  de servicio es de un proyecto Firebase en una cuenta personal (decisión de César, temporal).
- CI: los workflows del scaffold (`ci.yml`, `desplegar.yml`, `secretos.yml`) quedan funcionando; `ci.yml` corre Pest
  y PHPStan. No hace falta E2E para la API (si el job E2E del scaffold falla por la landing, dejarlo como está y anotarlo).
- Healthcheck: la ruta de salud del scaffold sigue respondiendo.

## Verificación final

```
./vendor/bin/pest 2>&1 | tail -5
./vendor/bin/phpstan analyse --memory-limit=2G
FIRESTORE_EMULATOR_HOST=127.0.0.1:8181 FIREBASE_PROJECT_ID=demo-ferias-api ./vendor/bin/pest --filter=FirestoreRest
docker compose -f docker-compose.yml config -q && docker compose -f docker-compose.yml -f docker-compose.prod.yml config -q
```
Todo a `verificacion.txt`. Toda la suite del scaffold sigue verde.

## Fuera de alcance

Crear el repo en GitHub, push, despliegue en el VPS, DNS, Caddy (los hace el orquestador con César). Formulario
público y panel del clon (otro repo). Autollenado por RUT (va en el panel interno, no en la API). Cambios al panel
Filament o la landing del scaffold.

PLAN_LISTO
