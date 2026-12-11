# Plan: Seguridad — rescate de las ramas viejas de terreno: el pánico con cupo propio y que nunca se descarta en silencio, el audio con su cupo, el canal del turno exige el rol y la foto se guarda bajo lock

> **Slug:** `rescate-ramas-terreno`. **Base:** marcador **`<<BASE>>`** = la punta de la rama que resulte de construir, en este orden, `rastro-sin-bloquear-cierre` (`feature/claude-rastro-sin-bloquear-cierre-20261117`, `11f6597f` el 17-nov-2026), `rastro-seguimiento` y `evidencia-sin-senal`. Antes de sellar, reemplazar `<<BASE>>` en TODO el plan por ese hash, ya revisado y aprobado, y crear la rama de este plan desde ahí.
>
> **Los fragmentos de este plan son relativos a una referencia armada el 17-nov-2026**: `11f6597f` + los trece diffs y los once archivos nuevos del plan `evidencia-sin-senal` (aplican limpio con `patch -p1`) + el orden de middleware que deja la Tarea 3 de `rastro-seguimiento` en `routes/api.php`. La Tarea 4 de `rastro-seguimiento` sólo toca `entregarElRastro()` en `api.js`, que este plan no toca. Si una línea de contexto se movió al construir esos dos planes, se aplica la misma intención: **mandan los tests y los criterios de aceptación**.

## Diagnóstico

El dueño decidió el 17-nov-2026: «mergear las ramas viejas si tienen arreglos». Son dos ramas LOCALES del 10-nov-2026, nunca publicadas, que parten de `8d410b63` (135 commits detrás del destino):

- `bugfix/claude-panico-terreno` (`850e7ead`, 7 commits, 26 archivos, +2303/−37).
- `bugfix/codex-terreno-resto` (`903d4774`, 4 commits, 14 archivos, +712/−17).

### Por qué no se fusionan tal cual

Simulado con `git merge-tree --write-tree` contra `11f6597f` (objetos en un directorio temporal, sin escribir en el repo):

- `bugfix/claude-panico-terreno` choca en `app/Providers/AppServiceProvider.php`, `resources/app-terreno/api.js`, `resources/app-terreno/reintentos.d.ts` y `resources/app-terreno/ui/PantallaDeTurno.test.tsx`. Commit por commit: `65332553` choca en `api.js`; `5ed53549` en siete archivos de la app; `ac93412a` en `turno.ts`, `PantallaDeTurno.tsx` y los dos dobles de prueba; `850e7ead` en `terreno.css`.
- `bugfix/codex-terreno-resto` choca en `app/Providers/AppServiceProvider.php`.
- **Y lo que NO choca es peor**: `routes/api.php` de `dd59c624` fusiona «limpio», pero su `->withoutMiddleware('throttle:120,1')` ya no calza con nada (el grupo hoy lleva `throttle:terreno-acciones`, `routes/api.php:137`). El pánico quedaría con DOS cupos —el del grupo y el suyo— sin que ningún conflicto lo avise.
- Después de `evidencia-sin-senal`, `turno.ts`, `api.js`, `cola.ts` y `PantallaDeTurno.tsx` ya no se parecen a los del 10-nov: lo vigente se reimplementa, no se hace cherry-pick.

### Inventario, commit por commit

Clasificación: **(a)** ya resuelto en el destino o en los planes en cola · **(b)** VIGENTE: el defecto sigue en el destino (comprobado leyendo `11f6597f` y los dos planes en cola) · **(c)** obsoleto o contradictorio con decisiones posteriores · **(d)** dudoso: no entra sin una decisión del dueño.

| Commit | Qué arreglaba | Clase | Evidencia en el destino (`11f6597f`) | Destino en este plan |
|---|---|---|---|---|
| `dd59c624` El pánico tiene su propio cupo | El pánico compartía el tope del grupo y una ráfaga lo dejaba sin cupo. Test: `tests/Feature/Api/CuotaDelPanicoTest.php` | **(b)** | El rastro ya salió (`terreno-rastro`), pero `POST panico` sigue dentro del grupo `throttle:terreno-acciones` (`routes/api.php:137-144`), con cierre de turno, rondas, incidentes y —tras `evidencia-sin-senal`— los procedimientos y fotos que la cola vacía de golpe. `AppServiceProvider.php:541-542` lo dice: «`terreno-acciones`: el resto (turno, cierre, rondas, pánico…)». `rastro-seguimiento` lo deja igual a propósito («el pánico sigue en `terreno-acciones`»). | **Tarea 1** (grupo propio, no `withoutMiddleware`) |
| `c28affad` El primer envío del pánico ya lleva su clave de idempotencia | El envío directo salía sin `Idempotency-Key` y la cola le ponía otra: respuesta perdida = segundo incidente de la misma emergencia. Test: `turno-panico-idempotencia.test.ts` | **(b)** | `turno.ts:1635` manda `pedir(ruta, { method: 'POST', body: cuerpo })` sin cabecera; `turno.ts:1679` encola sin clave y `api.js:531` genera una nueva. `evidencia-sin-senal` lo deja explícitamente fuera («Usar la clave de idempotencia en el intento directo de las acciones del incidente y del pánico»). Reproducido en el ensayo: el test «si la central lo recibió y la respuesta se perdió…» falla sobre la referencia. | **Tarea 6** |
| `5ed53549` Un pánico rechazado por la central no se borra en silencio | La cola descartaba el 4xx del pánico como cualquier acción. Tests: `cola.test.ts`, `PantallaDeTurno.test.tsx` | **(b)** | `api.js:788-793`: `cuenta.descartadas++` para cualquier 4xx que no sea 401, 426 ni 429 (`reintentos.js:46-58`). El envío directo sí lo cuida (`turno.ts:1669-1695`) y promete «quedó guardado y se reintenta solo» (`mensajes-de-error.js:66-67`), pero el vaciado siguiente lo borra. `evidencia-sin-senal` lo deja fuera («Que un pánico ya encolado no se descarte ante un 4xx de la central»). | **Tareas 5 y 6** (se CONSERVA en la cola; la rama vieja lo sacaba) |
| `ac93412a` Un 401 ya no borra un pánico pendiente | Custodia de 24 h con dueño; al volver a entrar se reenvía con la clave original. Test: `turno-custodia-de-panico.test.ts` (383 líneas) | **(b)** el silencio · **(d)** la custodia | Un 401 corre `salir()` y borra la cola (`turno.ts:1353-1362` y `:4118-4127`); el aviso dice sólo «Quedó 1 acción sin enviar» (`mensajes-de-error.js:85-96`). El caso es real: `terreno:revocar-tokens` es el paso 1 de cada despliegue. Pero la custodia contradice la decisión 6 de `evidencia-sin-senal` («Nada de un usuario queda para otro»; «No se agrega ninguna custodia… después del cierre de sesión») y son ~900 líneas sobre un `salir()` que ese plan reescribe. | **Tarea 6**: sólo el silencio (el aviso dice que el pánico NO llegó). La custodia, a «Fuera de alcance», con decisión pendiente del dueño |
| `65332553` Una cola ilegible ya no se traga un pánico en silencio | Si el JSON de `terreno.cola` no se puede leer, se leía como vacía. Test: `cola.test.ts`, `AlertaDePanico.test.tsx` | **(d)** | Sigue igual: `api.js:544-552` devuelve `[]` y el `encolar()` siguiente la pisa. Pero no hay ningún caso observado (`@capacitor/preferences` escribe la clave entera de una vez), el arreglo agrega un almacén nuevo con el texto crudo de la cola —fotos en base64 y coordenadas, Ley 21.719— y `evidencia-sin-senal` adopta el mismo criterio para sus almacenes (`leerJson()`: lo ilegible vale el valor por defecto) y deja fuera el rediseño de la cola. | No entra. Se anota en «Fuera de alcance» |
| `850e7ead` El aviso urgente del pánico se ve con el color de peligro | Una errata de clase CSS (`alerta-de-panic--urgente`) del componente `AlertaDePanico` | **(c)** | Ese componente lo creaba `65332553` y no existe en el destino. El aviso fijo de este plan reutiliza `aviso-central aviso-central--urgente` (`ui/terreno.css:633`), la clase del pánico propio (`ui/Terreno.tsx:168`): no hay CSS nuevo que pueda traer la errata. | Descartado |
| `2b6d08ef` El canal del turno exige seguir siendo patrullero | Un ex patrullero con el token vivo seguía firmando `turno.{id}`. Test: `tests/Feature/CanalDelTurnoSinRolPatrulleroTest.php` | **(b)** | `routes/channels.php:85-97` no mira el rol; `terreno.usuario.{id}` sí (`:118-125`). `CanalesPorTokenSoloDeTerreno` sólo mira la habilidad del token. El plan `roles-y-patrullero` (otra rama) revoca tokens al quitar el rol desde el panel, pero no cubre `removeRole()` por otros caminos: esto es la defensa en el canal. Fusiona limpio. | **Tarea 3** |
| `c67de0ab` Cierra la carrera al adjuntar fotos a un procedimiento | El estado se comprobaba sobre el modelo ya cargado: un cierre concurrente dejaba una foto en un expediente cerrado. Test: `tests/Feature/Strix/FotoProcedimientoFinalizadoTest.php` | **(b)** | `ProcedimientoController.php:242` comprueba y `:290` crea, sin transacción ni `lockForUpdate()`. El archivo no cambió desde `8d410b63` (fusiona limpio) y `evidencia-sin-senal` no toca el servidor. Con las fotos saliendo ahora de una cola que reintenta, la carrera es más probable. | **Tarea 4** |
| `903d4774` Separa el tope de las subidas de audio de terreno | Las tres subidas iban bajo `throttle:120,1`. Test: `tests/Feature/LimitadorDeAudioDeTerrenoTest.php` | **(b)** | `routes/api.php:237` sigue con `throttle:120,1`: es el último throttle sin nombre de `/api/patrullero/*`. | **Tarea 2** (`audio-terreno`, 20/min por usuario) |
| `6ed0e1ce` Valida la estructura Ogg/Opus del audio de terreno | `decodificar()` sólo mira los cuatro bytes `OggS` | **(d)** | Sigue igual (`app/Services/Terreno/AudioDeTerreno.php:101-105`). Pero el validador rechaza un Ogg truncado, y un tramo cortado por una interrupción (`motivo_interrupcion`) puede ser justo eso: un tramo que recibe 422 no sube nunca —la app lo reintenta una vez y lo deja retenido en el teléfono (`cola-audio.ts:288-299`)—, o sea que una validación más estricta puede dejar evidencia real fuera de la central. No hay en el repo ningún `.ogg` grabado por el APK real (`MediaRecorder`, `ServicioDeGrabacion.java:236-239`) con el que comprobarlo. | No entra. «Fuera de alcance», condicionado a probar con audio real, incluido uno interrumpido |
| `a11b2629` Redacta los datos personales de la descripción que sale a terreno | Reemplaza correos, teléfonos y RUT de la descripción del incidente por marcadores, en `GET turno` y en `IncidenteAsignado` | **(d)** | Sigue saliendo tal cual (`app/Events/IncidenteAsignado.php:84`, `PatrulleroController.php:1162`). Pero es una decisión operativa, no un defecto: el teléfono de quien denuncia puede ser justo lo que la patrulla necesita al llegar, y el mismo evento va al canal `central`, donde el operador ya ve la descripción entera. La expresión del RUT además redacta cualquier número con esa forma. | No entra. Decisión del dueño (minimización, Ley 21.719, contra utilidad operativa) |

Nada de las dos ramas habla de la PWA retirada ni de grabar audio en el pánico: no hay nada que descartar por esas dos decisiones. El pánico sigue sin grabar audio (decisión del dueño, 17-nov-2026) y este plan no lo cambia.

### Decisiones de diseño

1. **El pánico va en su propio grupo de rutas**, con `throttle:terreno-panico`, y no con `->withoutMiddleware('throttle:terreno-acciones')` sobre la ruta. El resultado pedido es el mismo (un solo cupo, propio), pero una exclusión por nombre es exactamente lo que se rompió en silencio al renombrar el limitador; el grupo propio es además el patrón que el repo ya usa para el rastro (`routes/api.php:119-135`). El test afirma sobre la pila real que hay UN throttle, el suyo, y ninguna exclusión.
2. **30 por minuto y por usuario** para el pánico. Generoso: nadie dispara treinta emergencias por minuto, y deja margen a los reintentos de la cola. Por usuario y nunca por IP (CGNAT). El 429 usa el mismo texto en español y `Retry-After` que los otros cupos de terreno.
3. **Un pánico encolado que recibe un 4xx definitivo se CONSERVA en la cola**, se avisa en fijo y se reintenta al volver a abrir la app. Es lo mínimo que cumple «nunca se descarta en silencio»:
   - *Se conserva en la cola, no en un almacén aparte*: no hay formato nuevo, ni clave nueva que borrar en `salir()`, y «Cerrar turno» (tras `evidencia-sin-senal`) ya pregunta antes de borrar lo que queda en la cola.
   - *Primero se le quitan las coordenadas y se reintenta en la misma pasada*: el 4xx típico es el 422 del bbox de la comuna, y sin coordenadas la central usa la última posición del móvil. Es lo que ya hace el envío directo (`cuerpoSiLaRechazan`).
   - *Si aun así lo rechaza (en la práctica, un 403: turno ya cerrado, rol o habilidad retirados), no se vuelve a pedir en este arranque de la app*: el rechazo no cambia en segundos, insistir en cada vaciado (cada 60 s) gastaría su cupo y repetiría el mismo 4xx. La marca vive sólo en memoria: al cerrar y abrir la app nace vacía y el pánico sale de nuevo, con su misma clave de idempotencia. No se inventa un botón ni un temporizador.
   - *No frena a lo demás*: un pánico rechazado no cuenta como «acción pendiente» para ponerse detrás de la cola; si contara, «En sitio» saldría siempre tarde.
   - *La pantalla lo dice en fijo* (`role="alert"`, sin «Cerrar»), en todas las pantallas con sesión, con un texto que dice qué hacer (radio o teléfono) y cuándo se reintenta. El aviso sale del estado de la cola, no de un aviso de paso que el siguiente pisaría.
4. **Un 401 sigue borrando la cola** (Ley 21.719: no hay sesión a la que el pánico pertenezca), pero **deja de hacerlo en silencio**: si se llevó un pánico, el aviso de la pantalla de ingreso lo dice.
5. **El audio**: `audio-terreno`, 20 por minuto y por usuario, sólo para las tres subidas. `audio/descartado` (no sube nada) pasa a `terreno-acciones`. No queda ningún `throttle:120,1` en `/api/patrullero/*`.

### Lo que se ensayó y lo que no

- **App (Tareas 5 y 6): ensayado.** Sobre la referencia descrita arriba, con los fragmentos de este plan: `npx vitest run resources/app-terreno/panico-en-la-cola.test.ts` (16 casos), `…/turno-panico-sin-entregar.test.ts` (17 casos) y `…/ui/Terreno.test.tsx` (59 casos, 4 nuevos) en verde; la suite `resources/app-terreno` completa sin ninguna regresión (los únicos fallos eran de la copia de ensayo, que no traía `android/` ni `resources/js/`); `npx tsc --noEmit` sin errores en `resources/app-terreno`. **Rojo comprobado** sobre la misma referencia sin los fragmentos: 33 casos fallan (15 de 16, 15 de 17 y 3 de los 4 nuevos de `Terreno.test.tsx`). También se midió el estado intermedio (Tarea 5 aplicada, Tarea 6 no): la suite de la app sigue en verde y los tests de la Tarea 6 fallan en los mismos 15 y 3 casos.
- **Servidor (Tareas 1 a 4): NO ejecutado.** No se levantaron contenedores. Los tests y los fragmentos pasan `php -l`; los diffs de `routes/api.php`, `AppServiceProvider.php`, `routes/channels.php` y `CuposDeTerrenoSeparadosTest.php` se aplicaron sobre una copia de `11f6597f` (con el orden de `rastro-seguimiento`) y el de `ProcedimientoController.php` aplica limpio con `patch`. Los tests de las Tareas 3 y 4 son los de las ramas viejas, que pasaban el 10-nov sobre un código que en esos archivos no cambió. Si un test de las Tareas 1 a 4 falla por algo del arnés (no del comportamiento), se anota en `reporte.md` con la salida literal y se corrige el TEST sólo en lo que el arnés obligue, sin aflojar ninguna afirmación.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva (creada desde `<<BASE>>`). Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- Los tests PHP se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>` (MariaDB y Redis efímeros). Nunca `php artisan test` directo. El worktree necesita su `vendor/` y su `node_modules/` (los mismos `composer.lock` y `package-lock.json` de `<<BASE>>`).
- Los tests de la app se corren con `npx vitest run <archivos>` (`npm run test:js` es `vitest run`); el CI corre además `node --test tests/js/*.test.js` y `npx tsc --noEmit`.
- Cada verificación se registra con `bash "$S/verificar.sh" rescate-ramas-terreno <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests se copian TAL CUAL. Si uno falla, el defecto está en la implementación: no se edita el test para que pase (la única salvedad es la del párrafo «Servidor: NO ejecutado»).
- No se lee ni se modifica `.env`. No se toca nada bajo `vendor/`, `node_modules/`, `android/` ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset`, `stash`, `merge` ni `cherry-pick`: **las ramas viejas no se fusionan ni se tocan**; de ellas sólo se LEE. Nunca `->skip()`, `->todo()`, `it.skip` ni `it.todo`.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- Si algo del plan resulta imposible, se escribe `.superpowers/minimax/rescate-ramas-terreno/bloqueo.md` con el error literal y se detiene esa tarea; las demás, que son independientes entre sí salvo la 6 (que necesita la 5), continúan.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: son dos limitadores más al lado de los que ya existen, un grupo de rutas más con la forma del que ya tiene el rastro, una condición en un canal, una transacción con `lockForUpdate()` y, en la app, una rama más en el descarte de la cola (el pánico se queda) con una marca en memoria. No aparecen tres variantes de un mismo comportamiento ni un acoplamiento probado: una Strategy «por tipo de acción» para el descarte sería anticipar casos que no existen (hoy son dos: la foto que se retiene y el pánico que se queda), y el rediseño de la cola queda fuera de alcance.

## Tarea 1: el pánico tiene su propio cupo y no lo comparte con las acciones ni con el rastro

**Archivos:**

- Nuevo: `tests/Feature/CupoDelPanicoTest.php`
- Modificar: `tests/Feature/CuposDeTerrenoSeparadosTest.php` (un solo caso: el que afirma qué cupo lleva cada ruta)
- Modificar: `app/Providers/AppServiceProvider.php` (un limitador nuevo, junto a `terreno-acciones`, y su comentario)
- Modificar: `routes/api.php` (el pánico sale del grupo de acciones a un grupo propio; la cabecera de la sección)

**Contrato:**

- `POST /api/patrullero/panico` cuenta sólo en `terreno-panico`: 30 por minuto, llave `terreno-panico:<id del usuario>`, y el 429 con el mismo texto en español y `Retry-After` que los demás cupos de terreno (`$pideEsperar`).
- Con el cupo de acciones agotado (120 `GET turno`) y con el del rastro agotado (400 `POST ubicacion`, 31 lotes), el pánico responde 201.
- Agotar el cupo del pánico no le gasta nada a las acciones ni al rastro.
- La ruta conserva su nombre (`api.patrullero.panico`, del que depende la exención de versión mínima), `AccionIdempotente` una sola vez, y las mismas barreras en el mismo orden que cualquier acción.
- La ruta NO usa `withoutMiddleware()`.

**Paso 1 — el test, completo (crear `tests/Feature/CupoDelPanicoTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Http\Middleware\AccionIdempotente;
use App\Http\Middleware\ExigirVersionMinimaDeTerreno;
use App\Models\Incidente;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Cache\RateLimiter as LimitadorDeLaravel;
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Request;
use Illuminate\Routing\Middleware\ThrottleRequests;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Str;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

/*
 * EL PÁNICO TIENE SU PROPIO CUPO, Y NO LO COMPARTE CON NADIE.
 *
 * El 17-nov-2026 el rastro del GPS salió del cupo de las acciones
 * (`terreno-rastro` / `terreno-acciones`), pero el pánico quedó dentro de
 * `terreno-acciones`, con el cierre de turno, las rondas, los incidentes y los
 * procedimientos: 120 por minuto para todo. Una cola de evidencia que se vacía
 * de golpe al volver la señal -procedimientos, pasos, fotos- puede agotar ese
 * cupo, y el pánico que viene detrás recibe 429. Es lo único que no puede
 * esperar (rama `bugfix/claude-panico-terreno`, commit `dd59c624`,
 * reimplementado sobre los cupos nuevos).
 *
 * El contrato: `POST /api/patrullero/panico` cuenta SÓLO en `terreno-panico`
 * (30 por minuto y por usuario). Ni las acciones ni el rastro le gastan cupo, y
 * él no les gasta el suyo. Va en su propio grupo de rutas, no con un
 * `withoutMiddleware()` sobre el grupo de acciones: una exclusión por nombre
 * deja de calzar en silencio el día que el grupo cambia de limitador, y el
 * pánico quedaría con dos cupos.
 *
 * Lo que NO cambia: versión mínima (el pánico sigue exento), token, habilidad
 * `terreno`, rol, turno abierto e idempotencia.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->patrullero = User::factory()->create();
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->turno = Turno::abrir(
        [[$this->patrullero, RolOcupante::Conductor]],
        Vehiculo::factory()->create(),
        $this->operador,
    );

    // Un pánico por petición: cada uno con su clave, como los manda la app.
    $this->panico = fn () => $this->postJson(
        '/api/patrullero/panico',
        ['latitud' => -34.0672, 'longitud' => -70.7271],
        ['Idempotency-Key' => (string) Str::uuid()],
    );

    $this->punto = ['latitud' => -34.0672, 'longitud' => -70.7271];
});

it('tras 120 acciones seguidas, con el cupo de acciones agotado, el pánico entra igual', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 120) as $i) {
        $this->getJson('/api/patrullero/turno')->assertOk();
    }

    // El cupo de las acciones quedó exactamente agotado.
    $this->getJson('/api/patrullero/turno')->assertStatus(429);

    ($this->panico)()->assertCreated();

    expect(Incidente::query()->count())->toBe(1);
});

it('tras 400 puntos de rastro seguidos, con el cupo del rastro agotado, el pánico entra igual', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $estados = [];

    foreach (range(1, 400) as $i) {
        $estados[] = $this->postJson('/api/patrullero/ubicacion', $this->punto)->status();
    }

    // 300 entran y los otros 100 chocan con el cupo del rastro.
    expect(array_slice($estados, 0, 300))->each->toBe(200)
        ->and(array_slice($estados, 300))->each->toBe(429);

    ($this->panico)()->assertCreated();
});

it('con el cupo de las acciones Y el del rastro agotados a la vez, el pánico entra igual', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 121) as $i) {
        $this->getJson('/api/patrullero/turno');
    }

    foreach (range(1, 301) as $i) {
        $this->postJson('/api/patrullero/ubicacion', $this->punto);
    }

    foreach (range(1, 31) as $i) {
        $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [$this->punto]]);
    }

    $this->getJson('/api/patrullero/turno')->assertStatus(429);
    $this->postJson('/api/patrullero/ubicacion', $this->punto)->assertStatus(429);
    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [$this->punto]])->assertStatus(429);

    ($this->panico)()
        ->assertCreated()
        ->assertHeader('X-RateLimit-Limit', 30)
        ->assertHeader('X-RateLimit-Remaining', 29);
});

it('el pánico tiene tope propio: 30 por minuto, y el 31 recibe 429 en español y con Retry-After', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 30) as $i) {
        ($this->panico)()->assertSuccessful();
    }

    $cortado = ($this->panico)()->assertStatus(429);

    expect((int) $cortado->headers->get('Retry-After'))->toBeGreaterThan(0)->toBeLessThanOrEqual(60)
        ->and((string) $cortado->json('message'))->toContain('central')
        ->and((string) $cortado->json('message'))->not->toContain('Too Many');
});

it('agotar el cupo del pánico no le gasta nada a las acciones ni al rastro', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 31) as $i) {
        ($this->panico)();
    }

    ($this->panico)()->assertStatus(429);

    $this->getJson('/api/patrullero/turno')
        ->assertOk()
        ->assertHeader('X-RateLimit-Limit', 120)
        ->assertHeader('X-RateLimit-Remaining', 119);

    $this->postJson('/api/patrullero/ubicacion', $this->punto)
        ->assertOk()
        ->assertHeader('X-RateLimit-Limit', 300)
        ->assertHeader('X-RateLimit-Remaining', 299);
});

it('dos patrulleros no comparten el cupo del pánico aunque salgan por la misma IP', function () {
    $otro = User::factory()->create();
    $otro->assignRole(Roles::PATRULLERO);

    Turno::abrir([[$otro, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);

    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 30) as $i) {
        ($this->panico)()->assertSuccessful();
    }

    ($this->panico)()->assertStatus(429);

    // Misma IP (la del arnés), otro usuario: su cupo está intacto.
    Sanctum::actingAs($otro, ['terreno']);

    ($this->panico)()
        ->assertCreated()
        ->assertHeader('X-RateLimit-Remaining', 29);
});

/*
 * Lo que el cupo propio NO puede romper: las otras barreras siguen en pie.
 */
it('sin token el pánico responde 401', function () {
    ($this->panico)()->assertUnauthorized();
});

it('un token sin la habilidad de terreno no dispara el pánico', function () {
    Sanctum::actingAs($this->patrullero, ['otra-habilidad']);

    ($this->panico)()->assertForbidden();

    expect(Incidente::query()->count())->toBe(0);
});

it('sin turno abierto el pánico responde 403 y no crea nada', function () {
    $this->turno->cerrarPorVencimiento();

    Sanctum::actingAs($this->patrullero, ['terreno']);

    ($this->panico)()->assertForbidden();

    expect(Incidente::query()->count())->toBe(0);
});

it('la misma clave de idempotencia dos veces deja UN solo incidente de pánico', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $clave = (string) Str::uuid();

    $primera = $this->postJson('/api/patrullero/panico', $this->punto, ['Idempotency-Key' => $clave])->assertCreated();
    $segunda = $this->postJson('/api/patrullero/panico', $this->punto, ['Idempotency-Key' => $clave])->assertCreated();

    expect($segunda->headers->get('Idempotent-Replayed'))->toBe('true')
        ->and($segunda->json('incidente.id'))->toBe($primera->json('incidente.id'))
        ->and(Incidente::query()->count())->toBe(1);
});

/*
 * La FORMA del arreglo, que también es contrato. Se mide sobre la pila REAL
 * -`gatherRouteMiddleware()`: con las exclusiones aplicadas y ya ordenada por
 * la prioridad de Laravel-, no sobre lo declarado.
 */
it('la ruta del pánico lleva UN solo cupo, el suyo, y ninguna exclusión que pueda dejar de calzar', function () {
    $ruta = Route::getRoutes()->getByName('api.patrullero.panico');

    expect($ruta)->not->toBeNull();

    $pila = array_values(array_filter(app('router')->gatherRouteMiddleware($ruta), 'is_string'));
    $cupos = array_values(array_filter($pila, fn (string $m): bool => str_starts_with($m, ThrottleRequests::class)));

    expect($cupos)->toBe([ThrottleRequests::class.':terreno-panico'])
        // Lo declarado tampoco arrastra otro cupo que una exclusión tuviera que quitar.
        ->and(array_values(array_filter($ruta->gatherMiddleware(), fn ($m): bool => is_string($m) && str_starts_with($m, 'throttle:'))))
        ->toBe(['throttle:terreno-panico'])
        ->and($ruta->excludedMiddleware())->toBe([])
        // La idempotencia, una sola vez.
        ->and(array_values(array_filter($pila, fn (string $m): bool => $m === AccionIdempotente::class)))->toHaveCount(1)
        // El pánico sigue exento de la versión mínima: se le reconoce por su nombre.
        ->and(ExigirVersionMinimaDeTerreno::RUTA_EXENTA)->toBe('api.patrullero.panico');
});

it('la pila del pánico es la de cualquier acción, cambiando sólo el cupo y sumando la idempotencia', function () {
    $pilaDe = fn (string $nombre): array => array_values(array_filter(
        app('router')->gatherRouteMiddleware(Route::getRoutes()->getByName($nombre)),
        'is_string',
    ));

    $delPanico = array_values(array_filter($pilaDe('api.patrullero.panico'), fn (string $m): bool => $m !== AccionIdempotente::class));
    $deUnaAccion = $pilaDe('api.patrullero.disponibilidad');

    $conElCupoDeAcciones = array_map(
        fn (string $m): string => $m === ThrottleRequests::class.':terreno-panico' ? ThrottleRequests::class.':terreno-acciones' : $m,
        $delPanico,
    );

    // Mismas barreras, en el mismo orden: versión mínima, token, cupo,
    // habilidad y turno abierto.
    expect($conElCupoDeAcciones)->toBe($deUnaAccion)
        ->and($deUnaAccion)->toContain(ThrottleRequests::class.':terreno-acciones');
});

/*
 * Los limitadores con nombre se registran en `AppServiceProvider::boot()`:
 * producción corre `php artisan route:cache` y un `RateLimiter::for()` escrito
 * en `routes/api.php` no se registraría nunca (500 en cada petición).
 */
it('el limitador del pánico vive en el proveedor, es por usuario y de 30 por minuto', function () {
    $limitadores = (new ReflectionProperty(LimitadorDeLaravel::class, 'limiters'))
        ->getValue(app(LimitadorDeLaravel::class));

    expect($limitadores)->toHaveKey('terreno-panico')
        ->and((string) file_get_contents(base_path('routes/api.php')))->not->toContain('RateLimiter::for(');

    $peticion = Request::create('/api/patrullero/panico', 'POST', server: ['REMOTE_ADDR' => '198.51.100.7']);
    $peticion->setUserResolver(fn (): User => $this->patrullero);

    $limite = call_user_func(RateLimiter::limiter('terreno-panico'), $peticion);

    expect($limite)->toBeInstanceOf(Limit::class)
        ->and($limite->maxAttempts)->toBe(30)
        ->and($limite->decaySeconds)->toBe(60)
        ->and($limite->key)->toBe('terreno-panico:'.$this->patrullero->id)
        // Por usuario, nunca por IP: las patrullas salen por el mismo CGNAT.
        ->and((string) $limite->key)->not->toContain('198.51.100.7');
});
```

**Paso 2 — el caso que cambia en `tests/Feature/CuposDeTerrenoSeparadosTest.php`.** Es el único test existente que afirma que el pánico cuenta en `terreno-acciones`; el contrato cambia y el caso se reemplaza entero. Ningún otro caso de ese archivo se toca.

Antes:

```php
it('el rastro lleva sólo su cupo, el resto del grupo con turno lleva el de acciones, y ninguno queda sin nombre', function () {
    $rutas = collect(Route::getRoutes()->getRoutes())
        ->filter(fn ($ruta): bool => str_starts_with((string) $ruta->getName(), 'api.patrullero.'))
        ->filter(fn ($ruta): bool => in_array(SoloPatrulleroConTurno::class, $ruta->gatherMiddleware(), true));

    expect($rutas)->not->toBeEmpty();

    foreach ($rutas as $ruta) {
        $pila = $ruta->gatherMiddleware();
        // `ubicacion` y, desde la Tarea 2, `ubicacion.lote`.
        $esRastro = str_starts_with((string) $ruta->getName(), 'api.patrullero.ubicacion');

        expect(in_array('throttle:terreno-rastro', $pila, true))->toBe($esRastro, $ruta->getName().' / terreno-rastro')
            ->and(in_array('throttle:terreno-acciones', $pila, true))->toBe(! $esRastro, $ruta->getName().' / terreno-acciones')
            ->and(in_array('throttle:120,1', $pila, true))->toBeFalse($ruta->getName().' conserva el throttle sin nombre');
    }

    expect($rutas->map(fn ($ruta) => $ruta->getName())->all())->toContain('api.patrullero.ubicacion', 'api.patrullero.turno.cerrar', 'api.patrullero.panico');
});
```

Después:

```php
it('el rastro y el pánico llevan sólo su cupo, el resto del grupo con turno lleva el de acciones, y ninguno queda sin nombre', function () {
    $rutas = collect(Route::getRoutes()->getRoutes())
        ->filter(fn ($ruta): bool => str_starts_with((string) $ruta->getName(), 'api.patrullero.'))
        ->filter(fn ($ruta): bool => in_array(SoloPatrulleroConTurno::class, $ruta->gatherMiddleware(), true));

    expect($rutas)->not->toBeEmpty();

    foreach ($rutas as $ruta) {
        $pila = $ruta->gatherMiddleware();
        $nombre = (string) $ruta->getName();

        // Cada ruta cuenta en UN cupo y sólo en ése: el rastro (`ubicacion` y
        // `ubicacion.lote`) en el suyo, el pánico en el suyo -es lo único que no
        // puede esperar detrás de las acciones- y todo lo demás en el de acciones.
        $suCupo = match (true) {
            str_starts_with($nombre, 'api.patrullero.ubicacion') => 'throttle:terreno-rastro',
            $nombre === 'api.patrullero.panico' => 'throttle:terreno-panico',
            default => 'throttle:terreno-acciones',
        };

        foreach (['throttle:terreno-rastro', 'throttle:terreno-panico', 'throttle:terreno-acciones', 'throttle:audio-terreno'] as $cupo) {
            expect(in_array($cupo, $pila, true))->toBe($cupo === $suCupo, $nombre.' / '.$cupo);
        }

        expect(in_array('throttle:120,1', $pila, true))->toBeFalse($nombre.' conserva el throttle sin nombre');
    }

    expect($rutas->map(fn ($ruta) => $ruta->getName())->all())->toContain('api.patrullero.ubicacion', 'api.patrullero.turno.cerrar', 'api.patrullero.panico');
});
```

**Paso 3 — registrar el rojo:**

```bash
bash "$S/verificar.sh" rescate-ramas-terreno 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CupoDelPanicoTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php'
```

Esperado: fallan «tras 120 acciones seguidas…» (el pánico recibe 429), «con el cupo de las acciones Y el del rastro agotados…», «el pánico tiene tope propio…» (el pánico 31 entra: el tope es 120), «agotar el cupo del pánico…», «dos patrulleros no comparten…», «la ruta del pánico lleva UN solo cupo…», «el limitador del pánico vive en el proveedor…» y el caso reemplazado de `CuposDeTerrenoSeparadosTest`. «Tras 400 puntos de rastro…», «la pila del pánico es la de cualquier acción…», las barreras (401, habilidad, turno) y la idempotencia ya pasan: fijan lo que no puede romperse. `verificar.sh` registra el rojo y sale 0.

**Paso 4 — el código.**

`app/Providers/AppServiceProvider.php`, tres ediciones en el bloque de los cupos de terreno (`:530-566` en `11f6597f`).

La cabecera del comentario. Antes:

```php
        /*
         * La API de terreno tiene DOS cupos, los dos POR USUARIO y nunca por IP
         * (las patrullas salen por el mismo CGNAT de la operadora).
```

Después:

```php
        /*
         * La API de terreno tiene CUATRO cupos, todos POR USUARIO y nunca por IP
         * (las patrullas salen por el mismo CGNAT de la operadora).
```

La lista del mismo comentario. Antes:

```php
         * - `terreno-acciones`: el resto (turno, cierre, rondas, pánico,
         *   incidentes, procedimientos). 120 por minuto, el número de siempre.
```

Después (la viñeta de `audio-terreno` se escribe ya: la Tarea 2 registra ese limitador):

```php
         * - `terreno-acciones`: el resto (turno, cierre, rondas, incidentes,
         *   procedimientos). 120 por minuto, el número de siempre.
         * - `terreno-panico`: sólo `POST panico`. 30 por minuto. Es lo único que
         *   no puede esperar: ni el rastro ni las acciones le gastan cupo.
         * - `audio-terreno`: las tres subidas de audio. 20 por minuto: cada una
         *   trae un tramo en base64 que hay que decodificar, cifrar y escribir.
```

El limitador, justo debajo de `terreno-acciones`. Antes:

```php
        RateLimiter::for('terreno-acciones', fn (Request $request): Limit => Limit::perMinute(120)
            ->by('terreno-acciones:'.(string) $request->user()?->getAuthIdentifier())
            ->response($pideEsperar));
```

Después:

```php
        RateLimiter::for('terreno-acciones', fn (Request $request): Limit => Limit::perMinute(120)
            ->by('terreno-acciones:'.(string) $request->user()?->getAuthIdentifier())
            ->response($pideEsperar));

        /*
         * EL CUPO DEL PÁNICO. Treinta por minuto y por usuario, y de nadie más:
         * generoso para una emergencia (y para sus reintentos desde la cola de
         * la app) y suficiente para frenar un teléfono que se quedó pegado.
         * La ruta va en su propio grupo en `routes/api.php`, sin
         * `throttle:terreno-acciones`.
         */
        RateLimiter::for('terreno-panico', fn (Request $request): Limit => Limit::perMinute(30)
            ->by('terreno-panico:'.(string) $request->user()?->getAuthIdentifier())
            ->response($pideEsperar));
```

`routes/api.php`, dos ediciones.

La cabecera de la sección «API de terreno (patrulleros)». Antes:

```php
| Dos cupos, los dos por usuario y definidos en AppServiceProvider::boot():
| `terreno-rastro` para el GPS (`ubicacion`, `ubicacion/lote`) y
| `terreno-acciones` para todo lo demás. Antes compartían un `throttle:120,1`
| y una ráfaga de posiciones dejaba sin cupo al cierre de turno (17-nov-2026).
```

Después:

```php
| Cuatro cupos, todos por usuario y definidos en AppServiceProvider::boot():
| `terreno-rastro` para el GPS (`ubicacion`, `ubicacion/lote`),
| `terreno-panico` para el pánico, `audio-terreno` para las subidas de audio y
| `terreno-acciones` para todo lo demás. Antes compartían un `throttle:120,1`
| y una ráfaga de posiciones dejaba sin cupo al cierre de turno (17-nov-2026).
```

El grupo de acciones: la línea del pánico SALE de él y pasa a un grupo propio, inmediatamente antes. El arreglo de middleware del grupo nuevo es **el mismo del grupo de acciones tal como esté en `<<BASE>>`**, cambiando sólo `throttle:terreno-acciones` por `throttle:terreno-panico` (el test «la pila del pánico es la de cualquier acción…» lo exige). Antes:

```php
// El mismo orden que el grupo del rastro: el cupo antes de habilidad y turno.
Route::middleware([ExigirVersionMinimaDeTerreno::class, 'auth:sanctum', 'throttle:terreno-acciones', SoloHabilidadDeTerreno::class, SoloPatrulleroConTurno::class])
    ->prefix('patrullero')
    ->name('api.patrullero.')
    ->group(function () {
        Route::get('/turno', [PatrulleroController::class, 'turno'])->name('turno');

        Route::post('/disponibilidad', [PatrulleroController::class, 'disponibilidad'])->name('disponibilidad');
        Route::post('/panico', [PatrulleroController::class, 'panico'])->middleware(AccionIdempotente::class)->name('panico');
```

Después:

```php
/*
 * EL PÁNICO, con cupo propio (`terreno-panico`, AppServiceProvider).
 *
 * Va en su grupo y no dentro del de abajo para que no herede
 * `throttle:terreno-acciones`: una cola de evidencia que se vacía de golpe
 * -procedimientos, pasos, fotos- agota las 120 acciones por minuto, y el pánico
 * es lo único que no puede esperar. Tampoco comparte nada con el rastro.
 *
 * Grupo propio y NO `->withoutMiddleware('throttle:terreno-acciones')` sobre la
 * ruta: una exclusión por nombre deja de calzar EN SILENCIO el día que el grupo
 * cambia de limitador -la rama vieja excluía `throttle:120,1`, que ya no
 * existe-, y el pánico quedaría con dos cupos. `CupoDelPanicoTest` lo cobra
 * sobre la pila real.
 *
 * El resto de la pila es idéntico al del grupo de acciones, y en el mismo
 * orden: versión mínima (el pánico sigue exento, por su nombre de ruta), token,
 * cupo, habilidad y turno abierto. `AccionIdempotente` sigue estando, una vez.
 */
Route::middleware([ExigirVersionMinimaDeTerreno::class, 'auth:sanctum', 'throttle:terreno-panico', SoloHabilidadDeTerreno::class, SoloPatrulleroConTurno::class])
    ->prefix('patrullero')
    ->name('api.patrullero.')
    ->group(function () {
        Route::post('/panico', [PatrulleroController::class, 'panico'])->middleware(AccionIdempotente::class)->name('panico');
    });

// El mismo orden que el grupo del rastro: el cupo antes de habilidad y turno.
Route::middleware([ExigirVersionMinimaDeTerreno::class, 'auth:sanctum', 'throttle:terreno-acciones', SoloHabilidadDeTerreno::class, SoloPatrulleroConTurno::class])
    ->prefix('patrullero')
    ->name('api.patrullero.')
    ->group(function () {
        Route::get('/turno', [PatrulleroController::class, 'turno'])->name('turno');

        Route::post('/disponibilidad', [PatrulleroController::class, 'disponibilidad'])->name('disponibilidad');
```

**Paso 5 — verde:**

```bash
./vendor/bin/pint app/Providers/AppServiceProvider.php routes/api.php tests/Feature/CupoDelPanicoTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php
bash "$S/verificar.sh" rescate-ramas-terreno 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CupoDelPanicoTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php'
bash "$S/verificar.sh" rescate-ramas-terreno 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CupoDeTerrenoSinTurnoTest.php tests/Feature/RastroPorLotesTest.php tests/Feature/VersionMinimaDeTerrenoTest.php tests/Feature/AccionIdempotenteTest.php tests/Feature/ApiPatrulleroTest.php tests/Feature/LimitadoresSinLlaveRepetidaTest.php tests/Feature/PanicoNaceSinAsignarTest.php tests/Feature/PanicoNoSeAsignaASiMismoTest.php tests/Feature/TurnoConPanicoAbiertoTest.php'
bash "$S/verificar.sh" rescate-ramas-terreno 1 'test "$(grep -c "^Route::middleware.*throttle:terreno-panico" routes/api.php)" = 1 && test "$(grep -c "RateLimiter::for..terreno-panico" app/Providers/AppServiceProvider.php)" = 1 && test "$(grep -c "RateLimiter::for" routes/api.php)" = 0'
bash "$S/verificar.sh" rescate-ramas-terreno 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Providers/AppServiceProvider.php'
bash "$S/verificar.sh" rescate-ramas-terreno 1 './vendor/bin/pint --test app/Providers/AppServiceProvider.php routes/api.php tests/Feature/CupoDelPanicoTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php'
```

Esperado: todos con `exit=0`. Si `tests/Feature/CupoDeTerrenoSinTurnoTest.php` o `tests/Feature/AccionIdempotenteTest.php` no existen en `<<BASE>>` con ese nombre, se quitan de la lista del tercer comando y se anota en `reporte.md` (el primero lo crea `rastro-seguimiento`).

**Paso 6 — commit:**

```bash
git add -- tests/Feature/CupoDelPanicoTest.php
git commit --only -m "fix(terreno): el pánico tiene su propio cupo y no lo comparte con las acciones ni con el rastro" -m "El pánico contaba en terreno-acciones, con el cierre de turno y la evidencia que la cola vacía de golpe: con ese cupo agotado recibía 429. Pasa a un grupo de rutas propio con terreno-panico (30 por minuto y por usuario). Grupo propio y no withoutMiddleware: una exclusión por nombre deja de calzar en silencio cuando el grupo cambia de limitador." -- tests/Feature/CupoDelPanicoTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php app/Providers/AppServiceProvider.php routes/api.php
```

**Aceptación:**

- 120 acciones seguidas y el pánico responde 201; 400 puntos de rastro seguidos y el pánico responde 201; con los tres cupos ajenos agotados a la vez, también.
- El pánico 31 del mismo usuario en un minuto recibe 429 en español con `Retry-After`; el de otro usuario entra.
- La pila real del pánico tiene un solo `ThrottleRequests`, `:terreno-panico`; ninguna exclusión; `AccionIdempotente` una vez.
- `routes/api.php` no gana ningún `withoutMiddleware` ni ningún `RateLimiter::for(`.

## Tarea 2: las subidas de audio tienen su propio cupo (`audio-terreno`) y no queda ningún throttle sin nombre en la API de terreno

**Archivos:**

- Nuevo: `tests/Feature/CupoDelAudioDeTerrenoTest.php`
- Modificar: `app/Providers/AppServiceProvider.php` (un limitador nuevo, debajo de `terreno-panico`)
- Modificar: `routes/api.php` (el grupo sin turno se parte en dos: el descarte y las tres subidas)

**Contrato:**

- `POST incidentes/{id}/audio`, `POST procedimientos/{id}/audio` y `POST dictados` cuentan en `audio-terreno`: 20 por minuto, llave `audio-terreno:<id del usuario>`, 429 en español con `Retry-After`. Las tres comparten ese cupo entre ellas y con nadie más.
- `POST audio/descartado` cuenta en `terreno-acciones`.
- El orden de middleware de esos dos grupos no cambia (versión mínima, token, habilidad, cupo): sólo cambia el nombre del limitador. Siguen SIN exigir turno abierto.
- Ninguna ruta `api.patrullero.*` conserva `throttle:120,1`.
- No se cambia `AudioController`, ni el tamaño máximo de un tramo, ni la cola de audio de la app (que ya reintenta un 429).

**Paso 1 — el test, completo (crear `tests/Feature/CupoDelAudioDeTerrenoTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Cache\RateLimiter as LimitadorDeLaravel;
use Illuminate\Cache\RateLimiting\Limit;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Request;
use Illuminate\Routing\Middleware\ThrottleRequests;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Str;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

/*
 * EL AUDIO DE TERRENO TIENE SU PROPIO CUPO.
 *
 * Las tres subidas de audio (`incidentes/{id}/audio`, `procedimientos/{id}/audio`
 * y `dictados`) eran las últimas rutas de `/api/patrullero/*` con un
 * `throttle:120,1` sin nombre. Subir un tramo cuesta: el base64 viaja entero en
 * el JSON y el servidor lo decodifica, lo cifra y lo escribe en el disco. Con
 * 120 por minuto, ni un token robado ni un APK manipulado chocaban con nada
 * (rama `bugfix/codex-terreno-resto`, commit `903d4774`, reimplementado sobre
 * los cupos nuevos).
 *
 * El contrato: las tres subidas cuentan en `audio-terreno` (20 por minuto y por
 * usuario; un tramo dura ~60 s, así que media hora de grabación atrasada sube
 * en dos minutos). No comparten cupo con las acciones, ni con el rastro, ni con
 * el pánico. El aviso de un descarte (`audio/descartado`), que no sube nada,
 * pasa al cupo de las acciones. Ninguna ruta de terreno conserva el throttle
 * sin nombre.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->operador = User::factory()->create();
    $this->operador->assignRole(Roles::OPERADOR);

    $this->patrullero = User::factory()->create();
    $this->patrullero->assignRole(Roles::PATRULLERO);

    Turno::abrir([[$this->patrullero, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);

    // Una subida cualquiera: lo que se mide es el cupo, que corre ANTES del
    // controlador. Con el cuerpo vacío el controlador la rechaza (403 con el
    // interruptor apagado, 422 con él encendido), y eso también gasta cupo.
    $this->subida = fn (): int => $this->postJson('/api/patrullero/dictados', [])->status();
});

it('entran 20 subidas de audio por minuto y la 21 recibe 429 en español y con Retry-After', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $estados = [];

    foreach (range(1, 20) as $i) {
        $estados[] = ($this->subida)();
    }

    expect($estados)->not->toContain(429)
        ->and($estados)->not->toContain(401);

    $cortada = $this->postJson('/api/patrullero/dictados', [])->assertStatus(429);

    expect((int) $cortada->headers->get('Retry-After'))->toBeGreaterThan(0)->toBeLessThanOrEqual(60)
        ->and((string) $cortada->json('message'))->toContain('central')
        ->and((string) $cortada->json('message'))->not->toContain('Too Many');
});

it('las tres subidas comparten UN cupo entre ellas', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 20) as $i) {
        ($this->subida)();
    }

    // Los ids no existen: si el cupo no cortara antes, responderían 404.
    $this->postJson('/api/patrullero/incidentes/999999/audio', [])->assertStatus(429);
    $this->postJson('/api/patrullero/procedimientos/999999/audio', [])->assertStatus(429);
    $this->postJson('/api/patrullero/dictados', [])->assertStatus(429);
});

it('agotar el cupo del audio no corta las acciones, el rastro ni el pánico', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 21) as $i) {
        ($this->subida)();
    }

    expect(($this->subida)())->toBe(429);

    $this->getJson('/api/patrullero/turno')
        ->assertOk()
        ->assertHeader('X-RateLimit-Remaining', 119);

    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0672, 'longitud' => -70.7271])
        ->assertOk()
        ->assertHeader('X-RateLimit-Remaining', 299);

    $this->postJson('/api/patrullero/panico', ['latitud' => -34.0672, 'longitud' => -70.7271], ['Idempotency-Key' => (string) Str::uuid()])
        ->assertCreated()
        ->assertHeader('X-RateLimit-Remaining', 29);
});

it('agotar el cupo de las acciones no corta el audio', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 120) as $i) {
        $this->getJson('/api/patrullero/turno')->assertOk();
    }

    $this->getJson('/api/patrullero/turno')->assertStatus(429);

    expect(($this->subida)())->not->toBe(429);
});

it('dos patrulleros no comparten el cupo del audio aunque salgan por la misma IP', function () {
    $otro = User::factory()->create();
    $otro->assignRole(Roles::PATRULLERO);

    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 20) as $i) {
        ($this->subida)();
    }

    expect(($this->subida)())->toBe(429);

    Sanctum::actingAs($otro, ['terreno']);

    expect(($this->subida)())->not->toBe(429);
});

it('el limitador del audio vive en el proveedor, es por usuario y de 20 por minuto', function () {
    $limitadores = (new ReflectionProperty(LimitadorDeLaravel::class, 'limiters'))
        ->getValue(app(LimitadorDeLaravel::class));

    expect($limitadores)->toHaveKey('audio-terreno')
        ->and((string) file_get_contents(base_path('routes/api.php')))->not->toContain('RateLimiter::for(');

    $peticion = Request::create('/api/patrullero/dictados', 'POST', server: ['REMOTE_ADDR' => '198.51.100.7']);
    $peticion->setUserResolver(fn (): User => $this->patrullero);

    $limite = call_user_func(RateLimiter::limiter('audio-terreno'), $peticion);

    expect($limite)->toBeInstanceOf(Limit::class)
        ->and($limite->maxAttempts)->toBe(20)
        ->and($limite->decaySeconds)->toBe(60)
        ->and($limite->key)->toBe('audio-terreno:'.$this->patrullero->id)
        ->and((string) $limite->key)->not->toContain('198.51.100.7');
});

it('las tres subidas llevan sólo el cupo del audio, y el descarte el de las acciones', function () {
    $cuposDe = function (string $nombre): array {
        $ruta = Route::getRoutes()->getByName($nombre);

        expect($ruta)->not->toBeNull($nombre);

        return array_values(array_filter(
            app('router')->gatherRouteMiddleware($ruta),
            fn ($m): bool => is_string($m) && str_starts_with($m, ThrottleRequests::class),
        ));
    };

    foreach (['api.patrullero.incidentes.audio', 'api.patrullero.procedimientos.audio', 'api.patrullero.dictados'] as $nombre) {
        expect($cuposDe($nombre))->toBe([ThrottleRequests::class.':audio-terreno'], $nombre);
    }

    expect($cuposDe('api.patrullero.audio.descartado'))->toBe([ThrottleRequests::class.':terreno-acciones'])
        ->and($cuposDe('api.patrullero.panico'))->toBe([ThrottleRequests::class.':terreno-panico']);
});

it('ninguna ruta de la API de terreno conserva un throttle sin nombre', function () {
    $rutas = collect(Route::getRoutes()->getRoutes())
        ->filter(fn ($ruta): bool => str_starts_with((string) $ruta->getName(), 'api.patrullero.'));

    expect($rutas)->not->toBeEmpty();

    foreach ($rutas as $ruta) {
        expect(in_array('throttle:120,1', $ruta->gatherMiddleware(), true))
            ->toBeFalse($ruta->getName().' conserva el throttle sin nombre');
    }
});
```

**Paso 2 — registrar el rojo:**

```bash
bash "$S/verificar.sh" rescate-ramas-terreno 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CupoDelAudioDeTerrenoTest.php'
```

Esperado: fallan «entran 20 subidas… y la 21 recibe 429» y «las tres subidas comparten UN cupo» (el tope todavía es 120), «agotar el cupo del audio…», «dos patrulleros no comparten…», «el limitador del audio vive en el proveedor…» (no existe), «las tres subidas llevan sólo el cupo del audio…» y «ninguna ruta… conserva un throttle sin nombre». «Agotar el cupo de las acciones no corta el audio» ya pasa. `verificar.sh` registra el rojo y sale 0.

**Paso 3 — el código.**

`app/Providers/AppServiceProvider.php`, debajo del limitador de la Tarea 1. Antes:

```php
        RateLimiter::for('terreno-panico', fn (Request $request): Limit => Limit::perMinute(30)
            ->by('terreno-panico:'.(string) $request->user()?->getAuthIdentifier())
            ->response($pideEsperar));
```

Después:

```php
        RateLimiter::for('terreno-panico', fn (Request $request): Limit => Limit::perMinute(30)
            ->by('terreno-panico:'.(string) $request->user()?->getAuthIdentifier())
            ->response($pideEsperar));

        /*
         * EL CUPO DEL AUDIO de terreno (grabación por intervención y dictado).
         * Veinte subidas por minuto y por usuario: un tramo dura unos 60 s, así
         * que media hora de grabación atrasada sube en dos minutos, y un token
         * robado o un APK manipulado ya no puede llenar el disco a 120 por minuto.
         */
        RateLimiter::for('audio-terreno', fn (Request $request): Limit => Limit::perMinute(20)
            ->by('audio-terreno:'.(string) $request->user()?->getAuthIdentifier())
            ->response($pideEsperar));
```

`routes/api.php`, dos ediciones en el último grupo de `/api/patrullero`.

La última frase del primer párrafo de su comentario. Antes:

```php
 * si lo hay, se anota. Mismo throttle que el resto de la API de terreno.
```

Después:

```php
 * si lo hay, se anota. Cuenta en el cupo de las acciones (`terreno-acciones`).
```

El grupo. Antes:

```php
// Grupo y no ruta fluida: `->prefix()->post()` sobre el registrador antepone
// el prefijo al `api/` del archivo y la ruta queda en `patrullero/api/...`.
Route::middleware([ExigirVersionMinimaDeTerreno::class, 'auth:sanctum', SoloHabilidadDeTerreno::class, 'throttle:120,1'])
    ->prefix('patrullero')
    ->name('api.patrullero.')
    ->group(function () {
        Route::post('/audio/descartado', [AudioController::class, 'descartado'])->name('audio.descartado');

        /*
         * Audio de terreno (grabación por intervención y dictado). Aditivo: el
         * congelamiento de contrato de la Fase 3 sigue en pie. Con el
         * interruptor `grabacion-de-terreno` apagado, todo responde 403.
         */
        Route::post('/incidentes/{incidente}/audio', [AudioController::class, 'deIncidente'])->name('incidentes.audio');
        Route::post('/procedimientos/{procedimiento}/audio', [AudioController::class, 'deProcedimiento'])->name('procedimientos.audio');
        Route::post('/dictados', [AudioController::class, 'dictado'])->name('dictados');
    });
```

Después:

```php
// Grupo y no ruta fluida: `->prefix()->post()` sobre el registrador antepone
// el prefijo al `api/` del archivo y la ruta queda en `patrullero/api/...`.
//
// El aviso de un descarte no sube nada: cuenta en el cupo de las acciones.
Route::middleware([ExigirVersionMinimaDeTerreno::class, 'auth:sanctum', SoloHabilidadDeTerreno::class, 'throttle:terreno-acciones'])
    ->prefix('patrullero')
    ->name('api.patrullero.')
    ->group(function () {
        Route::post('/audio/descartado', [AudioController::class, 'descartado'])->name('audio.descartado');
    });

/*
 * LAS SUBIDAS DE AUDIO, con cupo propio (`audio-terreno`, AppServiceProvider):
 * 20 por minuto y por usuario.
 *
 * Eran las últimas rutas de terreno con un `throttle:120,1` sin nombre. Subir
 * un tramo cuesta -el base64 viaja entero en el JSON y el servidor lo
 * decodifica, lo cifra y lo escribe en el disco-, y con 120 por minuto ni un
 * token robado ni un APK manipulado chocaban con nada. Un tramo dura ~60 s:
 * media hora de grabación atrasada sube en dos minutos, y la cola de audio de
 * la app reintenta sola ante un 429.
 *
 * No comparte cupo con las acciones, con el rastro ni con el pánico.
 */
Route::middleware([ExigirVersionMinimaDeTerreno::class, 'auth:sanctum', SoloHabilidadDeTerreno::class, 'throttle:audio-terreno'])
    ->prefix('patrullero')
    ->name('api.patrullero.')
    ->group(function () {
        /*
         * Audio de terreno (grabación por intervención y dictado). Aditivo: el
         * congelamiento de contrato de la Fase 3 sigue en pie. Con el
         * interruptor `grabacion-de-terreno` apagado, todo responde 403.
         */
        Route::post('/incidentes/{incidente}/audio', [AudioController::class, 'deIncidente'])->name('incidentes.audio');
        Route::post('/procedimientos/{procedimiento}/audio', [AudioController::class, 'deProcedimiento'])->name('procedimientos.audio');
        Route::post('/dictados', [AudioController::class, 'dictado'])->name('dictados');
    });
```

**Paso 4 — verde:**

```bash
./vendor/bin/pint app/Providers/AppServiceProvider.php routes/api.php tests/Feature/CupoDelAudioDeTerrenoTest.php
bash "$S/verificar.sh" rescate-ramas-terreno 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CupoDelAudioDeTerrenoTest.php tests/Feature/CupoDelPanicoTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php'
bash "$S/verificar.sh" rescate-ramas-terreno 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/SubidaDeAudioTest.php tests/Feature/DictadoTest.php tests/Feature/LimitadoresSinLlaveRepetidaTest.php tests/Feature/VersionMinimaDeTerrenoTest.php'
bash "$S/verificar.sh" rescate-ramas-terreno 2 'test "$(grep -c "^Route::middleware.*throttle:120,1" routes/api.php)" = 0 && test "$(grep -c "^Route::middleware.*throttle:audio-terreno" routes/api.php)" = 1 && test "$(grep -c "RateLimiter::for..audio-terreno" app/Providers/AppServiceProvider.php)" = 1'
bash "$S/verificar.sh" rescate-ramas-terreno 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Providers/AppServiceProvider.php'
bash "$S/verificar.sh" rescate-ramas-terreno 2 './vendor/bin/pint --test app/Providers/AppServiceProvider.php routes/api.php tests/Feature/CupoDelAudioDeTerrenoTest.php'
```

Esperado: todos con `exit=0`. Si `tests/Feature/DictadoTest.php` no existe con ese nombre, se reemplaza por el archivo de `tests/Feature` que prueba `POST dictados` (`grep -l "patrullero/dictados" tests/Feature/*.php`) y se anota.

**Paso 5 — commit:**

```bash
git add -- tests/Feature/CupoDelAudioDeTerrenoTest.php
git commit --only -m "fix(terreno): las subidas de audio tienen su propio cupo" -m "Las tres subidas de audio eran las últimas rutas de terreno con throttle:120,1 sin nombre: ni un token robado ni un APK manipulado chocaban con nada al llenar el disco. Pasan a audio-terreno (20 por minuto y por usuario); el aviso de descarte, que no sube nada, cuenta en terreno-acciones." -- tests/Feature/CupoDelAudioDeTerrenoTest.php app/Providers/AppServiceProvider.php routes/api.php
```

**Aceptación:**

- Entran 20 subidas por minuto y la 21 recibe 429 en español con `Retry-After`, sea cual sea de las tres rutas.
- Agotar el audio no corta acciones, rastro ni pánico; agotar las acciones no corta el audio.
- Ninguna ruta `api.patrullero.*` lleva `throttle:120,1`.

## Tarea 3: el canal del turno exige seguir siendo patrullero

**Archivos:**

- Nuevo: `tests/Feature/CanalDelTurnoSinRolPatrulleroTest.php`
- Modificar: `routes/channels.php` (sólo el canal `turno.{turno}`)

**Contrato:**

- `turno.{turno}` se firma si quien pide puede `view_any_incidente` (la central: no se toca) o si tiene el rol patrullero Y es ocupante de ese turno Y el turno está abierto.
- Sin el rol, 403 aunque el token siga vivo y la persona figure como ocupante.
- No se toca ningún otro canal, ni `CanalesPorTokenSoloDeTerreno`, ni `bootstrap/app.php`.

**Paso 1 — el test, completo (crear `tests/Feature/CanalDelTurnoSinRolPatrulleroTest.php`).** Es el de la rama vieja (`2b6d08ef`), sin cambios: `canalesQueDecidenDeVerdad()` y `usuarioConRol()` siguen en `tests/Pest.php`.

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Testing\TestResponse;

/*
 * EL CANAL DEL TURNO EXIGE SEGUIR SIENDO PATRULLERO.
 *
 * El canal `turno.{id}` lleva las asignaciones del turno: dirección, folio y
 * descripción del incidente. Antes lo firmaba cualquiera que fuera ocupante de
 * un turno abierto, y el token no se revocaba al quitarle el rol a alguien: le
 * quitan el rol de patrullero, el teléfono sigue con su token vivo y sigue
 * firmando el canal, recibiendo las asignaciones de un turno al que ya no
 * pertenece.
 *
 * La API de terreno sí lo exige (`SoloPatrulleroConTurno`): el canal era la
 * puerta que se había quedado atrás.
 *
 * La rama de la central -la que entra con `view_any_incidente`- NO se toca: la
 * central tiene que ver el estado de todos los turnos, y no es de un
 * patrullero.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    // Sin esto, la suite corre con el broadcaster `null`, que responde 200 a
    // CUALQUIER canal sin mirar la autorización: los tests no probarían nada.
    canalesQueDecidenDeVerdad();

    $this->seed(RolesSeeder::class);

    $this->operador = usuarioConRol(Roles::OPERADOR);
});

/** Un turno abierto con el usuario dado como ocupante. */
function turnoConOcupante(User $usuario): Turno
{
    return Turno::abrir(
        [[$usuario, RolOcupante::Conductor]],
        Vehiculo::factory()->create(),
        usuarioConRol(Roles::OPERADOR),
    );
}

/** La firma del canal del turno con el token del teléfono. */
function firmaElTurno(string $credencial, Turno $turno): TestResponse
{
    return test()->withHeader('Authorization', "Bearer {$credencial}")
        ->postJson('/broadcasting/auth', [
            'channel_name' => "private-turno.{$turno->id}",
            'socket_id' => '1234.5678',
        ]);
}

it('el canal del turno sin rol patrullero no se firma', function () {
    // Le quitaron el rol de patrullero, pero el teléfono conserva el token y
    // el usuario sigue figurando como ocupante del turno abierto.
    $exPatrullero = User::factory()->create();

    $turno = turnoConOcupante($exPatrullero);

    expect($turno->ocupantes()->where('user_id', $exPatrullero->id)->exists())->toBeTrue();

    $credencial = $exPatrullero->createToken('telefono', ['terreno'])->plainTextToken;

    firmaElTurno($credencial, $turno)->assertForbidden();
});

it('con el rol patrullero, el canal del turno se firma', function () {
    $patrullero = usuarioConRol(Roles::PATRULLERO);

    $turno = turnoConOcupante($patrullero);

    $credencial = $patrullero->createToken('telefono', ['terreno'])->plainTextToken;

    firmaElTurno($credencial, $turno)->assertOk();
});

it('la central sigue entrando al canal del turno, sin ser ocupante', function () {
    $turno = turnoConOcupante(usuarioConRol(Roles::PATRULLERO));

    // La rama de la central no cambia: la central tiene que ver el estado de
    // todos los turnos.
    test()->actingAs($this->operador)
        ->postJson('/broadcasting/auth', [
            'channel_name' => "private-turno.{$turno->id}",
            'socket_id' => '1234.5678',
        ])->assertOk();
});

it('un turno cerrado no se firma ni con el rol', function () {
    $patrullero = usuarioConRol(Roles::PATRULLERO);

    $turno = turnoConOcupante($patrullero);

    $turno->cerrarPorVencimiento();

    $credencial = $patrullero->createToken('telefono', ['terreno'])->plainTextToken;

    firmaElTurno($credencial, $turno)->assertForbidden();
});
```

**Paso 2 — registrar el rojo:**

```bash
bash "$S/verificar.sh" rescate-ramas-terreno 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CanalDelTurnoSinRolPatrulleroTest.php'
```

Esperado: falla «el canal del turno sin rol patrullero no se firma» (responde 200). Los otros tres ya pasan.

**Paso 3 — el código.** `routes/channels.php` (`:83-97` en `11f6597f`). `Roles` ya está importado en ese archivo.

Antes:

```php
 * La central también entra, para poder mostrar el estado de cada turno.
 */
Broadcast::channel('turno.{turno}', function (User $user, string $turno): bool {
    if ($user->can('view_any_incidente')) {
        return true;
    }

    $modelo = Turno::find($turno);
```

Después:

```php
 * Y además hay que SEGUIR SIENDO PATRULLERO. La API de terreno ya lo exige
 * (`SoloPatrulleroConTurno`) y el canal `terreno.usuario.{id}` también; éste
 * era la puerta que se había quedado atrás. Alguien a quien le quitan el rol
 * conserva el token vivo en el teléfono y sigue figurando como ocupante del
 * turno abierto: seguía firmando el canal y recibiendo las asignaciones de un
 * turno al que ya no pertenece, con dirección y descripción del incidente.
 *
 * La central también entra, para poder mostrar el estado de cada turno. Esa
 * rama no se toca: la central no es de un patrullero.
 */
Broadcast::channel('turno.{turno}', function (User $user, string $turno): bool {
    if ($user->can('view_any_incidente')) {
        return true;
    }

    if (! $user->hasRole(Roles::PATRULLERO)) {
        return false;
    }

    $modelo = Turno::find($turno);
```

**Paso 4 — verde:**

```bash
./vendor/bin/pint routes/channels.php tests/Feature/CanalDelTurnoSinRolPatrulleroTest.php
bash "$S/verificar.sh" rescate-ramas-terreno 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CanalDelTurnoSinRolPatrulleroTest.php'
bash "$S/verificar.sh" rescate-ramas-terreno 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/BroadcastingAuthConTokenComodinTest.php tests/Feature/GateMfaBroadcastingTest.php tests/Feature/TerrenoConCuentaRescatadaAutorizaSuCanalTest.php tests/Feature/TiempoRealAppTest.php tests/Feature/TiempoRealTest.php tests/Feature/CanalDeTerrenoPorUsuarioTest.php tests/Feature/LimiteAutenticacionCanalesTest.php'
bash "$S/verificar.sh" rescate-ramas-terreno 3 './vendor/bin/pint --test routes/channels.php tests/Feature/CanalDelTurnoSinRolPatrulleroTest.php'
```

Esperado: todos con `exit=0`. En esos siete archivos, toda cuenta que firma `private-turno.*` con éxito ya tiene el rol patrullero (comprobado leyéndolos en `11f6597f`).

**Paso 5 — commit:**

```bash
git add -- tests/Feature/CanalDelTurnoSinRolPatrulleroTest.php
git commit --only -m "fix(terreno): el canal del turno exige seguir siendo patrullero" -m "La API de terreno y el canal por usuario ya pedían el rol; el canal del turno firmaba sólo por ser ocupante de un turno abierto. Alguien a quien le quitaban el rol conservaba el token y seguía recibiendo las asignaciones del turno, con dirección y descripción." -- tests/Feature/CanalDelTurnoSinRolPatrulleroTest.php routes/channels.php
```

**Aceptación:**

- Ocupante de un turno abierto sin el rol: 403. Con el rol: 200. La central: 200 sin ser ocupante. Turno cerrado: 403.

## Tarea 4: la foto de un procedimiento se guarda bajo lock, recomprobando que siga abierto

**Archivos:**

- Modificar: `tests/Feature/Strix/FotoProcedimientoFinalizadoTest.php` (un caso nuevo al final y un `use`)
- Modificar: `app/Http/Controllers/Api/ProcedimientoController.php` (sólo `adjuntarFoto()` y dos `use`)

**Contrato:**

- La fila de `procedimiento_fotos` se crea dentro de una transacción que relee el procedimiento con `lockForUpdate()` y vuelve a exigir que esté abierto (`exigirAbierto()`).
- Si se cerró mientras tanto: 422 con el error en `procedimiento`, sin fila y sin archivo (el que ya se había escrito se borra).
- Cualquier otro fallo después de escribir el archivo también lo borra, y el error sube tal cual.
- Decodificar la imagen y escribir el archivo quedan FUERA de la transacción. La respuesta, el sello, el bbox y la visión por foto no cambian.

**Paso 1 — el test.** En `tests/Feature/Strix/FotoProcedimientoFinalizadoTest.php`:

Agregar el `use`, en su lugar alfabético entre los `use` del archivo:

```php
use Illuminate\Support\Facades\DB;
```

Agregar al FINAL del archivo, tal cual (es el caso de la rama vieja, `c67de0ab`):

```php
/*
 * HALLAZGO 2026-11-10: LA CARRERA ENTRE LA COMPROBACIÓN Y LA ESCRITURA.
 *
 * `adjuntarFoto()` comprobaba el estado del procedimiento sobre el modelo que
 * le entrega el binding de ruta. Ese modelo ya estaba cargado: entre esa
 * comprobación y la creación de la fila hay un hueco en el que otro móvil
 * (o la central) cierra el procedimiento. La foto se guardaba igual y el
 * expediente cerrado seguía creciendo.
 *
 * El cierre tiene que volver a comprobarse DENTRO de la misma transacción
 * que crea la fila, y con el procedimiento releído con `lockForUpdate()`: si
 * dos peticiones compiten, una espera a la otra y la segunda ve el estado ya
 * cerrado.
 */
it('recomprueba el procedimiento bajo lock después de guardar la foto', function () {
    Storage::fake('privado');

    $procedimiento = Procedimiento::abrir($this->ronda, $this->tipo, $this->patrullero);
    $lecturas = 0;

    // La segunda lectura del procedimiento es la relectura bloqueada: ahí se
    // simula el cierre concurrente que la primera comprobación no vio.
    $listener = function (Procedimiento $leido) use (&$lecturas, $procedimiento): void {
        if (! $leido->is($procedimiento)) {
            return;
        }

        $lecturas++;

        if ($lecturas >= 2) {
            $leido->estado = EstadoProcedimiento::Cerrado;
        }
    };

    Procedimiento::retrieved($listener);
    DB::enableQueryLog();

    try {
        $this->postJson("/api/patrullero/procedimientos/{$procedimiento->id}/fotos", [
            'foto' => pngDePrueba(),
        ])
            ->assertStatus(422)
            ->assertJsonValidationErrors('procedimiento');
    } finally {
        Procedimiento::getEventDispatcher()?->forget(
            'eloquent.retrieved: '.Procedimiento::class,
        );
    }

    $queries = collect(DB::getQueryLog())->pluck('query');

    expect($lecturas)->toBeGreaterThanOrEqual(2)
        ->and($queries->contains(
            fn (mixed $query): bool => str_contains(strtolower((string) $query), 'for update'),
        ))->toBeTrue()
        ->and($procedimiento->fresh()->fotos()->count())->toBe(0)
        ->and(Storage::disk('privado')->allFiles())->toBe([]);
});
```

**Paso 2 — registrar el rojo:**

```bash
bash "$S/verificar.sh" rescate-ramas-terreno 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Strix/FotoProcedimientoFinalizadoTest.php'
```

Esperado: falla sólo el caso nuevo (responde 201: la foto se guarda sobre el procedimiento que «se cerró»).

**Paso 3 — el código.** `app/Http/Controllers/Api/ProcedimientoController.php` (el archivo no cambió desde `8d410b63`; el diff de la rama vieja aplica limpio sobre `11f6597f`, comprobado con `patch`):

```diff
--- a/app/Http/Controllers/Api/ProcedimientoController.php
+++ b/app/Http/Controllers/Api/ProcedimientoController.php
@@ -21,6 +21,7 @@ use App\Support\Terreno\SelloDeCaptura;
 use Illuminate\Contracts\Filesystem\Filesystem;
 use Illuminate\Http\JsonResponse;
 use Illuminate\Http\Request;
+use Illuminate\Support\Facades\DB;
 use Illuminate\Support\Facades\Storage;
 use Illuminate\Support\Str;
 use Illuminate\Validation\ValidationException;
@@ -28,6 +29,7 @@ use InvalidArgumentException;
 use Laravel\Pennant\Feature;
 use RuntimeException;
 use Symfony\Component\HttpFoundation\Response;
+use Throwable;
 
 /**
  * Los procedimientos desde terreno.
@@ -287,15 +289,56 @@ class ProcedimientoController extends Controller
             throw ValidationException::withMessages(['foto' => $error->getMessage()]);
         }
 
-        $foto = $procedimiento->fotos()->create([
-            'ruta' => $ruta,
-            'sha256' => $sha256,
-            'capturado_en' => $capturadoEn,
-            'descripcion' => isset($datos['descripcion']) && trim((string) $datos['descripcion']) !== '' ? trim((string) $datos['descripcion']) : null,
-            'latitud' => isset($datos['latitud']) ? (float) $datos['latitud'] : null,
-            'longitud' => isset($datos['longitud']) ? (float) $datos['longitud'] : null,
-            'tomada_por_user_id' => $this->autor($request)->id,
-        ]);
+        /*
+         * La fila y la comprobación del estado van en la MISMA transacción.
+         *
+         * La comprobación de arriba es sobre el modelo que entrega el binding
+         * de ruta: ya está cargado, y entre ella y la escritura hay un hueco en
+         * el que otro móvil (o la central) cierra el procedimiento. La foto se
+         * guardaba igual y el expediente cerrado seguía creciendo.
+         *
+         * Por eso el procedimiento se relee con `lockForUpdate()`: si dos
+         * peticiones compiten, la segunda espera a la primera y ve el estado ya
+         * cerrado en vez de escribir sobre un expediente que ya no admite
+         * evidencia.
+         *
+         * La decodificación con GD y la escritura del archivo quedan FUERA de
+         * la transacción: decodificar una imagen con el lock de la fila
+         * tomado mantiene la fila bloqueada mucho más tiempo del necesario.
+         */
+        try {
+            $foto = DB::transaction(function () use ($procedimiento, $ruta, $sha256, $capturadoEn, $datos, $request): ProcedimientoFoto {
+                $bloqueado = Procedimiento::query()
+                    ->whereKey($procedimiento->getKey())
+                    ->lockForUpdate()
+                    ->firstOrFail();
+
+                $bloqueado->exigirAbierto();
+
+                return $bloqueado->fotos()->create([
+                    'ruta' => $ruta,
+                    'sha256' => $sha256,
+                    'capturado_en' => $capturadoEn,
+                    'descripcion' => isset($datos['descripcion']) && trim((string) $datos['descripcion']) !== '' ? trim((string) $datos['descripcion']) : null,
+                    'latitud' => isset($datos['latitud']) ? (float) $datos['latitud'] : null,
+                    'longitud' => isset($datos['longitud']) ? (float) $datos['longitud'] : null,
+                    'tomada_por_user_id' => $this->autor($request)->id,
+                ]);
+            });
+        } catch (ProcedimientoInvalido $error) {
+            // El procedimiento se cerró mientras se guardaba la foto. El
+            // archivo quedó escrito: se borra, porque evidencia de un
+            // expediente cerrado no puede quedar suelta en el disco.
+            Storage::disk('privado')->delete($ruta);
+
+            throw ValidationException::withMessages(['procedimiento' => $error->getMessage()]);
+        } catch (Throwable $error) {
+            // Cualquier otro fallo posterior a la escritura deja el mismo
+            // archivo suelto: se borra y el error sube tal cual.
+            Storage::disk('privado')->delete($ruta);
+
+            throw $error;
+        }
 
         // Visión por foto (Fase 4.9): solo si alguna pieza está encendida. La
         // respuesta al teléfono no espera al servicio: la foto ya está aceptada.
```

**Paso 4 — verde:**

```bash
./vendor/bin/pint app/Http/Controllers/Api/ProcedimientoController.php tests/Feature/Strix/FotoProcedimientoFinalizadoTest.php
bash "$S/verificar.sh" rescate-ramas-terreno 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Strix/FotoProcedimientoFinalizadoTest.php'
bash "$S/verificar.sh" rescate-ramas-terreno 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EvidenciaSinSenalIdempotenteTest.php tests/Feature/ProcesarFotoDeTerrenoTest.php tests/Feature/CustodiaDeFotosTest.php tests/Feature/ContratoDeTiposDeProcedimientoTest.php tests/Feature/ApiPatrulleroTest.php'
bash "$S/verificar.sh" rescate-ramas-terreno 4 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/Api/ProcedimientoController.php'
bash "$S/verificar.sh" rescate-ramas-terreno 4 './vendor/bin/pint --test app/Http/Controllers/Api/ProcedimientoController.php tests/Feature/Strix/FotoProcedimientoFinalizadoTest.php'
```

Esperado: todos con `exit=0`. `tests/Feature/EvidenciaSinSenalIdempotenteTest.php` lo crea `evidencia-sin-senal`: es el que fija el contrato de la foto reintentada con la misma clave, y tiene que seguir en verde sin tocarlo.

**Paso 5 — commit:**

```bash
git commit --only -m "fix(terreno): la foto de un procedimiento se guarda bajo lock, recomprobando que siga abierto" -m "El estado se comprobaba sobre el modelo ya cargado: un cierre concurrente dejaba la foto en un expediente cerrado. La fila se crea en una transacción que relee el procedimiento con lockForUpdate; si se cerró, 422 y el archivo ya escrito se borra." -- tests/Feature/Strix/FotoProcedimientoFinalizadoTest.php app/Http/Controllers/Api/ProcedimientoController.php
```

**Aceptación:**

- Con el procedimiento cerrado entre la comprobación y la escritura: 422 en `procedimiento`, cero filas, cero archivos, y la consulta lleva `for update`.
- Un procedimiento en curso sigue guardando la foto (los casos que ya había siguen en verde).

## Tarea 5: la cola de la app no descarta un pánico que la central rechaza

**Archivos:**

- Nuevo: `resources/app-terreno/panico-en-la-cola.test.ts`
- Modificar: `resources/app-terreno/api.js` (la marca en memoria, `esPanicoRechazado()`, `quitarCoordenadasDelPanico()`, `conservarElPanico()`, el bucle de `entregarLoPendiente()` y `olvidarCola()`)
- Modificar: `resources/app-terreno/api.d.ts`
- Modificar: `resources/app-terreno/cola.ts` (`contarAccionesPendientes()` y dos consultas nuevas)

**Contrato:**

- En el vaciado, un pánico (`ruta === 'panico'`) que recibe un rechazo definitivo —lo que `sePuedeReintentar()` no reintenta y no es 401— NO sale de la cola:
  1. si su cuerpo no es `'{}'`, se reescribe a `'{}'` (misma clave, mismo lugar) y sale de nuevo en la misma pasada;
  2. si ya iba sin coordenadas, queda anotado como rechazado EN MEMORIA: no se vuelve a pedir hasta que el módulo se cargue de nuevo (abrir la app), y el vaciado sigue con lo que viene detrás.
- El resultado del vaciado lleva `panicosSinEntregar` (sólo cuando es mayor que cero) y lo cuenta entre las `descartadas`, para que `sincronizarCuandoSePueda()` (`terreno-nativo.js:652`, que NO se toca) avise aunque no se haya enviado nada. No agrega nada a `mensajesDescartados`.
- `esPanicoRechazado(accion)` (nuevo, exportado). `contarAccionesPendientes()` deja de contar los pánicos rechazados; `contarPendientes()` los sigue contando.
- `hayPanicoSinEntregar()` y `hayPanicoEnLaCola()` (nuevas, en `cola.ts`).
- `olvidarCola()` vacía la marca.
- No cambian: `insertar()` (el pánico a la cabeza), el 401 (no toca la cola), el 429/426/5xx/sin red (se queda y se reintenta), el descarte de las demás acciones, la retención de fotos, `reintentos.js` ni `entregarElRastro()`.

**Paso 1 — el test, completo (crear `resources/app-terreno/panico-en-la-cola.test.ts`):**

```ts
/**
 * @vitest-environment node
 *
 * UN PÁNICO ENCOLADO QUE LA CENTRAL RECHAZA NO SE DESCARTA EN SILENCIO.
 *
 * El pánico ya iba a la cabeza de la cola y el envío directo ya lo reencolaba
 * si la central lo rechazaba. Pero UNA VEZ EN LA COLA, un 4xx definitivo lo
 * descartaba como a cualquier otra acción: la central no lo tenía y el
 * patrullero creía que sí (rama `bugfix/claude-panico-terreno`, commit
 * `5ed53549`, reimplementado sobre la cola nueva).
 *
 * El contrato que se mide acá, contra `api.js` y `cola.ts` reales y un `fetch`
 * de mentira:
 *
 * 1. Un pánico rechazado (403, 404, 409, 422…) SE QUEDA en la cola.
 * 2. Si viajaba con coordenadas, sale de nuevo en la misma pasada SIN ellas y
 *    con la MISMA clave de idempotencia (el rechazo típico es el bbox).
 * 3. Rechazado, no frena a lo que viene detrás ni se vuelve a pedir en este
 *    arranque de la app; al abrirla de nuevo (módulo recién cargado) se
 *    intenta otra vez, con la misma clave.
 * 4. El vaciado lo informa (`panicosSinEntregar`) aunque no haya enviado nada.
 * 5. `olvidarCola()` lo borra: nada queda para el siguiente patrullero.
 * 6. Lo demás no cambia: un 401 no toca la cola, un 429 se reintenta, y una
 *    acción común rechazada se sigue descartando.
 */
import { beforeEach, describe, expect, it, vi } from 'vitest';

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

function montarVentana(): void {
    (globalThis as Record<string, unknown>).window = {
        localStorage: almacen,
        addEventListener(): void {},
        removeEventListener(): void {},
    };
}

montarVentana();

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

type Api = typeof import('./api.js');
type Cola = typeof import('./cola.js');

let api: Api;
let cola: Cola;

/** La clave con la que nació el pánico, antes de su primer intento. */
const CLAVE_DEL_PANICO = '99999999-9999-4999-8999-999999999999';
const CLAVE_DE_LA_ACCION = '11111111-1111-4111-8111-111111111111';

const CON_COORDENADAS = '{"latitud":-33.4,"longitud":-70.6}';
const SIN_COORDENADAS = '{}';

interface Pedido {
    ruta: string;
    clave: string | null;
    cuerpo: string | null;
}

type Respuesta = { status: number; cuerpo?: unknown } | 'sin-senal';

/** Una central que contesta, por ruta, lo que se le indique (la última respuesta se repite). */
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

const delPanico = (pedidos: Pedido[]): Pedido[] => pedidos.filter((pedido) => pedido.ruta === 'panico');

const RECHAZO: Respuesta = { status: 422, cuerpo: { message: 'No hay ninguna posición conocida de la patrulla.' } };
const SIN_TURNO: Respuesta = { status: 403, cuerpo: { message: 'No tienes un turno abierto.' } };
const CREADO: Respuesta = { status: 201, cuerpo: { incidente: { id: 90, folio: 'INC-90' } } };

/** Carga `api.js` y `cola.ts` de cero: es lo que pasa al volver a abrir la app. */
async function abrirLaApp(): Promise<void> {
    vi.resetModules();
    montarVentana();

    api = await import('./api.js');
    cola = await import('./cola.js');

    api.olvidarEsperas();
}

beforeEach(async () => {
    almacen = new AlmacenDePrueba();

    await abrirLaApp();

    await api.guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await api.guardarToken('token-del-turno');
});

describe('un pánico encolado que la central rechaza de plano', () => {
    it('se queda en la cola, con su clave, y el vaciado lo informa aunque no haya enviado nada', async () => {
        const pedidos = servidorFalso({ panico: [RECHAZO] });

        await api.encolar({ ruta: 'panico', cuerpo: SIN_COORDENADAS, id_cliente: CLAVE_DEL_PANICO });

        const resultado = await api.vaciarCola();

        expect(delPanico(pedidos)).toHaveLength(1);
        expect(delPanico(pedidos)[0].clave).toBe(CLAVE_DEL_PANICO);

        const guardado = await api.leerCola();

        expect(guardado).toHaveLength(1);
        expect(guardado[0].ruta).toBe('panico');
        expect(guardado[0].id_cliente).toBe(CLAVE_DEL_PANICO);

        expect(resultado.enviadas).toBe(0);
        expect(resultado.panicosSinEntregar).toBe(1);
        // Se cuenta entre las descartadas para que quien escucha el vaciado se
        // entere (`sincronizarCuandoSePueda` sólo avisa si hubo envío o descarte).
        expect(resultado.descartadas).toBe(1);
        expect(resultado.pendientes).toBe(1);
        expect(resultado.sesionRevocada).toBe(false);
    });

    it.each([
        ['403, sin turno abierto', 403],
        ['404', 404],
        ['409', 409],
        ['422', 422],
    ])('con %s tampoco se borra', async (_caso, status) => {
        servidorFalso({ panico: [{ status, cuerpo: { message: 'No.' } }] });

        await api.encolar({ ruta: 'panico', cuerpo: SIN_COORDENADAS, id_cliente: CLAVE_DEL_PANICO });

        const resultado = await api.vaciarCola();

        expect((await api.leerCola()).map((accion) => accion.ruta)).toEqual(['panico']);
        expect(resultado.panicosSinEntregar).toBe(1);
    });

    it('si viajaba con coordenadas, sale de nuevo en la MISMA pasada sin ellas y con la misma clave', async () => {
        const pedidos = servidorFalso({ panico: [{ status: 422, cuerpo: { message: 'La latitud está fuera de la comuna.' } }, CREADO] });

        await api.encolar({ ruta: 'panico', cuerpo: CON_COORDENADAS, id_cliente: CLAVE_DEL_PANICO });

        const resultado = await api.vaciarCola();

        expect(delPanico(pedidos).map((pedido) => pedido.cuerpo)).toEqual([CON_COORDENADAS, SIN_COORDENADAS]);
        expect(delPanico(pedidos).map((pedido) => pedido.clave)).toEqual([CLAVE_DEL_PANICO, CLAVE_DEL_PANICO]);
        expect(await api.leerCola()).toEqual([]);
        expect(resultado.enviadas).toBe(1);
        expect(resultado.descartadas).toBe(0);
        expect(resultado.panicosSinEntregar).toBeUndefined();
    });

    it('si la central lo rechaza también sin coordenadas, se queda guardado SIN ellas', async () => {
        const pedidos = servidorFalso({ panico: [RECHAZO] });

        await api.encolar({ ruta: 'panico', cuerpo: CON_COORDENADAS, id_cliente: CLAVE_DEL_PANICO });

        const resultado = await api.vaciarCola();

        // Dos intentos y nada más: con y sin coordenadas.
        expect(delPanico(pedidos)).toHaveLength(2);

        const guardado = await api.leerCola();

        expect(guardado).toHaveLength(1);
        expect(guardado[0].cuerpo).toBe(SIN_COORDENADAS);
        expect(guardado[0].id_cliente).toBe(CLAVE_DEL_PANICO);
        expect(resultado.panicosSinEntregar).toBe(1);
        expect(resultado.descartadas).toBe(1);
    });

    it('no frena a lo que viene detrás, y en este arranque no se vuelve a pedir', async () => {
        const pedidos = servidorFalso({ panico: [SIN_TURNO] });

        await api.encolar({ ruta: 'incidentes/7/en-sitio', cuerpo: null, id_cliente: CLAVE_DE_LA_ACCION });
        await api.encolar({ ruta: 'panico', cuerpo: SIN_COORDENADAS, id_cliente: CLAVE_DEL_PANICO });

        const primera = await api.vaciarCola();

        // El pánico va a la cabeza; rechazado, deja pasar a la acción.
        expect(pedidos.map((pedido) => pedido.ruta)).toEqual(['panico', 'incidentes/7/en-sitio']);
        expect(primera.enviadas).toBe(1);
        expect(primera.panicosSinEntregar).toBe(1);
        expect((await api.leerCola()).map((accion) => accion.ruta)).toEqual(['panico']);

        const segunda = await api.vaciarCola();

        // El mismo arranque no insiste contra el mismo rechazo.
        expect(delPanico(pedidos)).toHaveLength(1);
        expect(segunda.enviadas).toBe(0);
        expect(segunda.descartadas).toBe(0);
        expect(segunda.panicosSinEntregar).toBeUndefined();
        expect(segunda.pendientes).toBe(1);
        expect((await api.leerCola()).map((accion) => accion.ruta)).toEqual(['panico']);
    });

    it('rechazado, cuenta como pendiente pero NO hace cola para las demás acciones', async () => {
        servidorFalso({ panico: [RECHAZO] });

        await api.encolar({ ruta: 'panico', cuerpo: SIN_COORDENADAS, id_cliente: CLAVE_DEL_PANICO });

        expect(await cola.hayPanicoSinEntregar()).toBe(false);
        expect(await cola.hayPanicoEnLaCola()).toBe(true);
        // Antes del rechazo es una acción más esperando.
        expect(await cola.contarAccionesPendientes()).toBe(1);

        await cola.sincronizar();

        expect(await cola.hayPanicoSinEntregar()).toBe(true);
        expect(await cola.hayPanicoEnLaCola()).toBe(true);
        expect(await cola.contarPendientes()).toBe(1);
        // «En sitio» no puede salir tarde por un pánico que ya no se reintenta.
        expect(await cola.contarAccionesPendientes()).toBe(0);
        expect(api.esPanicoRechazado((await api.leerCola())[0])).toBe(true);
    });

    it('al volver a abrir la app se intenta de nuevo, con la misma clave, y si llega sale de la cola', async () => {
        const pedidos = servidorFalso({ panico: [SIN_TURNO, CREADO] });

        await api.encolar({ ruta: 'panico', cuerpo: SIN_COORDENADAS, id_cliente: CLAVE_DEL_PANICO });
        await api.vaciarCola();

        expect(await api.leerCola()).toHaveLength(1);

        // Se cierra y se abre la app: la memoria nace vacía, el teléfono no.
        await abrirLaApp();

        expect(await cola.hayPanicoSinEntregar()).toBe(false);
        expect(await cola.contarAccionesPendientes()).toBe(1);

        const resultado = await api.vaciarCola();

        expect(delPanico(pedidos)).toHaveLength(2);
        expect(delPanico(pedidos)[1].clave).toBe(CLAVE_DEL_PANICO);
        expect(resultado.enviadas).toBe(1);
        expect(resultado.panicosSinEntregar).toBeUndefined();
        expect(await api.leerCola()).toEqual([]);
    });

    it('dos pánicos rechazados se quedan los dos, en su orden', async () => {
        servidorFalso({ panico: [RECHAZO] });

        await api.encolar({ ruta: 'panico', cuerpo: SIN_COORDENADAS, id_cliente: CLAVE_DEL_PANICO });
        await api.encolar({ ruta: 'panico', cuerpo: SIN_COORDENADAS, id_cliente: CLAVE_DE_LA_ACCION });

        const resultado = await api.vaciarCola();

        expect(resultado.panicosSinEntregar).toBe(2);
        expect((await api.leerCola()).map((accion) => accion.id_cliente)).toEqual([CLAVE_DEL_PANICO, CLAVE_DE_LA_ACCION]);
    });

    it('olvidarCola() lo borra y olvida la marca: nada queda para el siguiente patrullero', async () => {
        servidorFalso({ panico: [RECHAZO] });

        await api.encolar({ ruta: 'panico', cuerpo: SIN_COORDENADAS, id_cliente: CLAVE_DEL_PANICO });
        await api.vaciarCola();

        expect(await cola.hayPanicoSinEntregar()).toBe(true);

        await api.olvidarCola();

        expect(await api.leerCola()).toEqual([]);
        expect(await cola.hayPanicoSinEntregar()).toBe(false);
        expect(await cola.hayPanicoEnLaCola()).toBe(false);

        // El pánico del siguiente, aunque llevara la misma clave, no nace rechazado.
        const pedidos = servidorFalso({ panico: [CREADO] });

        await api.encolar({ ruta: 'panico', cuerpo: SIN_COORDENADAS, id_cliente: CLAVE_DEL_PANICO });

        expect((await api.vaciarCola()).enviadas).toBe(1);
        expect(delPanico(pedidos)).toHaveLength(1);
    });
});

describe('lo que NO cambia', () => {
    it('un 401 no borra ni marca el pánico: la cola queda intacta y se avisa la revocación', async () => {
        servidorFalso({ panico: [{ status: 401, cuerpo: { message: 'Unauthenticated.' } }] });

        await api.encolar({ ruta: 'panico', cuerpo: CON_COORDENADAS, id_cliente: CLAVE_DEL_PANICO });

        const resultado = await api.vaciarCola();

        expect(resultado.sesionRevocada).toBe(true);
        expect(resultado.panicosSinEntregar).toBeUndefined();

        const guardado = await api.leerCola();

        expect(guardado).toHaveLength(1);
        expect(guardado[0].cuerpo).toBe(CON_COORDENADAS);
        expect(await cola.hayPanicoSinEntregar()).toBe(false);
    });

    it('un 429 del pánico es «ahora no»: se queda, sin marca, y sale en el vaciado siguiente', async () => {
        const pedidos = servidorFalso({ panico: [{ status: 429, cuerpo: { message: 'Espera.' } }, CREADO] });

        await api.encolar({ ruta: 'panico', cuerpo: CON_COORDENADAS, id_cliente: CLAVE_DEL_PANICO });

        const primera = await api.vaciarCola();

        expect(primera.panicosSinEntregar).toBeUndefined();
        expect(primera.descartadas).toBe(0);
        expect(await cola.hayPanicoSinEntregar()).toBe(false);
        expect((await api.leerCola())[0].cuerpo).toBe(CON_COORDENADAS);

        api.olvidarEsperas();

        const segunda = await api.vaciarCola();

        expect(segunda.enviadas).toBe(1);
        expect(delPanico(pedidos).map((pedido) => pedido.clave)).toEqual([CLAVE_DEL_PANICO, CLAVE_DEL_PANICO]);
        expect(await api.leerCola()).toEqual([]);
    });

    it('sin señal el pánico se queda como siempre', async () => {
        servidorFalso({ panico: ['sin-senal'] });

        await api.encolar({ ruta: 'panico', cuerpo: CON_COORDENADAS, id_cliente: CLAVE_DEL_PANICO });

        const resultado = await api.vaciarCola();

        expect(resultado.panicosSinEntregar).toBeUndefined();
        expect(await api.leerCola()).toHaveLength(1);
        expect(await cola.hayPanicoSinEntregar()).toBe(false);
    });

    it('una acción común rechazada se sigue descartando, con el motivo de la central', async () => {
        servidorFalso({ 'incidentes/7/en-sitio': [{ status: 422, cuerpo: { message: 'El incidente cambió de patrulla.' } }] });

        await api.encolar({ ruta: 'incidentes/7/en-sitio', cuerpo: null, id_cliente: CLAVE_DE_LA_ACCION });

        const resultado = await api.vaciarCola();

        expect(resultado.descartadas).toBe(1);
        expect(resultado.mensajesDescartados).toEqual(['El incidente cambió de patrulla.']);
        expect(resultado.panicosSinEntregar).toBeUndefined();
        expect(await api.leerCola()).toEqual([]);
    });
});
```

**Paso 2 — registrar el rojo:**

```bash
bash "$S/verificar.sh" rescate-ramas-terreno 5 --rojo 'npx vitest run resources/app-terreno/panico-en-la-cola.test.ts'
```

Esperado: fallan 15 de los 16 casos (el pánico rechazado desaparece de la cola; `cola.hayPanicoSinEntregar is not a function`). Pasa sólo «una acción común rechazada se sigue descartando, con el motivo de la central», que fija lo que no cambia. `verificar.sh` registra el rojo y sale 0.

**Paso 3 — el código.**

**`resources/app-terreno/api.js`**:

```diff
--- a/resources/app-terreno/api.js
+++ b/resources/app-terreno/api.js
@@ -463,6 +463,39 @@
  */
 const RUTA_DEL_PANICO = 'panico';
 
+/*
+ * LOS PÁNICOS QUE LA CENTRAL RECHAZÓ DE PLANO, por su clave de idempotencia.
+ *
+ * Un pánico encolado que recibe un 4xx definitivo NO se descarta: se queda en
+ * la cola, y acá se anota para que este arranque de la app no lo vuelva a
+ * mandar (el mismo rechazo se repetiría en cada vaciado y gastaría su cupo).
+ * Vive SÓLO en memoria, a propósito: al volver a abrir la app nace vacío y el
+ * pánico se intenta de nuevo. `olvidarCola()` lo vacía con la cola.
+ */
+const panicosRechazados = new Set();
+
+/** Con qué se reconoce una entrada de la cola: su clave de idempotencia. */
+function claveDeLaEntrada(accion) {
+    return accion?.id_cliente ?? `sin-clave:${accion?.encoladoEn}`;
+}
+
+/**
+ * Si esta entrada es un pánico que la central rechazó y que sigue guardado.
+ *
+ * Lo usa quien cuenta lo que espera señal: un pánico rechazado NO hace cola
+ * para las demás acciones (si no, «En sitio» saldría siempre tarde detrás de
+ * él), pero sí se cuenta como pendiente y se avisa en pantalla.
+ */
+export function esPanicoRechazado(accion) {
+    return accion?.ruta === RUTA_DEL_PANICO && panicosRechazados.has(claveDeLaEntrada(accion));
+}
+
+/** La señal de `entregarUna()`: la entrada NO se quita y el vaciado sigue con la que viene. */
+const SE_QUEDA = 'se-queda';
+
+/** El cuerpo de un pánico sin coordenadas: la central usa la última posición conocida. */
+const PANICO_SIN_COORDENADAS = '{}';
+
 /** La ruta del rastro del GPS, la única que se poda por antigüedad. */
 const RUTA_DE_UBICACION = 'ubicacion';
 
@@ -600,6 +633,8 @@
         // dicen qué procedimientos abrió: se van con la cola, en el mismo paso.
         await Preferences.remove({ key: CLAVE_RETENIDAS });
         await Preferences.remove({ key: CLAVE_IDS });
+        // Los pánicos rechazados eran de la cola que se acaba de borrar.
+        panicosRechazados.clear();
         rastroEnCola = false;
     });
 }
@@ -778,6 +813,43 @@
 }
 
 /**
+ * Deja un pánico encolado SIN coordenadas, conservando su clave y su lugar.
+ *
+ * El pánico se encola con la posición que dio el GPS, y la central la valida
+ * contra el bbox de la comuna: una patrulla en el límite recibe 422 por la
+ * coordenada. Reintentar el mismo cuerpo repetiría el rechazo; sin
+ * coordenadas, la central usa la última posición conocida del móvil. Es lo
+ * mismo que ya hace el envío directo (`cuerpoSiLaRechazan` en `turno.ts`).
+ *
+ * Devuelve `false` si la sesión cambió o si la entrada ya no está.
+ */
+function quitarCoordenadasDelPanico(accion, generacionDeOrigen) {
+    return enExclusiva(async () => {
+        if (generacionDeOrigen !== generacion) {
+            return false;
+        }
+
+        const cola = await leerCola();
+        const indice = cola.findIndex(
+            (candidata) =>
+                candidata.encoladoEn === accion.encoladoEn &&
+                candidata.ruta === accion.ruta &&
+                candidata.cuerpo === accion.cuerpo,
+        );
+
+        if (indice === -1) {
+            return false;
+        }
+
+        cola[indice] = { ...cola[indice], cuerpo: PANICO_SIN_COORDENADAS };
+
+        await Preferences.set({ key: CLAVE_COLA, value: JSON.stringify(cola) });
+
+        return true;
+    });
+}
+
+/**
  * Quita de la cola UNA acción ya resuelta —enviada o descartada—, releyendo.
  *
  * Es la diferencia con lo que había antes, y es el corazón del arreglo: el
@@ -898,7 +970,15 @@
  */
 async function entregarLoPendiente() {
     const generacionDeOrigen = generacion;
-    const cuenta = { enviadas: 0, descartadas: 0, retenidas: 0, mensajesDescartados: [], sesionRevocada: false, sinRed: false };
+    const cuenta = {
+        enviadas: 0,
+        descartadas: 0,
+        retenidas: 0,
+        panicosSinEntregar: 0,
+        mensajesDescartados: [],
+        sesionRevocada: false,
+        sinRed: false,
+    };
 
     // PRIMERO lo que hizo la patrulla, en su orden; DESPUÉS el rastro. El
     // rastro no pertenece a la máquina de estado de ningún incidente, así que
@@ -911,13 +991,25 @@
             break;
         }
 
-        const accion = (await leerCola()).find((candidata) => candidata.ruta !== RUTA_DE_UBICACION);
+        // Un pánico que la central ya rechazó en este arranque no se vuelve a
+        // mandar ni frena a lo que viene detrás: se queda guardado.
+        const accion = (await leerCola()).find(
+            (candidata) => candidata.ruta !== RUTA_DE_UBICACION && ! esPanicoRechazado(candidata),
+        );
 
         if (accion === undefined) {
             break;
         }
 
-        if (! (await entregarUna(accion, cuenta, generacionDeOrigen))) {
+        const entrega = await entregarUna(accion, cuenta, generacionDeOrigen);
+
+        // El pánico rechazado sigue en la cola: no se quita, y el vaciado
+        // continúa con lo que venga detrás.
+        if (entrega === SE_QUEDA) {
+            continue;
+        }
+
+        if (! entrega) {
             break;
         }
 
@@ -946,6 +1038,9 @@
         // retenidas en el teléfono para reintentarlas o descartarlas a mano.
         // Sólo cuando hay alguna: el resto de los vaciados conserva su forma.
         ...(cuenta.retenidas > 0 ? { retenidas: cuenta.retenidas } : {}),
+        // De las descartadas, cuántas son pánicos que la central rechazó y que
+        // NO se borraron: siguen en la cola. Sólo cuando hay alguno.
+        ...(cuenta.panicosSinEntregar > 0 ? { panicosSinEntregar: cuenta.panicosSinEntregar } : {}),
         mensajesDescartados: cuenta.mensajesDescartados,
         // Lo que quedó de verdad en el almacén, no lo que este vaciado creía:
         // incluye lo que se encoló mientras corría, que es lo que hace que
@@ -1012,6 +1107,10 @@
             return false;
         }
 
+        if (accion.ruta === RUTA_DEL_PANICO) {
+            return conservarElPanico(accion, cuenta, generacionDeOrigen);
+        }
+
         return sacarSinEntregar(
             accion,
             cuenta,
@@ -1025,6 +1124,45 @@
 }
 
 /**
+ * UN PÁNICO QUE LA CENTRAL RECHAZA DE PLANO NO SE DESCARTA NUNCA.
+ *
+ * Cualquier otra acción rechazada se descarta porque la realidad ya siguió.
+ * Un pánico no: la patrulla pidió ayuda y cree que la central lo sabe.
+ *
+ * 1. Si viajó con coordenadas, se le quitan y se intenta de nuevo en esta
+ *    misma pasada: el rechazo típico es el 422 del bbox de la comuna.
+ * 2. Si aun así la central lo rechaza, SE QUEDA en la cola, anotado como
+ *    rechazado: no se vuelve a mandar hasta que la app se abra de nuevo, no
+ *    frena a lo que viene detrás, y la pantalla lo dice (`panicosSinEntregar`).
+ *
+ * Se cuenta entre las `descartadas` -igual que una foto retenida- para que
+ * quien escucha el vaciado se entere aunque no se haya enviado nada más.
+ *
+ * Devuelve `SE_QUEDA`, o `false` si la sesión cambió (el vaciado se detiene).
+ */
+async function conservarElPanico(accion, cuenta, generacionDeOrigen) {
+    if (generacionDeOrigen !== generacion) {
+        return false;
+    }
+
+    const cuerpo = accion.cuerpo ?? null;
+
+    if (cuerpo !== null && cuerpo !== PANICO_SIN_COORDENADAS) {
+        // Sale ya sin coordenadas en la vuelta siguiente del mismo vaciado.
+        // Si la entrada ya no está, la vuelta siguiente no la encuentra.
+        await quitarCoordenadasDelPanico(accion, generacionDeOrigen);
+
+        return generacionDeOrigen === generacion ? SE_QUEDA : false;
+    }
+
+    panicosRechazados.add(claveDeLaEntrada(accion));
+    cuenta.descartadas++;
+    cuenta.panicosSinEntregar++;
+
+    return SE_QUEDA;
+}
+
+/**
  * Qué se hace con una acción que la central rechazó de plano.
  *
  * Una acción cualquiera se descarta y se avisa, como siempre. Una FOTO
```

**`resources/app-terreno/api.d.ts`**:

```diff
--- a/resources/app-terreno/api.d.ts
+++ b/resources/app-terreno/api.d.ts
@@ -61,6 +61,12 @@
      */
     retenidas?: number;
     /**
+     * De las descartadas, cuántas son PÁNICOS que la central rechazó de plano
+     * y que NO se borraron: siguen en la cola y se reintentan al volver a abrir
+     * la app. Ausente cuando no hay ninguno: quien la lea usa `?? 0`.
+     */
+    panicosSinEntregar?: number;
+    /**
      * El `message` que el servidor mandó por cada acción descartada, en el
      * mismo orden (C1-M2). Nunca uno genérico: es lo único con lo que quien
      * llama puede avisarle a la patrullero qué NO quedó hecho -el caso
@@ -200,6 +206,12 @@
 
 export declare function vaciarCola(): Promise<ResultadoDeVaciado>;
 
+/**
+ * Si la entrada es un pánico que la central rechazó de plano en este arranque
+ * de la app y que sigue guardado en la cola.
+ */
+export declare function esPanicoRechazado(accion: AccionEnCola): boolean;
+
 export declare function configuracionDeReverb(): Promise<ConfiguracionDeReverb | null>;
 
 /**
```

**`resources/app-terreno/cola.ts`**:

```diff
--- a/resources/app-terreno/cola.ts
+++ b/resources/app-terreno/cola.ts
@@ -27,7 +27,7 @@
  * `catch` que lo convierta a texto antes de `sePuedeReintentar()` hace que todo
  * se descarte, y un 429 pasaría por rechazo definitivo.
  */
-import { descartarRetenida, leerCola, leerIdsDeCliente, leerRetenidas, olvidarCola, reencolarRetenida, vaciarCola } from './api.js';
+import { descartarRetenida, esPanicoRechazado, leerCola, leerIdsDeCliente, leerRetenidas, olvidarCola, reencolarRetenida, vaciarCola } from './api.js';
 import type { AccionEnCola, AccionRetenida, ResultadoDeVaciado } from './api.js';
 
 export type { AccionEnCola, AccionRetenida, ResultadoDeVaciado };
@@ -47,7 +47,20 @@
  * detrás de un recorrido viejo.
  */
 export async function contarAccionesPendientes(): Promise<number> {
-    return (await leerCola()).filter((accion) => accion.ruta !== 'ubicacion').length;
+    return (await leerCola()).filter((accion) => accion.ruta !== 'ubicacion' && !esPanicoRechazado(accion)).length;
+}
+
+/**
+ * Si entre lo encolado hay un pánico que la central rechazó y sigue guardado.
+ * Es lo que la pantalla avisa en fijo hasta que el pánico salga.
+ */
+export async function hayPanicoSinEntregar(): Promise<boolean> {
+    return (await leerCola()).some((accion) => esPanicoRechazado(accion));
+}
+
+/** Si entre lo encolado hay un pánico, rechazado o no: lo que un 401 se lleva. */
+export async function hayPanicoEnLaCola(): Promise<boolean> {
+    return (await leerCola()).some((accion) => accion.ruta === 'panico');
 }
 
 /** Lo encolado, para poder mirarlo sin tocar el almacén a mano. */
```

**Paso 4 — verde:**

```bash
bash "$S/verificar.sh" rescate-ramas-terreno 5 'npx vitest run resources/app-terreno/panico-en-la-cola.test.ts'
bash "$S/verificar.sh" rescate-ramas-terreno 5 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" rescate-ramas-terreno 5 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" rescate-ramas-terreno 5 'npx tsc --noEmit'
bash "$S/verificar.sh" rescate-ramas-terreno 5 'test -z "$(git diff --name-only -- resources/app-terreno/reintentos.js resources/app-terreno/terreno-nativo.js resources/app-terreno/cola.test.ts resources/app-terreno/evidencia-en-cola.test.ts)"'
```

Esperado: todos con `exit=0` (16 casos en el archivo nuevo). `cola.test.ts` y `evidencia-en-cola.test.ts` siguen en verde SIN tocarlos: la clave `panicosSinEntregar` sólo aparece cuando hay alguno, así que sus `toEqual` no cambian.

**Paso 5 — commit:**

```bash
git add -- resources/app-terreno/panico-en-la-cola.test.ts
git commit --only -m "fix(app-terreno): la cola no descarta un pánico que la central rechaza" -m "Un pánico ya encolado que recibía un 4xx definitivo se descartaba como cualquier acción: la central no lo tenía y el patrullero creía que sí. Ahora se queda en la cola: primero sale de nuevo sin coordenadas (el rechazo típico es el bbox) y, si la central lo rechaza igual, queda anotado en memoria, no frena a lo demás y se reintenta al volver a abrir la app." -- resources/app-terreno/panico-en-la-cola.test.ts resources/app-terreno/api.js resources/app-terreno/api.d.ts resources/app-terreno/cola.ts
```

**Aceptación:**

- Un pánico encolado con 403, 404, 409 o 422 sigue en la cola con su `id_cliente`.
- Con coordenadas y un 422, sale una segunda vez en la misma pasada con cuerpo `{}` y la misma clave.
- Rechazado, la acción que venía detrás sale en la misma pasada, y un segundo vaciado no lo vuelve a pedir.
- Con el módulo recién cargado, se pide de nuevo con la misma clave.
- `olvidarCola()` lo borra y olvida la marca.

## Tarea 6: el pánico nace con su clave de idempotencia, la pantalla dice en fijo que no llegó, y un 401 que se lo lleva lo dice; CHANGELOG

**Archivos:**

- Nuevo: `resources/app-terreno/turno-panico-sin-entregar.test.ts`
- Modificar: `resources/app-terreno/ui/Terreno.test.tsx` (un `describe` nuevo al final; nada de lo que ya hay)
- Modificar: `resources/app-terreno/turno.ts`
- Modificar: `resources/app-terreno/mensajes-de-error.js` y `resources/app-terreno/mensajes-de-error.d.ts`
- Modificar: `resources/app-terreno/turno-usado.fixture.ts` (el campo nuevo, «usado»)
- Modificar: `resources/app-terreno/ui/Terreno.tsx`
- Modificar: `CHANGELOG.md`

**Contrato:**

- **La clave.** `accionDelIncidenteSinCandado()` genera, sólo cuando `esEmergencia`, un `crypto.randomUUID()` ANTES del primer intento. Va como `Idempotency-Key` en el envío directo y como `id_cliente` de la entrada si se encola (por red, por 429 o por rechazo). Las demás acciones salen como hoy.
- **El aviso fijo.** `EstadoDeTerreno.panicoSinEntregar: boolean`, derivado de la cola en `refrescarPendientes()` (`hayPanicoSinEntregar()`), que es por donde pasa todo el que vacía. `ui/Terreno.tsx` lo pinta dentro de la región de avisos, en todas las pantallas (`avisosCon()`), con `role="alert"`, las clases del pánico propio (`aviso-central aviso-central--urgente`), `data-demo="aviso:panico-sin-entregar"`, el texto `PANICO_SIN_ENTREGAR` y sin botón. `salir()` lo deja en `false`.
- **El 401.** Si al cerrar la sesión por un 401 había un pánico en la cola —o el 401 lo recibió el propio pánico en su envío directo—, el aviso agrega `PANICO_PERDIDO_SIN_SESION`, una sola vez. La cola se sigue borrando.
- No se toca: `panico()` (dos toques, sin candado, sin esperar a la cola, sin grabar audio), `EMERGENCIA_NO_LLEGO`, `avisoDeSesionRevocada()`, `tipos.ts`, `terreno.css`, `PantallaDeTurno.tsx`.

**Paso 1 — los tests, completos.**

Crear `resources/app-terreno/turno-panico-sin-entregar.test.ts`:

```ts
/**
 * @vitest-environment node
 *
 * EL PÁNICO, DE PUNTA A PUNTA EN EL STORE: UNA SOLA CLAVE Y NUNCA EN SILENCIO.
 *
 * Tres defectos que arreglaba la rama `bugfix/claude-panico-terreno` (10-nov)
 * y que seguían vivos, reimplementados sobre el store y la cola nuevos:
 *
 * 1. El primer envío del pánico salía SIN clave de idempotencia y la cola le
 *    ponía otra: si la central lo recibía y la respuesta se perdía, el
 *    reintento creaba un SEGUNDO incidente de la misma emergencia (`c28affad`).
 * 2. Un pánico ya encolado que la central rechazaba de plano se descartaba y
 *    la pantalla no lo decía (`5ed53549`).
 * 3. Un 401 borraba la cola con el pánico adentro, diciendo sólo «quedó 1
 *    acción sin enviar» (`ac93412a`; acá sólo se arregla el SILENCIO: la
 *    custodia del pánico tras un 401 queda fuera de alcance).
 *
 * Se mide el store entero (`turno.ts`) contra `api.js` y `cola.ts` reales, con
 * un `fetch` de mentira y un almacén en memoria.
 */
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';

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
    tomarFoto: async () => 'data:image/jpeg;base64,FOTO',
    hayRed: async () => true,
    sincronizarCuandoSePueda: (): void => {},
    alVolverAlPrimerPlano: (): void => {},
    soporteDeGrabacion: async () => 'soportado',
    permisoDeMicrofono: async () => 'concedido',
    pedirPermisoDeMicrofono: async () => 'concedido',
    iniciarGrabacion: async (): Promise<{ grabacionId: string }> => ({ grabacionId: '01J8Q2Z3K4M5N6P7R8S9T0V1W2' }),
    detenerGrabacion: async (): Promise<{ tramos: number }> => ({ tramos: 0 }),
    estadoDeGrabacion: async () => ({ grabando: false, grabacionId: null, msTranscurridos: 0, tramosPendientes: 0, soportado: true }),
    leerTramoDeAudio: async () => 'T3JnUw==',
    borrarTramoDeAudio: async (): Promise<void> => {},
    borrarTodoElAudio: async (): Promise<void> => {},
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

const { guardarServidor, guardarToken, leerCola, olvidarEsperas } = await import('./api.js');
const { sincronizar } = await import('./cola.js');
const { PANICO_PERDIDO_SIN_SESION, PANICO_SIN_ENTREGAR, avisoDeSesionRevocada } = await import('./mensajes-de-error.js');
const { accionesDelTurno, escribir, leerEstado, restablecerParaPruebas } = await import('./turno.js');

const UUID = /^[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}$/;

interface Pedido {
    ruta: string;
    metodo: string;
    clave: string | null;
    cuerpo: string | null;
}

/**
 * LA CENTRAL DE MENTIRA. Respeta `Idempotency-Key` como `AccionIdempotente`:
 * guarda la primera respuesta 2xx por ruta y clave, y la repite sin crear nada.
 */
const central = {
    pedidos: [] as Pedido[],
    /** Sin señal: `fetch` lanza como lanza el navegador. */
    sinSenal: false,
    /** El estado con que contesta cada ruta POST; lo que no está contesta 2xx. */
    estados: {} as Record<string, number>,
    /** Rechaza el pánico que traiga coordenadas (el bbox de la comuna). */
    rechazaCoordenadas: false,
    /** La central procesa la ruta, pero la respuesta se pierde UNA vez. */
    pierdeLaRespuestaDe: new Set<string>(),
    /** Cuántos incidentes de pánico creó de verdad. */
    panicosCreados: 0,
    respondidas: new Map<string, { status: number; cuerpo: unknown }>(),

    reiniciar(): void {
        this.pedidos = [];
        this.sinSenal = false;
        this.estados = {};
        this.rechazaCoordenadas = false;
        this.pierdeLaRespuestaDe = new Set();
        this.panicosCreados = 0;
        this.respondidas = new Map();
    },

    ejecutar(ruta: string, metodo: string, cuerpo: string | null): { status: number; cuerpo: unknown } {
        if (metodo === 'GET') {
            return { status: this.estados[`GET ${ruta}`] ?? 200, cuerpo: ruta === 'turno' ? { patrulla: null } : {} };
        }

        const estado = this.estados[ruta];

        if (estado !== undefined && estado >= 400) {
            return { status: estado, cuerpo: { message: `La central contestó ${estado}.` } };
        }

        if (ruta === 'panico') {
            if (this.rechazaCoordenadas && cuerpo !== null && cuerpo.includes('latitud')) {
                return { status: 422, cuerpo: { message: 'La latitud está fuera de la comuna.' } };
            }

            this.panicosCreados++;

            return { status: 201, cuerpo: { incidente: { id: 90 + this.panicosCreados, folio: `INC-${90 + this.panicosCreados}` } } };
        }

        return { status: 200, cuerpo: {} };
    },
};

(globalThis as Record<string, unknown>).fetch = async (url: string, opciones: RequestInit = {}) => {
    const ruta = String(url).replace(/^.*\/api\/patrullero\//, '');
    const metodo = opciones.method ?? 'GET';
    const cabeceras = (opciones.headers ?? {}) as Record<string, string>;
    const clave = cabeceras['Idempotency-Key'] ?? null;
    const cuerpo = (opciones.body as string | undefined) ?? null;

    central.pedidos.push({ ruta, metodo, clave, cuerpo });

    if (central.sinSenal) {
        throw new TypeError('Failed to fetch');
    }

    const guardada = clave === null ? undefined : central.respondidas.get(`${metodo} ${ruta} ${clave}`);
    const respuesta = guardada ?? central.ejecutar(ruta, metodo, cuerpo);

    if (clave !== null && respuesta.status < 300) {
        central.respondidas.set(`${metodo} ${ruta} ${clave}`, respuesta);
    }

    if (central.pierdeLaRespuestaDe.delete(ruta)) {
        throw new TypeError('Failed to fetch');
    }

    return { ok: respuesta.status < 400, status: respuesta.status, headers: { get: (): string | null => null }, json: async () => respuesta.cuerpo };
};

const delPanico = (): Pedido[] => central.pedidos.filter((pedido) => pedido.ruta === 'panico');

const PATRULLA = { id: 5, codigo: 'M-05', nombre: 'Móvil 05', estado: 'en_ronda', estado_label: 'En ronda', disponible: true, es_mixto: false, en_cola: 0, checklist_salida: null };

function turnoAbierto(): void {
    escribir({ pantalla: 'turno', patrulla: PATRULLA as never, email: 'patrullero@graneros.cl' });
}

/** Los dos toques del botón: el primero arma, el segundo dispara. */
async function dispararElPanico(): Promise<void> {
    await accionesDelTurno.panico();
    await accionesDelTurno.panico();
}

/** Vuelve la señal y el arranque nativo vacía la cola, como en el teléfono. */
async function vaciarComoElTelefono(): Promise<void> {
    central.sinSenal = false;
    olvidarEsperas();
    await accionesDelTurno.anotarSincronizacion(await sincronizar());
}

function conGps(latitude: number, longitude: number): void {
    Object.defineProperty(globalThis.navigator, 'geolocation', {
        value: {
            getCurrentPosition: (ok: PositionCallback): void => {
                ok({ coords: { latitude, longitude } } as GeolocationPosition);
            },
        },
        configurable: true,
    });
}

beforeEach(async () => {
    almacen = new AlmacenDePrueba();
    (globalThis as Record<string, unknown>).window = {
        localStorage: almacen,
        addEventListener(): void {},
        removeEventListener(): void {},
    };

    // Por omisión, un teléfono sin GPS fijado: el pánico sale con cuerpo vacío.
    Object.defineProperty(globalThis.navigator, 'geolocation', { value: undefined, configurable: true });

    central.reiniciar();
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

describe('la clave de idempotencia del pánico nace antes del primer intento', () => {
    it('el envío directo ya lleva Idempotency-Key, un UUID', async () => {
        await dispararElPanico();

        expect(delPanico()).toHaveLength(1);
        expect(delPanico()[0].clave).toMatch(UUID);
        expect(central.panicosCreados).toBe(1);
        expect(await leerCola()).toEqual([]);
    });

    it('sin señal se encola con LA MISMA clave del intento directo, y el reintento la repite', async () => {
        central.sinSenal = true;

        await dispararElPanico();

        const cola = await leerCola();

        expect(cola).toHaveLength(1);
        expect(cola[0].ruta).toBe('panico');
        expect(cola[0].id_cliente).toMatch(UUID);
        expect(cola[0].id_cliente).toBe(delPanico()[0].clave);

        await vaciarComoElTelefono();

        expect(delPanico()).toHaveLength(2);
        expect(delPanico()[1].clave).toBe(delPanico()[0].clave);
        expect(await leerCola()).toEqual([]);
    });

    it('si la central lo recibió y la respuesta se perdió, el reintento NO crea un segundo incidente', async () => {
        central.pierdeLaRespuestaDe.add('panico');

        await dispararElPanico();

        // La central ya tiene el pánico; el teléfono no lo sabe y lo guarda.
        expect(central.panicosCreados).toBe(1);
        expect(await leerCola()).toHaveLength(1);

        await vaciarComoElTelefono();

        expect(delPanico()).toHaveLength(2);
        expect(delPanico()[1].clave).toBe(delPanico()[0].clave);
        // La misma clave: la central repite su respuesta y no crea nada.
        expect(central.panicosCreados).toBe(1);
        expect(await leerCola()).toEqual([]);
    });

    it('rechazado por su coordenada, se reencola sin coordenadas y CON la misma clave', async () => {
        central.rechazaCoordenadas = true;
        conGps(-33.4, -70.6);

        await dispararElPanico();

        const cola = await leerCola();

        expect(cola).toHaveLength(1);
        expect(JSON.parse(cola[0].cuerpo as string)).toEqual({});
        expect(cola[0].id_cliente).toBe(delPanico()[0].clave);
        expect(leerEstado().avisoUrgente).toBe(true);

        await vaciarComoElTelefono();

        expect(central.panicosCreados).toBe(1);
        expect(delPanico().map((pedido) => pedido.clave)).toEqual([delPanico()[0].clave, delPanico()[0].clave]);
        expect(await leerCola()).toEqual([]);
    });

    it('dos pánicos distintos llevan claves distintas: cada uno es una emergencia', async () => {
        await dispararElPanico();
        await dispararElPanico();

        expect(delPanico()).toHaveLength(2);
        expect(delPanico()[0].clave).not.toBe(delPanico()[1].clave);
        expect(central.panicosCreados).toBe(2);
    });

    it('una acción común sigue saliendo como antes en su envío directo: sin clave', async () => {
        await accionesDelTurno.alternarDisponibilidad();

        const disponibilidad = central.pedidos.filter((pedido) => pedido.ruta === 'disponibilidad');

        expect(disponibilidad).toHaveLength(1);
        expect(disponibilidad[0].clave).toBeNull();
    });
});

describe('un pánico encolado que la central rechaza se dice en fijo', () => {
    async function unPanicoQueLaCentralRechaza(): Promise<void> {
        central.sinSenal = true;

        await dispararElPanico();

        central.estados = { panico: 403 };

        await vaciarComoElTelefono();
    }

    it('sigue en la cola y el store lo marca', async () => {
        expect(leerEstado().panicoSinEntregar).toBe(false);

        await unPanicoQueLaCentralRechaza();

        expect((await leerCola()).map((accion) => accion.ruta)).toEqual(['panico']);
        expect(leerEstado().panicoSinEntregar).toBe(true);
        expect(leerEstado().pendientes).toBe(1);
        expect(leerEstado().pantalla).toBe('turno');
    });

    it('la marca no depende del aviso de turno: otro aviso no la borra', async () => {
        await unPanicoQueLaCentralRechaza();

        escribir({ aviso: 'Ronda iniciada.', avisoUrgente: false });

        expect(leerEstado().panicoSinEntregar).toBe(true);
    });

    it('con el pánico rechazado, una acción nueva sale DIRECTO: no se queda esperando detrás de él', async () => {
        await unPanicoQueLaCentralRechaza();

        const antes = central.pedidos.length;

        await accionesDelTurno.alternarDisponibilidad();

        expect(central.pedidos.slice(antes).map((pedido) => pedido.ruta)).toContain('disponibilidad');
        // Sólo el pánico sigue guardado; la disponibilidad no se encoló.
        expect((await leerCola()).map((accion) => accion.ruta)).toEqual(['panico']);
        expect(leerEstado().panicoSinEntregar).toBe(true);
        // Y el pánico no se volvió a pedir en este arranque.
        expect(delPanico()).toHaveLength(2);
    });

    it('un vaciado disparado por otra acción también lo marca, aunque nadie anote ese vaciado', async () => {
        central.sinSenal = true;

        await dispararElPanico();

        central.sinSenal = false;
        central.estados = { panico: 422 };
        olvidarEsperas();

        expect(leerEstado().panicoSinEntregar).toBe(false);

        // La acción se pone detrás de la cola: vacía primero, y ahí cae el rechazo.
        await accionesDelTurno.alternarDisponibilidad();

        expect(leerEstado().panicoSinEntregar).toBe(true);
        expect((await leerCola()).map((accion) => accion.ruta)).toEqual(['panico']);
        expect(central.pedidos.map((pedido) => pedido.ruta)).toContain('disponibilidad');
    });

    it('salir del dispositivo borra el pánico y la marca: nada queda para el siguiente', async () => {
        await unPanicoQueLaCentralRechaza();

        await accionesDelTurno.salir();

        expect(await leerCola()).toEqual([]);
        expect(leerEstado().panicoSinEntregar).toBe(false);
    });

    it('el texto fijo dice que NO llegó, qué hacer y cuándo se reintenta', () => {
        expect(PANICO_SIN_ENTREGAR).toMatch(/NO recibió/);
        expect(PANICO_SIN_ENTREGAR).toMatch(/radio/);
        expect(PANICO_SIN_ENTREGAR).toMatch(/abras la app/);
        expect(PANICO_SIN_ENTREGAR).not.toMatch(/se reintenta solo/);
    });
});

describe('un 401 que se lleva un pánico sin entregar lo dice', () => {
    it('en el vaciado: el aviso de sesión revocada agrega que el pánico NO llegó', async () => {
        central.sinSenal = true;

        await dispararElPanico();

        central.estados = { panico: 401 };

        await vaciarComoElTelefono();

        expect(leerEstado().pantalla).toBe('ingreso');
        expect(leerEstado().avisoUrgente).toBe(true);
        expect(leerEstado().aviso).toBe(`${avisoDeSesionRevocada(1)} ${PANICO_PERDIDO_SIN_SESION}`);
        // Sin sesión no se guarda nada de quien salió (Ley 21.719).
        expect(await leerCola()).toEqual([]);
        expect(leerEstado().panicoSinEntregar).toBe(false);
    });

    it('en el vaciado, sin pánico en la cola: el aviso queda como siempre', async () => {
        central.sinSenal = true;

        await accionesDelTurno.alternarDisponibilidad();

        expect((await leerCola()).map((accion) => accion.ruta)).toEqual(['disponibilidad']);

        central.estados = { disponibilidad: 401 };

        await vaciarComoElTelefono();

        expect(leerEstado().pantalla).toBe('ingreso');
        expect(leerEstado().aviso).toBe(avisoDeSesionRevocada(1));
        expect(leerEstado().aviso).not.toContain(PANICO_PERDIDO_SIN_SESION);
    });

    it('en el envío directo del pánico: no se encola, y se dice que NO llegó', async () => {
        central.estados = { panico: 401 };

        await dispararElPanico();

        expect(leerEstado().pantalla).toBe('ingreso');
        expect(leerEstado().avisoUrgente).toBe(true);
        expect(leerEstado().aviso).toContain(PANICO_PERDIDO_SIN_SESION);
        expect(await leerCola()).toEqual([]);
    });

    it('si además había otro pánico esperando, el aviso lo dice UNA sola vez', async () => {
        central.sinSenal = true;

        await dispararElPanico();

        central.sinSenal = false;
        central.estados = { panico: 401 };

        await dispararElPanico();

        const veces = leerEstado().aviso.split(PANICO_PERDIDO_SIN_SESION).length - 1;

        expect(leerEstado().pantalla).toBe('ingreso');
        expect(veces).toBe(1);
        expect(await leerCola()).toEqual([]);
    });

    it('un 401 en otra acción, con un pánico esperando, también lo dice', async () => {
        central.sinSenal = true;

        await dispararElPanico();

        // Vuelve la señal, pero la central revocó el acceso: la acción nueva se
        // pone detrás de la cola, y el vaciado recibe el 401 en el pánico.
        central.sinSenal = false;
        central.estados = { panico: 401, disponibilidad: 401 };
        olvidarEsperas();

        await accionesDelTurno.alternarDisponibilidad();

        expect(leerEstado().pantalla).toBe('ingreso');
        expect(leerEstado().aviso).toContain(PANICO_PERDIDO_SIN_SESION);
        expect(await leerCola()).toEqual([]);
    });
});
```

Agregar al FINAL de `resources/app-terreno/ui/Terreno.test.tsx`, tal cual (el `import` va ahí mismo, a nivel del módulo, igual que los que el archivo ya tiene después de sus `vi.mock`):

```tsx

/*
 * UN PÁNICO QUE LA CENTRAL RECHAZÓ Y QUE SIGUE GUARDADO SE DICE EN FIJO.
 *
 * No es un aviso de paso: no tiene «Cerrar» y no lo pisa el aviso siguiente.
 * Se ve en TODAS las pantallas con sesión, porque el rechazo típico es un turno
 * que ya se cerró y esa pantalla no es la del turno.
 */
import { PANICO_SIN_ENTREGAR } from '../mensajes-de-error';

describe('un pánico que la central rechazó y sigue guardado', () => {
    const avisoFijo = (raiz: HTMLElement) => raiz.querySelector('[data-demo="aviso:panico-sin-entregar"]');

    it('en el turno se dice en fijo, por una región asertiva y sin botón para cerrarlo', () => {
        simulado.estado = estadoDePrueba({ panicoSinEntregar: true });
        const { container } = render(<Terreno />);

        const aviso = avisoFijo(container);

        expect(aviso).not.toBeNull();
        expect(aviso?.textContent).toBe(PANICO_SIN_ENTREGAR);
        expect(aviso?.closest('[role="alert"]')).not.toBeNull();
        expect(aviso?.querySelector('button')).toBeNull();
        // Sin aviso de paso no hay «Cerrar»: el fijo no se puede descartar.
        expect(container.querySelector('.avisos__cerrar')).toBeNull();
    });

    it('sin turno abierto también se dice: es justo cuando la central lo rechaza', () => {
        simulado.estado = estadoDePrueba({ pantalla: 'sin-turno', patrulla: null, panicoSinEntregar: true });
        const { container } = render(<Terreno />);

        expect(avisoFijo(container)).not.toBeNull();
        expect(avisoFijo(container)?.textContent).toBe(PANICO_SIN_ENTREGAR);
    });

    it('convive con el aviso de paso: cerrar ése no se lleva el fijo', () => {
        simulado.estado = estadoDePrueba({ panicoSinEntregar: true, aviso: 'Ronda iniciada.', avisoUrgente: false });
        const { container } = render(<Terreno />);

        expect(avisoFijo(container)).not.toBeNull();
        expect(avisoFijo(container)?.textContent).toBe(PANICO_SIN_ENTREGAR);
        expect(container.querySelector('p.aviso[role="status"]')?.textContent).toBe('Ronda iniciada.');
    });

    it('sin pánico pendiente no se dibuja, ni con un store que no trae el campo', () => {
        simulado.estado = estadoDePrueba({ panicoSinEntregar: false });
        const sinPanico = render(<Terreno />);

        expect(avisoFijo(sinPanico.container)).toBeNull();
        sinPanico.unmount();

        const anterior = { ...estadoDePrueba() } as Record<string, unknown>;

        delete anterior.panicoSinEntregar;
        simulado.estado = anterior as unknown as EstadoDeTerreno;

        expect(avisoFijo(render(<Terreno />).container)).toBeNull();
    });
});
```

**Paso 2 — registrar el rojo:**

```bash
bash "$S/verificar.sh" rescate-ramas-terreno 6 --rojo 'npx vitest run resources/app-terreno/turno-panico-sin-entregar.test.ts resources/app-terreno/ui/Terreno.test.tsx'
```

Esperado: en el archivo nuevo fallan 15 de 17 (pasan «una acción común sigue saliendo… sin clave» y «en el vaciado, sin pánico en la cola…»); en `Terreno.test.tsx` fallan 3 de los 4 nuevos y los 55 que ya había siguen pasando.

**Paso 3 — el código.**

**`resources/app-terreno/mensajes-de-error.js`**:

```diff
--- a/resources/app-terreno/mensajes-de-error.js
+++ b/resources/app-terreno/mensajes-de-error.js
@@ -67,6 +67,25 @@
     'La central no recibió tu aviso de emergencia: quedó guardado y se reintenta solo. Pide apoyo por radio ahora mismo.';
 
 /**
+ * Lo que se lee, EN FIJO, mientras haya en la cola un pánico que la central
+ * rechazó de plano.
+ *
+ * El pánico no se borra, pero tampoco llegó: quien lo pidió tiene que saberlo
+ * ahora y usar la radio. Dice además cuándo se vuelve a intentar, porque «se
+ * reintenta solo» sería mentira: la app no insiste contra un rechazo hasta que
+ * se la abre de nuevo.
+ */
+export const PANICO_SIN_ENTREGAR =
+    'La central NO recibió tu aviso de pánico: lo rechazó. Pide apoyo por radio o por teléfono ahora mismo. El aviso sigue guardado y se vuelve a enviar cuando cierres y abras la app.';
+
+/**
+ * Lo que se agrega al aviso de una sesión que se cerró (401) cuando se llevó
+ * un pánico que no había llegado: sin sesión no se puede guardar ni reenviar.
+ */
+export const PANICO_PERDIDO_SIN_SESION =
+    'Tu aviso de pánico NO llegó a la central: pide apoyo por radio o por teléfono ahora mismo.';
+
+/**
  * Lo que se lee en la pantalla de ingreso cuando la central revocó el acceso.
  *
  * EL CASO QUE MOTIVA ESTO: el operador corre `terreno:revocar-tokens` con la
```

**`resources/app-terreno/mensajes-de-error.d.ts`**:

```diff
--- a/resources/app-terreno/mensajes-de-error.d.ts
+++ b/resources/app-terreno/mensajes-de-error.d.ts
@@ -14,6 +14,10 @@
 
 /** La frase del pánico que la central rechazó: quedó en la cola y hay que usar la radio. */
 export declare const EMERGENCIA_NO_LLEGO: string;
+/** El aviso fijo mientras haya en la cola un pánico que la central rechazó. */
+export declare const PANICO_SIN_ENTREGAR: string;
+/** Lo que se agrega al aviso de una sesión cerrada que se llevó un pánico sin entregar. */
+export declare const PANICO_PERDIDO_SIN_SESION: string;
 
 /**
  * Lo que se lee en el ingreso cuando la central revocó el acceso del teléfono,
```

**`resources/app-terreno/turno.ts`**:

```diff
--- a/resources/app-terreno/turno.ts
+++ b/resources/app-terreno/turno.ts
@@ -48,6 +48,8 @@
 import {
     borrarRetenida,
     contarAccionesPendientes,
+    hayPanicoEnLaCola,
+    hayPanicoSinEntregar,
     idsDeCliente,
     olvidarTodo,
     pendientes as loQueEsperaSenal,
@@ -94,6 +96,7 @@
 import {
     avisoDeSesionRevocada,
     EMERGENCIA_NO_LLEGO,
+    PANICO_PERDIDO_SIN_SESION,
     mensajeDeError,
     mensajeDeEsperaDeLaCentral,
     NO_SE_PUDO_GUARDAR,
@@ -280,6 +283,13 @@
      * informa: lo atiende y lo cierra la central, y no es `incidente`.
      */
     panicoPropio: PanicoPropio | null;
+    /**
+     * Hay un pánico guardado en la cola que la central RECHAZÓ de plano: no se
+     * borró, no llegó, y se reintenta al volver a abrir la app. La pantalla lo
+     * dice en fijo (`role="alert"`) mientras siga ahí. Se deriva de la cola en
+     * `refrescarPendientes()`: nadie lo escribe a mano.
+     */
+    panicoSinEntregar: boolean;
 
     // Fase 4.5: galería del procedimiento (F4-42)
     /**
@@ -586,6 +596,7 @@
     tema: 'auto',
     resumen: null,
     panicoPropio: null,
+    panicoSinEntregar: false,
     fotoPorEnviar: null,
     fotosRetenidas: [],
     cierreConPendientes: null,
@@ -1439,7 +1450,14 @@
 
     habiaEvidenciaEnLaCola = cola.some((accion) => esDeProcedimiento(accion.ruta));
 
-    escribir({ pendientes: cola.length, rutasEncoladas: cola.map((accion) => accion.ruta) });
+    // Un pánico que la central rechazó sigue en la cola: se dice en fijo.
+    const panicoSinEntregar = await hayPanicoSinEntregar();
+
+    if (salioDesde(generacion)) {
+        return;
+    }
+
+    escribir({ pendientes: cola.length, rutasEncoladas: cola.map((accion) => accion.ruta), panicoSinEntregar });
 }
 
 /** Relee las fotos retenidas y deja en el store lo que se dibuja de ellas (sin la imagen). */
@@ -1596,9 +1614,13 @@
     // token, y la cola, la foto y el estado quedarían en el teléfono para el
     // siguiente (Ley 21.719). Se corre `salir()` entero, no sólo se avisa.
     if (estadoDelError(error) === 401) {
+        // Se mira ANTES: `salir()` borra la cola, y con ella el pánico que
+        // estuviera esperando. Perderlo sin decirlo es lo que no puede pasar.
+        const habiaPanico = await habiaUnPanicoEsperando();
+
         await accionesDelTurno.salir();
 
-        escribir({ aviso: mensajeDeError(error, contexto), avisoUrgente: true });
+        escribir({ aviso: conPanicoPerdido(mensajeDeError(error, contexto), habiaPanico), avisoUrgente: true });
 
         return;
     }
@@ -1610,6 +1632,27 @@
 }
 
 /**
+ * Si en la cola hay un pánico que todavía no llegó a la central.
+ *
+ * Nunca lanza: se consulta justo antes de cerrar la sesión por un 401, y un
+ * almacén que falla no puede impedir ese cierre (Ley 21.719).
+ */
+async function habiaUnPanicoEsperando(): Promise<boolean> {
+    try {
+        return await hayPanicoEnLaCola();
+    } catch (error) {
+        console.error(error);
+
+        return false;
+    }
+}
+
+/** El aviso de una sesión que se cerró, diciendo además que se llevó un pánico. */
+function conPanicoPerdido(aviso: string, habiaPanico: boolean): string {
+    return habiaPanico ? `${aviso} ${PANICO_PERDIDO_SIN_SESION}` : aviso;
+}
+
+/**
  * La confirmación háptica, sin esperarla y sin que pueda fallar hacia arriba.
  *
  * Es cortesía, no parte de la acción: si el plugin rechaza o nunca contesta, la
@@ -1847,6 +1890,14 @@
 
     const generacion = generacionDeSesion();
 
+    // LA CLAVE DE IDEMPOTENCIA DE LA EMERGENCIA NACE ACÁ, UNA VEZ, antes del
+    // primer intento, y es la misma en el envío directo y en la cola. Si la
+    // central recibió el pánico y la respuesta se perdió por el camino, el
+    // reintento desde la cola lleva la misma clave: la central la reconoce y
+    // no crea un segundo incidente de la misma emergencia.
+    const clave = esEmergencia ? crypto.randomUUID() : null;
+    const extra: ExtraDeLaCola = clave === null ? {} : { id_cliente: clave };
+
     vibrar();
 
     try {
@@ -1876,7 +1927,11 @@
             }
         }
 
-        await pedir(ruta, { method: 'POST', body: cuerpo });
+        await pedir(ruta, {
+            method: 'POST',
+            body: cuerpo,
+            ...(clave === null ? {} : { headers: { 'Idempotency-Key': clave } }),
+        });
 
         // Llegó, pero quien la mandó ya salió: recargar el turno ahora sería
         // pedirlo con la sesión (o sin token) del siguiente.
@@ -1920,7 +1975,7 @@
 
             // Si `salir()` cayó mientras la petición estaba en vuelo, o si el
             // almacén rechazó la escritura, no se encola ni se cuenta.
-            if ((await guardarEnLaCola(ruta, paraLaCola, generacion)) === 'encolada') {
+            if ((await guardarEnLaCola(ruta, paraLaCola, generacion, extra)) === 'encolada') {
                 await refrescarPendientes();
 
                 if (esRechazoDeUnaEmergencia) {
@@ -1940,6 +1995,13 @@
 
         await avisar(error, 'simple');
 
+        // La emergencia que recibió un 401 no se pudo guardar: no hay sesión a
+        // la que pertenezca. `avisar()` ya cerró la sesión; acá se dice, además,
+        // que el pánico NO llegó.
+        if (esEmergencia && estadoDelError(error) === 401 && !estado.aviso.includes(PANICO_PERDIDO_SIN_SESION)) {
+            escribir({ aviso: conPanicoPerdido(estado.aviso, true), avisoUrgente: true });
+        }
+
         return 'perdida';
     } finally {
         // Tras `salir()` el candado ya es del siguiente: soltarlo acá dejaría
@@ -3899,6 +3961,7 @@
             tema: estadoInicial.tema,
             resumen: null,
             panicoPropio: null,
+            panicoSinEntregar: false,
             fotoPorEnviar: null,
             fotosRetenidas: [],
             cierreConPendientes: null,
@@ -4723,6 +4786,8 @@
         mensajesDescartados?: string[];
         /** De lo descartado, cuántas fotos quedaron retenidas en el teléfono (`ResultadoDeVaciado.retenidas`). */
         retenidas?: number;
+        /** De lo descartado, cuántos pánicos rechazó la central y siguen en la cola (`ResultadoDeVaciado.panicosSinEntregar`). */
+        panicosSinEntregar?: number;
         /**
          * La generación con la que salió el vaciado (`ResultadoDeVaciado`).
          * Si `salir()` corrió mientras viajaba, el resultado es de quien ya
@@ -4740,10 +4805,11 @@
         if (resultado.sesionRevocada === true) {
             // El número se lee ANTES: `salir()` vacía la cola y el contador.
             const sinEnviar = resultado.pendientes;
+            const habiaPanico = await habiaUnPanicoEsperando();
 
             await accionesDelTurno.salir();
 
-            escribir({ aviso: avisoDeSesionRevocada(sinEnviar), avisoUrgente: true });
+            escribir({ aviso: conPanicoPerdido(avisoDeSesionRevocada(sinEnviar), habiaPanico), avisoUrgente: true });
 
             return;
         }
```

**`resources/app-terreno/turno-usado.fixture.ts`** (el doble «usado» de `borrado-al-salir.test.ts`: con el campo en `true`, ese test cobra que `salir()` lo devuelve a `false`):

```diff
--- a/resources/app-terreno/turno-usado.fixture.ts
+++ b/resources/app-terreno/turno-usado.fixture.ts
@@ -92,6 +92,7 @@
     novedadesSinVer: 2,
     apoyoDePanico: { incidenteId: 88, codigoMovil: 'P-02', sinAsignar: true },
     panicoPropio: { incidente_id: 90, folio: 'INC-90', estado: 'asignado', estado_label: 'Asignado', apoyo: 'P-03' },
+    panicoSinEntregar: true,
     detalleDeApoyo: {
         incidenteId: 88,
         folio: 'INC-88',
```

**`resources/app-terreno/ui/Terreno.tsx`**:

```diff
--- a/resources/app-terreno/ui/Terreno.tsx
+++ b/resources/app-terreno/ui/Terreno.tsx
@@ -19,6 +19,7 @@
     verApoyoDePanico,
     verNovedades,
 } from '../turno';
+import { PANICO_SIN_ENTREGAR } from '../mensajes-de-error';
 import { textoDelPanicoPropio } from '../panico-propio';
 import { versionDeLaApp } from '../version';
 import { Avisos } from './Avisos';
@@ -132,6 +133,12 @@
     // El banner de grabación va en la región de avisos, pegada a la barra de
     // acción: es permanente y no puede irse con el scroll (spec §3.2).
     // `extra`: lo que se pinta dentro de la misma región, hoy sólo en el turno.
+    // Un pánico que la central rechazó y que sigue guardado: se dice EN FIJO y
+    // en TODAS las pantallas con sesión (el rechazo típico es un turno que ya
+    // se cerró, y esa pantalla no es la del turno). No tiene «Cerrar»: sólo se
+    // va cuando el pánico sale o cuando la sesión termina. `?? false`: un store
+    // de un APK anterior (o el doble de los tests) no trae el campo.
+    const panicoSinEntregar = estado.panicoSinEntregar ?? false;
     const avisosCon = (extra?: ReactNode) => (
         <>
             <RelojDeGrabacion
@@ -147,6 +154,15 @@
                 tono={aviso.mensaje === estado.aviso ? estado.avisoTono : 'advertencia'}
                 alCerrar={() => escribir({ aviso: '', avisoUrgente: false })}
             >
+                {panicoSinEntregar ? (
+                    <div className="avisos-central">
+                        <div role="alert">
+                            <div className="aviso-central aviso-central--urgente" data-demo="aviso:panico-sin-entregar">
+                                <p className="aviso-central__texto">{PANICO_SIN_ENTREGAR}</p>
+                            </div>
+                        </div>
+                    </div>
+                ) : null}
                 {extra}
             </Avisos>
         </>
```

**`CHANGELOG.md`**: agregar esta entrada como PRIMERA viñeta de `### Corregido`, bajo `## [Sin publicar]` (dejando una línea en blanco después; si `### Corregido` no existe bajo `## [Sin publicar]`, se crea después de `### Cambiado`), sin tocar ninguna otra:

```markdown
- **El pánico de terreno no espera, no comparte cupo y no se descarta en silencio.** Se rescató lo vigente de dos ramas del 10-nov que nunca se publicaron. En el servidor: el pánico cuenta en su propio cupo (`terreno-panico`, 30 por minuto y por usuario) y ya no en el de las acciones, así que ni 120 acciones seguidas ni una ráfaga del GPS lo dejan en 429; las subidas de audio tienen el suyo (`audio-terreno`, 20 por minuto y por usuario) y no queda ningún `throttle:120,1` en `/api/patrullero/*`; el canal en vivo del turno exige seguir teniendo el rol patrullero; y la foto de un procedimiento se guarda bajo lock, recomprobando que siga abierto. En la app (**llega a los teléfonos con un APK nuevo**): el pánico nace con su clave de idempotencia antes del primer envío (si la respuesta se pierde, el reintento ya no crea un segundo incidente); un pánico guardado que la central rechaza ya no se borra: se reintenta sin coordenadas y, si la central lo rechaza igual, queda guardado, la pantalla lo dice en fijo («La central NO recibió tu aviso de pánico…») y se vuelve a enviar al cerrar y abrir la app; y si la central revoca el acceso con un pánico sin entregar, el aviso de ingreso lo dice. Queda pendiente de decisión: custodiar ese pánico después de un 401, validar la estructura del audio Ogg y redactar datos personales de la descripción que sale a terreno.
```

**Paso 4 — verde:**

```bash
bash "$S/verificar.sh" rescate-ramas-terreno 6 'npx vitest run resources/app-terreno/turno-panico-sin-entregar.test.ts resources/app-terreno/ui/Terreno.test.tsx resources/app-terreno/panico-en-la-cola.test.ts'
bash "$S/verificar.sh" rescate-ramas-terreno 6 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" rescate-ramas-terreno 6 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" rescate-ramas-terreno 6 'npx tsc --noEmit'
bash "$S/verificar.sh" rescate-ramas-terreno 6 'test -z "$(git diff --name-only -- resources/app-terreno/tipos.ts resources/app-terreno/ui/terreno.css resources/app-terreno/ui/PantallaDeTurno.tsx resources/app-terreno/turno-panico.test.ts resources/app-terreno/borrado-al-salir.test.ts resources/app-terreno/turno-evidencia-sin-senal.test.ts)"'
bash "$S/verificar.sh" rescate-ramas-terreno 6 'test "$(sed -n "/^    async panico(): Promise<void> {/,/^    },/p" resources/app-terreno/turno.ts | grep -c "await accionDelIncidenteSinCandado")" = 1 && test "$(sed -n "/^    async panico(): Promise<void> {/,/^    },/p" resources/app-terreno/turno.ts | grep -c -i -E "grabacion|microfono")" = 0'
```

Esperado: todos con `exit=0` (17 casos en el archivo nuevo, 59 en `Terreno.test.tsx`). `turno-panico.test.ts`, `borrado-al-salir.test.ts` y `turno-evidencia-sin-senal.test.ts` siguen en verde SIN tocarlos. El último comando afirma que `panico()` sigue siendo la función de siempre (un solo envío) y que no menciona ninguna grabación ni el micrófono.

**Paso 5 — commit:**

```bash
git add -- resources/app-terreno/turno-panico-sin-entregar.test.ts
git commit --only -m "fix(app-terreno): el pánico nace con su clave y la pantalla dice en fijo cuando la central no lo recibió" -m "El primer envío del pánico salía sin clave de idempotencia y la cola le ponía otra: una respuesta perdida creaba un segundo incidente. Ahora la clave nace antes del primer intento y es la misma en la cola. Un pánico guardado que la central rechazó se dice en fijo, con qué hacer y cuándo se reintenta; y un 401 que se lleva un pánico sin entregar lo dice en el aviso de ingreso." -- resources/app-terreno/turno-panico-sin-entregar.test.ts resources/app-terreno/ui/Terreno.test.tsx resources/app-terreno/turno.ts resources/app-terreno/mensajes-de-error.js resources/app-terreno/mensajes-de-error.d.ts resources/app-terreno/turno-usado.fixture.ts resources/app-terreno/ui/Terreno.tsx CHANGELOG.md
```

**Aceptación:**

- El envío directo del pánico lleva `Idempotency-Key` (UUID); encolado, lleva esa misma clave; con la respuesta perdida, la central de prueba crea UN incidente.
- Con un pánico rechazado en la cola, `panicoSinEntregar` es `true`, el aviso fijo se ve en el turno y sin turno, no tiene botón, y una acción nueva sale directo.
- Tras `salir()`, `panicoSinEntregar` es `false` y la cola está vacía.
- Un 401 con un pánico en la cola deja el aviso de sesión revocada MÁS `PANICO_PERDIDO_SIN_SESION`, una sola vez; sin pánico, el aviso queda como antes.

## Verificación final

Después del commit de la Tarea 6, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" rescate-ramas-terreno final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" rescate-ramas-terreno final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" rescate-ramas-terreno final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia'
bash "$S/verificar.sh" rescate-ramas-terreno final 'npx vitest run'
bash "$S/verificar.sh" rescate-ramas-terreno final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" rescate-ramas-terreno final 'npx tsc --noEmit'
bash "$S/verificar.sh" rescate-ramas-terreno final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" rescate-ramas-terreno final './vendor/bin/pint --test'
bash "$S/verificar.sh" rescate-ramas-terreno final 'red-team-fuzzer --base <<BASE>> .'
bash "$S/verificar.sh" rescate-ramas-terreno final 'universal-pattern-detector --with-semgrep --base <<BASE>> .'
bash "$S/verificar.sh" rescate-ramas-terreno final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|node_modules/|public/build/)")"'
bash "$S/verificar.sh" rescate-ramas-terreno final 'test "$(git diff --name-only <<BASE>> | LC_ALL=C sort | tr "\n" " ")" = "CHANGELOG.md app/Http/Controllers/Api/ProcedimientoController.php app/Providers/AppServiceProvider.php resources/app-terreno/api.d.ts resources/app-terreno/api.js resources/app-terreno/cola.ts resources/app-terreno/mensajes-de-error.d.ts resources/app-terreno/mensajes-de-error.js resources/app-terreno/panico-en-la-cola.test.ts resources/app-terreno/turno-panico-sin-entregar.test.ts resources/app-terreno/turno-usado.fixture.ts resources/app-terreno/turno.ts resources/app-terreno/ui/Terreno.test.tsx resources/app-terreno/ui/Terreno.tsx routes/api.php routes/channels.php tests/Feature/CanalDelTurnoSinRolPatrulleroTest.php tests/Feature/CupoDelAudioDeTerrenoTest.php tests/Feature/CupoDelPanicoTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php tests/Feature/Strix/FotoProcedimientoFinalizadoTest.php "'
bash "$S/verificar.sh" rescate-ramas-terreno final 'test "$(git rev-parse bugfix/claude-panico-terreno)" = 850e7ead7977d21b23444c6a7649c0af71d35c9f && test "$(git rev-parse bugfix/codex-terreno-resto)" = 903d4774d577cca0018abefd3c9317133c47492c'
```

- Las tres primeras son la suite completa de Pest, con la partición de `make test` y en dos mitades por orden alfabético (un solo proceso agota los 512M de `phpunit.xml`). Entre las dos cubren `tests/Unit` y todo `tests/Feature`.
- `npx vitest run` es lo mismo que `npm run test:js`. Bajo carga, algún caso ajeno puede pasarse de su plazo: si falla un archivo que este plan no toca y pasa corrido solo, se anota en `reporte.md` y se vuelve a correr completo hasta registrar el `exit=0`. No se edita ese test.
- Si falla un test que no es de este cambio, se comprueba en un worktree limpio de `<<BASE>>` con el mismo comando; si allá también falla, se anota en `reporte.md` y no se toca.
- Si `pint --test` marca un archivo de este plan, se corrige con `./vendor/bin/pint <archivo>` y se agrega un commit `style(...)` aparte, sólo de esos archivos.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan y se vuelve a correr. Un hallazgo preexistente fuera del diff se anota en `reporte.md`. Del detector de patrones sólo obliga un hallazgo con `conveniencia.conveniente == true`. Los escáneres no prueban ausencia de vulnerabilidades.
- El penúltimo comando comprueba que se tocaron exactamente los archivos de este plan; el último, que las dos ramas viejas siguen en su commit (nadie las movió, fusionó ni borró).
- En `.superpowers/minimax/rescate-ramas-terreno/reporte.md`: `git log --oneline -7`, las últimas 40 líneas de `verificacion.txt` y, explícitamente, lo que queda sin probar: el comportamiento en un teléfono real (hace falta un APK nuevo), el aviso fijo en el dispositivo (claro y oscuro, lector de pantalla, que no tape la barra de acción) y un pánico real rechazado por la central con el turno ya cerrado.

## Lo que nunca se afloja

- **El pánico nunca espera.** Sigue saliendo directo, sin candado `ocupado` y sin ponerse detrás de la cola; `insertar()` lo sigue poniendo a la cabeza; el vaciado sigue mandando las acciones (pánico primero) antes que el rastro. Este plan no le agrega espera, confirmación, diálogo ni condición, y no le quita la exención de versión mínima.
- **El pánico nunca comparte cupo.** `POST panico` cuenta sólo en `terreno-panico`, por usuario. No vuelve a `terreno-acciones`, no se le suma un segundo `throttle`, no se usa `withoutMiddleware()` para sacarlo de un grupo, y el tope no se baja de 30 por minuto. El rastro y las acciones no pueden gastarle cupo, ni él a ellos.
- **El pánico nunca se descarta en silencio.** Un pánico en la cola sólo sale de ella porque la central lo aceptó, o porque la sesión terminó (`salir()`: cierre de turno confirmado, «Salir del dispositivo» o un 401) —y en el 401 el aviso lo dice—. Ningún 4xx lo borra. Mientras siga rechazado, el aviso fijo está en pantalla y no se puede cerrar.
- **El pánico no graba audio.** `panico()` no inicia, no detiene y no consulta ninguna grabación, y no pide el micrófono (decisión del dueño, 17-nov-2026). Este plan no agrega ni una llamada a los plugins de audio.
- **Nada de un patrullero queda para el siguiente.** La marca de los pánicos rechazados vive sólo en memoria y `olvidarCola()` la vacía; no se agrega ningún almacén ni ninguna custodia después del cierre de sesión. Todo lo que escribe la cola sigue comprobando la generación de la sesión.
- **La idempotencia no cambia en el servidor.** `AccionIdempotente` no se toca: por usuario, por ruta y por clave. La clave del pánico es un UUID sin ningún dato de la persona.
- **Los cupos son por usuario, nunca por IP**, y viven en `AppServiceProvider::boot()` (producción corre `route:cache`). No se desactivan en `testing` y no se agrega ninguna variable de entorno.
- **La autorización no se toca**, salvo para endurecerla: versión mínima, `auth:sanctum`, habilidad exacta `terreno`, rol patrullero y turno abierto siguen donde están; el canal del turno suma el rol; la rama de la central (`view_any_incidente`) queda igual.
- **Sin coordenadas, tokens ni contenido en logs.** No se agrega ningún `Log::`, `logger()` ni `console.log`; los `console.error` nuevos reciben sólo el objeto de error.
- **Los tests no se debilitan.** Los archivos nuevos se copian tal cual. De los existentes cambian sólo: el caso reemplazado de `CuposDeTerrenoSeparadosTest.php` (Tarea 1), el caso y el `use` agregados a `FotoProcedimientoFinalizadoTest.php` (Tarea 4), el `describe` agregado a `ui/Terreno.test.tsx` y el campo agregado a `turno-usado.fixture.ts` (Tarea 6).
- **Las ramas viejas no se tocan**: ni merge, ni rebase, ni cherry-pick, ni borrado. De ellas sólo se lee.

## Fuera de alcance

- **Custodiar el pánico después de un 401 y reenviarlo al volver a entrar** (`ac93412a`). El caso es real (`terreno:revocar-tokens` en cada despliegue), pero contradice la decisión de `evidencia-sin-senal` de no dejar nada de un usuario en el teléfono tras el cierre de sesión y exige dueño, plazo, reenvío con la sesión correcta y borrado selectivo. Necesita una decisión del dueño; mientras tanto, el aviso de ingreso dice que el pánico no llegó.
- **Conservar una cola ilegible** (`65332553`): sin caso observado, y agregaría un almacén con el texto crudo de la cola.
- **Validar la estructura Ogg/Opus del audio** (`6ed0e1ce`): puede rechazar un tramo interrumpido, que entonces no sube nunca. Sólo con audio grabado por el APK real, incluido un tramo cortado.
- **Redactar datos personales de la descripción que sale a terreno** (`a11b2629`): decisión operativa y legal del dueño.
- **El componente `AlertaDePanico` y su CSS** (`850e7ead`): no existe en el destino.
- Un botón «Reintentar ahora» para el pánico rechazado, un reintento periódico, un vencimiento del pánico guardado y avisar a la central por otro canal.
- Usar la clave de idempotencia en el intento directo de las acciones que no son el pánico.
- Mover el `throttle` delante de `SoloHabilidadDeTerreno` en los dos grupos sin turno (el descarte y las subidas de audio), como hizo `rastro-seguimiento` con los grupos con turno.
- El tamaño máximo de un tramo de audio, `AudioController`, `AccionIdempotente`, `SoloPatrulleroConTurno`, `ExigirVersionMinimaDeTerreno`, `CanalesPorTokenSoloDeTerreno` y `reintentos.js`.
- Que el pánico inicie una grabación de audio (el dueño decidió que NO).
- `android/`, los plugins nativos, `terreno-nativo.js`, `e2e/`, `tests/js/`, el espejo de demostración y los manuales.
- CSS nuevo (`resources/app-terreno/ui/terreno.css`), variables de entorno, `.env.example`, `config/` y `docs/`.
- Fusionar, rebasar, publicar o borrar `bugfix/claude-panico-terreno` y `bugfix/codex-terreno-resto`. Archivarlas (una etiqueta `archivo/…` y quitar la rama) es una decisión del dueño posterior a la aprobación de este plan.
- `git push`, PR, merge, despliegue y cualquier acción sobre producción. Reconstruir o publicar el APK, subir `TERRENO_VERSION_VIGENTE` o `TERRENO_VERSION_MINIMA`.
- Los demás sistemas municipales.

PLAN_LISTO
