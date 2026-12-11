# Plan: el correo del ingreso fallido no se guarda en claro (dispositivos-graneros)

Slug: `correo-en-log-2026-10-29`. Repo: `/home/cesar/Dev/muni/dispositivos-graneros`. Entidad: Municipalidad de Graneros.
Motivo: Ley 21.719 (minimización, seudonimización). Es la propagación a este repo del arreglo ya aprobado en
`ferias-api-graneros` (commits `6282a17` helper+listener+limitador y `5d45025` migración de datos). Este plan REEMPLAZA en
dos puntos al plan del scaffold (ver "Diferencias respecto del scaffold"): API del helper y aborto sin APP_KEY.

## Estado encontrado al planificar (2026-10-29)

- `git status -sb`: `## develop...origin/develop [detrás 9]`, con ` M .githooks/strix-guard.sha256` (TRABAJO AJENO: no tocar, no
  stagear, no revertir, no incluir en ningún commit).
- `git branch --show-current`: `develop`. HEAD `9f53482`; `origin/develop` = `6425e25`.
- `sesion estado .`: "Sin marcador de sesión". Aun así, el ejecutor repite `sesion estado .`, `git status -sb` y
  `git log --oneline -5` antes de empezar (el HEAD puede moverse) y commitea SIEMPRE con `git commit --only -- <rutas>`
  (nunca `git add -A`: el índice es compartido y `.githooks/strix-guard.sha256` no es suyo).
- Los 9 commits que le faltan a `develop` local (`git diff HEAD..origin/develop --stat`) solo tocan `tests/Unit/*`
  (DockerComposeProduccionTest, MitigacionPhp2ShellTest, RedisAclTest, RedisEndurecidoTest, VersionDeFrankenphpTest);
  NADA en `app/`, `database/`, `composer.*`. No hay conflicto con este plan.
- Troncal de integración verificada: `develop` (existe `origin/develop`; `main` es la de producción; ramas `bugfix/*` salen de
  develop según `AI_GITFLOW_RULES.md` del repo y los merges `#81/#82`). Rama de trabajo: `bugfix/claude-correo-en-log-2026-10-29`.
- `.superpowers/minimax/` no existía; este plan crea la carpeta (está ignorada o sin seguimiento: no se commitea `.superpowers/`).

### Paso 0 (antes de la Tarea 1): crear la rama SIN tocar el trabajo ajeno

`.githooks/strix-guard.sha256` modificado viaja con el árbol de trabajo al cambiar de rama (no hay conflicto porque la rama nueva
no lo cambia). Usar:

```bash
cd /home/cesar/Dev/muni/dispositivos-graneros
git fetch origin develop
git switch -c bugfix/claude-correo-en-log-2026-10-29 origin/develop   # sin --track; la modificación ajena queda en el árbol, sin commitear
git status -sb    # debe seguir mostrando solo " M .githooks/strix-guard.sha256"
```

Si `git switch` se negara por conflicto con ese archivo (no debería, `origin/develop` no lo cambia respecto de HEAD: verificar con
`git diff HEAD origin/develop --stat -- .githooks` vacío), crear un worktree (`git worktree add ../dispositivos-graneros-wt-correo -b
bugfix/claude-correo-en-log-2026-10-29 origin/develop`), verificar que el directorio existe antes de seguir y RE-SELLAR el plan allí
(el estado del arquitecto se indexa por ruta del repo). No `git stash`, no `git checkout -- .githooks`, no `--no-verify`.
El pin del escáner strix-guard está desactualizado en muchos repos: no se arregla aquí (`.githooks/` fuera de alcance).

### Versiones reales (leídas de `composer.json` y `composer.lock`)

PHP `^8.4`, Laravel `^13.0`, `spatie/laravel-activitylog ^5.1` (instalado **5.1.3**), Pest `^4.7`, Larastan `^3.10` nivel 8
(`phpstan.neon`: `paths: app, tools`), Pint `^1.13` (sin `pint.json`: preset por defecto). Tests: `phpunit.xml` suites Unit/Feature,
`DB_DATABASE=sistema_test` forzada, MariaDB (`.env.example`: `DB_CONNECTION=mariadb`, host `db`). `tests/Pest.php` aplica `TestCase`
a `Feature` y `Generador` (este repo NO tiene `tests/Generador`, no se crea).
Comandos reales (CI `.github/workflows/ci.yml:133-145` y `Makefile`):
- Pint: `./vendor/bin/pint --test` (CI, línea 133); formatear: `./vendor/bin/pint <rutas>` (`make pint` va por docker).
- PHPStan: `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` (CI línea 136; el flujo pide nivel 8, ya configurado; en local
  `--memory-limit=2G`).
- Pest: `php -d memory_limit=1G ./vendor/bin/pest` (CI línea 145; `make test` lo corre dentro de docker con `DB_DATABASE=sistema_test`).
- Si no hay MariaDB accesible desde el shell (host `db` solo existe en docker), levantar el compose del repo (`make up`/`docker compose`)
  o usar el MariaDB local como el CI (`127.0.0.1:3306`); si no se puede, REPORTARLO con la causa, no inventar sqlite.

## Diagnóstico

1. `app/Listeners/RegistrarAcceso.php:43-48` (`alFallar`): `'cuenta' => $evento->credentials['email'] ?? null` dentro de
   `withProperties(...)`. Guarda el correo tal cual lo tecleó la persona (a veces un RUT o una contraseña pegada en el campo) en
   `activity_log.properties` en cada ingreso fallido. El comentario de las líneas 45-46 lo justifica ("sí se guarda"): hay que cambiarlo.
   Para correlacionar intentos basta una huella.
2. `app/Filament/Pages/Auth/Ingresar.php:234-237` (`llaveDeCuenta`; uso en `:77`): `sha1(strtolower(trim($correo)))` sin clave. Va a
   la caché del limitador; quien lea un volcado de la caché recupera correos por diccionario. Además `strtolower` es de bytes y el
   registro usará `mb_strtolower`: «ÑANDÚ» y «ñandú» serían cuentas distintas según quién pregunte.
3. No hay un único punto de normalización: `Ingresar.php:236` normaliza a un lado y `RegistrarAcceso` no normaliza nada.
   `app/Support/` NO tiene `Seguridad/` (tiene `Apk/ Catalogo/ Csp/ Sitio/` y archivos sueltos: sin colisión con
   `App\Support\Seguridad\HuellaDeCuenta`; verificado con `ls`).
4. Filas ya escritas: toda fila `description = 'ingreso fallido'` anterior tiene `properties->cuenta` en claro. `routes/console.php:62`
   programa `activitylog:clean` semanal (retención por defecto 365 días: no hay `config/activitylog.php` en el repo, activitylog 5 usa
   defaults), así que sin migración de datos los correos viejos viven hasta un año, y en cada respaldo.
5. activitylog 5.1.3: la tabla es `activity_log` fija (la migración `database/migrations/2026_06_02_124830_create_activity_log_table.php:13-17`
   lo comenta y SUS claves de config `table_name`/`database_connection` ya no existen); `properties` sigue siendo JSON propio de la app
   (los cambios de modelo van a `attribute_changes`, migración `2026_10_20_161000_bitacora_activitylog_5_actualiza_esquema.php`).
   `activity()->withProperties(...)` escribe en `properties`; la migración de datos solo toca `properties` y la tabla fija, y NO debe
   leer `config('activitylog.table_name')` (en 5.x devuelve null; ferias usa 4.x y sí lo lee).
6. Tests existentes afectados:
   - `tests/Feature/RegistroDeAccesosTest.php:27-35` AFIRMA `properties['cuenta']` = correo en claro: se reescribe (Tarea 2). El resto del
     archivo (ingreso, salida, "no guarda la contraseña" `:38-49`, "no guarda la IP" `:52-62`) debe seguir verde sin cambios.
   - `tests/Feature/UnaSolaPuertaDeAccesoTest.php:236`: `RateLimiter::clear(Ingresar::llaveDeCuenta('victima@ejemplo.test'))`. Usa la API
     pública, que se conserva (`llaveDeCuenta(string): string`); no se edita.
   - `tests/Feature/LimiteDeIntentosDelPanelTest.php` usa el limitador por cuenta de forma indirecta; debe seguir verde.
7. Otros escritores de correo en `activity_log` (grep `app resources routes bootstrap`): ninguno. `app/Filament/Widgets/ActividadReciente.php:59`
   solo cuenta filas por día (no lee `properties`). `CleanData.php:42`/`CleanOperationalData.php:39` vacían la tabla: no afectan.
8. Hallazgo adyacente NO incluido: `Ingresar.php:223` `llaveDelOrigen` usa `sha1($ip)` sin clave (IPv4 enumerable) y `ip_hash` del
   listener es `sha256(APP_KEY|ip)` (no HMAC).

## Decisiones de diseño (cerradas; idénticas a `ferias-api-graneros` 6282a17)

- Helper único `App\Support\Seguridad\HuellaDeCuenta` (`final`, estático, `declare(strict_types=1)`), API de ferias: `normalizar(string): string`
  y `de(string): string`. Fórmula: `hash_hmac('sha256', mb_strtolower(trim($correo)), (string) config('app.key'))` (la clave TAL CUAL, con
  el prefijo `base64:`). Así la huella coincide byte a byte con la de ferias para la misma APP_KEY (que no se comparte; el criterio es
  el mismo).
- Sin APP_KEY (`''`): lanza `RuntimeException('Sin APP_KEY no se puede seudonimizar el correo del registro de accesos.')`; nunca
  una llave vacía. Laravel ya aborta antes con `MissingAppKeyException`, así que en el listener esto no ocurre en la práctica.
- El listener y el limitador usan la MISMA huella (`de`). Sin separación de dominio.
- El listener guarda `cuenta_hash` solo si el correo es `string` no vacío tras `trim`; si no, `null`. Nunca escribe la clave `cuenta`.
- La migración abre la clave solo si hay filas por limpiar (con la base vacía/`migrate:fresh` no requiere APP_KEY); con filas y sin
  APP_KEY aborta (por la excepción del helper) y el correo queda intacto.
- Seudonimización, no anonimización; rotar APP_KEY corta la correlación y reinicia contadores del limitador (≤60 s). El docblock lo dice.
- Límite aceptado: los respaldos anteriores a la migración conservan los correos; su rotación es decisión operativa.

## Diferencias respecto del scaffold (el plan sellado del scaffold NO se copia a ciegas)

| Punto | Scaffold (`.../scaffold-laravel-filament-pwa/.superpowers/minimax/correo-en-log-2026-10-29/plan.md`) | Este repo |
|---|---|---|
| API del helper | `paraRegistro(?string): ?string` + `paraLimitador(string)` con dominio `'limitador|'` | `de(string)` + `normalizar(string)` como `ferias-api-graneros` (misma fórmula pedida; limitador y registro comparten huella). Es DIFERENTE a propósito: cumple "MISMA fórmula" y evita dos valores para la misma cuenta |
| Sin APP_KEY | no lanza | lanza `RuntimeException` (como ferias) y la migración aborta con filas por limpiar |
| activitylog | 4.12.3 (`config('activitylog.table_name')` existe) | 5.1.3: tabla fija `activity_log`, sin `config/activitylog.php`; nunca leer esas claves |
| Selección de filas en migración | `properties like '%"cuenta"%'` | `whereNotNull('properties->cuenta')` (probado en MariaDB en ferias; solo filas con la clave real, no un `"cuenta"` anidado) |
| `tests/Generador`, Exclusiones, `.sql.txt` del generador | existen (Tarea 5 del scaffold) | NO existe `tests/Generador` ni generador; no se crea candado. Sí se documenta con `docs/migraciones/*.sql.txt` (el repo ya las usa) |
| `tests/Feature/RegistroDeAccesosTest.php` | reescrito en el scaffold | existe aquí idéntico al viejo (`:27-35`): reescribir ese `it(...)`, conservar los demás |
| Tests Pest | `declare(strict_types=1)` en archivos nuevos | `tests/Feature` aquí NO usa `strict_types`; los archivos nuevos siguen el estilo del repo (sin él) para no divergir. El código de `app/` sí lo lleva |
| Migración | `2026_10_29_120000_seudonimizar_el_correo_de_los_ingresos_fallidos.php` | nombre de ferias adaptado: `2026_10_29_120000_seudonimizar_correos_del_registro_de_accesos.php` (posterior a la última del repo, `2026_10_20_161000`) |
| Estado git | limpio | `develop` detrás 9, `.githooks/strix-guard.sha256` modificado (ajeno) |

---

## Tarea 1 - Helper `HuellaDeCuenta` (rojo primero)

Archivos: crear `tests/Feature/HuellaDeCuentaTest.php`; crear `app/Support/Seguridad/HuellaDeCuenta.php`.

Test (escribir primero; rojo esperado: `Class "App\Support\Seguridad\HuellaDeCuenta" not found`). Es el de ferias, sin cambios de fondo.
Incluye `Ingresar::llaveDeCuenta`, por lo que sus 3 últimos `it` seguirán rojos hasta la Tarea 3; en la Tarea 1 el criterio de verde se
limita a los 4 primeros (`--filter`), y el archivo completo queda verde al cerrar la Tarea 3.

```php
<?php

use App\Filament\Pages\Auth\Ingresar;
use App\Support\Seguridad\HuellaDeCuenta;

/**
 * La huella del correo es UNA sola, la use quien la use: el registro de accesos
 * (cuenta_hash), el limitador de intentos de «Ingresar» y la migración que
 * limpia los correos en claro viejos. Si cada uno la calculara a su manera,
 * «Ana@…» y «ana@…» -o «ÑANDÚ» y «ñandú»- serían cuentas distintas según quién
 * pregunte, y la correlación forense y el tope por cuenta dejarían de ser fiables.
 */
beforeEach(function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);
});

it('es el HMAC-SHA256 del correo normalizado con la clave de la aplicación', function () {
    expect(HuellaDeCuenta::de('  Quien@Ejemplo.cl '))->toBe(
        hash_hmac('sha256', 'quien@ejemplo.cl', 'clave-de-prueba-no-productiva'),
    );
});

it('normaliza con mb_strtolower: mayúsculas con tilde y eñe dan la misma huella', function () {
    // strtolower() de bytes no baja «Ñ» ni «Ú»; mb_strtolower sí.
    expect(HuellaDeCuenta::de('ÑANDÚ@Ejemplo.cl'))
        ->toBe(HuellaDeCuenta::de(' ñandú@ejemplo.cl '))
        ->toBe(hash_hmac('sha256', 'ñandú@ejemplo.cl', 'clave-de-prueba-no-productiva'));
});

it('cuentas distintas dan huellas distintas y otra clave da otra huella', function () {
    $una = HuellaDeCuenta::de('una@ejemplo.cl');

    expect($una)->not->toBe(HuellaDeCuenta::de('otra@ejemplo.cl'));

    config(['app.key' => 'otra-clave-de-prueba']);

    expect(HuellaDeCuenta::de('una@ejemplo.cl'))->not->toBe($una);
});

it('sin clave de aplicación no calcula nada en vez de usar una llave vacía', function () {
    config(['app.key' => '']);

    expect(fn () => HuellaDeCuenta::de('quien@ejemplo.cl'))
        ->toThrow(RuntimeException::class, 'APP_KEY');
});

it('la llave del limitador usa la misma huella y no un sha1 recuperable por diccionario', function () {
    $llave = Ingresar::llaveDeCuenta('Quien@Ejemplo.cl');

    expect($llave)->toBe('acceso-panel:cuenta:'.HuellaDeCuenta::de('quien@ejemplo.cl'))
        ->and($llave)->not->toContain(sha1('quien@ejemplo.cl'))
        ->and($llave)->not->toContain('quien@ejemplo.cl');
});

it('la llave del limitador no distingue mayúsculas, espacios ni tildes en mayúscula', function () {
    expect(Ingresar::llaveDeCuenta('  ANA@Ejemplo.CL '))->toBe(Ingresar::llaveDeCuenta('ana@ejemplo.cl'))
        ->and(Ingresar::llaveDeCuenta('ÑANDÚ@ejemplo.cl'))->toBe(Ingresar::llaveDeCuenta('ñandú@ejemplo.cl'))
        ->and(Ingresar::llaveDeCuenta('ana@ejemplo.cl'))->not->toBe(Ingresar::llaveDeCuenta('beto@ejemplo.cl'));
});

it('cambiar la clave de la aplicación cambia la llave del limitador', function () {
    $antes = Ingresar::llaveDeCuenta('ana@ejemplo.cl');

    config(['app.key' => 'otra-clave-de-prueba']);

    expect(Ingresar::llaveDeCuenta('ana@ejemplo.cl'))->not->toBe($antes);
});
```

Implementación (`app/Support/Seguridad/HuellaDeCuenta.php`; es el helper de ferias, copiarlo con
`git -C /home/cesar/Dev/muni/ferias-api-graneros show 6282a17:app/Support/Seguridad/HuellaDeCuenta.php`, verificando que el resultado
coincide con este bloque):

```php
<?php

declare(strict_types=1);

namespace App\Support\Seguridad;

use RuntimeException;

/**
 * La huella seudonimizada de un correo: HMAC-SHA256 del correo normalizado
 * (sin espacios, en minúsculas Unicode) con la clave de la aplicación.
 *
 * Es el ÚNICO lugar donde se calcula. La usan el registro de accesos
 * (`cuenta_hash`), el limitador de intentos de «Ingresar» y la migración que
 * borró los correos en claro del registro. Las tres tienen que coincidir
 * bit a bit.
 *
 * Es SEUDONIMIZACIÓN (Ley 21.719), no anonimización: quien tenga APP_KEY puede
 * recalcular la huella de un correo conocido. Sin la clave no se puede armar
 * una tabla de antemano. Rotar APP_KEY cambia todas las huellas: los intentos
 * anteriores dejan de coincidir con los posteriores y los contadores del
 * limitador se reinician (expiran en ≤60 s).
 *
 * Sin estado compartido a propósito: la llave se lee en cada llamada (Octane).
 */
final class HuellaDeCuenta
{
    public static function normalizar(string $correo): string
    {
        return mb_strtolower(trim($correo));
    }

    public static function de(string $correo): string
    {
        return hash_hmac('sha256', self::normalizar($correo), self::clave());
    }

    private static function clave(): string
    {
        $clave = (string) config('app.key');

        if ($clave === '') {
            throw new RuntimeException('Sin APP_KEY no se puede seudonimizar el correo del registro de accesos.');
        }

        return $clave;
    }
}
```

Verificación (carpeta de evidencia: `mkdir -p .superpowers/minimax/correo-en-log-2026-10-29`):
1. Rojo: `./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php 2>&1 | tee -a .superpowers/minimax/correo-en-log-2026-10-29/verificacion.txt` -> falla por clase inexistente.
2. Verde parcial tras implementar: `./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php --filter="HMAC|mb_strtolower|distintas|sin clave" 2>&1 | tee -a ...` -> 4 pasan. (Los 3 del limitador pasan en la Tarea 3.)
Criterios: un solo `mb_strtolower(trim(`; PHPStan nivel 8 limpio en el archivo.
Commit: `git commit --only -- app/Support/Seguridad/HuellaDeCuenta.php tests/Feature/HuellaDeCuentaTest.php -m "Huella de cuenta con clave: normalización única (Ley 21.719)"`.

## Tarea 2 - `RegistrarAcceso` guarda `cuenta_hash`

Archivos: `tests/Feature/RegistroDeAccesosTest.php` (reescribir el `it` de `:27-35`), `app/Listeners/RegistrarAcceso.php`.

Test primero. Imports a añadir arriba del archivo: `use App\Support\Seguridad\HuellaDeCuenta;`. Reemplazar el `it('deja constancia de un
intento fallido, con la cuenta contra la que fue', ...)` por estos (el resto del archivo, intacto):

```php
it('deja constancia de un intento fallido con la huella de la cuenta, no con el correo', function () {
    // Saber contra qué cuenta iban diez intentos fallidos hace falta; el correo
    // es dato personal (Ley 21.719) y para correlacionar basta la huella.
    config(['app.key' => 'clave-de-prueba-no-productiva']);

    event(new Failed('web', null, ['email' => '  Quien@Ejemplo.cl ', 'password' => 'lo-que-sea']));

    $registro = Activity::query()->where('description', 'ingreso fallido')->first();

    expect($registro)->not->toBeNull()
        ->and($registro->properties['cuenta_hash'])
        ->toBe(hash_hmac('sha256', 'quien@ejemplo.cl', 'clave-de-prueba-no-productiva'))
        ->and($registro->properties['cuenta_hash'])->toBe(HuellaDeCuenta::de('quien@ejemplo.cl'))
        ->and($registro->properties->has('cuenta'))->toBeFalse()
        ->and((string) $registro->properties->toJson())->not->toContain('uien@ejemplo.cl')
        ->and((string) $registro->properties->toJson())->not->toContain('"cuenta"');
});

it('el mismo correo escrito distinto deja la misma huella y otro correo, otra', function () {
    event(new Failed('web', null, ['email' => 'Una@Ejemplo.cl']));
    event(new Failed('web', null, ['email' => ' una@ejemplo.cl ']));
    event(new Failed('web', null, ['email' => 'otra@ejemplo.cl']));

    $huellas = Activity::query()->where('description', 'ingreso fallido')->orderBy('id')->get()
        ->map(fn (Activity $a) => $a->properties['cuenta_hash'])->all();

    expect($huellas)->toHaveCount(3)
        ->and($huellas[0])->toBe($huellas[1])
        ->and($huellas[2])->not->toBe($huellas[0]);
});

it('sin correo, vacío o que no es texto no hay huella y no revienta', function (array $credenciales) {
    event(new Failed('web', null, $credenciales));

    $registro = Activity::query()->where('description', 'ingreso fallido')->first();

    expect($registro)->not->toBeNull('no se registró el intento fallido')
        ->and($registro->properties->get('cuenta_hash'))->toBeNull()
        ->and($registro->properties->has('cuenta'))->toBeFalse();
})->with([
    'sin clave email' => [[]],
    'email vacío' => [['email' => '']],
    'email solo espacios' => [['email' => '   ']],
    'email arreglo' => [['email' => ['no', 'es', 'texto']]],
]);
```

Rojo esperado: `cuenta_hash` indefinido y `"cuenta"` presente. Implementación (`alFallar`, `:43-51`):

```php
    public function alFallar(Failed $evento): void
    {
        $correo = $evento->credentials['email'] ?? null;

        activity()
            ->withProperties($this->contexto() + [
                // El correo intentado NO se guarda (Ley 21.719): se guarda su
                // huella, que alcanza para ver contra qué cuenta fueron diez
                // intentos seguidos. Ver HuellaDeCuenta.
                'cuenta_hash' => is_string($correo) && trim($correo) !== ''
                    ? HuellaDeCuenta::de($correo)
                    : null,
            ])
            ->log('ingreso fallido');
    }
```

Añadir `use App\Support\Seguridad\HuellaDeCuenta;` y al docblock de clase (tras el párrafo de la IP) el texto: «Las dos huellas usan
`config('app.key')`: `cuenta_hash` es un HMAC-SHA256 del correo normalizado (`HuellaDeCuenta`, el mismo valor que usa el limitador de
«Ingresar»); `ip_hash` es un SHA-256 de `APP_KEY|ip` (la clave hace de sal secreta, NO es un HMAC). Ambas son seudonimización, no
anonimización: quien tenga APP_KEY puede recalcularlas, y rotar APP_KEY corta la correlación.» NO tocar `ip_hash` ni `contexto()`.
Si `phpstan` objeta `$evento->credentials['email']` (mixed), el `is_string` ya lo estrecha.

Verificación: `./vendor/bin/pest tests/Feature/RegistroDeAccesosTest.php 2>&1 | tee -a .../verificacion.txt` -> todo verde (ingreso, salida,
"no guarda la contraseña", "no guarda la IP" siguen verdes). Probar que el test detecta el bug: revertir temporalmente a
`'cuenta' => $evento->credentials['email'] ?? null`, confirmar rojo, restaurar (no commitear la reversión).
Criterios: ninguna propiedad `cuenta` se escribe; `ip_hash` intacto.
Commit: `git commit --only -- app/Listeners/RegistrarAcceso.php tests/Feature/RegistroDeAccesosTest.php -m "El ingreso fallido guarda la huella de la cuenta y no el correo (Ley 21.719)"`.

## Tarea 3 - Llave del limitador con clave

Archivos: `app/Filament/Pages/Auth/Ingresar.php:225-237`. Los tests ya están escritos en la Tarea 1 (los 3 `it` de `llaveDeCuenta`); en rojo
ahora (la llave actual es `sha1`). No se edita `UnaSolaPuertaDeAccesoTest.php` ni `LimiteDeIntentosDelPanelTest.php`.

Implementación:

```php
    public static function llaveDeCuenta(string $correo): string
    {
        return 'acceso-panel:cuenta:'.HuellaDeCuenta::de($correo);
    }
```
Añadir `use App\Support\Seguridad\HuellaDeCuenta;` (orden alfabético con los `use` existentes, por Pint). Docblock (`:225-233`): «El correo se
normaliza y se firma con `HuellaDeCuenta`, igual que en el registro de accesos, o «Ana@…» y «ana@…» serían dos cupos distintos; y en la
caché no queda un hash recuperable por diccionario. Al desplegar, la llave cambia y los contadores en curso se reinician; expiran en ≤60 s.»
Conservar «Sin la IP a propósito». NO tocar `llaveDelOrigen`.

Verificación: `./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php 2>&1 | tee -a .../verificacion.txt` -> verde (HuellaDeCuentaTest completo: 7).
`grep -rn "sha1(strtolower" app` -> sin resultados.
Criterios: el tope por cuenta sigue cruzando direcciones IP (el test `UnaSolaPuertaDeAccesoTest` de la IP rotativa lo prueba).
Commit: `git commit --only -- app/Filament/Pages/Auth/Ingresar.php -m "La llave del limitador por cuenta lleva clave y no es SHA-1 del correo"`.

## Tarea 4 - Migración de datos idempotente por lotes (activitylog 5)

Archivos: crear `tests/Feature/SeudonimizarCorreosDelRegistroTest.php`; crear
`database/migrations/2026_10_29_120000_seudonimizar_correos_del_registro_de_accesos.php`.

Antes: `grep -rn "function filaDeActividad\|function propiedadesDe\|function migracionDeCuentas\|MIGRACION_CUENTAS" tests` debe dar vacío
(Pest declara funciones globales; si hay choque, renombrar con sufijo). El nombre `2026_10_29_120000` debe ser posterior a la última migración
(`ls database/migrations | tail -1` = `2026_10_20_161000_...`).

Reglas: tabla fija `activity_log` y conexión por defecto (activitylog 5: NO leer `config('activitylog.*')`); `Schema::hasTable` falso -> `return`;
solo `description = 'ingreso fallido'` y `whereNotNull('properties->cuenta')`; `chunkById(500)` (`select id, properties`); por fila `json_decode`
(si no es array o no tiene `cuenta`, saltar), `unset(cuenta)`, conservar `cuenta_hash` previo, si no, `cuenta_hash = HuellaDeCuenta::de($correo)` solo
si `is_string && trim !== ''`, si no `null`; `update` solo de `properties` con `json_encode(..., JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR)`;
sin tocar `created_at`/`updated_at` (el modelo Query Builder no los toca) ni otras claves ni transacción global; `down()` vacío con docblock.
Comportamiento sin APP_KEY: con filas por limpiar aborta con `RuntimeException` (la lanza `HuellaDeCuenta`), con la base sin filas no la necesita.

Test (completo; rojo esperado: `require` falla porque el archivo de migración no existe):

```php
<?php

use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

/**
 * Los ingresos fallidos registrados ANTES de guardar solo la huella conservan
 * el correo en claro en properties->cuenta (hasta 365 días y en cada respaldo).
 * La migración los pasa a cuenta_hash con la misma huella que calcula el
 * listener, y borra el correo.
 */
uses(RefreshDatabase::class);

const MIGRACION_CUENTAS = 'migrations/2026_10_29_120000_seudonimizar_correos_del_registro_de_accesos.php';

function migracionDeCuentas(): object
{
    return require database_path(MIGRACION_CUENTAS);
}

/** @param array<string, mixed>|string|null $propiedades */
function filaDeActividad(string $descripcion, array|string|null $propiedades): int
{
    return DB::table('activity_log')->insertGetId([
        'log_name' => 'default',
        'description' => $descripcion,
        'properties' => is_array($propiedades) ? json_encode($propiedades, JSON_UNESCAPED_UNICODE) : $propiedades,
        'created_at' => now(),
        'updated_at' => now(),
    ]);
}

/** @return array<string, mixed> */
function propiedadesDe(int $id): array
{
    return json_decode((string) DB::table('activity_log')->where('id', $id)->value('properties'), true);
}

beforeEach(function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);
});

it('reemplaza el correo en claro por su huella y conserva el resto de las propiedades', function () {
    $id = filaDeActividad('ingreso fallido', [
        'ip_hash' => 'abc123', 'dispositivo' => 'computador', 'cuando' => '2026-09-01 10:00:00',
        'cuenta' => '  Quien@Ejemplo.cl ',
    ]);

    migracionDeCuentas()->up();

    $props = propiedadesDe($id);

    expect($props)->not->toHaveKey('cuenta')
        ->and($props['cuenta_hash'])->toBe(HuellaDeCuenta::de('quien@ejemplo.cl'))
        ->and($props['cuenta_hash'])->toBe(hash_hmac('sha256', 'quien@ejemplo.cl', 'clave-de-prueba-no-productiva'))
        ->and($props['ip_hash'])->toBe('abc123')
        ->and($props['dispositivo'])->toBe('computador')
        ->and($props['cuando'])->toBe('2026-09-01 10:00:00');
    expect((string) DB::table('activity_log')->where('id', $id)->value('properties'))
        ->not->toContain('uien@ejemplo.cl');
});

it('la huella de la migración es idéntica a la que guarda el listener hoy', function () {
    $id = filaDeActividad('ingreso fallido', ['cuenta' => 'Quien@Ejemplo.cl']);
    event(new Illuminate\Auth\Events\Failed('web', null, ['email' => 'Quien@Ejemplo.cl']));

    migracionDeCuentas()->up();

    $delListener = Spatie\Activitylog\Models\Activity::query()
        ->where('description', 'ingreso fallido')->where('id', '!=', $id)->first();

    expect(propiedadesDe($id)['cuenta_hash'])->toBe($delListener->properties['cuenta_hash']);
});

it('es idempotente: correrla dos veces deja lo mismo', function () {
    $id = filaDeActividad('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl']);

    migracionDeCuentas()->up();
    $despues = DB::table('activity_log')->where('id', $id)->value('properties');
    migracionDeCuentas()->up();

    expect(DB::table('activity_log')->where('id', $id)->value('properties'))->toBe($despues);
});

it('no toca las filas que ya guardan solo la huella, las de otro tipo ni las sin propiedades', function () {
    $ids = [
        filaDeActividad('ingreso fallido', ['ip_hash' => 'y', 'cuenta_hash' => 'ya-hecha']),
        filaDeActividad('ingreso', ['ip_hash' => 'x', 'cuenta' => 'no-es-un-intento@ejemplo.cl']),
        filaDeActividad('updated', ['attributes' => ['cuenta' => 'dato-de-negocio']]),
        filaDeActividad('ingreso fallido', null),
    ];
    $antes = DB::table('activity_log')->whereIn('id', $ids)->orderBy('id')->get()->toArray();

    migracionDeCuentas()->up();

    expect(DB::table('activity_log')->whereIn('id', $ids)->orderBy('id')->get()->toArray())->toEqual($antes);
});

it('si ya había huella y quedó el correo, conserva la huella y borra el correo', function () {
    $id = filaDeActividad('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl', 'cuenta_hash' => 'previa']);

    migracionDeCuentas()->up();

    expect(propiedadesDe($id))->toBe(['cuenta_hash' => 'previa']);
});

it('un correo vacío, nulo o que no es texto se borra y no genera huella', function () {
    $ids = [
        filaDeActividad('ingreso fallido', ['ip_hash' => 'x', 'cuenta' => null]),
        filaDeActividad('ingreso fallido', ['ip_hash' => 'x', 'cuenta' => '   ']),
        filaDeActividad('ingreso fallido', ['ip_hash' => 'x', 'cuenta' => ['no', 'es', 'texto']]),
    ];

    migracionDeCuentas()->up();

    foreach ($ids as $id) {
        expect(propiedadesDe($id))->not->toHaveKey('cuenta')
            ->and(propiedadesDe($id)['cuenta_hash'])->toBeNull()
            ->and(propiedadesDe($id)['ip_hash'])->toBe('x');
    }
});

it('un JSON corrupto se deja como está y no detiene la migración', function () {
    $mala = filaDeActividad('ingreso fallido', '{"cuenta": roto');
    $buena = filaDeActividad('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl']);

    migracionDeCuentas()->up();

    expect(propiedadesDe($buena))->toHaveKey('cuenta_hash')->not->toHaveKey('cuenta');
    // En MariaDB la columna `json` es LONGTEXT con CHECK JSON_VALID; si el motor rechaza insertar el JSON corrupto,
    // borrar este `it` y dejar constancia en el informe (el `is_array` del código lo cubre igual).
    expect(DB::table('activity_log')->where('id', $mala)->value('properties'))->toBe('{"cuenta": roto');
});

it('procesa por lotes: más filas que el tamaño del lote quedan todas limpias', function () {
    $ids = collect(range(1, 1203))->map(fn (int $i) => filaDeActividad('ingreso fallido', ['cuenta' => "u{$i}@ejemplo.cl"]));

    migracionDeCuentas()->up();

    expect(DB::table('activity_log')->whereNotNull('properties->cuenta')->count())->toBe(0)
        ->and(propiedadesDe($ids->last())['cuenta_hash'])->toBe(HuellaDeCuenta::de('u1203@ejemplo.cl'));
});

it('no cambia las fechas de la fila', function () {
    $id = filaDeActividad('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl']);
    DB::table('activity_log')->where('id', $id)->update(['created_at' => '2026-01-02 03:04:05', 'updated_at' => '2026-01-02 03:04:05']);

    migracionDeCuentas()->up();

    $fila = DB::table('activity_log')->where('id', $id)->first();
    expect($fila->created_at)->toBe('2026-01-02 03:04:05')->and($fila->updated_at)->toBe('2026-01-02 03:04:05');
});

it('con filas por limpiar y sin APP_KEY aborta en vez de calcular huellas con llave vacía', function () {
    $id = filaDeActividad('ingreso fallido', ['cuenta' => 'quien@ejemplo.cl']);
    config(['app.key' => '']);

    expect(fn () => migracionDeCuentas()->up())->toThrow(RuntimeException::class, 'APP_KEY');

    expect(propiedadesDe($id)['cuenta'])->toBe('quien@ejemplo.cl');
});

it('sin filas por limpiar no necesita APP_KEY (migrate:fresh, build de imagen)', function () {
    filaDeActividad('ingreso', ['ip_hash' => 'x']);
    config(['app.key' => '']);

    migracionDeCuentas()->up();

    expect(DB::table('activity_log')->count())->toBe(1);
});

it('down no hace nada: el correo en claro no se reconstruye', function () {
    $id = filaDeActividad('ingreso fallido', ['cuenta_hash' => 'h']);

    migracionDeCuentas()->down();

    expect(propiedadesDe($id))->toBe(['cuenta_hash' => 'h']);
});

it('sin tabla de bitácora no hace nada', function () {
    // AL FINAL del archivo: el DDL commitea implícitamente en MariaDB.
    Schema::dropIfExists('activity_log');

    migracionDeCuentas()->up();

    expect(Schema::hasTable('activity_log'))->toBeFalse();
});
```

Notas del test: si el último `it` (DDL) contamina otros tests con `RefreshDatabase` en MariaDB, borrarlo y dejar el `hasTable` cubierto por
lectura del código (no es crítico; reportar). Si el motor rechaza el JSON corrupto del test "JSON corrupto" (CHECK `JSON_VALID`), borrar solo ese
`it` y reportarlo.

Implementación (adaptación de `5d45025` a activitylog 5):

```php
<?php

use App\Support\Seguridad\HuellaDeCuenta;
use Illuminate\Database\Migrations\Migration;
use Illuminate\Support\Collection;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;

/**
 * Pasa a huella los correos intentados que quedaron EN CLARO en el registro de accesos.
 *
 * Los ingresos fallidos anteriores guardaban el correo tal cual en `properties->cuenta`.
 * Ahora solo se guarda su huella (`cuenta_hash`), pero las filas viejas siguen legibles en
 * la base -y en cada respaldo- hasta que `activitylog:clean` las borre (365 días). Esta
 * migración reemplaza ese correo por su huella (Ley 21.719).
 *
 * La huella es la de `HuellaDeCuenta`, la misma que guarda el listener, así que las filas
 * migradas se correlacionan con las nuevas. DEBE correr con la APP_KEY de producción: con
 * otra clave las huellas no coinciden con las que escribe la app. Solo toca
 * `properties->cuenta` de filas «ingreso fallido». Idempotente (una fila limpia no vuelve a
 * entrar a la consulta) y re-ejecutable tras un corte.
 *
 * spatie/laravel-activitylog 5.x: la tabla es `activity_log` fija (ya no existen las claves
 * de config `table_name` ni `database_connection`); solo se toca `properties`, no
 * `attribute_changes`.
 *
 * La clave se pide solo si hay una fila que la necesita: con la base vacía no hace falta
 * APP_KEY, y con filas y sin APP_KEY aborta en vez de calcular huellas con llave vacía.
 * Limpia la base viva, no los respaldos: los anteriores conservan el correo hasta su rotación.
 */
return new class extends Migration
{
    private const int LOTE = 500;

    public function up(): void
    {
        if (! Schema::hasTable('activity_log')) {
            return;
        }

        DB::table('activity_log')
            ->select(['id', 'properties'])
            ->where('description', 'ingreso fallido')
            ->whereNotNull('properties->cuenta')
            ->chunkById(self::LOTE, function (Collection $filas): void {
                foreach ($filas as $fila) {
                    $propiedades = json_decode((string) $fila->properties, true);

                    if (! is_array($propiedades) || ! array_key_exists('cuenta', $propiedades)) {
                        continue;
                    }

                    $correo = $propiedades['cuenta'];
                    unset($propiedades['cuenta']);

                    // Si ya había huella (fila medio migrada), se conserva: no se recalcula.
                    if (! array_key_exists('cuenta_hash', $propiedades)) {
                        $propiedades['cuenta_hash'] = is_string($correo) && trim($correo) !== ''
                            ? HuellaDeCuenta::de($correo)
                            : null;
                    }

                    DB::table('activity_log')->where('id', $fila->id)->update([
                        'properties' => json_encode($propiedades, JSON_UNESCAPED_UNICODE | JSON_THROW_ON_ERROR),
                    ]);
                }
            });
    }

    /** No hay vuelta atrás: el correo en claro es justo lo que no debe conservarse. */
    public function down(): void {}
};
```
Cuidados: `whereNotNull('properties->cuenta')` sobre un JSON corrupto no lo selecciona (no hay bucle); `chunkById` avanza por id aunque el UPDATE
saque la fila del filtro. `private const int` exige PHP 8.3+ (el repo es `^8.4`). Si `whereNotNull('properties->cuenta')` no devolviera una fila con
`"cuenta": null` (JSON null cuenta como existente en MariaDB `JSON_EXTRACT`, pero verificarlo con el test "nulo"), ajustar con
`->orWhereJsonContainsKey('properties->cuenta')` SOLO si el test lo exige y reportar.

Verificación: `./vendor/bin/pest tests/Feature/SeudonimizarCorreosDelRegistroTest.php 2>&1 | tee -a .../verificacion.txt` -> verde (12 tests, o 10-11 si se
retiran los dos opcionales por motivo del motor y se informa). Prueba manual SOLO en una base desechable (NO producción): `php artisan migrate --pretend`
carga la migración sin error.
Criterios: tras la migración no queda fila `ingreso fallido` con `properties->cuenta`; la segunda corrida no cambia nada; ningún otro `description`
cambia; ninguna fecha cambia.
Commit: `git commit --only -- database/migrations/2026_10_29_120000_seudonimizar_correos_del_registro_de_accesos.php tests/Feature/SeudonimizarCorreosDelRegistroTest.php -m "Migración: los ingresos fallidos viejos pasan de correo en claro a cuenta_hash"`.

## Tarea 5 - Documento de revisión del SQL, CHANGELOG y verificación global

Archivos:
- crear `docs/migraciones/2026-10-29-seudonimizar-correos-del-registro-de-accesos.sql.txt`, mismo formato que
  `docs/migraciones/2026-10-17-sesiones-validas-desde-en-microsegundos.sql.txt` (cabecera con propósito, "Estado: NO APLICADA A PRODUCCIÓN",
  PRERREQUISITOS: respaldo previo y correr con la APP_KEY de producción; conteo de control
  `SELECT COUNT(*) FROM activity_log WHERE description='ingreso fallido' AND JSON_EXTRACT(properties,'$.cuenta') IS NOT NULL;`
  antes y debe dar 0 después; riesgo: UPDATE por lotes sobre una tabla que puede ser grande, sin DDL, sin ventana; ROLLBACK: no hay,
  el correo en claro es lo que se quiere olvidar (solo el respaldo previo lo conserva); y que el SQL puro NO puede calcular el HMAC con
  la APP_KEY de Laravel de forma fiable, por lo que la ruta soportada es `php artisan migrate` con `APLICAR_MIGRACIONES=true`, NO el SQL a mano).
  Dejar claro que el `INSERT INTO migrations` solo aplica si se hiciera a mano y se desaconseja.
- editar `CHANGELOG.md` (sección `## Sin publicar`, en `### Seguridad` si existe, si no crearla debajo de las existentes): entrada «El correo del
  ingreso fallido ya no se guarda en claro»: listener, helper, llave del limitador, migración y documento de revisión; cita Ley 21.719; aclara
  seudonimización y que rotar APP_KEY corta la correlación; que al desplegar los contadores del limitador se reinician una vez (≤60 s).
No hay test nuevo en esta tarea (no hay `tests/Generador`). Antes de editar `CHANGELOG.md`, leerlo (el CHANGELOG de este repo es copia del scaffold:
conservar su estilo; si el repo no lo mantiene para cambios propios, anotar la entrada igualmente y reportarlo).

Verificación global (todo con `2>&1 | tee -a .superpowers/minimax/correo-en-log-2026-10-29/verificacion.txt`):
1. `./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php tests/Feature/RegistroDeAccesosTest.php tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php tests/Feature/SeudonimizarCorreosDelRegistroTest.php` -> verde.
2. Suite completa: `php -d memory_limit=1G ./vendor/bin/pest` -> sin fallos nuevos respecto de `origin/develop` (si algo falla, compararlo con `git stash`-free: correr
   el mismo test en una copia limpia de develop no es posible sin worktree; en su lugar demostrar que el fallo no toca archivos del diff y reportarlo).
3. `./vendor/bin/phpstan analyse --memory-limit=2G` -> `[OK] No errors` (nivel 8 de `phpstan.neon`).
4. `./vendor/bin/pint --test` -> sin diferencias; si las hay solo en archivos del diff, `./vendor/bin/pint <esos archivos>` y repetir.
5. `grep -rn "'cuenta' *=>\|sha1(strtolower" app` -> sin resultados.
6. `red-team-fuzzer .` y `universal-pattern-detector --with-semgrep .` sobre el diff; salida 1 = corregir.
7. `git diff origin/develop --stat` mostrado en el informe; debe listar SOLO: `app/Support/Seguridad/HuellaDeCuenta.php`, `app/Listeners/RegistrarAcceso.php`,
   `app/Filament/Pages/Auth/Ingresar.php`, la migración, los 3 tests (`HuellaDeCuentaTest`, `RegistroDeAccesosTest`, `SeudonimizarCorreosDelRegistroTest`),
   el `.sql.txt` y `CHANGELOG.md`. Cualquier otro archivo (en particular `.githooks/strix-guard.sha256`, que sigue modificado y sin commitear) NO debe estar
   en un commit de la rama: comprobar con `git show --stat HEAD~N..HEAD`.
Criterios finales: tests verdes, PHPStan y Pint limpios, ninguna escritura de correo en claro en `activity_log` ni en la caché del limitador.
Revisión: `bash $S/claude-arquitecto.sh revisar correo-en-log-2026-10-29` (`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`). Reportar al cierre:
la migración NO se ejecutó en ningún entorno real.
Commit: `git commit --only -- docs/migraciones/2026-10-29-seudonimizar-correos-del-registro-de-accesos.sql.txt CHANGELOG.md -m "Documento de revisión y CHANGELOG de la huella de cuenta"`.


## Decisión del arquitecto antes de sellar (2026-10-29): seguir el diseño del scaffold

Este plan copió la API de `ferias-api-graneros` (`HuellaDeCuenta::de()`, misma huella para registro y limitador). **Se reemplaza por la del scaffold**, que es la plantilla de los sistemas municipales y es más segura: `HuellaDeCuenta::paraRegistro()` (HMAC-SHA256 con `config('app.key')` sobre `mb_strtolower(trim())`, el mismo valor que `cuenta_hash` en ferias) y `HuellaDeCuenta::paraLimitador()` con separación de dominio (prefijo `'limitador|'`), para que la llave del limitador que vive en la caché no sirva para buscar en el registro. Toma el helper, el listener, la llave del limitador y sus tests **literalmente** de la rama `bugfix/claude-correo-en-log-2026-10-29` del scaffold (`git -C /home/cesar/Dev/muni/scaffold-laravel-filament-pwa show f2a4537 336d6ae 8ebdd9d`) y, para la migración, del commit de la Tarea 4 del scaffold cuando exista (si no existe aún al construir, usa el esqueleto del plan del scaffold). Comportamiento sin `APP_KEY`: el del scaffold. Donde las tareas de abajo digan `HuellaDeCuenta::de(...)`, usa `paraRegistro(...)` en el listener y la migración, y `paraLimitador(...)` en `Ingresar::llaveDeCuenta`. El test de "JSON corrupto": MariaDB rechaza JSON inválido en la columna `json`; usa una fila con JSON válido que no sea objeto (`'"cuenta"'`). Lo demás del plan (activitylog 5.1.3, tabla fija, `RegistroDeAccesosTest` reescrito, comandos del CI) se mantiene.


## Enmienda del arquitecto (2026-10-29): HuellaDeCuenta v2 (fallar cerrado)

Una revisión independiente (Codex) encontró un defecto CRÍTICO en el helper copiado del scaffold: con APP_KEY vacía calcula un HMAC con clave vacía (y la migración, si existe, borra el correo y deja una huella atacable e irrecuperable). Esta enmienda es OBLIGATORIA y forma parte del alcance de este plan. ALCANCE en este repo: todo, como en el scaffold, más los 3 ítems de la última revisión del arquitecto.

### Especificación del arquitecto: HuellaDeCuenta v2 (2026-10-29)

Origen: revisión independiente de Codex del scaffold (`f2a4537`..`0b629d2`). CRÍTICO: con `APP_KEY` vacía, el helper calcula un HMAC con clave vacía y la migración borra el correo y lo reemplaza por una huella atacable por diccionario e irrecuperable. Esta especificación es OBLIGATORIA e idéntica en todos los repos que tengan `App\Support\Seguridad\HuellaDeCuenta` (o el equivalente en el namespace de un paquete).

#### 1. Clave (fallar cerrado)
- Fuente: `config('app.key')`, usado como cadena CRUDA (incluido el prefijo `base64:`, sin decodificar). Es la regla del ecosistema y coincide con lo que ya guarda `ferias-api-graneros` (`cuenta_hash`): NO cambiar el material de clave, para que las huellas ya calculadas sigan coincidiendo. Documentarlo en el docblock como "regla única del ecosistema".
- Método privado o público `clave(): string` que lanza `\RuntimeException('APP_KEY ausente o vacía: no se calcula la huella de la cuenta')` si el valor no es string, si `trim($valor) === ''`, o si es exactamente `'base64:'` o `'base64:'` seguido solo de espacios. Nunca incluir el valor en el mensaje.
- `paraRegistro()` y `paraLimitador()` llaman a `clave()` en CADA invocación (sin estado estático, por Octane).

#### 2. Entrada (solo texto)
- `paraRegistro(string $correo)` y `paraLimitador(string $correo)` exigen una cadena que, tras `mb_strtolower(trim(...))`, no sea vacía; si es vacía lanzan `\InvalidArgumentException` (sin incluir el valor).
- Normalización única: `mb_strtolower(trim($correo))`. Además, antes de `trim`, reemplazar los espacios Unicode por espacio normal: `preg_replace('/[\p{Z}\x{00A0}\x{FEFF}]+/u', ' ', $correo)` (NBSP, espacios em/en, BOM).
- Dominio del limitador: el HMAC se calcula sobre `'limitador|'.$normalizado`; el de registro, sobre `$normalizado` (sin prefijo, igual que hoy).

#### 3. Quienes llaman
- Llave del limitador por cuenta (`Ingresar::llaveDeCuenta` y cualquier `RateLimiter::for` con el correo): si el correo NO es string o queda vacío tras `trim`, usar la llave fija `'acceso-panel:cuenta:sin-correo'` (o el prefijo que ya use esa llave + `sin-correo`), SIN calcular huella; si es texto, `prefijo . HuellaDeCuenta::paraLimitador($correo)`. Nunca `(string)` sobre un array.
- Listener del ingreso fallido: guarda `cuenta_hash` solo si el correo es string no vacío; si no, no guarda ninguna clave `cuenta`/`cuenta_hash`.

#### 4. Migración de datos (si el repo la tiene)
- Antes de procesar la PRIMERA fila que necesite huella, llamar a `HuellaDeCuenta::clave()` (o equivalente) y abortar con la excepción: no se modifica ninguna fila si no hay clave. Con la tabla sin filas a procesar, no exige clave (para que `migrate:fresh` sin `APP_KEY` no falle).
- Solo se elimina `cuenta` cuando es un string no vacío (y entonces se escribe `cuenta_hash` si no existía). Si `cuenta` es array, objeto, número, bool o string vacío: la fila NO se toca y se cuenta como "omitida por tipo" (contador visible en la salida de la migración o en el log, sin valores).
- Escritura condicionada contra pérdidas por concurrencia: `UPDATE ... SET properties = :nuevo WHERE id = :id AND properties = :leido` (con el query builder: `->where('id', $id)->where('properties', $leido)->update([...])`). Si afecta 0 filas, se relee esa fila una vez y se reintenta; si vuelve a fallar, se omite y se cuenta.
- `down()`: lanza `\RuntimeException` explicando que la seudonimización es irreversible por diseño (Ley 21.719); no puede quedar vacía.
- Documentar en el docblock: correr en ventana controlada, revisar `EXPLAIN` del `SELECT` con datos representativos; el filtro debe seguir limitándose a `description = 'ingreso fallido'`.

#### 5. Tests obligatorios (Pest, rojo primero)
- `clave()`/`paraRegistro()`/`paraLimitador()` lanzan con `APP_KEY` = `''`, `null`, `'base64:'`.
- Las huellas con la misma clave y los mismos datos siguen dando EXACTAMENTE el mismo valor que antes (fija un vector conocido calculado con la implementación anterior para una clave de prueba, para probar que no cambió el material de clave).
- Espacios Unicode: `"persona@ejemplo.invalid\u{00A0}"` y `" persona@ejemplo.invalid"` dan la misma huella.
- Llave del limitador: correo array/null/vacío → llave fija `…sin-correo`, sin warning de PHP.
- Migración: con `APP_KEY` vacía y filas a procesar → lanza y ninguna fila cambia; con `cuenta` no-string → fila intacta; `down()` lanza.

#### 6. Verificación
Pint, PHPStan nivel 8 y la suite de los archivos tocados (más la completa si el entorno lo permite) con el comando real del CI del repo. Base de datos: SIEMPRE un contenedor desechable `mariadb:11` con nombre y puerto únicos, detenido al terminar; nunca la base real ni bases de otros proyectos.


## Fuera de alcance

- Ejecutar la migración de datos en producción o en cualquier base real; cualquier despliegue o `APLICAR_MIGRACIONES`. El `.sql.txt` queda como "NO APLICADA".
- Push, PR o merge de la rama (la publicación municipal requiere autorización explícita aparte).
- Otros repos: `web-graneros`, `ferias-api-despliegue-20261026`, `ferias-api-graneros`, el scaffold, `laravel-muni-mfa`, `laravel-muni-shared`.
- `.githooks/` completo y en particular `.githooks/strix-guard.sha256` (trabajo ajeno modificado; no se toca, no se stagea, no se revierte, no se actualiza el pin).
- `llaveDelOrigen` (`sha1($ip)`) y `ip_hash`: hallazgo adyacente, tarea aparte.
- Limpieza de respaldos antiguos con correos en claro, retención de `activity_log`, rotación de APP_KEY.
- Cambiar topes/ventanas del limitador o el comportamiento del panel; cambiar `config/activitylog.php` (no existe) o `routes/console.php`.
- Actualizar `develop` local, crear `tests/Generador`, tocar `tests/Unit/*` traído por `origin/develop`.

PLAN_LISTO
