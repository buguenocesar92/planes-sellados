# Plan

**Objetivo.** Que en `credenciales-graneros` (worktree `/tmp/ai-worktrees/credenciales-graneros-claude-purgas-seguras`, rama `bugfix/claude-purgas-seguras-20261121` desde `develop`, HEAD `cecc16f`):

1. la purga `personas:purgar-fotos-pendientes` **nunca** borre fotos con un plazo menor a 1 día (ni por la variable ni por `--dias`), y falle con un mensaje claro sin tocar nada;
2. los topes, ventanas y plazos numéricos de `config/seguridad.php` dejen de leerse con `(int) env()`: un booleano (`true`), un vacío o un no-entero valen el valor por omisión; en topes y ventanas además un valor `< 1` vale el valor por omisión;
3. cada ruta con `throttle:N,M` y la subida temporal de Livewire tengan contador propio (prefijo), **sin cambiar ningún número**.

Patrón tomado de seguridad-graneros (`f97a93ae` `VariableDeEntorno::entero()` que rechaza booleanos; `a5552a5d` purgas que fallan con plazo `< 1`). El repo **no** tiene `App\Support\VariableDeEntorno`: se crea una versión mínima (sólo `entero()` y `enteroPositivo()`; nada de `interruptor()`/`lista()`/`decimal()`, que aquí no se usan).

**Cómo se corren los tests en este repo.** La suite exige MariaDB con una base cuyo nombre termine en `_test` (`tests/bootstrap.php` aborta si no) y PHP 8.5 (`composer.lock` resuelve Laravel 13.42 / Pest 4.7.8). `make test` usa `docker compose exec app` del checkout principal, que **no** monta este worktree; `test-all.sh` además corre Playwright y manuales (fuera de alcance). Por eso se usa el runtime municipal contra una MariaDB aislada. Preparación, **una vez** antes de la Tarea 1, desde la raíz del worktree:

```bash
composer install --no-interaction --no-progress --ignore-platform-reqs --no-scripts
: > .env   # .env está en .gitignore; vacío, sólo para que Laravel no avise al no encontrarlo. No poner secretos.
docker network create cred-purgas-net 2>/dev/null || true
docker run -d --name cred-purgas-db --network cred-purgas-net \
  -e MARIADB_DATABASE=sistema_test -e MARIADB_USER=sistema -e MARIADB_PASSWORD=sistema_pass \
  -e MARIADB_ROOT_PASSWORD=root_pass mariadb:11
until docker exec cred-purgas-db mariadb-admin ping -usistema -psistema_pass --silent; do sleep 2; done
```

(Las credenciales `sistema`/`sistema_pass` son las de prueba de `.github/workflows/ci.yml`; la `APP_KEY` se genera al vuelo en cada corrida. No hay secretos reales.)

En todo el plan, `PEST` abrevia este comando (en los bloques de verificación va escrito completo):

```
docker run --rm --network cred-purgas-net -v "$PWD":/app -w /app --entrypoint php -e APP_ENV=testing -e APP_KEY=base64:$(head -c32 /dev/urandom | base64) -e DB_CONNECTION=mariadb -e DB_HOST=cred-purgas-db -e DB_PORT=3306 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e CACHE_STORE=array -e SESSION_DRIVER=array -e QUEUE_CONNECTION=sync -e BROADCAST_CONNECTION=null ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local -d memory_limit=1G ./vendor/bin/pest --colors=never
```

Línea base comprobada con ese comando sobre una copia de `cecc16f`: `Tests: 8 skipped, 295 passed`. Con las tres tareas aplicadas: `Tests: 8 skipped, 337 passed`, PHPStan `[OK] No errors`, Pint `PASS`.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Diagnóstico

1. **Purga que puede borrarlo todo.**
   - `app/Console/Commands/PurgarFotosPendientes.php:35`: `$dias = (int) ($this->option('dias') ?: config('seguridad.dias_de_retencion_de_fotos_pendientes', 30));`. `--dias=0` es `"0"`, falso para PHP, y cae al config (el operador pidió 0 y se aplican 30, sin aviso). `--dias=-3` pasa como -3. `--dias=treinta` pasa como 0.
   - `app/Console/Commands/PurgarFotosPendientes.php:36`: `$limite = now()->subDays($dias);` con 0 deja el corte en este instante y con un negativo en el futuro: `created_at < $limite` alcanza a **todos** los pendientes de `origen=registro` y se borran sus fotos (dato personal, Ley 21.719; irreversible).
   - `config/seguridad.php:78`: `'dias_de_retencion_de_fotos_pendientes' => (int) env('SEGURIDAD_DIAS_FOTOS_PENDIENTES', 30)`. `SEGURIDAD_DIAS_FOTOS_PENDIENTES=` (presente y vacía) → `env()` devuelve `''` → `(int) ''` = 0 → la tarea agendada de las 02:30 (`routes/console.php:47-49`) borra las fotos de todos los pendientes. `=true` → 1 día.
2. **`(int) env()` en config.** `grep -n "(int) env" config/*.php` sólo encuentra `config/seguridad.php`: líneas **40** (`codigos_por_ventana`), **42** (`ventana_de_codigos_en_minutos`), **64** (`registros_por_minuto`), **78** (plazo de fotos, ver 1), **99** (`intentos_por_cuenta`), **101** (`intentos_por_origen`). `env()` sólo aplica el default cuando la variable está ausente; vacía da 0 y `true` da 1. Comprobado en el vendor (`Illuminate\Cache\RateLimiter::tooManyAttempts()` / `increment()`, Laravel 13.x) y empíricamente con un test descartable:
   - **Tope en 0** (`tooManyAttempts($k, 0)` + `hit`): `pasa, bloq, bloq…` — pasa uno y bloquea a todos durante la ventana. Consumidores:
     - `codigos_por_ventana` → `app/Livewire/VerificarMfa.php:60,66`: un solo código de segundo factor cada 30 min.
     - `registros_por_minuto` → `app/Livewire/RegistroPublico.php:221-223`: un registro por minuto.
     - `intentos_por_cuenta` / `intentos_por_origen` → `Limit::perMinute()` en `app/Providers/AppServiceProvider.php:105-106` (limitador `auth`, misma lógica en `ThrottleRequests`): con origen en 0 **o en 1 (`true`)**, la municipalidad entera —que sale por una IP— queda con un intento de ingreso/recuperación por minuto: denegación de servicio autoinfligida.
   - **Ventana en 0** (`ventana_de_codigos_en_minutos` → `VerificarMfa.php:61,79` `hit(..., decaySeconds: 0)`): `Repository::add()` con TTL ≤ 0 no guarda el temporizador, `tooManyAttempts()` resetea en cada llamada y el tope **queda apagado** (`pasa` ×8 con tope 5): vuelve el abuso de la casilla ajena como buzón que ese tope existe para frenar.
   - `true` en cualquiera → 1 (topes al mínimo; plazo de fotos en 1 día).
3. **Throttle sin prefijo, contador compartido.** `Illuminate\Routing\Middleware\ThrottleRequests::handle()` arma la llave como `$prefix.$this->resolveRequestSignature($request)`, y sin sesión la firma es `sha1(dominio|IP)`: igual para todas las rutas con `throttle:N,M` sin tercer parámetro.
   - `routes/web.php:21` `/registro` `throttle:10,1`; `routes/web.php:25,27,29` `/c/{credencial}`, `/qr.svg`, `/foto` `throttle:60,1`; `app/Providers/AppServiceProvider.php:81` subida temporal de Livewire `throttle:30,1` (la usan el panel y el registro público).
   - Efecto reproducido: 10 GET a `/c/{ulid}` y el GET a `/registro` responde **429**. Ver una credencial son 3 peticiones (página + QR + foto), así que abrir 4 credenciales desde la red municipal deja el registro en 429 para todo el edificio, y la subida de fotos comparte el mismo cupo.
   - El limitador con nombre `throttle:auth` (`routes/web.php:64,80,108`) **no** tiene el problema: `handleRequestUsingNamedLimiter` incluye el nombre en la llave.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son tres correcciones locales de validación de entrada (una función pura de conversión, una guarda de cláusula en un comando y un parámetro de middleware); un patrón agregaría indirección sin ningún punto de variación real.

## Tarea 1

**Qué.** Crear `app/Support/VariableDeEntorno.php` y usarlo en las seis líneas de `config/seguridad.php`.

- `entero(mixed $valor, int $porOmision): int` — `int` se devuelve tal cual; booleano, no-string (null, array) o string que no sea entero (`filter_var(trim($valor), FILTER_VALIDATE_INT)` falla: `''`, `'  '`, `'treinta'`, `'3O'`, `'2.5'`, `'1e3'`) → `$porOmision`. `'0'` y negativos explícitos **sí** mandan (quien consume decide). Diferencia deliberada con seguridad-graneros: allí `is_numeric` acepta `'2.5'` y lo trunca a 2; acá un no-entero vale el default.
- `enteroPositivo(mixed $valor, int $porOmision): int` — `entero()` y, si el resultado es `< 1`, `$porOmision`.
- `config/seguridad.php`: agregar `use App\Support\VariableDeEntorno;` tras `<?php` y reemplazar:
  - líneas 40, 42, 64, 99, 101: `(int) env('X', N)` → `VariableDeEntorno::enteroPositivo(env('X'), N)` (mismos N: 5, 30, 3, 5, 20);
  - línea 78: `(int) env('SEGURIDAD_DIAS_FOTOS_PENDIENTES', 30)` → `VariableDeEntorno::entero(env('SEGURIDAD_DIAS_FOTOS_PENDIENTES'), 30)` — **no** `enteroPositivo`: un 0 explícito tiene que llegar a la purga para que ésta falle a la vista (Tarea 2), no quedar tapado por 30.
- No tocar los comentarios ni el resto del archivo. No tocar los consumidores (`(int) config(...)` en `VerificarMfa`, `RegistroPublico`, `AppServiceProvider` siguen igual).

Código de referencia (prototipado y verde):

```php
<?php

declare(strict_types=1);

namespace App\Support;

/**
 * Interpreta lo que devolvió `env()` para un valor numérico sin dejar que una
 * variable vacía o un booleano pisen el valor por omisión.
 *
 * El segundo argumento de env() sólo se aplica cuando la variable está AUSENTE.
 * Presente y vacía devuelve '' y `(int) ''` es 0; la palabra «true» llega como
 * el booleano `true` y `(int) true` es 1. Con `(int) env()` un
 * `SEGURIDAD_DIAS_FOTOS_PENDIENTES=` dejaba la retención en 0 días y la purga
 * borraba las fotos de todos los pendientes. Se usa desde `config/` para
 * sobrevivir a `config:cache`. Mismo criterio que seguridad-graneros.
 */
final class VariableDeEntorno
{
    /**
     * Entero: booleano, vacío, en blanco o no entero = valor por omisión. Un `0`
     * o un negativo explícito sí manda (quien lo consume decide si lo acepta).
     */
    public static function entero(mixed $valor, int $porOmision): int
    {
        if (is_int($valor)) {
            return $valor;
        }

        if (is_bool($valor) || ! is_string($valor)) {
            return $porOmision;
        }

        $entero = filter_var(trim($valor), FILTER_VALIDATE_INT);

        return $entero === false ? $porOmision : $entero;
    }

    /**
     * Entero mayor que cero, para topes y ventanas de un limitador: un tope de
     * cero deja pasar uno y bloquea a todos los demás, y una ventana de cero no
     * deja temporizador y apaga el límite. Cualquier cosa menor a 1 vale el
     * valor por omisión.
     */
    public static function enteroPositivo(mixed $valor, int $porOmision): int
    {
        $entero = self::entero($valor, $porOmision);

        return $entero < 1 ? $porOmision : $entero;
    }
}
```

**Tests de aceptación** (archivos nuevos, completos).

`tests/Unit/VariableDeEntornoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Support\VariableDeEntorno;

/*
 * `env()` convierte la palabra «true» en el booleano `true`, y `(int) true` es 1;
 * una variable presente y vacía devuelve '' y `(int) ''` es 0. En los topes y
 * plazos de config/seguridad.php eso dejaba la retención de fotos en 0 días (la
 * purga borraba las de todos los pendientes) o el tope de ingresos por origen en
 * 1 por minuto para toda la municipalidad.
 */
describe('VariableDeEntorno::entero', function () {
    it('un booleano vale el valor por omisión, nunca 1 ni 0', function () {
        expect(VariableDeEntorno::entero(true, 30))->toBe(30)
            ->and(VariableDeEntorno::entero(false, 30))->toBe(30);
    });

    it('ausente, vacía, en blanco o no entera vale el valor por omisión', function () {
        foreach ([null, '', '  ', 'treinta', '3O', '2.5', '1e3', []] as $valor) {
            expect(VariableDeEntorno::entero($valor, 30))->toBe(30);
        }
    });

    it('un entero o un texto entero manda, incluidos el cero y los negativos', function () {
        expect(VariableDeEntorno::entero(45, 30))->toBe(45)
            ->and(VariableDeEntorno::entero('45', 30))->toBe(45)
            ->and(VariableDeEntorno::entero(' 45 ', 30))->toBe(45)
            ->and(VariableDeEntorno::entero('0', 30))->toBe(0)
            ->and(VariableDeEntorno::entero('-3', 30))->toBe(-3);
    });
});

describe('VariableDeEntorno::enteroPositivo', function () {
    it('cero o negativo vale el valor por omisión: un tope o una ventana de cero no es un tope', function () {
        foreach ([0, '0', -1, '-5'] as $valor) {
            expect(VariableDeEntorno::enteroPositivo($valor, 5))->toBe(5);
        }
    });

    it('booleano, vacío o no entero vale el valor por omisión', function () {
        foreach ([true, false, null, '', ' ', 'cinco', '2.5'] as $valor) {
            expect(VariableDeEntorno::enteroPositivo($valor, 5))->toBe(5);
        }
    });

    it('un entero positivo manda', function () {
        expect(VariableDeEntorno::enteroPositivo(1, 5))->toBe(1)
            ->and(VariableDeEntorno::enteroPositivo('40', 5))->toBe(40);
    });
});
```

`tests/Unit/ConfigSeguridadEntornoTest.php`:

```php
<?php

declare(strict_types=1);

/*
 * Carga config/seguridad.php con el entorno manipulado a mano, sin levantar la
 * aplicación. `Illuminate\Support\Env::get()` lee $_SERVER, $_ENV y getenv(), y
 * sólo aplica el valor por omisión cuando la variable está AUSENTE: con `X=` o
 * `X=true` el `(int) env()` daba 0 o 1.
 */
if (! function_exists('configSeguridadConEntorno')) {
    /**
     * @param  array<string, string|null>  $entorno  variable => valor; null = ausente
     * @return array<string, mixed>
     */
    function configSeguridadConEntorno(array $entorno): array
    {
        $previos = [];
        foreach (array_keys($entorno) as $variable) {
            $previos[$variable] = [$_SERVER[$variable] ?? null, $_ENV[$variable] ?? null, getenv($variable)];
        }

        $fijar = static function (string $variable, string|false|null $valor): void {
            if ($valor === null || $valor === false) {
                unset($_SERVER[$variable], $_ENV[$variable]);
                putenv($variable);
            } else {
                $_SERVER[$variable] = $valor;
                $_ENV[$variable] = $valor;
                putenv($variable.'='.$valor);
            }
        };

        try {
            foreach ($entorno as $variable => $valor) {
                $fijar($variable, $valor);
            }

            return require dirname(__DIR__, 2).'/config/seguridad.php';
        } finally {
            foreach ($previos as $variable => [$server, $env, $getenv]) {
                $fijar($variable, $getenv);
                foreach ([['_SERVER', $server], ['_ENV', $env]] as [$tabla, $valor]) {
                    if ($valor === null) {
                        unset($GLOBALS[$tabla][$variable]);
                    } else {
                        $GLOBALS[$tabla][$variable] = $valor;
                    }
                }
            }
        }
    }
}

dataset('valores numéricos de seguridad', [
    'códigos por ventana' => ['SEGURIDAD_CODIGOS_POR_VENTANA', 'codigos_por_ventana', 5],
    'ventana de códigos' => ['SEGURIDAD_VENTANA_CODIGOS_MINUTOS', 'ventana_de_codigos_en_minutos', 30],
    'registros por minuto' => ['SEGURIDAD_REGISTROS_POR_MINUTO', 'registros_por_minuto', 3],
    'días de fotos pendientes' => ['SEGURIDAD_DIAS_FOTOS_PENDIENTES', 'dias_de_retencion_de_fotos_pendientes', 30],
    'intentos por cuenta' => ['SEGURIDAD_INTENTOS_POR_CUENTA', 'intentos_por_cuenta', 5],
    'intentos por origen' => ['SEGURIDAD_INTENTOS_POR_ORIGEN', 'intentos_por_origen', 20],
]);

it('«true» en el .env no se lee como 1', function (string $variable, string $clave, int $porOmision) {
    expect(configSeguridadConEntorno([$variable => 'true'])[$clave])->toBe($porOmision);
})->with('valores numéricos de seguridad');

it('vacía o en blanco no se lee como 0', function (string $variable, string $clave, int $porOmision) {
    expect(configSeguridadConEntorno([$variable => ''])[$clave])->toBe($porOmision)
        ->and(configSeguridadConEntorno([$variable => '   '])[$clave])->toBe($porOmision);
})->with('valores numéricos de seguridad');

it('ausente vale el valor por omisión y un entero explícito manda', function (string $variable, string $clave, int $porOmision) {
    expect(configSeguridadConEntorno([$variable => null])[$clave])->toBe($porOmision)
        ->and(configSeguridadConEntorno([$variable => '7'])[$clave])->toBe(7);
})->with('valores numéricos de seguridad');

it('un tope o una ventana en cero no apaga ni estrangula el límite', function (string $variable, string $clave) {
    // Con la ventana en 0 el RateLimiter no deja temporizador y el tope de
    // códigos queda sin efecto; con un tope en 0 pasa uno y se bloquea a todos
    // los demás (con el de origen, a la municipalidad entera).
    expect(configSeguridadConEntorno([$variable => '0'])[$clave])->toBeGreaterThan(0);
})->with([
    'códigos por ventana' => ['SEGURIDAD_CODIGOS_POR_VENTANA', 'codigos_por_ventana'],
    'ventana de códigos' => ['SEGURIDAD_VENTANA_CODIGOS_MINUTOS', 'ventana_de_codigos_en_minutos'],
    'registros por minuto' => ['SEGURIDAD_REGISTROS_POR_MINUTO', 'registros_por_minuto'],
    'intentos por cuenta' => ['SEGURIDAD_INTENTOS_POR_CUENTA', 'intentos_por_cuenta'],
    'intentos por origen' => ['SEGURIDAD_INTENTOS_POR_ORIGEN', 'intentos_por_origen'],
]);

it('el plazo de fotos en cero se conserva tal cual, para que la purga lo rechace', function () {
    expect(configSeguridadConEntorno(['SEGURIDAD_DIAS_FOTOS_PENDIENTES' => '0'])['dias_de_retencion_de_fotos_pendientes'])->toBe(0);
});
```

Rojo esperado (comprobado): `Tests: 23 failed, 7 passed` — los 6 de `VariableDeEntornoTest` con `Class "App\Support\VariableDeEntorno" not found`; en `ConfigSeguridadEntornoTest` fallan «true» (6), «vacía» (6) y «cero» (5); pasan «ausente» (6) y «plazo de fotos en cero» (1). Verde: `Tests: 30 passed`.

Verificación:

```bash
bash "$S/verificar.sh" purgas-seguras 1 --rojo 'docker run --rm --network cred-purgas-net -v "$PWD":/app -w /app --entrypoint php -e APP_ENV=testing -e APP_KEY=base64:$(head -c32 /dev/urandom | base64) -e DB_CONNECTION=mariadb -e DB_HOST=cred-purgas-db -e DB_PORT=3306 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e CACHE_STORE=array -e SESSION_DRIVER=array -e QUEUE_CONNECTION=sync -e BROADCAST_CONNECTION=null ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Unit/VariableDeEntornoTest.php tests/Unit/ConfigSeguridadEntornoTest.php'
bash "$S/verificar.sh" purgas-seguras 1 'docker run --rm --network cred-purgas-net -v "$PWD":/app -w /app --entrypoint php -e APP_ENV=testing -e APP_KEY=base64:$(head -c32 /dev/urandom | base64) -e DB_CONNECTION=mariadb -e DB_HOST=cred-purgas-db -e DB_PORT=3306 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e CACHE_STORE=array -e SESSION_DRIVER=array -e QUEUE_CONNECTION=sync -e BROADCAST_CONNECTION=null ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Unit/VariableDeEntornoTest.php tests/Unit/ConfigSeguridadEntornoTest.php'
```

Commit: `fix(config): un booleano o una variable vacía ya no dejan en 0 o 1 los topes y el plazo de fotos de seguridad`

Archivos: `app/Support/VariableDeEntorno.php`, `config/seguridad.php`, `tests/Unit/VariableDeEntornoTest.php`, `tests/Unit/ConfigSeguridadEntornoTest.php` (`git commit --only -- <esas rutas>`).

## Tarea 2

**Qué.** `app/Console/Commands/PurgarFotosPendientes.php`: el plazo se resuelve en un método privado `plazoEnDias(): ?int` y, si es `null` o `< 1`, el comando escribe con `$this->error()` un mensaje que contenga `no se borra nada` y devuelve `self::FAILURE` **antes** de la consulta.

- `plazoEnDias()`: si `$this->option('dias') === null` (no se pasó) → `(int) config('seguridad.dias_de_retencion_de_fotos_pendientes', 30)` (el config ya viene saneado por la Tarea 1; un 0 explícito llega como 0). Si se pasó → `filter_var(trim($opcion), FILTER_VALIDATE_INT)`; `false` → `null`. Así `--dias=0` ya no cae al config, y `--dias=treinta`, `--dias=1.5` o `--dias=` fallan en vez de valer 0 o el config.
- No usar `is_string($opcion)`: Larastan tipa la opción como `string|null` y PHPStan nivel 8 lo marca `function.alreadyNarrowedType` (comprobado).
- No cambiar firma (`{--dias= : …}`), ni la consulta, ni el mensaje de éxito, ni `routes/console.php`.

Código de referencia (prototipado, PHPStan `[OK]`):

```php
    public function handle(): int
    {
        $dias = $this->plazoEnDias();

        // Un plazo menor a un día no es un plazo: con `subDays(0)` el corte queda
        // en este instante y con uno negativo en el futuro, y se borraban las
        // fotos de TODOS los pendientes. Se falla sin borrar nada, para que la
        // tarea programada quede en rojo y alguien corrija la variable.
        if ($dias === null || $dias < 1) {
            $valor = $dias ?? var_export($this->option('dias'), true);
            $this->error("Plazo de retención inválido ({$valor} días): no se borra nada.");

            return self::FAILURE;
        }

        $limite = now()->subDays($dias);
        // … resto igual …
    }

    /**
     * La opción manda si viene; si no, el config. `null` = la opción vino pero
     * no es un entero (antes `--dias=0` caía al config porque `"0"` es falso).
     */
    private function plazoEnDias(): ?int
    {
        $opcion = $this->option('dias');

        if ($opcion === null) {
            return (int) config('seguridad.dias_de_retencion_de_fotos_pendientes', 30);
        }

        $dias = filter_var(trim($opcion), FILTER_VALIDATE_INT);

        return $dias === false ? null : $dias;
    }
```

**Tests de aceptación.** Agregar al final de `tests/Feature/PurgarFotosPendientesTest.php` (sin tocar los tres tests existentes; el archivo ya trae `uses(RefreshDatabase::class)`, `Storage::fake('fotos')` en `beforeEach` y los `use` de `Persona` y `Storage`). El nombre `pendienteRecienteConFoto` no existe en ningún otro test (comprobado; Pest carga todos los archivos en el mismo proceso):

```php

/*
 * Un plazo menor a un día no es un plazo: con `now()->subDays(0)` el corte queda
 * en este instante y con uno negativo en el futuro, así que la purga borraba las
 * fotos de TODOS los pendientes. Antes, además, `--dias=0` caía al config porque
 * `"0"` es falso para PHP. Ahora el comando falla sin borrar nada, y la tarea
 * programada queda en rojo.
 */
function pendienteRecienteConFoto(string $ruta): Persona
{
    Storage::disk('fotos')->put($ruta, 'contenido');

    return Persona::factory()->create([
        'estado' => 'pendiente',
        'origen' => 'registro',
        'foto_path' => $ruta,
    ]);
}

it('con el plazo del config en cero no borra nada y falla', function () {
    config()->set('seguridad.dias_de_retencion_de_fotos_pendientes', 0);
    $persona = pendienteRecienteConFoto('personas/cero.jpg');

    $this->artisan('personas:purgar-fotos-pendientes')
        ->expectsOutputToContain('no se borra nada')
        ->assertFailed();

    Storage::disk('fotos')->assertExists('personas/cero.jpg');
    expect($persona->fresh()->foto_path)->toBe('personas/cero.jpg');
});

it('con el plazo del config negativo no borra nada y falla', function () {
    config()->set('seguridad.dias_de_retencion_de_fotos_pendientes', -5);
    $persona = pendienteRecienteConFoto('personas/negativo.jpg');

    $this->artisan('personas:purgar-fotos-pendientes')->assertFailed();

    Storage::disk('fotos')->assertExists('personas/negativo.jpg');
    expect($persona->fresh()->foto_path)->toBe('personas/negativo.jpg');
});

it('rechaza --dias menor a uno o no entero sin borrar nada', function (string $dias) {
    $persona = pendienteRecienteConFoto('personas/opcion.jpg');

    $this->artisan('personas:purgar-fotos-pendientes', ['--dias' => $dias])
        ->expectsOutputToContain('no se borra nada')
        ->assertFailed();

    Storage::disk('fotos')->assertExists('personas/opcion.jpg');
    expect($persona->fresh()->foto_path)->toBe('personas/opcion.jpg');
})->with(['cero' => '0', 'negativo' => '-3', 'texto' => 'treinta', 'decimal' => '1.5', 'vacío' => '']);

it('--dias válido manda sobre el config', function () {
    config()->set('seguridad.dias_de_retencion_de_fotos_pendientes', 30);
    Storage::disk('fotos')->put('personas/diez.jpg', 'contenido');
    $persona = Persona::factory()->create([
        'estado' => 'pendiente',
        'origen' => 'registro',
        'foto_path' => 'personas/diez.jpg',
    ]);
    $persona->forceFill(['created_at' => now()->subDays(10)])->save();

    $this->artisan('personas:purgar-fotos-pendientes', ['--dias' => '5'])->assertSuccessful();

    Storage::disk('fotos')->assertMissing('personas/diez.jpg');
    expect($persona->fresh()->foto_path)->toBeNull();
});
```

Rojo esperado (comprobado): `Tests: 7 failed, 4 passed` (fallan los dos de config y los cinco del dataset; pasan los tres existentes y «--dias válido»). Verde: `Tests: 11 passed`.

Verificación:

```bash
bash "$S/verificar.sh" purgas-seguras 2 --rojo 'docker run --rm --network cred-purgas-net -v "$PWD":/app -w /app --entrypoint php -e APP_ENV=testing -e APP_KEY=base64:$(head -c32 /dev/urandom | base64) -e DB_CONNECTION=mariadb -e DB_HOST=cred-purgas-db -e DB_PORT=3306 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e CACHE_STORE=array -e SESSION_DRIVER=array -e QUEUE_CONNECTION=sync -e BROADCAST_CONNECTION=null ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Feature/PurgarFotosPendientesTest.php'
bash "$S/verificar.sh" purgas-seguras 2 'docker run --rm --network cred-purgas-net -v "$PWD":/app -w /app --entrypoint php -e APP_ENV=testing -e APP_KEY=base64:$(head -c32 /dev/urandom | base64) -e DB_CONNECTION=mariadb -e DB_HOST=cred-purgas-db -e DB_PORT=3306 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e CACHE_STORE=array -e SESSION_DRIVER=array -e QUEUE_CONNECTION=sync -e BROADCAST_CONNECTION=null ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Feature/PurgarFotosPendientesTest.php'
```

Commit: `fix(retencion): la purga de fotos pendientes no borra nada con un plazo menor a un día, tampoco por --dias`

Archivos: `app/Console/Commands/PurgarFotosPendientes.php`, `tests/Feature/PurgarFotosPendientesTest.php`.

## Tarea 3

**Qué.** Tercer parámetro (prefijo) en cada `throttle:N,M`, mismos números:

- `routes/web.php:21` `throttle:10,1` → `throttle:10,1,registro`
- `routes/web.php:25` `throttle:60,1` → `throttle:60,1,credencial`
- `routes/web.php:27` `throttle:60,1` → `throttle:60,1,credencial-qr`
- `routes/web.php:29` `throttle:60,1` → `throttle:60,1,credencial-foto`
- `app/Providers/AppServiceProvider.php:81` `'throttle:30,1',` → `'throttle:30,1,subida-livewire',`

Se elige prefijo y no `RateLimiter::for()` con nombre: es el cambio mínimo, deja los números visibles en la ruta y `ThrottleRequests::handle()` ya lo soporta (`$prefix.$this->resolveRequestSignature($request)`). Livewire toma la lista tal cual (`FileUploadConfiguration::middleware()` lee `livewire.temporary_file_upload.middleware`). No tocar `throttle:auth`. Se puede ajustar el comentario de `routes/web.php:18-19` para decir «con cupo propio por IP», sin más.

**Tests de aceptación.** Archivo nuevo `tests/Feature/CupoDeThrottlePorRutaTest.php`:

```php
<?php

declare(strict_types=1);

use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Route;

/*
 * `throttle:N,M` sin tercer parámetro cuenta con la llave sha1(dominio|IP), la
 * MISMA para todas las rutas que lo usan: el registro público (10/min), las tres
 * rutas de la credencial pública (60/min) y la subida temporal de Livewire
 * (30/min) compartían un solo contador por IP. Abrir diez credenciales desde la
 * red municipal —que sale a internet por una sola dirección— dejaba el
 * formulario de registro en 429 para todo el edificio. Cada ruta lleva ahora su
 * prefijo propio; los números no cambian.
 */
uses(RefreshDatabase::class);

it('consultar credenciales no gasta el cupo del registro público', function () {
    foreach (range(1, 10) as $_) {
        $this->get('/c/01JQQQQQQQQQQQQQQQQQQQQQQQ')->assertNotFound();
    }

    $this->get('/registro')->assertOk();
});

it('el registro público sigue cortando en diez por minuto', function () {
    foreach (range(1, 10) as $_) {
        $this->get('/registro')->assertOk();
    }

    $this->get('/registro')->assertStatus(429);
});

it('cada ruta con throttle numérico lleva un prefijo propio y los números de siempre', function () {
    $esperado = [
        'registro' => ['10', '1'],
        'credencial.publica' => ['60', '1'],
        'credencial.qr' => ['60', '1'],
        'credencial.foto' => ['60', '1'],
    ];

    $prefijos = [];
    foreach ($esperado as $nombre => [$intentos, $minutos]) {
        $throttle = collect(Route::getRoutes()->getByName($nombre)?->gatherMiddleware() ?? [])
            ->first(fn ($middleware) => is_string($middleware) && str_starts_with($middleware, 'throttle:'));

        expect($throttle)->not->toBeNull("la ruta {$nombre} perdió su throttle");

        $partes = explode(',', substr((string) $throttle, strlen('throttle:')));

        expect($partes)->toHaveCount(3, "la ruta {$nombre} no lleva prefijo propio: {$throttle}")
            ->and([$partes[0], $partes[1]])->toBe([$intentos, $minutos])
            ->and($partes[2])->not->toBe('');

        $prefijos[] = $partes[2];
    }

    expect(array_unique($prefijos))->toHaveCount(count($prefijos), 'dos rutas comparten prefijo');
});

it('la subida temporal de Livewire tiene su propio cupo, con el mismo tope', function () {
    $throttle = collect(config('livewire.temporary_file_upload.middleware'))
        ->first(fn ($middleware) => is_string($middleware) && str_starts_with($middleware, 'throttle:'));

    $partes = explode(',', substr((string) $throttle, strlen('throttle:')));

    expect($partes)->toHaveCount(3)
        ->and([$partes[0], $partes[1]])->toBe(['30', '1'])
        ->and($partes[2])->not->toBeIn(['', 'registro', 'credencial', 'credencial-qr', 'credencial-foto']);
});
```

Rojo esperado (comprobado): `Tests: 3 failed, 1 passed` — el primero con `Expected response status code [200] but received 429.`; pasa «sigue cortando en diez». Verde: `Tests: 4 passed`.

Verificación:

```bash
bash "$S/verificar.sh" purgas-seguras 3 --rojo 'docker run --rm --network cred-purgas-net -v "$PWD":/app -w /app --entrypoint php -e APP_ENV=testing -e APP_KEY=base64:$(head -c32 /dev/urandom | base64) -e DB_CONNECTION=mariadb -e DB_HOST=cred-purgas-db -e DB_PORT=3306 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e CACHE_STORE=array -e SESSION_DRIVER=array -e QUEUE_CONNECTION=sync -e BROADCAST_CONNECTION=null ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Feature/CupoDeThrottlePorRutaTest.php'
bash "$S/verificar.sh" purgas-seguras 3 'docker run --rm --network cred-purgas-net -v "$PWD":/app -w /app --entrypoint php -e APP_ENV=testing -e APP_KEY=base64:$(head -c32 /dev/urandom | base64) -e DB_CONNECTION=mariadb -e DB_HOST=cred-purgas-db -e DB_PORT=3306 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e CACHE_STORE=array -e SESSION_DRIVER=array -e QUEUE_CONNECTION=sync -e BROADCAST_CONNECTION=null ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Feature/CupoDeThrottlePorRutaTest.php tests/Feature/SubidaArchivosPublicaTest.php tests/Feature/CredencialPublicaTest.php tests/Feature/RegistroPublicoTest.php tests/Feature/RegistroPublicoLimiteTest.php'
```

Commit: `fix(throttle): el registro público, la credencial pública y la subida de Livewire dejan de compartir un solo cupo por IP`

Archivos: `routes/web.php`, `app/Providers/AppServiceProvider.php`, `tests/Feature/CupoDeThrottlePorRutaTest.php`.

## Tarea final

Esperado: Pest `Tests: 8 skipped, 337 passed` (295 de base + 30 + 8 + 4), sin `failed`; PHPStan `[OK] No errors`; Pint `PASS`; los dos escáneres con salida 0 (salida 1 = hallazgo alto, se corrige).

```bash
bash "$S/verificar.sh" purgas-seguras final 'docker run --rm --network cred-purgas-net -v "$PWD":/app -w /app --entrypoint php -e APP_ENV=testing -e APP_KEY=base64:$(head -c32 /dev/urandom | base64) -e DB_CONNECTION=mariadb -e DB_HOST=cred-purgas-db -e DB_PORT=3306 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e CACHE_STORE=array -e SESSION_DRIVER=array -e QUEUE_CONNECTION=sync -e BROADCAST_CONNECTION=null ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local -d memory_limit=1G ./vendor/bin/pest --colors=never'
bash "$S/verificar.sh" purgas-seguras final 'docker run --rm -v "$PWD":/app -w /app --entrypoint php ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" purgas-seguras final 'docker run --rm -v "$PWD":/app -w /app --entrypoint php ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local ./vendor/bin/pint --test'
bash "$S/verificar.sh" purgas-seguras final 'red-team-fuzzer .'
bash "$S/verificar.sh" purgas-seguras final 'universal-pattern-detector --with-semgrep .'
```

Al terminar: `docker rm -f cred-purgas-db && docker network rm cred-purgas-net`, y borrar el `.env` vacío del worktree si se creó en la preparación (no versionado). `vendor/` queda (ignorado por git).

## Fuera de alcance

- `config/seguridad.php:19-22` `limitar_intentos`: `SEGURIDAD_LIMITAR_INTENTOS=` (vacía) devuelve `''`, que es falso, y **apaga** todos los límites (`AppServiceProvider.php:98` devuelve `Limit::none()`; `VerificarMfa` y `RegistroPublico` dejan de contar). Mismo defecto de interruptor que corrigió `fe03e1f8` en seguridad-graneros con `VariableDeEntorno::interruptor()`. Va en otra tarea; aquí sólo se reporta.
- Otros `env()` sin `(int)` de `config/*.php` (booleanos, listas, `MFA_*`, `TRUSTED_PROXIES`, etc.).
- Cambiar cualquier número de throttle o tope, pasar a limitadores con nombre (`RateLimiter::for`), o tocar `throttle:auth`.
- La llave por usuario autenticado de `throttle:N,M` (con sesión la firma es el id de usuario, también compartida entre rutas; con los prefijos queda separada igual).
- Propagar el arreglo a control-acceso-graneros, licencias-graneros y los demás repos del informe `~/Dev/reports/muni/variantes-seguridad-en-otros-repos-20261121.md`.
- `.env.example`, `docker-compose*.yml`, `Makefile`, `test-all.sh`, CI, E2E/Playwright, manuales.
- Push, PR, merge y despliegue.

PLAN_LISTO
