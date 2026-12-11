# Plan: llave del limitador con HMAC en licencias-graneros (Ley 21.719)

Slug: `limitador-hmac-2026-10-29`. Rama: `bugfix/claude-limitador-hmac-2026-10-29`. Worktree: `/home/cesar/Dev/muni/licencias-graneros/.worktrees/limitador-hmac`.

## Estado del repo (anotado el 2026-10-29)

- `git status -sb`: `## develop...origin/develop [detrás 18]`, ` M .githooks/strix-guard.sha256` (cambio ajeno sin commitear), `?? .worktrees/`.
- Rama actual del checkout raíz: `develop`.
- `git worktree list`: raíz (`047f07f [develop]`), `/home/cesar/Dev/muni/.worktrees/cve-servicios/licencias-graneros` (`bugfix/minimax-servicios-redis-pins`), `.worktrees/host-reset-licencias` (`bugfix/claude-host-reset-licencias`), `/tmp/ai-worktrees/cveb-licencias-graneros` (`bugfix/minimax-cve-runtimes-2026-10-24`).
- `sesion estado`: sin marcador de sesión.
- `remote -v`: `origin git@github-graneros:muni-graneros/licencias-graneros.git`.
- Troncal de integración real: `origin/develop` (el CI corre en push y PR a `main` y `develop`; tras `git fetch`, `origin/develop` = `b2089e6`, merge del PR #123). El checkout raíz está 18 commits atrás: NO se parte de él.
- Hay cambios ajenos sin commitear en la raíz (`.githooks/strix-guard.sha256`) y la raíz está atrás de origin, así que se trabaja SOLO en un worktree propio y no se toca la raíz (no `git add`, `reset`, `checkout`, `stash` allí).

Preparación (antes de la Tarea 1):

```bash
R=/home/cesar/Dev/muni/licencias-graneros
git -C $R fetch origin
git -C $R worktree add -b bugfix/claude-limitador-hmac-2026-10-29 $R/.worktrees/limitador-hmac origin/develop
cd $R/.worktrees/limitador-hmac
git branch --show-current            # debe imprimir bugfix/claude-limitador-hmac-2026-10-29
git log --oneline -1                 # debe ser b2089e6 (o más nuevo si origin avanzó)
composer install --no-interaction --prefer-dist --no-progress
cp .env.example .env && php artisan key:generate
```

Si `worktree add` falla, verificar que existe el directorio y la rama antes de seguir (`git worktree list`); un `git -C` en un directorio sin worktree cae en el checkout principal. Todos los comandos siguientes corren DENTRO del worktree. Commits siempre con `git commit --only -- <rutas>` (en archivos nuevos hacer antes `git add <ruta>`).

Versiones (composer.json): `laravel/framework ^13.0`, `filament/filament ^5.10`, `spatie/laravel-activitylog ^4.12`, `pestphp/pest ^4.7`, `larastan/larastan ^3.0`, `laravel/pint ^1.13`. PHPStan nivel 8 sobre `app`. CI (`.github/workflows/ci.yml`): `./vendor/bin/pint --test`, `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress`, `php -d memory_limit=1G ./vendor/bin/pest`. `phpunit.xml` fija `CACHE_STORE=array` y NO fija `APP_KEY` (la toma de `.env`, por eso el paso `key:generate` arriba; los tests nuevos fijan `config(['app.key' => …])` ellos mismos).

## Diagnóstico

La llave del tope por cuenta se arma con SHA-1 del correo sin clave. Quien lea la caché (Redis o tabla `cache`) durante la ventana de ~60 s recupera el correo por diccionario (formato `nombre.apellido@…`). Es dato personal en claro de facto (Ley 21.719: seudonimizar con clave).

Sitios verificados contra `origin/develop`:

1. `app/Filament/Pages/Auth/Ingresar.php:231` — `return 'acceso-panel:cuenta:'.sha1(strtolower(trim($correo)));` en `Ingresar::llaveDeCuenta()`. Usada en `Ingresar.php:77`. Además `strtolower` no normaliza letras no ASCII (`Ñ`).
2. `app/Providers/AppServiceProvider.php:233-236` — limitador `auth` (login, registro, recuperación, enlace mágico):
   `$correo = mb_strtolower(trim((string) $request->input('email')));` y `->by('cuenta:'.sha1($correo))`. Dos defectos: SHA-1 sin clave, y `(string) $request->input('email')` revienta con `email[]=x` (array a string: aviso de PHP que Laravel eleva a excepción, 500) — se endurece con `is_string`.
3. Tests que dependen de la forma de la llave: `tests/Feature/RateLimitAuthTest.php:63` (`->toBe('cuenta:'.sha1('alguien@ejemplo.cl'))`, hay que actualizarlo). `tests/Feature/IntentosDeAccesoAlPanelTest.php` usa `Ingresar::llaveDeCuenta()` (líneas 65, 78, 86-91, 129, 141) y sigue válido; las líneas 14 y 145-159 mencionan el `sha1(componente|método|IP)` del paquete de rate limiting de Livewire, que es otra cosa y no se toca.
4. Otros `sha1(` en `app/` (`OcrService.php:83`, `ImagenForenseService.php:37`) son huellas de binarios de imagen, no de correo: fuera de alcance. `Ingresar.php:219` (`llaveDelOrigen`, SHA-1 de la IP) es reversible por enumeración de IPv4 y también es dato personal: se anota como seguimiento, fuera de este plan.

¿Guarda el correo en claro en `activity_log`? NO. `grep` de `credentials['email']`, `Failed`, `ingreso fallido` y `'cuenta'` en `app/Listeners/`, `app/` y `config/` en `origin/develop` no encuentra nada; `app/Listeners/` solo tiene `MarcarInstanteDeIngreso.php` y `ReportarAccesoAlMaestro.php`. `ReportarAccesoAlMaestro.php:48` envía `email` al maestro de personas por HTTP (servicio interno; no es registro ni caché) y no es objeto de este plan. No existe `RegistrarAcceso`. Por lo tanto NO hay tarea de listener ni de migración de datos. El repo es una app (no paquete); `app/Support/Seguridad/` no existe todavía (hay que crear el helper).

Efecto al desplegar: cambiar la llave reinicia los contadores de intentos en curso (expiran en ≤ 60 s por `RateLimiter::hit(..., 60)` y `perMinute`). Nadie queda bloqueado más tiempo; un atacante a mitad de ráfaga recupera como máximo un cupo de 5 intentos. No requiere migración ni limpieza de caché. Rotar `APP_KEY` tiene el mismo efecto inocuo.

## Tarea 1: helper `HuellaDeCuenta`

Archivos: crear `app/Support/Seguridad/HuellaDeCuenta.php` y `tests/Feature/HuellaDeCuentaTest.php`.

Escribir PRIMERO el test (rojo: la clase no existe):

```php
<?php

declare(strict_types=1);

use App\Support\Seguridad\HuellaDeCuenta;

/**
 * Una sola forma de reducir un correo a una huella: la usan el registro de
 * accesos y el limitador de intentos, y si cada uno normalizara a su manera
 * «Ana@» y «ana@» serían dos cuentas.
 */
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
    // strtolower no toca la «Ñ»; mb_strtolower sí.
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

Rojo: `php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php` falla con `Class "App\Support\Seguridad\HuellaDeCuenta" not found`.

Implementación (literal del scaffold, commit `f2a4537`):

```php
<?php

declare(strict_types=1);

namespace App\Support\Seguridad;

/**
 * La huella de una cuenta (su correo), para no guardar ni dejar en la caché el
 * correo mismo (Ley 21.719: guardar dato personal solo si hace falta).
 *
 * - `paraRegistro`: HMAC-SHA256 del correo normalizado con `config('app.key')`.
 *   Es lo que va en `activity_log.properties.cuenta_hash` y permite contar
 *   intentos contra la misma cuenta sin leer el correo.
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

Nota: `paraRegistro` se incluye por paridad con el scaffold y para la siguiente propagación; en este repo hoy nadie lo llama salvo su test.

Verificación: `php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php 2>&1 | tee -a .superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt` → 8 tests pasan (el dataset `with([null,'','   '])` cuenta 3 casos: salida `Tests: 10 passed`). Luego `./vendor/bin/pint --test` y `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` sin errores.
Commit: `git add app/Support/Seguridad/HuellaDeCuenta.php tests/Feature/HuellaDeCuentaTest.php && git commit --only -m "Huella con clave de la cuenta: normalización única para el limitador" -- app/Support/Seguridad/HuellaDeCuenta.php tests/Feature/HuellaDeCuentaTest.php`.

## Tarea 2: `Ingresar::llaveDeCuenta()` usa `paraLimitador()`

Archivos: `app/Filament/Pages/Auth/Ingresar.php` (import y línea 231 y docblock 222-228), crear `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`.

Test primero (rojo antes del cambio: la llave actual es `sha1(...)`, no coincide con `paraLimitador` y no cambia con otra APP_KEY):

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

Cambio (literal del scaffold, commit `8ebdd9d`):

```php
use App\Support\Seguridad\HuellaDeCuenta;   // antes de DanHarrin\...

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
    public static function llaveDeCuenta(string $correo): string
    {
        return 'acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador($correo);
    }
```

No tocar `llaveDelOrigen()` ni el resto de la clase.

Verificación: `php -d memory_limit=1G ./vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php 2>&1 | tee -a …/verificacion.txt` → todo verde (los tests existentes de `IntentosDeAccesoAlPanelTest` siguen pasando porque usan `Ingresar::llaveDeCuenta()`). Confirmar el rojo: con `git stash` NO (compartido); en su lugar, antes de editar `Ingresar.php`, correr el test nuevo y ver 2 fallos (1.º y 3.º). Pint y PHPStan limpios.
Commit: `git add tests/Feature/LlaveDeCuentaDelLimitadorTest.php && git commit --only -m "La llave del limitador del panel lleva clave, no SHA-1 del correo" -- app/Filament/Pages/Auth/Ingresar.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php`.

## Tarea 3: limitador `auth` de `AppServiceProvider` con `paraLimitador()` e `is_string`

Archivos: `app/Providers/AppServiceProvider.php` (import junto a `use App\Support\ArranqueDeProduccion;` y líneas 233-236), `tests/Feature/RateLimitAuthTest.php` (línea 63 + dos tests nuevos al final).

Tests primero. En `RateLimitAuthTest.php` cambiar la aserción de la línea 63 por:

```php
        ->and($porCuenta->key)->toBe('cuenta:'.\App\Support\Seguridad\HuellaDeCuenta::paraLimitador('alguien@ejemplo.cl'));
```

(preferible importar `use App\Support\Seguridad\HuellaDeCuenta;` arriba y escribir `HuellaDeCuenta::paraLimitador(...)`). Añadir al final del archivo:

```php
it('la llave por cuenta del limitador auth no contiene el SHA-1 del correo y depende de APP_KEY', function (): void {
    $this->app['env'] = 'local';

    config(['app.key' => 'clave-uno']);
    $uno = limiteAuthPara('181.42.197.77', ['email' => 'Victima@Ejemplo.test'])[1]->key;

    config(['app.key' => 'clave-dos']);
    $dos = limiteAuthPara('181.42.197.77', ['email' => 'victima@ejemplo.test'])[1]->key;

    expect($uno)->not->toContain(sha1('victima@ejemplo.test'))
        ->and($uno)->toStartWith('cuenta:')
        ->and($dos)->not->toBe($uno);
});

it('un correo que no es texto no revienta el limitador y solo cuenta por IP', function (): void {
    $this->app['env'] = 'local';

    $limites = limiteAuthPara('181.42.197.77', ['email' => ['no', 'es', 'texto']]);

    expect($limites)->toBeArray()->toHaveCount(1)
        ->and($limites[0]->key)->toBe('origen:181.42.197.77');
});
```

Rojo antes del cambio: el 1.º falla (la llave contiene el SHA-1 / no cambia con APP_KEY), el 2.º falla (conversión de array a string) y la aserción actualizada de la línea 63 falla.

Cambio en `AppServiceProvider.php` (reemplaza `$correo = mb_strtolower(trim((string) $request->input('email')));` y el `if`):

```php
            $limites = [Limit::perMinute(30)->by('origen:'.$request->ip())];

            // `is_string`: `email[]=x` llega como array y `(string)` reventaría
            // con 500. La normalización y la clave viven en HuellaDeCuenta; la
            // llave no lleva el correo ni su SHA-1 (Ley 21.719).
            $entrada = $request->input('email');
            $correo = is_string($entrada) ? trim($entrada) : '';
            if ($correo !== '') {
                $limites[] = Limit::perMinute(5)->by('cuenta:'.HuellaDeCuenta::paraLimitador($correo));
            }

            return $limites;
```

y `use App\Support\Seguridad\HuellaDeCuenta;` justo después de `use App\Support\ArranqueDeProduccion;`. Actualizar el comentario de la línea 222-224 solo si menciona SHA-1 (no lo hace; dejarlo).

Verificación (suite acotada, luego completa):
`php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RateLimitAuthTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/HuellaDeCuentaTest.php 2>&1 | tee -a …/verificacion.txt` → todo verde, 0 fallos. Después `php -d memory_limit=1G ./vendor/bin/pest 2>&1 | tee -a …/verificacion.txt` → sin fallos nuevos respecto de `origin/develop` (si algo ajeno ya falla en develop, anotarlo con evidencia en el informe, no arreglarlo acá). `./vendor/bin/pint --test` y `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` → `[OK] No errors`. Además `grep -rn "sha1(" app/Providers app/Filament/Pages/Auth` solo debe devolver `Ingresar.php` `llaveDelOrigen` (IP).
Commit: `git commit --only -m "El limitador auth usa la huella con clave del correo y tolera correos no texto" -- app/Providers/AppServiceProvider.php tests/Feature/RateLimitAuthTest.php`.

## Criterios de aceptación globales

- Ninguna llave de limitador en `app/` contiene `sha1` del correo ni el correo.
- Misma cuenta con mayúsculas/espacios/`Ñ` ⇒ misma llave; otra `APP_KEY` ⇒ otra llave.
- `email[]=…` en rutas con el limitador `auth` no devuelve 500.
- Pest completo, Pint y PHPStan nivel 8 en verde, con la salida en `.superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt`.
- Tres commits locales en la rama, `git status` del worktree limpio, raíz intacta (el `.githooks/strix-guard.sha256` modificado sigue como estaba).
- Documentar en el informe de cierre: al desplegar se reinician los contadores en curso (≤ 60 s), sin migración.

## Fuera de alcance

- Publicar (push, PR, merge) y desplegar; el escáner `strix-guard` puede bloquear el push por pin desactualizado: no usar `--no-verify`, se resuelve aparte.
- Ejecutar migraciones en producción (no hay ninguna) o limpiar la caché.
- `.githooks/` (incluido el `strix-guard.sha256` modificado en la raíz, que es trabajo ajeno).
- `Ingresar::llaveDelOrigen()` (SHA-1 de la IP, también reversible por enumeración): se recomienda como siguiente tarea.
- `activity_log` y listeners: este repo no guarda el correo en claro, no hay nada que migrar.
- `Ingresar.php:77` `(string) ($this->data['email'] ?? '')` ante un array: observación, no se toca aquí.
- Otros repos y el scaffold.

PLAN_LISTO
