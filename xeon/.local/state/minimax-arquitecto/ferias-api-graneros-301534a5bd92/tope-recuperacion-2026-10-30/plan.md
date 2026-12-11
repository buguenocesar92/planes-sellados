## Diagnóstico

**No hay archivo de crítica previa**: `error.tmp` en el directorio de estado está vacío. Este plan parte de cero.

**Una sola puerta en este repo.** La recuperación vive únicamente en el panel de Filament: `app/Providers/Filament/AdminPanelProvider.php:69` enciende `->passwordReset()` sin subclasear (el comentario de las líneas 53-68 lo dice explícito) y la atiende la página de vendor `vendor/filament/filament/src/Auth/Pages/PasswordReset/RequestPasswordReset.php`. No existe `password.email`: `routes/web.php:10-47` documenta el retiro de `/olvide-contrasena`, y `tests/Feature/UnaSolaPuertaDeAccesoTest.php:255-261` ya falla si reaparece. `User::sendPasswordResetNotification()` (`app/Models/User.php:55-58`) solo se alcanzaría por `Password::sendResetLink()` sin callback, que nadie invoca en `app/` ni `routes/` (la Tarea 2 lo deja comprobado con `grep`). Consecuencia: el test de aceptación «las dos puertas suman al mismo contador» no aplica; se reemplaza por un test que fija que el panel usa la subclase propia (única puerta).

**Frenos actuales y por qué no bastan.**
- Por IP: `RequestPasswordReset.php:58-64` llama `$this->rateLimit(2)`; la llave es `sha1(componente|método|IP)` (`vendor/danharrin/livewire-rate-limiting/src/WithRateLimiting.php:27`). Cambiar de IP estrena cupo.
- Por cuenta: el broker devuelve `RESET_THROTTLED` si hay token creado hace menos de `throttle` segundos (`vendor/laravel/framework/src/Illuminate/Auth/Passwords/PasswordBroker.php:94-96`, `DatabaseTokenRepository.php:110-134`). `config/auth.php` no está versionado, así que rige el del framework: `throttle => 60` (`vendor/laravel/framework/config/auth.php:98`). Resultado: hasta 60 correos por hora contra una cuenta desde IPs distintas.

**Fuga de información hoy.** `RequestPasswordReset.php:95-99`: si el estado no es `RESET_LINK_SENT`, muestra `getFailureNotification($status)` en rojo con `__($status)`: «No encontramos ningún usuario con ese correo electrónico.» (`lang/es/passwords.php:8`) para cuenta inexistente y «Por favor espere antes de reintentar.» (`:6`) para `RESET_THROTTLED`. Ambas delatan si la cuenta existe. Además, en ese camino el padre NO limpia el formulario (`:103` solo corre en el éxito), así que el estado del componente también difiere. La respuesta aceptada es: aviso verde título `__('passwords.sent')`, cuerpo «Si su cuenta no existe, no recibirá el correo electrónico.» (`vendor/filament/filament/resources/lang/es/auth/pages/password-reset/request-password-reset.php:36`) y formulario vacío.

**Huella canónica disponible.** `app/Filament/Pages/Auth/Ingresar.php:272-294` (`llaveDeCuenta`) ya busca la cuenta con el proveedor del guard y firma el correo GUARDADO con `HuellaDeCuenta::de()` (`app/Support/Seguridad/HuellaDeCuenta.php:52`), pero lleva el prefijo `acceso-panel:cuenta:` pegado. Hay que extraer la parte de la huella a `Ingresar::huellaDeCuenta()` sin alterar el contrato de `llaveDeCuenta` (vectores fijos en `tests/Feature/HuellaDeCuentaTest.php:52-58,74-87,110-127` y `tests/Feature/LlaveDeCuentaCanonicaTest.php`).

**Interruptor y configuración.** `config/seguridad.php:27-30` apaga `limitar_intentos` en `local`/`testing` (`phpunit.xml:32`). El patrón del repo para topes por cuenta que respetan ese interruptor es `app/Livewire/VerificarMfa.php:93-118`, con `hit()` atómico en `:247`. No se agregan variables `env()`: `tests/Feature/EnvExampleCompletoTest.php:125-139` exige nombrarlas en `.env.example`, y `.env.example` queda fuera de alcance.

**Restricciones de la batería que condicionan los tests.**
- `Livewire::test()` pasa por `RequestBroker` sin middleware y con `REMOTE_ADDR` fijo; para simular IPs distintas el repo ya usa `->instance()` + `request()->server->set('REMOTE_ADDR', …)` + llamada directa (`tests/Feature/LimiteDeIntentosDelPanelTest.php:73-88`).
- Los avisos de Filament van a `NotificationMailbox` (`scoped`, `vendor/filament/notifications/src/NotificationsServiceProvider.php:34`); `Notification::send()` solo hace `push` (`Notification.php:167-172`) y se leen con `flush()` + `pull()` (`NotificationMailbox.php:84-119`). Eso permite comparar la respuesta de una solicitud frenada con una aceptada, sin el `id` aleatorio (`Notification.php:81`).
- `RateLimiter` y el broker respetan `Carbon::setTestNow` (`ArrayStore.php:95`, `DatabaseTokenRepository.php:131`): `travel` sirve para la hora y para saltar el freno de 60 s del broker.
- Con `CACHE_STORE=array` (`phpunit.xml:28`) las llaves se inspeccionan con `Cache::getStore()->all()` (`ArrayStore.php:61`).
- `ArquitecturaDelPanelTest` y `ConvencionPermisosPanelTest` no alcanzan a las páginas que extienden `SimplePage` (precedente: `Ingresar` vive en el mismo directorio sin `HasPageShield`).

**Limitación conocida que se acepta:** la rama frenada por cuenta no pasa por el `Timebox` de 200 ms del broker (`PasswordBroker.php:84,112`), así que responde unos milisegundos antes. El objetivo pide mismo mensaje y estado; igualar tiempos queda fuera.

---

## Tarea 1: Base de datos desechable y script de verificación

**Archivos a crear (fuera del repo, NO versionar):**
- `/home/cesar/.local/state/minimax-arquitecto/ferias-api-graneros-301534a5bd92/tope-recuperacion-2026-10-30/verificar.sh`

Contenido exacto:

```bash
#!/usr/bin/env bash
# Uso: verificar.sh <etiqueta> <comando…>   Corre el comando con una MariaDB desechable y anexa la salida.
set -euo pipefail
ESTADO=/home/cesar/.local/state/minimax-arquitecto/ferias-api-graneros-301534a5bd92/tope-recuperacion-2026-10-30
VERIF="$ESTADO/verificacion.txt"
REPO=/home/cesar/Dev/muni/ferias-api-graneros
ETIQUETA="$1"; shift
cd "$REPO"
[ ! -f bootstrap/cache/config.php ] || { echo "Hay bootstrap/cache/config.php: php artisan config:clear antes" >&2; exit 1; }

NOMBRE="mariadb-recuperacion-$$"
PUERTO=$((20000 + $$ % 20000))
CLAVE_DB="$(head -c 18 /dev/urandom | base64 | tr -d '/+=')"   # nunca se imprime
trap 'docker stop "$NOMBRE" >/dev/null 2>&1 || true' EXIT

docker run -d --rm --name "$NOMBRE" -p "127.0.0.1:${PUERTO}:3306" \
  -e MARIADB_DATABASE=sistema_test -e MARIADB_USER=sistema \
  -e MARIADB_PASSWORD="$CLAVE_DB" -e MARIADB_ROOT_PASSWORD="$CLAVE_DB" \
  mariadb:11 >/dev/null

listo=0
for _ in $(seq 1 90); do
  if (exec 3<>"/dev/tcp/127.0.0.1/${PUERTO}") 2>/dev/null \
     && docker exec "$NOMBRE" healthcheck.sh --connect --innodb_initialized >/dev/null 2>&1; then
    listo=1; break
  fi
  sleep 1
done
[ "$listo" -eq 1 ] || { echo "MariaDB no abrió el puerto $PUERTO" >&2; exit 1; }

export APP_ENV=testing APP_KEY="base64:$(head -c 32 /dev/urandom | base64)" \
  DB_CONNECTION=mariadb DB_HOST=127.0.0.1 DB_PORT="$PUERTO" DB_DATABASE=sistema_test \
  DB_USERNAME=sistema DB_PASSWORD="$CLAVE_DB" BROADCAST_CONNECTION=null

{ echo "=== $ETIQUETA ($(date -Is)) ==="; "$@"; echo "=== fin $ETIQUETA: salida $? ==="; } 2>&1 | tee -a "$VERIF"
```

Notas obligatorias:
- NO exportar `CACHE_STORE`, `SESSION_DRIVER` ni `QUEUE_CONNECTION`: `phpunit.xml` los fija sin `force` y una variable real los pisaría.
- `php` debe ser 8.5 (`composer.json` → `"php": "^8.5"`). Comprobar con `php -r 'echo PHP_VERSION, PHP_EOL;'`. Si el host no tiene PHP 8.5, reemplazar cada `php …`/`./vendor/bin/…` de las tareas por el contenedor de la imagen del stack con red del host:

```bash
IMAGEN="$(docker inspect ferias-api-graneros-app-frankenphp --format '{{.Config.Image}}')"
docker run --rm --network host --user "$(id -u):$(id -g)" -v "$PWD:/app" -w /app -e HOME=/tmp \
  -e APP_ENV -e APP_KEY -e DB_CONNECTION -e DB_HOST -e DB_PORT -e DB_DATABASE -e DB_USERNAME -e DB_PASSWORD -e BROADCAST_CONNECTION \
  "$IMAGEN" php -d memory_limit=1G ./vendor/bin/pest <archivo>
```

**Verificación:**
```bash
chmod +x "$ESTADO/verificar.sh"
"$ESTADO/verificar.sh" humo php -d memory_limit=1G ./vendor/bin/pest tests/Feature/CorreoRestablecerContrasenaTest.php
```
Salida esperada: termina con `Tests:    4 passed` y `=== fin humo: salida 0 ===`.

**Criterios de aceptación:** el contenedor aparece en `docker ps` con el nombre `mariadb-recuperacion-<PID>` mientras corre y desaparece al terminar; `verificacion.txt` contiene el bloque `=== humo`; ningún valor de `CLAVE_DB`/`APP_KEY` aparece en `verificacion.txt`.

---

## Tarea 2: Test de aceptación en rojo

**Archivo a crear:** `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`

Antes, comprobar que no hay otra puerta (debe imprimir SOLO líneas de `vendor/` o ninguna):
```bash
grep -rn "sendResetLink\|Password::broker\|password\.email\|sendPasswordResetNotification" app routes config
```
Salida esperada: únicamente `app/Models/User.php:55` (la definición del método) y nada más.

Contenido COMPLETO del test:

```php
<?php

use App\Filament\Pages\Auth\Ingresar;
use App\Filament\Pages\Auth\SolicitarRecuperacion;
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use App\Support\Seguridad\HuellaDeCuenta;
use Filament\Facades\Filament;
use Filament\Notifications\NotificationMailbox;
use Illuminate\Cache\ArrayStore;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\RateLimiter;
use Spatie\Permission\Models\Role;

use function Pest\Livewire\livewire;

/**
 * Cuántas veces se puede pedir el enlace de recuperación de una misma cuenta.
 *
 * El freno de fábrica era por dirección de origen (dos por minuto) y el broker
 * de Laravel solo espacia 60 segundos por cuenta: desde varias direcciones se
 * podía usar la casilla de una cuenta como buzón de hasta sesenta correos por
 * hora. Ahora son tres por hora por CUENTA, contadas sobre la huella del correo
 * guardado —la misma que usa el tope de ingreso—, y cuando se frena la
 * respuesta es exactamente la de una solicitud aceptada: ni el tope, ni una
 * cuenta inexistente, ni el freno del broker dicen desde afuera si la cuenta
 * existe.
 *
 * El tope por cuenta sigue al interruptor general, apagado en la batería
 * (phpunit.xml): se enciende acá a propósito. El freno por dirección de
 * Filament NO depende de él, por eso cada solicitud sale de una dirección
 * distinta, como lo haría quien bombardea.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    config()->set('seguridad.limitar_intentos', true);
    config()->set('seguridad.recuperaciones_por_cuenta', 3);
    config()->set('seguridad.ventana_de_recuperacion_en_minutos', 60);

    Notification::fake();

    // Hora congelada: los contadores y el freno de 60 s del broker se mueven
    // con «travel», no con el reloj real.
    $this->travelTo(Carbon::create(2026, 10, 30, 10, 0, 0));

    $rol = (string) config('filament-shield.super_admin.name', 'super_admin');
    Role::findOrCreate($rol, 'web');

    $this->cuenta = User::factory()->create(['email' => 'ana@ejemplo.invalid']);
    $this->cuenta->assignRole($rol);
});

/**
 * Una solicitud de recuperación desde una dirección de origen concreta.
 *
 * Cada acción de Livewire en la prueba viaja por un cliente HTTP propio con su
 * REMOTE_ADDR fijo, así que se toma la instancia ya montada —con el correo ya
 * escrito— y se llama a «request()» como un método normal, en el mismo
 * proceso donde sí vale cambiar la dirección (mismo patrón que
 * LimiteDeIntentosDelPanelTest).
 *
 * Devuelve lo que vio quien pidió el enlace: los avisos del panel (sin el id
 * aleatorio) y lo que quedó en la casilla del correo. Es lo que se compara
 * entre una solicitud aceptada y una frenada.
 *
 * @return array{avisos: list<array<string, mixed>>, correo: mixed}
 */
function solicitarRecuperacionDesde(string $ip, string $correo): array
{
    $componente = livewire(SolicitarRecuperacion::class)
        ->fillForm(['email' => $correo])
        ->instance();

    request()->server->set('REMOTE_ADDR', $ip);

    $componente->request();

    $buzon = app(NotificationMailbox::class);
    $buzon->flush();

    $avisos = array_values(array_map(
        fn (array $aviso): array => collect($aviso)->except(['id'])->all(),
        $buzon->pull(),
    ));

    return ['avisos' => $avisos, 'correo' => $componente->data['email'] ?? null];
}

it('cuatro solicitudes con variantes del correo y desde direcciones distintas mandan exactamente tres correos, y la cuarta responde igual que las aceptadas', function () {
    $variantes = ['ana@ejemplo.invalid', 'ANA@ejemplo.invalid', 'Ana@Ejemplo.invalid', 'ana@EJEMPLO.INVALID'];
    $respuestas = [];

    foreach ($variantes as $i => $variante) {
        // Dos minutos entre una y otra: por encima del freno de 60 s del
        // broker, que si no se mete en el medio y esconde lo que se mide. Un
        // atacante que respete ese freno igual manda sesenta correos por hora.
        if ($i > 0) {
            $this->travel(2)->minutes();
        }

        $respuestas[] = solicitarRecuperacionDesde('10.0.0.'.($i + 1), $variante);
    }

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);

    // La aceptada: un solo aviso, en verde, con el texto de siempre y el
    // formulario limpio.
    expect($respuestas[0]['avisos'])->toHaveCount(1)
        ->and($respuestas[0]['avisos'][0]['title'])->toBe(__('passwords.sent'))
        ->and($respuestas[0]['avisos'][0]['status'])->toBe('success')
        ->and($respuestas[0]['correo'])->toBeEmpty();

    // La frenada: indistinguible de la aceptada.
    expect($respuestas[3]['avisos'])->toBe($respuestas[0]['avisos'])
        ->and($respuestas[3]['correo'])->toBe($respuestas[0]['correo']);
});

it('una cuenta inexistente no recibe nada y la respuesta es idéntica a la de una cuenta real', function () {
    $real = solicitarRecuperacionDesde('10.0.0.1', 'ana@ejemplo.invalid');
    $inexistente = solicitarRecuperacionDesde('10.0.0.2', 'nadie@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);
    $this->assertDatabaseMissing('password_reset_tokens', ['email' => 'nadie@ejemplo.invalid']);

    expect($inexistente['avisos'])->toHaveCount(1)
        ->and($inexistente['avisos'])->toBe($real['avisos'])
        ->and($inexistente['correo'])->toBe($real['correo'])
        ->and($inexistente['avisos'][0]['title'])->not->toBe(__('passwords.user'));
});

it('el freno de 60 segundos del broker tampoco se delata: dos solicitudes seguidas responden igual', function () {
    $primera = solicitarRecuperacionDesde('10.0.0.1', 'ana@ejemplo.invalid');

    $this->travel(10)->seconds();

    $segunda = solicitarRecuperacionDesde('10.0.0.2', 'ana@ejemplo.invalid');

    // Solo salió un correo: el broker frenó la segunda (RESET_THROTTLED)…
    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 1);

    // …y desde afuera nadie lo nota.
    expect($segunda['avisos'])->toBe($primera['avisos'])
        ->and($segunda['avisos'][0]['title'])->not->toBe(__('passwords.throttled'));
});

it('pasada la hora la cuenta vuelve a poder pedir el enlace', function () {
    foreach ([1, 2, 3, 4] as $i) {
        if ($i > 1) {
            $this->travel(2)->minutes();
        }

        solicitarRecuperacionDesde("10.0.0.{$i}", 'ana@ejemplo.invalid');
    }

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 3);

    // La ventana se cuenta desde la primera solicitud (10:00): a las 11:01 venció.
    $this->travelTo(Carbon::create(2026, 10, 30, 11, 1, 0));

    solicitarRecuperacionDesde('10.0.0.5', 'ana@ejemplo.invalid');

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 4);
});

it('ninguna llave de la caché lleva el correo en claro y el contador sale de la huella canónica de la cuenta', function () {
    solicitarRecuperacionDesde('10.0.0.1', 'ANA@ejemplo.invalid');

    $almacen = Cache::getStore();

    expect($almacen)->toBeInstanceOf(ArrayStore::class);

    $llaves = array_keys($almacen->all());
    $llave = SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid');

    // Sanidad: el contador está en ESTE almacén. Si el limitador escribiera
    // en otro, el recorrido de abajo pasaría sin mirar nada.
    expect($llaves)->toContain($llave)
        ->and(RateLimiter::attempts($llave))->toBe(1)
        ->and($llave)->toBe('recuperacion:'.HuellaDeCuenta::de('ana@ejemplo.invalid'))
        ->and($llave)->toMatch('/^recuperacion:[0-9a-f]{64}$/')
        ->and(SolicitarRecuperacion::llaveDeCuenta('ANA@ejemplo.invalid'))->toBe($llave);

    foreach ($llaves as $registrada) {
        expect(str_contains(mb_strtolower($registrada), 'ana@ejemplo.invalid'))
            ->toBeFalse("la llave «{$registrada}» lleva el correo en claro");
        expect(str_contains(mb_strtolower($registrada), 'ejemplo.invalid'))
            ->toBeFalse("la llave «{$registrada}» lleva el dominio del correo");
    }
});

it('el panel atiende la solicitud con la página propia, que es la única puerta de recuperación del sistema', function () {
    expect(Filament::getPanel('admin')->getRequestPasswordResetRouteAction())->toBe(SolicitarRecuperacion::class);

    $this->get(route('filament.admin.auth.password-reset.request'))
        ->assertOk()
        ->assertSeeLivewire(SolicitarRecuperacion::class);
});

it('con el interruptor general apagado, como en local, no se cuenta nada', function () {
    config()->set('seguridad.limitar_intentos', false);

    foreach ([1, 2, 3, 4] as $i) {
        if ($i > 1) {
            $this->travel(2)->minutes();
        }

        solicitarRecuperacionDesde("10.0.0.{$i}", 'ana@ejemplo.invalid');
    }

    Notification::assertSentToTimes($this->cuenta, RestablecerContrasenaNotification::class, 4);
    expect(RateLimiter::attempts(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid')))->toBe(0);
});

it('la llave de recuperación y la del ingreso comparten la huella de la cuenta', function () {
    $huellaDelIngreso = substr(Ingresar::llaveDeCuenta('ANA@ejemplo.invalid'), strlen('acceso-panel:cuenta:'));

    expect(SolicitarRecuperacion::llaveDeCuenta('ana@ejemplo.invalid'))->toBe('recuperacion:'.$huellaDelIngreso)
        ->and(Ingresar::huellaDeCuenta('ANA@ejemplo.invalid'))->toBe($huellaDelIngreso)
        ->and(Ingresar::huellaDeCuenta(null))->toBeNull()
        ->and(Ingresar::huellaDeCuenta("\u{00A0}"))->toBeNull()
        ->and(SolicitarRecuperacion::llaveDeCuenta(null))->toBeNull()
        ->and(Ingresar::llaveDeCuenta(null))->toBe('acceso-panel:cuenta:sin-correo');
});
```

**Verificación (rojo):**
```bash
"$ESTADO/verificar.sh" rojo php -d memory_limit=1G ./vendor/bin/pest tests/Feature/TopeDeRecuperacionPorCuentaTest.php
```
Salida esperada: `Tests:    8 failed` (errores del tipo `Class "App\Filament\Pages\Auth\SolicitarRecuperacion" not found` o `Call to undefined method …huellaDeCuenta`), y `=== fin rojo: salida 1 ===`.

**Commit (solo este archivo):**
```bash
git add -- tests/Feature/TopeDeRecuperacionPorCuentaTest.php
git commit --only -- tests/Feature/TopeDeRecuperacionPorCuentaTest.php \
  -m "test(ferias): la solicitud de recuperación se topa por cuenta y responde igual aunque no envíe"
```
El hook `pre-commit` corre Pint sobre el archivo (puede reformatearlo y re-agregarlo; está previsto) y PHPStan no lo analiza (`phpstan.neon` solo mira `app` y `tools`). Sin `--no-verify`, sin ninguna línea de coautoría.

**Criterios de aceptación:** el archivo existe con los 8 `it(...)` anteriores; el commit figura en `git log -1 --stat` con ese único archivo; `verificacion.txt` tiene el bloque `=== rojo` con `8 failed`.

---

## Tarea 3: Extraer la huella de cuenta en `Ingresar`

**Archivo a modificar:** `app/Filament/Pages/Auth/Ingresar.php`

Reemplazar el bloque de las líneas 255-294 (docblock + método `llaveDeCuenta`) por EXACTAMENTE esto (los `use` existentes ya cubren `HuellaDeCuenta`, `Filament`, `SessionGuard`, `Model`, `LogicException`; no añadir ninguno):

```php
    /**
     * La llave del tope por cuenta.
     *
     * Sin la IP a propósito: es lo que hace que el cupo sea de verdad por
     * cuenta y no por (cuenta, dirección). La huella sale de
     * `huellaDeCuenta()`, compartida con la recuperación de contraseña; sin
     * correo utilizable se usa una llave fija, con el mismo formato.
     */
    public static function llaveDeCuenta(mixed $correo): string
    {
        return 'acceso-panel:cuenta:'.(static::huellaDeCuenta($correo) ?? 'sin-correo');
    }

    /**
     * La huella seudonimizada de la CUENTA detrás de un correo, o null si no
     * hay correo que firmar.
     *
     * Es el pedazo que comparten todos los topes por cuenta del panel: este
     * formulario («acceso-panel:cuenta:») y la solicitud de recuperación de
     * contraseña («recuperacion:», SolicitarRecuperacion). Cada uno pone su
     * prefijo; la huella es una sola, o la misma cuenta tendría cupos
     * distintos según la puerta.
     *
     * Se firma el correo de la CUENTA que encuentra el proveedor, no el texto
     * recibido: la collation de «users.email» iguala variantes con caracteres
     * ignorables (CGJ, selectores de variación) y mayúsculas que
     * `normalizar()` no unifica, y cada una estrenaba su propio cupo contra la
     * misma cuenta. La búsqueda usa el mismo proveedor que autentica y que usa
     * el broker de contraseñas (`users`). Sin cuenta, se firma el texto
     * recibido. En la caché no queda un hash recuperable por diccionario.
     */
    public static function huellaDeCuenta(mixed $correo): ?string
    {
        // Lo que llega del formulario es del cliente: un array no se convierte a «Array».
        if (! HuellaDeCuenta::utilizable($correo)) {
            return null;
        }

        $guardia = Filament::auth();

        // El login de Filament ya exige un SessionGuard («attemptWhen»): con
        // otro, mejor fallar que contar por el texto recibido sin avisar.
        if (! $guardia instanceof SessionGuard) {
            throw new LogicException('El panel necesita un SessionGuard para limitar los intentos por cuenta.');
        }

        $usuario = $guardia->getProvider()->retrieveByCredentials(['email' => $correo]);

        if ($usuario instanceof Model) {
            $correo = (string) $usuario->getAttribute('email');
        }

        return HuellaDeCuenta::de($correo);
    }
```

Contrato: `llaveDeCuenta()` devuelve exactamente lo mismo que antes para toda entrada (vectores fijos de `HuellaDeCuentaTest` y `LlaveDeCuentaCanonicaTest` intactos). `huellaDeCuenta()` devuelve `null` solo cuando `HuellaDeCuenta::utilizable()` es falso.

**Verificación:**
```bash
"$ESTADO/verificar.sh" tarea3 php -d memory_limit=1G ./vendor/bin/pest tests/Feature/HuellaDeCuentaTest.php
"$ESTADO/verificar.sh" tarea3b php -d memory_limit=1G ./vendor/bin/pest tests/Feature/LlaveDeCuentaCanonicaTest.php
./vendor/bin/phpstan analyse --memory-limit=1G --no-progress 2>&1 | tee -a "$VERIF"
```
Salida esperada: ambas corridas sin `failed`; PHPStan imprime `[OK] No errors`.

**Criterios de aceptación:** `grep -n "huellaDeCuenta" app/Filament/Pages/Auth/Ingresar.php` muestra la definición y su uso en `llaveDeCuenta`; `grep -c "sin-correo" app/Filament/Pages/Auth/Ingresar.php` da `1`.

---

## Tarea 4: Configuración del tope

**Archivo a modificar:** `config/seguridad.php`

1. En el comentario de `limitar_intentos` (línea 18-22), tras «no hay casillas ajenas que cuidar,» no cambiar nada. En cambio, insertar inmediatamente después de la línea 142 (`'intentos_por_origen' => …,`) este bloque, sin `env()`:

```php
    /*
    |--------------------------------------------------------------------------
    | Cuántas veces se puede pedir el enlace de recuperación de contraseña
    |--------------------------------------------------------------------------
    |
    | Por CUENTA y por hora, en la única puerta de recuperación (la del panel,
    | App\Filament\Pages\Auth\SolicitarRecuperacion). El freno de Filament es por
    | dirección de origen (dos por minuto) y el broker de Laravel solo espacia
    | sesenta segundos por cuenta: desde varias direcciones se podía usar la
    | casilla de una cuenta como buzón de hasta sesenta correos por hora.
    |
    | Tres por hora alcanzan para quien no encuentra el correo y vuelve a pedirlo;
    | más que eso es alguien usando la casilla ajena. Frenado, el panel responde
    | EXACTAMENTE igual que si hubiera enviado: ni el tope, ni una cuenta
    | inexistente, ni el freno del broker dicen desde afuera si la cuenta existe.
    |
    | Sigue a «limitar_intentos»: apagado en local y en la batería de pruebas.
    | Sin variable de entorno a propósito: son dos números de política, no de
    | despliegue.
    |
    */

    'recuperaciones_por_cuenta' => 3,

    'ventana_de_recuperacion_en_minutos' => 60,
```

**Verificación:**
```bash
php -r 'require "vendor/autoload.php"; $c = require "config/seguridad.php"; var_dump($c["recuperaciones_por_cuenta"], $c["ventana_de_recuperacion_en_minutos"]);' 2>&1 | tee -a "$VERIF"
"$ESTADO/verificar.sh" tarea4 php -d memory_limit=1G ./vendor/bin/pest tests/Feature/EnvExampleCompletoTest.php
```
Salida esperada: `int(3)` e `int(60)`; `EnvExampleCompletoTest` sin `failed` (no se añadió ninguna `env()`).

**Criterios de aceptación:** `grep -c "env(" config/seguridad.php` da el mismo número que antes del cambio (contarlo antes con `git show HEAD:config/seguridad.php | grep -c "env("`).

---

## Tarea 5: Página `SolicitarRecuperacion` y cableado del panel

**Archivo a crear:** `app/Filament/Pages/Auth/SolicitarRecuperacion.php`

Firma real confirmada en vendor: `HasAuth::passwordReset(string | Closure | array | null $requestAction = RequestPasswordReset::class, string | Closure | array | null $resetAction = ResetPassword::class): static` (`vendor/filament/filament/src/Panel/Concerns/HasAuth.php:223`). Métodos del padre que se reutilizan, con visibilidad confirmada en `RequestPasswordReset.php`: `request(): void` (público, `:56`), `getRateLimitedNotification(TooManyRequestsException): ?Notification` (protegido, `:106`), `getFailureNotification(string $status): ?Notification` (protegido, `:126`), `getSentNotification(string $status): ?Notification` (protegido, `:133`); y del trait `WithRateLimiting::rateLimit($maxAttempts, $decaySeconds = 60, $method = null, $component = null)` (`:41`).

Contenido COMPLETO:

```php
<?php

namespace App\Filament\Pages\Auth;

use DanHarrin\LivewireRateLimiting\Exceptions\TooManyRequestsException;
use Filament\Auth\Pages\PasswordReset\RequestPasswordReset;
use Filament\Notifications\Notification;
use Illuminate\Support\Facades\Password;
use Illuminate\Support\Facades\RateLimiter;

/**
 * La solicitud del enlace de recuperación de contraseña, con tope por cuenta.
 *
 * La página de fábrica frena por dirección de origen (dos por minuto) y el
 * broker de Laravel solo espacia sesenta segundos por cuenta: desde varias
 * direcciones se podía usar la casilla de una cuenta como buzón de hasta
 * sesenta correos por hora. Acá se cuenta además por CUENTA —tres por hora,
 * config/seguridad.php— sobre la huella del correo guardado, la misma que usa
 * el tope de ingreso («Ingresar::huellaDeCuenta»), con prefijo propio. En la
 * caché no queda ningún correo en claro.
 *
 * Y se cierra la fuga que había de fábrica: ante una cuenta inexistente o el
 * freno del broker, el panel contestaba en rojo «No encontramos ningún
 * usuario…» o «Por favor espere…», con lo que cualquiera podía comprobar qué
 * cuentas existen. Ahora toda solicitud —aceptada, frenada por cuenta, sin
 * cuenta o espaciada por el broker— responde EXACTAMENTE igual: el mismo aviso
 * verde y el formulario limpio. El freno por dirección sigue como estaba.
 */
class SolicitarRecuperacion extends RequestPasswordReset
{
    /** Prefijo propio: el contador no se mezcla con el de intentos de ingreso. */
    public const PREFIJO = 'recuperacion:';

    public function request(): void
    {
        // Se valida antes que nada, igual que hace el padre: un correo con
        // formato inválido no gasta cupo ni llega al broker.
        $datos = $this->form->getState();

        $llave = $this->limitarPorCuenta() ? static::llaveDeCuenta($datos['email'] ?? null) : null;

        // «hit» atómico ANTES de decidir, como el tope por minuto del segundo
        // factor: comprobar y contar después dejaría pasar peticiones en
        // paralelo que leyeron el mismo contador.
        if ($llave !== null && RateLimiter::hit($llave, $this->ventanaEnSegundos()) > $this->tope()) {
            // El freno por origen sigue contando también acá: el padre, que es
            // quien lo lleva, no va a correr en esta rama.
            try {
                $this->rateLimit(2, 60, 'request');
            } catch (TooManyRequestsException $excepcion) {
                $this->getRateLimitedNotification($excepcion)?->send();

                return;
            }

            $this->responderComoAceptada();

            return;
        }

        parent::request();
    }

    /**
     * Cualquier estado que no sea «enviado» (cuenta inexistente, freno de 60 s
     * del broker) responde como si se hubiera enviado. El padre, en ese
     * camino, no limpia el formulario; se limpia acá para que la respuesta sea
     * la misma también en el estado del componente.
     */
    protected function getFailureNotification(string $status): ?Notification
    {
        $this->form->fill();

        return $this->getSentNotification(Password::RESET_LINK_SENT);
    }

    /**
     * La llave del tope por cuenta: prefijo propio + huella canónica de la
     * cuenta. Null cuando no hay correo que firmar (y entonces no se cuenta:
     * el broker responde solo, y la respuesta es la misma neutra).
     */
    public static function llaveDeCuenta(mixed $correo): ?string
    {
        $huella = Ingresar::huellaDeCuenta($correo);

        return $huella === null ? null : self::PREFIJO.$huella;
    }

    /** Lo mismo que hace el padre al terminar bien. */
    private function responderComoAceptada(): void
    {
        $this->getSentNotification(Password::RESET_LINK_SENT)?->send();
        $this->form->fill();
    }

    /** Sigue al interruptor general: apagado en local y en la batería de pruebas. */
    private function limitarPorCuenta(): bool
    {
        return (bool) config('seguridad.limitar_intentos', true);
    }

    private function tope(): int
    {
        return (int) config('seguridad.recuperaciones_por_cuenta', 3);
    }

    private function ventanaEnSegundos(): int
    {
        return (int) config('seguridad.ventana_de_recuperacion_en_minutos', 60) * 60;
    }
}
```

Reglas que el implementador NO debe «mejorar»: no copiar el cuerpo de `request()` del vendor (el callback con `canAccessPanel`, la notificación por contenedor y el evento se heredan llamando a `parent::request()`); no llamar `tooManyAttempts()` + `hit()` por separado; no tocar `getEmailFormComponent()`; no cambiar el `2` del freno por IP.

**Archivo a modificar:** `app/Providers/Filament/AdminPanelProvider.php`

1. Añadir el `use App\Filament\Pages\Auth\SolicitarRecuperacion;` justo después de la línea 6 (`use App\Filament\Pages\Auth\Ingresar;`).
2. Reemplazar las líneas 53-69 (el comentario completo y `->passwordReset()`) por:

```php
            // La recuperación de contraseña vive acá desde que se quitó la del
            // andamio (routes/web.php cuenta por qué). NO es opcional: sin
            // encenderla no queda NINGUNA forma de recuperar una contraseña, y el
            // enlace «¿Olvidaste tu contraseña?» que AppServiceProvider dibuja
            // debajo del formulario se cae con «Route not defined».
            //
            // La pantalla de SOLICITUD es propia (SolicitarRecuperacion): tope de
            // tres por hora por cuenta y respuesta idéntica se envíe o no, para
            // no delatar qué cuentas existen. La de restablecimiento sigue siendo
            // la de Filament: solo valida `Password::defaults()`, que este
            // proyecto configura en AppServiceProvider. Si un sistema añade una
            // regla del municipio, va en una subclase de ResetPassword pasada
            // como `resetAction:`, como en web-graneros.
            //
            // El correo que sale NO es el de fábrica de Filament: AppServiceProvider
            // lo reemplaza en el contenedor por el institucional.
            ->passwordReset(requestAction: SolicitarRecuperacion::class)
```

**Verificación:**
```bash
./vendor/bin/pint --test app/Filament/Pages/Auth/SolicitarRecuperacion.php app/Filament/Pages/Auth/Ingresar.php \
  app/Providers/Filament/AdminPanelProvider.php config/seguridad.php tests/Feature/TopeDeRecuperacionPorCuentaTest.php 2>&1 | tee -a "$VERIF"
./vendor/bin/phpstan analyse --memory-limit=1G --no-progress 2>&1 | tee -a "$VERIF"
"$ESTADO/verificar.sh" verde php -d memory_limit=1G ./vendor/bin/pest tests/Feature/TopeDeRecuperacionPorCuentaTest.php
```
Salida esperada: Pint termina con una línea `PASS` y `5 files`, sin `FAIL`; PHPStan `[OK] No errors`; Pest `Tests:    8 passed` y `=== fin verde: salida 0 ===`. Si Pint marca algo, correr `./vendor/bin/pint <esos archivos>` (sin `--test`) y repetir.

**Criterios de aceptación:** los 8 tests en verde con el interruptor encendido desde el propio test; `grep -n "passwordReset(" app/Providers/Filament/AdminPanelProvider.php` muestra `requestAction: SolicitarRecuperacion::class`; `grep -c "getFailureNotification" app/Filament/Pages/Auth/SolicitarRecuperacion.php` da `1`.

---

## Tarea 6: Nota de CHANGELOG, verificación completa y commit

**Archivo a modificar:** `CHANGELOG.md`. Insertar como PRIMER punto de la lista bajo `### Seguridad` (es decir, entre la línea 18 `### Seguridad` y la línea 19 que empieza con `- **Errores de base de datos…`), una línea en blanco no hace falta:

```markdown
- **Tope por cuenta en la solicitud de recuperación de contraseña** (`App\Filament\Pages\Auth\SolicitarRecuperacion`,
  `AdminPanelProvider`, `config/seguridad.php`). El freno era por dirección (dos por minuto) y el broker de Laravel solo
  espacia 60 s por cuenta: desde varias direcciones se podía usar la casilla de una cuenta como buzón de hasta 60 correos
  por hora. Ahora, tres solicitudes por hora por cuenta, contadas sobre la huella seudonimizada del correo guardado (la
  misma del tope de ingreso, `Ingresar::huellaDeCuenta`, con prefijo `recuperacion:`; ningún correo en claro en la caché).
  Frenada, con cuenta inexistente o dentro de los 60 s del broker, la respuesta es la misma que la de una solicitud
  aceptada: antes el panel decía «No encontramos ningún usuario…» y delataba qué cuentas existen. Sigue el interruptor
  `SEGURIDAD_LIMITAR_INTENTOS`. Candado: `tests/Feature/TopeDeRecuperacionPorCuentaTest.php`.
```

**Verificación completa** (cada archivo en su propia corrida, todas anexadas a `verificacion.txt`):
```bash
for t in tests/Feature/TopeDeRecuperacionPorCuentaTest.php tests/Feature/CorreoRestablecerContrasenaTest.php \
         tests/Feature/LlaveDeCuentaCanonicaTest.php tests/Feature/HuellaDeCuentaTest.php \
         tests/Feature/LimiteDeIntentosDelPanelTest.php tests/Feature/UnaSolaPuertaDeAccesoTest.php \
         tests/Feature/ArquitecturaDelPanelTest.php tests/Feature/ConvencionPermisosPanelTest.php \
         tests/Feature/EnvExampleCompletoTest.php tests/Feature/ConfiguracionPresenteTest.php tests/Unit/ConfigEnvVaciaTest.php; do
  "$ESTADO/verificar.sh" "final $t" php -d memory_limit=1G ./vendor/bin/pest "$t"
done
./vendor/bin/pint --test 2>&1 | tee -a "$VERIF"
./vendor/bin/phpstan analyse --memory-limit=1G --no-progress 2>&1 | tee -a "$VERIF"
grep -E "Tests:.*(failed|error)|FAIL|\[ERROR\]" "$VERIF" | grep -v "=== rojo" || echo "SIN FALLOS FUERA DEL BLOQUE ROJO" | tee -a "$VERIF"
```
Salida esperada: once bloques `=== final … salida 0 ===`, cada uno con `Tests: N passed`; Pint `PASS`; PHPStan `[OK] No errors`; la última línea `SIN FALLOS FUERA DEL BLOQUE ROJO`.

**Commit (solo estas rutas):**
```bash
git status --short   # deben aparecer solo las 5 rutas de abajo (y .worktrees/ sin tocar)
git add -- app/Filament/Pages/Auth/SolicitarRecuperacion.php
git commit --only -- app/Filament/Pages/Auth/SolicitarRecuperacion.php app/Filament/Pages/Auth/Ingresar.php \
  app/Providers/Filament/AdminPanelProvider.php config/seguridad.php CHANGELOG.md \
  -m "fix(ferias): tres solicitudes de recuperación por hora y por cuenta, con la misma respuesta se envíe o no"
```
El hook `pre-commit` corre gitleaks (si está), Pint y PHPStan sobre los `.php` de `app/`. Si imprime «el contenedor «app» no está levantado y no hay vendor/», es porque no encuentra PHP en el host: usar `PHPSTAN_HOOK_OMITIR=1` SOLO si el PHPStan de la verificación completa ya dio `[OK] No errors`, y anotarlo con `echo "commit con PHPSTAN_HOOK_OMITIR=1: PHPStan ya verificado arriba" | tee -a "$VERIF"`. Nunca `--no-verify`. Mensajes en español, sin «Co-Authored-By» ni referencias a IA (`.githooks/commit-msg` los rechaza).

**Criterios de aceptación:** `git log --oneline -2` muestra los dos commits (test y fix) encima de `a21dcf4`; `git status --short` solo lista `?? .worktrees/`; `git diff HEAD~2 --stat` lista exactamente 6 archivos: el test, la página nueva, `Ingresar.php`, `AdminPanelProvider.php`, `config/seguridad.php`, `CHANGELOG.md`.

---

## Fuera de alcance

- La pantalla de restablecimiento (`ResetPassword`, ruta `filament.admin.auth.password-reset.reset`) y cualquier `password.update`.
- Migraciones, `database/`, la tabla `password_reset_tokens` y el `throttle` de 60 s del broker (`config/auth.php` no se crea).
- `.githooks/`, symlinks versionados (`public/docs/manual`), `.env.example`, `lang/`, `phpunit.xml`, `phpstan.neon`, `vendor/`, `e2e/`, `docs/`.
- El valor del freno por IP de Filament (`rateLimit(2)`) y el contrato de `Ingresar::llaveDeCuenta()` (prefijo, vector fijo `sin-correo`).
- Igualar el tiempo de respuesta de la rama frenada con el `Timebox` del broker.
- `AppServiceProvider` (el bind de la notificación institucional sigue cubriendo la subclase, porque hereda el callback del padre).
- Publicar: ningún `git push`, PR ni merge; no tocar `main` ni `develop`; no borrar `.worktrees/`.

PLAN_LISTO
