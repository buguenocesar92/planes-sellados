# Plan

Que las pantallas 24/7 de la consola se enteren de un despliegue: el muro (televisor) se recarga solo cuando hay versión nueva y una vez al día en la madrugada, siempre sin un aviso sin confirmar ni un pánico en pantalla; la sala (y su mapa en otra ventana) muestra un aviso persistente «Hay una versión nueva del sistema — Actualizar» y nunca se recarga sola. Todo detrás del interruptor Pennant `version-nueva-en-pantallas`, que nace apagado.

## Diagnóstico

**Qué pasa hoy (rama `feature/claude-version-nueva-en-pantallas-20261119`, desde `develop` en `f9ff646a`).**

- El servidor YA calcula una versión de los assets: `app/Http/Middleware/HandleInertiaRequests.php:51-54` delega en el padre, que devuelve `hash('xxh128', …)` del `public/build/manifest.json` o de `app.asset_url` (`vendor/inertiajs/inertia-laravel/src/Middleware.php:50-65`). Inertia sólo la compara en las visitas con cabecera `X-Inertia` (`Middleware.php`, `handle()`: `if (! $request->header(Header::INERTIA)) return $response;` antes del `onVersionChange`). El cliente la recibe en `usePage().version` (`node_modules/@inertiajs/core/types/types.d.ts:141`, `version: string | null`).
- La sala y el muro no navegan: todo lo que piden después de cargar pasa por `pedir()` (`resources/js/consola/sala/api.ts:77-104`), un `fetch` JSON que no lleva `X-Inertia` y no mira ninguna versión. La sala (`pages/Sala.tsx:63`), su mapa en otra ventana (`pages/SalaMapa.tsx:55`) y el muro (`pages/Muro.tsx:197`) reconcilian con `useSalaEnVivo`, que pide el estado una vez por minuto mientras la pestaña se ve (`sala/alDia.ts:18,45`, cableado en `sala/useSalaEnVivo.ts:297-303`) y en cada evento de Reverb. Resultado: tras un release, el bundle viejo sigue hablando con el servidor nuevo indefinidamente; el muro no libera memoria nunca; y un `lazy()` del bundle viejo (p. ej. `MapaDeLaSala`, `Sala.tsx:52`) puede pedir un chunk que la imagen nueva ya no trae.
- Ya existe el canal para avisar sin petición extra: cada respuesta JSON de la consola pasa por `HandleInertiaRequests` (está en el grupo de `routes/consola.php:63-84`, que incluye `consola.sala.estado`, `consola.muro.estado` y `consola.sala.llegadas`).

**Decisión de diseño: cabecera en las respuestas JSON, no Reverb.**

- `HandleInertiaRequests::handle()` agrega `X-Consola-Version: <version()>` a toda respuesta JSON que no sea una visita de Inertia. Es el mismo hash que Inertia ya publica en el HTML de cada página (no es dato nuevo ni sensible). Ninguna consulta extra: viaja en la reconciliación de cada minuto, en las acciones y en las llegadas. Detección en ≤ 60 s con la pestaña a la vista.
- `pedir()` lee la cabecera y la compara con la versión con la que se cargó la página (`usePage().version`). La comparación la hace un módulo nuevo `sala/versionDelSistema.ts` (store externo con `useSyncExternalStore`, mismo patrón que `sala/sesionVencida.ts`).
- Descartado un evento de Reverb tras el despliegue: exige un paso nuevo en el workflow de deploy, un canal y un emisor, y no llega a una pestaña con el socket suspendido; la cabecera llega sola con el primer pedido tras volver.
- El interruptor se decide en el cliente: la cabecera va siempre (barata), y la página recibe `app.version_nueva` = `null` (apagado) o los ajustes de `config/consola.php` (encendido). Es un closure: las respuestas JSON no resuelven la prop compartida ni consultan Pennant. Apagado no cambia nada. Encendido rige desde la próxima carga de cada pantalla.

**Muro (`pages/Muro.tsx`, nadie lo toca).** Se recarga (`window.location.reload()`) cuando hay versión nueva o cuando toca la higiene diaria, y sólo si la pantalla está tranquila durante `quietud_segundos` seguidos. «Tranquila» = ningún incidente `sin_confirmar` (`listas.avisos`, `sala/store.ts:183`), ningún pánico abierto (`es_panico` en pendientes o en curso), conexión no `conectando`, sondeo `al_dia` (`store.ts:44-50`) y `navigator.onLine`. Lo de la red no es adorno: recargar con la red caída deja al televisor en la página de error del navegador, que no se recupera sola. Un incidente vencido NO bloquea (en el muro uno puede quedar «vencido hace 2 d» y no habría recarga nunca). El reloj es local (cada 15 s mira el store; ninguna petición). Guarda contra bucle: tras recargar por versión no repite antes de 10 min (`sessionStorage`, en try/catch como `sesionVencida.ts`). Higiene: si la página se cargó antes de las `higiene_hora`:00 de hoy y ahora cae dentro de la ventana de `higiene_ventana_minutos`; si en toda la ventana nunca hubo calma, ese día no se recarga.

**Sala y mapa en otra ventana.** Nunca se recargan solos. `components/sala/AvisoDeVersionNueva.tsx`: `role="status"` (polite) que existe siempre vacío —como el de avisos nuevos (`Sala.tsx:290-296`): un `status` que se monta junto con su texto no se anuncia—, en flujo y DESPUÉS de `AvisosDeSla`, `AvisosDeTerritorio`, la barra y la franja del 409 (antes de `NotaDeNovedades`, `Sala.tsx:340`): nunca encima de un aviso urgente, nunca fijo (2.4.11), no roba el foco, no se cierra con Esc. Botón `Boton` (44×44, foco visible con `outline`) «Actualizar».

**`useSesionViva` (pedido 5): confirmado redundante, pero queda FUERA de este plan.** Lee el código: `sala/useSesionViva.ts:14,24-29,37` pide `GET /consola/sala/estado` cada 10 min con la pestaña visible y la sesión vigente, y descarta la respuesta. `sala/alDia.ts:45-49` ya pide el mismo estado cada 60 s con la pestaña visible (vía `despachar({ tipo: 'reconciliar' })`, `useSalaEnVivo.ts:297-303`), al volver a primer plano y al recuperar la red; en contingencia el sondeo de 10 s (`useSalaEnVivo.ts`, cabecera) también renueva la sesión; con la sesión vencida ninguno de los dos pide. Las dos páginas que lo usan (`Sala.tsx:68`, `SalaMapa.tsx:84`) montan `useSalaEnVivo`. Única diferencia: `SalaMapa` monta `useSalaEnVivo` sólo cuando la primera carga del mapa terminó bien (`SalaMapa.tsx:52-55`); con la carga en error no hay sondeo, y ahí el latido sí mantenía la sesión. Ahorro: 6 peticiones/h por puesto. Se deja fuera porque el plan `sesion-inactiva` (Tarea 5, `plan-seguridad-sesion-inactiva.md:2044`) edita el comentario de cabecera de `useSesionViva.ts` y declara «retirar `useSesionViva`» fuera de su alcance (`:2086`): borrarlo acá produce un conflicto modificar/borrar al integrar los dos. Receta para después de que `sesion-inactiva` llegue a `develop`: ver «Fuera de alcance».

**Con qué choca (verificado).**

- `tests/Feature/Consola/MarcaDeLaConsolaTest.php:59` exige la lista cerrada de claves de `app`: hay que sumar `version_nueva` (medido en el prototipo: falla sin el ajuste).
- `tests/Feature/InterruptoresDeFeaturesTest.php:50-68`: la feature nueva debe aparecer con comillas en `app/` (la constante del middleware lo cumple).
- `tests/Feature/DocumentacionAlDiaTest.php`: las tres variables nuevas van en `.env.example` (comentadas, como `CONSOLA_NOVEDADES_*`, `.env.example:376-380`).
- Plan `sesion-inactiva`: agrega `cierre-por-inactividad` después de `consola-react` en `config/features.php`; acá se agrega al FINAL del arreglo para no tocar las mismas líneas. Monta su aviso en `app.tsx`; acá no se toca `app.tsx`.

**Prototipo.** Todo el código de este plan se corrió fuera del repo (checkout desechable + copia de `resources/js`): Pest de la Tarea 1 junto con `MarcaDeLaConsolaTest`, `InterruptoresDeFeaturesTest`, `DocumentacionAlDiaTest`, `VistaMuroTest`, `PropsCompartidasSinPiiTest`, `DemostracionAnunciadaTest`, `ConsolaSinCacheTest`, `ConsolaRespondeInertiaTest` y `SalaTest` en verde; PHPStan nivel 8 y Pint en verde sobre los archivos PHP tocados; Vitest de las Tareas 2-4 (99 casos en 10 archivos, incluidas las variantes `Sala.*.test.tsx` y `useSalaEnVivo.test.tsx`) en verde; `tsc --noEmit` sin errores.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Un store externo mínimo con suscriptores (el mismo idioma que `sesionVencida.ts` y `store.ts`) y funciones puras para decidir la recarga; un Observer formal no agrega nada.

## Tarea 1

**Servidor: cabecera de versión, prop `app.version_nueva`, interruptor y ajustes.**

Archivos que cambian (aplicar estos diffs tal cual; están medidos contra `f9ff646a`):

`app/Http/Middleware/HandleInertiaRequests.php`

```diff
diff --git a/app/Http/Middleware/HandleInertiaRequests.php b/app/Http/Middleware/HandleInertiaRequests.php
index 30bf90ef..a03b64f5 100644
--- a/app/Http/Middleware/HandleInertiaRequests.php
+++ b/app/Http/Middleware/HandleInertiaRequests.php
@@ -11,6 +11,8 @@ use Closure;
 use Illuminate\Http\Request;
 use Inertia\Inertia;
 use Inertia\Middleware;
+use Inertia\Support\Header;
+use Laravel\Pennant\Feature;
 use Symfony\Component\HttpFoundation\Response;
 use Tighten\Ziggy\Ziggy;
 
@@ -27,6 +29,15 @@ use Tighten\Ziggy\Ziggy;
  */
 class HandleInertiaRequests extends Middleware
 {
+    /**
+     * La cabecera con la versión de los assets en las respuestas JSON de la
+     * consola (plan version-nueva-en-pantallas). La lee `sala/api.ts`.
+     */
+    public const CABECERA_DE_VERSION = 'X-Consola-Version';
+
+    /** El interruptor: apagado, el cliente ignora la cabecera y nada cambia. */
+    public const INTERRUPTOR_VERSION_NUEVA = 'version-nueva-en-pantallas';
+
     /**
      * La vista raíz de la consola.
      *
@@ -77,7 +88,27 @@ class HandleInertiaRequests extends Middleware
     {
         Inertia::encryptHistory();
 
-        return parent::handle($request, $next);
+        $respuesta = parent::handle($request, $next);
+
+        /*
+         * La sala y el muro no navegan: sus pedidos son `fetch` JSON y nadie
+         * compara la versión de los assets, así que el bundle viejo seguía
+         * hablando con el servidor nuevo días enteros. La versión viaja en la
+         * respuesta que ya se hace (ninguna consulta extra) y el cliente decide
+         * qué hacer con ella. Es el mismo hash del manifiesto que Inertia ya
+         * publica en el HTML de cada página: no es un dato nuevo ni sensible.
+         * Va siempre, con el interruptor apagado también: quien decide es el
+         * cliente, que sólo la mira si `app.version_nueva` no es null.
+         */
+        if (! $request->header(Header::INERTIA) && $request->expectsJson()) {
+            $version = $this->version($request);
+
+            if (is_string($version) && $version !== '') {
+                $respuesta->headers->set(self::CABECERA_DE_VERSION, $version);
+            }
+        }
+
+        return $respuesta;
     }
 
     /**
@@ -113,6 +144,10 @@ class HandleInertiaRequests extends Middleware
                 // 404. En producción el entorno corta antes de consultar el
                 // interruptor. El muro no saluda a nadie: siempre false.
                 'demostracion' => ! $esElMuro && $this->ofreceDemostracion($request),
+                // Versión nueva tras un despliegue (interruptor
+                // `version-nueva-en-pantallas`): null apagado. Closure: las
+                // respuestas JSON no lo resuelven ni consultan el interruptor.
+                'version_nueva' => fn (): ?array => $this->ajustesDeVersionNueva(),
             ],
 
             /*
@@ -237,6 +272,25 @@ class HandleInertiaRequests extends Middleware
         return $usuario instanceof User && EntornoDeDemo::ofreceA($usuario);
     }
 
+    /**
+     * Cómo reacciona la consola a una versión nueva, o null con el interruptor
+     * apagado. Son horas y plazos de `config/consola.php`, nada personal.
+     *
+     * @return array{higiene_hora: int, higiene_ventana_minutos: int, quietud_segundos: int}|null
+     */
+    private function ajustesDeVersionNueva(): ?array
+    {
+        if (! Feature::active(self::INTERRUPTOR_VERSION_NUEVA)) {
+            return null;
+        }
+
+        return [
+            'higiene_hora' => (int) config('consola.pantallas.higiene_hora', 4),
+            'higiene_ventana_minutos' => (int) config('consola.pantallas.higiene_ventana_minutos', 120),
+            'quietud_segundos' => (int) config('consola.pantallas.quietud_segundos', 60),
+        ];
+    }
+
     /**
      * Un mensaje flash, o nada.
      *
```

`config/features.php` (al FINAL del arreglo, no junto a `consola-react`: el plan `sesion-inactiva` escribe ahí)

```diff
diff --git a/config/features.php b/config/features.php
index bbe9b107..070789b7 100644
--- a/config/features.php
+++ b/config/features.php
@@ -151,4 +151,16 @@ return [
     // App\Support\Acceso\MetodoFuerteParaAdministradores.
     'metodo-fuerte-para-administradores' => false,
 
+    // Versión nueva en las pantallas 24/7 de la consola (plan
+    // version-nueva-en-pantallas). Nace APAGADO: apagado, nada cambia. Encendido,
+    // tras un despliegue la sala (y su mapa en otra ventana) muestra «Hay una
+    // versión nueva del sistema — Actualizar» y el operador decide cuándo; el
+    // muro (televisor) se recarga solo cuando no hay ningún aviso sin confirmar
+    // ni pánico abierto, y además una vez al día en la madrugada. Horas y
+    // plazos en config/consola.php («pantallas»). Surte efecto en la próxima
+    // carga de cada pantalla:
+    //
+    //   php artisan feature version-nueva-en-pantallas encendida
+    'version-nueva-en-pantallas' => false,
+
 ];
```

`config/consola.php`

```diff
diff --git a/config/consola.php b/config/consola.php
index d1bea1ea..fc6306a0 100644
--- a/config/consola.php
+++ b/config/consola.php
@@ -2,6 +2,8 @@
 
 declare(strict_types=1);
 
+use App\Support\VariableDeEntorno;
+
 return [
 
     /*
@@ -28,4 +30,23 @@ return [
         'conservar_dias' => (int) env('CONSOLA_NOVEDADES_CONSERVAR_DIAS', 90),
     ],
 
+    /*
+    |--------------------------------------------------------------------------
+    | Pantallas 24/7: versión nueva y recarga del muro
+    |--------------------------------------------------------------------------
+    |
+    | Rige sólo con el interruptor `version-nueva-en-pantallas` encendido
+    | (config/features.php). La hora es la del navegador del televisor.
+    |
+    */
+
+    'pantallas' => [
+        // Recarga diaria de higiene del muro: hora en que abre la ventana (0-23).
+        'higiene_hora' => min(23, max(0, VariableDeEntorno::entero(env('CONSOLA_MURO_RECARGA_HORA'), 4))),
+        // Cuánto dura la ventana: si en ella nunca hubo calma, ese día no se recarga.
+        'higiene_ventana_minutos' => min(360, max(15, VariableDeEntorno::entero(env('CONSOLA_MURO_RECARGA_VENTANA_MINUTOS'), 120))),
+        // Segundos seguidos sin aviso sin confirmar ni pánico antes de recargar.
+        'quietud_segundos' => min(600, max(0, VariableDeEntorno::entero(env('CONSOLA_MURO_QUIETUD_SEGUNDOS'), 60))),
+    ],
+
 ];
```

`.env.example` (comentadas: los defaults alcanzan; no leer ni tocar ningún `.env` real)

```diff
diff --git a/.env.example b/.env.example
index 54b7dec8..91234dd0 100644
--- a/.env.example
+++ b/.env.example
@@ -379,6 +379,14 @@ AVISOS_CONSERVAR_DIAS=90
 # CONSOLA_NOVEDADES_LARGO_MAXIMO=2000
 # CONSOLA_NOVEDADES_CONSERVAR_DIAS=90
 
+# Muro de la central (interruptor version-nueva-en-pantallas): hora en que abre
+# la recarga diaria (0-23), cuántos minutos dura esa ventana y cuántos segundos
+# sin aviso sin confirmar ni pánico exige antes de recargar. Comentadas: los
+# defaults de config/consola.php (4, 120 y 60) alcanzan para partir.
+# CONSOLA_MURO_RECARGA_HORA=4
+# CONSOLA_MURO_RECARGA_VENTANA_MINUTOS=120
+# CONSOLA_MURO_QUIETUD_SEGUNDOS=60
+
 # Días que se conserva el rastro GPS de las patrullas. Es dato personal de un
 # trabajador municipal (Ley 21.719): lo purga `patrullas:purgar-rastro` a diario.
 DESPACHO_RASTRO_DIAS=30
```

`tests/Feature/Consola/MarcaDeLaConsolaTest.php` (la lista cerrada de claves de `app` crece con la nueva)

```diff
diff --git a/tests/Feature/Consola/MarcaDeLaConsolaTest.php b/tests/Feature/Consola/MarcaDeLaConsolaTest.php
index 1cf777ea..7d70b98e 100644
--- a/tests/Feature/Consola/MarcaDeLaConsolaTest.php
+++ b/tests/Feature/Consola/MarcaDeLaConsolaTest.php
@@ -45,7 +45,7 @@ function appCompartidaEnLaSala(): array
     return $pagina['props']['app'];
 }
 
-it('app lleva exactamente nombre, marca y demostración, y la marca exactamente escudo, sistema e institución', function () {
+it('app lleva exactamente nombre, marca, demostración y version_nueva, y la marca exactamente escudo, sistema e institución', function () {
     $app = appCompartidaEnLaSala();
 
     $claves = array_keys($app);
@@ -55,10 +55,13 @@ it('app lleva exactamente nombre, marca y demostración, y la marca exactamente
 
     // `demostracion` entró con la barra de la sala (que ya no pide el modo
     // demostración donde no existe): la lista sigue siendo cerrada, sólo
-    // creció con la clave que el servidor manda.
-    expect($claves)->toBe(['demostracion', 'marca', 'nombre'])
+    // creció con la clave que el servidor manda. `version_nueva` (plan
+    // version-nueva-en-pantallas) son horas y plazos, o null con su
+    // interruptor apagado: nada personal.
+    expect($claves)->toBe(['demostracion', 'marca', 'nombre', 'version_nueva'])
         ->and($deLaMarca)->toBe(['escudo', 'institucion', 'sistema'])
-        ->and($app['demostracion'])->toBeFalse();
+        ->and($app['demostracion'])->toBeFalse()
+        ->and($app['version_nueva'])->toBeNull();
 });
 
 it('la marca dice lo mismo que la portada y el escudo es un archivo del mismo origen', function () {
```

Archivo nuevo `tests/Feature/Consola/VersionNuevaEnPantallasTest.php` (usa `conSegundoFactorSuperado()` y `usuarioConRol()` de `tests/Pest.php:105,329`, `RolesSeeder` y `Roles::OPERADOR` como `VistaMuroTest`):

```php
<?php

declare(strict_types=1);

use App\Http\Middleware\HandleInertiaRequests;
use App\Models\Incidente;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;

/*
 * Versión nueva en las pantallas 24/7 (plan version-nueva-en-pantallas).
 *
 * La sala y el muro piden su estado por `fetch` JSON, no por visitas de
 * Inertia: nadie comparaba la versión de los assets y, tras un despliegue,
 * el bundle viejo seguía hablando con el servidor nuevo. Ahora cada
 * respuesta JSON de la consola trae la versión en una cabecera (sin ninguna
 * consulta extra) y la página sabe, por `app.version_nueva`, si el
 * interruptor está encendido y con qué ajustes.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
    // Versión determinista sin depender de que exista public/build/manifest.json:
    // con `asset_url` el padre de Inertia la calcula del texto de la URL.
    config()->set('app.asset_url', 'https://assets.prueba.local/compilacion-17');
});

function versionEsperada(): string
{
    return hash('xxh128', 'https://assets.prueba.local/compilacion-17');
}

it('las respuestas JSON de la sala y del muro llevan la versión de los assets en una cabecera', function () {
    Incidente::factory()->create();
    $operador = usuarioConRol(Roles::OPERADOR);

    foreach (['/consola/sala/estado', '/consola/muro/estado'] as $url) {
        $this->actingAs($operador)
            ->getJson($url)
            ->assertOk()
            ->assertHeader(HandleInertiaRequests::CABECERA_DE_VERSION, versionEsperada());
    }
});

it('la cabecera es la misma versión que Inertia publica en la página', function () {
    $respuesta = $this->actingAs(usuarioConRol(Roles::OPERADOR))
        ->get('/consola/muro', ['X-Inertia' => 'true', 'X-Inertia-Version' => versionEsperada()])
        ->assertOk();

    expect($respuesta->json('version'))->toBe(versionEsperada())
        // Una visita de Inertia ya compara la versión por su cuenta: no lleva la cabecera.
        ->and($respuesta->headers->has(HandleInertiaRequests::CABECERA_DE_VERSION))->toBeFalse();
});

it('sin versión calculable (sin manifiesto ni asset_url) no manda la cabecera', function () {
    config()->set('app.asset_url', null);
    $this->app->usePublicPath(sys_get_temp_dir().'/sin-build-'.bin2hex(random_bytes(4)));

    $this->actingAs(usuarioConRol(Roles::OPERADOR))
        ->getJson('/consola/muro/estado')
        ->assertOk()
        ->assertHeaderMissing(HandleInertiaRequests::CABECERA_DE_VERSION);
});

it('con el interruptor apagado (por defecto) la página recibe version_nueva en null', function () {
    expect(config('features.version-nueva-en-pantallas'))->toBeFalse();

    foreach (['/consola/sala', '/consola/muro'] as $url) {
        $this->actingAs(usuarioConRol(Roles::OPERADOR))
            ->get($url, ['X-Inertia' => 'true', 'X-Inertia-Version' => versionEsperada()])
            ->assertOk()
            ->assertJsonPath('props.app.version_nueva', null);
    }
});

it('encendido, la sala y el muro reciben los ajustes de config/consola.php y nada más', function () {
    Feature::activate('version-nueva-en-pantallas');
    config()->set('consola.pantallas', ['higiene_hora' => 5, 'higiene_ventana_minutos' => 90, 'quietud_segundos' => 45]);

    foreach (['/consola/sala', '/consola/muro'] as $url) {
        $ajustes = $this->actingAs(usuarioConRol(Roles::OPERADOR))
            ->get($url, ['X-Inertia' => 'true', 'X-Inertia-Version' => versionEsperada()])
            ->assertOk()
            ->json('props.app.version_nueva');

        expect($ajustes)->toBe(['higiene_hora' => 5, 'higiene_ventana_minutos' => 90, 'quietud_segundos' => 45]);
    }
});

it('config/consola.php acota los ajustes aunque el .env traiga cualquier cosa', function () {
    $leer = function (array $entorno): array {
        foreach ($entorno as $clave => $valor) {
            putenv("{$clave}={$valor}");
            $_ENV[$clave] = $_SERVER[$clave] = $valor;
        }

        try {
            return (require config_path('consola.php'))['pantallas'];
        } finally {
            foreach (array_keys($entorno) as $clave) {
                putenv($clave);
                unset($_ENV[$clave], $_SERVER[$clave]);
            }
        }
    };

    expect($leer([]))->toBe(['higiene_hora' => 4, 'higiene_ventana_minutos' => 120, 'quietud_segundos' => 60])
        ->and($leer(['CONSOLA_MURO_RECARGA_HORA' => '27', 'CONSOLA_MURO_RECARGA_VENTANA_MINUTOS' => '1', 'CONSOLA_MURO_QUIETUD_SEGUNDOS' => '-5']))
        ->toBe(['higiene_hora' => 23, 'higiene_ventana_minutos' => 15, 'quietud_segundos' => 0])
        ->and($leer(['CONSOLA_MURO_RECARGA_HORA' => 'tres']))
        ->toMatchArray(['higiene_hora' => 4]);
});
```

Reglas: la cabecera NO va en las visitas de Inertia (ya comparan la versión solas) ni en HTML; `version_nueva` es un closure (Pennant no se consulta en las respuestas JSON); no se agrega el interruptor a `InterruptoresAdministrables` (decisión de César, ver «Fuera de alcance»). No hay migración.

Verificación:
bash "$S/verificar.sh" version-nueva-en-pantallas 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/VersionNuevaEnPantallasTest.php'
bash "$S/verificar.sh" version-nueva-en-pantallas 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/VersionNuevaEnPantallasTest.php tests/Feature/Consola/MarcaDeLaConsolaTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Feature/Consola/VistaMuroTest.php tests/Feature/Consola/PropsCompartidasSinPiiTest.php tests/Feature/Consola/DemostracionAnunciadaTest.php tests/Feature/Consola/ConsolaSinCacheTest.php tests/Feature/Consola/ConsolaRespondeInertiaTest.php'
bash "$S/verificar.sh" version-nueva-en-pantallas 1 './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" version-nueva-en-pantallas 1 './vendor/bin/pint --test'

Commit: `feat(consola): las respuestas JSON llevan la versión de los assets y la página sabe si avisar (interruptor apagado)`

## Tarea 2

**Cliente: saber si hay versión nueva, sin peticiones extra.**

Archivo nuevo `resources/js/consola/sala/versionDelSistema.ts`:

```ts
/*
 * ¿Hay una versión nueva del sistema? (plan version-nueva-en-pantallas)
 *
 * La sala y el muro viven días sin recargar y sus pedidos son `fetch` JSON,
 * no visitas de Inertia: nadie compara la versión de los assets y, tras un
 * despliegue, el bundle viejo sigue hablando con el servidor nuevo.
 *
 * El servidor ya calcula esa versión (`HandleInertiaRequests::version()`, el
 * hash del manifiesto de Vite) y la manda en la cabecera `X-Consola-Version`
 * de cada respuesta JSON de la consola. Este módulo guarda la versión con la
 * que se cargó la página (`usePage().version`) y, cuando `pedir()` ve otra,
 * avisa. Ninguna petición extra: viaja en las que ya se hacen (la
 * reconciliación de cada minuto, las acciones, las llegadas).
 *
 * Mientras nadie fije la versión inicial (interruptor apagado o una página
 * que no lo usa) no avisa nunca.
 */
import { useEffect, useSyncExternalStore } from 'react';

export const CABECERA_DE_VERSION = 'X-Consola-Version';

/** Lo que manda el servidor en `app.version_nueva` (`null` = interruptor apagado). */
export interface AjustesDeVersionNueva {
    higiene_hora: number;
    higiene_ventana_minutos: number;
    quietud_segundos: number;
}

let inicial: string | null = null;
let nueva = false;
const oyentes = new Set<() => void>();

function avisar(): void {
    oyentes.forEach((oyente) => oyente());
}

/** La versión con la que se cargó esta página; `null` apaga el aviso. */
export function fijarVersionInicial(version: string | null): void {
    const cambia = nueva;
    inicial = version;
    nueva = false;
    if (cambia) {
        avisar();
    }
}

/** Lo llama `pedir()` con la cabecera de cada respuesta. */
export function anotarVersionDelServidor(version: string | null | undefined): void {
    if (inicial === null || nueva || !version || version === inicial) {
        return;
    }
    nueva = true;
    avisar();
}

export function hayVersionNueva(): boolean {
    return nueva;
}

export function suscribirVersion(oyente: () => void): () => void {
    oyentes.add(oyente);

    return () => {
        oyentes.delete(oyente);
    };
}

export function useHayVersionNueva(): boolean {
    return useSyncExternalStore(suscribirVersion, hayVersionNueva, hayVersionNueva);
}

/**
 * La página fija su versión inicial sólo con el interruptor encendido (el
 * servidor manda `app.version_nueva` en null si está apagado).
 */
export function useVersionDelSistema(version: string | null | undefined, activo: boolean): void {
    useEffect(() => {
        fijarVersionInicial(activo && version ? version : null);

        return () => fijarVersionInicial(null);
    }, [version, activo]);
}

export function restablecerVersionParaPruebas(): void {
    inicial = null;
    nueva = false;
    oyentes.clear();
}
```

Archivos que cambian:

`resources/js/consola/sala/api.ts` (lee la cabecera ANTES de mirar `ok`: también un 422 o un 409 traen la versión; `headers?.get?.` porque los dobles de prueba existentes no traen cabeceras, igual que `leerRetryAfter`)

```diff
--- a/resources/js/consola/sala/api.ts
+++ b/resources/js/consola/sala/api.ts
@@ -7,6 +7,7 @@
  * navegador, nunca este archivo.
  */
 import { avisarSesionVencida } from './sesionVencida';
+import { anotarVersionDelServidor, CABECERA_DE_VERSION } from './versionDelSistema';
 
 export class ErrorDeSala extends Error {
     constructor(
@@ -89,6 +90,9 @@
         body: conCuerpo ? JSON.stringify(opciones.cuerpo) : undefined,
     });
 
+    // La versión del servidor viaja en toda respuesta de la consola: ver versionDelSistema.ts.
+    anotarVersionDelServidor(respuesta.headers?.get?.(CABECERA_DE_VERSION));
+
     const datos = (await respuesta.json().catch(() => ({}))) as RespuestaConError & T;
 
     if (!respuesta.ok) {
```

`resources/js/consola/types/inertia.d.ts`

```diff
--- a/resources/js/consola/types/inertia.d.ts
+++ b/resources/js/consola/types/inertia.d.ts
@@ -7,6 +7,7 @@
  * `usePage()`.
  */
 import type { Config as ConfigZiggy } from 'ziggy-js';
+import type { AjustesDeVersionNueva } from '@/consola/sala/versionDelSistema';
 
 /** La configuración de Ziggy tal como llega en la prop compartida. */
 export type ConfiguracionZiggy = Omit<ConfigZiggy, 'location'> & {
@@ -38,6 +39,12 @@
          * servidor (`EntornoDeDemo::ofreceA()`); con `false` la sala no lo pide.
          */
         demostracion?: boolean;
+        /**
+         * Interruptor `version-nueva-en-pantallas`: `null` apagado. Encendido,
+         * la sala avisa de una versión nueva y el muro se recarga solo con
+         * estos ajustes (`config/consola.php`, `pantallas`).
+         */
+        version_nueva?: AjustesDeVersionNueva | null;
     };
     auth: {
         usuario: App.Data.Consola.UsuarioDeConsolaData | null;
```

Test nuevo `resources/js/consola/sala/versionDelSistema.test.ts`:

```ts
import { act, renderHook } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { pedir } from './api';
import { restablecerSesionVencidaParaPruebas } from './sesionVencida';
import { anotarVersionDelServidor, fijarVersionInicial, hayVersionNueva, restablecerVersionParaPruebas, useHayVersionNueva, useVersionDelSistema } from './versionDelSistema';

function servidorConVersion(version: string | null): void {
    vi.stubGlobal('fetch', vi.fn(async () => ({
        ok: true,
        status: 200,
        headers: new Headers(version === null ? {} : { 'X-Consola-Version': version }),
        json: async () => ({}),
    }) as unknown as Response));
}

beforeEach(() => {
    restablecerVersionParaPruebas();
});

afterEach(() => {
    vi.unstubAllGlobals();
    restablecerSesionVencidaParaPruebas({ navegar: () => {} });
});

describe('versión del sistema', () => {
    it('sin versión inicial fijada (interruptor apagado) nunca avisa', () => {
        anotarVersionDelServidor('b');

        expect(hayVersionNueva()).toBe(false);
    });

    it('la misma versión, una cabecera vacía o ausente no avisan', () => {
        fijarVersionInicial('a');
        anotarVersionDelServidor('a');
        anotarVersionDelServidor('');
        anotarVersionDelServidor(null);
        anotarVersionDelServidor(undefined);

        expect(hayVersionNueva()).toBe(false);
    });

    it('otra versión avisa una sola vez a los suscritos', () => {
        fijarVersionInicial('a');
        const { result } = renderHook(() => useHayVersionNueva());
        expect(result.current).toBe(false);

        act(() => anotarVersionDelServidor('b'));
        act(() => anotarVersionDelServidor('c'));

        expect(result.current).toBe(true);
        expect(hayVersionNueva()).toBe(true);
    });

    it('pedir() lee la cabecera X-Consola-Version de cada respuesta, sin pedir nada más', async () => {
        fijarVersionInicial('a');
        servidorConVersion('a');
        await pedir('/consola/sala/estado');
        expect(hayVersionNueva()).toBe(false);

        servidorConVersion('b');
        await pedir('/consola/sala/estado');

        expect(hayVersionNueva()).toBe(true);
        expect(fetch).toHaveBeenCalledTimes(1);
    });

    it('pedir() tolera una respuesta sin cabeceras (los dobles de prueba de siempre)', async () => {
        fijarVersionInicial('a');
        vi.stubGlobal('fetch', vi.fn(async () => ({ ok: true, status: 200, json: async () => ({}) }) as Response));

        await expect(pedir('/consola/sala/estado')).resolves.toEqual({});
        expect(hayVersionNueva()).toBe(false);
    });

    it('useVersionDelSistema fija la versión sólo con el interruptor encendido', () => {
        const { rerender, unmount } = renderHook(({ activo }) => useVersionDelSistema('a', activo), { initialProps: { activo: false } });
        anotarVersionDelServidor('b');
        expect(hayVersionNueva()).toBe(false);

        rerender({ activo: true });
        anotarVersionDelServidor('b');
        expect(hayVersionNueva()).toBe(true);

        unmount();
        expect(hayVersionNueva()).toBe(false);
    });
});
```

Verificación:
bash "$S/verificar.sh" version-nueva-en-pantallas 2 --rojo 'npx vitest run resources/js/consola/sala/versionDelSistema.test.ts'
bash "$S/verificar.sh" version-nueva-en-pantallas 2 'npx vitest run resources/js/consola/sala/versionDelSistema.test.ts resources/js/consola/sala/api.test.ts resources/js/consola/sala/useSalaEnVivo.test.tsx'
bash "$S/verificar.sh" version-nueva-en-pantallas 2 'npx tsc --noEmit'

Commit: `feat(consola): pedir() compara la versión del servidor con la de la página`

## Tarea 3

**Muro: recarga sola por versión nueva y por higiene diaria, sólo con la pantalla tranquila.**

Archivo nuevo `resources/js/consola/sala/recargaDelMuro.ts`:

```ts
/*
 * El muro (televisor de la central, nadie lo toca) se recarga solo
 * (plan version-nueva-en-pantallas):
 *
 *   · cuando el servidor anuncia una versión nueva (`versionDelSistema.ts`), y
 *   · una vez al día, en una ventana de la madrugada (higiene de memoria del
 *     mapa y del navegador), si la página se cargó antes de que abriera.
 *
 * Nunca con algo pidiendo atención en pantalla: un aviso sin confirmar o un
 * pánico abierto. Tampoco sin conexión al día: recargar con la red caída deja
 * al televisor en la página de error del navegador, que no se recupera sola.
 * Lo que se exige es que la pantalla siga tranquila `quietud_segundos`
 * seguidos; el reloj es local y no pide nada al servidor.
 */
import { useEffect, useRef } from 'react';
import { leerEstado, type EstadoDeSala } from './store';
import { type AjustesDeVersionNueva, hayVersionNueva } from './versionDelSistema';

export const REVISION_CADA_MS = 15_000;
/** Tras recargar por versión, no se vuelve a recargar por versión antes de esto (dos servidores con builds distintos no hacen un bucle). */
export const PAUSA_ENTRE_RECARGAS_POR_VERSION_MS = 10 * 60_000;
export const CLAVE_DE_LA_ULTIMA_RECARGA = 'consola.muro.recarga-por-version';

export type MotivoDeRecarga = 'version' | 'higiene';

/** ¿Nada pide atención en el muro y la conexión está al día? */
export function pantallaTranquila(estado: EstadoDeSala, enLinea: boolean): boolean {
    if (!enLinea || estado.conexion === 'conectando' || estado.sondeo.estado !== 'al_dia') {
        return false;
    }
    if (estado.listas.avisos.length > 0) {
        return false;
    }
    const abiertos = [...estado.listas.pendientes, ...estado.listas.enCurso];

    return !abiertos.some((id) => estado.incidentes[id]?.es_panico === true);
}

/** ¿`ahora` cae en la ventana de higiene de hoy y la página es de antes de que abriera? */
export function tocaHigiene(ahora: number, cargadaEn: number, ajustes: AjustesDeVersionNueva): boolean {
    const apertura = new Date(ahora);
    apertura.setHours(ajustes.higiene_hora, 0, 0, 0);
    const desde = apertura.getTime();
    const hasta = desde + ajustes.higiene_ventana_minutos * 60_000;

    return ahora >= desde && ahora < hasta && cargadaEn < desde;
}

export interface Situacion {
    ahora: number;
    cargadaEn: number;
    tranquilaDesde: number | null;
    versionNueva: boolean;
    ultimaRecargaPorVersion: number;
    ajustes: AjustesDeVersionNueva;
}

export function motivoDeRecarga(s: Situacion): MotivoDeRecarga | null {
    if (s.tranquilaDesde === null || s.ahora - s.tranquilaDesde < s.ajustes.quietud_segundos * 1_000) {
        return null;
    }
    if (s.versionNueva && s.ahora - s.ultimaRecargaPorVersion >= PAUSA_ENTRE_RECARGAS_POR_VERSION_MS) {
        return 'version';
    }

    return tocaHigiene(s.ahora, s.cargadaEn, s.ajustes) ? 'higiene' : null;
}

function leerUltimaRecarga(): number {
    try {
        return Number(sessionStorage.getItem(CLAVE_DE_LA_ULTIMA_RECARGA)) || 0;
    } catch {
        return 0;
    }
}

function anotarRecarga(ahora: number): void {
    try {
        sessionStorage.setItem(CLAVE_DE_LA_ULTIMA_RECARGA, String(ahora));
    } catch {
        // Sin sessionStorage se recarga igual: se pierde sólo la guarda contra bucles.
    }
}

export interface OpcionesDeRecarga {
    recargar?: () => void;
    reloj?: () => number;
}

export function useRecargaDelMuro(ajustes: AjustesDeVersionNueva | null, { recargar = () => window.location.reload(), reloj = Date.now }: OpcionesDeRecarga = {}): void {
    const cargadaEn = useRef(reloj());
    const recargarRef = useRef(recargar);
    recargarRef.current = recargar;
    const relojRef = useRef(reloj);
    relojRef.current = reloj;

    // Por valor y no por referencia: las props de Inertia pueden traer otro objeto igual.
    const hora = ajustes?.higiene_hora ?? null;
    const ventana = ajustes?.higiene_ventana_minutos ?? null;
    const quietud = ajustes?.quietud_segundos ?? null;

    useEffect(() => {
        if (hora === null || ventana === null || quietud === null) {
            return;
        }
        const vigentes: AjustesDeVersionNueva = { higiene_hora: hora, higiene_ventana_minutos: ventana, quietud_segundos: quietud };
        let tranquilaDesde: number | null = null;

        const revisar = (): void => {
            const ahora = relojRef.current();
            const tranquila = pantallaTranquila(leerEstado(), navigator.onLine !== false);
            tranquilaDesde = tranquila ? (tranquilaDesde ?? ahora) : null;

            const motivo = motivoDeRecarga({
                ahora,
                cargadaEn: cargadaEn.current,
                tranquilaDesde,
                versionNueva: hayVersionNueva(),
                ultimaRecargaPorVersion: leerUltimaRecarga(),
                ajustes: vigentes,
            });

            if (motivo === null) {
                return;
            }
            if (motivo === 'version') {
                anotarRecarga(ahora);
            }
            clearInterval(temporizador);
            recargarRef.current();
        };

        const temporizador = setInterval(revisar, REVISION_CADA_MS);

        return () => clearInterval(temporizador);
    }, [hora, ventana, quietud]);
}
```

Archivos que cambian:

`resources/js/consola/pages/Muro.tsx`

```diff
--- a/resources/js/consola/pages/Muro.tsx
+++ b/resources/js/consola/pages/Muro.tsx
@@ -40,6 +40,8 @@
 import { salaDesdeMuro } from '@/consola/sala/salaDesdeMuro';
 import type { Incidente, Muro as DatosDelMuro, Patrulla, Umbrales } from '@/consola/sala/tipos';
 import { useSalaEnVivo } from '@/consola/sala/useSalaEnVivo';
+import { useRecargaDelMuro } from '@/consola/sala/recargaDelMuro';
+import { useVersionDelSistema } from '@/consola/sala/versionDelSistema';
 import { zonaDesdeDireccion } from '@/consola/sala/zonaDesdeDireccion';
 import type { PropsCompartidas } from '@/consola/types/inertia';
 
@@ -192,9 +194,13 @@
 
 export default function Muro({ muro }: PropsDelMuro) {
     const ruta = useRuta();
-    const { app } = usePage<PropsCompartidas>().props;
+    const pagina = usePage<PropsCompartidas>();
+    const { app } = pagina.props;
     const inicial = useMemo(() => salaDesdeMuro(muro), [muro]);
     useSalaEnVivo(inicial, ruta('consola.muro.estado'), OPCIONES_EN_VIVO);
+    // Nadie toca el televisor: se recarga solo, sin nada urgente en pantalla (plan version-nueva-en-pantallas).
+    useVersionDelSistema(pagina.version, app.version_nueva != null);
+    useRecargaDelMuro(app.version_nueva ?? null);
 
     const incidentes = useSala((e) => e.incidentes);
     const patrullas = useSala((e) => e.patrullas);
```

`resources/js/consola/pages/Muro.test.tsx` (la página fija la versión y pasa los ajustes; el comportamiento se prueba en el test del módulo)

```diff
--- a/resources/js/consola/pages/Muro.test.tsx
+++ b/resources/js/consola/pages/Muro.test.tsx
@@ -5,13 +5,16 @@
 import type { IncidenteDeMuro, Muro as DatosDelMuro } from '@/consola/sala/tipos';
 import Muro from './Muro';
 
-vi.mock('@inertiajs/react', () => ({ Head: () => null, usePage: () => ({ props: { app: { nombre: 'Seguridad' }, auth: { usuario: { id: 1, nombre: 'Ana', permisos: [] } } } }) }));
+vi.mock('@inertiajs/react', () => ({ Head: () => null, usePage: () => ({ version: 'v-1', props: { app: { nombre: 'Seguridad', version_nueva: { higiene_hora: 4, higiene_ventana_minutos: 120, quietud_segundos: 60 } }, auth: { usuario: { id: 1, nombre: 'Ana', permisos: [] } } } }) }));
 // Una sola función para todos los renders, como la real (`useRuta` memoiza
 // contra las props de Ziggy): una nueva por render rompe los memos.
 const { rutaFalsa } = vi.hoisted(() => ({ rutaFalsa: (nombre: string) => `/${nombre}` }));
 vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));
 const llamadasEnVivo = vi.hoisted(() => [] as unknown[][]);
 vi.mock('@/consola/sala/useSalaEnVivo', () => ({ useSalaEnVivo: (...args: unknown[]) => { llamadasEnVivo.push(args); } }));
+const recarga = vi.hoisted(() => ({ version: vi.fn(), muro: vi.fn() }));
+vi.mock('@/consola/sala/versionDelSistema', async (original) => ({ ...(await original<object>()), useVersionDelSistema: recarga.version }));
+vi.mock('@/consola/sala/recargaDelMuro', async (original) => ({ ...(await original<object>()), useRecargaDelMuro: recarga.muro }));
 const propsDelMapa = vi.hoisted(() => [] as Array<Record<string, unknown>>);
 vi.mock('@/consola/components/sala/MapaVivo', () => ({ MapaVivo: (props: Record<string, unknown>) => { propsDelMapa.push(props); return <section aria-label="Mapa de patrullas e incidentes" />; } }));
 
@@ -68,6 +71,13 @@
         expect(JSON.stringify(inicial)).not.toContain('resumen":"');
     });
 
+    it('fija la versión de la página y se recarga solo con los ajustes del servidor', () => {
+        montar(muro([incidente()]));
+
+        expect(recarga.version).toHaveBeenCalledWith('v-1', true);
+        expect(recarga.muro).toHaveBeenCalledWith({ higiene_hora: 4, higiene_ventana_minutos: 120, quietud_segundos: 60 });
+    });
+
     it('monta el mapa, los incidentes abiertos, las patrullas y el semáforo de carga', () => {
         montar(muro([incidente()]));
 
```

Test nuevo `resources/js/consola/sala/recargaDelMuro.test.ts` (corre con `TZ=America/Santiago`, fijado en `vitest.config.ts`):

```ts
import { act, renderHook } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { CLAVE_DE_LA_ULTIMA_RECARGA, motivoDeRecarga, pantallaTranquila, REVISION_CADA_MS, tocaHigiene, useRecargaDelMuro } from './recargaDelMuro';
import { salaDesdeMuro } from './salaDesdeMuro';
import { despachar, estadoInicial, leerEstado, restablecerParaPruebas } from './store';
import type { IncidenteDeMuro, Muro } from './tipos';
import { type AjustesDeVersionNueva, anotarVersionDelServidor, fijarVersionInicial, restablecerVersionParaPruebas } from './versionDelSistema';

const AJUSTES: AjustesDeVersionNueva = { higiene_hora: 4, higiene_ventana_minutos: 120, quietud_segundos: 60 };
// TZ=America/Santiago (vitest.config.ts): la hora local es la de la comuna.
const ANOCHE = new Date(2026, 10, 19, 22, 0, 0).getTime();
const A_LAS_4_30 = new Date(2026, 10, 20, 4, 30, 0).getTime();

function incidente(parcial: Partial<IncidenteDeMuro> = {}): IncidenteDeMuro {
    return {
        id: 1, folio: 'INC-0001', tipo: 'Robo', tipo_codigo: 'robo', prioridad: 'media', estado: 'pendiente', estado_label: 'Pendiente',
        origen: 'telefono', zona: 'Los Aromos', latitud: -34.065, longitud: -70.728, es_panico: false, turno_id: null, patrulla: null,
        creado_en: new Date(ANOCHE).toISOString(), asignado_en: null, recibido_en: null, actualizado_en: new Date(ANOCHE).toISOString(),
        sla_panico_min: null, sla_denuncia_min: null, sla_sin_atender_min: null, sla_asignado_min: null,
        ...parcial,
    };
}

function cargar(incidentes: IncidenteDeMuro[]): void {
    const muro: Muro = {
        incidentes,
        patrullas: [],
        umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 },
        centro: { lat: 0, lng: 0 },
        generado_en: new Date(ANOCHE).toISOString(),
        umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 },
    };
    despachar({ tipo: 'sala/cargar', sala: salaDesdeMuro(muro) });
    despachar({ tipo: 'conexion', conexion: 'en_vivo' });
}

beforeEach(() => {
    restablecerParaPruebas();
    restablecerVersionParaPruebas();
    sessionStorage.clear();
});

afterEach(() => {
    vi.useRealTimers();
});

describe('pantallaTranquila', () => {
    it('sin incidentes, en vivo y al día: tranquila', () => {
        cargar([]);
        expect(pantallaTranquila(leerEstado(), true)).toBe(true);
    });

    it('un incidente pendiente o en curso que no es pánico no la interrumpe', () => {
        cargar([incidente({ id: 1, estado: 'pendiente' }), incidente({ id: 2, estado: 'asignado', estado_label: 'Asignado' })]);
        expect(pantallaTranquila(leerEstado(), true)).toBe(true);
    });

    it('un aviso sin confirmar o un pánico abierto la interrumpen', () => {
        cargar([incidente({ id: 1, estado: 'sin_confirmar', estado_label: 'Sin confirmar' })]);
        expect(pantallaTranquila(leerEstado(), true)).toBe(false);

        cargar([incidente({ id: 2, estado: 'asignado', estado_label: 'Asignado', es_panico: true })]);
        expect(pantallaTranquila(leerEstado(), true)).toBe(false);
    });

    it('sin red, conectando o con el sondeo atrasado no se recarga: el televisor quedaría en la página de error', () => {
        cargar([]);
        expect(pantallaTranquila(leerEstado(), false)).toBe(false);
        expect(pantallaTranquila({ ...leerEstado(), conexion: 'conectando' }, true)).toBe(false);
        expect(pantallaTranquila({ ...leerEstado(), sondeo: { estado: 'reintentando', reintentoEnMs: 10_000, bloqueadoHasta: null } }, true)).toBe(false);
        expect(pantallaTranquila({ ...estadoInicial(), sondeo: { estado: 'sesion_expirada', reintentoEnMs: null, bloqueadoHasta: null } }, true)).toBe(false);
    });
});

describe('tocaHigiene', () => {
    it('dentro de la ventana y con la página cargada antes de que abriera', () => {
        expect(tocaHigiene(A_LAS_4_30, ANOCHE, AJUSTES)).toBe(true);
    });

    it('no antes de la hora, no después de la ventana, y no si la página ya se recargó dentro de ella', () => {
        expect(tocaHigiene(new Date(2026, 10, 20, 3, 59).getTime(), ANOCHE, AJUSTES)).toBe(false);
        expect(tocaHigiene(new Date(2026, 10, 20, 6, 0).getTime(), ANOCHE, AJUSTES)).toBe(false);
        expect(tocaHigiene(A_LAS_4_30, new Date(2026, 10, 20, 4, 5).getTime(), AJUSTES)).toBe(false);
    });
});

describe('motivoDeRecarga', () => {
    const base = { ahora: A_LAS_4_30, cargadaEn: A_LAS_4_30 - 60_000, tranquilaDesde: A_LAS_4_30 - 60_000, versionNueva: true, ultimaRecargaPorVersion: 0, ajustes: AJUSTES };

    it('versión nueva con la pantalla tranquila el tiempo pedido: recarga', () => {
        expect(motivoDeRecarga(base)).toBe('version');
    });

    it('sin la quietud completa, o sin tranquilidad, no', () => {
        expect(motivoDeRecarga({ ...base, tranquilaDesde: A_LAS_4_30 - 59_000 })).toBeNull();
        expect(motivoDeRecarga({ ...base, tranquilaDesde: null })).toBeNull();
    });

    it('no vuelve a recargar por versión antes de diez minutos (dos builds distintos no hacen un bucle)', () => {
        expect(motivoDeRecarga({ ...base, ultimaRecargaPorVersion: A_LAS_4_30 - 5 * 60_000 })).toBeNull();
    });

    it('higiene diaria cuando no hay versión nueva', () => {
        expect(motivoDeRecarga({ ...base, versionNueva: false, cargadaEn: ANOCHE })).toBe('higiene');
        expect(motivoDeRecarga({ ...base, versionNueva: false })).toBeNull();
    });
});

describe('useRecargaDelMuro', () => {
    it('con el interruptor apagado (ajustes null) no revisa nada', () => {
        vi.useFakeTimers();
        const recargar = vi.fn();
        cargar([]);
        fijarVersionInicial('a');
        anotarVersionDelServidor('b');

        renderHook(() => useRecargaDelMuro(null, { recargar }));
        act(() => vi.advanceTimersByTime(10 * REVISION_CADA_MS));

        expect(recargar).not.toHaveBeenCalled();
    });

    it('versión nueva: espera a que el pánico se cierre y a la quietud, y recarga una vez', () => {
        vi.useFakeTimers();
        let ahora = ANOCHE;
        const recargar = vi.fn();
        cargar([incidente({ id: 9, estado: 'asignado', estado_label: 'Asignado', es_panico: true })]);
        fijarVersionInicial('a');
        anotarVersionDelServidor('b');

        renderHook(() => useRecargaDelMuro(AJUSTES, { recargar, reloj: () => ahora }));
        const avanzar = (ms: number) => act(() => {
            ahora += ms;
            vi.advanceTimersByTime(ms);
        });

        avanzar(10 * REVISION_CADA_MS);
        expect(recargar).not.toHaveBeenCalled();

        act(() => cargar([]));
        avanzar(REVISION_CADA_MS);
        expect(recargar).not.toHaveBeenCalled();
        avanzar(4 * REVISION_CADA_MS);

        expect(recargar).toHaveBeenCalledTimes(1);
        expect(Number(sessionStorage.getItem(CLAVE_DE_LA_ULTIMA_RECARGA))).toBe(ahora);
        avanzar(10 * REVISION_CADA_MS);
        expect(recargar).toHaveBeenCalledTimes(1);
    });

    it('higiene: recarga sola en la ventana de la madrugada con la pantalla tranquila', () => {
        vi.useFakeTimers();
        let ahora = new Date(2026, 10, 20, 3, 58).getTime();
        const recargar = vi.fn();
        cargar([]);

        renderHook(() => useRecargaDelMuro(AJUSTES, { recargar, reloj: () => ahora }));
        // La página se cargó a las 3:58: antes de que abriera la ventana de las 4:00.
        const avanzar = (ms: number) => act(() => {
            ahora += ms;
            vi.advanceTimersByTime(ms);
        });

        avanzar(6 * REVISION_CADA_MS);
        expect(recargar).not.toHaveBeenCalled();
        avanzar(4 * REVISION_CADA_MS);

        expect(recargar).toHaveBeenCalledTimes(1);
    });
});
```

Reglas: nada de `fetch` nuevo; el temporizador se limpia al desmontar y al decidir recargar; `sessionStorage` siempre en try/catch.

Verificación:
bash "$S/verificar.sh" version-nueva-en-pantallas 3 --rojo 'npx vitest run resources/js/consola/sala/recargaDelMuro.test.ts'
bash "$S/verificar.sh" version-nueva-en-pantallas 3 'npx vitest run resources/js/consola/sala/recargaDelMuro.test.ts resources/js/consola/pages/Muro.test.tsx'
bash "$S/verificar.sh" version-nueva-en-pantallas 3 'npx tsc --noEmit'

Commit: `feat(consola): el muro se recarga solo tras un despliegue y de madrugada, sin avisos en pantalla`

## Tarea 4

**Sala y mapa en otra ventana: aviso persistente, nunca recarga sola.**

Archivo nuevo `resources/js/consola/components/sala/AvisoDeVersionNueva.tsx`:

```tsx
/*
 * «Hay una versión nueva del sistema» (plan version-nueva-en-pantallas).
 *
 * La sala NO se recarga sola: el operador puede estar a media acción. Se le
 * avisa y él decide cuándo. Reglas:
 *   · En flujo, nunca fijo ni encima de nada: va debajo de las alertas de SLA
 *     y de territorio, así que no tapa un pánico ni un aviso urgente (2.4.11).
 *   · No roba el foco y no interrumpe: `role="status"` (polite). La región
 *     existe siempre, vacía, porque un `status` que se monta junto con su
 *     texto no se anuncia.
 *   · Persistente: no se cierra solo ni con Esc; desaparece al actualizar.
 *   · El botón es el `Boton` de la consola: 44×44 y foco visible.
 */
import { Boton } from '@/consola/components/ui/Boton';
import { useHayVersionNueva } from '@/consola/sala/versionDelSistema';

export interface PropsDeAvisoDeVersionNueva {
    recargar?: () => void;
}

export function AvisoDeVersionNueva({ recargar = () => window.location.reload() }: PropsDeAvisoDeVersionNueva) {
    const hay = useHayVersionNueva();

    return (
        <div role="status" data-aviso="version-nueva">
            {hay ? (
                <div className="flex flex-wrap items-center gap-3 border-b border-borde bg-superficie px-4 py-2 text-sm text-texto">
                    <p className="flex-1">Hay una versión nueva del sistema. Actualiza cuando termines lo que estás haciendo.</p>
                    <Boton variante="primario" onClick={() => recargar()}>
                        Actualizar
                    </Boton>
                </div>
            ) : null}
        </div>
    );
}
```

Archivos que cambian:

`resources/js/consola/pages/Sala.tsx` (el aviso va justo antes de `<NotaDeNovedades />`: después de `AvisosDeSla`, `AvisosDeTerritorio`, la barra y la franja del 409)

```diff
--- a/resources/js/consola/pages/Sala.tsx
+++ b/resources/js/consola/pages/Sala.tsx
@@ -7,6 +7,8 @@
 import { Head, usePage } from '@inertiajs/react';
 import { lazy, Suspense, useCallback, useEffect, useRef, useState } from 'react';
 import { AvisoDeSesionVencida } from '@/consola/components/sala/AvisoDeSesionVencida';
+import { AvisoDeVersionNueva } from '@/consola/components/sala/AvisoDeVersionNueva';
+import { useVersionDelSistema } from '@/consola/sala/versionDelSistema';
 import { useReingresoAutomatico } from '@/consola/sala/sesionVencida';
 import { useMantenerPantallaEncendida } from '@/consola/sala/useMantenerPantallaEncendida';
 import { useSesionViva } from '@/consola/sala/useSesionViva';
@@ -59,8 +61,11 @@
 
 export default function Sala({ sala }: PropsDeSala) {
     const ruta = useRuta();
-    const { app } = usePage<PropsCompartidas>().props;
+    const pagina = usePage<PropsCompartidas>();
+    const { app } = pagina.props;
     useSalaEnVivo(sala, ruta('consola.sala.estado'));
+    // Versión nueva tras un despliegue: aviso, nunca recarga sola (plan version-nueva-en-pantallas).
+    useVersionDelSistema(pagina.version, app.version_nueva != null);
     // PWA de la sala (plan consola-sala-pwa): la pantalla no se apaga, la sesión no
     // vence mientras se ve, y si vence la sala vuelve sola al ingreso.
     useMantenerPantallaEncendida();
@@ -337,6 +342,9 @@
                 </div>
             ) : null}
 
+            {/* En flujo y debajo de las alertas: nunca tapa un pánico ni roba el foco. */}
+            <AvisoDeVersionNueva />
+
             <NotaDeNovedades />
 
             <BarraDeFiltros />
```

`resources/js/consola/pages/SalaMapa.tsx`

```diff
--- a/resources/js/consola/pages/SalaMapa.tsx
+++ b/resources/js/consola/pages/SalaMapa.tsx
@@ -18,6 +18,8 @@
 import { Head, usePage } from '@inertiajs/react';
 import { useCallback, useEffect, useRef, useState } from 'react';
 import { AvisoDeSesionVencida } from '@/consola/components/sala/AvisoDeSesionVencida';
+import { AvisoDeVersionNueva } from '@/consola/components/sala/AvisoDeVersionNueva';
+import { useVersionDelSistema } from '@/consola/sala/versionDelSistema';
 import { useReingresoAutomatico } from '@/consola/sala/sesionVencida';
 import { useMantenerPantallaEncendida } from '@/consola/sala/useMantenerPantallaEncendida';
 import { useSesionViva } from '@/consola/sala/useSesionViva';
@@ -76,7 +78,9 @@
 
 export default function SalaMapa() {
     const ruta = useRuta();
-    const { app } = usePage<PropsCompartidas>().props;
+    const pagina = usePage<PropsCompartidas>();
+    const { app } = pagina.props;
+    useVersionDelSistema(pagina.version, app.version_nueva != null);
     // PWA de la sala (plan consola-sala-pwa): la pantalla no se apaga, la sesión no
     // vence mientras se ve, y si vence la sala vuelve sola al ingreso.
     useMantenerPantallaEncendida();
@@ -103,6 +107,7 @@
             <Head title={`Mapa de la sala · ${app.nombre}`} />
             <FranjaInstitucional />
             <AvisoDeSesionVencida />
+            <AvisoDeVersionNueva />
             <h1 className="sr-only">Mapa de la sala en una segunda pantalla</h1>
 
             {carga.fase === 'lista' ? <MapaEnVivo sala={carga.sala} escudo={app.marca?.escudo} /> : null}
```

`resources/js/consola/pages/Sala.test.tsx`

```diff
--- a/resources/js/consola/pages/Sala.test.tsx
+++ b/resources/js/consola/pages/Sala.test.tsx
@@ -6,13 +6,14 @@
 import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
 import Sala from './Sala';
 
-vi.mock('@inertiajs/react', () => ({ Head: () => null, Link: (p: { children: unknown }) => <a>{String(p.children)}</a>, usePage: () => ({ props: { app: { nombre: 'Seguridad' }, auth: { usuario: { id: 1, nombre: 'Ana', permisos: ['despachar_incidente'] } } } }) }));
+vi.mock('@inertiajs/react', () => ({ Head: () => null, Link: (p: { children: unknown }) => <a>{String(p.children)}</a>, usePage: () => ({ version: 'v-1', props: { app: { nombre: 'Seguridad', version_nueva: { higiene_hora: 4, higiene_ventana_minutos: 120, quietud_segundos: 60 } }, auth: { usuario: { id: 1, nombre: 'Ana', permisos: ['despachar_incidente'] } } } }) }));
 // Una sola función para todos los renders, como la real (`useRuta` memoiza
 // contra las props de Ziggy): una nueva por render rompe los memos.
 const { rutaFalsa } = vi.hoisted(() => ({ rutaFalsa: (nombre: string) => `/${nombre}` }));
 vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));
 vi.mock('@/consola/sala/useSalaEnVivo', () => ({ useSalaEnVivo: () => {} }));
-const pantalla = vi.hoisted(() => ({ encendida: vi.fn(), viva: vi.fn(), reingreso: vi.fn() }));
+const pantalla = vi.hoisted(() => ({ encendida: vi.fn(), viva: vi.fn(), reingreso: vi.fn(), version: vi.fn() }));
+vi.mock('@/consola/sala/versionDelSistema', async (original) => ({ ...(await original<object>()), useVersionDelSistema: pantalla.version }));
 vi.mock('@/consola/sala/useMantenerPantallaEncendida', () => ({ useMantenerPantallaEncendida: pantalla.encendida }));
 vi.mock('@/consola/sala/useSesionViva', () => ({ useSesionViva: pantalla.viva }));
 vi.mock('@/consola/sala/sesionVencida', async (original) => ({ ...(await original<object>()), useReingresoAutomatico: pantalla.reingreso }));
@@ -56,6 +57,16 @@
         expect(pantalla.viva).toHaveBeenCalledWith(rutaFalsa('consola.sala.estado'));
     });
 
+    it('fija la versión de la página para el aviso de versión nueva y deja su región montada en flujo', () => {
+        render(<Sala sala={{ incidentes: [], patrullas: [], umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 }, centro: { lat: 0, lng: 0 }, generado_en: 'x', umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {} }} />);
+
+        expect(pantalla.version).toHaveBeenCalledWith('v-1', true);
+        const region = document.querySelector('[data-aviso="version-nueva"]');
+        expect(region?.getAttribute('role')).toBe('status');
+        // Después de la barra (y de las alertas de SLA, que van antes que ella): nunca encima de un aviso urgente.
+        expect(barra().compareDocumentPosition(region as Node) & Node.DOCUMENT_POSITION_FOLLOWING).toBeTruthy();
+    });
+
     it('monta la barra, las tres zonas y el salto a la cola', async () => {
         render(<Sala sala={{ incidentes: [], patrullas: [], umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 }, centro: { lat: 0, lng: 0 }, generado_en: 'x', umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {} }} />);
 
```

`resources/js/consola/pages/SalaMapa.test.tsx`

```diff
--- a/resources/js/consola/pages/SalaMapa.test.tsx
+++ b/resources/js/consola/pages/SalaMapa.test.tsx
@@ -3,7 +3,7 @@
 import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
 import SalaMapa from './SalaMapa';
 
-vi.mock('@inertiajs/react', () => ({ Head: () => null, usePage: () => ({ props: { app: { nombre: 'Seguridad' }, auth: { usuario: { id: 1, nombre: 'Ana', permisos: [] } } } }) }));
+vi.mock('@inertiajs/react', () => ({ Head: () => null, usePage: () => ({ version: 'v-1', props: { app: { nombre: 'Seguridad', version_nueva: { higiene_hora: 4, higiene_ventana_minutos: 120, quietud_segundos: 60 } }, auth: { usuario: { id: 1, nombre: 'Ana', permisos: [] } } } }) }));
 // Una sola función para todos los renders, como la real (`useRuta` memoiza
 // contra las props de Ziggy): una nueva por render rompe los memos.
 const { rutaFalsa } = vi.hoisted(() => ({ rutaFalsa: (nombre: string) => `/${nombre}` }));
@@ -13,7 +13,8 @@
 vi.mock('@/consola/sala/api', () => ({ ErrorDeSala: class extends Error {}, pedir }));
 const enVivo = vi.hoisted(() => [] as unknown[][]);
 vi.mock('@/consola/sala/useSalaEnVivo', () => ({ useSalaEnVivo: (...args: unknown[]) => { enVivo.push(args); } }));
-const pantalla = vi.hoisted(() => ({ encendida: vi.fn(), viva: vi.fn(), reingreso: vi.fn() }));
+const pantalla = vi.hoisted(() => ({ encendida: vi.fn(), viva: vi.fn(), reingreso: vi.fn(), version: vi.fn() }));
+vi.mock('@/consola/sala/versionDelSistema', async (original) => ({ ...(await original<object>()), useVersionDelSistema: pantalla.version }));
 vi.mock('@/consola/sala/useMantenerPantallaEncendida', () => ({ useMantenerPantallaEncendida: pantalla.encendida }));
 vi.mock('@/consola/sala/useSesionViva', () => ({ useSesionViva: pantalla.viva }));
 vi.mock('@/consola/sala/sesionVencida', async (original) => ({ ...(await original<object>()), useReingresoAutomatico: pantalla.reingreso }));
@@ -60,6 +61,14 @@
         expect(pantalla.viva).toHaveBeenCalledWith(rutaFalsa('consola.sala.estado'));
     });
 
+    it('fija la versión de la página y monta el aviso de versión nueva (nunca recarga sola)', () => {
+        pedir.mockResolvedValue(sala);
+        render(<SalaMapa />);
+
+        expect(pantalla.version).toHaveBeenCalledWith('v-1', true);
+        expect(document.querySelector('[data-aviso="version-nueva"]')?.getAttribute('role')).toBe('status');
+    });
+
     it('muestra un esqueleto y pide el estado por GET /consola/sala/estado, no por props', async () => {
         pedir.mockResolvedValue(sala);
         render(<SalaMapa />);
```

Test nuevo `resources/js/consola/components/sala/AvisoDeVersionNueva.test.tsx`:

```tsx
import { act, fireEvent, render, screen } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { anotarVersionDelServidor, fijarVersionInicial, restablecerVersionParaPruebas } from '@/consola/sala/versionDelSistema';
import { AvisoDeVersionNueva } from './AvisoDeVersionNueva';

beforeEach(() => {
    restablecerVersionParaPruebas();
});

describe('AvisoDeVersionNueva', () => {
    it('sin versión nueva deja la región de estado vacía y montada', () => {
        render(<AvisoDeVersionNueva />);

        const region = screen.getByRole('status');
        expect(region.textContent).toBe('');
        expect(screen.queryByRole('button')).toBeNull();
    });

    it('con versión nueva avisa en la región polite, sin mover el foco y sin recargar solo', () => {
        const recargar = vi.fn();
        fijarVersionInicial('a');
        render(
            <>
                <button type="button">Confirmar</button>
                <AvisoDeVersionNueva recargar={recargar} />
            </>,
        );
        const trabajando = screen.getByRole('button', { name: 'Confirmar' });
        trabajando.focus();

        act(() => anotarVersionDelServidor('b'));

        const region = screen.getByRole('status');
        expect(region.textContent).toContain('Hay una versión nueva del sistema');
        expect(region.getAttribute('aria-live')).toBeNull();
        expect(screen.queryByRole('alert')).toBeNull();
        expect(document.activeElement).toBe(trabajando);
        expect(recargar).not.toHaveBeenCalled();
    });

    it('«Actualizar» recarga, también con el teclado', () => {
        const recargar = vi.fn();
        fijarVersionInicial('a');
        anotarVersionDelServidor('b');
        render(<AvisoDeVersionNueva recargar={recargar} />);

        const boton = screen.getByRole('button', { name: 'Actualizar' });
        expect(boton.className).toContain('min-h-[44px]');
        fireEvent.click(boton);

        expect(recargar).toHaveBeenCalledTimes(1);
    });

    it('Esc no lo cierra: es persistente hasta actualizar', () => {
        fijarVersionInicial('a');
        anotarVersionDelServidor('b');
        render(<AvisoDeVersionNueva recargar={() => {}} />);

        fireEvent.keyDown(document, { key: 'Escape' });

        expect(screen.getByRole('button', { name: 'Actualizar' })).not.toBeNull();
    });
});
```

Reglas (skill `inertia-react-design`): `role="status"` sin `aria-live` explícito (el rol ya es polite), nunca `role="alert"`, sin `autoFocus` ni `focus()`, en flujo (sin `fixed`/`sticky`), colores de tokens de la consola (`bg-superficie`, `text-texto`, `border-borde`) para que el contraste AA valga en claro y en oscuro, botón con `Boton` (44×44). No se toca `AvisosDeSla`, `useSalaEnVivo` ni el atajo `escapar`.

Verificación:
bash "$S/verificar.sh" version-nueva-en-pantallas 4 --rojo 'npx vitest run resources/js/consola/components/sala/AvisoDeVersionNueva.test.tsx'
bash "$S/verificar.sh" version-nueva-en-pantallas 4 'npx vitest run resources/js/consola/components/sala/AvisoDeVersionNueva.test.tsx resources/js/consola/pages/Sala.test.tsx resources/js/consola/pages/SalaMapa.test.tsx resources/js/consola/pages/Sala.avisosNuevos.test.tsx resources/js/consola/pages/Sala.demo.test.tsx resources/js/consola/pages/Sala.sinDemostracion.test.tsx'
bash "$S/verificar.sh" version-nueva-en-pantallas 4 'npx tsc --noEmit'

Commit: `feat(consola): la sala avisa que hay una versión nueva y el operador decide cuándo actualizar`

## Tarea 5

**Documentación: CHANGELOG, runbook y CLAUDE.md.**

- `CHANGELOG.md`, bajo `## [Sin publicar]` → `### Agregado`, como primera viñeta:

```markdown
- **Las pantallas 24/7 de la consola se enteran de un despliegue.** Con el interruptor `version-nueva-en-pantallas` encendido (`php artisan feature version-nueva-en-pantallas encendida`), después de un despliegue la sala y su mapa en otra ventana muestran «Hay una versión nueva del sistema» con un botón «Actualizar» (nunca se recargan solas, no tapan alertas ni mueven el foco), y el muro de la central se recarga solo cuando no hay ningún aviso sin confirmar ni pánico abierto en pantalla. El muro además se recarga una vez al día en la madrugada (por omisión entre las 4:00 y las 6:00, hora del televisor) para liberar memoria. La versión viaja en una cabecera de las respuestas que la consola ya pide: no agrega peticiones. **Nace apagado: al desplegar no cambia nada.** Encendido, rige desde la próxima carga de cada pantalla. No hay migraciones. Variables opcionales: `CONSOLA_MURO_RECARGA_HORA`, `CONSOLA_MURO_RECARGA_VENTANA_MINUTOS`, `CONSOLA_MURO_QUIETUD_SEGUNDOS`. Runbook: `docs/DESPLIEGUE.md`, «Versión nueva en las pantallas 24/7». Candados: `tests/Feature/Consola/VersionNuevaEnPantallasTest.php`, `resources/js/consola/sala/versionDelSistema.test.ts`, `resources/js/consola/sala/recargaDelMuro.test.ts`, `resources/js/consola/components/sala/AvisoDeVersionNueva.test.tsx`.
```

- `docs/DESPLIEGUE.md`: sección nueva justo antes del encabezado de segundo nivel «Encender la PWA del vecino (`pwa-del-vecino`)» (hoy línea 2231). Su encabezado, también de segundo nivel (dos almohadillas), es exactamente «Versión nueva en las pantallas 24/7 (`version-nueva-en-pantallas`)», y su cuerpo:

```markdown
Nace apagado. Encendido, cada respuesta JSON de la consola lleva la versión de los assets (`X-Consola-Version`, el mismo hash del manifiesto de Vite que Inertia ya publica) y la página la compara con la suya:

- **Sala y mapa en otra ventana:** aviso «Hay una versión nueva del sistema — Actualizar». Nunca recargan solas.
- **Muro:** se recarga solo cuando hay versión nueva y la pantalla lleva `CONSOLA_MURO_QUIETUD_SEGUNDOS` (60) sin avisos sin confirmar ni pánicos abiertos, con la conexión al día. Además, una recarga diaria de higiene entre `CONSOLA_MURO_RECARGA_HORA` (4) y esa hora más `CONSOLA_MURO_RECARGA_VENTANA_MINUTOS` (120), con las mismas condiciones; si en la ventana nunca hubo calma, ese día no recarga. La hora es la del navegador del televisor.

Encender: `php artisan feature version-nueva-en-pantallas encendida` y recargar a mano una vez la sala, su mapa y el muro (el cambio rige desde la próxima carga). Apagar: `… apagada` (rige igual, en la próxima carga). Un incidente vencido no impide la recarga del muro; un pánico abierto sí, mientras siga abierto.

Si el muro queda en la página de error del navegador (el servidor cayó justo en la recarga), recargarlo a mano: la recarga exige conexión al día y red, pero no puede prever una caída en ese mismo segundo.
```

- `CLAUDE.md` del repo, sección «Interruptores (Pennant)» (línea 338), después del párrafo de `mapas-del-panel` (línea 345), una línea:

```markdown
`version-nueva-en-pantallas` (nace apagado): tras un despliegue la sala avisa «Actualizar» y el muro se recarga solo sin avisos en pantalla, más una recarga diaria de madrugada (`config/consola.php`, «pantallas»; runbook en `docs/DESPLIEGUE.md`).
```

Verificación:
bash "$S/verificar.sh" version-nueva-en-pantallas 5 --rojo 'grep -q "version-nueva-en-pantallas" CHANGELOG.md && grep -q "^## Versión nueva en las pantallas 24/7" docs/DESPLIEGUE.md && grep -q "version-nueva-en-pantallas" CLAUDE.md'
bash "$S/verificar.sh" version-nueva-en-pantallas 5 'grep -q "version-nueva-en-pantallas" CHANGELOG.md && grep -q "^## Versión nueva en las pantallas 24/7" docs/DESPLIEGUE.md && grep -q "version-nueva-en-pantallas" CLAUDE.md'
bash "$S/verificar.sh" version-nueva-en-pantallas 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DocumentacionAlDiaTest.php'

Commit: `docs: runbook y CHANGELOG de la versión nueva en las pantallas 24/7`

## Tarea final

Cada comando con bash "$S/verificar.sh" version-nueva-en-pantallas final '<cmd>':

bash "$S/verificar.sh" version-nueva-en-pantallas final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" version-nueva-en-pantallas final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" version-nueva-en-pantallas final 'npm run test:js'
bash "$S/verificar.sh" version-nueva-en-pantallas final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" version-nueva-en-pantallas final 'npx tsc --noEmit'
bash "$S/verificar.sh" version-nueva-en-pantallas final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" version-nueva-en-pantallas final './vendor/bin/pint --test'
bash "$S/verificar.sh" version-nueva-en-pantallas final 'red-team-fuzzer .'
bash "$S/verificar.sh" version-nueva-en-pantallas final 'universal-pattern-detector --with-semgrep .'
bash "$S/verificar.sh" version-nueva-en-pantallas final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" preparar'
bash "$S/verificar.sh" version-nueva-en-pantallas final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" probar tests/consola-muro.spec.ts tests/consola-sala.spec.ts tests/consola-sala-pwa.spec.ts tests/consola-sala-foco-avisos.spec.ts tests/consola-sala-sin-scroll-de-pagina.spec.ts'
bash "$S/verificar.sh" version-nueva-en-pantallas final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" bajar'

## Fuera de alcance

- **Retirar `useSesionViva`** (redundante, confirmado arriba): queda para DESPUÉS de que `sesion-inactiva` llegue a `develop`, porque su Tarea 5 edita la cabecera de ese archivo y declara su retiro fuera de alcance; hacerlo acá deja un conflicto modificar/borrar. Receta: borrar `resources/js/consola/sala/useSesionViva.ts` y su `.test.tsx`; quitar el import y la llamada en `pages/Sala.tsx:12,68` y `pages/SalaMapa.tsx:23,84` (ajustar el comentario «la sesión no vence mientras se ve» de las dos); en `pages/Sala.test.tsx:17,56` y `pages/SalaMapa.test.tsx:18,60` quitar el `vi.mock` y la expectativa `pantalla.viva` (y el nombre del caso). Aceptar o cubrir el caso `SalaMapa` con la primera carga en error (sin sondeo no hay renovación de sesión).
- Sumar el interruptor a «Interruptores del sistema» del panel (`app/Support/Interruptores/InterruptoresAdministrables.php`): decisión de César. Hoy se maneja con `php artisan feature`.
- Avisar o recargar en Escritorio, Eventos, Mi turno, Demostración y Reproducción: navegan por Inertia, que ya fuerza la recarga completa (409) en la siguiente visita tras un despliegue.
- Evento de Reverb tras el despliegue y cualquier cambio al workflow de deploy (descartado en el diagnóstico).
- Tratar como «aviso urgente» del muro un incidente vencido o uno de prioridad alta pendiente: hoy no bloquean la recarga (decisión de César si quiere sumarlos).
- Configurar el navegador del televisor (modo quiosco, recuperación de la página de error, zona horaria): es operación de la central, no código.
- Playwright nuevo para el aviso y la recarga (la versión cambia sólo con un build nuevo; queda cubierto con Vitest y los specs existentes de sala y muro).

PLAN_LISTO
