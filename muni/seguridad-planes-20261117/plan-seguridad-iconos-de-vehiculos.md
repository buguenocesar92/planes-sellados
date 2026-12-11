# Plan

Dibujar cada patrulla en los mapas de la central (sala, mapa en segunda pantalla, muro y «Mapa operativo» del panel) como el vehículo de su registro (auto, moto o bicicleta) visto desde arriba y girado hacia donde avanza, detrás del interruptor Pennant `iconos-de-vehiculos` apagado por defecto. Sin migración, sin APK nuevo y sin datos personales nuevos.

## Diagnóstico

**BASE OBLIGATORIA: `feature/claude-rendimiento-consola-20261119` (HEAD `e69a2049`), no `develop`.** Esa rama ya contiene `posiciones-en-vivo` hasta `9744e62b` y reescribe exactamente lo que este plan toca: el efecto de marcadores de `MapaVivo.tsx` (dependencias partidas, `:777`), `store.ts`, `useSalaEnVivo.ts`, `buferDePosiciones.ts`, `resources/js/mapa.js` (+153/−) y `VehiculoActualizoPosicion.php`. Sobre `develop` (`96673caf`) los diffs de abajo no aplican. Crear el worktree con `git worktree add /tmp/ai-worktrees/seguridad-iconos-de-vehiculos-b -b feature/claude-iconos-de-vehiculos-20261119 feature/claude-rendimiento-consola-20261119` (o rebasar la rama vacía actual sobre esa base) y mergear a `develop` **después** de rendimiento-consola. Los 10 commits de `feature/claude-posiciones-en-vivo-20261118` posteriores (`c0600407` y anteriores, terreno + `store.ts`) no tocan estos archivos salvo `store.ts`, que este plan no modifica. Todas las líneas citadas son de `e69a2049`.

- **El tipo no se detecta: ya viaja desde el registro.** `app/Data/Consola/Sala/PatrullaDeSalaData.php:17-19` (`tipo`, `tipo_label`, de `Vehiculo.tipo` → `App\Enums\TipoVehiculo` auto/moto/bicicleta), generado en `resources/js/consola/types/generated.d.ts` (`PatrullaDeSalaData.tipo`), y `app/Events/VehiculoActualizoPosicion.php:84-85`. `tests/Feature/Consola/SalaDataTest.php:93-116` fija la lista cerrada de claves. Detectarlo por velocidad queda descartado: una moto en un taco anda como un auto y un auto en la avenida como una moto; contradiría el registro de flota.
- **Los marcadores no son genéricos**: ya dibujan la silueta DE LADO del tipo en un círculo del color del estado (`resources/js/consola/sala/iconos.ts:59-73`, `marcadores.ts:521-561`; panel `resources/js/mapa.js:83-93` y `:898-939`). Falta la vista cenital y el giro.
- **No hay rumbo en ninguna parte**: `PosicionVehiculo::$fillable` (`app/Models/PosicionVehiculo.php:42`) no lo tiene, el evento no lo lleva y la app de terreno no lo manda. Se calcula en el navegador entre el ancla y la posición nueva, con umbral de 20 m (diseño §Decisiones 1). Ya existe un `rumboEntre` en `resources/app-terreno/ui/CroquisDelDestino.tsx:9-16`, pero vive en el bundle del APK: se escribe uno en `resources/js/geo/` (compartido por sala y panel, igual que `geo/limiteComunal.ts`, que `mapa.js:13` ya importa).
- **Dónde se dibujan patrullas**: `MapaVivo.tsx` (sala vía `MapaDeLaSala.tsx:682`, segunda pantalla vía `SalaMapa.tsx:71`, muro `Muro.tsx:254`) y `mapa.js` (panel, oculto tras `mapas-del-panel`, apagado). La reproducción (`elementoDeMovilReproducido`, `ReproduccionDeIncidente.tsx:190`) y la app de terreno (sólo `CroquisDelDestino`, sin marcadores de patrulla) quedan fuera.
- **Regla de `marcadores.ts:4-8`**: la raíz del marcador no lleva transformación propia (MapLibre escribe su `translate`): el giro va en el hijo del ícono. El mapa de la sala se puede girar (`NavigationControl`, `MapaVivo.tsx:73`): el giro en pantalla es `rumbo − getBearing()` y se reorienta en `rotate`.
- **El interruptor llega por la prop compartida `app`** (`app/Http/Middleware/HandleInertiaRequests.php:108-116`, tipada a mano en `resources/js/consola/types/inertia.d.ts:33-42` como ya se hace con `demostracion`; no es una Data class). `tests/Feature/Consola/MarcaDeLaConsolaTest.php:59` fija las claves de `app`: se actualiza. Al panel, `@js(...)` en `resources/views/filament/pages/mapa-operativo.blade.php:13-27`. `InterruptoresDeFeaturesTest.php:50-68` exige que la feature declarada se lea en código: la leen el middleware y el Blade.
- **Rendimiento**: `poner()` (`MapaVivo.tsx:625-646`) reutiliza el marcador si la clave no cambia y sólo lo desliza; el giro escribe un `transform` en el hijo existente y sólo si cambió (`aplicarRumbo`). El rastro se lee por ref: el plan rendimiento-consola sacó `rastros` de las dependencias del efecto de marcadores (`MapaVivo.rendimiento.test.tsx` lo cobra y sigue verde con este cambio, comprobado).
- **Leyenda**: `LEYENDA_DEL_MAPA` (`marcadores.ts:763`) es constante y la recorre `LeyendaDelMapa.tsx:39`; `LeyendaDelMapaAlDiaTest.php:83-91` compara etiquetas de `ICONO_DE_VEHICULO` con `TipoVehiculo::label()` leyendo el TS con regex: la tabla nueva usa el mismo formato y se suma al test.

Comprobado en un prototipo fuera del repo sobre `e69a2049` (`scratchpad/proto-iconos-de-vehiculos/` y copia `scratchpad/wt-iconos/`): todos los Vitest de abajo en verde (más `vitest run resources/js/consola resources/js/geo`: 1077 verdes; sólo `sla.test.ts` falla en el prototipo por un fixture de `tests/` no copiado), `tsc --noEmit` sin errores nuevos, y los Pest de las Tareas 1 y 3 verdes con `seg-test.sh` (rojo comprobado: sin el cambio del middleware fallan 6 casos). No corridos: PHPStan, Pint, Playwright.

Diseño: `docs/superpowers/specs/2026-11-19-iconos-de-vehiculos-design.md` (se crea en la Tarea 6 desde el diseño entregado).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Una función pura (rumbo con umbral), una tabla más de íconos y un parámetro más en las funciones que dibujan: sin jerarquías ni estrategias nuevas.

## Tarea 1

**El interruptor `iconos-de-vehiculos` nace apagado y llega a la sala, la segunda pantalla, el muro y el mapa del panel como un booleano; el tipo sigue viajando sin claves nuevas.**

Archivos: `config/features.php`, `app/Http/Middleware/HandleInertiaRequests.php`, `resources/views/filament/pages/mapa-operativo.blade.php`, `tests/Feature/Consola/MarcaDeLaConsolaTest.php`, `tests/Feature/Consola/IconosDeVehiculosTest.php` (nuevo), `tests/Feature/IconosDeVehiculosEnElPanelTest.php` (nuevo).

Reglas: `Feature::active()` dentro de un closure (Inertia lo resuelve por respuesta; mismo patrón que `auth.usuario`). El muro también lo recibe (no es dato de nadie). Ninguna clave nueva en `PatrullaDeSalaData` ni en `VehiculoActualizoPosicion`. Sin migración. El Blade del panel aún no lo usa (`mapa.js` lo lee en la Tarea 5; un parámetro de más en `mapaOperativo({...})` se ignora).

Implementación (aplicar tal cual):

```diff
--- a/config/features.php
+++ b/config/features.php
@@ -128,4 +128,14 @@
     // `php artisan feature boton-de-emergencia apagada`.
     'boton-de-emergencia' => true,
 
+    // Los móviles en los mapas de la central (sala, mapa en segunda pantalla,
+    // muro y «Mapa operativo» del panel) vistos desde arriba -auto, moto o
+    // bicicleta, según el tipo del registro del vehículo- y girados hacia
+    // donde avanzan, con el rumbo calculado en el navegador entre las dos
+    // últimas posiciones (sin migración ni APK nuevo). Nace APAGADO: apagado,
+    // el marcador de siempre. Se enciende y se apaga sin redeploy con
+    // `php artisan feature iconos-de-vehiculos encendida|apagada`; las
+    // pantallas lo toman al recargar.
+    'iconos-de-vehiculos' => false,
+
 ];
```

```diff
--- a/app/Http/Middleware/HandleInertiaRequests.php
+++ b/app/Http/Middleware/HandleInertiaRequests.php
@@ -7,6 +7,7 @@
 use App\Data\Consola\UsuarioDeConsolaData;
 use App\Models\User;
 use App\Support\Demo\EntornoDeDemo;
+use Laravel\Pennant\Feature;
 use Closure;
 use Illuminate\Http\Request;
 use Inertia\Inertia;
@@ -113,6 +114,9 @@
                 // 404. En producción el entorno corta antes de consultar el
                 // interruptor. El muro no saluda a nadie: siempre false.
                 'demostracion' => ! $esElMuro && $this->ofreceDemostracion($request),
+                // Interruptor `iconos-de-vehiculos`: un booleano del sistema,
+                // igual para todos y también para el muro. No es dato de nadie.
+                'iconos_de_vehiculos' => fn (): bool => Feature::active('iconos-de-vehiculos'),
             ],
 
             /*
```

```diff
--- a/resources/views/filament/pages/mapa-operativo.blade.php
+++ b/resources/views/filament/pages/mapa-operativo.blade.php
@@ -24,6 +24,8 @@
                  no mostrar un botón que va a rebotar: el permiso de verdad se
                  comprueba en el servidor, dentro de la acción. --}}
             puedeDespachar: @js(auth()->user()?->can('despachar_incidente') === true),
+            {{-- Interruptor `iconos-de-vehiculos`: móviles vistos desde arriba y girados. --}}
+            iconosDeVehiculos: @js(\Laravel\Pennant\Feature::active('iconos-de-vehiculos')),
         })"
         class="space-y-3"
     >
```

Test existente actualizado:

```diff
--- a/tests/Feature/Consola/MarcaDeLaConsolaTest.php
+++ b/tests/Feature/Consola/MarcaDeLaConsolaTest.php
@@ -45,7 +45,7 @@
     return $pagina['props']['app'];
 }
 
-it('app lleva exactamente nombre, marca y demostración, y la marca exactamente escudo, sistema e institución', function () {
+it('app lleva exactamente nombre, marca, demostración e iconos de vehículos, y la marca exactamente escudo, sistema e institución', function () {
     $app = appCompartidaEnLaSala();
 
     $claves = array_keys($app);
@@ -54,11 +54,13 @@
     sort($deLaMarca);
 
     // `demostracion` entró con la barra de la sala (que ya no pide el modo
-    // demostración donde no existe): la lista sigue siendo cerrada, sólo
-    // creció con la clave que el servidor manda.
-    expect($claves)->toBe(['demostracion', 'marca', 'nombre'])
+    // demostración donde no existe) e `iconos_de_vehiculos` con el interruptor
+    // del mismo nombre: la lista sigue siendo cerrada, sólo creció con las
+    // claves que el servidor manda, dos booleanos del sistema.
+    expect($claves)->toBe(['demostracion', 'iconos_de_vehiculos', 'marca', 'nombre'])
         ->and($deLaMarca)->toBe(['escudo', 'institucion', 'sistema'])
-        ->and($app['demostracion'])->toBeFalse();
+        ->and($app['demostracion'])->toBeFalse()
+        ->and($app['iconos_de_vehiculos'])->toBeFalse();
 });
 
 it('la marca dice lo mismo que la portada y el escudo es un archivo del mismo origen', function () {
```

`tests/Feature/Consola/IconosDeVehiculosTest.php` (nuevo, completo):

```php
<?php

declare(strict_types=1);

use App\Data\Consola\Sala\PatrullaDeSalaData;
use App\Enums\RolOcupante;
use App\Enums\TipoVehiculo;
use App\Events\VehiculoActualizoPosicion;
use App\Http\Middleware\HandleInertiaRequests;
use App\Models\Turno;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Inertia\Testing\AssertableInertia;
use Laravel\Pennant\Feature;

/*
 * Interruptor `iconos-de-vehiculos` (spec
 * docs/superpowers/specs/2026-11-19-iconos-de-vehiculos-design.md): los mapas
 * de la central dibujan cada móvil visto desde arriba según el TIPO del
 * registro del vehículo -no se detecta- y lo giran hacia donde avanza, con el
 * rumbo calculado en el navegador. Del servidor sólo sale un booleano y el
 * tipo que ya viajaba: ningún dato personal nuevo y ninguna clave nueva en la
 * patrulla ni en la posición en vivo.
 */
uses(RefreshDatabase::class);

covers(HandleInertiaRequests::class);

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
});

it('nace apagado', function () {
    expect(config('features.iconos-de-vehiculos'))->toBeFalse()
        ->and(Feature::active('iconos-de-vehiculos'))->toBeFalse();
});

it('la sala, su mapa en otra pantalla y el muro reciben el interruptor en app', function (bool $encendido, string $url, string $componente) {
    if ($encendido) {
        Feature::activate('iconos-de-vehiculos');
    }

    $this->actingAs(usuarioConRol(Roles::OPERADOR))
        ->get($url)
        ->assertOk()
        ->assertInertia(fn (AssertableInertia $pagina) => $pagina
            ->component($componente)
            ->where('app.iconos_de_vehiculos', $encendido));
})->with([
    'apagado' => false,
    'encendido' => true,
])->with([
    'sala' => ['/consola/sala', 'Sala'],
    'mapa en otra pantalla' => ['/consola/sala/mapa', 'SalaMapa'],
    'muro' => ['/consola/muro', 'Muro'],
]);

it('el tipo del registro viaja tal cual en la patrulla de la sala, sin claves nuevas', function (TipoVehiculo $tipo) {
    $vehiculo = Vehiculo::factory()->create(['codigo' => 'M-09', 'tipo' => $tipo, 'ultima_lat' => -34.07, 'ultima_lng' => -70.73]);
    $turno = Turno::abrir([[usuarioConRol(Roles::PATRULLERO), RolOcupante::Conductor]], $vehiculo, usuarioConRol(Roles::OPERADOR));

    $datos = PatrullaDeSalaData::fromTurno($turno->refresh())->toArray();

    expect($datos['tipo'])->toBe($tipo->value)
        ->and($datos['tipo_label'])->toBe($tipo->label())
        // La misma lista cerrada de SalaDataTest: el interruptor no agrega nada.
        ->and(array_keys($datos))->toBe(['turno_id', 'codigo', 'tipo', 'tipo_label', 'estado_despacho', 'estado_label', 'estado_despacho_para_mostrar', 'latitud', 'longitud', 'actualizado_en', 'incidente_id', 'en_panico']);
})->with([TipoVehiculo::Auto, TipoVehiculo::Moto, TipoVehiculo::Bicicleta]);

it('la posición en vivo lleva el tipo y no lleva rumbo ni nada de quien conduce', function () {
    Feature::activate('iconos-de-vehiculos');
    $patrullero = usuarioConRol(Roles::PATRULLERO);
    $vehiculo = Vehiculo::factory()->create(['tipo' => TipoVehiculo::Moto, 'ultima_lat' => -34.07, 'ultima_lng' => -70.73]);
    $turno = Turno::abrir([[$patrullero, RolOcupante::Conductor]], $vehiculo, usuarioConRol(Roles::OPERADOR));

    $carga = (new VehiculoActualizoPosicion($vehiculo, $turno))->broadcastWith();

    expect($carga['tipo'])->toBe('moto')
        ->and(array_keys($carga))->toBe(['id', 'codigo', 'tipo', 'tipo_label', 'estado', 'estado_label', 'estado_despacho_para_mostrar', 'turno_id', 'latitud', 'longitud', 'actualizado_en'])
        ->and(json_encode($carga))->not->toContain($patrullero->name)
        ->and(json_encode($carga))->not->toContain((string) $patrullero->email);
});
```

`tests/Feature/IconosDeVehiculosEnElPanelTest.php` (nuevo, completo):

```php
<?php

declare(strict_types=1);

use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;

/*
 * «Mapa operativo» del panel (oculto tras `mapas-del-panel`) con el
 * interruptor `iconos-de-vehiculos`: el Blade le pasa el booleano a
 * `mapaOperativo()` (`resources/js/mapa.js`). El dibujo y el giro los cobra
 * `resources/js/geo/mapaDelPanel.iconos.test.ts`.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
    Feature::activate('mapas-del-panel');
});

it('el mapa del panel recibe el interruptor, apagado por defecto', function (bool $encendido) {
    if ($encendido) {
        Feature::activate('iconos-de-vehiculos');
    }

    $this->actingAs(usuarioConRol(Roles::SUPERVISOR))
        ->get('/admin/mapa')
        ->assertOk()
        ->assertSee('iconosDeVehiculos: '.($encendido ? 'true' : 'false'), false);
})->with(['apagado' => false, 'encendido' => true]);
```

Verificación:

```bash
bash "$S/verificar.sh" iconos-de-vehiculos 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/IconosDeVehiculosTest.php tests/Feature/IconosDeVehiculosEnElPanelTest.php'
bash "$S/verificar.sh" iconos-de-vehiculos 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/IconosDeVehiculosTest.php tests/Feature/IconosDeVehiculosEnElPanelTest.php tests/Feature/Consola/MarcaDeLaConsolaTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/MapasDelPanelTest.php tests/Feature/Consola/SalaDataTest.php'
```

Commit: `feat(consola): interruptor iconos-de-vehiculos, apagado, que llega a los mapas de la central`

## Tarea 2

**El rumbo de un móvil, calculado en el navegador con umbral contra el ruido del GPS y quieto cuando está detenido.**

Archivos: `resources/js/geo/rumbo.ts` (nuevo), `resources/js/geo/rumbo.test.ts` (nuevo). Puro: sin DOM, sin reloj, sin red. Lo usan la sala (Tarea 4) y el panel (Tarea 5). `UMBRAL_DE_GIRO_M = 20`. `orientar()` devuelve el MISMO objeto bajo el umbral (el ancla no avanza: el ruido no se acumula). `giroContinuo()` gira por el lado corto.

`resources/js/geo/rumbo.ts` (nuevo, completo):

```ts
/*
 * Hacia dónde avanza un móvil, calculado en el navegador con sus dos últimas
 * posiciones separadas por al menos `UMBRAL_DE_GIRO_M`.
 *
 * El GPS no trae rumbo: ni el plugin de terreno lo envía ni
 * `posiciones_vehiculo` lo guarda, y `VehiculoActualizoPosicion` lleva sólo
 * latitud y longitud. Calcularlo acá no pide migración, ni APK, ni un campo
 * más por el cable.
 *
 * Puro: sin reloj, sin DOM y sin red. Lo usan la sala, el muro y el mapa del
 * panel (`resources/js/mapa.js`).
 */

export type Punto = { lat: number; lng: number };

/**
 * Bajo esta distancia el móvil no gira: el error del GPS de un teléfono en la
 * calle anda en 5–10 m, así que dos lecturas de un móvil detenido pueden
 * quedar a ~20 m una de otra. La app de terreno, además, sólo manda un punto
 * cada 25 m (`distanceFilter`), así que en movimiento real el umbral no se nota.
 */
export const UMBRAL_DE_GIRO_M = 20;

/**
 * El rumbo vigente de un móvil. `ancla` es la última posición desde la que se
 * calculó (no la última recibida: si se mueve poco, el ancla no avanza y el
 * ruido no se acumula). `grados`: 0 = norte, 90 = este; null mientras no se
 * haya movido lo suficiente. `giro`: el mismo ángulo, pero continuo -puede
 * pasar de 360 o bajar de 0- para que la animación gire por el lado corto.
 */
export type Orientacion = { ancla: Punto; grados: number | null; giro: number | null };

const RADIO_DE_LA_TIERRA_M = 6_371_000;
const aRadianes = (grados: number): number => (grados * Math.PI) / 180;

/** Distancia en metros (haversine). */
export function distanciaM(a: Punto, b: Punto): number {
    const dLat = aRadianes(b.lat - a.lat);
    const dLng = aRadianes(b.lng - a.lng);
    const h = Math.sin(dLat / 2) ** 2 + Math.cos(aRadianes(a.lat)) * Math.cos(aRadianes(b.lat)) * Math.sin(dLng / 2) ** 2;

    return 2 * RADIO_DE_LA_TIERRA_M * Math.asin(Math.min(1, Math.sqrt(h)));
}

/** Rumbo inicial de `a` hacia `b`, en grados desde el norte, sentido horario (0–360). */
export function rumboEntre(a: Punto, b: Punto): number {
    const dLng = aRadianes(b.lng - a.lng);
    const y = Math.sin(dLng) * Math.cos(aRadianes(b.lat));
    const x = Math.cos(aRadianes(a.lat)) * Math.sin(aRadianes(b.lat)) - Math.sin(aRadianes(a.lat)) * Math.cos(aRadianes(b.lat)) * Math.cos(dLng);

    return ((Math.atan2(y, x) * 180) / Math.PI + 360) % 360;
}

/**
 * El giro continuo que lleva de `anterior` a `grados` por el lado corto: de
 * 350 a 10 son +20, no -340. Sin `anterior`, `grados` tal cual.
 */
export function giroContinuo(anterior: number | null, grados: number): number {
    if (anterior === null) {
        return grados;
    }

    const delta = ((((grados - anterior) % 360) + 540) % 360) - 180;

    return anterior + delta;
}

/**
 * La orientación tras una posición nueva. Si el móvil se movió menos que el
 * umbral desde el ancla, devuelve la MISMA orientación (mismo objeto): un
 * móvil detenido no gira, y conserva el último rumbo conocido.
 */
export function orientar(previa: Orientacion | undefined, punto: Punto, umbralM = UMBRAL_DE_GIRO_M): Orientacion {
    if (previa === undefined) {
        return { ancla: punto, grados: null, giro: null };
    }

    if (distanciaM(previa.ancla, punto) < umbralM) {
        return previa;
    }

    const grados = rumboEntre(previa.ancla, punto);

    return { ancla: punto, grados, giro: giroContinuo(previa.giro, grados) };
}

/** La orientación que deja un rastro ya conocido (el que la sala trae al abrir), del más viejo al más nuevo. */
export function orientacionDelRastro(puntos: readonly Punto[], umbralM = UMBRAL_DE_GIRO_M): Orientacion | undefined {
    return puntos.reduce<Orientacion | undefined>((previa, punto) => orientar(previa, punto, umbralM), undefined);
}

const CARDINALES = ['norte', 'noreste', 'este', 'sureste', 'sur', 'suroeste', 'oeste', 'noroeste'] as const;

/** «hacia el noreste»: el giro del ícono dicho en palabras, para la ficha (1.1.1). */
export function haciaDonde(grados: number): string {
    const indice = Math.round((((grados % 360) + 360) % 360) / 45) % 8;

    return `hacia el ${CARDINALES[indice]}`;
}
```

`resources/js/geo/rumbo.test.ts` (nuevo, completo):

```ts
import { describe, expect, it } from 'vitest';
import { distanciaM, giroContinuo, haciaDonde, orientacionDelRastro, orientar, rumboEntre, UMBRAL_DE_GIRO_M } from './rumbo';

// Graneros: 0,0001° de latitud son ~11 m.
const PLAZA = { lat: -34.0700, lng: -70.7300 };
const alNorte = (metros: number) => ({ lat: PLAZA.lat + metros / 111_195, lng: PLAZA.lng });
const alEste = (metros: number) => ({ lat: PLAZA.lat, lng: PLAZA.lng + metros / (111_195 * Math.cos((PLAZA.lat * Math.PI) / 180)) });

describe('rumbo de un móvil', () => {
    it('mide distancias y rumbos cardinales', () => {
        expect(distanciaM(PLAZA, alNorte(100))).toBeCloseTo(100, 0);
        expect(rumboEntre(PLAZA, alNorte(100))).toBeCloseTo(0, 0);
        expect(rumboEntre(PLAZA, alEste(100))).toBeCloseTo(90, 0);
        expect(rumboEntre(alNorte(100), PLAZA)).toBeCloseTo(180, 0);
    });

    it('la primera posición no trae rumbo', () => {
        expect(orientar(undefined, PLAZA)).toEqual({ ancla: PLAZA, grados: null, giro: null });
    });

    it('bajo el umbral no gira: devuelve la misma orientación y el ancla no avanza', () => {
        const andando = orientar(orientar(undefined, PLAZA), alEste(60));
        const temblor = orientar(andando, { lat: alEste(60).lat + 12 / 111_195, lng: alEste(60).lng });

        expect(UMBRAL_DE_GIRO_M).toBe(20);
        expect(temblor).toBe(andando);
        expect(temblor.grados).toBeCloseTo(90, 0);
    });

    it('detenido conserva el último rumbo aunque lleguen muchas lecturas con ruido', () => {
        let o = orientar(orientar(undefined, PLAZA), alNorte(80));
        const quieto = alNorte(80);

        for (const [dLat, dLng] of [[8, -6], [-9, 7], [5, 9], [-7, -8]] as const) {
            o = orientar(o, { lat: quieto.lat + dLat / 111_195, lng: quieto.lng + dLng / 92_000 });
        }

        expect(o.grados).toBeCloseTo(0, 0);
        expect(o.ancla).toEqual(quieto);
    });

    it('sobre el umbral gira hacia donde avanza', () => {
        const o = orientar(orientar(undefined, PLAZA), alEste(25));

        expect(o.grados).toBeCloseTo(90, 0);
        expect(o.ancla).toEqual(alEste(25));
    });

    it('gira por el lado corto: de 350° a 10° son +20°, no -340°', () => {
        expect(giroContinuo(350, 10)).toBeCloseTo(370);
        expect(giroContinuo(10, 350)).toBeCloseTo(-10);
        expect(giroContinuo(null, 45)).toBe(45);
        expect(giroContinuo(720, 90)).toBeCloseTo(810);
    });

    it('la orientación sale también de un rastro ya conocido', () => {
        expect(orientacionDelRastro([])).toBeUndefined();
        expect(orientacionDelRastro([PLAZA, alNorte(5), alNorte(40)])?.grados).toBeCloseTo(0, 0);
    });

    it('dice el rumbo en palabras', () => {
        expect(haciaDonde(0)).toBe('hacia el norte');
        expect(haciaDonde(44)).toBe('hacia el noreste');
        expect(haciaDonde(370)).toBe('hacia el norte');
        expect(haciaDonde(-90)).toBe('hacia el oeste');
    });
});
```

Verificación:

```bash
bash "$S/verificar.sh" iconos-de-vehiculos 2 --rojo 'npx vitest run resources/js/geo/rumbo.test.ts'
bash "$S/verificar.sh" iconos-de-vehiculos 2 'npx vitest run resources/js/geo'
```

Commit: `feat(geo): rumbo de un móvil entre posiciones, con umbral contra el ruido del GPS`

## Tarea 3

**Íconos cenitales por tipo, el giro de un marcador (`aplicarRumbo`), la ficha que dice el rumbo en palabras y la leyenda cenital.**

Archivos: `resources/js/consola/sala/iconos.ts`, `resources/js/consola/sala/marcadores.ts`, `resources/js/consola/components/sala/LeyendaDelMapa.tsx`, `resources/js/consola/sala/marcadores.cenital.test.ts` (nuevo), `tests/Feature/Consola/LeyendaDelMapaAlDiaTest.php`.

Reglas: SVG propios, constantes, relleno `currentColor` (blanco sobre el color del estado), frente hacia arriba, 20 px; la tabla `ICONO_CENITAL_DE_VEHICULO` con el formato exacto de `ICONO_DE_VEHICULO` (lo lee el regex de `LeyendaDelMapaAlDiaTest`). El círculo y la raíz no giran; gira el hijo `[data-rumbo]`. Estilo por CSSOM (`el.style`), nunca `style=` (CSP). Sin interruptor (`cenital = false`, el valor por defecto de todos los parámetros nuevos) el DOM es idéntico al de hoy: `marcadores.test.ts` existente sigue verde sin cambios. `LEYENDA_DEL_MAPA` sigue exportada (= `leyendaDelMapa()`); `LEYENDA_DEL_MAPA_CENITAL` es constante para que `LeyendaDelMapa` no rehaga sus muestras por render. Con el interruptor, el grupo «vehículo» de lado queda sólo en la capa «recorrido» (la reproducción no gira) y la capa «vivo» muestra el grupo `vehiculo_cenital`. Al aplicar el diff, reindentar el cuerpo de `leyendaDelMapa()` (el prototipo dejó el arreglo con la sangría vieja).

```diff
--- a/resources/js/consola/sala/iconos.ts
+++ b/resources/js/consola/sala/iconos.ts
@@ -71,3 +71,25 @@
 export function iconoDeVehiculo(tipo: string): string {
     return (ICONO_DE_VEHICULO[tipo] ?? ICONO_DE_VEHICULO.auto!).svg;
 }
+
+const cenital = (cuerpo: string): string =>
+    `<svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true" focusable="false">${cuerpo}</svg>`;
+
+/*
+ * Interruptor `iconos-de-vehiculos`: el móvil visto DESDE ARRIBA, con el
+ * frente hacia arriba (0° = norte), para girarlo según hacia dónde avanza.
+ * Dibujos propios, simples y llenos (se leen a 20 px): el auto con su
+ * parabrisas grande adelante y la luneta chica atrás, la moto con cuerpo
+ * ancho y manubrio, la bicicleta con cuadro fino y los hombros de quien
+ * pedalea. El frente se distingue del fondo en los tres: si no, el giro no
+ * diría nada. La etiqueta es `TipoVehiculo::label()` (`LeyendaDelMapaAlDiaTest`).
+ */
+export const ICONO_CENITAL_DE_VEHICULO: Record<string, Icono> = {
+    auto: { etiqueta: 'Automóvil', svg: cenital('<path fill-rule="evenodd" d="M10 2h4a3.5 3.5 0 0 1 3.5 3.5v13A3.5 3.5 0 0 1 14 22h-4a3.5 3.5 0 0 1-3.5-3.5v-13A3.5 3.5 0 0 1 10 2zM8.5 8.5h7l-1 2.5h-5zM9.5 17h5l.5 2H9z"/><path d="M5 8.5h1.5V10H5zM17.5 8.5H19V10h-1.5z"/>') },
+    moto: { etiqueta: 'Motocicleta', svg: cenital('<rect x="11" y="1.5" width="2" height="6" rx="1"/><rect x="6" y="7" width="12" height="1.8" rx=".9"/><rect x="9.5" y="8.5" width="5" height="9" rx="2.5"/><rect x="11" y="16.5" width="2" height="6" rx="1"/>') },
+    bicicleta: { etiqueta: 'Bicicleta', svg: cenital('<rect x="11.25" y="2" width="1.5" height="6" rx=".75"/><rect x="7.5" y="7.6" width="9" height="1.4" rx=".7"/><rect x="11.4" y="8" width="1.2" height="8.5" rx=".6"/><ellipse cx="12" cy="12.5" rx="3.6" ry="1.9"/><rect x="11.25" y="16" width="1.5" height="6" rx=".75"/>') },
+};
+
+export function iconoCenitalDeVehiculo(tipo: string): string {
+    return (ICONO_CENITAL_DE_VEHICULO[tipo] ?? ICONO_CENITAL_DE_VEHICULO.auto!).svg;
+}
```

```diff
--- a/resources/js/consola/sala/marcadores.ts
+++ b/resources/js/consola/sala/marcadores.ts
@@ -17,8 +17,9 @@
 import type { ExpressionSpecification } from 'maplibre-gl';
 import { COLOR_DEL_LIMITE } from '@/geo/limiteComunal';
 import type { Capa } from './capasDelMapa';
-import { ICONO_DE_INCIDENTE, ICONO_DE_VEHICULO, iconoDeIncidente, iconoDeVehiculo } from './iconos';
+import { ICONO_CENITAL_DE_VEHICULO, ICONO_DE_INCIDENTE, ICONO_DE_VEHICULO, iconoCenitalDeVehiculo, iconoDeIncidente, iconoDeVehiculo } from './iconos';
 import { COLOR_DE_LATIDO_AMBAR, LATIDO } from './latido';
+import { haciaDonde } from '@/geo/rumbo';
 import { etiquetaDe, formaDe } from './sla';
 import type { Incidente, Patrulla } from './tipos';
 
@@ -518,7 +519,7 @@
  * (como en el mapa del panel) y lo dice también en el nombre accesible: la
  * opacidad sola sería información transmitida sólo por lo visual.
  */
-export function elementoDePatrulla(patrulla: Patrulla, vieja = false, seguido = false): HTMLButtonElement {
+export function elementoDePatrulla(patrulla: Patrulla, vieja = false, seguido = false, cenital = false): HTMLButtonElement {
     const el = botonDeMarcador(etiquetaDePatrulla(patrulla) + (vieja ? ', posición de hace más de 5 minutos' : '') + (seguido ? ', seguida' : ''));
     // Los móviles van en una capa por encima de los incidentes (G4-17): un
     // móvil «En camino» no puede quedar tapado por el rombo al que va. z-1:
@@ -535,7 +536,7 @@
         el.dataset.seguido = '';
     }
 
-    const [circulo, icono] = circuloDePatrulla(colorDePatrulla(patrulla), patrulla.tipo, seguido);
+    const [circulo, icono] = circuloDePatrulla(colorDePatrulla(patrulla), patrulla.tipo, seguido, cenital);
 
     // En camino: el móvil se está moviendo hacia un incidente, que se note.
     // Tres latidos ámbar al cambiar de estado y queda quieto (D-2): el color
@@ -549,17 +550,59 @@
     return el;
 }
 
-/** El círculo del color del estado con la silueta del vehículo encima. */
-function circuloDePatrulla(color: string, tipo: string, seguido = false): [HTMLSpanElement, HTMLSpanElement] {
+/**
+ * El círculo del color del estado con la silueta del vehículo encima.
+ * `cenital` (interruptor `iconos-de-vehiculos`): el vehículo visto desde
+ * arriba, en un hijo que gira (`aplicarRumbo`); el círculo no gira -es
+ * redondo- y la raíz tampoco (regla del encabezado).
+ */
+function circuloDePatrulla(color: string, tipo: string, seguido = false, cenital = false): [HTMLSpanElement, HTMLSpanElement] {
     // Seguida: un anillo celeste alrededor, además del «seguida» del nombre.
     const circulo = capa(`absolute h-8 w-8 rounded-full border-2 shadow-md ${seguido ? 'border-sky-400 ring-2 ring-sky-400' : 'border-white'} ${color}`);
     const icono = capa('relative flex text-white');
     icono.dataset.vehiculo = tipo;
-    icono.innerHTML = iconoDeVehiculo(tipo);
+
+    if (cenital) {
+        icono.dataset.rumbo = 'sin-dato';
+        icono.innerHTML = iconoCenitalDeVehiculo(tipo);
+    } else {
+        icono.innerHTML = iconoDeVehiculo(tipo);
+    }
 
     return [circulo, icono];
 }
 
+/** Cuánto dura el giro animado del ícono (sin `prefers-reduced-motion`). */
+export const DURACION_DEL_GIRO_MS = 600;
+
+/**
+ * Gira el vehículo cenital de un marcador. `giro`: grados de pantalla (el
+ * rumbo menos la orientación del mapa), continuo -ver `giroContinuo`-; null:
+ * sin rumbo todavía, queda de frente al norte de la pantalla. `animar`: false
+ * con `prefers-reduced-motion`, con la pestaña oculta o con el mapa girando
+ * bajo el dedo (ahí acompaña sin retraso); el primer giro de un elemento
+ * recién creado tampoco se anima. Sin el hijo `[data-rumbo]` (interruptor
+ * apagado) no hace nada. Estilo por CSSOM, no por atributo `style=` (CSP).
+ */
+export function aplicarRumbo(raiz: HTMLElement, giro: number | null, animar: boolean): void {
+    const icono = raiz.querySelector<HTMLElement>('[data-rumbo]');
+
+    if (!icono) {
+        return;
+    }
+
+    const valor = giro === null ? 'sin-dato' : String(Math.round(giro * 10) / 10);
+
+    if (icono.dataset.rumbo === valor) {
+        return;
+    }
+
+    const primeraVez = icono.dataset.rumbo === 'sin-dato';
+    icono.style.transition = animar && !primeraVez && giro !== null ? `transform ${DURACION_DEL_GIRO_MS}ms ease-out` : 'none';
+    icono.style.transform = giro === null ? '' : `rotate(${valor}deg)`;
+    icono.dataset.rumbo = valor;
+}
+
 /**
  * El móvil durante la reproducción de su recorrido: su silueta y, flotando al
  * lado, la hora del punto reproducido. Es la «etiqueta flotante» que dice
@@ -628,8 +671,13 @@
     return minutos < 60 ? `posición hace ${minutos} min` : `posición hace ${Math.round(minutos / 60)} h`;
 }
 
-/** La ficha de una patrulla, al pasar el mouse o al enfocarla con el teclado. */
-export function contenidoDeFichaDePatrulla(patrulla: Patrulla, ahora: number): HTMLElement {
+/**
+ * La ficha de una patrulla, al pasar el mouse o al enfocarla con el teclado.
+ * `rumbo` (sólo con el interruptor `iconos-de-vehiculos`): lo que dice el
+ * giro del ícono, en palabras (1.1.1); null, «sin rumbo todavía»; sin el
+ * argumento, la ficha de siempre.
+ */
+export function contenidoDeFichaDePatrulla(patrulla: Patrulla, ahora: number, rumbo?: number | null): HTMLElement {
     const contenedor = document.createElement('div');
     contenedor.className = 'text-sm text-gray-900';
 
@@ -647,6 +695,14 @@
 
     contenedor.append(codigo, detalle, posicion);
 
+    if (rumbo !== undefined) {
+        const direccion = document.createElement('small');
+        direccion.className = 'block text-gray-600';
+        direccion.dataset.rumbo = '';
+        direccion.textContent = rumbo === null ? 'sin rumbo todavía' : `avanza ${haciaDonde(rumbo)}`;
+        contenedor.appendChild(direccion);
+    }
+
     return contenedor;
 }
 
@@ -732,8 +788,8 @@
 }
 
 /** Lo mismo que dibuja `elementoDePatrulla()` para ese estado y vehículo. */
-export function muestraDePatrulla(estado: string, tipo: string, seguido = false): HTMLSpanElement {
-    return muestra(...circuloDePatrulla(COLOR_DE_ESTADO_DE_PATRULLA[estado]?.clase ?? 'bg-gray-500', tipo, seguido));
+export function muestraDePatrulla(estado: string, tipo: string, seguido = false, cenital = false): HTMLSpanElement {
+    return muestra(...circuloDePatrulla(COLOR_DE_ESTADO_DE_PATRULLA[estado]?.clase ?? 'bg-gray-500', tipo, seguido, cenital));
 }
 
 function conEncima(base: HTMLElement, senal: HTMLElement): HTMLElement {
@@ -760,7 +816,13 @@
 const renglonesDe = <T,>(tabla: Record<string, T>, etiqueta: (valor: T) => string, dibujo: (clave: string) => HTMLElement): RenglonDeLeyenda[] =>
     Object.entries(tabla).map(([clave, valor]) => ({ clave, etiqueta: etiqueta(valor), muestra: () => dibujo(clave) }));
 
-export const LEYENDA_DEL_MAPA: GrupoDeLeyenda[] = [
+/**
+ * La leyenda del mapa. `cenital` (interruptor `iconos-de-vehiculos`): las
+ * muestras de patrulla son las del vehículo visto desde arriba y el grupo
+ * «vehículo» explica el giro. Sin argumento, la de siempre (`LEYENDA_DEL_MAPA`).
+ */
+export function leyendaDelMapa(cenital = false): GrupoDeLeyenda[] {
+    return [
     {
         clave: 'prioridad',
         titulo: 'Incidentes: prioridad (color y letra)',
@@ -790,23 +852,31 @@
         clave: 'estado',
         titulo: 'Patrullas: estado',
         capas: ['vivo'],
-        renglones: renglonesDe(COLOR_DE_ESTADO_DE_PATRULLA, (c) => c.etiqueta, (estado) => muestraDePatrulla(estado, 'auto')),
+        renglones: renglonesDe(COLOR_DE_ESTADO_DE_PATRULLA, (c) => c.etiqueta, (estado) => muestraDePatrulla(estado, 'auto', false, cenital)),
     },
     {
         clave: 'senales_patrulla',
         titulo: 'Señales de la patrulla',
         capas: ['vivo'],
         renglones: [
-            { clave: 'vieja', etiqueta: 'Translúcida: posición de hace más de 5 minutos', muestra: () => conClase(muestraDePatrulla('disponible', 'auto'), 'opacity-50') },
-            { clave: 'seguida', etiqueta: 'Anillo celeste: la patrulla que sigues', muestra: () => muestraDePatrulla('disponible', 'auto', true) },
+            { clave: 'vieja', etiqueta: 'Translúcida: posición de hace más de 5 minutos', muestra: () => conClase(muestraDePatrulla('disponible', 'auto', false, cenital), 'opacity-50') },
+            { clave: 'seguida', etiqueta: 'Anillo celeste: la patrulla que sigues', muestra: () => muestraDePatrulla('disponible', 'auto', true, cenital) },
         ],
     },
     {
         clave: 'vehiculo',
         titulo: 'Patrullas: vehículo',
-        capas: ['vivo', 'recorrido'],
+        // Con el interruptor, la reproducción del recorrido sigue con la
+        // silueta de lado (no gira): su leyenda es la de siempre.
+        capas: cenital ? ['recorrido'] : ['vivo', 'recorrido'],
         renglones: renglonesDe(ICONO_DE_VEHICULO, (i) => i.etiqueta, (tipo) => muestraDePatrulla('en_sitio', tipo)),
     },
+    ...(cenital ? [{
+        clave: 'vehiculo_cenital',
+        titulo: 'Patrullas: vehículo visto desde arriba, con el frente hacia donde avanza',
+        capas: ['vivo'] as Capa[],
+        renglones: renglonesDe(ICONO_CENITAL_DE_VEHICULO, (i) => i.etiqueta, (tipo) => muestraDePatrulla('en_sitio', tipo, false, true)),
+    }] : []),
     {
         clave: 'recorrido',
         titulo: 'Recorrido',
@@ -850,3 +920,9 @@
         }],
     },
 ];
+}
+
+export const LEYENDA_DEL_MAPA: GrupoDeLeyenda[] = leyendaDelMapa();
+
+/** Con el interruptor `iconos-de-vehiculos`. Constante: la leyenda no rehace sus muestras en cada render. */
+export const LEYENDA_DEL_MAPA_CENITAL: GrupoDeLeyenda[] = leyendaDelMapa(true);
```

```diff
--- a/resources/js/consola/components/sala/LeyendaDelMapa.tsx
+++ b/resources/js/consola/components/sala/LeyendaDelMapa.tsx
@@ -14,7 +14,7 @@
  */
 import { useEffect, useRef } from 'react';
 import type { Capa } from '@/consola/sala/capasDelMapa';
-import { LEYENDA_DEL_MAPA, type RenglonDeLeyenda } from '@/consola/sala/marcadores';
+import { LEYENDA_DEL_MAPA, LEYENDA_DEL_MAPA_CENITAL, type RenglonDeLeyenda } from '@/consola/sala/marcadores';
 
 function Muestra({ renglon }: { renglon: RenglonDeLeyenda }) {
     const hueco = useRef<HTMLSpanElement>(null);
@@ -35,8 +35,8 @@
     return <span ref={hueco} aria-hidden="true" className="flex h-8 w-8 shrink-0 scale-75 items-center justify-center" />;
 }
 
-export function LeyendaDelMapa({ capa }: { capa: Capa }) {
-    const grupos = LEYENDA_DEL_MAPA.filter((g) => g.capas.includes(capa));
+export function LeyendaDelMapa({ capa, cenital = false }: { capa: Capa; cenital?: boolean }) {
+    const grupos = (cenital ? LEYENDA_DEL_MAPA_CENITAL : LEYENDA_DEL_MAPA).filter((g) => g.capas.includes(capa));
 
     if (grupos.length === 0) {
         return null;
```

```diff
--- a/tests/Feature/Consola/LeyendaDelMapaAlDiaTest.php
+++ b/tests/Feature/Consola/LeyendaDelMapaAlDiaTest.php
@@ -80,12 +80,12 @@
     }
 });
 
-it('las etiquetas de vehículo coinciden con TipoVehiculo::label()', function (): void {
-    $leyenda = etiquetasDeLaTabla('iconos.ts', 'ICONO_DE_VEHICULO');
+it('las etiquetas de vehículo, de lado y vistas desde arriba, coinciden con TipoVehiculo::label()', function (string $tabla): void {
+    $leyenda = etiquetasDeLaTabla('iconos.ts', $tabla);
 
     expect($leyenda)->toHaveCount(count(TipoVehiculo::cases()));
 
     foreach (TipoVehiculo::cases() as $tipo) {
         expect($leyenda[$tipo->value] ?? null)->toBe($tipo->label());
     }
-});
+})->with(['ICONO_DE_VEHICULO', 'ICONO_CENITAL_DE_VEHICULO']);
```

`resources/js/consola/sala/marcadores.cenital.test.ts` (nuevo, completo):

```ts
import { describe, expect, it } from 'vitest';
import { ICONO_CENITAL_DE_VEHICULO, ICONO_DE_VEHICULO, iconoCenitalDeVehiculo } from './iconos';
import {
    aplicarRumbo,
    contenidoDeFichaDePatrulla,
    DURACION_DEL_GIRO_MS,
    elementoDePatrulla,
    etiquetaDePatrulla,
    LEYENDA_DEL_MAPA,
    LEYENDA_DEL_MAPA_CENITAL,
} from './marcadores';
import type { Patrulla } from './tipos';

const patrulla = (extra: Partial<Patrulla> = {}): Patrulla => ({
    turno_id: 7, codigo: 'M-07', tipo: 'auto', tipo_label: 'Automóvil', estado_despacho: 'disponible', estado_label: 'Disponible',
    estado_despacho_para_mostrar: 'disponible', latitud: -34.06, longitud: -70.72, actualizado_en: '2026-09-23T12:00:00Z', incidente_id: null, en_panico: false, ...extra,
});

const iconoQueGira = (el: HTMLElement) => el.querySelector<HTMLElement>('[data-rumbo]');

/** El SVG tal como lo serializa el DOM (cierra las etiquetas vacías). */
const normal = (svg: string): string => {
    const caja = document.createElement('div');
    caja.innerHTML = svg;

    return caja.innerHTML;
};

describe('íconos cenitales por tipo de vehículo', () => {
    it('hay uno por tipo, con la misma etiqueta que la silueta de lado, y un tipo desconocido cae al auto', () => {
        expect(Object.keys(ICONO_CENITAL_DE_VEHICULO)).toEqual(Object.keys(ICONO_DE_VEHICULO));

        for (const [tipo, { etiqueta, svg }] of Object.entries(ICONO_CENITAL_DE_VEHICULO)) {
            expect(etiqueta).toBe(ICONO_DE_VEHICULO[tipo]!.etiqueta);
            expect(svg).toContain('viewBox="0 0 24 24"');
            expect(svg).toContain('aria-hidden="true"');
            expect(svg).not.toBe(ICONO_DE_VEHICULO[tipo]!.svg);
        }

        expect(new Set(Object.values(ICONO_CENITAL_DE_VEHICULO).map((i) => i.svg)).size).toBe(3);
        expect(iconoCenitalDeVehiculo('trineo')).toBe(ICONO_CENITAL_DE_VEHICULO.auto!.svg);
    });

    it.each(['auto', 'moto', 'bicicleta'])('con el interruptor, la patrulla %s dibuja su ícono cenital en un hijo que gira', (tipo) => {
        const el = elementoDePatrulla(patrulla({ tipo }), false, false, true);
        const icono = iconoQueGira(el)!;

        expect(icono.dataset.vehiculo).toBe(tipo);
        expect(icono.dataset.rumbo).toBe('sin-dato');
        expect(icono.innerHTML).toBe(normal(ICONO_CENITAL_DE_VEHICULO[tipo]!.svg));
        // La raíz no lleva transformación propia: la escribe MapLibre.
        expect(el.style.transform).toBe('');
    });

    it('apagado, el marcador es el de siempre: silueta de lado y nada que gire', () => {
        const el = elementoDePatrulla(patrulla({ tipo: 'moto' }));

        expect(iconoQueGira(el)).toBeNull();
        expect(el.querySelector<HTMLElement>('[data-vehiculo]')!.innerHTML).toBe(normal(ICONO_DE_VEHICULO.moto!.svg));
        expect(LEYENDA_DEL_MAPA.some((g) => g.clave === 'vehiculo_cenital')).toBe(false);
    });

    it('el estado sigue en el nombre y en el color, con o sin interruptor (1.4.1)', () => {
        const p = patrulla({ estado_despacho_para_mostrar: 'en_camino', estado_label: 'En camino' });
        const conInterruptor = elementoDePatrulla(p, false, false, true);

        expect(conInterruptor.getAttribute('aria-label')).toBe(etiquetaDePatrulla(p));
        expect(conInterruptor.getAttribute('aria-label')).toContain('En camino');
        expect(conInterruptor.querySelector('.bg-amber-600')).not.toBeNull();
    });
});

describe('aplicarRumbo', () => {
    it('el primer rumbo de un elemento nuevo se pone sin animación', () => {
        const el = elementoDePatrulla(patrulla(), false, false, true);

        aplicarRumbo(el, 90, true);

        expect(iconoQueGira(el)!.style.transform).toBe('rotate(90deg)');
        expect(iconoQueGira(el)!.style.transition).toBe('none');
        expect(iconoQueGira(el)!.dataset.rumbo).toBe('90');
    });

    it('los giros siguientes se animan, salvo con reduced-motion (animar en false)', () => {
        const animado = elementoDePatrulla(patrulla(), false, false, true);
        aplicarRumbo(animado, 90, true);
        aplicarRumbo(animado, 135, true);

        expect(iconoQueGira(animado)!.style.transition).toBe(`transform ${DURACION_DEL_GIRO_MS}ms ease-out`);
        expect(iconoQueGira(animado)!.style.transform).toBe('rotate(135deg)');

        const quieto = elementoDePatrulla(patrulla(), false, false, true);
        aplicarRumbo(quieto, 90, false);
        aplicarRumbo(quieto, 135, false);

        expect(iconoQueGira(quieto)!.style.transition).toBe('none');
        expect(iconoQueGira(quieto)!.style.transform).toBe('rotate(135deg)');
    });

    it('el mismo rumbo no reescribe el estilo', () => {
        const el = elementoDePatrulla(patrulla(), false, false, true);
        aplicarRumbo(el, 90, true);
        aplicarRumbo(el, 135, true);
        iconoQueGira(el)!.style.transition = 'marca';

        aplicarRumbo(el, 135, true);

        expect(iconoQueGira(el)!.style.transition).toBe('marca');
    });

    it('sin rumbo, de frente al norte; y sin interruptor no toca nada', () => {
        const el = elementoDePatrulla(patrulla(), false, false, true);
        aplicarRumbo(el, 90, false);
        aplicarRumbo(el, null, true);

        expect(iconoQueGira(el)!.style.transform).toBe('');
        expect(iconoQueGira(el)!.dataset.rumbo).toBe('sin-dato');

        const viejo = elementoDePatrulla(patrulla());
        aplicarRumbo(viejo, 90, true);

        expect(viejo.innerHTML).toBe(elementoDePatrulla(patrulla()).innerHTML);
    });
});

describe('la ficha y la leyenda con el interruptor', () => {
    it('la ficha dice el rumbo en palabras; sin el argumento, la de siempre', () => {
        expect(contenidoDeFichaDePatrulla(patrulla(), Date.parse('2026-09-23T12:00:30Z'), 45).textContent).toContain('avanza hacia el noreste');
        expect(contenidoDeFichaDePatrulla(patrulla(), Date.parse('2026-09-23T12:00:30Z'), null).textContent).toContain('sin rumbo todavía');
        expect(contenidoDeFichaDePatrulla(patrulla(), Date.parse('2026-09-23T12:00:30Z')).querySelector('[data-rumbo]')).toBeNull();
    });

    it('la leyenda cenital explica los tres vehículos en la capa viva y deja la silueta de lado para el recorrido', () => {
        const cenital = LEYENDA_DEL_MAPA_CENITAL.find((g) => g.clave === 'vehiculo_cenital')!;
        const deLado = LEYENDA_DEL_MAPA_CENITAL.find((g) => g.clave === 'vehiculo')!;

        expect(cenital.capas).toEqual(['vivo']);
        expect(cenital.titulo).toContain('hacia donde avanza');
        expect(cenital.renglones.map((r) => r.etiqueta)).toEqual(['Automóvil', 'Motocicleta', 'Bicicleta']);
        expect(cenital.renglones[1]!.muestra().querySelector('[data-rumbo]')!.innerHTML).toBe(normal(ICONO_CENITAL_DE_VEHICULO.moto!.svg));
        expect(deLado.capas).toEqual(['recorrido']);
    });
});
```

Verificación:

```bash
bash "$S/verificar.sh" iconos-de-vehiculos 3 --rojo 'npx vitest run resources/js/consola/sala/marcadores.cenital.test.ts'
bash "$S/verificar.sh" iconos-de-vehiculos 3 'npx vitest run resources/js/consola/sala/marcadores.cenital.test.ts resources/js/consola/sala/marcadores.test.ts resources/js/consola/components/sala/LeyendaDelMapa'
bash "$S/verificar.sh" iconos-de-vehiculos 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/LeyendaDelMapaAlDiaTest.php'
```

Commit: `feat(sala): íconos de vehículo vistos desde arriba, su giro y la leyenda, tras el interruptor`

## Tarea 4

**El mapa vivo (sala, segunda pantalla y muro) gira cada móvil hacia donde avanza, sin recrear marcadores, con el mapa girado y sin animación con `prefers-reduced-motion`.**

Archivos: `resources/js/consola/components/sala/MapaVivo.tsx`, `MapaDeLaSala.tsx`, `resources/js/consola/pages/Sala.tsx`, `SalaMapa.tsx`, `Muro.tsx`, `resources/js/consola/types/inertia.d.ts`, `resources/js/consola/pages/SalaMapa.test.tsx` (actualizado), `resources/js/consola/components/sala/MapaVivo.rumbo.test.tsx` (nuevo), `resources/js/consola/pages/Muro.iconos.test.tsx` (nuevo).

Reglas:
1. `MapaVivo` recibe `iconosDeVehiculos?: boolean` (por defecto `false`); las páginas lo leen de `app.iconos_de_vehiculos === true`. `ReproduccionDeIncidente` no lo pasa.
2. Orientaciones por turno en un `useRef(new Map())` (no en el store: es del dibujo). Semilla del rumbo: `orientacionDelRastro(rastrosActuales.current[turno])`, leído POR REF; **no** agregar `rastros` a las dependencias del efecto de marcadores (lo cobra `MapaVivo.rendimiento.test.tsx`). Se borran las de turnos que ya no están.
3. Clave del marcador de patrulla: la de hoy + `:c`/`:l`. Después de `poner()`, con el interruptor: `orientar()` → `aplicarRumbo(marcador.getElement(), giro − getBearing(), !sinAnimacion())`. `getBearing?.()` con `?.`: los mocks de MapLibre de los tests existentes no lo tienen.
4. Efecto aparte, sólo con el interruptor y `construido`: `on('rotate')` reorienta las patrullas sin animación; `off` al limpiar.
5. La ficha recibe `rumbo` sólo con el interruptor. La leyenda recibe `cenital`.

```diff
--- a/resources/js/consola/components/sala/MapaVivo.tsx
+++ b/resources/js/consola/components/sala/MapaVivo.tsx
@@ -36,6 +36,7 @@
 import { limitesDe, limitesDeLaComuna } from '@/consola/sala/encuadre';
 import {
     agruparPorCercania,
+    aplicarRumbo,
     colorDeMancha,
     contenidoDeFichaDePatrulla,
     contenidoDeGrupo,
@@ -51,6 +52,7 @@
     RAMPA_DE_COBERTURA,
 } from '@/consola/sala/marcadores';
 import { objetivoDeMarcador } from '@/consola/sala/objetivoDeDemo';
+import { type Orientacion, orientacionDelRastro, orientar } from '@/geo/rumbo';
 import { despachar, type EstadoDeSala, useSala } from '@/consola/sala/store';
 import { useIncidentesVisibles } from '@/consola/sala/useIncidentesVisibles';
 import { LeyendaDelMapa } from './LeyendaDelMapa';
@@ -98,6 +100,11 @@
 /** Cuánto tarda un móvil en deslizarse de su posición vieja a la nueva. */
 const DURACION_DEL_DESPLAZAMIENTO_MS = 900;
 
+/** El giro del ícono en la pantalla: el rumbo menos lo que el operador giró el mapa. */
+function giroEnPantalla(orientacion: Orientacion, instancia: { getBearing?: () => number }): number | null {
+    return orientacion.giro === null ? null : orientacion.giro - (instancia.getBearing?.() ?? 0);
+}
+
 function sinAnimacion(): boolean {
     return document.hidden || !(window.matchMedia?.('(prefers-reduced-motion: no-preference)').matches ?? false);
 }
@@ -246,9 +253,15 @@
      * En la sala, 360 px; la reproducción lo mide con la pantalla.
      */
     altoDelMapa?: string;
+    /**
+     * Interruptor `iconos-de-vehiculos` (`app.iconos_de_vehiculos`): cada
+     * móvil se dibuja visto desde arriba y gira hacia donde avanza. Apagado,
+     * el marcador de siempre.
+     */
+    iconosDeVehiculos?: boolean;
 };
 
-export function MapaVivo({ capas = CAPA_VIVA, barra, panel, centro: centroPropio, encuadre = 'inicial', altoDelMapa = 'min-h-[360px]' }: Props = {}) {
+export function MapaVivo({ capas = CAPA_VIVA, barra, panel, centro: centroPropio, encuadre = 'inicial', altoDelMapa = 'min-h-[360px]', iconosDeVehiculos = false }: Props = {}) {
     const seccion = useRef<HTMLElement>(null);
     const contenedor = useRef<HTMLDivElement>(null);
     const mapa = useRef<Mapa | null>(null);
@@ -292,6 +305,9 @@
     // momento, no la que había cuando se creó el marcador.
     const patrullasActuales = useRef(patrullas);
     patrullasActuales.current = patrullas;
+    // Hacia dónde avanza cada móvil (`rumbo.ts`), por turno. Vive acá y no en
+    // el store: es del dibujo, no del estado de la sala, y no viaja.
+    const orientaciones = useRef(new Map<number, Orientacion>());
     /*
      * Las capas, partida por pieza: cada efecto depende sólo de lo que
      * realmente pinta. Con todo junto, cada posición reescribía las cuatro
@@ -302,6 +318,11 @@
     // El color de los rastros: como texto, para que sólo cambie cuando un
     // móvil cambia de estado.
     const coloresDeRastros = useSala(coloresDe);
+    // El rastro que la sala trae al abrir da el rumbo de entrada, sin esperar
+    // a que el móvil vuelva a moverse. Por ref: los marcadores NO dependen del
+    // rastro (plan rendimiento-consola).
+    const rastrosActuales = useRef(rastros);
+    rastrosActuales.current = rastros;
     const [construido, setConstruido] = useState(false);
     const [listo, setListo] = useState(false);
     // `load` suena antes de que lleguen las teselas del encuadre final (el muro
@@ -577,9 +598,10 @@
             }
 
             ficha.current?.remove();
+            const rumbo = iconosDeVehiculos ? orientaciones.current.get(turnoId)?.grados ?? null : undefined;
             ficha.current = new gl.Popup({ offset: 22, closeButton: false, closeOnClick: false })
                 .setLngLat([patrulla.longitud, patrulla.latitud])
-                .setDOMContent(contenidoDeFichaDePatrulla(patrulla, Date.now()))
+                .setDOMContent(contenidoDeFichaDePatrulla(patrulla, Date.now(), rumbo))
                 .addTo(instancia);
         };
 
@@ -674,8 +696,8 @@
                 const esSeguido = seguido === p.turno_id;
                 // Si cambia el estado, el vehículo, la antigüedad o el seguimiento
                 // se recrea el elemento; si solo se mueve, se desliza.
-                const marcador = poner(`p:${p.turno_id}:${p.estado_despacho}:${p.tipo}:${vieja ? 'v' : 'f'}:${esSeguido ? 's' : 'n'}`, p.longitud, p.latitud, () => {
-                    const el = elementoDePatrulla(p, vieja, esSeguido);
+                const marcador = poner(`p:${p.turno_id}:${p.estado_despacho}:${p.tipo}:${vieja ? 'v' : 'f'}:${esSeguido ? 's' : 'n'}:${iconosDeVehiculos ? 'c' : 'l'}`, p.longitud, p.latitud, () => {
+                    const el = elementoDePatrulla(p, vieja, esSeguido, iconosDeVehiculos);
                     el.addEventListener('mouseenter', () => mostrarFicha(p.turno_id));
                     el.addEventListener('focus', () => mostrarFicha(p.turno_id));
                     el.addEventListener('mouseleave', ocultarFicha);
@@ -684,8 +706,22 @@
                     return el;
                 });
                 marcador.setOffset(corrimientos.get(String(p.turno_id)) ?? [0, 0]);
+
+                if (iconosDeVehiculos) {
+                    const punto = { lat: p.latitud, lng: p.longitud };
+                    const previa = orientaciones.current.get(p.turno_id) ?? orientacionDelRastro(rastrosActuales.current[p.turno_id] ?? []);
+                    const orientacion = orientar(previa, punto);
+                    orientaciones.current.set(p.turno_id, orientacion);
+                    aplicarRumbo(marcador.getElement(), giroEnPantalla(orientacion, instancia), !sinAnimacion());
+                }
             });
 
+            for (const turno of orientaciones.current.keys()) {
+                if (!(turno in patrullas)) {
+                    orientaciones.current.delete(turno);
+                }
+            }
+
             for (const grupo of grupos) {
                 for (const i of grupo.incidentes) {
                     puntosDeDatos.push([`i:${i.id}`, i.longitud!, i.latitud!]);
@@ -774,7 +810,37 @@
                 encuadrado.current = true;
             }
         }
-    }, [construido, listo, patrullas, incidentes, capa, seguido, soloSeguido, recorrido, viejas, vencidos, encuadre, zoomDeAgrupacion]);
+    }, [construido, listo, patrullas, incidentes, capa, seguido, soloSeguido, recorrido, viejas, vencidos, encuadre, zoomDeAgrupacion, iconosDeVehiculos]);
+
+    /*
+     * Interruptor `iconos-de-vehiculos`: el ícono gira con el mapa. El rumbo
+     * es respecto del norte y el operador puede girar el mapa (arrastre con
+     * el botón derecho, o el control de la brújula): mientras gira, cada
+     * vehículo se vuelve a orientar sin animación, para acompañar al dedo.
+     */
+    useEffect(() => {
+        const instancia = mapa.current;
+
+        if (!construido || !instancia || !iconosDeVehiculos) {
+            return;
+        }
+
+        const reorientar = (): void => {
+            for (const [clave, marcador] of marcadores.current) {
+                const orientacion = clave.startsWith('p:') ? orientaciones.current.get(Number(clave.split(':')[1])) : undefined;
+
+                if (orientacion) {
+                    aplicarRumbo(marcador.getElement(), giroEnPantalla(orientacion, instancia), false);
+                }
+            }
+        };
+
+        instancia.on('rotate', reorientar);
+
+        return () => {
+            instancia.off('rotate', reorientar);
+        };
+    }, [construido, iconosDeVehiculos]);
 
     /*
      * Las capas GeoJSON necesitan el estilo cargado (`listo`): antes, el mapa
@@ -959,7 +1025,7 @@
                     {maximizado ? 'Salir' : 'Maximizar'}
                 </Boton>
                 {/* Abajo a la izquierda: a la derecha van el zoom y la atribución de MapLibre. */}
-                {fallo === null ? <LeyendaDelMapa capa={capas.capa} /> : null}
+                {fallo === null ? <LeyendaDelMapa capa={capas.capa} cenital={iconosDeVehiculos} /> : null}
                 <div className="absolute inset-0 overflow-hidden rounded-consola border border-borde">
                     <div ref={contenedor} data-contenedor-del-mapa data-mapa-quieto={quieto ? 'si' : 'no'} className="h-full w-full" />
                 </div>
```

```diff
--- a/resources/js/consola/components/sala/MapaDeLaSala.tsx
+++ b/resources/js/consola/components/sala/MapaDeLaSala.tsx
@@ -112,7 +112,7 @@
 
 const CLASE_DE_BOTON_DE_BARRA = 'min-h-[32px] rounded-consola-sm border border-borde px-2 text-xs text-texto focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-foco';
 
-export function MapaDeLaSala({ otraVentana }: { otraVentana?: OtraVentanaDelMapa } = {}) {
+export function MapaDeLaSala({ otraVentana, iconosDeVehiculos = false }: { otraVentana?: OtraVentanaDelMapa; iconosDeVehiculos?: boolean } = {}) {
     const ruta = useRuta();
     // Los efectos leen la ruta de acá: si la función cambiara de identidad,
     // no tienen que volver a pedir nada por eso.
@@ -679,5 +679,5 @@
         </div>
     ) : null;
 
-    return <MapaVivo capas={capas} barra={barra} panel={panel} />;
+    return <MapaVivo capas={capas} barra={barra} panel={panel} iconosDeVehiculos={iconosDeVehiculos} />;
 }
```

```diff
--- a/resources/js/consola/pages/Sala.tsx
+++ b/resources/js/consola/pages/Sala.tsx
@@ -400,7 +400,7 @@
                         {mapaDiferido.activo ? (
                             // Mismo tamaño que el mapa: montarlo después no mueve nada (CLS).
                             <Suspense fallback={<div aria-hidden="true" className="h-full min-h-[inherit] rounded-consola border border-borde bg-superficie" />}>
-                                <MapaDeLaSala otraVentana={{ abierta: externa.abierta, abrir: externa.abrir, ocultarAqui: ocultarMapaAqui }} />
+                                <MapaDeLaSala otraVentana={{ abierta: externa.abierta, abrir: externa.abrir, ocultarAqui: ocultarMapaAqui }} iconosDeVehiculos={app.iconos_de_vehiculos === true} />
                             </Suspense>
                         ) : (
                             <div aria-hidden="true" className="h-full min-h-[inherit] rounded-consola border border-borde bg-superficie" />
```

```diff
--- a/resources/js/consola/pages/SalaMapa.tsx
+++ b/resources/js/consola/pages/SalaMapa.tsx
@@ -50,7 +50,7 @@
     return <span>Sin conexión en vivo · se actualiza cada pocos segundos</span>;
 }
 
-function MapaEnVivo({ sala, escudo }: { sala: Sala; escudo: string | undefined }) {
+function MapaEnVivo({ sala, escudo, iconosDeVehiculos }: { sala: Sala; escudo: string | undefined; iconosDeVehiculos: boolean }) {
     const ruta = useRuta();
     useSalaEnVivo(sala, ruta('consola.sala.estado'));
     useMapaExterno();
@@ -68,7 +68,7 @@
                 </div>
             </header>
             <main className="min-h-0 flex-1 px-4 pb-4" data-mapa-externo="">
-                <MapaDeLaSala />
+                <MapaDeLaSala iconosDeVehiculos={iconosDeVehiculos} />
             </main>
         </>
     );
@@ -105,7 +105,7 @@
             <AvisoDeSesionVencida />
             <h1 className="sr-only">Mapa de la sala en una segunda pantalla</h1>
 
-            {carga.fase === 'lista' ? <MapaEnVivo sala={carga.sala} escudo={app.marca?.escudo} /> : null}
+            {carga.fase === 'lista' ? <MapaEnVivo sala={carga.sala} escudo={app.marca?.escudo} iconosDeVehiculos={app.iconos_de_vehiculos === true} /> : null}
 
             {carga.fase === 'cargando' ? (
                 // Mismo alto que el mapa ya cargado: sin salto de layout al llenarse.
```

```diff
--- a/resources/js/consola/pages/Muro.tsx
+++ b/resources/js/consola/pages/Muro.tsx
@@ -251,7 +251,7 @@
                  */}
                 <main className="grid min-h-0 flex-1 grid-cols-1 grid-rows-[minmax(0,1fr)_minmax(0,1fr)] gap-4 xl:grid-cols-[2fr_1fr] xl:grid-rows-[minmax(0,1fr)]">
                     <div className="min-h-0">
-                        <MapaVivo encuadre="continuo" />
+                        <MapaVivo encuadre="continuo" iconosDeVehiculos={app.iconos_de_vehiculos === true} />
                     </div>
 
                     <div className="flex min-h-0 flex-col gap-4 overflow-hidden">
```

```diff
--- a/resources/js/consola/types/inertia.d.ts
+++ b/resources/js/consola/types/inertia.d.ts
@@ -38,6 +38,12 @@
          * servidor (`EntornoDeDemo::ofreceA()`); con `false` la sala no lo pide.
          */
         demostracion?: boolean;
+        /**
+         * Interruptor `iconos-de-vehiculos` (Pennant, nace apagado): los
+         * mapas de la sala, su segunda pantalla y el muro dibujan cada móvil
+         * visto desde arriba, girado hacia donde avanza.
+         */
+        iconos_de_vehiculos?: boolean;
     };
     auth: {
         usuario: App.Data.Consola.UsuarioDeConsolaData | null;
```

Test existente actualizado (antes exigía `MapaDeLaSala` sin ninguna prop; lo que importa es que no reciba `otraVentana`):

```diff
--- a/resources/js/consola/pages/SalaMapa.test.tsx
+++ b/resources/js/consola/pages/SalaMapa.test.tsx
@@ -118,13 +118,14 @@
         expect(AudioFalso).not.toHaveBeenCalled();
     });
 
-    it('no ofrece «Mapa en otra ventana» dentro de la ventana que ya es esa (MapaDeLaSala sin props)', async () => {
+    it('no ofrece «Mapa en otra ventana» dentro de la ventana que ya es esa (MapaDeLaSala sin otraVentana)', async () => {
         pedir.mockResolvedValue(sala);
         render(<SalaMapa />);
 
         const mapa = await esperarElMapa();
 
-        expect(mapa.getAttribute('data-props')).toBe('[]');
+        // Sólo el interruptor `iconos-de-vehiculos`, nunca `otraVentana`.
+        expect(mapa.getAttribute('data-props')).toBe('["iconosDeVehiculos"]');
     });
 
     it('un evento del store no rompe la página y dice el estado de la conexión en texto', async () => {
```

`resources/js/consola/components/sala/MapaVivo.rumbo.test.tsx` (nuevo, completo):

```tsx
import { act, render } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
import { MapaVivo } from './MapaVivo';

/*
 * Interruptor `iconos-de-vehiculos` en el mapa de la sala: el vehículo visto
 * desde arriba gira hacia donde avanza, con umbral contra el ruido del GPS,
 * quieto cuando el móvil está detenido, con el mapa girado y sin animación con
 * `prefers-reduced-motion`. MapLibre simulado: el marcador guarda su elemento
 * en el documento, como el de verdad.
 */

const manejadores = new Map<string, () => void>();
let orientacionDelMapa = 0;
let elementosCreados = 0;

class ResizeObserverDePrueba {
    observe() {}
    unobserve() {}
    disconnect() {}
}
vi.stubGlobal('ResizeObserver', ResizeObserverDePrueba);

vi.mock('maplibre-gl', () => ({
    Map: class {
        lienzo = document.createElement('canvas');
        constructor(public opciones: { container?: HTMLElement }) { opciones.container?.appendChild(this.lienzo); }
        getCanvas() { return this.lienzo; }
        addControl() { return this; }
        on(evento: string, cb: () => void) { manejadores.set(evento, cb); if (evento === 'load') { cb(); } return this; }
        off(evento: string) { manejadores.delete(evento); return this; }
        remove() {}
        easeTo() {}
        resize() {}
        fitBounds() { return this; }
        addSource() { return this; }
        getSource() { return undefined; }
        addLayer() { return this; }
        getLayer() { return {}; }
        setLayoutProperty() { return this; }
        flyTo() { return this; }
        getZoom() { return 14; }
        getBearing() { return orientacionDelMapa; }
        getContainer() { return document.createElement('div'); }
        panBy() { return this; }
    },
    NavigationControl: class {},
    Popup: class {
        setLngLat() { return this; }
        setDOMContent() { return this; }
        addTo() { return this; }
        on() { return this; }
        getElement() { return document.createElement('div'); }
        remove() { return this; }
    },
    Marker: class {
        elemento: HTMLElement;
        constructor({ element }: { element: HTMLElement }) { this.elemento = element; elementosCreados += 1; document.body.appendChild(element); }
        getElement() { return this.elemento; }
        setLngLat() { return this; }
        setOffset() { return this; }
        addTo() { return this; }
        remove() { this.elemento.remove(); }
    },
    setWorkerUrl: () => {},
}));

vi.mock('maplibre-gl/dist/maplibre-gl-worker.mjs?worker&url', () => ({ default: '/maplibre-gl-worker.js' }));
vi.mock('maplibre-gl/dist/maplibre-gl.css', () => ({}));

async function avanzar(): Promise<void> {
    await act(async () => {
        for (let vez = 0; vez < 3; vez += 1) {
            await Promise.resolve();
            await new Promise((resolver) => setTimeout(resolver, 0));
        }
    });
}

/** `prefers-reduced-motion`: `reduce` = true. Lo lee `sinAnimacion()` de MapaVivo. */
function movimientoReducido(reducido: boolean): void {
    vi.stubGlobal('matchMedia', (consulta: string) => ({
        matches: consulta.includes('no-preference') ? !reducido : reducido,
        media: consulta,
        addEventListener() {},
        removeEventListener() {},
        addListener() {},
        removeListener() {},
    }));
}

// Graneros; 0,0001° de latitud son ~11 m.
const LAT = -34.07;
const LNG = -70.73;
const metrosAlNorte = (m: number) => LAT + m / 111_195;

const patrulla = (tipo = 'moto') => ({
    turno_id: 7, codigo: 'M-07', tipo, tipo_label: 'Motocicleta', estado_despacho: 'disponible', estado_label: 'Disponible',
    estado_despacho_para_mostrar: 'disponible', latitud: LAT, longitud: LNG, actualizado_en: null, incidente_id: null, en_panico: false,
});

const sala = (tipo = 'moto') => ({
    incidentes: [],
    patrullas: [patrulla(tipo)],
    umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 },
    centro: { lat: LAT, lng: LNG },
    generado_en: 'x',
    umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 },
    transiciones: {},
});

const posicion = (latitud: number, longitud = LNG) => ({
    id: 1, codigo: 'M-07', tipo: 'moto', tipo_label: 'Motocicleta', estado: 'disponible', estado_label: 'Disponible',
    estado_despacho_para_mostrar: 'disponible', turno_id: 7, latitud, longitud, actualizado_en: '2026-09-23T12:00:05Z',
});

const icono = () => document.querySelector<HTMLElement>('[data-capa-de-marcador="moviles"] [data-rumbo]');

async function montar(iconosDeVehiculos: boolean, tipo = 'moto') {
    despachar({ tipo: 'sala/cargar', sala: sala(tipo) } as never);
    render(<MapaVivo iconosDeVehiculos={iconosDeVehiculos} />);
    await avanzar();
}

/*
 * El búfer de posiciones de la sala (`buferDePosiciones.ts`) junta las
 * posiciones a una por segundo: avanzar el reloj las deja pasar al store.
 */
async function moverA(latitud: number, longitud = LNG): Promise<void> {
    act(() => despachar({ tipo: 'patrulla/posicion', patrulla: posicion(latitud, longitud) } as never));
    await avanzar();
}

beforeEach(() => {
    restablecerParaPruebas();
    manejadores.clear();
    orientacionDelMapa = 0;
    elementosCreados = 0;
    document.body.innerHTML = '';
    movimientoReducido(false);
});

afterEach(() => {
    vi.unstubAllGlobals();
    vi.stubGlobal('ResizeObserver', ResizeObserverDePrueba);
});

describe('MapaVivo con iconos-de-vehiculos', () => {
    it('apagado, el marcador es el de siempre y no gira', async () => {
        await montar(false);
        await moverA(metrosAlNorte(100));

        expect(document.querySelector('[data-capa-de-marcador="moviles"] [data-vehiculo="moto"]')).not.toBeNull();
        expect(icono()).toBeNull();
    });

    it('encendido, dibuja el tipo del registro visto desde arriba, sin rumbo hasta que se mueva', async () => {
        await montar(true, 'bicicleta');

        expect(icono()!.dataset.vehiculo).toBe('bicicleta');
        expect(icono()!.dataset.rumbo).toBe('sin-dato');
        expect(icono()!.style.transform).toBe('');
    });

    it('gira hacia donde avanza, sin recrear el marcador, y anima a partir del segundo giro', async () => {
        await montar(true);
        const creados = elementosCreados;

        await moverA(LAT, LNG + 0.0005); // ~46 m al este
        expect(icono()!.style.transform).toBe('rotate(90deg)');
        expect(icono()!.style.transition).toBe('none');

        await moverA(metrosAlNorte(60), LNG + 0.0005); // ~60 m al norte
        expect(icono()!.style.transform).toBe('rotate(0deg)');
        expect(icono()!.style.transition).toContain('transform');
        expect(elementosCreados).toBe(creados);
    });

    it('bajo el umbral (ruido del GPS) y detenido no gira', async () => {
        await montar(true);
        await moverA(metrosAlNorte(50));
        expect(icono()!.style.transform).toBe('rotate(0deg)');

        await moverA(metrosAlNorte(50), LNG + 0.0001); // ~9 m al este: ruido
        await moverA(metrosAlNorte(50), LNG - 0.0001);
        await moverA(metrosAlNorte(50));

        expect(icono()!.style.transform).toBe('rotate(0deg)');
    });

    it('con prefers-reduced-motion gira sin animación', async () => {
        movimientoReducido(true);
        await montar(true);
        await moverA(metrosAlNorte(50));
        await moverA(metrosAlNorte(50), LNG + 0.001);

        expect(icono()!.style.transform).toBe('rotate(90deg)');
        expect(icono()!.style.transition).toBe('none');
    });

    it('descuenta el giro del mapa y acompaña al mapa cuando el operador lo gira', async () => {
        await montar(true);
        await moverA(metrosAlNorte(50));
        expect(icono()!.style.transform).toBe('rotate(0deg)');

        orientacionDelMapa = 30;
        act(() => manejadores.get('rotate')?.());

        expect(icono()!.style.transform).toBe('rotate(-30deg)');
        expect(icono()!.style.transition).toBe('none');
    });
});
```

`resources/js/consola/pages/Muro.iconos.test.tsx` (nuevo, completo):

```tsx
import { render } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { restablecerParaPruebas } from '@/consola/sala/store';
import type { Muro as DatosDelMuro } from '@/consola/sala/tipos';
import Muro from './Muro';

/* El interruptor `iconos-de-vehiculos` llega en `app` y el muro se lo pasa a su mapa. */
const app = vi.hoisted(() => ({ nombre: 'Seguridad', iconos_de_vehiculos: undefined as boolean | undefined }));
vi.mock('@inertiajs/react', () => ({ Head: () => null, usePage: () => ({ props: { app, auth: { usuario: null } } }) }));
const { rutaFalsa } = vi.hoisted(() => ({ rutaFalsa: (nombre: string) => `/${nombre}` }));
vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));
vi.mock('@/consola/sala/useSalaEnVivo', () => ({ useSalaEnVivo: () => {} }));
const propsDelMapa = vi.hoisted(() => [] as Array<Record<string, unknown>>);
vi.mock('@/consola/components/sala/MapaVivo', () => ({ MapaVivo: (props: Record<string, unknown>) => { propsDelMapa.push(props); return <section aria-label="Mapa de patrullas e incidentes" />; } }));

const muro: DatosDelMuro = {
    incidentes: [],
    patrullas: [],
    umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 },
    centro: { lat: 0, lng: 0 },
    generado_en: '2026-09-27T12:00:00Z',
    umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 },
};

describe('Muro: interruptor iconos-de-vehiculos', () => {
    beforeEach(() => {
        restablecerParaPruebas();
        propsDelMapa.length = 0;
    });

    it.each([[undefined, false], [false, false], [true, true]] as const)('con app.iconos_de_vehiculos = %s el mapa recibe %s', (valor, esperado) => {
        app.iconos_de_vehiculos = valor;

        render(<Muro muro={muro} />);

        expect(propsDelMapa.at(-1)).toMatchObject({ encuadre: 'continuo', iconosDeVehiculos: esperado });
    });
});
```

Verificación:

```bash
bash "$S/verificar.sh" iconos-de-vehiculos 4 --rojo 'npx vitest run resources/js/consola/components/sala/MapaVivo.rumbo.test.tsx resources/js/consola/pages/Muro.iconos.test.tsx'
bash "$S/verificar.sh" iconos-de-vehiculos 4 'npx vitest run resources/js/consola/components/sala resources/js/consola/pages'
bash "$S/verificar.sh" iconos-de-vehiculos 4 'npx tsc --noEmit'
```

Commit: `feat(sala): la sala, su segunda pantalla y el muro giran cada móvil hacia donde avanza`

## Tarea 5

**«Mapa operativo» del panel: el mismo ícono cenital, girado con `rotationAlignment: 'map'`, y el rumbo en el globo.**

Archivos: `resources/js/mapa.js`, `resources/js/geo/mapaDelPanel.iconos.test.ts` (nuevo).

Reglas: los marcadores del panel se recrean en cada `pintar()`, así que el giro va como opción del `Marker` (`rotation`, `rotationAlignment: 'map'`, MapLibre 6.9: MapLibre compone el giro con el del mapa) y sin animación. La raíz es el círculo: girarla entera sólo se nota en el vehículo. Las orientaciones viven en un `Map` del closure de `mapaOperativo()`, fuera del objeto de Alpine. Los SVG cenitales se importan de `consola/sala/iconos.ts` (una sola fuente; `mapa.js` ya importa TS de `geo/`). El texto del globo va por `contenidoDePopup` (`textContent`). Apagado (`iconosDeVehiculos = false`, por defecto), el marcador y la leyenda del panel no cambian. No se toca `MapaOperativo.php`.

```diff
--- a/resources/js/mapa.js
+++ b/resources/js/mapa.js
@@ -11,6 +11,8 @@
 import { encuadreInicial, ZOOM_SIN_MOVILES } from './mapa-encuadre.js';
 import { conPosicion, crearLimitador, datosRecargados, esRespuestaVigente, metodosDeRecarga, pedirDatos, RECARGA_POR_POSICION_CADA_MS } from './mapa-recarga.js';
 import { dibujarLimite } from './geo/limiteComunal';
+import { haciaDonde, orientar } from './geo/rumbo';
+import { ICONO_CENITAL_DE_VEHICULO } from './consola/sala/iconos';
 
 /**
  * El mapa de la central.
@@ -92,12 +94,23 @@
     bicicleta: '<svg width="17" height="17" viewBox="0 0 24 24" fill="currentColor"><path d="M18.5 13.5a3.5 3.5 0 100 7 3.5 3.5 0 000-7zm0 5.3a1.8 1.8 0 110-3.6 1.8 1.8 0 010 3.6zM5.5 13.5a3.5 3.5 0 100 7 3.5 3.5 0 000-7zm0 5.3a1.8 1.8 0 110-3.6 1.8 1.8 0 010 3.6zM14.8 6.4a1.2 1.2 0 100-2.4 1.2 1.2 0 000 2.4zM12 16.5l2.6-3.2-2-1.9-2.2 2.1L9 12l3-2.8 1.8 1.7h2.9v1.6h-2.3l-2.2 2.7 1.4 1.3H12z"/></svg>',
 };
 
-function mapaOperativo({ centro, patrullas, incidentes, calor, enVivo, puedeDespachar = false, sinUbicar = [] }) {
+/*
+ * Interruptor `iconos-de-vehiculos`: el móvil visto desde arriba, el mismo
+ * dibujo de la sala (`consola/sala/iconos.ts`), como texto SVG por tipo.
+ */
+const ICONOS_CENITALES = Object.fromEntries(Object.entries(ICONO_CENITAL_DE_VEHICULO).map(([tipo, { svg }]) => [tipo, svg]));
+
+function mapaOperativo({ centro, patrullas, incidentes, calor, enVivo, puedeDespachar = false, sinUbicar = [], iconosDeVehiculos = false }) {
+    // Hacia dónde avanza cada móvil (`geo/rumbo.ts`), por id. Fuera del objeto
+    // de Alpine a propósito: no es estado que la vista tenga que observar.
+    const orientaciones = new Map();
+
     return {
         capa: 'operativo',
         // La leyenda pinta EXACTAMENTE los mismos iconos que los marcadores: si
         // se duplicaran en el Blade, tarde o temprano dirían cosas distintas.
-        iconosVehiculo: ICONOS_VEHICULO,
+        iconosVehiculo: iconosDeVehiculos ? ICONOS_CENITALES : ICONOS_VEHICULO,
+        iconosDeVehiculos,
         mapa: null,
         marcadores: [],
         leyenda: '',
@@ -913,7 +926,18 @@
                 'cursor:pointer', 'color:#fff',
             ].join(';');
 
-            el.innerHTML = ICONOS_VEHICULO[patrulla.tipo] ?? ICONOS_VEHICULO.auto;
+            // Con el interruptor, la raíz entera gira (es un círculo: sólo se
+            // nota el vehículo) y MapLibre la alinea al mapa aunque se gire.
+            const orientacion = iconosDeVehiculos
+                ? orientar(orientaciones.get(patrulla.id), { lat: patrulla.latitud, lng: patrulla.longitud })
+                : null;
+
+            if (orientacion !== null) {
+                orientaciones.set(patrulla.id, orientacion);
+            }
+
+            const iconos = iconosDeVehiculos ? ICONOS_CENITALES : ICONOS_VEHICULO;
+            el.innerHTML = iconos[patrulla.tipo] ?? iconos.auto;
             el.title = `${patrulla.codigo} · ${patrulla.tipo_label ?? ''}`;
 
             // Una posición vieja se muestra translúcida: el móvil está en el mapa
@@ -922,11 +946,14 @@
                 el.style.opacity = '0.45';
             }
 
-            const marcador = new this.gl.Marker({ element: el })
+            const giro = orientacion === null ? {} : { rotation: orientacion.grados ?? 0, rotationAlignment: 'map' };
+            const marcador = new this.gl.Marker({ element: el, ...giro })
                 .setLngLat([patrulla.longitud, patrulla.latitud])
                 .setPopup(new this.gl.Popup().setDOMContent(contenidoDePopup([
                     { texto: patrulla.codigo, tag: 'strong' },
                     { texto: `${patrulla.tipo_label ?? ''} · ${patrulla.estado_label}` },
+                    // El giro en palabras (1.1.1); `contenidoDePopup` salta el vacío.
+                    { texto: orientacion === null ? '' : orientacion.grados === null ? 'sin rumbo todavía' : `avanza ${haciaDonde(orientacion.grados)}` },
                     { texto: `posición: ${patrulla.actualizado_hace ?? 'desconocida'}`, tag: 'small' },
                     // La señal y la batería en palabras (F4-36, F4-39): la
                     // opacidad de arriba sola no la distingue todo el mundo, y
```

`resources/js/geo/mapaDelPanel.iconos.test.ts` (nuevo, completo):

```ts
import { beforeEach, describe, expect, it } from 'vitest';
import '../mapa.js';
import { ICONO_CENITAL_DE_VEHICULO, ICONO_DE_VEHICULO } from '../consola/sala/iconos';

/*
 * «Mapa operativo» del panel (`resources/js/mapa.js`, oculto tras
 * `mapas-del-panel`) con el interruptor `iconos-de-vehiculos`: el mismo dibujo
 * cenital de la sala y el giro con `geo/rumbo.ts`. MapLibre simulado: sólo
 * importa con qué opciones se crea cada marcador.
 */

type OpcionesDeMarcador = { element: HTMLElement; rotation?: number; rotationAlignment?: string };
type Componente = {
    gl: unknown;
    mapa: unknown;
    iconosVehiculo: Record<string, string>;
    marcarPatrulla: (patrulla: Record<string, unknown>) => void;
};

const creados: OpcionesDeMarcador[] = [];
const fichas: Node[] = [];

class MarcadorFalso {
    constructor(opciones: OpcionesDeMarcador) { creados.push(opciones); }
    setLngLat() { return this; }
    setPopup() { return this; }
    addTo() { return this; }
    remove() {}
}

class GloboFalso {
    setDOMContent(nodo: Node) { fichas.push(nodo); return this; }
}

const normal = (svg: string): string => {
    const caja = document.createElement('div');
    caja.innerHTML = svg;

    return caja.innerHTML;
};

const LAT = -34.07;
const patrulla = (latitud: number, tipo = 'moto') => ({
    id: 3, codigo: 'M-03', tipo, tipo_label: 'Motocicleta', estado_label: 'Disponible', color: 'success', latitud, longitud: -70.73,
});

function componente(iconosDeVehiculos?: boolean): Componente {
    const fabrica = (window as unknown as { mapaOperativo: (o: Record<string, unknown>) => Componente }).mapaOperativo;
    const c = fabrica({ centro: { lat: LAT, lng: -70.73 }, patrullas: [], incidentes: [], calor: [], enVivo: [], ...(iconosDeVehiculos === undefined ? {} : { iconosDeVehiculos }) });
    c.gl = { Marker: MarcadorFalso, Popup: GloboFalso };
    c.mapa = {};

    return c;
}

beforeEach(() => {
    creados.length = 0;
    fichas.length = 0;
});

describe('mapa del panel con iconos-de-vehiculos', () => {
    it('apagado (por defecto), el marcador de siempre: silueta de lado y sin giro', () => {
        const c = componente();
        c.marcarPatrulla(patrulla(LAT));
        c.marcarPatrulla(patrulla(LAT + 60 / 111_195));

        expect(creados[1]!.rotation).toBeUndefined();
        expect(creados[1]!.rotationAlignment).toBeUndefined();
        // La silueta de lado de la moto (la copia del panel, sin `aria-hidden`).
        expect(creados[1]!.element.innerHTML).toContain('M18.5 13a3.5 3.5');
        expect(creados[1]!.element.innerHTML).not.toBe(normal(ICONO_CENITAL_DE_VEHICULO.moto!.svg));
        expect(c.iconosVehiculo.moto).not.toBe(ICONO_CENITAL_DE_VEHICULO.moto!.svg);
        expect(ICONO_DE_VEHICULO.moto!.svg).toContain('M18.5 13a3.5 3.5');
    });

    it('encendido, el ícono cenital gira hacia donde avanza, alineado al mapa, y la ficha lo dice', () => {
        const c = componente(true);
        c.marcarPatrulla(patrulla(LAT));
        c.marcarPatrulla(patrulla(LAT + 60 / 111_195));

        expect(creados[0]!.rotation).toBe(0);
        expect(creados[1]!.rotation).toBeCloseTo(0, 0);
        expect(creados[1]!.rotationAlignment).toBe('map');
        expect(creados[1]!.element.innerHTML).toBe(normal(ICONO_CENITAL_DE_VEHICULO.moto!.svg));
        expect(fichas[0]!.textContent).toContain('sin rumbo todavía');
        expect(fichas[1]!.textContent).toContain('avanza hacia el norte');
        // La leyenda del panel muestra el mismo dibujo que el marcador.
        expect(c.iconosVehiculo.moto).toBe(ICONO_CENITAL_DE_VEHICULO.moto!.svg);
    });

    it('detenido o con ruido bajo el umbral conserva el último rumbo', () => {
        const c = componente(true);
        c.marcarPatrulla(patrulla(LAT));
        c.marcarPatrulla({ ...patrulla(LAT), longitud: -70.7295 }); // ~46 m al este
        c.marcarPatrulla({ ...patrulla(LAT + 8 / 111_195), longitud: -70.7295 }); // 8 m: ruido

        expect(creados[1]!.rotation).toBeCloseTo(90, 0);
        expect(creados[2]!.rotation).toBeCloseTo(90, 0);
    });
});
```

Verificación:

```bash
bash "$S/verificar.sh" iconos-de-vehiculos 5 --rojo 'npx vitest run resources/js/geo/mapaDelPanel.iconos.test.ts'
bash "$S/verificar.sh" iconos-de-vehiculos 5 'npx vitest run resources/js/geo'
bash "$S/verificar.sh" iconos-de-vehiculos 5 'node --test tests/js/mapa-encuadre.test.js tests/js/mapa-marcador.test.js tests/js/mapa-recarga.test.js'
bash "$S/verificar.sh" iconos-de-vehiculos 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/IconosDeVehiculosEnElPanelTest.php tests/Feature/MapasDelPanelTest.php'
```

Commit: `feat(panel): el mapa operativo gira los móviles hacia donde avanzan, tras el interruptor`

## Tarea 6

**Documentación, CHANGELOG y la prueba en navegador.**

Archivos: `docs/superpowers/specs/2026-11-19-iconos-de-vehiculos-design.md` (nuevo: copiar el diseño entregado en `/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/diseno-iconos-de-vehiculos.md` tal cual), `CHANGELOG.md`, `CLAUDE.md`, `e2e/tests/consola-iconos-de-vehiculos.spec.ts` (nuevo).

- `CHANGELOG.md`, bajo `## [Sin publicar]` → `### Agregado`, una entrada: **Los móviles en los mapas de la central pueden verse como Google Maps** — interruptor `iconos-de-vehiculos` (nace apagado; `php artisan feature iconos-de-vehiculos encendida|apagada`): sala, mapa en otra pantalla, muro y «Mapa operativo» dibujan cada móvil visto desde arriba según el tipo de su registro (auto, moto, bicicleta) y lo giran hacia donde avanza, con el rumbo calculado en el navegador entre posiciones a 20 m o más (detenido no gira; sin rumbo todavía, mira al norte). El estado sigue en el color, el nombre y la ficha, que ahora dice «avanza hacia el …». Sin animación con «reducir movimiento». **Al desplegar:** nada; sin migraciones, variables ni APK. Las pantallas lo toman al recargar. Candados: `tests/Feature/Consola/IconosDeVehiculosTest.php`, `tests/Feature/IconosDeVehiculosEnElPanelTest.php`, `resources/js/geo/rumbo.test.ts`, `resources/js/consola/sala/marcadores.cenital.test.ts`, `resources/js/consola/components/sala/MapaVivo.rumbo.test.tsx`, `resources/js/geo/mapaDelPanel.iconos.test.ts`.
- `CLAUDE.md`, sección «Interruptores (Pennant)», tras el párrafo de `mapas-del-panel`, dos líneas: `iconos-de-vehiculos` (nace apagado) dibuja los móviles vistos desde arriba y girados en los mapas de la central; el tipo sale del registro (`Vehiculo.tipo`), el rumbo se calcula en el navegador (`resources/js/geo/rumbo.ts`) y no viaja ni se guarda; llega por `app.iconos_de_vehiculos` y por `@js` en el Blade del panel.
- El spec de Playwright (abajo) se escribe; se corre en la tarea final con `seg-e2e.sh` (los worktrees no tienen `e2e/node_modules`, así que aquí no se tipa aparte).

`e2e/tests/consola-iconos-de-vehiculos.spec.ts` (nuevo, completo):

```ts
/*
 * Interruptor `iconos-de-vehiculos` en el mapa vivo, medido sobre
 * `/consola/muro` con datos inyectados por `page.route` (mismo patrón que
 * `consola-mapa-marcadores.spec.ts`). El interruptor se enciende inyectando
 * `app.iconos_de_vehiculos` en la página: que el servidor lo mande lo cobra
 * `tests/Feature/Consola/IconosDeVehiculosTest.php`; el giro con posiciones
 * sucesivas, `MapaVivo.rumbo.test.tsx`.
 *
 * - Un ícono cenital por tipo del registro (auto, moto, bicicleta).
 * - El estado sigue en el nombre accesible (1.4.1) y el círculo de color con
 *   borde blanco (1.4.11), en claro y en oscuro.
 * - La leyenda explica el vehículo visto desde arriba.
 * - Apagado, ningún ícono gira.
 */
import { expect, test, type Browser, type Page, type Route } from '@playwright/test';
import fs from 'node:fs';
import { claveDeLasCuentasDemo } from './credenciales';
import { sembrarCodigoMfa } from './tinker';
import { simularTeselasDeTerceros } from './teselasDeTerceros';

const SESION = '.auth/iconos-de-vehiculos-operador.json';
const CORREO = 'operador@seguridad.test';
const CODIGO_MFA_DE_PRUEBA = '246810';

async function ingresarComoOperador(browser: Browser): Promise<void> {
  if (fs.existsSync(SESION) && Date.now() - fs.statSync(SESION).mtimeMs < 20 * 60_000) {
    return;
  }

  const contexto = await browser.newContext({ locale: 'es-CL', storageState: { cookies: [], origins: [] } });

  await simularTeselasDeTerceros(contexto);
  const page = await contexto.newPage();
  await page.goto('/login');
  await page.locator('#email').fill(CORREO);
  await page.locator('#password').fill(claveDeLasCuentasDemo());
  await page.locator('button[type="submit"]').click();
  await page.waitForURL((url) => !url.pathname.endsWith('/login'), { timeout: 15_000 });

  if (page.url().includes('/verificar-mfa') || page.url().includes('/mfa')) {
    await page.waitForSelector('input.muni-otp', { timeout: 10_000 });
    sembrarCodigoMfa(CORREO, CODIGO_MFA_DE_PRUEBA);
    const casillas = page.locator('input.muni-otp');
    for (let i = 0; i < CODIGO_MFA_DE_PRUEBA.length; i++) {
      await casillas.nth(i).fill(CODIGO_MFA_DE_PRUEBA[i]);
    }
  }

  await page.waitForURL((url) => url.pathname.startsWith('/consola'), { timeout: 20_000 });
  await contexto.storageState({ path: SESION });
  await contexto.close();
}

test.beforeAll(async ({ browser }) => ingresarComoOperador(browser));
test.use({ storageState: SESION });

const LAT = -34.0647;
const LNG = -70.727;
const TIPOS = [['auto', 'Automóvil'], ['moto', 'Motocicleta'], ['bicicleta', 'Bicicleta']] as const;
const ESTADOS = [['disponible', 'Disponible'], ['en_camino', 'En camino'], ['en_sitio', 'En sitio']] as const;

function datosDelMuro(original: Record<string, unknown>): Record<string, unknown> {
  const patrullas = TIPOS.map(([tipo, etiqueta], i) => ({
    turno_id: 820_000 + i,
    codigo: `M-${String(i + 1).padStart(2, '0')}`,
    tipo,
    tipo_label: etiqueta,
    estado_despacho: ESTADOS[i]![0],
    estado_label: ESTADOS[i]![1],
    estado_despacho_para_mostrar: ESTADOS[i]![0],
    latitud: LAT - 0.004 * i,
    longitud: LNG - 0.005 * i,
    actualizado_en: new Date().toISOString(),
    incidente_id: null,
    en_panico: false,
  }));

  return { ...original, incidentes: [], patrullas, generado_en: new Date().toISOString() };
}

async function inyectarEnElHtml(route: Route, encendido: boolean): Promise<void> {
  const respuesta = await route.fetch();
  const html = await respuesta.text();
  const salida = html.replace(/(<script[^>]*data-page="app"[^>]*>)([\s\S]*?)(<\/script>)/, (_t, abre: string, json: string, cierra: string) => {
    const pagina = JSON.parse(json) as { props: { muro: Record<string, unknown>; app: Record<string, unknown> } };
    pagina.props.muro = datosDelMuro(pagina.props.muro);
    pagina.props.app = { ...pagina.props.app, iconos_de_vehiculos: encendido };

    return abre + JSON.stringify(pagina).replace(/</g, '\\u003c') + cierra;
  });
  await route.fulfill({ response: respuesta, body: salida });
}

async function inyectarEnElEstado(route: Route): Promise<void> {
  const respuesta = await route.fetch();
  const original = (await respuesta.json()) as Record<string, unknown>;
  await route.fulfill({ response: respuesta, json: datosDelMuro(original) });
}

async function abrirMuro(page: Page, encendido: boolean): Promise<void> {
  await page.setViewportSize({ width: 1920, height: 1080 });
  await page.route(/\/consola\/muro$/, (route) => inyectarEnElHtml(route, encendido));
  await page.route(/\/consola\/muro\/estado/, (route) => inyectarEnElEstado(route));
  await page.goto('/consola/muro');
  await expect(page.locator('[data-capa-de-marcador="moviles"]').first()).toBeAttached({ timeout: 20_000 });
}

const CAPTURAS = process.env.CAPTURAS_ICONOS ?? '';

test('encendido: cada móvil se dibuja visto desde arriba según su tipo y conserva el estado en palabras', async ({ page }) => {
  await abrirMuro(page, true);

  for (const [i, [tipo, etiqueta]] of TIPOS.entries()) {
    const marcador = page.locator('[data-capa-de-marcador="moviles"]', { has: page.locator(`[data-rumbo][data-vehiculo="${tipo}"]`) });
    await expect(marcador).toHaveCount(1);
    await expect(marcador).toHaveAttribute('aria-label', new RegExp(`${etiqueta}, ${ESTADOS[i]![1]}`));
    // El círculo de color con borde blanco sigue ahí (1.4.11): el ícono va encima.
    const borde = await marcador.locator('span.rounded-full').first().evaluate((el) => getComputedStyle(el).borderTopColor);
    expect(borde).toBe('rgb(255, 255, 255)');
    // Sin rumbo todavía: de frente al norte, sin transformación.
    await expect(marcador.locator('[data-rumbo]')).toHaveAttribute('data-rumbo', 'sin-dato');
  }

  for (const esquema of ['light', 'dark'] as const) {
    await page.emulateMedia({ colorScheme: esquema });

    if (CAPTURAS) {
      await page.screenshot({ path: `${CAPTURAS}/iconos-de-vehiculos-${esquema}.png` });
    }
  }
});

test('encendido: la leyenda explica el vehículo visto desde arriba', async ({ page }) => {
  await abrirMuro(page, true);
  await page.getByText('Leyenda del mapa', { exact: true }).click();
  const leyenda = page.getByRole('region', { name: 'Leyenda del mapa' });

  await expect(leyenda.getByText('Patrullas: vehículo visto desde arriba, con el frente hacia donde avanza')).toBeVisible();
  for (const [, etiqueta] of TIPOS) {
    await expect(leyenda.getByText(etiqueta, { exact: true })).toBeVisible();
  }
});

test('apagado: el marcador de siempre, nada gira', async ({ page }) => {
  await abrirMuro(page, false);

  await expect(page.locator('[data-capa-de-marcador="moviles"]')).toHaveCount(3);
  await expect(page.locator('[data-rumbo]')).toHaveCount(0);
});
```

Verificación:

```bash
bash "$S/verificar.sh" iconos-de-vehiculos 6 'test -f docs/superpowers/specs/2026-11-19-iconos-de-vehiculos-design.md && grep -q "iconos-de-vehiculos" CHANGELOG.md && grep -q "iconos-de-vehiculos" CLAUDE.md'
bash "$S/verificar.sh" iconos-de-vehiculos 6 'grep -q "iconos_de_vehiculos: encendido" e2e/tests/consola-iconos-de-vehiculos.spec.ts'
```

Commit: `docs(consola): íconos de vehículos que giran: diseño, changelog y prueba en navegador`

## Tarea final

Cada comando con `bash "$S/verificar.sh" iconos-de-vehiculos final '<cmd>'`:

```bash
bash "$S/verificar.sh" iconos-de-vehiculos final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" iconos-de-vehiculos final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" iconos-de-vehiculos final 'npm run test:js'
bash "$S/verificar.sh" iconos-de-vehiculos final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" iconos-de-vehiculos final 'npx tsc --noEmit'
bash "$S/verificar.sh" iconos-de-vehiculos final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" iconos-de-vehiculos final './vendor/bin/pint --test'
bash "$S/verificar.sh" iconos-de-vehiculos final 'red-team-fuzzer .'
bash "$S/verificar.sh" iconos-de-vehiculos final 'universal-pattern-detector --with-semgrep .'
bash "$S/verificar.sh" iconos-de-vehiculos final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" preparar'
bash "$S/verificar.sh" iconos-de-vehiculos final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" probar tests/consola-iconos-de-vehiculos.spec.ts tests/consola-mapa-marcadores.spec.ts tests/consola-muro.spec.ts tests/consola-sala-leyenda-con-scroll.spec.ts'
bash "$S/verificar.sh" iconos-de-vehiculos final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" bajar'
```

## Fuera de alcance

- **Girar el móvil durante la reproducción del recorrido** (capa «recorrido» de la sala y `ReproduccionDeIncidente`): sigue con la silueta de lado; la leyenda de esa capa lo dice.
- **App de terreno**: no dibuja patrullas (sólo `CroquisDelDestino`, flecha al destino); no tiene interruptor y su vuelta atrás es el APK.
- **Rumbo del sensor** (brújula o `heading` del GPS nativo): exige APK y un campo nuevo en la posición; el cálculo entre posiciones basta para lo pedido.
- **Mostrar el interruptor en «Interruptores del sistema»** del panel: hoy se maneja con `php artisan feature`; sumarlo a `InterruptoresAdministrables` es decisión de César.
- **Que las pantallas abiertas tomen el cambio sin recargar** (el muro 24/7): depende del plan de recarga tras despliegue / versión nueva en pantallas.
- La clave del marcador de patrulla usa `estado_despacho` crudo y no `estado_despacho_para_mostrar` (`MapaVivo.tsx:677`): hallazgo aparte, no de este plan.

PLAN_LISTO
