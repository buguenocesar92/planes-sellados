# Plan: patrulla sugerida por ETA real (F1)

- Spec: `docs/superpowers/specs/2026-11-24-eta-patrulla-design.md` (léela primero: §1 dice qué YA existe y no se rehace).
- Rama `feature/claude-eta-patrulla-20261124`, base `origin/develop` `ef1f1e7f`. Todos los archivo:línea, a ese commit.
- Worktree: `/tmp/ai-worktrees/seguridad-eta-patrulla`. Todos los comandos se corren desde su raíz.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
- Pest: SIEMPRE `~/.local/share/seg-mfa/seg-test.sh "$PWD" <archivo>`, un archivo por vez, sin `--parallel`, nunca la suite
  completa. Vitest: `npx vitest run <archivo>`. OSRM siempre con `Http::fake`, nunca la red.
- Base de test propia de este worktree: ya la da `seg-test.sh`. Calcula el sufijo
  `sha256(ruta del worktree)[0:6]` y levanta `seg-mfa-db-<sufijo>`, un MariaDB en `tmpfs` con su base `sistema_test`,
  más `seg-mfa-redis-<sufijo>`. Ningún otro worktree comparte esos contenedores, así que no hace falta
  `DB_DATABASE` propio ni `.env.testing`: no crear ninguno. Al cerrar, en la Tarea final, se borran con el comando de
  limpieza indicado allí.
- Commits: uno por tarea, `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA.
- NO editar `CHANGELOG.md`. NO tocar `app/Services/Despacho/Despachador.php` ni `Vehiculo::registrarRastro()`.

## Diagnóstico

Ya existe (no rehacer):

- `app/Services/Despacho/OsrmProximidad.php:79-86`: una sola llamada `GET {osrm_url}/table/v1/car/{coords}` con
  `Http::timeout(config('despacho.osrm_timeout_s'))->retry(0)`, ordena por duración (`:108`). URL de
  `config/despacho.php:36` (`OSRM_URL`, por defecto `http://osrm:5000`, servicio `osrm` del `docker-compose.yml:251`).
- `app/Services/Despacho/ProximidadResiliente.php:29-39`: cae a `HaversineProximidad` ante `Throwable`, log con
  `MotivoDeFallo::contexto($fallo)` (sin mensaje crudo).
- `app/Providers/AppServiceProvider.php:262-265`: `bind(CalculadorProximidad::class, fn () => new
  ProximidadResiliente(new OsrmProximidad, new HaversineProximidad))`.
- `app/Support/Despacho/OpcionesDeDespacho.php:36-100` (`paraElSelector`, ETA «N min», «(aprox.)») y `:106-144`
  (`leyenda`, «Ruteo no disponible…» en texto). Consumidores: `IncidentesTable.php:1007,1013,1056,1062`,
  `MapaOperativo.php:259,268`, `AccionesDeSalaController.php:99-126` (modal de la sala).

Falta:

1. **Sin caché.** `paraElSelector()` (`OpcionesDeDespacho.php:60`) y `leyenda()` (`:135`) llaman cada una a
   `masCercanas()`: dos `table` por render; Filament repinta `options` + `helperText` en cada petición Livewire. Con
   OSRM caído son 2 × 2 s de timeout por apertura. El único precedente de caché es `EstimadorDeLlegada.php:23,63-81`
   (30 s, por ids).
2. **`DEMO-CARGA-*` se sugiere.** `OpcionesDeDespacho::turnosDisponibles()` (`:168-185`) no excluye simulación. La
   marca vive solo en el PR #305 (`origin/feature/claude-carga-tiempo-real-20261123`, abierto). Para
   `app/Models/Turno.php`, `app/Models/Vehiculo.php` y `app/Support/Despacho/OpcionesDeDespacho.php`,
   `git diff origin/develop origin/feature/claude-carga-tiempo-real-20261123` es exactamente la marca (44 líneas:
   `Vehiculo::PREFIJO_DE_SIMULACION`, `Vehiculo::esDeSimulacion()`, `Turno::esDeSimulacion()`,
   `Turno::scopeDespachables()`, el ajuste de `Turno::estadoDespachoParaMostrar()` y `->despachables()` en `:171`).
3. **La sala mide en línea recta en el navegador.** «Cercanas» de `resources/js/consola/components/sala/TarjetaDeIncidente.tsx:128-143,346-385`
   usa `patrullasCercanas()` de `resources/js/consola/sala/filtros.ts:158-169`: sin OSRM, sin ETA, sin excluir
   simulación. `Tablero.tsx:41,56,151-152` renderiza las tarjetas; `ColaDeAvisos.tsx:94` también (sin confirmar).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **Sí**: **Decorator**, extendiendo el que ya existe. Alrededor de
  `OsrmProximidad` hay más de una preocupación transversal probada en el diagnóstico: resiliencia con log
  (`ProximidadResiliente`, ya decorador del contrato `CalculadorProximidad`), caché (punto 1) y pausa tras fallo
  (punto 1, timeouts encadenados). Meterlas en `OsrmProximidad` mezclaría tres preocupaciones con el armado de la
  llamada. `ProximidadEnCache` es un decorador nuevo del mismo contrato; la pausa va en el decorador resiliente, que ya
  es el dueño de «qué hacer cuando OSRM falla».
- Regla de conveniencia (`claude-arquitecto.sh patron decorator`): «Conveniente cuando logging, métricas o transacciones
  aparecen dispersos dentro de la lógica de negocio (más de 1 tipo de preocupación transversal en el mismo archivo o
  método). Con una sola, no conviene.» Aquí son dos o más (caché y resiliencia/log).
- Enlace oficial: https://refactoring.guru/es/design-patterns/decorator
- Nada más: ni Strategy nueva (ya existe el contrato) ni Proxy aparte.

## Tarea 1: excluir los móviles `DEMO-CARGA-*` (traer la marca exacta de #305)

Archivos: `tests/Feature/Despacho/EtaSinMovilesDeSimulacionTest.php` (nuevo); `app/Models/Turno.php`,
`app/Models/Vehiculo.php`, `app/Support/Despacho/OpcionesDeDespacho.php` (traídos de #305, sin editar a mano).

Paso 1, test (escribirlo tal cual):

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Enums\RolOcupante;
use App\Models\Incidente;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Despacho\OpcionesDeDespacho;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;

uses(RefreshDatabase::class);

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);
});

function turnoEtaSimulacion(User $operador, string $codigo, float $lat, float $lng): Turno
{
    $patrullero = User::factory()->create();
    $patrullero->assignRole(Roles::PATRULLERO);
    $vehiculo = Vehiculo::factory()->create(['codigo' => $codigo]);
    $turno = Turno::abrir([[$patrullero, RolOcupante::Conductor]], $vehiculo, $operador);
    $vehiculo->registrarPosicion($lat, $lng, $turno, now());

    return $turno->fresh();
}

it('un móvil DEMO-CARGA-* no está entre los disponibles; la demo guiada DEMO-N sí', function () {
    $carga = turnoEtaSimulacion($this->operador, 'DEMO-CARGA-001', -34.0640, -70.7300);
    $demo = turnoEtaSimulacion($this->operador, 'DEMO-1', -34.0700, -70.7400);

    $ids = OpcionesDeDespacho::turnosDisponibles()->pluck('id')->all();

    expect($ids)->not->toContain($carga->id)->and($ids)->toContain($demo->id);
});

it('un móvil DEMO-CARGA-* no se sugiere ni entra a la consulta de OSRM', function () {
    Http::fake(['*' => Http::response(['code' => 'Ok', 'durations' => [[0.0, 240.0]], 'distances' => [[0.0, 1200.0]]])]);
    $carga = turnoEtaSimulacion($this->operador, 'DEMO-CARGA-002', -34.0651, -70.7311);
    $demo = turnoEtaSimulacion($this->operador, 'DEMO-2', -34.0700, -70.7400);
    $incidente = Incidente::factory()->create(['estado' => EstadoIncidente::Pendiente, 'latitud' => -34.0650, 'longitud' => -70.7310]);

    $opciones = OpcionesDeDespacho::paraElSelector($incidente);

    expect($opciones)->not->toHaveKey($carga->id)
        ->and($opciones)->toHaveKey($demo->id)
        ->and($opciones[$demo->id])->toContain('4 min');

    // Una sola patrulla en la tabla: el incidente y DEMO-2 (un «;»).
    Http::assertSent(fn (Request $peticion): bool => substr_count(urldecode((string) parse_url($peticion->url(), PHP_URL_PATH)), ';') === 1);
});
```

Rojo: `bash $S/verificar.sh eta-patrulla 1 --rojo '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Despacho/EtaSinMovilesDeSimulacionTest.php'`
(falla: el `DEMO-CARGA-*` aparece).

Paso 2, código, SOLO esto:

```bash
git checkout origin/feature/claude-carga-tiempo-real-20261123 -- app/Models/Turno.php app/Models/Vehiculo.php app/Support/Despacho/OpcionesDeDespacho.php
```

Antes, comprobar que el diff de esos tres archivos sigue siendo solo la marca:
`git diff --stat origin/develop origin/feature/claude-carga-tiempo-real-20261123 -- app/Models/Turno.php app/Models/Vehiculo.php app/Support/Despacho/OpcionesDeDespacho.php`
debe dar `29 + 14 + 1` inserciones y 0 borrados. Si dio otra cosa (#305 cambió o ya entró a develop), NO improvisar:
si `develop` ya trae `scopeDespachables`, hacer `git merge origin/develop` en vez del checkout; en cualquier otro caso,
parar y reportar.

Verde: `bash $S/verificar.sh eta-patrulla 1 '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Despacho/EtaSinMovilesDeSimulacionTest.php'`
y además `bash $S/verificar.sh eta-patrulla 1 '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/AccionesDeSalaTest.php'`.

Aceptación: los dos tests en verde; los tres archivos idénticos byte a byte al de #305
(`git diff origin/feature/claude-carga-tiempo-real-20261123 -- <los tres>` vacío).

## Tarea 2: decorador `ProximidadEnCache` (30 s por par patrulla→incidente)

Archivos: `app/Services/Despacho/ProximidadEnCache.php` (nuevo); `config/despacho.php` (clave nueva justo después de
`osrm_presupuesto_s`, `:68`); `.env.example` (después de `OSRM_PRESUPUESTO_S=1.5`, `:256`);
`app/Providers/AppServiceProvider.php:262-265`; tests `tests/Unit/ProximidadEnCacheTest.php` y
`tests/Feature/Despacho/EtaConCacheEnElDespachoTest.php` (nuevos).

Contrato exacto:

```php
final readonly class ProximidadEnCache implements CalculadorProximidad
{
    public function __construct(
        private CalculadorProximidad $interno,
        private \Illuminate\Contracts\Cache\Repository $cache,
        private int $segundos,
    ) {}

    /** @param Collection<int, Turno> $turnos  @return Collection<int, TurnoCercano> ordenada por duracionS ascendente */
    public function masCercanas(float $lat, float $lng, Collection $turnos): Collection;

    /** 'despacho:eta:' . hash_hmac('sha256', "{$turnoId}|{lat4}|{lng4}|{latIncidente4}|{lngIncidente4}", (string) config('app.key')) */
    public static function clave(int $turnoId, float $latTurno, float $lngTurno, float $lat, float $lng): string;
}
```

Reglas:

- Redondeo a 4 decimales con `number_format($x, 4, '.', '')` para las cuatro coordenadas de la clave.
- Si `$segundos <= 0`: delega directo a `$interno`, sin leer ni escribir caché.
- Turno sin `id`, sin `vehiculoActual()` o sin `tienePosicion()`: no tiene clave; va al `$interno` en el grupo de los
  que faltan y su resultado no se guarda.
- Lectura con UNA llamada `$this->cache->many($claves)`; escritura con UNA `$this->cache->putMany($valores, $segundos)`.
  Valor: `['d' => float distanciaM, 's' => float duracionS, 'e' => bool estimada]`. Nunca el `TurnoCercano` (lleva un
  modelo; mismo criterio que `EstimadorDeLlegada.php:58-62`).
- Los aciertos se reconstruyen con el objeto `Turno` de ESTA llamada. Los que faltan van al `$interno` en UNA sola
  llamada (nunca una por turno); si no falta ninguno, no se llama al `$interno`.
- Si `$interno` lanza, se propaga (lo contiene `ProximidadResiliente`) y no se guarda nada.
- `many`/`putMany` envueltos en `try/catch (Throwable)`: Redis caído = caché vacía, `Log::warning('Caché de ETA no
  disponible; se consulta OSRM directo.', MotivoDeFallo::contexto($e))`, nunca excepción.
- Resultado: aciertos + nuevos, `sortBy(duracionS)->values()`.

Config (`config/despacho.php`, tras `osrm_presupuesto_s`):

```php
    /*
    | Segundos que se guarda un ETA por par (patrulla en su posición, incidente).
    | El grafo de OSRM es estático: el TTL solo acota memoria. 0 la apaga.
    */
    'osrm_cache_s' => VariableDeEntorno::entero(env('OSRM_CACHE_S'), 30),
```

`.env.example`: `# Segundos que se guarda un ETA de patrulla→incidente (0 = sin caché)` y `OSRM_CACHE_S=30`.

Binding (`AppServiceProvider.php:262`):

```php
$this->app->bind(CalculadorProximidad::class, fn (): CalculadorProximidad => new ProximidadResiliente(
    new ProximidadEnCache(new OsrmProximidad, Cache::store(), (int) config('despacho.osrm_cache_s')),
    new HaversineProximidad,
));
```

Test unitario `tests/Unit/ProximidadEnCacheTest.php` (tal cual):

```php
<?php

declare(strict_types=1);

use App\Models\Turno;
use App\Services\Despacho\OsrmProximidad;
use App\Services\Despacho\ProximidadEnCache;
use App\Services\Despacho\TurnoCercano;
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;
use Tests\TestCase;

uses(TestCase::class);

function turnoEtaEnCache(int $id, float $lat, float $lng): Turno
{
    $turno = turnoEnPosicion($lat, $lng, "M-{$id}");
    $turno->id = $id;

    return $turno;
}

/** @return list<string> las coordenadas «lng,lat» de la petición `table`, la primera es el incidente */
function coordenadasEtaEnCache(Request $peticion): array
{
    $ruta = urldecode((string) parse_url($peticion->url(), PHP_URL_PATH));

    return explode(';', substr($ruta, strrpos($ruta, '/') + 1));
}

/** OSRM falso: la duración sale de la longitud del móvil (‑70.71 → 100 s, ‑70.72 → 200 s…), la distancia es 8×. */
function osrmFalsoEtaEnCache(int &$llamadas): void
{
    Http::fake(function (Request $peticion) use (&$llamadas) {
        $llamadas++;
        $duraciones = array_map(
            fn (string $c): float => round((abs((float) explode(',', $c)[0]) - 70.70) * 10000),
            coordenadasEtaEnCache($peticion),
        );
        $duraciones[0] = 0.0;

        return Http::response(['code' => 'Ok', 'durations' => [$duraciones], 'distances' => [array_map(fn (float $d): float => $d * 8, $duraciones)]]);
    });
}

function decoradorEtaEnCache(int $segundos = 30): ProximidadEnCache
{
    return new ProximidadEnCache(new OsrmProximidad, Cache::store(), $segundos);
}

beforeEach(fn () => Cache::flush());

it('la misma consulta dentro de 30 s no vuelve a OSRM', function () {
    $llamadas = 0;
    osrmFalsoEtaEnCache($llamadas);
    $turnos = new Collection([turnoEtaEnCache(1, -34.06, -70.72), turnoEtaEnCache(2, -34.06, -70.71)]);

    decoradorEtaEnCache()->masCercanas(-34.06, -70.70, $turnos);
    $segunda = decoradorEtaEnCache()->masCercanas(-34.06, -70.70, $turnos);

    expect($llamadas)->toBe(1)
        ->and($segunda->map(fn (TurnoCercano $c): ?int => $c->turno->id)->all())->toBe([2, 1])
        ->and($segunda->first()->duracionS)->toBe(100.0)
        ->and($segunda->first()->distanciaM)->toBe(800.0)
        ->and($segunda->first()->estimada)->toBeFalse();
});

it('pide solo los pares que faltan, en una sola llamada, y devuelve los turnos de esta consulta', function () {
    $llamadas = 0;
    osrmFalsoEtaEnCache($llamadas);
    decoradorEtaEnCache()->masCercanas(-34.06, -70.70, new Collection([turnoEtaEnCache(1, -34.06, -70.72), turnoEtaEnCache(2, -34.06, -70.71)]));

    $nuevos = [turnoEtaEnCache(1, -34.06, -70.72), turnoEtaEnCache(2, -34.06, -70.71), turnoEtaEnCache(3, -34.06, -70.73)];
    $resultado = decoradorEtaEnCache()->masCercanas(-34.06, -70.70, new Collection($nuevos));

    expect($llamadas)->toBe(2)
        ->and(coordenadasEtaEnCache(Http::recorded()[1][0]))->toHaveCount(2)
        ->and($resultado->map(fn (TurnoCercano $c): ?int => $c->turno->id)->all())->toBe([2, 1, 3])
        ->and($resultado->first()->turno)->toBe($nuevos[1]);
});

it('un móvil que se movió se recalcula solo él', function () {
    $llamadas = 0;
    osrmFalsoEtaEnCache($llamadas);
    decoradorEtaEnCache()->masCercanas(-34.06, -70.70, new Collection([turnoEtaEnCache(1, -34.06, -70.72), turnoEtaEnCache(2, -34.06, -70.71)]));

    decoradorEtaEnCache()->masCercanas(-34.06, -70.70, new Collection([turnoEtaEnCache(1, -34.0610, -70.72), turnoEtaEnCache(2, -34.06, -70.71)]));

    expect($llamadas)->toBe(2)
        ->and(coordenadasEtaEnCache(Http::recorded()[1][0]))->toHaveCount(2);
});

it('pasados los 30 s vuelve a preguntar', function () {
    $llamadas = 0;
    osrmFalsoEtaEnCache($llamadas);
    $turnos = new Collection([turnoEtaEnCache(1, -34.06, -70.72)]);

    decoradorEtaEnCache()->masCercanas(-34.06, -70.70, $turnos);
    $this->travel(31)->seconds();
    decoradorEtaEnCache()->masCercanas(-34.06, -70.70, $turnos);

    expect($llamadas)->toBe(2);
});

it('con 0 segundos no guarda nada', function () {
    $llamadas = 0;
    osrmFalsoEtaEnCache($llamadas);
    $turnos = new Collection([turnoEtaEnCache(1, -34.06, -70.72)]);

    decoradorEtaEnCache(0)->masCercanas(-34.06, -70.70, $turnos);
    decoradorEtaEnCache(0)->masCercanas(-34.06, -70.70, $turnos);

    expect($llamadas)->toBe(2);
});

it('si OSRM falla, propaga el fallo y no deja nada guardado', function () {
    $fallar = true;
    $llamadas = 0;
    Http::fake(function (Request $peticion) use (&$fallar, &$llamadas) {
        $llamadas++;
        if ($fallar) {
            throw new ConnectionException('osrm caído');
        }

        return Http::response(['code' => 'Ok', 'durations' => [[0.0, 200.0]], 'distances' => [[0.0, 1600.0]]]);
    });
    $turnos = new Collection([turnoEtaEnCache(1, -34.06, -70.72)]);

    expect(fn () => decoradorEtaEnCache()->masCercanas(-34.06, -70.70, $turnos))->toThrow(ConnectionException::class);

    $fallar = false;
    $resultado = decoradorEtaEnCache()->masCercanas(-34.06, -70.70, $turnos);

    expect($llamadas)->toBe(2)->and($resultado->first()->duracionS)->toBe(200.0);
});

it('con la caché caída calcula igual, sin excepción', function () {
    $llamadas = 0;
    osrmFalsoEtaEnCache($llamadas);
    $caida = Mockery::mock(Repository::class);
    $caida->shouldReceive('many')->andThrow(new RuntimeException('redis caído'));
    $caida->shouldReceive('putMany')->andThrow(new RuntimeException('redis caído'));

    $resultado = (new ProximidadEnCache(new OsrmProximidad, $caida, 30))
        ->masCercanas(-34.06, -70.70, new Collection([turnoEtaEnCache(1, -34.06, -70.72), turnoEtaEnCache(2, -34.06, -70.71)]));

    expect($resultado)->toHaveCount(2)->and($llamadas)->toBe(1);
});

it('un turno sin id se calcula pero no se guarda', function () {
    $llamadas = 0;
    osrmFalsoEtaEnCache($llamadas);
    $turnos = new Collection([turnoEnPosicion(-34.06, -70.72, 'SIN-ID')]);

    decoradorEtaEnCache()->masCercanas(-34.06, -70.70, $turnos);
    $segunda = decoradorEtaEnCache()->masCercanas(-34.06, -70.70, $turnos);

    expect($llamadas)->toBe(2)->and($segunda)->toHaveCount(1);
});

it('la clave no lleva coordenadas en claro y redondea a ~11 m', function () {
    $clave = ProximidadEnCache::clave(7, -34.0612345, -70.7212345, -34.0650, -70.7310);

    expect($clave)->toStartWith('despacho:eta:')
        ->and($clave)->not->toContain('34.06')
        ->and($clave)->not->toContain('70.7')
        ->and(ProximidadEnCache::clave(7, -34.06124, -70.72121, -34.0650, -70.7310))->toBe($clave)
        ->and(ProximidadEnCache::clave(8, -34.0612345, -70.7212345, -34.0650, -70.7310))->not->toBe($clave);
});
```

Test de cableado `tests/Feature/Despacho/EtaConCacheEnElDespachoTest.php` (tal cual; la Tarea 3 le agrega un `it`):

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Enums\RolOcupante;
use App\Models\Incidente;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Despacho\OpcionesDeDespacho;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;

uses(RefreshDatabase::class);

beforeEach(function () {
    Cache::flush();
    $this->seed(RolesSeeder::class);
    $operador = User::factory()->create();
    $operador->assignRole(Roles::OPERADOR);
    $patrullero = User::factory()->create();
    $patrullero->assignRole(Roles::PATRULLERO);
    $vehiculo = Vehiculo::factory()->create(['codigo' => 'M-11']);
    $turno = Turno::abrir([[$patrullero, RolOcupante::Conductor]], $vehiculo, $operador);
    $vehiculo->registrarPosicion(-34.0700, -70.7400, $turno, now());
    $this->incidente = Incidente::factory()->create(['estado' => EstadoIncidente::Pendiente, 'latitud' => -34.0650, 'longitud' => -70.7310]);
});

it('el selector y la leyenda comparten una sola llamada a OSRM', function () {
    Http::fake(['*' => Http::response(['code' => 'Ok', 'durations' => [[0.0, 300.0]], 'distances' => [[0.0, 2100.0]]])]);

    $opciones = OpcionesDeDespacho::paraElSelector($this->incidente);
    $leyenda = OpcionesDeDespacho::leyenda($this->incidente);
    OpcionesDeDespacho::paraElSelector($this->incidente);

    Http::assertSentCount(1);
    expect(array_values($opciones)[0])->toContain('5 min')->and($leyenda)->toContain('ruta real');
});
```

Rojo: `bash $S/verificar.sh eta-patrulla 2 --rojo '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ProximidadEnCacheTest.php'`
Verde (los tres, uno por uno):
`bash $S/verificar.sh eta-patrulla 2 '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ProximidadEnCacheTest.php'`,
`bash $S/verificar.sh eta-patrulla 2 '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Despacho/EtaConCacheEnElDespachoTest.php'`,
`bash $S/verificar.sh eta-patrulla 2 '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EstimadorDeLlegadaTest.php'`.

Aceptación: todos verdes; `OsrmProximidad.php`, `HaversineProximidad.php` y `OsrmProximidadTest.php` sin cambios.

## Tarea 3: pausa tras fallo de OSRM (sin encadenar timeouts)

Archivos: `app/Services/Despacho/ProximidadResiliente.php`; `config/despacho.php` (tras `osrm_cache_s`); `.env.example`
(tras `OSRM_CACHE_S`); `app/Providers/AppServiceProvider.php` (el bind de la Tarea 2); tests
`tests/Unit/ProximidadResilientePausaTest.php` (nuevo) y un `it` nuevo al final de
`tests/Feature/Despacho/EtaConCacheEnElDespachoTest.php`.

Contrato:

```php
final readonly class ProximidadResiliente implements CalculadorProximidad
{
    public const string CLAVE_PAUSA = 'despacho:osrm:pausa';

    public function __construct(
        private CalculadorProximidad $rutaReal,
        private CalculadorProximidad $lineaRecta,
        private ?\Illuminate\Contracts\Cache\Repository $cache = null,
        private int $pausaS = 0,
    ) {}
}
```

- Con `$cache !== null && $pausaS > 0` y `$cache->get(self::CLAVE_PAUSA) === true`: devuelve `lineaRecta` sin llamar a
  `rutaReal` y SIN log.
- Al capturar el fallo: el `Log::warning` actual tal cual (mismo texto, `MotivoDeFallo::contexto`), y luego
  `$cache->put(self::CLAVE_PAUSA, true, $pausaS)` si hay caché y pausa.
- `get`/`put` en `try/catch (Throwable)`: una caché caída equivale a «sin pausa», nunca excepción.
- Los dos parámetros nuevos son opcionales: `tests/Unit/ProximidadResilienteTest.php` queda intacto y en verde.
- Config: `'osrm_pausa_tras_fallo_s' => VariableDeEntorno::entero(env('OSRM_PAUSA_TRAS_FALLO_S'), 15),` con comentario
  «Tras una caída de OSRM, segundos en que se va directo a línea recta sin esperar el timeout. 0 la apaga.».
  `.env.example`: comentario equivalente y `OSRM_PAUSA_TRAS_FALLO_S=15`.
- Bind: `new ProximidadResiliente(new ProximidadEnCache(...), new HaversineProximidad, Cache::store(), (int) config('despacho.osrm_pausa_tras_fallo_s'))`.

Test unitario `tests/Unit/ProximidadResilientePausaTest.php` (tal cual):

```php
<?php

declare(strict_types=1);

use App\Services\Despacho\Contracts\CalculadorProximidad;
use App\Services\Despacho\HaversineProximidad;
use App\Services\Despacho\ProximidadResiliente;
use App\Services\Despacho\TurnoCercano;
use Illuminate\Contracts\Cache\Repository;
use Illuminate\Database\Eloquent\Collection;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Log;
use Tests\TestCase;

uses(TestCase::class);

beforeEach(function () {
    Cache::flush();
    $this->patrullas = new Collection([turnoEnPosicion(-34.0672, -70.7271, 'M-01')]);
});

it('tras un fallo, durante la pausa va directo a línea recta sin volver a OSRM', function () {
    $osrm = Mockery::mock(CalculadorProximidad::class);
    $osrm->shouldReceive('masCercanas')->once()->andThrow(new ConnectionException('timeout'));
    $resiliente = new ProximidadResiliente($osrm, new HaversineProximidad, Cache::store(), 15);

    $primera = $resiliente->masCercanas(-34.06, -70.73, $this->patrullas);
    $segunda = $resiliente->masCercanas(-34.06, -70.73, $this->patrullas);

    expect($primera->first()->estimada)->toBeTrue()->and($segunda->first()->estimada)->toBeTrue();
});

it('pasada la pausa vuelve a intentar con OSRM', function () {
    $intentos = 0;
    $real = new Collection([new TurnoCercano($this->patrullas->first(), 900.0, 120.0, false)]);
    $osrm = Mockery::mock(CalculadorProximidad::class);
    $osrm->shouldReceive('masCercanas')->twice()->andReturnUsing(function () use (&$intentos, $real) {
        $intentos++;
        if ($intentos === 1) {
            throw new ConnectionException('timeout');
        }

        return $real;
    });
    $resiliente = new ProximidadResiliente($osrm, new HaversineProximidad, Cache::store(), 15);

    $resiliente->masCercanas(-34.06, -70.73, $this->patrullas);
    $this->travel(16)->seconds();

    expect($resiliente->masCercanas(-34.06, -70.73, $this->patrullas)->first()->estimada)->toBeFalse();
});

it('registra el warning una vez por caída, no en cada consulta en pausa', function () {
    Log::shouldReceive('warning')->once();
    $osrm = Mockery::mock(CalculadorProximidad::class);
    $osrm->shouldReceive('masCercanas')->andThrow(new ConnectionException('timeout'));
    $resiliente = new ProximidadResiliente($osrm, new HaversineProximidad, Cache::store(), 15);

    $resiliente->masCercanas(-34.06, -70.73, $this->patrullas);
    $resiliente->masCercanas(-34.06, -70.73, $this->patrullas);
    $resiliente->masCercanas(-34.06, -70.73, $this->patrullas);
});

it('sin pausa configurada se comporta como antes: intenta OSRM cada vez', function () {
    $osrm = Mockery::mock(CalculadorProximidad::class);
    $osrm->shouldReceive('masCercanas')->twice()->andThrow(new ConnectionException('timeout'));
    $resiliente = new ProximidadResiliente($osrm, new HaversineProximidad, Cache::store(), 0);

    $resiliente->masCercanas(-34.06, -70.73, $this->patrullas);
    $resiliente->masCercanas(-34.06, -70.73, $this->patrullas);
});

it('con la caché caída degrada igual, sin excepción', function () {
    $caida = Mockery::mock(Repository::class);
    $caida->shouldReceive('get')->andThrow(new RuntimeException('redis caído'));
    $caida->shouldReceive('put')->andThrow(new RuntimeException('redis caído'));
    $osrm = Mockery::mock(CalculadorProximidad::class);
    $osrm->shouldReceive('masCercanas')->andThrow(new ConnectionException('timeout'));

    $resultado = (new ProximidadResiliente($osrm, new HaversineProximidad, $caida, 15))
        ->masCercanas(-34.06, -70.73, $this->patrullas);

    expect($resultado)->toHaveCount(1)->and($resultado->first()->estimada)->toBeTrue();
});
```

`it` nuevo al final de `tests/Feature/Despacho/EtaConCacheEnElDespachoTest.php` (agregar `use Illuminate\Http\Client\ConnectionException;`):

```php
it('con OSRM caído, el selector, la leyenda y una reapertura esperan a OSRM una sola vez', function () {
    $intentos = 0;
    Http::fake(function () use (&$intentos) {
        $intentos++;
        throw new ConnectionException('osrm caído');
    });

    $opciones = OpcionesDeDespacho::paraElSelector($this->incidente);
    $leyenda = OpcionesDeDespacho::leyenda($this->incidente);
    OpcionesDeDespacho::paraElSelector($this->incidente);

    expect($intentos)->toBe(1)
        ->and(array_values($opciones)[0])->toContain('(aprox.)')
        ->and($leyenda)->toStartWith('Ruteo no disponible');
});
```

Rojo: `bash $S/verificar.sh eta-patrulla 3 --rojo '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ProximidadResilientePausaTest.php'`
Verde (uno por uno):
`bash $S/verificar.sh eta-patrulla 3 '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ProximidadResilientePausaTest.php'`,
`bash $S/verificar.sh eta-patrulla 3 '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ProximidadResilienteTest.php'`,
`bash $S/verificar.sh eta-patrulla 3 '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Despacho/EtaConCacheEnElDespachoTest.php'`.

## Tarea 4: endpoint de la sala `GET /consola/sala/incidentes/{incidente}/cercanas`

Archivos: `app/Data/Consola/Sala/PatrullaCercanaData.php` y `CercanasDelIncidenteData.php` (nuevos);
`app/Support/Despacho/OpcionesDeDespacho.php` (método nuevo y `paraElSelector` lo usa);
`app/Http/Controllers/Consola/AccionesDeSalaController.php` (método nuevo tras `patrullas()`, `:126`);
`routes/consola.php` (línea nueva justo después de `:100`); `config/ziggy.php` (`'consola.sala.cercanas',` justo después de
`:102`); `resources/js/consola/types/generated.d.ts` (regenerado, nunca a mano); test
`tests/Feature/Consola/CercanasDeLaSalaTest.php` (nuevo).

Contratos:

```php
final class PatrullaCercanaData extends Data
{
    public function __construct(
        public int $turno_id,
        public string $codigo,      // vehiculoActual()?->codigo ?? "Turno #{id}"
        public int $eta_min,        // (int) ceil(duracionS / 60)
        public int $distancia_m,    // (int) round(distanciaM)
        public bool $estimada,
    ) {}
}

final class CercanasDelIncidenteData extends Data
{
    /** @param list<PatrullaCercanaData> $patrullas */
    public function __construct(public array $patrullas, public string $leyenda) {}
}
```

`OpcionesDeDespacho`:

```php
/**
 * Las sugeridas por cercanía (ETA real o, si OSRM falla, línea recta), ya recortadas a `despacho.sugerencias`.
 * Vacía sin ubicación del incidente o sin nadie con señal. Fuente única de paraElSelector() y de la sala.
 *
 * @param  ColeccionEloquent<int, Turno>|null  $disponibles  para no repetir la consulta si quien llama ya la hizo
 * @return Collection<int, TurnoCercano>
 */
public static function cercanas(Incidente $incidente, ?ColeccionEloquent $disponibles = null): Collection
```

`paraElSelector()` reemplaza su bloque `:59-73` por un `foreach (self::cercanas($incidente, $disponibles) as $cercano)`
con el mismo `sprintf`. Su salida no cambia (los tests existentes lo cobran).

Controlador:

```php
public function cercanas(Incidente $incidente): JsonResponse
{
    Gate::authorize(Permisos::DESPACHAR_INCIDENTE);
    // turnosDisponibles() una vez; cercanas() la reutiliza; leyenda() se llama tal cual.
    return response()->json((new CercanasDelIncidenteData(patrullas: [...], leyenda: OpcionesDeDespacho::leyenda($incidente)))->toArray());
}
```

Ruta: `Route::get('/sala/incidentes/{incidente}/cercanas', [AccionesDeSalaController::class, 'cercanas'])->name('sala.cercanas');`

Tipos: `docker run --rm -u 1000:1000 -e HOME=/tmp -v "$PWD":/app -w /app --entrypoint php seguridad-graneros-app:latest artisan typescript:transform`
y commitear `generated.d.ts`.

Test `tests/Feature/Consola/CercanasDeLaSalaTest.php` (tal cual):

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Enums\RolOcupante;
use App\Models\Incidente;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;

uses(RefreshDatabase::class);

beforeEach(function () {
    Cache::flush();
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);
    $this->incidente = Incidente::factory()->create(['estado' => EstadoIncidente::Pendiente, 'latitud' => -34.06, 'longitud' => -70.70]);
});

function turnoCercanoEnSala(User $operador, string $codigo, float $lat, float $lng): Turno
{
    $patrullero = User::factory()->create();
    $patrullero->assignRole(Roles::PATRULLERO);
    $vehiculo = Vehiculo::factory()->create(['codigo' => $codigo]);
    $turno = Turno::abrir([[$patrullero, RolOcupante::Conductor]], $vehiculo, $operador);
    $vehiculo->registrarPosicion($lat, $lng, $turno, now());

    return $turno->fresh();
}

/** OSRM falso: duración por la longitud del móvil (‑70.71 → 100 s, ‑70.73 → 300 s), distancia 8×. */
function osrmFalsoEnSala(): void
{
    Http::fake(function (Request $peticion) {
        $ruta = urldecode((string) parse_url($peticion->url(), PHP_URL_PATH));
        $duraciones = array_map(
            fn (string $c): float => round((abs((float) explode(',', $c)[0]) - 70.70) * 10000),
            explode(';', substr($ruta, strrpos($ruta, '/') + 1)),
        );
        $duraciones[0] = 0.0;

        return Http::response(['code' => 'Ok', 'durations' => [$duraciones], 'distances' => [array_map(fn (float $d): float => $d * 8, $duraciones)]]);
    });
}

it('ordena por tiempo de viaje real y entrega minutos, metros y si es estimada', function () {
    osrmFalsoEnSala();
    $lejos = turnoCercanoEnSala($this->operador, 'M-31', -34.06, -70.73);
    $cerca = turnoCercanoEnSala($this->operador, 'M-32', -34.06, -70.71);

    $this->actingAs($this->operador)
        ->getJson("/consola/sala/incidentes/{$this->incidente->id}/cercanas")
        ->assertOk()
        ->assertJsonPath('patrullas.0.turno_id', $cerca->id)
        ->assertJsonPath('patrullas.0.codigo', 'M-32')
        ->assertJsonPath('patrullas.0.eta_min', 2)
        ->assertJsonPath('patrullas.0.distancia_m', 800)
        ->assertJsonPath('patrullas.0.estimada', false)
        ->assertJsonPath('patrullas.1.turno_id', $lejos->id)
        ->assertJsonPath('patrullas.1.eta_min', 5)
        ->assertJsonPath('leyenda', 'Distancias y tiempos por ruta real. La sugerencia es orientativa: puedes elegir cualquier patrulla.');

    Http::assertSentCount(1);
});

it('si OSRM falla cae a línea recta y lo dice en texto', function () {
    Http::fake(fn () => throw new ConnectionException('osrm caído'));
    turnoCercanoEnSala($this->operador, 'M-33', -34.06, -70.71);

    $respuesta = $this->actingAs($this->operador)
        ->getJson("/consola/sala/incidentes/{$this->incidente->id}/cercanas")
        ->assertOk()
        ->assertJsonPath('patrullas.0.estimada', true);

    expect($respuesta->json('leyenda'))->toStartWith('Ruteo no disponible');
});

it('nunca incluye un móvil DEMO-CARGA-*', function () {
    osrmFalsoEnSala();
    $carga = turnoCercanoEnSala($this->operador, 'DEMO-CARGA-003', -34.06, -70.7001);
    turnoCercanoEnSala($this->operador, 'M-34', -34.06, -70.72);

    $ids = collect($this->actingAs($this->operador)
        ->getJson("/consola/sala/incidentes/{$this->incidente->id}/cercanas")
        ->assertOk()
        ->json('patrullas'))->pluck('turno_id')->all();

    expect($ids)->not->toContain($carga->id)->and($ids)->toHaveCount(1);
});

it('sin permiso de despacho responde 403', function () {
    $jefatura = User::factory()->create();
    $jefatura->assignRole(Roles::JEFATURA);

    $this->actingAs($jefatura)->getJson("/consola/sala/incidentes/{$this->incidente->id}/cercanas")->assertForbidden();
});

it('sin ubicación del incidente no hay lista y la leyenda dice por qué', function () {
    turnoCercanoEnSala($this->operador, 'M-35', -34.06, -70.71);
    $sinUbicacion = Incidente::factory()->create(['estado' => EstadoIncidente::Pendiente, 'latitud' => null, 'longitud' => null]);

    $respuesta = $this->actingAs($this->operador)
        ->getJson("/consola/sala/incidentes/{$sinUbicacion->id}/cercanas")
        ->assertOk()
        ->assertJsonCount(0, 'patrullas');

    expect($respuesta->json('leyenda'))->toContain('no tiene ubicación');
    Http::assertNothingSent();
});

it('el costo en consultas no crece con las patrullas', function () {
    osrmFalsoEnSala();
    $contar = function (): int {
        Cache::flush();
        DB::flushQueryLog();
        DB::enableQueryLog();
        $this->actingAs($this->operador)->getJson("/consola/sala/incidentes/{$this->incidente->id}/cercanas")->assertOk();
        $total = count(DB::getQueryLog());
        DB::disableQueryLog();

        return $total;
    };

    turnoCercanoEnSala($this->operador, 'M-41', -34.06, -70.71);
    $conUna = $contar();
    foreach (range(2, 5) as $n) {
        turnoCercanoEnSala($this->operador, "M-4{$n}", -34.06, -70.70 - $n / 100);
    }
    $conCinco = $contar();

    expect($conCinco - $conUna)->toBeLessThan(3);
});

it('la ruta está en la lista blanca de Ziggy', function () {
    expect(config('ziggy.only'))->toContain('consola.sala.cercanas');
});
```

Rojo: `bash $S/verificar.sh eta-patrulla 4 --rojo '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/CercanasDeLaSalaTest.php'`
Verde (uno por uno):
`bash $S/verificar.sh eta-patrulla 4 '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/CercanasDeLaSalaTest.php'`,
`bash $S/verificar.sh eta-patrulla 4 '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/AccionesDeSalaTest.php'`,
`bash $S/verificar.sh eta-patrulla 4 '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/IncidenteResourceTest.php'`,
`bash $S/verificar.sh eta-patrulla 4 '~/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DenunciaSinCoordenadasEnElCadTest.php'`,
`bash $S/verificar.sh eta-patrulla 4 'npx tsc --noEmit'`.
Si algún test de Ziggy existente enumera la lista blanca completa y falla por la ruta nueva, se le agrega
`consola.sala.cercanas` y nada más.

## Tarea 5: «Cercanas» de la tarjeta, por tiempo de viaje

Archivos: `resources/js/consola/sala/tipos.ts` (dos alias), `resources/js/consola/sala/filtros.ts` (`formatearEta`),
`resources/js/consola/components/sala/TarjetaDeIncidente.tsx`, `resources/js/consola/components/sala/Tablero.tsx`, test
nuevo `resources/js/consola/components/sala/TarjetaDeIncidente.eta.test.tsx`, y el test existente
`Tablero.test.tsx:69-93` (ajustado como se indica abajo). `ColaDeAvisos.tsx` NO se toca.

Contrato:

- `tipos.ts`: `export type PatrullaCercana = App.Data.Consola.Sala.PatrullaCercanaData;` y
  `export type CercanasDelIncidente = App.Data.Consola.Sala.CercanasDelIncidenteData;` (generados, nunca a mano).
- `filtros.ts`: `export function formatearEta(minutos: number): string` → `minutos <= 1 ? 'menos de 1 min' : \`${minutos} min\``.
- `TarjetaDeIncidente` Props: `pedirCercanas?: (incidenteId: number) => Promise<CercanasDelIncidente>;` (doc: «Con
  ella y permiso de despacho, "Cercanas" pide al servidor el ETA real; sin ella, línea recta en el navegador como
  antes»). `mismasPropsDeTarjeta` no cambia (compara por referencia: Tablero la pasa estable).
- Comportamiento con `pedirCercanas && permisos.despachar` al abrir «Cercanas» (y cada vez que se reabre):
  - mientras carga: `<p aria-live="polite" className="text-atenuado">Calculando el tiempo por calle…</p>`;
  - bien, con patrullas: `<ol aria-label="Patrullas disponibles, por tiempo de viaje">`, cada `li` con el texto
    `` `${codigo} · ${formatearEta(eta_min)} · ${formatearDistancia(distancia_m / 1000)}${estimada ? ' (aprox.)' : ''}` ``
    y, si `puedeAsignarPatrulla`, el mismo botón de hoy (44×44, `aria-label` «Asignar {codigo} a este incidente» o
    «Sumar {codigo} de apoyo a este pánico», `onAsignarPatrulla(incidente, turno_id)`); debajo
    `<p className="mt-1 text-atenuado">{leyenda}</p>`;
  - bien, sin patrullas: solo `<p className="text-atenuado">{leyenda}</p>`;
  - error: `<p className="text-atenuado">No se pudo calcular el tiempo por calle: distancias en línea recta.</p>` y
    debajo la lista en línea recta de hoy, idéntica.
  - Una respuesta que llega con el panel ya cerrado o tras reabrir se descarta (bandera `vigente` en el cleanup del
    efecto, como `ModalDeAsignacion.tsx:89-117`).
- Sin `pedirCercanas` o sin `permisos.despachar`: exactamente lo de hoy (los tests existentes de
  `TarjetaDeIncidente.test.tsx` y `.panico.test.tsx` no cambian y siguen verdes).
- `Tablero.tsx`: `const pedirCercanas = useCallback((id: number) => pedir<CercanasDelIncidente>(rutaActual.current('consola.sala.cercanas', { incidente: id })), []);`
  (`pedir` de `@/consola/sala/api`), prop nueva en `Columna` (`:41`) que se pasa a `TarjetaDeIncidente` (`:56`).

Test nuevo `TarjetaDeIncidente.eta.test.tsx` (tal cual):

```tsx
import { fireEvent, render, screen } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
import type { CercanasDelIncidente, Incidente } from '@/consola/sala/tipos';
import { TarjetaDeIncidente } from './TarjetaDeIncidente';

const umbrales = { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 };
const T0 = Date.parse('2026-09-22T10:00:00Z');
const permisos = { despachar: true, descartar: true, cancelar: false };
const POR_RUTA = 'Distancias y tiempos por ruta real. La sugerencia es orientativa: puedes elegir cualquier patrulla.';
const SIN_RUTEO = 'Ruteo no disponible: distancias en línea recta y tiempos aproximados. La sugerencia es orientativa.';

function incidente(extra: Partial<Incidente> = {}): Incidente {
    return {
        id: 1, folio: '2026-000001', tipo: 'Robo', tipo_codigo: null, prioridad: 'media', estado: 'pendiente', estado_label: 'Pendiente', origen: 'radio',
        direccion: null, latitud: -34, longitud: -70, resumen: null, es_panico: false, turno_id: null, patrulla: null,
        creado_en: '2026-09-22T10:00:00Z', asignado_en: null, recibido_en: null, actualizado_en: '2026-09-22T10:00:00Z', en_cola_de: null, posicion_en_cola: null,
        sla_panico_min: null, sla_denuncia_min: null, sla_sin_atender_min: null, sla_asignado_min: null, hay_audio: null,
        turno_origen_id: null, patrulla_origen: null, enterado_en: null, ...extra,
    };
}

function respuesta(extra: Partial<CercanasDelIncidente> = {}): CercanasDelIncidente {
    return {
        patrullas: [
            { turno_id: 8, codigo: 'P-08', eta_min: 3, distancia_m: 1200, estimada: false },
            { turno_id: 7, codigo: 'M-07', eta_min: 6, distancia_m: 560, estimada: false },
        ],
        leyenda: POR_RUTA,
        ...extra,
    };
}

function textos(nombre: string): string[] {
    return Array.from(screen.getByRole('list', { name: nombre }).querySelectorAll('li')).map((li) => li.querySelector('span')?.textContent ?? '');
}

describe('«Cercanas» por tiempo de viaje', () => {
    beforeEach(() => {
        restablecerParaPruebas();
        despachar({ tipo: 'sala/cargar', sala: { incidentes: [], patrullas: [
            { turno_id: 7, codigo: 'M-07', tipo: 'moto', tipo_label: 'Motocicleta', estado_despacho: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', latitud: -34.005, longitud: -70, actualizado_en: null, incidente_id: null, en_panico: false },
        ], umbrales, centro: { lat: -34, lng: -70 }, generado_en: 'x', umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {} } });
    });

    it('pide al servidor y lista por tiempo de viaje, con la leyenda en texto', async () => {
        const pedirCercanas = vi.fn().mockResolvedValue(respuesta());
        render(<TarjetaDeIncidente incidente={incidente()} umbrales={umbrales} ahora={T0} permisos={permisos} onAccion={() => {}} seleccionado={false} onSeleccionar={() => {}} pedirCercanas={pedirCercanas} />);

        fireEvent.click(screen.getByRole('button', { name: 'Patrullas cercanas' }));

        expect(screen.getByText('Calculando el tiempo por calle…')).not.toBeNull();
        await screen.findByRole('list', { name: 'Patrullas disponibles, por tiempo de viaje' });
        expect(pedirCercanas).toHaveBeenCalledWith(1);
        expect(textos('Patrullas disponibles, por tiempo de viaje')).toEqual(['P-08 · 3 min · 1,2 km', 'M-07 · 6 min · 560 m']);
        expect(screen.getByText(POR_RUTA)).not.toBeNull();
        expect(screen.queryByRole('list', { name: 'Patrullas más cercanas, en línea recta' })).toBeNull();
    });

    it('un tiempo estimado lo dice en texto, no solo con color', async () => {
        const pedirCercanas = vi.fn().mockResolvedValue(respuesta({ patrullas: [{ turno_id: 8, codigo: 'P-08', eta_min: 1, distancia_m: 300, estimada: true }], leyenda: SIN_RUTEO }));
        render(<TarjetaDeIncidente incidente={incidente()} umbrales={umbrales} ahora={T0} permisos={permisos} onAccion={() => {}} seleccionado={false} onSeleccionar={() => {}} pedirCercanas={pedirCercanas} />);

        fireEvent.click(screen.getByRole('button', { name: 'Patrullas cercanas' }));

        await screen.findByRole('list', { name: 'Patrullas disponibles, por tiempo de viaje' });
        expect(textos('Patrullas disponibles, por tiempo de viaje')).toEqual(['P-08 · menos de 1 min · 300 m (aprox.)']);
        expect(screen.getByText(SIN_RUTEO)).not.toBeNull();
    });

    it('si la petición falla, muestra la línea recta y lo avisa en texto', async () => {
        const pedirCercanas = vi.fn().mockRejectedValue(new Error('sin red'));
        render(<TarjetaDeIncidente incidente={incidente()} umbrales={umbrales} ahora={T0} permisos={permisos} onAccion={() => {}} seleccionado={false} onSeleccionar={() => {}} pedirCercanas={pedirCercanas} />);

        fireEvent.click(screen.getByRole('button', { name: 'Patrullas cercanas' }));

        expect(await screen.findByText('No se pudo calcular el tiempo por calle: distancias en línea recta.')).not.toBeNull();
        expect(screen.getByRole('list', { name: 'Patrullas más cercanas, en línea recta' })).not.toBeNull();
    });

    it('«Asignar» de una fila entrega el turno que eligió el servidor, con 44×44', async () => {
        const onAsignarPatrulla = vi.fn();
        const pedirCercanas = vi.fn().mockResolvedValue(respuesta());
        render(<TarjetaDeIncidente incidente={incidente()} umbrales={umbrales} ahora={T0} permisos={permisos} onAccion={() => {}} onAsignarPatrulla={onAsignarPatrulla} seleccionado={false} onSeleccionar={() => {}} pedirCercanas={pedirCercanas} />);

        fireEvent.click(screen.getByRole('button', { name: 'Patrullas cercanas' }));
        const boton = await screen.findByRole('button', { name: 'Asignar P-08 a este incidente' });
        fireEvent.click(boton);

        expect(onAsignarPatrulla).toHaveBeenCalledWith(expect.objectContaining({ id: 1 }), 8);
        expect(boton.className.split(/\s+/)).toContain('!min-h-[44px]');
        expect(boton.className.split(/\s+/)).toContain('!min-w-[44px]');
    });

    it('sin permiso de despacho no pide nada y queda la línea recta', () => {
        const pedirCercanas = vi.fn();
        render(<TarjetaDeIncidente incidente={incidente()} umbrales={umbrales} ahora={T0} permisos={{ ...permisos, despachar: false }} onAccion={() => {}} seleccionado={false} onSeleccionar={() => {}} pedirCercanas={pedirCercanas} />);

        fireEvent.click(screen.getByRole('button', { name: 'Patrullas cercanas' }));

        expect(pedirCercanas).not.toHaveBeenCalled();
        expect(screen.getByRole('list', { name: 'Patrullas más cercanas, en línea recta' })).not.toBeNull();
    });

    it('sin patrullas disponibles, la leyenda del servidor es el mensaje', async () => {
        const leyenda = 'No hay patrullas disponibles en este momento.';
        const pedirCercanas = vi.fn().mockResolvedValue(respuesta({ patrullas: [], leyenda }));
        render(<TarjetaDeIncidente incidente={incidente()} umbrales={umbrales} ahora={T0} permisos={permisos} onAccion={() => {}} seleccionado={false} onSeleccionar={() => {}} pedirCercanas={pedirCercanas} />);

        fireEvent.click(screen.getByRole('button', { name: 'Patrullas cercanas' }));

        expect(await screen.findByText(leyenda)).not.toBeNull();
        expect(screen.queryByRole('list', { name: 'Patrullas disponibles, por tiempo de viaje' })).toBeNull();
    });
});
```

Ajuste del test existente `Tablero.test.tsx:69-93` (el Tablero ahora pide las cercanas al servidor; el `fetch` falso
contesta según la URL, y la fila se espera con `findBy`). Reemplazar ese `it` completo por:

```tsx
    it('«Asignar» en una fila de «Patrullas cercanas» abre el modal de asignación con esa patrulla preseleccionada (ítem 14)', async () => {
        vi.stubGlobal('fetch', vi.fn(async (url: string) => ({
            ok: true,
            status: 200,
            json: async () => (String(url).includes('consola.sala.cercanas')
                ? { patrullas: [{ turno_id: 7, codigo: 'M-07', eta_min: 2, distancia_m: 110, estimada: false }], leyenda: 'Distancias y tiempos por ruta real. La sugerencia es orientativa: puedes elegir cualquier patrulla.' }
                : { patrullas: [{ turno_id: 7, nombre: 'M-07', sugerida: false }, { turno_id: 9, nombre: 'M-09', sugerida: true }], leyenda: '' }),
        })));
        despachar({
            tipo: 'sala/cargar',
            sala: {
                incidentes: [incidente({ id: 1, latitud: -34, longitud: -70 })],
                patrullas: [{ turno_id: 7, codigo: 'M-07', tipo: 'auto', tipo_label: 'Automóvil', estado_despacho: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', latitud: -34.001, longitud: -70, actualizado_en: null, incidente_id: null, en_panico: false }],
                umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 },
                centro: { lat: 0, lng: 0 },
                generado_en: 'x',
                umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {},
            },
        });
        render(<Tablero />);

        const tarjeta = tarjetaDe(1);
        fireEvent.click(within(tarjeta).getByLabelText('Patrullas cercanas', { selector: 'button' }));
        const asignar = await within(tarjeta).findByLabelText('Asignar M-07 a este incidente', { selector: 'button' });
        expect(within(tarjeta).getByText('M-07 · 2 min · 110 m')).not.toBeNull();
        fireEvent.click(asignar);

        const dialogo = screen.getByRole('dialog', { name: 'Asignar patrulla' });
        const m07 = within(dialogo);
        await waitFor(() => expect((m07.getByLabelText(/M-07/, { selector: 'input[type="radio"]' }) as HTMLInputElement).checked).toBe(true));
    });
```

Rojo: `bash $S/verificar.sh eta-patrulla 5 --rojo 'npx vitest run resources/js/consola/components/sala/TarjetaDeIncidente.eta.test.tsx'`
Verde (uno por uno):
`bash $S/verificar.sh eta-patrulla 5 'npx vitest run resources/js/consola/components/sala/TarjetaDeIncidente.eta.test.tsx'`,
`bash $S/verificar.sh eta-patrulla 5 'npx vitest run resources/js/consola/components/sala/Tablero.test.tsx'`,
`bash $S/verificar.sh eta-patrulla 5 'npx vitest run resources/js/consola/components/sala/TarjetaDeIncidente.test.tsx'`,
`bash $S/verificar.sh eta-patrulla 5 'npx vitest run resources/js/consola/components/sala/TarjetaDeIncidente.panico.test.tsx'`,
`bash $S/verificar.sh eta-patrulla 5 'npx vitest run resources/js/consola/components/sala/rendersDeTarjetas.test.tsx'`,
`bash $S/verificar.sh eta-patrulla 5 'npx vitest run resources/js/consola/sala/filtros.test.ts'`,
`bash $S/verificar.sh eta-patrulla 5 'npx tsc --noEmit'`.

Aceptación adicional (en el reporte, sin Playwright local): los colores usados son tokens ya existentes
(`text-atenuado`, `bg-superficie-2`, `border-borde`); no se agrega ningún par texto/fondo nuevo.

## Tarea final

1. `bash $S/verificar.sh eta-patrulla final 'bash .superpowers/minimax/eta-patrulla/ci-verde.sh'`
   (TODO: el script lo crea el arquitecto cuando exista el PR; si aún no existe, dejarlo anotado como pendiente y seguir).
2. `bash $S/verificar.sh eta-patrulla final 'docker run --rm -u 1000:1000 -v "$PWD":/app -w /app --entrypoint ./vendor/bin/phpstan seguridad-graneros-app:latest analyse --memory-limit=2G'` (nivel 8, 0 errores).
3. `bash $S/verificar.sh eta-patrulla final 'docker run --rm -u 1000:1000 -v "$PWD":/app -w /app --entrypoint ./vendor/bin/pint seguridad-graneros-app:latest --test app/Services/Despacho/ProximidadEnCache.php app/Services/Despacho/ProximidadResiliente.php app/Support/Despacho/OpcionesDeDespacho.php app/Http/Controllers/Consola/AccionesDeSalaController.php app/Data/Consola/Sala/PatrullaCercanaData.php app/Data/Consola/Sala/CercanasDelIncidenteData.php app/Providers/AppServiceProvider.php config/despacho.php config/ziggy.php routes/consola.php tests/Unit/ProximidadEnCacheTest.php tests/Unit/ProximidadResilientePausaTest.php tests/Feature/Despacho/EtaSinMovilesDeSimulacionTest.php tests/Feature/Despacho/EtaConCacheEnElDespachoTest.php tests/Feature/Consola/CercanasDeLaSalaTest.php'`
   (Turno.php y Vehiculo.php van tal cual de #305: no se formatean aparte.)
4. `bash $S/verificar.sh eta-patrulla final 'npx tsc --noEmit'` y
   `bash $S/verificar.sh eta-patrulla final 'npx vitest run resources/js/consola/components/sala/TarjetaDeIncidente.eta.test.tsx resources/js/consola/components/sala/Tablero.test.tsx'`.
5. `bash $S/verificar.sh eta-patrulla final 'red-team-fuzzer .'`
6. `bash $S/verificar.sh eta-patrulla final 'universal-pattern-detector --with-semgrep .'`

Salida 1 de los escáneres = hallazgo alto: se corrige dentro del alcance.

7. Al terminar todo, borrar la base y el Redis efímeros de ESTE worktree, y solo esos:
   `SUF=$(printf '%s' "$(realpath "$PWD")" | sha256sum | cut -c1-6); docker rm -f "seg-mfa-db-$SUF" "seg-mfa-redis-$SUF"`

## Notas de despliegue

- Sin migraciones. Sin cambios en el compose ni en el contenedor `osrm`.
- Variables nuevas, opcionales (los valores por defecto sirven): `OSRM_CACHE_S=30` y `OSRM_PAUSA_TRAS_FALLO_S=15`.
  Tras desplegar, `php artisan config:cache` (lo hace el entrypoint).
- La caché usa el store por defecto (Redis en producción). Claves `despacho:eta:<hmac>` con TTL 30 s y
  `despacho:osrm:pausa` con TTL 15 s; sin coordenadas en claro.
- Ruta nueva `consola.sala.cercanas` (lista blanca de Ziggy actualizada): el bundle de la consola se reconstruye en la
  imagen, nada manual.
- **Dependencia con #305:** esta rama lleva los tres archivos de la marca de simulación idénticos a #305. Si #305
  cambia esos archivos antes de mergearse, al integrar esta rama se resuelve tomando la versión de #305 y
  re-corriendo `EtaSinMovilesDeSimulacionTest.php`.
- **Compartido con aviso-proximidad** (`feature/claude-aviso-proximidad-20261124`): `config/despacho.php` (aquí dos
  claves tras `osrm_presupuesto_s`, `:68`; allá la clave `proximidad`), `.env.example` (bloque «Despacho», `:239-256`),
  `app/Models/Turno.php` y `Vehiculo.php` (ambos vía #305), `resources/js/consola/types/generated.d.ts` (conflicto
  mecánico: se regenera con `typescript:transform`). Aquí NO se tocan `Despachador.php` ni `Vehiculo::registrarRastro()`.
  El aviso por proximidad lee `OpcionesDeDespacho::turnosDisponibles()`, cuya firma no cambia.

## Fuera de alcance

- Reescribir `OsrmProximidad`, `HaversineProximidad` o `EstimadorDeLlegada` (solo heredan la caché por el binding).
- ETA de patrullas ocupadas o en cola; rutas dibujadas en el mapa; `OsrmRuta` del APK.
- `ColaDeAvisos.tsx` (avisos sin confirmar): sigue con la línea recta del navegador.
- El modal de asignación de la sala y Filament: ya muestran el ETA; solo ganan la caché y la pausa.
- El aviso por proximidad, `Despachador.php`, `Vehiculo::registrarRastro()`, `CHANGELOG.md`.
- Tráfico en vivo o cualquier servicio de ruteo externo.

PLAN_LISTO
