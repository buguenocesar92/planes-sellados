# Plan web-ferias-panel — Ferias desde la API al panel, página interna con formulario incrustado

Base: `origin/develop` (7074629). Worktree nuevo desde `develop`, rama `feature/claude-ferias-panel-<fecha>`.
Entorno de pruebas: si `docker-compose.worktree.yml` no levanta (exige DB_PASSWORD del stack principal), usar el mismo entorno temporal del slug `web-ferias-portada`: copiar `/tmp/wfp-pest.sh` a `/tmp/wfp-panel-pest.sh` cambiando SOLO la línea `cd` al worktree nuevo (imagen `wfp-test-php`, MariaDB `wfp-test-db` y Redis `wfp-test-redis` en la red `wfp-test-net`). En adelante, `PEST` = `bash /tmp/wfp-panel-pest.sh vendor/bin/pest`.

## Diagnóstico

- `app/Services/Ferias/CatalogoDeFerias.php:74-138`: el sitio público llama a la API **en cada petición** a `/ferias`, a la portada y al buscador (con `Cache::flexible` y un respaldo «último bueno»). El panel no ve lo que trae la API: solo se pueden enriquecer filas creadas a mano (`:231-243`).
- `resources/views/components/tarjeta-feria.blade.php:25`: «Inscribirme» lleva a `$feria->urlInscripcion` con `target="_blank"`. Se sale del sitio, que es justo lo que César no quiere. Lo mismo dicen los textos en `resources/views/nuevo/ferias.blade.php:15` y `resources/views/sitio/ferias.blade.php:22` («se abre en otra pestaña»).
- `routes/sitio.php:188-190`: solo existe `/ferias`, fuera de la caché de páginas. No hay ruta por feria.
- `app/Http/Controllers/Sitio/TransparenciaController.php:328-336`: `ferias()` no tiene interruptor: siempre responde 200.
- No existe una configuración general del sitio. `app/Models/ConfiguracionAccesibilidad.php:17-57` es de accesibilidad y `app/Models/ContactoDelSitio.php` es de contacto: ninguna de las dos sirve para un interruptor de página. Se necesita un almacén clave-valor mínimo con el mismo patrón (`PREDETERMINADOS` + `todos()` + `once`).
- El enlace a ferias aparece en varios lugares:
  - Menú: es la fila de `menu_items` sembrada por `database/migrations/2026_11_02_000001_agregar_ferias_al_menu.php:56-69`, servida por `app/View/Composers/NavegacionComposer.php:41-43` (principal y pie, cacheados con la etiqueta `navegacion`).
  - Sitemap: `app/Http/Controllers/Sitio/BuscadoresController.php:35`.
  - Buscador: `app/Http/Controllers/Sitio/BuscadorController.php:113-125`.
  - Portada: `app/Http/Controllers/Sitio/PortadaController.php:65`.
- `app/Models/FormularioEmbebido.php:131-135` (`scopeVisibles`) y `:173-178` (`esVisible`) no conocen el estado en la API. La tabla (`database/migrations/2026_10_26_171515_create_formularios_embebidos_table.php:25-61`) no tiene `slug` ni `feria_id`.
- **Bug latente** en `app/Models/Concerns/TieneDireccionConNombre.php:30` y `:55`: `static::query()` deja fuera las filas borradas en papelera (SoftDeletes). `Noticia` y `Video` usan SoftDeletes, así que un slug que coincide con el de una noticia o video en papelera choca con el índice único. Al reutilizar el trait hay que arreglarlo.
- `tests/Feature/FormulariosEmbebidosPanelTest.php:198` monta la página de edición con `getKey()`. Por eso `FormularioEmbebido` debe seguir usando `id` como clave de ruta en Filament, y la ruta pública usa `{feria:slug}` explícito.
- `resources/views/components/formulario-embebido.blade.php`:
  - `:27-38` imprime su propio H2, banner y descripción. En la página interna se duplicarían con el H1, así que hace falta un modo sin encabezado.
  - `:50` el iframe va `loading="lazy"`. En la página interna es el contenido principal y debe cargar de inmediato.
- CSP: `app/Support/Csp/PoliticaBase.php:55` y `:100` ya incluyen `UrlDeFormularioDeFeria::ORIGEN` en `frame-src`. Verificado, no hay que tocarlo (solo se agrega un test).
- Caché:
  - `app/Http/Middleware/CachearPaginaPublica.php:~89` guarda solo respuestas 200, así que un 404 no queda guardado.
  - `app/Observers/LimpiarCacheDelSitio.php:66-104` vacía `paginas-publicas` y `navegacion`. Hay que agregar ahí el modelo nuevo; `tests/Unit/CacheDelSitioCubreSusModelosTest.php` lo exige.
- `app/Console/Commands/VigilarCatalogoDeFerias.php:30` termina sin hacer nada si `FERIAS_API_URL` está vacía (así está hoy en producción). Por eso hoy la portada cacheada puede seguir mostrando una feria vencida hasta 24 h. Está programado en `routes/console.php:69`.
- Meta/OG: `resources/views/nuevo/base.blade.php:16` y `resources/views/sitio/layout.blade.php:15` no tienen `og:description` ni `og:image`. `resources/views/sitio/noticia.blade.php:36` define `@section('imagen')`, pero ninguna plantilla la usa.
- Foco bajo la cabecera fija: `public/sitio-nuxt/css/ferias.css:1-4` (`main:has(.ferias)` + `scroll-padding-top`) y el script que mide la cabecera en `resources/views/nuevo/ferias.blade.php:33-53`. Se reutilizan en la página interna, con el script pasado a un parcial.

## Patrones de diseño (Refactoring Guru)

- ¿Amerita patrón? No: hay una sola fuente externa (la API de ferias) y un solo destino (filas de `FormularioEmbebido`). Pasar el JSON a datos locales es una función privada de normalización dentro de un servicio de sincronización. Envolverla en un Adapter, o agregar una Strategy de fuentes, sumaría clases sin una segunda implementación que las justifique.
- Patrón: ninguno. Se descartó Adapter (https://refactoring.guru/es/design-patterns/adapter).
- Regla de conveniencia: se introduce Adapter o Strategy solo cuando aparezca una segunda fuente de ferias (otra API, un CSV), no antes.

## Decisiones

1. **Dónde vive el interruptor global:** en un modelo nuevo `AjusteDelSitio` (tabla `ajustes_del_sitio`, `clave` única + `valor`), con `PREDETERMINADOS = ['pagina_de_ferias_activa' => '0']` y `AjusteDelSitio::paginaDeFeriasActiva(): bool` (con `once`, que se vacía al guardar, como `ContactoDelSitio`). Se agrega a `LimpiarCacheDelSitio::MODELOS_DEL_SITIO`. En la interfaz es una acción de cabecera en el listado de «Ferias» del panel.
2. **La API alimenta el panel, no el sitio.** `CatalogoDeFerias::sincronizar()` hace lo siguiente:
   - Lee la API: host solo desde `config('ferias.api_url')`, solo `https`, sin seguir redirecciones, ruta fija `/api/v1/ferias?estado=abierta&limit=50`, timeout de 4 s.
   - Normaliza solo los campos de la lista blanca (feriaId, nombre, fechas, ubicación, sinFeria, rubros, descripción, abierta), así que no se guarda PII.
   - Hace upsert por `feria_id`. Una feria nueva entra con `activo=false`, `titulo` = nombre, `titulo_iframe` = «Formulario de inscripción: {nombre}» y `url = UrlDeFormularioDeFeria::paraId($id)`. En una fila existente solo actualiza `datos_api`, `abierta_en_api` y `url`: nunca pisa lo que se editó en el panel.
   - Las filas vinculadas que ya no vienen pasan a `abierta_en_api=false`.
   - Una fila en papelera con ese `feria_id` no se recrea (se borró a propósito).
   - Guarda solo si `isDirty()`, para no vaciar la caché sin motivo.
   - Si falla, no toca la base: el panel y el sitio siguen con el último estado bueno, y la fecha de la última lectura buena queda en `Cache::forever('ferias:sincronizada-en')`.
3. **El sitio lee solo de la base.** `abiertas()` y `paraLaPortada()` consultan filas visibles: `activo`, dentro de la ventana, URL válida y, si tienen `feria_id`, `abierta_en_api`. Si el interruptor global está apagado devuelven vacío, y así el buscador y la portada se apagan solos. Se eliminan del camino de la petición `Cache::flexible`, el «último bueno» y el `Http::`.
4. **Feria cerrada en la API:** deja de mostrarse (pregunta 2, por defecto). Motivo: un iframe con la inscripción cerrada es un formulario muerto, y así `/ferias`, la portada y el buscador se comportan igual. Las filas manuales (sin `feria_id`) siguen funcionando como hoy.
5. **Título y descripción:**
   - `titulo` sigue siendo obligatorio. Se rellena con el nombre de la API al crear la fila y se puede editar.
   - `descripcion` local queda opcional: si está vacía, se usa la de la API (`descripcionEfectiva()`).
6. **Slug:** se reutiliza el trait `TieneDireccionConNombre`, corrigiendo que ignore la papelera. El modelo sobrescribe `getRouteKeyName(): 'id'`, así que el panel no cambia. La ruta pública es `/ferias/{feria:slug}`. El slug se puede editar en el panel, con validación de formato y unicidad que también cuenta la papelera.
7. **Caché de páginas:** `/ferias` y `/ferias/{slug}` quedan fuera de la caché de páginas (por las ventanas de fechas). El comando `ferias:sincronizar` (reemplaza a `ferias:vigilar-catalogo`, cada 5 min) calcula una firma del conjunto visible y vacía `paginas-publicas` si cambió. Así la portada y el sitemap no muestran ferias vencidas.

## Tarea 1 — Interruptor global «Página de ferias activa»

Archivos:
- `database/migrations/2026_11_08_000001_crear_ajustes_del_sitio.php`: `id`, `clave` string(80) única, `valor` text nullable, timestamps.
- `app/Models/AjusteDelSitio.php`: `$fillable = ['clave','valor']`, `PREDETERMINADOS`, `todos()` con `once()`, `booted()` que hace `Once::flush()` en saved/deleted, `paginaDeFeriasActiva(): bool` (`todos()['pagina_de_ferias_activa'] === '1'`), `fijarPaginaDeFerias(bool $activa): void` (`updateOrCreate`).
- `app/Observers/LimpiarCacheDelSitio.php`: agregar `AjusteDelSitio::class` a `MODELOS_DEL_SITIO`, con un comentario.
- Revisar dónde se registra el observer. Si se registra recorriendo `MODELOS_DEL_SITIO`, no hay que hacer nada más.
- `app/Filament/Resources/FormularioEmbebidoResource/Pages/ListFormularioEmbebidos.php`:
  - Acción de cabecera `Action::make('paginaDeFerias')`. La etiqueta cambia según el estado («Encender la página de ferias» / «Apagar la página de ferias»), el color es success/danger y pide confirmación (`requiresConfirmation()` con una descripción que dice qué se publica o se oculta).
  - Autorización: `->authorize(fn (): bool => auth()->user()?->can('create', FormularioEmbebido::class) ?? false)` (pregunta 3).
  - Al ejecutarse llama a `AjusteDelSitio::fijarPaginaDeFerias(! actual)` y muestra una `Notification`.
  - `getSubheading()`: «Página de ferias: apagada|encendida · Última lectura de la API: {fecha|nunca}».
- `app/Filament/Resources/FormularioEmbebidoResource.php`: `$navigationLabel = 'Ferias'`.

Test `tests/Feature/Ferias/InterruptorDePaginaDeFeriasTest.php`:

```php
<?php

use App\Filament\Resources\FormularioEmbebidoResource\Pages\ListFormularioEmbebidos;
use App\Http\Middleware\CachearPaginaPublica;
use App\Models\AjusteDelSitio;
use App\Models\User;
use App\Observers\LimpiarCacheDelSitio;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;

use function Pest\Livewire\livewire;

uses(RefreshDatabase::class);

it('la página de ferias nace apagada', function () {
    expect(AjusteDelSitio::paginaDeFeriasActiva())->toBeFalse();
});

it('se enciende y se apaga, y la lectura no queda vieja en la misma petición', function () {
    AjusteDelSitio::fijarPaginaDeFerias(true);
    expect(AjusteDelSitio::paginaDeFeriasActiva())->toBeTrue();

    AjusteDelSitio::fijarPaginaDeFerias(false);
    expect(AjusteDelSitio::paginaDeFeriasActiva())->toBeFalse()
        ->and(AjusteDelSitio::query()->where('clave', 'pagina_de_ferias_activa')->count())->toBe(1);
});

it('cambiarlo vacía la caché de páginas y de navegación', function () {
    Cache::tags([CachearPaginaPublica::ETIQUETA])->put('pagina:x', 'viejo', 60);
    Cache::tags(['navegacion'])->put('nav:menu-principal-normal', 'viejo', 60);

    AjusteDelSitio::fijarPaginaDeFerias(true);

    expect(Cache::tags([CachearPaginaPublica::ETIQUETA])->get('pagina:x'))->toBeNull()
        ->and(Cache::tags(['navegacion'])->get('nav:menu-principal-normal'))->toBeNull();
});

it('el observer de caché cubre el ajuste', function () {
    expect(LimpiarCacheDelSitio::MODELOS_DEL_SITIO)->toContain(AjusteDelSitio::class);
});

it('el panel enciende la página con confirmación', function () {
    $this->actingAs(User::factory()->superAdmin()->create());

    livewire(ListFormularioEmbebidos::class)
        ->assertSee('Página de ferias: apagada')
        ->callAction('paginaDeFerias')
        ->assertNotified();

    expect(AjusteDelSitio::paginaDeFeriasActiva())->toBeTrue();
});

it('quien no puede crear formularios de ferias no ve el interruptor', function () {
    $this->actingAs(User::factory()->create());

    livewire(ListFormularioEmbebidos::class)->assertActionHidden('paginaDeFerias');
})->skip(fn () => ! method_exists(User::factory(), 'superAdmin'), 'ajustar al helper de usuarios del repo');
```

(Antes de escribir los dos últimos tests, revisar cómo `tests/Feature/FormulariosEmbebidosPanelTest.php` crea usuarios con permisos y usar ese mismo helper en lugar de `superAdmin()`. Si ese helper existe, quitar el `skip`.)

Verificación:
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-panel 1 --rojo 'bash /tmp/wfp-panel-pest.sh vendor/bin/pest tests/Feature/Ferias/InterruptorDePaginaDeFeriasTest.php'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-panel 1 'bash /tmp/wfp-panel-pest.sh vendor/bin/pest tests/Feature/Ferias/InterruptorDePaginaDeFeriasTest.php tests/Unit/CacheDelSitioCubreSusModelosTest.php'`

## Tarea 2 — Columnas nuevas, backfill y modelo

Archivos:
- `database/migrations/2026_11_08_000002_vincular_formularios_con_la_api_de_ferias.php`:
  1. Agregar `slug` string(120) nullable (después de `titulo`), `feria_id` string(64) nullable, `datos_api` json nullable y `abierta_en_api` boolean default true.
  2. Backfill con `DB::table` incluyendo la papelera, ordenado por `id`:
     - `slug` = `Str::slug(Str::limit(titulo, 80, ''))` o `'feria'` si queda vacío. Si se repite, `-2`, `-3`, etc.
     - `feria_id` = el id que sale de la URL canónica (`UrlDeFormularioDeFeria::idDe($url)`), solo si nadie más lo tiene. Ante duplicados gana la fila no borrada con menor `id`; las demás quedan con null.
  3. `slug` pasa a NOT NULL + `unique`. `feria_id` queda `unique` (nullable).
  4. `down()` quita los índices y las columnas.
  5. Dejar el SQL equivalente en `docs/migraciones/2026-11-08-vincular-formularios-con-la-api.sql.txt`, como las migraciones anteriores.
- `app/Models/Concerns/TieneDireccionConNombre.php`: en las dos consultas, `static::query()` pasa a `static::query()->withoutGlobalScopes()`, con un comentario: la unicidad del índice incluye la papelera.
- `app/Models/FormularioEmbebido.php`:
  - `use TieneDireccionConNombre;`.
  - `getRouteKeyName(): string { return 'id'; }`, con un comentario: el panel sigue usando el id y la ruta pública usa `{feria:slug}`.
  - Agregar `slug`, `feria_id`, `datos_api` y `abierta_en_api` a `$fillable`.
  - Casts: `datos_api => 'array'`, `abierta_en_api => 'boolean'`.
  - `scopeVisibles`: además, `->where(fn ($q) => $q->whereNull('feria_id')->orWhere('abierta_en_api', true))`.
  - `esVisible()`: además, `&& ($this->feria_id === null || $this->abierta_en_api)`.
  - `descripcionEfectiva(): ?string`: la local si tiene texto; si no, `datos_api['descripcion']`.
  - `urlDeLaPagina(): string` = `route('sitio.ferias.ficha', ['feria' => $this->slug])`.
- `database/factories/FormularioEmbebidoFactory.php`: estado `deLaApi(string $id, array $datos = [])`, que fija `feria_id`, `url` = `paraId($id)`, `abierta_en_api` = true y `datos_api` = `array_merge(['nombre' => 'Feria '.$id], $datos)`.

Test `tests/Feature/Ferias/FormularioVinculadoConLaApiTest.php`:

```php
<?php

use App\Models\FormularioEmbebido;
use App\Models\Noticia;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

function migracionDeVinculo(): object
{
    return require base_path('database/migrations/2026_11_08_000002_vincular_formularios_con_la_api_de_ferias.php');
}

it('genera el slug desde el título y lo numera si se repite, contando la papelera', function () {
    $a = FormularioEmbebido::factory()->create(['titulo' => 'Feria Navideña 2026']);
    $a->delete();
    $b = FormularioEmbebido::factory()->create(['titulo' => 'Feria Navideña 2026']);

    expect($a->slug)->toBe('feria-navidena-2026')
        ->and($b->slug)->toBe('feria-navidena-2026-2');
});

it('el trait ya no choca con una noticia en papelera', function () {
    $vieja = Noticia::factory()->create(['titulo' => 'Cuenta pública']);
    $vieja->delete();

    $nueva = Noticia::factory()->create(['titulo' => 'Cuenta pública']);

    expect($nueva->slug)->toBe('cuenta-publica-2');
});

it('el panel sigue resolviendo el formulario por id', function () {
    expect((new FormularioEmbebido)->getRouteKeyName())->toBe('id');
});

it('una feria de la API cerrada no es visible aunque esté publicada', function () {
    $f = FormularioEmbebido::factory()->deLaApi('abc123')->create(['abierta_en_api' => false]);

    expect($f->esVisible())->toBeFalse()
        ->and(FormularioEmbebido::query()->visibles()->count())->toBe(0);
});

it('un formulario manual (sin feria_id) sigue visible como antes', function () {
    FormularioEmbebido::factory()->create(['abierta_en_api' => false]);

    expect(FormularioEmbebido::query()->visibles()->count())->toBe(1);
});

it('la descripción vacía usa la de la API', function () {
    $f = FormularioEmbebido::factory()->deLaApi('abc123', ['descripcion' => 'Texto de la API'])
        ->create(['descripcion' => null]);

    expect($f->descripcionEfectiva())->toBe('Texto de la API');

    $f->update(['descripcion' => 'Texto propio']);
    expect($f->descripcionEfectiva())->toBe('Texto propio');
});

it('el backfill da slug único y vincula feria_id sin duplicar', function () {
    migracionDeVinculo()->down();
    $url = 'https://ferias.municipalidadgraneros.cl/inscripcion/feria01';
    foreach ([1, 2] as $i) {
        DB::table('formularios_embebidos')->insert([
            'titulo' => 'Feria de Otoño', 'url' => $url, 'titulo_iframe' => 'x',
            'alto_movil' => 1400, 'alto_escritorio' => 1100, 'orden' => 0, 'activo' => true,
            'created_at' => now(), 'updated_at' => now(),
        ]);
    }

    migracionDeVinculo()->up();

    $filas = DB::table('formularios_embebidos')->orderBy('id')->get();
    expect($filas->pluck('slug')->all())->toBe(['feria-de-otono', 'feria-de-otono-2'])
        ->and($filas->pluck('feria_id')->all())->toBe(['feria01', null]);
});
```

Verificación:
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-panel 2 --rojo 'bash /tmp/wfp-panel-pest.sh vendor/bin/pest tests/Feature/Ferias/FormularioVinculadoConLaApiTest.php'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-panel 2 'bash /tmp/wfp-panel-pest.sh vendor/bin/pest tests/Feature/Ferias/FormularioVinculadoConLaApiTest.php tests/Feature/FormulariosEmbebidosPanelTest.php tests/Feature/FormulariosEnElPanelTest.php'`

## Tarea 3 — Sincronizar la API con el panel

Archivos:
- `app/Services/Ferias/CatalogoDeFerias.php`:
  - Nuevo `sincronizar(): bool`, según la Decisión 2. Reutiliza la normalización de `adaptarListaApi` pasada a un `private function normalizar(array $item): ?array`, que devuelve `['nombre','descripcion','ubicacion','inicio','fin','sinFeria','rubros']` con las fechas en ISO 8601.
  - Usa `Http::timeout(config('ferias.timeout'))->withOptions(['allow_redirects' => false])->acceptJson()->get(...)`.
  - Valida el host con `parse_url`: debe ser `https` y tener host, o la sincronización no se hace (`Log::warning`).
  - Los logs nunca incluyen el cuerpo de la respuesta.
  - Todo va dentro de `DB::transaction`.
  - Se eliminan `adaptarListaApi`, `indexarPorIdDeFeria`, el uso de `CLAVE_CACHE` y el «último bueno» en el camino del sitio.
- `config/ferias.php`: se mantienen `api_url` y `timeout`; se quitan `cache` y `ultimo_bueno`.
- `app/Console/Commands/SincronizarFerias.php` (`ferias:sincronizar`) reemplaza a `VigilarCatalogoDeFerias.php`, que se borra:
  1. Si `api_url` no está vacía, llama a `sincronizar()`.
  2. Calcula la firma de los visibles que muestra el sitio: `abiertas()` mapeado a `[id, slug, updated_at]` + `paginaDeFeriasActiva()`.
  3. Si la firma cambió, ejecuta `Cache::tags([CachearPaginaPublica::ETIQUETA])->flush()` y guarda la firma con `Cache::forever('ferias:firma-sitio', …)`.
- `routes/console.php:67-69`: `Schedule::command('ferias:sincronizar')->everyFiveMinutes()->withoutOverlapping();`, con el comentario actualizado.
- `ListFormularioEmbebidos.php`: acción de cabecera `actualizarDesdeLaApi`. Usa `RateLimiter` con la clave `ferias-sync:{user}`, 1 intento por minuto. Llama a `sincronizar()` y avisa del resultado: «Ferias actualizadas» o «La API no respondió; se mantiene lo leído el {fecha}».
- `FormularioEmbebidoResource.php`:
  - `form()`:
    - `TextInput::make('slug')`: label «Dirección en el sitio», prefix `/ferias/`, `->rule('regex:/^[a-z0-9]+(?:-[a-z0-9]+)*$/')`, `maxLength(120)`, `->unique(ignoreRecord: true)` (cuenta la papelera porque valida contra la tabla), obligatorio solo al editar y con la ayuda «Vacío al crear: se arma con el título».
    - El campo `codigo` es obligatorio solo si `feria_id` está vacío. En una feria de la API se oculta y en su lugar va un `Placeholder` con la URL y los datos de la API (nombre, fechas, ubicación, rubros, «sin feria asignada»).
    - `descripcion` con la ayuda «Vacía: se usa la de la API».
    - El toggle `activo` pasa a llamarse «Publicar en el sitio».
  - `ConElCodigoDelFormulario`: si el registro tiene `feria_id`, no pide código y conserva `url`.
  - `table()`:
    - Columna `origen` (badge «API» / «Manual»).
    - Columna `estado_api` (badge «Abierta en la API» / «Cerrada en la API» / «—»).
    - Columna `fechas` con los datos de la API.
    - Columna `slug` (ocultable).
    - Filtro `origen`.

Test `tests/Feature/Ferias/SincronizacionDeFeriasTest.php`:

```php
<?php

use App\Http\Middleware\CachearPaginaPublica;
use App\Models\AjusteDelSitio;
use App\Models\FormularioEmbebido;
use App\Services\Ferias\CatalogoDeFerias;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Http;

uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('ferias.api_url', 'https://api-ferias.municipalidadgraneros.cl');
    Cache::flush();
});

function itemApi(array $cambios = []): array
{
    return array_merge([
        'feriaId' => 'navidad26', 'nombre' => 'Feria Navideña', 'abierta' => true,
        'fechaInicio' => '2026-12-18T10:00:00-03:00', 'fechaFin' => '2026-12-20T20:00:00-03:00',
        'ubicacion' => 'Plaza de Armas', 'sinFeria' => false, 'rubros' => ['Artesanía'],
        'textos' => ['descripcion' => 'Inscripciones para emprendedores'],
        'rut' => '11.111.111-1', 'correoContacto' => 'x@y.cl',
    ], $cambios);
}

function apiResponde(array $items): void
{
    Http::preventStrayRequests();
    Http::fake(['https://api-ferias.municipalidadgraneros.cl/api/v1/ferias*' => Http::response(['data' => $items])]);
}

it('crea la feria apagada, con la URL construida desde el id y sin datos ajenos a la lista blanca', function () {
    apiResponde([itemApi()]);

    expect(app(CatalogoDeFerias::class)->sincronizar())->toBeTrue();

    $f = FormularioEmbebido::query()->sole();
    expect($f->feria_id)->toBe('navidad26')
        ->and($f->activo)->toBeFalse()
        ->and($f->url)->toBe('https://ferias.municipalidadgraneros.cl/inscripcion/navidad26')
        ->and($f->titulo)->toBe('Feria Navideña')
        ->and($f->slug)->toBe('feria-navidena')
        ->and($f->datos_api['ubicacion'])->toBe('Plaza de Armas')
        ->and(json_encode($f->datos_api))->not->toContain('11.111.111-1')->not->toContain('x@y.cl');

    Http::assertSent(fn (Request $r) => str_starts_with($r->url(), 'https://api-ferias.municipalidadgraneros.cl/api/v1/ferias')
        && $r['estado'] === 'abierta');
});

it('no pisa lo editado en el panel al volver a sincronizar', function () {
    apiResponde([itemApi()]);
    app(CatalogoDeFerias::class)->sincronizar();
    FormularioEmbebido::query()->sole()->update(['titulo' => 'Título propio', 'activo' => true, 'banner_alt' => 'Afiche']);

    apiResponde([itemApi(['nombre' => 'Otro nombre', 'ubicacion' => 'Gimnasio'])]);
    app(CatalogoDeFerias::class)->sincronizar();

    $f = FormularioEmbebido::query()->sole();
    expect($f->titulo)->toBe('Título propio')->and($f->activo)->toBeTrue()
        ->and($f->datos_api['ubicacion'])->toBe('Gimnasio');
});

it('la que ya no viene queda cerrada en la API; la borrada en el panel no se recrea', function () {
    apiResponde([itemApi(), itemApi(['feriaId' => 'otra1', 'nombre' => 'Otra'])]);
    app(CatalogoDeFerias::class)->sincronizar();
    FormularioEmbebido::query()->where('feria_id', 'otra1')->first()->delete();

    apiResponde([itemApi(['feriaId' => 'otra1', 'nombre' => 'Otra'])]);
    app(CatalogoDeFerias::class)->sincronizar();

    expect(FormularioEmbebido::query()->where('feria_id', 'navidad26')->first()->abierta_en_api)->toBeFalse()
        ->and(FormularioEmbebido::withTrashed()->where('feria_id', 'otra1')->count())->toBe(1)
        ->and(FormularioEmbebido::query()->where('feria_id', 'otra1')->exists())->toBeFalse();
});

it('descarta cerradas, ids inválidos y nombres vacíos', function () {
    apiResponde([
        itemApi(['abierta' => false]),
        itemApi(['feriaId' => '../evil']),
        itemApi(['feriaId' => 'ok2', 'nombre' => '  ']),
    ]);
    app(CatalogoDeFerias::class)->sincronizar();

    expect(FormularioEmbebido::query()->count())->toBe(0);
});

it('si la API cae no toca nada y avisa con false', function () {
    apiResponde([itemApi()]);
    app(CatalogoDeFerias::class)->sincronizar();
    Http::fake(['*' => Http::response('caída', 503)]);

    expect(app(CatalogoDeFerias::class)->sincronizar())->toBeFalse()
        ->and(FormularioEmbebido::query()->sole()->abierta_en_api)->toBeTrue();
});

it('no sigue redirecciones ni acepta una URL sin https', function () {
    Http::fake(['*' => Http::response('', 302, ['Location' => 'http://169.254.169.254/'])]);
    expect(app(CatalogoDeFerias::class)->sincronizar())->toBeFalse();
    Http::assertSentCount(1);

    config()->set('ferias.api_url', 'http://api-ferias.municipalidadgraneros.cl');
    Http::fake();
    expect(app(CatalogoDeFerias::class)->sincronizar())->toBeFalse();
    Http::assertNothingSent();
});

it('sincronizar sin cambios no vacía la caché de páginas', function () {
    apiResponde([itemApi()]);
    app(CatalogoDeFerias::class)->sincronizar();
    Cache::tags([CachearPaginaPublica::ETIQUETA])->put('pagina:x', 'guardada', 60);

    app(CatalogoDeFerias::class)->sincronizar();

    expect(Cache::tags([CachearPaginaPublica::ETIQUETA])->get('pagina:x'))->toBe('guardada');
});

it('el comando limpia las páginas cuando cambia lo visible, incluso por vencimiento', function () {
    AjusteDelSitio::fijarPaginaDeFerias(true);
    FormularioEmbebido::factory()->create(['publicar_hasta' => now()->addHour()]);
    config()->set('ferias.api_url', '');

    $this->artisan('ferias:sincronizar')->assertSuccessful();
    Cache::tags([CachearPaginaPublica::ETIQUETA])->put('pagina:x', 'guardada', 60);

    $this->artisan('ferias:sincronizar')->assertSuccessful();
    expect(Cache::tags([CachearPaginaPublica::ETIQUETA])->get('pagina:x'))->toBe('guardada');

    $this->travel(2)->hours();
    $this->artisan('ferias:sincronizar')->assertSuccessful();
    expect(Cache::tags([CachearPaginaPublica::ETIQUETA])->get('pagina:x'))->toBeNull();
});

it('está programado cada cinco minutos y el vigilante viejo ya no existe', function () {
    $evento = collect(app(\Illuminate\Console\Scheduling\Schedule::class)->events())
        ->first(fn ($e) => str_contains($e->command, 'ferias:sincronizar'));

    expect($evento?->expression)->toBe('*/5 * * * *')
        ->and(class_exists(\App\Console\Commands\VigilarCatalogoDeFerias::class))->toBeFalse();
});
```

Agregar a `tests/Feature/FormulariosEmbebidosPanelTest.php` (con su mismo helper de usuario):

```php
it('una feria de la API se edita sin pegar código y su slug es editable y único', function () {
    $otra = FormularioEmbebido::factory()->create(['titulo' => 'Ocupada']);
    $f = FormularioEmbebido::factory()->deLaApi('navidad26')->create(['activo' => false]);

    livewire(EditFormularioEmbebido::class, ['record' => $f->getKey()])
        ->fillForm(['slug' => $otra->slug])->call('save')->assertHasFormErrors(['slug' => 'unique'])
        ->fillForm(['slug' => 'Con Espacios'])->call('save')->assertHasFormErrors(['slug'])
        ->fillForm(['slug' => 'navidad-en-graneros', 'activo' => true])->call('save')->assertHasNoFormErrors();

    expect($f->refresh()->slug)->toBe('navidad-en-graneros')
        ->and($f->activo)->toBeTrue()
        ->and($f->url)->toBe('https://ferias.municipalidadgraneros.cl/inscripcion/navidad26');
});

it('el botón «Actualizar desde la API» tiene límite de uso', function () {
    Http::fake(['*' => Http::response(['data' => []])]);

    livewire(ListFormularioEmbebidos::class)->callAction('actualizarDesdeLaApi')->assertNotified();
    livewire(ListFormularioEmbebidos::class)->callAction('actualizarDesdeLaApi')->assertNotified('Espera un minuto antes de volver a consultar la API');
    Http::assertSentCount(1);
});
```

Verificación:
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-panel 3 --rojo 'bash /tmp/wfp-panel-pest.sh vendor/bin/pest tests/Feature/Ferias/SincronizacionDeFeriasTest.php'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-panel 3 'bash /tmp/wfp-panel-pest.sh vendor/bin/pest tests/Feature/Ferias tests/Feature/FormulariosEmbebidosPanelTest.php'`

## Tarea 4 — El sitio lee solo de la base: tarjeta con enlace interno, portada y buscador

Archivos:
- `app/Services/Ferias/FeriaAbierta.php`:
  - Se cambia `urlInscripcion` por `urlPagina`.
  - Nuevo `public static function desde(FormularioEmbebido $f): self`. Toma título, `descripcionEfectiva()` y banner (`Storage::disk('public')->url`) del modelo; ubicación, inicio, fin, sinFeria y rubros de `datos_api`. Las fechas se parsean con `CarbonImmutable` en `America/Santiago` y, si son inválidas, quedan en null. `urlPagina` = `$f->urlDeLaPagina()`.
- `app/Services/Ferias/CatalogoDeFerias.php`:
  - `abiertas(): list<FeriaAbierta>`: si la página global está apagada, devuelve `[]`. Si no, toma `FormularioEmbebido::visibles()->get()->filter->esVisible()`, lo mapea con `FeriaAbierta::desde` y lo ordena con el `ordenar()` actual.
  - `paraLaPortada()`: misma lógica de zonas, ahora sin la rama «solo en la API». Una feria sin zona no sale en la portada.
  - Se borran `abiertasCon`, `adaptarLocales` y el retorno `disponible`. `abiertas()` devuelve directamente la lista.
- `TransparenciaController::ferias` y `BuscadorController::ferias`: se adaptan a la lista directa. Se quita la variable `$disponible`, y en las vistas el texto «no podemos mostrar las ferias».
- `resources/views/components/tarjeta-feria.blade.php:25`: `<a href="{{ $feria->urlPagina }}" class="tarjeta-feria__boton">Inscribirme<span class="visually-hidden"> en {{ $feria->titulo }}</span></a>`, sin `target` y sin el aviso de otra pestaña.
- `resources/views/nuevo/ferias.blade.php:15` y `resources/views/sitio/ferias.blade.php:22`: el texto pasa a «Elige la feria en la que quieres participar y completa su formulario de inscripción.».

Tests: se reescriben `tests/Feature/Sitio/ListaDeFeriasTest.php`, `PaginaDeFeriasTest.php`, `BuscadorDeFeriasTest.php`, `FeriasEnLaPortadaTest.php`, `tests/Feature/Ferias/FeriasDeLaPortadaTest.php` y `CatalogoDeFeriasTest.php`:
- Se eliminan los casos que dependen de la API en la petición: «escapa lo que viene de la API», «distingue no hay / no se pudo», «último bueno», «vigilante», «solo en la API va bajo el carrusel».
- Se mantienen ventana, zonas, orden, banner, CLS y una sola consulta.
- En sus `beforeEach` se agrega `AjusteDelSitio::fijarPaginaDeFerias(true);` y `Http::preventStrayRequests();`.

Casos nuevos, todos en `tests/Feature/Sitio/ListaDeFeriasTest.php`:

```php
it('cada tarjeta enlaza a la página interna, sin pestaña nueva ni dirección externa', function (string $diseno) {
    config()->set('diseno.plantillas', $diseno);
    $f = FormularioEmbebido::factory()->deLaApi('navidad26', ['ubicacion' => 'Plaza de Armas'])
        ->create(['titulo' => 'Feria Navideña', 'slug' => 'feria-navidena']);

    $html = (string) $this->get('/ferias')->assertOk()->getContent();

    expect($html)->toContain('href="'.url('/ferias/feria-navidena').'"')
        ->toContain('Plaza de Armas')
        ->not->toContain('target="_blank"')
        ->not->toContain('ferias.municipalidadgraneros.cl/inscripcion')
        ->not->toContain('<iframe');
})->with('disenos');

it('no lista lo que no está publicado en el panel ni lo cerrado en la API', function (string $diseno) {
    config()->set('diseno.plantillas', $diseno);
    FormularioEmbebido::factory()->deLaApi('a1')->create(['titulo' => 'Sin publicar', 'activo' => false]);
    FormularioEmbebido::factory()->deLaApi('a2')->create(['titulo' => 'Cerrada en API', 'abierta_en_api' => false]);
    FormularioEmbebido::factory()->deLaApi('a3')->create(['titulo' => 'Publicada y abierta']);

    $this->get('/ferias')->assertOk()
        ->assertDontSee('Sin publicar')->assertDontSee('Cerrada en API')->assertSee('Publicada y abierta');
})->with('disenos');

it('el sitio nunca le pregunta a la API al atender una visita', function () {
    config()->set('ferias.api_url', 'https://api-ferias.municipalidadgraneros.cl');
    Http::preventStrayRequests();
    FormularioEmbebido::factory()->enLaPortada()->create();

    $this->get('/ferias')->assertOk();
    $this->get('/')->assertOk();
    $this->get('/buscar?q=feria')->assertOk();
    Http::assertNothingSent();
});
```

Verificación:
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-panel 4 --rojo 'bash /tmp/wfp-panel-pest.sh vendor/bin/pest tests/Feature/Sitio/ListaDeFeriasTest.php'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-panel 4 'bash /tmp/wfp-panel-pest.sh vendor/bin/pest tests/Feature/Sitio tests/Feature/Ferias tests/Feature/BuscadorDelSitioTest.php'`

## Tarea 5 — Página interna `/ferias/{slug}`, 404 con la página apagada, menú, pie, sitemap y meta

Archivos:
- `routes/sitio.php`, junto a `/ferias`, y con el comentario de la caché ampliado:
  ```php
  Route::get('/ferias/{feria:slug}', [TransparenciaController::class, 'feria'])
      ->name('ferias.ficha')->withoutMiddleware([CachearPaginaPublica::class]);
  ```
- `TransparenciaController`:
  - `ferias()` empieza con `abort_unless(AjusteDelSitio::paginaDeFeriasActiva(), 404);`.
  - Nuevo `feria(FormularioEmbebido $feria): View`: `abort_unless(AjusteDelSitio::paginaDeFeriasActiva() && $feria->esVisible(), 404);`, luego `view(vista_del_sitio('feria'), ['formulario' => $feria, 'feria' => FeriaAbierta::desde($feria)])`.
- `resources/views/components/formulario-embebido.blade.php`:
  - `@props(['formulario', 'encabezado' => true, 'carga' => 'lazy'])`.
  - Con `encabezado=false` no imprime el H2, el banner ni la descripción, y la `<section>` lleva `aria-label="Formulario de inscripción"` en vez de `aria-labelledby`.
  - `loading="{{ in_array($carga, ['lazy','eager'], true) ? $carga : 'lazy' }}"`.
  - El enlace alternativo se mantiene (pregunta 4).
- `resources/views/nuevo/partials/medir-cabecera.blade.php`: el script de `nuevo/ferias.blade.php:33-53`, pasado al parcial tal cual. Lo incluyen `nuevo/ferias.blade.php` y `nuevo/feria.blade.php`.
- `resources/views/nuevo/feria.blade.php`:
  - Usa `@extends('nuevo.base')`, con `@section('titulo', $feria->titulo)`, `@section('descripcion', Str::limit($feria->descripcion ?? 'Inscripción a '.$feria->titulo, 155))` y `@section('imagen', $feria->banner)` si hay banner. Carga `ferias.css` en `estilos`.
  - Contenido: `<div class="pagina"><div class="ferias feria-ficha">`, que reutiliza el relleno de cabecera y el `scroll-padding` de `ferias.css:1-4`.
  - Breadcrumb `<nav aria-label="Ruta de navegación"><ol>` con Inicio › Ferias › título (`aria-current="page"`).
  - Banner `<img class="feria-ficha__banner" width="1200" height="400" alt="{{ $feria->bannerAlt }}" loading="eager" fetchpriority="high" decoding="async">`.
  - `<h1>`, las fechas con `<time>`, la ubicación y la descripción (`white-space:pre-line`).
  - `<x-formulario-embebido :formulario="$formulario" :encabezado="false" carga="eager" />`.
  - `@include('nuevo.partials.medir-cabecera')`.
- `resources/views/sitio/feria.blade.php`: la misma estructura, con el breadcrumb Bootstrap de `sitio/ferias.blade.php:11-16` y `<h1 class="seccion-titulo">`.
- `public/sitio-nuxt/css/ferias.css`:
  - `.feria-ficha__banner{display:block;width:100%;height:auto;aspect-ratio:3/1;object-fit:cover;border-radius:12px;background:#e6eef0}`.
  - `.feria-ficha__dato{color:#3f4a52}`.
  - `.feria-ficha .formulario-feria{margin-top:1.5rem}`.
  - Breadcrumb del diseño nuevo con enlaces subrayados y contraste ≥ 4.5:1.
- `resources/views/nuevo/base.blade.php` y `resources/views/sitio/layout.blade.php`: `<meta property="og:description" content="@yield('descripcion', …)">` y `@hasSection('imagen')<meta property="og:image" content="@yield('imagen')">@endif`.
- `app/View/Composers/NavegacionComposer.php`: `menuPrincipal` y `menuPie` pasan por `quitarFeriasSiEstaApagada(Collection $arbol)`, que recorre el árbol y saca las entradas cuyo `destino`, convertido a ruta con `parse_url`, sea `/ferias` o empiece con `/ferias/`. El resultado se cachea en la clave existente, que se invalida al cambiar el ajuste por el observer.
- `app/Http/Controllers/Sitio/BuscadoresController.php`:
  - Se quita `'sitio.ferias'` de `PAGINAS`.
  - Dentro del `rememberForever` se agrega: si `AjusteDelSitio::paginaDeFeriasActiva()`, la entrada `route('sitio.ferias')` (`daily`, `0.7`) y, por cada fila de `app(CatalogoDeFerias::class)->abiertas()`, su `urlPagina` (`weekly`, `0.6`).

Test `tests/Feature/Sitio/PaginaInternaDeFeriaTest.php`:

```php
<?php

use App\Models\AjusteDelSitio;
use App\Models\FormularioEmbebido;
use App\Models\MenuItem;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;

uses(RefreshDatabase::class);

dataset('disenos', ['sitio', 'nuevo']);

beforeEach(function () {
    Cache::flush();
    AjusteDelSitio::fijarPaginaDeFerias(true);
});

function feriaPublicada(array $cambios = []): FormularioEmbebido
{
    return FormularioEmbebido::factory()->deLaApi('navidad26', ['ubicacion' => 'Plaza de Armas', 'fechaInicio' => '2026-12-18T10:00:00-03:00'])
        ->create(array_merge(['titulo' => 'Feria Navideña', 'slug' => 'feria-navidena', 'banner' => 'uploads/formularios/afiche.jpg',
            'banner_alt' => 'Afiche de la Feria Navideña', 'titulo_iframe' => 'Formulario de inscripción a la Feria Navideña',
            'descripcion' => 'Postula tu puesto'], $cambios));
}

it('muestra banner, H1, descripción y el formulario incrustado', function (string $diseno) {
    config()->set('diseno.plantillas', $diseno);
    feriaPublicada();

    $html = (string) $this->get('/ferias/feria-navidena')->assertOk()->getContent();

    expect($html)
        ->toMatch('#<h1[^>]*>\s*Feria Navideña\s*</h1>#')
        ->toMatch('#<img[^>]+alt="Afiche de la Feria Navideña"[^>]+width="1200"[^>]+height="400"#s')
        ->toContain('fetchpriority="high"')
        ->toContain('Postula tu puesto')
        ->toContain('Plaza de Armas')
        ->toContain('src="https://ferias.municipalidadgraneros.cl/inscripcion/navidad26?tema=municipal&modo=claro"')
        ->toContain('title="Formulario de inscripción a la Feria Navideña"')
        ->toContain('sandbox="allow-forms allow-scripts allow-same-origin allow-popups"')
        ->toContain('aria-current="page"')
        ->toContain('<meta property="og:image"')
        ->toContain('<meta property="og:description" content="Postula tu puesto"')
        ->and(substr_count($html, '<h1'))->toBe(1)
        ->and(substr_count($html, 'Feria Navideña</h2>'))->toBe(0);
})->with('disenos');

it('el iframe de la página interna carga de inmediato y el CSP lo permite', function () {
    config()->set('diseno.plantillas', 'nuevo');
    feriaPublicada();

    $r = $this->get('/ferias/feria-navidena')->assertOk();

    expect((string) $r->getContent())->toMatch('#<iframe[^>]+loading="eager"#s')
        ->and((string) $r->headers->get('Content-Security-Policy'))->toMatch('#frame-src[^;]*https://ferias\.municipalidadgraneros\.cl#');
});

it('da 404 si no está publicada, está fuera de ventana, cerrada en la API, borrada o el slug no existe', function (array $cambios) {
    $f = feriaPublicada($cambios);
    if (($cambios['_borrar'] ?? false) === true) {
        $f->delete();
    }

    $this->get('/ferias/feria-navidena')->assertNotFound();
})->with([
    'sin publicar' => [['activo' => false]],
    'vencida' => [['publicar_hasta' => now()->subMinute()]],
    'programada' => [['publicar_desde' => now()->addDay()]],
    'cerrada en la API' => [['abierta_en_api' => false]],
    'en papelera' => [['_borrar' => true]],
])->skip(false);

it('con la página apagada: 404 en lista y ficha, y desaparece de menú, pie, buscador, portada y sitemap', function (string $diseno) {
    config()->set('diseno.plantillas', $diseno);
    feriaPublicada(['posicion' => FormularioEmbebido::BAJO_EL_CARRUSEL]);
    MenuItem::query()->create(['ubicacion' => MenuItem::PIE, 'titulo' => 'Ferias', 'url' => '/ferias/', 'orden' => 9]);
    AjusteDelSitio::fijarPaginaDeFerias(false);

    $this->get('/ferias')->assertNotFound();
    $this->get('/ferias/feria-navidena')->assertNotFound();

    $portada = (string) $this->get('/')->assertOk()->getContent();
    expect($portada)->not->toContain('href="/ferias"')->not->toContain(url('/ferias'))->not->toContain('tarjeta-feria');

    $this->get('/buscar?q=navide')->assertOk()->assertDontSee('Feria Navideña');
    $this->withServerVariables(['HTTP_HOST' => parse_url(config('app.url'), PHP_URL_HOST)])
        ->get('/sitemap.xml')->assertDontSee('/ferias', false);
})->with('disenos');

it('al encenderla vuelve todo sin esperar a que venza la caché', function () {
    feriaPublicada();
    AjusteDelSitio::fijarPaginaDeFerias(false);
    $this->get('/')->assertOk();

    AjusteDelSitio::fijarPaginaDeFerias(true);

    expect((string) $this->get('/')->getContent())->toContain('/ferias');
    $this->get('/ferias/feria-navidena')->assertOk();
});

it('la página interna no se guarda en la caché de páginas', function () {
    feriaPublicada(['publicar_hasta' => now()->addHour()]);

    $this->get('/ferias/feria-navidena')->assertOk()->assertHeaderMissing('X-Cache');
    $this->travel(2)->hours();
    $this->get('/ferias/feria-navidena')->assertNotFound();
});
```

(Notas para el dataset de 404: no usar `'_borrar'` como atributo del modelo, porque es una bandera del test. Quitarla del array antes de `create` con `Arr::except($cambios, '_borrar')` dentro de `feriaPublicada`. Para el sitemap, usar el host que `tests/Feature/Sitio/FeriasEnLaNavegacionTest.php` ya usa con `Indexacion::dominioPropio`; si ese test pasa sin host, quitar `withServerVariables`.)

Ajustar `tests/Feature/Sitio/FeriasEnLaNavegacionTest.php`: «el mapa del sitio incluye /ferias» pasa a encender la página antes, y se agrega el caso apagado (`assertDontSee`).

Verificación:
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-panel 5 --rojo 'bash /tmp/wfp-panel-pest.sh vendor/bin/pest tests/Feature/Sitio/PaginaInternaDeFeriaTest.php'`
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-panel 5 'bash /tmp/wfp-panel-pest.sh vendor/bin/pest tests/Feature/Sitio tests/Feature/Seguridad tests/Feature/MenusDelSitioTest.php tests/Unit'`

## Tarea 6 — e2e Playwright de la página interna (WCAG 2.2 AA, foco, CLS)

Archivos:
- `database/seeders/E2eFeriasSeeder.php`, solo para e2e. Si `app()->isProduction()`, aborta. Si no, hace `AjusteDelSitio::fijarPaginaDeFerias(true)` y `FormularioEmbebido::updateOrCreate(['feria_id' => 'e2e01'], [...])` con slug `feria-e2e`, banner nulo, `activo` true y `abierta_en_api` true.
- `e2e/tests/ferias-pagina-interna.spec.ts`. Entra en el proyecto `publico` por el patrón `ferias-.*\.spec\.ts`.

```ts
import AxeBuilder from '@axe-core/playwright';
import { expect, test } from '@playwright/test';

const VISTAS = [
  { nombre: 'escritorio', width: 1440, height: 900 },
  { nombre: 'telefono', width: 390, height: 844 },
];

test.beforeEach(async ({ page }) => {
  // El formulario vive en otro host: el e2e no depende de que responda.
  await page.route('https://ferias.municipalidadgraneros.cl/**', (r) =>
    r.fulfill({ status: 200, contentType: 'text/html', body: '<!doctype html><title>f</title><form><label>Nombre <input></label></form>' }),
  );
});

for (const v of VISTAS) {
  test(`/ferias/feria-e2e en ${v.nombre}: formulario incrustado, accesible y sin CLS`, async ({ page }) => {
    await page.setViewportSize({ width: v.width, height: v.height });
    await page.addInitScript(() => {
      (window as any).__cls = 0;
      new PerformanceObserver((l) => {
        for (const e of l.getEntries() as any[]) if (!e.hadRecentInput) (window as any).__cls += e.value;
      }).observe({ type: 'layout-shift', buffered: true });
    });

    await page.goto('/ferias');
    const enlace = page.locator('a.tarjeta-feria__boton[href$="/ferias/feria-e2e"]');
    await expect(enlace).toHaveCount(1);
    await expect(enlace).not.toHaveAttribute('target', /.+/);
    await enlace.click();
    await expect(page).toHaveURL(/\/ferias\/feria-e2e$/);
    await page.waitForLoadState('load');

    const cabecera = (await page.locator('header.header').boundingBox())!;
    const h1 = (await page.locator('main h1').boundingBox())!;
    expect(h1.y).toBeGreaterThanOrEqual(cabecera.y + cabecera.height);

    const iframe = page.locator('main iframe.formulario-feria__iframe');
    await expect(iframe).toHaveAttribute('src', /^https:\/\/ferias\.municipalidadgraneros\.cl\/inscripcion\/e2e01\?tema=municipal&modo=claro$/);
    await expect(iframe).toHaveAttribute('title', /.+/);
    await expect(page.locator('nav[aria-label] [aria-current="page"]')).toHaveCount(1);

    // Foco no tapado por la cabecera fija (WCAG 2.4.11).
    const miga = page.locator('nav[aria-label] a').last();
    await miga.focus();
    const m = (await miga.boundingBox())!;
    const c = (await page.locator('header.header').boundingBox())!;
    expect(m.y).toBeGreaterThanOrEqual(c.y + c.height);
    expect(await miga.evaluate((el) => getComputedStyle(el).outlineStyle)).not.toBe('none');

    const { violations } = await new AxeBuilder({ page })
      .include('main')
      .withTags(['wcag2a', 'wcag2aa', 'wcag21aa', 'wcag22aa'])
      .analyze();
    expect(violations).toEqual([]);

    expect(await page.evaluate(() => (window as any).__cls)).toBeLessThan(0.1);
    expect(await page.evaluate(() => document.documentElement.scrollWidth <= window.innerWidth)).toBe(true);
  });
}

test('una feria inexistente da 404', async ({ page }) => {
  const r = await page.goto('/ferias/no-existe-e2e');
  expect(r?.status()).toBe(404);
});
```

`e2e/tests/ferias-publica.spec.ts` sigue funcionando porque el seeder enciende la página.

Verificación (con el stack del worktree arriba en `BASE_URL`; si no levanta, usar el mismo entorno temporal más `php artisan serve` dentro de la imagen `wfp-test-php`, publicado en un puerto libre):
- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-panel 6 'bash /tmp/wfp-panel-pest.sh artisan db:seed --class=E2eFeriasSeeder --force && cd e2e && BASE_URL=${BASE_URL:-http://localhost:8011} npx playwright test --project=publico tests/ferias-pagina-interna.spec.ts tests/ferias-publica.spec.ts tests/portada-ferias.spec.ts'`

## Verificación final

- `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh web-ferias-panel final 'bash /tmp/wfp-panel-pest.sh vendor/bin/pest --parallel && bash /tmp/wfp-panel-pest.sh vendor/bin/phpstan analyse --memory-limit=1G && bash /tmp/wfp-panel-pest.sh vendor/bin/pint --test && ! git grep -n "ferias:vigilar-catalogo\|VigilarCatalogoDeFerias\|urlInscripcion\|ferias.ultimo_bueno" -- app routes config resources tests'`

Despliegue (en el PR):
1. Correr las migraciones. La página queda apagada por defecto.
2. Dejar `FERIAS_API_URL=https://api-ferias.municipalidadgraneros.cl` en producción. Ahora solo la usa el panel.
3. Esperar a la primera sincronización (5 min) o pulsar «Actualizar desde la API».
4. César publica las ferias que quiera y enciende la página.

## Fuera de alcance

- Mostrar «Inscripción cerrada» en la página de una feria que la API cerró (pregunta 2).
- Un permiso Shield específico para el interruptor global (pregunta 3; hoy reutiliza `create` de formularios).
- Que el interruptor global afecte a los formularios incrustados en noticias y fichas de departamentos (pregunta 1).
- Webhook o push desde el sistema de ferias: la sincronización es por sondeo cada 5 minutos.
- Cambios en la API de ferias o en `feria-graneros`.
- Rediseñar la tarjeta o la portada más allá del enlace interno.
- Borrar la entrada «Ferias» de `menu_items`: se oculta mientras la página está apagada, no se elimina.

PLAN_LISTO
