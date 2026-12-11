## Datos de cliente: no

# caja-anular-misma-caja: un cobro se anula solo desde la caja en que se hizo

## Diagnóstico (léelo primero)

Hallazgo de dev-5e, confirmado por dev-8e en `origin/develop` (viene de #226). `Caja::anularCobro` (`presets/modulos/caja/src/Caja.php:390-459`):
- autoriza `caja.anular_cobro` contra el `$caja` que pasa quien llama (`:391`);
- imputa la anulación en efectivo a `sesionAbierta($caja)` (`:409-411`);
- **nunca compara `$caja` con la caja del cobro.**

Quien tiene `caja.anular_cobro` sobre la caja A puede anular un cobro en efectivo de la caja B del mismo tenant, y la reversa cae en la sesión de A. A recibe un egreso fantasma y B sigue contando el ingreso. No cruza tenants, y la autorización por omisión es `DenegarTodo`.

Lo mismo pasa con otros medios y orígenes:
- **Tarjeta, transferencia y crédito cobrados en una caja:** el cruce de autorización es el mismo. Con permiso sobre A se anula un cobro hecho en B. Hoy no hay forma de saber en qué caja se hizo un cobro sin efectivo: `caj_cobros` no guarda la caja (`database/migrations/0002_create_caj_cobros_table.php:14-36`), y `sesion_caja_id` queda nulo cuando la solicitud no tiene efectivo (`Caja.php:719-737`).
- **Reembolsos (`reembolsar`, `:314`):** no apuntan a un cobro. Sacan efectivo de la caja donde se hacen, y ese egreso es real en esa caja, así que no hay fantasma. Lo que sí se agrega es guardar la caja, para que **anular** un reembolso quede sujeto a la misma regla.
- **Cobros importados** (`importarCobro`, origen `importacion`): no tienen caja ni sesión. Se siguen anulando como hoy.
- **Cobros sin caja** (por ejemplo, un fiado o una transferencia cobrados sin `caja`): se siguen anulando como hoy.
- **Efectivo fuera de cuadratura** (destinos de `caja.efectivo_sin_sesion`, `Caja.php:725-727`): el cobro no entra al `esperado` de ninguna sesión, pero hoy su anulación exige una sesión abierta de `$caja`, cae en ella y queda con `fuera_de_cuadratura=false` (`:409-414`, `:435`). Es el mismo egreso fantasma, por otra vía.

**Corrección.**
1. `caj_cobros` gana la columna `caja` (nullable), con una migración nueva. Se llena con la caja de la solicitud en `cobrar`, con la de `reembolsar` y con el `$caja` de `anularCobro`, y queda nula en `importarCobro`.
2. «La caja del cobro» es su columna `caja`. Si está vacía y el cobro tiene sesión, es la caja de esa sesión (cobros escritos antes de la columna). Si no tiene ninguna de las dos, el cobro no tiene caja.
3. `anularCobro` lanza `CobroDeOtraCaja` (nueva) si el cobro tiene caja y `$caja` es distinto, nulo incluido. Lo comprueba dentro de la transacción idempotente, antes de cualquier escritura. Como la transacción se revierte, la clave queda libre y se puede usar desde la caja correcta.
4. La anulación **hereda la cuadratura del cobro**: si `$cobro->fuera_de_cuadratura`, la anulación va sin sesión (`sesion_caja_id` nulo), con `fuera_de_cuadratura=true` y sin exigir sesión abierta. Si no, sigue la regla de la sesión abierta de la misma caja.
5. **Decisión: sesión del cobro ya cerrada.** Se puede anular. La reversa en efectivo va a la sesión **abierta de la misma caja**, porque el dinero sale hoy de ese cajón; si esa caja no tiene sesión abierta, `CajaNoAbierta`, como hoy. **Nunca** va a otra caja. Queda documentado en el docblock de `anularCobro` y en el README del módulo.

Si `verificacion.txt` tiene un bloque `VERIFICAR inicio` sin su fin, NO lo toques: escribe `bloqueo.md` con la línea y PARA.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No: es una comprobación de precondición y una columna.

## Reglas duras para el constructor (zona sensible: dinero y autorización. Construye **Codex** por la opción B: escribe solo código, en `workspace-write`; el script corre los `verificar.sh` y commitea. Revisa Opus, no Codex)

- Tocas solo las rutas de cada tarea.
- `S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (ruta absoluta; no la cambies).
- Sin Docker y sin composer. Pest por `~/bin/carga-segura`, sin subir `CARGA_MAX_*` y sin envolverte a ti mismo. No crees ni leas `.env`.
- `verificacion.txt` y su espejo **solo se anexan**. Si un comando no da el resultado esperado, escribe bloqueo.md con la salida y PARA.
- El commit lo hace el script con `git -c core.fsmonitor=false commit --only -- <rutas>`, en español y sin atribución a IA. El pre-commit del repo corre Pint y PHPStan de lo staged. Nada de `core.hooksPath=/dev/null`, `--no-verify` ni `SKIP=`. Sin push y sin PR.
- El script exporta una `APP_KEY` nueva antes de cada comando. PHPStan corre con `env -u APP_KEY` a propósito.
- Tipos: PHPStan nivel 8, siempre **completo** (sin rutas: con rutas, los patrones de `ignoreErrors` que no aplican se reportan como error). No declares `?tipo` si el método nunca devuelve null. `value()` de Eloquent devuelve `mixed`: compruébalo con `is_string` antes de devolverlo.

## Paso 0 (antes de escribir nada)

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh caja-anular-misma-caja 1 'test "$(git config --get core.hooksPath)" = .githooks && test -x .githooks/pre-commit && test -n "${APP_KEY:-}" && test -z "$(git status --short)" && git merge-base --is-ancestor becb2533 HEAD'
```

Tiene que salir con 0. Si no, bloqueo.md y PARA.

## Tarea 1: cada cobro guarda la caja en que se hizo

Rutas: `presets/modulos/caja/database/migrations/0005_add_caja_to_caj_cobros_table.php` (nuevo), `presets/modulos/caja/src/Models/Cobro.php`, `presets/modulos/caja/src/Caja.php`, `tests/Generador/Modulos/Caja/CajaDelCobroTest.php` (nuevo).

**Tests (primero; no toques `presets/` todavía).** Crea `tests/Generador/Modulos/Caja/CajaDelCobroTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Caja\Caja;
use Hefesto\Modulos\Caja\Enums\Medio;
use Hefesto\Modulos\Caja\Enums\Naturaleza;
use Hefesto\Modulos\Caja\Enums\TipoCobro;
use Hefesto\Modulos\Caja\Solicitudes\PagoSolicitado;
use Hefesto\Modulos\Caja\Solicitudes\SolicitudDeCobro;
use Hefesto\Modulos\Caja\Solicitudes\SolicitudDeReembolso;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Tests\Generador\Modulos\Caja\Arranque;
use Tests\Generador\Modulos\Caja\Fixtures\CobrableDePrueba;
use Tests\Generador\Modulos\Comun\Arranque as Comun;

beforeEach(function () {
    Arranque::preparar();
    Comun::conTenant('A');
    Arranque::conUsuario();
    $this->caja = app(Caja::class);
    $this->caja->abrirSesion('caja-1', Dinero::clp(0), 'a1');
});

it('un cobro, un reembolso y una anulacion guardan la caja en que se hicieron', function () {
    $d = CobrableDePrueba::create(['total' => 1000]);
    $efectivo = $this->caja->cobrar(new SolicitudDeCobro(destino: $d, monto: Dinero::clp(600),
        pagos: [new PagoSolicitado(Medio::Efectivo, Dinero::clp(600))], claveIdempotencia: 'v1', caja: 'caja-1'))->cobros[0];
    $tarjeta = $this->caja->cobrar(new SolicitudDeCobro(destino: $d, monto: Dinero::clp(400),
        pagos: [new PagoSolicitado(Medio::TarjetaExterna, Dinero::clp(400), 'REF')], claveIdempotencia: 'v2', caja: 'caja-1'))->cobros[0];
    $reembolso = $this->caja->reembolsar(new SolicitudDeReembolso($d, Dinero::clp(100), Medio::Efectivo, null, 'devolución', 'r1', 'caja-1'));
    $anulacion = $this->caja->anularCobro($tarjeta, 'error', 'x1', 'caja-1');

    expect(array_map(fn ($c) => $c->fresh()->caja, [$efectivo, $tarjeta, $reembolso, $anulacion]))
        ->toBe(['caja-1', 'caja-1', 'caja-1', 'caja-1']);
});

it('un cobro importado o cobrado sin caja la deja nula', function () {
    $lote = $this->caja->crearLote('csv');
    $importado = $this->caja->importarCobro($lote, CobrableDePrueba::create(['total' => 300]), TipoCobro::Abono, Dinero::clp(300),
        Medio::Desconocido, null, Naturaleza::Ingreso, now()->subYear(), 'imp-1');
    $sinCaja = $this->caja->cobrar(new SolicitudDeCobro(destino: CobrableDePrueba::create(['total' => 400]), monto: Dinero::clp(400),
        pagos: [new PagoSolicitado(Medio::Transferencia, Dinero::clp(400), 'REF')], claveIdempotencia: 'v3'))->cobros[0];

    expect($importado->fresh()->caja)->toBeNull()
        ->and($sinCaja->fresh()->caja)->toBeNull();
});
```

**Implementación.**
- `0005_add_caja_to_caj_cobros_table.php`: migración anónima con el estilo de `0004`. `up` agrega a `caj_cobros` `$table->string('caja', 64)->nullable();`, con el largo de `caj_sesiones.caja`. `down` la quita. Lleva un comentario: la caja en que se hizo el cobro; es nula en los importados y en los cobrados sin caja.
- `Cobro`: `@property string|null $caja` en el docblock, después de `sesion_caja_id`.
- `Caja`: agrega `'caja' => $s->caja` al `forceFill` de `cobrar` (cada cobro de la solicitud) y al de `reembolsar`, `'caja' => $caja` al de `anularCobro` y `'caja' => null` al de `importarCobro`. No cambies nada más.

Verificación:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh caja-anular-misma-caja 1 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- presets/modulos/caja)" || { echo "presets/modulos/caja tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caam-rojo1 -- ./vendor/bin/pest tests/Generador/Modulos/Caja/CajaDelCobroTest.php --filter "guardan la caja en que se hicieron" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +1 failed(, [0-9]+ warnings?)? \(" "$o.l" && grep -qE "FAILED +Tests.Generador.Modulos.Caja.CajaDelCobroTest > it un cobro, un reembolso y una anulacion guardan la caja en que se hicieron" "$o.l" && grep -qF "Failed asserting that two arrays are identical." "$o.l" && ! grep -qE "(ParseError|Call to undefined|SQLSTATE|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh caja-anular-misma-caja 1 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caam-verde1 -- ./vendor/bin/pest tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh caja-anular-misma-caja 1 './vendor/bin/pint --test presets/modulos/caja tests/Generador/Modulos/Caja/CajaDelCobroTest.php'
bash $S/verificar.sh caja-anular-misma-caja 1 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
```

Criterios de aceptación:
- **Rojo** (test escrito, `presets/modulos/caja` sin tocar ni archivos nuevos): 1 fallo, por nombre. Hoy el modelo no tiene `caja` y el arreglo sale con cuatro `null` («two arrays are identical»). «un cobro importado o cobrado sin caja la deja nula» pasa ya en HEAD: es la guarda y no está en el filtro.
- **Verde:** toda la suite de caja sale con 0, sin `failed`, `skipped` ni `incomplete`.
- **Pint y PHPStan:** salen con 0.

Commit: `feat(caja): cada cobro guarda la caja en que se hizo`

## Tarea 2: un cobro se anula solo desde su caja

Rutas: `presets/modulos/caja/src/Caja.php`, `presets/modulos/caja/src/Excepciones/CobroDeOtraCaja.php` (nuevo), `presets/modulos/caja/README.md`, `tests/Generador/Modulos/Caja/AnularMismaCajaTest.php` (nuevo).

**Tests (primero; no toques `presets/` todavía).** Crea `tests/Generador/Modulos/Caja/AnularMismaCajaTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Caja\Caja;
use Hefesto\Modulos\Caja\Enums\Medio;
use Hefesto\Modulos\Caja\Enums\Naturaleza;
use Hefesto\Modulos\Caja\Enums\TipoCobro;
use Hefesto\Modulos\Caja\Excepciones\CobroDeOtraCaja;
use Hefesto\Modulos\Caja\Models\Cobro;
use Hefesto\Modulos\Caja\Solicitudes\PagoSolicitado;
use Hefesto\Modulos\Caja\Solicitudes\SolicitudDeCobro;
use Hefesto\Modulos\Comun\Dinero\Dinero;
use Illuminate\Support\Facades\DB;
use Tests\Generador\Modulos\Caja\Arranque;
use Tests\Generador\Modulos\Caja\Fixtures\CobrableDePrueba;
use Tests\Generador\Modulos\Comun\Arranque as Comun;

beforeEach(function () {
    Arranque::preparar();
    Comun::conTenant('A');
    Arranque::conUsuario();
    $this->caja = app(Caja::class);
    $this->s1 = $this->caja->abrirSesion('caja-1', Dinero::clp(1000), 'a1');
    $this->s2 = $this->caja->abrirSesion('caja-2', Dinero::clp(2000), 'a2');
});

function cobroEnCaja(string $caja, Medio $medio, int $monto, string $clave): Cobro
{
    return app(Caja::class)->cobrar(new SolicitudDeCobro(destino: CobrableDePrueba::create(['total' => $monto]), monto: Dinero::clp($monto),
        pagos: [new PagoSolicitado($medio, Dinero::clp($monto), $medio === Medio::Efectivo ? null : 'REF')],
        claveIdempotencia: $clave, caja: $caja))->cobros[0];
}

/**
 * @return list<int>
 */
function conteosDeEscrituraDeCaja(): array
{
    return [DB::table('caj_cobros')->count(), DB::table('activity_log')->count(), DB::table('com_solicitudes')->count()];
}

it('anular desde otra caja un cobro en efectivo lanza CobroDeOtraCaja y no escribe nada', function () {
    $c = cobroEnCaja('caja-1', Medio::Efectivo, 500, 'v1');
    $antes = conteosDeEscrituraDeCaja();
    expect(fn () => $this->caja->anularCobro($c, 'error', 'x1', 'caja-2'))->toThrow(CobroDeOtraCaja::class);
    expect(conteosDeEscrituraDeCaja())->toBe($antes)
        ->and($this->caja->esperado($this->s1)->clp)->toBe(1500)
        ->and($this->caja->esperado($this->s2)->clp)->toBe(2000);
});

it('anular desde otra caja o sin caja un cobro con tarjeta tambien se rechaza', function () {
    $c = cobroEnCaja('caja-1', Medio::TarjetaExterna, 700, 'v1');
    $antes = conteosDeEscrituraDeCaja();
    expect(fn () => $this->caja->anularCobro($c, 'error', 'x1', 'caja-2'))->toThrow(CobroDeOtraCaja::class)
        ->and(fn () => $this->caja->anularCobro($c, 'error', 'x2'))->toThrow(CobroDeOtraCaja::class);
    expect(conteosDeEscrituraDeCaja())->toBe($antes);
});

it('tras el rechazo la misma clave sirve desde la caja correcta', function () {
    $c = cobroEnCaja('caja-1', Medio::Efectivo, 500, 'v1');
    expect(fn () => $this->caja->anularCobro($c, 'error', 'x1', 'caja-2'))->toThrow(CobroDeOtraCaja::class);
    $anulacion = $this->caja->anularCobro($c, 'error', 'x1', 'caja-1');
    expect($anulacion->sesion_caja_id)->toBe($this->s1->id)
        ->and($anulacion->caja)->toBe('caja-1')
        ->and($this->caja->anularCobro($c, 'error', 'x1', 'caja-1')->id)->toBe($anulacion->id)
        ->and($this->caja->esperado($this->s1)->clp)->toBe(1000)
        ->and($this->caja->esperado($this->s2)->clp)->toBe(2000);
});

it('con la sesion del cobro cerrada la anulacion va a la sesion abierta de la misma caja y nunca a otra', function () {
    $c = cobroEnCaja('caja-1', Medio::Efectivo, 500, 'v1');
    $this->caja->cerrarSesion('caja-1', Dinero::clp(1500), 'c1');
    $nueva = $this->caja->abrirSesion('caja-1', Dinero::clp(3000), 'a3');
    expect(fn () => $this->caja->anularCobro($c, 'error', 'x1', 'caja-2'))->toThrow(CobroDeOtraCaja::class);
    $anulacion = $this->caja->anularCobro($c, 'error', 'x2', 'caja-1');
    expect($anulacion->sesion_caja_id)->toBe($nueva->id)
        ->and($this->caja->esperado($nueva)->clp)->toBe(2500)
        ->and($this->caja->esperado($this->s2)->clp)->toBe(2000);
});

it('un cobro sin caja propia se anula como antes', function () {
    $lote = $this->caja->crearLote('csv');
    $importado = $this->caja->importarCobro($lote, CobrableDePrueba::create(['total' => 300]), TipoCobro::Abono, Dinero::clp(300),
        Medio::Desconocido, null, Naturaleza::Ingreso, now()->subYear(), 'imp-1');
    $sinCaja = $this->caja->cobrar(new SolicitudDeCobro(destino: CobrableDePrueba::create(['total' => 400]), monto: Dinero::clp(400),
        pagos: [new PagoSolicitado(Medio::Transferencia, Dinero::clp(400), 'REF')], claveIdempotencia: 'v2'))->cobros[0];
    expect($this->caja->anularCobro($importado, 'error', 'x1', 'caja-2')->cobro_anulado_id)->toBe($importado->id)
        ->and($this->caja->anularCobro($sinCaja, 'error', 'x2')->cobro_anulado_id)->toBe($sinCaja->id);
});

it('la anulacion de un cobro en efectivo fuera de cuadratura queda fuera de cuadratura', function () {
    config(['caja.efectivo_sin_sesion' => [CobrableDePrueba::class]]);
    $c = cobroEnCaja('caja-1', Medio::Efectivo, 500, 'v1');
    expect($c->sesion_caja_id)->toBeNull()->and($c->fuera_de_cuadratura)->toBeTrue();
    $anulacion = $this->caja->anularCobro($c, 'error', 'x1', 'caja-1');
    expect($anulacion->sesion_caja_id)->toBeNull()
        ->and($anulacion->fuera_de_cuadratura)->toBeTrue()
        ->and($this->caja->esperado($this->s1)->clp)->toBe(1000)
        ->and($this->caja->esperado($this->s2)->clp)->toBe(2000);
});

it('un cobro sin columna caja usa la caja de su sesion', function () {
    $c = cobroEnCaja('caja-1', Medio::Efectivo, 500, 'v1');
    DB::table('caj_cobros')->where('id', $c->id)->update(['caja' => null]);
    expect(fn () => $this->caja->anularCobro($c, 'error', 'x1', 'caja-2'))->toThrow(CobroDeOtraCaja::class);
    expect($this->caja->anularCobro($c, 'error', 'x2', 'caja-1')->sesion_caja_id)->toBe($this->s1->id);
});
```

**Implementación.**
- `presets/modulos/caja/src/Excepciones/CobroDeOtraCaja.php`: `final class CobroDeOtraCaja extends \DomainException`, con el constructor de `CobroYaAnulado` y el mensaje por omisión `'El cobro se anula desde la caja en que se hizo'`.
- `Caja`:
  - `private function cajaDelCobro(Cobro $cobro): ?string`: devuelve `$cobro->caja` si no es nula ni vacía. Si no, y el cobro tiene `sesion_caja_id`, devuelve la `caja` de esa sesión (`SesionCaja::query()->whereKey(...)->value('caja')`, comprobada con `is_string`). Si no, `null`.
  - En `anularCobro`, la sesión: si `$cobro->fuera_de_cuadratura`, `$sesion = null` y la anulación lleva `'fuera_de_cuadratura' => true` (sin exigir sesión abierta); si no, la lógica actual (efectivo de origen caja → `sesionAbierta($caja)` o `CajaNoAbierta`) y `'fuera_de_cuadratura' => false`.
  - En `anularCobro`, dentro del closure de `idempotente` e inmediatamente después de `$cobro = $this->cobroPersistido($cobro, true);`, antes de cualquier otra comprobación o escritura: `$cajaDelCobro = $this->cajaDelCobro($cobro); if ($cajaDelCobro !== null && $cajaDelCobro !== $caja) { throw new CobroDeOtraCaja; }`.
  - Docblock de `anularCobro`, a continuación del actual:
    - un cobro con caja se anula solo desde esa caja, y desde otra o sin caja lanza `CobroDeOtraCaja`;
    - si la sesión del cobro ya cerró, la reversa en efectivo va a la sesión abierta de la misma caja, porque el dinero sale hoy de ese cajón, y nunca a otra caja;
    - la anulación de un cobro fuera de cuadratura queda fuera de cuadratura, sin sesión;
    - un cobro sin caja (importado, o cobrado sin `caja`) se anula como antes;
    - agrega `@throws CobroDeOtraCaja`.
- `README.md` del módulo: una sección nueva `## Anulaciones`, entre `## El fiado y su reverso` y `## Los cobros importados`, con las mismas reglas en un párrafo corto.

Verificación:

```bash
S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
bash $S/verificar.sh caja-anular-misma-caja 2 --rojo 'test -z "$(git status --porcelain --untracked-files=all -- presets/modulos/caja)" || { echo "presets/modulos/caja tiene cambios o archivos nuevos: el rojo no vale"; exit 0; }; o=$(mktemp); COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caam-rojo2 -- ./vendor/bin/pest tests/Generador/Modulos/Caja/AnularMismaCajaTest.php --filter "desde otra caja|la caja correcta|sesion del cobro cerrada|fuera de cuadratura queda|sin columna caja" --fail-on-skipped --fail-on-incomplete > "$o" 2>&1; rc=$?; cat "$o"; sed -E "s/\x1b\[[0-9;]*m//g" "$o" > "$o.l"; test "$rc" -ne 0 && grep -qE "^ *Tests: +6 failed(, [0-9]+ warnings?)? \(" "$o.l" && test "$(grep -cE "FAILED +Tests.Generador.Modulos.Caja.AnularMismaCajaTest > it " "$o.l")" = 6 && grep -qF "Failed asserting that 500 is identical to 1000." "$o.l" && grep -qE "CobroDeOtraCaja. not thrown[.]" "$o.l" && ! grep -qE "(ParseError|Call to undefined|SQLSTATE|no such table|MissingAppKey|Fatal error)" "$o.l" && exit 1; echo "el rojo no falla por el defecto esperado"; exit 0'
bash $S/verificar.sh caja-anular-misma-caja 2 'COLUMNS=400 DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ~/bin/carga-segura caam-verde2 -- ./vendor/bin/pest tests/Generador/Modulos/Caja --fail-on-skipped --fail-on-incomplete'
bash $S/verificar.sh caja-anular-misma-caja 2 './vendor/bin/pint --test presets/modulos/caja tests/Generador/Modulos/Caja/AnularMismaCajaTest.php'
bash $S/verificar.sh caja-anular-misma-caja 2 'env -u APP_KEY ./vendor/bin/phpstan analyse --memory-limit=2G'
```

Criterios de aceptación:
- **Rojo** (tests escritos, `presets/modulos/caja` sin tocar): exactamente 6 fallos de este archivo. Hoy la anulación desde otra caja se acepta («CobroDeOtraCaja" not thrown»), y la anulación de un cobro fuera de cuadratura cae en la sesión de `caja-1` («500 is identical to 1000»). «un cobro sin caja propia se anula como antes» pasa ya en HEAD: es la guarda y no está en el filtro.
- **Verde:** toda la suite de caja (las anulaciones existentes de `CuadraturaTest`, `ReversoDeCreditoTest` y `DestinoYLoteTest`, incluidas) sale con 0, sin `failed`, `skipped` ni `incomplete`.
- **Pint y PHPStan completo:** salen con 0.

Commit: `fix(caja): un cobro se anula solo desde la caja en que se hizo`

## Verificación final

- `bash $S/verificar.sh caja-anular-misma-caja final 'red-team-fuzzer .'`
- `bash $S/verificar.sh caja-anular-misma-caja final 'universal-pattern-detector --with-semgrep .'`
- `bash $S/verificar.sh caja-anular-misma-caja final 'test -z "$(git status --short)"'`

## Final remoto (lo corre el arquitecto; el constructor no)

Tras empujar `feature/caja-anular-misma-caja` y abrir su PR, en una sola línea:

    export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash $S/verificar.sh caja-anular-misma-caja final 'bash $S/ci-github.sh --repo Hefesto-spa/hefesto-scaffold'

Tiene que salir con 0: todos los checks en verde, salvo «Firma Cosign keyless» y «Provenance y attestation SBOM», que no corren en los PR. El CI corre la suite de caja también en MariaDB, donde se prueba la migración nueva.

## Revisión

Zona sensible: dinero y autorización. Construye Codex por la opción B, así que no revisan ni Codex ni Copilot. Revisa Opus (`ARQUITECTO_CADENA=claude,claude-api`, `ARQ_REPLAN_AUTO=0`; si el arnés elige otro modelo de Claude, el informe lo dice). Gemini queda fuera de la cadena.

## Fuera de alcance

- **Rellenar `caja` en cobros ya escritos:** el módulo no tiene release con caja, y la regla 2 usa la caja de la sesión como respaldo.
- **Reembolsos desde una caja distinta de la del cobro original:** el reembolso no apunta a un cobro, y su egreso es real en la caja donde se hace.
- **Cambiar `AutorizaCaja` o `DenegarTodo`.**
- **La concurrencia entre cajas** va en el carril `caja-r7`.

## Crítica para sellar

Crítica de Opus en solo lectura. Codex no tiene cuota hasta las 15:49 del 4-dic, y dev-8e autorizó que la crítica de Opus valga para sellar. Cómo quedó cada objeción:
1. **Efectivo fuera de cuadratura.** Era el mismo egreso fantasma, por otra vía. Ahora la anulación hereda la cuadratura del cobro: queda sin sesión y con `fuera_de_cuadratura=true`. Hay un test nuevo para este caso, y el rojo pasa de 5 a 6 fallos y exige «500 is identical to 1000».
2. **README.** Las reglas van en una sección nueva `## Anulaciones`, entre `## El fiado y su reverso` y `## Los cobros importados`.
3. **Líneas citadas.** Corregidas a `:390-459`, `:391` y `:409-411`.
Además, el arquitecto corrigió un error propio: PHPStan con rutas nunca sale con 0, porque reporta como error los patrones de `ignoreErrors` que no aplican. Pasó en el carril `comun-tenant-update-masivo-r2`. En las dos tareas PHPStan corre completo.

## Anexo: veredicto literal de Opus (4-dic, Codex sin cuota)

Archivo `critica-opus.txt`, sha256 `b3e43692cac18d988dc6eb0bb359da804007ee6c35eb996caa83682e4285774f`. Las objeciones están incorporadas arriba, en «Crítica para sellar».

````text
## Crítica del plan `caja-anular-misma-caja`

Revisé el plan contra el código. Lo central está bien:

- **Diagnóstico.** `anularCobro` está en `Caja.php:390`. La autorización contra el `$caja` recibido está en `:391`, la reversa va a `sesionAbierta($caja)` en `:409-411`, y en ningún lugar se compara con la caja del cobro. `sesionDelCobro` deja la sesión nula cuando no hay efectivo (`:719-735`).
- **Idempotencia.** `Idempotencia::aplicar` (`comun/src/Idempotencia/Idempotencia.php:72-82`) solo inserta en `com_solicitudes` cuando la operación termina bien, así que el test «la misma clave sirve desde la caja correcta» es válido. Un reintento con la misma clave desde otra caja cambia la huella (la entrada incluye `caja`) y lanza `ClaveIdempotenciaReutilizada`; el resultado no se filtra.
- **Tenant.** `Builder::value()` pasa por `first()`, que aplica los scopes globales. `SesionCaja::query()->whereKey(..)->value('caja')` respeta el tenant, y PHPStan acepta el `mixed` si se comprueba con `is_string`.
- **`--filter` con espacios.** Funciona. Pest sustituye `NameFilterIterator` (`vendor/pestphp/pest/overrides/Runner/Filter/NameFilterIterator.php:101-104`) y filtra por el nombre legible del test, no por el nombre del método.
- **Los rojos.**
  - Tarea 1: sin modo estricto de Eloquent (no hay `shouldBeStrict` en `app/`, `tests/` ni `packages/`), leer `->caja` sin la columna devuelve `null`. Sale «two arrays are identical», como dice el plan.
  - Tarea 2: con la clase inexistente, Pest dice `Exception with message "…CobroDeOtraCaja" not thrown.`, y el grep `CobroDeOtraCaja. not thrown[.]` la reconoce. Son 5 casos filtrados y en HEAD ninguno lanza nada.
- **Suite existente.** Los tests que ya anulan cobros no se rompen. `CuadraturaTest` anula siempre desde `caja-1`. `ReversoDeCreditoTest` usa cobros fiados sin caja. `DestinoYLoteTest:182` falla antes, con «El cobro no existe».
- **Nombres.** `cobroEnCaja` y `conteosDeEscrituraDeCaja` no chocan con ninguna función global de `tests/`.

### Objeciones

**1. El egreso fantasma sigue existiendo con el efectivo cobrado fuera de cuadratura (hueco de alcance; zona de dinero).**
- **Qué pasa.** Cuando el destino está en `caja.efectivo_sin_sesion`, `sesionDelCobro` (`Caja.php:725-727`) devuelve `[null, true]` aunque venga `caja`. Ese cobro en efectivo nunca entra al `esperado` de ninguna sesión.
- **Qué hace `anularCobro` con él.** Por ser `medio=Efectivo` y `origen=Caja` (`:409-414`) exige una sesión abierta de `$caja`, deja la reversa ahí y la marca `fuera_de_cuadratura=false` (`:435`).
- **Resultado:**
  - Si el cobro se hizo con `caja: 'caja-1'`, tras la Tarea 1 la columna `caja` es `caja-1`. La regla nueva obliga a anular desde `caja-1`, y la sesión de `caja-1` recibe un egreso de un ingreso que nunca contó.
  - Si se hizo sin caja, cualquier caja con sesión abierta puede anularlo, y es el mismo defecto que el plan dice cerrar («A recibe un egreso fantasma»).
- **Corrección.** Tienes dos caminos:
  - Que la anulación herede la cuadratura del cobro: si `$cobro->fuera_de_cuadratura`, entonces `sesion_caja_id = null` y `fuera_de_cuadratura = true`, sin exigir sesión abierta. Con su test: cobro en efectivo de un destino sin sesión, `esperado` de la caja que anula sin cambios.
  - O declararlo de forma explícita en «Fuera de alcance» con su propio slug. Hoy el plan dice que los cobros sin caja «se siguen anulando como hoy» sin mencionar que eso incluye el efectivo.

**2. Instrucción ambigua para el README (Tarea 2).**
- **Qué pasa.** El plan pide escribir «en la sección de anulaciones (cerca de la línea 97)», pero el README no tiene esa sección. La línea 97 está dentro de `## El fiado y su reverso`, que habla del crédito.
- **Riesgo.** El constructor puede meter la regla dentro del párrafo del fiado y dar a entender que solo aplica a crédito.
- **Corrección.** Indicar «nueva sección `## Anulaciones`, entre `## El fiado y su reverso` y `## Los cobros importados`».

**3. Referencias de línea levemente corridas (no bloquea).**
- La autorización está en `:391`, no en `:392`, y `anularCobro` va de `:390` a `:459`.
- No cambia nada de lo que hay que hacer, pero el plan exige un diagnóstico con archivo:línea exacto.

### Sin objeción

- **Comandos.** Las comillas anidadas de los `--rojo` están bien escritas.
- **PHPStan.** `phpstan.neon` analiza `presets` entero, así que cubre la migración nueva en la corrida completa de la Tarea 2.
- **Git.** `.superpowers/` está ignorado, así que `git status --short` limpio es alcanzable.
- **Instalación.** El módulo no tiene un manifiesto que enumere sus migraciones: el README pide copiar el directorio, y la `0005` entra sola.

CRITICA: OBJECIONES
````

PLAN_LISTO
