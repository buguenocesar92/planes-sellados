# Plan rl-l5-1: panel ARCOP limpio, parte 1 (esqueleto, permisos, bandeja, ficha, CI)

Repositorio: `/tmp/ai-worktrees/limpio/hefesto-laravel-arcop-panel` (sin historia, solo el commit inicial).
Paquete `hefesto/laravel-arcop-panel` 1.0.0, namespace `Hefesto\Arcop`. Se escribe DESDE CERO: no existe ni debe
consultarse ninguna versión anterior del panel. Este plan es autocontenido.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts` (usarlo en los comandos de verificación).
Comando de calidad completo (lo llamamos **CAL**):
`COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest`

## Diagnóstico

- Hoy el repo está vacío (`git log` = 1 commit sin archivos). El panel anterior de Hefesto se descarta entero porque
  deriva de código ajeno; se reescribe sobre el contrato público observable (rutas, permisos, configuración,
  comportamiento por HTTP) y sobre la API del paquete limpio `hefesto/laravel-shared` 1.0.0.
- El paquete compartido limpio vive al lado, en `/tmp/ai-worktrees/limpio/hefesto-laravel-shared` (rama `main`), y se
  instala por repositorio `path` (`../hefesto-laravel-shared`). Su API que este plan usa (firmas exactas):
  - `Hefesto\Shared\HefestoSharedServiceProvider` (auto-descubierto; registra la config `privacidad.*`, las migraciones
    de `privacidad_solicitudes` y `privacidad_bitacora`, y enlaza `RegistroDeEvidencia`).
  - `Hefesto\Shared\Privacidad\Contratos\TitularDeDatos` (7 métodos: `titularNombre(): string`,
    `titularDocumento(): string`, `exportarDatosPersonales(): array`, `purgarDatosSensibles(): void`,
    `anonimizar(): void`, `camposRectificables(): array`, `fechaNacimientoTitular(): ?\DateTimeInterface`).
  - `Hefesto\Shared\Privacidad\Contratos\BuscaTitulares` (`buscar(string $termino): array` clave ⇒ etiqueta,
    `encontrar(int|string $clave): (Model&TitularDeDatos)|null`, `comoSeBusca(): string`).
  - `Hefesto\Shared\Privacidad\Contratos\VerificadorIdentidad` (`verificar(array $contexto): ResultadoVerificacion`).
    El paquete compartido NO enlaza ni `BuscaTitulares` ni `VerificadorIdentidad`: si el adoptante no los enlaza, el
    panel los enlaza a una closure que lanza `AdoptanteIncompleto`. `Hefesto\Shared\Privacidad\ResultadoVerificacion`
    (`new (bool $verificada, string $metodo, array $evidencia = [], ?string $motivo = null)`, `::fallida(string $metodo, string $motivo)`).
  - `Hefesto\Shared\Privacidad\Contratos\PropagaSupresion` (el compartido lo enlaza con `bindIf` a un propagador
    «solo local») y `Hefesto\Shared\Privacidad\SupresionSoloLocal`.
  - `Hefesto\Shared\Privacidad\Contratos\RegistroDeEvidencia::registrar(string $evento, array $datos = [], ?Model $titular = null): void`:
    escribe una fila en `privacidad_bitacora` con `sistema = config('privacidad.sistema')`, `user_id = auth()->id()`,
    `ocurrido_en = now()` y el morph del titular (`titular_id` string).
  - `Hefesto\Shared\Privacidad\Solicitudes::registrar(Model&TitularDeDatos $t, TipoDeSolicitud $tipo, string $detalle, ResultadoVerificacion $v, Solicitante $s = Solicitante::Titular, ?string $acreditacionPath = null): Solicitud`
    (escribe la bitácora `solicitud.registrada` con `datos.solicitud_id`), `tomar(Solicitud)`, `acoger|acogerParcialmente|rechazar(Solicitud, string $fundamento)`.
  - Enums: `TipoDeSolicitud` (`acceso`, `rectificacion`, `supresion`, `oposicion`, `portabilidad`; `etiqueta()`),
    `EstadoDeSolicitud` (`recibida`, `en_tramite`, `acogida`, `acogida_parcial`, `rechazada`; `etiqueta()`,
    `estaResuelta()`, `esAcogida()`), `Solicitante` (`titular`, `apoderado`, `representante_legal`; `etiqueta()`).
  - `Hefesto\Shared\Privacidad\Modelos\Solicitud` (tabla `privacidad_solicitudes`; columnas `id`, `sistema`, `tipo`,
    `estado`, `solicitante`, `titular_type`, `titular_id`, `detalle`, `recibida_en`, `vence_en`, `resuelta_en`,
    `fundamento_resolucion`, `user_registro_id`, `acreditacion_path`; relación `titular()`; scopes públicos
    `scopePendientes`, `scopeVencidas`, `scopePorVencer`; SIN filtro global por sistema).
  - `Hefesto\Shared\Privacidad\Modelos\EntradaBitacora` (tabla `privacidad_bitacora`: `id`, `sistema`, `evento`,
    `datos` JSON en claro con cast array, `titular_type`, `titular_id`, `user_id`, `ocurrido_en`).
  - `Hefesto\Shared\Privacidad\Ciclo\PlazoLegal::de(Solicitud): EstadoDePlazo` (enum con `etiqueta()`),
    `Hefesto\Shared\Privacidad\Ciclo\EtiquetaDeTitular::deLaSolicitud(Solicitud): string` y `::de(?TitularDeDatos): ?string`.
- Contrato público que este plan fija (y que los planes `rl-l5-2` y `rl-l5-3` completan):
  - Prefijo `privacidad`, pila `['web','auth']`, nombres `arcop.*`, parámetro `{solicitudArcop}` resuelto por un
    binding explícito filtrado por `privacidad.sistema` (otro sistema ⇒ 404); un `{solicitud}` del adoptante no se toca.
  - Permisos `arcop.ver`, `arcop.recibir`, `arcop.resolver`, existentes desde la instalación y denegados por defecto;
    nunca se pisa un `Gate::define` previo.
  - Bandeja de 25 por página con paginación propia accesible ("Paginación de solicitudes", `aria-current="page"`,
    un solo `rel="next"`, sin clases Tailwind), cada fila con el texto "la solicitud N.º {id}".
  - Ficha con línea de tiempo en castellano (nunca la clave del evento), filtrada por `solicitud_ref` si esa columna
    existe y si no por `datos->solicitud_id`.
  - Migración publicable que agrega `solicitud_ref` generada (solo mysql/mariadb).
  - Tags `arcop-panel-config`, `arcop-panel-views`, `arcop-panel-css`, `arcop-panel-migrations`; vistas `arcop-panel::`.
  - CSS sin JavaScript, todo selector con `.arcop-`, tokens `--hf-*` con valores propios de respaldo, tema oscuro por
    `prefers-color-scheme`, `.dark` y `[data-hf-theme="dark"]`, y claro forzado con `[data-hf-theme="light"]`.
- **Decisión documentada:** la clave de config `permisos.*` del panel anterior no tenía efecto (las rutas usaban las
  constantes). Se ELIMINA: los nombres de permiso son fijos (`Hefesto\Arcop\Permisos`) y el adoptante decide quién los
  tiene con `Gate::define`. El README lo dice.

## Patrones de diseño (Refactoring Guru)

**No.** Son controladores delgados sobre los servicios del paquete compartido y vistas Blade; ningún patrón reduce
complejidad real aquí.

## Tarea 1: esqueleto del paquete, empaquetado y permisos

Archivos a crear:

- `composer.json` (exacto en `require`, en este orden):
  ```json
  {
      "name": "hefesto/laravel-arcop-panel",
      "description": "Panel Blade sin JavaScript para que los operadores internos tramiten las solicitudes de derechos sobre datos personales (Ley 21.719) con hefesto/laravel-shared.",
      "type": "library",
      "license": "proprietary",
      "keywords": ["laravel", "privacidad", "arcop", "ley-21719", "hefesto"],
      "require": {
          "php": "^8.4",
          "hefesto/laravel-shared": "^1.0",
          "illuminate/http": "^12.0|^13.0",
          "illuminate/routing": "^12.0|^13.0",
          "illuminate/support": "^12.0|^13.0",
          "illuminate/view": "^12.0|^13.0"
      },
      "require-dev": {
          "larastan/larastan": "^3.11",
          "laravel/pint": "^1.18",
          "orchestra/testbench": "^10.0|^11.0",
          "pestphp/pest": "^4.0"
      },
      "repositories": [
          {"type": "path", "url": "../hefesto-laravel-shared", "options": {"symlink": false, "versions": {"hefesto/laravel-shared": "1.0.0"}}}
      ],
      "autoload": {"psr-4": {"Hefesto\\Arcop\\": "src/"}},
      "autoload-dev": {"psr-4": {"Hefesto\\Arcop\\Tests\\": "tests/"}},
      "extra": {"laravel": {"providers": ["Hefesto\\Arcop\\ArcopPanelServiceProvider"]}},
      "minimum-stability": "stable",
      "prefer-stable": true,
      "config": {"sort-packages": true, "allow-plugins": {"pestphp/pest-plugin": true}}
  }
  ```
- `.gitignore`: `/vendor/`, `/.composer-home/`, `composer.lock`, `.phpunit.result.cache`, `/.phpunit.cache/`.
- `LICENSE`: «Copyright (c) 2026 Hefesto. Todos los derechos reservados. Uso solo bajo autorización escrita.»
- `phpunit.xml`: suite `Paquete` con directorio `tests`, `<env name="DB_CONNECTION" value="testing"/>`,
  `<env name="APP_ENV" value="testing"/>`, `cacheDirectory=".phpunit.cache"`.
- `phpstan.neon`: `includes: [vendor/larastan/larastan/extension.neon]`, `level: 8`, `paths: [src, routes]`, sin baseline.
- `config/arcop-panel.php`:
  ```php
  return [
      'prefijo' => env('ARCOP_PREFIJO', 'privacidad'),
      'middleware' => ['web', 'auth'],
      'layout' => 'arcop-panel::layouts.app',
      'titulo' => 'Solicitudes de datos personales',
      'buscador' => [
          'minimo_caracteres' => 3,
          'maximo_resultados' => 20,
          'throttle' => '20,1', // intentos,minutos; el paso 2 usa una cubeta aparte con el mismo tope
      ],
      'alcance_del_cese' => env('ARCOP_ALCANCE_DEL_CESE'),
      'credencial' => ['etiqueta' => 'Credencial que presenta', 'ayuda' => null],
      'ayuda_del_adoptante' => ['texto' => null, 'ruta' => null],
  ];
  ```
  (sin clave `permisos`; ver Diagnóstico).
- `src/Permisos.php`: `final class Permisos` con `public const VER = 'arcop.ver'`, `RECIBIR = 'arcop.recibir'`,
  `RESOLVER = 'arcop.resolver'` y `/** @return list<string> */ public static function todos(): array` que devuelve
  `[self::VER, self::RECIBIR, self::RESOLVER]`.
- `src/AdoptanteIncompleto.php`: `final class AdoptanteIncompleto extends \LogicException` con tres fábricas estáticas
  que devuelven `self` (redacción propia, conservar las frases marcadas):
  - `faltaElBuscador()`: «El sistema no declaró cómo busca a los titulares: enlaza Hefesto\Shared\Privacidad\Contratos\BuscaTitulares a su buscador de personas.»
  - `faltaElVerificador()`: «El sistema no declaró cómo comprueba la identidad acreditada en su mesón: enlaza Hefesto\Shared\Privacidad\Contratos\VerificadorIdentidad a su verificador.»
  - `sinDiscoDeEvidencia()`: «El sistema no declaró el disco donde se guardan los documentos de acreditación: define PRIVACIDAD_DISCO_EVIDENCIA.»
- `src/ArcopPanelServiceProvider.php` (`final class … extends Illuminate\Support\ServiceProvider`):
  - `register()`: `mergeConfigFrom(__DIR__.'/../config/arcop-panel.php', 'arcop-panel')`; y
    `if (! $this->app->bound(BuscaTitulares::class)) { $this->app->bind(BuscaTitulares::class, static fn () => throw AdoptanteIncompleto::faltaElBuscador()); }`
    y lo mismo para `VerificadorIdentidad` con `AdoptanteIncompleto::faltaElVerificador()`
    (si el adoptante enlaza después, su `bind` reemplaza este; el orden de proveedores no importa).
  - `boot()`:
    1. `loadViewsFrom(__DIR__.'/../resources/views', 'arcop-panel')`.
    2. `publishes` con las etiquetas: `arcop-panel-config` (config → `config_path('arcop-panel.php')`),
       `arcop-panel-views` (`resources/views` → `resource_path('views/vendor/arcop-panel')`), `arcop-panel-css`
       (`resources/css/arcop-panel.css` → `public_path('vendor/arcop-panel/arcop-panel.css')`),
       `arcop-panel-migrations` (`database/migrations/2026_09_03_000000_agregar_solicitud_ref_a_privacidad_bitacora.php`
       → `database_path('migrations/2026_09_03_000000_agregar_solicitud_ref_a_privacidad_bitacora.php')`). La
       migración NO se carga con `loadMigrationsFrom`.
    3. `foreach (Permisos::todos() as $permiso) { if (! Gate::has($permiso)) { Gate::define($permiso, static fn (): bool => false); } }`
    4. `Route::bind('solicitudArcop', …)`: con `$sistema = config('privacidad.sistema')`; si no es string no vacío
       (tras `trim`) o el valor no es `ctype_digit` ⇒ `abort(404)`; si no
       `Solicitud::query()->where('sistema', $sistema)->whereKey((int) $valor)->firstOrFail()`.
    5. Dos limitadores con `RateLimiter::for`: `'arcop-buscador'` y `'arcop-titular'`. Ambos leen
       `config('arcop-panel.buscador.throttle')` (`'intentos,minutos'`, por defecto 20 y 1, mínimo 1 cada uno) y
       devuelven `Limit::perMinutes($minutos, $intentos)->by('<nombre>|'.($request->user()?->getAuthIdentifier() ?? $request->ip()))`
       con `<nombre>` igual al nombre del limitador (cubetas separadas).
    6. `Route::middleware(config('arcop-panel.middleware'))->prefix(config('arcop-panel.prefijo'))->name('arcop.')->group(__DIR__.'/../routes/arcop.php')`.
- `routes/arcop.php` en esta tarea: SOLO
  `Route::get('solicitudes', [BandejaController::class, 'index'])->middleware('can:'.Permisos::VER)->name('solicitudes.index');`
  (la ficha llega en la Tarea 3; la recepción y las acciones en los planes `rl-l5-2`/`rl-l5-3`).
- `src/Http/Controllers/BandejaController.php` con `index` mínimo que devuelve la vista `arcop-panel::solicitudes.index`
  (la Tarea 2 la completa).
- `resources/views/layouts/app.blade.php`: `<!doctype html><html lang="es">`, `<meta charset="utf-8">`,
  `<meta name="viewport" content="width=device-width, initial-scale=1">`, `<title>{{ config('arcop-panel.titulo') }}</title>`,
  `<link rel="stylesheet" href="{{ asset('vendor/arcop-panel/arcop-panel.css') }}">`, enlace «Saltar al contenido»
  (`class="arcop-saltar"`, `href="#arcop-contenido"`), y `<main id="arcop-contenido" class="arcop-cuerpo">@yield('arcop')</main>`.
  Sin `<script>` ni atributos `style=`. Todas las vistas de pantalla hacen `@extends(config('arcop-panel.layout'))` y `@section('arcop')`.
- `resources/views/partes/avisos.blade.php`: muestra `session('arcop.aviso')` en `<p class="arcop-aviso" role="status">`
  y, si `$errors->has('modulo')`, `<p class="arcop-error" role="alert">{{ $errors->first('modulo') }}</p>`.
- `resources/css/arcop-panel.css`: tokens propios en `.arcop-cuerpo` con respaldo en los de Hefesto, por ejemplo
  `--arcop-fondo: var(--hf-fondo, #ffffff); --arcop-texto: var(--hf-texto, #1f2328); --arcop-borde: var(--hf-borde, #8c959f);
  --arcop-enlace: var(--hf-acento, #0a58ca); --arcop-error: var(--hf-peligro, #b42318); --arcop-foco: var(--hf-foco, #0a58ca);`
  y para oscuro `#0d1117` / `#e6edf3` / `#6e7681` / `#6cb6ff` / `#ff7b72` / `#6cb6ff` (contraste ≥ 4.5:1 texto y ≥ 3:1
  borde/foco en ambos modos). Bloques obligatorios: `@media (prefers-color-scheme: dark) { :root:not([data-hf-theme="light"]) .arcop-cuerpo { … } }`,
  `.dark .arcop-cuerpo, [data-hf-theme="dark"] .arcop-cuerpo { … }`, y DESPUÉS de esos dos el bloqueo claro
  `[data-hf-theme="light"] .arcop-cuerpo { …los seis tokens claros… }` (gana sobre `.dark` y el modo del sistema), foco visible
  `.arcop-cuerpo :focus-visible { outline: 3px solid var(--arcop-foco); outline-offset: 2px; }`, área táctil mínima
  `.arcop-cuerpo button, .arcop-cuerpo .arcop-boton { min-height: 44px; min-width: 44px; }`, `.arcop-saltar` visible
  al recibir foco, y `@media (prefers-reduced-motion: reduce) { .arcop-cuerpo * { transition: none; animation: none; } }`.
  TODO selector (también dentro de `@media`) contiene `.arcop-`; ninguna regla sobre elementos desnudos ni `:root` solo.
- `database/migrations/2026_09_03_000000_agregar_solicitud_ref_a_privacidad_bitacora.php` (`return new class extends Migration`):
  `up()`: si `DB::connection()->getDriverName()` no está en `['mysql', 'mariadb']` o la columna ya existe ⇒ `return`;
  si no:
  ```sql
  ALTER TABLE privacidad_bitacora ADD COLUMN solicitud_ref VARCHAR(191) AS (JSON_UNQUOTE(JSON_EXTRACT(datos, '$.solicitud_id'))) STORED
  CREATE INDEX privacidad_bitacora_solicitud_ref_index ON privacidad_bitacora (solicitud_ref)
  ```
  `down()`: mismo guardia de motor; si la columna existe, borrar el índice y la columna.
- `tests/TestCase.php` (`abstract class TestCase extends Orchestra\Testbench\TestCase`, `use RefreshDatabase`):
  ```php
  protected bool $mapearPermisos = true;

  protected function getPackageProviders($app): array
  {
      return [HefestoSharedServiceProvider::class, ArcopPanelServiceProvider::class];
  }

  protected function defineEnvironment($app): void
  {
      $app['config']->set('database.default', 'testing');
      $app['config']->set('app.key', 'base64:'.base64_encode(str_repeat('k', 32)));
      $app['config']->set('auth.providers.users.model', Funcionario::class);
      $app['config']->set('privacidad.sistema', 'hefesto-pruebas');
      $app['config']->set('privacidad.disco_evidencia', 'evidencia');
      $app['config']->set('privacidad.plazo_respuesta_dias', 30);
      $app->bind(BuscaTitulares::class, BuscadorDePrueba::class);
      $app->bind(VerificadorIdentidad::class, VerificadorDePrueba::class);
      $app->bind(PropagaSupresion::class, SupresionSoloLocal::class);
  }

  protected function defineDatabaseMigrations(): void
  {
      $this->loadMigrationsFrom(__DIR__.'/database/migrations');
  }

  protected function defineRoutes($router): void
  {
      $router->get('/login', fn () => 'pantalla de ingreso')->name('login');
      $router->middleware('web')->get('/ajeno/{solicitud}', fn (SolicitudAjena $solicitud) => 'ajena '.$solicitud->nombre);
      $router->get('/personas/{persona}', fn (string $persona) => 'ficha '.$persona)->name('adoptante.personas.show');
  }

  protected function setUp(): void
  {
      parent::setUp();
      Storage::fake('evidencia');
      if ($this->mapearPermisos) {
          foreach (Permisos::todos() as $permiso) {
              Gate::define($permiso, fn (Funcionario $f): bool => in_array($permiso, $f->permisos, true));
          }
      }
  }
  ```
- `tests/SinMapeoTestCase.php`: `final class SinMapeoTestCase extends TestCase { protected bool $mapearPermisos = false; }`.
- `tests/database/migrations/2026_01_01_000000_crear_tablas_de_prueba.php`: tablas `funcionarios` (`id`, `nombre`,
  `permisos` json, `remember_token` nullable, timestamps), `personas_prueba` (`id`, `nombre`, `documento`, `correo`
  nullable, `telefono` nullable, `fecha_nacimiento` date nullable, timestamps) y `solicitudes_ajenas` (`id`, `nombre`, timestamps).
- `tests/Fixtures/Funcionario.php`: `final class Funcionario extends Illuminate\Foundation\Auth\User`, `$table = 'funcionarios'`,
  `$fillable = ['nombre', 'permisos']`, cast `permisos => array`.
- `tests/Fixtures/PersonaDePrueba.php`: `final class PersonaDePrueba extends Model implements TitularDeDatos`,
  `$table = 'personas_prueba'`, `$fillable` con las columnas, cast `fecha_nacimiento => date`. `titularNombre()` ⇒
  `nombre`; `titularDocumento()` ⇒ `documento`; `exportarDatosPersonales()` ⇒ `['nombre'=>…,'documento'=>…,'correo'=>…,'telefono'=>…]`;
  `purgarDatosSensibles()` ⇒ `telefono = null` y `save()`; `anonimizar()` ⇒ `nombre = 'Anonimizado'`,
  `documento = 'anonimizado-'.$this->getKey()`, `correo = null`, `save()`; `camposRectificables()` ⇒
  `['nombre', 'correo', 'telefono']`; `fechaNacimientoTitular()` ⇒ `fecha_nacimiento`.
- `tests/Fixtures/BuscadorDePrueba.php` (`implements BuscaTitulares`): `buscar()` ⇒ personas cuyo `nombre` contiene el
  término (`like`) o cuyo `documento` es igual, como `[id => EtiquetaDeTitular::de($p)]`; `encontrar()` ⇒
  `PersonaDePrueba::find($clave)`; `comoSeBusca()` ⇒ `'Por nombre o por documento.'`.
- `tests/Fixtures/VerificadorDePrueba.php` (`implements VerificadorIdentidad`): si `$contexto['credencial'] === $contexto['titular']->titularDocumento()`
  ⇒ `new ResultadoVerificacion(true, 'documento_en_meson', ['documento_hash' => hash('sha256', $contexto['credencial'])])`;
  si no ⇒ `ResultadoVerificacion::fallida('documento_en_meson', 'El documento presentado no corresponde a la persona.')`.
- `tests/Fixtures/SolicitudAjena.php`: modelo `final`, tabla `solicitudes_ajenas`, `$fillable = ['nombre']`.
- `tests/Pest.php`:
  ```php
  <?php

  use Hefesto\Arcop\Permisos;
  use Hefesto\Arcop\Tests\Fixtures\Funcionario;
  use Hefesto\Arcop\Tests\Fixtures\PersonaDePrueba;
  use Hefesto\Arcop\Tests\SinMapeoTestCase;
  use Hefesto\Arcop\Tests\TestCase;
  use Hefesto\Shared\Privacidad\Modelos\Solicitud;
  use Hefesto\Shared\Privacidad\ResultadoVerificacion;
  use Hefesto\Shared\Privacidad\Solicitudes;
  use Hefesto\Shared\Privacidad\TipoDeSolicitud;

  uses(TestCase::class)->in('Feature');
  uses(SinMapeoTestCase::class)->in('SinMapeo');

  /** @param list<string> $permisos */
  function funcionario(array $permisos = [Permisos::VER, Permisos::RECIBIR, Permisos::RESOLVER]): Funcionario
  {
      static $n = 0;
      $n++;

      return Funcionario::create(['nombre' => 'Funcionario '.$n, 'permisos' => $permisos]);
  }

  /** @param array<string, mixed> $atributos */
  function persona(array $atributos = []): PersonaDePrueba
  {
      return PersonaDePrueba::create(array_merge([
          'nombre' => 'Rocío Fuentes Lagos',
          'documento' => '11.111.111-1',
          'correo' => 'rocio@example.cl',
          'telefono' => '+56911112222',
          'fecha_nacimiento' => now()->subYears(40)->toDateString(),
      ], $atributos));
  }

  function registrarSolicitud(PersonaDePrueba $persona, TipoDeSolicitud $tipo, Funcionario $quienRecibe): Solicitud
  {
      test()->actingAs($quienRecibe);

      return app(Solicitudes::class)->registrar(
          $persona, $tipo, 'Pide conocer los datos personales que el sistema guarda.', new ResultadoVerificacion(true, 'prueba'),
      );
  }
  ```

Orden TDD: crear `composer.json`, `phpunit.xml`, `tests/` (TestCase, fixtures, Pest.php y los tests de abajo), correr
`COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress`, luego el rojo, luego el resto.

Tests (COMPLETOS):

`tests/Feature/EmpaquetadoTest.php`
```php
<?php

use Hefesto\Arcop\ArcopPanelServiceProvider;
use Illuminate\Support\Facades\File;

it('declara en require solo lo que el panel usa', function () {
    $composer = json_decode((string) file_get_contents(__DIR__.'/../../composer.json'), true, flags: JSON_THROW_ON_ERROR);

    expect(array_keys($composer['require']))->toBe([
        'php', 'hefesto/laravel-shared', 'illuminate/http', 'illuminate/routing', 'illuminate/support', 'illuminate/view',
    ]);
    expect($composer['extra']['laravel']['providers'])->toBe([ArcopPanelServiceProvider::class]);
});

it('no trae JavaScript propio', function () {
    expect(file_exists(__DIR__.'/../../package.json'))->toBeFalse();
    expect(glob(__DIR__.'/../../resources/*/*.js') ?: [])->toBe([]);
});

it('publica cada pieza con su etiqueta', function (string $etiqueta, string $destino) {
    $this->artisan('vendor:publish', ['--tag' => $etiqueta, '--force' => true])->assertSuccessful();

    expect(File::exists(base_path($destino)))->toBeTrue();

    File::delete(base_path($destino));
})->with([
    'config' => ['arcop-panel-config', 'config/arcop-panel.php'],
    'vistas' => ['arcop-panel-views', 'resources/views/vendor/arcop-panel/layouts/app.blade.php'],
    'css' => ['arcop-panel-css', 'public/vendor/arcop-panel/arcop-panel.css'],
    'migración' => ['arcop-panel-migrations', 'database/migrations/2026_09_03_000000_agregar_solicitud_ref_a_privacidad_bitacora.php'],
]);

it('acota cada selector del CSS al prefijo arcop-', function () {
    $css = (string) preg_replace('#/\*.*?\*/#s', '', (string) file_get_contents(__DIR__.'/../../resources/css/arcop-panel.css'));
    preg_match_all('/([^{}]+)\{/', $css, $bloques);

    $selectores = [];
    foreach ($bloques[1] as $bloque) {
        $bloque = trim($bloque);
        if ($bloque === '' || str_starts_with($bloque, '@')) {
            continue;
        }
        foreach (explode(',', $bloque) as $selector) {
            $selectores[] = trim($selector);
        }
    }

    expect($selectores)->not->toBeEmpty();
    foreach ($selectores as $selector) {
        expect($selector)->toContain('.arcop-');
    }
});

it('sigue el tema del sistema y los tokens de Hefesto', function () {
    $css = (string) file_get_contents(__DIR__.'/../../resources/css/arcop-panel.css');

    expect($css)
        ->toContain('prefers-color-scheme: dark')
        ->toContain(':root:not([data-hf-theme="light"]) .arcop-cuerpo')
        ->toContain('[data-hf-theme="dark"] .arcop-cuerpo')
        ->toContain('[data-hf-theme="light"] .arcop-cuerpo')
        ->toContain('.dark .arcop-cuerpo')
        ->toContain('var(--hf-')
        ->toContain(':focus-visible')
        ->toContain('prefers-reduced-motion: reduce');
});
```

`tests/Feature/PermisosTest.php`
```php
<?php

use Hefesto\Arcop\ArcopPanelServiceProvider;
use Hefesto\Arcop\Permisos;
use Illuminate\Support\Facades\Gate;

it('declara los tres permisos en orden', function () {
    expect(Permisos::todos())->toBe(['arcop.ver', 'arcop.recibir', 'arcop.resolver']);

    foreach (Permisos::todos() as $permiso) {
        expect(Gate::has($permiso))->toBeTrue();
    }
});

it('manda al anónimo a la pantalla de ingreso del sistema', function () {
    $this->get('/privacidad/solicitudes')->assertRedirect(route('login'));
});

it('avisa en castellano si el adoptante no enlazó el buscador o el verificador', function () {
    app()->offsetUnset(\Hefesto\Shared\Privacidad\Contratos\BuscaTitulares::class);
    app()->offsetUnset(\Hefesto\Shared\Privacidad\Contratos\VerificadorIdentidad::class);
    app()->register(ArcopPanelServiceProvider::class, true);

    expect(fn () => app(\Hefesto\Shared\Privacidad\Contratos\BuscaTitulares::class))
        ->toThrow(\Hefesto\Arcop\AdoptanteIncompleto::class, 'no declaró cómo busca a los titulares');
    expect(fn () => app(\Hefesto\Shared\Privacidad\Contratos\VerificadorIdentidad::class))
        ->toThrow(\Hefesto\Arcop\AdoptanteIncompleto::class, 'identidad acreditada en su mesón');
});

it('no pisa un permiso que el adoptante ya definió', function () {
    Gate::define(Permisos::VER, fn () => true);
    app()->register(ArcopPanelServiceProvider::class, true);

    $this->actingAs(funcionario([]));

    expect(Gate::allows(Permisos::VER))->toBeTrue();
});
```

`tests/SinMapeo/PermisosPorDefectoTest.php`
```php
<?php

use Hefesto\Arcop\Permisos;
use Illuminate\Support\Facades\Gate;

it('cierra el panel si el adoptante no mapeó los permisos', function () {
    $this->actingAs(funcionario())->get('/privacidad/solicitudes')->assertForbidden();

    foreach (Permisos::todos() as $permiso) {
        expect(Gate::allows($permiso))->toBeFalse();
    }
});
```

Verificación:
- Rojo: `bash $S/verificar.sh rl-l5-1 1 --rojo 'vendor/bin/pest tests/Feature/EmpaquetadoTest.php tests/Feature/PermisosTest.php tests/SinMapeo'`
- Verde: `bash $S/verificar.sh rl-l5-1 1 'vendor/bin/pest tests/Feature/EmpaquetadoTest.php tests/Feature/PermisosTest.php tests/SinMapeo && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`

Criterios: todos los casos de los tres archivos pasan (el dataset de publicación son 4); `composer validate --no-check-publish --no-check-lock` sin errores;
ningún archivo contiene `<script` ni `style=`.

Commit: `git commit --only -- composer.json .gitignore LICENSE phpunit.xml phpstan.neon config src routes resources database tests -m "Esqueleto del panel ARCOP limpio: empaquetado, permisos denegados por defecto y estilos acotados"`

## Tarea 2: bandeja de solicitudes

Archivos:
- `src/Http/Controllers/BandejaController.php` (`final`), `index(Request $request): View`:
  - `$sistema = config('privacidad.sistema')`; si no es string no vacío ⇒ consulta vacía (`whereRaw('1 = 0')`) y la
    vista muestra «Falta declarar PRIVACIDAD_SISTEMA: la bandeja no muestra solicitudes.».
  - Filtro `?filtro=` en `todas` (defecto), `pendientes`, `vencidas`, `por_vencer`; valor desconocido ⇒ `todas`.
    Aplicar con los scopes del modelo (`$consulta->pendientes()`, `->vencidas()`, `->porVencer()`).
  - `Solicitud::query()->where('sistema', $sistema)->with('titular')->orderBy('vence_en')->orderBy('id')->paginate(25)->withQueryString()`.
- `resources/views/solicitudes/index.blade.php`: `<h1>` con `config('arcop-panel.titulo')`, `@include('arcop-panel::partes.avisos')`,
  filtro como formulario GET (`<label for="filtro">`, `<select id="filtro" name="filtro">`, botón «Filtrar»), tabla con
  `<caption>`, `<th scope="col">` (N.º, Tipo, Titular, Estado, Vence, Plazo) y por fila: N.º, `tipo->etiqueta()`,
  `EtiquetaDeTitular::deLaSolicitud($s)`, `estado->etiqueta()`, `vence_en->format('d-m-Y')`,
  `PlazoLegal::de($s)->etiqueta()` y el enlace `<a href="{{ route('arcop.solicitudes.show', $s) }}">Ver la solicitud N.º {{ $s->getKey() }}</a>`
  (la ruta `show` llega en la Tarea 3: en esta tarea, si `Route::has('arcop.solicitudes.show')` es falso, mostrar el
  texto «la solicitud N.º …» sin enlace). Sin filas: «No hay solicitudes que mostrar.». Debajo `{{ $solicitudes->links('arcop-panel::partes.paginacion') }}`.
- `resources/views/partes/paginacion.blade.php`: solo si `$paginator->hasPages()`;
  `<nav class="arcop-paginacion" aria-label="Paginación de solicitudes">`, enlace anterior con `rel="prev"` (si hay),
  números de página con la actual como `<span aria-current="page">`, enlace siguiente con `rel="next"` (UNA vez, si
  hay). Sin clases Tailwind (`sm:`, `md:`, `hidden`…).

Test `tests/Feature/BandejaTest.php`:
```php
<?php

use Hefesto\Arcop\Tests\Fixtures\SolicitudAjena;
use Hefesto\Shared\Privacidad\TipoDeSolicitud;

it('pagina de a 25 con navegación accesible y propia', function () {
    $f = funcionario();
    $p = persona();
    foreach (range(1, 26) as $i) {
        registrarSolicitud($p, TipoDeSolicitud::Acceso, $f);
    }

    $html = $this->actingAs($f)->get('/privacidad/solicitudes')->assertOk()
        ->assertSee('Paginación de solicitudes')
        ->assertSee('aria-current="page"', false)
        ->assertDontSee('sm:hidden', false)
        ->getContent();

    expect(substr_count($html, 'rel="next"'))->toBe(1);
    expect(substr_count($html, 'la solicitud N.º'))->toBe(25);

    $segunda = $this->get('/privacidad/solicitudes?page=2')->assertOk()->getContent();
    expect(substr_count($segunda, 'la solicitud N.º'))->toBe(1);
});

it('no muestra solicitudes de otro sistema', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);
    $s->forceFill(['sistema' => 'otro-organismo'])->save();

    $this->actingAs($f)->get('/privacidad/solicitudes')->assertOk()->assertDontSee('la solicitud N.º', false);
});

it('sin PRIVACIDAD_SISTEMA la bandeja sale vacía y lo dice', function () {
    $f = funcionario();
    registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);
    config(['privacidad.sistema' => null]);

    $this->actingAs($f)->get('/privacidad/solicitudes')->assertOk()
        ->assertSee('PRIVACIDAD_SISTEMA')
        ->assertDontSee('la solicitud N.º', false);
});

it('filtra las vencidas con la misma regla del módulo', function () {
    $f = funcionario();
    $vencida = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);
    $vencida->forceFill(['vence_en' => now()->subDay()])->save();
    $enPlazo = registrarSolicitud(persona(['nombre' => 'Tomás Vera']), TipoDeSolicitud::Acceso, $f);

    $this->actingAs($f)->get('/privacidad/solicitudes?filtro=vencidas')->assertOk()
        ->assertSee('la solicitud N.º '.$vencida->getKey(), false)
        ->assertDontSee('la solicitud N.º '.$enPlazo->getKey(), false);
});

it('no secuestra el parámetro {solicitud} del sistema adoptante', function () {
    registrarSolicitud(persona(), TipoDeSolicitud::Acceso, funcionario());
    $ajena = SolicitudAjena::create(['nombre' => 'Permiso de circulación']);

    expect($ajena->getKey())->toBe(1);
    $this->get('/ajeno/1')->assertOk()->assertSee('ajena Permiso de circulación');
});
```

Verificación:
- Rojo: `bash $S/verificar.sh rl-l5-1 2 --rojo 'vendor/bin/pest tests/Feature/BandejaTest.php'`
- Verde: `bash $S/verificar.sh rl-l5-1 2 'vendor/bin/pest tests/Feature/BandejaTest.php && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`

Criterios: 5 casos verdes; la bandeja nunca consulta sin `where('sistema', …)`.

Commit: `git commit --only -- src routes resources tests -m "Bandeja ARCOP: paginación propia accesible, filtros por plazo y aislamiento por sistema"`

## Tarea 3: ficha de la solicitud y línea de tiempo

Archivos:
- `routes/arcop.php`: agregar
  `Route::get('solicitudes/{solicitudArcop}', [FichaController::class, 'show'])->middleware('can:'.Permisos::VER)->name('solicitudes.show');`
  DESPUÉS de cualquier ruta `solicitudes/recibir…` futura (dejar el comentario «las rutas solicitudes/recibir van antes que esta»).
  En la bandeja quitar el `Route::has` provisional y enlazar siempre.
- `src/Expediente/EtiquetasDeEvento.php`: `final class EtiquetasDeEvento`, `public static function para(string $evento): string`
  con este mapa (redacción propia) y `'Evento registrado'` para cualquier otro:
  `solicitud.registrada` ⇒ «Recepción de la solicitud»; `solicitud.acogida` ⇒ «Solicitud acogida»;
  `solicitud.acogida_parcial` ⇒ «Solicitud acogida en parte»; `solicitud.rechazada` ⇒ «Solicitud rechazada»;
  `bloqueo.aplicado` ⇒ «Tratamiento bloqueado mientras se resuelve»; `bloqueo.levantado` ⇒ «Bloqueo levantado»;
  `bloqueo.definitivo` ⇒ «Cese definitivo del tratamiento»; `datos.exportados` ⇒ «Copia de los datos preparada»;
  `informacion.entregada` ⇒ «Información entregada»; `rectificacion.aplicada` ⇒ «Datos rectificados»;
  `rectificacion.fallida` ⇒ «Rectificación no aplicada»; `supresion.aplicada` ⇒ «Datos suprimidos»;
  `supresion.parcial` ⇒ «Supresión parcial con cese del tratamiento»; `supresion.fallida` ⇒ «Supresión no aplicada»;
  `retencion.aplicada` ⇒ «Plazo de conservación cumplido»; `arcop.expediente.descargado` ⇒ «Descarga del expediente».
- `src/Expediente/LineaDeTiempo.php`: `final class LineaDeTiempo`, método de instancia
  `/** @return Collection<int, EntradaBitacora> */ public function de(Solicitud $solicitud): Collection`:
  `EntradaBitacora::query()->where('sistema', $solicitud->sistema)`, y si `Schema::hasColumn('privacidad_bitacora', 'solicitud_ref')`
  ⇒ `->where('solicitud_ref', (string) $solicitud->getKey())`; si no ⇒ `->where('datos->solicitud_id', $solicitud->getKey())`;
  `->orderBy('ocurrido_en')->orderBy('id')->get()`. (Clase interna: no es API pública.)
- `src/Http/Controllers/FichaController.php` (`final`): `show(Solicitud $solicitudArcop, LineaDeTiempo $linea): View`
  con la vista `arcop-panel::solicitudes.show`.
- `resources/views/solicitudes/show.blade.php`: `<h1>Solicitud N.º {{ id }}</h1>`, avisos, una `<dl class="arcop-datos">`
  con Titular (`EtiquetaDeTitular::deLaSolicitud`), Tipo, Estado, Presentada por (`solicitante->etiqueta()`), Recibida
  (`recibida_en->format('d-m-Y H:i')`), Vence (`vence_en->format('d-m-Y')`), Plazo (`PlazoLegal::de()->etiqueta()`),
  Detalle, y si existen Resuelta y Fundamento. Luego `<h2>Línea de tiempo</h2><ol class="arcop-linea">` con
  `<li><time datetime="{{ ISO 8601 }}">{{ d-m-Y H:i }}</time> {{ EtiquetasDeEvento::para($e->evento) }}</li>`.
  Enlace «Volver a la bandeja». Todo con `{{ }}` (nunca `{!! !!}`).

Test `tests/Feature/FichaTest.php`:
```php
<?php

use Hefesto\Shared\Privacidad\TipoDeSolicitud;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

it('muestra la línea de tiempo en castellano y nunca la clave del evento', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);

    $this->actingAs($f)->get('/privacidad/solicitudes/'.$s->getKey())->assertOk()
        ->assertSee('Recepción de la solicitud')
        ->assertDontSee('solicitud.registrada');
});

it('da 404 a una solicitud de otro sistema', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);
    $s->forceFill(['sistema' => 'otro-organismo'])->save();

    $this->actingAs($f)->get('/privacidad/solicitudes/'.$s->getKey())->assertNotFound();
    $this->get('/privacidad/solicitudes/abc')->assertNotFound();
});

it('escapa lo que viene del titular', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(['nombre' => '<script>alert(1)</script>']), TipoDeSolicitud::Acceso, $f);

    $html = $this->actingAs($f)->get('/privacidad/solicitudes/'.$s->getKey())->assertOk()->getContent();

    expect($html)->not->toContain('<script>alert(1)</script>')
        ->toContain('&lt;script&gt;alert(1)&lt;/script&gt;');
});

it('no trae scripts ni estilos en línea, así convive con una CSP estricta', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);

    foreach (['/privacidad/solicitudes', '/privacidad/solicitudes/'.$s->getKey()] as $url) {
        $html = $this->actingAs($f)->get($url)->assertOk()->getContent();
        expect($html)->not->toContain('<script')->not->toMatch('/\sstyle=/')->toContain('class="arcop-cuerpo"');
    }
});

it('usa la columna solicitud_ref cuando existe', function () {
    $f = funcionario();
    $s = registrarSolicitud(persona(), TipoDeSolicitud::Acceso, $f);
    Schema::table('privacidad_bitacora', fn (Blueprint $t) => $t->string('solicitud_ref', 191)->nullable()->index());
    DB::table('privacidad_bitacora')->update(['solicitud_ref' => DB::raw("json_extract(datos, '$.solicitud_id')")]);

    DB::enableQueryLog();
    $this->actingAs($f)->get('/privacidad/solicitudes/'.$s->getKey())->assertOk()->assertSee('Recepción de la solicitud');

    expect(collect(DB::getQueryLog())->pluck('query')->implode("\n"))->toContain('solicitud_ref');
});

it('la migración del índice no hace nada fuera de MySQL o MariaDB', function () {
    $migracion = require __DIR__.'/../../database/migrations/2026_09_03_000000_agregar_solicitud_ref_a_privacidad_bitacora.php';

    $migracion->up();
    expect(Schema::hasColumn('privacidad_bitacora', 'solicitud_ref'))->toBeFalse();
    $migracion->down();
    expect(Schema::hasColumn('privacidad_bitacora', 'solicitud_ref'))->toBeFalse();
});
```

Nota: el caso `solicitud_ref` hace un UPDATE sobre una columna nueva de `privacidad_bitacora` en SQLite. Si el paquete
compartido protegiera esa tabla con un trigger que lo impida, el test falla: NO lo saltes ni lo debilites; anótalo en
el commit y detente (es un defecto del paquete compartido, lo resuelve el arquitecto).

Verificación:
- Rojo: `bash $S/verificar.sh rl-l5-1 3 --rojo 'vendor/bin/pest tests/Feature/FichaTest.php'`
- Verde: `bash $S/verificar.sh rl-l5-1 3 'vendor/bin/pest && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`

Criterios: 6 casos verdes y toda la suite verde.

Commit: `git commit --only -- src routes resources tests -m "Ficha ARCOP con línea de tiempo legible y uso del índice solicitud_ref si existe"`

## Tarea 4: CI en el Xeon y README de adopción

Archivos:
- `.github/workflows/ci.yml`:
  ```yaml
  name: CI
  on:
    push:
      branches: [main, develop]
    pull_request:
      branches: [main, develop]
  permissions:
    contents: read
  jobs:
    calidad:
      # Con RUNNER_CI=xeon corre en el Xeon; los forks nunca corren en hardware propio.
      runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-24.04' }}
      timeout-minutes: 30
      steps:
        - uses: actions/checkout@v4
          with:
            path: hefesto-laravel-arcop-panel
        # El paquete compartido es privado: token de solo lectura que vive como secreto, nunca en el archivo.
        - uses: actions/checkout@v4
          with:
            repository: buguenocesar92/hefesto-laravel-shared
            ref: develop
            path: hefesto-laravel-shared
            token: ${{ secrets.HEFESTO_READ_TOKEN }}
        - uses: shivammathur/setup-php@v2
          with:
            php-version: '8.4'
            coverage: none
            extensions: mbstring, intl, fileinfo, pdo_sqlite, sqlite3
        - name: Dependencias
          working-directory: hefesto-laravel-arcop-panel
          run: composer install --no-interaction --no-progress --prefer-dist
        - name: Estilo, análisis y pruebas
          working-directory: hefesto-laravel-arcop-panel
          run: vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest
  ```
- `README.md` (propio, en castellano): qué es (panel Blade sin JavaScript para operadores internos; el titular no
  entra), requisitos (PHP 8.4, Laravel 12/13, `hefesto/laravel-shared` ^1.0), instalación por VCS privado, lo que el
  adoptante debe proveer (modelo `TitularDeDatos`, enlazar `BuscaTitulares` y `VerificadorIdentidad`, `PropagaSupresion`
  si tiene maestro de personas, `Gate::define` de los tres permisos, ruta `login`, `PRIVACIDAD_SISTEMA`,
  `PRIVACIDAD_DISCO_EVIDENCIA`), tabla de configuración (§ config de la Tarea 1) con la nota de que `permisos.*` ya no
  existe, permisos y separación de funciones, publicación del CSS (`php artisan vendor:publish --tag=arcop-panel-css --force`,
  recomendado en `post-update-cmd`), la migración opcional `solicitud_ref`, y garantías (sin enumeración, CSRF por la
  pila `web`, sin JS ni estilos en línea, WCAG 2.2 AA, tema claro/oscuro con `data-hf-theme`).
- `CHANGELOG.md`: `## [1.0.0] - Sin publicar` con «Reescritura desde cero del panel ARCOP sobre hefesto/laravel-shared 1.0.».

Verificación:
`bash $S/verificar.sh rl-l5-1 4 'grep -q "vars.RUNNER_CI == '"'"'xeon'"'"'" .github/workflows/ci.yml && grep -q "secrets.HEFESTO_READ_TOKEN" .github/workflows/ci.yml && grep -q "php-version: '"'"'8.4'"'"'" .github/workflows/ci.yml && grep -q "develop" .github/workflows/ci.yml && grep -q "PRIVACIDAD_DISCO_EVIDENCIA" README.md && ! grep -rniE "(^|[^[:alpha:]])muni|graneros|vecino" README.md CHANGELOG.md .github src resources config routes tests database'`

Commit: `git commit --only -- .github/workflows/ci.yml README.md CHANGELOG.md -m "CI del panel ARCOP en el Xeon y guía de adopción propia"`

## Verificación final

`bash $S/verificar.sh rl-l5-1 final 'COMPOSER_HOME=$PWD/.composer-home composer install -q --no-progress && vendor/bin/pint --test && vendor/bin/phpstan analyse --memory-limit=2G --no-progress && vendor/bin/pest && ! grep -rniE "(^|[^[:alpha:]])muni|graneros" src tests resources config routes database README.md && red-team-fuzzer . && universal-pattern-detector --with-semgrep .'`

Salida 0: Pint limpio, PHPStan nivel 8 sin errores, suite verde, sin hallazgos ALTO.

## Fuera de alcance

- Recepción (buscador, paso 2, registro, acreditación): plan `rl-l5-2`.
- Tomar, resolver, rectificar, suprimir, expediente y la prueba de separación de funciones sobre las 14 rutas: plan `rl-l5-3`.
- Cualquier archivo de `../hefesto-laravel-shared` (si su API no calza con el Diagnóstico, detente y anótalo).
- Cambiar el repositorio `path` por uno VCS, push, PR, tags y versión: los hace el arquitecto.
- Leer cualquier otra versión del panel o del paquete compartido: prohibido (sala limpia).

PLAN_LISTO
