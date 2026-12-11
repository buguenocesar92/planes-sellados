# Plan: las lecturas de prospecto del registro fijan `app.prospect_uuid` por transacción (prerrequisito de la 0020)

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-rls` · rama `feature/registro-rls-prospecto`,
creada desde `origin/develop` (7d02937).

Viene de la auditoría R1 de `hefesto-registro`, la fuga entre tenants. La lleva dev-64 con la migración
`0020_aislamiento_portal_por_tenant.sql`: las nueve vistas `v_portal_*` que tienen dueño pasan a filtrar por
`nullif(current_setting('app.tenant_uuid', true), '')::uuid` y `app.prospect_uuid`. Plan de dev-64:
`~/ai-worktrees/hefesto-registro-auditoria-rls/.superpowers/minimax/auditoria-rls/plan.md` (rama `fix/auditoria-rls`,
con la 0020 en `migraciones/`).

**Dos entregables** (aprobado por dev-78, 1-dic):
- **Primer entregable, a `develop` ahora:** Tareas 1–4 en `feature/registro-rls-prospecto` (transacción de RLS,
  conexión del panel, chequeo de libpq ≥ 14 y compuerta de despliegue `bin/compuerta-tls-registro`). **No cambia el
  sslmode** ni el comportamiento de arranque respecto del registro. La compuerta (Tarea 4) frena todo release del
  portal desde `desplegar.yml`/`migrar.yml` mientras el compose fije `prefer`.
- **Segundo entregable:** Tarea 5 (verify-full + `REGISTRY_SSLROOTCERT` + secreto de compose) en una rama/PR aparte,
  `feature/registro-verify-full`, que **NO se fusiona hasta el aviso de dev-78** (el registro todavía no sirve TLS).

**Orden de despliegue** (textual, cambio vinculante de infra/dev-78, 1-dic; detalle en «Pasos de despliegue»):
libpq ≥ 14 → CA+cert (César) → island control down/up with TLS → portal release with verify-full → 0020 → 0021 → 0022 → panel-reader secret → recreate.
- Si la 0020 llega antes que un portal con la Tarea 1, las lecturas de prospecto devuelven cero filas en producción y
  el job `SyncStudioCharges` deja de mover los pedidos del Estudio.
- El release con verify-full arranca en producción **antes** de la 0022 y **antes** de que exista
  `REGISTRY_PANEL_PASSWORD`. Por eso una contraseña del panel vacía **no es un problema de arranque** (se revierte la
  regla de la objeción 17): la página del panel muestra su estado distinto «No se pudo leer el registro» y el log
  avisa nombrando la variable que falta (nunca un valor). Que esté cargada lo comprueba el paso del runbook posterior
  a «panel-reader secret». La contraseña de plantilla (`portal_panel_reader_dev`) en producción **sigue** frenando el
  arranque (`CredencialesDePlantilla`).
- Si la contraseña llega antes que el rol, el error de autenticación (28P01/28000) se propaga a propósito y la página
  del panel lo muestra como error, no como «sin tenants». Una configuración rota tiene que verse (acordado con dev-78,
  1-dic). La ventana en que el panel se traga 42P01 va del release con verify-full a la 0022 (pasando por 0020 y 0021).

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA**. Usar
  `git commit --only -- <rutas>`. Nada de push, PR ni merge.
- No leer `.env`. No tocar nada fuera de este worktree: ni la skill del arquitecto, ni sus scripts, ni
  `~/.local/state/`, ni `hefesto-registro`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`** ni ninguna otra
  variable de carga-segura: si la cola no avanza, espera.
- Los tests corren con `~/.local/state/portal-rls/pest.sh [args de pest]`.
  - Ese script levanta el registro de pruebas con las migraciones reales (`bin/registry-test-up`) y apunta la suite
    al Postgres de pruebas en `127.0.0.1:8233`. Cada corrida rehace la base del registro de pruebas.
  - No uses `make test` ni `tools/dev/test-aislado.sh`.
- Ramas: las Tareas 1–4 se commitean en `feature/registro-rls-prospecto`. La Tarea 5 se commitea **solo** en
  `feature/registro-verify-full`, creada desde el último commit de la Tarea 4 (ver Tarea 5). Ningún commit mezcla
  archivos de los dos entregables.
- No cambies dependencias. En la Tarea 1 no toques `tenantsParaPanel()` salvo su docblock; la Tarea 2 la cambia.
- Los tests marcados `// guarda de regresión` ya pasan antes del cambio: protegen lo que no tiene que romperse. Los
  demás tienen que fallar en el rojo.

## Prohibiciones de entorno (regla de dev-8a, 1-dic, tras un incidente)

- Prohibido usar `docker` (exec, inspect, logs, ps, cp), `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros: `.env`, `printenv` de otros procesos, `docker inspect`, archivos de `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET` ajenas.
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`. Tampoco se borra ni se reescribe ninguna entrada.
- El motor de pruebas está fijado en este plan: es el comando literal de cada `verificar.sh`. No hay alternativas.
- Si algo exige salirse de estas reglas (credenciales, otro contenedor u otro motor), te detienes y escribes `bloqueo.md` con el motivo exacto. No busques un rodeo.
- El wrapper `~/.local/state/portal-rls/pest.sh` es el motor de pruebas fijo del arquitecto y la única excepción autorizada (internamente usa docker para la base de pruebas). El constructor solo lo invoca con los comandos literales de este plan: nunca reproduce sus comandos ni lee sus variables. La única lectura permitida es el `grep` de la precondición de la Tarea 2.

## Diagnóstico

- `app/Registry/PgRegistryReader.php:282-291` (`delTenant`): las lecturas de tenant corren dentro de una transacción
  con `select set_config('app.tenant_uuid', ?, true)`.
  - El tercer argumento `true` deja el valor **local a la transacción**. Al terminar, el parámetro vuelve a quedar
    vacío y la política de la 0020 falla cerrada.
  - Es lo único seguro con Octane: la conexión PDO vive entre peticiones, y un valor de sesión (`false`) quedaría
    pegado, así que la petición siguiente leería con el tenant anterior.
- `PgRegistryReader.php:214-216`: la rama de prospecto de `oneTimeCharges` llama `$lectura()` **sin transacción y
  sin fijar nada**.
- `PgRegistryReader.php:229-237` (`prospectPayments`): lo mismo.
- Con la 0020 aplicada, esas dos lecturas devuelven cero filas. Las usan:
  - el Estudio, con los anticipos y los pagos del prospecto;
  - `app/Jobs/SyncStudioCharges.php:133`, que lee los cobros del prospecto por `registry_prospect_uuid`.
- El uuid del prospecto ya sale del servidor y nunca de la petición:
  - `ProspectContext` se arma con `prospects.registry_prospect_uuid` (lo devolvió n8n);
  - `OwnerContext` lleva exactamente un dueño.
  Eso no cambia.
- `PgRegistryReader.php:249-260` (`tenantsParaPanel`) lista todos los tenants por `v_portal_tenants`. Con la 0020
  devuelve **cero filas a propósito**: es justo el acceso que R1 cierra. La Tarea 2 lo pasa a su propia conexión.
- `app/Registry/RegistroConCortacircuitos.php:74-77`: `tenantsParaPanel` pasa por `llamar()`, que comparte el
  circuito del portal (`VigilanteDelRegistro`, claves de caché `registry:circuito:*`, compartidas entre workers).
  Con una conexión aparte, una falla del panel abriría el circuito y dejaría 30 s **todo el portal** en solo lectura;
  y un éxito del panel lo cerraría aunque el portal siga caído. La Tarea 2 saca al panel del circuito.
- `app/Filament/Pages/TenantsDelRegistro.php:43-61`: captura `Throwable`, deja la tabla vacía y muestra «Sin tenants
  o el registro no respondió». Con la conexión del panel, un error de credencial o de TLS quedaría escondido como si
  no hubiera tenants. La Tarea 2 lo separa: el error se ve como error y el log lleva el SQLSTATE.
- `tests/Feature/Admin/PanelDeApoyoTest.php:80-93` espera filas de `tenantsParaPanel()`. Mientras el registro de
  pruebas no tenga la 0022 (`v_panel_tenants`), ese test se salta con la misma condición que el test nuevo.
- Hay un riesgo latente en la forma actual. Si alguien llama al lector cuando la conexión `registry` ya está dentro
  de una transacción, Laravel abre un savepoint. En PostgreSQL un `set_config(..., true)` hecho dentro de un savepoint
  **sobrevive al RELEASE** y dura hasta el commit de la transacción de afuera.
  - Hoy nadie abre transacciones en `registry`: el portal solo lee.
  - El cambio lo vuelve imposible: falla cerrado con `LogicException` si `transactionLevel() > 0`. Es un error de
    programación: `RegistroConCortacircuitos` solo captura `QueryException|PDOException`, así que **no abre el
    circuito** y se propaga como 500 reportado. Ningún llamador lo captura.
  - Con Octane, una transacción que quedara abierta al terminar una operación se arrastraría a la siguiente
    petición del mismo worker. La Tarea 1 agrega un listener de `OperationTerminated` que la deshace y lo registra.
- TLS: `ArranqueDeProduccion.php:68` exige `verify-full` y **no se toca**. `config/database.php:31-51` no tiene
  `sslrootcert`; `docker-compose.prod.yml:74` pisa el modo con `REGISTRY_SSLMODE: prefer` y su comentario de las
  líneas 68-69 lo justifica. `tests/Feature/PuertosDeProduccionTest.php:150` fija hoy ese `prefer`. Como `environment:`
  gana a `env_file`, hoy develop no arranca en producción (ver «Comportamiento real hoy» en Pasos de despliegue). El
  primer entregable no toca nada de eso; la Tarea 3 solo agrega el chequeo de libpq, la Tarea 4 la compuerta que impide
  desplegar ese estado y la Tarea 5 (rama aparte) el TLS, que abre la compuerta.
- Los tests del registro corren contra el Postgres de pruebas con las migraciones reales de `hefesto-registro`. En CI
  las trae `HEFESTO_REGISTRO_REF` (`main` por omisión, `.github/workflows/ci.yml:85`); en local, `bin/registry-test-up`
  con `HEFESTO_REGISTRO_DIR`. Antes de la 0020 las vistas no filtran. Por eso los tests prueban el **mecanismo**
  (transacción, orden, valor fijado dentro de la lectura y que no se herede) y, además, la Tarea 1 corre una vez
  contra el registro de dev-64 con la 0020, donde el test de la barrera real no puede saltarse.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un método privado que envuelve la lectura, generalizado de
  `delTenant` a «leer con este parámetro fijado por transacción», con dos usos y sin variación que justifique Template
  Method o Strategy. Sacar al panel del cortacircuitos es delegar directo al interno, no un patrón nuevo.

## Tarea 1: lecturas de prospecto por transacción con `app.prospect_uuid`; sin transacción externa

### Test de aceptación (archivo nuevo `tests/Feature/Registry/AislamientoPorTransaccionTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

use App\Listeners\CerrarTransaccionDelRegistro;
use App\Registry\OwnerContext;
use App\Registry\PgRegistryReader;
use App\Registry\ProspectContext;
use App\Registry\RegistryReader;
use App\Registry\TenantContext;
use App\Support\Observabilidad\VigilanteDelRegistro;
use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Database\Events\TransactionBeginning;
use Illuminate\Database\Events\TransactionCommitted;
use Illuminate\Foundation\Application;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Log;
use Laravel\Octane\Contracts\OperationTerminated;

/**
 * Prerrequisito de la 0020 de hefesto-registro: cada lectura con dueño fija su
 * parámetro (`app.tenant_uuid` o `app.prospect_uuid`) SOLO dentro de su propia
 * transacción. Con Octane la conexión vive entre peticiones: un valor de sesión
 * quedaría pegado y la petición siguiente leería con el dueño anterior.
 */
function registroAislado(): RegistryReader
{
    return app(RegistryReader::class);
}

function valorDelParametro(string $nombre): ?string
{
    $fila = DB::connection('registry')->selectOne('select current_setting(?, true) as v', [$nombre]);

    return $fila->v === '' ? null : $fila->v;
}

/** @return list<array{query: string, bindings: array<int, mixed>}> */
function consultasDe(callable $accion): array
{
    $conexion = DB::connection('registry');
    $conexion->flushQueryLog();
    $conexion->enableQueryLog();
    $accion();
    $log = $conexion->getQueryLog();
    $conexion->disableQueryLog();

    return array_map(fn (array $q): array => ['query' => $q['query'], 'bindings' => $q['bindings']], $log);
}

function prospecto(string $uuid): OwnerContext
{
    return OwnerContext::deProspecto(new ProspectContext($uuid, 1));
}

it('la lectura del prospecto va entera dentro de su transacción y ve el uuid fijado', function (string $metodo, string $vista) {
    $eventos = [];
    $valorDuranteLaLectura = 'sin medir';
    $midiendo = false;

    Event::listen(TransactionBeginning::class, function (TransactionBeginning $e) use (&$eventos): void {
        if ($e->connectionName === 'registry') {
            $eventos[] = 'begin';
        }
    });
    Event::listen(TransactionCommitted::class, function (TransactionCommitted $e) use (&$eventos): void {
        if ($e->connectionName === 'registry') {
            $eventos[] = 'commit';
        }
    });
    Event::listen(QueryExecuted::class, function (QueryExecuted $e) use (&$eventos, &$valorDuranteLaLectura, &$midiendo, $vista): void {
        if ($e->connectionName !== 'registry' || $midiendo) {
            return;
        }
        if ($e->sql === 'select set_config(?, ?, true)') {
            $eventos[] = 'set_config';

            return;
        }
        if (str_contains($e->sql, $vista)) {
            $eventos[] = 'lectura';
            // Todavía dentro de la transacción del lector: lo que ve la base al leer.
            $midiendo = true;
            $valorDuranteLaLectura = DB::connection('registry')
                ->selectOne("select current_setting('app.prospect_uuid', true) as v")->v;
            $midiendo = false;
        }
    });

    $metodo === 'pagos'
        ? registroAislado()->prospectPayments(new ProspectContext(UUID_PROSPECTO_A, 1))
        : registroAislado()->oneTimeCharges(prospecto(UUID_PROSPECTO_A));

    expect($eventos)->toBe(['begin', 'set_config', 'lectura', 'commit'])
        ->and($valorDuranteLaLectura)->toBe(UUID_PROSPECTO_A)
        ->and(valorDelParametro('app.prospect_uuid'))->toBeNull();
})->with([
    'pagos del prospecto' => ['pagos', 'v_portal_prospect_payments'],
    'cobros del prospecto' => ['cobros', 'v_portal_one_time_charges'],
]);

it('los pagos del prospecto fijan app.prospect_uuid antes de leer, con set_config local', function () {
    $consultas = consultasDe(fn () => registroAislado()->prospectPayments(new ProspectContext(UUID_PROSPECTO_A, 1)));

    $fijar = collect($consultas)->search(fn (array $q): bool => $q['query'] === 'select set_config(?, ?, true)'
        && $q['bindings'] === ['app.prospect_uuid', UUID_PROSPECTO_A]);
    $leer = collect($consultas)->search(fn (array $q): bool => str_contains($q['query'], 'v_portal_prospect_payments'));

    expect($fijar)->not->toBeFalse()
        ->and($leer)->not->toBeFalse()
        ->and($fijar)->toBeLessThan($leer);
});

it('los cobros del prospecto fijan app.prospect_uuid antes de leer, con set_config local', function () {
    $consultas = consultasDe(fn () => registroAislado()->oneTimeCharges(prospecto(UUID_PROSPECTO_A)));

    $fijar = collect($consultas)->search(fn (array $q): bool => $q['query'] === 'select set_config(?, ?, true)'
        && $q['bindings'] === ['app.prospect_uuid', UUID_PROSPECTO_A]);
    $leer = collect($consultas)->search(fn (array $q): bool => str_contains($q['query'], 'v_portal_one_time_charges'));

    expect($fijar)->not->toBeFalse()
        ->and($leer)->not->toBeFalse()
        ->and($fijar)->toBeLessThan($leer);
});

it('nunca fija un parámetro por sesión y todo set_config es exactamente el local', function () {
    // guarda de regresión
    $consultas = consultasDe(function (): void {
        registroAislado()->tenant(new TenantContext(UUID_DEMOINTERNO, 1));
        registroAislado()->prospectPayments(new ProspectContext(UUID_PROSPECTO_A, 1));
        registroAislado()->oneTimeCharges(prospecto(UUID_PROSPECTO_B));
        registroAislado()->oneTimeCharges(OwnerContext::deTenant(new TenantContext(UUID_DEMOINTERNO, 1)));
    });

    foreach ($consultas as $q) {
        expect(strtolower($q['query']))->not->toMatch('/\bset\s+(session\s+|local\s+)?app\./');

        if (str_contains(strtolower($q['query']), 'set_config')) {
            expect($q['query'])->toBe('select set_config(?, ?, true)');
        }
    }
});

it('la transacción siguiente no hereda el prospecto ni el tenant anterior', function () {
    // guarda de regresión
    registroAislado()->prospectPayments(new ProspectContext(UUID_PROSPECTO_A, 1));
    expect(valorDelParametro('app.prospect_uuid'))->toBeNull()
        ->and(DB::connection('registry')->transactionLevel())->toBe(0);

    registroAislado()->oneTimeCharges(prospecto(UUID_PROSPECTO_A));
    expect(valorDelParametro('app.prospect_uuid'))->toBeNull();

    registroAislado()->tenant(new TenantContext(UUID_DEMOINTERNO, 1));
    expect(valorDelParametro('app.tenant_uuid'))->toBeNull();
});

it('una lectura seguida de otra de otro prospecto trae solo lo del segundo', function () {
    // guarda de regresión
    $deA = registroAislado()->oneTimeCharges(prospecto(UUID_PROSPECTO_A))->pluck('charge_uuid')->all();
    $deB = registroAislado()->oneTimeCharges(prospecto(UUID_PROSPECTO_B))->pluck('charge_uuid')->all();

    expect($deB)->toBe([UUID_COBRO_B_PAGADO])
        ->and(array_intersect($deA, $deB))->toBe([]);
});

it('un prospecto ajeno o inexistente obtiene cero filas', function () {
    // guarda de regresión
    $inexistente = 'b0000000-0000-4000-8000-0000000000ff';

    expect(registroAislado()->oneTimeCharges(prospecto($inexistente)))->toBeEmpty()
        ->and(registroAislado()->prospectPayments(new ProspectContext($inexistente, 1)))->toBeEmpty();

    $pagosDeB = registroAislado()->prospectPayments(new ProspectContext(UUID_PROSPECTO_B, 1));
    expect($pagosDeB->pluck('charge_uuid')->unique()->values()->all())->toBe([UUID_COBRO_B_PAGADO]);
});

it('se niega a leer con dueño dentro de una transacción ajena del registro', function () {
    $lector = app(PgRegistryReader::class);

    DB::connection('registry')->beginTransaction();
    try {
        expect(fn () => $lector->prospectPayments(new ProspectContext(UUID_PROSPECTO_A, 1)))
            ->toThrow(LogicException::class)
            ->and(fn () => $lector->tenant(new TenantContext(UUID_DEMOINTERNO, 1)))
            ->toThrow(LogicException::class);
    } finally {
        DB::connection('registry')->rollBack();
    }
});

it('la negativa por transacción ajena es un error de programación: no abre el circuito del portal', function () {
    $vigilante = app(VigilanteDelRegistro::class);
    $vigilante->exito();

    DB::connection('registry')->beginTransaction();
    try {
        expect(fn () => registroAislado()->prospectPayments(new ProspectContext(UUID_PROSPECTO_A, 1)))
            ->toThrow(LogicException::class);
    } finally {
        DB::connection('registry')->rollBack();
    }

    expect($vigilante->abierto())->toBeFalse();
});

it('al terminar una operación de Octane, una transacción del registro que quedó abierta se deshace y se avisa', function () {
    expect(config('octane.listeners')[OperationTerminated::class] ?? [])->toContain(CerrarTransaccionDelRegistro::class);

    $evento = new class(app()) implements OperationTerminated
    {
        public function __construct(private readonly Application $aplicacion) {}

        public function app(): Application
        {
            return $this->aplicacion;
        }

        public function sandbox(): Application
        {
            return $this->aplicacion;
        }
    };

    Log::spy();
    DB::connection('registry')->beginTransaction();

    (new CerrarTransaccionDelRegistro)->handle($evento);

    expect(DB::connection('registry')->transactionLevel())->toBe(0);
    Log::shouldHaveReceived('error')->withArgs(
        fn (string $mensaje, array $contexto = []): bool => str_contains($mensaje, 'registro')
            && ($contexto['conexion'] ?? null) === 'registry'
            && ($contexto['nivel'] ?? null) === 1
    )->once();

    // Sin transacción abierta no hace nada ni avisa.
    Log::spy();
    (new CerrarTransaccionDelRegistro)->handle($evento);
    Log::shouldNotHaveReceived('error');
});

it('con la 0020 aplicada, la base filtra: sin parámetro no se ve nada y con el lector sí', function () {
    $definicion = DB::connection('registry')
        ->selectOne("select pg_get_viewdef('v_portal_prospect_payments'::regclass) as d")->d;

    if (! str_contains((string) $definicion, 'app.prospect_uuid')) {
        $this->markTestSkipped('El registro de pruebas no tiene la 0020 (las vistas aún no filtran).');
    }

    $directo = DB::connection('registry')->select('select payment_uuid from v_portal_prospect_payments');
    $cobrosDirectos = DB::connection('registry')->select('select charge_uuid from v_portal_one_time_charges');

    expect($directo)->toBe([])
        ->and($cobrosDirectos)->toBe([])
        ->and(registroAislado()->prospectPayments(new ProspectContext(UUID_PROSPECTO_A, 1)))->not->toBeEmpty()
        ->and(registroAislado()->oneTimeCharges(prospecto(UUID_PROSPECTO_A))->pluck('charge_uuid')->sort()->values()->all())
        ->toBe([UUID_COBRO_A_ANTICIPO_PAGADO, UUID_COBRO_A_REEMBOLSADO]);
});
```

Rojo (fallan los dos casos del dataset, los dos de `set_config`, los dos de la negativa y el del listener):
`bash $S/verificar.sh registro-rls-prospecto 1 --rojo '~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/Registry/AislamientoPorTransaccionTest.php'`

### Cambio

1. `app/Registry/PgRegistryReader.php`: reemplazar `delTenant` por un método privado general:
   `private function conDueno(string $parametro, string $uuid, callable $lectura): mixed`.
   - Antes de nada: si `$this->conexion()->transactionLevel() > 0`, lanzar
     `new \LogicException('El registro se lee con dueño solo fuera de otra transacción: set_config local sobreviviría al savepoint.')`.
   - Después: `transaction(...)` con exactamente `'select set_config(?, ?, true)'` y los bindings
     `[$parametro, $uuid]`, y luego `$lectura()`. Igual que hoy.
   - `$parametro` solo puede ser `'app.tenant_uuid'` o `'app.prospect_uuid'`. Llamarlo a través de dos envoltorios
     privados de una línea, `delTenant(string, callable)` y `delProspecto(string, callable)`, para que ningún
     llamador pase un nombre libre.
2. En `oneTimeCharges`, la rama de prospecto pasa a ser `$this->delProspecto((string) $dueno->prospectUuid, $lectura)`.
3. En `prospectPayments`, la lectura va dentro de `$this->delProspecto($contexto->prospectUuid, fn (): array => ...)`.
   El SQL, la lista blanca de columnas y el mapeo no cambian.
4. En `tenantsParaPanel`, en esta tarea solo el docblock: con la 0020 de hefesto-registro, `v_portal_tenants` devuelve
   cero filas a propósito; no se resuelve fijando un GUC; la Tarea 2 la pasa a la conexión del panel.
5. Docblock del método general: transacción local, Octane, por qué falla dentro de otra transacción (el savepoint no
   limpia un `set_config` local en el RELEASE) y que la `LogicException` es un error de programación: no abre el
   circuito (`RegistroConCortacircuitos` solo captura `QueryException|PDOException`) y nadie la captura.
6. Archivo nuevo `app/Listeners/CerrarTransaccionDelRegistro.php` (`final class`, `declare(strict_types=1)`):
   - `public function handle(OperationTerminated $event): void` (`Laravel\Octane\Contracts\OperationTerminated`).
   - Toma `$db = $event->sandbox()->make('db')`. Si `'registry'` **no** está en `array_keys($db->getConnections())`,
     no hace nada (no abre una conexión para mirar).
   - Si `$db->connection('registry')->transactionLevel() > 0`: guarda el nivel, hace `rollBack(0)` y escribe
     `Log::error('Registro: quedó una transacción abierta al terminar la operación; se deshizo.', ['conexion' => 'registry', 'nivel' => $nivel])`.
     Sin SQL, sin bindings, sin credenciales.
   - Docblock: con Octane la conexión vive entre peticiones; una transacción abierta arrastraría un `set_config`
     local a la petición siguiente.
7. `config/octane.php`: agregar `\App\Listeners\CerrarTransaccionDelRegistro::class` a la lista de
   `OperationTerminated::class`, después de `FlushTemporaryContainerInstances::class`.

Verificación (cada una por `verificar.sh registro-rls-prospecto 1 '<comando>'`):
- `~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/Registry/AislamientoPorTransaccionTest.php` → 0.
- `~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/Registry tests/Feature/Studio tests/Feature/App tests/Feature/Observabilidad/ObservabilidadTest.php tests/Unit/OctaneServerConfigTest.php` → 0.
- **Obligatoria, contra el registro de dev-64 con la 0020** (el test de la barrera no puede saltarse: `--fail-on-skipped`
  hace salir distinto de 0 si algo se salta):
  `~/bin/carga-segura portal-rls-pest-0020 -- env HEFESTO_REGISTRO_DIR=/home/cesar/ai-worktrees/hefesto-registro-auditoria-rls ~/.local/state/portal-rls/pest.sh --fail-on-skipped tests/Feature/Registry/AislamientoPorTransaccionTest.php` → 0.
  - Si el worktree de dev-64 no existe o no tiene `migraciones/0020_aislamiento_portal_por_tenant.sql`, no se
    inventa otro: `bloqueo.md` con el motivo.
  - La corrida siguiente con el wrapper sin `HEFESTO_REGISTRO_DIR` rehace el registro de pruebas con `main`.

## Tarea 2: el panel de staff lista tenants por una conexión aparte, `registry_panel`, con `portal_panel_reader`

Decisión de César (1-dic, opción a), vía dev-8a: `tenantsParaPanel` lee con una conexión aparte, con el login de
mínimo privilegio `portal_panel_reader`, y solo de `v_panel_tenants` (la 0022 de dev-64). Esa conexión se usa
**solo** en el panel de staff, nunca en las lecturas del portal. Los demás pasos los hace otra gente:
- dev-64 crea el rol, la vista y los GRANT en hefesto-registro (0022);
- dev-3b se encarga de pg_hba, compose y el hueco en sops;
- César carga el secreto.

Variables, coordinadas con dev-3b:
- `REGISTRY_PANEL_USERNAME`, por omisión `portal_panel_reader`;
- `REGISTRY_PANEL_PASSWORD`, sin valor por omisión. **No es obligatoria para arrancar** (el release con verify-full
  sale antes que la 0022 y que el secreto): sin ella el panel no abre la conexión, muestra «No se pudo leer el
  registro» y avisa en el log con el nombre de la variable. El valor de plantilla sí frena el arranque.
El host, el puerto, la base, el `sslmode`, la CA y el `search_path` son los mismos de `registry`, por un arreglo común
**obligatorio** en `config/database.php`.

### Precondición (la deja hecha el arquitecto antes de construir; el constructor solo la comprueba)

Primer comando del constructor, antes del rojo:
`grep -q 'name="REGISTRY_PANEL_HOST"' ~/.local/state/portal-rls/pest.sh && grep -q 'name="REGISTRY_PANEL_PORT"' ~/.local/state/portal-rls/pest.sh`
- Sale 0: seguir.
- Sale distinto de 0: **detenerse** y escribir `bloqueo.md` («falta la sustitución del panel en el wrapper»). No
  editar el wrapper ni buscar otro motor.

En pruebas el panel entra con el mismo login que el portal (`portal_reader`, ver punto 3 del cambio): el mínimo
privilegio de `portal_panel_reader` **no se ejercita en esta suite** (Fuera de alcance; lo cubren los tests de la 0022
en hefesto-registro).

### Test de aceptación (archivo nuevo `tests/Feature/Registry/ConexionDelPanelTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

use App\Registry\OwnerContext;
use App\Registry\PanelSinCredencial;
use App\Registry\ProspectContext;
use App\Registry\RegistryReader;
use App\Registry\TenantContext;
use App\Support\Observabilidad\VigilanteDelRegistro;
use App\Support\Seguridad\ArranqueDeProduccion;
use App\Support\Seguridad\CredencialesDePlantilla;
use Illuminate\Database\QueryException;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Log;

/**
 * Opción (a) de César: el listado de todos los tenants del panel de staff va por
 * su propia conexión (`registry_panel`, login `portal_panel_reader`). Las
 * lecturas del portal nunca la tocan, el panel nunca usa la del portal y una
 * falla del panel no mueve el cortacircuitos del portal.
 */
function logsDeAmbas(callable $accion): array
{
    foreach (['registry', 'registry_panel'] as $c) {
        DB::connection($c)->flushQueryLog();
        DB::connection($c)->enableQueryLog();
    }
    $accion();
    $logs = [];
    foreach (['registry', 'registry_panel'] as $c) {
        $logs[$c] = array_column(DB::connection($c)->getQueryLog(), 'query');
        DB::connection($c)->disableQueryLog();
    }

    return $logs;
}

it('la conexión del panel comparte destino con la del registro pero tiene su propio login', function () {
    $registro = config('database.connections.registry');
    $panel = config('database.connections.registry_panel');

    expect($panel)->toBeArray()
        ->and($panel['driver'])->toBe('pgsql')
        ->and($panel['host'])->toBe($registro['host'])
        ->and($panel['port'])->toBe($registro['port'])
        ->and($panel['database'])->toBe($registro['database'])
        ->and($panel['search_path'])->toBe('registry')
        ->and($panel['sslmode'])->toBe($registro['sslmode'])
        ->and($panel['options'])->toBe($registro['options']);

    $config = file_get_contents(base_path('config/database.php'));
    expect($config)->toContain("env('REGISTRY_PANEL_USERNAME', 'portal_panel_reader')")
        ->and($config)->toContain("env('REGISTRY_PANEL_PASSWORD', '')")
        // Arreglo común obligatorio: las dos conexiones no pueden divergir en destino ni en TLS.
        ->and(substr_count($config, '...$registroComun'))->toBe(2)
        ->and($config)->not->toContain('REGISTRY_PANEL_HOST')
        ->and($config)->not->toContain('REGISTRY_PANEL_PORT');
});

it('.env.example declara las dos variables del panel vacías de secreto', function () {
    $ejemplo = file_get_contents(base_path('.env.example'));

    expect($ejemplo)->toMatch('/^REGISTRY_PANEL_USERNAME=portal_panel_reader$/m')
        ->and($ejemplo)->toMatch('/^REGISTRY_PANEL_PASSWORD=$/m');
});

it('tenantsParaPanel lee por la conexión del panel y no por la del portal', function () {
    // v_panel_tenants llega con la 0022 de dev-64; antes de eso este test no aplica.
    $existe = DB::connection('registry')->selectOne("select to_regclass('v_panel_tenants') is not null as hay");
    if (! ($existe->hay ?? false)) {
        $this->markTestSkipped('El registro de pruebas no tiene la 0022 (v_panel_tenants).');
    }

    $logs = logsDeAmbas(fn () => app(RegistryReader::class)->tenantsParaPanel());

    expect(collect($logs['registry_panel'])->contains(fn (string $q): bool => str_contains($q, 'v_panel_tenants')))->toBeTrue()
        ->and(collect($logs['registry'])->contains(fn (string $q): bool => str_contains($q, 'v_panel_tenants')))->toBeFalse();
});

it('si la vista del panel todavía no existe (42P01), lista vacío con un aviso y no toca el circuito del portal', function () {
    // Ventana documentada entre desplegar el portal y aplicar la 0022: la vista aún no existe.
    config()->set('database.connections.registry_panel.search_path', 'esquema_que_no_existe');
    DB::purge('registry_panel');
    $vigilante = app(VigilanteDelRegistro::class);
    $vigilante->falla(); // el portal está con el circuito abierto
    Log::spy();

    try {
        expect(app(RegistryReader::class)->tenantsParaPanel())->toBeEmpty();

        Log::shouldHaveReceived('warning')->withArgs(
            fn (string $mensaje, array $contexto = []): bool => str_contains($mensaje, 'panel')
                && ($contexto['sqlstate'] ?? null) === '42P01'
                && ($contexto['conexion'] ?? null) === 'registry_panel'
        )->once();

        // El éxito tragado del panel no cierra el circuito del portal.
        expect($vigilante->abierto())->toBeTrue();
    } finally {
        $vigilante->exito();
        DB::purge('registry_panel');
    }
});

it('solo se traga 42P01: sin permiso (42501) se propaga', function () {
    $codigo = file_get_contents(app_path('Registry/PgRegistryReader.php'));

    expect($codigo)->toContain("'42P01'")
        ->and($codigo)->not->toContain("'42501'");
});

it('cualquier otro error del panel se propaga con su conexión y su SQL, y no abre el circuito del portal', function () {
    config()->set('database.connections.registry_panel.port', 1);
    DB::purge('registry_panel');
    $vigilante = app(VigilanteDelRegistro::class);
    $vigilante->exito();

    $capturada = null;
    try {
        app(RegistryReader::class)->tenantsParaPanel();
    } catch (QueryException $e) {
        $capturada = $e;
    } finally {
        DB::purge('registry_panel');
    }

    expect($capturada)->toBeInstanceOf(QueryException::class)
        ->and($capturada->getConnectionName())->toBe('registry_panel')
        ->and($capturada->getSql())->toContain('v_panel_tenants')
        ->and($vigilante->abierto())->toBeFalse();
});

it('las lecturas del portal nunca usan la conexión del panel', function () {
    // guarda de regresión
    $logs = logsDeAmbas(function (): void {
        $r = app(RegistryReader::class);
        $t = new TenantContext(UUID_DEMOINTERNO, 1);
        $r->catalogPlans();
        $r->tenant($t);
        $r->subscription($t);
        $r->provisioning($t);
        $r->payments($t);
        $r->addons($t);
        $r->brand($t);
        $r->oneTimeCharges(OwnerContext::deTenant($t));
        $r->oneTimeCharges(OwnerContext::deProspecto(new ProspectContext(UUID_PROSPECTO_A, 1)));
        $r->prospectPayments(new ProspectContext(UUID_PROSPECTO_A, 1));
    });

    expect($logs['registry_panel'])->toBe([]);
});

it('en app/ solo el lector del registro abre la conexión del panel', function () {
    $quienes = collect(File::allFiles(app_path()))
        ->filter(fn ($f): bool => preg_match("/connection\(\s*'registry_panel'\s*\)/", $f->getContents()) === 1)
        ->map(fn ($f): string => str_replace(base_path().'/', '', $f->getPathname()))
        ->values()->all();

    expect($quienes)->toBe(['app/Registry/PgRegistryReader.php']);
});

it('en producción, el login del panel no puede ser el del portal', function () {
    config()->set('database.connections.registry.username', 'portal_reader');
    config()->set('database.connections.registry_panel.username', 'portal_reader');

    expect(implode("\n", ArranqueDeProduccion::problemas(true)))
        ->toContain('REGISTRY_PANEL_USERNAME');

    config()->set('database.connections.registry_panel.username', 'portal_panel_reader');

    expect(implode("\n", ArranqueDeProduccion::problemas(true)))
        ->not->toContain('REGISTRY_PANEL_USERNAME');
});

it('en producción, la contraseña vacía del panel no frena el arranque: el release con verify-full sale antes que la 0022', function () {
    config()->set('database.connections.registry_panel.password', '');

    expect(implode("\n", ArranqueDeProduccion::problemas(true)))->not->toContain('REGISTRY_PANEL_PASSWORD');
});

it('sin contraseña del panel, tenantsParaPanel no abre la conexión, nombra solo la variable y no toca el circuito', function () {
    config()->set('database.connections.registry_panel.password', '');
    DB::purge('registry_panel');
    $vigilante = app(VigilanteDelRegistro::class);
    $vigilante->exito();

    $capturada = null;
    try {
        app(RegistryReader::class)->tenantsParaPanel();
    } catch (PanelSinCredencial $e) {
        $capturada = $e;
    }

    expect($capturada)->toBeInstanceOf(PanelSinCredencial::class)
        ->and((string) $capturada?->getMessage())->toContain('REGISTRY_PANEL_PASSWORD')
        ->and(array_key_exists('registry_panel', DB::getConnections()))->toBeFalse()
        ->and($vigilante->abierto())->toBeFalse();
});

it('en producción frena la contraseña de pruebas del lector del panel', function () {
    // Las demás con valores de verdad: el candado se detiene en la primera coincidencia.
    app()['env'] = 'production';
    config()->set('app.key', 'base64:'.base64_encode(random_bytes(32)));
    config()->set('database.default', 'mariadb');
    config()->set('database.connections.mariadb.password', 'una-de-verdad');
    config()->set('backup.backup.password', 'otra-de-verdad');
    config()->set('database.connections.registry.password', 'la-del-portal-de-verdad');
    config()->set('database.connections.registry_panel.password', 'portal_panel_reader_dev');

    CredencialesDePlantilla::comprobar();
})->throws(RuntimeException::class, 'REGISTRY_PANEL_PASSWORD');
```

### Test de aceptación (archivo nuevo `tests/Feature/Admin/TenantsDelRegistroSinRegistroTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

use App\Filament\Pages\TenantsDelRegistro;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
use Livewire\Livewire;
use Spatie\Permission\Models\Role;

/**
 * Si el registro no responde al panel (credencial que falta, rol que todavía no
 * existe, TLS), la página lo dice como error y no como «sin tenants», y el log
 * lleva el SQLSTATE y la conexión (nunca el mensaje de la base ni credenciales).
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('mfa.enabled', false);
    Role::create(['name' => 'super_admin', 'guard_name' => 'web']);
    $this->cesar = User::factory()->create();
    $this->cesar->assignRole('super_admin');
});

it('un registro que no responde se muestra como error, distinto de «sin tenants», y se registra el SQLSTATE', function () {
    config()->set('database.connections.registry_panel.port', 1);
    DB::purge('registry_panel');
    Log::spy();

    try {
        Livewire::actingAs($this->cesar)->test(TenantsDelRegistro::class)
            ->assertSee('No se pudo leer el registro')
            ->assertDontSee('Sin tenants');

        Log::shouldHaveReceived('warning')->withArgs(
            fn (string $mensaje, array $contexto = []): bool => str_contains($mensaje, 'registro')
                && is_string($contexto['sqlstate'] ?? null)
                && preg_match('/^[0-9A-Z]{5}$/', $contexto['sqlstate']) === 1
                && ($contexto['conexion'] ?? null) === 'registry_panel'
        )->atLeast()->once();
    } finally {
        DB::purge('registry_panel');
    }
});

it('sin REGISTRY_PANEL_PASSWORD la página muestra el error y el log nombra la variable, nunca un valor', function () {
    config()->set('database.connections.registry_panel.password', '');
    DB::purge('registry_panel');
    Log::spy();

    try {
        Livewire::actingAs($this->cesar)->test(TenantsDelRegistro::class)
            ->assertSee('No se pudo leer el registro')
            ->assertDontSee('Sin tenants');

        Log::shouldHaveReceived('warning')->withArgs(
            fn (string $mensaje, array $contexto = []): bool => str_contains($mensaje, 'REGISTRY_PANEL_PASSWORD')
                && $contexto === ['variable' => 'REGISTRY_PANEL_PASSWORD', 'conexion' => 'registry_panel']
        )->once();
    } finally {
        DB::purge('registry_panel');
    }
});
```

Rojo:
`bash $S/verificar.sh registro-rls-prospecto 2 --rojo '~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/Registry/ConexionDelPanelTest.php tests/Feature/Admin/TenantsDelRegistroSinRegistroTest.php'`

### Cambio

1. `config/database.php`: extraer un arreglo común **obligatorio** `$registroComun` (antes del `return`) con todo lo de
   `registry` salvo `username` y `password` (driver, host, port, database, charset, prefix, prefix_indexes,
   search_path, sslmode con su `env(...)` literal sin cambios, options). Las dos conexiones se arman así:
   - `'registry' => [...$registroComun, 'username' => env('REGISTRY_USERNAME', 'portal_reader'), 'password' => env('REGISTRY_PASSWORD', '')]`;
   - `'registry_panel' => [...$registroComun, 'username' => env('REGISTRY_PANEL_USERNAME', 'portal_panel_reader'), 'password' => env('REGISTRY_PANEL_PASSWORD', '')]`.
   Nada de `REGISTRY_PANEL_HOST` ni `REGISTRY_PANEL_PORT`. La línea del `sslmode` queda textual (la fija
   `tests/Feature/Arranque/RegistroEndurecidoTest.php:46-52`).
2. `.env.example`: agregar `REGISTRY_PANEL_USERNAME=portal_panel_reader` y `REGISTRY_PANEL_PASSWORD=` junto a las de
   `REGISTRY_*`, con un comentario corto: es solo para el panel de staff; el secreto viene de sops; no se reutiliza
   la contraseña del portal; se carga después de la 0022 (sin ella el panel muestra «No se pudo leer el registro», el
   arranque no se frena).
3. `phpunit.xml`: agregar `REGISTRY_PANEL_USERNAME` y `REGISTRY_PANEL_PASSWORD` con `force="true"`, valores
   `portal_reader` y `portal_reader_dev`, y un comentario: el registro de pruebas todavía no tiene
   `portal_panel_reader`; cuando hefesto-registro lo cree, `bin/registry-test-up` le dará `portal_panel_reader_dev` y
   estos valores pasan a ser esos. No agregar `REGISTRY_PANEL_HOST` ni `REGISTRY_PANEL_PORT`.
4. Archivo nuevo `app/Registry/PanelSinCredencial.php` (`final class PanelSinCredencial extends \RuntimeException`,
   `declare(strict_types=1)`), con mensaje fijo
   `'Falta REGISTRY_PANEL_PASSWORD: el panel no se autentica con el registro (se carga después de la 0022).'`. Sin
   valores ni credenciales en el mensaje.
   `PgRegistryReader::tenantsParaPanel()`: **antes de abrir ninguna conexión**, si
   `(string) config('database.connections.registry_panel.password') === ''`, lanzar `new PanelSinCredencial`. Después,
   usar `DB::connection('registry_panel')` en vez de `$this->conexion()`.
   - SQL: solo cambia la vista, `from v_portal_tenants` → `from v_panel_tenants`, mismas columnas
     (`tenant_uuid, client_id, subdomain, status, plan_code, created_at`), mismo orden y mismo `limit 500`.
   - Captura **solo** `Illuminate\Database\QueryException` con SQLSTATE (`$e->getCode()`) igual a `'42P01'` (la vista
     todavía no existe: ventana documentada entre el release con verify-full y la 0022, pasando por 0020 y 0021). Devuelve colección vacía y escribe
     `Log::warning('Registro: el panel no puede leer v_panel_tenants todavía (falta la 0022).', ['sqlstate' => '42P01', 'conexion' => $e->getConnectionName()])`,
     sin el mensaje de la base ni credenciales. **`42501` (sin permiso) se propaga**: un GRANT que falta es una
     configuración rota y tiene que verse. Cualquier otro error, de conexión, TLS o autenticación, también se propaga.
   - Docblock: solo para el panel de staff, login de mínimo privilegio, con la 0020 `portal_reader` no ve tenants;
     por qué solo 42P01; sin `REGISTRY_PANEL_PASSWORD` lanza `PanelSinCredencial` sin conectar, y sin el rol la
     conexión falla; en los dos casos la página lo muestra como error (punto 6).
   - Motivo (dev-78, 1-dic, plan registro-panel-reader de infra-contabo ec0d746): el rol `portal_panel_reader` se crea
     en la 0022 de dev-64 y solo tiene SELECT sobre `v_panel_tenants`.
5. `RegistroConCortacircuitos::tenantsParaPanel()`: devolver `$this->interno->tenantsParaPanel()` **directo, sin
   `llamar()`**. Docblock: el panel usa otra conexión y otro login; su falla no puede abrir el circuito del portal (30 s
   de solo lectura para todos los clientes) ni su éxito cerrarlo. Si algún test existente fija que el panel pasa por el
   circuito, ajustar solo esa comparación y listarlo en el commit.
6. `app/Filament/Pages/TenantsDelRegistro.php`:
   - En el `catch (Throwable $falla)` de `records()`, primero: si `$falla instanceof PanelSinCredencial`, registrar
     `Log::warning('Panel: falta REGISTRY_PANEL_PASSWORD; no se lee el registro hasta cargarla (va después de la 0022).', ['variable' => 'REGISTRY_PANEL_PASSWORD', 'conexion' => 'registry_panel'])`
     (exactamente esas dos claves, nunca un valor), marcar `$registroNoRespondio = true` y devolver `[]`.
   - Para cualquier otra falla: buscar en la cadena `getPrevious()` (empezando por `$falla`) la
     primera `QueryException`; registrar
     `Log::warning('Panel: no se pudo leer el registro al listar tenants.', ['error' => $falla::class, 'sqlstate' => <getCode() de esa QueryException como string, o null>, 'conexion' => <getConnectionName() o null>])`;
     marcar una propiedad de la página (p. ej. `public bool $registroNoRespondio = true`) y devolver `[]`.
   - `emptyStateHeading` con closure: si falló, `'No se pudo leer el registro'` con
     `emptyStateDescription('El registro no respondió o falta la credencial del panel. El detalle (SQLSTATE) está en el log.')`;
     si no, `'Sin tenants en el registro'`. Si Filament evaluara el encabezado antes que los registros, mover la lectura
     a un método que se llame una vez antes de ambos; el contrato es el test, no la forma.
   - Actualizar el docblock de la clase (ahora lee `v_panel_tenants` por la conexión del panel; error ≠ vacío).
7. `tests/Feature/Admin/PanelDeApoyoTest.php:80`: al principio del test `los tenants del registro se listan en solo
   lectura y sin contacto`, agregar el mismo salto que el test nuevo
   (`to_regclass('v_panel_tenants')` nulo → `markTestSkipped('El registro de pruebas no tiene la 0022 (v_panel_tenants).')`).
   No se quita ni cambia ninguna aserción.
8. `ArranqueDeProduccion::problemas()`, junto a las reglas del registro:
   - si `database.connections.registry_panel.username` es igual a `database.connections.registry.username`:
     `'REGISTRY_PANEL_USERNAME no puede ser el login del portal: el panel lee con su propio rol de mínimo privilegio.'`;
   - **No** agregar una regla por `REGISTRY_PANEL_PASSWORD` vacía (cambio de dev-78, 1-dic: el release con verify-full
     arranca antes de la 0022 y del secreto; la falta la muestra el panel, punto 6, y la comprueba el runbook). La
     contraseña de plantilla la sigue frenando `CredencialesDePlantilla` (punto 9).
   Actualizar el docblock de la clase con la regla del login y por qué la contraseña vacía no frena el arranque.
9. `CredencialesDePlantilla::VALORES`: agregar la entrada `queEs => 'contraseña del rol de solo lectura del panel en el registro'`,
   `config => 'database.connections.registry_panel.password'`, `valorDePlantilla => 'portal_panel_reader_dev'`,
   `variableEnv => 'REGISTRY_PANEL_PASSWORD'`, mismo formato que las demás.
10. `tests/Pest.php`: agregar el helper que fija un registro de producción correcto (lo usan los tests que esperan
    `problemas(true) === []`):
    ```php
    /** Registro de producción correcto: las dos conexiones verificadas, con contraseña y logins distintos. */
    function registroDeProduccionCorrecto(): void
    {
        config()->set('database.connections.registry.sslmode', 'verify-full');
        config()->set('database.connections.registry.password', 'la-de-verdad');
        config()->set('database.connections.registry_panel.sslmode', 'verify-full');
        config()->set('database.connections.registry_panel.username', 'portal_panel_reader');
        config()->set('database.connections.registry_panel.password', 'la-del-panel-de-verdad');
    }
    ```
    y llamarlo, **sin quitar ni cambiar ninguna aserción**, en la base de producción de:
    `tests/Feature/Maquetas/CookiesFueraDelHostDeMaquetasTest.php` (la función que hoy fija `registry.sslmode` y
    `registry.password`, ~líneas 100-108), `tests/Feature/Seguridad/HerenciaDelScaffoldTest.php`
    (`configuracionDeProduccionSana`), `tests/Feature/N8n/RespuestaDeN8nConfiableTest.php` (antes de la línea 246) y
    `tests/Feature/Arranque/RegistroEndurecidoTest.php` (`con el registro verificado y con contraseña…`, antes de
    `problemas(true)`). Si otro test que espera `[]` o filtra `REGISTRY_` se rompe por estas reglas, el mismo arreglo;
    listar todos en el commit.

Verificación (cada una por `verificar.sh registro-rls-prospecto 2 '<comando>'`):
- `~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/Registry/ConexionDelPanelTest.php tests/Feature/Admin/TenantsDelRegistroSinRegistroTest.php` → 0.
- `~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/Registry tests/Feature/CandadoDeCredencialesDePlantillaTest.php tests/Feature/Arranque tests/Feature/Admin tests/Feature/EnvExampleCompletoTest.php tests/Feature/Seguridad tests/Feature/N8n tests/Feature/Maquetas tests/Feature/Observabilidad/ObservabilidadTest.php` → 0.

## Tarea 3: la imagen y el arranque exigen libpq 14 o más, sin tocar el sslmode

Pedido de dev-78: el certificado del registro lleva `SAN IP:172.31.251.1` y libpq < 14 no valida un SAN por IP con
`verify-full`. Esta comprobación **puede salir antes** que el cambio de sslmode, y sale en el primer entregable.
**No cambia el sslmode**: `docker-compose.prod.yml:74` (`REGISTRY_SSLMODE: prefer`), su comentario y
`tests/Feature/PuertosDeProduccionTest.php:150` quedan como están (ese test es la guarda de que no cambió).

### Test de aceptación (archivo nuevo `tests/Feature/LibpqDelRegistroTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

/**
 * El certificado del registro lleva SAN por IP: libpq < 14 no lo valida con
 * verify-full. El build lo exige y el entrypoint lo vuelve a comprobar al
 * arrancar (el CI no construye la imagen; la primera construcción real es la
 * del despliegue en la isla). No se mide con PDO::ATTR_CLIENT_VERSION: eso
 * reporta la libpq de quien corre los tests, no la de la imagen alpine.
 */
it('la imagen exige libpq 14 o más al construirse', function () {
    $dockerfile = (string) file_get_contents(base_path('Dockerfile'));

    expect($dockerfile)->toContain("'libpq>=14'")
        ->and($dockerfile)->toContain('libpq del registro: se exige 14 o más');
});

it('el entrypoint de producción frena el arranque con libpq < 14, antes de esperar la base', function () {
    $entrypoint = (string) file_get_contents(base_path('docker/docker-entrypoint.prod.sh'));

    $libpq = strpos($entrypoint, 'apk list -I libpq');
    $esperaBase = strpos($entrypoint, 'Esperando a la base de datos');

    expect($libpq)->not->toBeFalse()
        ->and($entrypoint)->toContain('-lt 14')
        ->and($entrypoint)->toContain('verify-full no valida el SAN por IP del registro')
        ->and($esperaBase)->not->toBeFalse()
        ->and($libpq)->toBeLessThan($esperaBase);
});
```

Rojo:
`bash $S/verificar.sh registro-rls-prospecto 3 --rojo '~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/LibpqDelRegistroTest.php'`

### Cambio

1. `Dockerfile`, etapa final, después del `install-php-extensions` de la línea ~186:
   ```dockerfile
   # libpq del registro: se exige 14 o más (verify-full con SAN por IP, plan registro-tls).
   RUN apk add --no-cache 'libpq>=14' \
    && v="$(apk list -I libpq 2>/dev/null | sed -n 's/^libpq-\([0-9][0-9]*\)\..*/\1/p')" \
    && [ "${v:-0}" -ge 14 ] || { echo "libpq ${v:-ausente} < 14: verify-full no valida el SAN por IP del registro" >&2; exit 1; }
   ```
   El build de la imagen **no se corre** en esta tarea (pausa de carga). El CI no construye la imagen: la primera
   construcción real es la de `desplegar.yml` en la isla (ver «Pasos de despliegue»).
2. `docker/docker-entrypoint.prod.sh`, después de la comprobación de `/app/vendor` y antes del `mkdir -p storage/...`:
   ```sh
   # libpq del registro: 14 o más (verify-full con SAN por IP). El build ya lo exige;
   # esto frena una imagen vieja o construida por otro camino.
   libpq_mayor="$(apk list -I libpq 2>/dev/null | sed -n 's/^libpq-\([0-9][0-9]*\)\..*/\1/p')"
   if [ "${libpq_mayor:-0}" -lt 14 ]; then
       echo "✘ libpq ${libpq_mayor:-ausente} < 14: verify-full no valida el SAN por IP del registro. Reconstruir la imagen." >&2
       exit 1
   fi
   ```
3. No tocar `docker-compose.prod.yml`, `config/database.php` (salvo lo de la Tarea 2) ni la regla de `verify-full`.
4. Si `ComposerEnElBuildTest` o `MigracionesNoSeAplicanSolasEnProduccionTest` (leen el entrypoint) se rompen, ajustar
   solo esa comparación y listarlo en el commit.

Verificación (cada una por `verificar.sh registro-rls-prospecto 3 '<comando>'`):
- `~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/LibpqDelRegistroTest.php` → 0.
- `~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/PuertosDeProduccionTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/RedisDeProduccionTest.php tests/Unit/OctaneServerConfigTest.php tests/Feature/MigracionesNoSeAplicanSolasEnProduccionTest.php tests/Feature/HigieneDeDespliegueTest.php` → 0.
- `~/bin/carga-segura portal-rls-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0.

## Tarea 4: compuerta de despliegue mientras el registro no sirva TLS (`bin/compuerta-tls-registro`, cierra el primer entregable)

Pedido del coordinador (1-dic): hoy `develop` **no arranca en producción** (`ArranqueDeProduccion.php:68` exige
`verify-full` y `docker-compose.prod.yml:74` fija `REGISTRY_SSLMODE: prefer` en `environment:`, que gana al
`env_file`; ver «Comportamiento real hoy»). Una nota no basta: hace falta una **compuerta verificable** que frene el
despliegue antes de construir la imagen, con un mensaje claro, hasta que la Tarea 5 (verify-full) la abra.
- La compuerta es un script commiteado, sin red, que **solo lee archivos del repo** y se puede probar.
- La llaman `desplegar.yml` (antes de «Construir la imagen») y `migrar.yml` (antes de «Migrar»: ese workflow también
  construye si falta la imagen y levanta la versión, así que sin la compuerta sería un rodeo).
- **No corre en `ci.yml`**: el CI de `develop` sigue verde. En CI solo corre el test, que espera justamente que la
  compuerta frene el estado actual.
- No cambia el sslmode, el compose ni la regla de `verify-full`.

### Test de aceptación (archivo nuevo `tests/Feature/CompuertaTlsDelRegistroTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\File;
use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/**
 * Compuerta de despliegue mientras el registro no sirva TLS: si
 * ArranqueDeProduccion exige verify-full y docker-compose.prod.yml todavía fija
 * otro REGISTRY_SSLMODE (o no monta la CA registro_ca), la imagen no arrancaría
 * en producción. bin/compuerta-tls-registro lo detecta leyendo solo archivos del
 * repo y desplegar.yml/migrar.yml lo corren antes de construir. ci.yml no.
 */
const MENSAJE_COMPUERTA_TLS = 'El registro aún no sirve TLS: ArranqueDeProduccion exige verify-full y docker-compose.prod.yml fija REGISTRY_SSLMODE=prefer; no se despliega hasta el aviso de infraestructura';

const COMPOSE_TLS_LISTO = <<<'YAML'
x-app: &app
  environment:
    REGISTRY_HOST: 172.31.251.1
    # REGISTRY_SSLMODE y REGISTRY_SSLROOTCERT llegan por env_file.
  secrets: [registro_ca]
services:
  app:
    <<: *app
secrets:
  registro_ca:
    file: /srv/islas/portal/secretos/app/registro_ca
YAML;

/** @return array{0: int, 1: string} código de salida y salida combinada */
function correrCompuertaTls(string $raiz): array
{
    $proceso = new Process(['bash', base_path('bin/compuerta-tls-registro'), $raiz]);
    $proceso->setTimeout(30);
    $proceso->run();

    return [(int) $proceso->getExitCode(), $proceso->getOutput().$proceso->getErrorOutput()];
}

/** Repo de mentira: el ArranqueDeProduccion real y el compose que se le pase. */
function repoDePruebaCompuertaTls(string $compose): string
{
    $raiz = sys_get_temp_dir().'/compuerta-tls-'.bin2hex(random_bytes(6));
    File::ensureDirectoryExists($raiz.'/app/Support/Seguridad');
    File::copy(app_path('Support/Seguridad/ArranqueDeProduccion.php'), $raiz.'/app/Support/Seguridad/ArranqueDeProduccion.php');
    File::put($raiz.'/docker-compose.prod.yml', $compose);

    return $raiz;
}

/** @return array{0: list<array<string, mixed>>, 1: list<string>} pasos y nombres del primer job */
function pasosDelWorkflowCompuerta(string $archivo): array
{
    $yaml = Yaml::parseFile(base_path(".github/workflows/{$archivo}"));
    $pasos = array_values($yaml['jobs'][array_key_first($yaml['jobs'])]['steps']);

    return [$pasos, array_map(fn (array $p): string => (string) ($p['name'] ?? ''), $pasos)];
}

it('en el repo real, mientras el compose fije prefer, la compuerta frena con el mensaje claro', function () {
    [$codigo, $salida] = correrCompuertaTls(base_path());

    expect($codigo)->not->toBe(0)
        ->and($salida)->toContain(MENSAJE_COMPUERTA_TLS);
});

it('con un compose sin prefer y con la CA registro_ca, la compuerta deja pasar', function () {
    $raiz = repoDePruebaCompuertaTls(COMPOSE_TLS_LISTO);

    try {
        [$codigo, $salida] = correrCompuertaTls($raiz);
        expect($codigo)->toBe(0, $salida);
    } finally {
        File::deleteDirectory($raiz);
    }
});

it('frena si el compose fija prefer aunque monte la CA', function () {
    $raiz = repoDePruebaCompuertaTls(str_replace(
        "    REGISTRY_HOST: 172.31.251.1\n",
        "    REGISTRY_HOST: 172.31.251.1\n    REGISTRY_SSLMODE: prefer\n",
        COMPOSE_TLS_LISTO,
    ));

    try {
        [$codigo, $salida] = correrCompuertaTls($raiz);
        expect($codigo)->not->toBe(0)->and($salida)->toContain(MENSAJE_COMPUERTA_TLS);
    } finally {
        File::deleteDirectory($raiz);
    }
});

it('frena si el compose no fija sslmode pero no monta la CA registro_ca', function () {
    $raiz = repoDePruebaCompuertaTls(str_replace(
        ["  secrets: [registro_ca]\n", "secrets:\n  registro_ca:\n    file: /srv/islas/portal/secretos/app/registro_ca"],
        ['', ''],
        COMPOSE_TLS_LISTO,
    ));

    try {
        expect((string) file_get_contents($raiz.'/docker-compose.prod.yml'))->not->toContain('registro_ca');
        [$codigo, $salida] = correrCompuertaTls($raiz);
        expect($codigo)->not->toBe(0)->and($salida)->toContain(MENSAJE_COMPUERTA_TLS);
    } finally {
        File::deleteDirectory($raiz);
    }
});

it('sin un archivo que leer falla cerrado, nunca deja pasar', function () {
    $raiz = sys_get_temp_dir().'/compuerta-tls-vacio-'.bin2hex(random_bytes(6));
    File::ensureDirectoryExists($raiz);

    try {
        [$codigo] = correrCompuertaTls($raiz);
        expect($codigo)->not->toBe(0);
    } finally {
        File::deleteDirectory($raiz);
    }
});

it('el script no usa red ni contenedores y solo lee archivos', function () {
    // Solo el código: los comentarios pueden nombrar docker-compose.prod.yml.
    $codigo = implode("\n", array_filter(
        explode("\n", (string) file_get_contents(base_path('bin/compuerta-tls-registro'))),
        fn (string $linea): bool => ! str_starts_with(ltrim($linea), '#'),
    ));

    foreach (['curl', 'wget', 'docker ', 'nc ', 'ssh ', 'psql', '/dev/tcp', '.env'] as $prohibido) {
        expect(str_contains($codigo, $prohibido))->toBeFalse("el script usa «{$prohibido}»");
    }
});

it('desplegar.yml corre la compuerta después de traer el commit y antes de construir la imagen', function () {
    [$pasos, $nombres] = pasosDelWorkflowCompuerta('desplegar.yml');

    $traer = array_search('Traer el commit', $nombres, true);
    $compuerta = array_search('Compuerta de TLS del registro', $nombres, true);
    $construir = array_search('Construir la imagen', $nombres, true);

    expect($traer)->not->toBeFalse()
        ->and($compuerta)->not->toBeFalse()
        ->and($construir)->not->toBeFalse()
        ->and($compuerta)->toBeGreaterThan($traer)
        ->and($compuerta)->toBeLessThan($construir)
        ->and((string) $pasos[$compuerta]['run'])->toContain('bin/compuerta-tls-registro');
});

it('migrar.yml corre la compuerta después de traer el commit y antes de migrar y levantar', function () {
    [$pasos, $nombres] = pasosDelWorkflowCompuerta('migrar.yml');

    $traer = array_search('Traer el commit', $nombres, true);
    $compuerta = array_search('Compuerta de TLS del registro', $nombres, true);
    $migrar = array_search('Migrar', $nombres, true);

    expect($traer)->not->toBeFalse()
        ->and($compuerta)->not->toBeFalse()
        ->and($migrar)->not->toBeFalse()
        ->and($compuerta)->toBeGreaterThan($traer)
        ->and($compuerta)->toBeLessThan($migrar)
        ->and((string) $pasos[$compuerta]['run'])->toContain('bin/compuerta-tls-registro');
});

it('ningún otro workflow corre la compuerta: el CI de develop sigue verde', function () {
    $quienes = collect(File::files(base_path('.github/workflows')))
        ->filter(fn ($f): bool => str_contains($f->getContents(), 'compuerta-tls-registro'))
        ->map(fn ($f): string => $f->getFilename())
        ->sort()->values()->all();

    expect($quienes)->toBe(['desplegar.yml', 'migrar.yml']);
});
```

Rojo:
`bash $S/verificar.sh registro-rls-prospecto 4 --rojo '~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/CompuertaTlsDelRegistroTest.php'`

### Cambio

1. Archivo nuevo `bin/compuerta-tls-registro` (bash, `chmod +x`, commiteado con modo 100755). Contrato:
   - Uso: `bin/compuerta-tls-registro [raíz-del-repo]`; sin argumento, la raíz es el directorio padre del script.
   - `set -euo pipefail`. Sin red ni contenedores; no lee `.env` ni ningún archivo fuera de
     `<raíz>/app/Support/Seguridad/ArranqueDeProduccion.php` y `<raíz>/docker-compose.prod.yml`.
   - Si alguno de los dos no se puede leer: mensaje a stderr y **sale 2** (falla cerrado).
   - El arranque exige verify-full si `ArranqueDeProduccion.php` contiene el literal `'verify-full'`
     (`grep -qF "'verify-full'"`). Si no lo contiene, imprime que no hay nada que comprobar y sale 0.
   - El sslmode del compose: primera línea que case con `^[[:space:]]*(-[[:space:]]*)?REGISTRY_SSLMODE[:=]` (las
     líneas comentadas no casan), valor sin comillas. Problema si existe y no es `verify-full` (detalle:
     `docker-compose.prod.yml fija REGISTRY_SSLMODE=<valor> en environment:, que gana al env_file`).
   - La CA: problema si ninguna línea casa con `^[[:space:]]*registro_ca:` (el secreto de primer nivel; detalle:
     `docker-compose.prod.yml no declara el secreto registro_ca (la CA de la isla para verify-full)`).
   - Con algún problema: imprime a stderr `::error::` seguido **exactamente** de
     `El registro aún no sirve TLS: ArranqueDeProduccion exige verify-full y docker-compose.prod.yml fija REGISTRY_SSLMODE=prefer; no se despliega hasta el aviso de infraestructura`,
     después cada detalle en su línea, y **sale 1**. Sin problemas: `Compuerta de TLS del registro: abierta.` y sale 0.
   - Cabecera de comentario: por qué existe (develop no arranca en producción mientras el compose fije prefer), qué
     lee, que no toca la red y que la abre la Tarea 5 (`feature/registro-verify-full`) con el aviso de dev-78.
2. `.github/workflows/desplegar.yml`: paso nuevo **entre** «Traer el commit» y «Construir la imagen»:
   ```yaml
      # Mientras el registro no sirva TLS, la imagen no arrancaría: ArranqueDeProduccion
      # exige verify-full y el compose fija otro sslmode. Se para antes de construir.
      - name: Compuerta de TLS del registro
        run: |
          set -euo pipefail
          cd "$ISLA_REPO"
          bash bin/compuerta-tls-registro .
   ```
3. `.github/workflows/migrar.yml`: el mismo paso (mismo nombre, mismo comentario y mismo `run:`) **entre** «Traer el
   commit» y «Migrar».
4. `ci.yml` y los demás workflows no se tocan.
5. Si `WorkflowDeDespliegueTest` o `HigieneDeDespliegueTest` se rompen por el paso nuevo, ajustar solo esa comparación
   y listarlo en el commit (no se espera: el paso no usa sudo, secretos ni el .env de la isla).

Verificación (cada una por `verificar.sh registro-rls-prospecto 4 '<comando>'`):
- `~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/CompuertaTlsDelRegistroTest.php` → 0.
- `~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/PuertosDeProduccionTest.php tests/Feature/LibpqDelRegistroTest.php` → 0.
- La compuerta frena el estado real del primer entregable (el script sale distinto de 0, el comando sale 0):
  `! bash bin/compuerta-tls-registro .` → 0.
- `test "$(git ls-files -s bin/compuerta-tls-registro | cut -d' ' -f1)" = 100755` → 0.
- Primer entregable completo, una vez, sobre `feature/registro-rls-prospecto` con las Tareas 1–4:
  `~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests` → 0.
- `~/bin/carga-segura portal-rls-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0.

**Fin del primer entregable.** `feature/registro-rls-prospecto` (Tareas 1–4) es el PR a `develop` que se puede
fusionar ahora (aprobado por dev-78). Con él, ningún release del portal sale a producción hasta la Tarea 5: la
compuerta frena `desplegar.yml` y `migrar.yml` mientras el compose fije `prefer`.

## Tarea 5: verify-full contra la CA de la isla (`REGISTRY_SSLROOTCERT`, secreto de compose, comprobación en el despliegue)

> **Se integra en una rama/PR aparte (`feature/registro-verify-full`) que NO se fusiona hasta el aviso de dev-78.**
> Antes del primer commit de esta tarea: `git switch -c feature/registro-verify-full` desde el último commit de la
> Tarea 4. Todos los commits de esta tarea van solo en esa rama y solo tocan archivos de esta tarea, para poder
> separarla sin arrastrar nada de las Tareas 1–4 (la única excepción es el `it` de la compuerta que se quita en el
> punto 10, a propósito). `feature/registro-rls-prospecto` no recibe ningún commit de acá.

Contexto: dev-78/dev-64/dev-3b y dev-8a, 1-dic.
- Hoy el registro entra en producción por pgproxy (HAProxy `mode tcp` hacia el socket unix de Postgres) **sin TLS**.
  dev-64 le pone TLS (control `registro-tls`); la CA sale de `pki/<servidor>/registro-tls-ca` y llega al portal como
  `secretos_archivos.app.registro_ca`; el certificado lleva `SAN IP:172.31.251.1` (= `REGISTRY_HOST`).
- `ArranqueDeProduccion.php:68` exige `verify-full` y **no se toca ni se debilita**.
- El portal hoy **no lee** ninguna CA: sin `sslrootcert`, `verify-full` usaría `~/.postgresql/root.crt` del proceso,
  que no existe en el contenedor.

### Test de aceptación (archivo nuevo `tests/Feature/Registry/CaDelRegistroTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

use App\Support\Seguridad\ArranqueDeProduccion;

it('las dos conexiones del registro leen la CA de REGISTRY_SSLROOTCERT desde el arreglo común', function () {
    $config = file_get_contents(base_path('config/database.php'));

    expect(substr_count($config, "env('REGISTRY_SSLROOTCERT')"))->toBe(1)
        ->and(config('database.connections.registry'))->toHaveKey('sslrootcert')
        ->and(config('database.connections.registry_panel'))->toHaveKey('sslrootcert')
        ->and(config('database.connections.registry_panel.sslrootcert'))
        ->toBe(config('database.connections.registry.sslrootcert'));
});

it('.env.example declara REGISTRY_SSLROOTCERT vacía', function () {
    expect(file_get_contents(base_path('.env.example')))->toMatch('/^REGISTRY_SSLROOTCERT=$/m');
});

it('en producción, verify-full exige una CA legible y que sea un certificado X.509', function () {
    registroDeProduccionCorrecto();
    config()->set('database.connections.registry.sslrootcert', null);
    config()->set('database.connections.registry_panel.sslrootcert', null);

    expect(implode("\n", ArranqueDeProduccion::problemas(true)))->toContain('REGISTRY_SSLROOTCERT');

    config()->set('database.connections.registry.sslrootcert', '/no/existe/ca.crt');
    config()->set('database.connections.registry_panel.sslrootcert', '/no/existe/ca.crt');
    expect(implode("\n", ArranqueDeProduccion::problemas(true)))->toContain('REGISTRY_SSLROOTCERT');

    $basura = tempnam(sys_get_temp_dir(), 'ca');
    file_put_contents($basura, "-----BEGIN CERTIFICATE-----\nMIIB\n-----END CERTIFICATE-----\n");
    config()->set('database.connections.registry.sslrootcert', $basura);
    config()->set('database.connections.registry_panel.sslrootcert', $basura);
    expect(implode("\n", ArranqueDeProduccion::problemas(true)))->toContain('REGISTRY_SSLROOTCERT');
    unlink($basura);

    $ca = caDePruebasDelRegistro();
    expect(openssl_x509_read((string) file_get_contents($ca)))->not->toBeFalse();
    config()->set('database.connections.registry.sslrootcert', $ca);
    config()->set('database.connections.registry_panel.sslrootcert', $ca);

    expect(implode("\n", ArranqueDeProduccion::problemas(true)))->not->toContain('REGISTRY_SSLROOTCERT');
});

it('en producción la conexión del panel también tiene que ser verify-full y tener CA', function () {
    registroDeProduccionCorrecto();
    config()->set('database.connections.registry_panel.sslmode', 'prefer');

    expect(implode("\n", ArranqueDeProduccion::problemas(true)))->toContain('registry_panel');

    config()->set('database.connections.registry_panel.sslmode', 'verify-full');
    config()->set('database.connections.registry_panel.sslrootcert', null);

    expect(implode("\n", ArranqueDeProduccion::problemas(true)))->toContain('REGISTRY_SSLROOTCERT');

    config()->set('database.connections.registry_panel.sslrootcert', caDePruebasDelRegistro());

    expect(ArranqueDeProduccion::problemas(true))->each->not->toContain('registry_panel')
        ->and(implode("\n", ArranqueDeProduccion::problemas(true)))->not->toContain('REGISTRY_SSLROOTCERT');
});

it('la barrera de verify-full sigue igual', function () {
    // guarda de regresión
    config()->set('database.connections.registry.sslmode', 'require');

    expect(implode("\n", ArranqueDeProduccion::problemas(true)))->toContain('REGISTRY_SSLMODE tiene que ser verify-full');
});
```

### Test de aceptación (archivo nuevo `tests/Feature/DespliegueDelRegistroTlsTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

use Symfony\Component\Yaml\Yaml;

/**
 * Producción con verify-full contra la CA de la isla: el compose no pisa el
 * sslmode que entrega infra, monta la CA como secreto de archivo, el arranque
 * comprueba que www-data la lee y el despliegue falla claro si no está.
 */
function composeProdTls(): array
{
    return Yaml::parseFile(base_path('docker-compose.prod.yml'), Yaml::PARSE_CUSTOM_TAGS);
}

it('app, worker y scheduler no fijan REGISTRY_SSLMODE y reciben la CA del registro', function (string $servicio) {
    $definicion = composeProdTls()['services'][$servicio];

    expect(array_key_exists('REGISTRY_SSLMODE', $definicion['environment'] ?? []))->toBeFalse()
        ->and($definicion['secrets'] ?? [])->toContain('registro_ca');
})->with(['app', 'worker', 'scheduler']);

it('la CA es un secreto de archivo bajo ISLA_SECRETOS, y el compose ya no dice sslmode prefer', function () {
    $compose = composeProdTls();
    $texto = (string) file_get_contents(base_path('docker-compose.prod.yml'));

    expect($compose['secrets']['registro_ca']['file'] ?? null)
        ->toBe('${ISLA_SECRETOS:?ISLA_SECRETOS sin definir (secretos_archivos.app del rol islas)}/app/registro_ca')
        ->and($texto)->not->toContain('sslmode prefer')
        ->and($texto)->not->toMatch('/^\s*REGISTRY_SSLMODE:/m');
});

it('el entrypoint de producción frena el arranque si www-data no puede leer la CA', function () {
    $entrypoint = (string) file_get_contents(base_path('docker/docker-entrypoint.prod.sh'));

    $ca = strpos($entrypoint, 'su-exec "$APP_USER" test -r "$REGISTRY_SSLROOTCERT"');
    $esperaBase = strpos($entrypoint, 'Esperando a la base de datos');

    expect($ca)->not->toBeFalse()
        ->and($esperaBase)->not->toBeFalse()
        ->and($ca)->toBeLessThan($esperaBase);
});

it('el despliegue comprueba la CA del registro antes de construir', function () {
    $texto = (string) file_get_contents(base_path('.github/workflows/desplegar.yml'));
    $pasos = collect(Yaml::parseFile(base_path('.github/workflows/desplegar.yml'))['jobs']['desplegar']['steps'])
        ->pluck('name')->values()->all();

    $comprobar = array_search('Comprobar la CA del registro', $pasos, true);
    $construir = array_search('Construir la imagen', $pasos, true);

    expect($comprobar)->not->toBeFalse()
        ->and($construir)->not->toBeFalse()
        ->and($comprobar)->toBeLessThan($construir)
        ->and($texto)->toContain('ISLA_SECRETOS')
        ->and($texto)->toContain('/app/registro_ca');
});

it('con verify-full la compuerta de TLS del registro deja pasar el repo real', function () {
    $proceso = new Symfony\Component\Process\Process(['bash', base_path('bin/compuerta-tls-registro'), base_path()]);
    $proceso->setTimeout(30);
    $proceso->run();

    expect($proceso->getExitCode())->toBe(0, $proceso->getOutput().$proceso->getErrorOutput());
});
```

Rojo (después de crear la rama `feature/registro-verify-full`):
`bash $S/verificar.sh registro-rls-prospecto 5 --rojo '~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/Registry/CaDelRegistroTest.php tests/Feature/DespliegueDelRegistroTlsTest.php'`

### Cambio

1. `config/database.php`: agregar `'sslrootcert' => env('REGISTRY_SSLROOTCERT')` **una sola vez**, en `$registroComun`.
   `Illuminate\Database\Connectors\PostgresConnector` pasa `sslrootcert` al DSN; confirmarlo en
   `vendor/laravel/framework/src/Illuminate/Database/Connectors/PostgresConnector.php` antes de escribir y, si el
   nombre de la clave es distinto, usar el del vendor (y avisarlo en el commit).
2. `.env.example`: agregar `REGISTRY_SSLROOTCERT=` con el comentario «ruta a la CA pública de la isla del registro;
   la entrega infra-contabo (en la isla: /run/secrets/registro_ca)».
3. `ArranqueDeProduccion::problemas()`, junto a la regla de `verify-full` (que **no cambia**):
   - si `database.connections.registry_panel.sslmode` no es `verify-full`:
     `'REGISTRY_SSLMODE tiene que ser verify-full también en la conexión del panel (registry_panel).'`;
   - para cada conexión `registry` y `registry_panel` con `sslmode` `verify-full`: si su `sslrootcert` está vacío, no
     es archivo, no es legible o `openssl_x509_read(file_get_contents(...))` da `false`, agregar **una vez** (sin
     repetir el mensaje)
     `'REGISTRY_SSLROOTCERT tiene que apuntar a la CA pública del registro (un certificado X.509 legible): con verify-full y sin CA, la conexión no se puede verificar.'`;
   - docblock de la clase actualizado.
4. `tests/Pest.php`: agregar el helper de la CA de pruebas y usarlo en `registroDeProduccionCorrecto()`:
   ```php
   /** CA autofirmada de verdad (EC P-256), generada una vez por proceso: problemas() la valida con openssl_x509_read. */
   function caDePruebasDelRegistro(): string
   {
       static $ruta = null;
       if (is_string($ruta) && is_file($ruta)) {
           return $ruta;
       }
       $clave = openssl_pkey_new(['private_key_type' => OPENSSL_KEYTYPE_EC, 'curve_name' => 'prime256v1']);
       $solicitud = openssl_csr_new(['commonName' => 'CA de pruebas del registro'], $clave, ['digest_alg' => 'sha256']);
       $certificado = openssl_csr_sign($solicitud, null, $clave, 1, ['digest_alg' => 'sha256']);
       openssl_x509_export($certificado, $pem);
       $ruta = sys_get_temp_dir().'/ca-registro-pruebas-'.getmypid().'.pem';
       file_put_contents($ruta, $pem);

       return $ruta;
   }
   ```
   y en `registroDeProduccionCorrecto()` agregar
   `config()->set('database.connections.registry.sslrootcert', caDePruebasDelRegistro());` y lo mismo para
   `registry_panel`. Si PHPStan se queja de tipos del helper, ajustar solo tipos o afirmaciones, sin cambiar qué hace.
5. `docker-compose.prod.yml`:
   - quitar la línea 74 `REGISTRY_SSLMODE: prefer` del `environment:` del ancla `x-app`: como `environment:` gana a
     `env_file`, pisaba el `verify-full` que entrega infra;
   - reescribir el comentario de las líneas 64-71: el registro va por br-islas con TLS `verify-full` contra la CA de
     la isla de control (`REGISTRY_SSLMODE` y `REGISTRY_SSLROOTCERT=/run/secrets/registro_ca` llegan por `env_file`);
     n8n sigue por http solo hacia la IP exacta (N8N_RED_INTERNA). Que no quede el texto «sslmode prefer»;
   - en `secrets:` de primer nivel, agregar
     `registro_ca:` / `file: ${ISLA_SECRETOS:?ISLA_SECRETOS sin definir (secretos_archivos.app del rol islas)}/app/registro_ca`,
     con un comentario: es la CA **pública**, que infra instala con 0444 (`publico: true` en `secretos_archivos`); en
     Docker rootless sin swarm el secreto de archivo es un bind mount que ignora uid/gid/mode, por eso el entrypoint
     comprueba que www-data la lee; ningún PEM viaja en el .env;
   - en el ancla `x-app`, `secrets: [registro_ca]` (lo heredan app, worker y scheduler).
6. `tests/Feature/PuertosDeProduccionTest.php:150`: reemplazar
   `->and($entorno['REGISTRY_SSLMODE'] ?? null)->toBe('prefer')` por
   `->and(array_key_exists('REGISTRY_SSLMODE', $entorno))->toBeFalse('el sslmode lo entrega infra: verify-full')`, y
   después del `expect` encadenado agregar
   `expect(composeDeProduccion()['services'][$servicio]['secrets'] ?? [])->toContain('registro_ca');`.
   Actualizar el comentario del test. Es la única aserción existente que se invierte, a propósito, y solo en esta rama.
7. `docker/docker-entrypoint.prod.sh`, inmediatamente después del bloque de libpq de la Tarea 3:
   ```sh
   # La CA del registro llega como secreto de archivo (bind mount en rootless: ignora
   # uid y modo). Si www-data no la puede leer, el portal no verificaría al registro.
   if [ -n "${REGISTRY_SSLROOTCERT:-}" ] && ! su-exec "$APP_USER" test -r "$REGISTRY_SSLROOTCERT"; then
       echo "✘ www-data no puede leer la CA del registro ($REGISTRY_SSLROOTCERT): infra la instala 0444 en \$ISLA_SECRETOS/app/registro_ca." >&2
       exit 1
   fi
   ```
   Si `REGISTRY_SSLROOTCERT` está vacía no hace nada: lo frena `ArranqueDeProduccion` con su mensaje.
8. `.github/workflows/desplegar.yml`: paso nuevo **entre** «Compuerta de TLS del registro» (Tarea 4) y «Construir la
   imagen» (sigue quedando después de «Traer el commit»):
   ```yaml
      # La CA del registro (verify-full) llega como secreto de archivo desde
      # $ISLA_SECRETOS/app/registro_ca. Sin ella Compose no arranca: mejor fallar acá y claro.
      - name: Comprobar la CA del registro
        run: |
          set -euo pipefail
          isla_secretos="$(sed -n 's/^ISLA_SECRETOS=//p' "$ISLA_ENV_FILE" | tail -n 1 | tr -d '"')"
          [ -n "$isla_secretos" ] || { echo "ISLA_SECRETOS no está en el .env de la isla (lo escribe el rol islas: secretos_archivos.app)."; exit 1; }
          test -r "$isla_secretos/app/registro_ca" || { echo "Falta la CA del registro en \$ISLA_SECRETOS/app/registro_ca (la entrega infra-contabo, control registro-tls)."; exit 1; }
   ```
   Solo lee la clave `ISLA_SECRETOS` (una ruta, no un secreto); no imprime nada del .env ni escribe en él.
9. Si otro test que espera `problemas(true) === []` se rompe por estas reglas y no usa el helper, agregarle la llamada
   a `registroDeProduccionCorrecto()` sin quitar aserciones. Si otro test del compose o del entrypoint se rompe
   (`ComposerEnElBuildTest`, `MigracionesNoSeAplicanSolasEnProduccionTest`, `EspacioDeNombresDockerTest`,
   `GeneradorRenombraIdentidadDockerTest`, `tests/Unit/OctaneServerConfigTest`), ajustar solo esa comparación.
   Listar todos en el commit.
10. La compuerta de la Tarea 4 queda abierta: con los puntos 5 (sin `REGISTRY_SSLMODE` en el compose y con el secreto
    `registro_ca`) `bin/compuerta-tls-registro` sale 0 sobre el repo real. En `tests/Feature/CompuertaTlsDelRegistroTest.php`
    quitar **solo** el `it('en el repo real, mientras el compose fije prefer, la compuerta frena con el mensaje claro', …)`
    (su contrario está ahora en `DespliegueDelRegistroTlsTest`); los demás casos de ese archivo (fixtures, workflows,
    fallo cerrado) quedan sin tocar. Los pasos «Compuerta de TLS del registro» de `desplegar.yml` y `migrar.yml` **no se
    quitan**: siguen frenando si alguien vuelve a fijar otro sslmode o saca la CA. Es la única aserción del primer
    entregable que se quita, a propósito, y solo en esta rama.

Verificación (cada una por `verificar.sh registro-rls-prospecto 5 '<comando>'`, en `feature/registro-verify-full`):
- `~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/Registry/CaDelRegistroTest.php tests/Feature/DespliegueDelRegistroTlsTest.php` → 0.
- `~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/Registry tests/Feature/Arranque tests/Feature/Seguridad tests/Feature/N8n tests/Feature/Maquetas tests/Feature/CandadoDeCredencialesDePlantillaTest.php tests/Feature/EnvExampleCompletoTest.php tests/Feature/Uploads/AntivirusClamavTest.php` → 0.
- `~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/PuertosDeProduccionTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/RedisDeProduccionTest.php tests/Unit/OctaneServerConfigTest.php tests/Feature/EspacioDeNombresDockerTest.php tests/Feature/GeneradorRenombraIdentidadDockerTest.php tests/Feature/MigracionesNoSeAplicanSolasEnProduccionTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/ProxiesDeConfianzaTest.php tests/Feature/LibpqDelRegistroTest.php tests/Feature/CompuertaTlsDelRegistroTest.php` → 0.
- La compuerta queda abierta sobre el repo real: `bash bin/compuerta-tls-registro .` → 0.
- Aislamiento de los commits: `test -z "$(git log --format=%H feature/registro-rls-prospecto..feature/registro-verify-full -- app/Registry app/Listeners app/Filament config/octane.php phpunit.xml tests/Feature/Registry/AislamientoPorTransaccionTest.php tests/Feature/Registry/ConexionDelPanelTest.php)"` → 0
  (ningún commit de la Tarea 5 toca archivos propios de las Tareas 1–3).

## Verificación final

Por `verificar.sh registro-rls-prospecto final '<comando>'`, en `feature/registro-verify-full` (contiene las cinco
tareas; el primer entregable ya quedó verificado completo al cierre de la Tarea 4):
- `~/bin/carga-segura portal-rls-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0, completo y sin
  baseline nuevo.
- `./vendor/bin/pint --test` → 0.
- `~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests/Feature/PuertosDeProduccionTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/RedisDeProduccionTest.php tests/Unit/OctaneServerConfigTest.php tests/Feature/DespliegueDelRegistroTlsTest.php tests/Feature/LibpqDelRegistroTest.php tests/Feature/CompuertaTlsDelRegistroTest.php` → 0.
- `bash bin/compuerta-tls-registro .` → 0.
- `~/bin/carga-segura portal-rls-pest-0020 -- env HEFESTO_REGISTRO_DIR=/home/cesar/ai-worktrees/hefesto-registro-auditoria-rls ~/.local/state/portal-rls/pest.sh --fail-on-skipped tests/Feature/Registry/AislamientoPorTransaccionTest.php` → 0.
- Suite completa, una vez, al final: `~/bin/carga-segura portal-rls-pest -- ~/.local/state/portal-rls/pest.sh tests` → 0.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.

## Pasos de despliegue (no los hace el constructor)

**Hecho confirmado por César (1-dic):** la isla del portal está vacía (ningún contenedor, ni detenido; «repo: no existe»). Contexto: la isla del portal nunca
recibió un despliegue de esta app. No hay imagen del portal en ghcr, no existe `main`, `DESPLIEGUE_ISLA=false` y no hay
ninguna corrida de `Despliegue` en Actions. Por eso el primer despliegue real del portal es justamente el release con
verify-full (paso 4 del orden v2), sin migración desde una versión anterior: es un alta desde cero, y no hay versión previa que cuidar ni que revertir.

**Dominio:** `hefesto-studio.cl` (apex → isla portal, infra-contabo `group_vars/contabo/vars.yml:164`) hoy sirve el
sitio estático de Studio. El primer despliegue del portal lo reemplaza. Antes del release hay que tener la confirmación
de dev-30 (dueño del sitio estático) y de César de que eso es lo que se quiere, o que se defina otro host para el portal.

Orden acordado con infra (dev-78, cambio vinculante del 1-dic, reemplaza al anterior), textual:

> libpq ≥ 14 → CA+cert (César) → island control down/up with TLS → portal release with verify-full → 0020 → 0021 → 0022 → panel-reader secret → recreate

Hasta que el registro sirva TLS no sale release del portal desde develop, y la 0020 no se aplica en producción antes del release con verify-full (compuerta: bin/compuerta-tls-registro en desplegar.yml).

Detalle:
1. **libpq ≥ 14 — primer entregable (Tareas 1–4) a `develop` ahora.** No cambia el sslmode: el compose sigue con
   `REGISTRY_SSLMODE: prefer` y la regla de `verify-full` sigue igual (ver el comportamiento real abajo). La compuerta
   de la Tarea 4 frena `desplegar.yml` y `migrar.yml` antes de construir mientras el compose fije `prefer` o no monte
   `registro_ca`.
2. **CA y certificado (César):** la CA sale de `pki/<servidor>/registro-tls-ca`; certificado con `SAN IP:172.31.251.1`.
3. **Isla control down/up con TLS** (`registro-tls`, dev-64/dev-78). Hechos confirmados por dev-78:
   - `registro-tls` instala `registro_ca` con modo **0444** mediante `publico: true` en `secretos_archivos`; los
     demás secretos siguen en 0400 y la validación rechaza `publico` en nombres con clave/key/password/token. Llega al
     portal como `secretos_archivos.app.registro_ca` (`$ISLA_SECRETOS/app/registro_ca`).
   - pg_hba final: `hostssl hefesto_registry portal_reader,portal_panel_reader 10.210.2.112/28 scram-sha-256`; los dos
     roles quedan rechazados por `local` y por `host` fuera de esa subred.
4. **Release del portal con verify-full:** se fusiona `feature/registro-verify-full` (Tarea 5) **solo con el aviso de
   dev-78**; con ella la compuerta queda abierta. `desplegar.yml` es la **primera construcción real** de la imagen con
   `'libpq>=14'` (el CI no construye la imagen); el paso «Comprobar la CA del registro» falla claro si falta
   `ISLA_SECRETOS` o la CA, y el entrypoint frena si www-data no la puede leer o si libpq < 14. Arranca **sin**
   `REGISTRY_PANEL_PASSWORD` y sin la 0022: el panel de staff muestra «No se pudo leer el registro» y el log avisa
   «falta REGISTRY_PANEL_PASSWORD». Es lo esperado hasta el paso 8.
5. **0020** (dev-64): con el portal de la Tarea 1 ya corriendo, las lecturas de prospecto siguen viendo sus filas.
6. **0021** (dev-64).
7. **0022** (dev-64): crea `portal_panel_reader` y `v_panel_tenants`. Hasta acá el panel se traga 42P01 (vista que
   aún no existe) solo si ya tuviera contraseña; sin ella no llega a conectar.
8. **Secreto del lector del panel** (`REGISTRY_PANEL_PASSWORD` en sops, César). Comprobación de que quedó cargado, sin
   imprimir el valor: tras el paso 9, `$COMPOSE exec -T app sh -c 'test -n "$REGISTRY_PANEL_PASSWORD"' && echo definida`
   tiene que imprimir `definida`, el panel de staff tiene que listar tenants (no «No se pudo leer el registro») y el
   log no debe traer más avisos «falta REGISTRY_PANEL_PASSWORD». La compuerta del repo no puede ver secretos: esta
   comprobación es del runbook.
9. **Recrear app/worker/scheduler** (un cambio solo de secretos o de env no recrea contenedores).

**0020:** no se aplica en producción antes del release con verify-full (paso 4), que es el primer portal con la
Tarea 1 que puede arrancar allí. Si llegara antes, las lecturas de prospecto devuelven cero filas y
`SyncStudioCharges` deja de mover los pedidos del Estudio. Avisar a dev-64.

**Comportamiento real hoy (investigado en el código, sin docker ni acceso a la isla):**
- En `develop`, `app/Providers/AppServiceProvider.php:189-191` llama `ArranqueDeProduccion::comprobar()` en cada
  arranque; con `APP_KEY` definida y `APP_ENV=production`, cualquier problema lanza `RuntimeException`.
- `docker-compose.prod.yml:74` fija `REGISTRY_SSLMODE: prefer` en `environment:`, que en Compose **gana** a lo que
  traiga `env_file`. En el contenedor `config('database.connections.registry.sslmode')` es `prefer`, así que
  `problemas(true)` trae «REGISTRY_SSLMODE tiene que ser verify-full» y **la aplicación de develop no arranca en
  producción**: `php artisan db:show` del entrypoint (línea 56) falla en bucle, el healthcheck nunca pasa y
  `up --wait` del despliegue no termina bien. Gana la regla de `ArranqueDeProduccion` (nadie arranca), no el `prefer`.
- La regla entró en `710575c` (14-nov) y el `prefer` en `208343a` (5-oct); los dos están en `origin/develop`. No hay
  `origin/main` en este clon y `desplegar.yml` solo despliega `main` con `DESPLIEGUE_ISLA == 'true'`: lo que corre hoy
  en la isla (si corre algo) es una imagen anterior; confirmarlo es tarea de infra, no de este plan.
- El primer entregable no arregla esto, pero lo vuelve visible antes de construir: la compuerta de la Tarea 4 frena el
  despliegue con un mensaje claro en vez de dejar un `up --wait` que no termina. La Tarea 2 agrega una regla de
  arranque (login del panel distinto del del portal) y **ninguna** por contraseña vacía del panel: el release con
  verify-full (paso 4) arranca antes de la 0022 y del secreto (pasos 7 y 8).

## Fuera de alcance

- La migración 0020, la 0022 y todo `hefesto-registro`: los lleva dev-64 (rol `portal_panel_reader`, sus GRANT,
  `v_panel_tenants`).
- El mínimo privilegio de `portal_panel_reader` no se ejercita en esta suite: en pruebas el panel entra con
  `portal_reader` (phpunit.xml). Lo cubren los tests de la 0022 en hefesto-registro.
- pg_hba, `registro-tls`, modo del archivo de la CA y sops: infra (ver «Pasos de despliegue»; ya resueltos por dev-78).
- Fusionar `feature/registro-verify-full`: espera el aviso de dev-78.
- Construir la imagen en local o en CI (pausa de carga; la primera construcción es la del despliegue).
- El escritor de n8n y cualquier otra conexión que no sea `registry` o `registry_panel`.
- Activar el test de la barrera real en CI: corre cuando `HEFESTO_REGISTRO_REF` apunte a un registro con la 0020. En
  local se corre en la Tarea 1 y en la final contra el worktree de dev-64.

## Crítica externa del plan

Zona sensible (aislamiento por RLS, credenciales, TLS): criticado por un subagente Opus de solo lectura el 1-dic (17 objeciones, 5 altas), todas incorporadas; lo que toca permisos de archivo y pg_hba quedó como pasos de infraestructura. DeepSeek sin saldo; Gemini aún no integrado como crítico de planes. Sellado con ARQ_CRITICA_PLAN=0 por eso.

PLAN_LISTO
