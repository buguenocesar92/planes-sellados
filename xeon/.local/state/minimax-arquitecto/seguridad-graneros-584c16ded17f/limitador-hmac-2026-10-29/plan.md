# Plan: llave del limitador por cuenta con HMAC (Ley 21.719) en seguridad-graneros

## Estado del repo (anotado 2026-10-29)
- `git status -sb` (raíz): `## develop...origin/develop [detrás 52]`, ` M .githooks/strix-guard.sha256` (cambio AJENO, no tocar), `?? .worktrees/`.
- Rama actual de la raíz: `develop` (HEAD c30724ff; `origin/develop` = a69cb081 tras fetch).
- `sesion estado`: "Sin marcador de sesión". Aun así hay cambio ajeno sin commitear y MUCHOS worktrees. Worktrees relevantes (NO tocar ninguno):
  `/home/cesar/Dev/muni/seguridad-graneros-mfa` [bugfix/minimax-cve-2026-10-27], `.worktrees/e2e-respuestas-estable`, `.worktrees/redis-clave-seg`, `.worktrees/redis-clave-seguridad`, `/home/cesar/Dev/muni/.worktrees/continuacion-20261027-mfa-cve`, `/home/cesar/Dev/muni/.worktrees/strix-20261024/seguridad-graneros`, varios en `/tmp/ai-worktrees/*`.
- remote: `origin git@github-graneros:muni-graneros/seguridad-graneros.git`.
- Troncal de integración: `origin/develop` (`.github/workflows/ci.yml:18,27`: `branches: [main, develop]`; las ramas de trabajo salen de develop).
- Instrucción de entorno: la raíz tiene cambios ajenos, así que se trabaja SOLO en un worktree propio.

## Paso 0 (preparación, obligatorio antes de la Tarea 1)
```bash
cd /home/cesar/Dev/muni/seguridad-graneros
git fetch origin
git worktree list | grep limitador-hmac && echo "YA EXISTE: revisar antes de seguir"
git worktree add .worktrees/limitador-hmac -b bugfix/claude-limitador-hmac-2026-10-29 origin/develop
cd .worktrees/limitador-hmac
git status -sb   # debe estar limpio, en la rama nueva
```
- Verificar que el worktree se creó (`git -C .worktrees/limitador-hmac branch --show-current` = la rama nueva) ANTES de editar: un `worktree add` fallido deja un dir y `git -C` cae en la raíz.
- Todo lo que sigue ocurre en `/home/cesar/Dev/muni/seguridad-graneros/.worktrees/limitador-hmac`. No tocar la raíz, `seguridad-graneros-mfa` ni el paquete `muni-graneros/laravel-muni-mfa` (vendor).
- `.worktrees/` ya aparece como untracked en la raíz; el worktree nuevo no lo agrava. `vendor/`: hacer `composer install` en el worktree (o enlazar según costumbre del repo); no hay que `npm`.
- Commits con `git commit --only -- <rutas>`. Mensajes en español, sin atribución a IA.

## Diagnóstico
- `app/Filament/Pages/Auth/Ingresar.php:278-281` `llaveDeCuenta()`: `'acceso-panel:cuenta:'.sha1(strtolower(trim($correo)))` (SHA-1 sin clave).
- `app/Filament/Pages/Auth/Ingresar.php:288-291` `llaveDiariaDeCuenta()`: `'acceso-panel:cuenta-dia:'.sha1(strtolower(trim($correo)))`, mismo defecto, TTL 86400 s (la diaria vive 24 h en caché, peor que los 60 s de la otra: más ventana de exposición).
- Usos: `Ingresar.php:95-96` (se calculan una vez por intento) y tests: `tests/Feature/IntentosDeAccesoAlPanelTest.php:65,78,86-91,129,141`, `tests/Feature/Auditoria/ATopeDeIngresoDelPanelTest.php:34-35`. Todos pasan por los métodos estáticos, no recalculan `sha1` a mano: no hay que tocarlos.
- `llaveDelOrigen()` (`Ingresar.php:268`) usa `sha1(ip)`: es IP, no correo; Fuera de alcance (el brief cubre solo la llave por cuenta).
- Otros `RateLimiter::for(` (`AppServiceProvider.php:455-675`, `VecinoServiceProvider.php:46-60`): ninguno usa el correo (verificado con grep; `consola:invitado:` usa IP). No hay nada más que cambiar.
- Correo en claro en el registro: NO. `app/Listeners/` no existe en ese sentido (solo Avisar*), y el listener de `Failed` en `app/Providers/AppServiceProvider.php:701-708` ya registra solo `guard` + `ip_hash`, con comentario explícito "Nunca se registra el correo" (`:695-699`). `grep credentials\['email'\]` en app/ = 0 resultados; no hay propiedad `cuenta` en `activity_log`. => NO hay tarea de listener ni de migración de datos en este repo.
- Stack (composer.json): laravel/framework ^13.0, filament/filament ^5.10.1, spatie/laravel-activitylog ^4.12, pestphp/pest ^4.7, larastan ^3.10, laravel/pint ^1.13. `phpunit.xml:26` `CACHE_STORE=array`.
- CI (`.github/workflows/ci.yml:342,345,384`): `./vendor/bin/pint --test`; `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` (nivel 8, sin baseline, `phpstan.neon` analiza `app`); `php -d memory_limit=1G ./vendor/bin/pest --parallel`.
- `app/Support/Seguridad/` NO existe (se crea). Existe `app/Support/Vecino/Huella.php` (otra cosa; no reutilizar ni renombrar). Colisión de nombre `HuellaDeCuenta`: no existe.
- Decisión de dominios: se usa UN helper con `paraLimitador()` como en el scaffold, y los DOS limitadores se separan por el prefijo de la llave en claro (`acceso-panel:cuenta:` vs `acceso-panel:cuenta-dia:`), igual que hoy. Por eso ambas llaves pueden usar `paraLimitador()` (mismo dominio `'limitador|'`): la separación entre contadores ya la da el prefijo, y un HMAC idéntico en ambas no filtra nada nuevo (ambas llaves identifican la misma cuenta y ambas viven en la misma caché). Añadir un dominio distinto `'limitador-dia|'` solo complicaría el helper (dos métodos) sin ganancia de seguridad. Se prefiere la opción simple y se documenta en el docblock.
- Escenario: con acceso de lectura a Redis/tabla `cache`, `sha1(correo)` se revierte por diccionario (`nombre.apellido@graneros.cl`). Con HMAC-SHA256 keyed por `APP_KEY`, sin la clave no es reversible. Es SEUDONIMIZACIÓN, no anonimización: quien tenga APP_KEY recalcula. Nota: el correo de `Ingresar` se limita a ASCII (`Ingresar.php:169 rule('ascii')`), pero el helper usa `mb_strtolower` igual que el scaffold (misma normalización en todo el ecosistema).
- Cambio de comportamiento al desplegar: al cambiar la llave los contadores en curso se reinician. Los de cuenta (60 s) expiran en ≤ 60 s; el DIARIO (86400 s) pierde hasta 24 h de cuenta de fallos: durante ese día cada cuenta recupera el cupo diario completo una vez. Documentar en la nota de despliegue/CHANGELOG si el repo lo usa. Rotar APP_KEY hará lo mismo (reinicia también los contadores): aceptable.

## Tarea 1: helper `HuellaDeCuenta` (solo lo necesario para el limitador)
Archivos:
- crear `app/Support/Seguridad/HuellaDeCuenta.php`
- crear `tests/Feature/HuellaDeCuentaTest.php`

Test PRIMERO (rojo: la clase no existe). `tests/Feature/HuellaDeCuentaTest.php` completo:
```php
<?php

declare(strict_types=1);

use App\Support\Seguridad\HuellaDeCuenta;

/**
 * Una sola forma de reducir un correo a una huella: si cada uso normalizara a
 * su manera «Ana@» y «ana@» serían dos cuentas.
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
Rojo: `./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php` falla con "Class App\Support\Seguridad\HuellaDeCuenta not found".

Implementación (literal del scaffold `f2a4537`; mantener `paraRegistro` aunque este repo no lo use hoy, para que la normalización sea una sola y el helper sea idéntico al del scaffold; `declare(strict_types=1)` y `final`):
```php
<?php

declare(strict_types=1);

namespace App\Support\Seguridad;

/**
 * La huella de una cuenta (su correo), para no dejar el correo mismo en la caché
 * ni en un registro (Ley 21.719: guardar dato personal solo si hace falta).
 *
 * - `paraRegistro`: HMAC-SHA256 del correo normalizado con `config('app.key')`.
 * - `paraLimitador`: la misma construcción con otro dominio ('limitador|'), para
 *   que la llave de la caché no sirva de pista en un registro ni al revés. Las
 *   llaves por cuenta y diaria del panel comparten este dominio: las separa el
 *   prefijo en claro de cada llave.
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
Verificación: `./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php` => verde (8 tests + dataset de 3 = 10 aserciones de caso). Commit: `git commit --only -- app/Support/Seguridad/HuellaDeCuenta.php tests/Feature/HuellaDeCuentaTest.php -m "Huella con clave de la cuenta: normalización única para el limitador"`.
Criterios: nombre y namespace exactos; sin dependencias nuevas; `paraRegistro` sin uso en `app/` (aceptable; PHPStan no lo marca por ser método público).

## Tarea 2: las dos llaves por cuenta del panel usan `paraLimitador()`
Archivos:
- crear `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`
- editar `app/Filament/Pages/Auth/Ingresar.php` (import + líneas 280 y 290; actualizar los docblocks de :271-277 y :283-287)

Test PRIMERO (rojo antes del cambio: la llave actual contiene el `sha1`):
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

it('la llave diaria por cuenta tampoco contiene el SHA-1 del correo y no choca con la de 60 s', function () {
    $diaria = Ingresar::llaveDiariaDeCuenta('Victima@Ejemplo.test');

    expect($diaria)->toBe('acceso-panel:cuenta-dia:'.HuellaDeCuenta::paraLimitador('victima@ejemplo.test'))
        ->and($diaria)->not->toContain(sha1('victima@ejemplo.test'))
        ->and($diaria)->not->toBe(Ingresar::llaveDeCuenta('Victima@Ejemplo.test'));
});

it('mayúsculas, espacios y letras no ASCII dan la misma llave', function () {
    expect(Ingresar::llaveDeCuenta('  NUÑEZ@Ejemplo.cl '))
        ->toBe(Ingresar::llaveDeCuenta('nuñez@ejemplo.cl'))
        ->and(Ingresar::llaveDiariaDeCuenta('  NUÑEZ@Ejemplo.cl '))
        ->toBe(Ingresar::llaveDiariaDeCuenta('nuñez@ejemplo.cl'));
});

it('otra clave de aplicación da otra llave: un volcado de la caché no se revierte por diccionario', function () {
    config(['app.key' => 'clave-uno']);
    $uno = Ingresar::llaveDeCuenta('a@ejemplo.cl');
    $unoDia = Ingresar::llaveDiariaDeCuenta('a@ejemplo.cl');
    config(['app.key' => 'clave-dos']);

    expect(Ingresar::llaveDeCuenta('a@ejemplo.cl'))->not->toBe($uno)
        ->and(Ingresar::llaveDiariaDeCuenta('a@ejemplo.cl'))->not->toBe($unoDia);
});
```
Rojo: `./vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php` => falla en los tests 1, 2 y 4 (la llave lleva `sha1`; ni depende de la clave). El 3 puede pasar ya (ASCII) o fallar por la Ñ (`strtolower` no la pliega): cualquiera de las dos es aceptable, lo exigible es que los otros fallen.

Cambio en `Ingresar.php` (literal del scaffold `8ebdd9d`, adaptado a las dos llaves):
- `use App\Support\Seguridad\HuellaDeCuenta;` (orden alfabético con los demás `use App\...`; Pint lo ordena).
- `:280` => `return 'acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador($correo);`
- `:290` => `return 'acceso-panel:cuenta-dia:'.HuellaDeCuenta::paraLimitador($correo);`
- Docblock de `llaveDeCuenta`: sustituir "El correo se normaliza, o «Ana@…» y «ana@…» serían dos cupos distintos para la misma persona." por: "La normalización del correo y la clave viven en HuellaDeCuenta, el único lugar donde se reduce un correo a una huella, o «Ana@…» y «ana@…» serían dos cupos distintos. Con clave, y no un SHA-1 del correo, para que un volcado de la caché no se revierta por diccionario."
- Docblock de `llaveDiariaDeCuenta`: "la misma huella que `llaveDeCuenta()`, en un espacio de nombres propio (prefijo) para que los dos contadores no se pisen". Añadir nota: "Esta llave vive 24 h en la caché."
- NO tocar `llaveDelOrigen()`, ni `puedeSeguirIntentando`, ni `contarIntentoFallido`, ni los tests existentes (usan los métodos estáticos).

Verificación (en el worktree):
```bash
./vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/HuellaDeCuentaTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/Auditoria/ATopeDeIngresoDelPanelTest.php 2>&1 | tee -a .superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt
./vendor/bin/pint --test 2>&1 | tee -a .superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt
./vendor/bin/phpstan analyse --memory-limit=2G --no-progress 2>&1 | tee -a .superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt
```
Salida esperada: Pest todo verde, sin tests omitidos nuevos; Pint "PASS"; PHPStan "[OK] No errors" (nivel 8, sin baseline). Si Pint falla, correr `./vendor/bin/pint app/Support/Seguridad app/Filament/Pages/Auth/Ingresar.php tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php`.
Después, suite completa: `php -d memory_limit=1G ./vendor/bin/pest --parallel 2>&1 | tee -a ...verificacion.txt` (si hay fallos preexistentes ajenos, compararlos con `origin/develop` en el mismo comando y anotarlos; no arreglarlos aquí).
Revertir el cambio de `Ingresar.php` temporalmente (git stash NO: usar `git diff > $TMPDIR/x.patch; git checkout -- app/Filament/Pages/Auth/Ingresar.php`, correr el test nuevo y ver el rojo, restaurar con `git apply`) para confirmar que el test detecta el defecto.
Commit: `git commit --only -- app/Filament/Pages/Auth/Ingresar.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php -m "La llave del limitador por cuenta lleva clave, no SHA-1 del correo (Ley 21.719)"`.
Criterios: `grep -n "sha1(strtolower" app/Filament/Pages/Auth/Ingresar.php` sin resultados; las llaves siguen distintas entre sí; los tests existentes de tope (5/día 50/origen 20) siguen verdes sin edición.

## Tarea 3: nota de despliegue
Archivo: el CHANGELOG del repo si existe (`ls CHANGELOG* docs/ 2>/dev/null`; seguir el formato que tenga). Si no hay CHANGELOG, omitir y dejar la nota en el mensaje del commit de la Tarea 2 (no crear archivos nuevos de documentación).
Texto: "Las llaves del limitador de acceso al panel por cuenta ahora llevan HMAC con APP_KEY. Al desplegar, los contadores en curso se reinician: el de 60 s expira en ≤ 60 s; el diario (24 h) arranca de cero una vez. Rotar APP_KEY produce el mismo efecto."
Commit: `git commit --only -- CHANGELOG.md -m "Nota: reinicio de contadores del limitador al desplegar"` (solo si se editó).

## Escáneres previos al cierre (flujo del repo)
`red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` sobre el diff; salida 1 = corregir. Registrar en `verificacion.txt`.

## Fuera de alcance
- Publicar: push, PR, merge, despliegue.
- Ejecutar migraciones en producción (este plan no tiene migraciones).
- `llaveDelOrigen()` y el SHA-1 de IPs (otro dato, otro plan).
- El paquete `muni-graneros/laravel-muni-mfa` (vendor) y el worktree `/home/cesar/Dev/muni/seguridad-graneros-mfa`; ningún otro worktree.
- Listener de `Failed` / `activity_log` / migración de datos: no hay correo en claro que migrar en este repo.
- Otros repos del ecosistema.
- `.githooks/` (incluido el `strix-guard.sha256` modificado en la raíz; si un hook de push exige actualizar el pin, es otro paso, no `--no-verify`).
- Cambiar `config('seguridad.*')` o los topes.

PLAN_LISTO
