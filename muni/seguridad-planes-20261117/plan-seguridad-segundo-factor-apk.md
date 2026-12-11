# Plan: Seguridad — segundo factor al ingresar a la app de terreno (APK)

Slug: `segundo-factor-apk`. Base: `<<BASE>>` (la punta de la rama de integración de la que parta la rama nueva). El diagnóstico se leyó en `release/claude-integracion-3-20261117` (punta `b9b86651`): si al partir de `<<BASE>>` una línea citada se movió, manda el contenido citado, no el número.

Origen: pedido del dueño, «hay que agregar segundo factor a la apk». **Zona sensible (autenticación):** cada decisión lleva escrito el vector que cierra. La revisión de este plan queda provisional hasta que la confirme otra casa.

Este plan NO sube la versión del APK, no lo compila ni lo publica, y no enciende nada en producción: deja el servidor y el código de la app listos, con el interruptor **apagado**.

## Diagnóstico

### A. Cómo se ingresa hoy

- La app saca su credencial en `POST /api/terreno/token` (`routes/api.php:61-63`): `ExigirVersionMinimaDeTerreno`, `throttle:terreno-token` y `throttle:credenciales`. Lo atiende `App\Http\Controllers\Api\TokenTerrenoController::__invoke()` (`app/Http/Controllers/Api/TokenTerrenoController.php:47-122`): valida `email` (`ascii`), `password` y `dispositivo`; comprueba cuenta vigente, contraseña y rol patrullero DENTRO de un `Timebox` de 200 ms (`:77-91`); con cualquier fallo responde el mismo 422 «Las credenciales no coinciden.» (`:93-102`) y deja una línea en `activity('seguridad')` sin correo ni dispositivo (`:143-151`); si todo calza borra el token del mismo nombre y crea `createToken($dispositivo, ['terreno'])` (`:108-110`). El token dura 30 días (`config/sanctum.php:53`).
- El docblock dice que va **sin segundo factor a propósito** (`TokenTerrenoController.php:32-35`). `config/muni-mfa.php:221` (`eximir_tokens_personales => true`) exime del middleware `mfa` a toda petición con token personal: hoy la contraseña sola alcanza para operar la API de terreno durante 30 días.
- Los topes del ingreso son por CUENTA y no por IP, porque la IP es el CGNAT de la operadora (`app/Providers/AppServiceProvider.php:498-516`: `terreno-token` 30/min por IP y 5/min por cuenta; `credenciales` 5/min y 50/día por cuenta).
- Cliente: `ingresar()` (`resources/app-terreno/api.js:177-205`) manda `{ email, password, dispositivo: 'app-terreno' }`, y con cualquier respuesta `ok` hace `guardarToken(cuerpo.token)`. `entrar()` del store (`resources/app-terreno/turno.ts:2097-2128`) guarda el id de usuario, resuelve la custodia de audio y carga el turno. La pantalla es `resources/app-terreno/ui/PantallaDeIngreso.tsx:25-120` y la monta `resources/app-terreno/ui/Terreno.tsx:202-221`.

### B. Qué ofrece el paquete `muni-graneros/laravel-muni-mfa` v1.25.2 (leído en `vendor/`, no de memoria)

- `Muni\Mfa\Support\SelectorDeMetodos::disponibles(Authenticatable $usuario): array` (`vendor/muni-graneros/laravel-muni-mfa/src/Support/SelectorDeMetodos.php:33-55`): los métodos permitidos y registrados, del más fuerte al más débil, con el de recuperación al final. `elegir(Authenticatable $usuario, string $id): MetodoMfa` (`:173-182`) lanza `Illuminate\Auth\Access\AuthorizationException` si la cuenta no puede usar ese método.
- `Muni\Mfa\Contratos\MetodoMfa::verificar(Authenticatable $usuario, string $credencial): bool` (`src/Contratos/MetodoMfa.php:19`). Las tres implementaciones que sirven sin sesión:
  - `Metodos\Totp::verificar()` (`src/Metodos/Totp.php:40-51`): llama a `Filament\Auth\MultiFactor\App\AppAuthentication::verifyCode($codigo, $secreto, shouldPreventCodeReuse: true)`, que guarda en la CACHÉ (no en la sesión) el último paso aceptado y rechaza repetirlo (`vendor/filament/filament/src/Auth/MultiFactor/App/AppAuthentication.php:176-227`). Como recibe el secreto por argumento, no depende de que haya un usuario de panel autenticado.
  - `Metodos\Email::verificar()` (`src/Metodos/Email.php:34-37`): `CodigoPendiente::comprobar()`, HMAC-SHA256 con la APP_KEY contra `users.two_factor_code` (`src/Support/CodigoPendiente.php:222-236`).
  - `Metodos\Recuperacion::verificar()` (`src/Metodos/Recuperacion.php:93-100`): normaliza y llama a `CodigosDeRecuperacion::consumir()` (`src/Support/CodigosDeRecuperacion.php:33-57`), que marca el código como usado dentro de una transacción con `lockForUpdate`.
- `CodigoPendiente::generar(Model $usuario): string` (`:77-80`), `estaVigente()` (`:206-215`), `limpiar()` (`:241-251`), `esDeRescate()` (`:102-105`) y las llaves de los topes: `claveDeIntentosPorMinuto()` = `mfa:{id}`, `claveDeIntentosDelDia()` = `mfa-dia:{id}`, `claveDeFallos()` = `mfa-fallos:{id}` (`:49-66`).
- `Muni\Mfa\Support\Topes\ContadorDeIntentos` (`src/Support/Topes/ContadorDeIntentos.php:13-25`): `incrementar(string $clave, int $segundos): int`, `segundosRestantes(string $clave): int`, `limpiar(string $clave): void`. Atómico (Lua en Redis, cerrojo en los demás stores) y escribe las mismas llaves que el `RateLimiter` de Laravel.
- `Muni\Mfa\Support\Auditoria::registrar(string $evento, Model $usuario, array $propiedades = []): void` (`src/Support/Auditoria.php:39-62`): sólo conserva las propiedades `metodo`, `motivo`, `via`, `ip_hash`, `dispositivo`, `cuando`; la IP va como huella y el código nunca.
- `Muni\Mfa\Notifications\CodigoDeAcceso` (`src/Notifications/CodigoDeAcceso.php:26-70`): en cola y cifrada. **Su texto dice «Alguien está entrando al panel de administración»** (`:50`): para la app es impreciso (ver «Decisiones para el dueño»).
- Lo que NO sirve acá: `Support\DesafioMfa::verificar()` hace `session()->regenerate()` y `MarcaDeVerificacion::marcar()` (`src/Support/DesafioMfa.php:99-103`), y `Metodos\Passkey` necesita el navegador. Por eso este plan **replica** el orden de topes de `DesafioMfa` y de `Livewire\VerificarMfa::verificar()` (`src/Livewire/VerificarMfa.php:296-475`) en vez de llamarlos.
- Topes vigentes (`config/muni-mfa.php:91-105`): código de 10 min, 5 intentos por minuto, 30 por día (`maximo` 30), 5 fallos por código, 3 reenvíos cada 5 min, 5 envíos por recarga cada 30 min.
- El método `email` cuenta como registrado para toda cuenta con correo (`src/Metodos/Email.php:29-32`) y `metodo_minimo` es `null` (`config/muni-mfa.php:44`): con el interruptor encendido, **toda** cuenta de patrullero tiene al menos el código por correo.

### C. Hallazgos que cambian el diseño pedido (variantes mínimas)

1. **El APK instalado (1.3.6) se rompe con un 202.** `ingresar()` trata todo `respuesta.ok` como éxito y hace `guardarToken(cuerpo.token)` con `undefined` (`resources/app-terreno/api.js:192-196`). El pedido era resolverlo con la versión mínima; no alcanza sola, porque este plan no conoce el `versionCode` del APK que traerá el segundo factor (no se sube la versión acá) y un bundle de desarrollo no manda cabecera. **Variante:** la app nueva declara en el cuerpo `acepta_segundo_factor: true`. Con el interruptor encendido, una petición que no lo declara recibe **el mismo 426** de `ExigirVersionMinimaDeTerreno` (`app/Http/Middleware/ExigirVersionMinimaDeTerreno.php:46-54`), que el APK viejo ya sabe pintar como «actualiza la app» (`api.js:188-190`, `alVersionBloqueada`). El 426 sale ANTES de mirar las credenciales, así que no dice nada de la cuenta. Vector: el campo lo escribe el cliente, pero sólo elige entre 426 y 202; ninguno de los dos entrega un token. El runbook además sube `TERRENO_VERSION_MINIMA` al encender, para que el 426 salga también del middleware en todas las rutas.
2. **El interruptor va por el mecanismo que ya existe en el panel**, no por una clave nueva `terreno.segundo_factor`. La tabla `ajustes` guarda una sola clave con su servicio propio (`app/Support/Terreno/AjustesDeTerreno.php:37-52`); lo que sí existe para encender y apagar desde el panel es la lista de interruptores Pennant administrables (`app/Support/Interruptores/InterruptoresAdministrables.php:23-41`, `CambiadorDeInterruptores.php:31-71`, página `app/Filament/Pages/InterruptoresDelSistema.php`): sólo administrador, motivo obligatorio, traza en `activity('interruptores')`. **Variante:** feature `segundo-factor-de-terreno` en `config/features.php` (apagada = «apagado», encendida = «exigido»), agregada a la lista administrable. No hay variable de entorno nueva ni migración. Dos candados fijan la lista en un solo interruptor (`tests/Feature/CambiadorDeInterruptoresTest.php:47-49` y `:57-62`, `tests/Feature/InterruptoresDelSistemaPaginaTest.php:104-113`): se actualizan para nombrar los dos, sin quitar ninguna afirmación.
3. **«Invalidar el desafío al cambiar la contraseña» no necesita tocar el modelo.** La caché no se puede recorrer por usuario. **Variante:** el desafío guarda una huella (HMAC con la APP_KEY) del hash de la contraseña vigente al crearlo; al verificar se vuelve a leer la cuenta con `User::vigentes()` y, si la huella cambió, perdió el rol o fue desvinculada, el desafío muere. Cubre rotación, rescate (rota la contraseña), desvinculación y cambio de roles con una sola comprobación.
4. **El código por correo vive en `users.two_factor_code`, compartido con el ingreso web.** Pedir un código desde la app invalida el que la misma persona tuviera pendiente en el panel, igual que hoy pasa con dos pestañas. Se acepta. Un código de **rescate** vigente no se pisa nunca (`VerificarMfa.php:249-258`): la app no envía ni acepta códigos mientras haya uno; el rescate se usa en el panel web.
5. **«Ligado al dispositivo» es una ligadura débil y se dice.** La app manda siempre `dispositivo: 'app-terreno'` (`TokenTerrenoController.php:22-30`): el nombre no identifica un aparato. Lo que de verdad protege el segundo paso es que el desafío es un secreto aleatorio de 32 bytes que sólo recibe quien acertó la contraseña; el nombre de dispositivo sólo impide emitir el token con otro nombre que el que abrió el desafío.
6. **`MfaDelPaqueteTest` no cambia.** Su candado (`tests/Feature/MfaDelPaqueteTest.php:91-120`) lista las rutas que llevan a la vez guard `sanctum` y middleware `mfa`. Las rutas nuevas no llevan ninguno de los dos (todavía no hay token ni sesión): el candado sigue en verde sin tocarlo. `tests/Feature/ApiExigeSegundoFactorTest.php:58-79` sólo mira rutas con `web`: tampoco cambia.
7. **Revocación, confirmada y sin cambios:** rotar la contraseña borra todos los tokens (`app/Models/User.php:62-80`, candado `tests/Feature/Auditoria/HRotarContrasenaRevocaTokensDeTerrenoTest.php`); la desvinculación y la pérdida del rol también (`tests/Feature/CuentaDesvinculadaNoEntraTest.php`, `tests/Feature/QuitarElRolCierraLaAppDeTerrenoTest.php`). Este plan no toca nada de eso.

### D. Decisiones de este plan

1. **Dos pasos sin sesión.** Paso 1, `POST /api/terreno/token`: con credenciales buenas y el interruptor encendido responde **202** con `{ desafio, metodos, metodo_sugerido, correo_enmascarado, correo, vence_en_s }` y **ningún token**. Paso 2, `POST /api/terreno/token/verificar` con `{ desafio, dispositivo, metodo, codigo }`: recién ahí se emite el token, igual que hoy. `POST /api/terreno/token/reenviar` pide otro código por correo.
2. **El desafío**: 32 bytes aleatorios (64 hexadecimales). En la caché compartida (Redis en producción) se guarda bajo `terreno:desafio:{sha256 del identificador}`: quien lea Redis no obtiene un desafío usable. Vale 10 minutos, un solo uso, 5 intentos. Guarda `usuario_id`, `dispositivo` y la huella de la contraseña; nunca el correo ni el código.
3. **Topes por cuenta, compartidos con el panel.** El paso 2 usa las MISMAS llaves que la pantalla web (`mfa:{id}`, `mfa-dia:{id}`, `mfa-fallos:{id}`, `mfa-reenvio:{id}`, `mfa-envio:{id}`): quien tenga la contraseña no duplica su presupuesto probando por las dos puertas. Los topes se cuentan ANTES de comprobar el código y el diario no se limpia al acertar. Un desafío inventado no toca ningún contador de cuenta: sin la contraseña no se puede gastar el presupuesto de otra persona.
4. **Métodos de la app:** `totp`, `email`, `recuperacion`. La passkey queda fuera.
5. **«Recordar este teléfono» no se agrega.** El token dura 30 días: el segundo factor se pide una vez por ingreso, no en cada apertura de la app. Queda documentado.
6. **Sin enumeración.** El 422 de credenciales malas no cambia (mismo cuerpo, mismo `Timebox`). El 426 del cliente viejo sale antes de mirar la cuenta. Qué métodos tiene la cuenta sólo se dice después de acertar la contraseña.
7. **El interruptor es independiente de `MFA_ENABLED`.** `phpunit.xml:54` fuerza `MFA_ENABLED=false` para el panel; el segundo factor de la app depende sólo de `segundo-factor-de-terreno`.
8. **El cliente guarda el desafío sólo en memoria** (estado local de un componente de React): no va a `Preferences`, ni al store, ni a `localStorage`. Si la app se cierra, se vuelve al paso 1.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- PHP: los tests se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>` (MariaDB y Redis efímeros). Nunca `php artisan test` directo. El worktree necesita su `vendor/` (el mismo `composer.lock` de `<<BASE>>`) y su `node_modules/` (el mismo `package-lock.json`).
- JS: `npx vitest run <archivos>` y `npx tsc --noEmit`.
- Cada verificación se registra con `bash "$S/verificar.sh" segundo-factor-apk <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. **No se ensayaron**: este plan se escribió sin levantar contenedores ni correr suites (sólo `php -l` de cada bloque PHP y una comprobación de sintaxis de los bloques TypeScript). Si un test falla por un detalle del test que contradice el código real de `<<BASE>>` (una firma, un nombre de ruta, un texto), se escribe `.superpowers/minimax/segundo-factor-apk/bloqueo.md` con el error literal; no se edita el test para que pase ni se le quita una afirmación.
- No se lee ni se modifica `.env`. No se toca nada bajo `vendor/`, ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset` ni `stash`. Nunca `->skip()`, `->todo()`, `it.skip` ni `it.todo`.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- Los textos de la app (`resources/app-terreno/**`, también los comentarios) van en español neutro con «tú»: `resources/app-terreno/sin-voseo.test.ts` rechaza el voseo y «usted».
- Si `./vendor/bin/pint --test` marca SÓLO formato en un archivo de este plan (espacios, orden de imports), se corrige con `./vendor/bin/pint <ese archivo>` antes del commit de la tarea. Eso no es editar un test: pint no cambia afirmaciones. Si pint cambiara algo más que formato, se escribe `bloqueo.md`.
- Si algo del plan resulta imposible, se escribe `.superpowers/minimax/segundo-factor-apk/bloqueo.md` con el error literal y se detiene esa tarea.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: los tres métodos de verificación ya son una Strategy que trae el paquete (`MetodoMfa` con `Totp`, `Email`, `Recuperacion`) y este plan la **usa** a través de `SelectorDeMetodos::elegir()`; no crea ninguna variante nueva. Lo propio son dos clases de servicio sin jerarquía (el desafío en caché y el envío del código con sus topes), un controlador de dos acciones y una pantalla. Envolver el desafío en una máquina de estados (State) sería ceremonia para dos pasos lineales.

## Tarea 1: el interruptor y el primer paso (202 sin token), con el cliente viejo a salvo

**Archivos:**

- Nuevo: `tests/Feature/SegundoFactorDeTerreno/IngresoEnDosPasosTest.php`
- Nuevo: `app/Support/Terreno/DesafioDeIngreso.php`
- Nuevo: `app/Support/Terreno/CodigoDeTerrenoPorCorreo.php`
- Modificar: `config/features.php` (una entrada)
- Modificar: `app/Support/Interruptores/InterruptoresAdministrables.php` (una entrada)
- Modificar: `app/Http/Middleware/ExigirVersionMinimaDeTerreno.php` (extraer la respuesta 426 a un método público)
- Modificar: `app/Http/Controllers/Api/TokenTerrenoController.php`
- Modificar: `tests/Feature/CambiadorDeInterruptoresTest.php` (dos lugares) y `tests/Feature/InterruptoresDelSistemaPaginaTest.php` (un caso)

**Contrato:**

- `DesafioDeIngreso::INTERRUPTOR = 'segundo-factor-de-terreno'`, `VIGENCIA_SEGUNDOS = 600`, `INTENTOS = 5`, `METODOS = ['totp', 'email', 'recuperacion']`.
- `DesafioDeIngreso::crear(User $usuario, string $dispositivo): string` — devuelve el identificador en claro (64 hexadecimales) y guarda sólo su huella.
- `DesafioDeIngreso::resolver(string $identificador, string $dispositivo): ?User` — la cuenta dueña, o `null` si no existe, venció, es de otro dispositivo o la cuenta cambió (contraseña, rol, desvinculación). No consume cuando el dispositivo no calza; sí cuando la cuenta cambió.
- `DesafioDeIngreso::contarIntento(string $identificador): bool` — `false` (y lo consume) al pasar de 5.
- `DesafioDeIngreso::consumir(string $identificador): void`, `DesafioDeIngreso::huella(string $identificador): string`, `DesafioDeIngreso::metodosPara(User $usuario): list<string>`.
- `CodigoDeTerrenoPorCorreo::preparar(User $usuario): array{estado: string, espera_s: int}` (reutiliza el vigente o envía, con el tope de recarga) y `::reenviar(User $usuario): array{estado: string, espera_s: int}` (pedido explícito, con el tope de reenvíos). Estados: `enviado`, `vigente`, `tope`, `fallo`, `rescate`.
- `ExigirVersionMinimaDeTerreno::respuestaDeActualizar(): JsonResponse` — el 426 de siempre, en un solo lugar.
- `TokenTerrenoController::respuestaConToken(User $usuario, string $dispositivo): JsonResponse` — la emisión de hoy, extraída sin cambios para que la use también el paso 2.

**Paso 1 — el test, completo (crear `tests/Feature/SegundoFactorDeTerreno/IngresoEnDosPasosTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Interruptores\InterruptoresAdministrables;
use App\Support\Roles;
use App\Support\Terreno\CodigoDeTerrenoPorCorreo;
use App\Support\Terreno\DesafioDeIngreso;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use Laravel\Pennant\Feature;
use Muni\Mfa\Metodos\Totp;
use Muni\Mfa\Notifications\CodigoDeAcceso;
use Muni\Mfa\Support\CodigoPendiente;
use Muni\Mfa\Support\CodigosDeRecuperacion;

uses(RefreshDatabase::class);

/*
 * El ingreso de la app de terreno era de un solo paso: con la contraseña se
 * obtenía un token de 30 días. Con el interruptor `segundo-factor-de-terreno`
 * encendido, el primer paso deja de entregar el token: responde 202 con un
 * desafío opaco y la lista de métodos, y el token sale recién en el segundo
 * paso (VerificarSegundoFactorTest).
 *
 * Lo que este archivo cobra: que apagado nada cambia, que el 202 no trae
 * token, que el desafío se guarda sólo como huella, que el APK que no conoce
 * el segundo paso recibe el «actualiza la app» de siempre, y que nada de esto
 * abre un oráculo de cuentas.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    Notification::fake();

    $this->patrullero = User::factory()->create(['password' => bcrypt('Password123!')]);
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->ingresar = function (array $cambios = []) {
        return $this->postJson('/api/terreno/token', array_merge([
            'email' => $this->patrullero->email,
            'password' => 'Password123!',
            'dispositivo' => 'app-terreno',
            'acepta_segundo_factor' => true,
        ], $cambios));
    };
});

it('el interruptor nace apagado y es administrable desde el panel', function () {
    expect(config('features.segundo-factor-de-terreno'))->toBeFalse()
        ->and(Feature::active(DesafioDeIngreso::INTERRUPTOR))->toBeFalse()
        ->and(InterruptoresAdministrables::buscar(DesafioDeIngreso::INTERRUPTOR))->not->toBeNull();
});

it('apagado, el ingreso entrega el token como siempre, declare o no el segundo paso', function (array $cambios) {
    ($this->ingresar)($cambios)
        ->assertOk()
        ->assertJsonStructure(['token', 'nombre', 'usuario_id', 'reverb'])
        ->assertJsonMissingPath('desafio');

    expect($this->patrullero->tokens()->count())->toBe(1);
    Notification::assertNothingSent();
})->with([
    'la app nueva' => [[]],
    'la app instalada hoy' => [['acepta_segundo_factor' => false]],
]);

it('encendido, las credenciales buenas responden 202 con un desafío y sin token', function () {
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);

    $respuesta = ($this->ingresar)();

    $respuesta->assertStatus(202)
        ->assertJsonMissingPath('token')
        ->assertJsonPath('metodos', ['email'])
        ->assertJsonPath('metodo_sugerido', 'email')
        ->assertJsonPath('correo', 'enviado')
        ->assertJsonPath('vence_en_s', 600);

    expect($respuesta->json('desafio'))->toMatch('/^[0-9a-f]{64}$/')
        ->and($this->patrullero->tokens()->count())->toBe(0)
        ->and((string) $respuesta->getContent())->not->toContain($this->patrullero->email);

    Notification::assertSentToTimes($this->patrullero, CodigoDeAcceso::class, 1);
});

it('el correo se muestra enmascarado', function () {
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);
    $this->patrullero->forceFill(['email' => 'patrulla.norte@municipalidadgraneros.cl'])->save();

    ($this->ingresar)(['email' => 'patrulla.norte@municipalidadgraneros.cl'])
        ->assertStatus(202)
        ->assertJsonPath('correo_enmascarado', 'pa•••@municipalidadgraneros.cl');
});

it('con aplicación autenticadora se sugiere esa y no sale ningún correo', function () {
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);
    $this->patrullero->forceFill(['app_authentication_secret' => app(Totp::class)->nuevoSecreto()])->save();

    ($this->ingresar)()
        ->assertStatus(202)
        ->assertJsonPath('metodos', ['totp', 'email'])
        ->assertJsonPath('metodo_sugerido', 'totp')
        ->assertJsonPath('correo', null);

    Notification::assertNothingSent();
});

it('los códigos de recuperación se ofrecen al final y la passkey nunca', function () {
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);
    $this->patrullero->forceFill(['app_authentication_secret' => app(Totp::class)->nuevoSecreto()])->save();
    app(CodigosDeRecuperacion::class)->generar($this->patrullero, 2);

    $metodos = ($this->ingresar)()->assertStatus(202)->json('metodos');

    expect($metodos)->toBe(['totp', 'email', 'recuperacion'])
        ->and($metodos)->not->toContain('passkey');
});

it('el desafío se guarda sólo como huella, sin correo ni contraseña, y cada ingreso trae uno distinto', function () {
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);

    $primero = (string) ($this->ingresar)()->json('desafio');
    $segundo = (string) ($this->ingresar)()->json('desafio');

    expect($primero)->not->toBe($segundo)
        ->and(Cache::has('terreno:desafio:'.$primero))->toBeFalse()
        ->and(Cache::has('terreno:desafio:'.hash('sha256', $primero)))->toBeTrue();

    $guardado = Cache::get('terreno:desafio:'.hash('sha256', $primero));

    expect(array_keys($guardado))->toBe(['usuario_id', 'dispositivo', 'huella_de_clave'])
        ->and($guardado['usuario_id'])->toBe($this->patrullero->id)
        ->and($guardado['dispositivo'])->toBe('app-terreno')
        ->and($guardado['huella_de_clave'])->not->toBe($this->patrullero->password)
        ->and((string) json_encode($guardado))->not->toContain($this->patrullero->email);
});

it('el desafío vence solo a los diez minutos', function () {
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);

    $desafio = (string) ($this->ingresar)()->json('desafio');
    $clave = 'terreno:desafio:'.hash('sha256', $desafio);

    $this->travel(599)->seconds();
    expect(Cache::has($clave))->toBeTrue();

    $this->travel(2)->seconds();
    expect(Cache::has($clave))->toBeFalse();
});

/*
 * El APK instalado (1.3.6) trata cualquier 2xx como «ya tengo token». Si
 * recibiera el 202 guardaría un token vacío. Por eso, encendido, quien no
 * declara conocer el segundo paso recibe el 426 que ya sabe mostrar, ANTES de
 * mirar sus credenciales: con la buena y con la mala responde lo mismo.
 */
it('encendido, la app que no conoce el segundo paso recibe el 426 de actualizar y nada más', function (array $cambios) {
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);

    $conLaBuena = ($this->ingresar)($cambios);
    $conLaMala = ($this->ingresar)($cambios + ['password' => 'la-que-no-es']);

    $conLaBuena->assertStatus(426)
        ->assertJsonPath('message', 'Esta versión de la app ya no se acepta. Actualiza la app de terreno para seguir trabajando.')
        ->assertJsonStructure(['message', 'version_minima', 'url_actualizacion']);

    expect($conLaMala->status())->toBe(426)
        ->and($conLaMala->json())->toBe($conLaBuena->json())
        ->and($this->patrullero->tokens()->count())->toBe(0);

    Notification::assertNothingSent();
})->with([
    'declara que no' => [['acepta_segundo_factor' => false]],
    'no declara nada' => [['acepta_segundo_factor' => null]],
]);

it('el 422 de credenciales malas es el mismo con el interruptor apagado y encendido, exista o no la cuenta', function () {
    $operador = User::factory()->create(['password' => bcrypt('Password123!')]);
    $operador->assignRole(Roles::OPERADOR);

    $apagado = ($this->ingresar)(['password' => 'la-que-no-es']);

    Feature::activate(DesafioDeIngreso::INTERRUPTOR);

    $encendido = ($this->ingresar)(['password' => 'la-que-no-es']);
    $inexistente = ($this->ingresar)(['email' => 'nadie@seguridad.test']);
    $noEsDeTerreno = ($this->ingresar)(['email' => $operador->email]);

    $apagado->assertStatus(422);

    expect($encendido->status())->toBe(422)
        ->and($encendido->json())->toBe($apagado->json())
        ->and($inexistente->status())->toBe(422)
        ->and($inexistente->json())->toBe($apagado->json())
        ->and($noEsDeTerreno->status())->toBe(422)
        ->and($noEsDeTerreno->json())->toBe($apagado->json());

    Notification::assertNothingSent();
});

it('encendido, tarda lo mismo con un correo que existe y con uno que no', function () {
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);

    $medir = function (string $email): float {
        // Sin limpiar, a la sexta petición el limitador responde 429 y deja de medir.
        Cache::flush();
        Feature::activate(DesafioDeIngreso::INTERRUPTOR);

        $inicio = hrtime(true);

        ($this->ingresar)(['email' => $email, 'password' => 'la-que-no-es'])->assertStatus(422);

        return (hrtime(true) - $inicio) / 1e6;
    };

    /** @param  list<float>  $muestras */
    $mediana = function (array $muestras): float {
        sort($muestras);

        return $muestras[intdiv(count($muestras), 2)];
    };

    $existentes = [];
    $inexistentes = [];

    foreach (range(1, 7) as $i) {
        $existentes[] = $medir($this->patrullero->email);
        $inexistentes[] = $medir('nadie-'.uniqid().'@seguridad.test');
    }

    expect($mediana($existentes) / $mediana($inexistentes))->toBeLessThan(
        1.05,
        'con el segundo factor encendido el ingreso volvió a delatar qué correos existen por el tiempo de respuesta',
    );
});

it('con un código vigente, volver a ingresar no manda otro correo', function () {
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);

    ($this->ingresar)()->assertJsonPath('correo', 'enviado');
    ($this->ingresar)()->assertStatus(202)->assertJsonPath('correo', 'vigente');

    Notification::assertSentToTimes($this->patrullero, CodigoDeAcceso::class, 1);
});

it('dejar vencer el código y reingresar no es un cañón de correos: tiene tope', function () {
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);
    config()->set('muni-mfa.envios_por_ventana', ['maximo' => 2, 'segundos' => 1800]);

    ($this->ingresar)()->assertJsonPath('correo', 'enviado');

    $this->travel(11)->minutes();
    ($this->ingresar)()->assertJsonPath('correo', 'enviado');

    $this->travel(11)->minutes();
    ($this->ingresar)()->assertStatus(202)->assertJsonPath('correo', 'tope');

    Notification::assertSentToTimes($this->patrullero, CodigoDeAcceso::class, 2);
});

it('un código de rescate vigente no se pisa desde la app', function () {
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);
    CodigoPendiente::generarDeRescate($this->patrullero);

    $antes = DB::table('users')->where('id', $this->patrullero->id)->value('two_factor_code');

    ($this->ingresar)()->assertStatus(202)->assertJsonPath('correo', 'rescate');

    expect(DB::table('users')->where('id', $this->patrullero->id)->value('two_factor_code'))->toBe($antes);
    Notification::assertNothingSent();
});

it('Octane: las clases nuevas no guardan estado estático entre peticiones', function () {
    foreach ([DesafioDeIngreso::class, CodigoDeTerrenoPorCorreo::class] as $clase) {
        $estaticasPropias = array_filter(
            (new ReflectionClass($clase))->getProperties(),
            fn (ReflectionProperty $propiedad): bool => $propiedad->isStatic() && $propiedad->getDeclaringClass()->getName() === $clase,
        );

        expect($estaticasPropias)->toBe([], "{$clase} guarda estado estático entre peticiones");
    }
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" segundo-factor-apk 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/SegundoFactorDeTerreno/IngresoEnDosPasosTest.php'
```

Esperado: falla (las clases no existen).

**Paso 3 — `config/features.php`:** agregar al final del arreglo, después de la entrada `'modo-demostracion' => false,`:

```php
    // Segundo factor al ingresar a la app de terreno (APK). Nace APAGADO:
    // apagado, `POST /api/terreno/token` entrega el token con correo y
    // contraseña, como siempre. Encendido, ese paso responde 202 con un
    // desafío y el token sale recién en `POST /api/terreno/token/verificar`,
    // con un código de la aplicación autenticadora, del correo o de
    // recuperación. Una app que no conoce el segundo paso recibe el 426 de
    // «actualiza la app». NO se enciende antes de que toda la flota tenga un
    // APK que lo conozca (docs/DESPLIEGUE.md, «Segundo factor en la app de
    // terreno»). Se administra desde el panel («Interruptores del sistema»).
    'segundo-factor-de-terreno' => false,
```

**Paso 4 — `app/Support/Interruptores/InterruptoresAdministrables.php`:** dentro de `$interruptores = [ ... ]`, después de la entrada de `grabacion-de-terreno`:

```php
            new InterruptorAdministrable(
                clave: 'segundo-factor-de-terreno',
                nombre: 'Segundo factor en la app de terreno',
                descripcion: 'Exige un segundo paso al ingresar a la app de terreno: después del correo y la contraseña, un código de la aplicación autenticadora, del correo o de recuperación. Apagado, la app entra solo con correo y contraseña.',
                avisoLegal: 'Confirma que todos los teléfonos tienen instalada una versión de la app que conoce el segundo factor. Una app anterior recibirá el aviso de actualizar y no podrá ingresar.',
                consecuenciaAlApagar: 'La app de terreno vuelve a entrar solo con correo y contraseña. Las sesiones ya abiertas en los teléfonos no cambian.',
            ),
```

No se toca nada más de ese archivo. `avisoLegal` es el texto de la casilla que el panel obliga a marcar al ENCENDER (`InterruptorAdministrable.php:10-11`): acá se usa para que nadie lo encienda sin confirmar que la flota está al día.

Riesgo conocido de la Tarea 2, para tenerlo presente desde ahora: `Totp::verificar()` termina en `AppAuthentication::verifyCode()`, que llama a `Filament::auth()->user()` aunque reciba el secreto por argumento (`AppAuthentication.php:178-181`). En una petición de API sin sesión eso devuelve `null` y no se usa. Si en `<<BASE>>` lanzara una excepción, el caso «con el código de la aplicación autenticadora emite el token» lo delata: se escribe `bloqueo.md` con el error literal y no se rodea el paquete.

**Paso 5 — `app/Http/Middleware/ExigirVersionMinimaDeTerreno.php`:** agregar `use Illuminate\Http\JsonResponse;` y reemplazar el `return response()->json([...], Response::HTTP_UPGRADE_REQUIRED);` del final de `handle()` por `return self::respuestaDeActualizar();`. Agregar el método (antes de `versionDeclarada()`), conservando dentro el comentario de `url_actualizacion` que ya existe:

```php
    /**
     * El 426 «actualiza la app», en un solo lugar.
     *
     * Lo usa también `TokenTerrenoController` cuando el segundo factor está
     * exigido y la app no declara conocerlo: el APK viejo ya sabe pintar esta
     * respuesta, y no sabría qué hacer con un 202.
     */
    public static function respuestaDeActualizar(): JsonResponse
    {
        return response()->json([
            'message' => 'Esta versión de la app ya no se acepta. Actualiza la app de terreno para seguir trabajando.',
            'version_minima' => (int) config('despacho.terreno_version_minima', 0),
            // Dónde puede la app preguntar qué versión hay: sin esto, el 426
            // dice «actualízate» sin decir a quién.
            'url_actualizacion' => route('api.terreno.version'),
        ], Response::HTTP_UPGRADE_REQUIRED);
    }
```

El cuerpo es idéntico al de hoy (`version_minima` vale lo mismo que `$minima`): `tests/Feature/VersionMinimaDeTerrenoTest.php` no cambia.

**Paso 6 — `app/Support/Terreno/DesafioDeIngreso.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Terreno;

use App\Models\User;
use App\Support\Roles;
use Illuminate\Support\Facades\Cache;
use Muni\Mfa\Contratos\MetodoMfa;
use Muni\Mfa\Support\SelectorDeMetodos;
use Muni\Mfa\Support\Topes\ContadorDeIntentos;

/**
 * El desafío del ingreso en dos pasos de la app de terreno.
 *
 * Quien acierta la contraseña no recibe un token: recibe este identificador,
 * y con él más un segundo factor recién obtiene el token.
 *
 * - Es un secreto aleatorio de 32 bytes. En la caché se guarda bajo su SHA-256:
 *   quien lea Redis no obtiene un desafío que pueda presentar.
 * - Vale diez minutos, sirve una vez y aguanta cinco intentos.
 * - Guarda la cuenta, el nombre de dispositivo que lo abrió y una huella de la
 *   contraseña vigente. Si la contraseña cambia, la cuenta pierde el rol o se
 *   desvincula, el desafío deja de valer: no hace falta buscarlo para borrarlo.
 * - No guarda el correo, el código ni nada que identifique a la persona más
 *   allá del id (Ley 21.719: minimización).
 *
 * La ligadura al dispositivo es débil y se sabe: la app manda siempre el mismo
 * nombre. Sólo impide emitir el token con otro nombre que el que abrió el
 * desafío. Lo que protege el segundo paso es el secreto.
 *
 * Sin estado: bajo Octane se resuelve en cada petición.
 */
final class DesafioDeIngreso
{
    public const INTERRUPTOR = 'segundo-factor-de-terreno';

    public const VIGENCIA_SEGUNDOS = 600;

    public const INTENTOS = 5;

    /** Los métodos que la app sabe pedir. La passkey necesita un navegador. */
    public const METODOS = ['totp', 'email', 'recuperacion'];

    private const PREFIJO = 'terreno:desafio:';

    public function __construct(private readonly ContadorDeIntentos $contador) {}

    /**
     * Abre un desafío y devuelve su identificador en claro. Es la única vez
     * que existe fuera de la respuesta al teléfono.
     */
    public function crear(User $usuario, string $dispositivo): string
    {
        $identificador = bin2hex(random_bytes(32));

        Cache::put(self::clave($identificador), [
            'usuario_id' => $usuario->id,
            'dispositivo' => $dispositivo,
            'huella_de_clave' => self::huellaDeClave($usuario),
        ], self::VIGENCIA_SEGUNDOS);

        return $identificador;
    }

    /**
     * La cuenta dueña del desafío, o null si no existe, venció, lo presenta
     * otro dispositivo o la cuenta ya no es la que lo abrió.
     */
    public function resolver(string $identificador, string $dispositivo): ?User
    {
        if (preg_match('/^[0-9a-f]{64}$/D', $identificador) !== 1) {
            return null;
        }

        $guardado = Cache::get(self::clave($identificador));

        if (! is_array($guardado)) {
            return null;
        }

        $id = $guardado['usuario_id'] ?? null;
        $delDispositivo = $guardado['dispositivo'] ?? null;
        $huella = $guardado['huella_de_clave'] ?? null;

        if (! is_int($id) || ! is_string($delDispositivo) || ! is_string($huella)) {
            return null;
        }

        // Otro nombre de dispositivo: no es de quien pregunta. No se consume:
        // el que lo abrió todavía puede usarlo.
        if (! hash_equals($delDispositivo, $dispositivo)) {
            return null;
        }

        // `vigentes()`: una cuenta desvinculada no completa un ingreso a medias.
        $usuario = User::query()->vigentes()->whereKey($id)->first();

        if (
            ! $usuario instanceof User
            || ! $usuario->hasRole(Roles::PATRULLERO)
            || ! hash_equals($huella, self::huellaDeClave($usuario))
        ) {
            $this->consumir($identificador);

            return null;
        }

        return $usuario;
    }

    /**
     * Cuenta un intento contra ESTE desafío. `false` cuando ya no quedan: el
     * desafío se consume y hay que volver a poner la contraseña.
     */
    public function contarIntento(string $identificador): bool
    {
        if ($this->contador->incrementar(self::claveDeIntentos($identificador), self::VIGENCIA_SEGUNDOS) > self::INTENTOS) {
            $this->consumir($identificador);

            return false;
        }

        return true;
    }

    /** Un desafío usado, vencido o agotado no vuelve a servir. */
    public function consumir(string $identificador): void
    {
        Cache::forget(self::clave($identificador));
        $this->contador->limpiar(self::claveDeIntentos($identificador));
    }

    /** Lo único del identificador que se guarda o se usa como llave. */
    public static function huella(string $identificador): string
    {
        return hash('sha256', $identificador);
    }

    /**
     * Los métodos que ESTA cuenta puede usar desde la app, del más fuerte al
     * más débil y con el de recuperación al final (el orden del paquete).
     *
     * @return list<string>
     */
    public static function metodosPara(User $usuario): array
    {
        $ids = array_map(
            static fn (MetodoMfa $metodo): string => $metodo->id(),
            app(SelectorDeMetodos::class)->disponibles($usuario),
        );

        return array_values(array_filter($ids, static fn (string $id): bool => in_array($id, self::METODOS, true)));
    }

    private static function clave(string $identificador): string
    {
        return self::PREFIJO.self::huella($identificador);
    }

    private static function claveDeIntentos(string $identificador): string
    {
        return 'terreno-desafio:'.self::huella($identificador);
    }

    /**
     * HMAC del hash de la contraseña con la APP_KEY: cambia cuando cambia la
     * contraseña y no sirve para atacar el hash si alguien lee la caché.
     */
    private static function huellaDeClave(User $usuario): string
    {
        return hash_hmac('sha256', 'terreno-desafio:'.$usuario->id.':'.$usuario->password, (string) config('app.key'));
    }
}
```

**Paso 7 — `app/Support/Terreno/CodigoDeTerrenoPorCorreo.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Terreno;

use App\Models\User;
use Exception;
use Illuminate\Support\Facades\Notification;
use Muni\Mfa\Notifications\CodigoDeAcceso;
use Muni\Mfa\Support\CodigoPendiente;
use Muni\Mfa\Support\Topes\ContadorDeIntentos;

/**
 * El código por correo del ingreso a la app de terreno.
 *
 * Es el MISMO código del panel (`users.two_factor_code`, sólo su huella) y los
 * MISMOS topes, con las mismas llaves (`mfa-envio:{id}`, `mfa-reenvio:{id}`):
 * quien tenga la contraseña de otro no consigue más correos ni más intentos por
 * probar desde la app además del navegador.
 *
 * Replica, sin sesión, lo que hace `Muni\Mfa\Livewire\VerificarMfa`
 * (`prepararCorreo()`, `reenviar()`, `generarYEnviarCodigo()`).
 *
 * Sin estado: bajo Octane se resuelve en cada petición.
 */
final class CodigoDeTerrenoPorCorreo
{
    public const ENVIADO = 'enviado';

    public const VIGENTE = 'vigente';

    public const TOPE = 'tope';

    public const FALLO = 'fallo';

    public const RESCATE = 'rescate';

    public function __construct(private readonly ContadorDeIntentos $contador) {}

    /**
     * Al abrir el desafío o al elegir el correo: reutiliza el código vigente o
     * manda uno nuevo, dentro del tope de «recarga» (`envios_por_ventana`).
     * Sin ese tope, dejar vencer el código y volver a ingresar sería un cañón
     * de correos contra la casilla de la persona.
     *
     * @return array{estado: string, espera_s: int}
     */
    public function preparar(User $usuario): array
    {
        // Un rescate vigente no se reemplaza desde ningún lado: se usa en el panel.
        if (CodigoPendiente::esDeRescate($usuario)) {
            return self::resultado(self::RESCATE);
        }

        if (CodigoPendiente::estaVigente($usuario)) {
            return self::resultado(self::VIGENTE);
        }

        $clave = 'mfa-envio:'.$usuario->id;
        [$maximo, $segundos] = self::tope('envios_por_ventana', 5, 1800);

        // Contar primero y decidir con lo que devuelve: comprobar y luego
        // contar deja pasar a varias peticiones paralelas.
        if ($this->contador->incrementar($clave, $segundos) > $maximo) {
            return self::resultado(self::TOPE, $this->contador->segundosRestantes($clave));
        }

        return self::resultado($this->generarYEnviar($usuario) ? self::ENVIADO : self::FALLO);
    }

    /**
     * «Enviar otro código», pedido a propósito: invalida el anterior. Tope por
     * CUENTA (`reenvios`), no por IP: la IP es la del CGNAT.
     *
     * @return array{estado: string, espera_s: int}
     */
    public function reenviar(User $usuario): array
    {
        if (CodigoPendiente::esDeRescate($usuario)) {
            return self::resultado(self::RESCATE);
        }

        $clave = 'mfa-reenvio:'.$usuario->id;
        [$maximo, $segundos] = self::tope('reenvios', 3, 300);

        if ($this->contador->incrementar($clave, $segundos) > $maximo) {
            return self::resultado(self::TOPE, $this->contador->segundosRestantes($clave));
        }

        return self::resultado($this->generarYEnviar($usuario) ? self::ENVIADO : self::FALLO);
    }

    /** «patrulla@…» → «pa•••@dominio»: reconocible sin exhibir la casilla. */
    public static function enmascarar(string $correo): ?string
    {
        if (! str_contains($correo, '@')) {
            return null;
        }

        [$local, $dominio] = explode('@', $correo, 2);

        $visible = mb_substr($local, 0, min(2, max(1, mb_strlen($local) - 1)));

        return $visible.str_repeat('•', 3).'@'.$dominio;
    }

    /**
     * Genera, guarda sólo la huella y encola el correo. Si no se pudo encolar,
     * el código nuevo (que nadie recibió) se descarta y, si había uno vigente,
     * vuelve a valer. El deshacer es un UPDATE condicionado a que la fila siga
     * con la huella que escribió ESTA petición.
     */
    private function generarYEnviar(User $usuario): bool
    {
        $anteriorVigente = CodigoPendiente::estaVigente($usuario);
        $huellaAnterior = $usuario->getRawOriginal('two_factor_code');
        $venceAnterior = $usuario->getRawOriginal('two_factor_expires_at');

        $codigo = CodigoPendiente::generar($usuario);
        $huellaNueva = $usuario->getRawOriginal('two_factor_code');

        try {
            Notification::send($usuario, new CodigoDeAcceso($codigo));
        } catch (Exception $error) {
            report($error);

            User::query()
                ->whereKey($usuario->id)
                ->where('two_factor_code', $huellaNueva)
                ->update($anteriorVigente
                    ? ['two_factor_code' => $huellaAnterior, 'two_factor_expires_at' => $venceAnterior]
                    : ['two_factor_code' => null, 'two_factor_expires_at' => null]);

            $usuario->refresh();

            return false;
        }

        return true;
    }

    /**
     * @return array{estado: string, espera_s: int}
     */
    private static function resultado(string $estado, int $espera = 0): array
    {
        return ['estado' => $estado, 'espera_s' => max(0, $espera)];
    }

    /**
     * Un tope de `config/muni-mfa.php` como [máximo, segundos], con valores
     * sanos si la configuración viene rota.
     *
     * @return array{0: int, 1: int}
     */
    private static function tope(string $nombre, int $maximo, int $segundos): array
    {
        $tope = config('muni-mfa.'.$nombre);
        $tope = is_array($tope) ? $tope : [];

        return [
            max(1, (int) ($tope['maximo'] ?? $maximo)),
            max(1, (int) ($tope['segundos'] ?? $segundos)),
        ];
    }
}
```

**Paso 8 — `app/Http/Controllers/Api/TokenTerrenoController.php`:**

a) Imports: agregar, en orden alfabético, `use App\Http\Middleware\ExigirVersionMinimaDeTerreno;`, `use App\Support\Terreno\CodigoDeTerrenoPorCorreo;`, `use App\Support\Terreno\DesafioDeIngreso;`, `use Laravel\Pennant\Feature;` y `use Symfony\Component\HttpFoundation\Response;`.

b) Docblock de la clase: reemplazar el párrafo que empieza con «NO exige MFA a propósito:» (hasta «-solo sus propios incidentes-.») por:

```php
 * EL SEGUNDO FACTOR va por el interruptor `segundo-factor-de-terreno`. Apagado,
 * la contraseña entrega el token (como siempre). Encendido, este paso responde
 * 202 con un desafío opaco y SIN token; el token sale recién en
 * `SegundoFactorDeTerrenoController::verificar()`, con un código de la
 * aplicación autenticadora, del correo o de recuperación. Se pide una vez por
 * ingreso: el token dura 30 días, así que no hay «recordar este teléfono».
 * Una app que no declara `acepta_segundo_factor` recibe el 426 de actualizar:
 * el APK anterior trataría un 202 como un ingreso logrado.
```

c) Firma y validación: cambiar la firma a

```php
    public function __invoke(Request $request, Timebox $timebox, DesafioDeIngreso $desafios, CodigoDeTerrenoPorCorreo $correo): JsonResponse
```

y agregar al arreglo de `validate()` la regla `'acepta_segundo_factor' => ['sometimes', 'nullable', 'boolean'],`.

d) Inmediatamente DESPUÉS del `validate()` y ANTES del comentario «Todo el chequeo dentro del `Timebox`», insertar:

```php
        $exigido = Feature::active(DesafioDeIngreso::INTERRUPTOR);

        /*
         * La app que no conoce el segundo paso no puede recibir un 202: lo
         * guardaría como token. Recibe el 426 que ya sabe mostrar. Va ANTES de
         * mirar las credenciales: responde igual con la buena y con la mala, así
         * que no confirma nada de la cuenta. El campo lo escribe el cliente, pero
         * sólo elige entre este 426 y el 202: ninguno entrega un token.
         */
        if ($exigido && ! $request->boolean('acepta_segundo_factor')) {
            return ExigirVersionMinimaDeTerreno::respuestaDeActualizar();
        }
```

e) Reemplazar TODO lo que hoy va desde el comentario «Un token vivo por NOMBRE de dispositivo» hasta la llave `}` que cierra `__invoke()`, **incluida esa llave** (`TokenTerrenoController.php:104-122`), por el bloque siguiente. El bloque termina con la llave que cierra el método nuevo `respuestaConToken()`:

```php
        if (! $exigido) {
            return self::respuestaConToken($usuario, $datos['dispositivo']);
        }

        // Sólo ahora, con la contraseña acertada, se dice qué métodos tiene la
        // cuenta: antes sería un oráculo de quién tiene autenticador.
        $metodos = DesafioDeIngreso::metodosPara($usuario);

        if ($metodos === []) {
            return response()->json([
                'message' => 'Tu cuenta no tiene un método de verificación que la app pueda usar. Regístralo en el panel web, en «Métodos de verificación».',
                'codigo_de_error' => 'sin_metodo',
            ], Response::HTTP_CONFLICT);
        }

        $sugerido = $metodos[0];

        // Sólo el correo manda un correo: quien usa su autenticador no espera uno.
        $envio = $sugerido === 'email' ? $correo->preparar($usuario) : null;

        return response()->json([
            'desafio' => $desafios->crear($usuario, $datos['dispositivo']),
            'metodos' => $metodos,
            'metodo_sugerido' => $sugerido,
            'correo_enmascarado' => CodigoDeTerrenoPorCorreo::enmascarar($usuario->email),
            'correo' => $envio['estado'] ?? null,
            'vence_en_s' => DesafioDeIngreso::VIGENCIA_SEGUNDOS,
        ], Response::HTTP_ACCEPTED);
    }

    /**
     * Emite el token de la app. Es la emisión de siempre, en un solo lugar: la
     * usan el ingreso de un paso (interruptor apagado) y el segundo paso.
     */
    public static function respuestaConToken(User $usuario, string $dispositivo): JsonResponse
    {
        // Un token vivo por NOMBRE de dispositivo: volver a ingresar con el mismo
        // nombre reemplaza el anterior en vez de acumular credenciales que nadie
        // revisa. Como la app manda siempre `app-terreno`, en la práctica es un
        // token vivo por persona (ver el docblock de la clase).
        $usuario->tokens()->where('name', $dispositivo)->delete();

        $token = $usuario->createToken($dispositivo, ['terreno']);

        return response()->json([
            'token' => $token->plainTextToken,
            'nombre' => $usuario->name,
            // El nombre del canal privado `terreno.usuario.{id}` (avisos en vivo del
            // APK). Es el id de quien se autentica: el canal sólo lo firma si coincide.
            'usuario_id' => $usuario->id,
            // La app se instala una vez y puede apuntar a otro servidor, así que
            // no puede traer esto horneado: se lo pide a quien la autentica.
            'reverb' => self::configuracionDeReverb(),
        ]);
    }
```

Después del reemplazo, `__invoke()` termina en el `return response()->json([...], Response::HTTP_ACCEPTED);` seguido de su `}`, y a continuación viene `respuestaConToken()` completo. `anotarElRechazo()` y `configuracionDeReverb()` no se tocan. Comprobar con `php -l app/Http/Controllers/Api/TokenTerrenoController.php` que las llaves quedaron balanceadas.

**Paso 9 — candados de la lista de interruptores (se amplían, no se aflojan):**

En `tests/Feature/CambiadorDeInterruptoresTest.php`:

- Debajo de `const CLAVE_GRABACION = 'grabacion-de-terreno';` agregar `const CLAVE_SEGUNDO_FACTOR_DE_TERRENO = 'segundo-factor-de-terreno';`.
- Reemplazar el caso `it('la allowlist de hoy es exactamente grabacion-de-terreno', ...)` por:

```php
it('la allowlist de hoy es exactamente grabacion-de-terreno y segundo-factor-de-terreno', function () {
    expect(array_keys(InterruptoresAdministrables::todos()))->toBe([CLAVE_GRABACION, CLAVE_SEGUNDO_FACTOR_DE_TERRENO]);
});
```

- En el caso `it('la allowlist no expone el resto de las features', ...)`, reemplazar la línea `->reject(fn (string $clave) => $clave === CLAVE_GRABACION)` por `->reject(fn (string $clave) => in_array($clave, [CLAVE_GRABACION, CLAVE_SEGUNDO_FACTOR_DE_TERRENO], true))`.

En `tests/Feature/InterruptoresDelSistemaPaginaTest.php`, reemplazar el caso `it('muestra solo grabacion-de-terreno', ...)` por:

```php
it('muestra solo los interruptores administrables: grabación y segundo factor de terreno', function () {
    $this->actingAs($this->admin);

    livewire(InterruptoresDelSistema::class)
        ->assertSee('Grabación de voz en terreno (Dictar)')
        ->assertSee('Segundo factor en la app de terreno')
        ->assertSee('Apagado')
        ->assertDontSee('modo-demostracion')
        ->assertDontSee('patente-por-foto')
        ->assertDontSee('consola-react');
});
```

Si otro caso de esos dos archivos falla porque contaba «un solo interruptor», se escribe `bloqueo.md` con el error literal; no se le quita ninguna afirmación.

**Paso 10 — verde y vecinos:**

```bash
bash "$S/verificar.sh" segundo-factor-apk 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/SegundoFactorDeTerreno/IngresoEnDosPasosTest.php'
bash "$S/verificar.sh" segundo-factor-apk 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TokenAppTerrenoTest.php tests/Feature/VersionMinimaDeTerrenoTest.php tests/Feature/LimiteCredencialesPorCuentaTest.php tests/Feature/RegistroDeIntentosFallidosTest.php tests/Feature/CuentaDesvinculadaNoEntraTest.php tests/Feature/TokenDeTerrenoEntregaReverbDelClienteTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/MfaDelPaqueteTest.php'
bash "$S/verificar.sh" segundo-factor-apk 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Terreno/DesafioDeIngreso.php app/Support/Terreno/CodigoDeTerrenoPorCorreo.php app/Http/Controllers/Api/TokenTerrenoController.php app/Http/Middleware/ExigirVersionMinimaDeTerreno.php app/Support/Interruptores/InterruptoresAdministrables.php'
bash "$S/verificar.sh" segundo-factor-apk 1 './vendor/bin/pint --test app/Support/Terreno/DesafioDeIngreso.php app/Support/Terreno/CodigoDeTerrenoPorCorreo.php app/Http/Controllers/Api/TokenTerrenoController.php app/Http/Middleware/ExigirVersionMinimaDeTerreno.php app/Support/Interruptores/InterruptoresAdministrables.php config/features.php tests/Feature/SegundoFactorDeTerreno/IngresoEnDosPasosTest.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php'
```

Esperado: `exit=0` en los cuatro. `TokenAppTerrenoTest.php` NO se modifica: que siga en verde es la prueba de que, apagado, el comportamiento de hoy está intacto.

**Paso 11 — commit:**

```bash
git add -- tests/Feature/SegundoFactorDeTerreno/IngresoEnDosPasosTest.php app/Support/Terreno/DesafioDeIngreso.php app/Support/Terreno/CodigoDeTerrenoPorCorreo.php
git commit --only -- tests/Feature/SegundoFactorDeTerreno/IngresoEnDosPasosTest.php app/Support/Terreno/DesafioDeIngreso.php app/Support/Terreno/CodigoDeTerrenoPorCorreo.php config/features.php app/Support/Interruptores/InterruptoresAdministrables.php app/Http/Middleware/ExigirVersionMinimaDeTerreno.php app/Http/Controllers/Api/TokenTerrenoController.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php -m "feat(terreno): el ingreso de la app responde 202 con un desafío cuando el segundo factor está exigido"
```

**Aceptación:**

- Interruptor apagado: `POST /api/terreno/token` responde 200 con token, declare o no `acepta_segundo_factor`; `TokenAppTerrenoTest.php` sin tocar y en verde.
- Encendido y con credenciales buenas: 202, sin `token`, con `desafio` de 64 hexadecimales, `metodos`, `metodo_sugerido`, `correo_enmascarado`; ningún token creado.
- El desafío existe en la caché sólo bajo su SHA-256 y vence a los 600 segundos.
- Encendido y sin `acepta_segundo_factor`: 426 idéntico con contraseña buena o mala.
- El 422 de credenciales malas es idéntico apagado y encendido, exista o no la cuenta; la razón de tiempos sigue bajo 1,05.

## Tarea 2: el segundo paso (verificar y reenviar), con topes por cuenta, auditoría y un solo uso

**Archivos:**

- Nuevo: `tests/Feature/SegundoFactorDeTerreno/VerificarSegundoFactorTest.php`
- Nuevo: `tests/Feature/SegundoFactorDeTerreno/ReenviarCodigoDeTerrenoTest.php`
- Nuevo: `app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php`
- Modificar: `routes/api.php` (dos rutas)
- Modificar: `app/Providers/AppServiceProvider.php` (un limitador)

**Contrato:**

- `POST /api/terreno/token/verificar` (`api.terreno.token.verificar`), cuerpo `{ desafio, dispositivo, metodo, codigo }`. 200 = el mismo cuerpo que hoy entrega el ingreso (`token`, `nombre`, `usuario_id`, `reverb`).
- `POST /api/terreno/token/reenviar` (`api.terreno.token.reenviar`), cuerpo `{ desafio, dispositivo, solo_si_falta? }`. 200 = `{ correo, correo_enmascarado }`.
- Las dos llevan `ExigirVersionMinimaDeTerreno` y `throttle:terreno-segundo-factor`. **No llevan `auth:sanctum` ni `mfa`** (todavía no hay token ni sesión): agregarlos rompería el flujo y pondría en rojo `MfaDelPaqueteTest`.
- Rechazos propios, siempre con `message` en español y `codigo_de_error`:
  - 422 `desafio_vencido` — no existe, venció, ya se usó, es de otro dispositivo, se agotaron sus 5 intentos o la cuenta cambió. Una sola respuesta para todos: no dice cuál.
  - 422 `codigo_incorrecto`, 422 `codigo_anulado`, 422 `metodo_no_disponible`, 422 `rescate_pendiente`.
  - 429 `demasiados_intentos` y `demasiados_intentos_hoy` (bloqueo por cuenta), 429 `tope_de_envios`, 429 `en_curso`; con `reintentar_en_s` y cabecera `Retry-After`.
- Orden de las comprobaciones en `verificar` (el mismo del paquete: los topes ANTES de la credencial):
  1. Cerrojo por desafío (dos peticiones a la vez no emiten dos tokens).
  2. Desafío válido para ese dispositivo y esa cuenta (si no, `desafio_vencido`; **no** toca contadores de cuenta).
  3. Intentos del desafío (5).
  4. Rescate pendiente (sólo método `email`): no compara ni gasta.
  5. Tope por minuto de la cuenta (`mfa:{id}`), luego tope diario (`mfa-dia:{id}`).
  6. Método disponible para la cuenta.
  7. Sólo correo: forma del código y fallos por código (`mfa-fallos:{id}`).
  8. La credencial. Si acierta: limpia el tope del minuto (no el diario), limpia el código de correo, consume el desafío, audita y emite el token.
- Auditoría: `Auditoria::registrar('mfa.verificado' | 'mfa.fallido', $usuario, ['metodo' => ..., 'motivo' => ..., 'via' => 'terreno'])`. Queda en `activity_log`, canal `mfa`. Nunca el código, el desafío ni el nombre del dispositivo.

**Paso 1 — los tests, completos.**

Crear `tests/Feature/SegundoFactorDeTerreno/VerificarSegundoFactorTest.php`:

```php
<?php

declare(strict_types=1);

use App\Http\Middleware\ExigirVersionMinimaDeTerreno;
use App\Models\User;
use App\Support\Roles;
use App\Support\Terreno\DesafioDeIngreso;
use Database\Seeders\RolesSeeder;
use Filament\Auth\MultiFactor\App\AppAuthentication;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Facades\Route;
use Laravel\Pennant\Feature;
use Laravel\Sanctum\PersonalAccessToken;
use Muni\Mfa\Metodos\Totp;
use Muni\Mfa\Support\CodigoPendiente;
use Muni\Mfa\Support\CodigosDeRecuperacion;
use Spatie\Activitylog\Models\Activity;

uses(RefreshDatabase::class);

/*
 * El segundo paso del ingreso de la app de terreno: con el desafío del primer
 * paso y un código válido recién se emite el token.
 *
 * Lo que este archivo cobra: que el token nace con la habilidad `terreno` y
 * nada más; que los topes son por CUENTA (la IP es el CGNAT) y se cuentan antes
 * de comprobar; que el desafío sirve una vez, diez minutos, cinco intentos y
 * sólo al dispositivo que lo abrió; que cambiar la contraseña lo mata; y que
 * sin la contraseña nadie puede gastar el presupuesto de otra persona.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    Notification::fake();
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);

    $this->patrullero = User::factory()->create(['password' => bcrypt('Password123!')]);
    $this->patrullero->assignRole(Roles::PATRULLERO);
    // Secreto aleatorio en cada corrida: la fuente no guarda una semilla TOTP.
    $this->patrullero->forceFill(['app_authentication_secret' => app(Totp::class)->nuevoSecreto()])->save();

    $this->abrir = function (string $dispositivo = 'app-terreno'): string {
        return (string) $this->postJson('/api/terreno/token', [
            'email' => $this->patrullero->email,
            'password' => 'Password123!',
            'dispositivo' => $dispositivo,
            'acepta_segundo_factor' => true,
        ])->assertStatus(202)->json('desafio');
    };

    $this->verificar = function (string $desafio, string $metodo, string $codigo, string $dispositivo = 'app-terreno') {
        return $this->postJson('/api/terreno/token/verificar', [
            'desafio' => $desafio,
            'dispositivo' => $dispositivo,
            'metodo' => $metodo,
            'codigo' => $codigo,
        ]);
    };

    $this->totp = fn (): string => AppAuthentication::make()->getCurrentCode(
        $this->patrullero,
        (string) $this->patrullero->getAppAuthenticationSecret(),
    );

    // Un código de seis dígitos que seguro NO es el vigente.
    $this->totpMalo = function (): string {
        $bueno = ($this->totp)();

        return $bueno === '000000' ? '111111' : '000000';
    };
});

it('con el código de la aplicación autenticadora emite el token de terreno, y sólo de terreno', function () {
    $desafio = ($this->abrir)();

    $respuesta = ($this->verificar)($desafio, 'totp', ($this->totp)());

    $respuesta->assertOk()
        ->assertJsonStructure(['token', 'nombre', 'usuario_id', 'reverb'])
        ->assertJsonPath('usuario_id', $this->patrullero->id);

    $token = PersonalAccessToken::findToken((string) $respuesta->json('token'));

    expect($token)->not->toBeNull()
        ->and($token->abilities)->toBe(['terreno'])
        ->and($token->name)->toBe('app-terreno')
        ->and($token->tokenable_id)->toBe($this->patrullero->id)
        ->and($this->patrullero->tokens()->count())->toBe(1);
});

it('deja constancia del ingreso verificado, sin el código, el desafío ni el dispositivo', function () {
    $desafio = ($this->abrir)();
    $codigo = ($this->totp)();

    ($this->verificar)($desafio, 'totp', $codigo)->assertOk();

    $actividad = Activity::query()->where('log_name', 'mfa')->where('event', 'mfa.verificado')->latest('id')->first();

    expect($actividad)->not->toBeNull()
        ->and($actividad->subject_id)->toBe($this->patrullero->id)
        ->and($actividad->properties['metodo'])->toBe('totp')
        ->and($actividad->properties['via'])->toBe('terreno');

    $todo = (string) json_encode($actividad->properties);

    expect($todo)->not->toContain($codigo)
        ->and($todo)->not->toContain($desafio)
        ->and($todo)->not->toContain('app-terreno');
});

it('con el código que llegó por correo emite el token y ese código no vuelve a servir', function () {
    $desafio = ($this->abrir)();
    $codigo = CodigoPendiente::generar($this->patrullero);

    ($this->verificar)($desafio, 'email', $codigo)->assertOk()->assertJsonStructure(['token']);

    expect(DB::table('users')->where('id', $this->patrullero->id)->value('two_factor_code'))->toBeNull();
});

it('con un código de recuperación emite el token, y ese código sirve una sola vez', function () {
    $codigos = app(CodigosDeRecuperacion::class)->generar($this->patrullero, 2);

    ($this->verificar)(($this->abrir)(), 'recuperacion', $codigos[0])->assertOk();

    ($this->verificar)(($this->abrir)(), 'recuperacion', $codigos[0])
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'codigo_incorrecto');
});

it('un código malo no entrega token, lo dice en texto y deja constancia; el desafío sigue sirviendo', function () {
    $desafio = ($this->abrir)();

    ($this->verificar)($desafio, 'totp', ($this->totpMalo)())
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'codigo_incorrecto')
        ->assertJsonMissingPath('token');

    expect($this->patrullero->tokens()->count())->toBe(0)
        ->and(Activity::query()->where('log_name', 'mfa')->where('event', 'mfa.fallido')->count())->toBe(1);

    ($this->verificar)($desafio, 'totp', ($this->totp)())->assertOk();
});

/*
 * El bloqueo es por CUENTA y no por IP: en terreno la IP es la del CGNAT de la
 * operadora y la comparten todos los teléfonos.
 */
it('cinco códigos malos agotan el desafío y bloquean la cuenta: ni el código bueno entra hasta que pase el minuto', function () {
    $desafio = ($this->abrir)();

    foreach (range(1, 5) as $i) {
        ($this->verificar)($desafio, 'totp', ($this->totpMalo)())
            ->assertStatus(422)
            ->assertJsonPath('codigo_de_error', 'codigo_incorrecto');
    }

    // El sexto ya no llega a comprobar nada: el desafío se agotó.
    ($this->verificar)($desafio, 'totp', ($this->totp)())
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'desafio_vencido');

    // Con un desafío nuevo y el código BUENO: la cuenta sigue bloqueada.
    $bloqueado = ($this->verificar)(($this->abrir)(), 'totp', ($this->totp)());

    $bloqueado->assertStatus(429)
        ->assertJsonPath('codigo_de_error', 'demasiados_intentos')
        ->assertHeader('Retry-After');

    expect($bloqueado->json('reintentar_en_s'))->toBeGreaterThan(0)
        ->and($this->patrullero->tokens()->count())->toBe(0)
        ->and(Activity::query()->where('log_name', 'mfa')->where('properties->motivo', 'demasiados_intentos')->count())->toBe(1);

    $this->travel(61)->seconds();

    ($this->verificar)(($this->abrir)(), 'totp', ($this->totp)())->assertOk();
});

it('el tope diario de la cuenta también vale en la app, y acertar no lo devuelve', function () {
    config()->set('muni-mfa.intentos_por_dia', ['maximo' => 3, 'segundos' => 86400]);

    $desafio = ($this->abrir)();

    foreach (range(1, 3) as $i) {
        ($this->verificar)($desafio, 'totp', ($this->totpMalo)())->assertStatus(422);
    }

    ($this->verificar)($desafio, 'totp', ($this->totp)())
        ->assertStatus(429)
        ->assertJsonPath('codigo_de_error', 'demasiados_intentos_hoy');

    expect($this->patrullero->tokens()->count())->toBe(0);
});

it('el desafío vencido no sirve aunque el código sea bueno', function () {
    $desafio = ($this->abrir)();

    $this->travel(601)->seconds();

    ($this->verificar)($desafio, 'totp', ($this->totp)())
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'desafio_vencido');

    expect($this->patrullero->tokens()->count())->toBe(0);
});

it('el desafío sirve una sola vez', function () {
    $desafio = ($this->abrir)();

    ($this->verificar)($desafio, 'totp', ($this->totp)())->assertOk();

    ($this->verificar)($desafio, 'totp', ($this->totp)())
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'desafio_vencido');

    expect($this->patrullero->tokens()->count())->toBe(1)
        ->and(Cache::has('terreno:desafio:'.hash('sha256', $desafio)))->toBeFalse();
});

it('el desafío de un dispositivo no sirve desde otro, y al suyo le sigue sirviendo', function () {
    $desafio = ($this->abrir)('app-terreno');

    ($this->verificar)($desafio, 'totp', ($this->totp)(), 'otro-telefono')
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'desafio_vencido');

    expect($this->patrullero->tokens()->count())->toBe(0);

    ($this->verificar)($desafio, 'totp', ($this->totp)(), 'app-terreno')->assertOk();

    expect($this->patrullero->tokens()->pluck('name')->all())->toBe(['app-terreno']);
});

/*
 * Sin la contraseña no hay desafío, y sin desafío no se toca ningún contador
 * de la cuenta: nadie puede dejar a un patrullero bloqueado desde afuera.
 */
it('un desafío inventado responde lo mismo que uno vencido y no gasta nada de ninguna cuenta', function () {
    ($this->verificar)(str_repeat('ab', 32), 'totp', ($this->totp)())
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'desafio_vencido');

    expect(RateLimiter::attempts(CodigoPendiente::claveDeIntentosPorMinuto($this->patrullero)))->toBe(0)
        ->and(RateLimiter::attempts(CodigoPendiente::claveDeIntentosDelDia($this->patrullero)))->toBe(0)
        ->and(Activity::query()->where('log_name', 'mfa')->count())->toBe(0);
});

it('cambiar la contraseña mata el desafío pendiente', function () {
    $desafio = ($this->abrir)();

    $this->patrullero->forceFill(['password' => bcrypt('Otra-Clave-456!')])->save();

    ($this->verificar)($desafio, 'totp', ($this->totp)())
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'desafio_vencido');

    expect($this->patrullero->tokens()->count())->toBe(0)
        ->and(Cache::has('terreno:desafio:'.hash('sha256', $desafio)))->toBeFalse();
});

it('perder el rol o quedar desvinculada también lo mata', function (string $caso) {
    $desafio = ($this->abrir)();

    if ($caso === 'sin rol') {
        $this->patrullero->removeRole(Roles::PATRULLERO);
    } else {
        $this->patrullero->forceFill(['desvinculado_en' => now()])->save();
    }

    ($this->verificar)($desafio, 'totp', ($this->totp)())
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'desafio_vencido');

    expect($this->patrullero->tokens()->count())->toBe(0);
})->with(['sin rol', 'desvinculada']);

it('un método que la cuenta no tiene no se puede usar, y la passkey no existe en la app', function () {
    $desafio = ($this->abrir)();

    // Esta cuenta no tiene códigos de recuperación emitidos.
    ($this->verificar)($desafio, 'recuperacion', 'ABCD-EFGH')
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'metodo_no_disponible');

    ($this->verificar)($desafio, 'passkey', '{}')
        ->assertStatus(422)
        ->assertJsonValidationErrors(['metodo']);

    expect($this->patrullero->tokens()->count())->toBe(0);
});

it('un código de correo se anula tras los fallos permitidos y hay que pedir otro', function () {
    config()->set('muni-mfa.fallos_por_codigo', 2);

    $desafio = ($this->abrir)();
    $codigo = CodigoPendiente::generar($this->patrullero);
    $malo = $codigo === '111111' ? '222222' : '111111';

    ($this->verificar)($desafio, 'email', $malo)->assertStatus(422)->assertJsonPath('codigo_de_error', 'codigo_incorrecto');
    ($this->verificar)($desafio, 'email', $malo)->assertStatus(422)->assertJsonPath('codigo_de_error', 'codigo_incorrecto');
    ($this->verificar)($desafio, 'email', $malo)->assertStatus(422)->assertJsonPath('codigo_de_error', 'codigo_anulado');

    expect(DB::table('users')->where('id', $this->patrullero->id)->value('two_factor_code'))->toBeNull();

    // El que era bueno ya no sirve.
    ($this->verificar)($desafio, 'email', $codigo)->assertStatus(422);

    expect($this->patrullero->tokens()->count())->toBe(0);
});

it('un código de rescate no se usa desde la app: se usa en el panel', function () {
    $desafio = ($this->abrir)();
    $rescate = CodigoPendiente::generarDeRescate($this->patrullero);

    ($this->verificar)($desafio, 'email', $rescate)
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'rescate_pendiente');

    expect($this->patrullero->tokens()->count())->toBe(0)
        ->and(CodigoPendiente::esDeRescate($this->patrullero->fresh()))->toBeTrue();
});

it('las rutas del segundo paso no llevan token ni sesión, y sí versión mínima y su propio límite', function () {
    foreach (['api.terreno.token.verificar', 'api.terreno.token.reenviar'] as $nombre) {
        $ruta = Route::getRoutes()->getByName($nombre);

        expect($ruta)->not->toBeNull("falta la ruta {$nombre}");

        $middleware = collect($ruta->gatherMiddleware())->map(fn ($m): string => (string) $m);

        expect($middleware->all())->toContain(ExigirVersionMinimaDeTerreno::class)
            ->and($middleware->all())->toContain('throttle:terreno-segundo-factor')
            ->and($middleware->contains(fn (string $m): bool => stripos($m, 'sanctum') !== false))->toBeFalse()
            ->and($middleware->all())->not->toContain('mfa')
            ->and($middleware->all())->not->toContain('web');
    }

    // Con `route:cache` un limitador escrito en routes/api.php no se registra.
    expect(RateLimiter::limiter('terreno-segundo-factor'))->not->toBeNull();
});

it('un APK bajo la versión mínima tampoco completa el segundo paso', function () {
    $desafio = ($this->abrir)();

    config()->set('despacho.terreno_version_minima', 10400);

    ($this->verificar)($desafio, 'totp', ($this->totp)())->assertStatus(426);

    expect($this->patrullero->tokens()->count())->toBe(0);
});

it('insistir contra un mismo desafío tiene límite propio', function () {
    $inventado = str_repeat('cd', 32);
    $ultimo = null;

    foreach (range(1, 11) as $i) {
        $ultimo = ($this->verificar)($inventado, 'totp', '123456');
    }

    expect($ultimo?->status())->toBe(429);
});
```

Crear `tests/Feature/SegundoFactorDeTerreno/ReenviarCodigoDeTerrenoTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Roles;
use App\Support\Terreno\DesafioDeIngreso;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Cache;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use Laravel\Pennant\Feature;
use Muni\Mfa\Metodos\Totp;
use Muni\Mfa\Notifications\CodigoDeAcceso;
use Muni\Mfa\Support\CodigoPendiente;

uses(RefreshDatabase::class);

/*
 * «Enviar otro código» desde la app. Sólo lo puede pedir quien tiene un desafío
 * vigente (o sea, quien acertó la contraseña), y con los mismos topes por
 * cuenta del panel: no es una manguera de correos contra la casilla de nadie.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    Notification::fake();
    Feature::activate(DesafioDeIngreso::INTERRUPTOR);

    $this->patrullero = User::factory()->create(['password' => bcrypt('Password123!')]);
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->abrir = function (): string {
        return (string) $this->postJson('/api/terreno/token', [
            'email' => $this->patrullero->email,
            'password' => 'Password123!',
            'dispositivo' => 'app-terreno',
            'acepta_segundo_factor' => true,
        ])->assertStatus(202)->json('desafio');
    };

    $this->reenviar = function (string $desafio, array $cambios = []) {
        return $this->postJson('/api/terreno/token/reenviar', array_merge([
            'desafio' => $desafio,
            'dispositivo' => 'app-terreno',
        ], $cambios));
    };

    $this->huella = fn (): ?string => DB::table('users')->where('id', $this->patrullero->id)->value('two_factor_code');
});

it('manda un código nuevo, que invalida el anterior', function () {
    $desafio = ($this->abrir)();
    $antes = ($this->huella)();

    ($this->reenviar)($desafio)
        ->assertOk()
        ->assertJsonPath('correo', 'enviado')
        ->assertJsonStructure(['correo', 'correo_enmascarado']);

    expect(($this->huella)())->not->toBe($antes);
    Notification::assertSentToTimes($this->patrullero, CodigoDeAcceso::class, 2);
});

it('tiene tope por cuenta y dice cuánto esperar', function () {
    config()->set('muni-mfa.reenvios', ['maximo' => 2, 'segundos' => 300]);

    $desafio = ($this->abrir)();

    ($this->reenviar)($desafio)->assertOk();
    ($this->reenviar)($desafio)->assertOk();

    $tope = ($this->reenviar)($desafio);

    $tope->assertStatus(429)
        ->assertJsonPath('codigo_de_error', 'tope_de_envios')
        ->assertHeader('Retry-After');

    expect($tope->json('reintentar_en_s'))->toBeGreaterThan(0);
    Notification::assertSentToTimes($this->patrullero, CodigoDeAcceso::class, 3);
});

it('al cambiar al correo con un código vigente no manda otro', function () {
    $desafio = ($this->abrir)();

    ($this->reenviar)($desafio, ['solo_si_falta' => true])->assertOk()->assertJsonPath('correo', 'vigente');

    Notification::assertSentToTimes($this->patrullero, CodigoDeAcceso::class, 1);
});

it('al cambiar al correo sin código vigente manda el primero', function () {
    // Con autenticador, el primer paso no envía correo.
    $this->patrullero->forceFill(['app_authentication_secret' => app(Totp::class)->nuevoSecreto()])->save();

    $desafio = ($this->abrir)();
    Notification::assertNothingSent();

    ($this->reenviar)($desafio, ['solo_si_falta' => true])->assertOk()->assertJsonPath('correo', 'enviado');

    Notification::assertSentToTimes($this->patrullero, CodigoDeAcceso::class, 1);
});

it('sin un desafío válido no manda nada', function () {
    ($this->abrir)();
    Notification::assertSentToTimes($this->patrullero, CodigoDeAcceso::class, 1);

    ($this->reenviar)(str_repeat('ab', 32))
        ->assertStatus(422)
        ->assertJsonPath('codigo_de_error', 'desafio_vencido');

    Notification::assertSentToTimes($this->patrullero, CodigoDeAcceso::class, 1);
});

it('pedir otro código no consume el desafío ni le gasta intentos', function () {
    $desafio = ($this->abrir)();

    ($this->reenviar)($desafio)->assertOk();

    expect(Cache::has('terreno:desafio:'.hash('sha256', $desafio)))->toBeTrue();

    $codigo = CodigoPendiente::generar($this->patrullero->fresh());

    $this->postJson('/api/terreno/token/verificar', [
        'desafio' => $desafio,
        'dispositivo' => 'app-terreno',
        'metodo' => 'email',
        'codigo' => $codigo,
    ])->assertOk()->assertJsonStructure(['token']);
});

it('un rescate vigente no se pisa pidiendo otro código', function () {
    $desafio = ($this->abrir)();
    CodigoPendiente::generarDeRescate($this->patrullero);
    $antes = ($this->huella)();

    ($this->reenviar)($desafio)->assertOk()->assertJsonPath('correo', 'rescate');

    expect(($this->huella)())->toBe($antes);
    Notification::assertSentToTimes($this->patrullero, CodigoDeAcceso::class, 1);
});

it('si el correo no se pudo encolar lo dice, y el código anterior sigue valiendo', function () {
    $desafio = ($this->abrir)();
    $antes = ($this->huella)();

    Notification::shouldReceive('send')->once()->andThrow(new RuntimeException('cola caída'));

    ($this->reenviar)($desafio)->assertOk()->assertJsonPath('correo', 'fallo');

    expect(($this->huella)())->toBe($antes)
        ->and(CodigoPendiente::estaVigente($this->patrullero->fresh()))->toBeTrue();
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" segundo-factor-apk 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/SegundoFactorDeTerreno/VerificarSegundoFactorTest.php tests/Feature/SegundoFactorDeTerreno/ReenviarCodigoDeTerrenoTest.php'
```

Esperado: falla (las rutas no existen: 404).

**Paso 3 — `app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Http\Controllers\Api;

use App\Http\Controllers\Controller;
use App\Models\User;
use App\Support\Terreno\CodigoDeTerrenoPorCorreo;
use App\Support\Terreno\DesafioDeIngreso;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Http\JsonResponse;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Cache;
use Illuminate\Validation\Rule;
use Muni\Mfa\Support\Auditoria;
use Muni\Mfa\Support\CodigoPendiente;
use Muni\Mfa\Support\SelectorDeMetodos;
use Muni\Mfa\Support\Topes\ContadorDeIntentos;
use Symfony\Component\HttpFoundation\Response;

/**
 * El segundo paso del ingreso de la app de terreno.
 *
 * Llega acá quien ya acertó la contraseña y recibió un desafío
 * (`TokenTerrenoController`). Con el desafío y un código válido recién se emite
 * el token.
 *
 * No hay sesión ni token todavía, así que no se puede usar el camino del
 * paquete (`Muni\Mfa\Support\DesafioMfa` regenera la sesión). Se REPLICA su
 * orden: los topes por cuenta se cuentan ANTES de comprobar la credencial, con
 * las mismas llaves que el panel (`mfa:{id}`, `mfa-dia:{id}`,
 * `mfa-fallos:{id}`), el diario no se limpia al acertar, y sólo se audita el
 * intento que cruza un tope.
 *
 * Los topes son por CUENTA y nunca por IP: en terreno la IP es la del CGNAT.
 * Un desafío que no existe no toca ningún contador de cuenta: sin la contraseña
 * nadie puede gastar el presupuesto de otra persona.
 *
 * Todo rechazo del desafío responde lo mismo (`desafio_vencido`): no se dice
 * si no existe, venció, ya se usó o es de otro dispositivo.
 */
final class SegundoFactorDeTerrenoController extends Controller
{
    private const VIA = 'terreno';

    public function verificar(
        Request $request,
        DesafioDeIngreso $desafios,
        ContadorDeIntentos $contador,
        SelectorDeMetodos $selector,
    ): JsonResponse {
        $request->validate([
            'desafio' => ['required', 'string', 'size:64'],
            'dispositivo' => ['required', 'string', 'max:60'],
            'metodo' => ['required', 'string', Rule::in(DesafioDeIngreso::METODOS)],
            'codigo' => ['required', 'string', 'max:32'],
        ]);

        $desafio = $request->string('desafio')->toString();

        // Una verificación a la vez por desafío: dos peticiones paralelas con
        // el mismo código de correo no pueden emitir dos tokens.
        $cerrojo = Cache::lock('terreno:desafio:cerrojo:'.DesafioDeIngreso::huella($desafio), 10);

        if (! $cerrojo->get()) {
            return self::bloqueado('Ya se está verificando este ingreso. Espera un momento.', 'en_curso', 2);
        }

        try {
            return $this->resolver(
                $desafio,
                $request->string('dispositivo')->toString(),
                $request->string('metodo')->toString(),
                $request->string('codigo')->toString(),
                $desafios,
                $contador,
                $selector,
            );
        } finally {
            $cerrojo->release();
        }
    }

    public function reenviar(Request $request, DesafioDeIngreso $desafios, CodigoDeTerrenoPorCorreo $correo): JsonResponse
    {
        $request->validate([
            'desafio' => ['required', 'string', 'size:64'],
            'dispositivo' => ['required', 'string', 'max:60'],
            'solo_si_falta' => ['sometimes', 'nullable', 'boolean'],
        ]);

        // Sólo con un desafío vigente: es la prueba de que quien pide el
        // correo acertó la contraseña. No lo consume ni le gasta intentos.
        $usuario = $desafios->resolver(
            $request->string('desafio')->toString(),
            $request->string('dispositivo')->toString(),
        );

        if ($usuario === null) {
            return self::vencido();
        }

        if (! in_array('email', DesafioDeIngreso::metodosPara($usuario), true)) {
            return self::rechazo('El código por correo no está disponible para tu cuenta.', 'metodo_no_disponible');
        }

        // `solo_si_falta`: la app cambió al método correo. Con un código
        // vigente no se manda otro (ni se gasta un reenvío).
        $envio = $request->boolean('solo_si_falta') ? $correo->preparar($usuario) : $correo->reenviar($usuario);

        if ($envio['estado'] === CodigoDeTerrenoPorCorreo::TOPE) {
            return self::bloqueado('Ya pediste varios códigos. Espera antes de pedir otro.', 'tope_de_envios', $envio['espera_s']);
        }

        return response()->json([
            'correo' => $envio['estado'],
            'correo_enmascarado' => CodigoDeTerrenoPorCorreo::enmascarar($usuario->email),
        ]);
    }

    private function resolver(
        string $desafio,
        string $dispositivo,
        string $idDelMetodo,
        string $codigo,
        DesafioDeIngreso $desafios,
        ContadorDeIntentos $contador,
        SelectorDeMetodos $selector,
    ): JsonResponse {
        // 1. El desafío. Sin él no hay cuenta: no se toca ningún contador.
        $usuario = $desafios->resolver($desafio, $dispositivo);

        if ($usuario === null) {
            return self::vencido();
        }

        // 2. Los intentos de ESTE desafío.
        if (! $desafios->contarIntento($desafio)) {
            return self::vencido();
        }

        // 3. Un rescate vigente se usa en el panel: acá no se compara ni se
        // le gastan intentos.
        if ($idDelMetodo === 'email' && CodigoPendiente::esDeRescate($usuario)) {
            return self::rechazo(
                'Tu cuenta tiene un código de rescate pendiente. Úsalo primero en el panel web y después vuelve a ingresar acá.',
                'rescate_pendiente',
            );
        }

        // 4. Tope por minuto de la cuenta (`mfa:{id}`): la fuerza bruta rápida.
        $clave = CodigoPendiente::claveDeIntentosPorMinuto($usuario);
        $porMinuto = max(1, (int) config('muni-mfa.intentos_por_minuto', 5));
        $intentos = $contador->incrementar($clave, 60);

        if ($intentos > $porMinuto) {
            // Sólo el intento que cruza el tope queda registrado.
            if ($intentos === $porMinuto + 1) {
                self::auditarFallo($usuario, $idDelMetodo, 'demasiados_intentos');
            }

            return self::bloqueado(
                'Demasiados intentos. Espera un momento antes de volver a probar.',
                'demasiados_intentos',
                $contador->segundosRestantes($clave),
            );
        }

        // 5. Tope diario (`mfa-dia:{id}`), la misma llave del panel. NO se
        // limpia al acertar.
        $claveDiaria = CodigoPendiente::claveDeIntentosDelDia($usuario);
        [$porDia, $segundosDelDia] = self::tope('intentos_por_dia', 30, 86400);
        $hoy = $contador->incrementar($claveDiaria, $segundosDelDia);

        if ($hoy > $porDia) {
            if ($hoy === $porDia + 1) {
                self::auditarFallo($usuario, $idDelMetodo, 'demasiados_intentos_hoy');
            }

            return self::bloqueado(
                'Demasiados intentos hoy. Pide ayuda a la central o vuelve a intentarlo mañana.',
                'demasiados_intentos_hoy',
                $contador->segundosRestantes($claveDiaria),
            );
        }

        // 6. El método tiene que ser uno que ESTA cuenta puede usar.
        try {
            $metodo = $selector->elegir($usuario, $idDelMetodo);
        } catch (AuthorizationException) {
            self::auditarFallo($usuario, $idDelMetodo, 'metodo_no_disponible');

            return self::rechazo('Ese método de verificación no está disponible para tu cuenta.', 'metodo_no_disponible');
        }

        // 7. Sólo el correo: la forma y los fallos que aguanta un mismo código.
        if ($metodo->id() === 'email') {
            if (preg_match('/^\d{6}$/D', $codigo) !== 1) {
                self::auditarFallo($usuario, 'email', 'codigo_mal_formado');

                return self::incorrecto();
            }

            $fallosPorCodigo = max(1, (int) config('muni-mfa.fallos_por_codigo', 5));

            if ($contador->incrementar(CodigoPendiente::claveDeFallos($usuario), 86400) > $fallosPorCodigo) {
                if (CodigoPendiente::estaVigente($usuario)) {
                    CodigoPendiente::limpiar($usuario);
                    self::auditarFallo($usuario, 'email', 'codigo_anulado');
                }

                return self::rechazo('Ese código se anuló tras varios intentos fallidos. Pide uno nuevo.', 'codigo_anulado');
            }
        }

        // 8. La credencial, al final.
        if (! $metodo->verificar($usuario, $codigo)) {
            self::auditarFallo($usuario, $metodo->id(), 'credencial_incorrecta');

            return self::incorrecto();
        }

        // El contador del minuto se limpia al acertar (el del día no).
        $contador->limpiar($clave);

        if ($metodo->id() === 'email') {
            // Un código usado no se puede volver a usar.
            CodigoPendiente::limpiar($usuario);
        }

        $desafios->consumir($desafio);

        Auditoria::registrar('mfa.verificado', $usuario, ['metodo' => $metodo->id(), 'via' => self::VIA]);

        return TokenTerrenoController::respuestaConToken($usuario, $dispositivo);
    }

    private static function auditarFallo(User $usuario, string $metodo, string $motivo): void
    {
        Auditoria::registrar('mfa.fallido', $usuario, ['metodo' => $metodo, 'motivo' => $motivo, 'via' => self::VIA]);
    }

    /** Una sola respuesta para todo desafío que no sirve: no dice por qué. */
    private static function vencido(): JsonResponse
    {
        return self::rechazo('El ingreso venció o ya se usó. Vuelve a escribir tu correo y tu contraseña.', 'desafio_vencido');
    }

    private static function incorrecto(): JsonResponse
    {
        return self::rechazo('El código no es correcto o ya venció.', 'codigo_incorrecto');
    }

    private static function rechazo(string $mensaje, string $codigo): JsonResponse
    {
        return response()->json([
            'message' => $mensaje,
            'codigo_de_error' => $codigo,
        ], Response::HTTP_UNPROCESSABLE_ENTITY);
    }

    private static function bloqueado(string $mensaje, string $codigo, int $segundos): JsonResponse
    {
        $segundos = max(1, $segundos);

        return response()->json([
            'message' => $mensaje,
            'codigo_de_error' => $codigo,
            'reintentar_en_s' => $segundos,
        ], Response::HTTP_TOO_MANY_REQUESTS, ['Retry-After' => (string) $segundos]);
    }

    /**
     * @return array{0: int, 1: int}
     */
    private static function tope(string $nombre, int $maximo, int $segundos): array
    {
        $tope = config('muni-mfa.'.$nombre);
        $tope = is_array($tope) ? $tope : [];

        return [
            max(1, (int) ($tope['maximo'] ?? $maximo)),
            max(1, (int) ($tope['segundos'] ?? $segundos)),
        ];
    }
}
```

**Paso 4 — `routes/api.php`:** agregar `use App\Http\Controllers\Api\SegundoFactorDeTerrenoController;` (en orden alfabético, después de `ProcedimientoController`) e, inmediatamente DESPUÉS de la ruta `api.terreno.token` (`->name('api.terreno.token');`), insertar:

```php
/*
 * El segundo paso del ingreso (interruptor `segundo-factor-de-terreno`).
 *
 * Sin `auth:sanctum` y sin `mfa`: todavía no hay token ni sesión. Lo que se
 * presenta es el desafío que el paso de arriba le entregó a quien acertó la
 * contraseña. El límite es propio (`terreno-segundo-factor`, AppServiceProvider):
 * holgado por IP -la del CGNAT- y ajustado por desafío. El bloqueo de verdad es
 * por CUENTA y lo lleva el controlador, con las mismas llaves del panel.
 */
Route::post('/terreno/token/verificar', [SegundoFactorDeTerrenoController::class, 'verificar'])
    ->middleware([ExigirVersionMinimaDeTerreno::class, 'throttle:terreno-segundo-factor'])
    ->name('api.terreno.token.verificar');

Route::post('/terreno/token/reenviar', [SegundoFactorDeTerrenoController::class, 'reenviar'])
    ->middleware([ExigirVersionMinimaDeTerreno::class, 'throttle:terreno-segundo-factor'])
    ->name('api.terreno.token.reenviar');
```

**Paso 5 — `app/Providers/AppServiceProvider.php`:** inmediatamente DESPUÉS del cierre `});` de `RateLimiter::for('credenciales', ...)` y ANTES del comentario del limitador `terreno-version`, insertar:

```php
        /*
         * El segundo paso del ingreso de la app (`/api/terreno/token/verificar`
         * y `/reenviar`). Todavía no hay usuario: se limita por IP -holgado,
         * es la del CGNAT y la comparte toda la dotación- y por DESAFÍO, que
         * es lo que de verdad se está martillando. La llave es la huella del
         * desafío, nunca el desafío. El bloqueo por CUENTA lo lleva el
         * controlador con los contadores del segundo factor. Va acá y no en
         * `routes/api.php` porque producción corre `php artisan route:cache`.
         */
        RateLimiter::for('terreno-segundo-factor', function (Request $request): array {
            $desafio = $request->input('desafio');

            return [
                Limit::perMinute(60)->by('terreno-2f:ip:'.$request->ip()),
                Limit::perMinute(10)->by('terreno-2f:desafio:'.hash('sha256', is_string($desafio) ? $desafio : '')),
            ];
        });
```

**Paso 6 — verde y vecinos:**

```bash
bash "$S/verificar.sh" segundo-factor-apk 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/SegundoFactorDeTerreno'
bash "$S/verificar.sh" segundo-factor-apk 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MfaDelPaqueteTest.php tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/MfaTopesDeIntentosTest.php tests/Feature/LimiteCredencialesPorCuentaTest.php tests/Feature/LimitadoresDeCredencialesCanonicosTest.php tests/Feature/TokenAppTerrenoTest.php tests/Feature/VersionMinimaDeTerrenoTest.php tests/Feature/CorsAppTest.php tests/Feature/AbilidadesTokenTerrenoTest.php tests/Feature/Auditoria/HRotarContrasenaRevocaTokensDeTerrenoTest.php tests/Feature/QuitarElRolCierraLaAppDeTerrenoTest.php'
bash "$S/verificar.sh" segundo-factor-apk 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php app/Http/Controllers/Api/TokenTerrenoController.php app/Support/Terreno app/Providers/AppServiceProvider.php routes/api.php'
bash "$S/verificar.sh" segundo-factor-apk 2 './vendor/bin/pint --test app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php app/Providers/AppServiceProvider.php routes/api.php tests/Feature/SegundoFactorDeTerreno'
```

Esperado: `exit=0` en los cuatro. `MfaDelPaqueteTest.php` y `ApiExigeSegundoFactorTest.php` NO se modifican.

**Paso 7 — commit:**

```bash
git add -- tests/Feature/SegundoFactorDeTerreno/VerificarSegundoFactorTest.php tests/Feature/SegundoFactorDeTerreno/ReenviarCodigoDeTerrenoTest.php app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php
git commit --only -- tests/Feature/SegundoFactorDeTerreno/VerificarSegundoFactorTest.php tests/Feature/SegundoFactorDeTerreno/ReenviarCodigoDeTerrenoTest.php app/Http/Controllers/Api/SegundoFactorDeTerrenoController.php routes/api.php app/Providers/AppServiceProvider.php -m "feat(terreno): el segundo paso verifica el código y recién ahí emite el token de la app"
```

**Aceptación:**

- Código TOTP, de correo o de recuperación correcto → 200 con token de habilidad `['terreno']`; queda `mfa.verificado` con `via: terreno` en el canal `mfa`.
- Cinco códigos malos → el desafío muere y la cuenta queda bloqueada (429 `demasiados_intentos`, con `Retry-After`) aunque el código siguiente sea bueno; pasado el minuto, entra.
- Desafío vencido, reutilizado, de otro dispositivo o inventado → 422 `desafio_vencido`, sin token; el inventado no toca contadores ni bitácora.
- Cambiar la contraseña, perder el rol o desvincular la cuenta invalida el desafío pendiente.
- Reenviar: tope por cuenta con 429 y `reintentar_en_s`; no consume el desafío; no pisa un rescate.

## Tarea 3: la app habla el ingreso en dos pasos (`api.js` y el store), sin guardar el desafío

**Archivos:**

- Nuevo: `resources/app-terreno/api-segundo-factor.test.ts`
- Nuevo: `resources/app-terreno/turno-segundo-factor.test.ts`
- Modificar: `resources/app-terreno/api.js`, `resources/app-terreno/api.d.ts`, `resources/app-terreno/turno.ts`

**Contrato:**

- `ingresar(email, password)` manda además `acepta_segundo_factor: true`. Con 200 guarda el token (como hoy) y devuelve el cuerpo. Con **202** NO guarda nada y devuelve `{ segundoFactor: DesafioDeIngreso }`. Con un 2xx que no trae token ni desafío lanza «No se pudo ingresar.» (nunca guarda un token vacío).
- `verificarSegundoFactor(desafio, metodo, codigo)`: `POST /api/terreno/token/verificar`; con 200 guarda el token y la configuración de tiempo real, igual que `ingresar()`.
- `reenviarCodigoDeIngreso(desafio, soloSiFalta = false)`: `POST /api/terreno/token/reenviar`; devuelve `{ correo }`.
- Un rechazo del segundo paso lanza un `Error` con `estado` (número), `codigoDeError` (texto o `null`), `mensajeDelServidor` (texto o `null`) y `reintentarEnS` (número o `null`).
- Store: `entrar(email, password)` pasa a devolver `Promise<DesafioDeIngreso | null>` (`null` = ya ingresó o falló y avisó, como hoy). Nuevos: `completarIngreso(email, desafio, metodo, codigo): Promise<ResultadoDeSegundoFactor>` y `reenviarCodigoDeIngreso(desafio, soloSiFalta): Promise<ResultadoDeReenvio>`. **Ninguno escribe el desafío en el estado del store ni en `Preferences`.**

**Paso 1 — los tests, completos.**

Crear `resources/app-terreno/api-segundo-factor.test.ts`:

```ts
/**
 * @vitest-environment node
 *
 * El ingreso en dos pasos, del lado del puente con el servidor.
 *
 * Con el segundo factor exigido, `POST /api/terreno/token` responde 202 con un
 * desafío y SIN token. La app anterior guardaba `cuerpo.token` con cualquier
 * 2xx: acá se afirma que un 202 no guarda nada, que el desafío no toca el
 * almacén del teléfono, y que el token se guarda recién cuando el segundo paso
 * responde 200.
 */
import { beforeEach, describe, expect, it } from 'vitest';

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.get(clave) ?? null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }

    /** Todo lo guardado, claves y valores, para buscar lo que no debería estar. */
    volcado(): string {
        return [...this.#datos.entries()].map(([clave, valor]) => `${clave}=${valor}`).join('\n');
    }
}

const almacen = new AlmacenDePrueba();

(globalThis as Record<string, unknown>).window = {
    localStorage: almacen,
    addEventListener(): void {},
    removeEventListener(): void {},
};

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { alVersionBloqueada, guardarServidor, ingresar, olvidarToken, reenviarCodigoDeIngreso, token, verificarSegundoFactor } =
    await import('./api.js');

const DESAFIO = 'd'.repeat(64);

type Llamada = { url: string; cuerpo: Record<string, unknown>; cabeceras: Record<string, string> };

function servidor(status: number, json: unknown = {}): Llamada[] {
    const llamadas: Llamada[] = [];

    (globalThis as Record<string, unknown>).fetch = async (url: string, opciones: RequestInit = {}) => {
        llamadas.push({
            url: String(url),
            cuerpo: JSON.parse(String(opciones.body ?? '{}')) as Record<string, unknown>,
            cabeceras: (opciones.headers ?? {}) as Record<string, string>,
        });

        return {
            ok: status >= 200 && status < 300,
            status,
            json: async () => json,
        };
    };

    return llamadas;
}

beforeEach(async () => {
    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    await olvidarToken();
});

describe('ingresar(): el primer paso', () => {
    it('declara que conoce el segundo paso y manda el nombre del dispositivo', async () => {
        const llamadas = servidor(200, { token: 'nuevo', nombre: 'Patrullero A' });

        await ingresar('patrullero@municipalidadgraneros.cl', 'clave');

        expect(llamadas[0].url).toBe('https://seguridad.municipalidadgraneros.cl/api/terreno/token');
        expect(llamadas[0].cuerpo).toEqual({
            email: 'patrullero@municipalidadgraneros.cl',
            password: 'clave',
            dispositivo: 'app-terreno',
            acepta_segundo_factor: true,
        });
    });

    it('con 200 guarda el token, como siempre', async () => {
        servidor(200, { token: 'nuevo', nombre: 'Patrullero A' });

        const respuesta = await ingresar('patrullero@municipalidadgraneros.cl', 'clave');

        expect(await token()).toBe('nuevo');
        expect(respuesta).not.toHaveProperty('segundoFactor');
    });

    it('con 202 devuelve el desafío y NO guarda ningún token', async () => {
        servidor(202, {
            desafio: DESAFIO,
            metodos: ['totp', 'email', 'passkey'],
            metodo_sugerido: 'totp',
            correo_enmascarado: 'pa•••@municipalidadgraneros.cl',
            correo: null,
            vence_en_s: 600,
        });

        const respuesta = await ingresar('patrullero@municipalidadgraneros.cl', 'clave');

        expect(respuesta).toEqual({
            segundoFactor: {
                desafio: DESAFIO,
                // Lo que la app no sabe pedir se descarta acá.
                metodos: ['totp', 'email'],
                metodoSugerido: 'totp',
                correoEnmascarado: 'pa•••@municipalidadgraneros.cl',
                correo: null,
            },
        });
        expect(await token()).toBeNull();
    });

    it('el desafío no se guarda en el teléfono', async () => {
        servidor(202, { desafio: DESAFIO, metodos: ['email'], metodo_sugerido: 'email', correo: 'enviado' });

        await ingresar('patrullero@municipalidadgraneros.cl', 'clave');

        expect(almacen.volcado()).not.toContain(DESAFIO);
        expect(almacen.volcado()).not.toContain('terreno.token');
    });

    it('un método sugerido que no está en la lista se reemplaza por el primero', async () => {
        servidor(202, { desafio: DESAFIO, metodos: ['email'], metodo_sugerido: 'passkey', correo: 'enviado' });

        const respuesta = (await ingresar('patrullero@municipalidadgraneros.cl', 'clave')) as {
            segundoFactor: { metodoSugerido: string; correo: string | null };
        };

        expect(respuesta.segundoFactor.metodoSugerido).toBe('email');
        expect(respuesta.segundoFactor.correo).toBe('enviado');
    });

    it('un 2xx sin token ni desafío no se da por ingreso: no guarda un token vacío', async () => {
        servidor(200, {});

        await expect(ingresar('patrullero@municipalidadgraneros.cl', 'clave')).rejects.toThrow('No se pudo ingresar.');
        expect(await token()).toBeNull();

        servidor(202, { metodos: ['email'] });

        await expect(ingresar('patrullero@municipalidadgraneros.cl', 'clave')).rejects.toThrow('No se pudo ingresar.');
        expect(await token()).toBeNull();
    });

    it('las credenciales malas siguen llegando con el mensaje del servidor', async () => {
        servidor(422, { message: 'Las credenciales no coinciden.' });

        await expect(ingresar('patrullero@municipalidadgraneros.cl', 'mala')).rejects.toThrow('Las credenciales no coinciden.');
        expect(await token()).toBeNull();
    });
});

describe('verificarSegundoFactor(): el segundo paso', () => {
    it('manda el desafío, el método, el código y el dispositivo, y con 200 guarda el token', async () => {
        const llamadas = servidor(200, { token: 'token-verificado', nombre: 'Patrullero A', usuario_id: 42 });

        const respuesta = await verificarSegundoFactor(DESAFIO, 'totp', '123456');

        expect(llamadas[0].url).toBe('https://seguridad.municipalidadgraneros.cl/api/terreno/token/verificar');
        expect(llamadas[0].cuerpo).toEqual({ desafio: DESAFIO, dispositivo: 'app-terreno', metodo: 'totp', codigo: '123456' });
        expect(await token()).toBe('token-verificado');
        expect(respuesta).toMatchObject({ usuario_id: 42 });
        expect(almacen.volcado()).not.toContain(DESAFIO);
    });

    it('un rechazo llega con su estado, su código de error y el texto del servidor, y no guarda nada', async () => {
        servidor(422, { message: 'El código no es correcto o ya venció.', codigo_de_error: 'codigo_incorrecto' });

        await expect(verificarSegundoFactor(DESAFIO, 'totp', '000000')).rejects.toMatchObject({
            estado: 422,
            codigoDeError: 'codigo_incorrecto',
            mensajeDelServidor: 'El código no es correcto o ya venció.',
        });
        expect(await token()).toBeNull();
    });

    it('el bloqueo trae cuánto esperar', async () => {
        servidor(429, { message: 'Demasiados intentos. Espera un momento antes de volver a probar.', codigo_de_error: 'demasiados_intentos', reintentar_en_s: 41 });

        await expect(verificarSegundoFactor(DESAFIO, 'totp', '000000')).rejects.toMatchObject({
            estado: 429,
            codigoDeError: 'demasiados_intentos',
            reintentarEnS: 41,
        });
    });

    it('un 429 que no es nuestro (sin código de error) no trae código ni espera', async () => {
        servidor(429, { message: 'Too Many Attempts.' });

        await expect(verificarSegundoFactor(DESAFIO, 'totp', '000000')).rejects.toMatchObject({
            estado: 429,
            codigoDeError: null,
            reintentarEnS: null,
        });
    });

    it('un 200 sin token no se da por ingreso', async () => {
        servidor(200, { nombre: 'Patrullero A' });

        await expect(verificarSegundoFactor(DESAFIO, 'totp', '123456')).rejects.toThrow('No se pudo ingresar.');
        expect(await token()).toBeNull();
    });

    it('un 426 avisa a quien pinta «actualiza la app»', async () => {
        servidor(426, { message: 'Esta versión de la app ya no se acepta. Actualiza la app de terreno para seguir trabajando.' });

        let avisos = 0;
        const baja = alVersionBloqueada(() => {
            avisos++;
        });

        await expect(verificarSegundoFactor(DESAFIO, 'totp', '123456')).rejects.toMatchObject({ estado: 426 });
        baja();

        expect(avisos).toBe(1);
    });
});

describe('reenviarCodigoDeIngreso()', () => {
    it('pide otro código para ese desafío y devuelve qué pasó con el correo', async () => {
        const llamadas = servidor(200, { correo: 'enviado', correo_enmascarado: 'pa•••@municipalidadgraneros.cl' });

        const respuesta = await reenviarCodigoDeIngreso(DESAFIO);

        expect(llamadas[0].url).toBe('https://seguridad.municipalidadgraneros.cl/api/terreno/token/reenviar');
        expect(llamadas[0].cuerpo).toEqual({ desafio: DESAFIO, dispositivo: 'app-terreno', solo_si_falta: false });
        expect(respuesta).toEqual({ correo: 'enviado' });
    });

    it('al cambiar de método pide sólo si falta', async () => {
        const llamadas = servidor(200, { correo: 'vigente' });

        const respuesta = await reenviarCodigoDeIngreso(DESAFIO, true);

        expect(llamadas[0].cuerpo.solo_si_falta).toBe(true);
        expect(respuesta).toEqual({ correo: 'vigente' });
    });

    it('un estado que la app no conoce cuenta como que el correo no salió', async () => {
        servidor(200, { correo: 'otra-cosa' });

        expect(await reenviarCodigoDeIngreso(DESAFIO)).toEqual({ correo: 'fallo' });
    });

    it('el tope llega como rechazo con su espera', async () => {
        servidor(429, { message: 'Ya pediste varios códigos. Espera antes de pedir otro.', codigo_de_error: 'tope_de_envios', reintentar_en_s: 120 });

        await expect(reenviarCodigoDeIngreso(DESAFIO)).rejects.toMatchObject({ codigoDeError: 'tope_de_envios', reintentarEnS: 120 });
    });
});
```

Crear `resources/app-terreno/turno-segundo-factor.test.ts`:

```ts
/**
 * @vitest-environment node
 *
 * El ingreso en dos pasos, del lado del store.
 *
 * `entrar()` deja de dar por hecho que la contraseña alcanza: si el servidor
 * pide el segundo paso devuelve el desafío a quien llamó (la pantalla) y NO
 * carga el turno. `completarIngreso()` termina el ingreso con la misma
 * secuencia de siempre. El desafío no se escribe en el estado ni en el
 * teléfono: vive en la pantalla y muere con ella.
 */
import { beforeEach, describe, expect, it, vi } from 'vitest';

vi.mock('./tiempo-real.js', () => ({
    conectar: vi.fn(async () => ({})),
    escucharTurno: vi.fn(),
    dejarTurno: vi.fn(),
    estadoDeConexion: () => 'connected',
    escucharPatrullero: vi.fn(() => true),
    dejarPatrullero: vi.fn(),
    alCambiarConexion: () => (): void => {},
    reintentosDeConexion: () => ({ intentos: 0, tope: 8, agotado: false }),
}));

vi.mock('./terreno-nativo.js', () => ({
    esNativo: () => false,
    detenerGpsDeFondo: async (): Promise<void> => {},
    avisarIncidente: async (): Promise<void> => {},
    cancelarAvisosDe: async (): Promise<void> => {},
    vibrarToque: async (): Promise<void> => {},
    iniciarGpsDeFondo: async (): Promise<void> => {},
    permisoDeUbicacionDeFondo: async () => 'desconocido',
    permisoDeAvisos: async () => 'desconocido',
    hayRed: async () => true,
    sincronizarCuandoSePueda: (): void => {},
    alVolverAlPrimerPlano: (): void => {},
    soporteDeGrabacion: async () => 'desconocido',
    permisoDeMicrofono: async () => 'desconocido',
    pedirPermisoDeMicrofono: async () => 'desconocido',
    detenerGrabacion: async () => ({ tramos: 0 }),
    borrarTodoElAudio: async (): Promise<void> => {},
    alTramoListo: (): void => {},
    alGrabacionInterrumpida: (): void => {},
    alAvisoDeTope: (): void => {},
}));

class AlmacenDePrueba {
    #datos = new Map<string, string>();

    getItem(clave: string): string | null {
        return this.#datos.get(clave) ?? null;
    }

    setItem(clave: string, valor: string): void {
        this.#datos.set(clave, String(valor));
    }

    removeItem(clave: string): void {
        this.#datos.delete(clave);
    }

    volcado(): string {
        return [...this.#datos.entries()].map(([clave, valor]) => `${clave}=${valor}`).join('\n');
    }
}

let almacen = new AlmacenDePrueba();

(globalThis as Record<string, unknown>).window = {
    localStorage: almacen,
    addEventListener(): void {},
    removeEventListener(): void {},
};

if (globalThis.navigator === undefined) {
    Object.defineProperty(globalThis, 'navigator', { value: {}, configurable: true });
}

const { guardarServidor, token } = await import('./api.js');
const { usuarioIdGuardado } = await import('./ajustes.js');
const { accionesDelTurno, completarIngreso, entrar, leerEstado, reenviarCodigoDeIngreso, restablecerParaPruebas } = await import('./turno.js');

const DESAFIO = 'e'.repeat(64);
const CORREO = 'patrullero.a@municipalidadgraneros.cl';

const PATRULLA = {
    id: 5,
    codigo: 'M-03',
    nombre: 'Móvil 3',
    estado: 'disponible',
    estado_label: 'Disponible',
    disponible: true,
    es_mixto: false,
    grabacion_habilitada: false,
    en_cola: 0,
};

/** Lo que contesta el servidor falso en cada ruta, y lo que se le pidió. */
const servidor = {
    token: { status: 202, cuerpo: {} as Record<string, unknown> },
    verificar: { status: 200, cuerpo: {} as Record<string, unknown> },
    reenviar: { status: 200, cuerpo: {} as Record<string, unknown> },
    lecturasDelTurno: 0,
    cuerpos: [] as Array<{ ruta: string; cuerpo: Record<string, unknown> }>,
};

function servidorFalso(): void {
    (globalThis as Record<string, unknown>).fetch = async (url: string, opciones: RequestInit = {}) => {
        const ruta = String(url);

        for (const [sufijo, respuesta] of [
            ['/api/terreno/token/verificar', servidor.verificar],
            ['/api/terreno/token/reenviar', servidor.reenviar],
            ['/api/terreno/token', servidor.token],
        ] as const) {
            if (ruta.endsWith(sufijo)) {
                servidor.cuerpos.push({ ruta: sufijo, cuerpo: JSON.parse(String(opciones.body ?? '{}')) as Record<string, unknown> });

                return {
                    ok: respuesta.status >= 200 && respuesta.status < 300,
                    status: respuesta.status,
                    json: async () => respuesta.cuerpo,
                };
            }
        }

        if (ruta.endsWith('/api/patrullero/turno')) {
            servidor.lecturasDelTurno++;

            return { ok: true, status: 200, json: async () => ({ patrulla: PATRULLA, incidente: null }) };
        }

        return { ok: true, status: 200, json: async () => ({}) };
    };
}

beforeEach(async () => {
    almacen = new AlmacenDePrueba();

    (globalThis as Record<string, unknown>).window = {
        localStorage: almacen,
        addEventListener(): void {},
        removeEventListener(): void {},
    };

    restablecerParaPruebas();

    servidor.token = {
        status: 202,
        cuerpo: { desafio: DESAFIO, metodos: ['totp', 'email'], metodo_sugerido: 'totp', correo_enmascarado: 'pa•••@municipalidadgraneros.cl', correo: null },
    };
    servidor.verificar = { status: 200, cuerpo: { token: 'token-verificado', nombre: 'Patrullero A', usuario_id: 42 } };
    servidor.reenviar = { status: 200, cuerpo: { correo: 'enviado' } };
    servidor.lecturasDelTurno = 0;
    servidor.cuerpos = [];

    vi.spyOn(console, 'error').mockImplementation(() => {});

    await guardarServidor('https://seguridad.municipalidadgraneros.cl');
    servidorFalso();

    // Como la pantalla de ingreso: la dirección del servidor va al store antes de entrar.
    await accionesDelTurno.cargarServidor();
});

describe('entrar(): el primer paso', () => {
    it('si el servidor pide el segundo paso, devuelve el desafío y no carga el turno ni guarda token', async () => {
        const desafio = await entrar(CORREO, 'secreta');

        expect(desafio).toEqual({
            desafio: DESAFIO,
            metodos: ['totp', 'email'],
            metodoSugerido: 'totp',
            correoEnmascarado: 'pa•••@municipalidadgraneros.cl',
            correo: null,
        });
        expect(await token()).toBeNull();
        expect(servidor.lecturasDelTurno).toBe(0);
        expect(leerEstado().ocupado).toBe(false);
        expect(leerEstado().aviso).toBe('');
    });

    it('el desafío no queda en el estado del store ni en el teléfono', async () => {
        await entrar(CORREO, 'secreta');

        expect(JSON.stringify(leerEstado())).not.toContain(DESAFIO);
        expect(almacen.volcado()).not.toContain(DESAFIO);
    });

    it('si el servidor entrega el token de una (interruptor apagado), ingresa como siempre y devuelve null', async () => {
        servidor.token = { status: 200, cuerpo: { token: 'token-directo', nombre: 'Patrullero A', usuario_id: 42 } };

        const desafio = await entrar(CORREO, 'secreta');

        expect(desafio).toBeNull();
        expect(await token()).toBe('token-directo');
        expect(await usuarioIdGuardado()).toBe(42);
        expect(servidor.lecturasDelTurno).toBe(1);
        expect(leerEstado().pantalla).toBe('turno');
    });

    it('con credenciales malas avisa como siempre y devuelve null', async () => {
        servidor.token = { status: 422, cuerpo: { message: 'Las credenciales no coinciden.' } };

        const desafio = await entrar(CORREO, 'mala');

        expect(desafio).toBeNull();
        expect(leerEstado().aviso).toBe('Las credenciales no coinciden.');
        expect(leerEstado().avisoUrgente).toBe(true);
        expect(await token()).toBeNull();
    });
});

describe('completarIngreso(): el segundo paso', () => {
    it('con el código bueno guarda el token, el id de usuario y carga el turno', async () => {
        const resultado = await completarIngreso(CORREO, DESAFIO, 'totp', '123456');

        expect(resultado).toEqual({ resultado: 'adentro', mensaje: '' });
        expect(await token()).toBe('token-verificado');
        expect(await usuarioIdGuardado()).toBe(42);
        expect(leerEstado().usuarioId).toBe(42);
        expect(servidor.lecturasDelTurno).toBe(1);
        expect(leerEstado().pantalla).toBe('turno');
        expect(servidor.cuerpos.at(-1)).toEqual({
            ruta: '/api/terreno/token/verificar',
            cuerpo: { desafio: DESAFIO, dispositivo: 'app-terreno', metodo: 'totp', codigo: '123456' },
        });
    });

    it('con un código malo devuelve el texto del servidor para la pantalla y no ingresa', async () => {
        servidor.verificar = { status: 422, cuerpo: { message: 'El código no es correcto o ya venció.', codigo_de_error: 'codigo_incorrecto' } };

        const resultado = await completarIngreso(CORREO, DESAFIO, 'totp', '000000');

        expect(resultado).toEqual({ resultado: 'reintentar', mensaje: 'El código no es correcto o ya venció.' });
        expect(await token()).toBeNull();
        expect(servidor.lecturasDelTurno).toBe(0);
    });

    it('con el desafío vencido lo dice, para volver al primer paso', async () => {
        servidor.verificar = {
            status: 422,
            cuerpo: { message: 'El ingreso venció o ya se usó. Vuelve a escribir tu correo y tu contraseña.', codigo_de_error: 'desafio_vencido' },
        };

        const resultado = await completarIngreso(CORREO, DESAFIO, 'totp', '123456');

        expect(resultado).toEqual({
            resultado: 'vencido',
            mensaje: 'El ingreso venció o ya se usó. Vuelve a escribir tu correo y tu contraseña.',
        });
    });

    it('el bloqueo de la cuenta muestra el texto del servidor, no el de «central ocupada»', async () => {
        servidor.verificar = {
            status: 429,
            cuerpo: { message: 'Demasiados intentos. Espera un momento antes de volver a probar.', codigo_de_error: 'demasiados_intentos', reintentar_en_s: 40 },
        };

        const resultado = await completarIngreso(CORREO, DESAFIO, 'totp', '123456');

        expect(resultado).toEqual({ resultado: 'reintentar', mensaje: 'Demasiados intentos. Espera un momento antes de volver a probar.' });
    });

    it('un texto en inglés del servidor nunca llega a la pantalla', async () => {
        servidor.verificar = { status: 429, cuerpo: { message: 'Too Many Attempts.' } };

        const resultado = await completarIngreso(CORREO, DESAFIO, 'totp', '123456');

        expect(resultado.resultado).toBe('reintentar');
        expect(resultado.mensaje).not.toContain('Too Many');
        expect(resultado.mensaje.length).toBeGreaterThan(0);
    });
});

describe('reenviarCodigoDeIngreso()', () => {
    it('devuelve qué pasó con el correo', async () => {
        expect(await reenviarCodigoDeIngreso(DESAFIO, false)).toEqual({ estado: 'enviado', esperaS: 0, mensaje: '' });
        expect(servidor.cuerpos.at(-1)?.cuerpo).toEqual({ desafio: DESAFIO, dispositivo: 'app-terreno', solo_si_falta: false });
    });

    it('con el tope devuelve cuánto esperar', async () => {
        servidor.reenviar = {
            status: 429,
            cuerpo: { message: 'Ya pediste varios códigos. Espera antes de pedir otro.', codigo_de_error: 'tope_de_envios', reintentar_en_s: 120 },
        };

        expect(await reenviarCodigoDeIngreso(DESAFIO, false)).toEqual({
            estado: 'tope',
            esperaS: 120,
            mensaje: 'Ya pediste varios códigos. Espera antes de pedir otro.',
        });
    });

    it('con el desafío vencido lo dice', async () => {
        servidor.reenviar = {
            status: 422,
            cuerpo: { message: 'El ingreso venció o ya se usó. Vuelve a escribir tu correo y tu contraseña.', codigo_de_error: 'desafio_vencido' },
        };

        expect((await reenviarCodigoDeIngreso(DESAFIO, true)).estado).toBe('vencido');
    });
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" segundo-factor-apk 3 --rojo 'npx vitest run resources/app-terreno/api-segundo-factor.test.ts resources/app-terreno/turno-segundo-factor.test.ts'
```

Esperado: falla (las funciones no existen).

**Paso 3 — `resources/app-terreno/api.js`:** reemplazar la función `ingresar()` completa (con su comentario) por el bloque siguiente. El resto del archivo no se toca.

```js
/** El nombre con que este APK se presenta. El servidor liga el desafío a él. */
const DISPOSITIVO = 'app-terreno';

/** Los métodos de segundo factor que esta app sabe pedir. */
const METODOS_DE_SEGUNDO_FACTOR = ['totp', 'email', 'recuperacion'];

/** Lo que el servidor puede decir sobre el código por correo. */
const ESTADOS_DEL_CORREO = ['enviado', 'vigente', 'tope', 'fallo', 'rescate'];

/**
 * Guarda la credencial que entregó el servidor.
 *
 * Sólo con un token de verdad: la app anterior guardaba `cuerpo.token` con
 * cualquier 2xx, y un 202 (falta el segundo paso) dejaba un token vacío.
 */
async function guardarSesion(cuerpo) {
    if (typeof cuerpo.token !== 'string' || cuerpo.token === '') {
        throw new Error('No se pudo ingresar.');
    }

    await guardarToken(cuerpo.token);

    // La config de tiempo real se guarda para poder reconectar al abrir la app
    // sin volver a pedir credenciales.
    if (cuerpo.reverb) {
        await Preferences.set({ key: CLAVE_REVERB, value: JSON.stringify(cuerpo.reverb) });
    }
}

/**
 * El desafío del segundo paso, tal como lo usa la pantalla.
 *
 * Se devuelve a quien llamó y NO se guarda en ningún lado: vive en la memoria
 * de la pantalla. Si la app se cierra, se vuelve a pedir la contraseña.
 */
function desafioDe(cuerpo) {
    const metodos = Array.isArray(cuerpo.metodos)
        ? cuerpo.metodos.filter((metodo) => METODOS_DE_SEGUNDO_FACTOR.includes(metodo))
        : [];

    if (typeof cuerpo.desafio !== 'string' || cuerpo.desafio === '' || metodos.length === 0) {
        throw new Error('No se pudo ingresar.');
    }

    return {
        desafio: cuerpo.desafio,
        metodos,
        metodoSugerido: metodos.includes(cuerpo.metodo_sugerido) ? cuerpo.metodo_sugerido : metodos[0],
        correoEnmascarado: typeof cuerpo.correo_enmascarado === 'string' ? cuerpo.correo_enmascarado : null,
        correo: ESTADOS_DEL_CORREO.includes(cuerpo.correo) ? cuerpo.correo : null,
    };
}

/**
 * Inicia sesión.
 *
 * Con el segundo factor apagado en el servidor, la respuesta trae el token y se
 * guarda. Con el segundo factor exigido, la respuesta es un 202 con un desafío:
 * no hay token todavía y se devuelve `{ segundoFactor }` para que la pantalla
 * pida el código.
 *
 * `acepta_segundo_factor` le dice al servidor que esta app sabe leer ese 202. La
 * app anterior no lo manda y recibe «actualiza la app».
 */
export async function ingresar(email, password) {
    const base = await servidor();

    const respuesta = await fetch(`${base}/api/terreno/token`, {
        method: 'POST',
        headers: { 'Content-Type': 'application/json', Accept: 'application/json', ...cabecerasDeVersion() },
        body: JSON.stringify({ email, password, dispositivo: DISPOSITIVO, acepta_segundo_factor: true }),
    });

    const cuerpo = await respuesta.json().catch(() => ({}));

    if (respuesta.status === 426) {
        avisarVersionBloqueada();
    }

    if (! respuesta.ok) {
        throw new Error(cuerpo.message ?? 'No se pudo ingresar.');
    }

    if (respuesta.status === 202) {
        return { segundoFactor: desafioDe(cuerpo) };
    }

    await guardarSesion(cuerpo);

    return cuerpo;
}

/**
 * Una petición del segundo paso: todavía sin token, con el desafío en el cuerpo.
 *
 * El rechazo sale con `estado`, `codigoDeError`, `mensajeDelServidor` y
 * `reintentarEnS`, para que la pantalla sepa si pedir otro código, esperar o
 * volver a la contraseña sin mirar el texto del mensaje.
 */
async function pedirSinToken(ruta, datos) {
    const base = await servidor();

    const respuesta = await fetch(`${base}/api/terreno/${ruta}`, {
        method: 'POST',
        cache: 'no-store',
        signal: AbortSignal.timeout(15_000),
        headers: { 'Content-Type': 'application/json', Accept: 'application/json', ...cabecerasDeVersion() },
        body: JSON.stringify(datos),
    });

    const cuerpo = await respuesta.json().catch(() => ({}));

    if (respuesta.status === 426) {
        avisarVersionBloqueada();
    }

    if (! respuesta.ok) {
        const error = new Error(cuerpo.message ?? `Error ${respuesta.status}`);

        error.estado = respuesta.status;
        error.codigoDeError = typeof cuerpo.codigo_de_error === 'string' ? cuerpo.codigo_de_error : null;
        error.mensajeDelServidor = typeof cuerpo.message === 'string' && cuerpo.message.trim() !== '' ? cuerpo.message : null;
        error.reintentarEnS = Number.isFinite(cuerpo.reintentar_en_s) ? cuerpo.reintentar_en_s : null;

        throw error;
    }

    return cuerpo;
}

/**
 * El segundo paso: presenta el desafío con el código. Si el servidor lo acepta,
 * recién acá hay token y se guarda.
 */
export async function verificarSegundoFactor(desafio, metodo, codigo) {
    const cuerpo = await pedirSinToken('token/verificar', { desafio, dispositivo: DISPOSITIVO, metodo, codigo });

    await guardarSesion(cuerpo);

    return cuerpo;
}

/**
 * Pide otro código por correo para ese desafío. Con `soloSiFalta` (al cambiar
 * de método) el servidor no manda nada si ya hay un código vigente.
 */
export async function reenviarCodigoDeIngreso(desafio, soloSiFalta = false) {
    const cuerpo = await pedirSinToken('token/reenviar', { desafio, dispositivo: DISPOSITIVO, solo_si_falta: soloSiFalta });

    return { correo: ESTADOS_DEL_CORREO.includes(cuerpo.correo) ? cuerpo.correo : 'fallo' };
}
```

**Paso 4 — `resources/app-terreno/api.d.ts`:** reemplazar la línea `export declare function ingresar(email: string, password: string): Promise<RespuestaDeIngreso>;` por:

```ts
/** Los métodos de segundo factor que la app sabe pedir. La passkey no está. */
export type MetodoDeSegundoFactor = 'totp' | 'email' | 'recuperacion';

/** Lo que el servidor dice sobre el código por correo. */
export type EstadoDelCorreoDeIngreso = 'enviado' | 'vigente' | 'tope' | 'fallo' | 'rescate';

/**
 * El desafío del segundo paso. Vive sólo en la memoria de la pantalla: nunca en
 * `Preferences` ni en el store.
 */
export interface DesafioDeIngreso {
    desafio: string;
    metodos: MetodoDeSegundoFactor[];
    metodoSugerido: MetodoDeSegundoFactor;
    correoEnmascarado: string | null;
    correo: EstadoDelCorreoDeIngreso | null;
}

/** El servidor aceptó la contraseña y pide el segundo paso: todavía no hay token. */
export interface IngresoPendiente {
    segundoFactor: DesafioDeIngreso;
}

export declare function ingresar(email: string, password: string): Promise<RespuestaDeIngreso | IngresoPendiente>;

/** Segundo paso. Lanza con `estado`, `codigoDeError`, `mensajeDelServidor` y `reintentarEnS`. */
export declare function verificarSegundoFactor(desafio: string, metodo: MetodoDeSegundoFactor, codigo: string): Promise<RespuestaDeIngreso>;

/** Pide otro código por correo para ese desafío. */
export declare function reenviarCodigoDeIngreso(desafio: string, soloSiFalta?: boolean): Promise<{ correo: EstadoDelCorreoDeIngreso }>;
```

**Paso 5 — `resources/app-terreno/turno.ts`:**

a) En el `import { ... } from './api.js';` del principio (`turno.ts:29-43`), agregar dos nombres: `reenviarCodigoDeIngreso as pedirOtroCodigoDeIngreso,` y `verificarSegundoFactor,`. Debajo de ese import, agregar:

```ts
import type { DesafioDeIngreso, EstadoDelCorreoDeIngreso, MetodoDeSegundoFactor } from './api.js';

export type { DesafioDeIngreso, MetodoDeSegundoFactor } from './api.js';

/** Cómo terminó el segundo paso del ingreso, para la pantalla que lo pidió. */
export type ResultadoDeSegundoFactor = { resultado: 'adentro' | 'reintentar' | 'vencido'; mensaje: string };

/** Qué pasó al pedir otro código por correo. `vencido`: hay que volver a la contraseña. */
export type ResultadoDeReenvio = { estado: EstadoDelCorreoDeIngreso | 'vencido' | 'error'; esperaS: number; mensaje: string };
```

b) Inmediatamente ANTES de la función `function estadoDelError(error: unknown)` (`turno.ts:1437`), agregar:

```ts
/** El código de error propio de un rechazo del segundo paso, o null. */
function codigoDelRechazo(error: unknown): string | null {
    const codigo = (error as { codigoDeError?: unknown } | null)?.codigoDeError;

    return typeof codigo === 'string' && codigo !== '' ? codigo : null;
}

/**
 * El texto de un rechazo del segundo paso.
 *
 * El del servidor se muestra tal cual sólo cuando el rechazo es propio (trae
 * código de error): ahí viene en español y dice qué hacer. Cualquier otro
 * -la red, un 429 del limitador, que habla en inglés- pasa por
 * `mensajeDeError()`, como el resto de la app.
 */
function textoDelRechazo(error: unknown): string {
    const delServidor = (error as { mensajeDelServidor?: unknown } | null)?.mensajeDelServidor;

    if (codigoDelRechazo(error) !== null && typeof delServidor === 'string' && delServidor !== '') {
        return delServidor;
    }

    return mensajeDeError(error, 'simple');
}
```

c) Reemplazar el método `entrar` completo (`turno.ts:2097-2128`, desde `async entrar(email: string, password: string): Promise<void> {` hasta su `},`) por los cuatro métodos siguientes:

```ts
    /**
     * El primer paso del ingreso.
     *
     * Devuelve el desafío cuando el servidor pide el segundo paso: todavía no
     * hay token y no se carga nada. Devuelve `null` cuando el ingreso terminó
     * acá (el servidor entregó el token) o falló y ya se avisó.
     *
     * El desafío NO se escribe en el estado ni en el teléfono: lo guarda la
     * pantalla, en memoria.
     */
    async entrar(email: string, password: string): Promise<DesafioDeIngreso | null> {
        escribir({ ocupado: true, aviso: '', avisoUrgente: false, email });

        try {
            await guardarServidor(estado.urlServidor);
            const respuesta = (await ingresar(email, password)) as { usuario_id?: unknown; segundoFactor?: DesafioDeIngreso } | undefined;

            if (respuesta?.segundoFactor) {
                return respuesta.segundoFactor;
            }

            await accionesDelTurno.trasIngresar(email, respuesta);
        } catch (error) {
            await avisar(error, 'simple');
        } finally {
            escribir({ ocupado: false });
        }

        return null;
    },

    /** Lo que sigue a tener token: el canal de la persona, la custodia de audio y el turno. */
    async trasIngresar(email: string, respuesta: { usuario_id?: unknown } | undefined): Promise<void> {
        // El id es el nombre del canal privado (`terreno.usuario.{id}`). Un
        // servidor anterior no lo manda: sin él, la app sigue con el canal
        // del turno y el sondeo, como antes.
        const usuarioId =
            typeof respuesta?.usuario_id === 'number' && Number.isInteger(respuesta.usuario_id) && respuesta.usuario_id > 0
                ? respuesta.usuario_id
                : null;

        if (usuarioId !== null) {
            await guardarUsuarioId(usuarioId);
        }

        escribir({ usuarioId });

        // La custodia de 24 h (spec §2.2): mismo usuario, se reanuda; otro
        // usuario o ventana vencida, se borra y se registra.
        await accionesDelTurno.resolverCustodia(email);

        await accionesDelTurno.cargarTurno();
    },

    /**
     * El segundo paso del ingreso: presenta el desafío con el código.
     *
     * No escribe avisos en el store: devuelve el texto a la pantalla que lo
     * pidió, que lo muestra junto al campo. `vencido` le dice que vuelva a
     * pedir la contraseña.
     */
    async completarIngreso(email: string, desafio: string, metodo: MetodoDeSegundoFactor, codigo: string): Promise<ResultadoDeSegundoFactor> {
        let respuesta: { usuario_id?: unknown };

        try {
            respuesta = (await verificarSegundoFactor(desafio, metodo, codigo)) as { usuario_id?: unknown };
        } catch (error) {
            console.error(error);

            return {
                resultado: codigoDelRechazo(error) === 'desafio_vencido' ? 'vencido' : 'reintentar',
                mensaje: textoDelRechazo(error),
            };
        }

        // Ya hay token: lo que falle de acá en adelante es de la sesión, no del código.
        try {
            await accionesDelTurno.trasIngresar(email, respuesta);
        } catch (error) {
            await avisar(error, 'simple');
        }

        return { resultado: 'adentro', mensaje: '' };
    },

    /** Pide otro código por correo para el desafío en curso. */
    async reenviarCodigoDeIngreso(desafio: string, soloSiFalta: boolean): Promise<ResultadoDeReenvio> {
        try {
            const { correo } = await pedirOtroCodigoDeIngreso(desafio, soloSiFalta);

            return { estado: correo, esperaS: 0, mensaje: '' };
        } catch (error) {
            console.error(error);

            const codigo = codigoDelRechazo(error);
            const espera = (error as { reintentarEnS?: unknown } | null)?.reintentarEnS;

            if (codigo === 'desafio_vencido') {
                return { estado: 'vencido', esperaS: 0, mensaje: textoDelRechazo(error) };
            }

            if (codigo === 'tope_de_envios') {
                return { estado: 'tope', esperaS: typeof espera === 'number' && espera > 0 ? espera : 60, mensaje: textoDelRechazo(error) };
            }

            return { estado: 'error', esperaS: 0, mensaje: textoDelRechazo(error) };
        }
    },
```

d) Al final del archivo, junto a `export const entrar = accionesDelTurno.entrar;` (`turno.ts:4194`), agregar:

```ts
export const completarIngreso = accionesDelTurno.completarIngreso;
export const reenviarCodigoDeIngreso = accionesDelTurno.reenviarCodigoDeIngreso;
```

Si algún candado del terreno enumera las acciones o los `export` de `turno.ts` y falla por los nombres nuevos, se le AGREGAN los tres (`trasIngresar`, `completarIngreso`, `reenviarCodigoDeIngreso`); no se le quita nada.

**Paso 6 — verde y vecinos:**

```bash
bash "$S/verificar.sh" segundo-factor-apk 3 'npx vitest run resources/app-terreno/api-segundo-factor.test.ts resources/app-terreno/turno-segundo-factor.test.ts'
bash "$S/verificar.sh" segundo-factor-apk 3 'npx vitest run resources/app-terreno/api-version.test.ts resources/app-terreno/turno-canal-del-patrullero.test.ts resources/app-terreno/turno-panico.test.ts resources/app-terreno/turno.test.ts resources/app-terreno/borrado-al-salir.test.ts resources/app-terreno/escritura-tras-salir.test.ts resources/app-terreno/sin-voseo.test.ts resources/app-terreno/andamiaje.test.ts resources/app-terreno/espejo'
bash "$S/verificar.sh" segundo-factor-apk 3 'npx tsc --noEmit'
```

Esperado: `exit=0` en los tres.

**Paso 7 — commit:**

```bash
git add -- resources/app-terreno/api-segundo-factor.test.ts resources/app-terreno/turno-segundo-factor.test.ts
git commit --only -- resources/app-terreno/api-segundo-factor.test.ts resources/app-terreno/turno-segundo-factor.test.ts resources/app-terreno/api.js resources/app-terreno/api.d.ts resources/app-terreno/turno.ts -m "feat(app-terreno): el ingreso entiende el segundo paso y no guarda token hasta verificar"
```

**Aceptación:**

- `ingresar()` con 202 devuelve `{ segundoFactor }`, no guarda token y nada en el almacén contiene el desafío.
- `verificarSegundoFactor()` con 200 guarda el token; un rechazo llega con `codigoDeError`.
- `entrar()` devuelve el desafío sin cargar el turno; `completarIngreso()` termina el ingreso con la secuencia de siempre; el estado del store nunca contiene el desafío.
- Con el servidor entregando el token de una (interruptor apagado), `entrar()` se comporta como hoy.

## Tarea 4: la pantalla del segundo paso

**Archivos:**

- Nuevo: `resources/app-terreno/ui/PantallaDeSegundoFactor.test.tsx`
- Nuevo: `resources/app-terreno/ui/IngresoEnDosPasos.test.tsx`
- Nuevo: `resources/app-terreno/ui/PantallaDeSegundoFactor.tsx`
- Nuevo: `resources/app-terreno/ui/IngresoEnDosPasos.tsx`
- Modificar: `resources/app-terreno/ui/Terreno.tsx` (el bloque de `estado.pantalla === 'ingreso'`)
- Modificar: `resources/app-terreno/ui/Terreno.test.tsx` (dos entradas AGREGADAS al doble de `../turno`)

**Contrato:**

- `PantallaDeSegundoFactor` recibe `desafio`, `alVerificar(metodo, codigo)`, `alReenviar(soloSiFalta)`, `alVolver()`, `alVencer(mensaje)` y `esperaDeReenvioS` (30 por omisión).
- Un solo `h1`. Un campo con `label`, `inputMode="numeric"` y `autoComplete="one-time-code"` (para el código de recuperación: `inputMode="text"`, `autoComplete="off"`). El foco llega al campo al abrir y al cambiar de método.
- Los errores salen en texto por una región `role="alert"` que está en el DOM desde el primer render, y el campo queda con `aria-invalid` y `aria-describedby`. La nota del correo sale por `role="status"`.
- Todos los controles son `Boton` (alto mínimo 48 px, sobre el mínimo táctil de 44) y `button`/`input` nativos: se recorren y se activan con teclado; el formulario se envía con Enter.
- «Enviar otro código» muestra la cuenta regresiva en su propio texto y queda deshabilitado mientras corre. La cuenta NO va en una región en vivo (hablaría cada segundo).
- Desafío vencido → `alVencer(mensaje)`: se vuelve al primer paso y el mensaje sale por el aviso urgente de la app (región `role="alert"` del marco, que ya existe).
- `IngresoEnDosPasos` guarda el desafío en `useState`: sólo memoria. Al desmontarse, desaparece.

**Paso 1 — los tests, completos.**

Crear `resources/app-terreno/ui/PantallaDeSegundoFactor.test.tsx`:

```tsx
import { act, cleanup, fireEvent, render, screen } from '@testing-library/react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import type { DesafioDeIngreso, ResultadoDeReenvio, ResultadoDeSegundoFactor } from '../turno';
import { PantallaDeSegundoFactor } from './PantallaDeSegundoFactor';

afterEach(() => {
    cleanup();
    vi.useRealTimers();
});

const ID_DEL_DESAFIO = 'f'.repeat(64);

const CON_AUTENTICADOR: DesafioDeIngreso = {
    desafio: ID_DEL_DESAFIO,
    metodos: ['totp', 'email', 'recuperacion'],
    metodoSugerido: 'totp',
    correoEnmascarado: 'pa•••@municipalidadgraneros.cl',
    correo: null,
};

const POR_CORREO: DesafioDeIngreso = {
    desafio: ID_DEL_DESAFIO,
    metodos: ['email'],
    metodoSugerido: 'email',
    correoEnmascarado: 'pa•••@municipalidadgraneros.cl',
    correo: 'enviado',
};

function pintar(props: Partial<Parameters<typeof PantallaDeSegundoFactor>[0]> = {}) {
    // Lo que se devuelve es lo MISMO que recibió el componente: si un caso
    // reemplaza una acción, la que se inspecciona es la reemplazada.
    const completas = {
        desafio: CON_AUTENTICADOR,
        alVerificar: vi.fn(async (): Promise<ResultadoDeSegundoFactor> => ({ resultado: 'adentro', mensaje: '' })),
        alReenviar: vi.fn(async (): Promise<ResultadoDeReenvio> => ({ estado: 'enviado', esperaS: 0, mensaje: '' })),
        alVolver: vi.fn(),
        alVencer: vi.fn(),
        ...props,
    };

    const vista = render(<PantallaDeSegundoFactor {...completas} />);

    return { ...completas, ...vista };
}

function campo(): HTMLInputElement {
    return screen.getByLabelText(/Código/) as HTMLInputElement;
}

function escribir(valor: string): void {
    fireEvent.change(campo(), { target: { value: valor } });
}

async function enviar(): Promise<void> {
    await act(async () => {
        fireEvent.submit(campo().closest('form') as HTMLFormElement);
    });
}

describe('PantallaDeSegundoFactor', () => {
    it('tiene un solo h1, el campo con su etiqueta y el foco puesto en él', () => {
        pintar();

        expect(screen.getAllByRole('heading', { level: 1 })).toHaveLength(1);
        expect(screen.getByRole('heading', { level: 1 }).textContent).toBe('Confirma que eres tú');
        expect(campo()).toBeTruthy();
        expect(document.activeElement).toBe(campo());
    });

    it('el campo del código abre el teclado numérico y acepta el código que ofrece el teléfono', () => {
        pintar();

        expect(campo().getAttribute('inputmode')).toBe('numeric');
        expect(campo().getAttribute('autocomplete')).toBe('one-time-code');
        expect(campo().getAttribute('maxlength')).toBe('6');
    });

    it('las regiones de error y de nota existen desde el primer render, vacías', () => {
        const { container } = pintar();

        expect(container.querySelector('[role="alert"]')?.textContent).toBe('');
        expect(container.querySelector('[role="status"]')?.textContent).toBe('');
    });

    it('sólo deja pasar dígitos y no deja verificar hasta tener los seis', () => {
        pintar();
        const boton = screen.getByRole('button', { name: 'Verificar' }) as HTMLButtonElement;

        expect(boton.disabled).toBe(true);

        escribir('12a 34');
        expect(campo().value).toBe('1234');
        expect(boton.disabled).toBe(true);

        escribir('123 456 789');
        expect(campo().value).toBe('123456');
        expect(boton.disabled).toBe(false);
    });

    it('entrega el método y el código al enviar con Enter (el formulario), una sola vez', async () => {
        const { alVerificar } = pintar();

        escribir('123456');
        await enviar();

        expect(alVerificar).toHaveBeenCalledTimes(1);
        expect(alVerificar).toHaveBeenCalledWith('totp', '123456');
    });

    it('mientras verifica lo dice y no se puede enviar dos veces', async () => {
        let terminar: (resultado: ResultadoDeSegundoFactor) => void = () => {};
        const alVerificar = vi.fn(
            () =>
                new Promise<ResultadoDeSegundoFactor>((resolver) => {
                    terminar = resolver;
                }),
        );
        pintar({ alVerificar });

        escribir('123456');
        await enviar();

        const boton = screen.getByRole('button', { name: 'Verificando…' }) as HTMLButtonElement;
        expect(boton.disabled).toBe(true);

        await enviar();
        expect(alVerificar).toHaveBeenCalledTimes(1);

        await act(async () => {
            terminar({ resultado: 'adentro', mensaje: '' });
        });
    });

    it('un código malo se dice en texto por la región asertiva, marca el campo y lo vacía', async () => {
        const alVerificar = vi.fn(async (): Promise<ResultadoDeSegundoFactor> => ({
            resultado: 'reintentar',
            mensaje: 'El código no es correcto o ya venció.',
        }));
        const { container, alVencer } = pintar({ alVerificar });

        escribir('000000');
        await enviar();

        const alerta = container.querySelector('[role="alert"]');

        expect(alerta?.textContent).toBe('El código no es correcto o ya venció.');
        expect(campo().getAttribute('aria-invalid')).toBe('true');
        expect(campo().getAttribute('aria-describedby')).toContain(alerta?.id ?? 'sin-id');
        expect(campo().value).toBe('');
        expect(document.activeElement).toBe(campo());
        expect(alVencer).not.toHaveBeenCalled();
    });

    it('con el desafío vencido avisa para volver al primer paso', async () => {
        const alVerificar = vi.fn(async (): Promise<ResultadoDeSegundoFactor> => ({
            resultado: 'vencido',
            mensaje: 'El ingreso venció o ya se usó. Vuelve a escribir tu correo y tu contraseña.',
        }));
        const { alVencer } = pintar({ alVerificar });

        escribir('123456');
        await enviar();

        expect(alVencer).toHaveBeenCalledWith('El ingreso venció o ya se usó. Vuelve a escribir tu correo y tu contraseña.');
    });

    it('ofrece sólo los otros métodos del desafío, con su nombre escrito', () => {
        pintar();

        expect(screen.getByRole('button', { name: 'Usar un código por correo' })).toBeTruthy();
        expect(screen.getByRole('button', { name: 'Usar un código de recuperación' })).toBeTruthy();
        expect(screen.queryByRole('button', { name: 'Usar la aplicación autenticadora' })).toBeNull();
        expect(screen.queryByText(/passkey|llave de acceso/i)).toBeNull();
    });

    it('con un solo método no hay nada que cambiar', () => {
        pintar({ desafio: POR_CORREO });

        expect(screen.queryByRole('button', { name: /^Usar / })).toBeNull();
    });

    it('al cambiar al correo pide el código sólo si falta y dice a dónde llegó', async () => {
        const { alReenviar, container } = pintar();

        await act(async () => {
            fireEvent.click(screen.getByRole('button', { name: 'Usar un código por correo' }));
        });

        expect(alReenviar).toHaveBeenCalledWith(true);
        expect(container.querySelector('[role="status"]')?.textContent).toBe(
            'Te enviamos un código a pa•••@municipalidadgraneros.cl. Vence en 10 minutos.',
        );
        expect(screen.getByRole('button', { name: 'Usar la aplicación autenticadora' })).toBeTruthy();
        expect(document.activeElement).toBe(campo());
    });

    it('el código de recuperación usa teclado de texto y no se autocompleta', async () => {
        pintar();

        await act(async () => {
            fireEvent.click(screen.getByRole('button', { name: 'Usar un código de recuperación' }));
        });

        expect(campo().getAttribute('inputmode')).toBe('text');
        expect(campo().getAttribute('autocomplete')).toBe('off');

        escribir('abcd-ef12');
        expect(campo().value).toBe('ABCD-EF12');
        expect((screen.getByRole('button', { name: 'Verificar' }) as HTMLButtonElement).disabled).toBe(false);
    });

    it('si el desafío llegó con el correo enviado, lo dice desde el principio', () => {
        const { container } = pintar({ desafio: POR_CORREO });

        expect(container.querySelector('[role="status"]')?.textContent).toBe(
            'Te enviamos un código a pa•••@municipalidadgraneros.cl. Vence en 10 minutos.',
        );
    });

    it('«Enviar otro código» espera con una cuenta regresiva en su propio texto', async () => {
        vi.useFakeTimers();
        const { alReenviar } = pintar({ desafio: POR_CORREO });

        const enEspera = screen.getByRole('button', { name: 'Enviar otro código (en 30 s)' }) as HTMLButtonElement;
        expect(enEspera.disabled).toBe(true);

        for (let segundo = 0; segundo < 30; segundo++) {
            act(() => {
                vi.advanceTimersByTime(1000);
            });
        }

        const listo = screen.getByRole('button', { name: 'Enviar otro código' }) as HTMLButtonElement;
        expect(listo.disabled).toBe(false);

        // El toque espera una promesa: con el reloj de verdad, para que `act` no se quede esperando al falso.
        vi.useRealTimers();

        await act(async () => {
            fireEvent.click(listo);
        });

        expect(alReenviar).toHaveBeenCalledWith(false);
        expect((screen.getByRole('button', { name: 'Enviar otro código (en 30 s)' }) as HTMLButtonElement).disabled).toBe(true);
    });

    it('con el tope del servidor espera lo que el servidor pide', async () => {
        const alReenviar = vi.fn(async (): Promise<ResultadoDeReenvio> => ({
            estado: 'tope',
            esperaS: 120,
            mensaje: 'Ya pediste varios códigos. Espera antes de pedir otro.',
        }));
        const { container } = pintar({ desafio: { ...POR_CORREO, correo: 'vigente' }, alReenviar });

        await act(async () => {
            fireEvent.click(screen.getByRole('button', { name: 'Enviar otro código' }));
        });

        expect(screen.getByRole('button', { name: 'Enviar otro código (en 120 s)' })).toBeTruthy();
        expect(container.querySelector('[role="status"]')?.textContent).toBe(
            'Se pidieron demasiados códigos seguidos. Espera unos minutos antes de pedir otro.',
        );
    });

    it('si pedir otro código falla, el error sale en texto', async () => {
        const alReenviar = vi.fn(async (): Promise<ResultadoDeReenvio> => ({
            estado: 'error',
            esperaS: 0,
            mensaje: 'Sin señal: no se pudo completar. Vuelve a intentarlo cuando tengas señal.',
        }));
        const { container } = pintar({ desafio: { ...POR_CORREO, correo: 'vigente' }, alReenviar });

        await act(async () => {
            fireEvent.click(screen.getByRole('button', { name: 'Enviar otro código' }));
        });

        expect(container.querySelector('[role="alert"]')?.textContent).toBe(
            'Sin señal: no se pudo completar. Vuelve a intentarlo cuando tengas señal.',
        );
    });

    it('si al pedir otro código el desafío ya venció, vuelve al primer paso', async () => {
        const alReenviar = vi.fn(async (): Promise<ResultadoDeReenvio> => ({ estado: 'vencido', esperaS: 0, mensaje: 'El ingreso venció.' }));
        const { alVencer } = pintar({ desafio: { ...POR_CORREO, correo: 'vigente' }, alReenviar });

        await act(async () => {
            fireEvent.click(screen.getByRole('button', { name: 'Enviar otro código' }));
        });

        expect(alVencer).toHaveBeenCalledWith('El ingreso venció.');
    });

    it('«Volver al ingreso» vuelve al primer paso', () => {
        const { alVolver } = pintar();

        fireEvent.click(screen.getByRole('button', { name: 'Volver al ingreso' }));

        expect(alVolver).toHaveBeenCalledTimes(1);
    });

    it('todo botón trae su texto y ninguno es un envío escondido', () => {
        const { container } = pintar();

        for (const boton of Array.from(container.querySelectorAll('button'))) {
            expect((boton.textContent ?? '').trim()).not.toBe('');
        }

        expect(container.querySelectorAll('button[type="submit"]')).toHaveLength(1);
    });

    it('el identificador del desafío no se pinta en ningún lado', () => {
        const { container } = pintar();

        expect(container.innerHTML).not.toContain(ID_DEL_DESAFIO);
    });
});
```

Crear `resources/app-terreno/ui/IngresoEnDosPasos.test.tsx`:

```tsx
import { act, cleanup, fireEvent, render, screen } from '@testing-library/react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import type { DesafioDeIngreso, ResultadoDeReenvio, ResultadoDeSegundoFactor } from '../turno';
import { IngresoEnDosPasos } from './IngresoEnDosPasos';

afterEach(cleanup);

const ID_DEL_DESAFIO = 'a'.repeat(64);

const DESAFIO: DesafioDeIngreso = {
    desafio: ID_DEL_DESAFIO,
    metodos: ['totp', 'email'],
    metodoSugerido: 'totp',
    correoEnmascarado: 'pa•••@municipalidadgraneros.cl',
    correo: null,
};

function pintar(props: Partial<Parameters<typeof IngresoEnDosPasos>[0]> = {}) {
    // Lo que se devuelve es lo MISMO que recibió el componente: si un caso
    // reemplaza una acción, la que se inspecciona es la reemplazada.
    const completas = {
        urlServidor: 'https://seguridad.municipalidadgraneros.cl',
        ocupado: false,
        servidorEditable: false,
        alEntrar: vi.fn(async (): Promise<DesafioDeIngreso | null> => DESAFIO),
        alVerificar: vi.fn(async (): Promise<ResultadoDeSegundoFactor> => ({ resultado: 'reintentar', mensaje: 'El código no es correcto o ya venció.' })),
        alReenviar: vi.fn(async (): Promise<ResultadoDeReenvio> => ({ estado: 'enviado', esperaS: 0, mensaje: '' })),
        alVencer: vi.fn(),
        ...props,
    };

    const vista = render(<IngresoEnDosPasos {...completas} />);

    return { ...completas, ...vista };
}

async function ingresar(): Promise<void> {
    fireEvent.change(screen.getByLabelText('Correo'), { target: { value: 'patrulla@graneros.cl' } });
    fireEvent.change(screen.getByLabelText('Contraseña'), { target: { value: 'secreta' } });

    await act(async () => {
        fireEvent.submit(screen.getByRole('button', { name: 'Ingresar' }).closest('form') as HTMLFormElement);
    });
}

async function escribirElCodigo(codigo: string): Promise<void> {
    const campo = screen.getByLabelText(/Código/) as HTMLInputElement;

    fireEvent.change(campo, { target: { value: codigo } });

    await act(async () => {
        fireEvent.submit(campo.closest('form') as HTMLFormElement);
    });
}

function titulo(): string | null {
    return screen.getByRole('heading', { level: 1 }).textContent;
}

describe('IngresoEnDosPasos', () => {
    it('arranca en el formulario de correo y contraseña', () => {
        pintar();

        expect(titulo()).toBe('Ingresa a tu turno');
    });

    it('si el ingreso termina en el primer paso (sin desafío), se queda en el formulario', async () => {
        const { alEntrar } = pintar({ alEntrar: vi.fn(async (): Promise<DesafioDeIngreso | null> => null) });

        await ingresar();

        expect(alEntrar).toHaveBeenCalledWith({
            email: 'patrulla@graneros.cl',
            password: 'secreta',
            urlServidor: 'https://seguridad.municipalidadgraneros.cl',
        });
        expect(titulo()).toBe('Ingresa a tu turno');
    });

    it('con un desafío pasa al segundo paso, y la contraseña ya no está en pantalla', async () => {
        const { container } = pintar();

        await ingresar();

        expect(titulo()).toBe('Confirma que eres tú');
        expect(container.querySelector('input[type="password"]')).toBeNull();
        expect(container.innerHTML).not.toContain('secreta');
        expect(container.innerHTML).not.toContain(ID_DEL_DESAFIO);
    });

    it('el segundo paso verifica con el correo y el desafío de este ingreso', async () => {
        const { alVerificar } = pintar();

        await ingresar();
        await escribirElCodigo('123456');

        expect(alVerificar).toHaveBeenCalledWith('patrulla@graneros.cl', ID_DEL_DESAFIO, 'totp', '123456');
        // Código malo: sigue en el segundo paso.
        expect(titulo()).toBe('Confirma que eres tú');
    });

    it('pedir otro código usa el desafío de este ingreso', async () => {
        const { alReenviar } = pintar();

        await ingresar();

        await act(async () => {
            fireEvent.click(screen.getByRole('button', { name: 'Usar un código por correo' }));
        });

        expect(alReenviar).toHaveBeenCalledWith(ID_DEL_DESAFIO, true);
    });

    it('con el desafío vencido vuelve al formulario y pasa el mensaje al aviso de la app', async () => {
        const { alVencer } = pintar({
            alVerificar: vi.fn(async (): Promise<ResultadoDeSegundoFactor> => ({
                resultado: 'vencido',
                mensaje: 'El ingreso venció o ya se usó. Vuelve a escribir tu correo y tu contraseña.',
            })),
        });

        await ingresar();
        await escribirElCodigo('123456');

        expect(titulo()).toBe('Ingresa a tu turno');
        expect(alVencer).toHaveBeenCalledWith('El ingreso venció o ya se usó. Vuelve a escribir tu correo y tu contraseña.');
        expect((screen.getByLabelText('Contraseña') as HTMLInputElement).value).toBe('');
    });

    it('al ingresar del todo suelta el desafío', async () => {
        pintar({ alVerificar: vi.fn(async (): Promise<ResultadoDeSegundoFactor> => ({ resultado: 'adentro', mensaje: '' })) });

        await ingresar();
        await escribirElCodigo('123456');

        // El store cambia de pantalla; si esta siguiera montada, no queda en el segundo paso.
        expect(titulo()).toBe('Ingresa a tu turno');
    });

    it('«Volver al ingreso» vuelve al formulario, vacío', async () => {
        pintar();

        await ingresar();
        fireEvent.click(screen.getByRole('button', { name: 'Volver al ingreso' }));

        expect(titulo()).toBe('Ingresa a tu turno');
        expect((screen.getByLabelText('Correo') as HTMLInputElement).value).toBe('');
        expect((screen.getByLabelText('Contraseña') as HTMLInputElement).value).toBe('');
    });

    it('el desafío vive sólo en memoria: al desmontar no queda nada en el teléfono', async () => {
        const primero = pintar();

        await ingresar();
        expect(titulo()).toBe('Confirma que eres tú');

        primero.unmount();

        expect(window.localStorage.length).toBe(0);
        expect(window.sessionStorage.length).toBe(0);

        pintar();

        expect(titulo()).toBe('Ingresa a tu turno');
    });
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" segundo-factor-apk 4 --rojo 'npx vitest run resources/app-terreno/ui/PantallaDeSegundoFactor.test.tsx resources/app-terreno/ui/IngresoEnDosPasos.test.tsx'
```

Esperado: falla (los componentes no existen).

**Paso 3 — `resources/app-terreno/ui/PantallaDeSegundoFactor.tsx` (crear):**

```tsx
import { useEffect, useRef, useState, type FormEvent } from 'react';
import type { DesafioDeIngreso, MetodoDeSegundoFactor, ResultadoDeReenvio, ResultadoDeSegundoFactor } from '../turno';
import { Boton } from './Boton';
import { Escudo } from './Escudo';
import { IconoCargando } from './iconos';

const ESPERA_DE_REENVIO_S = 30;

const INSTRUCCION: Record<MetodoDeSegundoFactor, string> = {
    totp: 'Escribe el código de 6 dígitos que muestra tu aplicación autenticadora.',
    email: 'Escribe el código de 6 dígitos que llegó a tu correo.',
    recuperacion: 'Escribe uno de tus códigos de recuperación. Cada código sirve una sola vez.',
};

const ETIQUETA: Record<MetodoDeSegundoFactor, string> = {
    totp: 'Código de 6 dígitos',
    email: 'Código de 6 dígitos',
    recuperacion: 'Código de recuperación',
};

const USAR: Record<MetodoDeSegundoFactor, string> = {
    totp: 'Usar la aplicación autenticadora',
    email: 'Usar un código por correo',
    recuperacion: 'Usar un código de recuperación',
};

/** Lo que se puede escribir en el campo, según el método. */
function limpiar(metodo: MetodoDeSegundoFactor, valor: string): string {
    if (metodo === 'recuperacion') {
        return valor
            .toUpperCase()
            .replace(/[^A-Z0-9-]/g, '')
            .slice(0, 9);
    }

    return valor.replace(/\D/g, '').slice(0, 6);
}

function estaCompleto(metodo: MetodoDeSegundoFactor, codigo: string): boolean {
    return metodo === 'recuperacion' ? codigo.replace(/-/g, '').length === 8 : codigo.length === 6;
}

/** Qué pasó con el código por correo, dicho en una frase. */
function notaDelCorreo(estado: ResultadoDeReenvio['estado'] | null, casilla: string | null): string {
    const destino = casilla ?? 'tu correo';

    switch (estado) {
        case 'enviado':
            return `Te enviamos un código a ${destino}. Vence en 10 minutos.`;
        case 'vigente':
            return `Usa el código que ya te enviamos a ${destino}: sigue vigente.`;
        case 'tope':
            return 'Se pidieron demasiados códigos seguidos. Espera unos minutos antes de pedir otro.';
        case 'fallo':
            return 'No pudimos enviarte el código. Pide otro en unos minutos.';
        case 'rescate':
            return 'Tu cuenta tiene un código de rescate pendiente: úsalo primero en el panel web.';
        default:
            return '';
    }
}

/**
 * El segundo paso del ingreso: el código de la aplicación autenticadora, del
 * correo o de recuperación.
 *
 * Llega acá quien ya acertó la contraseña. El desafío que recibe es un secreto
 * de un solo uso: vive en la memoria de quien monta esta pantalla y no se pinta
 * ni se guarda.
 *
 * Accesibilidad: un solo h1; el campo lleva etiqueta, teclado numérico y
 * `one-time-code` para que el teléfono ofrezca el código; el error sale en
 * texto por una región asertiva que existe desde el primer render (un lector de
 * pantalla no anuncia una región que nace con el texto puesto) y queda atado al
 * campo. La cuenta regresiva va en el texto del botón y no en una región en
 * vivo: hablaría cada segundo.
 */
export function PantallaDeSegundoFactor({
    desafio,
    alVerificar,
    alReenviar,
    alVolver,
    alVencer,
    esperaDeReenvioS = ESPERA_DE_REENVIO_S,
}: {
    desafio: DesafioDeIngreso;
    alVerificar: (metodo: MetodoDeSegundoFactor, codigo: string) => Promise<ResultadoDeSegundoFactor>;
    alReenviar: (soloSiFalta: boolean) => Promise<ResultadoDeReenvio>;
    alVolver: () => void;
    alVencer: (mensaje: string) => void;
    esperaDeReenvioS?: number;
}) {
    const [metodo, setMetodo] = useState<MetodoDeSegundoFactor>(desafio.metodoSugerido);
    const [codigo, setCodigo] = useState('');
    const [ocupado, setOcupado] = useState(false);
    const [error, setError] = useState('');
    const [nota, setNota] = useState(desafio.metodoSugerido === 'email' ? notaDelCorreo(desafio.correo, desafio.correoEnmascarado) : '');
    const [espera, setEspera] = useState(desafio.metodoSugerido === 'email' && desafio.correo === 'enviado' ? esperaDeReenvioS : 0);
    const campo = useRef<HTMLInputElement>(null);

    // El foco va al campo al abrir y cada vez que cambia el método.
    useEffect(() => {
        campo.current?.focus();
    }, [metodo]);

    // La cuenta regresiva de «Enviar otro código», un segundo a la vez.
    useEffect(() => {
        if (espera <= 0) {
            return;
        }

        const reloj = window.setTimeout(() => setEspera((segundos) => Math.max(0, segundos - 1)), 1000);

        return () => window.clearTimeout(reloj);
    }, [espera]);

    const puedeEnviar = estaCompleto(metodo, codigo) && !ocupado;
    const otros = desafio.metodos.filter((otro) => otro !== metodo);
    const deRecuperacion = metodo === 'recuperacion';

    async function enviar(evento: FormEvent<HTMLFormElement>) {
        evento.preventDefault();

        if (!puedeEnviar) {
            return;
        }

        setOcupado(true);
        setError('');

        const respuesta = await alVerificar(metodo, codigo);

        setOcupado(false);

        if (respuesta.resultado === 'adentro') {
            return;
        }

        if (respuesta.resultado === 'vencido') {
            alVencer(respuesta.mensaje);

            return;
        }

        setCodigo('');
        setError(respuesta.mensaje);
        campo.current?.focus();
    }

    function aplicarEnvio(respuesta: ResultadoDeReenvio) {
        if (respuesta.estado === 'vencido') {
            alVencer(respuesta.mensaje);

            return;
        }

        if (respuesta.estado === 'error') {
            setError(respuesta.mensaje);

            return;
        }

        setNota(notaDelCorreo(respuesta.estado, desafio.correoEnmascarado));

        if (respuesta.estado === 'enviado') {
            setEspera(esperaDeReenvioS);
        }

        if (respuesta.estado === 'tope') {
            setEspera(Math.max(1, respuesta.esperaS));
        }
    }

    async function cambiarDeMetodo(nuevo: MetodoDeSegundoFactor) {
        setMetodo(nuevo);
        setCodigo('');
        setError('');
        setNota('');

        // Sólo el correo manda un correo, y sólo si no hay un código vigente.
        if (nuevo !== 'email') {
            return;
        }

        setOcupado(true);
        const respuesta = await alReenviar(true);
        setOcupado(false);

        aplicarEnvio(respuesta);
    }

    async function pedirOtro() {
        setOcupado(true);
        setError('');

        const respuesta = await alReenviar(false);

        setOcupado(false);
        setCodigo('');
        aplicarEnvio(respuesta);
    }

    return (
        <div className="pantalla">
            <div className="pantalla__cabecera">
                <Escudo tamano={64} alt="Escudo de Graneros" />
                <h1 className="pantalla__titulo">Confirma que eres tú</h1>
                <p className="pantalla__texto">{INSTRUCCION[metodo]}</p>
            </div>

            <form className="formulario" onSubmit={enviar} noValidate>
                <div>
                    <label className="campo__etiqueta" htmlFor="segundo-factor-codigo">
                        {ETIQUETA[metodo]}
                    </label>
                    <input
                        id="segundo-factor-codigo"
                        ref={campo}
                        className="campo__control"
                        type="text"
                        inputMode={deRecuperacion ? 'text' : 'numeric'}
                        autoComplete={deRecuperacion ? 'off' : 'one-time-code'}
                        autoCapitalize={deRecuperacion ? 'characters' : 'off'}
                        autoCorrect="off"
                        spellCheck={false}
                        pattern={deRecuperacion ? undefined : '[0-9]*'}
                        maxLength={deRecuperacion ? 9 : 6}
                        value={codigo}
                        aria-invalid={error !== ''}
                        aria-describedby="segundo-factor-error segundo-factor-nota"
                        onChange={(evento) => setCodigo(limpiar(metodo, evento.target.value))}
                    />
                    <p id="segundo-factor-nota" className="campo__ayuda" role="status">
                        {nota}
                    </p>
                </div>

                <p id="segundo-factor-error" className="aviso" role="alert">
                    {error}
                </p>

                <Boton type="submit" variante="acento" disabled={!puedeEnviar} icono={ocupado ? <IconoCargando tamano={24} /> : undefined}>
                    {ocupado ? 'Verificando…' : 'Verificar'}
                </Boton>

                {metodo === 'email' ? (
                    <Boton variante="contorno" chico disabled={ocupado || espera > 0} onClick={() => void pedirOtro()}>
                        {espera > 0 ? `Enviar otro código (en ${espera} s)` : 'Enviar otro código'}
                    </Boton>
                ) : null}

                {otros.map((otro) => (
                    <Boton key={otro} variante="fantasma" disabled={ocupado} onClick={() => void cambiarDeMetodo(otro)}>
                        {USAR[otro]}
                    </Boton>
                ))}

                <Boton variante="fantasma" disabled={ocupado} onClick={alVolver}>
                    Volver al ingreso
                </Boton>
            </form>
        </div>
    );
}
```

**Paso 4 — `resources/app-terreno/ui/IngresoEnDosPasos.tsx` (crear):**

```tsx
import { useState } from 'react';
import type { DesafioDeIngreso, MetodoDeSegundoFactor, ResultadoDeReenvio, ResultadoDeSegundoFactor } from '../turno';
import { PantallaDeIngreso, type Credenciales } from './PantallaDeIngreso';
import { PantallaDeSegundoFactor } from './PantallaDeSegundoFactor';

/**
 * El ingreso completo: correo y contraseña y, si el servidor lo pide, el
 * segundo paso.
 *
 * EL DESAFÍO VIVE ACÁ, EN MEMORIA. Es estado local de este componente: no va
 * al store, ni a `Preferences`, ni a ningún almacén del teléfono. Al cambiar de
 * pantalla o al cerrar la app el componente se desmonta y el desafío se pierde,
 * que es lo que se quiere: hay que volver a poner la contraseña. Tampoco se
 * guarda la contraseña: del primer paso sólo sobrevive el correo, que el store
 * necesita para la custodia del audio.
 */
export function IngresoEnDosPasos({
    urlServidor,
    ocupado,
    servidorEditable = true,
    alEntrar,
    alVerificar,
    alReenviar,
    alVencer,
}: {
    urlServidor: string;
    ocupado: boolean;
    servidorEditable?: boolean;
    alEntrar: (credenciales: Credenciales) => Promise<DesafioDeIngreso | null>;
    alVerificar: (email: string, desafio: string, metodo: MetodoDeSegundoFactor, codigo: string) => Promise<ResultadoDeSegundoFactor>;
    alReenviar: (desafio: string, soloSiFalta: boolean) => Promise<ResultadoDeReenvio>;
    alVencer: (mensaje: string) => void;
}) {
    const [paso, setPaso] = useState<{ email: string; desafio: DesafioDeIngreso } | null>(null);

    if (paso === null) {
        return (
            <PantallaDeIngreso
                urlServidor={urlServidor}
                ocupado={ocupado}
                servidorEditable={servidorEditable}
                alEntrar={async (credenciales) => {
                    const desafio = await alEntrar(credenciales);

                    if (desafio) {
                        setPaso({ email: credenciales.email, desafio });
                    }
                }}
            />
        );
    }

    return (
        <PantallaDeSegundoFactor
            desafio={paso.desafio}
            alVerificar={async (metodo, codigo) => {
                const respuesta = await alVerificar(paso.email, paso.desafio.desafio, metodo, codigo);

                // Ya adentro, el desafío se usó: no se conserva.
                if (respuesta.resultado === 'adentro') {
                    setPaso(null);
                }

                return respuesta;
            }}
            alReenviar={(soloSiFalta) => alReenviar(paso.desafio.desafio, soloSiFalta)}
            alVolver={() => setPaso(null)}
            alVencer={(mensaje) => {
                setPaso(null);
                alVencer(mensaje);
            }}
        />
    );
}
```

**Paso 5 — `resources/app-terreno/ui/Terreno.tsx`:**

a) En el `import { ... } from '../turno';` del principio agregar, en orden alfabético, `completarIngreso,` y `reenviarCodigoDeIngreso,`.

b) Reemplazar la línea `import { PantallaDeIngreso } from './PantallaDeIngreso';` por `import { IngresoEnDosPasos } from './IngresoEnDosPasos';`.

c) Dentro de `if (estado.pantalla === 'ingreso') { ... }`, reemplazar el elemento `<PantallaDeIngreso ... />` completo por:

```tsx
                <IngresoEnDosPasos
                    urlServidor={estado.urlServidor}
                    ocupado={estado.ocupado}
                    servidorEditable={servidorEditable()}
                    alEntrar={({ email, password, urlServidor }) => {
                        // La dirección del servidor vive en el formulario (estado local)
                        // hasta acá. `entrar()` la persiste con `guardarServidor()`
                        // leyéndola del store, así que se escribe primero.
                        escribir({ urlServidor });

                        return entrar(email, password);
                    }}
                    alVerificar={(email, desafio, metodo, codigo) => completarIngreso(email, desafio, metodo, codigo)}
                    alReenviar={(desafio, soloSiFalta) => reenviarCodigoDeIngreso(desafio, soloSiFalta)}
                    // El desafío venció: se vuelve al primer paso y se dice por el aviso
                    // urgente de la app (la región asertiva del marco, que ya existe).
                    alVencer={(mensaje) => escribir({ aviso: mensaje, avisoUrgente: true })}
                />
```

**Paso 6 — `resources/app-terreno/ui/Terreno.test.tsx`:** en el doble `vi.mock('../turno', () => ({ ... }))`, inmediatamente después de la línea `entrar: vi.fn(),`, AGREGAR:

```tsx
    completarIngreso: vi.fn(),
    reenviarCodigoDeIngreso: vi.fn(),
```

No se cambia ningún caso ni ninguna afirmación de ese archivo.

**Paso 7 — verde y vecinos:**

```bash
bash "$S/verificar.sh" segundo-factor-apk 4 'npx vitest run resources/app-terreno/ui/PantallaDeSegundoFactor.test.tsx resources/app-terreno/ui/IngresoEnDosPasos.test.tsx'
bash "$S/verificar.sh" segundo-factor-apk 4 'npx vitest run resources/app-terreno/ui/PantallaDeIngreso.test.tsx resources/app-terreno/ui/Terreno.test.tsx resources/app-terreno/ui/sin-guion.test.tsx resources/app-terreno/ui/sin-color-solo.test.tsx resources/app-terreno/ui/paleta.test.ts resources/app-terreno/sin-voseo.test.ts resources/app-terreno/andamiaje.test.ts resources/app-terreno/espejo'
bash "$S/verificar.sh" segundo-factor-apk 4 'npx tsc --noEmit'
```

Esperado: `exit=0` en los tres. No se agrega ninguna regla ni color a `resources/app-terreno/ui/terreno.css`: la pantalla usa sólo clases que ya existen (`pantalla`, `formulario`, `campo__etiqueta`, `campo__control`, `campo__ayuda`, `aviso`, `boton`).

**Paso 8 — commit:**

```bash
git add -- resources/app-terreno/ui/PantallaDeSegundoFactor.test.tsx resources/app-terreno/ui/IngresoEnDosPasos.test.tsx resources/app-terreno/ui/PantallaDeSegundoFactor.tsx resources/app-terreno/ui/IngresoEnDosPasos.tsx
git commit --only -- resources/app-terreno/ui/PantallaDeSegundoFactor.test.tsx resources/app-terreno/ui/IngresoEnDosPasos.test.tsx resources/app-terreno/ui/PantallaDeSegundoFactor.tsx resources/app-terreno/ui/IngresoEnDosPasos.tsx resources/app-terreno/ui/Terreno.tsx resources/app-terreno/ui/Terreno.test.tsx -m "feat(app-terreno): pantalla del segundo paso del ingreso, con cambio de método y reenvío"
```

**Aceptación:**

- Tras la contraseña, si el servidor responde con un desafío, la app muestra «Confirma que eres tú» con un campo `inputMode="numeric"` y `autoComplete="one-time-code"`.
- Se puede cambiar de método (sólo los del desafío) y pedir otro código con cuenta regresiva.
- Un código malo se dice en texto por `role="alert"`, con el campo marcado `aria-invalid`.
- Desafío vencido → vuelve al formulario de correo y contraseña con el aviso urgente.
- El desafío no aparece en el DOM, en el store ni en ningún almacén.

## Tarea 5: documentación del flujo, runbook de encendido y registro de cambios

**Archivos:**

- Modificar: `docs/DESPLIEGUE.md` (una subsección nueva)
- Modificar: `CHANGELOG.md` (una viñeta)
- Modificar: `config/muni-mfa.php` (sólo el comentario sobre `eximir_tokens_personales`)

No hay archivo de test nuevo en esta tarea: la cobran los candados que ya existen (`tests/Feature/DocumentacionAlDiaTest.php`, `tests/Unit/ChangelogTest.php`, `tests/Feature/ConfiguracionDelSegundoFactorTest.php`).

**Paso 1 — `docs/DESPLIEGUE.md`:** insertar el bloque siguiente inmediatamente ANTES del encabezado `### El canal autónomo: una versión nueva sin catálogo externo`. En el bloque, `§§§` es un encabezado de tercer nivel: al copiarlo, reemplazar cada `§§§` por `###`.

```markdown
§§§ Segundo factor en la app de terreno

El ingreso de la app puede pedir un segundo paso. Lo gobierna el interruptor `segundo-factor-de-terreno`
(`config/features.php`), que **nace apagado** y se cambia desde el panel: «Interruptores del sistema», sólo el
administrador, con motivo; queda en el registro de actividad (`interruptores`). También por consola:
`php artisan feature segundo-factor-de-terreno encendida|apagada`.

**Cómo funciona, encendido:**

1. `POST /api/terreno/token` con correo, contraseña, `dispositivo` y `acepta_segundo_factor: true`. Con
   credenciales buenas responde **202** con un desafío y **sin token**. Con credenciales malas responde el mismo
   422 de siempre.
2. `POST /api/terreno/token/verificar` con el desafío, el método y el código. Si calza, entrega el token de
   siempre (habilidad `terreno`, 30 días).
3. `POST /api/terreno/token/reenviar` pide otro código por correo.

Métodos en la app: aplicación autenticadora, código por correo y código de recuperación. La passkey no (necesita
un navegador). Toda cuenta con correo tiene al menos el código por correo; el autenticador y los códigos de
recuperación se registran en el panel web, en «Métodos de verificación».

**Se pide una vez por ingreso, no en cada apertura.** El token dura 30 días: mientras siga vivo, la app no
vuelve a pedir contraseña ni código. No hay «recordar este teléfono». Se vuelve a pedir al cerrar sesión, al
vencer el token, al rotar la contraseña, al revocar los tokens o al perder el rol.

**El desafío** es un secreto aleatorio: vale 10 minutos, una sola vez y 5 intentos, y sólo para el nombre de
dispositivo que lo abrió. En Redis se guarda su huella, no el desafío. Muere solo si la cuenta cambia de
contraseña, pierde el rol o se desvincula. La app lo tiene sólo en memoria: si se cierra, se vuelve a la
contraseña.

**Topes.** Son por cuenta, nunca por IP (las patrullas comparten la IP de la operadora), y son los MISMOS del
panel, con los mismos contadores: 5 intentos por minuto, 30 por día, 5 fallos por código, 3 reenvíos cada 5
minutos. Probar por la app y por el panel gasta el mismo presupuesto. Un patrullero bloqueado por el tope
diario espera al día siguiente; `php artisan panel:codigo-de-rescate` le da un código que se usa **en el panel
web**, no en la app.

**Bitácora.** Cada ingreso verificado o fallido queda en `activity_log`, canal `mfa`, con `via: terreno` y el
método. Nunca el código, el desafío ni la IP en claro.

**La app anterior.** Un APK que no conoce el segundo paso no manda `acepta_segundo_factor` y, con el
interruptor encendido, recibe el mismo **426** de la versión mínima: muestra «actualiza la app» y no puede
ingresar. Las sesiones que ya tenía abiertas siguen funcionando hasta que venza su token.

**Orden para encenderlo (no saltarse pasos):**

1. Desplegar el servidor con el interruptor **apagado**. Nada cambia para la flota.
2. Publicar el APK que trae el segundo paso (otra pieza: versión, firma y canal de actualización) y esperar a
   que toda la flota lo tenga instalado.
3. Subir `TERRENO_VERSION_MINIMA` al `versionCode` de ese APK (ver «Versión mínima de la app de terreno (426)»).
4. Comprobar que cada patrullero puede recibir su correo institucional en terreno, o que registró la
   aplicación autenticadora y guardó sus códigos de recuperación.
5. Encender el interruptor desde el panel, con el motivo.
6. Probar con una cuenta real: contraseña, código, turno cargado. Revisar el canal `mfa` de la bitácora.

**Vuelta atrás:** apagar el interruptor. Surte efecto en la petición siguiente, sin desplegar; la app vuelve a
entrar con correo y contraseña. Las sesiones abiertas no cambian.

**Lo que NO hace:** no cierra las sesiones que ya estaban abiertas al encenderlo. Para obligar a toda la flota a
pasar por el segundo factor: `php artisan terreno:revocar-tokens` (ver «Ventana de revocación de tokens»).
```

**Paso 2 — `config/muni-mfa.php`:** en el comentario que antecede a `'eximir_tokens_personales' => true,` (el que empieza con «La app de terreno firma `/broadcasting/auth` con un token personal»), agregar al final, antes de la línea de la clave, estas tres líneas de comentario. El valor NO se cambia:

```php
    // El token ya no nace sólo con la contraseña cuando el interruptor
    // `segundo-factor-de-terreno` está encendido: lo emite el segundo paso
    // (`SegundoFactorDeTerrenoController`). La exención de acá sigue igual.
```

**Paso 3 — `CHANGELOG.md`:** agregar como PRIMERA viñeta de `## [Sin publicar]` → `### Agregado`:

```markdown
- **Segundo factor al ingresar a la app de terreno.** Con el interruptor `segundo-factor-de-terreno` encendido («Interruptores del sistema», sólo el administrador, con motivo), el ingreso de la app tiene dos pasos: después del correo y la contraseña pide un código de la aplicación autenticadora, del correo o de recuperación, y recién entonces entrega la sesión. Se pide una vez por ingreso (la sesión dura 30 días). Los topes son por cuenta y son los mismos del panel. Cambiar la contraseña, perder el rol o desvincular la cuenta invalida un ingreso a medias. **Nace apagado: al desplegar no cambia nada.** No hay migraciones ni variables nuevas. **Antes de encenderlo** toda la flota debe tener un APK que conozca el segundo paso (se publica aparte): una app anterior recibe «actualiza la app» y no puede ingresar. Orden y vuelta atrás: `docs/DESPLIEGUE.md`, «Segundo factor en la app de terreno». Candados: `tests/Feature/SegundoFactorDeTerreno/`, `resources/app-terreno/api-segundo-factor.test.ts`, `resources/app-terreno/turno-segundo-factor.test.ts`, `resources/app-terreno/ui/PantallaDeSegundoFactor.test.tsx`, `resources/app-terreno/ui/IngresoEnDosPasos.test.tsx`.
```

**Paso 4 — el contador del README:** `tests/Feature/DocumentacionAlDiaTest.php:291-311` exige que el número de `README.md` («4750+ pruebas», `README.md:54`) no supere las pruebas reales ni quede más de 100 por debajo. En `b9b86651` hay 4779 declaraciones; este plan agrega alrededor de 45 en `tests/Feature`. El resultado queda dentro del margen: **el README no se toca**. Si en `<<BASE>>` el test falla por ese número, se sube el número del README al múltiplo de 50 inmediatamente inferior al total real, en un commit `docs:` aparte.

**Paso 5 — verde:**

```bash
bash "$S/verificar.sh" segundo-factor-apk 5 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DocumentacionAlDiaTest.php tests/Unit/ChangelogTest.php tests/Feature/ConfiguracionDelSegundoFactorTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" segundo-factor-apk 5 './vendor/bin/pint --test config/muni-mfa.php config/features.php'
```

Esperado: `exit=0` en los dos.

**Paso 6 — commit:**

```bash
git commit --only -- docs/DESPLIEGUE.md CHANGELOG.md config/muni-mfa.php -m "docs(terreno): flujo, encendido y vuelta atrás del segundo factor de la app"
```

**Aceptación:**

- `docs/DESPLIEGUE.md` tiene la sección «Segundo factor en la app de terreno» con el flujo, los topes, el orden de encendido (servidor apagado → APK publicado → encender) y la vuelta atrás.
- `CHANGELOG.md` lo anota en «Sin publicar» diciendo que nace apagado.
- Los candados de documentación siguen en verde.

## Verificación final

Después del commit de la Tarea 5, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" segundo-factor-apk final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" segundo-factor-apk final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" segundo-factor-apk final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia'
bash "$S/verificar.sh" segundo-factor-apk final 'npm run test:js'
bash "$S/verificar.sh" segundo-factor-apk final 'node --test tests/js/*.test.js'
bash "$S/verificar.sh" segundo-factor-apk final 'npx tsc --noEmit'
bash "$S/verificar.sh" segundo-factor-apk final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" segundo-factor-apk final './vendor/bin/pint --test'
bash "$S/verificar.sh" segundo-factor-apk final 'red-team-fuzzer --base <<BASE>> .'
bash "$S/verificar.sh" segundo-factor-apk final 'universal-pattern-detector --with-semgrep --base <<BASE>> .'
bash "$S/verificar.sh" segundo-factor-apk final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|node_modules/|public/build/)")"'
```

- Las dos primeras son la suite de Pest en dos mitades por orden alfabético (un solo proceso con toda la suite agota la memoria). `tests/Feature/SegundoFactorDeTerreno/` cae en la segunda mitad.
- Antes de correr, reemplazar `<<BASE>>` por el commit real del que partió la rama (el mismo de `base.txt`).
- Si falla un test que no es de este cambio, se comprueba en un worktree limpio de `<<BASE>>` con el mismo comando; si allá también falla, se anota en `reporte.md` y no se toca.
- Si `pint --test` marca un archivo de este plan, se corrige con `./vendor/bin/pint <archivo>` y se deja en un commit `style(terreno): ...` aparte, sólo de esos archivos.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan. Del detector de patrones sólo obliga un hallazgo con `conveniencia.conveniente == true`.
- En `.superpowers/minimax/segundo-factor-apk/reporte.md`: `git log --oneline -6` y las últimas 30 líneas de `verificacion.txt`.
- UI: este plan no verifica la pantalla en un teléfono ni en un navegador. Queda para la revisión de rama: capturas de «Confirma que eres tú» en teléfono, claro y oscuro, los cuatro estados de cada control, recorrido completo con teclado y medición de contraste (`revisor-a11y`), y una prueba en un teléfono real de que el teclado ofrece el código (`one-time-code`).
- Zona sensible: la aprobación del revisor queda provisional hasta que la confirme otra casa. Después del `APROBADO`, reproducir a mano los casos frontera contra el stack de pruebas (desafío reutilizado, vencido, de otro dispositivo, bloqueo por cuenta): el arquitecto aprueba el plan, no ejecuta el código.
- Después de construir, comprobar que la skill y el arnés no cambiaron (`git -C ~/.claude/skills/minimax-con-arquitecto-claude status --porcelain` vacío).

## Decisiones para el dueño

Ninguna bloquea la construcción; todas se pueden cambiar después sin rehacer el plan.

1. **El texto del correo.** Se usa la notificación del paquete, que dice «Alguien está entrando al panel de administración». Para la app es impreciso. Opciones: dejarlo así (cero código), o un plan aparte con una notificación propia («…a la app de terreno»). Recomendación: plan aparte antes de encender.
2. **¿Alcanza el código por correo en terreno?** Con el método mínimo actual (`metodo_minimo => null`) toda cuenta puede entrar con el código por correo. Un patrullero sin señal de datos o sin acceso a su correo en el teléfono queda fuera. Recomendación: antes de encender, que cada patrullero registre la aplicación autenticadora (funciona sin señal) y guarde sus códigos de recuperación.
3. **Apagar desde el panel.** El interruptor se enciende y se apaga desde el panel, con motivo y traza. Apagar un control de seguridad con un clic es cómodo y es un riesgo si se compromete una cuenta de administrador. Alternativa: dejarlo sólo por consola (quitarlo de la lista administrable).
4. **Cerrar las sesiones abiertas al encender.** Encender no revoca los tokens vivos (hasta 30 días). Si se quiere que toda la flota pase por el segundo factor desde el primer día, hay que correr `terreno:revocar-tokens` al encender.
5. **Cuándo encenderlo.** Depende de publicar el APK nuevo (otra pieza) y de tener la flota al día. Este plan no lo decide.

## Lo que nunca se afloja

- **Sin código válido no hay token.** Con el interruptor encendido, `POST /api/terreno/token` no entrega un token bajo ninguna rama. El único lugar que llama a `respuestaConToken()` con el interruptor encendido es el final de `SegundoFactorDeTerrenoController::resolver()`, después de `$metodo->verificar()`.
- **Los topes van antes de comprobar** y por cuenta, con las llaves del paquete (`mfa:{id}`, `mfa-dia:{id}`, `mfa-fallos:{id}`, `mfa-reenvio:{id}`, `mfa-envio:{id}`). No se crean llaves paralelas ni se limpia el tope diario al acertar. Ningún tope de cuenta va por IP.
- **Un desafío que no resuelve no toca contadores de cuenta** ni escribe en la bitácora.
- **Una sola respuesta para todo desafío que no sirve** (`desafio_vencido`). No se agregan códigos de error que distingan «no existe» de «venció» o «de otro dispositivo».
- **El 422 de credenciales malas no cambia**: mismo cuerpo, dentro del mismo `Timebox`. El 426 del cliente viejo sale antes de mirar la cuenta.
- **El desafío se guarda sólo como huella** y no lleva correo, código ni contraseña. No se registra en ningún log.
- **El código nunca se escribe**: ni en la bitácora, ni en un log, ni en una respuesta. `show_code` del paquete no se usa en la app.
- **El cliente no persiste el desafío**: ni `Preferences`, ni `localStorage`, ni el estado del store.
- **Las rutas nuevas no llevan `auth:sanctum`, `web` ni `mfa`**, y sí `ExigirVersionMinimaDeTerreno` y `throttle:terreno-segundo-factor`.
- **Los tests no se debilitan.** Los archivos nuevos se copian tal cual. De los existentes sólo cambian: `CambiadorDeInterruptoresTest.php` (la lista pasa a nombrar dos interruptores), `InterruptoresDelSistemaPaginaTest.php` (un caso ve los dos) y `Terreno.test.tsx` (dos entradas agregadas al doble). `TokenAppTerrenoTest.php`, `MfaDelPaqueteTest.php`, `ApiExigeSegundoFactorTest.php` y `PantallaDeIngreso.test.tsx` no se tocan.
- **Sin migraciones, sin variables de entorno nuevas y sin tocar `vendor/`.** Si algo pareciera necesitarlo, se escribe `bloqueo.md`.
- **Sin estado en memoria del servidor.** Ninguna clase nueva guarda propiedades estáticas: bajo Octane todo lo compartido vive en la caché.
- **El interruptor nace apagado** en `config/features.php`. No se enciende en ningún seeder, comando ni prueba que deje estado.

## Fuera de alcance

- **Subir la versión del APK, compilarlo, firmarlo y publicarlo** (etiqueta, `apk.yml`, `TERRENO_VERSION_*`, catálogo de dispositivos). Es otra pieza.
- **Encender el interruptor** en cualquier ambiente, subir `TERRENO_VERSION_MINIMA` y correr `terreno:revocar-tokens`.
- **Passkey / WebAuthn en la app** (necesita credenciales nativas de Android y un diseño propio).
- **«Recordar este teléfono»**, biometría del teléfono para abrir la app y cualquier acortamiento de los 30 días del token.
- **Un identificador real por aparato** (hoy la app manda siempre `app-terreno`): la ligadura del desafío al dispositivo queda con el nombre declarado.
- **Una notificación de correo propia** para el código de la app (el texto del paquete habla del panel) y cualquier cambio en `muni-graneros/laravel-muni-mfa`.
- **Registrar el autenticador o emitir códigos de recuperación desde la app**: se hace en el panel web.
- **Aceptar el código de rescate en la app.**
- **Subir el método mínimo** (`metodo_minimo`) para exigir autenticador a los patrulleros.
- **La vista de demostración** (`SesionesDeDemoController`) y el espejo del APK: emiten su sesión por otro camino y no cambian.
- **Sumar la pantalla nueva a los recorridos visuales o al manual** (`sin-guion.test.tsx`, capturas del manual, video tutorial).
- `git push`, PR, merge, despliegue y cualquier acción sobre producción o sobre el repositorio de secretos.

PLAN_LISTO
