# Plan

Cortar la conexión en vivo al revocar: que revocar el acceso de terreno de una cuenta o de un teléfono, y desvincular a un funcionario, cierren también el WebSocket de Reverb ya suscrito (corte del lado servidor, que hoy no alcanza a los canales privados) y avisen `sesion.revocada` a la app de terreno para que cierre sesión y socket.

## Diagnóstico

**El hallazgo.** Revocar borra el token de Sanctum, pero la autorización de un canal sólo ocurre al suscribirse: el WebSocket ya suscrito sigue recibiendo los eventos de `turno.{id}`, `terreno.usuario.{id}` y `terreno.flota` hasta que se desconecte solo.

**Por qué el corte que ya existe no lo cubre (comprobado en el vendor instalado, no supuesto).**

- `app/Support/CorteDeConexionesEnVivo.php:42-52` llama `terminateUserConnections()` (API de Pusher). En Reverb **1.12.0**, `vendor/laravel/reverb/src/Protocols/Pusher/Http/Controllers/UsersTerminateController.php:29-35` cierra sólo las conexiones cuyo `data('user_id')` coincide. Ese dato lo guarda `Channel::subscribe()` (`…/Channels/Channel.php:67-70`) a partir del `channel_data` del mensaje de suscripción, y hoy sólo lo traen las suscripciones a canales de PRESENCIA (`sala`). Reverb 1.12.0 no implementa `pusher:signin` (`…/EventHandler.php:34-48` sólo atiende `subscribe`, `unsubscribe`, `ping`, `pong`). El propio docblock lo admite (`CorteDeConexionesEnVivo.php:15-33`) y `bootstrap/app.php:152-160` lo documenta como límite.
- La app de terreno sólo usa canales privados (`routes/channels.php:85`, `:118`, `:140`): sus sockets nunca llevan `user_id`, así que ningún corte de servidor los alcanza hoy. Tampoco a una pestaña suscrita sólo a `central`.
- **Sí hay forma de identificarlos sin tocar el cliente**: `InteractsWithPrivateChannels::verify()` (`…/Channels/Concerns/InteractsWithPrivateChannels.php:24-43`) acepta una firma que cubre `socket:canal:channel_data`, `EventHandler::subscribe()` (`:39-44`) pasa el `channel_data` a cualquier tipo de canal, y pusher-js (8.6.0, `node_modules/pusher-js/src/core/channels/channel.ts:136-140`) reenvía tal cual el `channel_data` que devuelva `/broadcasting/auth`, también en canales privados. Hoy `PusherBroadcaster::validAuthenticationResponse()` (`vendor/laravel/framework/src/Illuminate/Broadcasting/Broadcasters/PusherBroadcaster.php:108-117`) firma los privados SIN datos; `Pusher::authorizeChannel()` (`vendor/pusher/pusher-php-server/src/Pusher.php:895-911`) ya admite el tercer argumento. Validado en prototipo contra el Reverb instalado, en proceso: firma con `{"user_id":"N"}` aceptada por `PrivateChannel::subscribe()` y conexión encontrada por el criterio de `UsersTerminateController`. Sirve también para los APK ya instalados (su `authorizer` de `resources/app-terreno/tiempo-real.js:115-134` pasa la respuesta entera a pusher-js).

**Qué caminos revocan y qué hacen hoy con el socket.**

- «Revocar acceso de terreno» sin quitar el rol (`app/Filament/Resources/UserResource.php:651`, rama `revocar_tokens`): llama `terreno:revocar-tokens` y nada más. Ni corte ni aviso.
- «Revocar acceso de terreno» quitando el rol y la edición de roles: `CorteDeAccesoPorCambioDeRoles` sella el corte de sesiones; `User::updated` (`app/Models/User.php:87-118`) pide `CorteDeConexionesEnVivo::cortar()` tras el commit… que no alcanza a los sockets del teléfono.
- «Desvincular funcionario» (`app/Support/Acceso/DesvinculacionDeFuncionario.php:176`): igual, sella y pide un corte que no alcanza.
- `terreno:revocar-tokens` por consola (`app/Console/Commands/RevocarTokensDeTerreno.php`, borrado y segunda pasada en torno a la línea 235): sólo borra.
- Revocación por teléfono: no existe en esta rama. La rama `feature/claude-telefono-vinculado-20261118` (worktree `/tmp/ai-worktrees/seguridad-telefono-vinculado`, commit `0f0ec251`) la define en `app/Support/Terreno/TelefonosDeTerreno.php`: `revocarConDetalle()` (línea 247; borra con `PersonalAccessToken::query()->whereIn('dispositivo_de_terreno_id', $ids)->delete()` en la 259) y `revocarSesionesAnteriores()` (línea 308). Borra directo, sin pasar por el comando: necesita un punto de enganche explícito.

**La app de terreno.**

- No escucha ningún aviso de revocación: `escucharPatrullero()` (`resources/app-terreno/tiempo-real.js`, cuatro eventos) y el contrato `app/Events/Terreno/AvisoDeTerreno.php:20-35` no lo tienen.
- Un 401 en cualquier llamada ya corre `salir()` entero (`resources/app-terreno/turno.ts:1365-1369`, `:2427-2436`), que borra cola, token y deja los canales del turno y de la persona. Falta que algo provoque esa llamada cuando la central revoca y la app está quieta.
- **Defecto latente encontrado al leer**: el `authorizer` captura el token UNA vez al conectar (`tiempo-real.js:105`, usado en `:124`) y `conectar()` no rehace el cliente si ya existe (`:101`). No hay ninguna función que cierre el socket. El teléfono rota entre patrulleros: tras `salir()` e ingresar otro, las firmas siguen saliendo con el token del anterior (o con uno ya revocado), y el tiempo real del nuevo queda muerto hasta reiniciar la app. Reproducido con el test de la tarea 3 («firma con el token del momento de la firma»), que hoy falla.

**Qué falta**: (1) que la firma de los canales privados identifique la cuenta; (2) que TODA revocación pida el corte, una sola vez y tras el commit, y avise `sesion.revocada`; (3) que la app acate el aviso y no firme con un token viejo; (4) un punto de enganche único para la revocación por teléfono; (5) documentación.

**Es una corrección** de un hallazgo de auditoría, no una función nueva: no lleva interruptor Pennant. No hay migración.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es una subclase del emisor de Laravel que agrega un dato a la firma, y un servicio con una sola entrada (`CorteDeTerrenoEnVivo::deCuentas()`); el aviso reutiliza la jerarquía `AvisoDeTerreno` que ya existe.

## Tarea 1

**La firma de los canales privados lleva el id de la cuenta (para que Reverb pueda cerrar ese socket).**

Archivo nuevo: `app/Support/EmisorConIdentidad.php` (con docblock: por qué existe, qué versión de Reverb se comprobó y que la identidad NO autoriza nada: sólo se agrega a una firma que la regla del canal ya aprobó).

```php
<?php

declare(strict_types=1);

namespace App\Support;

use App\Models\User;
use Illuminate\Broadcasting\Broadcasters\PusherBroadcaster;
use Illuminate\Contracts\Auth\Authenticatable;

class EmisorConIdentidad extends PusherBroadcaster
{
    public function validAuthenticationResponse($request, $result)
    {
        $canal = (string) $request->channel_name;

        if (! str_starts_with($canal, 'private')) {
            return parent::validAuthenticationResponse($request, $result);
        }

        $usuario = $this->retrieveUser($request, $this->normalizeChannelName($canal));

        if (! $usuario instanceof Authenticatable) {
            return parent::validAuthenticationResponse($request, $result);
        }

        $id = $usuario instanceof User
            ? $usuario->getAuthIdentifierForBroadcasting()
            : $usuario->getAuthIdentifier();

        return $this->decodePusherResponse($request, $this->pusher->authorizeChannel(
            $canal,
            (string) $request->socket_id,
            json_encode(['user_id' => (string) $id], JSON_THROW_ON_ERROR),
        ));
    }
}
```

Archivo que cambia: `app/Support/GestorDeEmisionEnVivo.php` (el `BroadcastManager` del sistema, registrado en `AppServiceProvider.php:155`). `createReverbDriver()` del framework delega en `createPusherDriver()` (`BroadcastManager.php:347-361`): se sobreescribe ése.

```php
    /**
     * @param  array<string, mixed>  $config
     */
    protected function createPusherDriver(array $config)
    {
        return new EmisorConIdentidad($this->pusher($config), $config['jsonp'] ?? false);
    }
```

Reglas:

- El canal de presencia no cambia (sigue por el camino del padre: `user_id` + `user_info` con `id`, `nombre`, `rol`).
- El dato que viaja es el id de la PROPIA cuenta, de vuelta a ella misma: no es un dato nuevo de nadie.
- Los dobles de test que registran su propio `PusherBroadcaster` con `Broadcast::extend()` (`conReverbDoble()` en `CodigoDeRescateTest.php:134`) no pasan por acá y no cambian.

Test de aceptación, completo: `tests/Feature/EnVivo/FirmaConIdentidadDelCanalPrivadoTest.php`. El último caso arma en memoria los mismos gestores que `reverb:start` (`vendor/laravel/reverb/src/Servers/Reverb/Factory.php:72-81`): es el candado de que una actualización de Reverb no rompa el corte en silencio.

```php
<?php

declare(strict_types=1);

use App\Support\EmisorConIdentidad;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Broadcast;
use Laravel\Reverb\Application;
use Laravel\Reverb\Contracts\ApplicationProvider;
use Laravel\Reverb\Contracts\Connection;
use Laravel\Reverb\Contracts\WebSocketConnection;
use Laravel\Reverb\Protocols\Pusher\Contracts\ChannelConnectionManager;
use Laravel\Reverb\Protocols\Pusher\Contracts\ChannelManager;
use Laravel\Reverb\Protocols\Pusher\Managers\ArrayChannelConnectionManager;
use Laravel\Reverb\Protocols\Pusher\Managers\ArrayChannelManager;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Ratchet\RFC6455\Messaging\Frame;

uses(RefreshDatabase::class);

/*
 * Reverb sólo puede cerrar por cuenta los sockets que llevan `user_id`
 * (`UsersTerminateController`), y hasta acá sólo lo llevaban los de un canal
 * de presencia. La firma de un canal PRIVADO lleva ahora `channel_data` con el
 * id de la cuenta: pusher-js lo reenvía tal cual al suscribirse y Reverb lo
 * guarda en la conexión, sin cambiar nada en el cliente.
 */
beforeEach(function () {
    canalesQueDecidenDeVerdad();

    $this->seed(RolesSeeder::class);
});

function conexionDeReverbDePrueba(string $socket, Application $aplicacion): Connection
{
    $cruda = new class($socket) implements WebSocketConnection
    {
        public function __construct(private string $socket) {}

        public function id(): int|string
        {
            return $this->socket;
        }

        public function send(mixed $message): void {}

        public function close(mixed $message = null): void {}
    };

    return new class($cruda, $aplicacion, null) extends Connection
    {
        public bool $terminada = false;

        public function identifier(): string
        {
            return (string) $this->connection->id();
        }

        public function id(): string
        {
            return (string) $this->connection->id();
        }

        public function send(string $message): void {}

        public function control(string $type = Frame::OP_PING): void {}

        public function terminate(): void
        {
            $this->terminada = true;
        }
    };
}

it('el emisor de Reverb del sistema es el que firma con identidad', function () {
    expect(Broadcast::connection())->toBeInstanceOf(EmisorConIdentidad::class);
});

it('la firma del canal privado del teléfono lleva el id de la cuenta, cubierto por la firma', function () {
    $patrullero = usuarioConRol(Roles::PATRULLERO);
    $credencial = $patrullero->createToken('telefono', ['terreno'])->plainTextToken;
    $canal = "private-terreno.usuario.{$patrullero->id}";

    $respuesta = test()->withHeader('Authorization', "Bearer {$credencial}")
        ->postJson('/broadcasting/auth', ['channel_name' => $canal, 'socket_id' => '1234.5678'])
        ->assertOk();

    $datos = json_encode(['user_id' => (string) $patrullero->id]);
    $clave = (string) config('broadcasting.connections.reverb.key');
    $secreto = (string) config('broadcasting.connections.reverb.secret');

    expect($respuesta->json('channel_data'))->toBe($datos)
        ->and($respuesta->json('auth'))->toBe($clave.':'.hash_hmac('sha256', "1234.5678:{$canal}:{$datos}", $secreto))
        ->and(array_keys($respuesta->json()))->toEqualCanonicalizing(['auth', 'channel_data']);
});

it('la firma de un canal privado de la sesión web también lleva el id de la cuenta', function () {
    $operador = usuarioConRol(Roles::OPERADOR);

    $respuesta = test()->actingAs($operador)
        ->withSession([MarcaDeVerificacion::CLAVE => (string) $operador->getKey()])
        ->postJson('/broadcasting/auth', ['channel_name' => 'private-central', 'socket_id' => '1234.5678'])
        ->assertOk();

    expect($respuesta->json('channel_data'))->toBe(json_encode(['user_id' => (string) $operador->id]));
});

it('el canal de presencia sigue firmando con nombre y rol, sin correo', function () {
    $operador = usuarioConRol(Roles::OPERADOR);

    $respuesta = test()->actingAs($operador)
        ->withSession([MarcaDeVerificacion::CLAVE => (string) $operador->getKey()])
        ->postJson('/broadcasting/auth', ['channel_name' => 'presence-sala', 'socket_id' => '1234.5678'])
        ->assertOk();

    $datos = json_decode((string) $respuesta->json('channel_data'), true);

    expect((string) $datos['user_id'])->toBe((string) $operador->id)
        ->and(array_keys($datos['user_info']))->toEqualCanonicalizing(['id', 'nombre', 'rol']);
});

it('una firma rechazada sigue rechazada: la identidad no abre ningún canal', function () {
    $patrullero = usuarioConRol(Roles::PATRULLERO);
    $otro = usuarioConRol(Roles::PATRULLERO);
    $credencial = $otro->createToken('telefono', ['terreno'])->plainTextToken;

    test()->withHeader('Authorization', "Bearer {$credencial}")
        ->postJson('/broadcasting/auth', ['channel_name' => "private-terreno.usuario.{$patrullero->id}", 'socket_id' => '1234.5678'])
        ->assertForbidden();
});

it('el Reverb instalado acepta esa firma y deja el socket identificado por cuenta', function () {
    $patrullero = usuarioConRol(Roles::PATRULLERO);
    $credencial = $patrullero->createToken('telefono', ['terreno'])->plainTextToken;
    $canal = "private-terreno.usuario.{$patrullero->id}";

    $firma = test()->withHeader('Authorization', "Bearer {$credencial}")
        ->postJson('/broadcasting/auth', ['channel_name' => $canal, 'socket_id' => '1234.5678'])
        ->assertOk();

    // Los mismos gestores en memoria que arma `reverb:start` (`Factory::makePusherRouter`).
    app()->singletonIf(ChannelManager::class, fn () => new ArrayChannelManager);
    app()->bindIf(ChannelConnectionManager::class, fn () => new ArrayChannelConnectionManager);

    $aplicacion = app(ApplicationProvider::class)->findByKey((string) config('broadcasting.connections.reverb.key'));
    $conexion = conexionDeReverbDePrueba('1234.5678', $aplicacion);
    $canales = app(ChannelManager::class)->for($aplicacion);

    // `PrivateChannel::subscribe()` verifica la firma (lanza `ConnectionUnauthorized` si no calza).
    $canales->findOrCreate($canal)->subscribe($conexion, $firma->json('auth'), $firma->json('channel_data'));

    // El mismo criterio de `UsersTerminateController`: `data('user_id')` de cada conexión.
    $deLaCuenta = collect($canales->connections())
        ->filter(fn ($suscrita): bool => (string) $suscrita->data('user_id') === (string) $patrullero->id);

    expect($deLaCuenta)->toHaveCount(1);

    $deLaCuenta->each(fn ($suscrita) => $suscrita->disconnect());

    expect($conexion->terminada)->toBeTrue();
});
```

Helpers comprobados: `canalesQueDecidenDeVerdad()` (`tests/Pest.php:167`), `usuarioConRol()` (`tests/Pest.php:105`). `seg-test.sh` ya exporta `REVERB_APP_ID/KEY/SECRET` de prueba.

Verificación:

```
bash "$S/verificar.sh" corte-en-vivo 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EnVivo/FirmaConIdentidadDelCanalPrivadoTest.php'
bash "$S/verificar.sh" corte-en-vivo 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EnVivo/FirmaConIdentidadDelCanalPrivadoTest.php tests/Feature/BroadcastingAuthConTokenComodinTest.php tests/Feature/CanalDeTerrenoPorUsuarioTest.php tests/Feature/CanalDeAudioDeLaCentralTest.php tests/Feature/Consola/CanalDelMuroTest.php tests/Feature/Consola/TiempoRealDeLaSalaTest.php tests/Feature/GateMfaBroadcastingTest.php tests/Feature/LimiteAutenticacionCanalesTest.php tests/Feature/TiempoRealAppTest.php tests/Feature/TerrenoConCuentaRescatadaAutorizaSuCanalTest.php tests/Feature/PruebaDeCargaReverbTest.php tests/Feature/AvisoEnVivoConBroadcasterCaidoTest.php'
bash "$S/verificar.sh" corte-en-vivo 1 './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" corte-en-vivo 1 './vendor/bin/pint --test'
```

Commit: `fix(en-vivo): la firma de los canales privados identifica la cuenta para que Reverb pueda cerrar su socket`

## Tarea 2

**Toda revocación de terreno avisa `sesion.revocada` y pide el corte de sockets, una sola vez y después de confirmar.**

Archivos nuevos:

- `app/Events/Terreno/SesionRevocada.php`
- `app/Support/Terreno/CorteDeTerrenoEnVivo.php` (el punto de enganche único)
- `tests/Feature/EnVivo/CorteAlRevocarTerrenoTest.php`

Archivos que cambian:

1. `app/Support/CorteDeConexionesEnVivo.php`: nuevo `alConfirmar()` (pide el corte para después del commit y no lo repite para la misma cuenta mientras esté pendiente); `cortar(User)` se conserva y delega. Actualizar el docblock de la clase: con la tarea 1, Reverb cierra también los sockets de canales privados.

```diff
--- a/app/Support/CorteDeConexionesEnVivo.php
+++ b/app/Support/CorteDeConexionesEnVivo.php
@@ -7,6 +7,7 @@
 use App\Models\User;
 use Illuminate\Broadcasting\Broadcasters\PusherBroadcaster;
 use Illuminate\Support\Facades\Broadcast;
+use Illuminate\Support\Facades\DB;
 use Illuminate\Support\Facades\Log;
 use Illuminate\Support\Str;
 use Throwable;
@@ -33,6 +34,9 @@
  */
 final class CorteDeConexionesEnVivo
 {
+    /** @var array<string, true> cuentas con un corte pedido y todavía sin confirmar */
+    private array $pedidos = [];
+
     /**
      * API HTTP de Pusher, `POST /apps/{app}/users/{id}/terminate_connections`,
      * que Reverb implementa en `UsersTerminateController`. Va después de la
@@ -41,6 +45,37 @@
      */
     public function cortar(User $usuario): void
     {
+        $this->cortarCuenta((string) $usuario->getAuthIdentifierForBroadcasting());
+    }
+
+    /**
+     * Pide el corte para cuando confirme la transacción en curso (o ya mismo,
+     * si no hay ninguna). Una operación que lo pide más de una vez para la
+     * misma cuenta antes de confirmar obtiene UN solo corte.
+     */
+    public function alConfirmar(User|int|string $cuenta): void
+    {
+        $id = $cuenta instanceof User ? (string) $cuenta->getAuthIdentifierForBroadcasting() : (string) $cuenta;
+
+        if (isset($this->pedidos[$id])) {
+            return;
+        }
+
+        $this->pedidos[$id] = true;
+
+        DB::afterRollBack(function () use ($id): void {
+            unset($this->pedidos[$id]);
+        });
+
+        DB::afterCommit(function () use ($id): void {
+            unset($this->pedidos[$id]);
+
+            $this->cortarCuenta($id);
+        });
+    }
+
+    private function cortarCuenta(string $id): void
+    {
         try {
             $emisor = Broadcast::connection();
 
@@ -48,7 +83,7 @@
                 return;
             }
 
-            $emisor->getPusher()->terminateUserConnections((string) $usuario->getAuthIdentifierForBroadcasting());
+            $emisor->getPusher()->terminateUserConnections($id);
         } catch (Throwable $error) {
             Log::warning('Rescate del segundo factor: no se pudieron cortar los WebSockets de la cuenta', [
                 'excepcion' => $error::class,
```

2. `app/Providers/AppServiceProvider.php`, en `register()` junto al `extend(BroadcastManager::class, …)` (línea 155): `$this->app->scoped(CorteDeConexionesEnVivo::class);` (con `use`). `scoped` y no `singleton`: la lista de pedidos pendientes es estado por petición y Octane la suelta entre peticiones.

3. `app/Models/User.php`: el segundo `static::updated` (líneas 87-118) deja de llevar su marca por instancia y delega en `alConfirmar()`; se borra la propiedad `$corteDeSocketsPedido` (línea 40) JUNTO CON su docblock (líneas 36-39): el diff de abajo, tomado del prototipo, lo deja huérfano; bórralo también. La condición de cuándo cortar no cambia.

```diff
--- a/app/Models/User.php
+++ b/app/Models/User.php
@@ -37,7 +37,6 @@
      * ¿Ya quedó pedido, en la transacción en curso, el corte de los WebSockets
      * de esta cuenta? No es un atributo: no se guarda ni se serializa a la base.
      */
-    private bool $corteDeSocketsPedido = false;
 
     /**
      * Rotar la contraseña revoca TODOS los tokens de Sanctum del usuario.
@@ -96,25 +95,7 @@
                 return;
             }
 
-            // Una operación que guarda la cuenta más de una vez en la misma
-            // transacción (la desvinculación sella el corte y después rota la
-            // contraseña) pide UN solo corte. La marca vive en la instancia y
-            // se suelta al confirmar o al revertir.
-            if ($usuario->corteDeSocketsPedido) {
-                return;
-            }
-
-            $usuario->corteDeSocketsPedido = true;
-
-            DB::afterRollBack(function () use ($usuario): void {
-                $usuario->corteDeSocketsPedido = false;
-            });
-
-            DB::afterCommit(function () use ($usuario): void {
-                $usuario->corteDeSocketsPedido = false;
-
-                app(CorteDeConexionesEnVivo::class)->cortar($usuario);
-            });
+            app(CorteDeConexionesEnVivo::class)->alConfirmar($usuario);
         });
     }
 
```

4. `app/Console/Commands/RevocarTokensDeTerreno.php`: tras la segunda pasada de borrado, avisar y cortar a las cuentas afectadas (el `--seco` y las salidas tempranas no llegan a este punto):

```diff
--- a/app/Console/Commands/RevocarTokensDeTerreno.php
+++ b/app/Console/Commands/RevocarTokensDeTerreno.php
@@ -6,6 +6,7 @@
 
 use App\Models\Turno;
 use App\Models\User;
+use App\Support\Terreno\CorteDeTerrenoEnVivo;
 use App\Support\Terreno\HabilidadDeToken;
 use Illuminate\Console\Command;
 use Illuminate\Support\Facades\Log;
@@ -232,12 +233,14 @@
         // bucle contra una app que reintenta sola no termina nunca. Se barre una
         // segunda vez, se borra lo que apareció y se DICE, que es lo único que
         // convierte la carrera en información para el operador.
-        $aparecidos = $this->barrer($usuario, $dispositivo)['ids'];
+        ['ids' => $aparecidos, 'usuarios' => $usuariosAparecidos] = $this->barrer($usuario, $dispositivo);
 
         if ($aparecidos !== []) {
             $this->borrar($aparecidos);
         }
 
+        app(CorteDeTerrenoEnVivo::class)->deCuentas([...$usuarios, ...$usuariosAparecidos]);
+
         // Trazabilidad de la ACCIÓN, no de las personas: quién la ejecutó, por
         // qué, con qué alcance y a cuántos tocó. Sin correos de patrulleros, sin
         // nombres de dispositivo, sin ids de usuario ni de token.
```

5. `tests/Feature/AvisoEnVivoConBroadcasterCaidoTest.php:207`: sumar `SesionRevocada` a la lista `$eventos` del candado (todo `dispatch` pasa por `AvisoEnVivo::intentar`). `tests/Feature/AvisosDeTerrenoEnVivoTest.php:61`: sumar `SesionRevocada::class` al `->with([...])` de «son en caliente, difieren al commit y no rompen los listeners» (y su `use`), y renombrar «los cuatro avisos» a «los avisos».

Implementación de referencia:

`app/Events/Terreno/SesionRevocada.php` (docblock: dice QUE la central revocó un acceso de la cuenta, no de qué teléfono; la app relee `GET /turno` y sólo el teléfono cuyo token ya no existe recibe el 401 y sale)

```php
<?php

declare(strict_types=1);

namespace App\Events\Terreno;

class SesionRevocada extends AvisoDeTerreno
{
    /**
     * @param  list<int>  $usuarioIds
     */
    public function __construct(public readonly array $usuarioIds) {}

    public function broadcastOn(): array
    {
        return self::canalesDeUsuarios($this->usuarioIds);
    }

    public function broadcastAs(): string
    {
        return 'sesion.revocada';
    }

    protected function objeto(): ?int
    {
        return null;
    }
}
```

`app/Support/Terreno/CorteDeTerrenoEnVivo.php` (docblock: es el ÚNICO punto por el que una revocación de tokens de terreno avisa y corta; quien borre tokens de terreno por otro camino lo llama con los ids de las cuentas, dentro de su transacción)

```php
<?php

declare(strict_types=1);

namespace App\Support\Terreno;

use App\Events\Terreno\SesionRevocada;
use App\Support\AvisoEnVivo;
use App\Support\CorteDeConexionesEnVivo;

final class CorteDeTerrenoEnVivo
{
    public function __construct(private readonly CorteDeConexionesEnVivo $corte) {}

    /**
     * @param  array<int, int|string>  $usuarioIds
     */
    public function deCuentas(array $usuarioIds): void
    {
        $ids = array_values(array_unique(array_map(intval(...), $usuarioIds)));

        if ($ids === []) {
            return;
        }

        AvisoEnVivo::intentar(
            static fn () => SesionRevocada::dispatch($ids),
            'sesión de terreno revocada',
        );

        foreach ($ids as $id) {
            $this->corte->alConfirmar($id);
        }
    }
}
```

Reglas:

- Orden: primero el aviso, después el corte (los dos difieren al commit en ese orden; Reverb atiende sus peticiones HTTP en serie, así que el socket alcanza a recibir el aviso antes de cerrarse).
- El corte cierra TODOS los sockets de la cuenta, no sólo el del teléfono revocado: los demás (otro teléfono con token vigente, o su pestaña de la sala) reconectan solos y vuelven a firmar; el revocado ya no puede.
- Best effort, como hoy: con Reverb caído la revocación se completa y el fallo va al log sin datos de la cuenta (`AvisoEnVivo::registrarFallo`, `CorteDeConexionesEnVivo`).
- El aviso no lleva datos: `tipo`, `id` nulo, `version`, `emitido_en`. Ni dispositivo, ni motivo, ni quién revocó (Ley 21.719).
- «Desvincular funcionario» no necesita código nuevo: ya pasa por `CorteDeAccesoPorCambioDeRoles` → `terreno:revocar-tokens` (aviso + corte) y por el sello (`User::updated` → `alConfirmar`), y con esta tarea sale UN solo corte.
- **Punto de enganche para la revocación por teléfono** (rama `feature/claude-telefono-vinculado-20261118`, no fusionada; este plan no depende de ella): quien fusione segundo agrega, dentro de la transacción de `TelefonosDeTerreno::revocarConDetalle()` y de `revocarSesionesAnteriores()`, una llamada `app(CorteDeTerrenoEnVivo::class)->deCuentas($cuentas)` con los `user_id` de las filas `DispositivoDeTerreno` revocadas (más `$telefono->user_id` en el caso «sin identificar») y con `[$cuenta->id]` respectivamente. Dejarlo escrito en el docblock de `CorteDeTerrenoEnVivo`.

Test de aceptación, completo: `tests/Feature/EnVivo/CorteAlRevocarTerrenoTest.php`

```php
<?php

declare(strict_types=1);

use App\Events\Terreno\SesionRevocada;
use App\Filament\Resources\UserResource;
use App\Support\Acceso\DesvinculacionDeFuncionario;
use App\Support\Roles;
use App\Support\Terreno\CorteDeTerrenoEnVivo;
use Database\Seeders\RolesSeeder;
use Illuminate\Broadcasting\Broadcasters\PusherBroadcaster;
use Illuminate\Broadcasting\PrivateChannel;
use Illuminate\Contracts\Broadcasting\ShouldBroadcastNow;
use Illuminate\Contracts\Broadcasting\ShouldRescue;
use Illuminate\Contracts\Events\ShouldDispatchAfterCommit;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Broadcast;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Event;
use Pusher\Pusher;

uses(RefreshDatabase::class);

/*
 * Revocar el acceso de terreno borraba el token, pero el WebSocket ya suscrito
 * seguía recibiendo. Ahora toda revocación (a) avisa `sesion.revocada` al canal
 * de la persona y (b) le pide a Reverb cerrar los sockets de la cuenta, una
 * sola vez y después de confirmar.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);

    $this->patrullero = usuarioConRol(Roles::PATRULLERO);
    $this->patrullero->createToken('telefono', ['terreno']);

    $this->supervisor = usuarioConRol(Roles::SUPERVISOR);

    Event::fake([SesionRevocada::class]);
});

/** Reverb de mentira que anota a qué cuentas se les pidió cerrar los sockets. */
function reverbQueAnotaLosCortes(): ArrayObject
{
    $cortes = new ArrayObject;

    $pusher = Mockery::mock(Pusher::class);
    $pusher->shouldReceive('terminateUserConnections')
        ->andReturnUsing(function (string $id) use ($cortes): object {
            $cortes->append($id);

            return (object) [];
        });

    Broadcast::extend('reverb-doble-del-corte-de-terreno', fn () => new PusherBroadcaster($pusher));
    config()->set('broadcasting.connections.reverb-doble-del-corte-de-terreno', ['driver' => 'reverb-doble-del-corte-de-terreno']);
    config()->set('broadcasting.default', 'reverb-doble-del-corte-de-terreno');
    Broadcast::forgetDrivers();

    return $cortes;
}

/** @return list<string> */
function canalesDeLaRevocacion(SesionRevocada $evento): array
{
    return array_map(static fn (PrivateChannel $canal): string => $canal->name, $evento->broadcastOn());
}

it('el aviso cumple el contrato de los avisos de terreno y no lleva datos de nadie', function () {
    $this->freezeTime();

    $aviso = new SesionRevocada([7, 9]);

    expect($aviso)->toBeInstanceOf(ShouldBroadcastNow::class)
        ->and($aviso)->toBeInstanceOf(ShouldDispatchAfterCommit::class)
        ->and($aviso)->toBeInstanceOf(ShouldRescue::class)
        ->and($aviso->broadcastAs())->toBe('sesion.revocada')
        ->and($aviso->broadcastWith())->toBe(['tipo' => 'sesion.revocada', 'id' => null, 'version' => 1, 'emitido_en' => now()->toIso8601String()])
        ->and(canalesDeLaRevocacion($aviso))->toBe(['private-terreno.usuario.7', 'private-terreno.usuario.9']);
});

it('el comando de revocación avisa a la cuenta y corta sus sockets una vez', function () {
    $cortes = reverbQueAnotaLosCortes();
    $otro = usuarioConRol(Roles::PATRULLERO);
    $otro->createToken('telefono', ['terreno']);

    $this->artisan("terreno:revocar-tokens --patrullero={$this->patrullero->email} --forzar --motivo=prueba-automatizada")
        ->assertSuccessful();

    Event::assertDispatchedTimes(SesionRevocada::class, 1);
    Event::assertDispatched(SesionRevocada::class, fn (SesionRevocada $e): bool => canalesDeLaRevocacion($e) === ["private-terreno.usuario.{$this->patrullero->id}"]);
    expect($cortes->getArrayCopy())->toBe([(string) $this->patrullero->id]);
});

it('el ensayo en seco no avisa ni corta nada', function () {
    $cortes = reverbQueAnotaLosCortes();

    $this->artisan('terreno:revocar-tokens --seco')->assertSuccessful();

    Event::assertNotDispatched(SesionRevocada::class);
    expect($cortes->getArrayCopy())->toBe([]);
});

it('«Revocar acceso de terreno» sin quitar el rol avisa y corta', function () {
    $cortes = reverbQueAnotaLosCortes();

    $this->actingAs($this->supervisor);

    UserResource::revocarAccesoDeTerreno($this->patrullero, [
        'motivo' => 'telefono perdido en patrullaje',
        'revocar_tokens' => true,
        'quitar_rol' => false,
    ]);

    Event::assertDispatchedTimes(SesionRevocada::class, 1);
    expect($cortes->getArrayCopy())->toBe([(string) $this->patrullero->id])
        ->and($this->patrullero->tokens()->count())->toBe(0);
});

it('«Revocar acceso de terreno» quitando el rol corta una sola vez, no dos', function () {
    $cortes = reverbQueAnotaLosCortes();

    $this->actingAs($this->supervisor);

    UserResource::revocarAccesoDeTerreno($this->patrullero, [
        'motivo' => 'telefono perdido en patrullaje',
        'revocar_tokens' => false,
        'quitar_rol' => true,
    ]);

    Event::assertDispatchedTimes(SesionRevocada::class, 1);
    expect($cortes->getArrayCopy())->toBe([(string) $this->patrullero->id]);
});

it('desvincular a un patrullero con la app abierta avisa y corta una sola vez', function () {
    $cortes = reverbQueAnotaLosCortes();
    $admin = usuarioConRol(Roles::ADMINISTRADOR);

    app(DesvinculacionDeFuncionario::class)->desvincular($this->patrullero, $admin, 'término de contrato', true);

    Event::assertDispatchedTimes(SesionRevocada::class, 1);
    expect($cortes->getArrayCopy())->toBe([(string) $this->patrullero->id]);
});

it('si la operación se revierte no se avisa ni se corta', function () {
    $cortes = reverbQueAnotaLosCortes();

    try {
        DB::transaction(function (): void {
            app(CorteDeTerrenoEnVivo::class)->deCuentas([$this->patrullero->id]);

            throw new RuntimeException('fallo simulado');
        });
    } catch (RuntimeException) {
        // Es el fallo simulado.
    }

    Event::assertNotDispatched(SesionRevocada::class);
    expect($cortes->getArrayCopy())->toBe([]);

    // Y el pedido revertido no deja la cuenta «ya pedida»: el siguiente sí corta.
    app(CorteDeTerrenoEnVivo::class)->deCuentas([$this->patrullero->id]);

    expect($cortes->getArrayCopy())->toBe([(string) $this->patrullero->id]);
});

it('el punto de enganche acepta varias cuentas, sin repetir, y nada con la lista vacía', function () {
    $cortes = reverbQueAnotaLosCortes();
    $otro = usuarioConRol(Roles::PATRULLERO);

    app(CorteDeTerrenoEnVivo::class)->deCuentas([]);

    Event::assertNotDispatched(SesionRevocada::class);

    app(CorteDeTerrenoEnVivo::class)->deCuentas([$this->patrullero->id, (string) $otro->id, $this->patrullero->id]);

    Event::assertDispatchedTimes(SesionRevocada::class, 1);
    Event::assertDispatched(SesionRevocada::class, fn (SesionRevocada $e): bool => $e->usuarioIds === [$this->patrullero->id, $otro->id]);
    expect($cortes->getArrayCopy())->toBe([(string) $this->patrullero->id, (string) $otro->id]);
});

it('con Reverb caído la revocación se completa igual', function () {
    $pusher = Mockery::mock(Pusher::class);
    $pusher->shouldReceive('terminateUserConnections')->andThrow(new RuntimeException('Reverb no responde'));
    Broadcast::extend('reverb-caido-del-corte-de-terreno', fn () => new PusherBroadcaster($pusher));
    config()->set('broadcasting.connections.reverb-caido-del-corte-de-terreno', ['driver' => 'reverb-caido-del-corte-de-terreno']);
    config()->set('broadcasting.default', 'reverb-caido-del-corte-de-terreno');
    Broadcast::forgetDrivers();

    $this->artisan("terreno:revocar-tokens --patrullero={$this->patrullero->email} --forzar --motivo=prueba-automatizada")
        ->assertSuccessful();

    expect($this->patrullero->tokens()->count())->toBe(0);
});
```

Firmas comprobadas: `UserResource::revocarAccesoDeTerreno(User $record, array $data)` (`UserResource.php:601`), `DesvinculacionDeFuncionario::desvincular(User $cuenta, User $quien, string $motivo, bool $confirmaElTurnoAbierto = false)` (`:119`), opciones del comando (`RevocarTokensDeTerreno.php:76-83`).

Verificación:

```
bash "$S/verificar.sh" corte-en-vivo 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EnVivo/CorteAlRevocarTerrenoTest.php'
bash "$S/verificar.sh" corte-en-vivo 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/EnVivo tests/Feature/CorteDeReverbAlRescatarTest.php tests/Feature/DesvincularFuncionarioTest.php tests/Feature/DesvincularDesdeElPanelTest.php tests/Feature/QuitarPatrulleroRevocaSiempreSusTokensTest.php tests/Feature/CambioDeRolesCierraLaSesionTest.php tests/Feature/CodigoDeRescateTest.php tests/Feature/IntegracionDeUsuariosYDesvinculacionTest.php tests/Feature/RevocarTokensDeTerrenoTest.php tests/Feature/RevocarDesdeElPanelTest.php tests/Feature/AvisoEnVivoConBroadcasterCaidoTest.php tests/Feature/AvisosDeTerrenoEnVivoTest.php tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php'
bash "$S/verificar.sh" corte-en-vivo 2 './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" corte-en-vivo 2 './vendor/bin/pint --test'
```

Commit: `fix(terreno): revocar el acceso avisa a la app y cierra sus conexiones en vivo`

## Tarea 3

**App de terreno: acatar `sesion.revocada`, cerrar el socket y firmar siempre con el token vigente.**

Archivos que cambian: `resources/app-terreno/tiempo-real.js`, `resources/app-terreno/tiempo-real.d.ts`, `resources/app-terreno/turno.ts`, y dos tests existentes. Archivo nuevo: `resources/app-terreno/tiempo-real-sesion-revocada.test.ts`.

Comportamiento:

- `escucharPatrullero()` escucha también `.sesion.revocada`. Al llegar, llama al oyente `alRevocarSesion` del store, que relee `GET /turno`: si el token de ESTE teléfono sigue valiendo no pasa nada; si el servidor responde 401, el camino de siempre corre `salir()` entero (cola, token, canales, pantalla de ingreso). Después, si el teléfono quedó sin token, `tiempo-real.js` cierra el WebSocket y olvida el cliente (`desconectar()`), para que el siguiente ingreso arme uno nuevo.
- `salir()` NO cambia y `turno.ts` no importa nada nuevo de `tiempo-real.js`: más de veinte tests del store reemplazan ese módulo con una lista cerrada de exportaciones y un import nuevo los rompería. El cierre del socket lo decide `tiempo-real.js` leyendo el token.
- El `authorizer` lee el token en cada firma (corrige el defecto latente del diagnóstico) y sin token no pide ninguna firma.
- Un APK anterior ignora el evento nuevo (no lo escucha): para esos teléfonos actúa el corte del servidor de las tareas 1 y 2 y, en su siguiente llamada, el 401.

Cambios, tal como quedaron en el prototipo:

```diff
--- a/resources/app-terreno/tiempo-real.js
+++ b/resources/app-terreno/tiempo-real.js
@@ -102,7 +102,7 @@
         return eco;
     }
 
-    const [base, credencial] = await Promise.all([servidor(), token()]);
+    const base = await servidor();
 
     window.Pusher = Pusher;
 
@@ -116,15 +116,23 @@
         enabledTransports: ['ws', 'wss'],
         authorizer: (canal) => ({
             authorize: (socketId, callback) => {
-                fetch(`${base}/broadcasting/auth`, {
-                    method: 'POST',
-                    headers: {
-                        'Content-Type': 'application/json',
-                        Accept: 'application/json',
-                        Authorization: `Bearer ${credencial}`,
-                    },
-                    body: JSON.stringify({ socket_id: socketId, channel_name: canal.name }),
-                })
+                // El token se lee en CADA firma, no al conectar: el socket vive
+                // más que una sesión (el teléfono rota entre patrulleros) y una
+                // credencial capturada al conectar firmaba con la del anterior.
+                token()
+                    .then((credencial) =>
+                        credencial
+                            ? fetch(`${base}/broadcasting/auth`, {
+                                  method: 'POST',
+                                  headers: {
+                                      'Content-Type': 'application/json',
+                                      Accept: 'application/json',
+                                      Authorization: `Bearer ${credencial}`,
+                                  },
+                                  body: JSON.stringify({ socket_id: socketId, channel_name: canal.name }),
+                              })
+                            : Promise.reject(new Error('Sin sesión: no se firma ningún canal.')),
+                    )
                     .then((respuesta) => (respuesta.ok ? respuesta.json() : Promise.reject(respuesta)))
                     .then((datos) => callback(null, datos))
                     .catch((error) => callback(error, null));
@@ -256,11 +264,61 @@
         .listen('.incidente.retirado', (evento) => manejadores?.alRetirar?.(evento))
         .listen('.interruptor.cambio', (evento) => manejadores?.alCambiarInterruptor?.(evento))
         .listen('.novedad.nueva', (evento) => manejadores?.alNovedad?.(evento))
-        .listen('.panico.apoyo', (evento) => manejadores?.alApoyoDePanico?.(evento));
+        .listen('.panico.apoyo', (evento) => manejadores?.alApoyoDePanico?.(evento))
+        .listen('.sesion.revocada', (evento) => void alRevocarLaSesion(evento, manejadores));
 
     return true;
 }
 
+/**
+ * `sesion.revocada`: la central revocó un acceso de terreno de esta cuenta. El
+ * aviso no dice de qué teléfono: la app relee `GET /turno` (el oyente) y, si
+ * el servidor ya no reconoce su token, `salir()` lo suelta. Recién entonces,
+ * sin token, se cierra el socket: el siguiente ingreso arma uno nuevo.
+ */
+async function alRevocarLaSesion(evento, manejadores) {
+    try {
+        await manejadores?.alRevocarSesion?.(evento);
+    } catch (error) {
+        console.error(error);
+    }
+
+    if (!(await token())) {
+        desconectar();
+    }
+}
+
+/**
+ * Cierra el WebSocket y olvida el cliente. Los oyentes de la flota se
+ * conservan: se vuelven a enganchar en el próximo `conectar()`.
+ */
+export function desconectar() {
+    if (temporizadorDeReintento !== null) {
+        clearTimeout(temporizadorDeReintento);
+        temporizadorDeReintento = null;
+    }
+
+    if (eco !== null) {
+        eco.connector?.pusher?.connection?.unbind?.('state_change', alCambiarElEstado);
+        eco.disconnect?.();
+    }
+
+    eco = null;
+    flotaSuscrita = false;
+    huboConexion = false;
+    intentos = 0;
+    agotado = false;
+    rondasAgotadas = 0;
+    patrulleroEscuchado = null;
+    vigilados.turno = null;
+    vigilados.patrullero = null;
+
+    anotarAgotado(false);
+    anotarCanal('turno', 'ausente');
+    anotarCanal('patrullero', 'ausente');
+    anotarSocket('desconectado');
+}
+
 /** Sale del canal del patrullero. Lo llama `salir()`: sin esto el siguiente usuario del teléfono oiría al anterior. */
 export function dejarPatrullero() {
     if (eco !== null && patrulleroEscuchado !== null) {
```

```diff
--- a/resources/app-terreno/tiempo-real.d.ts
+++ b/resources/app-terreno/tiempo-real.d.ts
@@ -38,6 +38,8 @@
     alCambiarInterruptor?: (evento: EventoDelPatrullero) => void;
     alNovedad?: (evento: EventoDelPatrullero) => void;
     alApoyoDePanico?: (evento: EventoDelPatrullero) => void;
+    /** La central revocó un acceso de la cuenta: se relee el turno; un 401 corre `salir()`. */
+    alRevocarSesion?: (evento: EventoDelPatrullero) => void | Promise<void>;
 }
 
 /** Canal privado `terreno.usuario.{id}`. `false` si aún no hay conexión. */
@@ -65,6 +67,9 @@
  */
 export declare function escucharFlota(manejadores: OyentesDeLaFlota): () => void;
 
+/** Cierra el WebSocket y olvida el cliente; el próximo `conectar()` arma uno nuevo. Idempotente. */
+export declare function desconectar(): void;
+
 /** Sale del canal del patrullero; `salir()` debe llamarlo. Idempotente. */
 export declare function dejarPatrullero(): void;
 
```

```diff
--- a/resources/app-terreno/turno.ts
+++ b/resources/app-terreno/turno.ts
@@ -871,6 +871,13 @@
                 void accionesDelTurno.cargarTurno();
             }
         },
+        // La central revocó un acceso de esta cuenta, sin decir de qué teléfono:
+        // se relee el turno y, si el token ya no vale, el 401 corre `salir()`.
+        alRevocarSesion: async (): Promise<void> => {
+            if (!salioDesde(generacion)) {
+                await accionesDelTurno.cargarTurno();
+            }
+        },
         alNovedad: () => {
             if (!salioDesde(generacion)) {
                 escribir({ novedadesSinVer: estado.novedadesSinVer + 1 });
```

Tests existentes que se actualizan:

```diff
--- a/resources/app-terreno/tiempo-real-reconexion.test.ts
+++ b/resources/app-terreno/tiempo-real-reconexion.test.ts
@@ -227,7 +227,7 @@
 
         const eventos = falso.canales.get('terreno.usuario.7')!;
         expect(Object.keys(eventos).sort()).toEqual(
-            ['.incidente.retirado', '.interruptor.cambio', '.novedad.nueva', '.panico.apoyo'].sort(),
+            ['.incidente.retirado', '.interruptor.cambio', '.novedad.nueva', '.panico.apoyo', '.sesion.revocada'].sort(),
         );
 
         const p = { tipo: 'x', id: 1, version: 2, emitido_en: 'ahora' };
```

```diff
--- a/resources/app-terreno/turno-canal-del-patrullero.test.ts
+++ b/resources/app-terreno/turno-canal-del-patrullero.test.ts
@@ -85,7 +85,7 @@
     Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
 }
 
-const { guardarServidor, guardarToken } = await import('./api.js');
+const { guardarServidor, guardarToken, token } = await import('./api.js');
 const { guardarUsuarioId, usuarioIdGuardado } = await import('./ajustes.js');
 const { accionesDelTurno, leerEstado, restablecerParaPruebas, textoDelRetiro } = await import('./turno.js');
 
@@ -502,6 +502,47 @@
     });
 });
 
+describe('sesión revocada', () => {
+    it('relee el turno y, si el token sigue valiendo, la sesión continúa', async () => {
+        const oyentes = await conSesion();
+        const antes = servidor.lecturas;
+
+        await oyentes.alRevocarSesion?.(evento('sesion.revocada', 0));
+
+        expect(servidor.lecturas).toBe(antes + 1);
+        expect(leerEstado().pantalla).toBe('turno');
+        expect(await token()).toBe('token-del-turno');
+    });
+
+    it('si el servidor ya no reconoce el token (401), corre salir() entero', async () => {
+        const oyentes = await conSesion();
+
+        (globalThis as Record<string, unknown>).fetch = async () => ({
+            ok: false,
+            status: 401,
+            json: async () => ({ message: 'Unauthenticated.' }),
+        });
+
+        await oyentes.alRevocarSesion?.(evento('sesion.revocada', 0));
+
+        expect(leerEstado().pantalla).toBe('ingreso');
+        expect(leerEstado().usuarioId).toBeNull();
+        expect(await token()).toBeNull();
+        expect(await usuarioIdGuardado()).toBeNull();
+        expect(tiempoReal.dejarPatrullero).toHaveBeenCalled();
+    });
+
+    it('un aviso de revocación que llega después de salir no pide nada', async () => {
+        const oyentes = await conSesion();
+        await accionesDelTurno.salir();
+        const antes = servidor.lecturas;
+
+        await oyentes.alRevocarSesion?.(evento('sesion.revocada', 0));
+
+        expect(servidor.lecturas).toBe(antes);
+    });
+});
+
 describe('reconexión', () => {
     it('marca cuándo el socket se rindió y cuándo volvió', async () => {
         await conSesion();
```

Test nuevo, completo: `resources/app-terreno/tiempo-real-sesion-revocada.test.ts`

```ts
/**
 * @vitest-environment node
 *
 * `sesion.revocada` (canal `terreno.usuario.{id}`) y el cierre del socket.
 *
 * La central revoca un acceso de terreno y avisa a la cuenta, sin decir de qué
 * teléfono. `tiempo-real.js` le pasa el aviso al store (que relee el turno) y,
 * si después de eso el teléfono ya no tiene token, cierra el WebSocket y olvida
 * el cliente: el siguiente ingreso arma uno nuevo con SU token.
 *
 * Además: la firma de canales lee el token en cada firma, no al conectar.
 *
 * Echo/Pusher de mentira con la forma del real (laravel-echo 2.4.0).
 */
import { beforeEach, describe, expect, it, vi } from 'vitest';

type Oyente = (evento?: unknown) => void;
type Autorizador = { authorize: (socketId: string, callback: (error: unknown, datos: unknown) => void) => void };

const falso = vi.hoisted(() => {
    const conexion = { state: 'connected', bind: vi.fn(), unbind: vi.fn(), connect: vi.fn() };
    const estado = {
        token: 'tok-a' as string | null,
        construidos: 0,
        desconexiones: 0,
        opciones: null as { authorizer: (canal: { name: string }) => Autorizador } | null,
        oyentes: new Map<string, Map<string, Oyente>>(),
        canalesDejados: [] as string[],
    };

    return { conexion, estado, pusher: { connection: conexion, disconnect: vi.fn() } };
});

vi.mock('laravel-echo', () => ({
    default: class {
        connector = { pusher: falso.pusher };

        constructor(opciones: { authorizer: (canal: { name: string }) => Autorizador }) {
            falso.estado.construidos += 1;
            falso.estado.opciones = opciones;
        }

        private(nombre: string) {
            const oyentes = falso.estado.oyentes.get(nombre) ?? new Map<string, Oyente>();
            falso.estado.oyentes.set(nombre, oyentes);

            const canal = {
                subscription: { subscribed: true },
                listen(evento: string, fn: Oyente) {
                    oyentes.set(evento, fn);

                    return canal;
                },
                subscribed() {
                    return canal;
                },
                error() {
                    return canal;
                },
            };

            return canal;
        }

        leave(nombre: string): void {
            falso.estado.canalesDejados.push(nombre);
        }

        disconnect(): void {
            falso.estado.desconexiones += 1;
        }
    },
}));
vi.mock('pusher-js', () => ({ default: class {} }));
vi.mock('./api.js', () => ({
    servidor: async () => 'https://central.test',
    token: async () => falso.estado.token,
}));

const REVERB = { key: 'k', host: 'h', port: 443, scheme: 'https' } as const;

async function cargar() {
    vi.resetModules();
    falso.estado.token = 'tok-a';
    falso.estado.construidos = 0;
    falso.estado.desconexiones = 0;
    falso.estado.opciones = null;
    falso.estado.oyentes.clear();
    falso.estado.canalesDejados.length = 0;
    (globalThis as Record<string, unknown>).window = {};

    const tiempoReal = await import('./tiempo-real.js');
    const enVivo = await import('./estado-en-vivo.js');
    await tiempoReal.conectar(REVERB as never);

    return { ...tiempoReal, ...enVivo };
}

/** Dispara el aviso como lo haría Reverb y espera a que el módulo termine de atenderlo. */
async function llegaLaRevocacion(usuarioId: number): Promise<void> {
    const oyente = falso.estado.oyentes.get(`terreno.usuario.${usuarioId}`)?.get('.sesion.revocada');

    if (oyente === undefined) {
        throw new Error('El canal del patrullero no escucha .sesion.revocada');
    }

    oyente({ tipo: 'sesion.revocada', id: null, version: 1, emitido_en: '2026-11-18T10:00:00-03:00' });
    await new Promise((resolver) => setTimeout(resolver, 0));
}

/** Firma un canal con el autorizador que recibió Echo y devuelve la cabecera enviada (o null si no pidió). */
async function firmar(canal: string): Promise<{ autorizacion: string | null; error: unknown }> {
    let autorizacion: string | null = null;

    (globalThis as Record<string, unknown>).fetch = async (_url: string, opciones: { headers: Record<string, string> }) => {
        autorizacion = opciones.headers.Authorization ?? null;

        return { ok: true, json: async () => ({ auth: 'k:firma' }) };
    };

    const error = await new Promise<unknown>((resolver) => {
        falso.estado.opciones?.authorizer({ name: canal }).authorize('1.2', (fallo) => resolver(fallo));
    });

    return { autorizacion, error };
}

beforeEach(() => {
    vi.spyOn(console, 'error').mockImplementation(() => {});
});

describe('sesion.revocada', () => {
    it('le pasa el aviso al store y, si el token sigue en el teléfono, no toca el socket', async () => {
        const tr = await cargar();
        const alRevocarSesion = vi.fn(async () => {});
        tr.escucharPatrullero(42, { alRevocarSesion });

        await llegaLaRevocacion(42);

        expect(alRevocarSesion).toHaveBeenCalledTimes(1);
        expect(falso.estado.desconexiones).toBe(0);
        expect(tr.estadoDeConexion()).toBe('connected');
    });

    it('si tras atenderlo ya no hay token, cierra el socket y olvida el cliente', async () => {
        const tr = await cargar();
        tr.escucharPatrullero(42, {
            alRevocarSesion: async () => {
                // Lo que hace `salir()` cuando el servidor contesta 401.
                falso.estado.token = null;
            },
        });

        await llegaLaRevocacion(42);

        expect(falso.estado.desconexiones).toBe(1);
        expect(tr.estadoDeConexion()).toBe('desconectado');
        expect(falso.conexion.unbind).toHaveBeenCalledWith('state_change', expect.any(Function));
    });

    it('un oyente que falla no impide cerrar el socket de una sesión sin token', async () => {
        const tr = await cargar();
        tr.escucharPatrullero(42, {
            alRevocarSesion: async () => {
                falso.estado.token = null;

                throw new Error('sin señal');
            },
        });

        await llegaLaRevocacion(42);

        expect(falso.estado.desconexiones).toBe(1);
    });

    it('tras el cierre, el siguiente ingreso arma un cliente nuevo y vuelve a escuchar la flota', async () => {
        const tr = await cargar();
        const alPublicarActualizacion = vi.fn();
        tr.escucharFlota({ alPublicarActualizacion });
        tr.escucharPatrullero(42, { alRevocarSesion: async () => void (falso.estado.token = null) });
        await llegaLaRevocacion(42);
        falso.estado.oyentes.clear();

        falso.estado.token = 'tok-b';
        await tr.conectar(REVERB as never);

        expect(falso.estado.construidos).toBe(2);
        expect(falso.estado.oyentes.get('terreno.flota')?.has('.app.actualizacion.publicada')).toBe(true);
    });
});

describe('desconectar()', () => {
    it('es idempotente y no falla sin conexión', async () => {
        const tr = await cargar();

        tr.desconectar();
        tr.desconectar();

        expect(falso.estado.desconexiones).toBe(1);
        expect(tr.reintentosDeConexion()).toEqual({ intentos: 0, tope: tr.TOPE_DE_REINTENTOS, agotado: false });
    });
});

describe('la firma de canales usa el token vigente', () => {
    it('firma con el token del momento de la firma, no con el del momento de conectar', async () => {
        await cargar();

        expect((await firmar('private-turno.5')).autorizacion).toBe('Bearer tok-a');

        // El teléfono cambió de manos: salió A, ingresó B. El socket es el mismo.
        falso.estado.token = 'tok-b';

        expect((await firmar('private-terreno.usuario.43')).autorizacion).toBe('Bearer tok-b');
    });

    it('sin token no pide ninguna firma', async () => {
        await cargar();
        falso.estado.token = null;

        const { autorizacion, error } = await firmar('private-terreno.flota');

        expect(autorizacion).toBeNull();
        expect(error).toBeInstanceOf(Error);
    });
});
```

No hay UI nueva (la pantalla de ingreso tras `salir()` es la de siempre). El cambio viaja en el próximo APK; no se sube `versionCode` ni se toca la versión mínima en este plan.

Verificación:

```
bash "$S/verificar.sh" corte-en-vivo 3 --rojo 'npx vitest run resources/app-terreno/tiempo-real-sesion-revocada.test.ts resources/app-terreno/turno-canal-del-patrullero.test.ts'
bash "$S/verificar.sh" corte-en-vivo 3 'npx vitest run resources/app-terreno'
bash "$S/verificar.sh" corte-en-vivo 3 'npx tsc --noEmit'
```

Commit: `fix(app-terreno): la app acata la revocación, cierra su socket y firma con el token vigente`

## Tarea 4

**Contrato, comentarios que quedaron viejos, runbook y registro de cambios.**

- `app/Events/Terreno/AvisoDeTerreno.php`: en la tabla del contrato (líneas 29-35) agregar la fila `sesion.revocada   private-terreno.usuario.{u}   null   (ninguno)` y un párrafo: va a la cuenta a la que se le revocó un acceso de terreno; la app relee `GET /turno` y sale si recibe 401; la versión del contrato sigue en 1 (un cliente que no lo conoce no lo escucha).
- `bootstrap/app.php`, comentario del `withBroadcasting` (líneas 152-160): ya no es cierto que el corte «sólo alcanza a los que entraron a un canal de presencia»; decir que la firma de los canales privados lleva la identidad (`App\Support\EmisorConIdentidad`) y que el corte los alcanza.
- `resources/app-terreno/tiempo-real.js`, comentario de cabecera: el socket ya no es «uno por vida de la app» cuando la central revoca.
- `docs/DESPLIEGUE.md`: en «La app de terreno (APK)», junto a «Ventana de revocación de tokens», un apartado «Qué pasa con la conexión en vivo al revocar»: qué caminos avisan y cortan (panel, comando, cambio de roles, desvinculación), que el corte de servidor sirve para cualquier APK y el aviso `sesion.revocada` sólo para el APK que lo trae, que revocar sigue sin impedir volver a entrar con la contraseña (lo que ya dice el comando), que al revocar UN teléfono los demás de la misma cuenta reconectan solos, y cómo comprobarlo en un teléfono real tras desplegar (revocar desde el panel con la app abierta: vuelve a la pantalla de ingreso sin tocarla). Nota para quien fusione la revocación por teléfono: el punto de enganche es `CorteDeTerrenoEnVivo::deCuentas()`.
- `CHANGELOG.md`, `## [Sin publicar]` → `### Corregido` (crear el subtítulo si no existe): una entrada en el formato del archivo: qué se corrige (hallazgo de auditoría), que no hay migraciones ni variables, que no lleva interruptor, que el aviso a la app viaja en el próximo APK, y los candados (`tests/Feature/EnVivo/`, `resources/app-terreno/tiempo-real-sesion-revocada.test.ts`, `resources/app-terreno/turno-canal-del-patrullero.test.ts`).
- `CLAUDE.md` del repo, en «Consola de operador», donde habla de los eventos en vivo: una línea: la firma de TODO canal privado lleva `channel_data.user_id` (`EmisorConIdentidad`); un cliente propio que firme por HTTP y se suscriba a mano debe reenviarlo.

Verificación:

```
bash "$S/verificar.sh" corte-en-vivo 4 --rojo 'grep -q "sesion.revocada" docs/DESPLIEGUE.md CHANGELOG.md'
bash "$S/verificar.sh" corte-en-vivo 4 'grep -l "sesion.revocada" docs/DESPLIEGUE.md CHANGELOG.md app/Events/Terreno/AvisoDeTerreno.php | wc -l | grep -qx 3'
bash "$S/verificar.sh" corte-en-vivo 4 'grep -q "EmisorConIdentidad" bootstrap/app.php CLAUDE.md'
bash "$S/verificar.sh" corte-en-vivo 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DocumentacionAlDiaTest.php tests/Feature/AvisosDeTerrenoEnVivoTest.php'
```

Commit: `docs(en-vivo): contrato del aviso de revocación, runbook y registro de cambios`

## Tarea final

```
bash "$S/verificar.sh" corte-en-vivo final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" corte-en-vivo final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" corte-en-vivo final 'npm run test:js'
bash "$S/verificar.sh" corte-en-vivo final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" corte-en-vivo final 'npx tsc --noEmit'
bash "$S/verificar.sh" corte-en-vivo final './vendor/bin/phpstan analyse --memory-limit=2G'
bash "$S/verificar.sh" corte-en-vivo final './vendor/bin/pint --test'
bash "$S/verificar.sh" corte-en-vivo final 'red-team-fuzzer .'
bash "$S/verificar.sh" corte-en-vivo final 'universal-pattern-detector --with-semgrep .'
bash "$S/verificar.sh" corte-en-vivo final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" preparar'
bash "$S/verificar.sh" corte-en-vivo final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" probar consola-sala.spec.ts consola-muro.spec.ts consola-sala-recorrido.spec.ts terreno-en-vivo.spec.ts terreno-indicador-en-vivo.spec.ts'
bash "$S/verificar.sh" corte-en-vivo final 'bash /tmp/claude-1000/-home-cesar-Dev/a4a2898d-0809-40ad-956a-662b3e6783c8/scratchpad/seg-e2e.sh "$PWD" bajar'
```

Los specs de la sala corren contra el Reverb real del stack de pruebas con pusher-js real: son la comprobación de punta a punta de que la firma con `channel_data` de la tarea 1 no rompe la suscripción a `central`, `central.muro` ni `sala`. Los de terreno usan un socket de mentira (`page.routeWebSocket`) y cobran que la app no se rompe.

## Fuera de alcance

- La revocación por teléfono en sí (rama `feature/claude-telefono-vinculado-20261118`): acá sólo queda su punto de enganche. Las dos líneas de enganche las agrega quien fusione segundo.
- Publicar un APK nuevo, subir la versión mínima de la app o forzar la actualización de la flota: el corte del servidor no lo necesita; el aviso `sesion.revocada` llega con el próximo APK.
- Cerrar el socket en un `salir()` normal (cambio de patrullero sin revocación): con el token leído en cada firma ya no hace falta para la corrección, y exigiría tocar los más de veinte tests que reemplazan `tiempo-real.js`.
- Avisar `sesion.revocada` al rotar la contraseña: ese camino ya borra los tokens y pide el corte de sockets (`User::updated`); la app sale con el 401 de su siguiente llamada.
- Cortar sólo el socket del teléfono revocado y no todos los de la cuenta: Reverb 1.12.0 sólo ofrece el corte por cuenta.
- Cerrar turnos, impedir el reingreso con la contraseña o rotarla al revocar (ya documentado como límite del comando).
- Un interruptor Pennant para la firma con identidad: se trata como corrección. Si César lo quiere detrás de un interruptor, es un cambio chico en `EmisorConIdentidad`.
- Probar con un teléfono real, y con Reverb escalado por Redis (`subscribesToEvents()`: ahí el mismo criterio `user_id` vive en `PusherPubSubIncomingMessageHandler.php:41`, leído pero no ejercitado).
- El cierre de sesión por inactividad (plan `sesion-inactiva`).

PLAN_LISTO
