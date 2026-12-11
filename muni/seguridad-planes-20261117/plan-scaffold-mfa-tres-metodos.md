# Plan: el scaffold municipal sube a laravel-muni-mfa 1.25.2 y nace con passkey, autenticador y códigos de recuperación

Repo: `/home/cesar/Dev/muni/scaffold-laravel-filament-pwa` (remoto https `muni-graneros/scaffold-laravel-filament-pwa`).
Base: `origin/develop` @ `2415a9e`. Slug del arquitecto: `mfa-tres-metodos`. Nombre de `test-aislado.sh`: `mfa_tres_metodos`.

Trabajo en un worktree nuevo, nunca en el checkout principal (tiene cambios ajenos y un marcador de sesión de otra tarea):

```bash
R=/home/cesar/Dev/muni/scaffold-laravel-filament-pwa
W=/tmp/ai-worktrees/scaffold-mfa-tres-metodos
GH_TOKEN="$(gh auth token --user muni-graneros)" git -C "$R" -c credential.helper= -c 'credential.helper=!gh auth git-credential' fetch origin
git -C "$R" worktree add -b feature/claude-scaffold-mfa-tres-metodos-20261117 "$W" origin/develop
test "$(git -C "$W" rev-parse --show-toplevel)" = "$W"
```

AVISO previo: ya existe `/tmp/ai-worktrees/scaffold-mfa-125` (rama `feature/claude-scaffold-mfa-125-20261117`, commit
`44eacbc` + cambios sin commitear, y un `scaffold-mfa-125-redis-test` corriendo) con un intento de esta misma tarea. No
tocarlo. Antes de empezar, confirmar con César cuál de los dos sigue; si sigue este, aquel se descarta por él.

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todas las verificaciones corren desde `$W`.

## Diagnóstico

Estado de `origin/develop` (rutas relativas al repo):

- `composer.json:26` pide `"muni-graneros/laravel-muni-mfa": "^1.22"`; `composer.lock` resuelve `v1.22.0`. Repositorio
  `vcs` `laravel-muni-mfa` en `composer.json:102` (https, `no-api`). `laravel-muni-ui` `^0.19` → lock `v0.19.0`;
  laravel-muni-mfa v1.25.2 exige `laravel-muni-ui ^0.19 || ^0.20 || ^0.21 || ^0.22` y `laravel-muni-shared ^1.23`
  (lock `v1.24.0`): compatibles, no hay que subirlos. Filament lock `v5.10.2` (la 1.25.2 pide `^5.10`).
- v1.25.2 agrega dos dependencias: `spatie/laravel-passkeys ^1.8` y `web-auth/webauthn-lib ^5.3.1` (`composer.json`
  del paquete). Un `composer update … --with-dependencies` ya probado en el worktree ajeno cambió exactamente:
  laravel-muni-mfa 1.22.0→1.25.2; nuevos `spatie/laravel-passkeys`, `web-auth/webauthn-lib`, `web-auth/cose-lib`,
  `spomky-labs/cbor-php`, `spomky-labs/pki-framework`, `symfony/serializer`, `symfony/property-access`,
  `symfony/property-info`, `symfony/type-info`, `symfony/polyfill-php81`; suben `paragonie/constant_time_encoding`,
  `phpstan/phpdoc-parser`, `symfony/polyfill-php85`, `webmozart/assert`. Ni Filament ni muni-ui ni muni-shared.
- `composer.json` `scripts.post-update-cmd` republica `--tag=laravel-assets` y `--tag=muni-ui-filament` con `--force`, y
  `post-autoload-dump` corre `filament:upgrade`. Como Filament y muni-ui no cambian, `public/` debe quedar intacto. El CI
  lo vigila (`.github/workflows/ci.yml:133-144`, «Assets de Filament al día con composer.lock»).
- `config/muni-mfa.php` está publicado (205 líneas). Le faltan, frente a `config/muni-mfa.php` de v1.25.2 (líneas
  36-46): `ofrecer_respaldo`, `metodos_permitidos`, `metodo_minimo` y `webauthn` (`rp_id`, `rp_name`,
  `origenes_permitidos`). El proveedor del paquete hace `mergeConfigFrom` (`src/MuniMfaServiceProvider.php:65`), que
  completa claves de primer nivel ausentes, así que funcionaría sin ellas (dispositivos, paginaweb y discapacidad no
  las publicaron); en el scaffold se escriben para que cada sistema generado vea y ajuste la política y el `rp_id`.
  `middleware` (`config/muni-mfa.php:197-203`) ya trae `web, auth, sesion.acotada, sin-cache,
  AddCspHeaders:PoliticaDelPanel`: las rutas nuevas `/mfa/metodos` y `/mfa/respaldo` del paquete
  (`routes/web.php` v1.25.2) lo heredan más `mfa.verificado`.
- CSP: `app/Support/Csp/PoliticaBase.php:37` ya da `img-src 'self' data: blob:` (QR del autenticador) y `:48`
  `connect-src 'self' …`; `app/Support/Csp/PoliticaDelPanel.php:36` `script-src 'self' 'unsafe-eval' 'unsafe-inline'`.
  No hace falta tocar la política; sí cobrarla con un test sobre `/mfa/metodos`.
- `app/Models/User.php:20` `class User extends Authenticatable implements FilamentUser` sin `HasAppAuthentication` ni
  `HasPasskeys`; `$hidden` en `:112-116` sin `app_authentication_secret`; `:127` castea `'sesiones_validas_desde' =>
  'datetime'`, que el README de 1.25.2 («Subir desde 1.22», paso 4) manda quitar porque la columna pasa a entero en
  microsegundos.
- `app/Http/Middleware/CerrarSesionesRevocadas.php:10,94,110,114-123`: compara el ingreso (µs) contra
  `Carbon::parse($corte)->getTimestamp() * 1_000_000` (columna TIMESTAMP en hora local). Con la migración de
  microsegundos el corte es un entero y `Carbon::parse(int)` da una fecha absurda. Dispositivos ya lo resolvió
  (`origin/main:app/Http/Middleware/CerrarSesionesRevocadas.php`, método `microsegundos()` y comparación estricta).
- `app/Providers/Filament/AdminPanelProvider.php:86` `->spa()` sin `userMenuItems` ni `spaUrlExceptions`: nadie llega a
  `route('mfa.metodos')`. `:242-252` `authMiddleware([Authenticate, 'sesion.acotada', 'mfa'])`.
- Migraciones: existen `database/migrations/2026_10_08_120000_agregar_sesiones_validas_desde_a_users.php` (TIMESTAMP) y
  `2026_10_09_120000_olvidar_codigos_mfa_en_claro.php`. Faltan las cinco del paquete que aplican:
  `2026_10_17_000001_sesiones_validas_desde_en_microsegundos` (+ su SQL en `docs/migraciones/`),
  `2026_11_04_000001_agregar_totp_a_users`, `2026_11_04_000002_crear_passkeys`,
  `2026_11_04_000003_crear_codigos_mfa_recuperacion`, `2026_11_12_000001_agregar_respaldo_ofrecido_a_users`
  (`src/MuniMfaServiceProvider.php:261-286` v1.25.2). NO publicar `--tag=muni-mfa-migrations` entero: trae copias de
  `purgar_los_codigos_mfa_en_claro` (2026_10_02) y `agregar_sesiones_validas_desde_a_users` (2026_10_08_000001) que el
  scaffold ya tiene con otro nombre. Se copian los stubs a mano.
- `docs/migraciones/` guarda el SQL de revisión (`2026-10-08-sesiones-validas-desde.sql.txt`,
  `2026-10-09-olvidar-codigos-mfa-en-claro.sql.txt`, …).
- Tests que se rompen al subir (comprobado contra `src/Livewire/VerificarMfa.php` v1.25.2, que agrega el método
  público `updatedMetodo` en `:161`): `tests/Feature/CodigoMfaHasheadoTest.php:198` y
  `tests/Feature/RescateDelSegundoFactorTest.php:229` fijan `['mount','reenviar','render','verificar']`.
  `tests/Feature/CerrarSesionesRevocadasTest.php:39,51,62,70,80` escriben el corte como `now()` (fecha), que en una
  columna `bigint` no vale.
- `tests/Feature/EsquemaDiagramaTest.php:12` fija las columnas de `users` (candado de esquema): hay que sumar
  `app_authentication_secret` y `mfa_respaldo_ofrecido_en`.
- `tests/Pest.php:67-71` `conSegundoFactorSuperado()` siembra `MarcaDeVerificacion::CLAVE` = id de la cuenta. La marca
  de sesión es el id (string), no un booleano.
- Respaldo: `VerificarMfa.php:640-648` (v1.25.2) desvía UNA vez a `route('mfa.respaldo')` a la cuenta con
  `users.mfa_respaldo_ofrecido_en` nulo y sin método fuerte. La migración marca solo a las cuentas que YA existen.
  `UserFactory` (`database/factories/UserFactory.php:25-37`) crea cuentas con la columna nula, así que en tests toda
  cuenta es «nueva». Los tests actuales que verifican por `VerificarMfa` no fijan el destino exacto
  (`RescateDelSegundoFactorTest.php:294` usa `assertRedirect()` sin argumento), pero cualquier test que lo haga cae en
  `/mfa/respaldo` (discapacidad tuvo que sellar cuentas en `AuthRedirectTest.php:22-29`).
- E2E: `.github/workflows/ci.yml` (job Playwright) corre `php artisan migrate --force --seed` con `MFA_SHOW_CODE=true`;
  `database/seeders/RolesSeeder.php:80-87` crea `admin@example.com` DESPUÉS de la migración, o sea nulo →
  `e2e/tests/auth.setup.ts:23-46` resuelve el OTP y luego espera `/admin`; con 1.25 aterriza en `/mfa/respaldo` y
  vence el `waitForURL` de `:46`. El botón del paquete es «Ahora no, continuar»
  (`resources/views/metodos-de-verificacion.blade.php:27`, `<x-muni::button wire:click="continuar">`).
- KraftDo: `tools/retirar-segundo-factor-de-graneros.php:20-191` poda el segundo factor cuando `--shared=kraftdo`, y
  `tests/Generador/ElKraftdoNaceSinNadaDelSegundoFactorDeGranerosTest.php:87` es su candado. Con este cambio el `User`
  importaría `Spatie\LaravelPasskeys\…` (dependencia de laravel-muni-mfa, que KraftDo NO instala → `Class not found`)
  y el panel llamaría a `route('mfa.metodos')` (ruta que no existe → 500 en cada página). El podador no los quita y el
  candado no los busca. Hay que extender ambos.
- Generador: copia el árbol base con `Exclusiones::delArbolBase()` (`generador/Operaciones/Exclusiones.php`);
  `tests/Generador/LaHuellaMfaViajaAlProyectoTest.php:17-25` ya comprueba que la config y la migración MFA viajan. El
  patrón para generar de verdad es `tests/Generador/ElKraftdoNaceSinNadaDelSegundoFactorDeGranerosTest.php:24-56`
  (`bin/scaffold new … --frontend=livewire --no-up --no-git --no-assets`, sin composer).
- Cómo se corren los tests: `Makefile:66-67` (`make test` = `docker compose exec app … pest` contra `sistema_test` del
  checkout PRINCIPAL; no sirve desde un worktree). Desde el worktree: `tools/dev/test-aislado.sh <nombre> [args]`
  (`docker run --rm` con la imagen de `scaffold-laravel-filament-pwa-app-frankenphp`, red del contenedor
  `scaffold-laravel-filament-pwa-app-mariadb`, base propia `sistema_def_<nombre>_test`; nombre `^[a-z0-9_]{1,32}$`;
  usa el `vendor/` propio si existe, y si no el del principal SOLO si el `composer.lock` es idéntico → tras el
  update hay que tener `vendor/` propio). Necesita MariaDB del stack arriba (`docker start
  scaffold-laravel-filament-pwa-app-mariadb`; el contenedor frankenphp puede estar detenido, solo se lee su imagen).
  `--parallel` no funciona. CI: `ci.yml` «Pint + Pest» (pint, phpstan, composer audit, migrate, pest) y
  `generador.yml:58` «Proyecto generado (stan + test)», que genera con `--shared=muni --frontend=inertia-react`,
  instala, corre PHPStan y Pest del proyecto generado.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es subir un paquete y adoptar lo que ya trae, igual que en los sistemas que ya lo hicieron; no hay estructura de código que diseñar.

## Tarea 1 — Subir a laravel-muni-mfa ^1.25 y leer el corte de sesiones en microsegundos

Archivos: `composer.json`, `composer.lock`,
`database/migrations/2026_10_17_000001_sesiones_validas_desde_en_microsegundos.php` (nuevo),
`docs/migraciones/2026-10-17-sesiones-validas-desde-en-microsegundos.sql.txt` (nuevo),
`app/Http/Middleware/CerrarSesionesRevocadas.php`, `app/Models/User.php`,
`tests/Feature/CerrarSesionesRevocadasTest.php`, `tests/Feature/CodigoMfaHasheadoTest.php`,
`tests/Feature/RescateDelSegundoFactorTest.php`.

### 1.1 Tests primero (rojo)

En `tests/Feature/CerrarSesionesRevocadasTest.php`:

- Agregar `use Illuminate\Support\Facades\Schema;` entre los `use` (orden alfabético, tras `Route`).
- `:39` → `return CerrarSesionesRevocadas::microsegundos(now()->subSeconds($segundosAtras));`
- `:51`, `:62`, `:80` → `$usuario->forceFill(['sesiones_validas_desde' => CerrarSesionesRevocadas::microsegundos(now())])->save();`
- `:70` → `$usuario->forceFill(['sesiones_validas_desde' => CerrarSesionesRevocadas::microsegundos(now()->subMinute())])->save();`
- Después del `it('el ingreso con la contraseña temporal, después del rescate, sí queda del lado bueno', …)` (cierra en
  `:145`), insertar literal (copiado de dispositivos `origin/main`):

```php
/*
 * El corte no depende de la zona horaria. En America/Santiago la hora 23:00-23:59
 * del 4 de abril de 2026 se repite (a las 00:00 -03 se vuelve a las 23:00 -04).
 * Guardado como hora local, un corte a las 23:30 de la SEGUNDA vuelta (03:30 UTC) se
 * releía como la primera (02:30 UTC): quedaba una hora antes y una sesión robada de
 * las 23:10 de la segunda vuelta sobrevivía. Ida y vuelta por la base.
 *
 * Sin `Carbon::setTestNow()`: congelado en la hora repetida, `now()` en la zona de la
 * app cae en la PRIMERA vuelta y el test probaría la trampa de Carbon, no el corte.
 */
it('el corte guardado en la hora que se repite en abril se relee en el mismo instante', function () {
    $usuario = User::factory()->create(['email' => 'jefe@ejemplo.cl']);
    $corte = CerrarSesionesRevocadas::microsegundos(Carbon::parse('2026-04-05 03:30:00.250000', 'UTC'));

    $usuario->forceFill(['sesiones_validas_desde' => $corte])->save();
    $releido = $usuario->fresh();

    $delAtacante = CerrarSesionesRevocadas::microsegundos(Carbon::parse('2026-04-05 03:10:00', 'UTC'));
    $delOperador = CerrarSesionesRevocadas::microsegundos(Carbon::parse('2026-04-05 03:31:00', 'UTC'));

    expect($releido->sesiones_validas_desde)->toBe($corte)
        ->and(CerrarSesionesRevocadas::ingresoPosteriorAlCorte($releido, $delAtacante))->toBeFalse()
        ->and(CerrarSesionesRevocadas::ingresoPosteriorAlCorte($releido, $delOperador))->toBeTrue();
});

it('el corte guarda el microsegundo del rescate: el mismo segundo no confunde antes con después', function () {
    $usuario = User::factory()->create(['email' => 'jefe@ejemplo.cl']);

    Carbon::setTestNow(Carbon::parse('2026-10-09 10:00:00.500000'));
    RescateDeCuenta::cortar($usuario->fresh());

    $antes = CerrarSesionesRevocadas::microsegundos(Carbon::parse('2026-10-09 10:00:00.400000'));
    $despues = CerrarSesionesRevocadas::microsegundos(Carbon::parse('2026-10-09 10:00:00.600000'));

    expect($usuario->fresh()->sesiones_validas_desde)->toBe(CerrarSesionesRevocadas::microsegundos(Carbon::parse('2026-10-09 10:00:00.500000')))
        ->and(CerrarSesionesRevocadas::ingresoPosteriorAlCorte($usuario->fresh(), $antes))->toBeFalse()
        ->and(CerrarSesionesRevocadas::ingresoPosteriorAlCorte($usuario->fresh(), $despues))->toBeTrue();
});

it('la columna del corte es un entero, no una fecha en hora local', function () {
    expect(Schema::getColumnType('users', 'sesiones_validas_desde'))->toBe('bigint')
        ->and((new User)->getCasts()['sesiones_validas_desde'] ?? null)->toBe('integer');
});
```

En `tests/Feature/CodigoMfaHasheadoTest.php:198` y `tests/Feature/RescateDelSegundoFactorTest.php:229`, el arreglo pasa
a `['mount', 'reenviar', 'render', 'updatedMetodo', 'verificar']`, con este comentario encima de cada `expect`:

```php
    // `updatedMetodo` (laravel-muni-mfa 1.24+) es el gancho de Livewire del
    // selector de método: solo prepara el correo, no toca topes ni la huella.
```

Rojo (con el lock en 1.22 no existe `updatedMetodo`, ni `microsegundos()`, ni la columna entera):

```bash
bash "$S/verificar.sh" mfa-tres-metodos 1 --rojo 'tools/dev/test-aislado.sh mfa_tres_metodos tests/Feature/CerrarSesionesRevocadasTest.php tests/Feature/CodigoMfaHasheadoTest.php tests/Feature/RescateDelSegundoFactorTest.php'
```

### 1.2 Subir el paquete, con control del lock

```bash
cd /tmp/ai-worktrees/scaffold-mfa-tres-metodos
cp composer.lock /tmp/ai-worktrees/composer.lock.antes-mfa-tres-metodos
sed -i 's|"muni-graneros/laravel-muni-mfa": "\^1.22"|"muni-graneros/laravel-muni-mfa": "^1.25"|' composer.json
COMPOSER_AUTH="{\"github-oauth\":{\"github.com\":\"$(gh auth token --user muni-graneros)\"}}" \
  composer update muni-graneros/laravel-muni-mfa --with-dependencies --no-interaction
python3 - /tmp/ai-worktrees/composer.lock.antes-mfa-tres-metodos composer.lock <<'PY'
import json, re, sys
def versiones(ruta):
    d = json.load(open(ruta))
    return {p["name"]: p["version"] for p in d["packages"] + d["packages-dev"]}
antes, despues = versiones(sys.argv[1]), versiones(sys.argv[2])
cambiados = sorted(n for n in set(antes) | set(despues) if antes.get(n) != despues.get(n))
permitidos = re.compile(r"^(muni-graneros/laravel-muni-mfa|spatie/laravel-passkeys|web-auth/.+|spomky-labs/.+"
    r"|symfony/(serializer|property-access|property-info|type-info|polyfill-php81|polyfill-php85)"
    r"|paragonie/constant_time_encoding|phpstan/phpdoc-parser|webmozart/assert)$")
for n in cambiados:
    print(f"{n}: {antes.get(n, '-')} -> {despues.get(n, '-')}")
fuera = [n for n in cambiados if not permitidos.match(n)]
assert despues.get("muni-graneros/laravel-muni-mfa") == "v1.25.2", despues.get("muni-graneros/laravel-muni-mfa")
assert not fuera, f"cambiaron paquetes fuera del árbol del MFA: {fuera}"
PY
git status --porcelain -- public/
```

- Si el `python3` falla por un paquete fuera de la lista: correr `composer why <paquete>`. Si la cadena llega a
  `laravel-muni-mfa`, agregarlo a la lista en el informe de la tarea; si no, restaurar `composer.lock` desde la copia,
  y repetir SIN `--with-dependencies` (`composer update muni-graneros/laravel-muni-mfa spatie/laravel-passkeys
  web-auth/webauthn-lib`). Nunca `composer update` a secas.
- `git status --porcelain -- public/` TIENE que salir vacío (Filament y muni-ui no cambian). Si aparece algo, es la
  republicación de `post-update-cmd`/`filament:upgrade` de la misma versión con otro formato: `git checkout --
  public/` y `git clean -n -- public/` (revisar; `-f` solo para archivos que creó el update). Nunca commitear `public/`
  en esta tarea.
- `vendor/` queda propio en el worktree (lo necesita `test-aislado.sh`, porque el lock ya no es el del principal).

### 1.3 Migración de microsegundos y su SQL (copia literal del paquete)

```bash
V=vendor/muni-graneros/laravel-muni-mfa
cp "$V/database/migrations/sesiones_validas_desde_en_microsegundos.php.stub" database/migrations/2026_10_17_000001_sesiones_validas_desde_en_microsegundos.php
cp "$V/database/sql/sesiones-validas-desde-en-microsegundos.sql.txt" docs/migraciones/2026-10-17-sesiones-validas-desde-en-microsegundos.sql.txt
```

### 1.4 Código

`app/Models/User.php:124-127` — el cast y su comentario quedan así:

```php
            // Corte de sesiones del rescate del segundo factor, en microsegundos
            // desde la época (entero, sin zona horaria: laravel-muni-mfa 1.24+).
            // Lo escribe sólo `Muni\Mfa\Support\RescateDeCuenta` (no es fillable)
            // y lo lee `CerrarSesionesRevocadas`.
            'sesiones_validas_desde' => 'integer',
```

`app/Http/Middleware/CerrarSesionesRevocadas.php` (mismo cambio que dispositivos `origin/main`):

- `:10` `use Illuminate\Support\Carbon;` → `use DateTimeInterface;` (reordenar: `use DateTimeInterface;` va tras
  `use Closure;`).
- En el docblock de la clase, antes de `* Cierra y sigue:` (`:46`), agregar:

```php
 * El corte y el ingreso son enteros en microsegundos desde la época
 * (`microsegundos()`). El corte era un TIMESTAMP en hora local: en la hora que se
 * repite en abril se releía una hora antes del rescate (auditoría de la release
 * 2026-10-10).
 *
```

- `:94` → `$ahora = self::microsegundos(now());`; `:110` → `session()->put(self::CLAVE_INTENTO, self::microsegundos(now()));`
- `:113-123` → reemplazar por:

```php
    /**
     * Si la sesión con este instante de ingreso sigue valiendo para la cuenta.
     *
     * Los dos lados son enteros en microsegundos desde la época: sin zona horaria
     * (en hora local, la hora que se repite en abril releía el corte una hora antes)
     * y sin redondeo a segundos. Estricto: un ingreso en el mismo microsegundo del
     * corte cuenta como anterior.
     */
    public static function ingresoPosteriorAlCorte(User $usuario, mixed $ingresoEn): bool
    {
        $corte = $usuario->sesiones_validas_desde;

        if ($corte === null) {
            return true;
        }

        return is_int($ingresoEn) && $ingresoEn > $corte;
    }

    /** Un instante en microsegundos desde la época: un entero, sin zona horaria ni redondeo. */
    public static function microsegundos(DateTimeInterface $instante): int
    {
        return (int) $instante->format('U') * 1_000_000 + (int) $instante->format('u');
    }
```

Verde:

```bash
bash "$S/verificar.sh" mfa-tres-metodos 1 'tools/dev/test-aislado.sh mfa_tres_metodos tests/Feature/CerrarSesionesRevocadasTest.php tests/Feature/CodigoMfaHasheadoTest.php tests/Feature/RescateDelSegundoFactorTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/MfaEndurecidoTest.php tests/Feature/EsquemaDiagramaTest.php tests/Generador/LaHuellaMfaViajaAlProyectoTest.php'
bash "$S/verificar.sh" mfa-tres-metodos 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Criterios: lock en v1.25.2 con solo los paquetes permitidos; `public/` sin cambios; corte entero; los tres archivos
de test en verde; PHPStan sin errores.

Commit: `git commit --only -- composer.json composer.lock database/migrations/2026_10_17_000001_sesiones_validas_desde_en_microsegundos.php docs/migraciones/2026-10-17-sesiones-validas-desde-en-microsegundos.sql.txt app/Http/Middleware/CerrarSesionesRevocadas.php app/Models/User.php tests/Feature/CerrarSesionesRevocadasTest.php tests/Feature/CodigoMfaHasheadoTest.php tests/Feature/RescateDelSegundoFactorTest.php -m "feat(mfa): sube laravel-muni-mfa a ^1.25 y guarda el corte de sesiones en microsegundos" -m "La 1.24 pasa users.sesiones_validas_desde a entero en microsegundos: en hora local la hora repetida de abril releía el corte una hora antes. Se publica solo la migración de microsegundos (las viejas ya están con otro nombre) y el middleware compara enteros."`

## Tarea 2 — Las tres tablas y el User con passkey y aplicación autenticadora

Archivos: `database/migrations/2026_11_04_000001_agregar_totp_a_users.php`,
`database/migrations/2026_11_04_000002_crear_passkeys.php`,
`database/migrations/2026_11_04_000003_crear_codigos_mfa_recuperacion.php` (nuevos, copia de los stubs),
`app/Models/User.php`, `tests/Feature/EsquemaDiagramaTest.php`, `tests/Feature/MfaTresMetodosAdopcionTest.php` (nuevo).

### 2.1 Test primero

`tests/Feature/MfaTresMetodosAdopcionTest.php` (nuevo; equivalente al de dispositivos `origin/main`, en esta tarea
sin los casos del menú, que llegan en la Tarea 3):

```php
<?php

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Schema;
use Muni\Mfa\Support\SelectorDeMetodos;

/**
 * laravel-muni-mfa 1.24+: con las interfaces en el User, el paquete ofrece
 * passkey, aplicación autenticadora y códigos de recuperación además del
 * código por correo. Sin ellas solo ofrece el correo.
 */
uses(RefreshDatabase::class);

it('trae las tablas y la columna de los tres métodos', function () {
    expect(Schema::hasTable('passkeys'))->toBeTrue()
        ->and(Schema::hasTable('mfa_recovery_codes'))->toBeTrue()
        ->and(Schema::hasColumn('users', 'app_authentication_secret'))->toBeTrue();
});

it('el User implementa las interfaces de passkey y autenticador', function () {
    expect(new User)->toBeInstanceOf(\Filament\Auth\MultiFactor\App\Contracts\HasAppAuthentication::class)
        ->and(new User)->toBeInstanceOf(\Spatie\LaravelPasskeys\Models\Concerns\HasPasskeys::class);
});

it('una cuenta con autenticador ve TOTP y correo; el secreto va cifrado y oculto', function () {
    // Aleatorio en cada corrida: la fuente de tests no guarda una semilla
    // TOTP que alguien pueda reutilizar.
    $secretoTOTP = base64_encode(random_bytes(20));
    $usuario = User::factory()->create();

    $usuario->forceFill([
        'app_authentication_secret' => $secretoTOTP,
    ])->save();

    $crudo = DB::table('users')
        ->where('id', $usuario->id)
        ->value('app_authentication_secret');

    $ids = array_map(
        fn ($metodo) => $metodo->id(),
        app(SelectorDeMetodos::class)->disponibles($usuario->fresh()),
    );

    expect($crudo)->not->toBe($secretoTOTP)
        ->and($usuario->fresh()->toArray())->not->toHaveKey('app_authentication_secret')
        ->and((new User)->getFillable())->not->toContain('app_authentication_secret')
        ->and((new User)->getCasts()['app_authentication_secret'] ?? null)->toBe('encrypted')
        ->and($ids)->toContain('totp')
        ->toContain('email');
});

it('una cuenta sin métodos fuertes sigue entrando solo con correo', function () {
    $ids = array_map(
        fn ($metodo) => $metodo->id(),
        app(SelectorDeMetodos::class)->disponibles(User::factory()->create()),
    );

    expect($ids)->toBe(['email']);
});
```

`tests/Feature/EsquemaDiagramaTest.php:12`: agregar `'app_authentication_secret'` al final de la lista de `users`.

```bash
bash "$S/verificar.sh" mfa-tres-metodos 2 --rojo 'tools/dev/test-aislado.sh mfa_tres_metodos tests/Feature/MfaTresMetodosAdopcionTest.php tests/Feature/EsquemaDiagramaTest.php'
```

### 2.2 Implementación

```bash
V=vendor/muni-graneros/laravel-muni-mfa
cp "$V/database/migrations/agregar_totp_a_users.php.stub" database/migrations/2026_11_04_000001_agregar_totp_a_users.php
cp "$V/database/migrations/crear_passkeys.php.stub" database/migrations/2026_11_04_000002_crear_passkeys.php
cp "$V/database/migrations/crear_codigos_mfa_recuperacion.php.stub" database/migrations/2026_11_04_000003_crear_codigos_mfa_recuperacion.php
```

`app/Models/User.php` (fragmentos literales de dispositivos, commit `a2e411f`):

```php
use Filament\Auth\MultiFactor\App\Concerns\InteractsWithAppAuthentication;
use Filament\Auth\MultiFactor\App\Contracts\HasAppAuthentication;
// … (entre los use existentes, orden alfabético)
use Spatie\LaravelPasskeys\Models\Concerns\HasPasskeys;
use Spatie\LaravelPasskeys\Models\Concerns\InteractsWithPasskeys;

class User extends Authenticatable implements FilamentUser, HasAppAuthentication, HasPasskeys
{
    /** @use HasFactory<UserFactory> */
    use HasFactory, HasRoles, LogsActivity, Notifiable {
        // (bloque existente sin cambios)
        HasRoles::roles as rolesDelPaquete;
    }

    use InteractsWithAppAuthentication;
    use InteractsWithPasskeys;
```

`$hidden` agrega `'app_authentication_secret',` tras `'two_factor_code',`. En `casts()`, tras el de
`sesiones_validas_desde`:

```php
            // El secreto del autenticador (TOTP) nunca en claro. El trait de
            // Filament ya lo castea y lo oculta; declararlo deja la regla a la vista.
            'app_authentication_secret' => 'encrypted',
```

NO va a `$fillable`. No se toca `getActivitylogOptions()` (sigue `logOnly(['name','email'])`: el secreto no entra al
historial).

```bash
bash "$S/verificar.sh" mfa-tres-metodos 2 'tools/dev/test-aislado.sh mfa_tres_metodos tests/Feature/MfaTresMetodosAdopcionTest.php tests/Feature/EsquemaDiagramaTest.php tests/Feature/CerrarSesionesRevocadasTest.php tests/Feature/MfaDelPaqueteTest.php'
bash "$S/verificar.sh" mfa-tres-metodos 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Commit: `git commit --only -- database/migrations/2026_11_04_000001_agregar_totp_a_users.php database/migrations/2026_11_04_000002_crear_passkeys.php database/migrations/2026_11_04_000003_crear_codigos_mfa_recuperacion.php app/Models/User.php tests/Feature/EsquemaDiagramaTest.php tests/Feature/MfaTresMetodosAdopcionTest.php -m "feat(mfa): el User ofrece passkey y aplicación autenticadora" -m "Sin las interfaces el paquete solo ofrece el código por correo. El secreto TOTP se guarda cifrado, oculto y fuera de fillable: en claro sería un segundo factor regalado."`

## Tarea 3 — El menú lleva a «Métodos de verificación» y la política queda escrita en la config

Archivos: `app/Providers/Filament/AdminPanelProvider.php`, `config/muni-mfa.php`,
`tests/Feature/MfaTresMetodosAdopcionTest.php`.

### 3.1 Tests primero

Agregar al final de `tests/Feature/MfaTresMetodosAdopcionTest.php` (y `use Muni\Mfa\Support\MarcaDeVerificacion;`,
`use Spatie\Permission\Models\Role;` arriba):

```php
it('el menú de usuario del panel enlaza a los métodos de verificación', function () {
    config()->set('muni-mfa.enabled', true);
    Role::findOrCreate('super_admin', 'web');
    $admin = User::factory()->create();
    $admin->assignRole('super_admin');

    // La marca del segundo factor es la sesión con el id de quien lo pasó
    // (`MarcaDeVerificacion::marcar()` escribe exactamente esto).
    $this->actingAs($admin)->withSession([MarcaDeVerificacion::CLAVE => (string) $admin->id]);

    $panel = $this->get('/admin')->assertOk()->assertSee(route('mfa.metodos'), false);

    // Carga completa, no «wire:navigate»: la página es de otro layout y sus
    // scripts en línea llevan el nonce de SU respuesta, no el del panel.
    $dom = new DOMDocument;
    $erroresPrevios = libxml_use_internal_errors(true);
    $dom->loadHTML($panel->getContent());
    libxml_clear_errors();
    libxml_use_internal_errors($erroresPrevios);

    $urlMetodos = route('mfa.metodos');
    $enlace = null;

    foreach ($dom->getElementsByTagName('a') as $candidato) {
        if ($candidato->getAttribute('href') === $urlMetodos) {
            $enlace = $candidato;
            break;
        }
    }

    expect($enlace)->not->toBeNull();

    $atributosSpa = [];

    foreach ($enlace->attributes as $atributo) {
        if ($atributo->name === 'wire:navigate' || str_starts_with($atributo->name, 'wire:navigate.')) {
            $atributosSpa[] = $atributo->name;
        }
    }

    expect($atributosSpa)->toBe([]);

    $this->get(route('mfa.metodos'))->assertOk()->assertSee('Métodos de verificación');
});

it('la página de métodos sale con la política de contenido del panel: QR data: y ceremonia contra sí mismo', function () {
    config()->set('muni-mfa.enabled', true);
    $usuario = User::factory()->create();
    $this->actingAs($usuario)->withSession([MarcaDeVerificacion::CLAVE => (string) $usuario->id]);

    $respuesta = $this->get(route('mfa.metodos'))->assertOk();
    $csp = (string) $respuesta->headers->get('Content-Security-Policy');

    expect($csp)->not->toBeEmpty()
        ->and($csp)->toMatch("/img-src[^;]*data:/")
        ->and($csp)->toMatch("/connect-src[^;]*'self'/")
        ->and($respuesta->headers->get('Cache-Control'))->toContain('no-store');
});

it('sin segundo factor la página de métodos no se abre', function () {
    config()->set('muni-mfa.enabled', true);
    $this->actingAs(User::factory()->create());

    // `mfa.verificado` (ExigirMfaVerificado) responde 403, no redirige: con solo
    // la contraseña nadie registra una passkey propia en la cuenta ajena.
    $this->get(route('mfa.metodos'))->assertForbidden();
});

it('una marca de sesión de OTRA cuenta no abre la página de métodos', function () {
    config()->set('muni-mfa.enabled', true);
    $ajena = User::factory()->create();
    $this->actingAs(User::factory()->create())->withSession([MarcaDeVerificacion::CLAVE => (string) $ajena->id]);

    $this->get(route('mfa.metodos'))->assertForbidden();
});

it('la página de métodos pide sesión', function () {
    $this->get(route('mfa.metodos'))->assertRedirect();
    $this->assertGuest();
});

it('la política de métodos y el relying party de WebAuthn quedan escritos en la config del sistema', function () {
    $publicada = require base_path('config/muni-mfa.php');

    expect($publicada)->toHaveKeys(['ofrecer_respaldo', 'metodos_permitidos', 'metodo_minimo', 'webauthn'])
        ->and($publicada['metodos_permitidos'])->toBe(['passkey', 'totp', 'email', 'recuperacion'])
        ->and(config('muni-mfa.webauthn.rp_id'))->toBe(parse_url((string) config('app.url'), PHP_URL_HOST))
        ->and(config('muni-mfa.webauthn.origenes_permitidos'))->toBe([(string) config('app.url')]);
});
```

Nota: si «una marca de sesión de OTRA cuenta» saliera 200, NO se ajusta el test: es un hallazgo del paquete
(`MarcaDeVerificacion::estaVerificada()` debe comparar con el id); detener la tarea y reportarlo.

```bash
bash "$S/verificar.sh" mfa-tres-metodos 3 --rojo 'tools/dev/test-aislado.sh mfa_tres_metodos tests/Feature/MfaTresMetodosAdopcionTest.php'
```

### 3.2 Implementación

`app/Providers/Filament/AdminPanelProvider.php`: `use Filament\Actions\Action;` antes de `use Filament\Enums\ThemeMode;`
(`:24`), y tras `->spa()` (`:86`), literal de dispositivos (commit `9d15914`):

```php
            // Donde cada persona registra su passkey, su autenticador y sus
            // códigos de recuperación (laravel-muni-mfa 1.24): sin este enlace
            // nadie llega a la página. La sirve el paquete, fuera del panel y
            // detrás de `mfa.verificado`.
            ->userMenuItems([
                Action::make('metodos-de-verificacion')
                    ->label('Métodos de verificación')
                    ->icon('heroicon-o-shield-check')
                    ->url(fn (): string => route('mfa.metodos')),
            ])
            // Esa página no es del panel: trae su propio layout y sus scripts
            // en línea llevan el nonce de SU respuesta. Abierta con
            // «wire:navigate» quedaría bajo la CSP de la página anterior y el
            // navegador le bloquearía la ceremonia de la passkey: se carga entera.
            ->spaUrlExceptions(fn (): array => [route('mfa.metodos')])
```

`config/muni-mfa.php`: tras `'enabled' => …` (`:23`), insertar el bloque literal de v1.25.2 (`config/muni-mfa.php:22-46`
del paquete: comentario de «Ofrecer un método de respaldo a las cuentas nuevas», `ofrecer_respaldo`,
`metodos_permitidos`, `metodo_minimo`, `webauthn`), agregando antes de `metodos_permitidos` este comentario:

```php
    /*
    | Métodos que el sistema acepta y el mínimo que exige a cada cuenta
    | (null = cualquiera, incluido el correo). `webauthn.rp_id` es el dominio
    | del sistema: una passkey registrada con otro dominio no sirve acá. Sale de
    | APP_URL; si el sistema se sirve con otro nombre, ajustar APP_URL, nunca a
    | mano con un dominio ajeno.
    */
```

```bash
bash "$S/verificar.sh" mfa-tres-metodos 3 'tools/dev/test-aislado.sh mfa_tres_metodos tests/Feature/MfaTresMetodosAdopcionTest.php tests/Feature/PoliticaDeContenidoTest.php tests/Feature/PantallasAutenticadasSinCacheTest.php tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" mfa-tres-metodos 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Commit: `git commit --only -- app/Providers/Filament/AdminPanelProvider.php config/muni-mfa.php tests/Feature/MfaTresMetodosAdopcionTest.php -m "feat(mfa): el menú de usuario del panel enlaza a «Métodos de verificación»" -m "Sin el enlace nadie llega a la página donde se registran la passkey, el autenticador y los códigos de recuperación. Se excluye del modo SPA: sus scripts en línea necesitan el nonce de su propia respuesta. La política de métodos y el relying party quedan escritos en la config publicada."`

## Tarea 4 — Respaldo para las cuentas nuevas, sin romper tests ni E2E

Archivos: `database/migrations/2026_11_12_000001_agregar_respaldo_ofrecido_a_users.php` (nuevo, copia del stub),
`tests/Feature/MfaRespaldoCuentaNuevaAdopcionTest.php` (nuevo), `tests/Feature/EsquemaDiagramaTest.php`,
`e2e/tests/auth.setup.ts`; y solo si la suite lo exige, los tests que fijen el destino tras verificar.

### 4.1 Test primero

`tests/Feature/MfaRespaldoCuentaNuevaAdopcionTest.php` (literal de dispositivos `origin/main`; las funciones
auxiliares llevan prefijo propio para no chocar con otras globales de Pest):

```php
<?php

declare(strict_types=1);

use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Schema;
use Livewire\Features\SupportTesting\Testable;
use Muni\Mfa\Livewire\VerificarMfa;
use Muni\Mfa\Support\CodigoPendiente;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Spatie\Permission\Models\Role;

use function Pest\Livewire\livewire;

/**
 * laravel-muni-mfa 1.25: una cuenta NUEVA que solo tiene el correo pasa una
 * vez, tras verificar, por «Agrega un método de respaldo» (opcional). Las
 * cuentas que ya existían quedan marcadas por la migración y no la ven.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    Role::findOrCreate('super_admin', 'web');
    config()->set('muni-mfa.enabled', true);
    config()->set('muni-mfa.show_code', false);
    Notification::fake();
});

/**
 * Entra con la cuenta, deja un código vigente conocido y lo verifica en la
 * pantalla del paquete, como lo haría la persona desde su correo.
 */
function respaldoVerificarPorCorreo(User $usuario): Testable
{
    // Desde la base: tras una verificación el paquete borra el código, y un
    // modelo en memoria con la huella vieja no se guardaría (no está «sucio»).
    $usuario = $usuario->fresh();
    $usuario->forceFill([
        'two_factor_code' => CodigoPendiente::huella($usuario, '123456'),
        'two_factor_expires_at' => now()->addHours(2),
    ])->save();

    test()->actingAs($usuario);
    session()->forget(MarcaDeVerificacion::CLAVE);

    return livewire(VerificarMfa::class)->set('code', '123456')->call('verificar')->assertHasNoErrors();
}

function respaldoCuentaConPanel(): User
{
    $usuario = User::factory()->create();
    $usuario->assignRole('super_admin');

    return $usuario;
}

it('la migración deja la columna del respaldo ofrecido en users', function () {
    expect(Schema::hasColumn('users', 'mfa_respaldo_ofrecido_en'))->toBeTrue();
});

it('una cuenta nueva sin métodos fuertes pasa una sola vez por el respaldo', function () {
    $usuario = respaldoCuentaConPanel();

    expect($usuario->fresh()->mfa_respaldo_ofrecido_en)->toBeNull();

    respaldoVerificarPorCorreo($usuario)->assertRedirect(route('mfa.respaldo'));

    expect($usuario->fresh()->mfa_respaldo_ofrecido_en)->not->toBeNull();

    // La segunda vez ya se le ofreció: va a donde iba siempre.
    $segunda = respaldoVerificarPorCorreo($usuario);
    $segunda->assertRedirect();

    expect($segunda->effects['redirect'])->not->toBe(route('mfa.respaldo'));
});

it('una cuenta que ya tenía la marca va directo al destino normal', function () {
    $usuario = respaldoCuentaConPanel();
    $usuario->forceFill(['mfa_respaldo_ofrecido_en' => now()->subDay()])->save();

    $respuesta = respaldoVerificarPorCorreo($usuario);
    $respuesta->assertRedirect();

    expect($respuesta->effects['redirect'])->not->toBe(route('mfa.respaldo'));
});

it('sin segundo factor la pantalla del respaldo no se abre', function () {
    $this->actingAs(respaldoCuentaConPanel());

    // Desde ahí se registran passkey y autenticador: con solo la contraseña
    // nadie agrega un método propio a la cuenta ajena.
    $this->get(route('mfa.respaldo'))->assertForbidden();
});

it('la pantalla del respaldo pide sesión', function () {
    $this->get(route('mfa.respaldo'))->assertRedirect();
    $this->assertGuest();
});
```

`tests/Feature/EsquemaDiagramaTest.php:12`: agregar `'mfa_respaldo_ofrecido_en'` al final de la lista de `users`.

```bash
bash "$S/verificar.sh" mfa-tres-metodos 4 --rojo 'tools/dev/test-aislado.sh mfa_tres_metodos tests/Feature/MfaRespaldoCuentaNuevaAdopcionTest.php tests/Feature/EsquemaDiagramaTest.php'
```

### 4.2 Implementación

```bash
cp vendor/muni-graneros/laravel-muni-mfa/database/migrations/agregar_respaldo_ofrecido_a_users.php.stub database/migrations/2026_11_12_000001_agregar_respaldo_ofrecido_a_users.php
```

`e2e/tests/auth.setup.ts`: DENTRO del `if` de `:24` (para que el podador de KraftDo, que borra ese bloque entero con
`/\n  \/\/ Si redirige a verificar-mfa.*?\n  }\n/s`, también se lleve esto), tras el `for` de las casillas (`:39-42`):

```ts
    // laravel-muni-mfa 1.25: la cuenta de pruebas se siembra DESPUÉS de la
    // migración que marca a las cuentas existentes, así que es «nueva» y pasa
    // una vez por «Agrega un método de respaldo». Es opcional: se salta como
    // lo haría la persona.
    await page.waitForURL(
      (url) => url.pathname.endsWith('/mfa/respaldo') || (url.pathname.includes('/admin') && !url.pathname.endsWith('/login')),
      { timeout: 20_000 },
    );
    if (new URL(page.url()).pathname.endsWith('/mfa/respaldo')) {
      await page.getByRole('button', { name: 'Ahora no, continuar' }).click();
    }
```

Suite completa para ver si algún test fija el destino tras verificar:

```bash
bash "$S/verificar.sh" mfa-tres-metodos 4 'tools/dev/test-aislado.sh mfa_tres_metodos'
```

Si un test cae porque ahora aterriza en `/mfa/respaldo`, se sella SOLO esa cuenta en ese test, como en producción
(patrón de discapacidad `origin/main:tests/Feature/AuthRedirectTest.php:22-29`):
`DB::table('users')->where('id', $usuario->getKey())->update(['mfa_respaldo_ofrecido_en' => now()]);`.
No se cambia `UserFactory` ni `RolesSeeder` (las cuentas nuevas DEBEN ver la oferta) ni se apaga `ofrecer_respaldo`.

```bash
bash "$S/verificar.sh" mfa-tres-metodos 4 'cd e2e && { test -d node_modules || npm ci --ignore-scripts --no-audit --no-fund; } && npm run typecheck'
```

(Es `make typecheck` sin docker: `Makefile:70-71`.)

Commit: `git commit --only -- database/migrations/2026_11_12_000001_agregar_respaldo_ofrecido_a_users.php tests/Feature/MfaRespaldoCuentaNuevaAdopcionTest.php tests/Feature/EsquemaDiagramaTest.php e2e/tests/auth.setup.ts <tests sellados, si hubo> -m "feat(mfa): las cuentas nuevas ven una vez la oferta de un método de respaldo" -m "laravel-muni-mfa 1.25 desvía a /mfa/respaldo a la cuenta nueva que solo tiene el correo. La migración marca a las existentes. El E2E salta la oferta con «Ahora no, continuar», como lo haría la persona."`

## Tarea 5 — El proyecto generado trae los tres métodos, y KraftDo sigue sin nada del MFA de Graneros

Archivos: `tests/Generador/LosTresMetodosMfaViajanAlProyectoTest.php` (nuevo),
`tests/Generador/LaHuellaMfaViajaAlProyectoTest.php`, `tools/retirar-segundo-factor-de-graneros.php`,
`tests/Generador/ElKraftdoNaceSinNadaDelSegundoFactorDeGranerosTest.php`,
`tests/Generador/ElPodadorQuitaLosTresMetodosTest.php` (nuevo), `CHANGELOG.md`.

### 5.1 Tests primero

`tests/Generador/LaHuellaMfaViajaAlProyectoTest.php:21-25`, agregar al dataset:

```php
    'migración de microsegundos' => ['database/migrations/2026_10_17_000001_sesiones_validas_desde_en_microsegundos.php'],
    'SQL de microsegundos' => ['docs/migraciones/2026-10-17-sesiones-validas-desde-en-microsegundos.sql.txt'],
```

`tests/Generador/LosTresMetodosMfaViajanAlProyectoTest.php` (nuevo; genera un proyecto muni de verdad, como
`ElKraftdoNaceSinNadaDelSegundoFactorDeGranerosTest`):

```php
<?php

declare(strict_types=1);

use Generador\Operaciones\Exclusiones;
use Symfony\Component\Process\Process;
use Tests\Support\TemporalesPorPrueba;

/**
 * Todo sistema municipal nuevo nace de la copia del árbol base: passkey,
 * aplicación autenticadora y códigos de recuperación llegan solo si viajan las
 * cuatro migraciones, el User con sus interfaces y el enlace del menú. Es un
 * test DEL GENERADOR (no viaja): corre `bin/scaffold new` de verdad, con
 * `--frontend=livewire` para no depender de composer ni de tokens.
 */
const PREFIJO_TEMPORAL_TRES_METODOS = 'scaffold-tres-metodos-';

const MIGRACIONES_TRES_METODOS = [
    'database/migrations/2026_11_04_000001_agregar_totp_a_users.php',
    'database/migrations/2026_11_04_000002_crear_passkeys.php',
    'database/migrations/2026_11_04_000003_crear_codigos_mfa_recuperacion.php',
    'database/migrations/2026_11_12_000001_agregar_respaldo_ofrecido_a_users.php',
];

/**
 * @return array{codigo: int, salida: string, ruta: string}
 */
function tresMetodosProyectoMuni(): array
{
    static $generado = null;

    if ($generado === null) {
        $base = sys_get_temp_dir().'/'.PREFIJO_TEMPORAL_TRES_METODOS.bin2hex(random_bytes(4));
        mkdir($base, 0o755, true);
        // Se limpia al final del proceso: el proyecto se genera una sola vez
        // para todos los casos de este archivo.
        register_shutdown_function(fn () => TemporalesPorPrueba::limpiar(PREFIJO_TEMPORAL_TRES_METODOS));
        TemporalesPorPrueba::registrar(PREFIJO_TEMPORAL_TRES_METODOS, $base);

        $proceso = new Process(
            [PHP_BINARY, base_path('bin/scaffold'), 'new', 'm-tres', $base, '--shared=muni', '--frontend=livewire', '--port=8949', '--no-up', '--no-git', '--no-assets'],
            base_path(),
            null,
            null,
            600,
        );
        $codigo = $proceso->run();
        $generado = [
            'codigo' => $codigo,
            'salida' => $proceso->getOutput()."\n".$proceso->getErrorOutput(),
            'ruta' => $base.'/m-tres',
        ];
    }

    return $generado;
}

it('el generador no deja afuera ninguna de las cuatro migraciones', function (string $migracion) {
    expect(file_exists(base_path($migracion)))->toBeTrue("{$migracion} no existe en el scaffold")
        ->and(Exclusiones::delArbolBase()->dejaAfuera($migracion))->toBeFalse("el generador excluye {$migracion}");
})->with(MIGRACIONES_TRES_METODOS);

it('el proyecto municipal generado trae las cuatro migraciones', function () {
    $r = tresMetodosProyectoMuni();
    expect($r['codigo'])->toBe(0, $r['salida']);

    foreach (MIGRACIONES_TRES_METODOS as $migracion) {
        expect(is_file($r['ruta'].'/'.$migracion))->toBeTrue("falta {$migracion} en el proyecto generado");
    }
});

it('el User del proyecto generado ofrece passkey y autenticador con el secreto cifrado y oculto', function () {
    $r = tresMetodosProyectoMuni();
    expect($r['codigo'])->toBe(0, $r['salida']);

    $user = (string) file_get_contents($r['ruta'].'/app/Models/User.php');

    expect($user)->toContain('implements FilamentUser, HasAppAuthentication, HasPasskeys')
        ->and($user)->toContain('use InteractsWithAppAuthentication;')
        ->and($user)->toContain('use InteractsWithPasskeys;')
        ->and($user)->toContain("'app_authentication_secret' => 'encrypted'")
        ->and($user)->toContain("'sesiones_validas_desde' => 'integer'")
        ->and(preg_match("/protected \\\$hidden = \[[^\]]*'app_authentication_secret'/s", $user))->toBe(1)
        ->and(preg_match("/protected \\\$fillable = \[[^\]]*'app_authentication_secret'/s", $user))->toBe(0);
});

it('el panel del proyecto generado enlaza a los métodos y los saca del modo SPA', function () {
    $r = tresMetodosProyectoMuni();
    expect($r['codigo'])->toBe(0, $r['salida']);

    $panel = (string) file_get_contents($r['ruta'].'/app/Providers/Filament/AdminPanelProvider.php');

    expect($panel)->toContain("Action::make('metodos-de-verificacion')")
        ->and($panel)->toContain("->url(fn (): string => route('mfa.metodos'))")
        ->and($panel)->toContain("->spaUrlExceptions(fn (): array => [route('mfa.metodos')])");
});
```

`tests/Generador/ElPodadorQuitaLosTresMetodosTest.php` (nuevo; corre el podador sobre COPIAS de los archivos reales):

```php
<?php

declare(strict_types=1);

use Illuminate\Support\Facades\File;
use Symfony\Component\Process\Process;
use Tests\Support\TemporalesPorPrueba;

/**
 * Un proyecto `--shared=kraftdo` no instala laravel-muni-mfa ni, por lo tanto,
 * spatie/laravel-passkeys: si el User siguiera implementando `HasPasskeys` el
 * proyecto no arrancaría, y si el panel siguiera enlazando a `mfa.metodos`
 * cada página daría 500 (la ruta no existe). El podador los quita de los
 * archivos REALES del scaffold, y lo que queda sigue siendo PHP válido.
 */
const PREFIJO_TEMPORAL_PODADOR_TRES_METODOS = 'scaffold-podador-tres-metodos-';

afterEach(function () {
    TemporalesPorPrueba::limpiar(PREFIJO_TEMPORAL_PODADOR_TRES_METODOS);
});

function podadorTresMetodosSobreCopia(): string
{
    $dir = sys_get_temp_dir().'/'.PREFIJO_TEMPORAL_PODADOR_TRES_METODOS.bin2hex(random_bytes(4));
    TemporalesPorPrueba::registrar(PREFIJO_TEMPORAL_PODADOR_TRES_METODOS, $dir);

    foreach (['app/Models/User.php', 'app/Providers/Filament/AdminPanelProvider.php'] as $archivo) {
        File::ensureDirectoryExists(dirname($dir.'/'.$archivo));
        File::copy(base_path($archivo), $dir.'/'.$archivo);
    }

    $proceso = new Process([
        PHP_BINARY,
        '-r',
        'require $argv[1]; echo retirarElSegundoFactorDeGraneros($argv[2]);',
        base_path('tools/retirar-segundo-factor-de-graneros.php'),
        $dir,
    ]);
    $proceso->setTimeout(60);
    expect($proceso->run())->toBe(0, $proceso->getOutput().$proceso->getErrorOutput());

    return $dir;
}

it('el User podado no nombra passkeys ni el autenticador y sigue compilando', function () {
    $dir = podadorTresMetodosSobreCopia();
    $user = (string) file_get_contents($dir.'/app/Models/User.php');

    expect($user)->not->toContain('LaravelPasskeys')
        ->and($user)->not->toContain('HasPasskeys')
        ->and($user)->not->toContain('HasAppAuthentication')
        ->and($user)->not->toContain('InteractsWithAppAuthentication')
        ->and($user)->toContain('class User extends Authenticatable implements FilamentUser')
        ->and((new Process([PHP_BINARY, '-l', $dir.'/app/Models/User.php']))->mustRun()->isSuccessful())->toBeTrue();
});

it('el panel podado no enlaza a una ruta del paquete que no existe y sigue compilando', function () {
    $dir = podadorTresMetodosSobreCopia();
    $panel = (string) file_get_contents($dir.'/app/Providers/Filament/AdminPanelProvider.php');

    expect($panel)->not->toContain('mfa.metodos')
        ->and($panel)->not->toContain('metodos-de-verificacion')
        ->and($panel)->not->toContain('use Filament\\Actions\\Action;')
        ->and($panel)->toContain('->spa()')
        ->and((new Process([PHP_BINARY, '-l', $dir.'/app/Providers/Filament/AdminPanelProvider.php']))->mustRun()->isSuccessful())->toBeTrue();
});
```

`tests/Generador/ElKraftdoNaceSinNadaDelSegundoFactorDeGranerosTest.php:87`: el patrón del candado pasa a

```php
            if (preg_match("/Muni\\\\Mfa|MarcaDeVerificacion|conSegundoFactorSuperado|'mfa'|mfa\\.verify|mfa\\.metodos|mfa\\.respaldo|LaravelPasskeys|HasAppAuthentication|verificar-mfa|CodigoDeAcceso|two_factor_verified/", $codigo) === 1) {
```

```bash
bash "$S/verificar.sh" mfa-tres-metodos 5 --rojo 'tools/dev/test-aislado.sh mfa_tres_metodos tests/Generador/ElPodadorQuitaLosTresMetodosTest.php tests/Generador/ElKraftdoNaceSinNadaDelSegundoFactorDeGranerosTest.php'
```

(Los de `LosTresMetodosMfaViajanAlProyectoTest` y `LaHuellaMfaViajaAlProyectoTest` ya pasan si las Tareas 1-4 están
hechas: son el candado de que siga así. Correrlos igual en el verde.)

### 5.2 Implementación

`tools/retirar-segundo-factor-de-graneros.php`, en `$reglas` (`:45-60`), agregar:

```php
        // laravel-muni-mfa 1.24+: el User ofrece passkey (spatie/laravel-passkeys,
        // que llega con el paquete y se va con él) y aplicación autenticadora.
        // Sin el paquete, `HasPasskeys` no existe y el proyecto no arranca.
        'app/Models/User.php' => [
            ['/^use Filament\\\\Auth\\\\MultiFactor\\\\App\\\\(?:Concerns\\\\InteractsWithAppAuthentication|Contracts\\\\HasAppAuthentication);\n/m', ''],
            ['/^use Spatie\\\\LaravelPasskeys\\\\Models\\\\Concerns\\\\(?:HasPasskeys|InteractsWithPasskeys);\n/m', ''],
            ['/implements FilamentUser, HasAppAuthentication, HasPasskeys/', 'implements FilamentUser'],
            ['/\n    use InteractsWithAppAuthentication;\n    use InteractsWithPasskeys;\n/', ''],
        ],
```

y la entrada existente de `'app/Providers/Filament/AdminPanelProvider.php'` (`:46`) pasa a:

```php
        'app/Providers/Filament/AdminPanelProvider.php' => [
            ["/\n\s*'mfa',(?=\n\s*\])/", ''],
            // El enlace a «Métodos de verificación» apunta a una ruta del paquete:
            // sin él, `route('mfa.metodos')` revienta cada página del panel.
            ["/\n[ \t]*\/\/ Donde cada persona registra su passkey.*?->spaUrlExceptions\(fn \(\): array => \[route\('mfa\.metodos'\)\]\)/s", ''],
            ['/^use Filament\\\\Actions\\\\Action;\n/m', ''],
        ],
```

(La última regla es segura porque `AdminPanelProvider` no usa `Action` para nada más: comprobar con
`grep -n 'Action::' app/Providers/Filament/AdminPanelProvider.php` → una sola línea, la del menú.)

`CHANGELOG.md`, bajo `## Sin publicar`, sección nueva `### Segundo factor`:

```markdown
### Segundo factor

- **Los sistemas nuevos nacen con passkey, aplicación autenticadora y códigos de recuperación** (`laravel-muni-mfa`
  `^1.25`, `app/Models/User.php`, `AdminPanelProvider`, cuatro migraciones del paquete). Hasta ahora el único
  segundo factor era el código por correo: el día que el correo se cae, nadie entra. El menú de usuario lleva a
  «Métodos de verificación» (`/mfa/metodos`, exige el segundo factor ya pasado) y la cuenta nueva ve una vez la
  oferta de un método de respaldo (`/mfa/respaldo`, opcional). El secreto TOTP va cifrado y oculto. El corte de
  sesiones del rescate pasa a microsegundos (migración `2026_10_17_000001`): en hora local, la hora repetida de abril
  lo releía una hora antes. Un proyecto KraftDo sigue naciendo sin nada de esto. Los sistemas ya generados lo
  adoptan aparte, como dispositivos, paginaweb y discapacidad.
```

```bash
bash "$S/verificar.sh" mfa-tres-metodos 5 'tools/dev/test-aislado.sh mfa_tres_metodos tests/Generador/ElPodadorQuitaLosTresMetodosTest.php tests/Generador/ElPodadorQuitaElAliasMfaEnTodasSusFormasTest.php tests/Generador/ElKraftdoNaceSinNadaDelSegundoFactorDeGranerosTest.php tests/Generador/LosTresMetodosMfaViajanAlProyectoTest.php tests/Generador/LaHuellaMfaViajaAlProyectoTest.php tests/Generador/ElSegundoFactorSigueLaEntidadTest.php tests/Generador/LosTemporalesSonPorPruebaTest.php'
bash "$S/verificar.sh" mfa-tres-metodos 5 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Commit: `git commit --only -- tests/Generador/LosTresMetodosMfaViajanAlProyectoTest.php tests/Generador/LaHuellaMfaViajaAlProyectoTest.php tests/Generador/ElPodadorQuitaLosTresMetodosTest.php tests/Generador/ElKraftdoNaceSinNadaDelSegundoFactorDeGranerosTest.php tools/retirar-segundo-factor-de-graneros.php CHANGELOG.md -m "test(generador): el proyecto municipal nace con los tres métodos y KraftDo sin ellos" -m "El podador de KraftDo no conocía HasPasskeys ni el enlace a mfa.metodos: el proyecto KraftDo no arrancaría (spatie/laravel-passkeys se va con el paquete) y el panel daría 500. Se extienden el podador y su candado."`

## Verificación final

```bash
bash "$S/verificar.sh" mfa-tres-metodos final 'tools/dev/test-aislado.sh mfa_tres_metodos'
bash "$S/verificar.sh" mfa-tres-metodos final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" mfa-tres-metodos final './vendor/bin/pint --test'
bash "$S/verificar.sh" mfa-tres-metodos final 'test -z "$(git status --porcelain -- public/)"'
bash "$S/verificar.sh" mfa-tres-metodos final 'red-team-fuzzer --base origin/develop .'
bash "$S/verificar.sh" mfa-tres-metodos final 'universal-pattern-detector --with-semgrep --base origin/develop .'
```

Criterios de aceptación:

1. `composer.lock` en `muni-graneros/laravel-muni-mfa v1.25.2`; solo cambian los paquetes de la lista de 1.2.
2. `public/` sin cambios; ningún archivo de `public/` en los commits.
3. Suite completa, PHPStan nivel 8 y Pint en verde; escáneres sin hallazgo alto (salida 1 = se corrige).
4. Las cinco migraciones nuevas son copia byte a byte de los stubs de v1.25.2
   (`cmp vendor/muni-graneros/laravel-muni-mfa/database/migrations/<stub> database/migrations/<archivo>`).
5. `tests/Generador/LosTresMetodosMfaViajanAlProyectoTest.php` y `ElKraftdoNaceSinNadaDelSegundoFactorDeGranerosTest.php`
   en verde: el proyecto muni trae migraciones, User y menú; el KraftDo no trae nada de eso.
6. Cinco commits locales, en español, Conventional Commits, sin `Co-Authored-By` ni ninguna atribución a una IA.

## Lo que nunca se afloja

- El secreto TOTP (`app_authentication_secret`) va con cast `encrypted`, en `$hidden`, fuera de `$fillable` y fuera
  del historial de actividad. Ningún test, log ni fixture guarda una semilla fija (se genera con `random_bytes`).
- `/mfa/metodos` y `/mfa/respaldo` exigen sesión (`auth`) y el segundo factor ya superado (`mfa.verificado` → 403).
  Ningún test se «arregla» quitando ese middleware ni sembrando la marca donde el caso prueba su ausencia.
- La marca de sesión del segundo factor es el id de la cuenta (`MarcaDeVerificacion::CLAVE => (string) $id`), nunca
  `true`; una marca con el id de otra cuenta no abre nada.
- Las rutas nuevas salen con la CSP del panel (`AddCspHeaders:PoliticaDelPanel` desde `muni-mfa.middleware`), con
  `img-src data:` y `connect-src 'self'`, y con `no-store`. No se agregan CDN ni dominios de terceros.
- `ofrecer_respaldo` queda encendido; las cuentas nuevas del sistema ven la oferta. No se apaga para que pasen tests.
- No se publica `--tag=muni-mfa-migrations` entero ni se borra/renombra una migración existente.
- `rp_id` sale de `APP_URL`; nunca un dominio escrito a mano.

## Fuera de alcance

- Los sistemas ya generados (dispositivos, paginaweb, discapacidad ya lo tienen; el resto lo adopta en su repo).
- La app de terreno (`presets/terreno`, Inertia): sigue solo con el código por correo.
- `e2e/manual/capturas.spec.ts` y `demo.config.mjs` (no resuelven el segundo factor hoy; no se tocan).
- Pruebas de la ceremonia WebAuthn con autenticador virtual en navegador.
- Push, PR, merge, tag y despliegue. El worktree ajeno `/tmp/ai-worktrees/scaffold-mfa-125`.

PLAN_LISTO
