# Plan: ferias-pagina-catalogo-20261108

Base: `origin/develop` (c99b6b1). El checkout `~/Dev/muni/web-graneros` está 136 commits detrás y con `.githooks/strix-guard.sha256` modificado: trabajar en worktree nuevo desde `origin/develop`. Versiones: PHP ^8.4, Laravel ^13.0, Filament ^5.10, Pest ^4.7, spatie/laravel-csp ^3.28 (`composer.json`). Sin spatie/laravel-data: es sitio Blade, el objeto de vista es una clase PHP final readonly.

## Diagnóstico

1. **Quién sirve /ferias.** `routes/sitio.php:188-190` → `TransparenciaController::ferias()` en `app/Http/Controllers/Sitio/TransparenciaController.php:331-341`, sin caché de página (`withoutMiddleware(CachearPaginaPublica)`). Vista: `vista_del_sitio('ferias')` (`app/Helpers/sitio.php:278-296`). Producción usa `DISENO_SITIO=nuevo` (el HTML en vivo carga `/sitio-nuxt/css/*`), así que se ve `resources/views/nuevo/ferias.blade.php`. El diseño viejo es `resources/views/sitio/ferias.blade.php`.
2. **No consume la API de ferias.** El listado sale de `FormularioEmbebido::query()->visibles()` (`TransparenciaController.php:333-338`; `app/Models/FormularioEmbebido.php:131-134,173-178`), filas cargadas a mano en el panel (`app/Filament/Resources/FormularioEmbebidoResource.php`). `git grep api-ferias` no encuentra nada en el repo. En producción no hay ninguna fila visible: ni `/ferias` ni la portada (`nuevo/portada.blade.php:57-72`) muestran un formulario. Por eso el «Formulario temporal» (`Bn1qSWPiSiHbYQ6pD5TQ`) y «8 de Diciembre 2026», que la API pública sí da como abiertos, no aparecen.
3. **Lo que expone la API** (`GET https://api-ferias.municipalidadgraneros.cl/api/v1/ferias?estado=abierta`, medido el 2026-11-08): `feriaId`, `nombre`, `ubicacion`, `fechaInicio`, `fechaFin` (ISO UTC), `rubros`, `activa`, `abierta`, `estado`, `sinFeria`, `textos` (`{descripcion,…}` o null). También trae `tenantId`, `comunasExcluidas`, `preguntas`, `camposOpcionales` y `tiposProcedencia`, que son configuración interna y no se usan en la vista. **No hay banner** y no hay URL de inscripción. El banner y su `alt` existen solo en `formularios_embebidos.banner/banner_alt` (`FormularioEmbebido.php:74-88`), y así los muestra la portada (`components/formulario-embebido.blade.php:30-39`, `width=1200 height=400`).
4. **Tarjeta pobre.** `nuevo/ferias.blade.php:16-29`: solo título, descripción y un enlace subrayado. No muestra banner, ubicación ni fechas, y usa estilos en línea. La «landing» de referencia (portada de la API, `ferias-api-graneros/resources/views/sitio/portada.blade.php:55-85`) muestra nombre, ubicación, «Del … al …», rubros y «Inscribirme».
5. **El header tapa el contenido.** `public/sitio-nuxt/css/comun.css` (minificado, línea 1): `.header{position:fixed;top:0;z-index:1000}`. `main{padding-top}` solo se define para `max-width:1280px` (100px), `768–1024` (90px) y `≤767` (130px). Sobre 1281px el relleno es 0. Medido con Playwright: a 1440×900 el header ocupa 0–101.75px y el H1 32–83px, así que queda tapado entero. A 390×844 el header ocupa 0–173.9px y el H1 empieza en 162px, tapado 12px. `.pagina` no tiene regla en ninguna hoja: cada página resuelve el despeje con su propia hoja (p. ej. `cosoc.css`: `.cosoc{margin-top:75px}`).
6. **Espacio en blanco.** `comun.css`: `main{min-height:100vh}` y el contenido ocupa 278px (medido), así que hay unos 620px vacíos antes del pie.
7. **CSP** (cabecera en vivo): `img-src 'self' data: blob:`. Los banners del panel salen de `https://www.municipalidadgraneros.cl/storage/…` (mismo origen, ya ocurre en la portada), así que no hace falta cambiar la CSP. La consulta a la API la hace el servidor (no pasa por `connect-src`). El destino del enlace está fijado a `UrlDeFormularioDeFeria::ORIGEN` (`app/Support/FormulariosFerias/UrlDeFormularioDeFeria.php:33`).
8. **Precedente de servicio HTTP** con `Cache::flexible`, timeout y no-cachear-el-fallo: `app/Services/YouTube/CanalDeYouTube.php:78-110`.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita patrón? Sí — Adapter.
- Regla de conveniencia (de `claude-arquitecto.sh patron adapter`): «Conveniente cuando hay llamadas directas a APIs externas (Http::, …) incrustadas en controladores o vistas/componentes y el proyecto NO tiene ya su propia capa HTTP». La consulta al catálogo no tiene capa propia: sin el adaptador quedaría `Http::` en `TransparenciaController::ferias()`, como ya ocurre con `i.ytimg.com` en `TransparenciaController.php:120`. Además hay dos fuentes con interfaces incompatibles (JSON de la API y el modelo `FormularioEmbebido`) que alimentan las dos plantillas (`sitio`, `nuevo`), que hoy están acopladas a `FormularioEmbebido::urlEmbebible()`. `CatalogoDeFerias` adapta las dos fuentes a un único `FeriaAbierta`.
- Enlace: https://refactoring.guru/es/design-patterns/adapter

## Tarea 1 — Catálogo de ferias abiertas (adaptador API + panel)

**Archivos:**
- `config/ferias.php` (nuevo):
  ```php
  return [
      // Vacío = sin API: solo lo publicado en el panel (e2e y emergencias).
      'api_url' => env('FERIAS_API_URL', 'https://api-ferias.municipalidadgraneros.cl'),
      'timeout' => 4,
      'cache' => [60, 300],          // Cache::flexible [fresco, rancio]
      'ultimo_bueno' => 86400,
  ];
  ```
  Agregar `FERIAS_API_URL=https://api-ferias.municipalidadgraneros.cl` a `.env.example`.
- `app/Support/FormulariosFerias/UrlDeFormularioDeFeria.php`: agregar
  ```php
  public const PATRON_ID = '/^[A-Za-z0-9_-]{1,64}$/';
  /** Canónica para un id de feria, o null si el id no cumple PATRON_ID. */
  public static function paraId(string $id): ?string
  /** El id de una URL canónica válida, o null. */
  public static function idDe(?string $url): ?string
  ```
  Reutilizar el regex existente de la línea 98 (moverlo a la constante) para no tener dos reglas.
- `app/Services/Ferias/FeriaAbierta.php` (nuevo), `final readonly class`:
  ```php
  public function __construct(
      public string $id,
      public string $titulo,
      public ?string $descripcion,
      public ?string $ubicacion,
      public ?CarbonImmutable $inicio,   // en America/Santiago
      public ?CarbonImmutable $fin,
      public bool $sinFeria,
      /** @var list<string> */ public array $rubros,
      public string $urlInscripcion,     // conTema(canónica)
      public ?string $banner,            // URL pública o null
      public ?string $bannerAlt,
  ) {}
  public function fechasLegibles(): ?string // «Del lunes 7 de diciembre de 2026 al martes 8 de diciembre de 2026», «El …» si inicio==fin (mismo día), null sin inicio
  ```
  Formato: `->locale('es')->isoFormat('dddd D [de] MMMM [de] YYYY')`.
- `app/Services/Ferias/CatalogoDeFerias.php` (nuevo):
  ```php
  /** @return array{ferias: list<FeriaAbierta>, disponible: bool} */
  public function abiertas(): array
  ```
  Reglas:
  - Si `api_url` está vacía o no empieza con `https://`, no hace petición (con `Log::warning` si no es https) y devuelve solo lo local con `disponible=true`.
  - Petición: `Http::timeout(config('ferias.timeout'))->acceptJson()->get(rtrim(api_url,'/').'/api/v1/ferias', ['estado'=>'abierta','limit'=>50])`, dentro de `Cache::flexible('ferias:catalogo-abierto', config('ferias.cache'), …)`.
  - Si falla (excepción, status ≠ 200 o `data` que no es lista), **no se cachea** y se usa `ferias:catalogo-abierto:ultimo-bueno` (24h). Si tampoco hay último bueno, se usa lo local con `disponible = (lo local no está vacío)`.
  - Adaptación por elemento:
    - Se descarta si `abierta !== true`, si `feriaId` no cumple `PATRON_ID` o si `nombre` no es string no vacío (máx. 150 tras `trim`).
    - `ubicacion`: string `trim` de máx. 150 o null.
    - Fechas: `CarbonImmutable::parse(...)->setTimezone('America/Santiago')`. Si no parsea, null.
    - `descripcion`: `textos.descripcion` ?? `descripcion` (string, máx. 2000 tras `trim`, o null).
    - `rubros`: lista de strings de máx. 80, máx. 20 elementos, si no `[]`.
    - `sinFeria === true`.
    - **Ningún otro campo** pasa.
  - Enriquecimiento local: `FormularioEmbebido::visibles()->get()->filter->esVisible()`, indexado por `UrlDeFormularioDeFeria::idDe($f->url)`. Si coincide el id: `titulo` y `descripcion` locales reemplazan si no están vacíos, y `banner` = `Storage::disk('public')->url($f->banner)` con `bannerAlt` = `banner_alt`.
  - Las filas locales cuyo id **no** viene en la API disponible **no se muestran**: la API decide qué está abierto.
  - Fallback local (API caída o desactivada): cada fila visible se convierte en `FeriaAbierta` con `sinFeria=false`, fechas null y `urlInscripcion = $f->urlEmbebible()`.
  - `urlInscripcion` siempre es `UrlDeFormularioDeFeria::conTema(paraId($id))`.
  - Orden: primero las que tienen `inicio` (ascendente), después las `sinFeria` y las que no tienen fecha, por título.

**Test (escribir primero)**: `tests/Feature/Ferias/CatalogoDeFeriasTest.php`
```php
<?php

use App\Models\FormularioEmbebido;
use App\Services\Ferias\CatalogoDeFerias;
use Carbon\CarbonImmutable;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Storage;

uses(RefreshDatabase::class);

const CATALOGO_FERIAS = 'https://api-ferias.municipalidadgraneros.cl/api/v1/ferias*';

function catalogo(array $ferias): array
{
    return ['data' => $ferias, 'meta' => ['nextCursor' => null]];
}

function feriaDiciembre(array $extra = []): array
{
    return array_merge([
        'feriaId' => 'wtRy7JllD8EOFrES4tRX',
        'nombre' => '8 de Diciembre 2026',
        'ubicacion' => 'La Compañía, Graneros',
        'fechaInicio' => '2026-12-07T15:00:00Z',
        'fechaFin' => '2026-12-08T15:00:00Z',
        'rubros' => [],
        'activa' => true,
        'abierta' => true,
        'estado' => 'abierta',
        'textos' => null,
    ], $extra);
}

function formularioTemporal(): array
{
    return [
        'feriaId' => 'Bn1qSWPiSiHbYQ6pD5TQ',
        'nombre' => 'Formulario temporal',
        'tenantId' => 'municipio-graneros',
        'rubros' => [],
        'tiposProcedencia' => ['Otra Comuna'],
        'activa' => true,
        'abierta' => true,
        'estado' => 'abierta',
        'comunasExcluidas' => ['06106'],
        'preguntas' => [],
        'sinFeria' => true,
        'textos' => null,
    ];
}

beforeEach(function () {
    Cache::flush();
    Http::preventStrayRequests();
    config()->set('ferias.api_url', 'https://api-ferias.municipalidadgraneros.cl');
    $this->travelTo(CarbonImmutable::parse('2026-11-08 12:00', 'America/Santiago'));
});

it('pide el catálogo abierto solo al host configurado', function () {
    Http::fake([CATALOGO_FERIAS => Http::response(catalogo([feriaDiciembre()]))]);

    app(CatalogoDeFerias::class)->abiertas();

    Http::assertSent(fn (Request $r) => str_starts_with($r->url(), 'https://api-ferias.municipalidadgraneros.cl/api/v1/ferias?')
        && $r['estado'] === 'abierta');
    Http::assertSentCount(1);
});

it('adapta una feria con fechas y un formulario sin feria', function () {
    Http::fake([CATALOGO_FERIAS => Http::response(catalogo([formularioTemporal(), feriaDiciembre()]))]);

    $r = app(CatalogoDeFerias::class)->abiertas();

    expect($r['disponible'])->toBeTrue()->and($r['ferias'])->toHaveCount(2);
    [$feria, $temporal] = $r['ferias'];

    expect($feria->id)->toBe('wtRy7JllD8EOFrES4tRX')
        ->and($feria->titulo)->toBe('8 de Diciembre 2026')
        ->and($feria->ubicacion)->toBe('La Compañía, Graneros')
        ->and($feria->sinFeria)->toBeFalse()
        ->and($feria->fechasLegibles())->toBe('Del lunes 7 de diciembre de 2026 al martes 8 de diciembre de 2026')
        ->and($feria->urlInscripcion)->toBe('https://ferias.municipalidadgraneros.cl/inscripcion/wtRy7JllD8EOFrES4tRX?tema=municipal&modo=claro')
        ->and($feria->banner)->toBeNull();

    expect($temporal->titulo)->toBe('Formulario temporal')
        ->and($temporal->sinFeria)->toBeTrue()
        ->and($temporal->fechasLegibles())->toBeNull()
        ->and($temporal->urlInscripcion)->toBe('https://ferias.municipalidadgraneros.cl/inscripcion/Bn1qSWPiSiHbYQ6pD5TQ?tema=municipal&modo=claro');
});

it('descarta lo cerrado, ids inválidos y nombres vacíos', function () {
    Http::fake([CATALOGO_FERIAS => Http::response(catalogo([
        feriaDiciembre(['feriaId' => 'cerrada1', 'abierta' => false]),
        feriaDiciembre(['feriaId' => '../../etc/passwd']),
        feriaDiciembre(['feriaId' => 'sinnombre', 'nombre' => '   ']),
        feriaDiciembre(['feriaId' => 'conhost', 'nombre' => 'Valida']),
    ]))]);

    $ids = array_map(fn ($f) => $f->id, app(CatalogoDeFerias::class)->abiertas()['ferias']);

    expect($ids)->toBe(['conhost']);
});

it('la descripción vigente de textos manda sobre la del espejo', function () {
    Http::fake([CATALOGO_FERIAS => Http::response(catalogo([
        feriaDiciembre(['descripcion' => 'Del espejo', 'textos' => ['descripcion' => 'Vigente', 'requisitos' => [], 'fechasEvento' => null, 'version' => 1]]),
    ]))]);

    expect(app(CatalogoDeFerias::class)->abiertas()['ferias'][0]->descripcion)->toBe('Vigente');
});

it('el panel aporta banner, alt, título y descripción a la feria de la API', function () {
    Storage::fake('public');
    FormularioEmbebido::factory()->create([
        'url' => 'https://ferias.municipalidadgraneros.cl/inscripcion/wtRy7JllD8EOFrES4tRX',
        'titulo' => 'Feria Navideña de La Compañía',
        'descripcion' => 'Puestos de artesanía y comida.',
        'banner' => 'formularios/banner-diciembre.jpg',
        'banner_alt' => 'Puestos con toldos verdes en la plaza de La Compañía',
    ]);
    Http::fake([CATALOGO_FERIAS => Http::response(catalogo([feriaDiciembre()]))]);

    $f = app(CatalogoDeFerias::class)->abiertas()['ferias'][0];

    expect($f->titulo)->toBe('Feria Navideña de La Compañía')
        ->and($f->descripcion)->toBe('Puestos de artesanía y comida.')
        ->and($f->banner)->toBe(Storage::disk('public')->url('formularios/banner-diciembre.jpg'))
        ->and($f->bannerAlt)->toBe('Puestos con toldos verdes en la plaza de La Compañía');
});

it('una fila del panel apagada no enriquece y una fila sin feria abierta en la API no se lista', function () {
    FormularioEmbebido::factory()->despublicado()->create([
        'url' => 'https://ferias.municipalidadgraneros.cl/inscripcion/wtRy7JllD8EOFrES4tRX',
        'titulo' => 'No debe verse',
    ]);
    FormularioEmbebido::factory()->create(['titulo' => 'Solo en el panel']);
    Http::fake([CATALOGO_FERIAS => Http::response(catalogo([feriaDiciembre()]))]);

    $titulos = array_map(fn ($f) => $f->titulo, app(CatalogoDeFerias::class)->abiertas()['ferias']);

    expect($titulos)->toBe(['8 de Diciembre 2026']);
});

it('cachea la respuesta buena: dos visitas, una petición', function () {
    Http::fake([CATALOGO_FERIAS => Http::response(catalogo([feriaDiciembre()]))]);

    app(CatalogoDeFerias::class)->abiertas();
    app(CatalogoDeFerias::class)->abiertas();

    Http::assertSentCount(1);
});

it('no cachea el fallo: la visita siguiente vuelve a preguntar', function () {
    Http::fake([CATALOGO_FERIAS => Http::sequence()
        ->push(['codigo' => 'servicio'], 503)
        ->push(catalogo([feriaDiciembre()]))]);

    expect(app(CatalogoDeFerias::class)->abiertas()['disponible'])->toBeFalse();
    expect(app(CatalogoDeFerias::class)->abiertas()['ferias'])->toHaveCount(1);
});

it('con la API caída usa el último bueno', function () {
    Http::fake([CATALOGO_FERIAS => Http::sequence()
        ->push(catalogo([feriaDiciembre()]))
        ->whenEmpty(fn () => throw new ConnectionException('caída'))]);

    app(CatalogoDeFerias::class)->abiertas();
    Cache::forget('ferias:catalogo-abierto');

    $r = app(CatalogoDeFerias::class)->abiertas();
    expect($r['disponible'])->toBeTrue()->and($r['ferias'][0]->id)->toBe('wtRy7JllD8EOFrES4tRX');
});

it('con la API caída y sin último bueno muestra lo publicado en el panel', function () {
    FormularioEmbebido::factory()->create(['titulo' => 'Feria del panel']);
    Http::fake([CATALOGO_FERIAS => fn () => throw new ConnectionException('caída')]);

    $r = app(CatalogoDeFerias::class)->abiertas();

    expect($r['disponible'])->toBeTrue()
        ->and($r['ferias'][0]->titulo)->toBe('Feria del panel');
});

it('sin API configurada no hace peticiones', function (string $url) {
    config()->set('ferias.api_url', $url);
    Http::fake();

    app(CatalogoDeFerias::class)->abiertas();

    Http::assertNothingSent();
})->with(['vacía' => '', 'no https' => 'http://api-ferias.municipalidadgraneros.cl']);

it('paraId e idDe comparten la regla', function () {
    expect(\App\Support\FormulariosFerias\UrlDeFormularioDeFeria::paraId('Bn1qSWPiSiHbYQ6pD5TQ'))
        ->toBe('https://ferias.municipalidadgraneros.cl/inscripcion/Bn1qSWPiSiHbYQ6pD5TQ')
        ->and(\App\Support\FormulariosFerias\UrlDeFormularioDeFeria::paraId('a/b'))->toBeNull()
        ->and(\App\Support\FormulariosFerias\UrlDeFormularioDeFeria::idDe('https://ferias.municipalidadgraneros.cl/inscripcion/Bn1qSWPiSiHbYQ6pD5TQ'))->toBe('Bn1qSWPiSiHbYQ6pD5TQ')
        ->and(\App\Support\FormulariosFerias\UrlDeFormularioDeFeria::idDe('https://otro.example/inscripcion/x'))->toBeNull();
});
```

**Verificación:**
- `bash $S/verificar.sh ferias-pagina-catalogo-20261108 1 --rojo './vendor/bin/pest tests/Feature/Ferias/CatalogoDeFeriasTest.php'` (rojo antes del código).
- `bash $S/verificar.sh ferias-pagina-catalogo-20261108 1 './vendor/bin/pest tests/Feature/Ferias/CatalogoDeFeriasTest.php tests/Unit && ./vendor/bin/phpstan analyse --memory-limit=2G'`. Esperado: todo verde, PHPStan nivel 8 sin errores.

**Criterios de aceptación:** el servidor solo consulta `config('ferias.api_url')`. El cliente no decide host ni ruta. Ningún campo fuera de la lista blanca llega a `FeriaAbierta`. Un fallo nunca deja en caché una lista vacía.

## Tarea 2 — Página /ferias: tarjetas con banner y header que no tapa

**Archivos:**
- `app/Http/Controllers/Sitio/TransparenciaController.php:331-341`: `ferias(CatalogoDeFerias $catalogo): View`, que pasa `['ferias' => $r['ferias'], 'disponible' => $r['disponible']]`.
- `resources/views/components/tarjeta-feria.blade.php` (nuevo, `@props(['feria', 'primera' => false])`):
  ```blade
  <li class="tarjeta-feria">
    <article class="tarjeta-feria__contenido" aria-labelledby="feria-{{ $feria->id }}">
      @if ($feria->banner)
        <img class="tarjeta-feria__banner" src="{{ $feria->banner }}" alt="{{ $feria->bannerAlt }}"
             width="1200" height="400" decoding="async"
             loading="{{ $primera ? 'eager' : 'lazy' }}" @if($primera) fetchpriority="high" @endif>
      @else
        <div class="tarjeta-feria__banner tarjeta-feria__banner--vacio" aria-hidden="true"></div>
      @endif
      <div class="tarjeta-feria__cuerpo">
        <h2 id="feria-{{ $feria->id }}" class="tarjeta-feria__titulo">{{ $feria->titulo }}</h2>
        @if ($feria->ubicacion)<p class="tarjeta-feria__dato">{{ $feria->ubicacion }}</p>@endif
        @if ($feria->fechasLegibles())
          <p class="tarjeta-feria__dato"><time datetime="{{ $feria->inicio->toDateString() }}">{{ $feria->fechasLegibles() }}</time></p>
        @elseif ($feria->sinFeria)
          <p class="tarjeta-feria__dato">Inscripción abierta, sin fecha de feria asignada.</p>
        @endif
        @if ($feria->descripcion)<p class="tarjeta-feria__descripcion">{{ $feria->descripcion }}</p>@endif
        @if ($feria->rubros !== [])
          <ul class="tarjeta-feria__rubros" aria-label="Rubros">@foreach ($feria->rubros as $rubro)<li>{{ $rubro }}</li>@endforeach</ul>
        @endif
        <a class="tarjeta-feria__boton" href="{{ $feria->urlInscripcion }}" target="_blank" rel="noopener">Inscribirme<span class="visually-hidden"> en {{ $feria->titulo }}</span><span class="visually-hidden"> (se abre en otra pestaña)</span></a>
      </div>
    </article>
  </li>
  ```
  Con `alt=""` sería decorativo: no ocurre, porque el panel exige `banner_alt` cuando hay banner (`FormularioEmbebidoResource.php:129`).
- `resources/views/nuevo/ferias.blade.php`: `@section('estilos')` con `<link rel="stylesheet" href="{{ recurso_del_sitio('sitio-nuxt/css/ferias.css') }}">` (patrón `nuevo/cosoc.blade.php:6-8`) y `<div class="pagina"><div class="ferias">`. Encabezado: H1 «Ferias con inscripción abierta» y bajada. Debajo, `<ul class="ferias__lista">` con `<x-tarjeta-feria :feria="$f" :primera="$loop->first" />`. Si la lista está vacía: con `$disponible` el texto `<p class="sin-contenido">Por ahora no hay inscripciones abiertas.</p>`; si no, `<p class="sin-contenido" role="status">Por ahora no podemos mostrar las ferias. Vuelve a intentarlo en unos minutos.</p>`.
  Al final, un `<script nonce="{{ $cspNonce ?? '' }}">` que mide `document.querySelector('header.header').getBoundingClientRect().height` y fija `--alto-cabecera` en `documentElement`, en `DOMContentLoaded`, `load` y `resize` **solo si cambió el ancho**. No usar ResizeObserver: el topbar móvil se pliega al hacer scroll y reajustar el relleno con scroll provoca CLS.
- `resources/views/sitio/ferias.blade.php`: la misma lista con el mismo componente, conservando el breadcrumb. Cargar `sitio-nuxt/css/ferias.css` con el `<link>` en la sección de estilos del layout viejo, o, si no la tiene, dentro de `contenido`.
- `public/sitio-nuxt/css/ferias.css` (nuevo):
  ```css
  main:has(.ferias){min-height:0;padding-top:var(--alto-cabecera,110px)}
  @media(max-width:1280px){main:has(.ferias){padding-top:var(--alto-cabecera,130px)}}
  @media(max-width:767px){main:has(.ferias){padding-top:var(--alto-cabecera,180px)}}
  html:has(.ferias){scroll-padding-top:calc(var(--alto-cabecera,180px) + 1rem)}
  .ferias{max-width:1200px;margin:0 auto;padding:1.5rem 1rem 3rem}
  .ferias__lista{list-style:none;margin:1.5rem 0 0;padding:0;display:grid;gap:1.5rem;grid-template-columns:repeat(auto-fill,minmax(min(100%,340px),1fr))}
  .tarjeta-feria__contenido{display:flex;flex-direction:column;height:100%;background:#fff;border:1px solid #c9d6d9;border-radius:12px;overflow:hidden}
  .tarjeta-feria__banner{display:block;width:100%;height:auto;aspect-ratio:3/1;object-fit:cover;background:#e6eef0}
  .tarjeta-feria__banner--vacio{background:linear-gradient(135deg,#0d5963,#1a8a96)}
  .tarjeta-feria__cuerpo{display:flex;flex-direction:column;gap:.5rem;padding:1.25rem;flex:1}
  .tarjeta-feria__titulo{color:#0a4952;font-size:1.2rem;font-weight:700;margin:0}
  .tarjeta-feria__dato{color:#3f4a52;font-size:.95rem;margin:0}
  .tarjeta-feria__descripcion{color:#1a1a1a;margin:.25rem 0 0;white-space:pre-line}
  .tarjeta-feria__rubros{display:flex;flex-wrap:wrap;gap:.4rem;list-style:none;margin:.25rem 0 0;padding:0}
  .tarjeta-feria__rubros li{background:#eef4f5;color:#0a4952;border-radius:999px;padding:.2rem .7rem;font-size:.8rem}
  .tarjeta-feria__boton{align-self:flex-start;margin-top:auto;display:inline-flex;align-items:center;min-height:44px;min-width:44px;padding:.65rem 1.25rem;background:#0a4952;color:#fff;border-radius:8px;font-weight:700;text-decoration:none}
  .tarjeta-feria__boton:hover{background:#083d44;text-decoration:underline}
  .tarjeta-feria__boton:focus-visible{outline:3px solid #0a4952;outline-offset:3px}
  @media(prefers-reduced-motion:reduce){.tarjeta-feria *{transition:none!important}}
  ```
  Contraste: #0a4952 sobre #fff ≈ 9,7:1 y #3f4a52 sobre #fff ≈ 9:1. El foco #0a4952 contra el blanco de al lado cumple ≥3:1. El sitio no tiene modo oscuro (`comun.css` fija `body{background:#fff}`), así que no se agrega uno solo para esta página.
- `tests/Feature/Sitio/ListaDeFeriasTest.php` (existente): en `beforeEach` agregar `config()->set('ferias.api_url', '');` para que esos casos ejerciten la vía «solo panel» con la misma semántica de ventana que hoy. Cambio autorizado en ese archivo: en «lista cada feria con un enlace…» reemplazar `->toContain('Inscribirse en Feria de la Chacarería')` por `->toContain('Inscribirme')->toContain('> en Feria de la Chacarería</span>')`. Nada más se toca.

**Test (escribir primero)**: `tests/Feature/Sitio/PaginaDeFeriasTest.php`
```php
<?php

use App\Models\FormularioEmbebido;
use Carbon\CarbonImmutable;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Client\ConnectionException;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;
use Illuminate\Support\Facades\Storage;

uses(RefreshDatabase::class);

dataset('disenos', ['sitio', 'nuevo']);

const API_FERIAS = 'https://api-ferias.municipalidadgraneros.cl/api/v1/ferias*';

function apiCon(array $ferias): void
{
    Http::fake([API_FERIAS => Http::response(['data' => $ferias, 'meta' => ['nextCursor' => null]])]);
}

function diciembre(array $extra = []): array
{
    return array_merge(['feriaId' => 'wtRy7JllD8EOFrES4tRX', 'nombre' => '8 de Diciembre 2026', 'ubicacion' => 'La Compañía, Graneros',
        'fechaInicio' => '2026-12-07T15:00:00Z', 'fechaFin' => '2026-12-08T15:00:00Z', 'rubros' => ['Artesanía'],
        'abierta' => true, 'activa' => true, 'textos' => null], $extra);
}

function temporal(): array
{
    return ['feriaId' => 'Bn1qSWPiSiHbYQ6pD5TQ', 'nombre' => 'Formulario temporal', 'tenantId' => 'municipio-graneros',
        'comunasExcluidas' => ['06106'], 'preguntas' => [], 'abierta' => true, 'activa' => true, 'sinFeria' => true, 'textos' => null];
}

beforeEach(function () {
    Cache::flush();
    Http::preventStrayRequests();
    config()->set('ferias.api_url', 'https://api-ferias.municipalidadgraneros.cl');
    $this->travelTo(CarbonImmutable::parse('2026-11-08 12:00', 'America/Santiago'));
});

it('muestra la feria y el formulario temporal con toda su información', function (string $diseno) {
    config()->set('diseno.plantillas', $diseno);
    apiCon([diciembre(), temporal()]);

    $this->get('/ferias')->assertOk()
        ->assertSee('<h1', false)
        ->assertSeeInOrder(['8 de Diciembre 2026', 'La Compañía, Graneros',
            'Del lunes 7 de diciembre de 2026 al martes 8 de diciembre de 2026', 'Artesanía',
            'Formulario temporal', 'Inscripción abierta, sin fecha de feria asignada.'])
        ->assertSee('href="https://ferias.municipalidadgraneros.cl/inscripcion/Bn1qSWPiSiHbYQ6pD5TQ?tema=municipal&modo=claro"', false)
        ->assertSee('<span class="visually-hidden"> en Formulario temporal</span><span class="visually-hidden"> (se abre en otra pestaña)</span>', false)
        ->assertDontSee('Por ahora no hay inscripciones abiertas.');
})->with('disenos');

it('no imprime configuración interna del catálogo', function (string $diseno) {
    config()->set('diseno.plantillas', $diseno);
    apiCon([temporal()]);

    $this->get('/ferias')->assertOk()
        ->assertDontSee('06106')
        ->assertDontSee('municipio-graneros')
        ->assertDontSee('comunasExcluidas');
})->with('disenos');

it('el banner del panel sale con alt, dimensiones y carga prioritaria en la primera tarjeta', function (string $diseno) {
    config()->set('diseno.plantillas', $diseno);
    Storage::fake('public');
    FormularioEmbebido::factory()->create([
        'url' => 'https://ferias.municipalidadgraneros.cl/inscripcion/wtRy7JllD8EOFrES4tRX',
        'banner' => 'formularios/diciembre.jpg',
        'banner_alt' => 'Toldos verdes en la plaza de La Compañía',
    ]);
    apiCon([diciembre()]);

    $html = (string) $this->get('/ferias')->assertOk()->getContent();

    expect(preg_match('#<img class="tarjeta-feria__banner"[^>]*>#', $html, $img))->toBe(1);
    expect($img[0])
        ->toContain('src="'.e(Storage::disk('public')->url('formularios/diciembre.jpg')).'"')
        ->toContain('alt="Toldos verdes en la plaza de La Compañía"')
        ->toContain('width="1200"')->toContain('height="400"')
        ->toContain('loading="eager"');
})->with('disenos');

it('sin banner deja un bloque decorativo del mismo alto y ninguna imagen', function (string $diseno) {
    config()->set('diseno.plantillas', $diseno);
    apiCon([temporal()]);

    $html = (string) $this->get('/ferias')->assertOk()->getContent();

    expect($html)->toContain('tarjeta-feria__banner--vacio" aria-hidden="true"')
        ->not->toContain('<img class="tarjeta-feria__banner"');
})->with('disenos');

it('escapa lo que viene de la API', function (string $diseno) {
    config()->set('diseno.plantillas', $diseno);
    apiCon([diciembre(['nombre' => '<script>alert(1)</script>'])]);

    $this->get('/ferias')->assertOk()
        ->assertDontSee('<script>alert(1)</script>', false)
        ->assertSee('<script>alert(1)</script>', false);
})->with('disenos');

it('distingue «no hay» de «no se pudo consultar»', function (string $diseno) {
    config()->set('diseno.plantillas', $diseno);
    apiCon([]);
    $this->get('/ferias')->assertOk()->assertSee('Por ahora no hay inscripciones abiertas.');

    Cache::flush();
    Http::fake([API_FERIAS => fn () => throw new ConnectionException('caída')]);
    $this->get('/ferias')->assertOk()
        ->assertSee('Por ahora no podemos mostrar las ferias.')
        ->assertDontSee('Por ahora no hay inscripciones abiertas.');
})->with('disenos');

it('el diseño nuevo carga su hoja y mide la cabecera con el nonce de la página', function () {
    config()->set('diseno.plantillas', 'nuevo');
    apiCon([diciembre()]);

    $html = (string) $this->get('/ferias')->assertOk()->getContent();

    expect($html)->toContain('sitio-nuxt/css/ferias.css')
        ->and(preg_match('#<script nonce="[^"]+">[^<]*--alto-cabecera#', $html))->toBe(1);

    $css = (string) file_get_contents(public_path('sitio-nuxt/css/ferias.css'));
    expect($css)->toContain('main:has(.ferias)')
        ->toContain('min-height:0')
        ->toContain('scroll-padding-top')
        ->toContain('aspect-ratio:3/1')
        ->toMatch('/\.tarjeta-feria__boton:focus-visible\{[^}]*outline:3px solid #0a4952/');
});
```

**Verificación:**
- `bash $S/verificar.sh ferias-pagina-catalogo-20261108 2 --rojo './vendor/bin/pest tests/Feature/Sitio/PaginaDeFeriasTest.php'`
- `bash $S/verificar.sh ferias-pagina-catalogo-20261108 2 './vendor/bin/pest tests/Feature/Sitio tests/Feature/Ferias && ./vendor/bin/phpstan analyse --memory-limit=2G'`. Esperado: verde. `ListaDeFeriasTest` sigue verde con solo los dos cambios autorizados.

**Criterios de aceptación:** las tarjetas muestran banner (o el bloque decorativo), título, ubicación, fechas o «sin fecha», descripción, rubros y el botón «Inscribirme». No se imprime ningún campo interno. La CSP no cambia.

## Tarea 3 — E2E: el header no tapa, sin hueco, accesible

**Archivos:**
- `e2e/playwright.config.ts`: en `webServer.env` agregar `FERIAS_API_URL: ''` para no depender de la red en CI.
- `e2e/tests/sitio-publico-accesibilidad.spec.ts`: agregar `'/ferias'` a `PAGINAS`.
- `e2e/tests/ferias-publica.spec.ts` (nuevo):
```ts
import { expect, test } from '@playwright/test';

const VISTAS = [
  { nombre: 'escritorio', width: 1440, height: 900 },
  { nombre: 'telefono', width: 390, height: 844 },
];

for (const v of VISTAS) {
  test(`/ferias en ${v.nombre}: el H1 y el foco quedan bajo la cabecera fija`, async ({ page }) => {
    await page.setViewportSize({ width: v.width, height: v.height });
    await page.goto('/ferias');

    const cabecera = await page.locator('header.header').boundingBox();
    const h1 = await page.locator('main h1').boundingBox();
    expect(cabecera && h1).toBeTruthy();
    expect(h1!.y).toBeGreaterThanOrEqual(cabecera!.y + cabecera!.height);

    const boton = page.locator('.tarjeta-feria__boton').first();
    if (await boton.count()) {
      await boton.focus();
      const b = await boton.boundingBox();
      const c = await page.locator('header.header').boundingBox();
      expect(b!.y).toBeGreaterThanOrEqual(c!.y + c!.height);
      const outline = await boton.evaluate((el) => getComputedStyle(el).outlineStyle);
      expect(outline).not.toBe('none');
    }
  });

  test(`/ferias en ${v.nombre}: sin hueco antes del pie y sin CLS`, async ({ page }) => {
    await page.setViewportSize({ width: v.width, height: v.height });
    await page.addInitScript(() => {
      (window as any).__cls = 0;
      new PerformanceObserver((l) => {
        for (const e of l.getEntries() as any[]) if (!e.hadRecentInput) (window as any).__cls += e.value;
      }).observe({ type: 'layout-shift', buffered: true });
    });
    await page.goto('/ferias');
    await page.waitForLoadState('load');

    const hueco = await page.evaluate(() => {
      const fin = document.querySelector('.ferias')!.getBoundingClientRect().bottom;
      const pie = document.querySelector('footer')!.getBoundingClientRect().top;
      return pie - fin;
    });
    expect(hueco).toBeLessThan(96);
    expect(await page.evaluate(() => (window as any).__cls)).toBeLessThan(0.1);
    expect(await page.evaluate(() => document.documentElement.scrollWidth <= window.innerWidth)).toBe(true);
  });
}
```

**Verificación:** `bash $S/verificar.sh ferias-pagina-catalogo-20261108 3 'cd e2e && npx playwright test tests/ferias-publica.spec.ts tests/sitio-publico-accesibilidad.spec.ts -g "ferias" && npx tsc --noEmit'`. Esperado: verde en las dos vistas y axe sin violaciones serias en `/ferias`, en claro y en oscuro.

Final: `bash $S/verificar.sh ferias-pagina-catalogo-20261108 final './vendor/bin/pest && ./vendor/bin/phpstan analyse --memory-limit=2G'`, más `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`. Luego verificación en vivo con chrome-devtools: capturas a 1440 y 390, foco con teclado en cada «Inscribirme».

## Fuera de alcance

- Subir banners desde el panel de ferias o desde la API: el banner sigue en `FormularioEmbebido` (web-graneros). Para que el «Formulario temporal» tenga banner, alguien carga en el panel una fila con `https://ferias.municipalidadgraneros.cl/inscripcion/Bn1qSWPiSiHbYQ6pD5TQ`, el banner y su alt. Es dato, no código.
- La portada (`nuevo/portada.blade.php`) y el buscador (`BuscadorController.php:192`) siguen leyendo solo `FormularioEmbebido`.
- Arreglar el relleno de `main` en todo el sitio (`comun.css` sobre 1281px): afecta a páginas que se despejan con su propia hoja. Se corrige solo en `/ferias`.
- Modo oscuro del sitio (no existe en el diseño `nuevo`).
- Cambiar la CSP: no hace falta.

PLAN_LISTO
