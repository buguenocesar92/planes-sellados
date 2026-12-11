# Plan: cobros-conciliacion-r3 (calify-fit-api, Hefesto, zona sensible: pagos)

- **Rama y base:** rama `bugfix/claude-cobros-conciliacion-r2`, en el worktree `~/ai-worktrees/calify-cobros-conciliacion-r2`. Base `2fdfa3c`: la cabeza del PR #62, cobros-conciliacion, aprobada y con CI verde.
- **Cadena:** ver «Estado al abrir r3» (sonnet construye, Copilot cuenta 2 revisa).
- **Objetivo:** cerrar los riesgos residuales 1, 2, 3, 4 y 6 que dejó la r1 (ver `calify-fit-api-cobros-conciliacion.md` en los informes), y los dos menores de la revisión completa de Opus sobre #62: el contador «cerradas» y los estados finales `REVERSED`/`NULLIFIED` de Transbank (Tarea 5).
- **Qué queda fuera:** el residual 5 (órdenes sin dueño previas a la activación). Va al runbook como chequeo previo y no entra en este carril.
- **Webpay:** sigue sin activarse.

## Estado al abrir r3 (6-dic) — LEER PRIMERO

- **Por qué existe r3:** la ronda de corrección de r2 se cortó a mitad de una verificación (la detuvo el arquitecto) y dejó un `### VERIFICAR inicio` sin `fin` en `.superpowers/minimax/cobros-conciliacion-r2/verificacion.txt`. Ese archivo es de solo anexar: la evidencia se rehace desde cero en `.superpowers/minimax/cobros-conciliacion-r3/verificacion.txt`. El código y la rama son los mismos.
- **Cadena (6-dic noche):** construye sonnet; revisa Copilot cuenta 2 (otra casa). Zona sensible: pagos.
- **Las Tareas 1 a 5 ya están commiteadas** en r2 (`49014f9`, `f017b8d`, `b930b77`, `d489b63`, `a01fb49`). **No se rehacen ni se registran sus rojos.**
- **Cambios pendientes (los únicos que se hacen):** los que piden `.superpowers/minimax/cobros-conciliacion-r3/revision-2.md` y `.superpowers/minimax/cobros-conciliacion-r3/decisiones-revision-2.md` (incluida su «Adenda del arquitecto (6-dic)»), que mandan sobre este plan donde lo contradigan. En el árbol ya hay, sin commit, esos cambios (`ViewBillingOrder.php` y `BillingOrderResourceTest.php`). No se editan. Si alguna comprobación del paso 2.a sale distinto de 0, `bloqueo.md` y parar.
- **Slug:** todo `verificar.sh` de este carril usa el slug `cobros-conciliacion-r3`, aunque `revision-2.md` o `decisiones-revision-2.md` digan `cobros-conciliacion-r2`. En esto manda el plan.
- **Base de la revisión:** `sellar` registra como base la cabeza actual (`a01fb49`), no `2fdfa3c`: el revisor de r3 ve solo las correcciones de las Tareas 4 y 5. Es a propósito: el código de las Tareas 1 a 5 ya lo revisó Opus en `revision-2.md` («la lógica de cobros es correcta»); r3 solo cierra sus 6 puntos. Los `test … 2fdfa3c …` del CHANGELOG comparan contra `2fdfa3c` y siguen valiendo.
- **Evidencia de r3, en este orden estricto:** primero `r2-1`, `r2-2` y `r2-3` (sin commit); después la Tarea 4 completa con su commit; después la Tarea 5. Antes del commit de la Tarea 5, `git status --porcelain` no puede mostrar `.php` que no haya tocado Pint en ese paso.
- **Pasos (todo `verificar.sh` con el slug `cobros-conciliacion-r3`):**
  1. **Tareas 1 a 3:** registrar `r2-1`, `r2-2` y `r2-3` (su comando de «Verificación» que empieza con `~/bin/carga-segura r2-N --`), con `verificar.sh cobros-conciliacion-r3 <N>`. Sin commit. No se registran `r2-N-pint`, `r2-N-post` ni `r2-N-stan`, ni el `r2-3-post` del ítem 5 de `revision-2.md` (superado: la evidencia se rehace desde cero; el formato y el análisis los cubren `r2-pint --test` y `r2-stan` de la verificación final).
  2. **Tarea 4**, en este orden:
     a. Registrar con `verificar.sh cobros-conciliacion-r3 4` estas cuatro comprobaciones (salen 0 si está bien):
        `test "$(command grep -cE "modalContent|extraAttributes|HtmlString" app/Filament/Resources/BillingOrderResource/Pages/ViewBillingOrder.php)" -eq 0`
        `test "$(command grep -c "/\*\*" app/Filament/Resources/BillingOrderResource/Pages/ViewBillingOrder.php)" -eq 2`
                `test "$(command grep -A1 "assertActionExists(.registrarDevolucion., fn (Action" tests/Feature/BillingOrderResourceTest.php | command grep -c "mountAction(.registrarDevolucion.)")" -eq 1`
        `test "$(command grep -c "assertSee(.ya se devolvió fuera del sistema" tests/Feature/BillingOrderResourceTest.php)" -eq 0`
        (los dos `/**` legítimos son el de la clase y el de `getHeaderActions`; el orden de la aserción de la adenda lo comprueban los dos últimos `test`). Si alguna sale distinto de 0: `bloqueo.md` y parar.
     b. (sin edición: no se agrega ningún comentario; ver «Fuera de alcance»)
     c. Registrar `r2-4` con `verificar.sh cobros-conciliacion-r3 4`.
     d. Si `r2-4` sale distinto de 0: no se toca ni el código ni la prueba; `bloqueo.md` con la salida de la prueba fallida y parar.
     e. Si sale 0: los cinco comandos `test … CHANGELOG.md …` literales de la «Verificación» de la Tarea 4 (una llamada cada uno); `git status --porcelain` (registrado); `r2-4-pint`; `git status --porcelain` (registrado); `r2-4-post`; `r2-4-stan`. Commit, literal: `git -c core.fsmonitor=false commit --only -m "fix(cobros): la acción de devolución sin añadidos y la prueba lee la descripción del modal" -- app/Filament/Resources/BillingOrderResource/Pages/ViewBillingOrder.php tests/Feature/BillingOrderResourceTest.php` más los `.php` que aparecen en el segundo `git status --porcelain` y no estaban en el primero.
  3. **Tarea 5**, en este orden:
     a. Registrar `git status --porcelain` con `verificar.sh cobros-conciliacion-r3 5`; si muestra algún `.php`: `bloqueo.md` y parar.
     b. En `CHANGELOG.md`, como última viñeta de «Sin publicar» (justo después de la viñeta que empieza con `- Devolución pendiente:` y antes de la línea en blanco), agregar el texto exacto: `` - `REVERSED`/`NULLIFIED`: una orden que Transbank informa reversada o anulada se cierra como rechazo definitivo y no queda en la cola de revisión. ``
     c. Con `verificar.sh cobros-conciliacion-r3 5`: la «Verificación» de la Tarea 5 literal del plan (incluido el `test … "REVERSED" …`, que tiene que salir 0); `r2-5-pint`; `git status --porcelain` (registrado); `r2-5-post`; `r2-5-stan`.
     d. Commit, literal: `git -c core.fsmonitor=false commit --only -m "fix(cobros): reversada y anulada son rechazos definitivos y el contador de cerradas no cuenta huérfanas en cola" -- CHANGELOG.md` más los `.php` que muestre el `git status --porcelain` de c.
  4. Nunca rutas de `.superpowers/` en un commit. Al terminar, `git status --porcelain` solo puede mostrar rutas de `.superpowers/`.
- **Nunca** detener un comando en curso de `verificar.sh`; si algo se cuelga, `bloqueo.md` y parar.

## Datos de cliente: no

## Docker permitido

Solo `./tools/dev/test-aislado.sh` y `docker run --rm … calify-fit-api-test-git:local` (PHPStan y Pint), siempre envueltos en `~/bin/carga-segura` y de a uno.

Prohibido:
- `docker compose up/down/restart`, `docker stop/rm` y tocar contenedores ajenos (en el equipo hay contenedores municipales);
- subir `CARGA_MAX_TRABAJOS` y anidar `carga-segura`.

## Cómo se registra la evidencia

Cada comando de «Rojo», «Verificación» y «Verificación final» se ejecuta tal cual, en serie y nunca dos a la vez, con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`:

- **Rojos:** `bash $S/verificar.sh cobros-conciliacion-r3 <N> --rojo '<comando>'`.
- **Verificaciones de cada tarea:** `bash $S/verificar.sh cobros-conciliacion-r3 <N> '<comando>'`.
- **Verificación final:** la registra el arquitecto.

Reglas para todos los comandos:
- Cada línea de un bloque es una llamada aparte con el mismo `<N>`.
- Ningún comando lleva comillas simples por dentro.
- `verificacion.txt` es de solo anexar.

Fuera de las pruebas nombradas en cada tarea, no se cambia ninguna aserción. Si otra prueba falla, el constructor se detiene y lo escribe en `bloqueo.md`.

**Formato y análisis antes de cada commit (todas las tareas, salvo las Tareas 1 a 3 en r3: ver «Estado al abrir r3»):** después de la verificación de la tarea y antes del commit, registrar con `verificar.sh <N>` estos dos comandos literales (el `<N>` del nombre es el número de la tarea):

```
~/bin/carga-segura r2-N-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint
~/bin/carga-segura r2-N-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
```

con `N` reemplazado por el número de la tarea (por ejemplo `r2-3-pint`). Entre `r2-N-pint` y `r2-N-stan` se repite con `verificar.sh <N>` **solo** el comando de «Verificación» que empieza con `~/bin/carga-segura r2-N --`, con la etiqueta cambiada a `r2-N-post`, para que el commit lleve código verificado después del formato. Los `test "$(git diff …)"` del CHANGELOG se registran una sola vez, antes de `r2-N-pint`. Pint sin `--test` formatea; en la base `pint --test` pasa limpio, así que solo toca lo cambiado en la tarea, que entra al commit. PHPStan debe salir 0.

Prefijo común de las pruebas, que en este plan se abrevia `TA`:

`env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion_r2`

En los comandos de abajo va **escrito completo**, nunca abreviado.

## Diagnóstico

1. **Residual 1. Huérfanas que salen de la ventana sin traza.**
   - `ReconcileBillingOrders.php:95-96` solo mira órdenes con `created_at` de menos de 7 días (`STATUS_WINDOW_DAYS`, `:36`).
   - Una huérfana que la pasarela sigue informando pendiente, o con un rechazo dudoso, sale de la ventana con `account_deleted` (o con una marca `v:` vencida) y nadie la vuelve a mirar. Si había un cobro real, no queda traza para la devolución manual.
2. **Residual 2. Órdenes con dueño que tapan a las huérfanas.**
   - La consulta única de `:46-97` ordena primero las órdenes con dueño (`:97`) y corta en 50 (`BATCH`, `:34`).
   - Las órdenes de una pasarela deshabilitada se saltan con `continue` (`:105-107`) pero ocupan cupo para siempre.
   - Con 50 o más órdenes con dueño en la cola (una caída larga de Transbank, por ejemplo), ninguna huérfana recibe turno.
   - `PaymentGateways` (`app/Support/Calify/Billing/PaymentGateways.php:17`) solo tiene `get()`.
3. **Residual 3. Una orden con dueño `failed/reference_mismatch` no se distingue en el panel.**
   - `Billing.php` la deja así cuando Transbank autoriza un cobro con otra referencia.
   - El panel (`BillingOrderResource.php:229-240`) la muestra como `failed`, igual que un rechazo común.
4. **Residual 4. Falta registrar la devolución hecha.**
   - El filtro «Devolución pendiente» (`:153-157`) muestra para siempre las órdenes ya devueltas.
   - `OrderStatus` permite `paid → refunded` (`OrderStatus.php:28`). `failed` es final, así que para `failed/amount_mismatch` lo único que puede cambiar es el motivo.
   - La policy (`app/Policies/BillingOrderPolicy.php`) declara el recurso de solo lectura.
5. **Residual 6. Borrados que no disparan el cierre de órdenes.**
   - `User::deleteQuietly()` borra sin eventos, así que no cierra las órdenes.
   - Un borrado por query builder tampoco lo hace. Hoy ningún archivo de `app/` borra usuarios así (`command grep -rn` sin resultados); falta un candado que lo mantenga.

6. **Menor A de la revisión de #62. El contador «cerradas» miente.**
   - `ReconcileBillingOrders.php:121-123` cuenta como cerrada toda orden cuyo estado final no `awaitsGateway()`. Una huérfana que queda `failed/account_deleted` tras un pendiente o un rechazo dudoso sigue en la cola, pero suma en «cerradas».
7. **Menor B de la revisión de #62. Desenlaces finales de Transbank clasificados como dudosos.**
   - `app/Support/Calify/Billing/Webpay/WebpayPlusGateway.php:188` devuelve `rejected('unexpected_status')` para todo estado desconocido, incluidos `REVERSED` (reversada) y `NULLIFIED` (anulada). Ambos son finales: el dinero no quedó cobrado.
   - `unexpected_status` está en `OWNERLESS_RECHECK_REASONS` (`Billing.php:46`), así que una huérfana con esos estados se consulta cada 10 minutos durante 7 días y después cae en `account_deleted_unresolved` (Tarea 3), a revisión manual sin motivo.
   - `PARTIALLY_NULLIFIED` (anulación parcial: parte del dinero sigue cobrada) y `CAPTURED` **no** son rechazos: siguen como `unexpected_status`.

## Patrones de diseño (Refactoring Guru)

No aplica ningún patrón nuevo. Son ajustes de consultas, una transición de estado con su permiso y un candado de arquitectura. Los métodos nuevos de `Billing` siguen el estilo de la clase: bloquean la orden, vuelven a comprobar la condición y hacen la transición.

## Tarea 1: `deleteQuietly()` también cierra las órdenes, y un candado contra borrados masivos de usuarios

**Cambio en `app/Models/User.php`:**

- Se sobrescribe `deleteQuietly()` con esta firma y cuerpo, literales:
  ```php
  public function deleteQuietly(): bool
  {
      if (! $this->exists) {
          return false;
      }

      return DB::transaction(function (): bool {
          Billing::closeOpenOrdersOfDeletedAccount($this);

          return (bool) parent::deleteQuietly();
      });
  }
  ```
  No llama directamente a `$this->delete()` con eventos: `parent::deleteQuietly()` lo invoca dentro de `withoutEvents` (`vendor/laravel/framework/src/Illuminate/Database/Eloquent/Model.php:1849-1852`) y pasa por el `delete()` transaccional de `User` (`User.php:48-51`). El docblock de `User::deleteQuietly` dice eso y por qué cierra las órdenes.

**Prueba nueva, literal:** `tests/Feature/Calify/Billing/BorradoSinEventosTest.php`. Antes de escribirla, comprobar que `command grep -rn "BorradoSinEventos\|function archivosDeAppQueBorranUsuarios\|function patronesDeBorradoDeUsuarios" tests/` no encuentra nada. Si encuentra algo, escribirlo en `bloqueo.md` y detenerse. No renombrar ni reutilizar la función existente.

```php
<?php

use App\Models\BillingOrder;
use App\Models\User;
use App\Support\Calify\Billing\OrderStatus;
use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Database\Events\TransactionCommitted;
use Illuminate\Support\Facades\Event;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Symfony\Component\Finder\Finder;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->plan = planDeCobro();
});

it('deleteQuietly también cierra las órdenes abiertas de la cuenta', function () {
    $cuenta = User::factory()->create();
    $pendiente = ordenDeCobroDirecta($cuenta, $this->plan, ['gateway_ref' => 'token-silencioso']);

    $vencida = ordenDeCobroDirecta($cuenta, $this->plan, ['gateway_ref' => 'token-vencido', 'status' => 'expired']);
    $eventos = 0;
    User::deleting(function () use (&$eventos): void {
        $eventos++;
    });
    User::deleted(function () use (&$eventos): void {
        $eventos++;
    });

    expect($cuenta->deleteQuietly())->toBeTrue();

    $pendiente = BillingOrder::query()->findOrFail($pendiente->id);
    expect($eventos)->toBe(0)
        ->and(BillingOrder::query()->findOrFail($vencida->id)->failure_reason)->toBe('account_deleted')
        ->and(User::query()->whereKey($cuenta->getKey())->exists())->toBeFalse()
        ->and($pendiente->status)->toBe(OrderStatus::Failed)
        ->and($pendiente->failure_reason)->toBe('account_deleted');
});

/** @return list<string> */
function patronesDeBorradoDeUsuarios(): array
{
    return [
        '/(?<![\w\\\\])(?:\\\\?App\\\\Models\\\\)?User::(query|where\w*|whereKey)\((?:(?!->(?:first|firstOrFail|sole|find|findOrFail|get|each|cursor|lazy|lazyById|chunk|chunkById)\b)[^;])*->(delete|forceDelete)\(/s',
        '/DB::table\(\s*[\'"]users[\'"]\s*\)[^;]*->delete\(/s',
        '/(?:\\\\?App\\\\Models\\\\)?(?:User|Model)::withoutEvents\(/',
        '/DB::(delete|statement|unprepared|affectingStatement)\([^;]*\busers\b/is',
        '/(?:User::(?:[^;]*->)?|DB::table\(\s*[\'"]users[\'"]\s*\)[^;]*->)truncate\(/s',
    ];
}

/** @return list<string> */
function archivosDeAppQueBorranUsuarios(): array
{
    $hallados = [];

    foreach (Finder::create()->files()->in([app_path(), base_path('routes')])->name('*.php') as $archivo) {
        $contenido = $archivo->getContents();

        foreach (patronesDeBorradoDeUsuarios() as $patron) {
            if (preg_match($patron, $contenido) === 1) {
                $hallados[] = $archivo->getRealPath();
            }
        }
    }

    return $hallados;
}

it('deleteQuietly cierra las órdenes y borra la cuenta dentro de la misma transacción', function () {
    $cuenta = User::factory()->create();
    ordenDeCobroDirecta($cuenta, $this->plan, ['gateway_ref' => 'token-transaccion']);
    $base = DB::transactionLevel();
    $niveles = [];
    $traza = [];
    DB::listen(function (QueryExecuted $consulta) use (&$niveles, &$traza): void {
        $sql = strtolower($consulta->sql);
        if (preg_match('/^update [`"]?billing_orders[`"]? /', $sql) === 1) {
            $niveles['update'] = DB::transactionLevel();
            $traza[] = 'update';
        }
        if (preg_match('/^delete from [`"]?users[`"]? /', $sql) === 1) {
            $niveles['delete'] = DB::transactionLevel();
            $traza[] = 'delete';
        }
    });
    Event::listen(TransactionCommitted::class, function () use ($base, &$traza): void {
        if (DB::transactionLevel() === $base) {
            $traza[] = 'commit_base';
        }
    });

    $cuenta->deleteQuietly();

    // Un solo commit que vuelve al nivel base, después del UPDATE y del DELETE: si cada
    // llamada tuviera su propia transacción externa, habría un commit_base entre medio.
    expect($traza)->toBe(['update', 'delete', 'commit_base']);

    // Con el envoltorio de deleteQuietly ambos quedan a base+2 (su transacción más la
    // propia de closeOpenOrdersOfDeletedAccount o de User::delete); sin él, a base+1.
    expect($niveles['update'] ?? 0)->toBe($base + 2)
        ->and($niveles['delete'] ?? 0)->toBe($base + 2);
});

it('deleteQuietly sobre una cuenta no guardada devuelve false sin tocar nada', function () {
    expect((new User)->deleteQuietly())->toBeFalse();
});

it('ningún archivo de app ni de routes borra usuarios sin eventos, que no disparan el cierre de órdenes', function () {
    expect(archivosDeAppQueBorranUsuarios())->toBe([]);
});

it('los patrones del candado detectan cada borrado sin eventos y no confunden un borrado por modelo', function () {
    $malos = [
        'User::query()->whereKey(1)->delete();',
        'User::where(\'a\', 1)->forceDelete();',
        'DB::table(\'users\')->where(\'id\', 1)->delete();',
        'User::withoutEvents(fn () => $u->delete());',
        'DB::delete(\'delete from users where id = ?\', [1]);',
        'DB::statement(\'TRUNCATE users\');',
        'User::query()->truncate();',
        'User::truncate();',
        'Model::withoutEvents(fn () => $u->delete());',
        'DB::unprepared(\'DELETE FROM users\');',
        'DB::affectingStatement(\'delete from users where id = ?\', [1]);',
        'DB::table(\'users\')->truncate();',
        '\\App\\Models\\User::query()->whereKey(1)->delete();',
        '\\App\\Models\\User::withoutEvents(fn () => $u->delete());',
    ];
    $bueno = 'User::query()->whereKey($id)->lockForUpdate()->first(); $x->delete();';

    foreach ($malos as $fragmento) {
        $casa = collect(patronesDeBorradoDeUsuarios())
            ->contains(fn (string $patron): bool => preg_match($patron, $fragmento) === 1);
        expect($casa)->toBeTrue("El candado no detecta: {$fragmento}");
    }

    foreach ([
        $bueno,
        'User::query()->whereKey($id)->first()?->delete();',
        'User::query()->where(\'a\', 1)->each(fn (User $u) => $u->delete());',
        'User::where(\'a\', 1)->get()->each->delete();',
    ] as $fragmento) {
        $casaBueno = collect(patronesDeBorradoDeUsuarios())
            ->contains(fn (string $patron): bool => preg_match($patron, $fragmento) === 1);
        expect($casaBueno)->toBeFalse("El candado acusa un borrado por modelo: {$fragmento}");
    }
});
```

**Regla para los docblocks de esta tarea:** describen las formas de borrado en palabras, sin escribir esas llamadas (el candado lee el texto completo, comentarios incluidos). Ninguna de las formas que detectan los patrones de `patronesDeBorradoDeUsuarios()` aparece literal en un comentario de `app/` ni de `routes/` (en particular `User::withoutEvents(`, `Model::withoutEvents(`, `DB::table('users')`, `DB::statement(`/`DB::unprepared(` con `users`, `->truncate(`).

**Paso previo:** en la salida de `r2-1-rojo` (antes de tocar `User.php`) comprobar que ni «ningún archivo de app ni de routes…» ni «los patrones del candado detectan…» aparecen entre las pruebas fallidas. Si alguna aparece, escribirlo en `bloqueo.md` y detenerse, sin ajustar los patrones. No se corre ningún comando adicional.

**Docblock que se corrige en la Tarea 1:** `Billing.php:77-78` dice que `deleteQuietly()` y los borrados por query builder quedan fuera del cierre. Se reescribe: `deleteQuietly()` ahora cierra las órdenes; el candado `BorradoSinEventosTest` detecta las formas habituales de borrar usuarios sin eventos (query builder encadenado, `withoutEvents`, SQL directo con `users`, `truncate`), pero no es exhaustivo: un builder guardado en una variable, una relación (`$role->users()->delete()`) o un alias de importación (`use App\Models\User as Cuenta`) se le escapan, así que borrar usuarios sigue debiendo pasar por `$user->delete()`. `deleteQuietly()` cierra las órdenes, pero no limpia roles ni deja actividad: no equivale a `delete()`.

**Rojo** (antes del cambio en `User`): fallan «deleteQuietly también cierra…» y «deleteQuietly sobre una cuenta no guardada devuelve false…» (el `deleteQuietly` del framework devuelve `null`), y la del nivel de transacción. El candado y su control positivo pasan antes y después.

```
~/bin/carga-segura r2-1-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion_r2 tests/Feature/Calify/Billing/BorradoSinEventosTest.php
```

**Verificación:**

```
~/bin/carga-segura r2-1 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion_r2 tests/Feature/Calify/Billing/BorradoSinEventosTest.php tests/Feature/Calify/Billing/BorradoDeCuentaDesdeElPanelTest.php tests/Feature/Calify/AccountDeletionConcurrencyTest.php
```

**Commit:** `fix(cobros): deleteQuietly también cierra las órdenes y un candado impide borrar usuarios por query builder`.

## Tarea 2: las huérfanas tienen su propio cupo y solo se consultan pasarelas habilitadas

**Cambios:**

- `PaymentGateways` agrega `/** @return list<string> */ public function names(): array { return array_keys($this->gateways); }`. Si PHPStan pide `array_values(array_keys(...))` para que sea `list`, se usa eso.
- `ReconcileBillingOrders::handle` deja de usar una sola consulta y pasa a usar dos. Las dos comparten:
  - `whereNotNull('gateway_ref')`;
  - `whereIn('gateway', $gateways->names())`;
  - la misma ventana de `created_at` de hoy (`:95-96`);
  - el mismo orden `->orderBy('updated_at')->orderBy('id')`;
  - `->limit(self::BATCH)`.

  Lo que cambia entre ellas:
  - **Órdenes con dueño:** el mismo filtro de hoy para la rama `$propia` (`:55-71`).
  - **Órdenes huérfanas:** el filtro de hoy para la rama `$huerfana` (`:72-93`), con un cambio: la rama `$abierta` (`pending`/`expired`, `:75-77`) acepta `failure_reason = 'account_deleted'` **o** una marca vencida (`failure_reason like 'v:%'` y `SUBSTRING(failure_reason, 5) < ?` con `$markerCutoff`), igual que ya hace la rama `failed`. Motivo: `prepareVerification` pone `v:d:<ulid>` sin cambiar el estado (`Billing.php:432-434`); si el worker muere durante la consulta de una huérfana `pending`, hoy la orden queda fuera de la cola para siempre.
  - El filtro de huérfanas se escribe una sola vez en un método privado `filtroHuerfana(Builder $query, string $markerCutoff): void` con `/** @param  Builder<BillingOrder>  $query */`, que reutilizan la consulta dentro de ventana (Tarea 2) y la de fuera de ventana (Tarea 3).
- Orden literal: `$propias = (clone $base)->…->get();` y `$huerfanas = (clone $base)->…->get();` se ejecutan ambas, en ese orden, **antes** del primer `foreach` (o `consultaBase()` se llama una vez por consulta); después se recorre `$propias` y luego `$huerfanas`, con el mismo cuerpo de bucle de hoy. Así una orden que queda sin dueño a mitad de la corrida no se consulta dos veces. Se mantiene el `continue` de `:105-107` como defensa.
- El mensaje final pasa a contar `$propias->count() + $huerfanas->count()`. El formato es el mismo: `Órdenes revisadas: {N}; cerradas: {C}; sin respuesta de la pasarela: {U}.`.
- El filtro común se escribe una sola vez, en un método privado `consultaBase(PaymentGateways $gateways): Builder` con `/** @return Builder<BillingOrder> */` (PHPStan nivel 8 exige el genérico), para no duplicarlo.
- Se actualiza el docblock de la clase: dos cupos de 50, solo pasarelas habilitadas, y que con la pasarela caída una corrida puede pasar de 10 minutos (las siguientes se saltan por `withoutOverlapping`).

**Pruebas nuevas, literales,** al final de `tests/Feature/Calify/Billing/BillingReconcileCommandTest.php`:

```php
it('las órdenes con dueño en cola no dejan sin turno a una huérfana', function () {
    $this->fake = pasarelaDePrueba();
    $this->fake->willReturnOnCommit(GatewayVerdict::pending());
    $this->fake->willReturnOnStatus(GatewayVerdict::approved(4990, 'CLP'));

    foreach (range(1, ReconcileBillingOrders::BATCH) as $i) {
        ordenDeCobroDirecta($this->ana, $this->plan, [
            'gateway' => 'fake',
            'gateway_ref' => 'token-propio-'.$i,
            'created_at' => now()->subMinutes(30),
        ]);
    }

    $huerfana = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-huerfano',
        'created_at' => now()->subMinutes(20),
    ]);
    BillingOrder::query()->whereKey($huerfana->id)->update([
        'user_id' => null,
        'status' => OrderStatus::Failed->value,
        'failure_reason' => 'account_deleted',
    ]);

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);

    $huerfana = BillingOrder::query()->findOrFail($huerfana->id);
    expect($huerfana->status)->toBe(OrderStatus::Paid)
        ->and($huerfana->failure_reason)->toBe('refund_pending');
});

it('una huérfana pending o expired dentro de la ventana con una marca vencida vuelve a consultarse', function (string $estado) {
    $this->fake = pasarelaDePrueba();
    $this->fake->willReturnOnStatus(GatewayVerdict::pending());

    $orden = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-marca-vencida',
        'created_at' => now()->subMinutes(30),
    ]);
    BillingOrder::query()->whereKey($orden->id)->update([
        'user_id' => null,
        'status' => $estado,
        'failure_reason' => 'v:d:'.Str::ulid(now()->subHour()),
    ]);

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);

    // Solo una consulta (status), nunca un commit: una huérfana no se cobra.
    expect($this->fake->calls)->toBe([['type' => 'status', 'order' => $orden->public_id]]);
})->with([OrderStatus::Pending->value, OrderStatus::Expired->value]);

it('las huérfanas de una pasarela deshabilitada no ocupan el cupo de huérfanas', function () {
    $this->fake = pasarelaDePrueba();
    $this->fake->willReturnOnStatus(GatewayVerdict::approved(4990, 'CLP'));

    foreach (range(1, ReconcileBillingOrders::BATCH) as $i) {
        $orden = ordenDeCobroDirecta($this->ana, $this->plan, [
            'gateway' => 'deshabilitada',
            'gateway_ref' => 'token-huerfano-deshabilitado-'.$i,
            'created_at' => now()->subMinutes(40),
        ]);
        BillingOrder::query()->whereKey($orden->id)->update([
            'user_id' => null,
            'status' => OrderStatus::Failed->value,
            'failure_reason' => 'account_deleted',
            'updated_at' => now()->subMinutes(40),
        ]);
    }

    $huerfana = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-huerfano-habilitado',
        'created_at' => now()->subMinutes(20),
    ]);
    BillingOrder::query()->whereKey($huerfana->id)->update([
        'user_id' => null,
        'status' => OrderStatus::Failed->value,
        'failure_reason' => 'account_deleted',
    ]);

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 1;')
        ->assertExitCode(0);

    $huerfana = BillingOrder::query()->findOrFail($huerfana->id);
    expect($huerfana->status)->toBe(OrderStatus::Paid)
        ->and($huerfana->failure_reason)->toBe('refund_pending');
});

it('las órdenes de una pasarela deshabilitada no ocupan cupo de la conciliación', function () {
    $this->fake = pasarelaDePrueba();
    $this->fake->willReturnOnCommit(GatewayVerdict::approved(4990, 'CLP'));

    foreach (range(1, ReconcileBillingOrders::BATCH) as $i) {
        ordenDeCobroDirecta($this->ana, $this->plan, [
            'gateway' => 'deshabilitada',
            'gateway_ref' => 'token-deshabilitado-'.$i,
            'created_at' => now()->subMinutes(40),
        ]);
    }

    $propia = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-habilitado',
        'created_at' => now()->subMinutes(20),
    ]);

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 1;')
        ->assertExitCode(0);

    expect(BillingOrder::query()->findOrFail($propia->id)->status)->toBe(OrderStatus::Paid);
});
```

**Prueba existente que cambia:**
- En `it('una orden sin dueño cerrada con un rechazo no se vuelve a consultar en la corrida siguiente', …)`, la segunda corrida pasa de `'Órdenes revisadas: 1; cerradas: 1;'` a `'Órdenes revisadas: 0;'`. Con un cupo propio, las 50 huérfanas se consultan todas en la primera corrida.
- Ninguna otra prueba cambia.

**Rojo:** fallan 5 casos: cupo propio, pasarela deshabilitada con dueño, pasarela deshabilitada sin dueño y los dos casos (`pending`, `expired`) de la marca vencida. El rojo se registra **antes** de tocar la aserción existente de `BillingReconcileCommandTest.php:576`; esa aserción se cambia después, junto con la implementación.

```
~/bin/carga-segura r2-2-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion_r2 tests/Feature/Calify/Billing/BillingReconcileCommandTest.php
```

**Verificación:**

```
~/bin/carga-segura r2-2 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion_r2 tests/Feature/Calify
```

**Commit:** `fix(cobros): la conciliación da cupo propio a las huérfanas y solo consulta pasarelas habilitadas`.

## Tarea 3: una huérfana que sale de la ventana queda para revisión manual, con traza

**Cambios:**

- La constante de la ventana se mueve a `Billing::STATUS_WINDOW_DAYS = 7` (`Billing` vive en `app/Support` y no depende del comando). En el comando queda `public const STATUS_WINDOW_DAYS = Billing::STATUS_WINDOW_DAYS;`, así las pruebas que usan `ReconcileBillingOrders::STATUS_WINDOW_DAYS` siguen valiendo.
- `Billing` agrega `public function closeOwnerlessOutOfWindow(BillingOrder $order): BillingOrder`, que hace esto:
  1. Corre dentro de `DB::transaction` y bloquea la orden con `lockOrderForUpdate`, igual que los demás métodos.
  2. Vuelve a comprobar, con la fila bloqueada, que se cumplan todas estas condiciones:
     - `user_id === null`;
     - `$locked->created_at !== null && $locked->created_at->lessThanOrEqualTo(now()->subDays(self::STATUS_WINDOW_DAYS))` (null-safe, como `WebpayPlusGateway.php:182-183`);
     - `in_array($locked->status, [OrderStatus::Pending, OrderStatus::Expired, OrderStatus::Failed], true)`;
     - `$locked->gateway_ref !== null`;
     - el motivo es `account_deleted`, o empieza con `v:` y **no** es una marca viva: `str_starts_with((string) $locked->failure_reason, 'v:') && ! ($this->esMarcadorDeVerificacion($locked->failure_reason) && ! $this->marcadorVencido($locked->failure_reason))`. Así un `v:` mal formado, que el filtro SQL elige, también se cierra y no ocupa cupo para siempre. Usa `esMarcadorDeVerificacion` y `marcadorVencido` (`Billing.php:589` y `:599`), que se reutilizan y no se reescriben.
  3. Si no se cumplen, devuelve la orden sin cambios. Una marca viva no se toca.
  4. Si se cumplen:
     - exactamente `$locked->forceFill(['status' => OrderStatus::Failed, 'failure_reason' => 'account_deleted_unresolved'])->save();`, igual que `settleOwnerless` (`Billing.php:755-758`). **Prohibido `transition()`** en este método: `Failed → Failed` no es una transición válida (`OrderStatus.php:29`) y lanzaría `LogicException`;
     - registra `activity('cobros')->byAnonymous()->withProperties(['public_id' => …, 'amount' => …, 'currency' => …])->log('calify.cobro_sin_dueno_sin_resolver')` y `Log::warning('Orden sin dueño fuera de la ventana de consulta: requiere revisión manual.', ['public_id' => $locked->public_id])`, mensaje literal. Nunca datos personales ni `gateway_ref`.
  5. No llama a la pasarela.
- `Billing::applyVerification` (`Billing.php:485-487`): la rama que liquida un aprobado tardío sobre `account_deleted_checked` pasa a aceptar también `account_deleted_unresolved`: `in_array($locked->failure_reason, ['account_deleted_checked', 'account_deleted_unresolved'], true)`. Sin esto, un `confirm()` en vuelo que recibe APPROVED justo después de `closeOwnerlessOutOfWindow()` descarta un cobro autorizado sin traza. Se actualiza el comentario de `:492-497` para nombrar el nuevo motivo.
- `Billing::reconcileOwnerless` (`Billing.php:372-377`): antes del `return $locked;` de «cambió mientras se preguntaba», si `$verdict->outcome === GatewayVerdict::APPROVED && $locked->user_id === null && $locked->status === OrderStatus::Failed && $locked->failure_reason === 'account_deleted_unresolved'`, devuelve `$this->settleOwnerless($locked, $verdict)`. **Solo `account_deleted_unresolved`**: `closeOwnerlessOutOfWindow` no consulta la pasarela, así que el APPROVED es la información más nueva. Con `account_deleted_checked` no se liquida: otra corrida ya consultó y Transbank pudo haber reversado el cobro (con la Tarea 5, `REVERSED`/`NULLIFIED` cierran con `account_deleted_checked`); liquidarlo haría devolver dinero ya reversado. Motivo: si la consulta supera el TTL de la marca y `closeOwnerlessOutOfWindow()` la marca `account_deleted_unresolved` antes del APPROVED, hoy ese cobro se descarta. Lugar exacto: la cláusula es la **primera instrucción** dentro del `if (...) {` de `:372-375`, antes de su `return $locked;` (`:376`); las líneas `:379-385` no se tocan. Comentarios que se reescriben en el mismo paso: el de `:370-371` pasa a «Cambió mientras se preguntaba: no se toca, salvo un aprobado sobre una huérfana que `closeOwnerlessOutOfWindow` marcó `account_deleted_unresolved` sin consultar la pasarela; ese aprobado es la información más nueva y se liquida para devolución.», y el docblock de `reconcileOwnerless` (`:336-340`) nombra también ese caso además de `account_deleted` (`$verdict` ya existe: se obtiene en `:365`, antes del bloqueo de `:368`).
- `ReconcileBillingOrders::handle`, **antes** de las dos consultas de la Tarea 2:
  - toma las huérfanas que cumplen `filtroHuerfana` (con la marca vencida también en `pending`/`expired`, ver Tarea 2), pero con `created_at <= now()->subDays(self::STATUS_WINDOW_DAYS)` en lugar de la ventana;
  - les exige `whereNotNull('gateway_ref')`, `orderBy('updated_at')->orderBy('id')` y `limit(self::BATCH)`, igual que las otras consultas, para que una orden que no se puede cerrar ceda el turno;
  - importa `Throwable` (`use Throwable;`) en `ReconcileBillingOrders.php`;
  - llama a `closeOwnerlessOutOfWindow` con cada una, dentro de `try { … } catch (Throwable $e) { report($e); … }`: una orden con problema no corta la corrida ni impide consultar las órdenes de la ventana. En el `catch`, además, `BillingOrder::query()->whereKey($orden->id)->update(['updated_at' => now()]);` dentro de su propio `try` (que también solo reporta), sin tocar el motivo, para que ceda el turno en la corrida siguiente;
  - no las cuenta en «Órdenes revisadas».
- La consulta no filtra por pasarela habilitada: una huérfana de una pasarela que se deshabilitó también tiene que dejar su traza.
- Se actualiza el docblock de la clase del comando (`ReconcileBillingOrders.php:25-28`): una huérfana que sale de la ventana de 7 días sin resolverse queda `failed/account_deleted_unresolved` para revisión manual, con traza y sin consultar la pasarela.

**Pruebas nuevas, literales,** al final de `BillingReconcileCommandTest.php`. Antes de escribirlas, comprobar que `command grep -rn "function huerfanaFueraDeVentana" tests/` no encuentra nada. Si encuentra algo, escribirlo en `bloqueo.md` y detenerse. No renombrar ni reutilizar la función existente.

```php
it('una huérfana que sale de la ventana queda para revisión manual con su traza y sin consultar la pasarela', function () {
    $this->fake = pasarelaDePrueba();
    Log::spy();

    $vieja = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-viejo',
        'created_at' => now()->subDays(ReconcileBillingOrders::STATUS_WINDOW_DAYS)->subHour(),
    ]);
    BillingOrder::query()->whereKey($vieja->id)->update([
        'user_id' => null,
        'status' => OrderStatus::Failed->value,
        'failure_reason' => 'account_deleted',
    ]);

    $dentro = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-dentro',
        'created_at' => now()->subDays(ReconcileBillingOrders::STATUS_WINDOW_DAYS)->addHour(),
    ]);
    BillingOrder::query()->whereKey($dentro->id)->update([
        'user_id' => null,
        'status' => OrderStatus::Failed->value,
        'failure_reason' => 'account_deleted',
    ]);

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 1;')
        ->assertExitCode(0);

    $vieja = BillingOrder::query()->findOrFail($vieja->id);
    expect($vieja->status)->toBe(OrderStatus::Failed)
        ->and($vieja->failure_reason)->toBe('account_deleted_unresolved')
        ->and(collect($this->fake->calls)->pluck('order')->all())->not->toContain($vieja->public_id)
        ->and(BillingOrder::query()->findOrFail($dentro->id)->failure_reason)->not->toBe('account_deleted_unresolved');

    $traza = DB::table('activity_log')->where('description', 'calify.cobro_sin_dueno_sin_resolver')->sole();
    expect(json_decode((string) $traza->properties, true))->toBe([
        'public_id' => $vieja->public_id,
        'amount' => 4990,
        'currency' => 'CLP',
    ]);
    Log::shouldHaveReceived('warning')->once()->withArgs(
        fn (mixed $mensaje, mixed $contexto = null): bool => $mensaje === 'Orden sin dueño fuera de la ventana de consulta: requiere revisión manual.'
            && $contexto === ['public_id' => $vieja->public_id]
    );
});

it('una orden con dueño fuera de la ventana no se marca para revisión manual', function () {
    $this->fake = pasarelaDePrueba();

    $propia = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-propio-viejo',
        'created_at' => now()->subDays(ReconcileBillingOrders::STATUS_WINDOW_DAYS)->subHour(),
    ]);

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);

    $propia = BillingOrder::query()->findOrFail($propia->id);
    expect($propia->status)->toBe(OrderStatus::Pending)
        ->and($propia->failure_reason)->toBeNull()
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_sin_dueno_sin_resolver')->count())->toBe(0);
});

/**
 * Una huérfana fuera de la ventana de 7 días, con el estado y el motivo dados.
 *
 * @param  array<string, mixed>  $cambios
 */
function huerfanaFueraDeVentana(User $ana, BillingPlan $plan, array $cambios, string $estado, string $motivo): BillingOrder
{
    $orden = ordenDeCobroDirecta($ana, $plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-fuera-'.Str::lower(Str::random(8)),
        'created_at' => now()->subDays(ReconcileBillingOrders::STATUS_WINDOW_DAYS)->subHour(),
        ...$cambios,
    ]);
    BillingOrder::query()->whereKey($orden->id)->update([
        'user_id' => null,
        'status' => $estado,
        'failure_reason' => $motivo,
    ]);

    return BillingOrder::query()->findOrFail($orden->id);
}

it('una huérfana fuera de la ventana con una marca de verificación vencida queda para revisión manual', function () {
    $this->fake = pasarelaDePrueba();
    $orden = huerfanaFueraDeVentana($this->ana, $this->plan, [], OrderStatus::Failed->value, 'v:d:'.Str::ulid(now()->subHour()));

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 0; cerradas: 0;')
        ->assertExitCode(0);

    expect(BillingOrder::query()->findOrFail($orden->id)->failure_reason)->toBe('account_deleted_unresolved')
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_sin_dueno_sin_resolver')->count())->toBe(1)
        ->and($this->fake->calls)->toBe([]);
});

it('closeOwnerlessOutOfWindow revalida con la fila bloqueada y no toca lo que no corresponde', function () {
    $this->fake = pasarelaDePrueba();
    $billing = app(Billing::class);
    $fuera = now()->subDays(ReconcileBillingOrders::STATUS_WINDOW_DAYS)->subHour();

    $conDueno = ordenDeCobroDirecta($this->ana, $this->plan, ['gateway' => 'fake', 'gateway_ref' => 'token-a', 'created_at' => $fuera, 'status' => 'failed', 'failure_reason' => 'account_deleted']);
    $dentro = huerfanaFueraDeVentana($this->ana, $this->plan, ['created_at' => now()->subDays(2)], OrderStatus::Failed->value, 'account_deleted');
    $marcaViva = huerfanaFueraDeVentana($this->ana, $this->plan, [], OrderStatus::Failed->value, 'v:d:'.Str::ulid(now()->subMinute()));
    $sinReferencia = huerfanaFueraDeVentana($this->ana, $this->plan, [], OrderStatus::Failed->value, 'account_deleted');
    BillingOrder::query()->whereKey($sinReferencia->id)->update(['gateway_ref' => null]);

    foreach ([$conDueno, $dentro, $marcaViva, $sinReferencia] as $orden) {
        $antes = BillingOrder::query()->findOrFail($orden->id);
        $billing->closeOwnerlessOutOfWindow($antes);
        $despues = BillingOrder::query()->findOrFail($orden->id);
        expect($despues->status)->toBe($antes->status)
            ->and($despues->failure_reason)->toBe($antes->failure_reason);
    }

    expect(DB::table('activity_log')->where('description', 'calify.cobro_sin_dueno_sin_resolver')->count())->toBe(0);

    $cerrable = huerfanaFueraDeVentana($this->ana, $this->plan, [], OrderStatus::Failed->value, 'account_deleted');
    $copiaVieja = BillingOrder::query()->findOrFail($cerrable->id);
    $billing->closeOwnerlessOutOfWindow($cerrable);
    // La copia vieja conserva account_deleted en memoria: el método debe revalidar con la fila bloqueada.
    $billing->closeOwnerlessOutOfWindow($copiaVieja);

    expect(BillingOrder::query()->findOrFail($cerrable->id)->failure_reason)->toBe('account_deleted_unresolved')
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_sin_dueno_sin_resolver')->count())->toBe(1);

    // La copia vieja no tiene dueño, pero la fila sí: el método lee user_id de la fila bloqueada.
    $reasignada = huerfanaFueraDeVentana($this->ana, $this->plan, [], OrderStatus::Failed->value, 'account_deleted');
    $copia = BillingOrder::query()->findOrFail($reasignada->id);
    BillingOrder::query()->whereKey($reasignada->id)->update(['user_id' => $this->ana->id]);
    $billing->closeOwnerlessOutOfWindow($copia);

    expect(BillingOrder::query()->findOrFail($reasignada->id)->failure_reason)->toBe('account_deleted')
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_sin_dueno_sin_resolver')->count())->toBe(1);
});

it('un cobro aprobado que llega tarde sobre una huérfana ya marcada para revisión manual se liquida para devolución', function () {
    $this->fake = pasarelaDePrueba();
    $cuenta = User::factory()->create();
    $orden = ordenPendiente($cuenta, 'clave-de-prueba-0077');

    $this->fake->beforeNextVerification(function (BillingOrder $ordenQueSeVerifica): void {
        $ordenQueSeVerifica->user->delete();
        BillingOrder::query()->whereKey($ordenQueSeVerifica->id)->update(['failure_reason' => 'account_deleted_unresolved']);
    });
    $this->fake->willReturn(GatewayVerdict::approved(4990, 'CLP'));

    $resultado = app(Billing::class)->confirm($orden);

    expect($resultado->status)->toBe(OrderStatus::Paid)
        ->and($resultado->user_id)->toBeNull()
        ->and($resultado->failure_reason)->toBe('refund_pending')
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_autorizado_sin_dueno')->count())->toBe(1);
});

it('un aprobado de la conciliación sobre una huérfana cerrada por otra corrida mientras se consultaba se liquida', function (string $motivo) {
    $this->fake = pasarelaDePrueba();
    $orden = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-al-borde',
        'created_at' => now()->subMinutes(30),
    ]);
    BillingOrder::query()->whereKey($orden->id)->update([
        'user_id' => null,
        'status' => OrderStatus::Failed->value,
        'failure_reason' => 'account_deleted',
    ]);
    $this->fake->beforeNextVerification(function (BillingOrder $ordenQueSeVerifica) use ($motivo): void {
        BillingOrder::query()->whereKey($ordenQueSeVerifica->id)->update(['failure_reason' => $motivo]);
    });
    $this->fake->willReturnOnStatus(GatewayVerdict::approved(4990, 'CLP'));

    $resultado = app(Billing::class)->reconcileOwnerless(BillingOrder::query()->findOrFail($orden->id));

    expect($resultado->status)->toBe(OrderStatus::Paid)
        ->and($resultado->failure_reason)->toBe('refund_pending')
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_autorizado_sin_dueno')->count())->toBe(1);
})->with(['account_deleted_unresolved']);

it('un aprobado tardío de la conciliación sobre una huérfana que otra corrida ya cerró con account_deleted_checked no se liquida', function () {
    $this->fake = pasarelaDePrueba();
    $orden = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-ya-consultado',
        'created_at' => now()->subMinutes(30),
    ]);
    BillingOrder::query()->whereKey($orden->id)->update([
        'user_id' => null,
        'status' => OrderStatus::Failed->value,
        'failure_reason' => 'account_deleted',
    ]);
    $this->fake->beforeNextVerification(function (BillingOrder $ordenQueSeVerifica): void {
        BillingOrder::query()->whereKey($ordenQueSeVerifica->id)->update(['failure_reason' => 'account_deleted_checked']);
    });
    $this->fake->willReturnOnStatus(GatewayVerdict::approved(4990, 'CLP'));

    app(Billing::class)->reconcileOwnerless(BillingOrder::query()->findOrFail($orden->id));

    $orden = BillingOrder::query()->findOrFail($orden->id);
    expect($orden->status)->toBe(OrderStatus::Failed)
        ->and($orden->failure_reason)->toBe('account_deleted_checked')
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_autorizado_sin_dueno')->count())->toBe(0);
});

it('una huérfana que falla al cerrarse fuera de la ventana no corta la corrida', function () {
    $this->fake = pasarelaDePrueba();
    $this->fake->willReturnOnCommit(GatewayVerdict::approved(4990, 'CLP'));
    $vieja = huerfanaFueraDeVentana($this->ana, $this->plan, [], OrderStatus::Failed->value, 'account_deleted');
    BillingOrder::query()->whereKey($vieja->id)->update(['updated_at' => now()->subMinutes(30)]);
    BillingOrder::updating(function (BillingOrder $orden) use ($vieja): void {
        if ($orden->id === $vieja->id && $orden->failure_reason === 'account_deleted_unresolved') {
            throw new RuntimeException('Fallo simulado al cerrar la huérfana.');
        }
    });
    $propia = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-propio-tras-fallo',
        'created_at' => now()->subMinutes(20),
    ]);

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);

    expect($this->fake->calls)->toContain(['type' => 'commit', 'order' => $propia->public_id])
        ->and(BillingOrder::query()->findOrFail($vieja->id)->failure_reason)->toBe('account_deleted')
        // Cede el turno: el catch le actualiza updated_at sin tocar el motivo.
        ->and(BillingOrder::query()->findOrFail($vieja->id)->updated_at?->equalTo(now()))->toBeTrue();
});

it('una huérfana fuera de la ventana con una marca v: mal formada también queda para revisión manual', function () {
    $this->fake = pasarelaDePrueba();
    $orden = huerfanaFueraDeVentana($this->ana, $this->plan, [], OrderStatus::Failed->value, 'v:x');

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);

    expect(BillingOrder::query()->findOrFail($orden->id)->failure_reason)->toBe('account_deleted_unresolved')
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_sin_dueno_sin_resolver')->count())->toBe(1);
});

it('el barrido fuera de la ventana procesa de a BATCH por corrida y avanza en la siguiente', function () {
    $this->fake = pasarelaDePrueba();

    foreach (range(1, ReconcileBillingOrders::BATCH + 1) as $i) {
        huerfanaFueraDeVentana($this->ana, $this->plan, [], OrderStatus::Failed->value, 'account_deleted');
    }

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);
    expect(BillingOrder::query()->where('failure_reason', 'account_deleted_unresolved')->count())->toBe(ReconcileBillingOrders::BATCH);

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);
    expect(BillingOrder::query()->where('failure_reason', 'account_deleted_unresolved')->count())->toBe(ReconcileBillingOrders::BATCH + 1);
});

it('una huérfana pending fuera de la ventana con una marca vencida queda para revisión manual', function () {
    $this->fake = pasarelaDePrueba();
    $orden = huerfanaFueraDeVentana($this->ana, $this->plan, [], OrderStatus::Pending->value, 'v:d:'.Str::ulid(now()->subHour()));

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);

    $orden = BillingOrder::query()->findOrFail($orden->id);
    expect($orden->status)->toBe(OrderStatus::Failed)
        ->and($orden->failure_reason)->toBe('account_deleted_unresolved')
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_sin_dueno_sin_resolver')->count())->toBe(1);
});

it('una huérfana fuera de la ventana con una marca de verificación viva no se toca', function () {
    $this->fake = pasarelaDePrueba();
    $marca = 'v:d:'.Str::ulid(now()->subMinute());
    $orden = huerfanaFueraDeVentana($this->ana, $this->plan, [], OrderStatus::Failed->value, $marca);

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);

    expect(BillingOrder::query()->findOrFail($orden->id)->failure_reason)->toBe($marca)
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_sin_dueno_sin_resolver')->count())->toBe(0);
});

it('una huérfana fuera de la ventana de una pasarela deshabilitada también queda para revisión manual', function () {
    $this->fake = pasarelaDePrueba();
    $orden = huerfanaFueraDeVentana($this->ana, $this->plan, ['gateway' => 'deshabilitada'], OrderStatus::Failed->value, 'account_deleted');

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);

    expect(BillingOrder::query()->findOrFail($orden->id)->failure_reason)->toBe('account_deleted_unresolved')
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_sin_dueno_sin_resolver')->count())->toBe(1);
});
```

**Rojo:**
- *Fallan:* la primera prueba, «una huérfana que falla al cerrarse… no corta la corrida» (sin barrido nadie toca su `updated_at`; una vez que el barrido existe, protege el `try/catch`), marca `v:` mal formada, marca vencida `failed`, revalidación directa (el método no existe), aprobado tardío vía `confirm`, el caso `account_deleted_unresolved` vía `reconcileOwnerless`, barrido de a BATCH, marca vencida `pending` y pasarela deshabilitada.
- *Pasan antes y después:* orden con dueño fuera de la ventana, marca viva y «`account_deleted_checked` no se liquida» (hoy `reconcileOwnerless` ya devuelve `$locked` en `Billing.php:372-377`).

Imports que se agregan a `BillingReconcileCommandTest.php` si faltan: `App\Support\Calify\Billing\GatewayVerdict`, `App\Support\Calify\Billing\Billing`. La de la orden con dueño y la de la marca viva pasan antes y después, y protegen esos casos. Se agrega `use App\Models\BillingPlan;` a `BillingReconcileCommandTest.php` si falta.

```
~/bin/carga-segura r2-3-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion_r2 tests/Feature/Calify/Billing/BillingReconcileCommandTest.php
```

**Verificación:**

```
~/bin/carga-segura r2-3 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion_r2 tests/Feature/Calify
```

**Commit:** `fix(cobros): una orden sin dueño que sale de la ventana queda para revisión manual con su traza`.

## Tarea 4: el panel marca para revisión manual y permite registrar una devolución hecha

> **r3:** no aplicar esta sección salvo lo que manda «Estado al abrir r3»: no se registra `r2-4-rojo` y el mensaje de commit es el de «Estado al abrir r3».


**Etiquetas y filtro** (`BillingOrderResource.php`). En `etiquetaDeEstado`, en este orden:

| Estado y motivo | Etiqueta |
|---|---|
| `paid` + `refund_pending` | «Devolución pendiente» (ya existe) |
| `failed` + `amount_mismatch` | «Devolución pendiente (monto distinto)» (ya existe) |
| `failed` + `amount_mismatch_refunded` | «Devuelta (monto distinto)» |
| `failed` + `reference_mismatch` | «Revisión manual (referencia distinta)» |
| `failed` + `account_deleted_unresolved` | «Revisión manual (sin respuesta de la pasarela)» |

- Colores en un método `private static function colorDeEstado(BillingOrder $record): string` (estático, como `etiquetaDeEstado`) que usan la tabla (`->color(fn (mixed $state, BillingOrder $record): string => self::colorDeEstado($record))`) y el badge del detalle (mismo `->color(...)`). Las tres ramas nuevas van **antes** de la rama genérica de `failed`: `reference_mismatch` y `account_deleted_unresolved` → `warning`; `amount_mismatch_refunded` → `info`. En la tabla, las ramas existentes conservan su color (`:127-135`). El detalle, que hoy no tiene color, pasa a usar los mismos colores que la tabla en todos los estados.
- Nuevo `Filter::make('revision_manual')->label('Revisión manual')->toggle()`, con `->query()` literal: `status = failed` y `failure_reason` en `['reference_mismatch', 'account_deleted_unresolved']`, dentro de un `where` agrupado.

**Registrar la devolución:**

- **Permiso nuevo:** `register_refund_billing_order`.
  - `RolesSeeder` lo crea con `Permission::firstOrCreate` en la lista de permisos personalizados (`:53-57`), sin asignarlo a `administrator` ni a `user`, igual que `manage_headless_api_token`. Comentario literal: «Solo super_admin (por Gate::before) y quien lo reciba a mano del dueño del sistema».
  - `config/filament-shield.php:124-127`: se agrega `'register_refund_billing_order'` a `custom_permissions`, para que se pueda asignar desde la pantalla de Roles.
  - Docblock de `BillingOrderResource.php:21-42`: la línea `:22` pasa a «Consulta de las órdenes de cobro. Solo lectura, salvo registrar una devolución hecha (ver abajo).» y la frase de `:24-27` («El panel la muestra; no la escribe ni la borra…») se reescribe para nombrar la única excepción; el resto del bloque no cambia. La excepción: registrar una devolución hecha, con `register_refund_billing_order` y la traza `calify.devolucion_registrada`.
- **Policy:** `BillingOrderPolicy` agrega `public function registerRefund(AuthUser $user, BillingOrder $record): bool { return $user->can('register_refund_billing_order'); }`. El docblock dice solo: «método manual, fuera de `policies.methods` de Shield; tras cualquier `shield:generate` revisar que siga presente».
  - El docblock de la clase agrega una excepción a «se leen, no se tocan»: registrar que una devolución ya se hizo, con su permiso propio y su traza. Dice también quién lo tiene: solo `super_admin` por `Gate::before` y quien lo reciba a mano.
- **Método nuevo:** `Billing::registerManualRefund(BillingOrder $order, User $actor): BillingOrder`.
  - Primero, `Gate::forUser($actor)->authorize('registerRefund', $order)` (defensa en profundidad: lanza `AuthorizationException` sin el permiso, aunque el panel ya lo compruebe).
  - Corre dentro de `DB::transaction` y con `lockOrderForUpdate`.
  - `paid` + `refund_pending` **y `$locked->user_id === null`** pasa exactamente por `$this->transition($locked, OrderStatus::Refunded, ['failure_reason' => 'refund_done'])` (`Billing.php:807`; `Paid → Refunded` es válida en `OrderStatus.php:28`). Sin alternativa con `forceFill`. Con dueño no cambia nada: `refund_pending` solo lo pone `settleOwnerless` (`Billing.php:779`) y una orden con dueño tiene una suscripción viva que este método no toca.
  - `failed` + `amount_mismatch` cambia solo el motivo, exactamente `$locked->forceFill(['failure_reason' => 'amount_mismatch_refunded'])->save();`. **Prohibido `transition()`** aquí: `Failed → Failed` lanza `LogicException` (`OrderStatus.php:29`).
  - Cualquier otro estado devuelve la orden sin cambios y sin traza: es idempotente.
  - Cuando cambia algo, deja traza con `activity('cobros')->causedBy($actor)->withProperties(['public_id' => …, 'order_amount' => $locked->amount, 'order_currency' => $locked->currency, 'previous_reason' => <refund_pending o amount_mismatch>])->log('calify.devolucion_registrada')`. Son el monto y la moneda **de la orden**, no los devueltos: el docblock dice que el monto realmente devuelto se lee en `calify.cobro_autorizado_sin_dueno` o en Transbank (en `amount_mismatch` es por definición otro monto).
- **Acción de cabecera en `ViewBillingOrder`:** `Action::make('registrarDevolucion')`.
  - Label «Registrar devolución hecha».
  - `->requiresConfirmation()`, con textos literales: `->modalHeading('Registrar devolución hecha')`, `->modalDescription('Confirma que el dinero ya se devolvió fuera del sistema. Esta acción no devuelve dinero: solo deja constancia en la orden.')` y `->modalSubmitActionLabel('Sí, ya se devolvió')`.
  - `->visible(fn (BillingOrder $record): bool => auth()->user()?->can('registerRefund', $record) === true && (($record->status === OrderStatus::Paid && $record->failure_reason === 'refund_pending' && $record->user_id === null) || ($record->status === OrderStatus::Failed && $record->failure_reason === 'amount_mismatch')))`.
  - `->authorize(fn (BillingOrder $record): bool => auth()->user()?->can('registerRefund', $record) ?? false)`, como `ListHeadlessApiTokens.php:26`.
  - `->action(function (BillingOrder $record): void { … })`, con este cuerpo literal:
    ```php
    $actor = auth()->user();
    if (! $actor instanceof User) {
        throw new AuthorizationException;
    }
    $actualizada = app(Billing::class)->registerManualRefund($record, $actor);
    $this->record = BillingOrderResource::getEloquentQuery()->whereKey($record->getKey())->firstOrFail();
    $this->cacheSchema('infolist', null);

    if ($actualizada->wasChanged(['status', 'failure_reason'])) {
        Notification::make()->success()->title('Devolución registrada')->send();
    } else {
        Notification::make()->warning()->title('La orden ya no está pendiente de devolución')->send();
    }
    ```
    `registerManualRefund` devuelve la instancia bloqueada (`$locked`): `wasChanged` es verdadero solo si este llamado la guardó. El `warning` es una defensa ante la carrera entre la hidratación del registro y el `lockForUpdate()`, sin prueba de interfaz (si otro operador ya la registró, Filament reevalúa la visibilidad y no ejecuta la acción); a nivel de servicio la cubre «registrar dos veces la misma devolución…». El registro se reasigna con la consulta del recurso para que la vista de esta respuesta use las mismas columnas; el comentario del código dice eso y nada más.
  - Imports de `ViewBillingOrder.php` (solo los que falten): `App\Models\BillingOrder`, `App\Models\User`, `App\Support\Calify\Billing\Billing`, `App\Support\Calify\Billing\OrderStatus`, `Filament\Notifications\Notification`, `Illuminate\Auth\Access\AuthorizationException`.
  - Docblocks de la página, texto literal:
    - clase (`:12-15`): «Detalle de una orden de cobro. Solo lectura, salvo una acción: registrar una devolución ya hecha fuera del sistema, con el permiso `register_refund_billing_order`. La traza contable de lo cobrado no se edita desde el panel.»
    - `getHeaderActions` (`:20-21`): «Única acción de cabecera: registrar una devolución hecha (`register_refund_billing_order`). Ni editar ni borrar una orden de cobro.»
- La tabla sigue sin acciones de fila.

**Pruebas nuevas, literales,** al final de `tests/Feature/BillingOrderResourceTest.php`. Usan el helper existente `usuarioOrdenes` (`:24`); si su firma no deja pasar permisos extra, se crea el usuario y se le dan los permisos a mano, como en ese helper.

```php
it('marca para revisión manual las órdenes con referencia distinta o sin respuesta y las filtra', function (): void {
    $user = usuarioOrdenes(autorizado: true);
    $plan = planDeCobro();
    $dueno = User::factory()->create();
    $referencia = ordenDeCobroDirecta($dueno, $plan, ['status' => OrderStatus::Failed, 'failure_reason' => 'reference_mismatch']);
    $sinRespuesta = ordenDeCobroDirecta($dueno, $plan, ['status' => OrderStatus::Failed, 'failure_reason' => 'account_deleted_unresolved']);
    $fallida = ordenDeCobroDirecta($dueno, $plan, ['status' => OrderStatus::Failed, 'failure_reason' => 'token_expired']);

    $this->actingAs($user);

    livewire(ListBillingOrders::class)
        ->assertTableColumnFormattedStateSet('status', 'Revisión manual (referencia distinta)', $referencia)
        ->assertTableColumnFormattedStateSet('status', 'Revisión manual (sin respuesta de la pasarela)', $sinRespuesta)
        ->assertTableColumnFormattedStateSet('status', 'failed', $fallida)
        ->assertTableColumnExists('status', fn (TextColumn $column): bool => $column->getColor($column->getState()) === 'warning', $referencia)
        ->assertTableColumnExists('status', fn (TextColumn $column): bool => $column->getColor($column->getState()) === 'warning', $sinRespuesta)
        ->assertTableColumnExists('status', fn (TextColumn $column): bool => $column->getColor($column->getState()) === 'danger', $fallida)
        ->filterTable('revision_manual')
        ->assertCanSeeTableRecords([$referencia, $sinRespuesta])
        ->assertCanNotSeeTableRecords([$fallida]);

    foreach ([$referencia, $sinRespuesta] as $orden) {
        livewire(ViewBillingOrder::class, ['record' => $orden->getRouteKey()])
            ->tap(function ($c): void {
                $entry = $c->instance()->getSchema('infolist')->getComponentByStatePath('status');
                expect($entry)->toBeInstanceOf(TextEntry::class)
                    ->and($entry->getColor($entry->getState()))->toBe('warning');
            });
    }

    $this->get(BillingOrderResource::getUrl('view', ['record' => $referencia]))
        ->assertOk()
        ->assertSee('Revisión manual (referencia distinta)');
    $this->get(BillingOrderResource::getUrl('view', ['record' => $sinRespuesta]))
        ->assertOk()
        ->assertSee('Revisión manual (sin respuesta de la pasarela)');
});

/** El plan `mensual` es único por código: se reutiliza si otra llamada ya lo creó. */
function planMensual(): BillingPlan
{
    return BillingPlan::query()->where('code', 'mensual')->first() ?? planDeCobro();
}

/**
 * Una orden sin dueño, como la deja el borrado de la cuenta: user_id se anula por query builder.
 *
 * @param  array<string, mixed>  $cambios
 */
function ordenSinDuenoParaDevolucion(array $cambios): BillingOrder
{
    $orden = ordenDeCobroDirecta(User::factory()->create(), planMensual(), $cambios);
    BillingOrder::query()->whereKey($orden->id)->update(['user_id' => null]);

    return BillingOrder::query()->findOrFail($orden->id);
}

function actorConPermisoDeDevolucion(): User
{
    $actor = usuarioOrdenes(autorizado: true);
    Permission::findOrCreate('register_refund_billing_order', 'web');
    $actor->givePermissionTo('register_refund_billing_order');

    return $actor;
}

it('si otro operador ya la registró con el modal abierto, no deja una segunda traza', function (): void {
    $orden = ordenSinDuenoParaDevolucion(['status' => OrderStatus::Paid, 'paid_at' => now(), 'failure_reason' => 'refund_pending']);
    $this->actingAs(actorConPermisoDeDevolucion());

    $c = livewire(ViewBillingOrder::class, ['record' => $orden->getRouteKey()])
        ->mountAction('registrarDevolucion')
        ->assertActionMounted('registrarDevolucion');
    BillingOrder::query()->whereKey($orden->id)->update([
        'status' => OrderStatus::Refunded->value,
        'failure_reason' => 'refund_done',
    ]);
    $c->callMountedAction()
        ->assertNotNotified('Devolución registrada');

    expect(DB::table('activity_log')->where('description', 'calify.devolucion_registrada')->count())->toBe(0)
        ->and(BillingOrder::query()->findOrFail($orden->id)->failure_reason)->toBe('refund_done');
});

it('quien tiene el permiso registra una devolución hecha y la orden sale del filtro', function (): void {
    $user = actorConPermisoDeDevolucion();
    $pagada = ordenSinDuenoParaDevolucion(['status' => OrderStatus::Paid, 'paid_at' => now(), 'failure_reason' => 'refund_pending']);
    $distinto = ordenDeCobroDirecta(User::factory()->create(), planMensual(), ['status' => OrderStatus::Failed, 'failure_reason' => 'amount_mismatch']);

    $this->actingAs($user);

    livewire(ViewBillingOrder::class, ['record' => $pagada->getRouteKey()])
        ->assertActionVisible('registrarDevolucion')
        ->assertActionExists('registrarDevolucion', fn (Action $accion): bool => str_contains((string) $accion->getModalDescription(), 'ya se devolvió fuera del sistema'))
        ->mountAction('registrarDevolucion')
        ->callMountedAction()
        ->assertNotified('Devolución registrada')
        ->assertSee('refund_done')
        ->assertActionHidden('registrarDevolucion');
    livewire(ViewBillingOrder::class, ['record' => $distinto->getRouteKey()])
        ->callAction('registrarDevolucion')
        ->assertSee('Devuelta (monto distinto)')
        ->assertActionHidden('registrarDevolucion')
        ->tap(function ($c): void {
            $entry = $c->instance()->getSchema('infolist')->getComponentByStatePath('status');
            expect($entry)->toBeInstanceOf(TextEntry::class)
                ->and($entry->getColor($entry->getState()))->toBe('info');
        });

    $pagada = BillingOrder::query()->findOrFail($pagada->id);
    $distinto = BillingOrder::query()->findOrFail($distinto->id);

    expect($pagada->status)->toBe(OrderStatus::Refunded)
        ->and($pagada->failure_reason)->toBe('refund_done')
        ->and($distinto->status)->toBe(OrderStatus::Failed)
        ->and($distinto->failure_reason)->toBe('amount_mismatch_refunded');

    $trazas = DB::table('activity_log')->where('description', 'calify.devolucion_registrada')->orderBy('id')->get();
    expect($trazas)->toHaveCount(2)
        ->and($trazas->pluck('causer_id')->unique()->values()->all())->toBe([$user->id])
        ->and(json_decode((string) $trazas[0]->properties, true))->toBe([
            'public_id' => $pagada->public_id,
            'order_amount' => 4990,
            'order_currency' => 'CLP',
            'previous_reason' => 'refund_pending',
        ])
        ->and(json_decode((string) $trazas[1]->properties, true))->toBe([
            'public_id' => $distinto->public_id,
            'order_amount' => 4990,
            'order_currency' => 'CLP',
            'previous_reason' => 'amount_mismatch',
        ]);

    livewire(ListBillingOrders::class)
        ->assertTableColumnExists('status', fn (TextColumn $column): bool => $column->getColor($column->getState()) === 'info', $distinto)
        ->filterTable('devolucion_pendiente')
        ->assertCanNotSeeTableRecords([$pagada, $distinto]);

    $this->get(BillingOrderResource::getUrl('view', ['record' => $distinto]))
        ->assertOk()
        ->assertSee('Devuelta (monto distinto)');
});

it('sin el permiso la acción no se ve ni se ejecuta, y una orden normal no la ofrece', function (): void {
    $user = usuarioOrdenes(autorizado: true);
    $pendiente = ordenSinDuenoParaDevolucion(['status' => OrderStatus::Paid, 'paid_at' => now(), 'failure_reason' => 'refund_pending']);
    $normal = ordenDeCobroDirecta(User::factory()->create(), planMensual(), ['status' => OrderStatus::Paid, 'paid_at' => now()]);

    $this->actingAs($user);

    livewire(ViewBillingOrder::class, ['record' => $pendiente->getRouteKey()])
        ->assertActionHidden('registrarDevolucion')
        // Llamada cruda (payload manipulado): callAction() exige que sea visible.
        ->mountAction('registrarDevolucion')
        ->assertActionNotMounted('registrarDevolucion');

    $pendiente = BillingOrder::query()->findOrFail($pendiente->id);
    expect($pendiente->status)->toBe(OrderStatus::Paid)
        ->and($pendiente->failure_reason)->toBe('refund_pending')
        ->and(DB::table('activity_log')->where('description', 'calify.devolucion_registrada')->count())->toBe(0);

    Permission::findOrCreate('register_refund_billing_order', 'web');
    $user->givePermissionTo('register_refund_billing_order');

    livewire(ViewBillingOrder::class, ['record' => $normal->getRouteKey()])
        ->assertActionHidden('registrarDevolucion');
});

it('registerManualRefund rechaza a un actor sin el permiso aunque se llame fuera del panel', function (): void {
    $sinPermiso = usuarioOrdenes(autorizado: true);
    $orden = ordenSinDuenoParaDevolucion(['status' => OrderStatus::Paid, 'paid_at' => now(), 'failure_reason' => 'refund_pending']);

    expect(fn () => app(Billing::class)->registerManualRefund($orden, $sinPermiso))
        ->toThrow(AuthorizationException::class);

    expect(BillingOrder::query()->findOrFail($orden->id)->status)->toBe(OrderStatus::Paid)
        ->and(DB::table('activity_log')->where('description', 'calify.devolucion_registrada')->count())->toBe(0);
});

it('una orden pagada con dueño y refund_pending no se marca como devuelta', function (): void {
    $actor = actorConPermisoDeDevolucion();
    $conDueno = ordenDeCobroDirecta(User::factory()->create(), planMensual(), ['status' => OrderStatus::Paid, 'paid_at' => now(), 'failure_reason' => 'refund_pending']);

    $this->actingAs($actor);
    livewire(ViewBillingOrder::class, ['record' => $conDueno->getRouteKey()])
        ->assertActionHidden('registrarDevolucion');

    $resultado = app(Billing::class)->registerManualRefund($conDueno, $actor);

    expect($resultado->status)->toBe(OrderStatus::Paid)
        ->and(BillingOrder::query()->findOrFail($conDueno->id)->failure_reason)->toBe('refund_pending')
        ->and(DB::table('activity_log')->where('description', 'calify.devolucion_registrada')->count())->toBe(0);
});

it('revocado el permiso con la acción montada, ejecutar no registra nada', function (): void {
    $user = actorConPermisoDeDevolucion();
    $orden = ordenSinDuenoParaDevolucion(['status' => OrderStatus::Paid, 'paid_at' => now(), 'failure_reason' => 'refund_pending']);

    $this->actingAs($user);

    $c = livewire(ViewBillingOrder::class, ['record' => $orden->getRouteKey()])
        ->mountAction('registrarDevolucion')
        ->assertActionMounted('registrarDevolucion');
    $user->revokePermissionTo('register_refund_billing_order');
    app(PermissionRegistrar::class)->forgetCachedPermissions();
    $c->callMountedAction();

    $orden = BillingOrder::query()->findOrFail($orden->id);
    expect($orden->status)->toBe(OrderStatus::Paid)
        ->and($orden->failure_reason)->toBe('refund_pending')
        ->and(DB::table('activity_log')->where('description', 'calify.devolucion_registrada')->count())->toBe(0);
});

it('el seeder crea el permiso de registrar devoluciones y no se lo da a administrator ni a user', function (): void {
    Permission::where('name', 'register_refund_billing_order')->delete();
    app(PermissionRegistrar::class)->forgetCachedPermissions();
    $this->seed(RolesSeeder::class);

    expect(Permission::where('name', 'register_refund_billing_order')->exists())->toBeTrue()
        ->and(Role::findByName('administrator')->hasPermissionTo('register_refund_billing_order'))->toBeFalse()
        ->and(Role::findByName('user')->hasPermissionTo('register_refund_billing_order'))->toBeFalse();
});

it('la policy de órdenes conserva registerRefund', function (): void {
    expect(method_exists(BillingOrderPolicy::class, 'registerRefund'))->toBeTrue();
});

it('el permiso de registrar devoluciones se puede asignar desde la pantalla de Roles', function (): void {
    expect(config('filament-shield.custom_permissions'))->toContain('register_refund_billing_order')
        ->and(config('filament-shield.shield_resource.tabs.custom_permissions'))->toBeTrue();
});

it('super_admin ve y registra la devolución sin tener el permiso asignado', function (): void {
    Role::findOrCreate('super_admin', 'web');
    $admin = usuarioOrdenes(autorizado: true);
    $admin->assignRole('super_admin');
    $orden = ordenSinDuenoParaDevolucion(['status' => OrderStatus::Paid, 'paid_at' => now(), 'failure_reason' => 'refund_pending']);

    $this->actingAs($admin);

    livewire(ViewBillingOrder::class, ['record' => $orden->getRouteKey()])
        ->assertActionVisible('registrarDevolucion')
        ->callAction('registrarDevolucion');

    expect(BillingOrder::query()->findOrFail($orden->id)->status)->toBe(OrderStatus::Refunded);
});

it('registerManualRefund no toca órdenes que no están pendientes de devolución', function (): void {
    $actor = actorConPermisoDeDevolucion();
    $historica = ordenSinDuenoParaDevolucion(['status' => OrderStatus::Paid, 'paid_at' => now()]);
    $referencia = ordenSinDuenoParaDevolucion(['status' => OrderStatus::Failed, 'failure_reason' => 'reference_mismatch']);

    app(Billing::class)->registerManualRefund($historica, $actor);
    app(Billing::class)->registerManualRefund($referencia, $actor);

    expect(BillingOrder::query()->findOrFail($historica->id)->status)->toBe(OrderStatus::Paid)
        ->and(BillingOrder::query()->findOrFail($historica->id)->failure_reason)->toBeNull()
        ->and(BillingOrder::query()->findOrFail($referencia->id)->failure_reason)->toBe('reference_mismatch')
        ->and(DB::table('activity_log')->where('description', 'calify.devolucion_registrada')->count())->toBe(0);
});

it('registrar dos veces una devolución con monto distinto deja una sola traza', function (): void {
    $actor = actorConPermisoDeDevolucion();
    $orden = ordenSinDuenoParaDevolucion(['status' => OrderStatus::Failed, 'failure_reason' => 'amount_mismatch']);

    $copiaVieja = BillingOrder::query()->findOrFail($orden->id);
    $primera = app(Billing::class)->registerManualRefund($orden, $actor);
    $segunda = app(Billing::class)->registerManualRefund($copiaVieja, $actor);

    expect($primera->wasChanged())->toBeTrue()
        ->and($segunda->wasChanged())->toBeFalse()
        ->and(BillingOrder::query()->findOrFail($orden->id)->failure_reason)->toBe('amount_mismatch_refunded')
        ->and(DB::table('activity_log')->where('description', 'calify.devolucion_registrada')->count())->toBe(1);
});

it('registrar dos veces la misma devolución no cambia nada ni deja otra traza', function (): void {
    $actor = actorConPermisoDeDevolucion();
    $orden = ordenSinDuenoParaDevolucion(['status' => OrderStatus::Paid, 'paid_at' => now(), 'failure_reason' => 'refund_pending']);

    $copiaVieja = BillingOrder::query()->findOrFail($orden->id);
    $primera = app(Billing::class)->registerManualRefund($orden, $actor);
    $segunda = app(Billing::class)->registerManualRefund($copiaVieja, $actor);

    expect($primera->wasChanged())->toBeTrue()
        ->and($segunda->wasChanged())->toBeFalse()
        ->and($segunda->status)->toBe(OrderStatus::Refunded)
        ->and(DB::table('activity_log')->where('description', 'calify.devolucion_registrada')->count())->toBe(1);
});
```

**Imports que se agregan al archivo de pruebas, solo los que falten:**
- `App\Filament\Resources\BillingOrderResource\Pages\ViewBillingOrder`
- `App\Support\Calify\Billing\Billing`
- `Illuminate\Support\Facades\DB`
- `Spatie\Permission\Models\Permission`
- `App\Support\Calify\Billing\OrderStatus`
- `App\Models\BillingOrder`
- `App\Models\User`
- `Illuminate\Auth\Access\AuthorizationException`
- `Filament\Tables\Columns\TextColumn`
- `App\Policies\BillingOrderPolicy`
- `Filament\Infolists\Components\TextEntry`
- `App\Models\BillingPlan`
- `Database\Seeders\RolesSeeder`
- `Spatie\Permission\Models\Role`
- `Spatie\Permission\PermissionRegistrar`

APIs de prueba comprobadas en el vendor instalado: `Testable::tap($callback)` llama a `$callback($this)` y devuelve el `Testable` (`vendor/livewire/livewire/src/Features/SupportTesting/Testable.php:370-375`), y `getComponentByStatePath` existe (`vendor/filament/schemas/src/Concerns/HasComponents.php:242`). Se usan tal cual.

Antes de escribirlas, comprobar que `command grep -rn "function ordenSinDuenoParaDevolucion\|function actorConPermisoDeDevolucion\|function planMensual" tests/` no encuentra nada. Si encuentra algo, escribirlo en `bloqueo.md` y detenerse. No renombrar ni reutilizar la función existente.

Si `planDeCobro()` no está disponible en ese archivo, se usa el helper de plan que ya usa el archivo y se anota en `reporte.md`.

**Rojo:** fallan las nuevas pruebas de la Tarea 4, incluida «revocado el permiso con la acción montada…», que falla en `assertActionMounted` porque la acción no existe.

```
~/bin/carga-segura r2-4-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion_r2 tests/Feature/BillingOrderResourceTest.php
```

**Verificación:**

```
~/bin/carga-segura r2-4 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion_r2 tests/Feature/BillingOrderResourceTest.php tests/Feature/Calify tests/Feature/PoliciesCubrenTodoTest.php tests/Feature/BillingPoliciesTest.php tests/Feature/NingunPermisoHuerfanoTest.php tests/Feature/NomenclaturaPermisosShieldTest.php tests/Feature/HeadlessTokensPermisoPropioTest.php tests/Feature/SeederSinCuentasDemoTest.php
```

```
test "$(git diff 2fdfa3c -- CHANGELOG.md | command grep -E "^[+][^+]" | command grep -c -e "Revisión manual")" -ge 1
```

```
test "$(git diff 2fdfa3c -- CHANGELOG.md | command grep -E "^[+][^+]" | command grep -c -e "Registrar devolución")" -ge 1
```

```
test "$(git diff 2fdfa3c -- CHANGELOG.md | command grep -E "^[+][^+]" | command grep -c -e "account_deleted_unresolved")" -ge 1
```

```
test "$(git diff 2fdfa3c -- CHANGELOG.md | command grep -E "^[+][^+]" | command grep -c -e "deleteQuietly")" -ge 1
```

```
test "$(git diff 2fdfa3c -- CHANGELOG.md | command grep -E "^[+][^+]" | command grep -ci -e "cupo")" -ge 1
```

**CHANGELOG:** en la Tarea 4 se agregan a la sección «Sin publicar» de `CHANGELOG.md` cinco líneas en español:
- una con «Revisión manual»;
- una con `account_deleted_unresolved` (la huérfana fuera de la ventana queda para revisión manual);
- una con «Registrar devolución»;
- una sobre el cupo de las huérfanas;
- una sobre `deleteQuietly`.

**Commit:** `feat(cobros): el panel marca para revisión manual y registra la devolución hecha`, con `CHANGELOG.md` incluido.

## Tarea 5: REVERSED y NULLIFIED son rechazos definitivos, y el contador «cerradas» dice la verdad

> **r3:** no aplicar esta sección salvo lo que manda «Estado al abrir r3»: no se registra `r2-5-rojo` y el mensaje de commit es el de «Estado al abrir r3».


**Cambios:**

- `WebpayPlusGateway::verdict` (`app/Support/Calify/Billing/Webpay/WebpayPlusGateway.php:151-189`), antes del `return GatewayVerdict::rejected('unexpected_status');` final, agrega exactamente:
  - si `$status` es `REVERSED` o `NULLIFIED`, primero la misma comprobación de referencia de `:165-166` (`buy_order` igual al `public_id` y `session_id` válido con `hash_equals(self::sessionId($order), …)`); si no coincide, `return GatewayVerdict::rejected('reference_mismatch');` (la misma anomalía que hoy se trata como dudosa). Si coincide: `REVERSED` → `return GatewayVerdict::rejected('reversed');`, `NULLIFIED` → `return GatewayVerdict::rejected('nullified');`. La comprobación de referencia se extrae a un método `/** @param  array<array-key, mixed>  $body */ private function referenciaCoincide(BillingOrder $order, array $body): bool` que también usa la rama `AUTHORIZED`, sin cambiar su comportamiento.
  - con un comentario: son desenlaces finales de Transbank sin dinero cobrado; `PARTIALLY_NULLIFIED` y `CAPTURED` siguen como `unexpected_status` porque parte del dinero puede seguir cobrada.
- `OWNERLESS_RECHECK_REASONS` (`Billing.php:46`) **no cambia**: `reversed` y `nullified` quedan fuera a propósito, así que cierran la huérfana con `account_deleted_checked`.
- `ReconcileBillingOrders::handle`: una orden se cuenta en «cerradas» solo si `! $resultado->status->awaitsGateway()` **y** no es una huérfana que sigue en la cola (`! ($resultado->user_id === null && $resultado->failure_reason === 'account_deleted')`), **y** no conserva una marca de verificación (`! str_starts_with((string) $resultado->failure_reason, 'v:')`: `confirm` y `reconcileOwnerless` devuelven `fresh()` con la marca viva, `Billing.php:239-240` y `:349-350`). Se extrae a un método privado `quedoCerrada(BillingOrder $resultado): bool` con su docblock.

**Pruebas existentes que cambian** (solo estas):
- `tests/Feature/Calify/Billing/WebpayPlusGatewayTest.php:173-174`: `'reversada' => [['status' => 'REVERSED'], 'reversed']` y `'anulada' => [['status' => 'NULLIFIED'], 'nullified']`. `'capturada'` no cambia. Se agregan al mismo dataset `'anulada parcialmente' => [['status' => 'PARTIALLY_NULLIFIED'], 'unexpected_status']`, `'reversada de otra orden' => [['status' => 'REVERSED', 'buy_order' => '01JZZZZZZZZZZZZZZZZZZZZZZZ'], 'reference_mismatch']` y `'anulada de otra sesión' => [['status' => 'NULLIFIED', 'session_id' => str_repeat('f', 40)], 'reference_mismatch']`.

**Pruebas nuevas, literales,** al final de `BillingReconcileCommandTest.php`:

```php
it('una huérfana que Transbank informa reversada o anulada se cierra para siempre en la primera consulta', function (string $estado) {
    $orden = ordenWebpay($this->tbk, $this->ana, tokenWebpay('r'), 'clave-de-prueba-0042');
    $this->travel(20)->minutes();
    BillingOrder::query()->whereKey($orden->id)->update([
        'user_id' => null,
        'status' => OrderStatus::Failed->value,
        'failure_reason' => 'account_deleted',
    ]);
    $this->tbk->alConsultar(tokenWebpay('r'), 200, respuestaWebpay($orden, ['status' => $estado]));

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 1; cerradas: 1;')
        ->assertExitCode(0);

    $orden = BillingOrder::query()->findOrFail($orden->id);
    expect($orden->status)->toBe(OrderStatus::Failed)
        ->and($orden->failure_reason)->toBe('account_deleted_checked')
        ->and(DB::table('activity_log')->where('description', 'calify.cobro_autorizado_sin_dueno')->count())->toBe(0);

    $this->travel(10)->minutes();

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 0;')
        ->assertExitCode(0);
})->with([
    'reversada' => ['REVERSED'],
    'anulada' => ['NULLIFIED'],
]);

it('una orden con dueño que Transbank informa reversada o anulada queda fallida con su motivo y sin acceso', function (string $estado, string $motivo) {
    $orden = ordenWebpay($this->tbk, $this->ana, tokenWebpay('s'), 'clave-de-prueba-0043');
    $this->travel(20)->minutes();
    $this->tbk->alConfirmar(tokenWebpay('s'), 422, ['error_message' => 'Invalid status']);
    $this->tbk->alConsultar(tokenWebpay('s'), 200, respuestaWebpay($orden, ['status' => $estado]));

    $this->artisan('calify:conciliar-cobros')->assertExitCode(0);

    $orden = BillingOrder::query()->findOrFail($orden->id);
    expect($orden->status)->toBe(OrderStatus::Failed)
        ->and($orden->failure_reason)->toBe($motivo)
        ->and(BillingSubscription::query()->count())->toBe(0);
})->with([
    'reversada' => ['REVERSED', 'reversed'],
    'anulada' => ['NULLIFIED', 'nullified'],
]);

it('una huérfana que encuentra una marca viva de otra verificación no cuenta como cerrada', function () {
    $this->fake = pasarelaDePrueba();
    $this->fake->willReturnOnStatus(GatewayVerdict::rejected());

    $huerfanas = collect(['token-primera', 'token-segunda'])->map(function (string $token, int $i) {
        $orden = ordenDeCobroDirecta($this->ana, $this->plan, [
            'gateway' => 'fake',
            'gateway_ref' => $token,
            'created_at' => now()->subMinutes(30 - $i),
        ]);
        BillingOrder::query()->whereKey($orden->id)->update([
            'user_id' => null,
            'status' => OrderStatus::Failed->value,
            'failure_reason' => 'account_deleted',
            'updated_at' => now()->subMinutes(30 - $i),
        ]);

        return $orden;
    });
    $segunda = $huerfanas[1];
    $this->fake->beforeNextVerification(function () use ($segunda): void {
        BillingOrder::query()->whereKey($segunda->id)->update(['failure_reason' => 'v:d:'.Str::ulid(now())]);
    });

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 2; cerradas: 1;')
        ->assertExitCode(0);
});

it('una huérfana que sigue en la cola tras un rechazo dudoso no cuenta como cerrada', function () {
    $this->fake = pasarelaDePrueba();

    $orden = ordenDeCobroDirecta($this->ana, $this->plan, [
        'gateway' => 'fake',
        'gateway_ref' => 'token-dudoso',
        'created_at' => now()->subMinutes(20),
    ]);
    BillingOrder::query()->whereKey($orden->id)->update([
        'user_id' => null,
        'status' => OrderStatus::Failed->value,
        'failure_reason' => 'account_deleted',
    ]);
    $this->fake->willReturnOnStatus(GatewayVerdict::rejected('unexpected_status'));

    $this->artisan('calify:conciliar-cobros')
        ->expectsOutputToContain('Órdenes revisadas: 1; cerradas: 0;')
        ->assertExitCode(0);

    expect(BillingOrder::query()->findOrFail($orden->id)->failure_reason)->toBe('account_deleted');
});
```

Si `respuestaWebpay` o `ordenWebpay` necesitan otra firma, se adapta la llamada sin cambiar lo que se afirma y se anota en `reporte.md`. Si el commit con dueño ya resuelve por la consulta sin el `alConfirmar` 422, se mantiene igual: la prueba fija el desenlace, no el camino.

**Rojo:** fallan las dos pruebas con dataset (4 casos), las dos del contador, los dos casos cambiados de `WebpayPlusGatewayTest` y los dos casos nuevos de referencia (hoy dan `unexpected_status`). `'anulada parcialmente'` pasa antes y después.

```
~/bin/carga-segura r2-5-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion_r2 tests/Feature/Calify/Billing/BillingReconcileCommandTest.php tests/Feature/Calify/Billing/WebpayPlusGatewayTest.php
```

**Verificación:**

```
~/bin/carga-segura r2-5 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion_r2 tests/Feature/Calify tests/Feature/BillingOrderResourceTest.php
```

**CHANGELOG:** una línea más en «Sin publicar» sobre `REVERSED`/`NULLIFIED`. Verificación adicional de la Tarea 5:

```
test "$(git diff 2fdfa3c -- CHANGELOG.md | command grep -E "^[+][^+]" | command grep -c -e "REVERSED")" -ge 1
```

**Commit:** `fix(cobros): reversada y anulada son rechazos definitivos y el contador de cerradas no cuenta huérfanas en cola`.

## Fuera de alcance

- En r3, el comentario sobre la reasignación de `$this->record` que pedía la Tarea 4 original: no lo piden `revision-2.md` ni las decisiones, y las guías del repo prefieren PHPDoc a comentarios en línea.

- En r3, el commit de la Tarea 5 solo trae la línea de `CHANGELOG.md`; el código de REVERSED/NULLIFIED y del contador está en `a01fb49` (el mensaje lo fijaron las decisiones del arquitecto).

- En r3, los `r2-N-pint`, `r2-N-post` y `r2-N-stan` de las Tareas 1 a 3 y el `r2-3-post` del ítem 5 de `revision-2.md`: superados por la verificación final (ver «Estado al abrir r3»).

- Nota del arquitecto (crítica 22, falso positivo; se sella con `ARQ_CRITICA_PLAN=0`): la objeción dice que `callMountedAction` no vuelve a comprobar la visibilidad. En el vendor instalado sí lo hace: `InteractsWithActions.php:483-484` limpia la caché de visibilidad y `:494` evalúa `isDisabled()`, que devuelve `true` si la acción está oculta (`vendor/filament/actions/src/Concerns/CanBeDisabled.php:24-26`). El registro se rehidrata desde la base en la petición de `callMountedAction`, así que con la orden ya `refunded` el `visible()` da falso y la acción no corre. Es lo que ya dijo la crítica 19 citando las mismas líneas. La prueba «si otro operador ya la registró…» comprueba lo correcto: acción montada, ninguna segunda traza y la orden sigue `refund_done`.
- Nota del arquitecto (crítica 20): `red-team-fuzzer --base BASE` existe (`red-team-fuzzer --help`: «--base BASE ref git contra la que se calcula el diff»); se mantiene.

- `deleteQuietly()` no dispara el `deleting` de `HasRoles` ni `LogsActivity`: las filas de `model_has_roles`/`model_has_permissions` de una cuenta borrada así quedarían huérfanas. Hoy nada en `app/` usa `deleteQuietly`; el docblock lo advierte.

- **Riesgo existente, para el informe a César:** `applyVerification` (`Billing.php:485-487`, camino `confirm`) liquida para devolución un APPROVED tardío sobre `account_deleted_checked`. Con `REVERSED`/`NULLIFIED` ahora cerrando con `account_deleted_checked` (Tarea 5), es más probable que un APPROVED viejo de un `confirm()` en vuelo deje como `refund_pending` un cobro que Transbank ya reversó. Se mantiene porque descartarlo arriesga perder un cobro real; el operador debe comprobar en Transbank antes de devolver. Decisión de César si se quiere cambiar.

- **Duración de la corrida:** con dos cupos de 50, una corrida hace hasta 100 consultas. Con Transbank caído y un timeout de 10 s, puede pasar de los 10 minutos del planificador; `withoutOverlapping` evita el solape y las corridas siguientes se saltan hasta que termine. Se acepta: el cupo de 50 para huérfanas no se baja para no volver a dejarlas sin turno. Se declara en el docblock del comando (Tarea 2).

- **Residual 5:** antes de activar Webpay, una consulta que confirme que no hay órdenes `pending` sin dueño de borrados anteriores. Va al runbook de activación y no a este carril.
- **Formato de la devolución:** número de comprobante o nota libre en la devolución. No se pide, para no abrir un campo de texto libre que podría guardar datos personales.
- **El rol que recibe `register_refund_billing_order`:** lo decide el dueño del sistema.
- **Salida de «Revisión manual»:** las órdenes `reference_mismatch` y `account_deleted_unresolved` quedan en ese filtro sin una acción para cerrarlas. Es deuda declarada: cerrarlas exige decidir el desenlace (devolver o descartar tras mirar Transbank), y esa regla de negocio la define César. Va como pendiente en el informe.
- `tools/dev/**`, `.github/**`, `composer.*` y migraciones. `failure_reason` mide 40 y los motivos nuevos caben: `account_deleted_unresolved` tiene 26 caracteres y `amount_mismatch_refunded`, 24.

## Verificación final (la registra el arquitecto)

```
~/bin/carga-segura r2-final -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh cobros_conciliacion_r2
~/bin/carga-segura r2-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
~/bin/carga-segura r2-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test
~/bin/carga-segura r2-rtf -- red-team-fuzzer --base 2fdfa3c .
~/bin/carga-segura r2-upd -- universal-pattern-detector --with-semgrep .
```

**Verificación de interfaz (la hace el arquitecto, fuera del carril del constructor):** capturas con chrome-devtools del detalle de una orden `refund_pending` con la acción visible y del modal de confirmación, en escritorio y móvil, claro y oscuro; contraste de los badges `warning`, `info`, `success`, `danger` y `gray` en la tabla y en el detalle; recorrido por teclado del modal (foco atrapado y cierre con `Esc`); y una auditoría axe (chrome-devtools o Playwright) sobre `/admin/billing-orders/{record}` de una orden `refund_pending`, con el modal abierto, en claro y oscuro, sin violaciones serias ni críticas. La suite `e2e/tests/accesibilidad.spec.ts` no incluye esa URL en `PANTALLAS`: agregarla queda como deuda. El constructor no hace este paso.

Línea base en `2fdfa3c`: 2045 passed, 0 fallos, salida 0. Es la verificación final de la r1.

## Sellado de r3 sin una quinta crítica (6-dic)

Se sella con `ARQ_CRITICA_PLAN=0`. La crítica 4 de Opus solo dejó tres objeciones, ya incorporadas: dos comprobaciones registradas del orden de la aserción, la regla de no editar el árbol sin commit y quitar el comentario en línea. Desde la crítica 2 no hubo objeciones de diseño, solo de redacción del procedimiento. El revisor de la construcción es Copilot cuenta 2 (otra casa).

PLAN_LISTO
