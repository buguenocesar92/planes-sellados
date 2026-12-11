# Plan: llave del limitador por cuenta con HMAC (Ley 21.719) - feria-graneros

## Estado del repo (anotado 2026-10-29)

- `git status -sb`: `## develop...origin/develop [detras 8]`, arbol limpio.
- Rama actual: `develop`. Remoto: `git@github-graneros:muni-graneros/feria-graneros.git`.
- `sesion estado`: "Sin marcador de sesion". Sin cambios ajenos sin commitear en la raiz.
- Worktrees: raiz (`develop`, 67e42d6), `/home/cesar/Dev/muni/.worktrees/cve-servicios/feria-graneros`
  (`bugfix/minimax-servicios-redis-pins`), `/tmp/ai-worktrees/cve-fp-feria-graneros`
  (`bugfix/minimax-frankenphp-1.13.2`). Ninguno toca la raiz.
- Troncal de integracion: `origin/develop` (el CI de `.github/workflows/ci.yml` corre en push/PR a `main` y `develop`;
  el PR #109 se integro en `develop`, `origin/develop` = 2a1fbb2). El `develop` local esta 8 commits atras: NO se usa de base.
- Stack (`composer.json`): PHP ^8.4, `laravel/framework ^13.0`, `filament/filament ^5.10`,
  `spatie/laravel-activitylog ^4.12`, `pestphp/pest ^4.7`, `larastan/larastan ^3.0` (PHPStan nivel 8, `phpstan.neon:5`),
  `laravel/pint ^1.13`.
- CI real (`ci.yml`): `./vendor/bin/pint --test` (l.148), `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` (l.151),
  `php artisan test --env=testing` (l.206). `phpunit.xml` usa `CACHE_STORE=array` y NO define `APP_KEY`: los tests nuevos
  fijan `config(['app.key' => ...])` ellos mismos.

### Paso 0 (antes de la Tarea 1)

Como no hay marcador ajeno ni cambios sin commitear, se trabaja en la raiz con rama nueva desde la troncal. Si al empezar
`git status -sb` ya no esta limpio, o `sesion estado` muestra marcador de otra sesion, o la rama actual dejo de ser `develop`,
ENTONCES usar worktree propio en lugar de la raiz:
`git worktree add .worktrees/limitador-hmac -b bugfix/claude-limitador-hmac-2026-10-29 origin/develop` (y trabajar solo ahi;
verificar que el directorio existe y `git -C .worktrees/limitador-hmac branch --show-current` da la rama).

```bash
cd /home/cesar/Dev/muni/feria-graneros
git status -sb && bash /home/cesar/Dev/scripts/sesion estado .
git fetch origin develop
git switch -c bugfix/claude-limitador-hmac-2026-10-29 origin/develop
bash /home/cesar/Dev/scripts/sesion tomar . "limitador por cuenta con HMAC (Ley 21.719)"
```

(`git switch -c ... origin/develop` no toca el `develop` local ni sus 8 commits de atraso.) Commits siempre con
`git commit --only -- <rutas>`. Al terminar: `sesion soltar .`.

## Diagnostico

- `app/Filament/Pages/Auth/Ingresar.php:229-232`: `llaveDeCuenta()` devuelve
  `'acceso-panel:cuenta:'.sha1(strtolower(trim($correo)))`. SHA-1 sin clave sobre un correo municipal
  (`nombre.apellido@...`): con acceso a la cache (Redis o tabla `cache`, ~60 s por `RateLimiter::hit($llave, 60)`,
  `Ingresar.php:207`) el correo se recupera por diccionario. Ademas `strtolower` no normaliza letras no ASCII
  (`NUNEZ` con enie), distinto de `mb_strtolower`.
- Usos de la llave: `Ingresar.php:77` (`$llaveCuenta`), `:116` (`RateLimiter::clear`), `:207` (`hit`); tope en `:179-184`.
- Misma clase, `Ingresar.php:219`: `llaveDeOrigen` = `'acceso-panel:origen:'.sha1(IP)`. Es una IP, no el correo: FUERA de
  alcance de este plan (se anota como deuda; si se quiere seudonimizar la IP es otra tarea).
- Otros `RateLimiter::for(` en `app/Providers`: SOLO `AppServiceProvider.php:173` (`'auth'`, por `$request->ip()`, sin correo).
  No hay mas limitadores con el correo. Las llaves MFA usan el id de usuario (`app/Actions/Mfa/VerificarSegundoFactorAction.php:41-42`,
  `ConfirmarEnrolamientoMfaAction.php:36-37`, `app/Support/RescateDelSegundoFactor.php:198-200`): no contienen el correo.
  La llave del paquete livewire-rate-limiting es `sha1(clase|metodo|IP)` (ver `tests/Feature/IntentosDeAccesoAlPanelTest.php:158`): sin correo.
- Tests que usan la llave: `tests/Feature/IntentosDeAccesoAlPanelTest.php:66,79,87-92,128,140` (todos via
  `Ingresar::llaveDeCuenta(...)`, nunca el literal): no se rompen con el cambio.
- El repo NO guarda el correo en claro en `activity_log`: `grep -rn "credentials\['email'\]\|ingreso fallido\|Events.Failed" app`
  no da nada; `app/Listeners/` solo tiene `MarcarInstanteDeIngreso` y `ReportarAccesoAlMaestro` (este ultimo envia el correo
  al maestro de personas por diseno, `ReportarAccesoAlMaestro.php:18-48`; no es log, no se toca). El unico `activity(` es
  `app/Console/Commands/CodigoDeRescate.php:85` (no registra el correo). => NO hay tarea de listener ni de migracion de datos.
- El helper `App\Support\Seguridad\HuellaDeCuenta` NO existe (`app/Support/` es plano, sin subcarpeta `Seguridad`).

## Tarea 1 - Helper `HuellaDeCuenta` (solo lo que el repo usa)

Esto es una app, no un paquete: el helper va en `App\Support\Seguridad`. Como no hay `RegistrarAcceso`, se incluyen ambos
metodos igual que en el scaffold (`paraRegistro` queda disponible, cubierto por test) para que la normalizacion sea unica y
el helper sea identico al del scaffold (facilita futuras propagaciones).

### Test primero (rojo: la clase no existe)

Crear `tests/Feature/HuellaDeCuentaTest.php` con este contenido exacto:

```php
<?php

declare(strict_types=1);

use App\Support\Seguridad\HuellaDeCuenta;

/**
 * Una sola forma de reducir un correo a una huella: si cada uno normalizara a su
 * manera «Ana@» y «ana@» serian dos cuentas.
 */
beforeEach(function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);
});

it('normaliza mayusculas y espacios antes de calcular la huella', function () {
    expect(HuellaDeCuenta::paraRegistro('  Quien@Ejemplo.cl '))
        ->toBe(HuellaDeCuenta::paraRegistro('quien@ejemplo.cl'));
});

it('la huella del registro es el HMAC-SHA256 del correo normalizado con la clave de la aplicacion', function () {
    expect(HuellaDeCuenta::paraRegistro('Quien@Ejemplo.cl'))
        ->toBe(hash_hmac('sha256', 'quien@ejemplo.cl', 'clave-de-prueba-no-productiva'));
});

it('normaliza tambien letras no ASCII', function () {
    // strtolower no toca la «Ñ»; mb_strtolower si.
    expect(HuellaDeCuenta::paraRegistro('NUÑEZ@Ejemplo.cl'))
        ->toBe(HuellaDeCuenta::paraRegistro('nuñez@ejemplo.cl'));
});

it('cuentas distintas dan huellas distintas', function () {
    expect(HuellaDeCuenta::paraRegistro('una@ejemplo.cl'))
        ->not->toBe(HuellaDeCuenta::paraRegistro('otra@ejemplo.cl'));
});

it('cambiar la clave de la aplicacion cambia la huella', function () {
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

it('la llave del limitador depende de la clave de la aplicacion', function () {
    $antes = HuellaDeCuenta::paraLimitador('una@ejemplo.cl');
    config(['app.key' => 'otra-clave-de-prueba']);

    expect(HuellaDeCuenta::paraLimitador('una@ejemplo.cl'))->not->toBe($antes);
});
```

Rojo: `./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php` falla con `Class "App\Support\Seguridad\HuellaDeCuenta" not found`.

### Implementacion minima

Crear `app/Support/Seguridad/HuellaDeCuenta.php` (literal del scaffold, commit f2a4537):

```php
<?php

declare(strict_types=1);

namespace App\Support\Seguridad;

/**
 * La huella de una cuenta (su correo), para no guardar ni dejar en la cache el
 * correo mismo (Ley 21.719: guardar dato personal solo si hace falta).
 *
 * - `paraRegistro`: HMAC-SHA256 del correo normalizado con `config('app.key')`.
 *   Sirve para contar intentos contra la misma cuenta sin leer el correo.
 * - `paraLimitador`: la misma construccion con otro dominio ('limitador|'), para
 *   que la llave de la cache no sirva de pista en un registro ni al reves.
 *
 * Es SEUDONIMIZACION, no anonimizacion: quien tenga APP_KEY puede calcular la
 * huella de un correo conocido y reconocerla. Siguen siendo datos personales.
 * Rotar APP_KEY corta la correlacion (APP_PREVIOUS_KEYS solo sirve para
 * descifrar, no para estas huellas).
 *
 * La normalizacion es una sola, aqui: minusculas multibyte y sin espacios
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

### Verificacion

```bash
./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php 2>&1 | tee -a .superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt
```
Salida esperada: 9 tests pasados (6 `it` normales + 3 casos del dataset), 0 fallos.

Commit: `git add app/Support/Seguridad/HuellaDeCuenta.php tests/Feature/HuellaDeCuentaTest.php && git commit --only -- app/Support/Seguridad/HuellaDeCuenta.php tests/Feature/HuellaDeCuentaTest.php -m "Huella con clave de la cuenta: normalizacion unica para el limitador (Ley 21.719)"`
(sin atribucion a IA ni Co-Authored-By; autor unico Cesar; mensaje en espanol).

Criterios: test verde; el archivo es identico al del scaffold salvo ortografia de comentarios.

## Tarea 2 - Usar `paraLimitador()` en la llave por cuenta

### Test primero (rojo antes del cambio)

Crear `tests/Feature/LlaveDeCuentaDelLimitadorTest.php` con este contenido exacto:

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

it('mayusculas, espacios y letras no ASCII dan la misma llave', function () {
    expect(Ingresar::llaveDeCuenta('  NUÑEZ@Ejemplo.cl '))
        ->toBe(Ingresar::llaveDeCuenta('nuñez@ejemplo.cl'));
});

it('otra clave de aplicacion da otra llave: un volcado de la cache no se revierte por diccionario', function () {
    config(['app.key' => 'clave-uno']);
    $uno = Ingresar::llaveDeCuenta('a@ejemplo.cl');
    config(['app.key' => 'clave-dos']);

    expect(Ingresar::llaveDeCuenta('a@ejemplo.cl'))->not->toBe($uno);
});
```

Rojo (con la Tarea 1 hecha y `Ingresar.php` sin tocar): `./vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php`
-> los 3 tests FALLAN (el primero porque la llave contiene `sha1(correo)`; el segundo por `strtolower` vs `mb_strtolower` en
la enie; el tercero porque la llave no depende de la clave). Confirmar el rojo ANTES de editar `Ingresar.php`.

### Cambio

`app/Filament/Pages/Auth/Ingresar.php`:

1. Agregar import (orden alfabetico, antes de `use DanHarrin\...` en la linea 5): `use App\Support\Seguridad\HuellaDeCuenta;`
2. Reemplazar el docblock y cuerpo de `llaveDeCuenta` (lineas ~222-232) por:

```php
    /**
     * La llave del tope por cuenta.
     *
     * Sin la IP a proposito: es lo que hace que el cupo sea de verdad por cuenta
     * y no por (cuenta, direccion). La normalizacion del correo y la clave viven
     * en HuellaDeCuenta, el unico lugar donde se reduce un correo a una huella,
     * o «Ana@…» y «ana@…» serian dos cupos distintos para la misma persona. Con
     * clave, y no un SHA-1 del correo, para que un volcado de la cache no se
     * revierta por diccionario.
     */
    public static function llaveDeCuenta(string $correo): string
    {
        return 'acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador($correo);
    }
```

No tocar `llaveDeOrigen` (IP) ni nada mas.

### Verificacion

```bash
./vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/HuellaDeCuentaTest.php 2>&1 | tee -a .superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt
```
Salida esperada: todo verde; los tests existentes de `IntentosDeAccesoAlPanelTest` siguen pasando (usan `Ingresar::llaveDeCuenta`,
no el literal). Si `IntentosDeAccesoAlPanelTest` necesita BD/Redis y falla por entorno (no por el cambio), anotarlo con la
causa en `verificacion.txt` y correr `php artisan test --env=testing --filter=IntentosDeAcceso` como el CI.

Commit: `git commit --only -- app/Filament/Pages/Auth/Ingresar.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php -m "La llave del limitador por cuenta lleva clave, no SHA-1 del correo (Ley 21.719)"`

Criterios: llave = `acceso-panel:cuenta:` + 64 hex; sin `sha1(` del correo en `Ingresar.php` (el `sha1` restante es solo de la IP en `llaveDeOrigen`);
revertir el cambio de `Ingresar.php` hace fallar `LlaveDeCuentaDelLimitadorTest` (comprobarlo una vez revirtiendo a mano la linea del `return`, sin commitear, y volviendola a poner; nunca `git stash`).

## Tarea 3 - Verificacion final

```bash
{
  ./vendor/bin/pint --test
  ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
  php artisan test --env=testing
  git diff --stat origin/develop...HEAD
} 2>&1 | tee -a .superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt
```
- Pint: sin diferencias (si las hay, `./vendor/bin/pint app/Support/Seguridad app/Filament/Pages/Auth/Ingresar.php tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php` y commit `--only`).
- PHPStan nivel 8 (`phpstan.neon`): `[OK] No errors`. El helper esta tipado (`?string`, `string`) y `config('app.key')` se castea a `(string)`.
- Suite completa en verde (o fallos preexistentes demostrados identicos en `origin/develop`, anotados con evidencia).
- `git diff --stat origin/develop...HEAD`: exactamente estos 4 archivos: `app/Support/Seguridad/HuellaDeCuenta.php`, `app/Filament/Pages/Auth/Ingresar.php`,
  `tests/Feature/HuellaDeCuentaTest.php`, `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`. Ningun otro.
- Escaneres estaticos del flujo: `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` (salida 1 = hallazgo alto, se corrige).

## Nota de despliegue (documentar en el mensaje del PR)

Cambiar la llave **reinicia los contadores de intentos en curso**: las llaves viejas (`acceso-panel:cuenta:<sha1>`) quedan
huerfanas y expiran solas en <= 60 s (`RateLimiter::hit(..., 60)`); durante ese minuto una cuenta atacada recupera su cupo
completo. Es aceptable y no requiere migracion ni limpieza de cache. Rotar `APP_KEY` en el futuro tambien reinicia los contadores.

## Fuera de alcance

- Publicar (push, PR, merge) y desplegar; ejecutar migraciones en produccion (este plan no tiene migraciones).
- Seudonimizar la IP de `llaveDeOrigen` (`Ingresar.php:219`) y cualquier otro limitador por IP.
- `ReportarAccesoAlMaestro` (envia el correo al maestro de personas por diseno).
- Otros repos y el scaffold; `.githooks/`; `.github/workflows/`; `composer.json`/`composer.lock`.
- Listener de `Failed` / `cuenta_hash` en `activity_log`: este repo no lo tiene, no se introduce.

PLAN_LISTO
