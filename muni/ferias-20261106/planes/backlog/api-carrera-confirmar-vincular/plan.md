# Plan: carrera entre confirmar una inscripción del formulario sin feria y vincularlo (P2-16, B-1 sin-feria)

Instrucciones al constructor (obligatorias):
- Worktree nuevo desde `origin/develop` (c5e9871):
  `git -C /home/cesar/Dev/muni/ferias-api-graneros fetch origin && git -C /home/cesar/Dev/muni/ferias-api-graneros worktree add -b bugfix/claude-carrera-confirmar-vincular-20261108 /home/cesar/Dev/muni/.worktrees/api-carrera-confirmar-vincular-20261108 origin/develop`.
  Corre `composer install --no-interaction` (sin dependencias nuevas) y `sesion tomar . "api-carrera-confirmar-vincular"`.
- Verificaciones desde la raíz del worktree con
  `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh api-carrera-confirmar-vincular <N|final> [--rojo] '<cmd>'`.
- Emulador de Firestore (solo para el test de la Tarea 2):
  - Si `timeout 2 bash -c '</dev/tcp/127.0.0.1/8181'` responde, usa `FIRESTORE_EMULATOR_HOST=127.0.0.1:8181`.
  - Si no, crea `/tmp/claude-1000/api-carrera-confirmar-vincular/firebase.json` con
    `{"emulators":{"firestore":{"host":"127.0.0.1","port":8187},"ui":{"enabled":false}}}` y envuelve el comando con
    `npx --yes firebase-tools@15.34.0 emulators:exec --config /tmp/claude-1000/api-carrera-confirmar-vincular/firebase.json --only firestore --project demo-ferias-api "FIRESTORE_EMULATOR_HOST=127.0.0.1:8187 <cmd>"`.
- Un commit por tarea, convencional y en español, sin atribución a IA. Los logs llevan solo ids y estados, nunca
  datos personales.

## Diagnóstico
1. `app/Http/Controllers/Ferias/ConfirmacionController.php`, en este orden:
   - `:110-134` lee el espejo del formulario y decide dónde confirmar (si hay `vinculadoA`, el destino).
   - `:136-154` lee la inscripción.
   - `:172-189` escribe con `confirmarInscripcion` o `confirmarInscripcionConCupo`.

   Entre la lectura `:111` y la escritura no hay nada que ate el espejo: la decisión «origen» queda vieja si alguien
   vincula entremedio.
2. `app/Ferias/Formularios/GestionFormularios.php:491-548`: `vincular` congela (`:510`), lista (`:518`) y copia una por
   una (`:524`). La copia la hace `FirestoreRest::copiarInscripcion` (`app/Ferias/Firebase/FirestoreRest.php:2062-2124`),
   que lee el origen sin transacción y lo escribe en el destino.
3. La escritura de confirmación solo lleva como precondición el `updateTime` de la **inscripción**:
   - `FirestoreRest.php:2495-2526` (`confirmarInscripcion`).
   - `:2310-2379` (`confirmarInscripcionConCupo`; el espejo se lee en `:2336` fuera de toda transacción).
   - La copia no toca el origen, así que la precondición se cumple.
   - Resultado: **el origen queda confirmado, el destino queda `por_confirmar`** y la purga lo borra. El vecino pierde
     su confirmación.
4. Falso «Conflicto» al relanzar `vincular` cuando la copia ya se confirmó en el destino.
   - `FirestoreRest.php:2111-2113`: cualquier diferencia entre origen y destino es `Conflicto`.
   - En el doble en memoria pasa lo mismo: `tests/Fakes/RepositorioFeriasEnMemoria.php:554-578`.
5. Contrato de las dos confirmaciones: `app/Ferias/Contratos/RepositorioFerias.php:136`, `:546`.
   - Implementadores: `FirestoreRest` y `tests/Fakes/RepositorioFeriasEnMemoria.php` (`:646-692`, `:781-813`). El doble
     ya tiene ganchos de carrera (`antesDeCongelar` `:481`, `antesDeEscribir` `:354`).
   - Ya existen transacciones REST: `beginTransaction`/`rollback` (`FirestoreRest.php:2932-2963`),
     `leerDocumento($ruta, $transaccion)` (`:3783-3807`) y el precedente `borrarOrigenCopiado` (`:2139-2210`).
6. `docs/FORMULARIO-SIN-FERIA.md:235-238` documenta B-1 como «riesgo conocido» abierto.

**Corrección elegida (transacción con precondición sobre el espejo):**
- Cuando se confirma en el **origen** de un formulario sin feria, la confirmación corre en una transacción que lee el
  espejo del formulario.
- Si al momento del commit el espejo tiene `vinculadoA`, no se escribe en el origen y se lanza `FormularioYaVinculado`.
- El controlador reintenta una vez desde el comienzo y resuelve el destino.
- Firestore serializa la transacción con el congelamiento:
  - o la confirmación entra antes del congelamiento y la copia lleva el estado confirmado;
  - o aborta (ABORTED), se relee el espejo y se confirma la copia del destino.

No hace falta un cerrojo aparte: el espejo ya es el cerrojo, porque `congelarParaVincular` lo escribe.

## Patrones de diseño (Refactoring Guru)
- ¿Amerita patrón? No: es una precondición transaccional más en dos métodos del repositorio, una excepción de contrato y un reintento en el controlador; no hay tres variantes ni acoplamiento probado.

## Tarea 1 — Reproducir la carrera y cerrarla en el contrato, el doble y el controlador
Archivos:
- `app/Ferias/Contratos/FormularioYaVinculado.php` (nuevo).
- `app/Ferias/Contratos/RepositorioFerias.php`.
- `tests/Fakes/RepositorioFeriasEnMemoria.php`.
- `app/Http/Controllers/Ferias/ConfirmacionController.php`.
- `app/Ferias/Firebase/FirestoreRest.php`: **solo la firma** en esta tarea (el parámetro se acepta; la lógica va en la
  Tarea 2).
- Test nuevo: `tests/Feature/Ferias/CarreraConfirmarVincularTest.php`.

Paso 0, antes del rojo: agrega al doble **solo** el gancho y llámalo como primera línea de las dos confirmaciones, sin
guarda todavía:
```php
    /**
     * Se ejecuta al entrar a confirmar, después de que el controlador leyó el espejo y la inscripción. Los tests
     * lo usan para vincular el formulario en ese instante (la carrera B-1).
     *
     * @var (Closure(): void)|null
     */
    public ?Closure $antesDeConfirmar = null;
```
Contratos (después del rojo):
```php
// app/Ferias/Contratos/FormularioYaVinculado.php
/** El formulario sin feria se vinculó entre la lectura de su espejo y la confirmación: no se escribió nada. */
final class FormularioYaVinculado extends RuntimeException
{
    public function __construct() { parent::__construct('el formulario se vinculó a una feria durante la confirmación'); }
}

// RepositorioFerias (agrega el parámetro opcional y documenta en el docblock):
// "Con $formularioSinVincular, la escritura solo vale si inscripciones_publicas/{$formularioSinVincular} sigue
//  sin `vinculadoA` en el commit (transacción); si no, lanza FormularioYaVinculado y no escribe."
public function confirmarInscripcion(string $feriaId, string $id, string $tokenHash, string $numero, ?string $formularioSinVincular = null): bool;
public function confirmarInscripcionConCupo(string $feriaId, string $id, string $tokenHash, string $numero, string $formularioId, ?string $formularioSinVincular = null): ResultadoConfirmacion;
```
En el doble, dentro de las dos confirmaciones, el orden es:
1. el gancho;
2. `lanzarEnConfirmar`;
3. `if ($formularioSinVincular !== null && ($this->espejos[$formularioSinVincular]['vinculadoA'] ?? null) !== null) throw new FormularioYaVinculado;`;
4. lo de siempre.

Controlador:
- Mueve el cuerpo de `confirmar` (desde `:103`) a
  `private function confirmarEnlace(string $feriaId, string $id, string $token, bool $reintento): Response`.
  `confirmar` lo llama con `false`.
- Calcula la guarda después de resolver el destino:
  `$guardia = FormularioSinFeria::esSinFeria($espejo) && $feriaId === $formularioId ? $formularioId : null;`.
  Se pasa como último argumento a las dos confirmaciones (`:179`, `:183`).
- Agrega `catch (FormularioYaVinculado)` **antes** del `catch (Throwable)` de `:185`:
  - si `! $reintento`, devuelve `$this->confirmarEnlace($formularioId, $id, $token, true)`;
  - si no, `registrar('error', $formularioId)` y `enlaceInvalido()`.
- Comentario: «B-1: lo vincularon entre la lectura del espejo y la escritura; no se confirma el origen: se relee y se
  confirma la copia del destino».

Test nuevo (completo; falla antes porque el origen queda confirmado y el destino `por_confirmar`):
```php
<?php

// tests/Feature/Ferias/CarreraConfirmarVincularTest.php — aceptación api-carrera-confirmar-vincular T1; no modificar sin el arquitecto.
declare(strict_types=1);

use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Formularios\GestionFormularios;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\RepositorioFeriasEnMemoria;

const FORM_CARRERA = 'formularioCarrera001';
const ID_CARRERA = 'bbbbbbbbbbbbbbbbbbb1';
const DESTINO_CARRERA = 'feria-destino';

beforeEach(function () {
    Cache::flush();
    config()->set('ferias.tenant_id', 'municipio-graneros');
    $this->repo = new RepositorioFeriasEnMemoria;
    app()->instance(RepositorioFerias::class, $this->repo);
    Notification::fake();
    $this->token = str_repeat('c', 40);
    $this->repo->espejos[FORM_CARRERA] = [
        'nombre' => 'Formulario', 'abierta' => true, 'sinFeria' => true,
        'tenantId' => 'municipio-graneros', 'municipioId' => 'municipio-graneros',
    ];
    $this->repo->definirFeria(DESTINO_CARRERA, ['nombre' => 'Destino', 'activa' => true, 'municipioId' => 'municipio-graneros']);
    $this->repo->inscripciones[FORM_CARRERA][ID_CARRERA] = [
        'estado' => 'por_confirmar', 'tokenHash' => hash('sha256', $this->token),
        'confirmarAntesDe' => now()->addHour()->toIso8601String(), 'creadoEn' => '2026-11-08T12:00:00Z',
        'email' => 'ana@correo.cl', 'nombrePersona' => 'Ana Prueba Soto', 'rutId' => '123456785', 'giro' => 'Bazar',
    ];
});

function confirmarEnCarrera(string $token): Illuminate\Testing\TestResponse
{
    return test()->post('/api/v1/inscripciones/confirmar', ['f' => FORM_CARRERA, 'i' => ID_CARRERA, 't' => $token]);
}

function vincularEnCarrera(RepositorioFeriasEnMemoria $repo): App\Ferias\Formularios\ResultadoGestion
{
    return (new GestionFormularios($repo))->vincular(FORM_CARRERA, DESTINO_CARRERA);
}

it('vincular entre la lectura del espejo y la confirmación: se confirma la copia del destino, no el origen', function () {
    $this->repo->antesDeConfirmar = function () {
        $this->repo->antesDeConfirmar = null;
        expect(vincularEnCarrera($this->repo)->ok)->toBeTrue();
    };

    confirmarEnCarrera($this->token)->assertOk()->assertViewIs('ferias.confirmada');

    $destino = $this->repo->inscripciones[DESTINO_CARRERA][ID_CARRERA];
    expect($destino['estado'])->toBe('pendiente')
        ->and($destino['numero'])->toMatch('/^INS-[A-Z2-9]{6}$/')
        ->and($destino)->not->toHaveKey('tokenHash')
        ->and($this->repo->inscripciones[FORM_CARRERA][ID_CARRERA]['estado'])->toBe('por_confirmar');
});

it('con cupo: la misma carrera confirma el destino y cobra el cupo del formulario', function () {
    $this->repo->espejos[FORM_CARRERA]['maxInscripciones'] = 5;
    $this->repo->antesDeConfirmar = function () {
        $this->repo->antesDeConfirmar = null;
        expect(vincularEnCarrera($this->repo)->ok)->toBeTrue();
    };

    confirmarEnCarrera($this->token)->assertOk()->assertViewIs('ferias.confirmada');

    expect($this->repo->inscripciones[DESTINO_CARRERA][ID_CARRERA]['estado'])->toBe('pendiente')
        ->and($this->repo->inscripciones[FORM_CARRERA][ID_CARRERA]['estado'])->toBe('por_confirmar')
        ->and($this->repo->contadores[FORM_CARRERA] ?? 0)->toBe(1);
});

it('congelado pero aún sin copia: no escribe en el origen; tras la copia el mismo enlace confirma el destino', function () {
    $this->repo->antesDeConfirmar = function () {
        $this->repo->antesDeConfirmar = null;
        $this->repo->congelarParaVincular(FORM_CARRERA, DESTINO_CARRERA);
    };

    confirmarEnCarrera($this->token)->assertOk()->assertViewIs('ferias.enlace-invalido');

    expect($this->repo->inscripciones[FORM_CARRERA][ID_CARRERA]['estado'])->toBe('por_confirmar')
        ->and($this->repo->inscripciones[DESTINO_CARRERA][ID_CARRERA] ?? null)->toBeNull();

    expect(vincularEnCarrera($this->repo)->ok)->toBeTrue();
    confirmarEnCarrera($this->token)->assertOk()->assertViewIs('ferias.confirmada');
    expect($this->repo->inscripciones[DESTINO_CARRERA][ID_CARRERA]['estado'])->toBe('pendiente');
});

it('confirmar antes de vincular: la copia ya viaja confirmada', function () {
    confirmarEnCarrera($this->token)->assertOk()->assertViewIs('ferias.confirmada');
    expect(vincularEnCarrera($this->repo)->ok)->toBeTrue()
        ->and($this->repo->inscripciones[DESTINO_CARRERA][ID_CARRERA]['estado'])->toBe('pendiente');
});
```
Verificación:
- Rojo (con el paso 0 hecho): `verificar.sh api-carrera-confirmar-vincular 1 --rojo 'php vendor/bin/pest tests/Feature/Ferias/CarreraConfirmarVincularTest.php'`.
- Verde: `verificar.sh api-carrera-confirmar-vincular 1 'php vendor/bin/pest tests/Feature/Ferias/CarreraConfirmarVincularTest.php tests/Feature/Ferias/FormularioSinFeriaConfirmacionTest.php tests/Feature/Ferias/ConfirmacionControllerTest.php tests/Feature/Ferias/ConfirmacionFeriaTerminadaTest.php tests/Feature/Ferias/PaginaDeConfirmacionTest.php tests/Unit/Ferias/GestionFormulariosTest.php tests/Unit/Ferias/RepositorioFeriasEnMemoriaTest.php'`.

Criterio: una feria normal (sin `sinFeria`) y la confirmación en el destino ya vinculado pasan `null` como guarda y no
cambian de camino.

## Tarea 2 — `FirestoreRest`: la guarda en una transacción
Archivos:
- `app/Ferias/Firebase/FirestoreRest.php`.
- Tests nuevos: `tests/Unit/Ferias/FirestoreRestConfirmarVinculoTest.php` y
  `tests/Feature/Ferias/ConfirmarVinculadoEmuladorTest.php`.

Contrato (solo cuando `$formularioSinVincular !== null`; sin él, el camino de hoy no cambia: ni `beginTransaction` ni
otras lecturas):
- Hasta 3 intentos. En cada uno, `$tx = beginTransaction()` y lee **en este orden y con `$tx`**:
  1. el espejo `inscripciones_publicas/{formularioSinVincular}`;
  2. la inscripción;
  3. solo en la variante con cupo, el contador.

  El cupo (`maxInscripciones`) sale del espejo leído en el paso 1.
- Si el espejo tiene `vinculadoA` (no nulo): `rollback($tx)` y `throw new FormularioYaVinculado`.
- Si la inscripción no está `por_confirmar` con ese testigo: `rollback($tx)` y devuelve
  `false`/`ResultadoConfirmacion::NoConfirmada`.
- El commit lleva `'transaction' => $tx` y las **mismas** escrituras y precondiciones de hoy
  (`escrituraDeConfirmacion`/`escrituraDeListaDeEspera` con `updateTime`, más el contador con `updateTime` o
  `exists=false`).
- Si el commit sale bien, devuelve lo de siempre. Con `ABORTED` o un choque (`esChoque`), reintenta (la transacción
  ya terminó: no hay rollback). Cualquier otro error lanza `RuntimeException`.
- Si un error inesperado ocurre antes del commit, hace `rollback` en un `try` (sin tapar el primer error) y relanza.
- Si se agotan los intentos: `RuntimeException('la confirmación chocó en cada intento')`.

Test unitario (completo):
```php
<?php

// tests/Unit/Ferias/FirestoreRestConfirmarVinculoTest.php — aceptación api-carrera-confirmar-vincular T2; no modificar sin el arquitecto.
declare(strict_types=1);

use App\Ferias\Contratos\FormularioYaVinculado;
use App\Ferias\Contratos\ResultadoConfirmacion;
use App\Ferias\Firebase\FirestoreRest;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

uses(TestCase::class);

beforeEach(function () {
    config()->set('ferias.project_id', 'demo-ferias-api');
    config()->set('ferias.emulador_host', '127.0.0.1:8181');
});

function docVinculoRest(array $campos, string $updateTime = '2026-11-08T12:00:00.000001Z'): array
{
    return ['name' => 'projects/demo-ferias-api/databases/(default)/documents/x', 'fields' => $campos, 'updateTime' => $updateTime];
}

function espejoVinculoRest(bool $vinculado, ?int $maximo = null): array
{
    $campos = ['sinFeria' => ['booleanValue' => true]];
    if ($vinculado) {
        $campos['vinculadoA'] = ['stringValue' => 'feria-destino'];
    }
    if ($maximo !== null) {
        $campos['maxInscripciones'] = ['integerValue' => (string) $maximo];
    }

    return docVinculoRest($campos);
}

function inscripcionVinculoRest(string $estado = 'por_confirmar'): array
{
    return docVinculoRest(['estado' => ['stringValue' => $estado], 'tokenHash' => ['stringValue' => 'huella-del-testigo']], '2026-11-08T12:00:00.000002Z');
}

/** @return list<Illuminate\Http\Client\Request> */
function peticionesVinculo(): array
{
    return Http::recorded()->map(fn (array $par) => $par[0])->values()->all();
}

function commitsVinculo(): array
{
    return array_values(array_filter(peticionesVinculo(), fn ($p) => str_ends_with($p->url(), ':commit')));
}

it('con la guarda, lee espejo e inscripción dentro de la transacción y confirma en su commit', function () {
    Http::fakeSequence()
        ->push(['transaction' => 'tx-vinculo'], 200)
        ->push(espejoVinculoRest(false), 200)
        ->push(inscripcionVinculoRest(), 200)
        ->push([], 200);

    expect((new FirestoreRest)->confirmarInscripcion('F', 'aaaaaaaaaaaaaaaaaaa1', 'huella-del-testigo', 'INS-ABCDEF', 'F'))->toBeTrue();

    $p = peticionesVinculo();
    expect($p)->toHaveCount(4)
        ->and($p[0]->url())->toEndWith(':beginTransaction')
        ->and($p[1]->url())->toContain('/inscripciones_publicas/F')
        ->and($p[1]->url())->toContain('transaction=tx-vinculo')
        ->and($p[2]->url())->toContain('/ferias/F/inscripciones/aaaaaaaaaaaaaaaaaaa1')
        ->and($p[2]->url())->toContain('transaction=tx-vinculo');

    $commit = $p[3]->data();
    expect($commit['transaction'])->toBe('tx-vinculo')
        ->and($commit['writes'])->toHaveCount(1)
        ->and($commit['writes'][0]['currentDocument'])->toBe(['updateTime' => '2026-11-08T12:00:00.000002Z'])
        ->and($commit['writes'][0]['update']['fields']['estado'])->toBe(['stringValue' => 'pendiente']);
});

it('si el formulario ya está vinculado, deshace la transacción, no escribe y lo avisa', function () {
    Http::fakeSequence()
        ->push(['transaction' => 'tx-vinculo'], 200)
        ->push(espejoVinculoRest(true), 200)
        ->push([], 200);

    expect(fn () => (new FirestoreRest)->confirmarInscripcion('F', 'aaaaaaaaaaaaaaaaaaa1', 'huella-del-testigo', 'INS-ABCDEF', 'F'))
        ->toThrow(FormularioYaVinculado::class);

    $p = peticionesVinculo();
    expect(commitsVinculo())->toBe([])
        ->and(end($p)->url())->toEndWith(':rollback');
});

it('si lo vinculan entre la lectura y el commit, Firestore aborta; al releer ve el vínculo y no escribe', function () {
    Http::fakeSequence()
        ->push(['transaction' => 'tx-vinculo'], 200)
        ->push(espejoVinculoRest(false), 200)
        ->push(inscripcionVinculoRest(), 200)
        ->push(['error' => ['code' => 409, 'status' => 'ABORTED']], 409)
        ->push(['transaction' => 'tx-vinculo-2'], 200)
        ->push(espejoVinculoRest(true), 200)
        ->push([], 200);

    expect(fn () => (new FirestoreRest)->confirmarInscripcion('F', 'aaaaaaaaaaaaaaaaaaa1', 'huella-del-testigo', 'INS-ABCDEF', 'F'))
        ->toThrow(FormularioYaVinculado::class);

    $p = peticionesVinculo();
    expect(commitsVinculo())->toHaveCount(1)
        ->and(end($p)->url())->toEndWith(':rollback')
        ->and(end($p)->data()['transaction'])->toBe('tx-vinculo-2');
});

it('con la guarda, una inscripción que ya no está por confirmar se deshace sin escribir', function () {
    Http::fakeSequence()
        ->push(['transaction' => 'tx-vinculo'], 200)
        ->push(espejoVinculoRest(false), 200)
        ->push(inscripcionVinculoRest('pendiente'), 200)
        ->push([], 200);

    expect((new FirestoreRest)->confirmarInscripcion('F', 'aaaaaaaaaaaaaaaaaaa1', 'huella-del-testigo', 'INS-ABCDEF', 'F'))->toBeFalse()
        ->and(commitsVinculo())->toBe([]);
});

it('con cupo y guarda: espejo, inscripción y contador en la transacción, y el contador en el mismo commit', function () {
    Http::fakeSequence()
        ->push(['transaction' => 'tx-cupo'], 200)
        ->push(espejoVinculoRest(false, 5), 200)
        ->push(inscripcionVinculoRest(), 200)
        ->push(['error' => ['code' => 404, 'status' => 'NOT_FOUND']], 404)
        ->push([], 200);

    expect((new FirestoreRest)->confirmarInscripcionConCupo('F', 'aaaaaaaaaaaaaaaaaaa1', 'huella-del-testigo', 'INS-ABCDEF', 'F', 'F'))
        ->toBe(ResultadoConfirmacion::Confirmada);

    $p = peticionesVinculo();
    expect($p[1]->url())->toContain('/inscripciones_publicas/F')
        ->and($p[2]->url())->toContain('/inscripciones/aaaaaaaaaaaaaaaaaaa1')
        ->and($p[3]->url())->toContain('/contadores/inscripciones');
    foreach ([1, 2, 3] as $i) {
        expect($p[$i]->url())->toContain('transaction=tx-cupo');
    }

    $commit = commitsVinculo()[0]->data();
    expect($commit['transaction'])->toBe('tx-cupo')
        ->and($commit['writes'])->toHaveCount(2)
        ->and($commit['writes'][1]['currentDocument'])->toBe(['exists' => false])
        ->and($commit['writes'][1]['update']['fields']['total'])->toBe(['integerValue' => '1']);
});

it('con cupo y el formulario vinculado: no escribe', function () {
    Http::fakeSequence()
        ->push(['transaction' => 'tx-cupo'], 200)
        ->push(espejoVinculoRest(true, 5), 200)
        ->push([], 200);

    expect(fn () => (new FirestoreRest)->confirmarInscripcionConCupo('F', 'aaaaaaaaaaaaaaaaaaa1', 'huella-del-testigo', 'INS-ABCDEF', 'F', 'F'))
        ->toThrow(FormularioYaVinculado::class)
        ->and(commitsVinculo())->toBe([]);
});

it('sin guarda, el camino de siempre: sin transacción', function () {
    Http::fakeSequence()
        ->push(inscripcionVinculoRest(), 200)
        ->push([], 200);

    expect((new FirestoreRest)->confirmarInscripcion('F', 'aaaaaaaaaaaaaaaaaaa1', 'huella-del-testigo', 'INS-ABCDEF'))->toBeTrue();

    $p = peticionesVinculo();
    expect($p)->toHaveCount(2)
        ->and($p[0]->url())->not->toContain(':beginTransaction')
        ->and($p[1]->data())->not->toHaveKey('transaction');
});
```
Test contra el emulador (completo; se salta si no hay emulador):
```php
<?php

// tests/Feature/Ferias/ConfirmarVinculadoEmuladorTest.php — aceptación api-carrera-confirmar-vincular T2; no modificar sin el arquitecto.
declare(strict_types=1);

use App\Ferias\Contratos\FormularioYaVinculado;
use App\Ferias\Firebase\FirestoreRest;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;

function escribirEspejoVinculoEmulador(string $formId, array $campos): void
{
    $base = 'http://'.getenv('FIRESTORE_EMULATOR_HOST').'/v1/projects/demo-ferias-api/databases/(default)/documents';
    $r = Http::withHeaders(['Authorization' => 'Bearer owner'])->post($base.':commit', ['writes' => [[
        'update' => ['name' => 'projects/demo-ferias-api/databases/(default)/documents/inscripciones_publicas/'.$formId, 'fields' => $campos],
    ]]]);
    expect($r->successful())->toBeTrue('no se pudo escribir el espejo: '.$r->status());
}

beforeEach(function () {
    Cache::flush();
    config()->set('ferias.project_id', 'demo-ferias-api');
});

it('con el formulario vinculado no confirma en el origen; libre, confirma dentro de la transacción', function () {
    $repo = new FirestoreRest;
    $form = 'vinculo-'.bin2hex(random_bytes(4));
    $id = bin2hex(random_bytes(10));
    $tokenHash = hash('sha256', 'testigo-vinculo');

    $repo->crearInscripcion($form, $id, [
        'nombrePersona' => 'Ana Prueba Soto', 'email' => 'ana@correo.cl', 'estado' => 'por_confirmar', 'tokenHash' => $tokenHash,
    ]);
    escribirEspejoVinculoEmulador($form, ['sinFeria' => ['booleanValue' => true], 'vinculadoA' => ['stringValue' => 'feria-destino']]);

    expect(fn () => $repo->confirmarInscripcion($form, $id, $tokenHash, 'INS-AAAAAA', $form))->toThrow(FormularioYaVinculado::class);
    expect($repo->inscripcion($form, $id)['estado'])->toBe('por_confirmar');

    escribirEspejoVinculoEmulador($form, ['sinFeria' => ['booleanValue' => true]]);

    expect($repo->confirmarInscripcion($form, $id, $tokenHash, 'INS-BBBBBB', $form))->toBeTrue();
    $leida = $repo->inscripcion($form, $id);
    expect($leida['estado'])->toBe('pendiente')
        ->and($leida['numero'])->toBe('INS-BBBBBB')
        ->and($leida)->not->toHaveKey('tokenHash');
})->skip(! getenv('FIRESTORE_EMULATOR_HOST'));
```
Verificación:
- Rojo: `verificar.sh api-carrera-confirmar-vincular 2 --rojo 'php vendor/bin/pest tests/Unit/Ferias/FirestoreRestConfirmarVinculoTest.php'`.
- Verde: `verificar.sh api-carrera-confirmar-vincular 2 'php vendor/bin/pest tests/Unit/Ferias/FirestoreRestConfirmarVinculoTest.php tests/Unit/Ferias/FirestoreRestFormularioTest.php tests/Unit/Ferias/FirestoreRestEscrituraTest.php'`.
- Emulador: `verificar.sh api-carrera-confirmar-vincular 2 'FIRESTORE_EMULATOR_HOST=127.0.0.1:8181 php vendor/bin/pest tests/Feature/Ferias/ConfirmarVinculadoEmuladorTest.php tests/Feature/Ferias/FirestoreRestTest.php'`
  (o envuelto con la configuración temporal de las instrucciones). Debe correr, **no saltarse**.

## Tarea 3 — Relanzar `vincular` tras confirmar la copia del destino no es «Conflicto»
Archivos:
- `app/Ferias/CopiaDeInscripcion.php` (nuevo, puro).
- `app/Ferias/Firebase/FirestoreRest.php` (`copiarInscripcion`, rama del choque `:2109-2113`).
- `tests/Fakes/RepositorioFeriasEnMemoria.php` (`copiarInscripcion`).
- `docs/FORMULARIO-SIN-FERIA.md:235-238`.
- Tests nuevos: `tests/Unit/Ferias/CopiaDeInscripcionTest.php` y `tests/Feature/Ferias/RevincularConfirmadaTest.php`.

Contrato:
```php
final class CopiaDeInscripcion
{
    /**
     * ¿La del destino es ESTA inscripción, que avanzó después de copiarse? El origen sigue «por_confirmar» con su
     * testigo; el destino ya no tiene testigo y su estado es otro (se confirmó o pasó a lista de espera), con la
     * misma fecha de alta (no nula) y el mismo rutId. Campos decodificados (no crudos de Firestore).
     *
     * @param  array<string, mixed>  $origen
     * @param  array<string, mixed>  $destino
     */
    public static function avanzo(array $origen, array $destino): bool;
}
```
- En `FirestoreRest`: si `$enDestino !== null` y `CopiaDeInscripcion::avanzo($this->decodificar($interno), $this->decodificar($enDestino))`,
  sigue con la comprobación del contacto de hoy (`:2115-2121`) y, si el contacto coincide, devuelve `YaCopiada`. Si no
  avanzó, la comparación exacta de siempre.
- En el doble: `$igual = $this->inscripciones[$destinoId][$id] === $origen || CopiaDeInscripcion::avanzo($origen, $this->inscripciones[$destinoId][$id]);`.
- `esLaMismaInscripcion` (la limpieza) **no** cambia.
- Documentación: reemplaza el «Riesgo conocido (B-1)» por una línea que diga que la confirmación en el origen va en
  una transacción con el espejo (si se vincula entremedio, se confirma la copia del destino) y que relanzar `vincular`
  con una copia ya confirmada en el destino cuenta como «ya copiada».

Test unitario (completo):
```php
<?php

// tests/Unit/Ferias/CopiaDeInscripcionTest.php — aceptación api-carrera-confirmar-vincular T3; no modificar sin el arquitecto.
declare(strict_types=1);

use App\Ferias\CopiaDeInscripcion;

$origen = ['estado' => 'por_confirmar', 'tokenHash' => 'h1', 'creadoEn' => '2026-11-08T12:00:00Z', 'rutId' => '123456785', 'email' => 'a@correo.cl'];
$confirmada = ['estado' => 'pendiente', 'numero' => 'INS-ABCDEF', 'confirmadoEn' => '2026-11-08T12:05:00Z', 'creadoEn' => '2026-11-08T12:00:00Z', 'rutId' => '123456785', 'email' => 'a@correo.cl', 'avisoVoucher' => 'x'];

it('reconoce la copia confirmada o en lista de espera', function () use ($origen, $confirmada) {
    expect(CopiaDeInscripcion::avanzo($origen, $confirmada))->toBeTrue()
        ->and(CopiaDeInscripcion::avanzo($origen, ['estado' => 'lista_espera', 'creadoEn' => '2026-11-08T12:00:00Z', 'rutId' => '123456785']))->toBeTrue();
});

it('no la confunde con otra inscripción ni con una copia sin avanzar', function () use ($origen, $confirmada) {
    expect(CopiaDeInscripcion::avanzo($origen, [...$confirmada, 'creadoEn' => '2026-11-08T13:00:00Z']))->toBeFalse()
        ->and(CopiaDeInscripcion::avanzo($origen, [...$confirmada, 'rutId' => '111111111']))->toBeFalse()
        ->and(CopiaDeInscripcion::avanzo($origen, [...$confirmada, 'tokenHash' => 'h1']))->toBeFalse()
        ->and(CopiaDeInscripcion::avanzo($origen, [...$confirmada, 'estado' => 'por_confirmar']))->toBeFalse()
        ->and(CopiaDeInscripcion::avanzo([...$origen, 'estado' => 'pendiente'], $confirmada))->toBeFalse()
        ->and(CopiaDeInscripcion::avanzo(['estado' => 'por_confirmar', 'tokenHash' => 'h1'], ['estado' => 'pendiente']))->toBeFalse();
});
```
Test de integración (completo; falla antes porque el relanzamiento da `conflictos`):
```php
<?php

// tests/Feature/Ferias/RevincularConfirmadaTest.php — aceptación api-carrera-confirmar-vincular T3; no modificar sin el arquitecto.
declare(strict_types=1);

use App\Ferias\Contratos\RepositorioFerias;
use App\Ferias\Formularios\GestionFormularios;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Tests\Fakes\RepositorioFeriasEnMemoria;

const FORM_REVINCULAR = 'formularioRevincular';
const ID_REVINCULAR = 'ccccccccccccccccccc1';

beforeEach(function () {
    Cache::flush();
    config()->set('ferias.tenant_id', 'municipio-graneros');
    $this->repo = new RepositorioFeriasEnMemoria;
    app()->instance(RepositorioFerias::class, $this->repo);
    Notification::fake();
    $this->token = str_repeat('r', 40);
    $this->repo->espejos[FORM_REVINCULAR] = ['nombre' => 'Formulario', 'abierta' => true, 'sinFeria' => true,
        'tenantId' => 'municipio-graneros', 'municipioId' => 'municipio-graneros'];
    $this->repo->definirFeria('feria-destino', ['nombre' => 'Destino', 'activa' => true, 'municipioId' => 'municipio-graneros']);
    $this->repo->inscripciones[FORM_REVINCULAR][ID_REVINCULAR] = [
        'estado' => 'por_confirmar', 'tokenHash' => hash('sha256', $this->token),
        'confirmarAntesDe' => now()->addHour()->toIso8601String(), 'creadoEn' => '2026-11-08T12:00:00Z',
        'email' => 'ana@correo.cl', 'nombrePersona' => 'Ana Prueba Soto', 'rutId' => '123456785', 'giro' => 'Bazar',
    ];
    $this->gestion = new GestionFormularios($this->repo);
});

it('relanzar vincular con la copia ya confirmada en el destino la cuenta como ya copiada', function () {
    expect($this->gestion->vincular(FORM_REVINCULAR, 'feria-destino')->ok)->toBeTrue();
    test()->post('/api/v1/inscripciones/confirmar', ['f' => FORM_REVINCULAR, 'i' => ID_REVINCULAR, 't' => $this->token])
        ->assertOk()->assertViewIs('ferias.confirmada');

    $r = $this->gestion->vincular(FORM_REVINCULAR, 'feria-destino');

    expect($r->ok)->toBeTrue()
        ->and($r->datos)->toMatchArray(['copiadas' => 0, 'yaCopiadas' => 1, 'conflictos' => 0, 'idsEnConflicto' => []])
        ->and($this->repo->inscripciones['feria-destino'][ID_REVINCULAR]['estado'])->toBe('pendiente');
});

it('otra inscripción con el mismo id en el destino sigue siendo conflicto', function () {
    $this->repo->inscripciones['feria-destino'][ID_REVINCULAR] = [
        'estado' => 'pendiente', 'numero' => 'INS-ZZZZZZ', 'creadoEn' => '2026-11-01T09:00:00Z', 'rutId' => '123456785',
    ];

    $r = $this->gestion->vincular(FORM_REVINCULAR, 'feria-destino');

    expect($r->ok)->toBeFalse()
        ->and($r->codigo)->toBe('conflictos')
        ->and($r->datos['idsEnConflicto'])->toBe([ID_REVINCULAR]);
});
```
Prueba también la rama real de `FirestoreRest`. Agrega al final de `tests/Unit/Ferias/FirestoreRestConfirmarVinculoTest.php`
(archivo de este mismo plan) este caso:
```php
it('copiar: si el destino es la misma inscripción ya confirmada, es ya copiada', function () {
    $origen = ['estado' => ['stringValue' => 'por_confirmar'], 'tokenHash' => ['stringValue' => 'h1'],
        'creadoEn' => ['timestampValue' => '2026-11-08T12:00:00Z'], 'rutId' => ['stringValue' => '123456785']];
    $destino = ['estado' => ['stringValue' => 'pendiente'], 'numero' => ['stringValue' => 'INS-ABCDEF'],
        'creadoEn' => ['timestampValue' => '2026-11-08T12:00:00Z'], 'rutId' => ['stringValue' => '123456785']];
    Http::fakeSequence()
        ->push(docVinculoRest($origen), 200)
        ->push(['error' => ['code' => 404, 'status' => 'NOT_FOUND']], 404)
        ->push(['error' => ['code' => 409, 'status' => 'ALREADY_EXISTS']], 409)
        ->push(docVinculoRest($destino), 200);

    expect((new FirestoreRest)->copiarInscripcion('F', 'feria-destino', 'aaaaaaaaaaaaaaaaaaa1'))
        ->toBe(App\Ferias\Contratos\ResultadoCopia::YaCopiada);
});
```
Verificación:
- Rojo: `verificar.sh api-carrera-confirmar-vincular 3 --rojo 'php vendor/bin/pest tests/Feature/Ferias/RevincularConfirmadaTest.php tests/Unit/Ferias/CopiaDeInscripcionTest.php'`.
- Verde: `verificar.sh api-carrera-confirmar-vincular 3 'php vendor/bin/pest tests/Feature/Ferias/RevincularConfirmadaTest.php tests/Unit/Ferias/CopiaDeInscripcionTest.php tests/Unit/Ferias/FirestoreRestConfirmarVinculoTest.php tests/Unit/Ferias/GestionFormulariosTest.php tests/Feature/Ferias/LimpiarVinculadoTest.php tests/Feature/Ferias/ComandosFormularioTest.php'`.

## Tarea final
- `verificar.sh api-carrera-confirmar-vincular final 'php vendor/bin/pest tests/Feature/Ferias tests/Unit/Ferias'`
- `verificar.sh api-carrera-confirmar-vincular final 'vendor/bin/pint --test app/Ferias app/Http/Controllers/Ferias/ConfirmacionController.php tests/Fakes tests/Feature/Ferias tests/Unit/Ferias'`
- `verificar.sh api-carrera-confirmar-vincular final 'php vendor/bin/phpstan analyse --no-progress --memory-limit=1G app/Ferias app/Http/Controllers/Ferias/ConfirmacionController.php'`
- La prueba de emulador de la Tarea 2 corre de nuevo, en verde y sin saltarse.

## Fuera de alcance
- La limpieza (`borrarOrigenCopiado`/`esLaMismaInscripcion`) de un origen cuya copia avanzó. Hoy sigue «Sin copia» y
  la purga borra el origen al vencer (es P2-12).
- La ventana «congelado y todavía sin copia». El enlace responde la página genérica y vuelve a servir apenas termina la
  copia (Tarea 1, tercer test). No se agrega una página propia.
- La purga, el cupo bajo contención alta y la carrera entre dos vinculaciones (ya resuelta con `updateTime` en
  `congelarParaVincular`).
- El despliegue a la isla y el merge a `main`.

PLAN_LISTO
