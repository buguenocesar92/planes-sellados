# Plan: la evidencia hecha sin señal no se pierde (procedimientos, fotos y audio por la cola; cierre de turno que pregunta antes de borrar)

> **Base:** la punta de la rama del rastro (`feature/claude-rastro-sin-bloquear-cierre-20261117`, plan `rastro-sin-bloquear-cierre`), marcador **`<<BASE>>`**.
> Antes de sellar, reemplazar `<<BASE>>` en TODO el plan por el hash de esa punta, ya revisada y aprobada, y crear la rama de este plan desde ahí.
>
> **Los fragmentos de este plan son relativos a la implementación de referencia del rastro** (el estado esperado del código cuando este plan arranque). El 17-nov-2026 la punta real (`11f6597f`) difería de esa referencia en dos comentarios (`resources/app-terreno/api.js:774` y `resources/app-terreno/ui/PantallaDeTurno.tsx:220-221`), en `ui/ColaPendiente.tsx`, en `ui/PantallaDeTurno.test.tsx` y en el `CHANGELOG.md`; ningún fragmento de este plan toca esas líneas, y todos aplican limpio sobre esa punta (comprobado con `patch`; con ellos, `npx vitest run resources/app-terreno` da 130 archivos y 1550 casos en verde). Si alguna línea de contexto se movió, se aplica la misma intención: mandan los tests y los criterios de aceptación.

## Diagnóstico

### Lo que pasa en producción (verificado el 17-nov-2026)

- En la app de terreno, **abrir un procedimiento, cumplir un paso, derivar, cerrar el procedimiento y enviar una foto salen DIRECTO con `pedir()`**, sin pasar por la cola.
- Si fallan por red o por un 429, la app sólo muestra un aviso y **lo hecho se pierde**.
- La foto tomada y sin enviar vive **sólo en memoria**.
- Un tramo de audio puede salir **sin destino** y la cola de audio lo descarta.
- **Cerrar el turno borra la cola** sin decir qué se pierde.

### Causa raíz, con archivo:línea reales (sobre la referencia del rastro)

1. **Cinco acciones sin cola.** En `resources/app-terreno/turno.ts`:
   - `abrirProcedimiento()` `:2764-2795`, `pedir('procedimientos')` en `:2774`; el fallo va a `avisar(error, 'simple')` en `:2789`.
   - `cumplirPaso()` `:2797-2815`, `pedir` en `:2801`, aviso en `:2813`.
   - `derivarProcedimiento()` `:2817-2840`, `pedir` en `:2827`, aviso en `:2838`.
   - `cerrarProcedimiento()` `:2842-2888`, `pedir` en `:2863`, aviso en `:2882`.
   - `enviarFotoDelProcedimiento()` `:3732-3771`, `pedir` en `:3747`, aviso en `:3765`.
   - Ninguna manda `Idempotency-Key`, así que un intento que llegó a la central con la respuesta perdida no se puede repetir sin duplicar.
2. **La foto por enviar sólo existe en memoria.** `fotoPorEnviar` (`turno.ts:253-258`), escrita en `fotoDelProcedimiento()` (`:3699-3707`). Si Android mata la app antes de «Enviar foto», desaparece.
3. **La cola descarta todo 4xx que no sea 401, 426 o 429** (`resources/app-terreno/reintentos.js:46-58`, la decisión en `:57`; el descarte en `resources/app-terreno/api.js:788-793`). Una foto encolada y rechazada se borraría.
4. **El tramo de audio toma su destino al LLEGAR, no al empezar a grabar.** `anotarTramoListo()` (`turno.ts:3029-3064`) lee `estado.incidente` y `estado.procedimiento` en `:3046-3052`. `cerrarProcedimiento()` y `resolver()` cortan la grabación (`cortarGrabacionSiHay()`, `turno.ts:1972-1988`) y vacían la pantalla; el último tramo llega después, sin destino. `rutaDelTramo()` (`resources/app-terreno/cola-audio.ts:145-155`) arma `incidentes/null/audio` (`:154`), la central contesta 404 y la cola de audio lo descarta (`cola-audio.ts:304-312`).
5. **Cerrar el turno borra lo pendiente.** `cerrarTurno()` (`turno.ts:3489-3587`) vacía la cola (`:3513`), manda el cierre (`:3538`) y corre `salir()` (`:3569`). `salir()` (`turno.ts:3328-3481`) llama `olvidarTodo` en `:3370`, que es `olvidarCola()` (`resources/app-terreno/cola.ts:93-95`, `api.js:563-572`). Nada avisa cuánto quedaba.

### Correcciones al diagnóstico recibido

- **Los números de línea** son los de arriba (el recibido citaba `turno.ts:2736`, `:2763`, `:2789`, `:2825`, `:3703`, `:3883`, `:3332`, `:3166-3210`). La custodia de audio está en `turno.ts:3209-3250` (`custodiarOBorrarAudio`) y `:3253-3289` (`resolverCustodia`).
- **El servidor YA es idempotente en las cinco rutas.** `routes/api.php:152` (abrir), `:155` (paso), `:156` (cerrar), `:157` (derivar) y `:159` (foto) llevan `AccionIdempotente`. Ese middleware (`app/Http/Middleware/AccionIdempotente.php:44-57` y `:59-122`) guarda 24 h la primera respuesta 2xx por **usuario + ruta + clave**, con candado por clave. **No hace falta columna ni migración.** Lo que falta está en la app: no manda la cabecera en el intento directo y no encola.
- **El control de acceso y los tamaños ya existen**: `verificarQueEsDeSuTurno()` (`app/Http/Controllers/Api/ProcedimientoController.php:495-502`) responde 403 antes de validar; los topes están en `:138` (observación 500), `:156` (relato 4000), `:173-177` (derivación) y `:259-268` (foto); la habilidad `terreno` y el cupo `terreno-acciones` vienen del grupo (`routes/api.php:138`).
- **Grabar sin incidente ni procedimiento no se puede desde la pantalla**: el botón sólo se monta en `ui/IncidenteAsignado.tsx:358` y `ui/ProcedimientoAbierto.tsx:168`. El tramo sin destino nace de la carrera del punto 4 de arriba.
- **El pánico está blindado sólo en el envío directo**: `accionDelIncidenteSinCandado()` (`turno.ts:1587-1707`) lo reencola sin coordenadas si la central lo rechaza (`:1668-1695`), y `insertar()` (`api.js:470-486`) lo pone a la cabeza. **Una vez en la cola, un 4xx lo descarta como a cualquier otra acción** (`api.js:788-793`). Este plan no cambia ningún trato del pánico; queda anotado en «Fuera de alcance».
- **«Salir del dispositivo» ya pregunta** (`ui/ConfirmarSalida.tsx:16-28` y `:85-89`); «Cerrar turno» no.
- **Ya había una decisión escrita sobre las fotos**: `resources/app-terreno/custodia-de-audio.ts:4-6` dice que perder la foto pendiente es preferible a que sobreviva al cierre de sesión. Este plan la respeta (ver «Decisiones de diseño», punto 5).

### Hechos comprobados que condicionan el arreglo

- **Cerrado el turno, el servidor no acepta evidencia.** `SoloPatrulleroConTurno` responde 403 a todo `/api/patrullero/*` salvo `turno`. Las rutas de procedimiento exigen además ronda vigente (`ProcedimientoController::abrir`, `:75-82`). Custodiar procedimientos después del cierre exigiría rutas nuevas fuera de ese grupo: es un rediseño.
- **La cola ya guarda fotos en base64**: la foto de cierre de un incidente viaja en `terreno.cola` (`@capacitor/preferences`). Los tramos de audio viven cifrados en el plugin nativo, que es sólo de audio. El respaldo de Android está apagado (`android/app/src/main/AndroidManifest.xml:24`, `allowBackup="false"`).
- **`resources/app-terreno/tipos.ts` no puede llevar campos que el servidor no manda**: `tests/Feature/ContratoDeTiposDeProcedimientoTest.php` compara `interface Procedimiento` clave por clave con la respuesta de la API. Las marcas «por enviar» van en un módulo aparte.
- **La app es sólo el APK**: este cambio llega a los teléfonos con un APK nuevo, fuera de este plan.
- **Vitest**: `npm run test:js` es `vitest run`; el CI corre además `node --test tests/js/*.test.js` y `npx tsc --noEmit`.

### Decisiones de diseño

1. **Idempotencia: se reutiliza `Idempotency-Key`.** Cada acción nace con un UUID en el teléfono (`crypto.randomUUID()`), que es la clave de idempotencia y viaja IGUAL en el intento directo y en cada reintento desde la cola. El servidor no cambia: la Tarea 1 sólo fija ese contrato con tests para las cinco rutas.
2. **Id de cliente → id de la central.** Un procedimiento abierto sin señal se llama `@<uuid>` (el UUID de su apertura). Lo que se hace en él se encola como `procedimientos/@<uuid>/pasos/7`. Al vaciar, la apertura va delante (la cola es FIFO); su respuesta trae el id de la central, que se anota en `terreno.ids-de-cliente`, y las rutas siguientes se resuelven con ese mapa.
3. **La pantalla se deriva de la cola.** Un módulo puro (`procedimiento-pendiente.ts`) arma el procedimiento a dibujar con lo que confirmó la central y lo que espera en la cola. Como no hay un segundo almacén, vuelve a salir igual tras reiniciar la app. La apertura lleva en la cola una `vista` (tipo y pasos del catálogo), porque tras un reinicio el catálogo ya no está en memoria.
4. **Una foto rechazada no se borra.** Las fotos se encolan con `conserva: true`. Si la central las rechaza de plano, salen de la cola (para no trabar lo que sigue) y quedan en `terreno.evidencia-retenida` hasta que el patrullero toque «Reintentar» o «Descartar» (con confirmación). La foto tomada y sin enviar se guarda además en `terreno.foto-por-enviar`.
5. **Cierre de turno: se pregunta, no se custodia.** Es lo mínimo seguro:
   - Custodiar procedimientos y fotos 24 h, como el audio, exigiría rutas nuevas en el servidor (ver «Hechos comprobados») y dejaría fotos de terceros SIN cifrar en el teléfono después del cierre de sesión, contra la decisión de `custodia-de-audio.ts:4-6`.
   - Por eso `cerrarTurno()` intenta enviar lo pendiente; si algo no sale, NO cierra: muestra cuántas acciones y fotos quedan y ofrece «Reintentar el envío» o «Cerrar igual y perder lo pendiente». Sólo con esa confirmación explícita se borra.
   - El audio pendiente no se pierde: sigue custodiado 24 h como hoy, y el aviso lo dice.
   - El recorrido del GPS no cuenta: su pérdida al cierre ya la decidió el plan del rastro.
   - Sin señal no hay nada que decidir (el cierre no puede salir): se avisa «Sin señal…» como siempre y no se borra nada.
6. **Nada de un usuario queda para otro.** Los tres almacenes nuevos (`terreno.ids-de-cliente`, `terreno.evidencia-retenida`, `terreno.foto-por-enviar`) se borran en `salir()`, que es por donde pasan el cierre de turno, el botón «Salir» y el 401. Todo lo que escribe comprueba la generación de la sesión, como la cola.
7. **Audio.** El destino de una grabación se fija al EMPEZAR a grabar. Sin incidente ni procedimiento no se graba. Un tramo sin destino no se envía ni se descarta: se conserva y se avisa. El tramo grabado sobre un procedimiento del teléfono lleva `procedimientoCliente` y espera a que la central le dé id.

## Patrones de diseño (Refactoring Guru)

**No**. El cambio reutiliza la cola que ya existe, la clave de idempotencia que el servidor ya entiende y la secuencia de borrado de `salir()`; agrega dos almacenes pequeños y una función pura que deriva la pantalla de la cola. No aparece una jerarquía ni una familia de variantes que amerite un patrón, y el rediseño de la cola queda fuera de alcance.

## Tarea 1: el contrato del servidor queda fijado con tests (idempotencia por usuario, sin IDOR, tamaños, habilidad y cupo)

### Antes de empezar (vale para TODAS las tareas)

1. Trabajar en UNA terminal, en la raíz del worktree de esta rama (creada desde `<<BASE>>`). Definir:
   ```bash
   S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
   ```
2. Dependencias (un worktree nuevo no trae `vendor/` ni `node_modules/`):
   ```bash
   test -x vendor/bin/pest || composer install --no-interaction --prefer-dist
   test -x node_modules/.bin/vitest || npm ci
   ```
   - No copiar `vendor/` ni `node_modules/` desde otro worktree ni enlazarlos.
   - Si alguno de los dos falla, escribir `bloqueo.md` con la salida y detenerse.
3. Reglas:
   - Todos los comandos de verificación se corren UNO POR UNO, en primer plano, con `verificar.sh`. Nada en segundo plano ni en paralelo.
   - Los tests PHP se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>`. Nunca `php artisan test` directo.
   - No se lee ni se modifica `.env`. No se toca `vendor/`, `node_modules/`, el arnés (la skill, `verificar.sh`, `seg-test.sh`) ni `verificacion.txt` a mano.
   - Un commit por tarea. Los archivos NUEVOS se agregan con `git add -- <ruta>` y el commit es `git commit --only -- <rutas>`. Mensaje en español, Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»).
   - No usar `git fetch`, `git rebase`, `git reset`, `git stash`, `git push` ni abrir PR.
   - Los tests de este plan se copian TAL CUAL. No se usa `->skip()`, `->todo()`, `it.skip` ni `it.todo`, y no se borra ni se afloja ningún test existente. Las únicas ediciones permitidas a tests y dobles existentes son las tres que nombra la Tarea 4.
   - Los fragmentos de código son una implementación de referencia ya probada contra estos tests. Si `<<BASE>>` movió alguna línea de contexto, se aplica la misma intención; mandan los tests y los criterios de aceptación.
   - `reporte.md` y `bloqueo.md` van en `.superpowers/minimax/evidencia-sin-senal/`.

### Por qué esta tarea no cambia código del servidor

- `AccionIdempotente` ya cubre las cinco rutas y aísla la clave por usuario y por ruta (ver «Correcciones al diagnóstico recibido»).
- Esta tarea agrega SÓLO un archivo de tests que fija ese contrato para las rutas de procedimiento, que son las que la app empieza a reenviar desde la cola.
- **Estos tests deben estar en VERDE desde el primer intento: no hay rojo que registrar en esta tarea.**
  - Si un caso falla por un detalle del propio test (el nombre de una factory, la ruta de un fixture, un odómetro), se corrige el test sin cambiar lo que afirma.
  - Si un caso falla porque el servidor NO cumple el contrato, no se toca el servidor: se escribe `bloqueo.md` con la salida y se detiene. Sería un hallazgo que cambia este plan.

### Archivos

- `tests/Feature/EvidenciaSinSenalIdempotenteTest.php` (nuevo)

### Paso 1 — el test, completo

Crear `tests/Feature/EvidenciaSinSenalIdempotenteTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Enums\TipoVehiculo;
use App\Models\PasoProcedimiento;
use App\Models\Procedimiento;
use App\Models\Ronda;
use App\Models\TipoProcedimiento;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Storage;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

/*
 * EL CONTRATO DEL SERVIDOR DEL QUE DEPENDE LA EVIDENCIA HECHA SIN SEÑAL.
 *
 * La app de terreno ahora ENCOLA abrir un procedimiento, cumplir un paso,
 * derivar, cerrar y enviar una foto, cada acción con una clave que nace en el
 * teléfono (`Idempotency-Key`, un UUID), y las reenvía hasta que la central
 * contesta. Eso sólo es seguro si el servidor:
 *
 *   1. reconoce el reenvío y NO crea un segundo procedimiento ni otra foto;
 *   2. aísla la clave por usuario: la de un patrullero nunca devuelve ni tapa
 *      la respuesta de otro (IDOR por la caché de idempotencia);
 *   3. sólo deja tocar los procedimientos del turno propio, con o sin clave;
 *   4. valida los tamaños, exige la habilidad `terreno` y cuenta en el cupo
 *      de acciones;
 *   5. deja de aceptar evidencia cuando el turno se cierra, que es por lo que
 *      la app pregunta ANTES de cerrar.
 *
 * `AccionIdempotente` ya cumple 1 y 2 (ver `AccionIdempotenteTest`, que lo
 * prueba con el pánico). Este archivo lo fija para las cinco rutas de
 * procedimiento, que son las que ahora viajan por la cola.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->patrullero = User::factory()->create();
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->turno = Turno::abrir(
        [[$this->patrullero, RolOcupante::Conductor]],
        Vehiculo::factory()->create(['tipo' => TipoVehiculo::Auto]),
        $this->operador,
    );
    // Con odómetro inicial, para poder cerrar el turno por la API en el último caso.
    $this->turno->tramoVigente()?->update(['odometro_inicial' => 10_000]);
    $this->turno->iniciarRonda();

    $this->tipo = TipoProcedimiento::factory()->create();
    $this->paso = PasoProcedimiento::factory()->create([
        'tipo_procedimiento_id' => $this->tipo->id,
        'obligatorio' => true,
    ]);

    Sanctum::actingAs($this->patrullero, ['terreno']);

    // Las claves que el teléfono le pondría a cada acción.
    $this->claveDeApertura = '3f6c1b1e-8a52-4a0e-9d57-6b1f0f6f2a11';
    $this->claveDelPaso = '11111111-1111-4111-8111-111111111111';
    $this->claveDeLaFoto = '22222222-2222-4222-8222-222222222222';
    $this->claveDeLaDerivacion = '33333333-3333-4333-8333-333333333333';
    $this->claveDelCierre = '44444444-4444-4444-8444-444444444444';
});

/**
 * Otro patrullero, con su turno y su ronda abiertos.
 *
 * @return array{0: User, 1: Ronda}
 */
function evidenciaOtroPatrulleroConRonda(User $operador): array
{
    $otro = User::factory()->create();
    $otro->assignRole(Roles::PATRULLERO);

    $ronda = Turno::abrir([[$otro, RolOcupante::Conductor]], Vehiculo::factory()->create(), $operador)->iniciarRonda();

    return [$otro, $ronda];
}

function evidenciaFotoEnDataUri(): string
{
    return 'data:image/png;base64,'.base64_encode((string) file_get_contents(__DIR__.'/../Fixtures/pixel.png'));
}

it('abrir dos veces con la misma clave crea UN procedimiento y devuelve la misma respuesta', function () {
    $primera = $this->withHeader('Idempotency-Key', $this->claveDeApertura)
        ->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])
        ->assertCreated();

    $segunda = $this->withHeader('Idempotency-Key', $this->claveDeApertura)
        ->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])
        ->assertCreated();

    expect(Procedimiento::query()->count())->toBe(1)
        ->and($segunda->json())->toEqual($primera->json())
        ->and($segunda->json('procedimiento.id'))->toBe($primera->json('procedimiento.id'))
        ->and($segunda->headers->get('Idempotent-Replayed'))->toBe('true')
        ->and($primera->headers->has('Idempotent-Replayed'))->toBeFalse();
});

it('la misma clave usada por otro patrullero no colisiona: cada uno abre el suyo', function () {
    $mio = $this->withHeader('Idempotency-Key', $this->claveDeApertura)
        ->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])
        ->assertCreated();

    [$otro] = evidenciaOtroPatrulleroConRonda($this->operador);
    Sanctum::actingAs($otro, ['terreno']);

    $suyo = $this->withHeader('Idempotency-Key', $this->claveDeApertura)
        ->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])
        ->assertCreated();

    expect(Procedimiento::query()->count())->toBe(2)
        ->and($suyo->json('procedimiento.id'))->not->toBe($mio->json('procedimiento.id'))
        ->and($suyo->headers->has('Idempotent-Replayed'))->toBeFalse();
});

it('claves distintas abren procedimientos distintos: la idempotencia no une lo que el teléfono separó', function () {
    $this->withHeader('Idempotency-Key', $this->claveDeApertura)
        ->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])
        ->assertCreated();

    $this->withHeader('Idempotency-Key', $this->claveDelCierre)
        ->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])
        ->assertCreated();

    expect(Procedimiento::query()->count())->toBe(2);
});

it('una apertura rechazada no se guarda: el reintento con la misma clave vuelve a ejecutar', function () {
    $ronda = $this->turno->rondaVigente();
    $ronda?->finalizar();

    $this->withHeader('Idempotency-Key', $this->claveDeApertura)
        ->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])
        ->assertStatus(422);

    $this->turno->iniciarRonda();

    $this->withHeader('Idempotency-Key', $this->claveDeApertura)
        ->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])
        ->assertCreated();

    expect(Procedimiento::query()->count())->toBe(1);
});

it('la secuencia entera que la cola reenvía -abrir, paso, foto, derivar, cerrar- no duplica nada', function () {
    Storage::fake('privado');

    $enviarDosVeces = function (string $clave, string $ruta, array $cuerpo): array {
        $primera = $this->withHeader('Idempotency-Key', $clave)->postJson($ruta, $cuerpo)->assertSuccessful();
        $segunda = $this->withHeader('Idempotency-Key', $clave)->postJson($ruta, $cuerpo)->assertSuccessful();

        expect($segunda->json())->toEqual($primera->json())
            ->and($segunda->status())->toBe($primera->status())
            ->and($segunda->headers->get('Idempotent-Replayed'))->toBe('true');

        return (array) $primera->json();
    };

    $abierto = $enviarDosVeces($this->claveDeApertura, '/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id]);
    $id = $abierto['procedimiento']['id'];

    $enviarDosVeces($this->claveDelPaso, "/api/patrullero/procedimientos/{$id}/pasos/{$this->paso->id}", ['observacion' => null]);
    $enviarDosVeces($this->claveDeLaFoto, "/api/patrullero/procedimientos/{$id}/fotos", ['foto' => evidenciaFotoEnDataUri()]);
    $enviarDosVeces($this->claveDeLaDerivacion, "/api/patrullero/procedimientos/{$id}/derivar", ['unidad' => 'carabineros', 'motivo' => 'Riña con lesionados.']);
    // El reenvío del cierre devuelve el mismo 200: sin la clave, el segundo
    // daría 422 («ya está cerrado») y la app avisaría de un rechazo que no hubo.
    $enviarDosVeces($this->claveDelCierre, "/api/patrullero/procedimientos/{$id}/cerrar", ['relato' => 'Se retiró el grupo sin novedad.']);

    $procedimiento = Procedimiento::query()->sole();

    expect($procedimiento->id)->toBe($id)
        ->and($procedimiento->estado->value)->toBe('cerrado')
        ->and($procedimiento->fotos()->count())->toBe(1)
        ->and($procedimiento->derivaciones()->count())->toBe(1)
        ->and($procedimiento->pasos()->where('cumplido', true)->count())->toBe(1);
});

it('un paso sobre el procedimiento de otro turno da 403, con clave o sin ella, y el rechazo no queda guardado', function () {
    [$otro, $rondaAjena] = evidenciaOtroPatrulleroConRonda($this->operador);
    $ajeno = Procedimiento::abrir($rondaAjena, $this->tipo, $otro);

    $ruta = "/api/patrullero/procedimientos/{$ajeno->id}/pasos/{$this->paso->id}";

    $this->postJson($ruta, ['observacion' => null])->assertForbidden();

    $this->withHeader('Idempotency-Key', $this->claveDelPaso)->postJson($ruta, ['observacion' => null])->assertForbidden();
    // El reintento con la misma clave se vuelve a evaluar: sigue siendo 403.
    $this->withHeader('Idempotency-Key', $this->claveDelPaso)->postJson($ruta, ['observacion' => null])->assertForbidden();

    expect($ajeno->refresh()->pasos()->where('cumplido', true)->count())->toBe(0);
});

it('una foto, una derivación o un cierre sobre el procedimiento de otro turno dan 403 aunque lleven clave', function (string $accion, array $cuerpo) {
    Storage::fake('privado');

    [$otro, $rondaAjena] = evidenciaOtroPatrulleroConRonda($this->operador);
    $ajeno = Procedimiento::abrir($rondaAjena, $this->tipo, $otro);

    if ($accion === 'fotos') {
        $cuerpo = ['foto' => evidenciaFotoEnDataUri()];
    }

    $this->withHeader('Idempotency-Key', $this->claveDeLaFoto)
        ->postJson("/api/patrullero/procedimientos/{$ajeno->id}/{$accion}", $cuerpo)
        ->assertForbidden();

    expect($ajeno->refresh()->fotos()->count())->toBe(0)
        ->and($ajeno->derivaciones()->count())->toBe(0)
        ->and($ajeno->estado->value)->toBe('en_curso');
})->with([
    'foto' => ['fotos', []],
    'derivación' => ['derivar', ['unidad' => 'carabineros', 'motivo' => 'Riña con lesionados.']],
    'cierre' => ['cerrar', ['relato' => 'Sin novedad.']],
]);

it('la respuesta guardada de un patrullero no se le sirve a otro que manda la misma ruta y la misma clave', function () {
    $id = $this->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])->json('procedimiento.id');
    $ruta = "/api/patrullero/procedimientos/{$id}/pasos/{$this->paso->id}";

    // El dueño cumple el paso: su respuesta (con el procedimiento entero) queda guardada bajo la clave.
    $this->withHeader('Idempotency-Key', $this->claveDelPaso)->postJson($ruta, ['observacion' => 'Verificado.'])->assertOk();

    // Otro patrullero, de otro turno, manda la MISMA ruta con la MISMA clave.
    [$otro] = evidenciaOtroPatrulleroConRonda($this->operador);
    Sanctum::actingAs($otro, ['terreno']);

    $respuesta = $this->withHeader('Idempotency-Key', $this->claveDelPaso)->postJson($ruta, ['observacion' => null]);

    $respuesta->assertForbidden();

    expect($respuesta->headers->has('Idempotent-Replayed'))->toBeFalse()
        ->and($respuesta->json('procedimiento'))->toBeNull();
});

it('valida los tamaños antes de guardar nada', function () {
    $id = $this->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])->json('procedimiento.id');

    $this->postJson("/api/patrullero/procedimientos/{$id}/pasos/{$this->paso->id}", ['observacion' => str_repeat('a', 501)])
        ->assertStatus(422)->assertJsonValidationErrors('observacion');

    $this->postJson("/api/patrullero/procedimientos/{$id}/derivar", ['unidad' => 'carabineros', 'motivo' => str_repeat('a', 501)])
        ->assertStatus(422)->assertJsonValidationErrors('motivo');

    $this->postJson("/api/patrullero/procedimientos/{$id}/cerrar", ['relato' => str_repeat('a', 4001)])
        ->assertStatus(422)->assertJsonValidationErrors('relato');

    $procedimiento = Procedimiento::query()->findOrFail($id);

    expect($procedimiento->estado->value)->toBe('en_curso')
        ->and($procedimiento->derivaciones()->count())->toBe(0)
        ->and($procedimiento->pasos()->where('cumplido', true)->count())->toBe(0);
});

it('una clave que no es un UUID da 422 y no abre nada', function () {
    $this->withHeader('Idempotency-Key', 'no-es-un-uuid')
        ->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])
        ->assertStatus(422);

    expect(Procedimiento::query()->count())->toBe(0);
});

it('sin la habilidad terreno el token no abre un procedimiento, lleve la clave que lleve', function () {
    Sanctum::actingAs($this->patrullero, ['otra-habilidad-cualquiera']);

    $this->withHeader('Idempotency-Key', $this->claveDeApertura)
        ->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])
        ->assertForbidden();

    expect(Procedimiento::query()->count())->toBe(0);
});

it('las acciones de procedimiento cuentan en el cupo de acciones, no en el del rastro', function () {
    $this->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])
        ->assertCreated()
        ->assertHeader('X-RateLimit-Limit', 120);
});

it('con el turno cerrado la evidencia tardía ya no entra: por eso la app pregunta ANTES de cerrar', function () {
    $id = $this->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])->json('procedimiento.id');

    $this->postJson('/api/patrullero/turno/cerrar', ['odometro_final' => 10_085])->assertOk();

    $this->withHeader('Idempotency-Key', $this->claveDelPaso)
        ->postJson("/api/patrullero/procedimientos/{$id}/pasos/{$this->paso->id}", ['observacion' => null])
        ->assertForbidden();

    $this->withHeader('Idempotency-Key', $this->claveDeApertura)
        ->postJson('/api/patrullero/procedimientos', ['tipo_id' => $this->tipo->id])
        ->assertForbidden();

    expect(Procedimiento::query()->count())->toBe(1);
});
```

### Paso 2 — verificación (cada comando debe terminar en `exit=0`)

```bash
bash "$S/verificar.sh" evidencia-sin-senal 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EvidenciaSinSenalIdempotenteTest.php tests/Feature/AccionIdempotenteTest.php tests/Feature/ApiProcedimientosTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php tests/Feature/AbilidadesTokenTerrenoTest.php'
bash "$S/verificar.sh" evidencia-sin-senal 1 './vendor/bin/pint --test tests/Feature/EvidenciaSinSenalIdempotenteTest.php'
bash "$S/verificar.sh" evidencia-sin-senal 1 'test -z "$(git status --porcelain -- app routes config database resources)"'
```

- El último comando comprueba que esta tarea no tocó código de producción.

### Paso 3 — commit

```bash
git add -- tests/Feature/EvidenciaSinSenalIdempotenteTest.php
git commit --only -m "test(terreno): fija el contrato de idempotencia de las acciones de procedimiento

La app de terreno va a reenviar desde su cola abrir un procedimiento, cumplir
un paso, derivar, cerrar y enviar una foto. Estos tests fijan lo que eso
exige del servidor: la misma clave no duplica, la clave de un patrullero no
sirve ni tapa la respuesta de otro, lo ajeno da 403 y el turno cerrado ya no
recibe evidencia." -- tests/Feature/EvidenciaSinSenalIdempotenteTest.php
```

### Criterios de aceptación

- La misma `Idempotency-Key` dos veces en `POST procedimientos` deja UN procedimiento y devuelve la misma respuesta, marcada `Idempotent-Replayed`.
- La misma clave usada por otro patrullero abre otro procedimiento; su respuesta nunca es la del primero.
- La secuencia abrir, paso, foto, derivar y cerrar, enviada dos veces cada una con su clave, deja un procedimiento cerrado con una foto y una derivación.
- Un paso, una foto, una derivación o un cierre sobre el procedimiento de otro turno responden 403, con clave o sin ella, y no cambian nada.
- La respuesta guardada del dueño no se le sirve a otro patrullero que mande la misma ruta con la misma clave.
- Observación de 501, motivo de 501 y relato de 4001 caracteres responden 422.
- Sin la habilidad `terreno` responde 403; `POST procedimientos` declara `X-RateLimit-Limit: 120`.
- Con el turno cerrado, un paso y una apertura tardíos responden 403.
- Esta tarea no modifica ningún archivo de `app/`, `routes/`, `config/`, `database/` ni `resources/`.

## Tarea 2: las dos colas resuelven el id de cliente, retienen la foto rechazada y no mandan audio sin destino

### Archivos

- `resources/app-terreno/evidencia-en-cola.test.ts` (nuevo)
- `resources/app-terreno/audio-sin-destino.test.ts` (nuevo)
- `resources/app-terreno/api.js`
- `resources/app-terreno/api.d.ts`
- `resources/app-terreno/cola.ts`
- `resources/app-terreno/cola-audio.ts`

### Paso 1 — los tests, completos, ANTES del código

Crear `resources/app-terreno/evidencia-en-cola.test.ts` con este contenido exacto:

```ts
/**
 * @vitest-environment node
 *
 * LA EVIDENCIA QUE SE HACE SIN SEÑAL VIAJA POR LA COLA Y NO SE PIERDE.
 *
 * Producción, 17-nov-2026: abrir un procedimiento, cumplir un paso, derivar,
 * cerrar y enviar una foto iban directo a la central. Sin señal sólo mostraban
 * un aviso y lo hecho desaparecía. Ahora se encolan, y la cola tiene que saber
 * tres cosas que antes no sabía:
 *
 * 1. Un paso o una foto de un procedimiento abierto sin señal no conoce todavía
 *    el id de la central: lleva `procedimientos/@<uuid>/...` y se resuelve al
 *    vaciar, cuando la apertura -que va delante- ya contestó.
 * 2. Cada acción sale con su `Idempotency-Key`, la misma en cada reintento: si
 *    la respuesta se perdió, la central la reconoce y no crea otra.
 * 3. Una foto que la central rechaza de plano no se borra: queda retenida hasta
 *    que el patrullero la reintente o la descarte.
 *
 * Se mide contra `api.js` de verdad sobre un almacén en memoria; lo único falso
 * es `fetch`.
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

    claves(): string[] {
        return [...this.#datos.keys()];
    }
}

let almacen = new AlmacenDePrueba();

(globalThis as Record<string, unknown>).window = {
    localStorage: almacen,
    addEventListener(): void {},
    removeEventListener(): void {},
};

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const {
    descartarRetenida,
    encolar,
    guardarServidor,
    guardarToken,
    invalidarSesion,
    leerCola,
    leerIdsDeCliente,
    leerRetenidas,
    olvidarCola,
    olvidarEsperas,
    PROCEDIMIENTO_SIN_REGISTRAR,
    reencolarRetenida,
    resolverRuta,
    vaciarCola,
} = await import('./api.js');

/** El id que el teléfono le dio al procedimiento abierto sin señal. */
const K = '3f6c1b1e-8a52-4a0e-9d57-6b1f0f6f2a11';
const CLAVE_DEL_PASO = '11111111-1111-4111-8111-111111111111';
const CLAVE_DE_LA_FOTO = '22222222-2222-4222-8222-222222222222';

interface Pedido {
    ruta: string;
    clave: string | null;
    cuerpo: string | null;
}

type Respuesta = { status: number; cuerpo?: unknown } | 'sin-senal';

/**
 * Un servidor que contesta por ruta. Cada ruta lleva una lista: la primera
 * respuesta para el primer pedido, la segunda para el segundo; la última se
 * repite. Lo que no se nombra contesta 200 `{}`.
 */
function servidorFalso(respuestas: Record<string, Respuesta[]> = {}): Pedido[] {
    const pedidos: Pedido[] = [];
    const vistos = new Map<string, number>();

    (globalThis as Record<string, unknown>).fetch = async (url: string, opciones: RequestInit = {}) => {
        const ruta = String(url).replace(/^.*\/api\/patrullero\//, '');
        const cabeceras = (opciones.headers ?? {}) as Record<string, string>;

        pedidos.push({ ruta, clave: cabeceras['Idempotency-Key'] ?? null, cuerpo: (opciones.body as string | undefined) ?? null });

        const lista = respuestas[ruta] ?? [{ status: 200, cuerpo: {} }];
        const vez = vistos.get(ruta) ?? 0;
        const respuesta = lista[Math.min(vez, lista.length - 1)];

        vistos.set(ruta, vez + 1);

        if (respuesta === 'sin-senal') {
            throw new TypeError('Failed to fetch');
        }

        return {
            ok: respuesta.status < 400,
            status: respuesta.status,
            headers: { get: (): string | null => null },
            json: async () => respuesta.cuerpo ?? {},
        };
    };

    return pedidos;
}

const rutas = (pedidos: Pedido[]): string[] => pedidos.map((pedido) => pedido.ruta);

const APERTURA_ACEPTADA: Respuesta = { status: 201, cuerpo: { procedimiento: { id: 42, folio: 'PRO-0042' } } };

/** Lo que el patrullero hizo sin señal: abrió un procedimiento, cumplió un paso y sacó una foto. */
async function encolarUnProcedimientoHechoSinSenal(): Promise<void> {
    await encolar({ ruta: 'procedimientos', cuerpo: '{"tipo_id":3,"incidente_id":null}', id_cliente: K });
    await encolar({ ruta: `procedimientos/@${K}/pasos/7`, cuerpo: '{"observacion":null}', id_cliente: CLAVE_DEL_PASO });
    await encolar({ ruta: `procedimientos/@${K}/fotos`, cuerpo: '{"foto":"data:image/jpeg;base64,FOTO"}', id_cliente: CLAVE_DE_LA_FOTO, conserva: true });
}

beforeEach(async () => {
    almacen = new AlmacenDePrueba();
    (globalThis as Record<string, unknown>).window = {
        localStorage: almacen,
        addEventListener(): void {},
        removeEventListener(): void {},
    };

    olvidarEsperas();
    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');
});

describe('un procedimiento abierto sin señal sale entero y en orden', () => {
    it('la apertura va primero y lo que sigue usa el id que le dio la central', async () => {
        const pedidos = servidorFalso({ procedimientos: [APERTURA_ACEPTADA] });

        await encolarUnProcedimientoHechoSinSenal();

        const resultado = await vaciarCola();

        expect(rutas(pedidos)).toEqual(['procedimientos', 'procedimientos/42/pasos/7', 'procedimientos/42/fotos']);
        expect(resultado.enviadas).toBe(3);
        expect(resultado.descartadas).toBe(0);
        expect(await leerCola()).toEqual([]);
        expect(await leerIdsDeCliente()).toEqual({ [K]: 42 });
    });

    it('cada acción lleva su clave de idempotencia, la que nació en el teléfono', async () => {
        const pedidos = servidorFalso({ procedimientos: [APERTURA_ACEPTADA] });

        await encolarUnProcedimientoHechoSinSenal();
        await vaciarCola();

        expect(pedidos.map((pedido) => pedido.clave)).toEqual([K, CLAVE_DEL_PASO, CLAVE_DE_LA_FOTO]);
    });

    it('sin señal en la apertura no sale nada de lo que viene detrás, y no se pierde nada', async () => {
        const pedidos = servidorFalso({ procedimientos: ['sin-senal'] });

        await encolarUnProcedimientoHechoSinSenal();

        const resultado = await vaciarCola();

        expect(rutas(pedidos)).toEqual(['procedimientos']);
        expect(resultado.pendientes).toBe(3);
        expect((await leerCola()).map((accion) => accion.ruta)).toEqual([
            'procedimientos',
            `procedimientos/@${K}/pasos/7`,
            `procedimientos/@${K}/fotos`,
        ]);
        expect(await leerRetenidas()).toEqual([]);
    });

    it('un 429 en la apertura la deja en la cola, y el reintento sale con LA MISMA clave: la central no crea dos', async () => {
        const pedidos = servidorFalso({ procedimientos: [{ status: 429, cuerpo: { message: 'Too Many Attempts.' } }, APERTURA_ACEPTADA] });

        await encolarUnProcedimientoHechoSinSenal();

        const primera = await vaciarCola();

        expect(primera.enviadas).toBe(0);
        expect(primera.descartadas).toBe(0);
        expect(await leerCola()).toHaveLength(3);

        olvidarEsperas();

        const segunda = await vaciarCola();

        expect(segunda.enviadas).toBe(3);
        expect(await leerCola()).toEqual([]);

        const aperturas = pedidos.filter((pedido) => pedido.ruta === 'procedimientos');

        expect(aperturas).toHaveLength(2);
        expect(aperturas[0].clave).toBe(K);
        expect(aperturas[1].clave).toBe(K);
        expect(aperturas[1].cuerpo).toBe(aperturas[0].cuerpo);
    });

    it('un paso sin señal, con la apertura ya entregada, espera y sale después con el id de la central', async () => {
        const pedidos = servidorFalso({ procedimientos: [APERTURA_ACEPTADA], 'procedimientos/42/pasos/7': ['sin-senal', { status: 200, cuerpo: {} }] });

        await encolarUnProcedimientoHechoSinSenal();
        await vaciarCola();

        // La apertura salió; el paso y la foto siguen, todavía con su referencia.
        expect((await leerCola()).map((accion) => accion.ruta)).toEqual([`procedimientos/@${K}/pasos/7`, `procedimientos/@${K}/fotos`]);

        await vaciarCola();

        expect(rutas(pedidos)).toEqual(['procedimientos', 'procedimientos/42/pasos/7', 'procedimientos/42/pasos/7', 'procedimientos/42/fotos']);
        expect(await leerCola()).toEqual([]);
    });

    it('resolverRuta deja igual una ruta sin referencia y devuelve null si la central aún no dio id', async () => {
        expect(await resolverRuta('incidentes/7/resolver')).toBe('incidentes/7/resolver');
        expect(await resolverRuta('procedimientos/9/pasos/2')).toBe('procedimientos/9/pasos/2');
        expect(await resolverRuta(`procedimientos/@${K}/cerrar`)).toBeNull();
    });
});

describe('una foto rechazada no se borra', () => {
    it('un 422 en la foto la saca de la cola y la deja RETENIDA, con el motivo', async () => {
        servidorFalso({
            procedimientos: [APERTURA_ACEPTADA],
            'procedimientos/42/fotos': [{ status: 422, cuerpo: { message: 'La hora de captura es anterior al inicio de tu turno.' } }],
        });

        await encolarUnProcedimientoHechoSinSenal();

        const resultado = await vaciarCola();

        expect(resultado.enviadas).toBe(2);
        expect(resultado.descartadas).toBe(1);
        expect(resultado.retenidas).toBe(1);
        expect(resultado.mensajesDescartados).toEqual(['La hora de captura es anterior al inicio de tu turno.']);
        expect(await leerCola()).toEqual([]);

        const retenidas = await leerRetenidas();

        expect(retenidas).toHaveLength(1);
        expect(retenidas[0].id_cliente).toBe(CLAVE_DE_LA_FOTO);
        expect(retenidas[0].cuerpo).toContain('data:image/jpeg;base64,FOTO');
        expect(retenidas[0].motivo).toBe('La hora de captura es anterior al inicio de tu turno.');
        expect(retenidas[0].estado).toBe(422);
    });

    it('la foto retenida no traba lo que viene detrás', async () => {
        const pedidos = servidorFalso({
            procedimientos: [APERTURA_ACEPTADA],
            'procedimientos/42/fotos': [{ status: 422, cuerpo: { message: 'La foto no es una imagen.' } }],
        });

        await encolarUnProcedimientoHechoSinSenal();
        await encolar({ ruta: `procedimientos/@${K}/cerrar`, cuerpo: '{"relato":"sin novedad"}' });

        await vaciarCola();

        expect(rutas(pedidos)).toEqual(['procedimientos', 'procedimientos/42/pasos/7', 'procedimientos/42/fotos', 'procedimientos/42/cerrar']);
        expect(await leerCola()).toEqual([]);
        expect(await leerRetenidas()).toHaveLength(1);
    });

    it('una acción que no es foto se descarta como siempre: no queda retenida', async () => {
        servidorFalso({ 'incidentes/7/resolver': [{ status: 422, cuerpo: { message: 'El incidente cambió de patrulla.' } }] });

        await encolar({ ruta: 'incidentes/7/resolver', cuerpo: '{"nota":"listo"}' });

        const resultado = await vaciarCola();

        expect(resultado.descartadas).toBe(1);
        expect(resultado.retenidas).toBeUndefined();
        expect(resultado.mensajesDescartados).toEqual(['El incidente cambió de patrulla.']);
        expect(await leerRetenidas()).toEqual([]);
    });

    it('reintentar la devuelve a la cola con la misma clave, y sale', async () => {
        const pedidos = servidorFalso({
            procedimientos: [APERTURA_ACEPTADA],
            'procedimientos/42/fotos': [{ status: 422, cuerpo: { message: 'La hora de captura no se entiende.' } }, { status: 201, cuerpo: {} }],
        });

        await encolarUnProcedimientoHechoSinSenal();
        await vaciarCola();

        expect(await reencolarRetenida(CLAVE_DE_LA_FOTO)).toBe(true);
        expect(await leerRetenidas()).toEqual([]);

        const cola = await leerCola();

        expect(cola).toHaveLength(1);
        expect(cola[0].id_cliente).toBe(CLAVE_DE_LA_FOTO);
        expect(cola[0]).not.toHaveProperty('motivo');
        expect(cola[0]).not.toHaveProperty('estado');
        expect(cola[0]).not.toHaveProperty('retenidaEn');

        const resultado = await vaciarCola();

        expect(resultado.enviadas).toBe(1);
        expect(await leerCola()).toEqual([]);
        expect(pedidos.filter((pedido) => pedido.ruta === 'procedimientos/42/fotos').map((pedido) => pedido.clave)).toEqual([
            CLAVE_DE_LA_FOTO,
            CLAVE_DE_LA_FOTO,
        ]);
    });

    it('sólo el descarte explícito la borra, y devuelve false si no estaba', async () => {
        servidorFalso({ procedimientos: [APERTURA_ACEPTADA], 'procedimientos/42/fotos': [{ status: 422, cuerpo: { message: 'La foto no es una imagen.' } }] });

        await encolarUnProcedimientoHechoSinSenal();
        await vaciarCola();
        // Otro vaciado no la toca: nada la reintenta ni la borra sola.
        await vaciarCola();

        expect(await leerRetenidas()).toHaveLength(1);
        expect(await descartarRetenida('no-existe')).toBe(false);
        expect(await descartarRetenida(CLAVE_DE_LA_FOTO)).toBe(true);
        expect(await leerRetenidas()).toEqual([]);
        expect(await reencolarRetenida(CLAVE_DE_LA_FOTO)).toBe(false);
    });
});

describe('si la central rechaza la apertura', () => {
    it('sus pasos se descartan diciendo por qué, y su foto queda retenida', async () => {
        const pedidos = servidorFalso({ procedimientos: [{ status: 422, cuerpo: { message: 'Inicia una ronda antes de registrar un procedimiento.' } }] });

        await encolarUnProcedimientoHechoSinSenal();

        const resultado = await vaciarCola();

        // Sólo salió la apertura: lo demás no tenía a dónde ir.
        expect(rutas(pedidos)).toEqual(['procedimientos']);
        expect(resultado.enviadas).toBe(0);
        expect(resultado.descartadas).toBe(3);
        expect(resultado.retenidas).toBe(1);
        expect(resultado.mensajesDescartados).toEqual([
            'Inicia una ronda antes de registrar un procedimiento.',
            PROCEDIMIENTO_SIN_REGISTRAR,
            PROCEDIMIENTO_SIN_REGISTRAR,
        ]);
        expect(await leerCola()).toEqual([]);

        const retenidas = await leerRetenidas();

        expect(retenidas).toHaveLength(1);
        expect(retenidas[0].id_cliente).toBe(CLAVE_DE_LA_FOTO);
        expect(retenidas[0].estado).toBeNull();
    });
});

describe('lo que no cambia', () => {
    it('el pánico sigue saliendo primero, delante de la evidencia', async () => {
        const pedidos = servidorFalso({ procedimientos: [APERTURA_ACEPTADA] });

        await encolarUnProcedimientoHechoSinSenal();
        await encolar({ ruta: 'panico', cuerpo: '{}' });

        await vaciarCola();

        expect(rutas(pedidos)[0]).toBe('panico');
        expect(rutas(pedidos).slice(1)).toEqual(['procedimientos', 'procedimientos/42/pasos/7', 'procedimientos/42/fotos']);
    });

    it('un pánico encolado y rechazado recibe el mismo trato que antes de este cambio: ni retenido ni distinto', async () => {
        servidorFalso({ panico: [{ status: 422, cuerpo: { message: 'La latitud está fuera de la comuna.' } }] });

        await encolar({ ruta: 'panico', cuerpo: '{"latitud":10,"longitud":10}' });

        const resultado = await vaciarCola();

        expect(resultado.descartadas).toBe(1);
        expect(resultado.retenidas).toBeUndefined();
        expect(await leerRetenidas()).toEqual([]);
    });

    it('olvidarCola() borra también las fotos retenidas y los ids: nada queda para el siguiente patrullero', async () => {
        servidorFalso({ procedimientos: [APERTURA_ACEPTADA], 'procedimientos/42/fotos': [{ status: 422, cuerpo: { message: 'La foto no es una imagen.' } }] });

        await encolarUnProcedimientoHechoSinSenal();
        await vaciarCola();

        expect(await leerRetenidas()).toHaveLength(1);
        expect(await leerIdsDeCliente()).toEqual({ [K]: 42 });

        await olvidarCola();

        expect(await leerRetenidas()).toEqual([]);
        expect(await leerIdsDeCliente()).toEqual({});
        expect(await leerCola()).toEqual([]);
        // Ni una clave con evidencia: sólo quedan el servidor y el token.
        expect(JSON.stringify(almacen.claves())).not.toContain('retenida');
        expect(JSON.stringify(almacen.claves())).not.toContain('ids-de-cliente');
    });

    it('la respuesta de una apertura que llega después de salir() no anota nada', async () => {
        let soltar: (valor: unknown) => void = () => {};

        (globalThis as Record<string, unknown>).fetch = async () =>
            new Promise((resolver) => {
                soltar = resolver;
            });

        await encolar({ ruta: 'procedimientos', cuerpo: '{"tipo_id":3,"incidente_id":null}', id_cliente: K });

        const enVuelo = vaciarCola();

        await new Promise((resolver) => setTimeout(resolver, 0));

        invalidarSesion();
        await olvidarCola();

        soltar({ ok: true, status: 201, headers: { get: (): string | null => null }, json: async () => ({ procedimiento: { id: 42 } }) });

        await enVuelo;

        expect(await leerIdsDeCliente()).toEqual({});
        expect(await leerCola()).toEqual([]);
    });

    it('tras salir(), ni reintentar ni descartar tocan lo retenido de la sesión anterior', async () => {
        const generacionAnterior = (await import('./api.js')).generacionDeSesion();

        invalidarSesion();

        expect(await reencolarRetenida(CLAVE_DE_LA_FOTO, generacionAnterior)).toBe(false);
        expect(await descartarRetenida(CLAVE_DE_LA_FOTO, generacionAnterior)).toBe(false);
    });
});
```

Crear `resources/app-terreno/audio-sin-destino.test.ts` con este contenido exacto:

```ts
/**
 * @vitest-environment node
 *
 * UN TRAMO DE AUDIO SIN DESTINO NO SE ENVÍA NI SE DESCARTA.
 *
 * Un tramo sin incidente ni procedimiento salía a `incidentes/null/audio`; la
 * central contestaba 404 y la cola de audio lo tomaba por un rechazo
 * definitivo: borraba el archivo. Y un tramo grabado sobre un procedimiento
 * abierto sin señal no tenía cómo nombrarlo. Ahora:
 *
 * - sin destino no se pide nada: el tramo se conserva y se cuenta aparte;
 * - el procedimiento del teléfono viaja como `procedimientoCliente` y se cambia
 *   por el id de la central cuando ésta lo da.
 *
 * Se prueba con `api.js`, `cola.ts` y `cola-audio.ts` de verdad sobre un almacén
 * en memoria; lo único falso es `fetch` y el plugin nativo.
 */
import { beforeEach, describe, expect, it, vi } from 'vitest';

const plugin = vi.hoisted(() => ({
    leidos: [] as string[],
    borrados: [] as string[],
}));

vi.mock('./terreno-nativo.js', () => ({
    esNativo: () => false,
    leerTramoDeAudio: async (id: string): Promise<string> => {
        plugin.leidos.push(id);

        return 'QUJD';
    },
    borrarTramoDeAudio: async (id: string): Promise<void> => {
        plugin.borrados.push(id);
    },
}));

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

const { encolar, guardarServidor, guardarToken, olvidarCola, olvidarEsperas, vaciarCola } = await import('./api.js');
const { encolarTramo, fijarDestinosDeAudio, leerColaDeAudio, rutaDelTramo, sincronizarAudio } = await import('./cola-audio.js');

/** El id que el teléfono le dio al procedimiento abierto sin señal. */
const K = '3f6c1b1e-8a52-4a0e-9d57-6b1f0f6f2a11';

interface PedidoFalso {
    ruta: string;
    cuerpo: string | null;
}

function servidorFalso(): PedidoFalso[] {
    const pedidos: PedidoFalso[] = [];

    (globalThis as Record<string, unknown>).fetch = async (url: string, opciones: RequestInit = {}) => {
        const ruta = String(url).replace(/^.*\/api\/patrullero\//, '');

        pedidos.push({ ruta, cuerpo: (opciones.body as string | undefined) ?? null });

        // La central de verdad: una ruta con `null` en el medio no existe.
        if (ruta.includes('null')) {
            return { ok: false, status: 404, headers: { get: (): string | null => null }, json: async () => ({ message: 'Not Found' }) };
        }

        return {
            ok: true,
            status: 201,
            headers: { get: (): string | null => null },
            json: async () => (ruta === 'procedimientos' ? { procedimiento: { id: 42 } } : {}),
        };
    };

    return pedidos;
}

function tramo(id: string, orden: number, extra: Record<string, unknown> = {}) {
    return {
        id,
        grabacionId: '01J8Q2Z3K4M5N6P7R8S9T0V1W2',
        tipo: 'intervencion' as const,
        incidenteId: null as number | null,
        procedimientoId: null as number | null,
        destino: null,
        orden,
        capturadoEn: '2026-11-17T14:03:11.000Z',
        duracionMs: 60120,
        bytes: 120000,
        sha256: 'a'.repeat(64),
        interrumpido: false,
        motivoInterrupcion: null,
        ...extra,
    };
}

beforeEach(async () => {
    (globalThis as Record<string, unknown>).window = {
        localStorage: new AlmacenDePrueba(),
        addEventListener(): void {},
        removeEventListener(): void {},
    };
    plugin.leidos = [];
    plugin.borrados = [];

    olvidarEsperas();
    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');
});

describe('la ruta de un tramo', () => {
    it('sin incidente ni procedimiento no hay ruta: null, nunca `incidentes/null/audio`', () => {
        expect(rutaDelTramo(tramo('t', 1))).toBeNull();
    });

    it('con incidente o con procedimiento de la central, la de siempre', () => {
        expect(rutaDelTramo(tramo('t', 1, { incidenteId: 7 }))).toBe('incidentes/7/audio');
        expect(rutaDelTramo(tramo('t', 1, { incidenteId: 7, procedimientoId: 9 }))).toBe('procedimientos/9/audio');
    });

    it('grabado sobre un procedimiento del teléfono: espera su id, y con el id va a ESE procedimiento', () => {
        const delTelefono = tramo('t', 1, { incidenteId: 7, procedimientoCliente: K });

        // Aunque haya incidente: se grabó sobre el procedimiento, no sobre el incidente.
        expect(rutaDelTramo(delTelefono)).toBeNull();
        expect(rutaDelTramo(delTelefono, { [K]: 42 })).toBe('procedimientos/42/audio');
    });
});

describe('subir tramos sin destino', () => {
    it('no pide nada, no borra el archivo y deja el tramo en el índice', async () => {
        const pedidos = servidorFalso();

        await encolarTramo(tramo('huerfano', 1));

        const resultado = await sincronizarAudio();

        expect(pedidos).toEqual([]);
        expect(plugin.leidos).toEqual([]);
        expect(plugin.borrados).toEqual([]);
        expect(resultado.descartados).toBe(0);
        expect(resultado.descartes).toBeUndefined();
        expect(resultado.pendientes).toBe(1);
        expect(resultado.sinDestino).toBe(1);
        expect((await leerColaDeAudio()).map((t) => t.id)).toEqual(['huerfano']);
    });

    it('no tapa a los que vienen detrás: el que tiene destino sube', async () => {
        const pedidos = servidorFalso();

        await encolarTramo(tramo('huerfano', 1));
        await encolarTramo(tramo('con-incidente', 2, { incidenteId: 7 }));

        const resultado = await sincronizarAudio();

        expect(pedidos.map((p) => p.ruta)).toEqual(['incidentes/7/audio']);
        expect(plugin.borrados).toEqual(['con-incidente']);
        expect(resultado.enviados).toBe(1);
        expect(resultado.sinDestino).toBe(1);
        expect((await leerColaDeAudio()).map((t) => t.id)).toEqual(['huerfano']);
    });

    it('una pasada sin tramos huérfanos conserva la forma de siempre: sin la clave `sinDestino`', async () => {
        servidorFalso();

        await encolarTramo(tramo('con-incidente', 1, { incidenteId: 7 }));

        expect(await sincronizarAudio()).not.toHaveProperty('sinDestino');
    });
});

describe('el audio de un procedimiento abierto sin señal', () => {
    it('espera detrás de la apertura y sube al procedimiento cuando la central le da id', async () => {
        const pedidos = servidorFalso();

        await encolar({ ruta: 'procedimientos', cuerpo: '{"tipo_id":3,"incidente_id":null}', id_cliente: K });
        await encolarTramo(tramo('t1', 1, { procedimientoCliente: K }));

        // Con la apertura todavía en la cola principal, el audio no se mueve.
        const antes = await sincronizarAudio();

        expect(pedidos).toEqual([]);
        expect(antes.pendientes).toBe(1);

        await vaciarCola();

        const despues = await sincronizarAudio();

        expect(pedidos.map((p) => p.ruta)).toEqual(['procedimientos', 'procedimientos/42/audio']);
        expect(despues.enviados).toBe(1);
        expect(await leerColaDeAudio()).toEqual([]);
    });

    it('el dictado sobre ese procedimiento manda el id de la central en el cuerpo', async () => {
        const pedidos = servidorFalso();

        await encolar({ ruta: 'procedimientos', cuerpo: '{"tipo_id":3,"incidente_id":null}', id_cliente: K });
        await vaciarCola();
        await encolarTramo(tramo('d1', 1, { tipo: 'dictado', destino: 'relato_procedimiento', procedimientoCliente: K }));

        await sincronizarAudio();

        const dictado = pedidos.find((p) => p.ruta === 'dictados');

        expect(JSON.parse(dictado?.cuerpo ?? '{}').procedimiento_id).toBe(42);
    });

    it('fijarDestinosDeAudio() deja escrito el id de la central: el tramo custodiado sobrevive al borrado de la cola', async () => {
        const pedidos = servidorFalso();

        await encolar({ ruta: 'procedimientos', cuerpo: '{"tipo_id":3,"incidente_id":null}', id_cliente: K });
        await vaciarCola();
        await encolarTramo(tramo('t1', 1, { procedimientoCliente: K }));

        await fijarDestinosDeAudio();
        // Lo que hace `salir()` después: se van la cola y el mapa de ids.
        await olvidarCola();

        const [custodiado] = await leerColaDeAudio();

        expect(custodiado.procedimientoId).toBe(42);
        expect(custodiado.procedimientoCliente).toBeNull();

        await sincronizarAudio();

        expect(pedidos.map((p) => p.ruta)).toEqual(['procedimientos', 'procedimientos/42/audio']);
    });

    it('fijarDestinosDeAudio() no toca un tramo cuyo procedimiento todavía no tiene id', async () => {
        await encolarTramo(tramo('t1', 1, { procedimientoCliente: K }));

        await fijarDestinosDeAudio();

        const [pendiente] = await leerColaDeAudio();

        expect(pendiente.procedimientoId).toBeNull();
        expect(pendiente.procedimientoCliente).toBe(K);
    });
});
```

Registrar el rojo (los dos archivos fallan: `api.js` y `cola-audio.ts` todavía no exportan lo que usan):

```bash
bash "$S/verificar.sh" evidencia-sin-senal 2 --rojo 'npx vitest run resources/app-terreno/evidencia-en-cola.test.ts resources/app-terreno/audio-sin-destino.test.ts'
```

### Paso 2 — el código

Qué cambia y por qué:

- **`api.js`**
  - Dos almacenes nuevos: `terreno.ids-de-cliente` y `terreno.evidencia-retenida`. `olvidarCola()` borra los dos en el mismo paso exclusivo que la cola.
  - `resolverRuta()` cambia `procedimientos/@<uuid>/…` por el id de la central; devuelve `null` si todavía no lo hay.
  - `entregarUna()` resuelve la ruta antes de pedir; al entregar una apertura (`ruta === 'procedimientos'`) anota el id que devolvió la central.
  - `sacarSinEntregar()` reemplaza al descarte: una entrada con `conserva: true` se RETIENE; el resto se descarta como siempre. Una entrada cuya ruta no se puede resolver (su apertura fue rechazada) recibe el mismo trato, con el texto `PROCEDIMIENTO_SIN_REGISTRAR`.
  - El resultado del vaciado lleva `retenidas` SÓLO cuando hay alguna: los `toEqual` de `cola.test.ts` no se tocan.
  - `insertar()`, `podarElRastro()`, el orden «acciones antes que rastro» y el 401 no cambian.
- **`cola-audio.ts`**
  - `rutaDelTramo()` devuelve `null` cuando el tramo no tiene a dónde ir; `entregarTramos()` lo salta sin pedir ni borrar y lo cuenta en `sinDestino` (clave presente sólo si hay alguno).
  - `procedimientoCliente` en el índice, resuelto con el mapa de ids; `fijarDestinosDeAudio()` lo deja escrito antes de que `salir()` borre el mapa.

**`resources/app-terreno/api.js`**:

```diff
--- a/resources/app-terreno/api.js
+++ b/resources/app-terreno/api.js
@@ -15,6 +15,22 @@
 const CLAVE_COLA = 'terreno.cola';
 
 /*
+ * LA EVIDENCIA QUE SE HACE SIN SEÑAL (procedimientos, pasos, derivaciones,
+ * cierres y fotos) viaja por la MISMA cola. Dos almacenes más, los dos del
+ * patrullero y los dos borrados por `olvidarCola()`:
+ *
+ * - `terreno.ids-de-cliente`: qué id le dio la central a cada procedimiento
+ *   que se abrió en el teléfono (`{ uuid: id }`). Un paso encolado sobre un
+ *   procedimiento sin id todavía lleva `procedimientos/@<uuid>/...` y se
+ *   resuelve acá, al vaciar.
+ * - `terreno.evidencia-retenida`: las fotos que la central rechazó de plano.
+ *   No se borran solas: esperan a que el patrullero las reintente o las
+ *   descarte.
+ */
+const CLAVE_IDS = 'terreno.ids-de-cliente';
+const CLAVE_RETENIDAS = 'terreno.evidencia-retenida';
+
+/*
  * La «generación» de la sesión: `salir()` la incrementa. Todo lo que escribe la
  * cola tras un `await` la comprueba antes de escribir; si cambió, quien empezó
  * la operación ya no tiene sesión y escribir resucitaría su cola en el teléfono
@@ -381,6 +397,19 @@
 /** El aviso de una acción descartada cuando la central no explicó por qué. */
 const DESCARTE_SIN_MENSAJE = 'La central rechazó una acción guardada sin señal. Revisa el incidente.';
 
+/** La ruta que ABRE un procedimiento: su respuesta trae el id que le dio la central. */
+const RUTA_DE_APERTURA = 'procedimientos';
+
+/** `procedimientos/@<uuid>/...`: una acción sobre un procedimiento que todavía no tiene id de la central. */
+const REFERENCIA_DE_CLIENTE = /^procedimientos\/@([0-9a-fA-F-]{36})\//;
+
+/** Lo que se dice de una acción cuyo procedimiento nunca llegó a registrarse en la central. */
+export const PROCEDIMIENTO_SIN_REGISTRAR =
+    'El procedimiento no se pudo registrar en la central, así que lo que hiciste en él no se envió. Regístralo de nuevo.';
+
+/** El motivo de una foto retenida cuando la central no explicó por qué la rechazó. */
+const RETENIDA_SIN_MENSAJE = 'La central rechazó la foto y no dijo por qué.';
+
 /*
  * LA EXCLUSIÓN MUTUA DE LA COLA, y por qué hace falta.
  *
@@ -567,10 +596,187 @@
     // siguiente patrullero.
     await enExclusiva(async () => {
         await Preferences.remove({ key: CLAVE_COLA });
+        // Lo retenido son fotos en base64 de quien se baja del móvil, y los ids
+        // dicen qué procedimientos abrió: se van con la cola, en el mismo paso.
+        await Preferences.remove({ key: CLAVE_RETENIDAS });
+        await Preferences.remove({ key: CLAVE_IDS });
         rastroEnCola = false;
     });
 }
 
+/** Lee una clave que guarda JSON; lo ilegible o ausente vale `porDefecto`. */
+async function leerJson(clave, porDefecto) {
+    const { value } = await Preferences.get({ key: clave });
+
+    try {
+        return value === null || value === undefined ? porDefecto : JSON.parse(value);
+    } catch {
+        return porDefecto;
+    }
+}
+
+/**
+ * Qué id le dio la central a cada procedimiento abierto en el teléfono.
+ *
+ * @returns {Promise<Record<string, number>>}
+ */
+export async function leerIdsDeCliente() {
+    const ids = await leerJson(CLAVE_IDS, {});
+
+    return ids !== null && typeof ids === 'object' && ! Array.isArray(ids) ? ids : {};
+}
+
+/** Anota el id que la central le dio a un procedimiento abierto en el teléfono. */
+function anotarIdDeCliente(idCliente, id, generacionDeOrigen) {
+    return enExclusiva(async () => {
+        // La respuesta llegó cuando quien abrió el procedimiento ya había
+        // salido: anotarla dejaría un rastro suyo en el teléfono del siguiente.
+        if (generacionDeOrigen !== generacion) {
+            return;
+        }
+
+        const ids = await leerIdsDeCliente();
+
+        await Preferences.set({ key: CLAVE_IDS, value: JSON.stringify({ ...ids, [idCliente]: id }) });
+    });
+}
+
+/**
+ * La ruta tal como hay que pedirla: cambia `@<uuid>` por el id de la central.
+ *
+ * Devuelve la misma ruta si no lleva referencia de cliente, y `null` si la
+ * lleva y la central todavía no le dio id a ese procedimiento.
+ *
+ * @param {string} ruta
+ * @returns {Promise<string|null>}
+ */
+export async function resolverRuta(ruta) {
+    const referencia = REFERENCIA_DE_CLIENTE.exec(ruta);
+
+    if (referencia === null) {
+        return ruta;
+    }
+
+    const id = (await leerIdsDeCliente())[referencia[1].toLowerCase()];
+
+    return Number.isInteger(id) ? ruta.replace(`@${referencia[1]}`, String(id)) : null;
+}
+
+/**
+ * Las fotos que la central rechazó y que siguen guardadas en el teléfono.
+ *
+ * Cada una es la entrada de la cola tal como estaba, más `motivo` (lo que dijo
+ * la central, o una frase fija), `estado` (el código HTTP, o `null`) y
+ * `retenidaEn`.
+ */
+export async function leerRetenidas() {
+    const retenidas = await leerJson(CLAVE_RETENIDAS, []);
+
+    return Array.isArray(retenidas) ? retenidas : [];
+}
+
+/**
+ * Saca de la cola una foto rechazada y la deja RETENIDA, en una sola operación.
+ *
+ * Primero escribe lo retenido y después la cola: si la app muere entre las dos
+ * escrituras la foto queda en los dos lados (y la próxima pasada la vuelve a
+ * retener sin duplicarla), nunca en ninguno.
+ */
+function retener(accion, motivo, estado, generacionDeOrigen) {
+    return enExclusiva(async () => {
+        if (generacionDeOrigen !== generacion) {
+            return 'sin-sesion';
+        }
+
+        const retenidas = (await leerRetenidas()).filter((otra) => otra.id_cliente !== accion.id_cliente);
+
+        retenidas.push({ ...accion, motivo, estado, retenidaEn: Date.now() });
+
+        await Preferences.set({ key: CLAVE_RETENIDAS, value: JSON.stringify(retenidas) });
+
+        const cola = await leerCola();
+        const indice = cola.findIndex(
+            (candidata) =>
+                candidata.encoladoEn === accion.encoladoEn &&
+                candidata.ruta === accion.ruta &&
+                candidata.cuerpo === accion.cuerpo,
+        );
+
+        if (indice !== -1) {
+            cola.splice(indice, 1);
+
+            await Preferences.set({ key: CLAVE_COLA, value: JSON.stringify(cola) });
+        }
+
+        return 'retenida';
+    });
+}
+
+/**
+ * Devuelve una foto retenida a la cola, al final, para volver a intentarla.
+ *
+ * Conserva su `id_cliente`: si la central ya la había recibido, la reconoce y
+ * no la guarda dos veces. `false` si no estaba o si la sesión cambió.
+ */
+export async function reencolarRetenida(idCliente, generacionDeOrigen = generacion) {
+    return enExclusiva(async () => {
+        if (generacionDeOrigen !== generacion) {
+            return false;
+        }
+
+        const retenidas = await leerRetenidas();
+        const retenida = retenidas.find((otra) => otra.id_cliente === idCliente);
+
+        if (retenida === undefined) {
+            return false;
+        }
+
+        // La entrada vuelve a la cola sin lo que se le anotó al retenerla.
+        const accion = { ...retenida, encoladoEn: Date.now() };
+
+        delete accion.motivo;
+        delete accion.estado;
+        delete accion.retenidaEn;
+
+        const cola = await leerCola();
+
+        // La cola ANTES que lo retenido: si la app muere en medio, la foto
+        // queda en los dos lados, nunca en ninguno.
+        cola.push(accion);
+
+        await Preferences.set({ key: CLAVE_COLA, value: JSON.stringify(cola) });
+        await Preferences.set({
+            key: CLAVE_RETENIDAS,
+            value: JSON.stringify(retenidas.filter((otra) => otra.id_cliente !== idCliente)),
+        });
+
+        return true;
+    });
+}
+
+/**
+ * Borra una foto retenida. Es el ÚNICO camino por el que se borra una, y sólo
+ * lo llama quien recibió la confirmación del patrullero.
+ */
+export async function descartarRetenida(idCliente, generacionDeOrigen = generacion) {
+    return enExclusiva(async () => {
+        if (generacionDeOrigen !== generacion) {
+            return false;
+        }
+
+        const retenidas = await leerRetenidas();
+        const quedan = retenidas.filter((otra) => otra.id_cliente !== idCliente);
+
+        if (quedan.length === retenidas.length) {
+            return false;
+        }
+
+        await Preferences.set({ key: CLAVE_RETENIDAS, value: JSON.stringify(quedan) });
+
+        return true;
+    });
+}
+
 /**
  * Quita de la cola UNA acción ya resuelta —enviada o descartada—, releyendo.
  *
@@ -692,7 +898,7 @@
  */
 async function entregarLoPendiente() {
     const generacionDeOrigen = generacion;
-    const cuenta = { enviadas: 0, descartadas: 0, mensajesDescartados: [], sesionRevocada: false, sinRed: false };
+    const cuenta = { enviadas: 0, descartadas: 0, retenidas: 0, mensajesDescartados: [], sesionRevocada: false, sinRed: false };
 
     // PRIMERO lo que hizo la patrulla, en su orden; DESPUÉS el rastro. El
     // rastro no pertenece a la máquina de estado de ningún incidente, así que
@@ -711,7 +917,7 @@
             break;
         }
 
-        if (! (await entregarUna(accion, cuenta))) {
+        if (! (await entregarUna(accion, cuenta, generacionDeOrigen))) {
             break;
         }
 
@@ -736,6 +942,10 @@
     return {
         enviadas: cuenta.enviadas,
         descartadas: cuenta.descartadas,
+        // De las descartadas, cuántas NO se borraron: son fotos que quedaron
+        // retenidas en el teléfono para reintentarlas o descartarlas a mano.
+        // Sólo cuando hay alguna: el resto de los vaciados conserva su forma.
+        ...(cuenta.retenidas > 0 ? { retenidas: cuenta.retenidas } : {}),
         mensajesDescartados: cuenta.mensajesDescartados,
         // Lo que quedó de verdad en el almacén, no lo que este vaciado creía:
         // incluye lo que se encoló mientras corría, que es lo que hace que
@@ -755,14 +965,31 @@
  * Manda UNA entrada de la cola. Devuelve si hay que quitarla (enviada o
  * descartada) o si el vaciado de ese tramo se detiene acá, con ella adentro.
  */
-async function entregarUna(accion, cuenta) {
+async function entregarUna(accion, cuenta, generacionDeOrigen = generacion) {
+    // Una acción sobre un procedimiento abierto en el teléfono: la ruta lleva
+    // su id de cliente y acá se cambia por el que le dio la central.
+    const ruta = await resolverRuta(accion.ruta);
+
+    if (ruta === null) {
+        // La apertura va SIEMPRE delante en la cola: si ya no está y no dejó
+        // id, es que la central la rechazó. Esta acción no tiene a dónde ir.
+        return sacarSinEntregar(accion, cuenta, generacionDeOrigen, PROCEDIMIENTO_SIN_REGISTRAR, null);
+    }
+
     try {
-        await pedir(accion.ruta, {
+        const respuesta = await pedir(ruta, {
             method: accion.metodo ?? 'POST',
             body: accion.cuerpo,
             // Las acciones de un APK viejo no traen clave: salen como antes.
             ...(accion.id_cliente ? { headers: { 'Idempotency-Key': accion.id_cliente } } : {}),
         });
+
+        // El procedimiento ya existe en la central: se anota su id para lo
+        // que viene detrás en la cola (sus pasos, su foto, su cierre).
+        if (accion.ruta === RUTA_DE_APERTURA && accion.id_cliente && Number.isInteger(respuesta?.procedimiento?.id)) {
+            await anotarIdDeCliente(String(accion.id_cliente).toLowerCase(), respuesta.procedimiento.id, generacionDeOrigen);
+        }
+
         cuenta.enviadas++;
 
         return true;
@@ -785,13 +1012,41 @@
             return false;
         }
 
-        cuenta.descartadas++;
-        // Sin `message` del servidor, «Error 422» no le dice nada al
-        // patrullero: se avisa con un texto fijo que dice qué hacer.
-        cuenta.mensajesDescartados.push(error?.mensajeDelServidor ?? DESCARTE_SIN_MENSAJE);
+        return sacarSinEntregar(
+            accion,
+            cuenta,
+            generacionDeOrigen,
+            // Sin `message` del servidor, «Error 422» no le dice nada al
+            // patrullero: se avisa con un texto fijo que dice qué hacer.
+            error?.mensajeDelServidor ?? (accion.conserva === true ? RETENIDA_SIN_MENSAJE : DESCARTE_SIN_MENSAJE),
+            typeof error?.estado === 'number' ? error.estado : null,
+        );
+    }
+}
 
-        return true;
+/**
+ * Qué se hace con una acción que la central rechazó de plano.
+ *
+ * Una acción cualquiera se descarta y se avisa, como siempre. Una FOTO
+ * (`conserva: true`) no: es la única copia de una evidencia, así que sale de
+ * la cola -para no trabar lo que viene detrás- pero queda RETENIDA hasta que
+ * el patrullero la reintente o la descarte.
+ *
+ * Devuelve si el vaciado sigue (`false` sólo cuando la sesión cambió).
+ */
+async function sacarSinEntregar(accion, cuenta, generacionDeOrigen, mensaje, estado) {
+    if (accion.conserva === true) {
+        if ((await retener(accion, mensaje, estado, generacionDeOrigen)) === 'sin-sesion') {
+            return false;
+        }
+
+        cuenta.retenidas++;
     }
+
+    cuenta.descartadas++;
+    cuenta.mensajesDescartados.push(mensaje);
+
+    return true;
 }
 
 /**
```

**`resources/app-terreno/api.d.ts`**:

```diff
--- a/resources/app-terreno/api.d.ts
+++ b/resources/app-terreno/api.d.ts
@@ -17,6 +17,22 @@
     ruta: string;
     metodo?: string;
     cuerpo?: string | null;
+    /**
+     * La clave de idempotencia, cuando quien encola ya la eligió: la misma que
+     * usó en el intento directo, o la que identifica a un procedimiento abierto
+     * en el teléfono. Sin ella, `encolar()` genera una.
+     */
+    id_cliente?: string;
+    /**
+     * Es una foto: si la central la rechaza de plano NO se borra, queda
+     * retenida (`leerRetenidas()`) hasta que el patrullero decida.
+     */
+    conserva?: boolean;
+    /**
+     * Sólo en la apertura de un procedimiento: lo que hace falta para volver a
+     * dibujarlo mientras la central no lo conoce (`procedimiento-pendiente.ts`).
+     */
+    vista?: unknown;
 }
 
 /** Lo mismo, ya en la cola: `encolar()` le agrega la marca de tiempo. */
@@ -26,10 +42,25 @@
     id_cliente?: string;
 }
 
+/** Una foto que la central rechazó y que sigue guardada en el teléfono. */
+export interface AccionRetenida extends AccionEnCola {
+    /** Lo que dijo la central, o una frase fija si no dijo nada. */
+    motivo: string;
+    /** El código HTTP del rechazo; `null` si su procedimiento nunca llegó a registrarse. */
+    estado: number | null;
+    retenidaEn: number;
+}
+
 export interface ResultadoDeVaciado {
     enviadas: number;
     descartadas: number;
     /**
+     * De las descartadas, cuántas NO se borraron: fotos que la central rechazó
+     * y que quedaron retenidas en el teléfono. Ausente en los dobles de las
+     * pruebas anteriores: quien la lea usa `?? 0`.
+     */
+    retenidas?: number;
+    /**
      * El `message` que el servidor mandó por cada acción descartada, en el
      * mismo orden (C1-M2). Nunca uno genérico: es lo único con lo que quien
      * llama puede avisarle a la patrullero qué NO quedó hecho -el caso
@@ -146,6 +177,27 @@
 
 export declare function olvidarCola(): Promise<void>;
 
+/** Lo que se dice de una acción cuyo procedimiento nunca llegó a registrarse en la central. */
+export declare const PROCEDIMIENTO_SIN_REGISTRAR: string;
+
+/** Qué id le dio la central a cada procedimiento abierto en el teléfono (`{ uuid: id }`). */
+export declare function leerIdsDeCliente(): Promise<Record<string, number>>;
+
+/**
+ * La ruta con `@<uuid>` cambiado por el id de la central; la misma ruta si no
+ * lleva referencia de cliente, y `null` si la central aún no le dio id.
+ */
+export declare function resolverRuta(ruta: string): Promise<string | null>;
+
+/** Las fotos que la central rechazó y que siguen guardadas en el teléfono. */
+export declare function leerRetenidas(): Promise<AccionRetenida[]>;
+
+/** Devuelve una foto retenida a la cola para reintentarla. `false` si no estaba. */
+export declare function reencolarRetenida(idCliente: string, generacionDeOrigen?: number): Promise<boolean>;
+
+/** Borra una foto retenida: sólo tras la confirmación del patrullero. `false` si no estaba. */
+export declare function descartarRetenida(idCliente: string, generacionDeOrigen?: number): Promise<boolean>;
+
 export declare function vaciarCola(): Promise<ResultadoDeVaciado>;
 
 export declare function configuracionDeReverb(): Promise<ConfiguracionDeReverb | null>;
```

**`resources/app-terreno/cola.ts`**:

```diff
--- a/resources/app-terreno/cola.ts
+++ b/resources/app-terreno/cola.ts
@@ -27,10 +27,10 @@
  * `catch` que lo convierta a texto antes de `sePuedeReintentar()` hace que todo
  * se descarte, y un 429 pasaría por rechazo definitivo.
  */
-import { leerCola, olvidarCola, vaciarCola } from './api.js';
-import type { AccionEnCola, ResultadoDeVaciado } from './api.js';
+import { descartarRetenida, leerCola, leerIdsDeCliente, leerRetenidas, olvidarCola, reencolarRetenida, vaciarCola } from './api.js';
+import type { AccionEnCola, AccionRetenida, ResultadoDeVaciado } from './api.js';
 
-export type { AccionEnCola, ResultadoDeVaciado };
+export type { AccionEnCola, AccionRetenida, ResultadoDeVaciado };
 
 /** Cuántas acciones esperan señal. Es lo que la cabecera del turno muestra. */
 export async function contarPendientes(): Promise<number> {
@@ -76,6 +76,26 @@
     );
 }
 
+/** Qué id le dio la central a cada procedimiento que se abrió en el teléfono. */
+export async function idsDeCliente(): Promise<Record<string, number>> {
+    return leerIdsDeCliente();
+}
+
+/** Las fotos que la central rechazó y que siguen guardadas en el teléfono. */
+export async function retenidas(): Promise<AccionRetenida[]> {
+    return leerRetenidas();
+}
+
+/** Devuelve una foto retenida a la cola para volver a intentarla. */
+export async function reintentarRetenida(idCliente: string, generacion?: number): Promise<boolean> {
+    return reencolarRetenida(idCliente, generacion);
+}
+
+/** Borra una foto retenida. Sólo tras la confirmación explícita del patrullero. */
+export async function borrarRetenida(idCliente: string, generacion?: number): Promise<boolean> {
+    return descartarRetenida(idCliente, generacion);
+}
+
 /** Intenta entregar lo pendiente, en orden, con el contrato de arriba. */
 export async function sincronizar(): Promise<ResultadoDeVaciado> {
     return vaciarCola();
```

**`resources/app-terreno/cola-audio.ts`**:

```diff
--- a/resources/app-terreno/cola-audio.ts
+++ b/resources/app-terreno/cola-audio.ts
@@ -21,7 +21,7 @@
  * está en memoria más de lo que dura una petición.
  */
 import { Preferences } from '@capacitor/preferences';
-import { generacionDeSesion, pedir, sePuedeReintentar } from './api.js';
+import { generacionDeSesion, leerIdsDeCliente, pedir, sePuedeReintentar } from './api.js';
 import { contarPendientes } from './cola.js';
 import { borrarTramoDeAudio, leerTramoDeAudio } from './terreno-nativo.js';
 
@@ -36,6 +36,12 @@
     tipo: TipoDeTramo;
     incidenteId: number | null;
     procedimientoId: number | null;
+    /**
+     * El procedimiento, cuando se grabó sobre uno abierto en el teléfono que la
+     * central todavía no conocía: su id de cliente (UUID). Se cambia por el id
+     * de la central al subir. Ausente en los tramos de un APK anterior.
+     */
+    procedimientoCliente?: string | null;
     /** Sólo para `dictado`: a qué campo va el texto. */
     destino: string | null;
     orden: number;
@@ -61,6 +67,12 @@
     /** Tramos que ya fallaron dos veces por huella: se conservan y se avisa. */
     conHashRechazado: number;
     sesionRevocada: boolean;
+    /**
+     * Tramos que no tienen a dónde ir -ni incidente ni procedimiento con id de
+     * la central-: NO se envían ni se descartan. Se conservan y se avisa.
+     * Ausente en los dobles de las pruebas anteriores: quien lo lea usa `?? 0`.
+     */
+    sinDestino?: number;
     /** Tramos rechazados definitivamente por el servidor (403/404/422 no reintentable). */
     descartes?: Array<{ grabacionId: string; motivo: 'rechazado_por_el_servidor'; estado?: number }>;
     /**
@@ -141,21 +153,49 @@
     });
 }
 
-/** La ruta de la API para un tramo. Vive acá y no en la pantalla. */
-export function rutaDelTramo(tramo: TramoNuevo): string {
+/** El id de la central del procedimiento de un tramo, o null si todavía no lo tiene. */
+function procedimientoDelTramo(tramo: TramoNuevo, ids: Record<string, number>): number | null {
+    if (tramo.procedimientoId !== null) {
+        return tramo.procedimientoId;
+    }
+
+    const delTelefono = tramo.procedimientoCliente ?? null;
+
+    return delTelefono === null ? null : (ids[delTelefono.toLowerCase()] ?? null);
+}
+
+/**
+ * La ruta de la API para un tramo, o `null` si el tramo NO TIENE A DÓNDE IR.
+ *
+ * Antes un tramo sin incidente ni procedimiento salía a `incidentes/null/audio`,
+ * la central contestaba 404 y la cola lo tomaba por un rechazo definitivo: el
+ * audio se borraba. Sin destino no se pide nada; quien llama conserva el tramo.
+ *
+ * `ids` es el mapa de `leerIdsDeCliente()`: resuelve el procedimiento que se
+ * abrió en el teléfono cuando la central ya le dio id.
+ */
+export function rutaDelTramo(tramo: TramoNuevo, ids: Record<string, number> = {}): string | null {
     if (tramo.tipo === 'dictado') {
         return 'dictados';
     }
 
-    if (tramo.procedimientoId !== null) {
-        return `procedimientos/${tramo.procedimientoId}/audio`;
+    const procedimientoId = procedimientoDelTramo(tramo, ids);
+
+    if (procedimientoId !== null) {
+        return `procedimientos/${procedimientoId}/audio`;
+    }
+
+    // Grabado sobre un procedimiento del teléfono que aún no tiene id: se
+    // espera. No se manda al incidente, que no es donde se grabó.
+    if ((tramo.procedimientoCliente ?? null) !== null) {
+        return null;
     }
 
-    return `incidentes/${tramo.incidenteId}/audio`;
+    return tramo.incidenteId === null ? null : `incidentes/${tramo.incidenteId}/audio`;
 }
 
 /** El cuerpo de `POST …/audio` o `POST dictados` (spec §2.3 y §2.5). */
-function cuerpoDelTramo(tramo: TramoEnCola, base64: string): string {
+function cuerpoDelTramo(tramo: TramoEnCola, base64: string, ids: Record<string, number>): string {
     return JSON.stringify({
         grabacion_id: tramo.grabacionId,
         orden: tramo.orden,
@@ -166,7 +206,7 @@
         motivo_interrupcion: tramo.motivoInterrupcion,
         audio: `data:audio/ogg;base64,${base64}`,
         ...(tramo.tipo === 'dictado'
-            ? { destino: tramo.destino, incidente_id: tramo.incidenteId, procedimiento_id: tramo.procedimientoId }
+            ? { destino: tramo.destino, incidente_id: tramo.incidenteId, procedimiento_id: procedimientoDelTramo(tramo, ids) }
             : {}),
     });
 }
@@ -193,6 +233,40 @@
     });
 }
 
+/**
+ * Deja escrito en el índice el id de la central de cada tramo que se grabó
+ * sobre un procedimiento del teléfono y ya lo tiene.
+ *
+ * Lo llama `salir()` ANTES de borrar la cola: el mapa de ids se va con ella, y
+ * un tramo custodiado 24 h que sólo conociera el id de cliente no tendría a
+ * dónde subir cuando vuelva quien grabó.
+ */
+export async function fijarDestinosDeAudio(): Promise<void> {
+    const ids = await leerIdsDeCliente();
+
+    await enExclusiva(async () => {
+        const cola = await leerColaDeAudio();
+        let cambio = false;
+
+        const fijada = cola.map((tramo) => {
+            const delTelefono = tramo.procedimientoCliente ?? null;
+            const id = delTelefono === null ? undefined : ids[delTelefono.toLowerCase()];
+
+            if (tramo.procedimientoId !== null || id === undefined) {
+                return tramo;
+            }
+
+            cambio = true;
+
+            return { ...tramo, procedimientoId: id, procedimientoCliente: null };
+        });
+
+        if (cambio) {
+            await escribirCola(fijada);
+        }
+    });
+}
+
 let vaciadoEnCurso: Promise<ResultadoDeAudio> | null = null;
 
 /**
@@ -216,6 +290,8 @@
     let enviados = 0;
     let descartados = 0;
     let sesionRevocada = false;
+    // Los que no tienen a dónde ir: se cuentan por id para no sumarlos dos veces.
+    const sinDestino = new Set<string>();
     const descartes: Array<{ grabacionId: string; motivo: 'rechazado_por_el_servidor'; estado?: number }> = [];
 
     const contar = async (): Promise<ResultadoDeAudio> => {
@@ -227,6 +303,8 @@
             pendientes: cola.length,
             conHashRechazado: cola.filter((tramo) => tramo.intentos >= INTENTOS_POR_HASH).length,
             sesionRevocada,
+            // Sólo cuando hay alguno: el resto de las pasadas conserva su forma.
+            ...(sinDestino.size > 0 && { sinDestino: cola.filter((tramo) => sinDestino.has(tramo.id)).length }),
             ...(descartes.length > 0 && { descartes }),
             generacion: generacionDeOrigen,
         };
@@ -259,6 +337,20 @@
             continue;
         }
 
+        // SIN DESTINO NO SE ENVÍA NI SE DESCARTA. La cola principal ya está
+        // vacía (se comprobó arriba), así que un procedimiento del teléfono
+        // sin id de la central ya no lo va a tener en esta pasada: el tramo
+        // se conserva, se salta y se avisa.
+        const ids = await leerIdsDeCliente();
+        const ruta = rutaDelTramo(tramo, ids);
+
+        if (ruta === null) {
+            saltados.add(tramo.id);
+            sinDestino.add(tramo.id);
+
+            continue;
+        }
+
         let seQuita = true;
         let seBorra = true;
         let seDetiene = false;
@@ -266,7 +358,7 @@
         try {
             const base64 = await leerTramoDeAudio(tramo.id);
 
-            await pedir(rutaDelTramo(tramo), { method: 'POST', body: cuerpoDelTramo(tramo, base64) });
+            await pedir(ruta, { method: 'POST', body: cuerpoDelTramo(tramo, base64, ids) });
 
             // Si la sesión fue revocada mientras esperábamos, no contar como enviado
             if (generacionDeOrigen !== generacionDeSesion()) {
```

### Paso 3 — verificación (cada comando debe terminar en `exit=0`)

```bash
bash "$S/verificar.sh" evidencia-sin-senal 2 'npx vitest run resources/app-terreno/evidencia-en-cola.test.ts resources/app-terreno/audio-sin-destino.test.ts'
bash "$S/verificar.sh" evidencia-sin-senal 2 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" evidencia-sin-senal 2 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" evidencia-sin-senal 2 'npx tsc --noEmit'
```

- `npx vitest run resources/app-terreno` corre toda la app: `cola.test.ts`, `cola-concurrencia.test.ts`, `cola-audio.test.ts`, `rastro-por-lotes.test.ts`, `turno-panico.test.ts`, `borrado-al-salir.test.ts` y `grabacion.test.ts` tienen que seguir en verde SIN tocarlos.

### Paso 4 — commit

```bash
git add -- resources/app-terreno/evidencia-en-cola.test.ts resources/app-terreno/audio-sin-destino.test.ts
git commit --only -m "fix(app-terreno): la cola resuelve ids de cliente, retiene la foto rechazada y no manda audio sin destino

La evidencia hecha sin señal va a viajar por la cola. Para eso la cola
resuelve la referencia de un procedimiento abierto en el teléfono cuando
la central le da id, deja retenida -en vez de borrar- la foto que la
central rechaza, y la cola de audio conserva el tramo que no tiene a
dónde subir en vez de mandarlo a incidentes/null/audio." -- resources/app-terreno/evidencia-en-cola.test.ts resources/app-terreno/audio-sin-destino.test.ts resources/app-terreno/api.js resources/app-terreno/api.d.ts resources/app-terreno/cola.ts resources/app-terreno/cola-audio.ts
```

### Criterios de aceptación

- Una apertura, un paso y una foto encolados con `@<uuid>` salen en ese orden; el paso y la foto usan el id que devolvió la apertura, y cada uno lleva su `Idempotency-Key`.
- Un fallo de red, un 429 o un 5xx de la apertura dejan TODO en la cola; el reintento sale con la misma clave y el mismo cuerpo.
- Una foto (`conserva: true`) rechazada con 4xx queda en `leerRetenidas()` con su cuerpo, su motivo y su estado; no traba lo que viene detrás; sólo `descartarRetenida()` la borra y `reencolarRetenida()` la devuelve a la cola con la misma clave.
- Una acción sin `conserva` rechazada se descarta como antes, y el resultado no trae la clave `retenidas`.
- Si la apertura se rechaza, sus pasos se descartan con `PROCEDIMIENTO_SIN_REGISTRAR` y su foto queda retenida.
- `olvidarCola()` borra la cola, lo retenido y los ids. Una respuesta que llega después de `invalidarSesion()` no anota nada.
- El pánico sigue saliendo primero y su trato en la cola no cambia.
- Un tramo sin incidente ni procedimiento no genera ninguna petición, no se borra y se cuenta en `sinDestino`; el que viene detrás sube.
- Un tramo con `procedimientoCliente` sube a `procedimientos/<id>/audio` cuando el mapa tiene el id; `fijarDestinosDeAudio()` lo deja escrito en el índice.

## Tarea 3: dos módulos puros: el procedimiento que se dibuja a partir de la cola y la foto sin enviar guardada en el teléfono

### Archivos

- `resources/app-terreno/procedimiento-pendiente.test.ts` (nuevo)
- `resources/app-terreno/foto-por-enviar.test.ts` (nuevo)
- `resources/app-terreno/procedimiento-pendiente.ts` (nuevo)
- `resources/app-terreno/foto-por-enviar.ts` (nuevo)

Esta tarea no modifica ningún archivo existente: nada usa todavía estos módulos (los conecta la Tarea 4).

### Paso 1 — los tests, completos, ANTES del código

Crear `resources/app-terreno/procedimiento-pendiente.test.ts` con este contenido exacto:

```ts
/**
 * @vitest-environment node
 *
 * QUÉ PROCEDIMIENTO SE DIBUJA CUANDO PARTE DE ÉL SIGUE EN EL TELÉFONO.
 *
 * `procedimiento-pendiente.ts` es puro: recibe lo que confirmó la central y lo
 * que espera en la cola, y devuelve lo que hay que mostrar. Como la pantalla se
 * deriva de la cola, vuelve a salir igual tras reiniciar la app.
 */
import { describe, expect, it } from 'vitest';
import type { AccionEnCola } from './api.js';
import {
    accionDeProcedimiento,
    esDeProcedimiento,
    evidenciaEnLaCola,
    procedimientoEnPantalla,
    procedimientoLocal,
    refDeCliente,
    refDelProcedimiento,
    superponerLoPendiente,
    TEXTOS_DE_EVIDENCIA,
    tieneLoPendiente,
    vistaDelTipo,
} from './procedimiento-pendiente';
import type { ProcedimientoEnPantalla } from './procedimiento-pendiente';

const K = '3f6c1b1e-8a52-4a0e-9d57-6b1f0f6f2a11';

const TIPO = {
    id: 3,
    codigo: 'RUIDO',
    nombre: 'Ruidos molestos',
    categoria: null,
    permite_infraccion: true,
    pasos: [
        { id: 7, nombre: 'Identificar al responsable', ayuda: null, obligatorio: true },
        { id: 8, nombre: 'Medir el ruido', ayuda: 'Con el sonómetro', obligatorio: false },
    ],
};

const VISTA = vistaDelTipo(TIPO, '2026-11-17T10:00:00.000Z');

let reloj = 1000;

function entrada(ruta: string, cuerpo: string | null = null, extra: Record<string, unknown> = {}): AccionEnCola {
    return { ruta, cuerpo, encoladoEn: reloj++, id_cliente: crypto.randomUUID(), ...extra };
}

const apertura = (): AccionEnCola => entrada('procedimientos', '{"tipo_id":3,"incidente_id":null}', { id_cliente: K, vista: VISTA });

function delServidor(parche: Partial<ProcedimientoEnPantalla> = {}): ProcedimientoEnPantalla {
    return {
        id: 9,
        folio: 'PRO-0009',
        tipo: 'Ruidos molestos',
        permite_infraccion: true,
        estado: 'en_curso',
        estado_label: 'En curso',
        relato: null,
        direccion: null,
        iniciado_en: '2026-11-17T09:00:00-03:00',
        cerrado_en: null,
        pasos: [
            { id: 7, nombre: 'Identificar al responsable', obligatorio: true, cumplido: false, observacion: null },
            { id: 8, nombre: 'Medir el ruido', obligatorio: false, cumplido: false, observacion: null },
        ],
        derivaciones: [],
        infracciones: 0,
        fotos: 0,
        galeria: [],
        patentes: [],
        ...parche,
    };
}

describe('las rutas de un procedimiento', () => {
    it('reconoce las cuatro acciones, con id de la central o con referencia de cliente', () => {
        expect(accionDeProcedimiento('procedimientos/9/pasos/7')).toEqual({ ref: '9', accion: 'paso', pasoId: 7 });
        expect(accionDeProcedimiento(`procedimientos/@${K}/pasos/7`)).toEqual({ ref: `@${K}`, accion: 'paso', pasoId: 7 });
        expect(accionDeProcedimiento('procedimientos/9/derivar')).toEqual({ ref: '9', accion: 'derivar', pasoId: null });
        expect(accionDeProcedimiento('procedimientos/9/cerrar')).toEqual({ ref: '9', accion: 'cerrar', pasoId: null });
        expect(accionDeProcedimiento('procedimientos/9/fotos')).toEqual({ ref: '9', accion: 'foto', pasoId: null });
    });

    it('no confunde lo que no es: la apertura, una infracción, la miniatura, un incidente', () => {
        for (const ruta of ['procedimientos', 'procedimientos/9/infracciones', 'procedimientos/9/fotos/31', 'incidentes/7/resolver', 'procedimientos/@x/cerrar']) {
            expect(accionDeProcedimiento(ruta)).toBeNull();
        }
    });

    it('esDeProcedimiento incluye la apertura y deja fuera el resto de la cola', () => {
        expect(esDeProcedimiento('procedimientos')).toBe(true);
        expect(esDeProcedimiento(`procedimientos/@${K}/fotos`)).toBe(true);
        expect(esDeProcedimiento('ubicacion')).toBe(false);
        expect(esDeProcedimiento('panico')).toBe(false);
        expect(esDeProcedimiento('incidentes/7/resolver')).toBe(false);
    });

    it('la referencia en la ruta: el id de la central, o @uuid mientras no lo tiene', () => {
        expect(refDeCliente(K)).toBe(`@${K}`);
        expect(refDelProcedimiento(delServidor())).toBe('9');
        expect(refDelProcedimiento({ id: 0, por_enviar: true, id_cliente: K })).toBe(`@${K}`);
    });
});

describe('el procedimiento abierto en el teléfono', () => {
    it('se arma con lo que viaja en la apertura: tipo, pasos sin cumplir y la marca «por enviar»', () => {
        const local = procedimientoLocal(apertura());

        expect(local).toMatchObject({
            tipo: 'Ruidos molestos',
            permite_infraccion: true,
            estado: 'en_curso',
            iniciado_en: '2026-11-17T10:00:00.000Z',
            por_enviar: true,
            id_cliente: K,
            folio: '',
            fotos: 0,
        });
        expect(local?.pasos).toEqual([
            { id: 7, nombre: 'Identificar al responsable', obligatorio: true, cumplido: false, observacion: null },
            { id: 8, nombre: 'Medir el ruido', obligatorio: false, cumplido: false, observacion: null },
        ]);
    });

    it('sin la vista, sin id de cliente o con otra ruta no se puede dibujar: null', () => {
        expect(procedimientoLocal(entrada('procedimientos', '{}', { id_cliente: K }))).toBeNull();
        expect(procedimientoLocal({ ruta: 'procedimientos', cuerpo: '{}', encoladoEn: 1, vista: VISTA } as AccionEnCola)).toBeNull();
        expect(procedimientoLocal(entrada('procedimientos/9/cerrar', '{}', { id_cliente: K, vista: VISTA }))).toBeNull();
        expect(procedimientoLocal(entrada('procedimientos', '{}', { id_cliente: K, vista: { tipo: 3 } }))).toBeNull();
    });

    it('se dibuja con sus pasos, derivaciones y fotos encolados encima', () => {
        const cola = [
            apertura(),
            entrada(`procedimientos/@${K}/pasos/7`, '{"observacion":null}'),
            entrada(`procedimientos/@${K}/derivar`, '{"unidad":"carabineros","motivo":"Riña"}'),
            entrada(`procedimientos/@${K}/fotos`, '{"foto":"data:image/jpeg;base64,X"}'),
        ];

        const enPantalla = procedimientoEnPantalla(null, cola, {});

        expect(enPantalla?.por_enviar).toBe(true);
        expect(enPantalla?.pasos.map((paso) => [paso.id, paso.cumplido, paso.por_enviar ?? false])).toEqual([
            [7, true, true],
            [8, false, false],
        ]);
        expect(enPantalla?.derivaciones).toEqual([{ unidad: 'carabineros', unidad_label: 'Carabineros', motivo: 'Riña', folio_externo: null, por_enviar: true }]);
        expect(enPantalla?.fotos_por_enviar).toBe(1);
    });

    it('con su cierre también encolado ya no se dibuja: acá se dio por cerrado', () => {
        const cola = [apertura(), entrada(`procedimientos/@${K}/cerrar`, '{"relato":"sin novedad"}')];

        expect(procedimientoEnPantalla(null, cola, {})).toBeNull();
    });

    it('gana sobre el de la central: es el último que se abrió', () => {
        expect(procedimientoEnPantalla(delServidor(), [apertura()], {})?.id_cliente).toBe(K);
    });

    it('si su cierre está encolado, vuelve a verse el de la central', () => {
        const cola = [apertura(), entrada(`procedimientos/@${K}/cerrar`, '{}')];

        expect(procedimientoEnPantalla(delServidor(), cola, {})?.id).toBe(9);
    });
});

describe('el procedimiento que la central ya conoce', () => {
    it('sin nada suyo en la cola sale tal cual, sin marcas', () => {
        const enPantalla = procedimientoEnPantalla(delServidor(), [entrada('ubicacion', '{}'), entrada('incidentes/7/resolver', '{}')], {});

        expect(enPantalla).toEqual(delServidor());
        expect(tieneLoPendiente(enPantalla as ProcedimientoEnPantalla)).toBe(false);
    });

    it('un paso encolado se ve cumplido y «por enviar»; el que la central ya confirmó no se toca', () => {
        const base = delServidor({
            pasos: [
                { id: 7, nombre: 'Identificar al responsable', obligatorio: true, cumplido: true, observacion: null },
                { id: 8, nombre: 'Medir el ruido', obligatorio: false, cumplido: false, observacion: null },
            ],
        });

        const enPantalla = superponerLoPendiente(base, [entrada('procedimientos/9/pasos/7', '{}'), entrada('procedimientos/9/pasos/8', '{}')], {});

        expect(enPantalla.pasos[0]).toEqual({ id: 7, nombre: 'Identificar al responsable', obligatorio: true, cumplido: true, observacion: null });
        expect(enPantalla.pasos[1]).toMatchObject({ id: 8, cumplido: true, por_enviar: true });
        expect(tieneLoPendiente(enPantalla)).toBe(true);
    });

    it('lo de OTRO procedimiento no lo marca', () => {
        const enPantalla = superponerLoPendiente(delServidor(), [entrada('procedimientos/10/pasos/7', '{}'), entrada(`procedimientos/@${K}/pasos/7`, '{}')], {});

        expect(enPantalla.pasos.every((paso) => !paso.cumplido)).toBe(true);
    });

    it('reconoce como suyo lo que se encoló con la referencia de cliente, cuando la central ya le dio id', () => {
        const enPantalla = superponerLoPendiente(delServidor({ id: 42 }), [entrada(`procedimientos/@${K}/pasos/8`, '{}')], { [K]: 42 });

        expect(enPantalla.pasos[1]).toMatchObject({ id: 8, cumplido: true, por_enviar: true });
    });

    it('se puede aplicar dos veces: al vaciarse la cola, las marcas se van', () => {
        const marcado = superponerLoPendiente(
            delServidor(),
            [entrada('procedimientos/9/pasos/7', '{}'), entrada('procedimientos/9/derivar', '{"unidad":"samu","motivo":"Lesionado"}'), entrada('procedimientos/9/fotos', '{}')],
            {},
        );

        expect(tieneLoPendiente(marcado)).toBe(true);

        const limpio = superponerLoPendiente(marcado, [], {});

        expect(limpio).toEqual(delServidor());
        expect(tieneLoPendiente(limpio)).toBe(false);
    });

    it('con su cierre en la cola deja de dibujarse', () => {
        expect(procedimientoEnPantalla(delServidor(), [entrada('procedimientos/9/cerrar', '{}')], {})).toBeNull();
    });

    it('sin procedimiento y sin nada en la cola: null', () => {
        expect(procedimientoEnPantalla(null, [], {})).toBeNull();
    });
});

describe('contar lo que no ha salido', () => {
    it('separa las fotos del resto y no cuenta el recorrido del GPS', () => {
        const cola = [
            entrada('ubicacion', '{}'),
            entrada('ubicacion', '{}'),
            apertura(),
            entrada(`procedimientos/@${K}/pasos/7`, '{}'),
            entrada(`procedimientos/@${K}/fotos`, '{}'),
            entrada('incidentes/7/resolver', '{}'),
        ];

        expect(evidenciaEnLaCola(cola)).toEqual({ acciones: 3, fotos: 1 });
        expect(evidenciaEnLaCola([])).toEqual({ acciones: 0, fotos: 0 });
    });

    it('el aviso del cierre dice cuánto se pierde y que el audio no se pierde', () => {
        expect(TEXTOS_DE_EVIDENCIA.cierreConPendientes({ acciones: 2, fotos: 1, tramos: 0 })).toBe(
            'No se pudo enviar todo a la central: 2 acciones y 1 foto sin enviar. Si cierras el turno ahora se borran de este teléfono y no llegan.',
        );
        expect(TEXTOS_DE_EVIDENCIA.cierreConPendientes({ acciones: 0, fotos: 3, tramos: 2 })).toBe(
            'No se pudo enviar todo a la central: 3 fotos sin enviar. Si cierras el turno ahora se borran de este teléfono y no llegan. Los 2 tramos de audio pendientes no se pierden: quedan guardados 24 horas y se envían cuando vuelvas a entrar tú.',
        );
        expect(TEXTOS_DE_EVIDENCIA.cierreConPendientes({ acciones: 1, fotos: 0, tramos: 1 })).toContain('1 acción sin enviar');
    });
});
```

Crear `resources/app-terreno/foto-por-enviar.test.ts` con este contenido exacto:

```ts
/**
 * @vitest-environment node
 *
 * LA FOTO SIN ENVIAR SOBREVIVE A UN REINICIO DE LA APP.
 *
 * Vivía sólo en la memoria del store: si Android mataba la app antes de tocar
 * «Enviar foto», la única copia de esa evidencia desaparecía. Ahora se guarda
 * en el teléfono, y sólo la borran quien la envía, quien la quita y `salir()`.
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

let almacen = new AlmacenDePrueba();

(globalThis as Record<string, unknown>).window = {
    localStorage: almacen,
    addEventListener(): void {},
    removeEventListener(): void {},
};

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { generacionDeSesion, invalidarSesion } = await import('./api.js');
const { CLAVE_FOTO_POR_ENVIAR, guardarFotoPorEnviar, leerFotoPorEnviar, olvidarFotoPorEnviar } = await import('./foto-por-enviar.js');

const FOTO = {
    foto: 'data:image/jpeg;base64,FOTO-DEL-PROCEDIMIENTO',
    capturado_en: '2026-11-17T10:05:00.000Z',
    descripcion: 'Parlante en la vereda',
    latitud: -34.0672,
    longitud: -70.7271,
    ref: '9',
    id_cliente: '22222222-2222-4222-8222-222222222222',
};

beforeEach(() => {
    almacen = new AlmacenDePrueba();
    (globalThis as Record<string, unknown>).window = {
        localStorage: almacen,
        addEventListener(): void {},
        removeEventListener(): void {},
    };
});

describe('la foto por enviar en el teléfono', () => {
    it('lo guardado se vuelve a leer entero, como tras reiniciar la app', async () => {
        expect(await guardarFotoPorEnviar(FOTO)).toBe(true);

        expect(await leerFotoPorEnviar()).toEqual(FOTO);
    });

    it('sin nada guardado devuelve null', async () => {
        expect(await leerFotoPorEnviar()).toBeNull();
    });

    it('guardar otra vez reemplaza: la descripción corregida es la que queda', async () => {
        await guardarFotoPorEnviar(FOTO);
        await guardarFotoPorEnviar({ ...FOTO, descripcion: 'Parlante y amplificador' });

        expect((await leerFotoPorEnviar())?.descripcion).toBe('Parlante y amplificador');
    });

    it('olvidar la borra del teléfono', async () => {
        await guardarFotoPorEnviar(FOTO);
        await olvidarFotoPorEnviar();

        expect(await leerFotoPorEnviar()).toBeNull();
        expect(almacen.getItem(`CapacitorStorage.${CLAVE_FOTO_POR_ENVIAR}`)).toBeNull();
    });

    it('algo guardado que no se entiende vale null, no una excepción', async () => {
        almacen.setItem(`CapacitorStorage.${CLAVE_FOTO_POR_ENVIAR}`, '{no es json');
        expect(await leerFotoPorEnviar()).toBeNull();

        almacen.setItem(`CapacitorStorage.${CLAVE_FOTO_POR_ENVIAR}`, JSON.stringify({ foto: 'data:image/jpeg;base64,X' }));
        expect(await leerFotoPorEnviar()).toBeNull();
    });

    it('con la sesión ya cerrada no escribe: la foto de quien salió no queda para el siguiente', async () => {
        const generacionAnterior = generacionDeSesion();

        invalidarSesion();

        expect(await guardarFotoPorEnviar(FOTO, generacionAnterior)).toBe(false);
        expect(await leerFotoPorEnviar()).toBeNull();
    });
});
```

Registrar el rojo (los módulos no existen):

```bash
bash "$S/verificar.sh" evidencia-sin-senal 3 --rojo 'npx vitest run resources/app-terreno/procedimiento-pendiente.test.ts resources/app-terreno/foto-por-enviar.test.ts'
```

### Paso 2 — el código

- `procedimiento-pendiente.ts` no lee ni escribe nada: recibe la cola y devuelve qué dibujar. Las marcas `por_enviar`, `id_cliente` y `fotos_por_enviar` viven en `ProcedimientoEnPantalla`, NO en `tipos.ts` (lo vigila `ContratoDeTiposDeProcedimientoTest`).
- `foto-por-enviar.ts` guarda UNA foto en `terreno.foto-por-enviar` y comprueba la generación de la sesión antes y después de escribir.

Crear `resources/app-terreno/procedimiento-pendiente.ts` con este contenido exacto:

```ts
/**
 * El procedimiento tal como se ve mientras parte de él sigue en el teléfono.
 *
 * Abrir un procedimiento, cumplir un paso, derivar, cerrar y enviar una foto
 * salían DIRECTO a la central: sin señal sólo mostraban un aviso y lo hecho se
 * perdía (producción, 17-nov-2026). Ahora van por la cola de `api.js`, y este
 * módulo responde UNA pregunta: con lo que la central ya confirmó y lo que
 * todavía espera en la cola, ¿qué procedimiento hay que dibujar?
 *
 * Es puro a propósito: no lee ni escribe nada. La cola es la única fuente de
 * verdad de lo pendiente, así que la pantalla se DERIVA de ella y vuelve a
 * salir igual tras reiniciar la app, sin un segundo almacén que se desincronice.
 *
 * Lo que marca «por enviar» nunca viaja al servidor ni viene de él: por eso
 * estos campos viven acá y no en `tipos.ts`, que `ContratoDeTiposDeProcedimientoTest`
 * compara clave por clave contra la respuesta de la API.
 */
import type { AccionEnCola } from './api.js';
import type { DerivacionDeProcedimiento, PasoDeProcedimiento, Procedimiento, TipoDeProcedimiento } from './tipos.js';
import { UNIDADES_DE_DERIVACION } from './ui/unidades';

/** La ruta que abre un procedimiento. */
export const RUTA_DE_APERTURA = 'procedimientos';

export interface PasoEnPantalla extends PasoDeProcedimiento {
    /** Cumplido en el teléfono y todavía sin llegar a la central. */
    por_enviar?: boolean;
}

export interface DerivacionEnPantalla extends DerivacionDeProcedimiento {
    /** Derivado en el teléfono y todavía sin llegar a la central. */
    por_enviar?: boolean;
}

export interface ProcedimientoEnPantalla extends Omit<Procedimiento, 'pasos' | 'derivaciones'> {
    pasos: PasoEnPantalla[];
    derivaciones: DerivacionEnPantalla[];
    /** Abierto en el teléfono: la central todavía no le dio id ni folio. */
    por_enviar?: boolean;
    /** El identificador que le dio el teléfono mientras no tiene el de la central (UUID). */
    id_cliente?: string;
    /** Cuántas fotos de este procedimiento esperan en la cola. */
    fotos_por_enviar?: number;
}

/**
 * Lo que el teléfono sabe del tipo al abrir el procedimiento. Viaja en la
 * entrada de la cola (`vista`) para poder redibujarlo tras reiniciar la app,
 * cuando el catálogo ya no está en memoria. Son datos del catálogo, no de
 * ninguna persona.
 */
export interface VistaDelProcedimiento {
    tipo: string;
    permite_infraccion: boolean;
    pasos: { id: number; nombre: string | null; obligatorio: boolean }[];
    iniciado_en: string;
}

/** La vista de un tipo del catálogo, con la hora en que se abrió en el teléfono. */
export function vistaDelTipo(tipo: TipoDeProcedimiento, iniciadoEn: string): VistaDelProcedimiento {
    return {
        tipo: tipo.nombre,
        permite_infraccion: tipo.permite_infraccion,
        pasos: tipo.pasos.map((paso) => ({ id: paso.id, nombre: paso.nombre, obligatorio: paso.obligatorio })),
        iniciado_en: iniciadoEn,
    };
}

function esVista(valor: unknown): valor is VistaDelProcedimiento {
    if (valor === null || typeof valor !== 'object') {
        return false;
    }

    const vista = valor as Record<string, unknown>;

    return (
        typeof vista.tipo === 'string' &&
        typeof vista.permite_infraccion === 'boolean' &&
        typeof vista.iniciado_en === 'string' &&
        Array.isArray(vista.pasos) &&
        vista.pasos.every((paso) => paso !== null && typeof paso === 'object' && typeof (paso as { id?: unknown }).id === 'number')
    );
}

/** Cómo se nombra en una ruta un procedimiento que sólo existe en el teléfono. */
export function refDeCliente(idCliente: string): string {
    return `@${idCliente}`;
}

/** Lo que va en la ruta: el id de la central, o `@<uuid>` mientras no lo tiene. */
export function refDelProcedimiento(procedimiento: Pick<ProcedimientoEnPantalla, 'id' | 'por_enviar' | 'id_cliente'>): string {
    return procedimiento.por_enviar === true && procedimiento.id_cliente !== undefined
        ? refDeCliente(procedimiento.id_cliente)
        : String(procedimiento.id);
}

export interface AccionDeProcedimiento {
    /** El id de la central (`'9'`) o la referencia de cliente (`'@<uuid>'`). */
    ref: string;
    accion: 'paso' | 'derivar' | 'cerrar' | 'foto';
    pasoId: number | null;
}

const RUTA_DE_ACCION = /^procedimientos\/(@[0-9a-fA-F-]{36}|\d+)\/(?:pasos\/(\d+)|(derivar|cerrar|fotos))$/;

/** Qué acción de procedimiento es una ruta de la cola, o null si no es ninguna de las cuatro. */
export function accionDeProcedimiento(ruta: string): AccionDeProcedimiento | null {
    const partes = RUTA_DE_ACCION.exec(ruta);

    if (partes === null) {
        return null;
    }

    if (partes[2] !== undefined) {
        return { ref: partes[1], accion: 'paso', pasoId: Number(partes[2]) };
    }

    return { ref: partes[1], accion: partes[3] === 'fotos' ? 'foto' : (partes[3] as 'derivar' | 'cerrar'), pasoId: null };
}

/** Si una entrada de la cola es evidencia de un procedimiento (su apertura o algo hecho en él). */
export function esDeProcedimiento(ruta: string): boolean {
    return ruta === RUTA_DE_APERTURA || accionDeProcedimiento(ruta) !== null;
}

/** Si `ref` nombra a este procedimiento, por su id de la central o por el que le dio el teléfono. */
function esSuRef(ref: string, procedimiento: ProcedimientoEnPantalla, ids: Record<string, number>): boolean {
    if (!ref.startsWith('@')) {
        return procedimiento.por_enviar !== true && ref === String(procedimiento.id);
    }

    const idCliente = ref.slice(1).toLowerCase();

    if (procedimiento.por_enviar === true) {
        return procedimiento.id_cliente?.toLowerCase() === idCliente;
    }

    return ids[idCliente] === procedimiento.id;
}

/** El procedimiento que una apertura encolada va a crear, tal como se puede dibujar antes de que exista. */
export function procedimientoLocal(apertura: AccionEnCola & { vista?: unknown }): ProcedimientoEnPantalla | null {
    if (apertura.ruta !== RUTA_DE_APERTURA || apertura.id_cliente === undefined || !esVista(apertura.vista)) {
        return null;
    }

    return {
        // Todavía no existe en la central: ni id ni folio. Nada lo usa en una
        // ruta, que sale de `refDelProcedimiento()`.
        id: 0,
        folio: '',
        tipo: apertura.vista.tipo,
        permite_infraccion: apertura.vista.permite_infraccion,
        estado: 'en_curso',
        estado_label: 'En curso',
        relato: null,
        direccion: null,
        iniciado_en: apertura.vista.iniciado_en,
        cerrado_en: null,
        pasos: apertura.vista.pasos.map((paso) => ({
            id: paso.id,
            nombre: paso.nombre,
            obligatorio: paso.obligatorio,
            cumplido: false,
            observacion: null,
        })),
        derivaciones: [],
        infracciones: 0,
        fotos: 0,
        galeria: [],
        patentes: [],
        por_enviar: true,
        id_cliente: apertura.id_cliente,
    };
}

function etiquetaDeLaUnidad(unidad: string): string {
    return UNIDADES_DE_DERIVACION.find((candidata) => candidata.valor === unidad)?.etiqueta ?? unidad;
}

function derivacionEncolada(cuerpo: string | null | undefined): DerivacionEnPantalla | null {
    try {
        const datos = JSON.parse(cuerpo ?? '') as { unidad?: unknown; motivo?: unknown };

        if (typeof datos.unidad !== 'string') {
            return null;
        }

        return {
            unidad: datos.unidad,
            unidad_label: etiquetaDeLaUnidad(datos.unidad),
            motivo: typeof datos.motivo === 'string' ? datos.motivo : '',
            folio_externo: null,
            por_enviar: true,
        };
    } catch {
        return null;
    }
}

/** Las acciones de la cola que son de este procedimiento, en su orden. */
function susAcciones(
    procedimiento: ProcedimientoEnPantalla,
    cola: AccionEnCola[],
    ids: Record<string, number>,
): { entrada: AccionEnCola; accion: AccionDeProcedimiento }[] {
    const suyas: { entrada: AccionEnCola; accion: AccionDeProcedimiento }[] = [];

    for (const entrada of cola) {
        const accion = accionDeProcedimiento(entrada.ruta);

        if (accion !== null && esSuRef(accion.ref, procedimiento, ids)) {
            suyas.push({ entrada, accion });
        }
    }

    return suyas;
}

/**
 * El procedimiento con lo que espera en la cola dibujado encima: pasos
 * cumplidos «por enviar», derivaciones «por enviar» y cuántas fotos esperan.
 *
 * Se puede aplicar las veces que haga falta: primero quita las marcas que
 * hubiera y después las vuelve a poner con lo que la cola diga AHORA.
 */
export function superponerLoPendiente(
    procedimiento: ProcedimientoEnPantalla,
    cola: AccionEnCola[],
    ids: Record<string, number>,
): ProcedimientoEnPantalla {
    const suyas = susAcciones(procedimiento, cola, ids);
    const pasosEnCola = new Set(suyas.filter(({ accion }) => accion.accion === 'paso').map(({ accion }) => accion.pasoId));

    const pasos = procedimiento.pasos.map((paso): PasoEnPantalla => {
        const confirmado = paso.cumplido && paso.por_enviar !== true;
        const { por_enviar: _marca, ...limpio } = paso;

        if (confirmado || !pasosEnCola.has(paso.id)) {
            return { ...limpio, cumplido: confirmado };
        }

        return { ...limpio, cumplido: true, por_enviar: true };
    });

    const derivaciones: DerivacionEnPantalla[] = [
        ...procedimiento.derivaciones.filter((derivacion) => derivacion.por_enviar !== true),
        ...suyas
            .filter(({ accion }) => accion.accion === 'derivar')
            .map(({ entrada }) => derivacionEncolada(entrada.cuerpo))
            .filter((derivacion): derivacion is DerivacionEnPantalla => derivacion !== null),
    ];

    const { fotos_por_enviar: _fotos, ...resto } = procedimiento;
    const fotosEnCola = suyas.filter(({ accion }) => accion.accion === 'foto').length;

    return { ...resto, pasos, derivaciones, ...(fotosEnCola > 0 ? { fotos_por_enviar: fotosEnCola } : {}) };
}

/** Si en pantalla hay algo de este procedimiento que la central todavía no confirmó. */
export function tieneLoPendiente(procedimiento: ProcedimientoEnPantalla): boolean {
    return (
        procedimiento.por_enviar === true ||
        (procedimiento.fotos_por_enviar ?? 0) > 0 ||
        procedimiento.pasos.some((paso) => paso.por_enviar === true) ||
        procedimiento.derivaciones.some((derivacion) => derivacion.por_enviar === true)
    );
}

/**
 * EL PROCEDIMIENTO QUE HAY QUE DIBUJAR, o null.
 *
 * 1. El último que se abrió en el teléfono y cuya apertura sigue en la cola,
 *    salvo que su cierre también esté encolado (ya se dio por cerrado acá).
 * 2. Si no, el que confirmó la central (`delServidor`), salvo que su cierre
 *    esté en la cola.
 *
 * En los dos casos, con lo pendiente dibujado encima.
 */
export function procedimientoEnPantalla(
    delServidor: ProcedimientoEnPantalla | null,
    cola: AccionEnCola[],
    ids: Record<string, number>,
): ProcedimientoEnPantalla | null {
    const cerradoAca = (procedimiento: ProcedimientoEnPantalla): boolean =>
        susAcciones(procedimiento, cola, ids).some(({ accion }) => accion.accion === 'cerrar');

    for (let indice = cola.length - 1; indice >= 0; indice--) {
        const local = procedimientoLocal(cola[indice]);

        if (local !== null && !cerradoAca(local)) {
            return superponerLoPendiente(local, cola, ids);
        }
    }

    if (delServidor === null || delServidor.por_enviar === true || cerradoAca(delServidor)) {
        return null;
    }

    return superponerLoPendiente(delServidor, cola, ids);
}

/** Lo que hay en la cola que no es rastro del GPS, separado en fotos y el resto. */
export function evidenciaEnLaCola(cola: AccionEnCola[]): { acciones: number; fotos: number } {
    let acciones = 0;
    let fotos = 0;

    for (const entrada of cola) {
        if (entrada.ruta === 'ubicacion') {
            continue;
        }

        if (accionDeProcedimiento(entrada.ruta)?.accion === 'foto') {
            fotos++;
        } else {
            acciones++;
        }
    }

    return { acciones, fotos };
}

/** Lo que «Cerrar turno» encontró sin enviar. */
export interface PendientesAlCerrar {
    /** Acciones que esperan en la cola (sin el recorrido del GPS ni las fotos). */
    acciones: number;
    /** Fotos: en la cola, retenidas, o tomadas y sin enviar. */
    fotos: number;
    /** Tramos de audio: NO se pierden, quedan custodiados 24 h. */
    tramos: number;
}

/**
 * Lo que se le dice al patrullero sobre la evidencia que no pudo salir. Vive en
 * un solo sitio para que la pantalla y las pruebas lean la misma frase.
 */
export const TEXTOS_DE_EVIDENCIA = {
    grabarSinDestino: 'Para grabar, primero acepta un incidente o registra un procedimiento.',
    audioSinDestino: (n: number): string =>
        n === 1
            ? '1 tramo de audio no tiene incidente ni procedimiento al que enviarse: se conserva en el teléfono. Avisa a la central.'
            : `${n} tramos de audio no tienen incidente ni procedimiento al que enviarse: se conservan en el teléfono. Avisa a la central.`,
    fotoRetenida: (n: number): string =>
        n === 1
            ? 'La foto quedó guardada en el teléfono: reinténtala o descártala más abajo, en «Foto que la central rechazó».'
            : `Las ${n} fotos quedaron guardadas en el teléfono: reinténtalas o descártalas más abajo, en «Fotos que la central rechazó».`,
    fotoReintentada: 'La foto volvió a la cola: se envía sola.',
    fotoDescartada: 'Foto descartada: se borró de este teléfono.',
    cierreConPendientes: (pendientes: PendientesAlCerrar): string => {
        const partes = [
            pendientes.acciones === 1 ? '1 acción' : pendientes.acciones > 1 ? `${pendientes.acciones} acciones` : '',
            pendientes.fotos === 1 ? '1 foto' : pendientes.fotos > 1 ? `${pendientes.fotos} fotos` : '',
        ].filter((parte) => parte !== '');

        const audio =
            pendientes.tramos === 0
                ? ''
                : pendientes.tramos === 1
                  ? ' El tramo de audio pendiente no se pierde: queda guardado 24 horas y se envía cuando vuelvas a entrar tú.'
                  : ` Los ${pendientes.tramos} tramos de audio pendientes no se pierden: quedan guardados 24 horas y se envían cuando vuelvas a entrar tú.`;

        return `No se pudo enviar todo a la central: ${partes.join(' y ')} sin enviar. Si cierras el turno ahora se borran de este teléfono y no llegan.${audio}`;
    },
} as const;
```

Crear `resources/app-terreno/foto-por-enviar.ts` con este contenido exacto:

```ts
/**
 * La foto del procedimiento tomada y TODAVÍA SIN ENVIAR, guardada en el teléfono.
 *
 * Vivía sólo en la memoria del store (`fotoPorEnviar`): si Android mataba la
 * app, o el teléfono se reiniciaba antes de tocar «Enviar foto», la única copia
 * de esa evidencia desaparecía sin que nadie lo notara (producción,
 * 17-nov-2026). Ahora se escribe acá al tomarla y se vuelve a leer al arrancar.
 *
 * DÓNDE: en `@capacitor/preferences`, el mismo almacén privado de la app donde
 * la cola (`terreno.cola`) ya guarda la foto de cierre de un incidente en
 * base64. Los tramos de audio viven cifrados en el plugin nativo, pero ese
 * almacén es sólo de audio y ampliarlo es otro trabajo.
 *
 * QUIÉN LA BORRA: quien la envía, quien la quita a mano y `salir()`. Nadie más:
 * es un dato personal de un tercero (Ley 21.719) y no puede quedar para el
 * patrullero siguiente, pero tampoco borrarse sola.
 *
 * Lleva `ref`: a qué procedimiento pertenece (su id de la central, o `@<uuid>`
 * si se abrió en el teléfono). La foto se envía a ESE procedimiento aunque al
 * reabrir la app haya otro en pantalla.
 */
import { Preferences } from '@capacitor/preferences';
import { generacionDeSesion } from './api.js';

export const CLAVE_FOTO_POR_ENVIAR = 'terreno.foto-por-enviar';

export interface FotoGuardada {
    /** La imagen como data URI, tal como la devuelve la cámara. */
    foto: string;
    /** La hora de la toma, ISO-8601. */
    capturado_en: string;
    descripcion: string;
    latitud: number | null;
    longitud: number | null;
    /** A qué procedimiento pertenece: `'9'` o `'@<uuid>'`. */
    ref: string;
    /** La clave con que se envía: la misma en cada intento, para que la central no la guarde dos veces. */
    id_cliente: string;
}

/**
 * Guarda la foto. `false` sin excepción si `salir()` ya corrió: la foto es de
 * quien se bajó del móvil y no se escribe en el teléfono del siguiente.
 */
export async function guardarFotoPorEnviar(foto: FotoGuardada, generacionDeOrigen = generacionDeSesion()): Promise<boolean> {
    if (generacionDeOrigen !== generacionDeSesion()) {
        return false;
    }

    await Preferences.set({ key: CLAVE_FOTO_POR_ENVIAR, value: JSON.stringify(foto) });

    // `salir()` pudo correr mientras se escribía: lo recién escrito se retira.
    if (generacionDeOrigen !== generacionDeSesion()) {
        await Preferences.remove({ key: CLAVE_FOTO_POR_ENVIAR });

        return false;
    }

    return true;
}

function esFotoGuardada(valor: unknown): valor is FotoGuardada {
    if (valor === null || typeof valor !== 'object') {
        return false;
    }

    const foto = valor as Record<string, unknown>;

    return (
        typeof foto.foto === 'string' &&
        typeof foto.capturado_en === 'string' &&
        typeof foto.descripcion === 'string' &&
        typeof foto.ref === 'string' &&
        typeof foto.id_cliente === 'string' &&
        (foto.latitud === null || typeof foto.latitud === 'number') &&
        (foto.longitud === null || typeof foto.longitud === 'number')
    );
}

/** La foto guardada, o null si no hay ninguna o lo guardado no se entiende. */
export async function leerFotoPorEnviar(): Promise<FotoGuardada | null> {
    const { value } = await Preferences.get({ key: CLAVE_FOTO_POR_ENVIAR });

    if (value === null || value === undefined) {
        return null;
    }

    try {
        const foto: unknown = JSON.parse(value);

        return esFotoGuardada(foto) ? foto : null;
    } catch {
        return null;
    }
}

/** Borra la foto guardada: ya se envió, el patrullero la quitó, o `salir()`. */
export async function olvidarFotoPorEnviar(): Promise<void> {
    await Preferences.remove({ key: CLAVE_FOTO_POR_ENVIAR });
}
```

### Paso 3 — verificación (cada comando debe terminar en `exit=0`)

```bash
bash "$S/verificar.sh" evidencia-sin-senal 3 'npx vitest run resources/app-terreno/procedimiento-pendiente.test.ts resources/app-terreno/foto-por-enviar.test.ts'
bash "$S/verificar.sh" evidencia-sin-senal 3 'npx tsc --noEmit'
bash "$S/verificar.sh" evidencia-sin-senal 3 'test -z "$(git status --porcelain -- resources/app-terreno/tipos.ts)"'
```

- El último comando comprueba que `tipos.ts` no se tocó.

### Paso 4 — commit

```bash
git add -- resources/app-terreno/procedimiento-pendiente.test.ts resources/app-terreno/foto-por-enviar.test.ts resources/app-terreno/procedimiento-pendiente.ts resources/app-terreno/foto-por-enviar.ts
git commit --only -m "feat(app-terreno): deriva de la cola el procedimiento pendiente y guarda la foto sin enviar

Dos módulos sin dependencias de la pantalla: uno arma el procedimiento a
dibujar con lo que confirmó la central y lo que espera en la cola, así
vuelve a salir igual tras reiniciar la app; el otro guarda en el teléfono
la foto tomada y sin enviar, que vivía sólo en memoria." -- resources/app-terreno/procedimiento-pendiente.test.ts resources/app-terreno/foto-por-enviar.test.ts resources/app-terreno/procedimiento-pendiente.ts resources/app-terreno/foto-por-enviar.ts
```

### Criterios de aceptación

- `accionDeProcedimiento()` reconoce paso, derivar, cerrar y foto, con id de la central o con `@<uuid>`, y nada más.
- `procedimientoLocal()` arma el procedimiento de una apertura encolada con su `vista`; sin `vista` o sin `id_cliente` devuelve `null`.
- `superponerLoPendiente()` marca los pasos, derivaciones y fotos encolados y es idempotente: con la cola vacía devuelve el procedimiento sin marcas.
- `procedimientoEnPantalla()` prefiere el abierto en el teléfono; un procedimiento con su cierre encolado no se dibuja.
- `evidenciaEnLaCola()` separa fotos del resto y no cuenta `ubicacion`.
- `guardarFotoPorEnviar()` y `leerFotoPorEnviar()` hacen ida y vuelta; con la sesión cerrada no se escribe; lo ilegible vale `null`.
- `resources/app-terreno/tipos.ts` queda intacto.

## Tarea 4: el store manda la evidencia por la cola, guarda la foto, fija el destino del audio y pregunta antes de cerrar el turno

### Archivos

- `resources/app-terreno/turno-evidencia-sin-senal.test.ts` (nuevo)
- `resources/app-terreno/turno.ts`
- `resources/app-terreno/infraccion.ts`
- `resources/app-terreno/turno-usado.fixture.ts` (edición permitida 1)
- `resources/app-terreno/borrado-al-salir.test.ts` (edición permitida 2)
- `resources/app-terreno/escritura-tras-salir.test.ts` (edición permitida 3)

### Paso 1 — el test, completo, ANTES del código

Crear `resources/app-terreno/turno-evidencia-sin-senal.test.ts` con este contenido exacto:

```ts
/**
 * @vitest-environment node
 *
 * LA EVIDENCIA DEL PROCEDIMIENTO NO SE PIERDE SIN SEÑAL.
 *
 * Producción, 17-nov-2026: abrir un procedimiento, cumplir un paso, derivar,
 * cerrar y enviar una foto salían directo con `pedir()`. Si fallaban por red o
 * por un 429, la app mostraba un aviso y lo hecho desaparecía. La foto sin
 * enviar vivía sólo en memoria. Un tramo de audio sin destino se descartaba
 * con un 404. Y cerrar el turno borraba la cola sin preguntar.
 *
 * Acá se mide el store entero (`turno.ts`) contra `api.js`, `cola.ts`,
 * `cola-audio.ts`, `procedimiento-pendiente.ts` y `foto-por-enviar.ts` de
 * verdad, sobre un almacén en memoria. Lo único falso es `fetch` -un servidor
 * que recuerda lo que creó, para poder contar duplicados- y el plugin nativo.
 */
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';

const plugin = vi.hoisted(() => ({
    llamadas: [] as string[],
}));

vi.mock('./terreno-nativo.js', () => ({
    esNativo: () => true,
    detenerGpsDeFondo: async (): Promise<void> => {},
    avisarIncidente: async (): Promise<void> => {},
    cancelarAvisosDe: async (): Promise<void> => {},
    vibrarToque: async (): Promise<void> => {},
    iniciarGpsDeFondo: async (): Promise<void> => {},
    permisoDeUbicacionDeFondo: async () => 'concedido',
    pedirUbicacionDeFondo: async () => 'concedido',
    abrirAjustesDeLaApp: async (): Promise<void> => {},
    permisoDeAvisos: async () => 'concedido',
    pedirPermisoDeAvisos: async (): Promise<void> => {},
    vibrarAviso: async (): Promise<void> => {},
    tomarFoto: async () => 'data:image/jpeg;base64,FOTO-NUEVA',
    hayRed: async () => true,
    sincronizarCuandoSePueda: (): void => {},
    alVolverAlPrimerPlano: (): void => {},
    soporteDeGrabacion: async () => 'soportado',
    permisoDeMicrofono: async () => 'concedido',
    pedirPermisoDeMicrofono: async () => 'concedido',
    iniciarGrabacion: async (): Promise<{ grabacionId: string }> => {
        plugin.llamadas.push('iniciar');

        return { grabacionId: '01J8Q2Z3K4M5N6P7R8S9T0V1W2' };
    },
    detenerGrabacion: async (): Promise<{ tramos: number }> => {
        plugin.llamadas.push('detener');

        return { tramos: 1 };
    },
    estadoDeGrabacion: async () => ({ grabando: false, grabacionId: null, msTranscurridos: 0, tramosPendientes: 0, soportado: true }),
    leerTramoDeAudio: async () => 'T3JnUw==',
    borrarTramoDeAudio: async (id: string): Promise<void> => {
        plugin.llamadas.push(`borrarTramo:${id}`);
    },
    borrarTodoElAudio: async (): Promise<void> => {
        plugin.llamadas.push('borrarTodo');
    },
    dictar: async () => ({}),
    detenerDictado: async (): Promise<void> => {},
    alTramoListo: (): void => {},
    alGrabacionInterrumpida: (): void => {},
    alAvisoDeTope: (): void => {},
}));

vi.mock('./tiempo-real.js', () => ({
    conectar: async () => null,
    escucharTurno: (): void => {},
    dejarTurno: (): void => {},
    estadoDeConexion: () => 'desconectado',
    alReconectar: () => (): void => {},
    escucharPatrullero: (): boolean => true,
    dejarPatrullero: (): void => {},
    reintentosDeConexion: () => ({ intentos: 0, tope: 8, agotado: false }),
    alCambiarConexion: () => (): void => {},
}));

vi.mock('@capacitor/app', () => ({
    App: { addListener: () => ({ remove: (): void => {} }) },
}));

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.get(clave) ?? null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }

    /** Todo lo guardado, de corrido: para afirmar que NO queda una imagen. */
    volcado(): string {
        return [...this.#datos.entries()].map(([clave, valor]) => `${clave}=${valor}`).join('\n');
    }
}

let almacen = new AlmacenDePrueba();

(globalThis as Record<string, unknown>).window = {
    localStorage: almacen,
    addEventListener(): void {},
    removeEventListener(): void {},
};

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { guardarServidor, guardarToken, leerCola, leerRetenidas, olvidarEsperas, token } = await import('./api.js');
const { sincronizar } = await import('./cola.js');
const { leerColaDeAudio, sincronizarAudio } = await import('./cola-audio.js');
const { leerFotoPorEnviar } = await import('./foto-por-enviar.js');
const { accionesDelTurno, escribir, leerEstado, restablecerParaPruebas, TEXTOS_DE_EVIDENCIA } = await import('./turno.js');

const TIPO = {
    id: 3,
    codigo: 'RUIDO',
    nombre: 'Ruidos molestos',
    categoria: null,
    permite_infraccion: false,
    pasos: [
        { id: 7, nombre: 'Identificar al responsable', ayuda: null, obligatorio: true },
        { id: 8, nombre: 'Medir el ruido', ayuda: null, obligatorio: false },
    ],
};

interface ProcedimientoDelServidor {
    id: number;
    folio: string;
    tipo: string;
    permite_infraccion: boolean;
    estado: string;
    estado_label: string;
    relato: string | null;
    direccion: null;
    iniciado_en: string;
    cerrado_en: string | null;
    pasos: { id: number; nombre: string; obligatorio: boolean; cumplido: boolean; observacion: null }[];
    derivaciones: { unidad: string; unidad_label: string; motivo: string; folio_externo: null }[];
    infracciones: number;
    fotos: number;
    galeria: { id: number; descripcion: string | null; capturado_en: string | null }[];
    patentes: never[];
}

function procedimientoNuevo(id: number): ProcedimientoDelServidor {
    return {
        id,
        folio: `PRO-${String(id).padStart(4, '0')}`,
        tipo: 'Ruidos molestos',
        permite_infraccion: false,
        estado: 'en_curso',
        estado_label: 'En curso',
        relato: null,
        direccion: null,
        iniciado_en: '2026-11-17T10:00:00-03:00',
        cerrado_en: null,
        pasos: TIPO.pasos.map((paso) => ({ id: paso.id, nombre: paso.nombre, obligatorio: paso.obligatorio, cumplido: false, observacion: null })),
        derivaciones: [],
        infracciones: 0,
        fotos: 0,
        galeria: [],
        patentes: [],
    };
}

interface Pedido {
    ruta: string;
    metodo: string;
    clave: string | null;
    cuerpo: string | null;
}

/**
 * LA CENTRAL DE MENTIRA. Recuerda lo que creó y respeta `Idempotency-Key` como
 * `AccionIdempotente`: la misma clave en la misma ruta devuelve la primera
 * respuesta sin volver a ejecutar. Así se pueden CONTAR los duplicados.
 */
const central = {
    pedidos: [] as Pedido[],
    /** Sin señal: `fetch` lanza como lanza el navegador. */
    sinSenal: false,
    /** Las rutas que contestan 429 (por ejemplo, el cupo de acciones agotado). */
    ocupada: (_ruta: string): boolean => false,
    /** Rechazos definitivos por ruta: `{ 'procedimientos/42/fotos': 'La foto…' }` → 422. */
    rechazos: {} as Record<string, string>,
    /** La central procesa estas rutas, pero la respuesta se pierde UNA vez (antena que corta). */
    pierdeLaRespuestaDe: new Set<string>(),
    procedimientos: new Map<number, ProcedimientoDelServidor>(),
    creados: 0,
    fotosGuardadas: 0,
    turnoCerrado: false,
    respondidas: new Map<string, { status: number; cuerpo: unknown }>(),
    siguienteId: 42,

    reiniciar(): void {
        this.pedidos = [];
        this.sinSenal = false;
        this.ocupada = () => false;
        this.rechazos = {};
        this.pierdeLaRespuestaDe = new Set();
        this.procedimientos = new Map();
        this.creados = 0;
        this.fotosGuardadas = 0;
        this.turnoCerrado = false;
        this.respondidas = new Map();
        this.siguienteId = 42;
    },

    abierto(): ProcedimientoDelServidor | null {
        return [...this.procedimientos.values()].filter((procedimiento) => procedimiento.estado === 'en_curso').at(-1) ?? null;
    },

    ejecutar(ruta: string, metodo: string, cuerpo: string | null): { status: number; cuerpo: unknown } {
        if (metodo === 'GET') {
            if (ruta === 'procedimientos/en-curso') {
                return { status: 200, cuerpo: { procedimiento: this.abierto() } };
            }

            return { status: 200, cuerpo: ruta === 'turno' ? { patrulla: null } : {} };
        }

        if (this.rechazos[ruta] !== undefined) {
            return { status: 422, cuerpo: { message: this.rechazos[ruta] } };
        }

        if (ruta === 'turno/cerrar') {
            this.turnoCerrado = true;

            return { status: 200, cuerpo: {} };
        }

        if (ruta === 'procedimientos') {
            const nuevo = procedimientoNuevo(this.siguienteId++);

            this.procedimientos.set(nuevo.id, nuevo);
            this.creados++;

            return { status: 201, cuerpo: { procedimiento: structuredClone(nuevo) } };
        }

        const partes = /^procedimientos\/(\d+)\/(?:pasos\/(\d+)|(derivar|cerrar|fotos|audio))$/.exec(ruta);

        if (partes === null) {
            return { status: 200, cuerpo: {} };
        }

        const procedimiento = this.procedimientos.get(Number(partes[1]));

        if (procedimiento === undefined) {
            return { status: 404, cuerpo: { message: 'Not Found' } };
        }

        if (partes[3] === 'audio') {
            return { status: 201, cuerpo: {} };
        }

        if (procedimiento.estado !== 'en_curso') {
            return { status: 422, cuerpo: { message: 'El procedimiento ya está cerrado.' } };
        }

        if (partes[2] !== undefined) {
            const paso = procedimiento.pasos.find((candidato) => candidato.id === Number(partes[2]));

            if (paso !== undefined) {
                paso.cumplido = true;
            }
        } else if (partes[3] === 'derivar') {
            const datos = JSON.parse(cuerpo ?? '{}') as { unidad: string; motivo: string };

            procedimiento.derivaciones.push({ unidad: datos.unidad, unidad_label: 'Carabineros', motivo: datos.motivo, folio_externo: null });
        } else if (partes[3] === 'fotos') {
            const datos = JSON.parse(cuerpo ?? '{}') as { descripcion: string | null; capturado_en: string | null };

            this.fotosGuardadas++;
            procedimiento.fotos++;
            procedimiento.galeria.push({ id: 30 + procedimiento.fotos, descripcion: datos.descripcion, capturado_en: datos.capturado_en });
        } else {
            procedimiento.estado = 'cerrado';
            procedimiento.estado_label = 'Cerrado';
            procedimiento.cerrado_en = '2026-11-17T11:00:00-03:00';
        }

        return { status: partes[3] === 'cerrar' || partes[2] !== undefined ? 200 : 201, cuerpo: { procedimiento: structuredClone(procedimiento) } };
    },
};

(globalThis as Record<string, unknown>).fetch = async (url: string, opciones: RequestInit = {}) => {
    const ruta = String(url).replace(/^.*\/api\/patrullero\//, '');
    const metodo = opciones.method ?? 'GET';
    const cabeceras = (opciones.headers ?? {}) as Record<string, string>;
    const clave = cabeceras['Idempotency-Key'] ?? null;

    central.pedidos.push({ ruta, metodo, clave, cuerpo: (opciones.body as string | undefined) ?? null });

    if (central.sinSenal) {
        throw new TypeError('Failed to fetch');
    }

    if (metodo !== 'GET' && central.ocupada(ruta)) {
        return { ok: false, status: 429, headers: { get: (): string => '1' }, json: async () => ({ message: 'Too Many Attempts.' }) };
    }

    const guardada = clave === null ? undefined : central.respondidas.get(`${metodo} ${ruta} ${clave}`);
    const respuesta = guardada ?? central.ejecutar(ruta, metodo, (opciones.body as string | undefined) ?? null);

    if (clave !== null && respuesta.status < 300) {
        central.respondidas.set(`${metodo} ${ruta} ${clave}`, respuesta);
    }

    if (central.pierdeLaRespuestaDe.delete(ruta)) {
        throw new TypeError('Failed to fetch');
    }

    return { ok: respuesta.status < 400, status: respuesta.status, headers: { get: (): string | null => null }, json: async () => respuesta.cuerpo };
};

/** Las rutas de lo que se pidió con POST, en orden. */
const enviados = (): string[] => central.pedidos.filter((pedido) => pedido.metodo === 'POST').map((pedido) => pedido.ruta);

const PATRULLA = { id: 5, codigo: 'M-05', nombre: 'Móvil 05', estado: 'en_ronda', estado_label: 'En ronda', disponible: true, es_mixto: false, en_cola: 0, checklist_salida: null };

/** Un turno abierto en pantalla, con el catálogo cargado y el tipo elegido. */
function turnoAbierto(): void {
    escribir({ pantalla: 'turno', patrulla: PATRULLA as never, tiposProcedimiento: [TIPO], tipoElegido: '3', email: 'patrullero@graneros.cl' });
}

/** Android mató la app y el patrullero la volvió a abrir: la memoria se va, el teléfono queda. */
async function reiniciarLaApp(): Promise<void> {
    restablecerParaPruebas();
    turnoAbierto();
    escribir({ tipoElegido: '' });
    await accionesDelTurno.restaurarEvidenciaLocal();
}

/** Vuelve la señal y el arranque nativo vacía la cola, como en el teléfono. */
async function vuelveLaSenal(): Promise<void> {
    central.sinSenal = false;
    central.ocupada = () => false;
    olvidarEsperas();
    await accionesDelTurno.anotarSincronizacion(await sincronizar());
}

function tramoCerrado(id: string, orden = 1) {
    return {
        id,
        grabacionId: '01J8Q2Z3K4M5N6P7R8S9T0V1W2',
        orden,
        capturadoEn: '2026-11-17T14:03:11.000Z',
        duracionMs: 60000,
        bytes: 120000,
        sha256: 'a'.repeat(64),
        interrumpido: false,
        motivoInterrupcion: null,
    };
}

beforeEach(async () => {
    almacen = new AlmacenDePrueba();
    (globalThis as Record<string, unknown>).window = {
        localStorage: almacen,
        addEventListener(): void {},
        removeEventListener(): void {},
    };

    central.reiniciar();
    plugin.llamadas = [];
    olvidarEsperas();
    restablecerParaPruebas();
    vi.spyOn(console, 'error').mockImplementation(() => {});

    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');
    turnoAbierto();
});

afterEach(() => {
    vi.restoreAllMocks();
});

describe('abrir un procedimiento sin señal', () => {
    it('queda pendiente de enviar y se dibuja con los pasos del catálogo', async () => {
        central.sinSenal = true;

        await accionesDelTurno.abrirProcedimiento();

        const estado = leerEstado();

        expect(estado.procedimiento?.por_enviar).toBe(true);
        expect(estado.procedimiento?.tipo).toBe('Ruidos molestos');
        expect(estado.procedimiento?.pasos.map((paso) => paso.id)).toEqual([7, 8]);
        expect(estado.pendientes).toBe(1);
        expect(estado.tipoElegido).toBe('');
        expect(estado.ocupado).toBe(false);
        expect(estado.aviso).toMatch(/queda guardado/i);
        expect((await leerCola()).map((accion) => accion.ruta)).toEqual(['procedimientos']);
    });

    it('con un 429 también queda pendiente, y nunca se ve «Too Many Attempts»', async () => {
        central.ocupada = (ruta) => ruta === 'procedimientos';

        await accionesDelTurno.abrirProcedimiento();

        expect(leerEstado().procedimiento?.por_enviar).toBe(true);
        expect(leerEstado().aviso).not.toMatch(/too many/i);
        expect(leerEstado().aviso).not.toBe('');
        expect(await leerCola()).toHaveLength(1);
    });

    it('con señal sale directo, con clave de idempotencia, y no deja nada en la cola', async () => {
        await accionesDelTurno.abrirProcedimiento();

        expect(leerEstado().procedimiento?.id).toBe(42);
        expect(leerEstado().procedimiento?.por_enviar).toBeUndefined();
        expect(central.pedidos[0].clave).toMatch(/^[0-9a-f-]{36}$/);
        expect(await leerCola()).toEqual([]);
    });

    it('un rechazo de la central (422) se dice con su texto y NO se encola', async () => {
        central.rechazos = { procedimientos: 'Inicia una ronda antes de registrar un procedimiento.' };

        await accionesDelTurno.abrirProcedimiento();

        expect(leerEstado().procedimiento).toBeNull();
        expect(leerEstado().aviso).toBe('Inicia una ronda antes de registrar un procedimiento.');
        expect(leerEstado().avisoUrgente).toBe(true);
        expect(await leerCola()).toEqual([]);
    });
});

describe('trabajar en un procedimiento que la central todavía no conoce', () => {
    beforeEach(async () => {
        central.sinSenal = true;
        await accionesDelTurno.abrirProcedimiento();
    });

    it('el paso se encola detrás, con la referencia del teléfono, y se ve cumplido «por enviar»', async () => {
        await accionesDelTurno.cumplirPaso(7);

        const cola = await leerCola();
        const idCliente = cola[0].id_cliente;

        expect(cola.map((accion) => accion.ruta)).toEqual(['procedimientos', `procedimientos/@${idCliente}/pasos/7`]);
        expect(leerEstado().procedimiento?.pasos.find((paso) => paso.id === 7)).toMatchObject({ cumplido: true, por_enviar: true });
        expect(leerEstado().pendientes).toBe(2);
    });

    it('un segundo toque en el mismo paso no encola otro', async () => {
        await accionesDelTurno.cumplirPaso(7);
        await accionesDelTurno.cumplirPaso(7);

        expect(await leerCola()).toHaveLength(2);
    });

    it('la foto se encola, sale de la vista previa y el procedimiento dice cuántas esperan', async () => {
        await accionesDelTurno.fotoDelProcedimiento();
        accionesDelTurno.describirFotoPorEnviar('Parlante en la vereda');
        await accionesDelTurno.enviarFotoDelProcedimiento();

        const cola = await leerCola();

        expect(cola.map((accion) => accion.ruta)).toEqual(['procedimientos', `procedimientos/@${cola[0].id_cliente}/fotos`]);
        expect(JSON.parse(cola[1].cuerpo ?? '{}').descripcion).toBe('Parlante en la vereda');
        expect(leerEstado().fotoPorEnviar).toBeNull();
        expect(leerEstado().procedimiento?.fotos_por_enviar).toBe(1);
        // La imagen quedó en la cola y en NINGÚN otro lado: ni en el store ni en la copia de la vista previa.
        expect(JSON.stringify(leerEstado())).not.toContain('data:image');
        expect(await leerFotoPorEnviar()).toBeNull();
    });

    it('derivar se encola, limpia el formulario y se ve «por enviar»', async () => {
        escribir({ derivandoA: 'carabineros', motivoDerivacion: 'Riña en la vía pública' });

        await accionesDelTurno.derivarProcedimiento();

        expect(leerEstado().derivandoA).toBe('');
        expect(leerEstado().motivoDerivacion).toBe('');
        expect(leerEstado().procedimiento?.derivaciones).toEqual([
            { unidad: 'carabineros', unidad_label: 'Carabineros', motivo: 'Riña en la vía pública', folio_externo: null, por_enviar: true },
        ]);
    });

    it('al volver la señal sale TODO en orden, con el id de la central, y la pantalla queda con lo que la central confirmó', async () => {
        await accionesDelTurno.cumplirPaso(7);
        await accionesDelTurno.fotoDelProcedimiento();
        await accionesDelTurno.enviarFotoDelProcedimiento();

        central.pedidos = [];

        await vuelveLaSenal();

        expect(enviados()).toEqual(['procedimientos', 'procedimientos/42/pasos/7', 'procedimientos/42/fotos']);
        expect(await leerCola()).toEqual([]);

        const estado = leerEstado();

        expect(estado.pendientes).toBe(0);
        expect(estado.procedimiento?.id).toBe(42);
        expect(estado.procedimiento?.folio).toBe('PRO-0042');
        expect(estado.procedimiento?.por_enviar).toBeUndefined();
        expect(estado.procedimiento?.pasos.find((paso) => paso.id === 7)).toEqual({ id: 7, nombre: 'Identificar al responsable', obligatorio: true, cumplido: true, observacion: null });
        expect(estado.procedimiento?.fotos).toBe(1);
        expect(estado.procedimiento?.fotos_por_enviar).toBeUndefined();
        expect(central.creados).toBe(1);
        expect(central.fotosGuardadas).toBe(1);
    });

    it('cerrarlo sin señal lo saca de la pantalla y el cierre viaja detrás de todo lo suyo', async () => {
        await accionesDelTurno.cumplirPaso(7);
        escribir({ relatoProcedimiento: 'Se retira el parlante.' });

        await accionesDelTurno.cerrarProcedimiento();

        expect(leerEstado().procedimiento).toBeNull();
        expect(leerEstado().relatoProcedimiento).toBe('');
        expect(leerEstado().pendientes).toBe(3);

        central.pedidos = [];

        await vuelveLaSenal();

        expect(enviados()).toEqual(['procedimientos', 'procedimientos/42/pasos/7', 'procedimientos/42/cerrar']);
        expect(JSON.parse(central.pedidos.find((pedido) => pedido.ruta === 'procedimientos/42/cerrar')?.cuerpo ?? '{}').relato).toBe('Se retira el parlante.');
        expect(central.procedimientos.get(42)?.estado).toBe('cerrado');
        expect(leerEstado().procedimiento).toBeNull();
    });

    it('tras reiniciar la app, el procedimiento pendiente vuelve a la pantalla con lo que tenía hecho', async () => {
        await accionesDelTurno.cumplirPaso(7);

        await reiniciarLaApp();

        const procedimiento = leerEstado().procedimiento;

        expect(procedimiento?.por_enviar).toBe(true);
        expect(procedimiento?.tipo).toBe('Ruidos molestos');
        expect(procedimiento?.pasos.find((paso) => paso.id === 7)).toMatchObject({ cumplido: true, por_enviar: true });
        expect(procedimiento?.pasos.find((paso) => paso.id === 8)?.cumplido).toBe(false);
    });

    it('si la central rechaza la apertura al volver la señal, se dice y el procedimiento deja de dibujarse', async () => {
        await accionesDelTurno.cumplirPaso(7);
        central.rechazos = { procedimientos: 'Inicia una ronda antes de registrar un procedimiento.' };

        await vuelveLaSenal();

        expect(leerEstado().procedimiento).toBeNull();
        expect(leerEstado().avisoUrgente).toBe(true);
        expect(leerEstado().aviso).toContain('Inicia una ronda antes de registrar un procedimiento.');
        expect(leerEstado().aviso).toContain('no se pudo registrar en la central');
        expect(await leerCola()).toEqual([]);
    });
});

describe('reenviar no duplica', () => {
    it('si la respuesta de la apertura se pierde, el reintento lleva la MISMA clave y la central crea uno solo', async () => {
        central.pierdeLaRespuestaDe.add('procedimientos');

        await accionesDelTurno.abrirProcedimiento();

        // La central SÍ lo creó; el teléfono no se enteró y lo dejó en la cola.
        expect(central.creados).toBe(1);
        expect(leerEstado().procedimiento?.por_enviar).toBe(true);

        await vuelveLaSenal();

        const aperturas = central.pedidos.filter((pedido) => pedido.ruta === 'procedimientos');

        expect(aperturas).toHaveLength(2);
        expect(aperturas[1].clave).toBe(aperturas[0].clave);
        expect(central.creados).toBe(1);
        expect(leerEstado().procedimiento?.id).toBe(42);
    });

    it('lo mismo con la foto: la respuesta perdida no deja dos fotos en el procedimiento', async () => {
        await accionesDelTurno.abrirProcedimiento();
        await accionesDelTurno.fotoDelProcedimiento();

        central.pierdeLaRespuestaDe.add('procedimientos/42/fotos');

        await accionesDelTurno.enviarFotoDelProcedimiento();

        expect(central.fotosGuardadas).toBe(1);
        expect(await leerCola()).toHaveLength(1);

        await vuelveLaSenal();

        expect(central.fotosGuardadas).toBe(1);
        expect(await leerCola()).toEqual([]);
        expect(leerEstado().procedimiento?.fotos).toBe(1);
    });
});

describe('un procedimiento que la central ya conoce', () => {
    beforeEach(async () => {
        await accionesDelTurno.abrirProcedimiento();
        central.pedidos = [];
    });

    it('un paso sin señal queda en la cola con el id de la central y se ve «por enviar»', async () => {
        central.sinSenal = true;

        await accionesDelTurno.cumplirPaso(8);

        expect((await leerCola()).map((accion) => accion.ruta)).toEqual(['procedimientos/42/pasos/8']);
        expect(leerEstado().procedimiento?.id).toBe(42);
        expect(leerEstado().procedimiento?.pasos.find((paso) => paso.id === 8)).toMatchObject({ cumplido: true, por_enviar: true });

        await vuelveLaSenal();

        expect(leerEstado().procedimiento?.pasos.find((paso) => paso.id === 8)).toEqual({ id: 8, nombre: 'Medir el ruido', obligatorio: false, cumplido: true, observacion: null });
        expect(await leerCola()).toEqual([]);
    });

    it('con algo esperando, la acción siguiente se pone DETRÁS aunque ya haya señal: el orden no se rompe', async () => {
        central.sinSenal = true;
        await accionesDelTurno.cumplirPaso(7);

        // Vuelve la señal, pero el cupo de la central sigue agotado.
        central.sinSenal = false;
        central.ocupada = (ruta) => ruta.startsWith('procedimientos/');

        await accionesDelTurno.cumplirPaso(8);

        expect((await leerCola()).map((accion) => accion.ruta)).toEqual(['procedimientos/42/pasos/7', 'procedimientos/42/pasos/8']);

        central.pedidos = [];
        await vuelveLaSenal();

        expect(enviados()).toEqual(['procedimientos/42/pasos/7', 'procedimientos/42/pasos/8']);
    });

    it('un rechazo definitivo de un paso se dice y no se encola', async () => {
        central.rechazos = { 'procedimientos/42/pasos/7': 'El procedimiento ya está cerrado.' };

        await accionesDelTurno.cumplirPaso(7);

        expect(leerEstado().aviso).toBe('El procedimiento ya está cerrado.');
        expect(await leerCola()).toEqual([]);
        expect(leerEstado().procedimiento?.pasos.find((paso) => paso.id === 7)?.cumplido).toBe(false);
    });

    it('cerrarlo con el cierre rechazado lo deja en pantalla, con el motivo', async () => {
        central.rechazos = { 'procedimientos/42/cerrar': 'Falta completar el paso «Identificar al responsable».' };

        await accionesDelTurno.cerrarProcedimiento();

        expect(leerEstado().procedimiento?.id).toBe(42);
        expect(leerEstado().aviso).toContain('Falta completar el paso');
        expect(leerEstado().ocupado).toBe(false);
    });
});

describe('la foto por enviar', () => {
    beforeEach(async () => {
        await accionesDelTurno.abrirProcedimiento();
        central.pedidos = [];
    });

    it('al tomarla queda TAMBIÉN en el teléfono, con el procedimiento al que pertenece', async () => {
        await accionesDelTurno.fotoDelProcedimiento();

        const guardada = await leerFotoPorEnviar();

        expect(guardada?.foto).toBe('data:image/jpeg;base64,FOTO-NUEVA');
        expect(guardada?.ref).toBe('42');
        expect(guardada?.id_cliente).toMatch(/^[0-9a-f-]{36}$/);
        expect(enviados()).toEqual([]);
    });

    it('la descripción que se escribe también se guarda', async () => {
        await accionesDelTurno.fotoDelProcedimiento();
        accionesDelTurno.describirFotoPorEnviar('Frontis del domicilio');

        await vi.waitFor(async () => {
            expect((await leerFotoPorEnviar())?.descripcion).toBe('Frontis del domicilio');
        });
    });

    it('sobrevive a un reinicio de la app: vuelve a la vista previa, con su hora y su descripción', async () => {
        await accionesDelTurno.fotoDelProcedimiento();
        accionesDelTurno.describirFotoPorEnviar('Frontis del domicilio');

        const capturadaEn = leerEstado().fotoPorEnviar?.capturado_en;

        await vi.waitFor(async () => {
            expect((await leerFotoPorEnviar())?.descripcion).toBe('Frontis del domicilio');
        });

        await reiniciarLaApp();

        expect(leerEstado().fotoPorEnviar).toMatchObject({
            foto: 'data:image/jpeg;base64,FOTO-NUEVA',
            descripcion: 'Frontis del domicilio',
            capturado_en: capturadaEn,
            ref: '42',
        });
    });

    it('tras el reinicio se envía al procedimiento en que se tomó', async () => {
        await accionesDelTurno.fotoDelProcedimiento();
        await reiniciarLaApp();
        await accionesDelTurno.retomarProcedimiento();

        await accionesDelTurno.enviarFotoDelProcedimiento();

        expect(enviados()).toEqual(['procedimientos/42/fotos']);
        expect(leerEstado().fotoPorEnviar).toBeNull();
        expect(await leerFotoPorEnviar()).toBeNull();
        expect(central.fotosGuardadas).toBe(1);
    });

    it('sin señal al enviarla: pasa a la cola y se reintenta sola al volver', async () => {
        await accionesDelTurno.fotoDelProcedimiento();
        central.sinSenal = true;

        await accionesDelTurno.enviarFotoDelProcedimiento();

        expect(leerEstado().fotoPorEnviar).toBeNull();
        expect(leerEstado().procedimiento?.fotos_por_enviar).toBe(1);
        expect((await leerCola())[0]).toMatchObject({ ruta: 'procedimientos/42/fotos', conserva: true });

        await vuelveLaSenal();

        expect(central.fotosGuardadas).toBe(1);
        expect(leerEstado().procedimiento?.fotos).toBe(1);
        expect(await leerCola()).toEqual([]);
    });

    it('con un 429 al enviarla: también pasa a la cola', async () => {
        await accionesDelTurno.fotoDelProcedimiento();
        central.ocupada = (ruta) => ruta.endsWith('/fotos');

        await accionesDelTurno.enviarFotoDelProcedimiento();

        expect(await leerCola()).toHaveLength(1);
        expect(leerEstado().fotoPorEnviar).toBeNull();
        expect(leerEstado().aviso).not.toMatch(/too many/i);
    });

    it('un rechazo definitivo al enviarla la deja por enviar -en pantalla y en el teléfono- y dice el motivo', async () => {
        await accionesDelTurno.fotoDelProcedimiento();
        central.rechazos = { 'procedimientos/42/fotos': 'La hora de captura es anterior al inicio de tu turno.' };

        await accionesDelTurno.enviarFotoDelProcedimiento();

        expect(leerEstado().fotoPorEnviar?.foto).toBe('data:image/jpeg;base64,FOTO-NUEVA');
        expect(leerEstado().aviso).toBe('La hora de captura es anterior al inicio de tu turno.');
        expect((await leerFotoPorEnviar())?.foto).toBe('data:image/jpeg;base64,FOTO-NUEVA');
        expect(await leerCola()).toEqual([]);
    });

    it('«Quitar» es el descarte explícito: la borra de la pantalla y del teléfono', async () => {
        await accionesDelTurno.fotoDelProcedimiento();

        accionesDelTurno.quitarFotoPorEnviar();

        expect(leerEstado().fotoPorEnviar).toBeNull();
        await vi.waitFor(async () => {
            expect(await leerFotoPorEnviar()).toBeNull();
        });
    });
});

describe('una foto que la central rechaza cuando ya estaba en la cola', () => {
    beforeEach(async () => {
        await accionesDelTurno.abrirProcedimiento();
        await accionesDelTurno.fotoDelProcedimiento();
        accionesDelTurno.describirFotoPorEnviar('Parlante');
        central.sinSenal = true;
        await accionesDelTurno.enviarFotoDelProcedimiento();
        central.rechazos = { 'procedimientos/42/fotos': 'La hora de captura es anterior al inicio de tu turno.' };
        await vuelveLaSenal();
    });

    it('no se borra: queda retenida, se lista con su motivo y el aviso dice dónde quedó', async () => {
        const estado = leerEstado();

        expect(await leerRetenidas()).toHaveLength(1);
        expect(estado.fotosRetenidas).toHaveLength(1);
        expect(estado.fotosRetenidas[0]).toMatchObject({ motivo: 'La hora de captura es anterior al inicio de tu turno.', descripcion: 'Parlante' });
        expect(estado.avisoUrgente).toBe(true);
        expect(estado.aviso).toContain('La hora de captura es anterior al inicio de tu turno.');
        expect(estado.aviso).toContain(TEXTOS_DE_EVIDENCIA.fotoRetenida(1));
        // El store lista la foto, pero no carga la imagen.
        expect(JSON.stringify(estado)).not.toContain('data:image');
    });

    it('otro vaciado no la toca: nada la reintenta ni la borra sola', async () => {
        await vuelveLaSenal();
        await vuelveLaSenal();

        expect(await leerRetenidas()).toHaveLength(1);
        expect(leerEstado().fotosRetenidas).toHaveLength(1);
    });

    it('sobrevive a un reinicio de la app', async () => {
        await reiniciarLaApp();

        expect(leerEstado().fotosRetenidas).toHaveLength(1);
    });

    it('reintentarla a mano la manda de nuevo; aceptada, deja de estar retenida', async () => {
        central.rechazos = {};

        await accionesDelTurno.reintentarFotoRetenida(leerEstado().fotosRetenidas[0].id);

        expect(central.fotosGuardadas).toBe(1);
        expect(leerEstado().fotosRetenidas).toEqual([]);
        expect(await leerRetenidas()).toEqual([]);
        expect(await leerCola()).toEqual([]);
    });

    it('reintentarla y que la vuelvan a rechazar la deja retenida otra vez', async () => {
        await accionesDelTurno.reintentarFotoRetenida(leerEstado().fotosRetenidas[0].id);

        expect(leerEstado().fotosRetenidas).toHaveLength(1);
        expect(await leerCola()).toEqual([]);
    });

    it('descartarla a mano es lo único que la borra', async () => {
        await accionesDelTurno.descartarFotoRetenida(leerEstado().fotosRetenidas[0].id);

        expect(leerEstado().fotosRetenidas).toEqual([]);
        expect(await leerRetenidas()).toEqual([]);
        expect(leerEstado().aviso).toBe(TEXTOS_DE_EVIDENCIA.fotoDescartada);
        expect(almacen.volcado()).not.toContain('data:image');
    });
});

describe('el audio siempre tiene destino', () => {
    beforeEach(() => {
        escribir({ grabacionHabilitada: true });
    });

    it('sin incidente ni procedimiento no se graba, y se dice por qué', async () => {
        await accionesDelTurno.iniciarGrabacion();

        expect(plugin.llamadas).not.toContain('iniciar');
        expect(leerEstado().grabando).toBe(false);
        expect(leerEstado().aviso).toBe(TEXTOS_DE_EVIDENCIA.grabarSinDestino);
    });

    it('el tramo que llega DESPUÉS de cerrar el procedimiento sube al procedimiento en que se grabó', async () => {
        await accionesDelTurno.abrirProcedimiento();
        await accionesDelTurno.iniciarGrabacion();

        expect(leerEstado().grabando).toBe(true);

        // Cerrar corta la grabación; el último tramo llega cuando en pantalla ya no hay procedimiento.
        await accionesDelTurno.cerrarProcedimiento();
        expect(leerEstado().procedimiento).toBeNull();

        central.pedidos = [];

        await accionesDelTurno.anotarTramoListo(tramoCerrado('t1'));

        expect(enviados()).toEqual(['procedimientos/42/audio']);
        expect(enviados().some((ruta) => ruta.includes('null'))).toBe(false);
        expect(await leerColaDeAudio()).toEqual([]);
    });

    it('grabado sobre un procedimiento pendiente: el tramo espera, y sube cuando la central le da id', async () => {
        central.sinSenal = true;
        await accionesDelTurno.abrirProcedimiento();
        await accionesDelTurno.iniciarGrabacion();
        await accionesDelTurno.anotarTramoListo(tramoCerrado('t1'));

        const [tramo] = await leerColaDeAudio();

        expect(tramo.procedimientoId).toBeNull();
        expect(tramo.procedimientoCliente).toMatch(/^[0-9a-f-]{36}$/);
        expect(plugin.llamadas).not.toContain('borrarTramo:t1');

        central.pedidos = [];

        await vuelveLaSenal();
        await accionesDelTurno.anotarSincronizacionDeAudio(await sincronizarAudio());

        expect(enviados()).toEqual(['procedimientos', 'procedimientos/42/audio']);
        expect(await leerColaDeAudio()).toEqual([]);
    });

    it('un tramo que llega sin destino no se manda ni se borra: se conserva y se avisa', async () => {
        await accionesDelTurno.anotarTramoListo(tramoCerrado('huerfano'));

        expect(enviados()).toEqual([]);
        expect(plugin.llamadas).not.toContain('borrarTramo:huerfano');
        expect((await leerColaDeAudio()).map((tramo) => tramo.id)).toEqual(['huerfano']);
        expect(leerEstado().tramosSinEnviar).toBe(1);
        expect(leerEstado().aviso).toBe(TEXTOS_DE_EVIDENCIA.audioSinDestino(1));
        expect(leerEstado().avisoUrgente).toBe(true);
    });
});

describe('cerrar el turno con evidencia sin enviar', () => {
    /** Un procedimiento con un paso y una foto que no pudieron salir: la central tiene el cupo agotado. */
    async function dejarEvidenciaQueNoSale(): Promise<void> {
        await accionesDelTurno.abrirProcedimiento();
        central.ocupada = (ruta) => ruta.startsWith('procedimientos/');
        await accionesDelTurno.cumplirPaso(7);
        await accionesDelTurno.fotoDelProcedimiento();
        await accionesDelTurno.enviarFotoDelProcedimiento();
        escribir({ odometroFinal: '124580' });
        central.pedidos = [];
    }

    it('no cierra: dice cuánto queda, y no borra nada', async () => {
        await dejarEvidenciaQueNoSale();

        await accionesDelTurno.cerrarTurno();

        expect(enviados()).not.toContain('turno/cerrar');
        expect(central.turnoCerrado).toBe(false);
        expect(leerEstado().cierreConPendientes).toEqual({ acciones: 1, fotos: 1, tramos: 0 });
        expect(leerEstado().pantalla).toBe('turno');
        expect(leerEstado().ocupado).toBe(false);
        expect(await leerCola()).toHaveLength(2);
        expect(await token()).toBe('token-del-turno');
    });

    it('intenta enviar lo pendiente ANTES de preguntar', async () => {
        await dejarEvidenciaQueNoSale();

        await accionesDelTurno.cerrarTurno();

        expect(enviados()[0]).toBe('procedimientos/42/pasos/7');
    });

    it('reintentar con la central ya disponible entrega todo y cierra el turno', async () => {
        await dejarEvidenciaQueNoSale();
        await accionesDelTurno.cerrarTurno();

        central.ocupada = () => false;
        olvidarEsperas();
        central.pedidos = [];

        await accionesDelTurno.cerrarTurno();

        expect(enviados()).toEqual(['procedimientos/42/pasos/7', 'procedimientos/42/fotos', 'turno/cerrar']);
        expect(central.turnoCerrado).toBe(true);
        expect(central.fotosGuardadas).toBe(1);
        expect(leerEstado().pantalla).toBe('ingreso');
        expect(leerEstado().cierreConPendientes).toBeNull();
    });

    it('«cerrar igual» cierra, y entonces sí se borra todo del teléfono', async () => {
        await dejarEvidenciaQueNoSale();
        await accionesDelTurno.cerrarTurno();

        await accionesDelTurno.cerrarTurno({ perderLoPendiente: true });

        expect(central.turnoCerrado).toBe(true);
        expect(leerEstado().pantalla).toBe('ingreso');
        expect(leerEstado().cierreConPendientes).toBeNull();
        expect(await leerCola()).toEqual([]);
        expect(await leerRetenidas()).toEqual([]);
        expect(await leerFotoPorEnviar()).toBeNull();
        // Nada de la evidencia de quien se bajó queda en el teléfono para el siguiente.
        expect(almacen.volcado()).not.toContain('data:image');
        expect(almacen.volcado()).not.toContain('procedimientos');
    });

    it('«cancelar» deja el turno abierto y todo en su sitio', async () => {
        await dejarEvidenciaQueNoSale();
        await accionesDelTurno.cerrarTurno();

        accionesDelTurno.cancelarCierreConPendientes();

        expect(leerEstado().cierreConPendientes).toBeNull();
        expect(await leerCola()).toHaveLength(2);
        expect(central.turnoCerrado).toBe(false);
    });

    it('una foto tomada y sin enviar también cuenta', async () => {
        await accionesDelTurno.abrirProcedimiento();
        await accionesDelTurno.fotoDelProcedimiento();

        await accionesDelTurno.cerrarTurno();

        expect(leerEstado().cierreConPendientes).toEqual({ acciones: 0, fotos: 1, tramos: 0 });
        expect(central.turnoCerrado).toBe(false);
    });

    it('una foto retenida también cuenta', async () => {
        await accionesDelTurno.abrirProcedimiento();
        await accionesDelTurno.fotoDelProcedimiento();
        central.sinSenal = true;
        await accionesDelTurno.enviarFotoDelProcedimiento();
        central.rechazos = { 'procedimientos/42/fotos': 'La foto no es una imagen.' };
        await vuelveLaSenal();

        await accionesDelTurno.cerrarTurno();

        expect(leerEstado().cierreConPendientes).toEqual({ acciones: 0, fotos: 1, tramos: 0 });
        expect(central.turnoCerrado).toBe(false);
    });

    it('el recorrido del GPS pendiente NO frena el cierre ni se pregunta por él', async () => {
        const { encolar } = await import('./api.js');

        await encolar({ ruta: 'ubicacion', cuerpo: '{"latitud":-34.0672,"longitud":-70.7271}' });
        central.ocupada = (ruta) => ruta === 'ubicacion';

        await accionesDelTurno.cerrarTurno();

        expect(central.turnoCerrado).toBe(true);
        expect(leerEstado().pantalla).toBe('ingreso');
    });

    it('sin nada pendiente cierra directo, sin preguntar ni pedir nada de más', async () => {
        escribir({ odometroFinal: '124580' });

        await accionesDelTurno.cerrarTurno();

        expect(central.pedidos.map((pedido) => `${pedido.metodo} ${pedido.ruta}`)).toEqual(['POST turno/cerrar']);
        expect(leerEstado().pantalla).toBe('ingreso');
    });

    it('sin señal no hay nada que decidir: avisa «Sin señal» y no pregunta', async () => {
        await dejarEvidenciaQueNoSale();
        central.sinSenal = true;

        await accionesDelTurno.cerrarTurno();

        expect(leerEstado().cierreConPendientes).toBeNull();
        expect(leerEstado().aviso).toBe('Sin señal: busca cobertura, el dato no puede esperar.');
        expect(await leerCola()).toHaveLength(2);
        expect(leerEstado().pantalla).toBe('turno');
    });

    it('el audio pendiente no se pierde: se cuenta aparte y el cierre no se frena por él', async () => {
        escribir({ grabacionHabilitada: true, incidente: { id: 7 } as never });
        central.sinSenal = true;
        await accionesDelTurno.iniciarGrabacion();
        await accionesDelTurno.anotarTramoListo(tramoCerrado('t1'));
        central.sinSenal = false;

        expect(await accionesDelTurno.evidenciaSinEnviar()).toEqual({ acciones: 0, fotos: 0, tramos: 1 });

        await accionesDelTurno.cerrarTurno();

        expect(central.turnoCerrado).toBe(true);
        // Custodiado 24 h para quien grabó: el índice sigue en el teléfono.
        expect(await leerColaDeAudio()).toHaveLength(1);
    });
});

describe('salir() no deja evidencia para el siguiente patrullero', () => {
    it('borra la foto sin enviar, las retenidas y lo encolado', async () => {
        await accionesDelTurno.abrirProcedimiento();
        await accionesDelTurno.fotoDelProcedimiento();
        central.sinSenal = true;
        await accionesDelTurno.enviarFotoDelProcedimiento();
        central.rechazos = { 'procedimientos/42/fotos': 'La foto no es una imagen.' };
        await vuelveLaSenal();
        await accionesDelTurno.fotoDelProcedimiento();

        expect(almacen.volcado()).toContain('data:image');

        await accionesDelTurno.salir();

        expect(leerEstado().fotosRetenidas).toEqual([]);
        expect(leerEstado().fotoPorEnviar).toBeNull();
        expect(leerEstado().procedimiento).toBeNull();
        expect(leerEstado().cierreConPendientes).toBeNull();
        expect(almacen.volcado()).not.toContain('data:image');
        expect(almacen.volcado()).not.toContain('retenida');
        expect(almacen.volcado()).not.toContain('ids-de-cliente');
        expect(almacen.volcado()).not.toContain('foto-por-enviar');
    });

    it('lo que entra a restaurar otro patrullero es nada', async () => {
        central.sinSenal = true;
        await accionesDelTurno.abrirProcedimiento();
        await accionesDelTurno.cumplirPaso(7);
        await accionesDelTurno.salir();

        central.sinSenal = false;
        await guardarToken('token-del-patrullero-b');
        turnoAbierto();
        await accionesDelTurno.restaurarEvidenciaLocal();

        expect(leerEstado().procedimiento).toBeNull();
        expect(leerEstado().fotoPorEnviar).toBeNull();
        expect(leerEstado().fotosRetenidas).toEqual([]);
        expect(leerEstado().pendientes).toBe(0);
    });
});
```

Registrar el rojo (el store todavía manda directo):

```bash
bash "$S/verificar.sh" evidencia-sin-senal 4 --rojo 'npx vitest run resources/app-terreno/turno-evidencia-sin-senal.test.ts'
```

### Paso 2 — el código

Qué cambia en `turno.ts`, en orden de aparición:

- **Estado**: `procedimiento` pasa a ser `ProcedimientoEnPantalla | null`; se agregan `fotosRetenidas` (sin la imagen) y `cierreConPendientes`. Los dos campos nuevos van en `estadoInicial`, en la lista de `salir()` y en `restablecerParaPruebas()`.
- **`enviarEvidencia()`**: el envío común de las cinco acciones. Se pone detrás de lo que ya espera (`ponerseDetrasDeLaCola`, que ahora acepta lo que se agrega a la entrada), manda con `Idempotency-Key` y, ante un fallo reintentable, encola con la MISMA clave. Un 4xx definitivo vuelve como `rechazada`.
- **`abrirProcedimiento()`, `cumplirPaso()`, `derivarProcedimiento()`, `cerrarProcedimiento()`, `enviarFotoDelProcedimiento()`**: usan `enviarEvidencia()`. Encolada la acción, la pantalla se redibuja con `ponerElProcedimientoAlDia()`.
- **`retomarProcedimiento()`**: mientras algo del procedimiento siga en la cola no le pregunta nada a la central; cuando ya no queda nada, le pregunta y pisa lo provisional. Uno confirmado y sin pendientes no se pisa nunca.
- **`restaurarEvidenciaLocal()`** (nueva): al arrancar repone la foto sin enviar, las retenidas y el procedimiento que sólo existe en la cola. La llama `cargarTurno()` en línea y también en el arranque sin señal.
- **Foto**: `fotoDelProcedimiento()` fija `ref` e `id_cliente` y la guarda en el teléfono; `describir` la vuelve a guardar; `quitar` la borra; al enviarla o encolarla se borra la copia de la vista previa.
- **`reintentarFotoRetenida()`, `descartarFotoRetenida()`, `evidenciaSinEnviar()`, `cancelarCierreConPendientes()`** (nuevas), exportadas también por nombre al final del archivo.
- **Audio**: `iniciarGrabacion()` no graba sin incidente ni procedimiento y fija el destino en `destinosDeGrabacion`; `anotarTramoListo()` y la custodia usan ese destino; `anotarSincronizacionDeAudio()` avisa los tramos sin destino.
- **`salir()`**: borra además la foto guardada (`olvidarFotoPorEnviar`), justo después de `olvidarTodo`. El resto de la secuencia y su orden no cambian.
- **`cerrarTurno()`**: acepta `{ perderLoPendiente }`. Sin esa confirmación, si queda evidencia tras el vaciado NO manda el cierre: comprueba con `pedir('turno')` que hay central y deja `cierreConPendientes`.
- **`anotarSincronizacion()`**: refresca las retenidas, agrega al aviso dónde quedó la foto y, si el vaciado movió evidencia de un procedimiento, vuelve a preguntar por él.

En `infraccion.ts`: un procedimiento `por_enviar` no cursa infracción (la central todavía no lo conoce); se avisa y no se pide nada.

**`resources/app-terreno/turno.ts`**:

```diff
--- a/resources/app-terreno/turno.ts
+++ b/resources/app-terreno/turno.ts
@@ -32,6 +32,8 @@
     generacionDeSesion,
     invalidarSesion,
     pedir,
+    PROCEDIMIENTO_SIN_REGISTRAR,
+    resolverRuta,
     sePuedeReintentar,
     guardarServidor,
     ingresar,
@@ -43,8 +45,33 @@
 } from './api.js';
 import { arrancarGpsDelTurno, marcarGpsDetenido } from './arranque-nativo.js';
 import { distanciaEntreM, type Punto } from './distancia.js';
-import { contarAccionesPendientes, olvidarTodo, pendientes as loQueEsperaSenal, sincronizar, yaEstaEncolada } from './cola.js';
-import { encolarTramo, leerColaDeAudio, olvidarColaDeAudio, sincronizarAudio } from './cola-audio.js';
+import {
+    borrarRetenida,
+    contarAccionesPendientes,
+    idsDeCliente,
+    olvidarTodo,
+    pendientes as loQueEsperaSenal,
+    reintentarRetenida,
+    retenidas as fotosRetenidasEnElTelefono,
+    sincronizar,
+    yaEstaEncolada,
+} from './cola.js';
+import { encolarTramo, fijarDestinosDeAudio, leerColaDeAudio, olvidarColaDeAudio, sincronizarAudio } from './cola-audio.js';
+import { guardarFotoPorEnviar, leerFotoPorEnviar, olvidarFotoPorEnviar } from './foto-por-enviar.js';
+import {
+    esDeProcedimiento,
+    evidenciaEnLaCola,
+    procedimientoEnPantalla,
+    refDelProcedimiento,
+    RUTA_DE_APERTURA,
+    TEXTOS_DE_EVIDENCIA,
+    tieneLoPendiente,
+    vistaDelTipo,
+} from './procedimiento-pendiente.js';
+import type { PendientesAlCerrar, ProcedimientoEnPantalla } from './procedimiento-pendiente.js';
+
+export { TEXTOS_DE_EVIDENCIA };
+export type { PendientesAlCerrar, ProcedimientoEnPantalla };
 import type { ResultadoDeAudio } from './cola-audio.js';
 import { decidirCustodia, guardarCustodia, huellaDeUsuario, olvidarCustodia, VENTANA_DE_CUSTODIA_MS } from './custodia-de-audio.js';
 import {
@@ -191,7 +218,12 @@
 
     // Procedimientos
     tiposProcedimiento: TipoDeProcedimiento[];
-    procedimiento: Procedimiento | null;
+    /**
+     * El procedimiento en pantalla. Puede ser uno que sólo existe en el
+     * teléfono (`por_enviar`) o uno de la central con pasos, derivaciones o
+     * fotos que todavía esperan en la cola: `procedimiento-pendiente.ts`.
+     */
+    procedimiento: ProcedimientoEnPantalla | null;
     tipoElegido: string;
     relatoProcedimiento: string;
     derivandoA: string;
@@ -257,6 +289,19 @@
      */
     fotoPorEnviar: FotoPorEnviar | null;
     /**
+     * Las fotos que la central rechazó de plano y que siguen guardadas en el
+     * teléfono (`terreno.evidencia-retenida`). Acá va sólo lo que se dibuja
+     * -sin la imagen-; se reintentan o se descartan a mano, nunca solas.
+     * `salir()` las borra del teléfono con la cola.
+     */
+    fotosRetenidas: FotoRetenida[];
+    /**
+     * «Cerrar turno» encontró evidencia que no salió. El cierre NO se manda
+     * hasta que el patrullero reintente o confirme que la pierde. null cuando
+     * no hay nada que decidir.
+     */
+    cierreConPendientes: PendientesAlCerrar | null;
+    /**
      * Las miniaturas de lo ya subido, como URL `blob:` por id de foto. Cada
      * pedido deja una fila de auditoría en el servidor, así que se piden UNA
      * vez y se reusan; se revocan al dejar el procedimiento y en `salir()`.
@@ -452,6 +497,25 @@
     descripcion: string;
     latitud: number | null;
     longitud: number | null;
+    /**
+     * A qué procedimiento pertenece (`'9'`, o `'@<uuid>'` si se abrió en el
+     * teléfono). Opcional: los dobles de las pruebas anteriores no lo traen y
+     * ahí vale el procedimiento en pantalla.
+     */
+    ref?: string;
+    /** La clave con que se envía, la misma en cada intento. */
+    id_cliente?: string;
+}
+
+/** Una foto que la central rechazó y sigue en el teléfono, sin la imagen. */
+export interface FotoRetenida {
+    /** Su clave de cliente: con ella se reintenta o se descarta. */
+    id: string;
+    /** Por qué la rechazó la central, en una frase para el patrullero. */
+    motivo: string;
+    descripcion: string | null;
+    /** La hora de la toma, ISO-8601, o null si el cuerpo no se pudo leer. */
+    capturado_en: string | null;
 }
 
 /** El largo máximo de la descripción de una foto, igual que `ProcedimientoController`. */
@@ -523,6 +587,8 @@
     resumen: null,
     panicoPropio: null,
     fotoPorEnviar: null,
+    fotosRetenidas: [],
+    cierreConPendientes: null,
     miniaturas: {},
     rutaAlIncidente: null,
     desenlace: null,
@@ -641,7 +707,7 @@
  * después no es el mismo, pasan a `grabacionesSinSesion` y sus tramos tardíos
  * se borran. Sólo ids, nada del audio ni del funcionario.
  */
-const grabacionesCustodiadas = new Map<string, { incidenteId: number | null; procedimientoId: number | null }>();
+const grabacionesCustodiadas = new Map<string, DestinoDeGrabacion>();
 
 /** Detiene una grabación que arrancó sin sesión y la marca para borrar sus tramos. */
 async function descartarGrabacionSinSesion(grabacionId: string): Promise<void> {
@@ -769,6 +835,51 @@
 let sondeoAvisado = false;
 
 /**
+ * La generación de sesión en que ya se leyó del teléfono la evidencia que
+ * quedó de antes de reiniciar la app (la foto sin enviar, las retenidas y el
+ * procedimiento que sólo existe en la cola). Una vez por sesión, como
+ * `procedimientoBuscadoEn`.
+ */
+let evidenciaRestauradaEn: number | null = null;
+
+/**
+ * Si la última vez que se miró la cola había evidencia de un procedimiento.
+ * Cuando un vaciado la entrega, hay que volver a preguntarle a la central cómo
+ * quedó el procedimiento: lo que hay en pantalla se dibujó con lo del teléfono.
+ */
+let habiaEvidenciaEnLaCola = false;
+
+/** A qué incidente o procedimiento pertenece una grabación. */
+interface DestinoDeGrabacion {
+    incidenteId: number | null;
+    procedimientoId: number | null;
+    /** El procedimiento abierto en el teléfono, mientras la central no le da id. */
+    procedimientoCliente: string | null;
+}
+
+/**
+ * El destino de cada grabación, fijado AL EMPEZAR A GRABAR.
+ *
+ * El tramo llega del plugin después -a veces después de cerrar el
+ * procedimiento o resolver el incidente, que detienen la grabación- y antes se
+ * le ponía el destino que hubiera en pantalla EN ESE MOMENTO: ninguno. Salía a
+ * `incidentes/null/audio`, la central contestaba 404 y el audio se descartaba.
+ */
+const destinosDeGrabacion = new Map<string, DestinoDeGrabacion>();
+
+/** El incidente y el procedimiento que hay en pantalla ahora, como destino de una grabación. */
+function destinoEnPantalla(): DestinoDeGrabacion {
+    const procedimiento = estado.procedimiento;
+    const esDelTelefono = procedimiento?.por_enviar === true;
+
+    return {
+        incidenteId: estado.incidente?.id ?? null,
+        procedimientoId: procedimiento === null || esDelTelefono ? null : procedimiento.id,
+        procedimientoCliente: esDelTelefono ? (procedimiento.id_cliente ?? null) : null,
+    };
+}
+
+/**
  * La generación de sesión en que ya se preguntó por el procedimiento en curso
  * (APK-1). Se pregunta UNA vez por sesión, no en cada sondeo de treinta
  * segundos. Va atada a la generación y no a un booleano: `salir()` la cambia,
@@ -940,7 +1051,7 @@
     }
 }
 
-let estado: EstadoDeTerreno = { ...estadoInicial, dotacion: [], tiposProcedimiento: [], rutasEncoladas: [], miniaturas: {} };
+let estado: EstadoDeTerreno = { ...estadoInicial, dotacion: [], tiposProcedimiento: [], rutasEncoladas: [], fotosRetenidas: [], miniaturas: {} };
 
 /**
  * Las miniaturas pedidas y todavía sin respuesta, por id de foto: dos
@@ -1280,7 +1391,10 @@
 /** Sólo para las pruebas: devuelve el store a cero entre casos. */
 export function restablecerParaPruebas(): void {
     dejarDeSeguirLaRuta();
-    estado = { ...estadoInicial, dotacion: [], tiposProcedimiento: [], rutasEncoladas: [], miniaturas: {} };
+    estado = { ...estadoInicial, dotacion: [], tiposProcedimiento: [], rutasEncoladas: [], fotosRetenidas: [], miniaturas: {} };
+    evidenciaRestauradaEn = null;
+    habiaEvidenciaEnLaCola = false;
+    destinosDeGrabacion.clear();
     miniaturasEnVuelo.clear();
     generacionDeMiniaturas++;
     oyentes.clear();
@@ -1323,9 +1437,137 @@
         return;
     }
 
+    habiaEvidenciaEnLaCola = cola.some((accion) => esDeProcedimiento(accion.ruta));
+
     escribir({ pendientes: cola.length, rutasEncoladas: cola.map((accion) => accion.ruta) });
 }
 
+/** Relee las fotos retenidas y deja en el store lo que se dibuja de ellas (sin la imagen). */
+async function refrescarRetenidas(): Promise<void> {
+    const generacion = generacionDeSesion();
+    const retenidas = await fotosRetenidasEnElTelefono();
+
+    if (salioDesde(generacion)) {
+        return;
+    }
+
+    escribir({
+        fotosRetenidas: retenidas.map((retenida) => {
+            let cuerpo: { descripcion?: unknown; capturado_en?: unknown } = {};
+
+            try {
+                cuerpo = JSON.parse(retenida.cuerpo ?? '{}') as typeof cuerpo;
+            } catch {
+                // Un cuerpo ilegible no impide listarla para poder descartarla.
+            }
+
+            return {
+                id: retenida.id_cliente ?? '',
+                // Lo que dijo la central pasa por el mismo filtro que cualquier
+                // error: si vino en inglés o vacío, sale la frase en español.
+                motivo: mensajeDeError({ estado: retenida.estado ?? undefined, message: retenida.motivo }, 'simple'),
+                descripcion: typeof cuerpo.descripcion === 'string' ? cuerpo.descripcion : null,
+                capturado_en: typeof cuerpo.capturado_en === 'string' ? cuerpo.capturado_en : null,
+            };
+        }),
+    });
+}
+
+/**
+ * Vuelve a dibujar el procedimiento con lo que la cola dice AHORA.
+ *
+ * `delServidor` es lo último que confirmó la central; por defecto, el que hay
+ * en pantalla si no es uno que sólo existe en el teléfono.
+ */
+async function ponerElProcedimientoAlDia(generacion: number, delServidor?: ProcedimientoEnPantalla | null): Promise<void> {
+    const base = delServidor !== undefined ? delServidor : estado.procedimiento?.por_enviar === true ? null : estado.procedimiento;
+    const [cola, ids] = await Promise.all([loQueEsperaSenal(), idsDeCliente()]);
+
+    if (salioDesde(generacion)) {
+        return;
+    }
+
+    escribir({ procedimiento: procedimientoEnPantalla(base, cola, ids) });
+}
+
+/** Lo que se le agrega a una entrada de la cola además de la ruta y el cuerpo. */
+interface ExtraDeLaCola {
+    id_cliente?: string;
+    conserva?: boolean;
+    vista?: unknown;
+}
+
+/** Cómo terminó el envío de una evidencia del procedimiento. */
+type EnvioDeEvidencia =
+    | { como: 'enviada'; datos: unknown }
+    | { como: 'encolada' }
+    | { como: 'rechazada'; error: unknown }
+    | { como: 'perdida' };
+
+/**
+ * Manda una evidencia del procedimiento -abrirlo, un paso, derivar, cerrarlo,
+ * una foto- y, si no puede salir ahora, la deja EN LA COLA.
+ *
+ * Es lo que le faltaba a estas cinco acciones: iban con `pedir()` pelado y un
+ * fallo de red o un 429 sólo mostraba un aviso; lo hecho se perdía.
+ *
+ * - Si ya hay acciones esperando, se pone DETRÁS (FIFO, como las del incidente).
+ * - Sale con una clave de idempotencia (`Idempotency-Key`) que es LA MISMA en
+ *   el intento directo y en la cola: si la respuesta se perdió, la central
+ *   reconoce el reintento y no crea un segundo procedimiento ni otra foto.
+ * - `rechazada` es un 4xx definitivo: quien llama lo avisa y conserva lo que
+ *   tenga en pantalla (la foto sigue «por enviar»).
+ */
+async function enviarEvidencia(ruta: string, cuerpo: string, generacion: number, extra: ExtraDeLaCola = {}): Promise<EnvioDeEvidencia> {
+    const paraLaCola = { ...extra, id_cliente: extra.id_cliente ?? crypto.randomUUID() };
+
+    const detras = await ponerseDetrasDeLaCola(ruta, cuerpo, generacion, paraLaCola);
+
+    if (detras !== null) {
+        return detras === 'encolada' ? { como: 'encolada' } : { como: 'perdida' };
+    }
+
+    // Sin nada esperando, la ruta tiene que poder resolverse: si lleva la
+    // referencia de un procedimiento del teléfono que nunca llegó a la
+    // central, no hay a dónde mandarla.
+    const destino = await resolverRuta(ruta);
+
+    if (salioDesde(generacion)) {
+        return { como: 'perdida' };
+    }
+
+    if (destino === null) {
+        return { como: 'rechazada', error: new Error(PROCEDIMIENTO_SIN_REGISTRAR) };
+    }
+
+    try {
+        const datos = await pedir(destino, { method: 'POST', body: cuerpo, headers: { 'Idempotency-Key': paraLaCola.id_cliente } });
+
+        return { como: 'enviada', datos };
+    } catch (error) {
+        anotarPeticion(estadoDelError(error) === undefined ? 'fallo-de-red' : 'error-del-servidor');
+
+        if (salioDesde(generacion)) {
+            console.error(error);
+
+            return { como: 'perdida' };
+        }
+
+        if (!sePuedeReintentar(error)) {
+            return { como: 'rechazada', error };
+        }
+
+        if ((await guardarEnLaCola(ruta, cuerpo, generacion, paraLaCola)) !== 'encolada') {
+            return { como: 'perdida' };
+        }
+
+        await refrescarPendientes();
+        await avisar(error, 'encolable', generacion);
+
+        return { como: 'encolada' };
+    }
+}
+
 /** Anota cómo terminó lo último que se le pidió a la central. */
 function anotarPeticion(resultado: ResultadoDePeticion): void {
     escribir({ ultimaPeticion: resultado });
@@ -1464,6 +1706,7 @@
     ruta: string,
     cuerpo: string | null,
     generacion: number,
+    extra: ExtraDeLaCola = {},
 ): Promise<ResultadoDeAccion | null> {
     if ((await contarAccionesPendientes()) === 0) {
         return null;
@@ -1496,7 +1739,7 @@
         return null;
     }
 
-    if ((await guardarEnLaCola(ruta, cuerpo, generacion)) === 'perdida') {
+    if ((await guardarEnLaCola(ruta, cuerpo, generacion, extra)) === 'perdida') {
         return 'perdida';
     }
 
@@ -1531,13 +1774,14 @@
     ruta: string,
     cuerpo: string | null,
     generacion: number,
+    extra: ExtraDeLaCola = {},
 ): Promise<'encolada' | 'perdida'> {
     try {
         // `false` sin excepción es otra cosa: `salir()` cayó mientras la
         // petición estaba en vuelo y la acción no tiene sesión a la que
         // pertenecer (Ley 21.719). Ahí no se avisa: la pantalla ya es la de
         // ingreso y el aviso correcto lo puso `salir()`.
-        return (await encolar({ ruta, cuerpo }, generacion)) ? 'encolada' : 'perdida';
+        return (await encolar({ ruta, cuerpo, ...extra }, generacion)) ? 'encolada' : 'perdida';
     } catch (error) {
         console.error(error);
 
@@ -2042,6 +2286,27 @@
     });
 }
 
+/**
+ * Escribe en el teléfono la foto tomada y sin enviar, sin que un fallo del
+ * almacén se pierda de vista: la foto sigue en pantalla, pero se avisa que no
+ * sobreviviría a un reinicio.
+ */
+async function guardarLaFotoEnElTelefono(foto: FotoPorEnviar, generacion: number): Promise<void> {
+    if (foto.ref === undefined || foto.id_cliente === undefined) {
+        return;
+    }
+
+    try {
+        await guardarFotoPorEnviar({ ...foto, ref: foto.ref, id_cliente: foto.id_cliente }, generacion);
+    } catch (error) {
+        console.error(error);
+
+        if (!salioDesde(generacion)) {
+            mostrarAviso('La foto no se pudo guardar en el teléfono: envíala ahora, antes de cerrar la app.', true);
+        }
+    }
+}
+
 export const accionesDelTurno = {
     /**
      * El arranque del store. Lo llama el punto de entrada UNA vez (T7), nunca
@@ -2297,6 +2562,10 @@
                 }
 
                 if (!salioDesde(generacion)) {
+                    await accionesDelTurno.restaurarEvidenciaLocal();
+                }
+
+                if (!salioDesde(generacion)) {
                     await accionesDelTurno.retomarProcedimiento();
                 }
             }
@@ -2361,10 +2630,54 @@
             }
 
             escribir({ pantalla: estado.patrulla === null ? 'sin-turno' : 'turno' });
+
+            // Sin señal no se le puede preguntar a la central por el
+            // procedimiento, pero lo que quedó en el teléfono -el que se abrió
+            // sin señal, la foto sin enviar- se dibuja igual.
+            if (estado.patrulla !== null && !salioDesde(generacion)) {
+                await accionesDelTurno.restaurarEvidenciaLocal().catch((fallo: unknown) => console.error(fallo));
+            }
         }
     },
 
     /**
+     * Vuelve a poner en pantalla la evidencia que quedó en el teléfono antes
+     * de reiniciar la app: la foto tomada y sin enviar, las fotos retenidas y
+     * el procedimiento que sólo existe en la cola. No pide nada a la central.
+     *
+     * Una vez por sesión. Nunca pisa lo que ya está en pantalla.
+     */
+    async restaurarEvidenciaLocal(): Promise<void> {
+        const generacion = generacionDeSesion();
+
+        if (evidenciaRestauradaEn === generacion || estado.patrulla === null) {
+            return;
+        }
+
+        evidenciaRestauradaEn = generacion;
+
+        const [foto, cola, ids] = await Promise.all([leerFotoPorEnviar(), loQueEsperaSenal(), idsDeCliente()]);
+
+        if (salioDesde(generacion)) {
+            return;
+        }
+
+        if (estado.fotoPorEnviar === null && foto !== null) {
+            escribir({ fotoPorEnviar: foto });
+        }
+
+        if (estado.procedimiento === null) {
+            const local = procedimientoEnPantalla(null, cola, ids);
+
+            if (local !== null) {
+                escribir({ procedimiento: local });
+            }
+        }
+
+        await refrescarRetenidas();
+    },
+
+    /**
      * Se suscribe al canal del turno.
      *
      * Sin esto la app sólo se enteraba de un incidente nuevo al recargar -o sea,
@@ -2589,11 +2902,40 @@
     async retomarProcedimiento(): Promise<void> {
         const generacion = generacionDeSesion();
 
-        if (procedimientoBuscadoEn === generacion || estado.patrulla === null || estado.procedimiento !== null) {
+        if (estado.patrulla === null) {
+            return;
+        }
+
+        // Uno que la central ya confirmó y que no tiene nada esperando en la
+        // cola no se pisa nunca. Uno dibujado con lo del teléfono, sí: es
+        // provisional hasta que la central diga cómo quedó.
+        const dibujadoConLoDelTelefono = (): boolean => estado.procedimiento !== null && tieneLoPendiente(estado.procedimiento);
+
+        if (estado.procedimiento !== null && !dibujadoConLoDelTelefono()) {
             return;
         }
 
         try {
+            const [cola, ids] = await Promise.all([loQueEsperaSenal(), idsDeCliente()]);
+
+            if (salioDesde(generacion)) {
+                return;
+            }
+
+            // Mientras algo suyo siga en la cola, la central sabe MENOS que el
+            // teléfono: se redibuja con la cola y no se le pregunta nada.
+            const conLaCola = procedimientoEnPantalla(estado.procedimiento?.por_enviar === true ? null : estado.procedimiento, cola, ids);
+
+            if (conLaCola !== null && tieneLoPendiente(conLaCola)) {
+                escribir({ procedimiento: conLaCola });
+
+                return;
+            }
+
+            if (procedimientoBuscadoEn === generacion && !dibujadoConLoDelTelefono()) {
+                return;
+            }
+
             const datos = (await pedir('procedimientos/en-curso')) as { procedimiento?: Procedimiento | null };
 
             // Lo de quien ya salió no se le muestra al siguiente (Ley 21.719).
@@ -2603,9 +2945,12 @@
 
             procedimientoBuscadoEn = generacion;
 
-            if (estado.procedimiento === null && datos.procedimiento) {
-                escribir({ procedimiento: datos.procedimiento });
+            // Mientras la central contestaba pudo abrirse o confirmarse otro.
+            if (estado.procedimiento !== null && !dibujadoConLoDelTelefono()) {
+                return;
             }
+
+            await ponerElProcedimientoAlDia(generacion, datos.procedimiento ?? null);
         } catch (error) {
             // Un 401 es la sesión perdida: `pedir()` ya soltó el token, pero la
             // cola y el store seguirían en el teléfono. Se relanza para que
@@ -2761,6 +3106,11 @@
         );
     },
 
+    /**
+     * Registra un procedimiento. Sin señal queda en la cola con un id que le da
+     * el teléfono, y se dibuja «pendiente de enviar» para poder seguir
+     * trabajando en él: sus pasos, su foto y su cierre se encolan detrás.
+     */
     async abrirProcedimiento(): Promise<void> {
         if (estado.tipoElegido === '' || estado.ocupado) {
             return;
@@ -2771,20 +3121,35 @@
         const generacion = generacionDeSesion();
 
         try {
-            const datos = (await pedir('procedimientos', {
-                method: 'POST',
-                body: JSON.stringify({
-                    tipo_id: Number(estado.tipoElegido),
-                    incidente_id: estado.incidente?.id ?? null,
-                }),
-            })) as { procedimiento: Procedimiento };
+            const tipoId = Number(estado.tipoElegido);
+            const tipo = estado.tiposProcedimiento.find((candidato) => candidato.id === tipoId);
+
+            const envio = await enviarEvidencia(
+                RUTA_DE_APERTURA,
+                JSON.stringify({ tipo_id: tipoId, incidente_id: estado.incidente?.id ?? null }),
+                generacion,
+                // El id de cliente nace ACÁ, antes del primer intento: es el
+                // nombre del procedimiento mientras la central no le da el suyo.
+                { id_cliente: crypto.randomUUID(), ...(tipo === undefined ? {} : { vista: vistaDelTipo(tipo, new Date().toISOString()) }) },
+            );
 
             if (salioDesde(generacion)) {
                 return;
             }
 
-            escribir({ procedimiento: datos.procedimiento, tipoElegido: '' });
-            vibrar();
+            if (envio.como === 'enviada') {
+                escribir({ procedimiento: (envio.datos as { procedimiento: Procedimiento }).procedimiento, tipoElegido: '' });
+                vibrar();
+            } else if (envio.como === 'encolada') {
+                await ponerElProcedimientoAlDia(generacion, null);
+
+                if (!salioDesde(generacion)) {
+                    escribir({ tipoElegido: '' });
+                    vibrar();
+                }
+            } else if (envio.como === 'rechazada') {
+                await avisar(envio.error, 'simple', generacion);
+            }
         } catch (error) {
             await avisar(error, 'simple', generacion);
         } finally {
@@ -2795,27 +3160,44 @@
     },
 
     async cumplirPaso(pasoId: number): Promise<void> {
+        const procedimiento = estado.procedimiento;
+
+        // Un paso ya cumplido -o ya en la cola- no se manda otra vez.
+        if (procedimiento === null || procedimiento.pasos.some((paso) => paso.id === pasoId && paso.cumplido)) {
+            return;
+        }
+
         const generacion = generacionDeSesion();
 
         try {
-            const datos = (await pedir(`procedimientos/${estado.procedimiento?.id}/pasos/${pasoId}`, {
-                method: 'POST',
-                body: JSON.stringify({ observacion: null }),
-            })) as { procedimiento: Procedimiento };
+            const envio = await enviarEvidencia(
+                `procedimientos/${refDelProcedimiento(procedimiento)}/pasos/${pasoId}`,
+                JSON.stringify({ observacion: null }),
+                generacion,
+            );
 
             if (salioDesde(generacion)) {
                 return;
             }
 
-            escribir({ procedimiento: datos.procedimiento });
-            vibrar();
+            if (envio.como === 'enviada') {
+                escribir({ procedimiento: (envio.datos as { procedimiento: Procedimiento }).procedimiento });
+                vibrar();
+            } else if (envio.como === 'encolada') {
+                await ponerElProcedimientoAlDia(generacion);
+                vibrar();
+            } else if (envio.como === 'rechazada') {
+                await avisar(envio.error, 'simple', generacion);
+            }
         } catch (error) {
             await avisar(error, 'simple', generacion);
         }
     },
 
     async derivarProcedimiento(): Promise<void> {
-        if (estado.derivandoA === '' || estado.motivoDerivacion === '') {
+        const procedimiento = estado.procedimiento;
+
+        if (procedimiento === null || estado.derivandoA === '' || estado.motivoDerivacion === '') {
             return;
         }
 
@@ -2824,23 +3206,40 @@
         try {
             await confirmarDictadosDe('motivo_derivacion');
 
-            const datos = (await pedir(`procedimientos/${estado.procedimiento?.id}/derivar`, {
-                method: 'POST',
-                body: JSON.stringify({ unidad: estado.derivandoA, motivo: estado.motivoDerivacion }),
-            })) as { procedimiento: Procedimiento };
+            const envio = await enviarEvidencia(
+                `procedimientos/${refDelProcedimiento(procedimiento)}/derivar`,
+                JSON.stringify({ unidad: estado.derivandoA, motivo: estado.motivoDerivacion }),
+                generacion,
+            );
 
             if (salioDesde(generacion)) {
                 return;
             }
 
-            escribir({ procedimiento: datos.procedimiento, derivandoA: '', motivoDerivacion: '' });
+            if (envio.como === 'enviada') {
+                escribir({
+                    procedimiento: (envio.datos as { procedimiento: Procedimiento }).procedimiento,
+                    derivandoA: '',
+                    motivoDerivacion: '',
+                });
+            } else if (envio.como === 'encolada') {
+                await ponerElProcedimientoAlDia(generacion);
+
+                if (!salioDesde(generacion)) {
+                    escribir({ derivandoA: '', motivoDerivacion: '' });
+                }
+            } else if (envio.como === 'rechazada') {
+                await avisar(envio.error, 'simple', generacion);
+            }
         } catch (error) {
             await avisar(error, 'simple', generacion);
         }
     },
 
     async cerrarProcedimiento(): Promise<void> {
-        if (estado.ocupado) {
+        const procedimiento = estado.procedimiento;
+
+        if (procedimiento === null || estado.ocupado) {
             return;
         }
 
@@ -2860,15 +3259,30 @@
             await cortarGrabacionSiHay();
             await confirmarDictadosDe('relato_procedimiento');
 
-            await pedir(`procedimientos/${estado.procedimiento?.id}/cerrar`, {
-                method: 'POST',
-                body: JSON.stringify({ relato: estado.relatoProcedimiento }),
-            });
+            const envio = await enviarEvidencia(
+                `procedimientos/${refDelProcedimiento(procedimiento)}/cerrar`,
+                JSON.stringify({ relato: estado.relatoProcedimiento }),
+                generacion,
+            );
 
             if (salioDesde(generacion)) {
                 return;
             }
 
+            if (envio.como === 'rechazada') {
+                // Si el servidor rechazó el cierre, el mensaje dice QUÉ paso
+                // falta y se muestra tal cual: eso ya lo resuelve `avisar()`.
+                await avisar(envio.error, 'simple', generacion);
+
+                return;
+            }
+
+            if (envio.como === 'perdida') {
+                return;
+            }
+
+            // Enviado o en la cola, acá ya se dio por cerrado: con el cierre
+            // encolado, `procedimientoEnPantalla()` deja de dibujarlo.
             escribir({ procedimiento: null, relatoProcedimiento: '' });
             soltarMiniaturas();
 
@@ -2877,8 +3291,6 @@
             // uno, se vuelve a preguntar en la próxima carga del turno.
             procedimientoBuscadoEn = null;
         } catch (error) {
-            // Si el servidor rechazó el cierre, el mensaje dice QUÉ paso falta y
-            // se muestra tal cual: eso ya lo resuelve `avisar()`.
             await avisar(error, 'simple', generacion);
         } finally {
             if (!salioDesde(generacion)) {
@@ -2925,6 +3337,14 @@
             return;
         }
 
+        // Sin incidente ni procedimiento el audio no tendría a dónde subir:
+        // no se graba, y se dice por qué.
+        if (estado.incidente === null && estado.procedimiento === null) {
+            mostrarAviso(TEXTOS_DE_EVIDENCIA.grabarSinDestino, true);
+
+            return;
+        }
+
         const generacion = generacionDeSesion();
         const soporte = await soporteDeGrabacion();
 
@@ -2957,12 +3377,18 @@
         }
 
         try {
+            // El destino es el de AHORA, cuando se empieza a grabar: los tramos
+            // llegan después, cuando la pantalla puede haber cambiado.
+            const destino = destinoEnPantalla();
+
             const { grabacionId } = await iniciarGrabacionNativa({
-                incidenteId: estado.incidente?.id ?? null,
-                procedimientoId: estado.procedimiento?.id ?? null,
+                incidenteId: destino.incidenteId,
+                procedimientoId: destino.procedimientoId,
                 topeMs: TOPE_DE_GRABACION_MS,
             });
 
+            destinosDeGrabacion.set(grabacionId, destino);
+
             // El plugin arrancó cuando quien la pidió ya había salido: sin esto
             // el micrófono seguía grabando, sin sesión y sin botón para
             // detenerlo, hasta el tope de treinta minutos.
@@ -3046,8 +3472,9 @@
         await encolarTramo({
             ...tramo,
             tipo: 'intervencion',
-            incidenteId: estado.incidente?.id ?? null,
-            procedimientoId: estado.procedimiento?.id ?? null,
+            // El destino con que EMPEZÓ la grabación. Sólo si no se conoce (la
+            // app se reinició mientras grababa) vale el que hay en pantalla.
+            ...(destinosDeGrabacion.get(tramo.grabacionId) ?? destinoEnPantalla()),
             destino: null,
         });
 
@@ -3082,6 +3509,12 @@
 
         escribir({ tramosSinEnviar: resultado.pendientes });
 
+        // Tramos sin incidente ni procedimiento al que subir: NO se borran. Se
+        // dice, para que la central sepa que hay audio en ese teléfono.
+        if ((resultado.sinDestino ?? 0) > 0) {
+            mostrarAviso(TEXTOS_DE_EVIDENCIA.audioSinDestino(resultado.sinDestino ?? 0), true);
+        }
+
         // Procesar descartes rechazados por el servidor
         if (resultado.descartes && resultado.descartes.length > 0) {
             const descartesRechazados = resultado.descartes.filter((d) => d.motivo === 'rechazado_por_el_servidor');
@@ -3160,7 +3593,8 @@
                 ...tramo,
                 tipo: 'dictado',
                 incidenteId: destino === 'nota_de_cierre' ? (estado.incidente?.id ?? null) : null,
-                procedimientoId: destino === 'nota_de_cierre' ? null : (estado.procedimiento?.id ?? null),
+                procedimientoId: destino === 'nota_de_cierre' ? null : destinoEnPantalla().procedimientoId,
+                procedimientoCliente: destino === 'nota_de_cierre' ? null : destinoEnPantalla().procedimientoCliente,
                 destino,
             }, generacion);
 
@@ -3229,15 +3663,27 @@
         // anunciarse antes de que el plugin conteste.
         if (estado.grabando) {
             if (estado.grabacionId !== null) {
-                grabacionesCustodiadas.set(estado.grabacionId, {
-                    incidenteId: estado.incidente?.id ?? null,
-                    procedimientoId: estado.procedimiento?.id ?? null,
-                });
+                const destino = destinosDeGrabacion.get(estado.grabacionId) ?? destinoEnPantalla();
+                // El tramo que cierra esta detención llega cuando la cola -y con
+                // ella el mapa de ids- ya se borró: si se grababa sobre un
+                // procedimiento del teléfono que la central ya conoce, se anota
+                // su id ahora.
+                const idDeLaCentral = destino.procedimientoCliente === null ? undefined : (await idsDeCliente())[destino.procedimientoCliente.toLowerCase()];
+
+                grabacionesCustodiadas.set(
+                    estado.grabacionId,
+                    idDeLaCentral === undefined ? destino : { ...destino, procedimientoId: idDeLaCentral, procedimientoCliente: null },
+                );
             }
 
             await detenerGrabacionNativa();
         }
 
+        // `salir()` borra después la cola y, con ella, qué id le dio la central
+        // a cada procedimiento del teléfono: se deja escrito en cada tramo
+        // custodiado mientras todavía se sabe.
+        await fijarDestinosDeAudio();
+
         await guardarCustodia({
             usuario: await huellaDeUsuario(estado.email),
             limite: Date.now() + VENTANA_DE_CUSTODIA_MS,
@@ -3368,6 +3814,10 @@
         marcarGpsDetenido();
 
         await paso(olvidarTodo);
+        // La foto tomada y sin enviar, que también vive en el teléfono: es de
+        // quien se baja del móvil (Ley 21.719). Las retenidas y los ids de
+        // cliente ya se fueron con la cola, en `olvidarTodo`.
+        await paso(olvidarFotoPorEnviar);
         // La instantánea del turno (`instantanea.ts`), antes que el token: dice
         // qué móvil usaba este teléfono, y sin sesión no le sirve a nadie.
         await paso(olvidarInstantanea);
@@ -3450,6 +3900,8 @@
             resumen: null,
             panicoPropio: null,
             fotoPorEnviar: null,
+            fotosRetenidas: [],
+            cierreConPendientes: null,
             miniaturas: {},
             rutaAlIncidente: null,
             desenlace: null,
@@ -3475,6 +3927,9 @@
             pantalla: 'ingreso',
         });
 
+        destinosDeGrabacion.clear();
+        habiaEvidenciaEnLaCola = false;
+
         for (const error of fallos) {
             console.error(error);
         }
@@ -3486,7 +3941,7 @@
      * Lo cierra quien manejó, no la central: es quien tiene el tablero delante, y
      * ese número después no lo reconstruye nadie.
      */
-    async cerrarTurno(): Promise<void> {
+    async cerrarTurno(opciones: { perderLoPendiente?: boolean } = {}): Promise<void> {
         // Un odómetro vacío NO se rechaza aquí: el servidor lo exige solo a los
         // vehículos que llevan odómetro (una bicicleta no) y, si falta, contesta
         // 422 con su mensaje, que sale por el aviso urgente. Rechazarlo en el
@@ -3533,6 +3988,44 @@
                 return;
             }
 
+            // LO QUE NO SALIÓ NO SE BORRA SIN PREGUNTAR. El cierre corre
+            // `salir()`, y `salir()` borra la cola, las fotos retenidas y la
+            // foto sin enviar: sin esta pregunta, un procedimiento o una foto
+            // que esperaban señal desaparecían sin que nadie lo decidiera. El
+            // patrullero ve qué queda y elige: reintentar, o cerrar sabiendo
+            // lo que pierde. El recorrido del GPS no cuenta (su pérdida al
+            // cierre ya estaba decidida) y el audio tampoco se pierde: queda
+            // custodiado 24 h.
+            if (opciones.perderLoPendiente !== true) {
+                const sinEnviar = await accionesDelTurno.evidenciaSinEnviar();
+
+                if (salioDesde(generacion)) {
+                    return;
+                }
+
+                if (sinEnviar.acciones + sinEnviar.fotos > 0) {
+                    // Antes de preguntar, se comprueba que el cierre PODRÍA
+                    // salir. Sin señal no hay nada que decidir: el cierre no
+                    // llega, el turno sigue abierto y no se borra nada. El
+                    // fallo de esta lectura lo avisa el `catch` de abajo, con
+                    // el mismo «Sin señal…» de siempre.
+                    await pedir('turno');
+
+                    if (salioDesde(generacion)) {
+                        return;
+                    }
+
+                    // Sin `aviso`: lo dice `CierreDeTurno`, al lado de los dos
+                    // botones entre los que hay que elegir, y decirlo también
+                    // en la franja de arriba lo anunciaría dos veces.
+                    escribir({ cierreConPendientes: sinEnviar });
+
+                    return;
+                }
+            }
+
+            escribir({ cierreConPendientes: null });
+
             // Con su propio reintento ante un 429: el cierre no se encola, así
             // que si la central pide esperar se espera acá y se vuelve a mandar.
             await pedirEsperandoALaCentral(
@@ -3696,15 +4189,30 @@
                 return;
             }
 
-            escribir({
-                fotoPorEnviar: {
-                    foto,
-                    capturado_en: capturadoEn,
-                    descripcion: '',
-                    latitud: posicion?.lat ?? null,
-                    longitud: posicion?.lng ?? null,
-                },
-            });
+            // El procedimiento pudo cerrarse mientras se esperaba la cámara.
+            const procedimiento = estado.procedimiento;
+
+            if (procedimiento === null) {
+                return;
+            }
+
+            const porEnviar = {
+                foto,
+                capturado_en: capturadoEn,
+                descripcion: '',
+                latitud: posicion?.lat ?? null,
+                longitud: posicion?.lng ?? null,
+                // A qué procedimiento pertenece y con qué clave se envía: las
+                // dos cosas se fijan en la toma y no cambian más.
+                ref: refDelProcedimiento(procedimiento),
+                id_cliente: crypto.randomUUID(),
+            };
+
+            escribir({ fotoPorEnviar: porEnviar });
+
+            // Y al teléfono: en memoria sola, la foto se perdía si Android
+            // mataba la app antes de enviarla.
+            await guardarLaFotoEnElTelefono(porEnviar, generacion);
         } catch (error) {
             await avisar(error, 'simple', generacion);
         }
@@ -3716,12 +4224,20 @@
             return;
         }
 
-        escribir({ fotoPorEnviar: { ...estado.fotoPorEnviar, descripcion: texto.slice(0, MAXIMO_DESCRIPCION_DE_FOTO) } });
+        const descrita = { ...estado.fotoPorEnviar, descripcion: texto.slice(0, MAXIMO_DESCRIPCION_DE_FOTO) };
+
+        escribir({ fotoPorEnviar: descrita });
+        void guardarLaFotoEnElTelefono(descrita, generacionDeSesion());
     },
 
-    /** «Quitar» antes de enviar: sólo en el cliente, no se manda nada. */
+    /**
+     * «Quitar» antes de enviar: sólo en el cliente, no se manda nada. Es el
+     * descarte explícito del patrullero (el botón pide confirmación), así que
+     * también se borra la copia del teléfono.
+     */
     quitarFotoPorEnviar(): void {
         escribir({ fotoPorEnviar: null });
+        void olvidarFotoPorEnviar().catch((error: unknown) => console.error(error));
     },
 
     /**
@@ -3744,22 +4260,54 @@
         try {
             const descripcion = porEnviar.descripcion.trim();
 
-            const datos = (await pedir(`procedimientos/${procedimiento.id}/fotos`, {
-                method: 'POST',
-                body: JSON.stringify({
+            const envio = await enviarEvidencia(
+                // Al procedimiento en que se TOMÓ, no al que haya en pantalla.
+                `procedimientos/${porEnviar.ref ?? refDelProcedimiento(procedimiento)}/fotos`,
+                JSON.stringify({
                     foto: porEnviar.foto,
                     descripcion: descripcion === '' ? null : descripcion,
                     capturado_en: porEnviar.capturado_en,
                     latitud: porEnviar.latitud,
                     longitud: porEnviar.longitud,
                 }),
-            })) as { procedimiento: Procedimiento };
+                generacion,
+                // `conserva`: si la central la rechaza al vaciar la cola, no se
+                // borra; queda retenida hasta que el patrullero decida.
+                { conserva: true, ...(porEnviar.id_cliente === undefined ? {} : { id_cliente: porEnviar.id_cliente }) },
+            );
+
+            if (salioDesde(generacion)) {
+                return;
+            }
+
+            if (envio.como === 'rechazada') {
+                // La foto SIGUE por enviar -en pantalla y en el teléfono-: es
+                // la única copia. El patrullero ve el motivo y decide si la
+                // corrige y reintenta, o la quita.
+                await avisar(envio.error, 'simple', generacion);
+
+                return;
+            }
+
+            if (envio.como === 'perdida') {
+                return;
+            }
+
+            // Llegó a la central o quedó en la cola, que ya la guarda: la copia
+            // de la vista previa sobra, y dejarla la duplicaría en el teléfono.
+            await olvidarFotoPorEnviar();
 
             if (salioDesde(generacion)) {
                 return;
             }
 
-            escribir({ procedimiento: datos.procedimiento, fotoPorEnviar: null });
+            if (envio.como === 'enviada') {
+                escribir({ procedimiento: (envio.datos as { procedimiento: Procedimiento }).procedimiento, fotoPorEnviar: null });
+            } else {
+                escribir({ fotoPorEnviar: null });
+                await ponerElProcedimientoAlDia(generacion);
+            }
+
             vibrar();
         } catch (error) {
             await avisar(error, 'simple', generacion);
@@ -3771,6 +4319,78 @@
     },
 
     /**
+     * Devuelve a la cola una foto que la central había rechazado, y la intenta.
+     * Es el «reintento manual»: nada la reintenta sola.
+     */
+    async reintentarFotoRetenida(id: string): Promise<void> {
+        const generacion = generacionDeSesion();
+
+        try {
+            if (!(await reintentarRetenida(id, generacion)) || salioDesde(generacion)) {
+                return;
+            }
+
+            await refrescarRetenidas();
+            await refrescarPendientes();
+
+            if (salioDesde(generacion)) {
+                return;
+            }
+
+            mostrarAviso(TEXTOS_DE_EVIDENCIA.fotoReintentada);
+
+            await accionesDelTurno.anotarSincronizacion(await sincronizar());
+        } catch (error) {
+            await avisar(error, 'simple', generacion);
+        }
+    },
+
+    /**
+     * Borra del teléfono una foto que la central rechazó. Es el ÚNICO camino
+     * por el que se borra una, y la pantalla lo llama sólo después de que el
+     * patrullero lo confirma.
+     */
+    async descartarFotoRetenida(id: string): Promise<void> {
+        const generacion = generacionDeSesion();
+
+        try {
+            if (!(await borrarRetenida(id, generacion)) || salioDesde(generacion)) {
+                return;
+            }
+
+            await refrescarRetenidas();
+
+            if (!salioDesde(generacion)) {
+                mostrarAviso(TEXTOS_DE_EVIDENCIA.fotoDescartada);
+            }
+        } catch (error) {
+            await avisar(error, 'simple', generacion);
+        }
+    },
+
+    /**
+     * Cuánta evidencia hay en el teléfono que la central todavía no tiene. Es
+     * lo que «Cerrar turno» muestra antes de borrar nada.
+     */
+    async evidenciaSinEnviar(): Promise<PendientesAlCerrar> {
+        const [cola, retenidas, tramos] = await Promise.all([loQueEsperaSenal(), fotosRetenidasEnElTelefono(), leerColaDeAudio()]);
+        const enLaCola = evidenciaEnLaCola(cola);
+
+        return {
+            acciones: enLaCola.acciones,
+            // La foto del cierre del incidente (`foto`) y la del procedimiento
+            // sin enviar (`fotoPorEnviar`) también se van con `salir()`.
+            fotos: enLaCola.fotos + retenidas.length + (estado.fotoPorEnviar !== null ? 1 : 0) + (estado.foto !== null ? 1 : 0),
+            tramos: tramos.length,
+        };
+    },
+
+    /** «Cancelar» en el aviso de cierre con pendientes: el turno sigue abierto y no se borra nada. */
+    cancelarCierreConPendientes(): void {
+        escribir({ cierreConPendientes: null });
+    },
+
+    /**
      * La miniatura de una foto YA subida del procedimiento abierto, como URL
      * `blob:` (F4-42). El GET va por `api.js` con el Bearer en la cabecera,
      * nunca con el token en la URL. Una vez por foto: cada pedido deja una
@@ -4101,6 +4721,8 @@
          * patrullero que su «aceptar» quedó hecho.
          */
         mensajesDescartados?: string[];
+        /** De lo descartado, cuántas fotos quedaron retenidas en el teléfono (`ResultadoDeVaciado.retenidas`). */
+        retenidas?: number;
         /**
          * La generación con la que salió el vaciado (`ResultadoDeVaciado`).
          * Si `salir()` corrió mientras viajaba, el resultado es de quien ya
@@ -4126,6 +4748,10 @@
             return;
         }
 
+        // Antes de releer la cola: si había evidencia de un procedimiento y
+        // este vaciado movió algo, lo que hay en pantalla quedó viejo.
+        const habiaEvidencia = habiaEvidenciaEnLaCola;
+
         await refrescarPendientes();
 
         // `salir()` pudo correr mientras se releía la cola.
@@ -4133,6 +4759,31 @@
             return;
         }
 
+        const retenidas = resultado.retenidas ?? 0;
+
+        if (retenidas > 0) {
+            await refrescarRetenidas();
+        }
+
+        if (habiaEvidencia && (resultado.enviadas > 0 || (resultado.mensajesDescartados ?? []).length > 0)) {
+            // La central ya tiene (o rechazó) lo que se hizo sin señal: se le
+            // pregunta cómo quedó el procedimiento, y eso pisa lo provisional.
+            procedimientoBuscadoEn = null;
+            await accionesDelTurno.retomarProcedimiento().catch(async (error: unknown) => {
+                // Un 401 es la sesión perdida: se corre `salir()` entero, como
+                // en cualquier otra lectura (Ley 21.719). Lo demás no frena nada.
+                if (estadoDelError(error) === 401) {
+                    await avisar(error, 'lectura', generacion);
+                } else {
+                    console.error(error);
+                }
+            });
+        }
+
+        if (salioDesde(generacion)) {
+            return;
+        }
+
         // Un envío aceptado ES una respuesta de la central: sin anotarlo, el
         // chip seguía en «La central no responde» junto a «Se enviaron N
         // acciones…». Sólo con la cola vacía: si el vaciado se cortó con
@@ -4161,6 +4812,11 @@
                 ),
             ];
 
+            // Una foto rechazada NO se borró: se dice dónde quedó y qué hacer.
+            if (retenidas > 0) {
+                frases.push(TEXTOS_DE_EVIDENCIA.fotoRetenida(retenidas));
+            }
+
             escribir({ aviso: frases.join(' '), avisoUrgente: true });
 
             return;
@@ -4222,6 +4878,9 @@
 export const describirFotoPorEnviar = accionesDelTurno.describirFotoPorEnviar;
 export const quitarFotoPorEnviar = accionesDelTurno.quitarFotoPorEnviar;
 export const enviarFotoDelProcedimiento = accionesDelTurno.enviarFotoDelProcedimiento;
+export const reintentarFotoRetenida = accionesDelTurno.reintentarFotoRetenida;
+export const descartarFotoRetenida = accionesDelTurno.descartarFotoRetenida;
+export const cancelarCierreConPendientes = accionesDelTurno.cancelarCierreConPendientes;
 export const miniaturaDeFoto = accionesDelTurno.miniaturaDeFoto;
 export const confirmarPatente = accionesDelTurno.confirmarPatente;
 export const iniciarGrabacion = accionesDelTurno.iniciarGrabacion;
```

**`resources/app-terreno/infraccion.ts`**:

```diff
--- a/resources/app-terreno/infraccion.ts
+++ b/resources/app-terreno/infraccion.ts
@@ -46,6 +46,15 @@
         return false;
     }
 
+    // Abierto sin señal: la central todavía no lo conoce y no hay a qué
+    // procedimiento cursarle la infracción. No se encola: una infracción es un
+    // acto formal que se hace con la central al otro lado.
+    if (procedimiento.por_enviar === true) {
+        mostrarAviso('El procedimiento todavía no llega a la central: espera a que se envíe para cursar la infracción.', true);
+
+        return false;
+    }
+
     const norma = datos.norma.trim();
 
     if (norma === '') {
```

**Las tres ediciones permitidas a dobles y tests existentes** (ninguna cambia lo que el test afirma):

1. El turno usado necesita valor para los dos campos nuevos del estado (lo exige `turno-salir-candado.test.ts`).
2. y 3. Ese turno usado trae fotos sin enviar, así que `cerrarTurno()` ahora preguntaría: los dos tests que cierran con él pasan la confirmación explícita.

**`resources/app-terreno/turno-usado.fixture.ts`**:

```diff
--- a/resources/app-terreno/turno-usado.fixture.ts
+++ b/resources/app-terreno/turno-usado.fixture.ts
@@ -71,6 +71,8 @@
         latitud: -34.0712,
         longitud: -70.7263,
     },
+    fotosRetenidas: [{ id: '0b5d2a4e-6c1f-4e7a-9b3d-2f8a1c4e6b90', motivo: 'La hora de captura es anterior al inicio de tu turno.', descripcion: 'Parlante', capturado_en: '2026-09-20T15:05:00-03:00' }],
+    cierreConPendientes: { acciones: 1, fotos: 1, tramos: 0 },
     miniaturas: { 31: 'blob:https://seguridad.municipalidadgraneros.cl/foto-31' },
     rutaAlIncidente: { incidenteId: 1, distanciaM: 1850, duracionS: 312, posicionDeHaceS: 300 },
     desenlace: 'derivado',
```

**`resources/app-terreno/borrado-al-salir.test.ts`**:

```diff
--- a/resources/app-terreno/borrado-al-salir.test.ts
+++ b/resources/app-terreno/borrado-al-salir.test.ts
@@ -538,7 +538,8 @@
         estadoDeUnTurnoUsado();
         escribir({ odometroFinal: '124580' });
 
-        await accionesDelTurno.cerrarTurno();
+        // El turno usado trae fotos sin enviar: A confirma que cierra igual.
+        await accionesDelTurno.cerrarTurno({ perderLoPendiente: true });
 
         // Entra el patrullero B en el mismo teléfono, con su turno abierto, y
         // resuelve SU incidente: el store es el mismo que dejó A.
```

**`resources/app-terreno/escritura-tras-salir.test.ts`**:

```diff
--- a/resources/app-terreno/escritura-tras-salir.test.ts
+++ b/resources/app-terreno/escritura-tras-salir.test.ts
@@ -373,7 +373,8 @@
     it('cerrarTurno(): un rechazo tardío no pinta su error ni suelta el candado ajeno', async () => {
         servidorQueRetiene((ruta) => ruta === 'turno/cerrar');
 
-        const antes = await carrera(accionesDelTurno.cerrarTurno, 'turno/cerrar', respuesta(422, { message: 'Falta el odómetro.' }));
+        // El turno usado trae fotos sin enviar: se cierra con la confirmación explícita.
+        const antes = await carrera(() => accionesDelTurno.cerrarTurno({ perderLoPendiente: true }), 'turno/cerrar', respuesta(422, { message: 'Falta el odómetro.' }));
 
         expect(leerEstado().aviso).toBe('');
         expect(leerEstado().ocupado).toBe(true);
```

### Paso 3 — verificación (cada comando debe terminar en `exit=0`)

```bash
bash "$S/verificar.sh" evidencia-sin-senal 4 'npx vitest run resources/app-terreno/turno-evidencia-sin-senal.test.ts'
bash "$S/verificar.sh" evidencia-sin-senal 4 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" evidencia-sin-senal 4 'npx tsc --noEmit'
bash "$S/verificar.sh" evidencia-sin-senal 4 'test "$(git diff --name-only HEAD -- "*.test.ts" "*.test.tsx" "*.fixture.ts" | LC_ALL=C sort | tr "\n" " ")" = "resources/app-terreno/borrado-al-salir.test.ts resources/app-terreno/escritura-tras-salir.test.ts resources/app-terreno/turno-usado.fixture.ts "'
```

- El último comando se corre ANTES del commit y comprueba que, de lo ya versionado, sólo se editaron los tres archivos permitidos.
- `turno-panico.test.ts`, `turno-cierre-con-rastro.test.ts`, `turno-galeria.test.ts`, `turno-retomar-procedimiento.test.ts`, `grabacion.test.ts` y `turno-salir-candado.test.ts` tienen que seguir en verde SIN tocarlos.

### Paso 4 — commit

```bash
git add -- resources/app-terreno/turno-evidencia-sin-senal.test.ts
git commit --only -m "fix(app-terreno): la evidencia del procedimiento se encola y el cierre de turno pregunta antes de borrarla

Abrir un procedimiento, cumplir un paso, derivar, cerrar y enviar una foto
salían directo: sin señal o con un 429 sólo quedaba un aviso y lo hecho se
perdía. Ahora van por la cola con una clave que no duplica, la foto sin
enviar se guarda en el teléfono, el audio conserva el destino con que se
empezó a grabar y cerrar el turno muestra lo que falta enviar antes de
borrar nada." -- resources/app-terreno/turno-evidencia-sin-senal.test.ts resources/app-terreno/turno.ts resources/app-terreno/infraccion.ts resources/app-terreno/turno-usado.fixture.ts resources/app-terreno/borrado-al-salir.test.ts resources/app-terreno/escritura-tras-salir.test.ts
```

### Criterios de aceptación

- Sin señal o con un 429, abrir un procedimiento lo deja en la cola y en pantalla como `por_enviar`, con los pasos del catálogo; nunca se ve «Too Many Attempts».
- Sobre ese procedimiento, un paso, una derivación, una foto y el cierre se encolan detrás con `@<uuid>`; un segundo toque en el mismo paso no encola otro.
- Al volver la señal sale todo en orden con el id de la central, la central crea UN procedimiento y UNA foto, y la pantalla queda con lo que la central confirmó.
- Si la respuesta de la apertura o de la foto se pierde, el reintento lleva la misma clave y no duplica.
- Tras reiniciar la app (memoria vacía, teléfono intacto) vuelven el procedimiento pendiente con sus pasos marcados, la foto sin enviar con su hora y descripción, y las fotos retenidas.
- Un 4xx definitivo en el envío directo de la foto la deja por enviar, en pantalla y en el teléfono, con el motivo.
- Una foto encolada y rechazada queda en `fotosRetenidas` con su motivo; sólo `descartarFotoRetenida()` la borra; `reintentarFotoRetenida()` la vuelve a mandar.
- Sin incidente ni procedimiento, `iniciarGrabacion()` no llama al plugin y avisa. Un tramo que llega después de cerrar el procedimiento sube al procedimiento en que se grabó. Un tramo sin destino no se pide ni se borra.
- `cerrarTurno()` con evidencia que no sale no manda `turno/cerrar`, deja `cierreConPendientes` con las cuentas y no borra nada; con `perderLoPendiente` cierra y no queda ninguna imagen en el almacén; sin señal avisa «Sin señal…» y no pregunta; sin pendientes sólo manda `POST turno/cerrar`.
- El recorrido del GPS pendiente no frena el cierre. El audio pendiente se cuenta aparte y sigue custodiado.
- Después de `salir()` no queda en el almacén ninguna clave con `data:image`, `retenida`, `ids-de-cliente` ni `foto-por-enviar`, y `restaurarEvidenciaLocal()` de otro patrullero no trae nada.

## Tarea 5: la pantalla dice qué está pendiente de enviar, lista las fotos rechazadas y pide confirmación para cerrar el turno; CHANGELOG

### Archivos

- `resources/app-terreno/ui/FotosRetenidas.test.tsx` (nuevo)
- `resources/app-terreno/ui/CierreConPendientes.test.tsx` (nuevo)
- `resources/app-terreno/ui/ProcedimientoPendiente.test.tsx` (nuevo)
- `resources/app-terreno/ui/FotosRetenidas.tsx` (nuevo)
- `resources/app-terreno/ui/ProcedimientoAbierto.tsx`
- `resources/app-terreno/ui/CierreDeTurno.tsx`
- `resources/app-terreno/ui/ConfirmarSalida.tsx`
- `resources/app-terreno/ui/PantallaDeTurno.tsx`
- `CHANGELOG.md`

### Paso 1 — los tests, completos, ANTES del código

Crear `resources/app-terreno/ui/FotosRetenidas.test.tsx` con este contenido exacto:

```tsx
import { cleanup, fireEvent, render, screen } from '@testing-library/react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import { sinEnviarAlSalir } from './ConfirmarSalida';
import { FotosRetenidas } from './FotosRetenidas';

afterEach(cleanup);

const FOTOS = [
    { id: 'foto-a', motivo: 'La hora de captura es anterior al inicio de tu turno.', descripcion: 'Parlante en la vereda', capturado_en: '2026-11-17T10:05:00-03:00' },
    { id: 'foto-b', motivo: 'La foto no es una imagen.', descripcion: null, capturado_en: null },
];

function pintar(fotos = FOTOS) {
    const alReintentar = vi.fn();
    const alDescartar = vi.fn();

    render(<FotosRetenidas fotos={fotos} alReintentar={alReintentar} alDescartar={alDescartar} />);

    return { alReintentar, alDescartar };
}

describe('FotosRetenidas', () => {
    it('sin fotos retenidas no dibuja nada', () => {
        const { container } = render(<FotosRetenidas fotos={[]} alReintentar={vi.fn()} alDescartar={vi.fn()} />);

        expect(container.innerHTML).toBe('');
    });

    it('lista cada foto con su descripción, su hora y el motivo del rechazo, en texto', () => {
        pintar();

        expect(screen.getByRole('heading', { level: 2, name: 'Fotos que la central rechazó' })).toBeTruthy();
        expect(screen.getByText('Parlante en la vereda · tomada a las 10:05')).toBeTruthy();
        expect(screen.getByText('Motivo: La hora de captura es anterior al inicio de tu turno.')).toBeTruthy();
        // Sin descripción ni hora, igual se puede nombrar.
        expect(screen.getByText('Foto 2')).toBeTruthy();
        expect(screen.getByText('Motivo: La foto no es una imagen.')).toBeTruthy();
    });

    it('con una sola, el título va en singular', () => {
        pintar([FOTOS[0]]);

        expect(screen.getByRole('heading', { level: 2, name: 'Foto que la central rechazó' })).toBeTruthy();
    });

    it('dice que no se borra sola', () => {
        pintar();

        expect(screen.getByText(/No se borra sola: reinténtala o\s+descártala\./)).toBeTruthy();
    });

    it('«Reintentar» avisa con el id de ESA foto, y su nombre accesible dice cuál', () => {
        const { alReintentar, alDescartar } = pintar();

        fireEvent.click(screen.getByRole('button', { name: 'Reintentar el envío de Parlante en la vereda' }));

        expect(alReintentar).toHaveBeenCalledWith('foto-a');
        expect(alDescartar).not.toHaveBeenCalled();
    });

    it('«Descartar» pide un segundo toque: el primero sólo pregunta', () => {
        const { alDescartar } = pintar();

        fireEvent.click(screen.getByRole('button', { name: 'Descartar Parlante en la vereda' }));

        expect(alDescartar).not.toHaveBeenCalled();
        expect(screen.getByText('¿Borrar esta foto del teléfono? No llegará a la central.')).toBeTruthy();

        fireEvent.click(screen.getByRole('button', { name: 'Sí, descartar' }));

        expect(alDescartar).toHaveBeenCalledTimes(1);
        expect(alDescartar).toHaveBeenCalledWith('foto-a');
    });

    it('«Cancelar» en la pregunta no borra nada y vuelve a ofrecer las dos salidas', () => {
        const { alDescartar } = pintar();

        fireEvent.click(screen.getByRole('button', { name: 'Descartar Parlante en la vereda' }));
        fireEvent.click(screen.getByRole('button', { name: 'Cancelar' }));

        expect(alDescartar).not.toHaveBeenCalled();
        expect(screen.getByRole('button', { name: 'Descartar Parlante en la vereda' })).toBeTruthy();
        expect(screen.getByRole('button', { name: 'Reintentar el envío de Parlante en la vereda' })).toBeTruthy();
    });

    it('todos los controles son botones de verdad: se alcanzan con el teclado', () => {
        pintar();

        for (const boton of screen.getAllByRole('button')) {
            expect(boton.tagName).toBe('BUTTON');
            expect(boton.getAttribute('type')).toBe('button');
        }
    });
});

describe('lo que «Salir del dispositivo» dice que se pierde', () => {
    it('cuenta también las fotos retenidas', () => {
        expect(sinEnviarAlSalir({ pendientes: 2, foto: null, fotoPorEnviar: null, fotosRetenidas: FOTOS, fotoOdometro: null })).toBe(4);
    });

    it('sin el campo (un store anterior) cuenta lo de siempre', () => {
        expect(sinEnviarAlSalir({ pendientes: 2, foto: null, fotoOdometro: null })).toBe(2);
    });
});
```

Crear `resources/app-terreno/ui/CierreConPendientes.test.tsx` con este contenido exacto:

```tsx
import { cleanup, fireEvent, render, screen } from '@testing-library/react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import { CierreDeTurno } from './CierreDeTurno';

afterEach(cleanup);

function pintar(parche: Partial<Parameters<typeof CierreDeTurno>[0]> = {}) {
    const acciones = {
        alAbrir: vi.fn(),
        alCancelar: vi.fn(),
        alEscribirOdometro: vi.fn(),
        alAdjuntarFoto: vi.fn(),
        alConfirmar: vi.fn(),
        alCerrarIgual: vi.fn(),
    };

    render(
        <CierreDeTurno
            cerrando
            odometro="124580"
            fotoDelTablero={null}
            ocupado={false}
            camaraDisponible
            sinConexion={false}
            pendientes={{ acciones: 2, fotos: 1, tramos: 0 }}
            {...acciones}
            {...parche}
        />,
    );

    return acciones;
}

describe('CierreDeTurno con evidencia sin enviar', () => {
    it('dice cuánto queda y qué pasa si se cierra, en un aviso que se anuncia solo', () => {
        pintar();

        const aviso = screen.getByRole('alert');

        expect(aviso.textContent).toBe(
            'No se pudo enviar todo a la central: 2 acciones y 1 foto sin enviar. Si cierras el turno ahora se borran de este teléfono y no llegan.',
        );
    });

    it('aclara que el audio pendiente no se pierde', () => {
        pintar({ pendientes: { acciones: 1, fotos: 0, tramos: 2 } });

        expect(screen.getByRole('alert').textContent).toContain('Los 2 tramos de audio pendientes no se pierden');
    });

    it('ya no ofrece «Confirmar cierre»: ofrece reintentar, cerrar igual y cancelar', () => {
        pintar();

        expect(screen.queryByRole('button', { name: 'Confirmar cierre' })).toBeNull();
        expect(screen.getAllByRole('button').map((boton) => boton.textContent)).toEqual([
            'Foto del tablero',
            'Reintentar el envío',
            'Cerrar igual y perder lo pendiente',
            'Cancelar',
        ]);
    });

    it('«Reintentar el envío» vuelve a intentar el cierre normal, que no borra nada', () => {
        const { alConfirmar, alCerrarIgual } = pintar();

        fireEvent.click(screen.getByRole('button', { name: 'Reintentar el envío' }));

        expect(alConfirmar).toHaveBeenCalledTimes(1);
        expect(alCerrarIgual).not.toHaveBeenCalled();
    });

    it('«Cerrar igual» es una acción aparte, y queda descrita por el aviso de lo que se pierde', () => {
        const { alConfirmar, alCerrarIgual } = pintar();
        const boton = screen.getByRole('button', { name: 'Cerrar igual y perder lo pendiente' });

        expect(boton.getAttribute('aria-describedby')).toBe('cierre-aviso-pendientes');
        expect(document.getElementById('cierre-aviso-pendientes')).toBe(screen.getByRole('alert'));

        fireEvent.click(boton);

        expect(alCerrarIgual).toHaveBeenCalledTimes(1);
        expect(alConfirmar).not.toHaveBeenCalled();
    });

    it('con una acción en vuelo los dos botones que cierran quedan apagados', () => {
        pintar({ ocupado: true });

        expect((screen.getByRole('button', { name: 'Reintentar el envío' }) as HTMLButtonElement).disabled).toBe(true);
        expect((screen.getByRole('button', { name: 'Cerrar igual y perder lo pendiente' }) as HTMLButtonElement).disabled).toBe(true);
        expect((screen.getByRole('button', { name: 'Cancelar' }) as HTMLButtonElement).disabled).toBe(false);
    });

    it('Esc cancela, igual que el botón', () => {
        const { alCancelar } = pintar();

        fireEvent.keyDown(screen.getByLabelText('Odómetro del tablero (km)'), { key: 'Escape' });

        expect(alCancelar).toHaveBeenCalledTimes(1);
    });

    it('sin pendientes la pantalla es la de siempre', () => {
        pintar({ pendientes: null });

        expect(screen.queryByRole('alert')).toBeNull();
        expect(screen.getByRole('button', { name: 'Confirmar cierre' })).toBeTruthy();
        expect(screen.queryByRole('button', { name: 'Cerrar igual y perder lo pendiente' })).toBeNull();
    });

    it('sin la acción de cerrar igual no se ofrece: un llamador anterior no cambia', () => {
        pintar({ alCerrarIgual: undefined });

        expect(screen.getByRole('button', { name: 'Confirmar cierre' })).toBeTruthy();
        expect(screen.queryByRole('alert')).toBeNull();
    });
});
```

Crear `resources/app-terreno/ui/ProcedimientoPendiente.test.tsx` con este contenido exacto:

```tsx
import { cleanup, fireEvent, render, screen } from '@testing-library/react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import type { ProcedimientoEnPantalla } from '../procedimiento-pendiente';
import { ProcedimientoAbierto } from './ProcedimientoAbierto';

afterEach(cleanup);

const BASE: ProcedimientoEnPantalla = {
    id: 9,
    folio: 'PRO-0009',
    tipo: 'Ruidos molestos',
    permite_infraccion: true,
    estado: 'en_curso',
    estado_label: 'En curso',
    relato: null,
    direccion: null,
    iniciado_en: '2026-11-17T10:00:00-03:00',
    cerrado_en: null,
    pasos: [
        { id: 7, nombre: 'Identificar al responsable', obligatorio: true, cumplido: false, observacion: null },
        { id: 8, nombre: 'Medir el ruido', obligatorio: false, cumplido: false, observacion: null },
    ],
    derivaciones: [],
    infracciones: 0,
    fotos: 0,
    galeria: [],
    patentes: [],
};

function pintar(procedimiento: ProcedimientoEnPantalla, esMixto = true) {
    const alCumplirPaso = vi.fn();

    render(
        <ProcedimientoAbierto
            procedimiento={procedimiento}
            ocupado={false}
            relato=""
            derivandoA=""
            motivoDerivacion=""
            esMixto={esMixto}
            camaraDisponible
            alCumplirPaso={alCumplirPaso}
            alAdjuntarFoto={vi.fn()}
            alElegirUnidad={vi.fn()}
            alEscribirMotivo={vi.fn()}
            alDerivar={vi.fn()}
            alEscribirRelato={vi.fn()}
            alCerrar={vi.fn()}
            alCursarInfraccion={vi.fn()}
        />,
    );

    return { alCumplirPaso };
}

describe('ProcedimientoAbierto con cosas por enviar', () => {
    it('abierto sin señal: dice «Pendiente de enviar» con palabras y no muestra un folio que no existe', () => {
        pintar({ ...BASE, id: 0, folio: '', por_enviar: true, id_cliente: '3f6c1b1e-8a52-4a0e-9d57-6b1f0f6f2a11' });

        const estado = screen.getAllByRole('status').find((region) => /Pendiente de enviar/.test(region.textContent ?? ''));

        expect(estado?.textContent).toBe(
            'Pendiente de enviar: quedó guardado en el teléfono y se envía solo a la central. Puedes seguir trabajando en él.',
        );
        expect(document.querySelector('.procedimiento__folio')).toBeNull();
    });

    it('confirmado por la central: muestra el folio y no dice «pendiente»', () => {
        pintar(BASE);

        expect(screen.getByText('PRO-0009')).toBeTruthy();
        expect(screen.queryByText(/Pendiente de enviar/)).toBeNull();
    });

    it('un paso cumplido sin señal se lee «Cumplido · por enviar» y deja de ser un botón', () => {
        const { alCumplirPaso } = pintar({
            ...BASE,
            pasos: [
                { ...BASE.pasos[0], cumplido: true, por_enviar: true },
                { ...BASE.pasos[1], cumplido: true },
            ],
        });

        expect(screen.getByText('Cumplido · por enviar')).toBeTruthy();
        expect(screen.getByText('Cumplido')).toBeTruthy();
        expect(screen.queryByRole('button', { name: /Identificar al responsable/ })).toBeNull();
        expect(alCumplirPaso).not.toHaveBeenCalled();
    });

    it('un paso sin cumplir sigue siendo un botón que avisa', () => {
        const { alCumplirPaso } = pintar({ ...BASE, id: 0, folio: '', por_enviar: true });

        fireEvent.click(screen.getByRole('button', { name: /Identificar al responsable/ }));

        expect(alCumplirPaso).toHaveBeenCalledTimes(1);
    });

    it('dice cuántas fotos esperan en el teléfono, en singular y en plural', () => {
        pintar({ ...BASE, fotos_por_enviar: 1 });
        expect(screen.getByText('1 foto guardada en el teléfono: se envía sola a la central.')).toBeTruthy();

        cleanup();

        pintar({ ...BASE, fotos_por_enviar: 3 });
        expect(screen.getByText('3 fotos guardadas en el teléfono: se envían solas a la central.')).toBeTruthy();
    });

    it('sin fotos esperando no dice nada de fotos guardadas', () => {
        pintar(BASE);

        expect(screen.queryByText(/guardada en el teléfono|guardadas en el teléfono/)).toBeNull();
    });

    it('una derivación hecha sin señal se marca «(por enviar)»', () => {
        pintar({
            ...BASE,
            derivaciones: [
                { unidad: 'samu', unidad_label: 'SAMU', motivo: 'Lesionado', folio_externo: null },
                { unidad: 'carabineros', unidad_label: 'Carabineros', motivo: 'Riña', folio_externo: null, por_enviar: true },
            ],
        });

        expect(screen.getByText('Derivado a: SAMU, Carabineros (por enviar)')).toBeTruthy();
    });

    it('abierto sin señal no ofrece cursar una infracción: la central todavía no lo conoce', () => {
        pintar({ ...BASE, id: 0, folio: '', por_enviar: true });

        expect(screen.queryByText(/infracci/i)).toBeNull();
    });

    it('confirmado por la central y en turno mixto, la infracción sigue donde estaba', () => {
        pintar(BASE);

        expect(screen.queryAllByText(/infracci/i).length).toBeGreaterThan(0);
    });
});
```

Registrar el rojo:

```bash
bash "$S/verificar.sh" evidencia-sin-senal 5 --rojo 'npx vitest run resources/app-terreno/ui/FotosRetenidas.test.tsx resources/app-terreno/ui/CierreConPendientes.test.tsx resources/app-terreno/ui/ProcedimientoPendiente.test.tsx'
```

### Paso 2 — el código

- No se agrega CSS: los componentes usan clases que ya existen (`campo__ayuda`, `texto-aviso`, `texto-peligro`, `aviso`, `pila`, `pasos`, `fila-entre`, `fila-de-estado__titulo`).
- Accesibilidad (WCAG 2.2 AA), que los tests comprueban:
  - «Pendiente de enviar», «Cumplido · por enviar» y «(por enviar)» se dicen con TEXTO, no sólo con color.
  - El aviso de cierre con pendientes es `role="alert"` y describe (`aria-describedby`) al botón que borra.
  - «Descartar» pide un segundo toque; el nombre accesible de cada botón dice de qué foto se trata y contiene su texto visible.
  - Todo es `<button type="button">`: se alcanza y se acciona con el teclado.

Crear `resources/app-terreno/ui/FotosRetenidas.tsx` con este contenido exacto:

```tsx
import { useState } from 'react';
import type { FotoRetenida } from '../turno';
import { Boton } from './Boton';
import { Seccion } from './Seccion';

/** La hora de la toma, como la lee quien está en la calle; vacío si no se conoce. */
function horaDeLaToma(capturadoEn: string | null): string {
    if (capturadoEn === null) {
        return '';
    }

    const fecha = new Date(capturadoEn);

    return Number.isNaN(fecha.getTime()) ? '' : fecha.toLocaleTimeString('es-CL', { hour: '2-digit', minute: '2-digit', hourCycle: 'h23' });
}

/**
 * Las fotos que la central RECHAZÓ y que siguen guardadas en el teléfono.
 *
 * Una foto rechazada no se borra sola: es la única copia de una evidencia. Acá
 * se ve por qué la rechazaron y se decide, una por una: «Reintentar» la
 * devuelve a la cola; «Descartar» la borra del teléfono, y por eso pide un
 * segundo toque. No muestra la imagen: lo que identifica a la foto es su
 * descripción y la hora en que se tomó.
 *
 * Va en su propia sección y no dentro del procedimiento abierto: la foto puede
 * seguir retenida cuando ese procedimiento ya se cerró.
 */
export function FotosRetenidas({
    fotos,
    alReintentar,
    alDescartar,
}: {
    fotos: FotoRetenida[];
    alReintentar: (id: string) => void;
    alDescartar: (id: string) => void;
}) {
    const [confirmando, setConfirmando] = useState<string | null>(null);

    if (fotos.length === 0) {
        return null;
    }

    return (
        <Seccion tono="aviso" titulo={fotos.length === 1 ? 'Foto que la central rechazó' : 'Fotos que la central rechazó'}>
            <p className="campo__ayuda">
                {fotos.length === 1 ? 'Sigue guardada en este teléfono.' : 'Siguen guardadas en este teléfono.'} No se borra sola: reinténtala o
                descártala.
            </p>

            <ul className="pasos">
                {fotos.map((foto, indice) => {
                    const hora = horaDeLaToma(foto.capturado_en);
                    const nombre = foto.descripcion !== null && foto.descripcion.trim() !== '' ? foto.descripcion : `Foto ${indice + 1}`;

                    return (
                        <li key={foto.id} className="pila">
                            <p className="fila-de-estado__titulo">
                                {nombre}
                                {hora === '' ? '' : ` · tomada a las ${hora}`}
                            </p>
                            <p className="campo__ayuda texto-peligro">Motivo: {foto.motivo}</p>

                            {confirmando === foto.id ? (
                                <div className="fila-entre">
                                    <p className="campo__ayuda texto-peligro">¿Borrar esta foto del teléfono? No llegará a la central.</p>
                                    <div className="pila">
                                        <Boton
                                            variante="peligro"
                                            chico
                                            onClick={() => {
                                                alDescartar(foto.id);
                                                setConfirmando(null);
                                            }}
                                        >
                                            Sí, descartar
                                        </Boton>
                                        <Boton variante="contorno" chico onClick={() => setConfirmando(null)}>
                                            Cancelar
                                        </Boton>
                                    </div>
                                </div>
                            ) : (
                                <div className="pila">
                                    <Boton variante="contorno" aria-label={`Reintentar el envío de ${nombre}`} onClick={() => alReintentar(foto.id)}>
                                        Reintentar
                                    </Boton>
                                    <Boton variante="fantasma" aria-label={`Descartar ${nombre}`} onClick={() => setConfirmando(foto.id)}>
                                        Descartar
                                    </Boton>
                                </div>
                            )}
                        </li>
                    );
                })}
            </ul>
        </Seccion>
    );
}
```

**`resources/app-terreno/ui/ProcedimientoAbierto.tsx`**:

```diff
--- a/resources/app-terreno/ui/ProcedimientoAbierto.tsx
+++ b/resources/app-terreno/ui/ProcedimientoAbierto.tsx
@@ -111,7 +111,15 @@
         <div className="pila">
             <div>
                 <p className="incidente__tipo">{procedimiento.tipo}</p>
-                <p className="folio procedimiento__folio">{procedimiento.folio}</p>
+                {procedimiento.por_enviar === true ? (
+                    // Se abrió sin señal: todavía no tiene folio. Se dice con
+                    // palabras -no sólo con color- y en una región `status`.
+                    <p className="campo__ayuda texto-aviso" role="status">
+                        Pendiente de enviar: quedó guardado en el teléfono y se envía solo a la central. Puedes seguir trabajando en él.
+                    </p>
+                ) : (
+                    <p className="folio procedimiento__folio">{procedimiento.folio}</p>
+                )}
             </div>
 
             <div>
@@ -147,7 +155,7 @@
                                     {paso.nombre}
                                     {paso.obligatorio ? '' : ' (opcional)'}
                                 </span>
-                                <span className="paso__estado">Cumplido</span>
+                                <span className="paso__estado">{paso.por_enviar === true ? 'Cumplido · por enviar' : 'Cumplido'}</span>
                             </div>
                         ) : (
                             <button type="button" className="paso" onClick={() => alCumplirPaso(paso)}>
@@ -198,6 +206,14 @@
                 <p className="campo__ayuda">La cámara solo funciona en la app instalada.</p>
             )}
 
+            {(procedimiento.fotos_por_enviar ?? 0) > 0 ? (
+                <p className="campo__ayuda" role="status">
+                    {procedimiento.fotos_por_enviar === 1
+                        ? '1 foto guardada en el teléfono: se envía sola a la central.'
+                        : `${procedimiento.fotos_por_enviar} fotos guardadas en el teléfono: se envían solas a la central.`}
+                </p>
+            ) : null}
+
             {cargarMiniatura && galeria.length > 0 ? <GaleriaDelProcedimiento fotos={galeria} cargar={cargarMiniatura} /> : null}
 
             <Desplegable titulo="Derivar a otra unidad" abierto={derivacionAbierta} alCambiar={setDerivacionAbierta}>
@@ -262,12 +278,16 @@
 
             {procedimiento.derivaciones.length > 0 ? (
                 <p className="campo__ayuda">
-                    Derivado a: {procedimiento.derivaciones.map((derivacion) => derivacion.unidad_label).join(', ')}
+                    Derivado a:{' '}
+                    {procedimiento.derivaciones
+                        .map((derivacion) => (derivacion.por_enviar === true ? `${derivacion.unidad_label} (por enviar)` : derivacion.unidad_label))
+                        .join(', ')}
                 </p>
             ) : null}
 
             <SeccionDeInfraccion
-                permite={procedimiento.permite_infraccion}
+                // Abierto sin señal, la central todavía no lo conoce: no hay a qué cursarle una infracción.
+                permite={procedimiento.permite_infraccion && procedimiento.por_enviar !== true}
                 esMixto={esMixto}
                 cursadas={procedimiento.infracciones}
                 folio={procedimiento.folio}
```

**`resources/app-terreno/ui/CierreDeTurno.tsx`**:

```diff
--- a/resources/app-terreno/ui/CierreDeTurno.tsx
+++ b/resources/app-terreno/ui/CierreDeTurno.tsx
@@ -1,4 +1,5 @@
 import { useEffect, useRef, type KeyboardEvent } from 'react';
+import { TEXTOS_DE_EVIDENCIA, type PendientesAlCerrar } from '../procedimiento-pendiente';
 import { Boton } from './Boton';
 import { IconoCamara, IconoEncendido, IconoVisto } from './iconos';
 import { Seccion } from './Seccion';
@@ -27,6 +28,12 @@
  * se atiende la prop. El motivo queda asociado al botón por `aria-describedby`
  * (no sólo por el `role="alert"` que ya lo anuncia al montarse): quien llegue
  * al botón apagado por tabulación, sin haber oído el aviso, también lo escucha.
+ *
+ * CON EVIDENCIA SIN ENVIAR (`pendientes`), el cierre no sale: cerrar el turno
+ * borra del teléfono lo que no llegó a la central. Se dice cuánto queda y se
+ * ofrecen las dos salidas, en ese orden: «Reintentar el envío», que no borra
+ * nada, y «Cerrar igual y perder lo pendiente», en rojo y descrita por el
+ * mismo aviso. Sin `pendientes` la pantalla es la de siempre.
  */
 export function CierreDeTurno({
     cerrando,
@@ -35,11 +42,13 @@
     ocupado,
     camaraDisponible,
     sinConexion,
+    pendientes = null,
     alAbrir,
     alCancelar,
     alEscribirOdometro,
     alAdjuntarFoto,
     alConfirmar,
+    alCerrarIgual,
 }: {
     cerrando: boolean;
     odometro: string;
@@ -49,11 +58,15 @@
     camaraDisponible: boolean;
     /** Sin señal no hay a quién mandarle el cierre (F4-57). */
     sinConexion?: boolean;
+    /** Lo que no se pudo enviar y se perdería al cerrar; null si no hay nada que decidir. */
+    pendientes?: PendientesAlCerrar | null;
     alAbrir: () => void;
     alCancelar: () => void;
     alEscribirOdometro: (valor: string) => void;
     alAdjuntarFoto: () => void;
     alConfirmar: () => void;
+    /** Cerrar aunque se pierda lo pendiente: sólo se ofrece con `pendientes`. */
+    alCerrarIgual?: () => void;
 }) {
     const botonDeApertura = useRef<HTMLButtonElement>(null);
     const campoDeOdometro = useRef<HTMLInputElement>(null);
@@ -126,19 +139,49 @@
                     <p className="campo__ayuda">La cámara solo funciona en la app instalada.</p>
                 )}
 
-                <div className="pila">
-                    <Boton
-                        variante="ok"
-                        disabled={ocupado || sinConexion}
-                        aria-describedby={sinConexion ? 'cierre-aviso-sin-conexion' : undefined}
-                        onClick={alConfirmar}
-                    >
-                        Confirmar cierre
-                    </Boton>
-                    <Boton variante="fantasma" onClick={alCancelar}>
-                        Cancelar
-                    </Boton>
-                </div>
+                {pendientes !== null && alCerrarIgual ? (
+                    <p id="cierre-aviso-pendientes" className="aviso" role="alert">
+                        {TEXTOS_DE_EVIDENCIA.cierreConPendientes(pendientes)}
+                    </p>
+                ) : null}
+
+                {pendientes !== null && alCerrarIgual ? (
+                    <div className="pila">
+                        <Boton
+                            variante="ok"
+                            disabled={ocupado || sinConexion}
+                            aria-describedby={sinConexion ? 'cierre-aviso-sin-conexion' : undefined}
+                            onClick={alConfirmar}
+                        >
+                            Reintentar el envío
+                        </Boton>
+                        <Boton
+                            variante="peligro"
+                            disabled={ocupado || sinConexion}
+                            aria-describedby="cierre-aviso-pendientes"
+                            onClick={alCerrarIgual}
+                        >
+                            Cerrar igual y perder lo pendiente
+                        </Boton>
+                        <Boton variante="fantasma" onClick={alCancelar}>
+                            Cancelar
+                        </Boton>
+                    </div>
+                ) : (
+                    <div className="pila">
+                        <Boton
+                            variante="ok"
+                            disabled={ocupado || sinConexion}
+                            aria-describedby={sinConexion ? 'cierre-aviso-sin-conexion' : undefined}
+                            onClick={alConfirmar}
+                        >
+                            Confirmar cierre
+                        </Boton>
+                        <Boton variante="fantasma" onClick={alCancelar}>
+                            Cancelar
+                        </Boton>
+                    </div>
+                )}
             </div>
         </Seccion>
     );
```

**`resources/app-terreno/ui/ConfirmarSalida.tsx`**:

```diff
--- a/resources/app-terreno/ui/ConfirmarSalida.tsx
+++ b/resources/app-terreno/ui/ConfirmarSalida.tsx
@@ -17,12 +17,15 @@
     pendientes: number;
     foto: string | null;
     fotoPorEnviar?: unknown;
+    /** Las fotos que la central rechazó y siguen en el teléfono: `salir()` también las borra. */
+    fotosRetenidas?: unknown[];
     fotoOdometro: string | null;
 }): number {
     return (
         estado.pendientes +
         (estado.foto !== null ? 1 : 0) +
         ((estado.fotoPorEnviar ?? null) !== null ? 1 : 0) +
+        (estado.fotosRetenidas ?? []).length +
         (estado.fotoOdometro !== null ? 1 : 0)
     );
 }
```

**`resources/app-terreno/ui/PantallaDeTurno.tsx`**:

```diff
--- a/resources/app-terreno/ui/PantallaDeTurno.tsx
+++ b/resources/app-terreno/ui/PantallaDeTurno.tsx
@@ -9,6 +9,7 @@
     adjuntarFotoOdometro,
     alternarDisponibilidad,
     alternarRonda,
+    cancelarCierreConPendientes,
     cerrarAcuse,
     cerrarPrimeraVez,
     cerrarProcedimiento,
@@ -17,6 +18,7 @@
     confirmarPatente,
     cumplirPaso,
     derivarProcedimiento,
+    descartarFotoRetenida,
     describirFotoPorEnviar,
     deshacerRespuestaRapida,
     detenerDictado,
@@ -35,6 +37,7 @@
     miniaturaDeFoto,
     precargarChecklistDeSalida,
     quitarFotoPorEnviar,
+    reintentarFotoRetenida,
     resolver,
     salir,
     usarRespuestaRapida,
@@ -50,6 +53,7 @@
 import { EstadoDeAvisos } from './EstadoDeAvisos';
 import { useCamaraDisponible } from './hooks';
 import { EstadoDelGps } from './EstadoDelGps';
+import { FotosRetenidas } from './FotosRetenidas';
 import { IncidenteAsignado } from './IncidenteAsignado';
 import { LlamarALaCentral } from './LlamarALaCentral';
 import { LoDeHoy, type ResumenDeHoy } from './LoDeHoy';
@@ -325,6 +329,17 @@
             />
 
             {/*
+             * Las fotos que la central rechazó: fuera del procedimiento, porque
+             * siguen acá aunque ese procedimiento ya se haya cerrado. `?? []`:
+             * un store de un APK anterior (o el doble de los tests) no trae el campo.
+             */}
+            <FotosRetenidas
+                fotos={estado.fotosRetenidas ?? []}
+                alReintentar={(id) => void reintentarFotoRetenida(id)}
+                alDescartar={(id) => void descartarFotoRetenida(id)}
+            />
+
+            {/*
              * Veraz y no `!== null`: un store de un APK anterior (o el doble de
              * los tests) puede no tener el campo, y ahí no hay sección.
              */}
@@ -341,11 +356,17 @@
                 ocupado={estado.ocupado}
                 camaraDisponible={camaraDisponible}
                 sinConexion={sinConexion}
+                // `?? null`: un store de un APK anterior (o el doble de los tests) no trae el campo.
+                pendientes={estado.cierreConPendientes ?? null}
                 alAbrir={() => escribir({ cerrandoTurno: true })}
-                alCancelar={() => escribir({ cerrandoTurno: false })}
+                alCancelar={() => {
+                    cancelarCierreConPendientes();
+                    escribir({ cerrandoTurno: false });
+                }}
                 alEscribirOdometro={(valor) => escribir({ odometroFinal: valor })}
                 alAdjuntarFoto={() => void adjuntarFotoOdometro()}
                 alConfirmar={() => void cerrarTurno()}
+                alCerrarIgual={() => void cerrarTurno({ perderLoPendiente: true })}
             />
 
             {/*
```

**`CHANGELOG.md`**: agregar esta entrada como PRIMERA viñeta de `### Corregido`, bajo `## [Sin publicar]` (dejando una línea en blanco después), sin tocar ninguna otra:

```markdown
- **Lo que la patrulla hace sin señal en un procedimiento ya no se pierde.** Abrir un procedimiento, cumplir un paso,
  derivar, cerrarlo y enviar una foto salían directo a la central: sin cobertura, o con el cupo agotado, la app sólo
  mostraba un aviso y lo hecho desaparecía (visto en producción el 17-nov-2026). Ahora esas cinco acciones van por la
  cola del teléfono, cada una con una clave que la central reconoce si se reenvía, así que repetir no duplica. Un
  procedimiento abierto sin señal se ve «Pendiente de enviar» y se puede seguir trabajando en él; al volver la señal
  sale todo en orden. La foto tomada y sin enviar se guarda en el teléfono y sobrevive a un reinicio de la app; si la
  central la rechaza no se borra: queda en «Fotos que la central rechazó» hasta que el patrullero la reintente o la
  descarte. El audio conserva el incidente o procedimiento con que se empezó a grabar, y un tramo sin destino se
  conserva y se avisa en vez de descartarse. «Cerrar turno» intenta enviar lo pendiente y, si algo no sale, muestra
  cuántas acciones y fotos quedan y pide confirmación antes de borrarlas; el audio pendiente sigue custodiado 24
  horas. El servidor no cambia: ya reconocía la clave de reenvío en esas rutas. Llega a los teléfonos con el próximo
  APK. Sigue igual: la evidencia de un patrullero se borra del teléfono al cerrar sesión. Candados:
  `tests/Feature/EvidenciaSinSenalIdempotenteTest.php`, `resources/app-terreno/evidencia-en-cola.test.ts`,
  `resources/app-terreno/audio-sin-destino.test.ts`, `resources/app-terreno/procedimiento-pendiente.test.ts`,
  `resources/app-terreno/foto-por-enviar.test.ts`, `resources/app-terreno/turno-evidencia-sin-senal.test.ts`.
```

### Paso 3 — verificación (cada comando debe terminar en `exit=0`)

```bash
bash "$S/verificar.sh" evidencia-sin-senal 5 'npx vitest run resources/app-terreno/ui/FotosRetenidas.test.tsx resources/app-terreno/ui/CierreConPendientes.test.tsx resources/app-terreno/ui/ProcedimientoPendiente.test.tsx'
bash "$S/verificar.sh" evidencia-sin-senal 5 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" evidencia-sin-senal 5 'npx tsc --noEmit'
bash "$S/verificar.sh" evidencia-sin-senal 5 'grep -q "Lo que la patrulla hace sin señal en un procedimiento ya no se pierde" CHANGELOG.md'
bash "$S/verificar.sh" evidencia-sin-senal 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DocumentacionAlDiaTest.php tests/Feature/ContratoDeTiposDeProcedimientoTest.php tests/Feature/ContratoDeTiposDeTerrenoTest.php tests/Unit/TerrenoUnidadesDeDerivacionTest.php'
bash "$S/verificar.sh" evidencia-sin-senal 5 'test -z "$(git status --porcelain -- resources/app-terreno/ui/terreno.css)"'
```

- `sin-guion.test.tsx`, `sin-voseo.test.ts`, `sin-color-solo.test.tsx`, `PantallaDeTurno.test.tsx`, `CierreDeTurno.test.tsx`, `ConfirmarSalida.test.tsx` y `ProcedimientoAbierto.test.tsx` tienen que seguir en verde SIN tocarlos.

### Paso 4 — commit

```bash
git add -- resources/app-terreno/ui/FotosRetenidas.test.tsx resources/app-terreno/ui/CierreConPendientes.test.tsx resources/app-terreno/ui/ProcedimientoPendiente.test.tsx resources/app-terreno/ui/FotosRetenidas.tsx
git commit --only -m "fix(app-terreno): la pantalla muestra lo pendiente de enviar y las fotos rechazadas

El procedimiento abierto sin señal se lee «Pendiente de enviar», cada paso
y derivación hechos sin cobertura dicen «por enviar», las fotos que la
central rechazó se listan con su motivo para reintentarlas o descartarlas,
y cerrar el turno con evidencia sin enviar muestra cuánto se perdería y
pide confirmación." -- resources/app-terreno/ui/FotosRetenidas.test.tsx resources/app-terreno/ui/CierreConPendientes.test.tsx resources/app-terreno/ui/ProcedimientoPendiente.test.tsx resources/app-terreno/ui/FotosRetenidas.tsx resources/app-terreno/ui/ProcedimientoAbierto.tsx resources/app-terreno/ui/CierreDeTurno.tsx resources/app-terreno/ui/ConfirmarSalida.tsx resources/app-terreno/ui/PantallaDeTurno.tsx CHANGELOG.md
```

### Criterios de aceptación

- Un procedimiento `por_enviar` muestra «Pendiente de enviar: …» en una región `status`, no muestra folio y no ofrece cursar infracción.
- Un paso `por_enviar` se lee «Cumplido · por enviar» y no es un botón; una derivación `por_enviar` se lee «(por enviar)»; con fotos en cola se dice cuántas.
- `FotosRetenidas` no dibuja nada sin fotos; con fotos muestra descripción, hora, motivo, «Reintentar» y «Descartar» (este último con segundo toque).
- `CierreDeTurno` con `pendientes` muestra el aviso (`role="alert"`) y los botones «Reintentar el envío», «Cerrar igual y perder lo pendiente» y «Cancelar»; sin `pendientes` es la pantalla de siempre.
- `sinEnviarAlSalir()` cuenta también las fotos retenidas.
- `CHANGELOG.md` tiene la entrada nueva y ninguna otra línea cambió.
- `resources/app-terreno/ui/terreno.css` queda intacto.

## Verificación final

Después del commit de la Tarea 5, correr uno por uno (cada uno debe terminar en `exit=0`):

```bash
bash "$S/verificar.sh" evidencia-sin-senal final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD"'
bash "$S/verificar.sh" evidencia-sin-senal final 'npx vitest run'
bash "$S/verificar.sh" evidencia-sin-senal final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" evidencia-sin-senal final 'npx tsc --noEmit'
bash "$S/verificar.sh" evidencia-sin-senal final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" evidencia-sin-senal final './vendor/bin/pint --test'
bash "$S/verificar.sh" evidencia-sin-senal final 'red-team-fuzzer --base <<BASE>> .'
bash "$S/verificar.sh" evidencia-sin-senal final 'universal-pattern-detector --with-semgrep --base <<BASE>> .'
bash "$S/verificar.sh" evidencia-sin-senal final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|node_modules/|public/build/)")"'
bash "$S/verificar.sh" evidencia-sin-senal final 'test -z "$(git diff --name-only <<BASE>> -- app routes config database bootstrap android)"'
bash "$S/verificar.sh" evidencia-sin-senal final 'test "$(git diff --name-only <<BASE>> -- "*.test.ts" "*.test.tsx" tests | LC_ALL=C sort | tr "\n" " ")" = "resources/app-terreno/audio-sin-destino.test.ts resources/app-terreno/borrado-al-salir.test.ts resources/app-terreno/escritura-tras-salir.test.ts resources/app-terreno/evidencia-en-cola.test.ts resources/app-terreno/foto-por-enviar.test.ts resources/app-terreno/procedimiento-pendiente.test.ts resources/app-terreno/turno-evidencia-sin-senal.test.ts resources/app-terreno/ui/CierreConPendientes.test.tsx resources/app-terreno/ui/FotosRetenidas.test.tsx resources/app-terreno/ui/ProcedimientoPendiente.test.tsx tests/Feature/EvidenciaSinSenalIdempotenteTest.php "'
```

- `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD"` sin archivos corre la suite Pest completa, igual que en el plan del rastro. Si la máquina está corta de memoria, se espera a que termine otro carril: no se parte la suite ni se excluyen tests.
- `npx vitest run` es lo mismo que `npm run test:js`. Bajo carga, algún caso ajeno a este cambio puede pasarse de su plazo: si falla un archivo que este plan no toca y pasa corrido solo, se anota en `reporte.md` y se vuelve a correr `npx vitest run` completo hasta registrar el `exit=0`. No se edita ese test.
- Si un test PHP falla y no es de este cambio, se comprueba en un worktree limpio de `<<BASE>>` con el mismo `seg-test.sh`. Si allá también falla, va a `reporte.md` con la evidencia; nunca se salta ni se borra.
- Si un escáner sale con 1 por un hallazgo alto de este cambio, se corrige y se vuelve a correr. Un hallazgo preexistente fuera del diff se anota en `reporte.md`. Los escáneres no prueban ausencia de vulnerabilidades.
- El penúltimo comando comprueba que no se tocó el servidor ni el proyecto Android; el último, que no se tocó ningún otro test.

En `reporte.md`, dejar: la salida de `git log --oneline -6`, las últimas 40 líneas de `verificacion.txt` y, explícitamente, lo que queda sin probar: el comportamiento en un teléfono real (hace falta un APK nuevo), la vista de las pantallas nuevas en el dispositivo (claro y oscuro, teclado, lector de pantalla) y el peso real de varias fotos en la cola.

## Lo que nunca se afloja

- **El pánico sigue primero y este plan no le cambia ningún trato.** `insertar()` lo sigue poniendo a la cabeza de la cola, `accionesDelTurno.panico()` sigue saliendo directo y sin candado, el vaciado sigue mandando las acciones (pánico primero) antes que el rastro, y su reencolado sin coordenadas no se toca. La evidencia nueva entra SIEMPRE al final de la cola: nunca delante de un pánico. No se le agrega espera, reintento ni condición.
- **Ninguna evidencia se borra en silencio.** Lo que no puede salir queda en la cola; la foto rechazada queda retenida; el tramo de audio sin destino se conserva. Sólo borran: el patrullero con un toque confirmado («Quitar foto», «Descartar», «Cerrar igual y perder lo pendiente», «Salir y borrar lo pendiente») y `salir()` cuando la sesión termina. Un rechazo definitivo de una acción que no es foto se sigue descartando, como antes, diciendo el motivo en pantalla.
- **La evidencia de un usuario nunca es visible para otro.** Los tres almacenes nuevos se borran en `salir()` (`olvidarCola()` y `olvidarFotoPorEnviar()`), que corre en el cierre de turno, en «Salir» y ante un 401. Todo lo que escribe comprueba la generación de la sesión. No se agrega ninguna custodia de fotos ni de procedimientos después del cierre de sesión.
- **Sin coordenadas, tokens ni contenido en logs.** No se agrega ningún `Log::`, `logger()`, `console.log` ni `console.error` que reciba un cuerpo, una foto, una posición, una cabecera `Authorization` o un token. Los `console.error(error)` nuevos reciben sólo el objeto de error, como los que ya había.
- **La idempotencia es por usuario y por ruta, nunca global.** No se cambia `AccionIdempotente`. La clave nace en el teléfono, es un UUID y no lleva ningún dato de la persona ni del procedimiento.
- **El orden entre acciones no cambia.** Sigue siendo FIFO entre lo que no es rastro; una acción nueva se pone detrás de lo que ya espera. La apertura de un procedimiento va siempre delante de lo que se hace en él.
- **La autorización no se toca**: versión mínima, `auth:sanctum`, habilidad exacta `terreno`, rol patrullero, turno abierto y pertenencia del procedimiento al turno. El cliente nunca decide a qué host se conecta: las rutas se arman dentro de `pedir()` como siempre.
- **La secuencia de `salir()` conserva su orden.** Sólo se agrega un paso (`olvidarFotoPorEnviar`) después de `olvidarTodo`. `borrado-al-salir.test.ts` sigue afirmando el orden sin cambios.
- **`resources/app-terreno/tipos.ts` no recibe campos que el servidor no manda.**
- **Los tests existentes no se aflojan.** Las únicas ediciones a tests y dobles existentes son las tres de la Tarea 4.
- **Los topes no se suben ni se desactivan en `testing`**, y no se agrega ninguna variable de entorno.

## Fuera de alcance

- **Tarea opcional, SOLO SI EL DUEÑO LO CONFIRMA: que el pánico inicie la grabación de audio ligada al incidente que crea.** Hoy `panico()` (`turno.ts:3884-3933`) no graba, y el incidente de pánico no es `estado.incidente` (se informa en `panicoPropio`, `turno.ts:246-250`). Es un cambio de comportamiento pendiente de su decisión; no se construye en este plan. Implicaría:
  - **App**: tras disparar el pánico, iniciar la grabación nativa sin otro gesto, sólo si el interruptor del servidor está encendido y el permiso de micrófono ya estaba concedido (no se pide un permiso en medio de una emergencia). El pánico tendría que nacer con su id de cliente ANTES del intento directo, la respuesta de `POST panico` (que ya devuelve el incidente) tendría que anotarse en `terreno.ids-de-cliente`, y los tramos viajarían como `incidentes/@<uuid>/audio`, con el mismo mecanismo de este plan. Haría falta un indicador visible de que se está grabando y cómo detenerlo.
  - **Servidor**: comprobar que `AudioController::deIncidente` autoriza el incidente de pánico para la dotación que lo pidió (hoy autoriza por pertenencia al turno) y, si no, agregar ese caso con su test de IDOR.
  - **Legal (Ley 21.719)**: grabar sin una acción explícita de quien graba cambia la base de licitud y el aviso de privacidad; requiere la decisión del dueño y el visto bueno de Jurídica antes de escribir una línea.
  - **Operación**: batería, el tope de 30 minutos de grabación y qué pasa si ya había otra grabación en curso.
- Columna o migración para una idempotencia durable. La de hoy vive 24 h en la caché: si la caché se pierde entre el intento y el reintento, puede crearse un duplicado.
- Custodiar procedimientos y fotos después del cierre de turno o de un 401 (rutas nuevas fuera de `SoloPatrulleroConTurno`, cifrado en reposo de las fotos) y cualquier cambio a `SoloPatrulleroConTurno`, `Turno::cerrar()` o `AccionIdempotente`.
- Que un pánico ya encolado no se descarte ante un 4xx de la central (hoy se descarta como cualquier otra acción y se avisa).
- Cifrar en reposo `terreno.cola`, `terreno.evidencia-retenida` y `terreno.foto-por-enviar`, y un tope de fotos en la cola.
- El rediseño de la cola (dos colas, prioridades, otro formato de entrada) y el tope de 500 puntos del rastro.
- Encolar la infracción, la confirmación de patente, la checklist de salida y el cierre de turno.
- Usar la clave de idempotencia en el intento directo de las acciones del incidente y del pánico.
- `android/`, los plugins nativos, `e2e/`, `tests/js/` y los specs de emulador.
- CSS nuevo (`resources/app-terreno/ui/terreno.css`), el espejo de demostración (`resources/app-terreno/espejo/`) y los manuales.
- Variables de entorno, `.env.example`, `config/` y `docs/` (incluido `docs/PENDIENTE.md`).
- `git push`, PR, merge, despliegue y cualquier acción sobre producción.
- Reconstruir o publicar el APK, subir `TERRENO_VERSION_VIGENTE` o `TERRENO_VERSION_MINIMA`, y el catálogo de `dispositivos-graneros`.
- Los demás sistemas municipales.

PLAN_LISTO
