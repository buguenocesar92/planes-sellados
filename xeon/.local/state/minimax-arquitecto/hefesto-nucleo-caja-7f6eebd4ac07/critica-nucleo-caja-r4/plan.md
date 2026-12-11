## Datos de cliente: no

# nucleo-caja-r4: bordes del fiado, contrato de idempotencia y causante explícito de la importación

## Por qué existe este r4 (léelo primero)

dev-8a (3-dic) revisó el reporte de r2 y pidió tres cosas. r3 ya estaba en curso, así que van en este r4:
- **(a)** Los bordes del fiado mixto: todo en efectivo, todo a crédito y crédito que supera el cupo.
- **(b)** La desviación 2 de r2 (las validaciones que dependen del estado van dentro de `Idempotencia::ejecutar`) toca el contrato de idempotencia, y hay que fijarlo con tests: el reintento no vuelve a cobrar **ni a cargar**, y la misma clave con otro payload se rechaza.
- **(c)** La desviación 6 de r2 **no se acepta**. `importarCobro` audita con `causedByAnonymous()`: una operación de dinero queda sin causante, contra la regla causante = actor, que falla cerrado. La importación tiene que llevar un causante explícito: el lote de importación.

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

## Diagnóstico

- `presets/modulos/caja/src/Caja.php:462`: `importarCobro(Cobrable $destino, TipoCobro $tipo, Dinero $monto, Medio $medio, ?string $referencia, Naturaleza $naturaleza, \DateTimeInterface $ocurrioEn, string $claveIdempotencia): Cobro`.
  - Solo corre desde consola (`:464-466`).
  - Toma el actor de `ActorDeCaja` si lo hay (`:476-477`) y lo guarda en `cobrado_por`.
  - Audita con `causedByAnonymous()` (reporte de r2, desviación 6).
- `activity_log.causer_id` es `bigint` (`database/migrations/2026_06_02_124830_create_activity_log_table.php:17`): el causante necesita un **modelo persistido con clave entera**.
- Idempotencia: `presets/modulos/comun/src/Idempotencia/Idempotencia.php:64-65` lanza `ClaveIdempotenciaReutilizada` si la misma clave llega con otra huella.
  - `CobroTest.php:94` («la misma clave no cobra dos veces») cubre el reintento con el mismo payload, pero solo cuenta cobros: no prueba que no se cargue dos veces la cuenta.
  - Ningún test de caja cubre la clave reutilizada con otro payload.
- Fiado:
  - «todo a crédito» ya está en `CreditoClienteTest.php` («el fiado carga la cuenta del cliente en la misma transacción», cargo = total);
  - el rechazo por límite, con un fiado 100 % a crédito, está en «si la cuenta corriente rechaza, no queda cobro»;
  - `CuentaCorrienteFalsa` (`tests/Generador/Modulos/Caja/Fixtures/CuentaCorrienteFalsa.php`) tiene `$cargos`, `$limite` y lanza `DomainException('Límite de crédito excedido')`.
- `Dinero` expone el monto en `->clp` (`presets/modulos/comun/src/Dinero/Dinero.php:18`).
- El arquitecto no leyó el código de r3 (en curso al escribir este plan). Si r3 dejó en `CreditoClienteTest.php` un caso con el mismo nombre que uno de abajo, cambia el nombre del nuevo agregando « (r4)».

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No. El lote es un modelo de datos con su clave; no hay variación de comportamiento.

## Reglas duras para el constructor

- Antes de cada Pest: `export APP_KEY="base64:$(head -c32 /dev/urandom | base64)"`, nueva en cada corrida y solo en el entorno. PHPStan va con `env -u APP_KEY` (el motivo está en el diagnóstico de nucleo-caja-r2). No crees ni leas `.env`. Sin composer.
- Sin Docker. Pest y PHPStan por `~/bin/carga-segura <nombre> --`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo.
- Ningún test con `->throws(...)`: usa `expect(fn () => …)->toThrow(...)` (`SinThrowsDeModuloTest` lo vigila).
- `verificacion.txt` solo se anexa. Commits con `git commit --only -- <rutas>`, en español, sin atribución a IA, uno por tarea. Sin push y sin PR. Los `plan.md` no se commitean.
- Un rojo que necesite otra versión del código se hace **en el sitio** y se restaura con `trap "git checkout HEAD -- <archivo>" EXIT`. Nunca en un worktree temporal.

## Tarea 1: bordes del fiado (a) y contrato de idempotencia (b), solo tests

Agrega al final de `tests/Generador/Modulos/Caja/CreditoClienteTest.php`:

```php
it('un pago todo en efectivo con cliente no carga nada a la cuenta', function () {
    $cc = new CuentaCorrienteFalsa;
    app()->instance(CuentaCorriente::class, $cc);
    $caja = app(Caja::class);
    $caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    $caja->cobrar(new SolicitudDeCobro(
        destino: CobrableDePrueba::create(['total' => 1000]), monto: Dinero::clp(1000),
        pagos: [new PagoSolicitado(Medio::Efectivo, Dinero::clp(1000))],
        claveIdempotencia: 'ef1', caja: 'caja-1', clienteId: 'CLI-1',
    ));
    expect($cc->cargos)->toBe([])
        ->and($caja->esperado($caja->sesionAbierta('caja-1'))->clp)->toBe(1000);
});

it('un pago mixto cuyo crédito supera el cupo se rechaza entero, sin efectos parciales', function () {
    $cc = new CuentaCorrienteFalsa;
    $cc->limite = 500;
    app()->instance(CuentaCorriente::class, $cc);
    $caja = app(Caja::class);
    $caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
    expect(fn () => $caja->cobrar(new SolicitudDeCobro(
        destino: CobrableDePrueba::create(['total' => 1000]), monto: Dinero::clp(1000),
        pagos: [
            new PagoSolicitado(Medio::Efectivo, Dinero::clp(300)),
            new PagoSolicitado(Medio::CreditoCliente, Dinero::clp(700), 'fiado'),
        ],
        claveIdempotencia: 'mx-cupo', caja: 'caja-1', clienteId: 'CLI-1',
    )))->toThrow(DomainException::class, 'Límite de crédito excedido');
    expect(DB::table('caj_cobros')->count())->toBe(0)
        ->and($cc->cargos)->toBe([])
        ->and(DB::table('com_solicitudes')->where('clave', 'caja.cobrar:mx-cupo')->count())->toBe(0)
        ->and($caja->esperado($caja->sesionAbierta('caja-1'))->clp)->toBe(0);
});

it('el reintento de un fiado con la misma clave y el mismo payload no vuelve a cobrar ni a cargar', function () {
    $cc = new CuentaCorrienteFalsa;
    app()->instance(CuentaCorriente::class, $cc);
    $d = CobrableDePrueba::create(['total' => 4000]);
    $a = app(Caja::class)->cobrar(fiado($d, 4000, 'f-rep'));
    $b = app(Caja::class)->cobrar(fiado($d, 4000, 'f-rep'));
    expect($b->cobros[0]->id)->toBe($a->cobros[0]->id)
        ->and(DB::table('caj_cobros')->count())->toBe(1)
        ->and($cc->cargos)->toBe([['CLI-1', 4000, $a->cobros[0]->id]]);
});

it('la misma clave con otro payload se rechaza y no cobra ni carga', function () {
    $cc = new CuentaCorrienteFalsa;
    app()->instance(CuentaCorriente::class, $cc);
    $d = CobrableDePrueba::create(['total' => 4000]);
    app(Caja::class)->cobrar(fiado($d, 1000, 'f-otra'));
    expect(fn () => app(Caja::class)->cobrar(fiado($d, 2000, 'f-otra')))
        ->toThrow(\Hefesto\Modulos\Comun\Idempotencia\ClaveIdempotenciaReutilizada::class);
    expect(DB::table('caj_cobros')->count())->toBe(1)
        ->and($cc->cargos)->toHaveCount(1);
});
```

- El caso «todo a crédito» ya existe (ver el diagnóstico); no lo dupliques.
- Si `ClaveIdempotenciaReutilizada` vive en otro namespace, usa el real (`grep -rn "class ClaveIdempotenciaReutilizada" presets/modulos/comun/src`) y dilo en el commit.
- Si la segunda aserción del caso del cupo falla porque `com_solicitudes` guardó la solicitud fallida, **no cambies la aserción**: escribe bloqueo.md. Sería un defecto de idempotencia, porque la transacción debe revertir todo.

Estos tests documentan un comportamiento que ya debería existir, así que no hay rojo de implementación. El rojo de control es **en el sitio**: quita temporalmente la comprobación de huella de `Idempotencia` y restáurala con `trap`.

```bash
bash $S/verificar.sh nucleo-caja-r4 1 --rojo 'bash -c '"'"'trap "git checkout HEAD -- presets/modulos/comun/src/Idempotencia/Idempotencia.php" EXIT; sed -i "s/if (\$existente->huella !== \$huella) {/if (false) {/" presets/modulos/comun/src/Idempotencia/Idempotencia.php && grep -q "if (false) {" presets/modulos/comun/src/Idempotencia/Idempotencia.php && DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r4-rojo1 -- ./vendor/bin/pest tests/Generador/Modulos/Caja/CreditoClienteTest.php --fail-on-skipped --fail-on-incomplete'"'"''
bash $S/verificar.sh nucleo-caja-r4 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r4-verde1 -- ./vendor/bin/pest tests/Generador/Modulos/Caja/CreditoClienteTest.php tests/Generador/Modulos/Caja/CobroTest.php tests/Generador/Modulos/Caja/SinThrowsDeModuloTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r4 1 './vendor/bin/pint --test tests/Generador/Modulos/Caja'
```

Criterios de aceptación:
- El rojo sale distinto de 0 por «la misma clave con otro payload…».
- El verde sale con 0, sin saltos.
- `Idempotencia.php` queda como en HEAD.

Commit: `test(caja): bordes del fiado mixto y contrato de idempotencia del cobro a crédito`.

## Tarea 2: la importación lleva como causante su lote (c), con tenant y autorización propia

**Archivos:**
- Migración nueva `presets/modulos/caja/database/migrations/0004_create_caj_lotes_importacion_table.php`:
  - `id()` (bigint autoincremental, para que quepa en `causer_id`);
  - `string tenant_id 64` con **índice**;
  - `string origen 64` (por ejemplo `'csv'` o `'odoo'`);
  - `string descripcion 191 nullable`;
  - `string creado_por 64` (el actorId que lo creó);
  - timestamps.
- Habilidad nueva `'caja.importar'` en `Habilidades::TODAS` (`presets/modulos/caja/src/Habilidades.php`). Queda declarada en el Gate como las demás y `DenegarTodo` la niega.
- Modelo `presets/modulos/caja/src/Models/LoteDeImportacion.php`: `PerteneceATenant` (el trait de `comun`, que desde comun r2 cubre `creating` y `updating` y lanza `TenantInmutable` si cambia el `tenant_id`), tabla `caj_lotes_importacion`, sin `$fillable` público para `tenant_id` ni `creado_por`.
- `Caja::crearLote(string $origen, ?string $descripcion = null): LoteDeImportacion`: la **única** vía soportada para crear un lote.
  - Primero `$actor = autorizar('caja.importar', null)`, que es la autorización propia de importar, sobre el `ActorDeCaja`. Si se deniega: `AuthorizationException` y no se escribe nada. Sin actor: `ActorDeCajaNoDisponible`.
  - Guarda `creado_por = $actor` y audita `caja.lote` con `causedBy` del causante del actor.
  - El README dice que crear `LoteDeImportacion` directamente con Eloquent salta la autorización y que no se hace.
- `Caja::importarCobro`: nuevo **primer** parámetro `LoteDeImportacion $lote`. La firma queda `importarCobro(LoteDeImportacion $lote, Cobrable $destino, TipoCobro $tipo, Dinero $monto, Medio $medio, ?string $referencia, Naturaleza $naturaleza, \DateTimeInterface $ocurrioEn, string $claveIdempotencia): Cobro`.
  - Tras el chequeo de consola y **antes** de escribir, revalida el lote **en la base y bajo el scope del tenant actual**: `LoteDeImportacion::query()->whereKey($lote->getKey())->exists()`. Si no existe (sin persistir, borrado o de **otro tenant**), lanza `\LogicException('El lote de importación no existe')`. El mensaje es el mismo en los tres casos, para no revelar si existe en otro tenant.
  - No se confía en `$lote->exists` ni en el `tenant_id` de la instancia recibida: es el IDOR que tuvo `comun`.
  - `cobrado_por` = `'importacion:'.$lote->getKey()`. Ya **no** lee `ActorDeCaja`.
  - La huella de idempotencia agrega `'lote' => (string) $lote->getKey()`.
  - Auditoría: `activity()->causedBy($lote)`. **Se elimina** `causedByAnonymous()`.
- `README.md` de caja: la sección de importación explica el lote (causante, tenant y habilidad `caja.importar`) y la firma nueva.
- Ajusta las 3 llamadas existentes a `importarCobro` en `tests/Generador/Modulos/Caja/CuadraturaTest.php` (líneas ~108, ~144 y ~155) para pasar `app(Caja::class)->crearLote('csv')`, creado en el test: el `AutorizaGrabadora` permisivo de `preparar()` concede `caja.importar`. Las aserciones no cambian.
- `EsqueletoTest` ya recorre `Habilidades::TODAS`, así que cubre la habilidad nueva sin cambios.

Test nuevo, `tests/Generador/Modulos/Caja/ImportacionConCausanteTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Caja\Caja;
use Hefesto\Modulos\Caja\Contratos\AutorizaCaja;
use Hefesto\Modulos\Caja\Enums\Medio;
use Hefesto\Modulos\Caja\Enums\Naturaleza;
use Hefesto\Modulos\Caja\Enums\TipoCobro;
use Hefesto\Modulos\Caja\Models\LoteDeImportacion;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Hefesto\Modulos\Comun\Tenancy\TenantInmutable;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Caja\Arranque;
use Tests\Generador\Modulos\Caja\Fixtures\CobrableDePrueba;
use Tests\Generador\Modulos\Comun\Arranque as Comun;

beforeEach(function () {
    Arranque::preparar();
    Comun::conTenant('A');
    Arranque::conUsuario(); // hay usuario web (id 1): el causante del cobro importado no puede ser él
});

function importarDePrueba(LoteDeImportacion $lote, string $clave, int $monto = 7000): \Hefesto\Modulos\Caja\Models\Cobro
{
    return app(Caja::class)->importarCobro($lote, CobrableDePrueba::create(['total' => 9000]), TipoCobro::Abono,
        Dinero::clp($monto), Medio::Desconocido, null, Naturaleza::Ingreso, now()->subYear(), $clave);
}

it('el cobro importado tiene como causante su lote, nunca null ni el usuario web', function () {
    $lote = app(Caja::class)->crearLote('csv');
    $c = importarDePrueba($lote, 'imp-lote-1');
    $fila = DB::table('activity_log')->where('description', 'like', 'caja.%')->where('causer_type', $lote->getMorphClass())->latest('id')->first();
    expect($c->cobrado_por)->toBe('importacion:'.$lote->getKey())
        ->and($fila)->not->toBeNull()
        ->and((string) $fila->causer_id)->toBe((string) $lote->getKey())
        ->and(DB::table('activity_log')->where('description', 'like', 'caja.%')->whereNull('causer_id')->count())->toBe(0);
});

it('sin lote persistido la importación falla cerrada y no escribe nada', function () {
    $lote = new LoteDeImportacion;
    expect(fn () => importarDePrueba($lote, 'imp-lote-2'))->toThrow(LogicException::class, 'El lote de importación no existe');
    expect(DB::table('caj_cobros')->count())->toBe(0);
});

it('un lote de otro tenant no sirve para importar: falla cerrado sin escribir (IDOR)', function () {
    Comun::conTenant('B');
    $deB = app(Caja::class)->crearLote('csv');
    Comun::conTenant('A');
    expect(fn () => importarDePrueba($deB, 'imp-idor'))->toThrow(LogicException::class, 'El lote de importación no existe');
    expect(DB::table('caj_cobros')->count())->toBe(0);
});

it('el tenant de un lote no se puede cambiar', function () {
    $lote = app(Caja::class)->crearLote('csv');
    $lote->forceFill(['tenant_id' => 'B']);
    expect(fn () => $lote->save())->toThrow(TenantInmutable::class);
});

it('un cajero sin el permiso de importar no puede crear un lote, y sin lote no hay importación', function () {
    app()->instance(AutorizaCaja::class, new class implements AutorizaCaja {
        public function puede(string $actorId, string $habilidad, ?string $cajaId = null): bool { return $habilidad !== 'caja.importar'; }
    });
    expect(fn () => app(Caja::class)->crearLote('csv'))->toThrow(AuthorizationException::class);
    expect(DB::table('caj_lotes_importacion')->count())->toBe(0)
        ->and(fn () => importarDePrueba(new LoteDeImportacion, 'imp-sin-permiso'))->toThrow(LogicException::class);
    expect(DB::table('caj_cobros')->count())->toBe(0);
});

it('crear un lote guarda quién lo creó y queda en el tenant actual', function () {
    $lote = app(Caja::class)->crearLote('odoo', 'migración inicial');
    expect($lote->creado_por)->toBe('1')->and($lote->tenant_id)->toBe('A');
});
```

Test de arquitectura nuevo, `tests/Generador/Modulos/Caja/LoteSoloDesdeCajaTest.php` (dev-8a, 3-dic). No impide en tiempo de ejecución que se cree un lote con Eloquent directo, pero ningún PR lo cuela sin que se vea:

```php
<?php

declare(strict_types=1);

function lotesCreadosFueraDeCaja(array $raices): array
{
    $patron = '/LoteDeImportacion::(create|forceCreate|firstOrCreate|updateOrCreate|query\(\)\s*->\s*(create|forceCreate|insert))\b|new\s+[^\s;(]*LoteDeImportacion\b/';
    $hallados = [];
    foreach ($raices as $raiz) {
        if (! is_dir($raiz)) {
            continue;
        }
        $it = new RecursiveIteratorIterator(new RecursiveDirectoryIterator($raiz, FilesystemIterator::SKIP_DOTS));
        foreach ($it as $f) {
            $ruta = (string) $f;
            if (! str_ends_with($ruta, '.php') || $ruta === base_path('presets/modulos/caja/src/Caja.php')) {
                continue;
            }
            if (preg_match($patron, (string) file_get_contents($ruta)) === 1) {
                $hallados[] = str_replace(base_path().'/', '', $ruta);
            }
        }
    }
    sort($hallados);

    return $hallados;
}

it('un LoteDeImportacion solo se crea en Caja::crearLote (fuera de los tests)', function () {
    expect(lotesCreadosFueraDeCaja([base_path('presets'), base_path('app'), base_path('packages')]))->toBe([]);
});

it('la guarda detecta una creación directa del lote', function () {
    $dir = sys_get_temp_dir().'/guarda-lote-'.bin2hex(random_bytes(4));
    mkdir($dir);
    file_put_contents($dir.'/Malo.php', '<?php $l = \\Hefesto\\Modulos\\Caja\\Models\\LoteDeImportacion::create([]);');
    file_put_contents($dir.'/Malo2.php', '<?php $l = new LoteDeImportacion;');
    try {
        expect(lotesCreadosFueraDeCaja([$dir]))->toHaveCount(2);
    } finally {
        array_map('unlink', glob($dir.'/*.php') ?: []);
        rmdir($dir);
    }
});
```

El segundo caso prueba que la expresión regular sí detecta. El arquitecto la probó: detecta `::create`, `new` con y sin namespace, y `query()->create`/`forceCreate`; no marca `query()->whereKey()` ni un parámetro tipado. Si `str_replace(base_path()...)` deja la ruta absoluta en el temporal, no importa: el caso solo cuenta. El README de caja menciona esta guarda.

Si `TenantInmutable` vive en otro namespace de `comun`, usa el real (`grep -rn "class TenantInmutable" presets/modulos/comun/src`) y dilo en el commit.

Verificación:

```bash
bash $S/verificar.sh nucleo-caja-r4 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r4-rojo2 -- ./vendor/bin/pest tests/Generador/Modulos/Caja/ImportacionConCausanteTest.php tests/Generador/Modulos/Caja/LoteSoloDesdeCajaTest.php --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r4 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caja-r4-verde2 -- ./vendor/bin/pest tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh nucleo-caja-r4 2 'env -u APP_KEY ~/bin/carga-segura caja-r4-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash $S/verificar.sh nucleo-caja-r4 2 './vendor/bin/pint --test presets/modulos/caja tests/Generador/Modulos/Caja'
bash $S/verificar.sh nucleo-caja-r4 2 'bash -c "! grep -rn causedByAnonymous presets/modulos/caja/src"'
```

Criterios de aceptación:
- El rojo se toma con el test escrito, antes de crear el modelo y `crearLote`, y falla por clase o método inexistente o por las aserciones. No por un error de arranque ajeno.
- El verde de **toda** la carpeta de caja sale con 0, sin saltos.
- PHPStan da OK.
- No queda `causedByAnonymous` en caja.

Commit: `fix(caja): la importación lleva como causante un lote propio del tenant, creado con el permiso caja.importar`.

## Verificación final

- `bash $S/verificar.sh nucleo-caja-r4 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh nucleo-caja-r4 final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh nucleo-caja-r4 final 'test -z "$(git status --short)"'`

## Revisión

Zona sensible (dinero, causante, idempotencia, migración nueva `caj_lotes_importacion` con tenant). Queda PROVISIONAL hasta la confirmación cruzada. No se lanza `revisar` mientras Actions siga bloqueado.

## Fuera de alcance

- Un comando o job de importación que cree lotes: es de cada vertical. Caja solo exige el lote.
- Cambiar `Idempotencia` de `comun`: solo se modifica temporalmente en el rojo de la Tarea 1, y se restaura.
- Las demás desviaciones de r2 (2, 3, 4, 5, 7, 8 y 9). La 2 y la 3 quedan fijadas con tests por r3 y este r4.

PLAN_LISTO
