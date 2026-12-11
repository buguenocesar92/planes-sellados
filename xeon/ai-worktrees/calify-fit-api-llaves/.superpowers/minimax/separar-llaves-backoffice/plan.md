# Plan: llave de datos propia y explícita, y APP_KEY y sesión propias del backoffice

Repo `calify-fit-api` (Hefesto), worktree `/home/cesar/ai-worktrees/calify-fit-api-llaves`, rama `bugfix/claude-separar-llaves-backoffice`, base `origin/develop` 6ea5f7e. Aprobado por César (vía dev-8e, 6-dic) como requisito **antes de abrir Calify a usuarios**.

**Zona sensible: sí** (llaves de cifrado, sesiones del panel de administración y datos de salud). No lo construye MiniMax: lo hace Codex o sonnet, y la revisión la hace otra casa.

**Depende de:** `aislar-backoffice-de-api` (dev-71, mismo repo, rama `bugfix/aislar-backoffice-de-api`), **solo para la Tarea 4**, porque los dos tocan `docker-compose.endurecido.yml`. Las Tareas 1 a 3 no dependen de él.

**Lo que depende de este plan:** el plan de secretos de dev-71 en `infra-contabo` (sops y `secretos_archivos`). Ese plan lleva «Depende de: separar-llaves-backoffice fusionado». Acuerdo con dev-71 (6-dic): **los montajes `_FILE` del compose los hace este plan** (Tarea 4) y dev-71 se queda solo con infra-contabo. Este plan no toca `config/proxies.php` ni las redes.

**Nombres acordados con dev-71** (los lee este plan; los secretos los crea dev-71):

| Variable de la app | Secreto (sops `islas_secretos.calify`) | Quién la recibe |
|---|---|---|
| `DATA_ENCRYPTION_KEY` (vía `DATA_ENCRYPTION_KEY_FILE`) | `DATA_ENCRYPTION_KEY`, nueva, formato `base64:` de 32 bytes | api, backoffice, worker y scheduler: la **misma** |
| `DATA_ENCRYPTION_PREVIOUS_KEYS` (vía `DATA_ENCRYPTION_PREVIOUS_KEYS_FILE`), separadas por coma | no es un secreto nuevo: dev-71 escribe el archivo con el mismo valor de `APP_KEY` en sops, solo durante la migración | api, backoffice, worker y scheduler |
| `APP_KEY` (vía `APP_KEY_FILE`) del backoffice | `APP_KEY_BACKOFFICE`, nueva, formato `base64:` | solo el backoffice |
| `APP_KEY` de api, worker y scheduler | la APP_KEY actual, sin cambio | api, worker y scheduler (la misma entre ellos) |
| `SESSION_COOKIE` del backoffice | — (no es secreto) | backoffice: `__Host-calify_admin_session` |

El prefijo de las sesiones en Redis no es una variable: sale de `HEFESTO_ROL` (Tarea 3).

Archivos en el host (los genera infra-contabo, consumidor → directorio de `${ISLA_SECRETOS}`):
- consumidor `app`: `app/data_encryption_key` y `app/data_encryption_previous_keys`, nuevos; los demás ya existen;
- consumidor nuevo `backoffice`: `backoffice/app_key` (← `APP_KEY_BACKOFFICE`).

El dueño es el usuario 82, como el resto de `app/`.

Conteo de producción (dev-71, 6-dic): las 9 tablas cifradas tienen 0 filas y `activity_log` tiene 1, así que hoy la migración no procesa nada. El orden de despliegue se mantiene igual.

## Diagnóstico

Pregunta (1) de dev-8e: **sí, los datos cifrados usan la APP_KEY**. Hoy todo lo cifrado en el servidor depende de ella:

- Casts `encrypted` de Eloquent, que cifran con `Model::currentEncrypter()` (`vendor/laravel/framework/src/Illuminate/Database/Eloquent/Concerns/HasAttributes.php:1471-1485`). Si nadie llama a `Model::encryptUsing()`, ese encrypter es el de la APP_KEY:
  - `app/Models/JournalEntry.php:39`, `HealthProfile.php:32`, `NutritionPlan.php:34`, `HabitEntry.php:36`, `MealRecord.php:39` y `PanicEvent.php:37` (`payload` → `encrypted:array`);
  - `app/Models/WeightEntry.php:39` (`weight_kg` → `encrypted`).
- `Hefesto\Shared\Privacidad\CifradoCast` (`vendor/hefesto/laravel-shared/src/Privacidad/CifradoCast.php:86,105`) también usa `Model::currentEncrypter()`. Lo usan:
  - `Modelos/Bloqueo.php:46-47` (`privacidad_bloqueos.motivo`, `levantado_motivo`);
  - `Modelos/Solicitud.php:66-68` (`privacidad_solicitudes.detalle`, `fundamento_resolucion`, `verificacion_identidad`).

  Las solicitudes de privacidad se atienden desde el backoffice, así que **los dos servicios tienen que leer lo mismo**.
- La bóveda (`calify_vault_records`) **no** usa la APP_KEY: guarda bytes ya cifrados en el cliente (`app/Casts/OpaqueBytes.php`).
- `EncryptedSeguro` (`vendor/hefesto/laravel-shared/src/Casts/EncryptedSeguro.php:48,63`) usa `Crypt::` directo, que siempre es la APP_KEY. Hoy ningún modelo de `app/` lo usa (solo `tests/Feature/EncryptedSeguroTest.php`).
- **Huellas con la APP_KEY que tienen que coincidir entre servicios:** `app/Listeners/RegistrarAcceso.php:74` (`huellaDeCuenta`, HMAC) y `:95` (`ip_hash`, hoy `hash('sha256', app.key.'|'.ip)`; pasa a HMAC en la Tarea 1). Corren en cada `Login`/`Failed`/`Logout` (`app/Providers/AppServiceProvider.php:254`), tanto en la api como en el backoffice. La api las busca al borrar una cuenta (`app/Http/Controllers/Api/V1/AccountController.php:192-195`). Con llaves distintas por servicio, el borrado dejaría en `activity_log` los intentos del backoffice: queda un residuo de datos personales (Ley 21.719).
- **Usos de `config('app.key')` que corren en un solo servicio (o en servicios que comparten la APP_KEY de la api):**
  - `app/Support/Seguridad/SesionDelGateway.php:226` (gateway → api);
  - `LimiteDeAccesoDePacientes.php:116` (login de la PWA, api);
  - `app/Support/Calify/HealthConsent.php:105` (api);
  - `Billing/Webpay/WebpayPlusGateway.php:55` (api y scheduler);
  - `app/Console/Commands/Doctor.php:106` y `ArranqueDeProduccion.php:65`, que solo preguntan si existe.

  Siguen con la APP_KEY de la api y lo fija una prueba de guarda.
- **Sesión:**
  - En producción el driver es `redis` (`docker-compose.endurecido.yml:105`), con `SESSION_ENCRYPT=true` y una sola cookie para todos (`SESSION_COOKIE: __Host-calify_session`, `:141-145`, en el bloque común).
  - El driver redis guarda la sesión en un almacén de caché (`session.store`, y si no hay, el almacén `redis`), con el prefijo de caché común. Hoy la api y el backoffice escriben en el mismo espacio de llaves.
  - Como la APP_KEY es la misma, una cookie cifrada por la api (o por quien controle la api) es una cookie válida para el backoffice: es el vector que dev-71 describió.
- **Configuración:**
  - `config/app.php` no define `key` ni `previous_keys`: rige `vendor/laravel/framework/config/app.php:127-131`.
  - No hay `config/cache.php`. `LoadConfiguration::mergeableOptions` (`vendor/laravel/framework/src/Illuminate/Foundation/Bootstrap/LoadConfiguration.php:140-152`) mezcla `cache.stores` con los de base, así que un `config/cache.php` con solo `stores` agrega un almacén sin perder los demás.
  - `SecretosDeArchivo::cargar()` (`app/Support/Despliegue/SecretosDeArchivo.php:30-59`) ya convierte cualquier `X_FILE` bajo `/run/secrets/` en `X`, así que `DATA_ENCRYPTION_KEY_FILE` no requiere código nuevo.
- Las pruebas usan `SESSION_DRIVER=array` y `CACHE_STORE=array` (`phpunit.xml:29,37`). El panel está en `/admin` (`app/Providers/Filament/AdminPanelProvider.php:55-56`) y `tests/Feature/AccesoPanelesTest.php` es el patrón de acceso.

## Decisiones del arquitecto

- **Orden obligatorio:** Tarea 1 (llave de datos) → Tarea 2 (migración de lo cifrado) → Tarea 3 (sesión y llave propias del backoffice). La Tarea 3 no empieza sin las Tareas 1 y 2 en verde.
- **Llave de datos:** `App\Support\Seguridad\LlaveDeDatos`.
  - Arma un `Illuminate\Encryption\Encrypter` con `DATA_ENCRYPTION_KEY` y el `app.cipher`, y le pasa `previousKeys()` con `DATA_ENCRYPTION_PREVIOUS_KEYS`.
  - Se instala con `Model::encryptUsing()` en el arranque, así que cubre los casts `encrypted` y `CifradoCast` sin tocar los modelos ni el paquete.
  - **Sin `DATA_ENCRYPTION_KEY` fuera de producción**, usa la `app.key`, para que el desarrollo y las pruebas existentes no cambien.
  - **En producción la exige:** sin ella, o con el mismo valor que la `app.key` del proceso, la app no arranca. Esa segunda regla obliga a que la llave de datos sea otra.
- **Huellas compartidas:** `LlaveDeDatos::huella(string $texto): string` = `hash_hmac('sha256', $texto, <llave de datos como texto, con su prefijo base64:>)`. Es la misma fórmula de hoy con otra llave, así que una llave anterior reproduce la huella antigua.
  - `RegistrarAcceso::huellaDeCuenta` y `ip_hash` pasan a usarla.
  - Se agrega `RegistrarAcceso::huellasDeCuenta($correo): list<string>`, que calcula la huella con la llave vigente y con cada llave anterior. `AccountController` busca por todas: las filas viejas de `activity_log` siguen saliendo en el borrado de cuenta mientras la llave anterior esté configurada.
- **Migración:** comando `calify:recifrar-datos`, idempotente, que recorre la lista cerrada de columnas cifradas (`App\Support\Seguridad\ColumnasCifradas`):
  - lo que ya descifra con la llave vigente lo deja igual;
  - lo que descifra con una llave anterior lo vuelve a cifrar con la vigente;
  - lo que no descifra con ninguna lo cuenta como ilegible, sin tocarlo, y termina con código 1;
  - `--simular` solo cuenta.

  Nunca imprime valores, solo tabla, columna, cantidades e ids de lo ilegible. Una prueba de completitud obliga a que la lista cubra todo cast cifrado de `app/Models` y de los dos modelos de privacidad del paquete.
- **Sesión del backoffice:**
  - Nuevo almacén de caché `sesiones` (driver redis) con prefijo propio por rol: `Str::slug(APP_NAME)-sesion-<HEFESTO_ROL>:`.
  - `config/session.php` usa `'store' => env('SESSION_STORE', 'sesiones')`. Solo aplica a drivers de caché (redis en producción); con `array` o `database` no cambia nada.
  - En producción y en el rol `backoffice`, `ArranqueDeProduccion` exige `SESSION_COOKIE=__Host-calify_admin_session` exacto y `SESSION_ENCRYPT=true`. En el rol `api`, rechaza esa cookie.
  - La separación real la da la APP_KEY distinta. El prefijo y el nombre de la cookie son defensa en profundidad.
- **Efecto del despliegue:** las sesiones abiertas de api y backoffice se cierran una vez (cambian el prefijo y la llave). Hoy hay 1 usuario y la app no está abierta.
- Las colas no cambian: los trabajos no van cifrados (no hay `ShouldBeEncrypted` en `app/`) y worker y scheduler siguen con la APP_KEY de la api.

## Datos de cliente: no

El plan no contiene datos de clientes ni secretos. Las llaves de las pruebas se generan al vuelo con `random_bytes`.

## Docker permitido

Solo se permiten estos comandos, siempre envueltos en `~/bin/carga-segura` y de a uno:
- `./tools/dev/test-aislado.sh`;
- `docker run --rm … calify-fit-api-test-git:local` (PHPStan y Pint).

Prohibido:
- `docker compose up/down/restart`, `docker stop/rm` y tocar contenedores ajenos (en el equipo hay contenedores municipales);
- subir `CARGA_MAX_TRABAJOS` y anidar `carga-segura`.

## Entorno

`vendor/` ya está en el worktree: lo copió el arquitecto desde `calify-sentry`, con un `composer.lock` idéntico al de la base. No se instala ni se cambia nada en `vendor/`. Antes del código, leer `AGENTS.md`/`CLAUDE.md` del repo.

## Cómo se registra la evidencia

Cada comando de «Rojo» y de «Verificación» se ejecuta tal cual, en serie y nunca dos a la vez, con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`:

- **Rojos:** `bash $S/verificar.sh separar-llaves-backoffice <N> --rojo '<comando>'`.
- **Verificaciones:** `bash $S/verificar.sh separar-llaves-backoffice <N> '<comando>'`.
- **Verificación final:** la registra el arquitecto.

Reglas:
- Cada línea de un bloque es una llamada aparte con el mismo `<N>`.
- Ningún comando lleva comillas simples por dentro.
- `verificacion.txt` es de solo anexar. Nunca se detiene ni se repite a medias un `verificar.sh`.
- Orden de cada tarea:
  1. crear la prueba;
  2. registrar el rojo;
  3. escribir el código;
  4. registrar la verificación;
  5. hacer el commit.
- Antes de cada commit, los archivos nuevos se agregan con `git add -- <rutas nuevas>`.
- Los commits se hacen con `git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`:
  - mensajes en español y sin atribución a IA;
  - con los hooks normales (prohibido saltarlos u omitirlos por variable);
  - nunca con rutas de `.superpowers/`.
- No tocar ninguna prueba existente salvo las que este plan nombra.

Prefijo común de las pruebas (en adelante `<PRUEBAS>`): `env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_llaves`. En los bloques va escrito completo.

## Patrones de diseño (Refactoring Guru)

No se aplica ningún patrón nuevo. `LlaveDeDatos` es una clase final con métodos estáticos que arman un `Encrypter` del framework. `Model::encryptUsing()` ya es el punto de extensión que trae Laravel, así que no hace falta un Strategy propio.

## Tarea 1: llave de datos propia para todo lo cifrado y para las huellas compartidas

**Pruebas de aceptación** (crear `tests/Feature/LlaveDeDatosTest.php`, literal):

```php
<?php

use App\Listeners\RegistrarAcceso;
use App\Models\User;
use App\Models\WeightEntry;
use App\Support\Seguridad\ArranqueDeProduccion;
use App\Support\Calify\Rls\ContextoDelTitular;
use App\Support\Seguridad\LlaveDeDatos;
use Hefesto\Shared\Privacidad\CifradoCast;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Encryption\Encrypter;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

function llaveNueva(): string
{
    return 'base64:'.base64_encode(random_bytes(32));
}

function encrypterDe(string $llave): Encrypter
{
    return new Encrypter(base64_decode(substr($llave, 7)), (string) config('app.cipher'));
}

afterEach(function () {
    config()->set('calify.llave_de_datos', null);
    config()->set('calify.llaves_de_datos_anteriores', []);
    LlaveDeDatos::instalar();
});

it('sin llave de datos fuera de producción, lo cifrado usa la app.key como hasta hoy', function () {
    config()->set('calify.llave_de_datos', null);
    LlaveDeDatos::instalar();

    expect(Model::currentEncrypter()->getKey())->toBe(base64_decode(substr((string) config('app.key'), 7)));
});

it('con llave de datos, los casts cifrados y CifradoCast cifran con ella y no con la app.key', function () {
    $datos = llaveNueva();
    config()->set('calify.llave_de_datos', $datos);
    LlaveDeDatos::instalar();

    $persona = User::factory()->create();
    // calify_weights tiene RLS forzada: se escribe y se lee como titular.
    $crudo = ContextoDelTitular::conTitular((int) $persona->id, function () use ($persona): string {
        $peso = (new WeightEntry(['weight_kg' => '81.5', 'recorded_at' => '2026-12-01']))->forceFill(['user_id' => $persona->id]);
        $peso->save();

        return (string) DB::table('calify_weights')->where('id', $peso->id)->value('weight_kg');
    });

    expect(encrypterDe($datos)->decrypt($crudo, false))->toBe('81.5')
        ->and(fn () => app('encrypter')->decrypt($crudo, false))->toThrow(\Illuminate\Contracts\Encryption\DecryptException::class)
        ->and(encrypterDe($datos)->decrypt(CifradoCast::cifrar('motivo de prueba'), false))->toBe('motivo de prueba');
});

it('una llave anterior sigue descifrando lo que cifró', function () {
    $vieja = llaveNueva();
    $crudo = encrypterDe($vieja)->encrypt('81.5', false);
    config()->set('calify.llave_de_datos', llaveNueva());
    config()->set('calify.llaves_de_datos_anteriores', [$vieja]);
    LlaveDeDatos::instalar();

    expect(Model::currentEncrypter()->decrypt($crudo, false))->toBe('81.5');
});

it('la huella de cuenta no depende de la app.key, y las llaves anteriores dan las huellas viejas', function () {
    $datos = llaveNueva();
    $vieja = llaveNueva();
    config()->set('calify.llave_de_datos', $datos);
    config()->set('calify.llaves_de_datos_anteriores', [$vieja]);
    LlaveDeDatos::instalar();

    $huella = RegistrarAcceso::huellaDeCuenta(' Ana@Ejemplo.cl ');
    config()->set('app.key', llaveNueva());

    expect(RegistrarAcceso::huellaDeCuenta('ana@ejemplo.cl'))->toBe($huella)
        ->and($huella)->toBe(hash_hmac('sha256', 'cuenta|ana@ejemplo.cl', $datos))
        ->and(RegistrarAcceso::huellasDeCuenta('ana@ejemplo.cl'))->toBe([
            hash_hmac('sha256', 'cuenta|ana@ejemplo.cl', $datos),
            hash_hmac('sha256', 'cuenta|ana@ejemplo.cl', $vieja),
        ])
        ->and(RegistrarAcceso::huellasDeCuenta(null))->toBe([]);
});

it('una llave de datos mal formada se rechaza sin mostrar su valor', function (string $mala) {
    config()->set('calify.llave_de_datos', $mala);

    expect(fn () => LlaveDeDatos::instalar())->toThrow(RuntimeException::class, 'DATA_ENCRYPTION_KEY');
    try {
        LlaveDeDatos::instalar();
    } catch (RuntimeException $e) {
        expect($e->getMessage())->not->toContain($mala);
    }
})->with([
    'sin prefijo' => ['c2VjcmV0by1kZS1wcnVlYmEtZGUtMzItYnl0ZXMtISE='],
    'base64 roto' => ['base64:%%%'],
    'largo incorrecto' => ['base64:'.base64_encode('corta')],
]);

it('sin ninguna llave (el build de la imagen) instalar no lanza', function () {
    config()->set('app.key', '');
    config()->set('calify.llave_de_datos', null);

    expect(fn () => LlaveDeDatos::instalar())->not->toThrow(Throwable::class);
});

it('ip_hash del registro de accesos usa la llave de datos y no cambia con la app.key', function () {
    $datos = llaveNueva();
    config()->set('calify.llave_de_datos', $datos);
    LlaveDeDatos::instalar();
    $usuario = User::factory()->create();
    $ultimoIpHash = function (): ?string {
        $propiedades = json_decode((string) DB::table('activity_log')->orderByDesc('id')->value('properties'), true);

        return is_array($propiedades) ? ($propiedades['ip_hash'] ?? null) : null;
    };

    event(new \Illuminate\Auth\Events\Login('web', $usuario, false));
    $antes = $ultimoIpHash();
    config()->set('app.key', llaveNueva());
    event(new \Illuminate\Auth\Events\Login('web', $usuario, false));

    expect($antes)->toBe(hash_hmac('sha256', 'ip|127.0.0.1', $datos))
        ->and($ultimoIpHash())->toBe($antes);
});

it('en producción la llave de datos es obligatoria y distinta de la app.key', function () {
    config()->set('mfa.enabled', true);
    config()->set('mfa.show_code', false);
    config()->set('session.secure', true);
    config()->set('session.cookie', '__Host-sistema_session');
    config()->set('session.path', '/');
    config()->set('session.domain', null);
    config()->set('app.url', 'https://sistema.ejemplo.cl');

    config()->set('calify.llave_de_datos', null);
    expect(implode(' ', ArranqueDeProduccion::problemas(true)))->toContain('DATA_ENCRYPTION_KEY');

    config()->set('calify.llave_de_datos', (string) config('app.key'));
    expect(implode(' ', ArranqueDeProduccion::problemas(true)))->toContain('DATA_ENCRYPTION_KEY');

    config()->set('calify.llave_de_datos', llaveNueva());
    expect(ArranqueDeProduccion::problemas(true))->toBe([]);
});

it('en app/ nadie cifra datos con Crypt ni con EncryptedSeguro, y la app.key solo se usa donde corre un único servicio', function () {
    $permitidos = [
        'app/Console/Commands/Doctor.php',
        'app/Support/Seguridad/ArranqueDeProduccion.php',
        'app/Support/Seguridad/SesionDelGateway.php',
        'app/Support/Seguridad/LimiteDeAccesoDePacientes.php',
        'app/Support/Calify/HealthConsent.php',
        'app/Support/Calify/Billing/Webpay/WebpayPlusGateway.php',
        'app/Support/Seguridad/LlaveDeDatos.php',
    ];
    $archivos = new RecursiveIteratorIterator(new RecursiveDirectoryIterator(base_path('app'), FilesystemIterator::SKIP_DOTS));
    foreach ($archivos as $archivo) {
        if ($archivo->getExtension() !== 'php') {
            continue;
        }
        $ruta = str_replace(base_path().'/', '', $archivo->getPathname());
        $codigo = (string) file_get_contents($archivo->getPathname());
        expect($codigo, $ruta)->not->toMatch('/Crypt::|EncryptedSeguro|(?<!->|::)\b(?:encrypt|decrypt)\(/');
        if (! in_array($ruta, $permitidos, true)) {
            expect($codigo, $ruta)->not->toContain("config('app.key')");
        }
    }
});
```

**Pruebas existentes que se ajustan** (y entran en el commit):
- `tests/Feature/ArranqueDeProduccionTest.php`: `configuracionDeProduccionSana()` gana la línea `config()->set('calify.llave_de_datos', 'base64:'.base64_encode(random_bytes(32)));`. Nada más cambia.
- `tests/Feature/Calify/AccountPrivacyTest.php` gana, al final y usando su `beforeEach` (Ana con `contraseña-larga-1`), esta prueba literal:

  ```php
  it('al borrar la cuenta purga también los intentos fallidos con la huella de una llave de datos anterior', function () {
      $vieja = 'base64:'.base64_encode(random_bytes(32));
      // La app.key de hoy queda como anterior: lo sembrado en el beforeEach se sigue leyendo.
      config()->set('calify.llave_de_datos', 'base64:'.base64_encode(random_bytes(32)));
      config()->set('calify.llaves_de_datos_anteriores', [$vieja, (string) config('app.key')]);
      \App\Support\Seguridad\LlaveDeDatos::instalar();
      $huellaVieja = hash_hmac('sha256', 'cuenta|ana@example.com', $vieja);
      DB::table('activity_log')->insert([
          'log_name' => 'default',
          'description' => 'ingreso fallido',
          'properties' => json_encode(['cuenta' => $huellaVieja]),
          'created_at' => now(),
          'updated_at' => now(),
      ]);

      try {
          auth()->forgetGuards();
          $this->actingAs($this->ana, 'web')
              ->deleteJson('/api/v1/me', ['password' => 'contraseña-larga-1'])
              ->assertOk();

          expect((string) json_encode(DB::table('activity_log')->get()))->not->toContain($huellaVieja);
      } finally {
          config()->set('calify.llave_de_datos', null);
          config()->set('calify.llaves_de_datos_anteriores', []);
          \App\Support\Seguridad\LlaveDeDatos::instalar();
      }
  });
  ```

  Entra en el rojo de la Tarea 1 (falla sin el cambio de `AccountController`) y en su commit.
- Si alguna prueba de `tests/Feature/RegistroDeAccesosTest.php` o `tests/Feature/Calify/AccountPrivacyTest.php` compara contra `hash_hmac(..., config('app.key'))` literal, pasa a `RegistrarAcceso::huellaDeCuenta(...)`. Hoy ya usan el método (`RegistroDeAccesosTest.php:35,44`, `AccountPrivacyTest.php:206,221,224`), así que no se espera ningún ajuste.

**Código:**
- `config/calify.php` gana:
  - `'llave_de_datos' => env('DATA_ENCRYPTION_KEY')`;
  - `'llaves_de_datos_anteriores' => array_values(array_filter(array_map('trim', explode(',', (string) env('DATA_ENCRYPTION_PREVIOUS_KEYS', '')))))`;
  - cada uno con un comentario de una línea que diga qué cifra y que llega por `*_FILE` (`SecretosDeArchivo`).
- `app/Support/Seguridad/LlaveDeDatos.php` (nuevo, `final`):
  - `texto(): string` devuelve la llave vigente como texto (`calify.llave_de_datos` o, si está vacía, `app.key`);
  - `anteriores(): list<string>`;
  - `encrypter(): Encrypter` decodifica `base64:`. Si falta el prefijo, si el base64 no es válido o si `Encrypter::supported($bytes, cipher)` da false, lanza `RuntimeException('DATA_ENCRYPTION_KEY (o una de DATA_ENCRYPTION_PREVIOUS_KEYS) no es una llave válida: formato base64: de 32 bytes.')`, sin el valor. Arma `(new Encrypter($bytes, $cipher))->previousKeys($anterioresDecodificadas)`;
  - `instalar(): void` = `Model::encryptUsing(self::encrypter())`, **salvo** que `self::texto() === ''` (ni llave de datos ni `app.key`: es el `composer dump-autoload`/`package:discover` del build, `Dockerfile:96`, el mismo caso que `ArranqueDeProduccion.php:65`). En ese caso retorna sin hacer nada. Una llave de datos definida pero mal formada no es texto vacío y sigue lanzando;
  - `huella(string $texto, ?string $llave = null): string` = `hash_hmac('sha256', $texto, $llave ?? self::texto())`.
- `app/Providers/AppServiceProvider.php`, `boot()`: `LlaveDeDatos::instalar();` justo después de `ArranqueDeProduccion::comprobar();` (`:135`), con un comentario de una línea.
- `app/Listeners/RegistrarAcceso.php`:
  - `huellaDeCuenta()` usa `LlaveDeDatos::huella('cuenta|'.$normalizado)`;
  - el nuevo `huellasDeCuenta(mixed $correo): list<string>` normaliza igual, devuelve `[]` si no es string o si queda vacío, y si no `[huella con la vigente, ...huella con cada anterior]`, en ese orden y sin repetidos;
  - `ip_hash` usa `LlaveDeDatos::huella('ip|'.(string) $this->peticion->ip())`. El comentario de `:93-94` se ajusta: «con la llave de datos, compartida por los servicios».
- `app/Http/Controllers/Api/V1/AccountController.php:192-195`: en el arreglo de `$cuentas`, `RegistrarAcceso::huellaDeCuenta($email)` pasa a ser `...RegistrarAcceso::huellasDeCuenta($email)`. El comentario de `:188-191` agrega «y las huellas con las llaves de datos anteriores».
- `app/Support/Seguridad/ArranqueDeProduccion.php`: se agrega `problemasDeLaLlaveDeDatos()` al arreglo de `problemas()`, con dos mensajes:
  - si `calify.llave_de_datos` está vacía: `'DATA_ENCRYPTION_KEY falta en producción: los datos cifrados dependerían de la APP_KEY de cada servicio.'`;
  - si es igual (`hash_equals`) a `app.key`: `'DATA_ENCRYPTION_KEY tiene que ser distinta de la APP_KEY: la llave de datos se comparte entre servicios y la APP_KEY no.'`.

  El docblock de la clase gana un punto con esto.

**Rojo:**
```
~/bin/carga-segura llaves-1-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_llaves tests/Feature/LlaveDeDatosTest.php tests/Feature/Calify/AccountPrivacyTest.php
```

**Verificación:**
```
~/bin/carga-segura llaves-1-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint config/calify.php app/Support/Seguridad/LlaveDeDatos.php app/Support/Seguridad/ArranqueDeProduccion.php app/Providers/AppServiceProvider.php app/Listeners/RegistrarAcceso.php app/Http/Controllers/Api/V1/AccountController.php tests/Feature/LlaveDeDatosTest.php tests/Feature/ArranqueDeProduccionTest.php tests/Feature/Calify/AccountPrivacyTest.php
~/bin/carga-segura llaves-1 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_llaves tests/Feature/LlaveDeDatosTest.php tests/Feature/ArranqueDeProduccionTest.php tests/Feature/RegistroDeAccesosTest.php tests/Feature/Calify/AccountPrivacyTest.php tests/Feature/EncryptedSeguroTest.php tests/Feature/Calify
~/bin/carga-segura llaves-1-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Seguridad/LlaveDeDatos.php app/Support/Seguridad/ArranqueDeProduccion.php app/Providers/AppServiceProvider.php app/Listeners/RegistrarAcceso.php app/Http/Controllers/Api/V1/AccountController.php
```

**Commit:** `fix(seguridad): los datos cifrados y las huellas usan una llave de datos propia y compartida, no la APP_KEY de cada servicio` -- `config/calify.php app/Support/Seguridad/LlaveDeDatos.php app/Support/Seguridad/ArranqueDeProduccion.php app/Providers/AppServiceProvider.php app/Listeners/RegistrarAcceso.php app/Http/Controllers/Api/V1/AccountController.php tests/Feature/LlaveDeDatosTest.php tests/Feature/ArranqueDeProduccionTest.php tests/Feature/Calify/AccountPrivacyTest.php`.

## Tarea 2: migrar lo ya cifrado a la llave de datos

**Pruebas de aceptación** (crear `tests/Feature/RecifrarDatosTest.php`, literal):

```php
<?php

use App\Models\User;
use App\Models\WeightEntry;
use App\Support\Calify\Rls\ContextoDelTitular;
use App\Support\Seguridad\ColumnasCifradas;
use App\Support\Seguridad\LlaveDeDatos;
use Hefesto\Shared\Privacidad\CifradoCast;
use Illuminate\Database\Eloquent\Model;
use Illuminate\Encryption\Encrypter;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;

uses(RefreshDatabase::class);

function llaveDePrueba(): string
{
    return 'base64:'.base64_encode(random_bytes(32));
}

function cifradorDe(string $llave): Encrypter
{
    return new Encrypter(base64_decode(substr($llave, 7)), (string) config('app.cipher'));
}

/** calify_weights tiene RLS forzada (2026_11_17_000001): todo acceso va como titular. */
function pesoDe(User $persona, string $kg, string $fecha = '2026-12-01'): string
{
    return ContextoDelTitular::conTitular((int) $persona->id, function () use ($persona, $kg, $fecha): string {
        $peso = (new WeightEntry(['weight_kg' => $kg, 'recorded_at' => $fecha]))->forceFill(['user_id' => $persona->id]);
        $peso->save();

        return (string) $peso->id;
    });
}

function crudoDe(User $persona, string $id): string
{
    return ContextoDelTitular::conTitular((int) $persona->id, fn (): string => (string) DB::table('calify_weights')->where('id', $id)->value('weight_kg'));
}

function leidoDe(User $persona, string $id): ?string
{
    return ContextoDelTitular::conTitular((int) $persona->id, fn (): ?string => WeightEntry::find($id)?->weight_kg);
}

afterEach(function () {
    config()->set('calify.llave_de_datos', null);
    config()->set('calify.llaves_de_datos_anteriores', []);
    LlaveDeDatos::instalar();
});

it('la lista de columnas cifradas cubre todo cast cifrado de app/Models y de los modelos de privacidad', function () {
    $encontradas = [];
    $modelos = array_merge(
        array_map(fn (string $f): string => 'App\\Models\\'.basename($f, '.php'), glob(app_path('Models/*.php')) ?: []),
        [\Hefesto\Shared\Privacidad\Modelos\Bloqueo::class, \Hefesto\Shared\Privacidad\Modelos\Solicitud::class],
    );
    foreach ($modelos as $clase) {
        if (! is_subclass_of($clase, Model::class) || (new ReflectionClass($clase))->isAbstract()) {
            continue;
        }
        foreach ((new $clase)->getCasts() as $columna => $cast) {
            if (str_starts_with((string) $cast, 'encrypted') || str_starts_with((string) $cast, CifradoCast::class)) {
                $encontradas[$clase][] = $columna;
            }
        }
    }
    $lista = ColumnasCifradas::porModelo();
    ksort($encontradas);
    ksort($lista);
    foreach ($lista as &$cols) {
        sort($cols);
    }
    foreach ($encontradas as &$cols) {
        sort($cols);
    }

    expect($lista)->toBe($encontradas)
        ->and($lista[WeightEntry::class] ?? null)->toBe(['weight_kg']);
});

it('migra lo cifrado con la app.key y después se lee con otra app.key y sin la llave anterior', function () {
    $appVieja = (string) config('app.key');
    $ana = User::factory()->create();
    $beto = User::factory()->create();
    $idAna = pesoDe($ana, '81.5');
    $idBeto = pesoDe($beto, '70.2');
    $tabla = 'calify_weights';
    $crudoViejo = crudoDe($ana, $idAna);
    expect(cifradorDe($appVieja)->decrypt($crudoViejo, false))->toBe('81.5');

    $datos = llaveDePrueba();
    config()->set('calify.llave_de_datos', $datos);
    config()->set('calify.llaves_de_datos_anteriores', [$appVieja]);
    LlaveDeDatos::instalar();

    expect(leidoDe($ana, $idAna))->toBe('81.5');
    $this->artisan('calify:recifrar-datos', ['--simular' => true])
        ->expectsOutputToContain("{$tabla}.weight_kg: 2 por recifrar")
        ->assertExitCode(0);
    expect(crudoDe($ana, $idAna))->toBe($crudoViejo);

    $this->artisan('calify:recifrar-datos')->assertExitCode(0);
    $crudoNuevo = crudoDe($ana, $idAna);
    expect(cifradorDe($datos)->decrypt($crudoNuevo, false))->toBe('81.5')
        ->and(cifradorDe($datos)->decrypt(crudoDe($beto, $idBeto), false))->toBe('70.2')
        ->and(fn () => cifradorDe($appVieja)->decrypt($crudoNuevo, false))->toThrow(\Illuminate\Contracts\Encryption\DecryptException::class);

    $this->artisan('calify:recifrar-datos')->expectsOutputToContain("{$tabla}.weight_kg: 0 por recifrar, 2 al día")->assertExitCode(0);
    expect(crudoDe($ana, $idAna))->toBe($crudoNuevo);

    config()->set('calify.llaves_de_datos_anteriores', []);
    config()->set('app.key', llaveDePrueba());
    app()->forgetInstance('encrypter');
    LlaveDeDatos::instalar();
    expect(leidoDe($ana, $idAna))->toBe('81.5')
        ->and(leidoDe($beto, $idBeto))->toBe('70.2');
});

it('lo que no descifra con ninguna llave queda intacto, se informa por id y sale con error, sin mostrar valores', function () {
    $persona = User::factory()->create();
    $id = pesoDe($persona, '81.5');
    $tabla = 'calify_weights';
    $ajeno = cifradorDe(llaveDePrueba())->encrypt('VALOR-AJENO', false);
    ContextoDelTitular::conTitular((int) $persona->id, fn () => DB::table($tabla)->where('id', $id)->update(['weight_kg' => $ajeno]));
    config()->set('calify.llave_de_datos', llaveDePrueba());
    LlaveDeDatos::instalar();

    $this->artisan('calify:recifrar-datos')
        ->expectsOutputToContain("{$tabla}.weight_kg: ilegibles en id {$id}")
        ->doesntExpectOutputToContain('VALOR-AJENO')
        ->assertExitCode(1);
    expect(crudoDe($persona, $id))->toBe($ajeno);
});

it('un valor sin forma de cifrado en una columna encrypted es ilegible, no texto plano', function () {
    $persona = User::factory()->create();
    $id = pesoDe($persona, '81.5');
    ContextoDelTitular::conTitular((int) $persona->id, fn () => DB::table('calify_weights')->where('id', $id)->update(['weight_kg' => '81.5']));
    config()->set('calify.llave_de_datos', llaveDePrueba());
    LlaveDeDatos::instalar();

    $this->artisan('calify:recifrar-datos')
        ->expectsOutputToContain("calify_weights.weight_kg: ilegibles en id {$id}")
        ->assertExitCode(1);
});

it('un texto plano en una columna de CifradoCast no se toca', function () {
    $persona = User::factory()->create();
    $id = DB::table('privacidad_solicitudes')->insertGetId([
        'sistema' => 'calify', 'titular_type' => User::class, 'titular_id' => $persona->id, 'tipo' => 'acceso',
        'estado' => 'recibida', 'recibida_en' => now(), 'vence_en' => now()->addDays(30),
        'detalle' => 'detalle en claro heredado', 'verificacion_identidad' => '[]', 'created_at' => now(), 'updated_at' => now(),
    ]);
    config()->set('calify.llave_de_datos', llaveDePrueba());
    LlaveDeDatos::instalar();

    $this->artisan('calify:recifrar-datos')->assertExitCode(0);
    expect(DB::table('privacidad_solicitudes')->where('id', $id)->value('detalle'))->toBe('detalle en claro heredado');
});
```

Si `privacidad_solicitudes` exige otra columna no nula (`vendor/hefesto/laravel-shared/database/migrations/2026_08_13_000004_create_privacidad_solicitudes_table.php`), se agrega a la fila de la última prueba sin cambiar su aserción.

**Código:**
- `app/Support/Seguridad/ColumnasCifradas.php` (nuevo, `final`): `porModelo(): array<class-string<Model>, list<string>>` (y `conRls(string $tabla): bool`, abajo) con la lista literal del Diagnóstico:
  - `JournalEntry`, `HealthProfile`, `NutritionPlan`, `HabitEntry`, `MealRecord` y `PanicEvent` → `['payload']`;
  - `WeightEntry` → `['weight_kg']`;
  - `Bloqueo` → `['motivo', 'levantado_motivo']`;
  - `Solicitud` → `['detalle', 'fundamento_resolucion', 'verificacion_identidad']`.
- `app/Console/Commands/RecifrarDatos.php` (nuevo), con la firma `calify:recifrar-datos {--simular : solo cuenta, no escribe}`. **Tablas con RLS forzada** (`database/migrations/2026_11_17_000001_enable_calify_row_level_security.php`: todas las `calify_*` de la lista): el comando recorre los titulares (`DB::table('users')->orderBy('id')->pluck('id')`) y procesa cada tabla dentro de `ContextoDelTitular::conTitular($id, …)` (`app/Support/Calify/Rls/ContextoDelTitular.php:74`) **y además** con `->where('user_id', $id)` explícito: un superusuario (el de `tools/dev/test-aislado.sh`) o un motor sin RLS ignora la política, y sin el filtro cada titular leería las filas de todos (conteos duplicados); sin titular, la política devuelve cero filas y el comando diría «0 por recifrar» sin migrar nada. Las de privacidad (`privacidad_*`) no tienen RLS y se recorren directo. `ColumnasCifradas::conRls(string $tabla): bool` decide cuál es cuál con la lista de esa migración. Los contadores se suman por tabla y columna entre todos los titulares. Por cada modelo y columna, con `(new $clase)->getTable()` y `getKeyName()`, recorre `DB::table(...)->whereNotNull($columna)->orderBy($llave)->chunkById(500, …, $llave)` y procesa cada valor crudo así:
  - si `! CifradoCast::estaCifrado($crudo)`: **solo** en columnas cuyo cast (`(new $clase)->getCasts()[$columna]`) empieza con `CifradoCast::class` se salta (texto plano heredado que `CifradoCast` lee tal cual); en columnas `encrypted`/`encrypted:array` cuenta como ilegible (dato corrupto: Eloquent no lo podría leer);
  - si `LlaveDeDatos::encrypter()` **sin** anteriores (`new Encrypter(vigente)`) lo descifra, cuenta como «al día»;
  - si no, intenta con el encrypter con anteriores. Si descifra, cuenta como «por recifrar» y, sin `--simular`, hace `update` de esa fila con `encrypt($claro, false)` de la vigente, dentro de una transacción por bloque;
  - si no descifra con ninguna, cuenta como «ilegible» y anota su id.

  Por cada tabla y columna imprime `"{tabla}.{columna}: {n} por recifrar, {m} al día"` y, si hay ilegibles, `"{tabla}.{columna}: ilegibles en id {ids separados por coma}"`. Nunca imprime ni registra valores. Termina con código 1 si hubo algún ilegible y con 0 si no.

  Si la llave vigente es la `app.key` (sin `DATA_ENCRYPTION_KEY`), avisa con `$this->warn('Sin DATA_ENCRYPTION_KEY: la llave vigente es la APP_KEY de este proceso.')` y sigue igual.
- El comando no se agrega al scheduler. Lo corre la persona del despliegue (el runbook es del plan de dev-71).

**Rojo:**
```
~/bin/carga-segura llaves-2-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_llaves tests/Feature/RecifrarDatosTest.php
```

**Verificación:**
```
~/bin/carga-segura llaves-2-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint app/Support/Seguridad/ColumnasCifradas.php app/Console/Commands/RecifrarDatos.php tests/Feature/RecifrarDatosTest.php
~/bin/carga-segura llaves-2 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_llaves tests/Feature/RecifrarDatosTest.php tests/Feature/LlaveDeDatosTest.php
~/bin/carga-segura llaves-2-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Seguridad/ColumnasCifradas.php app/Console/Commands/RecifrarDatos.php
```

**Commit:** `feat(seguridad): comando para pasar lo ya cifrado con la APP_KEY a la llave de datos, sin mostrar valores` -- `app/Support/Seguridad/ColumnasCifradas.php app/Console/Commands/RecifrarDatos.php tests/Feature/RecifrarDatosTest.php`.

## Tarea 3: APP_KEY, cookie y almacén de sesión propios del backoffice

**Pruebas de aceptación** (crear `tests/Feature/SesionPropiaDelBackofficeTest.php`, literal):

```php
<?php

use App\Models\User;
use App\Models\WeightEntry;
use App\Support\Calify\Rls\ContextoDelTitular;
use App\Support\Seguridad\ArranqueDeProduccion;
use App\Support\Seguridad\LlaveDeDatos;
use Illuminate\Auth\SessionGuard;
use Illuminate\Cookie\CookieValuePrefix;
use Illuminate\Encryption\Encrypter;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Crypt;
use Illuminate\Support\Str;
use Spatie\Permission\Models\Role;

uses(RefreshDatabase::class);

function otraLlave(): string
{
    return 'base64:'.base64_encode(random_bytes(32));
}

function usarAppKey(string $llave): void
{
    config()->set('app.key', $llave);
    app()->forgetInstance('encrypter');
    Crypt::clearResolvedInstance('encrypter');
}

/** Una cookie de sesión tal como la arma EncryptCookies con la llave dada. */
function cookieDeSesion(string $llave, string $idDeSesion): string
{
    $bytes = base64_decode(substr($llave, 7));
    $cifrador = new Encrypter($bytes, (string) config('app.cipher'));
    $nombre = (string) config('session.cookie');

    return $cifrador->encrypt(CookieValuePrefix::create($nombre, $bytes).$idDeSesion, false);
}

function sesionDeAdministrador(): string
{
    $admin = User::factory()->create();
    $admin->assignRole(Role::firstOrCreate(['name' => 'super_admin', 'guard_name' => 'web']));
    $sesion = app('session')->driver();
    $sesion->setId($id = Str::random(40));
    $sesion->put('login_web_'.sha1(SessionGuard::class), $admin->getKey());
    $sesion->put('auth.two_factor_verified', true);
    $sesion->save();
    // Con SESSION_DRIVER=array el Store es el mismo objeto que usa StartSession y loadSession()
    // mezcla lo que tenga en memoria: se vacía para que la petición dependa SOLO de la cookie.
    $sesion->flush();

    return $id;
}

afterEach(function () {
    config()->set('calify.llave_de_datos', null);
    LlaveDeDatos::instalar();
});

it('control: una cookie hecha con la APP_KEY del backoffice abre el panel', function () {
    $backoffice = otraLlave();
    usarAppKey($backoffice);
    $id = sesionDeAdministrador();

    $this->withUnencryptedCookie((string) config('session.cookie'), cookieDeSesion($backoffice, $id))
        ->get('/admin')
        ->assertOk();
});

it('una cookie firmada con la APP_KEY de la api no abre sesión en el backoffice', function () {
    $api = otraLlave();
    $backoffice = otraLlave();
    usarAppKey($backoffice);
    $id = sesionDeAdministrador();

    $this->withUnencryptedCookie((string) config('session.cookie'), cookieDeSesion($api, $id))
        ->get('/admin')
        ->assertRedirect('/admin/login');
});

it('los datos cifrados existentes se leen igual con la APP_KEY de la api y con la del backoffice', function () {
    config()->set('calify.llave_de_datos', otraLlave());
    LlaveDeDatos::instalar();
    usarAppKey(otraLlave());
    $persona = User::factory()->create();
    $leer = fn (string $id): ?string => ContextoDelTitular::conTitular((int) $persona->id, fn (): ?string => WeightEntry::find($id)?->weight_kg);
    $id = ContextoDelTitular::conTitular((int) $persona->id, function () use ($persona): string {
        $peso = (new WeightEntry(['weight_kg' => '81.5', 'recorded_at' => '2026-12-01']))->forceFill(['user_id' => $persona->id]);
        $peso->save();

        return (string) $peso->id;
    });

    foreach (['api' => otraLlave(), 'backoffice' => otraLlave()] as $appKeyDelServicio) {
        usarAppKey($appKeyDelServicio);
        LlaveDeDatos::instalar();
        expect($leer($id))->toBe('81.5');
    }
});

it('el almacén de sesiones tiene un prefijo por rol y la sesión lo usa', function () {
    $prefijo = fn (string $rol): string => (function () use ($rol): string {
        $_SERVER['HEFESTO_ROL'] = $_ENV['HEFESTO_ROL'] = $rol;
        try {
            return (string) ((require config_path('cache.php'))['stores']['sesiones']['prefix'] ?? '');
        } finally {
            unset($_SERVER['HEFESTO_ROL'], $_ENV['HEFESTO_ROL']);
        }
    })();

    expect($prefijo('api'))->not->toBe($prefijo('backoffice'))
        ->and($prefijo('backoffice'))->toContain('sesion-backoffice')
        ->and(config('cache.stores.sesiones.driver'))->toBe('redis')
        ->and(config('cache.stores.array'))->not->toBeNull()
        ->and(config('session.store'))->toBe('sesiones');
});

it('en producción el backoffice exige su cookie propia y la sesión cifrada; la api no puede usar la del backoffice', function (string $rol, string $cookie, bool $cifrada, ?string $falla) {
    config()->set('mfa.enabled', true);
    config()->set('mfa.show_code', false);
    config()->set('session.secure', true);
    config()->set('session.path', '/');
    config()->set('session.domain', null);
    config()->set('app.url', 'https://sistema.ejemplo.cl');
    config()->set('calify.llave_de_datos', otraLlave());
    config()->set('despliegue.rol', $rol);
    config()->set('session.cookie', $cookie);
    config()->set('session.encrypt', $cifrada);

    $problemas = implode(' ', array_filter(
        ArranqueDeProduccion::problemas(true),
        fn (string $p): bool => str_contains($p, 'SESSION_'),
    ));
    $falla === null ? expect($problemas)->toBe('') : expect($problemas)->toContain($falla);
})->with([
    'backoffice correcto' => ['backoffice', '__Host-calify_admin_session', true, null],
    'backoffice con la cookie de la api' => ['backoffice', '__Host-calify_session', true, 'SESSION_COOKIE'],
    'backoffice sin cifrar la sesión' => ['backoffice', '__Host-calify_admin_session', false, 'SESSION_ENCRYPT'],
    'api con la cookie del backoffice' => ['api', '__Host-calify_admin_session', true, 'SESSION_COOKIE'],
    'api correcta' => ['api', '__Host-calify_session', true, null],
]);
```

**Código:**
- `config/cache.php` (nuevo), con **solo** `stores` (lo demás sale del framework, `LoadConfiguration.php:140-152`):
  ```php
  <?php

  use Illuminate\Support\Str;

  return [
  'stores' => [
      // Las sesiones de cada servicio, con prefijo propio: la api y el backoffice no comparten llaves en Redis.
      'sesiones' => [
          'driver' => 'redis',
          'connection' => env('SESSION_CONNECTION', 'default'),
          'lock_connection' => env('SESSION_CONNECTION', 'default'),
          'prefix' => Str::slug((string) env('APP_NAME', 'laravel')).'-sesion-'.Str::slug((string) env('HEFESTO_ROL', 'completo')).':',
      ],
  ],
  ];
  ```
  Si con ese archivo `config('cache.stores.array')` o `config('cache.default')` desaparecen (la prueba lo comprueba), se agrega `'default' => env('CACHE_STORE', 'database')` y se repiten los almacenes de `vendor/laravel/framework/config/cache.php` que use el repo. Se deja escrito en el informe.
- `config/session.php:104`: `'store' => env('SESSION_STORE', 'sesiones')`, con un comentario de una línea que diga que solo aplica a drivers de caché (`redis` en producción).
- `app/Support/Seguridad/ArranqueDeProduccion.php`, `problemasDeLaSesion()`, con `config('despliegue.rol')`:
  - en `backoffice`, si `session.cookie !== '__Host-calify_admin_session'`, da `'SESSION_COOKIE del backoffice tiene que ser __Host-calify_admin_session: con la misma cookie que la api, el navegador las mezcla.'`; y si `session.encrypt` no es `true` (`FILTER_VALIDATE_BOOL`), da `'SESSION_ENCRYPT tiene que ser true en el backoffice: la sesión del panel va cifrada con su APP_KEY.'`;
  - en `api`, si `session.cookie === '__Host-calify_admin_session'`, da `'SESSION_COOKIE de la api no puede ser la del backoffice.'`.

  El nombre `__Host-calify_admin_session` va en una constante de la clase. Las reglas existentes no cambian. `configuracionDeProduccionSana()` de `ArranqueDeProduccionTest` no fija rol (`despliegue.rol` vale `completo` en pruebas), así que esa prueba no cambia.
- En esta tarea no se toca `docker-compose.endurecido.yml`: los montajes y la cookie del backoffice van en la Tarea 4.

**Rojo:**
```
~/bin/carga-segura llaves-3-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_llaves tests/Feature/SesionPropiaDelBackofficeTest.php
```
(Fallan el prefijo por rol, el `session.store` y las reglas de producción. La prueba de la cookie de la api ya pasa hoy si la APP_KEY es distinta: ella fija la propiedad, y la de control garantiza que no pasa por un panel roto.)

**Verificación:**
```
~/bin/carga-segura llaves-3-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint config/cache.php config/session.php app/Support/Seguridad/ArranqueDeProduccion.php tests/Feature/SesionPropiaDelBackofficeTest.php
~/bin/carga-segura llaves-3 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_llaves tests/Feature/SesionPropiaDelBackofficeTest.php tests/Feature/LlaveDeDatosTest.php tests/Feature/RecifrarDatosTest.php tests/Feature/ArranqueDeProduccionTest.php tests/Feature/AccesoPanelesTest.php tests/Feature/FronteraDeRolTest.php
~/bin/carga-segura llaves-3-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Seguridad/ArranqueDeProduccion.php
```

**CHANGELOG.md:** inmediatamente después de la línea 10 (`- Devolución pendiente: …`), la línea exacta:

```text
- Llaves: los datos cifrados y las huellas de acceso usan DATA_ENCRYPTION_KEY, compartida y distinta de la APP_KEY; `calify:recifrar-datos` migra lo cifrado con la APP_KEY; el backoffice tiene APP_KEY, cookie (`__Host-calify_admin_session`) y almacén de sesión propios, así que una cookie de la api no abre el panel.
```

**Commit:** `fix(seguridad): el backoffice tiene cookie y almacén de sesión propios, y producción exige su configuración` -- `config/cache.php config/session.php app/Support/Seguridad/ArranqueDeProduccion.php tests/Feature/SesionPropiaDelBackofficeTest.php CHANGELOG.md`.

## Tarea 4: el compose monta la llave de datos en todos los servicios y una APP_KEY propia en el backoffice

**Antes de empezar:** `git -C . merge-base --is-ancestor origin/bugfix/aislar-backoffice-de-api HEAD`, o `grep -c net-data-admin docker-compose.endurecido.yml` mayor que 0. Si ninguna se cumple:
- `git fetch origin` y `git merge origin/develop` (merge normal, nunca rebase);
- si sigue sin estar, el constructor se detiene y escribe en `bloqueo.md`: «falta aislar-backoffice-de-api en develop».

Las Tareas 1 a 3 ya commiteadas no se tocan.

**Pruebas de aceptación** (crear `tests/Feature/LlavesEnElComposeTest.php`, literal):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/**
 * La llave de datos es la misma en los cuatro servicios de la aplicación; la
 * APP_KEY del backoffice es otra y su cookie de sesión también. Todo llega
 * como archivo, nunca como variable de entorno.
 */

/** @return array<string, mixed> */
function composeDeLlaves(): array
{
    return Yaml::parseFile(base_path('docker-compose.endurecido.yml'));
}

/** @return array<string, string> fuente por destino */
function secretosDeLlaves(string $servicio): array
{
    $mapa = [];
    foreach (composeDeLlaves()['services'][$servicio]['secrets'] ?? [] as $secreto) {
        $mapa[(string) $secreto['target']] = (string) $secreto['source'];
    }

    return $mapa;
}

/** @return array<string, string> */
function entornoDeLlaves(string $servicio): array
{
    $entorno = [];
    foreach (composeDeLlaves()['services'][$servicio]['environment'] ?? [] as $clave => $valor) {
        $entorno[(string) $clave] = (string) $valor;
    }

    return $entorno;
}

it('los cuatro servicios reciben la misma llave de datos y la llave anterior, como archivo', function (): void {
    foreach (['api', 'backoffice', 'worker', 'scheduler'] as $servicio) {
        $secretos = secretosDeLlaves($servicio);
        $entorno = entornoDeLlaves($servicio);

        expect($secretos['data_encryption_key'] ?? null)->toBe('app_data_encryption_key', $servicio)
            ->and($secretos['data_encryption_previous_keys'] ?? null)->toBe('app_data_encryption_previous_keys', $servicio)
            ->and($entorno['DATA_ENCRYPTION_KEY_FILE'] ?? null)->toBe('/run/secrets/data_encryption_key', $servicio)
            ->and($entorno['DATA_ENCRYPTION_PREVIOUS_KEYS_FILE'] ?? null)->toBe('/run/secrets/data_encryption_previous_keys', $servicio)
            ->and($entorno)->not->toHaveKey('DATA_ENCRYPTION_KEY')
            ->and($entorno)->not->toHaveKey('APP_KEY');
    }
});

it('el backoffice tiene APP_KEY propia y la api, el worker y el scheduler comparten la de hoy', function (): void {
    expect(secretosDeLlaves('backoffice')['app_key'] ?? null)->toBe('backoffice_app_key');
    foreach (['api', 'worker', 'scheduler'] as $servicio) {
        expect(secretosDeLlaves($servicio)['app_key'] ?? null)->toBe('app_app_key', $servicio);
    }

    $secretos = composeDeLlaves()['secrets'];
    expect($secretos['backoffice_app_key']['file'] ?? null)->toBe('${ISLA_SECRETOS}/backoffice/app_key')
        ->and($secretos['app_data_encryption_key']['file'] ?? null)->toBe('${ISLA_SECRETOS}/app/data_encryption_key')
        ->and($secretos['app_data_encryption_previous_keys']['file'] ?? null)->toBe('${ISLA_SECRETOS}/app/data_encryption_previous_keys');
});

it('el backoffice conserva los demás secretos que ya recibía', function (): void {
    $backoffice = secretosDeLlaves('backoffice');
    foreach (['db_password', 'redis_password', 'aws_access_key_id', 'aws_secret_access_key', 'resend_api_key'] as $destino) {
        expect($backoffice[$destino] ?? null)->toBe('app_'.$destino, $destino);
    }
    expect($backoffice)->not->toHaveKey('gw_upstream_secret')
        ->and($backoffice)->not->toHaveKey('gw_session_secret');
});

it('el backoffice usa su cookie de sesión y la api la común, las dos cifradas', function (): void {
    expect(entornoDeLlaves('backoffice')['SESSION_COOKIE'] ?? null)->toBe('__Host-calify_admin_session')
        ->and(entornoDeLlaves('api')['SESSION_COOKIE'] ?? null)->toBe('__Host-calify_session')
        ->and(entornoDeLlaves('backoffice')['SESSION_ENCRYPT'] ?? null)->toBe('true')
        ->and(entornoDeLlaves('api')['SESSION_ENCRYPT'] ?? null)->toBe('true');
});
```

**Código** (`docker-compose.endurecido.yml`; no se toca nada de redes ni de `TRUSTED_PROXIES`):
- Bloque `secrets:` de primer nivel (`:581` y siguientes), después de `app_gw_session_secret`:
  - `app_data_encryption_key: file: ${ISLA_SECRETOS}/app/data_encryption_key`;
  - `app_data_encryption_previous_keys: file: ${ISLA_SECRETOS}/app/data_encryption_previous_keys`;
  - `backoffice_app_key: file: ${ISLA_SECRETOS}/backoffice/app_key`.

  Cada uno lleva un comentario de una línea. El de la llave anterior dice: «mismo valor que app/app_key mientras dure la migración; se quita con su montaje y su variable cuando se retire».
- Ancla `x-laravel` (`:53-65`): agrega `app_data_encryption_key` → `data_encryption_key` y `app_data_encryption_previous_keys` → `data_encryption_previous_keys`.
- `api` (`:315-331`, la lista que reemplaza la del ancla): agrega los mismos dos.
- `backoffice`: lista `secrets:` propia y completa (la del ancla con `backoffice_app_key` → `app_key` en vez de `app_app_key`, más los dos de datos), con el comentario «La lista entera: `secrets` no se fusiona con la del ancla, la reemplaza».
- Ancla `x-laravel-entorno` (`:84-86`): `DATA_ENCRYPTION_KEY_FILE: /run/secrets/data_encryption_key` y `DATA_ENCRYPTION_PREVIOUS_KEYS_FILE: /run/secrets/data_encryption_previous_keys`.
- `backoffice.environment`: `SESSION_COOKIE: __Host-calify_admin_session`, que pisa la del ancla (`:141`).
- Si `worker` o `scheduler` tienen lista `secrets:` propia, agregar ahí los dos de datos. La prueba lo detecta.
- `README-despliegue.md`, si lista los archivos de `${ISLA_SECRETOS}`: agrega los tres archivos nuevos con su dueño (82).
- `tests/Feature/DespliegueEndurecidoTest.php:331-335` (prueba existente que se ajusta): dentro del `foreach (['api', 'backoffice'] …)`, la aserción de `SESSION_COOKIE` pasa a `->toBe($nombre === 'backoffice' ? '__Host-calify_admin_session' : '__Host-calify_session')`. Nada más de ese archivo cambia.

**Rojo:**
```
~/bin/carga-segura llaves-4-rojo -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_llaves tests/Feature/LlavesEnElComposeTest.php
```

**Verificación:**
```
~/bin/carga-segura llaves-4-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint tests/Feature/LlavesEnElComposeTest.php tests/Feature/DespliegueEndurecidoTest.php
~/bin/carga-segura llaves-4 -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_llaves tests/Feature/LlavesEnElComposeTest.php tests/Feature/CorreoEnElComposeTest.php tests/Feature/DespliegueEndurecidoTest.php tests/Feature/DespliegueUnicoTest.php tests/Feature/ContratoV2EnElDespliegueTest.php tests/Feature/Calify/RolDeAplicacionEnComposeTest.php tests/Feature/Calify/DeploymentArtifactTest.php tests/Feature/Calify/SesionDetrasDelGatewayTest.php
```

**Commit:** `fix(despliegue): el compose entrega la llave de datos a todos los servicios y una APP_KEY y cookie propias al backoffice` -- `docker-compose.endurecido.yml tests/Feature/LlavesEnElComposeTest.php tests/Feature/DespliegueEndurecidoTest.php` (más `README-despliegue.md` si se tocó).

## Verificación final (la registra el arquitecto)

```
~/bin/carga-segura llaves-final -- env TEST_AISLADO_IMAGEN=calify-fit-api-test-git:local TEST_AISLADO_MOTOR=postgres TEST_AISLADO_DB=calify-pgtest-postgres ./tools/dev/test-aislado.sh calify_llaves_final tests/Feature
~/bin/carga-segura llaves-stan -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
~/bin/carga-segura llaves-pint -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -e HOME=/tmp -v "$PWD:/app" -w /app calify-fit-api-test-git:local ./vendor/bin/pint --test
~/bin/carga-segura llaves-rtf -- red-team-fuzzer --base 6ea5f7e .
~/bin/carga-segura llaves-upd -- universal-pattern-detector --with-semgrep .
```

## Orden de despliegue (lo ejecuta el plan de dev-71; se deja aquí para que los dos coincidan)

0. infra-contabo crea los tres archivos de secreto, antes del primer `compose up` con esta rama: sin ellos, el arranque falla cerrado.
1. Desplegar esta rama con `DATA_ENCRYPTION_KEY` nueva y `DATA_ENCRYPTION_PREVIOUS_KEYS` = APP_KEY actual en **todos** los servicios, y la misma APP_KEY de hoy en todos.
2. `php artisan calify:recifrar-datos --simular` y después `php artisan calify:recifrar-datos` en el contenedor `api`. Tiene que terminar con código 0.
3. La Tarea 4 ya monta `backoffice/app_key` desde el primer despliegue. Para respetar el orden «datos primero», infra-contabo escribe al principio `backoffice/app_key` con el **mismo** valor que `app/app_key`. Recién después del paso 2 lo reemplaza por `APP_KEY_BACKOFFICE` y reinicia el backoffice. Mientras tanto la cookie ya es propia, pero la llave todavía no.
4. `DATA_ENCRYPTION_PREVIOUS_KEYS` se mantiene mientras haya filas de `activity_log` con huellas viejas (el borrado de cuenta las busca con ella). Se quita cuando la retención de la bitácora las haya purgado. Esa fecha la fija el plan de dev-71.

## Fuera de alcance

- Sops, `secretos_archivos` de infra-contabo, `config/proxies.php` y las redes del compose: son de los planes de dev-71.
- Retirar `DATA_ENCRYPTION_PREVIOUS_KEYS`: es un cambio aparte del compose (quitar el montaje, la variable y el secreto). Dev-71 propone hacerlo 7 días después del despliegue. Mientras `DATA_ENCRYPTION_PREVIOUS_KEYS_FILE` exista, el archivo tiene que existir y no puede estar vacío (`SecretosDeArchivo.php:41-49`).
- Rotar la APP_KEY de la api: no lo pide este carril. Si se rota, las huellas de `LimiteDeAccesoDePacientes` y el amarre de `SesionDelGateway` se reinician (efecto aceptable, porque son contadores y sesiones).
- `EncryptedSeguro` del paquete compartido sigue usando `Crypt::` (la APP_KEY). La prueba de guarda impide usarlo en `app/`. Cambiar el paquete es una decisión aparte.
- La bóveda (`calify_vault_records`): se cifra en el cliente y no depende de llaves del servidor.
- La suite completa corre en GitHub con `ci-github.sh` sobre el commit publicado.

Sellado con crítica externa: `.superpowers/minimax/separar-llaves-backoffice/critica-otra-casa.md` (agy cuenta 1 directo, Google/Gemini, 2026-12-07 00:29, `CRITICA: OK` sobre el plan 4487e3f7; esta línea es el único cambio posterior).

PLAN_LISTO
