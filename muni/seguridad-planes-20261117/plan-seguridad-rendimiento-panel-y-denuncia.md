# Plan

Bajar la carga que el panel genera solo (sondeos de 5 s y conteos repetidos), dejar en caché lo que Octane recalcula en cada reinicio de worker y hacer que el LCP de `/denuncia` en React deje de esperar al JavaScript: el servidor manda el marco ya dibujado dentro de la raíz de Inertia. No cambia nada que el operador o el vecino vean, salvo que la denuncia se pinta antes.

## Diagnóstico

Leído en `/tmp/ai-worktrees/seguridad-integracion-5` (= `develop`, `39b2d20e`; Filament 5.11.3, Livewire 4.4.8, Inertia 3.7.1, React 19.3). Medido con un prototipo fuera del repo (`/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/proto-rendimiento-panel-y-denuncia/`): el árbol de referencia montado en solo lectura con los archivos de `over/` superpuestos, Pest contra MariaDB 11 efímera (`correr.sh`). Los diffs exactos están en `widgets.diff`, `ListIncidentes.diff`, `entrypoint.diff` y `publico.blade.diff`. Los tests de las Tareas 1 a 4 se corrieron ahí: **rojo contra `develop`** (T1: 4 fallos; T2: 1; T3: 2; T4: 3) y **verde con el cambio**. También en verde con el cambio: `SinLazyLoadingTest`, `ListaDeIncidentesSeRefrescaSolaTest`, `TriajeEnLoteTest`, `ConfirmarElAvisoTest`, `IncidenteResourceTest`, `Publico/DenunciaEnReactTest`, `AccesibilidadPublicaTest`, `Publico/ParidadDeMarcaDeLaDenunciaTest`, `InterruptorDenunciaEnReactTest`, `WidgetsConEncabezadoConRellenoTest`, `WidgetsDelEscritorioSinCargaDiferidaTest`, `SolicitudesArcopPorVencerWidgetTest`, `VehiculosPorVencerWidgetTest`, `TableroDespachoTest`, `Consola/InterruptorDeLaConsolaTest`, `Vecino/BandejaDeRespuestasTest` (176 tests, 680 aserciones). PHPStan nivel 8 sin errores sobre `ListIncidentes.php` y dos widgets modificados. Sin build ni Playwright (memoria del servidor): las cifras del bundle salen de `public/build/manifest.json` del árbol de referencia (build del 18-nov 22:09).

**Panel**

1. **Cuatro widgets del escritorio sondean cada 5 s sin pedirlo.** `vendor/filament/widgets/src/Concerns/CanPoll.php:7` trae `$pollingInterval = '5s'` por defecto y sólo `AlertasDeLaSala.php:69` lo apaga. Los otros cuatro lo heredan (`ResumenOperativo.php:53`, `SatisfaccionDelVecino.php:30`, `SolicitudesArcopPorVencerWidget.php:43`, `VehiculosPorVencerWidget.php:49` declaran `$isLazy` pero no el sondeo). Medido: cada ciclo cuesta **4 + 4 + 2 + 2 = 12 consultas** y la vista lleva `wire:poll.5s` en los cuatro. Por cada escritorio abierto son **144 consultas por minuto** y entre 12 y 48 peticiones Livewire por minuto, según cuántas agrupe Livewire 4 en una sola petición (no lo verifiqué: hay que mirarlo en DevTools). Todas van contra **2 workers de Octane con `--max-requests=100`**, así que un escritorio abierto basta para reiniciar un worker cada pocos minutos. Las cifras de 30 días (satisfacción), de vencimientos de vehículos y de plazos ARCOP no cambian en 5 s. `ResumenOperativo` ya se refresca por Reverb (`getListeners()`, `:60-73`), igual que `Despacho.php:110-121`.
2. **Cinco `count()` separados por cada refresco de la lista de incidentes.** `IncidentesTable.php:54` refresca la lista cada 30 s (contrato de `ListaDeIncidentesSeRefrescaSolaTest`) y cada refresco recalcula las cinco pestañas: `ListIncidentes.php:44` (`todos`) y `:72` (una por etapa). Medido un `$refresh` con 12 incidentes: **11 consultas**, de las que 5 son los contadores, más el conteo de la paginación, la tabla, 3 cargas anticipadas y las opciones del filtro de tipo (`->relationship('tipo','nombre')->preload()`). Con una sola consulta agrupada por `estado` (que ya tiene índice, `2026_07_29_180001_crear_incidentes.php:49`) bajan a 7.
3. **El peso real de cada refresco es el HTML de la tabla, no el snapshot.** El snapshot de Livewire de `ListIncidentes` mide **3.957 B**: no viajan modelos ni colecciones en propiedades públicas. El HTML de la tabla mide **111 KB vacía y 26-28 KB más por fila** (≈12 KB sin los espacios de las plantillas). Con 10 filas son **~360-390 KB por refresco (≈17-18 KB con gzip) y ~2.000 elementos** que Livewire tiene que comparar cada 30 s. Casi todo sale de los botones de acción en línea de cada fila (`recordActions`, `IncidentesTable.php:285-311`): cada uno lleva su `wire:click`, un SVG y el SVG de carga. Es el riesgo real de INP en el panel. Achicarlo pide cambiar la interfaz (pasar acciones al menú «Más», o limitar las filas por página), así que queda **fuera de alcance como decisión de César**.
4. **La insignia del menú hace 2 `count()`** (`IncidenteResource.php:61-75`) en cada render completo. Con `->spa()` (`AdminPanelProvider.php:190`) eso ocurre en cada navegación, no en cada sondeo. Es poco y no se toca.
5. **Servidor.** `docker/docker-entrypoint.prod.sh:86-88` deja en caché la configuración, las rutas y los componentes de Filament, pero **no las vistas ni los eventos**. Con `--max-requests=100` (`:100`, mitigación deliberada de php2shell, que no se toca), cada worker rearranca la aplicación cada 100 peticiones. Las vistas compiladas viven en el volumen `seguridad-graneros_storage` y quedan viejas en cada despliegue, porque los fuentes de la imagen nueva son más recientes: la primera visita a cada pantalla después de desplegar paga la compilación de Blade. `docker/Caddyfile:50` ya comprime (`encode zstd br gzip`) y `:61-65` ya cachea `/build/assets/*` un año.

**Denuncia (`/denuncia` con `denuncia-en-react`)**

6. **El LCP espera al JavaScript entero.** `resources/views/publico.blade.php:75` emite `<x-inertia::app />`, que es `<script data-page>` más **un `<div id="app"></div>` vacío** (`vendor/inertiajs/inertia-laravel/src/View/Components/App.php:29`). El marco que se ve (`Marco.tsx`: marca, título, aviso de emergencia) sólo existe dentro de `<noscript>` (`:55-74`), que con JavaScript no se pinta. Hasta que React monta, la pantalla está en blanco. El JS inicial mide **411.082 B / 128.716 B gzip**: react-dom/client 221.795 / 68.958, react + Inertia 124.053 / 39.755, página `Denuncia` 49.530 / 13.815, `MapaConPin` 13.279 / 4.691 (maplibre, 1.058.723 B, ya va diferido). El CSS mide 29.772 / 6.518 y el HTML 21.840 / 5.531.
7. **El 2,77 s del CI exagera el número de producción.** El job E2E sirve con `php artisan serve` (`e2e/playwright.config.ts:38-42`), que **no comprime**: con la red de `publico-presupuesto.spec.ts` (1,6 Mbit/s ≈ 200 KB/s, 150 ms) el JS cruza en ~2,06 s, contra ~0,64 s con el gzip que Caddy aplica en producción. La causa de fondo es la misma en los dos entornos: sin JavaScript no se pinta nada. Con el marco en el HTML, el LCP queda en HTML + CSS (~30 KB) en ambos.
8. **Verificado y descartado como causa:** `publico.css` no trae `@font-face` (usa fuentes del sistema); axios no viaja en el bundle (`grep AxiosError` vacío en `public/build/assets`); la página no hace una petición diferida extra (`paginas.ts`, `eager: true`); el HTML del `<noscript>` (18,8 KB) se comprime a casi nada y con JavaScript no se analiza.

**Lo que NO es problema** (medido o leído): N+1 en las tablas (`SinLazyLoadingTest` las cuenta, y el refresco no crece por fila); el snapshot de Livewire (3,9 KB); la cronología del caso (`CronologiaDelCasoTest` ya acota sus consultas); `->spa()` está activo; Inter se sirve en local, sin Bunny; compresión y caché inmutable de `/build/assets`; MapLibre diferido; Despacho y Mapa del panel están detrás de `mapas-del-panel`.

**Choques.** T4 toca `resources/views/publico.blade.php` y `resources/css/publico.css`, que también puede tocar el plan `denuncia-tema-oscuro` si está en curso. Si ya se integró, conservar las dos cosas.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son ajustes de configuración, una memoria por petición en una página y un HTML servido de antemano. Ninguno agrega una abstracción.

## Tarea 1

**El escritorio deja de sondear cada 5 s.** Corrección de rendimiento, sin cambio de comportamiento visible ni interruptor.

Archivos: `app/Filament/Widgets/SatisfaccionDelVecino.php`, `app/Filament/Widgets/SolicitudesArcopPorVencerWidget.php`, `app/Filament/Widgets/VehiculosPorVencerWidget.php`, `app/Filament/Widgets/ResumenOperativo.php`, `tests/Feature/Panel/EscritorioSinSondeoRapidoTest.php` (nuevo), `CHANGELOG.md`.

1. En los tres primeros, justo después de `protected static bool $isLazy = false;`, agregar:
   ```php
   /** Sin sondeo: cifras de días o de 30 días no cambian cada 5 s. */
   protected ?string $pollingInterval = null;
   ```
2. En `ResumenOperativo.php`, en el mismo lugar:
   ```php
   /** Respaldo por si Reverb no entrega: el mismo ritmo que la lista de incidentes. */
   protected ?string $pollingInterval = '30s';
   ```
   Los oyentes de Reverb (`getListeners()`) no se tocan.
3. CHANGELOG, en «Cambiado»: «**El escritorio del panel ya no consulta al servidor cada 5 segundos.** Cuatro tarjetas heredaban el sondeo de 5 s de Filament: 12 consultas por ciclo por cada escritorio abierto, contra dos workers. Satisfacción, ARCOP y vehículos se actualizan al recargar; el resumen operativo sigue en vivo por Reverb, con un respaldo cada 30 s. Candado: `tests/Feature/Panel/EscritorioSinSondeoRapidoTest.php`.»

Código de referencia: `proto-rendimiento-panel-y-denuncia/widgets.diff`.

Test de aceptación (nuevo, `tests/Feature/Panel/EscritorioSinSondeoRapidoTest.php`; contra `develop`, 4 de 5 en rojo):

```php
<?php

declare(strict_types=1);

use App\Filament\Widgets\ResumenOperativo;
use App\Filament\Widgets\SatisfaccionDelVecino;
use App\Filament\Widgets\SolicitudesArcopPorVencerWidget;
use App\Filament\Widgets\VehiculosPorVencerWidget;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Livewire\Livewire;

uses(RefreshDatabase::class);

/*
 * Los widgets del escritorio heredaban el sondeo de 5 s de Filament
 * (`CanPoll::$pollingInterval = '5s'`): con el escritorio abierto, cada
 * pestaña pedía al servidor cada 5 s las cuatro tarjetas -12 consultas y
 * hasta cuatro peticiones- contra dos workers de Octane. Las cifras de 30
 * días y de vencimientos no cambian en 5 s; el resumen operativo ya se
 * entera por Reverb y conserva un respaldo de 30 s, el mismo de la lista.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->administrador = User::factory()->create();
    $this->administrador->assignRole(Roles::ADMINISTRADOR);
});

it('los widgets de cifras lentas no sondean', function (string $widget) {
    $this->actingAs($this->administrador);

    expect(Livewire::test($widget)->html())->not->toContain('wire:poll');
})->with([
    'satisfacción del vecino' => SatisfaccionDelVecino::class,
    'solicitudes ARCOP por vencer' => SolicitudesArcopPorVencerWidget::class,
    'vehículos por vencer' => VehiculosPorVencerWidget::class,
]);

it('el resumen operativo sondea cada 30 s como respaldo de Reverb, no cada 5', function () {
    $this->actingAs($this->administrador);

    $html = Livewire::test(ResumenOperativo::class)->html();

    expect($html)->toContain('wire:poll.30s')
        ->and($html)->not->toContain('wire:poll.5s');
});

it('el resumen operativo sigue escuchando a Reverb', function () {
    $this->actingAs($this->administrador);

    $oyentes = Livewire::test(ResumenOperativo::class)->instance()->getListeners();

    expect($oyentes)->toHaveKeys([
        'echo-private:central,.incidente.creado',
        'echo-private:central,.incidente.estado',
        'echo-private:central,.incidente.asignado',
    ]);
});
```

Verificación:
bash "$S/verificar.sh" rendimiento-panel-y-denuncia 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Panel/EscritorioSinSondeoRapidoTest.php'
bash "$S/verificar.sh" rendimiento-panel-y-denuncia 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Panel/EscritorioSinSondeoRapidoTest.php tests/Feature/WidgetsDelEscritorioSinCargaDiferidaTest.php tests/Feature/WidgetsConEncabezadoConRellenoTest.php tests/Feature/SolicitudesArcopPorVencerWidgetTest.php tests/Feature/VehiculosPorVencerWidgetTest.php tests/Feature/TableroDespachoTest.php tests/Feature/Consola/InterruptorDeLaConsolaTest.php'

Commit: `perf(panel): el escritorio deja de sondear cada 5 s`

## Tarea 2

**Los contadores de las pestañas de incidentes salen de una sola consulta.** Corrección de rendimiento, con los mismos números que hoy.

Archivos: `app/Filament/Resources/Incidentes/Pages/ListIncidentes.php`, `tests/Feature/PestanasDeIncidentesEnUnaConsultaTest.php` (nuevo), `CHANGELOG.md`.

1. Agregar a la clase la propiedad privada `private ?array $conteoDeEstaPeticion = null;` con `@var array<array-key, int>|null` y un docblock que diga por qué es privada: Livewire no la serializa y cada petición, incluido cada refresco, arma un componente nuevo, así que nunca sirve un número de la petición anterior. **No usar `static`, `once()` ni caché**: con Octane, el valor se filtraría entre peticiones.
2. Método privado `conteoPorEstado(): array` (`@return array<array-key, int>`):
   ```php
   return $this->conteoDeEstaPeticion ??= Incidente::query()
       ->toBase()
       ->select('estado')
       ->selectRaw('count(*) as total')
       ->groupBy('estado')
       ->pluck('total', 'estado')
       ->map(fn (mixed $total): int => (int) $total)
       ->all();
   ```
   `toBase()` aplica el scope de `SoftDeletes`, así que la papelera queda afuera igual que hoy.
3. `getTabs()`: `'todos'` usa `->badge(fn (): int => array_sum($this->conteoPorEstado()))`. `etapa()` deja de ser `static` y se llama con `$this->etapa(...)`. Su `modifyQueryUsing` queda igual y su badge pasa a ser `array_sum(array_intersect_key($this->conteoPorEstado(), array_flip(array_map(fn (EstadoIncidente $estado): string => $estado->value, $estados))))`. El docblock de `getTabs()` sigue siendo verdad: contador y contenido salen del mismo array de estados.
4. CHANGELOG, en «Cambiado»: «**La lista de incidentes hace 4 consultas menos en cada refresco de 30 s.** Los cinco contadores de las pestañas salen de una sola consulta agrupada por estado, con los mismos números. Candado: `tests/Feature/PestanasDeIncidentesEnUnaConsultaTest.php`.»

Código de referencia: `proto-rendimiento-panel-y-denuncia/ListIncidentes.diff` (PHPStan nivel 8 sin errores).

Test de aceptación (nuevo, `tests/Feature/PestanasDeIncidentesEnUnaConsultaTest.php`; contra `develop` el primero falla y los otros dos fijan que los números no cambien):

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoIncidente;
use App\Enums\OrigenIncidente;
use App\Filament\Resources\Incidentes\Pages\ListIncidentes;
use App\Models\Incidente;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Livewire\Livewire;

uses(RefreshDatabase::class);

/*
 * La lista de incidentes se refresca cada 30 s (ListaDeIncidentesSeRefrescaSolaTest)
 * y cada refresco recalculaba los cinco contadores de las pestañas con cinco
 * `count()` separados. Una sola consulta agrupada por estado da los cinco
 * números, y los números tienen que ser los mismos que antes.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);
});

/** @return list<string> */
function sqlDeLasPestanasAlRefrescar(User $usuario): array
{
    $componente = Livewire::actingAs($usuario)->test(ListIncidentes::class);

    $sql = [];
    DB::listen(function ($consulta) use (&$sql): void {
        $sql[] = $consulta->sql;
    });

    $componente->refresh();

    return $sql;
}

it('un refresco cuenta los incidentes por estado con una sola consulta agrupada', function () {
    Incidente::factory()->count(3)->create(['estado' => EstadoIncidente::Pendiente]);
    Incidente::factory()->create(['estado' => EstadoIncidente::SinConfirmar, 'origen' => OrigenIncidente::Ciudadano]);

    $sql = sqlDeLasPestanasAlRefrescar($this->operador);

    $agrupadas = array_filter($sql, fn (string $s): bool => str_contains($s, 'from `incidentes`') && str_contains($s, 'group by `estado`'));
    $porPestana = array_filter($sql, fn (string $s): bool => (bool) preg_match('/count\(\*\) as `aggregate` from `incidentes` where `estado` in/', $s));

    expect($agrupadas)->toHaveCount(1)
        ->and($porPestana)->toBe([]);
});

it('los contadores dicen lo mismo que antes, sin contar la papelera', function () {
    Incidente::factory()->count(2)->create(['estado' => EstadoIncidente::SinConfirmar, 'origen' => OrigenIncidente::Ciudadano]);
    Incidente::factory()->count(3)->create(['estado' => EstadoIncidente::Pendiente]);
    Incidente::factory()->create(['estado' => EstadoIncidente::Asignado]);
    Incidente::factory()->create(['estado' => EstadoIncidente::EnSitio]);
    Incidente::factory()->create(['estado' => EstadoIncidente::Resuelto]);
    Incidente::factory()->create(['estado' => EstadoIncidente::Cancelado]);
    Incidente::factory()->create(['estado' => EstadoIncidente::Pendiente])->delete();

    $pestanas = Livewire::actingAs($this->operador)->test(ListIncidentes::class)->instance()->getTabs();

    expect($pestanas['todos']->getBadge())->toBe('9')
        ->and($pestanas['sin_confirmar']->getBadge())->toBe('2')
        ->and($pestanas['pendientes']->getBadge())->toBe('3')
        ->and($pestanas['en_curso']->getBadge())->toBe('2')
        ->and($pestanas['cerrados']->getBadge())->toBe('2');
});

it('tras confirmar un aviso desde la tabla, el contador ya lo refleja', function () {
    $aviso = Incidente::factory()->create(['estado' => EstadoIncidente::SinConfirmar, 'origen' => OrigenIncidente::Ciudadano]);

    $componente = Livewire::actingAs($this->operador)
        ->test(ListIncidentes::class)
        ->callTableAction('confirmar', $aviso)
        ->assertHasNoTableActionErrors();

    $pestanas = $componente->instance()->getTabs();

    expect($pestanas['sin_confirmar']->getBadge())->toBe('0')
        ->and($pestanas['pendientes']->getBadge())->toBe('1');
});
```

Verificación:
bash "$S/verificar.sh" rendimiento-panel-y-denuncia 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PestanasDeIncidentesEnUnaConsultaTest.php'
bash "$S/verificar.sh" rendimiento-panel-y-denuncia 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PestanasDeIncidentesEnUnaConsultaTest.php tests/Feature/TriajeEnLoteTest.php tests/Feature/ListaDeIncidentesSeRefrescaSolaTest.php tests/Feature/SinLazyLoadingTest.php tests/Feature/ConfirmarElAvisoTest.php tests/Feature/IncidenteResourceTest.php'

Commit: `perf(panel): un solo conteo por estado para las pestañas de incidentes`

## Tarea 3

**El arranque de producción deja también las vistas y los eventos en caché.** Corrección de rendimiento. No se toca `--max-requests=100`.

Archivos: `docker/docker-entrypoint.prod.sh`, `tests/Feature/CachesDeArranqueEnProduccionTest.php` (nuevo), `CHANGELOG.md`.

1. En `docker/docker-entrypoint.prod.sh`, inmediatamente después de `como_app php artisan filament:optimize || true` (`:88`), agregar con su comentario:
   ```sh
   # Vistas y eventos, también en caché. Octane corre con --max-requests=100
   # (mitigación del CVE de php2shell): cada worker se reinicia cada 100
   # peticiones y vuelve a arrancar la aplicación, así que lo que se descubre al
   # arrancar se paga muchas veces al día. Las vistas compiladas viven en el
   # volumen de storage y quedan viejas en cada despliegue: sin esto, la primera
   # visita a cada pantalla después de desplegar paga la compilación de Blade.
   # `|| true`, igual que filament:optimize: sin la caché el sistema arranca igual.
   como_app php artisan view:cache || true
   como_app php artisan event:cache || true
   ```
2. CHANGELOG, en «Cambiado»: «**Producción deja en caché las vistas y los eventos al arrancar** (`view:cache`, `event:cache`): la primera visita a cada pantalla después de un despliegue ya no compila Blade, y los workers de Octane, que se reinician cada 100 peticiones, arrancan con menos trabajo. Candado: `tests/Feature/CachesDeArranqueEnProduccionTest.php`.»

Código de referencia: `proto-rendimiento-panel-y-denuncia/entrypoint.diff`.

Test de aceptación (nuevo, `tests/Feature/CachesDeArranqueEnProduccionTest.php`; contra `develop`, 2 en rojo):

```php
<?php

declare(strict_types=1);

/*
 * El entrypoint de producción deja en caché todo lo que la aplicación descubre
 * al arrancar. Con --max-requests=100 cada worker de Octane rearranca cada
 * 100 peticiones, así que lo que no está en caché se recalcula muchas veces al
 * día. Se lee el texto: la suite no levanta el contenedor.
 */
function ordenesDelEntrypointDeProduccion(): string
{
    $guion = (string) file_get_contents(base_path('docker/docker-entrypoint.prod.sh'));

    return implode("\n", array_filter(array_map(
        fn (string $linea): string => trim((string) preg_replace('/^\s*#.*$/', '', $linea)),
        explode("\n", $guion),
    )));
}

it('cachea configuración, rutas, vistas y eventos antes de arrancar Octane', function (string $orden) {
    $ordenes = ordenesDelEntrypointDeProduccion();
    $posicion = strpos($ordenes, "como_app php artisan {$orden}");

    expect($posicion)->not->toBeFalse("falta `php artisan {$orden}` en el entrypoint de producción")
        ->and($posicion)->toBeLessThan((int) strpos($ordenes, 'octane:start'));
})->with(['config:cache', 'route:cache', 'view:cache', 'event:cache']);

it('no toca la mitigación de --max-requests', function () {
    expect(ordenesDelEntrypointDeProduccion())->toContain('--max-requests=100');
});
```

Verificación:
bash "$S/verificar.sh" rendimiento-panel-y-denuncia 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CachesDeArranqueEnProduccionTest.php'
bash "$S/verificar.sh" rendimiento-panel-y-denuncia 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CachesDeArranqueEnProduccionTest.php tests/Feature/MigracionesNoAutomaticasEnProduccionTest.php tests/Unit/MitigacionPhp2ShellTest.php'

Commit: `perf(despliegue): vistas y eventos en caché al arrancar producción`

## Tarea 4

**`/denuncia` en React llega con el marco ya dibujado.** El servidor escribe la raíz de Inertia a mano, igual que `<x-inertia::app />`, y deja dentro del `<div id="app">` el `x-denuncia.marco` que ya existe. React lo reemplaza entero en su primer commit (`createRoot` vacía el contenedor al montar). Así el LCP (título, texto del hero, aviso de emergencia) deja de esperar los 411 KB de JavaScript. Es una corrección de rendimiento sobre una pantalla que ya está detrás de `denuncia-en-react` (apagado): no lleva interruptor propio. No cambia el Blade sin JavaScript (`/denuncia` con el interruptor apagado ni `/denuncia/sin-javascript`).

Archivos: `resources/views/publico.blade.php`, `resources/css/publico.css`, `tests/Feature/Publico/EsqueletoDeLaDenunciaTest.php` (nuevo), `e2e/tests/publico-esqueleto.spec.ts` (nuevo), `e2e/tests/publico-presupuesto.spec.ts`, `docs/PENDIENTE.md`, `CHANGELOG.md`.

1. `publico.blade.php`: reemplazar el bloque `<noscript>…</noscript>` + `<x-inertia::app />` (`:55-75`) por lo que trae `proto-rendimiento-panel-y-denuncia/publico.blade.diff`:
   - `@php($conEsqueleto = isset($formulario) && (($page['props']['recibida'] ?? null) === null))`. La confirmación con folio no lleva el marco del formulario.
   - `<script data-page="app" type="application/json">{!! json_encode($page, JSON_HEX_TAG) !!}</script><div id="app">…</div>`, igual que `App.php:29` y con la misma bandera `JSON_HEX_TAG`, que impide cerrar el `<script>` desde un prop. Sin espacios entre `</script>` y `<div`. SSR no se usa en este sistema.
   - Con `$conEsqueleto`, dentro del div va `<x-denuncia.marco :url-sitio :url-ingreso :url-consulta>`, y en su `main` van: (a) `<noscript>` con `@include('denuncia.partials.formulario-sin-javascript')` y el párrafo «También puedes usar la versión sin JavaScript de esta página», el mismo texto de hoy; (b) `<div class="sp-reserva-formulario"><p class="text-sm text-[var(--sp-gris)]">Cargando el formulario. Si no aparece, usa la <a class="text-[var(--sp-acc-d)] underline" href="{{ route('denuncia.sin-js') }}">versión sin JavaScript</a>.</p></div>`.
   - Sin `$conEsqueleto`, el `<div id="app">` queda vacío y se conserva el `<noscript>` de hoy, con marco y formulario.
   - Actualizar los comentarios Blade de la vista: el marco ya no vive sólo en el `<noscript>`. Sin un `<script>` ni un `style=""` en línea, porque la CSP es la de siempre.
2. `publico.css`, al final:
   ```css
   /*
    * Lugar del formulario mientras React monta (ver publico.blade.php): con
    * JavaScript ocupa la pantalla para que la grilla, el lateral y el pie no
    * salten cuando llega el formulario (CLS); sin JavaScript no ocupa nada,
    * porque ahí el formulario es el del <noscript>.
    */
   .sp-reserva-formulario {
       display: none;
   }

   @media (scripting: enabled) {
       .sp-reserva-formulario {
           display: block;
           min-height: 100dvh;
       }
   }
   ```
3. `e2e/tests/publico-presupuesto.spec.ts:63`: el mensaje del LCP incluye el nodo medido, `` `LCP de ${ruta} en 4G lenta (elemento: ${metricas.lcpNodo ?? 'sin dato'})` ``. Así la próxima corrida dice cuál es el elemento. **No** bajar `TECHO_LCP_MS` en esta tarea (ver Fuera de alcance).
4. `e2e/tests/publico-esqueleto.spec.ts` (nuevo, código abajo).
5. `docs/PENDIENTE.md:393`: dejar dicho que el LCP ya no espera al JavaScript (marco servido en el HTML) y que el CI mide sin compresión (`php artisan serve`): 411 KB contra 129 KB con el gzip de Caddy en producción. El techo de 3,0 s se revisa después de 4 corridas de CI con este cambio.
6. CHANGELOG, en «Cambiado»: «**La denuncia en React se pinta antes.** El título, la marca y el aviso de emergencia llegan dibujados desde el servidor y no esperan al JavaScript (~129 KB comprimidos); React los reemplaza al montar. Si el JavaScript no carga, la página ofrece la versión sin JavaScript en vez de quedar en blanco. Candados: `tests/Feature/Publico/EsqueletoDeLaDenunciaTest.php`, `e2e/tests/publico-esqueleto.spec.ts`.»

Test de aceptación Pest (nuevo, `tests/Feature/Publico/EsqueletoDeLaDenunciaTest.php`; contra `develop` 3 de 6 en rojo, y los otros 3 fijan lo que no puede romperse):

```php
<?php

declare(strict_types=1);

use App\Models\TipoIncidente;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

/*
 * El LCP de /denuncia en React esperaba al JavaScript: la página llegaba con
 * un <div id="app"> vacío y no se pintaba nada hasta que React montaba
 * (~411 KB de JS sin comprimir). El marco -marca, título, aviso de
 * emergencia- es HTML estático que el servidor ya sabe dibujar
 * (x-denuncia.marco): va DENTRO del div de Inertia y React lo reemplaza en su
 * primer commit.
 */
beforeEach(function () {
    Feature::activate('denuncia-en-react');
    TipoIncidente::factory()->create(['activo' => true, 'visible_ciudadano' => true, 'nombre' => 'Ruidos molestos']);
});

/** Lo que queda entre `<div id="app">` y el cierre del body. */
function contenidoDeLaRaizDeInertia(string $html): string
{
    $inicio = strpos($html, '<div id="app">');

    expect($inicio)->not->toBeFalse('no está el <div id="app"> de Inertia');

    return substr($html, (int) $inicio, (int) strrpos($html, '</body>') - (int) $inicio);
}

it('el título y el aviso de emergencia llegan dibujados dentro de la raíz de Inertia', function () {
    $html = (string) $this->get('/denuncia')->assertOk()->getContent();
    $raiz = contenidoDeLaRaizDeInertia($html);

    expect($raiz)->toMatch('/<h1[^>]*>\s*Denuncia ciudadana\s*<\/h1>/')
        ->and($raiz)->toContain('¿Es una emergencia ocurriendo ahora?')
        ->and($raiz)->toContain('href="tel:133"');
});

it('la página sigue llevando el estado de Inertia, intacto y antes de la raíz', function () {
    $html = (string) $this->get('/denuncia')->assertOk()->getContent();

    expect(preg_match('/<script data-page="app" type="application\/json">(.*?)<\/script><div id="app">/s', $html, $partes))->toBe(1);

    $pagina = json_decode($partes[1], true, flags: JSON_THROW_ON_ERROR);

    expect($pagina['component'])->toBe('Denuncia')
        ->and($pagina['props'])->toHaveKey('formulario');
});

it('sin JavaScript el formulario sigue dentro del único main', function () {
    $html = (string) $this->get('/denuncia')->assertOk()->getContent();
    $raiz = contenidoDeLaRaizDeInertia($html);

    expect(preg_match_all('/<main[\s>]/i', $html))->toBe(1)
        ->and(preg_match_all('/<h1[\s>]/i', $html))->toBe(1)
        ->and($raiz)->toMatch('/<main[^>]*>.*<noscript>.*<form[^>]*method="POST".*<\/noscript>.*<\/main>/s');
});

it('mientras carga React ofrece la versión sin JavaScript', function () {
    $raiz = contenidoDeLaRaizDeInertia((string) $this->get('/denuncia')->assertOk()->getContent());

    expect($raiz)->toContain('class="sp-reserva-formulario"')
        ->and($raiz)->toContain('href="'.route('denuncia.sin-js').'"');
});

it('la confirmación con folio no lleva el marco del formulario', function () {
    $html = (string) $this->withSession(['folio' => 'DEN-2026-000123', 'mensaje' => 'Recibimos tu aviso.'])
        ->get('/denuncia')
        ->assertOk()
        ->getContent();

    expect($html)->toContain('<div id="app"></div>')
        ->and($html)->not->toContain('sp-reserva-formulario');
});

it('con el interruptor apagado se sirve el Blade de siempre, sin raíz de Inertia', function () {
    Feature::deactivate('denuncia-en-react');

    $html = (string) $this->get('/denuncia')->assertOk()->getContent();

    expect($html)->not->toContain('data-page')
        ->and($html)->not->toContain('<div id="app">');
});
```

Test de aceptación Playwright (nuevo, `e2e/tests/publico-esqueleto.spec.ts`; corre en la Tarea final con `seg-e2e.sh`):

```ts
import { expect, test } from '@playwright/test';

import { enLaAplicacion } from './tinker';

/**
 * El marco de la denuncia llega dibujado desde el servidor (publico.blade.php)
 * y React lo reemplaza al montar. Dos cosas que sólo se ven en un navegador:
 * sin el bundle la página no queda en blanco, y con el bundle no queda nada
 * duplicado del marco del servidor.
 */
test.use({ storageState: { cookies: [], origins: [] } });

function denunciaEnReactEncendida(): boolean {
  return enLaAplicacion(
    'echo Laravel\\Pennant\\Feature::active("denuncia-en-react") ? "ENCENDIDA" : "APAGADA";',
  ).trim() === 'ENCENDIDA';
}

test('si el JavaScript no llega, se ve el marco y la salida a la versión sin JavaScript', async ({ page }) => {
  test.skip(!denunciaEnReactEncendida(), 'Interruptor «denuncia-en-react» apagado: no hay pantalla React que medir.');

  await page.route('**/build/assets/**/*.js', (ruta) => ruta.abort());
  await page.goto('/denuncia');

  await expect(page.getByRole('heading', { level: 1, name: 'Denuncia ciudadana' })).toBeVisible();
  await expect(page.getByRole('link', { name: 'versión sin JavaScript' })).toBeVisible();
});

test('con el JavaScript, React reemplaza el marco sin duplicarlo', async ({ page }) => {
  test.skip(!denunciaEnReactEncendida(), 'Interruptor «denuncia-en-react» apagado: no hay pantalla React que medir.');

  await page.goto('/denuncia');
  await page.waitForLoadState('networkidle');

  await expect(page.locator('textarea').first()).toBeVisible();
  await expect(page.getByRole('heading', { level: 1 })).toHaveCount(1);
  await expect(page.locator('main')).toHaveCount(1);
  await expect(page.locator('.sp-reserva-formulario')).toHaveCount(0);
});
```

Verificación:
bash "$S/verificar.sh" rendimiento-panel-y-denuncia 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/EsqueletoDeLaDenunciaTest.php'
bash "$S/verificar.sh" rendimiento-panel-y-denuncia 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/EsqueletoDeLaDenunciaTest.php tests/Feature/Publico/DenunciaEnReactTest.php tests/Feature/AccesibilidadPublicaTest.php tests/Feature/Publico/ParidadDeMarcaDeLaDenunciaTest.php tests/Feature/InterruptorDenunciaEnReactTest.php tests/Feature/AntiabusoDenunciaTest.php'

Commit: `perf(denuncia): el marco llega dibujado y el LCP no espera al JavaScript`

## Tarea final

Cada comando con bash "$S/verificar.sh" rendimiento-panel-y-denuncia final '<cmd>':
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
npm run test:js
node --test tests/js/*.test.js
npx tsc --noEmit
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .
bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" preparar
bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" probar tests/publico-esqueleto.spec.ts tests/publico-presupuesto.spec.ts tests/publico-accesibilidad.spec.ts tests/publico-comprobante.spec.ts tests/publico-denuncia-pwa.spec.ts tests/publico-sin-filtracion.spec.ts tests/panel-spa.spec.ts
bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" bajar

## Fuera de alcance

- **Peso del HTML de la tabla de incidentes** (26-28 KB por fila, ~2.000 elementos con 10 filas, rearmados cada 30 s): pasar acciones de fila al menú «Más» o limitar las filas por página cambia la interfaz del operador. Decisión de César.
- **Cambiar el sondeo de 30 s de la lista por oyentes de Reverb**, con un sondeo largo de respaldo: cambia el contrato de `ListaDeIncidentesSeRefrescaSolaTest` (prueba en terreno del 18-nov). Decisión de César.
- **Bajar `TECHO_LCP_MS` del CI a 2.500 ms**: recién después de 4 corridas de CI con la Tarea 4 y con el elemento LCP ya informado por el mensaje nuevo.
- **Medir el LCP del CI con compresión** (servir los assets del E2E con Caddy/FrankenPHP y no con `php artisan serve`): es un cambio de infraestructura del CI.
- **Escudo de 47 KB** (`public/vendor/muni-ui/logo-graneros.png`, 180×180 dibujado a 22-38 px), igual en todo el ecosistema y vigilado por varios tests de marca: una versión liviana se publica en `laravel-muni-ui`, no acá.
- **Cabeceras de caché de `/js/filament`, `/css/filament`, `/fonts/filament` y `/vendor`**: con `->spa()` las cargas completas del panel son pocas, y `/vendor` no lleva versión en la URL, así que cachearlo arriesga servir CSS viejo después de un despliegue. No se toca sin medir antes.
- **Más workers de Octane** (`OCTANE_WORKERS`, hoy 2 por el `mem_limit`) y la configuración de OPcache de la imagen base municipal: se deciden con las mediciones de producción.
- La PWA del vecino (`vecino.blade.php`) reutiliza la página `Denuncia`, pero su raíz no se toca acá.
- Insignia del menú (2 `count()` por navegación) y opciones del filtro de tipo (1 consulta por refresco): ganancia marginal.

PLAN_LISTO
