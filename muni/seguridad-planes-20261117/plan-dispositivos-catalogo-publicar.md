# Plan: Dispositivos — publicar un APK en el catálogo en un paso (`catalogo:publicar`, workflow de la isla y consulta de la versión vigente)

Slug: `catalogo-publicar`. Repo: `dispositivos-graneros`. Base: `71477c3e1f873285e31e0d6b8082b31e961dd0c3` (`origin/develop` al 17-nov 06:45, 17 commits adelante de `main`). **La rama se crea desde `origin/develop`**, nunca desde `main` ni desde el checkout principal: `feature/claude-catalogo-publicar-20261117`, en el worktree `/tmp/ai-worktrees/dispositivos-catalogo-publicar` (Tarea 0). **Orden: este plan va PRIMERO**; el de `seguridad-graneros` (`apk-en-un-paso`) dispara el workflow y consulta el endpoint que nacen acá, y no sirve hasta que esto esté en `main` y desplegado. Diseño de origen: bloque B de `diseno-terreno-pruebas-actualizacion-monitoreo.md`.

## Diagnóstico

Leído con `git show` en `origin/develop` (`71477c3`; todas las citas archivo:línea son de ese commit), en la API de GitHub y en el VPS (solo lectura). Entre `main` (`2675d40`) y `develop` no cambia nada de `app/`, `routes/`, `config/`, `database/`, `composer.lock`, `tools/dev/` ni `ci.yml`; sí `tests/Feature/RutasPublicasTest.php`, `.github/workflows/desplegar.yml`, `README-despliegue.md`, el manual del administrador, el `Dockerfile` y varios candados de despliegue.

- **Publicar es manual.** Desde el 16-nov el panel es público (login, segundo factor y sesión acotada; ya no hace falta la VPN), pero la única entrada al catálogo es la acción «subir» del panel (`app/Filament/Resources/VersionDeAplicacionResource/Pages/ListVersionesDeAplicacion.php:28-49`): alguien baja el APK de la release de seguridad-graneros a su equipo y lo sube con `FileUpload`. No existe comando ni workflow (`app/Console/Commands/` tiene siete comandos, ninguno del catálogo).
- **La reja ya existe y es reutilizable.** `app/Services/Catalogo/PublicadorDeVersiones.php:29-94`: `publicar(Aplicacion, string $rutaDelArchivo, User $por, ?string $notas)` comprueba paquete (`:38`), huella del certificado (`:42`), no depurable (`:46`) y versionCode creciente bajo candado (`:54-59`), guarda en el disco `almacen`, crea la fila en `Canal::Piloto` (`:82`) y escribe la bitácora (`:86-90`). `promover()` (`:96-116`) exige otra persona si `catalogo-cuatro-ojos` está activo (`:102`). Nada de eso se toca.
- **`publicar()` exige un `User` autor** y `versiones_de_aplicacion.subida_por` es obligatoria (`database/migrations/2026_10_01_000001_create_catalogo_tables.php:32`). Un proceso automático necesita una cuenta. `users` solo exige `name`, `email` y `password` (`database/migrations/0001_01_01_000000_create_users_table.php:16-19`); el acceso al panel es por rol o permiso (`app/Models/User.php:70-77`): una cuenta sin roles no entra.
- **`LectorDeApk` no verifica la firma criptográfica** (`app/Support/Apk/LectorDeApk.php:14-16`, lo dice su propio comentario): lee la huella del certificado. La verificación de firma está en `apk.yml` de seguridad-graneros (`apksigner verify`) y en Android al instalar. En el VPS no hay `apksigner` ni `gh`; sí `curl`, `jq` y `sha256sum` (comprobado).
- **La isla ya tiene runner y patrón de despliegue.** `.github/workflows/desplegar.yml:179-216`: job en `[self-hosted, despliegue]`, `environment: produccion`, grupo de concurrencia `despliegue-dispositivos-graneros`; el contenedor es `dispositivos-graneros-app-frankenphp` (`:518`) y artisan se corre como `www-data` (`:715`). En `develop` el job de despliegue además recrea `app` y `worker` cuando cambia el `.env` materializado (`:667-700`): por eso el workflow nuevo comparte su grupo de concurrencia (una copia en `/tmp` del contenedor no sobrevive a un recambio).
- **El repo no puede leer las releases de seguridad-graneros.** Son dos repos privados de la misma cuenta de usuario; el `GITHUB_TOKEN` de una corrida solo alcanza su propio repo. Secretos de este repo hoy: solo `COMPOSER_GH_TOKEN`. Hace falta un token de solo lectura (paso manual del dueño, abajo).
- **Dos fuentes de verdad para la versión.** El catálogo tiene `aplicaciones.version_minima` (`app/Models/Aplicacion.php:21`, usada en `app/Http/Controllers/Catalogo/UltimaVersionController.php:53` para marcar `obligatoria`) y sus canales; seguridad-graneros tiene `TERRENO_VERSION_VIGENTE` y `TERRENO_VERSION_MINIMA` en su `.env`. La única consulta del catálogo (`routes/catalogo.php`, `catalogo.ultima`) exige token de dispositivo: un sistema no puede preguntar «qué está en estable».
- **Candado de rutas públicas.** `tests/Feature/RutasPublicasTest.php:46-60` lista EXACTAMENTE las rutas sin login (`rutasSinLogin()`, `:15-44`, descarta las que llevan `auth`, `Authenticate` o `AutenticarDispositivo`, y el método `HEAD`); una ruta pública nueva tiene que sumarse ahí. Desde el 16-nov el Caddy de la isla publica el sitio completo, panel incluido, y ya no hay matcher `@publico` ni filtro por red (`:62-93` lo exige así): lo único que decide qué se pide sin sesión es Laravel, y la ruta nueva no necesita ningún cambio en Caddy.
- **Environment sin protección.** `produccion` existe sin reglas (`protection_rules: []`), y la cuenta es de usuario en plan gratuito con repos privados: la API responde 403 «Upgrade to GitHub Pro» a rulesets y a protección de ramas. El único colaborador con escritura es el dueño (`muni-graneros`). El control de la segunda persona vive en el producto (`promover()`), no en GitHub.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- Los tests se corren con `tools/dev/test-aislado.sh catalogo_publicar <archivos>` (contenedor desechable y base propia; es el arnés del repo, `tools/dev/test-aislado.sh:1-38`; lo que necesita está en la Tarea 0). Nunca `make test` ni `php artisan test` desde un worktree. PHPStan y Pint se corren en el host (PHP 8.4, el `vendor/` exige ≥ 8.4.1), como en el CI (`.github/workflows/ci.yml:139` y `:142`, que usa `--memory-limit=1G`): `./vendor/bin/pint --test` y `./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`.
- Cada verificación se registra con `bash "$S/verificar.sh" catalogo-publicar <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código.
- Los tests se copian TAL CUAL. No se edita un test para que pase. Los `->skip(fn () => sinBashParaPublicarApk(), …)` son el patrón del repo para guiones bash y se conservan; no se agrega ningún otro `skip` ni `todo`.
- No se lee ni se modifica `.env` (el arnés crea uno VACÍO en el worktree si falta: es suyo y está en `.gitignore`). No se toca `vendor/` ni el arnés. No se levanta, reinicia ni detiene ningún contenedor del stack; no se corre `composer install` ni `composer update`. No se usa `git fetch`, `rebase`, `reset` ni `stash`. Nada se ejecuta contra GitHub, el VPS ni el Docker de la isla: ni `gh`, ni `ssh`, ni disparar workflows.
- Commits: uno por tarea, en español, Conventional Commits, sin atribución a ninguna IA, con `git commit --only -- <rutas>` (archivos nuevos: antes `git add -- <esas rutas>`).
- Si algo resulta imposible, se escribe `.superpowers/minimax/catalogo-publicar/bloqueo.md` con el error literal y se detiene esa tarea.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: el comando es una segunda puerta de entrada al mismo servicio que ya usa el panel (`PublicadorDeVersiones`), el endpoint es una lectura de dos columnas y el workflow es un guion; no hay tres casos concretos ni un acoplamiento probado. Lo que importa es justamente NO duplicar la reja: por eso el comando delega en el servicio existente en vez de introducir otra abstracción.

## Tarea 0: preparación del worktree y del arnés (sin código, sin commit)

Los pasos 0.1 a 0.3 los hace el ARQUITECTO antes de sellar y de lanzar al constructor. El constructor solo ejecuta el paso 0.4 (comprobar) y no crea ramas, no copia `vendor/` y no levanta contenedores; si 0.4 falla, escribe `bloqueo.md` y se detiene.

Qué necesita `tools/dev/test-aislado.sh` desde un worktree (leído en `origin/develop`, 152 líneas):

- **Prefijo `dispositivos-graneros`**, deducido del `container_name` de `docker-compose.yml` del propio worktree (`:69`).
- **`dispositivos-graneros-app-mariadb` CORRIENDO** (`:70`, `:77`): crea ahí la base `sistema_def_catalogo_publicar_test` con el root del contenedor (`:120-124`), lee de su entorno el usuario y la clave (`:104-105`) y de él saca la red, `dispositivos-graneros_dispositivos-graneros_network` (`:78`).
- **`dispositivos-graneros-app-redis` CORRIENDO** en esa red (los tests usan `REDIS_HOST=redis`, bases 14 y 15; `:138`).
- **`dispositivos-graneros-app-frankenphp` EXISTENTE** (corriendo o detenido): solo se le pregunta qué imagen usa (`:74`), que es `dispositivos-graneros-app:latest` (local, 586 MB, PHP 8.5.9). Si el contenedor no existe, se fuerza con `TEST_AISLADO_IMAGEN=dispositivos-graneros-app:latest`. El worker no hace falta.
- **`vendor/` propio en el worktree.** El arnés solo toma prestado el del checkout principal si los `composer.lock` son idénticos (`:81-93`), y hoy NO lo son: el principal está en `bugfix/claude-correo-en-log-2026-10-29`, 57 commits detrás de `develop`. El worktree `/tmp/ai-worktrees/dispositivos-secretos-recrean` sí tiene el `composer.lock` de `origin/develop` y un `vendor/` que coincide con él (216 paquetes, sin enlaces simbólicos de path repos): se copia de ahí, sin `composer install` ni token.
- **`public/build/`**: el worktree no lo compila; el arnés monta en solo lectura el del checkout principal (`:97-100`). Sirve: `vite.config.js`, `resources/js`, `resources/css` y `package.json` no difieren entre el principal y `origin/develop`.
- Cada corrida lanza UN contenedor desechable (`docker run --rm`, PHP con `memory_limit=1G`, sin `--parallel`).

**0.1 — worktree y rama desde `origin/develop` (arquitecto):**

```bash
R=/home/cesar/Dev/muni/dispositivos-graneros
WT=/tmp/ai-worktrees/dispositivos-catalogo-publicar
test "$(git -C "$R" rev-parse origin/develop)" = 71477c3e1f873285e31e0d6b8082b31e961dd0c3
test ! -e "$WT"
git -C "$R" worktree add -b feature/claude-catalogo-publicar-20261117 "$WT" 71477c3e1f873285e31e0d6b8082b31e961dd0c3
test "$(git -C "$WT" rev-parse --show-toplevel)" = "$WT"
test "$(git -C "$WT" rev-parse HEAD)" = 71477c3e1f873285e31e0d6b8082b31e961dd0c3
```

Si `origin/develop` ya no es ese commit, se detiene acá: hay que releer el diff y volver a poner el plan al día antes de sellar.

**0.2 — `vendor/` (arquitecto; 372 MB de disco, sin red):**

```bash
ORIGEN=/tmp/ai-worktrees/dispositivos-secretos-recrean
cmp -s "$ORIGEN/composer.lock" "$WT/composer.lock"
git -C "$WT" diff --quiet 71477c3e1f873285e31e0d6b8082b31e961dd0c3 -- composer.lock
cp -a "$ORIGEN/vendor" "$WT/vendor"
test -f "$WT/vendor/autoload.php"
```

Si el `cmp` falla o ese worktree ya no existe, NO se copia el `vendor/` de otra rama: se instala dentro de la imagen del stack con el token de Composer (lo hace el arquitecto, no el constructor).

**0.3 — stack de pruebas arriba (arquitecto; solo si no lo está):**

```bash
docker ps --format '{{.Names}}' | grep -c -E '^dispositivos-graneros-app-(mariadb|redis)$'
```

Tiene que imprimir `2`. Si no, desde el checkout principal y sin tocar nada más: `env -C /home/cesar/Dev/muni/dispositivos-graneros docker compose up -d db redis` (unos 225 MiB: MariaDB ~220, Redis ~5; topes 1 GiB y 256 MiB). Si además falta el contenedor `dispositivos-graneros-app-frankenphp`, exportar `TEST_AISLADO_IMAGEN=dispositivos-graneros-app:latest` en la terminal del constructor en vez de levantar `app` (~220 MiB).

**0.4 — comprobación (constructor; la única parte suya de esta tarea):**

```bash
bash "$S/verificar.sh" catalogo-publicar 0 'test "$(git rev-parse --show-toplevel)" = /tmp/ai-worktrees/dispositivos-catalogo-publicar && test "$(git merge-base HEAD 71477c3e1f873285e31e0d6b8082b31e961dd0c3)" = 71477c3e1f873285e31e0d6b8082b31e961dd0c3 && test -f vendor/autoload.php && git diff --quiet 71477c3e1f873285e31e0d6b8082b31e961dd0c3 -- composer.lock'
bash "$S/verificar.sh" catalogo-publicar 0 'test "$(docker inspect -f "{{.State.Running}}" dispositivos-graneros-app-mariadb dispositivos-graneros-app-redis | sort -u)" = true && docker image inspect dispositivos-graneros-app:latest > /dev/null'
bash "$S/verificar.sh" catalogo-publicar 0 'tools/dev/test-aislado.sh catalogo_publicar tests/Feature/RutasPublicasTest.php'
```

La tercera prueba el arnés de punta a punta sobre la base, antes de escribir nada: tiene que salir en verde. Esta tarea no cambia ningún archivo versionado y **no lleva commit**.

## Tarea 1: `catalogo:publicar`, la puerta sin panel al mismo publicador

**Archivos:**

- Nuevo: `tests/Feature/Catalogo/ComandoPublicarTest.php`
- Nuevo: `app/Console/Commands/PublicarEnCatalogo.php`
- Modificar: `config/catalogo.php` (una clave nueva)

**Paso 1 — el test, completo (crear `tests/Feature/Catalogo/ComandoPublicarTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Enums\Canal;
use App\Models\Aplicacion;
use App\Models\User;
use App\Models\VersionDeAplicacion;
use App\Services\Catalogo\ApkRechazado;
use App\Services\Catalogo\PublicadorDeVersiones;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Storage;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

/*
 * `catalogo:publicar`: el camino sin panel para dejar un APK en el catálogo.
 *
 * Lo ejecuta el workflow `publicar-apk.yml` dentro de la isla, con el APK que
 * bajó de la release de seguridad-graneros. Tres garantías:
 *
 *  - pasa por el MISMO `PublicadorDeVersiones::publicar()` del panel (paquete,
 *    huella del certificado, no depurable, versionCode creciente) y además
 *    exige el SHA-256 que publicó la release;
 *  - entra SIEMPRE en piloto: el comando no sabe promover;
 *  - el autor es una cuenta de servicio sin roles ni contraseña conocida, así
 *    que por la regla de cuatro ojos ningún humano «se aprueba a sí mismo» y
 *    la promoción a estable sigue siendo de otra persona, en el panel.
 */
function apkDeFixture(string $nombre): string
{
    $ruta = (string) tempnam(sys_get_temp_dir(), 'apk');
    copy(base_path("tests/Fixtures/apk/{$nombre}"), $ruta);

    return $ruta;
}

beforeEach(function () {
    Storage::fake('almacen');

    $this->aplicacion = Aplicacion::factory()->create([
        'huella_certificado' => trim((string) file_get_contents(base_path('tests/Fixtures/apk/huella-clave-a.txt'))),
    ]);
});

it('publica en piloto con la cuenta de servicio y lo deja en la bitácora', function () {
    $ruta = apkDeFixture('terreno-10100.apk');
    $sha = (string) hash_file('sha256', $ruta);

    $this->artisan('catalogo:publicar', ['paquete' => $this->aplicacion->paquete, 'archivo' => $ruta, '--sha256' => $sha, '--notas' => 'Release v1.1.0'])
        ->expectsOutputToContain('PILOTO')
        ->assertSuccessful();

    $version = VersionDeAplicacion::query()->sole();
    $servicio = User::query()->where('email', config('catalogo.publicacion_automatica.correo'))->sole();

    expect($version->canal)->toBe(Canal::Piloto)
        ->and($version->version_code)->toBe(10100)
        ->and($version->sha256)->toBe($sha)
        ->and($version->notas)->toBe('Release v1.1.0')
        ->and($version->subida_por)->toBe($servicio->id)
        ->and($version->promovida_por)->toBeNull();
    Storage::disk('almacen')->assertExists($version->ruta);

    $registro = DB::table('activity_log')->where('log_name', 'catalogo')->orderByDesc('id')->first();
    expect($registro?->description)->toBe('versión publicada en piloto')
        ->and((int) $registro?->causer_id)->toBe($servicio->id);
});

it('nunca deja nada en estable: los teléfonos del canal estable no la ven', function () {
    $ruta = apkDeFixture('terreno-10100.apk');

    $this->artisan('catalogo:publicar', ['paquete' => $this->aplicacion->paquete, 'archivo' => $ruta, '--sha256' => hash_file('sha256', $ruta)])
        ->assertSuccessful();

    expect($this->aplicacion->versionVigentePara(Canal::Estable))->toBeNull()
        ->and($this->aplicacion->versionVigentePara(Canal::Piloto)?->version_code)->toBe(10100);
});

it('rechaza un archivo cuyo SHA-256 no es el anunciado, sin publicar nada', function () {
    $ruta = apkDeFixture('terreno-10100.apk');

    $this->artisan('catalogo:publicar', ['paquete' => $this->aplicacion->paquete, 'archivo' => $ruta, '--sha256' => str_repeat('a', 64)])
        ->expectsOutputToContain('SHA-256')
        ->assertFailed();

    expect(VersionDeAplicacion::query()->count())->toBe(0)
        ->and(Storage::disk('almacen')->allFiles())->toBe([]);
});

it('exige el SHA-256 y que tenga forma de SHA-256', function (?string $sha) {
    $ruta = apkDeFixture('terreno-10100.apk');
    $argumentos = ['paquete' => $this->aplicacion->paquete, 'archivo' => $ruta];
    if ($sha !== null) {
        $argumentos['--sha256'] = $sha;
    }

    $this->artisan('catalogo:publicar', $argumentos)->assertFailed();

    expect(VersionDeAplicacion::query()->count())->toBe(0);
})->with([
    'sin la opción' => [null],
    'vacío' => [''],
    'corto' => ['abc123'],
    'con otros caracteres' => [str_repeat('z', 64)],
]);

it('acepta el SHA-256 en mayúsculas', function () {
    $ruta = apkDeFixture('terreno-10100.apk');

    $this->artisan('catalogo:publicar', ['paquete' => $this->aplicacion->paquete, 'archivo' => $ruta, '--sha256' => strtoupper((string) hash_file('sha256', $ruta))])
        ->assertSuccessful();
});

it('pasa por la misma reja del panel', function (string $archivo) {
    $ruta = apkDeFixture($archivo);

    $this->artisan('catalogo:publicar', ['paquete' => $this->aplicacion->paquete, 'archivo' => $ruta, '--sha256' => hash_file('sha256', $ruta)])
        ->expectsOutputToContain('APK rechazado')
        ->assertFailed();

    expect(VersionDeAplicacion::query()->count())->toBe(0)
        ->and(Storage::disk('almacen')->allFiles())->toBe([]);
})->with([
    'otra app' => ['otra-app.apk'],
    'otra clave' => ['terreno-otra-clave.apk'],
    'depuración' => ['terreno-depurable.apk'],
    'sin firmar' => ['terreno-sin-firmar.apk'],
]);

it('rechaza un versionCode que no es mayor que el último publicado', function () {
    $nueva = apkDeFixture('terreno-10101.apk');
    $vieja = apkDeFixture('terreno-10100.apk');

    $this->artisan('catalogo:publicar', ['paquete' => $this->aplicacion->paquete, 'archivo' => $nueva, '--sha256' => hash_file('sha256', $nueva)])->assertSuccessful();
    $this->artisan('catalogo:publicar', ['paquete' => $this->aplicacion->paquete, 'archivo' => $vieja, '--sha256' => hash_file('sha256', $vieja)])
        ->expectsOutputToContain('no es mayor')
        ->assertFailed();

    expect(VersionDeAplicacion::query()->count())->toBe(1);
});

it('falla con un paquete que no está en el catálogo o un archivo que no existe', function (string $paquete, string $archivo) {
    $this->artisan('catalogo:publicar', ['paquete' => $paquete, 'archivo' => $archivo, '--sha256' => str_repeat('a', 64)])
        ->assertFailed();

    expect(VersionDeAplicacion::query()->count())->toBe(0)
        ->and(User::query()->where('email', config('catalogo.publicacion_automatica.correo'))->exists())->toBeFalse();
})->with([
    'paquete desconocido' => ['cl.ejemplo.noexiste', base_path('tests/Fixtures/apk/terreno-10100.apk')],
    'archivo inexistente' => ['cl.graneros.seguridad.terreno', '/tmp/no-existe-'.'x.apk'],
]);

it('rechaza un archivo más grande que el máximo del catálogo', function () {
    config(['catalogo.tamano_maximo_apk_kb' => 1]);
    $ruta = apkDeFixture('terreno-10100.apk');

    $this->artisan('catalogo:publicar', ['paquete' => $this->aplicacion->paquete, 'archivo' => $ruta, '--sha256' => hash_file('sha256', $ruta)])
        ->expectsOutputToContain('máximo')
        ->assertFailed();

    expect(VersionDeAplicacion::query()->count())->toBe(0);
});

it('la cuenta de servicio es una sola, sin roles y sin contraseña conocida', function () {
    foreach (['terreno-10100.apk', 'terreno-10101.apk'] as $archivo) {
        $ruta = apkDeFixture($archivo);
        $this->artisan('catalogo:publicar', ['paquete' => $this->aplicacion->paquete, 'archivo' => $ruta, '--sha256' => hash_file('sha256', $ruta)])->assertSuccessful();
    }

    $servicio = User::query()->where('email', config('catalogo.publicacion_automatica.correo'))->sole();

    expect(User::query()->count())->toBe(1)
        ->and($servicio->name)->toBe(config('catalogo.publicacion_automatica.nombre'))
        ->and($servicio->roles()->count())->toBe(0)
        ->and($servicio->getAllPermissions()->count())->toBe(0)
        ->and($servicio->email_verified_at)->toBeNull()
        ->and(Hash::check('password', (string) $servicio->getAuthPassword()))->toBeFalse()
        ->and(Hash::check('', (string) $servicio->getAuthPassword()))->toBeFalse()
        ->and(str_ends_with((string) $servicio->email, '.invalid'))->toBeTrue();
});

it('la promoción sigue siendo humana y de otra persona', function () {
    Feature::activate('catalogo-cuatro-ojos');
    $ruta = apkDeFixture('terreno-10100.apk');
    $this->artisan('catalogo:publicar', ['paquete' => $this->aplicacion->paquete, 'archivo' => $ruta, '--sha256' => hash_file('sha256', $ruta)])->assertSuccessful();

    $version = VersionDeAplicacion::query()->sole();
    $servicio = User::query()->where('email', config('catalogo.publicacion_automatica.correo'))->sole();
    $publicador = app(PublicadorDeVersiones::class);

    expect(fn () => $publicador->promover($version, $servicio))->toThrow(ApkRechazado::class, 'otra persona');
    expect($version->refresh()->canal)->toBe(Canal::Piloto);

    $publicador->promover($version, User::factory()->create());
    expect($version->refresh()->canal)->toBe(Canal::Estable);
});

it('el comando no ofrece ninguna forma de promover', function () {
    $definicion = Illuminate\Support\Facades\Artisan::all()['catalogo:publicar']->getDefinition();

    expect(array_keys($definicion->getArguments()))->toBe(['paquete', 'archivo'])
        ->and(array_keys(array_diff_key($definicion->getOptions(), array_flip(['help', 'silent', 'quiet', 'verbose', 'version', 'ansi', 'no-ansi', 'no-interaction', 'env']))))->toBe(['sha256', 'notas']);
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" catalogo-publicar 1 --rojo 'tools/dev/test-aislado.sh catalogo_publicar tests/Feature/Catalogo/ComandoPublicarTest.php'
```

**Paso 3 — implementación.**

En `config/catalogo.php`, antes de `'tamano_maximo_apk_kb'`:

```php
    /*
    | La cuenta que figura como autora de lo que publica `catalogo:publicar`
    | (el workflow de la isla). La crea el comando la primera vez, sin roles y
    | con una contraseña aleatoria que nadie conoce. El dominio `.invalid` no
    | existe (RFC 2606): no hay casilla a la que mandar una recuperación.
    */
    'publicacion_automatica' => [
        'nombre' => 'Publicación automática',
        'correo' => 'publicacion-automatica@dispositivos.invalid',
    ],
```

Crear `app/Console/Commands/PublicarEnCatalogo.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use App\Models\Aplicacion;
use App\Models\User;
use App\Services\Catalogo\ApkRechazado;
use App\Services\Catalogo\PublicadorDeVersiones;
use Illuminate\Console\Command;
use Illuminate\Support\Str;

/**
 * Publica un APK en el canal PILOTO del catálogo, sin panel.
 *
 * Lo corre el workflow `publicar-apk.yml` dentro de la isla, con el APK firmado
 * que bajó de la release de seguridad-graneros. No hay otra reja que la del
 * panel: llama al mismo `PublicadorDeVersiones::publicar()` (paquete, huella del
 * certificado, no depurable, versionCode creciente) y antes exige que el archivo
 * tenga el SHA-256 que publicó la release.
 *
 * Nunca promueve: piloto → estable lo hace otra persona en el panel. El autor es
 * una cuenta de servicio sin roles ni contraseña conocida (config
 * `catalogo.publicacion_automatica`); con cuatro ojos encendido, esa cuenta
 * tampoco podría promover lo que subió.
 *
 *   php artisan catalogo:publicar cl.graneros.seguridad.terreno /tmp/x.apk --sha256=<64 hex>
 */
class PublicarEnCatalogo extends Command
{
    protected $signature = 'catalogo:publicar
        {paquete : Paquete de la aplicación, tal como está en el catálogo}
        {archivo : Ruta del APK (dentro del contenedor)}
        {--sha256= : SHA-256 que publicó la release (64 hexadecimales). Obligatorio}
        {--notas= : Notas de la versión}';

    protected $description = 'Publica un APK en el canal PILOTO del catálogo con la misma reja del panel. Nunca promueve a estable.';

    public function handle(PublicadorDeVersiones $publicador): int
    {
        $paquete = (string) $this->argument('paquete');
        $archivo = (string) $this->argument('archivo');
        $anunciado = strtolower(trim((string) $this->option('sha256')));
        $notas = trim((string) $this->option('notas'));

        if (preg_match('/^[0-9a-f]{64}$/', $anunciado) !== 1) {
            $this->error('Falta --sha256 o no es un SHA-256 (64 hexadecimales): sin él no se publica.');

            return self::FAILURE;
        }

        if (! is_file($archivo) || ! is_readable($archivo)) {
            $this->error('No existe el archivo o no se puede leer.');

            return self::FAILURE;
        }

        $maximo = (int) config('catalogo.tamano_maximo_apk_kb', 153_600) * 1024;
        if ((int) filesize($archivo) > $maximo) {
            $this->error('El archivo supera el tamaño máximo de un APK del catálogo.');

            return self::FAILURE;
        }

        if (! hash_equals($anunciado, (string) hash_file('sha256', $archivo))) {
            $this->error('El SHA-256 del archivo no es el anunciado: no es el APK de la release. No se publicó nada.');

            return self::FAILURE;
        }

        $aplicacion = Aplicacion::query()->where('paquete', $paquete)->first();
        if ($aplicacion === null) {
            $this->error("«{$paquete}» no está en el catálogo. La aplicación se crea en el panel, con su huella de certificado.");

            return self::FAILURE;
        }

        try {
            $version = $publicador->publicar($aplicacion, $archivo, self::cuentaDeServicio(), $notas === '' ? null : Str::limit($notas, 1000, ''));
        } catch (ApkRechazado $rechazo) {
            $this->error('APK rechazado: '.$rechazo->getMessage());

            return self::FAILURE;
        }

        $this->line("Publicada en PILOTO: {$aplicacion->paquete} {$version->version_name} ({$version->version_code}), SHA-256 {$version->sha256}.");
        $this->line('La promoción a estable la hace otra persona, en el panel.');

        return self::SUCCESS;
    }

    /**
     * La cuenta que figura como autora. Sin roles (no entra a ningún panel) y
     * con una contraseña aleatoria que nadie conoce; su correo es de un dominio
     * `.invalid`, así que tampoco se puede recuperar por correo.
     */
    private static function cuentaDeServicio(): User
    {
        return User::query()->firstOrCreate(
            ['email' => (string) config('catalogo.publicacion_automatica.correo')],
            ['name' => (string) config('catalogo.publicacion_automatica.nombre'), 'password' => Str::random(64)],
        );
    }
}
```

No se toca `PublicadorDeVersiones`, `LectorDeApk`, el panel ni las policies. Si PHPStan nivel 8 pide un tipo más preciso, se ajusta dentro del comando sin cambiar su comportamiento ni su firma.

**Paso 4 — verde y commit:**

```bash
bash "$S/verificar.sh" catalogo-publicar 1 'tools/dev/test-aislado.sh catalogo_publicar tests/Feature/Catalogo/ComandoPublicarTest.php tests/Feature/Catalogo/PublicadorDeVersionesTest.php tests/Feature/Catalogo/PanelDeVersionesTest.php tests/Feature/ConsoleCommandsTest.php'
bash "$S/verificar.sh" catalogo-publicar 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Console/Commands/PublicarEnCatalogo.php'
```

Commit: `feat(catalogo): comando catalogo:publicar, que deja un APK en piloto con la misma reja del panel`.

## Tarea 2: `GET /catalogo/v1/apps/{paquete}/vigente`, la versión estable y la mínima para quien no es un teléfono

**Archivos:**

- Nuevo: `tests/Feature/Catalogo/VersionVigenteTest.php`
- Nuevo: `app/Http/Controllers/Catalogo/VersionVigenteController.php`
- Modificar: `routes/catalogo.php` (una ruta)
- Modificar: `tests/Feature/RutasPublicasTest.php` (una línea en la lista de rutas sin login)

**Paso 1 — el test, completo (crear `tests/Feature/Catalogo/VersionVigenteTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Models\Aplicacion;
use App\Models\VersionDeAplicacion;
use Illuminate\Foundation\Testing\RefreshDatabase;

uses(RefreshDatabase::class);

/*
 * `GET /catalogo/v1/apps/{paquete}/vigente`: qué versión está en ESTABLE y cuál
 * es la mínima exigida, para quien no es un teléfono.
 *
 * Lo consulta el workflow `sincronizar-apk-vps.yml` de seguridad-graneros antes
 * de ofrecer una versión por su canal propio: el catálogo es la única fuente de
 * verdad de «qué versión está aprobada». Es público a propósito (el runner de la
 * otra isla no tiene token de dispositivo) y por eso entrega solo números y el
 * SHA-256: nada de enlaces de descarga, rutas, notas ni personas.
 */
beforeEach(function () {
    $this->aplicacion = Aplicacion::factory()->create(['version_minima' => 10100]);
});

it('entrega la versión estable más alta y la mínima exigida, sin sesión ni token', function () {
    VersionDeAplicacion::factory()->estable()->create(['aplicacion_id' => $this->aplicacion->id, 'version_code' => 10100, 'version_name' => '1.1.0']);
    $estable = VersionDeAplicacion::factory()->estable()->create(['aplicacion_id' => $this->aplicacion->id, 'version_code' => 10101, 'version_name' => '1.1.1']);
    // Hay una más nueva, pero sigue en piloto: no cuenta.
    VersionDeAplicacion::factory()->create(['aplicacion_id' => $this->aplicacion->id, 'version_code' => 10200, 'version_name' => '1.2.0']);

    $this->getJson('/catalogo/v1/apps/cl.graneros.seguridad.terreno/vigente')
        ->assertOk()
        ->assertExactJson([
            'paquete' => 'cl.graneros.seguridad.terreno',
            'version_minima' => 10100,
            'estable' => [
                'version_code' => 10101,
                'version_name' => '1.1.1',
                'sha256' => $estable->sha256,
                'tamano' => $estable->tamano,
            ],
        ])
        ->assertHeader('Cache-Control', 'no-store, private');
});

it('sin ninguna versión en estable lo dice con un nulo', function () {
    VersionDeAplicacion::factory()->create(['aplicacion_id' => $this->aplicacion->id, 'version_code' => 10200]);

    $this->getJson('/catalogo/v1/apps/cl.graneros.seguridad.terreno/vigente')
        ->assertOk()
        ->assertExactJson(['paquete' => 'cl.graneros.seguridad.terreno', 'version_minima' => 10100, 'estable' => null]);
});

it('una aplicación que no está en el catálogo es un 404', function () {
    $this->getJson('/catalogo/v1/apps/cl.ejemplo.noexiste/vigente')->assertNotFound();
});

it('no acepta nada que no tenga forma de paquete', function (string $paquete) {
    $this->get('/catalogo/v1/apps/'.$paquete.'/vigente')->assertNotFound();
})->with(['..%2F..%2Fetc', 'TERRENO', 'terreno', '1.2.3']);

it('tiene tope de consultas por IP', function () {
    $ruta = collect(app('router')->getRoutes()->getRoutes())->first(fn ($r) => $r->getName() === 'catalogo.vigente');

    expect($ruta)->not->toBeNull()
        ->and($ruta->gatherMiddleware())->toContain('throttle:30,1')
        ->and($ruta->methods())->toBe(['GET', 'HEAD']);
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" catalogo-publicar 2 --rojo 'tools/dev/test-aislado.sh catalogo_publicar tests/Feature/Catalogo/VersionVigenteTest.php'
```

**Paso 3 — implementación.**

Crear `app/Http/Controllers/Catalogo/VersionVigenteController.php`:

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Catalogo;

use App\Enums\Canal;
use App\Models\Aplicacion;
use Illuminate\Http\JsonResponse;

/**
 * Qué versión está en ESTABLE y cuál es la mínima exigida (spec «APK en un
 * paso», 2026-11-17).
 *
 * Para sistemas, no para teléfonos: el workflow de seguridad-graneros lo
 * consulta antes de ofrecer una versión por su canal propio. Público a
 * propósito, y por eso solo números y el SHA-256: sin enlace de descarga, sin
 * ruta, sin notas, sin quién subió ni quién promovió.
 */
final class VersionVigenteController
{
    public function __invoke(string $paquete): JsonResponse
    {
        $aplicacion = Aplicacion::query()->where('paquete', $paquete)->first();

        if ($aplicacion === null) {
            return response()->json(['message' => 'Esa aplicación no está en el catálogo.'], 404)
                ->header('Cache-Control', 'no-store, private');
        }

        $estable = $aplicacion->versionVigentePara(Canal::Estable);

        return response()->json([
            'paquete' => $aplicacion->paquete,
            'version_minima' => $aplicacion->version_minima,
            'estable' => $estable === null ? null : [
                'version_code' => $estable->version_code,
                'version_name' => $estable->version_name,
                'sha256' => $estable->sha256,
                'tamano' => $estable->tamano,
            ],
        ])->header('Cache-Control', 'no-store, private');
    }
}
```

En `routes/catalogo.php`, importar el controlador y agregar, después de la ruta `catalogo.ultima`:

```php
// Para sistemas, no para teléfonos: sin token de dispositivo, solo números y
// el SHA-256 (nada descargable). Tope por IP.
Route::get('/apps/{paquete}/vigente', VersionVigenteController::class)
    ->middleware('throttle:30,1')
    ->where('paquete', '[a-z][a-z0-9_]*(\.[a-z][a-z0-9_]*)+')
    ->name('catalogo.vigente');
```

En `tests/Feature/RutasPublicasTest.php`, en la lista de «las rutas que no exigen login son exactamente las conocidas», (`:46-60`) agregar la línea `'GET catalogo/v1/apps/{paquete}/vigente',` entre `'GET /',` (`:48`) y `'GET catalogo/v1/descargas/{version}',` (`:49`): la lista se compara ordenada con `sort()`. Es el único cambio permitido en ese archivo; no se toca el test del bloque de Caddy (`:62-93`) ni el comentario de cabecera.

Por qué es pública y por qué no es un riesgo: lo que entrega (versionCode, nombre de versión, SHA-256 y tamaño de la versión estable, y la mínima) ya lo recibe cualquier teléfono inscrito y no permite descargar nada (la descarga sigue exigiendo URL firmada). No recibe datos del cliente más que el paquete, validado por expresión regular en la ruta. No registra consultas de dispositivo.

**Paso 4 — verde y commit:**

```bash
bash "$S/verificar.sh" catalogo-publicar 2 'tools/dev/test-aislado.sh catalogo_publicar tests/Feature/Catalogo tests/Feature/RutasPublicasTest.php'
```

Commit: `feat(catalogo): consulta pública de la versión estable y la mínima exigida de una aplicación`.

## Tarea 3: workflow `publicar-apk.yml` en la isla

**Archivos:**

- Nuevo: `tests/Unit/WorkflowPublicarApkTest.php`
- Nuevo: `.github/workflows/publicar-apk.yml`

**Paso 1 — el test, completo (crear `tests/Unit/WorkflowPublicarApkTest.php`):**

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/**
 * Candados sobre `.github/workflows/publicar-apk.yml`.
 *
 * Ese workflow corre en el runner de la isla `app-dispositivos` y deja un APK
 * al alcance de los teléfonos del canal piloto. No hay ambiente de ensayo: lo
 * que se puede probar sin producción se prueba acá, leyendo el YAML y
 * ejecutando sus guiones con un `docker` falso.
 */
function flujoDePublicarApk(): array
{
    return Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/publicar-apk.yml');
}

/** @return array<string, mixed> */
function pasoDePublicarApk(string $nombre): array
{
    foreach (flujoDePublicarApk()['jobs']['publicar']['steps'] as $paso) {
        if (($paso['name'] ?? '') === $nombre) {
            return $paso;
        }
    }

    throw new RuntimeException("no está el paso «{$nombre}»");
}

function sinBashParaPublicarApk(): bool
{
    return (new Process(['sh', '-c', 'command -v bash']))->run() !== 0;
}

/**
 * Ejecuta el guion de un paso con bash, como Actions, con un `docker` falso que
 * anota cada llamada (y lo que recibe por la entrada estándar).
 *
 * @param  array<string, string>  $entorno
 * @return array{codigo: int, salida: string, docker: string, entorno: string, resumen: string}
 */
function correrPasoDePublicarApk(string $nombre, array $entorno, string $fallaSi = '^$'): array
{
    $dir = sys_get_temp_dir().'/publicar-apk-'.bin2hex(random_bytes(4));
    mkdir("$dir/bin", 0777, true);
    file_put_contents("$dir/paso.sh", (string) pasoDePublicarApk($nombre)['run']);
    file_put_contents("$dir/bin/docker", <<<SH
#!/bin/bash
echo "docker \$*" >> '$dir/docker.log'
if echo "\$*" | grep -qE '$fallaSi'; then exit 1; fi
case "\$*" in *"cat > "*) echo "entrada: \$(cat | sha256sum | cut -d' ' -f1)" >> '$dir/docker.log' ;; esac
exit 0
SH);
    chmod("$dir/bin/docker", 0755);

    $proceso = new Process(['bash', '--noprofile', '--norc', '-eo', 'pipefail', "$dir/paso.sh"], $dir, $entorno + [
        'PATH' => "$dir/bin:".getenv('PATH'),
        'GITHUB_ENV' => "$dir/entorno",
        'GITHUB_STEP_SUMMARY' => "$dir/resumen",
        'GITHUB_RUN_ID' => '777',
    ]);
    $proceso->setTimeout(30)->run();

    $resultado = [
        'codigo' => (int) $proceso->getExitCode(),
        'salida' => $proceso->getOutput().$proceso->getErrorOutput(),
        'docker' => (string) @file_get_contents("$dir/docker.log"),
        'entorno' => (string) @file_get_contents("$dir/entorno"),
        'resumen' => (string) @file_get_contents("$dir/resumen"),
    ];
    (new Process(['rm', '-rf', $dir]))->run();

    return $resultado;
}

it('solo se lanza a mano o por API, con la etiqueta obligatoria', function (): void {
    $flujo = flujoDePublicarApk();
    $disparos = $flujo['on'] ?? $flujo[true];

    expect(array_keys($disparos))->toBe(['workflow_dispatch'])
        ->and($disparos['workflow_dispatch']['inputs']['etiqueta']['required'] ?? false)->toBeTrue()
        ->and(array_keys($disparos['workflow_dispatch']['inputs']))->toBe(['etiqueta', 'notas']);
});

it('corre solo desde main, en el runner de la isla, tras el environment de producción y con permiso de solo lectura', function (): void {
    $flujo = flujoDePublicarApk();
    $job = $flujo['jobs']['publicar'];

    expect($flujo['permissions'])->toBe(['contents' => 'read'])
        ->and($job['permissions'])->toBe(['contents' => 'read'])
        ->and($job['runs-on'])->toBe(['self-hosted', 'despliegue'])
        ->and($job['environment'])->toBe('produccion')
        ->and((string) $job['if'])->toContain("github.ref == 'refs/heads/main'")->toContain("vars.RUTA_DESPLIEGUE != ''")
        ->and(array_keys($flujo['jobs']))->toBe(['publicar']);
});

it('no publica a mitad de un despliegue: comparte su grupo de concurrencia y no cancela', function (): void {
    $despliegue = Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/desplegar.yml');
    $job = flujoDePublicarApk()['jobs']['publicar'];

    expect($job['concurrency']['group'])->toBe($despliegue['jobs']['desplegar']['concurrency']['group'])
        ->and($job['concurrency']['cancel-in-progress'])->toBeFalse();
});

it('ninguna entrada se interpola en un guion: llegan por el entorno', function (): void {
    $job = flujoDePublicarApk()['jobs']['publicar'];

    foreach ($job['steps'] as $paso) {
        expect((string) ($paso['run'] ?? ''))->not->toContain('${{');
        expect($paso)->not->toHaveKey('uses');
    }

    expect($job['env']['ETIQUETA'])->toBe('${{ github.event.inputs.etiqueta }}')
        ->and($job['env']['NOTAS'])->toBe('${{ github.event.inputs.notas }}')
        // De dónde se baja y qué aplicación es: dato de servidor, no una entrada.
        ->and($job['env']['REPO_ORIGEN'])->toBe('muni-graneros/seguridad-graneros')
        ->and($job['env']['PAQUETE'])->toBe('cl.graneros.seguridad.terreno');
});

it('el token de la otra isla solo lo ve el paso que descarga, y nunca va por argv ni al log', function (): void {
    $job = flujoDePublicarApk()['jobs']['publicar'];
    $conToken = [];
    foreach ($job['steps'] as $paso) {
        if (str_contains(json_encode($paso['env'] ?? []) ?: '', 'secrets.')) {
            $conToken[] = $paso['name'];
        }
    }
    $descarga = (string) pasoDePublicarApk('Descargar el APK firmado y comprobar su SHA-256')['run'];

    expect($conToken)->toBe(['Descargar el APK firmado y comprobar su SHA-256'])
        ->and(json_encode($job['env']) ?: '')->not->toContain('secrets.')
        ->and($descarga)->toContain('--config -')
        ->and($descarga)->not->toMatch('/echo[^\n]*\$\{?TOKEN_ORIGEN/')
        ->and($descarga)->not->toMatch('/-H\s+"Authorization/')
        ->and($descarga)->toContain('https://api.github.com/repos/${REPO_ORIGEN}/releases/tags/${ETIQUETA}');
});

it('compara el SHA-256 y el tamaño con los de la release antes de entregar nada al catálogo', function (): void {
    $nombres = array_map(static fn (array $p): string => (string) $p['name'], flujoDePublicarApk()['jobs']['publicar']['steps']);
    $descarga = (string) pasoDePublicarApk('Descargar el APK firmado y comprobar su SHA-256')['run'];

    expect($nombres)->toBe(['Validar la etiqueta', 'Descargar el APK firmado y comprobar su SHA-256', 'Publicar en el catálogo (piloto)', 'Borrar la copia de trabajo'])
        ->and($descarga)->toContain('sha256sum')
        ->and($descarga)->toContain('"$SHA_PUBLICADO" != "$SHA_DESCARGADO"')
        ->and($descarga)->toContain('"$TAMANO_RELEASE" != "$TAMANO_DESCARGADO"')
        ->and($descarga)->toContain('--max-filesize')
        ->and(pasoDePublicarApk('Borrar la copia de trabajo')['if'])->toBe('always()');
});

it('solo publica en piloto: no hay nada que promueva', function (): void {
    $guiones = implode("\n", array_map(static fn (array $p): string => (string) ($p['run'] ?? ''), flujoDePublicarApk()['jobs']['publicar']['steps']));

    expect(preg_match_all('/php artisan (\S+)/', $guiones, $comandos))->toBe(1)
        ->and($comandos[1])->toBe(['catalogo:publicar'])
        ->and($guiones)->not->toContain('tinker')
        ->and($guiones)->not->toContain('promover(');
});

it('valida la etiqueta y deduce el versionCode', function (string $etiqueta, ?string $codigo): void {
    $r = correrPasoDePublicarApk('Validar la etiqueta', ['ETIQUETA' => $etiqueta]);

    if ($codigo === null) {
        expect($r['codigo'])->not->toBe(0)->and($r['entorno'])->toBe('');

        return;
    }

    expect($r['codigo'])->toBe(0, $r['salida'])->and($r['entorno'])->toContain("CODIGO_VERSION={$codigo}\n");
})->skip(fn (): bool => sinBashParaPublicarApk(), 'sin bash en este entorno')->with([
    'v1.3.7' => ['v1.3.7', '10307'],
    'v12.0.1' => ['v12.0.1', '120001'],
    'sin la v' => ['1.3.7', null],
    'dos partes' => ['v1.3', null],
    'con un comando pegado' => ['v1.3.7; rm -rf /', null],
    'parche de tres cifras' => ['v1.3.100', null],
    'cero' => ['v0.0.0', null],
    'con cero a la izquierda' => ['v01.2.3', null],
]);

it('entrega el archivo por la entrada estándar, publica con el SHA-256 de la release y borra la copia', function (): void {
    $trabajo = sys_get_temp_dir().'/apk-trabajo-'.bin2hex(random_bytes(4));
    mkdir($trabajo);
    file_put_contents("$trabajo/terreno-graneros-1.3.7.apk", 'contenido-del-apk');

    $r = correrPasoDePublicarApk('Publicar en el catálogo (piloto)', [
        'ETIQUETA' => 'v1.3.7', 'NOTAS' => '', 'LANZADO_POR' => 'muni-graneros', 'PAQUETE' => 'cl.graneros.seguridad.terreno',
        'CONTENEDOR' => 'dispositivos-graneros-app-frankenphp', 'CODIGO_VERSION' => '10307', 'TRABAJO' => $trabajo,
        'APK' => 'terreno-graneros-1.3.7.apk', 'SHA_PUBLICADO' => str_repeat('a', 64),
    ]);
    (new Process(['rm', '-rf', $trabajo]))->run();

    $lineas = explode("\n", trim($r['docker']));

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($lineas[0])->toStartWith('docker exec -i --user www-data dispositivos-graneros-app-frankenphp sh -c umask 077; cat > "$1" sh /tmp/publicar-10307-777.apk')
        ->and($lineas[1])->toBe('entrada: '.hash('sha256', 'contenido-del-apk'))
        ->and($lineas[2])->toBe('docker exec --user www-data dispositivos-graneros-app-frankenphp php artisan catalogo:publicar cl.graneros.seguridad.terreno /tmp/publicar-10307-777.apk --sha256='.str_repeat('a', 64).' --notas=Release v1.3.7 de seguridad-graneros (corrida 777, lanzada por muni-graneros).')
        ->and($lineas[3])->toBe('docker exec --user www-data dispositivos-graneros-app-frankenphp rm -f /tmp/publicar-10307-777.apk')
        ->and($lineas)->toHaveCount(4)
        ->and($r['resumen'])->toContain('PILOTO')->toContain('OTRA persona');
})->skip(fn (): bool => sinBashParaPublicarApk(), 'sin bash en este entorno');

it('si el catálogo rechaza el APK el paso falla, pero igual borra la copia de dentro', function (): void {
    $trabajo = sys_get_temp_dir().'/apk-trabajo-'.bin2hex(random_bytes(4));
    mkdir($trabajo);
    file_put_contents("$trabajo/terreno-graneros-1.3.7.apk", 'x');

    $r = correrPasoDePublicarApk('Publicar en el catálogo (piloto)', [
        'ETIQUETA' => 'v1.3.7', 'NOTAS' => 'Corrige el envío de fotos', 'LANZADO_POR' => 'muni-graneros', 'PAQUETE' => 'cl.graneros.seguridad.terreno',
        'CONTENEDOR' => 'dispositivos-graneros-app-frankenphp', 'CODIGO_VERSION' => '10307', 'TRABAJO' => $trabajo,
        'APK' => 'terreno-graneros-1.3.7.apk', 'SHA_PUBLICADO' => str_repeat('b', 64),
    ], fallaSi: 'catalogo:publicar');
    (new Process(['rm', '-rf', $trabajo]))->run();

    expect($r['codigo'])->not->toBe(0)
        ->and($r['docker'])->toContain('--notas=Corrige el envío de fotos')
        ->and($r['docker'])->toContain('rm -f /tmp/publicar-10307-777.apk')
        ->and($r['resumen'])->toBe('')
        ->and($r['salida'])->toContain('rechazó el APK');
})->skip(fn (): bool => sinBashParaPublicarApk(), 'sin bash en este entorno');
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" catalogo-publicar 3 --rojo 'tools/dev/test-aislado.sh catalogo_publicar tests/Unit/WorkflowPublicarApkTest.php'
```

**Paso 3 — implementación (crear `.github/workflows/publicar-apk.yml`, literal):**

```yaml
# Publica en el canal PILOTO del catálogo el APK firmado de una release de
# seguridad-graneros. Un solo paso, auditable (queda la corrida, quién la lanzó
# y la fila de la bitácora del catálogo), sin subir archivos a mano por el panel.
#
# Qué hace:
#   1. Valida la etiqueta (vMAYOR.MENOR.PARCHE) y deduce el versionCode con el
#      mismo criterio de tools/version-apk.mjs de seguridad-graneros.
#   2. Baja de la release el APK y su .sha256 con un token de SOLO LECTURA de
#      ese repositorio, y compara el SHA-256 y el tamaño.
#   3. Lo entrega a `php artisan catalogo:publicar` dentro del contenedor, que
#      repite la reja del panel (paquete, huella del certificado, no depurable,
#      versionCode creciente) y lo deja en PILOTO.
#
# Qué NO hace: promover a estable. Eso lo hace otra persona, en el panel.
#
# La firma criptográfica del APK la verifica `apksigner` en apk.yml de
# seguridad-graneros antes de adjuntarlo a la release, y Android al instalar. En
# la isla no hay Android SDK: acá se comprueba que el archivo es el de la
# release (SHA-256) y que el certificado con que está firmado es el de la
# aplicación (huella fijada en el catálogo).
#
# Lo dispara el último job de apk.yml de seguridad-graneros, o una persona con
# la etiqueta. Solo desde `main`.
name: Publicar APK en el catálogo (piloto)

on:
  workflow_dispatch:
    inputs:
      etiqueta:
        description: 'Etiqueta de la release de seguridad-graneros (ej. v1.3.7)'
        required: true
      notas:
        description: 'Notas de la versión (opcional)'
        required: false
        default: ''

permissions:
  contents: read

jobs:
  publicar:
    name: Publicar en el canal piloto
    if: github.ref == 'refs/heads/main' && vars.RUTA_DESPLIEGUE != ''
    runs-on: [self-hosted, despliegue]
    timeout-minutes: 15
    environment: produccion

    # El mismo grupo del despliegue: no se publica a mitad de un recambio de
    # contenedor ni dos publicaciones a la vez.
    concurrency:
      group: despliegue-dispositivos-graneros
      cancel-in-progress: false

    permissions:
      contents: read

    env:
      # Las entradas llegan como variables de entorno, nunca interpoladas en el
      # guion: una etiqueta con comillas o punto y coma no se ejecuta.
      ETIQUETA: ${{ github.event.inputs.etiqueta }}
      NOTAS: ${{ github.event.inputs.notas }}
      LANZADO_POR: ${{ github.triggering_actor }}
      # Dato de servidor: de dónde se baja y qué aplicación es no lo decide quien lanza.
      REPO_ORIGEN: muni-graneros/seguridad-graneros
      PAQUETE: cl.graneros.seguridad.terreno
      CONTENEDOR: dispositivos-graneros-app-frankenphp

    steps:
      - name: Validar la etiqueta
        run: |
          set -euo pipefail

          if [[ ! "$ETIQUETA" =~ ^v(0|[1-9][0-9]{0,2})\.(0|[1-9][0-9]?)\.(0|[1-9][0-9]?)$ ]]; then
              echo "::error::La etiqueta no tiene la forma vMAYOR.MENOR.PARCHE (mayor 0-999, menor y parche 0-99)."
              exit 1
          fi

          NOMBRE_VERSION="${BASH_REMATCH[1]}.${BASH_REMATCH[2]}.${BASH_REMATCH[3]}"
          CODIGO_VERSION=$(( BASH_REMATCH[1] * 10000 + BASH_REMATCH[2] * 100 + BASH_REMATCH[3] ))

          if [ "$CODIGO_VERSION" -lt 1 ]; then
              echo "::error::«${ETIQUETA}» daría un versionCode 0, que Android rechaza."
              exit 1
          fi

          echo "Etiqueta ${ETIQUETA}: versión ${NOMBRE_VERSION}, versionCode ${CODIGO_VERSION}."
          echo "NOMBRE_VERSION=${NOMBRE_VERSION}" >> "$GITHUB_ENV"
          echo "CODIGO_VERSION=${CODIGO_VERSION}" >> "$GITHUB_ENV"

      - name: Descargar el APK firmado y comprobar su SHA-256
        env:
          TOKEN_ORIGEN: ${{ secrets.SEGURIDAD_RELEASES_TOKEN }}
        run: |
          set -euo pipefail

          if [ -z "${TOKEN_ORIGEN:-}" ]; then
              echo "::error::Falta el secreto SEGURIDAD_RELEASES_TOKEN (token de solo lectura de las releases de ${REPO_ORIGEN}). Ver docs/DESPLIEGUE.md, «Publicar el APK en el catálogo»."
              exit 1
          fi

          TRABAJO="$(mktemp -d)"
          chmod 700 "$TRABAJO"
          echo "TRABAJO=${TRABAJO}" >> "$GITHUB_ENV"

          # El token va por la configuración de curl (stdin), no por argv ni por el log.
          cabecera_github() {
              local t="${TOKEN_ORIGEN//\\/\\\\}"
              t="${t//\"/\\\"}"
              printf 'header = "Authorization: Bearer %s"\n' "$t"
          }

          RELEASE="$(cabecera_github | curl -fsSL --max-time 30 --config - \
            -H "Accept: application/vnd.github+json" \
            -H "X-GitHub-Api-Version: 2022-11-28" \
            "https://api.github.com/repos/${REPO_ORIGEN}/releases/tags/${ETIQUETA}")"

          if [ "$(jq -r '.draft' <<<"$RELEASE")" != "false" ]; then
              echo "::error::La release ${ETIQUETA} es un borrador: no se publica."
              exit 1
          fi

          APK="terreno-graneros-${NOMBRE_VERSION}.apk"
          URL_APK="$(jq -r --arg n "$APK" '.assets[] | select(.name == $n) | .url' <<<"$RELEASE")"
          URL_SHA="$(jq -r --arg n "${APK}.sha256" '.assets[] | select(.name == $n) | .url' <<<"$RELEASE")"
          TAMANO_RELEASE="$(jq -r --arg n "$APK" '.assets[] | select(.name == $n) | .size' <<<"$RELEASE")"

          if [ -z "$URL_APK" ] || [ "$URL_APK" = "null" ] || [ -z "$URL_SHA" ] || [ "$URL_SHA" = "null" ]; then
              echo "::error::La release ${ETIQUETA} no trae ${APK} y su .sha256."
              exit 1
          fi
          # El adjunto se pide a la API de GitHub y a ningún otro sitio.
          case "$URL_APK$URL_SHA" in
              "https://api.github.com/repos/${REPO_ORIGEN}/releases/assets/"*"https://api.github.com/repos/${REPO_ORIGEN}/releases/assets/"*) ;;
              *) echo "::error::La release declara adjuntos fuera de la API de GitHub de ${REPO_ORIGEN}."; exit 1 ;;
          esac
          if [[ ! "$TAMANO_RELEASE" =~ ^[0-9]+$ ]] || [ "$TAMANO_RELEASE" -lt 1 ] || [ "$TAMANO_RELEASE" -gt 157286400 ]; then
              echo "::error::Tamaño no válido para ${APK} («${TAMANO_RELEASE}»; el catálogo acepta hasta 150 MB)."
              exit 1
          fi

          cabecera_github | curl -fsSL --max-time 300 --max-filesize 157286400 --config - -H "Accept: application/octet-stream" -o "${TRABAJO}/${APK}" "$URL_APK"
          cabecera_github | curl -fsSL --max-time 60 --max-filesize 4096 --config - -H "Accept: application/octet-stream" -o "${TRABAJO}/${APK}.sha256" "$URL_SHA"

          SHA_PUBLICADO="$(awk '{print $1}' "${TRABAJO}/${APK}.sha256" | head -1 | tr -d '[:space:]')"
          SHA_DESCARGADO="$(sha256sum "${TRABAJO}/${APK}" | cut -d' ' -f1)"
          TAMANO_DESCARGADO="$(wc -c < "${TRABAJO}/${APK}" | tr -d '[:space:]')"

          if [[ ! "$SHA_PUBLICADO" =~ ^[0-9a-f]{64}$ ]]; then
              echo "::error::El adjunto ${APK}.sha256 no trae un SHA-256 válido."
              exit 1
          fi
          if [ "$SHA_PUBLICADO" != "$SHA_DESCARGADO" ]; then
              echo "::error::El APK descargado no es el de la release: SHA-256 publicado ${SHA_PUBLICADO}, descargado ${SHA_DESCARGADO}."
              exit 1
          fi
          if [ "$TAMANO_RELEASE" != "$TAMANO_DESCARGADO" ]; then
              echo "::error::El APK descargado mide ${TAMANO_DESCARGADO} bytes y la release publica ${TAMANO_RELEASE}."
              exit 1
          fi

          echo "El APK descargado es el de la release (SHA-256 ${SHA_PUBLICADO}, ${TAMANO_RELEASE} bytes)."
          echo "APK=${APK}" >> "$GITHUB_ENV"
          echo "SHA_PUBLICADO=${SHA_PUBLICADO}" >> "$GITHUB_ENV"

      - name: Publicar en el catálogo (piloto)
        run: |
          set -euo pipefail

          DENTRO="/tmp/publicar-${CODIGO_VERSION}-${GITHUB_RUN_ID:-0}.apk"
          NOTAS_FINAL="${NOTAS:-}"
          if [ -z "$NOTAS_FINAL" ]; then
              NOTAS_FINAL="Release ${ETIQUETA} de seguridad-graneros (corrida ${GITHUB_RUN_ID:-0}, lanzada por ${LANZADO_POR:-desconocido})."
          fi

          # El archivo entra por la entrada estándar: sin volúmenes nuevos ni rutas del servidor dentro del contenedor.
          docker exec -i --user www-data "$CONTENEDOR" sh -c 'umask 077; cat > "$1"' sh "$DENTRO" < "${TRABAJO}/${APK}"

          set +e
          docker exec --user www-data "$CONTENEDOR" php artisan catalogo:publicar "$PAQUETE" "$DENTRO" --sha256="$SHA_PUBLICADO" --notas="$NOTAS_FINAL"
          RESULTADO=$?
          set -e

          # La copia de dentro se borra haya salido bien o mal.
          docker exec --user www-data "$CONTENEDOR" rm -f "$DENTRO" || true

          if [ "$RESULTADO" -ne 0 ]; then
              echo "::error::El catálogo rechazó el APK (motivo arriba). No se publicó nada."
              exit "$RESULTADO"
          fi

          if [ -n "${GITHUB_STEP_SUMMARY:-}" ]; then
              {
                  echo "### ${ETIQUETA} publicada en PILOTO"
                  echo ""
                  echo "- Paquete: ${PAQUETE} · versionCode ${CODIGO_VERSION} · SHA-256 ${SHA_PUBLICADO}"
                  echo "- Lanzada por: ${LANZADO_POR:-desconocido}"
                  echo "- Falta: que OTRA persona la promueva a estable en el panel (Catálogo → Versiones)."
              } >> "$GITHUB_STEP_SUMMARY" || true
          fi

      - name: Borrar la copia de trabajo
        if: always()
        run: |
          if [ -n "${TRABAJO:-}" ] && [ -d "${TRABAJO}" ]; then
              rm -rf "${TRABAJO}"
          fi
```

El guion se ensayó fuera del repo: `actionlint` y `shellcheck` sin hallazgos, `bash -n` de los cuatro pasos, y los pasos «Validar la etiqueta» y «Publicar en el catálogo (piloto)» ejecutados con un `docker` falso (mismas llamadas que afirma el test). El paso de descarga NO se pudo ensayar (necesita el token y la release real): queda para el guion del primer uso.

**Paso 4 — verde y commit:**

```bash
bash "$S/verificar.sh" catalogo-publicar 3 'tools/dev/test-aislado.sh catalogo_publicar tests/Unit/WorkflowPublicarApkTest.php tests/Unit/WorkflowDeDespliegueTest.php tests/Unit/WorkflowRunRamaRealTest.php'
bash "$S/verificar.sh" catalogo-publicar 3 'actionlint -shellcheck= -pyflakes= -ignore "label .* is unknown" .github/workflows/publicar-apk.yml'
```

Si algún candado existente del repo sobre TODOS los workflows (acciones fijadas por SHA, permisos mínimos, ramas reales) falla por el archivo nuevo, se corrige el workflow para cumplirlo, no el candado. El único test que recorre `.github/workflows/*.yml` es `tests/Unit/HealthcheckDeArranqueTest.php:73-85`, que busca el archivo con `COMPOSE=` y `esperar_salud`: el workflow nuevo no lleva ninguna de las dos cadenas y no debe llevarlas.

Commit: `feat(catalogo): workflow que publica en piloto el APK firmado de una release, con SHA-256 comprobado`.

## Tarea 4: documentar el paso único y lo que queda en manos de personas

**Archivos:**

- Modificar: `README-despliegue.md` (subsección nueva al final de «## Isla `app-dispositivos` (catálogo de apps)», `:293`, que es la última sección del archivo)
- Modificar: `docs/manual/catalogo/administrador-del-catalogo.md` (un párrafo, en «### 1.3 Subir un APK», `:91`)
- Modificar: `CHANGELOG.md` (tres líneas bajo «## Sin publicar»)

**Contenido de `### Publicar el APK en el catálogo (piloto)`**, en este orden:

1. Qué hace `publicar-apk.yml` (los tres puntos de su cabecera) y qué no hace (promover).
2. Cómo se lanza: lo dispara `apk.yml` de seguridad-graneros al terminar una release; a mano: `GH_TOKEN="$(gh auth token --user muni-graneros)" gh workflow run publicar-apk.yml -R muni-graneros/dispositivos-graneros --ref main -f etiqueta=vX.Y.Z`.
3. El secreto `SEGURIDAD_RELEASES_TOKEN`: token de acceso de grano fino de la cuenta `muni-graneros`, limitado al repositorio `seguridad-graneros`, permiso «Contents: Read-only», con vencimiento; se carga como secreto del environment `produccion` de este repo. Nunca en el `.env` de la isla ni en `secretos-graneros` (el contenedor no lo necesita).
4. La cuenta «Publicación automática»: qué es, por qué no tiene roles ni contraseña conocida, y que aparece como autora en el panel y en la bitácora.
5. Qué sigue siendo humano: otra persona promueve piloto → estable en el panel.
6. `GET /catalogo/v1/apps/{paquete}/vigente`: qué entrega y quién lo usa.
7. Qué hacer si falla: los tres mensajes de error posibles (falta el token, SHA-256 distinto, APK rechazado) y que en ningún caso queda nada publicado.

En el manual del administrador: que una versión puede aparecer en piloto subida por «Publicación automática» y que se promueve igual que cualquier otra.

Cinco tests leen `README-despliegue.md` (`RutasPublicasTest`, `PuertosDeProduccionTest`, `CookieSeguraEnProduccionTest`, `DespliegueRecreaSiCambianSecretosTest`, `WorkflowDeDespliegueTest`). La subsección nueva no lleva ningún bloque ```` ```caddy ````, no menciona `@publico`, `remote_ip` ni `header_down`, y no dice que el panel esté detrás de la VPN (desde el 16-nov es público). No se toca nada de lo que ya está escrito en ese archivo.

**Verificación y commit:**

```bash
bash "$S/verificar.sh" catalogo-publicar 4 'grep -q "^### Publicar el APK en el catálogo (piloto)" README-despliegue.md && grep -q "SEGURIDAD_RELEASES_TOKEN" README-despliegue.md && grep -q "Publicación automática" docs/manual/catalogo/administrador-del-catalogo.md && grep -q "catalogo:publicar" CHANGELOG.md'
bash "$S/verificar.sh" catalogo-publicar 4 'tools/dev/test-aislado.sh catalogo_publicar tests/Feature/RutasPublicasTest.php tests/Feature/PuertosDeProduccionTest.php tests/Unit/CookieSeguraEnProduccionTest.php tests/Unit/DespliegueRecreaSiCambianSecretosTest.php tests/Unit/WorkflowDeDespliegueTest.php'
```

Ningún test ata hoy el manual a su PDF (regenerado en `develop` el 16-nov, commit `4893629`), que queda desfasado con este párrafo: NO se regenera en este plan; se anota en `reporte.md` como pendiente.

Commit: `docs(catalogo): documenta la publicación del APK en un paso y lo que sigue siendo humano`.

## Verificación final

Después del commit de la Tarea 4, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" catalogo-publicar final 'tools/dev/test-aislado.sh catalogo_publicar'
bash "$S/verificar.sh" catalogo-publicar final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" catalogo-publicar final './vendor/bin/pint --test'
bash "$S/verificar.sh" catalogo-publicar final 'actionlint -shellcheck= -pyflakes= -ignore "label .* is unknown" .github/workflows/publicar-apk.yml'
bash "$S/verificar.sh" catalogo-publicar final 'red-team-fuzzer --base 71477c3e1f873285e31e0d6b8082b31e961dd0c3 .'
bash "$S/verificar.sh" catalogo-publicar final 'universal-pattern-detector --with-semgrep --base 71477c3e1f873285e31e0d6b8082b31e961dd0c3 .'
bash "$S/verificar.sh" catalogo-publicar final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|node_modules/|public/build/)")"'
```

- La primera es la suite completa de Pest del repo con su arnés aislado (el CI corre `php -d memory_limit=1G ./vendor/bin/pest` entero, `.github/workflows/ci.yml:150-151`). Este plan no toca JS: no hay Vitest ni `tsc`.
- Si falla un test ajeno a este cambio, se comprueba en un worktree limpio de `71477c3e1f873285e31e0d6b8082b31e961dd0c3`; si allá también falla, se anota en `reporte.md` y no se toca.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan.
- En `.superpowers/minimax/catalogo-publicar/reporte.md`: `git log --oneline -5` y las últimas 30 líneas de `verificacion.txt`.

### Pasos manuales del dueño y del arquitecto (NO son del constructor)

1. **Token de lectura (dueño, una vez).** En GitHub, con la cuenta `muni-graneros`: Settings → Developer settings → Fine-grained tokens → nuevo token, «Only select repositories»: `seguridad-graneros`, permiso de repositorio «Contents: Read-only», vencimiento a un año. Cargarlo sin que pase por el historial de la terminal:
   ```bash
   GH_TOKEN="$(gh auth token --user muni-graneros)" gh secret set SEGURIDAD_RELEASES_TOKEN --env produccion -R muni-graneros/dispositivos-graneros
   ```
   (pega el valor cuando lo pida). Comprobar que existe, sin leerlo: `GH_TOKEN="$(gh auth token --user muni-graneros)" gh api repos/muni-graneros/dispositivos-graneros/environments/produccion/secrets --jq '.secrets[].name'`.
2. **Primer uso (arquitecto), con una release que ya existe y que el catálogo todavía no tiene** (hoy, `v1.3.6` si el catálogo va en 1.3.5):
   ```bash
   GH_TOKEN="$(gh auth token --user muni-graneros)" gh workflow run publicar-apk.yml -R muni-graneros/dispositivos-graneros --ref main -f etiqueta=v1.3.6
   GH_TOKEN="$(gh auth token --user muni-graneros)" gh run list -R muni-graneros/dispositivos-graneros --workflow publicar-apk.yml --limit 1
   ```
   Esperado: resumen «v1.3.6 publicada en PILOTO»; en el panel, la versión en piloto subida por «Publicación automática»; `curl -fsS https://dispositivos.municipalidadgraneros.cl/catalogo/v1/apps/cl.graneros.seguridad.terreno/vigente` sigue mostrando la estable anterior. Si el catálogo ya tiene esa versión o una mayor, el rechazo correcto es «no es mayor que el último publicado» y no queda nada: también vale como prueba.
3. **Prueba negativa (arquitecto):** lanzar con `-f etiqueta=v0.0.1` (no existe) → falla en la descarga, nada publicado.

## Lo que nunca se afloja

- **Una sola reja.** El comando llama a `PublicadorDeVersiones::publicar()` y no reimplementa ni salta ninguna de sus comprobaciones (paquete, huella del certificado, no depurable, versionCode creciente). No se toca ese servicio.
- **Siempre piloto.** Ni el comando ni el workflow promueven; no existe opción, bandera ni variable para hacerlo. Piloto → estable sigue siendo de otra persona, en el panel, con cuatro ojos.
- **El SHA-256 de la release es obligatorio** en el workflow y en el comando; sin él, o si no coincide, no se publica nada.
- **De dónde se baja no lo decide quien lanza.** El repositorio de origen y el paquete son constantes del workflow; las URL de los adjuntos se aceptan solo si son de la API de GitHub de ese repositorio. Las entradas viajan por el entorno, nunca interpoladas en un guion.
- **El token de la otra isla** es de solo lectura, vive como secreto del environment, lo ve un solo paso y nunca pasa por argv ni por el log.
- **La cuenta de servicio no puede entrar ni aprobar:** sin roles, sin permisos, contraseña aleatoria, correo `.invalid`.
- **El endpoint público no entrega nada descargable ni personal**, tiene tope por IP y está en el candado de rutas públicas.
- **Los tests no se debilitan.** Los tres archivos nuevos se copian tal cual; de los existentes solo cambia la línea de `RutasPublicasTest`.
- **La base es `origin/develop`.** No se rebasa, no se mezcla `main` y no se trae nada del checkout principal (que está en otra rama, 57 commits atrás).

## Fuera de alcance

- Promover a estable de forma automática, por comando, por API o por workflow.
- Guardar por dispositivo la versión instalada y mostrarla en el panel; mover la versión mínima a un ajuste con dos personas y conteo de teléfonos (etapa B4 del diseño).
- Avisar a seguridad-graneros cuando una versión se promueve (evento o tarea programada): el canal propio de Seguridad se sincroniza con un clic (plan `apk-en-un-paso`).
- Instalar `apksigner` o el Android SDK en el VPS; cambiar `LectorDeApk`.
- Reglas de protección del environment `produccion`, rulesets o protección de ramas (el plan gratuito de la cuenta no los ofrece en repos privados).
- Regenerar los PDF y las capturas del manual.
- `git push`, PR, merge, despliegue, crear secretos o tokens y disparar workflows.

PLAN_LISTO
