# Plan: llave del limitador por cuenta con HMAC (Ley 21.719) - discapacidad-graneros

## Estado del repo (anotado 2026-10-29)

- `git status -sb`: `## develop...origin/develop`, ` M .githooks/strix-guard.sha256` (cambio AJENO sin commitear), `?? .worktrees/` (no ignorado).
- Rama actual: `develop` (de1dad2 = origin/develop, "Merge pull request #96 ... integrar-main-en-develop"). Remoto: `git@github-graneros:muni-graneros/discapacidad-graneros.git`.
- Worktrees: raiz `develop`; `.worktrees/redis-clave-discapacidad` (`bugfix/claude-redis-clave-discapacidad`); `/home/cesar/Dev/muni/.worktrees/discapacidad-high-al-dia-20261029`; `/tmp/ai-worktrees/discapacidad-seg-high-...`.
- `sesion estado`: MARCADOR AJENO activo: `cesar@xeon-x99`, rama `bugfix/claude-redis-clave-discapacidad`, desde 2026-10-26T23:00, pid 1618554, tarea "claude arquitecto: redis-clave-discapacidad".
- Troncal de integracion: `develop` (CI `.github/workflows/ci-cd.yml` corre en push/PR a `main` y `develop`; solo `main` despliega). Se parte de `origin/develop`.

**Orden de trabajo (hay marcador ajeno y cambios ajenos sin commitear): NO tocar la raiz.** El constructor debe:

```
cd /home/cesar/Dev/muni/discapacidad-graneros
git fetch origin
git worktree add .worktrees/limitador-hmac -b bugfix/claude-limitador-hmac-2026-10-29 origin/develop
cd .worktrees/limitador-hmac
test "$(git rev-parse --show-toplevel)" = "/home/cesar/Dev/muni/discapacidad-graneros/.worktrees/limitador-hmac" || exit 1   # verificar que el worktree existe de verdad antes de seguir
git branch --show-current   # debe imprimir bugfix/claude-limitador-hmac-2026-10-29
composer install && cp ../../.env .env 2>/dev/null || true   # reusar el .env de la raiz sin modificarla; APP_KEY debe existir
```
Si `git worktree add` falla, PARAR (no caer en la raiz). `.worktrees/` aparece como untracked en la raiz: no agregarlo al commit; commitear siempre con `git commit --only -- <rutas>`. No tocar `.githooks/strix-guard.sha256` ni los otros worktrees. Si el pre-push bloquea por el pin del strix-guard, no es de este plan (no se publica).
Nota: el plan vive en la raiz bajo `.superpowers/` (ignorado por git); si el worktree no lo ve, usar la ruta absoluta de la raiz.

## Diagnostico

Versiones (composer.lock): Laravel v13.37.0, Filament v5.10.2, spatie/laravel-activitylog 4.12.3, Pest v4.7.8, Larastan v3.13.0, Pint v1.29.3, PHP ^8.4. Namespace `App\` -> `app/`.

1. `app/Filament/Pages/Auth/Ingresar.php:229-232`: `llaveDeCuenta()` devuelve `'acceso-panel:cuenta:'.sha1(strtolower(trim($correo)))`. SHA-1 sin clave sobre un correo de formato `nombre.apellido@...`: con acceso a la cache (Redis o tabla `cache`, TTL ~60 s) se revierte por diccionario. Ademas `strtolower` no normaliza letras no ASCII (`NUNEZ` con enie).
   - Se usa en `Ingresar.php:77` (`authenticate()`), con `(string) ($this->data['email'] ?? '')`; si `email` es un array (payload Livewire manipulado) el cast produce "Array" + warning. Endurecer con `is_string`.
   - Tests que dependen de la llave: `tests/Feature/IntentosDeAccesoAlPanelTest.php:65,78,86-91,129,141` (todos via `Ingresar::llaveDeCuenta()`, siguen verdes sin cambios; la linea 90-91 verifica normalizacion).
2. `app/Providers/AppServiceProvider.php:239-252` (EXTRA): limitador nombrado `auth` con `Limit::perMinute(5)->by('cuenta:'.sha1($correo))` (linea 248), sin clave. El correo sale de `(string) $request->input('email')` (linea 246): un array en `email` da "Array"/warning. Test que fija la llave: `tests/Feature/Seguridad/LimiterAuthTest.php:62` (`->toBe('cuenta:'.sha1('alguien@municipalidadgraneros.cl'))`) -> hay que actualizarlo.
3. `grep -rn "RateLimiter::for(" app`: unico en `AppServiceProvider.php:239`. `grep sha1(` en app: ademas `Ingresar.php:219` (`llaveDelOrigen`, sha1 de la IP; fuera de alcance, la IP no es el correo y es el mismo patron de dato personal pero no lo pide el problema; mencionar en el informe).
4. No existe `app/Support/Seguridad/` ni `HuellaDeCuenta`. `app/Support/` tiene otros helpers (p. ej. `EnmascaraRut.php`): seguir ese estilo.
5. Correo en claro en `activity_log`: NO. `grep -rn "credentials\['email'\]" app` = 0 resultados; `app/Listeners/` solo tiene `ReportarAccesoAlMaestro.php` (escucha `Login`, envia `'email' => $user->email` al sistema maestro por HTTP, no a `activity_log`; no es parte de este plan) y no hay `RegistrarAcceso`, ni `activity()` ni `'cuenta'` en `app/`. Por tanto NO hay tarea de listener ni de migracion de datos.
6. CI real: `./vendor/bin/pint --test`, `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` (nivel 8, `phpstan.neon` paths: `app`), `php artisan test --env=testing` (Pest; requiere `migrate`, `shield:generate`, `db:seed`; `phpunit.xml` fija `CACHE_STORE=array`, `DB_DATABASE=graneros_test`). Para estas pruebas basta correr los archivos concretos con `php artisan test --env=testing <ruta>` (usa BD de pruebas ya preparada localmente).

Despliegue: cambiar la llave **reinicia los contadores de intentos en curso** (expiran en <= 60 s; las llaves viejas quedan huerfanas y caducan solas). Efecto: una cuenta bloqueada en el instante del deploy queda libre hasta <= 60 s. Documentar en el mensaje del commit y en el informe; no requiere migracion ni limpieza de cache.

## Tarea 1: helper `HuellaDeCuenta`

Archivos: crear `app/Support/Seguridad/HuellaDeCuenta.php` y `tests/Feature/HuellaDeCuentaTest.php`.

**Test primero** (rojo: la clase no existe). Copiar literal del scaffold (`git -C /home/cesar/Dev/muni/scaffold-laravel-filament-pwa show f2a4537:tests/Feature/HuellaDeCuentaTest.php`), `paraRegistro` se incluye en el helper por paridad con el scaffold (mismo archivo, misma API) y sus tests se copian completos. Contenido exacto:

```php
<?php

declare(strict_types=1);

use App\Support\Seguridad\HuellaDeCuenta;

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
    expect(HuellaDeCuenta::paraRegistro("NU\u{00D1}EZ@Ejemplo.cl"))
        ->toBe(HuellaDeCuenta::paraRegistro("nu\u{00F1}ez@ejemplo.cl"));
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
(En el repo los textos con enie se pueden escribir literales UTF-8 como en el scaffold; las secuencias `\u{...}` de arriba son equivalentes y evitan problemas de codificacion al copiar.)

Verificar rojo: `php artisan test --env=testing tests/Feature/HuellaDeCuentaTest.php` -> falla con `Class "App\Support\Seguridad\HuellaDeCuenta" not found`.

**Implementacion** (literal del scaffold, `f2a4537:app/Support/Seguridad/HuellaDeCuenta.php`):

```php
<?php

declare(strict_types=1);

namespace App\Support\Seguridad;

/**
 * La huella de una cuenta (su correo), para no guardar ni dejar en la cache el
 * correo mismo (Ley 21.719: guardar dato personal solo si hace falta).
 *
 * - `paraRegistro`: HMAC-SHA256 del correo normalizado con `config('app.key')`.
 * - `paraLimitador`: la misma construccion con otro dominio ('limitador|'), para
 *   que la llave de la cache no sirva de pista en el registro ni al reves.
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
(Copiar el archivo del scaffold tal cual con `git show f2a4537:app/Support/Seguridad/HuellaDeCuenta.php`, para conservar tildes.)

Verificacion: `php artisan test --env=testing tests/Feature/HuellaDeCuentaTest.php` -> 10 pruebas pasan (7 `it` + 3 casos del dataset, menos el `it` con dataset contado una vez; aceptar el conteo que imprima Pest con 0 fallos). Criterio: verde, sin tocar otros archivos.
Commit: `git commit --only -- app/Support/Seguridad/HuellaDeCuenta.php tests/Feature/HuellaDeCuentaTest.php -m "Huella con clave de la cuenta para el limitador (Ley 21.719)"`.

## Tarea 2: llave por cuenta del panel (`Ingresar`)

Archivos: crear `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`; editar `app/Filament/Pages/Auth/Ingresar.php` (import, linea 77 y lineas 220-232).

**Test primero** (rojo antes del cambio: la llave contiene `sha1(correo)` y no cambia con otra APP_KEY):

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\Ingresar;
use App\Support\Seguridad\HuellaDeCuenta;

it('la llave del limitador por cuenta no contiene el SHA-1 del correo', function () {
    $llave = Ingresar::llaveDeCuenta('Victima@Ejemplo.test');

    expect($llave)->toBe('acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador('victima@ejemplo.test'))
        ->and($llave)->not->toContain(sha1('victima@ejemplo.test'))
        ->and($llave)->not->toContain('victima');
});

it('mayusculas, espacios y letras no ASCII dan la misma llave', function () {
    expect(Ingresar::llaveDeCuenta("  NU\u{00D1}EZ@Ejemplo.cl "))
        ->toBe(Ingresar::llaveDeCuenta("nu\u{00F1}ez@ejemplo.cl"));
});

it('otra clave de aplicacion da otra llave: un volcado de la cache no se revierte por diccionario', function () {
    config(['app.key' => 'clave-uno']);
    $uno = Ingresar::llaveDeCuenta('a@ejemplo.cl');
    config(['app.key' => 'clave-dos']);

    expect(Ingresar::llaveDeCuenta('a@ejemplo.cl'))->not->toBe($uno);
});
```
Verificar rojo: `php artisan test --env=testing tests/Feature/LlaveDeCuentaDelLimitadorTest.php` -> los 3 fallan (el 2.o por la enie con `strtolower`; el 1.o y 3.o por sha1).

**Cambio** en `Ingresar.php`:
- `use App\Support\Seguridad\HuellaDeCuenta;` (orden alfabetico entre los `use`; Pint lo ordena).
- Metodo (linea 229-232) queda:

```php
    public static function llaveDeCuenta(string $correo): string
    {
        return 'acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador($correo);
    }
```
  y el docblock: sustituir la frase sobre la normalizacion por: "La normalizacion del correo y la clave viven en HuellaDeCuenta (HMAC con APP_KEY), el unico lugar donde se reduce un correo a una huella. Con clave, y no un SHA-1 del correo, para que un volcado de la cache no se revierta por diccionario."
- Linea 77, endurecer: reemplazar `static::llaveDeCuenta((string) ($this->data['email'] ?? ''))` por
  ```php
  $correoIngresado = $this->data['email'] ?? null;
  $llaveCuenta = static::llaveDeCuenta(is_string($correoIngresado) ? $correoIngresado : '');
  ```
  (un `email` no-string, p. ej. un array en el payload Livewire, cae a la llave de correo vacio y la validacion normal de Filament lo rechaza; no hay warning "Array to string"). No renombrar otras variables: `$correo` mas abajo (linea ~82) ya existe, por eso se usa `$correoIngresado`.

Agregar a `tests/Feature/IntentosDeAccesoAlPanelTest.php` (al final) un caso de regresion con el helper existente `intentarAcceso`/Livewire:

```php
it('un correo que no es texto no revienta el ingreso ni abre un cupo propio', function () {
    Livewire::test(Ingresar::class)
        ->fillForm(['email' => 'x@graneros.cl', 'password' => 'mala'])
        ->set('data.email', ['no', 'es', 'texto'])
        ->call('authenticate')
        ->assertHasNoErrors(['data.email' => 'Array']); // no debe lanzar excepcion
});
```
Si `set('data.email', array)` lo rechaza Livewire/Filament antes de llegar a `authenticate`, reemplazar el caso por el test unitario equivalente `expect(Ingresar::llaveDeCuenta(''))->toStartWith('acceso-panel:cuenta:')` y anotar en `verificacion.txt` que el payload de array no llega al metodo. No inventar: ejecutar y ajustar con lo que el framework haga realmente, dejando un caso verde que reproduzca la ausencia de excepcion.

Verificacion: `php artisan test --env=testing tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/HuellaDeCuentaTest.php` -> todo verde (las pruebas existentes de `IntentosDeAccesoAlPanelTest` no cambian: usan `Ingresar::llaveDeCuenta()`; la de `llaveDelPaquete` en lineas ~145-159 sigue usando su propio sha1 del paquete, no tocar).
Commit: `git commit --only -- app/Filament/Pages/Auth/Ingresar.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php -m "La llave del limitador por cuenta del panel lleva clave, no SHA-1 del correo"` (cuerpo: "Al desplegar los contadores en curso se reinician (expiran en <= 60 s).").

## Tarea 3: limitador nombrado `auth` (`AppServiceProvider`)

Archivos: editar `tests/Feature/Seguridad/LimiterAuthTest.php`, `app/Providers/AppServiceProvider.php` (lineas 246-249 + import).

**Test primero** (rojo): en `LimiterAuthTest.php`:
1. Linea 62: reemplazar `->and($porCuenta->key)->toBe('cuenta:'.sha1('alguien@municipalidadgraneros.cl'));` por
   ```php
        ->and($porCuenta->key)->toBe('cuenta:'.HuellaDeCuenta::paraLimitador('alguien@municipalidadgraneros.cl'))
        ->and($porCuenta->key)->not->toContain(sha1('alguien@municipalidadgraneros.cl'));
   ```
   y agregar `use App\Support\Seguridad\HuellaDeCuenta;` al inicio.
2. Agregar al final:
   ```php
   it('la llave por cuenta cambia con otra clave de aplicacion', function (): void {
       $this->app['env'] = 'local';
       config(['app.key' => 'clave-uno']);
       $uno = limiteAuthPara('181.42.197.77', ['email' => 'a@ejemplo.cl'])[1]->key;
       config(['app.key' => 'clave-dos']);

       expect(limiteAuthPara('181.42.197.77', ['email' => 'a@ejemplo.cl'])[1]->key)->not->toBe($uno);
   });

   it('un correo que no es texto no revienta ni abre un cupo por cuenta', function (): void {
       $this->app['env'] = 'local';

       $limites = limiteAuthPara('181.42.197.77', ['email' => ['no', 'es', 'texto']]);

       expect($limites)->toBeArray()->toHaveCount(1)
           ->and($limites[0]->key)->toBe('origen:181.42.197.77');
   });
   ```
Verificar rojo: `php artisan test --env=testing tests/Feature/Seguridad/LimiterAuthTest.php` -> fallan los tres casos nuevos/modificados (el del array por `Array to string conversion`/ErrorException o por crear cupo "cuenta:sha1('Array')").

**Cambio** en `AppServiceProvider.php` (bloque lineas 246-249):

```php
            $entrada = $request->input('email');
            $correo = is_string($entrada) ? mb_strtolower(trim($entrada)) : '';
            if ($correo !== '') {
                $limites[] = Limit::perMinute(5)->by('cuenta:'.HuellaDeCuenta::paraLimitador($correo));
            }
```
y `use App\Support\Seguridad\HuellaDeCuenta;` en el bloque de imports (orden alfabetico; Pint). `paraLimitador` ya normaliza; el `mb_strtolower(trim())` previo solo sirve para decidir si el correo esta vacio, se conserva.
Actualizar el comentario del bloque (lineas 232-238) con una linea: "La llave por cuenta es un HMAC con APP_KEY (HuellaDeCuenta), no el correo ni su SHA-1: la cache no debe permitir recuperar el correo."

Verificacion: `php artisan test --env=testing tests/Feature/Seguridad/LimiterAuthTest.php` -> todo verde.
Commit: `git commit --only -- app/Providers/AppServiceProvider.php tests/Feature/Seguridad/LimiterAuthTest.php -m "El limitador auth por cuenta usa la huella con clave y tolera correo no texto"`.

## Tarea 4: verificacion global (sin cambios de codigo salvo Pint)

Con `2>&1 | tee -a .superpowers/minimax/limitador-hmac-2026-10-29/verificacion.txt` (dentro del worktree):
1. `./vendor/bin/pint --test` -> sin diferencias. Si hay, `./vendor/bin/pint app/Support/Seguridad app/Filament/Pages/Auth/Ingresar.php app/Providers/AppServiceProvider.php tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/Seguridad/LimiterAuthTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php` y un commit `--only` de lo que cambie.
2. `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` -> `[OK] No errors` (nivel 8). Ningun `ignoreErrors` nuevo.
3. `php artisan test --env=testing` completo (o, si la BD de pruebas local no esta migrada, al menos `tests/Feature/HuellaDeCuentaTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/Seguridad` y decirlo explicitamente en `verificacion.txt`).
4. Comprobar que no queda el patron: `grep -rn "sha1(strtolower\|'cuenta:'.sha1\|cuenta:'.sha1" app tests` -> sin resultados (salvo `Ingresar.php` `llaveDelOrigen`, que es sha1 de la IP y esta fuera de alcance).
5. Revertir temporalmente el cambio de `Ingresar::llaveDeCuenta` (sin `git stash`: editar a mano la linea y restaurar con `git checkout -- <archivo>`, solo en el worktree propio) para confirmar que `LlaveDeCuentaDelLimitadorTest` falla sin el fix, y volver al commit.
6. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` sobre el diff; salida 1 = corregir.

Criterios de aceptacion globales: llave de la cache = `acceso-panel:cuenta:` + 64 hex (HMAC-SHA256 dominio `limitador|`) y `cuenta:` + 64 hex en el limitador `auth`; ninguna contiene el correo ni su SHA-1; cambia con otra APP_KEY; mayusculas/espacios/no-ASCII no abren cupos distintos; correo no-texto no genera warning ni cupo; PHPStan 8, Pint y Pest verdes.

## Fuera de alcance

- Publicar (push, PR, merge, despliegue): los repos municipales no se publican sin autorizacion explicita.
- Ejecutar migraciones en produccion: este plan NO agrega migraciones (no hay correo en claro en `activity_log`, ver Diagnostico 5).
- Otros repos (scaffold ya hecho; el resto lo propaga otro plan).
- `.githooks/` (incluido el cambio ajeno sin commitear de `.githooks/strix-guard.sha256`), `.worktrees/` de otras sesiones, la raiz del checkout.
- `llaveDelOrigen()` (sha1 de la IP) y la llave del paquete de rate limiting de Livewire (`IntentosDeAccesoAlPanelTest.php:145-159`).
- `ReportarAccesoAlMaestro.php` (envia el correo al sistema maestro; otra cuestion de flujo de datos, a revisar aparte).
- Helper `paraRegistro()`: se incluye solo por paridad con el scaffold; ningun codigo de la app lo usa todavia.

PLAN_LISTO
