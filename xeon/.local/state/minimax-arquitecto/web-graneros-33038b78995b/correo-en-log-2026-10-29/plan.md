# Plan: el correo del ingreso fallido no se guarda en claro (web-graneros)

Slug: `correo-en-log-2026-10-29`. Repo: `/home/cesar/Dev/muni/web-graneros` (Laravel 13, Filament 5.10, Pest 4.7, Larastan 3.10 nivel 8).
Motivo: Ley 21.719 (minimización). Referencias: plan del scaffold `/home/cesar/Dev/muni/scaffold-laravel-filament-pwa/.superpowers/minimax/correo-en-log-2026-10-29/plan.md` (ya en construcción: `app/Support/Seguridad/HuellaDeCuenta.php` y la migración existen allí) y `ferias-api-graneros` commits `6282a17` y `5d45025`.

## Estado encontrado al planificar (2026-10-29)

- `git status -sb`: `## develop...origin/develop [detrás 9]`; ` M .githooks/strix-guard.sha256`; `?? .worktrees/`.
- `git branch --show-current`: `develop` (HEAD local `97055a7`; `origin/develop` = `5d93326`, merge del PR #117).
- `sesion estado`: marcador ACTIVO de otra sesión: `quien=cesar@xeon-x99, rama=develop, desde=2026-10-27T11:53:27-03:00, pid=4079800, tarea="Tarea 4 widgets: URL/CSP/iframe + suite"`. Trabajo ajeno: NO tocar ni forzar el marcador, NO `git checkout/switch/reset/stash` en la raíz, NO `git add -A`, NO tocar `.githooks/`.
- Worktrees existentes (ajenos): `.worktrees/{formularios-ferias,quitar-openrouter,redis-clave-web}` dentro del repo y varios en `/home/cesar/Dev/muni/.worktrees/` y `/tmp/ai-worktrees/`. Hay ramas locales `bugfix/claude-*` ajenas.
- Rama troncal de integración: `develop` (AGENTS.md §2 "develop es solo integración"; `.github/workflows/ci.yml:11,20` `branches: [main, develop]`; PRs `feature|bugfix/* -> develop`). AGENTS.md prohíbe editar en la raíz compartida y exige rama + worktree exclusivos.
- Los archivos a tocar NO difieren entre `develop` local y `origin/develop` (`git diff develop origin/develop -- app/Listeners app/Filament/Pages/Auth app/Providers/AppServiceProvider.php tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/Seguridad/LimiterAuthTest.php` vacío), así que los archivo:línea de abajo valen para la rama nueva. Lo que sí difiere en `origin/develop`: `composer.json/lock` (sin openrouter) y dos migraciones `2026_10_26_*`; la nuestra va después.
- Versiones reales (leídas): `composer.json` `spatie/laravel-activitylog ^5.1`, `composer.lock` instalado **5.1.1**; `laravel/framework ^13.0`; `pestphp/pest ^4.7`; `larastan/larastan ^3.10`; Pint con `pint.json` preset `laravel` (excluye `public`).
- Bóveda `Generado/Graneros/web-graneros.md`: no consultada para esto (se leyó código y tests directamente).
- Este plan NO está sellado (lo sella quien lo lance con `claude-arquitecto.sh sellar`).

## Diagnóstico

Verificado con grep sobre el checkout:

1. `app/Listeners/RegistrarAcceso.php:45` (`alFallar`, líneas 40-48): `'cuenta' => $evento->credentials['email'] ?? null` dentro de `withProperties(...)`. Guarda el correo intentado EN CLARO en `activity_log.properties` en cada login fallido (incluye RUT o contraseñas pegadas por error en el campo). El docblock (líneas 11-21) argumenta por qué la IP no se guarda y hoy se contradice con el correo. El comentario de las líneas 42-44 ("El correo intentado sí se guarda") hay que reescribirlo.
2. `app/Filament/Pages/Auth/Ingresar.php:231` (método `llaveDeCuenta` en :229, docblock :222-228; usado en :77): `'acceso-panel:cuenta:'.sha1(strtolower(trim($correo)))`. SHA-1 sin clave en la caché del limitador (recuperable por diccionario) y `strtolower` de bytes, distinto del `mb_strtolower` que usará el registro (dos normalizaciones = "ÑANDÚ" y "ñandú" son dos cuentas).
3. `app/Providers/AppServiceProvider.php:404-406` (limiter `auth`, método `limitarIntentosDeAcceso`, docblock :388): `$correo = strtolower(trim((string) $request->input('email')))` y `Limit::perMinute(5)->by('cuenta:'.sha1($correo))`. SÍ está normalizado (con `strtolower`, no `mb_`), pero es la MISMA clase de problema: llave de limitador por cuenta con SHA-1 sin clave. **Entra en el alcance.** Además `(string) $request->input('email')` con `email[]=x` es una conversión Array->string (ErrorException): se endurece con `is_string` en la misma línea. El scaffold NO tiene este limitador (es diferencia propia de web-graneros).
4. Un solo punto de normalización no existe: `Ingresar.php:231`, `AppServiceProvider.php:404` normalizan a su manera y el listener no normaliza nada.
5. Filas ya escritas: `properties->cuenta` en claro en todas las filas `description = 'ingreso fallido'` anteriores. Sin migración de datos el cambio de código no borra nada.
6. Tests que tocan lo cambiado: `tests/Feature/IntentosDeAccesoAlPanelTest.php:65,78,86-87,90-91,129,141` (solo la API pública `Ingresar::llaveDeCuenta`, que se conserva; los `sha1(...)` de :14,:145,:159 son la llave del paquete Livewire, no la nuestra: no tocar); `tests/Feature/Seguridad/LimiterAuthTest.php:14-17,67` (afirma `'cuenta:'.sha1('alguien@municipalidadgraneros.cl')` y su docblock dice "(sha1)": se actualiza); `tests/Feature/ExtrasDelPanelTest.php:142` (solo `exists()` de "ingreso fallido": sigue verde). **No existe `tests/Feature/RegistroDeAccesosTest.php`** (hay que crearlo) ni `LimiteDeIntentosDelPanelTest.php`. `grep -rn "'cuenta'" app resources tests`: la única escritura es `RegistrarAcceso.php:45`; nada en `ActivityResource` lee `properties.cuenta`.
7. activitylog 5.1.1 (leído en `vendor/spatie/laravel-activitylog`): `src/Support/ActivityLogger.php:112-114` `withProperties()` asigna `properties = collect(...)`; `src/Models/Activity.php:39-40` castea `properties` y `attribute_changes` a `'collection'` (los tests leen `$registro->properties['cuenta_hash']` y `->properties->get(...)`/`->toJson()` igual que en 4.x); tabla fija `activity_log` (`Activity.php` `$table`; el paquete 5.x ya no tiene clave `table_name`, y `database/migrations/2026_06_02_124830_create_activity_log_table.php:11-12` lo comenta; este repo no tiene `config/activitylog.php`). La migración `2026_10_20_140000_bitacora_activitylog_5_actualiza_esquema.php` movió `attributes/old` a `attribute_changes` y quitó `batch_uuid`, pero `properties` (json) sigue siendo donde van los datos extra: nuestra migración solo toca `properties`.
8. Hallazgo adyacente NO incluido: `Ingresar.php:219` `llaveDelOrigen` usa `sha1($ip)` sin clave, e `ip_hash` del listener (`RegistrarAcceso.php:73`) es SHA-256 con prefijo, no HMAC. Aparte.

## Decisiones de diseño (cerradas)

- Helper con la API REAL del scaffold ya construido (no la de ferias): `App\Support\Seguridad\HuellaDeCuenta::paraRegistro(?string): ?string` y `::paraLimitador(string): string`. Copiar el archivo del scaffold tal cual (`/home/cesar/Dev/muni/scaffold-laravel-filament-pwa/app/Support/Seguridad/HuellaDeCuenta.php`) y adaptar solo si PHPStan lo exige.
  - `paraRegistro` = `hash_hmac('sha256', mb_strtolower(trim($correo)), (string) config('app.key'))` o `null` si `! filled($correo)`. Es BYTE A BYTE la fórmula del listener de `ferias-api-graneros` (`HuellaDeCuenta::de`), misma APP_KEY => misma huella.
  - `paraLimitador` = misma construcción con prefijo de dominio `'limitador|'`. DIFERENCIA con ferias (donde la llave del limitador es igual a `cuenta_hash`): aquí NO, para que un volcado de la caché no dé un valor buscable en `activity_log`. Se sigue al scaffold porque es el canon que se propaga.
  - Sin excepción por `app.key` vacío (el scaffold no la lanza: Laravel ya aborta con `MissingAppKeyException`; ferias sí lanza `RuntimeException`). Se sigue al scaffold.
- Decisión del arquitecto (confirmada): seguir literal la API y el diseño del scaffold (commits `f2a4537`, `336d6ae`, `8ebdd9d` de su rama `bugfix/claude-correo-en-log-2026-10-29`), incluido el comportamiento sin APP_KEY. Esta DIFERENCIA con ferias se resume al final en el informe del ejecutor; no se "arregla" en este repo.
- Seudonimización, no anonimización: el docblock del helper lo dice (ya está en el archivo del scaffold).
- Migración: copia de la del scaffold (filtro `LIKE '%"cuenta"%'`, `chunkById(500)`, `properties === [] ? null`), sin guarda `Schema::hasTable` (aquí `activity_log` la crea la migración `2026_06_02_124830`, siempre anterior; así no queda código sin test). Usa `config('app.key')` del entorno que corre la migración.
- La migración se versiona pero NO se ejecuta en producción ni en ninguna base real.

## Tarea 0 — Rama y worktree propios (sin tocar el trabajo ajeno)

NO se usa la raíz compartida (marcador ajeno + AGENTS.md). Desde `/home/cesar/Dev/muni/web-graneros`:

```bash
sesion=/home/cesar/Dev/scripts/sesion
bash $sesion estado /home/cesar/Dev/muni/web-graneros      # solo mirar; NO tomar ni forzar
git -C /home/cesar/Dev/muni/web-graneros fetch origin --prune
git -C /home/cesar/Dev/muni/web-graneros worktree add .worktrees/correo-en-log -b bugfix/claude-correo-en-log-2026-10-29 origin/develop
```

Comprobar ANTES de seguir que el worktree existe y está en la rama correcta (un `worktree add` fallido deja un directorio común y `git -C` caería en el checkout principal):

```bash
W=/home/cesar/Dev/muni/web-graneros/.worktrees/correo-en-log
git -C $W rev-parse --show-toplevel   # debe imprimir $W, NO la raíz
git -C $W branch --show-current       # bugfix/claude-correo-en-log-2026-10-29
git -C $W log --oneline -1            # 5d93326 (origin/develop)
```

Todo el resto del plan se ejecuta con `cd $W` y rutas relativas. Preparar el entorno del worktree (el árbol nuevo no trae `vendor/` ni `.env`):
- `cp /home/cesar/Dev/muni/web-graneros/.env $W/.env` (copiar sin leer ni imprimir su contenido; si no existe, copiar `.env.example` y avisar que falta configuración de BD).
- `cp /home/cesar/Dev/muni/web-graneros/auth.json $W/auth.json` solo si existe y `composer install` lo necesita (no imprimirlo, no commitearlo).
- `composer install --no-interaction` en `$W` (el `composer.lock` de `origin/develop` ya no trae openrouter; NO reutilizar el `vendor/` de la raíz).
- Línea base ANTES de cambiar nada: `cd $W && php -d memory_limit=1G ./vendor/bin/pest tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/Seguridad/LimiterAuthTest.php tests/Feature/ExtrasDelPanelTest.php 2>&1 | tee -a .superpowers/minimax/correo-en-log-2026-10-29/verificacion.txt`. Necesita MariaDB `sistema_test` (`phpunit.xml` fuerza `DB_DATABASE=sistema_test`; el CI usa mariadb 127.0.0.1:3306, `ci.yml:60-64`). Hay un puerto 3306 escuchando en el Xeon. Si la conexión falla, diagnosticar con evidencia (el `Makefile` `test` usa `docker compose exec -e DB_DATABASE=sistema_test app ./vendor/bin/pest`, y `make sin-corridas` avisa de pests concurrentes sobre `sistema_test`: no correr dos a la vez) y reportar; NO sustituir por sqlite.
- El plan y `verificacion.txt` viven en `.superpowers/minimax/...` de la RAÍZ; copiar el directorio al worktree (`cp -r`) o escribir `verificacion.txt` con ruta absoluta a la raíz. No commitear `.superpowers/`.
- `git config core.hooksPath` apunta (ruta absoluta) a `/home/cesar/Dev/muni/web-graneros/.githooks`: los commits del worktree ejecutan los hooks de la raíz (incluido el `strix-guard.sha256` modificado por la otra sesión). No editar `.githooks/` ni saltar con `--no-verify`; si el hook bloquea por el pin, reportar (ver memoria "pin del strix-guard desactualizado").

Commits siempre con `git commit --only -- <rutas>` (nunca `git add -A`). Mensajes en español, sin atribución a IA.

## Tarea 1 — Helper `HuellaDeCuenta` (rojo primero)

Archivos: crear `tests/Feature/HuellaDeCuentaTest.php` y `app/Support/Seguridad/HuellaDeCuenta.php` (el directorio `app/Support/Seguridad/` NO existe aquí; `ArranqueDeProduccion.php` está suelto en `app/Support/`: no moverlo; mantener el namespace del scaffold `App\Support\Seguridad`).

Test primero (copia del scaffold; debe fallar con `Class "App\Support\Seguridad\HuellaDeCuenta" not found`):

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
        ->toBe(HuellaDeCuenta::paraRegistro('nuñez@ejemplo.cl'))
        ->toBe(hash_hmac('sha256', 'nuñez@ejemplo.cl', 'clave-de-prueba-no-productiva'));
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
        ->and($limitador)->toBe(hash_hmac('sha256', 'limitador|una@ejemplo.cl', 'clave-de-prueba-no-productiva'))
        ->and(HuellaDeCuenta::paraLimitador('  UNA@ejemplo.cl '))->toBe($limitador);
});

it('la llave del limitador depende de la clave de la aplicación', function () {
    $antes = HuellaDeCuenta::paraLimitador('una@ejemplo.cl');
    config(['app.key' => 'otra-clave-de-prueba']);

    expect(HuellaDeCuenta::paraLimitador('una@ejemplo.cl'))->not->toBe($antes);
});
```

Implementación: copiar `/home/cesar/Dev/muni/scaffold-laravel-filament-pwa/app/Support/Seguridad/HuellaDeCuenta.php` íntegro (clase `final`, `paraRegistro(?string): ?string`, `paraLimitador(string): string`, `normalizar` = `mb_strtolower(trim($correo))`, `hmac` = `hash_hmac('sha256', $mensaje, (string) config('app.key'))`, docblock de seudonimización). Antes de copiar, releer el archivo del scaffold por si el constructor lo cambió; si difiere de lo anterior, manda el del scaffold salvo que rompa un test de arriba (entonces reportar la diferencia).

Verificación (rojo antes, verde después):
`cd $W && php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php 2>&1 | tee -a <raiz>/.superpowers/minimax/correo-en-log-2026-10-29/verificacion.txt`
Salida esperada: rojo inicial por clase inexistente; después `Tests: 10 passed` (7 tests + 3 del dataset), 0 fallos.
Criterios: un solo lugar con `mb_strtolower(trim(...))` en `app/`; PHPStan nivel 8 sin errores en el archivo.
Commit: `git commit --only -- app/Support/Seguridad/HuellaDeCuenta.php tests/Feature/HuellaDeCuentaTest.php -m "Huella con clave de la cuenta: normalización única para registro y limitador (Ley 21.719)"`.

## Tarea 2 — `RegistrarAcceso` guarda `cuenta_hash` (test NUEVO)

Archivos: crear `tests/Feature/RegistroDeAccesosTest.php` (no existía en este repo), editar `app/Listeners/RegistrarAcceso.php`.

Test primero (usa `RefreshDatabase` por la tabla `activity_log`; `Pest.php` no la aplica global):

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Auth\Events\Failed;
use Illuminate\Auth\Events\Login;
use Illuminate\Auth\Events\Logout;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Spatie\Activitylog\Models\Activity;

/**
 * El registro de accesos dice quién entró y quién lo intentó, pero no guarda el
 * correo ni la IP en claro (Ley 21.719): para correlacionar intentos contra una
 * misma cuenta basta su huella.
 */
uses(RefreshDatabase::class);

it('registra una huella correlacionable sin guardar el correo crudo', function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);

    event(new Failed('web', null, ['email' => '  Quien@Ejemplo.cl ']));

    $registro = Activity::query()->where('description', 'ingreso fallido')->first();

    expect($registro)->not->toBeNull()
        ->and($registro->properties['cuenta_hash'])
        ->toBe(hash_hmac('sha256', 'quien@ejemplo.cl', 'clave-de-prueba-no-productiva'))
        ->and($registro->properties['cuenta_hash'])->toBe(HuellaDeCuenta::paraRegistro('quien@ejemplo.cl'))
        ->and($registro->properties->toJson())->not->toContain('Quien@Ejemplo.cl')
        ->and($registro->properties->toJson())->not->toContain('quien@ejemplo.cl')
        ->and($registro->properties->toJson())->not->toContain('"cuenta"');
});

it('no crea una huella de cuenta cuando el fallo no trae correo', function () {
    event(new Failed('web', null, []));

    $registro = Activity::query()->where('description', 'ingreso fallido')->first();

    expect($registro)->not->toBeNull()
        ->and($registro->properties->get('cuenta_hash'))->toBeNull()
        ->and($registro->properties->toJson())->not->toContain('"cuenta"');
});

it('un correo que no es texto no rompe el registro ni se guarda', function () {
    event(new Failed('web', null, ['email' => ['no', 'es', 'texto']]));

    $registro = Activity::query()->where('description', 'ingreso fallido')->first();

    expect($registro)->not->toBeNull()
        ->and($registro->properties->get('cuenta_hash'))->toBeNull()
        ->and($registro->properties->toJson())->not->toContain('texto');
});

it('las huellas de cuentas distintas son distintas', function () {
    event(new Failed('web', null, ['email' => 'una@ejemplo.cl']));
    event(new Failed('web', null, ['email' => 'otra@ejemplo.cl']));

    $huellas = Activity::query()->where('description', 'ingreso fallido')->orderBy('id')->get()
        ->map(fn (Activity $a) => $a->properties['cuenta_hash']);

    expect($huellas)->toHaveCount(2)->and($huellas[0])->not->toBe($huellas[1]);
});

it('no guarda la dirección de origen en claro: solo su huella y el tipo de dispositivo', function () {
    event(new Failed('web', null, ['email' => 'una@ejemplo.cl']));

    $registro = Activity::query()->where('description', 'ingreso fallido')->first();

    expect($registro->properties->toJson())->not->toContain('127.0.0.1')
        ->and($registro->properties['ip_hash'])->toHaveLength(64)
        ->and($registro->properties)->toHaveKeys(['ip_hash', 'dispositivo', 'cuando']);
});

it('sigue registrando el ingreso y la salida con quién fue', function () {
    $usuario = User::factory()->create();

    event(new Login('web', $usuario, false));
    event(new Logout('web', $usuario));

    expect(Activity::query()->where('description', 'ingreso')->where('causer_id', $usuario->id)->exists())->toBeTrue()
        ->and(Activity::query()->where('description', 'salida')->where('causer_id', $usuario->id)->exists())->toBeTrue();
});
```

Rojo esperado: `cuenta_hash` indefinido y `"cuenta"` presente (el último test pasa ya: protege el comportamiento existente). Si `User::factory()->create()` exige algo (roles), seguir el patrón de `tests/Feature/ExtrasDelPanelTest.php:17-24`.

Implementación (`RegistrarAcceso.php`, `alFallar`, líneas 40-48):

```php
    public function alFallar(Failed $evento): void
    {
        $correo = $evento->credentials['email'] ?? null;

        activity()
            ->withProperties($this->contexto() + [
                // El correo intentado NO se guarda (dato personal, Ley 21.719):
                // se guarda su huella, que alcanza para ver contra qué cuenta
                // fueron diez intentos seguidos. Ver HuellaDeCuenta.
                'cuenta_hash' => HuellaDeCuenta::paraRegistro(is_string($correo) ? $correo : null),
            ])
            ->log('ingreso fallido');
    }
```

Añadir `use App\Support\Seguridad\HuellaDeCuenta;` y al final del docblock de clase (después de la línea 21) el párrafo: `cuenta_hash` = HMAC-SHA256 del correo normalizado con APP_KEY como clave; `ip_hash` = SHA-256 de `APP_KEY|ip` (sal secreta, NO un HMAC); ambas son seudonimización (con APP_KEY se recalculan; siguen siendo datos personales); rotar APP_KEY corta la correlación. No tocar `contexto()` ni `alEntrar`/`alSalir`.

Verificación: `php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroDeAccesosTest.php tests/Feature/ExtrasDelPanelTest.php 2>&1 | tee -a <raiz>/.../verificacion.txt` -> verde (`ExtrasDelPanelTest.php:142` sigue pasando). Probar que el test detecta el bug: revertir temporalmente a `'cuenta' => ...`, confirmar rojo en los tests 1 y 3, restaurar.
Criterios: ninguna propiedad `cuenta` queda escrita; `ip_hash` intacto.
Commit: `git commit --only -- app/Listeners/RegistrarAcceso.php tests/Feature/RegistroDeAccesosTest.php -m "El ingreso fallido guarda la huella de la cuenta, no el correo (Ley 21.719)"`.

## Tarea 3 — Llaves del limitador con clave (Ingresar + limiter `auth`)

Archivos: crear `tests/Feature/LlaveDeCuentaDelLimitadorTest.php`; editar `tests/Feature/Seguridad/LimiterAuthTest.php`, `app/Filament/Pages/Auth/Ingresar.php`, `app/Providers/AppServiceProvider.php`.

Test primero. Archivo nuevo (no existía `LimiteDeIntentosDelPanelTest.php`; `llaveDeCuenta` es estática y no necesita BD):

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\Ingresar;
use App\Support\Seguridad\HuellaDeCuenta;

beforeEach(function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);
});

it('la llave del limitador por cuenta no contiene el SHA-1 del correo', function () {
    $llave = Ingresar::llaveDeCuenta('Victima@Ejemplo.test');

    expect($llave)->toBe('acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador('victima@ejemplo.test'))
        ->and($llave)->not->toContain(sha1('victima@ejemplo.test'))
        ->and($llave)->not->toContain('victima@ejemplo.test');
});

it('mayúsculas, espacios y letras no ASCII dan la misma llave', function () {
    expect(Ingresar::llaveDeCuenta('  NUÑEZ@Ejemplo.cl '))
        ->toBe(Ingresar::llaveDeCuenta('nuñez@ejemplo.cl'))
        ->and(Ingresar::llaveDeCuenta('ana@ejemplo.cl'))->not->toBe(Ingresar::llaveDeCuenta('beto@ejemplo.cl'));
});

it('otra clave de aplicación da otra llave: un volcado de la caché no se revierte por diccionario', function () {
    config(['app.key' => 'clave-uno']);
    $uno = Ingresar::llaveDeCuenta('a@ejemplo.cl');
    config(['app.key' => 'clave-dos']);

    expect(Ingresar::llaveDeCuenta('a@ejemplo.cl'))->not->toBe($uno);
});
```

Editar `tests/Feature/Seguridad/LimiterAuthTest.php`:
- Añadir `use App\Support\Seguridad\HuellaDeCuenta;`; actualizar el docblock líneas 14-17 ("se hashea el correo en la llave (sha1)" -> "se firma el correo en la llave con HuellaDeCuenta (HMAC con APP_KEY)").
- Test `fuera de testing permite 30 por minuto...`: añadir `config(['app.key' => 'clave-de-prueba-no-productiva']);` y reemplazar la línea 67 por:
  `->and($porCuenta->key)->toBe('cuenta:'.HuellaDeCuenta::paraLimitador('alguien@municipalidadgraneros.cl'))`
  `->and($porCuenta->key)->not->toContain(sha1('alguien@municipalidadgraneros.cl'));`
- Test nuevo al final:

```php
it('un correo que no es texto no abre un cupo por cuenta ni revienta', function (): void {
    $this->app['env'] = 'local';

    $limites = limiteAuthPara('181.42.197.77', ['email' => ['a@b.cl']]);

    expect($limites)->toBeArray()->toHaveCount(1)
        ->and($limites[0]->key)->toBe('origen:181.42.197.77');
});
```

Rojo esperado: la llave actual es `sha1(...)` (los tests 1 y 3 del archivo nuevo y el de `LimiterAuthTest` fallan) y el de correo-array falla por la conversión Array->string.

Implementación:
- `Ingresar.php:229-232`:
```php
    public static function llaveDeCuenta(string $correo): string
    {
        return 'acceso-panel:cuenta:'.HuellaDeCuenta::paraLimitador($correo);
    }
```
  con `use App\Support\Seguridad\HuellaDeCuenta;` y docblock (:222-228) ajustado: la normalización (minúsculas multibyte, sin espacios) y la clave viven en `HuellaDeCuenta`; se conserva "sin la IP a propósito". Añadir: "al desplegar esto la llave cambia y los contadores en curso se reinician; expiran en 60 s". NO tocar `llaveDelOrigen`.
- `AppServiceProvider.php:404-407`:
```php
            $email = $request->input('email');
            $correo = is_string($email) ? trim($email) : '';
            if ($correo !== '') {
                $limites[] = Limit::perMinute(5)->by('cuenta:'.HuellaDeCuenta::paraLimitador($correo));
            }
```
  con `use App\Support\Seguridad\HuellaDeCuenta;` (ordenar los `use` como Pint) y el docblock (:388-390) corregido: "La llave lleva la huella con clave del correo (HuellaDeCuenta), no un SHA-1 recuperable por diccionario". El prefijo `'cuenta:'` se conserva distinto de `'acceso-panel:cuenta:'`: son dos limitadores independientes y no deben colisionar.

Verificación:
`php -d memory_limit=1G ./vendor/bin/pest tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/Seguridad/LimiterAuthTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php 2>&1 | tee -a <raiz>/.../verificacion.txt` -> verde (`IntentosDeAccesoAlPanelTest` usa solo la API pública).
Criterios: el bloqueo por cuenta sigue cruzando IPs y no deja sin panel a las demás cuentas (tests existentes `IntentosDeAccesoAlPanelTest.php:62-84`); `grep -rn "sha1(strtolower\|sha1(\$correo" app` vacío.
Commit: `git commit --only -- app/Filament/Pages/Auth/Ingresar.php app/Providers/AppServiceProvider.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/Seguridad/LimiterAuthTest.php -m "Las llaves del limitador por cuenta llevan clave, no SHA-1 del correo"`.

## Tarea 4 — Migración de datos idempotente por lotes (adaptada a activitylog 5)

Archivos: crear `tests/Feature/SeudonimizarCorreosDeIngresosFallidosTest.php` y `database/migrations/2026_10_29_120000_seudonimizar_el_correo_de_los_ingresos_fallidos.php` (posterior a la última de `origin/develop`, `2026_10_26_173840_*`; confirmar con `ls database/migrations | tail -3`).

Adaptación a activitylog 5.1.1: la migración y el test escriben/leen SOLO `properties` (json) con `DB::table('activity_log')`, que existe en 5.x tal cual; no usan `batch_uuid` (eliminada) ni `attribute_changes`. En los inserts del test no hace falta `attribute_changes` (nullable). Tabla fija `activity_log` (sin `config('activitylog.table_name')`, que en 5.x no existe).

Test primero (`RefreshDatabase`; se carga la migración con `require database_path(...)` como en el patrón del repo; verificar antes con `grep -rn "function filaDeBitacora\|function propiedadesDe\|MIGRACION_CUENTA_HASH" tests` que los nombres son únicos: hoy no hay colisión):

```php
<?php

declare(strict_types=1);

use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Auth\Events\Failed;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Spatie\Activitylog\Models\Activity;

/**
 * Los ingresos fallidos registrados ANTES de guardar solo la huella conservan el
 * correo en claro en properties->cuenta (hasta que `activitylog:clean` los borre
 * y en cada respaldo). La migración los pasa a cuenta_hash con la misma huella
 * que calcula el listener hoy.
 */
uses(RefreshDatabase::class);

function migracionDeCuentas(): object
{
    return require database_path('migrations/2026_10_29_120000_seudonimizar_el_correo_de_los_ingresos_fallidos.php');
}

function filaDeBitacora(string $descripcion, array|string|null $propiedades): int
{
    return DB::table('activity_log')->insertGetId([
        'description' => $descripcion,
        'properties' => is_array($propiedades) ? json_encode($propiedades, JSON_UNESCAPED_UNICODE) : $propiedades,
        'created_at' => now(),
        'updated_at' => now(),
    ]);
}

function propiedadesDe(int $id): ?array
{
    $json = DB::table('activity_log')->where('id', $id)->value('properties');

    return $json === null ? null : json_decode((string) $json, true);
}

beforeEach(function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);
});

it('convierte el correo en claro de los ingresos fallidos en su huella', function () {
    $id = filaDeBitacora('ingreso fallido', [
        'ip_hash' => 'abc', 'dispositivo' => 'computador', 'cuando' => '2026-10-01 10:00:00',
        'cuenta' => '  Quien@Ejemplo.cl ',
    ]);

    migracionDeCuentas()->up();

    $props = propiedadesDe($id);
    expect($props)->not->toHaveKey('cuenta')
        ->and($props['cuenta_hash'])->toBe(HuellaDeCuenta::paraRegistro('quien@ejemplo.cl'))
        ->and($props['cuenta_hash'])->toBe(hash_hmac('sha256', 'quien@ejemplo.cl', 'clave-de-prueba-no-productiva'))
        ->and($props['ip_hash'])->toBe('abc')
        ->and($props['dispositivo'])->toBe('computador')
        ->and($props['cuando'])->toBe('2026-10-01 10:00:00');
    expect((string) DB::table('activity_log')->where('id', $id)->value('properties'))
        ->not->toContain('Quien@Ejemplo.cl')->not->toContain('quien@ejemplo.cl');
});

it('la huella de la migración es idéntica a la que guarda el listener hoy', function () {
    event(new Failed('web', null, ['email' => 'ÑANDÚ@Ejemplo.cl']));
    $delListener = Activity::query()->where('description', 'ingreso fallido')->latest('id')->first()
        ->properties['cuenta_hash'];

    $id = filaDeBitacora('ingreso fallido', ['cuenta' => ' ñandú@ejemplo.CL ']);

    migracionDeCuentas()->up();

    expect(propiedadesDe($id)['cuenta_hash'])->toBe($delListener);
});

it('es idempotente: una segunda corrida no cambia nada', function () {
    $id = filaDeBitacora('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl']);
    $migracion = migracionDeCuentas();

    $migracion->up();
    $despues = DB::table('activity_log')->where('id', $id)->value('properties');
    $migracion->up();

    expect(DB::table('activity_log')->where('id', $id)->value('properties'))->toBe($despues);
});

it('no toca otras filas de la bitácora ni otras propiedades', function () {
    $ingreso = filaDeBitacora('ingreso', ['ip_hash' => 'x', 'cuenta' => 'no-deberia-existir@ejemplo.cl']);
    $cambio = filaDeBitacora('updated', ['attributes' => ['cuenta' => 'dato-de-negocio']]);
    $sinProps = filaDeBitacora('ingreso fallido', null);
    $yaHecha = filaDeBitacora('ingreso fallido', ['ip_hash' => 'y', 'cuenta_hash' => 'ya-hecha']);
    $ids = [$ingreso, $cambio, $sinProps, $yaHecha];
    $antes = DB::table('activity_log')->whereIn('id', $ids)->orderBy('id')->get()->toArray();

    migracionDeCuentas()->up();

    expect(DB::table('activity_log')->whereIn('id', $ids)->orderBy('id')->get()->toArray())->toEqual($antes);
});

it('una fila con cuenta nula, vacía o que no es texto pierde la clave y no inventa huella', function () {
    $nula = filaDeBitacora('ingreso fallido', ['ip_hash' => 'x', 'cuenta' => null]);
    $vacia = filaDeBitacora('ingreso fallido', ['ip_hash' => 'x', 'cuenta' => '   ']);
    $lista = filaDeBitacora('ingreso fallido', ['ip_hash' => 'x', 'cuenta' => ['a@b.cl']]);

    migracionDeCuentas()->up();

    foreach ([$nula, $vacia, $lista] as $id) {
        expect(propiedadesDe($id))->not->toHaveKey('cuenta')->not->toHaveKey('cuenta_hash')
            ->and(propiedadesDe($id)['ip_hash'])->toBe('x');
    }
    expect((string) DB::table('activity_log')->where('id', $lista)->value('properties'))->not->toContain('a@b.cl');
});

it('si la fila solo tenía el correo, queda sin propiedades', function () {
    $id = filaDeBitacora('ingreso fallido', ['cuenta' => '   ']);

    migracionDeCuentas()->up();

    expect(DB::table('activity_log')->where('id', $id)->value('properties'))->toBeNull();
});

it('si la fila ya tiene huella, se conserva y solo se quita el correo', function () {
    $id = filaDeBitacora('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl', 'cuenta_hash' => 'previa']);

    migracionDeCuentas()->up();

    expect(propiedadesDe($id))->toBe(['cuenta_hash' => 'previa']);
});

it('propiedades que no son un objeto JSON se dejan como están', function () {
    // MariaDB rechaza JSON inválido en la columna json: se usa JSON válido que no es objeto.
    $mala = filaDeBitacora('ingreso fallido', '"cuenta"');
    $buena = filaDeBitacora('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl']);

    migracionDeCuentas()->up();

    expect(DB::table('activity_log')->where('id', $mala)->value('properties'))->toBe('"cuenta"')
        ->and(propiedadesDe($buena))->toHaveKey('cuenta_hash')->not->toHaveKey('cuenta');
});

it('no cambia las fechas de la fila', function () {
    $id = filaDeBitacora('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl']);
    DB::table('activity_log')->where('id', $id)->update(['created_at' => '2026-01-02 03:04:05', 'updated_at' => '2026-01-02 03:04:05']);

    migracionDeCuentas()->up();

    $fila = DB::table('activity_log')->where('id', $id)->first();
    expect($fila->created_at)->toBe('2026-01-02 03:04:05')->and($fila->updated_at)->toBe('2026-01-02 03:04:05');
});

it('procesa por lotes: más filas que el tamaño del lote quedan todas convertidas', function () {
    $ahora = now();
    foreach (array_chunk(range(1, 1203), 300) as $bloque) {
        DB::table('activity_log')->insert(array_map(fn (int $n): array => [
            'description' => 'ingreso fallido',
            'properties' => json_encode(['cuenta' => "persona{$n}@ejemplo.cl", 'ip_hash' => 'x']),
            'created_at' => $ahora,
            'updated_at' => $ahora,
        ], $bloque));
    }

    migracionDeCuentas()->up();

    expect(DB::table('activity_log')->where('properties', 'like', '%"cuenta"%')->count())->toBe(0)
        ->and(DB::table('activity_log')->where('properties', 'like', '%@ejemplo.cl%')->count())->toBe(0)
        ->and(DB::table('activity_log')->where('properties', 'like', '%cuenta_hash%')->count())->toBe(1203);

    $ultima = DB::table('activity_log')->orderByDesc('id')->first();
    expect(json_decode($ultima->properties, true)['cuenta_hash'])->toBe(HuellaDeCuenta::paraRegistro('persona1203@ejemplo.cl'));
});

it('down no hace nada: el correo en claro no se reconstruye', function () {
    $id = filaDeBitacora('ingreso fallido', ['cuenta_hash' => 'h']);

    migracionDeCuentas()->down();

    expect(propiedadesDe($id))->toBe(['cuenta_hash' => 'h']);
});
```

Rojo esperado: el `require` falla (archivo inexistente). La rama `! is_array(...) => continue` queda cubierta por el test de `'"cuenta"'` (decisión del arquitecto, igual que en el scaffold).

Implementación: copiar la migración del scaffold (`/home/cesar/Dev/muni/scaffold-laravel-filament-pwa/database/migrations/2026_10_29_120000_seudonimizar_el_correo_de_los_ingresos_fallidos.php`), con estas únicas diferencias: (a) sin el `if (! Schema::hasTable('activity_log')) return;` ni el `use ...Schema` (activity_log la crea `2026_06_02_124830`, siempre anterior); (b) docblock que cite que `properties` es el campo de datos extra de activitylog 5.x y que no se toca `attribute_changes`. Resto igual: `DB::table('activity_log')->where('description','ingreso fallido')->where('properties','like','%"cuenta"%')->chunkById(500, ...)`, `json_decode(..., true)`, `unset($propiedades['cuenta'])`, `cuenta_hash` solo si no existe y el correo es texto no vacío, `update(['properties' => $propiedades === [] ? null : json_encode($propiedades, JSON_UNESCAPED_UNICODE | JSON_UNESCAPED_SLASHES)])` (sin tocar `updated_at`), `down()` vacío. Sin transacción global, sin DDL.

Verificación: `php -d memory_limit=1G ./vendor/bin/pest tests/Feature/SeudonimizarCorreosDeIngresosFallidosTest.php 2>&1 | tee -a <raiz>/.../verificacion.txt` -> `Tests: 11 passed` . Además: `php artisan migrate --pretend` solo para ver que la migración carga (NO `migrate` contra una base real; solo `sistema_test` vía los tests).
Criterios: tras la migración ninguna fila `ingreso fallido` conserva `"cuenta"`; segunda corrida no cambia nada; no toca otros `description`.
Commit: `git commit --only -- database/migrations/2026_10_29_120000_seudonimizar_el_correo_de_los_ingresos_fallidos.php tests/Feature/SeudonimizarCorreosDeIngresosFallidosTest.php -m "Migración: ingresos fallidos viejos pasan de correo en claro a cuenta_hash"`.

## Tarea 5 — SQL de revisión y verificación global

Archivos: crear `docs/migraciones/2026-10-29-seudonimizar-correo-ingresos-fallidos.sql.txt` (formato de `docs/migraciones/2026-10-08-sesiones-validas-desde.sql.txt`: comentarios de propósito/riesgo/orden/rollback y SQL al final). No hay `CHANGELOG.md` en este repo: no crearlo. Contenido: "Estado: NO APLICADA A PRODUCCIÓN"; es un UPDATE por lotes de `properties` en `activity_log`; PRERREQUISITO crítico: correr con la APP_KEY de producción (si no, las huellas no coinciden con las que escribe la app); respaldo previo; `APLICAR_MIGRACIONES=true` solo para ese despliegue; verificación `SELECT COUNT(*) FROM activity_log WHERE description='ingreso fallido' AND properties LIKE '%"cuenta"%';` debe dar 0; sin reversa; los respaldos viejos conservan el correo; rotar APP_KEY corta la correlación; los contadores del limitador se reinician una vez (60 s). Es documentación: no ejecutable por sí sola (la lógica de huella vive en PHP).

Verificación global (cada una con `2>&1 | tee -a <raiz>/.superpowers/minimax/correo-en-log-2026-10-29/verificacion.txt`, desde `$W`):
1. Los 5 archivos de test nuevos/tocados: `php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php tests/Feature/RegistroDeAccesosTest.php tests/Feature/LlaveDeCuentaDelLimitadorTest.php tests/Feature/Seguridad/LimiterAuthTest.php tests/Feature/IntentosDeAccesoAlPanelTest.php tests/Feature/ExtrasDelPanelTest.php tests/Feature/SeudonimizarCorreosDeIngresosFallidosTest.php` -> todo verde.
2. Suite completa, el mismo comando del CI (`.github/workflows/ci.yml:252-253`): `php -d memory_limit=1G ./vendor/bin/pest` -> sin fallos nuevos respecto de `origin/develop` (si hay rojos, compararlos con la línea base de la Tarea 0 antes de atribuirlos).
3. PHPStan: `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress` (CI usa 1G, `ci.yml:190`; `phpstan.neon` nivel 8, `paths: app`, sin baseline) -> `[OK] No errors`.
4. Pint: `./vendor/bin/pint --test` (CI `ci.yml:181`); si falla, `./vendor/bin/pint <archivos tocados>` y volver a `--test`. Pint formatea `database/` y `tests/` también.
5. `grep -rn "'cuenta' *=>\|sha1(strtolower\|sha1(\$correo" app` -> sin resultados.
6. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` sobre el diff; salida 1 = corregir.
7. `git diff origin/develop --stat` en el informe; confirmar que NO hay cambios en `.githooks/`, `composer.*`, ni nada fuera de: `app/Support/Seguridad/HuellaDeCuenta.php`, `app/Listeners/RegistrarAcceso.php`, `app/Filament/Pages/Auth/Ingresar.php`, `app/Providers/AppServiceProvider.php`, la migración, `docs/migraciones/2026-10-29-*` y los tests de arriba.
Criterios finales: tests en verde, PHPStan y Pint limpios, ninguna escritura de correo en claro en `activity_log` ni en la caché de los dos limitadores.
Revisión: `bash $S/claude-arquitecto.sh revisar correo-en-log-2026-10-29` (con el plan sellado desde el worktree: el estado del arquitecto se indexa por la ruta del repo). Reportar al cierre: la migración NO se ejecutó en ningún entorno real; la raíz `/home/cesar/Dev/muni/web-graneros` quedó intacta (`git status -sb` igual al inicial).
Commit: `git commit --only -- docs/migraciones/2026-10-29-seudonimizar-correo-ingresos-fallidos.sql.txt -m "Doc de revisión de la migración que seudonimiza el correo de los ingresos fallidos"`.

## Fuera de alcance

- Ejecutar la migración de datos en producción o en cualquier base real; cualquier despliegue, `APLICAR_MIGRACIONES`, push, PR o merge (los gestiona César; si en el futuro se publica, el pin de strix-guard puede bloquear el push: no saltarlo).
- Tocar otros repos (`scaffold-laravel-filament-pwa`, `ferias-api-graneros`, `dispositivos-graneros`, `ferias-api-despliegue-*`, paquetes `laravel-muni-*`), incluida la divergencia `de()` vs `paraRegistro/paraLimitador` con ferias.
- `.githooks/` (incluido `strix-guard.sha256` modificado por otra sesión), la rama `develop` local, el marcador de `sesion`, los worktrees ajenos y `.worktrees/` de la raíz.
- `llaveDelOrigen` (`Ingresar.php:219`, `sha1($ip)`) e `ip_hash` del listener (SHA-256 con prefijo, no HMAC): hallazgo adyacente, tarea aparte.
- Limpieza de respaldos antiguos con correos en claro, política de retención/`activitylog:clean`, rotación de APP_KEY.
- Cambiar topes o ventanas de los limitadores o cualquier otro comportamiento del panel; crear `CHANGELOG.md`.

PLAN_LISTO
