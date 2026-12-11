# Plan rl-l4-2: derechos ARCOP, parte 2: registrar, tomar y resolver; rectificación; copia de los datos

Repo: `hefesto/laravel-shared`, reescritura limpia. Este plan se construye DESPUÉS de `rl-l4-1` (enums, excepciones,
`ResultadoVerificacion`, `VerificadorIdentidad`, modelo `Solicitud`, `PlazoLegal`,
`EtiquetaDeTitular` y los fixtures `tests/Fixtures/Arcop/{PersonaDePrueba,Escenario}.php`). Es AUTOCONTENIDO.
Los tests van bajo `tests/Feature/Arcop/` (todo `tests/` usa `TestCase` y `RefreshDatabase`). Los bindings de este carril se agregan SOLO dentro
del método privado `registrarDerechosDelTitular()` de `src/HefestoSharedServiceProvider.php` (L0 lo dejó vacío).
Prohibido usar «muni», «municipal» o «Graneros» en código, comentarios o textos.

## Diagnóstico

Lo que los sistemas consumidores exigen del ciclo (citas solo como evidencia del contrato; no están en este repo):

- `hefesto-laravel-ui:src/Filament/Privacidad/SolicitudResource/Pages/CreateSolicitud.php:78-99,141-145`:
  `app(Solicitudes::class)->registrar($titular, $tipo, $detalle, $verificacion, $solicitante, $acreditacionPath)` y
  captura por separado `IdentidadNoVerificada`, `EdadNoAcreditada`, `RepresentacionRequerida` y
  `RepresentacionNoAcreditada`, que deben lanzarse ANTES de escribir nada.
- `hefesto-laravel-arcop-panel:tests/IndiceLineaDeTiempoTest.php`: tras registrar hay exactamente 1 entrada
  `solicitud.registrada` con `datos.solicitud_id`.
- `hefesto-laravel-ui:tests/PanelArcopTest.php` («tomar y resolver pasan por el módulo»): `tomar()` pasa a en trámite;
  un fundamento `'   '` da `ResolucionInvalida` con «Toda resolución debe ir fundada»; resolver escribe
  `solicitud.<estado>`.
- `hefesto-laravel-arcop-panel:tests/CicloArcopTest.php`: rectifica solo lo que cambió y acoge; una rectificación
  no se acoge a mano; la copia de datos solo procede en acceso y portabilidad («solo el acceso y la portabilidad»);
  la advertencia «Esta solicitud la recibiste tú»; `ExportacionDeDatos` se mockea (la clase NO puede ser `final`).
- `hefesto-laravel-ui:tests/PanelArcopTest.php:280-298`: `AlcanceDelCese` sin texto dice «no declaró»; con texto, la
  oposición acogida lo cita.
- `hefesto-laravel-arcop-panel:src/Vista/EtiquetaDeEvento.php`: eventos `bloqueo.aplicado`, `bloqueo.levantado`,
  `bloqueo.definitivo`, `rectificacion.aplicada`, `rectificacion.fallida`, `datos.exportados`.

API de L0 que se usa (ya existe; no la cambies):
`Hefesto\Shared\Privacidad\Contratos\RegistroDeEvidencia::registrar(string $evento, array $datos = [], ?Model $titular = null)`
(escribe una fila en `privacidad_bitacora` con `sistema`, `user_id = auth()->id()`, `ocurrido_en`), y el modelo
`Hefesto\Shared\Privacidad\Modelos\EntradaBitacora` (columnas `evento`, `datos` array, `titular_type`, `titular_id`,
`sistema`, `ocurrido_en`). Siempre se resuelve con `app(RegistroDeEvidencia::class)`.

## Decisiones

1. Régimen de edad: menor de 18 años a la fecha de hoy. Fecha de nacimiento `null` = edad NO acreditada (no adulto).
   Un titular menor solo puede ser representado por `Solicitante::RepresentanteLegal`; un apoderado no basta.
2. Orden de los chequeos de `registrar`: identidad → edad → representación. Todos antes de abrir la transacción.
3. `tomar()` solo desde `Recibida`; guarda `user_tramite_id = auth()->id()` y escribe `solicitud.en_tramite`.
4. El servicio SÍ impide resultados que `ResultadosDisponibles` no ofrece (acoger a mano una rectificación o una
   supresión da `ResolucionInvalida`): no basta con esconder el botón en el panel.
5. Bloqueo del tratamiento (solo eventos de bitácora, sin tabla): al registrar una oposición o supresión,
   `bloqueo.aplicado`; si se rechaza, `bloqueo.levantado`; oposición acogida (total o parcial) → `bloqueo.definitivo`.
6. Rectificación propagable: contrato nuevo `Contratos\PropagaRectificacion` con default `RectificacionSoloLocal`
   (no hay maestro, se declara «solo aquí»). La bitácora guarda los NOMBRES de los campos cambiados, nunca los valores.
   La rectificación acogida escribe `rectificacion.aplicada` y además `solicitud.acogida`.
7. Una propagación rechazada o una falla del propagador escribe `rectificacion.fallida` (fuera de transacción, para
   que quede la traza) y vuelve a lanzar; el titular y la solicitud quedan intactos.
8. Expediente exportado: estructura propia `hefesto.privacidad.expediente/1` (ver Tarea 4). Lista los eventos del
   titular SOLO por nombre y fecha, nunca el contenido de `datos`.
9. `AlcanceDelCese`: un texto `null`, `''` o solo espacios cuenta como «no declarado».

## Regla de código para `src/` (manda sobre cualquier fragmento de este plan)

L0 prohíbe los helpers globales en `src/` (en `tests/` sí se usan). Donde este plan escriba un helper en una
instrucción para `src/`, tradúcelo así:
- `now()` → `\Illuminate\Support\Carbon::now()` (y `now()->addDays(n)` → `Carbon::now()->addDays(n)`).
- `config('x')` / `config('x', d)` → `\Illuminate\Support\Facades\Config::get('x')` / `Config::get('x', d)`.
- `auth()->id()` → inyecta `\Illuminate\Contracts\Auth\Factory $auth` en el constructor y usa `$this->auth->guard()->id()`.
- `app(X::class)` → inyección por constructor; en métodos estáticos, `\Illuminate\Container\Container::getInstance()->make(X::class)`.
Lo que devuelva `DB::table()` se normaliza con casts explícitos (`(string)`, `(int)`) antes de usarlo (PHPStan nivel 8).

## Patrones de diseño (Refactoring Guru)

**No.** Las reglas de cierre comunes van en una sola clase de servicio (`SelloDeResolucion`) que usan los tres
servicios; es extracción de método/clase, no un patrón GoF. Los propagadores son interfaces con una implementación por
defecto enlazada en el contenedor (inyección de dependencias de Laravel), sin jerarquía que justifique Strategy explícito.

## Tarea 1: piezas compartidas del cierre

Archivos a crear (todos `declare(strict_types=1);`):
- `src/Privacidad/ResultadoDePropagacion.php`:
  ```php
  final readonly class ResultadoDePropagacion
  {
      private function __construct(private bool $aceptada, private bool $rechazada, public ?string $motivo) {}
      public static function aceptada(): self { return new self(true, false, null); }
      public static function rechazada(string $motivo): self { return new self(false, true, self::exigir($motivo)); }
      public static function noCorrespondia(string $motivo): self { return new self(false, false, self::exigir($motivo)); }
      public function loAceptoElMaestro(): bool { return $this->aceptada; }
      public function fueRechazada(): bool { return $this->rechazada; }
      // exigir(): trim vacío → \InvalidArgumentException('El motivo de la propagación es obligatorio.')
  }
  ```
- `src/Privacidad/Ciclo/ResultadosDisponibles.php` — `final class`, estáticos:
  `para(TipoDeSolicitud $t): array<string, string>`: Rectificacion y Supresion → `['rechazada' => 'Rechazada']`;
  los demás → `['acogida' => 'Acogida', 'acogida_parcial' => 'Acogida parcialmente', 'rechazada' => 'Rechazada']`
  (etiquetas = `EstadoDeSolicitud::X->etiqueta()`). `nota(TipoDeSolicitud $t): ?string`: Rectificacion →
  `'Una rectificación se acoge aplicando los cambios con su acción propia; aquí solo se puede rechazar.'`; Supresion →
  `'Una supresión se acoge con su acción propia, que evalúa qué datos obliga la ley a conservar; aquí solo se puede rechazar.'`;
  los demás `null`.
- `src/Privacidad/Ciclo/SeparacionDeFunciones.php` — `final class`,
  `advertencia(Solicitud $s, int|string|null $usuarioId): ?string`: si `$usuarioId === null` o
  `$s->user_registro_id === null` → `null`; si `(string) $s->user_registro_id === (string) $usuarioId` →
  `'Esta solicitud la recibiste tú. Conviene que la resuelva otra persona; si sigues, quedará registrado que la resolviste tú.'`;
  si no `null`. Es un aviso: no impide nada.
- `src/Privacidad/Ciclo/AlcanceDelCese.php` — `final readonly class AlcanceDelCese`:
  `__construct(private ?string $declarado)`;
  `public const AVISO_NO_DECLARADO = 'Este sistema no declaró qué deja de hacer cuando se bloquea un tratamiento.';`
  `declarado(): bool` (texto con algo además de espacios); `texto(): string` (el declarado con `trim`, o el aviso);
  `efectoSobreElBloqueo(TipoDeSolicitud $tipo, EstadoDeSolicitud $resultado): string`:
  - Oposicion y (Acogida o AcogidaParcial) → `'El bloqueo del tratamiento queda definitivo. '.$this->texto()`
  - (Oposicion o Supresion) y Rechazada → `'Se levanta el bloqueo provisional del tratamiento.'`
  - Supresion y AcogidaParcial → `'Cesa el tratamiento de las finalidades que no obligan a conservar. '.$this->texto()`
  - cualquier otro caso → `''`.
- `src/Privacidad/SelloDeResolucion.php` — `final class SelloDeResolucion` (marcar `@internal` en el docblock), de
  instancia, constructor `__construct(private RegistroDeEvidencia $evidencia)`:
  - `exigirFundamento(string $fundamento, string $prefijo = ''): void` — `trim === ''` → `ResolucionInvalida($prefijo.'Toda resolución debe ir fundada.')`.
  - `exigirPendiente(Solicitud $s): void` — resuelta → `ResolucionInvalida('Una solicitud resuelta no se vuelve a resolver.')`.
  - `exigirTipo(Solicitud $s, TipoDeSolicitud $tipo): void` — distinto → `ResolucionInvalida('Esta acción es solo para solicitudes de '.mb_strtolower($tipo->etiqueta()).'.')`.
  - `titularVigente(Solicitud $s): Model&TitularDeDatos` — `titular_id` null o relación que no es `Model&TitularDeDatos`
    → `ResolucionInvalida('La solicitud no tiene un titular vigente en este sistema.')`.
  - `registrar(Solicitud $s, string $evento, array $datos = []): void` — llama a `$this->evidencia->registrar($evento,
    ['solicitud_id' => (int) $s->getKey()] + $datos, $titularOnull)`; el titular es `$s->titular` si es
    `Model&TitularDeDatos`, si no `null`.
  - `sellar(Solicitud $s, EstadoDeSolicitud $resultado, string $fundamento): void` — `forceFill(['estado' => $resultado,
    'fundamento_resolucion' => $fundamento, 'resuelta_en' => now()])->save()`; `registrar($s, 'solicitud.'.$resultado->value)`;
    luego el efecto de bloqueo: si `$s->tipo->bloqueaProvisionalmente()` y Rechazada → `registrar($s, 'bloqueo.levantado')`;
    si `tipo === Oposicion` y (Acogida o AcogidaParcial) → `registrar($s, 'bloqueo.definitivo')`.

Test `tests/Feature/Arcop/PiezasDelCierreTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\Ciclo\AlcanceDelCese;
use Hefesto\Shared\Privacidad\Ciclo\ResultadosDisponibles;
use Hefesto\Shared\Privacidad\Ciclo\SeparacionDeFunciones;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\ResultadoDePropagacion;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Fixtures\Arcop\Escenario;

beforeEach(fn () => Escenario::preparar());

it('ofrece solo el rechazo manual para rectificaciones y supresiones', function () {
    expect(array_keys(ResultadosDisponibles::para(TipoDeSolicitud::Rectificacion)))->toBe(['rechazada'])
        ->and(array_keys(ResultadosDisponibles::para(TipoDeSolicitud::Supresion)))->toBe(['rechazada'])
        ->and(array_keys(ResultadosDisponibles::para(TipoDeSolicitud::Acceso)))->toBe(['acogida', 'acogida_parcial', 'rechazada'])
        ->and(ResultadosDisponibles::nota(TipoDeSolicitud::Rectificacion))->not->toBeNull()
        ->and(ResultadosDisponibles::nota(TipoDeSolicitud::Supresion))->not->toBeNull()
        ->and(ResultadosDisponibles::nota(TipoDeSolicitud::Portabilidad))->toBeNull();
    foreach (TipoDeSolicitud::cases() as $tipo) {
        expect(array_intersect(array_keys(ResultadosDisponibles::para($tipo)), ['recibida', 'en_tramite']))->toBe([]);
    }
});

it('advierte sin impedir cuando resuelve quien recibió', function () {
    $s = Escenario::solicitud(Escenario::persona(), extra: ['user_registro_id' => 7]);
    expect(SeparacionDeFunciones::advertencia($s, 7))->toContain('Esta solicitud la recibiste tú')
        ->and(SeparacionDeFunciones::advertencia($s, '7'))->toContain('Esta solicitud la recibiste tú')
        ->and(SeparacionDeFunciones::advertencia($s, 8))->toBeNull()
        ->and(SeparacionDeFunciones::advertencia($s, null))->toBeNull();
    $sinRegistro = Escenario::solicitud(Escenario::persona());
    expect(SeparacionDeFunciones::advertencia($sinRegistro, 7))->toBeNull();
});

it('dice qué deja de hacer el sistema ante un bloqueo, o que no lo declaró', function () {
    foreach ([null, '', '   '] as $vacio) {
        $alcance = new AlcanceDelCese($vacio);
        expect($alcance->declarado())->toBeFalse()->and($alcance->texto())->toContain('no declaró');
    }
    $declarado = new AlcanceDelCese('  Deja de enviar avisos comerciales  ');
    expect($declarado->texto())->toBe('Deja de enviar avisos comerciales')
        ->and($declarado->efectoSobreElBloqueo(TipoDeSolicitud::Oposicion, EstadoDeSolicitud::Acogida))->toContain('Deja de enviar avisos comerciales')
        ->and((new AlcanceDelCese(null))->efectoSobreElBloqueo(TipoDeSolicitud::Oposicion, EstadoDeSolicitud::Acogida))->toContain('no declaró')
        ->and($declarado->efectoSobreElBloqueo(TipoDeSolicitud::Oposicion, EstadoDeSolicitud::Rechazada))->toContain('Se levanta')
        ->and($declarado->efectoSobreElBloqueo(TipoDeSolicitud::Acceso, EstadoDeSolicitud::Acogida))->toBe('');
});

it('distingue las tres respuestas posibles de un maestro de personas', function () {
    $ok = ResultadoDePropagacion::aceptada();
    $no = ResultadoDePropagacion::rechazada('el maestro dijo que no');
    $nadie = ResultadoDePropagacion::noCorrespondia('no hay maestro');
    expect($ok->loAceptoElMaestro())->toBeTrue()->and($ok->fueRechazada())->toBeFalse()->and($ok->motivo)->toBeNull()
        ->and($no->loAceptoElMaestro())->toBeFalse()->and($no->fueRechazada())->toBeTrue()->and($no->motivo)->toBe('el maestro dijo que no')
        ->and($nadie->loAceptoElMaestro())->toBeFalse()->and($nadie->fueRechazada())->toBeFalse()->and($nadie->motivo)->toBe('no hay maestro');
    expect(fn () => ResultadoDePropagacion::noCorrespondia('  '))->toThrow(InvalidArgumentException::class);
});
```

Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l4-2 1 --rojo 'vendor/bin/pest tests/Feature/Arcop/PiezasDelCierreTest.php'`
Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l4-2 1 'vendor/bin/pest tests/Feature/Arcop && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
Commit: `git commit --only -- src/Privacidad tests/Feature/Arcop -m "Agregar las reglas comunes para cerrar una solicitud ARCOP"`.

## Tarea 2: servicio `Solicitudes`

Archivo `src/Privacidad/Solicitudes.php` — `final class Solicitudes`, constructor
`__construct(private SelloDeResolucion $sello, private \Illuminate\Contracts\Auth\Factory $auth)` (lo resuelve el
contenedor, sin binding):

```php
public function registrar(
    Model&TitularDeDatos $titular,
    TipoDeSolicitud $tipo,
    string $detalle,
    ResultadoVerificacion $verificacion,
    Solicitante $solicitante = Solicitante::Titular,
    ?string $acreditacionPath = null,
): Solicitud
public function tomar(Solicitud $s): void
public function acoger(Solicitud $s, string $fundamento): void
public function acogerParcialmente(Solicitud $s, string $fundamento): void
public function rechazar(Solicitud $s, string $fundamento): void
```

`registrar`, en este orden y SIN escribir nada hasta el paso 4:
1. `! $verificacion->verificada` → `IdentidadNoVerificada('No se pudo verificar la identidad del titular: '.($verificacion->motivo ?? 'el verificador no dio un motivo').'.')`.
2. `$titular->fechaNacimientoTitular() === null` → `EdadNoAcreditada('Falta acreditar la fecha de nacimiento del titular: sin ella no se puede saber si es menor de edad.')`.
   Si `Carbon::instance($fecha)->diffInYears(now()) < 18` (usa `(int) floor(...)` o `->age`) y
   `$solicitante !== Solicitante::RepresentanteLegal` → `RepresentacionRequerida('El titular es menor de edad: la solicitud tiene que ejercerla su representante legal.')`.
3. `$solicitante->exigeAcreditarRepresentacion()` y (`$acreditacionPath === null` o `trim === ''`) →
   `RepresentacionNoAcreditada('Quien presenta en nombre del titular tiene que acompañar el documento que acredita la representación.')`.
4. `DB::transaction`: crea la `Solicitud` con `sistema = (string) config('privacidad.sistema')`, morph del titular
   (`titular_id` como string), `tipo`, `estado = Recibida`, `solicitante`, `detalle`, `acreditacion_path`,
   `verificacion_identidad = ['metodo' => $verificacion->metodo, 'evidencia' => $verificacion->evidencia]`,
   `user_registro_id = auth()->id()` (null sin sesión), `recibida_en = now()`, `vence_en = now()->addDays($plazo)`.
   `$plazo = (int) config('privacidad.plazo_respuesta_dias', 30)`; si es menor que 1, usa 30.
   Luego `$this->sello->registrar($s, 'solicitud.registrada', ['tipo' => $tipo->value])` y, si
   `$tipo->bloqueaProvisionalmente()`, `$this->sello->registrar($s, 'bloqueo.aplicado')`.
   Nunca pongas la clave ni el documento del titular en `datos`.

`tomar`: estado distinto de `Recibida` → `ResolucionInvalida('Solo una solicitud recibida se puede tomar.')`; si no,
`forceFill(['estado' => EnTramite, 'user_tramite_id' => auth()->id()])->save()` y `sello->registrar($s, 'solicitud.en_tramite')`.

`acoger`/`acogerParcialmente`/`rechazar` delegan en un privado `resolver(Solicitud $s, EstadoDeSolicitud $r, string $f)`:
`sello->exigirFundamento($f)`; `sello->exigirPendiente($s)`; si `! array_key_exists($r->value, ResultadosDisponibles::para($s->tipo))`
→ `ResolucionInvalida('Ese resultado no está disponible para esta solicitud. '.(ResultadosDisponibles::nota($s->tipo) ?? ''))`;
luego `DB::transaction(fn () => $this->sello->sellar($s, $r, $f))`.

Test `tests/Feature/Arcop/SolicitudesTest.php`:

```php
<?php

declare(strict_types=1);

use Carbon\Carbon;
use Hefesto\Shared\Privacidad\EdadNoAcreditada;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\IdentidadNoVerificada;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Privacidad\Modelos\Solicitud;
use Hefesto\Shared\Privacidad\RepresentacionNoAcreditada;
use Hefesto\Shared\Privacidad\RepresentacionRequerida;
use Hefesto\Shared\Privacidad\ResolucionInvalida;
use Hefesto\Shared\Privacidad\ResultadoVerificacion;
use Hefesto\Shared\Privacidad\Solicitante;
use Hefesto\Shared\Privacidad\SolicitudRechazada;
use Hefesto\Shared\Privacidad\Solicitudes;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Fixtures\Arcop\Escenario;
use Illuminate\Auth\GenericUser;

beforeEach(function () {
    Carbon::setTestNow('2026-11-23 10:00:00');
    Escenario::preparar();
});

afterEach(fn () => Carbon::setTestNow());

function eventosArcop(): array
{
    return EntradaBitacora::query()->orderBy('id')->pluck('evento')->all();
}

it('registra una solicitud recibida con su plazo y una sola entrada de bitácora', function () {
    $this->actingAs(new GenericUser(['id' => 7]));
    $ana = Escenario::persona();
    $s = app(Solicitudes::class)->registrar($ana, TipoDeSolicitud::Acceso, 'Quiero mis datos', new ResultadoVerificacion(true, 'cedula', ['folio' => 'F-1']));

    $s = $s->fresh();
    expect($s->estado)->toBe(EstadoDeSolicitud::Recibida)
        ->and($s->sistema)->toBe('pruebas')
        ->and($s->vence_en->toDateTimeString())->toBe('2026-12-23 10:00:00')
        ->and($s->user_registro_id)->toBe(7)
        ->and($s->solicitante)->toBe(Solicitante::Titular)
        ->and($s->verificacion_identidad)->toBe(['metodo' => 'cedula', 'evidencia' => ['folio' => 'F-1']])
        ->and($s->titular->getKey())->toBe($ana->getKey());
    $entrada = EntradaBitacora::query()->where('datos->solicitud_id', $s->getKey())->sole();
    expect($entrada->evento)->toBe('solicitud.registrada')
        ->and(json_encode($entrada->datos))->not->toContain('Padrón 12345');
});

it('funciona con cuatro argumentos y sin sesión', function () {
    $s = app(Solicitudes::class)->registrar(Escenario::persona(), TipoDeSolicitud::Portabilidad, 'd', new ResultadoVerificacion(true, 'm'));
    expect($s->fresh()->user_registro_id)->toBeNull()->and($s->fresh()->acreditacion_path)->toBeNull();
});

it('rechaza antes de escribir nada', function (Closure $caso, string $clase, string $fragmento) {
    try {
        $caso();
        $this->fail('debía lanzar '.$clase);
    } catch (SolicitudRechazada $e) {
        expect($e)->toBeInstanceOf($clase)->and($e->getMessage())->toContain($fragmento);
    }
    expect(Solicitud::count())->toBe(0)->and(EntradaBitacora::count())->toBe(0);
})->with([
    'identidad' => [fn () => app(Solicitudes::class)->registrar(Escenario::persona(), TipoDeSolicitud::Acceso, 'd', ResultadoVerificacion::fallida('padron', 'el padrón presentado no corresponde al titular')), IdentidadNoVerificada::class, 'el padrón presentado no corresponde al titular'],
    'sin fecha' => [fn () => app(Solicitudes::class)->registrar(Escenario::persona(['fecha_nacimiento' => null]), TipoDeSolicitud::Acceso, 'd', new ResultadoVerificacion(true, 'm')), EdadNoAcreditada::class, 'fecha de nacimiento'],
    'menor solo' => [fn () => app(Solicitudes::class)->registrar(Escenario::persona(['fecha_nacimiento' => '2012-01-01']), TipoDeSolicitud::Acceso, 'd', new ResultadoVerificacion(true, 'm')), RepresentacionRequerida::class, 'representante legal'],
    'menor con apoderado' => [fn () => app(Solicitudes::class)->registrar(Escenario::persona(['fecha_nacimiento' => '2012-01-01']), TipoDeSolicitud::Acceso, 'd', new ResultadoVerificacion(true, 'm'), Solicitante::Apoderado, 'acreditaciones/x.pdf'), RepresentacionRequerida::class, 'representante legal'],
    'apoderado sin documento' => [fn () => app(Solicitudes::class)->registrar(Escenario::persona(), TipoDeSolicitud::Acceso, 'd', new ResultadoVerificacion(true, 'm'), Solicitante::Apoderado), RepresentacionNoAcreditada::class, 'documento'],
]);

it('acepta al representante legal de un menor con su documento', function () {
    $s = app(Solicitudes::class)->registrar(Escenario::persona(['fecha_nacimiento' => '2012-01-01']), TipoDeSolicitud::Acceso, 'd', new ResultadoVerificacion(true, 'm'), Solicitante::RepresentanteLegal, 'acreditaciones/abc.pdf');
    expect($s->fresh()->acreditacion_path)->toBe('acreditaciones/abc.pdf')
        ->and($s->fresh()->solicitante)->toBe(Solicitante::RepresentanteLegal);
});

it('bloquea provisionalmente el tratamiento al recibir una oposición', function () {
    app(Solicitudes::class)->registrar(Escenario::persona(), TipoDeSolicitud::Oposicion, 'd', new ResultadoVerificacion(true, 'm'));
    expect(eventosArcop())->toBe(['solicitud.registrada', 'bloqueo.aplicado']);
});

it('toma solo una solicitud recibida', function () {
    $this->actingAs(new GenericUser(['id' => 9]));
    $s = Escenario::solicitud(Escenario::persona());
    app(Solicitudes::class)->tomar($s);
    expect($s->fresh()->estado)->toBe(EstadoDeSolicitud::EnTramite)
        ->and($s->fresh()->user_tramite_id)->toBe(9)
        ->and(eventosArcop())->toBe(['solicitud.en_tramite']);
    expect(fn () => app(Solicitudes::class)->tomar($s->fresh()))->toThrow(ResolucionInvalida::class);
    expect($s->fresh()->estado)->toBe(EstadoDeSolicitud::EnTramite);
});

it('exige fundamento para resolver y no cambia el estado sin él', function () {
    $s = Escenario::solicitud(Escenario::persona());
    expect(fn () => app(Solicitudes::class)->acoger($s, '   '))->toThrow(ResolucionInvalida::class, 'Toda resolución debe ir fundada');
    expect($s->fresh()->estado)->toBe(EstadoDeSolicitud::Recibida)->and(EntradaBitacora::count())->toBe(0);
});

it('acoge directamente desde recibida y sella la resolución', function () {
    $s = Escenario::solicitud(Escenario::persona());
    app(Solicitudes::class)->acoger($s, 'Se entregó la información');
    $s = $s->fresh();
    expect($s->estado)->toBe(EstadoDeSolicitud::Acogida)
        ->and($s->fundamento_resolucion)->toBe('Se entregó la información')
        ->and($s->resuelta_en)->not->toBeNull()
        ->and(eventosArcop())->toBe(['solicitud.acogida']);
    expect(fn () => app(Solicitudes::class)->rechazar($s, 'tarde'))->toThrow(ResolucionInvalida::class);
});

it('no deja acoger a mano una rectificación ni una supresión', function (TipoDeSolicitud $tipo) {
    $s = Escenario::solicitud(Escenario::persona(), $tipo);
    expect(fn () => app(Solicitudes::class)->acoger($s, 'f'))->toThrow(ResolucionInvalida::class);
    expect(fn () => app(Solicitudes::class)->acogerParcialmente($s, 'f'))->toThrow(ResolucionInvalida::class);
    app(Solicitudes::class)->rechazar($s, 'no procede');
    expect($s->fresh()->estado)->toBe(EstadoDeSolicitud::Rechazada);
})->with([TipoDeSolicitud::Rectificacion, TipoDeSolicitud::Supresion]);

it('vuelve definitivo el bloqueo de una oposición acogida y lo levanta si se rechaza', function () {
    $acogida = Escenario::solicitud(Escenario::persona(), TipoDeSolicitud::Oposicion);
    app(Solicitudes::class)->acoger($acogida, 'procede');
    $rechazada = Escenario::solicitud(Escenario::persona(), TipoDeSolicitud::Oposicion);
    app(Solicitudes::class)->rechazar($rechazada, 'no procede');
    expect(eventosArcop())->toBe(['solicitud.acogida', 'bloqueo.definitivo', 'solicitud.rechazada', 'bloqueo.levantado']);
});
```

Rojo: `verificar.sh rl-l4-2 2 --rojo 'vendor/bin/pest tests/Feature/Arcop/SolicitudesTest.php'`
Verde: `verificar.sh rl-l4-2 2 'vendor/bin/pest tests/Feature/Arcop && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
(`verificar.sh` = `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`.)
Commit: `git commit --only -- src/Privacidad tests/Feature/Arcop -m "Agregar el servicio que registra, toma y resuelve solicitudes ARCOP"`.

## Tarea 3: `Rectificaciones`

Archivos:
- `src/Privacidad/Contratos/PropagaRectificacion.php`:
  ```php
  interface PropagaRectificacion
  {
      /** @param array<string, mixed> $cambios */
      public function propagar(Model&TitularDeDatos $titular, array $cambios, Solicitud $solicitud): ResultadoDePropagacion;
  }
  ```
- `src/Privacidad/RectificacionSoloLocal.php` — `final class ... implements PropagaRectificacion`; devuelve
  `ResultadoDePropagacion::noCorrespondia('Este sistema no tiene un maestro de personas: la rectificación se aplicó solo aquí.')`.
- `src/HefestoSharedServiceProvider.php`: dentro de `registrarDerechosDelTitular()` (y en ningún otro lugar) agrega
  `$this->app->bindIf(\Hefesto\Shared\Privacidad\Contratos\PropagaRectificacion::class, \Hefesto\Shared\Privacidad\RectificacionSoloLocal::class);`.
- `src/Privacidad/Rectificaciones.php` — `final class`, constructor `(private SelloDeResolucion $sello, private PropagaRectificacion $propagador)`:
  `aplicar(Solicitud $s, array $cambios, string $fundamento): void`, en este orden:
  1. `sello->exigirTipo($s, Rectificacion)`; `sello->exigirPendiente($s)`;
     `sello->exigirFundamento($fundamento, 'El módulo no acoge una rectificación sin fundamento. ')`;
     `$titular = sello->titularVigente($s)`.
  2. `$cambios === []` → `ResolucionInvalida('No hay cambios que aplicar: acoger una rectificación vacía certificaría una corrección que no se hizo.')`.
  3. Claves fuera de `$titular->camposRectificables()` → `ResolucionInvalida('Estos campos no se pueden rectificar: '.implode(', ', $sobrantes).'.')`.
  4. `try { $r = $this->propagador->propagar($titular, $cambios, $s); } catch (\Throwable $e) { sello->registrar($s, 'rectificacion.fallida', ['motivo' => 'el maestro de personas no respondió']); throw $e; }`
     Si `$r->fueRechazada()`: `sello->registrar($s, 'rectificacion.fallida', ['motivo' => $r->motivo])` y
     `throw new RectificacionNoPropagada('El maestro de personas rechazó la rectificación: '.$r->motivo)`.
  5. `DB::transaction`: `$titular->forceFill($cambios)->save()`; `sello->registrar($s, 'rectificacion.aplicada', ['campos' => array_keys($cambios)])`;
     `sello->sellar($s, Acogida, $fundamento)`.

Test `tests/Feature/Arcop/RectificacionesTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\Contratos\PropagaRectificacion;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Privacidad\Modelos\Solicitud;
use Hefesto\Shared\Privacidad\RectificacionNoPropagada;
use Hefesto\Shared\Privacidad\RectificacionSoloLocal;
use Hefesto\Shared\Privacidad\Rectificaciones;
use Hefesto\Shared\Privacidad\ResolucionInvalida;
use Hefesto\Shared\Privacidad\ResultadoDePropagacion;
use Hefesto\Shared\Privacidad\SolicitudRechazada;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Fixtures\Arcop\Escenario;
use Illuminate\Database\Eloquent\Model;

beforeEach(fn () => Escenario::preparar());

it('aplica los cambios al titular, acoge y deja traza sin los valores', function () {
    $ana = Escenario::persona(['correo' => 'a@ejemplo.test']);
    $s = Escenario::solicitud($ana, TipoDeSolicitud::Rectificacion);
    app(Rectificaciones::class)->aplicar($s, ['correo' => 'b@ejemplo.test'], 'El titular acreditó su correo');
    expect($ana->fresh()->correo)->toBe('b@ejemplo.test')
        ->and($s->fresh()->estado)->toBe(EstadoDeSolicitud::Acogida)
        ->and($s->fresh()->estado->esAcogida())->toBeTrue();
    $aplicada = EntradaBitacora::query()->where('evento', 'rectificacion.aplicada')->sole();
    expect($aplicada->datos['campos'])->toBe(['correo'])
        ->and(json_encode($aplicada->datos))->not->toContain('b@ejemplo.test')
        ->and(EntradaBitacora::query()->where('evento', 'solicitud.acogida')->count())->toBe(1);
    expect(app(PropagaRectificacion::class))->toBeInstanceOf(RectificacionSoloLocal::class);
});

it('rechaza rectificaciones inválidas sin tocar nada', function (Closure $preparar, array $cambios, string $fundamento) {
    $ana = Escenario::persona(['correo' => 'a@ejemplo.test']);
    $s = $preparar($ana);
    expect(fn () => app(Rectificaciones::class)->aplicar($s, $cambios, $fundamento))->toThrow(ResolucionInvalida::class);
    expect($ana->fresh()->correo)->toBe('a@ejemplo.test')
        ->and($s->fresh()->estado->estaResuelta())->toBeFalse();
})->with([
    'lista vacía' => [fn ($t) => Escenario::solicitud($t, TipoDeSolicitud::Rectificacion), [], 'f'],
    'campo no rectificable' => [fn ($t) => Escenario::solicitud($t, TipoDeSolicitud::Rectificacion), ['documento' => 'x'], 'f'],
    'sin fundamento' => [fn ($t) => Escenario::solicitud($t, TipoDeSolicitud::Rectificacion), ['correo' => 'b@ejemplo.test'], '  '],
    'otro tipo' => [fn ($t) => Escenario::solicitud($t, TipoDeSolicitud::Acceso), ['correo' => 'b@ejemplo.test'], 'f'],
]);

it('no aplica nada si el maestro de personas rechaza o falla', function (Closure $respuesta, string $clase) {
    app()->instance(PropagaRectificacion::class, new class($respuesta) implements PropagaRectificacion {
        public function __construct(private Closure $respuesta) {}
        public function propagar(Model $titular, array $cambios, Solicitud $solicitud): ResultadoDePropagacion
        {
            return ($this->respuesta)();
        }
    });
    $ana = Escenario::persona(['correo' => 'a@ejemplo.test']);
    $s = Escenario::solicitud($ana, TipoDeSolicitud::Rectificacion);
    expect(fn () => app(Rectificaciones::class)->aplicar($s, ['correo' => 'b@ejemplo.test'], 'f'))->toThrow($clase);
    expect($ana->fresh()->correo)->toBe('a@ejemplo.test')
        ->and($s->fresh()->estado)->toBe(EstadoDeSolicitud::Recibida)
        ->and(EntradaBitacora::query()->where('evento', 'rectificacion.fallida')->count())->toBe(1);
})->with([
    'rechazo' => [fn () => ResultadoDePropagacion::rechazada('RUN inexistente'), RectificacionNoPropagada::class],
    'caída' => [fn () => throw new RuntimeException('sin red'), RuntimeException::class],
]);

it('la negativa de propagación es una solicitud rechazada para los paneles', function () {
    expect(is_subclass_of(RectificacionNoPropagada::class, SolicitudRechazada::class))->toBeTrue();
});
```

Nota PHPStan: la clase anónima del test tipa `Model $titular` (más amplio que `Model&TitularDeDatos`, contravarianza
válida). Si PHPStan analiza `tests/`, eso pasa.

Rojo: `verificar.sh rl-l4-2 3 --rojo 'vendor/bin/pest tests/Feature/Arcop/RectificacionesTest.php'`
Verde: `verificar.sh rl-l4-2 3 'vendor/bin/pest tests/Feature/Arcop && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
Commit: `git commit --only -- src/Privacidad src/HefestoSharedServiceProvider.php tests/Feature/Arcop -m "Agregar la rectificación ARCOP con propagación declarable al maestro de personas"`.

## Tarea 4: `EntregaDeCopia` y `ExportacionDeDatos`

Archivos:
- `src/Privacidad/Ciclo/EntregaDeCopia.php` — `final class`, estáticos:
  `porQueNo(Solicitud $s): ?string`, primera regla que falla:
  1. tipo no es Acceso ni Portabilidad → `'Este derecho no da copia de los datos: la entregan solo el acceso y la portabilidad.'`
  2. estado Rechazada → `'La solicitud fue rechazada: no procede entregar copia de los datos.'`
  3. `EtiquetaDeTitular::estaAnonimizada($s)` o el titular ya no existe → `'El titular ya no está vigente en este sistema: no hay datos que entregar.'`
  si ninguna falla, `null`. `procede(Solicitud $s): bool` = `porQueNo($s) === null`.
- `src/Privacidad/ExportacionDeDatos.php` — `class ExportacionDeDatos` (**NO final**, los paneles la mockean),
  constructor `(private SelloDeResolucion $sello)`. `paraSolicitud(Solicitud $s): array`:
  1. `EntregaDeCopia::porQueNo($s)` no nulo → `ResolucionInvalida(<ese motivo>)`.
  2. `($s->verificacion_identidad['metodo'] ?? '') === ''` → `ResolucionInvalida('La solicitud no tiene la identidad del titular verificada.')`.
  3. Arma el expediente (estructura fija, versión `1`), luego `sello->registrar($s, 'datos.exportados')` y lo devuelve.
     NO cambia el estado de la solicitud.
  ```php
  [
      'formato' => 'hefesto.privacidad.expediente/1',
      'generado_en' => now()->toIso8601String(),
      'sistema' => (string) config('privacidad.sistema'),
      'solicitud' => ['id' => (int) $s->getKey(), 'tipo' => $s->tipo->value, 'estado' => $s->estado->value,
                      'recibida_en' => $s->recibida_en->toIso8601String(), 'vence_en' => $s->vence_en->toIso8601String()],
      'titular' => ['etiqueta' => EtiquetaDeTitular::de($titular)],
      'datos_personales' => $titular->exportarDatosPersonales(),
      'tratamiento' => <lista de ['evento' => string, 'ocurrido_en' => ISO 8601] de EntradaBitacora con el mismo
                        sistema, titular_type y titular_id del titular, orden ocurrido_en e id; SIN el campo datos>,
  ]
  ```
  Documenta esta estructura en el docblock de la clase (es contrato con el titular).

Test `tests/Feature/Arcop/CopiaDeDatosTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\Ciclo\EntregaDeCopia;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\ExportacionDeDatos;
use Hefesto\Shared\Privacidad\Modelos\EntradaBitacora;
use Hefesto\Shared\Privacidad\ResolucionInvalida;
use Hefesto\Shared\Privacidad\ResultadoVerificacion;
use Hefesto\Shared\Privacidad\Solicitudes;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Fixtures\Arcop\Escenario;

beforeEach(fn () => Escenario::preparar());

it('decide cuándo procede entregar copia de los datos', function () {
    $ana = Escenario::persona();
    expect(EntregaDeCopia::procede(Escenario::solicitud($ana)))->toBeTrue()
        ->and(EntregaDeCopia::porQueNo(Escenario::solicitud($ana)))->toBeNull()
        ->and(EntregaDeCopia::procede(Escenario::solicitud($ana, TipoDeSolicitud::Portabilidad, EstadoDeSolicitud::Acogida)))->toBeTrue()
        ->and(EntregaDeCopia::porQueNo(Escenario::solicitud($ana, TipoDeSolicitud::Supresion)))->toContain('solo el acceso y la portabilidad')
        ->and(EntregaDeCopia::procede(Escenario::solicitud($ana, estado: EstadoDeSolicitud::Rechazada)))->toBeFalse()
        ->and(EntregaDeCopia::porQueNo(Escenario::solicitud($ana, extra: ['titular_id' => null])))->not->toBeNull();
});

it('exporta el expediente sin sellar la solicitud y deja traza', function () {
    $ana = Escenario::persona();
    $s = app(Solicitudes::class)->registrar($ana, TipoDeSolicitud::Acceso, 'd', new ResultadoVerificacion(true, 'cedula'));
    $expediente = app(ExportacionDeDatos::class)->paraSolicitud($s->fresh());

    expect($expediente['formato'])->toBe('hefesto.privacidad.expediente/1')
        ->and($expediente['solicitud']['id'])->toBe((int) $s->getKey())
        ->and($expediente['datos_personales']['nombre'])->toBe('Ana Reyes Soto')
        ->and($expediente['titular']['etiqueta'])->toBe('Ana Reyes Soto (Padrón 12345)')
        ->and(array_column($expediente['tratamiento'], 'evento'))->toBe(['solicitud.registrada'])
        ->and(array_keys($expediente['tratamiento'][0]))->toBe(['evento', 'ocurrido_en'])
        ->and(json_encode($expediente, JSON_THROW_ON_ERROR))->toBeString()
        ->and($s->fresh()->estado)->toBe(EstadoDeSolicitud::Recibida)
        ->and(EntradaBitacora::query()->where('evento', 'datos.exportados')->where('datos->solicitud_id', $s->getKey())->count())->toBe(1);
});

it('niega la copia cuando no procede', function (TipoDeSolicitud $tipo, EstadoDeSolicitud $estado) {
    $s = Escenario::solicitud(Escenario::persona(), $tipo, $estado);
    expect(fn () => app(ExportacionDeDatos::class)->paraSolicitud($s))->toThrow(ResolucionInvalida::class);
    expect(EntradaBitacora::count())->toBe(0);
})->with([
    [TipoDeSolicitud::Supresion, EstadoDeSolicitud::Recibida],
    [TipoDeSolicitud::Acceso, EstadoDeSolicitud::Rechazada],
]);

it('se puede reemplazar por un doble en las pruebas de los paneles', function () {
    expect((new ReflectionClass(ExportacionDeDatos::class))->isFinal())->toBeFalse();
});
```

Rojo: `verificar.sh rl-l4-2 4 --rojo 'vendor/bin/pest tests/Feature/Arcop/CopiaDeDatosTest.php'`
Verde: `verificar.sh rl-l4-2 4 'vendor/bin/pest tests/Feature/Arcop && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
Commit: `git commit --only -- src/Privacidad tests/Feature/Arcop -m "Agregar la entrega de copia de los datos del titular"`.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l4-2 final 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && ! grep -rniE "(^|[^[:alpha:]])muni|graneros" src tests database && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

## Fuera de alcance

- `Supresiones`, `PropagaSupresion`, `SupresionSoloLocal`, `ResultadoDeSupresion`, `PreviaDeSupresion`,
  `ResumenDeSupresion` y el disco de evidencia: plan `rl-l4-3`.
- Archivos de L0 y de `rl-l4-1`, salvo agregar una línea `bindIf` dentro de `registrarDerechosDelTitular()` del proveedor.
- Consentimientos, textos y finalidades (L3). Panel ARCOP (L5). Push, PR, CI y versiones (los hace el arquitecto).

PLAN_LISTO
