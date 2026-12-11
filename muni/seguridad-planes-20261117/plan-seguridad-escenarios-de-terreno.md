# Plan: escenarios de terreno — los módulos reales de la app contra un Laravel real, con red programable, reloj falso y afirmaciones en la base

Slug: `escenarios-de-terreno`. **Base:** la punta de `develop` después del release del 17-nov-2026, marcador **`<<BASE>>`**. Antes de sellar se reemplaza `<<BASE>>` en TODO el plan por ese hash y se crea la rama del plan desde ahí. Diseño de origen: bloque A de `diseno-terreno-pruebas-actualizacion-monitoreo.md` (aprobado por el dueño: no hay ambiente de ensayo hasta el próximo año y estas pruebas lo sustituyen).

## Diagnóstico

Los números de línea son de `release/claude-integracion-20261117` (`c9dc1e33`), la rama que se despliega hoy. Si `<<BASE>>` movió alguna línea, vale la misma intención.

### El hueco: nadie junta la app real con la API real

- **La app se prueba con `fetch` falso.** `resources/app-terreno/rastro-por-lotes.test.ts:72` (`servidorFalso()`) y sus hermanos cargan `api.js`, `cola.ts` y `turno.ts` de verdad, pero la central es una función que contesta lo que el test le dice. `vitest.config.ts` los incluye con `resources/app-terreno/**/*.test.{ts,tsx}`.
- **La API se prueba con Pest**, sin ejecutar una línea del JavaScript (`tests/Feature/CruceClienteServidorTerrenoTest.php` lo reconoce: «cada lado cumple su mitad y nadie comprueba que encajen»).
- **El único cruce real es el emulador**: `e2e/android/terreno-apk.spec.ts`, cuatro pruebas, job `e2e-android` (`.github/workflows/ci.yml:1020`, unos 20 minutos, sólo si cambió lo que instala el teléfono).
- **`SimuladorDeTurno` no sirve de arnés**: escribe por `Vehiculo::registrarPosicion()` dentro del servidor (`app/Console/Commands/SimuladorDeTurno.php`); no pasa por HTTP, ni por el cupo, ni por la cola del teléfono. De él sólo se toma el patrón del candado por entorno (`:82-90`) y su test (`tests/Feature/SimuladorDeTurnoTest.php:53-77`).
- Los cuatro defectos del 17-nov-2026 (468 posiciones en 8 segundos, 347 con 429; «Cerrar turno» sin cupo; el reintento a 60 s fijos; el rastro delante de las acciones) vivían en esa juntura.

### Las piezas que el arnés usa tal cual

- **La cola y el vaciado**: `resources/app-terreno/api.js` — `pedir()` `:242-309` (el 429 anota `Retry-After` por cupo en `:292-298`), `encolar()` `:516`, `entregarLoPendiente()` `:693-752` (acciones antes que el rastro), `entregarElRastro()` `:808-860` (lotes de `PUNTOS_POR_LOTE` = 100, `:444`; tope de 500 puntos, `:462`), `vaciarCola()` `:869`.
- **El GPS y el reintento**: `resources/app-terreno/terreno-nativo.js` — `iniciarGpsDeFondo()` `:90`, `reportarUbicacion()` `:262` (privada: sólo se llega por el vigilante del plugin), `sincronizarCuandoSePueda()` `:615` (reprograma con `esperaDelServidorMs()` o, sin `Retry-After`, a `ESPERA_ENTRE_REINTENTOS` = 60 s, `:591`).
- **El turno**: `resources/app-terreno/turno.ts` — `cerrarTurno()` `:3489`, `panico()` `:3884` (dos toques), `alternarRonda()` `:2753`.
- **El servidor**: dos cupos por usuario en `app/Providers/AppServiceProvider.php:554-564` (`terreno-rastro`: 30 lotes o 300 puntos sueltos por minuto; `terreno-acciones`: 120), rutas en `routes/api.php:129` y `:137`, `PatrulleroController::ubicacion()` `:648`, `ubicacionLote()` `:683`, `cerrarTurno()` `:248`, `panico()` `:930`, y `app/Support/Terreno/SelloDeCaptura.php` (rechaza lo sellado más de 2 minutos en el futuro y lo anterior al inicio del turno; **rechaza, no recorta**).

### Decisiones de diseño

1. **Se dobla sólo la plataforma.** `@capacitor/preferences` no se dobla: en Node usa su implementación web sobre `window.localStorage`, y el arnés le pone un almacén en memoria por teléfono. Se doblan los paquetes `@capacitor/*` que en el teléfono son Android: `@capacitor/core` (`registerPlugin`: el GPS de fondo captura la devolución del vigilante; el resto son plugins mudos), `@capacitor/network` (los oyentes de «volvió la red»), `@capacitor/app`, `local-notifications`, `haptics` y `camera`. `fetch` es plataforma: el del teléfono pasa por la red programable y sale al servidor real con el `fetch` de Node. Ningún módulo de `resources/app-terreno/` se dobla; un test lo vigila leyendo el código.
2. **Un teléfono es un almacén que persiste y un proceso que muere.** Cada teléfono corre dentro de un `AsyncLocalStorage`: `window` y `fetch` globales se resuelven al proceso en curso. Eso permite dos teléfonos en el mismo archivo (cada uno con su copia de los módulos, tras `vi.resetModules()`) y «matar la app»: los temporizadores, la memoria y las respuestas en vuelo de un proceso muerto no llegan a ninguna parte, y `abrir()` reimporta la app sobre el mismo almacén.
3. **El reloj del teléfono es falso; el del servidor, real.** Temporizadores falsos sólo para `setTimeout`/`setInterval`/`Date` (el `fetch` real y `AbortSignal.timeout` siguen con el reloj de verdad). `telefono.pasan(ms)` adelanta el reloj y espera a que la app se quede quieta. Como un temporizador falso corre «desde quien adelanta», el arnés lo ata al proceso que lo programó.
4. **El 429 es el del limitador real, sin dormir 60 segundos y sin tocar el limitador.** No se agrega ninguna ventana configurable: el código de producción del cupo no cambia. El escenario gasta el cupo con 29 pedidos REALES del mismo usuario (`POST ubicacion/lote` con cuerpo vacío: el servidor los cuenta y los rechaza con 422, no guardan nada); el primer lote de la app es el número 30 y el segundo recibe el 429 del servidor con su `Retry-After`. Con el reloj falso se comprueba que la app no manda rastro antes de lo pedido. Recién DESPUÉS, `terreno:escenario vencer-cupo` borra el contador de ese usuario («pasó el minuto» en el servidor). Un test de Pest fija que ese borrado alcanza al contador real (la llave es `md5(nombre del limitador . llave)`, `vendor/laravel/framework/src/Illuminate/Routing/Middleware/ThrottleRequests.php:134`).
5. **Sembrar y afirmar por un comando artisan, no por HTTP.** `php artisan terreno:escenario {sembrar|inspeccionar|vencer-cupo}` imprime JSON. Se niega en cualquier entorno que no sea exactamente `testing`, antes de tocar nada, sin `--force`, y está oculto en `artisan list`. No se agrega ninguna ruta. El arnés lo llama por `docker exec` (máquina de desarrollo) o por `php` (CI), igual que `e2e/tests/tinker.ts:18-31`. Cada caso siembra SU patrulla (usuario, móvil, turno abierto hace dos horas, token con la habilidad `terreno`): los cupos son por usuario y los casos no se contaminan.
6. **Sin `.env`.** El corredor no lee ni crea ningún `.env` (las reglas de los planes del repo lo prohíben y el ensayo mostró que no hace falta): toda la configuración viaja por variables de entorno, igual en la máquina de desarrollo y en el CI, y si el árbol trae un `.env` se niega.
7. **Las pruebas de aceptación de los planes en cola van con `it.fails`, nunca saltadas.** Cada escenario que depende de `rastro-seguimiento` o de `evidencia-sin-senal` se parte en dos: lo que debe pasar HOY (`it`) y la afirmación que hoy falla (`it.fails`, con un comentario `// ACEPTACIÓN de \`<plan>\``). Cuando el plan entra, Vitest pone el `it.fails` en rojo («se esperaba que fallara») y obliga a quitar la marca. Un test lee los escenarios y rechaza `.skip`, `.only`, `.todo` y cualquier `it.fails` sin plan.

### Lo que se ensayó (17-nov-2026, en una copia del árbol sobre `590f2123`, con servidor real)

- **Todo lo de este plan corrió**: el comando, el arnés, los ocho escenarios, el corredor en sus dos modos, los tests de Pest y el job (su YAML, por el test que lo lee; el job en sí no corrió en un runner).
- **Resultado de los escenarios contra el código que se despliega hoy: 12 casos en verde y 4 `it.fails` fallando por el motivo esperado**, en siete corridas completas (entre ellas el arnés cambió en detalles: artefactos, corredor sin `.env`), todas con el mismo resultado. Los cuatro fallos esperados, vistos como `it` normales:
  - 02: `expected [ …(400) ] to have a length of 300` (el lote reenviado tras una respuesta perdida se guarda otra vez);
  - 04: `expected [ …(300) ] to have a length of 200` (el lote que el servidor ya había guardado vuelve a salir al reabrir);
  - 05: `expected +0 to be 50` (la app cuenta como enviados los 50 puntos que la central rechazó);
  - 08: `expected 'cerrado' to be 'abierto'` (el turno se cierra y borra la cola sin preguntar).
- **Tiempo medido**: `tools/escenarios-terreno/correr.sh` completo, **87 s** en la máquina de desarrollo (levantar base, Redis y app: ~13 s; los 16 casos: 71–73 s) y **79 s** en modo CI (PHP y Node directos, dentro de la imagen de la app).
- **El 429 real**: el escenario 3 recibe `429` con `Retry-After` entre 1 y 60 del limitador, comprueba que no sale rastro hasta un segundo antes de lo pedido y termina con los 250 puntos una vez cada uno.
- **Con `rastro-seguimiento` Tareas 1 a 3 aplicadas encima** (el diff `11f6597f..47aee38a` de su worktree, sólo `app`, `routes` y `database`): 02 y 04 pasan a «Expect test to fail», que es la señal para quitarles la marca. **Y apareció un defecto de ese plan**: el caso «vaciando a la vez» del escenario 6 (dos teléfonos del mismo móvil) recibe un **500** en uno de los lotes — `QueryException`, error 1020 de MariaDB («Record has changed since last read»), en el `upsert` de `Vehiculo.php:434` de esa rama. No se pierde nada (la app reintenta al minuto), pero es un 500 en un camino normal. Con el código de hoy ese caso pasa. Este plan NO lo arregla: es de `rastro-seguimiento`.
- **El arnés destapó un requisito real al primer intento**: `cerrarTurno()` contra el servidor de verdad devolvió 422 «Falta el odómetro final» (obligatorio en vehículos motorizados). Con `fetch` falso no se ve. El escenario 1 anota el odómetro como lo haría el patrullero.
- **Los candados**: `terreno:escenario` con `APP_ENV=production` sale con 1 y «no corre en producción» sin crear nada; `EscenarioDeTerrenoTest` (10 casos, 75 afirmaciones) pasa, incluido el que agota el cupo real y lo vence; PHPStan nivel 8 y Pint sin observaciones sobre el comando y los dos tests; `npx tsc --noEmit` en verde con todo el arnés.
- **El artefacto de diagnóstico** se vio con un fallo forzado: `…bitacora.txt` con `1 POST ubicacion sin-red / 2 POST ubicacion/lote 200 / …`, más `laravel.log` y el log del contenedor.

### Lo que NO se ensayó

- El job en un runner del Xeon o de GitHub (PHP 8.5 del runner, servicios del job, cachés). El modo CI del corredor se ensayó dentro de la imagen de la app.
- El estado verde de los `it.fails` de 05 (`rastro-seguimiento` Tarea 4, sin construir) y de 08 (`evidencia-sin-senal`, sin construir): están escritos contra el contrato que esos planes declaran.
- Las suites completas (Pest, Vitest), PHPStan sobre todo el proyecto y los dos escáneres: la máquina compartida no daba. Quedan en la verificación final.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva (creada desde `<<BASE>>`). Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- Dependencias (un worktree nuevo no trae `vendor/` ni `node_modules/`; no se copian ni se enlazan desde otro):
  ```bash
  test -x vendor/bin/pest || composer install --no-interaction --prefer-dist
  test -x node_modules/.bin/vitest || npm ci
  ```
- Los tests PHP se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>`. Los de la app, con `npx vitest run <archivos>`. Los escenarios, con `tools/escenarios-terreno/correr.sh [archivos]`: levanta sus propios contenedores y los borra al salir. **Una corrida a la vez y en primer plano**; si la máquina tiene menos de 6 GB libres el corredor se niega: se espera, no se fuerza.
- Cada verificación se registra con `bash "$S/verificar.sh" escenarios-de-terreno <N|final> [--rojo] '<comando>'`, una por una. El `--rojo` va ANTES de escribir el código de la tarea.
- **Los archivos de este plan se copian TAL CUAL**: todos corrieron así en el ensayo. Si algo falla, el defecto está en cómo se copió o en que `<<BASE>>` cambió el comportamiento; no se edita un test ni un escenario «para que pase». Nunca `->skip()`, `->todo()`, `it.skip`, `it.only` ni `it.todo`.
- **Si un escenario marcado `it(...)` falla, es un defecto real del sistema** (para eso existe): se escribe `.superpowers/minimax/escenarios-de-terreno/bloqueo.md` con la salida y la bitácora de `storage/logs/escenarios-terreno/`, y se detiene esa tarea. No se convierte en `it.fails`.
- No se lee, crea ni modifica ningún `.env`. No se toca `vendor/`, `node_modules/`, el arnés de la skill, `verificar.sh`, `seg-test.sh` ni `verificacion.txt` a mano. No se usa `git fetch`, `rebase`, `reset`, `stash`, `push` ni se abre PR.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- `reporte.md` y `bloqueo.md` van en `.superpowers/minimax/escenarios-de-terreno/`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: es un arnés de pruebas — un comando artisan con tres acciones, un envoltorio de `fetch` que obedece un guion, una clase `Telefono` que agrupa almacén, red y módulos, y ocho archivos de escenario. El guion de la red podría ser un Strategy con una clase por tipo de falla, pero son cinco reglas que caben en una unión de tipos y un `if` cada una; convertirlas en jerarquía agregaría archivos sin quitar ninguna duplicación ni ningún acoplamiento. No se cambia el diseño de la app ni del servidor.

## Tarea 1: `terreno:escenario` — sembrar, inspeccionar y vencer el cupo, sólo en `testing`

**Archivos:**

- Nuevo: `tests/Feature/EscenarioDeTerrenoTest.php`
- Nuevo: `app/Console/Commands/EscenarioDeTerreno.php`

**Contrato:**

- `php artisan terreno:escenario sembrar [--minutos-de-turno=120]` crea un patrullero (sólo ese rol), un móvil, un operador que abre el turno y un turno abierto que «empezó» hace esos minutos, y entrega un token con la habilidad exacta `['terreno']`. Imprime UNA línea JSON: `usuario_id`, `turno_id`, `vehiculo_id`, `token`.
- `sembrar --segundo-telefono-de=<turno>` agrega un acompañante con su propio usuario y token a ese turno abierto.
- `inspeccionar --turno=<id>` imprime lo que hay en la base: estado del turno, posiciones en orden de `id` (hora al segundo en UTC, latitud y longitud a 7 decimales), cuántas rondas, cuántos pánicos (`turno_origen_id`) y la posición en vivo del móvil.
- `vencer-cupo --usuario=<id>` borra los contadores de `terreno-rastro` (lote y punto) y `terreno-acciones` de ese usuario.
- **Candado**: en cualquier entorno distinto de `testing` (también `local` y `staging`) las tres acciones salen con código 1 antes de tocar la base, sin imprimir ningún token; no hay `--force`; el comando no aparece en `artisan list`; no existe ninguna ruta HTTP con «escenario».

**Paso 1 — el test, completo (crear `tests/Feature/EscenarioDeTerrenoTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\EstadoTurno;
use App\Models\Turno;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Route;
use Laravel\Sanctum\PersonalAccessToken;

uses(RefreshDatabase::class);

/*
 * `terreno:escenario` es el lado servidor del arnés de escenarios de terreno
 * (docs/escenarios-de-terreno.md). Entrega un token de terreno por la salida
 * estándar y borra contadores del limitador, así que lo primero que se fija es
 * el candado: fuera de `testing` no hace NADA. Después, que lo que siembra
 * sirve de verdad contra la API y que vencer el cupo vence el cupo real.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
});

/** @return array<string, mixed> */
function escenario(string $orden): array
{
    Artisan::call('terreno:escenario '.$orden);

    return json_decode(trim(Artisan::output()), true, flags: JSON_THROW_ON_ERROR);
}

it('se niega fuera de testing, sin crear usuarios, turnos ni tokens', function (string $entorno) {
    $usuarios = User::query()->count();

    app()->detectEnvironment(fn (): string => $entorno);

    foreach (['sembrar', 'inspeccionar --turno=1', 'vencer-cupo --usuario=1'] as $orden) {
        $this->artisan('terreno:escenario '.$orden)->assertFailed();
    }

    expect(User::query()->count())->toBe($usuarios)
        ->and(Turno::query()->count())->toBe(0)
        ->and(PersonalAccessToken::query()->count())->toBe(0);
})->with(['production', 'staging', 'local']);

it('en producción dice por qué se niega y no imprime ningún token', function () {
    app()->detectEnvironment(fn (): string => 'production');

    $codigo = Artisan::call('terreno:escenario sembrar');

    expect($codigo)->toBe(1)
        ->and(Artisan::output())->toContain('producción')->not->toContain('"token"');
});

it('no ofrece ninguna opción para saltarse el candado', function () {
    app()->detectEnvironment(fn (): string => 'production');

    expect(fn () => $this->artisan('terreno:escenario sembrar --force'))->toThrow(RuntimeException::class);
});

it('no aparece en la lista de comandos ni existe como ruta HTTP', function () {
    Artisan::call('list');

    $rutas = collect(Route::getRoutes()->getRoutes())->map(fn ($ruta): string => $ruta->uri());

    expect(Artisan::output())->not->toContain('terreno:escenario')
        ->and($rutas->filter(fn (string $uri): bool => str_contains($uri, 'escenario'))->all())->toBe([]);
});

it('siembra una patrulla con turno abierto y un token que sólo tiene la habilidad de terreno', function () {
    $this->freezeSecond();

    $patrulla = escenario('sembrar');
    $turno = Turno::query()->findOrFail($patrulla['turno_id']);
    $usuario = User::query()->findOrFail($patrulla['usuario_id']);

    expect($turno->estado)->toBe(EstadoTurno::Abierto)
        ->and($turno->iniciado_en->equalTo(now()->subMinutes(120)))->toBeTrue()
        ->and($turno->vehiculoActual()?->id)->toBe($patrulla['vehiculo_id'])
        ->and($usuario->hasRole(Roles::PATRULLERO))->toBeTrue()
        ->and($usuario->getRoleNames()->all())->toBe([Roles::PATRULLERO])
        ->and(PersonalAccessToken::findToken($patrulla['token'])?->abilities)->toBe(['terreno']);

    $this->withToken($patrulla['token'])->getJson('/api/patrullero/turno')->assertOk();
});

it('siembra un segundo teléfono en el mismo turno, con su propio usuario y su propio token', function () {
    $conductor = escenario('sembrar');
    $acompanante = escenario('sembrar --segundo-telefono-de='.$conductor['turno_id']);

    expect($acompanante['turno_id'])->toBe($conductor['turno_id'])
        ->and($acompanante['vehiculo_id'])->toBe($conductor['vehiculo_id'])
        ->and($acompanante['usuario_id'])->not->toBe($conductor['usuario_id'])
        ->and($acompanante['token'])->not->toBe($conductor['token']);

    $this->withToken($acompanante['token'])
        ->postJson('/api/patrullero/ubicacion', ['latitud' => -34.06, 'longitud' => -70.72])
        ->assertOk();
});

it('inspeccionar devuelve lo que quedó en la base, en orden de llegada', function () {
    $patrulla = escenario('sembrar');

    foreach ([-70.72, -70.73] as $longitud) {
        $this->withToken($patrulla['token'])
            ->postJson('/api/patrullero/ubicacion', ['latitud' => -34.06, 'longitud' => $longitud])
            ->assertOk();
    }

    $quedo = escenario('inspeccionar --turno='.$patrulla['turno_id']);

    expect($quedo['turno'])->toBe(['id' => $patrulla['turno_id'], 'estado' => 'abierto'])
        ->and(array_column($quedo['posiciones'], 'longitud'))->toBe([-70.72, -70.73])
        ->and($quedo['rondas'])->toBe(0)
        ->and($quedo['panicos'])->toBe(0)
        ->and($quedo['vehiculo']['ultima_lng'])->toBe(-70.73);
});

it('vencer-cupo borra el contador REAL del limitador: tras el 429 la API vuelve a aceptar', function () {
    $patrulla = escenario('sembrar');
    $lote = fn () => $this->withToken($patrulla['token'])->postJson('/api/patrullero/ubicacion/lote', []);

    for ($n = 0; $n < 30; $n++) {
        $lote()->assertStatus(422);
    }

    $lote()->assertStatus(429);

    escenario('vencer-cupo --usuario='.$patrulla['usuario_id']);

    $lote()->assertStatus(422);
});
```

**Paso 2 — registrar el rojo (antes de escribir el comando):**

```bash
bash "$S/verificar.sh" escenarios-de-terreno 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EscenarioDeTerrenoTest.php'
```

**Paso 3 — el código (crear `app/Console/Commands/EscenarioDeTerreno.php`):**

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Enums\RolOcupante;
use App\Models\Incidente;
use App\Models\PosicionVehiculo;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Str;

/**
 * El lado servidor del arnés de «escenarios de terreno» (docs/escenarios-de-terreno.md).
 *
 * Siembra una patrulla con turno abierto y token de terreno, deja leer lo que
 * de verdad quedó en la base y vence el cupo de un usuario sin esperar el
 * minuto. Imprime JSON y nada más.
 *
 * SÓLO EXISTE PARA LAS PRUEBAS. Entrega un token de terreno por la salida
 * estándar y borra contadores del limitador: en cualquier entorno que no sea
 * exactamente `testing` se niega antes de tocar nada, y no hay opción que lo
 * salte (`EscenarioDeTerrenoCandadoTest`).
 */
class EscenarioDeTerreno extends Command
{
    protected $signature = 'terreno:escenario
        {accion : sembrar | inspeccionar | vencer-cupo}
        {--turno= : Id del turno (inspeccionar)}
        {--usuario= : Id del usuario (vencer-cupo)}
        {--segundo-telefono-de= : Id de un turno abierto: siembra un acompañante en ESE turno (sembrar)}
        {--minutos-de-turno=120 : Hace cuántos minutos empezó el turno sembrado (sembrar)}';

    protected $description = 'Arnés de escenarios de terreno: siembra, inspección y cupo (sólo en testing).';

    protected $hidden = true;

    public function handle(): int
    {
        $entorno = (string) $this->laravel->environment();

        if ($entorno !== 'testing') {
            $this->error($entorno === 'production'
                ? 'El arnés de escenarios no corre en producción: entrega tokens de terreno y borra cupos.'
                : "El arnés de escenarios sólo corre en testing (este entorno es «{$entorno}»).");

            return self::FAILURE;
        }

        return match ((string) $this->argument('accion')) {
            'sembrar' => $this->sembrar(),
            'inspeccionar' => $this->inspeccionar(),
            'vencer-cupo' => $this->vencerCupo(),
            default => $this->desconocida(),
        };
    }

    private function sembrar(): int
    {
        $sufijo = Str::lower(Str::random(10));
        $segundoDe = $this->option('segundo-telefono-de');

        $datos = DB::transaction(function () use ($sufijo, $segundoDe): array {
            $patrullero = User::create([
                'name' => 'Patrullero de escenario',
                'email' => "escenario+{$sufijo}@seguridad.test",
                'password' => Hash::make(Str::random(40)),
            ]);
            $patrullero->syncRoles([Roles::PATRULLERO]);

            if ($segundoDe !== null) {
                $turno = Turno::query()->abiertos()->findOrFail((int) $segundoDe);
                $turno->ocupantes()->create(['user_id' => $patrullero->id, 'rol' => RolOcupante::Acompanante]);
            } else {
                $central = User::create([
                    'name' => 'Central de escenario',
                    'email' => "escenario-central+{$sufijo}@seguridad.test",
                    'password' => Hash::make(Str::random(40)),
                ]);
                $vehiculo = Vehiculo::create([
                    'codigo' => 'ESC-'.Str::upper(Str::substr($sufijo, 0, 6)),
                    'nombre' => 'Móvil de escenario',
                    'tipo' => 'auto',
                    'activo' => true,
                ]);
                $turno = Turno::abrir([[$patrullero, RolOcupante::Conductor]], $vehiculo, $central);
                // El turno «empezó hace rato»: los puntos guardados sin señal traen su
                // hora de captura y `SelloDeCaptura` rechaza lo anterior al inicio.
                DB::table('turnos')->where('id', $turno->id)
                    ->update(['iniciado_en' => now()->subMinutes(max(1, (int) $this->option('minutos-de-turno')))]);
            }

            return [
                'usuario_id' => $patrullero->id,
                'turno_id' => $turno->id,
                'vehiculo_id' => $turno->refresh()->vehiculoActual()?->id,
                'token' => $patrullero->createToken('app-terreno', ['terreno'])->plainTextToken,
            ];
        });

        return $this->imprimir($datos);
    }

    private function inspeccionar(): int
    {
        $turno = Turno::query()->findOrFail((int) $this->option('turno'));
        $vehiculo = $turno->tramos()->latest('id')->first()?->vehiculo;

        $posiciones = PosicionVehiculo::query()
            ->where('turno_id', $turno->id)
            ->orderBy('id')
            ->get(['id', 'user_id', 'latitud', 'longitud', 'registrado_en'])
            ->map(fn (PosicionVehiculo $p): array => [
                'id' => $p->id,
                'usuario_id' => $p->user_id,
                'latitud' => round((float) $p->latitud, 7),
                'longitud' => round((float) $p->longitud, 7),
                'registrado_en' => $p->registrado_en->utc()->format('Y-m-d\TH:i:s\Z'),
            ])
            ->all();

        return $this->imprimir([
            'turno' => ['id' => $turno->id, 'estado' => $turno->estado->value],
            'posiciones' => $posiciones,
            'rondas' => $turno->rondas()->count(),
            'panicos' => Incidente::query()->where('turno_origen_id', $turno->id)->count(),
            'vehiculo' => $vehiculo === null ? null : [
                'id' => $vehiculo->id,
                'ultima_lat' => $vehiculo->ultima_lat === null ? null : round((float) $vehiculo->ultima_lat, 7),
                'ultima_lng' => $vehiculo->ultima_lng === null ? null : round((float) $vehiculo->ultima_lng, 7),
                'ultima_actualizacion' => $vehiculo->ultima_actualizacion?->utc()->format('Y-m-d\TH:i:s\Z'),
            ],
        ]);
    }

    private function vencerCupo(): int
    {
        $quien = (string) (int) $this->option('usuario');
        $llaves = [
            ['terreno-rastro', 'terreno-rastro:lote:'.$quien],
            ['terreno-rastro', 'terreno-rastro:punto:'.$quien],
            ['terreno-acciones', 'terreno-acciones:'.$quien],
        ];

        foreach ($llaves as [$limitador, $llave]) {
            // Las dos formas en que `ThrottleRequests` nombra la llave de un limitador con nombre.
            RateLimiter::clear(md5($limitador.$llave));
            RateLimiter::clear($limitador.':'.$llave);
        }

        return $this->imprimir(['vencido' => (int) $quien]);
    }

    private function desconocida(): int
    {
        $this->error('Acción desconocida: sembrar, inspeccionar o vencer-cupo.');

        return self::FAILURE;
    }

    /** @param array<string, mixed> $datos */
    private function imprimir(array $datos): int
    {
        $this->line((string) json_encode($datos, JSON_THROW_ON_ERROR));

        return self::SUCCESS;
    }
}
```

**Paso 4 — verificación (uno por uno, cada uno debe terminar en `exit=0`):**

```bash
bash "$S/verificar.sh" escenarios-de-terreno 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EscenarioDeTerrenoTest.php'
bash "$S/verificar.sh" escenarios-de-terreno 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ConsoleCommandsTest.php tests/Feature/LarastanVeLosComandosDeLaAppTest.php tests/Feature/SimuladorDeTurnoTest.php'
bash "$S/verificar.sh" escenarios-de-terreno 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Console/Commands/EscenarioDeTerreno.php'
bash "$S/verificar.sh" escenarios-de-terreno 1 './vendor/bin/pint --test app/Console/Commands/EscenarioDeTerreno.php tests/Feature/EscenarioDeTerrenoTest.php'
```

**Paso 5 — commit:**

```bash
git add -- tests/Feature/EscenarioDeTerrenoTest.php app/Console/Commands/EscenarioDeTerreno.php
git commit --only -m "test(terreno): comando de siembra e inspección para los escenarios, sólo en testing" -- tests/Feature/EscenarioDeTerrenoTest.php app/Console/Commands/EscenarioDeTerreno.php
```

**Criterios de aceptación:**

- Los 10 casos de `EscenarioDeTerrenoTest` pasan (el de entornos corre tres veces: `production`, `staging`, `local`).
- Fuera de `testing` el comando no crea usuarios, turnos ni tokens y no imprime `"token"`.
- No se agregó ninguna ruta, ningún middleware ni ninguna configuración; el limitador de `AppServiceProvider` no cambió.

## Tarea 2: el arnés (teléfono, red, reloj, servidor, corredor) y el escenario 1 de punta a punta

**Archivos (todos nuevos):**

- `resources/app-terreno/escenarios/arnes/candado.test.ts`
- `resources/app-terreno/escenarios/arnes/plataforma.ts`
- `resources/app-terreno/escenarios/arnes/red.ts`
- `resources/app-terreno/escenarios/arnes/telefono.ts`
- `resources/app-terreno/escenarios/arnes/servidor.ts`
- `resources/app-terreno/escenarios/arnes/recorrido.ts`
- `resources/app-terreno/escenarios/arnes/limpieza.ts`
- `resources/app-terreno/escenarios/01-vuelta-tras-40-min.escenario.ts`
- `vitest.escenarios.config.ts`
- `tools/escenarios-terreno/correr.sh` (ejecutable: `chmod +x`)

**Contrato:**

- Los escenarios viven en `resources/app-terreno/escenarios/*.escenario.ts` y corren SÓLO con `vitest.escenarios.config.ts` (entorno `node`, un archivo a la vez, `retry: 0`). `vitest.config.ts` NO se toca: su `include` (`*.test.ts`) no los recoge, y sí recoge los candados `arnes/*.test.ts`, que no necesitan servidor.
- `arnes/servidor.ts` se niega a cargar si `ESCENARIOS_URL` no es `http://127.0.0.1:<puerto>` o `http://localhost:<puerto>`.
- `tools/escenarios-terreno/correr.sh [argumentos de vitest]`: elige un puerto libre, levanta el servidor (contenedores propios con nombre único por corrida en la máquina de desarrollo; `php artisan serve` directo si `CI` está definido), espera `/up` con un sondeo acotado, corre los escenarios y limpia SIEMPRE al salir (`trap`). Se niega si el árbol tiene `.env`, si `APP_ENV` no es `testing` o si hay menos de 6 GB libres. Deja el diagnóstico en `$ESCENARIOS_SALIDA` (por defecto `storage/logs/escenarios-terreno/`, ya ignorado por `.gitignore:33`).
- **Escenario 1** (debe pasar HOY): con 500 puntos guardados durante 40 minutos sin red, al volver la señal llegan los 500, una vez cada uno y en orden de captura, en cinco lotes y sin ningún 429; «Cerrar turno», pulsado con el vaciado en marcha, cierra (el turno queda `cerrado` en la base) y el teléfono queda sin sesión ni cola.

**Paso 1 — el test del candado del arnés, completo (crear `resources/app-terreno/escenarios/arnes/candado.test.ts`):**

```ts
/**
 * @vitest-environment node
 *
 * El arnés de escenarios sólo habla con un servidor LOCAL y efímero.
 *
 * Siembra patrullas, gasta cupos y manda cientos de posiciones: apuntado por
 * error a un servidor de verdad, ensuciaría datos reales. `servidor.ts` se
 * niega a cargar con cualquier dirección que no sea `http://127.0.0.1:<puerto>`
 * o `http://localhost:<puerto>`.
 */
import { afterEach, describe, expect, it, vi } from 'vitest';

afterEach(() => {
    vi.unstubAllEnvs();
    vi.resetModules();
});

const cargarCon = async (url: string): Promise<unknown> => {
    vi.resetModules();
    vi.stubEnv('ESCENARIOS_URL', url);

    return import('./servidor');
};

describe('el arnés de escenarios y la dirección del servidor', () => {
    it.each([
        ['producción', 'https://seguridad.municipalidadgraneros.cl'],
        ['un host ajeno en claro', 'http://seguridad.municipalidadgraneros.cl:8000'],
        ['localhost con ruta', 'http://127.0.0.1:8000/api'],
        ['un disfraz de localhost', 'http://127.0.0.1.evil.test:8000'],
        ['sin puerto', 'http://127.0.0.1'],
        ['vacía', ''],
    ])('se niega con %s', async (_caso, url) => {
        await expect(cargarCon(url)).rejects.toThrow(/sólo corren contra un servidor local/);
    });

    it('acepta el servidor efímero local', async () => {
        await expect(cargarCon('http://127.0.0.1:8197')).resolves.toHaveProperty('BASE', 'http://127.0.0.1:8197');
        await expect(cargarCon('http://localhost:8197/')).resolves.toHaveProperty('BASE', 'http://localhost:8197');
    });
});
```

**Paso 2 — registrar el rojo (todavía no existe `servidor.ts`):**

```bash
bash "$S/verificar.sh" escenarios-de-terreno 2 --rojo 'npx vitest run resources/app-terreno/escenarios/arnes/candado.test.ts'
```

**Paso 3 — el arnés.**

`resources/app-terreno/escenarios/arnes/plataforma.ts`:

```ts
/**
 * LA PLATAFORMA DOBLADA, y nada más que la plataforma.
 *
 * Lo que en el teléfono pone Android/Capacitor -almacén, GPS de fondo, estado
 * de la red, ciclo de vida, vibración, cámara- se reemplaza acá por dobles que
 * apuntan al «proceso» del teléfono simulado que esté corriendo. `api.js`,
 * `turno.ts`, `cola.ts`, `cola-audio.ts`, `terreno-nativo.js` y el resto de la
 * app se importan tal cual: si un escenario necesita doblar uno de esos, el
 * escenario está mal planteado.
 */
import { AsyncLocalStorage } from 'node:async_hooks';
import { vi } from 'vitest';

export interface Almacen {
    getItem(clave: string): string | null;
    setItem(clave: string, valor: string): void;
    removeItem(clave: string): void;
}

/** Lo que muere cuando Android mata la app: memoria, temporizadores, peticiones en vuelo. */
export interface Proceso {
    vivo: boolean;
    window: Record<string, unknown>;
    alPosicion: null | ((posicion: unknown, error?: unknown) => Promise<void>);
    oyentesDeRed: Array<(estado: { connected: boolean }) => void>;
    temporizadores: Set<unknown>;
    pedir(url: string, opciones?: RequestInit): Promise<Response>;
}

export const procesoEnCurso = new AsyncLocalStorage<Proceso>();

const ventanaSinTelefono = {
    localStorage: { getItem: () => null, setItem: () => {}, removeItem: () => {} },
    addEventListener(): void {},
    removeEventListener(): void {},
};

Object.defineProperty(globalThis, 'window', {
    configurable: true,
    get: () => procesoEnCurso.getStore()?.window ?? ventanaSinTelefono,
});

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

/** El `fetch` de Node, para el arnés. La app nunca lo ve: le llega el de su teléfono. */
export const fetchReal = globalThis.fetch.bind(globalThis);

globalThis.fetch = ((url: string | URL | Request, opciones?: RequestInit) => {
    const proceso = procesoEnCurso.getStore();

    if (proceso === undefined) {
        throw new Error('fetch fuera de un teléfono simulado: usa telefono.hacer() o fetchReal.');
    }

    return proceso.pedir(String(url), opciones);
}) as typeof fetch;

/** Un plugin nativo que no hace nada: cualquier método resuelve vacío. */
function pluginMudo(): Record<string, unknown> {
    return new Proxy(
        {},
        { get: (_objetivo, metodo) => (metodo === 'then' ? undefined : async () => ({})) },
    );
}

const proceso = (): Proceso => {
    const actual = procesoEnCurso.getStore();

    if (actual === undefined) {
        throw new Error('Plugin nativo llamado fuera de un teléfono simulado.');
    }

    return actual;
};

vi.mock('@capacitor/core', () => ({
    registerPlugin: (nombre: string) =>
        nombre === 'BackgroundGeolocation'
            ? {
                  addWatcher: async (_opciones: unknown, alPosicion: Proceso['alPosicion']) => {
                      proceso().alPosicion = alPosicion;

                      return 'vigilante-del-escenario';
                  },
                  removeWatcher: async () => {
                      proceso().alPosicion = null;
                  },
                  openSettings: async () => {},
              }
            : pluginMudo(),
}));
vi.mock('@capacitor/network', () => ({
    Network: {
        addListener: async (_evento: string, oyente: (estado: { connected: boolean }) => void) => {
            proceso().oyentesDeRed.push(oyente);

            return { remove: async () => {} };
        },
        getStatus: async () => ({ connected: true }),
    },
}));
vi.mock('@capacitor/app', () => ({ App: pluginMudo() }));
vi.mock('@capacitor/local-notifications', () => ({ LocalNotifications: pluginMudo() }));
vi.mock('@capacitor/haptics', () => ({ Haptics: pluginMudo(), ImpactStyle: {}, NotificationType: {} }));
vi.mock('@capacitor/camera', () => ({ Camera: pluginMudo(), CameraResultType: {}, CameraSource: {} }));
```

`resources/app-terreno/escenarios/arnes/red.ts`:

```ts
/**
 * LA RED DEL TELÉFONO, programable y determinista.
 *
 * Cada petición de la app pasa por acá antes de salir al servidor real. El
 * guion decide, por número de pedido y ruta, qué le pasa:
 *
 * - `'pasa'`: llega y vuelve.
 * - `'sin-red'`: no sale del teléfono («Failed to fetch», como el WebView).
 * - `'respuesta-perdida'`: el servidor la PROCESA y la respuesta no llega. Es
 *   la que destapa duplicados.
 * - `{ estado, retryAfter }`: un 5xx (u otro estado) que contesta un proxy
 *   caído; el servidor no la ve.
 * - `{ retener }`: sale recién cuando la promesa se resuelve (red lenta).
 * - `{ retenerRespuesta }`: el servidor la procesa y la respuesta queda en el
 *   aire hasta que la promesa se resuelve (para matar la app justo ahí).
 *
 * EL 429 NO SE PROGRAMA ACÁ: sólo vale el que da el limitador real.
 */
import { fetchReal, type Proceso } from './plataforma';

export type Regla = 'pasa' | 'sin-red' | 'respuesta-perdida' | { estado: number; retryAfter?: number } | { retener: Promise<void> } | { retenerRespuesta: Promise<void> };

export interface Pedido {
    n: number;
    metodo: string;
    /** Ruta con los ids numéricos tapados: sirve de artefacto sin llevar datos. */
    ruta: string;
    resultado: number | 'sin-red' | 'respuesta-perdida' | 'proceso-muerto' | 'en-vuelo' | 'retenido';
    retryAfter: number | null;
    /** Reloj del TELÉFONO al salir (el falso, si hay). */
    alSalir: number;
}

export type Guion = (pedido: { n: number; metodo: string; ruta: string }) => Regla;

const SIN_SENAL = (): TypeError => new TypeError('Failed to fetch');
const NUNCA = (): Promise<never> => new Promise(() => {});

export class Red {
    readonly bitacora: Pedido[] = [];
    #guion: Guion = () => 'pasa';
    #cortada = false;

    /** Zona sin cobertura: nada sale. */
    cortar(): void {
        this.#cortada = true;
    }

    volver(): void {
        this.#cortada = false;
    }

    guion(guion: Guion): void {
        this.#guion = guion;
    }

    /** Las rutas que salieron, en orden, con su resultado: `POST ubicacion/lote 200`. */
    resumen(): string[] {
        return this.bitacora.map((pedido) => `${pedido.metodo} ${pedido.ruta} ${pedido.resultado}`);
    }

    async pedir(proceso: Proceso, url: string, opciones: RequestInit = {}): Promise<Response> {
        const metodo = (opciones.method ?? 'GET').toUpperCase();
        const ruta = new URL(url).pathname.replace(/^\/api\/(patrullero\/)?/, '').replace(/\d+/g, ':id');
        const pedido: Pedido = { n: this.bitacora.length + 1, metodo, ruta, resultado: 'en-vuelo', retryAfter: null, alSalir: Date.now() };

        this.bitacora.push(pedido);

        if (!proceso.vivo) {
            pedido.resultado = 'proceso-muerto';

            return NUNCA();
        }

        const regla: Regla = this.#cortada ? 'sin-red' : this.#guion({ n: pedido.n, metodo, ruta });

        if (regla === 'sin-red') {
            pedido.resultado = 'sin-red';

            throw SIN_SENAL();
        }

        if (typeof regla === 'object' && 'estado' in regla) {
            pedido.resultado = regla.estado;
            pedido.retryAfter = regla.retryAfter ?? null;

            return new Response(JSON.stringify({ message: `Error ${regla.estado}` }), {
                status: regla.estado,
                headers: {
                    'Content-Type': 'application/json',
                    ...(regla.retryAfter === undefined ? {} : { 'Retry-After': String(regla.retryAfter) }),
                },
            });
        }

        if (typeof regla === 'object' && 'retener' in regla) {
            pedido.resultado = 'retenido';
            await regla.retener;
            pedido.resultado = 'en-vuelo';

            if (!proceso.vivo) {
                pedido.resultado = 'proceso-muerto';

                return NUNCA();
            }
        }

        let respuesta: Response;
        let cuerpo: ArrayBuffer;

        try {
            // La señal de la app (`AbortSignal.timeout`) viaja tal cual.
            respuesta = await fetchReal(url, opciones);
            cuerpo = await respuesta.arrayBuffer();
        } catch (error) {
            pedido.resultado = 'sin-red';

            throw (error as Error)?.name === 'TimeoutError' || (error as Error)?.name === 'AbortError' ? error : SIN_SENAL();
        }

        if (typeof regla === 'object' && 'retenerRespuesta' in regla) {
            // El servidor YA la procesó; la respuesta viene en camino.
            pedido.resultado = 'retenido';
            await regla.retenerRespuesta;
            pedido.resultado = 'en-vuelo';
        }

        if (!proceso.vivo) {
            // El servidor la procesó, pero la app ya no existe para enterarse.
            pedido.resultado = 'proceso-muerto';

            return NUNCA();
        }

        if (regla === 'respuesta-perdida') {
            pedido.resultado = 'respuesta-perdida';

            throw SIN_SENAL();
        }

        pedido.resultado = respuesta.status;
        pedido.retryAfter = respuesta.headers.has('Retry-After') ? Number(respuesta.headers.get('Retry-After')) : null;

        return new Response(respuesta.status === 204 ? null : cuerpo, { status: respuesta.status, headers: respuesta.headers });
    }
}
```

`resources/app-terreno/escenarios/arnes/servidor.ts`:

```ts
/**
 * El servidor de verdad: se siembra y se LEE por `php artisan terreno:escenario`
 * (sólo existe en `testing`), nunca por la pantalla ni por lo que la app cree.
 */
import { execFileSync } from 'node:child_process';

/** Dónde escucha el Laravel del arnés. Lo fija `tools/escenarios-terreno/correr.sh`. */
export const BASE = (process.env.ESCENARIOS_URL ?? '').replace(/\/$/, '');

if (!/^http:\/\/(127\.0\.0\.1|localhost):\d+$/.test(BASE)) {
    throw new Error('ESCENARIOS_URL tiene que ser http://127.0.0.1:<puerto>: los escenarios sólo corren contra un servidor local y efímero.');
}

export interface Patrulla {
    usuario_id: number;
    turno_id: number;
    vehiculo_id: number;
    token: string;
}

export interface LoQueQuedo {
    turno: { id: number; estado: string };
    posiciones: Array<{ id: number; usuario_id: number | null; latitud: number; longitud: number; registrado_en: string }>;
    rondas: number;
    panicos: number;
    vehiculo: null | { id: number; ultima_lat: number | null; ultima_lng: number | null; ultima_actualizacion: string | null };
}

/** Corre el comando del arnés dentro de la aplicación y devuelve su JSON. */
function artisan<T>(...argumentos: string[]): T {
    const contenedor = process.env.ESCENARIOS_CONTENEDOR;
    const orden = ['artisan', 'terreno:escenario', ...argumentos];
    const salida = contenedor
        ? execFileSync('docker', ['exec', '-w', '/app', contenedor, 'php', ...orden], { encoding: 'utf-8' })
        : execFileSync('php', orden, { encoding: 'utf-8' });

    return JSON.parse(salida.trim().split('\n').pop() ?? '') as T;
}

export const sembrarPatrulla = (minutosDeTurno = 120): Patrulla => artisan('sembrar', `--minutos-de-turno=${minutosDeTurno}`);

export const sembrarSegundoTelefono = (turnoId: number): Patrulla => artisan('sembrar', `--segundo-telefono-de=${turnoId}`);

export const loQueQuedo = (turnoId: number): LoQueQuedo => artisan('inspeccionar', `--turno=${turnoId}`);

/** «Pasó el minuto» en el servidor, sin esperarlo. Sólo DESPUÉS de comprobar que la app respetó el 429. */
export const vencerCupo = (usuarioId: number): void => void artisan('vencer-cupo', `--usuario=${usuarioId}`);
```

`resources/app-terreno/escenarios/arnes/telefono.ts`:

```ts
/**
 * UN TELÉFONO SIMULADO: almacén que persiste, proceso que muere, red propia.
 *
 * - El ALMACÉN (`@capacitor/preferences`, que en web es `localStorage`)
 *   sobrevive a que Android mate la app.
 * - El PROCESO no: `matar()` deja sin efecto los temporizadores, las
 *   peticiones en vuelo y todo lo que estaba en memoria; `abrir()` vuelve a
 *   importar los módulos REALES de la app sobre el mismo almacén.
 * - Dos teléfonos son dos instancias: cada una con su almacén, su red y su
 *   copia de los módulos. Todo lo que hace un teléfono corre dentro de
 *   `hacer()`, que es lo que le dice a la plataforma doblada de quién es la
 *   llamada.
 */
import { AsyncResource } from 'node:async_hooks';
import { vi } from 'vitest';
import { procesoEnCurso, type Almacen, type Proceso } from './plataforma';
import { Red } from './red';
import { BASE, type Patrulla } from './servidor';

type Api = typeof import('../../api.js');
type Nativo = typeof import('../../terreno-nativo.js');
type Turno = typeof import('../../turno.js');
type Sincronizacion = import('../../terreno-nativo.js').ResultadoDeSincronizacion;

class AlmacenDelTelefono implements Almacen {
    readonly datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.datos.has(clave) ? (this.datos.get(clave) as string) : null;
    }

    setItem(clave: string, valor: string): void {
        this.datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.datos.delete(clave);
    }
}

/** El almacén de un proceso muerto: lo que escriba ya no llega al disco. */
const almacenDeNadie: Almacen = { getItem: () => null, setItem: () => {}, removeItem: () => {} };

export interface PuntoDelGps {
    latitud: number;
    longitud: number;
    /** Hora de captura según el reloj del teléfono, en ms. */
    en: number;
}

/** Los teléfonos encendidos en el caso en curso: `limpieza.ts` los apaga y, si falló, vuelca su bitácora. */
export const encendidos: Telefono[] = [];

export class Telefono {
    readonly red = new Red();
    readonly almacen = new AlmacenDelTelefono();
    api!: Api;
    nativo!: Nativo;
    turno!: Turno;
    /** Lo que el vaciado automático le fue contando a la pantalla. */
    sincronizaciones: Sincronizacion[] = [];
    #proceso: Proceso | null = null;

    private constructor(readonly patrulla: Patrulla) {}

    /** Un teléfono con la app instalada, la sesión iniciada y el GPS del turno andando. */
    static async encender(patrulla: Patrulla): Promise<Telefono> {
        const telefono = new Telefono(patrulla);

        encendidos.push(telefono);
        await telefono.abrir();
        await telefono.hacer(() => telefono.api.guardarToken(patrulla.token));

        return telefono;
    }

    /** Corre algo «dentro» de este teléfono. */
    hacer<T>(accion: () => T): T {
        if (this.#proceso === null) {
            throw new Error('La app de este teléfono está cerrada: falta abrir().');
        }

        return procesoEnCurso.run(this.#proceso, accion);
    }

    /** Abre la app: módulos recién importados, mismo almacén. */
    async abrir(): Promise<void> {
        const proceso: Proceso = {
            vivo: true,
            window: {
                localStorage: this.almacen,
                Capacitor: { isNativePlatform: () => true },
                __SERVIDOR_TERRENO__: BASE,
                addEventListener(): void {},
                removeEventListener(): void {},
            },
            alPosicion: null,
            oyentesDeRed: [],
            temporizadores: new Set(),
            pedir: (url, opciones) => this.red.pedir(proceso, url, opciones),
        };

        this.#proceso = proceso;
        this.sincronizaciones = [];

        await this.hacer(async () => {
            vi.resetModules();
            this.api = await import('../../api.js');
            this.nativo = await import('../../terreno-nativo.js');
            this.turno = await import('../../turno.js');

            await this.nativo.iniciarGpsDeFondo();
            this.nativo.sincronizarCuandoSePueda((resultado: Sincronizacion) => {
                this.sincronizaciones.push(resultado);
            });
        });

        await this.reposo();
    }

    /** Android mata la app: sin aviso, con lo que hubiera en vuelo. */
    matar(): void {
        const proceso = this.#proceso;

        if (proceso === null) {
            return;
        }

        proceso.vivo = false;
        proceso.window.localStorage = almacenDeNadie;

        for (const id of proceso.temporizadores) {
            clearTimeout(id as ReturnType<typeof setTimeout>);
        }

        this.#proceso = null;
    }

    /** El plugin del GPS entrega una posición. */
    async gps(punto: PuntoDelGps): Promise<void> {
        await this.hacer(async () => {
            const alPosicion = this.#proceso?.alPosicion;

            if (!alPosicion) {
                throw new Error('El GPS de fondo no está vigilando en este teléfono.');
            }

            await alPosicion({ latitude: punto.latitud, longitude: punto.longitud, time: punto.en });
        });
    }

    /** Android avisa que volvió (o se fue) la red. */
    async avisarRed(conectado: boolean): Promise<void> {
        this.hacer(() => {
            for (const oyente of this.#proceso?.oyentesDeRed ?? []) {
                oyente({ connected: conectado });
            }
        });

        await this.reposo();
    }

    /** Pasa el tiempo en el teléfono (temporizadores falsos) y espera a que la app se quede quieta. */
    async pasan(ms: number): Promise<void> {
        await this.hacer(() => vi.advanceTimersByTimeAsync(ms));
        await this.reposo();
    }

    /**
     * Espera a que la app termine lo que estaba haciendo en la red.
     *
     * No es una espera fija: da vueltas al bucle de eventos REAL hasta que no
     * queda ninguna petición en vuelo y la bitácora dejó de crecer durante
     * varias vueltas seguidas.
     */
    async reposo(): Promise<void> {
        let quietas = 0;
        let vistos = -1;

        while (quietas < 8) {
            await new Promise<void>((resolver) => setImmediate(resolver));

            const enVuelo = this.red.bitacora.some((pedido) => pedido.resultado === 'en-vuelo');
            const total = this.red.bitacora.length;

            quietas = !enVuelo && total === vistos ? quietas + 1 : 0;
            vistos = total;
        }
    }
}

/**
 * Temporizadores falsos del TELÉFONO, atados a su proceso.
 *
 * `setTimeout` falso corre las devoluciones desde quien adelanta el reloj, no
 * desde quien las programó: sin atarlas, el reintento de un teléfono correría
 * «dentro» de otro. Y un proceso muerto no puede disparar nada.
 */
export function relojDeTelefono(ahora: Date | number = Date.now()): void {
    vi.useFakeTimers({ now: ahora, toFake: ['setTimeout', 'clearTimeout', 'setInterval', 'clearInterval', 'Date'] });

    const programar = globalThis.setTimeout;

    globalThis.setTimeout = ((devolucion: (...a: unknown[]) => void, ms?: number, ...resto: unknown[]) => {
        const proceso = procesoEnCurso.getStore();
        const atada = AsyncResource.bind((...a: unknown[]) => {
            if (proceso === undefined || proceso.vivo) {
                devolucion(...a);
            }
        });
        const id = programar(atada, ms, ...resto);

        proceso?.temporizadores.add(id);

        return id;
    }) as typeof setTimeout;
}
```

`resources/app-terreno/escenarios/arnes/recorrido.ts`:

```ts
import type { Telefono } from './telefono';

const SEGUNDO = 1000;

/** La hora de un punto como la guarda el servidor: al segundo, en UTC. */
export const alSegundo = (ms: number): string => new Date(Math.floor(ms / SEGUNDO) * SEGUNDO).toISOString().replace('.000Z', 'Z');

/**
 * El GPS entrega `cuantos` puntos repartidos en `duranteMs`, terminando ahora.
 * Devuelve las horas de captura en el orden en que salieron del plugin.
 */
export async function recorrer(telefono: Telefono, cuantos: number, duranteMs: number, desfaseMs = 0): Promise<string[]> {
    const inicio = Date.now() - duranteMs;
    const capturados: string[] = [];

    for (let n = 0; n < cuantos; n++) {
        const en = inicio + Math.round((n * duranteMs) / cuantos) + desfaseMs;

        capturados.push(alSegundo(en));
        await telefono.gps({ latitud: -34.06 - n / 100_000, longitud: -70.72, en });
    }

    return capturados;
}

/** Cada lectura guardada, como texto comparable: hora, latitud y longitud. */
export const lecturas = (posiciones: Array<{ registrado_en: string; latitud: number; longitud: number }>): string[] =>
    posiciones.map((p) => `${p.registrado_en}|${p.latitud}|${p.longitud}`);

/** Una compuerta: una promesa y la función que la abre. */
export function compuerta(): { espera: Promise<void>; abrir: () => void } {
    let abrir: () => void = () => {};
    const espera = new Promise<void>((resolver) => {
        abrir = resolver;
    });

    return { espera, abrir };
}
```

`resources/app-terreno/escenarios/arnes/limpieza.ts` (el volcado va en `afterEach` y la escritura en `onTestFailed` porque Vitest corre `afterEach` ANTES que `onTestFailed`: al revés, la bitácora salía vacía):

```ts
/**
 * Entre un caso y el siguiente no queda nada vivo: se matan los teléfonos, se
 * devuelve el reloj real y, si el caso FALLÓ, queda como artefacto la secuencia
 * de peticiones de cada teléfono (método, ruta sin ids y resultado; nunca
 * cuerpos, coordenadas ni tokens).
 */
import { mkdirSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { afterEach, beforeEach, vi } from 'vitest';
import { encendidos } from './telefono';

/** La bitácora del caso que acaba de terminar: `afterEach` corre ANTES que `onTestFailed`. */
let bitacoraDelCaso: string[] = [];

beforeEach(({ task, onTestFailed }) => {
    bitacoraDelCaso = [];

    onTestFailed(() => {
        const carpeta = process.env.ESCENARIOS_SALIDA;

        // Un `it.fails` que falla está haciendo lo que se espera: no deja artefacto.
        if (!carpeta || task.fails) {
            return;
        }

        mkdirSync(carpeta, { recursive: true });

        const nombre = `${task.file.name.split('/').pop()}--${task.name}`.replace(/[^\p{L}\p{N}.-]+/gu, '_').slice(0, 140);

        writeFileSync(join(carpeta, `${nombre}.bitacora.txt`), `${bitacoraDelCaso.join('\n')}\n`);
    });
});

afterEach(() => {
    bitacoraDelCaso = encendidos.flatMap((telefono, indice) => [
        `# teléfono ${indice + 1}`,
        ...telefono.red.bitacora.map((p) => `${p.n}\t${p.metodo}\t${p.ruta}\t${p.resultado}${p.retryAfter === null ? '' : `\tretry-after=${p.retryAfter}`}`),
    ]);

    for (const telefono of encendidos.splice(0)) {
        telefono.matar();
    }

    vi.useRealTimers();
});
```

`vitest.escenarios.config.ts`:

```ts
/*
 * Escenarios de terreno: los módulos REALES de la app contra un Laravel REAL.
 *
 * Config aparte de `vitest.config.ts` a propósito: necesitan un servidor
 * levantado (`tools/escenarios-terreno/correr.sh`) y no pueden colarse en
 * `npm run test:js`, que corre sin base ni Redis. Un archivo a la vez y cero
 * reintentos: comparten servidor, y un escenario que pasa «a la segunda» es
 * un defecto de carrera que este arnés existe para destapar.
 */
import { defineConfig } from 'vitest/config';

export default defineConfig({
    cacheDir: process.env.ESCENARIOS_CACHE ?? 'node_modules/.vite-escenarios',
    test: {
        environment: 'node',
        env: { TZ: 'America/Santiago' },
        include: ['resources/app-terreno/escenarios/**/*.escenario.ts'],
        setupFiles: ['resources/app-terreno/escenarios/arnes/plataforma.ts', 'resources/app-terreno/escenarios/arnes/limpieza.ts'],
        fileParallelism: false,
        retry: 0,
        testTimeout: 60_000,
        hookTimeout: 60_000,
        restoreMocks: false,
    },
});
```

`tools/escenarios-terreno/correr.sh` (después de crearlo: `chmod +x tools/escenarios-terreno/correr.sh`):

```bash
#!/usr/bin/env bash
# Escenarios de terreno: levanta un Laravel EFÍMERO, corre los escenarios de
# resources/app-terreno/escenarios/ contra él y lo apaga. docs/escenarios-de-terreno.md
#
# Uso: tools/escenarios-terreno/correr.sh [argumentos de vitest...]
#   p. ej. tools/escenarios-terreno/correr.sh resources/app-terreno/escenarios/03
#
# Dos modos, el mismo servidor (`artisan serve --no-reload`, entorno `testing`):
#   - en el CI (`CI` definido): PHP del runner; la base y Redis son los servicios del job.
#   - en la máquina de desarrollo: contenedores propios (MariaDB en memoria, Redis y
#     la app), con nombre único por corrida, que se borran al terminar.
# En ambos la configuración viaja SÓLO por variables de entorno -el árbol no puede
# tener un `.env`, y este script nunca crea uno-, el puerto es uno LIBRE elegido al
# arrancar y el diagnóstico queda en storage/logs/escenarios-terreno/ (o en
# $ESCENARIOS_SALIDA).
set -euo pipefail

RAIZ="$(cd "$(dirname "$0")/../.." && pwd)"
cd "$RAIZ"

SALIDA="${ESCENARIOS_SALIDA:-$RAIZ/storage/logs/escenarios-terreno}"
IMAGEN="${ESCENARIOS_IMAGEN:-seguridad-graneros-app}"
SUBRED="${ESCENARIOS_SUBRED:-10.250.79.0/24}"
CORRIDA="esc-$$-$(date +%s)"
RED="$CORRIDA-red"; BD="$CORRIDA-db"; REDIS="$CORRIDA-redis"; APP="$CORRIDA-app"
PID_SERVIDOR=""

# Con un `.env` en el árbol el servidor heredaría lo que traiga (otra base, un
# mínimo de versión, credenciales de desarrollo). Sólo se mira si existe: no se lee.
if [ -e .env ]; then
  echo "Hay un .env en este árbol: los escenarios corren desde un árbol sin .env (un worktree limpio)." >&2
  exit 2
fi

rm -rf "$SALIDA"; mkdir -p "$SALIDA"

puerto_libre() {
  node -e 'const s=require("net").createServer();s.listen(0,"127.0.0.1",()=>{console.log(s.address().port);s.close()})'
}

azar() { head -c "$1" /dev/urandom | od -An -tx1 | tr -d ' \n'; }

limpiar() {
  local codigo=$?
  if [ -n "$PID_SERVIDOR" ]; then kill "$PID_SERVIDOR" 2>/dev/null || true; fi
  if [ -z "${CI:-}" ]; then
    if [ "$codigo" -ne 0 ]; then docker logs --tail 200 "$APP" > "$SALIDA/contenedor-app.log" 2>&1 || true; fi
    docker rm -f "$APP" "$BD" "$REDIS" >/dev/null 2>&1 || true
    docker network rm "$RED" >/dev/null 2>&1 || true
  fi
  if [ "$codigo" -ne 0 ]; then cp "$RAIZ/storage/logs/laravel.log" "$SALIDA/laravel.log" 2>/dev/null || true; fi
  exit "$codigo"
}
trap limpiar EXIT

# Espera ACOTADA a una condición (no un sueño fijo): hasta 120 sondeos de medio segundo.
esperar_arriba() {
  local _
  for _ in $(seq 1 120); do
    if curl -fsS -o /dev/null "http://127.0.0.1:${PUERTO}/up" 2>/dev/null; then return 0; fi
    if [ -z "${CI:-}" ] && [ "$(docker inspect -f '{{.State.Running}}' "$APP" 2>/dev/null)" != true ]; then break; fi
    if [ -n "${CI:-}" ] && ! kill -0 "$PID_SERVIDOR" 2>/dev/null; then break; fi
    sleep 0.5
  done
  echo "El servidor de escenarios no respondió en http://127.0.0.1:${PUERTO}/up" >&2
  return 1
}

PUERTO="$(puerto_libre)"
export ESCENARIOS_URL="http://127.0.0.1:${PUERTO}" ESCENARIOS_SALIDA="$SALIDA"

# La configuración del servidor, igual en los dos modos. Nada de esto es un secreto
# real: son valores de una corrida que muere con ella.
export APP_ENV="${APP_ENV:-testing}"
[ "$APP_ENV" = testing ] || { echo "APP_ENV tiene que ser «testing» (es «$APP_ENV»): el arnés no corre en otro entorno." >&2; exit 2; }
export APP_KEY="${APP_KEY:-base64:$(head -c 32 /dev/urandom | base64)}"
export APP_DEBUG=false APP_URL="$ESCENARIOS_URL"
export DB_CONNECTION=mariadb CACHE_STORE=redis QUEUE_CONNECTION=redis BROADCAST_CONNECTION=null MAIL_MAILER=array
export PRIVACIDAD_SISTEMA=seguridad PRIVACIDAD_DISCO_EVIDENCIA=privado
export DEMO_USER_PASSWORD="${DEMO_USER_PASSWORD:-$(azar 12)}"
export PHP_CLI_SERVER_WORKERS=4

if [ -n "${CI:-}" ]; then
  php artisan migrate:fresh --force --seed > "$SALIDA/migracion.log" 2>&1
  php artisan serve --host=127.0.0.1 --port="$PUERTO" --no-reload > "$SALIDA/servidor.log" 2>&1 &
  PID_SERVIDOR=$!
  esperar_arriba
else
  [ -f vendor/autoload.php ] || { echo "Falta vendor/: composer install" >&2; exit 2; }
  [ -x node_modules/.bin/vitest ] || { echo "Falta node_modules/: npm ci" >&2; exit 2; }
  libre=$(awk '/MemAvailable/ {print int($2/1048576)}' /proc/meminfo)
  [ "$libre" -ge "${ESCENARIOS_MIN_GB:-6}" ] || { echo "Solo ${libre} GB de memoria disponibles: se aborta para no tumbar la máquina." >&2; exit 75; }

  export DB_HOST=db DB_PORT=3306 DB_DATABASE=sistema_escenarios DB_USERNAME=sistema DB_PASSWORD="$(azar 12)"
  export REDIS_HOST=redis REDIS_PASSWORD=

  docker network create --subnet "$SUBRED" "$RED" >/dev/null
  docker run -d --name "$BD" --network "$RED" --network-alias db --memory 1g --tmpfs /var/lib/mysql:rw,size=1g \
    -e MARIADB_ROOT_PASSWORD="$DB_PASSWORD" -e MARIADB_DATABASE="$DB_DATABASE" -e MARIADB_USER="$DB_USERNAME" -e MARIADB_PASSWORD="$DB_PASSWORD" \
    mariadb:11 >/dev/null
  docker run -d --name "$REDIS" --network "$RED" --network-alias redis --memory 256m redis:7-alpine >/dev/null
  for _ in $(seq 1 120); do
    docker exec "$BD" healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1 && break; sleep 0.5
  done
  # Sin el entrypoint de la imagen. Lo mismo que el CI: migrar, sembrar y `artisan serve`.
  # `-e VARIABLE` sin valor la copia del entorno de este script.
  docker run -d --name "$APP" --network "$RED" --memory 2g -u "$(id -u):$(id -g)" \
    -p "127.0.0.1:${PUERTO}:8000" -v "$RAIZ":/app -w /app \
    -e HOME=/tmp -e XDG_CONFIG_HOME=/tmp/.config -e XDG_DATA_HOME=/tmp/.data \
    -e APP_ENV -e APP_KEY -e APP_DEBUG -e APP_URL -e DB_CONNECTION -e DB_HOST -e DB_PORT -e DB_DATABASE -e DB_USERNAME -e DB_PASSWORD \
    -e REDIS_HOST -e REDIS_PASSWORD -e CACHE_STORE -e QUEUE_CONNECTION -e BROADCAST_CONNECTION -e MAIL_MAILER \
    -e PRIVACIDAD_SISTEMA -e PRIVACIDAD_DISCO_EVIDENCIA -e DEMO_USER_PASSWORD -e PHP_CLI_SERVER_WORKERS \
    --entrypoint sh "$IMAGEN" -c '
      php artisan optimize:clear >/dev/null \
      && php artisan migrate:fresh --force --seed \
      && exec php artisan serve --host=0.0.0.0 --port=8000 --no-reload
    ' >/dev/null
  export ESCENARIOS_CONTENEDOR="$APP"
  esperar_arriba
fi

npx vitest run --config vitest.escenarios.config.ts --reporter=default --reporter=json --outputFile.json="$SALIDA/resultado.json" "$@"
```

**Paso 4 — el escenario 1, completo (crear `resources/app-terreno/escenarios/01-vuelta-tras-40-min.escenario.ts`):**

```ts
/**
 * ESCENARIO 1 — La patrulla vuelve tras 40 minutos sin cobertura.
 *
 * Quinientos puntos del recorrido en la cola (el tope de la app). Al volver la
 * red llegan TODOS, ninguno repetido, en el orden en que se capturaron, y
 * «Cerrar turno» -pulsado con el rastro todavía saliendo- cierra.
 */
import { beforeEach, describe, expect, it } from 'vitest';
import { lecturas, recorrer } from './arnes/recorrido';
import { loQueQuedo, sembrarPatrulla } from './arnes/servidor';
import { relojDeTelefono, Telefono } from './arnes/telefono';

const MINUTO = 60_000;

beforeEach(() => relojDeTelefono());

describe('vuelta tras 40 minutos sin red con 500 puntos en cola', () => {
    it('llegan todos, una vez cada uno y en orden de captura; cerrar turno funciona durante el vaciado', async () => {
        const patrulla = sembrarPatrulla();
        const telefono = await Telefono.encender(patrulla);

        // Zona sin cobertura: el GPS entrega 500 posiciones, una cada 4,8 s.
        telefono.red.cortar();
        const capturados = await recorrer(telefono, 500, 40 * MINUTO);

        expect(await telefono.hacer(() => telefono.api.leerCola())).toHaveLength(500);
        expect(loQueQuedo(patrulla.turno_id).posiciones).toHaveLength(0);

        // Vuelve la señal y, con el vaciado en marcha, el patrullero cierra el turno.
        telefono.red.volver();
        telefono.red.bitacora.length = 0;

        const vaciado = telefono.avisarRed(true);
        const cierre = telefono.hacer(() => {
            // El patrullero anota el odómetro: el servidor lo exige en un móvil motorizado.
            telefono.turno.escribir({ odometroFinal: '45210' });

            return telefono.turno.cerrarTurno();
        });

        await Promise.all([vaciado, cierre]);
        await telefono.reposo();

        const quedo = loQueQuedo(patrulla.turno_id);

        // Todos, y ninguno repetido.
        expect(quedo.posiciones).toHaveLength(500);
        expect(new Set(lecturas(quedo.posiciones)).size).toBe(500);
        // En el orden en que se capturaron (el orden de llegada es el de `id`).
        expect(quedo.posiciones.map((p) => p.registrado_en)).toEqual(capturados);
        // El rastro salió en cinco lotes, sin un solo 429, y el cierre entró después.
        expect(telefono.red.resumen().filter((linea) => linea.includes('ubicacion'))).toEqual(Array(5).fill('POST ubicacion/lote 200'));
        expect(telefono.red.resumen().some((linea) => linea.endsWith(' 429'))).toBe(false);
        expect(telefono.red.resumen().at(-1)).toBe('POST turno/cerrar 200');
        expect(quedo.turno.estado).toBe('cerrado');
        // Cerrado el turno, el teléfono quedó sin sesión y sin cola.
        expect(await telefono.hacer(() => telefono.api.token())).toBeNull();
        expect(await telefono.hacer(() => telefono.api.leerCola())).toHaveLength(0);
    });
});
```

**Paso 5 — verificación (uno por uno, cada uno debe terminar en `exit=0`):**

```bash
bash "$S/verificar.sh" escenarios-de-terreno 2 'npx vitest run resources/app-terreno/escenarios/arnes/candado.test.ts'
bash "$S/verificar.sh" escenarios-de-terreno 2 'bash -n tools/escenarios-terreno/correr.sh && test -x tools/escenarios-terreno/correr.sh'
bash "$S/verificar.sh" escenarios-de-terreno 2 'tools/escenarios-terreno/correr.sh resources/app-terreno/escenarios/01'
bash "$S/verificar.sh" escenarios-de-terreno 2 'npx tsc --noEmit'
bash "$S/verificar.sh" escenarios-de-terreno 2 'test -z "$(docker ps -a --filter name=esc- --format "{{.Names}}")" && test ! -e .env'
```

**Paso 6 — commit:**

```bash
git add -- resources/app-terreno/escenarios vitest.escenarios.config.ts tools/escenarios-terreno/correr.sh
git commit --only -m "test(app-terreno): arnés de escenarios contra un Laravel real y vuelta tras 40 minutos sin red" -- resources/app-terreno/escenarios vitest.escenarios.config.ts tools/escenarios-terreno/correr.sh
```

**Criterios de aceptación:**

- `candado.test.ts` pasa sus 7 casos; el escenario 1 pasa contra el servidor real.
- Tras la corrida no queda ningún contenedor `esc-*`, ninguna red `esc-*` ni ningún `.env`.
- `vitest.config.ts`, `package.json`, `tsconfig.json` y todo `resources/app-terreno/` fuera de `escenarios/` quedan sin tocar. No se agrega ninguna dependencia.

## Tarea 3: los escenarios que deben pasar hoy — 429 y 5xx (3), dos teléfonos (6) y pánico durante el vaciado (7)

**Archivos (todos nuevos):**

- `resources/app-terreno/escenarios/03-cupo-y-caida.escenario.ts`
- `resources/app-terreno/escenarios/06-dos-telefonos.escenario.ts`
- `resources/app-terreno/escenarios/07-panico-durante-el-vaciado.escenario.ts`

**Contrato (lo que afirma cada uno, leído en la base):**

- **3 — 429 y 5xx a mitad del vaciado.** Un 503 de la red deja los 250 puntos en la cola y nada en la base; al minuto la app vuelve sola, entra el primer lote y el segundo recibe el **429 del limitador real** con `Retry-After` entre 1 y 60; quedan 150 en la cola y 100 en la base; hasta un segundo antes de lo pedido no sale ni una petición de rastro; vencido el cupo, la app termina sola: los 250 puntos, una vez cada uno y en orden.
- **6 — dos teléfonos en el mismo móvil.** (a) Vaciando a la vez 150 puntos cada uno, de los mismos 150 segundos, quedan los 300 (150 por teléfono). (b) Con el cupo de lotes del conductor agotado, su lote recibe 429 y conserva sus 120 puntos, mientras los dos lotes del acompañante entran. (c) Un lote atrasado del conductor no pisa la posición en vivo que el acompañante reportó «ahora».
- **7 — pánico durante el vaciado.** Con el segundo lote detenido en el aire, el pánico (dos toques) es la siguiente petición que sale, responde 201 y crea un incidente cuando en la base sólo hay 100 de los 500 puntos; al terminar el vaciado hay 500 puntos y sigue habiendo UN pánico.

**Estos tres pasan desde el primer intento: no hay rojo que registrar.** Caracterizan lo que el sistema ya hace. En el ensayo se los vio fallar sólo por errores del propio escenario mientras se escribían (el 7, por una espera que no terminaba; el 6b, por una bitácora sin limpiar). **No se ensayó revertir en la app o en el servidor el arreglo que cada uno protege** para verlo fallar por esa causa: queda para la revisión (por ejemplo, con el rastro de a un punto por petición el 3 no puede terminar en cinco peticiones, y sin el envío directo del pánico el 7 no ve `POST panico` en tercer lugar).

**Aviso sobre el caso 6a y el plan `rastro-seguimiento`.** Con las Tareas 1 a 3 de ese plan aplicadas (ensayado sobre su rama, `47aee38a`), este caso falla: uno de los dos lotes simultáneos recibe 500 (MariaDB 1020 en el `upsert`). Si `<<BASE>>` ya trae ese plan y el caso falla así, **no se toca el escenario**: se escribe `bloqueo.md` con la bitácora y el `laravel.log`, porque el defecto es de ese plan.

**Paso 1 — los escenarios, completos.**

`resources/app-terreno/escenarios/03-cupo-y-caida.escenario.ts`:

```ts
/**
 * ESCENARIO 3 — 503 y 429 a mitad del vaciado.
 *
 * El 503 lo contesta la red (un proxy caído); el 429 lo da EL LIMITADOR REAL
 * del servidor, con su `Retry-After`. La cola queda entera, la app no vuelve a
 * mandar rastro antes de lo que pidió el servidor y, cuando vuelve, termina
 * sin huecos ni repetidos.
 */
import { beforeEach, describe, expect, it } from 'vitest';
import { fetchReal } from './arnes/plataforma';
import { lecturas, recorrer } from './arnes/recorrido';
import { BASE, loQueQuedo, sembrarPatrulla, vencerCupo } from './arnes/servidor';
import { relojDeTelefono, Telefono } from './arnes/telefono';

const SEGUNDO = 1000;
const MINUTO = 60 * SEGUNDO;

beforeEach(() => relojDeTelefono());

const delRastro = (telefono: Telefono): string[] => telefono.red.resumen().filter((linea) => linea.includes('ubicacion'));

describe('429 y 5xx a mitad del vaciado', () => {
    it('respeta el Retry-After del servidor y no pierde ni repite ningún punto', async () => {
        const patrulla = sembrarPatrulla();
        const telefono = await Telefono.encender(patrulla);

        telefono.red.cortar();
        const capturados = await recorrer(telefono, 250, 20 * MINUTO);

        // El cupo real del lote es de 30 por minuto. Se gastan 29 con pedidos
        // REALES que el servidor cuenta y rechaza por forma (422): no guardan nada.
        for (let n = 0; n < 29; n++) {
            const gastado = await fetchReal(`${BASE}/api/patrullero/ubicacion/lote`, {
                method: 'POST',
                headers: { Accept: 'application/json', 'Content-Type': 'application/json', Authorization: `Bearer ${patrulla.token}` },
                body: '{}',
            });

            expect(gastado.status).toBe(422);
        }

        // Vuelve la red, pero el primer lote choca con un proxy caído.
        telefono.red.volver();
        telefono.red.bitacora.length = 0;
        telefono.red.guion(({ n }) => (n === 1 ? { estado: 503 } : 'pasa'));

        await telefono.avisarRed(true);

        expect(delRastro(telefono)).toEqual(['POST ubicacion/lote 503']);
        expect(await telefono.hacer(() => telefono.api.leerCola())).toHaveLength(250);
        expect(loQueQuedo(patrulla.turno_id).posiciones).toHaveLength(0);

        // Sin `Retry-After`, la app vuelve sola al minuto: el primer lote entra
        // (es el número 30 del cupo) y el segundo recibe el 429 DEL SERVIDOR.
        await telefono.pasan(MINUTO);

        expect(delRastro(telefono)).toEqual(['POST ubicacion/lote 503', 'POST ubicacion/lote 200', 'POST ubicacion/lote 429']);

        const rechazo = telefono.red.bitacora.at(-1)!;
        const pidioEsperar = rechazo.retryAfter!;

        expect(pidioEsperar).toBeGreaterThan(0);
        expect(pidioEsperar).toBeLessThanOrEqual(60);
        expect(await telefono.hacer(() => telefono.api.leerCola())).toHaveLength(150);
        expect(loQueQuedo(patrulla.turno_id).posiciones).toHaveLength(100);

        // Hasta un segundo antes de lo pedido, ni una petición de rastro.
        await telefono.pasan(pidioEsperar * SEGUNDO - SEGUNDO);

        expect(delRastro(telefono)).toHaveLength(3);

        // «Pasó el minuto» también en el servidor (sin esperarlo de verdad).
        vencerCupo(patrulla.usuario_id);
        await telefono.pasan(2 * SEGUNDO);

        expect(delRastro(telefono).slice(3)).toEqual(['POST ubicacion/lote 200', 'POST ubicacion/lote 200']);
        expect(await telefono.hacer(() => telefono.api.leerCola())).toHaveLength(0);

        const quedo = loQueQuedo(patrulla.turno_id);

        expect(quedo.posiciones.map((p) => p.registrado_en)).toEqual(capturados);
        expect(new Set(lecturas(quedo.posiciones)).size).toBe(250);
    });
});
```

`resources/app-terreno/escenarios/06-dos-telefonos.escenario.ts`:

```ts
/**
 * ESCENARIO 6 — Conductor y acompañante, cada uno con su teléfono, en el mismo móvil.
 */
import { beforeEach, describe, expect, it } from 'vitest';
import { fetchReal } from './arnes/plataforma';
import { alSegundo } from './arnes/recorrido';
import { BASE, loQueQuedo, sembrarPatrulla, sembrarSegundoTelefono } from './arnes/servidor';
import { relojDeTelefono, Telefono } from './arnes/telefono';

const SEGUNDO = 1000;
const MINUTO = 60 * SEGUNDO;

beforeEach(() => relojDeTelefono());

/** `cuantos` puntos, uno cada 5 s, terminando hace `hastaHaceMs`; cada teléfono en su propia longitud. */
async function recorrerCon(telefono: Telefono, cuantos: number, longitud: number, hastaHaceMs: number): Promise<void> {
    const fin = Math.floor((Date.now() - hastaHaceMs) / SEGUNDO) * SEGUNDO;

    for (let n = 0; n < cuantos; n++) {
        await telefono.gps({ latitud: -34.06 - n / 100_000, longitud, en: fin - (cuantos - 1 - n) * 5 * SEGUNDO });
    }
}

describe('dos teléfonos en el mismo móvil', () => {
    it('vaciando a la vez se conservan las lecturas de ambos, también las del mismo segundo', async () => {
        const conductor = sembrarPatrulla();
        const acompanante = sembrarSegundoTelefono(conductor.turno_id);
        const [uno, dos] = [await Telefono.encender(conductor), await Telefono.encender(acompanante)];

        uno.red.cortar();
        dos.red.cortar();
        // Los mismos 150 segundos en los dos teléfonos.
        await recorrerCon(uno, 150, -70.72, 5 * MINUTO);
        await recorrerCon(dos, 150, -70.73, 5 * MINUTO);

        uno.red.volver();
        dos.red.volver();
        await Promise.all([uno.avisarRed(true), dos.avisarRed(true)]);
        await Promise.all([uno.reposo(), dos.reposo()]);

        const quedo = loQueQuedo(conductor.turno_id);

        expect(quedo.posiciones).toHaveLength(300);
        expect(quedo.posiciones.filter((p) => p.longitud === -70.72)).toHaveLength(150);
        expect(quedo.posiciones.filter((p) => p.longitud === -70.73)).toHaveLength(150);
        expect(new Set(quedo.posiciones.map((p) => p.registrado_en)).size).toBe(150);
    });

    it('cada teléfono gasta su propio cupo: el 429 de uno no frena al otro', async () => {
        const conductor = sembrarPatrulla();
        const acompanante = sembrarSegundoTelefono(conductor.turno_id);
        const [uno, dos] = [await Telefono.encender(conductor), await Telefono.encender(acompanante)];

        uno.red.cortar();
        dos.red.cortar();
        await recorrerCon(uno, 120, -70.72, 5 * MINUTO);
        await recorrerCon(dos, 120, -70.73, 5 * MINUTO);

        // El conductor agota SU cupo de lotes (30 por minuto) con pedidos reales.
        for (let n = 0; n < 30; n++) {
            await fetchReal(`${BASE}/api/patrullero/ubicacion/lote`, {
                method: 'POST',
                headers: { Accept: 'application/json', 'Content-Type': 'application/json', Authorization: `Bearer ${conductor.token}` },
                body: '{}',
            });
        }

        uno.red.volver();
        dos.red.volver();
        uno.red.bitacora.length = 0;
        dos.red.bitacora.length = 0;
        await Promise.all([uno.avisarRed(true), dos.avisarRed(true)]);

        expect(uno.red.resumen().filter((l) => l.includes('ubicacion'))).toEqual(['POST ubicacion/lote 429']);
        expect(dos.red.resumen().filter((l) => l.includes('ubicacion'))).toEqual(['POST ubicacion/lote 200', 'POST ubicacion/lote 200']);
        expect(await uno.hacer(() => uno.api.leerCola())).toHaveLength(120);
        expect(loQueQuedo(conductor.turno_id).posiciones.filter((p) => p.longitud === -70.73)).toHaveLength(120);
    });

    it('el lote atrasado de un teléfono no pisa la posición en vivo que mandó el otro', async () => {
        const conductor = sembrarPatrulla();
        const acompanante = sembrarSegundoTelefono(conductor.turno_id);
        const [uno, dos] = [await Telefono.encender(conductor), await Telefono.encender(acompanante)];

        // El conductor guarda sin señal un tramo de hace 10 a 5 minutos.
        uno.red.cortar();
        await recorrerCon(uno, 60, -70.72, 5 * MINUTO);

        // El acompañante, con señal, reporta AHORA.
        const ahora = Date.now();

        await dos.gps({ latitud: -34.1, longitud: -70.73, en: ahora });

        uno.red.volver();
        await uno.avisarRed(true);

        const quedo = loQueQuedo(conductor.turno_id);

        expect(quedo.posiciones).toHaveLength(61);
        expect(quedo.vehiculo).toMatchObject({ ultima_lat: -34.1, ultima_lng: -70.73, ultima_actualizacion: alSegundo(ahora) });
    });
});
```

`resources/app-terreno/escenarios/07-panico-durante-el-vaciado.escenario.ts`:

```ts
/**
 * ESCENARIO 7 — Pánico mientras salen 500 puntos del recorrido.
 *
 * El pánico es la SIGUIENTE petición que sale del teléfono, sin esperar a que
 * termine el rastro, y crea un solo incidente.
 */
import { beforeEach, describe, expect, it } from 'vitest';
import { recorrer } from './arnes/recorrido';
import { loQueQuedo, sembrarPatrulla } from './arnes/servidor';
import { relojDeTelefono, Telefono } from './arnes/telefono';

const MINUTO = 60_000;

beforeEach(() => relojDeTelefono());

describe('pánico durante el vaciado', () => {
    it('entra primero, no espera al rastro y crea un solo incidente', async () => {
        const patrulla = sembrarPatrulla();
        const telefono = await Telefono.encender(patrulla);

        telefono.red.cortar();
        await recorrer(telefono, 500, 40 * MINUTO);

        // Vuelve la red; el segundo lote queda detenido en el aire (red lenta).
        let soltar: () => void = () => {};
        const redLenta = new Promise<void>((resolver) => {
            soltar = resolver;
        });

        telefono.red.volver();
        telefono.red.bitacora.length = 0;
        telefono.red.guion(({ n }) => (n === 2 ? { retener: redLenta } : 'pasa'));

        await telefono.avisarRed(true);

        expect(telefono.red.resumen()).toEqual(['POST ubicacion/lote 200', 'POST ubicacion/lote retenido']);

        // Dos toques: el primero arma, el segundo confirma.
        await telefono.hacer(() => telefono.turno.panico());
        await telefono.hacer(() => telefono.turno.panico());
        await telefono.reposo();

        // La siguiente petición que salió fue el pánico, con el rastro aún a medias.
        expect(telefono.red.resumen()[2]).toBe('POST panico 201');

        const aMedias = loQueQuedo(patrulla.turno_id);

        expect(aMedias.panicos).toBe(1);
        expect(aMedias.posiciones).toHaveLength(100);

        soltar();
        await telefono.reposo();

        const quedo = loQueQuedo(patrulla.turno_id);

        expect(quedo.panicos).toBe(1);
        expect(quedo.posiciones).toHaveLength(500);
    });
});
```

**Paso 2 — verificación (uno por uno, cada uno debe terminar en `exit=0`):**

```bash
bash "$S/verificar.sh" escenarios-de-terreno 3 'tools/escenarios-terreno/correr.sh resources/app-terreno/escenarios/03 resources/app-terreno/escenarios/06 resources/app-terreno/escenarios/07'
bash "$S/verificar.sh" escenarios-de-terreno 3 'tools/escenarios-terreno/correr.sh resources/app-terreno/escenarios/03 resources/app-terreno/escenarios/06 resources/app-terreno/escenarios/07'
bash "$S/verificar.sh" escenarios-de-terreno 3 'npx tsc --noEmit'
```

El primer comando va dos veces a propósito: son los tres escenarios con más concurrencia y cupo real, y una segunda corrida idéntica es la comprobación barata de que no dependen del azar.

**Paso 3 — commit:**

```bash
git add -- resources/app-terreno/escenarios/03-cupo-y-caida.escenario.ts resources/app-terreno/escenarios/06-dos-telefonos.escenario.ts resources/app-terreno/escenarios/07-panico-durante-el-vaciado.escenario.ts
git commit --only -m "test(app-terreno): escenarios de cupo real, dos teléfonos y pánico durante el vaciado" -- resources/app-terreno/escenarios/03-cupo-y-caida.escenario.ts resources/app-terreno/escenarios/06-dos-telefonos.escenario.ts resources/app-terreno/escenarios/07-panico-durante-el-vaciado.escenario.ts
```

**Criterios de aceptación:**

- Los 5 casos (1 + 3 + 1) pasan dos corridas seguidas.
- El 429 del escenario 3 y del 6b sale del servidor: en `arnes/red.ts` no existe ninguna regla que fabrique un 429, y ningún escenario pasa `{ estado: 429 }` al guion.
- Ningún `sleep`, `setTimeout` real ni `vi.waitFor` en los escenarios.

## Tarea 4: los escenarios con prueba de aceptación de los planes en cola — red intermitente (2), app cerrada a mitad (4), reloj desfasado (5) y cierre con pendientes (8) — y el guardián que impide saltarlos

**Archivos (todos nuevos):**

- `resources/app-terreno/escenarios/arnes/escenarios-completos.test.ts`
- `resources/app-terreno/escenarios/02-red-intermitente.escenario.ts`
- `resources/app-terreno/escenarios/04-app-cerrada-a-mitad.escenario.ts`
- `resources/app-terreno/escenarios/05-reloj-desfasado.escenario.ts`
- `resources/app-terreno/escenarios/08-cierre-con-pendientes.escenario.ts`

**Contrato — qué pasa HOY y qué queda como aceptación:**

| # | Caso | Hoy | Lo pone en verde |
|---|---|---|---|
| 2 | Con una de cada tres respuestas perdida: están las 300 lecturas y la ronda se inició una sola vez | `it` — pasa | — |
| 2 | …y ningún lote reenviado duplica el recorrido (exactamente 300 filas) | `it.fails` — hoy 400 | `rastro-seguimiento` Tarea 1 |
| 4 | App muerta con un lote en vuelo y reabierta: sale todo lo pendiente, no falta ninguna lectura | `it` — pasa | — |
| 4 | …y el lote que el servidor ya tenía no se guarda otra vez (exactamente 200 filas) | `it.fails` — hoy 300 | `rastro-seguimiento` Tarea 1 |
| 5 | Reloj +2 h: el servidor no guarda ningún punto del futuro, la posición en vivo no se mueve, la ronda entra y la cola queda vacía | `it` — pasa | — |
| 5 | Reloj −1 día: lo anterior al inicio del turno no entra ni mueve la posición en vivo | `it` — pasa | — |
| 5 | …y la app cuenta los 50 rechazados como descartados y avisa «La central no aceptó 50 puntos del recorrido.» | `it.fails` — hoy 0 | `rastro-seguimiento` Tarea 4 |
| 8 | Sin señal: cerrar turno no cierra ni borra nada | `it` — pasa | — |
| 8 | Con señal y la cola pudiendo salir: entrega la ronda y después cierra | `it` — pasa | — |
| 8 | Con señal pero lo pendiente no sale: no cierra ni borra, deja `cierreConPendientes = { acciones: 1, fotos: 0, tramos: 0 }`; con `{ perderLoPendiente: true }` cierra | `it.fails` — hoy cierra y borra | `evidencia-sin-senal` Tareas 4-5 |

- **Si `<<BASE>>` ya trae alguno de esos planes**, el `it.fails` correspondiente sale en rojo con «Expect test to fail»: ahí, y sólo ahí, se cambia `it.fails(` por `it(` y se borran las líneas de comentario `// ACEPTACIÓN…` de ESE caso; se anota en `reporte.md` cuál y por qué. Nada más del escenario se toca.
- El guardián (`escenarios-completos.test.ts`) exige los ocho escenarios numerados, prohíbe `.skip`, `.only`, `.todo`, `.skipIf` y `.runIf`, exige que cada `it.fails` lleve el comentario con un plan de la lista en cola, y que el único `vi.mock` esté en `plataforma.ts` y sea de `@capacitor/*`.
- Lo que el diseño pedía y este nivel NO puede afirmar todavía, y por qué no va como `todo`: la foto tomada sin enviar (escenario 4) y las fotos y pasos de procedimiento sin señal (escenario 2) dependen de almacenes y funciones que `evidencia-sin-senal` aún no creó (`terreno.foto-por-enviar`, `evidenciaSinEnviar()`); escribirlos hoy sería inventar una API. Quedan nombrados en «Fuera de alcance» como lo primero que ese plan debe agregar acá.

**Paso 1 — el guardián, completo (crear `resources/app-terreno/escenarios/arnes/escenarios-completos.test.ts`):**

```ts
/**
 * @vitest-environment node
 *
 * NINGÚN ESCENARIO SE SALTA EN SILENCIO, y ninguno dobla la lógica de la app.
 *
 * Los escenarios de terreno son el sustituto del ambiente de ensayo. Un `skip`
 * o un `todo` que nadie mira, o un `vi.mock` de `api.js` puesto «para que
 * pase», los convertiría en decoración. Acá se lee el código de los escenarios
 * y se exige:
 *
 * - que estén los ocho del diseño;
 * - que no haya `.skip`, `.only`, `.todo`, `.skipIf` ni `.runIf`;
 * - que cada `it.fails` (una prueba de aceptación de un plan en cola) diga, en
 *   el comentario de arriba, de QUÉ plan es: cuando ese plan entra, Vitest la
 *   pone en rojo («se esperaba que fallara») y obliga a quitar la marca;
 * - que sólo se doble la plataforma: ningún `vi.mock` fuera de `plataforma.ts`,
 *   y ahí sólo de paquetes `@capacitor/*`.
 */
import { readdirSync, readFileSync } from 'node:fs';
import { dirname, join } from 'node:path';
import { fileURLToPath } from 'node:url';
import { describe, expect, it } from 'vitest';

const ARNES = dirname(fileURLToPath(import.meta.url));
const ESCENARIOS = dirname(ARNES);

/** Los planes en cola que pueden tener pruebas de aceptación pendientes acá. */
const PLANES_EN_COLA = ['rastro-seguimiento', 'evidencia-sin-senal'];

const escenarios = readdirSync(ESCENARIOS)
    .filter((nombre) => nombre.endsWith('.escenario.ts'))
    .sort();

const codigoDe = (carpeta: string, nombre: string): string => readFileSync(join(carpeta, nombre), 'utf-8');

describe('los escenarios de terreno', () => {
    it('son los ocho del diseño, numerados', () => {
        expect(escenarios.map((nombre) => nombre.slice(0, 2))).toEqual(['01', '02', '03', '04', '05', '06', '07', '08']);
    });

    it.each(escenarios)('%s no salta ni aísla ningún caso', (nombre) => {
        expect(codigoDe(ESCENARIOS, nombre)).not.toMatch(/\.(skip|only|todo|skipIf|runIf)\b/);
    });

    it.each(escenarios)('%s: cada it.fails nombra el plan en cola que lo pondrá en verde', (nombre) => {
        const lineas = codigoDe(ESCENARIOS, nombre).split('\n');

        lineas.forEach((linea, indice) => {
            if (!/\bit\.fails\(/.test(linea)) {
                return;
            }

            // El comentario que precede al caso: las líneas `//` contiguas de arriba.
            const comentario: string[] = [];

            for (let i = indice - 1; i >= 0 && lineas[i].trim().startsWith('//'); i--) {
                comentario.push(lineas[i]);
            }

            const dicho = comentario.join(' ');

            expect(dicho, `${nombre}:${indice + 1} es un it.fails sin motivo`).toMatch(/ACEPTACIÓN de `[a-z-]+`/);
            expect(PLANES_EN_COLA, `${nombre}:${indice + 1} nombra un plan que no está en cola`).toContain(dicho.match(/ACEPTACIÓN de `([a-z-]+)`/)?.[1]);
        });
    });

    it('sólo se dobla la plataforma: ningún escenario ni pieza del arnés dobla un módulo de la app', () => {
        const delArnes = readdirSync(ARNES).filter((nombre) => nombre.endsWith('.ts') && !nombre.endsWith('.test.ts'));
        const doblados: string[] = [];

        for (const [carpeta, nombres] of [[ESCENARIOS, escenarios], [ARNES, delArnes]] as const) {
            for (const nombre of nombres) {
                for (const [, modulo] of codigoDe(carpeta, nombre).matchAll(/vi\.(?:mock|doMock)\(\s*['"]([^'"]+)['"]/g)) {
                    doblados.push(`${nombre}: ${modulo}`);
                }
            }
        }

        expect(doblados.filter((doblado) => !doblado.startsWith('plataforma.ts: @capacitor/'))).toEqual([]);
        expect(doblados.length).toBeGreaterThan(0);
    });
});
```

**Paso 2 — registrar el rojo (faltan los escenarios 02, 04, 05 y 08):**

```bash
bash "$S/verificar.sh" escenarios-de-terreno 4 --rojo 'npx vitest run resources/app-terreno/escenarios/arnes/escenarios-completos.test.ts'
```

**Paso 3 — los escenarios, completos.**

`resources/app-terreno/escenarios/02-red-intermitente.escenario.ts`:

```ts
/**
 * ESCENARIO 2 — Red intermitente: una de cada tres peticiones se procesa en el
 * servidor y su respuesta se pierde.
 */
import { beforeEach, describe, expect, it } from 'vitest';
import { lecturas, recorrer } from './arnes/recorrido';
import { loQueQuedo, sembrarPatrulla, type LoQueQuedo } from './arnes/servidor';
import { relojDeTelefono, Telefono } from './arnes/telefono';

const MINUTO = 60_000;

beforeEach(() => relojDeTelefono());

async function conRedIntermitente(): Promise<{ quedo: LoQueQuedo; capturados: string[]; telefono: Telefono }> {
    const patrulla = sembrarPatrulla();
    const telefono = await Telefono.encender(patrulla);

    telefono.red.cortar();
    const capturados = await recorrer(telefono, 300, 25 * MINUTO);
    // Sin señal, el patrullero inicia una ronda: queda en la cola.
    await telefono.hacer(() => telefono.turno.alternarRonda());

    expect(await telefono.hacer(() => telefono.api.leerCola())).toHaveLength(301);

    telefono.red.volver();
    telefono.red.bitacora.length = 0;
    telefono.red.guion(({ n }) => (n % 3 === 1 ? 'respuesta-perdida' : 'pasa'));

    await telefono.avisarRed(true);

    // Cada respuesta perdida deja la cola esperando el minuto de reintento.
    for (let vuelta = 0; vuelta < 12 && (await telefono.hacer(() => telefono.api.leerCola())).length > 0; vuelta++) {
        await telefono.pasan(MINUTO);
    }

    expect(await telefono.hacer(() => telefono.api.leerCola())).toHaveLength(0);

    return { quedo: loQueQuedo(patrulla.turno_id), capturados, telefono };
}

describe('red intermitente con respuestas perdidas', () => {
    it('nada falta: están todas las lecturas y la ronda se inició una sola vez', async () => {
        const { quedo, capturados } = await conRedIntermitente();

        expect([...new Set(quedo.posiciones.map((p) => p.registrado_en))]).toEqual(capturados);
        expect(new Set(lecturas(quedo.posiciones)).size).toBe(300);
        expect(quedo.rondas).toBe(1);
    });

    // ACEPTACIÓN de `rastro-seguimiento` Tarea 1 (clave única de la lectura + upsert).
    // Hoy el lote reenviado tras una respuesta perdida se guarda otra vez.
    it.fails('nada se repite: un lote reenviado no duplica el recorrido', async () => {
        const { quedo } = await conRedIntermitente();

        expect(quedo.posiciones).toHaveLength(300);
    });
});
```

`resources/app-terreno/escenarios/04-app-cerrada-a-mitad.escenario.ts`:

```ts
/**
 * ESCENARIO 4 — Android mata la app con un lote en vuelo; el patrullero la reabre.
 */
import { beforeEach, describe, expect, it } from 'vitest';
import { compuerta, lecturas, recorrer } from './arnes/recorrido';
import { loQueQuedo, sembrarPatrulla, type LoQueQuedo } from './arnes/servidor';
import { relojDeTelefono, Telefono } from './arnes/telefono';

const MINUTO = 60_000;

beforeEach(() => relojDeTelefono());

async function matarYReabrir(): Promise<{ quedo: LoQueQuedo; capturados: string[] }> {
    const patrulla = sembrarPatrulla();
    const telefono = await Telefono.encender(patrulla);

    telefono.red.cortar();
    const capturados = await recorrer(telefono, 200, 15 * MINUTO);

    // Vuelve la red: el primer lote llega al servidor y su respuesta queda en el aire.
    const enElAire = compuerta();

    telefono.red.volver();
    telefono.red.bitacora.length = 0;
    telefono.red.guion(({ n }) => (n === 1 ? { retenerRespuesta: enElAire.espera } : 'pasa'));

    await telefono.avisarRed(true);

    expect(telefono.red.resumen()).toEqual(['POST ubicacion/lote retenido']);
    expect(loQueQuedo(patrulla.turno_id).posiciones).toHaveLength(100);

    // Android mata la app. La respuesta llega a un proceso que ya no existe.
    telefono.matar();
    enElAire.abrir();

    // Lo persistido sigue en el teléfono: los 200 puntos, nada marcado como enviado.
    telefono.red.guion(() => 'pasa');
    await telefono.abrir();

    expect(await telefono.hacer(() => telefono.api.token())).toBe(patrulla.token);
    expect(await telefono.hacer(() => telefono.api.leerCola())).toHaveLength(0);
    expect(telefono.red.resumen()).toEqual(['POST ubicacion/lote proceso-muerto', 'POST ubicacion/lote 200', 'POST ubicacion/lote 200']);

    return { quedo: loQueQuedo(patrulla.turno_id), capturados };
}

describe('app cerrada a mitad de un envío y reabierta', () => {
    it('sin pérdida: tras reabrir sale todo lo que estaba pendiente', async () => {
        const { quedo, capturados } = await matarYReabrir();

        expect([...new Set(quedo.posiciones.map((p) => p.registrado_en))]).toEqual(capturados);
        expect(new Set(lecturas(quedo.posiciones)).size).toBe(200);
    });

    // ACEPTACIÓN de `rastro-seguimiento` Tarea 1: el lote que el servidor ya había
    // guardado vuelve a salir al reabrir, y hoy se guarda dos veces.
    it.fails('sin duplicado: el lote reenviado al reabrir no se guarda otra vez', async () => {
        const { quedo } = await matarYReabrir();

        expect(quedo.posiciones).toHaveLength(200);
    });
});
```

`resources/app-terreno/escenarios/05-reloj-desfasado.escenario.ts`:

```ts
/**
 * ESCENARIO 5 — El reloj del teléfono está mal puesto.
 *
 * El servidor decide con `SelloDeCaptura`: rechaza lo sellado más de dos
 * minutos en el futuro y lo anterior al inicio del turno. La cola no se traba.
 */
import { describe, expect, it } from 'vitest';
import { recorrer } from './arnes/recorrido';
import { loQueQuedo, sembrarPatrulla } from './arnes/servidor';
import { relojDeTelefono, Telefono } from './arnes/telefono';

const MINUTO = 60_000;
const HORA = 60 * MINUTO;

async function conElRelojCorrido(desfaseMs: number): Promise<{ telefono: Telefono; turnoId: number }> {
    relojDeTelefono(Date.now() + desfaseMs);

    const patrulla = sembrarPatrulla();
    const telefono = await Telefono.encender(patrulla);

    telefono.red.cortar();
    await recorrer(telefono, 50, 10 * MINUTO);
    await telefono.hacer(() => telefono.turno.alternarRonda());

    telefono.red.volver();
    telefono.red.bitacora.length = 0;
    await telefono.avisarRed(true);

    return { telefono, turnoId: patrulla.turno_id };
}

describe('reloj del teléfono desfasado', () => {
    it('adelantado dos horas: el servidor no guarda ningún punto del futuro y la cola no se traba', async () => {
        const { telefono, turnoId } = await conElRelojCorrido(2 * HORA);
        const quedo = loQueQuedo(turnoId);

        expect(telefono.red.resumen()).toEqual(['POST rondas 201', 'POST ubicacion/lote 200']);
        expect(quedo.posiciones).toHaveLength(0);
        expect(quedo.vehiculo?.ultima_actualizacion).toBeNull();
        expect(quedo.rondas).toBe(1);
        expect(await telefono.hacer(() => telefono.api.leerCola())).toHaveLength(0);
    });

    it('atrasado un día: lo anterior al inicio del turno no entra ni mueve la posición en vivo', async () => {
        const { telefono, turnoId } = await conElRelojCorrido(-24 * HORA);
        const quedo = loQueQuedo(turnoId);

        expect(quedo.posiciones).toHaveLength(0);
        expect(quedo.vehiculo?.ultima_actualizacion).toBeNull();
        expect(quedo.rondas).toBe(1);
        expect(await telefono.hacer(() => telefono.api.leerCola())).toHaveLength(0);
    });

    // ACEPTACIÓN de `rastro-seguimiento` Tarea 4: hoy la app borra del teléfono los
    // puntos que el servidor rechazó dentro del lote y los cuenta como enviados.
    it.fails('la app cuenta y avisa los puntos que la central rechazó', async () => {
        const { telefono } = await conElRelojCorrido(2 * HORA);
        const ultimo = telefono.sincronizaciones.at(-1);

        expect(ultimo?.descartadas).toBe(50);
        expect(ultimo?.mensajesDescartados).toContain('La central no aceptó 50 puntos del recorrido.');
    });
});
```

`resources/app-terreno/escenarios/08-cierre-con-pendientes.escenario.ts`:

```ts
/**
 * ESCENARIO 8 — Cerrar el turno con trabajo que todavía no llegó a la central.
 */
import { beforeEach, describe, expect, it } from 'vitest';
import { loQueQuedo, sembrarPatrulla } from './arnes/servidor';
import { relojDeTelefono, Telefono } from './arnes/telefono';

beforeEach(() => relojDeTelefono());

/** Un teléfono con una ronda iniciada sin señal, que sigue en la cola. */
async function conUnaRondaEnLaCola(): Promise<{ telefono: Telefono; turnoId: number }> {
    const patrulla = sembrarPatrulla();
    const telefono = await Telefono.encender(patrulla);

    telefono.red.cortar();
    await telefono.hacer(() => telefono.turno.alternarRonda());

    expect(await telefono.hacer(() => telefono.api.leerCola())).toHaveLength(1);

    telefono.red.bitacora.length = 0;
    telefono.hacer(() => telefono.turno.escribir({ odometroFinal: '45210' }));

    return { telefono, turnoId: patrulla.turno_id };
}

describe('cierre de turno con pendientes', () => {
    it('sin señal: el turno sigue abierto y no se borra nada del teléfono', async () => {
        const { telefono, turnoId } = await conUnaRondaEnLaCola();

        await telefono.hacer(() => telefono.turno.cerrarTurno());

        expect(loQueQuedo(turnoId).turno.estado).toBe('abierto');
        expect(await telefono.hacer(() => telefono.api.leerCola())).toHaveLength(1);
        expect(await telefono.hacer(() => telefono.api.token())).not.toBeNull();
    });

    it('con señal y la cola pudiendo salir: se entrega lo pendiente y después se cierra', async () => {
        const { telefono, turnoId } = await conUnaRondaEnLaCola();

        telefono.red.volver();
        await telefono.hacer(() => telefono.turno.cerrarTurno());

        expect(telefono.red.resumen().filter((l) => l.startsWith('POST'))).toEqual(['POST rondas 201', 'POST turno/cerrar 200']);
        expect(loQueQuedo(turnoId)).toMatchObject({ turno: { estado: 'cerrado' }, rondas: 1 });
    });

    // ACEPTACIÓN de `evidencia-sin-senal` Tareas 4-5: hoy, si lo pendiente no logra
    // salir pero el cierre sí, el turno se cierra y `salir()` borra la cola sin preguntar.
    it.fails('con señal pero lo pendiente no sale: no cierra ni borra sin confirmación; con «cerrar igual», cierra', async () => {
        const { telefono, turnoId } = await conUnaRondaEnLaCola();

        // La ronda choca con un 503 cada vez; el resto de la API responde.
        telefono.red.volver();
        telefono.red.guion(({ ruta }) => (ruta === 'rondas' ? { estado: 503 } : 'pasa'));

        await telefono.hacer(() => telefono.turno.cerrarTurno());

        expect(loQueQuedo(turnoId).turno.estado).toBe('abierto');
        expect(await telefono.hacer(() => telefono.api.leerCola())).toHaveLength(1);
        expect((telefono.hacer(() => telefono.turno.leerEstado()) as unknown as { cierreConPendientes: unknown }).cierreConPendientes).toEqual({ acciones: 1, fotos: 0, tramos: 0 });

        await telefono.hacer(() => (telefono.turno.cerrarTurno as (o?: { perderLoPendiente?: boolean }) => Promise<void>)({ perderLoPendiente: true }));

        expect(loQueQuedo(turnoId).turno.estado).toBe('cerrado');
        expect(await telefono.hacer(() => telefono.api.token())).toBeNull();
    });
});
```

**Paso 4 — verificación (uno por uno, cada uno debe terminar en `exit=0`):**

```bash
bash "$S/verificar.sh" escenarios-de-terreno 4 'npx vitest run resources/app-terreno/escenarios/arnes'
bash "$S/verificar.sh" escenarios-de-terreno 4 'tools/escenarios-terreno/correr.sh'
bash "$S/verificar.sh" escenarios-de-terreno 4 'npx tsc --noEmit'
```

`tools/escenarios-terreno/correr.sh` sin argumentos corre los ocho. Sobre un `<<BASE>>` sin los planes en cola el resultado es `Tests  12 passed | 4 expected fail (16)`; copiar esa línea en `reporte.md`.

**Paso 5 — commit:**

```bash
git add -- resources/app-terreno/escenarios
git commit --only -m "test(app-terreno): escenarios de red intermitente, app cerrada, reloj desfasado y cierre con pendientes" -- resources/app-terreno/escenarios
```

**Criterios de aceptación:**

- Los ocho escenarios existen y corren: ninguno saltado. Cada `it.fails` nombra su plan.
- El guardián pasa, y falla si se quita un escenario, se agrega un `.skip` o se dobla un módulo de la app (ensayado: sin el 08 da «son los ocho del diseño» en rojo).
- Ningún archivo fuera de `resources/app-terreno/escenarios/` cambió en esta tarea.

## Tarea 5: el job `escenarios-terreno` en el CI, la documentación y el CHANGELOG

**Archivos:**

- Nuevo: `tests/Feature/EscenariosDeTerrenoEnElCiTest.php`
- Modificado: `.github/workflows/ci.yml` (sólo se AGREGA un job al final; ningún job existente cambia)
- Nuevo: `docs/escenarios-de-terreno.md`
- Modificado: `CHANGELOG.md`

**Contrato:**

- Job `escenarios-terreno` en `ci.yml`: mismo `runs-on` que `tests` (el runner del Xeon cuando `RUNNER_CI` es `xeon`), servicios `mariadb:11` y `redis:7-alpine` como los demás jobs, `APP_ENV: testing`, `timeout-minutes: 12`. **Corre siempre**: sin `if`, sin `needs`, sin filtro de rutas y fuera de `ya-probado` (por eso `ReleaseSinRepetirLaSuiteTest` no cambia: el job no entra en `JOBS_PESADOS`). Sin `continue-on-error` en el job ni en el paso de los escenarios; sin reintentos. Si falla, sube como artefacto `$RUNNER_TEMP/escenarios-terreno` (bitácoras, `resultado.json`, logs del servidor) y `storage/logs/laravel.log`, 3 días.
- Las acciones van fijadas por el MISMO SHA que usan los jobs existentes (`AccionesDeTercerosFijadasTest` lo exige).
- El job no prepara ningún `.env`: la configuración viaja por su `env:` y por el corredor.
- Objetivo de duración: menos de 5 minutos (los escenarios, ~75 s; el resto, instalar dependencias con caché).

**Paso 1 — el test, completo (crear `tests/Feature/EscenariosDeTerrenoEnElCiTest.php`):**

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/*
 * El job `escenarios-terreno` de ci.yml corre los módulos reales de la app de
 * terreno contra un Laravel real (docs/escenarios-de-terreno.md). Es el
 * sustituto del ambiente de ensayo, así que lo que se fija acá es que no se
 * pueda apagar ni ablandar sin que un test lo diga: corre siempre, bloquea, no
 * reintenta, tiene límite de tiempo y deja diagnóstico cuando falla.
 */

/** @return array<string, mixed> */
function ciConEscenariosDeTerreno(): array
{
    /** @var array<string, mixed> */
    return Yaml::parseFile(base_path('.github/workflows/ci.yml'));
}

/** @return array<string, mixed> */
function jobDeEscenariosDeTerreno(): array
{
    $job = ciConEscenariosDeTerreno()['jobs']['escenarios-terreno'] ?? null;

    expect($job)->toBeArray('ci.yml ya no tiene el job «escenarios-terreno».');

    /** @var array<string, mixed> $job */
    return $job;
}

/**
 * @param  array<string, mixed>  $job
 * @return array<string, mixed>
 */
function pasoDeEscenariosDeTerreno(array $job, string $nombre): array
{
    foreach ($job['steps'] as $paso) {
        if (($paso['name'] ?? '') === $nombre) {
            return $paso;
        }
    }

    throw new RuntimeException("No encontré el paso «{$nombre}».");
}

it('corre siempre: sin condición, sin filtro de rutas y sin depender de otro job', function () {
    $job = jobDeEscenariosDeTerreno();

    expect(array_key_exists('if', $job))->toBeFalse('El job quedó condicionado: un cambio del servidor rompe el cruce tanto como uno de la app.')
        ->and(array_key_exists('needs', $job))->toBeFalse();
});

it('corre en el mismo runner que Pest y con límite de tiempo', function () {
    $job = jobDeEscenariosDeTerreno();

    expect($job['runs-on'])->toBe(ciConEscenariosDeTerreno()['jobs']['tests']['runs-on'])
        ->and($job['timeout-minutes'])->toBeInt()->toBeLessThanOrEqual(15);
});

it('levanta base y Redis efímeros y corre en el entorno testing', function () {
    $job = jobDeEscenariosDeTerreno();

    expect(array_keys($job['services']))->toBe(['mariadb', 'redis'])
        ->and($job['env']['APP_ENV'])->toBe('testing')
        ->and($job['env']['DB_DATABASE'])->toBe('sistema_test')
        ->and($job['env']['BROADCAST_CONNECTION'])->toBe('null');
});

it('no prepara ningún .env: la configuración viaja por el entorno', function () {
    foreach (jobDeEscenariosDeTerreno()['steps'] as $paso) {
        expect((string) ($paso['run'] ?? ''))->not->toContain('.env');
    }
});

it('bloquea: ni el job ni el paso de los escenarios toleran fallos, y nada reintenta', function () {
    $job = jobDeEscenariosDeTerreno();
    $paso = pasoDeEscenariosDeTerreno($job, 'Escenarios de terreno');

    expect(array_key_exists('continue-on-error', $job))->toBeFalse()
        ->and(array_key_exists('continue-on-error', $paso))->toBeFalse()
        ->and(array_key_exists('if', $paso))->toBeFalse()
        ->and((string) $paso['run'])->toBe('tools/escenarios-terreno/correr.sh');

    $corredor = (string) file_get_contents(base_path('tools/escenarios-terreno/correr.sh'));
    $config = (string) file_get_contents(base_path('vitest.escenarios.config.ts'));

    expect($corredor)->not->toContain('--retry')
        ->and($config)->toContain('retry: 0')
        ->and($config)->toContain('fileParallelism: false');
});

it('el corredor se niega fuera de testing, elige un puerto libre y no espera a ciegas', function () {
    $corredor = (string) file_get_contents(base_path('tools/escenarios-terreno/correr.sh'));

    expect($corredor)->toContain('[ "$APP_ENV" = testing ]')
        // Sin `.env`: ni lo lee ni lo crea, y se niega si el árbol trae uno.
        ->and($corredor)->toContain('if [ -e .env ]; then')
        ->and($corredor)->not->toContain('> .env')
        ->and($corredor)->not->toContain('.env.example')
        ->and($corredor)->toContain('puerto_libre')
        ->and($corredor)->toContain('--no-reload')
        ->and($corredor)->toContain('trap limpiar EXIT')
        // La única espera es el sondeo de medio segundo de una condición.
        ->and(preg_match_all('/\bsleep\s+(\S+)/', $corredor, $esperas))->toBeGreaterThan(0)
        ->and(array_unique($esperas[1]))->toBe(['0.5']);
});

it('si falla deja el diagnóstico como artefacto', function () {
    $job = jobDeEscenariosDeTerreno();
    $subida = null;

    foreach ($job['steps'] as $paso) {
        if (str_starts_with((string) ($paso['uses'] ?? ''), 'actions/upload-artifact@')) {
            $subida = $paso;
        }
    }

    expect($subida)->not->toBeNull('El job ya no sube artefactos.')
        ->and($subida['if'])->toBe('${{ !success() }}')
        ->and((string) $subida['with']['path'])->toContain('${{ runner.temp }}/escenarios-terreno')
        ->and(pasoDeEscenariosDeTerreno($job, 'Escenarios de terreno')['env']['ESCENARIOS_SALIDA'])->toBe('${{ runner.temp }}/escenarios-terreno');
});

it('los escenarios no se cuelan en la suite rápida ni la suite rápida en ellos', function () {
    $rapida = (string) file_get_contents(base_path('vitest.config.ts'));
    $escenarios = (string) file_get_contents(base_path('vitest.escenarios.config.ts'));

    expect($rapida)->not->toContain('.escenario.')
        ->and($escenarios)->toContain("include: ['resources/app-terreno/escenarios/**/*.escenario.ts']");
});
```

**Paso 2 — registrar el rojo (el job todavía no existe):**

```bash
bash "$S/verificar.sh" escenarios-de-terreno 5 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EscenariosDeTerrenoEnElCiTest.php'
```

**Paso 3 — el job.** Agregar AL FINAL de `.github/workflows/ci.yml`, después del último paso de `e2e-android`, dejando una línea en blanco antes y con la misma sangría de dos espacios que los demás jobs:

```yaml
  # ESCENARIOS DE TERRENO: los módulos REALES de la app (api.js, turno.ts,
  # terreno-nativo.js) contra un Laravel REAL con su base y su Redis. Es el único
  # cruce app↔API que no necesita emulador: el cliente se prueba con `fetch` falso
  # y el servidor con Pest, y los defectos del 17-nov-2026 vivían justo en la
  # juntura. docs/escenarios-de-terreno.md
  #
  # Corre SIEMPRE, sin filtro de rutas ni `ya-probado`: un modelo, un middleware o
  # una migración pueden romper el cruce tanto como la app, y son menos de cinco
  # minutos. Sin `continue-on-error` y sin reintentos: un escenario que pasa «a la
  # segunda» es una carrera, que es lo que este job existe para destapar.
  escenarios-terreno:
    name: Escenarios de terreno (app real contra API real)
    runs-on: ${{ ((inputs.runner == 'xeon' || (inputs.runner != 'github' && vars.RUNNER_CI == 'xeon')) || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    # Objetivo: menos de 5 minutos (los escenarios tardan ~75 s; el resto es
    # instalar dependencias). 12 da holgura sin dejar un runner colgado.
    timeout-minutes: 12

    services:
      mariadb:
        image: mariadb:11
        env:
          MARIADB_DATABASE: sistema_test
          MARIADB_USER: sistema
          MARIADB_PASSWORD: sistema_pass
          MARIADB_ROOT_PASSWORD: root_pass
        ports:
          - 3306:3306
        options: >-
          --health-cmd="healthcheck.sh --connect --innodb_initialized"
          --health-interval=10s --health-timeout=5s --health-retries=10
      redis:
        image: redis:7-alpine
        ports:
          - 6379:6379
        options: >-
          --health-cmd="redis-cli ping" --health-interval=10s
          --health-timeout=5s --health-retries=5

    env:
      # `testing` y no otro: `terreno:escenario` y `correr.sh` se niegan fuera de él.
      APP_ENV: testing
      DB_CONNECTION: mariadb
      DB_HOST: 127.0.0.1
      DB_PORT: 3306
      DB_DATABASE: sistema_test
      DB_USERNAME: sistema
      DB_PASSWORD: sistema_pass
      REDIS_HOST: 127.0.0.1
      # Los escenarios no escuchan el canal en vivo: sin Reverb que levantar.
      BROADCAST_CONNECTION: 'null'
      PRIVACIDAD_DISCO_EVIDENCIA: privado
      # Valor SINTÉTICO de CI, el mismo de los demás jobs: `RolesSeeder` aborta sin él.
      DEMO_USER_PASSWORD: solo-ci-no-es-secreto

    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1

      - name: Setup PHP
        uses: shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0
        with:
          php-version: '8.5'
          extensions: pdo_mysql, redis, gd, intl, zip, pcntl, bcmath, gmp, opcache
          coverage: none
          tools: composer:v2

      - name: Cache de dependencias Composer
        uses: actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0
        with:
          path: vendor
          key: composer-${{ runner.os }}-${{ hashFiles('composer.lock') }}
          restore-keys: composer-${{ runner.os }}-

      - name: Instalar dependencias PHP
        env:
          COMPOSER_GH_TOKEN: ${{ secrets.COMPOSER_GH_TOKEN }}
        run: |
          composer config --global github-oauth.github.com "$COMPOSER_GH_TOKEN"
          composer config policy.advisories.block false
          composer install --no-interaction --prefer-dist --no-progress || (sleep 15 && composer install --no-interaction --prefer-dist --no-progress)

      - name: Setup Node.js
        uses: actions/setup-node@949feb2413d6458794dcd2491c4babbbce0c15c1 # v7.1.0
        with:
          node-version: '24'
          cache: npm
          cache-dependency-path: package-lock.json

      - name: Instalar dependencias de Node
        run: npm ci

      # Migra, siembra, levanta `artisan serve` en un puerto libre, corre los
      # escenarios y apaga el servidor. Las esperas son a condiciones, no fijas.
      # Sin `.env`: toda la configuración viaja por el entorno (la del job y la
      # que fija el propio corredor), igual que en la máquina de desarrollo.
      - name: Escenarios de terreno
        env:
          ESCENARIOS_SALIDA: ${{ runner.temp }}/escenarios-terreno
        run: tools/escenarios-terreno/correr.sh

      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        if: ${{ !success() }}
        continue-on-error: true
        with:
          name: escenarios-terreno-diagnostico
          # La secuencia de peticiones de cada teléfono (sin cuerpos ni
          # coordenadas), el resultado de Vitest y los logs del servidor.
          path: |
            ${{ runner.temp }}/escenarios-terreno
            storage/logs/laravel.log
          retention-days: 3
```

**Paso 4 — la documentación (crear `docs/escenarios-de-terreno.md`).** Los títulos van subrayados (`===` y `---`) y no con `#`: es Markdown igual de válido y así este plan no trae encabezados `##` ajenos dentro de un bloque:

````markdown
Escenarios de terreno
=====================

Pruebas que juntan **la app de terreno real** (`api.js`, `turno.ts`, `terreno-nativo.js`, tal cual viajan en el APK) con **la API real** (Laravel con MariaDB y Redis). No hay ambiente de ensayo: esto es lo que lo reemplaza para lo que más se rompe en la calle, que es la juntura entre el teléfono y la central cuando la red falla.

Cómo correrlos
--------------

Desde un worktree **sin `.env`**, con `vendor/` y `node_modules/` instalados:

```bash
tools/escenarios-terreno/correr.sh                                         # los ocho (~90 s)
tools/escenarios-terreno/correr.sh resources/app-terreno/escenarios/03     # uno solo
```

- Levanta MariaDB (en memoria), Redis y la app en contenedores con nombre propio de la corrida, en un puerto libre, y los borra al terminar aunque falle.
- No lee ni crea ningún `.env`: toda la configuración viaja por variables de entorno. Si el árbol trae un `.env`, se niega.
- Necesita 6 GB de memoria libres. En la máquina compartida, una corrida a la vez.
- Si algo falla, el diagnóstico queda en `storage/logs/escenarios-terreno/`: la secuencia de peticiones de cada teléfono (método, ruta sin ids y resultado; nunca cuerpos ni coordenadas), el resultado de Vitest y los logs del servidor.
- En el CI corre el job `escenarios-terreno` (siempre, sin reintentos, 12 minutos de tope).

`npm run test:js` **no** los corre: necesitan servidor. Sí corre los dos candados que no lo necesitan (`escenarios/arnes/*.test.ts`).

Las piezas
----------

| Pieza | Qué es | Qué NO es |
|---|---|---|
| `arnes/plataforma.ts` | Lo que en el teléfono pone Android: almacén, GPS de fondo, estado de la red, plugins | No dobla `api.js`, `turno.ts` ni ningún módulo de la app |
| `arnes/telefono.ts` | Un teléfono: `encender`, `gps()`, `avisarRed()`, `pasan(ms)`, `matar()`, `abrir()`, `hacer()` | — |
| `arnes/red.ts` | La red del teléfono: `cortar()`, `volver()`, `guion()` (sin red, respuesta perdida, 5xx, retener) | **No fabrica 429**: sólo vale el del limitador real |
| `arnes/servidor.ts` | Siembra y lee la base por `php artisan terreno:escenario` | No habla con ningún servidor que no sea `127.0.0.1` |
| `terreno:escenario` | Comando oculto: `sembrar`, `inspeccionar`, `vencer-cupo` | **No corre fuera de `APP_ENV=testing`** y no tiene `--force` |

- **El reloj.** `relojDeTelefono()` pone temporizadores falsos en el teléfono; `telefono.pasan(60_000)` adelanta un minuto sin esperarlo. El servidor usa su reloj real.
- **El 429.** Se gasta el cupo con pedidos reales (29 lotes vacíos, que el servidor cuenta y rechaza con 422) y el siguiente lote de la app recibe el 429 del limitador, con su `Retry-After`. Después de comprobar que la app esperó, `vencerCupo()` borra el contador de ese usuario: es «pasó el minuto» en el servidor.
- **Cerrar la app.** `telefono.matar()` deja sin efecto la memoria, los temporizadores y las respuestas en vuelo; `telefono.abrir()` vuelve a importar la app sobre el mismo almacén.

Cómo agregar un escenario
-------------------------

1. Crear `resources/app-terreno/escenarios/NN-nombre.escenario.ts`. Cada caso siembra **su propia** patrulla (`sembrarPatrulla()`): los cupos son por usuario y así ningún caso contamina a otro.
2. Hacer que el teléfono haga lo que haría el patrullero (`telefono.hacer(() => telefono.turno.cerrarTurno())`), nunca llamar a la API a mano en su lugar.
3. Afirmar **en la base** (`loQueQuedo(turno)`) conteos, unicidad y orden. Nunca tiempos de reloj real ni lo que la app cree.
4. Guion de red fijo, nunca aleatorio. Sin `sleep` ni esperas fijas: `await telefono.reposo()` espera a que la app termine lo que estaba haciendo.
5. Si falta leer algo de la base, se agrega a `inspeccionar` en `app/Console/Commands/EscenarioDeTerreno.php` (con su test en `tests/Feature/EscenarioDeTerrenoTest.php`). No se agregan rutas HTTP de prueba.
6. Verlo fallar una vez: revertir a mano el arreglo que protege y comprobar que el escenario lo detecta.

Pruebas de aceptación de planes en cola (`it.fails`)
----------------------------------------------------

Un caso marcado `it.fails` describe un comportamiento que **todavía no existe** y que un plan en cola va a traer. Lleva arriba un comentario `// ACEPTACIÓN de \`<plan>\``. Mientras el plan no entra, el caso falla y Vitest lo cuenta como «fallo esperado». **Cuando el plan entra, el caso pasa y Vitest lo pone en rojo**: ahí se cambia `it.fails(` por `it(` y se borra el comentario, en el mismo PR del plan. Nunca `skip` ni `todo`: `escenarios-completos.test.ts` lo impide.

| Caso | Plan que lo pone en verde |
|---|---|
| 02 «nada se repite» y 04 «sin duplicado» | `rastro-seguimiento`, Tarea 1 |
| 05 «la app cuenta y avisa los puntos que la central rechazó» | `rastro-seguimiento`, Tarea 4 |
| 08 «no cierra ni borra sin confirmación» | `evidencia-sin-senal`, Tareas 4-5 |

Lo que este nivel no cubre
--------------------------

El plugin nativo, el GPS con la pantalla apagada y la muerte real del proceso siguen en el emulador (`e2e/android/`). Nada reemplaza probar en un teléfono.
````

**Paso 5 — el CHANGELOG.** En `CHANGELOG.md`, agregar como PRIMERA viñeta de `### Agregado`, bajo `## [Sin publicar]` (dejando una línea en blanco después), sin tocar ninguna otra entrada:

```markdown
- **Escenarios de terreno: la app real contra la API real.** Ocho escenarios (`resources/app-terreno/escenarios/`) corren los módulos de la app de terreno tal cual viajan en el APK contra un Laravel con su base y su Redis: vuelta tras 40 minutos sin red, red intermitente, 429 y 5xx a mitad del vaciado, app cerrada a mitad de un envío, reloj desfasado, dos teléfonos en un móvil, pánico durante el vaciado y cierre con pendientes. Corren en el CI (job `escenarios-terreno`, siempre, sin reintentos) y a mano con `tools/escenarios-terreno/correr.sh`. No cambian nada de lo que se despliega: el comando que los sirve (`terreno:escenario`) sólo corre en el entorno de pruebas. Ver `docs/escenarios-de-terreno.md`.
```

**Paso 6 — verificación (uno por uno, cada uno debe terminar en `exit=0`):**

```bash
bash "$S/verificar.sh" escenarios-de-terreno 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EscenariosDeTerrenoEnElCiTest.php'
bash "$S/verificar.sh" escenarios-de-terreno 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ReleaseSinRepetirLaSuiteTest.php tests/Feature/CiEnParaleloTest.php tests/Feature/AccionesDeTercerosFijadasTest.php tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/DespliegueTrasElCiTest.php'
bash "$S/verificar.sh" escenarios-de-terreno 5 './vendor/bin/pint --test tests/Feature/EscenariosDeTerrenoEnElCiTest.php'
bash "$S/verificar.sh" escenarios-de-terreno 5 'test "$(git diff <<BASE>> -- .github/workflows/ci.yml | grep -c "^-[^-]")" = 0'
```

El último comprueba que en `ci.yml` sólo se agregaron líneas.

**Paso 7 — commit:**

```bash
git add -- tests/Feature/EscenariosDeTerrenoEnElCiTest.php docs/escenarios-de-terreno.md
git commit --only -m "ci(terreno): los escenarios de terreno corren en cada corrida y quedan documentados" -- tests/Feature/EscenariosDeTerrenoEnElCiTest.php .github/workflows/ci.yml docs/escenarios-de-terreno.md CHANGELOG.md
```

**Criterios de aceptación:**

- Los 8 casos de `EscenariosDeTerrenoEnElCiTest` pasan; los tests que ya leían `ci.yml` siguen en verde sin editarse.
- En `ci.yml` no se quitó ni se cambió ninguna línea existente.
- `docs/escenarios-de-terreno.md` dice cómo correrlos, cómo agregar uno y qué hacer cuando un `it.fails` se pone en rojo.

## Verificación final

Después del commit de la Tarea 5, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" escenarios-de-terreno final 'tools/escenarios-terreno/correr.sh'
bash "$S/verificar.sh" escenarios-de-terreno final 'npx vitest run'
bash "$S/verificar.sh" escenarios-de-terreno final 'npx tsc --noEmit'
bash "$S/verificar.sh" escenarios-de-terreno final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" escenarios-de-terreno final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" escenarios-de-terreno final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" escenarios-de-terreno final './vendor/bin/pint --test'
bash "$S/verificar.sh" escenarios-de-terreno final 'red-team-fuzzer --base <<BASE>> .'
bash "$S/verificar.sh" escenarios-de-terreno final 'universal-pattern-detector --with-semgrep --base <<BASE>> .'
bash "$S/verificar.sh" escenarios-de-terreno final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|node_modules/|public/build/)")"'
bash "$S/verificar.sh" escenarios-de-terreno final 'test -z "$(git diff --name-only <<BASE>> -- app routes config database bootstrap resources android | grep -v -E "^(app/Console/Commands/EscenarioDeTerreno\.php|resources/app-terreno/escenarios/)")"'
bash "$S/verificar.sh" escenarios-de-terreno final 'test -z "$(docker ps -a --filter name=esc- --format "{{.Names}}")" && test ! -e .env'
```

- El primero es el job de escenarios tal como lo corre el CI en la máquina de desarrollo: los ocho, `12 passed | 4 expected fail` sobre un `<<BASE>>` sin los planes en cola.
- `npx vitest run` es la suite rápida completa (`npm run test:js`): incluye los dos candados del arnés y NO los escenarios. Bajo carga, algún caso ajeno puede pasarse de su plazo: si falla un archivo que este plan no toca y pasa corrido solo, se anota en `reporte.md` y se vuelve a correr completo hasta registrar el `exit=0`. No se edita ese test.
- Las dos mitades de Pest no son un recorte: `phpunit.xml` fija `memory_limit` en 512M y un solo proceso con toda la suite lo agota. Si falla un test que no es de este cambio, se comprueba en un worktree limpio de `<<BASE>>` con el mismo comando; si allá también falla, va a `reporte.md` con la evidencia y no se toca.
- Si `pint --test` marca un archivo de este plan, se corrige con `./vendor/bin/pint <archivo>` y va en un commit `style(...)` aparte, sólo de esos archivos.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan. Un hallazgo preexistente fuera del diff se anota en `reporte.md`. Los escáneres no prueban ausencia de vulnerabilidades.
- El penúltimo comprueba que lo único que este plan agrega al código que se despliega es el comando con candado, y que de la app sólo se agregó la carpeta de escenarios; el último, que no quedó ningún contenedor ni `.env`.
- En `reporte.md`: `git log --oneline -6`, las últimas 40 líneas de `verificacion.txt`, la línea `Tests …` de la corrida de escenarios y, explícitamente, lo que queda sin probar: el job en un runner real (su primera corrida en el PR es la prueba; si pasa de 5 minutos se anota cuánto tardó cada paso), y el verde de los `it.fails` de 05 y 08.

## Lo que nunca se afloja

- **Nada «sólo pruebas» es alcanzable en producción.** `terreno:escenario` se niega en todo entorno que no sea exactamente `testing`, antes de tocar la base, sin `--force` ni variable que lo salte; no se agrega ninguna ruta HTTP, ningún middleware ni ningún endpoint de inspección; no se agrega ninguna ventana de cupo configurable y el limitador de `AppServiceProvider` no cambia ni una línea. El arnés sólo habla con `127.0.0.1` o `localhost`, y el corredor se niega si `APP_ENV` no es `testing`.
- **No se dobla la lógica de la app.** `api.js`, `turno.ts`, `cola.ts`, `cola-audio.ts`, `terreno-nativo.js`, `reintentos.js` y el resto de `resources/app-terreno/` se importan tal cual y no se editan. Sólo se dobla la plataforma (`@capacitor/*`, `window`, `fetch`), en un único archivo.
- **El 429 es real.** La red programable no fabrica 429 y ningún escenario lo inyecta: sólo cuenta el que da el limitador del servidor.
- **Ningún escenario saltado en silencio.** Sin `.skip`, `.only`, `.todo`, `skipIf`, `runIf` ni `continue-on-error`. Lo que todavía no puede pasar va como `it.fails` con el plan que lo pondrá en verde, y un `it(...)` que falla no se rebaja a `it.fails`: es un defecto y se reporta.
- **Cero reintentos y ninguna espera fija.** `retry: 0`; el corredor sólo sondea condiciones con tope; los escenarios no duermen. Un escenario que pasa a la segunda es una carrera.
- **Aislamiento por corrida y por caso.** Puerto libre, contenedores con nombre propio que se borran al salir, una patrulla nueva por caso. El corredor no lee ni escribe `.env`.
- **Sin datos en los artefactos.** La bitácora lleva método, ruta con los ids tapados y resultado; nunca cuerpos, coordenadas ni tokens. No se agrega ningún `console.log` ni `Log::` con posiciones.
- **Los tests existentes no se tocan**, y `ci.yml` sólo crece.

## Fuera de alcance

- **Emulador Android, pruebas en un teléfono real y ambiente de ensayo.** El plugin nativo, el GPS con la pantalla apagada y la muerte real del proceso siguen en `e2e/android/`; nada de esto reemplaza probar en un teléfono, y el ambiente de ensayo sigue pendiente para el próximo año.
- **Arreglar lo que los escenarios destapan.** En particular el 500 (MariaDB 1020) de dos teléfonos vaciando a la vez con `rastro-seguimiento` aplicado: va a ese plan, antes de que entre a `develop` (reintentar la transacción del lote o serializar por móvil). Cuando entre, el caso 6a de acá es su prueba.
- **Quitar las marcas `it.fails`.** Lo hace cada plan en cola en su propio PR, cuando su caso se pone en rojo: 02 y 04 con `rastro-seguimiento` Tarea 1, 05 con su Tarea 4, 08 con `evidencia-sin-senal`.
- **Los casos que necesitan la API de `evidencia-sin-senal`**: la foto tomada sin enviar que sobrevive al cierre de la app (escenario 4), pasos de procedimiento y fotos sin señal que no se pierden ni se repiten (escenario 2) y el audio en custodia al cerrar (escenario 8). Ese plan los agrega acá cuando cree `terreno.foto-por-enviar` y `evidenciaSinEnviar()`.
- **El pánico reencolado detrás de un vaciado en curso** (respuesta perdida del pánico mientras sale el rastro): el diagnóstico de `evidencia-sin-senal` ya lo nombra; no se afirma acá.
- **Exigir el job para etiquetar una versión del APK** (`apk.yml`), los dos escenarios de pantalla en Playwright y la corrida nocturna con guion aleatorio (etapa A3 del diseño).
- **Mover el job dentro de `ya-probado`** o filtrarlo por rutas: hoy corre siempre a propósito.

PLAN_LISTO
