# Plan: Seguridad — el trazo del «Recorrido» sin cruzar lotes de OSRM (slug `trazo-sin-cruzar`)

## Diagnóstico

Bug de producción (2026-11-17): en la vista «Recorrido» del mapa de la sala el trazo sale en zigzag aunque las posiciones están bien ordenadas. Evidencia: el lote 0 traía una geometría que parte a 7,0 km de su primera posición real; trazo de 30,9 km contra 17,4 km reales.

### Causa (verificada en el código y en el vendor instalado, `laravel/framework` v13.42.0 según `composer.lock`)

- `app/Services/Despacho/OsrmAjusteDeRecorrido.php:245` parte los lotes pendientes en grupos de `PARALELAS = 4` (`:46`) conservando el índice del lote como clave.
- `:256-263` lanza el grupo con `Http::pool()` usando `$pool->timeout($espera)->get(…)`. Esa llamada pasa por `Pool::__call()` (`vendor/laravel/framework/src/Illuminate/Http/Client/Pool.php:92-95`) → `newRequest()` (`Pool.php:49-52`), que guarda la petición con clave numérica `0..n-1` (`$this->pool[] = …`).
- `vendor/laravel/framework/src/Illuminate/Http/Client/PendingRequest.php:986-1030` (`pool()`): con la concurrencia por defecto (`:1010`) usa `EachPromise` (`:1019-1027`) y llena `$results[$key]` dentro de los callbacks `fulfilled`/`rejected` (`:1020-1025`), es decir, **a medida que cada petición TERMINA**. Las claves son las correctas; el orden de inserción del arreglo es el de llegada.
- `OsrmAjusteDeRecorrido.php:265-266` lee `array_values($respuestas)[$posicion]`: reindexa por orden de llegada y le entrega al lote de la posición 0 la respuesta que llegó primero. Con 4 lotes en vuelo, cada lote recibe la geometría de otro.
- `interpretar()` (`:314-344`) no lo detecta: sólo comprueba `code`, una sola coincidencia, confianza y que haya tantos `tracepoints` como posiciones, y todos los lotes cerrados tienen el mismo tamaño (`osrm_match_lote`, 100).
- El resultado cruzado se guarda por lote (`:107-111`) con las claves `sala:trazo:v2:…` (`:140-141`) durante `osrm_match_cache_min` = 360 min (`config/despacho.php:64`, `:150`).
- Caso peor: si un lote vence y otro contesta, el arreglo queda `[1 => Response, 0 => ConnectionException]`; por posición, el lote 0 hereda la geometría del 1 y el lote 1 queda como «caído».
- `tests/Feature/OsrmAjusteDeRecorridoTest.php` no lo ve porque `Http::fake` espera cada promesa apenas la crea (`vendor/laravel/framework/src/Illuminate/Http/Client/Factory.php:359-363`, `$response->wait()` dentro del callback de `fake()`): siempre contesta en el orden pedido.
- No hay otro `Http::pool` en `app/` (búsqueda en todo el repo: única aparición, `OsrmAjusteDeRecorrido.php:256`).

### Segundo defecto (orden sin desempate)

- `app/Support/Mapa/DatosDelMapa.php:105` (`recorrido()`), `:163` (`recorridoDelIncidente()`) y `:206` (`rastrosEnVivo()`) ordenan sólo por `registrado_en`, que tiene precisión de segundo. Dos posiciones del mismo segundo pueden salir en cualquier orden, y con ello cambian los lotes y su clave de caché entre consultas.
- El patrón correcto ya existe en `app/Models/Turno.php:287-289` (`->orderBy('registrado_en')->orderBy('id')`).

### Cómo se reproduce en un test (comprobado en una copia del worktree)

- Un middleware global (`Http::globalMiddleware`) que corta antes de salir a la red, devuelve una `GuzzleHttp\Promise\Promise` sin resolver por petición y, cuando el pool espera, las resuelve en orden inverso. Con el código actual `array_keys()` del resultado de `Http::pool` sale `[2, 1, 0]` y el test falla con «el trazo parte en `[-70.729, -34.069]`» (la geometría del último lote puesta en el primero): el mismo síntoma de producción.
- Con el arreglo de este plan, los dos archivos de test de OSRM quedan en verde (24 casos), PHPStan nivel 8 sin errores y Pint sin diferencias.

### Umbral de la defensa de extremos

- El servicio pide a OSRM `radiuses` = `osrm_match_radio_m` (`:260`, 30 m en `config/despacho.php:62`): OSRM no pega una posición a más de ese radio, y la geometría parte en la primera posición pegada y termina en la última. Un ajuste legítimo queda, entonces, a ≤ 30 m de los extremos del lote.
- Umbral: `max(150, 2 × osrm_match_radio_m)` metros, medido con `App\Support\Geo::distanciaEnMetros()` (`app/Support/Geo.php:28`, Haversine; es el punto único que la propia clase pide usar). 150 m es 5 veces el radio vigente y poco más que una cuadra; lo cruzado en producción estaba a kilómetros. El `max` evita que subir el radio por `.env` haga rechazar ajustes buenos.
- No se usa la resta de grados al cuadrado de `verticeMasCercano()` (`:362`): sirve para comparar vértices entre sí, no para medir metros.

## Patrones de diseño (Refactoring Guru)

¿La solución amerita un patrón? **No**: es un arreglo de causa (leer cada respuesta por su clave), una validación de extremos y un segundo criterio de orden dentro de clases que ya existen; no hay estructura nueva que diseñar.

Razón: un arreglo de causa no es un patrón.

## Tarea 0: preparación (sin commit)

1. Trabajar SIEMPRE en `/tmp/ai-worktrees/seguridad-trazo-sin-cruzar` y definir:
   ```bash
   S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
   ```
2. Los comandos se corren uno por uno, en primer plano. Nada en segundo plano ni en paralelo.
3. Los tests PHP se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" …`. Nunca `php artisan test` directo. No se lee ni se modifica `.env`.
4. No se toca nada bajo `vendor/`, ni la skill, ni `verificar.sh`, ni `seg-test.sh`. No se edita `verificacion.txt` a mano.
5. Los tests de este plan se copian LITERALES. Si un test parece estar mal, no se cambia: se escribe `bloqueo.md` con el motivo.

## Tarea 1: cada lote lee SU respuesta, y la caché cruzada se invalida

**Archivos:**
- Crear `tests/Feature/OsrmAjusteSinCruzarLotesTest.php`.
- Modificar `app/Services/Despacho/OsrmAjusteDeRecorrido.php`.

**Paso 1 — test (crear el archivo con este contenido exacto):**

```php
<?php

declare(strict_types=1);

use App\Services\Despacho\OsrmAjusteDeRecorrido;
use GuzzleHttp\Exception\ConnectException;
use GuzzleHttp\Promise\Promise;
use GuzzleHttp\Psr7\Response as RespuestaPsr;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;
use Psr\Http\Message\RequestInterface;

/*
 * Producción, 2026-11-17: la capa «Recorrido» dibujaba el trazo en zigzag con
 * las posiciones bien ordenadas. `Http::pool()` llena su arreglo en el orden en
 * que TERMINAN las peticiones, y el servicio leía las respuestas por posición:
 * el lote 0 recibía la geometría del lote que contestó primero. `Http::fake`
 * contesta siempre en el orden pedido y no lo veía; aquí OSRM contesta en el
 * orden inverso, como pasa con la red de verdad.
 */
beforeEach(function () {
    config()->set('despacho.osrm_url', 'http://osrm:5000');
    config()->set('despacho.osrm_match_lote', 4);
    config()->set('despacho.osrm_match_confianza_minima', 0.4);
    config()->set('despacho.osrm_match_radio_m', 30);
    config()->set('despacho.osrm_match_lote_abierto_s', 30);
    config()->set('despacho.osrm_presupuesto_s', 1.5);
    Carbon::setTestNow(Carbon::parse('2026-11-17 12:00:00'));
    Cache::flush();
});

afterEach(fn () => Carbon::setTestNow());

/** @return list<array{lat: float, lng: float, ts: int}> */
function posicionesDelTurno(int $cuantas): array
{
    return array_map(fn (int $i): array => [
        'lat' => round(-34.0600 - $i * 0.001, 6),
        'lng' => round(-70.7200 - $i * 0.001, 6),
        'ts' => 1_790_000_000 + $i * 20,
    ], range(0, $cuantas - 1));
}

/**
 * Lo que contestaría OSRM a esa URL: una esquina entre cada par de puntos
 * pedidos. `$corrimiento` desplaza toda la respuesta (grados), como si fuera la
 * geometría de otro tramo.
 *
 * @return array<string, mixed>
 */
function matchDeLaUrl(string $url, float $corrimiento = 0.0): array
{
    preg_match('#/match/v1/driving/([^?]+)#', $url, $coincidencia);
    $pedidos = array_map(
        fn (string $par): array => array_map(fn (string $n): float => round((float) $n + $corrimiento, 6), explode(',', $par)),
        explode(';', $coincidencia[1]),
    );

    $geometria = [];
    $tracepoints = [];
    foreach ($pedidos as $i => $p) {
        if ($i > 0) {
            $geometria[] = [$p[0], $pedidos[$i - 1][1]]; // la esquina
        }
        $geometria[] = $p;
        $tracepoints[] = ['location' => $p, 'matchings_index' => 0, 'waypoint_index' => $i];
    }

    return [
        'code' => 'Ok',
        'matchings' => [['confidence' => 0.9, 'geometry' => ['type' => 'LineString', 'coordinates' => $geometria]]],
        'tracepoints' => $tracepoints,
    ];
}

/**
 * OSRM de mentira que NO contesta al tiro. `Http::fake` no sirve para esto:
 * espera cada promesa apenas la crea (`Factory::fake()`), así que siempre
 * contesta en el orden pedido. Este middleware corta antes de salir a la red,
 * junta las peticiones del grupo y, cuando el pool espera, las termina en el
 * orden INVERSO al pedido (la última pedida termina primero). Las que parten
 * en `$vencidas` (prefijo de las coordenadas) terminan con un error de
 * conexión en vez de respuesta.
 *
 * @param  list<string>  $vencidas
 */
function osrmQueContestaAlReves(array $vencidas = []): void
{
    Http::preventStrayRequests();

    $pendientes = [];

    Http::globalMiddleware(function (callable $siguiente) use (&$pendientes, $vencidas): Closure {
        return function (RequestInterface $peticion, array $opciones) use (&$pendientes, $vencidas): Promise {
            $promesa = new Promise(function () use (&$pendientes, $vencidas): void {
                $enVuelo = array_reverse($pendientes);
                $pendientes = [];

                foreach ($enVuelo as [$unaPromesa, $suPeticion]) {
                    $url = (string) $suPeticion->getUri();

                    foreach ($vencidas as $prefijo) {
                        if (str_contains($url, "driving/{$prefijo}")) {
                            $unaPromesa->reject(new ConnectException('cURL error 28', $suPeticion));

                            continue 2;
                        }
                    }

                    $unaPromesa->resolve(new RespuestaPsr(200, ['Content-Type' => 'application/json'], (string) json_encode(matchDeLaUrl($url))));
                }
            });

            $pendientes[] = [$promesa, $peticion];

            return $promesa;
        };
    });
}

it('cada lote recibe SU geometría aunque OSRM conteste en otro orden', function () {
    // 13 posiciones, lotes de 4 con empalme: [0-3] [3-6] [6-9] [9-12], un grupo completo.
    Http::fake(['*/match/v1/*' => fn (Request $r) => Http::response(matchDeLaUrl($r->url()))]);
    $enOrden = (new OsrmAjusteDeRecorrido)->ajustar(posicionesDelTurno(13));

    osrmQueContestaAlReves();
    $alReves = (new OsrmAjusteDeRecorrido)->ajustar(posicionesDelTurno(13));

    expect($alReves)->not->toBeNull()
        ->and($alReves['trazo'][0])->toBe([-70.72, -34.06], 'el trazo parte en la primera posición, no en la del lote que contestó primero')
        ->and($alReves['trazo'][count($alReves['trazo']) - 1])->toBe([-70.732, -34.072])
        ->and($alReves['cortes'])->toBe([0, 2, 4, 6, 8, 10, 12, 14, 16, 18, 20, 22, 24])
        ->and($alReves)->toBe($enOrden);
});

it('un lote vencido va en rectas y jamás hereda la geometría del que sí contestó', function () {
    // Lotes [0-3] y [3-6]: el segundo contesta primero y el primero vence después.
    osrmQueContestaAlReves(vencidas: ['-70.72,-34.06;']);

    $res = (new OsrmAjusteDeRecorrido)->ajustar(posicionesDelTurno(7));

    expect($res)->not->toBeNull()
        // Lote 0 en rectas: sus cuatro posiciones tal cual, sin esquinas.
        ->and(array_slice($res['trazo'], 0, 4))->toBe([[-70.72, -34.06], [-70.721, -34.061], [-70.722, -34.062], [-70.723, -34.063]])
        // Lote 1 por calle, con SUS esquinas, a continuación.
        ->and(array_slice($res['trazo'], 4))->toBe([[-70.724, -34.063], [-70.724, -34.064], [-70.725, -34.064], [-70.725, -34.065], [-70.726, -34.065], [-70.726, -34.066]])
        ->and($res['cortes'])->toBe([0, 1, 2, 3, 5, 7, 9]);
});

it('guarda los lotes con la clave v3 y no lee lo que quedó cruzado en v2', function () {
    $cruzado = ['trazo' => [[-70.80, -34.10], [-70.81, -34.11]], 'cortes' => [0, 0, 0, 1]];
    Cache::put('sala:trazo:v2:77:0:1790000000-1790000060:4', $cruzado, 3600);
    Cache::put('sala:trazo:v2:abierto:77:1:1790000060', $cruzado, 3600);
    Http::fake(['*/match/v1/*' => fn (Request $r) => Http::response(matchDeLaUrl($r->url()))]);

    // 7 posiciones: lote 0 cerrado [0-3] y lote 1 abierto [3-6].
    $res = (new OsrmAjusteDeRecorrido)->ajustarDelTurno(77, posicionesDelTurno(7));

    Http::assertSentCount(2);
    expect($res['trazo'][0])->toBe([-70.72, -34.06])
        ->and(Cache::has('sala:trazo:v3:77:0:1790000000-1790000060:4'))->toBeTrue()
        ->and(Cache::has('sala:trazo:v3:abierto:77:1:1790000060'))->toBeTrue();
});
```

**Paso 2 — registrar el rojo** (los tres casos fallan con el código actual):

```bash
bash "$S/verificar.sh" trazo-sin-cruzar 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/OsrmAjusteSinCruzarLotesTest.php'
```

**Paso 3 — código**, en `app/Services/Despacho/OsrmAjusteDeRecorrido.php`:

a) En `pedirLotes()`, reemplazar el bloque de `:256-266` (desde `$respuestas = Http::pool(` hasta la línea `$respuesta = array_values($respuestas)[$posicion] ?? null;`, ambas incluidas) por:

```php
            // Cada petición lleva el índice de su lote como nombre: el pool
            // devuelve las respuestas en el orden en que TERMINAN, no en el
            // pedido, así que nunca se leen por posición.
            $respuestas = Http::pool(function (Pool $pool) use ($base, $grupo, $espera): void {
                foreach ($grupo as $indice => $lote) {
                    $pool->as((string) $indice)->timeout($espera)->get($this->url($base, $lote), [
                        'geometries' => 'geojson',
                        'overview' => 'full',
                        'radiuses' => implode(';', array_fill(0, count($lote), (int) config('despacho.osrm_match_radio_m'))),
                    ]);
                }
            });

            foreach (array_keys($grupo) as $indice) {
                $respuesta = $respuestas[$indice] ?? null;
```

   El resto del `foreach` (el `if (! $respuesta instanceof Response)` y lo que sigue) queda igual. No queda ningún `array_values(` aplicado a `$respuestas` ni la variable `$posicion`.

b) En `claveDeLote()` (`:140-141`), cambiar `sala:trazo:v2:` por `sala:trazo:v3:` en las DOS cadenas. `CLAVE_OSRM_CAIDO` (`sala:trazo:osrm-caido`) no cambia.

**Criterios de aceptación:**
- Las respuestas del pool se leen por la clave del lote; un lote sin respuesta propia (vencido, caído o ausente) queda en `null` → rectas, y marca `caido` como hoy.
- El presupuesto no cambia: el mismo `$espera` por grupo y el mismo corte por `$limite`.
- Ninguna cadena `sala:trazo:v2` queda en `app/`.

**Verificación:**

```bash
bash "$S/verificar.sh" trazo-sin-cruzar 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/OsrmAjusteSinCruzarLotesTest.php tests/Feature/OsrmAjusteDeRecorridoTest.php tests/Feature/Consola/MapaDeLaSalaTest.php'
bash "$S/verificar.sh" trazo-sin-cruzar 1 'test -z "$(git grep -n -e "sala:trazo:v2" -e "array_values(.respuestas)" -- app)"'
bash "$S/verificar.sh" trazo-sin-cruzar 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Services/Despacho/OsrmAjusteDeRecorrido.php'
bash "$S/verificar.sh" trazo-sin-cruzar 1 './vendor/bin/pint --test app/Services/Despacho/OsrmAjusteDeRecorrido.php tests/Feature/OsrmAjusteSinCruzarLotesTest.php'
```

**Commit:**

```bash
git add tests/Feature/OsrmAjusteSinCruzarLotesTest.php
git commit --only -m "fix(sala): cada lote del recorrido lee su propia respuesta de OSRM" -m "Http::pool entrega las respuestas en orden de llegada y se leian por posicion: los lotes quedaban con la geometria de otro y el trazo salia en zigzag. Ahora cada peticion va nombrada con el indice de su lote. La clave de cache pasa a v3 para descartar lo cruzado." -- app/Services/Despacho/OsrmAjusteDeRecorrido.php tests/Feature/OsrmAjusteSinCruzarLotesTest.php
```

## Tarea 2: un ajuste cuyos extremos no calzan con el lote va en rectas

**Archivos:**
- Modificar `tests/Feature/OsrmAjusteSinCruzarLotesTest.php` (sólo AGREGAR al final; lo de la Tarea 1 no se toca).
- Modificar `app/Services/Despacho/OsrmAjusteDeRecorrido.php`.

**Paso 1 — test (agregar al final del archivo, tal cual):**

```php
it('descarta un ajuste cuya geometría no parte o no termina donde el lote', function (Closure $respuesta) {
    Http::fake(['*/match/v1/*' => fn (Request $r) => Http::response($respuesta($r))]);

    expect((new OsrmAjusteDeRecorrido)->ajustar(posicionesDelTurno(3)))->toBeNull();
})->with([
    'toda la geometría es de otro tramo (a más de 1 km)' => [fn (Request $r): array => matchDeLaUrl($r->url(), corrimiento: 0.01)],
    'sólo el final se va lejos' => [function (Request $r): array {
        $m = matchDeLaUrl($r->url());
        $m['matchings'][0]['geometry']['coordinates'][] = [-70.74, -34.08];

        return $m;
    }],
    'sólo el inicio viene de lejos' => [function (Request $r): array {
        $m = matchDeLaUrl($r->url());
        array_unshift($m['matchings'][0]['geometry']['coordinates'], [-70.70, -34.04]);

        return $m;
    }],
]);

it('acepta el ajuste cuando los extremos caen a pocos metros, como pega OSRM a la calle', function () {
    // 0,0002° ≈ 29 m en diagonal: dentro del radio de ajuste (30 m).
    Http::fake(['*/match/v1/*' => fn (Request $r) => Http::response(matchDeLaUrl($r->url(), corrimiento: 0.0002))]);

    $res = (new OsrmAjusteDeRecorrido)->ajustar(posicionesDelTurno(3));

    expect($res)->not->toBeNull()
        ->and($res['cortes'])->toBe([0, 2, 4]);
});
```

**Paso 2 — registrar el rojo** (los tres casos del conjunto de datos fallan; «acepta el ajuste…» ya pasa y queda como candado):

```bash
bash "$S/verificar.sh" trazo-sin-cruzar 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/OsrmAjusteSinCruzarLotesTest.php --filter="descarta un ajuste"'
```

**Paso 3 — código**, en `app/Services/Despacho/OsrmAjusteDeRecorrido.php`:

a) Agregar el import `use App\Support\Geo;` (antes de `use Illuminate\Http\Client\Pool;`).

b) Debajo de `private const CLAVE_OSRM_CAIDO = 'sala:trazo:osrm-caido';` agregar:

```php

    /**
     * Cuánto puede alejarse (metros) el inicio o el final de la geometría
     * ajustada de la primera o la última posición del lote. OSRM pega cada
     * posición a lo más a `osrm_match_radio_m` (30 m): una geometría que parte
     * o termina más lejos no es la de este lote y se descarta.
     */
    private const TOLERANCIA_DE_EXTREMOS_M = 150;
```

c) En `interpretar()`, reemplazar

```php
        if (count($trazo) < 2) {
            return null;
        }
```

   por

```php
        if (count($trazo) < 2 || ! $this->calzaConElLote($trazo, $lote)) {
            return null;
        }
```

d) Agregar este método privado justo antes del docblock de `verticeMasCercano()`:

```php
    /**
     * La geometría es la de ESTE lote: parte cerca de su primera posición y
     * termina cerca de la última. Defensa por si una respuesta llegara a un
     * lote que no es el suyo: mejor rectas que un trazo de otro tramo.
     *
     * @param  non-empty-list<array{0: float, 1: float}>  $trazo  [lng, lat]
     * @param  list<array{lat: float, lng: float}>  $lote
     */
    private function calzaConElLote(array $trazo, array $lote): bool
    {
        $tolerancia = max(self::TOLERANCIA_DE_EXTREMOS_M, 2 * (int) config('despacho.osrm_match_radio_m'));
        $inicio = $trazo[0];
        $fin = $trazo[count($trazo) - 1];
        $primera = $lote[0];
        $ultima = $lote[count($lote) - 1];

        return Geo::distanciaEnMetros($primera['lat'], $primera['lng'], $inicio[1], $inicio[0]) <= $tolerancia
            && Geo::distanciaEnMetros($ultima['lat'], $ultima['lng'], $fin[1], $fin[0]) <= $tolerancia;
    }

```

**Criterios de aceptación:**
- Un ajuste cuya geometría parte o termina a más del umbral de la primera o la última posición del lote devuelve `null` (rectas) y cuenta como lote sin ajustar, igual que una confianza baja.
- El descarte no escribe coordenadas ni distancias en ningún log: sólo suma al contador `sin_ajustar` que ya existe.
- Un ajuste a pocos metros (dentro del radio) se sigue aceptando.

**Verificación:**

```bash
bash "$S/verificar.sh" trazo-sin-cruzar 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/OsrmAjusteSinCruzarLotesTest.php tests/Feature/OsrmAjusteDeRecorridoTest.php tests/Feature/Consola/MapaDeLaSalaTest.php'
bash "$S/verificar.sh" trazo-sin-cruzar 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Services/Despacho/OsrmAjusteDeRecorrido.php'
bash "$S/verificar.sh" trazo-sin-cruzar 2 './vendor/bin/pint --test app/Services/Despacho/OsrmAjusteDeRecorrido.php tests/Feature/OsrmAjusteSinCruzarLotesTest.php'
```

**Commit:**

```bash
git commit --only -m "fix(sala): descarta el ajuste de OSRM cuyos extremos no calzan con el lote" -m "Defensa en profundidad: si la geometria parte o termina a mas de 150 m de la primera o la ultima posicion del lote, ese lote se dibuja con rectas." -- app/Services/Despacho/OsrmAjusteDeRecorrido.php tests/Feature/OsrmAjusteSinCruzarLotesTest.php
```

## Tarea 3: el orden del recorrido desempata por id

**Archivos:**
- Crear `tests/Feature/RecorridoConDesempateEstableTest.php`.
- Modificar `app/Support/Mapa/DatosDelMapa.php`.
- Modificar `CHANGELOG.md`.

**Paso 1 — test (crear el archivo con este contenido exacto):**

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\PosicionVehiculo;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Mapa\DatosDelMapa;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

/*
 * `registrado_en` tiene precisión de segundo y la app vacía su cola de a varios
 * puntos por segundo: dos posiciones pueden compartir el mismo instante. Sin un
 * segundo criterio el motor las devuelve en el orden que quiera, y el recorrido
 * (y los lotes que se mandan a OSRM) cambia entre una consulta y la siguiente.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $patrullero = User::factory()->create();
    $patrullero->assignRole(Roles::PATRULLERO);

    $this->vehiculo = Vehiculo::factory()->create();
    $this->turno = Turno::abrir([[$patrullero, RolOcupante::Conductor]], $this->vehiculo, User::factory()->create());
});

it('ordena el recorrido por registrado_en y desempata por id', function () {
    $consultas = [];
    DB::listen(function (QueryExecuted $consulta) use (&$consultas): void {
        $consultas[] = $consulta->sql;
    });

    app(DatosDelMapa::class)->recorrido($this->turno->id);

    $delRecorrido = collect($consultas)->first(fn (string $sql): bool => str_contains($sql, 'posiciones_vehiculo'));

    expect($delRecorrido)->toBeString()
        ->and(preg_replace('/[`"]/', '', (string) $delRecorrido))->toContain('order by registrado_en asc, id asc');
});

it('dos posiciones del mismo segundo salen siempre en el orden en que se guardaron', function () {
    $instante = now()->startOfSecond();

    foreach ([-34.061, -34.062, -34.063] as $latitud) {
        PosicionVehiculo::create([
            'vehiculo_id' => $this->vehiculo->id,
            'turno_id' => $this->turno->id,
            'latitud' => $latitud,
            'longitud' => -70.72,
            'registrado_en' => $instante,
        ]);
    }

    $latitudes = array_column(app(DatosDelMapa::class)->recorrido($this->turno->id), 'lat');

    expect($latitudes)->toBe([-34.061, -34.062, -34.063]);
});
```

**Paso 2 — registrar el rojo.** Falla el primer caso (la consulta no trae `id asc`). El segundo ya pasa hoy —MariaDB suele devolver los empates en orden de clave primaria, pero no lo garantiza— y queda como candado de comportamiento:

```bash
bash "$S/verificar.sh" trazo-sin-cruzar 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/RecorridoConDesempateEstableTest.php'
```

**Paso 3 — código.** En `app/Support/Mapa/DatosDelMapa.php`, en las TRES consultas que ordenan por `registrado_en` (`:105` `recorrido()`, `:163` `recorridoDelIncidente()`, `:206` `rastrosEnVivo()`), agregar el segundo criterio en la línea siguiente, igual que `app/Models/Turno.php:287-289`:

```php
            ->orderBy('registrado_en')
            ->orderBy('id')
```

   No cambia nada más de esas consultas (ni las columnas del `get()`, ni los límites).

**Paso 4 — CHANGELOG.** En `CHANGELOG.md`, dentro de `## [Sin publicar]` → `### Corregido`, agregar como PRIMER punto de la lista:

```markdown
- **El recorrido por las calles ya no sale en zigzag.** Las respuestas de OSRM se pedían en paralelo y se leían por orden de llegada: cada tramo quedaba con la geometría de otro. Ahora cada tramo lee su propia respuesta, un ajuste que no parte y termina donde el tramo se descarta (rectas), y las posiciones del mismo segundo se ordenan siempre igual. Al desplegar, lo calculado antes deja de usarse solo (la clave de caché cambió de versión).

```

**Criterios de aceptación:**
- Las tres consultas ordenan por `registrado_en` y luego por `id`.
- `CHANGELOG.md` cuenta el arreglo en `### Corregido` de `[Sin publicar]`.

**Verificación:**

```bash
bash "$S/verificar.sh" trazo-sin-cruzar 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/RecorridoConDesempateEstableTest.php tests/Feature/Consola/MapaDeLaSalaTest.php tests/Feature/Consola/ReproduccionDeIncidenteTest.php tests/Feature/RecorridoDeTurnosCerradosConSuMovilTest.php tests/Feature/DocumentacionAlDiaTest.php'
bash "$S/verificar.sh" trazo-sin-cruzar 3 'test "$(grep -c "orderBy(.id.)" app/Support/Mapa/DatosDelMapa.php)" = 3'
bash "$S/verificar.sh" trazo-sin-cruzar 3 'grep -q -F "El recorrido por las calles ya no sale en zigzag" CHANGELOG.md'
bash "$S/verificar.sh" trazo-sin-cruzar 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Mapa/DatosDelMapa.php'
bash "$S/verificar.sh" trazo-sin-cruzar 3 './vendor/bin/pint --test app/Support/Mapa/DatosDelMapa.php tests/Feature/RecorridoConDesempateEstableTest.php'
```

**Commit:**

```bash
git add tests/Feature/RecorridoConDesempateEstableTest.php
git commit --only -m "fix(sala): el recorrido desempata por id las posiciones del mismo segundo" -m "registrado_en tiene precision de segundo; sin segundo criterio el orden de los empates no era estable y cambiaban los lotes que se ajustan con OSRM." -- app/Support/Mapa/DatosDelMapa.php tests/Feature/RecorridoConDesempateEstableTest.php CHANGELOG.md
```

## Verificación final

Uno por uno, cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" trazo-sin-cruzar final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia'
bash "$S/verificar.sh" trazo-sin-cruzar final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" trazo-sin-cruzar final './vendor/bin/pint --test'
bash "$S/verificar.sh" trazo-sin-cruzar final 'red-team-fuzzer --base b655c70c .'
bash "$S/verificar.sh" trazo-sin-cruzar final 'universal-pattern-detector --with-semgrep --base b655c70c .'
```

- Este plan no toca JavaScript: Vitest no se corre.
- Si un test de la suite falla y no es de este cambio, se comprueba contra un worktree limpio de `b655c70c` con el mismo `seg-test.sh`; si allá también falla, se anota en `reporte.md`. Nunca `->skip()`, `->todo()` ni borrar un test.
- En `.superpowers/minimax/trazo-sin-cruzar/reporte.md` dejar `git log --oneline -4` y las últimas 30 líneas de `verificacion.txt`.

## Lo que nunca se afloja

- **Ningún lote usa la respuesta de otro.** Las respuestas se leen sólo por la clave del lote; un lote sin respuesta propia va en rectas. No se reintroduce `array_values()` ni ningún índice posicional sobre el resultado del pool.
- **Sin coordenadas en logs.** Ni las posiciones, ni la URL de OSRM, ni el mensaje de las excepciones, ni la distancia de un extremo descartado: sólo clase de excepción y contadores, como hoy. Los tests existentes que lo comprueban (`OsrmAjusteDeRecorridoTest`) no se tocan.
- **El presupuesto de tiempo de OSRM no crece sin tope.** Siguen `PARALELAS = 4`, `osrm_timeout_s` por petición y `osrm_presupuesto_s` por pedido; no se agregan reintentos, ni una segunda ronda para los lotes descartados, ni esperas nuevas.
- La URL de OSRM sigue saliendo sólo de `config('despacho.osrm_url')`: el cliente no aporta host ni URL.
- `ajustar()` y `ajustarDelTurno()` siguen sin lanzar: ante cualquier falla, rectas o `null`.
- Los tests de este plan y los existentes no se debilitan, no se saltan y no se borran.
- Commits con `git commit --only -- <rutas>`, mensaje en español (Conventional Commits) y sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»). No usar `git fetch`, `git rebase`, `git reset` ni `git stash`.

## Fuera de alcance

- El rastro por lotes y los cupos (otro plan, en esta misma rama): no se toca nada de eso.
- `git push`, PR, merge, despliegue y cualquier acción sobre producción.
- Borrar a mano la caché en producción: la invalida el cambio de `v2` a `v3` al desplegar; las claves viejas vencen solas (6 h).
- La defensa en el cliente (`resources/js/consola/sala/capasDelMapa.ts:129-133`, `tramoHasta()`): exigiría duplicar en TypeScript el umbral y la distancia y decidir por lote en cada cuadro de la reproducción; el servidor ya descarta el ajuste que no calza. Este plan no cambia ningún archivo de `resources/`.
- Unificar las copias de Haversine (`HaversineProximidad`, `DistanciaRecorrida`) con `App\Support\Geo`.
- `app/Models/Turno.php` (ya desempata por id) y cualquier otra consulta de posiciones fuera de `DatosDelMapa.php`.
- Cambiar valores de `config/despacho.php` o variables de entorno de OSRM.

PLAN_LISTO
