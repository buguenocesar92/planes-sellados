# Plan

Objetivo: que ningún valor de entorno mal escrito (`true`, vacío, `0`, negativo, decimal o texto) baje o apague los topes de
intentos del panel ni las expiraciones, y que cada ruta con `throttle:N,M` (y la subida temporal de Livewire) cuente con su
propio contador en vez de compartirlo con las demás. Sin cambiar ningún número ni ningún comportamiento con valores válidos.
Repo `discapacidad-graneros` (Municipalidad de Graneros), rama `bugfix/claude-topes-seguros-20261121`, slug `topes-seguros`.

## Diagnóstico

Versiones (composer.json / composer.lock): PHP ^8.4 (plataforma 8.5), laravel/framework v13.42.0, Livewire 4, Pest 4,
larastan 3, laravel-muni-mfa v1.25.0.

1. **Topes de intentos con `(int) env()`** — `config/seguridad.php:50` (`intentos_por_cuenta`, 5) y `config/seguridad.php:52`
   (`intentos_por_origen`, 20). `true` en el `.env` se lee 1; vacío o texto, 0. Se consumen en
   `app/Filament/Pages/Auth/Ingresar.php:177-178` con `RateLimiter::tooManyAttempts($llave, $tope)`. En el vendor
   (`Illuminate/Cache/RateLimiter.php:128-139`): `attempts >= maxAttempts` y existe el `:timer` → bloqueado. Con tope 0 el
   primer fallo crea el timer de 60 s (`Ingresar.php:212-213`, `hit($llave, 60)`) y desde ahí todo intento queda bloqueado:
   un fallo por minuto. Con tope 1, igual. Como toda la municipalidad sale por la misma IP, `intentos_por_origen` en 0/1
   deja a toda la organización con un intento fallido por minuto.
2. **`VariableDeEntorno::entero()` acepta lo que no es entero** — `app/Support/VariableDeEntorno.php:45-56`: `is_numeric()` +
   `(int)` convierte `true` (bool) en 1, `'2.9'` en 2 y `'1e3'` en 1000. Hoy no lo usa nadie (sin llamadas en `app/` ni
   `config/`), así que endurecerlo no cambia nada en ejecución. Falta `enteroPositivo()`.
3. **Expiraciones con `(int) env()`** — `config/session.php:36` (`SESSION_LIFETIME`, 120): 0 hace que la cookie de sesión
   venza al emitirse (nadie puede quedarse dentro) y `true` la deja en 1 minuto. `config/services.php:32` (`LLM_TIMEOUT`, 90):
   lo consume `app/Services/ResumenAtencionesService.php:69` con `Http::timeout()`; 0 en Guzzle es «sin límite» (el worker
   espera para siempre).
4. **`throttle:N,M` sin prefijo comparte contador** — En el vendor (`Illuminate/Routing/Middleware/ThrottleRequests.php:85,98`
   y `:224-232`) la llave es `$prefix . sha1(usuario)` o `$prefix . sha1(dominio|IP)`: sin prefijo, todas las rutas cuentan
   juntas por usuario o por IP, cada una con su propio máximo.
   - Por IP (sin sesión): `routes/web.php:58` (`/csp-report`, 60,1), `routes/api.php:66` (grupo `servicios/v1`, 60,1) y
     `routes/api.php:75` (`/api/hub/funcionarios`, 60,1). Sesenta reportes CSP desde la red municipal dejan sin API del hub
     (y sin API de servicio) a la misma IP. Reproducido: tras 60 POST a `/csp-report`, `GET /api/hub/funcionarios` da 429.
   - Por usuario: `routes/api.php:49` (`/api/personas/buscar`, 30,1), `routes/web.php:253` (CSV de atenciones, 12,1) y la
     subida temporal de Livewire (`throttle:60,1` de fábrica: `vendor/livewire/livewire/src/Features/SupportFileUploads/FileUploadConfiguration.php:104`;
     laravel-muni-mfa v1.25.0 lo conserva y agrega `auth` y `mfa` en `MuniMfaServiceProvider::protegerSubidasYPrevisualizaciones()`,
     en `boot`, antes de `AppServiceProvider`). Doce búsquedas del autocomplete agotan la exportación CSV del mismo funcionario.
   - `FileUploadController::middleware()` lee la config en cada petición, así que fijarla en `AppServiceProvider::boot()`
     (después del paquete) basta, y es seguro bajo Octane (mismo valor en cada arranque).
   - `config/filament-mcp.php:36` también trae `throttle:60,1`, pero es solo desarrollo, apagado por omisión
     (`FILAMENT_MCP_ENABLED=false`) y no registra rutas en testing: fuera de alcance.
   - `throttle:auth` (`routes/web.php:104,125,158`) es un limitador con nombre: su llave ya lleva el nombre. No aplica.
5. **Interruptor que se apaga con vacío** — NO existe: `config/seguridad.php:45-48` ya usa `VariableDeEntorno::interruptor()` y
   `tests/Unit/ConfigEnvVaciaTest.php` lo cubre. No se incluye.
6. **Purgas que aceptan plazo 0 o negativo** — NO aplica como borrado: `app/Console/Commands/ArchivarAuditoria.php:26` acepta
   `--meses=0/-1`, pero MUEVE a `activity_log_archivo` sin perder nada (la cadena de hashes sigue completa), y los tests
   `tests/Feature/AuditoriaHashChainTest.php:45,56` y `tests/Feature/AuditoriaResellarTest.php:129` usan `--meses=-1` a
   propósito. La retención real (`AplicarRetencion`) vive en laravel-muni-shared y ya excluye `plazo_retencion_meses` nulo.
   No se incluye (ver Fuera de alcance).
7. **Tests con `gatherMiddleware()`** — `tests/Feature/StrixAccesosClinicosTest.php:79`,
   `tests/Feature/Accesos/RegistraAccesoAlDocumentoProtegidoTest.php:169`, `tests/Feature/MfaDelPaqueteTest.php:48`,
   `tests/Feature/Seguridad/TopeDeRecuperacionPorCuentaTest.php:244` y `TopeDeRecuperacionPuertaUnicaTest.php:128` afirman solo
   middleware declarado en la propia ruta, sin depender de grupos: hoy no dan un veredicto falso. No se reescriben; los tests
   nuevos usan `app('router')->gatherRouteMiddleware($ruta)`. `StrixAccesosClinicosTest.php:85` afirma `'throttle:30,1'` y
   se actualiza en la Tarea 3 al valor con prefijo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son lecturas de entorno validadas en una clase de utilidades que ya
  existe (`VariableDeEntorno`) y cadenas de middleware con un parámetro más; un patrón solo agregaría indirección.

## Preparación (una vez, antes de la Tarea 1)

El worktree no trae `vendor/`. Los tests corren en un contenedor desechable con la imagen del ecosistema
`ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local` (ya está en el Xeon) contra una MariaDB 11 efímera con las
credenciales DE PRUEBA de `.github/workflows/ci-cd.yml` (`graneros` / `graneros_pass`, base `graneros_test`). Nada de
secretos reales; `SEED_DEMO_PASSWORD` es aleatoria (como en el CI) y se guarda en `.superpowers/minimax/topes-seguros/.seed-demo`
para que la siembra y `tests/Feature/AuthRedirectTest.php` (inicia sesión con ella) vean la misma.

1. Crear `.superpowers/minimax/topes-seguros/correr.sh` (está en `.git/info/exclude`, no se versiona) con este contenido:

```bash
#!/usr/bin/env bash
# Corre un comando del repo en un contenedor desechable (PHP 8.5 del ecosistema)
# contra una MariaDB de prueba efímera, con las credenciales DE PRUEBA del CI.
# Uso (desde la raíz del worktree): bash .superpowers/minimax/topes-seguros/correr.sh '<comando>'
set -euo pipefail
red=topes-disc-net
db=topes-disc-db
imagen=ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local
docker network inspect "$red" >/dev/null 2>&1 || docker network create "$red" >/dev/null
if [ "$(docker inspect -f '{{.State.Running}}' "$db" 2>/dev/null || echo false)" != true ]; then
  docker rm -f "$db" >/dev/null 2>&1 || true
  docker run -d --name "$db" --network "$red" \
    -e MARIADB_DATABASE=graneros_test -e MARIADB_USER=graneros \
    -e MARIADB_PASSWORD=graneros_pass -e MARIADB_ROOT_PASSWORD=root_pass mariadb:11 >/dev/null
  for _ in $(seq 1 60); do
    docker exec "$db" healthcheck.sh --connect >/dev/null 2>&1 && break
    sleep 1
  done
fi
# La clave de las cuentas demo es aleatoria (como en el CI) pero ESTABLE entre
# corridas: la siembra y los tests que inician sesión deben ver la misma.
semilla="$(dirname "$0")/.seed-demo"
[ -s "$semilla" ] || { umask 077; openssl rand -hex 24 > "$semilla"; }
exec docker run --rm --user "$(id -u):$(id -g)" --network "$red" -v "$PWD":/app -w /app \
  -e DB_CONNECTION=mariadb -e DB_HOST="$db" -e DB_PORT=3306 -e DB_DATABASE=graneros_test \
  -e DB_USERNAME=graneros -e DB_PASSWORD=graneros_pass -e REDIS_HOST=127.0.0.1 \
  -e SEED_DEMO_PASSWORD="$(cat "$semilla")" \
  --entrypoint sh "$imagen" -c "$1"
```

2. Instalar dependencias con el composer de la imagen `composer:2.11.2` (los paquetes `muni-graneros/*` son privados; el
   token se toma de `gh` y nunca se imprime):

```bash
docker run --rm --entrypoint cat composer:2.11.2 /usr/bin/composer > .superpowers/minimax/topes-seguros/composer
chmod +x .superpowers/minimax/topes-seguros/composer
COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}" \
  docker run --rm -e COMPOSER_AUTH -e COMPOSER_HOME=/tmp/ch --user "$(id -u):$(id -g)" \
  -v "$PWD/.superpowers/minimax/topes-seguros/composer":/usr/local/bin/composer:ro -v "$PWD":/app -w /app \
  --entrypoint sh ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local \
  -c 'composer install --no-progress --no-interaction --prefer-dist --no-scripts'
```

3. Entorno de pruebas y base sembrada, igual que el CI (`.env.testing` está en `.gitignore`):

```bash
cp .env.testing.example .env.testing
bash .superpowers/minimax/topes-seguros/correr.sh 'php artisan key:generate --env=testing --force && php artisan migrate:fresh --env=testing --force && php artisan shield:generate --all --option=permissions --panel=discapacidad --no-interaction --env=testing && php artisan db:seed --env=testing --force'
```

Línea base comprobada en una copia (prototipo): `tests/Unit/ConfigEnvVaciaTest.php` y `tests/Feature/IntentosDeAccesoAlPanelTest.php`
pasan (25 tests). Al final: `docker rm -f topes-disc-db && docker network rm topes-disc-net`.

## Tarea 1

`VariableDeEntorno::entero()` acepta solo enteros escritos como tal y se agrega `enteroPositivo()`.

Archivos: `app/Support/VariableDeEntorno.php` (reemplazar `entero()` y agregar `enteroPositivo()` debajo), test nuevo
`tests/Unit/VariableDeEntornoTest.php`.

Implementación (en `app/Support/VariableDeEntorno.php`, reemplaza el docblock y el cuerpo actuales de `entero()`):

```php
    /**
     * Entero escrito como tal (`12`, `-3`, `+4`, con blancos alrededor). Vacío,
     * en blanco, booleano, decimal, notación científica o texto = valor por
     * omisión: `(int)` convertía `true` en 1, `2.9` en 2 y `abc` en 0. Un `0`
     * explícito sí manda; para topes y ventanas, ver enteroPositivo().
     */
    public static function entero(mixed $valor, int $porOmision): int
    {
        if (is_int($valor)) {
            return $valor;
        }

        if (! is_string($valor)) {
            return $porOmision;
        }

        $entero = filter_var(trim($valor), FILTER_VALIDATE_INT);

        return $entero === false ? $porOmision : $entero;
    }

    /**
     * Entero de 1 en adelante: lo que entero() acepta, menos el cero y los
     * negativos, que valen como ausentes. Para topes de intentos (0 bloquea tras
     * el primer fallo), ventanas (0 apaga el tope) y expiraciones.
     */
    public static function enteroPositivo(mixed $valor, int $porOmision): int
    {
        $entero = self::entero($valor, $porOmision);

        return $entero < 1 ? $porOmision : $entero;
    }
```

Test de aceptación (`tests/Unit/VariableDeEntornoTest.php`, completo):

```php
<?php

declare(strict_types=1);

use App\Support\VariableDeEntorno;

/*
 * Candado de los lectores numéricos de VariableDeEntorno.
 *
 * `(int) env('X', 5)` convierte `X=true` en 1, `X=` y `X=abc` en 0 y `X=2.9` en 2.
 * En un tope de intentos 0 significa «bloqueado tras el primer fallo» y 1 deja
 * un solo intento por ventana para toda la municipalidad, que sale por la misma
 * IP. Lo que no es un entero escrito como tal vale como ausente.
 */

describe('entero()', function (): void {
    it('acepta enteros nativos y texto entero, con signo y blancos alrededor', function (): void {
        expect(VariableDeEntorno::entero(7, 5))->toBe(7)
            ->and(VariableDeEntorno::entero('12', 5))->toBe(12)
            ->and(VariableDeEntorno::entero(' 30 ', 5))->toBe(30)
            ->and(VariableDeEntorno::entero('0', 5))->toBe(0)
            ->and(VariableDeEntorno::entero('-3', 5))->toBe(-3)
            ->and(VariableDeEntorno::entero('+4', 5))->toBe(4);
    });

    it('un booleano vale como ausente: true NO es 1 ni false es 0', function (): void {
        expect(VariableDeEntorno::entero(true, 5))->toBe(5)
            ->and(VariableDeEntorno::entero(false, 5))->toBe(5);
    });

    it('vacío, en blanco, null, decimales, notación científica y texto valen como ausentes', function (mixed $valor): void {
        expect(VariableDeEntorno::entero($valor, 5))->toBe(5);
    })->with([
        'null' => [null],
        'vacío' => [''],
        'en blanco' => ['   '],
        'decimal en texto' => ['2.9'],
        'decimal nativo' => [2.9],
        'decimal entero' => ['3.0'],
        'científica' => ['1e3'],
        'hexadecimal' => ['0x10'],
        'texto' => ['abc'],
        'número con texto' => ['5 intentos'],
        'lista' => [[5]],
    ]);
});

describe('enteroPositivo()', function (): void {
    it('acepta enteros desde 1', function (): void {
        expect(VariableDeEntorno::enteroPositivo('1', 5))->toBe(1)
            ->and(VariableDeEntorno::enteroPositivo(20, 5))->toBe(20)
            ->and(VariableDeEntorno::enteroPositivo(' 8 ', 5))->toBe(8);
    });

    it('cero y negativos valen como ausentes: un tope 0 bloquea y una ventana 0 lo apaga', function (mixed $valor): void {
        expect(VariableDeEntorno::enteroPositivo($valor, 5))->toBe(5);
    })->with([
        'cero en texto' => ['0'],
        'cero nativo' => [0],
        'negativo' => ['-1'],
        'negativo nativo' => [-20],
    ]);

    it('hereda los rechazos de entero()', function (mixed $valor): void {
        expect(VariableDeEntorno::enteroPositivo($valor, 5))->toBe(5);
    })->with([
        'true' => [true],
        'false' => [false],
        'vacío' => [''],
        'decimal' => ['2.5'],
        'texto' => ['muchos'],
    ]);
});
```

Verificación:
```bash
bash "$S/verificar.sh" topes-seguros 1 --rojo 'bash .superpowers/minimax/topes-seguros/correr.sh "php -d memory_limit=1G vendor/bin/pest tests/Unit/VariableDeEntornoTest.php"'
bash "$S/verificar.sh" topes-seguros 1 'bash .superpowers/minimax/topes-seguros/correr.sh "php -d memory_limit=1G vendor/bin/pest tests/Unit/VariableDeEntornoTest.php"'
```

Commit: `fix(entorno): entero() rechaza booleanos, decimales y texto y se agrega enteroPositivo()`

## Tarea 2

Topes de intentos y expiraciones leídos con `enteroPositivo()`.

Archivos y cambio exacto (mismos valores por omisión):
- `config/seguridad.php:50` → `'intentos_por_cuenta' => VariableDeEntorno::enteroPositivo(env('SEGURIDAD_INTENTOS_POR_CUENTA'), 5),`
- `config/seguridad.php:52` → `'intentos_por_origen' => VariableDeEntorno::enteroPositivo(env('SEGURIDAD_INTENTOS_POR_ORIGEN'), 20),`
- `config/session.php:36` → `'lifetime' => VariableDeEntorno::enteroPositivo(env('SESSION_LIFETIME'), 120),`
- `config/services.php:32` → `'timeout' => VariableDeEntorno::enteroPositivo(env('LLM_TIMEOUT'), 90),`
Los tres archivos ya importan `App\Support\VariableDeEntorno`. No tocar `app/Filament/Pages/Auth/Ingresar.php`.

Test de aceptación: agregar AL FINAL de `tests/Unit/ConfigEnvVaciaTest.php` (usa su helper `configConEntornoVacio()`):

```php
/*
 * Topes de intentos y expiraciones: `(int) env()` convertía `true` en 1 y lo
 * vacío o el texto en 0. Con el tope por origen en 0 o 1 toda la municipalidad
 * —que sale por la misma IP— quedaba con un intento fallido por minuto.
 */
describe('topes de intentos del panel', function () {
    it('sin las variables quedan 5 por cuenta y 20 por origen', function () {
        $config = configConEntornoVacio('seguridad', [
            'SEGURIDAD_INTENTOS_POR_CUENTA' => null,
            'SEGURIDAD_INTENTOS_POR_ORIGEN' => null,
        ]);

        expect($config['intentos_por_cuenta'])->toBe(5)
            ->and($config['intentos_por_origen'])->toBe(20);
    });

    it('un valor entero positivo explícito manda', function () {
        $config = configConEntornoVacio('seguridad', [
            'SEGURIDAD_INTENTOS_POR_CUENTA' => '3',
            'SEGURIDAD_INTENTOS_POR_ORIGEN' => '50',
        ]);

        expect($config['intentos_por_cuenta'])->toBe(3)
            ->and($config['intentos_por_origen'])->toBe(50);
    });

    it('vacío, true, cero, negativo, decimal o texto caen al valor seguro', function (string $valor) {
        $config = configConEntornoVacio('seguridad', [
            'SEGURIDAD_INTENTOS_POR_CUENTA' => $valor,
            'SEGURIDAD_INTENTOS_POR_ORIGEN' => $valor,
        ]);

        expect($config['intentos_por_cuenta'])->toBe(5, "SEGURIDAD_INTENTOS_POR_CUENTA='{$valor}'")
            ->and($config['intentos_por_origen'])->toBe(20, "SEGURIDAD_INTENTOS_POR_ORIGEN='{$valor}'");
    })->with(['', '  ', 'true', 'false', '0', '-5', '2.5', 'abc']);
});

describe('expiraciones leídas del entorno', function () {
    it('SESSION_LIFETIME inválida o no positiva deja los 120 minutos', function (string $valor) {
        expect(configConEntornoVacio('session', ['SESSION_LIFETIME' => $valor])['lifetime'])
            ->toBe(120, "SESSION_LIFETIME='{$valor}'");
    })->with(['', 'true', '0', '-1', '1.5', 'abc']);

    it('SESSION_LIFETIME explícita manda', function () {
        expect(configConEntornoVacio('session', ['SESSION_LIFETIME' => '45'])['lifetime'])->toBe(45);
    });

    it('LLM_TIMEOUT inválido o no positivo deja los 90 segundos (0 sería esperar para siempre)', function (string $valor) {
        expect(configConEntornoVacio('services', ['LLM_TIMEOUT' => $valor])['llm']['timeout'])
            ->toBe(90, "LLM_TIMEOUT='{$valor}'");
    })->with(['', 'true', '0', '-1', '1.5', 'abc']);

    it('LLM_TIMEOUT explícito manda', function () {
        expect(configConEntornoVacio('services', ['LLM_TIMEOUT' => '30'])['llm']['timeout'])->toBe(30);
    });
});
```

Verificación:
```bash
bash "$S/verificar.sh" topes-seguros 2 --rojo 'bash .superpowers/minimax/topes-seguros/correr.sh "php -d memory_limit=1G vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php"'
bash "$S/verificar.sh" topes-seguros 2 'bash .superpowers/minimax/topes-seguros/correr.sh "php -d memory_limit=1G vendor/bin/pest tests/Unit/ConfigEnvVaciaTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php"'
```

Commit: `fix(config): los topes de intentos y las expiraciones no aceptan true, vacío, cero ni texto`

## Tarea 3

Prefijo propio en cada `throttle:N,M` de rutas, sin cambiar los números.

Cambios exactos:
- `routes/web.php:58` → `->middleware('throttle:60,1,csp-report')`
- `routes/web.php:253` → `'throttle:12,1,atenciones-csv'` (en la lista de middleware de `discapacidad.atenciones.csv`)
- `routes/api.php:49` → `'throttle:30,1,personas-buscar'`
- `routes/api.php:66` → `Route::middleware([TokenServicio::class, 'throttle:60,1,servicios-personas'])`
- `routes/api.php:75` → `->middleware('throttle:60,1,hub-funcionarios')`
- `tests/Feature/StrixAccesosClinicosTest.php:85` → `->toContain('throttle:30,1,personas-buscar');`

Test de aceptación (`tests/Feature/Seguridad/ThrottlePorRutaTest.php`, completo):

```php
<?php

declare(strict_types=1);

use Illuminate\Routing\Route;
use Illuminate\Support\Facades\Route as Rutas;

/*
 * `throttle:N,M` sin tercer parámetro cuenta con la llave sha1(usuario) o
 * sha1(dominio|IP), sin el nombre de la ruta (ThrottleRequests::handle()). Dos
 * rutas con throttle sin prefijo comparten el contador: sesenta reportes CSP
 * desde la red municipal dejaban sin API del hub a la misma IP, y doce búsquedas
 * del autocomplete agotaban la exportación CSV del mismo funcionario. Cada ruta
 * lleva un prefijo propio y los números no cambian.
 *
 * Se mira con gatherRouteMiddleware() —el middleware resuelto, con los grupos
 * expandidos y el del controlador incluido— y no con gatherMiddleware(), que
 * devuelve los nombres tal como se declararon.
 */

if (! function_exists('throttlesDeRuta')) {
    /** @return list<string> los parámetros de cada ThrottleRequests de la ruta («60,1,csp-report») */
    function throttlesDeRuta(Route $ruta): array
    {
        return array_values(array_map(
            static fn (string $m): string => substr($m, strpos($m, ':') + 1),
            array_filter(
                app('router')->gatherRouteMiddleware($ruta),
                static fn (mixed $m): bool => is_string($m) && preg_match('/\\\\ThrottleRequests(WithRedis)?:\d+,/', $m) === 1,
            ),
        ));
    }
}

if (! function_exists('rutaPorUri')) {
    function rutaPorUri(string $metodo, string $uri): Route
    {
        $ruta = Rutas::getRoutes()->match(request()->create($uri, $metodo));
        expect($ruta)->toBeInstanceOf(Route::class);

        return $ruta;
    }
}

it('cada ruta pública o de servicio cuenta con su propio prefijo y conserva sus números', function (string $metodo, string $uri, string $esperado): void {
    expect(throttlesDeRuta(rutaPorUri($metodo, $uri)))->toBe([$esperado]);
})->with([
    'reporte CSP' => ['POST', '/csp-report', '60,1,csp-report'],
    'API de servicio (maestro de personas)' => ['GET', '/api/servicios/v1/personas/1-9', '60,1,servicios-personas'],
    'API del hub' => ['GET', '/api/hub/funcionarios', '60,1,hub-funcionarios'],
    'autocomplete de personas' => ['GET', '/api/personas/buscar', '30,1,personas-buscar'],
    'exportación CSV de atenciones' => ['GET', '/discapacidad-atenciones.csv', '12,1,atenciones-csv'],
]);

it('agotar el cupo del reporte CSP no deja sin API del hub a la misma IP', function (): void {
    for ($i = 0; $i < 60; $i++) {
        $this->postJson('/csp-report', ['csp-report' => ['violated-directive' => 'script-src', 'blocked-uri' => "https://x.test/{$i}"]])
            ->assertNoContent();
    }

    $this->postJson('/csp-report', ['csp-report' => []])->assertStatus(429);

    // Sin HUB_TOKEN el controlador responde 503; lo que importa es que no sea 429.
    expect($this->getJson('/api/hub/funcionarios')->status())->not->toBe(429);
});
```

Verificación:
```bash
bash "$S/verificar.sh" topes-seguros 3 --rojo 'bash .superpowers/minimax/topes-seguros/correr.sh "php -d memory_limit=1G vendor/bin/pest tests/Feature/Seguridad/ThrottlePorRutaTest.php tests/Feature/StrixAccesosClinicosTest.php tests/Feature/ApiServicioPersonasTest.php"'
bash "$S/verificar.sh" topes-seguros 3 'bash .superpowers/minimax/topes-seguros/correr.sh "php -d memory_limit=1G vendor/bin/pest tests/Feature/Seguridad/ThrottlePorRutaTest.php tests/Feature/StrixAccesosClinicosTest.php tests/Feature/ApiServicioPersonasTest.php"'
```

(En rojo, el comportamiento falla con «Expecting 429 not to be 429»: el contador compartido se reproduce.)

Commit: `fix(rutas): cada throttle numérico cuenta con su propio prefijo y deja de compartir contador`

## Tarea 4

La subida temporal de Livewire cuenta aparte, y candado de que ninguna ruta vuelva a usar throttle numérico sin prefijo.

Implementación: en `app/Providers/AppServiceProvider.php`, inmediatamente después del bloque
`Livewire::addPersistentMiddleware([AcotarVidaDeSesion::class]);` (≈ línea 190-192) y antes de
`config()->set('livewire.temporary_file_upload.preview_mimes', ...)`:

```php

        // La subida temporal llega con `throttle:60,1` sin prefijo (de fábrica;
        // laravel-muni-mfa le agrega `auth` y `mfa` y arranca antes que este
        // proveedor). Sin prefijo cuenta con sha1(usuario), la misma llave del
        // autocomplete y la exportación CSV. Se reemplaza sólo el throttle, en
        // su lugar, y se conserva lo que puso el paquete. Candado:
        // tests/Feature/Seguridad/ThrottleDeSubidaLivewireTest.php.
        config()->set('livewire.temporary_file_upload.middleware', array_map(
            static fn (mixed $middleware): mixed => $middleware === 'throttle:60,1' ? 'throttle:60,1,livewire-subida' : $middleware,
            (array) (config('livewire.temporary_file_upload.middleware') ?: 'throttle:60,1'),
        ));
```

Ajustar el comentario de arriba («Fijar acá `temporary_file_upload` … PISARÍA lo que pone el paquete») solo si hace falta para que
no contradiga: este bloque NO pisa, reemplaza en su lugar el throttle y conserva `auth` y `mfa`.

Test de aceptación (`tests/Feature/Seguridad/ThrottleDeSubidaLivewireTest.php`, completo; trae su propia copia del helper
para correr solo):

```php
<?php

declare(strict_types=1);

use Illuminate\Routing\Route;
use Illuminate\Support\Facades\Route as Rutas;

/*
 * La subida temporal de Livewire trae `throttle:60,1` de fábrica (lo antepone
 * laravel-muni-mfa a `auth` y `mfa`). Sin prefijo cuenta con sha1(usuario), la
 * misma llave que el autocomplete y la exportación CSV: subir un par de archivos
 * gastaba el cupo de las otras dos. Lleva prefijo propio y conserva auth y mfa.
 */

if (! function_exists('throttlesDeRuta')) {
    /** @return list<string> los parámetros de cada ThrottleRequests de la ruta («60,1,csp-report») */
    function throttlesDeRuta(Route $ruta): array
    {
        return array_values(array_map(
            static fn (string $m): string => substr($m, strpos($m, ':') + 1),
            array_filter(
                app('router')->gatherRouteMiddleware($ruta),
                static fn (mixed $m): bool => is_string($m) && preg_match('/\\\\ThrottleRequests(WithRedis)?:\d+,/', $m) === 1,
            ),
        ));
    }
}

it('la subida temporal de Livewire cuenta aparte y conserva auth y mfa', function (): void {
    $middleware = config('livewire.temporary_file_upload.middleware');

    expect($middleware)->toBeArray()
        ->toContain('throttle:60,1,livewire-subida', 'auth', 'mfa')
        ->not->toContain('throttle:60,1');
});

it('ninguna ruta registrada usa throttle numérico sin prefijo, ni repite el de otra', function (): void {
    $prefijos = [];

    foreach (Rutas::getRoutes() as $ruta) {
        foreach (throttlesDeRuta($ruta) as $parametros) {
            $partes = explode(',', $parametros);

            expect($partes[2] ?? '')->not->toBe('', "{$ruta->uri()} usa throttle:{$parametros} sin prefijo");
            $prefijos[$partes[2]][] = $ruta->uri();
        }
    }

    $repetidos = array_filter($prefijos, static fn (array $uris): bool => count(array_unique($uris)) > 1);

    expect($prefijos)->toHaveKey('livewire-subida')
        ->and($repetidos)->toBe([]);
});
```

Verificación:
```bash
bash "$S/verificar.sh" topes-seguros 4 --rojo 'bash .superpowers/minimax/topes-seguros/correr.sh "php -d memory_limit=1G vendor/bin/pest tests/Feature/Seguridad/ThrottleDeSubidaLivewireTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/Seguridad/ThrottlePorRutaTest.php"'
bash "$S/verificar.sh" topes-seguros 4 'bash .superpowers/minimax/topes-seguros/correr.sh "php -d memory_limit=1G vendor/bin/pest tests/Feature/Seguridad/ThrottleDeSubidaLivewireTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/Seguridad/ThrottlePorRutaTest.php"'
```

(En rojo falla en `livewire/upload-file usa throttle:60,1 sin prefijo` y en el `toContain` de la subida.)

Commit: `fix(livewire): la subida temporal cuenta con prefijo propio y no gasta el cupo del CSV ni del autocomplete`

## Tarea final

Nota del prototipo: la suite completa se corrió dos veces en una copia (`git archive`, que omite `.github/`): sin el arreglo
59 fallos y con el arreglo los mismos 59 (idénticos por nombre) más 55 tests nuevos en verde. Esos 59 son del entorno de la copia
(tests que leen `.github/workflows/*.yml` y `AuthRedirectTest`, que necesita la misma `SEED_DEMO_PASSWORD` en siembra y test;
el `correr.sh` de arriba ya la fija). En el worktree real no deberían aparecer; si alguno queda, comparar contra `develop`
antes de culpar a este cambio.

```bash
bash "$S/verificar.sh" topes-seguros final 'bash .superpowers/minimax/topes-seguros/correr.sh "php -d memory_limit=1G vendor/bin/pest"'
bash "$S/verificar.sh" topes-seguros final 'bash .superpowers/minimax/topes-seguros/correr.sh "./vendor/bin/phpstan analyse --memory-limit=2G --no-progress"'
bash "$S/verificar.sh" topes-seguros final 'bash .superpowers/minimax/topes-seguros/correr.sh "./vendor/bin/pint --test"'
bash "$S/verificar.sh" topes-seguros final 'red-team-fuzzer .'
bash "$S/verificar.sh" topes-seguros final 'universal-pattern-detector --with-semgrep .'
```

## Fuera de alcance

- Cambiar cualquier número de tope, ventana o expiración, o el limitador `throttle:auth`.
- `config/filament-mcp.php:36` (solo desarrollo, apagado por omisión).
- `ArchivarAuditoria --meses` 0/negativo: mueve, no borra, y los tests de la cadena de hashes lo usan con `-1`.
- `plazo_retencion_meses` 0 en la tabla de finalidades: lo resuelve `AplicarRetencion` en laravel-muni-shared (anonimizaría a
  todos los titulares de esa finalidad); va en ese paquete, no acá.
- Otros `(int) env()` de fábrica sin efecto de seguridad: `config/queue.php:42,50,70` (`retry_after`) y `config/sentry.php`.
- `(int) config(...)` en `Ingresar.php:177-178` (la config ya llega validada).
- Reescribir los tests existentes que usan `gatherMiddleware()` (hoy no dan veredicto falso).
- Push, PR, merge y despliegue.

PLAN_LISTO
