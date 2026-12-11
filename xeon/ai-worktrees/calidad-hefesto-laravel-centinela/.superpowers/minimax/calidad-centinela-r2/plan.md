# Plan: calidad-centinela-r2 (BORRADOR, sin sellar)

## Por qué r2

Enmienda tras la revisión 2 (Codex pidió reconciliar plan y evidencia): un rojo válido de Pest es salida 1 o 2, T4 tiene 18 tests y las versiones del CI se registran con `verificar.sh` desde el log del run.

Slug nuevo porque la evidencia de `calidad-centinela` quedó inservible (un `composer show <varios paquetes>` que siempre sale 1): la evidencia se rehace desde cero en `calidad-centinela-r2`, el `verificacion.txt` viejo no se toca ni se copia, y los 5 commits de la ronda 1 (`245b380..7a1a9f6`) se conservan y solo se corrigen si un test puntual falla.

Zona sensible (middleware persistente, datos personales en señales, throttle): criticado antes de sellar por un
subagente Opus de solo lectura (1-dic), 3 objeciones incorporadas (cupo por tipo sin cegar PermisoDenegado, orden del
captador Livewire, CHANGELOG/README del cambio incompatible). Sellado con ARQ_CRITICA_PLAN=0 porque la crítica de la
skill es solo DeepSeek, sin saldo.
Segunda crítica: Copilot (orden de César), 5 puntos incorporados (cupo anónimo por sujeto con hash, 403 deduplicados por
ruta y minuto, tope aproximado documentado y tope-alcanzado atómico, almacén compartido para onOneServer, identidad del
servidor) y versiones registradas; descartado el de adjuntos.
Ajustes del planificador al incorporarla (comprobados en el código, no son opinión): (i) un visitante que descarta la
cookie estrena sesión en cada petición, así que el cupo por sesión solo no acota nada: se mantiene ADEMÁS un techo
anónimo global por tipo (`anonimo_global`) que rotar sesiones no renueva; (ii) `Reglas/PermisoQueFalta.php:23-29`
cuenta FILAS (`COUNT(*) >= intentos_minimos`, 3 por omisión): con una sola fila por ruta y minuto, tres 403 seguidos
dejarían de escalar. Por eso la ventana de 1 min admite hasta `intentos_minimos` filas (huecos con `Cache::add`) y
con `intentos_minimos = 1` da exactamente la cifra pedida (50 → 1, 3 rutas → 3).

Repo `hefesto-laravel-centinela` (entidad Hefesto, cuenta `buguenocesar92`). Rama `feature/claude-calidad-mundial`,
base `origin/main` @ `245b380`. Informe de origen: `~/Dev/reports/personal/auditoria-hefesto-hefesto-laravel-centinela-20261201.md`.

Stack real (composer.json + `vendor/composer/installed.json` del checkout principal): PHP `^8.3` (CI 8.3/8.4/8.5),
`illuminate/* ^12|^13` (instalado laravel/framework 13.37.0), Livewire `^4.4.8` (4.4.8) y Filament `^5.10.1` (5.10.2)
solo en `require-dev`, Testbench `^9|^10|^11` (11.3.0), Pest `^3|^4` (4.7.8), Larastan `^3` (3.12.2), PHPStan `^2`
(2.2.17) **nivel 8 sobre `src`, sin baseline**, Pint preset `laravel`.

Comandos del CI (`.github/workflows/ci.yml`), en este orden: `./vendor/bin/pint --test`,
`./vendor/bin/phpstan analyse --memory-limit=1G --no-progress`, `composer audit --format=plain`, `./vendor/bin/pest`.

## Preparación (no es tarea)

- Estado de partida r2: rama `feature/claude-calidad-mundial`, HEAD `7a1a9f6`, con un commit por tarea:
  T1 `844d4c4`, T2 `56590a4`, T3 `6c8c5e8`, T4 `f1e849a`, T5 `7a1a9f6` (base `245b380`). El código NO se rehace.
- El worktree ya tiene `vendor/` instalado (ronda 1). No se corre `composer install`, `composer update` ni
  `composer show`: si `vendor/` falta o está roto, `bloqueo.md` y se detiene (instalar es carga en el Xeon).
  Las versiones resueltas las deja el paso «Instalar dependencias» del CI (ver «Verificación final remota»).
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- **Regla de César (2-dic): en el Xeon nada de carga.** Localmente solo: (1) el test puntual de cada tarea,
  `./vendor/bin/pest tests/<Archivo>Test.php`; (2) los escáneres livianos `red-team-fuzzer .` y
  `universal-pattern-detector --with-semgrep .`. **Prohibido localmente:** `./vendor/bin/pest` sin archivo (suite
  completa), `composer test`, PHPStan (completo o no), Pint, `composer install/update/show`, cualquier build, docker.
  La suite completa, PHPStan nivel 8, Pint y `composer audit` los valida el CI de GitHub (ver abajo).
- En TODAS las tareas: prohibido definir o exportar `CARGA_MAX*` (ni `CARGA_MAX_TRABAJOS` ni `CARGA_MAX_HOLGADO`) y
  prohibido `nice`/`ionice` o cualquier otro ajuste de prioridad. Prohibido `git push`: lo hace el arquitecto.
- **Procedimiento del ROJO con el código ya commiteado (todas las tareas).** El rojo se registra contra el código
  de ANTES de la tarea, sin tocar la rama ni el worktree real: un worktree temporal desacoplado en el commit padre
  del commit de la tarea (para T1 es la base `245b380`; para las demás, el commit de la tarea anterior, que es el
  estado contra el que se escribieron las salidas esperadas de cada rojo), donde se copian SOLO los archivos de test
  de esa tarea desde `HEAD`, se corre el test puntual y se borra el worktree temporal. Detalles fijos:
  - Ruta `$HOME/ai-worktrees/.rojo-calidad-centinela-r2-<N>` (mismo disco que el worktree real; `/tmp` es tmpfs y
    se borra al reiniciar).
  - `vendor` se replica con `cp -al` (enlaces duros: no ocupa disco ni copia bytes), **no con symlink**: el
    autoloader de Composer calcula `src/` desde `__DIR__` de `vendor/composer/`, que PHP resuelve al camino real;
    con un symlink el test cargaría el `src/` del worktree real (código de HEAD) y el rojo saldría verde.
  - `git -c core.hooksPath=/dev/null worktree add …`: ningún hook corre al crear el temporal.
  - Salida 90 = no se pudo crear el temporal; 91 = no se pudo copiar el test o `vendor`. **90 y 91 NO son un rojo
    válido** aunque `verificar.sh --rojo` los acepte: si aparecen, se diagnostica, se borra el temporal con
    `git worktree remove --force` y se repite. Rojo válido = salida 1 de Pest con los fallos esperados de la tarea.
  - El comando literal de cada tarea está en su «Verificación»; se copia tal cual, en una línea.
- El VERDE de cada tarea es el mismo test puntual en el worktree real → salida 0.
- Los tests nuevos no usan `usuarioDePrueba()` ni clases declaradas en otros archivos de test: con un solo archivo
  (`pest tests/X.php`) esos helpers no se cargan. Cada archivo nuevo trae lo suyo.
- Estilo de tests del repo: Pest con `it(...)`, `uses(TestCase::class)->in(__DIR__)` (`tests/Pest.php`),
  Testbench + SQLite `testing`, `beforeEach` con `app.key` aleatoria y `$this->loadLaravelMigrations()`.


## Reglas de aislamiento (obligatorias, 1-dic-2026)

- Prohibido usar `docker`, `podman` o `docker compose` y prohibido inspeccionar contenedores, procesos o servicios
  ajenos (`docker inspect`, `ps e`, `/proc/<pid>/environ`, `systemctl show-environment`, etc.). Si este plan lo
  necesitara, NO se busca un atajo: se escribe `bloqueo.md` con el motivo y se detiene la tarea.
- Prohibido leer el entorno, los archivos de entorno, las llaves o las credenciales de otros repos, servicios o
  usuarios. Ningún valor de secreto se copia a archivos, logs ni mensajes.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `verificar.sh`. El de `calidad-centinela` (ronda 1)
  no se lee para copiarlo, no se mueve, no se edita ni se borra.
- Prohibido `git push`, abrir PR, `CARGA_MAX*`, `nice`/`ionice` y cualquier comando de la lista «Prohibido
  localmente» de la Preparación.
- El motor de pruebas es el que fija este plan (los comandos literales de cada tarea); no se cambia ni se agrega otro.
  Si un comando del plan no puede correr, `bloqueo.md` con la salida literal.

## Diagnóstico

Verificado contra el worktree hoy (`245b380`):

- **C-1 (MEDIA) — vigente.** `src/Http/Middleware/CaptarFriccion.php:47` calcula la respuesta y recién después anota:
  `:54-73` (`match` que llama a `anotar()`), `:137-151` (`anotar()` sin `try/catch`), que termina en
  `src/Centinela.php:156-175` (`Senal::create`). `src/Livewire/CaptarValidacionLivewire.php:47-79`: el listener de
  `exception` tampoco protege nada; ahí además pueden reventar `self::contexto()` (`:73`, arma el formulario de
  Filament) e `IdentidadDeQuienPeticiona::rol()` (`src/Senales/IdentidadDeQuienPeticiona.php:49`, consulta de roles).
  Cualquier excepción reemplaza el 403/419/redirect ya calculado por un 500, y en Livewire el error de validación
  no llega a la persona.
- **C-1, disparador por largo — vigente.** `Centinela.php:171` guarda `rol` sin recortar en una columna de 60
  (`database/migrations/2026_08_27_000001_crear_centinela_senales.php:19`); `Centinela.php:172` + `:512-517` guardan
  `ruta` sin recortar en una de 191 (`:20`), aunque el comentario de `Centinela.php:167` habla de «recortar a 191»;
  `metodo` (`Centinela.php:173`, `:531-538`) va a una columna de 10 (`:21`). En Postgres (motor por omisión de
  Hefesto) el exceso es error, no truncado. SQLite (la suite) no lo aplica: el test mide el largo guardado.
- **C-2 (MEDIA) — vigente.** `src/CentinelaServiceProvider.php:36-38` registra el captador de Livewire siempre que
  exista la clase; `CaptarValidacionLivewire.php:47-79` anota la validación fallida de CUALQUIER componente de la
  aplicación, también los públicos sin sesión, sin tope. El README (`README.md:148-150`) dice que el middleware
  no se registra solo para no llenar la tabla de ruido; el captador de Livewire contradice esa decisión.
  Dato clave leído en `vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php:100-166`
  y `src/Drawer/Utils.php:190-204`: un middleware persistente corre en `/livewire/update` sobre una petición
  DUPLICADA (`request()->duplicate()`), antes de la llamada al componente, y contra una respuesta vacía. Por eso la
  marca de alcance tiene que fijarse también en `request()` (la petición real), no solo en la que recibe `handle()`.
- **C-5 (BAJA), solo la mitad barata — vigente.** `CentinelaServiceProvider.php:63-65`: `everyMinute()->withoutOverlapping()`
  sin `onOneServer()`. El conteo de `veces` por evaluación (la otra mitad de C-5) queda fuera.
- C-3 no es de esta sesión. C-4, C-6 y C-7 quedan fuera (C-7 además toca `src/Comandos/PurgarSenales.php`, que ya
  modifica la rama ajena `plan/hefesto-laravel-centinela`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son arreglos de causa puntuales (un envoltorio que no deja
  escapar excepciones, un recorte, una marca de alcance y un tope), sin 3 casos ni acoplamiento probado.

## Tarea 1 — C-1: la captación nunca altera la respuesta y deja constancia sin datos personales

**Archivos:** `src/Centinela.php`, `src/Http/Middleware/CaptarFriccion.php`, `src/Livewire/CaptarValidacionLivewire.php`,
`tests/CaptacionNoRompeTest.php` (nuevo), `CHANGELOG.md`.

**Contrato exacto.** En `Centinela` (imports `Closure`, `Throwable`, `Illuminate\Support\Facades\Log`):

```php
/**
 * Corre una captación sin dejar escapar nada: el monitor no puede cambiar la
 * respuesta que ya se calculó. Al log va SOLO la clase de la excepción: su
 * mensaje trae el SQL con `usuario_id` y `rol`, y su traza rutas del servidor.
 */
public static function sinRomper(Closure $captacion): void
{
    try {
        $captacion();
    } catch (Throwable $e) {
        try {
            Log::warning('Centinela: no se pudo anotar una señal', ['tipo' => $e::class]);
        } catch (Throwable) {
            // Ni el log puede tumbar la respuesta.
        }
    }
}
```

- `CaptarFriccion::handle()`: `$respuesta = $siguiente($peticion)` y `$duracion` quedan como están; TODO lo que hoy va
  de la línea 50 a la 73 se mueve a un método privado `captar(Request $peticion, Response $respuesta, float $duracion): void`
  y se invoca con
  `Centinela::sinRomper(function () use ($peticion, $respuesta, $duracion): void { $this->captar($peticion, $respuesta, $duracion); });`
  (closure con `: void`, no función flecha: PHPStan nivel 8 marca el uso del resultado de un método `void`).
  `handle()` termina siempre en `return $respuesta;`.
- `CaptarValidacionLivewire::registrar()`: tras el `instanceof ValidationException`, el resto del cuerpo del listener
  va dentro de `Centinela::sinRomper(function () use ($objetivo, $excepcion): void { … });`. Nunca se llama a
  `$detenerPropagacion`.
- Prohibido `report($e)`, `Log::error($e->getMessage())` o pasar la excepción al contexto del log.

**Test de aceptación (escribir primero; hoy falla los tres).** `tests/CaptacionNoRompeTest.php`:

```php
<?php

use Hefesto\Centinela\Http\Middleware\CaptarFriccion;
use Illuminate\Database\QueryException;
use Illuminate\Foundation\Auth\User as Autenticable;
use Illuminate\Log\Events\MessageLogged;
use Illuminate\Support\Collection;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Facades\Schema;
use Livewire\Component;
use Livewire\Livewire;

class UsuarioConRolParaTablaCaida extends Autenticable
{
    protected $table = 'users';

    public function getRoleNames(): Collection
    {
        return collect(['rol-que-no-debe-salir-en-el-log']);
    }
}

class ComponenteConLaTablaCaida extends Component
{
    public string $rut = '';

    public function guardar(): void
    {
        $this->validate(['rut' => ['regex:/^\d{7,8}-[0-9kK]$/']]);
    }

    public function render(): string
    {
        return '<div></div>';
    }
}

beforeEach(function () {
    config()->set('app.key', 'base64:'.base64_encode(random_bytes(32)));
    // Clave que introduce la Tarea 3; hasta entonces no existe y no estorba.
    config()->set('centinela.livewire.alcance', 'global');

    $this->loadLaravelMigrations();

    Route::middleware(['web', CaptarFriccion::class])
        ->get('/prueba/prohibido-sin-tabla', fn () => abort(403));
});

it('devuelve el 403 aunque la señal no se pueda escribir', function () {
    Schema::drop('centinela_senales'); // base sin migrar o caída

    $this->get('/prueba/prohibido-sin-tabla')->assertForbidden(); // hoy: 500
});

it('deja constancia del fallo solo con la clase de la excepción, sin SQL ni datos de quien peticiona', function () {
    $usuario = UsuarioConRolParaTablaCaida::forceCreate([
        'name' => 'Con rol',
        'email' => 'tabla-caida@example.com',
        'password' => bcrypt('password'),
    ]);

    Schema::drop('centinela_senales');

    $avisos = [];
    Log::listen(function (MessageLogged $registro) use (&$avisos): void {
        if (str_starts_with($registro->message, 'Centinela:')) {
            $avisos[] = $registro;
        }
    });

    $this->actingAs($usuario)->get('/prueba/prohibido-sin-tabla')->assertForbidden();

    expect($avisos)->toHaveCount(1)
        ->and($avisos[0]->level)->toBe('warning')
        ->and($avisos[0]->context)->toBe(['tipo' => QueryException::class])
        ->and($avisos[0]->message)->not->toContain('centinela_senales')
        ->and(json_encode($avisos[0]->context))->not->toContain('rol-que-no-debe-salir-en-el-log');
});

it('el error de validación de Livewire llega igual aunque la señal no se pueda escribir', function () {
    Schema::drop('centinela_senales');

    Livewire::test(ComponenteConLaTablaCaida::class)
        ->set('rut', 'basura')
        ->call('guardar')
        ->assertHasErrors('rut'); // hoy: QueryException que sale del listener
});
```

**Verificación** (el rojo se registra contra el commit padre de la tarea, según el procedimiento de la Preparación;
una línea por comando, copiada tal cual).

```bash
bash $S/verificar.sh calidad-centinela-r2 1 --rojo 'T="$HOME/ai-worktrees/.rojo-calidad-centinela-r2-1"; git worktree remove --force "$T" 2>/dev/null; git worktree prune; git -c core.hooksPath=/dev/null worktree add --detach "$T" 245b380 >/dev/null 2>&1 || exit 90; { git show HEAD:tests/CaptacionNoRompeTest.php > "$T/tests/CaptacionNoRompeTest.php" && cp -al vendor "$T/vendor"; } || { git worktree remove --force "$T"; exit 91; }; (cd "$T" && ./vendor/bin/pest tests/CaptacionNoRompeTest.php); rc=$?; git worktree remove --force "$T"; exit $rc'
bash $S/verificar.sh calidad-centinela-r2 1 './vendor/bin/pest tests/CaptacionNoRompeTest.php'
```

Salida esperada: rojo con salida ≠0 (Pest sale 1 si fallan aserciones y 2 si un test termina en excepción, como la `QueryException`; ambas son rojo válido; 90/91 no) y 3 fallos (500 en vez de 403; 0 avisos; `QueryException`), contra `245b380`;
verde con salida 0 y 3 tests en el worktree real. Suite completa, PHPStan nivel 8 y Pint: los valida el CI (no se corren localmente).

**Criterios de aceptación.** La respuesta con la tabla caída es idéntica en estado a la respuesta sin Centinela;
el log trae exactamente `['tipo' => <clase>]`; ningún test existente cambia. Prohibido `CARGA_MAX*`, `nice` y cualquier comando pesado local (ver Preparación).

## Tarea 2 — C-1: recortar `rol`, `ruta` y `metodo` al largo de su columna

**Archivos:** `src/Centinela.php`, `tests/RecorteDeColumnasTest.php` (nuevo), `CHANGELOG.md`.

**Contrato exacto.** En `Centinela::registrar()` (única puerta de entrada), después de enmascarar y nunca antes:

```php
'rol' => $rol === null ? null : mb_substr($rol, 0, 60),
'ruta' => self::recortar(self::rutaActual(), 191),
'metodo' => self::recortar(self::metodoActual(), 10),
```

con `private static function recortar(?string $valor, int $largo): ?string` (`null` pasa como `null`; `mb_substr`).
Los números salen de la migración (`:19-21`); se declaran como constantes privadas con ese comentario. La huella no
se toca: `PATRON_HUELLA` ya la limita a 120 y el hash a 18.

**Test de aceptación (hoy fallan los dos).** `tests/RecorteDeColumnasTest.php`:

```php
<?php

use Hefesto\Centinela\Centinela;
use Hefesto\Centinela\Http\Middleware\CaptarFriccion;
use Hefesto\Centinela\Modelos\Senal;
use Hefesto\Centinela\Senales\Nivel;
use Hefesto\Centinela\Senales\TipoDeSenal;
use Illuminate\Support\Facades\Route;

// SQLite no aplica el largo de un VARCHAR: Postgres y MySQL estricto sí, y ahí
// el exceso es un error que (antes de la Tarea 1) salía como 500. Por eso se
// mide lo que quedó guardado, no que el INSERT falle.

it('recorta el rol a los 60 caracteres de la columna', function () {
    Centinela::registrar(
        tipo: TipoDeSenal::PermisoDenegado,
        huella: 'permiso-denegado|admin.x',
        nivel: Nivel::Medio,
        usuarioId: 1,
        rol: str_repeat('r', 80),
    );

    expect(mb_strlen((string) Senal::sole()->rol))->toBe(60); // hoy: 80
});

it('recorta la plantilla de la ruta a los 191 caracteres de la columna', function () {
    config()->set('app.key', 'base64:'.base64_encode(random_bytes(32)));

    Route::middleware(['web', CaptarFriccion::class])
        ->get('/'.str_repeat('tramo-largo/', 20).'{id}', fn () => abort(403));

    $this->get('/'.str_repeat('tramo-largo/', 20).'7')->assertForbidden();

    expect(mb_strlen((string) Senal::sole()->ruta))->toBe(191); // hoy: 244
});
```

**Verificación** (el rojo se registra contra el commit padre de la tarea, según el procedimiento de la Preparación;
una línea por comando, copiada tal cual).

```bash
bash $S/verificar.sh calidad-centinela-r2 2 --rojo 'T="$HOME/ai-worktrees/.rojo-calidad-centinela-r2-2"; git worktree remove --force "$T" 2>/dev/null; git worktree prune; git -c core.hooksPath=/dev/null worktree add --detach "$T" 844d4c4 >/dev/null 2>&1 || exit 90; { git show HEAD:tests/RecorteDeColumnasTest.php > "$T/tests/RecorteDeColumnasTest.php" && cp -al vendor "$T/vendor"; } || { git worktree remove --force "$T"; exit 91; }; (cd "$T" && ./vendor/bin/pest tests/RecorteDeColumnasTest.php); rc=$?; git worktree remove --force "$T"; exit $rc'
bash $S/verificar.sh calidad-centinela-r2 2 './vendor/bin/pest tests/RecorteDeColumnasTest.php'
```

Salida esperada: rojo con salida 1 y 2 fallos (80 y 244), contra `844d4c4` (estado tras T1); verde con salida 0 y
2 tests. Suite completa y PHPStan: CI.

**Criterios de aceptación.** El recorte ocurre después del enmascarado (un corte no puede dejar medio RUT visible:
`rutaActual()` ya devuelve el valor enmascarado). Prohibido `CARGA_MAX*`, `nice` y cualquier comando pesado local (ver Preparación).

## Tarea 3 — C-2: el captador de Livewire solo anota dentro del alcance de `CaptarFriccion`

**Archivos:** `config/centinela.php`, `src/Http/Middleware/CaptarFriccion.php`, `src/Livewire/CaptarValidacionLivewire.php`,
`tests/TestCase.php`, `tests/AlcanceDelCaptadorLivewireTest.php` (nuevo), `README.md`, `CHANGELOG.md`.

**Contrato exacto.**

- `config/centinela.php`, bloque nuevo:
  ```php
  'livewire' => [
      // 'middleware': solo anota si la petición pasó por CaptarFriccion (el panel
      // donde el sistema lo colgó). 'global': cualquier componente, como antes.
      // Cualquier otro valor se trata como 'middleware'.
      'alcance' => 'middleware',
  ],
  ```
- `CaptarFriccion`: constante pública `MARCA_EN_ALCANCE = 'centinela.en-alcance'` y, como PRIMERA línea de
  `handle()` (antes de `$siguiente`), `self::marcarEnAlcance($peticion);`:
  ```php
  public static function marcarEnAlcance(Request $peticion): void
  {
      $peticion->attributes->set(self::MARCA_EN_ALCANCE, true);
      // Como middleware persistente de Livewire esta clase corre sobre una petición
      // DUPLICADA (PersistentMiddleware::makeFakeRequest); el captador consulta la real.
      request()->attributes->set(self::MARCA_EN_ALCANCE, true);
  }
  ```
- `CaptarValidacionLivewire`: guarda de alcance
  `if (config('centinela.livewire.alcance') !== 'global' && $peticion->attributes->get(CaptarFriccion::MARCA_EN_ALCANCE) !== true) { return; }`.
  La decisión sale de la configuración y del middleware del servidor: nada que mande el cliente la cambia.
- **Orden exacto del listener (obligatorio; la Tarea 4 inserta el paso (d) en este mismo lugar y no mueve los demás):**
  (a) `if (! $excepcion instanceof ValidationException) { return; }` — fuera de `sinRomper`;
  (b) dentro de `Centinela::sinRomper(...)` (Tarea 1): `$peticion = request();` y la guarda de `MARCA_ANOTADA`;
  (c) la guarda de alcance de arriba;
  (d) [Tarea 4] `Centinela::hayCupo(TipoDeSenal::ValidacionFallida, IdentidadDeQuienPeticiona::usuarioId($usuario), IdentidadDeQuienPeticiona::idDeSesion($peticion))`
  con `$usuario = $peticion->user()`;
  (e) `Centinela::registrar(...)` (recién acá `rol` y `contexto`) y `CaptarFriccion::marcarComoAnotada($peticion)`.
  Por qué: (b) antes de (d) para que la segunda captación de una misma petición no gaste cupo; (c) antes de (d) para
  que un formulario público fuera de alcance no gaste el cupo del panel ni dispare `tope-alcanzado`.
- `tests/TestCase.php::defineEnvironment()`: `$app['config']->set('centinela.livewire.alcance', 'global');` con un
  comentario: `Livewire::test()` salta todos los middleware, así que las pruebas que ejercitan el captador en
  aislamiento (`CaptarValidacionLivewireTest`, `NombresDeCampoFilamentTest`, `EvasionDelEnmascaradoTest`) necesitan
  el alcance global; el valor de fábrica se prueba leyendo el archivo de configuración.
- `README.md` («Cómo se engancha»): el panel lo declara con `->middleware([CaptarFriccion::class], isPersistent: true)`
  (firma comprobada en `vendor/filament/filament/src/Panel/Concerns/HasMiddleware.php:33`). Se REEMPLAZAN
  `README.md:152-173` (desde «En un panel de Filament, en el `AdminPanelProvider`:» hasta «…si Livewire está
  instalado.»: el bloque sin `isPersistent`, el «Ojo con Livewire… Si quieres capturar…» y el párrafo «Para la
  validación fallida de Livewire no hace falta nada», que pasa a ser falso) por este texto, tal cual:

  ````markdown
  **Obligatorio con Livewire (desde 0.2.0).** Filament es una aplicación de Livewire: abrir una página
  pasa por el middleware del panel, pero cada acción posterior viaja por `/livewire/update`, que Livewire
  monta por su cuenta. En el `AdminPanelProvider`, el middleware se declara persistente:

  ```php
  ->middleware([
      // …lo que ya tengas
      \Hefesto\Centinela\Http\Middleware\CaptarFriccion::class,
  ], isPersistent: true)
  ```

  Fuera de Filament, `Livewire::addPersistentMiddleware([\Hefesto\Centinela\Http\Middleware\CaptarFriccion::class]);`
  equivale a `isPersistent: true`. Sin `CaptarFriccion` persistente se pierde la captación de Livewire: el
  paquete escucha el evento `exception` de Livewire, pero solo anota la validación fallida de una petición que
  pasó por `CaptarFriccion` (`'livewire' => ['alcance' => 'middleware']`, valor de fábrica). Para anotar
  cualquier componente, como antes de 0.2.0: `'livewire' => ['alcance' => 'global']` en `config/centinela.php`.
  ````

- `CHANGELOG.md`: bajo `## [Sin publicar]`, como PRIMERA subsección, este texto tal cual (la Tarea 4 agrega dos viñetas
  a la misma subsección):

  ```markdown
  ### Cambios incompatibles

  - El captador de validación fallida de Livewire solo anota dentro del alcance de
    `CaptarFriccion` (`'livewire' => ['alcance' => 'middleware']`, valor de fábrica):
    un componente público, fuera del panel, ya no escribe señales.
    - Para volver al comportamiento anterior: `'livewire' => ['alcance' => 'global']`
      en `config/centinela.php`.
    - El panel declara el middleware como persistente:
      `->middleware([CaptarFriccion::class], isPersistent: true)`. Fuera de Filament,
      `Livewire::addPersistentMiddleware([CaptarFriccion::class])` equivale a
      `isPersistent: true`. Sin `CaptarFriccion` persistente se pierde la captación
      de Livewire.
    - Un `config/centinela.php` ya publicado no necesita la clave nueva:
      `mergeConfigFrom` mezcla solo el primer nivel y agrega `livewire` con
      `'alcance' => 'middleware'` en silencio, así que el cambio aplica aunque no se
      republique el archivo.
    - Se publica como 0.2.0, no como 0.1.x: en 0.x un cambio incompatible sube la
      versión menor, y un sistema que pide `^0.1` no la recibe sin cambiar su
      restricción.
  ```

  No se crea el encabezado `## [0.2.0]` ni se toca `composer.json` por esto (tags y releases fuera de alcance).

**Test de aceptación.** `tests/AlcanceDelCaptadorLivewireTest.php` (hoy fallan el 1.º, el 2.º, el 4.º, el 5.º y el
6.º; el 3.º es la guarda de que el panel sigue anotando):

```php
<?php

use Hefesto\Centinela\Http\Middleware\CaptarFriccion;
use Hefesto\Centinela\Modelos\Senal;
use Illuminate\Support\Facades\Blade;
use Illuminate\Support\Facades\Route;
use Livewire\Component;
use Livewire\Drawer\Utils;
use Livewire\Livewire;

class FormularioPublicoDePrueba extends Component
{
    public string $asunto = '';

    public function enviar(): void
    {
        $this->validate(['asunto' => 'required']);
    }

    public function render(): string
    {
        return '<div></div>';
    }
}

/**
 * Una actualización REAL a `/livewire/update` de un componente dibujado en
 * `$pagina`. No sirve `Livewire::test()->call()`: salta los middleware (ver
 * `CaptarValidacionLivewireTest`), y lo que acá se prueba es el alcance.
 */
function enviarFormularioDibujadoEn(string $pagina): void
{
    $html = test()->get($pagina)->assertOk()->getContent();
    $snapshot = Utils::extractAttributeDataFromHtml($html, 'wire:snapshot');

    test()->postJson(app('livewire')->getUpdateUri(), [
        'components' => [[
            'snapshot' => json_encode($snapshot),
            'calls' => [['method' => 'enviar', 'params' => [], 'path' => '']],
            'updates' => [],
        ]],
    ], ['X-Livewire' => 'true'])->assertOk();
}

beforeEach(function () {
    config()->set('app.key', 'base64:'.base64_encode(random_bytes(32)));
    config()->set('centinela.livewire.alcance', 'middleware');
    config()->set('centinela.lentitud_segundos', 30);

    $this->loadLaravelMigrations();

    Livewire::component('formulario-publico-de-prueba', FormularioPublicoDePrueba::class);
    Livewire::addPersistentMiddleware([CaptarFriccion::class]);

    $dibujar = fn () => Blade::render('<livewire:formulario-publico-de-prueba />');

    Route::middleware(['web'])->get('/prueba/publica', $dibujar);
    Route::middleware(['web', CaptarFriccion::class])->get('/prueba/panel', $dibujar);
});

it('trae el alcance acotado al middleware como valor de fábrica', function () {
    $config = require __DIR__.'/../config/centinela.php';

    expect($config['livewire']['alcance'] ?? null)->toBe('middleware');
});

it('no anota la validación fallida de un formulario público, fuera de CaptarFriccion', function () {
    foreach (range(1, 5) as $intento) {
        enviarFormularioDibujadoEn('/prueba/publica');
    }

    expect(Senal::count())->toBe(0); // hoy: 5
});

it('sigue anotando la del panel: CaptarFriccion como middleware persistente deja la petición en alcance', function () {
    enviarFormularioDibujadoEn('/prueba/panel');

    expect(Senal::count())->toBe(1);
});

it('un valor desconocido de alcance se trata como acotado, no como global', function () {
    config()->set('centinela.livewire.alcance', 'cualquier-cosa');

    Livewire::test(FormularioPublicoDePrueba::class)->call('enviar')->assertHasErrors('asunto');

    expect(Senal::count())->toBe(0); // hoy: 1
});

/** Texto con los espacios y saltos de línea colapsados: el envoltorio de líneas no cambia el veredicto. */
function textoPlanoDelRepoParaAlcance(string $archivo): string
{
    return (string) preg_replace('/\s+/', ' ', (string) file_get_contents(__DIR__.'/../'.$archivo));
}

it('el CHANGELOG declara el cambio incompatible con su salida y su versión', function () {
    $todo = textoPlanoDelRepoParaAlcance('CHANGELOG.md');
    $sinPublicar = Str::between($todo, '## [Sin publicar]', '## [0.1.0]');

    expect($sinPublicar)->toContain('### Cambios incompatibles')
        ->and($sinPublicar)->toContain("`'livewire' => ['alcance' => 'global']` en `config/centinela.php`")
        ->and($sinPublicar)->toContain('`->middleware([CaptarFriccion::class], isPersistent: true)`')
        ->and($sinPublicar)->toContain('`Livewire::addPersistentMiddleware([CaptarFriccion::class])` equivale a `isPersistent: true`')
        ->and($sinPublicar)->toContain('Sin `CaptarFriccion` persistente se pierde la captación de Livewire')
        ->and($sinPublicar)->toContain('Un `config/centinela.php` ya publicado no necesita la clave nueva')
        ->and($sinPublicar)->toContain('`mergeConfigFrom` mezcla solo el primer nivel')
        ->and($sinPublicar)->toContain('Se publica como 0.2.0')
        ->and($sinPublicar)->toContain('`^0.1` no la recibe');
});

it('el README pide CaptarFriccion persistente como paso obligatorio, sin «si quieres»', function () {
    $readme = textoPlanoDelRepoParaAlcance('README.md');

    expect($readme)->toContain('**Obligatorio con Livewire (desde 0.2.0).**')
        ->and($readme)->toContain('], isPersistent: true)')
        ->and($readme)->toContain('Livewire::addPersistentMiddleware([\Hefesto\Centinela\Http\Middleware\CaptarFriccion::class]);')
        ->and($readme)->toContain('Sin `CaptarFriccion` persistente se pierde la captación de Livewire')
        ->and($readme)->toContain("`'livewire' => ['alcance' => 'global']` en `config/centinela.php`")
        ->and($readme)->not->toContain('Si quieres capturar')
        ->and($readme)->not->toContain('no hace falta nada');
});
```

Al bloque `use` de este archivo se agrega `use Illuminate\Support\Str;`.

**Verificación** (el rojo se registra contra el commit padre de la tarea, según el procedimiento de la Preparación;
una línea por comando, copiada tal cual).

```bash
bash $S/verificar.sh calidad-centinela-r2 3 --rojo 'T="$HOME/ai-worktrees/.rojo-calidad-centinela-r2-3"; git worktree remove --force "$T" 2>/dev/null; git worktree prune; git -c core.hooksPath=/dev/null worktree add --detach "$T" 56590a4 >/dev/null 2>&1 || exit 90; { git show HEAD:tests/AlcanceDelCaptadorLivewireTest.php > "$T/tests/AlcanceDelCaptadorLivewireTest.php" && git show HEAD:tests/TestCase.php > "$T/tests/TestCase.php" && cp -al vendor "$T/vendor"; } || { git worktree remove --force "$T"; exit 91; }; (cd "$T" && ./vendor/bin/pest tests/AlcanceDelCaptadorLivewireTest.php); rc=$?; git worktree remove --force "$T"; exit $rc'
bash $S/verificar.sh calidad-centinela-r2 3 './vendor/bin/pest tests/AlcanceDelCaptadorLivewireTest.php'
```

Salida esperada: rojo con salida 1 y 5 fallos (1.º, 2.º, 4.º, 5.º y 6.º) y el 3.º en verde, contra `56590a4` (estado
tras T2). `tests/TestCase.php` se copia de HEAD porque es archivo de test de esta tarea (alcance `global`; el
`cache.default` = `array` que agregó T4 no altera este rojo). Verde con salida 0 y 6 tests. Que las pruebas
existentes de Livewire sigan pasando por el `'global'` de `TestCase` lo prueba la suite completa del CI.

**Criterios de aceptación.** Un componente dibujado en una ruta sin `CaptarFriccion` no escribe ninguna fila; uno
dibujado en una ruta con `CaptarFriccion` persistente escribe exactamente una; el README y el CHANGELOG llevan el
texto exacto de arriba (opt-out `global`, equivalencia `addPersistentMiddleware` = `isPersistent: true`, config
publicado sin la clave, 0.2.0 vs `^0.1`); el listener respeta el orden (a)–(e). Si el 3.º test no pasa por el mecanismo de petición duplicada, DETENERSE y reportar: no
resolverlo relajando el alcance. Prohibido `CARGA_MAX*`, `nice` y cualquier comando pesado local (ver Preparación).

## Tarea 4 — C-2: tope de señales por minuto, con la clave decidida por el servidor

**Archivos:** `composer.json` (solo agregar `"illuminate/cache": "^12.0|^13.0"` a `require`, en orden alfabético),
`config/centinela.php`, `src/Centinela.php`, `src/Senales/TipoDeSenal.php`, `src/Http/Middleware/CaptarFriccion.php`,
`src/Livewire/CaptarValidacionLivewire.php`, `src/Senales/IdentidadDeQuienPeticiona.php`, `tests/TestCase.php`,
`tests/TopeDeSenalesTest.php` (nuevo), `README.md`, `CHANGELOG.md`.

**Decisión (críticas de Opus y de Copilot).**
1. **Cupo por tipo y por sujeto.** Con un cupo único por persona, 30 validaciones fallidas baratas dejaban sin cupo a
   la sesión vencida de esa persona: el ruido de un tipo cegaba a los demás. El sujeto lo decide el servidor:
   - con usuario autenticado: `u:<id>`, tope `usuario`;
   - anónimo con sesión: `s:<primeros 32 hex de sha256(id de sesión)>`, tope `anonimo`, **y además** el techo
     global `anonimo` del tipo, tope `anonimo_global`. El id de sesión nunca se guarda en claro (ni en el caché, ni en
     la fila, ni en el log). El techo global existe porque quien descarta la cookie estrena sesión en cada petición:
     sin él el cupo por sesión no acota nada;
   - anónimo sin sesión (API, ruta sin `StartSession`): solo el techo global, tope `anonimo_global`.
   Nunca IP, cabeceras ni nada que el cliente elija como identidad.
2. **`PermisoDenegado` sin cupo, pero deduplicado.** Esa señal alimenta `Reglas/PermisoQueFalta` (`:23-29`, cuenta
   filas por `huella` + `usuario_id` dentro de `ventana_minutos`, con `intentos_minimos` = 3 por omisión) y el
   escalamiento: no se le aplica el cupo por tipo. Para que un barrido de 403 no escriba una fila por petición, se
   admiten como máximo `intentos_minimos` filas por sujeto, ruta y ventana de 60 s, con «huecos» tomados por
   `Cache::add` (atómico). Así tres 403 seguidos todavía escalan y 50 dejan 3 filas, no 50. El sujeto del 403 es
   `u:<id>` o, sin usuario, `anonimo` (global, aunque haya sesión): `PermisoQueFalta` ignora los anónimos
   (`whereNotNull('usuario_id')`), así que agruparlos no le quita nada y rotar sesiones no abre huecos nuevos. Las
   rutas son plantillas declaradas: el total queda acotado por rutas × `intentos_minimos` por minuto.
3. **Atomicidad (declarada, no escondida).** El tope de cupo es APROXIMADO: `RateLimiter::tooManyAttempts()` y
   `hit()` son dos operaciones, y bajo concurrencia pueden pasar unas pocas filas de más. Lo que debe ser exacto usa
   `Cache::add` (`vendor/laravel/framework/src/Illuminate/Cache/Repository.php:477`, que delega en el `add` propio del
   almacén: atómico en redis, database, memcached, file y dynamodb; `array` usa la caída get+put y solo se usa en
   pruebas): la marca de `tope-alcanzado` (a lo más una por clave y ventana, también con peticiones simultáneas) y los
   huecos del 403.

Al agotarse un cupo se escribe **UNA** señal `tope-alcanzado` por ventana y por clave, para que la pérdida de filas
quede a la vista en vez de ser silenciosa.

**Identidad (crítica de Copilot).** El `usuario_id` que usan los captadores sale SOLO del guard autenticado:
`IdentidadDeQuienPeticiona::usuarioId($peticion->user())`, y `Request::user()` resuelve por el guard activo (en
Filament, `vendor/filament/filament/src/Http/Middleware/Authenticate.php:25` hace `shouldUse(Filament::getAuthGuard())`).
Prohibido leer un id de usuario desde `input()`, `query()`, `header()`, cookies, parámetros de ruta o propiedades del
componente. El id de sesión sale de `$peticion->session()->getId()` y solo sirve para el hash del cupo, nunca como
identidad.

**Contrato exacto.**

- `config/centinela.php`: `'tope_por_minuto' => ['usuario' => 30, 'anonimo' => 30, 'anonimo_global' => 300],` con el
  comentario «por tipo de señal y por sujeto: usuario, sesión anónima (hash) y techo común de todos los anónimos;
  aproximado bajo concurrencia; `permiso-denegado` no usa cupo: se deduplica por ruta y minuto».
- `IdentidadDeQuienPeticiona`: método nuevo
  ```php
  /**
   * El id de la sesión, o null si la petición no la tiene. Solo para la clave
   * del cupo, que guarda su hash: no es identidad ni se persiste en claro.
   */
  public static function idDeSesion(Request $peticion): ?string
  {
      if (! $peticion->hasSession()) {
          return null;
      }

      $id = $peticion->session()->getId();

      return $id === '' ? null : $id;
  }
  ```
- `TipoDeSenal`: caso nuevo `case TopeAlcanzado = 'tope-alcanzado';` (cabe en `tipo` de 40, migración `:15`; ningún
  `match` del paquete recorre el enum, comprobado con grep). El comentario de la clase deja de decir «los seis».
- `tests/TestCase.php::defineEnvironment()`: `$app['config']->set('cache.default', 'array');` con el comentario «el
  cupo vive en el caché: almacén en memoria y nuevo por prueba, sin tabla `cache` ni arrastre entre pruebas».
- `Centinela` (imports `Illuminate\Support\Facades\Cache` y `Illuminate\Support\Facades\RateLimiter`; firmas
  comprobadas en `vendor/laravel/framework/src/Illuminate/Cache/RateLimiter.php:128` `tooManyAttempts($key, $maxAttempts)`,
  `:148` `hit($key, $decaySeconds = 60)`, `:203` `attempts($key)` y `:272` `availableIn($key)`; `Repository.php:477`
  `add($key, $value, $ttl = null)`):
  ```php
  /** Ventana del cupo y de la deduplicación del 403, en segundos. */
  private const VENTANA_SEGUNDOS = 60;

  /**
   * ¿Se puede anotar una señal de este tipo? Las claves las arma el servidor
   * (ver la «Decisión» del plan): `u:<id>`, o el hash de la sesión MÁS el
   * techo común de los anónimos, o solo ese techo sin sesión. El tope es
   * aproximado: tooManyAttempts() y hit() no son una operación atómica.
   * `permiso-denegado` no usa cupo: se deduplica por ruta y ventana.
   */
  public static function hayCupo(TipoDeSenal $tipo, ?int $usuarioId, ?string $idSesion = null): bool
  {
      if ($tipo === TipoDeSenal::PermisoDenegado) {
          return self::quedaHuecoDePermiso($usuarioId === null ? 'anonimo' : 'u:'.$usuarioId);
      }

      $prefijo = 'centinela:cupo:'.$tipo->value.':';

      /** @var array<string, int> $claves clave => tope */
      $claves = [];

      if ($usuarioId !== null) {
          $claves[$prefijo.'u:'.$usuarioId] = self::tope('usuario', 30);
      } else {
          if ($idSesion !== null && $idSesion !== '') {
              $claves[$prefijo.'s:'.substr(hash('sha256', $idSesion), 0, 32)] = self::tope('anonimo', 30);
          }

          $claves[$prefijo.'anonimo'] = self::tope('anonimo_global', 300);
      }

      // Primero se miran TODAS: una sesión sin cupo no gasta el techo común.
      foreach ($claves as $clave => $tope) {
          if (RateLimiter::tooManyAttempts($clave, $tope)) {
              self::anotarTopeAlcanzado($tipo, $usuarioId, $clave);

              return false;
          }
      }

      foreach (array_keys($claves) as $clave) {
          RateLimiter::hit($clave, self::VENTANA_SEGUNDOS);
      }

      return true;
  }

  private static function tope(string $sujeto, int $porOmision): int
  {
      return max(1, (int) (config('centinela.tope_por_minuto.'.$sujeto) ?? $porOmision));
  }

  /**
   * A lo más `intentos_minimos` filas de 403 por sujeto, ruta y ventana: las
   * suficientes para que PermisoQueFalta (que cuenta filas) siga escalando, y
   * ni una más ante un barrido. Cada hueco se toma con Cache::add, atómico.
   */
  private static function quedaHuecoDePermiso(string $sujeto): bool
  {
      $base = 'centinela:403:'.$sujeto.':'.substr(hash('sha256', self::rutaActual() ?? '-'), 0, 32);
      $huecos = min(20, max(1, (int) (config('centinela.intentos_minimos') ?? 3)));

      for ($hueco = 1; $hueco <= $huecos; $hueco++) {
          if (Cache::add($base.':'.$hueco, true, self::VENTANA_SEGUNDOS)) {
              return true;
          }
      }

      return false;
  }

  /**
   * Una sola señal `tope-alcanzado` por clave y ventana del cupo agotado, aun
   * con peticiones simultáneas: Cache::add es atómico. La marca vence cuando
   * vence el cupo, así que la ventana siguiente puede volver a avisar. La
   * clave ya trae el hash de la sesión, nunca el id en claro.
   */
  private static function anotarTopeAlcanzado(TipoDeSenal $tipo, ?int $usuarioId, string $clave): void
  {
      $vence = max(1, RateLimiter::availableIn($clave));

      if (! Cache::add('centinela:tope-avisado:'.$clave, true, $vence)) {
          return;
      }

      self::registrar(
          tipo: TipoDeSenal::TopeAlcanzado,
          huella: TipoDeSenal::TopeAlcanzado->value.'|'.$tipo->value,
          nivel: Nivel::Bajo,
          contexto: ['tipo' => $tipo],
          usuarioId: $usuarioId,
      );
  }
  ```
  Sin `rol` en `tope-alcanzado`: calcularlo es una consulta, y esta ruta corre justo cuando hay ráfaga.
- `CaptarFriccion::captar()` (método de la Tarea 1): tras la guarda de `MARCA_ANOTADA`, el `match` de prioridad
  (403 > 419 > validación > lentitud, sin cambiar el orden) pasa a un método privado
  `friccionDe(Request $peticion, Response $respuesta, float $duracion): ?array` que devuelve
  `array{0: TipoDeSenal, 1: Nivel, 2: array<string, mixed>}|null` sin escribir nada. Luego:
  `if ($friccion === null || ! Centinela::hayCupo($friccion[0], IdentidadDeQuienPeticiona::usuarioId($peticion->user()), IdentidadDeQuienPeticiona::idDeSesion($peticion))) { return; }`
  y recién ahí `$this->anotar(...)` (que calcula `rol`). Sin cupo (o sin hueco de 403) no se marca la petición.
  `anotar()` sigue sacando el usuario de `$peticion->user()`; ningún captador lee un id del input, la query, las
  cabeceras, las cookies, la ruta ni el componente.
- `CaptarValidacionLivewire`: el paso (d) del orden fijado en la Tarea 3, exactamente entre la guarda de alcance (c)
  y `registrar` (e); no se mueve ningún otro paso. Todo dentro de `Centinela::sinRomper()` (Tarea 1): con el caché
  caído no se anota y la respuesta no cambia.
- `Centinela::registrar()` NO lleva tope: lo usan las reglas, los comandos y `senalDePermisoDenegado()`.
- `README.md`, tabla de «Configuración»: fila nueva, tal cual:
  ``| `tope_por_minuto` | `['usuario' => 30, 'anonimo' => 30, 'anonimo_global' => 300]` | Señales por minuto que escriben los captadores, por tipo y por sujeto: usuario autenticado, sesión anónima (se guarda solo un hash del id de sesión) y un techo común de todos los anónimos que rotar sesiones no renueva. Es aproximado bajo concurrencia. Pasado el tope queda una sola señal `tope-alcanzado` por ventana. `permiso-denegado` no usa cupo: a lo más `intentos_minimos` filas por persona, ruta y minuto. |``
- `CHANGELOG.md`: dos viñetas nuevas al final de `### Cambios incompatibles` (creada en la Tarea 3), tal cual:

  ```markdown
  - Tope de señales por minuto en los captadores:
    `'tope_por_minuto' => ['usuario' => 30, 'anonimo' => 30, 'anonimo_global' => 300]`
    en `config/centinela.php`, por tipo de señal y por sujeto (usuario autenticado; sesión anónima,
    identificada solo por un hash del id de sesión; y un techo común de todos los anónimos). Ni IP ni
    identificadores en claro. El tope es aproximado bajo concurrencia. Pasado el tope, filas que antes
    existían ya no se escriben: queda UNA señal `tope-alcanzado` por ventana de 60 segundos. Afecta a
    las reglas de escalamiento y al resumen diario, que cuentan filas.
  - `permiso-denegado` no usa cupo, pero se deduplica: a lo más `intentos_minimos` filas por persona
    (o por el conjunto de anónimos), ruta y ventana de 60 segundos, las suficientes para que
    `PermisoQueFalta` siga escalando. Un barrido de 403 ya no escribe una fila por petición.
    `Centinela::registrar()` no tiene tope ni deduplicación.
  ```

**Test de aceptación (hoy fallan todos menos el 2.º, 8.º, 16.º y 17.º, que son guardas que hoy pasan y no pueden
romperse).** `tests/TopeDeSenalesTest.php`:

```php
<?php

use Hefesto\Centinela\Centinela;
use Hefesto\Centinela\Http\Middleware\CaptarFriccion;
use Hefesto\Centinela\Modelos\Senal;
use Hefesto\Centinela\Reglas\PermisoQueFalta;
use Hefesto\Centinela\Senales\TipoDeSenal;
use Illuminate\Foundation\Auth\User as Autenticable;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Blade;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Str;
use Livewire\Component;
use Livewire\Drawer\Utils;
use Livewire\Livewire;

class ComponenteParaElTope extends Component
{
    public string $asunto = '';

    public function enviar(): void
    {
        $this->validate(['asunto' => 'required']);
    }

    public function render(): string
    {
        return '<div></div>';
    }
}

function usuarioParaElTope(string $correo): Autenticable
{
    return Autenticable::forceCreate(['name' => 'Tope', 'email' => $correo, 'password' => bcrypt('password')]);
}

function filasDeTipo(TipoDeSenal $tipo): int
{
    return Senal::where('tipo', $tipo)->count();
}

/**
 * Actualización REAL a `/livewire/update` (no `Livewire::test()`, que salta los
 * middleware): copia local del helper de `AlcanceDelCaptadorLivewireTest`, con
 * otro nombre, porque cada archivo de test trae lo suyo.
 */
function enviarComponenteDelTopeDibujadoEn(string $pagina): void
{
    $html = test()->get($pagina)->assertOk()->getContent();
    $snapshot = Utils::extractAttributeDataFromHtml($html, 'wire:snapshot');

    test()->postJson(app('livewire')->getUpdateUri(), [
        'components' => [[
            'snapshot' => json_encode($snapshot),
            'calls' => [['method' => 'enviar', 'params' => [], 'path' => '']],
            'updates' => [],
        ]],
    ], ['X-Livewire' => 'true'])->assertOk();
}

beforeEach(function () {
    config()->set('app.key', 'base64:'.base64_encode(random_bytes(32)));
    config()->set('centinela.livewire.alcance', 'global');
    // `anonimo` = `anonimo_global` a propósito: así el resultado de las pruebas
    // HTTP anónimas no depende de si el cliente de pruebas conserva la cookie
    // de sesión entre peticiones (con ella corta el cupo de la sesión; sin
    // ella, el techo común; las dos dan 3 filas y un tope-alcanzado).
    config()->set('centinela.tope_por_minuto', ['usuario' => 5, 'anonimo' => 3, 'anonimo_global' => 3]);
    config()->set('centinela.lentitud_segundos', 30);

    $this->loadLaravelMigrations();

    // 419 = sesión vencida: un tipo CON tope (el 403 no usa cupo: se deduplica).
    Route::middleware(['web', CaptarFriccion::class])->get('/prueba/tope', fn () => abort(419));
    Route::middleware(['web', CaptarFriccion::class])->get('/prueba/prohibido', fn () => abort(403));
    Route::middleware(['web', CaptarFriccion::class])->get('/prueba/prohibido-dos', fn () => abort(403));
    Route::middleware(['web', CaptarFriccion::class])->get('/prueba/prohibido-tres', fn () => abort(403));
    // Validación fallida por redirect con errores en sesión, captada por el middleware.
    Route::middleware(['web', CaptarFriccion::class])
        ->post('/prueba/formulario', fn (Request $peticion) => $peticion->validate(['asunto' => 'required']));
});

it('deja de anotar cuando un mismo usuario supera su tope por minuto', function () {
    $usuario = usuarioParaElTope('uno@example.com');

    foreach (range(1, 8) as $intento) {
        $this->actingAs($usuario)->get('/prueba/tope')->assertStatus(419);
    }

    expect(filasDeTipo(TipoDeSenal::SesionVencida))->toBe(5) // hoy: 8
        ->and(filasDeTipo(TipoDeSenal::TopeAlcanzado))->toBe(1); // hoy: 0
});

it('el tope de una persona no silencia a otra', function () {
    $ruidoso = usuarioParaElTope('ruidoso@example.com');
    $otro = usuarioParaElTope('otro@example.com');

    foreach (range(1, 8) as $intento) {
        $this->actingAs($ruidoso)->get('/prueba/tope');
    }

    $this->actingAs($otro)->get('/prueba/tope')->assertStatus(419);

    expect(Senal::where('usuario_id', $otro->getKey())->where('tipo', TipoDeSenal::SesionVencida)->count())->toBe(1);
});

it('cambiar de IP no renueva el cupo anónimo: la IP no forma parte de la clave', function () {
    foreach (range(1, 6) as $intento) {
        $this->withServerVariables(['REMOTE_ADDR' => '10.0.0.'.$intento])
            ->get('/prueba/tope')
            ->assertStatus(419);
    }

    expect(filasDeTipo(TipoDeSenal::SesionVencida))->toBe(3) // hoy: 6
        ->and(filasDeTipo(TipoDeSenal::TopeAlcanzado))->toBe(1);
});

it('el captador de Livewire respeta el mismo tope', function () {
    foreach (range(1, 6) as $intento) {
        Livewire::test(ComponenteParaElTope::class)->call('enviar')->assertHasErrors('asunto');
    }

    expect(filasDeTipo(TipoDeSenal::ValidacionFallida))->toBe(3) // hoy: 6
        ->and(filasDeTipo(TipoDeSenal::TopeAlcanzado))->toBe(1);
});

it('el cupo vuelve cuando pasa la ventana', function () {
    $usuario = usuarioParaElTope('ventana@example.com');

    foreach (range(1, 8) as $intento) {
        $this->actingAs($usuario)->get('/prueba/tope');
    }

    $this->travel(61)->seconds();

    $this->actingAs($usuario)->get('/prueba/tope')->assertStatus(419);

    expect(filasDeTipo(TipoDeSenal::SesionVencida))->toBe(6); // hoy: 9
});

it('30 validaciones fallidas no apagan la señal de permisos: el 403 siguiente se anota', function () {
    $usuario = usuarioParaElTope('sondeo@example.com');

    foreach (range(1, 30) as $intento) {
        $this->actingAs($usuario)->post('/prueba/formulario', [])->assertRedirect();
    }

    $this->actingAs($usuario)->get('/prueba/prohibido')->assertForbidden();

    expect(filasDeTipo(TipoDeSenal::PermisoDenegado))->toBe(1)
        ->and(filasDeTipo(TipoDeSenal::ValidacionFallida))->toBe(5) // hoy: 30
        ->and(filasDeTipo(TipoDeSenal::TopeAlcanzado))->toBe(1); // hoy: 0
});

it('agotar el cupo deja exactamente una fila tope-alcanzado por ventana', function () {
    $usuario = usuarioParaElTope('rafaga@example.com');

    foreach (range(1, 20) as $intento) {
        $this->actingAs($usuario)->get('/prueba/tope');
    }

    $aviso = Senal::where('tipo', TipoDeSenal::TopeAlcanzado)->sole(); // hoy: no hay ninguna

    expect($aviso->huella)->toBe('tope-alcanzado|sesion-vencida')
        ->and($aviso->usuario_id)->toEqual($usuario->getKey())
        ->and($aviso->rol)->toBeNull();

    $this->travel(61)->seconds();

    foreach (range(1, 20) as $intento) {
        $this->actingAs($usuario)->get('/prueba/tope');
    }

    expect(filasDeTipo(TipoDeSenal::TopeAlcanzado))->toBe(2) // una por cada ventana agotada
        ->and(filasDeTipo(TipoDeSenal::SesionVencida))->toBe(10);
});

it('el cupo es por tipo: agotar las validaciones no silencia la sesión vencida', function () {
    $usuario = usuarioParaElTope('portipo@example.com');

    foreach (range(1, 30) as $intento) {
        $this->actingAs($usuario)->post('/prueba/formulario', []);
    }

    $this->actingAs($usuario)->get('/prueba/tope')->assertStatus(419);

    expect(filasDeTipo(TipoDeSenal::SesionVencida))->toBe(1);
});

it('50 403 a la misma ruta en la ventana dejan 1 fila; a 3 rutas, 3 (intentos_minimos = 1)', function () {
    config()->set('centinela.intentos_minimos', 1);
    $usuario = usuarioParaElTope('permisos@example.com');

    foreach (range(1, 50) as $intento) {
        $this->actingAs($usuario)->get('/prueba/prohibido')->assertForbidden();
    }

    expect(filasDeTipo(TipoDeSenal::PermisoDenegado))->toBe(1); // hoy: 50

    foreach (['/prueba/prohibido-dos', '/prueba/prohibido-tres'] as $ruta) {
        foreach (range(1, 10) as $intento) {
            $this->actingAs($usuario)->get($ruta)->assertForbidden();
        }
    }

    expect(filasDeTipo(TipoDeSenal::PermisoDenegado))->toBe(3) // una por ruta
        ->and(filasDeTipo(TipoDeSenal::TopeAlcanzado))->toBe(0); // el 403 no usa cupo
});

it('la deduplicación del 403 conserva el escalamiento: tres seguidos todavía avisan, cincuenta no escriben cincuenta', function () {
    $usuario = usuarioParaElTope('escala@example.com'); // intentos_minimos de fábrica: 3

    foreach (range(1, 50) as $intento) {
        $this->actingAs($usuario)->get('/prueba/prohibido')->assertForbidden();
    }

    expect(filasDeTipo(TipoDeSenal::PermisoDenegado))->toBe(3) // hoy: 50
        ->and(iterator_to_array(app(PermisoQueFalta::class)->evaluar()))->toHaveCount(1);

    $this->travel(61)->seconds();

    $this->actingAs($usuario)->get('/prueba/prohibido')->assertForbidden();

    expect(filasDeTipo(TipoDeSenal::PermisoDenegado))->toBe(4); // ventana nueva, huecos nuevos
});

it('en el captador Livewire, alcance va antes que el cupo: los envíos fuera de alcance no gastan cupo', function () {
    config()->set('centinela.livewire.alcance', 'middleware');

    Livewire::component('componente-para-el-tope', ComponenteParaElTope::class);
    Livewire::addPersistentMiddleware([CaptarFriccion::class]);

    $dibujar = fn () => Blade::render('<livewire:componente-para-el-tope />');
    Route::middleware(['web'])->get('/prueba/publica', $dibujar);
    Route::middleware(['web', CaptarFriccion::class])->get('/prueba/panel', $dibujar);

    foreach (range(1, 5) as $intento) {
        enviarComponenteDelTopeDibujadoEn('/prueba/publica'); // tope anónimo: 3
    }

    enviarComponenteDelTopeDibujadoEn('/prueba/panel');

    expect(Senal::count())->toBe(1)
        ->and(filasDeTipo(TipoDeSenal::ValidacionFallida))->toBe(1)
        ->and(filasDeTipo(TipoDeSenal::TopeAlcanzado))->toBe(0);
});

it('dos sesiones anónimas no comparten cupo', function () {
    config()->set('centinela.tope_por_minuto', ['usuario' => 5, 'anonimo' => 2, 'anonimo_global' => 100]);
    $sesionA = fn (): bool => Centinela::hayCupo(TipoDeSenal::SesionVencida, null, 'sesion-a');

    expect([$sesionA(), $sesionA(), $sesionA()])->toBe([true, true, false])
        ->and(Centinela::hayCupo(TipoDeSenal::SesionVencida, null, 'sesion-b'))->toBeTrue();
});

it('sin sesión cae al cupo anónimo global', function () {
    config()->set('centinela.tope_por_minuto', ['usuario' => 5, 'anonimo' => 100, 'anonimo_global' => 2]);
    $sinSesion = fn (): bool => Centinela::hayCupo(TipoDeSenal::SesionVencida, null, null);

    expect([$sinSesion(), $sinSesion(), $sinSesion()])->toBe([true, true, false]);
});

it('rotar sesiones no renueva el techo común de los anónimos', function () {
    config()->set('centinela.tope_por_minuto', ['usuario' => 5, 'anonimo' => 2, 'anonimo_global' => 5]);

    $concedidos = collect(range(1, 10))
        ->filter(fn (int $i): bool => Centinela::hayCupo(TipoDeSenal::SesionVencida, null, 'sesion-nueva-'.$i))
        ->count();

    expect($concedidos)->toBe(5);
});

it('la clave del cupo lleva el hash del id de sesión, nunca el id en claro', function () {
    Centinela::hayCupo(TipoDeSenal::SesionVencida, null, 'id-de-sesion-en-claro');

    $hash = substr(hash('sha256', 'id-de-sesion-en-claro'), 0, 32);

    expect(RateLimiter::attempts('centinela:cupo:sesion-vencida:s:'.$hash))->toBe(1)
        ->and(RateLimiter::attempts('centinela:cupo:sesion-vencida:s:id-de-sesion-en-claro'))->toBe(0)
        ->and(RateLimiter::attempts('centinela:cupo:sesion-vencida:anonimo'))->toBe(1);
});

it('el usuario de la señal sale del guard autenticado, nunca de lo que manda el cliente', function () {
    $real = usuarioParaElTope('real@example.com');
    $suplantado = usuarioParaElTope('suplantado@example.com');
    $otroId = (string) $suplantado->getKey();

    $this->actingAs($real)
        ->withHeaders(['X-Usuario-Id' => $otroId, 'X-User-Id' => $otroId])
        ->withCookie('usuario_id', $otroId)
        ->get('/prueba/prohibido?usuario_id='.$otroId.'&user_id='.$otroId)
        ->assertForbidden();

    expect(Senal::sole()->usuario_id)->toEqual($real->getKey());
});

it('un anónimo que manda un id de usuario queda anónimo', function () {
    $suplantado = usuarioParaElTope('suplantado-anonimo@example.com');
    $otroId = (string) $suplantado->getKey();

    $this->withHeaders(['X-Usuario-Id' => $otroId])
        ->get('/prueba/prohibido?usuario_id='.$otroId)
        ->assertForbidden();

    expect(Senal::sole()->usuario_id)->toBeNull();
});

it('el CHANGELOG y el README declaran el tope y lo que deja de escribirse', function () {
    $plano = fn (string $archivo): string => (string) preg_replace(
        '/\s+/', ' ', (string) file_get_contents(__DIR__.'/../'.$archivo),
    );
    $sinPublicar = Str::between($plano('CHANGELOG.md'), '## [Sin publicar]', '## [0.1.0]');
    $incompatibles = Str::betweenFirst($sinPublicar, '### Cambios incompatibles', '### ');

    expect($incompatibles)->toContain("`'tope_por_minuto' => ['usuario' => 30, 'anonimo' => 30, 'anonimo_global' => 300]`")
        ->and($incompatibles)->toContain('por tipo de señal y por sujeto')
        ->and($incompatibles)->toContain('solo por un hash del id de sesión')
        ->and($incompatibles)->toContain('Ni IP ni identificadores en claro')
        ->and($incompatibles)->toContain('El tope es aproximado bajo concurrencia')
        ->and($incompatibles)->toContain('filas que antes existían ya no se escriben')
        ->and($incompatibles)->toContain('UNA señal `tope-alcanzado` por ventana')
        ->and($incompatibles)->toContain('Afecta a las reglas de escalamiento')
        ->and($incompatibles)->toContain('`permiso-denegado` no usa cupo, pero se deduplica')
        ->and($incompatibles)->toContain('Un barrido de 403 ya no escribe una fila por petición')
        ->and($incompatibles)->not->toContain('sin techo')
        ->and($incompatibles)->not->toContain('queda exento')
        ->and($plano('README.md'))->toContain('| `tope_por_minuto` |')
        ->and($plano('README.md'))->toContain('`permiso-denegado` no usa cupo');
});
```

Notas para el constructor: el 2.º, 8.º, 16.º y 17.º pasan hoy y son guardas (el 16.º y el 17.º fijan que la
identidad sale del guard). El 11.º sostiene el orden (c) antes de (d) de la Tarea 3 (con el cupo antes del alcance,
los 5 envíos públicos gastarían el cupo anónimo de 3, escribirían un `tope-alcanzado` y el envío del panel no se
anotaría); hoy cae en rojo solo porque `TipoDeSenal::TopeAlcanzado` no existe. Si `/prueba/formulario` no produce el
redirect con errores en sesión (ver `CaptarFriccionTest` para el patrón existente), se ajusta la ruta de prueba,
nunca el contrato. Si el 3.º o el 4.º dan otra cifra, NO se cambia la igualdad `anonimo` = `anonimo_global` del
`beforeEach` ni el contrato: `bloqueo.md` con la salida.

**Verificación** (el rojo se registra contra el commit padre de la tarea, según el procedimiento de la Preparación;
una línea por comando, copiada tal cual).

```bash
bash $S/verificar.sh calidad-centinela-r2 4 --rojo 'T="$HOME/ai-worktrees/.rojo-calidad-centinela-r2-4"; git worktree remove --force "$T" 2>/dev/null; git worktree prune; git -c core.hooksPath=/dev/null worktree add --detach "$T" 6c8c5e8 >/dev/null 2>&1 || exit 90; { git show HEAD:tests/TopeDeSenalesTest.php > "$T/tests/TopeDeSenalesTest.php" && git show HEAD:tests/TestCase.php > "$T/tests/TestCase.php" && cp -al vendor "$T/vendor"; } || { git worktree remove --force "$T"; exit 91; }; (cd "$T" && ./vendor/bin/pest tests/TopeDeSenalesTest.php); rc=$?; git worktree remove --force "$T"; exit $rc'
bash $S/verificar.sh calidad-centinela-r2 4 './vendor/bin/pest tests/TopeDeSenalesTest.php'
```

Salida esperada: rojo con salida ≠0 (1 o 2, como en T1; 90/91 no) y 14 fallos (todos menos el 2.º, 8.º, 16.º y 17.º; el 11.º cae solo porque
`TipoDeSenal::TopeAlcanzado` aún no existe, y del 12.º al 15.º porque `Centinela::hayCupo()` no existe), contra
`6c8c5e8` (estado tras T3), con `tests/TestCase.php` de HEAD (trae `cache.default` = `array`, archivo de test de
esta tarea). Verde con salida 0 y los 18 tests (14 que fallan en el rojo + los 4 que ya pasan; el «17» de la versión anterior del plan era un error de conteo). Suite completa y PHPStan: CI. `composer validate --strict` ya no se
corre localmente (ver «Fuera de alcance»).

**Criterios de aceptación.** Las claves del cupo son `centinela:cupo:<tipo>:u:<id>`, `centinela:cupo:<tipo>:s:<32 hex
de sha256>` y `centinela:cupo:<tipo>:anonimo`; ninguna lleva IP, cabeceras ni el id de sesión en claro, y ningún id
en claro se persiste en caché, fila ni log. El tope de cupo es aproximado (no se promete tope estricto bajo
concurrencia: las pruebas son secuenciales); lo exacto es la marca de `tope-alcanzado` y los huecos del 403, ambos con
`Cache::add`. `permiso-denegado` no consulta ni gasta cupo y deja a lo más `intentos_minimos` filas por sujeto, ruta y
ventana; tres 403 seguidos siguen disparando `PermisoQueFalta`. A lo más una fila `tope-alcanzado` por clave y ventana.
`usuario_id` sale solo de `$peticion->user()` (guard activo; en Filament, el del panel). En Livewire el cupo se
consulta después de `MARCA_ANOTADA` y del alcance (orden (a)–(e) de la Tarea 3); el tope se configura solo en el
servidor; `Centinela::registrar()` sigue sin tope ni deduplicación; CHANGELOG y README con el texto exacto de arriba.
Prohibido `CARGA_MAX*`, `nice` y cualquier comando pesado local (ver Preparación).

## Tarea 5 — C-5 (parte barata): la evaluación y la purga corren en un solo servidor

**Archivos:** `src/CentinelaServiceProvider.php`, `tests/AgendaEnUnSoloServidorTest.php` (nuevo), `README.md`, `CHANGELOG.md`.

**Contrato exacto.** En `CentinelaServiceProvider.php:63-69`, agregar `->onOneServer()` a los dos comandos agendados
(método en `vendor/laravel/framework/src/Illuminate/Console/Scheduling/ManagesAttributes.php:202`; propiedad pública
`$onOneServer` en `:79`). El README, junto a la agenda, agrega este texto tal cual:

```markdown
**Varios servidores.** `centinela:evaluar` y `centinela:purgar` se agendan con `onOneServer()`. La exclusión
solo es efectiva si todos los servidores usan el MISMO almacén de caché y ese almacén admite locks (`redis` o
`database`): con `array` o con `file` local cada servidor toma su propio lock y los dos corren. Ese mismo almacén
compartido es el que hace que el tope de señales por minuto sea común a todos los servidores.
```

**Test de aceptación (hoy falla).** `tests/AgendaEnUnSoloServidorTest.php`:

```php
<?php

use Illuminate\Console\Scheduling\Event;
use Illuminate\Console\Scheduling\Schedule;

it('agenda la evaluación y la purga en un solo servidor', function (string $comando) {
    $evento = collect(app(Schedule::class)->events())
        ->first(fn (Event $evento): bool => str_contains((string) $evento->command, $comando));

    expect($evento)->not->toBeNull()
        ->and($evento->onOneServer)->toBeTrue(); // hoy: false
})->with(['centinela:evaluar', 'centinela:purgar']);

it('el README exige un almacén de caché compartido con locks para onOneServer', function () {
    $readme = (string) preg_replace('/\s+/', ' ', (string) file_get_contents(__DIR__.'/../README.md'));

    expect($readme)->toContain('**Varios servidores.**')
        ->and($readme)->toContain('el MISMO almacén de caché y ese almacén admite locks (`redis` o `database`)')
        ->and($readme)->toContain('cada servidor toma su propio lock y los dos corren');
});
```

Este test fija la PROPIEDAD agendada y la documentación; no prueba la exclusión entre servidores (eso depende del
almacén del sistema que instala el paquete y queda fuera de la suite).

**Verificación** (el rojo se registra contra el commit padre de la tarea, según el procedimiento de la Preparación;
una línea por comando, copiada tal cual).

```bash
bash $S/verificar.sh calidad-centinela-r2 5 --rojo 'T="$HOME/ai-worktrees/.rojo-calidad-centinela-r2-5"; git worktree remove --force "$T" 2>/dev/null; git worktree prune; git -c core.hooksPath=/dev/null worktree add --detach "$T" f1e849a >/dev/null 2>&1 || exit 90; { git show HEAD:tests/AgendaEnUnSoloServidorTest.php > "$T/tests/AgendaEnUnSoloServidorTest.php" && cp -al vendor "$T/vendor"; } || { git worktree remove --force "$T"; exit 91; }; (cd "$T" && ./vendor/bin/pest tests/AgendaEnUnSoloServidorTest.php); rc=$?; git worktree remove --force "$T"; exit $rc'
bash $S/verificar.sh calidad-centinela-r2 5 './vendor/bin/pest tests/AgendaEnUnSoloServidorTest.php'
```

Salida esperada: rojo con salida 1 y 3 fallos (los dos casos del dataset y el del README), contra `f1e849a`
(estado tras T4); verde con salida 0 y 3 tests. Suite completa, PHPStan nivel 8 y Pint: «Verificación final remota».

**Criterios de aceptación.** Ambos eventos agendados tienen `onOneServer === true` (propiedad, no prueba de
exclusión); el README declara el requisito de almacén compartido con locks con el texto exacto de arriba.
`withoutOverlapping()` se conserva; no se cambia la frecuencia ni la zona horaria. El informe final lista las
versiones resueltas (laravel/framework, livewire/livewire, filament/filament, orchestra/testbench, pestphp/pest)
tomadas del log del paso «Instalar dependencias» del CI, no de un `composer show` local.
Prohibido `CARGA_MAX*`, `nice` y cualquier comando pesado local (ver Preparación).

## Verificación final

**Local (constructor), solo escáneres livianos**, cada uno por separado:

```bash
bash $S/verificar.sh calidad-centinela-r2 final 'red-team-fuzzer .'
bash $S/verificar.sh calidad-centinela-r2 final 'universal-pattern-detector --with-semgrep .'
```

Salida esperada: 0 en ambos. Salida 1 = hallazgo alto: se corrige con un commit acotado (`git commit --only -- <rutas>`)
y se vuelve a correr el test puntual de la tarea afectada. No prueban ausencia de vulnerabilidades.

**Remota (evidencia del CI de GitHub).** La registra el ARQUITECTO después de empujar la rama y abrir el PR `P`
contra `main`; el constructor NO hace push ni abre PR y no corre este comando. `P` se reemplaza por el número del PR:

```bash
bash $S/verificar.sh calidad-centinela-r2 final 'gh pr checks P -R buguenocesar92/hefesto-laravel-centinela --watch --interval 300 && test "$(gh pr view P -R buguenocesar92/hefesto-laravel-centinela --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks P -R buguenocesar92/hefesto-laravel-centinela --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"'
```

Qué valida ese CI (`.github/workflows/ci.yml`, job `pruebas`, matriz PHP 8.3 / 8.4 / 8.5, `ubuntu-latest`, en `pull_request`):
`composer install` (resuelve versiones sin lock), `./vendor/bin/pint --test`, `./vendor/bin/phpstan analyse
--memory-limit=1G --no-progress` (nivel 8 sobre `src`, sin baseline), `composer audit --format=plain` (bloquea) y
`./vendor/bin/pest` (suite completa). Cubre todo lo que el plan original verificaba localmente (suite, PHPStan, Pint),
salvo lo anotado en «Fuera de alcance». No hay build, e2e ni Lighthouse: es una librería sin frontend.

## Fuera de alcance

- C-3 (`usuario_id` en la huella y el título de los avisos, retención de `centinela_avisos`): es de otra sesión.
- C-4 (escritura diferida, lectura del rol sin consulta), el conteo de `veces` de C-5, C-6 (tope de correos) y C-7
  (purga por lotes; `src/Comandos/PurgarSenales.php` lo toca la rama ajena `plan/hefesto-laravel-centinela`).
- Subir versiones de Filament, Livewire, Laravel o de cualquier dependencia; `composer update`.
- Archivos `.env`, pantallas nuevas, recursos de Filament, migraciones de esquema.
- Tags y releases. Push y PR los hace el arquitecto, no el constructor.
- El paquete gemelo de otra entidad.
- Rehacer el código de la ronda 1: solo se corrige un commit si su test puntual falla en el worktree real.
- **Riesgo pendiente, no cubierto por el CI:** `composer validate --no-check-lock --strict` (lo pedía la Tarea 4 tras
  agregar `illuminate/cache` a `composer.json`). El CI solo corre `composer install`, que avisa pero no falla ante un
  `composer.json` no estricto. No se agrega ningún job.
- La suite completa, PHPStan y Pint NO se corren localmente (regla de César, 2-dic): su única evidencia es el CI remoto.

PLAN_LISTO
