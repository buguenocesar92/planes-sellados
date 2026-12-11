# Plan

Pulido de uso detectado en la prueba de terreno y en las pruebas de navegador del 18-nov-2026: la franja «Patrullas en turno» de la sala dice quiénes van en cada móvil; en `/denuncia` (React y sin JavaScript) un envío rechazado lleva el foco y la pantalla al primer campo con error, con un resumen de errores; y en el diálogo de emergencia la tecla Enter hace lo que la persona espera. Son ajustes: ninguna pantalla se rediseña, no hay migraciones ni variables nuevas.

## Diagnóstico

Todo lo de abajo se comprobó leyendo el código de la rama `feature/claude-pulido-sala-y-denuncia-20261118` (HEAD `63c21b78`) y, donde dice «prototipo», ejecutando los tests de este plan contra una copia del árbol fuera del repo. No se usó navegador: el stack de `seg-e2e.sh` (puerto 8097) estaba ocupado por otro carril.

**1. La sala no ve la tripulación de las patrullas.**

- `resources/js/consola/components/sala/PatrullasEnTurno.tsx:10-12` lo dice: «Muestra sólo lo que trae `PatrullaDeSalaData`: el MÓVIL, nunca quién lo conduce. La tripulación no está en ese dato a propósito (viaja también al muro)». La ficha de cada móvil (`:96-105`) pinta código, tipo, estado, incidente que atiende y antigüedad de la posición.
- `app/Data/Consola/Sala/PatrullaDeSalaData.php:14-39` no tiene ningún nombre, y eso debe seguir así: esa Data viaja al televisor de la central (`app/Data/Consola/Muro/MuroData.php:46`, `patrullas: $sala->patrullas`) y por Reverb a dos canales (`app/Events/TurnoActualizado.php:50-51`, `central` y `central.muro`; el payload se arma en `:82`).
- La sala YA ve nombres de funcionarios en otra parte: el selector de patrullas nombra el turno como «móvil · quien conduce» (`app/Support/Despacho/OpcionesDeDespacho.php:150`, `nombreDeTurno()`). Mostrar la tripulación no abre un dato nuevo a un público nuevo.
- La dotación está en `turno_ocupantes` (`app/Models/Turno.php:133`, `ocupantes()`; `app/Models/TurnoOcupante.php`, con `rol` conductor/acompañante) y se fija al abrir el turno (`Turno::abrir()`).
- Ya existe el patrón para «un dato que la sala pide aparte, sin tocar `SalaData`»: `GET /consola/sala/llegadas` (`app/Http/Controllers/Consola/SalaController.php:84`, `routes/consola.php:111`, `config/ziggy.php:113`, `resources/js/consola/sala/useLlegadas.ts`).
- **Qué falta:** una ruta JSON propia de la sala con la dotación por turno (Data class nueva + tipos generados), un hook que la pida y la franja que la pinte. Nada cambia en `PatrullaDeSalaData`, `SalaData`, `MuroData` ni en los eventos.

**2. En `/denuncia` (React) el error de «¿Cuándo ocurrió?» queda fuera de pantalla y nadie recibe el foco.**

- `cuando` es obligatorio sólo en el servidor (`app/Http/Requests/RegistrarDenunciaRequest.php:137`; mensaje «Dinos cuándo ocurrió.» en `:239`). El chequeo local (`resources/js/publico/components/denuncia/Formulario.tsx:174-215`, `validar()`) no lo mira: el vecino se entera recién con la respuesta.
- La lista de campos a los que se lleva el foco es `CAMPOS` (`Formulario.tsx:21`): `tipo_incidente_id, descripcion, rut, telefono, correo, direccion`. No están `cuando`, `ocurrido_el`, `latitud`/`longitud` ni las fotos, y el orden no es el de la pantalla (la dirección va antes que el RUT en el DOM y acá va al final). `enfocarPrimerError()` (`:217-224`) sólo conoce esa lista.
- Para lo que no está en `CAMPOS`, `onError` intenta enfocar el banner general (`:242-248`, `avisoRef.current?.focus()`), pero el banner todavía no existe: `AvisoBanner` devuelve `null` sin mensajes (`AvisoBanner.tsx:9-11`) y `useForm` de Inertia llama a `options.onError` en el mismo tic en que guarda los errores (`node_modules/@inertiajs/react/dist/index.js:831-836`: `clearErrors(); setError(errors); return options.onError?.(errors)`), antes de que React pinte. Resultado: nada recibe el foco y, con `preserveScroll: true` (`:241`), la pantalla se queda abajo, en el botón.
- Además el mensaje de `cuando` se repetía en el banner general como si no tuviera campo (`otrosMensajes`, `:140-148`).
- **Evidencia (prototipo):** de los 14 tests de `Formulario.errores.test.tsx` de este plan, 12 fallan contra el código actual, entre ellos «un rechazo que no es de ningún campo lleva el foco al banner, aunque antes no estuviera dibujado».
- **Qué falta:** validar `cuando`/`ocurrido_el` también en el cliente, llevar el foco DESPUÉS de pintar al primer campo con error en el orden de la pantalla, dejar a la vista su MENSAJE, y un resumen de errores con enlaces.

**3. En el camino sin JavaScript no hay resumen ni foco.**

- `resources/views/denuncia/partials/formulario-sin-javascript.blade.php` pinta cada error bajo su campo en letra de 12 px (`:57`, `text-xs`), sin resumen. Al volver del rechazo la página carga arriba y el vecino busca a mano qué campo se rechazó. El error de `cuando` no tiene `id` ni está asociado a los radios (`:119`).
- Sin JavaScript no se puede mover el foco con un guion; `autofocus` en el primer campo con error sí lo hace (el navegador lo enfoca y lo deja a la vista al cargar).

**4. En el diálogo de emergencia, Enter no hace nada.**

- `resources/js/publico/components/denuncia/Emergencia.tsx`: los campos del diálogo (`:379` dirección, `:401` teléfono) no están dentro de un `<form>` y los botones son `type="button"` (`:413`, `:420`). `alTeclear()` (`:97-134`) sólo atiende Esc y Tab. El diálogo es hermano del formulario grande, no hijo (`resources/js/publico/pages/Denuncia.tsx:42-43`), así que tampoco hay un formulario ancestro. Hoy Enter (o «Ir» del teclado del teléfono) en la dirección no envía ni mueve nada, y el teclado en pantalla tapa el botón.
- La regla del propio archivo (`:8-9`): «No se pide la ubicación hasta que la persona pulsa «Enviar aviso de emergencia»» (Ley 21.719). El comportamiento que se define la respeta: en el paso de la DIRECCIÓN Enter envía lo escrito (no hay ubicación de por medio); en el paso de CONFIRMACIÓN Enter no pide la ubicación, deja el foco en el botón.
- El formulario Blade de emergencia (`resources/views/denuncia/emergencia.blade.php`) ya es un `<form>` con botón de envío: Enter funciona y no se toca.

**Gotcha de herramienta comprobado en el prototipo:** `php artisan typescript:transform` NO reescribe `generated.d.ts` si `resources/js/consola/types/typescript-transformer-manifest.json` (ignorado por git) ya guarda la huella del contenido nuevo. Eso pasa cuando antes corrió `TiposGeneradosAlDiaTest` (regenera, compara y restaura el archivo, pero deja el manifiesto). Hay que borrar ese manifiesto antes de regenerar (Tarea 1).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son una ruta JSON con su Data class, un hook que repite el de `useLlegadas`, una lista ordenada de campos y un `<form>`: no hay familia de variantes ni comportamiento intercambiable que justifique un patrón.

## Tarea 1

**La sala puede pedir la tripulación de cada patrulla en turno (`GET /consola/sala/tripulaciones`).**

Archivos:

- Crear `app/Data/Consola/Sala/TripulanteDeSalaData.php` y `app/Data/Consola/Sala/TripulacionDeSalaData.php`.
- Modificar `app/Http/Controllers/Consola/SalaController.php` (método `tripulaciones()`), `routes/consola.php` (una línea, debajo de `sala.llegadas`), `config/ziggy.php` (una línea, debajo de `'consola.sala.llegadas'`).
- Regenerar `resources/js/consola/types/generated.d.ts` (nunca a mano).
- Crear `tests/Feature/Consola/TripulacionesDeLaSalaTest.php`.

Reglas:

- La respuesta es `{"tripulaciones": [{"turno_id": int, "tripulantes": [{"nombre", "rol", "rol_label"}]}]}`, sólo de turnos abiertos (`Turno::query()->abiertos()`), ordenados por id. De cada persona viajan su nombre y su rol a bordo, nada más: ni id, ni correo, ni RUT.
- Quien conduce va primero; después, por id del ocupante. Un ocupante sin usuario cargado se omite.
- Sin N+1: `with(['ocupantes.user:id,name'])`. Tres consultas para toda la sala (turnos, ocupantes, usuarios); el test lo mide comparando un turno contra cuatro.
- Mismo permiso que el resto de la sala: `Gate::authorize('view_any_incidente')`. Hereda `auth`, `mfa` y `throttle:consola` del grupo de `routes/consola.php`.
- **No** se toca `PatrullaDeSalaData`, `SalaData`, `MuroData`, `ArmadorDeSala` ni ningún evento de Reverb: los nombres no viajan al muro ni por websocket. El último test del archivo lo cobra.
- No se registra actividad por cada consulta (la franja pregunta una vez por minuto) y no va detrás de un interruptor: es un ajuste de lo que la sala ya ve en el selector de patrullas.

`app/Data/Consola/Sala/TripulanteDeSalaData.php`:

```php
<?php

declare(strict_types=1);

namespace App\Data\Consola\Sala;

use Spatie\LaravelData\Data;

/** Una persona de la dotación de un móvil con turno abierto: su nombre y su rol a bordo. */
final class TripulanteDeSalaData extends Data
{
    public function __construct(
        public string $nombre,
        /** `conductor` o `acompanante` (`RolOcupante`). */
        public string $rol,
        public string $rol_label,
    ) {}
}
```

`app/Data/Consola/Sala/TripulacionDeSalaData.php` (el `array_values(...)` es por PHPStan nivel 8: sin él el arreglo no es una `list`):

```php
<?php

declare(strict_types=1);

namespace App\Data\Consola\Sala;

use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\TurnoOcupante;
use Spatie\LaravelData\Data;

/**
 * Quiénes van en un móvil con turno abierto, para la franja «Patrullas en
 * turno» de la sala.
 *
 * Va APARTE de `PatrullaDeSalaData` a propósito: esa Data viaja también al
 * muro (`MuroData`) y por Reverb (`central`, `central.muro`), y ninguno de
 * los dos lleva nombres de funcionarios. Esto sólo sale por
 * `GET /consola/sala/tripulaciones`, que pide la sala del operador.
 */
final class TripulacionDeSalaData extends Data
{
    /**
     * @param  list<TripulanteDeSalaData>  $tripulantes
     */
    public function __construct(
        public int $turno_id,
        public array $tripulantes,
    ) {}

    /**
     * Exige `ocupantes.user` ya cargado (`SalaController::tripulaciones()` lo
     * trae con `with()`): acá no se consulta nada por turno.
     */
    public static function fromTurno(Turno $turno): self
    {
        $tripulantes = array_values($turno->ocupantes
            ->filter(fn (TurnoOcupante $ocupante): bool => $ocupante->user !== null)
            // Quien conduce va primero; después, en el orden en que subieron.
            ->sortBy(fn (TurnoOcupante $ocupante): array => [$ocupante->rol === RolOcupante::Conductor ? 0 : 1, $ocupante->id])
            ->map(fn (TurnoOcupante $ocupante): TripulanteDeSalaData => new TripulanteDeSalaData(
                nombre: (string) $ocupante->user?->name,
                rol: $ocupante->rol->value,
                rol_label: $ocupante->rol->label(),
            ))
            ->all());

        return new self(turno_id: (int) $turno->id, tripulantes: $tripulantes);
    }
}
```

`SalaController`, `routes/consola.php` y `config/ziggy.php`:

```diff
--- a/app/Http/Controllers/Consola/SalaController.php
+++ b/app/Http/Controllers/Consola/SalaController.php
@@ -5,9 +5,11 @@
 namespace App\Http\Controllers\Consola;
 
 use App\Data\Consola\Sala\LlegadaData;
+use App\Data\Consola\Sala\TripulacionDeSalaData;
 use App\Enums\EstadoIncidente;
 use App\Http\Controllers\Controller;
 use App\Models\Incidente;
+use App\Models\Turno;
 use App\Models\User;
 use App\Services\Despacho\EstimadorDeLlegada;
 use App\Support\Consola\ArmadorDeFicha;
@@ -110,5 +112,26 @@
 
         return response()->json(['llegadas' => $llegadas]);
     }
+
+    /**
+     * Quiénes van en cada móvil con turno abierto, para la franja «Patrullas
+     * en turno». Aparte de `estado()` a propósito: `SalaData` se recorta para
+     * el muro y `PatrullaDeSalaData` viaja por Reverb, y ninguno lleva
+     * nombres. Tres consultas para toda la sala (turnos, ocupantes, usuarios).
+     */
+    public function tripulaciones(): JsonResponse
+    {
+        Gate::authorize('view_any_incidente');
+
+        $tripulaciones = Turno::query()
+            ->abiertos()
+            ->with(['ocupantes.user:id,name'])
+            ->orderBy('id')
+            ->get()
+            ->map(fn (Turno $turno): TripulacionDeSalaData => TripulacionDeSalaData::fromTurno($turno))
+            ->values();
+
+        return response()->json(['tripulaciones' => $tripulaciones]);
+    }
 }
 
--- a/routes/consola.php
+++ b/routes/consola.php
@@ -109,6 +109,7 @@
         Route::delete('/sala/incidentes/{incidente}/enterado', DeshacerEnteradoDeAlertaController::class)->name('sala.enterado.deshacer');
         // En cuánto llega la patrulla a cada incidente en curso (Task 4b).
         Route::get('/sala/llegadas', [SalaController::class, 'llegadas'])->name('sala.llegadas');
+        Route::get('/sala/tripulaciones', [SalaController::class, 'tripulaciones'])->name('sala.tripulaciones');
         // Capas del mapa (spec 2026-09-23-mapa-de-la-sala-paridad-con-filament).
         Route::get('/sala/mapa/opciones', [MapaDeSalaController::class, 'opciones'])->name('sala.mapa.opciones');
         Route::get('/sala/mapa/recorrido/{turno}', [MapaDeSalaController::class, 'recorrido'])->name('sala.mapa.recorrido');
--- a/config/ziggy.php
+++ b/config/ziggy.php
@@ -111,6 +111,7 @@
         'consola.sala.enterado',
         'consola.sala.enterado.deshacer',
         'consola.sala.llegadas',
+        'consola.sala.tripulaciones',
         'consola.sala.mapa.opciones',
         'consola.sala.mapa.recorrido',
         'consola.sala.mapa.rastros',
```

Regenerar los tipos (el host puede no tener PHP: se corre en la imagen del proyecto; **borrar antes el manifiesto**, ver el Diagnóstico):

```bash
rm -f resources/js/consola/types/typescript-transformer-manifest.json
docker run --rm -u "$(id -u):$(id -g)" -v "$PWD":/app -w /app -e HOME=/tmp -e APP_ENV=testing -e APP_KEY="base64:$(head -c 32 /dev/urandom | base64)" --entrypoint php seguridad-graneros-app artisan typescript:transform
```

`generated.d.ts` debe quedar con estos dos tipos nuevos dentro de `App.Data.Consola.Sala` (los escribe el generador):

```ts
export type TripulacionDeSalaData = {
turno_id: number,
tripulantes: App.Data.Consola.Sala.TripulanteDeSalaData[],
};
export type TripulanteDeSalaData = {
nombre: string,
rol: string,
rol_label: string,
};
```

Test de aceptación, `tests/Feature/Consola/TripulacionesDeLaSalaTest.php` (helpers comprobados: `conSegundoFactorSuperado()` en `tests/Pest.php:329`; factories `Turno`, `TurnoVehiculo`, `TurnoOcupante`, `Vehiculo`, `User`; `EstadoTurno::Cerrado`, `RolOcupante::Conductor|Acompanante`, `Roles::OPERADOR`):

```php
<?php

declare(strict_types=1);

use App\Data\Consola\Muro\MuroData;
use App\Data\Consola\Sala\PatrullaDeSalaData;
use App\Enums\EstadoTurno;
use App\Enums\RolOcupante;
use App\Enums\TipoVehiculo;
use App\Events\TurnoActualizado;
use App\Http\Controllers\Consola\SalaController;
use App\Models\Turno;
use App\Models\TurnoOcupante;
use App\Models\TurnoVehiculo;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Consola\ArmadorDeSala;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

/**
 * `GET /consola/sala/tripulaciones`: quiénes van en cada móvil con turno
 * abierto, para la franja «Patrullas en turno». Los nombres salen SÓLO por
 * acá: ni `PatrullaDeSalaData`, ni el muro, ni Reverb los llevan.
 */
uses(RefreshDatabase::class);

covers(SalaController::class);

beforeEach(function () {
    $this->seed(RolesSeeder::class);
    conSegundoFactorSuperado();
});

function operadorDeTripulaciones(): User
{
    $usuario = User::factory()->create();
    $usuario->assignRole(Roles::OPERADOR);

    return $usuario;
}

/** @param  array<string, RolOcupante>  $dotacion  nombre → rol, en el orden en que suben */
function turnoConDotacion(string $codigo, array $dotacion, EstadoTurno $estado = EstadoTurno::Abierto): Turno
{
    $vehiculo = Vehiculo::factory()->create(['tipo' => TipoVehiculo::Auto, 'codigo' => $codigo]);
    $turno = Turno::factory()->create(['estado' => $estado, 'finalizado_en' => $estado === EstadoTurno::Abierto ? null : now()]);
    TurnoVehiculo::factory()->create(['turno_id' => $turno->id, 'vehiculo_id' => $vehiculo->id, 'desde' => now()->subHour()]);

    foreach ($dotacion as $nombre => $rol) {
        TurnoOcupante::factory()->create([
            'turno_id' => $turno->id,
            'user_id' => User::factory()->create(['name' => $nombre])->id,
            'rol' => $rol,
        ]);
    }

    return $turno;
}

it('da la dotación de cada turno abierto, con quien conduce primero', function () {
    $turno = turnoConDotacion('M-04', [
        'Ana Soto' => RolOcupante::Acompanante,
        'Juan Pérez' => RolOcupante::Conductor,
    ]);

    $respuesta = $this->actingAs(operadorDeTripulaciones())
        ->getJson('/consola/sala/tripulaciones')
        ->assertOk();

    expect($respuesta->json('tripulaciones'))->toBe([
        [
            'turno_id' => $turno->id,
            'tripulantes' => [
                ['nombre' => 'Juan Pérez', 'rol' => 'conductor', 'rol_label' => 'Conductor'],
                ['nombre' => 'Ana Soto', 'rol' => 'acompanante', 'rol_label' => 'Acompañante'],
            ],
        ],
    ]);
});

it('no trae los turnos cerrados', function () {
    turnoConDotacion('M-09', ['Pedro Rojas' => RolOcupante::Conductor], EstadoTurno::Cerrado);

    $respuesta = $this->actingAs(operadorDeTripulaciones())
        ->getJson('/consola/sala/tripulaciones')
        ->assertOk();

    expect($respuesta->json('tripulaciones'))->toBe([]);
});

it('sólo viajan el nombre y el rol: ni correo, ni RUT, ni id de la persona', function () {
    turnoConDotacion('M-04', ['Juan Pérez' => RolOcupante::Conductor]);

    $respuesta = $this->actingAs(operadorDeTripulaciones())
        ->getJson('/consola/sala/tripulaciones')
        ->assertOk();

    expect(array_keys($respuesta->json('tripulaciones.0.tripulantes.0')))->toBe(['nombre', 'rol', 'rol_label'])
        ->and($respuesta->getContent())->not->toContain('@');
});

it('cuesta las mismas consultas con un turno que con cuatro', function () {
    $operador = operadorDeTripulaciones();
    turnoConDotacion('M-01', ['Uno Conductor' => RolOcupante::Conductor, 'Uno Acompañante' => RolOcupante::Acompanante]);

    $contar = function () use ($operador): int {
        DB::flushQueryLog();
        DB::enableQueryLog();
        $this->actingAs($operador)->getJson('/consola/sala/tripulaciones')->assertOk();
        $total = count(DB::getQueryLog());
        DB::disableQueryLog();

        return $total;
    };

    // La primera petición carga permisos y sesión: se descarta para medir sólo la ruta.
    $contar();
    $conUno = $contar();

    turnoConDotacion('M-02', ['Dos Conductor' => RolOcupante::Conductor, 'Dos Acompañante' => RolOcupante::Acompanante]);
    turnoConDotacion('M-03', ['Tres Conductor' => RolOcupante::Conductor]);
    turnoConDotacion('M-04', ['Cuatro Conductor' => RolOcupante::Conductor, 'Cuatro Acompañante' => RolOcupante::Acompanante]);

    expect($contar())->toBe($conUno)->and($conUno)->toBeLessThanOrEqual(6);
});

it('niega el acceso a quien no puede ver incidentes', function () {
    $sinPermiso = User::factory()->create();
    $sinPermiso->givePermissionTo('access_panel_admin');

    $this->actingAs($sinPermiso)
        ->getJson('/consola/sala/tripulaciones')
        ->assertForbidden();
});

it('la ruta de las tripulaciones está en la lista blanca de Ziggy', function () {
    expect(config('ziggy.only'))->toContain('consola.sala.tripulaciones');
});

it('los nombres no viajan en la patrulla de la sala, ni al muro, ni por Reverb', function () {
    $turno = turnoConDotacion('M-04', ['Juan Pérez' => RolOcupante::Conductor]);

    $sala = app(ArmadorDeSala::class)->armar();
    $evento = (new TurnoActualizado($turno->id))->broadcastWith();

    expect(json_encode($sala->patrullas))->not->toContain('Juan Pérez')
        ->and(json_encode(MuroData::desdeLaSala($sala)))->not->toContain('Juan Pérez')
        ->and(json_encode($evento))->not->toContain('Juan Pérez')
        ->and(array_keys(PatrullaDeSalaData::fromTurno($turno->fresh())->toArray()))->not->toContain('tripulantes');
});
```

Verificación:

```bash
bash "$S/verificar.sh" pulido-sala-y-denuncia 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/TripulacionesDeLaSalaTest.php'
bash "$S/verificar.sh" pulido-sala-y-denuncia 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Consola/TripulacionesDeLaSalaTest.php tests/Feature/Consola/TiposGeneradosAlDiaTest.php tests/Feature/Consola/ZiggyListaBlancaTest.php tests/Feature/Consola/PropsDeLaConsolaSonDataTest.php tests/Feature/Consola/LlegadasDeLaSalaTest.php'
bash "$S/verificar.sh" pulido-sala-y-denuncia 1 './vendor/bin/phpstan analyse --memory-limit=2G app/Data/Consola/Sala app/Http/Controllers/Consola/SalaController.php'
```

Commit: `feat(sala): la sala puede pedir la tripulación de cada patrulla en turno`

## Tarea 2

**La franja «Patrullas en turno» muestra quiénes van en cada móvil.**

Archivos:

- Crear `resources/js/consola/sala/useTripulaciones.ts`, `resources/js/consola/sala/useTripulaciones.test.tsx` y `resources/js/consola/components/sala/PatrullasEnTurno.tripulacion.test.tsx`.
- Modificar `resources/js/consola/sala/tipos.ts` (dos alias de los tipos GENERADOS), `resources/js/consola/components/sala/PatrullasEnTurno.tsx` y `resources/js/consola/components/sala/PatrullasEnTurno.test.tsx` (sólo el nombre y el comentario de un caso).

Reglas:

- El hook copia la forma de `useLlegadas.ts`: `useRuta()` guardado en un `ref`, un selector que devuelve una CADENA estable (los `turno_id` abiertos, ordenados y unidos por coma) para no volver a pedir con cada tic o cada posición GPS, `pedir()` de `./api`, y un intervalo de 60 s (por si el primer pedido falló). Sin patrullas no pide nada.
- Devuelve `Record<turno_id, Tripulante[]>`. **Sin entrada** = todavía no se sabe (cargando o falló): la franja no dice nada de la tripulación. **Arreglo vacío** = turno sin dotación registrada: la franja dice «Sin tripulación registrada».
- Los nombres van en una lista (`<ul aria-label="Tripulación de M-04">`), cada persona con su rol en palabras («Juan Pérez · Conductor»). El rol nunca va sólo con color.
- Nada entra al store (`sala/store.ts`) ni a `Patrulla`: el store también alimenta al muro (`salaDesdeMuro.ts`).
- Los tipos son alias de `App.Data.Consola.Sala.*` (generados en la Tarea 1); no se declara ninguna forma a mano.

`resources/js/consola/sala/useTripulaciones.ts`:

```ts
/*
 * Quiénes van en cada móvil con turno abierto, para la franja «Patrullas en
 * turno». Se pide a `GET /consola/sala/tripulaciones` al montar, cuando cambia
 * el CONJUNTO de turnos abiertos (uno se abre o se cierra) y una vez por
 * minuto (por si el primer pedido falló).
 *
 * Va por HTTP y no en el store a propósito: `Patrulla` (`PatrullaDeSalaData`)
 * viaja también al muro y por Reverb, y ninguno lleva nombres de funcionarios.
 */
import { useEffect, useRef, useState } from 'react';
import { useRuta, type FuncionDeRuta } from '@/consola/lib/ruta';
import { pedir } from './api';
import { type EstadoDeSala, useSala } from './store';
import type { Tripulacion, Tripulante } from './tipos';

const INTERVALO_MS = 60_000;

/** Por `turno_id`. Sin entrada = todavía no se sabe; arreglo vacío = turno sin dotación registrada. */
export type TripulacionesPorTurno = Record<number, Tripulante[]>;

const SIN_TRIPULACIONES: TripulacionesPorTurno = {};

// El selector corre en cada cambio del store (tick de 1 s, cada GPS): se
// recuerda el último resultado por referencia, como en `useLlegadas`.
let patrullasVistas: EstadoDeSala['patrullas'] | null = null;
let turnosVistos = '';

function turnosAbiertosDe(estado: EstadoDeSala): string {
    if (estado.patrullas !== patrullasVistas) {
        patrullasVistas = estado.patrullas;
        turnosVistos = Object.values(estado.patrullas)
            .map((patrulla) => patrulla.turno_id)
            .sort((a, b) => a - b)
            .join(',');
    }

    return turnosVistos;
}

export function useTripulaciones(): TripulacionesPorTurno {
    // En un `ref`, no como dependencia: `useRuta()` cambia de identidad en cada
    // visita de Inertia (mismo motivo que en `useLlegadas`).
    const ruta = useRuta();
    const rutaRef = useRef<FuncionDeRuta>(ruta);
    rutaRef.current = ruta;

    const turnosAbiertos = useSala(turnosAbiertosDe);
    const [tripulaciones, setTripulaciones] = useState<TripulacionesPorTurno>(SIN_TRIPULACIONES);

    useEffect(() => {
        if (turnosAbiertos === '') {
            setTripulaciones(SIN_TRIPULACIONES);

            return;
        }

        let cancelado = false;

        const cargar = async () => {
            try {
                const respuesta = await pedir<{ tripulaciones: Tripulacion[] }>(rutaRef.current('consola.sala.tripulaciones'));

                if (cancelado) {
                    return;
                }

                setTripulaciones(Object.fromEntries(respuesta.tripulaciones.map((t) => [t.turno_id, t.tripulantes])));
            } catch {
                // Un error de red no rompe la franja: el móvil se sigue viendo, sin nombres, hasta el próximo intento.
            }
        };

        void cargar();
        const temporizador = setInterval(() => void cargar(), INTERVALO_MS);

        return () => {
            cancelado = true;
            clearInterval(temporizador);
        };
    }, [turnosAbiertos]);

    return tripulaciones;
}
```

`tipos.ts`, `PatrullasEnTurno.tsx` y el caso renombrado de `PatrullasEnTurno.test.tsx` (ese caso sigue pasando: con sólo el store, sin la respuesta de las tripulaciones, la franja no nombra a nadie):

```diff
--- a/resources/js/consola/sala/tipos.ts
+++ b/resources/js/consola/sala/tipos.ts
@@ -25,6 +25,13 @@
  * `capasDelMapa.ts` sólo deben mirar el primero para elegir color e ícono.
  */
 export type Patrulla = App.Data.Consola.Sala.PatrullaDeSalaData;
+
+/*
+ * La dotación de un móvil con turno abierto (`GET /consola/sala/tripulaciones`).
+ * Aparte de `Patrulla` a propósito: esa viaja al muro y por Reverb, sin nombres.
+ */
+export type Tripulacion = App.Data.Consola.Sala.TripulacionDeSalaData;
+export type Tripulante = App.Data.Consola.Sala.TripulanteDeSalaData;
 
 export type Umbrales = {
     panico_min: number;
--- a/resources/js/consola/components/sala/PatrullasEnTurno.tsx
+++ b/resources/js/consola/components/sala/PatrullasEnTurno.tsx
@@ -7,9 +7,10 @@
  * Lee `estado.patrullas` del store, que ya se actualiza con `turno.actualizado`
  * (abrir, cerrar, disponibilidad) y con `vehiculo.posicion`: no pide nada.
  *
- * Muestra sólo lo que trae `PatrullaDeSalaData`: el MÓVIL, nunca quién lo
- * conduce. La tripulación no está en ese dato a propósito (viaja también al
- * muro).
+ * El móvil sale de `PatrullaDeSalaData`, que NO lleva nombres a propósito
+ * (viaja también al muro y por Reverb). Quiénes van en cada móvil llega aparte,
+ * por `useTripulaciones` (`GET /consola/sala/tripulaciones`, sólo la sala): si
+ * ese pedido falla o todavía no vuelve, el móvil se ve igual, sin nombres.
  *
  * Accesibilidad: el estado va con forma + palabra, nunca sólo con color; el
  * botón de plegar mide 44 px en el teléfono; nada anima. La antigüedad se
@@ -19,6 +20,7 @@
 import { useId, useMemo, useState } from 'react';
 import { useSala } from '@/consola/sala/store';
 import type { Patrulla } from '@/consola/sala/tipos';
+import { useTripulaciones } from '@/consola/sala/useTripulaciones';
 
 /** Una forma por estado (`estado_despacho_para_mostrar`): el color nunca va solo. */
 const FORMA_DE_ESTADO: Record<string, string> = {
@@ -60,6 +62,7 @@
     const ahora = useSala((e) => Math.floor(e.ahora / 60_000) * 60_000);
     const [abierta, setAbierta] = useState(true);
     const idLista = useId();
+    const tripulaciones = useTripulaciones();
 
     const lista = useMemo(() => Object.values(patrullas).sort((a, b) => a.codigo.localeCompare(b.codigo, 'es', { numeric: true })), [patrullas]);
 
@@ -91,12 +94,25 @@
                             const forma = p.en_panico ? '⚠' : (FORMA_DE_ESTADO[p.estado_despacho_para_mostrar] ?? '●');
                             const estado = p.en_panico ? 'PÁNICO' : p.estado_label;
                             const atiende = p.incidente_id === null ? null : `Atiende ${incidentes[p.incidente_id]?.folio ?? 'un incidente'}`;
+                            // Sin entrada todavía no se sabe (cargando o falló el pedido): no se afirma nada.
+                            const tripulantes = tripulaciones[p.turno_id];
 
                             return (
                                 <li key={p.turno_id} data-patrulla={p.codigo} className="rounded-consola-sm border border-borde bg-superficie-2 px-2.5 py-1.5 text-sm text-texto">
                                     <p className="font-bold">
                                         {p.codigo} <span className="font-normal text-atenuado">{`· ${p.tipo_label}`}</span>
                                     </p>
+                                    {tripulantes === undefined ? null : tripulantes.length === 0 ? (
+                                        <p className="text-xs text-atenuado">Sin tripulación registrada</p>
+                                    ) : (
+                                        <ul aria-label={`Tripulación de ${p.codigo}`} className="text-xs">
+                                            {tripulantes.map((t, indice) => (
+                                                <li key={`${indice}-${t.nombre}`}>
+                                                    {t.nombre} <span className="text-atenuado">{`· ${t.rol_label}`}</span>
+                                                </li>
+                                            ))}
+                                        </ul>
+                                    )}
                                     <p className={p.en_panico ? 'font-bold' : undefined}>
                                         <span aria-hidden="true">{`${forma} `}</span>
                                         {estado}
--- a/resources/js/consola/components/sala/PatrullasEnTurno.test.tsx
+++ b/resources/js/consola/components/sala/PatrullasEnTurno.test.tsx
@@ -170,7 +170,9 @@
         expect(franja().querySelector('h2')!.textContent).toContain('1');
     });
 
-    it('no muestra a nadie por su nombre: la franja identifica al móvil', () => {
+    // Los nombres llegan aparte (`useTripulaciones`, ver PatrullasEnTurno.tripulacion.test.tsx):
+    // con sólo el store -sin esa respuesta- la franja no afirma nada de la tripulación.
+    it('sin la respuesta de las tripulaciones no nombra a nadie: identifica al móvil', () => {
         despachar({ tipo: 'sala/cargar', sala: sala([], [patrulla({ turno_id: 4, codigo: 'M-04' })]) });
         render(<PatrullasEnTurno />);
 
```

Tests de aceptación. `resources/js/consola/sala/useTripulaciones.test.tsx`:

```tsx
import { act, render, screen } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import type { Patrulla } from '@/consola/sala/tipos';
import { despachar, restablecerParaPruebas } from './store';
import { useTripulaciones } from './useTripulaciones';

const pedirFalso = vi.fn();

vi.mock('./api', () => ({ pedir: (...args: unknown[]) => pedirFalso(...args) }));
// Una sola función para todos los renders, como la real (`useRuta` memoiza contra las props de Ziggy).
const { rutaFalsa } = vi.hoisted(() => ({ rutaFalsa: (nombre: string) => `/${nombre}` }));
vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));

function Sonda() {
    return <pre>{JSON.stringify(useTripulaciones())}</pre>;
}

function patrulla(extra: Partial<Patrulla> & { turno_id: number; codigo: string }): Patrulla {
    return { tipo: 'auto', tipo_label: 'Automóvil', estado_despacho: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', latitud: null, longitud: null, actualizado_en: null, incidente_id: null, en_panico: false, ...extra };
}

const sala = { incidentes: [], umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 }, centro: { lat: 0, lng: 0 }, generado_en: 'x', umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {} };

const juan = { nombre: 'Juan Pérez', rol: 'conductor', rol_label: 'Conductor' };

beforeEach(() => {
    restablecerParaPruebas();
    pedirFalso.mockReset();
    vi.useFakeTimers();
});

afterEach(() => {
    vi.useRealTimers();
});

describe('useTripulaciones', () => {
    it('con una patrulla en turno, pide las tripulaciones y las expone por turno', async () => {
        pedirFalso.mockResolvedValue({ tripulaciones: [{ turno_id: 4, tripulantes: [juan] }] });
        despachar({ tipo: 'sala/cargar', sala: { ...sala, patrullas: [patrulla({ turno_id: 4, codigo: 'M-04' })] } });

        render(<Sonda />);
        await act(async () => { await Promise.resolve(); });

        expect(pedirFalso).toHaveBeenCalledWith('/consola.sala.tripulaciones');
        expect(screen.getByText(JSON.stringify({ 4: [juan] }))).not.toBeNull();
    });

    it('sin patrullas en turno, no pide nada', async () => {
        despachar({ tipo: 'sala/cargar', sala: { ...sala, patrullas: [] } });

        render(<Sonda />);
        await act(async () => { await Promise.resolve(); });

        expect(pedirFalso).not.toHaveBeenCalled();
        expect(screen.getByText('{}')).not.toBeNull();
    });

    it('un turno que se abre vuelve a pedir; un tick del reloj o una posición GPS, no', async () => {
        pedirFalso.mockResolvedValue({ tripulaciones: [] });
        despachar({ tipo: 'sala/cargar', sala: { ...sala, patrullas: [patrulla({ turno_id: 4, codigo: 'M-04' })] } });
        render(<Sonda />);
        await act(async () => { await Promise.resolve(); });
        expect(pedirFalso).toHaveBeenCalledTimes(1);

        act(() => despachar({ tipo: 'tick', ahora: 1 }));
        act(() => despachar({ tipo: 'patrulla/posicion', patrulla: { id: 70, codigo: 'M-04', tipo: 'auto', tipo_label: 'Automóvil', estado: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', turno_id: 4, latitud: -34, longitud: -70, actualizado_en: null } }));
        await act(async () => { await Promise.resolve(); });
        expect(pedirFalso).toHaveBeenCalledTimes(1);

        act(() => despachar({ tipo: 'turno/actualizado', turno: { turno_id: 7, abierto: true, patrulla: patrulla({ turno_id: 7, codigo: 'M-07' }) } }));
        await act(async () => { await Promise.resolve(); });
        expect(pedirFalso).toHaveBeenCalledTimes(2);
    });

    it('vuelve a pedir una vez por minuto', async () => {
        pedirFalso.mockResolvedValue({ tripulaciones: [] });
        despachar({ tipo: 'sala/cargar', sala: { ...sala, patrullas: [patrulla({ turno_id: 4, codigo: 'M-04' })] } });

        render(<Sonda />);
        await act(async () => { await Promise.resolve(); });
        expect(pedirFalso).toHaveBeenCalledTimes(1);

        await act(async () => { vi.advanceTimersByTime(60_000); await Promise.resolve(); });
        expect(pedirFalso).toHaveBeenCalledTimes(2);
    });

    it('si el pedido falla, no rompe ni inventa: queda vacío hasta el próximo intento', async () => {
        pedirFalso.mockRejectedValue(new Error('sin red'));
        despachar({ tipo: 'sala/cargar', sala: { ...sala, patrullas: [patrulla({ turno_id: 4, codigo: 'M-04' })] } });

        render(<Sonda />);
        await act(async () => { await Promise.resolve(); });

        expect(screen.getByText('{}')).not.toBeNull();
    });
});
```

`resources/js/consola/components/sala/PatrullasEnTurno.tripulacion.test.tsx`:

```tsx
/*
 * La franja «Patrullas en turno» dice QUIÉNES van en cada móvil (pulido del
 * 18-nov-2026: en la prueba de terreno la sala veía «M-04» y tenía que abrir
 * el selector de patrullas para saber quién iba).
 *
 * Los nombres llegan por `GET /consola/sala/tripulaciones` (`useTripulaciones`),
 * nunca en `Patrulla`: esa Data viaja también al muro y por Reverb.
 */
import { act, render, within } from '@testing-library/react';
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { despachar, restablecerParaPruebas } from '@/consola/sala/store';
import type { Patrulla, Sala } from '@/consola/sala/tipos';
import { PatrullasEnTurno } from './PatrullasEnTurno';

const pedirFalso = vi.fn();

vi.mock('@/consola/sala/api', () => ({ pedir: (...args: unknown[]) => pedirFalso(...args) }));
const { rutaFalsa } = vi.hoisted(() => ({ rutaFalsa: (nombre: string) => `/${nombre}` }));
vi.mock('@/consola/lib/ruta', () => ({ useRuta: () => rutaFalsa }));

function patrulla(extra: Partial<Patrulla> & { turno_id: number; codigo: string }): Patrulla {
    return { tipo: 'auto', tipo_label: 'Automóvil', estado_despacho: 'disponible', estado_label: 'Disponible', estado_despacho_para_mostrar: 'disponible', latitud: null, longitud: null, actualizado_en: null, incidente_id: null, en_panico: false, ...extra };
}

function sala(patrullas: Patrulla[]): Sala {
    return { incidentes: [], patrullas, umbrales: { panico_min: 2, denuncia_min: 15, sin_atender_min: 10, asignado_min: 5 }, centro: { lat: 0, lng: 0 }, generado_en: 'x', umbrales_carga: { exigida_por_patrulla: 1, saturada_por_patrulla: 2 }, transiciones: {} };
}

const fichaDe = (codigo: string) => document.querySelector<HTMLElement>(`section[data-demo="franja:patrullas"] [data-patrulla="${codigo}"]`) as HTMLElement;

async function montar() {
    render(<PatrullasEnTurno />);
    await act(async () => { await Promise.resolve(); });
}

beforeEach(() => {
    restablecerParaPruebas();
    pedirFalso.mockReset();
});

describe('la tripulación en la franja de patrullas', () => {
    it('cada móvil dice quiénes van, con quien conduce primero y su rol en palabras', async () => {
        pedirFalso.mockResolvedValue({
            tripulaciones: [
                { turno_id: 4, tripulantes: [{ nombre: 'Juan Pérez', rol: 'conductor', rol_label: 'Conductor' }, { nombre: 'Ana Soto', rol: 'acompanante', rol_label: 'Acompañante' }] },
                { turno_id: 7, tripulantes: [{ nombre: 'Pedro Rojas', rol: 'conductor', rol_label: 'Conductor' }] },
            ],
        });
        despachar({ tipo: 'sala/cargar', sala: sala([patrulla({ turno_id: 4, codigo: 'M-04' }), patrulla({ turno_id: 7, codigo: 'M-07' })]) });

        await montar();

        const lista = within(fichaDe('M-04')).getByRole('list', { name: 'Tripulación de M-04' });
        expect(within(lista).getAllByRole('listitem').map((li) => li.textContent)).toEqual(['Juan Pérez · Conductor', 'Ana Soto · Acompañante']);
        expect(fichaDe('M-07').textContent).toContain('Pedro Rojas · Conductor');
        expect(fichaDe('M-07').textContent).not.toContain('Juan Pérez');
        expect(pedirFalso).toHaveBeenCalledWith('/consola.sala.tripulaciones');
    });

    it('un turno sin dotación registrada lo dice con palabras', async () => {
        pedirFalso.mockResolvedValue({ tripulaciones: [{ turno_id: 4, tripulantes: [] }] });
        despachar({ tipo: 'sala/cargar', sala: sala([patrulla({ turno_id: 4, codigo: 'M-04' })]) });

        await montar();

        expect(fichaDe('M-04').textContent).toContain('Sin tripulación registrada');
    });

    it('mientras no llega la respuesta, o si falla, el móvil se ve igual y no se afirma nada de su tripulación', async () => {
        pedirFalso.mockRejectedValue(new Error('sin red'));
        despachar({ tipo: 'sala/cargar', sala: sala([patrulla({ turno_id: 4, codigo: 'M-04' })]) });

        await montar();

        expect(fichaDe('M-04').textContent).toContain('M-04');
        expect(fichaDe('M-04').textContent).toContain('Disponible');
        expect(fichaDe('M-04').textContent).not.toContain('Sin tripulación registrada');
        expect(within(fichaDe('M-04')).queryByRole('list')).toBeNull();
    });

    it('un turno recién abierto pide su tripulación sin recargar la sala', async () => {
        pedirFalso.mockResolvedValue({ tripulaciones: [] });
        await montar();
        expect(pedirFalso).not.toHaveBeenCalled();

        pedirFalso.mockResolvedValue({ tripulaciones: [{ turno_id: 9, tripulantes: [{ nombre: 'Luis Vera', rol: 'conductor', rol_label: 'Conductor' }] }] });
        act(() => despachar({ tipo: 'turno/actualizado', turno: { turno_id: 9, abierto: true, patrulla: patrulla({ turno_id: 9, codigo: 'B-09' }) } }));
        await act(async () => { await Promise.resolve(); });

        expect(fichaDe('B-09').textContent).toContain('Luis Vera · Conductor');
    });
});
```

Verificación:

```bash
bash "$S/verificar.sh" pulido-sala-y-denuncia 2 --rojo 'npx vitest run resources/js/consola/sala/useTripulaciones.test.tsx resources/js/consola/components/sala/PatrullasEnTurno.tripulacion.test.tsx'
bash "$S/verificar.sh" pulido-sala-y-denuncia 2 'npx vitest run resources/js/consola/sala resources/js/consola/components/sala resources/js/consola/pages'
bash "$S/verificar.sh" pulido-sala-y-denuncia 2 'npx tsc --noEmit'
```

Commit: `feat(sala): la franja de patrullas muestra quiénes van en cada móvil`

## Tarea 3

**`/denuncia` en React: al fallar la validación, el foco y la pantalla van al primer campo con error, y hay un resumen de errores.**

Archivos:

- Crear `resources/js/publico/components/denuncia/ResumenDeErrores.tsx` y `resources/js/publico/components/denuncia/Formulario.errores.test.tsx`.
- Modificar `Formulario.tsx`, `CuandoOcurrio.tsx`, `Ubicacion.tsx` y `Formulario.test.tsx` (todos en `resources/js/publico/components/denuncia/`).

Reglas:

- **Lista de campos visibles en el orden del DOM** (`destinos` en `Formulario.tsx`): tipo, descripción, cuándo, fecha, dirección, ubicación (`latitud`/`longitud`), fotos (`fotos` y `fotos.N`), RUT, teléfono, correo. Cada uno con su etiqueta visible, el id del control que recibe el foco y el id de su mensaje.
- **El foco se mueve en un efecto, después de pintar**, nunca dentro de `onError`: un contador `intento` sube en cada envío rechazado (por el chequeo local o por el servidor) y el efecto, al cambiar, lleva el foco al primer campo con error; si no hay ninguno, al banner general (que ahora sí existe en el DOM). Reintentar con el mismo error vuelve a llevar el foco.
- **Lo que se deja a la vista es el MENSAJE** (`scrollIntoView({ block: 'center' })` sobre el `<p>` del error; si no existe, sobre el control): el selector de tipo puede ser más alto que la pantalla del teléfono. El foco se da con `focus({ preventScroll: true })` para que haya un solo desplazamiento. Con `prefers-reduced-motion: reduce` el desplazamiento es `behavior: 'auto'`; si no, `'smooth'`. `scrollIntoView` y `matchMedia` se llaman con guarda (jsdom no los trae).
- **Chequeo local de `cuando`**: sin elegir → `cuando: 'Dinos cuándo ocurrió.'`; «Otro día» sin fecha → `ocurrido_el: 'Indica el día.'`. Los mismos textos que `RegistrarDenunciaRequest::messages()`. No se agrega ningún otro chequeo local.
- `cuando` y `ocurrido_el` dejan de ir al banner general: tienen campo visible (`CLAVES_CON_CAMPO_VISIBLE`).
- **`ResumenDeErrores`**: `<section aria-labelledby>` con un `<h2>` («Hay 1 dato por revisar» / «Hay N datos por revisar») y una lista de enlaces «Etiqueta: mensaje» (`href="#id-del-control"`, `min-h-11`, subrayados) en el orden de la pantalla; activarlos lleva el foco al campo. Va arriba del formulario, debajo del banner general. **No** es región viva ni `role="alert"`: cada error ya se anuncia junto a su campo.
- `CuandoOcurrio` acepta un `id` opcional (si no llega usa su `useId()` de siempre); el grupo de radios lleva ese `id`, `tabIndex={-1}`, `aria-required="true"` y el mismo anillo de foco que `TipoDeHecho`. `Ubicacion` acepta un `id` opcional: el botón queda `${id}-boton` y su error `${id}-error`, asociado con `aria-describedby`.
- Los `refs` por campo de `Formulario.tsx` se eliminan (el foco va por id). `TipoDeHecho.tsx` no se toca: su prop `refDelGrupo` es opcional y simplemente deja de pasarse.
- En `Formulario.test.tsx` sólo cambia el ayudante `completarConDatosValidos()`: ahora también elige «Está pasando ahora», porque el chequeo local exige `cuando`. Sin ese cambio fallan tres casos existentes (comprobado en el prototipo); ningún otro test del repo cambia.

`resources/js/publico/components/denuncia/ResumenDeErrores.tsx`:

```tsx
import { useId } from 'react';

export type ErrorDelResumen = {
    /** El id del control al que lleva el enlace. */
    idControl: string;
    /** Cómo se llama el campo en pantalla. */
    etiqueta: string;
    mensaje: string;
};

/**
 * Resumen de los datos por revisar, arriba del formulario.
 *
 * El foco va al PRIMER campo con error (lo hace `Formulario`), no acá: este
 * bloque es la lista para quien quiere ver todo lo que falta y saltar a cada
 * campo. No es una región viva: cada error ya se anuncia junto a su campo
 * (`role="alert"`), y anunciarlo dos veces es ruido para el lector de pantalla.
 */
export function ResumenDeErrores({ errores, onIr }: { errores: ErrorDelResumen[]; onIr: (idControl: string) => void }) {
    const idTitulo = useId();

    if (errores.length === 0) {
        return null;
    }

    return (
        <section aria-labelledby={idTitulo} data-resumen-de-errores className="rounded-xl border border-[var(--sp-err)] bg-[var(--sp-sup)] p-4 shadow-sm">
            <h2 id={idTitulo} className="font-semibold text-[var(--sp-tinta)]">
                {errores.length === 1 ? 'Hay 1 dato por revisar' : `Hay ${errores.length} datos por revisar`}
            </h2>
            <ul className="mt-1 flex flex-col">
                {errores.map((error) => (
                    <li key={error.idControl}>
                        <a
                            href={`#${error.idControl}`}
                            onClick={(evento) => {
                                evento.preventDefault();
                                onIr(error.idControl);
                            }}
                            className="inline-flex min-h-11 items-center rounded text-sm font-medium text-[var(--sp-err)] underline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)]"
                        >
                            {`${error.etiqueta}: ${error.mensaje}`}
                        </a>
                    </li>
                ))}
            </ul>
        </section>
    );
}
```

Cambios de referencia (comprobados en el prototipo con Vitest y `tsc --noEmit`):

```diff
--- a/resources/js/publico/components/denuncia/Formulario.tsx
+++ b/resources/js/publico/components/denuncia/Formulario.tsx
@@ -10,6 +10,7 @@
 import { FotosDelHecho } from './FotosDelHecho';
 import { Spinner } from './iconos';
 import { MapaConPin, type Pin } from './MapaConPin';
+import { ResumenDeErrores, type ErrorDelResumen } from './ResumenDeErrores';
 import { TipoDeHecho } from './TipoDeHecho';
 import { Ubicacion, type GeoFase, type UbicacionRegistrada } from './Ubicacion';
 
@@ -20,6 +21,23 @@
 /** Los nombres son los del servidor (RegistrarDenunciaRequest): una sola fuente de verdad. */
 const CAMPOS = ['tipo_incidente_id', 'descripcion', 'rut', 'telefono', 'correo', 'direccion'] as const;
 type CampoNombre = (typeof CAMPOS)[number];
+
+/**
+ * Un campo VISIBLE que puede traer error, del cliente o del servidor: a qué
+ * control se le lleva el foco y dónde está escrito su mensaje.
+ */
+type Destino = {
+    /** Las claves de error que caen en este campo. */
+    claves: readonly string[];
+    etiqueta: string;
+    idControl: string;
+    idError: string;
+};
+
+/** Con movimiento reducido el desplazamiento es inmediato (Decreto N.º 1/2015, WCAG 2.3.3). */
+function comportamientoDelDesplazamiento(): ScrollBehavior {
+    return typeof window.matchMedia === 'function' && window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 'auto' : 'smooth';
+}
 // «latitud»/«longitud» no tienen un control propio en CAMPOS -viven en el
 // bloque de Ubicacion, no en un input de texto con su propio ref-, pero el
 // servidor sí puede rechazarlas (bbox fuera de la comuna) y ese error
@@ -43,6 +61,9 @@
 }
 
 const esDeLasFotos = (campo: string): boolean => campo === 'fotos' || /^fotos\.\d+$/.test(campo);
+
+/** Las claves de error que tienen un campo visible donde mostrarse: lo demás va al banner general. */
+const CLAVES_CON_CAMPO_VISIBLE: ReadonlySet<string> = new Set([...CAMPOS, 'cuando', 'ocurrido_el', 'latitud', 'longitud']);
 
 export function Formulario({
     formulario,
@@ -141,21 +162,84 @@
         () => [
             ...(avisoDelServidor ? [avisoDelServidor] : []),
             ...Object.entries(errors)
-                .filter(([campo]) => !(CAMPOS as readonly string[]).includes(campo) && campo !== 'latitud' && campo !== 'longitud' && !esDeLasFotos(campo))
+                .filter(([campo]) => !CLAVES_CON_CAMPO_VISIBLE.has(campo) && !esDeLasFotos(campo))
                 .map(([, mensaje]) => mensaje),
         ],
         [errors, avisoDelServidor],
     );
 
-    const refs = useRef<Record<CampoNombre, HTMLElement | null>>({
-        tipo_incidente_id: null,
-        descripcion: null,
-        rut: null,
-        telefono: null,
-        correo: null,
-        direccion: null,
+    const avisoRef = useRef<HTMLDivElement | null>(null);
+
+    /*
+     * Los campos visibles EN EL ORDEN DEL DOM: el primero con error es el
+     * primero que el vecino encuentra al leer. Antes el orden era otro (la
+     * dirección iba al final) y «¿Cuándo ocurrió?», la fecha, la ubicación y
+     * las fotos no estaban: su error quedaba fuera de pantalla y nadie
+     * recibía el foco (prueba en terreno del 18-nov-2026).
+     */
+    const destinos: Destino[] = [
+        { claves: ['tipo_incidente_id'], etiqueta: '¿Qué está pasando?', idControl: campoId('tipo'), idError: `${campoId('tipo')}-error` },
+        { claves: ['descripcion'], etiqueta: 'Cuéntanos qué viste', idControl: campoId('desc'), idError: campoId('desc-error') },
+        { claves: ['cuando'], etiqueta: '¿Cuándo ocurrió?', idControl: campoId('cuando'), idError: `${campoId('cuando')}-error` },
+        { claves: ['ocurrido_el'], etiqueta: '¿Qué día?', idControl: `${campoId('cuando')}-fecha`, idError: `${campoId('cuando')}-fecha-error` },
+        { claves: ['direccion'], etiqueta: 'Dirección o referencia', idControl: campoId('dir'), idError: campoId('dir-error') },
+        { claves: ['latitud', 'longitud'], etiqueta: 'Ubicación', idControl: `${campoId('ubicacion')}-boton`, idError: `${campoId('ubicacion')}-error` },
+        { claves: ['fotos'], etiqueta: 'Fotos del hecho', idControl: campoId('fotos'), idError: `${campoId('fotos')}-error` },
+        { claves: ['rut'], etiqueta: 'Tu RUT', idControl: campoId('rut'), idError: campoId('rut-error') },
+        { claves: ['telefono'], etiqueta: 'Tu teléfono', idControl: campoId('tel'), idError: campoId('tel-error') },
+        { claves: ['correo'], etiqueta: 'Tu correo', idControl: campoId('correo'), idError: campoId('correo-error') },
+    ];
+
+    /** El mensaje de un campo visible, o `undefined` si no tiene error. Las fotos llegan como `fotos` o `fotos.N`. */
+    function mensajeDe(destino: Destino): string | undefined {
+        const todos = errores as Record<string, string | undefined>;
+
+        return destino.claves[0] === 'fotos' ? errorDeLasFotos(todos) : destino.claves.map((clave) => todos[clave]).find(Boolean);
+    }
+
+    const erroresDeCampos: ErrorDelResumen[] = destinos.flatMap((destino) => {
+        const mensaje = mensajeDe(destino);
+
+        return mensaje ? [{ idControl: destino.idControl, etiqueta: destino.etiqueta, mensaje }] : [];
     });
-    const avisoRef = useRef<HTMLDivElement | null>(null);
+
+    /**
+     * Lleva el foco al control y deja SU MENSAJE a la vista: en un teléfono el
+     * control puede ser más alto que la pantalla (el selector de tipo) y lo que
+     * el vecino necesita leer es por qué no avanzó.
+     */
+    function irAlCampo(idControl: string) {
+        const control = document.getElementById(idControl);
+        const destino = destinos.find((d) => d.idControl === idControl);
+        const mensaje = destino ? document.getElementById(destino.idError) : null;
+
+        control?.focus({ preventScroll: true });
+        (mensaje ?? control)?.scrollIntoView?.({ block: 'center', behavior: comportamientoDelDesplazamiento() });
+    }
+
+    /*
+     * El foco se mueve DESPUÉS de pintar los errores, no dentro de `onError`:
+     * ahí React todavía no dibujó ni el mensaje ni el banner, y el foco no
+     * tenía a dónde ir. `intento` sube en cada envío rechazado (por el chequeo
+     * local o por el servidor), así que reintentar con el mismo error vuelve a
+     * llevar el foco.
+     */
+    const [intento, setIntento] = useState(0);
+
+    useEffect(() => {
+        if (intento === 0) {
+            return;
+        }
+
+        if (erroresDeCampos.length > 0) {
+            irAlCampo(erroresDeCampos[0].idControl);
+
+            return;
+        }
+
+        avisoRef.current?.focus();
+        // Sólo al cambiar `intento`: los errores que se leen son los del render de ese intento.
+    }, [intento]);
 
     // El aviso del 429/419 llega DESPUÉS del envío, con la página nueva: el
     // foco va al banner igual que con los errores de campo, para que quien
@@ -186,6 +270,14 @@
             e.descripcion = `El texto es demasiado largo. Máximo ${DESC_MAX} caracteres.`;
         }
 
+        // Los mismos textos que `RegistrarDenunciaRequest::messages()`: el
+        // vecino no tiene que esperar la respuesta del servidor para saberlo.
+        if (!data.cuando) {
+            e.cuando = 'Dinos cuándo ocurrió.';
+        } else if (data.cuando === 'otro' && !data.ocurrido_el) {
+            e.ocurrido_el = 'Indica el día.';
+        }
+
         const rut = String(data.rut ?? '');
         if (rut.trim().length === 0) {
             e.rut = 'Escribe tu RUT.';
@@ -214,15 +306,6 @@
         return e;
     }
 
-    function enfocarPrimerError(e: Errores) {
-        const primero = CAMPOS.find((c) => e[c]);
-
-        if (primero && refs.current[primero]) {
-            refs.current[primero]?.focus();
-            refs.current[primero]?.scrollIntoView({ block: 'center', behavior: 'smooth' });
-        }
-    }
-
     function manejarEnvio(evento: FormEvent) {
         evento.preventDefault();
 
@@ -230,7 +313,7 @@
 
         if (Object.keys(e).length > 0) {
             setErroresCliente(e);
-            enfocarPrimerError(e);
+            setIntento((n) => n + 1);
 
             return;
         }
@@ -239,13 +322,9 @@
 
         post(formulario.urlRegistrar, {
             preserveScroll: true,
-            onError: (erroresDelServidor) => {
-                enfocarPrimerError(erroresDelServidor as Errores);
-
-                if (Object.keys(erroresDelServidor).some((campo) => !(CAMPOS as readonly string[]).includes(campo) && !esDeLasFotos(campo))) {
-                    avisoRef.current?.focus();
-                }
-            },
+            // Inertia ya guardó los errores (`setError`) antes de llamar acá:
+            // el efecto de `intento` corre con ellos pintados.
+            onError: () => setIntento((n) => n + 1),
         });
     }
 
@@ -305,6 +384,7 @@
     return (
         <form noValidate onSubmit={manejarEnvio} className="flex flex-col gap-5">
             <AvisoBanner ref={avisoRef} mensajes={otrosMensajes} />
+            <ResumenDeErrores errores={erroresDeCampos} onIr={irAlCampo} />
 
             <div className="overflow-hidden rounded-2xl border border-[var(--sp-linea)] bg-[var(--sp-sup)] shadow-sm">
                 <div className="flex flex-col p-5 sm:p-7">
@@ -322,9 +402,6 @@
                             valor={String(data.tipo_incidente_id ?? '')}
                             onCambiar={(tipo) => setData('tipo_incidente_id', tipo)}
                             error={errores.tipo_incidente_id}
-                            refDelGrupo={(el) => {
-                                refs.current.tipo_incidente_id = el;
-                            }}
                         />
                         <AvisoDeDesvio numero={tipoElegido?.desvioA ?? null} nombreDelTipo={tipoElegido?.nombre ?? ''} />
 
@@ -333,9 +410,6 @@
                         <Campo label="Cuéntanos qué viste" htmlFor={campoId('desc')} requerido error={errores.descripcion} errorId={campoId('desc-error')}>
                             <textarea
                                 id={campoId('desc')}
-                                ref={(el) => {
-                                    refs.current.descripcion = el;
-                                }}
                                 name="descripcion"
                                 value={descripcion}
                                 onChange={(evento) => setData('descripcion', evento.target.value.slice(0, DESC_MAX))}
@@ -355,6 +429,7 @@
                             </div>
                         </Campo>
                         <CuandoOcurrio
+                            id={campoId('cuando')}
                             valor={data.cuando as Cuando | ''}
                             fecha={String(data.ocurrido_el ?? '')}
                             onCambiar={(valor) => setData((anterior) => ({ ...anterior, cuando: valor, ocurrido_el: valor === 'otro' ? anterior.ocurrido_el : '' }))}
@@ -393,9 +468,6 @@
                         <Campo label="Dirección o referencia" htmlFor={campoId('dir')} error={errores.direccion} errorId={campoId('dir-error')}>
                             <input
                                 id={campoId('dir')}
-                                ref={(el) => {
-                                    refs.current.direccion = el;
-                                }}
                                 name="direccion"
                                 value={String(data.direccion ?? '')}
                                 onChange={(evento) => setData('direccion', evento.target.value.slice(0, DIR_MAX))}
@@ -415,6 +487,7 @@
                             comparte su posición o cuyo navegador la niega.
                         */}
                         <Ubicacion
+                            id={campoId('ubicacion')}
                             fase={geoFase}
                             ubicacion={ubicacion}
                             error={errores.latitud ?? errores.longitud}
@@ -468,9 +541,6 @@
                             <Campo label="Tu RUT" htmlFor={campoId('rut')} requerido error={errores.rut} errorId={campoId('rut-error')}>
                                 <input
                                     id={campoId('rut')}
-                                    ref={(el) => {
-                                        refs.current.rut = el;
-                                    }}
                                     name="rut"
                                     value={String(data.rut ?? '')}
                                     onChange={(evento) => setData('rut', formatearRut(evento.target.value))}
@@ -488,9 +558,6 @@
                             <Campo label="Tu teléfono" htmlFor={campoId('tel')} requerido error={errores.telefono} errorId={campoId('tel-error')}>
                                 <input
                                     id={campoId('tel')}
-                                    ref={(el) => {
-                                        refs.current.telefono = el;
-                                    }}
                                     name="telefono"
                                     value={String(data.telefono ?? '')}
                                     onChange={(evento) => setData('telefono', evento.target.value)}
@@ -516,9 +583,6 @@
                         <Campo label="Tu correo" htmlFor={campoId('correo')} opcional error={errores.correo} errorId={campoId('correo-error')}>
                             <input
                                 id={campoId('correo')}
-                                ref={(el) => {
-                                    refs.current.correo = el;
-                                }}
                                 name="correo"
                                 value={String(data.correo ?? '')}
                                 onChange={(evento) => setData('correo', evento.target.value)}
--- a/resources/js/publico/components/denuncia/CuandoOcurrio.tsx
+++ b/resources/js/publico/components/denuncia/CuandoOcurrio.tsx
@@ -10,6 +10,7 @@
 
 /** «Cuándo ocurrió» (F4-23): tres botones, no un datepicker; la fecha solo en «Otro día». */
 export function CuandoOcurrio({
+    id: idDado,
     valor,
     fecha,
     onCambiar,
@@ -17,6 +18,8 @@
     error,
     errorFecha,
 }: {
+    /** El id del grupo, para que el formulario le lleve el foco cuando el error es de este campo. */
+    id?: string;
     valor: Cuando | '';
     fecha: string;
     onCambiar: (valor: Cuando) => void;
@@ -24,7 +27,8 @@
     error?: string;
     errorFecha?: string;
 }) {
-    const id = useId();
+    const idPropio = useId();
+    const id = idDado ?? idPropio;
     const botones = useRef<Array<HTMLButtonElement | null>>([]);
     const hoy = new Date().toLocaleDateString('sv-SE');
     const seleccionado = Math.max(0, OPCIONES.findIndex((opcion) => opcion.valor === valor));
@@ -32,7 +36,7 @@
     return (
         <fieldset className="rounded-lg border border-[var(--sp-linea)] p-4">
             <legend className="px-1 font-medium text-[var(--sp-tinta)]">¿Cuándo ocurrió?</legend>
-            <div role="radiogroup" aria-label="Cuándo ocurrió" aria-describedby={error ? `${id}-error` : undefined} aria-invalid={error ? true : undefined} className="mt-2 flex flex-wrap gap-2">
+            <div id={id} tabIndex={-1} role="radiogroup" aria-label="Cuándo ocurrió" aria-required="true" aria-describedby={error ? `${id}-error` : undefined} aria-invalid={error ? true : undefined} className="mt-2 flex flex-wrap gap-2 rounded-lg focus-visible:outline-2 focus-visible:outline-offset-4 focus-visible:outline-[var(--sp-acc)]">
                 {OPCIONES.map((opcion, indice) => (
                     <button
                         key={opcion.valor}
--- a/resources/js/publico/components/denuncia/Ubicacion.tsx
+++ b/resources/js/publico/components/denuncia/Ubicacion.tsx
@@ -10,12 +10,15 @@
 
 /** Bloque de ubicación con sus cuatro estados, y UN botón que los atraviesa todos. */
 export function Ubicacion({
+    id,
     fase,
     ubicacion,
     error,
     onPedir,
     onQuitar,
 }: {
+    /** Base de los ids del botón (`-boton`) y de su error (`-error`), para llevarle el foco. */
+    id?: string;
     fase: GeoFase;
     ubicacion: UbicacionRegistrada | null;
     error?: string;
@@ -35,7 +38,9 @@
 
             <div className="mt-3" aria-live="polite">
                 <button
+                    id={id ? `${id}-boton` : undefined}
                     type="button"
+                    aria-describedby={id && error ? `${id}-error` : undefined}
                     onClick={obtenida ? onQuitar : onPedir}
                     disabled={buscando}
                     className="inline-flex min-h-11 items-center justify-center gap-2 rounded-lg border border-[var(--sp-linea2)] bg-[var(--sp-sup)] px-4 py-2 font-medium text-[var(--sp-acc-d)] transition-colors duration-150 hover:enabled:bg-[var(--sp-acc-l)] focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-[var(--sp-acc)] disabled:cursor-progress disabled:opacity-80"
@@ -60,7 +65,7 @@
                 )}
 
                 {error && (
-                    <p role="alert" className="sp-anim-error mt-2 text-sm font-medium text-[var(--sp-err)]">
+                    <p id={id ? `${id}-error` : undefined} role="alert" className="sp-anim-error mt-2 text-sm font-medium text-[var(--sp-err)]">
                         {error}
                     </p>
                 )}
--- a/resources/js/publico/components/denuncia/Formulario.test.tsx
+++ b/resources/js/publico/components/denuncia/Formulario.test.tsx
@@ -92,6 +92,9 @@
     });
     fireEvent.change(screen.getByLabelText(/tu rut/i), { target: { value: '11111111-1' } });
     fireEvent.change(screen.getByLabelText(/tu teléfono/i), { target: { value: '+56912345678' } });
+    // «¿Cuándo ocurrió?» también se exige en el chequeo local: sin elegirlo el
+    // formulario no llega a enviar.
+    fireEvent.click(screen.getByText('Está pasando ahora'));
 }
 
 /*
```

Test de aceptación, `resources/js/publico/components/denuncia/Formulario.errores.test.tsx` (el `post` falso reproduce el orden real de `useForm`: guarda los errores y después llama a `onError`; los campos se buscan por etiqueta o por texto, no con `getByRole` sobre toda la página, que en jsdom 28 es lento):

```tsx
/**
 * AL FALLAR LA VALIDACIÓN, EL VECINO VE POR QUÉ NO AVANZA.
 *
 * Prueba en terreno del 18-nov-2026: en el teléfono, el error de «¿Cuándo
 * ocurrió?» quedaba fuera de pantalla. Ese campo sólo lo validaba el servidor,
 * no estaba en la lista de campos a los que se lleva el foco, y el banner
 * general -que debía recibirlo- todavía no existía en el DOM cuando `onError`
 * intentaba enfocarlo. El vecino quedaba abajo, frente al botón, sin nada.
 *
 * Qué se afirma: a qué control va el foco, qué se deja a la vista (el MENSAJE,
 * no sólo el control) y qué dice el resumen de errores.
 */
import { fireEvent, render, screen, within } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { Formulario } from './Formulario';

const { servidor } = vi.hoisted(() => ({
    servidor: { errores: {} as Record<string, string>, envios: 0 },
}));

/*
 * Se sustituye sólo el transporte, como en `Formulario.test.tsx`: `useForm` es
 * el de Inertia. El `post` falso hace lo mismo que el real ante un 422, en el
 * mismo orden: guarda los errores (`clearErrors` + `setError`) y DESPUÉS llama
 * a `onError` (ver `useForm` de @inertiajs/react: `onError: (errors) => {
 * clearErrors(); setError(errors); return options.onError?.(errors) }`).
 */
vi.mock('@inertiajs/react', async (importarOriginal) => {
    const real = await importarOriginal<typeof import('@inertiajs/react')>();

    return {
        ...real,
        useForm: (...argumentos: Parameters<typeof real.useForm>) => {
            const formulario = real.useForm(...argumentos);

            return {
                ...formulario,
                post: (_url: string, opciones?: { onError?: (errores: Record<string, string>) => void }) => {
                    servidor.envios += 1;
                    formulario.clearErrors();
                    formulario.setError(servidor.errores);
                    opciones?.onError?.(servidor.errores);
                },
            };
        },
    };
});

function propsDelFormulario(): App.Data.Publico.FormularioDeDenunciaData {
    return {
        tipos: [{ id: 1, nombre: 'Robo', grupo: 'Contra la propiedad', ayuda: 'Con violencia, intimidación o fuerza.', desvioA: null }],
        avisoPrivacidad: 'Tus datos los trata la Municipalidad de Graneros.',
        conservacionDias: 365,
        correoContacto: 'privacidad@ejemplo.cl',
        urlRegistrar: '/denuncia',
        urlSinJavascript: '/denuncia/sin-javascript',
        urlConsulta: '/consultar',
        urlSitio: '/',
        urlIngreso: '/ingresar',
        campoSenuelo: 'pagina_web',
        testigo: 'testigo',
        urlCalles: '/denuncia/calles',
        urlEstiloMapa: '/teselas/estilo.json',
        maximoFotos: 3,
        maximoMbPorFoto: 8,
        avisoFotos: 'No subas fotos de otras personas reconocibles.',
    };
}

/** Todo lo que exige el chequeo local, menos «¿Cuándo ocurrió?». */
function completarSinCuando() {
    fireEvent.click(screen.getByRole('radio', { name: 'Robo', hidden: true }));
    fireEvent.change(screen.getByLabelText(/cuéntanos qué viste/i), { target: { value: 'Dos personas forzando la reja de la casa de al lado.' } });
    fireEvent.change(screen.getByLabelText(/dirección o referencia/i), { target: { value: 'Calle Larga 123' } });
    fireEvent.change(screen.getByLabelText(/tu rut/i), { target: { value: '11111111-1' } });
    fireEvent.change(screen.getByLabelText(/tu teléfono/i), { target: { value: '+56912345678' } });
}

function completarTodo() {
    completarSinCuando();
    fireEvent.click(screen.getByText('Está pasando ahora'));
}

function enviar() {
    fireEvent.click(screen.getByText(/enviar aviso/i).closest('button[type="submit"]') as HTMLButtonElement);
}

const resumen = () => document.querySelector<HTMLElement>('[data-resumen-de-errores]');
const grupoDeCuando = () => document.querySelector<HTMLElement>('[role="radiogroup"][aria-label="Cuándo ocurrió"]') as HTMLElement;

// jsdom no implementa `scrollIntoView`: se anota sobre QUÉ elemento se llamó y con qué opciones.
const desplazamientos: Array<{ elemento: Element; opciones: ScrollIntoViewOptions }> = [];
const prototipo = Element.prototype as { scrollIntoView?: (opciones?: ScrollIntoViewOptions) => void };
const scrollOriginal = prototipo.scrollIntoView;

beforeEach(() => {
    servidor.errores = {};
    servidor.envios = 0;
    desplazamientos.length = 0;
    prototipo.scrollIntoView = function (this: Element, opciones?: ScrollIntoViewOptions) {
        desplazamientos.push({ elemento: this, opciones: opciones ?? {} });
    };
});

afterEach(() => {
    if (scrollOriginal) {
        prototipo.scrollIntoView = scrollOriginal;
    } else {
        delete prototipo.scrollIntoView;
    }
    vi.unstubAllGlobals();
});

describe('«¿Cuándo ocurrió?» sin elegir', () => {
    it('no se envía: el foco va al grupo, su mensaje queda a la vista y nada sale al servidor', () => {
        render(<Formulario formulario={propsDelFormulario()} />);
        completarSinCuando();

        enviar();

        expect(servidor.envios).toBe(0);
        expect(document.activeElement).toBe(grupoDeCuando());
        const mensaje = screen.getByText('Dinos cuándo ocurrió.', { selector: 'p' });
        expect(grupoDeCuando().getAttribute('aria-describedby')).toBe(mensaje.id);
        expect(grupoDeCuando().getAttribute('aria-invalid')).toBe('true');
        // Lo que se lleva al centro de la pantalla es el MENSAJE.
        expect(desplazamientos.at(-1)?.elemento).toBe(mensaje);
        expect(desplazamientos.at(-1)?.opciones).toMatchObject({ block: 'center' });
    });

    it('«Otro día» sin fecha: el foco va a la fecha, con el mismo texto que el servidor', () => {
        render(<Formulario formulario={propsDelFormulario()} />);
        completarSinCuando();
        fireEvent.click(screen.getByText('Otro día'));

        enviar();

        expect(servidor.envios).toBe(0);
        expect(document.activeElement).toBe(screen.getByLabelText(/qué día/i));
        expect(screen.getByText('Indica el día.', { selector: 'p' })).toBeTruthy();
    });
});

describe('el foco va al primer campo con error, en el orden de la pantalla', () => {
    it('con varios errores locales gana el que está más arriba, y reintentar vuelve a llevar el foco', () => {
        render(<Formulario formulario={propsDelFormulario()} />);
        fireEvent.click(screen.getByRole('radio', { name: 'Robo', hidden: true }));

        enviar();

        const descripcion = screen.getByLabelText(/cuéntanos qué viste/i);
        expect(document.activeElement).toBe(descripcion);

        (screen.getByLabelText(/tu teléfono/i) as HTMLElement).focus();
        enviar();

        expect(document.activeElement).toBe(descripcion);
    });

    it('errores del servidor: la dirección va antes que el RUT, porque está antes en la pantalla', () => {
        servidor.errores = { rut: 'Revisa tu RUT.', direccion: 'Cuéntanos la dirección o comparte tu ubicación.' };
        render(<Formulario formulario={propsDelFormulario()} />);
        completarTodo();

        enviar();

        expect(servidor.envios).toBe(1);
        expect(document.activeElement).toBe(screen.getByLabelText(/dirección o referencia/i));
        expect(desplazamientos.at(-1)?.elemento.textContent).toContain('Cuéntanos la dirección o comparte tu ubicación.');
    });

    it('un error del servidor en la fecha lleva el foco a la fecha y no se repite en el banner general', () => {
        servidor.errores = { ocurrido_el: 'La fecha no puede ser futura.' };
        render(<Formulario formulario={propsDelFormulario()} />);
        completarSinCuando();
        fireEvent.click(screen.getByText('Otro día'));
        fireEvent.change(screen.getByLabelText(/qué día/i), { target: { value: '2026-11-17' } });

        enviar();

        expect(document.activeElement).toBe(screen.getByLabelText(/qué día/i));
        expect(document.body.textContent).not.toContain('No pudimos registrar tu denuncia');
    });

    it('la ubicación fuera de la comuna lleva el foco al botón de ubicación', () => {
        servidor.errores = { latitud: 'La ubicación está fuera de la comuna de Graneros.' };
        render(<Formulario formulario={propsDelFormulario()} />);
        completarTodo();

        enviar();

        const boton = screen.getByText('Usar mi ubicación').closest('button') as HTMLButtonElement;
        expect(document.activeElement).toBe(boton);
        expect(document.getElementById(boton.getAttribute('aria-describedby') ?? '')?.textContent).toBe('La ubicación está fuera de la comuna de Graneros.');
    });

    it('un error de una foto lleva el foco al selector de fotos', () => {
        servidor.errores = { 'fotos.0': 'Cada foto puede pesar hasta 8 MB.' };
        render(<Formulario formulario={propsDelFormulario()} />);
        completarTodo();

        enviar();

        expect(document.activeElement).toBe(screen.getByLabelText(/fotos del hecho/i));
    });

    it('un rechazo que no es de ningún campo lleva el foco al banner, aunque antes no estuviera dibujado', () => {
        servidor.errores = { formulario_emitido_en: 'No pudimos registrar tu aviso. Inténtalo otra vez.' };
        render(<Formulario formulario={propsDelFormulario()} />);
        completarTodo();
        expect(document.querySelector('[role="alert"]')).toBeNull();

        enviar();

        const banner = screen.getByText('No pudimos registrar tu aviso. Inténtalo otra vez.').closest('[role="alert"]') as HTMLElement;
        expect(document.activeElement).toBe(banner);
        expect(resumen()).toBeNull();
    });
});

describe('el resumen de errores', () => {
    it('no existe mientras no hay errores', () => {
        render(<Formulario formulario={propsDelFormulario()} />);

        expect(resumen()).toBeNull();
    });

    it('cuenta los datos por revisar y los lista en el orden de la pantalla, con el nombre del campo', () => {
        render(<Formulario formulario={propsDelFormulario()} />);
        fireEvent.click(screen.getByRole('radio', { name: 'Robo', hidden: true }));
        fireEvent.change(screen.getByLabelText(/cuéntanos qué viste/i), { target: { value: 'Dos personas forzando la reja de la casa de al lado.' } });

        enviar();

        const bloque = resumen() as HTMLElement;
        expect(bloque.tagName).toBe('SECTION');
        expect(document.getElementById(bloque.getAttribute('aria-labelledby') ?? '')?.textContent).toBe('Hay 3 datos por revisar');
        expect(Array.from(bloque.querySelectorAll('a')).map((a) => a.textContent)).toEqual([
            '¿Cuándo ocurrió?: Dinos cuándo ocurrió.',
            'Tu RUT: Escribe tu RUT.',
            'Tu teléfono: Escribe un teléfono de contacto.',
        ]);
        // No es una región viva: cada error ya se anuncia junto a su campo.
        expect(bloque.getAttribute('role')).toBeNull();
        expect(bloque.getAttribute('aria-live')).toBeNull();
    });

    it('con un solo error lo dice en singular', () => {
        render(<Formulario formulario={propsDelFormulario()} />);
        completarSinCuando();

        enviar();

        expect(within(resumen() as HTMLElement).getByText('Hay 1 dato por revisar')).toBeTruthy();
    });

    it('cada enlace apunta a su campo y, al activarlo, le lleva el foco', () => {
        render(<Formulario formulario={propsDelFormulario()} />);
        fireEvent.click(screen.getByRole('radio', { name: 'Robo', hidden: true }));
        fireEvent.change(screen.getByLabelText(/cuéntanos qué viste/i), { target: { value: 'Dos personas forzando la reja de la casa de al lado.' } });
        enviar();

        const enlace = within(resumen() as HTMLElement).getByText('Tu RUT: Escribe tu RUT.') as HTMLAnchorElement;
        const rut = screen.getByLabelText(/tu rut/i);
        expect(enlace.getAttribute('href')).toBe(`#${rut.id}`);
        expect(enlace.className).toContain('min-h-11');

        fireEvent.click(enlace);

        expect(document.activeElement).toBe(rut);
    });
});

describe('movimiento reducido', () => {
    it('con «reducir movimiento» el desplazamiento es inmediato', () => {
        vi.stubGlobal('matchMedia', (consulta: string) => ({ matches: consulta.includes('prefers-reduced-motion'), media: consulta, addEventListener: () => {}, removeEventListener: () => {} }));
        render(<Formulario formulario={propsDelFormulario()} />);
        completarSinCuando();

        enviar();

        expect(desplazamientos.at(-1)?.opciones).toMatchObject({ behavior: 'auto' });
    });

    it('sin esa preferencia el desplazamiento es suave', () => {
        vi.stubGlobal('matchMedia', (consulta: string) => ({ matches: false, media: consulta, addEventListener: () => {}, removeEventListener: () => {} }));
        render(<Formulario formulario={propsDelFormulario()} />);
        completarSinCuando();

        enviar();

        expect(desplazamientos.at(-1)?.opciones).toMatchObject({ behavior: 'smooth' });
    });
});
```

Verificación:

```bash
bash "$S/verificar.sh" pulido-sala-y-denuncia 3 --rojo 'npx vitest run resources/js/publico/components/denuncia/Formulario.errores.test.tsx'
bash "$S/verificar.sh" pulido-sala-y-denuncia 3 'npx vitest run resources/js/publico resources/js/vecino'
bash "$S/verificar.sh" pulido-sala-y-denuncia 3 'npx tsc --noEmit'
```

Commit: `fix(denuncia): al fallar la validación el foco va al primer campo con error`

## Tarea 4

**`/denuncia` sin JavaScript: resumen de errores y foco en el primer campo rechazado.**

Archivos:

- Crear `app/Support/Publico/ErroresDelFormularioSinJavascript.php` y `tests/Feature/Publico/ErroresDeLaDenunciaSinJavascriptTest.php`.
- Modificar `resources/views/denuncia/partials/formulario-sin-javascript.blade.php` (el único `<form>` de este camino; lo incluyen `denuncia/sin-javascript.blade.php` y el `<noscript>` de `publico.blade.php`).

Reglas:

- `ErroresDelFormularioSinJavascript::desde($errors)` devuelve, en el orden de la pantalla, `[['id', 'etiqueta', 'mensaje'], …]` sólo de los campos visibles con error. Acepta el `ViewErrorBag` de las vistas o un `MessageBag`. Mismas etiquetas y mismo orden que `destinos` de la Tarea 3 (sin `latitud`/`longitud`: sin JavaScript no hay ubicación). El id de «¿Cuándo ocurrió?» es el del primer radio, `cuando-ahora`.
- En el Blade, dentro del `<form>` y antes del primer campo: si hay errores, una `<section aria-labelledby="resumen-de-errores-titulo">` con `<h2 id="resumen-de-errores-titulo">` («Hay 1 dato por revisar» / «Hay N datos por revisar») y un `<a href="#id">Etiqueta: mensaje</a>` por error (`min-h-11`, subrayado). Sin errores no se dibuja nada.
- `autofocus` en UN solo control: el primero con error. Sin errores, ninguno lo lleva (no se le roba el foco a quien recién llega).
- El error de `cuando` gana `id="cuando-error"` y los tres radios lo citan con `aria-describedby` cuando existe.
- No se agrega ni se quita ningún campo ni `name` (lo vigila `ParidadDeLosDosCaminosDeDenunciaTest`), no se agrega ningún `<script>` y los colores de esta vista no se tocan en este plan.

`app/Support/Publico/ErroresDelFormularioSinJavascript.php`:

```php
<?php

declare(strict_types=1);

namespace App\Support\Publico;

use Illuminate\Contracts\Support\MessageBag;
use Illuminate\Support\ViewErrorBag;

/**
 * Los errores del formulario de denuncia SIN JavaScript, en el orden en que
 * los campos aparecen en la pantalla.
 *
 * Sin JavaScript no se puede mover el foco con un guion: la página vuelve
 * arriba y el vecino tenía que buscar, campo por campo, cuál se rechazó. Con
 * esta lista el Blade hace dos cosas: un resumen con un enlace a cada campo, y
 * `autofocus` en el PRIMERO con error, que es lo que hace que el navegador lo
 * enfoque y lo deje a la vista al cargar.
 *
 * Es el espejo de `destinos` en `resources/js/publico/components/denuncia/Formulario.tsx`
 * (mismas etiquetas, mismo orden). Acá no hay `latitud`/`longitud`: sin
 * JavaScript no existe la ubicación del teléfono.
 */
final class ErroresDelFormularioSinJavascript
{
    /**
     * id del control en `denuncia/partials/formulario-sin-javascript.blade.php`
     * → etiqueta visible y claves de error que caen en él.
     *
     * @var list<array{id: string, etiqueta: string, claves: list<string>}>
     */
    private const CAMPOS = [
        ['id' => 'tipo', 'etiqueta' => '¿Qué está pasando?', 'claves' => ['tipo_incidente_id']],
        ['id' => 'descripcion', 'etiqueta' => 'Cuéntanos qué viste', 'claves' => ['descripcion']],
        ['id' => 'cuando-ahora', 'etiqueta' => '¿Cuándo ocurrió?', 'claves' => ['cuando']],
        ['id' => 'ocurrido_el', 'etiqueta' => '¿Qué día?', 'claves' => ['ocurrido_el']],
        ['id' => 'direccion', 'etiqueta' => 'Dirección o referencia', 'claves' => ['direccion']],
        ['id' => 'fotos', 'etiqueta' => 'Fotos del hecho', 'claves' => ['fotos', 'fotos.*']],
        ['id' => 'rut', 'etiqueta' => 'Tu RUT', 'claves' => ['rut']],
        ['id' => 'telefono', 'etiqueta' => 'Tu teléfono', 'claves' => ['telefono']],
        ['id' => 'correo', 'etiqueta' => 'Tu correo', 'claves' => ['correo']],
    ];

    /**
     * @return list<array{id: string, etiqueta: string, mensaje: string}>
     */
    public static function desde(ViewErrorBag|MessageBag $errores): array
    {
        // `$errors` en una vista es un ViewErrorBag: los del formulario están en la bolsa por omisión.
        if ($errores instanceof ViewErrorBag) {
            $errores = $errores->getBag('default');
        }

        $lista = [];

        foreach (self::CAMPOS as $campo) {
            foreach ($campo['claves'] as $clave) {
                $mensaje = $errores->first($clave);

                if ($mensaje !== '') {
                    $lista[] = ['id' => $campo['id'], 'etiqueta' => $campo['etiqueta'], 'mensaje' => $mensaje];

                    break;
                }
            }
        }

        return $lista;
    }
}
```

Cambios de referencia en el Blade:

```diff
--- a/resources/views/denuncia/partials/formulario-sin-javascript.blade.php
+++ b/resources/views/denuncia/partials/formulario-sin-javascript.blade.php
@@ -39,9 +39,35 @@
 <form method="POST" action="{{ $formulario->urlRegistrar }}" enctype="multipart/form-data" class="space-y-4 rounded-xl bg-white p-4 shadow">
     @csrf
 
+    {{-- Al volver con errores (pulido del 18-nov-2026): un resumen con un
+         enlace a cada campo, y `autofocus` en el PRIMERO con error. Sin
+         JavaScript es lo único que mueve el foco: el navegador enfoca ese
+         campo al cargar y lo deja a la vista, en vez de dejar al vecino
+         arriba de la página buscando qué se rechazó. La lista y su orden son
+         los de `ErroresDelFormularioSinJavascript`. --}}
+    @php
+        $erroresDeCampos = \App\Support\Publico\ErroresDelFormularioSinJavascript::desde($errors);
+        $primerCampoConError = $erroresDeCampos[0]['id'] ?? null;
+    @endphp
+    @if ($erroresDeCampos !== [])
+        <section aria-labelledby="resumen-de-errores-titulo" class="rounded-lg border-2 border-red-700 bg-white p-4">
+            <h2 id="resumen-de-errores-titulo" class="font-semibold">
+                {{ count($erroresDeCampos) === 1 ? 'Hay 1 dato por revisar' : 'Hay '.count($erroresDeCampos).' datos por revisar' }}
+            </h2>
+            <ul class="mt-1">
+                @foreach ($erroresDeCampos as $errorDeCampo)
+                    <li>
+                        <a href="#{{ $errorDeCampo['id'] }}"
+                           class="inline-flex min-h-11 items-center text-sm font-semibold text-red-700 underline focus-visible:outline focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-slate-900">{{ $errorDeCampo['etiqueta'] }}: {{ $errorDeCampo['mensaje'] }}</a>
+                    </li>
+                @endforeach
+            </ul>
+        </section>
+    @endif
+
     <div>
         <label class="block text-sm font-semibold" for="tipo">¿Qué está pasando?</label>
-        <select id="tipo" name="tipo_incidente_id" required
+        <select id="tipo" name="tipo_incidente_id" required @if ($primerCampoConError === 'tipo') autofocus @endif
                 @error('tipo_incidente_id') aria-invalid="true" aria-describedby="tipo-error" @enderror
                 class="mt-1 w-full rounded-lg border border-slate-300 p-3">
             <option value="">Elige una opción</option>
@@ -95,7 +121,7 @@
 
     <div>
         <label class="block text-sm font-semibold" for="descripcion">Cuéntanos qué viste</label>
-        <textarea id="descripcion" name="descripcion" rows="4" required minlength="10"
+        <textarea id="descripcion" name="descripcion" rows="4" required minlength="10" @if ($primerCampoConError === 'descripcion') autofocus @endif
                   @error('descripcion') aria-invalid="true" aria-describedby="descripcion-error" @enderror
                   class="mt-1 w-full rounded-lg border border-slate-300 p-3"
                   placeholder="Qué pasó, cuántas personas, hace cuánto…">{{ old('descripcion') }}</textarea>
@@ -108,15 +134,17 @@
         <legend class="px-1 text-sm font-semibold">¿Cuándo ocurrió?</legend>
         @foreach (['ahora' => 'Está pasando ahora', 'hoy' => 'Hoy, más temprano', 'otro' => 'Otro día'] as $valor => $texto)
             <label class="mt-1 flex min-h-11 items-center gap-2" for="cuando-{{ $valor }}">
-                <input id="cuando-{{ $valor }}" type="radio" name="cuando" class="size-6 shrink-0" value="{{ $valor }}" @checked(old('cuando', 'ahora') === $valor) required>
+                <input id="cuando-{{ $valor }}" type="radio" name="cuando" class="size-6 shrink-0" value="{{ $valor }}" @checked(old('cuando', 'ahora') === $valor) required
+                       @error('cuando') aria-describedby="cuando-error" @enderror
+                       @if ($primerCampoConError === 'cuando-'.$valor) autofocus @endif>
                 {{ $texto }}
             </label>
         @endforeach
         <label class="mt-2 block text-sm" for="ocurrido_el">¿Qué día? (solo si fue otro día)</label>
-        <input id="ocurrido_el" name="ocurrido_el" type="date" max="{{ now()->toDateString() }}" value="{{ old('ocurrido_el') }}"
+        <input id="ocurrido_el" name="ocurrido_el" type="date" max="{{ now()->toDateString() }}" value="{{ old('ocurrido_el') }}" @if ($primerCampoConError === 'ocurrido_el') autofocus @endif
                @error('ocurrido_el') aria-invalid="true" aria-describedby="ocurrido-el-error" @enderror
                class="mt-1 w-full rounded-lg border border-slate-300 p-3">
-        @error('cuando')<p class="mt-1 text-xs text-red-600">{{ $message }}</p>@enderror
+        @error('cuando')<p id="cuando-error" class="mt-1 text-xs text-red-600">{{ $message }}</p>@enderror
         @error('ocurrido_el')<p id="ocurrido-el-error" class="mt-1 text-xs text-red-600">{{ $message }}</p>@enderror
     </fieldset>
 
@@ -126,7 +154,7 @@
              (RegistrarDenunciaRequest la exige cuando no hay coordenadas, y
              acá nunca las hay). --}}
         <label class="block text-sm font-semibold" for="direccion">Dirección o referencia</label>
-        <input id="direccion" name="direccion" type="text" required value="{{ old('direccion') }}"
+        <input id="direccion" name="direccion" type="text" required value="{{ old('direccion') }}" @if ($primerCampoConError === 'direccion') autofocus @endif
                @error('direccion') aria-invalid="true" aria-describedby="direccion-error" @enderror
                class="mt-1 w-full rounded-lg border border-slate-300 p-3"
                placeholder="Calle y número, o una referencia cercana">
@@ -141,7 +169,7 @@
          envío, no después. --}}
     <div>
         <label class="block text-sm font-semibold" for="fotos">Fotos del hecho <span class="font-normal text-slate-500">(opcional, hasta {{ $formulario->maximoFotos }}, {{ $formulario->maximoMbPorFoto }} MB cada una)</span></label>
-        <input id="fotos" name="fotos[]" type="file" multiple accept="image/jpeg,image/png,image/webp"
+        <input id="fotos" name="fotos[]" type="file" multiple accept="image/jpeg,image/png,image/webp" @if ($primerCampoConError === 'fotos') autofocus @endif
                aria-describedby="fotos-aviso @error('fotos') fotos-error @enderror @error('fotos.*') fotos-error-archivo @enderror"
                @if ($errors->has('fotos') || $errors->has('fotos.*')) aria-invalid="true" @endif
                class="mt-1 block w-full min-h-11 rounded-lg border border-slate-300 p-2 text-sm">
@@ -157,7 +185,7 @@
     <div class="grid gap-3 sm:grid-cols-2">
         <div>
             <label class="block text-sm font-semibold" for="rut">Tu RUT</label>
-            <input id="rut" name="rut" type="text" required value="{{ old('rut') }}" inputmode="text"
+            <input id="rut" name="rut" type="text" required value="{{ old('rut') }}" inputmode="text" @if ($primerCampoConError === 'rut') autofocus @endif
                    @error('rut') aria-invalid="true" aria-describedby="rut-error" @enderror
                    class="mt-1 w-full rounded-lg border border-slate-300 p-3" placeholder="12.345.678-5">
             @error('rut')
@@ -166,7 +194,7 @@
         </div>
         <div>
             <label class="block text-sm font-semibold" for="telefono">Tu teléfono</label>
-            <input id="telefono" name="telefono" type="tel" required value="{{ old('telefono') }}"
+            <input id="telefono" name="telefono" type="tel" required value="{{ old('telefono') }}" @if ($primerCampoConError === 'telefono') autofocus @endif
                    @error('telefono') aria-invalid="true" aria-describedby="telefono-error" @enderror
                    class="mt-1 w-full rounded-lg border border-slate-300 p-3" placeholder="+56 9 1234 5678">
             @error('telefono')
@@ -180,7 +208,7 @@
          venga escrito (RegistrarDenunciaRequest / DenunciaCiudadanaController). --}}
     <div>
         <label class="block text-sm font-semibold" for="correo">Tu correo <span class="font-normal text-slate-500">(opcional)</span></label>
-        <input id="correo" name="correo" type="email" value="{{ old('correo') }}" inputmode="email" autocomplete="email"
+        <input id="correo" name="correo" type="email" value="{{ old('correo') }}" inputmode="email" autocomplete="email" @if ($primerCampoConError === 'correo') autofocus @endif
                @error('correo') aria-invalid="true" aria-describedby="correo-error" @enderror
                class="mt-1 w-full rounded-lg border border-slate-300 p-3" placeholder="nombre@ejemplo.cl">
         @error('correo')
```

Test de aceptación, `tests/Feature/Publico/ErroresDeLaDenunciaSinJavascriptTest.php` (los errores se siembran en la sesión con un `ViewErrorBag`, igual que los deja Laravel tras un rechazo; así el caso no depende del antiabuso, que cuelga su rechazo de `descripcion`):

```php
<?php

declare(strict_types=1);

use App\Support\Publico\ErroresDelFormularioSinJavascript;
use Database\Seeders\TiposIncidenteSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\MessageBag;
use Illuminate\Support\ViewErrorBag;

/**
 * Camino SIN JavaScript: al volver con errores, el vecino ve cuáles son y el
 * navegador lo deja en el primero (pulido del 18-nov-2026).
 *
 * Sin un guion no se puede mover el foco: lo hace `autofocus` en el PRIMER
 * campo con error, y un resumen con un enlace a cada campo lista el resto.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    $this->seed(TiposIncidenteSeeder::class);
    RateLimiter::clear('denuncia-ciudadana');
});

/** @param  array<string, list<string>>  $errores */
function formularioSinJavascriptCon(array $errores): string
{
    $bolsa = (new ViewErrorBag)->put('default', new MessageBag($errores));

    return (string) test()->withSession(['errors' => $bolsa])
        ->get(route('denuncia.sin-js'))
        ->assertOk()
        ->getContent();
}

/** Los ids de los controles que llevan `autofocus`, en el orden del HTML. */
function controlesConAutofocus(string $html): array
{
    preg_match_all('/<(?:input|select|textarea)\b[^>]*\bautofocus\b[^>]*>/i', $html, $etiquetas);

    return array_map(function (string $etiqueta): string {
        preg_match('/\bid="([^"]+)"/', $etiqueta, $id);

        return $id[1] ?? '(sin id)';
    }, $etiquetas[0]);
}

/** Los enlaces del resumen: [href, texto]. */
function enlacesDelResumen(string $html): array
{
    if (! preg_match('/<section aria-labelledby="resumen-de-errores-titulo".*?<\/section>/s', $html, $bloque)) {
        return [];
    }

    preg_match_all('/<a href="([^"]+)"[^>]*>(.*?)<\/a>/s', $bloque[0], $enlaces, PREG_SET_ORDER);

    return array_map(fn (array $enlace): array => [$enlace[1], html_entity_decode(trim($enlace[2]))], $enlaces);
}

it('sin errores no hay resumen ni autofocus', function () {
    $html = (string) $this->get(route('denuncia.sin-js'))->assertOk()->getContent();

    expect($html)->not->toContain('resumen-de-errores-titulo')
        ->and(controlesConAutofocus($html))->toBe([]);
});

it('un envío vacío vuelve con el resumen en el orden de la pantalla y el foco en el primer campo', function () {
    $this->from(route('denuncia.sin-js'))
        ->post('/denuncia', [])
        ->assertSessionHasErrors(['tipo_incidente_id', 'descripcion', 'cuando', 'direccion', 'rut', 'telefono']);

    $html = (string) $this->get(route('denuncia.sin-js'))->assertOk()->getContent();

    expect($html)->toContain('Hay 6 datos por revisar')
        ->and(array_column(enlacesDelResumen($html), 0))->toBe(['#tipo', '#descripcion', '#cuando-ahora', '#direccion', '#rut', '#telefono'])
        ->and(controlesConAutofocus($html))->toBe(['tipo']);
});

it('cada enlace del resumen apunta a un control que existe y dice el campo y el motivo', function () {
    $html = formularioSinJavascriptCon([
        'rut' => ['Revisa tu RUT, no parece válido.'],
        'telefono' => ['Escribe un teléfono de contacto.'],
    ]);

    expect(enlacesDelResumen($html))->toBe([
        ['#rut', 'Tu RUT: Revisa tu RUT, no parece válido.'],
        ['#telefono', 'Tu teléfono: Escribe un teléfono de contacto.'],
    ]);

    foreach (enlacesDelResumen($html) as [$href]) {
        expect($html)->toMatch('/<(?:input|select|textarea)\b[^>]*\bid="'.preg_quote(ltrim($href, '#'), '/').'"/');
    }
});

it('con un solo error lo dice en singular y enfoca ese campo, no el primero del formulario', function () {
    $html = formularioSinJavascriptCon(['rut' => ['Revisa tu RUT, no parece válido.']]);

    expect($html)->toContain('Hay 1 dato por revisar')
        ->and(controlesConAutofocus($html))->toBe(['rut']);
});

it('el error de «¿Cuándo ocurrió?» queda descrito en los radios y lleva el foco al primero', function () {
    $html = formularioSinJavascriptCon(['cuando' => ['Dinos cuándo ocurrió.']]);

    expect(controlesConAutofocus($html))->toBe(['cuando-ahora'])
        ->and($html)->toMatch('/<p id="cuando-error"[^>]*>Dinos cuándo ocurrió\.<\/p>/')
        ->and(preg_match_all('/<input id="cuando-(?:ahora|hoy|otro)"[^>]*aria-describedby="cuando-error"/s', $html))->toBe(3)
        ->and(enlacesDelResumen($html))->toBe([['#cuando-ahora', '¿Cuándo ocurrió?: Dinos cuándo ocurrió.']]);
});

it('el error de una foto lleva al selector de fotos', function () {
    $html = formularioSinJavascriptCon(['fotos.0' => ['Cada foto puede pesar hasta 8 MB.']]);

    expect(controlesConAutofocus($html))->toBe(['fotos'])
        ->and(enlacesDelResumen($html))->toBe([['#fotos', 'Fotos del hecho: Cada foto puede pesar hasta 8 MB.']]);
});

it('el resumen es una sección con título de nivel 2 y sus enlaces miden 44 px', function () {
    $html = formularioSinJavascriptCon(['rut' => ['Revisa tu RUT, no parece válido.']]);

    expect($html)->toMatch('/<section aria-labelledby="resumen-de-errores-titulo"[^>]*>\s*<h2 id="resumen-de-errores-titulo"/')
        ->and($html)->toMatch('/<a href="#rut"\s+class="[^"]*\bmin-h-11\b[^"]*\bunderline\b/');
});

it('la lista sale en el orden de la pantalla aunque los errores lleguen en otro', function () {
    $lista = ErroresDelFormularioSinJavascript::desde(new MessageBag([
        'telefono' => ['T'],
        'ocurrido_el' => ['F'],
        'tipo_incidente_id' => ['X'],
        'formulario_emitido_en' => ['no es un campo visible'],
    ]));

    expect($lista)->toBe([
        ['id' => 'tipo', 'etiqueta' => '¿Qué está pasando?', 'mensaje' => 'X'],
        ['id' => 'ocurrido_el', 'etiqueta' => '¿Qué día?', 'mensaje' => 'F'],
        ['id' => 'telefono', 'etiqueta' => 'Tu teléfono', 'mensaje' => 'T'],
    ]);
});
```

Verificación:

```bash
bash "$S/verificar.sh" pulido-sala-y-denuncia 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/ErroresDeLaDenunciaSinJavascriptTest.php'
bash "$S/verificar.sh" pulido-sala-y-denuncia 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Publico/ErroresDeLaDenunciaSinJavascriptTest.php tests/Feature/Publico/TiposDeHechoSinJavascriptTest.php tests/Feature/Publico/ParidadDeMarcaDeLaDenunciaTest.php tests/Feature/AccesibilidadFormularioSinJavascriptTest.php tests/Feature/AccesibilidadPublicaTest.php tests/Feature/ParidadDeLosDosCaminosDeDenunciaTest.php'
bash "$S/verificar.sh" pulido-sala-y-denuncia 4 './vendor/bin/phpstan analyse --memory-limit=2G app/Support/Publico/ErroresDelFormularioSinJavascript.php'
```

Commit: `fix(denuncia): sin JavaScript, resumen de errores y foco en el primer campo rechazado`

## Tarea 5

**Diálogo de emergencia: la tecla Enter hace algo en cada paso.**

Archivos:

- Modificar `resources/js/publico/components/denuncia/Emergencia.tsx`.
- Crear `resources/js/publico/components/denuncia/Emergencia.enter.test.tsx`.

Comportamiento definido (y por qué):

- Los campos y los botones de los pasos «confirmar» y «dirección» pasan a vivir dentro de un `<form noValidate onSubmit>`. Así Enter en un campo, y la tecla «Enviar»/«Ir» del teclado del teléfono, disparan el envío del formulario de forma nativa.
- **Paso de la dirección** (`pidiendoDireccion`): el botón «Enviar aviso de emergencia» es `type="submit"`. Enter en la dirección o en el teléfono hace lo mismo que el botón: envía el aviso con la dirección escrita (`enviarConDireccion()`). Acá no hay ubicación del teléfono de por medio.
- **Paso de confirmación**: el botón sigue siendo `type="button"` con su `onClick` de siempre (`pedirUbicacionYEnviar`). Enter en el teléfono **no** pide la ubicación ni envía: deja el foco en ese botón, que es el que la persona tiene que pulsar para compartir su ubicación (regla del archivo, Ley 21.719). Con un solo campo de texto y sin botón de envío, el navegador igual dispara `submit` al pulsar Enter; el manejador mueve el foco.
- **Sin dirección**: no envía, muestra «Escribe dónde estás: una dirección o una referencia.», marca el campo (`aria-invalid`, `aria-describedby` al mensaje) y le deja el foco, venga del botón o de Enter. Al escribir se desmarca.
- `enterKeyHint`: `send` en la dirección; en el teléfono, `send` en el paso de la dirección y `next` en el de confirmación.
- «Cancelar» y «Cerrar» siguen siendo `type="button"`. El atrapado del foco, Esc y el foco al título no cambian.

Cambios de referencia:

```diff
--- a/resources/js/publico/components/denuncia/Emergencia.tsx
+++ b/resources/js/publico/components/denuncia/Emergencia.tsx
@@ -12,8 +12,13 @@
  *  - Nada se escribe en la consola ni se guarda en el navegador.
  *  - El diálogo atrapa el foco, cierra con Esc y devuelve el foco al botón.
  *    No usa <dialog>.showModal(): jsdom no lo implementa y quedaría sin test.
+ *  - La tecla Enter (o «Enviar» del teclado del teléfono) hace algo en cada
+ *    paso: los campos viven en un <form>. En el paso de la DIRECCIÓN envía el
+ *    aviso con lo escrito. En el paso de CONFIRMACIÓN no envía: lleva el foco
+ *    al botón «Enviar aviso de emergencia», porque ahí enviar es compartir la
+ *    ubicación del teléfono y eso lo decide la persona pulsando ese botón.
  */
-import { useEffect, useId, useRef, useState, type KeyboardEvent } from 'react';
+import { useEffect, useId, useRef, useState, type FormEvent, type KeyboardEvent } from 'react';
 import { MENSAJE_TELEFONO_INVALIDO, telefonoValido } from '../../lib/telefono';
 import { IconoAlerta, Spinner } from './iconos';
 
@@ -53,6 +58,8 @@
     const [telefono, setTelefono] = useState('');
     const [direccion, setDireccion] = useState('');
     const [error, setError] = useState<string | null>(null);
+    // Se intentó enviar sin dirección: el campo queda marcado hasta que se escriba algo.
+    const [faltaDireccion, setFaltaDireccion] = useState(false);
     const [recibido, setRecibido] = useState<Recibido | null>(null);
     const [numero, setNumero] = useState({ telefono: emergencia.telefono, enlace: emergencia.telefonoEnlace });
 
@@ -64,9 +71,12 @@
     const abrirRef = useRef<HTMLButtonElement | null>(null);
     const dialogoRef = useRef<HTMLDivElement | null>(null);
     const tituloRef = useRef<HTMLHeadingElement | null>(null);
+    const direccionRef = useRef<HTMLInputElement | null>(null);
+    const enviarRef = useRef<HTMLButtonElement | null>(null);
 
     const abierto = fase !== 'cerrado';
     const ocupado = fase === 'ubicando' || fase === 'enviando';
+    const pidiendoDireccion = fase === 'sin-ubicacion' || (ocupado && origen === 'sin-ubicacion');
 
     useEffect(() => {
         testigo.current = emergencia.testigo;
@@ -83,6 +93,7 @@
 
     function abrir() {
         setError(null);
+        setFaltaDireccion(false);
         setRecibido(null);
         setOrigen('confirmar');
         setFase('confirmar');
@@ -185,6 +196,7 @@
 
     function enviarConDireccion() {
         setError(null);
+        setFaltaDireccion(false);
 
         if (!telefonoListo()) {
             return;
@@ -194,11 +206,35 @@
 
         if (lugar === '') {
             setError('Escribe dónde estás: una dirección o una referencia.');
+            setFaltaDireccion(true);
+            // El foco vuelve al campo que falta, venga del botón o de Enter.
+            direccionRef.current?.focus();
 
             return;
         }
 
         void enviar({ direccion: lugar.slice(0, 255) }, 'sin-ubicacion');
+    }
+
+    /**
+     * Enter en un campo (o «Enviar» del teclado del teléfono). Con la dirección
+     * a la vista, envía. En la confirmación NO pide la ubicación: deja el foco
+     * en el botón, y es la persona quien lo pulsa.
+     */
+    function alEnviarElFormulario(evento: FormEvent<HTMLFormElement>) {
+        evento.preventDefault();
+
+        if (ocupado) {
+            return;
+        }
+
+        if (pidiendoDireccion) {
+            enviarConDireccion();
+
+            return;
+        }
+
+        enviarRef.current?.focus();
     }
 
     async function enviar(lugar: Lugar, desde: 'confirmar' | 'sin-ubicacion') {
@@ -307,8 +343,6 @@
         </a>
     ) : null;
 
-    const pidiendoDireccion = fase === 'sin-ubicacion' || (ocupado && origen === 'sin-ubicacion');
-
     return (
         <section aria-labelledby={`${id}-tarjeta`} className="rounded-2xl border-2 border-[var(--sp-err)] bg-[var(--sp-sup)] p-4 shadow-sm sm:p-5">
             <h2 id={`${id}-tarjeta`} className="font-semibold text-[var(--sp-tinta)]">
@@ -353,7 +387,7 @@
                         </p>
 
                         {error && (
-                            <p role="alert" className="mt-2 rounded-lg border-2 border-[var(--sp-err)] p-3 text-sm font-medium">
+                            <p id={`${id}-error`} role="alert" className="mt-2 rounded-lg border-2 border-[var(--sp-err)] p-3 text-sm font-medium">
                                 {error}
                             </p>
                         )}
@@ -369,7 +403,7 @@
                                 {enlaceDeTelefono}
                             </div>
                         ) : (
-                            <div className="mt-3 flex flex-col gap-3">
+                            <form noValidate onSubmit={alEnviarElFormulario} className="mt-3 flex flex-col gap-3">
                                 {pidiendoDireccion ? (
                                     <div>
                                         <label htmlFor={`${id}-direccion`} className="block text-sm font-semibold">
@@ -377,12 +411,19 @@
                                         </label>
                                         <input
                                             id={`${id}-direccion`}
+                                            ref={direccionRef}
                                             type="text"
                                             maxLength={255}
                                             autoComplete="street-address"
+                                            enterKeyHint="send"
                                             value={direccion}
                                             disabled={ocupado}
-                                            onChange={(evento) => setDireccion(evento.target.value)}
+                                            aria-invalid={faltaDireccion || undefined}
+                                            aria-describedby={faltaDireccion && error ? `${id}-error` : undefined}
+                                            onChange={(evento) => {
+                                                setDireccion(evento.target.value);
+                                                setFaltaDireccion(false);
+                                            }}
                                             className={control}
                                         />
                                     </div>
@@ -402,6 +443,7 @@
                                         type="tel"
                                         maxLength={20}
                                         autoComplete="tel"
+                                        enterKeyHint={pidiendoDireccion ? 'send' : 'next'}
                                         value={telefono}
                                         disabled={ocupado}
                                         onChange={(evento) => setTelefono(evento.target.value)}
@@ -409,10 +451,14 @@
                                     />
                                 </div>
 
+                                {/* Con la dirección a la vista es el botón de envío del formulario
+                                    (Enter lo activa). En la confirmación es un botón a secas:
+                                    sólo pulsarlo pide la ubicación. */}
                                 <button
-                                    type="button"
+                                    ref={enviarRef}
+                                    type={pidiendoDireccion ? 'submit' : 'button'}
                                     disabled={ocupado}
-                                    onClick={pidiendoDireccion ? enviarConDireccion : pedirUbicacionYEnviar}
+                                    onClick={pidiendoDireccion ? undefined : pedirUbicacionYEnviar}
                                     className={botonPrincipal}
                                 >
                                     Enviar aviso de emergencia
@@ -421,7 +467,7 @@
                                     Cancelar
                                 </button>
                                 {enlaceDeTelefono}
-                            </div>
+                            </form>
                         )}
                     </div>
                 </div>
```

Test de aceptación, `resources/js/publico/components/denuncia/Emergencia.enter.test.tsx` (jsdom no hace el envío implícito al pulsar Enter, pero sí dispara `submit` al hacer clic en un botón de envío: «Enter» se simula con `fireEvent.submit` sobre el `<form>` del campo, y aparte se comprueba lo que garantiza el envío nativo en el navegador):

```tsx
/**
 * LA TECLA ENTER EN EL DIÁLOGO DE EMERGENCIA.
 *
 * Prueba en terreno del 18-nov-2026: la persona escribía la dirección, pulsaba
 * Enter (o «Ir» en el teclado del teléfono) y no pasaba nada: los campos no
 * estaban dentro de un <form> y los botones eran `type="button"`. El teclado
 * seguía tapando «Enviar aviso de emergencia».
 *
 * Qué se afirma: en el paso de la dirección, Enter ENVÍA lo escrito. En el
 * paso de confirmación, Enter NO pide la ubicación ni envía: deja el foco en
 * el botón, porque compartir la ubicación se decide pulsándolo (Ley 21.719).
 *
 * jsdom no hace el envío implícito de un formulario al pulsar Enter: se
 * dispara el `submit` del <form> que contiene el campo -lo que el navegador
 * hace con Enter- y se comprueba aparte lo que garantiza ese envío en el
 * navegador (el campo dentro del <form> y un botón `type="submit"`).
 */
import { fireEvent, render, screen, waitFor } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { Emergencia } from './Emergencia';

type AlObtener = (posicion: GeolocationPosition) => void;
type AlFallar = (error: GeolocationPositionError) => void;

function propsDeEmergencia(): App.Data.Publico.EmergenciaCiudadanaData {
    return {
        urlEnviar: '/denuncia/emergencia',
        urlSinJavascript: '/denuncia/emergencia',
        telefono: '1511',
        telefonoEnlace: 'tel:1511',
        campoSenuelo: 'pagina_web',
        testigo: 'testigo-de-emergencia',
        segundosMinimos: 0,
    };
}

function respuesta(estado: number, cuerpo: Record<string, unknown>): Response {
    return { ok: estado >= 200 && estado < 300, status: estado, json: async () => cuerpo } as unknown as Response;
}

const pedirPosicion = vi.fn();
const enviar = vi.fn();

function cuerpoEnviado(): Record<string, unknown> {
    return JSON.parse(String((enviar.mock.calls[0][1] as RequestInit).body)) as Record<string, unknown>;
}

/** Enter en un campo: el navegador dispara el `submit` del formulario que lo contiene. */
function pulsarEnterEn(campo: HTMLElement): void {
    const formulario = campo.closest('form');
    expect(formulario, 'el campo no está dentro de un <form>: Enter no haría nada').not.toBeNull();
    fireEvent.submit(formulario as HTMLFormElement);
}

/** Abre el diálogo y llega al paso de la dirección (permiso de ubicación negado). */
async function llegarALaDireccion(): Promise<HTMLInputElement> {
    pedirPosicion.mockImplementation((_alObtener: AlObtener, alFallar: AlFallar) => {
        alFallar({ code: 1, message: 'sin ubicación' } as GeolocationPositionError);
    });
    fireEvent.click(screen.getByRole('button', { name: /^Emergencia/ }));
    fireEvent.click(screen.getByRole('button', { name: 'Enviar aviso de emergencia' }));

    return (await screen.findByLabelText(/Dónde estás/)) as HTMLInputElement;
}

beforeEach(() => {
    pedirPosicion.mockReset();
    enviar.mockReset();
    Object.defineProperty(navigator, 'geolocation', { configurable: true, value: { getCurrentPosition: pedirPosicion } });
    vi.stubGlobal('fetch', enviar);
    document.cookie = 'XSRF-TOKEN=testigo%3Dcsrf';
});

afterEach(() => {
    vi.unstubAllGlobals();
});

describe('Enter en el paso de la dirección', () => {
    it('envía el aviso con la dirección escrita, sin coordenadas', async () => {
        enviar.mockResolvedValue(respuesta(200, { folio: '2026-000322', mensaje: 'Recibido.', telefono: '1511', telefonoEnlace: 'tel:1511', testigo: 't2' }));
        render(<Emergencia emergencia={propsDeEmergencia()} />);
        const direccion = await llegarALaDireccion();
        fireEvent.change(direccion, { target: { value: 'Avenida Estación 1200' } });

        pulsarEnterEn(direccion);

        expect(await screen.findByText('2026-000322')).toBeTruthy();
        expect(enviar).toHaveBeenCalledTimes(1);
        expect(cuerpoEnviado()).toMatchObject({ direccion: 'Avenida Estación 1200', latitud: null, longitud: null });
    });

    it('Enter en el teléfono también envía, con el teléfono y la dirección', async () => {
        enviar.mockResolvedValue(respuesta(200, { folio: '2026-000323', mensaje: 'Recibido.', telefono: '1511', telefonoEnlace: 'tel:1511', testigo: 't2' }));
        render(<Emergencia emergencia={propsDeEmergencia()} />);
        const direccion = await llegarALaDireccion();
        fireEvent.change(direccion, { target: { value: 'Frente a la plaza' } });
        const telefono = screen.getByLabelText(/Teléfono de contacto/);
        fireEvent.change(telefono, { target: { value: '+56 9 1234 5678' } });

        pulsarEnterEn(telefono);

        await waitFor(() => expect(enviar).toHaveBeenCalledTimes(1));
        expect(cuerpoEnviado()).toMatchObject({ direccion: 'Frente a la plaza', telefono: '+56 9 1234 5678' });
    });

    it('lo que hace que Enter funcione en el navegador: el botón principal es el de envío del formulario del campo', async () => {
        render(<Emergencia emergencia={propsDeEmergencia()} />);
        const direccion = await llegarALaDireccion();

        const boton = screen.getByRole('button', { name: 'Enviar aviso de emergencia' }) as HTMLButtonElement;
        expect(boton.type).toBe('submit');
        expect(boton.form).toBe(direccion.form);
        expect(direccion.form).not.toBeNull();
        // «Cancelar» no puede ser el botón por omisión del formulario.
        expect((screen.getByRole('button', { name: 'Cancelar' }) as HTMLButtonElement).type).toBe('button');
        // El teclado del teléfono muestra «Enviar».
        expect(direccion.getAttribute('enterkeyhint')).toBe('send');
    });

    it('sin dirección no envía: lo dice, marca el campo y le deja el foco', async () => {
        render(<Emergencia emergencia={propsDeEmergencia()} />);
        const direccion = await llegarALaDireccion();

        pulsarEnterEn(direccion);

        const aviso = screen.getByText('Escribe dónde estás: una dirección o una referencia.');
        expect(enviar).not.toHaveBeenCalled();
        expect(document.activeElement).toBe(direccion);
        expect(direccion.getAttribute('aria-invalid')).toBe('true');
        expect(direccion.getAttribute('aria-describedby')).toBe(aviso.id);

        // Al escribir deja de estar marcado.
        fireEvent.change(direccion, { target: { value: 'C' } });
        expect(direccion.getAttribute('aria-invalid')).toBeNull();
    });

    it('el botón «Enviar aviso de emergencia» sigue enviando con un clic', async () => {
        enviar.mockResolvedValue(respuesta(200, { folio: '2026-000324', mensaje: 'Recibido.', telefono: '1511', telefonoEnlace: 'tel:1511', testigo: 't2' }));
        render(<Emergencia emergencia={propsDeEmergencia()} />);
        const direccion = await llegarALaDireccion();
        fireEvent.change(direccion, { target: { value: 'Avenida Estación 1200' } });

        fireEvent.click(screen.getByRole('button', { name: 'Enviar aviso de emergencia' }));

        expect(await screen.findByText('2026-000324')).toBeTruthy();
    });
});

describe('Enter en el paso de confirmación', () => {
    it('no pide la ubicación ni envía: deja el foco en «Enviar aviso de emergencia»', () => {
        render(<Emergencia emergencia={propsDeEmergencia()} />);
        fireEvent.click(screen.getByRole('button', { name: /^Emergencia/ }));
        const telefono = screen.getByLabelText(/Teléfono de contacto/);
        fireEvent.change(telefono, { target: { value: '+56 9 1234 5678' } });

        pulsarEnterEn(telefono);

        const boton = screen.getByRole('button', { name: 'Enviar aviso de emergencia' }) as HTMLButtonElement;
        expect(pedirPosicion).not.toHaveBeenCalled();
        expect(enviar).not.toHaveBeenCalled();
        expect(document.activeElement).toBe(boton);
        // Acá el botón NO es de envío: sólo pulsarlo comparte la ubicación.
        expect(boton.type).toBe('button');
        expect(telefono.getAttribute('enterkeyhint')).toBe('next');
    });

    it('pulsar el botón sigue pidiendo la ubicación, como antes', () => {
        render(<Emergencia emergencia={propsDeEmergencia()} />);
        fireEvent.click(screen.getByRole('button', { name: /^Emergencia/ }));

        fireEvent.click(screen.getByRole('button', { name: 'Enviar aviso de emergencia' }));

        expect(pedirPosicion).toHaveBeenCalledTimes(1);
    });
});
```

Verificación:

```bash
bash "$S/verificar.sh" pulido-sala-y-denuncia 5 --rojo 'npx vitest run resources/js/publico/components/denuncia/Emergencia.enter.test.tsx'
bash "$S/verificar.sh" pulido-sala-y-denuncia 5 'npx vitest run resources/js/publico/components/denuncia resources/js/publico/pages resources/js/vecino'
bash "$S/verificar.sh" pulido-sala-y-denuncia 5 'npx tsc --noEmit'
```

Commit: `fix(denuncia): Enter envía el aviso de emergencia desde el paso de la dirección`

## Tarea 6

**Prueba de navegador del foco en el teléfono, y documentación.**

Archivos:

- Crear `e2e/tests/publico-denuncia-errores.spec.ts`.
- Modificar `CHANGELOG.md` y `CLAUDE.md`.

El spec mide lo que Vitest y Pest no pueden: a 390 × 844, que el mensaje quede DENTRO de la pantalla (`toBeInViewport`) y que el foco esté en el campo. Usa sólo lo que ya existe: `enLaAplicacion` de `e2e/tests/tinker.ts` (firma `(php: string): string`) y los mismos selectores por nombre accesible que `publico-accesibilidad.spec.ts`. Se escribe acá y se ejecuta en la Tarea final (necesita el stack de `seg-e2e.sh`).

```ts
import { expect, test, type Page } from '@playwright/test';

import { enLaAplicacion } from './tinker';

/**
 * Al fallar la validación de la denuncia, el vecino VE por qué no avanza.
 *
 * Prueba en terreno del 18-nov-2026, en un teléfono: se enviaba sin elegir
 * «¿Cuándo ocurrió?», el error quedaba fuera de pantalla y nada recibía el
 * foco. Acá se mide en el navegador, al ancho de un teléfono, lo que Vitest y
 * Pest no pueden: que el mensaje quede DENTRO de la pantalla y que el foco
 * esté en el campo.
 */

// Sin sesión y al ancho de un teléfono: así llega el vecino.
test.use({ storageState: { cookies: [], origins: [] }, viewport: { width: 390, height: 844 } });

// El mínimo del testigo de tiempo de `RegistrarDenunciaRequest` (3 s) más un segundo.
const ESPERA_DEL_TESTIGO = 4_000;

function denunciaEnReactEncendida(): boolean {
  const salida = enLaAplicacion(
    'echo Laravel\\Pennant\\Feature::active("denuncia-en-react") ? "ENCENDIDA" : "APAGADA";',
  ).trim();

  if (salida !== 'ENCENDIDA' && salida !== 'APAGADA') {
    throw new Error(`No se pudo leer el interruptor «denuncia-en-react»: salió ${JSON.stringify(salida)}`);
  }

  return salida === 'ENCENDIDA';
}

async function elegirElPrimerTipo(page: Page): Promise<void> {
  const grupo = page.getByRole('radiogroup', { name: /qué está pasando/i });
  const categoria = grupo.locator('details').first();

  if (!(await categoria.evaluate((elemento) => (elemento as HTMLDetailsElement).open))) {
    await categoria.locator('summary').click();
  }

  await categoria.getByRole('radio').first().check();
}

test.describe('la denuncia en React', () => {
  test('sin «¿Cuándo ocurrió?» el mensaje queda en pantalla y el foco en el campo', async ({ page }) => {
    test.skip(!denunciaEnReactEncendida(), 'El interruptor «denuncia-en-react» está apagado: no hay pantalla React.');

    await page.goto('/denuncia');
    await expect(page.getByRole('button', { name: /enviar aviso/i })).toBeVisible();

    await elegirElPrimerTipo(page);
    await page.getByLabel(/cuéntanos qué viste/i).fill('Sujetos forzando la reja de la casa del lado.');
    await page.getByLabel(/dirección o referencia/i).fill('Avenida Estación 1200');
    await page.getByLabel(/tu rut/i).fill('11.111.111-1');
    await page.getByLabel(/tu teléfono/i).fill('+56912345678');

    await page.getByRole('button', { name: /enviar aviso/i }).click();

    const mensaje = page.getByText('Dinos cuándo ocurrió.', { exact: true });
    await expect(mensaje).toBeInViewport();
    await expect(page.getByRole('radiogroup', { name: 'Cuándo ocurrió' })).toBeFocused();
    // No se envió nada: sigue siendo el formulario, sin folio.
    await expect(page.getByRole('button', { name: /enviar aviso/i })).toBeEnabled();
    await expect(page.getByRole('heading', { name: /aviso recibido/i })).toHaveCount(0);

    // El resumen lista el dato y su enlace lleva al campo.
    await expect(page.getByRole('heading', { name: 'Hay 1 dato por revisar' })).toHaveCount(1);
    await page.getByRole('link', { name: '¿Cuándo ocurrió?: Dinos cuándo ocurrió.' }).click();
    await expect(page.getByRole('radiogroup', { name: 'Cuándo ocurrió' })).toBeFocused();
    await expect(mensaje).toBeInViewport();
  });
});

test.describe('la denuncia sin JavaScript', () => {
  test.use({ javaScriptEnabled: false });

  test('un RUT rechazado vuelve con el resumen y el foco en el RUT, a la vista', async ({ page }) => {
    await page.goto('/denuncia/sin-javascript');

    await page.getByLabel(/qué está pasando/i).selectOption({ index: 1 });
    await page.getByLabel(/cuéntanos qué viste/i).fill('Sujetos forzando la reja de la casa del lado.');
    await page.getByLabel(/dirección o referencia/i).fill('Avenida Estación 1200');
    // Dígito verificador equivocado: pasa el `required` del navegador y lo rechaza el servidor.
    await page.getByLabel(/tu rut/i).fill('11.111.111-2');
    await page.getByLabel(/tu teléfono/i).fill('+56912345678');

    // Sin esta espera el antiabuso rechazaría el envío por la descripción y el primer error sería otro.
    await page.waitForTimeout(ESPERA_DEL_TESTIGO);
    await page.getByRole('button', { name: /enviar aviso/i }).click();

    await expect(page.getByRole('heading', { name: 'Hay 1 dato por revisar' })).toHaveCount(1);

    const rut = page.getByLabel(/tu rut/i);
    await expect(rut).toBeFocused();
    await expect(rut).toBeInViewport();
    await expect(rut).toHaveAttribute('aria-invalid', 'true');
    // Lo que escribió sigue ahí.
    await expect(page.getByLabel(/cuéntanos qué viste/i)).toHaveValue('Sujetos forzando la reja de la casa del lado.');

    const enlace = page.getByRole('link', { name: /^Tu RUT: / });
    await expect(enlace).toHaveAttribute('href', '#rut');
  });
});
```

`CHANGELOG.md`, bajo `## [Sin publicar]`:

- En `### Agregado`, una entrada nueva: **«La franja «Patrullas en turno» de la sala dice quiénes van en cada móvil.»** Nombre y rol a bordo (conductor primero) de cada turno abierto. Los nombres llegan por una consulta propia de la sala (`GET /consola/sala/tripulaciones`, mismo permiso `view_any_incidente`) y no viajan al muro ni por la conexión en vivo; si la consulta falla, el móvil se ve igual, sin nombres. **Al desplegar:** nada que configurar; no hay migraciones ni variables nuevas. Candados: `tests/Feature/Consola/TripulacionesDeLaSalaTest.php`, `resources/js/consola/sala/useTripulaciones.test.tsx`, `resources/js/consola/components/sala/PatrullasEnTurno.tripulacion.test.tsx`.
- En esa misma sección, en la entrada «La sala de la consola ya no se queda atrás en silencio…», reemplazar el paréntesis «(muestra el móvil, no la tripulación)» por «(la tripulación se agregó después: ver la entrada de la franja)».
- En `### Corregido`, dos entradas nuevas: (a) **«En la denuncia, un envío rechazado lleva al primer dato con error.»** En el teléfono el error de «¿Cuándo ocurrió?» quedaba fuera de pantalla y nada recibía el foco. Ahora «¿Cuándo ocurrió?» se revisa antes de enviar, el foco y la pantalla van al primer campo con error (en el orden de la pantalla) y arriba del formulario hay un resumen con un enlace a cada dato. Sin JavaScript: el mismo resumen y el navegador deja el foco en el primer campo rechazado. Candados: `Formulario.errores.test.tsx`, `tests/Feature/Publico/ErroresDeLaDenunciaSinJavascriptTest.php`, `e2e/tests/publico-denuncia-errores.spec.ts`. (b) **«En el aviso de emergencia, Enter envía desde el paso de la dirección.»** Antes no hacía nada y el teclado tapaba el botón. En el paso de confirmación Enter no comparte la ubicación: deja el foco en «Enviar aviso de emergencia». Candado: `Emergencia.enter.test.tsx`.

`CLAUDE.md`:

- En «Consola de operador (`/consola`, Inertia + React)», después del punto de «La sala (`/consola/sala`…)», un punto nuevo: **la tripulación de las patrullas no viaja en `PatrullaDeSalaData`** (esa Data va también al muro y por Reverb); la franja la pide por `GET /consola/sala/tripulaciones` (`TripulacionDeSalaData`, `sala/useTripulaciones.ts`), y `TripulacionesDeLaSalaTest` cobra que los nombres no salgan por ningún otro lado.
- En el punto de los tipos generados de esa misma sección, agregar: si `TiposGeneradosAlDiaTest` corrió antes, borrar `resources/js/consola/types/typescript-transformer-manifest.json` antes de `typescript:transform`; con el manifiesto al día el generador no reescribe `generated.d.ts`.
- En «La denuncia ciudadana en React», una subsección corta «Errores de validación»: el foco va al primer campo con error después de pintar (efecto sobre `intento`, nunca dentro de `onError`); la lista y el orden están en `destinos` (`Formulario.tsx`) y en su espejo `App\Support\Publico\ErroresDelFormularioSinJavascript` (Blade, con `autofocus`); agregar un campo es agregarlo en los dos. En el diálogo de emergencia, Enter envía sólo en el paso de la dirección.

Verificación (instala las dependencias de `e2e/`, comprueba tipos y que Playwright carga el spec; no levanta el stack):

```bash
bash "$S/verificar.sh" pulido-sala-y-denuncia 6 --rojo 'npm --prefix e2e ci --no-audit --no-fund >/dev/null 2>&1; env --chdir=e2e npx playwright test --list tests/publico-denuncia-errores.spec.ts'
bash "$S/verificar.sh" pulido-sala-y-denuncia 6 'npm --prefix e2e run typecheck && env --chdir=e2e npx playwright test --list tests/publico-denuncia-errores.spec.ts'
bash "$S/verificar.sh" pulido-sala-y-denuncia 6 'grep -q "consola/sala/tripulaciones" CHANGELOG.md && grep -q "consola/sala/tripulaciones" CLAUDE.md && grep -q "typescript-transformer-manifest.json" CLAUDE.md && ! grep -q "muestra el móvil, no la tripulación" CHANGELOG.md'
```

Commit: `test(denuncia): prueba de navegador del foco en el primer error y registro de cambios`

## Tarea final

Cada comando con `verificar.sh … final`. La suite Pest va en sus dos mitades, nunca en un solo proceso. No se toca `phpunit.xml`.

```bash
bash "$S/verificar.sh" pulido-sala-y-denuncia final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" pulido-sala-y-denuncia final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" pulido-sala-y-denuncia final 'npm run test:js'
bash "$S/verificar.sh" pulido-sala-y-denuncia final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" pulido-sala-y-denuncia final 'npx tsc --noEmit'
bash "$S/verificar.sh" pulido-sala-y-denuncia final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" pulido-sala-y-denuncia final './vendor/bin/pint --test'
bash "$S/verificar.sh" pulido-sala-y-denuncia final 'red-team-fuzzer .'
bash "$S/verificar.sh" pulido-sala-y-denuncia final 'universal-pattern-detector --with-semgrep .'
bash "$S/verificar.sh" pulido-sala-y-denuncia final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" preparar'
bash "$S/verificar.sh" pulido-sala-y-denuncia final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" probar tests/publico-denuncia-errores.spec.ts tests/publico-accesibilidad.spec.ts tests/consola-sala.spec.ts tests/consola-accesibilidad.spec.ts'
bash "$S/verificar.sh" pulido-sala-y-denuncia final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" bajar'
```

Si el stack de `seg-e2e.sh` (contenedores `seg-e2e-*`, puerto 8097) está en uso por otro carril, **no** forzarlo: `subir` borra los contenedores que no son de este árbol. Esperar a que el otro carril baje el suyo y reportarlo si no se libera.

## Fuera de alcance

- **«Eventos» para el rol operador**: no se cambia. Lo gobierna el permiso `view_any_activity` (`EventosController.php:67`; `RolesSeeder.php:210` y `:279-292`); abrirlo es decisión de César.
- **Tema oscuro de `/denuncia`**: plan aparte, `denuncia-tema-oscuro` (se construye después de este; comparte `formulario-sin-javascript.blade.php` y `Emergencia.tsx`).
- `PatrullaDeSalaData`, `SalaData`, `MuroData`, `ArmadorDeSala`, los eventos de Reverb y el muro: los nombres no viajan por ahí.
- Tripulación en el mapa de la sala, en la tarjeta del incidente o en la app de terreno.
- Que Enter en el paso de CONFIRMACIÓN del diálogo de emergencia envíe la ubicación: hoy exige pulsar el botón; cambiarlo es decisión de César.
- Otros chequeos locales del formulario React (por ejemplo «dirección o ubicación»): siguen en el servidor; con este plan su error ya recibe el foco.
- `TipoDeHecho.tsx`, el formulario Blade de emergencia (`denuncia/emergencia.blade.php`), `/consultar`, `/vecino` (salvo que reutiliza `Formulario`) y los colores de cualquier vista.
- `phpunit.xml`, migraciones, variables de entorno, interruptores Pennant.

PLAN_LISTO
