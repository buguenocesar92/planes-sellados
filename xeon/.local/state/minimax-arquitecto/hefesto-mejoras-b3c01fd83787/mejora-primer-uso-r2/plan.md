# mejora-primer-uso-r2: retoma de mejora-primer-uso con evidencia desde cero

## Por qué existe este r2 (léelo primero)

- El plan sellado de `mejora-primer-uso` se editó en el estado después de sellar (enmiendas anexadas a mano), y eso lo invalida (coordinación, dev-8a, 2-dic). Este r2 es el mismo plan con las enmiendas dentro, sellado por la vía normal.
- La construcción anterior quedó cortada por el reinicio del Xeon (1-dic ~22:15). Ya están commiteados `28936b01`, `f15db685` y `a2dc8eee` (generador: secretos de base propios en el .env, `--composer-auth` en 0600, mailpit en el compose de desarrollo). Hay trabajo sin commit de la tarea en curso: `app/Support/Seguridad/ArranqueDeProduccion.php` modificado y `tests/Feature/ArranqueDeProduccionAvisoDeMfaTest.php` en stage. Revísalo, complétalo según el plan y commitéalo en su tarea. Lo que ya está commiteado no se rehace: solo se vuelve a verificar.
- El `verificacion.txt` de `mejora-primer-uso` tiene un bloque VERIFICAR inicio sin su fin (20 inicios, 19 fines). No se toca. Este r2 escribe su propio `verificacion.txt` desde cero en `.superpowers/minimax/mejora-primer-uso-r2/`.
- Base del r2: `917edf8a` (la del primer sellado). El revisor ve todo el trabajo de primer-uso.
- Mismo worktree que otras mejoras: no toques archivos de otros slugs (`tests/Feature/Rendimiento/`, `phpstan*`). Si estorban, va a bloqueo.md.
- Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.
- Crítica del plan: es el mismo plan, con la crítica Opus de solo lectura anotada abajo (ARQ_CRITICA_PLAN=0).

# Plan: primer uso, de «genero el proyecto» a «la cuenta dueña entra y sabe qué falta»

Spec: `docs/superpowers/specs/2026-12-01-mejora-primer-uso-design.md` (§4 meta, §5 qué entra, §6 qué no).
Entidad Hefesto. Base `origin/develop` a62d497a. Rama `feature/mejoras-nucleo-specs`, worktree `~/ai-worktrees/hefesto-mejoras`.

En el mismo worktree trabajan otros carriles: `mejora-brecha-erp`, `mejora-rendimiento-nucleo`,
`mejora-phpstan-baseline` y `mejora-i18n-nucleo`. Este plan toca solo las rutas que nombra.

**Rojo sin confirmar.** Por orden de César (prioridad de seguridad-graneros), el arquitecto no
corrió pest ni composer: el worktree no tenía `vendor/`. Cada tarea abre con su `--rojo`, que el
constructor corre primero.

## Diagnóstico

### Desarrollo

- **Bloqueante.** `docker-compose.yml:108-109` exige `MARIADB_PASSWORD` y `MARIADB_ROOT_PASSWORD` (`${VAR:?…}`), y `:45,88` exige `DB_PASSWORD`.
  - `.env.example` no trae `MARIADB_*` y trae `DB_PASSWORD=sistema_pass` (`.env.example:95`).
  - `generador/Generacion/PostGeneracion.php:51-70` (`escribirEnv`) copia `.env.example` y cambia solo `APP_NAME` y `APP_URL`.
  - Resultado: el primer `docker compose up` de todo proyecto generado aborta. La persona tiene que generar los secretos a mano siguiendo `docs/generacion-de-secretos.md`.
  - Puertos: la app usa `puertoApp` y la base `puertoApp + 1` (`ComandoNew.php:202`); `PuertoLibre::buscar()` y `comprobar()` (`generador/Manifiesto/PuertoLibre.php:13-40`) reservan bloques de 10 mirando solo `base` y `base+1`. El compose lo reescribe `tools/parametrizar-puertos.php` con `{puertoApp}` y `{puertoDb}` (`presets/completo/Preset.php:84-86`) y publica solo en loopback (`docker-compose.yml:120`, `127.0.0.1:3308:3306`; la app usa `${BIND_HOST:-127.0.0.1}:8001:8000`, `:27`).
  - En Postgres, el compose (generado por `tools/aplicar-motor-db.php:176`) solo usa `POSTGRES_PASSWORD: ${DB_PASSWORD:?…}`.
- **Auth de Composer.** Sin `auth.json` el generador no levanta Docker y deja 4 comandos manuales (`PostGeneracion.php:115-124`, `142-151`).
  - `authUtilizable()` (`:159-183`) ya valida el formato sin imprimir el token.
  - `auth.json` está ignorado en `.gitignore:18` y `.dockerignore:10`.
  - `ComandoNew::AYUDA` (`ComandoNew.php:36-67`) y `configure()` (`:117-141`) son donde se declara una opción.
  - El manifiesto (`scaffold.json`) **viaja** con el proyecto (`Meta.php`), así que la ruta de un secreto no puede ir ahí.
- Credenciales de demo implícitas: `database/seeders/RolesSeeder.php:79-104` crea `admin@example.com`/`password` en local y testing. Nada se lo dice a la persona: solo `PostGeneracion.php:132` dice «migraciones y seed».
- MFA en desarrollo: `.env.example:194` `MAIL_MAILER=log` y `:230` `MFA_SHOW_CODE=false`. `app/Livewire/VerificarMfa.php:148` manda el código por notificación de correo, que con el mailer `log` termina en `storage/logs/laravel.log`, y nada lo dice.
  - **Decidido por César (1-dic): Mailpit en desarrollo.** El proyecto generado trae un buzón web local (servicio `mailpit` solo en `docker-compose.yml` de desarrollo, nunca en producción) y su `.env` apunta a él (Tarea 3). El `.env.example` del scaffold queda con `MAIL_MAILER=log`.
- Cuentas de demostración: `RolesSeeder.php:79-104` deja `admin@example.com` y `user@example.com` con contraseña conocida en local y testing; nada impide que sobrevivan a una entrega o que existan en otro entorno (Tarea 5, `CuentasDeDemostracion`).

### Producción

- Ningún paso documentado crea roles ni la cuenta dueña.
  - `docker/docker-entrypoint.prod.sh:76` solo corre `shield:generate`.
  - `README-despliegue.md:48-96` («Primera vez») termina en «Migrar».
  - El único camino es `env:provision --admin-email --admin-password` (`app/Console/Commands/ProvisionEnvironment.php:25-30`), con la contraseña en argv (`:77`) y sin `Password::defaults()` (definido en `app/Providers/AppServiceProvider.php:332-333`: min 12, letras y números). `tests/Feature/ConsoleCommandsTest.php:18` crea una cuenta con `secretpass`.
- MFA sin canal en producción: con mailer `log`/`array`, nadie recibe el código y el panel queda cerrado. `App\Support\Seguridad\ArranqueDeProduccion` no lo mira.
  - **Decidido por César (1-dic): aviso de arranque, sin bloquear.** `ArranqueDeProduccion::comprobar()` (`app/Support/Seguridad/ArranqueDeProduccion.php:57-70`) lanza `RuntimeException` si hay `problemas()`; después de esa guarda, con MFA encendida y mailer `log`/`array`, tiene que escribir un `Log::warning` (solo el nombre del mailer) y **no lanzar** (Tarea 4). Bloquear el arranque sigue descartado: puede tumbar islas vivas.
- Contraseñas: `app/Providers/AppServiceProvider.php:332-338` agrega `uncompromised()` salvo `SEGURIDAD_FILTRACIONES=apagado` (`config/seguridad.php:182`; por omisión `cerrado` fuera de local y testing). `uncompromised()` consulta un servicio externo: sin salida a internet la contraseña se rechaza aunque sea buena.

### Lo que hay en el núcleo

- No hay lista de puesta en marcha.
  - `app/Console/Commands/Doctor.php` (`app:doctor`) es un diagnóstico de entorno (extensiones, Redis, storage), no de «listo para operar», y sus `check*` son privados.
  - No se extiende: las extensiones PDO no aplican en SQLite y es otra pregunta.
- Asignar `super_admin` desde consola está permitido: `app/Support/GuardaDeRolAdministrador.php:41-58` solo frena cuando hay un `User` autenticado. El nombre del rol sale de `GuardaDeRolAdministrador::rolQueLoPuedeTodo()`. El código usa `assignRole` y no `syncRoles` (`RolesSeeder.php:87-95`).
- `App\Console\Commands\Concerns\EntradaComoTexto` lee opciones como texto. Los comandos de `app/Console/Commands/` se autodescubren (`ProvisionEnvironment` no se registra a mano).
- Emisor o primer documento: no existe en develop. Es el módulo `documentos` del plan de piezas comunes (P-10). Aquí solo queda el contrato para que ese módulo sume su verificación.
- `hefesto/laravel-onboarding` (`~/Dev/personal`) no está integrado (el scaffold tiene su copia en `App\Models\Onboarding*`) y es un tour, no una lista. No se toca.

### Tests

- Los de `tests/Feature` y `tests/Generador` extienden `Tests\TestCase` (`tests/Pest.php:16-18`).
- `phpunit.xml:31` fuerza `DB_DATABASE=sistema_test`. En local, el prefijo `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:` gana (comprobado el 1-dic por el carril de Filament).
- **Riesgo SQLite.** La migración `database/migrations/2026_08_18_120000_create_personas_table.php:82-89` usa `REGEXP_REPLACE` en una columna generada, y el README (§«Suite en rojo por el entorno») dice que SQLite no es un motor soportado.
  - Si `RefreshDatabase` revienta en SQLite al crear `personas`, **no se toca esa migración** ni se agregan `@skip`.
  - Se anota en `bloqueo.md` con la salida exacta, y las Tareas 5–6 se verifican en MariaDB desechable con `tools/dev/test-aislado.sh` cuando la pausa de carga lo permita, o en el CI del PR.
  - Las Tareas 1, 2, 3, 4 y 7 no tocan la base.
- Los tests del generador definen funciones globales (`proyectoParaPost`, `correrNew`, `dockerFalsoParaPost`). Las funciones nuevas llevan **nombres distintos** para no redeclarar.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? **Sí: Strategy** para las verificaciones de la puesta en marcha.
- **Regla de conveniencia** (`claude-arquitecto.sh patron strategy`): «Conveniente cuando un switch/match evalúa tipos o estados con 3 o más ramas, o hay un mapa de reglas de negocio con 3+ entradas. Con 2 ramas no conviene: un if basta.»
- **Por qué aplica**:
  - hay 4 reglas del núcleo (`MigracionesAlDia`, `HayCuentaDuena`, `CuentasDeDemostracion`, `CanalDeMfa`) y los módulos agregan más (`EmisorConfigurado` de `documentos`);
  - todas tienen la misma interfaz `Verificacion::evaluar(): Resultado`;
  - `PuestaEnMarcha` las recorre sin saber cuáles son;
  - se registran con `$app->tag()` de Laravel, no con un registro propio.
- Ejemplo de referencia: https://refactoring.guru/es/design-patterns/strategy/php/example
- **Sembradores de ejemplo**: el mismo contrato etiquetado (`SembradorDeEjemplo`), sin jerarquía.

Patrones revisados y descartados:
- **Composite**, con `claude-arquitecto.sh patron composite`: «Aplica Composite sólo si se cumple alguna de las 2 condiciones de aplicabilidad del sitio; si el caso es único o trivial, una función o una rama condicional basta». La lista es plana, no un árbol: no aplica.
- **Builder**: la regla pide más de 5 argumentos. `Resultado` tiene 3: no aplica.
- **Chain of Responsibility**: la regla pide más de 10 ramas. Cada verificación tiene a lo sumo 3: no aplica.

## Global

- PHP: los namespaces del generador son `Generador\…` (raíz `generador/`) y los de la app `App\…`. Lo nuevo de la app va en `app/Support/PuestaEnMarcha/` (namespace `App\Support\PuestaEnMarcha`).
- PHPStan nivel 8 sin baseline nuevo ni `@phpstan-ignore`. Pint sobre lo tocado.
- **Secretos**:
  - ningún test ni salida imprime una contraseña, un token o el contenido de `auth.json` o del `.env`;
  - **nunca se imprime `getMessage()` de una excepción** (puede traer valores enlazados, SQL o rutas): solo `class_basename($e)`;
  - los tests usan fixtures propios, no `.env` reales;
  - no hay opción `--password`.
- **Datos personales**: la lista y los comandos no imprimen correos de cuentas existentes.
- Commits en español, `git commit --only -- <rutas>`, sin atribución a IA, uno por tarea.
- Carga:
  - lo pesado (composer, pest, phpstan) va por `~/bin/carga-segura <nombre> -- <cmd>`;
  - no subir `CARGA_MAX_TRABAJOS`/`CARGA_MAX_HOLGADO`;
  - nunca `pkill -f`/`pgrep -f`;
  - nada de docker en local.
- **Pausa vigente**: hasta que termine la prioridad de seguridad-graneros (~22:15 del 1-dic) no se corre pest, phpstan ni composer. El constructor arranca después.
- Si falta `vendor/`, el comando es `~/bin/carga-segura mejoras-composer -- composer install --no-interaction --no-progress`. Antes hay que comprobar que no haya otro composer corriendo en este worktree. No cuenta como tarea.
- `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`. Prefijo de Pest: `DB_CONNECTION=sqlite DB_URL=sqlite:///:memory:`.

## Tarea 1 — El `.env` generado trae secretos de base propios

**Archivo:** `generador/Generacion/PostGeneracion.php`.

- En `escribirEnv()`, después de reemplazar `APP_NAME` y `APP_URL`, fijar los secretos según `$proyecto->db`:
  - `mariadb` (por omisión): `DB_PASSWORD=<a>`, `MARIADB_PASSWORD=<a>` y `MARIADB_ROOT_PASSWORD=<b>`, con `a !== b`;
  - `postgres`: solo `DB_PASSWORD=<a>`;
  - si la clave existe, se reemplaza la línea (`sistema_pass` desaparece); si no existe, se agrega al final.
- Cada secreto es `bin2hex(random_bytes(24))`: 48 caracteres hex, sin `$`, comillas ni espacios, así Compose no los interpola.
- Método privado `secreto(): string`. Los valores **no se escriben en la salida**.
- No tocar `.env.example`, `docker-compose.yml` ni `docs/generacion-de-secretos.md`.

### Test de aceptación — `tests/Generador/Nucleo/SecretosDelEnvGeneradoTest.php`

```php
<?php

declare(strict_types=1);

use Generador\Generacion\PostGeneracion;
use Generador\Manifiesto\Entidad;
use Generador\Manifiesto\Post;
use Generador\Operaciones\Proyecto;
use Symfony\Component\Console\Output\BufferedOutput;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\ExecutableFinder;

beforeEach(function () {
    $this->destino = sys_get_temp_dir().'/scaffold-secretos-'.bin2hex(random_bytes(4));
    mkdir($this->destino, 0o755, true);
    // Fixture propio: nunca se leen .env* reales.
    file_put_contents(
        $this->destino.'/.env.example',
        "APP_NAME=Laravel\nAPP_URL=http://localhost\nDB_CONNECTION=mariadb\nDB_PASSWORD=sistema_pass\nOTRA=valor\n",
    );
    $this->salida = new BufferedOutput;
    $this->ninguno = new class extends ExecutableFinder
    {
        public function find(string $name, ?string $default = null, array $extraDirs = []): ?string
        {
            return null;
        }
    };
});

afterEach(function () {
    (new Filesystem)->remove($this->destino);
});

function proyectoParaSecretos(string $destino, string $db = 'mariadb'): Proyecto
{
    return new Proyecto(
        origen: base_path(),
        destino: $destino,
        nombre: 'Ferretería Pérez',
        slug: 'ferreteria-perez',
        entidad: Entidad::Hefesto,
        puertoApp: 8911,
        puertoDb: 8912,
        db: $db,
    );
}

/** @return array<string, string> */
function leerEnvDeSecretos(string $ruta): array
{
    $valores = [];
    foreach (explode("\n", (string) file_get_contents($ruta)) as $linea) {
        if (str_contains($linea, '=') && ! str_starts_with($linea, '#')) {
            [$clave, $valor] = explode('=', $linea, 2);
            $valores[$clave] = $valor;
        }
    }

    return $valores;
}

function postSinNada(): Post
{
    return new Post(docker: false, git: false, assets: false);
}

it('en mariadb escribe DB_PASSWORD = MARIADB_PASSWORD y una clave de root distinta, de 48 hex', function () {
    (new PostGeneracion($this->salida, $this->ninguno))->correr(proyectoParaSecretos($this->destino), postSinNada());

    $env = leerEnvDeSecretos($this->destino.'/.env');

    expect($env['MARIADB_PASSWORD'] ?? null)->toMatch('/^[0-9a-f]{48}$/')
        ->and($env['MARIADB_ROOT_PASSWORD'] ?? null)->toMatch('/^[0-9a-f]{48}$/')
        ->and($env['DB_PASSWORD'] ?? null)->toBe($env['MARIADB_PASSWORD'] ?? 'falta')
        ->and($env['MARIADB_ROOT_PASSWORD'])->not->toBe($env['MARIADB_PASSWORD'])
        ->and($env['OTRA'] ?? null)->toBe('valor')
        ->and((string) file_get_contents($this->destino.'/.env'))->not->toContain('sistema_pass');
});

it('no imprime ningún secreto en la salida', function () {
    (new PostGeneracion($this->salida, $this->ninguno))->correr(proyectoParaSecretos($this->destino), postSinNada());

    $env = leerEnvDeSecretos($this->destino.'/.env');
    $salida = $this->salida->fetch();

    expect($salida)->not->toContain($env['MARIADB_PASSWORD'])
        ->and($salida)->not->toContain($env['MARIADB_ROOT_PASSWORD']);
});

it('en postgres escribe solo DB_PASSWORD', function () {
    (new PostGeneracion($this->salida, $this->ninguno))->correr(proyectoParaSecretos($this->destino, 'postgres'), postSinNada());

    $env = leerEnvDeSecretos($this->destino.'/.env');

    expect($env['DB_PASSWORD'] ?? null)->toMatch('/^[0-9a-f]{48}$/')
        ->and(array_key_exists('MARIADB_PASSWORD', $env))->toBeFalse()
        ->and(array_key_exists('MARIADB_ROOT_PASSWORD', $env))->toBeFalse();
});

it('dos generaciones no comparten secretos', function () {
    $otro = $this->destino.'-b';
    mkdir($otro, 0o755, true);
    copy($this->destino.'/.env.example', $otro.'/.env.example');

    (new PostGeneracion($this->salida, $this->ninguno))->correr(proyectoParaSecretos($this->destino), postSinNada());
    (new PostGeneracion($this->salida, $this->ninguno))->correr(proyectoParaSecretos($otro), postSinNada());

    $a = leerEnvDeSecretos($this->destino.'/.env');
    $b = leerEnvDeSecretos($otro.'/.env');
    (new Filesystem)->remove($otro);

    expect($a['MARIADB_PASSWORD'])->not->toBe($b['MARIADB_PASSWORD'])
        ->and($a['MARIADB_ROOT_PASSWORD'])->not->toBe($b['MARIADB_ROOT_PASSWORD']);
});

it('el .env generado define toda variable obligatoria (${VAR:?}) del docker-compose.yml de desarrollo', function () {
    (new PostGeneracion($this->salida, $this->ninguno))->correr(proyectoParaSecretos($this->destino), postSinNada());

    preg_match_all('/\$\{([A-Z_]+):\?/', (string) file_get_contents(base_path('docker-compose.yml')), $m);
    $obligatorias = array_values(array_unique($m[1]));
    $env = leerEnvDeSecretos($this->destino.'/.env');

    expect($obligatorias)->not->toBeEmpty();
    foreach ($obligatorias as $variable) {
        expect(($env[$variable] ?? '') !== '')->toBeTrue("falta {$variable} en el .env generado");
    }
});
```

### Pasos
1. Rojo: `bash $S/verificar.sh mejora-primer-uso 1 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Nucleo/SecretosDelEnvGeneradoTest.php'`
2. Implementar en `PostGeneracion::escribirEnv()`.
3. Verde: `bash $S/verificar.sh mejora-primer-uso 1 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Nucleo/SecretosDelEnvGeneradoTest.php tests/Generador/Nucleo/PostGeneracionTest.php'`
4. PHPStan completo: `bash $S/verificar.sh mejora-primer-uso 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. Pint: `bash $S/verificar.sh mejora-primer-uso 1 './vendor/bin/pint --test generador/Generacion/PostGeneracion.php tests/Generador/Nucleo/SecretosDelEnvGeneradoTest.php'`
6. Commit: `fix(generador): el .env generado trae secretos de base propios y docker compose deja de abortar al primer arranque`.

## Tarea 2 — `--composer-auth=RUTA` y «siguiente paso: hefesto:instalar»

**Archivos:** `generador/Generacion/PostGeneracion.php` y `generador/Consola/ComandoNew.php`.

- **`PostGeneracion`**
  - `authUtilizable()` pasa a `public static function authUtilizable(string $ruta): bool`, con la misma lógica.
  - El constructor suma un tercer parámetro opcional: `private readonly ?string $authOrigen = null`.
  - En `correr()`, justo después de `escribirEnv()`, si `$authOrigen !== null`:
    - si `! self::authUtilizable($authOrigen)`, lanza `ErrorDeGeneracion("--composer-auth: {$authOrigen} no es un auth.json de Composer con github-oauth.github.com.")`, sin leer ni imprimir el contenido;
    - si sirve, lo crea **ya en 0600**, sin ventana con permisos más abiertos: `$previo = umask(0077)` (restaurado en `finally` con `umask($previo)`), `file_put_contents` del contenido a un temporal `auth.json.tmp-<bin2hex(random_bytes(4))>` en el mismo directorio, `chmod($tmp, 0600)` y `rename($tmp, $proyecto->ruta('auth.json'))`; si algo falla, borra el temporal y lanza `ErrorDeGeneracion` sin contenido ni valores. No usa `copy()` (hereda los permisos del origen);
    - escribe una línea «🔑 auth de Composer copiada (0600)».
  - Mensajes finales:
    - en `levantarDocker()`, tras «✔ Listo…», agregar `   Primer uso : cd {destino} && docker compose exec app php artisan hefesto:instalar`;
    - en la rama sin Docker, si el proyecto ya tiene un `auth.json` utilizable, **no** imprimir `escribirPasosDeAuth()`; el «Siguiente paso» pasa a `cd {destino} && make init` y después `docker compose exec app php artisan hefesto:instalar`.
- **`ComandoNew`**
  - Opción `composer-auth` (`InputOption::VALUE_REQUIRED`, «auth.json de Composer a copiar al proyecto (0600); no entra en scaffold.json»).
  - Se valida en `generar()` justo después de `exigirEjecutablesDelFrontend()` y **antes** de crear nada, también en `--dry-run`:
    - la validación corre **antes** de la rama `--dry-run`, así que `new --dry-run --composer-auth=<ruta mala>` también falla con salida 1;
    - la ruta se resuelve con `self::absoluta()`;
    - si `! PostGeneracion::authUtilizable(...)`, lanza `ErrorDeUso("--composer-auth: {$ruta} no existe o no es un auth.json de Composer con github-oauth.github.com.")`.
  - Se pasa al `new PostGeneracion($salidaProgreso, null, $rutaAuth)`.
  - **No** se agrega al manifiesto (`Manifiesto`, `Post` y `presets/esquema.json` quedan como están).
  - Se documenta en `AYUDA`, en la línea de uso, y con un párrafo «--composer-auth copia …».

### Test de aceptación — `tests/Generador/Nucleo/ComposerAuthAlGenerarTest.php`

```php
<?php

declare(strict_types=1);

use Generador\Consola\ComandoNew;
use Generador\Generacion\ErrorDeGeneracion;
use Generador\Generacion\PostGeneracion;
use Generador\Manifiesto\Entidad;
use Generador\Manifiesto\Post;
use Generador\Operaciones\Proyecto;
use Symfony\Component\Console\Output\BufferedOutput;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\ExecutableFinder;
use Symfony\Component\Process\Process;

beforeEach(function () {
    $this->raiz = sys_get_temp_dir().'/scaffold-auth-'.bin2hex(random_bytes(4));
    $this->destino = $this->raiz.'/proyecto';
    mkdir($this->destino, 0o755, true);
    file_put_contents($this->destino.'/.env.example', "APP_NAME=Laravel\nAPP_URL=http://localhost\n");
    // Token ficticio: no es un secreto real.
    $this->tokenFicticio = 'ghp_FICTICIO'.bin2hex(random_bytes(8));
    $this->authOrigen = $this->raiz.'/auth-origen.json';
    file_put_contents($this->authOrigen, json_encode(['github-oauth' => ['github.com' => $this->tokenFicticio]]));
    $this->salida = new BufferedOutput;
    $this->ninguno = new class extends ExecutableFinder
    {
        public function find(string $name, ?string $default = null, array $extraDirs = []): ?string
        {
            return null;
        }
    };
});

afterEach(function () {
    (new Filesystem)->remove($this->raiz);
});

function proyectoParaAuth(string $destino): Proyecto
{
    return new Proyecto(
        origen: base_path(),
        destino: $destino,
        nombre: 'Ferretería Pérez',
        slug: 'ferreteria-perez',
        entidad: Entidad::Hefesto,
        puertoApp: 8921,
        puertoDb: 8922,
    );
}

function dockerQueAnotaParaAuth(string $dir): ExecutableFinder
{
    $script = $dir.'/docker-anota';
    file_put_contents($script, "#!/bin/sh\nprintf '%s\\n' \"\${COMPOSER_AUTH_FILE:-<vacio>}\" >> \"".$dir."/docker-auth\"\nexit 0\n");
    chmod($script, 0o755);

    return new class($script) extends ExecutableFinder
    {
        public function __construct(private readonly string $docker) {}

        public function find(string $name, ?string $default = null, array $extraDirs = []): ?string
        {
            return $name === 'docker' ? $this->docker : null;
        }
    };
}

it('copia el auth.json al proyecto con permisos 0600 y sin imprimir el token', function () {
    (new PostGeneracion($this->salida, $this->ninguno, $this->authOrigen))
        ->correr(proyectoParaAuth($this->destino), new Post(docker: false, git: false, assets: false));

    $copia = $this->destino.'/auth.json';

    expect(is_file($copia))->toBeTrue()
        ->and(fileperms($copia) & 0o777)->toBe(0o600)
        ->and(file_get_contents($copia) === file_get_contents($this->authOrigen))->toBeTrue()
        ->and($this->salida->fetch())->not->toContain($this->tokenFicticio);
});

it('el auth.json nace en 0600 aunque el umask sea 0000 y el origen sea 0644, sin dejar temporales y restaurando el umask', function () {
    chmod($this->authOrigen, 0o644);
    $previo = umask(0o000);

    try {
        (new PostGeneracion($this->salida, $this->ninguno, $this->authOrigen))
            ->correr(proyectoParaAuth($this->destino), new Post(docker: false, git: false, assets: false));
        $umaskDespues = umask();
    } finally {
        umask($previo);
    }

    clearstatcache();

    expect(fileperms($this->destino.'/auth.json') & 0o777)->toBe(0o600)
        ->and(glob($this->destino.'/auth.json.tmp-*') ?: [])->toBe([])
        ->and($umaskDespues)->toBe(0o000);
});

it('con auth copiada y sin docker no repite los pasos manuales y apunta a hefesto:instalar', function () {
    (new PostGeneracion($this->salida, $this->ninguno, $this->authOrigen))
        ->correr(proyectoParaAuth($this->destino), new Post(docker: false, git: false, assets: false));

    $salida = $this->salida->fetch();

    expect($salida)->not->toContain('composer config --auth')
        ->and($salida)->toContain('make init')
        ->and($salida)->toContain('hefesto:instalar');
});

it('con auth copiada levanta docker con COMPOSER_AUTH_FILE del proyecto y nombra hefesto:instalar', function () {
    (new PostGeneracion($this->salida, dockerQueAnotaParaAuth($this->raiz), $this->authOrigen))
        ->correr(proyectoParaAuth($this->destino), new Post(docker: true, git: false, assets: false));

    expect(trim((string) file_get_contents($this->raiz.'/docker-auth')))->toBe($this->destino.'/auth.json')
        ->and($this->salida->fetch())->toContain('hefesto:instalar');
});

it('un auth de origen inválido es un error y no deja auth.json en el proyecto', function () {
    file_put_contents($this->authOrigen, '{"otra":"cosa"}');

    expect(fn () => (new PostGeneracion($this->salida, $this->ninguno, $this->authOrigen))
        ->correr(proyectoParaAuth($this->destino), new Post(docker: false, git: false, assets: false)))
        ->toThrow(ErrorDeGeneracion::class, '--composer-auth');

    expect(file_exists($this->destino.'/auth.json'))->toBeFalse();
});

it('new rechaza un --composer-auth inexistente antes de crear el destino', function () {
    $path = $this->raiz.'/bin-vacio';
    mkdir($path, 0o755, true);
    $proceso = new Process(
        [PHP_BINARY, base_path('bin/scaffold'), 'new', 'Ferreteria', $this->raiz.'/gen', '--shared=hefesto',
            '--no-up', '--no-git', '--no-assets', '--composer-auth='.$this->raiz.'/no-existe.json'],
        base_path(),
        ['PATH' => $path],
        null,
        120,
    );
    $proceso->run();

    expect($proceso->getExitCode())->toBe(1)
        ->and($proceso->getErrorOutput().$proceso->getOutput())->toContain('--composer-auth')
        ->and(file_exists($this->raiz.'/gen/ferreteria'))->toBeFalse();
});

it('--composer-auth se valida también con --dry-run: una ruta mala falla con 1 y no crea nada', function () {
    $path = $this->raiz.'/bin-vacio';
    mkdir($path, 0o755, true);
    $proceso = new Process(
        [PHP_BINARY, base_path('bin/scaffold'), 'new', 'Ferreteria', $this->raiz.'/gen', '--shared=hefesto',
            '--dry-run', '--no-up', '--no-git', '--no-assets', '--composer-auth='.$this->raiz.'/no-existe.json'],
        base_path(),
        ['PATH' => $path],
        null,
        120,
    );
    $proceso->run();

    expect($proceso->getExitCode())->toBe(1)
        ->and($proceso->getErrorOutput().$proceso->getOutput())->toContain('--composer-auth')
        ->and(file_exists($this->raiz.'/gen/ferreteria'))->toBeFalse();
});

it('la ayuda de new documenta --composer-auth y no lo guarda en el manifiesto', function () {
    expect(ComandoNew::AYUDA)->toContain('--composer-auth');
    expect((string) file_get_contents(base_path('presets/esquema.json')))->not->toContain('composer-auth');
});
```

### Pasos
1. Rojo: `bash $S/verificar.sh mejora-primer-uso 2 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Nucleo/ComposerAuthAlGenerarTest.php'`
2. Implementar.
3. Verde, con las suites vecinas: `bash $S/verificar.sh mejora-primer-uso 2 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Nucleo/ComposerAuthAlGenerarTest.php tests/Generador/Nucleo/PostGeneracionTest.php tests/Generador/Nucleo/SecretosDelEnvGeneradoTest.php tests/Generador/Nucleo/ComandoNewTest.php --exclude-group lento'`
4. PHPStan: `bash $S/verificar.sh mejora-primer-uso 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. Pint: `bash $S/verificar.sh mejora-primer-uso 2 './vendor/bin/pint --test generador/Generacion/PostGeneracion.php generador/Consola/ComandoNew.php tests/Generador/Nucleo/ComposerAuthAlGenerarTest.php'`
6. Commit: `feat(generador): --composer-auth crea la auth del proyecto en 0600 y el cierre apunta a hefesto:instalar`.

## Tarea 3 — Mailpit en el compose de desarrollo (el código MFA llega a un buzón local)

**Decidido por César (1-dic).** Archivos:
- `docker-compose.yml` (solo el servicio nuevo `mailpit`);
- `generador/Operaciones/Proyecto.php`, `generador/Manifiesto/PuertoLibre.php`, `tools/parametrizar-puertos.php`, `presets/completo/Preset.php:84-86` y `generador/Generacion/PostGeneracion.php`.

- **Servicio `mailpit`, solo en desarrollo**
  - Va únicamente en `docker-compose.yml`. **Nunca** en un compose de producción ni en `docker/`: el test lo comprueba.
  - Imagen `axllent/mailpit` con **tag fijo** (nada de `latest`). El constructor busca el tag estable vigente en la documentación oficial de Mailpit (context7 o la página del proyecto) y lo escribe; si no lo puede confirmar, lo anota en `bloqueo.md` y no inventa uno.
  - Red `scaffold_network`, `restart: unless-stopped`, `mem_limit: 128m`.
  - Publica **solo la interfaz web** y solo en loopback: `- "127.0.0.1:8003:8025"` (en el scaffold: app 8001 + 2). El SMTP (1025) **no se publica**: los otros contenedores lo alcanzan por la red de compose como `mailpit:1025`.
  - Comentario en el compose: «Solo desarrollo: el buzón no existe en producción».
- **Puerto por `PuertoLibre`**
  - `Proyecto` suma `public function puertoCorreo(): int` (`puertoApp + 2`) y el marcador `{puertoCorreo}` en `marcadores()`. No suma un parámetro al constructor (los tests existentes construyen `Proyecto` con argumentos con nombre).
  - `PuertoLibre::buscar()` y `comprobar()` exigen también `base + 2` libre (el bloque de 10 ya lo reserva). El mensaje de `comprobar()` pasa a «{app}, {app+1} o {app+2} ya están en uso (la app usa el puerto, la base el siguiente y el buzón de correo el tercero)…». Si `PuertoLibreTest.php` fija el texto viejo, se actualiza **solo** esa aserción.
  - `tools/parametrizar-puertos.php` acepta un tercer argumento opcional (`puertoCorreo`) y reescribe la línea `…:8025"` del servicio `mailpit` con el mismo método que usa para las otras (deduce el puerto vigente de las líneas `ports:` y muere si no la encuentra). Sin el tercer argumento se comporta como hoy.
  - `Preset.php` pasa `{puertoCorreo}` como tercer argumento y su `comprobar` exige `"{$p->puertoCorreo()}:8025\""` en el compose generado.
  - No entra en `scaffold.json` ni en `presets/esquema.json`: se deduce de `puertos.app`.
- **`.env` generado** (`PostGeneracion::escribirEnv()`, después de los secretos): `MAIL_MAILER=smtp`, `MAIL_HOST=mailpit`, `MAIL_PORT=1025`, con la misma regla de reemplazar la línea si existe y agregarla si no. El `.env.example` del scaffold **no cambia** (`MAIL_MAILER=log`).
- **Mensajes**: en `levantarDocker()` (tras «✔ Listo…») y en la rama sin Docker, una línea `   Correo local: http://127.0.0.1:{puertoCorreo} (Mailpit; ahí llega el código MFA)`.

### Test de aceptación — `tests/Generador/Nucleo/MailpitEnDesarrolloTest.php`

```php
<?php

declare(strict_types=1);

use Generador\Generacion\PostGeneracion;
use Generador\Manifiesto\Entidad;
use Generador\Manifiesto\ErrorDeManifiesto;
use Generador\Manifiesto\Post;
use Generador\Manifiesto\PuertoLibre;
use Generador\Operaciones\Proyecto;
use Symfony\Component\Console\Output\BufferedOutput;
use Symfony\Component\Filesystem\Filesystem;
use Symfony\Component\Process\ExecutableFinder;

beforeEach(function () {
    $this->destino = sys_get_temp_dir().'/scaffold-mailpit-'.bin2hex(random_bytes(4));
    mkdir($this->destino, 0o755, true);
    // Fixture propio: nunca se leen .env* reales.
    file_put_contents(
        $this->destino.'/.env.example',
        "APP_NAME=Laravel\nAPP_URL=http://localhost\nDB_PASSWORD=sistema_pass\nMAIL_MAILER=log\nMAIL_HOST=127.0.0.1\nMAIL_PORT=2525\n",
    );
    $this->salida = new BufferedOutput;
    $this->ninguno = new class extends ExecutableFinder
    {
        public function find(string $name, ?string $default = null, array $extraDirs = []): ?string
        {
            return null;
        }
    };
});

afterEach(function () {
    (new Filesystem)->remove($this->destino);
});

function proyectoParaCorreo(string $destino): Proyecto
{
    return new Proyecto(
        origen: base_path(),
        destino: $destino,
        nombre: 'Ferretería Pérez',
        slug: 'ferreteria-perez',
        entidad: Entidad::Hefesto,
        puertoApp: 8931,
        puertoDb: 8932,
    );
}

function bloqueDelServicioMailpit(): string
{
    $compose = (string) file_get_contents(base_path('docker-compose.yml'));
    preg_match('/^  mailpit:\n(.*?)(?=^  \S|^\S|\z)/ms', $compose, $m);

    return $m[1] ?? '';
}

it('el compose de desarrollo trae mailpit con tag fijo, solo la web y solo en loopback', function () {
    $bloque = bloqueDelServicioMailpit();

    expect($bloque)->not->toBe('')
        ->and($bloque)->toMatch('/image:\s*axllent\/mailpit:[0-9v][^\s]*/')
        ->and($bloque)->not->toContain(':latest')
        ->and($bloque)->toMatch('/- "127\.0\.0\.1:\d+:8025"/')
        ->and($bloque)->not->toContain('1025:')
        ->and($bloque)->not->toContain('0.0.0.0')
        ->and($bloque)->not->toContain('BIND_HOST');
});

it('mailpit no está en ningún compose de producción ni en docker/', function () {
    $otros = array_merge(
        glob(base_path('docker-compose*.yml')) ?: [],
        glob(base_path('docker/*compose*.yml')) ?: [],
        glob(base_path('docker/**/*compose*.yml')) ?: [],
    );
    $otros = array_filter($otros, fn (string $ruta): bool => basename($ruta) !== 'docker-compose.yml' || dirname($ruta) !== base_path());

    foreach ($otros as $ruta) {
        expect((string) file_get_contents($ruta))->not->toContain('mailpit', "mailpit no va en {$ruta}");
    }
});

it('Proyecto deduce el puerto del correo como app + 2 y lo expone como marcador', function () {
    $proyecto = proyectoParaCorreo($this->destino);

    expect($proyecto->puertoCorreo())->toBe(8933)
        ->and($proyecto->marcadores()['{puertoCorreo}'] ?? null)->toBe('8933');
});

it('un bloque con el puerto del correo (app + 2) ocupado se salta', function () {
    $puerto = PuertoLibre::buscar(8001, fn (int $p): bool => $p === 8003);

    expect($puerto)->toBe(8011);
});

it('comprobar rechaza un puerto de app cuyo correo (app + 2) está ocupado', function () {
    expect(fn () => PuertoLibre::comprobar(8001, fn (int $p): bool => $p === 8003))
        ->toThrow(ErrorDeManifiesto::class);
});

it('el .env generado apunta el correo al buzón local y no toca el .env.example', function () {
    (new PostGeneracion($this->salida, $this->ninguno))
        ->correr(proyectoParaCorreo($this->destino), new Post(docker: false, git: false, assets: false));

    $env = (string) file_get_contents($this->destino.'/.env');

    expect($env)->toContain("MAIL_MAILER=smtp\n")
        ->and($env)->toContain("MAIL_HOST=mailpit\n")
        ->and($env)->toContain("MAIL_PORT=1025\n")
        ->and($env)->not->toContain('MAIL_MAILER=log')
        ->and((string) file_get_contents($this->destino.'/.env.example'))->toContain("MAIL_MAILER=log\n");
});

it('la salida dice dónde está el buzón local', function () {
    (new PostGeneracion($this->salida, $this->ninguno))
        ->correr(proyectoParaCorreo($this->destino), new Post(docker: false, git: false, assets: false));

    expect($this->salida->fetch())->toContain('http://127.0.0.1:8933');
});
```

### Pasos
1. Rojo: `bash $S/verificar.sh mejora-primer-uso 3 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Nucleo/MailpitEnDesarrolloTest.php'`
2. Implementar.
3. Verde, con las suites vecinas que ven el compose y los puertos: `bash $S/verificar.sh mejora-primer-uso 3 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/Nucleo/MailpitEnDesarrolloTest.php tests/Generador/Nucleo/PuertoLibreTest.php tests/Generador/Nucleo/PresetsRealesTest.php tests/Generador/Nucleo/ContratosDePresetsTest.php tests/Generador/Nucleo/SecretosDelEnvGeneradoTest.php tests/Generador/Nucleo/PostGeneracionTest.php --exclude-group lento'`
4. PHPStan: `bash $S/verificar.sh mejora-primer-uso 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. Pint: `bash $S/verificar.sh mejora-primer-uso 3 './vendor/bin/pint --test generador/Operaciones/Proyecto.php generador/Manifiesto/PuertoLibre.php generador/Generacion/PostGeneracion.php presets/completo/Preset.php tests/Generador/Nucleo/MailpitEnDesarrolloTest.php'`
6. Si algún test existente de compose Postgres (`tools/aplicar-motor-db.php`) falla porque reescribe el compose sin conservar `mailpit`, se corrige el motor para conservarlo y se anota; no se quita el servicio.
7. Commit: `feat(generador): mailpit en el compose de desarrollo y el .env generado apunta el correo al buzón local`.

## Tarea 4 — Aviso de arranque en producción: MFA encendida sin canal de correo (no bloquea)

**Decidido por César (1-dic).** **Archivo:** `app/Support/Seguridad/ArranqueDeProduccion.php`.

- En `comprobar()` (`:57-70`), **después** de la guarda que lanza `RuntimeException` por `problemas()`, llamar a un método privado `avisarSiElCodigoMfaNoLlega()`:
  - solo en producción (`app()->environment('production')`), con `config('mfa.enabled')` verdadero (`filter_var(..., FILTER_VALIDATE_BOOL)`) y `config('mail.default')` en `['log', 'array']`;
  - escribe un único `Log::warning("MFA encendida con MAIL_MAILER={$mailer}: el código de verificación no le llega a nadie y el panel queda cerrado. Configurar MAIL_* con un SMTP real.")`, **sin contexto** (nunca host, usuario, contraseña ni remitente);
  - **no lanza**: el arranque sigue.
- Se agrega `use Illuminate\Support\Facades\Log;` y una línea al docblock de la clase explicando que este caso avisa y no bloquea (puede tumbar islas vivas).
- No se cambia `problemas()` ni lo que ya bloquea.

### Test de aceptación — `tests/Feature/ArranqueDeProduccionAvisoDeMfaTest.php`

```php
<?php

declare(strict_types=1);

use App\Support\Seguridad\ArranqueDeProduccion;
use Illuminate\Support\Facades\Log;

/**
 * Una producción sin ningún otro problema: así `comprobar()` solo puede avisar.
 * Si `problemas(true)` no queda vacío, se ajustan estas claves a las que lee
 * Hefesto\Shared\Seguridad\SegundoFactorEnProduccion (se lee en vendor/), no el código.
 */
function produccionSinProblemas(string $mailer): void
{
    app()->detectEnvironment(fn () => 'production');
    config([
        'app.key' => 'base64:'.base64_encode(str_repeat('a', 32)),
        'app.url' => 'https://ferreteria.cl',
        'mfa.enabled' => true,
        'mfa.show_code' => false,
        'session.secure' => true,
        'session.cookie' => '__Host-sesion',
        'session.path' => '/',
        'session.domain' => null,
        'mail.default' => $mailer,
        'mail.mailers.smtp.password' => 'clave-smtp-ficticia',
    ]);
}

it('el fixture de producción no tiene otros problemas', function () {
    produccionSinProblemas('log');

    expect(ArranqueDeProduccion::problemas(true))->toBe([]);
});

it('con MFA encendida y mailer log avisa y NO lanza', function () {
    produccionSinProblemas('log');
    Log::spy();

    ArranqueDeProduccion::comprobar();

    Log::shouldHaveReceived('warning')->once()->withArgs(
        fn (string $mensaje, array $contexto = []): bool => str_contains($mensaje, 'MAIL_MAILER=log')
            && ! str_contains($mensaje, 'clave-smtp-ficticia')
            && $contexto === [],
    );
});

it('con mailer array también avisa y no lanza', function () {
    produccionSinProblemas('array');
    Log::spy();

    ArranqueDeProduccion::comprobar();

    Log::shouldHaveReceived('warning')->once()->withArgs(
        fn (string $mensaje): bool => str_contains($mensaje, 'MAIL_MAILER=array'),
    );
});

it('con un SMTP real no avisa', function () {
    produccionSinProblemas('smtp');
    Log::spy();

    ArranqueDeProduccion::comprobar();

    Log::shouldNotHaveReceived('warning');
});

it('con la MFA apagada no avisa del canal (eso ya lo bloquea problemas())', function () {
    produccionSinProblemas('log');
    config(['mfa.enabled' => false]);
    Log::spy();

    expect(fn () => ArranqueDeProduccion::comprobar())->toThrow(RuntimeException::class);
    Log::shouldNotHaveReceived('warning');
});

it('fuera de producción no avisa', function () {
    produccionSinProblemas('log');
    app()->detectEnvironment(fn () => 'local');
    Log::spy();

    ArranqueDeProduccion::comprobar();

    Log::shouldNotHaveReceived('warning');
});
```

### Pasos
1. Rojo: `bash $S/verificar.sh mejora-primer-uso 4 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/ArranqueDeProduccionAvisoDeMfaTest.php'`
2. Implementar.
3. Verde: `bash $S/verificar.sh mejora-primer-uso 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/ArranqueDeProduccionAvisoDeMfaTest.php'`
   - Después, los tests existentes que nombran la clase: el constructor los lista con `grep -rl ArranqueDeProduccion tests` y los corre con `bash $S/verificar.sh mejora-primer-uso 4 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest <esas rutas literales>'`; ninguno puede cambiar.
4. PHPStan: `bash $S/verificar.sh mejora-primer-uso 4 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. Pint: `bash $S/verificar.sh mejora-primer-uso 4 './vendor/bin/pint --test app/Support/Seguridad/ArranqueDeProduccion.php tests/Feature/ArranqueDeProduccionAvisoDeMfaTest.php'`
6. Commit: `feat(seguridad): aviso de arranque cuando la MFA está encendida y el correo no llega a nadie (no bloquea)`.

## Tarea 5 — Dominio `PuestaEnMarcha` y `hefesto:puesta-en-marcha`

**Archivos nuevos** en `app/Support/PuestaEnMarcha/`:
- `Estado.php`: `enum Estado: string { case Lista = 'lista'; case Pendiente = 'pendiente'; case Bloquea = 'bloquea'; }`.
- `Resultado.php`: `final readonly class Resultado` con `public Estado $estado`, `public string $detalle` y `public ?string $accion = null`, más los constructores estáticos `lista(string $detalle)`, `pendiente(string $detalle, ?string $accion = null)` y `bloquea(string $detalle, ?string $accion = null)`.
- `Verificacion.php`: interface con `clave(): string` (kebab-case estable, contrato del JSON), `titulo(): string` y `evaluar(): Resultado`.
- `PuestaEnMarcha.php`:
  - `final class`, `public const ETIQUETA = 'hefesto.puesta-en-marcha'`;
  - constructor `(iterable $verificaciones)` con `@param iterable<Verificacion>`;
  - `evaluar(): list<array{clave: string, titulo: string, estado: string, detalle: string, accion: ?string}>`, en el orden de registro;
  - si una verificación lanza `Throwable`, su fila es `bloquea` con detalle `'No se pudo evaluar ('.class_basename($e).').'`, **sin** `getMessage()` (puede traer SQL o rutas);
  - `bloquea(): bool` y `lista(): bool` (todas en `lista`).
- `Verificaciones/MigracionesAlDia.php`:
  - constructor `(?string $ruta = null)`; el valor por omisión es `database_path('migrations')` más `app('migrator')->paths()`;
  - pendientes = archivos de `app('migrator')->getMigrationFiles($rutas)` menos `getRepository()->getRan()`; si el repositorio no existe, todas cuentan como pendientes;
  - con 0 pendientes queda `lista('Sin migraciones pendientes.')`;
  - si hay pendientes, `bloquea("{$n} migración(es) pendiente(s).", $accion)`:
    - `$accion` en producción es `'Revisar el SQL y aplicarlas con el workflow «Migrar» (README-despliegue.md).'`;
    - en el resto, `'php artisan migrate'`;
  - **nunca migra**.
- `Verificaciones/HayCuentaDuena.php`:
  - cuenta `User` con el rol `GuardaDeRolAdministrador::rolQueLoPuedeTodo()` (vía `whereHas('roles', …)`) y correo que **no** termine en `@example.com`, **sin distinguir mayúsculas** (`whereRaw('LOWER(email) NOT LIKE ?', ['%@example.com'])`);
  - un usuario con correo real pero **sin** el rol no cuenta;
  - si hay al menos una, queda `lista("{$n} cuenta(s) dueña(s).")`, sin correos;
  - si no, `bloquea('No hay cuenta dueña: las de demostración @example.com no cuentan.', 'php artisan hefesto:instalar')`.
- `Verificaciones/CuentasDeDemostracion.php`:
  - `public const array CORREOS = ['admin@example.com', 'user@example.com']`; cuenta los `User` cuyo `LOWER(email)` está en esa lista (`whereRaw('LOWER(email) IN (?, ?)', self::CORREOS)`);
  - con 0, `lista('Sin cuentas de demostración.')`;
  - con alguna, el detalle es «Hay {$n} cuenta(s) de demostración con contraseña conocida.» (sin correos) y la acción «Borrarlas desde Usuarios en el panel antes de entregar el sistema.»:
    - en `app()->environment(['local', 'testing'])` queda `pendiente`;
    - en cualquier otro entorno queda `bloquea`.
- `Verificaciones/CanalDeMfa.php`:
  - con `! config('mfa.enabled')`:
    - en local y testing queda `pendiente('La MFA está apagada.', 'MFA_ENABLED=true')`;
    - **fuera de local y testing queda `bloquea('La MFA está apagada: el panel quedaría detrás de una contraseña sola.', 'MFA_ENABLED=true')`**;
  - con `config('mail.default')` en `['log', 'array']`:
    - en local y testing, queda `pendiente("El código MFA no sale por correo (MAIL_MAILER={$m}): en local queda en storage/logs/laravel.log.", 'Usar el buzón Mailpit del proyecto: MAIL_MAILER=smtp, MAIL_HOST=mailpit, MAIL_PORT=1025 (bandeja en http://127.0.0.1:<puerto de la app + 2>).')`;
    - fuera de local y testing, queda `bloquea("El código MFA no le llega a nadie (MAIL_MAILER={$m}): el panel queda cerrado para todos.", 'Configurar MAIL_* con un SMTP real.')`;
  - con `config("mail.mailers.{$m}.host") === 'mailpit'`:
    - en local y testing, `lista('El código MFA llega al buzón Mailpit local.')`;
    - fuera de ellos, `bloquea('MAIL_HOST=mailpit no existe fuera de desarrollo: el código MFA no le llega a nadie.', 'Configurar MAIL_* con un SMTP real.')`;
  - en otro caso, `lista("El código MFA sale por correo ({$m}).")`.
- `app/Providers/AppServiceProvider.php`, en `register()`:
  - `$this->app->tag([MigracionesAlDia::class, HayCuentaDuena::class, CuentasDeDemostracion::class, CanalDeMfa::class], PuestaEnMarcha::ETIQUETA);`
  - `$this->app->bind(PuestaEnMarcha::class, fn ($app) => new PuestaEnMarcha($app->tagged(PuestaEnMarcha::ETIQUETA)));`
- `app/Console/Commands/PuestaEnMarchaCommand.php`:
  - firma `hefesto:puesta-en-marcha {--json : Salida JSON}`;
  - sin `--json` imprime una tabla (`✔`/`!`/`✘`, título, detalle, acción) con el encabezado «Puesta en marcha»;
  - con `--json` escribe una sola línea `{"lista": bool, "bloquea": bool, "verificaciones": [...]}`;
  - sale con `1` si `bloquea()` y con `0` en otro caso.

### Test de aceptación — `tests/Feature/PuestaEnMarchaTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\GuardaDeRolAdministrador;
use App\Support\PuestaEnMarcha\Estado;
use App\Support\PuestaEnMarcha\PuestaEnMarcha;
use App\Support\PuestaEnMarcha\Resultado;
use App\Support\PuestaEnMarcha\Verificacion;
use App\Support\PuestaEnMarcha\Verificaciones\CanalDeMfa;
use App\Support\PuestaEnMarcha\Verificaciones\CuentasDeDemostracion;
use App\Support\PuestaEnMarcha\Verificaciones\HayCuentaDuena;
use App\Support\PuestaEnMarcha\Verificaciones\MigracionesAlDia;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Spatie\Permission\Models\Role;
use Symfony\Component\Filesystem\Filesystem;

uses(RefreshDatabase::class);

function duenaParaPuestaEnMarcha(string $email): User
{
    $rol = GuardaDeRolAdministrador::rolQueLoPuedeTodo();
    Role::firstOrCreate(['name' => $rol, 'guard_name' => 'web']);
    $usuario = User::create(['name' => 'Rosa Pérez', 'email' => $email, 'password' => 'Ferreteria-2026-segura']);
    $usuario->assignRole($rol);

    return $usuario;
}

function usuarioSinRolParaPuestaEnMarcha(string $email): User
{
    return User::create(['name' => 'Sin Rol', 'email' => $email, 'password' => 'Ferreteria-2026-segura']);
}

it('el núcleo registra sus cuatro verificaciones, en orden', function () {
    $claves = array_column(app(PuestaEnMarcha::class)->evaluar(), 'clave');

    expect(array_slice($claves, 0, 4))->toBe(['migraciones', 'cuenta-duena', 'cuentas-de-demostracion', 'canal-mfa']);
});

it('con la base migrada, las migraciones quedan listas', function () {
    expect((new MigracionesAlDia)->evaluar()->estado)->toBe(Estado::Lista);
});

it('una migración pendiente bloquea y dice cómo migrar, sin migrar', function () {
    $dir = sys_get_temp_dir().'/pem-migr-'.bin2hex(random_bytes(4));
    mkdir($dir, 0o755, true);
    file_put_contents($dir.'/2099_01_01_000000_tabla_que_no_debe_existir.php', "<?php\nreturn new class extends Illuminate\\Database\\Migrations\\Migration { public function up(): void { Illuminate\\Support\\Facades\\Schema::create('tabla_que_no_debe_existir', fn (\$t) => \$t->id()); } };\n");

    $resultado = (new MigracionesAlDia($dir))->evaluar();
    (new Filesystem)->remove($dir);

    expect($resultado->estado)->toBe(Estado::Bloquea)
        ->and($resultado->accion)->toBe('php artisan migrate')
        ->and(Illuminate\Support\Facades\Schema::hasTable('tabla_que_no_debe_existir'))->toBeFalse();
});

it('en producción la acción para migrar es el workflow Migrar', function () {
    $dir = sys_get_temp_dir().'/pem-migr-'.bin2hex(random_bytes(4));
    mkdir($dir, 0o755, true);
    file_put_contents($dir.'/2099_01_01_000001_otra.php', "<?php\nreturn new class extends Illuminate\\Database\\Migrations\\Migration { public function up(): void {} };\n");
    app()->detectEnvironment(fn () => 'production');

    $resultado = (new MigracionesAlDia($dir))->evaluar();
    (new Filesystem)->remove($dir);

    expect($resultado->accion)->toContain('Migrar');
});

it('sin cuenta dueña bloquea y apunta a hefesto:instalar', function () {
    $resultado = (new HayCuentaDuena)->evaluar();

    expect($resultado->estado)->toBe(Estado::Bloquea)
        ->and($resultado->accion)->toBe('php artisan hefesto:instalar');
});

it('las cuentas de demostración @example.com no cuentan como dueña', function () {
    duenaParaPuestaEnMarcha('admin@example.com');

    expect((new HayCuentaDuena)->evaluar()->estado)->toBe(Estado::Bloquea);
});

it('la regla de @example.com no distingue mayúsculas: Admin@EXAMPLE.com es de demostración', function () {
    duenaParaPuestaEnMarcha('Admin@EXAMPLE.com');

    expect((new HayCuentaDuena)->evaluar()->estado)->toBe(Estado::Bloquea);
});

it('un usuario con correo real pero sin el rol no cuenta como dueña', function () {
    usuarioSinRolParaPuestaEnMarcha('rosa@ferreteria.cl');

    expect((new HayCuentaDuena)->evaluar()->estado)->toBe(Estado::Bloquea);
});

it('con una dueña real queda lista y no imprime su correo', function () {
    duenaParaPuestaEnMarcha('rosa@ferreteria.cl');

    $resultado = (new HayCuentaDuena)->evaluar();

    expect($resultado->estado)->toBe(Estado::Lista)
        ->and($resultado->detalle)->not->toContain('rosa@ferreteria.cl');
});

it('sin cuentas de demostración queda lista', function () {
    expect((new CuentasDeDemostracion)->evaluar()->estado)->toBe(Estado::Lista);
});

it('en local las cuentas de demostración quedan pendientes y no se imprimen sus correos', function () {
    usuarioSinRolParaPuestaEnMarcha('admin@example.com');
    app()->detectEnvironment(fn () => 'local');

    $resultado = (new CuentasDeDemostracion)->evaluar();

    expect($resultado->estado)->toBe(Estado::Pendiente)
        ->and($resultado->detalle)->not->toContain('admin@example.com');
});

it('fuera de local las cuentas de demostración bloquean, también con otra capitalización', function () {
    usuarioSinRolParaPuestaEnMarcha('USER@Example.com');
    app()->detectEnvironment(fn () => 'production');

    expect((new CuentasDeDemostracion)->evaluar()->estado)->toBe(Estado::Bloquea);

    app()->detectEnvironment(fn () => 'staging');

    expect((new CuentasDeDemostracion)->evaluar()->estado)->toBe(Estado::Bloquea);
});

it('MFA con mailer log en producción bloquea: el código no llega a nadie', function () {
    config(['mfa.enabled' => true, 'mail.default' => 'log']);
    app()->detectEnvironment(fn () => 'production');

    $resultado = (new CanalDeMfa)->evaluar();

    expect($resultado->estado)->toBe(Estado::Bloquea)
        ->and($resultado->detalle)->toContain('MAIL_MAILER=log');
});

it('MFA con mailer array fuera de local también bloquea', function () {
    config(['mfa.enabled' => true, 'mail.default' => 'array']);
    app()->detectEnvironment(fn () => 'staging');

    expect((new CanalDeMfa)->evaluar()->estado)->toBe(Estado::Bloquea);
});

it('en local con mailer log queda pendiente, dice dónde está el código y apunta a Mailpit', function () {
    config(['mfa.enabled' => true, 'mail.default' => 'log']);
    app()->detectEnvironment(fn () => 'local');

    $resultado = (new CanalDeMfa)->evaluar();

    expect($resultado->estado)->toBe(Estado::Pendiente)
        ->and($resultado->detalle)->toContain('storage/logs/laravel.log')
        ->and($resultado->accion)->toContain('Mailpit')
        ->and($resultado->accion)->toContain('MAIL_HOST=mailpit')
        ->and($resultado->accion)->toContain('MAIL_PORT=1025');
});

it('en local con SMTP hacia mailpit queda lista', function () {
    config(['mfa.enabled' => true, 'mail.default' => 'smtp', 'mail.mailers.smtp.host' => 'mailpit']);
    app()->detectEnvironment(fn () => 'local');

    $resultado = (new CanalDeMfa)->evaluar();

    expect($resultado->estado)->toBe(Estado::Lista)
        ->and($resultado->detalle)->toContain('Mailpit');
});

it('MAIL_HOST=mailpit en producción bloquea: ese buzón no existe allí', function () {
    config(['mfa.enabled' => true, 'mail.default' => 'smtp', 'mail.mailers.smtp.host' => 'mailpit']);
    app()->detectEnvironment(fn () => 'production');

    expect((new CanalDeMfa)->evaluar()->estado)->toBe(Estado::Bloquea);
});

it('con la MFA apagada: pendiente en local y testing', function () {
    config(['mfa.enabled' => false]);
    app()->detectEnvironment(fn () => 'local');

    expect((new CanalDeMfa)->evaluar()->estado)->toBe(Estado::Pendiente);

    app()->detectEnvironment(fn () => 'testing');

    expect((new CanalDeMfa)->evaluar()->estado)->toBe(Estado::Pendiente);
});

it('con la MFA apagada fuera de local y testing bloquea', function () {
    config(['mfa.enabled' => false]);
    app()->detectEnvironment(fn () => 'production');

    $resultado = (new CanalDeMfa)->evaluar();

    expect($resultado->estado)->toBe(Estado::Bloquea)
        ->and($resultado->accion)->toBe('MFA_ENABLED=true');

    app()->detectEnvironment(fn () => 'staging');

    expect((new CanalDeMfa)->evaluar()->estado)->toBe(Estado::Bloquea);
});

it('con SMTP el canal de MFA queda listo', function () {
    config(['mfa.enabled' => true, 'mail.default' => 'smtp']);
    app()->detectEnvironment(fn () => 'production');

    expect((new CanalDeMfa)->evaluar()->estado)->toBe(Estado::Lista);
});

it('una verificación que revienta cuenta como bloqueo sin filtrar su mensaje', function () {
    $mala = new class implements Verificacion
    {
        public function clave(): string
        {
            return 'mala';
        }

        public function titulo(): string
        {
            return 'Mala';
        }

        public function evaluar(): Resultado
        {
            throw new RuntimeException('SQLSTATE detalle-interno');
        }
    };

    $puesta = new PuestaEnMarcha([$mala]);
    $fila = $puesta->evaluar()[0];

    expect($fila['estado'])->toBe('bloquea')
        ->and($fila['detalle'])->not->toContain('detalle-interno')
        ->and($puesta->bloquea())->toBeTrue()
        ->and($puesta->lista())->toBeFalse();
});

it('un módulo suma su verificación con la etiqueta, sin tocar el núcleo', function () {
    $emisor = new class implements Verificacion
    {
        public function clave(): string
        {
            return 'emisor';
        }

        public function titulo(): string
        {
            return 'Datos de la empresa (emisor)';
        }

        public function evaluar(): Resultado
        {
            return Resultado::pendiente('Falta la razón social.', 'Completar el emisor');
        }
    };
    app()->instance('verificacion.emisor.prueba', $emisor);
    app()->tag(['verificacion.emisor.prueba'], PuestaEnMarcha::ETIQUETA);

    expect(array_column(app(PuestaEnMarcha::class)->evaluar(), 'clave'))->toContain('emisor');
});

it('el comando sale con 1 si algo bloquea y el JSON trae cada verificación', function () {
    config(['mail.default' => 'smtp']);

    $codigo = Artisan::call('hefesto:puesta-en-marcha', ['--json' => true]);
    $json = json_decode(trim(Artisan::output()), true, flags: JSON_THROW_ON_ERROR);

    expect($codigo)->toBe(1)
        ->and($json['bloquea'])->toBeTrue()
        ->and($json['lista'])->toBeFalse()
        ->and(array_column($json['verificaciones'], 'clave'))->toContain('cuenta-duena');
});

it('con dueña, base migrada y correo real sale con 0 y muestra la tabla', function () {
    config(['mfa.enabled' => true, 'mail.default' => 'smtp']);
    duenaParaPuestaEnMarcha('rosa@ferreteria.cl');

    $this->artisan('hefesto:puesta-en-marcha')
        ->expectsOutputToContain('Puesta en marcha')
        ->assertExitCode(0);
});
```

### Pasos
1. Rojo: `bash $S/verificar.sh mejora-primer-uso 5 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/PuestaEnMarchaTest.php'`
   - Si el rojo es por la migración de `personas` en SQLite (ver Diagnóstico) y no por las clases que faltan, se anota en `bloqueo.md` con la salida y se sigue con las Tareas 7 y 6.
2. Implementar.
3. Verde: `bash $S/verificar.sh mejora-primer-uso 5 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/PuestaEnMarchaTest.php'`
4. PHPStan: `bash $S/verificar.sh mejora-primer-uso 5 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. Pint: `bash $S/verificar.sh mejora-primer-uso 5 './vendor/bin/pint --test app/Support/PuestaEnMarcha app/Console/Commands/PuestaEnMarchaCommand.php app/Providers/AppServiceProvider.php tests/Feature/PuestaEnMarchaTest.php'`
6. Commit: `feat(puesta-en-marcha): lista verificable de lo que falta para operar, extensible por módulo`.

## Tarea 6 — `hefesto:instalar`: la cuenta dueña con 3 preguntas, sin secretos en argv

**Archivos nuevos:**
- `app/Support/PuestaEnMarcha/SembradorDeEjemplo.php`: interface con `public const ETIQUETA = 'hefesto.datos-de-ejemplo'`, `titulo(): string` y `sembrar(): void`.
- `app/Console/Commands/Instalar.php`, con `use EntradaComoTexto`.

Firma:

```
hefesto:instalar
    {--email= : Correo de la cuenta dueña}
    {--name= : Nombre de la cuenta dueña}
    {--password-file= : Archivo con la contraseña (sin terminal); nunca la contraseña en la línea de comandos}
    {--skip-shield : No regenerar los permisos de Shield}
    {--datos-de-ejemplo : Sembrar los datos de ejemplo que registran los módulos (nunca en producción)}
```

**No** existe `--password` ni `--admin-password`.

Orden de `handle()`:
1. Con `--datos-de-ejemplo` en `app()->isProduction()`: error «Los datos de ejemplo no se siembran en producción.» y salida 1, **antes de tocar nada**.
2. Con `config('app.key')` vacía: error con `php artisan key:generate` y salida 1.
3. Base de datos:
   - si `DB::connection()->getPdo()` lanza, error «Sin conexión a la base de datos.» (sin `getMessage()`) y salida 1;
   - después, `app(MigracionesAlDia::class)->evaluar()`: si es `Bloquea`, imprime el detalle y la `accion` y sale con 1;
   - **nunca** llama a `migrate`.
4. Si no es `--skip-shield`: `Artisan::call('shield:generate', ['--all' => true, '--panel' => 'admin', '--option' => 'permissions', '--no-interaction' => true])`, igual que `ProvisionEnvironment.php:38-50`.
5. `Artisan::call('db:seed', ['--class' => RolesSeeder::class, '--force' => true])` y lo mismo con `OnboardingToursSeeder`; después, `forgetCachedPermissions()`.
6. Si `app(HayCuentaDuena::class)->evaluar()->estado === Estado::Lista`: imprime «Ya hay una cuenta dueña: no se crea otra.» y salta al paso 8.
7. Crear la dueña.
   - **Correo**: `--email`, o `ask('Correo de la cuenta dueña')`. Se valida `required|email|unique:users,email` con `Validator`; si falla, se muestran los errores y sale con 1.
   - **Nombre**: `--name`, o `ask('Nombre de la cuenta dueña')`. Es obligatorio.
   - **Contraseña con `--password-file`**:
     - si no es un archivo legible, error «--password-file: no se puede leer el archivo (en Docker hay que montarlo: -v /ruta/clave:/run/clave:ro, legible por el uid de la app).» y salida 1;
     - si se lee, se usa el contenido con `rtrim($c, "\r\n")`.
   - **Contraseña con terminal** (`$this->input->isInteractive()`): `secret('Contraseña')` y `secret('Repite la contraseña')`. Si no coinciden, error «Las contraseñas no coinciden.» y salida 1.
   - **Sin archivo ni terminal**: error «Falta la contraseña: usa --password-file o una terminal.» y salida 1.
   - **Validación**: `Validator::make(['password' => $p], ['password' => ['required', Password::defaults()]])`. Si falla, se muestran los mensajes (nunca el valor) y sale con 1 **sin crear nada**.
     - Con `config('seguridad.filtraciones.modo') !== 'apagado'`, tras los mensajes se agrega una línea: «Si el servidor no tiene salida a internet no puede comprobar contraseñas filtradas: fija SEGURIDAD_FILTRACIONES=apagado solo si de verdad no hay acceso (config/seguridad.php).». Con `apagado` la línea no sale.
   - **Alta**, dentro de `DB::transaction` y de un `try/catch (Throwable $e)`:
     - `User::create([...])` (el cast `hashed` cifra la contraseña) y `assignRole(GuardaDeRolAdministrador::rolQueLoPuedeTodo())`, nunca `syncRoles`;
     - si lanza, error «No se pudo crear la cuenta dueña (".class_basename($e).")» y salida 1. **Nunca** `getMessage()`, ni valores enlazados, ni el correo, ni el hash;
     - nada queda a medias (la transacción revierte).
   - Mensaje: «✅ Cuenta dueña creada.», sin el correo.
8. Con `--datos-de-ejemplo`:
   - recorre `app()->tagged(SembradorDeEjemplo::ETIQUETA)`, imprime el título de cada uno y llama a `sembrar()`;
   - si no hay ninguno, imprime «Ningún módulo trae datos de ejemplo.».
9. Imprime la lista y **guarda su código de salida**: `$codigo = $this->call('hefesto:puesta-en-marcha');`.
10. Aviso final de cuentas de demostración: `app(CuentasDeDemostracion::class)->evaluar()`; si no es `Lista`, `$this->warn()` con su detalle y su acción (sin correos).
11. **Sale con `$codigo`**: distinto de 0 si algo de la lista bloquea. La cuenta, si se creó, ya quedó creada (la salida solo informa).

### Test de aceptación — `tests/Feature/InstalarTest.php`

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\GuardaDeRolAdministrador;
use App\Support\PuestaEnMarcha\PuestaEnMarcha;
use App\Support\PuestaEnMarcha\Resultado;
use App\Support\PuestaEnMarcha\SembradorDeEjemplo;
use App\Support\PuestaEnMarcha\Verificacion;
use App\Support\PuestaEnMarcha\Verificaciones\MigracionesAlDia;
use Illuminate\Contracts\Validation\UncompromisedVerifier;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\Hash;
use Illuminate\Support\Facades\Schema;
use Spatie\Permission\Models\Role;
use Symfony\Component\Filesystem\Filesystem;

uses(RefreshDatabase::class);

const CLAVE_BUENA_INSTALAR = 'Ferreteria-2026-segura';

function archivoDeClaveParaInstalar(string $clave): string
{
    $ruta = (string) tempnam(sys_get_temp_dir(), 'clave-instalar-');
    file_put_contents($ruta, $clave."\n");

    return $ruta;
}

/** @return array<string, mixed> */
function opcionesDeInstalar(string $archivo, string $email = 'rosa@ferreteria.cl'): array
{
    return [
        '--skip-shield' => true,
        '--email' => $email,
        '--name' => 'Rosa Pérez',
        '--password-file' => $archivo,
        '--no-interaction' => true,
    ];
}

afterEach(function () {
    foreach (glob(sys_get_temp_dir().'/clave-instalar-*') ?: [] as $archivo) {
        @unlink($archivo);
    }
});

it('crea la cuenta dueña con 3 preguntas y le da el rol que lo puede todo', function () {
    $this->artisan('hefesto:instalar --skip-shield')
        ->expectsQuestion('Correo de la cuenta dueña', 'rosa@ferreteria.cl')
        ->expectsQuestion('Nombre de la cuenta dueña', 'Rosa Pérez')
        ->expectsQuestion('Contraseña', CLAVE_BUENA_INSTALAR)
        ->expectsQuestion('Repite la contraseña', CLAVE_BUENA_INSTALAR)
        ->expectsOutputToContain('Puesta en marcha')
        ->assertSuccessful();

    $duena = User::where('email', 'rosa@ferreteria.cl')->firstOrFail();

    expect($duena->hasRole(GuardaDeRolAdministrador::rolQueLoPuedeTodo()))->toBeTrue()
        ->and($duena->name)->toBe('Rosa Pérez')
        ->and(Hash::check(CLAVE_BUENA_INSTALAR, $duena->password))->toBeTrue();
});

it('sin terminal lee la contraseña de --password-file (sin el salto final) y no la imprime', function () {
    $this->artisan('hefesto:instalar', opcionesDeInstalar(archivoDeClaveParaInstalar(CLAVE_BUENA_INSTALAR)))
        ->doesntExpectOutputToContain(CLAVE_BUENA_INSTALAR)
        ->doesntExpectOutputToContain('rosa@ferreteria.cl')
        ->assertSuccessful();

    expect(Hash::check(CLAVE_BUENA_INSTALAR, (string) User::where('email', 'rosa@ferreteria.cl')->value('password')))->toBeTrue();
});

it('no existe opción para pasar la contraseña en la línea de comandos', function () {
    $definicion = Artisan::all()['hefesto:instalar']->getDefinition();

    expect($definicion->hasOption('password'))->toBeFalse()
        ->and($definicion->hasOption('admin-password'))->toBeFalse()
        ->and($definicion->hasOption('password-file'))->toBeTrue();
});

it('rechaza una contraseña que no cumple Password::defaults y no crea la cuenta', function () {
    $this->artisan('hefesto:instalar', opcionesDeInstalar(archivoDeClaveParaInstalar('corta1')))
        ->assertExitCode(1);

    expect(User::where('email', 'rosa@ferreteria.cl')->exists())->toBeFalse();
});

it('si no se puede comprobar contra filtraciones (modo cerrado) rechaza y dice cómo apagarlo solo sin internet', function () {
    config(['seguridad.filtraciones.modo' => 'cerrado']);
    app()->instance(UncompromisedVerifier::class, new class implements UncompromisedVerifier
    {
        public function verify($data): bool
        {
            return false;
        }
    });

    $this->artisan('hefesto:instalar', opcionesDeInstalar(archivoDeClaveParaInstalar(CLAVE_BUENA_INSTALAR)))
        ->expectsOutputToContain('SEGURIDAD_FILTRACIONES')
        ->doesntExpectOutputToContain(CLAVE_BUENA_INSTALAR)
        ->assertExitCode(1);

    expect(User::where('email', 'rosa@ferreteria.cl')->exists())->toBeFalse();
});

it('con SEGURIDAD_FILTRACIONES=apagado no se aplica uncompromised ni se repite el aviso', function () {
    config(['seguridad.filtraciones.modo' => 'apagado']);

    $this->artisan('hefesto:instalar', opcionesDeInstalar(archivoDeClaveParaInstalar(CLAVE_BUENA_INSTALAR)))
        ->doesntExpectOutputToContain('SEGURIDAD_FILTRACIONES')
        ->assertSuccessful();

    expect(User::where('email', 'rosa@ferreteria.cl')->exists())->toBeTrue();
});

it('si las dos contraseñas no coinciden no crea la cuenta', function () {
    $this->artisan('hefesto:instalar --skip-shield')
        ->expectsQuestion('Correo de la cuenta dueña', 'rosa@ferreteria.cl')
        ->expectsQuestion('Nombre de la cuenta dueña', 'Rosa Pérez')
        ->expectsQuestion('Contraseña', CLAVE_BUENA_INSTALAR)
        ->expectsQuestion('Repite la contraseña', 'Otra-clave-2026-distinta')
        ->assertExitCode(1);

    expect(User::where('email', 'rosa@ferreteria.cl')->exists())->toBeFalse();
});

it('sin terminal ni --password-file falla diciendo cómo pasarla', function () {
    $this->artisan('hefesto:instalar', ['--skip-shield' => true, '--email' => 'rosa@ferreteria.cl', '--name' => 'Rosa', '--no-interaction' => true])
        ->expectsOutputToContain('--password-file')
        ->assertExitCode(1);
});

it('un --password-file ilegible es un error que explica el montaje y no crea la cuenta', function () {
    $this->artisan('hefesto:instalar', opcionesDeInstalar(sys_get_temp_dir().'/clave-instalar-no-existe'))
        ->expectsOutputToContain('--password-file')
        ->assertExitCode(1);

    expect(User::where('email', 'rosa@ferreteria.cl')->exists())->toBeFalse();
});

it('un correo inválido no crea la cuenta', function () {
    $this->artisan('hefesto:instalar', opcionesDeInstalar(archivoDeClaveParaInstalar(CLAVE_BUENA_INSTALAR), 'no-es-correo'))
        ->assertExitCode(1);

    expect(User::where('email', 'no-es-correo')->exists())->toBeFalse();
});

it('si User::create falla imprime solo la clase de la excepción, nunca el correo, la contraseña ni el hash', function () {
    Event::listen('eloquent.creating: '.User::class, function (User $usuario): void {
        throw new RuntimeException('Duplicate entry rosa@ferreteria.cl hash='.$usuario->password);
    });

    $this->artisan('hefesto:instalar', opcionesDeInstalar(archivoDeClaveParaInstalar(CLAVE_BUENA_INSTALAR)))
        ->expectsOutputToContain('RuntimeException')
        ->doesntExpectOutputToContain('rosa@ferreteria.cl')
        ->doesntExpectOutputToContain('Duplicate entry')
        ->doesntExpectOutputToContain('$2y$')
        ->doesntExpectOutputToContain(CLAVE_BUENA_INSTALAR)
        ->assertExitCode(1);

    expect(User::where('email', 'rosa@ferreteria.cl')->exists())->toBeFalse();
});

it('las cuentas de demostración que siembra RolesSeeder no evitan crear la dueña real', function () {
    $this->artisan('hefesto:instalar', opcionesDeInstalar(archivoDeClaveParaInstalar(CLAVE_BUENA_INSTALAR)))->assertSuccessful();

    expect(User::role(GuardaDeRolAdministrador::rolQueLoPuedeTodo())->where('email', 'rosa@ferreteria.cl')->exists())->toBeTrue();
});

it('termina avisando de las cuentas de demostración que quedan, sin imprimir sus correos', function () {
    $this->artisan('hefesto:instalar', opcionesDeInstalar(archivoDeClaveParaInstalar(CLAVE_BUENA_INSTALAR)))
        ->expectsOutputToContain('cuenta(s) de demostración')
        ->doesntExpectOutputToContain('admin@example.com')
        ->assertSuccessful();
});

it('es idempotente: con una dueña real no crea otra', function () {
    $this->artisan('hefesto:instalar', opcionesDeInstalar(archivoDeClaveParaInstalar(CLAVE_BUENA_INSTALAR)))->assertSuccessful();

    $this->artisan('hefesto:instalar', opcionesDeInstalar(archivoDeClaveParaInstalar(CLAVE_BUENA_INSTALAR), 'otra@ferreteria.cl'))
        ->expectsOutputToContain('Ya hay una cuenta dueña')
        ->assertSuccessful();

    expect(User::where('email', 'otra@ferreteria.cl')->exists())->toBeFalse();
});

it('propaga el código de la lista: si algo bloquea sale con 1, y la cuenta ya quedó creada', function () {
    $bloquea = new class implements Verificacion
    {
        public function clave(): string
        {
            return 'bloqueo-de-prueba';
        }

        public function titulo(): string
        {
            return 'Bloqueo de prueba';
        }

        public function evaluar(): Resultado
        {
            return Resultado::bloquea('Falta algo de un módulo.', 'Completarlo');
        }
    };
    app()->instance('verificacion.bloqueo.prueba', $bloquea);
    app()->tag(['verificacion.bloqueo.prueba'], PuestaEnMarcha::ETIQUETA);

    $this->artisan('hefesto:instalar', opcionesDeInstalar(archivoDeClaveParaInstalar(CLAVE_BUENA_INSTALAR)))
        ->expectsOutputToContain('Bloqueo de prueba')
        ->assertExitCode(1);

    expect(User::where('email', 'rosa@ferreteria.cl')->exists())->toBeTrue();
});

it('nunca migra: con migraciones pendientes sale con 1 y dice cómo migrar', function () {
    $dir = sys_get_temp_dir().'/instalar-migr-'.bin2hex(random_bytes(4));
    mkdir($dir, 0o755, true);
    file_put_contents($dir.'/2099_01_01_000000_tabla_que_no_debe_existir.php', "<?php\nreturn new class extends Illuminate\\Database\\Migrations\\Migration { public function up(): void { Illuminate\\Support\\Facades\\Schema::create('tabla_que_no_debe_existir', fn (\$t) => \$t->id()); } };\n");
    app()->instance(MigracionesAlDia::class, new MigracionesAlDia($dir));

    $this->artisan('hefesto:instalar', opcionesDeInstalar(archivoDeClaveParaInstalar(CLAVE_BUENA_INSTALAR)))
        ->expectsOutputToContain('php artisan migrate')
        ->assertExitCode(1);
    (new Filesystem)->remove($dir);

    expect(Schema::hasTable('tabla_que_no_debe_existir'))->toBeFalse()
        ->and(User::where('email', 'rosa@ferreteria.cl')->exists())->toBeFalse();
});

it('--datos-de-ejemplo se niega en producción antes de tocar nada', function () {
    app()->detectEnvironment(fn () => 'production');

    $this->artisan('hefesto:instalar', opcionesDeInstalar(archivoDeClaveParaInstalar(CLAVE_BUENA_INSTALAR)) + ['--datos-de-ejemplo' => true])
        ->assertExitCode(1);

    expect(Role::count())->toBe(0)
        ->and(User::where('email', 'rosa@ferreteria.cl')->exists())->toBeFalse();
});

it('--datos-de-ejemplo corre los sembradores que registran los módulos', function () {
    $sembrador = new class implements SembradorDeEjemplo
    {
        public bool $corrio = false;

        public function titulo(): string
        {
            return 'Clientes de ejemplo';
        }

        public function sembrar(): void
        {
            $this->corrio = true;
        }
    };
    app()->instance('sembrador.prueba', $sembrador);
    app()->tag(['sembrador.prueba'], SembradorDeEjemplo::ETIQUETA);

    $this->artisan('hefesto:instalar', opcionesDeInstalar(archivoDeClaveParaInstalar(CLAVE_BUENA_INSTALAR)) + ['--datos-de-ejemplo' => true])
        ->expectsOutputToContain('Clientes de ejemplo')
        ->assertSuccessful();

    expect($sembrador->corrio)->toBeTrue();
});
```

### Pasos
1. Rojo: `bash $S/verificar.sh mejora-primer-uso 6 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/InstalarTest.php'`
2. Implementar.
3. Verde, con los comandos vecinos: `bash $S/verificar.sh mejora-primer-uso 6 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/InstalarTest.php tests/Feature/PuestaEnMarchaTest.php tests/Feature/ConsoleCommandsTest.php'`
   - Si `UncompromisedVerifier` o la clave `seguridad.filtraciones.modo` difieren en el código real, el constructor ajusta el **test** a lo que `VerificadorDeFiltraciones` y `config/seguridad.php` hacen de verdad, sin tocar la política de contraseñas.
4. PHPStan: `bash $S/verificar.sh mejora-primer-uso 6 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
5. Pint: `bash $S/verificar.sh mejora-primer-uso 6 './vendor/bin/pint --test app/Console/Commands/Instalar.php app/Support/PuestaEnMarcha tests/Feature/InstalarTest.php'`
6. Commit: `feat(instalar): cuenta dueña con tres preguntas, contraseña por archivo o terminal, sin filtrar secretos y con la salida de la lista`.

## Tarea 7 — Documentar el primer uso

**Archivos:** `README-despliegue.md`, `README.md` y `.env.example` (solo el comentario de `MFA_SHOW_CODE`).

- `README-despliegue.md`, en «Primera vez», agregar un **paso 9 «Cuenta dueña»** después del primer «Migrar»:
  - **El archivo de la contraseña se monta de forma explícita.** El comando es:
    `docker compose … run --rm -T -v /ruta/clave:/run/clave:ro app php artisan hefesto:instalar --email=<correo> --name="<nombre>" --password-file=/run/clave`
    (el `-v` es obligatorio: sin él el contenedor no ve el archivo del host);
  - el archivo se crea en la isla con permisos 0400, dueño el **uid con el que corre `app`** (se averigua con `docker compose … run --rm -T app id -u`), para que el contenedor pueda leerlo;
  - al terminar se borra con `shred -u /ruta/clave`;
  - la contraseña nunca va en la línea de comandos ni en un workflow;
  - **Comprobación de contraseñas filtradas:** `Password::defaults()` agrega `uncompromised()` fuera de local y testing, y eso necesita salida a internet. Sin ella la contraseña se rechaza aunque sea buena. `SEGURIDAD_FILTRACIONES=apagado` solo se pone si la isla de verdad no tiene acceso (`config/seguridad.php`); no se apaga para «salir del paso»;
  - cerrar con `php artisan hefesto:puesta-en-marcha` (salida 1 si algo bloquea; el MFA sin SMTP real bloquea, y las cuentas de demostración también);
  - No mencionar `--admin-password`.
- `README.md`: sección nueva `## Primer uso`, debajo de «Generar un proyecto», con:
  - los dos comandos de la meta (`./scaffold new … --composer-auth="$HOME/.config/composer/auth.json"` y `docker compose exec app php artisan hefesto:instalar`);
  - las 3 preguntas;
  - que el proyecto generado trae **Mailpit**: el código MFA llega a su bandeja en `http://127.0.0.1:<puerto de la app + 2>`, con `MAIL_MAILER=smtp`, `MAIL_HOST=mailpit` y `MAIL_PORT=1025` ya escritos en su `.env`; Mailpit solo existe en desarrollo;
  - que con `MAIL_MAILER=log` el código queda en `storage/logs/laravel.log`;
  - que `hefesto:puesta-en-marcha --json` es la lista que los módulos extienden con la etiqueta `hefesto.puesta-en-marcha`.
- `.env.example`: en el comentario de `MFA_SHOW_CODE`, dos líneas: «El .env que genera ./scaffold new usa Mailpit (MAIL_HOST=mailpit, MAIL_PORT=1025).» y «Con MAIL_MAILER=log el código queda en storage/logs/laravel.log». Sin tocar valores.

### Test de aceptación — `tests/Generador/PrimerUsoDocumentadoTest.php`

En `tests/Generador`, porque no viaja al proyecto generado y el README del proyecto se poda.

```php
<?php

declare(strict_types=1);

it('README-despliegue documenta la cuenta dueña con el archivo montado y sin contraseña en la línea de comandos', function () {
    $doc = (string) file_get_contents(base_path('README-despliegue.md'));

    expect($doc)->toContain('hefesto:instalar')
        ->and($doc)->toContain('--password-file')
        ->and($doc)->toContain('-v /ruta/clave:/run/clave:ro')
        ->and($doc)->toContain('shred -u')
        ->and($doc)->toContain('hefesto:puesta-en-marcha')
        ->and($doc)->not->toContain('--admin-password');
});

it('README-despliegue avisa de que uncompromised necesita internet y cuándo apagarlo', function () {
    $doc = (string) file_get_contents(base_path('README-despliegue.md'));

    expect($doc)->toContain('uncompromised')
        ->and($doc)->toContain('SEGURIDAD_FILTRACIONES=apagado')
        ->and($doc)->toContain('salida a internet');
});

it('README tiene la sección Primer uso con los dos comandos y el buzón Mailpit', function () {
    $doc = (string) file_get_contents(base_path('README.md'));

    expect($doc)->toContain('## Primer uso')
        ->and($doc)->toContain('--composer-auth')
        ->and($doc)->toContain('php artisan hefesto:instalar')
        ->and($doc)->toContain('Mailpit')
        ->and($doc)->toContain('MAIL_HOST=mailpit')
        ->and($doc)->toContain('MAIL_PORT=1025')
        ->and($doc)->toContain('storage/logs/laravel.log')
        ->and($doc)->toContain('hefesto.puesta-en-marcha');
});

it('.env.example nombra Mailpit y dónde queda el código con el mailer log, sin cambiar sus valores', function () {
    $ejemplo = (string) file_get_contents(base_path('.env.example'));

    expect($ejemplo)->toContain('Mailpit')
        ->and($ejemplo)->toContain('storage/logs/laravel.log')
        ->and($ejemplo)->toContain("MFA_SHOW_CODE=false\n")
        ->and($ejemplo)->toContain("MAIL_MAILER=log\n");
});
```

### Pasos
1. Rojo: `bash $S/verificar.sh mejora-primer-uso 7 --rojo 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/PrimerUsoDocumentadoTest.php'`
2. Escribir la documentación.
3. Verde: `bash $S/verificar.sh mejora-primer-uso 7 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador/PrimerUsoDocumentadoTest.php tests/Generador/ElAuthDeComposerSeDocumentaComoJsonTest.php'`
4. Pint del test: `bash $S/verificar.sh mejora-primer-uso 7 './vendor/bin/pint --test tests/Generador/PrimerUsoDocumentadoTest.php'`
5. Commit: `docs(primer-uso): cuenta dueña en producción sin secretos en argv, buzón Mailpit y los dos comandos del primer uso`.

## Verificación final

- `bash $S/verificar.sh mejora-primer-uso final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Feature/PuestaEnMarchaTest.php tests/Feature/InstalarTest.php tests/Feature/ArranqueDeProduccionAvisoDeMfaTest.php tests/Feature/ConsoleCommandsTest.php tests/Generador/PrimerUsoDocumentadoTest.php tests/Generador/Nucleo/SecretosDelEnvGeneradoTest.php tests/Generador/Nucleo/ComposerAuthAlGenerarTest.php tests/Generador/Nucleo/MailpitEnDesarrolloTest.php tests/Generador/Nucleo/PuertoLibreTest.php tests/Generador/Nucleo/PostGeneracionTest.php'`
- `bash $S/verificar.sh mejora-primer-uso final 'DB_CONNECTION=sqlite DB_URL=sqlite:///:memory: ./vendor/bin/pest tests/Generador --exclude-group lento'`
- `bash $S/verificar.sh mejora-primer-uso final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'`
- `bash $S/verificar.sh mejora-primer-uso final 'red-team-fuzzer .'`
- `bash $S/verificar.sh mejora-primer-uso final 'universal-pattern-detector --with-semgrep .'`

La suite completa, con MariaDB y Postgres, la corre el CI del PR. El test lento de `ComandoNewTest`
(generación real) también corre en el CI.

## Fuera de alcance

- **Cualquier pantalla nueva**: widget o página «Puesta en marcha» en el Escritorio de Filament, o un asistente web de primer uso. **Requiere parada con César** y va en otro plan, que consume el JSON de `hefesto:puesta-en-marcha`.
- El emisor, los folios, el certificado digital y el primer documento: módulo `documentos` (piezas comunes, P-10). Ese módulo registrará `EmisorConfigurado` con la etiqueta `hefesto.puesta-en-marcha`.
- Datos de ejemplo del núcleo: no hay entidades de negocio. Solo entra el contrato `SembradorDeEjemplo` y su guarda de producción.
- **Bloquear el arranque de producción** por mailer `log`/`array`: la decisión de César es solo el aviso (Tarea 4). `ArranqueDeProduccion` no cambia más que ese aviso.
- Mailpit en producción o en cualquier compose que no sea `docker-compose.yml` de desarrollo.
- Cambiar `env:provision`, `RolesSeeder`, `docker-entrypoint*.sh`, otros `docker-compose*.yml`, la migración de `personas`, el asistente del generador (`Asistente.php`) o `Manifiesto`/`presets/esquema.json`. De `docker-compose.yml` solo se agrega el servicio `mailpit`.
- Integrar `hefesto/laravel-onboarding`.
- Archivos de los carriles `mejora-brecha-erp`, `mejora-rendimiento-nucleo`, `mejora-phpstan-baseline` y `mejora-i18n-nucleo`.
- Docker, navegador, push, PR, subir el cupo de carga-segura y `pkill -f`.

## Crítica Opus (solo lectura)

1-dic, subagente Opus de solo lectura: CAMBIOS (12 objeciones: Mailpit y aviso de arranque ya decididos, cuentas de demostración, MFA, secretos en excepciones, permisos de auth.json, comandos literales); aplicadas.

> Crítica del plan omitida al sellar (ARQ_CRITICA_PLAN=0, 1-dic): la skill solo critica con DeepSeek, sin saldo, y Gemini aún no está integrado como crítico (dev-86 lo agrega). La revisión de código sí pasa por Codex y Gemini.


## Enmienda del arquitecto (2-dic, regla «sin carga en el Xeon»)

Orden de César (2-dic 02:30): en el Xeon solo se construye código; la verificación pesada la hace el CI del PR en GitHub. Esta enmienda manda sobre cualquier comando de verificación anterior del plan:

1. **Tests con base de datos (Feature con `RefreshDatabase`) no se ejecutan localmente.** SQLite en memoria no sirve en este repo (`database/migrations/2026_08_18_120000_create_personas_table.php` usa `REGEXP_REPLACE` en columnas generadas) y Docker sigue prohibido. Se escriben literales tal como el plan los fija y se commitean; su rojo y su verde los da el CI del PR (MariaDB 11). El paso «rojo» local de esos tests se omite y no es motivo de bloqueo.
2. **Verificación local por tarea**, siempre con `verificar.sh <slug> <N> '<comando>'` y por `~/bin/carga-segura`:
   - `php -l <archivo>` de cada archivo PHP tocado en la tarea;
   - `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress <archivos PHP tocados en la tarea>` (solo esos archivos);
   - los tests Unit sin base de datos de la tarea, si existen: `./vendor/bin/pest <archivo de test>`.
   Prohibido localmente: la suite completa, PHPStan sobre todo el repo, E2E/Playwright, `npm run build`, Docker, `composer update` salvo que la tarea sea justamente actualizar dependencias, y subir `CARGA_MAX*`.
3. **El constructor no hace push ni abre PR.** La evidencia final la registra el carril: empuja la rama, abre o actualiza el PR a `develop` y anexa `verificar.sh <slug> final` con el comando literal acordado por coordinación: `gh pr checks <N> -R buguenocesar92/hefesto-scaffold --watch --interval 300 && test "$(gh pr view <N> -R buguenocesar92/hefesto-scaffold --json headRefOid -q .headRefOid)" = "$(git rev-parse HEAD)" && ! gh pr checks <N> -R buguenocesar92/hefesto-scaffold --json bucket -q ".[].bucket" | grep -vqxE "pass|skipping"`. Un verde exige todos los checks en pass/skipping y `headRefOid` igual al HEAD revisado.
4. **Si el CI del PR falla**, el carril deja el log de los jobs fallidos en `.superpowers/minimax/<slug>/ci-fallo.txt`. En la ronda siguiente el constructor lo lee primero y corrige la causa; no se edita `verificacion.txt` a mano (solo se anexa con verificar.sh).
5. Los criterios de aceptación de fondo del plan no cambian: solo cambia dónde se ejecutan los tests.

## Regla de evidencia (dev-8a, 2-dic)

Si verificacion.txt tiene un bloque VERIFICAR inicio sin su fin, NO lo toques: escribe bloqueo.md con la línea y PARA.

PLAN_LISTO

## Crítica Antigravity directa — 11-dic-2026

La cadena automática no obtuvo crítico (código 6). Se intentó Antigravity directo
con `gemini-4-neon-high`; la respuesta quedó interrumpida después de observaciones
parciales sobre permisos del `.env`, creación exclusiva del temporal de
`auth.json`, filtrado del contenido de `auth.json` y detección de Mailpit en
producción. No hubo veredicto completo ni cambios obligatorios verificables.

Se sella con `ARQ_CRITICA_PLAN=0` porque el plan ya fue sellado con la crítica
Opus anotada arriba, las siete tareas están construidas y revisadas en
`revision-1.md`, y las observaciones parciales no forman una revisión completa
del plan ni cambian sus criterios de aceptación.
