# Plan

La lista de incidentes del panel Filament (`/admin/incidentes`) y los contadores de sus pestañas se ponen al día al instante cuando un incidente se crea, se asigna o cambia de estado, por Reverb y sin recargar la página, detrás del interruptor `incidentes-en-tiempo-real` (apagado = el `->poll('30s')` de hoy).

## Diagnóstico

Leído en `/tmp/ai-worktrees/seguridad-rendimiento-panel` (rama `bugfix/codex-rendimiento-panel`, HEAD `e0816af3`, Laravel 13, Filament 5.10.2, Livewire 4.4.8, laravel-echo 2.4.0, pusher-js 8.6.0) y en `origin/develop` (`f9ff646a`). Prototipado fuera del repo en `/tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/proto-incidentes-en-tiempo-real/` (`arbol/` = `git archive` de esa rama + `over/`; `correr.sh` corre Pest contra MariaDB 11 efímera con el `vendor/` de referencia en solo lectura; `diffs/` tiene los diffs exactos). Resultado del prototipo: **87 tests Pest en verde (270 aserciones)**: los dos archivos nuevos más `ListaDeIncidentesSeRefrescaSolaTest`, `PestanasDeIncidentesEnUnaConsultaTest`, `SinLazyLoadingTest`, `TriajeEnLoteTest`, `ConfirmarElAvisoTest`, `EntradasDeViteTest` e `InterruptoresDeFeaturesTest`. También pasaron `Consola/CanalDelMuroTest` e `IncidenteResourceTest`. **Rojo comprobado**: sin el pie (Tarea 3), `PieDeLaListaEnVivoTest` falla 8 de 9. `node --test` del motor: 11/11 en verde, y una mutación (ignorar el modal y recargar en la primera suscripción) tumba 5. PHPStan nivel 8 sin errores y Pint en verde sobre los archivos tocados. **No corrí** Playwright, build, vitest ni la suite completa (memoria del servidor).

**Base de este plan (corregida por el arquitecto, 19-nov).** Se construye en la rama `feature/claude-rendimiento-panel-y-denuncia-20261119` (worktree `/tmp/ai-worktrees/seguridad-rend-panel-r6`), que parte del release R6 (`release/claude-integracion-6-20261119`) y ya contiene el `->poll('30s')` de `develop` (`2f180263`), DESPUÉS de que esa rama termine el plan `rendimiento-panel-y-denuncia` (que trae el commit «un solo conteo por estado para las pestañas de incidentes»). El análisis original se hizo leyendo otra rama (`bugfix/codex-rendimiento-panel`, de otra sesión) que no es la base: ignora sus hashes. Antes de tocar nada, comprueba la base con el comando de la Tarea 1.

Estado actual, con evidencia:

1. **La lista sondea, no escucha.** `IncidentesTable.php:54` (develop) es `->poll('30s')`. Filament lo dibuja como `wire:poll.30s` sobre el contenedor de filas (`vendor/filament/tables/resources/views/index.blade.php:927-928`). Cada refresco cuesta ~360-390 KB de HTML y ~2.000 elementos que Livewire compara (plan de rendimiento, diagnóstico 3: `/home/cesar/Dev/reports/muni/seguridad-planes-20261117/plan-seguridad-rendimiento-panel-y-denuncia.md:13`). Las pestañas salen de `ListIncidentes::getTabs()` (`ListIncidentes.php:54`) con un solo conteo agrupado por petición (`conteoPorEstado()`, `:125`, ya en la rama de rendimiento): todo refresco del componente rehace tabla y contadores en una petición.
2. **El panel ya tiene Echo.** `AdminPanelProvider.php:363-381` carga en `HEAD_END` `partials.reverb-meta` y `@vite` con `resources/js/echo.js` (instancia `window.Echo` con broadcaster `reverb`, o lo deja `undefined` sin clave: `echo.js:51`), `mapa.js` (sólo con `mapas-del-panel`), `aviso-denuncia.js` y `filepond-accesible.js`. `/broadcasting/auth` exige sesión web y segundo factor (`bootstrap/app.php:135`: `web`, `auth:sanctum,web`, `mfa`, `CanalesPorTokenSoloDeTerreno`, `throttle:broadcasting-auth`). Los canales de la central son sólo por sesión web (`routes/channels.php:22`).
3. **Los oyentes `echo-private:` de Livewire no sirven para esto.** Hoy los usan `Despacho.php:118-120`, `ResumenOperativo.php:85-87` y `MapaOperativo.php:292-293`, con `'$refresh'`. En Livewire 4.4.8 cada evento hace un `dispatchSelf(component, event, [e])`, o sea una petición al servidor en el acto, sin forma de agruparlas (`vendor/livewire/livewire/dist/livewire.esm.js:16729-16761`, `supportLaravelEcho`). Un lote de 20 confirmaciones (`IncidentesTable::confirmarEnLote`, un evento por aviso) serían 20 recargas de ~360 KB seguidas: es el riesgo de INP. El antirrebote tiene que vivir en el cliente.
4. **El canal correcto es `central.muro`, no `central`.** Por `central` viajan `IncidenteCreado` (dirección y coordenadas), `IncidenteAsignado` (además la descripción) e `IncidenteCambioEstado`. Por `central.muro` viaja `MuroDebeActualizarse` (`app/Events/MuroDebeActualizarse.php:33`, `broadcastOn` `:49`, `broadcastAs()` = `muro.actualizar` `:54`, `broadcastWith` `:64` = sólo `id` y `evento`). Lo emite `App\Listeners\AvisarAlMuro::handle()` (`:31-41`) para los TRES eventos de incidente, así que ningún sitio que los emita puede saltárselo (denuncia, pánico, cámaras, panel, Despachador). Las dos firmas piden lo mismo: `central` (`channels.php:38-40`) y `central.muro` (`:69-71`) exigen `view_any_incidente`, el permiso de `IncidentePolicy::viewAny()` (`:15-17`), que abre la lista. Nadie recibe por ahí nada que hoy no pueda ver, y la tabla vuelve a pedir lo suyo con los permisos de quien mira. El patrón «aviso sin datos y el cliente reconcilia» es el del muro (`CanalDelMuroTest`). Costo a saber: por `central.muro` también viajan `vehiculo.posicion`, `vehiculo.cruce_limite` y `turno.actualizado`. Al navegador le llegan aunque no los escuche, igual que hoy le llegan al escritorio suscrito a `central`.
5. **Qué conserva un refresco de Filament 5** (comprobado en el vendor). La búsqueda, los filtros, el orden y la pestaña son propiedades públicas con `#[Url]` (`vendor/filament/filament/src/Resources/Pages/ListRecords.php:33-54`), y la página vive en los paginadores de Livewire: un `$refresh` las manda y las recibe intactas. La selección de filas es estado de Alpine (`selectedRecords`, `vendor/filament/tables/resources/js/components/table.js:20`), que el morph conserva, y la tabla vuelve a enganchar las casillas tras cada morph (`table.js:86-93`). El modal abierto es la pila pública `mountedActions` (`vendor/filament/actions/src/Concerns/InteractsWithActions.php:40`): un refresco no lo cierra, pero un morph mientras se escribe en él compite con el texto. Por eso el plan **no** recarga con un modal abierto y espera a que se cierre (al cerrarse, Filament llama a `$wire.unmountAction()`: `vendor/filament/actions/resources/views/action-modal.blade.php:31,61`). Una recarga por evento es la MISMA petición que hace hoy `wire:poll`: no se agrega ningún riesgo nuevo de estado.
6. **Hay un agrupador probado.** `crearRecargaCoalescida()` (`resources/js/mapa-recarga.js:105`) hace la primera llamada en el acto y la última al vencer la ventana. Lo cobra `tests/js/mapa-coalescencia.test.js`. Se reutiliza tal cual.
7. **Lección de terreno (18-nov).** Un evento emitido con el socket suspendido no se repite. La sala por eso pide su estado al volver a primer plano, al reconectar y cada minuto (`resources/js/consola/sala/alDia.ts` en develop). La reconexión de Pusher vuelve a suscribir los canales y dispara `pusher:subscription_succeeded` (Echo `subscribed()`: `node_modules/laravel-echo/dist/echo.js:114-118`), y una firma negada dispara `pusher:subscription_error` (`error()`, `:122-126`).
8. **Interruptores.** Se declaran en `config/features.php` con scope global (`FeaturesServiceProvider`). `InterruptoresDeFeaturesTest` exige que el nombre aparezca entre comillas en `app/`, `resources/` o `routes/`. El patrón de una clase dueña del interruptor es `App\Support\MapasDelPanel` (`INTERRUPTOR` + método estático). No hace falta sumarlo a `InterruptoresAdministrables` (sólo `grabacion-de-terreno` se maneja desde el panel). Se opera con `php artisan feature`.

Qué falta: el interruptor, un sondeo condicionado al interruptor, un componente de Alpine en la lista que escuche `central.muro` y recargue con antirrebote y respaldo, y sus candados.

**La ficha abierta (vista/edición) queda fuera, con razón.** `EditIncidente` edita campos de texto (tipo, dirección, descripción…). Estado y patrulla los mueve sólo el Despachador, que ya valida sobre la fila bloqueada y rechaza con aviso legible si el incidente cambió (`IncidentesTable::intentar()`). Un aviso «este incidente cambió» por Reverb tendría dos defectos. Primero, el evento no dice qué cambió. Segundo, saltaría también con las acciones de la propia ficha, porque los eventos no se emiten con `toOthers()` y un socket propio no se excluye: daría falsas alarmas. La protección real contra pisar la edición de otro es un bloqueo optimista al guardar (comparar `updated_at` del montaje contra la base y detener el guardado con aviso, sin perder el formulario). Es un cambio de comportamiento del guardado, así que queda como decisión de César (ver Fuera de alcance).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un agrupador de llamadas que ya existe (`crearRecargaCoalescida`) más una clase de constantes con un predicado (como `MapasDelPanel`). Un Observer o un Mediator agregarían capas sin resolver nada nuevo.

## Tarea 1

**Interruptor `incidentes-en-tiempo-real` y la tabla sin sondeo cuando está encendido.**

Antes de tocar nada (si falla, PARAR y reportar: la rama no tiene la base que este plan supone):

```bash
git merge-base --is-ancestor 2f180263 HEAD && git log --oneline -20 | grep -q 'un solo conteo por estado para las pestañas' && grep -n "poll('30s')" app/Filament/Resources/Incidentes/Tables/IncidentesTable.php
```

Archivos: `config/features.php`, `app/Support/ListaDeIncidentesEnVivo.php` (nuevo), `app/Filament/Resources/Incidentes/Tables/IncidentesTable.php`, `tests/Feature/Panel/IncidentesEnTiempoRealTest.php` (nuevo), `CHANGELOG.md`, `docs/DESPLIEGUE.md`.

1. `config/features.php`: al final del arreglo, después de la última entrada que tenga develop (en la rama de rendimiento es `'modo-demostracion' => false,`; en develop hay más), agregar la entrada (diff exacto contra la rama de rendimiento):

```diff
--- a/config/features.php
+++ b/config/features.php
@@ -109,4 +109,12 @@
     // Nunca se enciende en producción.
     'modo-demostracion' => false,
 
+    // La lista de incidentes del panel en tiempo real (decisión del dueño,
+    // 19-nov-2026). Nace APAGADA: apagada, la tabla se refresca sola cada
+    // 30 s como desde el 18-nov. Encendida, no sondea: recarga cuando Reverb
+    // avisa por `central.muro` (sin datos de personas), agrupa las ráfagas y
+    // vuelve a los 30 s si el socket se cae (`ListaDeIncidentesEnVivo`).
+    // Vuelta atrás: `php artisan feature incidentes-en-tiempo-real apagada`.
+    'incidentes-en-tiempo-real' => false,
+
 ];
```

2. `app/Support/ListaDeIncidentesEnVivo.php` (nuevo, completo):

```php
<?php

declare(strict_types=1);

namespace App\Support;

use Laravel\Pennant\Feature;

/**
 * La lista de incidentes del panel en tiempo real (decisión del dueño,
 * 19-nov-2026: «la pantalla de incidentes tiene que ser en tiempo real, no con
 * recarga»).
 *
 * Apagado -como nace-: la tabla se refresca sola cada 30 s, igual que desde el
 * 18-nov (`ListaDeIncidentesSeRefrescaSolaTest`). Encendido: sin sondeo; el pie
 * de `ListIncidentes` monta `resources/js/incidentes-en-vivo.js`, que recarga la
 * tabla cuando llega un aviso por Reverb, agrupa las ráfagas y vuelve a los 30 s
 * si el socket se cae.
 *
 * Canal y evento: los del aviso SIN datos de la vista muro
 * (`MuroDebeActualizarse`, sólo id y qué pasó), no `central`, que trae la
 * dirección y la descripción. La firma del canal pide `view_any_incidente`, el
 * mismo permiso que abre esta lista (`IncidentePolicy::viewAny`): nadie recibe
 * por acá nada de un incidente que hoy no pueda ver.
 *
 * Una sola definición para la tabla, el pie y el panel (que carga el guion sólo
 * encendido), para que «encendido» no tenga tres lecturas que se desincronicen.
 */
final class ListaDeIncidentesEnVivo
{
    public const INTERRUPTOR = 'incidentes-en-tiempo-real';

    /** Sin el prefijo `private-`: así lo pide `Echo.private()`. */
    public const CANAL = 'central.muro';

    /** Con el punto: el evento usa `broadcastAs()`, no el nombre de la clase. */
    public const EVENTO = '.muro.actualizar';

    /** El refresco de siempre, que rige con el interruptor apagado. */
    public const SONDEO_SIN_TIEMPO_REAL = '30s';

    public static function activa(): bool
    {
        return Feature::active(self::INTERRUPTOR);
    }

    /** El intervalo para `->poll()` de la tabla: ninguno con el tiempo real. */
    public static function sondeo(): ?string
    {
        return self::activa() ? null : self::SONDEO_SIN_TIEMPO_REAL;
    }

    /**
     * Lo que recibe el componente de Alpine. Sólo constantes: ningún dato de un
     * incidente ni de quien mira viaja en el HTML por esto.
     *
     * @return array{canal: string, evento: string}
     */
    public static function opcionesDelCliente(): array
    {
        return [
            'canal' => self::CANAL,
            'evento' => self::EVENTO,
        ];
    }
}
```

3. `IncidentesTable.php` (diff exacto contra `origin/develop`; el bloque del sondeo es `:50-54`):

```diff
--- a/app/Filament/Resources/Incidentes/Tables/IncidentesTable.php
+++ b/app/Filament/Resources/Incidentes/Tables/IncidentesTable.php
@@ -20,6 +20,7 @@
 use App\Services\Incidentes\PapeleraDeIncidentes;
 use App\Services\Ubicacion\GestorEnlacesUbicacion;
 use App\Support\Despacho\OpcionesDeDespacho;
+use App\Support\ListaDeIncidentesEnVivo;
 use App\Support\ObligatorioSinBurbujaNativa;
 use App\Support\Permisos;
 use Closure;
@@ -49,9 +50,10 @@
         return $table
             // La lista se refresca sola (18-nov-2026): una denuncia nueva no
             // aparecía hasta recargar a mano. 30 s y no menos: cada refresco
-            // repite la consulta y los cinco contadores de las pestañas.
-            // Livewire lo espacia solo cuando la pestaña queda en segundo plano.
-            ->poll('30s')
+            // repite la consulta y los contadores de las pestañas.
+            // Con `incidentes-en-tiempo-real` encendido no hay sondeo: recarga
+            // cuando Reverb avisa (ver `ListaDeIncidentesEnVivo`).
+            ->poll(fn (): ?string => ListaDeIncidentesEnVivo::sondeo())
             // En una central, lo urgente y lo que lleva más tiempo esperando va arriba.
             ->modifyQueryUsing(fn ($query) => $query
                 // `turno` lo lee la columna del móvil. Sin cargarlo acá, el
```

`Table::poll()` acepta `Closure` y `getPollingInterval()` lo evalúa (`vendor/filament/tables/src/Table/Concerns/CanPollRecords.php:11-21`). `ListaDeIncidentesSeRefrescaSolaTest` sigue en verde sin tocarlo: apagado, `getPollingInterval()` da `'30s'`.

4. `CHANGELOG.md`, en `## [Sin publicar]` → `### Agregado` (crear el subtítulo si no está), al principio:

````markdown
- **La lista de incidentes del panel puede ir en tiempo real (interruptor `incidentes-en-tiempo-real`, nace apagado).** Decisión del dueño del 19-nov-2026: «la pantalla de incidentes tiene que ser en tiempo real, no con recarga». Encendido, la tabla de `/admin/incidentes` y los contadores de sus pestañas dejan de refrescarse cada 30 s y se ponen al día en cuanto un incidente entra, se asigna o cambia de estado, sin recargar la página. El aviso llega por Reverb en `central.muro` y no trae datos de personas: la tabla vuelve a pedir lo suyo con los permisos de quien mira. Una ráfaga hace una recarga en el acto y otra al cerrar 2 s, con lo último. Con un modal abierto espera a que se cierre. La búsqueda, los filtros, la pestaña, el orden, la página y la selección se conservan. Sin socket (Reverb caído o sin clave) vuelve sola al refresco de 30 s; conectado, hace una recarga de seguridad cada 5 min; con la pestaña oculta no recarga y al volver recarga una vez. Apagado, todo sigue como hoy. **Al desplegar:** no hay migraciones ni variables; el build trae `resources/js/incidentes-en-vivo.js`. Se enciende con `php artisan feature incidentes-en-tiempo-real encendida` y se vuelve atrás con `apagada`; en los dos casos rige en la petición siguiente (ver `docs/DESPLIEGUE.md`). Candados: `tests/Feature/Panel/IncidentesEnTiempoRealTest.php`.
````

5. `docs/DESPLIEGUE.md`: nueva sección de nivel 2 titulada «Lista de incidentes del panel en tiempo real (`incidentes-en-tiempo-real`)», justo antes de la sección «Encender la PWA del vecino», con este cuerpo:

````markdown
Nace **apagado**: la lista de `/admin/incidentes` se refresca sola cada 30 s, como desde el 18-nov.
Encendido, la lista no sondea: se pone al día cuando Reverb avisa por `central.muro` (el aviso sin
datos de la vista muro, `MuroDebeActualizarse`). La firma del canal pide `view_any_incidente`, el mismo
permiso que abre la lista.

```bash
docker compose … exec app php artisan feature incidentes-en-tiempo-real encendida   # rige en la petición siguiente
docker compose … exec app php artisan feature incidentes-en-tiempo-real apagada     # vuelta atrás, sin redeploy
```

Cómo comprobarlo: con la lista abierta, en DevTools, el elemento `[data-incidentes-en-vivo]` dice
`data-modo="en-vivo"`. Si dice `respaldo`, el navegador no tiene tiempo real (Reverb caído, metas
`reverb-*` mal puestos o firma negada) y la lista se refresca cada 30 s como antes: ver «Si Reverb
cae». `pausa` es la pestaña oculta. Encendido, cada lista abierta suma una suscripción a
`central.muro` en Reverb (por ese canal también viajan las posiciones de los móviles).
````

Test de aceptación (nuevo, `tests/Feature/Panel/IncidentesEnTiempoRealTest.php`, completo; `usuarioConRol()` y `canalesQueDecidenDeVerdad()` están en `tests/Pest.php:102,164`):

```php
<?php

declare(strict_types=1);

use App\Events\MuroDebeActualizarse;
use App\Filament\Resources\Incidentes\Pages\ListIncidentes;
use App\Models\Incidente;
use App\Support\ListaDeIncidentesEnVivo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;
use Livewire\Livewire;

uses(RefreshDatabase::class);

/*
 * «La pantalla de incidentes tiene que ser en tiempo real, no con recarga»
 * (decisión del dueño, 19-nov-2026). Nace detrás de `incidentes-en-tiempo-real`,
 * apagado: apagado, la tabla sigue refrescándose cada 30 s como desde el 18-nov
 * (`ListaDeIncidentesSeRefrescaSolaTest`); encendido, no sondea y la recarga la
 * dispara el aviso del muro por Reverb. El componente que escucha se cobra en
 * `PieDeLaListaEnVivoTest` y sus reglas en `tests/js/incidentes-en-vivo.test.js`.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    $this->operador = usuarioConRol(Roles::OPERADOR);
});

it('nace apagado', function () {
    expect(config('features.'.ListaDeIncidentesEnVivo::INTERRUPTOR))->toBeFalse()
        ->and(Feature::active(ListaDeIncidentesEnVivo::INTERRUPTOR))->toBeFalse();
});

it('apagado, la tabla sigue refrescándose cada 30 s', function (string $pestana) {
    $componente = Livewire::actingAs($this->operador)
        ->test(ListIncidentes::class, ['activeTab' => $pestana]);

    expect($componente->instance()->getTable()->getPollingInterval())->toBe('30s')
        ->and($componente->html())->toContain('wire:poll.30s');
})->with(['todos', 'sin_confirmar', 'pendientes', 'en_curso', 'cerrados']);

it('encendido, la tabla no sondea', function (string $pestana) {
    Feature::activate(ListaDeIncidentesEnVivo::INTERRUPTOR);

    $componente = Livewire::actingAs($this->operador)
        ->test(ListIncidentes::class, ['activeTab' => $pestana]);

    expect($componente->instance()->getTable()->getPollingInterval())->toBeNull()
        ->and($componente->html())->not->toContain('wire:poll');
})->with(['todos', 'sin_confirmar', 'pendientes', 'en_curso', 'cerrados']);

it('apagarlo vuelve al refresco de 30 s en la petición siguiente, sin redeploy', function () {
    Feature::activate(ListaDeIncidentesEnVivo::INTERRUPTOR);
    expect(ListaDeIncidentesEnVivo::sondeo())->toBeNull();

    Feature::deactivate(ListaDeIncidentesEnVivo::INTERRUPTOR);
    Feature::flushCache();

    expect(ListaDeIncidentesEnVivo::sondeo())->toBe('30s');
});

it('escucha el aviso SIN datos del muro, no el canal que trae direcciones', function () {
    $aviso = new MuroDebeActualizarse(1, MuroDebeActualizarse::CREADO);

    // Canal y evento salen del evento real: si alguien los renombra, esto se
    // pone rojo antes de que la lista deje de moverse en silencio.
    expect('private-'.ListaDeIncidentesEnVivo::CANAL)->toBe($aviso->broadcastOn()[0]->name)
        ->and(ListaDeIncidentesEnVivo::EVENTO)->toBe('.'.$aviso->broadcastAs())
        ->and(array_keys($aviso->broadcastWith()))->toBe(['id', 'evento']);
});

it('firma el canal quien puede abrir la lista, y nadie más', function (string $rol) {
    // Con BROADCAST_CONNECTION=null, `/broadcasting/auth` firma sin evaluar el canal.
    canalesQueDecidenDeVerdad();
    $usuario = usuarioConRol($rol);

    $firma = $this->actingAs($usuario)
        ->withSession(['auth.two_factor_verified' => true])
        ->post('/broadcasting/auth', [
            'channel_name' => 'private-'.ListaDeIncidentesEnVivo::CANAL,
            'socket_id' => '1234.5678',
        ]);

    expect($firma->status())->toBe($usuario->can('viewAny', Incidente::class) ? 200 : 403);
})->with([Roles::OPERADOR, Roles::SUPERVISOR, Roles::JEFATURA, Roles::ADMINISTRADOR, Roles::PATRULLERO]);

it('la comparación de arriba no es vacía: la central entra y el patrullero no', function () {
    expect(usuarioConRol(Roles::OPERADOR)->can('viewAny', Incidente::class))->toBeTrue()
        ->and(usuarioConRol(Roles::PATRULLERO)->can('viewAny', Incidente::class))->toBeFalse();
});
```

Verificación:
bash "$S/verificar.sh" incidentes-en-tiempo-real 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Panel/IncidentesEnTiempoRealTest.php'
bash "$S/verificar.sh" incidentes-en-tiempo-real 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Panel/IncidentesEnTiempoRealTest.php tests/Feature/ListaDeIncidentesSeRefrescaSolaTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/Consola/CanalDelMuroTest.php tests/Feature/IncidenteResourceTest.php tests/Feature/PestanasDeIncidentesEnUnaConsultaTest.php'
bash "$S/verificar.sh" incidentes-en-tiempo-real 1 './vendor/bin/phpstan analyse --memory-limit=2G app/Support/ListaDeIncidentesEnVivo.php app/Filament/Resources/Incidentes/Tables/IncidentesTable.php'

Commit: `feat(panel): interruptor incidentes-en-tiempo-real; encendido, la lista de incidentes deja de sondear`

## Tarea 2

**El motor en el navegador: escucha `central.muro`, agrupa ráfagas y vuelve a los 30 s sin socket.**

Archivos: `resources/js/incidentes-en-vivo.js` (nuevo), `tests/js/incidentes-en-vivo.test.js` (nuevo), `vite.config.js`, `app/Providers/Filament/AdminPanelProvider.php`, `tests/Feature/EntradasDeViteTest.php`, `CHANGELOG.md`.

Reglas (las cobra el test de abajo):
- Un aviso → una recarga en el acto (`$wire.$refresh()`: la misma petición que hace `wire:poll`, recarga sólo el componente, no la página). Una ráfaga → la primera en el acto y UNA más al cerrar la ventana de **2 s**, con lo último. Se usa la ventana de la sala (rebote de 2 s) y no 1 s porque cada recarga pesa ~360 KB y ~2.000 nodos: así hay a lo más un morph cada 2 s durante un lote. La primera recarga sigue siendo inmediata. Es la constante `VENTANA_MS`.
- Modal abierto (`$wire.mountedActions` no vacío) → no recarga. Reintenta cada ventana hasta que se cierre, y entonces recarga. No se pierde.
- Pestaña oculta → ni recargas ni sondeos. Al volver a verse → una recarga.
- Primera suscripción → nada (la página la acaba de dibujar el servidor). Cada re-suscripción (reconexión de Pusher) → una recarga, porque lo emitido durante el corte no se repite.
- Respaldo: con socket suscrito, una recarga cada **5 min** (un evento perdido con el socket «conectado», lección del 18-nov; con sesión de 120 min, además mantiene viva la sesión como hoy el sondeo). Sin tiempo real (sin `window.Echo`, `state_change` a algo distinto de `connected`, o firma negada) → cada **30 s**, el comportamiento de hoy: degradar nunca deja la lista peor que antes del interruptor. Antes de la primera suscripción también rige el de 30 s.
- `destroy()` suelta todo: `stopListening` del evento, `unbind` del `state_change`, `leave('central.muro')` (en el panel nadie más usa ese canal: la vista muro es la consola de Inertia) y los temporizadores. Sin esto, la navegación SPA del panel deja una suscripción por visita (el defecto que tuvo `mapa.js`).
- El elemento lleva `data-modo` = `en-vivo` | `respaldo` | `pausa`. Lo lee el E2E y quien depure.

1. `resources/js/incidentes-en-vivo.js` (nuevo, completo):

```js
/**
 * La lista de incidentes del panel, en tiempo real (interruptor
 * `incidentes-en-tiempo-real`).
 *
 * Decisión del dueño (19-nov-2026): «la pantalla de incidentes tiene que ser en
 * tiempo real, no con recarga». Hasta acá la tabla se refrescaba sola cada 30 s
 * (`->poll('30s')`); con el interruptor encendido el sondeo se apaga y la tabla
 * se refresca cuando el servidor avisa que un incidente cambió.
 *
 * Qué escucha: `central.muro`, evento `.muro.actualizar` (`MuroDebeActualizarse`).
 * No `central`: por ahí viajan los incidentes con su dirección y su descripción,
 * y esta pantalla no los necesita -la tabla vuelve a pedir lo suyo al servidor,
 * con los permisos de quien mira-. El aviso del muro trae sólo el id y qué pasó,
 * y lo emite un listener (`AvisarAlMuro`) para los tres eventos de incidente, así
 * que ningún sitio que crea, asigna o cambia de estado puede olvidarlo.
 *
 * Por qué no los oyentes `echo-private:` de Livewire: cada evento dispararía una
 * petición al servidor en el acto (`livewire.esm.js`, `supportLaravelEcho`: un
 * `dispatchSelf` por evento), sin forma de agruparlos. Cada refresco de esta
 * tabla pesa ~360 KB de HTML y ~2.000 elementos que comparar (plan de
 * rendimiento del panel, 19-nov): una ráfaga -un lote de 20 confirmaciones- serían
 * 20 recargas seguidas y el INP del operador se va al piso.
 *
 * Las reglas (`crearRefrescoEnVivo`, sin DOM, probadas en
 * `tests/js/incidentes-en-vivo.test.js`):
 *
 *   · Un aviso: recarga en el acto. Una ráfaga: la primera en el acto y UNA más
 *     al cerrar la ventana, con lo último (`crearRecargaCoalescida`, la misma del
 *     mapa). Nunca se pierde el último cambio.
 *   · Con un modal abierto (una acción de fila a medio llenar) no se recarga: se
 *     reintenta al cerrar la ventana hasta que el modal se cierre.
 *   · Pestaña oculta: nada. Al volver a verse, una recarga.
 *   · Reconexión del socket (Reverb vuelve a suscribir): una recarga, porque lo
 *     que se emitió durante el corte no se repite.
 *   · Red de seguridad: sin tiempo real (sin Echo, socket caído o firma del canal
 *     rechazada) la tabla vuelve a refrescarse cada 30 s, como antes del
 *     interruptor; con el socket conectado, una recarga cada 5 min por si un
 *     evento se perdió con el socket «conectado» (prueba en terreno del 18-nov).
 */

import { crearRecargaCoalescida } from './mapa-recarga.js';

/** Ráfaga: a lo más una recarga por ventana, y siempre la última. */
export const VENTANA_MS = 2_000;

/** Con el socket conectado: una recarga de seguridad cada 5 minutos. */
export const RESPALDO_CONECTADO_MS = 300_000;

/** Sin tiempo real: lo mismo que el `->poll('30s')` de siempre. */
export const RESPALDO_SIN_CONEXION_MS = 30_000;

/**
 * Las reglas de cuándo recargar, sin navegador.
 *
 * @param {object} opciones
 * @param {() => unknown} opciones.refrescar     Recarga la tabla (en el panel, `$wire.$refresh()`).
 * @param {() => boolean} opciones.estaOcupado   Hay un modal abierto: no se recarga todavía.
 * @param {() => boolean} opciones.estaVisible   La pestaña está a la vista.
 * @param {number} [opciones.ventanaMs]
 * @param {number} [opciones.respaldoConectadoMs]
 * @param {number} [opciones.respaldoSinConexionMs]
 * @param {(modo: 'en-vivo'|'respaldo'|'pausa') => void} [opciones.alCambiarModo] Avisa el modo vigente.
 * @param {object} [opciones.reloj]              Inyectable para las pruebas.
 */
export function crearRefrescoEnVivo(opciones) {
    const {
        refrescar,
        estaOcupado,
        estaVisible,
        ventanaMs = VENTANA_MS,
        respaldoConectadoMs = RESPALDO_CONECTADO_MS,
        respaldoSinConexionMs = RESPALDO_SIN_CONEXION_MS,
        alCambiarModo = () => {},
        reloj = {},
    } = opciones;

    const {
        ahora = () => Date.now(),
        programar = (fn, ms) => setTimeout(fn, ms),
        cancelar = (id) => clearTimeout(id),
        cadaTanto = (fn, ms) => setInterval(fn, ms),
        parar = (id) => clearInterval(id),
    } = reloj;

    // Hasta la primera suscripción confirmada no hay tiempo real: rige el
    // respaldo de 30 s. Así un socket que nunca conecta no deja la tabla quieta.
    let enVivo = false;
    let suscritoAlgunaVez = false;
    let respaldo = null;
    let respaldoMs = null;
    let reintento = null;
    let detenido = false;

    const ejecutar = () => {
        if (detenido || !estaVisible()) {
            // Oculta no recarga: al volver a verse recarga igual.
            return;
        }

        if (estaOcupado()) {
            // Un modal abierto: se espera a que se cierre, sin perder la recarga.
            if (reintento === null) {
                reintento = programar(() => {
                    reintento = null;
                    recarga();
                }, ventanaMs);
            }

            return;
        }

        refrescar();
    };

    const recarga = crearRecargaCoalescida(ejecutar, { intervaloMs: ventanaMs, ahora, programar, cancelar });

    const detenerRespaldo = () => {
        if (respaldo !== null) {
            parar(respaldo);
            respaldo = null;
            respaldoMs = null;
        }
    };

    let modo = null;

    const ajustarRespaldo = () => {
        const deseado = detenido || !estaVisible() ? null : enVivo ? respaldoConectadoMs : respaldoSinConexionMs;

        if (deseado !== respaldoMs) {
            detenerRespaldo();

            if (deseado !== null) {
                respaldoMs = deseado;
                respaldo = cadaTanto(() => recarga(), deseado);
            }
        }

        const nuevoModo = deseado === null ? 'pausa' : enVivo ? 'en-vivo' : 'respaldo';

        if (nuevoModo !== modo) {
            modo = nuevoModo;
            alCambiarModo(modo);
        }
    };

    ajustarRespaldo();

    return {
        /** Llegó un `.muro.actualizar`. */
        alCambiar() {
            recarga();
        },

        /** El canal quedó suscrito (también tras cada reconexión: Pusher re-suscribe). */
        alSuscribir() {
            const esReconexion = suscritoAlgunaVez;

            suscritoAlgunaVez = true;
            enVivo = true;
            ajustarRespaldo();

            if (esReconexion) {
                recarga();
            }
        },

        /** `state_change` de la conexión de Pusher. Reconectado, espera a `alSuscribir()`. */
        alCambiarConexion(estado) {
            if (estado === 'connected') {
                return;
            }

            enVivo = false;
            ajustarRespaldo();
        },

        /** Sin Echo, o la firma del canal se negó: queda el respaldo de 30 s. */
        sinTiempoReal() {
            enVivo = false;
            ajustarRespaldo();
        },

        alCambiarVisibilidad() {
            ajustarRespaldo();

            if (estaVisible()) {
                recarga();
            }
        },

        /** Para las pruebas y para quien quiera mostrarlo. */
        estado() {
            return { enVivo, respaldoMs };
        },

        detener() {
            detenido = true;
            detenerRespaldo();
            recarga.cancelar();

            if (reintento !== null) {
                cancelar(reintento);
                reintento = null;
            }
        },
    };
}

/**
 * El componente de Alpine que monta el pie de `ListIncidentes`.
 *
 * Va con `wire:ignore`: los refrescos de la tabla no lo tocan, así que se monta
 * una vez por visita a la lista y se desmonta al salir (`destroy()`, también con
 * la navegación SPA del panel). Al desmontar suelta TODO lo que tomó: el oyente,
 * el `state_change` y el canal. Un `x-init` sin su `destroy()` dejaba al mapa con
 * una suscripción nueva por visita (ver `resources/js/mapa.js`).
 *
 * `leave('central.muro')` es seguro: en el panel nadie más escucha ese canal (la
 * vista muro es la consola de Inertia, otra carga de página).
 *
 * @param {{canal: string, evento: string, ventanaMs?: number, respaldoConectadoMs?: number, respaldoSinConexionMs?: number}} opciones
 */
export function incidentesEnVivo(opciones) {
    return {
        soltar: null,

        init() {
            const echo = window.Echo;
            const motor = crearRefrescoEnVivo({
                ...opciones,
                refrescar: () => this.$wire.$refresh(),
                // `mountedActions` es la pila de acciones abiertas de Filament:
                // con algo adentro hay un modal a medio usar.
                estaOcupado: () => (this.$wire.mountedActions?.length ?? 0) > 0,
                estaVisible: () => document.visibilityState === 'visible',
                // `data-modo` en el elemento: lo lee el E2E y quien depure en
                // DevTools («en-vivo», «respaldo» = sondeo de 30 s, «pausa» = oculta).
                alCambiarModo: (modo) => {
                    this.$el.dataset.modo = modo;
                },
            });

            const alCambiarVisibilidad = () => motor.alCambiarVisibilidad();
            document.addEventListener('visibilitychange', alCambiarVisibilidad);

            let soltarCanal = () => {};

            if (!echo) {
                motor.sinTiempoReal();
            } else {
                const canal = echo.private(opciones.canal);
                const alCambiar = () => motor.alCambiar();
                const conexion = echo.connector?.pusher?.connection;
                const alCambiarConexion = (cambio) => motor.alCambiarConexion(cambio?.current);

                canal
                    .listen(opciones.evento, alCambiar)
                    .subscribed(() => motor.alSuscribir())
                    .error(() => motor.sinTiempoReal());
                conexion?.bind('state_change', alCambiarConexion);

                // Si el canal ya venía suscrito, `subscription_succeeded` no se
                // repite: sin esto la tabla se quedaría en el respaldo de 30 s.
                if (canal.subscription?.subscribed === true) {
                    motor.alSuscribir();
                }

                soltarCanal = () => {
                    canal.stopListening(opciones.evento, alCambiar);
                    conexion?.unbind('state_change', alCambiarConexion);
                    echo.leave(opciones.canal);
                };
            }

            this.soltar = () => {
                soltarCanal();
                document.removeEventListener('visibilitychange', alCambiarVisibilidad);
                motor.detener();
            };
        },

        destroy() {
            this.soltar?.();
            this.soltar = null;
        },
    };
}

// Guardado: las pruebas importan este módulo en Node, sin `window`.
if (typeof window !== 'undefined') {
    window.incidentesEnVivo = incidentesEnVivo;

    document.addEventListener('alpine:init', () => {
        window.Alpine.data('incidentesEnVivo', incidentesEnVivo);
    });
}
```

2. `vite.config.js`, en `input`, después de `'resources/js/aviso-denuncia.js',`:

```js
                // La lista de incidentes del panel en tiempo real
                // (`incidentes-en-tiempo-real`); el panel la carga sólo encendido.
                'resources/js/incidentes-en-vivo.js',
```

3. `AdminPanelProvider.php` (diff exacto contra la rama de rendimiento; el arreglo de entradas del `HEAD_END` está en `:374-379`):

```diff
--- a/app/Providers/Filament/AdminPanelProvider.php
+++ b/app/Providers/Filament/AdminPanelProvider.php
@@ -16,6 +16,7 @@
 use App\Privacidad\CeseDeTratamiento;
 use App\Support\Csp\PoliticaDelPanel;
 use App\Support\Demo\EntornoDeDemo;
+use App\Support\ListaDeIncidentesEnVivo;
 use App\Support\MapasDelPanel;
 use App\Support\Permisos;
 use BezhanSalleh\FilamentShield\FilamentShieldPlugin;
@@ -374,6 +375,11 @@
                     ['entradas' => array_values(array_filter([
                         'resources/js/echo.js',
                         MapasDelPanel::visibles() ? 'resources/js/mapa.js' : null,
+                        // En TODAS las páginas y no sólo en la lista: con
+                        // `->spa()` se llega a la lista sin recargar el
+                        // documento, y el componente de su pie tiene que estar
+                        // registrado de antes. Apagado, nadie lo descarga.
+                        ListaDeIncidentesEnVivo::activa() ? 'resources/js/incidentes-en-vivo.js' : null,
                         'resources/js/aviso-denuncia.js',
                         'resources/js/filepond-accesible.js',
                     ]))],
```

Va DESPUÉS de `echo.js`: el componente lee `window.Echo` al montarse.

4. `tests/Feature/EntradasDeViteTest.php`, al final:

```php
it('suma la entrada de la lista de incidentes en tiempo real', function () {
    expect(in_array('resources/js/incidentes-en-vivo.js', entradasDeVite(), true))->toBeTrue(
        '«resources/js/incidentes-en-vivo.js» no está en vite.config.js: con `incidentes-en-tiempo-real` encendido la lista de incidentes deja de sondear y no recibe nada, sin error',
    );
});
```

5. `CHANGELOG.md`: en la entrada de la Tarea 1, sumar a «Candados:» `tests/js/incidentes-en-vivo.test.js` y `tests/Feature/EntradasDeViteTest.php`.

Test de aceptación (nuevo, `tests/js/incidentes-en-vivo.test.js`, completo; corre con `node --test`, como `mapa-coalescencia.test.js`; vitest no lo toma porque su `include` no cubre `tests/js`):

```js
import assert from 'node:assert/strict';
import { describe, it } from 'node:test';

import {
    RESPALDO_CONECTADO_MS,
    RESPALDO_SIN_CONEXION_MS,
    VENTANA_MS,
    crearRefrescoEnVivo,
} from '../../resources/js/incidentes-en-vivo.js';

/*
 * Las reglas de la lista de incidentes en tiempo real (interruptor
 * `incidentes-en-tiempo-real`): cuándo se recarga la tabla y cuándo no.
 * Sin navegador: el reloj es de mentira y se avanza a mano.
 */

function relojDePrueba() {
    let ahora = 0;
    let siguiente = 1;
    const vivos = new Map();

    const reloj = {
        ahora: () => ahora,
        programar: (fn, ms) => {
            const id = siguiente++;
            vivos.set(id, { fn, vence: ahora + ms, cada: null });

            return id;
        },
        cancelar: (id) => vivos.delete(id),
        cadaTanto: (fn, ms) => {
            const id = siguiente++;
            vivos.set(id, { fn, vence: ahora + ms, cada: ms });

            return id;
        },
        parar: (id) => vivos.delete(id),
    };

    /** Avanza el reloj y corre, en orden, lo que vence en el camino. */
    function avanzar(ms) {
        const hasta = ahora + ms;

        for (;;) {
            const proximo = [...vivos.entries()]
                .filter(([, t]) => t.vence <= hasta)
                .sort((a, b) => a[1].vence - b[1].vence)[0];

            if (!proximo) {
                break;
            }

            const [id, t] = proximo;
            ahora = t.vence;

            if (t.cada === null) {
                vivos.delete(id);
            } else {
                t.vence += t.cada;
            }

            t.fn();
        }

        ahora = hasta;
    }

    return { reloj, avanzar, vivos: () => vivos.size };
}

function armar({ ocupado = false, visible = true } = {}) {
    const { reloj, avanzar, vivos } = relojDePrueba();
    const estado = { ocupado, visible, recargas: 0, modos: [] };
    const motor = crearRefrescoEnVivo({
        refrescar: () => {
            estado.recargas++;
        },
        estaOcupado: () => estado.ocupado,
        estaVisible: () => estado.visible,
        alCambiarModo: (modo) => estado.modos.push(modo),
        reloj,
    });

    return { motor, estado, avanzar, vivos };
}

describe('lista de incidentes en tiempo real', () => {
    it('un aviso recarga la tabla en el acto', () => {
        const { motor, estado } = armar();
        motor.alSuscribir();

        motor.alCambiar();

        assert.equal(estado.recargas, 1);
    });

    it('una ráfaga hace la primera en el acto y UNA más al cerrar la ventana, sin perder la última', () => {
        const { motor, estado, avanzar } = armar();
        motor.alSuscribir();

        for (let n = 0; n < 20; n++) {
            motor.alCambiar();
            avanzar(50);
        }

        // 20 avisos en un segundo: sólo la primera salió.
        assert.equal(estado.recargas, 1);

        avanzar(VENTANA_MS);

        // La de cierre de ventana trae lo último. Y nada más después.
        assert.equal(estado.recargas, 2);

        avanzar(VENTANA_MS * 3);
        assert.equal(estado.recargas, 2);
    });

    it('con un modal abierto no recarga; recarga cuando el modal se cierra', () => {
        const { motor, estado, avanzar } = armar({ ocupado: true });
        motor.alSuscribir();

        motor.alCambiar();
        avanzar(VENTANA_MS * 5);

        assert.equal(estado.recargas, 0);

        estado.ocupado = false;
        avanzar(VENTANA_MS);

        assert.equal(estado.recargas, 1);
    });

    it('oculta no recarga; al volver a verse recarga una vez', () => {
        const { motor, estado, avanzar } = armar({ visible: false });
        motor.alSuscribir();

        motor.alCambiar();
        avanzar(RESPALDO_CONECTADO_MS * 2);

        assert.equal(estado.recargas, 0);
        assert.equal(motor.estado().respaldoMs, null, 'oculta no deja sondeos vivos');

        estado.visible = true;
        motor.alCambiarVisibilidad();

        assert.equal(estado.recargas, 1);
    });

    it('la primera suscripción no recarga; cada reconexión recarga una vez', () => {
        const { motor, estado } = armar();

        motor.alSuscribir();
        assert.equal(estado.recargas, 0, 'la página recién la dibujó el servidor');

        motor.alCambiarConexion('unavailable');
        motor.alCambiarConexion('connecting');
        motor.alCambiarConexion('connected');
        assert.equal(estado.recargas, 0, 'conectado no basta: se espera la re-suscripción');

        motor.alSuscribir();
        assert.equal(estado.recargas, 1);
    });

    it('conectado, la red de seguridad es una recarga cada 5 minutos', () => {
        const { motor, estado, avanzar } = armar();
        motor.alSuscribir();

        assert.equal(motor.estado().respaldoMs, RESPALDO_CONECTADO_MS);

        avanzar(RESPALDO_CONECTADO_MS - 1);
        assert.equal(estado.recargas, 0);

        avanzar(1);
        assert.equal(estado.recargas, 1);
    });

    it('sin socket vuelve al refresco de 30 segundos de siempre', () => {
        const { motor, estado, avanzar } = armar();
        motor.alSuscribir();

        motor.alCambiarConexion('unavailable');
        assert.equal(motor.estado().respaldoMs, RESPALDO_SIN_CONEXION_MS);

        avanzar(RESPALDO_SIN_CONEXION_MS * 3);
        assert.equal(estado.recargas, 3);
    });

    it('sin Echo o con la firma del canal negada, también 30 segundos', () => {
        const { motor, estado, avanzar } = armar();

        motor.sinTiempoReal();
        avanzar(RESPALDO_SIN_CONEXION_MS);

        assert.equal(motor.estado().enVivo, false);
        assert.equal(estado.recargas, 1);
    });

    it('antes de suscribirse rige el respaldo de 30 segundos: un socket que nunca conecta no deja la tabla quieta', () => {
        const { motor } = armar();

        assert.equal(motor.estado().respaldoMs, RESPALDO_SIN_CONEXION_MS);
    });

    it('detener no deja temporizadores vivos', () => {
        const { motor, avanzar, vivos, estado } = armar({ ocupado: true });
        motor.alSuscribir();
        motor.alCambiar();
        motor.alCambiar();

        motor.detener();

        assert.equal(vivos(), 0);

        estado.ocupado = false;
        avanzar(RESPALDO_CONECTADO_MS * 2);
        assert.equal(estado.recargas, 0);
    });
    it('avisa el modo vigente sólo cuando cambia: respaldo, en vivo, respaldo, en vivo, pausa', () => {
        const { motor, estado } = armar();

        motor.alSuscribir();
        motor.alCambiar();
        motor.alCambiarConexion('unavailable');
        motor.alCambiarConexion('connecting');
        motor.alSuscribir();
        estado.visible = false;
        motor.alCambiarVisibilidad();

        assert.deepEqual(estado.modos, ['respaldo', 'en-vivo', 'respaldo', 'en-vivo', 'pausa']);
    });
});
```

Verificación:
bash "$S/verificar.sh" incidentes-en-tiempo-real 2 --rojo 'node --test tests/js/incidentes-en-vivo.test.js'
bash "$S/verificar.sh" incidentes-en-tiempo-real 2 'node --test tests/js/incidentes-en-vivo.test.js tests/js/mapa-coalescencia.test.js tests/js/entrypoints-vite.test.js tests/js/sin-alpine-aparte.test.js'
bash "$S/verificar.sh" incidentes-en-tiempo-real 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EntradasDeViteTest.php tests/Feature/Panel/IncidentesEnTiempoRealTest.php'
bash "$S/verificar.sh" incidentes-en-tiempo-real 2 './vendor/bin/phpstan analyse --memory-limit=2G app/Providers/Filament/AdminPanelProvider.php'

Commit: `feat(panel): motor de la lista de incidentes en vivo, con ráfagas agrupadas y respaldo sin socket`

## Tarea 3

**El pie de la lista monta el motor, y el E2E que lo prueba de punta a punta.**

Archivos: `resources/views/filament/incidentes/lista-en-vivo.blade.php` (nuevo), `app/Filament/Resources/Incidentes/Pages/ListIncidentes.php`, `tests/Feature/Panel/PieDeLaListaEnVivoTest.php` (nuevo), `e2e/tests/interruptor.ts` (nuevo), `e2e/tests/panel-incidentes-en-vivo.spec.ts` (nuevo), `CHANGELOG.md`.

1. Vista nueva `resources/views/filament/incidentes/lista-en-vivo.blade.php`:

```blade
{{--
    La lista de incidentes en tiempo real (`incidentes-en-tiempo-real`).

    No dibuja nada: es el componente de Alpine que recarga la tabla cuando
    Reverb avisa (`resources/js/incidentes-en-vivo.js`). `wire:ignore` para
    que los refrescos de la tabla no lo vuelvan a montar: se monta una vez por
    visita a la lista y se desmonta al salir. Las opciones son constantes
    (canal y evento): ningún dato de un incidente viaja por acá.
--}}
<div
    hidden
    wire:ignore
    data-incidentes-en-vivo
    x-data="incidentesEnVivo(@js($opciones))"
></div>
```

`hidden` porque no dibuja nada: no hay foco, contraste ni área táctil en juego. El lector de pantalla ya anuncia el cambio de cantidad: la región `aria-live="polite"` de Filament (`index.blade.php`, «N resultados») lo dice cuando cambia el total.

2. `ListIncidentes.php` (diff exacto contra la rama de rendimiento):

```diff
--- a/app/Filament/Resources/Incidentes/Pages/ListIncidentes.php
+++ b/app/Filament/Resources/Incidentes/Pages/ListIncidentes.php
@@ -7,10 +7,12 @@
 use App\Enums\EstadoIncidente;
 use App\Filament\Resources\Incidentes\IncidenteResource;
 use App\Models\Incidente;
+use App\Support\ListaDeIncidentesEnVivo;
 use Filament\Actions\CreateAction;
 use Filament\Resources\Pages\ListRecords;
 use Filament\Schemas\Components\Tabs\Tab;
 use Filament\Tables\Table;
+use Illuminate\Contracts\View\View;
 use Illuminate\Database\Eloquent\Builder;
 
 class ListIncidentes extends ListRecords
@@ -30,6 +32,23 @@
      */
     private ?array $conteoDeEstaPeticion = null;
 
+    /**
+     * Con `incidentes-en-tiempo-real` encendido, el componente que recarga la
+     * tabla cuando Reverb avisa (`resources/js/incidentes-en-vivo.js`). Va en
+     * el pie y no en un render hook global: tiene que estar DENTRO de este
+     * componente para usar su `$wire`, y sólo en esta pantalla.
+     */
+    public function getFooter(): ?View
+    {
+        if (! ListaDeIncidentesEnVivo::activa()) {
+            return null;
+        }
+
+        return view('filament.incidentes.lista-en-vivo', [
+            'opciones' => ListaDeIncidentesEnVivo::opcionesDelCliente(),
+        ]);
+    }
+
     protected function getHeaderActions(): array
     {
         return [
```

La firma es la de `Filament\Pages\Page::getFooter(): ?View` (`vendor/filament/filament/src/Pages/Page.php:437`). La página la dibuja dentro de su componente (`vendor/filament/filament/resources/views/components/page/index.blade.php:133-134`).

3. `e2e/tests/interruptor.ts` (nuevo, completo; mismo mecanismo que `mapasDelPanel.ts`):

```ts
import { test } from '@playwright/test';

import { enLaAplicacion } from './tinker';

/**
 * Enciende un interruptor de Pennant mientras corre la spec y lo deja como estaba.
 *
 * Mismo mecanismo que `conMapasDelPanel()` (`mapasDelPanel.ts`), para cualquier
 * interruptor declarado: fila con su valor, o sin fila (vuelve a lo que diga
 * config/features.php). `workers: 1` en playwright.config.ts: ninguna otra spec
 * corre en paralelo mientras está encendido.
 */
export function conInterruptorEncendido(nombre: string): void {
  if (!/^[a-z0-9-]+$/.test(nombre)) {
    throw new Error(`Nombre de interruptor inválido: ${nombre}`);
  }

  let previo: string | null | undefined;

  test.beforeAll(() => {
    const salida = enLaAplicacion(
      [
        `$previo = DB::table("features")->where("name", "${nombre}")->where("scope", "__laravel_null")->value("value");`,
        `Laravel\\Pennant\\Feature::activate("${nombre}");`,
        'echo "@@JSON@@".json_encode(["previo" => $previo]);',
      ].join(' '),
    );
    previo = (JSON.parse(salida.split('@@JSON@@')[1] ?? '{}') as { previo?: string | null }).previo ?? null;
  });

  test.afterAll(() => {
    if (previo === undefined) {
      return;
    }

    enLaAplicacion(
      [
        `$previo = ${JSON.stringify(previo)};`,
        `if ($previo === null) { Laravel\\Pennant\\Feature::purge("${nombre}"); } else { DB::table("features")->updateOrInsert(["name" => "${nombre}", "scope" => "__laravel_null"], ["value" => $previo, "updated_at" => now()]); Laravel\\Pennant\\Feature::flushCache(); }`,
        'echo "ok";',
      ].join(' '),
    );
  });
}
```

4. `CHANGELOG.md`: sumar a «Candados:» `tests/Feature/Panel/PieDeLaListaEnVivoTest.php` y `e2e/tests/panel-incidentes-en-vivo.spec.ts`.

Test de aceptación Pest (nuevo, `tests/Feature/Panel/PieDeLaListaEnVivoTest.php`, completo):

```php
<?php

declare(strict_types=1);

use App\Filament\Resources\Incidentes\Pages\ListIncidentes;
use App\Models\Incidente;
use App\Support\ListaDeIncidentesEnVivo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Laravel\Pennant\Feature;
use Livewire\Livewire;

uses(RefreshDatabase::class);

/*
 * El pie de la lista de incidentes monta, con `incidentes-en-tiempo-real`
 * encendido, el componente de Alpine que recarga la tabla cuando Reverb avisa
 * (`resources/js/incidentes-en-vivo.js`). Tiene que estar DENTRO del componente
 * de la página (usa su `$wire`), con `wire:ignore` (los refrescos no lo vuelven
 * a montar) y sin ningún dato de un incidente.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    $this->operador = usuarioConRol(Roles::OPERADOR);
});

it('apagado, la lista no monta el componente', function () {
    expect(Livewire::actingAs($this->operador)->test(ListIncidentes::class)->html())
        ->not->toContain('data-incidentes-en-vivo');
});

it('encendido, el pie monta el componente en cada pestaña del embudo', function (string $pestana) {
    Feature::activate(ListaDeIncidentesEnVivo::INTERRUPTOR);

    $html = Livewire::actingAs($this->operador)
        ->test(ListIncidentes::class, ['activeTab' => $pestana])
        ->html();

    expect($html)->toContain('data-incidentes-en-vivo')
        ->and($html)->toContain('x-data="incidentesEnVivo(')
        ->and($html)->toContain('wire:ignore');
})->with(['todos', 'sin_confirmar', 'pendientes', 'en_curso', 'cerrados']);

it('le pasa el canal y el evento del aviso del muro, y no usa los oyentes de Livewire sobre `central`', function () {
    Feature::activate(ListaDeIncidentesEnVivo::INTERRUPTOR);

    $html = Livewire::actingAs($this->operador)->test(ListIncidentes::class)->html();

    expect($html)->toContain(ListaDeIncidentesEnVivo::CANAL)
        ->and($html)->toContain(ListaDeIncidentesEnVivo::EVENTO)
        // `echo-private:central` sería una petición por evento, y por el canal
        // que trae la dirección y la descripción.
        ->and($html)->not->toContain('echo-private:central');
});

it('encendido, la página completa abre con el componente y sin el sondeo', function () {
    Feature::activate(ListaDeIncidentesEnVivo::INTERRUPTOR);

    $this->actingAs($this->operador)
        ->withSession(['auth.two_factor_verified' => true])
        ->get('/admin/incidentes')
        ->assertOk()
        ->assertSee('data-incidentes-en-vivo', false)
        ->assertDontSee('wire:poll.30s', false);
});

it('el pie no lleva datos de ningún incidente', function () {
    Feature::activate(ListaDeIncidentesEnVivo::INTERRUPTOR);
    $incidente = Incidente::factory()->create(['direccion' => 'Los Aromos 1234, sector norte']);

    $pie = (string) Livewire::actingAs($this->operador)
        ->test(ListIncidentes::class)
        ->instance()
        ->getFooter()
        ?->render();

    expect($pie)->toContain('data-incidentes-en-vivo')
        ->and($pie)->not->toContain('Los Aromos')
        ->and($pie)->not->toContain((string) $incidente->folio);
});
```

Test de aceptación Playwright (nuevo, `e2e/tests/panel-incidentes-en-vivo.spec.ts`; corre en la Tarea final con `seg-e2e.sh`). Usa `crearIncidenteDePrueba`/`crearIncidentesDePrueba`/`borrarIncidentesDePrueba` de `e2e/tests/sala-datos.ts:39,61,66` (emiten `IncidenteCreado` por tinker, que por `AvisarAlMuro` avisa a `central.muro`), el usuario `supervisor@seguridad.test` del `auth.setup.ts` y el selector de modal de `panel-modales.spec.ts:48`:

```ts
import { test, expect, type Locator, type Page } from '@playwright/test';

import { conInterruptorEncendido } from './interruptor';
import { borrarIncidentesDePrueba, crearIncidenteDePrueba, crearIncidentesDePrueba } from './sala-datos';

/**
 * La lista de incidentes del panel en tiempo real (`incidentes-en-tiempo-real`).
 *
 * Decisión del dueño (19-nov-2026): «la pantalla de incidentes tiene que ser en
 * tiempo real, no con recarga». Otra «pestaña» -acá, tinker dentro de la
 * aplicación, que emite `IncidenteCreado` como la denuncia o el panel- crea un
 * aviso, y la lista abierta se pone al día por Reverb sin recargar la página.
 *
 * Los plazos de espera son MÁS CORTOS que el sondeo de 30 s que rige con el
 * interruptor apagado: si la lista se movió a tiempo, se movió por el socket.
 */
conInterruptorEncendido('incidentes-en-tiempo-real');

const PREFIJO = '[e2e:panel-en-vivo]';

/** La ventana de un modal de Filament abierto (ver `panel-modales.spec.ts`). */
const MODAL_ABIERTO = '.fi-modal-open .fi-modal-window';

test.afterAll(() => {
  borrarIncidentesDePrueba(PREFIJO);
});

function contadorPorConfirmar(page: Page): Locator {
  return page.locator('.fi-tabs-item', { hasText: 'Por confirmar' }).locator('.fi-badge');
}

async function leerContador(page: Page): Promise<number> {
  return Number((await contadorPorConfirmar(page).innerText()).trim());
}

/** Abre la lista, espera la suscripción al canal y marca el documento: una recarga completa borraría la marca. */
async function abrirListaEnVivo(page: Page): Promise<void> {
  await page.goto('/admin/incidentes?tab=sin_confirmar');
  await expect(page.locator('[data-incidentes-en-vivo]')).toHaveAttribute('data-modo', 'en-vivo');
  await page.evaluate(() => {
    (window as unknown as { __sinRecargar?: boolean }).__sinRecargar = true;
  });
}

async function noSeRecargo(page: Page): Promise<boolean> {
  return page.evaluate(() => (window as unknown as { __sinRecargar?: boolean }).__sinRecargar === true);
}

test('un aviso nuevo sube el contador y aparece en la lista sin recargar la página', async ({ page }) => {
  await abrirListaEnVivo(page);
  const antes = await leerContador(page);

  const folio = crearIncidenteDePrueba(PREFIJO, 'aviso que llega en vivo');

  await expect(contadorPorConfirmar(page)).toHaveText(String(antes + 1), { timeout: 10_000 });
  expect(await noSeRecargo(page), 'la página se recargó entera').toBe(true);

  // La fila está: se la busca por folio (con decenas de avisos puede caer en otra página).
  await page.getByRole('searchbox', { name: 'Búsqueda', exact: true }).fill(folio);
  await expect(page.locator('table tbody tr', { hasText: folio })).toBeVisible();
});

test('con un modal abierto, el aviso no lo cierra ni borra lo escrito; la lista se pone al día al cerrarlo', async ({ page }) => {
  const existente = crearIncidenteDePrueba(PREFIJO, 'aviso a medio descartar');
  await abrirListaEnVivo(page);

  await page.getByRole('searchbox', { name: 'Búsqueda', exact: true }).fill(existente);
  const fila = page.locator('table tbody tr', { hasText: existente });
  await expect(fila).toBeVisible();

  await fila.getByRole('button', { name: 'Descartar el aviso' }).click();
  const modal = page.locator(MODAL_ABIERTO);
  await expect(modal).toBeVisible();
  await modal.getByLabel('Motivo').fill('texto a medio escribir');

  const antes = await leerContador(page);
  crearIncidenteDePrueba(PREFIJO, 'llega con el modal abierto');

  // Dos ventanas de agrupamiento: tiempo de sobra para que una recarga hubiera pasado.
  await page.waitForTimeout(5_000);
  await expect(modal).toBeVisible();
  await expect(modal.getByLabel('Motivo')).toHaveValue('texto a medio escribir');
  await expect(contadorPorConfirmar(page)).toHaveText(String(antes));

  await page.keyboard.press('Escape');
  await expect(page.locator(MODAL_ABIERTO)).toHaveCount(0);

  // Cerrado el modal, la recarga que quedó esperando sale sola.
  await expect(contadorPorConfirmar(page)).toHaveText(String(antes + 1), { timeout: 10_000 });
  // Y la búsqueda sigue puesta: la recarga no tocó el estado de la tabla.
  await expect(page.getByRole('searchbox', { name: 'Búsqueda', exact: true })).toHaveValue(existente);
  await expect(page).toHaveURL(/tab=sin_confirmar/);
  expect(await noSeRecargo(page), 'la página se recargó entera').toBe(true);
});

test('una ráfaga de avisos llega completa con a lo más dos recargas', async ({ page }) => {
  await abrirListaEnVivo(page);
  const antes = await leerContador(page);

  let recargas = 0;
  page.on('request', (peticion) => {
    if (peticion.method() === 'POST' && /\/livewire[^/]*\/update/.test(peticion.url())) {
      recargas++;
    }
  });

  // Cinco altas en UNA llamada: cinco avisos al muro en menos de un segundo.
  crearIncidentesDePrueba(PREFIJO, 'ráfaga', { cantidad: 5 });

  await expect(contadorPorConfirmar(page)).toHaveText(String(antes + 5), { timeout: 10_000 });
  // La primera en el acto y una al cerrar la ventana, con lo último. Sin el
  // agrupamiento serían cinco recargas de la tabla entera.
  expect(recargas).toBeLessThanOrEqual(2);
  expect(await noSeRecargo(page), 'la página se recargó entera').toBe(true);
});
```

Verificación:
bash "$S/verificar.sh" incidentes-en-tiempo-real 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Panel/PieDeLaListaEnVivoTest.php'
bash "$S/verificar.sh" incidentes-en-tiempo-real 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Panel/PieDeLaListaEnVivoTest.php tests/Feature/Panel/IncidentesEnTiempoRealTest.php tests/Feature/ListaDeIncidentesSeRefrescaSolaTest.php tests/Feature/PestanasDeIncidentesEnUnaConsultaTest.php tests/Feature/SinLazyLoadingTest.php tests/Feature/TriajeEnLoteTest.php tests/Feature/ConfirmarElAvisoTest.php'
bash "$S/verificar.sh" incidentes-en-tiempo-real 3 './vendor/bin/phpstan analyse --memory-limit=2G app/Filament/Resources/Incidentes/Pages/ListIncidentes.php'

Commit: `feat(panel): la lista de incidentes se pone al día por Reverb sin recargar la página`

## Tarea final

Cada comando con bash "$S/verificar.sh" incidentes-en-tiempo-real final '<cmd>':

bash "$S/verificar.sh" incidentes-en-tiempo-real final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" incidentes-en-tiempo-real final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" incidentes-en-tiempo-real final 'npm run test:js'
bash "$S/verificar.sh" incidentes-en-tiempo-real final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" incidentes-en-tiempo-real final 'npx tsc --noEmit'
bash "$S/verificar.sh" incidentes-en-tiempo-real final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" incidentes-en-tiempo-real final './vendor/bin/pint --test'
bash "$S/verificar.sh" incidentes-en-tiempo-real final 'red-team-fuzzer .'
bash "$S/verificar.sh" incidentes-en-tiempo-real final 'universal-pattern-detector --with-semgrep .'
bash "$S/verificar.sh" incidentes-en-tiempo-real final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" preparar'
bash "$S/verificar.sh" incidentes-en-tiempo-real final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" probar tests/panel-incidentes-en-vivo.spec.ts tests/panel-modales.spec.ts tests/panel-spa.spec.ts'
bash "$S/verificar.sh" incidentes-en-tiempo-real final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" bajar'

## Fuera de alcance

- **Encender el interruptor en producción.** Nace apagado. Encenderlo (`php artisan feature incidentes-en-tiempo-real encendida`) es decisión de César, después del E2E en verde y de mirarlo en la central.
- **Aviso en la ficha abierta («este incidente cambió») y bloqueo optimista al guardar `EditIncidente`.** Ver la razón en el Diagnóstico. Si se quiere, va en un plan propio: comparar `updated_at` al guardar y detener con aviso, sin perder el formulario.
- **Indicador visible «En vivo / sin conexión» en la lista.** Hoy degrada en silencio al sondeo de 30 s (nunca peor que antes). Mostrarlo es una decisión de interfaz con su propio trabajo de accesibilidad (texto, contraste en claro y oscuro, región viva).
- **Excluir al emisor de su propio evento** (`toOthers()` / `X-Socket-ID`). Hoy quien confirma recibe su propio aviso y hace una recarga extra dentro de la ventana de 2 s. Es inocuo, y cambiarlo toca los cinco emisores de eventos de incidente.
- **El escritorio (`ResumenOperativo`), el tablero (`Despacho`) y el mapa del panel** siguen con sus oyentes `echo-private:central` (una petición por evento). Pasarlos al aviso del muro con antirrebote es otra tarea.
- **Achicar el HTML de cada refresco** (acciones en línea → menú «Más», menos filas por página): sigue como decisión de César del plan de rendimiento.
- Sumar el interruptor a `InterruptoresAdministrables` (encenderlo desde el panel): hoy se opera por `php artisan feature`, como `mapas-del-panel`.

PLAN_LISTO
