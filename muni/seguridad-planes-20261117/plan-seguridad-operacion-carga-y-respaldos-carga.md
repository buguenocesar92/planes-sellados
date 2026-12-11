# Plan

Prueba de carga reproducible y versionada en `tools/carga/`: k6 (imagen fijada por versión y digest) contra un entorno EFÍMERO que el propio guion levanta en una red Docker interna, con tres escenarios (N vecinos denunciando, N patrullas mandando lotes de posiciones, N operadores con la sala abierta por sondeo y Reverb), escalones de carga y un informe con p50/p95/p99, fallas y el escalón donde cada operación se degrada. Nunca contra producción.

## Diagnóstico

Lo que ya existe (líneas sobre `f9ff646a`, `develop`):

- **Sólo Reverb tiene prueba de carga.** `app/Console/Commands/PruebaDeCargaReverb.php:62` (`carga:reverb`) mide la latencia de entrega de `vehiculo.posicion` a N operadores, pero llama a `Vehiculo::registrarPosicion()` dentro del proceso: no pasa por HTTP, ni por los limitadores, ni por Octane, y no mide denuncias ni lotes de posiciones. Corre dentro del `docker compose` de desarrollo (`tools/carga-reverb/README.md`), no en un entorno efímero. Se conserva tal cual: este plan la cita para la latencia fina de Reverb.
- **El arnés de escenarios de terreno ya sabe levantar un Laravel efímero**: `tools/escenarios-terreno/correr.sh` (guarda contra `CI` fuera de Actions en :23-28, rechazo de `.env` en :42-45, MariaDB en tmpfs + Redis + app con nombre único por corrida y borrado en `trap`, :54-63 y :95-111, chequeo de memoria :89-90). Sirve `artisan serve` y publica un puerto al host. Este plan reutiliza su forma, pero: (a) red `--internal` sin puertos publicados (k6 corre dentro de la misma red), (b) Octane+FrankenPHP con los topes de `docker-compose.yml` (app 1g/2 CPU, reverb 512m/1, worker 896m/1, db 1g/1, redis 256m/0,5) y `--workers=2 --max-requests=100` como `docker/docker-entrypoint.prod.sh:95-101`, (c) Reverb y un worker de cola reales (las posiciones y las denuncias difunden por la cola).
- **Sembrado de patrullas válido**: `app/Console/Commands/EscenarioDeTerreno.php:67-112` (`terreno:escenario sembrar`, sólo `testing`) crea patrullero + móvil + turno abierto + token `['terreno']` y lo imprime en JSON. Se reutiliza por `Artisan::call` con un `BufferedOutput` propio (con `Artisan::output()` la salida de una llamada anidada se pisa).
- **Sesión de operador ya pasada por MFA**: `app/Support/CargaReverb/SesionDeOperador.php:35` (`abrir(User)` → cookie cifrada + CSRF). Comprobado: esa cookie abre `GET /consola/sala/estado` (`routes/consola.php:92`, pila `web, auth, auth.session, throttle:consola, mfa, mfa.fuerte, can:access_panel_admin` en :63-85).
- **Rutas medidas**: `GET /denuncia/sin-javascript` + `POST /denuncia` (`routes/web.php:370-379`, `throttle:denuncia-ciudadana` = 30/min y 60/h por IP + 3/min y 10/h por RUT, `app/Providers/AppServiceProvider.php:735-749`); el formulario Blade trae `_token`, `formulario_emitido_en` (testigo de un solo uso, mínimo 3 s: `app/Http/Requests/Concerns/ConSenueloYTestigoDeTiempo.php:39`) y el `<select name="tipo_incidente_id">` (`resources/views/denuncia/partials/formulario-sin-javascript.blade.php:40-44,221`). Éxito = 302 a `denuncia.sin-js` (`app/Http/Controllers/DenunciaCiudadanaController.php:131-136`); con `Accept: application/json` una validación fallida es 422. `POST /api/patrullero/ubicacion/lote` (`routes/api.php:157`, `throttle:terreno-rastro` = 30 lotes/min por cuenta, `AppServiceProvider.php:596-601`; hasta 100 puntos, responde 200 `{aceptados, rechazados}`, `app/Http/Controllers/Api/PatrulleroController.php:709-780`; exige `X-Terreno-Version` entero de 1-9 dígitos, `app/Http/Middleware/ExigirVersionMinimaDeTerreno.php:70-75`). La sala sondea `consola.sala.estado` cada 60 s y cada 10 s en contingencia (`resources/js/consola/sala/alDia.ts:18`, `useSalaEnVivo.ts:290-303`).
- **Los limitadores por IP no se tocan**: `config/proxies.php:42-45` confía por omisión en los rangos privados, así que k6 —dentro de la red privada del entorno— puede declarar en `X-Forwarded-For` una IP distinta por vecino simulado. Se usa 198.18.0.0/15 (RFC 2544, reservado para pruebas de rendimiento). Ningún limitador se apaga ni se agrega un bypass al código.
- **Herramienta**: el repo no usa ninguna herramienta de carga HTTP. Se elige **k6 en contenedor** (`grafana/k6:2.3.0@sha256:2dd4756ec6e14e62778916e1eb850108e4b499304c02df56760fa0bdb0fba0b8`, publicada el 2026-10-24, comprobado en Docker Hub): binario único, escenarios por ejecutor, métricas propias con p50/p95/p99 en `handleSummary`, WebSocket nativo (`k6/websockets`) para Reverb, sin dependencias en `package.json` ni en `composer.json`. Fijada por digest: la misma imagen siempre. Comprobado ejecutando: los tres guiones de este plan pasan `k6 inspect` en esa imagen y la guarda aborta con código 107 ante `https://seguridad.municipalidadgraneros.cl`.
- **Candado que este plan dispara a propósito**: `tests/Feature/PatrulleroEsRolExcluyenteTest.php:165-194` lista los archivos de `app/` que reparten roles; `carga:preparar` asigna el rol `operador` (un rol fijo a una cuenta que crea el propio comando, como `PruebaDeCargaReverb.php`), así que se agrega a la lista. Comprobado: sin agregarlo el candado queda en rojo.

Qué falta: el guion, los escenarios HTTP, el sembrado de credenciales de la corrida, el informe por escalones y la documentación.

Prototipado y probado fuera del repo (copiado temporalmente al worktree y borrado después): Tarea 1 (11 casos Pest en verde, PHPStan nivel 8 y Pint limpios), Tareas 2, 4 y 5 (27 casos `node --test` en verde, `shellcheck` limpio), Tarea 3 (`k6 inspect` de los tres guiones). **No** se corrió una carga real (por la memoria del servidor): el primer `tools/carga/correr.sh` de verdad lo corre el arquitecto (ver «Fuera de alcance»).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son guiones y un comando de sembrado; las piezas puras (guarda, datos, lectura del formulario, resumen) son funciones sueltas probadas por separado.

## Tarea 1

**`php artisan carga:preparar` (oculto, sólo `testing`).** Siembra M patrullas (reutilizando `terreno:escenario sembrar`) y O operadores con sesión de sala, e imprime en UNA línea JSON `{patrullas:[{token}], operadores:[{cookie:{nombre,valor}, csrf}], reverb:{key}}`. Fuera de `testing` se niega antes de tocar nada (mismo candado que `EscenarioDeTerreno.php:47-58`), sin opción `--force`. Rangos: patrullas 1-200, operadores 1-100. Correos `carga-sala+<azar>@seguridad.test`.

Archivos: `app/Console/Commands/PrepararPruebaDeCarga.php` (nuevo), `tests/Feature/Carga/PrepararPruebaDeCargaTest.php` (nuevo), `tests/Feature/PatrulleroEsRolExcluyenteTest.php` (agregar `'app/Console/Commands/PrepararPruebaDeCarga.php',` a `$conocidos` entre `CuentasDemo.php` y `ProvisionEnvironment.php`, con un comentario de una línea: asigna UN rol fijo, `operador`, a cuentas que crea el propio comando, sólo en `testing`).

Implementación de referencia (probada):

`app/Console/Commands/PrepararPruebaDeCarga.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Models\User;
use App\Support\CargaReverb\SesionDeOperador;
use App\Support\Roles;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Str;
use JsonException;
use Symfony\Component\Console\Output\BufferedOutput;

/**
 * Siembra lo que la prueba de carga necesita y entrega sus credenciales en un
 * JSON por la salida estándar (tools/carga/correr.sh, tools/carga/README.md).
 *
 * - Patrullas: una por móvil, con turno abierto y token de terreno, sembradas
 *   por `terreno:escenario sembrar` (el mismo arnés de los escenarios de
 *   terreno: no se repite cómo se arma una patrulla válida).
 * - Operadores: cuentas con el rol `operador` y una sesión web ya pasada por
 *   el MFA (`SesionDeOperador`, la misma de `carga:reverb`).
 *
 * SÓLO EXISTE PARA LA PRUEBA DE CARGA, que corre contra una base efímera:
 * entrega tokens y sesiones, así que fuera de `testing` se niega antes de
 * tocar nada y no tiene opción que lo salte.
 */
class PrepararPruebaDeCarga extends Command
{
    protected $signature = 'carga:preparar
        {--patrullas=10 : Cuántas patrullas con turno abierto y token (1 a 200)}
        {--operadores=5 : Cuántos operadores con sesión de sala (1 a 100)}';

    protected $description = 'Prueba de carga: siembra patrullas y operadores y entrega sus credenciales (sólo en testing).';

    protected $hidden = true;

    public function handle(): int
    {
        $entorno = (string) $this->laravel->environment();

        if ($entorno !== 'testing') {
            $this->error($entorno === 'production'
                ? 'La preparación de la prueba de carga no corre en producción: entrega tokens y sesiones.'
                : "La preparación de la prueba de carga sólo corre en testing (este entorno es «{$entorno}»).");

            return self::FAILURE;
        }

        $patrullas = $this->entero('patrullas', 1, 200);
        $operadores = $this->entero('operadores', 1, 100);

        if ($patrullas === null || $operadores === null) {
            return self::FAILURE;
        }

        $tokens = [];

        for ($n = 1; $n <= $patrullas; $n++) {
            // Buffer propio: `Artisan::output()` se pisa con cada llamada anidada.
            $salida = new BufferedOutput;
            Artisan::call('terreno:escenario', ['accion' => 'sembrar'], $salida);

            try {
                /** @var array{token: string} $patrulla */
                $patrulla = json_decode(trim($salida->fetch()), true, flags: JSON_THROW_ON_ERROR);
            } catch (JsonException) {
                $this->error('terreno:escenario no entregó una patrulla.');

                return self::FAILURE;
            }

            $tokens[] = ['token' => $patrulla['token']];
        }

        $sesiones = [];

        for ($n = 1; $n <= $operadores; $n++) {
            $usuario = User::query()->create([
                'name' => "Operador de carga {$n}",
                'email' => 'carga-sala+'.Str::lower(Str::random(10)).'@seguridad.test',
                'password' => Hash::make(Str::random(40)),
            ]);
            $usuario->assignRole(Roles::OPERADOR);

            $sesion = SesionDeOperador::abrir($usuario);
            $sesiones[] = ['cookie' => $sesion['cookie'], 'csrf' => $sesion['csrf']];
        }

        $this->line(json_encode([
            'patrullas' => $tokens,
            'operadores' => $sesiones,
            'reverb' => ['key' => (string) config('broadcasting.connections.reverb.key')],
        ], JSON_THROW_ON_ERROR | JSON_UNESCAPED_SLASHES));

        return self::SUCCESS;
    }

    private function entero(string $opcion, int $minimo, int $maximo): ?int
    {
        $valor = filter_var($this->option($opcion), FILTER_VALIDATE_INT, ['options' => ['min_range' => $minimo, 'max_range' => $maximo]]);

        if ($valor === false) {
            $this->error("--{$opcion} tiene que ser un entero entre {$minimo} y {$maximo}.");

            return null;
        }

        return $valor;
    }
}
```

Test de aceptación:

`tests/Feature/Carga/PrepararPruebaDeCargaTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\Turno;
use App\Models\User;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\File;
use Laravel\Sanctum\PersonalAccessToken;
use Symfony\Component\Console\Output\BufferedOutput;

uses(RefreshDatabase::class);

/*
 * `carga:preparar` siembra las patrullas y los operadores de la prueba de
 * carga (tools/carga/README.md) y entrega sus credenciales por la salida
 * estándar. Lo primero es el candado: fuera de `testing` no hace nada.
 * Después, que lo que entrega sirve de verdad contra la API y la sala.
 */
beforeEach(function () {
    // Sesiones en archivo (el driver `array` no guarda nada entre la escritura
    // y la petición), en una carpeta propia de la prueba: SesionDeOperadorDeCargaTest.
    $this->sesiones = sys_get_temp_dir().'/sesiones-preparar-carga-'.bin2hex(random_bytes(6));
    File::ensureDirectoryExists($this->sesiones, 0700);
    config(['session.driver' => 'file', 'session.files' => $this->sesiones]);
    $this->seed(RolesSeeder::class);
});

afterEach(function () {
    File::deleteDirectory($this->sesiones);
});

/** @return array{codigo: int, salida: string} */
function prepararCarga(string $opciones): array
{
    $salida = new BufferedOutput;
    $codigo = Artisan::call('carga:preparar '.$opciones, [], $salida);

    return ['codigo' => $codigo, 'salida' => $salida->fetch()];
}

it('se niega fuera de testing sin crear cuentas, turnos ni tokens', function (string $entorno) {
    $usuarios = User::query()->count();
    app()->detectEnvironment(fn (): string => $entorno);

    $r = prepararCarga('--patrullas=1 --operadores=1');

    expect($r['codigo'])->toBe(1)
        ->and($r['salida'])->not->toContain('"token"')
        ->and(User::query()->count())->toBe($usuarios)
        ->and(Turno::query()->count())->toBe(0)
        ->and(PersonalAccessToken::query()->count())->toBe(0);
})->with(['production', 'local', 'staging']);

it('no ofrece ninguna opción para saltarse el candado', function () {
    app()->detectEnvironment(fn (): string => 'production');

    expect(fn () => $this->artisan('carga:preparar --force'))->toThrow(RuntimeException::class);
});

it('rechaza cantidades fuera de rango', function (string $opciones) {
    expect(prepararCarga($opciones)['codigo'])->toBe(1)
        ->and(PersonalAccessToken::query()->count())->toBe(0);
})->with(['--patrullas=0', '--patrullas=201', '--operadores=0', '--operadores=abc']);

it('entrega patrullas cuyo token manda un lote de posiciones de verdad', function () {
    $r = prepararCarga('--patrullas=2 --operadores=1');
    $plan = json_decode(trim($r['salida']), true, flags: JSON_THROW_ON_ERROR);

    expect($r['codigo'])->toBe(0)
        ->and($plan['patrullas'])->toHaveCount(2)
        ->and(Turno::query()->abiertos()->count())->toBe(2);

    $this->withToken($plan['patrullas'][1]['token'])
        ->withHeader('X-Terreno-Version', '999999999')
        ->postJson('/api/patrullero/ubicacion/lote', ['puntos' => [
            ['latitud' => -34.07, 'longitud' => -70.73],
            ['latitud' => -34.071, 'longitud' => -70.731],
        ]])
        ->assertOk()
        ->assertJson(['aceptados' => 2, 'rechazados' => 0]);
});

it('entrega operadores con rol de operador y una sesión que abre el estado de la sala', function () {
    $plan = json_decode(trim(prepararCarga('--patrullas=1 --operadores=2')['salida']), true, flags: JSON_THROW_ON_ERROR);

    expect($plan['operadores'])->toHaveCount(2)
        ->and(User::role(Roles::OPERADOR)->where('email', 'like', 'carga-sala+%')->count())->toBe(2);

    $sesion = $plan['operadores'][0];

    $this->withCredentials()
        ->withUnencryptedCookie($sesion['cookie']['nombre'], $sesion['cookie']['valor'])
        ->getJson('/consola/sala/estado')
        ->assertOk();
});

it('no aparece en la lista de comandos', function () {
    Artisan::call('list');

    expect(Artisan::output())->not->toContain('carga:preparar');
});
```

Verificación:

```
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Carga/PrepararPruebaDeCargaTest.php'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/Carga/PrepararPruebaDeCargaTest.php tests/Feature/PatrulleroEsRolExcluyenteTest.php tests/Feature/EscenarioDeTerrenoTest.php tests/Feature/SesionDeOperadorDeCargaTest.php'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 1 './vendor/bin/phpstan analyse --memory-limit=2G app/Console/Commands/PrepararPruebaDeCarga.php'
```

Commit: `feat(carga): comando oculto que siembra patrullas y operadores para la prueba de carga`

## Tarea 2

**Piezas puras de la prueba (`tools/carga/lib/`)**, en JavaScript plano (sin módulos de k6 ni de Node, sin separadores numéricos `1_000`: las importan los guiones de k6 y `node --test`):

- `guarda.js`: `exigirDestinoLocal(url)` sólo acepta `http://` o `ws://` hacia `carga-app`, `carga-reverb`, `127.0.0.1` o `localhost` (puerto opcional). Rechaza https, dominios, IPs de red, `user@host` y sufijos.
- `datos.js`: RUT ficticios correlativos desde 40.000.000 con DV módulo 11, teléfonos `+5690000NNNN`, IPs de 198.18.0.0/15 y puntos alrededor del centro de Graneros dentro del bbox de `config/despacho.php:419-424`.
- `formulario.js`: `leerFormulario(html)` → `{token, testigo, tipo}`; error si falta algo (nunca envía a ciegas).

`tools/carga/lib/guarda.js`:

```js
/**
 * La guarda de destino de la prueba de carga (tools/carga/README.md).
 *
 * La prueba sólo puede pegarle al entorno efímero que levanta
 * `tools/carga/correr.sh`: los nombres de sus contenedores en su red interna,
 * o la propia máquina. Cualquier otro host -el de producción, una IP de la
 * VPN, un dominio- se rechaza antes de mandar una sola petición. Sin https a
 * propósito: el entorno efímero no tiene certificado, y un https sólo puede
 * significar un servidor de verdad.
 *
 * JavaScript plano, sin módulos de k6 ni de Node: lo importan los guiones de
 * k6 y lo prueba `node --test` (tests/js/carga-lib.test.js).
 */
export const HOSTS_LOCALES = ['carga-app', 'carga-reverb', '127.0.0.1', 'localhost'];

const FORMA = /^(http|ws):\/\/([a-z0-9.-]+)(?::(\d{1,5}))?\/?$/;

export function exigirDestinoLocal(url) {
    const partes = FORMA.exec(String(url ?? ''));

    if (partes === null || !HOSTS_LOCALES.includes(partes[2])) {
        throw new Error(`La prueba de carga sólo corre contra el entorno efímero local (${HOSTS_LOCALES.join(', ')}); se rechazó «${url}».`);
    }

    return String(url).replace(/\/$/, '');
}
```

`tools/carga/lib/datos.js`:

```js
/**
 * Datos FICTICIOS de la prueba de carga: nada sale de una lista real.
 *
 * - RUT: correlativos desde 40.000.000 con su dígito verificador calculado
 *   (módulo 11), para que pasen la validación. No se leen de ninguna parte.
 * - Teléfono: 9 0000 NNNN, generado.
 * - IP de origen: el rango 198.18.0.0/15, reservado para pruebas de
 *   rendimiento (RFC 2544): ninguna persona navega desde ahí. Va en
 *   X-Forwarded-For, que la app acepta sólo de los intermediarios de la red
 *   privada (config/proxies.php): así cada vecino simulado tiene su propio
 *   cupo, como en la calle, sin tocar los limitadores.
 * - Posiciones: alrededor del centro de Graneros, dentro del bbox de
 *   config/despacho.php.
 *
 * JavaScript plano: lo importan los guiones de k6 y lo prueba node --test.
 */
export function digitoVerificador(cuerpo) {
    let suma = 0;
    let factor = 2;

    for (const cifra of String(cuerpo).split('').reverse()) {
        suma += Number(cifra) * factor;
        factor = factor === 7 ? 2 : factor + 1;
    }

    const resto = 11 - (suma % 11);

    return resto === 11 ? '0' : resto === 10 ? 'K' : String(resto);
}

export function rutFicticio(n) {
    const cuerpo = 40000000 + (Number(n) % 10000000);

    return `${cuerpo}-${digitoVerificador(cuerpo)}`;
}

export function telefonoFicticio(n) {
    return `+5690000${String(Number(n) % 10000).padStart(4, '0')}`;
}

export function ipFicticia(n) {
    const i = Number(n) % 131072;

    return `198.${18 + Math.floor(i / 65536)}.${Math.floor((i % 65536) / 256)}.${i % 256}`;
}

const CENTRO = { latitud: -34.065, longitud: -70.727 };

export function puntoEnGraneros(n) {
    const paso = Number(n) % 1000;

    return {
        latitud: Number((CENTRO.latitud + (paso % 40) * 0.0005).toFixed(6)),
        longitud: Number((CENTRO.longitud + Math.floor(paso / 40) * 0.0005).toFixed(6)),
    };
}
```

`tools/carga/lib/formulario.js`:

```js
/**
 * Lee del HTML de /denuncia/sin-javascript lo que el envío necesita: el token
 * CSRF, el testigo de tiempo (de un solo uso) y un tipo de incidente ofrecido.
 * Es lo mismo que hace el navegador de un vecino sin JavaScript.
 *
 * JavaScript plano: lo importan los guiones de k6 y lo prueba node --test.
 */
const valorDe = (html, nombre) => {
    const encontrado = new RegExp(`name="${nombre}"[^>]*?value="([^"]+)"`).exec(html)
        ?? new RegExp(`value="([^"]+)"[^>]*?name="${nombre}"`).exec(html);

    return encontrado === null ? null : encontrado[1];
};

export function leerFormulario(html) {
    const texto = String(html ?? '');
    const token = valorDe(texto, '_token');
    const testigo = valorDe(texto, 'formulario_emitido_en');
    const select = /<select[^>]*name="tipo_incidente_id"[\s\S]*?<\/select>/.exec(texto);
    const tipo = select === null ? null : /<option[^>]*value="(\d+)"/.exec(select[0]);

    if (token === null || testigo === null || tipo === null) {
        throw new Error('El formulario de la denuncia no trae el token, el testigo o un tipo de incidente.');
    }

    return { token, testigo, tipo: Number(tipo[1]) };
}
```

Test de aceptación:

`tests/js/carga-lib.test.js`:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { exigirDestinoLocal } from '../../tools/carga/lib/guarda.js';
import { digitoVerificador, ipFicticia, puntoEnGraneros, rutFicticio, telefonoFicticio } from '../../tools/carga/lib/datos.js';
import { leerFormulario } from '../../tools/carga/lib/formulario.js';

/*
 * Las piezas puras de la prueba de carga (tools/carga/README.md): la guarda
 * que impide pegarle a otra cosa que el entorno efímero, los datos ficticios
 * y la lectura del formulario de la denuncia.
 */
test('la guarda acepta sólo el entorno efímero y la propia máquina', () => {
    for (const url of ['http://carga-app:8000', 'ws://carga-reverb:8080', 'http://127.0.0.1:8123/', 'http://localhost']) {
        assert.equal(exigirDestinoLocal(url), url.replace(/\/$/, ''));
    }
});

test('la guarda rechaza producción, https, IPs de red y cualquier truco de URL', () => {
    for (const url of [
        'https://seguridad.municipalidadgraneros.cl',
        'http://seguridad.municipalidadgraneros.cl',
        'https://carga-app:8000',
        'http://10.8.0.1:8050',
        'http://192.168.1.10',
        'http://carga-app.municipalidadgraneros.cl',
        'http://localhost@seguridad.municipalidadgraneros.cl',
        'http://carga-app:8000/../@evil',
        'http://127.0.0.1.nip.io',
        '',
        undefined,
    ]) {
        assert.throws(() => exigirDestinoLocal(url), /entorno efímero local/, String(url));
    }
});

test('los RUT ficticios pasan el módulo 11 y no se repiten', () => {
    assert.equal(digitoVerificador(11111111), '1');
    assert.equal(digitoVerificador(12345678), '5');
    assert.equal(digitoVerificador(10000013), 'K');
    const ruts = new Set(Array.from({ length: 500 }, (_, n) => rutFicticio(n)));
    assert.equal(ruts.size, 500);

    for (const rut of ruts) {
        const [cuerpo, dv] = rut.split('-');
        assert.ok(Number(cuerpo) >= 40000000, rut);
        assert.equal(digitoVerificador(cuerpo), dv);
    }
});

test('los teléfonos son chilenos de 9 dígitos y ficticios', () => {
    assert.match(telefonoFicticio(7), /^\+5690000\d{4}$/);
});

test('las IP salen del rango de pruebas de rendimiento y son distintas', () => {
    const ips = Array.from({ length: 1000 }, (_, n) => ipFicticia(n));
    assert.equal(new Set(ips).size, 1000);

    for (const ip of ips) {
        assert.match(ip, /^198\.(18|19)\.\d{1,3}\.\d{1,3}$/);
    }
});

test('los puntos caen dentro del bbox de Graneros', () => {
    for (let n = 0; n < 2000; n += 7) {
        const { latitud, longitud } = puntoEnGraneros(n);
        assert.ok(latitud >= -34.2 && latitud <= -33.95, `latitud ${latitud}`);
        assert.ok(longitud >= -70.9 && longitud <= -70.6, `longitud ${longitud}`);
    }
});

test('lee token, testigo y un tipo del formulario sin JavaScript', () => {
    const html = `
        <form method="POST" action="/denuncia">
        <input type="hidden" name="_token" value="tok123" autocomplete="off">
        <select id="tipo" name="tipo_incidente_id" required>
            <option value="">Elige</option>
            <option value="7">Robo</option>
        </select>
        <input type="hidden" name="formulario_emitido_en" value="eyJpdiI6IngifQ==">
        </form>`;

    assert.deepEqual(leerFormulario(html), { token: 'tok123', testigo: 'eyJpdiI6IngifQ==', tipo: 7 });
});

test('un formulario sin testigo es un error, no un envío a ciegas', () => {
    assert.throws(() => leerFormulario('<input name="_token" value="x">'), /testigo/);
});
```

Verificación:

```
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 2 --rojo 'node --test tests/js/carga-lib.test.js'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 2 'node --test tests/js/carga-lib.test.js'
```

Commit: `feat(carga): guarda de destino local, datos ficticios y lectura del formulario para la prueba de carga`

## Tarea 3

**Los tres guiones de k6** (`tools/carga/k6/`) y la fixture de plan para inspeccionarlos.

- `comun.js`: la guarda corre al cargar el guion (`BASE` = `CARGA_BASE` o `http://carga-app:8000`; `WS` = `CARGA_WS` o `ws://carga-reverb:8080`), lee el plan de `CARGA_PLAN`, valida `CARGA_N` (1-200), `CARGA_DURACION_S` (10-600), `CARGA_ESCALON` (1-50), y `resumenDelEscalon()` escribe en `/salida/escalon-<k>-<escenario>.json` SÓLO `datos.metrics` (nunca el plan, tokens ni cookies).
- `vecinos.js`: `constant-vus`; por iteración GET `/denuncia/sin-javascript` → espera 3,5 s → POST `/denuncia` (form, `redirects: 0`, `Accept: application/json`, `X-Forwarded-For` ficticia). Éxito = 302. Métricas `formulario_ms`, `formulario_fallido`, `denuncia_ms`, `denuncia_fallida`.
- `patrullas.js`: `constant-vus`; una patrulla por VU (`PLAN.patrullas[__VU - 1]`, los cupos son por cuenta), un lote de `CARGA_PUNTOS_POR_LOTE` puntos cada `CARGA_RITMO_S`; `X-Terreno-Version: 999999999`. Métricas `lote_ms`, `lote_fallido` (≠ 200).
- `operadores.js`: `per-vu-iterations` (1 iteración, `maxDuration` = duración + 30 s); WebSocket a Reverb con `Origin: http://localhost` (aceptado por `config/reverb.php:30-38`), firma por `POST /broadcasting/auth` con la cookie y el CSRF, `pusher:subscribe` a `private-central`, responde `pusher:ping`, cuenta eventos; en paralelo sondea `/consola/sala/estado` cada `CARGA_RITMO_SONDEO_S`. Métricas `sondeo_ms`, `sondeo_fallido`, `ws_conexion_ms`, `ws_suscripcion_fallida`, `ws_eventos`.
- `tests/js/fixtures/carga/plan.json`: plan ficticio (2 patrullas, 1 operador) sólo para `k6 inspect`.

`tools/carga/k6/comun.js`:

```js
/**
 * Lo común a los tres guiones de k6 de la prueba de carga
 * (tools/carga/README.md). Los arranca `tools/carga/correr.sh`, uno por
 * escenario y por escalón, dentro de la red interna del entorno efímero.
 */
import { exigirDestinoLocal } from '../lib/guarda.js';

// La guarda corre al cargar el guion, antes de la primera petición: un
// destino que no sea el entorno efímero aborta k6 entero.
export const BASE = exigirDestinoLocal(__ENV.CARGA_BASE || 'http://carga-app:8000');
export const WS = exigirDestinoLocal(__ENV.CARGA_WS || 'ws://carga-reverb:8080');

export const N = entero('CARGA_N', 1, 200);
export const DURACION_S = entero('CARGA_DURACION_S', 10, 600);
export const ESCALON = entero('CARGA_ESCALON', 1, 50);

/** El plan de `php artisan carga:preparar`: tokens y sesiones de ESTA corrida. */
export const PLAN = JSON.parse(open(__ENV.CARGA_PLAN || '/plan/plan.json'));

export function entero(nombre, minimo, maximo) {
    const valor = Number(__ENV[nombre]);

    if (!Number.isInteger(valor) || valor < minimo || valor > maximo) {
        throw new Error(`${nombre} tiene que ser un entero entre ${minimo} y ${maximo}.`);
    }

    return valor;
}

/** Tiempos en p50/p95/p99: lo que pide el informe. */
export const RESUMEN_DE_TIEMPOS = ['p(50)', 'p(95)', 'p(99)', 'max'];

/**
 * Deja SÓLO las métricas (nunca el plan, tokens ni cookies) en
 * /salida/escalon-<k>-<escenario>.json, que lee tools/carga/resumen.mjs.
 */
export function resumenDelEscalon(escenario, datos) {
    return {
        [`/salida/escalon-${ESCALON}-${escenario}.json`]: JSON.stringify({
            escalon: ESCALON,
            escenario,
            carga: N,
            duracion_s: DURACION_S,
            metricas: datos.metrics,
        }),
        stdout: `escalón ${ESCALON} · ${escenario} · ${N}: listo\n`,
    };
}
```

`tools/carga/k6/vecinos.js`:

```js
/**
 * N vecinos denunciando a la vez: cada uno abre el formulario sin JavaScript,
 * lo «llena» (el testigo de tiempo exige al menos 3 s) y lo envía. Datos
 * ficticios (../lib/datos.js), una IP de pruebas distinta por envío.
 */
import http from 'k6/http';
import exec from 'k6/execution';
import { sleep } from 'k6';
import { Rate, Trend } from 'k6/metrics';
import { BASE, DURACION_S, N, RESUMEN_DE_TIEMPOS, resumenDelEscalon } from './comun.js';
import { ipFicticia, rutFicticio, telefonoFicticio } from '../lib/datos.js';
import { leerFormulario } from '../lib/formulario.js';

const formularioMs = new Trend('formulario_ms', true);
const formularioFallido = new Rate('formulario_fallido');
const denunciaMs = new Trend('denuncia_ms', true);
const denunciaFallida = new Rate('denuncia_fallida');

export const options = {
    summaryTrendStats: RESUMEN_DE_TIEMPOS,
    scenarios: {
        vecinos: { executor: 'constant-vus', vus: N, duration: `${DURACION_S}s` },
    },
};

export default function () {
    const n = exec.scenario.iterationInTest;
    const cabeceras = { 'X-Forwarded-For': ipFicticia(n) };

    const pagina = http.get(`${BASE}/denuncia/sin-javascript`, { headers: cabeceras, tags: { operacion: 'formulario' } });
    formularioMs.add(pagina.timings.duration);

    let formulario;

    try {
        formulario = leerFormulario(pagina.body);
        formularioFallido.add(pagina.status !== 200);
    } catch (e) {
        formularioFallido.add(true);
        sleep(1);

        return;
    }

    sleep(3.5);

    const envio = http.post(`${BASE}/denuncia`, {
        _token: formulario.token,
        formulario_emitido_en: formulario.testigo,
        pagina_web: '',
        tipo_incidente_id: String(formulario.tipo),
        descripcion: `Prueba de carga: aviso ficticio número ${n}.`,
        rut: rutFicticio(n),
        telefono: telefonoFicticio(n),
        direccion: 'Calle Ficticia 123',
        cuando: 'ahora',
    }, {
        headers: { ...cabeceras, Accept: 'application/json' },
        redirects: 0,
        tags: { operacion: 'denuncia' },
    });

    denunciaMs.add(envio.timings.duration);
    // Recibida = la redirección a la página de «recibida». Un 422 es un
    // guion roto; un 419, la sesión; un 429, el limitador; 5xx, el servidor.
    denunciaFallida.add(envio.status !== 302);

    sleep(1 + Math.random() * 2);
}

export function handleSummary(datos) {
    return resumenDelEscalon('vecinos', datos);
}
```

`tools/carga/k6/patrullas.js`:

```js
/**
 * N patrullas mandando su rastro por lotes (`POST /api/patrullero/ubicacion/lote`),
 * cada una con su token de terreno y su turno abierto (carga:preparar), al
 * ritmo de la app: un lote cada CARGA_RITMO_S segundos.
 */
import http from 'k6/http';
import { sleep } from 'k6';
import { Rate, Trend } from 'k6/metrics';
import { BASE, DURACION_S, N, PLAN, RESUMEN_DE_TIEMPOS, entero, resumenDelEscalon } from './comun.js';
import { puntoEnGraneros } from '../lib/datos.js';

const RITMO_S = entero('CARGA_RITMO_S', 1, 120);
const PUNTOS = entero('CARGA_PUNTOS_POR_LOTE', 1, 100);

if (PLAN.patrullas.length < N) {
    throw new Error(`El plan trae ${PLAN.patrullas.length} patrullas y el escalón pide ${N}.`);
}

const loteMs = new Trend('lote_ms', true);
const loteFallido = new Rate('lote_fallido');

export const options = {
    summaryTrendStats: RESUMEN_DE_TIEMPOS,
    scenarios: {
        patrullas: { executor: 'constant-vus', vus: N, duration: `${DURACION_S}s` },
    },
};

let paso = 0;

export default function () {
    // Una patrulla por usuario virtual: los cupos del limitador son por cuenta.
    const { token } = PLAN.patrullas[__VU - 1];
    const puntos = [];

    for (let i = 0; i < PUNTOS; i++) {
        puntos.push(puntoEnGraneros(paso++));
    }

    const r = http.post(`${BASE}/api/patrullero/ubicacion/lote`, JSON.stringify({ puntos }), {
        headers: {
            Authorization: `Bearer ${token}`,
            'Content-Type': 'application/json',
            Accept: 'application/json',
            // Lo que no sea un entero cuenta como 0; uno grande pasa cualquier mínimo.
            'X-Terreno-Version': '999999999',
        },
        tags: { operacion: 'lote' },
    });

    loteMs.add(r.timings.duration);
    loteFallido.add(r.status !== 200);

    sleep(RITMO_S);
}

export function handleSummary(datos) {
    return resumenDelEscalon('patrullas', datos);
}
```

`tools/carga/k6/operadores.js`:

```js
/**
 * N operadores con la sala abierta: cada uno se suscribe al canal privado
 * `central` de Reverb con SU sesión web (la firma va por /broadcasting/auth,
 * como en el navegador) y, a la vez, sondea el estado de la sala cada
 * CARGA_RITMO_SONDEO_S segundos (10 s es el sondeo de contingencia, el peor
 * caso real). Cuenta los eventos que llegan; la latencia fina de entrega la
 * mide `php artisan carga:reverb` (tools/carga-reverb/README.md).
 */
import http from 'k6/http';
import { WebSocket } from 'k6/websockets';
import { setInterval, clearInterval, setTimeout } from 'k6/timers';
import { Counter, Rate, Trend } from 'k6/metrics';
import { BASE, DURACION_S, N, PLAN, RESUMEN_DE_TIEMPOS, WS, entero, resumenDelEscalon } from './comun.js';

const RITMO_SONDEO_S = entero('CARGA_RITMO_SONDEO_S', 1, 120);

if (PLAN.operadores.length < N) {
    throw new Error(`El plan trae ${PLAN.operadores.length} operadores y el escalón pide ${N}.`);
}

const sondeoMs = new Trend('sondeo_ms', true);
const sondeoFallido = new Rate('sondeo_fallido');
const conexionMs = new Trend('ws_conexion_ms', true);
const suscripcionFallida = new Rate('ws_suscripcion_fallida');
const eventos = new Counter('ws_eventos');

export const options = {
    summaryTrendStats: RESUMEN_DE_TIEMPOS,
    scenarios: {
        operadores: { executor: 'per-vu-iterations', vus: N, iterations: 1, maxDuration: `${DURACION_S + 30}s` },
    },
};

export default function () {
    const sesion = PLAN.operadores[__VU - 1];
    const cabeceras = {
        Cookie: `${sesion.cookie.nombre}=${sesion.cookie.valor}`,
        Accept: 'application/json',
        'X-Requested-With': 'XMLHttpRequest',
    };
    const inicio = Date.now();
    let suscrito = false;

    const ws = new WebSocket(`${WS}/app/${PLAN.reverb.key}?protocol=7&client=js&version=8.4.0&flash=false`, null, {
        // Reverb acepta `localhost` como origen (config/reverb.php).
        headers: { Origin: 'http://localhost' },
    });

    ws.onmessage = (mensaje) => {
        const datos = JSON.parse(mensaje.data);

        if (datos.event === 'pusher:connection_established') {
            const socketId = JSON.parse(datos.data).socket_id;
            const firma = http.post(`${BASE}/broadcasting/auth`, { socket_id: socketId, channel_name: 'private-central' }, {
                headers: { ...cabeceras, 'X-CSRF-TOKEN': sesion.csrf },
                tags: { operacion: 'firma' },
            });

            if (firma.status !== 200) {
                suscripcionFallida.add(true);
                ws.close();

                return;
            }

            ws.send(JSON.stringify({ event: 'pusher:subscribe', data: { auth: firma.json('auth'), channel: 'private-central' } }));
        } else if (datos.event === 'pusher_internal:subscription_succeeded') {
            suscrito = true;
            conexionMs.add(Date.now() - inicio);
            suscripcionFallida.add(false);
        } else if (datos.event === 'pusher:ping') {
            ws.send(JSON.stringify({ event: 'pusher:pong', data: {} }));
        } else if (datos.channel === 'private-central') {
            eventos.add(1);
        }
    };

    ws.onerror = () => {
        if (!suscrito) {
            suscripcionFallida.add(true);
        }
    };

    const sondear = () => {
        const r = http.get(`${BASE}/consola/sala/estado`, { headers: cabeceras, tags: { operacion: 'sondeo' } });
        sondeoMs.add(r.timings.duration);
        sondeoFallido.add(r.status !== 200);
    };

    sondear();
    const reloj = setInterval(sondear, RITMO_SONDEO_S * 1000);

    setTimeout(() => {
        clearInterval(reloj);
        ws.close();
    }, DURACION_S * 1000);
}

export function handleSummary(datos) {
    return resumenDelEscalon('operadores', datos);
}
```

`tests/js/fixtures/carga/plan.json`:

```json
{"patrullas":[{"token":"1|token-ficticio-de-la-fixture"},{"token":"2|token-ficticio-de-la-fixture"}],"operadores":[{"cookie":{"nombre":"sesion_de_prueba","valor":"valor-ficticio"},"csrf":"csrf-ficticio"}],"reverb":{"key":"clave-ficticia"}}
```

Test de aceptación (estático, corre en `node --test` del CI sin Docker): agregar al final de `tests/js/carga-lib.test.js` (y el `import { readFileSync } from 'node:fs';` arriba, con los demás imports):

```js
const guion = (nombre) => readFileSync(new URL(`../../tools/carga/k6/${nombre}.js`, import.meta.url), 'utf8');

test('los tres guiones de k6 pasan por la guarda y sólo escriben métricas', () => {
    const comun = guion('comun');
    assert.match(comun, /exigirDestinoLocal\(__ENV\.CARGA_BASE/);
    assert.match(comun, /exigirDestinoLocal\(__ENV\.CARGA_WS/);
    assert.match(comun, /metricas: datos\.metrics/);
    assert.doesNotMatch(comun, /PLAN[,}]/, 'el resumen no puede llevar el plan');

    for (const nombre of ['vecinos', 'patrullas', 'operadores']) {
        const texto = guion(nombre);
        assert.match(texto, /from '\.\/comun\.js'/, nombre);
        assert.match(texto, new RegExp(`resumenDelEscalon\\('${nombre}'`), nombre);
        assert.doesNotMatch(texto, /https?:\/\/(?!localhost)[a-z0-9.-]+\.[a-z]{2,}/i, `${nombre} nombra un host externo`);
    }
});
```

Verificación (el `inspect` es liviano: evalúa el guion sin mandar peticiones, `--network none`):

```
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 3 --rojo 'node --test tests/js/carga-lib.test.js'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 3 'node --test tests/js/carga-lib.test.js'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 3 'for s in vecinos patrullas operadores; do docker run --rm --network none -v "$PWD/tools/carga":/carga:ro -v "$PWD/tests/js/fixtures/carga":/plan:ro grafana/k6:2.3.0@sha256:2dd4756ec6e14e62778916e1eb850108e4b499304c02df56760fa0bdb0fba0b8 inspect -e CARGA_PLAN=/plan/plan.json -e CARGA_N=1 -e CARGA_DURACION_S=10 -e CARGA_ESCALON=1 -e CARGA_RITMO_S=15 -e CARGA_PUNTOS_POR_LOTE=5 -e CARGA_RITMO_SONDEO_S=10 /carga/k6/$s.js >/dev/null || exit 1; done'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 3 '! docker run --rm --network none -v "$PWD/tools/carga":/carga:ro -v "$PWD/tests/js/fixtures/carga":/plan:ro grafana/k6:2.3.0@sha256:2dd4756ec6e14e62778916e1eb850108e4b499304c02df56760fa0bdb0fba0b8 inspect -e CARGA_PLAN=/plan/plan.json -e CARGA_N=1 -e CARGA_DURACION_S=10 -e CARGA_ESCALON=1 -e CARGA_RITMO_S=15 -e CARGA_PUNTOS_POR_LOTE=5 -e CARGA_RITMO_SONDEO_S=10 -e CARGA_BASE=https://seguridad.municipalidadgraneros.cl /carga/k6/vecinos.js'
```

Commit: `feat(carga): escenarios de k6 para vecinos, patrullas y operadores de sala`

## Tarea 4

**`tools/carga/resumen.mjs`**: lee los `escalon-<k>-<escenario>.json`, arma por escalón y operación (formulario, denuncia, lote, sondeo, suscripción) p50/p95/p99, peticiones y fallidas, y marca el **primer** escalón donde cada operación se degrada: p95 sobre su umbral (`UMBRALES_MS`: formulario 1000, denuncia 1500, lote 1000, sondeo 1000, suscripción 2000) o más de 1 % de fallas. Escribe `informe.md` e `informe.json` en la carpeta y lo imprime. Sin resultados sale con 1. Los umbrales son un punto de partida y quedan como decisión de César (ver respuesta).

`tools/carga/resumen.mjs`:

```js
#!/usr/bin/env node
/**
 * Resumen de la prueba de carga (tools/carga/README.md).
 *
 * Lee los `escalon-<k>-<escenario>.json` que dejan los guiones de k6 en la
 * carpeta de salida y arma, por escalón y operación, p50/p95/p99, cuántas
 * peticiones hubo y cuántas fallaron; y dice en qué escalón se degradó cada
 * operación (p95 sobre su umbral o más de 1 % de fallas). Escribe
 * `informe.md` e `informe.json` en la misma carpeta e imprime el informe.
 *
 * Uso: node tools/carga/resumen.mjs <carpeta-de-salida>
 */
import { readdirSync, readFileSync, writeFileSync } from 'node:fs';
import { join } from 'node:path';
import { fileURLToPath } from 'node:url';

/** Qué se mide de cada operación: la métrica de tiempos y la de fallas (Rate). */
export const OPERACIONES = {
    formulario: { escenario: 'vecinos', tiempo: 'formulario_ms', falla: 'formulario_fallido' },
    denuncia: { escenario: 'vecinos', tiempo: 'denuncia_ms', falla: 'denuncia_fallida' },
    lote: { escenario: 'patrullas', tiempo: 'lote_ms', falla: 'lote_fallido' },
    sondeo: { escenario: 'operadores', tiempo: 'sondeo_ms', falla: 'sondeo_fallido' },
    suscripcion: { escenario: 'operadores', tiempo: 'ws_conexion_ms', falla: 'ws_suscripcion_fallida' },
};

/** p95 máximo aceptable por operación (ms). Punto de partida: revisar con los datos reales. */
export const UMBRALES_MS = { formulario: 1000, denuncia: 1500, lote: 1000, sondeo: 1000, suscripcion: 2000 };

export const TASA_MAXIMA_DE_FALLAS = 0.01;

const redondear = (v) => (typeof v === 'number' ? Math.round(v) : null);

/**
 * @param {Array<{escalon: number, escenario: string, carga: number, metricas: Record<string, any>}>} archivos
 */
export function resumir(archivos, umbrales = UMBRALES_MS, tasaMaxima = TASA_MAXIMA_DE_FALLAS) {
    const escalones = [...new Set(archivos.map((a) => a.escalon))].sort((a, b) => a - b);
    const filas = [];

    for (const escalon of escalones) {
        for (const [operacion, def] of Object.entries(OPERACIONES)) {
            const archivo = archivos.find((a) => a.escalon === escalon && a.escenario === def.escenario);

            if (archivo === undefined) {
                continue;
            }

            const tiempos = archivo.metricas[def.tiempo]?.values ?? {};
            const fallas = archivo.metricas[def.falla]?.values ?? {};
            const total = (fallas.passes ?? 0) + (fallas.fails ?? 0);
            const fallidas = fallas.passes ?? 0;
            const tasa = total === 0 ? 0 : fallidas / total;
            const p95 = redondear(tiempos['p(95)']);
            const motivos = [];

            if (p95 !== null && p95 > umbrales[operacion]) {
                motivos.push(`p95 ${p95} ms > ${umbrales[operacion]} ms`);
            }

            if (tasa > tasaMaxima) {
                motivos.push(`${(tasa * 100).toFixed(1)} % de fallas`);
            }

            filas.push({
                escalon,
                operacion,
                carga: archivo.carga,
                escenario: def.escenario,
                peticiones: total,
                fallidas,
                p50: redondear(tiempos['p(50)']),
                p95,
                p99: redondear(tiempos['p(99)']),
                degradada: motivos.length > 0,
                motivos,
            });
        }
    }

    const degradacion = {};

    for (const operacion of Object.keys(OPERACIONES)) {
        const primera = filas.find((f) => f.operacion === operacion && f.degradada);
        degradacion[operacion] = primera === undefined ? null : { escalon: primera.escalon, carga: primera.carga, motivos: primera.motivos };
    }

    return { filas, degradacion };
}

export function aMarkdown({ filas, degradacion }) {
    const lineas = [
        '# Prueba de carga',
        '',
        '| Escalón | Operación | Carga | Peticiones | Fallidas | p50 ms | p95 ms | p99 ms | ¿Degradada? |',
        '|---|---|---|---|---|---|---|---|---|',
        ...filas.map((f) => `| ${f.escalon} | ${f.operacion} | ${f.carga} ${f.escenario} | ${f.peticiones} | ${f.fallidas} | ${f.p50 ?? '—'} | ${f.p95 ?? '—'} | ${f.p99 ?? '—'} | ${f.degradada ? `sí: ${f.motivos.join('; ')}` : 'no'} |`),
        '',
        '## Punto de degradación',
        '',
        ...Object.entries(degradacion).map(([operacion, d]) => (d === null
            ? `- ${operacion}: no se degradó en los escalones probados.`
            : `- ${operacion}: se degrada en el escalón ${d.escalon} (${d.carga} ${OPERACIONES[operacion].escenario}): ${d.motivos.join('; ')}.`)),
        '',
    ];

    return lineas.join('\n');
}

export function leerCarpeta(carpeta) {
    return readdirSync(carpeta)
        .filter((nombre) => /^escalon-\d+-(vecinos|patrullas|operadores)\.json$/.test(nombre))
        .map((nombre) => JSON.parse(readFileSync(join(carpeta, nombre), 'utf8')));
}

if (process.argv[1] === fileURLToPath(import.meta.url)) {
    const carpeta = process.argv[2];

    if (!carpeta) {
        console.error('Uso: node tools/carga/resumen.mjs <carpeta-de-salida>');
        process.exit(2);
    }

    const archivos = leerCarpeta(carpeta);

    if (archivos.length === 0) {
        console.error(`No hay resultados de k6 en ${carpeta}.`);
        process.exit(1);
    }

    const resumen = resumir(archivos);
    const informe = aMarkdown(resumen);
    writeFileSync(join(carpeta, 'informe.json'), JSON.stringify(resumen, null, 2));
    writeFileSync(join(carpeta, 'informe.md'), informe);
    process.stdout.write(informe);
}
```

Test de aceptación:

`tests/js/carga-resumen.test.js`:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { mkdtempSync, readFileSync, rmSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';
import { spawnSync } from 'node:child_process';
import { aMarkdown, resumir } from '../../tools/carga/resumen.mjs';

/*
 * El resumen de la prueba de carga: p50/p95/p99, fallas y el escalón donde
 * cada operación se degrada. Los archivos imitan lo que deja `handleSummary`
 * de k6 (metrics.<nombre>.values, con `passes` = fallas en las Rate).
 */
const tiempos = (p50, p95, p99) => ({ values: { 'p(50)': p50, 'p(95)': p95, 'p(99)': p99, max: p99 } });
const fallas = (fallidas, buenas) => ({ values: { rate: fallidas / (fallidas + buenas), passes: fallidas, fails: buenas } });

const vecinos = (escalon, carga, p95, fallidas = 0) => ({
    escalon,
    escenario: 'vecinos',
    carga,
    metricas: {
        formulario_ms: tiempos(80, 120, 200),
        formulario_fallido: fallas(0, 100),
        denuncia_ms: tiempos(200, p95, p95 + 100),
        denuncia_fallida: fallas(fallidas, 100 - fallidas),
    },
});

const patrullas = (escalon, carga) => ({
    escalon,
    escenario: 'patrullas',
    carga,
    metricas: { lote_ms: tiempos(40, 90, 150), lote_fallido: fallas(0, 50) },
});

test('arma una fila por escalón y operación con p50/p95/p99 y fallas', () => {
    const { filas } = resumir([vecinos(1, 5, 400), patrullas(1, 10)]);
    const denuncia = filas.find((f) => f.operacion === 'denuncia');

    assert.deepEqual(
        { carga: denuncia.carga, p50: denuncia.p50, p95: denuncia.p95, p99: denuncia.p99, peticiones: denuncia.peticiones, fallidas: denuncia.fallidas },
        { carga: 5, p50: 200, p95: 400, p99: 500, peticiones: 100, fallidas: 0 },
    );
    assert.ok(filas.some((f) => f.operacion === 'lote' && f.p95 === 90));
    assert.ok(!filas.some((f) => f.operacion === 'sondeo'), 'sin archivo de operadores no inventa filas');
});

test('el punto de degradación es el PRIMER escalón que pasa el umbral de p95', () => {
    const { degradacion } = resumir([vecinos(1, 5, 400), vecinos(2, 10, 1600), vecinos(3, 20, 3000)]);

    assert.equal(degradacion.denuncia.escalon, 2);
    assert.equal(degradacion.denuncia.carga, 10);
    assert.match(degradacion.denuncia.motivos[0], /p95 1600 ms > 1500 ms/);
    assert.equal(degradacion.formulario, null);
});

test('más de 1 % de fallas también es degradación, aunque el tiempo esté bien', () => {
    const { degradacion } = resumir([vecinos(1, 5, 300, 0), vecinos(2, 10, 300, 2)]);

    assert.equal(degradacion.denuncia.escalon, 2);
    assert.match(degradacion.denuncia.motivos.join(), /2\.0 % de fallas/);
});

test('el informe en markdown dice dónde se degrada y dónde no', () => {
    const md = aMarkdown(resumir([vecinos(1, 5, 400), vecinos(2, 10, 1600), patrullas(1, 10), patrullas(2, 20)]));

    assert.match(md, /\| 2 \| denuncia \| 10 vecinos \|/);
    assert.match(md, /denuncia: se degrada en el escalón 2 \(10 vecinos\)/);
    assert.match(md, /lote: no se degradó en los escalones probados/);
});

test('por línea de comandos escribe informe.md e informe.json en la carpeta', () => {
    const carpeta = mkdtempSync(join(tmpdir(), 'carga-resumen-'));
    writeFileSync(join(carpeta, 'escalon-1-vecinos.json'), JSON.stringify(vecinos(1, 5, 400)));
    writeFileSync(join(carpeta, 'otro.json'), '{"no":"se lee"}');

    const r = spawnSync(process.execPath, [new URL('../../tools/carga/resumen.mjs', import.meta.url).pathname, carpeta], { encoding: 'utf8' });

    assert.equal(r.status, 0, r.stderr);
    assert.match(r.stdout, /Punto de degradación/);
    assert.equal(JSON.parse(readFileSync(join(carpeta, 'informe.json'), 'utf8')).filas.length, 2);
    rmSync(carpeta, { recursive: true, force: true });
});

test('sin resultados de k6 sale con error', () => {
    const carpeta = mkdtempSync(join(tmpdir(), 'carga-resumen-'));
    const r = spawnSync(process.execPath, [new URL('../../tools/carga/resumen.mjs', import.meta.url).pathname, carpeta], { encoding: 'utf8' });

    assert.equal(r.status, 1);
    rmSync(carpeta, { recursive: true, force: true });
});
```

Verificación:

```
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 4 --rojo 'node --test tests/js/carga-resumen.test.js'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 4 'node --test tests/js/carga-resumen.test.js tests/js/carga-lib.test.js'
```

Commit: `feat(carga): informe por escalones con percentiles y punto de degradación`

## Tarea 5

**`tools/carga/correr.sh`** (ejecutable) + `tools/carga/README.md` + documentación.

Reglas del guion (todas cubiertas por el test):
- Con `CI` definido se niega (es una medición manual en una máquina de desarrollo). Con `.env` en el árbol se niega (sólo mira si existe). Exige `vendor/autoload.php` y `public/build/manifest.json` (el formulario carga su CSS con `@vite`) y `CARGA_MIN_GB` (por omisión 8) de memoria libre. Todo antes de llamar a Docker.
- Opciones: `--escalones V:P:O,...` (1-10 escalones; vecinos y patrullas 1-200, operadores 1-100; por omisión `5:10:2,10:20:4,20:40:8,40:80:16`), `--duracion` (10-600 s, 60), `--ritmo-posiciones` (15), `--ritmo-sondeo` (10), `--puntos-por-lote` (5). Cualquier otra opción, error. **No existe opción para elegir el destino.**
- Red `docker network create --internal`; ningún `-p/--publish`; todo con la etiqueta `cl.graneros.seguridad.carga=<corrida>` y borrado en `trap` (`docker ps -aq --filter label=…` + `network rm`); el plan con credenciales en un `mktemp -d` 700 / archivo 600 que se borra al salir.
- Variables de la corrida generadas al azar en el guion (APP_KEY, contraseñas de la base y de Reverb): ningún secreto real, nada leído de un `.env`.
- k6 con la imagen fijada por digest, una corrida por escenario y escalón en paralelo; a mitad de cada escalón `docker stats --no-stream` de app/db/reverb/worker/redis a `recursos-escalon-<k>.txt`; al final `node tools/carga/resumen.mjs`.
- Salida en `storage/logs/carga/<fecha-hora>/` (ignorado por git) o `CARGA_SALIDA`.

`tools/carga/correr.sh`:

```bash
#!/usr/bin/env bash
# Prueba de carga reproducible (tools/carga/README.md).
#
# Levanta un entorno EFÍMERO -MariaDB en memoria, Redis, la app con Octane y
# FrankenPHP como en producción, Reverb y un worker de cola- en una red
# Docker INTERNA (sin salida a ninguna otra red, ni a internet ni a la VPN),
# siembra patrullas y operadores ficticios (`php artisan carga:preparar`),
# corre k6 por escalones y deja el informe en storage/logs/carga/<fecha>/.
# Al terminar, o si algo falla, borra todo.
#
# Uso: tools/carga/correr.sh [--escalones V:P:O,V:P:O,...] [--duracion S]
#                            [--ritmo-posiciones S] [--ritmo-sondeo S] [--puntos-por-lote N]
#   V = vecinos denunciando, P = patrullas mandando lotes, O = operadores con la sala abierta.
#
# Nunca contra producción: no hay opción para elegir el destino. La app sólo
# existe dentro de la red interna de esta corrida y k6 corre ahí mismo; los
# guiones de k6 además rechazan cualquier host que no sea el del entorno
# efímero (tools/carga/lib/guarda.js).
set -euo pipefail

if [ -n "${CI:-}" ]; then
  echo "La prueba de carga no corre en el CI: es una medición en una máquina de desarrollo, a mano." >&2
  exit 2
fi

RAIZ="$(cd "$(dirname "$0")/../.." && pwd)"
cd "$RAIZ"

# k6 fijado por versión Y por digest: la misma imagen siempre.
readonly K6_IMAGEN="grafana/k6:2.3.0@sha256:2dd4756ec6e14e62778916e1eb850108e4b499304c02df56760fa0bdb0fba0b8"
IMAGEN="${CARGA_IMAGEN:-seguridad-graneros-app}"
SUBRED="${CARGA_SUBRED:-10.250.80.0/24}"
ESCALONES="5:10:2,10:20:4,20:40:8,40:80:16"
DURACION=60
RITMO_POSICIONES=15
RITMO_SONDEO=10
PUNTOS_POR_LOTE=5

while [ $# -gt 0 ]; do
  case "$1" in
    --escalones) ESCALONES="${2:-}"; shift 2 ;;
    --duracion) DURACION="${2:-}"; shift 2 ;;
    --ritmo-posiciones) RITMO_POSICIONES="${2:-}"; shift 2 ;;
    --ritmo-sondeo) RITMO_SONDEO="${2:-}"; shift 2 ;;
    --puntos-por-lote) PUNTOS_POR_LOTE="${2:-}"; shift 2 ;;
    *) echo "Opción desconocida: $1 (ver tools/carga/README.md)" >&2; exit 2 ;;
  esac
done

entero_entre() { [[ "$1" =~ ^[0-9]+$ ]] && [ "$1" -ge "$2" ] && [ "$1" -le "$3" ]; }

entero_entre "$DURACION" 10 600 || { echo "--duracion: de 10 a 600 segundos." >&2; exit 2; }
entero_entre "$RITMO_POSICIONES" 1 120 || { echo "--ritmo-posiciones: de 1 a 120 segundos." >&2; exit 2; }
entero_entre "$RITMO_SONDEO" 1 120 || { echo "--ritmo-sondeo: de 1 a 120 segundos." >&2; exit 2; }
entero_entre "$PUNTOS_POR_LOTE" 1 100 || { echo "--puntos-por-lote: de 1 a 100." >&2; exit 2; }

IFS=',' read -r -a LISTA <<< "$ESCALONES"
if [ "${#LISTA[@]}" -lt 1 ] || [ "${#LISTA[@]}" -gt 10 ]; then echo "--escalones: de 1 a 10 escalones." >&2; exit 2; fi
MAX_P=1; MAX_O=1
for e in "${LISTA[@]}"; do
  [[ "$e" =~ ^([0-9]+):([0-9]+):([0-9]+)$ ]] || { echo "Escalón mal escrito: «$e» (vecinos:patrullas:operadores)." >&2; exit 2; }
  # Copiados antes de validar: `entero_entre` usa =~ y pisa BASH_REMATCH.
  v="${BASH_REMATCH[1]}"; p="${BASH_REMATCH[2]}"; o="${BASH_REMATCH[3]}"
  if ! entero_entre "$v" 1 200 || ! entero_entre "$p" 1 200 || ! entero_entre "$o" 1 100; then
    echo "Escalón fuera de rango: «$e» (vecinos y patrullas de 1 a 200, operadores de 1 a 100)." >&2; exit 2
  fi
  if [ "$p" -gt "$MAX_P" ]; then MAX_P="$p"; fi
  if [ "$o" -gt "$MAX_O" ]; then MAX_O="$o"; fi
done

# Con un `.env` en el árbol la app heredaría lo que traiga. Sólo se mira si existe: no se lee.
if [ -e .env ]; then
  echo "Hay un .env en este árbol: la prueba de carga corre desde un árbol sin .env (un worktree limpio)." >&2
  exit 2
fi
[ -f vendor/autoload.php ] || { echo "Falta vendor/: composer install" >&2; exit 2; }
[ -f public/build/manifest.json ] || { echo "Falta public/build/: npm run build (el formulario de la denuncia carga su CSS con Vite)." >&2; exit 2; }
libre=$(awk '/MemAvailable/ {print int($2/1048576)}' /proc/meminfo)
[ "$libre" -ge "${CARGA_MIN_GB:-8}" ] || { echo "Sólo ${libre} GB de memoria disponibles: se aborta para no tumbar la máquina." >&2; exit 75; }

CORRIDA="carga-$$-$(date +%s)"
ETIQUETA="cl.graneros.seguridad.carga=$CORRIDA"
RED="$CORRIDA-red"; BD="$CORRIDA-db"; REDIS="$CORRIDA-redis"; APP="$CORRIDA-app"; REVERB="$CORRIDA-reverb"; WORKER="$CORRIDA-worker"
SALIDA="${CARGA_SALIDA:-$RAIZ/storage/logs/carga/$(date +%Y%m%d-%H%M%S)}"
PLAN="$(mktemp -d)"
chmod 700 "$PLAN"
mkdir -p "$SALIDA"

limpiar() {
  local codigo=$?
  if [ "$codigo" -ne 0 ]; then docker logs --tail 200 "$APP" > "$SALIDA/contenedor-app.log" 2>&1 || true; fi
  docker ps -aq --filter "label=$ETIQUETA" | xargs -r docker rm -f >/dev/null 2>&1 || true
  docker network rm "$RED" >/dev/null 2>&1 || true
  rm -rf "$PLAN"
  exit "$codigo"
}
trap limpiar EXIT

azar() { head -c "$1" /dev/urandom | od -An -tx1 | tr -d ' \n'; }

# La configuración viaja sólo por variables de entorno. Nada de esto es un
# secreto real: son valores de una corrida que muere con ella.
APP_KEY="base64:$(head -c 32 /dev/urandom | base64)"
DB_PASSWORD="$(azar 12)"
REVERB_APP_ID="carga$(azar 4)"
REVERB_APP_KEY="$(azar 10)"
REVERB_APP_SECRET="$(azar 16)"
DEMO_USER_PASSWORD="$(azar 12)"
export APP_KEY DB_PASSWORD REVERB_APP_ID REVERB_APP_KEY REVERB_APP_SECRET DEMO_USER_PASSWORD
export APP_ENV=testing APP_DEBUG=false APP_URL=http://carga-app:8000
export DB_CONNECTION=mariadb DB_HOST=db DB_PORT=3306 DB_DATABASE=sistema_carga DB_USERNAME=sistema
export REDIS_HOST=redis REDIS_PASSWORD=
export CACHE_STORE=redis QUEUE_CONNECTION=redis SESSION_DRIVER=redis MAIL_MAILER=array
export BROADCAST_CONNECTION=reverb REVERB_HOST=carga-reverb REVERB_PORT=8080 REVERB_SCHEME=http
export PRIVACIDAD_SISTEMA=seguridad PRIVACIDAD_DISCO_EVIDENCIA=privado
VARIABLES=(-e APP_ENV -e APP_DEBUG -e APP_URL -e APP_KEY -e DB_CONNECTION -e DB_HOST -e DB_PORT -e DB_DATABASE -e DB_USERNAME -e DB_PASSWORD
  -e REDIS_HOST -e REDIS_PASSWORD -e CACHE_STORE -e QUEUE_CONNECTION -e SESSION_DRIVER -e MAIL_MAILER
  -e BROADCAST_CONNECTION -e REVERB_APP_ID -e REVERB_APP_KEY -e REVERB_APP_SECRET -e REVERB_HOST -e REVERB_PORT -e REVERB_SCHEME
  -e PRIVACIDAD_SISTEMA -e PRIVACIDAD_DISCO_EVIDENCIA -e DEMO_USER_PASSWORD
  -e HOME=/tmp -e XDG_CONFIG_HOME=/tmp/.config -e XDG_DATA_HOME=/tmp/.data)
COMO_APP=(--label "$ETIQUETA" --network "$RED" -u "$(id -u):$(id -g)" -v "$RAIZ":/app -w /app "${VARIABLES[@]}" --entrypoint sh)

# --internal: la red no tiene salida. Ningún contenedor publica puertos al host.
docker network create --internal --subnet "$SUBRED" --label "$ETIQUETA" "$RED" >/dev/null
docker run -d --name "$BD" --label "$ETIQUETA" --network "$RED" --network-alias db --memory 1g --cpus 1 --tmpfs /var/lib/mysql:rw,size=1g \
  -e MARIADB_ROOT_PASSWORD="$DB_PASSWORD" -e MARIADB_DATABASE="$DB_DATABASE" -e MARIADB_USER="$DB_USERNAME" -e MARIADB_PASSWORD="$DB_PASSWORD" \
  mariadb:11 >/dev/null
docker run -d --name "$REDIS" --label "$ETIQUETA" --network "$RED" --network-alias redis --memory 256m --cpus 0.5 redis:7-alpine >/dev/null
for _ in $(seq 1 120); do
  docker exec "$BD" healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1 && break; sleep 0.5
done

# La app como en producción: Octane con FrankenPHP y los mismos workers
# (docker/docker-entrypoint.prod.sh), y cada contenedor con los mismos topes
# de memoria y CPU que en docker-compose.yml, así la cifra se parece a la del
# VPS. Se parece, no es: la máquina y sus vecinos son otros (README).
docker run -d --name "$APP" --network-alias carga-app --memory 1g --cpus 2 "${COMO_APP[@]}" "$IMAGEN" -c '
  php artisan optimize:clear >/dev/null \
  && php artisan migrate:fresh --force --seed \
  && exec php artisan octane:start --server=frankenphp --host=0.0.0.0 --port=8000 --workers="${OCTANE_WORKERS:-2}" --max-requests=100 --caddyfile=docker/Caddyfile
' >/dev/null

arriba=0
for _ in $(seq 1 240); do
  if docker exec "$APP" php -r 'exit(@file_get_contents("http://127.0.0.1:8000/up") === false ? 1 : 0);' >/dev/null 2>&1; then arriba=1; break; fi
  [ "$(docker inspect -f '{{.State.Running}}' "$APP" 2>/dev/null)" = true ] || break
  sleep 0.5
done
[ "$arriba" = 1 ] || { echo "La app del entorno de carga no arrancó." >&2; exit 1; }

docker run -d --name "$REVERB" --network-alias carga-reverb --memory 512m --cpus 1 "${COMO_APP[@]}" "$IMAGEN" -c 'exec php artisan reverb:start --host=0.0.0.0 --port=8080' >/dev/null
docker run -d --name "$WORKER" --memory 896m --cpus 1 "${COMO_APP[@]}" "$IMAGEN" -c 'exec php artisan queue:work redis --sleep=1 --tries=1' >/dev/null

# Credenciales de ESTA corrida, en una carpeta privada que se borra al salir.
docker exec "$APP" php artisan carga:preparar --patrullas="$MAX_P" --operadores="$MAX_O" | tail -n 1 > "$PLAN/plan.json"
chmod 600 "$PLAN/plan.json"

k6() {
  local escenario="$1" n="$2" k="$3"
  docker run --rm --name "$CORRIDA-k6-$escenario-$k" --label "$ETIQUETA" --network "$RED" --memory 1g -u "$(id -u):$(id -g)" \
    -v "$RAIZ/tools/carga":/carga:ro -v "$PLAN":/plan:ro -v "$SALIDA":/salida \
    "$K6_IMAGEN" run -q \
    -e CARGA_PLAN=/plan/plan.json -e CARGA_N="$n" -e CARGA_ESCALON="$k" -e CARGA_DURACION_S="$DURACION" \
    -e CARGA_RITMO_S="$RITMO_POSICIONES" -e CARGA_PUNTOS_POR_LOTE="$PUNTOS_POR_LOTE" -e CARGA_RITMO_SONDEO_S="$RITMO_SONDEO" \
    "/carga/k6/$escenario.js"
}

k=0
for e in "${LISTA[@]}"; do
  k=$((k + 1))
  IFS=':' read -r V P O <<< "$e"
  echo "Escalón $k: $V vecinos, $P patrullas, $O operadores ($DURACION s)."
  k6 vecinos "$V" "$k" & a=$!
  k6 patrullas "$P" "$k" & b=$!
  k6 operadores "$O" "$k" & c=$!
  # A mitad del escalón: cuánto CPU y memoria usa cada contenedor.
  sleep $((DURACION / 2))
  docker stats --no-stream --format '{{.Name}};{{.CPUPerc}};{{.MemUsage}}' "$APP" "$BD" "$REVERB" "$WORKER" "$REDIS" \
    > "$SALIDA/recursos-escalon-$k.txt" 2>/dev/null || true
  wait "$a"; wait "$b"; wait "$c"
done

node "$RAIZ/tools/carga/resumen.mjs" "$SALIDA"
echo "Informe: $SALIDA/informe.md"
```

Test de aceptación (un `docker` falso en el PATH; tarda ~10 s por los dos casos que esperan medio escalón):

`tests/js/carga-correr.test.js`:

```js
import { test } from 'node:test';
import assert from 'node:assert/strict';
import { spawnSync } from 'node:child_process';
import { chmodSync, cpSync, existsSync, mkdirSync, mkdtempSync, readFileSync, readdirSync, rmSync, writeFileSync } from 'node:fs';
import { tmpdir } from 'node:os';
import { join } from 'node:path';

/*
 * El arnés de la prueba de carga (tools/carga/correr.sh) con un `docker`
 * falso en el PATH: anota cada llamada y contesta como el entorno efímero.
 * Lo que se fija: la red es interna, nada publica puertos al host, k6 va
 * fijado por digest, todo lo creado se borra y las credenciales de la corrida
 * no sobreviven. Las guardas se prueban antes de que llamen a docker.
 */
const CARPETA = new URL('../../tools/carga/', import.meta.url).pathname;

const DOCKER_FALSO = `#!/usr/bin/env bash
printf '%s\\n' "$*" >> "$LLAMADAS"
case "$*" in
  *"carga:preparar"*) echo '{"patrullas":[{"token":"t1"},{"token":"t2"}],"operadores":[{"cookie":{"nombre":"s","valor":"v"},"csrf":"c"}],"reverb":{"key":"k"}}' ;;
  "inspect -f {{.State.Running}} "*) echo true ;;
  "run --rm "*)
    salida=""; escalon=""; guion=""; previo=""
    for a in "$@"; do
      case "$previo" in -v) case "$a" in *:/salida) salida="\${a%:/salida}" ;; esac ;; esac
      case "$a" in CARGA_ESCALON=*) escalon="\${a#CARGA_ESCALON=}" ;; /carga/k6/*.js) guion="$(basename "$a" .js)" ;; esac
      previo="$a"
    done
    printf '{"escalon":%s,"escenario":"%s","carga":1,"metricas":{}}' "$escalon" "$guion" > "$salida/escalon-$escalon-$guion.json" ;;
  "ps -aq --filter "*) printf 'id-1\\nid-2\\n' ;;
  *) exit 0 ;;
esac
`;

function arbol({ conEnv = false, conBuild = true } = {}) {
    const raiz = mkdtempSync(join(tmpdir(), 'carga-'));
    cpSync(CARPETA, join(raiz, 'tools/carga'), { recursive: true });
    mkdirSync(join(raiz, 'vendor'));
    writeFileSync(join(raiz, 'vendor/autoload.php'), '');
    if (conBuild) {
        mkdirSync(join(raiz, 'public/build'), { recursive: true });
        writeFileSync(join(raiz, 'public/build/manifest.json'), '{}');
    }
    if (conEnv) {
        writeFileSync(join(raiz, '.env'), '');
    }
    mkdirSync(join(raiz, 'bin'));
    writeFileSync(join(raiz, 'bin/docker'), DOCKER_FALSO);
    chmodSync(join(raiz, 'bin/docker'), 0o755);
    writeFileSync(join(raiz, 'llamadas.txt'), '');

    return raiz;
}

function correr(raiz, argumentos = [], entorno = {}) {
    const tmp = join(raiz, 'tmp');
    mkdirSync(tmp, { recursive: true });
    const r = spawnSync('bash', [join(raiz, 'tools/carga/correr.sh'), ...argumentos], {
        encoding: 'utf8',
        env: {
            PATH: `${join(raiz, 'bin')}:${process.env.PATH}`,
            LLAMADAS: join(raiz, 'llamadas.txt'),
            TMPDIR: tmp,
            CARGA_MIN_GB: '0',
            CARGA_SALIDA: join(raiz, 'salida'),
            ...entorno,
        },
    });

    return {
        codigo: r.status,
        stdout: r.stdout,
        stderr: r.stderr,
        llamadas: readFileSync(join(raiz, 'llamadas.txt'), 'utf8').trim().split('\n').filter(Boolean),
        tmp,
    };
}

test('levanta todo en una red interna, sin publicar puertos, y lo borra al final', () => {
    const raiz = arbol();
    const r = correr(raiz, ['--escalones', '2:2:1', '--duracion', '10']);

    assert.equal(r.codigo, 0, r.stderr);
    const red = r.llamadas.find((l) => l.startsWith('network create '));
    assert.match(red, /--internal/);
    assert.ok(!r.llamadas.some((l) => /(^| )(-p|--publish)( |$)/.test(l)), 'algo publicó un puerto al host');
    const k6 = r.llamadas.filter((l) => l.includes('grafana/k6'));
    assert.equal(k6.length, 3);
    assert.ok(k6.every((l) => l.includes('grafana/k6:2.3.0@sha256:2dd4756ec6e14e62778916e1eb850108e4b499304c02df56760fa0bdb0fba0b8')));
    assert.ok(r.llamadas.some((l) => l.startsWith('ps -aq --filter label=cl.graneros.seguridad.carga=')));
    assert.ok(r.llamadas.some((l) => l.startsWith('rm -f id-1 id-2')));
    assert.ok(r.llamadas.some((l) => l.startsWith('network rm ')));
    assert.ok(existsSync(join(raiz, 'salida/informe.md')), 'no dejó el informe');
    assert.deepEqual(readdirSync(r.tmp), [], 'quedaron credenciales de la corrida en el temporal');
    rmSync(raiz, { recursive: true, force: true });
});

test('siembra el máximo de patrullas y operadores de todos los escalones', () => {
    const raiz = arbol();
    const r = correr(raiz, ['--escalones', '1:3:2,1:7:1', '--duracion', '10']);

    assert.equal(r.codigo, 0, r.stderr);
    assert.ok(r.llamadas.some((l) => l.includes('carga:preparar --patrullas=7 --operadores=2')));
    rmSync(raiz, { recursive: true, force: true });
});

test('con CI definido se niega sin llamar a docker', () => {
    const raiz = arbol();
    const r = correr(raiz, [], { CI: 'true' });

    assert.equal(r.codigo, 2);
    assert.deepEqual(r.llamadas, []);
    rmSync(raiz, { recursive: true, force: true });
});

test('con un .env en el árbol se niega sin llamar a docker', () => {
    const raiz = arbol({ conEnv: true });
    const r = correr(raiz);

    assert.equal(r.codigo, 2);
    assert.deepEqual(r.llamadas, []);
    rmSync(raiz, { recursive: true, force: true });
});

test('sin public/build se niega antes de levantar nada', () => {
    const raiz = arbol({ conBuild: false });
    const r = correr(raiz);

    assert.equal(r.codigo, 2);
    assert.match(r.stderr, /npm run build/);
    assert.deepEqual(r.llamadas, []);
    rmSync(raiz, { recursive: true, force: true });
});

test('rechaza escalones mal escritos o fuera de rango y opciones desconocidas', () => {
    for (const argumentos of [
        ['--escalones', '5:10'],
        ['--escalones', '0:1:1'],
        ['--escalones', '201:1:1'],
        ['--escalones', '1:1:101'],
        ['--duracion', '5'],
        ['--url', 'https://seguridad.municipalidadgraneros.cl'],
    ]) {
        const raiz = arbol();
        const r = correr(raiz, argumentos);

        assert.equal(r.codigo, 2, argumentos.join(' '));
        assert.deepEqual(r.llamadas, [], argumentos.join(' '));
        rmSync(raiz, { recursive: true, force: true });
    }
});
```

Documentación:
- `tools/carga/README.md` (nuevo): para qué sirve; cómo correrlo (worktree sin `.env`, `composer install`, `npm ci && npm run build`, una corrida a la vez en la máquina compartida); qué mide cada escenario y con qué ritmo; la guarda de destino (red interna + `guarda.js`) y por qué no hay opción de URL; datos ficticios (RUT desde 40.000.000, IPs RFC 2544); cómo leer `informe.md` y `recursos-escalon-*.txt`; **qué no mide**: el VPS real (otra máquina y otros vecinos: 6 islas en 12 vCPU/15 GB, `docs/DESPLIEGUE.md` «Por qué NO está Laravel Pulse»), Caddy ni la red de los teléfonos, fotos en la denuncia (`throttle:denuncia-con-fotos`), y la latencia fina de entrega de Reverb, que mide `carga:reverb` (`tools/carga-reverb/README.md`); umbrales en `resumen.mjs`.
- `docs/DESPLIEGUE.md`: renombrar la sección «Prueba de carga de Reverb» (línea ~1773) a «Pruebas de carga», agregar al inicio un párrafo con `tools/carga/correr.sh` (qué levanta, que nunca va contra producción, enlace al README) y dejar el texto de `carga:reverb` debajo.
- `CHANGELOG.md`, `[Sin publicar]` → `Agregado`: «**Prueba de carga reproducible** (`tools/carga/correr.sh`): …» con qué levanta, los tres escenarios, el informe, que sólo corre local y efímera, y «**Al desplegar:** nada; es una herramienta de desarrollo, no cambia la aplicación salvo el comando oculto `carga:preparar`, que sólo corre en `testing`.»

Verificación:

```
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 5 --rojo 'node --test tests/js/carga-correr.test.js'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 5 'node --test tests/js/carga-correr.test.js tests/js/carga-lib.test.js tests/js/carga-resumen.test.js'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 5 'shellcheck tools/carga/correr.sh && test -x tools/carga/correr.sh'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga 5 'grep -q "tools/carga/correr.sh" CHANGELOG.md && grep -q "tools/carga/correr.sh" docs/DESPLIEGUE.md && grep -q "carga:reverb" tools/carga/README.md && /home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Unit/ChangelogTest.php tests/Feature/DocumentacionAlDiaTest.php'
```

Commit: `feat(carga): guion que levanta un entorno efímero aislado y corre la prueba de carga por escalones`

## Tarea final

Cada comando con `bash "$S/verificar.sh" operacion-carga-y-respaldos-carga final '<cmd>'`:

```
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga final 'npm run test:js'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga final 'npx tsc --noEmit'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga final './vendor/bin/pint --test'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga final 'red-team-fuzzer .'
bash "$S/verificar.sh" operacion-carga-y-respaldos-carga final 'universal-pattern-detector --with-semgrep .'
```

No toca UI pública ni de consola: no hay specs de Playwright afectados.

## Fuera de alcance

- **Correr la prueba de verdad.** Ni el constructor ni el CI la corren (memoria del servidor compartido). La primera corrida la hace el arquitecto cuando la máquina esté libre: `tools/carga/correr.sh --escalones 5:10:2 --duracion 30` como humo, después la escalera completa; el informe queda en `storage/logs/carga/`. Si el humo muestra un 419/422 en denuncias o un 403 en la firma de Reverb, es un defecto del guion que se corrige en una ronda, no del sistema.
- Correr nada contra producción o contra el VPS (prohibido por diseño).
- Medir con fotos en la denuncia, el pánico, procedimientos, la PWA del vecino o la app de terreno real (los escenarios de terreno ya cubren la app con red mala).
- Cambiar umbrales de los limitadores, workers de Octane o topes de memoria a partir de los resultados: eso es otro plan, con los números en la mano.
- Integrar la prueba al CI o al Xeon como job periódico.
- Reemplazar `carga:reverb` (se conserva para la latencia fina de entrega).

PLAN_LISTO
