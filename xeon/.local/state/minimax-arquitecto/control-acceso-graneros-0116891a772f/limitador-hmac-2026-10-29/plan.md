# Plan: llave del limitador por cuenta con HMAC (control-acceso-graneros)

## Estado del repo
Anotado el 2026-10-29 con los comandos pedidos:
- `git status -sb`: `## develop...origin/develop [detrás 11]`, ` M .githooks/strix-guard.sha256` (cambio ajeno sin commitear), `?? .worktrees/`.
- Rama actual: `develop` (local, 11 commits detrás de `origin/develop`, tip `origin/develop` = `8ebd4fd`).
- Worktrees: hay 5 ajenos (`bugfix/claude-seguridad-control-acceso-high` en `.worktrees/seg-high-1792903958`, `bugfix/minimax-rescate-fixes-high-control-acceso-20261029`, `bugfix/minimax-residuales-control-acceso-20261029`, `bugfix/minimax-servicios-redis-pins`, `bugfix/minimax-frankenphp-1.13.2`). Sus commits locales sin push NO se tocan.
- `sesion estado`: sin marcador de sesión.
- Remote: `origin git@github-graneros:muni-graneros/control-acceso-graneros.git`.
- CI (`.github/workflows/ci.yml`): `push`/`pull_request` sobre `main` y `develop` -> la troncal de integración es `origin/develop`.

Decisión: aunque no hay marcador, hay un cambio ajeno sin commitear en la raíz (`.githooks/strix-guard.sha256`) y la raíz está atrasada, así que se trabaja en un worktree propio. NO tocar la raíz.

```
cd /home/cesar/Dev/muni/control-acceso-graneros
git fetch origin
git worktree add .worktrees/limitador-hmac -b bugfix/claude-limitador-hmac-2026-10-29 origin/develop
cd .worktrees/limitador-hmac
bash /home/cesar/Dev/scripts/sesion tomar . "limitador por cuenta con HMAC (Ley 21.719)"
```
Verificar que el worktree se creó (`git worktree list` lo muestra) antes de seguir; si `worktree add` falla, parar y reportar (no usar `git -C` esperando caer en el worktree). Si el worktree no tiene `vendor/`/`.env`: `composer install` y copiar `.env` desde la raíz (sin imprimirlo); el CI usa `.github/scripts/reintentar-red.sh` para composer. Commits siempre con `git commit --only -- <rutas>`. Nunca `.githooks/` ni `--no-verify`.

Al estar el repo marcado como pin de strix-guard desactualizado, el push puede bloquearse: está fuera de alcance.

## Diagnóstico
Verificado sobre `origin/develop`:
1. `app/Filament/Pages/Auth/Ingresar.php:231`: `return 'acceso-panel:cuenta:'.sha1(strtolower(trim($correo)));` en `Ingresar::llaveDeCuenta()`. SHA-1 sin clave del correo: con acceso a la caché (Redis/tabla `cache`, vida ~60 s) se recupera el correo por diccionario. Además `strtolower` no normaliza letras no ASCII (`Ñ`), distinto de `mb_strtolower`. La llave se usa en `Ingresar.php:77` (`authenticate()`) y en los tests `tests/Feature/IntentosDeAccesoAlPanelTest.php:65,78,86-91,129,141` (todos pasan por `Ingresar::llaveDeCuenta()`, no cambian).
2. `app/Providers/AppServiceProvider.php:139`: `$limites[] = Limit::perMinute(5)->by('cuenta:'.sha1($correo));` en `RateLimiter::for('auth', ...)` (línea 130). Mismo problema. Además `$correo = mb_strtolower(trim((string) $request->input('email')))` (línea 136): si `email` llega como array (`email[]=x`), `(string)` sobre array lanza `ErrorException` ("Array to string conversion") -> 500 en una ruta pública. Se endurece con `is_string`.
3. `AppServiceProvider.php:149` `sha1((string) $key)` del limitador `ingest` usa el bearer token / IP, no el correo: FUERA de alcance. `Ingresar.php:219` (`llaveDelOrigen`, sha1 de IP): fuera de alcance (este plan es solo la llave por cuenta).
4. Registro de actividad: NO guarda el correo en claro. No existe `app/Listeners/`; no hay `credentials['email']` en `app/`. El listener de `Failed` está en `AppServiceProvider.php:109-117` y guarda `guard`, `ip_hash` (HMAC con APP_KEY) y `cuenta_existe`, sin correo (el comentario de la línea 105-107 lo dice). Por lo tanto NO hay tarea de `cuenta_hash` ni migración de datos de `activity_log`.
5. Test existente que fija la llave vieja: `tests/Feature/Seguridad/LimiterAuthTest.php:64` (`->toBe('cuenta:'.sha1('alguien@municipalidadgraneros.cl'))`). Hay que actualizarlo (Tarea 2). `tests/Feature/RateLimitAuthTest.php` solo verifica `maxAttempts` y no cambia.
6. No existe `app/Support/Seguridad/` ni `HuellaDeCuenta` (`app/Support/` tiene `Csp/`, `Contraste.php`, etc.): hay que crear el helper.
7. Versiones (composer.json): PHP `^8.4`, `laravel/framework ^13.0`, `filament/filament ^5.10`, `spatie/laravel-activitylog ^5.1`, `pestphp/pest ^4.7`, `larastan/larastan ^3.10`. Es una APP (no un paquete): el helper vive en `App\Support\Seguridad`, sin cambios de `composer.json`.
8. CI real (`ci.yml`): `./vendor/bin/pint --test`, `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` (nivel 8, `phpstan.neon`, path `app`), `php -d memory_limit=1G ./vendor/bin/pest`. `phpunit.xml`: `CACHE_STORE=array`, `APP_ENV=testing`, BD `sistema_test` (el test de esta tarea no toca BD).

## Tarea 1: helper `HuellaDeCuenta` + llave del panel
Archivos:
- crear `app/Support/Seguridad/HuellaDeCuenta.php`
- crear `tests/Feature/HuellaDeCuentaTest.php`
- crear `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`
- editar `app/Filament/Pages/Auth/Ingresar.php` (import + línea 231 + docblock 224-228)

Paso 1 (ROJO), escribir primero los dos tests. `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`:

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\Ingresar;
use App\Support\Seguridad\HuellaDeCuenta;

it('la llave del limitador por cuenta no contiene el SHA-1 del correo', function () {
    $llave = Ingresar::llaveDeCuenta('Victima@Ejemplo.test');

    expect($llave)->toBe('acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador('victima@ejemplo.test'))
        ->and($llave)->not->toContain(sha1('victima@ejemplo.test'));
});

it('mayúsculas, espacios y letras no ASCII dan la misma llave', function () {
    expect(Ingresar::llaveDeCuenta('  NUÑEZ@Ejemplo.cl '))
        ->toBe(Ingresar::llaveDeCuenta('nuñez@ejemplo.cl'));
});

it('otra clave de aplicación da otra llave: un volcado de la caché no se revierte por diccionario', function () {
    config(['app.key' => 'clave-uno']);
    $uno = Ingresar::llaveDeCuenta('a@ejemplo.cl');
    config(['app.key' => 'clave-dos']);

    expect(Ingresar::llaveDeCuenta('a@ejemplo.cl'))->not->toBe($uno);
});
```

`tests/Feature/HuellaDeCuentaTest.php` (literal del scaffold, `f2a4537`):

```php
<?php

declare(strict_types=1);

use App\Support\Seguridad\HuellaDeCuenta;

beforeEach(function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);
});

it('normaliza mayúsculas y espacios antes de calcular la huella', function () {
    expect(HuellaDeCuenta::paraRegistro('  Quien@Ejemplo.cl '))
        ->toBe(HuellaDeCuenta::paraRegistro('quien@ejemplo.cl'));
});

it('la huella del registro es el HMAC-SHA256 del correo normalizado con la clave de la aplicación', function () {
    expect(HuellaDeCuenta::paraRegistro('Quien@Ejemplo.cl'))
        ->toBe(hash_hmac('sha256', 'quien@ejemplo.cl', 'clave-de-prueba-no-productiva'));
});

it('normaliza también letras no ASCII', function () {
    expect(HuellaDeCuenta::paraRegistro('NUÑEZ@Ejemplo.cl'))
        ->toBe(HuellaDeCuenta::paraRegistro('nuñez@ejemplo.cl'));
});

it('cuentas distintas dan huellas distintas', function () {
    expect(HuellaDeCuenta::paraRegistro('una@ejemplo.cl'))
        ->not->toBe(HuellaDeCuenta::paraRegistro('otra@ejemplo.cl'));
});

it('cambiar la clave de la aplicación cambia la huella', function () {
    $antes = HuellaDeCuenta::paraRegistro('una@ejemplo.cl');
    config(['app.key' => 'otra-clave-de-prueba']);

    expect(HuellaDeCuenta::paraRegistro('una@ejemplo.cl'))->not->toBe($antes);
});

it('sin correo no hay huella', function (?string $correo) {
    expect(HuellaDeCuenta::paraRegistro($correo))->toBeNull();
})->with([null, '', '   ']);

it('la llave del limitador no es la huella del registro ni un SHA-1 sin clave', function () {
    $limitador = HuellaDeCuenta::paraLimitador('una@ejemplo.cl');

    expect($limitador)->toMatch('/^[0-9a-f]{64}$/')
        ->and($limitador)->not->toBe(HuellaDeCuenta::paraRegistro('una@ejemplo.cl'))
        ->and($limitador)->not->toBe(sha1('una@ejemplo.cl'))
        ->and(HuellaDeCuenta::paraLimitador('  UNA@ejemplo.cl '))->toBe($limitador);
});

it('la llave del limitador depende de la clave de la aplicación', function () {
    $antes = HuellaDeCuenta::paraLimitador('una@ejemplo.cl');
    config(['app.key' => 'otra-clave-de-prueba']);

    expect(HuellaDeCuenta::paraLimitador('una@ejemplo.cl'))->not->toBe($antes);
});
```

Rojo esperado: `./vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/HuellaDeCuentaTest.php` falla (clase `HuellaDeCuenta` inexistente; sin ella ni siquiera carga). Confirmar el rojo ANTES de implementar.

Paso 2 (MÍNIMO). Crear `app/Support/Seguridad/HuellaDeCuenta.php` (literal del scaffold; `paraRegistro` queda disponible aunque aquí aún no tenga llamador, por el contrato común entre repos):

```php
<?php

declare(strict_types=1);

namespace App\Support\Seguridad;

/**
 * La huella de una cuenta (su correo), para no guardar ni dejar en la caché el
 * correo mismo (Ley 21.719: guardar dato personal solo si hace falta).
 *
 * - `paraRegistro`: HMAC-SHA256 del correo normalizado con `config('app.key')`.
 * - `paraLimitador`: la misma construcción con otro dominio ('limitador|'), para
 *   que la llave de la caché no sirva de pista en el registro ni al revés.
 *
 * Es SEUDONIMIZACIÓN, no anonimización: quien tenga APP_KEY puede calcular la
 * huella de un correo conocido y reconocerla. Siguen siendo datos personales.
 * Rotar APP_KEY corta la correlación (APP_PREVIOUS_KEYS solo sirve para
 * descifrar, no para estas huellas).
 *
 * La normalización es una sola, aquí: minúsculas multibyte y sin espacios
 * alrededor.
 */
final class HuellaDeCuenta
{
    public static function paraRegistro(?string $correo): ?string
    {
        if (! filled($correo)) {
            return null;
        }

        return self::hmac(self::normalizar($correo));
    }

    public static function paraLimitador(string $correo): string
    {
        return self::hmac('limitador|'.self::normalizar($correo));
    }

    private static function normalizar(string $correo): string
    {
        return mb_strtolower(trim($correo));
    }

    private static function hmac(string $mensaje): string
    {
        return hash_hmac('sha256', $mensaje, (string) config('app.key'));
    }
}
```

En `app/Filament/Pages/Auth/Ingresar.php`: añadir `use App\Support\Seguridad\HuellaDeCuenta;` (orden alfabético, antes de `use DanHarrin\...`), cambiar línea 231 por
`return 'acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador($correo);`
y reemplazar el docblock de `llaveDeCuenta` por:

```php
    /**
     * La llave del tope por cuenta.
     *
     * Sin la IP a propósito: es lo que hace que el cupo sea de verdad por
     * cuenta y no por (cuenta, dirección). La normalización del correo y la
     * clave viven en HuellaDeCuenta, el único lugar donde se reduce un correo
     * a una huella, o «Ana@…» y «ana@…» serían dos cupos distintos para la
     * misma cuenta. Con clave, y no un SHA-1 del correo, para que un volcado de
     * la caché no se revierta por diccionario.
     */
```
(el docblock actual de ~222-228 menciona "el limitador de «/login»"; reemplazarlo completo.)

Verificación:
```
./vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/HuellaDeCuentaTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php 2>&1 | tee -a .superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt
```
Esperado: todo en verde (11 tests nuevos + los de IntentosDeAccesoAlPanel intactos). Revertir momentáneamente la línea 231 y comprobar que `LlaveDeCuentaDelLimitadorTest` vuelve a rojo (el test detecta el fallo), luego restaurar.

Commit: `git commit --only -- app/Support/Seguridad/HuellaDeCuenta.php app/Filament/Pages/Auth/Ingresar.php tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php -m "La llave del limitador por cuenta del panel lleva clave (HMAC), no SHA-1 del correo"` (sin atribución a IA; nota: archivos nuevos hay que `git add -N` o `git add` esas rutas antes del `--only`).

Criterios: la llave contiene un HMAC-SHA256 de 64 hex, depende de `app.key`, normaliza con `mb_strtolower`, y `Ingresar::llaveDeCuenta` mantiene firma pública.

## Tarea 2: limitador `auth` de `AppServiceProvider`
Archivos: editar `app/Providers/AppServiceProvider.php` (import + líneas 136-140), editar `tests/Feature/Seguridad/LimiterAuthTest.php` (línea 64 + dos casos nuevos).

Paso 1 (ROJO). En `tests/Feature/Seguridad/LimiterAuthTest.php`:
- añadir `use App\Support\Seguridad\HuellaDeCuenta;` a los imports.
- cambiar la aserción de la línea 64 a:
```php
        ->and($porCuenta->key)->toBe('cuenta:'.HuellaDeCuenta::paraLimitador('alguien@municipalidadgraneros.cl'))
        ->and($porCuenta->key)->not->toContain(sha1('alguien@municipalidadgraneros.cl'));
```
- añadir al final (usa el helper `limiteAuthPara()` ya existente en el archivo; ver cómo se llama en la línea 52 y 70):
```php
it('la llave por cuenta del limitador auth cambia con otra clave de aplicación', function (): void {
    $this->app['env'] = 'local';

    config(['app.key' => 'clave-uno']);
    $uno = limiteAuthPara('181.42.197.77', ['email' => 'a@ejemplo.cl'])[1]->key;
    config(['app.key' => 'clave-dos']);
    $dos = limiteAuthPara('181.42.197.77', ['email' => 'a@ejemplo.cl'])[1]->key;

    expect($uno)->not->toBe($dos);
});

it('un correo que llega como arreglo no revienta el limitador: solo cuenta por IP', function (): void {
    $this->app['env'] = 'local';

    $limites = limiteAuthPara('181.42.197.77', ['email' => ['a@ejemplo.cl']]);

    expect($limites)->toBeArray()->toHaveCount(1)
        ->and($limites[0]->key)->toBe('origen:181.42.197.77');
});
```
Antes de escribirlos, leer `limiteAuthPara()` en ese archivo y adaptar la forma de pasar los datos (si crea el `Request` con `Request::create('/login','POST',$datos)`, `email[]` llega como array; si el helper normaliza otra cosa, ajustar el test, no el contrato).
Rojo esperado: `./vendor/bin/pest tests/Feature/Seguridad/LimiterAuthTest.php` falla en la llave (sha1 vigente) y, en el caso del arreglo, con `ErrorException` "Array to string conversion".

Paso 2 (MÍNIMO). En `AppServiceProvider.php` añadir `use App\Support\Seguridad\HuellaDeCuenta;` (entre `RespaldoConfigurado` y `ScriptsNavigateOnce`, orden alfabético: `RespaldoConfigurado`, `ScriptsNavigateOnce`, `Seguridad\HuellaDeCuenta` — comprobar con Pint) y reemplazar:
```php
            $correo = mb_strtolower(trim((string) $request->input('email')));
            if ($correo !== '') {
                $limites[] = Limit::perMinute(5)->by('cuenta:'.sha1($correo));
            }
```
por:
```php
            // Solo texto: «email[]=…» llega como arreglo y, convertido a string,
            // lanza un error en una ruta pública. Sin correo válido solo cuenta la IP.
            $entrada = $request->input('email');
            $correo = is_string($entrada) ? trim($entrada) : '';
            if ($correo !== '') {
                // HMAC con APP_KEY (HuellaDeCuenta): la llave vive en la caché y un
                // SHA-1 del correo se revierte por diccionario (Ley 21.719).
                $limites[] = Limit::perMinute(5)->by('cuenta:'.HuellaDeCuenta::paraLimitador($correo));
            }
```
(`paraLimitador` ya hace trim + mb_strtolower; un correo de solo espacios queda excluido por `trim` previo.)

Verificación:
```
./vendor/bin/pest tests/Feature/Seguridad/LimiterAuthTest.php tests/Feature/RateLimitAuthTest.php 2>&1 | tee -a .superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt
```
Esperado: verde. Revertir momentáneamente el cambio del provider y confirmar que los tests nuevos vuelven a rojo.

Commit: `git commit --only -- app/Providers/AppServiceProvider.php tests/Feature/Seguridad/LimiterAuthTest.php -m "El limitador auth por cuenta usa HMAC y no revienta con un correo que no es texto"`.

## Tarea 3: verificación completa
Comandos (cada uno con `2>&1 | tee -a .superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt`):
1. `./vendor/bin/pint --test` -> esperado: sin diferencias (si hay, `./vendor/bin/pint <archivos tocados>` y amendar en un commit nuevo `--only`).
2. `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` -> `[OK] No errors` (nivel 8; el CI usa 1G).
3. `php -d memory_limit=1G ./vendor/bin/pest` -> suite completa verde. Si falla algo ajeno al diff (BD `sistema_test` ausente, etc.), reportarlo con la causa, no arreglarlo fuera de alcance.
4. `grep -rn "sha1(strtolower\|'cuenta:'.sha1" app tests` -> sin resultados.
5. `git diff origin/develop --stat` -> solo los 6 archivos esperados: `HuellaDeCuenta.php`, `Ingresar.php`, `AppServiceProvider.php`, `HuellaDeCuentaTest.php`, `LlaveDeCuentaDelLimitadorTest.php`, `LimiterAuthTest.php`); nada de `.githooks/`.
6. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .`: salida 1 = corregir.

Nota de despliegue (documentar en el mensaje del último commit o en el informe de cierre): cambiar la llave reinicia los contadores de intentos en curso; expiran en <= 60 s, así que el efecto es una ventana de <= 1 minuto con los cupos por cuenta en cero. Rotar `APP_KEY` también reinicia estos contadores (y corta la correlación de `ip_hash`).

## Fuera de alcance
- Publicar: no push, no PR, no merge (el push está bloqueado hoy por el pin de strix-guard; no usar `--no-verify`).
- Ejecutar migraciones en producción (este cambio no tiene migraciones; `activity_log` no guarda el correo, ver Diagnóstico 4).
- `paraRegistro()` se crea por paridad con el scaffold pero NO se conecta a ningún listener aquí.
- `llaveDelOrigen` (sha1 de IP, `Ingresar.php:219`) y el limitador `ingest` (`AppServiceProvider.php:149`).
- Otros repos y el scaffold.
- `.githooks/` (incluido el `strix-guard.sha256` modificado de la raíz), las ramas y worktrees ajenos con commits locales sin push (HIGH de control-acceso), y la copia de trabajo de la raíz.

PLAN_LISTO
