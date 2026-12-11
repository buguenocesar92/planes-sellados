# Plan

Cerrar tres deudas técnicas que dejaron las auditorías del 19-nov: los plazos y topes numéricos de `config/` que leen un `true` del `.env` como 1, las purgas que con un plazo de cero días o negativo lo borran todo, y el período del mapa de calor del panel, que hoy acepta cualquier número del navegador.

## Diagnóstico

Líneas sobre `f9ff646a` (`develop`).

**1. `(int) env()` y `(float) env()` en `config/`: confirmado y peor de lo descrito.**

- `config/avisos.php:96` (`'conservar_dias' => (int) env('AVISOS_CONSERVAR_DIAS', 90)`) y `config/consola.php:28` (`(int) env('CONSOLA_NOVEDADES_CONSERVAR_DIAS', 90)`). `Illuminate\Support\Env` (vendor, `Env.php:257`) convierte la palabra `true` en el booleano `true`, y `(int) true` es 1: `AVISOS_CONSERVAR_DIAS=true` deja la retención de avisos en **un día**, y `avisos:purgar` (`app/Console/Commands/PurgarAvisos.php:39-40`) borra todo lo anterior a ayer.
- Hay un segundo defecto en las mismas líneas: una variable **declarada y vacía** (`AVISOS_CONSERVAR_DIAS=`) devuelve `''`, el valor por omisión de `env()` no se aplica y `(int) ''` es **0**. `subDays(0)` borra todo lo anterior a este instante. `PurgarNovedades.php:32-33` es igual.
- En total hay **63** usos de `(int) env(` / `(float) env(` en `config/`: `avisos.php` (11), `broadcasting.php` (6), `consola.php` (2), `denuncia.php` (5), `despacho.php` (23, entre ellos `rastro_dias:263`, `denuncia_conservacion_dias:417` y el bbox `:420-423`), `horizon.php:229`, `queue.php:27,33` (`block_for` vacío = 0 = sondeo sin espera), `reverb.php:126,138,139`, `sanctum.php:53`, `seguridad.php:39,43,45`, `sitio.php:20`, `transcriptor.php:21`, `vecino.php:46,54`, `vision.php:20,24`. Lista exacta: `grep -rn "(int) env(\|(float) env(" config/`.
- **El patrón del repo ya existe:** `App\Support\VariableDeEntorno::entero()` (`app/Support/VariableDeEntorno.php:45`), usado en `config/alertas-tecnicas.php`, `despacho.php:387-388`, `seguridad.php`, `reverb.php`, etc. Su regla: un valor ausente, vacío o no numérico vale el valor por omisión, **sin aviso** (los archivos de `config/` se leen antes de que exista el log, y con `config:cache` no se vuelven a leer). Su candado es `tests/Unit/ConfigEnvVaciaTest.php`, con el helper `configConEntornoVacio()`.
- **Pero `entero()` tiene el mismo defecto:** `is_scalar(true)` es verdadero y `trim((string) true)` es `'1'`, numérico, así que `VariableDeEntorno::entero(true, 90)` devuelve 1 (`VariableDeEntorno.php:51`). Hoy corrigirlo protege también a `CAPTURAS_*_DIAS` y a los demás que ya lo usan.
- Antecedente: `08a58054` («plazos estrictos») corrigió lo mismo en `App\Support\Trazabilidad\PlazoDeRetencion`, rechazando los booleanos.
- Decisión: seguir el patrón de `VariableDeEntorno` (**valor por omisión**, sin fallar al arrancar): que `entero()` rechace los booleanos, agregar `decimal()` con la misma regla, y migrar los 63 usos. Fallar al arrancar no es el patrón del repo, y un `config:cache` fallido en el despliegue tumba la app entera por una variable secundaria.

**2. Purga con un plazo de cero días o negativo: lo borra todo.** `PurgarAvisos.php:39-40` y `PurgarNovedades.php:32-33` hacen `now()->subDays($dias)` sin mirar el valor: un `AVISOS_CONSERVAR_DIAS=0` explícito (que `entero()` deja pasar a propósito) o uno negativo borra todos los avisos y sus constancias, o todas las notas de traspaso. `PlazoDeRetencion` (trazabilidad) ya falla sin borrar ante un plazo menor a 1: se sigue ese criterio.

**3. `mesesDeCalor` sin límite: confirmado.** `app/Filament/Pages/MapaOperativo.php:98` es `public int $mesesDeCalor = 12` y `:566` lo pasa tal cual a `DatosDelMapa::calor()` (`app/Support/Mapa/DatosDelMapa.php:426`, que hace `now()->subMonthsNoOverflow($meses)` en `:432`). Livewire acepta cualquier entero del navegador: un negativo deja el mapa vacío (fecha futura) y uno enorme recorre todo el histórico. La vista ofrece 3, 6, 12 y 60 (`resources/views/filament/pages/mapa-operativo.blade.php:78-83`). La consola React ya valida su propio parámetro con `Rule::in(self::MESES_DE_CALOR)` (`app/Http/Controllers/Consola/MapaDeSalaController.php:43`, `:121`): ahí no hay deuda. Riesgo real bajo (la página exige `page_mapa_operativo`, interruptor `mapas-del-panel` y segundo factor), pero es una consulta sin techo controlada por el cliente.

**4. Redis: 11 fallos por acierto. Es el patrón normal; no hay tarea.** En producción la cola, la caché y las sesiones están en Redis (`docker-compose.prod.yml:75-77`). Lo que cuenta como `keyspace_miss` es toda lectura de una llave inexistente, y con las colas vacías eso lo produce el sondeo:
- Cada vuelta de un worker de cola sin trabajo: `RedisQueue::pop()` (vendor `Illuminate/Queue/RedisQueue.php:529-565`) ejecuta `ZRANGEBYSCORE` sobre `queues:X:delayed` y `queues:X:reserved` y un `LPOP` sobre `queues:X`, que no existen con la cola vacía: **3 fallos por cola y por vuelta**. `supervisor-1` sondea `avisos` y `default` en cada vuelta (6 fallos); `transcripcion`, `transcripcion-urgente` y `vision` 3 cada uno; la vuelta dura `block_for` = 5 s (`config/queue.php:33`). A eso se suma `Worker::getTimestampOfLastQueueRestart()` (`Worker.php:1000`), que lee `illuminate:queue:restart` en cada vuelta y no existe nunca (el despliegue no usa `queue:restart`).
- Horizon: el maestro y cada uno de los 4 supervisores hacen `LLEN commands:<nombre>` una vez por segundo (`RedisHorizonCommandQueue::pending()`, `Supervisor.php:225/257`, `MasterSupervisor.php:196/220`): unos 5 fallos por segundo.
- Cuenta gruesa: entre 8 y 10 fallos por segundo en reposo, unos 700 000-900 000 por día. Los 2 969 744 fallos medidos son 3 a 4 días de funcionamiento en reposo; los aciertos (268 647) son las sesiones, la caché y el propio trabajo de Horizon. La rama `feature/claude-posiciones-en-vivo-20261118` agrega la cola `posiciones` con su supervisor: subirá los fallos otros ~4 por cada 5 s. No es un defecto.
- Revisado y descartado: Pennant usa la base de datos, no Redis (`config/pennant.php`); los limitadores (`RateLimiter`) leen `attempts` y `:timer`, un fallo por ventana nueva por llave, nada que crezca por petición; no encontré ninguna llave de caché que cambie en cada petición ni un `remember()` cuyo resultado no se guarde.
- Hallazgo menor, sin tarea: `/up` (`bootstrap/app.php:54`) va en el grupo `web` y el healthcheck de Docker lo llama cada 30 s (`Dockerfile:273`, `docker-compose.yml:38`): cada llamada lee una sesión inexistente y **escribe una sesión nueva** en Redis (unas 240 vivas con `SESSION_LIFETIME=120`). El mismo archivo (`:60-66`) explica por qué el diagnóstico no va en `web` por esto mismo. Es poco (KB), y cambiarlo exige rehacer cómo `/up` recibe las cabeceras de seguridad: queda para César decidir.

**5. Carrera de la sala: fuera de este plan.** Confirmada (`resources/js/consola/sala/store.ts:366-389` vuelve a crear la patrulla con cualquier posición; `:391-403` borra al cerrar sin recordar el turno; `App\Events\TurnoActualizado` es `ShouldBroadcastNow` y `VehiculoActualizoPosicion` es `ShouldBroadcast`, en cola). Pero `feature/claude-posiciones-en-vivo-20261118` reescribe justo esas líneas del store (extrae `aplicarPosicion()` y agrega el evento `patrulla/posiciones` por lotes): la corrección va sobre esa rama, en su propio plan (`borrador-plan-sala-turno-cerrado.md`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son dos funciones estáticas que ya existen como utilidad, dos guardas de dos líneas y una lista cerrada de valores.

## Tarea 1

**`VariableDeEntorno::entero()` rechaza los booleanos y nace `VariableDeEntorno::decimal()`.**

Archivos: `app/Support/VariableDeEntorno.php`, `tests/Unit/VariableDeEntornoTest.php` (nuevo).

Reglas:
- En `entero()`, un `bool` vale `$porOmision` (agregar `is_bool($valor) ||` a la condición de la línea 51) y el docblock lo explica (el `true` de `env()` y `(string) true === '1'`; auditoría del 19-nov-2026; mismo defecto que `PlazoDeRetencion`).
- `decimal(mixed $valor, float $porOmision): float` nueva, misma regla: `int` o `float` se devuelven como `float`; `bool`, no escalar, vacío, en blanco o no numérico vale `$porOmision`; un texto numérico se recorta y se convierte (`-34.20` y `0` mandan).
- Nada más cambia en la clase (`interruptor()` y `lista()` quedan igual).

Test de aceptación (`tests/Unit/VariableDeEntornoTest.php`, completo):

```php
<?php

declare(strict_types=1);

use App\Support\VariableDeEntorno;

/*
 * `env()` convierte la palabra «true» en el booleano `true`, y `(int) true` o
 * `(string) true` dan 1: un `AVISOS_CONSERVAR_DIAS=true` mal escrito quedaba en
 * UN día y la purga borraba casi todo (mismo defecto que se corrigió en
 * `PlazoDeRetencion`, auditoría del 19-nov-2026). Un booleano no es un número:
 * vale el valor por omisión.
 */
describe('VariableDeEntorno::entero', function () {
    it('un booleano vale el valor por omisión, nunca 1 ni 0', function () {
        expect(VariableDeEntorno::entero(true, 90))->toBe(90)
            ->and(VariableDeEntorno::entero(false, 90))->toBe(90);
    });

    it('ausente, vacía, en blanco o no numérica vale el valor por omisión', function () {
        foreach ([null, '', '  ', 'noventa', '9O', []] as $valor) {
            expect(VariableDeEntorno::entero($valor, 90))->toBe(90);
        }
    });

    it('un entero o un texto numérico manda, incluido el cero', function () {
        expect(VariableDeEntorno::entero(30, 90))->toBe(30)
            ->and(VariableDeEntorno::entero('30', 90))->toBe(30)
            ->and(VariableDeEntorno::entero(' 45 ', 90))->toBe(45)
            ->and(VariableDeEntorno::entero('0', 90))->toBe(0);
    });
});

describe('VariableDeEntorno::decimal', function () {
    it('un booleano vale el valor por omisión, nunca 1.0 ni 0.0', function () {
        expect(VariableDeEntorno::decimal(true, 2.5))->toBe(2.5)
            ->and(VariableDeEntorno::decimal(false, 2.5))->toBe(2.5);
    });

    it('ausente, vacía, en blanco o no numérica vale el valor por omisión', function () {
        foreach ([null, '', '  ', 'dos', []] as $valor) {
            expect(VariableDeEntorno::decimal($valor, 2.5))->toBe(2.5);
        }
    });

    it('un número o un texto numérico manda, incluidos el cero y los negativos', function () {
        expect(VariableDeEntorno::decimal(2, 2.5))->toBe(2.0)
            ->and(VariableDeEntorno::decimal(1.5, 2.5))->toBe(1.5)
            ->and(VariableDeEntorno::decimal('0.4', 2.5))->toBe(0.4)
            ->and(VariableDeEntorno::decimal(' -34.20 ', 2.5))->toBe(-34.2)
            ->and(VariableDeEntorno::decimal('0', 2.5))->toBe(0.0);
    });
});
```

Verificación:
bash "$S/verificar.sh" deuda-tecnica-19nov 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/VariableDeEntornoTest.php'
bash "$S/verificar.sh" deuda-tecnica-19nov 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/VariableDeEntornoTest.php tests/Unit/ConfigEnvVaciaTest.php'

Commit: `fix(config): un booleano en el .env ya no se lee como 1 en los valores numéricos`

## Tarea 2

**Los 63 `(int) env()` / `(float) env()` de `config/` pasan a `VariableDeEntorno`, con candado.**

Archivos: `config/avisos.php`, `broadcasting.php`, `consola.php`, `denuncia.php`, `despacho.php`, `horizon.php`, `queue.php`, `reverb.php`, `sanctum.php`, `seguridad.php`, `sitio.php`, `transcriptor.php`, `vecino.php`, `vision.php`; `tests/Unit/ConfigEnvVaciaTest.php` (se le agregan bloques al final); `CHANGELOG.md`.

Reglas:
- Transformación mecánica: `(int) env('X', N)` → `VariableDeEntorno::entero(env('X'), N)` y `(float) env('X', N)` → `VariableDeEntorno::decimal(env('X'), N)`, con `use App\Support\VariableDeEntorno;` en cada archivo que no lo tenga. Mismo valor por omisión, misma clave.
- Dos casos a mano: `config/vecino.php:54` queda `VariableDeEntorno::entero(env('VECINO_BITACORA_DIAS'), VariableDeEntorno::entero(env('DESPACHO_DENUNCIA_CONSERVACION_DIAS'), 180))` (el segundo argumento debe ser `int`; pasarle `env()` crudo es un `TypeError` con `strict_types`). `config/sanctum.php:53` queda `VariableDeEntorno::entero(env('SANCTUM_EXPIRACION_MINUTOS'), 0) ?: 60 * 24 * 30` (se conserva el `?:`). `config/despacho.php:192` (dentro del cierre) también se migra.
- `config/app.php:29` (`(bool) env('APP_DEBUG', false)`) **no** se toca: no es numérico y está fuera de alcance.
- Cambio de comportamiento a declarar: una variable numérica declarada **vacía** pasa de valer 0 a valer su valor por omisión. Revisado: ninguna de estas variables aparece declarada vacía en `.env.example` ni en los `docker-compose*.yml`.
- Correr `./vendor/bin/pint` sobre `config/` (el orden de los `use` en `horizon.php` y `sanctum.php`).
- CHANGELOG, en `### Corregido` de `[Sin publicar]`: «**Un `true` o una variable vacía en el `.env` ya no dejan un plazo o un tope en 1 o en 0.** Los valores numéricos de `config/` (plazos de conservación de avisos y notas de traspaso, rastro GPS, topes de intentos, tiempos de espera, el bbox de la comuna, etc.) se leían con `(int) env()`: `AVISOS_CONSERVAR_DIAS=true` valía un día y `AVISOS_CONSERVAR_DIAS=` valía cero, y la purga nocturna borraba de más. Ahora un valor que no es un número —booleano, vacío o texto— vale el valor por omisión documentado. **Al desplegar:** nada que configurar. Candados: `tests/Unit/VariableDeEntornoTest.php`, `tests/Unit/ConfigEnvVaciaTest.php`.»

Test de aceptación: agregar AL FINAL de `tests/Unit/ConfigEnvVaciaTest.php` (usa `configConEntornoVacio()`, definido al principio de ese mismo archivo; no crear un archivo aparte, porque el helper y la constante `ARCHIVO_DE_CONFIG_DEL_MFA` se definirían dos veces):

```php
// Se agrega al final del archivo.

/*
 * Plazos y topes numéricos de config/ leídos con `VariableDeEntorno` y no con
 * `(int) env()` / `(float) env()`.
 *
 * `env()` convierte «true» en el booleano `true` y `(int) true` es 1: un
 * `AVISOS_CONSERVAR_DIAS=true` mal escrito dejaba la retención de avisos en UN
 * día. Y una variable declarada pero vacía daba 0: la purga borraba todo lo
 * anterior a hoy. Mismo defecto que se corrigió en `PlazoDeRetencion`
 * (auditoría del 19-nov-2026).
 */
describe('AVISOS_CONSERVAR_DIAS', function () {
    it('un booleano, vacía o en blanco valen los 90 días por omisión, nunca 1 ni 0', function () {
        foreach (['true', 'false', '(true)', '', '  '] as $valor) {
            expect(configConEntornoVacio('avisos', ['AVISOS_CONSERVAR_DIAS' => $valor])['conservar_dias'])->toBe(90, "AVISOS_CONSERVAR_DIAS={$valor}");
        }
    });

    it('un número explícito manda', function () {
        expect(configConEntornoVacio('avisos', ['AVISOS_CONSERVAR_DIAS' => '30'])['conservar_dias'])->toBe(30);
    });
});

describe('CONSOLA_NOVEDADES_CONSERVAR_DIAS', function () {
    it('un booleano, vacía o en blanco valen los 90 días por omisión, nunca 1 ni 0', function () {
        foreach (['true', 'false', '', '  '] as $valor) {
            expect(configConEntornoVacio('consola', ['CONSOLA_NOVEDADES_CONSERVAR_DIAS' => $valor])['novedades']['conservar_dias'])->toBe(90, "CONSOLA_NOVEDADES_CONSERVAR_DIAS={$valor}");
        }
    });

    it('un número explícito manda', function () {
        expect(configConEntornoVacio('consola', ['CONSOLA_NOVEDADES_CONSERVAR_DIAS' => '45'])['novedades']['conservar_dias'])->toBe(45);
    });
});

describe('DESPACHO_RASTRO_DIAS y DESPACHO_BBOX_*', function () {
    it('un booleano vale el valor por omisión', function () {
        $despacho = configConEntornoVacio('despacho', ['DESPACHO_RASTRO_DIAS' => 'true', 'DESPACHO_BBOX_LAT_MIN' => 'true']);

        expect($despacho['rastro_dias'])->toBe(30)
            ->and($despacho['bbox']['lat_min'])->toBe(-34.20);
    });
});

it('ningún archivo de config/ convierte env() con (int) ni (float)', function () {
    $infractores = [];

    foreach (glob(dirname(__DIR__, 2).'/config/*.php') ?: [] as $archivo) {
        foreach (file($archivo) ?: [] as $numero => $linea) {
            // Los comentarios pueden nombrar el patrón prohibido para explicarlo.
            $codigo = ltrim($linea);
            if (str_starts_with($codigo, '*') || str_starts_with($codigo, '//') || str_starts_with($codigo, '/*')) {
                continue;
            }

            if (preg_match('/\((?:int|float)\)\s*env\(/', $linea) === 1) {
                $infractores[] = basename($archivo).':'.($numero + 1);
            }
        }
    }

    expect($infractores)->toBe([]);
});
```

Verificación:
bash "$S/verificar.sh" deuda-tecnica-19nov 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" deuda-tecnica-19nov 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ConfigEnvVaciaTest.php tests/Unit/VariableDeEntornoTest.php tests/Feature/HorizonConfiguradoTest.php tests/Feature/ConfiguracionDeProduccionTest.php'
bash "$S/verificar.sh" deuda-tecnica-19nov 2 './vendor/bin/pint --test config'

Commit: `fix(config): los plazos y topes numéricos se leen con VariableDeEntorno y no con (int) env()`

## Tarea 3

**`avisos:purgar` y `novedades:purgar` fallan sin borrar con un plazo menor a un día.**

Archivos: `app/Console/Commands/PurgarAvisos.php`, `app/Console/Commands/PurgarNovedades.php`, `tests/Feature/PurgaDeAvisosTest.php`, `tests/Feature/PurgaDeNovedadesTest.php`, `CHANGELOG.md`.

Reglas:
- Justo después de leer `$dias` (`PurgarAvisos.php:39`, `PurgarNovedades.php:32`) y ANTES de calcular `$corte` o borrar nada: si `$dias < 1`, `$this->error("Plazo de conservación inválido ({$dias} días): no se borra nada.")` y `return self::FAILURE;`. Comentario de una o dos líneas con el porqué (`subDays(0)` borra todo lo anterior a este instante; auditoría del 19-nov-2026). El mensaje no lleva datos personales.
- No se toca `EscalarSiNadieAtendio.php:211` (usa el mismo plazo como ventana de lectura, no borra).
- CHANGELOG, en `### Corregido`: «**Las purgas de avisos y de notas de traspaso ya no borran todo con un plazo de cero días.** `AVISOS_CONSERVAR_DIAS=0` (o negativo) dejaba `avisos:purgar` borrando todos los avisos y sus constancias, y lo mismo `novedades:purgar` con `CONSOLA_NOVEDADES_CONSERVAR_DIAS`. Ahora el comando falla sin borrar nada y la tarea programada queda en rojo. Candados: `tests/Feature/PurgaDeAvisosTest.php`, `tests/Feature/PurgaDeNovedadesTest.php`.»

Tests de aceptación. Al final de `tests/Feature/PurgaDeAvisosTest.php` (usa `avisoGuardadoHace()` y `$this->supervisor` del mismo archivo):

```php
// Se agrega al final del archivo.

/*
 * Un plazo de cero días o negativo no es un plazo: con `now()->subDays(0)` la
 * purga borraba todos los avisos anteriores a este instante, y con uno negativo
 * también los de hoy. El comando falla sin borrar nada (mismo criterio que
 * `PlazoDeRetencion`, auditoría del 19-nov-2026).
 */
it('con un plazo de cero días o negativo no borra nada y falla', function (int $dias) {
    config()->set('avisos.conservar_dias', $dias);

    $aviso = avisoGuardadoHace($this->supervisor, 1);
    DB::table('avisos_emitidos')->insert(['tipo' => 'sin_senal', 'sujeto_id' => 1, 'clave' => 'ayer', 'created_at' => now()->subDay()]);

    $this->artisan('avisos:purgar')->assertFailed();

    expect(DB::table('notifications')->where('id', $aviso)->exists())->toBeTrue()
        ->and(DB::table('avisos_emitidos')->where('clave', 'ayer')->exists())->toBeTrue();
})->with([0, -5]);
```

Al final de `tests/Feature/PurgaDeNovedadesTest.php` (usa `notaDeNovedadesHace()` del mismo archivo):

```php
// Se agrega al final del archivo.

it('con un plazo de cero días o negativo no borra nada y falla', function (int $dias) {
    config()->set('consola.novedades.conservar_dias', $dias);

    $nota = notaDeNovedadesHace(1);

    $this->artisan('novedades:purgar')->assertFailed();

    expect(NotaDeNovedades::query()->find($nota->id))->not->toBeNull();
})->with([0, -5]);
```

Verificación:
bash "$S/verificar.sh" deuda-tecnica-19nov 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PurgaDeAvisosTest.php tests/Feature/PurgaDeNovedadesTest.php'
bash "$S/verificar.sh" deuda-tecnica-19nov 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/PurgaDeAvisosTest.php tests/Feature/PurgaDeNovedadesTest.php'

Commit: `fix(retencion): las purgas de avisos y novedades no borran nada con un plazo menor a un día`

## Tarea 4

**El período del mapa de calor del panel sólo acepta lo que ofrece la pantalla.**

Archivos: `app/Filament/Pages/MapaOperativo.php`, `tests/Feature/MapaOperativoTest.php`, `CHANGELOG.md`.

Reglas:
- Constante pública `MESES_DE_CALOR = [3, 6, 12, 60]` en `MapaOperativo` (los mismos del `<select>` de `mapa-operativo.blade.php:78-83`; la vista no cambia), con un docblock corto.
- En `puntosDeCalor()` (`:564-567`): `$meses = in_array($this->mesesDeCalor, self::MESES_DE_CALOR, true) ? $this->mesesDeCalor : 12;` y se pasa `$meses` a `DatosDelMapa::calor()` (se quita el `(int)` sobrante). Comentario de una línea: es una propiedad pública de Livewire y el cliente puede mandar cualquier número.
- No se toca `DatosDelMapa::calor()` ni `MapaDeSalaController` (la consola ya valida con `Rule::in`).
- CHANGELOG, en `### Corregido`: «**El mapa de calor del panel sólo acepta los períodos de su lista** (3, 6 y 12 meses, y todo el histórico). Era una propiedad que el navegador podía cambiar a cualquier número; ahora un valor fuera de la lista vale el último año. Candado: `tests/Feature/MapaOperativoTest.php`.»

Test de aceptación, al final de `tests/Feature/MapaOperativoTest.php` (usa `usuarioDelMapa()`, el `beforeEach` del archivo y los `use` que ya tiene: `EstadoIncidente`, `Incidente`, `MapaOperativo`, `Roles`):

```php
// Se agrega al final del archivo.

/*
 * `mesesDeCalor` es una propiedad pública de Livewire: el navegador puede
 * mandar cualquier número, no sólo los del <select> (3, 6, 12, 60). Un valor
 * fuera de esa lista vale el año por omisión: ni un negativo deja el mapa
 * vacío ni un número enorme recorre todo el histórico (deuda técnica del
 * 19-nov-2026).
 */
it('el mapa de calor sólo acepta los períodos que ofrece la pantalla', function (int $meses, int $esperados) {
    Incidente::factory()->create(['estado' => EstadoIncidente::Resuelto, 'latitud' => -34.0672, 'longitud' => -70.7271, 'created_at' => now()->subMonths(2)]);
    Incidente::factory()->create(['estado' => EstadoIncidente::Resuelto, 'latitud' => -34.0672, 'longitud' => -70.7271, 'created_at' => now()->subYears(3)]);

    $this->actingAs(usuarioDelMapa(Roles::JEFATURA));

    $pagina = new MapaOperativo;
    $pagina->mesesDeCalor = $meses;

    expect($pagina->puntosDeCalor())->toHaveCount($esperados);
})->with([
    'tres meses' => [3, 1],
    'todo el histórico' => [60, 2],
    'negativo' => [-5, 1],
    'cero' => [0, 1],
    'enorme' => [100000, 1],
    'fuera de la lista' => [7, 1],
]);
```

(En rojo fallan `negativo`, `cero` y `enorme`; `fuera de la lista` pasa antes y después y queda como regresión.)

Verificación:
bash "$S/verificar.sh" deuda-tecnica-19nov 4 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MapaOperativoTest.php --filter=períodos'
bash "$S/verificar.sh" deuda-tecnica-19nov 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MapaOperativoTest.php tests/Feature/MapasDelPanelTest.php'

Commit: `fix(mapa): el período del mapa de calor del panel se acota a los valores que ofrece la pantalla`

## Tarea final

Cada comando con bash "$S/verificar.sh" deuda-tecnica-19nov final '<cmd>':
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*
/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*
npm run test:js
node --test tests/js/*.test.js
npx tsc --noEmit
./vendor/bin/phpstan analyse --memory-limit=2G
./vendor/bin/pint --test
red-team-fuzzer .
universal-pattern-detector --with-semgrep .

(No toca UI pública ni de consola: sin Playwright. La vista del mapa del panel no cambia.)

## Fuera de alcance

- La carrera de la posición tardía en la sala (ítem 4 del encargo): va en `borrador-plan-sala-turno-cerrado.md`, sobre `feature/claude-posiciones-en-vivo-20261118`.
- Redis: no hay defecto en la tasa de fallos (ver Diagnóstico, punto 4). Sacar `/up` del grupo `web` para que el healthcheck no abra una sesión cada 30 s queda para que César decida.
- La guarda de plazo menor a 1 en `vehiculos:purgar-rastro` (`despacho.rastro_dias`) y en las demás purgas con plazo en `config/` (fotos, audios, denuncias): mismo riesgo con un `0` explícito, pero tocan muchos tests de fotos y audios; plan aparte.
- Fallar al arrancar ante un valor mal escrito (en vez de caer al valor por omisión) o avisarlo en `doctor`/«Salud del sistema»: no es el patrón del repo; si se quiere, plan aparte.
- `(bool) env('APP_DEBUG', false)` en `config/app.php` y cualquier `env()` fuera de `config/`.
- Valores negativos en los topes y tiempos (`entero()` sigue dejando pasar un negativo explícito).

PLAN_LISTO
