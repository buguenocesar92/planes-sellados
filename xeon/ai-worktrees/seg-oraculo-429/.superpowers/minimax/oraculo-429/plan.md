# Plan: el 429 del ingreso de terreno con la geocerca no delata si la contraseña es la buena

Rama `bugfix/oraculo-429-token-y-zona-20261201`, base de este plan `8132d664` (origin/develop). Worktree:
`/home/cesar/ai-worktrees/seg-oraculo-429`. **Zona sensible** (autenticación y límites de intentos). Hallazgo de
seguridad MEDIO asignado por la sesión dueña del repo (dev-8b): oráculo por el 429 en `TokenTerrenoController` e
`IngresoEnLaZona`. Versión 2 del plan: aplica la decisión de dev-8b (2026-12-01) y las objeciones del crítico.

## Diagnóstico

Lo que hay hoy, leído en el código (Laravel v13.44.1 según `composer.lock`; las primitivas que se usan ya existen y no
cambian: `RateLimiter::increment()`, `attempts()`, `availableIn()` y `cleanRateLimiterKey()` en
`vendor/laravel/framework/src/Illuminate/Cache/RateLimiter.php:161,203,272,285`):

- `routes/api.php:66-68`: `POST /api/terreno/token` sólo lleva `ExigirVersionMinimaDeTerreno` y
  `LimitarIntentosPorOrigen` (30/min por red, todo intento, independiente de la cuenta). No hay `throttle:` nombrado:
  el cupo por cuenta lo lleva el controlador.
- `app/Http/Controllers/Api/TokenTerrenoController.php:150-155`: el cupo de FALLOS por cuenta se reserva ANTES de
  buscar la cuenta, con la llave `intentos:cuenta:<huella del correo>` (`LimiteDeIntentos::llaveDeLaCuenta(mixed $correo): string`,
  `app/Support/Seguridad/LimiteDeIntentos.php:98-101`). Frenada, lanza `LimiteDeIntentos::excepcion()`
  (`LimiteDeIntentos.php:240-243`, `Retry-After`), que `bootstrap/app.php:653-660` reescribe como
  `{"message": <aviso>, "codigo_de_error": "demasiados_intentos"}` con `Retry-After`.
- `TokenTerrenoController.php:157-161`: con la clave buena se DEVUELVE la reserva (`LimiteDeIntentos::acierto`),
  también cuando después hay un rechazo de zona (comentarios de `:119-124` y `:141-149`).
- `TokenTerrenoController.php:163-171`: con rechazo de zona y clave mala responde `$rechazoDeZona->respuesta()`
  (422); con la buena, `$rechazoDeZona->responderA($usuario)`.
- `app/Support/Territorio/IngresoEnLaZona.php:104-115`: `responderA()` cobra el cupo de la PRECISIÓN
  (`LimiteDeIntentos::cobrarALaPrecision(User)`, llave `intentos:precision:<id de usuario>`,
  `LimiteDeIntentos.php:108-126`, tope `ConfiguracionDeGeocerca::reintentosPorPrecision()`, 10) **sólo con la cuenta
  ya comprobada**, y al agotarlo devuelve un 429 con el mismo cuerpo y `Retry-After`.
- La devolución (`app/Support/Seguridad/DevolucionDeCupo.php`) resta 1 sin bajar de cero; en el almacén de memoria de
  los tests, con `get` + `decrement`. Una reserva devuelta deja `RateLimiter::attempts(<llave>)` en 0.

**Sin la geocerca NO hay oráculo** (se deja una prueba guarda que ya pasa hoy): la llave sale de la huella del
correo exista o no la cuenta, la reserva va antes de mirarla (`:150-155`), el 429 tiene un solo cuerpo
(`bootstrap/app.php:653-660`) y la rama frenada espera el mismo piso (`reservarFallo`, `LimiteDeIntentos.php:186-199`).

**Con la geocerca encendida SÍ hay oráculo, de CONTRASEÑA y no de existencia** (cuenta inexistente y existente con
clave mala se comportan igual). Cada 429 trae el mismo cuerpo y cabeceras; cambia **en qué petición aparece**:

1. **Mala precisión**, con `fallos_por_cuenta`=5 y `reintentos_por_precision`=R: clave buena → R veces 422 y desde la
   R+1 un 429 (la reserva de fallos se devuelve); clave mala o sin cuenta → 5 veces 422 y desde la 6.ª un 429 (cupo
   de fallos). Y en UNA petición: con el cupo de precisión agotado por la dueña (GPS malo bajo techo), la clave buena
   recibe 429 y la mala 422. Se confirma la contraseña sin token, sin desafío de segundo factor (a la dueña no le
   llega correo) y sin registrar el teléfono: lo que ALTA-1 (`TokenTerrenoController.php:119-124`; pruebas 2.6, 2.8e
   y 3.3 de `tests/Feature/Geocerca/IngresoEnLaZonaTest.php`) dice impedir.
2. **Fuera de comuna**: clave buena → 422 para siempre (la reserva se devuelve); clave mala o sin cuenta → 5 veces
   422 y desde la 6.ª un 429.

Ejemplo verificado a mano del cruce en dos fases con el código de HOY (R=3, 5 rechazos por precisión y luego 6
claves malas con buena posición): clave buena → `[422,422,422,429,429,422,422,422,422,422,429]`; clave mala o sin
cuenta → `[422,422,422,422,422,429,429,429,429,429,429]`. Distintas: oráculo.

Pruebas que hoy fijan el comportamiento con oráculo, en `IngresoEnLaZonaTest.php`: (3.1, variante «fuera de la
comuna»), (3.2), (3.4) y (3.7). Se reemplazan (pasan a exigir la igualdad, no se debilitan). (3.8) y (h6) de
`tests/Feature/Huella/IngresoConHuellaGeocercaTest.php` cambian sólo por la firma nueva.

Nota de contexto (no cambia el arreglo): las coordenadas las manda el cliente, así que quien ataca siempre puede
fingir estar dentro y caer en el camino normal, ruidoso (token o desafío con correo a la dueña) y limitado por el
cupo de fallos. El oráculo de la zona era el camino silencioso.

**Consumidores del contrato**: `resources/app-terreno/api.js:374-398` (`ingresar`) y `:420-445` (`pedirSinToken`) leen
`status`, `message` y `codigo_de_error`; `android/` no llama a `/api/terreno/token` (sólo el rastro). Estados
(422/429), códigos (`ubicacion_imprecisa`, `fuera_de_comuna`, `demasiados_intentos`), cuerpo y `Retry-After` NO
cambian: cambia sólo en qué petición aparece el 429. La app no necesita cambios.

## Decisiones

1. **Un solo cupo de ZONA**, `intentos:zona:<huella del correo>`, para los dos rechazos de zona que comparan la clave
   («fuera de comuna» y mala precisión). Tope `ConfiguracionDeGeocerca::reintentosPorPrecision()` (10, la misma
   variable `DESPACHO_GEOCERCA_REINTENTOS_POR_PRECISION`, sin renombrarla) y ventana `fallos_por_cuenta_minutos`
   (15), fija desde el primer cobro. **Por qué uno y no dos**: con dos cupos, quien ataca alterna los códigos y
   obtiene el doble de comparaciones de clave (bcrypt) por cuenta y ventana; con uno, el techo de comparaciones por la
   rama de zona es uno solo, y hay una sola llave que documentar y una sola respuesta frenada. Para el patrullero no
   hay diferencia práctica: los dos rechazos se corrigen igual (moverse o esperar señal).
2. **El cupo de zona se cobra ANTES de comparar la clave**, para toda petición cuya posición se rechaza con
   «fuera de comuna» o mala precisión, exista o no la cuenta, y nunca se devuelve. Frenado, responde
   `throw LimiteDeIntentos::excepcion($espera)` (el mismo 429 que el de fallos, vía `bootstrap/app.php`) sin comparar
   la clave ni escribir bitácora. Con la posición aceptada (o sin geocerca) el cupo de zona **no se consulta ni se
   cobra**: quien tiene buena posición dentro de la comuna entra aunque su cupo de zona esté agotado.
3. **En las dos ramas de rechazo de zona, la reserva de fallos se devuelve SIEMPRE** (clave buena, mala o cuenta
   inexistente). Se sigue reservando como hoy, para que una cuenta ya frenada responda el mismo 429 a todos. El cupo
   de fallos (y su tope diario opcional) sólo lo gastan las claves malas del camino normal, como hoy.
4. **Una sola huella del correo por petición**: `LimiteDeIntentos::llavesDelIngreso()` calcula
   `Ingresar::huellaOSinCorreo()` (que puede consultar la base, `Ingresar.php:305-323`) una vez y deriva las dos llaves.
5. **La huella del APK** cobra el mismo cupo de zona (llave por el correo de la cuenta de la firma), sólo por mala
   precisión y después de la firma válida, como hoy. La firma no se adivina: ahí no hay oráculo que cerrar.
6. La bitácora no cambia: con la buena, `login_fuera_de_comuna` / `login_ubicacion_imprecisa` con quién; con la mala
   o sin cuenta, «Credenciales rechazadas» en `seguridad`.

Tabla de verdad del ingreso con contraseña (geocerca encendida):

| Posición | Cupo de zona | Reserva de fallos |
|---|---|---|
| aceptada (o geocerca apagada) | no se mira | se devuelve con la clave buena; la mala la gasta (como hoy) |
| mala precisión | se cobra antes de la clave; agotado, 429 | se devuelve siempre |
| fuera de comuna | se cobra antes de la clave; agotado, 429 | se devuelve siempre |
| sin ubicación | no se mira (responde antes de todo cupo, como hoy) | no se toca |

## Entorno

- `vendor/` ya está. Pest SOLO así, siempre el MISMO texto por verificación:
  `~/bin/carga-segura seg-oraculo -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-oraculo-429 <rutas>`
- La cola puede tardar: esperar, no cancelar. **Prohibido** definir o subir `CARGA_MAX_TRABAJOS` o
  `CARGA_MAX_HOLGADO`. Sin `pkill -f`. No tocar `phpunit.xml`, `.githooks` ni archivos de entorno reales.
- Todo comando de verificación va por `bash $S/verificar.sh oraculo-429 <N|final> [--rojo] '<comando>'` con
  `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. El rojo se registra con `--rojo` ANTES de tocar `app/`.
  No rebautizar comandos: el texto registrado es el del plan.
- El aviso de phpdotenv «Failed to open stream» no es un fallo.
- Al terminar, retirar los dos contenedores de ESTE worktree: `docker rm -f seg-mfa-db-1fc705 seg-mfa-redis-1fc705`
  (sufijo: `printf '%s' /home/cesar/ai-worktrees/seg-oraculo-429 | sha256sum | cut -c1-6`).
- NO TOCAR (carriles de otra sesión): `app/**/Telefonia*`, `app/**/Llamada1511*`, `app/**/Transcripcion1511*`,
  `routes/telefonia.php`, `infra/asterisk/**`, `infra/transcripcion-1511/**`, `resources/js/consola/**`,
  `app/Support/Publico/**`, migraciones.
- Un commit local por tarea con `git commit --only -- <rutas>`, mensaje en español, sin atribución a IA. Sin push.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es cambiar qué cupo se cobra y cuándo en dos ramas de un mismo
  método, con una tabla de verdad; un arreglo de causa sin tres casos ni acoplamiento probado que lo pidan.

## Tarea 1 — La mala precisión cobra el cupo de zona antes de mirar la clave

### Pruebas de aceptación (primero, en rojo)

**(a)** CREAR `tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php` con EXACTAMENTE este contenido:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Roles;
use App\Support\Seguridad\LimiteDeIntentos;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\RateLimiter;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

/*
 * Oráculo por el 429 del ingreso de terreno con la geocerca encendida (hallazgo MEDIO, 2026-12-01).
 *
 * En una rama de rechazo de zona la respuesta ya era la misma con la clave buena y con la mala (ALTA-1), pero el
 * 429 llegaba en otra petición según cuál fuera. Acá se compara la SECUENCIA entera (estado, cuerpo y Retry-After)
 * de la clave buena, la mala y una cuenta que no existe, cada una con su propio correo (sus contadores no se pisan)
 * y con el reloj congelado (el Retry-After coincide). Ninguna rama de zona gasta el cupo de fallos.
 */
beforeEach(function (): void {
    $this->seed(RolesSeeder::class);

    config([
        // El cupo por red no depende de la cuenta; apagado para que no se mezcle con lo que se mide.
        'seguridad.limitar_intentos' => false,
        'seguridad.fallos_por_cuenta' => 5,
        'seguridad.fallos_por_cuenta_minutos' => 15,
        'seguridad.fallos_por_cuenta_por_dia' => 0,
    ]);

    $this->freezeTime();
});

function oraculo429Patrullero(): User
{
    $usuario = User::factory()->create(['password' => bcrypt('Password123!')]);
    $usuario->assignRole(Roles::PATRULLERO);

    return $usuario;
}

/**
 * Correo y clave de cada variante; cada una con su propio correo.
 *
 * @return array<string, array{0: string, 1: string}>
 */
function oraculo429Variantes(): array
{
    return [
        'clave buena' => [oraculo429Patrullero()->email, 'Password123!'],
        'clave mala' => [oraculo429Patrullero()->email, 'otra-clave'],
        'cuenta inexistente' => ['nadie-oraculo-429@ejemplo.invalid', 'otra-clave'],
    ];
}

/**
 * @param  array{0: float, 1: float}  $donde
 * @return array<string, float>
 */
function oraculo429Ubicacion(array $donde, float $precision): array
{
    return ['latitud' => $donde[0], 'longitud' => $donde[1], 'precision_m' => $precision];
}

/**
 * Lo que ve quien llama, petición por petición: estado, cuerpo y Retry-After.
 *
 * @param  array<string, float>  $ubicacion
 * @return list<array{0: int, 1: string, 2: string|null}>
 */
function oraculo429Secuencia(string $correo, string $clave, array $ubicacion, int $veces): array
{
    $vistas = [];

    foreach (range(1, $veces) as $intento) {
        $respuesta = test()->postJson('/api/terreno/token', [
            'email' => $correo,
            'password' => $clave,
            'dispositivo' => 'app-terreno',
            'acepta_geocerca' => true,
            ...$ubicacion,
        ]);

        $vistas[] = [$respuesta->getStatusCode(), (string) $respuesta->getContent(), $respuesta->headers->get('Retry-After')];
    }

    return $vistas;
}

function oraculo429FallosDe(string $correo): mixed
{
    return RateLimiter::attempts(LimiteDeIntentos::llaveDeLaCuenta($correo));
}

it('con mala precisión, en 12 intentos con el cupo por omisión, la clave buena, la mala y una cuenta inexistente ven la misma secuencia y no gastan el cupo de fallos', function (): void {
    Feature::activate('geocerca-de-terreno');
    $imprecisa = oraculo429Ubicacion(geoPlaza(), 150.0);
    $secuencias = [];

    foreach (oraculo429Variantes() as $variante => [$correo, $clave]) {
        $secuencias[$variante] = oraculo429Secuencia($correo, $clave, $imprecisa, 12);

        expect(oraculo429FallosDe($correo))->toBe(0, $variante);
    }

    expect($secuencias['clave mala'])->toBe($secuencias['clave buena'])
        ->and($secuencias['cuenta inexistente'])->toBe($secuencias['clave buena'])
        ->and(array_column($secuencias['clave buena'], 0))->toBe([...array_fill(0, 10, 422), 429, 429])
        ->and($secuencias['clave buena'][10][2])->toBe('900');
});

it('cruce en dos fases con mala precisión: 5 rechazos de zona y luego 6 claves malas desde dentro dan la misma secuencia sea cual sea la clave de la primera fase', function (): void {
    config(['despacho.geocerca.reintentos_por_precision' => 3]);
    Feature::activate('geocerca-de-terreno');
    $secuencias = [];

    foreach (oraculo429Variantes() as $variante => [$correo, $clave]) {
        $zona = oraculo429Secuencia($correo, $clave, oraculo429Ubicacion(geoPlaza(), 150.0), 5);

        expect(oraculo429FallosDe($correo))->toBe(0, $variante);

        $secuencias[$variante] = [...$zona, ...oraculo429Secuencia($correo, 'otra-clave', oraculo429Ubicacion(geoPlaza(), 12.0), 6)];
    }

    expect($secuencias['clave mala'])->toBe($secuencias['clave buena'])
        ->and($secuencias['cuenta inexistente'])->toBe($secuencias['clave buena'])
        ->and(array_column($secuencias['clave buena'], 0))->toBe([422, 422, 422, 429, 429, 422, 422, 422, 422, 422, 429]);
});

it('con el cupo de zona agotado por la dueña, la clave buena y la mala reciben lo mismo que una cuenta inexistente agotada', function (): void {
    config(['despacho.geocerca.reintentos_por_precision' => 3]);
    Feature::activate('geocerca-de-terreno');
    $imprecisa = oraculo429Ubicacion(geoPlaza(), 150.0);
    $duena = oraculo429Patrullero();
    $nadie = 'nadie-oraculo-429@ejemplo.invalid';

    // La dueña, con GPS malo bajo techo, agota su cupo de zona con su propia clave; lo mismo contra un correo sin cuenta.
    oraculo429Secuencia($duena->email, 'Password123!', $imprecisa, 3);
    oraculo429Secuencia($nadie, 'otra-clave', $imprecisa, 3);

    [$conLaBuena] = oraculo429Secuencia($duena->email, 'Password123!', $imprecisa, 1);
    [$conLaMala] = oraculo429Secuencia($duena->email, 'otra-clave', $imprecisa, 1);
    [$sinCuenta] = oraculo429Secuencia($nadie, 'otra-clave', $imprecisa, 1);

    expect($conLaMala)->toBe($conLaBuena)
        ->and($sinCuenta)->toBe($conLaBuena)
        ->and($conLaBuena[0])->toBe(429)
        ->and(oraculo429FallosDe($duena->email))->toBe(0);
});

it('con mala precisión, un tercero que conoce el correo agota el cupo de zona de la víctima: con mala señal ella recibe 429, con buena posición dentro entra igual', function (): void {
    config(['despacho.geocerca.reintentos_por_precision' => 3]);
    Feature::activate('geocerca-de-terreno');
    $victima = oraculo429Patrullero();
    $imprecisa = oraculo429Ubicacion(geoPlaza(), 150.0);

    expect(array_column(oraculo429Secuencia($victima->email, 'otra-clave', $imprecisa, 4), 0))->toBe([422, 422, 422, 429]);

    [$conMalaSenal] = oraculo429Secuencia($victima->email, 'Password123!', $imprecisa, 1);

    expect($conMalaSenal[0])->toBe(429)
        ->and(oraculo429FallosDe($victima->email))->toBe(0);

    test()->postJson('/api/terreno/token', [
        'email' => $victima->email,
        'password' => 'Password123!',
        'dispositivo' => 'app-terreno',
        'acepta_geocerca' => true,
        ...oraculo429Ubicacion(geoPlaza(), 12.0),
    ])->assertOk()->assertJsonStructure(['token']);
});

it('sin la geocerca, una cuenta inexistente y una existente agotada reciben el mismo 429 (guarda: hoy ya es así)', function (): void {
    $existente = oraculo429Patrullero();
    $nadie = 'nadie-oraculo-429@ejemplo.invalid';

    $conCuenta = [
        ...oraculo429Secuencia($existente->email, 'otra-clave', [], 6),
        // Agotada, ni la clave buena pasa: el mismo 429 que la cuenta que no existe.
        ...oraculo429Secuencia($existente->email, 'Password123!', [], 1),
    ];
    $sinCuenta = oraculo429Secuencia($nadie, 'otra-clave', [], 7);

    expect($sinCuenta)->toBe($conCuenta)
        ->and(array_column($conCuenta, 0))->toBe([422, 422, 422, 422, 422, 429, 429])
        ->and($conCuenta[5][2])->toBe('900');
});
```

Derivación de las listas esperadas (diseño nuevo, fallos=5):
- 12 intentos con mala precisión y el cupo por omisión (10): cobros de zona 1..10 → 422 `ubicacion_imprecisa`; 11.º y
  12.º → 429 con `Retry-After` 900 (ventana fija desde el primero, reloj congelado). La reserva de fallos se toma y se
  devuelve en los 10 primeros; los 429 de zona no la tocan → `attempts` 0. Igual para las tres variantes.
- Cruce (R=3): fase 1, cobros de zona 1..3 → 422; 4.º y 5.º → 429; fallos en 0. Fase 2 (posición aceptada, clave
  mala, camino normal): reservas 1..5 → 422 «credenciales»; 6.ª → 429. Resultado para las tres variantes:
  `[422,422,422,429,429,422,422,422,422,422,429]` (es la lista que con el código de HOY sólo da la clave buena).
- Tercero (R=3): 3 × 422 y el 4.º 429; la víctima con mala señal, 429; con buena posición dentro, el cupo de zona no
  se mira y la reserva de fallos se devuelve al acertar → 200.

**(b)** En `tests/Feature/Geocerca/IngresoEnLaZonaTest.php`:

- Agregar a los `use`, en orden alfabético: `use App\Filament\Pages\Auth\Ingresar;` (primero de la lista) y
  `use Illuminate\Support\Facades\RateLimiter;` (entre `Illuminate\Support\Facades\Event` y
  `Illuminate\Testing\TestResponse`).
- REEMPLAZAR la prueba completa
  `it('(3.7) la clave mala con mala precisión no gasta el cupo de la precisión: la frena el de fallos, con el umbral de siempre', …);`
  por EXACTAMENTE esta (mismo lugar):

```php
it('(3.7) con mala precisión, la clave mala gasta el cupo de zona igual que la buena y no el de fallos', function () {
    cupoDelIngresoAPrueba();
    config(['despacho.geocerca.reintentos_por_precision' => 3]);
    $this->freezeTime();
    Feature::activate('geocerca-de-terreno');

    foreach (range(1, 3) as $intento) {
        ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0), 'otra-clave')->assertUnprocessable()->assertExactJson(geoRechazoPorPrecision());
    }

    ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0), 'otra-clave')->assertStatus(429)->assertJsonPath('codigo_de_error', 'demasiados_intentos');
    // Frenada por el cupo de zona, también la clave buena: el cupo no sabe cuál era y no llega a compararla.
    ingresoDeTerreno(conUbicacion(geoPlaza(), 150.0))->assertStatus(429)->assertJsonPath('codigo_de_error', 'demasiados_intentos');

    expect(rechazosPorPrecision())->toBe(0)
        ->and(Activity::query()->where('log_name', 'seguridad')->where('description', 'Credenciales rechazadas')->count())->toBe(3)
        ->and(RateLimiter::attempts(LimiteDeIntentos::llaveDeLaCuenta($this->patrullero->email)))->toBe(0);

    // Ninguno de esos rechazos gastó el cupo de FALLOS y el de zona no se mira con buena posición: entra.
    ingresoDeTerreno(conUbicacion(geoPlaza()))->assertOk()->assertJsonStructure(['token']);
});
```

- Prueba `(3.8)`: REEMPLAZAR su última línea

```php
    expect(LimiteDeIntentos::llaveDeLaPrecision($this->patrullero))->toBe('intentos:precision:'.$this->patrullero->id);
```

  por EXACTAMENTE

```php
    // Una sola huella del correo por petición, de la que salen las dos llaves; ninguna depende de que la cuenta exista.
    $huella = Ingresar::huellaOSinCorreo($this->patrullero->email);

    expect(LimiteDeIntentos::llaveDeLaZona($this->patrullero->email))->toBe('intentos:zona:'.$huella)
        ->and(LimiteDeIntentos::llavesDelIngreso($this->patrullero->email))->toBe(['cuenta' => 'intentos:cuenta:'.$huella, 'zona' => 'intentos:zona:'.$huella])
        ->and(LimiteDeIntentos::llavesDelIngreso($this->patrullero->email)['cuenta'])->toBe(LimiteDeIntentos::llaveDeLaCuenta($this->patrullero->email))
        ->and(LimiteDeIntentos::llaveDeLaZona('nadie@ejemplo.invalid'))->toBe('intentos:zona:'.Ingresar::huellaOSinCorreo('nadie@ejemplo.invalid'));
```

**(c)** En `tests/Feature/Huella/IngresoConHuellaGeocercaTest.php`, prueba `(h6)`: REEMPLAZAR

```php
        ->and(LimiteDeIntentos::cobrarALaPrecision($this->patrullero))->toBeInt();
```

por EXACTAMENTE

```php
        ->and(LimiteDeIntentos::cobrarALaZona(LimiteDeIntentos::llaveDeLaZona($this->patrullero->email)))->toBeInt();
```

Rojo esperado (antes de tocar `app/`): en el archivo nuevo fallan las cuatro primeras (la clave mala y la cuenta
inexistente gastan hoy el cupo de fallos y reciben el 429 en otra petición) y la guarda PASA. En
`IngresoEnLaZonaTest` fallan (3.7) (la cuarta clave mala responde 422) y (3.8) (no existen `llaveDeLaZona` ni
`llavesDelIngreso`). En `IngresoConHuellaGeocercaTest` falla (h6) (no existen `cobrarALaZona` ni `llaveDeLaZona`).
Todo lo demás pasa. Si la guarda falla en rojo, NO cambiarla: `.superpowers/minimax/oraculo-429/bloqueo.md` con la
salida literal y terminar sin commit.

    bash $S/verificar.sh oraculo-429 1 --rojo '~/bin/carga-segura seg-oraculo -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-oraculo-429 tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php tests/Feature/Geocerca/IngresoEnLaZonaTest.php tests/Feature/Huella/IngresoConHuellaGeocercaTest.php'

### Cambio (solo `app/Support/Seguridad/LimiteDeIntentos.php`, `app/Support/Territorio/IngresoEnLaZona.php`, `app/Http/Controllers/Api/TokenTerrenoController.php`)

Contratos exactos en `LimiteDeIntentos`:

- `public static function llavesDelIngreso(mixed $correo): array` con `@return array{cuenta: string, zona: string}`:
  llama UNA vez a `Ingresar::huellaOSinCorreo($correo)` y devuelve
  `['cuenta' => 'intentos:cuenta:'.$huella, 'zona' => 'intentos:zona:'.$huella]`.
- `llaveDeLaCuenta(mixed $correo): string` conserva firma y resultado (puede delegar en `llavesDelIngreso`).
- `public static function llaveDeLaZona(mixed $correo): string`: `self::llavesDelIngreso($correo)['zona']`.
- `public static function cobrarALaZona(string $llaveDeLaZona): ?int`: `self::reservar($llaveDeLaZona,
  ConfiguracionDeGeocerca::reintentosPorPrecision(), max(1, (int) config('seguridad.fallos_por_cuenta_minutos', 15)) * 60)`.
- Se ELIMINAN `llaveDeLaPrecision()` y `cobrarALaPrecision()`; si `App\Models\User` queda sin uso, se quita su `use`
  (hoy sólo lo usan esas dos, `LimiteDeIntentos.php:8,108,119`).
- Docblocks: el párrafo de clase (`:21-22`) y el del cupo nuevo dicen que el cupo de zona es por huella del correo,
  se cobra antes de comparar la clave en el ingreso con contraseña y nunca se devuelve.

En `IngresoEnLaZona`:

- `public function anotarYResponder(User $usuario, array $extra = []): JsonResponse` (nuevo, con
  `@param array<string, string> $extra`): escribe la fila de bitácora que hoy escribe `responderA()`
  (`login_ubicacion_imprecisa` con `precision_m` o `login_fuera_de_comuna` con `distancia_m`, más `$extra`) y devuelve
  `respuesta()`. NUNCA cobra ningún cupo.
- `responderA(User $usuario, array $extra = [])` (la usa sólo la huella) conserva su comportamiento: si es
  `UBICACION_IMPRECISA`, cobra `LimiteDeIntentos::cobrarALaZona(LimiteDeIntentos::llaveDeLaZona($usuario->email))` y,
  agotado, devuelve el mismo 429 en JSON de hoy sin escribir bitácora; si no, delega en `anotarYResponder()`.
- Docblock de clase: la mala precisión (y desde la Tarea 2 también «fuera de comuna») comparte el cupo de zona.

En `TokenTerrenoController::__invoke()` (criterios, no se dicta la implementación):

- Las llaves salen de UNA llamada: `LimiteDeIntentos::llavesDelIngreso($datos['email'])` reemplaza a
  `LimiteDeIntentos::llaveDeLaCuenta($datos['email'])` en `:150`.
- Con rechazo de mala precisión, ANTES de `reservarFallo()` y de `buscarLaCuenta()`: `cobrarALaZona(<llave zona>)`;
  si no es `null`, `throw LimiteDeIntentos::excepcion($espera)`.
- La reserva de fallos se toma igual que hoy. Se devuelve (`LimiteDeIntentos::acierto`) sin rechazo de zona y con la
  clave buena (como hoy), y con rechazo de mala precisión **siempre**. Con «fuera de comuna», **en esta tarea**, como
  hoy (la Tarea 2 lo cambia).
- Rechazo de zona con clave buena: `$rechazoDeZona->anotarYResponder($usuario)` (nunca `responderA()`: el cupo ya se
  cobró). Con clave mala o sin cuenta: lo de hoy (`anotarElRechazo()` y `respuesta()`).
- `HuellaIngresoController` NO cambia.
- Sin estado en propiedades de instancia. PHPStan nivel 8 sin `@phpstan-ignore` ni línea base nueva.

### Verificación (salida 0)

    bash $S/verificar.sh oraculo-429 1 '~/bin/carga-segura seg-oraculo -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-oraculo-429 tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php tests/Feature/Geocerca/IngresoEnLaZonaTest.php tests/Feature/Huella/IngresoConHuellaGeocercaTest.php'

Salida esperada: todo en verde. Si falla una prueba EXISTENTE de esos archivos distinta de (3.7), (3.8) y (h6) —en
particular la variante «fuera de la comuna» de (3.1), (3.2) o (3.4), que en esta tarea NO deben cambiar de
resultado—, no adaptarla: `bloqueo.md` con la salida literal y terminar sin commit.

### Commit local

`git commit --only -- app/Support/Seguridad/LimiteDeIntentos.php app/Support/Territorio/IngresoEnLaZona.php app/Http/Controllers/Api/TokenTerrenoController.php tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php tests/Feature/Geocerca/IngresoEnLaZonaTest.php tests/Feature/Huella/IngresoConHuellaGeocercaTest.php`,
mensaje (sin atribución a IA):

    La mala precisión cobra el cupo de zona antes de mirar la clave

    Con la geocerca encendida, el rechazo por mala precisión cobraba su
    cupo solo con la contraseña buena y el de fallos solo con la mala,
    así que la petición en que aparecía el 429 confirmaba la contraseña.
    Ahora se cobra un cupo de zona por la huella del correo antes de
    compararla, y esa rama devuelve siempre la reserva de fallos.

## Tarea 2 — «Fuera de comuna» usa el mismo cupo de zona y no el de fallos

### Pruebas de aceptación (primero, en rojo)

**(a)** AGREGAR al final de `tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php` EXACTAMENTE:

```php

it('fuera de la comuna, en 12 intentos con el cupo por omisión, la clave buena, la mala y una cuenta inexistente ven la misma secuencia y no gastan el cupo de fallos', function (): void {
    Feature::activate('geocerca-de-terreno');
    $fuera = oraculo429Ubicacion(geoAlNorte(3000), 12.0);
    $secuencias = [];

    foreach (oraculo429Variantes() as $variante => [$correo, $clave]) {
        $secuencias[$variante] = oraculo429Secuencia($correo, $clave, $fuera, 12);

        expect(oraculo429FallosDe($correo))->toBe(0, $variante);
    }

    expect($secuencias['clave mala'])->toBe($secuencias['clave buena'])
        ->and($secuencias['cuenta inexistente'])->toBe($secuencias['clave buena'])
        ->and(array_column($secuencias['clave buena'], 0))->toBe([...array_fill(0, 10, 422), 429, 429])
        ->and($secuencias['clave buena'][10][2])->toBe('900');
});

it('cruce en dos fases fuera de la comuna: 5 rechazos de zona y luego 6 claves malas desde dentro dan la misma secuencia sea cual sea la clave de la primera fase', function (): void {
    config(['despacho.geocerca.reintentos_por_precision' => 3]);
    Feature::activate('geocerca-de-terreno');
    $secuencias = [];

    foreach (oraculo429Variantes() as $variante => [$correo, $clave]) {
        $zona = oraculo429Secuencia($correo, $clave, oraculo429Ubicacion(geoAlNorte(3000), 12.0), 5);

        expect(oraculo429FallosDe($correo))->toBe(0, $variante);

        $secuencias[$variante] = [...$zona, ...oraculo429Secuencia($correo, 'otra-clave', oraculo429Ubicacion(geoPlaza(), 12.0), 6)];
    }

    expect($secuencias['clave mala'])->toBe($secuencias['clave buena'])
        ->and($secuencias['cuenta inexistente'])->toBe($secuencias['clave buena'])
        ->and(array_column($secuencias['clave buena'], 0))->toBe([422, 422, 422, 429, 429, 422, 422, 422, 422, 422, 429]);
});

it('fuera de la comuna, un tercero que conoce el correo agota el cupo de zona de la víctima: fuera ella recibe 429, con buena posición dentro entra igual', function (): void {
    config(['despacho.geocerca.reintentos_por_precision' => 3]);
    Feature::activate('geocerca-de-terreno');
    $victima = oraculo429Patrullero();
    $fuera = oraculo429Ubicacion(geoAlNorte(3000), 12.0);

    expect(array_column(oraculo429Secuencia($victima->email, 'otra-clave', $fuera, 4), 0))->toBe([422, 422, 422, 429]);

    [$desdeFuera] = oraculo429Secuencia($victima->email, 'Password123!', $fuera, 1);

    expect($desdeFuera[0])->toBe(429)
        ->and(oraculo429FallosDe($victima->email))->toBe(0);

    test()->postJson('/api/terreno/token', [
        'email' => $victima->email,
        'password' => 'Password123!',
        'dispositivo' => 'app-terreno',
        'acepta_geocerca' => true,
        ...oraculo429Ubicacion(geoPlaza(), 12.0),
    ])->assertOk()->assertJsonStructure(['token']);
});
```

Derivación: igual que en la Tarea 1 con 422 `fuera_de_comuna` en la fase de zona. Con el código de HOY, fuera de la
comuna la clave buena da 422 doce veces (y en el cruce `[422×10, 429]`), y la mala o sin cuenta
`[422×5, 429×7]` (en el cruce `[422×5, 429×6]`).

**(b)** En `tests/Feature/Geocerca/IngresoEnLaZonaTest.php`:

- REEMPLAZAR el comentario de bloque que precede a `function cupoDelIngresoAPrueba()` (`:276-280`, el que cita la
  release R3) por EXACTAMENTE:

```php
/*
 * «Fuera de comuna» y la mala precisión comparan la contraseña para dejar constancia de quién lo intentó. Esa
 * comparación la frena el cupo de ZONA (`LimiteDeIntentos::cobrarALaZona`, por la huella del correo, cobrado antes de
 * mirar la clave), no el de fallos: así el 429 llega en la misma petición con la clave buena, la mala y una cuenta
 * inexistente (oráculo del 429, 2026-12-01; reemplaza la decisión de R3 con #346). `cupoDelIngresoAPrueba()` sigue
 * fijando el cupo de fallos, que gastan las claves malas del ingreso normal.
 */
```

- REEMPLAZAR la prueba completa (3.1) (desde
  `it('(3.1) fuera de la comuna, la clave errada repetida llega al 429 del cupo por cuenta con el mismo umbral que el ingreso normal', function (bool $fuera) {`
  hasta `})->with(['fuera de la comuna' => [true], 'ingreso normal' => [false]]);`) por EXACTAMENTE:

```php
it('(3.1) en el ingreso normal, la clave errada repetida llega al 429 del cupo por cuenta; frenada, ni la clave buena pasa', function () {
    cupoDelIngresoAPrueba();
    $this->freezeTime();

    foreach (range(1, (int) config('seguridad.fallos_por_cuenta')) as $intento) {
        ingresoDeTerreno([], 'otra-clave')->assertUnprocessable()->assertJsonPath('codigo_de_error', null);
    }

    ingresoDeTerreno([], 'otra-clave')->assertStatus(429)->assertJsonPath('codigo_de_error', 'demasiados_intentos');
    // Frenada, ni la clave buena pasa: el cupo es de la cuenta.
    ingresoDeTerreno()->assertStatus(429)->assertJsonPath('codigo_de_error', 'demasiados_intentos');

    expect(rechazosPorZona())->toBe(0);
});
```

- REEMPLAZAR la prueba completa
  `it('(3.2) fuera de la comuna, la clave buena no gasta cupo: diez intentos sin 429 y después entra desde dentro', …);`
  por EXACTAMENTE:

```php
it('(3.2) fuera de la comuna, la clave buena y la mala gastan el cupo de zona y no el de fallos: al tope, 429; con buena posición dentro, la buena entra igual', function () {
    cupoDelIngresoAPrueba();
    config(['despacho.geocerca.reintentos_por_precision' => 3]);
    $this->freezeTime();
    Feature::activate('geocerca-de-terreno');

    foreach (['Password123!', 'otra-clave', 'Password123!'] as $clave) {
        ingresoDeTerreno(conUbicacion(geoAlNorte(3000)), $clave)->assertUnprocessable()->assertJsonPath('codigo_de_error', 'fuera_de_comuna');
    }

    $frenado = ingresoDeTerreno(conUbicacion(geoAlNorte(3000)), 'otra-clave')->assertStatus(429)->assertJsonPath('codigo_de_error', 'demasiados_intentos');
    ingresoDeTerreno(conUbicacion(geoAlNorte(3000)))->assertStatus(429)->assertJsonPath('codigo_de_error', 'demasiados_intentos');

    expect((int) $frenado->headers->get('Retry-After'))->toBe(900)
        ->and((string) $frenado->json('message'))->toStartWith('Demasiados intentos.')
        ->and(RateLimiter::attempts(LimiteDeIntentos::llaveDeLaCuenta($this->patrullero->email)))->toBe(0)
        ->and(rechazosPorZona())->toBe(2);

    // El cupo de zona sólo se mira cuando la posición se rechaza: desde dentro, con buena señal, entra.
    ingresoDeTerreno(conUbicacion(geoPlaza()))->assertOk()->assertJsonStructure(['token']);
});
```

- REEMPLAZAR la prueba completa
  `it('(3.4) fuera de la comuna, una cuenta que no existe responde lo mismo y también la frena el cupo', …);`
  por EXACTAMENTE:

```php
it('(3.4) fuera de la comuna, una cuenta que no existe responde lo mismo y también la frena el cupo de zona', function () {
    cupoDelIngresoAPrueba();
    config(['despacho.geocerca.reintentos_por_precision' => 3]);
    $this->freezeTime();
    Feature::activate('geocerca-de-terreno');

    $existe = ingresoDeTerreno(conUbicacion(geoAlNorte(3000)), 'otra-clave');
    $pedir = fn () => $this->postJson('/api/terreno/token', [
        'email' => 'nadie-'.$this->patrullero->id.'@ejemplo.invalid',
        'password' => 'otra-clave',
        'dispositivo' => 'app-terreno',
        ...conUbicacion(geoAlNorte(3000)),
    ]);
    $noExiste = $pedir();

    expect($noExiste->getStatusCode())->toBe($existe->getStatusCode())
        ->and($noExiste->getContent())->toBe($existe->getContent());

    foreach (range(2, 3) as $intento) {
        $pedir()->assertUnprocessable();
    }

    $pedir()->assertStatus(429)->assertJsonPath('codigo_de_error', 'demasiados_intentos');
});
```

Rojo esperado (antes de tocar `app/`): fallan las tres pruebas nuevas de (a), (3.2) (la cuarta, con la clave mala,
responde hoy 422) y (3.4) (la cuarta de la cuenta inexistente responde hoy 422). (3.1) nueva PASA (es el camino
normal, sin cambios). Todo lo demás de los tres archivos pasa.

    bash $S/verificar.sh oraculo-429 2 --rojo '~/bin/carga-segura seg-oraculo -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-oraculo-429 tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php tests/Feature/Geocerca/IngresoEnLaZonaTest.php tests/Feature/Huella/IngresoConHuellaGeocercaTest.php'

### Cambio (`app/Http/Controllers/Api/TokenTerrenoController.php`, `app/Support/Territorio/IngresoEnLaZona.php`, `app/Support/Territorio/ConfiguracionDeGeocerca.php` sólo docblock)

- Con rechazo «fuera de comuna», igual que con la mala precisión: `cobrarALaZona(<llave zona>)` antes de reservar el
  fallo y de comparar la clave (agotado: `throw LimiteDeIntentos::excepcion($espera)`), y la reserva de fallos se
  devuelve SIEMPRE. Queda la tabla de verdad completa de las Decisiones; el cupo de zona no se consulta cuando la
  posición se acepta.
- Comentarios de `TokenTerrenoController`: el de `:119-124` (hoy dice que «fuera de comuna» y la mala precisión «van
  DESPUÉS del cupo de fallos») y el de `:141-149` (hoy dice que la clave acertada devuelve su reserva «aunque … el
  ingreso sea fuera de la comuna») quedan con la regla nueva: los dos rechazos cobran el cupo de zona antes de mirar
  la clave, la reserva de fallos se devuelve siempre en esas ramas, y la respuesta y el momento del 429 no dependen
  de la clave ni de que la cuenta exista.
- Docblock de clase de `IngresoEnLaZona` y de `ConfiguracionDeGeocerca::reintentosPorPrecision()`: el tope cubre los
  dos rechazos de zona del ingreso con contraseña (y la mala precisión de la huella).

### Documentación (misma tarea)

- `docs/DESPLIEGUE.md` (hoy `:2214-2215`), línea de `DESPACHO_GEOCERCA_REINTENTOS_POR_PRECISION`: decir que el tope cubre los
  rechazos de zona («fuera de comuna» y mala precisión) por correo, y que el nombre de la variable se conserva por
  compatibilidad. El docblock de `ConfiguracionDeGeocerca::reintentosPorPrecision()` dice lo mismo sobre el nombre.
- `docs/seguridad/limites-de-intentos.md`:
  - Tabla «Las cinco puertas», fila `POST /api/terreno/token`, columna «Qué cuenta como fallo»: agregar al final
    «. Con la geocerca encendida, los rechazos «fuera de comuna» y de mala precisión no cuentan como fallo, acierte o
    no la clave: van al cupo de zona (abajo)».
  - Renombrar la sección «Cupo de la mala precisión del GPS (ingreso de terreno)» a «Cupo de zona (ingreso de
    terreno con geocerca)» y reemplazar su párrafo por:
    «Con `geocerca-de-terreno` encendido, un ingreso de terreno rechazado por la posición —«fuera de comuna» o
    precisión peor que `precision_maxima_m`— se responde con 422 (`fuera_de_comuna` o `ubicacion_imprecisa`) y gasta
    el cupo de zona, `intentos:zona:{huella del correo}`: `DESPACHO_GEOCERCA_REINTENTOS_POR_PRECISION` (10) cada
    `SEGURIDAD_FALLOS_POR_CUENTA_MINUTOS` (15), ventana fija desde el primero. Con contraseña se cobra ANTES de
    comprobarla, exista o no la cuenta y acierte o no la clave, y nunca se devuelve; esas dos ramas tampoco gastan el
    cupo de fallos ni su tope diario (la reserva se devuelve siempre). Así ni la respuesta ni la petición en que
    aparece el 429 dicen si la contraseña era la buena (oráculo del 429, 2026-12-01). Con huella se cobra sólo por
    mala precisión, tras la firma válida, con la misma llave. Agotado, responde 429 con `Retry-After` y no escribe
    otra fila en la bitácora. Con la posición aceptada el cupo de zona no se mira: una lectura buena dentro de la
    comuna entra igual.»
  - Sección «Riesgo aceptado (César, 25-nov-2026)»: agregar al final un párrafo:
    «**Cupo de zona (dev-8b, 1-dic-2026).** Quien conozca un correo puede agotar con 10 peticiones, desde fuera o con
    mala precisión declarada, el cupo de zona de esa cuenta durante 15 minutos. Efecto: si la persona intenta
    ingresar con mala señal o fuera de la comuna recibe 429 «espera» en vez del 422 que le dice qué corregir. Con
    buena posición dentro de la comuna sigue entrando: el cupo de zona sólo se mira cuando la posición se rechaza, y
    estos intentos no gastan el cupo de fallos, así que no la bloquean en `/login` ni en el panel.»
  - Sección «Fuera de alcance»: `intentos:precision:{id}` pasa a `intentos:zona:{huella del correo}` y «el cupo por
    **precisión**» a «el cupo de **zona**».
- `docs/superpowers/specs/2026-11-24-geocerca-de-graneros-design.md`, al final del §12 «Ajuste del 30-nov (César)»
  (tras el párrafo de `:380-388`), agregar una línea:
  «Ajuste del 1-dic (dev-8b): el cupo del rechazo por precisión pasó a ser el cupo de zona, compartido con «fuera de
  comuna» y cobrado antes de comprobar la cuenta; detalle en `docs/seguridad/limites-de-intentos.md`.»
- `CHANGELOG.md`, bajo `## [Sin publicar]` → `### Seguridad`, como PRIMER ítem:
  «- **El 429 del ingreso de terreno con la geocerca ya no confirma la contraseña.** Con la geocerca encendida, la
  respuesta a «fuera de comuna» y a la mala precisión era la misma con la clave buena y con la mala, pero el 429
  llegaba en otra petición según cuál fuera, y con el cupo de la precisión agotado por la dueña bastaba una petición.
  Ahora los dos rechazos cobran un cupo de zona (`intentos:zona:{huella del correo}`, 10 cada 15 minutos, la misma
  variable `DESPACHO_GEOCERCA_REINTENTOS_POR_PRECISION`) antes de comparar la clave y no gastan el cupo de fallos ni
  su tope diario: un patrullero con la clave correcta fuera de la comuna o con mal GPS ya no queda bloqueado en
  `/login` ni en el panel. Riesgo aceptado: quien conozca un correo puede agotar ese cupo con 10 peticiones y la
  persona, con mala señal o fuera, recibe 429 «espera» en vez de 422; con buena posición dentro entra igual.
  Estados, cuerpos y `Retry-After` no cambian; la app no se actualiza. **Al desplegar:** nada (los contadores
  `intentos:precision:*` en curso quedan huérfanos y vencen solos en 15 minutos). Candado:
  `tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php`.»

### Verificación (salida 0)

    bash $S/verificar.sh oraculo-429 2 '~/bin/carga-segura seg-oraculo -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-oraculo-429 tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php tests/Feature/Geocerca/IngresoEnLaZonaTest.php tests/Feature/Huella/IngresoConHuellaGeocercaTest.php'
    bash $S/verificar.sh oraculo-429 final '~/bin/carga-segura seg-oraculo -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-oraculo-429 tests/Feature/Seguridad tests/Feature/Geocerca tests/Feature/Huella tests/Feature/SegundoFactorDeTerreno tests/Feature/TelefonoVinculado tests/Feature/Auditoria tests/Feature/AbilidadesTokenTerrenoTest.php tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/Consola/AterrizajePorRolTest.php tests/Feature/Consola/RegresoALaSalaTrasIngresarTest.php tests/Feature/CorsAppTest.php tests/Feature/CuentaDesvinculadaNoEntraTest.php tests/Feature/CupoDeRecuperacionPorCuentaTest.php tests/Feature/ErroresDeAccesoSeVenEnElFormularioTest.php tests/Feature/HostDeReverbParaLaAppTest.php tests/Feature/IngresoConElMismoTrabajoTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/Interruptores/SoloElRastroUsaLaCacheTest.php tests/Feature/LimitadoresDeCredencialesCanonicosTest.php tests/Feature/LimitadoresSinLlaveRepetidaTest.php tests/Feature/LimiteCredencialesPorCuentaTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/LimiteDeIntentosTest.php tests/Feature/LimiterAuthPorIpTest.php tests/Feature/LimitesEnLasPuertasTest.php tests/Feature/LlaveCanonicaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/QuitarElRolCierraLaAppDeTerrenoTest.php tests/Feature/RafagaDeIntentosTest.php tests/Feature/RegistroDeIntentosFallidosTest.php tests/Feature/Sitio/RedirectPorRolAlIngresarTest.php tests/Feature/TiempoDelIngresoTest.php tests/Feature/TiempoRealAppTest.php tests/Feature/TokenAppTerrenoTest.php tests/Feature/TokenDeTerrenoEntregaReverbDelClienteTest.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php tests/Feature/VersionMinimaDeTerrenoTest.php tests/Feature/VidaDelTokenDeTerrenoTest.php tests/Unit/ConfigEnvVaciaTest.php'
    bash $S/verificar.sh oraculo-429 final '~/bin/carga-segura seg-oraculo -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-oraculo-429:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
    bash $S/verificar.sh oraculo-429 final 'docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-oraculo-429:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app ./vendor/bin/pint --test app/Support/Seguridad/LimiteDeIntentos.php app/Support/Territorio/IngresoEnLaZona.php app/Support/Territorio/ConfiguracionDeGeocerca.php app/Http/Controllers/Api/TokenTerrenoController.php tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php tests/Feature/Geocerca/IngresoEnLaZonaTest.php tests/Feature/Huella/IngresoConHuellaGeocercaTest.php'
    bash $S/verificar.sh oraculo-429 final 'red-team-fuzzer .'
    bash $S/verificar.sh oraculo-429 final 'universal-pattern-detector --with-semgrep .'

**Escáneres.** Los dos escáneres tienen que salir 0. En la base `8132d664` salen 0 (comprobado por el arquitecto
el 2026-12-01 con estos mismos comandos, antes de sellar): todo hallazgo es nuevo. Si uno sale distinto de 0 y el
hallazgo está en un archivo tocado por este plan, corregirlo y volver a correr EXACTAMENTE el mismo comando con
`verificar.sh … final`. Si no se puede corregir sin salir del alcance, o si el hallazgo está en un archivo no
tocado, escribir `.superpowers/minimax/oraculo-429/bloqueo.md` con la salida literal y terminar sin commit. No
registrar corridas sobre otra ruta con `verificar.sh` ni cambiar el texto del comando.

Si una prueba EXISTENTE fuera de los tres archivos de las tareas falla por el cambio, no adaptarla: `bloqueo.md` con
el nombre de la prueba y la salida literal, y terminar sin commit.

### Commit local

`git commit --only -- app/Http/Controllers/Api/TokenTerrenoController.php app/Support/Territorio/IngresoEnLaZona.php app/Support/Territorio/ConfiguracionDeGeocerca.php tests/Feature/Seguridad/CupoDelIngresoSinOraculoTest.php tests/Feature/Geocerca/IngresoEnLaZonaTest.php docs/seguridad/limites-de-intentos.md docs/superpowers/specs/2026-11-24-geocerca-de-graneros-design.md docs/DESPLIEGUE.md CHANGELOG.md`,
mensaje (sin atribución a IA):

    Fuera de comuna usa el cupo de zona y no el de fallos

    La clave buena devolvía su reserva y la mala no, así que tras cinco
    intentos el 429 aparecía solo con la mala y confirmaba la contraseña.
    Ahora fuera de comuna cobra el cupo de zona antes de comparar la
    clave, igual que la mala precisión, y nunca gasta el de fallos: un
    patrullero con su clave cerca del límite no queda bloqueado en el
    panel. Se documenta el riesgo aceptado del cupo de zona.

Al terminar: `docker rm -f seg-mfa-db-1fc705 seg-mfa-redis-1fc705`.

## Fuera de alcance

- **Cambio de una decisión anterior, ya tomado**: la release R3 (#346) puso «fuera de comuna» en el cupo de FALLOS.
  La sesión dueña del repo (dev-8b) decidió el 2026-12-01 pasarlo al cupo de zona porque bloquear 15 minutos
  `/login` y el panel a un patrullero con la clave correcta cerca del límite comunal o con mal GPS es un costo
  operativo real en una emergencia y no hace falta para cerrar el oráculo. No reabrir esa decisión en este carril.
- Los tamaños de los cupos (`fallos_por_cuenta`, `fallos_por_cuenta_minutos`, `reintentos_por_precision`,
  `intentos_por_ip`) y los nombres de sus variables de entorno: no cambian.
- `HuellaIngresoController`, `SegundoFactorDeTerrenoController`, `bootstrap/app.php`, `routes/**`, `config/**`,
  `LimitarIntentosPorOrigen`, `DevolucionDeCupo`, `vendor/`, `composer.json`, `composer.lock`. Que la huella cobre
  también «fuera de comuna»: no (sin oráculo ahí).
- El cliente (`resources/app-terreno/**`, `android/**`): el contrato no cambia.
- Responder «fuera de comuna» y la mala precisión sin comparar la clave (sin bitácora con quién): cambia la spec
  2026-11-24 §5.2 y lo decide César.
- Las rutas de «NO TOCAR» de la sección Entorno (telefonía, `resources/js/consola/**`, `app/Support/Publico/**`,
  migraciones). Push, PR y cualquier consulta a la API de GitHub.

PLAN_LISTO
