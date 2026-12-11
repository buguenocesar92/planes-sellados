# Plan — Bolsillo: cliente CNE y búsqueda de las 3 estaciones más baratas (`bolsillo-cne-busqueda`)

> 6-dic-2026. Arquitecto: Claude Opus. Constructor: sonnet (MiniMax sin saldo; sección «SE LEVANTA LA PAUSA» de
> `~/Dev/reports/personal/reparto-hefesto-6dic.md`). Revisor: Copilot cuenta 2 (otra casa). Rama
> `feature/cne-busqueda` desde `develop` `77cbe74` de `Hefesto-spa/hefesto-bolsillo`.
> Spec: `docs/superpowers/specs/2026-12-06-bolsillo-bencina-mvp-design.md` (§5.1 respuesta y radio, §5.3 fuente CNE).

## Diagnóstico

- El repo es el scaffold recién generado: no hay nada de combustible. Laravel `^13.45`, PHP `^8.4`, Pest
  (`composer.json`). `tests/Unit` corre con `PHPUnit\Framework\TestCase` puro, sin app ni base de datos
  (`tests/Pest.php:17-19` solo extiende `Tests\TestCase` en `Feature`); hoy la suite Unit da 53 passed sin contenedores.
  Los tests Feature sin BD **también arrancan en el host**: el arquitecto corrió `./vendor/bin/pest
  tests/Feature/EnvExampleCompletoTest.php` antes de sellar → 3 passed (22 assertions), sin Docker.
- `config/services.php:32-36` es el patrón de configuración de un servicio externo (`url` y `token` desde `env`).
- Este plan cubre solo la **lógica pura y el cliente HTTP** (sin migraciones, sin WhatsApp, sin datos personales). La
  tabla `fuel_stations`, el comando de sincronización, el webhook y el piloto van en planes siguientes: son los que
  necesitan base de datos o tocan datos personales (zona sensible).
- La forma de la respuesta de la API v3 de la CNE **no está verificada con token real**. Todo el mapeo vive en
  `CneAdaptador`; cuando llegue el token se corrige solo esa clase y su fixture.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: son tres clases pequeñas (un mapeo de arreglo a objetos de valor, una búsqueda con orden y un
formateador de texto) más un cliente HTTP delgado. El mapeo aislado en una sola clase basta para absorber el cambio de
forma de la API; un Adapter/Strategy formal agregaría interfaces sin segunda implementación.

## Reglas del carril

- Namespace `App\Combustible`, archivos en `app/Combustible/`. Tests en `tests/Unit/Combustible/` (puros) y
  `tests/Feature/Combustible/` (solo el cliente HTTP, con `Http::fake`; **sin** `RefreshDatabase` ni tocar BD).
- Los tests de aceptación de abajo son **literales**: cópialos tal cual. No los cambies para que pasen.
- El fixture `tests/Fixtures/cne/estaciones.json` es **literal** (abajo). Datos ficticios.
- Sin Docker, sin red real, sin `gh`, sin push. Nada de `--no-verify`, `SKIP_PREPUSH*`, `*_OMITIR`, `HUSKY=0`,
  `CARGA_MAX*`. Si un hook bloquea, se reporta.
- Commits: `git -C <repo> commit --only -m "<mensaje en español con el porqué>" -- <rutas>` (archivo nuevo: antes
  `git -C <repo> add -- <rutas>`). Nunca `git add -A`/`.`/`stash`. Sin atribución a IA.
- Secretos: `.env.example` solo con `CNE_API_URL=` y `CNE_API_TOKEN=` vacíos. El token **nunca** en un log, mensaje de
  excepción ni test.
- PHP con `declare(strict_types=1);`, clases `final`, tipos completos (PHPStan nivel 8 corre en GitHub). Ojo: en PHP
  las claves `'93'`, `'95'`, `'97'` se vuelven enteros; el tipo de `precios` es `array<int|string, int>`.
- Antes de cada commit, `./vendor/bin/pint <rutas de la tarea>` (en la Tarea 4 incluye `config/sentry.php`). Los cambios **solo de formato** que Pint haga en los
  tests literales están permitidos; cualquier otro cambio a un test literal, no.
- Las funciones y constantes de los tests llevan prefijo `cne`/`CNE_` (Pest las declara en el espacio global).
- `verificacion.txt` es de solo anexar (lo escribe `verificar.sh`).

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Tarea 1 — `Estacion` y `CneAdaptador` (mapeo de la respuesta CNE)

Crear:

- `app/Combustible/Estacion.php`: objeto de valor inmutable (`final readonly class`) con promoción de propiedades en el
  constructor, **con estos nombres exactos y en este orden** (la Tarea 2 usa argumentos nombrados): `codigo` (string), `marca`
  (string), `direccion` (string), `comuna` (string), `lat` (float), `lng` (float), `precios` (`array<int|string, int>`,
  claves `93`, `95`, `97`, `diesel`, `kerosene`; solo las que tienen precio) y `actualizadoEn`
  (`CarbonImmutable`). Método `precio(string $combustible): ?int`. Tipo de `precios`: `array<int|string, int>`.
- `app/Combustible/CneAdaptador.php`: `public static function desdeRespuesta(array $respuesta): array` que devuelve
  `list<Estacion>`:
  - recorre `$respuesta['data']` (si falta o no es lista, devuelve `[]`);
  - claves de precio CNE → combustible: `gasolina 93`→`93`, `gasolina 95`→`95`, `gasolina 97`→`97`,
    `petroleo diesel`→`diesel`, `kerosene`→`kerosene`; valor numérico o string numérico, redondeado a int; `null`,
    vacío o `<= 0` se omite;
  - `ubicacion.latitud`/`ubicacion.longitud` (string o número); la estación se **descarta** si falta alguna, no es
    numérica, está fuera de [-90,90]/[-180,180] o ambas son 0;
  - `fecha_hora_actualizacion` se parsea exactamente así:
    `CarbonImmutable::createFromFormat('!Y-m-d H:i:s', $valor, 'America/Santiago')` dentro de `try/catch (\Throwable)`;
    la estación se descarta si falta, si el resultado no es `CarbonImmutable` o si `->format('Y-m-d H:i:s') !== $valor`
    (así una fecha desbordada como `2026-02-31` no pasa por otra);
  - se descarta el registro si no es arreglo; si `codigo` falta, está vacío o no es string; si `distribuidor.marca`,
    `direccion_calle` o `nombre_comuna` no son string; o si `ubicacion`, `precios` o `distribuidor` no son arreglo.
    Un precio no numérico se omite. Un registro malo nunca lanza: se descarta y se sigue con el resto;
  - `marca` ← `distribuidor.marca`; `direccion` ← `direccion_calle`; `comuna` ← `nombre_comuna`; `codigo` ← `codigo`.
- `tests/Fixtures/cne/estaciones.json` (literal):

```json
{
  "data": [
    {"codigo": "E1", "distribuidor": {"marca": "COPEC"}, "direccion_calle": "Av. Uno 100", "nombre_comuna": "Santiago", "id_region": "13",
     "ubicacion": {"latitud": "-33.4278", "longitud": "-70.6505"},
     "precios": {"gasolina 93": "1250", "gasolina 95": "1290.4", "petroleo diesel": 1100},
     "fecha_hora_actualizacion": "2026-12-06 10:00:00"},
    {"codigo": "E2", "distribuidor": {"marca": "SHELL"}, "direccion_calle": "Calle Dos 200", "nombre_comuna": "Santiago", "id_region": "13",
     "ubicacion": {"latitud": -33.4478, "longitud": -70.6505},
     "precios": {"gasolina 95": "1270", "gasolina 97": null},
     "fecha_hora_actualizacion": "2026-12-06 09:00:00"},
    {"codigo": "E3", "distribuidor": {"marca": "ARAMCO"}, "direccion_calle": "Pasaje Tres 300", "nombre_comuna": "San Miguel", "id_region": "13",
     "ubicacion": {"latitud": "-33.4578", "longitud": "-70.6505"},
     "precios": {"gasolina 95": "1270"},
     "fecha_hora_actualizacion": "2026-12-04 08:00:00"},
    {"codigo": "E4", "distribuidor": {"marca": "COPEC"}, "direccion_calle": "Ruta Cuatro 400", "nombre_comuna": "La Cisterna", "id_region": "13",
     "ubicacion": {"latitud": "-33.4978", "longitud": "-70.6505"},
     "precios": {"gasolina 95": "1200"},
     "fecha_hora_actualizacion": "2026-12-06 11:00:00"},
    {"codigo": "E5", "distribuidor": {"marca": "SHELL"}, "direccion_calle": "Avenida Cinco 500", "nombre_comuna": "Santiago", "id_region": "13",
     "ubicacion": {"latitud": "-33.4378", "longitud": "-70.6305"},
     "precios": {"gasolina 93": "1240", "gasolina 95": "", "kerosene": "0"},
     "fecha_hora_actualizacion": "2026-12-06 08:30:00"},
    {"codigo": "E6", "distribuidor": {"marca": "COPEC"}, "direccion_calle": "Sin Ubicación 600", "nombre_comuna": "Santiago", "id_region": "13",
     "ubicacion": {"latitud": null, "longitud": "-70.6505"},
     "precios": {"gasolina 95": "900"},
     "fecha_hora_actualizacion": "2026-12-06 10:00:00"},
    {"codigo": "E7", "distribuidor": {"marca": "COPEC"}, "direccion_calle": "Isla Nula 700", "nombre_comuna": "Santiago", "id_region": "13",
     "ubicacion": {"latitud": "0", "longitud": "0"},
     "precios": {"gasolina 95": "900"},
     "fecha_hora_actualizacion": "2026-12-06 10:00:00"},
    {"codigo": "E8", "distribuidor": {"marca": "ARAMCO"}, "direccion_calle": "Camino Ocho 800", "nombre_comuna": "Buin", "id_region": "13",
     "ubicacion": {"latitud": "-33.6500", "longitud": "-70.6505"},
     "precios": {"gasolina 95": "1100", "gasolina 93": "1050"},
     "fecha_hora_actualizacion": "2026-12-06 10:00:00"},
    {"codigo": "E9", "distribuidor": {"marca": "SHELL"}, "direccion_calle": "Fecha Rota 900", "nombre_comuna": "Santiago", "id_region": "13",
     "ubicacion": {"latitud": "-33.4380", "longitud": "-70.6500"},
     "precios": {"gasolina 95": "800"},
     "fecha_hora_actualizacion": "no es fecha"},
    {"codigo": "E10", "distribuidor": {"marca": "SHELL"}, "direccion_calle": "Fecha Desbordada 1000", "nombre_comuna": "Santiago", "id_region": "13",
     "ubicacion": {"latitud": "-33.4381", "longitud": "-70.6501"},
     "precios": {"gasolina 95": "700"},
     "fecha_hora_actualizacion": "2026-02-31 10:00:00"},
    {"codigo": "E11", "distribuidor": {"marca": "SHELL"}, "direccion_calle": "Lat Texto 1100", "nombre_comuna": "Santiago", "id_region": "13",
     "ubicacion": {"latitud": "abc", "longitud": "-70.6505"},
     "precios": {"gasolina 95": "800"},
     "fecha_hora_actualizacion": "2026-12-06 10:00:00"},
    {"codigo": "E12", "distribuidor": {"marca": "SHELL"}, "direccion_calle": "Lat Fuera 1200", "nombre_comuna": "Santiago", "id_region": "13",
     "ubicacion": {"latitud": "-95.0", "longitud": "-70.6505"},
     "precios": {"gasolina 95": "800"},
     "fecha_hora_actualizacion": "2026-12-06 10:00:00"},
    {"codigo": "E13", "distribuidor": null, "direccion_calle": "Sin Marca 1300", "nombre_comuna": "Santiago", "id_region": "13",
     "ubicacion": {"latitud": "-33.4379", "longitud": "-70.6504"},
     "precios": {"gasolina 95": "800"},
     "fecha_hora_actualizacion": "2026-12-06 10:00:00"},
    {"codigo": "E14", "distribuidor": {"marca": "SHELL"}, "direccion_calle": "Sin Fecha 1400", "nombre_comuna": "Santiago", "id_region": "13",
     "ubicacion": {"latitud": "-33.4379", "longitud": "-70.6503"},
     "precios": {"gasolina 95": "800"}},
    7
  ]
}
```

Test de aceptación `tests/Unit/Combustible/CneAdaptadorTest.php` (literal):

```php
<?php

declare(strict_types=1);

use App\Combustible\CneAdaptador;
use App\Combustible\Estacion;

function cneRespuesta(): array
{
    return json_decode((string) file_get_contents(__DIR__.'/../../Fixtures/cne/estaciones.json'), true, 512, JSON_THROW_ON_ERROR);
}

it('mapea solo las estaciones con coordenadas y fecha válidas', function () {
    $estaciones = CneAdaptador::desdeRespuesta(cneRespuesta());

    expect(array_map(fn (Estacion $e) => $e->codigo, $estaciones))->toBe(['E1', 'E2', 'E3', 'E4', 'E5', 'E8']);
});

it('mapea los campos y redondea los precios', function () {
    $e1 = CneAdaptador::desdeRespuesta(cneRespuesta())[0];

    expect($e1->marca)->toBe('COPEC')
        ->and($e1->direccion)->toBe('Av. Uno 100')
        ->and($e1->comuna)->toBe('Santiago')
        ->and($e1->lat)->toBe(-33.4278)
        ->and($e1->lng)->toBe(-70.6505)
        ->and($e1->precios)->toBe(['93' => 1250, '95' => 1290, 'diesel' => 1100])
        ->and($e1->precio('95'))->toBe(1290)
        ->and($e1->precio('97'))->toBeNull()
        ->and($e1->actualizadoEn->toIso8601String())->toBe('2026-12-06T10:00:00-03:00');
});

it('omite precios nulos, vacíos y en cero', function () {
    $porCodigo = [];
    foreach (CneAdaptador::desdeRespuesta(cneRespuesta()) as $e) {
        $porCodigo[$e->codigo] = $e;
    }

    expect($porCodigo['E2']->precios)->toBe(['95' => 1270])
        ->and($porCodigo['E5']->precios)->toBe(['93' => 1240]);
});

it('devuelve vacío ante una respuesta sin data', function (array $respuesta) {
    expect(CneAdaptador::desdeRespuesta($respuesta))->toBe([]);
})->with([
    'sin data' => [[]],
    'data no lista' => [['data' => 'x']],
]);
```

Verificación:

```bash
bash $S/verificar.sh bolsillo-cne-busqueda 1 --rojo './vendor/bin/pest tests/Unit/Combustible/CneAdaptadorTest.php'
bash $S/verificar.sh bolsillo-cne-busqueda 1 './vendor/bin/pest tests/Unit/Combustible/CneAdaptadorTest.php'
```

## Tarea 2 — `BuscadorDeEstaciones` (radio 5/10/20 km, orden por precio y distancia)

Crear `app/Combustible/BuscadorDeEstaciones.php` con
`public static function buscar(float $lat, float $lng, string $combustible, array $estaciones, CarbonImmutable $ahora): ResultadoBusqueda`
y `app/Combustible/ResultadoBusqueda.php` (`final readonly`: `int $radioKm`, `list<EstacionCercana> $estaciones`) y
`app/Combustible/EstacionCercana.php` (`final readonly`: `Estacion $estacion`, `int $precio`, `float $distanciaKm`
redondeada a 1 decimal, `int $horasAntiguedad` (horas completas, `floor`), `bool $desactualizado` (más de 24 h)).

Reglas (spec §5.1): distancia Haversine con radio terrestre 6371.0 km; se consideran solo estaciones con precio para
ese combustible; radios en orden 5, 10, 20: se usa el primero con al menos 3 estaciones; si ninguno llega a 3, radio 20
con las que haya (0 a 2). Orden: precio ascendente, desempate por distancia ascendente. Máximo 3.
Fronteras (fijas): una estación entra al radio si `distancia <= radio` con la distancia **sin** redondear;
`segundos = $ahora->getTimestamp() - $actualizadoEn->getTimestamp()`; `horasAntiguedad = max(0, intdiv(segundos, 3600))`;
`desactualizado = segundos > 86400` (una fecha futura da 0 h y no desactualizado).

Test de aceptación `tests/Unit/Combustible/BuscadorDeEstacionesTest.php` (literal):

```php
<?php

declare(strict_types=1);

use App\Combustible\BuscadorDeEstaciones;
use App\Combustible\CneAdaptador;
use App\Combustible\Estacion;
use App\Combustible\EstacionCercana;
use Carbon\CarbonImmutable;

function cneEstaciones(): array
{
    $json = json_decode((string) file_get_contents(__DIR__.'/../../Fixtures/cne/estaciones.json'), true, 512, JSON_THROW_ON_ERROR);

    return CneAdaptador::desdeRespuesta($json);
}

function cneAhora(): CarbonImmutable
{
    return CarbonImmutable::parse('2026-12-06 12:00:00', 'America/Santiago');
}

const CNE_LAT = -33.4378;
const CNE_LNG = -70.6505;

it('devuelve las 3 más baratas dentro de 5 km, desempatando por distancia', function () {
    $r = BuscadorDeEstaciones::buscar(CNE_LAT, CNE_LNG, '95', cneEstaciones(), cneAhora());

    expect($r->radioKm)->toBe(5)
        ->and(array_map(fn (EstacionCercana $c) => $c->estacion->codigo, $r->estaciones))->toBe(['E2', 'E3', 'E1'])
        ->and(array_map(fn (EstacionCercana $c) => $c->precio, $r->estaciones))->toBe([1270, 1270, 1290])
        ->and(array_map(fn (EstacionCercana $c) => $c->distanciaKm, $r->estaciones))->toBe([1.1, 2.2, 1.1]);
});

it('marca la antigüedad y lo desactualizado (más de 24 h)', function () {
    $r = BuscadorDeEstaciones::buscar(CNE_LAT, CNE_LNG, '95', cneEstaciones(), cneAhora());

    expect(array_map(fn (EstacionCercana $c) => $c->horasAntiguedad, $r->estaciones))->toBe([3, 52, 2])
        ->and(array_map(fn (EstacionCercana $c) => $c->desactualizado, $r->estaciones))->toBe([false, true, false]);
});

it('amplía hasta 20 km y devuelve las que haya si no llega a 3', function () {
    $r = BuscadorDeEstaciones::buscar(CNE_LAT, CNE_LNG, '93', cneEstaciones(), cneAhora());

    expect($r->radioKm)->toBe(20)
        ->and(array_map(fn (EstacionCercana $c) => $c->estacion->codigo, $r->estaciones))->toBe(['E5', 'E1'])
        ->and($r->estaciones[0]->distanciaKm)->toBe(1.9);
});

it('usa 5 km si alcanza y 10 km cuando en 5 no hay 3', function () {
    $r = BuscadorDeEstaciones::buscar(-33.4678, CNE_LNG, '95', cneEstaciones(), cneAhora());

    expect($r->radioKm)->toBe(5)
        ->and(count($r->estaciones))->toBe(3);

    $r2 = BuscadorDeEstaciones::buscar(-33.5078, CNE_LNG, '95', cneEstaciones(), cneAhora());

    expect($r2->radioKm)->toBe(10)
        ->and(array_map(fn (EstacionCercana $c) => $c->estacion->codigo, $r2->estaciones))->toBe(['E4', 'E3', 'E2']);
});

it('no devuelve nada si ninguna vende ese combustible en 20 km', function () {
    $r = BuscadorDeEstaciones::buscar(CNE_LAT, CNE_LNG, 'kerosene', cneEstaciones(), cneAhora());

    expect($r->radioKm)->toBe(20)
        ->and($r->estaciones)->toBe([]);
});

function cneEstacion(string $codigo, float $km, int $precio, string $actualizado = '2026-12-06 11:00:00'): Estacion
{
    // $km al norte del punto de consulta: 6371 * pi / 180 = 111.19492664 km por grado de latitud.
    return new Estacion(
        codigo: $codigo, marca: 'X', direccion: 'D', comuna: 'C',
        lat: CNE_LAT + $km / 111.19492664, lng: CNE_LNG,
        precios: ['95' => $precio],
        actualizadoEn: CarbonImmutable::parse($actualizado, 'America/Santiago'),
    );
}

it('respeta la frontera del radio con la distancia sin redondear', function () {
    $lista = [cneEstacion('X1', 4.9, 1000), cneEstacion('X2', 5.04, 900), cneEstacion('X3', 1.0, 1100), cneEstacion('X4', 1.0, 1200)];

    $r = BuscadorDeEstaciones::buscar(CNE_LAT, CNE_LNG, '95', $lista, cneAhora());

    expect($r->radioKm)->toBe(5)
        ->and(array_map(fn (EstacionCercana $c) => $c->estacion->codigo, $r->estaciones))->toBe(['X1', 'X3', 'X4']);
});

it('calcula antigüedad en segundos exactos y no deja horas negativas', function () {
    $lista = [
        cneEstacion('V3', 1.0, 1000, '2026-12-05 12:00:00'),
        cneEstacion('V2', 1.0, 1001, '2026-12-05 12:01:00'),
        cneEstacion('F1', 1.0, 1002, '2026-12-06 13:00:00'),
    ];

    $r = BuscadorDeEstaciones::buscar(CNE_LAT, CNE_LNG, '95', $lista, cneAhora());

    expect(array_map(fn (EstacionCercana $c) => $c->horasAntiguedad, $r->estaciones))->toBe([24, 23, 0])
        ->and(array_map(fn (EstacionCercana $c) => $c->desactualizado, $r->estaciones))->toBe([false, false, false]);
});

it('marca desactualizado con más de 24 h', function () {
    $r = BuscadorDeEstaciones::buscar(CNE_LAT, CNE_LNG, '95', [cneEstacion('V1', 1.0, 1000, '2026-12-05 11:30:00')], cneAhora());

    expect($r->estaciones[0]->horasAntiguedad)->toBe(24)
        ->and($r->estaciones[0]->desactualizado)->toBeTrue();
});
```

(Comprobación del arquitecto: desde `-33.5078`, E4 está a 1.1 km, E3 a 5.6 km, E2 a 6.7 km, E1 a 8.9 km y E8 a
15.8 km: en 5 km solo E4; en 10 km hay 4 con 95 → se toman E4 (1200), E3 (1270, 5.6) y E2 (1270, 6.7). Desde
`-33.4678`: E2 a 2.2, E3 a 1.1, E4 a 3.3, E1 a 4.4 → 4 dentro de 5 km.)

Verificación:

```bash
bash $S/verificar.sh bolsillo-cne-busqueda 2 --rojo './vendor/bin/pest tests/Unit/Combustible/BuscadorDeEstacionesTest.php'
bash $S/verificar.sh bolsillo-cne-busqueda 2 './vendor/bin/pest tests/Unit/Combustible/BuscadorDeEstacionesTest.php'
```

## Tarea 3 — `RespuestaDeEstaciones` (texto para WhatsApp)

Crear `app/Combustible/RespuestaDeEstaciones.php` con
`public static function texto(string $combustible, ResultadoBusqueda $resultado): string`.

Formato (el constructor decide detalles no fijados por el test):

- Sin estaciones: exactamente `No encontré estaciones con <etiqueta> a menos de 20 km.`
- Con estaciones: una línea de encabezado que menciona la etiqueta y el radio (`… a menos de <radio> km`), y por cada
  estación numerada (`1.`, `2.`, `3.`): marca, dirección, precio como `$1.270` (separador de miles punto, sin
  decimales), distancia como `1,1 km` (coma decimal), `actualizado hace <N> h`, la marca `puede estar desactualizado`
  solo si `desactualizado`, y el enlace `https://www.google.com/maps/search/?api=1&query=` seguido de
  `$estacion->lat . ',' . $estacion->lng` (conversión por defecto de float a string de PHP; sin `sprintf` ni
  `number_format`).
- Etiquetas: `93`→`bencina 93`, `95`→`bencina 95`, `97`→`bencina 97`, `diesel`→`diésel`, `kerosene`→`kerosene`.

Test de aceptación `tests/Unit/Combustible/RespuestaDeEstacionesTest.php` (literal):

```php
<?php

declare(strict_types=1);

use App\Combustible\BuscadorDeEstaciones;
use App\Combustible\CneAdaptador;
use App\Combustible\RespuestaDeEstaciones;
use Carbon\CarbonImmutable;

function cneResultado(string $combustible): App\Combustible\ResultadoBusqueda
{
    $json = json_decode((string) file_get_contents(__DIR__.'/../../Fixtures/cne/estaciones.json'), true, 512, JSON_THROW_ON_ERROR);

    return BuscadorDeEstaciones::buscar(-33.4378, -70.6505, $combustible, CneAdaptador::desdeRespuesta($json),
        CarbonImmutable::parse('2026-12-06 12:00:00', 'America/Santiago'));
}

it('arma la respuesta con precio, distancia, antigüedad y mapa', function () {
    $t = RespuestaDeEstaciones::texto('95', cneResultado('95'));

    expect($t)->toContain('bencina 95')
        ->toContain('a menos de 5 km')
        ->toContain('1. SHELL')
        ->toContain('Calle Dos 200')
        ->toContain('$1.270')
        ->toContain('1,1 km')
        ->toContain('actualizado hace 3 h')
        ->toContain('2. ARAMCO')
        ->toContain('actualizado hace 52 h')
        ->toContain('3. COPEC')
        ->toContain('$1.290')
        ->toContain('https://www.google.com/maps/search/?api=1&query=-33.4478,-70.6505');

    expect(substr_count($t, 'puede estar desactualizado'))->toBe(1);
});

it('avisa cuando no hay estaciones', function () {
    expect(RespuestaDeEstaciones::texto('kerosene', cneResultado('kerosene')))
        ->toBe('No encontré estaciones con kerosene a menos de 20 km.');
});
```

Verificación:

```bash
bash $S/verificar.sh bolsillo-cne-busqueda 3 --rojo './vendor/bin/pest tests/Unit/Combustible/RespuestaDeEstacionesTest.php'
bash $S/verificar.sh bolsillo-cne-busqueda 3 './vendor/bin/pest tests/Unit/Combustible/RespuestaDeEstacionesTest.php'
```

## Tarea 4 — `CneClient` (HTTP, token fuera de los logs)

- `config/services.php`: agregar `'cne' => ['url' => env('CNE_API_URL', ''), 'token' => env('CNE_API_TOKEN', '')]`
  siguiendo el estilo de `personas_api` (`config/services.php:32-36`).
- `.env.example`: agregar `CNE_API_URL=` y `CNE_API_TOKEN=` (vacíos) con un comentario de una línea.
- `app/Combustible/CneNoDisponible.php`: excepción (`final class … extends RuntimeException`).
- `app/Combustible/CneClient.php`: constructor `(string $url, string $token, int $timeoutSegundos = 20)`;
  `public static function desdeConfig(): self` (exactamente
  `new self((string) config('services.cne.url', ''), (string) config('services.cne.token', ''))`); `public function estaciones(): array` (`list<Estacion>`):
  - si `url` o `token` están vacíos → `CneNoDisponible` con mensaje `CNE no configurada`;
  - la URL debe ser `https://` (si no, `CneNoDisponible`, sin incluir la URL en el mensaje): el host lo fija la config,
    nunca un dato externo;
  - `GET` con `Http::withoutRedirecting()->timeout(...)->acceptJson()->get($url, ['token' => $token])` (sin seguir
    redirecciones: un 3xx es error, para que el servidor no desvíe a `http` ni a otro host);
  - respuesta no exitosa (incluido 3xx), excepción de conexión, o cuerpo que no sea un arreglo con `data` lista
    (`! is_array($json) || ! isset($json['data']) || ! is_array($json['data']) || ! array_is_list($json['data'])`)
    → `CneNoDisponible` con un mensaje que incluya solo el código HTTP, `respuesta inválida` o la clase de la
    excepción, **nunca** la URL con query ni el token. **Prohibido pasar `$previous`** a `CneNoDisponible` (el log
    imprimiría la excepción encadenada con la URL);
  - éxito → `CneAdaptador::desdeRespuesta($json)`.
- **Sentry** (`sentry/sentry-laravel` viene en `composer.json` y guarda migas de cada petición HTTP con su query):
  - `app/Combustible/SentrySinTokenCne.php` con `public static function miga(\Sentry\Breadcrumb $miga): ?\Sentry\Breadcrumb`
    que, para toda miga, devuelve una copia sin la clave `http.query` en su metadata y con cualquier `token=<valor>`
    de `url`/`http.query`/mensaje reemplazado por `token=[redactado]` con la regex `/token=[^&#\s"]*/i` (usar los `with*` inmutables de `Breadcrumb`);
  - `config/sentry.php` **nuevo y mínimo**, solo con `'before_breadcrumb' => [App\Combustible\SentrySinTokenCne::class, 'miga'],`
    (el paquete fusiona su config por clave de primer nivel, y el arreglo `[Clase, 'método']` es compatible con
    `config:cache`). No copies la config completa del paquete. El archivo lleva un docblock que dice que es mínimo a
    propósito (el paquete fusiona la clave `sentry` de primer nivel con `mergeConfigFrom`) y que es una excepción
    explícita a `.ai/rules/configuracion.md:33-34`;
  - test extra (no literal) `tests/Feature/Combustible/SentryConfigFusionadaTest.php` que compruebe
    `config()->has('sentry.dsn')` y `config()->has('sentry.breadcrumbs')` (la fusión con la config de fábrica sigue viva).

Test de aceptación `tests/Feature/Combustible/CneClientTest.php` (literal):

```php
<?php

declare(strict_types=1);

use App\Combustible\CneClient;
use App\Combustible\CneNoDisponible;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;

const CNE_TOKEN_FALSO = 'tkn-prueba-no-real-123';

function cneFixture(): array
{
    return json_decode((string) file_get_contents(base_path('tests/Fixtures/cne/estaciones.json')), true, 512, JSON_THROW_ON_ERROR);
}

it('trae y mapea las estaciones pasando el token en la query', function () {
    Http::fake(['cne.example.test/*' => Http::response(cneFixture(), 200)]);

    $estaciones = (new CneClient('https://cne.example.test/api/v3/combustibles', CNE_TOKEN_FALSO))->estaciones();

    expect($estaciones)->toHaveCount(6);
    Http::assertSent(fn (Request $r) => str_starts_with($r->url(), 'https://cne.example.test/api/v3/combustibles?')
        && (($r->data()['token'] ?? null) === CNE_TOKEN_FALSO || str_contains($r->url(), 'token='.CNE_TOKEN_FALSO)));
});

it('falla sin filtrar el token cuando la API responde error', function () {
    Http::fake(['cne.example.test/*' => Http::response('boom', 500)]);

    try {
        (new CneClient('https://cne.example.test/api/v3/combustibles', CNE_TOKEN_FALSO))->estaciones();
        $this->fail('debió lanzar CneNoDisponible');
    } catch (CneNoDisponible $e) {
        expect($e->getMessage())->toContain('500')
            ->not->toContain(CNE_TOKEN_FALSO)
            ->not->toContain('cne.example.test')
            ->and($e->getPrevious())->toBeNull();
    }
});

it('falla sin filtrar el token ante un error de conexión', function () {
    Http::fake(fn () => throw new Illuminate\Http\Client\ConnectionException('cURL error 6 https://cne.example.test/x?token='.CNE_TOKEN_FALSO));

    try {
        (new CneClient('https://cne.example.test/api/v3/combustibles', CNE_TOKEN_FALSO))->estaciones();
        $this->fail('debió lanzar CneNoDisponible');
    } catch (CneNoDisponible $e) {
        expect($e->getMessage())->not->toContain(CNE_TOKEN_FALSO)
            ->not->toContain('cne.example.test')
            ->toContain('ConnectionException')
            ->and($e->getPrevious())->toBeNull();
    }
});

it('trata un 200 sin data lista como CNE no disponible', function (mixed $cuerpo) {
    Http::fake(['cne.example.test/*' => Http::response($cuerpo, 200)]);

    expect(fn () => (new CneClient('https://cne.example.test/api/v3/combustibles', CNE_TOKEN_FALSO))->estaciones())
        ->toThrow(CneNoDisponible::class);
})->with([
    'objeto sin data' => [['otra' => 1]],
    'data no lista' => [['data' => 'x']],
    'data objeto' => [['data' => ['a' => 1]]],
]);

it('no sigue redirecciones', function () {
    Http::preventStrayRequests();
    Http::fake([
        'cne.example.test/*' => Http::response('', 302, ['Location' => 'https://otro.test/x']),
        'otro.test/*' => Http::response(cneFixture(), 200),
    ]);

    expect(fn () => (new CneClient('https://cne.example.test/api/v3/combustibles', CNE_TOKEN_FALSO))->estaciones())
        ->toThrow(CneNoDisponible::class);
    Http::assertSentCount(1);
    Http::assertNotSent(fn (Request $r) => str_contains($r->url(), 'otro.test'));
});

it('quita el token de las migas de Sentry', function () {
    $miga = new Sentry\Breadcrumb(
        Sentry\Breadcrumb::LEVEL_INFO, Sentry\Breadcrumb::TYPE_HTTP, 'http',
        null,
        ['url' => 'https://cne.example.test/api?token='.CNE_TOKEN_FALSO, 'http.query' => 'token='.CNE_TOKEN_FALSO, 'http.method' => 'GET'],
    );

    $limpia = App\Combustible\SentrySinTokenCne::miga($miga);

    expect($limpia)->not->toBeNull()
        ->and(json_encode([$limpia->getMessage(), $limpia->getMetadata()]))->not->toContain(CNE_TOKEN_FALSO)->not->toContain('prueba-no-real')->toContain('token=[redactado]')
        ->and($limpia->getMetadata())->not->toHaveKey('http.query')
        ->and($limpia->getMetadata()['http.method'])->toBe('GET')
        ->and(config('sentry.before_breadcrumb'))->toBe([App\Combustible\SentrySinTokenCne::class, 'miga']);
});

it('rechaza configuración vacía o sin https', function (string $url, string $token) {
    Http::fake();

    expect(fn () => (new CneClient($url, $token))->estaciones())->toThrow(CneNoDisponible::class);
    Http::assertNothingSent();
})->with([
    'sin url' => ['', CNE_TOKEN_FALSO],
    'sin token' => ['https://cne.example.test/x', ''],
    'http plano' => ['http://cne.example.test/x', CNE_TOKEN_FALSO],
]);

it('lee la configuración de services.cne', function () {
    config(['services.cne.url' => 'https://cne.example.test/api', 'services.cne.token' => CNE_TOKEN_FALSO]);
    Http::fake(['cne.example.test/*' => Http::response(cneFixture(), 200)]);

    expect(CneClient::desdeConfig()->estaciones())->toHaveCount(6);
});
```

Verificación:

```bash
bash $S/verificar.sh bolsillo-cne-busqueda 4 --rojo './vendor/bin/pest tests/Feature/Combustible/CneClientTest.php'
bash $S/verificar.sh bolsillo-cne-busqueda 4 './vendor/bin/pest tests/Feature/Combustible'
bash $S/verificar.sh bolsillo-cne-busqueda 4 'bash -c "grep -qx CNE_API_URL= .env.example && grep -qx CNE_API_TOKEN= .env.example"'
bash $S/verificar.sh bolsillo-cne-busqueda 4 './vendor/bin/pest tests/Feature/EnvExampleCompletoTest.php'
```


## Tarea 5 — Cierre local

```bash
bash $S/verificar.sh bolsillo-cne-busqueda final './vendor/bin/pest tests/Unit tests/Feature/Combustible tests/Feature/EnvExampleCompletoTest.php'
bash $S/verificar.sh bolsillo-cne-busqueda final './vendor/bin/pint --test app/Combustible tests/Unit/Combustible tests/Feature/Combustible config/services.php config/sentry.php'
bash $S/verificar.sh bolsillo-cne-busqueda final 'bash -c "! git log c9ac3fd..HEAD --format=%B%an%ae -- app config tests .env.example | grep -iE \"co-authored-by|generated with|claude|anthropic|minimax|codex|copilot|gemini\""'
bash $S/verificar.sh bolsillo-cne-busqueda final 'bash -c "! git grep -nE \"tkn-[a-z]|sk_live_\" -- app config"'
bash $S/verificar.sh bolsillo-cne-busqueda final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- app config tests .env.example)\""'
```

PHPStan nivel 8 y la suite completa corren en GitHub tras el push del arquitecto.

## Fuera de alcance

- Migraciones, modelos Eloquent, `fuel_stations`, comando de sincronización y `schedule` (plan siguiente).
- WhatsApp (webhook, firma, envío), piloto, invitaciones, `pilot_members`, `usage_events`, Filament, landing Astro:
  zona sensible o planes siguientes.
- El fixture de 30–50 estaciones de la spec §5.3 se arma en el plan de sincronización; aquí basta el fixture mínimo de
  casos borde.
- Llamar a la API real de la CNE. Push, PR o merge. Tocar la spec, `.githooks`, la skill o los hooks.

## Crítica del plan

Ronda 4 (Opus): 3 objeciones de precisión de tests incorporadas (regex de redacción fija, URL fuera del mensaje de
conexión, frontera exacta de 24 h).

Ronda 3 (Opus): 6 objeciones incorporadas (frontera 5,04 km, registros mal formados con E11–E14 y un `7` suelto,
arranque de Feature comprobado en el host, formato de coordenadas fijo, `config/sentry.php` documentado con test de
fusión, nombre del test de radios).

Ronda 2 (Opus): 7 objeciones incorporadas (prueba de redirección sin red y que falla si se sigue el 3xx, rango de
atribución acotado a rutas del constructor, tipo y nombres de `Estacion`, parseo estricto de fechas con `E10`,
Pint sobre `config/sentry.php`, fixture mínimo declarado, `desdeConfig` tipado).

Ronda 1 (Opus, 6-dic): 11 objeciones, todas incorporadas (Sentry, `$previous`, tipo de `precios`, prefijos `cne`,
Pint, rango de atribución, fronteras del radio y de la antigüedad, 200 inválido, `assertSent`, redirecciones,
`EnvExampleCompletoTest`). `develop` existe en el remoto (publicado 6-dic, `77cbe74`). Residual conocido: las
trazas de Sentry de peticiones HTTP no se filtran aquí; el scaffold no fija `traces_sample_rate`, así que no se
envían trazas mientras no se configure (se revisa en el plan de despliegue).

Se sella con `ARQ_CRITICOS=copilot,opus` (reparto, sección «SE LEVANTA LA PAUSA»). Carril no sensible: sin datos
personales ni auth; el único secreto (token CNE) va por config y los tests verifican que no aparezca en errores.

## Datos de cliente: no

PLAN_LISTO
