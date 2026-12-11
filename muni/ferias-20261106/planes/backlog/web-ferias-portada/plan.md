# P2-13 — Portada y buscador con `CatalogoDeFerias` y `x-tarjeta-feria`

## Diagnóstico
- La portada solo lee `FormularioEmbebido`: `app/Http/Controllers/Sitio/PortadaController.php:63-66` y `:90-121` (`formulariosPorZona`). Las vistas dibujan un `<iframe>` por formulario: `resources/views/nuevo/portada.blade.php:56-57,63-64,67-68,71-72` y `resources/views/sitio/portada.blade.php:177-178,354-355,448-449,562-563`, con `x-formulario-embebido`. Una feria abierta en la API sin fila en el panel no aparece en la portada.
- El buscador también: `app/Http/Controllers/Sitio/BuscadorController.php:65-71` (entrada `FormularioEmbebido` de `DONDE`), `:159`, `:195` y `:200-205`; enlaza al listado, no a la feria.
- `/ferias` ya usa `app/Services/Ferias/CatalogoDeFerias.php:20` (`abiertas()`, con API + `Cache::flexible` `:39`, último bueno `:64,:73` y respaldo local `:216,:247`) y `resources/views/components/tarjeta-feria.blade.php` (con `<h2>` fijo en `:13`).
- Caché: la portada se guarda entera un día (`app/Http/Middleware/CachearPaginaPublica.php:94-97`; `routes/sitio.php:40`, sin `withoutMiddleware`). `/ferias` no se guarda (`routes/sitio.php:188-190`) y `/buscar?q=` tampoco, porque lleva query (`CachearPaginaPublica.php:125-130`). Si la portada mostrara la API sin más, una feria cerrada en el panel seguiría ahí hasta 24 h. El observer solo vacía la caché al guardar modelos locales (`app/Observers/LimpiarCacheDelSitio.php:116-129`).
- Pruebas: `config/ferias.php:5` toma por defecto la URL de producción y `phpunit.xml` no define `FERIAS_API_URL`. Las pruebas de portada y buscador que no simulan HTTP saldrían a la API real.
- Pruebas que hoy esperan un `<iframe>` en la portada: `tests/Feature/Sitio/FormulariosEnElSitioTest.php:115,184` y `tests/Feature/Sitio/FormulariosPorZonaTest.php:267`. El buscador espera el enlace al listado: `tests/Feature/BuscadorDelSitioTest.php:287-294`. `FormulariosPorZonaTest.php:325-340` exige como máximo 1 consulta a `formularios_embebidos`.
- CLS y CSS: `public/sitio-nuxt/css/ferias.css:1-4` aplica `main:has(.ferias){padding-top…}`, así que en la portada **no** se puede usar la clase `.ferias`. Las tarjetas ya fijan `width/height` y `aspect-ratio:3/1`. Hoy la portada usa iframes que se redimensionan con un guion, y eso sí mueve el contenido: las tarjetas renderizadas en el servidor lo eliminan.

## Patrones de diseño (Refactoring Guru)
- ¿Amerita patrón? No: se agrega un método al servicio que ya existe y un comando de vigilancia. Hay una sola fuente con su respaldo, que ya está resuelta, y no hay 3 variantes que pidan Strategy ni Adapter.

## Tarea 1 — `CatalogoDeFerias::paraLaPortada()` (una sola consulta)
Archivo: `app/Services/Ferias/CatalogoDeFerias.php`.
- `public const CLAVE_CACHE = 'ferias:catalogo-abierto';`, y usarla en `:39`.
- Separar `abiertas()` en `abiertasCon(Collection $locales)`. `abiertas()` pasa a ser `return $this->abiertasCon($this->obtenerLocalesVisibles());`. `adaptarListaApi` recibe los locales ya cargados (indexarlos sin volver a consultar) y `adaptarLocales($locales)` usa los mismos. El comportamiento de `abiertas()` no cambia.
- `private function idDeLocal(FormularioEmbebido $f): string` → `UrlDeFormularioDeFeria::idDe($f->url) ?? (string) $f->getKey()`, usado también en `adaptarLocales`.
- Contrato:
  ```php
  /** @return array<string, list<FeriaAbierta>> claves = array_keys(FormularioEmbebido::ZONAS_DE_LA_PORTADA), en ese orden */
  public function paraLaPortada(): array
  ```
- Algoritmo:
  1. Cargar `$locales` una sola vez.
  2. `$ferias = $this->abiertasCon($locales)['ferias']`; indexar por id, una por id (la primera).
  3. Recorrer los locales con `posicion` dentro de las zonas, ordenados por `orden` y luego `id` en PHP. Si su id está en el índice y no se usó, va a su zona.
  4. Las ferias cuyo id no corresponde a **ninguna** fila local visible (solo están en la API) se agregan al final de `FormularioEmbebido::BAJO_EL_CARRUSEL`, en el orden del catálogo.
  5. Una fila local sin zona no sale en la portada. Una fila con zona cuya feria no está abierta en la API no sale.

Test (primero, completo) `tests/Feature/Ferias/FeriasDeLaPortadaTest.php`:
```php
<?php

use App\Models\FormularioEmbebido;
use App\Services\Ferias\CatalogoDeFerias;
use App\Services\Ferias\FeriaAbierta;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Http;

uses(RefreshDatabase::class);

const API_PORTADA = 'https://api-ferias.municipalidadgraneros.cl/api/v1/ferias*';
const URL_FERIAS = 'https://ferias.municipalidadgraneros.cl/inscripcion/';

function feriaApiPortada(string $id, string $nombre, array $extra = []): array
{
    return array_merge(['feriaId' => $id, 'nombre' => $nombre, 'abierta' => true, 'activa' => true,
        'fechaInicio' => '2026-12-07T15:00:00Z', 'fechaFin' => '2026-12-08T15:00:00Z', 'textos' => null], $extra);
}

function titulosPorZona(array $zonas): array
{
    return array_map(fn (array $ferias): array => array_map(fn (FeriaAbierta $f): string => $f->titulo, $ferias), $zonas);
}

function zonasVacias(array $con = []): array
{
    return array_replace(array_fill_keys(array_keys(FormularioEmbebido::ZONAS_DE_LA_PORTADA), []), $con);
}

beforeEach(function () {
    Cache::flush();
    Http::preventStrayRequests();
});

it('sin API: cada formulario visible va en su zona y en su orden; sin zona no sale', function () {
    config()->set('ferias.api_url', '');
    FormularioEmbebido::factory()->enLaPortada(FormularioEmbebido::ANTES_DEL_PIE)->create(['titulo' => 'Feria B', 'orden' => 2]);
    FormularioEmbebido::factory()->enLaPortada(FormularioEmbebido::ANTES_DEL_PIE)->create(['titulo' => 'Feria A', 'orden' => 1]);
    FormularioEmbebido::factory()->enLaPortada(FormularioEmbebido::SOBRE_EL_CARRUSEL)->create(['titulo' => 'Feria C']);
    FormularioEmbebido::factory()->create(['titulo' => 'Feria sin zona']);

    $zonas = app(CatalogoDeFerias::class)->paraLaPortada();

    expect(array_keys($zonas))->toBe(array_keys(FormularioEmbebido::ZONAS_DE_LA_PORTADA))
        ->and(titulosPorZona($zonas))->toBe(zonasVacias([
            FormularioEmbebido::SOBRE_EL_CARRUSEL => ['Feria C'],
            FormularioEmbebido::ANTES_DEL_PIE => ['Feria A', 'Feria B'],
        ]));
});

it('con API: la fila del panel decide la zona; la feria que solo está en la API va bajo el carrusel; la cerrada no sale', function () {
    config()->set('ferias.api_url', 'https://api-ferias.municipalidadgraneros.cl');
    FormularioEmbebido::factory()->enLaPortada(FormularioEmbebido::DESPUES_DE_NOTICIAS)->create([
        'titulo' => 'Título del panel', 'url' => URL_FERIAS.'wtRy7JllD8EOFrES4tRX',
    ]);
    FormularioEmbebido::factory()->enLaPortada(FormularioEmbebido::ANTES_DEL_PIE)->create([
        'titulo' => 'Fila de feria cerrada', 'url' => URL_FERIAS.'cerradaCerradaCerrad',
    ]);
    Http::fake([API_PORTADA => Http::response(['data' => [
        feriaApiPortada('wtRy7JllD8EOFrES4tRX', '8 de Diciembre 2026'),
        feriaApiPortada('Bn1qSWPiSiHbYQ6pD5TQ', 'Feria solo de la API'),
        feriaApiPortada('cerradaCerradaCerrad', 'Feria cerrada', ['abierta' => false]),
    ]])]);

    $zonas = app(CatalogoDeFerias::class)->paraLaPortada();

    expect(titulosPorZona($zonas))->toBe(zonasVacias([
        FormularioEmbebido::BAJO_EL_CARRUSEL => ['Feria solo de la API'],
        FormularioEmbebido::DESPUES_DE_NOTICIAS => ['Título del panel'],
    ]))->and($zonas[FormularioEmbebido::DESPUES_DE_NOTICIAS][0]->fechasLegibles())->not->toBeNull();
});

it('con la API caída y sin último bueno usa las filas del panel en su zona', function () {
    config()->set('ferias.api_url', 'https://api-ferias.municipalidadgraneros.cl');
    Http::fake([API_PORTADA => fn () => throw new ConnectionException('caída')]);
    FormularioEmbebido::factory()->enLaPortada(FormularioEmbebido::BAJO_EL_CARRUSEL)->create(['titulo' => 'Feria local']);

    expect(titulosPorZona(app(CatalogoDeFerias::class)->paraLaPortada()))
        ->toBe(zonasVacias([FormularioEmbebido::BAJO_EL_CARRUSEL => ['Feria local']]));
});

it('pregunta por los formularios una sola vez', function (string $api) {
    config()->set('ferias.api_url', $api);
    Http::fake([API_PORTADA => Http::response(['data' => []])]);
    FormularioEmbebido::factory()->enLaPortada()->count(3)->create();

    DB::enableQueryLog();
    app(CatalogoDeFerias::class)->paraLaPortada();
    $consultas = array_filter(DB::getQueryLog(), fn (array $c): bool => str_contains($c['query'], 'formularios_embebidos'));
    DB::disableQueryLog();

    expect(count($consultas))->toBe(1);
})->with(['sin API' => '', 'con API' => 'https://api-ferias.municipalidadgraneros.cl']);
```
Variable para los comandos: `P='docker compose -f docker-compose.worktree.yml exec -T -e DB_DATABASE=sistema_wt_test app php -d memory_limit=1G ./vendor/bin/pest'`.

Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-portada 1 --rojo 'docker compose -f docker-compose.worktree.yml exec -T -e DB_DATABASE=sistema_wt_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Ferias/FeriasDeLaPortadaTest.php'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-portada 1 'docker compose -f docker-compose.worktree.yml exec -T -e DB_DATABASE=sistema_wt_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Ferias/FeriasDeLaPortadaTest.php tests/Feature/Ferias/CatalogoDeFeriasTest.php tests/Feature/Sitio/PaginaDeFeriasTest.php'`

## Tarea 2 — Portada con tarjetas, CSS en `<head>` y caché vigilada
- `phpunit.xml`: `<env name="FERIAS_API_URL" value="" force="true"/>`, para que las pruebas usen el modo local por defecto. Las que usan API ya llaman a `config()->set` explícitamente.
- `PortadaController`: borrar `formulariosPorZona()`. Inyectar `CatalogoDeFerias $catalogo` en `index`. Pasar `'ferias_por_zona' => $zonas = $catalogo->paraLaPortada()` y `'hay_ferias_en_portada' => collect($zonas)->flatten()->isNotEmpty()`.
- Componente nuevo `resources/views/components/ferias-de-la-portada.blade.php` (`@props(['ferias'])`): si `$ferias === []` no imprime nada. Si hay ferias, `<div class="ferias-portada"><ul class="ferias__lista" aria-label="Ferias con inscripción abierta">@foreach ($ferias as $feria)<x-tarjeta-feria :feria="$feria" />@endforeach</ul></div>`. Con `primera` en `false` (lazy): el LCP de la portada sigue siendo el hero.
- En las dos portadas, cambiar cada `@foreach (… as $formulario) <x-formulario-embebido …/>` por `<x-ferias-de-la-portada :ferias="$ferias_por_zona[\App\Models\FormularioEmbebido::ZONA]" />` en las mismas 4 posiciones.
- CSS: `nuevo/portada.blade.php`, dentro de `@section('estilos')`, y `sitio/portada.blade.php`, con `@push('cabecera')` (`sitio/layout.blade.php:32`). En ambos, `@if ($hay_ferias_en_portada)<link rel="stylesheet" href="{{ recurso_del_sitio('sitio-nuxt/css/ferias.css') }}">@endif`.
- En `public/sitio-nuxt/css/ferias.css` agregar `.ferias-portada{max-width:1200px;margin:2rem auto;padding:0 1rem}` y `.ferias-portada .ferias__lista{margin-top:0}`. **No** usar `.ferias` en la portada.
- Comando `app/Console/Commands/VigilarCatalogoDeFerias.php` (`ferias:vigilar-catalogo`):
  1. Si `config('ferias.api_url')` está vacío, termina con éxito sin hacer nada.
  2. `Cache::forget(CatalogoDeFerias::CLAVE_CACHE)`; `$ferias = $catalogo->abiertas()['ferias']`.
  3. `$firma = sha1(json_encode(array_map(fn (FeriaAbierta $f) => [$f->id, $f->titulo, $f->descripcion, $f->ubicacion, $f->inicio?->toIso8601String(), $f->fin?->toIso8601String(), $f->sinFeria, $f->rubros, $f->urlInscripcion, $f->banner, $f->bannerAlt], $ferias)))`.
  4. Si `Cache::get('ferias:firma-portada') !== $firma`: `Cache::tags([CachearPaginaPublica::ETIQUETA])->flush()`, `Cache::forever('ferias:firma-portada', $firma)` y escribir `El catálogo de ferias cambió: se limpió la caché de páginas.`.
  5. Programarlo en `routes/console.php`: `Schedule::command('ferias:vigilar-catalogo')->everyFiveMinutes()->withoutOverlapping();`.
- Actualizar pruebas (autorizado): `FormulariosEnElSitioTest.php:115,184` y `FormulariosPorZonaTest.php:267` cambian `'<iframe'` por `'class="tarjeta-feria"'`. Las demás de `FormulariosPorZonaTest` quedan igual.

Test (primero, completo) `tests/Feature/Sitio/FeriasEnLaPortadaTest.php`:
```php
<?php

use App\Http\Middleware\CachearPaginaPublica;
use App\Models\FormularioEmbebido;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Storage;

uses(RefreshDatabase::class);

const API_FERIAS_PORTADA = 'https://api-ferias.municipalidadgraneros.cl/api/v1/ferias*';

function feriaDeLaApi(string $id, string $nombre): array
{
    return ['feriaId' => $id, 'nombre' => $nombre, 'abierta' => true, 'activa' => true, 'rubros' => ['Artesanía'],
        'fechaInicio' => '2026-12-07T15:00:00Z', 'fechaFin' => '2026-12-08T15:00:00Z', 'textos' => null];
}

beforeEach(function () {
    Cache::flush();
    Cache::tags([CachearPaginaPublica::ETIQUETA])->flush();
    Http::preventStrayRequests();
});

it('la portada muestra la feria de la API con la misma tarjeta que /ferias, sin iframe y con el CSS en la cabecera', function (string $diseno) {
    config()->set('diseno.plantillas', $diseno);
    config()->set('ferias.api_url', 'https://api-ferias.municipalidadgraneros.cl');
    Http::fake([API_FERIAS_PORTADA => Http::response(['data' => [feriaDeLaApi('Bn1qSWPiSiHbYQ6pD5TQ', 'Feria solo de la API')]])]);

    $html = $this->get(route('sitio.portada'))->assertOk()->getContent();

    expect($html)->toContain('class="tarjeta-feria"')
        ->and($html)->toContain('Feria solo de la API')
        ->and($html)->toContain('Del lunes 7 de diciembre de 2026 al martes 8 de diciembre de 2026')
        ->and($html)->toContain('Inscribirme<span class="visually-hidden"> en Feria solo de la API</span>')
        ->and($html)->toContain('aria-label="Ferias con inscripción abierta"')
        ->and($html)->not->toContain('<iframe')
        ->and($html)->not->toMatch('/class="[^"]*\bferias\b(?!__|-)[^"]*"/');
    expect(strpos($html, 'sitio-nuxt/css/ferias.css'))->toBeGreaterThan(0)->toBeLessThan(strpos($html, '</head>'));
})->with(['sitio', 'nuevo']);

it('el banner de la tarjeta en la portada no compite con el hero: carga diferida y con medidas', function () {
    Storage::fake('public');
    FormularioEmbebido::factory()->enLaPortada()->create(['titulo' => 'Feria con banner', 'banner' => 'ferias/banner.jpg', 'banner_alt' => 'Puestos de la feria']);

    $html = $this->get(route('sitio.portada'))->assertOk()->getContent();

    expect($html)->toMatch('/<img class="tarjeta-feria__banner"[^>]*width="1200" height="400"[^>]*loading="lazy"/')
        ->and($html)->not->toMatch('/<img class="tarjeta-feria__banner"[^>]*fetchpriority="high"/');
});

it('sin ferias no hay tarjetas ni CSS extra', function (string $diseno) {
    config()->set('diseno.plantillas', $diseno);
    $html = $this->get(route('sitio.portada'))->assertOk()->getContent();
    expect($html)->not->toContain('tarjeta-feria')->and($html)->not->toContain('ferias.css');
})->with(['sitio', 'nuevo']);

it('cuando el catálogo de la API cambia, el vigilante limpia la portada guardada; si no cambia, no', function () {
    config()->set('ferias.api_url', 'https://api-ferias.municipalidadgraneros.cl');
    $uno = ['data' => [feriaDeLaApi('Bn1qSWPiSiHbYQ6pD5TQ', 'Feria de noviembre')]];
    $dos = ['data' => [feriaDeLaApi('Bn1qSWPiSiHbYQ6pD5TQ', 'Feria de noviembre'), feriaDeLaApi('wtRy7JllD8EOFrES4tRX', 'Feria de diciembre')]];
    Http::fake([API_FERIAS_PORTADA => Http::sequence()->push($uno)->push($uno)->push($dos)->whenEmpty(Http::response($dos))]);

    $this->get('/')->assertOk()->assertSee('Feria de noviembre');
    $this->get('/')->assertHeader('X-Cache', 'servida');

    $this->artisan('ferias:vigilar-catalogo')->assertSuccessful();     // primera firma: limpia
    $this->get('/')->assertHeader('X-Cache', 'generada');
    $this->get('/')->assertHeader('X-Cache', 'servida')->assertDontSee('Feria de diciembre');

    $this->artisan('ferias:vigilar-catalogo')->assertSuccessful();     // cambió: limpia
    $this->get('/')->assertHeader('X-Cache', 'generada')->assertSee('Feria de diciembre');

    $this->artisan('ferias:vigilar-catalogo')->assertSuccessful();     // igual: no limpia
    $this->get('/')->assertHeader('X-Cache', 'servida');
});

it('sin API configurada el vigilante no pregunta nada', function () {
    config()->set('ferias.api_url', '');
    Http::fake();
    $this->artisan('ferias:vigilar-catalogo')->assertSuccessful();
    Http::assertNothingSent();
});

it('el vigilante está programado cada cinco minutos', function () {
    $evento = collect(app(\Illuminate\Console\Scheduling\Schedule::class)->events())
        ->first(fn ($e) => str_contains($e->command ?? '', 'ferias:vigilar-catalogo'));
    expect($evento)->not->toBeNull()->and($evento->expression)->toBe('*/5 * * * *');
});
```
Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-portada 2 --rojo 'docker compose -f docker-compose.worktree.yml exec -T -e DB_DATABASE=sistema_wt_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Sitio/FeriasEnLaPortadaTest.php'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-portada 2 'docker compose -f docker-compose.worktree.yml exec -T -e DB_DATABASE=sistema_wt_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Sitio/FeriasEnLaPortadaTest.php tests/Feature/Sitio/FormulariosPorZonaTest.php tests/Feature/Sitio/FormulariosEnElSitioTest.php tests/Feature/Sitio/PaginaDeFeriasTest.php'`

## Tarea 3 — Buscador con el catálogo y las mismas tarjetas
- `tarjeta-feria.blade.php`: nueva prop `nivel` (por defecto 2; solo se aceptan 2 o 3, cualquier otro valor da 2), con `@php $h = in_array((int) $nivel, [2, 3], true) ? 'h'.(int) $nivel : 'h2'; @endphp` y `<{{ $h }} id=… class="tarjeta-feria__titulo">…</{{ $h }}>`. `/ferias` y la portada no cambian.
- `BuscadorController`: quitar `FormularioEmbebido` de `DONDE` (`:65-71`), la variable `$esFormulario` y sus dos ramas (`:159,:195,:200-205`), y el `use`.
  - `__invoke(Request $peticion, CatalogoDeFerias $catalogo)`: `$ferias = mb_strlen($buscado) >= self::MINIMO ? $this->ferias($catalogo, $buscado) : [];`. Pasar `'ferias' => $ferias` y `'total' => …sum… + count($ferias)`.
  - `private function ferias(CatalogoDeFerias $catalogo, string $buscado): array`: normalizar con `Str::lower(Str::ascii($x))`. Coinciden título, descripción, ubicación o algún rubro. Ordenar con el mismo criterio por título (0 a 3) y quedarse con `self::TOPE`.
- Las dos vistas `buscar` (`nuevo` y `sitio`), después del `@foreach ($resultados …)` y dentro del `@else`: `@if ($ferias !== [])<section class="buscar__seccion" aria-labelledby="buscar-ferias"><h2 id="buscar-ferias" class="buscar__seccion-titulo">Ferias</h2><ul class="ferias__lista">@foreach ($ferias as $feria)<x-tarjeta-feria :feria="$feria" nivel="3" />@endforeach</ul></section>@endif`. En `@section('estilos')`, el link a `ferias.css` solo si `$ferias !== []`, con el mismo helper que ya usa cada vista.
- Actualizar `tests/Feature/BuscadorDelSitioTest.php:287-294` (autorizado): reemplazar `assertSee(route('sitio.ferias'), false)` por `->assertSee('class="tarjeta-feria"', false)->assertSee('Inscribirme')`. El nombre del `it` pasa a «encuentra una feria abierta y muestra su tarjeta».

Test (primero, completo) `tests/Feature/Sitio/BuscadorDeFeriasTest.php`:
```php
<?php

use App\Models\FormularioEmbebido;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;

uses(RefreshDatabase::class);

const API_FERIAS_BUSCADOR = 'https://api-ferias.municipalidadgraneros.cl/api/v1/ferias*';

beforeEach(function () {
    Cache::flush();
    Http::preventStrayRequests();
    config()->set('ferias.api_url', 'https://api-ferias.municipalidadgraneros.cl');
    Http::fake([API_FERIAS_BUSCADOR => Http::response(['data' => [
        ['feriaId' => 'Bn1qSWPiSiHbYQ6pD5TQ', 'nombre' => 'Feria de la Chacarería', 'abierta' => true, 'activa' => true, 'rubros' => ['Hortalizas'], 'textos' => null],
        ['feriaId' => 'wtRy7JllD8EOFrES4tRX', 'nombre' => 'Feria Navideña', 'abierta' => true, 'activa' => true, 'textos' => null],
        ['feriaId' => 'cerradaCerradaCerrad', 'nombre' => 'Feria Cerrada', 'abierta' => false, 'activa' => true, 'textos' => null],
    ]])]);
});

it('encuentra una feria que solo está en la API, sin importar acentos, y la muestra con su tarjeta', function (string $diseno) {
    config()->set('diseno.plantillas', $diseno);
    $html = $this->get('/buscar?q=chacareria')->assertOk()->getContent();

    expect($html)->toContain('Feria de la Chacarería')
        ->and($html)->toContain('class="tarjeta-feria"')
        ->and($html)->toMatch('/<h2 id="buscar-ferias"[^>]*>Ferias<\/h2>/')
        ->and($html)->toMatch('/<h3 id="feria-Bn1qSWPiSiHbYQ6pD5TQ"/')
        ->and($html)->toContain('Inscribirme')
        ->and($html)->toContain('sitio-nuxt/css/ferias.css')
        ->and($html)->not->toContain('Feria Navideña');
})->with(['sitio', 'nuevo']);

it('encuentra por rubro', function () {
    $this->get('/buscar?q=hortalizas')->assertOk()->assertSee('Feria de la Chacarería');
});

it('no ofrece la feria cerrada en la API aunque tenga fila en el panel', function () {
    FormularioEmbebido::factory()->create(['titulo' => 'Feria Cerrada', 'url' => 'https://ferias.municipalidadgraneros.cl/inscripcion/cerradaCerradaCerrad']);
    $this->get('/buscar?q=Cerrada')->assertOk()->assertDontSee('Feria Cerrada')->assertDontSee('tarjeta-feria', false);
});

it('cuenta las ferias en el total de resultados', function () {
    $this->get('/buscar?q=Navideña')->assertOk()->assertSee('1 resultado para');
});

it('con menos de tres letras no le pregunta a la API', function () {
    $this->get('/buscar?q=fe')->assertOk();
    Http::assertNothingSent();
});
```
Verificación:
- Rojo: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-portada 3 --rojo 'docker compose -f docker-compose.worktree.yml exec -T -e DB_DATABASE=sistema_wt_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Sitio/BuscadorDeFeriasTest.php'`
- Verde: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-portada 3 'docker compose -f docker-compose.worktree.yml exec -T -e DB_DATABASE=sistema_wt_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Sitio/BuscadorDeFeriasTest.php tests/Feature/BuscadorDelSitioTest.php tests/Feature/Sitio/PaginaDeFeriasTest.php'`
- Final:
  - Suite completa y Pint: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-portada final 'docker compose -f docker-compose.worktree.yml exec -T -e DB_DATABASE=sistema_wt_test app sh -c "php -d memory_limit=1G ./vendor/bin/pest && ./vendor/bin/pint --test"'`
  - e2e con la app levantada: agregar `e2e/tests/portada-ferias.spec.ts` (encaja en `testMatch` `(portada|…)-.*`). En 1440×900 y 390×844: CLS < 0.1 en `/` (con el mismo `PerformanceObserver` que `ferias-publica.spec.ts:30-36`), `scrollWidth <= innerWidth`, y si existe `.ferias-portada`, `AxeBuilder({ page }).include('.ferias-portada').withTags(['wcag2a','wcag2aa','wcag21aa','wcag22aa'])` sin violaciones, y foco visible en `.tarjeta-feria__boton` (outline distinto de `none`). Comando: `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-portada final 'cd e2e && npx playwright test tests/portada-ferias.spec.ts tests/ferias-publica.spec.ts'`. Si el stack no está levantado, dejar anotado en `verificacion.txt` el impedimento concreto.

Criterios: la portada y el buscador usan el mismo `CatalogoDeFerias` y `x-tarjeta-feria`; sin iframes en la portada; como máximo 1 consulta a `formularios_embebidos`; con la API configurada, la portada guardada se actualiza en 5 minutos o menos cuando cambia el catálogo; las páginas `/ferias` y las fichas con formularios embebidos (`SeccionMunicipal`, noticias, transparencia) no cambian.

## Fuera de alcance
- Banner de la feria desde el panel de ventas o desde la API (la otra parte de P2-13).
- Barrido WCAG completo de `/ferias` en modo oscuro.
- Retirar `x-formulario-embebido` de las fichas y noticias.
- Cambiar el campo `posicion` o el recurso Filament de formularios.
- Webhook de la API para invalidar la caché (lo cubre el vigilante).

PLAN_LISTO
