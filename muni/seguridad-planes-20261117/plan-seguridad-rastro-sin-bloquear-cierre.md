# Plan: el rastro del GPS deja de bloquear el cierre de turno y las acciones de terreno (cupos separados, lote de posiciones y cola por lotes)

## Diagnóstico

### Lo que pasó en producción (17-nov-2026, verificado con los logs del servidor)

- Una patrulla volvió de unos 38 minutos sin enviar. Al recuperar la señal la app soltó **468 `POST /api/patrullero/ubicacion` en 8 segundos**.
- **347 recibieron 429** y quedaron en la cola del teléfono.
- «Cerrar turno» falló una y otra vez con el texto crudo **«Too Many Attempts.»**.
- La pantalla decía **«227 acciones esperando señal — se envían solas cuando vuelva la señal»** con el teléfono en línea.

### Causa raíz, con archivo:línea reales (base `origin/develop` = `16519cd1`)

1. **Un solo cupo para todo.** `routes/api.php:118` pone `throttle:120,1` (sin nombre) al grupo entero de `/api/patrullero/*`: `ubicacion` (`:124`), `panico` (`:126`), `turno/cerrar` (`:152`), rondas (`:161-162`), incidentes (`:164-166`). El grupo de `routes/api.php:219` (audio, dictados y descartes) repite `throttle:120,1`. Un throttle sin nombre se indexa sólo por el usuario autenticado, así que **los dos grupos comparten UN contador de 120 por minuto y por usuario**: el rastro y las acciones gastan del mismo cupo.
2. **El cierre va detrás de la cola.** `resources/app-terreno/turno.ts:3451-3543` (`cerrarTurno()`): llama `sincronizar()` en `:3475` y recién después `pedir('turno/cerrar')` en `:3498`. El vaciado es `entregarLoPendiente()` en `resources/app-terreno/api.js:559-647`: manda **una entrada por petición**, en FIFO, y se detiene en el primer fallo reintentable (`:607-611`). Con 119 puntos o más en la cola, el cierre recibe 429 siempre.
3. **Toda acción nueva hace cola detrás del rastro.** `resources/app-terreno/turno.ts:1425-1478` (`ponerseDetrasDeLaCola()`): si la cola no está vacía (`contarPendientes()` en `:1430` y `:1457`, que cuenta también los puntos del GPS), la acción nueva se encola DETRÁS. Con 227 puntos pendientes, «Aceptar», «En sitio» y «Resolver» se guardaban en vez de salir. Este punto no estaba en el diagnóstico recibido.
4. **Cada punto del GPS sale directo y en paralelo.** `resources/app-terreno/terreno-nativo.js:262-307` (`reportarUbicacion()`): `pedir('ubicacion')` en `:293` sin mirar si hay cola ni si hubo un 429; lo rechazado se encola en `:297`. Lo llama el oyente del plugin en `:107-118`, una vez por posición: las posiciones atrasadas llegan todas juntas. La cola es FIFO y sólo el pánico se adelanta (`api.js:385-401`, `insertar()`); el rastro encolado tiene tope de 500 puntos (`api.js:377`, se podan los más antiguos).
5. **La espera es fija y `Retry-After` no se puede leer.** `resources/app-terreno/terreno-nativo.js:560` (`ESPERA_ENTRE_REINTENTOS = 60_000`, usado en `:596`). `pedir()` (`api.js:241-300`) nunca mira las cabeceras de la respuesta. Y aunque las mirara: `config/cors.php:56` deja `'exposed_headers' => []`, y dentro del APK toda llamada es de origen cruzado (`https://localhost`), así que el WebView **no le deja leer `Retry-After`** a la app. `POST ubicacion` (`app/Http/Controllers/Api/PatrulleroController.php:641-672`) acepta un punto por petición.
6. **El 429 se ve en inglés y el rótulo miente.** `resources/app-terreno/mensajes-de-error.js:200-203` (`pareceIngles()`): «Too Many Attempts.» no trae ninguna de las palabras de la lista, así que `mensajeDeError()` (`:212-243`) lo devuelve tal cual en `:234-236`. El rótulo vive en `resources/app-terreno/ui/ColaPendiente.tsx:28` y `:31` (montado en `ui/PantallaDeTurno.tsx:219`): dice «esperando señal» siempre que haya algo en la cola, haya señal o no.

### Hechos comprobados que condicionan el arreglo

- **Cerrado el turno, el servidor no acepta rastro.** `app/Http/Middleware/SoloPatrulleroConTurno.php:44-46` responde 403 a todo `/api/patrullero/*` salvo `turno` cuando no hay turno abierto, y `app/Support/Terreno/SelloDeCaptura.php` ata cada punto al turno. Además `cerrarTurno()` corre `salir()` apenas el servidor confirma (`turno.ts:3525`), y `salir()` borra el token y la cola (Ley 21.719: el teléfono rota entre patrulleros). **No se puede seguir vaciando el rastro después del cierre sin rediseñar eso.** Lo mínimo que resuelve: el rastro sale ANTES del cierre, por lotes (500 puntos son 5 peticiones, con cupo propio) y después de las acciones; si el rastro no sale, el cierre se manda igual.
- **`POST ubicacion` no usa `Idempotency-Key`** (`routes/api.php:124` no lleva `AccionIdempotente`; `tests/Feature/AccionIdempotenteTest.php:157` lo fija). El lote tampoco la lleva. Para que un fallo a medias no deje medio lote guardado, el lote se guarda en una transacción (todo o nada).
- **Los limitadores con nombre viven en `app/Providers/AppServiceProvider.php`** (`terreno-token` en `:491`, `terreno-apk` en `:522`, `consola` en `:635`), no en los archivos de rutas: producción corre `php artisan route:cache` (`docker/docker-entrypoint.prod.sh:87`) y un `RateLimiter::for()` en un archivo de rutas no se registraría (`routes/consola.php:39-42`).
- **La app es SÓLO el APK.** La PWA de terreno se retiró (`routes/web.php:322-324`; `public/sw.js` es una lápida). El bundle viaja dentro del APK: **no hay service worker ni versión de caché que subir**. La app nueva llega a los teléfonos únicamente con un APK nuevo (etiqueta `vX.Y.Z` → `.github/workflows/apk.yml` → catálogo de `dispositivos-graneros`), que está fuera de este plan. Por eso las Tareas 1 y 2 (servidor) tienen que arreglar por sí solas a los teléfonos SIN actualizar.
- **Qué gana un teléfono sin actualizar con sólo el servidor nuevo:** su ráfaga gasta `terreno-rastro` (300 por minuto) y ya no toca las acciones. Su `cerrarTurno()` vacía la cola hasta el primer 429 del rastro y después manda el cierre, que entra por `terreno-acciones`. El 429 que llegue a ver sale en español, porque esa app muestra el texto del servidor.
- **Vitest:** `npm run test:js` es `vitest run` (`package.json`), con `vitest.config.ts` (incluye `resources/app-terreno/**/*.test.{ts,tsx}`). El CI corre además `node --test tests/js/*.test.js` y `npm run types:check` (`php artisan typescript:transform && tsc --noEmit`). En un worktree nuevo hace falta `npm ci` y `composer install`.

### Decisiones de diseño

- **Cupos** (por usuario autenticado, nunca por IP: las patrullas salen por el mismo CGNAT):
  - `terreno-rastro`, punto suelto (`ubicacion`): **300 por minuto**. Lo usa la app sin actualizar, que manda un punto por petición y guarda hasta 500: con 300 vacía su cola en dos minutos como mucho, en vez de cuatro.
  - `terreno-rastro`, lote (`ubicacion/lote`): **30 por minuto**, hasta 100 puntos cada uno. La cola llena (500 puntos) son 5 lotes.
  - `terreno-acciones` (todo lo demás del grupo con turno): **120 por minuto**, el número de siempre, ahora sin el rastro adentro.
  - El grupo de audio (`routes/api.php:219`) NO se toca: conserva `throttle:120,1`, que deja de compartir contador con los dos cupos nuevos.
- **Un punto inválido no tumba el lote.** La cola del teléfono descarta lo que recibe un 4xx, así que un 422 por un punto borraría los otros 99. El lote responde 200 con `{aceptados, rechazados}`; sólo la forma del lote (no es lista, más de 100, cuerpo de más de 64 KB) da 422 o 413.
- **Si el servidor rechaza el lote (404, 413, 422), la app no descarta los puntos:** el resto de esa pasada sale de a uno por `ubicacion`.
- **El 429 de una acción en vivo:** el cierre de turno se reintenta solo (hasta dos veces, esperando `Retry-After`, tope 60 s) y avisa «La central está recibiendo tu recorrido pendiente. Reintentando en N s.». Las acciones encolables ya se reintentan desde la cola. Cualquier 429 que llegue a pantalla sale con una frase fija en español.

## Patrones de diseño (Refactoring Guru)

**No**. El cambio separa dos contadores, agrega un endpoint que reutiliza la validación del existente y reordena el vaciado de una cola que ya existe: no hay una estructura nueva que amerite un patrón, y el rediseño de la cola queda fuera de alcance.

## Tarea 1: el servidor separa el cupo del rastro del cupo de las acciones

### Antes de empezar (vale para TODAS las tareas)

1. Trabajar en UNA terminal, en la raíz del worktree de esta rama (creada desde `b655c70c`). Definir:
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
   - Los tests de este plan se copian TAL CUAL. No se usa `->skip()`, `->todo()`, `it.skip` ni `it.todo`, y no se borra ni se afloja ningún test existente. Las únicas ediciones permitidas a tests existentes son las que este plan nombra (Tareas 4 y 6).
   - Los fragmentos de código de este plan son una implementación de referencia ya probada contra estos tests sobre `16519cd1`. Si `b655c70c` movió alguna línea de contexto, se aplica la misma intención; lo que manda son los tests y los criterios de aceptación.
   - `reporte.md` y `bloqueo.md` van en `.superpowers/minimax/rastro-sin-bloquear-cierre/`.

### Archivos

- `tests/Feature/CuposDeTerrenoSeparadosTest.php` (nuevo)
- `app/Providers/AppServiceProvider.php`
- `routes/api.php`
- `config/cors.php`

### Paso 1 — el test, completo, ANTES del código

Crear `tests/Feature/CuposDeTerrenoSeparadosTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Enums\TipoVehiculo;
use App\Http\Middleware\SoloPatrulleroConTurno;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Auth\Middleware\Authenticate;
use Illuminate\Cache\RateLimiter as LimitadorDeLaravel;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Routing\Middleware\ThrottleRequests;
use Illuminate\Support\Facades\Route;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

/*
 * Producción, 17-nov-2026: una patrulla volvió de 38 minutos sin cobertura, la
 * app soltó 468 `POST /api/patrullero/ubicacion` en 8 segundos y 347 recibieron
 * 429. Como TODO `/api/patrullero/*` compartía un solo `throttle:120,1` por
 * usuario, «Cerrar turno» respondió «Too Many Attempts.» una y otra vez: el
 * rastro del GPS se comía el cupo de las acciones.
 *
 * El contrato de acá: el rastro (`ubicacion`) cuenta en `terreno-rastro` y todo
 * lo demás en `terreno-acciones`. Siempre por usuario, nunca por IP (las
 * patrullas salen por el mismo CGNAT). El lote (`ubicacion/lote`) y su cupo se
 * miden en `RastroPorLotesTest`.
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
    $this->turno->tramoVigente()?->update(['odometro_inicial' => 10_000]);
});

function otroPatrulleroConTurno(User $operador): User
{
    $otro = User::factory()->create();
    $otro->assignRole(Roles::PATRULLERO);

    Turno::abrir([[$otro, RolOcupante::Conductor]], Vehiculo::factory()->create(), $operador);

    return $otro;
}

it('tras 120 posiciones seguidas el mismo token todavía puede cerrar el turno', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 120) as $i) {
        $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0672, 'longitud' => -70.7271])->assertOk();
    }

    $this->postJson('/api/patrullero/turno/cerrar', ['odometro_final' => 10_085])->assertOk();

    expect($this->turno->refresh()->estado->estaAbierto())->toBeFalse();
});

it('tras 120 posiciones seguidas el pánico, la ronda y la lectura del turno siguen entrando', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 120) as $i) {
        $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0672, 'longitud' => -70.7271])->assertOk();
    }

    $this->getJson('/api/patrullero/turno')->assertOk();
    $this->postJson('/api/patrullero/rondas', [])->assertSuccessful();
    $this->postJson('/api/patrullero/panico', ['latitud' => -34.0672, 'longitud' => -70.7271])->assertSuccessful();
});

it('cada cupo declara su tope: 300 puntos sueltos y 120 acciones por minuto', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0672, 'longitud' => -70.7271])
        ->assertOk()
        ->assertHeader('X-RateLimit-Limit', 300);

    $this->getJson('/api/patrullero/turno')
        ->assertOk()
        ->assertHeader('X-RateLimit-Limit', 120);
});

it('agotar las acciones no corta el rastro, y el 429 llega en español y con Retry-After', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 120) as $i) {
        $this->getJson('/api/patrullero/turno')->assertOk();
    }

    $cortada = $this->getJson('/api/patrullero/turno')->assertStatus(429);

    expect((int) $cortada->headers->get('Retry-After'))->toBeGreaterThan(0)->toBeLessThanOrEqual(60)
        ->and((string) $cortada->json('message'))->toContain('central')
        ->and((string) $cortada->json('message'))->not->toContain('Too Many');

    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0672, 'longitud' => -70.7271])->assertOk();
});

/*
 * Dentro del APK toda llamada es de origen cruzado, y `Retry-After` no es una
 * cabecera de respuesta «segura» para CORS: si el servidor no la expone, el
 * WebView no se la deja leer a la app y ésta vuelve a esperar 60 s a ciegas.
 */
it('el 429 expone Retry-After a la app instalada (CORS)', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 120) as $i) {
        $this->getJson('/api/patrullero/turno')->assertOk();
    }

    $cortada = $this->withHeaders(['Origin' => 'https://localhost'])
        ->getJson('/api/patrullero/turno')
        ->assertStatus(429)
        ->assertHeader('Access-Control-Allow-Origin', 'https://localhost');

    expect(strtolower((string) $cortada->headers->get('Access-Control-Expose-Headers')))->toContain('retry-after')
        ->and(config('cors.exposed_headers'))->toContain('Retry-After');
});

it('dos patrulleros no comparten cupo aunque salgan por la misma IP', function () {
    $otro = otroPatrulleroConTurno($this->operador);

    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 120) as $i) {
        $this->getJson('/api/patrullero/turno')->assertOk();
    }

    $this->getJson('/api/patrullero/turno')->assertStatus(429);

    // Misma IP (la del arnés), otro usuario: su cupo está intacto.
    Sanctum::actingAs($otro, ['terreno']);

    $this->getJson('/api/patrullero/turno')
        ->assertOk()
        ->assertHeader('X-RateLimit-Remaining', 119);
});

it('el mismo patrullero comparte cupo consigo mismo aunque cambie de IP', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 120) as $i) {
        $this->withServerVariables(['REMOTE_ADDR' => '198.51.100.'.($i % 200 + 1)])
            ->getJson('/api/patrullero/turno')
            ->assertOk();
    }

    $this->withServerVariables(['REMOTE_ADDR' => '203.0.113.9'])
        ->getJson('/api/patrullero/turno')
        ->assertStatus(429);
});

/*
 * Los limitadores con nombre se registran en `AppServiceProvider::boot()`:
 * producción corre `php artisan route:cache` y un `RateLimiter::for()` escrito
 * en `routes/api.php` no se registraría nunca (500 en cada petición).
 */
it('los dos limitadores viven en el proveedor y no en el archivo de rutas', function () {
    $limitadores = (new ReflectionProperty(LimitadorDeLaravel::class, 'limiters'))
        ->getValue(app(LimitadorDeLaravel::class));

    expect($limitadores)->toHaveKeys(['terreno-rastro', 'terreno-acciones'])
        ->and((string) file_get_contents(base_path('routes/api.php')))->not->toContain('RateLimiter::for(');
});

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

/*
 * El cupo es por usuario: si el throttle corriera ANTES de autenticar, la llave
 * saldría vacía y toda la flota compartiría un solo contador. Se mide sobre la
 * pila ya ordenada por la prioridad de Laravel, como `VersionMinimaDeTerrenoTest`.
 */
it('el throttle de terreno corre después de la autenticación', function () {
    foreach (['api.patrullero.ubicacion', 'api.patrullero.turno.cerrar', 'api.patrullero.panico'] as $nombre) {
        $ruta = Route::getRoutes()->getByName($nombre);

        expect($ruta)->not->toBeNull($nombre);

        $pila = array_values(array_filter(app('router')->gatherRouteMiddleware($ruta), 'is_string'));
        $autenticacion = collect($pila)->search(fn (string $m): bool => str_starts_with($m, Authenticate::class));
        $tope = collect($pila)->search(fn (string $m): bool => str_starts_with($m, ThrottleRequests::class));

        expect($autenticacion)->not->toBeFalse($nombre)
            ->and($tope)->not->toBeFalse($nombre)
            ->and($autenticacion)->toBeLessThan($tope, $nombre);
    }
});
```

Registrar el rojo (tiene que FALLAR: hoy el cierre recibe 429 tras 120 posiciones y los limitadores no existen):

```bash
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CuposDeTerrenoSeparadosTest.php'
```

### Paso 2 — el código

**`app/Providers/AppServiceProvider.php`**

- Agregar el import, en orden alfabético (Pint lo exige: va ANTES de `Illuminate\Http\Middleware\TrustProxies`):
  ```php
  use Illuminate\Http\JsonResponse;
  ```
- Insertar este bloque en `boot()`, inmediatamente después del cierre de `RateLimiter::for('terreno-apk', …);` (`:522-529`):

```php
        /*
         * La API de terreno tiene DOS cupos, los dos POR USUARIO y nunca por IP
         * (las patrullas salen por el mismo CGNAT de la operadora).
         *
         * Antes todo `/api/patrullero/*` compartía un `throttle:120,1`. El
         * 17-nov-2026 una patrulla volvió de 38 minutos sin cobertura, la app
         * soltó 468 posiciones en 8 segundos y «Cerrar turno» recibió «Too Many
         * Attempts.» una y otra vez: el rastro se comía el cupo de las acciones.
         *
         * - `terreno-rastro`: sólo `ubicacion` (300 por minuto: una app SIN
         *   actualizar manda un punto por petición y su cola guarda hasta 500)
         *   y `ubicacion/lote` (30 por minuto: hasta cien puntos cada uno).
         * - `terreno-acciones`: el resto (turno, cierre, rondas, pánico,
         *   incidentes, procedimientos). 120 por minuto, el número de siempre.
         *
         * El 429 lleva un mensaje en español: la app sin actualizar muestra tal
         * cual el texto del servidor. `Retry-After` viaja en las cabeceras.
         *
         * Van acá y no en `routes/api.php` porque producción corre
         * `php artisan route:cache` (ver el limitador `consola`).
         */
        $pideEsperar = fn (Request $request, array $cabeceras): JsonResponse => new JsonResponse(
            ['message' => 'La central está recibiendo muchos datos de este teléfono. Espera unos segundos y vuelve a intentarlo.'],
            429,
            $cabeceras,
        );

        RateLimiter::for('terreno-rastro', function (Request $request) use ($pideEsperar): Limit {
            $quien = (string) $request->user()?->getAuthIdentifier();

            return $request->routeIs('api.patrullero.ubicacion.lote')
                ? Limit::perMinute(30)->by('terreno-rastro:lote:'.$quien)->response($pideEsperar)
                : Limit::perMinute(300)->by('terreno-rastro:punto:'.$quien)->response($pideEsperar);
        });

        RateLimiter::for('terreno-acciones', fn (Request $request): Limit => Limit::perMinute(120)
            ->by('terreno-acciones:'.(string) $request->user()?->getAuthIdentifier())
            ->response($pideEsperar));
```

- La llave NUNCA lleva la IP. El `routeIs('api.patrullero.ubicacion.lote')` ya queda escrito aunque la ruta del lote llega en la Tarea 2.

**`routes/api.php`**

- En el comentario de cabecera «API de terreno (patrulleros)» (`:106-117`), reemplazar el párrafo «El throttle es generoso a propósito: … frenar un abuso.» por:
  ```php
  | Dos cupos, los dos por usuario y definidos en AppServiceProvider::boot():
  | `terreno-rastro` para el GPS (`ubicacion`, `ubicacion/lote`) y
  | `terreno-acciones` para todo lo demás. Antes compartían un `throttle:120,1`
  | y una ráfaga de posiciones dejaba sin cupo al cierre de turno (17-nov-2026).
  ```
- Insertar ANTES del grupo de `:118` este grupo nuevo:

```php
/*
 * El RASTRO del GPS, con cupo propio (`terreno-rastro`, AppServiceProvider).
 *
 * Va en su grupo y no dentro del de abajo para que no herede
 * `throttle:terreno-acciones`: una ráfaga de posiciones -la cola de una hora
 * sin cobertura- no puede dejar sin cupo al cierre de turno ni al pánico. El
 * resto de la pila es idéntico: versión mínima, token, habilidad y turno abierto.
 *
 * `ubicacion` (un punto) se conserva tal cual para los teléfonos sin actualizar.
 */
Route::middleware([ExigirVersionMinimaDeTerreno::class, 'auth:sanctum', SoloHabilidadDeTerreno::class, SoloPatrulleroConTurno::class, 'throttle:terreno-rastro'])
    ->prefix('patrullero')
    ->name('api.patrullero.')
    ->group(function () {
        Route::post('/ubicacion', [PatrulleroController::class, 'ubicacion'])->name('ubicacion');
    });
```

- En el grupo que era `:118`, cambiar SÓLO `'throttle:120,1'` por `'throttle:terreno-acciones'` y BORRAR de adentro la línea `Route::post('/ubicacion', …)->name('ubicacion');` (`:124`), que ahora vive en el grupo nuevo.
- NO tocar el grupo de `:219` (audio): conserva `throttle:120,1`. Tampoco los `throttle:N,1,prefijo` de rutas sueltas.

**`config/cors.php`** — reemplazar `'exposed_headers' => [],` (`:56`) por:

```php
    /*
     * `Retry-After` NO es una cabecera de respuesta «segura» para CORS: sin
     * nombrarla acá el WebView no se la deja leer a la app, que entonces no sabe
     * cuánto pidió esperar un 429 y vuelve a los 60 s fijos
     * (`CuposDeTerrenoSeparadosTest`).
     */
    'exposed_headers' => ['Retry-After'],
```

### Paso 3 — verificación (cada comando debe terminar en `exit=0`)

```bash
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CuposDeTerrenoSeparadosTest.php tests/Feature/ApiPatrulleroTest.php tests/Feature/RastroGpsTest.php tests/Feature/RastroConMarcaDeTiempoTest.php tests/Feature/BateriaEnLaUbicacionTest.php tests/Feature/AbilidadesTokenTerrenoTest.php tests/Feature/VersionMinimaDeTerrenoTest.php tests/Feature/AccionIdempotenteTest.php tests/Feature/LimitadoresSinLlaveRepetidaTest.php tests/Feature/CruceClienteServidorTerrenoTest.php tests/Feature/DocumentacionAlDiaTest.php'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 1 'test "$(grep -c "^Route::middleware.*throttle:120,1" routes/api.php)" = 1 && test "$(grep -c "^Route::middleware.*throttle:terreno-acciones" routes/api.php)" = 1 && test "$(grep -c "^Route::middleware.*throttle:terreno-rastro" routes/api.php)" = 1 && test "$(grep -c "RateLimiter::for" routes/api.php)" = 0'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 1 './vendor/bin/pint --test app/Providers/AppServiceProvider.php routes/api.php config/cors.php tests/Feature/CuposDeTerrenoSeparadosTest.php'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Providers/AppServiceProvider.php'
```

### Paso 4 — commit

```bash
git add -- tests/Feature/CuposDeTerrenoSeparadosTest.php
git commit --only -m "fix(terreno): separa el cupo del rastro del cupo de las acciones

El rastro del GPS y las acciones compartían un throttle de 120 por minuto:
una ráfaga de posiciones dejaba sin cupo al cierre de turno y al pánico.
Ahora el rastro cuenta en terreno-rastro y el resto en terreno-acciones,
los dos por usuario, y el 429 expone Retry-After a la app instalada." -- tests/Feature/CuposDeTerrenoSeparadosTest.php app/Providers/AppServiceProvider.php routes/api.php config/cors.php
```

### Criterios de aceptación

- Tras 120 `POST ubicacion` con el mismo token, `POST turno/cerrar`, `GET turno`, `POST rondas` y `POST panico` responden 2xx.
- `ubicacion` declara tope 300 y el resto del grupo con turno declara 120 (`X-RateLimit-Limit`).
- Dos patrulleros no comparten contador; el mismo patrullero sí, aunque cambie de IP.
- El 429 trae `Retry-After`, `Access-Control-Expose-Headers` con `Retry-After` y un `message` en español.
- Los limitadores están en `AppServiceProvider::boot()`; `routes/api.php` no contiene `RateLimiter::for(`.
- El grupo de audio conserva `throttle:120,1` y es el único grupo de `routes/api.php` que lo lleva.

## Tarea 2: `POST /api/patrullero/ubicacion/lote`

### Archivos

- `tests/Feature/RastroPorLotesTest.php` (nuevo)
- `app/Http/Controllers/Api/PatrulleroController.php`
- `routes/api.php`

### Paso 1 — el test, completo, ANTES del código

Crear `tests/Feature/RastroPorLotesTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Http\Controllers\Api\PatrulleroController;
use App\Http\Middleware\AccionIdempotente;
use App\Models\PosicionVehiculo;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Log;
use Illuminate\Support\Facades\Route;
use Laravel\Sanctum\Sanctum;

uses(RefreshDatabase::class);

/*
 * `POST /api/patrullero/ubicacion/lote`: el rastro que la app guardó sin señal
 * entra de a cien puntos por petición en vez de uno. Una hora sin cobertura
 * (quinientos puntos, el tope de la cola del teléfono) son cinco peticiones y
 * no quinientas.
 *
 * Misma autorización y misma validación por punto que `POST ubicacion`. El
 * turno y el móvil salen SIEMPRE del token (`SoloPatrulleroConTurno`), nunca
 * del cuerpo: no hay IDOR posible por un `turno_id` que mande el cliente.
 *
 * Un punto inválido NO tumba el lote: la cola del teléfono descarta lo que
 * recibe un 4xx, y un 422 por un punto borraría los otros noventa y nueve. Se
 * cuenta como rechazado y los demás se guardan.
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
function puntoDelLote(int $minutosAtras, float $latitud = -34.0672): array
{
    return [
        'latitud' => $latitud,
        'longitud' => -70.7271,
        'capturado_en' => now()->subMinutes($minutosAtras)->toIso8601String(),
    ];
}

it('guarda todos los puntos del lote con su hora de captura, en el turno del token', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [puntoDelLote(30, -34.0600), puntoDelLote(20, -34.0650), puntoDelLote(10, -34.0700)],
    ])->assertOk()->assertExactJson(['aceptados' => 3, 'rechazados' => 0]);

    $puntos = PosicionVehiculo::query()->orderBy('registrado_en')->get();

    expect($puntos)->toHaveCount(3)
        ->and($puntos->pluck('turno_id')->unique()->all())->toBe([$this->turno->id])
        ->and($puntos->pluck('vehiculo_id')->unique()->all())->toBe([$this->vehiculo->id])
        ->and($puntos->first()->registrado_en->diffInSeconds(now()->subMinutes(30), true))->toBeLessThan(5.0);

    // «Dónde está ahora» es el punto MÁS RECIENTE del lote, no el último en llegar.
    expect((float) $this->vehiculo->refresh()->ultima_lat)->toBe(-34.0700);
});

it('acepta el formato exacto que arma el teléfono, con batería', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [[
            'latitud' => -34.0672,
            'longitud' => -70.7271,
            'capturado_en' => now()->subMinutes(5)->utc()->format('Y-m-d\TH:i:s.v\Z'),
            'bateria' => 57.99999999999999,
        ]],
    ])->assertOk()->assertExactJson(['aceptados' => 1, 'rechazados' => 0]);

    expect(PosicionVehiculo::query()->sole()->bateria)->toBe(58);
});

it('acepta cien puntos y rechaza ciento uno sin guardar ninguno', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    expect(PatrulleroController::MAXIMO_DE_PUNTOS_POR_LOTE)->toBe(100);

    $cien = array_map(fn (int $i): array => puntoDelLote(200 - $i), range(1, 100));

    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => $cien])
        ->assertOk()
        ->assertExactJson(['aceptados' => 100, 'rechazados' => 0]);

    expect(PosicionVehiculo::query()->count())->toBe(100);

    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [...$cien, puntoDelLote(1)]])
        ->assertStatus(422)
        ->assertJsonValidationErrors('puntos');

    expect(PosicionVehiculo::query()->count())->toBe(100);
});

it('rechaza un cuerpo que no trae una lista de puntos', function (mixed $puntos) {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion/lote', $puntos === 'sin-clave' ? [] : ['puntos' => $puntos])
        ->assertStatus(422);

    expect(PosicionVehiculo::query()->count())->toBe(0);
})->with([
    'sin la clave' => ['sin-clave'],
    'lista vacía' => [[]],
    'un texto' => ['-34.06,-70.72'],
    'un objeto y no una lista' => [['a' => ['latitud' => -34.0672, 'longitud' => -70.7271]]],
    'elementos que no son objetos' => [[1, 'dos', true]],
]);

it('rechaza con 413 un cuerpo más grande que el tope, sin guardar nada', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [puntoDelLote(5)],
        'relleno' => str_repeat('x', PatrulleroController::MAXIMO_DE_BYTES_DEL_LOTE),
    ])->assertStatus(413);

    expect(PosicionVehiculo::query()->count())->toBe(0);
});

it('un punto inválido se cuenta como rechazado y no tumba a los demás', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [
            puntoDelLote(30),
            ['latitud' => 'no-es-numero', 'longitud' => -70.7271],
            ['latitud' => -33.4489, 'longitud' => -70.6693],
            ['longitud' => -70.7271],
            ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => 'ayer'],
            ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => now()->addMinutes(10)->toIso8601String()],
            ['latitud' => [-34.0672], 'longitud' => ['x' => 1]],
            puntoDelLote(10),
        ],
    ])->assertOk()->assertExactJson(['aceptados' => 2, 'rechazados' => 6]);

    expect(PosicionVehiculo::query()->count())->toBe(2);
});

/*
 * IDOR. Los puntos sólo pueden ser del turno del token: el cuerpo no elige
 * turno, móvil ni conductor, y un punto anterior al inicio del turno -la cola
 * de otro turno que quedó en el teléfono- no entra.
 */
it('ignora el turno, el móvil y el usuario que mande el cuerpo', function () {
    $ajeno = User::factory()->create();
    $ajeno->assignRole(Roles::PATRULLERO);
    $movilAjeno = Vehiculo::factory()->create(['ultima_lat' => null, 'ultima_lng' => null, 'ultima_actualizacion' => null]);
    $turnoAjeno = Turno::abrir([[$ajeno, RolOcupante::Conductor]], $movilAjeno, $this->operador);

    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion/lote', [
        'turno_id' => $turnoAjeno->id,
        'vehiculo_id' => $movilAjeno->id,
        'puntos' => [
            [...puntoDelLote(5), 'turno_id' => $turnoAjeno->id, 'vehiculo_id' => $movilAjeno->id, 'user_id' => $ajeno->id],
        ],
    ])->assertOk()->assertExactJson(['aceptados' => 1, 'rechazados' => 0]);

    $punto = PosicionVehiculo::query()->sole();

    expect($punto->turno_id)->toBe($this->turno->id)
        ->and($punto->vehiculo_id)->toBe($this->vehiculo->id)
        ->and($punto->user_id)->toBe($this->patrullero->id)
        ->and(PosicionVehiculo::query()->where('turno_id', $turnoAjeno->id)->count())->toBe(0)
        ->and($movilAjeno->refresh()->ultima_lat)->toBeNull();
});

it('rechaza los puntos anteriores al inicio del turno: son de otro turno', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [
            ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => $this->turno->iniciado_en->copy()->subMinute()->toIso8601String()],
            ['latitud' => -34.0672, 'longitud' => -70.7271, 'capturado_en' => $this->turno->iniciado_en->copy()->subHours(9)->toIso8601String()],
            puntoDelLote(15),
        ],
    ])->assertOk()->assertExactJson(['aceptados' => 1, 'rechazados' => 2]);

    expect(PosicionVehiculo::query()->count())->toBe(1);
});

it('sin token responde 401', function () {
    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [puntoDelLote(5)]])->assertUnauthorized();
});

it('un token sin la habilidad exacta de terreno responde 403', function (array $habilidades) {
    Sanctum::actingAs($this->patrullero, $habilidades);

    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [puntoDelLote(5)]])->assertForbidden();

    expect(PosicionVehiculo::query()->count())->toBe(0);
})->with([
    'otra habilidad' => [['otra-habilidad-cualquiera']],
    'comodín' => [['*']],
    'ninguna' => [[]],
]);

it('quien no es patrullero o no tiene turno abierto responde 403', function () {
    Sanctum::actingAs($this->operador, ['terreno']);
    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [puntoDelLote(5)]])->assertForbidden();

    $sinTurno = User::factory()->create();
    $sinTurno->assignRole(Roles::PATRULLERO);

    Sanctum::actingAs($sinTurno, ['terreno']);
    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [puntoDelLote(5)]])->assertForbidden();

    expect(PosicionVehiculo::query()->count())->toBe(0);
});

it('cerrado el turno ya no acepta rastro: la app lo manda ANTES de cerrar', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->turno->cerrarPorVencimiento();

    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [puntoDelLote(5)]])->assertForbidden();
});

it('un lote que falla a medias no deja puntos guardados', function () {
    Sanctum::actingAs($this->patrullero, ['terreno']);

    // El cuarto punto revienta al guardarse: los tres primeros no pueden quedar,
    // o el reintento de la app los duplicaría.
    PosicionVehiculo::creating(function (PosicionVehiculo $punto): void {
        if (PosicionVehiculo::query()->count() >= 3) {
            throw new RuntimeException('disco lleno');
        }
    });

    $this->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [puntoDelLote(50), puntoDelLote(40), puntoDelLote(30), puntoDelLote(20), puntoDelLote(10)],
    ])->assertStatus(500);

    expect(PosicionVehiculo::query()->count())->toBe(0);
});

it('no escribe coordenadas en el log', function () {
    Log::spy();
    Sanctum::actingAs($this->patrullero, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion/lote', [
        'puntos' => [puntoDelLote(5), ['latitud' => 'x', 'longitud' => -70.7271]],
    ])->assertOk();

    foreach (['debug', 'info', 'notice', 'warning', 'error', 'critical'] as $nivel) {
        Log::shouldNotHaveReceived($nivel);
    }
});

/*
 * El lote tiene su propio contador dentro de `terreno-rastro`: 30 por minuto y
 * por usuario (3.000 puntos; la cola del teléfono guarda 500). Agotarlo no toca
 * ni el punto suelto ni las acciones, y no lo comparten dos patrulleros.
 */
it('el lote tiene cupo propio: 30 por minuto, por usuario, y el 429 llega en español con Retry-After', function () {
    $otro = User::factory()->create();
    $otro->assignRole(Roles::PATRULLERO);
    Turno::abrir([[$otro, RolOcupante::Conductor]], Vehiculo::factory()->create(), $this->operador);

    Sanctum::actingAs($this->patrullero, ['terreno']);

    foreach (range(1, 30) as $i) {
        $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [puntoDelLote(5)]])
            ->assertOk()
            ->assertHeader('X-RateLimit-Limit', 30);
    }

    $cortado = $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [puntoDelLote(5)]])->assertStatus(429);

    expect((int) $cortado->headers->get('Retry-After'))->toBeGreaterThan(0)->toBeLessThanOrEqual(60)
        ->and((string) $cortado->json('message'))->toContain('central')
        ->and((string) $cortado->json('message'))->not->toContain('Too Many')
        ->and(PosicionVehiculo::query()->count())->toBe(30);

    // Ni el punto suelto ni las acciones del MISMO patrullero se enteran.
    $this->postJson('/api/patrullero/ubicacion', ['latitud' => -34.0672, 'longitud' => -70.7271])->assertOk();
    $this->getJson('/api/patrullero/turno')->assertOk();

    // Otro patrullero, misma IP: su cupo de lotes está intacto.
    Sanctum::actingAs($otro, ['terreno']);

    $this->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [['latitud' => -34.0672, 'longitud' => -70.7271]]])
        ->assertOk()
        ->assertHeader('X-RateLimit-Remaining', 29);
});

it('lleva la misma pila que el punto suelto: versión, token, habilidad, turno y el cupo del rastro', function () {
    $lote = Route::getRoutes()->getByName('api.patrullero.ubicacion.lote');
    $punto = Route::getRoutes()->getByName('api.patrullero.ubicacion');

    expect($lote)->not->toBeNull()
        ->and($lote->methods())->toContain('POST')
        ->and($lote->uri())->toBe('api/patrullero/ubicacion/lote')
        ->and($lote->gatherMiddleware())->toBe($punto->gatherMiddleware())
        ->and($lote->gatherMiddleware())->toContain('throttle:terreno-rastro')
        ->and($lote->gatherMiddleware())->not->toContain('throttle:terreno-acciones');
});

it('no pasa por la idempotencia por cabecera, igual que el punto suelto', function () {
    $ruta = Route::getRoutes()->getByName('api.patrullero.ubicacion.lote');

    expect($ruta)->not->toBeNull()
        ->and($ruta->gatherMiddleware())->not->toContain(AccionIdempotente::class);
});
```

Registrar el rojo (tiene que FALLAR: la ruta no existe):

```bash
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/RastroPorLotesTest.php'
```

### Paso 2 — el código

**`routes/api.php`** — dentro del grupo del rastro creado en la Tarea 1, después de la línea de `ubicacion`:

```php
        Route::post('/ubicacion/lote', [PatrulleroController::class, 'ubicacionLote'])->name('ubicacion.lote');
```

- Sin `AccionIdempotente`: igual que `ubicacion`.

**`app/Http/Controllers/Api/PatrulleroController.php`** — este es el cambio completo:

```diff
--- a/app/Http/Controllers/Api/PatrulleroController.php
+++ b/app/Http/Controllers/Api/PatrulleroController.php
@@ -44,6 +44,7 @@
 use Illuminate\Support\Facades\DB;
 use Illuminate\Support\Facades\Log;
 use Illuminate\Support\Facades\Notification;
+use Illuminate\Support\Facades\Validator;
 use Illuminate\Validation\Rule;
 use Illuminate\Validation\ValidationException;
 use InvalidArgumentException;
@@ -61,6 +62,12 @@
  */
 class PatrulleroController extends Controller
 {
+    /** Cuántos puntos del rastro caben en un `POST ubicacion/lote`. */
+    public const int MAXIMO_DE_PUNTOS_POR_LOTE = 100;
+
+    /** Tope del cuerpo de un lote: cien puntos pesan unos 12 KB. */
+    public const int MAXIMO_DE_BYTES_DEL_LOTE = 65_536;
+
     /** Tope de filas por lista del resumen del turno (F4-38): un turno largo no infla la respuesta. */
     private const MAXIMO_DEL_RESUMEN = 50;
 
@@ -640,19 +647,7 @@
      */
     public function ubicacion(Request $request): JsonResponse
     {
-        $bbox = $this->bbox();
-
-        $datos = $request->validate([
-            'latitud' => ['required', 'numeric', "min:{$bbox['lat_min']}", "max:{$bbox['lat_max']}"],
-            'longitud' => ['required', 'numeric', "min:{$bbox['lng_min']}", "max:{$bbox['lng_max']}"],
-            'capturado_en' => ['nullable', SelloDeCaptura::reglaDeValidacion()],
-        ], [
-            'latitud.min' => 'La latitud está fuera de la comuna.',
-            'latitud.max' => 'La latitud está fuera de la comuna.',
-            'longitud.min' => 'La longitud está fuera de la comuna.',
-            'longitud.max' => 'La longitud está fuera de la comuna.',
-            'capturado_en.date_format' => 'La hora de captura no se entiende: mándala en ISO-8601 con zona horaria.',
-        ]);
+        $datos = $request->validate($this->reglasDeUnPunto(), $this->mensajesDeUnPunto());
 
         $turno = $this->turnoObligatorio($request);
 
@@ -672,6 +667,111 @@
     }
 
     /**
+     * El rastro que la app guardó sin señal, de a cien puntos por petición.
+     *
+     * Misma autorización y mismas reglas por punto que `ubicacion()`. El turno
+     * y el móvil salen del token (`SoloPatrulleroConTurno`), nunca del cuerpo.
+     *
+     * Un punto inválido NO tumba el lote: la cola del teléfono descarta lo que
+     * recibe un 4xx, así que un 422 por un punto borraría los demás. Se cuenta
+     * en `rechazados` y el resto se guarda. Sólo la FORMA del lote (que no sea
+     * una lista, que traiga más de cien) responde 422.
+     *
+     * Todo o nada: si el guardado falla a medias no queda ningún punto, o el
+     * reintento de la app los duplicaría.
+     */
+    public function ubicacionLote(Request $request): JsonResponse
+    {
+        if (strlen($request->getContent()) > self::MAXIMO_DE_BYTES_DEL_LOTE) {
+            abort(Response::HTTP_REQUEST_ENTITY_TOO_LARGE, 'El lote de posiciones es demasiado grande.');
+        }
+
+        $request->validate([
+            'puntos' => ['required', 'array', 'list', 'min:1', 'max:'.self::MAXIMO_DE_PUNTOS_POR_LOTE],
+            'puntos.*' => ['array'],
+        ], [
+            'puntos.max' => 'Un lote lleva como mucho '.self::MAXIMO_DE_PUNTOS_POR_LOTE.' posiciones.',
+        ]);
+
+        $turno = $this->turnoObligatorio($request);
+        $vehiculo = $turno->vehiculoActual();
+        $reglas = $this->reglasDeUnPunto();
+
+        /** @var list<array<array-key, mixed>> $puntos */
+        $puntos = $request->input('puntos');
+
+        [$aceptados, $rechazados] = DB::transaction(function () use ($puntos, $reglas, $turno, $vehiculo): array {
+            $aceptados = 0;
+            $rechazados = 0;
+
+            foreach ($puntos as $punto) {
+                $validador = Validator::make($punto, $reglas);
+
+                if ($validador->fails()) {
+                    $rechazados++;
+
+                    continue;
+                }
+
+                $datos = $validador->validated();
+
+                try {
+                    $capturadoEn = isset($datos['capturado_en'])
+                        ? $this->marcaDeCaptura((string) $datos['capturado_en'], $turno)
+                        : null;
+                } catch (ValidationException) {
+                    $rechazados++;
+
+                    continue;
+                }
+
+                $vehiculo?->registrarPosicion(
+                    (float) $datos['latitud'],
+                    (float) $datos['longitud'],
+                    $turno,
+                    $capturadoEn,
+                    $this->bateriaReportada($punto['bateria'] ?? null),
+                );
+
+                $aceptados++;
+            }
+
+            return [$aceptados, $rechazados];
+        });
+
+        return response()->json(['aceptados' => $aceptados, 'rechazados' => $rechazados]);
+    }
+
+    /**
+     * Las reglas de UN punto del rastro: las usan `ubicacion()` y cada punto de
+     * `ubicacionLote()`, para que no haya dos versiones de la misma validación.
+     *
+     * @return array<string, list<string>>
+     */
+    private function reglasDeUnPunto(): array
+    {
+        $bbox = $this->bbox();
+
+        return [
+            'latitud' => ['required', 'numeric', "min:{$bbox['lat_min']}", "max:{$bbox['lat_max']}"],
+            'longitud' => ['required', 'numeric', "min:{$bbox['lng_min']}", "max:{$bbox['lng_max']}"],
+            'capturado_en' => ['nullable', SelloDeCaptura::reglaDeValidacion()],
+        ];
+    }
+
+    /** @return array<string, string> */
+    private function mensajesDeUnPunto(): array
+    {
+        return [
+            'latitud.min' => 'La latitud está fuera de la comuna.',
+            'latitud.max' => 'La latitud está fuera de la comuna.',
+            'longitud.min' => 'La longitud está fuera de la comuna.',
+            'longitud.max' => 'La longitud está fuera de la comuna.',
+            'capturado_en.date_format' => 'La hora de captura no se entiende: mándala en ISO-8601 con zona horaria.',
+        ];
+    }
+
+    /**
      * El nivel de batería del teléfono (F4-37), sin rechazar nunca el punto.
      *
      * NO pasa por `validate()` a propósito: la cola del APK descarta toda acción
```

Contrato del endpoint:

- Cuerpo: `{"puntos": [{"latitud": n, "longitud": n, "capturado_en": "ISO-8601"?, "bateria": n?}, …]}`, de 1 a 100 puntos.
- El turno y el móvil salen de `SoloPatrulleroConTurno` (el token). Ninguna clave del cuerpo elige turno, móvil ni usuario.
- Cada punto pasa por las MISMAS reglas que `ubicacion()` (`reglasDeUnPunto()`), por `SelloDeCaptura::validar()` y por `bateriaReportada()`.
- Respuesta 200: `{"aceptados": n, "rechazados": n}`. 422 sólo por la forma del lote; 413 si el cuerpo pasa de 65 536 bytes.
- Todo el lote va en `DB::transaction()`.
- No se agrega ningún `Log::` ni se escribe ninguna coordenada en un log.

### Paso 3 — verificación (cada comando debe terminar en `exit=0`)

```bash
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/RastroPorLotesTest.php tests/Feature/CuposDeTerrenoSeparadosTest.php tests/Feature/ApiPatrulleroTest.php tests/Feature/RastroGpsTest.php tests/Feature/RastroConMarcaDeTiempoTest.php tests/Feature/BateriaEnLaUbicacionTest.php tests/Feature/AbilidadesTokenTerrenoTest.php tests/Feature/VersionMinimaDeTerrenoTest.php tests/Feature/AccionIdempotenteTest.php tests/Feature/CruceClienteServidorTerrenoTest.php tests/Feature/SinVoseoEnLaApiDeTerrenoTest.php'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 2 './vendor/bin/pint --test app/Http/Controllers/Api/PatrulleroController.php routes/api.php tests/Feature/RastroPorLotesTest.php'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/Api/PatrulleroController.php'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 2 'test -z "$(git diff b655c70c -- app routes config | grep -E "^\+.*(Log::|logger\(|error_log)")"'
```

### Paso 4 — commit

```bash
git add -- tests/Feature/RastroPorLotesTest.php
git commit --only -m "feat(terreno): recibe el rastro por lotes de hasta cien puntos

Una hora sin cobertura eran quinientas peticiones de un punto. El lote
usa la misma autorización y la misma validación por punto, toma el turno
del token, no tumba el lote por un punto inválido y se guarda todo o nada." -- tests/Feature/RastroPorLotesTest.php app/Http/Controllers/Api/PatrulleroController.php routes/api.php
```

### Criterios de aceptación

- 100 puntos entran; 101 dan 422 sin guardar nada; un cuerpo de más de 64 KB da 413.
- Un punto inválido (tipo, bbox, hora mal formada, futura o anterior al inicio del turno) se cuenta en `rechazados` y no impide guardar los demás.
- `turno_id`, `vehiculo_id` y `user_id` del cuerpo se ignoran: los puntos quedan en el turno y el móvil del token.
- Sin token 401; token sin la habilidad exacta `terreno`, usuario que no es patrullero o sin turno abierto: 403.
- El lote tiene 30 por minuto y por usuario, separado del punto suelto y de las acciones.
- `ubicacion()` conserva exactamente su comportamiento (los tests existentes del rastro siguen en verde sin tocarlos).

## Tarea 3: la cola de la app manda primero las acciones y el rastro por lotes, y anota el `Retry-After`

### Archivos

- `resources/app-terreno/rastro-por-lotes.test.ts` (nuevo)
- `resources/app-terreno/api.js`
- `resources/app-terreno/api.d.ts`
- `resources/app-terreno/reintentos.d.ts`

### Paso 1 — el test, completo, ANTES del código

Crear `resources/app-terreno/rastro-por-lotes.test.ts` con este contenido exacto:

```ts
/**
 * @vitest-environment node
 *
 * EL RASTRO SALE POR LOTES Y NUNCA DELANTE DE LAS ACCIONES.
 *
 * Producción, 17-nov-2026: una patrulla volvió de 38 minutos sin cobertura con
 * cientos de puntos en la cola. El vaciado mandaba UN punto por petición, en
 * FIFO estricta, hasta el primer 429; «Cerrar turno» y todo lo demás esperaban
 * detrás, y la app reintentaba a los 60 s fijos aunque el servidor dijera
 * cuánto esperar.
 *
 * Lo que se mide acá, contra `api.js` de verdad y con `fetch` falso:
 *
 * - el rastro encolado viaja de a cien puntos por `ubicacion/lote`;
 * - las acciones de la patrulla salen ANTES que el rastro, en su orden;
 * - un 429 deja todo en la cola (no se pierde ningún punto) y su
 *   `Retry-After` queda anotado para no volver antes;
 * - si el servidor rechaza el lote, los puntos salen de a uno: no se descartan.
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

const {
    encolar,
    esperaDelServidorMs,
    guardarServidor,
    guardarToken,
    invalidarSesion,
    leerCola,
    olvidarCola,
    olvidarEsperas,
    pedir,
    PUNTOS_POR_LOTE,
    rastroAtascado,
    segundosDeEspera,
    vaciarCola,
} = await import('./api.js');

interface Pedido {
    ruta: string;
    cuerpo: string | null;
}

type Contestacion = number | 'sin-senal' | { estado: number; retryAfter?: string };

/** Un `fetch` falso que contesta por ruta (o con una función) y anota cada pedido con su cuerpo. */
function servidorFalso(respuestas: Record<string, Contestacion> | ((ruta: string, n: number) => Contestacion) = {}): Pedido[] {
    const pedidos: Pedido[] = [];

    (globalThis as Record<string, unknown>).fetch = async (url: string, opciones: RequestInit = {}) => {
        const ruta = String(url).replace(/^.*\/api\/patrullero\//, '');

        pedidos.push({ ruta, cuerpo: (opciones.body as string | undefined) ?? null });

        const contestacion = typeof respuestas === 'function' ? respuestas(ruta, pedidos.length) : (respuestas[ruta] ?? 200);

        if (contestacion === 'sin-senal') {
            throw new TypeError('Failed to fetch');
        }

        const estado = typeof contestacion === 'number' ? contestacion : contestacion.estado;
        const retryAfter = typeof contestacion === 'number' ? undefined : contestacion.retryAfter;

        return {
            ok: estado < 400,
            status: estado,
            headers: { get: (nombre: string) => (nombre.toLowerCase() === 'retry-after' ? (retryAfter ?? null) : null) },
            json: async () => (estado < 400 ? {} : { message: estado === 429 ? 'Too Many Attempts.' : `Error ${estado}` }),
        };
    };

    return pedidos;
}

const rutasDe = (pedidos: Pedido[]): string[] => pedidos.map((pedido) => pedido.ruta);

/** El cuerpo de un punto tal como lo encola `reportarUbicacion()`. */
const punto = (n: number): string => JSON.stringify({ latitud: -34.06 - n / 100000, longitud: -70.72, capturado_en: new Date(1_800_000_000_000 + n * 1000).toISOString() });

async function encolarPuntos(cuantos: number, desde = 0): Promise<void> {
    for (let n = desde; n < desde + cuantos; n++) {
        await encolar({ ruta: 'ubicacion', cuerpo: punto(n) });
    }
}

/** Los puntos que viajaron en los lotes, en el orden en que salieron. */
function puntosEnviados(pedidos: Pedido[]): unknown[] {
    return pedidos
        .filter((pedido) => pedido.ruta === 'ubicacion/lote')
        .flatMap((pedido) => (JSON.parse(pedido.cuerpo ?? '{}') as { puntos: unknown[] }).puntos);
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

describe('el rastro encolado viaja por lotes', () => {
    it('el lote es de cien puntos, el tope del servidor', () => {
        expect(PUNTOS_POR_LOTE).toBe(100);
    });

    it('250 puntos salen en TRES peticiones, en orden y sin perder ninguno', async () => {
        await encolarPuntos(250);

        const pedidos = servidorFalso();
        const resultado = await vaciarCola();

        expect(rutasDe(pedidos)).toEqual(['ubicacion/lote', 'ubicacion/lote', 'ubicacion/lote']);
        expect(pedidos.map((pedido) => (JSON.parse(pedido.cuerpo ?? '{}') as { puntos: unknown[] }).puntos.length)).toEqual([100, 100, 50]);
        expect(puntosEnviados(pedidos)).toEqual(Array.from({ length: 250 }, (_, n) => JSON.parse(punto(n))));
        expect(resultado).toMatchObject({ enviadas: 250, descartadas: 0, pendientes: 0, sesionRevocada: false });
        expect(await leerCola()).toEqual([]);
    });

    it('un solo punto sale por `ubicacion`, como siempre', async () => {
        await encolarPuntos(1);

        const pedidos = servidorFalso();

        await vaciarCola();

        expect(pedidos).toEqual([{ ruta: 'ubicacion', cuerpo: punto(0) }]);
        expect(await leerCola()).toEqual([]);
    });

    it('el lote no lleva nada más que los puntos: ni rutas, ni claves de la cola', async () => {
        await encolarPuntos(2);

        const pedidos = servidorFalso();

        await vaciarCola();

        expect(JSON.parse(pedidos[0].cuerpo ?? '{}')).toEqual({ puntos: [JSON.parse(punto(0)), JSON.parse(punto(1))] });
    });

    it('lo que se encola mientras el lote viaja no se pierde ni se quita de más', async () => {
        await encolarPuntos(3);

        let soltar: () => void = () => {};
        const pedidos: string[] = [];

        (globalThis as Record<string, unknown>).fetch = async (url: string) => {
            const ruta = String(url).replace(/^.*\/api\/patrullero\//, '');

            pedidos.push(ruta);

            if (pedidos.length === 1) {
                await new Promise<void>((listo) => {
                    soltar = listo;
                });
            }

            return { ok: true, status: 200, json: async () => ({}) };
        };

        const vaciado = vaciarCola();

        while (pedidos.length === 0) {
            await new Promise((resolver) => setTimeout(resolver, 0));
        }

        await encolar({ ruta: 'incidentes/1/en-sitio', cuerpo: '{}' });
        await encolarPuntos(1, 3);

        soltar();

        const resultado = await vaciado;

        expect(pedidos[0]).toBe('ubicacion/lote');
        expect(resultado.enviadas + resultado.pendientes).toBe(5);
        expect(resultado.descartadas).toBe(0);
    });
});

describe('las acciones de la patrulla salen antes que el rastro', () => {
    it('una acción encolada DETRÁS de cientos de puntos sale primero', async () => {
        await encolarPuntos(150);
        await encolar({ ruta: 'incidentes/1/en-sitio', cuerpo: '{}' });
        await encolar({ ruta: 'incidentes/1/resolver', cuerpo: '{"nota":"sin novedad"}' });

        const pedidos = servidorFalso();

        await vaciarCola();

        expect(rutasDe(pedidos)).toEqual(['incidentes/1/en-sitio', 'incidentes/1/resolver', 'ubicacion/lote', 'ubicacion/lote']);
    });

    it('el pánico sigue saliendo primero que todo', async () => {
        await encolarPuntos(5);
        await encolar({ ruta: 'incidentes/1/en-sitio', cuerpo: '{}' });
        await encolar({ ruta: 'panico', cuerpo: '{}' });

        const pedidos = servidorFalso();

        await vaciarCola();

        expect(rutasDe(pedidos)).toEqual(['panico', 'incidentes/1/en-sitio', 'ubicacion/lote']);
    });

    it('con el rastro cortado por el servidor (429), las acciones salen igual', async () => {
        await encolarPuntos(150);
        await encolar({ ruta: 'incidentes/1/en-sitio', cuerpo: '{}' });

        const pedidos = servidorFalso({ 'ubicacion/lote': { estado: 429, retryAfter: '30' } });
        const resultado = await vaciarCola();

        expect(rutasDe(pedidos)).toEqual(['incidentes/1/en-sitio', 'ubicacion/lote']);
        expect(resultado).toMatchObject({ enviadas: 1, descartadas: 0, pendientes: 150 });
    });

    it('con las ACCIONES cortadas (429), el rastro sale igual: su cupo es otro', async () => {
        await encolar({ ruta: 'incidentes/1/en-sitio', cuerpo: '{}' });
        await encolarPuntos(3);

        const pedidos = servidorFalso({ 'incidentes/1/en-sitio': { estado: 429, retryAfter: '30' } });
        const resultado = await vaciarCola();

        expect(rutasDe(pedidos)).toEqual(['incidentes/1/en-sitio', 'ubicacion/lote']);
        expect(resultado).toMatchObject({ enviadas: 3, descartadas: 0, pendientes: 1 });
        expect((await leerCola()).map((accion: { ruta: string }) => accion.ruta)).toEqual(['incidentes/1/en-sitio']);
    });

    it('sin señal en la primera acción no se intenta el rastro', async () => {
        await encolar({ ruta: 'incidentes/1/en-sitio', cuerpo: '{}' });
        await encolarPuntos(3);

        const pedidos = servidorFalso({ 'incidentes/1/en-sitio': 'sin-senal' });
        const resultado = await vaciarCola();

        expect(rutasDe(pedidos)).toEqual(['incidentes/1/en-sitio']);
        expect(resultado.pendientes).toBe(4);
    });
});

describe('un 429 no pierde ningún punto y su Retry-After se respeta', () => {
    it('el 429 del lote deja TODOS los puntos en la cola, en su orden', async () => {
        await encolarPuntos(150);

        const pedidos = servidorFalso({ 'ubicacion/lote': { estado: 429, retryAfter: '7' } });
        const resultado = await vaciarCola();

        expect(rutasDe(pedidos)).toEqual(['ubicacion/lote']);
        expect(resultado).toMatchObject({ enviadas: 0, descartadas: 0, mensajesDescartados: [], pendientes: 150 });
        expect((await leerCola()).map((accion) => accion.cuerpo)).toEqual(Array.from({ length: 150 }, (_, n) => punto(n)));
    });

    it('anota cuánto pidió esperar el servidor, por cupo', async () => {
        await encolarPuntos(2);

        servidorFalso({ 'ubicacion/lote': { estado: 429, retryAfter: '7' } });

        expect(esperaDelServidorMs()).toBe(0);
        expect(rastroAtascado()).toBe(true);

        await vaciarCola();

        expect(esperaDelServidorMs('rastro')).toBeGreaterThan(6_000);
        expect(esperaDelServidorMs('rastro')).toBeLessThanOrEqual(7_000);
        expect(esperaDelServidorMs('acciones')).toBe(0);
        expect(esperaDelServidorMs()).toBeGreaterThan(6_000);
    });

    it('mientras dura la espera no vuelve a pedir el rastro, pero las acciones sí salen', async () => {
        await encolarPuntos(150);

        const pedidos = servidorFalso({ 'ubicacion/lote': { estado: 429, retryAfter: '30' } });

        await vaciarCola();
        await encolar({ ruta: 'incidentes/1/en-sitio', cuerpo: '{}' });
        await vaciarCola();
        await vaciarCola();

        expect(rutasDe(pedidos)).toEqual(['ubicacion/lote', 'incidentes/1/en-sitio']);
        expect((await leerCola()).length).toBe(150);
    });

    it('sin cabecera Retry-After espera un minuto; una cabecera absurda se acota', () => {
        const con = (valor: string | null) => ({ headers: { get: () => valor } });

        expect(segundosDeEspera(con('7'))).toBe(7);
        expect(segundosDeEspera(con(null))).toBe(60);
        expect(segundosDeEspera(con('mañana'))).toBe(60);
        expect(segundosDeEspera(con('0'))).toBe(60);
        expect(segundosDeEspera(con('-5'))).toBe(60);
        expect(segundosDeEspera(con('99999'))).toBe(300);
        expect(segundosDeEspera({})).toBe(60);
        expect(segundosDeEspera(undefined)).toBe(60);
    });

    it('`pedir()` cuelga del error del 429 los segundos que pidió el servidor', async () => {
        servidorFalso({ 'turno/cerrar': { estado: 429, retryAfter: '12' } });

        const error = await pedir('turno/cerrar', { method: 'POST', body: '{}' }).then(
            () => null,
            (fallo: { estado?: number; reintentarEnS?: number }) => fallo,
        );

        expect(error?.estado).toBe(429);
        expect(error?.reintentarEnS).toBe(12);
        expect(esperaDelServidorMs('acciones')).toBeGreaterThan(11_000);
        expect(esperaDelServidorMs('rastro')).toBe(0);
    });

    it('cerrar la sesión olvida las esperas: son de quien ya se bajó', async () => {
        servidorFalso({ ubicacion: { estado: 429, retryAfter: '30' } });

        await pedir('ubicacion', { method: 'POST', body: punto(0) }).catch(() => null);

        expect(rastroAtascado()).toBe(true);

        invalidarSesion();

        expect(esperaDelServidorMs()).toBe(0);
        expect(rastroAtascado()).toBe(false);
    });

    it('la marca de rastro pendiente se apaga cuando la cola queda sin puntos', async () => {
        await encolarPuntos(3);

        expect(rastroAtascado()).toBe(true);

        servidorFalso();

        await vaciarCola();

        expect(rastroAtascado()).toBe(false);
    });
});

describe('si el servidor rechaza el lote, los puntos no se descartan', () => {
    it('un 404 (servidor sin el endpoint) los manda de a uno por `ubicacion`', async () => {
        await encolarPuntos(3);

        const pedidos = servidorFalso({ 'ubicacion/lote': 404 });
        const resultado = await vaciarCola();

        expect(rutasDe(pedidos)).toEqual(['ubicacion/lote', 'ubicacion', 'ubicacion', 'ubicacion']);
        expect(pedidos.slice(1).map((pedido) => pedido.cuerpo)).toEqual([punto(0), punto(1), punto(2)]);
        expect(resultado).toMatchObject({ enviadas: 3, descartadas: 0, mensajesDescartados: [], pendientes: 0 });
    });

    it('un 422 o un 413 del lote tampoco borra los puntos', async () => {
        for (const estado of [422, 413]) {
            await olvidarCola();
            await encolarPuntos(2);

            const pedidos = servidorFalso({ 'ubicacion/lote': estado });
            const resultado = await vaciarCola();

            expect(rutasDe(pedidos), `con ${estado}`).toEqual(['ubicacion/lote', 'ubicacion', 'ubicacion']);
            expect(resultado.enviadas, `con ${estado}`).toBe(2);
            expect(resultado.descartadas, `con ${estado}`).toBe(0);
        }
    });

    it('un 401 en el lote es sesión revocada: la cola queda intacta', async () => {
        await encolarPuntos(3);

        servidorFalso({ 'ubicacion/lote': 401 });

        const resultado = await vaciarCola();

        expect(resultado).toMatchObject({ enviadas: 0, descartadas: 0, sesionRevocada: true, pendientes: 3 });
    });

    it('un 500 del lote deja los puntos para después', async () => {
        await encolarPuntos(3);

        const pedidos = servidorFalso({ 'ubicacion/lote': 500 });
        const resultado = await vaciarCola();

        expect(rutasDe(pedidos)).toEqual(['ubicacion/lote']);
        expect(resultado).toMatchObject({ enviadas: 0, descartadas: 0, pendientes: 3 });
    });
});
```

Registrar el rojo (tiene que FALLAR: `api.js` todavía no exporta `olvidarEsperas`, `esperaDelServidorMs`, `rastroAtascado`, `segundosDeEspera` ni `PUNTOS_POR_LOTE`, y el vaciado manda un punto por petición):

```bash
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 3 --rojo 'npx vitest run resources/app-terreno/rastro-por-lotes.test.ts'
```

### Paso 2 — el código

**`resources/app-terreno/api.js`** — el cambio completo:

```diff
--- a/resources/app-terreno/api.js
+++ b/resources/app-terreno/api.js
@@ -28,6 +28,7 @@
 
 export function invalidarSesion() {
     generacion++;
+    olvidarEsperas();
 }
 const CLAVE_REVERB = 'terreno.reverb';
 
@@ -287,6 +288,14 @@
         // La cola decide con esto si reintenta o descarta. Un mensaje de texto
         // no alcanza: un 429 y un 422 pueden traer el mismo texto.
         error.estado = respuesta.status;
+
+        if (respuesta.status === 429) {
+            // Cuánto pidió esperar el servidor (`Retry-After`). Queda colgado
+            // del error para quien reintenta a mano y anotado por cupo para la
+            // cola y el GPS: volver antes sólo consigue otro 429.
+            error.reintentarEnS = segundosDeEspera(respuesta);
+            esperaHasta[cupoDe(ruta)] = Date.now() + error.reintentarEnS * 1000;
+        }
         // Lo que el servidor dijo DE VERDAD, aparte del «Error 422» de relleno:
         // la cola sólo le muestra al patrullero un texto que se entienda.
         error.mensajeDelServidor = typeof cuerpo.message === 'string' && cuerpo.message.trim() !== ''
@@ -299,6 +308,76 @@
     return cuerpo;
 }
 
+/*
+ * LA ESPERA QUE PIDE EL SERVIDOR (429 + `Retry-After`).
+ *
+ * El servidor lleva DOS cupos por usuario: el del rastro (`ubicacion`,
+ * `ubicacion/lote`) y el de las acciones (todo lo demás). Un 429 del rastro no
+ * dice nada sobre las acciones, así que la espera se anota por cupo.
+ */
+const esperaHasta = { rastro: 0, acciones: 0 };
+
+/** Sin `Retry-After` se espera un minuto, que es la ventana del servidor. */
+const ESPERA_POR_DEFECTO_S = 60;
+
+/** Ningún `Retry-After` se respeta por más que esto: un valor absurdo no deja la cola muda. */
+const ESPERA_MAXIMA_S = 300;
+
+/**
+ * Los segundos del `Retry-After` de una respuesta, entre 1 y `ESPERA_MAXIMA_S`.
+ *
+ * Tolera una respuesta sin `headers` (los dobles de las pruebas) y una cabecera
+ * ausente o ilegible: ahí vale `ESPERA_POR_DEFECTO_S`.
+ */
+export function segundosDeEspera(respuesta) {
+    const crudo = Number.parseInt(respuesta?.headers?.get?.('Retry-After') ?? '', 10);
+
+    return Number.isFinite(crudo) && crudo > 0 ? Math.min(crudo, ESPERA_MAXIMA_S) : ESPERA_POR_DEFECTO_S;
+}
+
+/** A qué cupo del servidor pertenece una ruta de `pedir()`. */
+function cupoDe(ruta) {
+    return ruta === RUTA_DE_UBICACION || ruta === RUTA_DEL_LOTE ? 'rastro' : 'acciones';
+}
+
+/**
+ * Cuántos milisegundos faltan para que el servidor vuelva a aceptar.
+ *
+ * Sin argumento, lo que falte del cupo que más tarde; con `'rastro'` o
+ * `'acciones'`, sólo el de ese cupo. Cero si no hay ninguna espera vigente.
+ */
+export function esperaDelServidorMs(cupo = null) {
+    const hasta = cupo === null ? Math.max(esperaHasta.rastro, esperaHasta.acciones) : (esperaHasta[cupo] ?? 0);
+
+    return Math.max(0, hasta - Date.now());
+}
+
+/*
+ * Si hay rastro esperando en la cola, EN MEMORIA.
+ *
+ * Lo consulta el GPS en cada punto (`rastroAtascado()`), así que no puede costar
+ * una lectura del almacén -la cola puede llevar fotos en base64-. Lo enciende
+ * `encolar()` y lo ajusta cada vaciado con lo que de verdad quedó. Tras
+ * reiniciar la app arranca apagado: el primer vaciado lo corrige.
+ */
+let rastroEnCola = false;
+
+/**
+ * Si un punto nuevo del GPS debe ir a la cola en vez de salir directo: ya hay
+ * rastro esperando (saldría desordenado y en paralelo con el vaciado) o el
+ * servidor pidió esperar (sólo conseguiría otro 429).
+ */
+export function rastroAtascado() {
+    return rastroEnCola || esperaDelServidorMs('rastro') > 0;
+}
+
+/** Olvida las esperas y la marca del rastro: al cerrar sesión y entre pruebas. */
+export function olvidarEsperas() {
+    esperaHasta.rastro = 0;
+    esperaHasta.acciones = 0;
+    rastroEnCola = false;
+}
+
 /** El aviso de una acción descartada cuando la central no explicó por qué. */
 const DESCARTE_SIN_MENSAJE = 'La central rechazó una acción guardada sin señal. Revisa el incidente.';
 
@@ -358,6 +437,12 @@
 /** La ruta del rastro del GPS, la única que se poda por antigüedad. */
 const RUTA_DE_UBICACION = 'ubicacion';
 
+/** La ruta que recibe el rastro encolado de a varios puntos por petición. */
+const RUTA_DEL_LOTE = 'ubicacion/lote';
+
+/** Cuántos puntos viajan como mucho en un lote: el tope de `POST ubicacion/lote`. */
+export const PUNTOS_POR_LOTE = 100;
+
 /**
  * Cuántos puntos del rastro se conservan como mucho.
  *
@@ -448,6 +533,10 @@
 
         await Preferences.set({ key: CLAVE_COLA, value: JSON.stringify(conLaNueva) });
 
+        if (accion.ruta === RUTA_DE_UBICACION) {
+            rastroEnCola = true;
+        }
+
         return true;
     });
 }
@@ -478,6 +567,7 @@
     // siguiente patrullero.
     await enExclusiva(async () => {
         await Preferences.remove({ key: CLAVE_COLA });
+        rastroEnCola = false;
     });
 }
 
@@ -523,6 +613,50 @@
 }
 
 /**
+ * Quita de la cola los puntos de UN lote ya entregado, en una sola escritura.
+ *
+ * Mismo contrato que `quitarDeLaCola()`: relee, quita sólo lo que se le pasa y
+ * no toca nada más. Un punto que ya no está (lo podó el tope) se salta.
+ */
+function quitarVariasDeLaCola(acciones, generacionDeOrigen) {
+    return enExclusiva(async () => {
+        if (generacionDeOrigen !== generacion) {
+            return 'sin-sesion';
+        }
+
+        const cola = await leerCola();
+
+        for (const accion of acciones) {
+            const indice = cola.findIndex(
+                (candidata) =>
+                    candidata.encoladoEn === accion.encoladoEn &&
+                    candidata.ruta === accion.ruta &&
+                    candidata.cuerpo === accion.cuerpo,
+            );
+
+            if (indice !== -1) {
+                cola.splice(indice, 1);
+            }
+        }
+
+        await Preferences.set({ key: CLAVE_COLA, value: JSON.stringify(cola) });
+
+        return 'quitadas';
+    });
+}
+
+/** El punto de una entrada de la cola, como objeto. Un cuerpo ilegible viaja vacío y el servidor lo rechaza. */
+function puntoDe(accion) {
+    try {
+        const punto = JSON.parse(accion.cuerpo ?? '');
+
+        return punto !== null && typeof punto === 'object' ? punto : {};
+    } catch {
+        return {};
+    }
+}
+
+/**
  * Reintenta lo encolado, en orden.
  *
  * Se detiene en el primer fallo reintentable y conserva el resto: enviar lo que
@@ -558,87 +692,58 @@
  */
 async function entregarLoPendiente() {
     const generacionDeOrigen = generacion;
-    let enviadas = 0;
-    let descartadas = 0;
-    // C1-M2: el mensaje TAL CUAL lo manda el servidor por cada acción
-    // descartada -no uno genérico-, para que quien llama pueda avisarle a la
-    // patrullero que algo de lo que registró NO quedó hecho. El caso típico
-    // es que la central reasignó el incidente mientras esperaba señal
-    // (commit 8eae3c9, «cambió de patrulla»).
-    const mensajesDescartados = [];
-    let sesionRevocada = false;
+    const cuenta = { enviadas: 0, descartadas: 0, mensajesDescartados: [], sesionRevocada: false, sinRed: false };
 
+    // PRIMERO lo que hizo la patrulla, en su orden; DESPUÉS el rastro. El
+    // rastro no pertenece a la máquina de estado de ningún incidente, así que
+    // su orden respecto de las acciones da igual, y retrasarlas no: con
+    // cientos de puntos por delante, «Cerrar turno» y «En sitio» esperaban
+    // minutos detrás de un recorrido viejo.
     for (;;) {
         // Sin sesión no se sigue enviando: `salir()` ya borró todo.
         if (generacionDeOrigen !== generacion) {
             break;
         }
 
-        const cola = await leerCola();
+        const accion = (await leerCola()).find((candidata) => candidata.ruta !== RUTA_DE_UBICACION);
 
-        if (cola.length === 0) {
+        if (accion === undefined) {
             break;
         }
 
-        const accion = cola[0];
-        let seQuita = true;
-
-        try {
-            await pedir(accion.ruta, {
-                method: accion.metodo ?? 'POST',
-                body: accion.cuerpo,
-                // Las acciones de un APK viejo no traen clave: salen como antes.
-                ...(accion.id_cliente ? { headers: { 'Idempotency-Key': accion.id_cliente } } : {}),
-            });
-            enviadas++;
-        } catch (error) {
-            if (error?.estado === 401) {
-                // LA REVOCACIÓN NO ES UN RECHAZO DE LA ACCIÓN. Un 401 dice que
-                // este teléfono ya no tiene acceso, no que lo que la patrulla
-                // registró esté mal: tratarlo como rechazo definitivo descartaba
-                // la cola ENTERA en silencio -una ronda por cerrar, un incidente
-                // sin mover- mientras el operador creía haber revocado nada más
-                // que un token. Se detiene acá, sin tocar la cola, y se avisa
-                // hacia arriba: quien llama corre `salir()` y lo explica. Sin
-                // token no se puede enviar nada más, así que seguir el bucle
-                // sólo repetiría el 401 por cada acción.
-                sesionRevocada = true;
-                seQuita = false;
-            } else if (sePuedeReintentar(error)) {
-                // Se detiene acá y conserva ésta y todas las que siguen, sin
-                // intentarlas: enviar lo que viene después alteraría el orden de
-                // los hechos y el servidor rechaza «resuelto» antes que «en sitio».
-                seQuita = false;
-            } else {
-                descartadas++;
-                // Sin `message` del servidor, «Error 422» no le dice nada al
-                // patrullero: se avisa con un texto fijo que dice qué hacer.
-                mensajesDescartados.push(error?.mensajeDelServidor ?? DESCARTE_SIN_MENSAJE);
-            }
-        }
-
-        if (! seQuita) {
+        if (! (await entregarUna(accion, cuenta))) {
             break;
         }
 
-        // Sin sesión se corta; que la acción ya no esté (la podó el tope del
-        // rastro mientras viajaba) no frena lo que queda detrás.
+        // Sin sesión se corta; que la acción ya no esté no frena lo que queda.
         if ((await quitarDeLaCola(accion, generacionDeOrigen)) === 'sin-sesion') {
             break;
         }
     }
 
+    // Sin acceso o sin red no hay rastro que mandar. Un 429, un 426 o un 5xx de
+    // una ACCIÓN no dice nada del rastro: su cupo es otro.
+    if (! cuenta.sesionRevocada && ! cuenta.sinRed) {
+        await entregarElRastro(generacionDeOrigen, cuenta);
+    }
+
+    const quedan = generacionDeOrigen === generacion ? await leerCola() : [];
+
+    if (generacionDeOrigen === generacion) {
+        rastroEnCola = quedan.some((accion) => accion.ruta === RUTA_DE_UBICACION);
+    }
+
     return {
-        enviadas,
-        descartadas,
-        mensajesDescartados,
+        enviadas: cuenta.enviadas,
+        descartadas: cuenta.descartadas,
+        mensajesDescartados: cuenta.mensajesDescartados,
         // Lo que quedó de verdad en el almacén, no lo que este vaciado creía:
         // incluye lo que se encoló mientras corría, que es lo que hace que
         // `sincronizarCuandoSePueda()` se reprograme en vez de dejarlo ahí.
         // Con la sesión revocada es, además, lo que el patrullero tiene que
         // saber: cuántas acciones quedaron sin enviar.
-        pendientes: generacionDeOrigen === generacion ? (await leerCola()).length : 0,
-        sesionRevocada,
+        pendientes: quedan.length,
+        sesionRevocada: cuenta.sesionRevocada,
         // La sesión con la que salió el vaciado. Quien lo anota tarde la
         // compara con la de ahora: si `salir()` corrió mientras viajaba, el
         // resultado es de quien ya se bajó del móvil y no se pinta.
@@ -647,6 +752,114 @@
 }
 
 /**
+ * Manda UNA entrada de la cola. Devuelve si hay que quitarla (enviada o
+ * descartada) o si el vaciado de ese tramo se detiene acá, con ella adentro.
+ */
+async function entregarUna(accion, cuenta) {
+    try {
+        await pedir(accion.ruta, {
+            method: accion.metodo ?? 'POST',
+            body: accion.cuerpo,
+            // Las acciones de un APK viejo no traen clave: salen como antes.
+            ...(accion.id_cliente ? { headers: { 'Idempotency-Key': accion.id_cliente } } : {}),
+        });
+        cuenta.enviadas++;
+
+        return true;
+    } catch (error) {
+        if (error?.estado === 401) {
+            // LA REVOCACIÓN NO ES UN RECHAZO DE LA ACCIÓN. Un 401 dice que
+            // este teléfono ya no tiene acceso, no que lo que la patrulla
+            // registró esté mal: se detiene acá, sin tocar la cola, y se avisa
+            // hacia arriba: quien llama corre `salir()` y lo explica.
+            cuenta.sesionRevocada = true;
+
+            return false;
+        }
+
+        if (sePuedeReintentar(error)) {
+            // Se detiene acá y conserva ésta y las que siguen de su tramo:
+            // enviar lo que viene después alteraría el orden de los hechos.
+            cuenta.sinRed = esFalloDeRed(error);
+
+            return false;
+        }
+
+        cuenta.descartadas++;
+        // Sin `message` del servidor, «Error 422» no le dice nada al
+        // patrullero: se avisa con un texto fijo que dice qué hacer.
+        cuenta.mensajesDescartados.push(error?.mensajeDelServidor ?? DESCARTE_SIN_MENSAJE);
+
+        return true;
+    }
+}
+
+/**
+ * Entrega el rastro encolado, de a `PUNTOS_POR_LOTE` puntos por petición.
+ *
+ * - Respeta la espera que pidió el servidor: con un 429 vigente del rastro no
+ *   manda nada (sólo conseguiría otro).
+ * - Un solo punto viaja por `ubicacion`, como siempre.
+ * - Si el servidor RECHAZA el lote (404 de un servidor sin el endpoint, 413,
+ *   422), los puntos NO se descartan: el resto de la pasada sale de a uno por
+ *   `ubicacion`, donde cada punto se acepta o se rechaza por lo que es.
+ * - Lo que falla por «ahora no» (429, 5xx, sin red) se queda entero en la cola.
+ */
+async function entregarElRastro(generacionDeOrigen, cuenta) {
+    let deAUno = false;
+
+    for (;;) {
+        if (generacionDeOrigen !== generacion || esperaDelServidorMs('rastro') > 0) {
+            return;
+        }
+
+        const puntos = (await leerCola())
+            .filter((candidata) => candidata.ruta === RUTA_DE_UBICACION)
+            .slice(0, PUNTOS_POR_LOTE);
+
+        if (puntos.length === 0) {
+            return;
+        }
+
+        if (deAUno || puntos.length === 1) {
+            if (! (await entregarUna(puntos[0], cuenta))) {
+                return;
+            }
+
+            if ((await quitarDeLaCola(puntos[0], generacionDeOrigen)) === 'sin-sesion') {
+                return;
+            }
+
+            continue;
+        }
+
+        try {
+            await pedir(RUTA_DEL_LOTE, { method: 'POST', body: JSON.stringify({ puntos: puntos.map(puntoDe) }) });
+        } catch (error) {
+            if (error?.estado === 401) {
+                cuenta.sesionRevocada = true;
+
+                return;
+            }
+
+            if (sePuedeReintentar(error)) {
+                return;
+            }
+
+            deAUno = true;
+
+            continue;
+        }
+
+        cuenta.enviadas += puntos.length;
+
+        if ((await quitarVariasDeLaCola(puntos, generacionDeOrigen)) === 'sin-sesion') {
+            return;
+        }
+    }
+}
+
+/**
  * Reintenta lo encolado, en orden, UNA sola vez a la vez.
  *
  * Un segundo llamado con un vaciado en curso no arranca otro: espera al que hay
```

Lo que NO cambia en `api.js` (y los tests existentes lo vigilan): `insertar()` (el pánico a la cabeza), `podarElRastro()` y su tope de 500, `encolar()` con su `id_cliente`, la exclusión mutua, `vaciarCola()` (un solo vaciado a la vez) y la forma de `ResultadoDeVaciado` (mismas claves: no se agrega ninguna).

**`resources/app-terreno/api.d.ts`**:

```diff
--- a/resources/app-terreno/api.d.ts
+++ b/resources/app-terreno/api.d.ts
@@ -120,6 +120,24 @@
  */
 export declare const TOPE_DE_PUNTOS_DE_UBICACION: number;
 
+/** Cuántos puntos del rastro viajan como mucho en un `POST ubicacion/lote`. */
+export declare const PUNTOS_POR_LOTE: number;
+
+/** Los segundos del `Retry-After` de una respuesta (1–300); sin cabecera, 60. */
+export declare function segundosDeEspera(respuesta: unknown): number;
+
+/**
+ * Milisegundos que faltan para que el servidor vuelva a aceptar tras un 429.
+ * Sin argumento, el cupo que más tarde; cero si no hay espera vigente.
+ */
+export declare function esperaDelServidorMs(cupo?: 'rastro' | 'acciones' | null): number;
+
+/** Si un punto nuevo del GPS debe encolarse en vez de salir directo. */
+export declare function rastroAtascado(): boolean;
+
+/** Olvida las esperas del servidor y la marca del rastro (cierre de sesión y pruebas). */
+export declare function olvidarEsperas(): void;
+
 export declare function generacionDeSesion(): number;
 
 export declare function invalidarSesion(): void;
```

**`resources/app-terreno/reintentos.d.ts`**:

```diff
--- a/resources/app-terreno/reintentos.d.ts
+++ b/resources/app-terreno/reintentos.d.ts
@@ -9,6 +9,8 @@
     estado?: number;
     /** El `message` que mandó el servidor; `null` si no mandó ninguno. */
     mensajeDelServidor?: string | null;
+    /** Sólo en un 429: los segundos que el servidor pidió esperar (`Retry-After`). */
+    reintentarEnS?: number;
 }
 
 export declare function esFalloDeRed(error: unknown): boolean;
```

### Paso 3 — verificación (cada comando debe terminar en `exit=0`)

```bash
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 3 'npx vitest run resources/app-terreno/rastro-por-lotes.test.ts'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 3 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 3 'npx tsc --noEmit'
```

- `npx vitest run resources/app-terreno` corre los 120 archivos de la app: `cola.test.ts`, `cola-concurrencia.test.ts`, `api-version.test.ts` y `borrado-al-salir.test.ts` tienen que seguir en verde SIN tocarlos.

### Paso 4 — commit

```bash
git add -- resources/app-terreno/rastro-por-lotes.test.ts
git commit --only -m "fix(app-terreno): la cola manda primero las acciones y el rastro por lotes

El vaciado enviaba un punto por petición en FIFO estricta: con cientos de
puntos atrasados, el cierre de turno y las acciones esperaban detrás hasta
chocar con el 429. Ahora salen primero las acciones, el rastro viaja de a
cien puntos, el Retry-After queda anotado y un lote rechazado no descarta
ningún punto." -- resources/app-terreno/rastro-por-lotes.test.ts resources/app-terreno/api.js resources/app-terreno/api.d.ts resources/app-terreno/reintentos.d.ts
```

### Criterios de aceptación

- El vaciado manda primero todo lo que no es `ubicacion`, en su orden, y después el rastro en lotes de hasta 100 por `ubicacion/lote`; un solo punto sale por `ubicacion`.
- Un 429, un 5xx o un fallo de red del lote dejan todos los puntos en la cola, en su orden.
- Un 404, 413 o 422 del lote no descarta puntos: el resto de la pasada sale de a uno por `ubicacion`.
- Un 429 de una acción no impide mandar el rastro, y al revés. Sin red o con 401 no se intenta el rastro.
- `pedir()` cuelga `reintentarEnS` del error 429 y anota la espera por cupo; con la espera del rastro vigente no se vuelve a pedir rastro.
- `invalidarSesion()` olvida las esperas y la marca de rastro pendiente.

## Tarea 4: el GPS no manda directo cuando hay rastro pendiente o un 429 vigente, y el reintento respeta `Retry-After`

### Archivos

- `resources/app-terreno/terreno-nativo-rafaga.test.ts` (nuevo)
- `resources/app-terreno/terreno-nativo.js`
- `resources/app-terreno/terreno-nativo-gps.test.ts` (una sola edición, de aislamiento, descrita abajo)

### Paso 1 — el test, completo, ANTES del código

Crear `resources/app-terreno/terreno-nativo-rafaga.test.ts` con este contenido exacto:

```ts
/**
 * @vitest-environment node
 *
 * LA RÁFAGA DEL GPS NO SE CONVIERTE EN UNA RÁFAGA DE PETICIONES.
 *
 * Producción, 17-nov-2026: tras 38 minutos sin enviar, el plugin entregó de
 * golpe las posiciones atrasadas y `reportarUbicacion()` mandó CADA una directo
 * y en paralelo: 468 `POST ubicacion` en 8 segundos, 347 con 429. Y después la
 * app reintentó a los 60 s fijos, sin mirar el `Retry-After` del servidor.
 *
 * Lo que se mide acá, contra `terreno-nativo.js` y `api.js` de verdad:
 *
 * - un solo punto viaja directo a la vez; el resto va a la cola y sale por lotes;
 * - con rastro esperando o con un 429 vigente, el punto nuevo se encola sin pedir;
 * - el reintento espera lo que dijo el servidor (`Retry-After`), y un minuto
 *   sólo cuando no dijo nada.
 */
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';

const nativo = vi.hoisted(() => ({
    alPosicion: null as null | ((posicion: unknown, error?: unknown) => Promise<void>),
}));

vi.mock('@capacitor/core', () => ({
    registerPlugin: (nombre: string) =>
        nombre === 'BackgroundGeolocation'
            ? {
                  addWatcher: async (_opciones: unknown, alPosicion: (posicion: unknown, error?: unknown) => Promise<void>) => {
                      nativo.alPosicion = alPosicion;

                      return 'vigilante-1';
                  },
                  removeWatcher: async () => {},
                  openSettings: async () => {},
              }
            : {},
}));
vi.mock('@capacitor/local-notifications', () => ({ LocalNotifications: {} }));
vi.mock('@capacitor/network', () => ({
    Network: { addListener: async () => ({ remove: async () => {} }), getStatus: async () => ({ connected: true }) },
}));
vi.mock('@capacitor/haptics', () => ({ Haptics: {}, ImpactStyle: {}, NotificationType: {} }));
vi.mock('@capacitor/camera', () => ({ Camera: {}, CameraResultType: {}, CameraSource: {} }));
vi.mock('@capacitor/app', () => ({ App: { addListener: async () => ({ remove: async () => {} }) } }));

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

function ventanaNueva(): void {
    (globalThis as Record<string, unknown>).window = {
        localStorage: new AlmacenDePrueba(),
        Capacitor: { isNativePlatform: () => true },
        addEventListener(): void {},
        removeEventListener(): void {},
    };
}

ventanaNueva();

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { encolar, guardarServidor, guardarToken, leerCola, olvidarCola, olvidarEsperas } = await import('./api.js');
const { detenerGpsDeFondo, iniciarGpsDeFondo, sincronizarCuandoSePueda } = await import('./terreno-nativo.js');

interface Pedido {
    ruta: string;
    cuerpo: string | null;
}

type Contestacion = number | 'sin-senal' | { estado: number; retryAfter?: string };

function servidorFalso(responder: (ruta: string) => Contestacion = () => 200): Pedido[] {
    const pedidos: Pedido[] = [];

    (globalThis as Record<string, unknown>).fetch = async (url: string, opciones: RequestInit = {}) => {
        const ruta = String(url).replace(/^.*\/api\/patrullero\//, '');

        pedidos.push({ ruta, cuerpo: (opciones.body as string | undefined) ?? null });

        const contestacion = responder(ruta);

        if (contestacion === 'sin-senal') {
            throw new TypeError('Failed to fetch');
        }

        const estado = typeof contestacion === 'number' ? contestacion : contestacion.estado;
        const retryAfter = typeof contestacion === 'number' ? undefined : contestacion.retryAfter;

        return {
            ok: estado < 400,
            status: estado,
            headers: { get: (nombre: string) => (nombre.toLowerCase() === 'retry-after' ? (retryAfter ?? null) : null) },
            json: async () => (estado < 400 ? {} : { message: estado === 429 ? 'Too Many Attempts.' : `Error ${estado}` }),
        };
    };

    return pedidos;
}

const INICIO = Date.parse('2026-11-17T12:00:00.000Z');

/** Entrega al oyente del GPS el punto número `n`, con su propia hora de captura. */
function llegaPosicion(n: number): Promise<void> {
    return (nativo.alPosicion as (posicion: unknown) => Promise<void>)({
        latitude: -34.06 - n / 100000,
        longitude: -70.72,
        time: INICIO - 3_600_000 + n * 1000,
    });
}

/** Las horas de captura de todos los puntos que llegaron al servidor, sueltos o en lote. */
function capturasEntregadas(pedidos: Pedido[]): string[] {
    return pedidos.flatMap((pedido) => {
        const cuerpo = JSON.parse(pedido.cuerpo ?? '{}') as { capturado_en?: string; puntos?: { capturado_en: string }[] };

        return pedido.ruta === 'ubicacion/lote' ? (cuerpo.puntos ?? []).map((p) => p.capturado_en) : [cuerpo.capturado_en as string];
    });
}

const rutasDe = (pedidos: Pedido[]): string[] => pedidos.map((pedido) => pedido.ruta);

beforeEach(async () => {
    vi.useFakeTimers({ now: INICIO });
    ventanaNueva();

    await detenerGpsDeFondo();
    await olvidarCola();
    olvidarEsperas();

    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');

    await iniciarGpsDeFondo();
});

afterEach(() => {
    vi.useRealTimers();
});

describe('cuatrocientas posiciones atrasadas de golpe', () => {
    it('NO generan cuatrocientas peticiones: una directa y el resto por lotes, sin perder ni repetir ninguna', async () => {
        const pedidos = servidorFalso();

        sincronizarCuandoSePueda();
        await vi.advanceTimersByTimeAsync(0);

        await Promise.all(Array.from({ length: 400 }, (_, n) => llegaPosicion(n)));

        // Mientras llega la ráfaga sólo salió UN punto directo.
        expect(rutasDe(pedidos)).toEqual(['ubicacion']);

        await vi.advanceTimersByTimeAsync(5_000);

        expect(pedidos.length).toBeLessThanOrEqual(6);
        expect(rutasDe(pedidos).filter((ruta) => ruta === 'ubicacion')).toHaveLength(1);
        expect(rutasDe(pedidos).filter((ruta) => ruta === 'ubicacion/lote').length).toBeGreaterThanOrEqual(4);

        const capturas = capturasEntregadas(pedidos);

        expect(capturas).toHaveLength(400);
        expect(new Set(capturas).size).toBe(400);
        expect(await leerCola()).toEqual([]);
    });

    it('contra un servidor que corta el rastro, la ráfaga no insiste: una petición y todo a la cola', async () => {
        const pedidos = servidorFalso(() => ({ estado: 429, retryAfter: '30' }));

        sincronizarCuandoSePueda();
        await vi.advanceTimersByTimeAsync(0);

        await Promise.all(Array.from({ length: 400 }, (_, n) => llegaPosicion(n)));
        await vi.advanceTimersByTimeAsync(5_000);

        expect(pedidos).toHaveLength(1);
        expect(await leerCola()).toHaveLength(400);
    });
});

describe('con rastro esperando, el punto nuevo no sale directo', () => {
    it('se encola detrás, sin pedir nada', async () => {
        await encolar({ ruta: 'ubicacion', cuerpo: '{"latitud":-34.06,"longitud":-70.72,"capturado_en":"2026-11-17T11:00:00.000Z"}' });

        const pedidos = servidorFalso();

        await llegaPosicion(1);

        expect(pedidos).toEqual([]);
        expect((await leerCola()).map((accion: { ruta: string }) => accion.ruta)).toEqual(['ubicacion', 'ubicacion']);
    });

    it('con la cola vacía y sin espera, el punto sale directo como siempre', async () => {
        const pedidos = servidorFalso();

        await llegaPosicion(1);
        await llegaPosicion(2);

        expect(rutasDe(pedidos)).toEqual(['ubicacion', 'ubicacion']);
        expect(await leerCola()).toEqual([]);
    });
});

describe('el reintento respeta el Retry-After del servidor', () => {
    it('tras un 429 con Retry-After: 7 vuelve a los 7 s, no a los 60, y entrega todo junto', async () => {
        const pedidos = servidorFalso(() => (Date.now() - INICIO < 7_000 ? { estado: 429, retryAfter: '7' } : 200));

        sincronizarCuandoSePueda();
        await vi.advanceTimersByTimeAsync(0);

        await llegaPosicion(1);
        await llegaPosicion(2);
        await llegaPosicion(3);

        // Un solo intento: los otros dos puntos se encolaron sin pedir.
        expect(rutasDe(pedidos)).toEqual(['ubicacion']);
        expect(await leerCola()).toHaveLength(3);

        await vi.advanceTimersByTimeAsync(6_900);

        expect(pedidos).toHaveLength(1);

        await vi.advanceTimersByTimeAsync(200);

        expect(rutasDe(pedidos)).toEqual(['ubicacion', 'ubicacion/lote']);
        expect(capturasEntregadas(pedidos.slice(1))).toHaveLength(3);
        expect(await leerCola()).toEqual([]);
    });

    it('si el 429 no trae Retry-After, espera el minuto de siempre', async () => {
        const pedidos = servidorFalso(() => (Date.now() - INICIO < 60_000 ? 429 : 200));

        sincronizarCuandoSePueda();
        await vi.advanceTimersByTimeAsync(0);

        await llegaPosicion(1);

        expect(pedidos).toHaveLength(1);

        await vi.advanceTimersByTimeAsync(59_000);

        expect(pedidos).toHaveLength(1);

        await vi.advanceTimersByTimeAsync(1_500);

        expect(rutasDe(pedidos)).toEqual(['ubicacion', 'ubicacion']);
        expect(await leerCola()).toEqual([]);
    });

    it('sin señal, los puntos se guardan sin martillar: un intento por minuto', async () => {
        const pedidos = servidorFalso(() => 'sin-senal');

        sincronizarCuandoSePueda();
        await vi.advanceTimersByTimeAsync(0);

        await llegaPosicion(1);
        await vi.advanceTimersByTimeAsync(1_100);

        // El punto directo y el primer intento de vaciado.
        expect(pedidos).toHaveLength(2);

        await llegaPosicion(2);
        await llegaPosicion(3);
        await llegaPosicion(4);
        await vi.advanceTimersByTimeAsync(30_000);

        expect(pedidos).toHaveLength(2);
        expect(await leerCola()).toHaveLength(4);

        await vi.advanceTimersByTimeAsync(31_000);

        expect(pedidos).toHaveLength(3);
        expect(await leerCola()).toHaveLength(4);
    });
});
```

Registrar el rojo (tiene que FALLAR: hoy 400 posiciones son 400 peticiones y el reintento espera 60 s fijos):

```bash
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 4 --rojo 'npx vitest run resources/app-terreno/terreno-nativo-rafaga.test.ts'
```

### Paso 2 — el código

**`resources/app-terreno/terreno-nativo.js`** — el cambio completo:

```diff
--- a/resources/app-terreno/terreno-nativo.js
+++ b/resources/app-terreno/terreno-nativo.js
@@ -4,7 +4,7 @@
 import { Haptics, ImpactStyle, NotificationType } from '@capacitor/haptics';
 import { Camera, CameraResultType, CameraSource } from '@capacitor/camera';
 import { App } from '@capacitor/app';
-import { encolar, generacionDeSesion, pedir, sePuedeReintentar, vaciarCola } from './api.js';
+import { encolar, esperaDelServidorMs, generacionDeSesion, pedir, rastroAtascado, sePuedeReintentar, vaciarCola } from './api.js';
 
 /**
  * Lo que la app hace y la PWA no puede: seguir reportando con la pantalla
@@ -289,20 +289,50 @@
 
     const cuerpo = JSON.stringify(punto);
 
+    // UN SOLO PUNTO DIRECTO A LA VEZ, y ninguno si ya hay rastro esperando o si
+    // el servidor pidió esperar. Al volver de una zona sin cobertura el plugin
+    // entrega de golpe cientos de posiciones atrasadas: mandarlas todas, en
+    // paralelo, eran 468 peticiones en 8 segundos (17-nov-2026), 347 de ellas
+    // con 429. A la cola: de ahí salen por lotes, en orden y sin perderse.
+    if (envioDirectoEnVuelo || rastroAtascado()) {
+        await guardarPunto(cuerpo, generacion);
+
+        return;
+    }
+
+    envioDirectoEnVuelo = true;
+
     try {
         await pedir('ubicacion', { method: 'POST', body: cuerpo });
     } catch (error) {
         if (sePuedeReintentar(error)) {
-            try {
-                await encolar({ ruta: 'ubicacion', cuerpo }, generacion);
-            } catch (fallo) {
-                // El almacén puede rechazar la escritura (cuota llena). Un punto
-                // del rastro no vale una promesa rechazada sin dueño dentro del
-                // oyente del GPS: eso se lleva por delante el `alReportar()` que
-                // viene después, que es lo que mantiene viva la cabecera.
-                console.error(fallo);
-            }
+            await guardarPunto(cuerpo, generacion);
         }
+    } finally {
+        envioDirectoEnVuelo = false;
+    }
+}
+
+/** Si hay un punto del GPS viajando directo ahora mismo. */
+let envioDirectoEnVuelo = false;
+
+/**
+ * Pide un vaciado de la cola «pronto». Lo instala `sincronizarCuandoSePueda()`;
+ * antes de eso (o en las pruebas que no lo arrancan) no hace nada.
+ */
+let pedirVaciado = null;
+
+/** Guarda un punto en la cola y pide que se vacíe. Nunca lanza. */
+async function guardarPunto(cuerpo, generacion) {
+    try {
+        await encolar({ ruta: 'ubicacion', cuerpo }, generacion);
+        pedirVaciado?.();
+    } catch (fallo) {
+        // El almacén puede rechazar la escritura (cuota llena). Un punto
+        // del rastro no vale una promesa rechazada sin dueño dentro del
+        // oyente del GPS: eso se lleva por delante el `alReportar()` que
+        // viene después, que es lo que mantiene viva la cabecera.
+        console.error(fallo);
     }
 }
 
@@ -552,14 +582,23 @@
 }
 
 /**
- * Cuánto esperar antes de reintentar lo que quedó pendiente.
+ * Cuánto esperar antes de reintentar lo que quedó pendiente cuando el servidor
+ * NO dijo cuánto (sin señal, 5xx, 426).
  *
- * Un minuto, que es la ventana del límite del servidor: volver antes solo
- * gasta batería para que le contesten el mismo 429.
+ * Un minuto, que es la ventana del límite del servidor. Cuando sí lo dijo -un
+ * 429 trae `Retry-After`- se espera eso (`esperaDelServidorMs()`).
  */
 const ESPERA_ENTRE_REINTENTOS = 60_000;
 
 /**
+ * Cuánto se deja juntar el rastro antes de vaciarlo.
+ *
+ * Los puntos atrasados llegan en ráfaga; un segundo alcanza para que entren a
+ * la cola y salgan juntos en un lote, en vez de un lote por punto.
+ */
+const ESPERA_ANTES_DE_VACIAR = 1_000;
+
+/**
  * Vacía la cola apenas vuelve la señal y cada vez que la app vuelve al frente.
  *
  * Los dos disparadores importan: se puede recuperar la red con la app en
@@ -569,9 +608,19 @@
  * de una zona sin cobertura con cientos de puntos encolados manda los primeros,
  * choca con el límite del servidor y el resto se queda ahí el turno entero: la
  * red nunca vuelve a parpadear y la app nunca se va al fondo.
+ *
+ * Además atiende a `pedirVaciado()`: el GPS lo llama cada vez que guarda un
+ * punto en la cola, para que el rastro no dependa de que la red parpadee.
  */
 export function sincronizarCuandoSePueda(alSincronizar) {
     let reintento = null;
+    let enVuelo = false;
+    let pedidoEnVuelo = false;
+
+    const programar = (espera) => {
+        clearTimeout(reintento);
+        reintento = setTimeout(intentar, espera);
+    };
 
     const intentar = async () => {
         // Un solo reintento en vuelo: los tres disparadores pueden coincidir
@@ -579,7 +628,22 @@
         clearTimeout(reintento);
         reintento = null;
 
-        const resultado = await vaciarCola();
+        // Un segundo disparador con un vaciado ya en vuelo se suma al mismo
+        // (`vaciarCola()` devuelve el que hay): no borra lo que el GPS pidió
+        // mientras tanto.
+        if (! enVuelo) {
+            pedidoEnVuelo = false;
+        }
+
+        enVuelo = true;
+
+        let resultado;
+
+        try {
+            resultado = await vaciarCola();
+        } finally {
+            enVuelo = false;
+        }
 
         // `sesionRevocada` avisa aunque no se haya enviado ni descartado nada:
         // es el 401 de la primera acción, y quien escucha cierra la sesión y se
@@ -592,8 +656,32 @@
         // Sin acceso no se reprograma nada: el token ya no existe y el reintento
         // sólo gastaría batería contra un 401. La cola, además, ya la borró
         // `salir()`.
-        if (resultado.pendientes > 0 && ! resultado.sesionRevocada) {
-            reintento = setTimeout(intentar, ESPERA_ENTRE_REINTENTOS);
+        if (resultado.sesionRevocada || reintento !== null) {
+            return;
+        }
+
+        if (resultado.pendientes > 0) {
+            // Lo que pidió el servidor, si lo pidió; si no, el minuto de siempre.
+            const espera = esperaDelServidorMs();
+
+            programar(espera > 0 ? espera : ESPERA_ENTRE_REINTENTOS);
+        } else if (pedidoEnVuelo) {
+            // El GPS guardó un punto justo cuando el vaciado terminaba de leer.
+            programar(ESPERA_ANTES_DE_VACIAR);
+        }
+    };
+
+    pedirVaciado = () => {
+        if (enVuelo) {
+            pedidoEnVuelo = true;
+
+            return;
+        }
+
+        // Con un reintento ya programado no se adelanta nada: es la espera que
+        // pidió el servidor (o el minuto sin señal) y hay que respetarla.
+        if (reintento === null) {
+            programar(Math.max(ESPERA_ANTES_DE_VACIAR, esperaDelServidorMs('rastro')));
         }
     };
 
```

- `terreno-nativo.d.ts` NO cambia: no se exporta nada nuevo. `turno.ts` no importa nada nuevo de `terreno-nativo.js` (varias suites lo reemplazan con un doble de lista cerrada).

**`resources/app-terreno/terreno-nativo-gps.test.ts`** — única edición permitida. Con rastro en la cola el GPS ya no manda directo, así que un caso que deja un punto encolado contaminaría al siguiente. Se agrega el vaciado de la cola al `beforeEach` (el archivo ya importa `olvidarCola`); ninguna afirmación cambia:

```diff
--- a/resources/app-terreno/terreno-nativo-gps.test.ts
+++ b/resources/app-terreno/terreno-nativo-gps.test.ts
@@ -82,6 +82,10 @@
     await detenerGpsDeFondo();
     nativo.retirados = [];
 
+    // Cada caso parte sin rastro pendiente: con puntos en la cola el GPS ya no
+    // manda directo (rastro-sin-bloquear-cierre) y un caso contaminaría al siguiente.
+    await olvidarCola();
+
     await guardarServidor('https://seguridad.municipalidadgraneros.cl');
     await guardarToken('token');
 });
```

### Paso 3 — verificación (cada comando debe terminar en `exit=0`)

```bash
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 4 'npx vitest run resources/app-terreno/terreno-nativo-rafaga.test.ts'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 4 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 4 'npx tsc --noEmit'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 4 'test "$(git diff b655c70c -- resources/app-terreno/terreno-nativo-gps.test.ts | grep -c -E "^[-+][^-+]")" -le 5 && test "$(git diff b655c70c -- resources/app-terreno/terreno-nativo-gps.test.ts | grep -c -E "^-[^-]")" = 0'
```

### Paso 4 — commit

```bash
git add -- resources/app-terreno/terreno-nativo-rafaga.test.ts
git commit --only -m "fix(app-terreno): la ráfaga del GPS va a la cola y el reintento respeta Retry-After

Al volver de una zona sin cobertura cada posición atrasada salía directa y
en paralelo: 468 peticiones en 8 segundos. Ahora viaja un solo punto
directo a la vez; con rastro pendiente o un 429 vigente el punto se encola
y sale por lotes, y el reintento espera lo que pidió el servidor." -- resources/app-terreno/terreno-nativo-rafaga.test.ts resources/app-terreno/terreno-nativo.js resources/app-terreno/terreno-nativo-gps.test.ts
```

### Criterios de aceptación

- 400 posiciones entregadas de golpe producen como mucho 6 peticiones (una directa y los lotes) y llegan las 400, sin repetir ninguna.
- Con rastro en la cola o con un 429 vigente del rastro, un punto nuevo se encola sin pedir nada.
- Tras un 429 con `Retry-After: 7` el reintento ocurre a los 7 s; sin la cabecera, a los 60 s; sin señal, un intento por minuto.
- `sincronizarCuandoSePueda()` conserva sus tres disparadores y sigue sin reprogramarse con la sesión revocada (`terreno-nativo-sincronizacion.test.ts` en verde sin tocarlo).

## Tarea 5: cerrar el turno y atender un incidente no esperan al rastro; el 429 se reintenta solo y se dice en español

### Archivos

- `resources/app-terreno/turno-cierre-con-rastro.test.ts` (nuevo)
- `resources/app-terreno/turno.ts`
- `resources/app-terreno/cola.ts`
- `resources/app-terreno/mensajes-de-error.js`
- `resources/app-terreno/mensajes-de-error.d.ts`

### Paso 1 — el test, completo, ANTES del código

Crear `resources/app-terreno/turno-cierre-con-rastro.test.ts` con este contenido exacto:

```ts
/**
 * @vitest-environment node
 *
 * EL RASTRO PENDIENTE NO IMPIDE CERRAR EL TURNO NI ATENDER UN INCIDENTE.
 *
 * Producción, 17-nov-2026: con 227 puntos del recorrido en la cola, «Cerrar
 * turno» falló una y otra vez con «Too Many Attempts.» -en inglés, crudo-
 * porque `cerrarTurno()` vaciaba primero la cola, un punto por petición, y el
 * cierre llegaba cuando el servidor ya había cortado. Y cualquier acción nueva
 * se ponía DETRÁS de esos 227 puntos.
 *
 * Se mide contra `turno.ts`, `cola.ts`, `api.js` y `mensajes-de-error.js` de
 * verdad; lo único falso es `fetch`.
 */
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';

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

function ventanaNueva(): void {
    (globalThis as Record<string, unknown>).window = {
        localStorage: new AlmacenDePrueba(),
        addEventListener(): void {},
        removeEventListener(): void {},
    };
}

ventanaNueva();

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { encolar, guardarServidor, guardarToken, leerCola, olvidarCola, olvidarEsperas, token } = await import('./api.js');
const { contarAccionesPendientes, contarPendientes } = await import('./cola.js');
const { CENTRAL_OCUPADA, mensajeDeError, mensajeDeEsperaDeLaCentral } = await import('./mensajes-de-error.js');
const { accionesDelTurno, escribir, leerEstado, restablecerParaPruebas } = await import('./turno.js');

interface Pedido {
    ruta: string;
    cuerpo: string | null;
}

type Contestacion = number | { estado: number; retryAfter?: string };

function servidorFalso(responder: (ruta: string, numero: number) => Contestacion = () => 200): Pedido[] {
    const pedidos: Pedido[] = [];

    (globalThis as Record<string, unknown>).fetch = async (url: string, opciones: RequestInit = {}) => {
        const ruta = String(url).replace(/^.*\/api\/patrullero\//, '');

        pedidos.push({ ruta, cuerpo: (opciones.body as string | undefined) ?? null });

        const contestacion = responder(ruta, pedidos.length);
        const estado = typeof contestacion === 'number' ? contestacion : contestacion.estado;
        const retryAfter = typeof contestacion === 'number' ? undefined : contestacion.retryAfter;

        return {
            ok: estado < 400,
            status: estado,
            headers: { get: (nombre: string) => (nombre.toLowerCase() === 'retry-after' ? (retryAfter ?? null) : null) },
            // El 429 habla como Laravel: en inglés. Es lo que NO puede llegar a la pantalla.
            json: async () => (estado < 400 ? { patrulla: null } : { message: estado === 429 ? 'Too Many Attempts.' : `Error ${estado}` }),
        };
    };

    return pedidos;
}

const rutasDe = (pedidos: Pedido[]): string[] => pedidos.map((pedido) => pedido.ruta);

async function encolarPuntos(cuantos: number): Promise<void> {
    for (let n = 0; n < cuantos; n++) {
        await encolar({
            ruta: 'ubicacion',
            cuerpo: JSON.stringify({ latitud: -34.06 - n / 100000, longitud: -70.72, capturado_en: new Date(1_800_000_000_000 + n * 1000).toISOString() }),
        });
    }
}

/** Ninguna palabra del 429 de Laravel puede verse en pantalla. */
function sinIngles(texto: string): void {
    expect(texto).not.toMatch(/too many|attempts|requests/i);
}

beforeEach(async () => {
    ventanaNueva();
    restablecerParaPruebas();

    await olvidarCola();
    olvidarEsperas();

    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await guardarToken('token-del-turno');
});

afterEach(() => {
    vi.useRealTimers();
});

describe('cerrar el turno con el recorrido pendiente', () => {
    /*
     * El servidor de este caso es el PEOR posible: un solo cupo de 120
     * peticiones para todo, como el de producción el día del incidente. Con 150
     * puntos en la cola, la app vieja gastaba las 120 en el rastro y el cierre
     * recibía 429.
     */
    it('con 150 puntos en la cola y un servidor que corta a las 120 peticiones, cierra', async () => {
        await encolarPuntos(150);

        const pedidos = servidorFalso((_ruta, numero) => (numero > 120 ? { estado: 429, retryAfter: '45' } : 200));

        escribir({ pantalla: 'turno', odometroFinal: '124580' });

        await accionesDelTurno.cerrarTurno();

        const cierre = pedidos.findIndex((pedido) => pedido.ruta === 'turno/cerrar');

        expect(cierre, `no se pidió el cierre (se pidió: ${rutasDe(pedidos).join(', ')})`).toBeGreaterThanOrEqual(0);
        expect(pedidos.length).toBeLessThanOrEqual(5);
        // El recorrido salió ANTES del cierre, por lotes: cerrado el turno el servidor ya no lo acepta.
        expect(rutasDe(pedidos.slice(0, cierre))).toEqual(['ubicacion/lote', 'ubicacion/lote']);
        expect(leerEstado().pantalla).toBe('ingreso');
        expect(leerEstado().aviso).toBe('Turno cerrado. Se cerró la sesión de este teléfono.');
        expect(await token()).toBeNull();
    });

    it('con una acción y cientos de puntos pendientes, la acción y el recorrido salen antes del cierre, en ese orden', async () => {
        await encolarPuntos(150);
        await encolar({ ruta: 'incidentes/1/resolver', cuerpo: '{"nota":"sin novedad"}' });

        const pedidos = servidorFalso();

        escribir({ pantalla: 'turno', odometroFinal: '124580' });

        await accionesDelTurno.cerrarTurno();

        expect(rutasDe(pedidos)).toEqual(['incidentes/1/resolver', 'ubicacion/lote', 'ubicacion/lote', 'turno/cerrar']);
        expect(leerEstado().pantalla).toBe('ingreso');
    });

    it('si el servidor corta el RASTRO, el turno se cierra igual: el cierre no espera al recorrido', async () => {
        await encolarPuntos(150);

        const pedidos = servidorFalso((ruta) => (ruta.startsWith('ubicacion') ? { estado: 429, retryAfter: '50' } : 200));

        escribir({ pantalla: 'turno', odometroFinal: '124580' });

        await accionesDelTurno.cerrarTurno();

        expect(rutasDe(pedidos)).toEqual(['ubicacion/lote', 'turno/cerrar']);
        expect(leerEstado().pantalla).toBe('ingreso');
    });
});

describe('un 429 en el cierre se reintenta solo y se dice en español', () => {
    it('espera el Retry-After, lo avisa con los segundos y cierra al reintentar', async () => {
        vi.useFakeTimers();

        let cierres = 0;
        const pedidos = servidorFalso((ruta) => {
            if (ruta !== 'turno/cerrar') {
                return 200;
            }

            cierres++;

            return cierres === 1 ? { estado: 429, retryAfter: '7' } : 200;
        });

        escribir({ pantalla: 'turno', odometroFinal: '124580' });

        const cerrando = accionesDelTurno.cerrarTurno();

        await vi.advanceTimersByTimeAsync(1_000);

        expect(leerEstado().aviso).toBe('La central está recibiendo tu recorrido pendiente. Reintentando en 7 s.');
        expect(leerEstado().avisoUrgente).toBe(false);
        expect(leerEstado().ocupado).toBe(true);
        expect(cierres).toBe(1);

        await vi.advanceTimersByTimeAsync(5_800);

        // Todavía no pasaron los 7 s: no insiste antes de tiempo.
        expect(cierres).toBe(1);

        await vi.advanceTimersByTimeAsync(400);
        await cerrando;

        expect(cierres).toBe(2);
        expect(rutasDe(pedidos).filter((ruta) => ruta === 'turno/cerrar')).toHaveLength(2);
        expect(leerEstado().pantalla).toBe('ingreso');
        expect(leerEstado().aviso).toBe('Turno cerrado. Se cerró la sesión de este teléfono.');
    });

    it('si el 429 persiste, deja de insistir, lo dice en español y el turno sigue abierto', async () => {
        vi.useFakeTimers();

        const pedidos = servidorFalso((ruta) => (ruta === 'turno/cerrar' ? { estado: 429, retryAfter: '5' } : 200));

        escribir({ pantalla: 'turno', odometroFinal: '124580' });

        const cerrando = accionesDelTurno.cerrarTurno();

        await vi.advanceTimersByTimeAsync(60_000);
        await cerrando;

        // El intento y sus dos reintentos, no más.
        expect(rutasDe(pedidos).filter((ruta) => ruta === 'turno/cerrar')).toHaveLength(3);
        expect(leerEstado().aviso).toBe(CENTRAL_OCUPADA);
        sinIngles(leerEstado().aviso);
        expect(leerEstado().avisoUrgente).toBe(true);
        expect(leerEstado().ocupado).toBe(false);
        expect(leerEstado().pantalla).toBe('turno');
        expect(leerEstado().odometroFinal).toBe('124580');
        expect(await token()).toBe('token-del-turno');
    });

    it('un 429 sin Retry-After espera como mucho un minuto por reintento', async () => {
        vi.useFakeTimers();

        let cierres = 0;

        servidorFalso((ruta) => {
            if (ruta !== 'turno/cerrar') {
                return 200;
            }

            cierres++;

            return cierres === 1 ? 429 : 200;
        });

        escribir({ pantalla: 'turno', odometroFinal: '124580' });

        const cerrando = accionesDelTurno.cerrarTurno();

        await vi.advanceTimersByTimeAsync(1_000);

        expect(leerEstado().aviso).toBe('La central está recibiendo tu recorrido pendiente. Reintentando en 60 s.');

        await vi.advanceTimersByTimeAsync(60_000);
        await cerrando;

        expect(cierres).toBe(2);
        expect(leerEstado().pantalla).toBe('ingreso');
    });

    it('un 422 del cierre NO se reintenta: sale el mensaje del servidor, como siempre', async () => {
        const pedidos = servidorFalso((ruta) => (ruta === 'turno/cerrar' ? 422 : 200));

        escribir({ pantalla: 'turno', odometroFinal: '' });

        await accionesDelTurno.cerrarTurno();

        expect(rutasDe(pedidos).filter((ruta) => ruta === 'turno/cerrar')).toHaveLength(1);
        expect(leerEstado().aviso).toBe('Error 422');
    });
});

describe('el 429 nunca llega a la pantalla en inglés', () => {
    const demasiadas = (): Error & { estado?: number } => Object.assign(new Error('Too Many Attempts.'), { estado: 429 });

    it('en una acción que no se encola dice que la central está ocupada', () => {
        for (const contexto of ['no-encolable', 'simple', 'lectura'] as const) {
            expect(mensajeDeError(demasiadas(), contexto), contexto).toBe(CENTRAL_OCUPADA);
        }

        expect(CENTRAL_OCUPADA).toBe('La central está recibiendo tu recorrido pendiente. Espera unos segundos y vuelve a intentarlo.');
    });

    it('en una acción que queda en la cola sigue diciendo que quedó guardada', () => {
        expect(mensajeDeError(demasiadas(), 'encolable')).toBe('Guardado: se reintenta solo en unos momentos.');
    });

    it('ni con otro texto del servidor ni sin `estado` se cuela el inglés', () => {
        for (const texto of ['Too Many Attempts.', 'Too Many Requests', 'too many attempts']) {
            for (const contexto of ['no-encolable', 'simple', 'lectura', 'encolable'] as const) {
                sinIngles(mensajeDeError(Object.assign(new Error(texto), { estado: 429 }), contexto));
                sinIngles(mensajeDeError(new Error(texto), contexto));
            }
        }
    });

    it('el aviso del reintento lleva los segundos, redondeados y nunca menos de uno', () => {
        expect(mensajeDeEsperaDeLaCentral(7)).toBe('La central está recibiendo tu recorrido pendiente. Reintentando en 7 s.');
        expect(mensajeDeEsperaDeLaCentral(6.6)).toBe('La central está recibiendo tu recorrido pendiente. Reintentando en 7 s.');
        expect(mensajeDeEsperaDeLaCentral(0)).toBe('La central está recibiendo tu recorrido pendiente. Reintentando en 1 s.');
        expect(mensajeDeEsperaDeLaCentral(Number.NaN)).toBe('La central está recibiendo tu recorrido pendiente. Reintentando en 60 s.');
    });
});

describe('una acción nueva no hace cola detrás del recorrido', () => {
    it('el rastro pendiente no cuenta como acción pendiente', async () => {
        await encolarPuntos(5);

        expect(await contarPendientes()).toBe(5);
        expect(await contarAccionesPendientes()).toBe(0);

        await encolar({ ruta: 'incidentes/7/en-sitio', cuerpo: '{}' });

        expect(await contarPendientes()).toBe(6);
        expect(await contarAccionesPendientes()).toBe(1);
    });

    it('con 150 puntos esperando y el rastro cortado, la acción sale DIRECTA y no se encola', async () => {
        await encolarPuntos(150);

        const pedidos = servidorFalso((ruta) => (ruta.startsWith('ubicacion') ? { estado: 429, retryAfter: '50' } : 200));

        accionesDelTurno.escribirCampo({ incidente: { id: 7 } as never, pantalla: 'turno' });

        const resultado = await accionesDelTurno.accionDelIncidente('incidentes/7/en-sitio', '{}');

        expect(resultado).toBe('enviada');
        expect(rutasDe(pedidos)[0]).toBe('incidentes/7/en-sitio');
        expect(rutasDe(pedidos)).not.toContain('ubicacion');
        expect((await leerCola()).every((accion) => accion.ruta === 'ubicacion')).toBe(true);
        expect(await leerCola()).toHaveLength(150);
    });

    it('con una ACCIÓN esperando, la nueva sí se pone detrás: el orden entre acciones no cambia', async () => {
        await encolarPuntos(3);
        await encolar({ ruta: 'incidentes/7/en-sitio', cuerpo: '{}' });

        const pedidos = servidorFalso();

        accionesDelTurno.escribirCampo({ incidente: { id: 7 } as never, pantalla: 'turno' });

        await accionesDelTurno.accionDelIncidente('incidentes/7/resolver', '{"nota":"sin novedad"}');

        expect(rutasDe(pedidos).filter((ruta) => ruta.startsWith('incidentes/'))).toEqual(['incidentes/7/en-sitio', 'incidentes/7/resolver']);
    });
});
```

Registrar el rojo. Tiene que FALLAR en ocho casos: los tres del reintento del 429, los tres del texto en español que dependen de `CENTRAL_OCUPADA` y `mensajeDeEsperaDeLaCentral`, y los dos de `contarAccionesPendientes`. Los tres casos de «cerrar el turno con el recorrido pendiente» ya pasan desde la Tarea 3 (el vaciado por lotes): quedan como candado de punta a punta.

```bash
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 5 --rojo 'npx vitest run resources/app-terreno/turno-cierre-con-rastro.test.ts'
```

### Paso 2 — el código

**`resources/app-terreno/mensajes-de-error.js`**:

```diff
--- a/resources/app-terreno/mensajes-de-error.js
+++ b/resources/app-terreno/mensajes-de-error.js
@@ -176,6 +176,29 @@
 const SERVIDOR_PIDE_ESPERAR = 'Guardado: se reintenta solo en unos momentos.';
 
 /**
+ * Cuando el servidor pidió esperar (429) y la acción NO quedó en la cola.
+ *
+ * EL CASO QUE MOTIVA ESTO (producción, 17-nov-2026): «Cerrar turno» recibía 429
+ * mientras la app soltaba el recorrido atrasado y la pantalla mostraba «Too
+ * Many Attempts.», el texto crudo de Laravel, que `pareceIngles()` no
+ * reconocía. Un 429 SIEMPRE sale con esta frase, diga lo que diga el servidor.
+ */
+export const CENTRAL_OCUPADA =
+    'La central está recibiendo tu recorrido pendiente. Espera unos segundos y vuelve a intentarlo.';
+
+/**
+ * Lo que se lee mientras la app reintenta SOLA una acción que recibió 429.
+ *
+ * @param {number} segundos Lo que pidió esperar el servidor (`Retry-After`).
+ * @returns {string}
+ */
+export function mensajeDeEsperaDeLaCentral(segundos) {
+    const espera = Number.isFinite(segundos) ? Math.max(1, Math.round(segundos)) : 60;
+
+    return `La central está recibiendo tu recorrido pendiente. Reintentando en ${espera} s.`;
+}
+
+/**
  * Los textos del sistema -plugins de Capacitor, WebView- que se conocen, en
  * español. Defecto del tutorial (2026-09-29): «Notifications not enabled on
  * this device» llegaba tal cual a la pantalla porque no trae código de estado
@@ -199,7 +222,7 @@
  */
 function pareceIngles(texto) {
     return /^[\x00-\x7F]*$/.test(texto)
-        && /\b(the|not|failed|unable|cannot|could|denied|invalid|enabled|available|device|request|is|was|to)\b/i.test(texto);
+        && /\b(the|not|failed|unable|cannot|could|denied|invalid|enabled|available|device|request|requests|is|was|to|too|many|attempts)\b/i.test(texto);
 }
 
 /**
@@ -220,6 +243,12 @@
         return SERVIDOR_PIDE_ESPERAR;
     }
 
+    // Un 429 nunca muestra el texto del servidor: es «Too Many Attempts.» en
+    // inglés, o una frase pensada para otra pantalla.
+    if (error?.estado === 429) {
+        return CENTRAL_OCUPADA;
+    }
+
     // El servidor manda su propio texto en español -«Falta completar el paso
     // 2 antes de cerrar», «La sesión venció: vuelve a ingresar»-: es más
     // preciso que cualquier frase genérica que se pueda escribir acá, así
```

**`resources/app-terreno/mensajes-de-error.d.ts`**:

```diff
--- a/resources/app-terreno/mensajes-de-error.d.ts
+++ b/resources/app-terreno/mensajes-de-error.d.ts
@@ -27,4 +27,10 @@
 /** El aviso en la forma que corresponde a la conexión del chip; uno que no es de red sale tal cual. */
 export declare function avisoDeRedSegunConexion(mensaje: string, clave: 'en-linea' | 'sin-senal' | 'sin-central'): string;
 
+/** La frase fija de un 429 en una acción que no queda en la cola. Nunca el texto del servidor. */
+export declare const CENTRAL_OCUPADA: string;
+
+/** «La central está recibiendo tu recorrido pendiente. Reintentando en N s.» */
+export declare function mensajeDeEsperaDeLaCentral(segundos: number): string;
+
 export declare function mensajeDeError(error: unknown, contexto?: ContextoDeError): string;
```

**`resources/app-terreno/cola.ts`**:

```diff
--- a/resources/app-terreno/cola.ts
+++ b/resources/app-terreno/cola.ts
@@ -37,6 +37,19 @@
     return (await leerCola()).length;
 }
 
+/**
+ * Cuántas ACCIONES de la patrulla esperan, sin contar el rastro del GPS.
+ *
+ * Es lo que decide si una acción nueva tiene que ponerse detrás de la cola: el
+ * orden importa entre acciones (el servidor rechaza «resuelto» antes que «en
+ * sitio»), pero el rastro no pertenece a esa máquina de estado. Con cientos de
+ * puntos pendientes, contar el rastro mandaba «Aceptar» y «En sitio» a esperar
+ * detrás de un recorrido viejo.
+ */
+export async function contarAccionesPendientes(): Promise<number> {
+    return (await leerCola()).filter((accion) => accion.ruta !== 'ubicacion').length;
+}
+
 /** Lo encolado, para poder mirarlo sin tocar el almacén a mano. */
 export async function pendientes(): Promise<AccionEnCola[]> {
     return leerCola();
```

**`resources/app-terreno/turno.ts`**:

```diff
--- a/resources/app-terreno/turno.ts
+++ b/resources/app-terreno/turno.ts
@@ -43,7 +43,7 @@
 } from './api.js';
 import { arrancarGpsDelTurno, marcarGpsDetenido } from './arranque-nativo.js';
 import { distanciaEntreM, type Punto } from './distancia.js';
-import { contarPendientes, olvidarTodo, pendientes as loQueEsperaSenal, sincronizar, yaEstaEncolada } from './cola.js';
+import { contarAccionesPendientes, olvidarTodo, pendientes as loQueEsperaSenal, sincronizar, yaEstaEncolada } from './cola.js';
 import { encolarTramo, leerColaDeAudio, olvidarColaDeAudio, sincronizarAudio } from './cola-audio.js';
 import type { ResultadoDeAudio } from './cola-audio.js';
 import { decidirCustodia, guardarCustodia, huellaDeUsuario, olvidarCustodia, VENTANA_DE_CUSTODIA_MS } from './custodia-de-audio.js';
@@ -68,6 +68,7 @@
     avisoDeSesionRevocada,
     EMERGENCIA_NO_LLEGO,
     mensajeDeError,
+    mensajeDeEsperaDeLaCentral,
     NO_SE_PUDO_GUARDAR,
     QUEDA_GUARDADO,
 } from './mensajes-de-error.js';
@@ -1395,6 +1396,43 @@
     return generacion !== generacionDeSesion();
 }
 
+/** Cuántas veces se reintenta sola una acción en vivo que recibió 429. */
+const REINTENTOS_TRAS_UN_429 = 2;
+
+/** Ninguna espera de un reintento automático dura más que esto, diga lo que diga el servidor. */
+const ESPERA_MAXIMA_DE_UN_REINTENTO_S = 60;
+
+/**
+ * `pedir()` para una acción EN VIVO que no se encola (el cierre de turno): si
+ * el servidor contesta 429, espera lo que pidió (`Retry-After`) y reintenta
+ * sola, diciéndolo en pantalla. Cualquier otro error, y el 429 que persiste
+ * tras `REINTENTOS_TRAS_UN_429` reintentos, se propaga tal cual.
+ *
+ * No reintenta nada más: un 422 o un fallo de red los decide quien llama.
+ */
+async function pedirEsperandoALaCentral(ruta: string, opciones: RequestInit, generacion: number): Promise<unknown> {
+    for (let intento = 0; ; intento++) {
+        try {
+            return await pedir(ruta, opciones);
+        } catch (error) {
+            if (estadoDelError(error) !== 429 || intento >= REINTENTOS_TRAS_UN_429 || salioDesde(generacion)) {
+                throw error;
+            }
+
+            const pedidos = (error as { reintentarEnS?: number }).reintentarEnS ?? ESPERA_MAXIMA_DE_UN_REINTENTO_S;
+            const segundos = Math.min(Math.max(1, pedidos), ESPERA_MAXIMA_DE_UN_REINTENTO_S);
+
+            escribir({ aviso: mensajeDeEsperaDeLaCentral(segundos), avisoUrgente: false });
+
+            await new Promise((resolver) => setTimeout(resolver, segundos * 1000));
+
+            if (salioDesde(generacion)) {
+                throw error;
+            }
+        }
+    }
+}
+
 /** El código HTTP que `pedir()` colgó del error, o `undefined` si no llegó a destino. */
 function estadoDelError(error: unknown): number | undefined {
     return (error as { estado?: number } | null)?.estado;
@@ -1427,7 +1465,7 @@
     cuerpo: string | null,
     generacion: number,
 ): Promise<ResultadoDeAccion | null> {
-    if ((await contarPendientes()) === 0) {
+    if ((await contarAccionesPendientes()) === 0) {
         return null;
     }
 
@@ -1454,7 +1492,7 @@
         console.error(error);
     }
 
-    if ((await contarPendientes()) === 0) {
+    if ((await contarAccionesPendientes()) === 0) {
         return null;
     }
 
@@ -3495,15 +3533,21 @@
                 return;
             }
 
-            await pedir('turno/cerrar', {
-                method: 'POST',
-                body: JSON.stringify({
-                    odometro_final: estado.odometroFinal === '' ? null : Number(estado.odometroFinal),
-                    foto: estado.fotoOdometro,
-                    latitud: posicion?.lat ?? null,
-                    longitud: posicion?.lng ?? null,
-                }),
-            });
+            // Con su propio reintento ante un 429: el cierre no se encola, así
+            // que si la central pide esperar se espera acá y se vuelve a mandar.
+            await pedirEsperandoALaCentral(
+                'turno/cerrar',
+                {
+                    method: 'POST',
+                    body: JSON.stringify({
+                        odometro_final: estado.odometroFinal === '' ? null : Number(estado.odometroFinal),
+                        foto: estado.fotoOdometro,
+                        latitud: posicion?.lat ?? null,
+                        longitud: posicion?.lng ?? null,
+                    }),
+                },
+                generacion,
+            );
 
             // `salir()` ya corrió por otra puerta: no se repite ni se le dice
             // «Turno cerrado» a quien ya tiene el teléfono.
```

- `cerrarTurno()` conserva su orden: `sincronizar()` (que desde la Tarea 3 manda acciones y después rastro por lotes), después el cierre, después `salir()`. Que el rastro no salga NO frena el cierre.
- No se agrega ningún campo a `estadoInicial` (si se agregara habría que ensuciarlo en `turno-usado.fixture.ts` y limpiarlo en `salir()`; no hace falta).
- `turno.ts` deja de importar `contarPendientes`; `cola.ts` lo sigue exportando (lo usan `cola.test.ts` y la cabecera).

### Paso 3 — verificación (cada comando debe terminar en `exit=0`)

```bash
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 5 'npx vitest run resources/app-terreno/turno-cierre-con-rastro.test.ts'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 5 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 5 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 5 'npx tsc --noEmit'
```

### Paso 4 — commit

```bash
git add -- resources/app-terreno/turno-cierre-con-rastro.test.ts
git commit --only -m "fix(app-terreno): el cierre de turno y las acciones no esperan al rastro

Una acción nueva se ponía detrás de cientos de puntos del GPS y el cierre
mostraba el 429 crudo, en inglés. Ahora el rastro pendiente no cuenta como
acción en espera, el cierre se reintenta solo tras el Retry-After y todo
429 que llega a pantalla sale con una frase fija en español." -- resources/app-terreno/turno-cierre-con-rastro.test.ts resources/app-terreno/turno.ts resources/app-terreno/cola.ts resources/app-terreno/mensajes-de-error.js resources/app-terreno/mensajes-de-error.d.ts
```

### Criterios de aceptación

- Con 150 puntos en la cola y un servidor que corta a las 120 peticiones, `cerrarTurno()` cierra con 5 peticiones o menos, y el rastro sale antes del cierre.
- Si el servidor corta sólo el rastro, el turno se cierra igual.
- Un 429 en `turno/cerrar` se reintenta solo tras el `Retry-After` (hasta dos reintentos, 60 s como mucho cada uno) mostrando «La central está recibiendo tu recorrido pendiente. Reintentando en N s.»; si persiste, sale `CENTRAL_OCUPADA`, el turno sigue abierto y el candado `ocupado` se suelta.
- Un 422 del cierre no se reintenta.
- Ningún 429 muestra «Too Many Attempts.» ni otro texto en inglés, en ningún contexto de `mensajeDeError()`.
- Con sólo rastro en la cola, una acción del incidente sale directa; con una acción en la cola, la nueva sigue poniéndose detrás.

## Tarea 6: el rótulo de la cola distingue «sin señal» de «enviando recorrido pendiente», y el CHANGELOG

### Archivos

- `resources/app-terreno/ui/ColaPendiente.test.tsx` (se amplía)
- `resources/app-terreno/ui/PantallaDeTurno.test.tsx` (se amplía)
- `resources/app-terreno/ui/ColaPendiente.tsx`
- `resources/app-terreno/ui/PantallaDeTurno.tsx`
- `CHANGELOG.md`

### Paso 1 — los tests, ANTES del código

**`resources/app-terreno/ui/ColaPendiente.test.tsx`** — los cinco casos existentes NO se tocan. Cambia el import y se agregan seis casos al final del `describe`:

```diff
--- a/resources/app-terreno/ui/ColaPendiente.test.tsx
+++ b/resources/app-terreno/ui/ColaPendiente.test.tsx
@@ -1,6 +1,6 @@
 import { cleanup, render, screen } from '@testing-library/react';
 import { afterEach, describe, expect, it } from 'vitest';
-import { ColaPendiente } from './ColaPendiente';
+import { ColaPendiente, textosDeLaCola } from './ColaPendiente';
 
 afterEach(cleanup);
 
@@ -40,4 +40,54 @@
 
         expect(container.querySelector('[role="status"]')?.textContent).toContain('2 acciones esperando señal');
     });
+
+    /*
+     * Producción, 17-nov-2026: una patrulla EN LÍNEA leyó «227 acciones
+     * esperando señal — se envían solas cuando vuelva la señal» mientras la app
+     * enviaba su recorrido atrasado. Con señal, lo pendiente no espera señal.
+     */
+    it('con señal y sólo recorrido pendiente dice que lo está enviando, no que espera señal', () => {
+        const { container } = render(<ColaPendiente pendientes={227} conSenal soloRecorrido />);
+
+        expect(screen.getByText('Enviando recorrido pendiente')).toBeTruthy();
+        expect(screen.getByText('Quedan 227 puntos por enviar. Se envían solos: puedes seguir trabajando.')).toBeTruthy();
+        expect(container.textContent).not.toContain('esperando señal');
+        expect(container.textContent).not.toContain('cuando vuelva la señal');
+        expect(container.querySelector('[data-testid="pendientes"]')?.textContent).toBe('227');
+        expect(container.querySelector('[role="status"]')?.textContent).toContain('Enviando recorrido pendiente');
+    });
+
+    it('con señal y un solo punto lo dice en singular', () => {
+        render(<ColaPendiente pendientes={1} conSenal soloRecorrido />);
+
+        expect(screen.getByText('Queda 1 punto por enviar. Se envía solo: puedes seguir trabajando.')).toBeTruthy();
+    });
+
+    it('con señal y acciones de la patrulla pendientes dice que se están enviando', () => {
+        const { container } = render(<ColaPendiente pendientes={3} conSenal />);
+
+        expect(screen.getByText('Enviando 3 acciones pendientes')).toBeTruthy();
+        expect(screen.getByText('Se envían solas a la central: no necesitas repetirlas.')).toBeTruthy();
+        expect(container.textContent).not.toContain('esperando señal');
+    });
+
+    it('con señal y una sola acción lo dice en singular', () => {
+        render(<ColaPendiente pendientes={1} conSenal />);
+
+        expect(screen.getByText('Enviando 1 acción pendiente')).toBeTruthy();
+    });
+
+    it('sin señal sigue diciendo que espera señal, aunque sólo quede recorrido', () => {
+        render(<ColaPendiente pendientes={227} conSenal={false} soloRecorrido />);
+
+        expect(screen.getByText('227 acciones esperando señal')).toBeTruthy();
+        expect(screen.getByText('Se envían solas cuando vuelva la señal.')).toBeTruthy();
+    });
+
+    it('los textos salen de una sola función, y sin pendientes no importa la señal', () => {
+        expect(textosDeLaCola(0, true, true)).toEqual({ titulo: 'Todo enviado', detalle: 'No queda nada en cola.' });
+        expect(textosDeLaCola(0, false, false)).toEqual({ titulo: 'Todo enviado', detalle: 'No queda nada en cola.' });
+        expect(textosDeLaCola(2, true, true).titulo).toBe('Enviando recorrido pendiente');
+        expect(textosDeLaCola(2, false, true).titulo).toBe('2 acciones esperando señal');
+    });
 });
```

**`resources/app-terreno/ui/PantallaDeTurno.test.tsx`** — no se toca nada de lo que hay. Se agrega AL FINAL del archivo este bloque (usa el `pintar()` que el archivo ya define):

```tsx
/*
 * El rótulo de la cola distingue «sin señal» de «enviando recorrido pendiente»
 * (producción, 17-nov-2026): la pantalla le pasa a `ColaPendiente` la MISMA
 * conexión que pinta el chip y si lo pendiente es sólo rastro.
 */
describe('el rótulo de la cola según la señal', () => {
    const recorrido = Array.from({ length: 227 }, () => 'ubicacion');
    const fila = () => (document.querySelector('[data-testid="pendientes"]') as HTMLElement).closest('[role="status"]') as HTMLElement;

    it('en línea y con sólo recorrido pendiente: «Enviando recorrido pendiente»', () => {
        pintar({ pendientes: 227, rutasEncoladas: recorrido, red: true, ultimaPeticion: 'error-del-servidor' });

        expect(fila().textContent).toContain('Enviando recorrido pendiente');
        expect(fila().textContent).toContain('Quedan 227 puntos por enviar.');
        expect(fila().textContent).not.toContain('esperando señal');
    });

    it('en línea y con una acción de la patrulla entre lo pendiente: «Enviando N acciones pendientes»', () => {
        pintar({ pendientes: 3, rutasEncoladas: ['ubicacion', 'incidentes/7/en-sitio', 'ubicacion'], red: true, ultimaPeticion: 'ok' });

        expect(fila().textContent).toContain('Enviando 3 acciones pendientes');
        expect(fila().textContent).not.toContain('esperando señal');
    });

    it('sin señal: «esperando señal», como siempre', () => {
        pintar({ pendientes: 227, rutasEncoladas: recorrido, red: false, ultimaPeticion: 'fallo-de-red' });

        expect(fila().textContent).toContain('227 acciones esperando señal');
        expect(fila().textContent).toContain('Se envían solas cuando vuelva la señal.');
    });

    it('con señal pero la central sin responder: tampoco se está enviando nada', () => {
        pintar({ pendientes: 4, rutasEncoladas: ['ubicacion', 'ubicacion', 'ubicacion', 'ubicacion'], red: true, ultimaPeticion: 'fallo-de-red' });

        expect(fila().textContent).toContain('4 acciones esperando señal');
    });
});
```

Registrar el rojo (tienen que FALLAR: el componente no conoce `conSenal` ni `soloRecorrido`):

```bash
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 6 --rojo 'npx vitest run resources/app-terreno/ui/ColaPendiente.test.tsx resources/app-terreno/ui/PantallaDeTurno.test.tsx'
```

### Paso 2 — el código

**`resources/app-terreno/ui/ColaPendiente.tsx`**:

```diff
--- a/resources/app-terreno/ui/ColaPendiente.tsx
+++ b/resources/app-terreno/ui/ColaPendiente.tsx
@@ -2,14 +2,62 @@
 import { Seccion } from './Seccion';
 
 /**
- * Cuántas acciones hechas sin señal esperan para salir.
+ * Qué se dice de lo que espera en la cola, según POR QUÉ espera.
+ *
+ * Antes sólo había una frase, «N acciones esperando señal», y salía también con
+ * la señal perfecta: el 17-nov-2026 una patrulla en línea leyó «227 acciones
+ * esperando señal» mientras la app enviaba su recorrido atrasado. Sin señal se
+ * espera cobertura; con señal, lo pendiente se está enviando.
+ */
+export function textosDeLaCola(pendientes: number, conSenal: boolean, soloRecorrido: boolean): { titulo: string; detalle: string } {
+    if (pendientes === 0) {
+        return { titulo: 'Todo enviado', detalle: 'No queda nada en cola.' };
+    }
+
+    if (!conSenal) {
+        return {
+            titulo: pendientes === 1 ? '1 acción esperando señal' : `${pendientes} acciones esperando señal`,
+            detalle: 'Se envían solas cuando vuelva la señal.',
+        };
+    }
+
+    if (soloRecorrido) {
+        return {
+            titulo: 'Enviando recorrido pendiente',
+            detalle:
+                pendientes === 1
+                    ? 'Queda 1 punto por enviar. Se envía solo: puedes seguir trabajando.'
+                    : `Quedan ${pendientes} puntos por enviar. Se envían solos: puedes seguir trabajando.`,
+        };
+    }
+
+    return {
+        titulo: pendientes === 1 ? 'Enviando 1 acción pendiente' : `Enviando ${pendientes} acciones pendientes`,
+        detalle: 'Se envían solas a la central: no necesitas repetirlas.',
+    };
+}
+
+/**
+ * Cuántas acciones esperan para salir, y por qué.
  *
  * Es el número que le dice al patrullero que lo que registró NO se perdió. Va
  * en una región `status`: quien no ve la pantalla se entera de que se encoló
  * una acción y de que se enviaron las que esperaban.
+ *
+ * `conSenal` y `soloRecorrido` son opcionales y por defecto dicen «sin señal»,
+ * que es lo que este componente decía siempre.
  */
-export function ColaPendiente({ pendientes }: { pendientes: number }) {
+export function ColaPendiente({
+    pendientes,
+    conSenal = false,
+    soloRecorrido = false,
+}: {
+    pendientes: number;
+    conSenal?: boolean;
+    soloRecorrido?: boolean;
+}) {
     const alDia = pendientes === 0;
+    const { titulo, detalle } = textosDeLaCola(pendientes, conSenal, soloRecorrido);
 
     return (
         <Seccion tono={alDia ? 'normal' : 'aviso'}>
@@ -24,12 +72,8 @@
                     {pendientes}
                 </span>
                 <div className="fila-de-estado__textos">
-                    <p className="fila-de-estado__titulo">
-                        {alDia ? 'Todo enviado' : pendientes === 1 ? '1 acción esperando señal' : `${pendientes} acciones esperando señal`}
-                    </p>
-                    <p className="fila-de-estado__detalle">
-                        {alDia ? 'No queda nada en cola.' : 'Se envían solas cuando vuelva la señal.'}
-                    </p>
+                    <p className="fila-de-estado__titulo">{titulo}</p>
+                    <p className="fila-de-estado__detalle">{detalle}</p>
                 </div>
                 {alDia ? (
                     <span className="texto-ok" aria-hidden="true">
```

**`resources/app-terreno/ui/PantallaDeTurno.tsx`**:

```diff
--- a/resources/app-terreno/ui/PantallaDeTurno.tsx
+++ b/resources/app-terreno/ui/PantallaDeTurno.tsx
@@ -1,4 +1,5 @@
 import { useState } from 'react';
+import { estadoDeConexion } from '../estado-conexion.js';
 import { cursarInfraccion } from '../infraccion';
 import {
     abrirProcedimiento,
@@ -216,7 +217,16 @@
     );
     const estadoDelGps = <EstadoDelGps gps={gps} alArreglar={alArreglarGps} />;
     const estadoDeAvisos = <EstadoDeAvisos avisos={avisos} alArreglar={alArreglarAvisos} />;
-    const cola = <ColaPendiente pendientes={estado.pendientes} />;
+    // La misma conexión que pinta el chip: con señal, lo pendiente no «espera
+    // señal», se está enviando (y casi siempre es el recorrido atrasado).
+    const conSenal = estadoDeConexion({ sistemaConectado: estado.red, ultimaPeticion: estado.ultimaPeticion }).clave === 'en-linea';
+    const cola = (
+        <ColaPendiente
+            pendientes={estado.pendientes}
+            conSenal={conSenal}
+            soloRecorrido={estado.rutasEncoladas.length > 0 && estado.rutasEncoladas.every((ruta) => ruta === 'ubicacion')}
+        />
+    );
 
     // Lo que está al día se pliega en «Todo en orden» (Ola 3); lo que no, se
     // queda a la vista en su lugar de siempre. `?? null`: un store de un APK
```

- `conSenal` y `soloRecorrido` son opcionales y por defecto valen `false`: quien monta `<ColaPendiente pendientes={n} />` sigue leyendo «esperando señal».
- La señal sale de `estadoDeConexion()`, la misma función que pinta el chip: un 429 es «en línea»; sin red o con la central sin responder, no.
- No cambian clases CSS, colores ni la región `role="status"`.

**`CHANGELOG.md`** — bajo `## [Sin publicar]`, en `### Corregido`, agregar como PRIMER ítem:

```markdown
- **El recorrido del GPS ya no bloquea el cierre de turno ni las acciones de terreno.** El 17-nov-2026 una patrulla
  volvió de 38 minutos sin cobertura, la app soltó 468 posiciones en 8 segundos y «Cerrar turno» falló con «Too Many
  Attempts.» mientras la pantalla decía «227 acciones esperando señal» con el teléfono en línea. Servidor: el rastro
  cuenta en su propio cupo (`terreno-rastro`: 300 puntos sueltos o 30 lotes por minuto) y todo lo demás en
  `terreno-acciones` (120 por minuto), los dos por usuario y nunca por IP; `POST /api/patrullero/ubicacion/lote` recibe
  hasta cien puntos por petición con la misma autorización y validación que el punto suelto; el 429 lleva un mensaje
  en español y expone `Retry-After` a la app instalada. Con sólo desplegar el servidor, los teléfonos SIN actualizar
  dejan de perder el cierre de turno. App (llega con el próximo APK): la cola manda primero las acciones y el rastro
  por lotes, el GPS no manda directo si ya hay rastro pendiente, el reintento respeta `Retry-After`, el cierre se
  reintenta solo y el rótulo distingue «esperando señal» de «enviando recorrido pendiente». Cerrado el turno el
  servidor sigue sin aceptar rastro: la app lo entrega antes de cerrar. Candados:
  `tests/Feature/CuposDeTerrenoSeparadosTest.php`, `tests/Feature/RastroPorLotesTest.php`,
  `resources/app-terreno/rastro-por-lotes.test.ts`, `resources/app-terreno/terreno-nativo-rafaga.test.ts`,
  `resources/app-terreno/turno-cierre-con-rastro.test.ts`.
```

### Paso 3 — verificación (cada comando debe terminar en `exit=0`)

```bash
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 6 'npx vitest run resources/app-terreno/ui/ColaPendiente.test.tsx resources/app-terreno/ui/PantallaDeTurno.test.tsx resources/app-terreno/ui/sin-color-solo.test.tsx resources/app-terreno/sin-voseo.test.ts'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 6 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 6 'npx tsc --noEmit'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre 6 'grep -q "terreno-rastro" CHANGELOG.md && grep -q "RastroPorLotesTest" CHANGELOG.md'
```

### Paso 4 — commit

```bash
git commit --only -m "fix(app-terreno): el rótulo de la cola distingue sin señal de enviando recorrido

Con el teléfono en línea la cola decía «227 acciones esperando señal»
mientras enviaba el recorrido atrasado. Ahora, con señal, dice que lo está
enviando; sin señal sigue diciendo que espera cobertura." -- resources/app-terreno/ui/ColaPendiente.test.tsx resources/app-terreno/ui/PantallaDeTurno.test.tsx resources/app-terreno/ui/ColaPendiente.tsx resources/app-terreno/ui/PantallaDeTurno.tsx CHANGELOG.md
```

### Criterios de aceptación

- En línea y con sólo rastro pendiente: «Enviando recorrido pendiente» y «Quedan N puntos por enviar. Se envían solos: puedes seguir trabajando.».
- En línea y con alguna acción de la patrulla pendiente: «Enviando N acciones pendientes».
- Sin señal, o con la central sin responder: «N acciones esperando señal», como siempre.
- Los cinco casos anteriores de `ColaPendiente.test.tsx` y `sin-color-solo.test.tsx` siguen en verde sin tocarlos.
- `CHANGELOG.md` cuenta el cambio y nombra los candados.

## Verificación final

Después del commit de la Tarea 6, correr uno por uno (cada uno debe terminar en `exit=0`):

```bash
bash "$S/verificar.sh" rastro-sin-bloquear-cierre final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD"'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre final 'npx vitest run'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre final 'npx tsc --noEmit'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre final './vendor/bin/pint --test'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre final 'red-team-fuzzer --base b655c70c .'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre final 'universal-pattern-detector --with-semgrep --base b655c70c .'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|node_modules/|public/build/)")"'
bash "$S/verificar.sh" rastro-sin-bloquear-cierre final 'test "$(git diff --name-only b655c70c -- "*.test.ts" "*.test.tsx" tests | LC_ALL=C sort | tr "\n" " ")" = "resources/app-terreno/rastro-por-lotes.test.ts resources/app-terreno/terreno-nativo-gps.test.ts resources/app-terreno/terreno-nativo-rafaga.test.ts resources/app-terreno/turno-cierre-con-rastro.test.ts resources/app-terreno/ui/ColaPendiente.test.tsx resources/app-terreno/ui/PantallaDeTurno.test.tsx tests/Feature/CuposDeTerrenoSeparadosTest.php tests/Feature/RastroPorLotesTest.php "'
```

- `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD"` sin archivos corre la suite Pest completa.
- `npx vitest run` es lo mismo que `npm run test:js`. Bajo carga, algún caso ajeno a este cambio puede pasarse de su plazo (se vio una vez `estado-en-vivo`): si falla un archivo que este plan no toca y pasa corrido solo, se anota en `reporte.md` y se vuelve a correr `npx vitest run` completo hasta registrar el `exit=0`. No se edita ese test.
- Si un test PHP falla y no es de este cambio, se comprueba en un worktree limpio de `b655c70c` con el mismo `seg-test.sh`. Si allá también falla, va a `reporte.md` con la evidencia; nunca se salta ni se borra.
- Si un escáner sale con 1 por un hallazgo alto de este cambio, se corrige y se vuelve a correr. Un hallazgo preexistente fuera del diff se anota en `reporte.md`.
- El último comando comprueba que no se tocó ningún otro test.

En `reporte.md`, dejar: la salida de `git log --oneline -7`, las últimas 40 líneas de `verificacion.txt` y, explícitamente, lo que queda sin probar: el comportamiento en un teléfono real (hace falta un APK nuevo) y la vista del rótulo en el dispositivo.

## Lo que nunca se afloja

- **El pánico jamás espera detrás del rastro.** `insertar()` lo sigue poniendo a la cabeza de la cola, `accionesDelTurno.panico()` sigue saliendo directo, el vaciado manda las acciones (pánico primero) ANTES que el rastro, y en el servidor el pánico cuenta en `terreno-acciones`, nunca en el cupo del rastro. No se le agrega espera, reintento ni condición nueva.
- **Ningún cupo por IP compartida.** Las llaves de `terreno-rastro` y `terreno-acciones` llevan sólo el identificador del usuario autenticado. El throttle corre después de `auth:sanctum` (lo vigila un test).
- **Nada de coordenadas ni tokens en logs.** No se agrega ningún `Log::`, `logger()`, `console.log` ni `console.error` que reciba un cuerpo, un punto, una cabecera `Authorization` o un token. Los errores que ya se mandaban a consola siguen igual.
- **No se pierde ningún punto encolado por este cambio.** Un 429, un 5xx o un fallo de red dejan los puntos en la cola; un lote rechazado sale de a uno; el vaciado quita sólo lo que entregó. Lo que ya existía y no cambia: el tope de 500 puntos (`TOPE_DE_PUNTOS_DE_UBICACION`) y el borrado de la cola en `salir()` (Ley 21.719).
- **El orden entre acciones no cambia.** Sigue siendo FIFO entre lo que no es rastro («en sitio» antes que «resolver») y una acción nueva sigue poniéndose detrás de otra ACCIÓN pendiente.
- **`POST ubicacion` conserva su contrato**, para los teléfonos sin actualizar: misma ruta, mismo nombre, misma validación, misma respuesta.
- **La autorización no se toca:** versión mínima, `auth:sanctum`, habilidad exacta `terreno`, rol patrullero y turno abierto, en las dos rutas del rastro. El turno sale del token, nunca del cuerpo.
- **La secuencia de `salir()` y la generación de la sesión no se tocan:** nada escribe en la cola ni manda puntos de quien ya salió.
- **Los tests existentes no se aflojan.** Las únicas ediciones a tests existentes son el `olvidarCola()` del `beforeEach` de `terreno-nativo-gps.test.ts` y los casos agregados a `ColaPendiente.test.tsx` y `PantallaDeTurno.test.tsx`.
- **Los topes no se suben para pasar un test** y no se desactivan en `testing`.

## Fuera de alcance

- El rediseño de la cola (dos colas, prioridades, persistencia nueva, cambiar el formato de las entradas) y el tope de 500 puntos.
- Aceptar rastro después de cerrar el turno (gracia en el servidor o custodia como la del audio) y cualquier cambio a `SoloPatrulleroConTurno`, `SelloDeCaptura`, `salir()` o `Turno::cerrar()`.
- Deduplicar puntos repetidos del rastro y cualquier cambio a `Vehiculo::registrarPosicion()` o a sus eventos.
- Un cupo propio para el pánico (lo trae la rama `bugfix/claude-panico-terreno`) y el grupo de audio de `routes/api.php:219` (lo cambia la rama `bugfix/codex-terreno-resto`).
- Variables de entorno nuevas para los topes, `.env.example` y `config/despacho.php`.
- `git push`, PR, merge, despliegue y cualquier acción sobre producción.
- Reconstruir o publicar el APK, subir `TERRENO_VERSION_VIGENTE` o `TERRENO_VERSION_MINIMA`, y el catálogo de `dispositivos-graneros`.
- `android/`, los plugins nativos, `e2e/`, `tests/js/` y los specs de emulador.
- `docs/` (incluido `docs/PENDIENTE.md`) y cualquier otro comentario o archivo que este plan no nombre.
- Los demás sistemas municipales.

PLAN_LISTO
