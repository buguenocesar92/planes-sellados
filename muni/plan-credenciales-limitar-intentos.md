# Plan

**Objetivo.** Que en `credenciales-graneros` (worktree `/tmp/ai-worktrees/credenciales-graneros-claude-limitar-intentos`, rama `bugfix/claude-limitar-intentos-20261121` desde `develop`, HEAD `cecc16f`) una variable de entorno de interruptor de seguridad **definida pero vacía, en blanco o no reconocida** deje de apagar la protección:

1. `SEGURIDAD_LIMITAR_INTENTOS=` ya no apaga todos los límites de intentos (ingreso y recuperación, códigos del segundo factor, registro público) en producción;
2. `MFA_ENABLED=` ya no deja el panel sin segundo factor (mismo defecto, mismo arreglo).

Sólo un valor explícito (`false`/`0`/`off`/`no`, `true`/`1`/`on`/`yes`) manda; lo demás vale el valor por omisión seguro. Patrón tomado de seguridad-graneros `fe03e1f8` (`VariableDeEntorno::interruptor()`).

**Convivencia con el plan `purgas-seguras`** (`~/Dev/reports/muni/plan-credenciales-purgas-seguras.md`, otra rama sobre el mismo `cecc16f`): ese plan crea `app/Support/VariableDeEntorno.php` (sólo `entero()`/`enteroPositivo()`) y edita las líneas numéricas de `config/seguridad.php`. Para no chocar, este plan **no** crea ni toca `VariableDeEntorno`: el interruptor va en una clase propia, `app/Support/InterruptorDeEntorno.php` (`leer()`). Cuando ambas ramas lleguen a `develop`, `config/seguridad.php` tendrá un conflicto trivial en el bloque de `use` (las dos ramas agregan una línea `use` tras `<?php`): se resuelve dejando ambas, en orden alfabético (`InterruptorDeEntorno` antes que `VariableDeEntorno`). El resto del archivo no se solapa (este plan sólo toca líneas 15-22; el otro, 40-101). Fusionar `InterruptorDeEntorno::leer()` dentro de `VariableDeEntorno` queda fuera de alcance.

**Cómo se corren los tests en este repo.** La suite exige MariaDB con una base cuyo nombre termine en `_test` (`tests/bootstrap.php` aborta si no) y PHP 8.5 (`composer.lock`: Laravel 13.x, Pest 4.x). `make test` usa `docker compose exec app` del checkout principal, que **no** monta este worktree; `test-all.sh` corre además Playwright y manuales (fuera de alcance). Se usa el runtime municipal contra una MariaDB aislada con nombres propios (`cred-limitar-*`, para no pisar la `cred-purgas-*` del otro plan). Preparación, **una vez** antes de la Tarea 1, desde la raíz del worktree:

```bash
# Paquetes privados muni-graneros/*: token por nombre de cuenta, nunca impreso.
COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}" \
  composer install --no-interaction --no-progress --ignore-platform-reqs --no-scripts
: > .env   # .env está en .gitignore; vacío, sólo para que Laravel no avise. No poner secretos.
docker network create cred-limitar-net 2>/dev/null || true
docker run -d --name cred-limitar-db --network cred-limitar-net \
  -e MARIADB_DATABASE=sistema_test -e MARIADB_USER=sistema -e MARIADB_PASSWORD=sistema_pass \
  -e MARIADB_ROOT_PASSWORD=root_pass mariadb:11
until docker exec cred-limitar-db mariadb-admin ping -usistema -psistema_pass --silent; do sleep 2; done
```

(`sistema`/`sistema_pass` son las credenciales de prueba de `.github/workflows/ci.yml`; la `APP_KEY` se genera al vuelo. No hay secretos reales.) Si la red o el contenedor ya existen de una corrida anterior, `docker rm -f cred-limitar-db` y repetir.

Línea base comprobada sobre una copia de `cecc16f` con el comando de abajo: `Tests: 8 skipped, 295 passed`. Con las dos tareas aplicadas: `Tests: 8 skipped, 304 passed`, PHPStan `[OK] No errors`, Pint `PASS`.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.

## Diagnóstico

1. **`SEGURIDAD_LIMITAR_INTENTOS=` apaga todos los límites de intentos.**
   - `config/seguridad.php:19-22`: `'limitar_intentos' => env('SEGURIDAD_LIMITAR_INTENTOS', ! in_array(env('APP_ENV', 'production'), ['local', 'testing'], true))`. `Illuminate\Support\Env::get()` sólo aplica el valor por omisión cuando la variable está **ausente**; presente y vacía devuelve `''` (comprobado: con `SEGURIDAD_LIMITAR_INTENTOS=` y `APP_ENV=production` la clave vale `''`). También `null`/`(null)` en el `.env` dan `null`, y `off`/`no` quedan como texto (verdadero: encendido por accidente, no por regla).
   - Consumidores que leen `''` como apagado:
     - `app/Providers/AppServiceProvider.php:98-100`: `if (! config('seguridad.limitar_intentos', true)) { return Limit::none(); }` — el limitador `auth` (ingreso, recuperación y restablecimiento, `throttle:auth` en `routes/web.php`) queda sin tope por cuenta ni por origen: fuerza bruta de contraseñas sin freno.
     - `app/Livewire/VerificarMfa.php:65`: `$limitar = (bool) config('seguridad.limitar_intentos', true);` — sin tope de códigos del segundo factor: vuelve el abuso de la casilla ajena como buzón.
     - `app/Livewire/RegistroPublico.php:212`: `return (bool) config('seguridad.limitar_intentos', true);` — sin tope de registros públicos (filas y fotos de hasta 5 MB).
   - Cómo llega a producción: `.env.example:111` trae la línea comentada `# SEGURIDAD_LIMITAR_INTENTOS=true`; basta descomentarla sin valor, un compose con `SEGURIDAD_LIMITAR_INTENTOS: ${SEGURIDAD_LIMITAR_INTENTOS}` sin definir en el host, o un `-e SEGURIDAD_LIMITAR_INTENTOS=` suelto.
2. **`MFA_ENABLED=` deja el panel sin segundo factor** (mismo defecto de interruptor).
   - `config/mfa.php:16`: `'enabled' => env('MFA_ENABLED', true)` → `''` con la variable vacía.
   - `app/Http/Middleware/TwoFactorAuthentication.php:18` (`if (! config('mfa.enabled', false))` deja pasar sin verificar) y `app/Livewire/VerificarMfa.php:38`.
3. Repasados los demás `env()` de `config/*.php`: `MFA_SHOW_CODE` (`config/mfa.php:32`, por omisión `false`: vacío también es falso, dirección segura), `ACTIVITYLOG_ENABLED` (`config/activitylog.php:12`) y `TRUSTED_PROXIES` (`config/proxies.php:26-31`, lista) tienen la misma raíz pero no son límites de intentos ni segundo factor: quedan reportados en Fuera de alcance.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una función pura de conversión de entrada (texto del entorno → booleano con valor seguro por omisión) usada en dos líneas de `config/`; un patrón agregaría indirección sin ningún punto de variación real.

## Tarea 1

**Qué.** Crear `app/Support/InterruptorDeEntorno.php` y usarlo en `config/seguridad.php` para `limitar_intentos`. No tocar los consumidores (`AppServiceProvider`, `VerificarMfa`, `RegistroPublico`) ni ninguna otra línea de `config/seguridad.php` (las numéricas son del plan `purgas-seguras`). No crear ni tocar `app/Support/VariableDeEntorno.php`.

`app/Support/InterruptorDeEntorno.php` (completo):

```php
<?php

declare(strict_types=1);

namespace App\Support;

/**
 * Interpreta lo que devolvió `env()` para un interruptor de seguridad sin dejar
 * que una variable VACÍA lo apague.
 *
 * El segundo argumento de env() sólo se aplica cuando la variable está AUSENTE.
 * Presente y vacía (un compose con el valor sin rellenar, un `.env` copiado del
 * ejemplo, un `-e NOMBRE=` suelto) devuelve '' —falso para PHP— y el valor por
 * omisión no corre: `SEGURIDAD_LIMITAR_INTENTOS=` apagaba todos los límites de
 * intentos y `MFA_ENABLED=` dejaba el panel sin segundo factor. Acá lo vacío,
 * en blanco o no reconocido vale como ausente y sólo un valor explícito manda.
 * Se usa desde `config/` para sobrevivir a `config:cache`. Mismo criterio que
 * `VariableDeEntorno::interruptor()` de seguridad-graneros.
 */
final class InterruptorDeEntorno
{
    /**
     * Sólo `false`, `0`, `off` y `no` apagan; sólo `true`, `1`, `on` y `yes`
     * encienden (sin distinguir mayúsculas ni espacios). Cualquier otra cosa
     * vale el valor por omisión, que para un interruptor de seguridad es el
     * estado seguro.
     */
    public static function leer(mixed $valor, bool $porOmision): bool
    {
        if (is_bool($valor)) {
            return $valor;
        }

        if (! is_string($valor) || trim($valor) === '') {
            return $porOmision;
        }

        return filter_var(trim($valor), FILTER_VALIDATE_BOOL, FILTER_NULL_ON_FAILURE) ?? $porOmision;
    }
}
```

`config/seguridad.php`:
- Tras `<?php` agregar una línea en blanco, `use App\Support\InterruptorDeEntorno;` y otra en blanco (así lo deja Pint; con nombre totalmente calificado Pint falla por `fully_qualified_strict_types`).
- En el comentario del bloque, tras `| Se puede forzar con la variable para probar el comportamiento real.` y su `|`, agregar:

```
    | La variable DEFINIDA PERO VACÍA (`SEGURIDAD_LIMITAR_INTENTOS=`) no apaga
    | los límites: env() devolvería '' y producción quedaría sin tope de
    | intentos de ingreso, de códigos del segundo factor ni de registros. Vacía
    | o no reconocida vale como ausente; sólo un valor explícito manda.
    |
```

- Reemplazar líneas 19-22 por:

```php
    'limitar_intentos' => InterruptorDeEntorno::leer(
        env('SEGURIDAD_LIMITAR_INTENTOS'),
        ! in_array(env('APP_ENV', 'production'), ['local', 'testing'], true),
    ),
```

(`env('SEGURIDAD_LIMITAR_INTENTOS')` sigue literal en `config/` para el contrato de `.env.example`.)

**Tests de aceptación** (archivos nuevos, completos).

`tests/Unit/InterruptorDeEntornoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Support\InterruptorDeEntorno;

/*
 * `env()` sólo aplica el valor por omisión cuando la variable está AUSENTE.
 * Presente y vacía (`SEGURIDAD_LIMITAR_INTENTOS=` en un compose o en un .env
 * copiado del ejemplo) devuelve '' —falso para PHP— y apagaba todos los límites
 * de intentos (ingreso, recuperación, códigos del segundo factor y registro
 * público). Un interruptor de seguridad sólo se apaga con un valor explícito.
 */
describe('InterruptorDeEntorno::leer', function () {
    it('ausente, vacío, en blanco o no reconocido vale el valor por omisión', function () {
        foreach ([null, '', '   ', 'quizas', 'enabled', '2', []] as $valor) {
            expect(InterruptorDeEntorno::leer($valor, true))->toBeTrue()
                ->and(InterruptorDeEntorno::leer($valor, false))->toBeFalse();
        }
    });

    it('sólo un valor explícito lo apaga', function () {
        foreach ([false, 'false', '0', 'off', 'no', 'FALSE', ' Off '] as $valor) {
            expect(InterruptorDeEntorno::leer($valor, true))->toBeFalse();
        }
    });

    it('sólo un valor explícito lo enciende', function () {
        foreach ([true, 'true', '1', 'on', 'yes', 'TRUE', ' Yes '] as $valor) {
            expect(InterruptorDeEntorno::leer($valor, false))->toBeTrue();
        }
    });
});
```

`tests/Unit/ConfigInterruptoresDeSeguridadTest.php` (el helper se llama `configConInterruptor`, distinto del `configSeguridadConEntorno` del otro plan, porque Pest carga todos los archivos en un mismo proceso):

```php
<?php

declare(strict_types=1);

/*
 * Carga cada archivo de config con el entorno manipulado a mano, sin levantar la
 * aplicación. `Illuminate\Support\Env::get()` lee $_SERVER, $_ENV y getenv(), y
 * sólo aplica el valor por omisión cuando la variable está AUSENTE: con `X=` el
 * interruptor quedaba en '' y el consumidor (`! config(...)`) lo leía apagado.
 */
if (! function_exists('configConInterruptor')) {
    /**
     * @param  array<string, string|null>  $entorno  variable => valor; null = ausente
     * @return array<string, mixed>
     */
    function configConInterruptor(string $archivo, array $entorno): array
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

            return require dirname(__DIR__, 2)."/config/{$archivo}.php";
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

describe('SEGURIDAD_LIMITAR_INTENTOS', function () {
    $limitar = fn (?string $valor, string $entorno): mixed => configConInterruptor('seguridad', [
        'SEGURIDAD_LIMITAR_INTENTOS' => $valor,
        'APP_ENV' => $entorno,
    ])['limitar_intentos'];

    it('sin la variable, en producción los límites quedan encendidos', function () use ($limitar) {
        expect($limitar(null, 'production'))->toBeTrue();
    });

    it('vacía, en blanco o no reconocida NO apaga los límites en producción', function () use ($limitar) {
        foreach (['', '  ', 'quizas'] as $valor) {
            expect($limitar($valor, 'production'))->toBeTrue("SEGURIDAD_LIMITAR_INTENTOS='{$valor}'");
        }
    });

    it('vacía en local o en testing sigue apagado, igual que sin la variable', function () use ($limitar) {
        expect($limitar('', 'local'))->toBeFalse()
            ->and($limitar('', 'testing'))->toBeFalse()
            ->and($limitar(null, 'local'))->toBeFalse();
    });

    it('un valor explícito manda en cualquier entorno', function () use ($limitar) {
        foreach (['false', '0', 'off', 'no'] as $apagado) {
            expect($limitar($apagado, 'production'))->toBeFalse("SEGURIDAD_LIMITAR_INTENTOS={$apagado}");
        }
        foreach (['true', '1', 'on', 'yes'] as $encendido) {
            expect($limitar($encendido, 'local'))->toBeTrue("SEGURIDAD_LIMITAR_INTENTOS={$encendido}");
        }
    });
});
```

Comprobado en el prototipo: sin el arreglo, 3 de 3 en `InterruptorDeEntornoTest` fallan (clase inexistente) y 3 de 4 en `SEGURIDAD_LIMITAR_INTENTOS` fallan (`Failed asserting that '' is true.`); con el arreglo, 7 verdes, y siguen verdes `LimiteDeIngresoTest`, `RegistroPublicoLimiteTest` y `MfaLimiteReenvioTest`.

Verificación:

```bash
bash "$S/verificar.sh" limitar-intentos 1 --rojo 'docker run --rm --network cred-limitar-net -v "$PWD":/app -w /app --entrypoint php -e APP_ENV=testing -e APP_KEY=base64:$(head -c32 /dev/urandom | base64) -e DB_CONNECTION=mariadb -e DB_HOST=cred-limitar-db -e DB_PORT=3306 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e CACHE_STORE=array -e SESSION_DRIVER=array -e QUEUE_CONNECTION=sync -e BROADCAST_CONNECTION=null ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Unit/InterruptorDeEntornoTest.php tests/Unit/ConfigInterruptoresDeSeguridadTest.php'
bash "$S/verificar.sh" limitar-intentos 1 'docker run --rm --network cred-limitar-net -v "$PWD":/app -w /app --entrypoint php -e APP_ENV=testing -e APP_KEY=base64:$(head -c32 /dev/urandom | base64) -e DB_CONNECTION=mariadb -e DB_HOST=cred-limitar-db -e DB_PORT=3306 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e CACHE_STORE=array -e SESSION_DRIVER=array -e QUEUE_CONNECTION=sync -e BROADCAST_CONNECTION=null ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Unit/InterruptorDeEntornoTest.php tests/Unit/ConfigInterruptoresDeSeguridadTest.php tests/Feature/LimiteDeIngresoTest.php tests/Feature/RegistroPublicoLimiteTest.php tests/Feature/MfaLimiteReenvioTest.php'
```

Commit: `fix(seguridad): SEGURIDAD_LIMITAR_INTENTOS vacía ya no apaga los límites de intentos`

## Tarea 2

**Qué.** Usar `InterruptorDeEntorno::leer()` en `config/mfa.php` para `enabled`. No tocar `show_code` (por omisión `false`: vacío ya cae del lado seguro) ni el middleware.

`config/mfa.php`:
- Tras `<?php` agregar una línea en blanco, `use App\Support\InterruptorDeEntorno;` y otra en blanco.
- En el comentario del bloque, tras `| En PRODUCCIÓN debe quedar en true.` y su `|`, agregar:

```
    | La variable DEFINIDA PERO VACÍA (`MFA_ENABLED=` en un compose o en un .env
    | copiado del ejemplo) NO apaga el segundo factor: env() devolvería '' —falso
    | para el middleware— y el panel quedaría sin MFA sin que nadie lo pidiera.
    | Sólo un valor explícito (false, 0, off, no) lo apaga.
    |
```

- Reemplazar la línea 16 por:

```php
    'enabled' => InterruptorDeEntorno::leer(env('MFA_ENABLED'), true),
```

**Tests de aceptación.** Agregar al final de `tests/Unit/ConfigInterruptoresDeSeguridadTest.php` (creado en la Tarea 1; reutiliza `configConInterruptor`):

```php

describe('MFA_ENABLED', function () {
    $mfa = fn (?string $valor): mixed => configConInterruptor('mfa', ['MFA_ENABLED' => $valor])['enabled'];

    it('sin la variable, vacía, en blanco o no reconocida el segundo factor queda encendido', function () use ($mfa) {
        foreach ([null, '', '  ', 'quizas'] as $valor) {
            expect($mfa($valor))->toBeTrue('MFA_ENABLED='.var_export($valor, true));
        }
    });

    it('sólo un valor explícito lo apaga', function () use ($mfa) {
        foreach (['false', '0', 'off', 'no'] as $apagado) {
            expect($mfa($apagado))->toBeFalse("MFA_ENABLED={$apagado}");
        }
        expect($mfa('true'))->toBeTrue();
    });
});
```

Comprobado en el prototipo: con `config/mfa.php` original, `--filter MFA_ENABLED` da `2 failed` (salida 1); con el arreglo, `2 passed`.

Verificación:

```bash
bash "$S/verificar.sh" limitar-intentos 2 --rojo 'docker run --rm --network cred-limitar-net -v "$PWD":/app -w /app --entrypoint php -e APP_ENV=testing -e APP_KEY=base64:$(head -c32 /dev/urandom | base64) -e DB_CONNECTION=mariadb -e DB_HOST=cred-limitar-db -e DB_PORT=3306 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e CACHE_STORE=array -e SESSION_DRIVER=array -e QUEUE_CONNECTION=sync -e BROADCAST_CONNECTION=null ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Unit/ConfigInterruptoresDeSeguridadTest.php --filter MFA_ENABLED'
bash "$S/verificar.sh" limitar-intentos 2 'docker run --rm --network cred-limitar-net -v "$PWD":/app -w /app --entrypoint php -e APP_ENV=testing -e APP_KEY=base64:$(head -c32 /dev/urandom | base64) -e DB_CONNECTION=mariadb -e DB_HOST=cred-limitar-db -e DB_PORT=3306 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e CACHE_STORE=array -e SESSION_DRIVER=array -e QUEUE_CONNECTION=sync -e BROADCAST_CONNECTION=null ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local -d memory_limit=1G ./vendor/bin/pest --colors=never tests/Unit/ConfigInterruptoresDeSeguridadTest.php'
```

Commit: `fix(mfa): MFA_ENABLED vacía ya no deja el panel sin segundo factor`

## Tarea final

Esperado: Pest `Tests: 8 skipped, 304 passed` (295 de base + 3 + 6), sin `failed`; PHPStan `[OK] No errors`; Pint `PASS`; los dos escáneres con salida 0 (salida 1 = hallazgo alto, se corrige).

```bash
bash "$S/verificar.sh" limitar-intentos final 'docker run --rm --network cred-limitar-net -v "$PWD":/app -w /app --entrypoint php -e APP_ENV=testing -e APP_KEY=base64:$(head -c32 /dev/urandom | base64) -e DB_CONNECTION=mariadb -e DB_HOST=cred-limitar-db -e DB_PORT=3306 -e DB_DATABASE=sistema_test -e DB_USERNAME=sistema -e DB_PASSWORD=sistema_pass -e CACHE_STORE=array -e SESSION_DRIVER=array -e QUEUE_CONNECTION=sync -e BROADCAST_CONNECTION=null ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local -d memory_limit=1G ./vendor/bin/pest --colors=never'
bash "$S/verificar.sh" limitar-intentos final 'docker run --rm -v "$PWD":/app -w /app --entrypoint php ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" limitar-intentos final 'docker run --rm -v "$PWD":/app -w /app --entrypoint php ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.5-local ./vendor/bin/pint --test'
bash "$S/verificar.sh" limitar-intentos final 'red-team-fuzzer .'
bash "$S/verificar.sh" limitar-intentos final 'universal-pattern-detector --with-semgrep .'
```

Al terminar: `docker rm -f cred-limitar-db && docker network rm cred-limitar-net`, y borrar el `.env` vacío del worktree si se creó en la preparación (no versionado). `vendor/` queda (ignorado por git).

## Fuera de alcance

- Todo lo del plan `purgas-seguras`: `(int) env()` de `config/seguridad.php:40-101`, `app/Support/VariableDeEntorno.php`, la purga `personas:purgar-fotos-pendientes` y los prefijos de `throttle:N,M`. No crear, editar ni mover nada de eso.
- Fusionar `InterruptorDeEntorno::leer()` en `VariableDeEntorno` (p. ej. como `booleano()`) una vez integradas ambas ramas.
- `ACTIVITYLOG_ENABLED=` (`config/activitylog.php:12`): vacía apaga la bitácora de actividad (trazabilidad, Ley 21.719). Misma raíz; se reporta para otra tarea.
- `TRUSTED_PROXIES=` (`config/proxies.php:26-31`): vacía deja la lista en `['']`. Es una lista, no un interruptor; seguridad-graneros lo resolvió con `VariableDeEntorno::lista()`. Otra tarea.
- `MFA_SHOW_CODE`, `OCTANE_HTTPS`, `AWS_USE_PATH_STYLE_ENDPOINT` y demás booleanos cuyo valor por omisión ya es `false` (vacío cae del mismo lado).
- Tocar los consumidores (`AppServiceProvider`, `VerificarMfa`, `RegistroPublico`, `TwoFactorAuthentication`) o cualquier número de tope o ventana.
- `.env.example`, `phpunit.xml`, `docker-compose*.yml`, `Makefile`, `test-all.sh`, CI, E2E/Playwright, manuales.
- Propagar a otros repos del ecosistema.
- Push, PR, merge y despliegue.

PLAN_LISTO
