# Plan rl-l4-3: derechos ARCOP, parte 3: supresión (DEPENDE DE L3)

Repo: `hefesto/laravel-shared`, reescritura limpia. **Depende de L3**: necesita la tabla `privacidad_finalidades` con las
columnas `sistema`, `codigo`, `nombre`, `base_licitud`, `activa`, `norma_conservacion` (?string) y
`plazo_conservacion_meses` (?int) que crea el carril de consentimiento (`rl-l3-1`). Se construye DESPUÉS de `rl-l4-1`,
`rl-l4-2` y de que L3 esté integrado en esta rama. Comprueba antes de empezar:
`grep -rq "plazo_conservacion_meses" database/migrations && test -f src/Privacidad/SelloDeResolucion.php && echo OK`.
Es AUTOCONTENIDO. Tests bajo `tests/Feature/Arcop/` (todo `tests/` usa `TestCase` y `RefreshDatabase`). Prohibido «muni», «municipal» o «Graneros».

## Diagnóstico

Contrato de los consumidores (citas como evidencia; no están en este repo):

- `hefesto-laravel-ui:src/Filament/Privacidad/SolicitudResource.php:609-692`: tres desenlaces de la supresión (total,
  parcial, no procede); `app(Supresiones::class)->aplicar($s, $fundamento)` devuelve `ResultadoDeSupresion`; captura
  `SupresionNoProcede` («cita la norma y el plazo») y `SupresionNoPropagada`; la baja en el maestro va ANTES de destruir.
- `hefesto-laravel-ui:src/Filament/Privacidad/SolicitudResource.php:743-835`: lee `->total`,
  `->barrido?->archivosSuprimidos`, `->barrido?->archivosNoEncontrados`, `->propagacion?->loAceptoElMaestro()`,
  `->propagacion?->motivo` (null en la parcial) y `->evaluacion->normasQueImpiden()` / `->codigosQueCesan()`.
- `hefesto-laravel-arcop-panel:tests/TestCase.php`: `$app->bind(PropagaSupresion::class, SupresionSoloLocal::class)`
  → `SupresionSoloLocal` se instancia sin argumentos.
- `hefesto-laravel-arcop-panel:tests/CicloArcopTest.php` («suprime de verdad por POST»): titular anonimizado
  (`nombre` → `'Anonimizado'`), estado acogida; ver la previa no escribe nada.
- `hefesto-laravel-arcop-panel:tests/AcreditacionTest.php` y README: la supresión total borra del disco de evidencia
  los documentos de acreditación del titular.
- `hefesto-laravel-ui:tests/PanelArcopTest.php:353-366`: sin `privacidad.disco_evidencia` →
  `DiscoEvidenciaNoConfigurado` con `PRIVACIDAD_DISCO_EVIDENCIA` (lo lanza `Bitacora::resolverDisco()` de L0).
- `hefesto-laravel-arcop-panel:src/Http/Controllers/AccionesController.php:127-129`: `ResumenDeSupresion::de($r)` con
  `titulo()` y `cuerpo()`; UI pide distinguir «el maestro aceptó» de «nadie habló con el maestro».

Piezas existentes que se usan sin cambiarlas: `SelloDeResolucion` (`exigirTipo`, `exigirPendiente`,
`exigirFundamento`, `titularVigente`, `registrar`, `sellar`), `ResultadoDePropagacion`, `SeparacionDeFunciones`,
`Bitacora::resolverDisco(): string` (L0; lanza `DiscoEvidenciaNoConfigurado`), fixtures `Escenario` y `PersonaDePrueba`.

## Decisiones

1. Qué obliga a conservar: una finalidad ACTIVA del sistema (`privacidad.sistema`) con `norma_conservacion` no en
   blanco. Las demás finalidades activas del sistema «cesan». Sin finalidades que obliguen → supresión total.
2. Total: propaga primero; luego, en una transacción, `purgarDatosSensibles()`, `anonimizar()`, deja en `null` las
   `acreditacion_path` del titular en este sistema y sella `Acogida` (`solicitud.acogida`); después borra los
   documentos del disco y escribe `supresion.aplicada` con los conteos. El disco se resuelve ANTES de tocar nada.
3. Parcial: no borra ni modifica datos; escribe `supresion.parcial` y `bloqueo.definitivo` (con los códigos que
   cesan) y sella `AcogidaParcial`.
4. No procede: lanza `SupresionNoProcede` sin escribir nada y sin cambiar el estado (no pasa a «en trámite»).
5. `PropagaSupresion` se enlaza por defecto (`bindIf`) a `SupresionSoloLocal`, que declara que no hay maestro: la
   supresión queda «solo en este sistema» y lo dice. Un propagador que rechaza → `SupresionNoPropagada` y nada local
   cambia; un propagador que lanza → se registra `supresion.fallida` y la excepción sigue.
6. `ResumenDeSupresion` distingue tres desenlaces: total con el maestro, total solo local y parcial.
7. La bitácora nunca guarda datos del titular: solo códigos de finalidad, conteos y motivos de la propagación.

## Regla de código para `src/` (manda sobre cualquier fragmento de este plan)

L0 prohíbe los helpers globales en `src/` (en `tests/` sí se usan). Donde este plan escriba un helper en una
instrucción para `src/`, tradúcelo así:
- `now()` → `\Illuminate\Support\Carbon::now()` (y `now()->addDays(n)` → `Carbon::now()->addDays(n)`).
- `config('x')` / `config('x', d)` → `\Illuminate\Support\Facades\Config::get('x')` / `Config::get('x', d)`.
- `auth()->id()` → inyecta `\Illuminate\Contracts\Auth\Factory $auth` en el constructor y usa `$this->auth->guard()->id()`.
- `app(X::class)` → inyección por constructor; en métodos estáticos, `\Illuminate\Container\Container::getInstance()->make(X::class)`.
Lo que devuelva `DB::table()` se normaliza con casts explícitos (`(string)`, `(int)`) antes de usarlo (PHPStan nivel 8).

## Patrones de diseño (Refactoring Guru)

**No.** La evaluación es un value object y el desenlace se decide con un `if` de tres ramas; no hay variación de
comportamiento que justifique Strategy o State.

## Tarea 1: evaluación de la supresión y propagación

Archivos (todos `declare(strict_types=1);`):
- `src/Privacidad/EvaluacionDeSupresion.php` — `final readonly class`:
  ```php
  /** @param array<string, string> $normas código => norma (con plazo si se declaró)  @param list<string> $cesan */
  public function __construct(private array $normas, private array $cesan) {}
  /** @return array<string, string> */ public function normasQueImpiden(): array
  /** @return list<string> */ public function codigosQueCesan(): array
  public function esTotal(): bool      // normas === []
  public function procede(): bool      // esTotal() || cesan !== []
  ```
- `src/Privacidad/Contratos/PropagaSupresion.php`:
  `public function propagar(Model&TitularDeDatos $titular, Solicitud $solicitud): ResultadoDePropagacion;`
- `src/Privacidad/SupresionSoloLocal.php` — `final class SupresionSoloLocal implements PropagaSupresion`; devuelve
  `ResultadoDePropagacion::noCorrespondia('Este sistema no tiene un maestro de personas: la supresión se aplicó solo aquí.')`.
- `src/HefestoSharedServiceProvider.php`: dentro de `registrarDerechosDelTitular()` agrega
  `$this->app->bindIf(\Hefesto\Shared\Privacidad\Contratos\PropagaSupresion::class, \Hefesto\Shared\Privacidad\SupresionSoloLocal::class);`.
- `src/Privacidad/Supresiones.php` — `final class Supresiones`, constructor
  `(private SelloDeResolucion $sello, private PropagaSupresion $propagador)`. En esta tarea solo
  `public function evaluar(Solicitud $s): EvaluacionDeSupresion` (NO escribe nada): lee
  `DB::table('privacidad_finalidades')->where('sistema', (string) Config::get('privacidad.sistema'))->where('activa', true)->orderBy('codigo')`;
  por fila, normalizando primero `$codigo = (string) $fila->codigo`, `$norma = trim((string) $fila->norma_conservacion)` y
  `$meses = $fila->plazo_conservacion_meses === null ? null : (int) $fila->plazo_conservacion_meses`: `trim((string) norma_conservacion) !== ''` → `$normas[codigo] = norma` + (si `plazo_conservacion_meses`
  no es null) `' (conservar '.$meses.' meses)'`; si no, `$cesan[] = codigo`.

Test `tests/Feature/Arcop/EvaluacionDeSupresionTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\Contratos\PropagaSupresion;
use Hefesto\Shared\Privacidad\Supresiones;
use Hefesto\Shared\Privacidad\SupresionSoloLocal;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Fixtures\Arcop\Escenario;
use Illuminate\Support\Facades\DB;

beforeEach(fn () => Escenario::preparar());

function finalidadDePrueba(string $codigo, ?string $norma = null, ?int $meses = null, bool $activa = true, string $sistema = 'pruebas'): void
{
    DB::table('privacidad_finalidades')->insert([
        'sistema' => $sistema, 'codigo' => $codigo, 'nombre' => 'Finalidad '.$codigo, 'base_licitud' => 'consentimiento',
        'activa' => $activa, 'norma_conservacion' => $norma, 'plazo_conservacion_meses' => $meses,
        'created_at' => now(), 'updated_at' => now(),
    ]);
}

it('separa las finalidades que obligan a conservar de las que cesan', function () {
    finalidadDePrueba('cobranza', 'Código Tributario art. 17', 72);
    finalidadDePrueba('boletin');
    finalidadDePrueba('vieja', 'Ley X', activa: false);
    finalidadDePrueba('ajena', 'Ley Y', sistema: 'otro');
    $e = app(Supresiones::class)->evaluar(Escenario::solicitud(Escenario::persona(), TipoDeSolicitud::Supresion));
    expect($e->normasQueImpiden())->toBe(['cobranza' => 'Código Tributario art. 17 (conservar 72 meses)'])
        ->and($e->codigosQueCesan())->toBe(['boletin'])
        ->and($e->esTotal())->toBeFalse()
        ->and($e->procede())->toBeTrue();
});

it('sin obligaciones de conservar la supresión es total', function () {
    finalidadDePrueba('boletin');
    $e = app(Supresiones::class)->evaluar(Escenario::solicitud(Escenario::persona(), TipoDeSolicitud::Supresion));
    expect($e->esTotal())->toBeTrue()->and($e->normasQueImpiden())->toBe([]);
});

it('no procede si todo obliga a conservar', function () {
    finalidadDePrueba('cobranza', 'Código Tributario art. 17');
    $e = app(Supresiones::class)->evaluar(Escenario::solicitud(Escenario::persona(), TipoDeSolicitud::Supresion));
    expect($e->procede())->toBeFalse();
});

it('enlaza por defecto un propagador que declara que no hay maestro', function () {
    $propagador = app(PropagaSupresion::class);
    expect($propagador)->toBeInstanceOf(SupresionSoloLocal::class);
    $r = $propagador->propagar(Escenario::persona(), Escenario::solicitud(Escenario::persona(), TipoDeSolicitud::Supresion));
    expect($r->loAceptoElMaestro())->toBeFalse()->and($r->fueRechazada())->toBeFalse()->and($r->motivo)->not->toBe('');
});
```

Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l4-3 1 --rojo 'vendor/bin/pest tests/Feature/Arcop/EvaluacionDeSupresionTest.php'`
Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l4-3 1 'vendor/bin/pest tests/Feature/Arcop && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
Commit: `git commit --only -- src/Privacidad src/HefestoSharedServiceProvider.php tests/Feature/Arcop -m "Agregar la evaluación de la supresión y su propagación declarable"`.

## Tarea 2: aplicar la supresión

Archivos:
- `src/Privacidad/BarridoDeEvidencia.php` — `final readonly class`, `__construct(public int $archivosSuprimidos, public int $archivosNoEncontrados)`.
- `src/Privacidad/ResultadoDeSupresion.php` — `final readonly class`, propiedades públicas
  `bool $total`, `?BarridoDeEvidencia $barrido`, `?ResultadoDePropagacion $propagacion`, `EvaluacionDeSupresion $evaluacion`.
- `src/Privacidad/Supresiones.php`: agrega `public function aplicar(Solicitud $s, string $fundamento): ResultadoDeSupresion`:
  1. `sello->exigirTipo($s, Supresion)`; `sello->exigirPendiente($s)`;
     `sello->exigirFundamento($fundamento, 'El módulo no suprime sin fundamento. ')`; `$titular = sello->titularVigente($s)`.
  2. `$disco = Storage::disk(Bitacora::resolverDisco())` (lanza `DiscoEvidenciaNoConfigurado` sin escribir nada).
  3. `$e = $this->evaluar($s)`. Si `! $e->procede()` → `SupresionNoProcede('No procede suprimir: la ley obliga a conservar los datos del titular. '.implode('; ', array_map(fn ($c, $n) => "$c: $n", array_keys($normas), $normas)).'.')`.
  4. Parcial (`! $e->esTotal()`): `DB::transaction`: `sello->registrar($s, 'supresion.parcial', ['cesan' => $e->codigosQueCesan(), 'conservan' => array_keys($e->normasQueImpiden())])`;
     `sello->registrar($s, 'bloqueo.definitivo', ['finalidades' => $e->codigosQueCesan()])`; `sello->sellar($s, AcogidaParcial, $fundamento)`.
     Devuelve `new ResultadoDeSupresion(false, null, null, $e)`.
  5. Total:
     - `try { $p = $this->propagador->propagar($titular, $s); } catch (\Throwable $x) { sello->registrar($s, 'supresion.fallida', ['motivo' => 'el maestro de personas no respondió']); throw $x; }`
       Si `$p->fueRechazada()`: `sello->registrar($s, 'supresion.fallida', ['motivo' => $p->motivo])` y
       `throw new SupresionNoPropagada('El maestro de personas rechazó la supresión: '.$p->motivo)`.
     - `$rutas` = `acreditacion_path` no nulas de `Solicitud` con el mismo `sistema`, `titular_type` y `titular_id` que `$s`.
     - `DB::transaction`: `$titular->purgarDatosSensibles()`; `$titular->anonimizar()`; esas solicitudes →
       `acreditacion_path = null` (`Solicitud::query()->...->update(...)`); `sello->sellar($s, Acogida, $fundamento)`.
     - Barrido: por cada ruta, `$disco->exists($r)` → `$disco->delete($r)` y suma `archivosSuprimidos`; si no, suma
       `archivosNoEncontrados`.
     - `sello->registrar($s, 'supresion.aplicada', ['archivos_suprimidos' => n, 'archivos_no_encontrados' => m, 'propagada' => $p->loAceptoElMaestro()])`.
     - Devuelve `new ResultadoDeSupresion(true, new BarridoDeEvidencia(n, m), $p, $e)`.

Test `tests/Feature/Arcop/SupresionesTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\Contratos\PropagaSupresion;
use Hefesto\Shared\Privacidad\DiscoEvidenciaNoConfigurado;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Privacidad\Modelos\Solicitud;
use Hefesto\Shared\Privacidad\ResolucionInvalida;
use Hefesto\Shared\Privacidad\ResultadoDePropagacion;
use Hefesto\Shared\Privacidad\SolicitudRechazada;
use Hefesto\Shared\Privacidad\SupresionNoProcede;
use Hefesto\Shared\Privacidad\SupresionNoPropagada;
use Hefesto\Shared\Privacidad\Supresiones;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Fixtures\Arcop\Escenario;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Storage;

beforeEach(fn () => Escenario::preparar());

function finalidadParaSuprimir(string $codigo, ?string $norma = null): void
{
    DB::table('privacidad_finalidades')->insert([
        'sistema' => 'pruebas', 'codigo' => $codigo, 'nombre' => 'F '.$codigo, 'base_licitud' => 'consentimiento',
        'activa' => true, 'norma_conservacion' => $norma, 'created_at' => now(), 'updated_at' => now(),
    ]);
}

function eventosDeSupresion(): array
{
    return EntradaBitacora::query()->orderBy('id')->pluck('evento')->all();
}

it('suprime de verdad: anonimiza, borra los documentos y lo dice', function () {
    finalidadParaSuprimir('boletin');
    $ana = Escenario::persona();
    Storage::disk('evidencia')->put('acreditaciones/poder.pdf', 'pdf');
    $s = Escenario::solicitud($ana, TipoDeSolicitud::Supresion, extra: ['acreditacion_path' => 'acreditaciones/poder.pdf']);
    Escenario::solicitud($ana, extra: ['acreditacion_path' => 'acreditaciones/no-existe.pdf']);

    $r = app(Supresiones::class)->aplicar($s, 'El titular lo pidió y nada obliga a conservar');

    expect($r->total)->toBeTrue()
        ->and($r->barrido->archivosSuprimidos)->toBe(1)
        ->and($r->barrido->archivosNoEncontrados)->toBe(1)
        ->and($r->propagacion->loAceptoElMaestro())->toBeFalse()
        ->and($r->propagacion->motivo)->not->toBe('')
        ->and($ana->fresh()->nombre)->toBe('Anonimizado')
        ->and($ana->fresh()->diagnostico)->toBeNull()
        ->and($s->fresh()->estado)->toBe(EstadoDeSolicitud::Acogida)
        ->and(Storage::disk('evidencia')->exists('acreditaciones/poder.pdf'))->toBeFalse()
        ->and(Solicitud::query()->whereNotNull('acreditacion_path')->count())->toBe(0)
        ->and(eventosDeSupresion())->toBe(['solicitud.acogida', 'supresion.aplicada'])
        ->and(json_encode(EntradaBitacora::query()->pluck('datos')->all()))->not->toContain('Ana');
});

it('suprime solo en parte cuando una finalidad obliga a conservar', function () {
    finalidadParaSuprimir('cobranza', 'Código Tributario art. 17');
    finalidadParaSuprimir('boletin');
    $ana = Escenario::persona();
    $s = Escenario::solicitud($ana, TipoDeSolicitud::Supresion);

    $r = app(Supresiones::class)->aplicar($s, 'Cesa lo que no obliga la ley');

    expect($r->total)->toBeFalse()
        ->and($r->propagacion)->toBeNull()
        ->and($r->barrido)->toBeNull()
        ->and($r->evaluacion->codigosQueCesan())->toBe(['boletin'])
        ->and(array_keys($r->evaluacion->normasQueImpiden()))->toBe(['cobranza'])
        ->and($s->fresh()->estado)->toBe(EstadoDeSolicitud::AcogidaParcial)
        ->and($ana->fresh()->nombre)->toBe('Ana Reyes Soto')
        ->and(eventosDeSupresion())->toBe(['supresion.parcial', 'bloqueo.definitivo', 'solicitud.acogida_parcial']);
});

it('no suprime cuando todo obliga a conservar y cita la norma', function () {
    finalidadParaSuprimir('cobranza', 'Código Tributario art. 17');
    $ana = Escenario::persona();
    $s = Escenario::solicitud($ana, TipoDeSolicitud::Supresion);
    expect(fn () => app(Supresiones::class)->aplicar($s, 'f'))->toThrow(SupresionNoProcede::class, 'Código Tributario art. 17');
    expect($s->fresh()->estado)->toBe(EstadoDeSolicitud::Recibida)
        ->and($ana->fresh()->nombre)->toBe('Ana Reyes Soto')
        ->and(EntradaBitacora::count())->toBe(0);
});

it('no toca nada si el maestro de personas rechaza la baja', function () {
    finalidadParaSuprimir('boletin');
    app()->instance(PropagaSupresion::class, new class implements PropagaSupresion {
        public function propagar(Model $titular, Solicitud $solicitud): ResultadoDePropagacion
        {
            return ResultadoDePropagacion::rechazada('persona con deuda vigente');
        }
    });
    $ana = Escenario::persona();
    Storage::disk('evidencia')->put('acreditaciones/poder.pdf', 'pdf');
    $s = Escenario::solicitud($ana, TipoDeSolicitud::Supresion, extra: ['acreditacion_path' => 'acreditaciones/poder.pdf']);
    expect(fn () => app(Supresiones::class)->aplicar($s, 'f'))->toThrow(SupresionNoPropagada::class, 'persona con deuda vigente');
    expect($ana->fresh()->nombre)->toBe('Ana Reyes Soto')
        ->and(Storage::disk('evidencia')->exists('acreditaciones/poder.pdf'))->toBeTrue()
        ->and($s->fresh()->estado)->toBe(EstadoDeSolicitud::Recibida)
        ->and(eventosDeSupresion())->toBe(['supresion.fallida']);
});

it('exige fundamento, tipo correcto y disco de evidencia', function () {
    $ana = Escenario::persona();
    expect(fn () => app(Supresiones::class)->aplicar(Escenario::solicitud($ana, TipoDeSolicitud::Supresion), '  '))->toThrow(ResolucionInvalida::class, 'Toda resolución debe ir fundada');
    expect(fn () => app(Supresiones::class)->aplicar(Escenario::solicitud($ana), 'f'))->toThrow(ResolucionInvalida::class);
    config(['privacidad.disco_evidencia' => null]);
    expect(fn () => app(Supresiones::class)->aplicar(Escenario::solicitud($ana, TipoDeSolicitud::Supresion), 'f'))->toThrow(DiscoEvidenciaNoConfigurado::class, 'PRIVACIDAD_DISCO_EVIDENCIA');
    expect($ana->fresh()->nombre)->toBe('Ana Reyes Soto')->and(EntradaBitacora::count())->toBe(0);
});

it('presenta las negativas de supresión como solicitudes rechazadas', function () {
    expect(is_subclass_of(SupresionNoProcede::class, SolicitudRechazada::class))->toBeTrue()
        ->and(is_subclass_of(SupresionNoPropagada::class, SolicitudRechazada::class))->toBeTrue();
});
```

Rojo: `verificar.sh rl-l4-3 2 --rojo 'vendor/bin/pest tests/Feature/Arcop/SupresionesTest.php'`
Verde: `verificar.sh rl-l4-3 2 'vendor/bin/pest tests/Feature/Arcop && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
(`verificar.sh` = `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`.)
Commit: `git commit --only -- src/Privacidad tests/Feature/Arcop -m "Agregar la supresión ARCOP total, parcial o denegada según lo que obliga a conservar"`.

## Tarea 3: `PreviaDeSupresion` y `ResumenDeSupresion`

Archivos:
- `src/Privacidad/Ciclo/PreviaDeSupresion.php` — `final class`, estáticos, NO escriben nada:
  - `de(Solicitud $s): ?string` — `null` si el tipo no es Supresion o `EtiquetaDeTitular::estaAnonimizada($s)` o no hay
    titular. Si no, con `$e = app(Supresiones::class)->evaluar($s)` y `$lista = implode('; ', "código: norma")`:
    total → `'Si se acoge, se anonimizan los datos del titular en este sistema y se borran sus documentos de respaldo.'`;
    parcial → `'La ley obliga a conservar parte de los datos ('.$lista.'). Si se acoge, cesa el tratamiento de: '.implode(', ', $cesan).'.'`;
    no procede → `'No procede suprimir: la ley obliga a conservar los datos ('.$lista.').'`.
  - `antesDeSuprimir(Solicitud $s, int|string|null $usuarioId): string` —
    `implode(' ', array_filter([self::de($s) ?? 'No hay una supresión que evaluar en esta solicitud.', SeparacionDeFunciones::advertencia($s, $usuarioId)]))`.
- `src/Privacidad/Ciclo/ResumenDeSupresion.php` — `final readonly class`, constructor privado `(private string $titulo, private string $cuerpo)`,
  `titulo(): string`, `cuerpo(): string`, `public static function de(ResultadoDeSupresion $r): self`:
  - total y `propagacion->loAceptoElMaestro()` → `'Supresión aplicada'`, cuerpo
    `'Se suprimieron los datos del titular aquí y en el maestro de personas. Documentos borrados: N; no encontrados: M.'`
  - total sin aceptación → `'Supresión aplicada solo en este sistema'`, cuerpo
    `'Se suprimieron los datos del titular en este sistema. El maestro de personas no intervino: <motivo>. Documentos borrados: N; no encontrados: M.'`
  - parcial → `'Supresión parcial: cesa el tratamiento'`, cuerpo
    `'No se borró ningún dato porque la ley obliga a conservarlos (<código: norma; …>). Cesa el tratamiento de: <códigos>.'`

Test `tests/Feature/Arcop/PreviaYResumenDeSupresionTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\BarridoDeEvidencia;
use Hefesto\Shared\Privacidad\Ciclo\PreviaDeSupresion;
use Hefesto\Shared\Privacidad\Ciclo\ResumenDeSupresion;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\EvaluacionDeSupresion;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Privacidad\ResultadoDePropagacion;
use Hefesto\Shared\Privacidad\ResultadoDeSupresion;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Fixtures\Arcop\Escenario;
use Illuminate\Support\Facades\DB;

beforeEach(fn () => Escenario::preparar());

it('explica hasta dónde llega la supresión sin escribir nada', function () {
    DB::table('privacidad_finalidades')->insert([
        'sistema' => 'pruebas', 'codigo' => 'cobranza', 'nombre' => 'Cobranza', 'base_licitud' => 'consentimiento',
        'activa' => true, 'norma_conservacion' => 'Código Tributario art. 17', 'created_at' => now(), 'updated_at' => now(),
    ]);
    $ana = Escenario::persona();
    $s = Escenario::solicitud($ana, TipoDeSolicitud::Supresion, extra: ['user_registro_id' => 7]);

    expect(PreviaDeSupresion::de($s))->toContain('Código Tributario art. 17')
        ->and(PreviaDeSupresion::antesDeSuprimir($s, 7))->toContain('Esta solicitud la recibiste tú')
        ->and(PreviaDeSupresion::antesDeSuprimir($s, 8))->not->toContain('recibiste')
        ->and(PreviaDeSupresion::de(Escenario::solicitud($ana)))->toBeNull()
        ->and(PreviaDeSupresion::antesDeSuprimir(Escenario::solicitud($ana), null))->not->toBe('')
        ->and(EntradaBitacora::count())->toBe(0)
        ->and($s->fresh()->estado)->toBe(EstadoDeSolicitud::Recibida)
        ->and($ana->fresh()->nombre)->toBe('Ana Reyes Soto');
});

it('resume los tres desenlaces con títulos distintos', function () {
    $total = new EvaluacionDeSupresion([], ['boletin']);
    $conMaestro = ResumenDeSupresion::de(new ResultadoDeSupresion(true, new BarridoDeEvidencia(2, 0), ResultadoDePropagacion::aceptada(), $total));
    $soloLocal = ResumenDeSupresion::de(new ResultadoDeSupresion(true, new BarridoDeEvidencia(1, 1), ResultadoDePropagacion::noCorrespondia('no hay maestro'), $total));
    $parcial = ResumenDeSupresion::de(new ResultadoDeSupresion(false, null, null, new EvaluacionDeSupresion(['cobranza' => 'Ley Z'], ['boletin'])));

    expect($conMaestro->titulo())->toBe('Supresión aplicada')
        ->and($conMaestro->cuerpo())->toContain('Documentos borrados: 2')
        ->and($soloLocal->titulo())->toBe('Supresión aplicada solo en este sistema')
        ->and($soloLocal->cuerpo())->toContain('no hay maestro')
        ->and($parcial->titulo())->toBe('Supresión parcial: cesa el tratamiento')
        ->and($parcial->cuerpo())->toContain('No se borró ningún dato')
        ->and($parcial->cuerpo())->toContain('boletin');
});
```

Rojo: `verificar.sh rl-l4-3 3 --rojo 'vendor/bin/pest tests/Feature/Arcop/PreviaYResumenDeSupresionTest.php'`
Verde: `verificar.sh rl-l4-3 3 'vendor/bin/pest tests/Feature/Arcop && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
Commit: `git commit --only -- src/Privacidad/Ciclo tests/Feature/Arcop -m "Agregar la previa y el resumen de la supresión ARCOP"`.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l4-3 final 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && ! grep -rniE "(^|[^[:alpha:]])muni|graneros" src tests database && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- La tabla y el modelo `Finalidad`, consentimientos y textos (L3): solo se LEEN sus columnas.
- `Bitacora` y `DiscoEvidenciaNoConfigurado` (L0), `SelloDeResolucion` y lo demás de `rl-l4-1`/`rl-l4-2`.
- Revocar consentimientos o desvincular la bitácora en la supresión total (lo decide el adoptante con
  `Bitacora::desvincular`; no se hace aquí).
- Panel ARCOP (L5). Push, PR, CI y versiones (los hace el arquitecto).

PLAN_LISTO
