# Plan: llave del limitador por cuenta con HMAC (rrhh-graneros)

Objetivo: que la llave de caché del limitador por cuenta del panel no sea `sha1(correo)` sin clave (Ley 21.719, seudonimización).

## Estado del repo
Anotado con los comandos pedidos (2026-10-29):
- `git status -sb`: `## develop...origin/develop [detrás 10]`, ` M .githooks/strix-guard.sha256` (cambio AJENO sin commitear: el pin del escáner), `?? .worktrees/`.
- `branch --show-current`: `develop` (local en `ea6baf5`, desactualizada; `origin/develop` = `43619b9`, `origin/main` = `ae518d3`).
- `worktree list`: raíz (develop); `.worktrees/borrado-masivo-rrhh` (`bugfix/claude-borrado-masivo-rrhh`, 43619b9); `/home/cesar/Dev/muni/.worktrees/cve-servicios/rrhh-graneros` (`bugfix/minimax-servicios-redis-pins`); `/tmp/ai-worktrees/cve-fp-rrhh-graneros` (`bugfix/minimax-frankenphp-1.13.2`).
- `sesion estado`: sin marcador de sesión.
- `remote -v`: `origin git@github-graneros:muni-graneros/rrhh-graneros.git`.
- Troncal de integración real: `origin/develop` (CI `.github/workflows/ci.yml` corre en PR hacia `main`/`develop`).

DECISIÓN: hay cambios ajenos sin commitear en la raíz (`.githooks/strix-guard.sha256`) y otros worktrees activos, así que se trabaja en worktree propio, sin tocar la raíz:

```
git -C /home/cesar/Dev/muni/rrhh-graneros fetch origin
git -C /home/cesar/Dev/muni/rrhh-graneros worktree add /home/cesar/Dev/muni/rrhh-graneros/.worktrees/limitador-hmac -b bugfix/claude-limitador-hmac-2026-10-29 origin/develop
```
Verificar después con `git -C <worktree> branch --show-current` y `git -C <worktree> status -sb` (limpio). Todos los comandos siguientes corren DENTRO del worktree. Este plan se re-sella allí (el estado del arquitecto se indexa por la ruta del repo). No tocar `.githooks/` ni el pin del strix-guard. Commits con `git commit --only -- <rutas>`.

Versiones (composer.json/lock): PHP ^8.4, laravel/framework v13.38.0, filament/filament v5.10.2, spatie/laravel-activitylog 5.1.3, Pest ^4.7, larastan ^3.10, pint ^1.13. CI: `./vendor/bin/pint --test`, `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` (nivel 8, sin baseline, `paths: app`), `php -d memory_limit=1G ./vendor/bin/pest`. phpunit.xml: suites Unit/Feature, `CACHE_STORE=array`, sin `APP_KEY` fijo (el test fija `config(['app.key' => ...])`).

## Diagnóstico
- `app/Filament/Pages/Auth/Ingresar.php:229-232`: `llaveDeCuenta()` devuelve `'acceso-panel:cuenta:'.sha1(strtolower(trim($correo)))`. SHA-1 sin clave sobre un correo de formato `nombre.apellido@…`: reversible por diccionario con acceso a la caché (Redis/tabla `cache`) mientras la llave vive (~60 s, `RateLimiter::hit(..., 60)` en `Ingresar.php:207-208`). Además `strtolower` no normaliza letras no ASCII.
- Único uso productivo: `Ingresar.php:77` (`authenticate()`), que pasa la llave a `puedeSeguirIntentando` (`:179`), `contarIntentoFallido` (`:207`) y `RateLimiter::clear` (`:116`). Todo recibe la llave ya armada, así que cambiar `llaveDeCuenta()` basta.
- Tests que usan la llave: `tests/Feature/IntentosDeAccesoAlPanelTest.php:65,78,86-91,129,141` (todos vía `Ingresar::llaveDeCuenta()`, no dependen de la forma de la llave: seguirán en verde). `:159` arma la llave de FÁBRICA del paquete (`livewire-rate-limiter:`+sha1 de clase|método|IP, sin correo): no se toca.
- Otros `RateLimiter::for` / limitadores con correo en `app/Providers`: NINGUNO. `grep -rn "RateLimiter::for\|sha1(\|md5(" app bootstrap routes config`: solo `Ingresar.php:219` (sha1 de la IP, origen; fuera de alcance, ver abajo), `Ingresar.php:231`, `Geocoder.php` (md5 de direcciones, no correos) y `AvatarLocalProvider.php:52` (md5 de nombre para un color). `routes/web.php:13` solo menciona el `throttle` antiguo en un comentario.
- Correo en claro en `activity_log`: NO. `app/Listeners/` no existe, no hay listener de `Illuminate\Auth\Events\Failed` ni `credentials['email']` en `app/`, `bootstrap/` ni `routes/`. La bitácora se alimenta solo de `LogsActivity` en modelos (Area, Funcionario, CalidadContractual, TipoPermiso, Tope, Solicitud, EventoCalendarioResource/FuncionarioResource/SolicitudResource). No hay `app/Support/Seguridad/`. Por tanto NO hay tarea de listener ni de migración de datos.
- Helper `App\Support\Seguridad\HuellaDeCuenta`: no existe; hay que crearlo (el repo es una app, no un paquete).

## Tarea 1 — Helper `HuellaDeCuenta` (solo `paraLimitador` + `paraRegistro`)
Archivos: `app/Support/Seguridad/HuellaDeCuenta.php` (nuevo), `tests/Feature/HuellaDeCuentaTest.php` (nuevo).

Test primero (rojo: la clase no existe). Contenido completo de `tests/Feature/HuellaDeCuentaTest.php` (literal del scaffold, commit f2a4537):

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

Verificar ROJO: `./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php` falla con `Class "App\Support\Seguridad\HuellaDeCuenta" not found`.

Implementación (literal del scaffold; copiar el archivo: `git -C /home/cesar/Dev/muni/scaffold-laravel-filament-pwa show f2a4537:app/Support/Seguridad/HuellaDeCuenta.php > app/Support/Seguridad/HuellaDeCuenta.php`, creando el directorio). Contenido crítico:

```php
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
Con `declare(strict_types=1);`, namespace `App\Support\Seguridad` y el docblock del scaffold (seudonimización, no anonimización; rotar APP_KEY corta la correlación; `APP_PREVIOUS_KEYS` no sirve para huellas). `paraRegistro` queda sin uso productivo en este repo (no hay listener): se conserva por paridad con el scaffold y para que el día que se registre un correo haya una sola normalización; si PHPStan lo marca no es error (método público estático).

Verificar VERDE: `./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php` -> 10 tests (8 `it`, uno con dataset de 3), 0 fallos.
Commit: `git commit --only -- app/Support/Seguridad/HuellaDeCuenta.php tests/Feature/HuellaDeCuentaTest.php -m "Huella con clave de la cuenta: normalización única para el limitador"`.
Criterios: salida 64 hex; mismo correo normalizado -> misma huella; otra APP_KEY -> otra huella; sin dependencias nuevas.

## Tarea 2 — `llaveDeCuenta()` usa `paraLimitador()`
Archivos: `app/Filament/Pages/Auth/Ingresar.php` (import + línea 231 + docblock 222-228), `tests/Feature/LlaveDeCuentaDelLimitadorTest.php` (nuevo).

Test primero, ROJO contra el código actual (la llave actual es `acceso-panel:cuenta:`+sha1). Contenido completo (literal del scaffold, commit 8ebdd9d):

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
Rojo esperado (con la Tarea 1 ya hecha): fallan los 3 (el primero por `toBe`, el segundo por `strtolower`, el tercero porque la llave no depende de la clave).

Cambio en `Ingresar.php`:
1. Añadir `use App\Support\Seguridad\HuellaDeCuenta;` en orden alfabético antes de `use DanHarrin\...` (línea 5; Pint ordena imports).
2. Reemplazar el cuerpo de `llaveDeCuenta()`:
```php
    public static function llaveDeCuenta(string $correo): string
    {
        return 'acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador($correo);
    }
```
3. Actualizar su docblock: la normalización y la clave viven en `HuellaDeCuenta`; con clave y no SHA-1 del correo para que un volcado de la caché no se revierta por diccionario (texto del scaffold, commit 8ebdd9d). NO tocar `llaveDelOrigen()` (IP, ver Fuera de alcance).

Verificar: 
```
./vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/HuellaDeCuentaTest.php 2>&1 | tee -a .superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt
```
Esperado: todo verde (los tests existentes usan `Ingresar::llaveDeCuenta()` y no dependen de la forma). Confirmar que el test detecta el bug: revertir temporalmente el cuerpo a `sha1(strtolower(trim($correo)))` y ver los 3 rojos; restaurar.
Commit: `git commit --only -- app/Filament/Pages/Auth/Ingresar.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php -m "La llave del limitador por cuenta lleva clave, no SHA-1 del correo"`.

## Tarea 3 — Verificación completa
Todo con `2>&1 | tee -a .superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt`:
- `./vendor/bin/pint --test` -> sin diferencias (si las hay, `./vendor/bin/pint <archivos>` y amend en el commit de la tarea correspondiente o commit de formato).
- `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` -> `[OK] No errors` (nivel 8, sin baseline).
- `php -d memory_limit=1G ./vendor/bin/pest` -> suite completa verde (necesita MariaDB `sistema_test`; si no hay BD local, reportarlo con la causa, correr al menos los tres archivos de la Tarea 2 y dejarlo dicho).
- `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` sobre el diff; salida 1 = hallazgo alto, se corrige.
- Confirmar `grep -rn "sha1(strtolower" app` sin resultados y `git diff origin/develop --stat` solo con los 4 archivos de las tareas 1-2.

## Nota de despliegue (documentar en el mensaje del PR)
Cambiar la llave reinicia los contadores en curso: los de la llave antigua expiran solos en <= 60 s, y durante ese lapso un atacante activo recupera su cupo de 5 intentos por cuenta. Efecto transitorio y aceptable; sin migración ni acción manual. Rotar `APP_KEY` en el futuro produce el mismo reinicio (inocuo). El sistema usa APP_KEY como clave del HMAC: la huella es seudonimización, no anonimización.

## Fuera de alcance
- Publicar (push, PR, merge) y desplegar; ejecutar migraciones en producción (no hay migraciones en este plan).
- `Ingresar::llaveDelOrigen()` (`sha1(ip)`, línea 219): la IP también es dato personal, pero está fuera de este brief; anotarla como hallazgo para otra rama.
- Listener/`activity_log` con el correo: no aplica, el repo no lo guarda.
- Otros repos, el scaffold, `.githooks/` y el pin del strix-guard (el cambio sin commitear de la raíz es ajeno).
- Cambios de `composer.json`/dependencias.

PLAN_LISTO
