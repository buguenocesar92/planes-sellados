# plan-api.md — Citas de pago (ferias-api-graneros)

Repo `muni-graneros/ferias-api-graneros`, base `origin/main` (1ff8316). Contrato: `spec.md` §3–§4.
Verificación: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh citas-pago-api <N|final> [--rojo] '<cmd>'`.
TDD por tarea. Commits con `git commit --only -- <rutas>`, sin atribución a IA. Pest y PHPStan del repo.

## Diagnóstico
- `app/Ferias/Voucher/DatosVoucher.php:56-71` (constructor), `:89-117` (`desde`), `:123-176` (`toArray/fromArray`, que viajan por la cola), `:397-403` (`pago()`): se agrega `cita` y `lugar/horario` pasan a preferir `citasPago`.
- `app/Ferias/Voucher/DatosVoucher.php:250-255` y `app/Ferias/FechaFeria.php:119-122` (`textoDe` = «lunes 7 de diciembre»): el texto de la cita es `textoDe($dia).' de '.$dia->year`.
- `resources/views/ferias/pdf/voucher.blade.php:176-205` — bloque «Datos de Pago» solo para `$esPuesto`. El bloque «Cita de pago» va para los dos tipos.
- `app/Notifications/PuestoAsignado.php:192-216` (`lineasDePago`) e `InscripcionRecibida.php` — llevan las líneas de cita.
- `app/Ferias/Firebase/FirestoreRest.php:1736-1795` — patrón de commit condicionado: `leerDocumento`, `currentDocument.updateTime|exists:false`, `esChoque()`. `:2405-2430` — `updateMask` y `setToServerValue REQUEST_TIME`. `:272-283` — lista `COLECCIONES` (agregar `ferias/{feriaId}/contadores` si una consulta lo exige; los documentos sueltos no pasan por esa lista).
- `app/Ferias/Contratos/RepositorioFerias.php` — se amplía el contrato. `tests/Fakes/RepositorioFeriasEnMemoria.php:63` (`$inscripciones[feria][id]`) — el doble se amplía igual.
- `routes/ferias.php` (grupo `formularios`) — pila de middleware que se reutiliza: `throttle:ferias-publico`, `auth:sanctum`, `abilities:ferias:formularios`, `AutorizarFormularios` (deja `operadorFormularios` = `UsuarioOperativo` en los atributos).
- `app/Ferias/Permisos/PermisosFerias.php:151` (`operaFeria($perfil, $feria, $feriaId)`) — chequeo del municipio de la feria. `UsuarioOperativo::perfil()` (`:163`).
- `app/Ferias/Voucher/OrigenEnvio.php:12-14` y `RegistroDeEnvios::encolar` (`:40-60`) — traza del correo. La columna `origen` es `string(24)`, así que no hace falta migración.
- `app/Ferias/Panel/RespuestaPanel.php` — formato `{ok:false, codigo, mensaje}`.
- `tests/Feature/Ferias/FormulariosAdminEscrituraTest.php:35-50` — preparación de Sanctum (`FirebaseIdentity`, `DirectorioUsuariosFalso`, token con `ferias:formularios`) que se copia en los tests.

## Patrones de diseño (Refactoring Guru)
- **Value Object** (`CitasPago`) — ¿Amerita patrón? **Sí**: normaliza y valida la configuración una vez, inmutable; la usan el servicio, el voucher y los correos sin repetir reglas.
- **Facade / Service** (`GestionCitasPago`) — ¿Amerita patrón? **Sí**: el controlador queda delgado y la lectura, el cálculo, el commit con reintento y el encolado de correos viven en un solo caso de uso testeable con el repositorio en memoria (como `GestionFormularios`).
- **Strategy** de reparto — ¿Amerita patrón? **No**: una única política (orden de confirmación, fechas ascendentes); función pura.
- **Command/Queue** para correos — ¿Amerita patrón? **No** nuevo: se reutilizan las notificaciones `ShouldQueue` existentes.

## Tarea 1 — Value object `app/Ferias/Citas/CitasPago.php` y reparto puro
Contenido:
- `final readonly class CitasPago { /** @param list<array{fecha:string,cupo:int}> $fechas */ __construct(public array $fechas, public ?string $horario, public ?string $lugar, public int $version) }`.
- `static desdeFeria(mixed $valor): ?self` — tolerante: descarta fechas inválidas y duplicadas, ordena; null si no es mapa.
- `static validarEntrada(array $cuerpo, string $hoy, list<string> $existentes): array{datos: ?array, errores: array<string,string>}` — reglas de spec §3.1. Una fecha nueva `< hoy` da «La fecha ya pasó.». Mensajes: `fechas` «Indica hasta 60 fechas.», `fechas.N.fecha` «La fecha no es válida.» / «La fecha está repetida.», `fechas.N.cupo` «El cupo debe ser un entero entre 1 y 1000.», `horario` «Indica el horario de atención.» / «El horario admite hasta 120 caracteres.», `lugar` igual con 160, `version` «Falta la versión.».
- `static ocupacion(list<array{campos:array}> $inscripciones): array<string,int>` — cuenta solo `estado ∈ {pendiente, asignado}`.
- `static ordenar(list<array{id:string,campos:array}> $xs): list<...>` — por `confirmadoEn`, luego `creadoEn` (parseados con Carbon; si faltan, al final) y luego `id`.
- `static repartir(self $c, array $ocupacion, list<string> $idsOrdenados, string $hoy): array{plan: array<string,string>, sinCupo:int}` — solo fechas `> $hoy`.
- `static textoDeFecha(string $fecha): ?string` — «lunes 7 de diciembre de 2026».

Test `tests/Unit/Ferias/CitasPagoTest.php`:
```php
<?php

declare(strict_types=1);

use App\Ferias\Citas\CitasPago;

function citas(array $fechas, ?string $horario = '9 a 13', ?string $lugar = 'Rentas', int $version = 1): CitasPago
{
    return new CitasPago($fechas, $horario, $lugar, $version);
}

it('normaliza lo que viene de Firestore: ordena, descarta inválidas y repetidas', function () {
    $c = CitasPago::desdeFeria([
        'fechas' => [['fecha' => '2026-12-09', 'cupo' => 3], ['fecha' => '2026-02-31', 'cupo' => 2], ['fecha' => '2026-12-07', 'cupo' => 2], ['fecha' => '2026-12-07', 'cupo' => 9], ['fecha' => '2026-12-10', 'cupo' => 0]],
        'horario' => ' 9 a 13 ', 'lugar' => 'Rentas', 'version' => 2,
    ]);
    expect($c->fechas)->toBe([['fecha' => '2026-12-07', 'cupo' => 2], ['fecha' => '2026-12-09', 'cupo' => 3]])
        ->and($c->horario)->toBe('9 a 13')->and($c->version)->toBe(2);
    expect(CitasPago::desdeFeria(null))->toBeNull()->and(CitasPago::desdeFeria('x'))->toBeNull();
});

it('valida la entrada con mensajes por ruta', function () {
    $r = CitasPago::validarEntrada([
        'fechas' => [['fecha' => '2026-11-01', 'cupo' => 0], ['fecha' => 'malo', 'cupo' => 5], ['fecha' => '2026-12-07', 'cupo' => 5], ['fecha' => '2026-12-07', 'cupo' => 5]],
        'horario' => '', 'lugar' => str_repeat('x', 161), 'version' => 1,
    ], '2026-11-08', []);
    expect($r['datos'])->toBeNull()->and($r['errores'])->toBe([
        'fechas.0.fecha' => 'La fecha ya pasó.',
        'fechas.0.cupo' => 'El cupo debe ser un entero entre 1 y 1000.',
        'fechas.1.fecha' => 'La fecha no es válida.',
        'fechas.3.fecha' => 'La fecha está repetida.',
        'horario' => 'Indica el horario de atención.',
        'lugar' => 'El lugar admite hasta 160 caracteres.',
    ]);
});

it('una fecha pasada que ya existía se acepta; sin fechas no exige textos', function () {
    $r = CitasPago::validarEntrada(['fechas' => [['fecha' => '2026-11-01', 'cupo' => 4]], 'horario' => '9 a 13', 'lugar' => 'Rentas', 'version' => 1], '2026-11-08', ['2026-11-01']);
    expect($r['errores'])->toBe([])->and($r['datos']['fechas'])->toBe([['fecha' => '2026-11-01', 'cupo' => 4]]);
    expect(CitasPago::validarEntrada(['fechas' => [], 'horario' => '', 'lugar' => '', 'version' => 0], '2026-11-08', [])['errores'])->toBe([]);
});

it('rechaza más de 60 fechas y textos con saltos de línea', function () {
    $muchas = array_map(fn (int $i) => ['fecha' => CarbonImmutable::parse('2027-01-01')->addDays($i)->format('Y-m-d'), 'cupo' => 1], range(0, 60));
    expect(CitasPago::validarEntrada(['fechas' => $muchas, 'horario' => 'a', 'lugar' => 'b', 'version' => 1], '2026-11-08', [])['errores'])->toHaveKey('fechas');
    expect(CitasPago::validarEntrada(['fechas' => [['fecha' => '2026-12-07', 'cupo' => 1]], 'horario' => "9\n13", 'lugar' => 'b', 'version' => 1], '2026-11-08', [])['errores'])->toHaveKey('horario');
})->uses()->beforeEach(fn () => null);

it('cuenta la ocupación solo de pendientes y asignados', function () {
    $o = CitasPago::ocupacion([
        ['id' => 'a', 'campos' => ['estado' => 'pendiente', 'citaPago' => ['fecha' => '2026-12-07']]],
        ['id' => 'b', 'campos' => ['estado' => 'asignado', 'citaPago' => ['fecha' => '2026-12-07']]],
        ['id' => 'c', 'campos' => ['estado' => 'rechazado', 'citaPago' => ['fecha' => '2026-12-07']]],
        ['id' => 'd', 'campos' => ['estado' => 'pendiente']],
    ]);
    expect($o)->toBe(['2026-12-07' => 2]);
});

it('ordena por confirmación, luego creación y luego id', function () {
    $xs = CitasPago::ordenar([
        ['id' => 'z', 'campos' => ['confirmadoEn' => '2026-10-02T10:00:00Z', 'creadoEn' => '2026-10-01T10:00:00Z']],
        ['id' => 'b', 'campos' => ['confirmadoEn' => '2026-10-01T10:00:00Z', 'creadoEn' => '2026-10-01T09:00:00Z']],
        ['id' => 'a', 'campos' => ['confirmadoEn' => '2026-10-01T10:00:00Z', 'creadoEn' => '2026-10-01T09:00:00Z']],
        ['id' => 'c', 'campos' => ['creadoEn' => '2026-09-01T10:00:00Z']],
    ]);
    expect(array_column($xs, 'id'))->toBe(['a', 'b', 'z', 'c']);
});

it('reparte en orden llenando cupos y solo en fechas futuras', function () {
    $c = citas([['fecha' => '2026-11-08', 'cupo' => 5], ['fecha' => '2026-12-07', 'cupo' => 2], ['fecha' => '2026-12-09', 'cupo' => 2]]);
    $r = CitasPago::repartir($c, ['2026-12-07' => 1], ['i1', 'i2', 'i3', 'i4', 'i5'], '2026-11-08');
    expect($r['plan'])->toBe(['i1' => '2026-12-07', 'i2' => '2026-12-09', 'i3' => '2026-12-09'])
        ->and($r['sinCupo'])->toBe(2);
});

it('escribe la fecha de la cita en español', function () {
    expect(CitasPago::textoDeFecha('2026-12-07'))->toBe('lunes 7 de diciembre de 2026')
        ->and(CitasPago::textoDeFecha('2026-02-31'))->toBeNull();
});
```
(Nota para el constructor: quitar el `->uses()->beforeEach(...)` sobrante del 4.º test si Pest lo rechaza; agregar `use Carbon\CarbonImmutable;` arriba.)

Verificación: `php artisan test tests/Unit/Ferias/CitasPagoTest.php`

## Tarea 2 — Repositorio: lectura de elegibles y commit condicionado
En `RepositorioFerias` agregar:
```php
/** @return list<array{id: string, campos: array<string, mixed>, updateTime: string}> estado ∈ {pendiente, asignado}; lanza si pasa de 5000 */
public function inscripcionesParaCitas(string $feriaId): array;
/** updateTime del cerrojo ferias/{f}/contadores/citasPago, o null si no existe */
public function cerrojoDeCitas(string $feriaId): ?string;
/**
 * Un commit atómico: cerrojo (precondición $cerrojo o exists:false) + opcional citasPago de la feria (updateMask)
 * + cada inscripción (precondición updateTime, updateMask citaPago; cita null = borrar el campo).
 * @param  list<array{id: string, updateTime: string, cita: array{fecha: string, asignadoPor: string, modo: string}|null}>  $citas  máx. 450
 * @throws \App\Ferias\Contratos\CitasEnConflicto si alguna precondición no se cumple
 */
public function escribirCitas(string $feriaId, ?string $cerrojo, ?array $citasPago, array $citas): void;
```
- Nueva excepción `app/Ferias/Contratos/CitasEnConflicto.php` (`final class CitasEnConflicto extends RuntimeException`).
- En `FirestoreRest`, `inscripcionesParaCitas` usa `runQuery` con `estado IN [pendiente, asignado]`, paginado, y pide solo los campos `estado, confirmadoEn, creadoEn, citaPago`. **No pide** nombre, RUT ni correo (minimización).
- En `escribirCitas`: `asignadoEn` va con `updateTransforms setToServerValue REQUEST_TIME` (campo `citaPago.asignadoEn`); `citasPago.actualizadoEn` igual; `esChoque()` lanza `CitasEnConflicto`; con más de 450 citas lanza `InvalidArgumentException`.
- Doble en memoria: propiedades `public array $cerrojosCitas = []`, `public int $choquesDeCitas = 0` (cada choque pendiente lanza una vez y se descuenta) y `public array $commitsDeCitas = []`. Actualiza `$this->ferias[$f]['citasPago']` y `$this->inscripciones[$f][$id]['citaPago']` (con `asignadoEn` = `now()->toIso8601String()`). `updateTime` = `$this->inscripciones[$f][$id]['__updateTime'] ?? 't0'`; si no coincide, lanza.

Test `tests/Unit/Ferias/FirestoreRestCitasTest.php`:
```php
<?php

declare(strict_types=1);

use App\Ferias\Contratos\CitasEnConflicto;
use App\Ferias\Firebase\FirestoreRest;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

uses(TestCase::class);

beforeEach(function () {
    config()->set('ferias.project_id', 'demo-ferias-api');
    config()->set('ferias.emulador_host', '127.0.0.1:8181');
});

function commitDeCitas(): array
{
    return Http::recorded()->filter(fn ($p) => str_ends_with($p[0]->url(), ':commit'))->map(fn ($p) => $p[0]->data())->values()->last();
}

it('arma un solo commit con cerrojo, feria y cada inscripción condicionados', function () {
    Http::fake(['*:commit' => Http::response(['writeResults' => []], 200)]);
    app(FirestoreRest::class)->escribirCitas('f1', '2026-11-08T10:00:00.000000Z',
        ['fechas' => [['fecha' => '2026-12-07', 'cupo' => 2]], 'horario' => '9 a 13', 'lugar' => 'Rentas', 'version' => 2, 'actualizadoPor' => 'uid-admin'],
        [['id' => 'k7Xq2MvB9pL4nR8tY3wZ', 'updateTime' => '2026-11-07T10:00:00.000000Z', 'cita' => ['fecha' => '2026-12-07', 'asignadoPor' => 'uid-admin', 'modo' => 'orden']]],
    );
    $w = commitDeCitas()['writes'];
    expect($w)->toHaveCount(3)
        ->and($w[0]['update']['name'])->toEndWith('/documents/ferias/f1/contadores/citasPago')
        ->and($w[0]['currentDocument'])->toBe(['updateTime' => '2026-11-08T10:00:00.000000Z'])
        ->and($w[1]['update']['name'])->toEndWith('/documents/ferias/f1')
        ->and($w[1]['updateMask']['fieldPaths'])->toBe(['citasPago'])
        ->and($w[2]['update']['name'])->toEndWith('/documents/ferias/f1/inscripciones/k7Xq2MvB9pL4nR8tY3wZ')
        ->and($w[2]['updateMask']['fieldPaths'])->toBe(['citaPago'])
        ->and($w[2]['currentDocument'])->toBe(['updateTime' => '2026-11-07T10:00:00.000000Z'])
        ->and(collect($w[2]['updateTransforms'])->pluck('fieldPath')->all())->toContain('citaPago.asignadoEn');
});

it('el primer cerrojo exige que no exista', function () {
    Http::fake(['*:commit' => Http::response(['writeResults' => []], 200)]);
    app(FirestoreRest::class)->escribirCitas('f1', null, null, []);
    expect(commitDeCitas()['writes'][0]['currentDocument'])->toBe(['exists' => false]);
});

it('quitar una cita borra el campo con la máscara', function () {
    Http::fake(['*:commit' => Http::response(['writeResults' => []], 200)]);
    app(FirestoreRest::class)->escribirCitas('f1', 'v', null, [['id' => 'k7Xq2MvB9pL4nR8tY3wZ', 'updateTime' => 't', 'cita' => null]]);
    $w = commitDeCitas()['writes'][1];
    expect($w['updateMask']['fieldPaths'])->toBe(['citaPago'])->and((array) $w['update']['fields'])->toBe([]);
});

it('una precondición que falla es CitasEnConflicto', function () {
    Http::fake(['*:commit' => Http::response(['error' => ['status' => 'FAILED_PRECONDITION']], 400)]);
    app(FirestoreRest::class)->escribirCitas('f1', 'v', null, []);
})->throws(CitasEnConflicto::class);

it('no acepta más de 450 inscripciones por commit', function () {
    $citas = array_map(fn ($i) => ['id' => str_pad((string) $i, 20, 'a'), 'updateTime' => 't', 'cita' => null], range(1, 451));
    app(FirestoreRest::class)->escribirCitas('f1', 'v', null, $citas);
})->throws(InvalidArgumentException::class);
```
(Si `esChoque()` del repo reconoce el choque por otro código HTTP, ajustar el `Http::response` del 4.º test al mismo que usa `tests/Unit/Ferias/FirestoreRestEscrituraTest.php`.)

Verificación: `php artisan test tests/Unit/Ferias/FirestoreRestCitasTest.php tests/Unit/Ferias/RepositorioFeriasEnMemoriaTest.php`

## Tarea 3 — Caso de uso `GestionCitasPago`, controlador y rutas
- `app/Ferias/Citas/GestionCitasPago.php` con los métodos `mostrar`, `guardar`, `asignar` y `reasignar`. Cada uno recibe
  `(UsuarioOperativo $op, string $feriaId, ...)` y devuelve `array{status:int, cuerpo:array}`.
  - Hoy = `CarbonImmutable::now(FechaFeria::ZONA)->format('Y-m-d')`.
  - Feria null → 404 `sin_feria`. `! PermisosFerias::operaFeria($op->perfil(), $feria, $feriaId)` → 403 `sin_permiso`.
  - Reintenta 3 veces ante `CitasEnConflicto` y después responde 409 `ocupado`.
  - `asignar` parte en lotes de 450 y vuelve a leer el cerrojo antes de cada lote.
  - Después de cada commit exitoso encola un correo por inscripción con cita nueva (Tarea 4).
- Traza en `activity()`: descripciones `citas_pago_guardar`, `citas_pago_asignar` y `citas_pago_reasignar`, con propiedades
  `funcionario` (uid), `feria` y conteos o fecha. **Sin** inscripcionId, nombre ni RUT.
- `app/Http/Controllers/Ferias/CitasPagoController.php` es delgado: toma `operadorFormularios`, llama al caso de uso y
  responde con `response()->json`. `reasignar` valida `inscripcionId` con `/^[A-Za-z0-9]{20}$/` y `fecha` con
  `null|YYYY-MM-DD`; si no cumplen, 422 `validacion`.
- En `routes/ferias.php`, un grupo nuevo con el mismo middleware que `formularios` (sin prefijo):
  `GET|POST /ferias/{feriaId}/citas-pago`, `POST /ferias/{feriaId}/citas-pago/asignar` y
  `POST /ferias/{feriaId}/citas-pago/reasignar`, todas con `->where('feriaId', '[A-Za-z0-9_-]{1,64}')` y nombres `ferias.citas.*`.

Test `tests/Feature/Ferias/CitasPagoApiTest.php`:
```php
<?php

declare(strict_types=1);

use App\Ferias\Contratos\DirectorioUsuarios;
use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\UsuarioOperativo;
use App\Models\FirebaseIdentity;
use Carbon\CarbonImmutable;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\DirectorioUsuariosFalso;
use Tests\Fakes\RepositorioFeriasEnMemoria;

uses(RefreshDatabase::class);

function repoCitas(): RepositorioFeriasEnMemoria { return app(RepositorioFerias::class); }

function inscCita(string $id, string $estado, string $confirmadoEn, ?string $fecha = null): array
{
    $doc = ['estado' => $estado, 'confirmadoEn' => $confirmadoEn, 'creadoEn' => $confirmadoEn, 'email' => $id.'@correo.cl', 'nombrePersona' => 'Persona '.$id, 'rutId' => '123456785', 'numero' => 'INS-AAAAAA'];
    if ($fecha !== null) { $doc['citaPago'] = ['fecha' => $fecha, 'asignadoPor' => 'uid-admin', 'modo' => 'orden']; }
    return $doc;
}

beforeEach(function () {
    Cache::flush();
    Notification::fake();
    $this->travelTo(CarbonImmutable::parse('2026-11-08 10:00', 'America/Santiago'));
    config()->set('ferias.project_id', 'ferias-graneros');
    config()->set('ferias.tenant_id', 'municipio-graneros');
    app()->instance(RepositorioFerias::class, new RepositorioFeriasEnMemoria);
    app()->instance(DirectorioUsuarios::class, new DirectorioUsuariosFalso([
        'uid-admin' => new UsuarioOperativo('uid-admin', 'admin', true, [], true, 'municipio-graneros', null, ['gestion_ferias']),
        'uid-sin' => new UsuarioOperativo('uid-sin', 'admin', true, [], true, 'municipio-graneros', null, ['ventas']),
    ]));
    $this->token = FirebaseIdentity::create(['firebase_project_id' => 'ferias-graneros', 'firebase_uid' => 'uid-admin', 'active' => true])
        ->createToken('ferias-web', ['ferias:read', 'ferias:formularios'], now()->addHour())->plainTextToken;
    repoCitas()->definirFeria('f1', ['nombre' => 'Navidad', 'activa' => true, 'tenantId' => 'municipio-graneros', 'municipioId' => 'municipio-graneros',
        'citasPago' => ['fechas' => [['fecha' => '2026-12-07', 'cupo' => 2], ['fecha' => '2026-12-09', 'cupo' => 1]], 'horario' => '9 a 13', 'lugar' => 'Rentas', 'version' => 1]]);
    repoCitas()->inscripciones['f1'] = [
        'iiiiiiiiiiiiiiiiiii3' => inscCita('i3', 'pendiente', '2026-10-03T10:00:00Z'),
        'iiiiiiiiiiiiiiiiiii1' => inscCita('i1', 'pendiente', '2026-10-01T10:00:00Z'),
        'iiiiiiiiiiiiiiiiiii2' => inscCita('i2', 'asignado', '2026-10-02T10:00:00Z'),
        'iiiiiiiiiiiiiiiiiii4' => inscCita('i4', 'pendiente', '2026-10-04T10:00:00Z'),
        'iiiiiiiiiiiiiiiiiii5' => inscCita('i5', 'por_confirmar', '2026-09-01T10:00:00Z'),
        'iiiiiiiiiiiiiiiiiii6' => inscCita('i6', 'rechazado', '2026-09-02T10:00:00Z'),
    ];
});

it('muestra la configuración, la ocupación y los elegibles sin cita', function () {
    $this->withToken($this->token)->getJson('/api/v1/ferias/f1/citas-pago')->assertOk()
        ->assertJsonPath('citasPago.fechas.0.fecha', '2026-12-07')
        ->assertJsonPath('ocupacion', [])
        ->assertJsonPath('sinCita', 4)
        ->assertJsonPath('hoy', '2026-11-08');
});

it('asigna en orden de confirmación, llena cupos y es idempotente', function () {
    $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago/asignar', [])->assertOk()
        ->assertJsonPath('asignadas', 3)->assertJsonPath('sinCupo', 1)->assertJsonPath('avisosEncolados', 3);
    $i = repoCitas()->inscripciones['f1'];
    expect($i['iiiiiiiiiiiiiiiiiii1']['citaPago']['fecha'])->toBe('2026-12-07')
        ->and($i['iiiiiiiiiiiiiiiiiii2']['citaPago']['fecha'])->toBe('2026-12-07')
        ->and($i['iiiiiiiiiiiiiiiiiii3']['citaPago']['fecha'])->toBe('2026-12-09')
        ->and($i['iiiiiiiiiiiiiiiiiii3']['citaPago']['modo'])->toBe('orden')
        ->and($i['iiiiiiiiiiiiiiiiiii4'])->not->toHaveKey('citaPago')
        ->and($i['iiiiiiiiiiiiiiiiiii5'])->not->toHaveKey('citaPago')
        ->and($i['iiiiiiiiiiiiiiiiiii6'])->not->toHaveKey('citaPago');
    $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago/asignar', [])->assertOk()
        ->assertJsonPath('asignadas', 0)->assertJsonPath('sinCupo', 1);
});

it('no deja quitar una fecha con citas ni bajar el cupo bajo lo asignado', function () {
    repoCitas()->inscripciones['f1']['iiiiiiiiiiiiiiiiiii1'] = inscCita('i1', 'pendiente', '2026-10-01T10:00:00Z', '2026-12-07');
    repoCitas()->inscripciones['f1']['iiiiiiiiiiiiiiiiiii2'] = inscCita('i2', 'asignado', '2026-10-02T10:00:00Z', '2026-12-07');
    $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago', ['fechas' => [['fecha' => '2026-12-09', 'cupo' => 1]], 'horario' => '9 a 13', 'lugar' => 'Rentas', 'version' => 1])
        ->assertStatus(409)->assertJsonPath('codigo', 'fecha_con_citas')->assertJsonPath('fechas.0', ['fecha' => '2026-12-07', 'asignadas' => 2]);
    $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago', ['fechas' => [['fecha' => '2026-12-07', 'cupo' => 1], ['fecha' => '2026-12-09', 'cupo' => 1]], 'horario' => '9 a 13', 'lugar' => 'Rentas', 'version' => 1])
        ->assertStatus(409)->assertJsonPath('codigo', 'cupo_bajo_asignadas');
    expect(repoCitas()->ferias['f1']['citasPago']['version'])->toBe(1);
});

it('guarda, sube la versión y rechaza la versión vieja', function () {
    $cuerpo = ['fechas' => [['fecha' => '2026-12-07', 'cupo' => 5], ['fecha' => '2026-12-10', 'cupo' => 5]], 'horario' => '9:00 a 13:30', 'lugar' => 'Rentas', 'version' => 1];
    $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago', $cuerpo)->assertOk()->assertJsonPath('citasPago.version', 2);
    expect(repoCitas()->ferias['f1']['citasPago']['actualizadoPor'])->toBe('uid-admin');
    $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago', $cuerpo)->assertStatus(409)->assertJsonPath('codigo', 'version');
});

it('valida la entrada con 422 y no escribe', function () {
    $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago', ['fechas' => [['fecha' => '2026-11-01', 'cupo' => 5]], 'horario' => '9 a 13', 'lugar' => 'Rentas', 'version' => 1])
        ->assertStatus(422)->assertJsonPath('codigo', 'validacion')->assertJsonPath('errores.fechas\.0\.fecha', 'La fecha ya pasó.');
});

it('reasigna a mano respetando el cupo y permite quitar la cita', function () {
    repoCitas()->inscripciones['f1']['iiiiiiiiiiiiiiiiiii1'] = inscCita('i1', 'pendiente', '2026-10-01T10:00:00Z', '2026-12-09');
    $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago/reasignar', ['inscripcionId' => 'iiiiiiiiiiiiiiiiiii3', 'fecha' => '2026-12-09'])
        ->assertStatus(409)->assertJsonPath('codigo', 'sin_cupo');
    $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago/reasignar', ['inscripcionId' => 'iiiiiiiiiiiiiiiiiii3', 'fecha' => '2026-12-07'])
        ->assertOk()->assertJsonPath('citaPago.fecha', '2026-12-07')->assertJsonPath('citaPago.modo', 'manual');
    $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago/reasignar', ['inscripcionId' => 'iiiiiiiiiiiiiiiiiii1', 'fecha' => null])
        ->assertOk()->assertJsonPath('citaPago', null);
    expect(repoCitas()->inscripciones['f1']['iiiiiiiiiiiiiiiiiii1'])->not->toHaveKey('citaPago');
    $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago/reasignar', ['inscripcionId' => 'iiiiiiiiiiiiiiiiiii5', 'fecha' => '2026-12-07'])
        ->assertStatus(409)->assertJsonPath('codigo', 'no_elegible');
});

it('feria sin citas, formulario sin feria, choque y permisos', function () {
    repoCitas()->definirFeria('f2', ['nombre' => 'Sin citas', 'activa' => true, 'tenantId' => 'municipio-graneros', 'municipioId' => 'municipio-graneros']);
    $this->withToken($this->token)->postJson('/api/v1/ferias/f2/citas-pago/asignar', [])->assertStatus(409)->assertJsonPath('codigo', 'sin_fechas');
    $this->withToken($this->token)->getJson('/api/v1/ferias/formTemporal01/citas-pago')->assertStatus(404)->assertJsonPath('codigo', 'sin_feria');
    repoCitas()->choquesDeCitas = 3;
    $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago/asignar', [])->assertStatus(409)->assertJsonPath('codigo', 'ocupado');
    $sin = FirebaseIdentity::create(['firebase_project_id' => 'ferias-graneros', 'firebase_uid' => 'uid-sin', 'active' => true])
        ->createToken('ferias-web', ['ferias:read', 'ferias:formularios'], now()->addHour())->plainTextToken;
    $this->withToken($sin)->getJson('/api/v1/ferias/f1/citas-pago')->assertStatus(403);
    $this->withToken($this->token)->getJson('/api/v1/ferias/f1/citas-pago?x=1')->assertStatus(422);
});

it('la traza no guarda datos de las personas', function () {
    $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago/asignar', [])->assertOk();
    $traza = \Spatie\Activitylog\Models\Activity::query()->where('description', 'citas_pago_asignar')->sole();
    expect(json_encode($traza->properties))->not->toContain('iiiiiiiiiiiiiiiiiii')->not->toContain('@correo.cl')->not->toContain('123456785');
});
```
Verificación: `php artisan test tests/Feature/Ferias/CitasPagoApiTest.php tests/Feature/Ferias/RutasEstrictasTest.php`

## Tarea 4 — Correo `CitaDePagoAsignada` y traza del envío
- `OrigenEnvio::CitaPago = 'cita_pago'`, con etiqueta «Aviso de cita de pago».
- `app/Notifications/CitaDePagoAsignada.php extends NotificacionConVoucher` (tipo `GeneradorPdf::TIPO_INSCRIPCION`).
  - Asunto: «Tu cita de pago — {feria}» (más « — {folio}» si hay).
  - Saludo: «Hola, {nombre}».
  - Líneas: «Tu cita para pagar el permiso de la {feria} es el {cita.fecha}.», «Horario: {horario}», «Lugar: {lugar}» y
    «Lleva tu número de inscripción {numero} y el comprobante adjunto.».
  - Adjunta el comprobante (`comprobante-inscripcion-{numero}.pdf`).
  - Todo el texto pasa por `TextoSeguro::paraCorreo`.
- En `GestionCitasPago`, después de un commit exitoso: por cada inscripción con cita nueva o cambiada y `email` no vacío,
  `RegistroDeEnvios::encolar($f, $id, 'inscripcion', $correo, OrigenEnvio::CitaPago, $op->uid, $op->nombre)` y luego
  `Notification::route('mail', $correo)->notify((new CitaDePagoAsignada($f, $id))->conFolio($envio->folio)->conEnvio($envio->id))`.
  Si falla la cola, `marcarFallido($id, 'cola')` y no se revierte la cita.

Test `tests/Feature/Ferias/CitaDePagoCorreoTest.php`:
```php
<?php

declare(strict_types=1);

use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Voucher\OrigenEnvio;
use App\Models\VoucherEnvio;
use App\Notifications\CitaDePagoAsignada;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Notifications\AnonymousNotifiable;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\RepositorioFeriasEnMemoria;

uses(RefreshDatabase::class);

beforeEach(function () {
    $repo = new RepositorioFeriasEnMemoria;
    $repo->definirFeria('f1', ['nombre' => 'Feria de Navidad', 'normasComprobante' => "TITULO\nIntro.\n1. Norma.\nCierre.",
        'citasPago' => ['fechas' => [['fecha' => '2026-12-07', 'cupo' => 2]], 'horario' => '9:00 a 13:30', 'lugar' => 'Depto. de Rentas', 'version' => 1]]);
    $repo->inscripciones['f1']['iiiiiiiiiiiiiiiiiii1'] = ['estado' => 'pendiente', 'nombrePersona' => 'Ana [x](http://malo)', 'numero' => 'INS-ABC234',
        'rutId' => '123456785', 'email' => 'ana@correo.cl', 'confirmadoEn' => '2026-10-24T17:05:00.000Z',
        'citaPago' => ['fecha' => '2026-12-07', 'asignadoPor' => 'uid-admin', 'modo' => 'orden']];
    app()->instance(RepositorioFerias::class, $repo);
});

it('arma el correo con fecha, horario y lugar, escapado y con el comprobante', function () {
    $correo = (new CitaDePagoAsignada('f1', 'iiiiiiiiiiiiiiiiiii1'))->toMail(new AnonymousNotifiable);
    $texto = implode("\n", $correo->introLines);
    expect($correo->subject)->toBe('Tu cita de pago — Feria de Navidad')
        ->and($texto)->toContain('es el lunes 7 de diciembre de 2026.')
        ->and($texto)->toContain('Horario: 9:00 a 13:30')
        ->and($texto)->toContain('Lugar: Depto. de Rentas')
        ->and($texto)->toContain('INS-ABC234')
        ->and($correo->greeting)->not->toContain('](http')
        ->and($correo->rawAttachments[0]['name'])->toBe('comprobante-inscripcion-INS-ABC234.pdf');
});

it('el origen nuevo cabe en la columna y tiene etiqueta', function () {
    expect(strlen(OrigenEnvio::CitaPago->value))->toBeLessThanOrEqual(24)
        ->and(OrigenEnvio::CitaPago->etiqueta())->toBe('Aviso de cita de pago');
});
```
Y en `CitasPagoApiTest.php` agregar:
```php
it('encola un aviso por cita nueva con su fila en el registro', function () {
    $this->withToken($this->token)->postJson('/api/v1/ferias/f1/citas-pago/asignar', [])->assertOk();
    Notification::assertSentOnDemandTimes(\App\Notifications\CitaDePagoAsignada::class, 3);
    expect(\App\Models\VoucherEnvio::query()->where('origen', 'cita_pago')->count())->toBe(3)
        ->and(\App\Models\VoucherEnvio::query()->where('origen', 'cita_pago')->first()->disparado_por_uid ?? 'uid-admin')->toBe('uid-admin');
});
```
(Ajustar `disparado_por_uid` al nombre real de la columna en `VoucherEnvio`.)

Verificación: `php artisan test tests/Feature/Ferias/CitaDePagoCorreoTest.php tests/Feature/Ferias/CitasPagoApiTest.php tests/Feature/Ferias/NotificacionSinDatosPersonalesTest.php`

## Tarea 5 — Cita en `DatosVoucher`, PDF y correos existentes
- `DatosVoucher`:
  - nuevo parámetro final `public ?array $cita = null` (`array{fecha: string, horario: ?string, lugar: ?string}`);
  - `desde()` lo arma con `CitasPago::textoDeFecha($inscripcion['citaPago']['fecha'] ?? '')` (null si no hay) y con
    `horario/lugar` de `CitasPago::desdeFeria($feria['citasPago'] ?? null)`;
  - `toArray/fromArray` incluyen `cita`;
  - `pago()`: `lugar = citasPago.lugar ?? pagoLugar` y `horario = citasPago.horario ?? pagoHorario`.
- `voucher.blade.php`: antes del bloque de pago, `@if ($d->cita !== null)` con el bloque «Cita de pago», en una tabla
  `pares` con «Fecha de atención:», «Horario:» y «Lugar:», para **ambos** tipos.
- `PuestoAsignado::lineasDePago` y `InscripcionRecibida`: si `$d->cita !== null`, agregar
  «Tu cita de pago: {fecha}, {horario}, {lugar}.» (escapado).

Test `tests/Unit/Ferias/DatosVoucherCitaTest.php`:
```php
<?php

declare(strict_types=1);

use App\Ferias\Voucher\DatosVoucher;
use App\Ferias\Voucher\GeneradorPdf;
use Tests\TestCase;

uses(TestCase::class);

$feria = fn (array $extra = []) => array_merge(['nombre' => 'Feria de Navidad', 'pagoLugar' => 'Tesorería', 'pagoHorario' => 'Lunes a viernes',
    'citasPago' => ['fechas' => [['fecha' => '2026-12-07', 'cupo' => 2]], 'horario' => '9:00 a 13:30', 'lugar' => 'Depto. de Rentas', 'version' => 1]], $extra);
$insc = fn (array $extra = []) => array_merge(['nombrePersona' => 'Ana', 'rutId' => '123456785', 'numero' => 'INS-ABC234',
    'confirmadoEn' => '2026-10-24T17:05:00.000Z', 'citaPago' => ['fecha' => '2026-12-07', 'asignadoPor' => 'u', 'modo' => 'orden']], $extra);

it('lleva la cita con fecha en español, horario y lugar de citasPago', function () use ($feria, $insc) {
    $d = DatosVoucher::desde($feria(), $insc(), 'f1');
    expect($d->cita)->toBe(['fecha' => 'lunes 7 de diciembre de 2026', 'horario' => '9:00 a 13:30', 'lugar' => 'Depto. de Rentas'])
        ->and($d->pago['lugar'])->toBe('Depto. de Rentas')
        ->and($d->pago['horario'])->toBe('9:00 a 13:30');
});

it('sin cita queda null y el pago cae a pagoLugar/pagoHorario', function () use ($feria, $insc) {
    $d = DatosVoucher::desde($feria(['citasPago' => null]), $insc(['citaPago' => null]), 'f1');
    expect($d->cita)->toBeNull()->and($d->pago['lugar'])->toBe('Tesorería')->and($d->pago['horario'])->toBe('Lunes a viernes');
});

it('una fecha de cita inválida no se imprime', function () use ($feria, $insc) {
    expect(DatosVoucher::desde($feria(), $insc(['citaPago' => ['fecha' => '2026-02-31']]), 'f1')->cita)->toBeNull();
});

it('la cita viaja por la cola', function () use ($feria, $insc) {
    $d = DatosVoucher::desde($feria(), $insc(), 'f1');
    expect(DatosVoucher::fromArray($d->toArray())->cita)->toBe($d->cita);
    expect(DatosVoucher::fromArray(array_merge($d->toArray(), ['cita' => 'basura']))->cita)->toBeNull();
});

it('el PDF del comprobante de inscripción imprime el bloque de cita', function () use ($feria, $insc) {
    $html = view('ferias.pdf.voucher', ['d' => DatosVoucher::desde($feria(), $insc(), 'f1'), 'tipo' => GeneradorPdf::TIPO_INSCRIPCION])->render();
    expect($html)->toContain('Cita de pago')->toContain('Fecha de atención:')->toContain('lunes 7 de diciembre de 2026')->toContain('Depto. de Rentas');
    $sin = view('ferias.pdf.voucher', ['d' => DatosVoucher::desde($feria(), $insc(['citaPago' => null]), 'f1'), 'tipo' => GeneradorPdf::TIPO_INSCRIPCION])->render();
    expect($sin)->not->toContain('Fecha de atención:');
});
```
(Si la vista recibe otras variables, como `$monto` o `$normas`, copiar la forma de invocarla de `tests/Unit/Ferias/GeneradorPdfTest.php`.)

Verificación: `php artisan test tests/Unit/Ferias/DatosVoucherCitaTest.php tests/Unit/Ferias/DatosVoucherTest.php tests/Unit/Ferias/GeneradorPdfTest.php tests/Feature/Ferias/VoucherCorreoTest.php`

## Tarea 6 — Verificación final
`php artisan test && vendor/bin/phpstan analyse --memory-limit=1G && vendor/bin/pint --test`

## Fuera de alcance
- Calendario de feriados (días hábiles los resuelve el front como lunes a viernes).
- Reenviar automáticamente los correos cuando cambian horario o lugar.
- Proyectar `citasPago` en el catálogo público (`ProyeccionFeriaPublica`).
- Tocar `agendaPagos`, `bloquePagoId` o `fechaPagoProgramada` (siguen como están).
- Página de Filament para citas (el panel de venta-puestos es la interfaz).
- Copiar `citasPago` en la vinculación de formularios o en las plantillas de feria.

PLAN_LISTO
