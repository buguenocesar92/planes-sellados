# Plan: seguimiento del rastro — el recorrido no se duplica, un lote mueve el móvil una sola vez, el cupo corre antes del turno y la app avisa los puntos rechazados

Slug: `rastro-seguimiento`. **Base:** la punta de la rama del rastro (`feature/claude-rastro-sin-bloquear-cierre-20261117`, plan `rastro-sin-bloquear-cierre`), marcador **`11f6597f8ee70113083ecd2ee72d150d281f262f`**. Al sellar se reemplaza `11f6597f8ee70113083ecd2ee72d150d281f262f` por el SHA de esa punta (el 17-nov-2026 era `11f6597f`). Se construye sobre esa misma rama. Después de este plan, y sobre la misma rama, se construye `evidencia-sin-senal`: su `11f6597f8ee70113083ecd2ee72d150d281f262f` pasa a ser la punta que deje este.

## Diagnóstico

Una auditoría independiente de la rama del rastro dejó cinco hallazgos y cuatro huecos de tests. Cada uno se comprobó contra el código de `11f6597f8ee70113083ecd2ee72d150d281f262f`; lo que sigue es lo que hay de verdad, con las correcciones a la auditoría.

### MEDIO-1 — un lote de cien puntos son cien difusiones (confirmado, y es más de lo que decía)

- `PatrulleroController::ubicacionLote()` (`app/Http/Controllers/Api/PatrulleroController.php:683-743`) recorre los puntos dentro de una transacción (`:703`) y llama a `Vehiculo::registrarPosicion()` por cada uno (`:728`).
- `Vehiculo::registrarPosicion()` (`app/Models/Vehiculo.php:344-387`) hace, POR PUNTO: un `update` de `ultima_*` (`:356-361`), la consulta del conductor (`$turno?->conductor()`, `:376`; `Turno::conductor()` es una consulta, `app/Models/Turno.php:682-687`), un `create` (`:374-381`) y `AvisoEnVivo::intentar()` (`:383-386`), que deja un `DB::afterCommit` con `refresh()` + `VehiculoActualizoPosicion::dispatch` (`app/Support/AvisoEnVivo.php:45-48`). Al comitear el lote corren los cien: cien `refresh()` y cien difusiones a Reverb. Con el cupo de 30 lotes por minuto, 3.000 por minuto y por teléfono. La auditoría no contó las cien consultas del conductor ni los cien `update`.
- `avisarSiCruzoElLimiteComunal()` (`app/Models/Vehiculo.php:400-441`) anota en la bitácora (`:428-435`) y avisa a la sala (`:437-440`) en cada cambio de lado, sin mirar la antigüedad del punto. Un lote de hace media hora con una salida y una vuelta dispara dos avisos «en vivo» de algo que ya pasó. Vale igual para el punto suelto atrasado (un teléfono sin actualizar vaciando su cola de a uno).
- **Un defecto más, que la auditoría no vio y que el arreglo pedido necesita:** la regla «un punto viejo no pisa `ultima_*`» se compara contra el modelo EN MEMORIA (`:352`). Un lote y un punto suelto del mismo móvil pueden entrar a la vez; el lote leyó el móvil al empezar, valida cien puntos y recién después compara: si en el medio entró el punto en vivo, su copia no lo sabe y lo pisa. La condición tiene que ir dentro del `UPDATE`.
- `Vehiculo` no usa `LogsActivity`, no declara `booted()` y nadie le registra un observador: mover `ultima_*` con una consulta condicional no deja de disparar nada.

Decisiones:

1. **Una sola entrada, `Vehiculo::registrarRastro(array $puntos, ?Turno $turno)`.** `registrarPosicion()` pasa a ser «un rastro de un punto»: la regla queda escrita una vez y sus llamadores (demo, simulador, prueba de carga) no cambian.
2. **«Reciente» = `EstadoDeSenal::RETRASADA_DESDE_S` (120 s)**, expuesto como `Vehiculo::CRUCE_EN_VIVO_HASTA_S`. No es un número nuevo: es el umbral con que el tablero deja de mostrar una posición como «al día» (`app/Enums/EstadoDeSenal.php:30`); la app reporta cada 15-20 s, así que son seis lecturas perdidas. Un cruce se avisa en vivo sólo si el tablero mostraría ese mismo punto como al día.
3. **Cruce histórico: bitácora sí, aviso en vivo no; cruces intermedios: nada.** Es lo mínimo coherente con el punto suelto: hoy el punto suelto anota y avisa el CAMBIO de estado entre la posición anterior y la nueva. El lote hace lo mismo entre la posición anterior y su punto final; lo que pasó en medio queda en el rastro, que es de donde se reconstruye un recorrido. La bitácora conserva sus tres propiedades de hoy (`CruceDeLimiteComunalTest` las compara exactas), sin coordenadas. La regla de antigüedad vive en `avisarSiCruzoElLimiteComunal()`, así que vale también para el punto suelto atrasado.
   - **Límite conocido, a decidir por el dueño:** si una patrulla sale de la comuna SIN cobertura y sigue fuera, el cruce llega en un lote atrasado (bitácora, sin aviso) y los puntos en vivo siguientes ya no cambian de lado: la sala no recibe el aviso en vivo de esa salida; la ve en el mapa, porque la posición sí se mueve. Cerrarlo exige recordar el último lado AVISADO (una columna o una llave de caché), que es estado nuevo: queda en «Fuera de alcance».

### MEDIO-2 — reenviar un lote duplica hasta cien puntos (confirmado; la clave propuesta se corrige)

- `posiciones_vehiculo` no tiene ninguna clave única: sólo índices (`database/migrations/2026_07_30_123948_crear_posiciones_patrulla.php:37-39`, `2026_07_30_194000_agregar_vehiculo_id_a_posiciones_patrulla.php:29`). El lote sale de la app sin `Idempotency-Key` (`resources/app-terreno/api.js:837`) y `tests/Feature/RastroPorLotesTest.php:318-323` fija que no pasa por `AccionIdempotente`.
- `registrado_en` es `timestamp` (`…_crear_posiciones_patrulla.php:33`): **precisión de segundo**. La app manda milisegundos (`new Date().toISOString()`), que se pierden al guardar.
- **La clave `(turno_id, vehiculo_id, registrado_en)` rompe casos legítimos**, comprobado:
  - el móvil lleva dos teléfonos: `SoloPatrulleroConTurno` resuelve el turno por la dotación, no por el conductor (`app/Http/Middleware/SoloPatrulleroConTurno.php:20-21` y `:35-38`), así que conductor y acompañante reportan al mismo turno y al mismo móvil, y pueden caer en el mismo segundo;
  - el GPS de la app no tiene intervalo mínimo, sólo `distanceFilter: 25` (`resources/app-terreno/terreno-nativo.js:97-105`): puede entregar dos lecturas en un segundo;
  - `tests/Feature/RastroGpsTest.php:32-37` registra dos puntos distintos en el mismo segundo y exige dos filas; `database/seeders/DemoContextoSeeder.php:950-954` siembra dos puntos distintos del mismo móvil a la misma hora.
- **Decisión: clave única de la LECTURA completa, `(turno_id, vehiculo_id, registrado_en, latitud, longitud)`, y guardado con `upsert`.** Un reenvío trae las mismas coordenadas (el cuerpo es el mismo, y `decimal(10,7)` redondea igual): se deduplica. Dos lecturas distintas del mismo segundo difieren en las coordenadas: se guardan las dos. Frente a la `Idempotency-Key` por lote:
  - no depende de que el lote reenviado tenga la misma composición (la cola del teléfono puede haber cambiado entre un intento y el otro), ni de una caché de 24 h;
  - cubre también el punto suelto y los teléfonos sin actualizar, sin tocar la app;
  - `upsert` y no `insertOrIgnore`: `INSERT IGNORE` además se traga errores que no son un duplicado (una llave foránea, un valor fuera de rango) y perdería puntos en silencio.
- Las filas sin turno (prueba de carga, demo sin dotación) quedan fuera de la clave: en MariaDB un NULL no es igual a otro NULL. Se comportan como hoy.
- **Datos existentes.** Producción puede tener lecturas repetidas por reenvíos anteriores, y crear la clave sobre ellas falla. La migración las borra ANTES (queda la de menor id), se puede volver a correr y, si la clave ya existe, no hace nada. El SQL de revisión trae el conteo de control y qué hacer si el `ALTER` falla por un reenvío que entró en el medio.
- Tres tests de `RastroPorLotesTest` se apoyaban en detalles que dejan de ser ciertos y se editan en la Tarea 1 (están nombrados ahí): el que provoca la falla con un evento `creating` (el `upsert` no dispara eventos de Eloquent) y el del cupo, que manda treinta veces la misma lectura y cuenta treinta filas.

### BAJO-3 — la app borra sin contar los puntos que el servidor rechazó dentro de un lote (confirmado)

- `resources/app-terreno/api.js:836-858`: tras un 200 del lote suma `cuenta.enviadas += puntos.length` (`:854`) y quita todos de la cola. El servidor contesta 200 con `{ aceptados, rechazados }` aunque rechace puntos (`PatrulleroController.php:742`); la app no lee la respuesta. Con el punto suelto el 422 sí se cuenta y se avisa (`api.js:788-791`).

### BAJO-4 — cerrar el turno puede descartar rastro pendiente sin decirlo (confirmado; NO se resuelve acá)

- `entregarElRastro()` no manda nada con una espera vigente del rastro (`api.js:812-814`); `cerrarTurno()` (`resources/app-terreno/turno.ts:3489`) cierra igual y `salir()` (`:3328`) borra la cola (`:3370`).
- El plan `evidencia-sin-senal` reescribe justamente `cerrarTurno()` y la pantalla del cierre para decir qué queda pendiente. Resolverlo acá sería tocar el mismo método dos veces en dos planes seguidos. Queda en «Fuera de alcance», con lo que hay que agregarle a ese plan, punto por punto.

### BAJO-5 — sin turno abierto no hay freno (confirmado)

- `routes/api.php:129` y `:137`: la pila declarada es `[versión, auth:sanctum, SoloHabilidadDeTerreno, SoloPatrulleroConTurno, throttle]`. `SoloPatrulleroConTurno` aborta con 403 (`app/Http/Middleware/SoloPatrulleroConTurno.php:32` y `:45`) antes de que el `throttle` cuente. La lista de prioridad de Laravel no lo arregla: sólo sube el `throttle` por delante de `SubstituteBindings`, no de los middleware propios (`bootstrap/app.php:212-215` sólo agrega la versión mínima).
- Arreglo: declarar el `throttle` justo después de `auth:sanctum` (necesita al usuario para su llave) y antes de los otros dos. Consecuencia buscada: un 403 gasta cupo. `GET turno`, que la app usa para saber si hay turno, ya contaba en `terreno-acciones`.

### Huecos de tests que se cubren

| Hueco | Dónde queda cubierto |
|---|---|
| El tope de 300 por minuto ejercido de verdad (hoy sólo se lee la cabecera, `CuposDeTerrenoSeparadosTest.php:85-95`) | Tarea 3, `CupoDeTerrenoSinTurnoTest` |
| Número de difusiones por lote | Tarea 2, `RastroDelLoteEnVivoTest` |
| Lote reenviado | Tarea 1, `RastroSinDuplicadosTest` |
| Lote y punto suelto en paralelo sobre el mismo móvil | Tarea 2, `RastroDelLoteEnVivoTest` (el modelo leído antes del punto en vivo) |

### Lo que se ensayó y lo que no (para quien construye y quien revisa)

- **Ensayado:** la Tarea 4 completa, en una copia de la app sobre `11f6597f`: el test nuevo da 4 de 6 en rojo sin el cambio y 6 de 6 con él; `rastro-por-lotes.test.ts`, `cola.test.ts`, `cola-concurrencia.test.ts`, `turno-cierre-con-rastro.test.ts` y `sin-voseo.test.ts` siguen en verde; y el parche de `api.js` del plan `evidencia-sin-senal` sigue aplicando limpio encima.
- **NO ensayado (la máquina del arquitecto no podía levantar contenedores):** los tests PHP y los fragmentos PHP de las Tareas 1 a 3 sólo pasaron `php -l`. Están escritos contra el código leído línea por línea, pero no corrieron. Por eso, en esas tres tareas: si un caso falla por un detalle del propio test (un nombre, un tipo, una coordenada fuera del bbox de pruebas), se corrige el test SIN cambiar lo que afirma y se anota en `reporte.md`; si falla porque el fragmento no cumple el contrato, se corrige la implementación. Si el contrato resulta imposible, `bloqueo.md` con el error literal.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- Dependencias (si el worktree no las trae):
  ```bash
  test -x vendor/bin/pest || composer install --no-interaction --prefer-dist
  test -x node_modules/.bin/vitest || npm ci
  ```
- Los tests PHP se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>` (MariaDB y Redis efímeros). Nunca `php artisan test` directo. Los de la app, con `npx vitest run <archivos>`.
- Cada verificación se registra con `bash "$S/verificar.sh" rastro-seguimiento <N|final> [--rojo] '<comando>'`, una por una y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. Nunca `->skip()`, `->todo()`, `it.skip` ni `it.todo`. No se borra ni se afloja ningún test existente: las únicas ediciones a tests existentes son las tres de `RastroPorLotesTest` que nombra la Tarea 1.
- No se lee ni se modifica `.env`. No se toca `vendor/`, `node_modules/`, el arnés (la skill, `verificar.sh`, `seg-test.sh`) ni `verificacion.txt` a mano. No se usa `git fetch`, `rebase`, `reset`, `stash`, `push` ni se abre PR.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- `reporte.md` y `bloqueo.md` van en `.superpowers/minimax/rastro-seguimiento/`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: son una clave única con un `upsert`, un método del modelo que recibe varios puntos en vez de uno, dos líneas de orden de middleware y un contador en la cola de la app; no hay una familia de variantes ni un acoplamiento que un patrón resuelva. Lo «elegante» para el cruce atrasado sería un State que recuerde el último lado avisado, pero es estado nuevo para un caso que hoy se resuelve con una comparación de fechas.

## Tarea 1: una lectura del GPS se guarda una sola vez (clave única + `upsert` + migración que deduplica)

**Archivos:**

- Nuevo: `tests/Feature/RastroSinDuplicadosTest.php`
- Nuevo: `database/migrations/2026_11_17_120000_lectura_unica_en_posiciones_vehiculo.php`
- Nuevo: `docs/migraciones/2026-11-17-lectura-unica-en-posiciones-vehiculo.sql.txt`
- Modificar: `app/Models/PosicionVehiculo.php` (una constante)
- Modificar: `app/Models/Vehiculo.php` (sólo el guardado del rastro dentro de `registrarPosicion()`)
- Modificar: `tests/Feature/RastroPorLotesTest.php` (las tres ediciones de abajo, ninguna otra)

**Contrato:**

- `PosicionVehiculo::LECTURA_UNICA` = `['turno_id', 'vehiculo_id', 'registrado_en', 'latitud', 'longitud']`.
- La tabla lleva la clave única `posiciones_vehiculo_lectura_unica` sobre esas cinco columnas.
- `Vehiculo::registrarPosicion()` guarda el rastro con `upsert` contra esa clave: la misma lectura dos veces deja UNA fila; una lectura distinta del mismo segundo deja otra. Nunca lanza por un duplicado.
- La migración borra antes las lecturas repetidas (queda la de menor id) y se puede volver a correr.
- Nada más cambia en esta tarea: el lote sigue llamando a `registrarPosicion()` por punto (eso es la Tarea 2).

**Paso 1 — el test, completo (crear `tests/Feature/RastroSinDuplicadosTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\PosicionVehiculo;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

/*
 * UN REENVÍO NO DUPLICA EL RECORRIDO.
 *
 * La app reenvía un punto, o un lote entero de cien, cuando la respuesta se
 * pierde en una red mala: el servidor ya los guardó y el teléfono no lo supo.
 * `posiciones_vehiculo` no tenía ninguna clave única y el rastro no pasa por
 * `Idempotency-Key`, así que cada reenvío dejaba hasta cien filas repetidas:
 * el recorrido del turno y el kilometraje por GPS salían inflados (auditoría
 * de la rama del rastro, 17-nov-2026).
 *
 * La regla: la MISMA lectura -mismo turno, mismo móvil, misma hora de captura
 * y mismas coordenadas- se guarda una sola vez. Las coordenadas van en la clave
 * porque `registrado_en` guarda segundos: dos lecturas distintas del mismo
 * segundo son dos puntos válidos del recorrido y no se pierden.
 *
 * Cada cuerpo se arma UNA vez y se manda dos: así el reenvío es idéntico byte
 * por byte, como el de la cola del teléfono, y la prueba no depende de en qué
 * segundo cae cada petición.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->patrullero = User::factory()->create();
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->vehiculo = Vehiculo::factory()->create(['ultima_lat' => null, 'ultima_lng' => null, 'ultima_actualizacion' => null]);
    $this->turno = Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], $this->vehiculo, $this->operador);
    $this->turno->update(['iniciado_en' => now()->subHours(4)]);
});

/** @return array{latitud: float, longitud: float, capturado_en: string} */
function lecturaDelRastro(int $minutosAtras, float $latitud = -34.0672): array
{
    return [
        'latitud' => $latitud,
        'longitud' => -70.7271,
        'capturado_en' => now()->subMinutes($minutosAtras)->toIso8601String(),
    ];
}

it('reenviar el mismo lote no duplica ningún punto', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $lote = ['puntos' => [lecturaDelRastro(30, -34.0600), lecturaDelRastro(20, -34.0650), lecturaDelRastro(10, -34.0700)]];

    $this->postJson('/api/patrullero/ubicacion/lote', $lote)
        ->assertOk()
        ->assertExactJson(['aceptados' => 3, 'rechazados' => 0]);

    // La respuesta se perdió en el camino: la app manda el mismo lote otra vez.
    // La central lo acepta igual (para la app no hay nada que corregir).
    $this->postJson('/api/patrullero/ubicacion/lote', $lote)
        ->assertOk()
        ->assertExactJson(['aceptados' => 3, 'rechazados' => 0]);

    expect(PosicionVehiculo::query()->count())->toBe(3)
        ->and((float) $this->vehiculo->refresh()->ultima_lat)->toBe(-34.0700);
});

it('reenviar el mismo punto suelto tampoco lo duplica', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $punto = lecturaDelRastro(5);

    $this->postJson('/api/patrullero/ubicacion', $punto)->assertOk();
    $this->postJson('/api/patrullero/ubicacion', $punto)->assertOk();

    expect(PosicionVehiculo::query()->count())->toBe(1);
});

it('un lote que repite lo que ya entró sólo agrega lo nuevo', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $primero = lecturaDelRastro(30, -34.0600);
    $segundo = lecturaDelRastro(20, -34.0650);
    $tercero = lecturaDelRastro(10, -34.0700);

    // El primero entró suelto; después la cola lo manda otra vez dentro de un
    // lote, y el lote siguiente repite el final del anterior.
    $this->postJson('/api/patrullero/ubicacion', $primero)->assertOk();
    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [$primero, $segundo]])->assertOk();
    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [$segundo, $tercero]])->assertOk();

    expect(PosicionVehiculo::query()->count())->toBe(3)
        ->and(PosicionVehiculo::query()->orderBy('registrado_en')->pluck('latitud')->all())->toBe([-34.0600, -34.0650, -34.0700]);
});

it('la misma lectura repetida DENTRO de un lote se guarda una vez', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $punto = lecturaDelRastro(5);

    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [$punto, $punto, $punto]])->assertOk();

    expect(PosicionVehiculo::query()->count())->toBe(1);
});

/*
 * Lo que la clave NO puede borrar: dos lecturas distintas del mismo segundo.
 * `registrado_en` guarda segundos, y el móvil lleva dos teléfonos (conductor y
 * acompañante reportan los dos). Una clave sin las coordenadas se quedaría con
 * una sola y perdería un punto válido.
 */
it('dos lecturas distintas del mismo segundo se guardan las dos', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $hora = now()->subMinutes(5)->toIso8601String();

    $this->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [
            ['latitud' => -34.0600, 'longitud' => -70.7271, 'capturado_en' => $hora],
            ['latitud' => -34.0601, 'longitud' => -70.7271, 'capturado_en' => $hora],
            ['latitud' => -34.0600, 'longitud' => -70.7272, 'capturado_en' => $hora],
        ],
    ])->assertOk()->assertExactJson(['aceptados' => 3, 'rechazados' => 0]);

    expect(PosicionVehiculo::query()->count())->toBe(3);
});

it('la misma lectura en el turno de otro móvil no se confunde con un duplicado', function () {
    $otro = User::factory()->create();
    $otro->assignRole(Roles::PATRULLERO);
    $turnoDelOtro = Turno::abrir([[$otro, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);
    $turnoDelOtro->update(['iniciado_en' => now()->subHours(4)]);

    $punto = lecturaDelRastro(5);

    Sanctum::actingAs($this->patrullero, ['terreno']);
    $this->postJson('/api/patrullero/ubicacion', $punto)->assertOk();

    Sanctum::actingAs($otro, ['terreno']);
    $this->postJson('/api/patrullero/ubicacion', $punto)->assertOk();

    expect(PosicionVehiculo::query()->count())->toBe(2)
        ->and(PosicionVehiculo::query()->where('turno_id', $turnoDelOtro->id)->count())->toBe(1);
});

/*
 * El rastro SIN turno (la prueba de carga, el móvil que se mueve en la demo
 * sin dotación) no entra en la clave: en MariaDB un NULL nunca es igual a otro
 * NULL. Se comporta como antes.
 */
it('el rastro sin turno no se deduplica', function () {
    $hora = now()->subMinutes(5);

    $this->vehiculo->registrarPosicion(-34.0672, -70.7271, null, $hora->copy());
    $this->vehiculo->registrarPosicion(-34.0672, -70.7271, null, $hora->copy());

    expect(PosicionVehiculo::query()->whereNull('turno_id')->count())->toBe(2);
});

it('la tabla lleva la clave única de la lectura, la misma que usa el modelo', function () {
    $columnas = ['turno_id', 'vehiculo_id', 'registrado_en', 'latitud', 'longitud'];

    expect(PosicionVehiculo::LECTURA_UNICA)->toBe($columnas)
        ->and(Schema::hasIndex('posiciones_vehiculo', $columnas, 'unique'))->toBeTrue()
        ->and(Schema::hasIndex('posiciones_vehiculo', 'posiciones_vehiculo_lectura_unica'))->toBeTrue();
});

/*
 * Producción puede tener ya lecturas repetidas (reenvíos anteriores a este
 * cambio): crear la clave sobre ellas fallaría con «Duplicate entry». La
 * migración las borra antes, conservando la primera que llegó.
 *
 * Se prueba sobre una tabla TEMPORAL sin la clave: crearla y botarla no cierra
 * la transacción de `RefreshDatabase`, y en la tabla real -que ya tiene la
 * clave- no se pueden sembrar repetidos.
 */
it('la migración borra las lecturas repetidas y conserva la primera', function () {
    DB::statement('CREATE TEMPORARY TABLE rastro_con_repetidos AS SELECT * FROM posiciones_vehiculo WHERE 1 = 0');

    try {
        $hora = now()->subMinutes(10)->format('Y-m-d H:i:s');

        $fila = fn (int $id, ?int $turnoId, float $latitud = -34.0672): array => [
            'id' => $id,
            'vehiculo_id' => $this->vehiculo->id,
            'turno_id' => $turnoId,
            'latitud' => $latitud,
            'longitud' => -70.7271,
            'registrado_en' => $hora,
            'created_at' => $hora,
            'updated_at' => $hora,
        ];

        DB::table('rastro_con_repetidos')->insert([
            // La misma lectura, tres veces: queda la primera (id 1).
            $fila(1, $this->turno->id),
            $fila(2, $this->turno->id),
            $fila(3, $this->turno->id),
            // Otra lectura del mismo segundo: no es un duplicado.
            $fila(4, $this->turno->id, -34.0700),
            // Sin turno: fuera de la clave, no se tocan.
            $fila(5, null),
            $fila(6, null),
        ]);

        $migracion = require database_path('migrations/2026_11_17_120000_lectura_unica_en_posiciones_vehiculo.php');

        expect($migracion->borrarLecturasRepetidas('rastro_con_repetidos'))->toBe(2)
            // Idempotente: la segunda pasada no encuentra nada.
            ->and($migracion->borrarLecturasRepetidas('rastro_con_repetidos'))->toBe(0)
            ->and(DB::table('rastro_con_repetidos')->orderBy('id')->pluck('id')->map(fn ($id): int => (int) $id)->all())->toBe([1, 4, 5, 6]);
    } finally {
        DB::statement('DROP TEMPORARY TABLE IF EXISTS rastro_con_repetidos');
    }
});
```

**Paso 2 — registrar el rojo (antes de escribir código):**

```bash
bash "$S/verificar.sh" rastro-seguimiento 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/RastroSinDuplicadosTest.php'
```

Esperado: fallan los cuatro primeros casos (quedan filas repetidas), el de la clave única (`Undefined constant App\Models\PosicionVehiculo::LECTURA_UNICA`) y el de la migración (el archivo no existe). Los de «dos lecturas distintas», «otro móvil» y «sin turno» ya pasan: fijan lo que NO debe cambiar. `verificar.sh` registra el rojo y sale 0.

**Paso 3 — el código.**

`app/Models/PosicionVehiculo.php` — debajo de `protected $table = 'posiciones_vehiculo';`, agregar:

```php
    /**
     * Lo que hace que dos filas sean LA MISMA lectura del GPS: el mismo turno,
     * el mismo móvil, la misma hora de captura y las mismas coordenadas. Es la
     * clave única `posiciones_vehiculo_lectura_unica`, y lo que usa el `upsert`
     * de `Vehiculo` para que un reenvío de la app no duplique el recorrido.
     *
     * Las coordenadas van en la clave a propósito: `registrado_en` guarda
     * segundos, y dos lecturas DISTINTAS del mismo segundo -el teléfono del
     * conductor y el del acompañante, o un GPS que entrega dos puntos seguidos-
     * son dos puntos válidos del recorrido, no un duplicado.
     *
     * @var list<string>
     */
    public const array LECTURA_UNICA = ['turno_id', 'vehiculo_id', 'registrado_en', 'latitud', 'longitud'];
```

`app/Models/Vehiculo.php`, dentro de `registrarPosicion()` (`:366-381`) — sólo cambia cómo se guarda el rastro. No se toca nada más del método.

Antes:

```php
        // El rastro histórico va aparte del estado operativo: `ultima_lat` se
        // sobrescribe («dónde está ahora») y esto se acumula («por dónde anduvo»),
        // con vida útil limitada -lo purga `vehiculos:purgar-rastro`-.
        // Se guarda quién conducía porque el móvil cambia de dotación.
        //
        // `registrado_en` es la hora de la LECTURA del GPS; `created_at` queda
        // con la de la inserción, así que un punto reenviado desde la cola deja
        // ver las dos cosas: cuándo se pasó por ahí y cuándo se pudo contar.
        $this->posiciones()->create([
            'turno_id' => $turno?->id,
            'user_id' => $turno?->conductor()?->id,
            'latitud' => $latitud,
            'longitud' => $longitud,
            'registrado_en' => $marca,
            'bateria' => $bateria,
        ]);
```

Después:

```php
        // El rastro histórico va aparte del estado operativo: `ultima_lat` se
        // sobrescribe («dónde está ahora») y esto se acumula («por dónde anduvo»),
        // con vida útil limitada -lo purga `vehiculos:purgar-rastro`-.
        // Se guarda quién conducía porque el móvil cambia de dotación.
        //
        // `registrado_en` es la hora de la LECTURA del GPS; `created_at` queda
        // con la de la inserción, así que un punto reenviado desde la cola deja
        // ver las dos cosas: cuándo se pasó por ahí y cuándo se pudo contar.
        //
        // `upsert` y no `create`: la app reenvía un punto (o un lote entero)
        // cuando la respuesta se pierde en una red mala. La MISMA lectura -mismo
        // turno, mismo móvil, misma hora y mismas coordenadas
        // (`PosicionVehiculo::LECTURA_UNICA`, con su clave única en la tabla)- no
        // deja una segunda fila: sólo se le toca `updated_at`, que pasa a decir
        // cuándo llegó por última vez.
        PosicionVehiculo::query()->upsert([[
            'vehiculo_id' => $this->id,
            'turno_id' => $turno?->id,
            'user_id' => $turno?->conductor()?->id,
            'latitud' => $latitud,
            'longitud' => $longitud,
            'registrado_en' => $marca,
            'bateria' => $bateria,
        ]], PosicionVehiculo::LECTURA_UNICA, ['updated_at']);
```

`database/migrations/2026_11_17_120000_lectura_unica_en_posiciones_vehiculo.php` — archivo nuevo, completo:

```php
<?php

declare(strict_types=1);

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

/**
 * Una lectura del GPS se guarda una sola vez.
 *
 * La app reenvía un punto -o un lote de cien- cuando la respuesta se pierde, y
 * `posiciones_vehiculo` no tenía ninguna clave única: cada reenvío duplicaba el
 * recorrido. La clave es la lectura completa (turno, móvil, hora de captura y
 * coordenadas); `Vehiculo::registrarPosicion()` guarda con `upsert` contra ella.
 *
 * Las coordenadas van en la clave porque `registrado_en` guarda segundos: dos
 * lecturas DISTINTAS del mismo segundo (el móvil lleva dos teléfonos) son dos
 * puntos válidos. Las filas sin turno quedan fuera: un NULL nunca es igual a
 * otro NULL.
 *
 * ANTES de crear la clave se borran las lecturas que ya estén repetidas
 * (queda la primera que llegó): sobre datos repetidos el `ALTER` falla con
 * «Duplicate entry». Se puede volver a correr: si entre el borrado y el `ALTER`
 * entra un repetido nuevo, la segunda corrida lo borra y crea la clave.
 */
return new class extends Migration
{
    private const TABLA = 'posiciones_vehiculo';

    private const INDICE = 'posiciones_vehiculo_lectura_unica';

    /** @var list<string> */
    private const COLUMNAS = ['turno_id', 'vehiculo_id', 'registrado_en', 'latitud', 'longitud'];

    public function up(): void
    {
        if (Schema::hasIndex(self::TABLA, self::INDICE)) {
            return;
        }

        $this->borrarLecturasRepetidas();

        Schema::table(self::TABLA, function (Blueprint $tabla): void {
            $tabla->unique(self::COLUMNAS, self::INDICE);
        });
    }

    public function down(): void
    {
        if (! Schema::hasIndex(self::TABLA, self::INDICE)) {
            return;
        }

        Schema::table(self::TABLA, function (Blueprint $tabla): void {
            $tabla->dropUnique(self::INDICE);
        });
    }

    /**
     * Borra las lecturas repetidas y deja, de cada una, la de menor id (la
     * primera que llegó). Devuelve cuántas filas borró.
     *
     * Recibe la tabla para poder probarse sobre una copia sin la clave
     * (`RastroSinDuplicadosTest`); la migración siempre usa la real.
     */
    public function borrarLecturasRepetidas(string $tabla = self::TABLA): int
    {
        $borradas = 0;

        $repetidas = DB::table($tabla)
            ->select(self::COLUMNAS)
            ->selectRaw('MIN(id) as conservar')
            ->whereNotNull('turno_id')
            ->whereNotNull('vehiculo_id')
            ->groupBy(self::COLUMNAS)
            ->havingRaw('COUNT(*) > 1')
            ->orderBy('conservar')
            ->get();

        foreach ($repetidas as $lectura) {
            $borradas += DB::table($tabla)
                ->where('turno_id', $lectura->turno_id)
                ->where('vehiculo_id', $lectura->vehiculo_id)
                ->where('registrado_en', $lectura->registrado_en)
                ->where('latitud', $lectura->latitud)
                ->where('longitud', $lectura->longitud)
                ->where('id', '>', $lectura->conservar)
                ->delete();
        }

        return $borradas;
    }
};
```

`docs/migraciones/2026-11-17-lectura-unica-en-posiciones-vehiculo.sql.txt` — archivo nuevo, completo (el repo guarda el SQL de revisión de cada migración; no se aplica solo):

```sql
-- Migración: 2026_11_17_120000_lectura_unica_en_posiciones_vehiculo
-- Propósito: una lectura del GPS (turno, móvil, hora de captura y coordenadas) se guarda una sola
-- vez. La app reenvía un punto -o un lote de cien- cuando la respuesta se pierde, y la tabla no
-- tenía ninguna clave única: cada reenvío duplicaba el recorrido y el kilometraje por GPS salía
-- inflado (auditoría de la rama del rastro, 17-nov-2026). El código nuevo guarda con `upsert`
-- contra esta clave.
--
-- La clave lleva las coordenadas porque `registrado_en` guarda segundos: dos lecturas DISTINTAS
-- del mismo segundo (el móvil lleva dos teléfonos) son dos puntos válidos. Las filas sin turno o
-- sin móvil quedan fuera: un NULL nunca es igual a otro NULL.
--
-- Conteo de control ANTES de aplicar (cuántas filas sobran; puede ser 0):
--   SELECT COALESCE(SUM(veces - 1), 0) AS sobran FROM (
--     SELECT COUNT(*) AS veces FROM posiciones_vehiculo
--      WHERE turno_id IS NOT NULL AND vehiculo_id IS NOT NULL
--      GROUP BY turno_id, vehiculo_id, registrado_en, latitud, longitud
--     HAVING COUNT(*) > 1
--   ) AS repetidas;
--
-- RIESGO: bajo. El paso 1 BORRA filas, pero sólo copias exactas de una lectura que se conserva
-- (queda la de menor id, la primera que llegó): el recorrido no pierde ningún punto. El paso 2 es
-- un ALTER que recorre la tabla una vez (el rastro se purga a los `despacho.rastro_dias` días).
--
-- ORDEN: sirve antes o después de desplegar el código nuevo. Con el código VIEJO y la clave ya
-- creada, un reenvío recibe un 500 en vez de duplicar: la app lo reintenta (los 5xx no se
-- descartan) y entra cuando sube el código nuevo. Con el código NUEVO y sin la clave, guarda como
-- antes (sin deduplicar).
--
-- SI EL PASO 2 FALLA con «Duplicate entry … posiciones_vehiculo_lectura_unica»: entró un reenvío
-- entre el paso 1 y el paso 2. Se repiten los dos pasos, en el mismo orden. La migración hace lo
-- mismo: se puede volver a correr (si la clave ya existe no hace nada).
--
-- Rollback (ver `down()`):
--   alter table `posiciones_vehiculo` drop index `posiciones_vehiculo_lectura_unica`;
-- Las filas borradas en el paso 1 no vuelven (eran copias).
-- Escrito siguiendo la gramática de MariaDB de Laravel 13. Revisar antes de aplicar en
-- producción; no se aplica solo.

-- Paso 1: borrar las lecturas repetidas. La migración lo hace en PHP, lectura por lectura
-- (`borrarLecturasRepetidas()`); esta sentencia es su equivalente.
DELETE repetida
  FROM posiciones_vehiculo AS repetida
  JOIN posiciones_vehiculo AS primera
    ON primera.turno_id = repetida.turno_id
   AND primera.vehiculo_id = repetida.vehiculo_id
   AND primera.registrado_en = repetida.registrado_en
   AND primera.latitud = repetida.latitud
   AND primera.longitud = repetida.longitud
   AND primera.id < repetida.id;

-- Paso 2: la clave única.
alter table `posiciones_vehiculo` add unique `posiciones_vehiculo_lectura_unica`(`turno_id`, `vehiculo_id`, `registrado_en`, `latitud`, `longitud`);

-- Registro en `migrations`: correr este INSERT SOLO si el SQL de arriba se aplicó a mano.
-- Si el despliegue va a migrar (APLICAR_MIGRACIONES=true), NO correr ni este archivo ni este
-- INSERT: `migrate` aplica el cambio y registra la migración solo. Aplicar a mano sin
-- registrar deja la migración pendiente; en este caso no falla al repetirse (si la clave ya
-- existe, `up()` no hace nada), pero queda un registro que no corresponde.
INSERT INTO migrations (migration, batch) SELECT '2026_11_17_120000_lectura_unica_en_posiciones_vehiculo', COALESCE(MAX(batch), 0) + 1 FROM migrations;
```

`tests/Feature/RastroPorLotesTest.php` — tres ediciones, y sólo estas. Ninguna afloja lo que el test afirma: las tres existen porque el test se apoyaba en un detalle que deja de ser cierto (un evento `creating` de Eloquent, y treinta copias de la misma lectura contadas como treinta filas).

Edición 1 — las importaciones (`:14-15`):

Antes:

```php
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Log;
```

Después:

```php
use Illuminate\Database\Events\QueryExecuted;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Log;
```

Edición 2 — «un lote que falla a medias no deja puntos guardados» (`:238-257`). El `upsert` no dispara `creating`, así que la falla se provoca en la consulta que mueve el móvil, cuando ya hay tres puntos escritos; y se agrega que el móvil tampoco se movió:

Antes:

```php
it('un lote que falla a medias no deja puntos guardados', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    // El cuarto punto revienta al guardarse: los tres primeros no pueden quedar,
    // o el reintento de la app los duplicaría.
    PosicionVehiculo::creating(function (PosicionVehiculo $punto): void {
        if (PosicionVehiculo::query()->count() >= 3) {
            throw new RuntimeException('disco lleno');
        }
    });
```

Después:

```php
it('un lote que falla a medias no deja puntos guardados', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    // El guardado revienta al mover la posición del móvil cuando ya hay puntos
    // del lote escritos: no puede quedar ninguno, ni moverse el móvil. El
    // rastro se guarda con `upsert`, que no dispara eventos de Eloquent, así
    // que la falla se provoca en la consulta y no en un `creating`.
    DB::listen(function (QueryExecuted $consulta): void {
        if (str_starts_with($consulta->sql, 'update `vehiculos`') && PosicionVehiculo::query()->count() >= 3) {
            throw new RuntimeException('disco lleno');
        }
    });
```

y el cierre de ese mismo test:

Antes:

```php
    expect(PosicionVehiculo::query()->count())->toBe(0);
});

it('no escribe coordenadas en el log', function () {
```

Después:

```php
    expect(PosicionVehiculo::query()->count())->toBe(0)
        ->and($this->vehiculo->refresh()->ultima_lat)->toBeNull();
});

it('no escribe coordenadas en el log', function () {
```

Edición 3 — «el lote tiene cupo propio» (`:281-285`). Los treinta lotes llevaban la MISMA lectura (`puntoDelLote(5)`), y el test cuenta treinta filas: con la clave única eso es un reenvío. Cada lote lleva su punto:

Antes:

```php
    foreach (range(1, 30) as $i) {
        $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [puntoDelLote(5)]])
            ->assertOk()
            ->assertHeader('X-RateLimit-Limit', 30);
    }
```

Después:

```php
    // Cada lote con SU punto (uno por minuto hacia atrás): treinta veces la
    // misma lectura sería un reenvío, y un reenvío ya no deja filas nuevas.
    foreach (range(1, 30) as $i) {
        $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [puntoDelLote($i)]])
            ->assertOk()
            ->assertHeader('X-RateLimit-Limit', 30);
    }
```

**Paso 4 — verificación (uno por uno, cada uno debe terminar en `exit=0`):**

```bash
./vendor/bin/pint app/Models/PosicionVehiculo.php app/Models/Vehiculo.php database/migrations/2026_11_17_120000_lectura_unica_en_posiciones_vehiculo.php tests/Feature/RastroSinDuplicadosTest.php tests/Feature/RastroPorLotesTest.php
bash "$S/verificar.sh" rastro-seguimiento 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/RastroSinDuplicadosTest.php tests/Feature/RastroPorLotesTest.php'
bash "$S/verificar.sh" rastro-seguimiento 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/RastroGpsTest.php tests/Feature/RastroConMarcaDeTiempoTest.php tests/Feature/BateriaEnLaUbicacionTest.php tests/Feature/BateriaDeLaPosicionTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php tests/Feature/CruceDeLimiteComunalTest.php tests/Feature/CruceClienteServidorTerrenoTest.php tests/Feature/KilometrajePorGpsTest.php tests/Feature/TiempoRealTest.php tests/Feature/DespachoSinAvisosTest.php tests/Feature/ApiPatrulleroTest.php'
bash "$S/verificar.sh" rastro-seguimiento 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DemoPrepararContextoTest.php tests/Feature/DemoMoverFlotaTest.php tests/Feature/SimuladorDeTurnoTest.php tests/Feature/Demo tests/Feature/MigracionPatrullasTest.php tests/Feature/EsquemaDiagramaTest.php tests/Feature/CoberturaEscalaTest.php tests/Feature/AvisoDePatrullaDetenidaTest.php tests/Feature/Consola/ReproduccionDeIncidenteTest.php'
bash "$S/verificar.sh" rastro-seguimiento 1 './vendor/bin/pint --test app/Models/PosicionVehiculo.php app/Models/Vehiculo.php database/migrations/2026_11_17_120000_lectura_unica_en_posiciones_vehiculo.php tests/Feature/RastroSinDuplicadosTest.php tests/Feature/RastroPorLotesTest.php'
bash "$S/verificar.sh" rastro-seguimiento 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Models/PosicionVehiculo.php app/Models/Vehiculo.php'
bash "$S/verificar.sh" rastro-seguimiento 1 'php -l database/migrations/2026_11_17_120000_lectura_unica_en_posiciones_vehiculo.php'
bash "$S/verificar.sh" rastro-seguimiento 1 'grep -q "posiciones_vehiculo_lectura_unica" docs/migraciones/2026-11-17-lectura-unica-en-posiciones-vehiculo.sql.txt'
```

- El primer comando (`pint` sin `--test`) sólo formatea los archivos de esta tarea; no se registra.
- El cuarto comando corre los tests que siembran rastro con `insert` directo (la demo, la reproducción, la migración vieja). Si alguno falla con «Duplicate entry … posiciones_vehiculo_lectura_unica», ese sembrador escribe dos veces la MISMA lectura: no se quita la clave ni se toca ese test; se escribe `bloqueo.md` con el archivo y la línea.

**Paso 5 — commit:**

```bash
git add -- tests/Feature/RastroSinDuplicadosTest.php database/migrations/2026_11_17_120000_lectura_unica_en_posiciones_vehiculo.php docs/migraciones/2026-11-17-lectura-unica-en-posiciones-vehiculo.sql.txt
git commit --only -m "fix(terreno): una lectura del GPS se guarda una sola vez" -m "La app reenvía un punto o un lote entero cuando la respuesta se pierde, y el rastro no tenía clave única: cada reenvío duplicaba hasta cien puntos. La lectura (turno, móvil, hora y coordenadas) pasa a ser única y el guardado es un upsert. La migración borra antes los repetidos que ya existan." -- tests/Feature/RastroSinDuplicadosTest.php tests/Feature/RastroPorLotesTest.php database/migrations/2026_11_17_120000_lectura_unica_en_posiciones_vehiculo.php docs/migraciones/2026-11-17-lectura-unica-en-posiciones-vehiculo.sql.txt app/Models/PosicionVehiculo.php app/Models/Vehiculo.php
```

**Criterios de aceptación:**

- Reenviar un lote o un punto suelto no agrega filas; la respuesta sigue siendo 200 con la misma cuenta.
- Dos lecturas distintas del mismo segundo, la misma lectura en otro turno y el rastro sin turno se guardan como antes.
- La clave única existe y la migración deja la primera de cada lectura repetida, sin tocar las filas sin turno.
- `RastroPorLotesTest` sigue en verde con sólo las tres ediciones nombradas.


## Tarea 2: el lote es un solo movimiento del móvil (guardado en bloque, una posición en vivo, una difusión, cruce sólo final y reciente)

**Archivos:**

- Nuevo: `tests/Feature/RastroDelLoteEnVivoTest.php`
- Modificar: `app/Models/Vehiculo.php` (una constante; `registrarPosicion()` pasa a delegar; `registrarRastro()` y `avanzarLaPosicionEnVivo()` nuevos; `avisarSiCruzoElLimiteComunal()` recibe la hora del punto)
- Modificar: `app/Http/Controllers/Api/PatrulleroController.php` (sólo el cuerpo de `ubicacionLote()` desde la transacción)

**Contrato:**

- `Vehiculo::registrarRastro(array $puntos, ?Turno $turno = null): void`, con `$puntos` como `list<array{latitud: float, longitud: float, capturado_en: Carbon|null, bateria: int|null}>`. Por llamada: un `upsert` con todos los puntos, a lo más UN movimiento de `ultima_*`, a lo más UN cruce evaluado y UNA difusión `VehiculoActualizoPosicion`. Con la lista vacía no hace nada.
- `Vehiculo::registrarPosicion()` conserva su firma y su comportamiento: es `registrarRastro()` con un punto. Ninguno de sus llamadores cambia (demo, simulador, prueba de carga).
- `ultima_*` sólo avanza si la hora del punto más reciente es mayor o igual que la que la BASE tiene en ese instante (condición dentro del `UPDATE`).
- `Vehiculo::CRUCE_EN_VIVO_HASTA_S` = `EstadoDeSenal::RETRASADA_DESDE_S` (120). El cruce se anota siempre en la bitácora, con las mismas tres propiedades de hoy; `PatrullaCruzoLimiteComunal` sólo se emite si el punto que cambió el estado tiene a lo más esa antigüedad.
- `POST ubicacion/lote` responde lo mismo que hoy (`aceptados`, `rechazados`), con la misma validación por punto y dentro de una transacción.

**Paso 1 — el test, completo (crear `tests/Feature/RastroDelLoteEnVivoTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoDeSenal;
use App\Enums\RolOcupante;
use App\Enums\SentidoDeCruceComunal;
use App\Events\PatrullaCruzoLimiteComunal;
use App\Events\VehiculoActualizoPosicion;
use App\Models\PosicionVehiculo;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Event;
use Laravel\Sanctum\Sanctum;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

/*
 * UN LOTE ES UN SOLO MOVIMIENTO DEL MÓVIL EN EL TABLERO.
 *
 * `POST ubicacion/lote` llamaba a `Vehiculo::registrarPosicion()` por cada
 * punto: cien puntos eran cien difusiones a Reverb (a 30 lotes por minuto,
 * 3.000 trabajos por minuto y por teléfono) y un aviso de «cruzó el límite
 * comunal» por cada cruce de un recorrido de hace media hora, como si
 * estuviera pasando ahora (auditoría de la rama del rastro, 17-nov-2026).
 *
 * El contrato:
 *
 * - el lote guarda todos sus puntos y emite UNA posición en vivo;
 * - «dónde está ahora» es el punto de captura más reciente, y sólo si es más
 *   nuevo que lo que el móvil ya tiene: un lote viejo no lo hace retroceder,
 *   tampoco si entra a la vez que un punto en vivo;
 * - el cruce del límite comunal se mira entre el estado de antes y el del punto
 *   final; se anota siempre en la bitácora y se avisa en vivo sólo si ese punto
 *   está «al día» (el mismo umbral del tablero).
 *
 * -34.0667, -70.7264 es la plaza de Graneros (dentro); -34.1703, -70.7406 es
 * Rancagua (fuera): los mismos puntos de `CruceDeLimiteComunalTest`.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->patrullero = User::factory()->create();
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->vehiculo = Vehiculo::factory()->create(['codigo' => 'M-07', 'ultima_lat' => null, 'ultima_lng' => null, 'ultima_actualizacion' => null]);
    $this->turno = Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], $this->vehiculo, $this->operador);
    $this->turno->update(['iniciado_en' => now()->subHours(4)]);

    $this->dentro = [-34.0667, -70.7264];
    $this->fuera = [-34.1703, -70.7406];
});

/**
 * Un punto como lo manda la app en el cuerpo del lote.
 *
 * @return array{latitud: float, longitud: float, capturado_en: string}
 */
function puntoDeSeguimiento(int $segundosAtras, float $latitud = -34.0672, float $longitud = -70.7271): array
{
    return [
        'latitud' => $latitud,
        'longitud' => $longitud,
        'capturado_en' => now()->subSeconds($segundosAtras)->toIso8601String(),
    ];
}

/**
 * Una lectura como la recibe `Vehiculo::registrarRastro()`, ya validada.
 *
 * @param  array{0: float, 1: float}  $donde
 * @return array{latitud: float, longitud: float, capturado_en: Illuminate\Support\Carbon, bateria: null}
 */
function lecturaValidada(array $donde, int $segundosAtras): array
{
    return ['latitud' => $donde[0], 'longitud' => $donde[1], 'capturado_en' => now()->subSeconds($segundosAtras), 'bateria' => null];
}

/** El móvil ya estaba en `$donde` hace una hora: hay un «antes» con el que comparar. */
function conPosicionPrevia(Vehiculo $vehiculo, array $donde): void
{
    $vehiculo->update(['ultima_lat' => $donde[0], 'ultima_lng' => $donde[1], 'ultima_actualizacion' => now()->subHour()]);
}

function crucesEnLaBitacora(): int
{
    return Activity::query()->where('log_name', 'territorio')->where('description', 'cruce_limite_comunal')->count();
}

/*
 * ---------------------------------------------------------------------------
 * Una difusión por lote
 * ---------------------------------------------------------------------------
 */
it('un lote de cien puntos emite UNA sola posición en vivo, la del punto más reciente', function () {
    Event::fake([VehiculoActualizoPosicion::class]);
    Sanctum::actingAs($this->patrullero, ['terreno']);

    // Del más viejo (100 minutos) al más nuevo (1 minuto), cada uno en su lugar.
    $puntos = array_map(
        fn (int $i): array => puntoDeSeguimiento(60 * (101 - $i), round(-34.0600 - $i / 10000, 4)),
        range(1, 100),
    );

    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => $puntos])
        ->assertOk()
        ->assertExactJson(['aceptados' => 100, 'rechazados' => 0]);

    Event::assertDispatchedTimes(VehiculoActualizoPosicion::class, 1);
    Event::assertDispatched(
        VehiculoActualizoPosicion::class,
        fn (VehiculoActualizoPosicion $evento): bool => $evento->vehiculo->is($this->vehiculo)
            && $evento->vehiculo->ultima_lat === -34.07
            && $evento->turno?->is($this->turno) === true,
    );

    expect(PosicionVehiculo::query()->count())->toBe(100);
});

it('el punto suelto sigue emitiendo una posición por punto', function () {
    Event::fake([VehiculoActualizoPosicion::class]);
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0672, 'longitud' => -70.7271])->assertOk();
    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0680, 'longitud' => -70.7280])->assertOk();

    Event::assertDispatchedTimes(VehiculoActualizoPosicion::class, 2);
});

it('un lote sin ningún punto válido no emite nada ni mueve el móvil', function () {
    Event::fake([VehiculoActualizoPosicion::class]);
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [['latitud' => 'x', 'longitud' => -70.7271]]])
        ->assertOk()
        ->assertExactJson(['aceptados' => 0, 'rechazados' => 1]);

    Event::assertNotDispatched(VehiculoActualizoPosicion::class);

    expect($this->vehiculo->refresh()->ultima_lat)->toBeNull();
});

/*
 * ---------------------------------------------------------------------------
 * «Dónde está ahora» no retrocede
 * ---------------------------------------------------------------------------
 */
it('un lote desordenado deja en vivo el punto de captura más reciente, no el último de la lista', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [
            puntoDeSeguimiento(10, -34.0610),
            puntoDeSeguimiento(300, -34.0620),
            puntoDeSeguimiento(120, -34.0630),
        ],
    ])->assertOk();

    $vehiculo = $this->vehiculo->refresh();

    expect($vehiculo->ultima_lat)->toBe(-34.0610)
        ->and($vehiculo->ultima_actualizacion->diffInSeconds(now()->subSeconds(10), true))->toBeLessThan(5.0)
        ->and(PosicionVehiculo::query()->count())->toBe(3);
});

it('un lote viejo no retrocede la posición en vivo ni su hora, y su recorrido se guarda igual', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    // Donde está la patrulla ahora, que es lo que el tablero muestra.
    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0672, 'longitud' => -70.7271])->assertOk();

    $horaEnVivo = $this->vehiculo->refresh()->ultima_actualizacion;

    Event::fake([VehiculoActualizoPosicion::class]);

    // Lo que la cola tenía guardado de hace media hora.
    $this->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [
            puntoDeSeguimiento(1800, -34.0800, -70.7400),
            puntoDeSeguimiento(1200, -34.0810, -70.7410),
            puntoDeSeguimiento(600, -34.0820, -70.7420),
        ],
    ])->assertOk()->assertExactJson(['aceptados' => 3, 'rechazados' => 0]);

    $vehiculo = $this->vehiculo->refresh();

    expect($vehiculo->ultima_lat)->toBe(-34.0672)
        ->and($vehiculo->ultima_lng)->toBe(-70.7271)
        ->and($vehiculo->ultima_actualizacion->equalTo($horaEnVivo))->toBeTrue()
        ->and(PosicionVehiculo::query()->count())->toBe(4);

    // La única difusión del lote lleva la posición vigente, no la del lote.
    Event::assertDispatchedTimes(VehiculoActualizoPosicion::class, 1);
    Event::assertDispatched(
        VehiculoActualizoPosicion::class,
        fn (VehiculoActualizoPosicion $evento): bool => $evento->vehiculo->ultima_lat === -34.0672,
    );
});

/*
 * Lote y punto suelto EN PARALELO sobre el mismo móvil. Cada petición lee el
 * móvil al empezar; el lote tarda más (valida cien puntos) y, cuando por fin
 * guarda, su copia en memoria todavía dice «sin posición». La condición «sólo
 * si es más nuevo» tiene que mirarse contra la base, no contra esa copia.
 */
it('un lote viejo que leyó el móvil ANTES de que entrara el punto en vivo tampoco lo retrocede', function () {
    $leidoPorElLote = Vehiculo::query()->findOrFail($this->vehiculo->id);

    // Mientras el lote validaba, la otra petición guardó la posición en vivo.
    Vehiculo::query()->findOrFail($this->vehiculo->id)->registrarPosicion(-34.0672, -70.7271, $this->turno);

    expect($leidoPorElLote->ultima_actualizacion)->toBeNull();

    $leidoPorElLote->registrarRastro([
        lecturaValidada([-34.0800, -70.7400], 1200),
        lecturaValidada([-34.0810, -70.7410], 600),
    ], $this->turno);

    $vehiculo = $this->vehiculo->refresh();

    expect($vehiculo->ultima_lat)->toBe(-34.0672)
        ->and($vehiculo->ultima_lng)->toBe(-70.7271)
        ->and(PosicionVehiculo::query()->count())->toBe(3);
});

it('el modelo que registró queda con la posición nueva en memoria, sin volver a leerlo', function () {
    $this->vehiculo->registrarRastro([
        lecturaValidada([-34.0610, -70.7271], 60),
        lecturaValidada([-34.0620, -70.7271], 20),
    ], $this->turno);

    expect($this->vehiculo->ultima_lat)->toBe(-34.0620)
        ->and($this->vehiculo->isDirty())->toBeFalse();
});

it('un rastro vacío no hace nada', function () {
    Event::fake([VehiculoActualizoPosicion::class]);

    $this->vehiculo->registrarRastro([], $this->turno);

    Event::assertNotDispatched(VehiculoActualizoPosicion::class);

    expect(PosicionVehiculo::query()->count())->toBe(0);
});

/*
 * ---------------------------------------------------------------------------
 * El cruce del límite comunal: sólo el estado final, y en vivo sólo si es reciente
 * ---------------------------------------------------------------------------
 */
it('el umbral de «en vivo» es el mismo con que el tablero deja de mostrar una posición al día', function () {
    expect(Vehiculo::CRUCE_EN_VIVO_HASTA_S)->toBe(EstadoDeSenal::RETRASADA_DESDE_S)
        ->and(Vehiculo::CRUCE_EN_VIVO_HASTA_S)->toBe(120);
});

it('un lote que sale de la comuna y vuelve no avisa ni anota ningún cruce', function () {
    conPosicionPrevia($this->vehiculo, $this->dentro);
    Event::fake([PatrullaCruzoLimiteComunal::class]);

    $this->vehiculo->registrarRastro([
        lecturaValidada($this->fuera, 90),
        lecturaValidada($this->dentro, 30),
    ], $this->turno);

    Event::assertNotDispatched(PatrullaCruzoLimiteComunal::class);

    expect(crucesEnLaBitacora())->toBe(0)
        // El recorrido completo, con la salida, queda en el rastro.
        ->and(PosicionVehiculo::query()->count())->toBe(2);
});

it('un lote al día que termina fuera avisa UNA vez y lo anota', function () {
    conPosicionPrevia($this->vehiculo, $this->dentro);
    Event::fake([PatrullaCruzoLimiteComunal::class]);

    $this->vehiculo->registrarRastro([
        lecturaValidada($this->dentro, 100),
        lecturaValidada($this->fuera, 60),
        lecturaValidada([-34.1720, -70.7420], 20),
    ], $this->turno);

    Event::assertDispatchedTimes(PatrullaCruzoLimiteComunal::class, 1);
    Event::assertDispatched(
        PatrullaCruzoLimiteComunal::class,
        fn (PatrullaCruzoLimiteComunal $evento): bool => $evento->codigoMovil === 'M-07'
            && $evento->sentido === SentidoDeCruceComunal::Salio,
    );

    expect(crucesEnLaBitacora())->toBe(1);
});

it('un lote atrasado que termina fuera lo anota en la bitácora, sin coordenadas, y NO avisa en vivo', function () {
    conPosicionPrevia($this->vehiculo, $this->dentro);
    Event::fake([PatrullaCruzoLimiteComunal::class]);

    $this->vehiculo->registrarRastro([
        lecturaValidada($this->fuera, 1800),
        lecturaValidada([-34.1720, -70.7420], 600),
    ], $this->turno);

    Event::assertNotDispatched(PatrullaCruzoLimiteComunal::class);

    $registro = Activity::query()->where('log_name', 'territorio')->latest('id')->first();

    expect(crucesEnLaBitacora())->toBe(1)
        ->and($registro?->properties->toArray())->toBe([
            'vehiculo_id' => $this->vehiculo->id,
            'codigo' => 'M-07',
            'sentido' => 'salio',
        ]);
});

it('justo en el umbral todavía es en vivo; pasado el umbral ya no', function () {
    conPosicionPrevia($this->vehiculo, $this->dentro);
    Event::fake([PatrullaCruzoLimiteComunal::class]);

    $this->travelTo(now()->startOfSecond());

    // Pasado el umbral por un segundo: se anota, no se avisa.
    $this->vehiculo->registrarRastro([lecturaValidada($this->fuera, Vehiculo::CRUCE_EN_VIVO_HASTA_S + 1)], $this->turno);

    Event::assertNotDispatched(PatrullaCruzoLimiteComunal::class);

    // Justo en el umbral: se avisa.
    $this->vehiculo->registrarRastro([lecturaValidada($this->dentro, Vehiculo::CRUCE_EN_VIVO_HASTA_S)], $this->turno);

    Event::assertDispatchedTimes(PatrullaCruzoLimiteComunal::class, 1);

    expect(crucesEnLaBitacora())->toBe(2);
});

it('el punto suelto sigue la misma regla: atrasado se anota, al día además avisa', function () {
    conPosicionPrevia($this->vehiculo, $this->dentro);
    Event::fake([PatrullaCruzoLimiteComunal::class]);

    // Un teléfono sin actualizar vaciando su cola de a un punto.
    $this->vehiculo->registrarPosicion($this->fuera[0], $this->fuera[1], $this->turno, now()->subMinutes(10));

    Event::assertNotDispatched(PatrullaCruzoLimiteComunal::class);
    expect(crucesEnLaBitacora())->toBe(1);

    // El punto en vivo de siempre, sin hora de captura.
    $this->vehiculo->registrarPosicion($this->dentro[0], $this->dentro[1], $this->turno);

    Event::assertDispatchedTimes(PatrullaCruzoLimiteComunal::class, 1);
    Event::assertDispatched(
        PatrullaCruzoLimiteComunal::class,
        fn (PatrullaCruzoLimiteComunal $evento): bool => $evento->sentido === SentidoDeCruceComunal::Volvio,
    );

    expect(crucesEnLaBitacora())->toBe(2);
});
```

**Paso 2 — registrar el rojo:**

```bash
bash "$S/verificar.sh" rastro-seguimiento 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/RastroDelLoteEnVivoTest.php'
```

Esperado: falla «un lote de cien puntos emite UNA sola posición» (salen cien), «un lote viejo no retrocede…» (salen tres difusiones) y todos los que llaman a `registrarRastro()` o leen `Vehiculo::CRUCE_EN_VIVO_HASTA_S` (no existen). `verificar.sh` registra el rojo y sale 0.

**Paso 3 — el código.**

`app/Models/Vehiculo.php` — la constante, encima del docblock de `VENCE_PRONTO_DIAS` (`:67-68`):

```php
    /**
     * Hasta cuántos segundos de antigüedad un cruce del límite comunal se avisa
     * EN VIVO a la sala.
     *
     * Es el mismo umbral con que el tablero deja de mostrar una posición como
     * «al día» (`EstadoDeSenal::RETRASADA_DESDE_S`, 120 s: la app reporta cada
     * 15-20 s, así que son seis lecturas perdidas). Un punto más viejo viene de
     * la cola del teléfono: su cruce se anota en la bitácora, pero avisarlo a
     * la sala lo haría pasar por algo que está ocurriendo ahora.
     */
    public const int CRUCE_EN_VIVO_HASTA_S = EstadoDeSenal::RETRASADA_DESDE_S;
```

`app/Models/Vehiculo.php` — desde la firma de `registrarPosicion()` (`:344`) hasta el final de la clase, reemplazar por lo siguiente. El docblock que hoy está ENCIMA de `registrarPosicion()` se conserva tal cual. No hace falta ninguna importación nueva (`Carbon`, `InvalidArgumentException`, `EstadoDeSenal`, `AvisoEnVivo` y los eventos ya están importados; `PosicionVehiculo` vive en el mismo espacio de nombres).

```php
    public function registrarPosicion(float $latitud, float $longitud, ?Turno $turno = null, ?Carbon $capturadoEn = null, ?int $bateria = null): void
    {
        $this->registrarRastro([
            ['latitud' => $latitud, 'longitud' => $longitud, 'capturado_en' => $capturadoEn, 'bateria' => $bateria],
        ], $turno);
    }

    /**
     * Varias lecturas del GPS de una vez: el lote que la app guardó sin señal
     * (`POST ubicacion/lote`) y, con una sola, el punto suelto de siempre.
     *
     * Antes el lote llamaba a `registrarPosicion()` por punto: cien puntos eran
     * cien `refresh()`, cien difusiones a Reverb y un aviso de cruce del límite
     * comunal por cada cruce viejo, como si estuviera pasando ahora (auditoría
     * de la rama del rastro, 17-nov-2026). Acá, por llamada:
     *
     * - el rastro se guarda EN BLOQUE (un `upsert`; ver
     *   `PosicionVehiculo::LECTURA_UNICA`): ningún punto se pierde y un reenvío
     *   no lo duplica;
     * - `ultima_*` se mueve UNA vez, al punto de captura más reciente, y sólo
     *   si es más nuevo que lo que la base tiene AHORA (ver
     *   `avanzarLaPosicionEnVivo()`);
     * - el cruce del límite comunal se evalúa UNA vez, entre el estado de antes
     *   y el del punto final: lo que pasó en medio queda en el rastro;
     * - sale UNA difusión de posición.
     *
     * No abre transacción: el lote la abre en el controlador (todo o nada) y
     * el punto suelto nunca la tuvo.
     *
     * @param  list<array{latitud: float, longitud: float, capturado_en: Carbon|null, bateria: int|null}>  $puntos
     */
    public function registrarRastro(array $puntos, ?Turno $turno = null): void
    {
        if ($puntos === []) {
            return;
        }

        $ahora = now();
        $conductorId = $turno?->conductor()?->id;
        $filas = [];

        foreach ($puntos as $punto) {
            $bateria = $punto['bateria'];

            if ($bateria !== null && ($bateria < 0 || $bateria > 100)) {
                throw new InvalidArgumentException("La batería va de 0 a 100; llegó {$bateria}.");
            }

            $marca = $punto['capturado_en'] ?? $ahora;

            // `registrado_en` es la hora de la LECTURA del GPS; `created_at`
            // queda con la de la inserción. Se guarda quién conducía porque el
            // móvil cambia de dotación.
            $filas[] = [
                'vehiculo_id' => $this->id,
                'turno_id' => $turno?->id,
                'user_id' => $conductorId,
                'latitud' => $punto['latitud'],
                'longitud' => $punto['longitud'],
                'registrado_en' => $marca,
                'bateria' => $bateria,
            ];
        }

        // El más reciente por hora de CAPTURA, no el último de la lista. A
        // igual hora gana el que viene después, como siempre.
        $masReciente = $filas[0];

        foreach ($filas as $fila) {
            if ($fila['registrado_en']->greaterThanOrEqualTo($masReciente['registrado_en'])) {
                $masReciente = $fila;
            }
        }

        // El rastro histórico va aparte del estado operativo y se guarda
        // SIEMPRE, también el de un lote viejo: el recorrido no se pierde. Va
        // antes de mover `ultima_*` para que, dentro de la transacción del
        // lote, un fallo al mover la posición no deje puntos guardados.
        PosicionVehiculo::query()->upsert($filas, PosicionVehiculo::LECTURA_UNICA, ['updated_at']);

        $this->avanzarLaPosicionEnVivo($masReciente['latitud'], $masReciente['longitud'], $masReciente['registrado_en'], $masReciente['bateria'], $turno);

        AvisoEnVivo::intentar(
            fn () => VehiculoActualizoPosicion::dispatch($this->refresh(), $turno),
            "posición del móvil {$this->codigo}",
        );
    }

    /**
     * Mueve «dónde está ahora» sólo si la lectura es más nueva que la que hay.
     *
     * La condición va DENTRO del `UPDATE`, contra lo que la base tiene en ese
     * instante, y no contra este modelo: un lote y un punto suelto del mismo
     * móvil pueden entrar a la vez, y el lote leyó el móvil antes de validar
     * sus cien puntos. Comparando en memoria, ese lote viejo pisaba la posición
     * en vivo que la otra petición acababa de guardar: el marcador del tablero
     * retrocedía y el pánico sin GPS salía con una posición equivocada.
     */
    private function avanzarLaPosicionEnVivo(float $latitud, float $longitud, Carbon $marca, ?int $bateria, ?Turno $turno): void
    {
        // La posición de antes, para el cruce del límite comunal: también la
        // que hay en la base ahora, no la que este modelo leyó.
        $anterior = static::query()->whereKey($this->getKey())->first(['id', 'ultima_lat', 'ultima_lng']);

        $vigente = [
            'ultima_lat' => $latitud,
            'ultima_lng' => $longitud,
            'ultima_actualizacion' => $marca,
            'ultima_bateria' => $bateria,
        ];

        $avanzo = static::query()
            ->whereKey($this->getKey())
            ->where(function ($consulta) use ($marca): void {
                $consulta->whereNull('ultima_actualizacion')->orWhere('ultima_actualizacion', '<=', $marca);
            })
            ->update($vigente);

        if ($avanzo === 0) {
            return;
        }

        // El modelo en memoria queda igual que la base: quien llama lo sigue
        // leyendo (la demo conduce desde `ultima_lat`).
        $this->forceFill($vigente)->syncOriginal();

        $this->avisarSiCruzoElLimiteComunal($turno, $anterior?->ultima_lat, $anterior?->ultima_lng, $latitud, $longitud, $marca);
    }

    /**
     * Backlog «Geocercas»: avisa a la central cuando una patrulla EN TURNO
     * ABIERTO cruza el límite comunal real -nunca en cada posición, solo en
     * el CAMBIO de estado-.
     *
     * No hace falta persistir un booleano «¿está dentro?»: `$latitudAnterior`/
     * `$longitudAnterior` YA son ese estado -son la posición anterior a la que
     * `avanzarLaPosicionEnVivo()` acaba de sobrescribir-. Sin una posición
     * anterior (móvil que reporta por primera vez) no hay «antes» con el que
     * comparar, así que no es un cruce.
     *
     * `$marca` es la hora de captura del punto que cambió el estado. El cruce
     * se anota SIEMPRE en la bitácora (es un hecho del turno), pero a la sala
     * sólo se le avisa si el punto está «al día» (`CRUCE_EN_VIVO_HASTA_S`): un
     * recorrido que llega atrasado no puede sonar como si pasara ahora.
     */
    private function avisarSiCruzoElLimiteComunal(
        ?Turno $turno,
        ?float $latitudAnterior,
        ?float $longitudAnterior,
        float $latitud,
        float $longitud,
        Carbon $marca,
    ): void {
        if ($turno === null || ! $turno->estado->estaAbierto()) {
            return;
        }

        if ($latitudAnterior === null || $longitudAnterior === null) {
            return;
        }

        $limite = app(LimiteComunal::class);
        $estabaDentro = $limite->contiene($latitudAnterior, $longitudAnterior);
        $estaDentro = $limite->contiene($latitud, $longitud);

        if ($estabaDentro === $estaDentro) {
            return;
        }

        $sentido = $estaDentro ? SentidoDeCruceComunal::Volvio : SentidoDeCruceComunal::Salio;

        // Sin coordenadas: la bitácora del cruce dice QUÉ móvil y hacia dónde,
        // nunca dónde estaba -es la misma regla de minimización que el resto
        // de la cadena de custodia (Ley 21.719)-.
        activity('territorio')
            ->performedOn($turno)
            ->withProperties([
                'vehiculo_id' => $this->id,
                'codigo' => $this->codigo,
                'sentido' => $sentido->value,
            ])
            ->log('cruce_limite_comunal');

        if ($marca->lessThan(now()->subSeconds(self::CRUCE_EN_VIVO_HASTA_S))) {
            return;
        }

        AvisoEnVivo::intentar(
            fn () => PatrullaCruzoLimiteComunal::dispatch($this->codigo, $sentido),
            "cruce de límite comunal del móvil {$this->codigo}",
        );
    }
}
```

`app/Http/Controllers/Api/PatrulleroController.php`, en `ubicacionLote()` — reemplazar desde la transacción (`:703`) hasta el `return` (`:742`). La validación de la forma del lote, el tope de bytes y las líneas que resuelven `$turno`, `$vehiculo`, `$reglas` y `$puntos` no se tocan.

Antes:

```php
        [$aceptados, $rechazados] = DB::transaction(function () use ($puntos, $reglas, $turno, $vehiculo): array {
            $aceptados = 0;
            $rechazados = 0;

            foreach ($puntos as $punto) {
                $validador = Validator::make($punto, $reglas);

                if ($validador->fails()) {
                    $rechazados++;

                    continue;
                }

                $datos = $validador->validated();

                try {
                    $capturadoEn = isset($datos['capturado_en'])
                        ? $this->marcaDeCaptura((string) $datos['capturado_en'], $turno)
                        : null;
                } catch (ValidationException) {
                    $rechazados++;

                    continue;
                }

                $vehiculo?->registrarPosicion(
                    (float) $datos['latitud'],
                    (float) $datos['longitud'],
                    $turno,
                    $capturadoEn,
                    $this->bateriaReportada($punto['bateria'] ?? null),
                );

                $aceptados++;
            }

            return [$aceptados, $rechazados];
        });

        return response()->json(['aceptados' => $aceptados, 'rechazados' => $rechazados]);
```

Después:

```php
        // Primero se separa lo válido de lo rechazado, SIN tocar la base; después
        // entra todo junto. El móvil recibe el lote entero de una vez
        // (`Vehiculo::registrarRastro()`): un guardado en bloque, una sola
        // posición en vivo y una sola difusión, no cien.
        $validos = [];
        $rechazados = 0;

        foreach ($puntos as $punto) {
            $validador = Validator::make($punto, $reglas);

            if ($validador->fails()) {
                $rechazados++;

                continue;
            }

            $datos = $validador->validated();

            try {
                $capturadoEn = isset($datos['capturado_en'])
                    ? $this->marcaDeCaptura((string) $datos['capturado_en'], $turno)
                    : null;
            } catch (ValidationException) {
                $rechazados++;

                continue;
            }

            $validos[] = [
                'latitud' => (float) $datos['latitud'],
                'longitud' => (float) $datos['longitud'],
                'capturado_en' => $capturadoEn,
                'bateria' => $this->bateriaReportada($punto['bateria'] ?? null),
            ];
        }

        // Todo o nada: si el guardado falla a medias no queda ningún punto ni
        // se mueve la posición en vivo.
        DB::transaction(function () use ($validos, $turno, $vehiculo): void {
            $vehiculo?->registrarRastro($validos, $turno);
        });

        return response()->json(['aceptados' => count($validos), 'rechazados' => $rechazados]);
```

En el docblock de `ubicacionLote()`, el último párrafo («Todo o nada: …») se deja como está: sigue siendo cierto.

**Paso 4 — verificación (uno por uno, cada uno debe terminar en `exit=0`):**

```bash
./vendor/bin/pint app/Models/Vehiculo.php app/Http/Controllers/Api/PatrulleroController.php tests/Feature/RastroDelLoteEnVivoTest.php
bash "$S/verificar.sh" rastro-seguimiento 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/RastroDelLoteEnVivoTest.php tests/Feature/RastroPorLotesTest.php tests/Feature/RastroSinDuplicadosTest.php'
bash "$S/verificar.sh" rastro-seguimiento 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CruceDeLimiteComunalTest.php tests/Feature/RastroGpsTest.php tests/Feature/RastroConMarcaDeTiempoTest.php tests/Feature/BateriaEnLaUbicacionTest.php tests/Feature/BateriaDeLaPosicionTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php tests/Feature/CruceClienteServidorTerrenoTest.php tests/Feature/KilometrajePorGpsTest.php tests/Feature/TiempoRealTest.php tests/Feature/DespachoSinAvisosTest.php tests/Feature/ApiPatrulleroTest.php tests/Feature/EstimadorDeLlegadaTest.php tests/Feature/RutaAlIncidenteTest.php tests/Feature/PanicoNoSeAsignaASiMismoTest.php'
bash "$S/verificar.sh" rastro-seguimiento 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DemoPrepararContextoTest.php tests/Feature/DemoMoverFlotaTest.php tests/Feature/SimuladorDeTurnoTest.php tests/Feature/Demo tests/Feature/Consola/LlegadasDeLaSalaTest.php tests/Feature/Consola/MapaDeLaSalaTest.php tests/Feature/Consola/AccionesDeSalaTest.php tests/Feature/Panel/AuditoriaEnEspanolTest.php'
bash "$S/verificar.sh" rastro-seguimiento 2 './vendor/bin/pint --test app/Models/Vehiculo.php app/Http/Controllers/Api/PatrulleroController.php tests/Feature/RastroDelLoteEnVivoTest.php'
bash "$S/verificar.sh" rastro-seguimiento 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Models/Vehiculo.php app/Http/Controllers/Api/PatrulleroController.php'
bash "$S/verificar.sh" rastro-seguimiento 2 'test -z "$(git diff 11f6597f8ee70113083ecd2ee72d150d281f262f -- app routes config | grep -E "^\+.*(Log::|logger\(|error_log)")"'
```

- Si PHPStan objeta un tipo de los fragmentos (por ejemplo el del cierre de `where()`), se corrige el tipo sin cambiar el comportamiento: mandan los tests.
- El último comando comprueba que el cambio no agrega ninguna escritura al log.

**Paso 5 — commit:**

```bash
git add -- tests/Feature/RastroDelLoteEnVivoTest.php
git commit --only -m "fix(terreno): un lote del rastro mueve el móvil una vez y emite una sola difusión" -m "Cien puntos eran cien refrescos, cien difusiones a Reverb y un aviso de cruce del límite comunal por cada cruce viejo. El lote se guarda en bloque, la posición en vivo avanza una vez y sólo si es más nueva que la de la base, y el cruce se avisa en vivo sólo si su punto está al día; el atrasado queda en la bitácora." -- tests/Feature/RastroDelLoteEnVivoTest.php app/Models/Vehiculo.php app/Http/Controllers/Api/PatrulleroController.php
```

**Criterios de aceptación:**

- Un lote de cien puntos: cien filas, una difusión, `ultima_*` en el punto de captura más reciente.
- Un lote viejo no cambia `ultima_lat`, `ultima_lng` ni `ultima_actualizacion`, tampoco con el modelo leído antes del punto en vivo; su recorrido se guarda.
- Un lote que sale y vuelve no anota ni avisa cruce; uno al día que termina del otro lado avisa una vez; uno atrasado sólo lo anota. El punto suelto sigue la misma regla.
- `CruceDeLimiteComunalTest`, `RastroPorLotesTest` y los tests de la demo siguen en verde sin tocarlos.


## Tarea 3: el cupo corre antes de mirar el turno (y el tope de 300 por minuto, ejercido de verdad)

**Archivos:**

- Nuevo: `tests/Feature/CupoDeTerrenoSinTurnoTest.php`
- Modificar: `routes/api.php` (el orden del middleware de los dos grupos de `/api/patrullero` con turno, `:129` y `:137`)

**Contrato:**

- En los dos grupos, la pila declarada queda `[ExigirVersionMinimaDeTerreno, 'auth:sanctum', 'throttle:…', SoloHabilidadDeTerreno, SoloPatrulleroConTurno]`. Los limitadores (`AppServiceProvider`), sus topes y sus llaves por usuario no cambian.
- Un 403 por falta de habilidad o de turno gasta cupo: 300 por minuto en `ubicacion`, 30 en `ubicacion/lote`, 120 en el resto.
- No se toca `bootstrap/app.php`: la lista de prioridad de Laravel ya deja el `throttle` detrás de la autenticación y no lo mueve respecto de los dos middleware propios (el test lo mide sobre la pila ordenada).

**Paso 1 — el test, completo (crear `tests/Feature/CupoDeTerrenoSinTurnoTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Http\Middleware\SoloHabilidadDeTerreno;
use App\Http\Middleware\SoloPatrulleroConTurno;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Auth\Middleware\Authenticate;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Routing\Middleware\ThrottleRequests;
use Illuminate\Support\Facades\Route;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

/*
 * EL CUPO CORRE ANTES DE MIRAR EL TURNO.
 *
 * `SoloPatrulleroConTurno` cortaba con 403 ANTES de que el `throttle` contara
 * la petición: un token válido sin turno abierto (un patrullero que ya cerró,
 * o un token robado fuera de horario) podía martillar la API sin ningún
 * límite, y cada golpe cuesta la consulta del turno (auditoría de la rama del
 * rastro, 17-nov-2026).
 *
 * El contrato: en `/api/patrullero/*` el cupo va justo después de autenticar
 * -necesita al usuario para su llave- y antes de exigir habilidad y turno. Un
 * 403 también gasta cupo.
 *
 * Y de paso se ejerce de verdad el tope del punto suelto: `CuposDeTerreno
 * SeparadosTest` sólo leía la cabecera `X-RateLimit-Limit: 300`.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->sinTurno = User::factory()->create();
    $this->sinTurno->assignRole(Roles::PATRULLERO);
});

it('400 POST seguidos sin turno abierto: los primeros 300 reciben 403 y el resto 429', function () {
    Sanctum::actingAs($this->sinTurno, ['terreno']);

    $estados = [];

    foreach (range(1, 400) as $i) {
        $estados[] = $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0672, 'longitud' => -70.7271])->status();
    }

    expect(array_slice($estados, 0, 300))->each->toBe(403)
        ->and(array_slice($estados, 300))->each->toBe(429)
        ->and(array_slice($estados, 300))->toHaveCount(100);
});

it('sin turno abierto cada cupo corta en su tope, con el 429 en español y Retry-After', function (string $ruta, array $cuerpo, int $tope) {
    Sanctum::actingAs($this->sinTurno, ['terreno']);

    foreach (range(1, $tope) as $i) {
        $this->postJson($ruta, $cuerpo)->assertForbidden();
    }

    $cortada = $this->postJson($ruta, $cuerpo)->assertStatus(429);

    expect((int) $cortada->headers->get('Retry-After'))->toBeGreaterThan(0)->toBeLessThanOrEqual(60)
        ->and((string) $cortada->json('message'))->toContain('central')
        ->and((string) $cortada->json('message'))->not->toContain('Too Many');
})->with([
    'el lote: 30 por minuto' => ['/api/patrullero/ubicacion/lote', ['puntos' => [['latitud' => -34.0672, 'longitud' => -70.7271]]], 30],
    'las acciones: 120 por minuto' => ['/api/patrullero/disponibilidad', ['disponible' => true], 120],
]);

it('un token sin la habilidad de terreno también gasta cupo antes del 403', function () {
    Sanctum::actingAs($this->sinTurno, ['otra-habilidad']);

    foreach (range(1, 30) as $i) {
        $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [['latitud' => -34.0672, 'longitud' => -70.7271]]])->assertForbidden();
    }

    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [['latitud' => -34.0672, 'longitud' => -70.7271]]])->assertStatus(429);
});

it('sin turno la lectura del turno sigue respondiendo, dentro de su cupo', function () {
    Sanctum::actingAs($this->sinTurno, ['terreno']);

    $this->getJson('/api/patrullero/turno')
        ->assertOk()
        ->assertHeader('X-RateLimit-Limit', 120)
        ->assertHeader('X-RateLimit-Remaining', 119);
});

/*
 * El tope de 300 puntos sueltos por minuto, ejercido de verdad y con turno
 * abierto: entran los 300, el 301 recibe 429, y ni el lote ni las acciones del
 * mismo patrullero se enteran.
 */
it('con turno abierto entran 300 puntos sueltos por minuto y el 301 recibe 429', function () {
    Turno::abrir([[$this->sinTurno, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);

    Sanctum::actingAs($this->sinTurno, ['terreno']);

    foreach (range(1, 300) as $i) {
        $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0672, 'longitud' => -70.7271])->assertOk();
    }

    $cortado = $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0672, 'longitud' => -70.7271])->assertStatus(429);

    expect((int) $cortado->headers->get('Retry-After'))->toBeGreaterThan(0)->toBeLessThanOrEqual(60)
        ->and((string) $cortado->json('message'))->toContain('central');

    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [['latitud' => -34.0672, 'longitud' => -70.7271]]])->assertOk();
    $this->getJson('/api/patrullero/turno')->assertOk();
});

/*
 * Sobre la pila YA ORDENADA por la prioridad de Laravel, como
 * `VersionMinimaDeTerrenoTest`: declarar el orden en la ruta no alcanza si la
 * lista de prioridad lo cambia.
 */
it('en la pila ordenada el cupo va después de autenticar y antes de exigir habilidad y turno', function (string $nombre) {
    $ruta = Route::getRoutes()->getByName($nombre);

    expect($ruta)->not->toBeNull($nombre);

    $pila = array_values(array_filter(app('router')->gatherRouteMiddleware($ruta), 'is_string'));

    $autenticacion = collect($pila)->search(fn (string $m): bool => str_starts_with($m, Authenticate::class));
    $tope = collect($pila)->search(fn (string $m): bool => str_starts_with($m, ThrottleRequests::class));
    $habilidad = array_search(SoloHabilidadDeTerreno::class, $pila, true);
    $turno = array_search(SoloPatrulleroConTurno::class, $pila, true);

    expect($autenticacion)->toBeInt($nombre)
        ->and($tope)->toBeInt($nombre)
        ->and($habilidad)->toBeInt($nombre)
        ->and($turno)->toBeInt($nombre)
        ->and($autenticacion)->toBeLessThan($tope, $nombre)
        ->and($tope)->toBeLessThan($habilidad, $nombre)
        ->and($tope)->toBeLessThan($turno, $nombre);
})->with([
    'api.patrullero.ubicacion',
    'api.patrullero.ubicacion.lote',
    'api.patrullero.turno',
    'api.patrullero.turno.cerrar',
    'api.patrullero.panico',
    'api.patrullero.disponibilidad',
]);
```

**Paso 2 — registrar el rojo:**

```bash
bash "$S/verificar.sh" rastro-seguimiento 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CupoDeTerrenoSinTurnoTest.php'
```

Esperado: fallan «400 POST seguidos sin turno» (los 400 reciben 403), los dos casos de «cada cupo corta en su tope», «un token sin la habilidad…» y los seis de la pila ordenada. «Con turno abierto entran 300…» y «sin turno la lectura del turno…» ya pasan: cubren huecos de la suite, no un defecto. `verificar.sh` registra el rojo y sale 0.

**Paso 3 — el código.** `routes/api.php`, dos líneas.

Grupo del rastro (`:129`):

Antes:

```php
Route::middleware([ExigirVersionMinimaDeTerreno::class, 'auth:sanctum', SoloHabilidadDeTerreno::class, SoloPatrulleroConTurno::class, 'throttle:terreno-rastro'])
```

Después:

```php
/*
 * El cupo va justo después de autenticar -necesita al usuario para su llave- y
 * ANTES de exigir habilidad y turno: un token válido sin turno abierto recibía
 * 403 sin gastar cupo y podía martillar sin límite (CupoDeTerrenoSinTurnoTest).
 */
Route::middleware([ExigirVersionMinimaDeTerreno::class, 'auth:sanctum', 'throttle:terreno-rastro', SoloHabilidadDeTerreno::class, SoloPatrulleroConTurno::class])
```

Grupo de las acciones (`:137`):

Antes:

```php
Route::middleware([ExigirVersionMinimaDeTerreno::class, 'auth:sanctum', SoloHabilidadDeTerreno::class, SoloPatrulleroConTurno::class, 'throttle:terreno-acciones'])
```

Después:

```php
// El mismo orden que el grupo del rastro: el cupo antes de habilidad y turno.
Route::middleware([ExigirVersionMinimaDeTerreno::class, 'auth:sanctum', 'throttle:terreno-acciones', SoloHabilidadDeTerreno::class, SoloPatrulleroConTurno::class])
```

En el comentario del grupo del rastro (`:119-128`), la frase «El resto de la pila es idéntico: versión mínima, token, habilidad y turno abierto.» se deja: sigue siendo cierta.

**Paso 4 — verificación (uno por uno, cada uno debe terminar en `exit=0`):**

```bash
./vendor/bin/pint routes/api.php tests/Feature/CupoDeTerrenoSinTurnoTest.php
bash "$S/verificar.sh" rastro-seguimiento 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CupoDeTerrenoSinTurnoTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php tests/Feature/RastroPorLotesTest.php'
bash "$S/verificar.sh" rastro-seguimiento 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/VersionMinimaDeTerrenoTest.php tests/Feature/AbilidadesTokenTerrenoTest.php tests/Feature/ApiPatrulleroTest.php tests/Feature/CaducidadDeTokensTest.php tests/Feature/VidaDelTokenDeTerrenoTest.php tests/Feature/TokenAppTerrenoTest.php'
bash "$S/verificar.sh" rastro-seguimiento 3 'test "$(grep -c "^Route::middleware.*auth:sanctum., .throttle:terreno-rastro., SoloHabilidadDeTerreno::class, SoloPatrulleroConTurno::class" routes/api.php)" = 1 && test "$(grep -c "^Route::middleware.*auth:sanctum., .throttle:terreno-acciones., SoloHabilidadDeTerreno::class, SoloPatrulleroConTurno::class" routes/api.php)" = 1'
bash "$S/verificar.sh" rastro-seguimiento 3 './vendor/bin/pint --test routes/api.php tests/Feature/CupoDeTerrenoSinTurnoTest.php'
```

**Paso 5 — commit:**

```bash
git add -- tests/Feature/CupoDeTerrenoSinTurnoTest.php
git commit --only -m "fix(terreno): el cupo de la API corre antes de exigir habilidad y turno" -m "Sin turno abierto la API cortaba con 403 antes de contar la petición: un token válido podía martillar sin límite. El throttle pasa justo después de autenticar, así que el 403 también gasta cupo." -- tests/Feature/CupoDeTerrenoSinTurnoTest.php routes/api.php
```

**Criterios de aceptación:**

- 400 `POST ubicacion` sin turno: 300 con 403 y 100 con 429. El lote corta en 30 y las acciones en 120.
- Con turno, entran 300 puntos sueltos por minuto y el 301 recibe 429, sin tocar el cupo del lote ni el de acciones.
- `GET turno` sin turno sigue respondiendo 200.
- `CuposDeTerrenoSeparadosTest`, `RastroPorLotesTest` y `VersionMinimaDeTerrenoTest` siguen en verde sin tocarlos.


## Tarea 4: la app cuenta y avisa los puntos que la central rechazó dentro de un lote; CHANGELOG

**Archivos:**

- Nuevo: `resources/app-terreno/rastro-lote-rechazados.test.ts`
- Modificar: `resources/app-terreno/api.js` (sólo dentro de `entregarElRastro()` y dos funciones nuevas justo debajo)
- Modificar: `CHANGELOG.md`

**Contrato:**

- Tras un `POST ubicacion/lote` con 200, los puntos salen de la cola como hoy, pero `rechazados` (un entero entre 0 y los que viajaron) se suma a `descartadas` y NO a `enviadas`.
- Por vaciado hay UN aviso en `mensajesDescartados`, con el total: «La central no aceptó N puntos del recorrido.» (singular con 1). La pantalla ya lo muestra como aviso urgente (`turno.ts`, `anotarSincronizacion()`), igual que el rechazo del punto suelto.
- Una respuesta sin `rechazados`, o con uno que no es un entero positivo, vale 0.
- **El cambio queda entero dentro de `entregarElRastro()` (`api.js:808-859`) y debajo de ella.** No se toca la línea que crea `cuenta` (`api.js:695`), ni `entregarUna()`, ni `entregarLoPendiente()`, ni `api.d.ts`, ni `turno.ts`: el plan `evidencia-sin-senal` reescribe esas zonas después de este y no debe chocar.

**Paso 1 — el test, completo (crear `resources/app-terreno/rastro-lote-rechazados.test.ts`):**

```ts
/**
 * @vitest-environment node
 *
 * LO QUE LA CENTRAL RECHAZA DENTRO DE UN LOTE SE CUENTA Y SE AVISA.
 *
 * `POST ubicacion/lote` responde 200 con `{ aceptados, rechazados }`: un punto
 * inválido no tumba el lote, la central lo cuenta y guarda los demás. La app
 * quitaba de la cola TODOS los puntos del lote y los sumaba como enviados, así
 * que un punto rechazado desaparecía sin que nadie lo supiera. Con el punto
 * suelto eso nunca pasó: su 422 se cuenta en `descartadas` y se avisa.
 *
 * Lo que se mide acá, contra `api.js` de verdad y con `fetch` falso:
 *
 * - los rechazados del lote van a `descartadas`, no a `enviadas`;
 * - el patrullero recibe UN aviso por vaciado, con el total;
 * - una respuesta sin cuenta (o con una cuenta absurda) no inventa descartes
 *   ni descuenta más puntos de los que viajaron.
 */
import { beforeEach, describe, expect, it } from 'vitest';

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.has(clave) ? (this.#datos.get(clave) as string) : null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }
}

(globalThis as Record<string, unknown>).window = {
    localStorage: new AlmacenDePrueba(),
    addEventListener(): void {},
    removeEventListener(): void {},
};

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { encolar, guardarServidor, guardarToken, leerCola, olvidarCola, olvidarEsperas, vaciarCola } = await import('./api.js');

/** Lo que la central contesta a cada lote, en orden; agotada la lista, `{}`. */
function centralQueResponde(...cuerpos: unknown[]): string[] {
    const rutas: string[] = [];
    let lotes = 0;

    (globalThis as Record<string, unknown>).fetch = async (url: string) => {
        const ruta = String(url).replace(/^.*\/api\/patrullero\//, '');

        rutas.push(ruta);

        const cuerpo = ruta === 'ubicacion/lote' ? (cuerpos[lotes++] ?? {}) : {};

        return {
            ok: true,
            status: 200,
            headers: { get: () => null },
            json: async () => cuerpo,
        };
    };

    return rutas;
}

async function encolarPuntos(cuantos: number): Promise<void> {
    for (let n = 0; n < cuantos; n++) {
        await encolar({
            ruta: 'ubicacion',
            cuerpo: JSON.stringify({ latitud: -34.06 - n / 100000, longitud: -70.72, capturado_en: new Date(1_800_000_000_000 + n * 1000).toISOString() }),
        });
    }
}

beforeEach(async () => {
    (globalThis as Record<string, unknown>).window = {
        localStorage: new AlmacenDePrueba(),
        addEventListener(): void {},
        removeEventListener(): void {},
    };

    await olvidarCola();
    olvidarEsperas();

    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');
});

describe('los puntos que la central rechaza dentro de un lote', () => {
    it('se cuentan como descartados, no como enviados, y se avisan', async () => {
        await encolarPuntos(5);

        const rutas = centralQueResponde({ aceptados: 3, rechazados: 2 });
        const resultado = await vaciarCola();

        expect(rutas).toEqual(['ubicacion/lote']);
        expect(resultado).toMatchObject({
            enviadas: 3,
            descartadas: 2,
            mensajesDescartados: ['La central no aceptó 2 puntos del recorrido.'],
            pendientes: 0,
        });
        expect(await leerCola()).toEqual([]);
    });

    it('un solo punto rechazado se dice en singular', async () => {
        await encolarPuntos(4);

        centralQueResponde({ aceptados: 3, rechazados: 1 });

        const resultado = await vaciarCola();

        expect(resultado).toMatchObject({ enviadas: 3, descartadas: 1, mensajesDescartados: ['La central no aceptó 1 punto del recorrido.'] });
    });

    it('con varios lotes hay UN aviso, con el total', async () => {
        await encolarPuntos(250);

        const rutas = centralQueResponde({ aceptados: 99, rechazados: 1 }, { aceptados: 100, rechazados: 0 }, { aceptados: 47, rechazados: 3 });
        const resultado = await vaciarCola();

        expect(rutas).toEqual(['ubicacion/lote', 'ubicacion/lote', 'ubicacion/lote']);
        expect(resultado).toMatchObject({
            enviadas: 246,
            descartadas: 4,
            mensajesDescartados: ['La central no aceptó 4 puntos del recorrido.'],
            pendientes: 0,
        });
    });

    it('un lote sin rechazos no avisa nada', async () => {
        await encolarPuntos(5);

        centralQueResponde({ aceptados: 5, rechazados: 0 });

        const resultado = await vaciarCola();

        expect(resultado).toMatchObject({ enviadas: 5, descartadas: 0, mensajesDescartados: [], pendientes: 0 });
    });

    it('una respuesta sin cuenta no inventa descartes', async () => {
        for (const cuerpo of [{}, { rechazados: null }, { rechazados: 'dos' }, { rechazados: -3 }, { rechazados: 1.5 }]) {
            await olvidarCola();
            await encolarPuntos(5);

            centralQueResponde(cuerpo);

            const resultado = await vaciarCola();

            expect(resultado, JSON.stringify(cuerpo)).toMatchObject({ enviadas: 5, descartadas: 0, mensajesDescartados: [] });
        }
    });

    it('una cuenta mayor que el lote no descuenta más puntos de los que viajaron', async () => {
        await encolarPuntos(5);

        centralQueResponde({ aceptados: 0, rechazados: 999 });

        const resultado = await vaciarCola();

        expect(resultado).toMatchObject({ enviadas: 0, descartadas: 5, mensajesDescartados: ['La central no aceptó 5 puntos del recorrido.'] });
    });
});
```

**Paso 2 — registrar el rojo:**

```bash
bash "$S/verificar.sh" rastro-seguimiento 4 --rojo 'npx vitest run resources/app-terreno/rastro-lote-rechazados.test.ts'
```

Esperado: fallan cuatro de los seis casos (los rechazados salen como `enviadas` y no hay aviso); «un lote sin rechazos…» y «una respuesta sin cuenta…» ya pasan. `verificar.sh` registra el rojo y sale 0.

**Paso 3 — el código.** `resources/app-terreno/api.js`, tres ediciones dentro de `entregarElRastro()`.

Edición 1 — el inicio de la función (`:808-809`):

Antes:

```js
async function entregarElRastro(generacionDeOrigen, cuenta) {
    let deAUno = false;
```

Después:

```js
async function entregarElRastro(generacionDeOrigen, cuenta) {
    let deAUno = false;
    // Lo que la central rechazó DENTRO de los lotes de este vaciado, y dónde
    // quedó su aviso: es uno solo, con el total, y se reescribe en cada lote.
    let rechazadosEnLotes = 0;
    let indiceDelAviso = -1;
```

Edición 2 — el envío del lote (`:836-838`): se guarda la respuesta.

Antes:

```js
        try {
            await pedir(RUTA_DEL_LOTE, { method: 'POST', body: JSON.stringify({ puntos: puntos.map(puntoDe) }) });
        } catch (error) {
```

Después:

```js
        let respuesta;

        try {
            respuesta = await pedir(RUTA_DEL_LOTE, { method: 'POST', body: JSON.stringify({ puntos: puntos.map(puntoDe) }) });
        } catch (error) {
```

Edición 3 — el final de la función (`:854-859`) y las dos funciones nuevas, que van INMEDIATAMENTE debajo de `entregarElRastro()` y antes del docblock de `vaciarCola()`:

Antes:

```js
        cuenta.enviadas += puntos.length;

        if ((await quitarVariasDeLaCola(puntos, generacionDeOrigen)) === 'sin-sesion') {
            return;
        }
    }
}
```

Después:

```js
        // La central contesta 200 aunque rechace puntos sueltos del lote: los
        // cuenta en `rechazados`. Salen de la cola igual -reenviarlos daría el
        // mismo rechazo-, pero NO son «enviados»: se cuentan como descartados y
        // se avisan, igual que el punto suelto que recibe un 422.
        const rechazados = rechazadosDelLote(respuesta, puntos.length);

        cuenta.enviadas += puntos.length - rechazados;

        if (rechazados > 0) {
            cuenta.descartadas += rechazados;
            rechazadosEnLotes += rechazados;

            const aviso = avisoDePuntosRechazados(rechazadosEnLotes);

            if (indiceDelAviso === -1) {
                indiceDelAviso = cuenta.mensajesDescartados.push(aviso) - 1;
            } else {
                cuenta.mensajesDescartados[indiceDelAviso] = aviso;
            }
        }

        if ((await quitarVariasDeLaCola(puntos, generacionDeOrigen)) === 'sin-sesion') {
            return;
        }
    }
}

/**
 * Cuántos puntos del lote dijo la central que NO aceptó: un entero entre cero y
 * los que viajaron. Una respuesta sin esa cuenta, o con una que no se entiende,
 * vale cero: no se inventa un descarte que la central no informó.
 */
function rechazadosDelLote(respuesta, enviados) {
    const cuantos = respuesta?.rechazados;

    return Number.isInteger(cuantos) && cuantos > 0 ? Math.min(cuantos, enviados) : 0;
}

/** El aviso de los puntos del recorrido que la central no aceptó. Sin coordenadas. */
function avisoDePuntosRechazados(cuantos) {
    return cuantos === 1
        ? 'La central no aceptó 1 punto del recorrido.'
        : `La central no aceptó ${cuantos} puntos del recorrido.`;
}
```

`CHANGELOG.md` — bajo `## [Sin publicar]`, en `### Corregido`, agregar como PRIMER ítem:

```markdown
- **El recorrido del GPS no se duplica, un lote mueve el móvil una sola vez y la API tiene tope también sin turno.**
  Seguimiento de la auditoría de la rama del rastro (17-nov-2026). Servidor: una lectura del GPS (turno, móvil, hora
  de captura y coordenadas) se guarda una sola vez, así que el reenvío de un punto o de un lote ya no duplica el
  recorrido; `POST /api/patrullero/ubicacion/lote` guarda en bloque, mueve la posición en vivo UNA vez -al punto de
  captura más reciente y sólo si es más nuevo que el que hay, también si entra a la vez que un punto en vivo- y emite
  UNA difusión en lugar de cien; el cruce del límite comunal se evalúa sobre el estado final y se avisa a la sala sólo
  si su punto tiene a lo más 120 segundos (el atrasado queda en la bitácora, sin aviso en vivo; vale también para el
  punto suelto); el cupo de `/api/patrullero/*` corre antes de exigir habilidad y turno, de modo que un token sin turno
  abierto ya no puede insistir sin límite. App (llega con el próximo APK): los puntos que la central rechaza dentro
  de un lote se cuentan como descartados y se avisan. **Migración nueva** con borrado previo de lecturas repetidas:
  `docs/migraciones/2026-11-17-lectura-unica-en-posiciones-vehiculo.sql.txt` (leer el conteo de control y el orden
  antes de aplicar). Candados: `RastroSinDuplicadosTest`, `RastroDelLoteEnVivoTest`, `CupoDeTerrenoSinTurnoTest` y
  `rastro-lote-rechazados.test.ts`.
```

**Paso 4 — verificación (uno por uno, cada uno debe terminar en `exit=0`):**

```bash
bash "$S/verificar.sh" rastro-seguimiento 4 'npx vitest run resources/app-terreno/rastro-lote-rechazados.test.ts resources/app-terreno/rastro-por-lotes.test.ts'
bash "$S/verificar.sh" rastro-seguimiento 4 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" rastro-seguimiento 4 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" rastro-seguimiento 4 'npx tsc --noEmit'
bash "$S/verificar.sh" rastro-seguimiento 4 'test -z "$(git diff --name-only 11f6597f8ee70113083ecd2ee72d150d281f262f -- resources/app-terreno | grep -v -E "^resources/app-terreno/(api\.js|rastro-lote-rechazados\.test\.ts)$")"'
bash "$S/verificar.sh" rastro-seguimiento 4 'grep -q "RastroSinDuplicadosTest" CHANGELOG.md && grep -q "RastroDelLoteEnVivoTest" CHANGELOG.md && grep -q "CupoDeTerrenoSinTurnoTest" CHANGELOG.md && grep -q "2026-11-17-lectura-unica-en-posiciones-vehiculo.sql.txt" CHANGELOG.md'
```

- El quinto comando comprueba que de la app sólo cambiaron esos dos archivos.

**Paso 5 — commit:**

```bash
git add -- resources/app-terreno/rastro-lote-rechazados.test.ts
git commit --only -m "fix(app-terreno): los puntos que la central rechaza en un lote se cuentan y se avisan" -m "El lote responde 200 aunque rechace puntos y la app los sumaba como enviados: desaparecían de la cola sin decir nada. Ahora van a descartadas y el patrullero recibe un aviso con el total, como con el punto suelto." -- resources/app-terreno/rastro-lote-rechazados.test.ts resources/app-terreno/api.js CHANGELOG.md
```

**Criterios de aceptación:**

- Los rechazados de un lote aparecen en `descartadas` y en un único aviso con el total; nunca en `enviadas`.
- Una respuesta sin cuenta no inventa descartes; una cuenta mayor que el lote no descuenta de más.
- `rastro-por-lotes.test.ts`, `cola.test.ts`, `cola-concurrencia.test.ts` y `turno-cierre-con-rastro.test.ts` siguen en verde sin tocarlos.


## Verificación final

Después del commit de la Tarea 4, correr uno por uno (cada uno debe terminar en `exit=0`):

```bash
bash "$S/verificar.sh" rastro-seguimiento final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" rastro-seguimiento final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" rastro-seguimiento final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia'
bash "$S/verificar.sh" rastro-seguimiento final 'npx vitest run'
bash "$S/verificar.sh" rastro-seguimiento final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" rastro-seguimiento final 'npx tsc --noEmit'
bash "$S/verificar.sh" rastro-seguimiento final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" rastro-seguimiento final './vendor/bin/pint --test'
bash "$S/verificar.sh" rastro-seguimiento final 'red-team-fuzzer --base 11f6597f8ee70113083ecd2ee72d150d281f262f .'
bash "$S/verificar.sh" rastro-seguimiento final 'universal-pattern-detector --with-semgrep --base 11f6597f8ee70113083ecd2ee72d150d281f262f .'
bash "$S/verificar.sh" rastro-seguimiento final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|node_modules/|public/build/)")"'
bash "$S/verificar.sh" rastro-seguimiento final 'test "$(git diff --name-only 11f6597f8ee70113083ecd2ee72d150d281f262f -- "*.test.ts" "*.test.tsx" tests | LC_ALL=C sort | tr "\n" " ")" = "resources/app-terreno/rastro-lote-rechazados.test.ts tests/Feature/CupoDeTerrenoSinTurnoTest.php tests/Feature/RastroDelLoteEnVivoTest.php tests/Feature/RastroPorLotesTest.php tests/Feature/RastroSinDuplicadosTest.php "'
```

- La suite Pest va en dos mitades (más el grupo de concurrencia) porque entera no cabe en la memoria de la máquina; las dos mitades juntas son la suite completa.
- `npx vitest run` es lo mismo que `npm run test:js`. Bajo carga, algún caso ajeno puede pasarse de su plazo: si falla un archivo que este plan no toca y pasa corrido solo, se anota en `reporte.md` y se vuelve a correr completo hasta registrar el `exit=0`. No se edita ese test.
- Si un test falla y no es de este cambio, se comprueba en un worktree limpio de `11f6597f8ee70113083ecd2ee72d150d281f262f` con el mismo comando. Si allá también falla, va a `reporte.md` con la evidencia; nunca se salta ni se borra.
- Si un escáner sale con 1 por un hallazgo alto de este cambio, se corrige y se vuelve a correr. Un hallazgo preexistente fuera del diff se anota en `reporte.md`. Los escáneres no prueban ausencia de vulnerabilidades.
- El último comando comprueba que no se tocó ningún otro test.

En `reporte.md`, dejar: la salida de `git log --oneline -5`, las últimas 40 líneas de `verificacion.txt`, cualquier corrección hecha a un test de las Tareas 1 a 3 (con el motivo) y, explícitamente, lo que queda sin probar: la migración sobre los datos reales de producción (el conteo de control del SQL), el comportamiento con dos peticiones realmente simultáneas (el test lo simula con el modelo desactualizado) y la app en un teléfono real (hace falta un APK nuevo).

## Lo que nunca se afloja

- **Ningún punto válido se pierde.** El rastro se guarda siempre, también el de un lote viejo y el de un punto que no mueve la posición en vivo. La clave única sólo descarta la copia exacta de una lectura ya guardada; dos lecturas distintas del mismo segundo se guardan las dos. El guardado es `upsert`, nunca `INSERT IGNORE`. Un punto inválido sigue contándose en `rechazados` sin tumbar el lote, y el lote sigue siendo todo o nada.
- **Un lote viejo no retrocede la posición en vivo.** `ultima_lat`, `ultima_lng`, `ultima_actualizacion` y `ultima_bateria` sólo avanzan a una lectura igual o más nueva que la que la BASE tiene en ese instante; la condición va dentro del `UPDATE`, no contra el modelo en memoria. De eso dependen el marcador del tablero y la posición del pánico sin GPS.
- **El pánico no espera.** Este plan no toca `POST panico`, su idempotencia, su lugar a la cabeza de la cola de la app ni su envío directo. El orden nuevo del middleware no le agrega ningún tope: el pánico sigue en `terreno-acciones` (120 por minuto), separado del rastro, y el rastro sigue saliendo DESPUÉS de las acciones.
- **Sin coordenadas en logs.** No se agrega ningún `Log::`, `logger()`, `error_log`, `console.log` ni `console.error`. La bitácora del cruce conserva exactamente sus tres propiedades (`vehiculo_id`, `codigo`, `sentido`); el aviso de puntos rechazados de la app dice cuántos, nunca cuáles. `PatrullaCruzoLimiteComunal` sigue llevando sólo código y sentido.
- **La autorización no se toca.** Versión mínima, `auth:sanctum`, habilidad exacta `terreno`, rol patrullero y turno abierto siguen exigiéndose, en ese orden entre ellos; sólo cambia en qué momento cuenta el cupo. El turno y el móvil salen del token, nunca del cuerpo. El cupo sigue siendo por usuario y nunca por IP; los topes (300, 30 y 120 por minuto) no se suben, no se bajan y no se desactivan en `testing`.
- **La firma y el comportamiento de `Vehiculo::registrarPosicion()` no cambian** para sus llamadores: un punto, una fila, una difusión.
- **La app cambia sólo dentro de `entregarElRastro()`** y las dos funciones debajo de ella. No se toca `turno.ts`, `api.d.ts`, `cola.ts`, la línea que crea `cuenta` ni `entregarUna()`.
- **Los tests existentes no se aflojan.** Las únicas ediciones son las tres de `RastroPorLotesTest` de la Tarea 1.

## Fuera de alcance

- **BAJO-4 (cerrar el turno con rastro sin enviar): va en el plan `evidencia-sin-senal`, que ya rediseña ese cierre.** Hoy ese plan dice que «el recorrido del GPS no cuenta» (su decisión de diseño 5). Para cubrir el hallazgo hay que agregarle, sin bloquear nunca el cierre:
  1. **Tarea 3 de ese plan** (`resources/app-terreno/procedimiento-pendiente.ts`): `evidenciaEnLaCola()` devuelve además `recorrido` (cuántas entradas de la cola tienen `ruta === 'ubicacion'`) y `PendientesAlCerrar` gana `recorrido: number`; `TEXTOS_DE_EVIDENCIA` gana la frase «No se alcanzaron a enviar N puntos del recorrido.» (singular con 1). Con sus casos en `procedimiento-pendiente.test.ts`.
  2. **Tarea 4 de ese plan** (`turno.ts`, `cerrarTurno()`): después del vaciado y de `evidenciaSinEnviar()`, el recorrido pendiente NUNCA entra en la condición que pregunta (`sinEnviar.acciones + sinEnviar.fotos > 0` queda igual). Si hay que preguntar, `cierreConPendientes` lleva también `recorrido` para que la pantalla lo diga. Si no hay que preguntar y `recorrido > 0`, el cierre sale igual y el aviso se escribe DESPUÉS de `salir()` (que borra el estado), como ya se hace con `avisoDeSesionRevocada`: «Turno cerrado. No se alcanzaron a enviar N puntos del recorrido.», no urgente. Con sus casos en `turno-evidencia-sin-senal.test.ts`: con sólo recorrido pendiente manda `POST turno/cerrar` sin preguntar y deja el aviso; con evidencia y recorrido, pregunta y muestra las dos cuentas.
  3. **Tarea 5 de ese plan** (`ui/CierreDeTurno.tsx`): una línea informativa con esa frase cuando `cierreConPendientes.recorrido > 0`, sin botón propio. Con su caso en `ui/CierreConPendientes.test.tsx`.
  4. **La constancia en la central** (que quede escrito en la bitácora del turno, no sólo en la pantalla del teléfono) exige un cambio de SERVIDOR que ese plan hoy se prohíbe (su verificación final comprueba que no tocó `app/` ni `routes/`): `POST turno/cerrar` aceptaría un entero opcional `rastro_sin_enviar` leído SIN validación que rechace (un 422 ahí bloquearía el cierre; se acota a 0-500 como `bateriaReportada()`), y con un valor mayor que cero dejaría `activity('terreno')->performedOn($turno)->withProperties(['puntos' => N])->log('rastro_sin_enviar_al_cierre')`, con su etiqueta en `ActivityResource::ACCIONES`, su fila en `Panel/AuditoriaEnEspanolTest` y un test que afirme que el cierre nunca se rechaza por ese campo. La app lo mandaría en el cuerpo del cierre. O se relaja ese candado para `PatrulleroController.php` y `ActivityResource.php`, o va en una tarea aparte antes de ese plan: lo decide el dueño.
- **El aviso en vivo de una salida de la comuna que ocurrió sin cobertura** (el «límite conocido» del diagnóstico): recordar el último lado avisado para avisarlo con el primer punto al día.
- El grupo de `/api/patrullero` que no exige turno (`routes/api.php:237`): su `throttle:120,1` va después de `SoloHabilidadDeTerreno`, así que un token válido SIN la habilidad de terreno tampoco gasta cupo ahí. Es el mismo defecto con otro requisito; no lo nombró la auditoría.
- `Idempotency-Key` en el lote o en el punto suelto, y cualquier cambio a `AccionIdempotente`.
- Subir la precisión de `registrado_en` a milisegundos, o guardar qué teléfono reportó cada punto.
- Deduplicar el rastro sin turno (la prueba de carga y la demo sin dotación).
- Los demás llamadores de `registrarPosicion()` (demo, simulador, prueba de carga) y `DemoContextoSeeder`.
- `docs/DESPLIEGUE.md`, `docs/DESPLIEGUE-POST-MAIN.md` y `docs/PENDIENTE.md`: la migración queda anunciada en el `CHANGELOG.md` y en su SQL de revisión.
- `resources/app-terreno/turno.ts`, `api.d.ts`, `cola.ts`, la pantalla, `android/`, `e2e/` y `tests/js/`.
- `git push`, PR, merge, despliegue, aplicar la migración en producción y reconstruir o publicar el APK.
- Los demás sistemas municipales.

PLAN_LISTO
