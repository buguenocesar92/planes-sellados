# Plan rl-l4-1: derechos ARCOP, parte 1: enums, excepciones, verificación, modelo `Solicitud` y plazos

Repo: `hefesto/laravel-shared`, reescritura limpia (repo sin historia). Este plan es AUTOCONTENIDO: no hay otro código de
referencia que leer. Prohibido usar en código, comentarios o textos las palabras «muni», «municipal» o «Graneros».

## Diagnóstico

El paquete nuevo todavía no tiene el módulo de derechos ARCOP (acceso, rectificación, supresión, oposición y
portabilidad). Lo que sigue es el contrato que exigen los sistemas que lo usan (citas de los consumidores, solo
como evidencia del contrato; NO están en este repo):

- `hefesto-laravel-ui:src/Filament/Privacidad/SolicitudResource.php:321-335`: `match` exhaustivos SIN `default` sobre
  `TipoDeSolicitud` y `EstadoDeSolicitud` → cada enum tiene EXACTAMENTE 5 casos.
- `hefesto-laravel-arcop-panel:src/Vista/Semaforo.php:28-35`: `match` exhaustivo sobre `EstadoDePlazo` → exactamente 4.
- `hefesto-laravel-arcop-panel:src/Http/Controllers/SolicitudesController.php:30,46-52`: filtra con
  `where('estado', '<string>')` y llama DIRECTO `$q->getModel()->scopeVencidas($q)`, `scopePorVencer`,
  `scopePendientes` → los scopes deben existir como métodos públicos con prefijo `scope` (no `#[Scope]`).
- `hefesto-laravel-arcop-panel:tests/AislamientoDeRutasTest.php`: espera `Solicitud::count() === 1` con una única fila
  de otro sistema → el modelo NO tiene global scope por `sistema`.
- `hefesto-laravel-ui:tests/PanelArcopTest.php:297-308`: `Solicitud::create([...])` con `sistema`, `titular_type`,
  `titular_id`, `tipo`, `estado`, `recibida_en`, `vence_en`, `detalle`, `verificacion_identidad`, `solicitante`.
- `hefesto-laravel-arcop-panel:src/Http/Controllers/RecepcionController.php:173` y `AccionesController.php:151`:
  capturan solo `SolicitudRechazada` y muestran `getMessage()` → toda negativa hereda de ella.
- `hefesto-laravel-ui:src/Filament/Privacidad/SolicitudResource.php:254-267`: instancia
  `new DiscoEvidenciaNoConfigurado(string $mensaje)`.
- `hefesto-laravel-ui:tests/PanelArcopTest.php:68`: `new ResultadoVerificacion(true, 'metodo')` con 2 argumentos.
- `hefesto-laravel-ui:tests/PanelArcopTest.php:139`: `EtiquetaDeTitular::de($t) === 'Ana Reyes Soto (Padrón 12345)'`.
- `hefesto-laravel-ui:src/Filament/Privacidad/SolicitudResource.php:366-371`: semáforo (`PlazoLegal`), filtro y scopes
  deben decir lo mismo sobre la misma solicitud.

Precondiciones que entrega el carril L0 (ya están en el repo; NO las crees ni las cambies salvo lo indicado):
`composer.json`, `src/HefestoSharedServiceProvider.php` (con los métodos privados vacíos `registrarDerechosDelTitular()`
y `arrancarDerechosDelTitular()`, que son de este carril), `config/privacidad.php` (`sistema`, `disco_evidencia`,
`plazo_respuesta_dias` = 30), `src/Privacidad/Contratos/{TitularDeDatos,BuscaTitulares,RegistroDeEvidencia}.php`,
`src/Privacidad/Bitacora.php` (`desvincular()`, `static resolverDisco(): string`),
`src/Privacidad/DiscoEvidenciaNoConfigurado.php` (`extends \RuntimeException`), `src/Privacidad/Modelos/EntradaBitacora.php`,
la tabla `privacidad_bitacora`, `tests/TestCase.php` (carga las migraciones de `tests/Fixtures/migrations`) y
`tests/Pest.php` con `pest()->extend(TestCase::class)->use(RefreshDatabase::class)->in(__DIR__)` (todo `tests/` usa
`TestCase` y `RefreshDatabase`); los tests de este plan van bajo `tests/Feature/Arcop/`. PHPStan analiza `src`, `config` y `database`.
Compruébalo antes de empezar:
`test -f src/Privacidad/Contratos/TitularDeDatos.php && test -f src/Privacidad/DiscoEvidenciaNoConfigurado.php && grep -q "registrarDerechosDelTitular" src/HefestoSharedServiceProvider.php && grep -q "RefreshDatabase" tests/Pest.php && echo OK`.

`TitularDeDatos` tiene exactamente estos 7 métodos (no la modifiques):
`titularNombre(): string`, `titularDocumento(): string`, `exportarDatosPersonales(): array`,
`purgarDatosSensibles(): void`, `anonimizar(): void`, `camposRectificables(): array`,
`fechaNacimientoTitular(): ?\DateTimeInterface`.

## Decisiones

1. Valores de enum snake_case sin tildes (columna compartida; se fijan aquí y no cambian):
   `TipoDeSolicitud`: `acceso`, `rectificacion`, `supresion`, `oposicion`, `portabilidad`.
   `EstadoDeSolicitud`: `recibida`, `en_tramite`, `acogida`, `acogida_parcial`, `rechazada`.
   `Solicitante`: `titular`, `apoderado`, `representante_legal`.
   `EstadoDePlazo`: `resuelta`, `vencida`, `por_vencer`, `en_plazo`.
2. `esAcogida()` es verdadero SOLO para `Acogida` (ningún consumidor exige incluir la parcial; lo estricto evita
   declarar como cumplido un derecho cumplido a medias).
3. «Por vencer» = pendiente con `vence_en` entre ahora y ahora + 5 días, ambos inclusive. «Vencida» = pendiente con
   `vence_en` estrictamente anterior a ahora. Días corridos. La constante vive en `Solicitud::DIAS_POR_VENCER = 5` y
   la usan scopes y `PlazoLegal`, así no pueden divergir.
4. `detalle` y `fundamento_resolucion` se guardan cifrados (cast `encrypted`): son texto libre que puede traer datos
   personales (Ley 21.719, minimización y seguridad). Ningún consumidor filtra por esas columnas en SQL.
5. `titular_id` es `string(64)` nullable (claves no numéricas y anonimización por retención que lo anula).
6. Se agrega `user_tramite_id` (quién tomó la solicitud; el panel dice «queda en trámite a tu nombre»).
7. `DiscoEvidenciaNoConfigurado` (de L0) se queda en `RuntimeException`, NO hereda de `SolicitudRechazada`: es una
   configuración incompleta del sistema adoptante, no una negativa al titular. No se toca.
8. `VerificadorIdentidad` NO se enlaza por defecto: lo provee el adoptante (el panel avisa si falta). El paquete
   nunca da por verificada una identidad por su cuenta.

## Regla de código para `src/` (manda sobre cualquier fragmento de este plan)

L0 prohíbe los helpers globales en `src/` (en `tests/` sí se usan). Donde este plan escriba un helper en una
instrucción para `src/`, tradúcelo así:
- `now()` → `\Illuminate\Support\Carbon::now()` (y `now()->addDays(n)` → `Carbon::now()->addDays(n)`).
- `config('x')` / `config('x', d)` → `\Illuminate\Support\Facades\Config::get('x')` / `Config::get('x', d)`.
- `auth()->id()` → inyecta `\Illuminate\Contracts\Auth\Factory $auth` en el constructor y usa `$this->auth->guard()->id()`.
- `app(X::class)` → inyección por constructor; en métodos estáticos, `\Illuminate\Container\Container::getInstance()->make(X::class)`.
Lo que devuelva `DB::table()` se normaliza con casts explícitos (`(string)`, `(int)`) antes de usarlo (PHPStan nivel 8).

## Patrones de diseño (Refactoring Guru)

**No.** Son enums, excepciones, un value object y un modelo Eloquent; la lógica de plazo es una función pura de dos
fechas. Ningún patrón aporta aquí.

## Tarea 1: enums del ciclo ARCOP

Archivos a crear:
- `src/Privacidad/TipoDeSolicitud.php` — `enum TipoDeSolicitud: string`, casos `Acceso='acceso'`,
  `Rectificacion='rectificacion'`, `Supresion='supresion'`, `Oposicion='oposicion'`, `Portabilidad='portabilidad'`.
  Métodos: `etiqueta(): string` (`Acceso`, `Rectificación`, `Supresión`, `Oposición`, `Portabilidad`) y
  `bloqueaProvisionalmente(): bool` (true solo para `Oposicion` y `Supresion`).
- `src/Privacidad/EstadoDeSolicitud.php` — `enum EstadoDeSolicitud: string`, casos `Recibida='recibida'`,
  `EnTramite='en_tramite'`, `Acogida='acogida'`, `AcogidaParcial='acogida_parcial'`, `Rechazada='rechazada'`.
  `etiqueta()`: `Recibida`, `En trámite`, `Acogida`, `Acogida parcialmente`, `Rechazada`.
  `estaResuelta(): bool` (Acogida, AcogidaParcial, Rechazada). `esAcogida(): bool` (solo Acogida).
- `src/Privacidad/Solicitante.php` — `enum Solicitante: string`, `Titular='titular'`, `Apoderado='apoderado'`,
  `RepresentanteLegal='representante_legal'`. `etiqueta()`: `El propio titular`, `Apoderado`, `Representante legal`.
  `exigeAcreditarRepresentacion(): bool` = `$this !== self::Titular`.
- `src/Privacidad/Ciclo/EstadoDePlazo.php` — `enum EstadoDePlazo: string`, `Resuelta='resuelta'`, `Vencida='vencida'`,
  `PorVencer='por_vencer'`, `EnPlazo='en_plazo'`. `etiqueta()`: `Resuelta`, `Vencida`, `Por vencer`, `En plazo`.

Todos con `declare(strict_types=1);` y `match ($this)` exhaustivo, sin `default`.

Test `tests/Feature/Arcop/EnumsArcopTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\Ciclo\EstadoDePlazo;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\Solicitante;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;

it('tiene exactamente los cinco tipos de solicitud con sus valores', function () {
    expect(array_map(fn (TipoDeSolicitud $t) => $t->value, TipoDeSolicitud::cases()))
        ->toBe(['acceso', 'rectificacion', 'supresion', 'oposicion', 'portabilidad']);
    foreach (TipoDeSolicitud::cases() as $tipo) {
        expect($tipo->etiqueta())->not->toBe('');
    }
    expect(fn () => TipoDeSolicitud::from('inventado'))->toThrow(ValueError::class);
});

it('solo la oposición y la supresión bloquean el tratamiento mientras se resuelven', function () {
    $bloquean = array_values(array_filter(TipoDeSolicitud::cases(), fn (TipoDeSolicitud $t) => $t->bloqueaProvisionalmente()));
    expect($bloquean)->toBe([TipoDeSolicitud::Supresion, TipoDeSolicitud::Oposicion]);
});

it('tiene exactamente los cinco estados y distingue los resueltos', function () {
    expect(array_map(fn (EstadoDeSolicitud $e) => $e->value, EstadoDeSolicitud::cases()))
        ->toBe(['recibida', 'en_tramite', 'acogida', 'acogida_parcial', 'rechazada']);
    expect(EstadoDeSolicitud::Recibida->estaResuelta())->toBeFalse()
        ->and(EstadoDeSolicitud::EnTramite->estaResuelta())->toBeFalse()
        ->and(EstadoDeSolicitud::Acogida->estaResuelta())->toBeTrue()
        ->and(EstadoDeSolicitud::AcogidaParcial->estaResuelta())->toBeTrue()
        ->and(EstadoDeSolicitud::Rechazada->estaResuelta())->toBeTrue();
    expect('solicitud.'.EstadoDeSolicitud::Acogida->value)->toBe('solicitud.acogida');
    expect(mb_strtolower(EstadoDeSolicitud::Acogida->etiqueta()))->toBe('acogida');
});

it('cuenta como acogida solo la acogida total', function () {
    expect(EstadoDeSolicitud::Acogida->esAcogida())->toBeTrue()
        ->and(EstadoDeSolicitud::AcogidaParcial->esAcogida())->toBeFalse()
        ->and(EstadoDeSolicitud::Rechazada->esAcogida())->toBeFalse();
});

it('exige acreditar la representación a todo el que no es el titular', function () {
    expect(Solicitante::Titular->exigeAcreditarRepresentacion())->toBeFalse()
        ->and(Solicitante::Apoderado->exigeAcreditarRepresentacion())->toBeTrue()
        ->and(Solicitante::RepresentanteLegal->exigeAcreditarRepresentacion())->toBeTrue()
        ->and(Solicitante::tryFrom('marciano'))->toBeNull()
        ->and(Solicitante::from('apoderado'))->toBe(Solicitante::Apoderado);
});

it('tiene exactamente cuatro estados de plazo con etiquetas distintas', function () {
    $etiquetas = array_map(fn (EstadoDePlazo $e) => $e->etiqueta(), EstadoDePlazo::cases());
    expect(count(EstadoDePlazo::cases()))->toBe(4)
        ->and(array_unique($etiquetas))->toHaveCount(4)
        ->and(in_array('', $etiquetas, true))->toBeFalse();
});
```

Rojo: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l4-1 1 --rojo 'vendor/bin/pest tests/Feature/Arcop/EnumsArcopTest.php'`
Verde: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l4-1 1 'vendor/bin/pest tests/Feature/Arcop/EnumsArcopTest.php && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
Salida esperada: 6 tests verdes, PHPStan sin errores. Commit: `git commit --only -- src/Privacidad tests/Feature/Arcop -m "Agregar los enums del ciclo ARCOP"`.

## Tarea 2: excepciones, resultado de verificación y contrato del verificador

Archivos a crear (todos `declare(strict_types=1);`):
- `src/Privacidad/SolicitudRechazada.php` — `class SolicitudRechazada extends \DomainException {}` (concreta, NO final:
  es la base que capturan los paneles).
- Subclases `final class X extends SolicitudRechazada {}` en `src/Privacidad/`: `IdentidadNoVerificada`,
  `EdadNoAcreditada`, `RepresentacionRequerida`, `RepresentacionNoAcreditada`, `ResolucionInvalida`,
  `SupresionNoProcede`, `SupresionNoPropagada`, `RectificacionNoPropagada`. Sin lógica: el mensaje lo pone quien la lanza.
- `src/Privacidad/ResultadoVerificacion.php`:
  ```php
  final readonly class ResultadoVerificacion
  {
      /** @param array<string, mixed> $evidencia */
      public function __construct(
          public bool $verificada,
          public string $metodo,
          public array $evidencia = [],
          public ?string $motivo = null,
      ) {}

      public static function fallida(string $metodo, string $motivo): self
      {
          return new self(false, $metodo, [], $motivo);
      }
  }
  ```
- `src/Privacidad/Contratos/VerificadorIdentidad.php`:
  ```php
  interface VerificadorIdentidad
  {
      /** @param array<string, mixed> $contexto claves que pasan los paneles: titular, credencial, funcionario_id */
      public function verificar(array $contexto): ResultadoVerificacion;
  }
  ```
- NO crees una implementación por defecto del verificador ni ningún binding de `VerificadorIdentidad`.

Test `tests/Feature/Arcop/ExcepcionesYVerificacionTest.php`:

```php
<?php

declare(strict_types=1);

use Hefesto\Shared\Privacidad\Contratos\VerificadorIdentidad;
use Hefesto\Shared\Privacidad\DiscoEvidenciaNoConfigurado;
use Hefesto\Shared\Privacidad\EdadNoAcreditada;
use Hefesto\Shared\Privacidad\IdentidadNoVerificada;
use Hefesto\Shared\Privacidad\RectificacionNoPropagada;
use Hefesto\Shared\Privacidad\RepresentacionNoAcreditada;
use Hefesto\Shared\Privacidad\RepresentacionRequerida;
use Hefesto\Shared\Privacidad\ResolucionInvalida;
use Hefesto\Shared\Privacidad\ResultadoVerificacion;
use Hefesto\Shared\Privacidad\SolicitudRechazada;
use Hefesto\Shared\Privacidad\SupresionNoProcede;
use Hefesto\Shared\Privacidad\SupresionNoPropagada;
use Illuminate\Http\Client\RequestException;

it('hace heredar toda negativa del módulo de SolicitudRechazada', function (string $clase) {
    $reflejo = new ReflectionClass($clase);
    expect($reflejo->isSubclassOf(SolicitudRechazada::class))->toBeTrue()
        ->and($reflejo->isSubclassOf(RequestException::class))->toBeFalse();
    $e = new $clase('mensaje para el funcionario');
    expect($e->getMessage())->toBe('mensaje para el funcionario');
})->with([
    IdentidadNoVerificada::class, EdadNoAcreditada::class, RepresentacionRequerida::class,
    RepresentacionNoAcreditada::class, ResolucionInvalida::class, SupresionNoProcede::class,
    SupresionNoPropagada::class, RectificacionNoPropagada::class,
]);

it('deja el aviso de disco sin declarar fuera de las negativas al titular', function () {
    $e = new DiscoEvidenciaNoConfigurado('falta PRIVACIDAD_DISCO_EVIDENCIA');
    expect($e)->toBeInstanceOf(RuntimeException::class)
        ->and($e)->not->toBeInstanceOf(SolicitudRechazada::class)
        ->and($e->getMessage())->toBe('falta PRIVACIDAD_DISCO_EVIDENCIA');
});

it('construye resultados de verificación con dos, tres o cuatro datos', function () {
    $ok = new ResultadoVerificacion(true, 'cedula');
    expect($ok->verificada)->toBeTrue()->and($ok->metodo)->toBe('cedula')->and($ok->evidencia)->toBe([])->and($ok->motivo)->toBeNull();

    $conEvidencia = new ResultadoVerificacion(true, 'padron', ['padron_hash' => 'abc']);
    expect($conEvidencia->evidencia)->toBe(['padron_hash' => 'abc']);

    $mala = ResultadoVerificacion::fallida('padron', 'el padrón no corresponde');
    expect($mala->verificada)->toBeFalse()->and($mala->motivo)->toBe('el padrón no corresponde');
});

it('no enlaza un verificador por su cuenta: lo declara el sistema adoptante', function () {
    expect(app()->bound(VerificadorIdentidad::class))->toBeFalse();
});

it('usa el verificador que enlaza el sistema adoptante', function () {
    $propio = new class implements VerificadorIdentidad {
        public function verificar(array $contexto): ResultadoVerificacion
        {
            return new ResultadoVerificacion(true, 'propio');
        }
    };
    app()->instance(VerificadorIdentidad::class, $propio);
    expect(app(VerificadorIdentidad::class)->verificar([])->metodo)->toBe('propio');
});
```

Rojo: `verificar.sh rl-l4-1 2 --rojo 'vendor/bin/pest tests/Feature/Arcop/ExcepcionesYVerificacionTest.php'`
Verde: `verificar.sh rl-l4-1 2 'vendor/bin/pest tests/Feature/Arcop && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
(`verificar.sh` = `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`.)
Commit: `git commit --only -- src/Privacidad tests/Feature/Arcop -m "Agregar las negativas del módulo ARCOP y el contrato del verificador de identidad"`.

## Tarea 3: tabla `privacidad_solicitudes`, modelo `Solicitud` y fixture de titular

Archivos:
- `database/migrations/2026_08_12_000001_create_privacidad_solicitudes_table.php` (migración anónima,
  `return new class extends Migration`). `up()` solo si `! Schema::hasTable('privacidad_solicitudes')`:
  ```
  id (bigIncrements)
  sistema string(100)
  titular_type string(255) nullable
  titular_id string(64) nullable
  tipo string(30)
  estado string(30)
  solicitante string(30) default 'titular'
  detalle text                       (cifrado por cast)
  verificacion_identidad text nullable  (JSON por cast array)
  acreditacion_path string(500) nullable
  fundamento_resolucion text nullable   (cifrado por cast)
  user_registro_id unsignedBigInteger nullable
  user_tramite_id unsignedBigInteger nullable
  recibida_en dateTime
  vence_en dateTime
  resuelta_en dateTime nullable
  timestamps
  índices: (sistema, estado, vence_en) nombre 'privacidad_solicitudes_bandeja_idx';
           (titular_type, titular_id) nombre 'privacidad_solicitudes_titular_idx'
  ```
  `down()`: `Schema::dropIfExists('privacidad_solicitudes')`.
- `src/Privacidad/Modelos/Solicitud.php` — `class Solicitud extends Model` (no final):
  - `protected $table = 'privacidad_solicitudes';` `protected $guarded = ['id'];`
  - `public const DIAS_POR_VENCER = 5;`
  - `casts()`: `tipo => TipoDeSolicitud::class`, `estado => EstadoDeSolicitud::class`, `solicitante => Solicitante::class`,
    `verificacion_identidad => 'array'`, `detalle => 'encrypted'`, `fundamento_resolucion => 'encrypted'`,
    `recibida_en`, `vence_en`, `resuelta_en` => `'datetime'`, `user_registro_id`, `user_tramite_id` => `'integer'`.
  - `titular(): MorphTo` = `$this->morphTo('titular')`.
  - Scopes PÚBLICOS clásicos, retorno `void`, con `@param Builder<self> $query`:
    `scopePendientes`: `whereIn('estado', [Recibida->value, EnTramite->value])`;
    `scopeVencidas`: pendientes + `where('vence_en', '<', now())`;
    `scopePorVencer`: pendientes + `whereBetween('vence_en', [now(), now()->addDays(self::DIAS_POR_VENCER)])`.
  - Docblock `@property` de cada columna (larastan nivel 8). Sin global scopes.
- `tests/Fixtures/migrations/2026_08_10_000100_create_personas_de_prueba_table.php` (migración anónima de prueba;
  NO crees la tabla dentro del test: en MariaDB un `CREATE TABLE` cierra la transacción de `RefreshDatabase`):
  tabla `personas_de_prueba` con `id()`, `nombre` string, `documento` string, `correo` string nullable,
  `telefono` string nullable, `fecha_nacimiento` date nullable, `diagnostico` string nullable, `timestamps()`.
- `tests/Fixtures/Arcop/PersonaDePrueba.php` — `namespace Hefesto\Shared\Tests\Fixtures\Arcop;`
  `final class PersonaDePrueba extends Model implements TitularDeDatos`, tabla `personas_de_prueba`,
  `$guarded = ['id']`, cast `fecha_nacimiento => 'date'`:
  - `titularNombre()` → `nombre`; `titularDocumento()` → `documento`;
  - `exportarDatosPersonales()` → `['nombre' => …, 'documento' => …, 'correo' => …, 'telefono' => …]`;
  - `purgarDatosSensibles()` → `diagnostico = null` y `save()`;
  - `anonimizar()` → `nombre = 'Anonimizado'`, `documento = 'anonimo-'.id`, `correo = null`, `telefono = null`, `save()`;
  - `camposRectificables()` → `['nombre', 'correo', 'telefono']`;
  - `fechaNacimientoTitular()` → la fecha o `null`.
- `tests/Fixtures/Arcop/Escenario.php` — `final class Escenario` con:
  ```php
  public static function preparar(): void
  {
      config(['privacidad.sistema' => 'pruebas', 'privacidad.plazo_respuesta_dias' => 30, 'privacidad.disco_evidencia' => 'evidencia']);
      Storage::fake('evidencia');
  }

  /** @param array<string, mixed> $atributos */
  public static function persona(array $atributos = []): PersonaDePrueba
  {
      return PersonaDePrueba::create(array_merge([
          'nombre' => 'Ana Reyes Soto', 'documento' => 'Padrón 12345', 'correo' => 'ana@ejemplo.test',
          'telefono' => '+56900000000', 'fecha_nacimiento' => '1990-05-01', 'diagnostico' => 'reservado',
      ], $atributos));
  }

  /** @param array<string, mixed> $extra */
  public static function solicitud(PersonaDePrueba $titular, TipoDeSolicitud $tipo = TipoDeSolicitud::Acceso, EstadoDeSolicitud $estado = EstadoDeSolicitud::Recibida, array $extra = []): Solicitud
  {
      return Solicitud::create(array_merge([
          'sistema' => 'pruebas', 'titular_type' => $titular->getMorphClass(), 'titular_id' => (string) $titular->getKey(),
          'tipo' => $tipo, 'estado' => $estado, 'solicitante' => 'titular', 'detalle' => 'Pido mis datos',
          'verificacion_identidad' => ['metodo' => 'prueba', 'evidencia' => []],
          'recibida_en' => now(), 'vence_en' => now()->addDays(30),
      ], $extra));
  }
  ```

Test `tests/Feature/Arcop/SolicitudModeloTest.php`:

```php
<?php

declare(strict_types=1);

use Carbon\Carbon;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\Modelos\Solicitud;
use Hefesto\Shared\Privacidad\Solicitante;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Hefesto\Shared\Tests\Fixtures\Arcop\Escenario;
use Hefesto\Shared\Tests\Fixtures\Arcop\PersonaDePrueba;
use Illuminate\Support\Facades\DB;

beforeEach(function () {
    Carbon::setTestNow('2026-11-23 10:00:00');
    Escenario::preparar();
});

afterEach(fn () => Carbon::setTestNow());

it('persiste una solicitud por asignación masiva y devuelve enums', function () {
    $s = Escenario::solicitud(Escenario::persona(), TipoDeSolicitud::Portabilidad)->fresh();
    expect($s->tipo)->toBe(TipoDeSolicitud::Portabilidad)
        ->and($s->estado)->toBe(EstadoDeSolicitud::Recibida)
        ->and($s->solicitante)->toBe(Solicitante::Titular)
        ->and($s->verificacion_identidad)->toBe(['metodo' => 'prueba', 'evidencia' => []])
        ->and($s->getKey())->toBeInt();
    expect(Solicitud::query()->where('estado', 'recibida')->count())->toBe(1);
});

it('resuelve al titular por la relación polimórfica y tolera un titular anulado', function () {
    $ana = Escenario::persona();
    $s = Escenario::solicitud($ana);
    expect($s->fresh()->titular)->toBeInstanceOf(PersonaDePrueba::class)
        ->and($s->fresh()->titular->getKey())->toBe($ana->getKey());
    $s->forceFill(['titular_id' => null])->save();
    expect($s->fresh()->titular)->toBeNull();
});

it('guarda cifrados el detalle y el fundamento', function () {
    $s = Escenario::solicitud(Escenario::persona(), extra: ['detalle' => 'texto con datos de Ana', 'fundamento_resolucion' => 'fundamento reservado']);
    $crudo = DB::table('privacidad_solicitudes')->where('id', $s->getKey())->first();
    expect($crudo->detalle)->not->toContain('Ana')
        ->and($crudo->fundamento_resolucion)->not->toContain('reservado')
        ->and($s->fresh()->detalle)->toBe('texto con datos de Ana');
});

it('no filtra por sistema por su cuenta', function () {
    Escenario::solicitud(Escenario::persona(), extra: ['sistema' => 'otro-organismo']);
    expect(Solicitud::count())->toBe(1);
});

it('clasifica pendientes, vencidas y por vencer', function () {
    $ana = Escenario::persona();
    $vencida = Escenario::solicitud($ana, extra: ['vence_en' => now()->subDay()]);
    $porVencer = Escenario::solicitud($ana, estado: EstadoDeSolicitud::EnTramite, extra: ['vence_en' => now()->addDays(3)]);
    $limite = Escenario::solicitud($ana, extra: ['vence_en' => now()->addDays(5)]);
    $enPlazo = Escenario::solicitud($ana, extra: ['vence_en' => now()->addDays(20)]);
    $resuelta = Escenario::solicitud($ana, estado: EstadoDeSolicitud::Acogida, extra: ['vence_en' => now()->addDays(2)]);

    $ids = fn ($q) => $q->pluck('id')->map(fn ($id) => (int) $id)->sort()->values()->all();

    expect($ids(Solicitud::query()->pendientes()))->toBe([$vencida->id, $porVencer->id, $limite->id, $enPlazo->id])
        ->and($ids(Solicitud::query()->vencidas()))->toBe([$vencida->id])
        ->and($ids(Solicitud::query()->porVencer()))->toBe([$porVencer->id, $limite->id])
        ->and(in_array($resuelta->id, $ids(Solicitud::query()->pendientes()), true))->toBeFalse();
});

it('expone los scopes como métodos públicos invocables directamente', function () {
    Escenario::solicitud(Escenario::persona(), extra: ['vence_en' => now()->subDay()]);
    $consulta = Solicitud::query();
    $consulta->getModel()->scopeVencidas($consulta);
    expect($consulta->count())->toBe(1);
    $otra = Solicitud::query();
    $otra->getModel()->scopePorVencer($otra);
    expect($otra->count())->toBe(0);
    $pendientes = Solicitud::query();
    (new Solicitud)->scopePendientes($pendientes);
    expect($pendientes->count())->toBe(1);
});
```

Rojo: `verificar.sh rl-l4-1 3 --rojo 'vendor/bin/pest tests/Feature/Arcop/SolicitudModeloTest.php'`
Verde: `verificar.sh rl-l4-1 3 'vendor/bin/pest tests/Feature/Arcop && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
Commit: `git commit --only -- database/migrations src/Privacidad tests/Fixtures/Arcop tests/Fixtures/migrations tests/Feature/Arcop -m "Agregar la tabla y el modelo de solicitudes ARCOP"`.

## Tarea 4: `PlazoLegal` y `EtiquetaDeTitular`

Archivos:
- `src/Privacidad/Ciclo/PlazoLegal.php` — `final class PlazoLegal`, `public static function de(Solicitud $s): EstadoDePlazo`:
  resuelta → `Resuelta`; `vence_en < now()` → `Vencida`; `vence_en <= now()->addDays(Solicitud::DIAS_POR_VENCER)` →
  `PorVencer`; si no `EnPlazo`. Mismas fronteras que los scopes de la Tarea 3.
- `src/Privacidad/Ciclo/EtiquetaDeTitular.php` — `final class EtiquetaDeTitular`:
  - `public static function de(?TitularDeDatos $t): ?string` → `null` o `"{titularNombre()} ({titularDocumento()})"`,
    el documento tal cual, sin formatear.
  - `public static function estaAnonimizada(Solicitud $s): bool` → `$s->titular_id === null`.
  - `public static function deLaSolicitud(Solicitud $s): string` → si anonimizada `'Titular anonimizado'`; si el titular
    ya no existe `'Titular no disponible'`; si no, `de($s->titular)`. Nunca string vacío.

Test `tests/Feature/Arcop/PlazoYEtiquetaTest.php`:

```php
<?php

declare(strict_types=1);

use Carbon\Carbon;
use Hefesto\Shared\Privacidad\Ciclo\EstadoDePlazo;
use Hefesto\Shared\Privacidad\Ciclo\EtiquetaDeTitular;
use Hefesto\Shared\Privacidad\Ciclo\PlazoLegal;
use Hefesto\Shared\Privacidad\EstadoDeSolicitud;
use Hefesto\Shared\Privacidad\Modelos\Solicitud;
use Hefesto\Shared\Tests\Fixtures\Arcop\Escenario;

beforeEach(function () {
    Carbon::setTestNow('2026-11-23 10:00:00');
    Escenario::preparar();
});

afterEach(fn () => Carbon::setTestNow());

it('calcula el estado del plazo legal', function (EstadoDeSolicitud $estado, int $dias, EstadoDePlazo $esperado) {
    $s = Escenario::solicitud(Escenario::persona(), estado: $estado, extra: ['vence_en' => now()->addDays($dias)]);
    expect(PlazoLegal::de($s->fresh()))->toBe($esperado);
})->with([
    'vencida' => [EstadoDeSolicitud::Recibida, -1, EstadoDePlazo::Vencida],
    'por vencer' => [EstadoDeSolicitud::Recibida, 2, EstadoDePlazo::PorVencer],
    'límite de cinco días' => [EstadoDeSolicitud::EnTramite, 5, EstadoDePlazo::PorVencer],
    'en plazo' => [EstadoDeSolicitud::Recibida, 20, EstadoDePlazo::EnPlazo],
    'resuelta aunque venció' => [EstadoDeSolicitud::Acogida, -1, EstadoDePlazo::Resuelta],
]);

it('coincide con los scopes del modelo para cada solicitud', function () {
    $ana = Escenario::persona();
    foreach ([-3, -1, 0, 2, 5, 6, 30] as $dias) {
        Escenario::solicitud($ana, extra: ['vence_en' => now()->addDays($dias)]);
    }
    $vencidas = Solicitud::query()->vencidas()->pluck('id')->map(fn ($id) => (int) $id)->all();
    $porVencer = Solicitud::query()->porVencer()->pluck('id')->map(fn ($id) => (int) $id)->all();
    foreach (Solicitud::all() as $s) {
        $plazo = PlazoLegal::de($s);
        expect($plazo === EstadoDePlazo::Vencida)->toBe(in_array($s->id, $vencidas, true))
            ->and($plazo === EstadoDePlazo::PorVencer)->toBe(in_array($s->id, $porVencer, true));
    }
});

it('arma la etiqueta del titular con el documento tal cual', function () {
    $ana = Escenario::persona();
    expect(EtiquetaDeTitular::de($ana))->toBe('Ana Reyes Soto (Padrón 12345)')
        ->and(EtiquetaDeTitular::de(null))->toBeNull();
    $s = Escenario::solicitud($ana);
    expect(EtiquetaDeTitular::estaAnonimizada($s))->toBeFalse()
        ->and(EtiquetaDeTitular::deLaSolicitud($s))->toBe('Ana Reyes Soto (Padrón 12345)');
});

it('dice que el titular fue anonimizado cuando la solicitud quedó huérfana', function () {
    $s = Escenario::solicitud(Escenario::persona(), extra: ['titular_id' => null]);
    expect(EtiquetaDeTitular::estaAnonimizada($s))->toBeTrue()
        ->and(EtiquetaDeTitular::deLaSolicitud($s))->toBe('Titular anonimizado');
});
```

Rojo: `verificar.sh rl-l4-1 4 --rojo 'vendor/bin/pest tests/Feature/Arcop/PlazoYEtiquetaTest.php'`
Verde: `verificar.sh rl-l4-1 4 'vendor/bin/pest tests/Feature/Arcop && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
Commit: `git commit --only -- src/Privacidad/Ciclo tests/Feature/Arcop -m "Agregar el plazo legal y la etiqueta del titular de una solicitud ARCOP"`.

## Verificación final

`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rl-l4-1 final 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && ! grep -rniE "(^|[^[:alpha:]])muni|graneros" src tests database && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

Salida 0: Pint limpio, PHPStan nivel 8 sin errores, toda la suite verde, sin hallazgos ALTO.

## Fuera de alcance

- `Solicitudes`, `Rectificaciones`, `ExportacionDeDatos`, `Supresiones` y el resto de `Privacidad\Ciclo\*`: planes
  `rl-l4-2` y `rl-l4-3`.
- Archivos de L0 (`composer.json`, `config/privacidad.php`, `TestCase`, `Pest.php`, contratos, `Bitacora`,
  `DiscoEvidenciaNoConfigurado`, `EntradaBitacora`, migraciones de la bitácora y el proveedor).
- Consentimientos, textos y finalidades (carril L3). Panel ARCOP (carril L5).
- Push, PR, CI y versiones: los hace el arquitecto.

PLAN_LISTO
