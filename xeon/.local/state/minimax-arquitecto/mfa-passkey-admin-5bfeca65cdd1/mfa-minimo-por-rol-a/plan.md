# Plan A: laravel-muni-mfa, mínimo de MFA por rol, el núcleo (política, ajustes, exigencia y rescate)

## Datos de cliente: no

## Zona sensible: sí (autenticación y segundo factor)

## Objetivo
César aprobó (6-dic) exigir passkeys en los accesos administrativos municipales. El paquete ya tiene passkeys (`Metodos/Passkey`, fuerza 3). Falta exigirlas **por rol**. Hoy `metodo_minimo` es uno solo para todo el sistema (`config/muni-mfa.php:43`, `PoliticaMfa::metodoMinimo`).

El trabajo se parte en dos slugs que se sellan por separado:
- **Este plan (A)** trae el núcleo: lo necesario para que el mínimo se cumpla y tenga salida.
- **El plan B** (`mfa-minimo-por-rol-b`) va después del merge de A: gracia, avisos en texto, auditoría y documentación completa.

Qué entrega A:
1. Un mapa `minimo_por_rol` (rol → método). Sin configurarlo, el comportamiento no cambia.
2. `PoliticaMfa::metodoMinimo()` aplica el más fuerte entre el mínimo global y el del rol.
3. `/mfa/ajustes` no deja apagar los canales que el mapa exige y no se abre a la cuenta que tiene pendiente el método de su rol.
4. `ExigirSegundoFactor` revisa el mínimo del rol en **cada petición**, sin marca de sesión. La cuenta que no cumple va a `route('mfa.metodos')`.
5. El código de rescate (`panel:codigo-de-rescate`) entra en una cuenta del mapa aunque el correo no alcance el mínimo, cumpla o no la cuenta su mínimo. Es la salida de quien no tiene el método o perdió el dispositivo.

**A no trae gracia.** Configurado el mapa, quien no cumple solo entra con rescate. Lo dicen el CHANGELOG y el README: no activar en producción antes de la versión con gracia (plan B).

Es zona sensible (autenticación). La construye el constructor del flujo y la revisa otra casa (revisión en zona sensible). El push, el PR y el tag los hace César.

## Diagnóstico (archivo:línea, worktree `feature/claude-mfa-minimo-por-rol-20261206`, base `4bc09b0`)
1. `src/Support/PoliticaMfa.php:31-36`: `metodoMinimo(Authenticatable $usuario)` ignora a `$usuario` y lee solo `config('muni-mfa.metodo_minimo')`. El contrato `Contratos/PoliticaDeMfa.php:14` ya recibe la cuenta.
2. `src/Support/SelectorDeMetodos.php`:
   - `:47-60`: `disponibles()` filtra con `$politica->metodoMinimo($usuario)` (`:51`). Con un mínimo inalcanzable, la lista queda vacía.
   - `:114-140`: `seguiriaCumpliendoSin($usuario, $id, $sigueRegistrado = false)` devuelve `true` con mínimo `null`. Rechaza quitar la única credencial del método mínimo.
   - `:213-226`: `fuerzaDe()` es privada.
3. `src/Livewire/VerificarMfa.php`:
   - `:175`: `mount()` hace `$this->metodo = app(SelectorDeMetodos::class)->primero($usuario)?->id() ?? 'email';`.
   - `:286-311`: `prepararCorreo()` reutiliza un código vigente (`CodigoPendiente::estaVigente`) y no manda otro.
   - `:679-689`: `verificar()` llama a `$selector->elegir($usuario, $this->metodo)` dentro de `try`. El `catch (AuthorizationException)` llama a `$selector->descartarDesafioDe($this->metodo)`, agrega el error «El método MFA seleccionado no está permitido.», despacha `mfa-fallido` y hace `return`. Con un mínimo mayor que el correo, el código de rescate (que vive en la columna del correo, `CodigoPendiente::esDeRescate`) nunca llega a comprobarse.
   - `:892-894`: rama del correo al acertar, `StepUp::completarCon('email');` y luego `$this->redirectAfterVerification();`.
4. `src/Support/AjustesMfa.php`:
   - `:214-218`: `canalesProtegidosPorLaPolitica()` devuelve `[]` con `PoliticaMfa`.
   - `:356`: punto de corte en `guardar()`.
   - `src/Livewire/AjustesMfa.php:244` y `:254-259` hacen el mismo corte en la pantalla (`proyeccionValida`).
   - Con `minimo_por_rol = ['super_admin' => 'passkey']` y el mínimo global en `null`, hoy se podría apagar la passkey y ningún administrador entraría.
5. `src/Http/Middleware/ExigirSegundoFactor.php`:
   - `:59-61`: con `enabled` en `false` sale antes de todo.
   - `:82-92`: solo mira `MarcaDeVerificacion::estaVerificada()`.
   - `:104-128` (`estaExenta`): exime `mfa.verify`, las salidas y `exentas`.
6. `routes/web.php:67-82`: `mfa.metodos`, `mfa.respaldo`, `mfa.passkey.register.options` y `mfa.passkey.register` solo llevan `mfa.verificado`, no `mfa`. Si un sistema mete `mfa` en su grupo `web` y no se eximen por nombre, hace un bucle.
7. Fixtures:
   - `tests/Fixtures/Usuario.php` no tiene `hasRole`, y `composer.json` no trae `spatie/laravel-permission`.
   - `src/Support/CerrojoDeCuenta.php:55` relee la cuenta con `fresh()`.
   - `src/Console/CodigoDeRescate.php:52` y `:180` buscan la cuenta con `auth.providers.users.model`.
   - Por eso los roles de prueba van en un **mapa estático por id**.
8. `src/Support/AjustesMfa.php:310-316`: el patrón para roles es `method_exists($usuario, 'hasRole')` más `hasRole($rol)`.
9. Fuerzas: `email` 1, `telegram` 1, `whatsapp` 1, `totp` 2, `passkey` 3, `recuperacion` 0 (último recurso, `fuerzaPara`, `SelectorDeMetodos.php:249-251`). Se obtienen con `app(MfaChannelRegistry::class)->obtener($id)->fuerza()`, que lanza `InvalidArgumentException` con un id desconocido (`AjustesMfa.php:162-166`).

## Patrones de diseño (Refactoring Guru)
- **Strategy** (ya existe: `PoliticaDeMfa`). La estrategia por omisión `PoliticaMfa` se amplía con el mapa por rol. No se crea otra estrategia.
- **Chain of Responsibility** (ya existe: la pila de middleware). `ExigirSegundoFactor` agrega un eslabón después de la marca de verificación. No se crea otro middleware que los sistemas tengan que registrar.
- La regla vive en un solo lugar: la clase final `MinimoPorRol`, con métodos estáticos. En A son `mapa`, `fuerzaDe`, `para`, `cumple`, `pendiente`, `registrable` y `admiteRescatePorCorreo`. No son puros: leen la configuración, el contenedor y la petición.
- **Sin recursión:** `MinimoPorRol` no invoca métodos de `PoliticaDeMfa` ni de `SelectorDeMetodos`. Solo puede comprobar con `instanceof` qué política está enlazada (`admiteRescatePorCorreo`, condición 1). Las fuerzas las lee del registro de canales.

## Paso 0. Suite base (antes de la Tarea 1)
- Comprobar que existen `vendor/` y los repos hermanos `../laravel-muni-ui` y `../laravel-muni-shared` (repositorios `path` de `composer.json`). Si falta alguno, **parar y reportarlo**: no correr `composer install` (sin red) ni copiar `vendor/` de otro checkout.
- Correr la suite base sin tocar nada: `bash $S/verificar.sh mfa-minimo-por-rol-a 0 'XDEBUG_MODE=off vendor/bin/pest --colors=never'`. Si falla, **parar y reportarlo**: el plan supone la base en verde.
- **Resultado medido de la base: ninguno.** El arquitecto no pudo correrla el 6-dic. El primer intento usó el `vendor/` de otro checkout, al que le faltaba `spatie/laravel-passkeys`. En el segundo, el `composer update` del coordinador no terminó en más de 10 minutos. El `verificacion.txt` de este paso es la única medición de la base.

## Tarea 1. MinimoPorRol y la política

### Archivos
- `config/muni-mfa.php` (modificar)
- `src/Support/MinimoPorRol.php` (nuevo)
- `src/Support/PoliticaMfa.php` (modificar)
- `tests/Fixtures/UsuarioConRoles.php` (nuevo)
- `tests/Feature/MinimoPorRolTest.php` (nuevo)

### Implementación
1. En `config/muni-mfa.php`, justo después de `'metodo_minimo' => null,` (`:43`), agregar un bloque de comentario en español con el estilo del archivo y la clave `'minimo_por_rol' => [],`. Es un mapa rol → id de método, por ejemplo `['super_admin' => 'passkey', 'admin' => 'passkey']`. Vacío por omisión: no cambia nada. El comentario debe decir, literalmente:
   - Gana el más fuerte entre `metodo_minimo` y el del rol. Con dos roles del mapa, el método más fuerte.
   - Un id desconocido (`'pasky'`), un método de último recurso (`'recuperacion'`), un método fuera de `metodos_permitidos` o un canal apagado no lo cumple nadie, y **tampoco sirve el código de rescate**: las cuentas de ese rol no entran al panel hasta corregir la configuración.
   - Desde que se configura, la cuenta del rol que no tiene el método queda con el panel cerrado hasta registrarlo. Mientras tanto solo entra con un código de rescate (`php artisan panel:codigo-de-rescate`), si el método exigido se puede registrar en este sistema.
   - Con el método del rol pendiente, la cuenta tampoco entra a `/mfa/ajustes`.
   - Solo cuenta el rol según `hasRole()`. Un sistema sin roles no se ve afectado.
   - Con el segundo factor apagado (`enabled`) no se exige nada.
2. Crear `src/Support/MinimoPorRol.php`: `final class MinimoPorRol`, namespace `Muni\Mfa\Support`, `declare(strict_types=1)`. Imports: `Illuminate\Contracts\Auth\Authenticatable`, `InvalidArgumentException`, `Muni\Mfa\Contratos\MetodoMfaDeUltimoRecurso` y `Muni\Mfa\Contratos\PoliticaDeMfa`. Métodos:
   - `public static function mapa(): array` (`@return array<string, string>`). Lee `config('muni-mfa.minimo_por_rol')`. Si no es arreglo, devuelve `[]`. Conserva solo las entradas con clave `string` no vacía y valor `string` no vacío.
   - `public static function fuerzaDe(?string $id): int`. Con `null` devuelve `0`. Si no, toma `$canal = app(MfaChannelRegistry::class)->obtener($id)`:
     - con `InvalidArgumentException`, devuelve `PHP_INT_MAX`;
     - si `$canal instanceof MetodoMfaDeUltimoRecurso`, devuelve `PHP_INT_MAX` (su fuerza depende de la cuenta y no puede ser un mínimo);
     - en otro caso, `$canal->fuerza()`.
   - `public static function para(Authenticatable $usuario): ?string`. Devuelve `null` si `mapa()` está vacío o si la cuenta no tiene `hasRole` (`method_exists`). Si no, recorre el mapa y, entre los roles con `(bool) $usuario->hasRole($rol)`, devuelve el método de **mayor** `fuerzaDe()`. Si empatan, el primero del mapa. Si ningún rol calza, `null`.
   - `public static function cumple(Authenticatable $usuario, string $minimo): bool`. Calcula `$fuerzaMinima = self::fuerzaDe($minimo)`; si es `PHP_INT_MAX`, devuelve `false` sin recorrer nada. Si no, recorre `app(MfaChannelRegistry::class)->registrados()`. Para cada canal comprueba **en este orden**, y pasa al siguiente en cuanto una falla:
     1. no es `MetodoMfaDeUltimoRecurso`;
     2. `$canal->fuerza() >= $fuerzaMinima`;
     3. `in_array($canal->clave(), PoliticaMfa::permitidosDelSistema(), true)`;
     4. `$canal->habilitado()`;
     5. `$canal->disponiblePara($usuario)`, la única que puede tocar la base.

     Devuelve `true` con el primer canal que pasa las cinco, y `false` si ninguno pasa.
   - `public static function pendiente(Authenticatable $usuario): ?string`. Devuelve el método que exige el rol cuando la cuenta **no** lo cumple, y `null` en los demás casos. Se calcula una vez por petición y cuenta, en los atributos de la petición. No se usa estático ni `once()`, que bajo Octane vivirían más que la petición:
     ```php
     public const MEMO_PENDIENTE = 'muni-mfa.minimo-por-rol.pendiente';

     public static function pendiente(Authenticatable $usuario): ?string
     {
         $peticion = request();
         $cuenta = (string) $usuario->getAuthIdentifier();
         $memo = $peticion->attributes->get(self::MEMO_PENDIENTE);

         if (is_array($memo) && ($memo['cuenta'] ?? null) === $cuenta) {
             return is_string($memo['valor'] ?? null) ? $memo['valor'] : null;
         }

         $exigido = self::para($usuario);
         $valor = $exigido !== null && ! self::cumple($usuario, $exigido) ? $exigido : null;
         $peticion->attributes->set(self::MEMO_PENDIENTE, ['cuenta' => $cuenta, 'valor' => $valor]);

         return $valor;
     }
     ```
   - `public static function registrable(string $metodo): bool`. Es `true` si se cumplen las dos condiciones:
     - `self::fuerzaDe($metodo) < PHP_INT_MAX`;
     - en `app(MfaChannelRegistry::class)->registrados()` hay un canal que no es `MetodoMfaDeUltimoRecurso`, con `fuerza() >= self::fuerzaDe($metodo)`, que está en `PoliticaMfa::permitidosDelSistema()` y tiene `habilitado()`.
   - `public static function admiteRescatePorCorreo(Authenticatable $usuario): bool`. Dice cuándo el código de rescate por correo vale para una cuenta a la que el selector no le ofrece el correo. Devuelve `true` solo si se cumplen las cinco:
     1. `app(PoliticaDeMfa::class) instanceof PoliticaMfa`. Es solo un `instanceof`: no invoca la política. Con una política propia no se toca nada.
     2. `($exigido = self::para($usuario)) !== null`: la cuenta está en el mapa, **cumpla o no** su mínimo. La que lo cumple y perdió el dispositivo de su passkey (sin códigos de recuperación) también necesita la salida.
     3. `self::fuerzaDe($global) <= self::fuerzaDe('email')`, con `$global = config('muni-mfa.metodo_minimo')` normalizado igual que en `PoliticaMfa` (texto vacío o no texto vale `null`, y `null` vale 0). Lo que cierra el mínimo global sigue cerrado para el rescate, como hoy.
     4. `in_array('email', PoliticaMfa::permitidosDelSistema(), true)`.
     5. `self::registrable($exigido)`. Si el método exigido no se puede registrar, el rescate no tendría salida: el middleware mandaría a `mfa.metodos` para siempre.

     **Por qué es seguro:**
     - El rescate no lo pide la persona: lo emite un operador con acceso a la consola. `panel:codigo-de-rescate` cambia la contraseña por una temporal y cierra las sesiones (`RescateDeCuenta`).
     - El código es de un solo uso, vive poco y tiene su propio tope de fallos (`CodigoPendiente::fallosDeRescate`).
     - Es la misma confianza que el rescate ya tiene hoy para las cuentas sin mapa.
     - No salta el mínimo global, el correo no permitido ni una política propia.
3. Cambiar `PoliticaMfa::metodoMinimo()` a esta regla exacta (el plan B le agrega la gracia):
   ```php
   public function metodoMinimo(Authenticatable $usuario): ?string
   {
       $global = config('muni-mfa.metodo_minimo');
       $global = is_string($global) && $global !== '' ? $global : null;
       $delRol = MinimoPorRol::para($usuario);

       if ($delRol === null) {
           return $global;
       }

       if ($global === null) {
           return $delRol;
       }

       return MinimoPorRol::fuerzaDe($delRol) > MinimoPorRol::fuerzaDe($global) ? $delRol : $global;
   }
   ```
   `SelectorDeMetodos` y `AjustesMfa::metodoMinimo()` no se tocan.
4. Crear la fixture `tests/Fixtures/UsuarioConRoles.php`:
   ```php
   <?php

   declare(strict_types=1);

   namespace Muni\Mfa\Tests\Fixtures;

   use Illuminate\Database\Eloquent\Model;

   /**
    * Un `User` con roles, como el de los sistemas con Filament Shield, sin
    * depender de spatie/laravel-permission. Los roles viven en un mapa estático
    * por id (no en una columna): `CerrojoDeCuenta` relee la cuenta con `fresh()`
    * y un atributo sin columna se perdería. Cada prueba lo vacía en su
    * `beforeEach` con `olvidarRoles()`.
    */
   class UsuarioConRoles extends Usuario
   {
       /** @var array<string, array<int, string>> */
       private static array $rolesPorCuenta = [];

       /** @param array<int, string> $roles */
       public static function asignarRoles(Model $cuenta, array $roles): void
       {
           self::$rolesPorCuenta[(string) $cuenta->getKey()] = array_values($roles);
       }

       public static function olvidarRoles(): void
       {
           self::$rolesPorCuenta = [];
       }

       public function hasRole(string $rol): bool
       {
           return in_array($rol, self::$rolesPorCuenta[(string) $this->getKey()] ?? [], true);
       }
   }
   ```

### Test de aceptación: `tests/Feature/MinimoPorRolTest.php`
```php
<?php

declare(strict_types=1);

use Filament\Auth\MultiFactor\App\AppAuthentication;
use Illuminate\Support\Carbon;
use Muni\Mfa\Contratos\PoliticaDeMfa;
use Muni\Mfa\Support\MinimoPorRol;
use Muni\Mfa\Support\SelectorDeMetodos;
use Muni\Mfa\Tests\Fixtures\Usuario;
use Muni\Mfa\Tests\Fixtures\UsuarioConRoles;
use Spatie\LaravelPasskeys\Models\Passkey as PasskeyModel;

/*
| `muni-mfa.minimo_por_rol` sube el método mínimo según el rol de la cuenta
| (passkey a los administradores) sin tocar a las demás. Sin configurarlo,
| nada cambia.
*/
beforeEach(function (): void {
    config()->set('auth.providers.users.model', UsuarioConRoles::class);
    config()->set('muni-mfa.step_up.enabled', false);
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', []);
    UsuarioConRoles::olvidarRoles();
    $this->travelTo(Carbon::parse('2026-12-06 10:00:00'));
});

/**
 * Una cuenta con roles y los métodos pedidos. Sin códigos de recuperación:
 * la lista del selector queda exacta.
 *
 * @param  array<int, string>  $roles
 */
function cuentaConRolesParaElMinimo(array $roles, bool $passkey = false, bool $totp = false): UsuarioConRoles
{
    $cuenta = UsuarioConRoles::query()->findOrFail(Usuario::factory()->create()->id);
    UsuarioConRoles::asignarRoles($cuenta, $roles);

    if ($totp) {
        $cuenta->saveAppAuthenticationSecret(AppAuthentication::make()->generateSecret());
    }

    if ($passkey) {
        // `setRawAttributes`: el mutador de `data` de Spatie solo acepta un
        // PublicKeyCredentialSource.
        $llave = new PasskeyModel;
        $llave->setRawAttributes([
            'authenticatable_id' => $cuenta->getKey(),
            'name' => 'Llave del rol',
            'credential_id' => 'cred-rol-'.$cuenta->getKey(),
            'data' => '{}',
        ]);
        $llave->saveQuietly();
    }

    return $cuenta->refresh();
}

/** @return array<int, string> */
function idsDelSelectorConRoles(Usuario $cuenta): array
{
    return array_map(fn ($metodo): string => $metodo->id(), app(SelectorDeMetodos::class)->disponibles($cuenta));
}

it('sin minimo_por_rol nada cambia: el administrador ve sus tres métodos', function (): void {
    $admin = cuentaConRolesParaElMinimo(['super_admin'], passkey: true, totp: true);

    expect(MinimoPorRol::para($admin))->toBeNull()
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($admin))->toBeNull()
        ->and(idsDelSelectorConRoles($admin))->toBe(['passkey', 'totp', 'email']);
});

it('con passkey exigida al rol, el administrador solo puede usar la passkey', function (): void {
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    $admin = cuentaConRolesParaElMinimo(['super_admin'], passkey: true, totp: true);

    expect(MinimoPorRol::para($admin))->toBe('passkey')
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($admin))->toBe('passkey')
        ->and(idsDelSelectorConRoles($admin))->toBe(['passkey']);
});

it('una cuenta sin un rol del mapa no cambia', function (): void {
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    $funcionario = cuentaConRolesParaElMinimo(['funcionario'], totp: true);

    expect(MinimoPorRol::para($funcionario))->toBeNull()
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($funcionario))->toBeNull()
        ->and(idsDelSelectorConRoles($funcionario))->toBe(['totp', 'email']);
});

it('con dos roles del mapa gana el método más fuerte, sin importar el orden', function (array $mapa): void {
    config()->set('muni-mfa.minimo_por_rol', $mapa);
    $ambos = cuentaConRolesParaElMinimo(['admin', 'super_admin'], passkey: true, totp: true);
    $soloAdmin = cuentaConRolesParaElMinimo(['admin'], totp: true);

    expect(MinimoPorRol::para($ambos))->toBe('passkey')
        ->and(idsDelSelectorConRoles($ambos))->toBe(['passkey'])
        ->and(MinimoPorRol::para($soloAdmin))->toBe('totp')
        ->and(idsDelSelectorConRoles($soloAdmin))->toBe(['totp']);
})->with([
    'admin primero' => [['admin' => 'totp', 'super_admin' => 'passkey']],
    'super_admin primero' => [['super_admin' => 'passkey', 'admin' => 'totp']],
]);

it('un modelo sin hasRole no rompe y no tiene mínimo por rol', function (): void {
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    $cuenta = Usuario::factory()->create();
    $cuenta->saveAppAuthenticationSecret(AppAuthentication::make()->generateSecret());
    $cuenta->refresh();

    expect(method_exists($cuenta, 'hasRole'))->toBeFalse()
        ->and(MinimoPorRol::para($cuenta))->toBeNull()
        ->and(idsDelSelectorConRoles($cuenta))->toBe(['totp', 'email']);
});

it('el mínimo más fuerte entre el del sistema y el del rol es el que manda', function (): void {
    $cuenta = cuentaConRolesParaElMinimo(['funcionario'], passkey: true, totp: true);

    config()->set('muni-mfa.metodo_minimo', 'passkey');
    config()->set('muni-mfa.minimo_por_rol', ['funcionario' => 'email']);
    expect(app(PoliticaDeMfa::class)->metodoMinimo($cuenta))->toBe('passkey');

    config()->set('muni-mfa.metodo_minimo', 'email');
    config()->set('muni-mfa.minimo_por_rol', ['funcionario' => 'totp']);
    expect(app(PoliticaDeMfa::class)->metodoMinimo($cuenta))->toBe('totp');
});

it('quitar métodos respeta el mínimo del rol', function (): void {
    config()->set('muni-mfa.minimo_por_rol', ['admin' => 'passkey']);
    $admin = cuentaConRolesParaElMinimo(['admin'], passkey: true, totp: true);
    $funcionario = cuentaConRolesParaElMinimo(['funcionario'], passkey: true, totp: true);
    $selector = app(SelectorDeMetodos::class);

    expect($selector->seguiriaCumpliendoSin($admin, 'passkey'))->toBeFalse()
        ->and($selector->seguiriaCumpliendoSin($admin, 'passkey', true))->toBeTrue()
        ->and($selector->seguiriaCumpliendoSin($admin, 'totp'))->toBeTrue()
        ->and($selector->seguiriaCumpliendoSin($funcionario, 'passkey'))->toBeTrue()
        ->and($selector->seguiriaCumpliendoSin($funcionario, 'totp'))->toBeTrue();
});

it('sin gracia, el administrador sin passkey no tiene métodos', function (): void {
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    $admin = cuentaConRolesParaElMinimo(['super_admin'], totp: true);

    expect(MinimoPorRol::pendiente($admin))->toBe('passkey')
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($admin))->toBe('passkey')
        ->and(idsDelSelectorConRoles($admin))->toBe([]);
});

it('un método de último recurso en el mapa se trata como un id desconocido', function (): void {
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'recuperacion']);
    $admin = cuentaConRolesParaElMinimo(['super_admin'], passkey: true, totp: true);

    expect(MinimoPorRol::fuerzaDe('recuperacion'))->toBe(PHP_INT_MAX)
        ->and(MinimoPorRol::cumple($admin, 'recuperacion'))->toBeFalse()
        ->and(MinimoPorRol::pendiente($admin))->toBe('recuperacion');
    // El selector no se aserta acá: calcula la fuerza de la recuperación por
    // cuenta (`fuerzaPara`) y puede ofrecer la passkey. La puerta del panel
    // es `pendiente()`, que la cierra igual (Tarea 3).
});

it('un id de método desconocido en el mapa no lo cumple nadie', function (): void {
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'pasky']);
    $admin = cuentaConRolesParaElMinimo(['super_admin'], passkey: true, totp: true);

    expect(MinimoPorRol::para($admin))->toBe('pasky')
        ->and(MinimoPorRol::fuerzaDe('pasky'))->toBe(PHP_INT_MAX)
        ->and(MinimoPorRol::cumple($admin, 'pasky'))->toBeFalse()
        ->and(MinimoPorRol::pendiente($admin))->toBe('pasky')
        ->and(idsDelSelectorConRoles($admin))->toBe([]);
});

it('con el canal passkey apagado, la passkey registrada no cumple el mínimo', function (): void {
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    config()->set('muni-mfa.canales.passkey.enabled', false);
    $admin = cuentaConRolesParaElMinimo(['super_admin'], passkey: true, totp: true);

    expect(MinimoPorRol::cumple($admin, 'passkey'))->toBeFalse()
        ->and(idsDelSelectorConRoles($admin))->toBe([]);
});

it('registrable dice si el método exigido se puede inscribir en este sistema', function (): void {
    expect(MinimoPorRol::registrable('passkey'))->toBeTrue()
        ->and(MinimoPorRol::registrable('totp'))->toBeTrue()
        ->and(MinimoPorRol::registrable('pasky'))->toBeFalse()
        ->and(MinimoPorRol::registrable('recuperacion'))->toBeFalse();

    config()->set('muni-mfa.canales.passkey.enabled', false);
    expect(MinimoPorRol::registrable('passkey'))->toBeFalse()
        ->and(MinimoPorRol::registrable('totp'))->toBeTrue();

    config()->set('muni-mfa.metodos_permitidos', ['email', 'recuperacion']);
    expect(MinimoPorRol::registrable('totp'))->toBeFalse();
});

it('la fuerza sale del registro de canales', function (): void {
    expect(MinimoPorRol::fuerzaDe(null))->toBe(0)
        ->and(MinimoPorRol::fuerzaDe('email'))->toBe(1)
        ->and(MinimoPorRol::fuerzaDe('totp'))->toBe(2)
        ->and(MinimoPorRol::fuerzaDe('passkey'))->toBe(3);
});

it('un mapa mal formado se ignora entrada por entrada', function (mixed $mapa): void {
    config()->set('muni-mfa.minimo_por_rol', $mapa);
    $admin = cuentaConRolesParaElMinimo(['super_admin', 'admin'], totp: true);

    expect(MinimoPorRol::mapa())->toBe([])
        ->and(MinimoPorRol::para($admin))->toBeNull()
        ->and(idsDelSelectorConRoles($admin))->toBe(['totp', 'email']);
})->with([
    'texto en vez de mapa' => ['passkey'],
    'valores vacíos o no texto' => [['super_admin' => '', 'admin' => ['passkey'], 5 => 'passkey']],
]);

it('un mapa mixto conserva las entradas válidas: una entrada mala no anula el mapa entero', function (): void {
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey', 'admin' => '', 5 => 'totp']);
    $admin = cuentaConRolesParaElMinimo(['super_admin', 'admin'], passkey: true, totp: true);

    expect(MinimoPorRol::mapa())->toBe(['super_admin' => 'passkey'])
        ->and(MinimoPorRol::para($admin))->toBe('passkey')
        ->and(idsDelSelectorConRoles($admin))->toBe(['passkey']);
});
```

### Verificación de la tarea 1
- Rojo: `bash $S/verificar.sh mfa-minimo-por-rol-a 1 --rojo 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/MinimoPorRolTest.php'`
- Verde: `bash $S/verificar.sh mfa-minimo-por-rol-a 1 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/MinimoPorRolTest.php tests/Feature/MfaSeleccionTest.php tests/Feature/MfaQuitarRespetaLaPoliticaTest.php tests/Feature/MfaDesafioPorMetodoTest.php tests/Feature/MfaCodigoDeRecuperacionEnDesafioTest.php tests/Feature/StepUpNoCuentaLaRecuperacionTest.php tests/Feature/MfaBajaAtomicaTest.php tests/Feature/AjustesRespetanElMinimoTest.php tests/Feature/AjustesRespetanLaPoliticaPropiaTest.php tests/Unit/AjustesMfaTest.php'`

Commit: `git -c core.fsmonitor=false commit --only -- config/muni-mfa.php src/Support/MinimoPorRol.php src/Support/PoliticaMfa.php tests/Fixtures/UsuarioConRoles.php tests/Feature/MinimoPorRolTest.php`

## Tarea 2. Los ajustes protegen los canales que exige el mapa

### Archivos
- `src/Support/AjustesMfa.php` (modificar)
- `src/Support/AjusteMfaNoPermitido.php` (modificar)
- `src/Livewire/AjustesMfa.php` (modificar)
- `tests/Feature/AjustesRespetanElMinimoTest.php` (agregar casos al final; **no** tocar los existentes ni el `beforeEach`)

`MinimoPorRol` está en el mismo namespace que `src/Support/AjustesMfa.php`: no hace falta importarlo allí. En `src/Livewire/AjustesMfa.php` no se usa directamente.

### Implementación
1. En `AjustesMfa` (servicio), nuevo método público `canalesProtegidosPorElMinimoPorRol(): array` (`@return array<int, string>`):
   - Si `MinimoPorRol::mapa()` está vacío, devuelve `[]`.
   - `$fuerzas` son las `MinimoPorRol::fuerzaDe($metodo)` de los valores del mapa con `1 < fuerza < PHP_INT_MAX`. Las de fuerza ≤ 1 se descartan porque el correo las cumple y el correo no se apaga. Los ids que nadie cumple también se descartan. Si no queda ninguna, devuelve `[]`.
   - `$umbral = min($fuerzas)`. Hay que proteger lo que cumpliría a cualquiera de las cuentas exigentes, porque una cuenta puede tener solo uno de esos canales.
   - Recorre `$this->claves()` igual que `canalesProtegidosPorLaPolitica()`. Salta `email`, `step_up`, las claves que `obtener()` no conoce y los `MetodoMfaDeUltimoRecurso`. Devuelve, en el orden de `claves()`, las claves con `fuerza() >= $umbral`.
   - No depende del binding de la política: el mapa es configuración del paquete.
2. `AjusteMfaNoPermitido::protegidoPorElMinimoPorRol(string $clave): self` con el mensaje `'El mínimo por rol de este sistema (muni-mfa.minimo_por_rol) puede exigir «'.$clave.'» a algunas cuentas: no se puede apagar desde esta pantalla.'`
3. En `AjustesMfa::guardar()`, justo después del corte de `canalesProtegidosPorLaPolitica()` (`:356`) y antes del cerrojo, agregar `if (! $valor && in_array($clave, $this->canalesProtegidosPorElMinimoPorRol(), true)) { throw AjusteMfaNoPermitido::protegidoPorElMinimoPorRol($clave); }`.
4. En `Livewire/AjustesMfa::proyeccionValida()`:
   - Calcular `$protegidosPorRol = $ajustes->canalesProtegidosPorElMinimoPorRol();` junto a `$protegidos` (`:244`).
   - Agregar un bloque igual al de `:254-259` con ese arreglo y el mensaje nuevo.
   - El orden de los cortes es: correo, política propia, mínimo por rol.
5. `cumpleElMinimo()` **no** se toca. Proyectar el mínimo del rol dejaría apagar TOTP si queda la passkey, y eso deja fuera a una cuenta del mapa que solo tiene TOTP.

### Test de aceptación: agregar al final de `tests/Feature/AjustesRespetanElMinimoTest.php`
```php
it('con minimo_por_rol que exige passkey, el servicio no deja apagar la passkey', function (): void {
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    $ajustes = app(ServicioDeAjustes::class);

    expect($ajustes->canalesProtegidosPorElMinimoPorRol())->toBe(['passkey']);

    expect(fn () => $ajustes->guardar($this->superadmin, 'passkey', false, 'apagar la passkey'))
        ->toThrow(AjusteMfaNoPermitido::class, 'mínimo por rol');

    expect(DB::table('mfa_settings')->count())->toBe(0)
        ->and($ajustes->habilitado('passkey'))->toBeTrue();
});

it('con minimo_por_rol que exige passkey, la pantalla no deja apagar la passkey ni guarda a medias', function (): void {
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);

    // TOTP (permitido) y passkey (protegida) en la MISMA petición: si el corte
    // no estuviera en `proyeccionValida()`, el bucle de `guardar()` del
    // servicio rechazaría la passkey pero dejaría escrita la fila de TOTP.
    livewire(AjustesMfa::class)
        ->set('valores.totp', false)
        ->set('valores.passkey', false)
        ->set('motivo', 'apagar la passkey desde la pantalla')
        ->call('guardar')
        ->assertHasErrors('valores.passkey');

    expect(DB::table('mfa_settings')->count())->toBe(0);
});

it('con minimo_por_rol que exige passkey, apagar TOTP se acepta: la passkey sigue encendida', function (): void {
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);

    app(ServicioDeAjustes::class)->guardar($this->superadmin, 'totp', false, 'el rol exige passkey, no TOTP');

    expect(DB::table('mfa_settings')->where('clave', 'totp')->value('habilitado'))->toBe(0)
        ->and(DB::table('mfa_settings')->where('clave', 'passkey')->exists())->toBeFalse();
});

it('con minimo_por_rol que exige TOTP a un rol, quedan protegidos TOTP y passkey', function (): void {
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', ['admin' => 'totp', 'super_admin' => 'passkey']);
    $ajustes = app(ServicioDeAjustes::class);

    expect($ajustes->canalesProtegidosPorElMinimoPorRol())->toBe(['passkey', 'totp']);

    expect(fn () => $ajustes->guardar($this->superadmin, 'totp', false, 'apagar TOTP'))
        ->toThrow(AjusteMfaNoPermitido::class, 'mínimo por rol');
    expect(fn () => $ajustes->guardar($this->superadmin, 'passkey', false, 'apagar la passkey'))
        ->toThrow(AjusteMfaNoPermitido::class, 'mínimo por rol');

    expect(DB::table('mfa_settings')->count())->toBe(0);
});

it('con minimo_por_rol que exige el correo no se protege ningún canal: el correo no se apaga', function (): void {
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', ['funcionario' => 'email']);

    expect(app(ServicioDeAjustes::class)->canalesProtegidosPorElMinimoPorRol())->toBe([]);

    livewire(AjustesMfa::class)
        ->set('valores.totp', false)
        ->set('valores.passkey', false)
        ->set('motivo', 'el correo cumple el mínimo del rol')
        ->call('guardar')
        ->assertHasNoErrors();

    expect(DB::table('mfa_settings')->where('clave', 'passkey')->value('habilitado'))->toBe(0);
});

it('sin minimo_por_rol, o con un id que nadie cumple, el mapa no protege nada', function (array $mapa): void {
    config()->set('muni-mfa.minimo_por_rol', $mapa);

    expect(app(ServicioDeAjustes::class)->canalesProtegidosPorElMinimoPorRol())->toBe([]);
})->with([
    'mapa vacío' => [[]],
    'id desconocido' => [['super_admin' => 'pasky']],
    'método de último recurso' => [['super_admin' => 'recuperacion']],
]);

it('con un mapa mixto (correo a un rol, passkey a otro) la passkey sigue protegida', function (): void {
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', ['funcionario' => 'email', 'super_admin' => 'passkey']);
    $ajustes = app(ServicioDeAjustes::class);

    expect($ajustes->canalesProtegidosPorElMinimoPorRol())->toBe(['passkey']);

    expect(fn () => $ajustes->guardar($this->superadmin, 'passkey', false, 'apagar la passkey con mapa mixto'))
        ->toThrow(AjusteMfaNoPermitido::class, 'mínimo por rol');

    expect(DB::table('mfa_settings')->count())->toBe(0);
});
```

### Verificación de la tarea 2
- Rojo: `bash $S/verificar.sh mfa-minimo-por-rol-a 2 --rojo 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/AjustesRespetanElMinimoTest.php'`
- Verde: `bash $S/verificar.sh mfa-minimo-por-rol-a 2 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/AjustesRespetanElMinimoTest.php tests/Feature/AjustesRespetanLaPoliticaPropiaTest.php tests/Feature/AjustesPidenElFactorQueFaltaTest.php tests/Feature/AjustesExigenFactorFuerteTest.php tests/Feature/MfaAjustesPanelTest.php tests/Unit/AjustesMfaTest.php'`

Commit: `git -c core.fsmonitor=false commit --only -- src/Support/AjustesMfa.php src/Support/AjusteMfaNoPermitido.php src/Livewire/AjustesMfa.php tests/Feature/AjustesRespetanElMinimoTest.php`

## Tarea 3. Exigencia en cada petición y código de rescate

### Archivos
- `src/Http/Middleware/ExigirSegundoFactor.php` (modificar)
- `src/Http/Middleware/ReforzarSesionParaAjustes.php` (modificar)
- `src/Livewire/AjustesMfa.php` (modificar)
- `src/Livewire/VerificarMfa.php` (modificar)
- `tests/Feature/ExigenciaDelMinimoPorRolTest.php` (nuevo)
- `tests/Feature/DocumentacionTest.php` (agregar un caso al final; no tocar los existentes)
- `CHANGELOG.md`, `README.md` (modificar)

### Implementación
1. En `ExigirSegundoFactor`:
   - Import nuevo: `use Muni\Mfa\Support\MinimoPorRol;`.
   - Constante privada `RUTAS_DE_INSCRIPCION = ['mfa.metodos', 'mfa.respaldo', 'mfa.passkey.register.options', 'mfa.passkey.register']`. `mfa.verify` no va, porque `estaExenta()` ya la exime (`:106`).
   - En `handle()`, **después** del bloque `if (! MarcaDeVerificacion::estaVerificada()) { … }` (`:82-92`) y antes del `return $next($request);` final, agregar el bloque. Queda después del corte de `enabled` (`:59-61`): con el segundo factor apagado no se exige nada. Lo fija un test.
     ```php
     // El mínimo de MFA del rol (`minimo_por_rol`), en CADA petición y sin
     // marca de sesión: cubre las sesiones abiertas antes de configurarlo y se
     // levanta solo al registrar el método. Las rutas para inscribirlo quedan
     // libres por nombre, para que un sistema con `mfa` en `web` no haga un bucle.
     $usuario = Auth::user();

     if ($usuario !== null
         && ! $request->routeIs(...self::RUTAS_DE_INSCRIPCION)
         && MinimoPorRol::pendiente($usuario) !== null) {
         return redirect()->route('mfa.metodos');
     }
     ```
   - No se guarda `url.intended`.
2. En `VerificarMfa`:
   - Imports nuevos: `use Muni\Mfa\Support\MfaChannelRegistry;` y `use Muni\Mfa\Support\MinimoPorRol;`.
   - Método privado nuevo:
     ```php
     /** Si hay un código de rescate vigente y el mapa por rol es lo único que le cierra el correo a esta cuenta. */
     private function rescateAdmitido(Model&Authenticatable $usuario): bool
     {
         return CodigoPendiente::esDeRescate($usuario)
             && MinimoPorRol::admiteRescatePorCorreo($usuario);
     }
     ```
     El tipo `Model&Authenticatable` es el que ya usa el componente (`:275`, `:332`, `:410`).
   - `mount()` (`:175`): reemplazar la línea por estas dos (el plan B agrega un bloque justo después):
     ```php
     $primero = app(SelectorDeMetodos::class)->primero($usuario);

     // Con un rescate vigente que el mapa por rol admite, la pantalla abre
     // en el correo: es donde se escribe ese código, aunque el selector solo
     // ofrezca la passkey (la cuenta la perdió). `prepararCorreo()` reutiliza
     // el código vigente y no manda nada.
     $this->metodo = $this->rescateAdmitido($usuario) ? 'email' : ($primero?->id() ?? 'email');
     ```
   - `verificar()` (`:679-689`): reemplazar el `try/catch` por este código exacto. El resto del método no cambia salvo la línea del step-up (punto siguiente): refuerzo, la rama del correo con `$deRescate` y sus topes, y el contador de fallos de rescate.
     ```php
     // Si el correo entró solo por la excepción del rescate del mapa por rol.
     $rescateDelMapa = false;

     try {
         $metodo = $selector->elegir($usuario, $this->metodo);
     } catch (AuthorizationException) {
         // Única excepción: el código de rescate, que vive en la columna del
         // correo, cuando el mapa por rol es lo único que le cierra el correo
         // a esta cuenta. Todo lo demás sigue rechazado como hoy.
         if ($this->metodo !== 'email' || ! $this->rescateAdmitido($usuario)) {
             // El intento no llega a verificarse: si el método pedido tenía un
             // desafío pendiente (passkey), se gasta igual.
             $selector->descartarDesafioDe($this->metodo);
             $this->addError('code', 'El método MFA seleccionado no está permitido.');
             $this->dispatch('mfa-fallido');

             return;
         }

         $metodo = app(MfaChannelRegistry::class)->obtener('email');
         $rescateDelMapa = true;
     }
     ```
     `MfaChannelInterface` extiende `MetodoMfa`, así que `$metodo` conserva su tipo. Un código de correo **normal** no puede entrar por esta rama. `rescateAdmitido()` exige `esDeRescate()`, y todo código que escribe el paquete borra esa marca (`CodigoPendiente.php:158`). Así, la columna del correo solo tiene el código de rescate mientras la marca existe. Después, la rama del correo (`:796`) aplica las protecciones del rescate: sesión posterior (`:801-806`) y su tope de fallos.
   - `verificar()`, cálculo del step-up (`:707`). **Decisión pendiente de César (crítica ronda 8, objeción 2); se aplica la variante acotada.** Hoy `$exigeStepUp = StepUp::exigido($usuario);` cuenta los canales de `disponibles()` (`StepUp.php:64-79` y `:120-131`). Una cuenta del mapa con dos canales que cumplen su mínimo (mapa `admin => totp`, cuenta con passkey y TOTP) y el step-up encendido gastaría el rescate como **primer** factor (`:884-888`, la sesión no se marca) y le pediría el segundo del dispositivo perdido: el objetivo 5 no se cumpliría. Reemplazar esa línea por:
     ```php
     // El rescate que admite el mapa por rol no es el primer factor de un
     // step-up: lo emite un operador (contraseña rotada, sesiones cerradas) y
     // es la salida de quien perdió el factor del rol. No escribe las marcas
     // de dos factores ni de factor fuerte (`StepUp::completarCon()` sin
     // primer canal), así que `/mfa/ajustes` y el dispositivo confiable
     // siguen cerrados. Un refuerzo forzado sigue rigiendo.
     $exigeStepUp = ! ($rescateDelMapa && ! StepUp::forzado()) && StepUp::exigido($usuario);
     ```
     Solo vale para el correo que entró por la rama nueva del `catch` (`$rescateDelMapa`). El rescate de una cuenta a la que el selector sí le ofrece el correo (fuera del mapa) sigue pasando por el step-up como hoy; lo fija una regresión.
   - `verificar()`, rama del correo al acertar (`:892-894`): después de `StepUp::completarCon('email');` y antes de `$this->redirectAfterVerification();`, agregar:
     ```php
     // Quien entró con rescate a una cuenta del mapa va primero a sus
     // métodos: perdió el factor del rol y tiene que reemplazarlo. Destino
     // fijo del servidor, nunca `url.intended`.
     if ($deRescate && MinimoPorRol::para($usuario) !== null) {
         $this->redirect(route('mfa.metodos'), navigate: false);

         return;
     }
     ```
3. `/mfa/ajustes` también exige el mínimo del rol. La ruta (`routes/web.php:39-46`) lleva `ExigirAccesoAjustesMfa`, `mfa.verificado` y `ReforzarSesionParaAjustes`, pero no `mfa`. Además `muni-mfa.ajustes.rol` es `super_admin` por omisión (`config/muni-mfa.php:220`, `AjustesMfa.php:314`). Sin este cambio, un `super_admin` sin passkey entraría con TOTP a cambiar canales y step-up del sistema.
   - `ReforzarSesionParaAjustes::handle()` (`:33`), import `use Muni\Mfa\Support\MinimoPorRol;`. Como **primera** instrucción del método, antes del corte por `GET`:
     ```php
     // El mínimo de MFA del rol también cierra los ajustes: la pantalla más
     // administrativa del paquete no se abre con un factor menor que el que
     // exige el rol. La navegación va a inscribirlo; cualquier otro verbo, 403.
     // El permiso se comprueba también acá (`:27-29`, `:41-43`): aunque un
     // sistema reordene la pila, la cuenta no autorizada recibe 403, nunca
     // una redirección.
     $cuenta = $request->user();

     if ($cuenta !== null && MinimoPorRol::pendiente($cuenta) !== null) {
         if (! $request->isMethod('GET') || ! app(AjustesMfa::class)->autorizado($cuenta)) {
             abort(403);
         }

         return redirect()->route('mfa.metodos');
     }
     ```
     `AjustesMfa` (el servicio) ya está importado (`:9`).
   - `Livewire/AjustesMfa` (import `use Muni\Mfa\Support\MinimoPorRol;`): ese middleware no es persistente en Livewire, así que `boot()` (`:48-52`) y `guardar()` (`:65-66`) suman, después de sus dos `abort_unless`, esta línea:
     `abort_if(($cuenta = Auth::user()) !== null && MinimoPorRol::pendiente($cuenta) !== null, 403);`
     `Auth` ya está importado (`:11`).
4. `CHANGELOG.md` y `README.md`: ver `## CHANGELOG`. En el README, agregar una subsección «Mínimo por rol» junto a la política (`README.md:15` y `:352`). Debe cubrir:
   - la clave `minimo_por_rol` y la regla del más fuerte;
   - que esta versión **no tiene gracia**: desde que se configura, quien no tiene el método solo entra con `php artisan panel:codigo-de-rescate`;
   - cómo reemplazar una passkey perdida: entrar con códigos de recuperación o con el rescate, ir a `/mfa/metodos`, **registrar la passkey nueva y después quitar la perdida** (al revés, `quitar()` lo rechaza);
   - que el rescate no sirve con un mínimo global mayor que el correo, con el correo fuera de `metodos_permitidos` ni con una `PoliticaDeMfa` propia;
   - con estas palabras: «Un id desconocido, un método de último recurso, un método fuera de `metodos_permitidos` o un canal apagado no lo cumple nadie, y tampoco sirve el código de rescate: las cuentas de ese rol no entran al panel hasta corregir la configuración.»;
   - que la cuenta con el método del rol pendiente no entra a `/mfa/ajustes`: va a `/mfa/metodos`.

### Test de aceptación: `tests/Feature/ExigenciaDelMinimoPorRolTest.php`
```php
<?php

declare(strict_types=1);

use Filament\Auth\MultiFactor\App\AppAuthentication;
use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Http\Request;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Route;
use Illuminate\Testing\TestResponse;
use Muni\Mfa\Contratos\PoliticaDeMfa;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Http\Middleware\ExigirSegundoFactor;
use Muni\Mfa\Http\Middleware\ReforzarSesionParaAjustes;
use Muni\Mfa\Livewire\AjustesMfa as AjustesMfaPantalla;
use Muni\Mfa\Livewire\VerificarMfa;
use Muni\Mfa\Support\AjustesMfa as ServicioDeAjustesParaLaExigencia;
use Muni\Mfa\Support\CodigoPendiente;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Muni\Mfa\Support\MinimoPorRol;
use Muni\Mfa\Support\PoliticaMfa;
use Muni\Mfa\Support\RefuerzoDeSesion;
use Muni\Mfa\Support\SelectorDeMetodos;
use Muni\Mfa\Support\StepUp;
use Muni\Mfa\Tests\Fixtures\PaginaConAccion;
use Muni\Mfa\Tests\Fixtures\Usuario;
use Muni\Mfa\Tests\Fixtures\UsuarioConRoles;
use Spatie\Activitylog\Models\Activity;
use Spatie\LaravelPasskeys\Models\Passkey as PasskeyModel;
use Symfony\Component\HttpKernel\Exception\HttpException;

use function Pest\Livewire\livewire;

/*
| La exigencia del mínimo por rol vive en `ExigirSegundoFactor` y se calcula
| en cada petición: no hay marca que falsificar ni sesión vieja que se salve.
| La entrada de quien no cumple es el código de rescate, que tiene que
| funcionar aunque el correo no alcance el mínimo.
*/
beforeEach(function (): void {
    config()->set('muni-mfa.enabled', true);
    config()->set('muni-mfa.show_code', false);
    config()->set('muni-mfa.step_up.enabled', false);
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    config()->set('auth.providers.users.model', UsuarioConRoles::class);
    UsuarioConRoles::olvidarRoles();
    Notification::fake();
    $this->travelTo(Carbon::parse('2026-12-06 10:00:00'));
});

function passkeyParaLaExigencia(UsuarioConRoles $cuenta): void
{
    $llave = new PasskeyModel;
    $llave->setRawAttributes([
        'authenticatable_id' => $cuenta->getKey(),
        'name' => 'Llave de la exigencia',
        'credential_id' => 'cred-exigencia-'.$cuenta->getKey(),
        'data' => '{}',
    ]);
    $llave->saveQuietly();
}

/** @param  array<int, string>  $roles */
function cuentaParaLaExigencia(array $roles = ['super_admin'], bool $passkey = false): UsuarioConRoles
{
    $cuenta = UsuarioConRoles::query()->findOrFail(Usuario::factory()->create()->id);
    $cuenta->saveAppAuthenticationSecret(AppAuthentication::make()->generateSecret());
    UsuarioConRoles::asignarRoles($cuenta, $roles);

    if ($passkey) {
        passkeyParaLaExigencia($cuenta);
    }

    return $cuenta->refresh();
}

function rescateParaLaExigencia(UsuarioConRoles $cuenta): string
{
    expect(Artisan::call('panel:codigo-de-rescate', ['correo' => $cuenta->email, '--force' => true]))->toBe(0);
    preg_match('/\b(\d{6})\b/', Artisan::output(), $coincidencia);

    return $coincidencia[1] ?? '';
}

/** Ingreso posterior al rescate, como lo anota el evento `Login` real. */
function entrarTrasElRescateDeLaExigencia(UsuarioConRoles $cuenta): void
{
    test()->travel(2)->seconds();
    test()->actingAs($cuenta->refresh());
    session()->put(CerrarSesionesRevocadas::CLAVE_INGRESO, (int) now()->getPreciseTimestamp(6));
}

it('una sesión ya verificada de un administrador sin passkey va a inscribirla y no recibe el panel', function (): void {
    $this->actingAs(cuentaParaLaExigencia());
    MarcaDeVerificacion::marcar('totp');

    $respuesta = $this->get('/admin');

    $respuesta->assertRedirect(route('mfa.metodos'));
    expect($respuesta->getStatusCode())->toBe(302)
        // Destino fijo del servidor: `redirect()->guest()` dejaría `url.intended`.
        ->and(session()->has('url.intended'))->toBeFalse();
})->group('seguridad');

// Orden: pasa también sin el cambio (hoy ya manda a verificar). Fija que el
// bloque del mínimo vaya DESPUÉS de `MarcaDeVerificacion::estaVerificada()`
// (`ExigirSegundoFactor.php:82-92`): una sesión sin verificar (por ejemplo,
// recién entrada con la contraseña temporal del rescate) va a /verificar-mfa,
// no a /mfa/metodos, que lleva `mfa.verificado` y le daría 403.
it('orden: una sesión sin verificar de un administrador sin passkey va primero a verificar', function (): void {
    $this->actingAs(cuentaParaLaExigencia());

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();

    $this->get('/admin')->assertRedirect(route('mfa.verify'));
})->group('seguridad');

it('con el segundo factor apagado, el mínimo por rol no se exige', function (): void {
    config()->set('muni-mfa.enabled', false);
    $this->actingAs(cuentaParaLaExigencia());

    $this->get('/admin')->assertSuccessful();
})->group('seguridad');

it('una petición directa a una ruta con mfa tampoco se salta la exigencia', function (): void {
    Route::middleware(['web', 'auth', 'mfa'])->post('/accion-del-panel', fn () => 'hecho');
    $this->actingAs(cuentaParaLaExigencia());
    MarcaDeVerificacion::marcar('totp');

    $formulario = $this->post('/accion-del-panel');
    $formulario->assertRedirect(route('mfa.metodos'));
    expect((string) $formulario->getContent())->not->toContain('hecho');

    $json = $this->postJson('/accion-del-panel');
    $json->assertRedirect(route('mfa.metodos'));
    expect((string) $json->getContent())->not->toContain('hecho');
})->group('seguridad');

it('al registrar la passkey la exigencia se levanta sola, en la misma sesión', function (): void {
    $admin = cuentaParaLaExigencia();
    $this->actingAs($admin);
    MarcaDeVerificacion::marcar('totp');
    $this->get('/admin')->assertRedirect(route('mfa.metodos'));

    passkeyParaLaExigencia($admin);

    $this->get('/admin')->assertSuccessful();
});

it('una cuenta sin rol del mapa entra al panel con TOTP como siempre', function (): void {
    $this->actingAs(cuentaParaLaExigencia(['funcionario']));
    MarcaDeVerificacion::marcar('totp');

    $this->get('/admin')->assertSuccessful();
});

it('sin minimo_por_rol el administrador sin passkey entra como siempre', function (): void {
    config()->set('muni-mfa.minimo_por_rol', []);
    $this->actingAs(cuentaParaLaExigencia());
    MarcaDeVerificacion::marcar('totp');

    $this->get('/admin')->assertSuccessful();
});

it('quien cumple el mínimo de su rol entra al panel', function (): void {
    $this->actingAs(cuentaParaLaExigencia(passkey: true));
    MarcaDeVerificacion::marcar('passkey');

    $this->get('/admin')->assertSuccessful();
});

it('las rutas para inscribir el método no se bloquean aunque el sistema les ponga mfa', function (string $nombre, string $verbo): void {
    $this->actingAs(cuentaParaLaExigencia());
    MarcaDeVerificacion::marcar('totp');

    $peticion = Request::create(route($nombre), $verbo);
    $peticion->setLaravelSession(session()->driver());
    $peticion->setRouteResolver(fn () => app('router')->getRoutes()->match($peticion));

    $respuesta = app(ExigirSegundoFactor::class)->handle($peticion, fn () => response('siguió'));

    expect($respuesta->getContent())->toBe('siguió');
})->with([
    'métodos' => ['mfa.metodos', 'GET'],
    'respaldo' => ['mfa.respaldo', 'GET'],
    'opciones de registro de passkey' => ['mfa.passkey.register.options', 'GET'],
    'registro de passkey' => ['mfa.passkey.register', 'POST'],
])->group('seguridad');

it('contraprueba: la misma llamada directa al middleware sobre el panel sí redirige', function (): void {
    $this->actingAs(cuentaParaLaExigencia());
    MarcaDeVerificacion::marcar('totp');

    $peticion = Request::create('/admin', 'GET');
    $peticion->setLaravelSession(session()->driver());
    $peticion->setRouteResolver(fn () => app('router')->getRoutes()->match($peticion));

    $respuesta = app(ExigirSegundoFactor::class)->handle($peticion, fn () => response('siguió'));

    expect($respuesta->getStatusCode())->toBe(302)
        ->and($respuesta->headers->get('Location'))->toBe(route('mfa.metodos'));
})->group('seguridad');

it('un administrador que no cumple el mínimo de su rol no entra a /mfa/ajustes: va a inscribir el método', function (): void {
    config()->set('muni-mfa.ajustes.autorizar', null);
    config()->set('muni-mfa.ajustes.rol', 'super_admin');
    $admin = cuentaParaLaExigencia();
    $this->actingAs($admin);
    MarcaDeVerificacion::marcar('totp');

    // Sin el cambio, la sesión pasaría: está autorizada y su factor es fuerte.
    expect(app(ServicioDeAjustesParaLaExigencia::class)->autorizado($admin))->toBeTrue()
        ->and(RefuerzoDeSesion::cumple())->toBeTrue();

    $this->get(route('mfa.ajustes'))->assertRedirect(route('mfa.metodos'));
})->group('seguridad');

it('la pantalla de ajustes no se monta sin el método del rol', function (): void {
    config()->set('muni-mfa.ajustes.autorizar', null);
    config()->set('muni-mfa.ajustes.rol', 'super_admin');
    $this->actingAs(cuentaParaLaExigencia());
    MarcaDeVerificacion::marcar('totp');

    livewire(AjustesMfaPantalla::class)->assertForbidden();
})->group('seguridad');

it('ni una acción Livewire de los ajustes corre si la cuenta deja de cumplir el método del rol', function (): void {
    // La tabla no la crea el TestCase (`tests/Unit/AjustesMfaTest.php:31`).
    (require __DIR__.'/../../database/migrations/crear_ajustes_mfa.php.stub')->up();
    config()->set('muni-mfa.ajustes.autorizar', null);
    config()->set('muni-mfa.ajustes.rol', 'super_admin');
    $admin = cuentaParaLaExigencia(passkey: true);
    $this->actingAs($admin);
    MarcaDeVerificacion::marcar('passkey');

    // Monta y llena el formulario cumpliendo; pierde la passkey con la
    // pantalla abierta y recién entonces envía. `boot()` corre en cada
    // petición de Livewire, así que la guarda de `boot()` o la de `guardar()`
    // tiene que cortar antes de escribir.
    $componente = livewire(AjustesMfaPantalla::class)
        ->set('valores.totp', false)
        ->set('motivo', 'sin passkey');
    PasskeyModel::query()->where('authenticatable_id', $admin->getKey())->delete();

    $componente->call('guardar')->assertForbidden();

    expect(DB::table('mfa_settings')->count())->toBe(0);
})->group('seguridad');

it('los ajustes cortan con 403, no con redirección, a quien no navega o no está autorizado', function (string $verbo, bool $autorizada): void {
    config()->set('muni-mfa.ajustes.autorizar', fn (): bool => $autorizada);
    $admin = cuentaParaLaExigencia();
    $this->actingAs($admin);
    MarcaDeVerificacion::marcar('totp');

    // Sin el cambio, la sesión seguiría: su factor es fuerte y el step-up está apagado.
    expect(RefuerzoDeSesion::cumple())->toBeTrue()
        ->and(MinimoPorRol::pendiente($admin))->toBe('passkey');

    $peticion = Request::create(route('mfa.ajustes'), $verbo);
    $peticion->setLaravelSession(session()->driver());
    $peticion->setUserResolver(fn () => $admin);

    $estado = null;

    try {
        $respuesta = app(ReforzarSesionParaAjustes::class)->handle($peticion, fn () => response('siguió'));
        $estado = $respuesta->getStatusCode();
    } catch (HttpException $error) {
        $estado = $error->getStatusCode();
    }

    expect($estado)->toBe(403);
})->with([
    'POST de una cuenta autorizada' => ['POST', true],
    'GET de una cuenta no autorizada' => ['GET', false],
])->group('seguridad');

it('contraprueba: con la passkey, el administrador entra a /mfa/ajustes', function (): void {
    config()->set('muni-mfa.ajustes.autorizar', null);
    config()->set('muni-mfa.ajustes.rol', 'super_admin');
    $this->actingAs(cuentaParaLaExigencia(passkey: true));
    MarcaDeVerificacion::marcar('passkey');

    $this->get(route('mfa.ajustes'))->assertOk();
});

it('el mínimo del rol se calcula una vez por petición y por cuenta, sin caché entre peticiones', function (): void {
    $admin = cuentaParaLaExigencia();
    $otroAdmin = cuentaParaLaExigencia(passkey: true);
    app()->instance('request', Request::create('/admin'));
    DB::enableQueryLog();

    expect(MinimoPorRol::pendiente($admin))->toBe('passkey')
        ->and(MinimoPorRol::pendiente($admin))->toBe('passkey');

    $deLasPasskeys = array_filter(DB::getQueryLog(), fn (array $consulta): bool => str_contains($consulta['query'], 'passkeys'));
    DB::disableQueryLog();

    expect(count($deLasPasskeys))->toBe(1);

    // Misma petición, otra cuenta: no hereda el resultado de la primera.
    expect(MinimoPorRol::pendiente($otroAdmin))->toBeNull()
        ->and(MinimoPorRol::pendiente($admin))->toBe('passkey');

    // Petición nueva tras registrar la passkey: nada sobrevive de la anterior
    // (un estático o `once()` vivirían más que la petición bajo Octane).
    passkeyParaLaExigencia($admin);
    app()->instance('request', Request::create('/admin'));

    expect(MinimoPorRol::pendiente($admin))->toBeNull();
});

// Regresión: este caso ya pasa con el código de hoy (el catch rechaza). Se
// queda para que la rama nueva del rescate no lo rompa.
it('regresión: sin passkey, un código de correo normal sigue sin servir', function (): void {
    $admin = cuentaParaLaExigencia();
    $admin->forceFill([
        'two_factor_code' => huellaDe($admin, '123456'),
        'two_factor_expires_at' => now()->addMinutes(10),
    ])->save();
    $this->actingAs($admin->refresh());

    livewire(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', '123456')
        ->call('verificar')
        ->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
})->group('seguridad');

it('si el método exigido no se puede registrar, el rescate no entra', function (array $mapa, array $configuracion): void {
    config()->set('muni-mfa.minimo_por_rol', $mapa);
    foreach ($configuracion as $clave => $valor) {
        config()->set($clave, $valor);
    }
    $admin = cuentaParaLaExigencia(passkey: true);
    $codigo = rescateParaLaExigencia($admin);
    entrarTrasElRescateDeLaExigencia($admin);

    expect(MinimoPorRol::admiteRescatePorCorreo($admin))->toBeFalse();

    livewire(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
})->with([
    'id desconocido' => [['super_admin' => 'pasky'], []],
    'método de último recurso' => [['super_admin' => 'recuperacion'], []],
    'canal apagado por configuración' => [['super_admin' => 'passkey'], ['muni-mfa.canales.passkey.enabled' => false]],
])->group('seguridad');

it('el administrador que perdió su passkey entra con el rescate y va a reemplazarla', function (): void {
    // Tiene la passkey registrada (cumple el mínimo) pero perdió el
    // dispositivo y no tiene códigos de recuperación.
    $admin = cuentaParaLaExigencia(passkey: true);
    $codigo = rescateParaLaExigencia($admin);
    entrarTrasElRescateDeLaExigencia($admin);

    expect(MinimoPorRol::pendiente($admin))->toBeNull()
        ->and(MinimoPorRol::admiteRescatePorCorreo($admin))->toBeTrue();

    livewire(VerificarMfa::class)
        ->assertSet('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors()
        ->assertRedirect(route('mfa.metodos'));

    Notification::assertNothingSent();
    expect(session()->get(MarcaDeVerificacion::CLAVE))->toBe((string) $admin->id)
        ->and(Activity::query()->where('event', 'mfa.verificado')->sole()->properties->get('via'))->toBe('rescate');

    // El orden que tiene que seguir: registrar la nueva y después quitar la perdida.
    expect(app(SelectorDeMetodos::class)->seguiriaCumpliendoSin($admin, 'passkey'))->toBeFalse()
        ->and(app(SelectorDeMetodos::class)->seguiriaCumpliendoSin($admin, 'passkey', true))->toBeTrue();
})->group('seguridad');

it('un código de correo normal de un administrador con passkey sigue sin servir: solo el de rescate', function (): void {
    $admin = cuentaParaLaExigencia(passkey: true);
    $normal = CodigoPendiente::generar($admin);
    $this->actingAs($admin->refresh());

    livewire(VerificarMfa::class)
        ->assertSet('metodo', 'passkey')
        ->set('metodo', 'email')
        ->set('code', $normal)
        ->call('verificar')
        ->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
})->group('seguridad');

it('sin passkey, el código de rescate entra y la sesión queda obligada a inscribirla', function (): void {
    $admin = cuentaParaLaExigencia();
    $codigo = rescateParaLaExigencia($admin);
    entrarTrasElRescateDeLaExigencia($admin);

    livewire(VerificarMfa::class)
        ->assertSet('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors()
        ->assertRedirect(route('mfa.metodos'));

    Notification::assertNothingSent();
    expect(session()->get(MarcaDeVerificacion::CLAVE))->toBe((string) $admin->id)
        ->and(Activity::query()->where('event', 'mfa.verificado')->sole()->properties->get('via'))->toBe('rescate');

    $this->get('/admin')->assertRedirect(route('mfa.metodos'));
})->group('seguridad');

it('con el step-up encendido, el rescate del mapa entra aunque la cuenta tenga dos canales que cumplen su mínimo', function (): void {
    config()->set('muni-mfa.step_up.enabled', true);
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'totp']);
    // Passkey y TOTP: los dos cumplen `totp`, así que `StepUp::exigido()` es true.
    $admin = cuentaParaLaExigencia(passkey: true);
    $codigo = rescateParaLaExigencia($admin);
    entrarTrasElRescateDeLaExigencia($admin);

    expect(StepUp::exigido($admin))->toBeTrue();

    livewire(VerificarMfa::class)
        ->assertSet('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors()
        ->assertRedirect(route('mfa.metodos'));

    expect(session()->get(MarcaDeVerificacion::CLAVE))->toBe((string) $admin->id)
        // Un solo factor: no abre /mfa/ajustes ni el dispositivo confiable.
        ->and(StepUp::sesionConDosFactores())->toBeFalse();
})->group('seguridad');

// Regresión: pasa también sin el cambio. Fija que la excepción del step-up
// sea solo la del mapa: el rescate de una cuenta a la que el selector le
// ofrece el correo sigue siendo el primer factor de un step-up.
it('regresión: fuera del mapa, el rescate con step-up encendido sigue pidiendo el segundo factor', function (): void {
    config()->set('muni-mfa.step_up.enabled', true);
    $funcionario = cuentaParaLaExigencia(['funcionario']);
    $codigo = rescateParaLaExigencia($funcionario);
    entrarTrasElRescateDeLaExigencia($funcionario);

    livewire(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors();

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse()
        ->and(StepUp::primerCanal())->toBe('email');
})->group('seguridad');

it('con una PoliticaDeMfa propia el rescate no sirve, aunque la cuenta esté en el mapa', function (): void {
    // Exige passkey a todos: el selector no ofrece el correo. Es la condición
    // 1 de `admiteRescatePorCorreo()`: sin el `instanceof PoliticaMfa`, las
    // otras cuatro se cumplen y el rescate entraría.
    app()->bind(PoliticaDeMfa::class, fn (): PoliticaDeMfa => new class implements PoliticaDeMfa
    {
        public function metodosPermitidos(Authenticatable $usuario): array
        {
            return PoliticaMfa::permitidosDelSistema();
        }

        public function metodoMinimo(Authenticatable $usuario): ?string
        {
            return 'passkey';
        }
    });
    $admin = cuentaParaLaExigencia();
    $codigo = rescateParaLaExigencia($admin);
    entrarTrasElRescateDeLaExigencia($admin);

    expect(MinimoPorRol::para($admin))->toBe('passkey')
        ->and(MinimoPorRol::admiteRescatePorCorreo($admin))->toBeFalse();

    livewire(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse()
        ->and(Activity::query()->where('event', 'mfa.verificado')->count())->toBe(0);
})->group('seguridad');

// Regresión: hoy `elegir()` ya lo rechaza. Fija que la rama nueva no lo abra.
it('regresión: el código de rescate no sirve si el sistema no permite el correo', function (): void {
    config()->set('muni-mfa.metodos_permitidos', ['passkey', 'totp', 'recuperacion']);
    $admin = cuentaParaLaExigencia();
    $codigo = rescateParaLaExigencia($admin);
    entrarTrasElRescateDeLaExigencia($admin);

    livewire(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse()
        ->and(Activity::query()->where('event', 'mfa.verificado')->count())->toBe(0);
})->group('seguridad');

// Regresión: hoy `elegir()` ya lo rechaza. Fija que la rama nueva del
// rescate solo abra lo que cierra el mapa por rol, no el mínimo global.
it('regresión: el rescate no salta el mínimo global, con o sin mapa', function (array $mapa): void {
    config()->set('muni-mfa.metodo_minimo', 'passkey');
    config()->set('muni-mfa.minimo_por_rol', $mapa);
    $admin = cuentaParaLaExigencia();
    $codigo = rescateParaLaExigencia($admin);
    entrarTrasElRescateDeLaExigencia($admin);

    livewire(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse()
        ->and(Activity::query()->where('event', 'mfa.verificado')->count())->toBe(0);
})->with([
    'sin mapa' => [[]],
    'con el rol en el mapa' => [['super_admin' => 'passkey']],
])->group('seguridad');

it('un código normal emitido después del rescate le quita la marca: la rama del rescate ya no lo acepta', function (): void {
    $admin = cuentaParaLaExigencia();
    rescateParaLaExigencia($admin);
    // Cualquier código que escribe el paquete borra la marca de rescate
    // (`CodigoPendiente.php:158`): es el único camino real para que la
    // columna tenga un código normal mientras había un rescate.
    $normal = CodigoPendiente::generar($admin->refresh());
    entrarTrasElRescateDeLaExigencia($admin);

    expect(CodigoPendiente::esDeRescate($admin))->toBeFalse();

    livewire(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', $normal)
        ->call('verificar')
        ->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
})->group('seguridad');

/** El snapshot de `PaginaConAccion` en el HTML del panel (mismo método que MfaLivewireDePuntaAPuntaTest). */
function snapshotDeLaPaginaParaElMinimo(string $html): string
{
    preg_match_all('/wire:snapshot="([^"]+)"/', $html, $coincidencias);

    foreach ($coincidencias[1] as $crudo) {
        $snapshot = html_entity_decode($crudo, ENT_QUOTES);
        $memo = json_decode($snapshot, true)['memo'] ?? [];

        if (($memo['name'] ?? null) === PaginaConAccion::class) {
            return $snapshot;
        }
    }

    throw new RuntimeException('la página no entregó el snapshot de su componente');
}

function llamarAccionDelPanelParaElMinimo(string $snapshot): TestResponse
{
    return test()->withHeaders(['X-Livewire' => 'true'])->postJson(app('livewire')->getUpdateUri(), [
        'components' => [[
            'snapshot' => $snapshot,
            'updates' => [],
            'calls' => [['path' => '', 'method' => 'ejecutar', 'params' => []]],
        ]],
    ]);
}

it('una acción Livewire del panel no corre si la cuenta deja de cumplir el mínimo del rol', function (): void {
    PaginaConAccion::$ejecutada = false;
    $admin = cuentaParaLaExigencia(passkey: true);

    $html = (string) $this->actingAs($admin)
        ->withSession([MarcaDeVerificacion::CLAVE => (string) $admin->id])
        ->get('/admin/pagina-con-accion')
        ->assertSuccessful()
        ->getContent();
    $snapshot = snapshotDeLaPaginaParaElMinimo($html);

    // Pierde la passkey con la página ya abierta: el endpoint de Livewire
    // reaplica `mfa` (persistente) y tiene que cortar la acción.
    PasskeyModel::query()->where('authenticatable_id', $admin->getKey())->delete();

    $respuesta = llamarAccionDelPanelParaElMinimo($snapshot);

    expect(PaginaConAccion::$ejecutada)->toBeFalse('la acción corrió sin cumplir el mínimo del rol')
        ->and($respuesta->isRedirect(route('mfa.metodos')) || $respuesta->isClientError())->toBeTrue(
            'se esperaba redirección a mfa.metodos o un rechazo; llegó '.$respuesta->getStatusCode()
        );
})->group('seguridad');

it('contraprueba: con la passkey, la misma acción Livewire del panel corre', function (): void {
    PaginaConAccion::$ejecutada = false;
    $admin = cuentaParaLaExigencia(passkey: true);

    $html = (string) $this->actingAs($admin)
        ->withSession([MarcaDeVerificacion::CLAVE => (string) $admin->id])
        ->get('/admin/pagina-con-accion')
        ->assertSuccessful()
        ->getContent();

    llamarAccionDelPanelParaElMinimo(snapshotDeLaPaginaParaElMinimo($html))->assertOk();

    expect(PaginaConAccion::$ejecutada)->toBeTrue();
})->group('seguridad');
```

### Test de documentación: agregar al final de `tests/Feature/DocumentacionTest.php`
La fecha de la versión es la del día en que el constructor la escribe, así que el test la lee con una expresión regular.
```php
it('el CHANGELOG de 1.27.0 y el README documentan el mínimo por rol sin gracia', function (): void {
    $changelog = (string) file_get_contents(__DIR__.'/../../CHANGELOG.md');

    $sinPublicar = (int) strpos($changelog, '## [Sin publicar]');
    preg_match('/^## \[1\.27\.0\] - \d{4}-\d{2}-\d{2}$/m', $changelog, $encabezado, PREG_OFFSET_CAPTURE);
    $nueva = $encabezado[0][1] ?? false;
    $anterior = strpos($changelog, '## [1.26.3] - 2026-11-24');

    // Que `## [Sin publicar]` quede vacío ya lo exige el test general
    // (`:351-359`). Este no lo repite, para que la versión siguiente pueda ir
    // encima sin tocarlo.
    expect($nueva)->not->toBeFalse()
        ->and($anterior)->not->toBeFalse()
        ->and($nueva)->toBeGreaterThan($sinPublicar)
        ->and($nueva)->toBeLessThan($anterior);

    $seccion = substr($changelog, (int) $nueva, (int) $anterior - (int) $nueva);

    expect($seccion)
        ->toContain('### Agregado')
        ->toContain('### Seguridad')
        ->toContain('### Actualizar')
        ->toContain('minimo_por_rol')
        ->toContain('panel:codigo-de-rescate')
        ->toContain('sin gracia')
        ->toContain('tampoco sirve el código de rescate')
        ->and(preg_match('/MFA_[A-Z_]+\s*=\s*\S/', $seccion))->toBe(0);

    $readme = (string) file_get_contents(__DIR__.'/../../README.md');

    expect($readme)
        ->toContain('Mínimo por rol')
        ->toContain('minimo_por_rol')
        ->toContain('panel:codigo-de-rescate')
        ->toContain('tampoco sirve el código de rescate');

    expect((string) file_get_contents(__DIR__.'/../../config/muni-mfa.php'))
        ->toContain('tampoco sirve el código de rescate');
});
```

### Verificación de la tarea 3
- Rojo del código: `bash $S/verificar.sh mfa-minimo-por-rol-a 3 --rojo 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/ExigenciaDelMinimoPorRolTest.php'`
- Rojo de la documentación, **antes** de editar `CHANGELOG.md` y `README.md` y después de agregar el caso a `DocumentacionTest.php`: `bash $S/verificar.sh mfa-minimo-por-rol-a 3 --rojo 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/DocumentacionTest.php --filter="mínimo por rol sin gracia"'`
- Verde: `bash $S/verificar.sh mfa-minimo-por-rol-a 3 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/ExigenciaDelMinimoPorRolTest.php tests/Feature/MinimoPorRolTest.php tests/Feature/MfaCodigoDeRescateTest.php tests/Feature/RescateDelPanelTest.php tests/Feature/MfaSeleccionTest.php tests/Feature/MfaDesafioPorMetodoTest.php tests/Feature/MfaQuitarRespetaLaPoliticaTest.php tests/Feature/MfaCodigoDeRecuperacionEnDesafioTest.php tests/Feature/StepUpNoCuentaLaRecuperacionTest.php tests/Feature/MfaPasskeyDuenoTest.php tests/Feature/MfaVistasAccesiblesTest.php tests/Feature/TelegramEnabledTest.php tests/Feature/MfaLivewireDePuntaAPuntaTest.php tests/Feature/AjustesPidenElFactorQueFaltaTest.php tests/Feature/AjustesExigenFactorFuerteTest.php tests/Feature/MfaAjustesPanelTest.php tests/Feature/DocumentacionTest.php'`

Commit: `git -c core.fsmonitor=false commit --only -- src/Http/Middleware/ExigirSegundoFactor.php src/Http/Middleware/ReforzarSesionParaAjustes.php src/Livewire/AjustesMfa.php src/Livewire/VerificarMfa.php tests/Feature/ExigenciaDelMinimoPorRolTest.php tests/Feature/DocumentacionTest.php CHANGELOG.md README.md`

## Verificación final
- `bash $S/verificar.sh mfa-minimo-por-rol-a final 'XDEBUG_MODE=off make check'` (pint `--test`, PHPStan nivel 8 sin baseline sobre `src/`, Pest completo).
- `bash $S/verificar.sh mfa-minimo-por-rol-a final 'red-team-fuzzer .'`
- `bash $S/verificar.sh mfa-minimo-por-rol-a final 'universal-pattern-detector --with-semgrep .'`
- Los tests existentes que tocan `mount()` o `verificar()` con una política restrictiva están en el comando verde de la Tarea 3. Al leerlos no se vio ningún choque, pero **es una lectura, no una medición**: la suite base no se pudo correr (Paso 0). Si alguno falla, el constructor no lo edita: para y lo reporta como conflicto de plan.

## CHANGELOG
La 1.27.0 está libre (la última es 1.26.3). `tests/Feature/DocumentacionTest.php:351-359` exige que `## [Sin publicar]` quede **vacío** y que la versión más nueva vaya justo debajo. Debajo va `## [1.27.0] - AAAA-MM-DD`, con la fecha del día en que se escribe. Secciones:
- `### Agregado`
  - `muni-mfa.minimo_por_rol`: un mapa rol → método, según `hasRole()`. Gana el más fuerte entre el mínimo global y el del rol.
- `### Seguridad`
  - `ExigirSegundoFactor` revisa el mínimo del rol en cada petición, también en las sesiones abiertas antes de configurarlo. Las rutas de inscripción quedan libres por nombre. Costo por petición de una cuenta del mapa: la comprobación del ajuste del canal exigido y una consulta a `passkeys`, una sola vez por petición. Para las cuentas que no están en el mapa solo se llama a `hasRole()`.
  - `/mfa/ajustes` no deja apagar los canales que el mapa exige, tampoco con mapas mixtos.
  - La cuenta con el método del rol pendiente no entra a `/mfa/ajustes` (navegación ni acciones de Livewire).
  - El código de rescate (`panel:codigo-de-rescate`) entra en una cuenta del mapa, cumpla o no su mínimo. Al entrar va a `/mfa/metodos`. Sigue rechazado con un mínimo global mayor que el correo, con el correo fuera de `metodos_permitidos`, con una `PoliticaDeMfa` propia o con un método del rol que no se puede registrar.
  - Con el step-up encendido, ese rescate no cuenta como primer factor de un step-up (si no, a quien perdió el dispositivo le pediría el segundo factor que perdió). Entra con un solo factor: no abre `/mfa/ajustes` ni el dispositivo confiable. Fuera del mapa, el rescate sigue igual que antes.
  - Un código de correo normal sigue sin servir.
- `### Actualizar`
  - Sin migraciones. Sin configurar `minimo_por_rol` no cambia nada.
  - **Esta versión sin gracia**: desde que se configura el mapa, la cuenta del rol sin el método queda con el panel cerrado y solo entra con `panel:codigo-de-rescate`. La gracia y los avisos en texto llegan en la versión siguiente. **No configurar `minimo_por_rol` en producción antes de esa versión.**
  - Para reemplazar una passkey perdida: registrar la nueva y después quitar la perdida.
  - Un id desconocido, un método de último recurso, un método fuera de `metodos_permitidos` o un canal apagado no lo cumple nadie, y tampoco sirve el código de rescate: las cuentas de ese rol no entran al panel hasta corregir la configuración.

## Fuera de alcance
- **Plan B (`mfa-minimo-por-rol-b`, después del merge de A):**
  - la gracia (`MFA_MINIMO_POR_ROL_GRACIA_HASTA`);
  - los avisos en texto de `/verificar-mfa`, `/mfa/metodos` y `/mfa/ajustes`;
  - que `/verificar-mfa` deje de mandar un correo que no acepta a una cuenta sin métodos (hoy ya pasa con un mínimo global inalcanzable; A no lo empeora);
  - el evento de auditoría `mfa.minimo_por_rol_no_cumplido`;
  - la documentación completa y el aviso de vistas publicadas.
- Activarlo en las islas: lo decide César por sistema, después del release de B.
- Push, PR, tag y publicación: los hace César.
- Cambiar las fuerzas de los métodos, los canales o el step-up.
- Que la sesión abierta con rescate en una cuenta que cumple el mínimo deba volver a probar el factor del rol antes del panel: exigiría una marca de sesión (decisión de César: sin marca).
- Integrar el mapa en una `PoliticaDeMfa` propia: el selector solo lo aplica con la política de fábrica. El middleware y los ajustes lo aplican siempre.
- Que el selector trate un método de último recurso del mapa igual que `MinimoPorRol`. La puerta del panel es `pendiente()`, que lo cierra igual.
- Depender de `spatie/laravel-permission`.

## Objeciones descartadas
Este plan sale de partir `mfa-minimo-por-rol` (rondas 1 a 5, sin objeciones descartadas salvo la parte de la objeción 5 de la ronda 3: el estado «código normal con marca de rescate» no se alcanza por ningún camino del paquete, `CodigoPendiente.php:158`).

**Sexta ronda (5):** ninguna descartada. Las que tocan a A:
- **Objeción 2:** el `catch` de `verificar()` va con el código exacto, verificado contra `VerificarMfa.php:679-689` (`$selector`, `descartarDesafioDe`, `mfa-fallido`).
- **Objeción 3:** la sección de patrones dice que `MinimoPorRol` no invoca métodos de `PoliticaDeMfa` ni de `SelectorDeMetodos` y que solo compara con `instanceof`. La lista de métodos está completa.
- **Objeción 5:** test «con el segundo factor apagado, el mínimo por rol no se exige». El corte está en `ExigirSegundoFactor.php:59-61`.

Las objeciones 1 (flash del aviso tras el rescate) y 4 (vistas publicadas) van al plan B, porque tocan avisos y documentación.

**Séptima ronda, primer sellado de A (3):** ninguna descartada.
- **Objeción 1:** era cierto que el comentario de la configuración prometía un rescate que `registrable()` (condición 5 de `admiteRescatePorCorreo`) niega. El comentario, el README y `### Actualizar` dicen ahora «tampoco sirve el código de rescate», y el test de documentación lo exige en el README, en el CHANGELOG y en `config/muni-mfa.php`.
- **Objeción 2:** `/mfa/ajustes` sale de «Fuera de alcance» y entra en la Tarea 3. Se verificó contra el código: `routes/web.php:39-46`, `ReforzarSesionParaAjustes.php:33-35` (hoy solo actúa en `GET`) y `Livewire/AjustesMfa.php:48-52` y `:65-66`. La guarda va en `boot()` y en `guardar()`, no solo en `guardar()`: `boot()` corre en cada petición de Livewire. Los tests comprueban primero que, sin el cambio, la sesión pasaría (`autorizado` y `RefuerzoDeSesion::cumple()` en `true`), para que el rojo sea real.
- **Objeción 3:** rojo propio del caso de documentación, con `--filter`.
- **Cambio por la objeción 1 del sellado de B:** el test de documentación de A ya no exige que el tramo entre `## [Sin publicar]` y `## [1.27.0]` esté vacío. Eso ya lo exige el test general (`DocumentacionTest.php:351-359`). Así B puede poner la 1.28.0 encima sin editar un test de A.

## Reglas para el constructor
- Sin Docker, sin red y sin `CARGA_MAX_TRABAJOS`. No leer `.env`.
- Prerrequisito: el worktree necesita `vendor/` y los repos hermanos `../laravel-muni-ui` y `../laravel-muni-shared`. Si faltan, parar y reportarlo: no correr `composer install` ni copiar `vendor/` de otro checkout.
- No editar `verificacion.txt` (solo lo anexa `verificar.sh`), ni este plan, ni la skill.
- Todo comando de PHP con `XDEBUG_MODE=off`.
- Solo tocar los archivos listados en cada tarea.
- Commit por tarea con `git -c core.fsmonitor=false commit --only -- <rutas de la tarea>`, mensaje en español con el porqué y sin ninguna atribución a IA. Sin push, sin tag, sin PR.
- No relajar, borrar ni saltar aserciones existentes. Si un test existente choca con el plan, parar y reportarlo.
- Los nombres de las funciones globales de los tests nuevos son los del plan. No reutilizar helpers definidos en otros `*Test.php`: Pest carga todos los archivos en el mismo proceso y un nombre repetido es un error fatal.

## Respuesta a la crítica ronda 8 (Gemini, sha256 0ac19452b84e756e)
Las 8 objeciones se contrastaron con el código del worktree (base `4bc09b0`). Todas se aceptan; ninguna es falso positivo.
1. **[FONDO] aceptada.** `tests/TestCase.php:117-120` no crea `mfa_settings` (`tests/Unit/AjustesMfaTest.php:31` lo aserta) y los tests que la consultan corren el stub (`AjustesExigenFactorFuerteTest.php:40`). El caso se parte en dos: «no se monta» (solo `assertForbidden`) y «ni una acción corre», que crea la tabla, monta cumpliendo, borra la passkey y llama `guardar()`, siguiendo `AjustesExigenFactorFuerteTest.php:101-111`. `boot()` (`Livewire/AjustesMfa.php:48-52`) corre en cada petición de Livewire, así que el 403 lo da `boot()` o `guardar()`.
2. **[FONDO] aceptada. Decisión pendiente de César.** Con step-up encendido, `StepUp::exigido()` (`StepUp.php:64-79`, `:120-131`) cuenta dos canales y `VerificarMfa.php:723` y `:884-888` gastan el rescate como primer factor sin marcar la sesión. Se aplica la variante **acotada** y no la de la crítica: la excepción vale solo para el correo que entró por la rama nueva del `catch` (`$rescateDelMapa`), no para todo rescate. La de la crítica (`esDeRescate()` sin más) cambiaría el step-up de las cuentas fuera del mapa, que hoy sí lo pasan (lo fija una regresión nueva). No rompe el plan B: su Tarea 2 ya trata el rescate como la salida exenta y se engancha al mismo bloque de A tras `StepUp::completarCon('email')`. Opción descartada por si César la prefiere: no tocar el step-up y documentar que, con step-up encendido, una cuenta del mapa con dos canales que cumplen su mínimo no tiene salida con el rescate.
3. **[FONDO] aceptada.** Test con una `PoliticaDeMfa` propia (patrón `AjustesRespetanLaPoliticaPropiaTest.php:30-46`, enlazada con `app()->bind` como en `:81`). `panel:codigo-de-rescate` no consulta la política (`src/Console/CodigoDeRescate.php`), así que el rescate se emite y el test falla si falta el `instanceof`.
4. **[FONDO] aceptada.** `Livewire/AjustesMfa.php:196-211` guarda clave por clave y solo captura `AjusteMfaNoPermitido`: con una sola clave el servicio daba el mismo error sin tocar `proyeccionValida()`. El test apaga TOTP y passkey en la misma petición; sin el corte en la proyección queda la fila de TOTP.
5. **[FONDO] aceptada.** `ReforzarSesionParaAjustes.php:27-29` y `:41-43`: el permiso se vuelve a comprobar aunque se reordene la pila. El bloque nuevo da 403 si el verbo no es `GET` **o** la cuenta no está autorizada. Test directo sobre `handle()` con `POST` autorizado y `GET` no autorizado (`routes/web.php:39` solo registra `GET`).
6. **[FONDO] aceptada.** Se aserta `session()->has('url.intended') === false` y se agrega el caso de orden: una sesión sin verificar va a `mfa.verify` (`ExigirSegundoFactor.php:82-92`). Ese caso pasa también sin el cambio; protege el orden, no la funcionalidad.
7. **[FONDO] aceptada.** El test de memoización comprueba otra cuenta en la misma petición y una petición nueva tras registrar la passkey (`Metodos/Passkey.php:59` consulta con `passkeys()`, sin relación cacheada). Test nuevo de mapa mixto en la Tarea 1.
8. **[FORMA] aceptada.** Citas corregidas: `Livewire/AjustesMfa.php:254-259`, `VerificarMfa.php:679-689`, `CodigoPendiente.php:158`.

Además, todos los comandos de Pest van con `--colors=never`.

PLAN_LISTO
