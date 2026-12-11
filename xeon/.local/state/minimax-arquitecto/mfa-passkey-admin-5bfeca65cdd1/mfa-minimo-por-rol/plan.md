# Plan: laravel-muni-mfa, mínimo de MFA por rol (passkey obligatoria en accesos administrativos)

## Datos de cliente: no

## Objetivo
César aprobó (6-dic) exigir passkeys en los accesos administrativos municipales. El paquete ya tiene passkeys (`Metodos/Passkey`, fuerza 3). Falta exigirlas **por rol**. Hoy `metodo_minimo` es uno solo para todo el sistema (`config/muni-mfa.php:43`, `PoliticaMfa::metodoMinimo`). Si se sube a `passkey` sin transición, toda cuenta sin passkey queda bloqueada: `SelectorDeMetodos::disponibles()` devuelve `[]` y `/verificar-mfa` no ofrece nada.

Qué entrega este plan:
1. Un mapa `minimo_por_rol` (rol → método) y una fecha de gracia. Sin configurar el mapa, el comportamiento no cambia.
2. `/mfa/ajustes` no deja apagar los canales que el mapa exige.
3. `ExigirSegundoFactor` revisa el mínimo del rol en **cada petición**, sin marca de sesión. Cubre las sesiones abiertas antes del despliegue. La cuenta que no cumple va a `route('mfa.metodos')` con un aviso en texto.
4. El código de rescate (`panel:codigo-de-rescate`) vuelve a funcionar cuando el correo no alcanza el mínimo. Es la salida fuera de gracia.

Es zona sensible (autenticación). La construye el constructor del flujo y la revisa otra casa (revisión en zona sensible). El push, el PR y el tag los hace César.

## Diagnóstico (archivo:línea, en el worktree `feature/claude-mfa-minimo-por-rol-20261206`, base `4bc09b0`)
1. `src/Support/PoliticaMfa.php:31-36`. `metodoMinimo(Authenticatable $usuario)` ignora a `$usuario` y lee solo `config('muni-mfa.metodo_minimo')`. El contrato `Contratos/PoliticaDeMfa.php:14` ya recibe la cuenta, así que el punto de extensión existe.
2. `src/Support/SelectorDeMetodos.php:47-60`. `disponibles()` filtra con `alcanzaElMinimo` usando `$politica->metodoMinimo($usuario)` (`:51`). Si el mínimo es inalcanzable, la lista queda vacía.
   - `:114-121`: `seguiriaCumpliendoSin()` devuelve `true` cuando el mínimo es `null`.
   - `:213-226`: `fuerzaDe()` es privada. Un id desconocido vale `PHP_INT_MAX`.
3. `src/Livewire/VerificarMfa.php`:
   - `:175`: `mount()` cae a `'email'` cuando `primero()` es `null`.
   - `:199`: luego `prepararCorreo()` manda un código que `verificar()` rechaza.
   - `:679-689`: `verificar()` llama a `$selector->elegir($usuario, $this->metodo)` antes de mirar el código. Con un mínimo mayor que el correo salta `AuthorizationException` («El método MFA seleccionado no está permitido.») y el código de rescate (`CodigoPendiente::esDeRescate`, `:796`, que vive en la columna del correo) nunca llega a comprobarse.
   - `:625-631`: `reenviar()` respeta el rescate, pero no comprueba si el correo está permitido y manda un código que no se aceptará.
4. `src/Support/AjustesMfa.php`:
   - `:135-140` y `:154-195`: `cumpleElMinimo()` usa solo el mínimo global.
   - `:214-218`: `canalesProtegidosPorLaPolitica()` devuelve `[]` con `PoliticaMfa`.
   - `:356`: punto de corte en `guardar()`.
   - `src/Livewire/AjustesMfa.php:244` y `:253-258` hacen el mismo corte en la pantalla.
   - Con `minimo_por_rol = ['super_admin' => 'passkey']` y el mínimo global en `null`, hoy se puede apagar la passkey y ningún administrador entra.
5. `src/Http/Middleware/ExigirSegundoFactor.php`:
   - `:82-94`: solo mira `MarcaDeVerificacion::estaVerificada()`.
   - `:104-128` (`estaExenta`): solo exime `mfa.verify`, las salidas y `exentas`.
6. El aviso en texto ya existe para otro caso:
   - `ReforzarSesionParaAjustes` redirige a `route('mfa.metodos')` (`src/Support/RefuerzoDeSesion.php:118-120`).
   - `MetodosDeVerificacion::mount()` pinta `$aviso` (`src/Livewire/MetodosDeVerificacion.php:180-187`) en la región `role="status"` de `resources/views/metodos-de-verificacion.blade.php:39`.
   - `hydrate()` lo limpia (`:221-224`).
7. `routes/web.php:67-82`. `mfa.metodos`, `mfa.respaldo`, `mfa.passkey.register.options` y `mfa.passkey.register` solo llevan `mfa.verificado`, no `mfa`. Un sistema que meta `mfa` en su grupo `web` haría un bucle si no se eximen por nombre. `OfertaDeRespaldo` usa `mfa.respaldo` (`:74-76`), no `mfa.metodos`.
8. `src/Http/Controllers/PasskeyMfaController.php:94` ya audita `mfa.metodo_registrado`. `src/Support/Auditoria.php:48-54` solo deja pasar las propiedades `metodo`, `motivo`, `via`, `ip_hash`, `dispositivo`, `cuando`, `clave`, `valor_anterior` y `valor_nuevo`.
9. Fixtures:
   - `tests/Fixtures/Usuario.php` no tiene `hasRole`, y `composer.json` no trae `spatie/laravel-permission`.
   - `src/Support/CerrojoDeCuenta.php:55` relee la cuenta con `fresh()`. Un atributo que no está en la base se pierde dentro del cerrojo.
   - `src/Console/CodigoDeRescate.php:52` y `:180` buscan la cuenta con `auth.providers.users.model`.
   - Por eso los roles de prueba van en un **mapa estático por id** en la clase de prueba. No hace falta columna ni migración de prueba.
10. `src/Support/AjustesMfa.php:310-316`. Este es el patrón que se reutiliza para roles: `method_exists($usuario, 'hasRole')` más `hasRole($rol)`. Un sistema sin roles no entra.
11. Fuerzas: `email` 1, `telegram` 1, `whatsapp` 1, `totp` 2, `passkey` 3, `recuperacion` 0 (último recurso, no cuenta). Se obtienen con `app(MfaChannelRegistry::class)->obtener($id)->fuerza()`. Si lanza `InvalidArgumentException` valen `PHP_INT_MAX`, igual que en `AjustesMfa.php:162-166`.

## Patrones de diseño (Refactoring Guru)
- **Strategy** (ya existe: `PoliticaDeMfa`). La estrategia por omisión `PoliticaMfa` se amplía con el mapa por rol y la gracia. No se crea otra estrategia.
- **Chain of Responsibility** (ya existe: la pila de middleware). `ExigirSegundoFactor` agrega un eslabón después de la marca de verificación. No se crea otro middleware que los sistemas tengan que registrar.
- La regla vive en un solo lugar: la clase final `MinimoPorRol`, con métodos estáticos (`mapa`, `para`, `fuerzaDe`, `cumple`, `finDeLaGracia`, `enGracia`, `pendiente`, `aviso`, `auditarUnaVez`). No son puros: leen la configuración, el contenedor y la sesión. La usan la política, los ajustes, el middleware y las pantallas. Así nadie calcula el mínimo del rol por su cuenta. `MinimoPorRol` **nunca** llama a `PoliticaDeMfa` ni a `SelectorDeMetodos`, para evitar recursión: lee el registro de canales.

## Paso 0. Suite base (antes de la Tarea 1)
- Comprobar que existen `vendor/` y los repos hermanos `../laravel-muni-ui` y `../laravel-muni-shared` (repositorios `path` de `composer.json`). Si falta alguno, **parar y reportarlo**: no correr `composer install` (sin red) ni copiar `vendor/` de otro checkout.
- Correr la suite base sin tocar nada: `bash $S/verificar.sh mfa-minimo-por-rol 0 'XDEBUG_MODE=off vendor/bin/pest'`. Si falla, **parar y reportarlo**: el plan supone la base en verde.
- Contexto: el arquitecto intentó correrla el 6-dic en un worktree desechable de `origin/develop` (`4bc09b0`). Usó el `vendor/` de `~/Dev/muni/laravel-muni-mfa` (Laravel 13.38) y enlazó los hermanos. Falló porque ese `vendor/` no trae `spatie/laravel-passkeys` (`Trait "Spatie\LaravelPasskeys\Models\Concerns\InteractsWithPasskeys" not found`). No hubo permiso para un `composer install` sin red. Un segundo intento, también del 6-dic, se hizo en este mismo worktree mientras el coordinador corría `composer update` vía `carga-segura`. Se esperó más de 10 minutos con comprobaciones periódicas y `vendor/autoload.php` nunca apareció: el trabajo seguía en la cola de `carga-segura`. **Resultado medido de la base: ninguno.** No hay conteo de verdes ni rojos. Por eso este Paso 0 es obligatorio y su `verificacion.txt` es la única medición de la base. La lista de `## Verificación final` es una lectura del código, no una medición.

## Tarea 1. MinimoPorRol, la política y la gracia

### Archivos
- `config/muni-mfa.php` (modificar)
- `src/Support/MinimoPorRol.php` (nuevo)
- `src/Support/PoliticaMfa.php` (modificar)
- `tests/Fixtures/UsuarioConRoles.php` (nuevo)
- `tests/Feature/MinimoPorRolTest.php` (nuevo)

### Implementación
1. En `config/muni-mfa.php`, justo después de `'metodo_minimo' => null,` (`:43`), agregar un bloque de comentario en español, con el estilo del archivo, y dos claves:
   - `'minimo_por_rol' => [],`. Es un mapa rol → id de método, por ejemplo `['super_admin' => 'passkey', 'admin' => 'passkey']`. Vacío por omisión: no cambia nada.
   - `'minimo_por_rol_gracia_hasta' => env('MFA_MINIMO_POR_ROL_GRACIA_HASTA'),`. Fecha `AAAA-MM-DD` o `AAAA-MM-DD HH:MM[:SS]`, en la zona horaria de la app. Una fecha sola vale desde las 00:00 de ese día.
   - El comentario debe decir, literalmente:
     - Un id desconocido (`'pasky'`), un método de último recurso (`'recuperacion'`), un método fuera de `metodos_permitidos` o un canal apagado no lo cumple nadie. Fuera de gracia, esas cuentas solo entran con un código de rescate.
     - Una fecha inválida, inexistente (`2026-02-30`) o con otro formato equivale a «sin gracia» (falla cerrado).
     - La gracia termina al **empezar** la fecha indicada: con `2027-01-15` el último día completo es el 14-01-2027. Con hora (`2027-01-15 08:30`) termina a esa hora.
     - En gracia, la cuenta que no tiene el método del rol entra con sus otros métodos **solo para inscribirlo**: el panel queda cerrado hasta registrarlo.
     - Solo cuenta el rol según `hasRole()`. Un sistema sin roles no se ve afectado.
     - Con el segundo factor apagado (`enabled`) no se exige nada.
2. Crear `src/Support/MinimoPorRol.php`, `final class MinimoPorRol`, namespace `Muni\Mfa\Support`, `declare(strict_types=1)`. Imports: `Carbon\CarbonImmutable`, `DateTimeImmutable`, `Illuminate\Contracts\Auth\Authenticatable`, `InvalidArgumentException` y `Muni\Mfa\Contratos\MetodoMfaDeUltimoRecurso`. Métodos:
   - `public static function mapa(): array` (`@return array<string, string>`). Lee `config('muni-mfa.minimo_por_rol')`. Si no es arreglo, devuelve `[]`. Conserva solo las entradas con clave `string` no vacía y valor `string` no vacío. Las demás se ignoran.
   - `public static function fuerzaDe(?string $id): int`. Con `null` devuelve `0`. Si no, toma `$canal = app(MfaChannelRegistry::class)->obtener($id)`:
     - con `InvalidArgumentException` devuelve `PHP_INT_MAX`;
     - si `$canal instanceof MetodoMfaDeUltimoRecurso`, devuelve `PHP_INT_MAX`. Su fuerza depende de la cuenta (`fuerzaPara`, `SelectorDeMetodos.php:249-251`) y no puede ser un mínimo; se trata igual que un id desconocido;
     - en otro caso, `$canal->fuerza()`.
   - `public static function para(Authenticatable $usuario): ?string`. Devuelve `null` si `mapa()` está vacío o la cuenta no tiene `hasRole` (`method_exists`). Si no, recorre el mapa y, entre los roles que cumplen `(bool) $usuario->hasRole($rol)`, devuelve el método de **mayor** `fuerzaDe()`. Si empatan, el primero del mapa. Si ningún rol calza, `null`.
   - `public static function cumple(Authenticatable $usuario, string $minimo): bool`. Corre en cada petición del panel, así que no consulta nada de más. Calcula `$fuerzaMinima = self::fuerzaDe($minimo)`; si es `PHP_INT_MAX`, devuelve `false` sin recorrer nada. Si no, recorre `app(MfaChannelRegistry::class)->registrados()` (no `disponiblesPara()`, que consulta todos los canales). Para cada canal comprueba **en este orden** y pasa al siguiente en cuanto una falla:
     1. no es `MetodoMfaDeUltimoRecurso`;
     2. `$canal->fuerza() >= $fuerzaMinima`;
     3. `in_array($canal->clave(), PoliticaMfa::permitidosDelSistema(), true)`;
     4. `$canal->habilitado()`;
     5. recién entonces `$canal->disponiblePara($usuario)`, que es la única que puede tocar la base.

     Al primer canal que pasa las cinco, devuelve `true`. Si ninguno pasa, devuelve `false`. Los canales más débiles que el mínimo (correo, Telegram, WhatsApp con mínimo passkey) se descartan en el paso 2 y nunca se consultan. No se promete un número de consultas: `habilitado()` puede leer `mfa_settings` o su caché (`AjustesMfa.php:108`) y `hasRole()` puede cargar los roles.
   - `public static function finDeLaGracia(): ?CarbonImmutable`. Parseo estricto, sin desbordes:
     ```php
     $valor = config('muni-mfa.minimo_por_rol_gracia_hasta');

     if (! is_string($valor)) {
         return null;
     }

     $formato = match (strlen($valor)) {
         10 => '!Y-m-d',
         16 => '!Y-m-d H:i',
         19 => '!Y-m-d H:i:s',
         default => null,
     };

     if ($formato === null) {
         return null;
     }

     $zona = config('app.timezone');

     // Siempre dentro de try: según la versión, Carbon lanza
     // InvalidFormatException (que extiende InvalidArgumentException) en vez
     // de devolver false.
     try {
         $fecha = CarbonImmutable::createFromFormat($formato, $valor, is_string($zona) ? $zona : null);
         $errores = DateTimeImmutable::getLastErrors();

         // `createFromFormat` desborda (2026-02-30 → 02-03-2026, 24:00 → día
         // siguiente) sin lanzar: solo vale si la fecha vuelve a escribirse igual.
         if (! $fecha instanceof CarbonImmutable
             || ($errores !== false && ($errores['warning_count'] > 0 || $errores['error_count'] > 0))
             || $fecha->format(ltrim($formato, '!')) !== $valor) {
             return null;
         }
     } catch (InvalidArgumentException) {
         return null;
     }

     return $fecha;
     ```
     El `try` no es opcional. `InvalidArgumentException` ya está en los imports.
   - `public static function enGracia(): bool`. Devuelve `$fin !== null && now()->lt($fin)`.
   - `public static function pendiente(Authenticatable $usuario): ?string`. Devuelve el método que exige el rol cuando la cuenta **no** lo cumple, y `null` en los demás casos. Se calcula **una vez por petición y por cuenta**: el middleware, el aviso y `hydrate()` lo piden en la misma petición. El resultado se guarda en los atributos de la petición, no en una variable estática ni con `once()`, que bajo Octane vivirían más que la petición:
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
     `para()` y `cumple()` no se memorizan: los usa `PoliticaMfa` y no hacen falta más de una vez por llamada.
   - `public static function registrable(string $metodo): bool`. Dice si hay en este sistema un canal con el que se pueda cumplir `$metodo`. Es `true` si `self::fuerzaDe($metodo) < PHP_INT_MAX` y en `app(MfaChannelRegistry::class)->registrados()` existe un canal que no es `MetodoMfaDeUltimoRecurso`, con `fuerza() >= self::fuerzaDe($metodo)`, en `PoliticaMfa::permitidosDelSistema()` y con `habilitado()`. Un id desconocido, un método de último recurso o un canal apagado o no permitido dan `false`.
3. Cambiar `PoliticaMfa::metodoMinimo()` a esta regla exacta:
   ```php
   public function metodoMinimo(Authenticatable $usuario): ?string
   {
       $global = config('muni-mfa.metodo_minimo');
       $global = is_string($global) && $global !== '' ? $global : null;
       $delRol = MinimoPorRol::para($usuario);

       if ($delRol === null) {
           return $global;
       }

       // En gracia, quien todavía no tiene el método del rol entra con lo que
       // tiene (el mínimo del sistema). La exigencia de inscribirlo la impone
       // ExigirSegundoFactor en cada petición.
       if (MinimoPorRol::enGracia() && ! MinimoPorRol::cumple($usuario, $delRol)) {
           return $global;
       }

       if ($global === null) {
           return $delRol;
       }

       return MinimoPorRol::fuerzaDe($delRol) > MinimoPorRol::fuerzaDe($global) ? $delRol : $global;
   }
   ```
   `SelectorDeMetodos` y `AjustesMfa::metodoMinimo()` no se tocan en esta tarea.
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
| nada cambia. La gracia deja entrar con lo que la cuenta tiene; una fecha
| inválida no da gracia.
*/
beforeEach(function (): void {
    config()->set('auth.providers.users.model', UsuarioConRoles::class);
    config()->set('muni-mfa.step_up.enabled', false);
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', []);
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', null);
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
        ->and($selector->seguiriaCumpliendoSin($admin, 'totp'))->toBeTrue()
        ->and($selector->seguiriaCumpliendoSin($funcionario, 'passkey'))->toBeTrue()
        ->and($selector->seguiriaCumpliendoSin($funcionario, 'totp'))->toBeTrue();
});

it('en gracia, el administrador sin passkey entra con lo que tiene; el que ya la tiene no puede quitarla', function (): void {
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2027-01-15 00:00:00');
    $sinPasskey = cuentaConRolesParaElMinimo(['super_admin'], totp: true);
    $conPasskey = cuentaConRolesParaElMinimo(['super_admin'], passkey: true, totp: true);
    $selector = app(SelectorDeMetodos::class);

    expect(MinimoPorRol::enGracia())->toBeTrue()
        ->and(MinimoPorRol::pendiente($sinPasskey))->toBe('passkey')
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($sinPasskey))->toBeNull()
        ->and(idsDelSelectorConRoles($sinPasskey))->toBe(['totp', 'email'])
        ->and($selector->seguiriaCumpliendoSin($sinPasskey, 'totp'))->toBeTrue()
        ->and(MinimoPorRol::pendiente($conPasskey))->toBeNull()
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($conPasskey))->toBe('passkey')
        ->and(idsDelSelectorConRoles($conPasskey))->toBe(['passkey'])
        ->and($selector->seguiriaCumpliendoSin($conPasskey, 'passkey'))->toBeFalse();
});

it('vencida la gracia, el administrador sin passkey no tiene métodos', function (): void {
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2026-12-01');
    $admin = cuentaConRolesParaElMinimo(['super_admin'], totp: true);

    expect(MinimoPorRol::enGracia())->toBeFalse()
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($admin))->toBe('passkey')
        ->and(idsDelSelectorConRoles($admin))->toBe([]);
});

it('una fecha de gracia inválida no da gracia: falla cerrado', function (mixed $fecha): void {
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', $fecha);
    $admin = cuentaConRolesParaElMinimo(['super_admin'], totp: true);

    expect(MinimoPorRol::finDeLaGracia())->toBeNull()
        ->and(MinimoPorRol::enGracia())->toBeFalse()
        ->and(idsDelSelectorConRoles($admin))->toBe([]);
})->with([
    'texto cualquiera' => ['no-es-fecha'],
    'mes imposible' => ['2026-13-45'],
    'vacía' => [''],
    'relativa en inglés' => ['next year'],
    'número' => [20270115],
    'día que no existe (PHP lo desborda)' => ['2026-02-30'],
    'hora 24 (PHP la desborda)' => ['2026-12-01 24:00'],
    'formato con barra' => ['15/01/2027'],
]);

it('una fecha de gracia válida se lee en los tres formatos y en la zona de la app', function (string $fecha, string $esperada): void {
    config()->set('app.timezone', 'America/Santiago');
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', $fecha);

    expect(MinimoPorRol::finDeLaGracia()?->format('Y-m-d H:i:s e'))->toBe($esperada)
        ->and(MinimoPorRol::enGracia())->toBeTrue();
})->with([
    'solo fecha' => ['2027-01-15', '2027-01-15 00:00:00 America/Santiago'],
    'con hora y minuto' => ['2027-01-15 08:30', '2027-01-15 08:30:00 America/Santiago'],
    'con segundos' => ['2027-01-15 08:30:15', '2027-01-15 08:30:15 America/Santiago'],
]);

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
```

### Verificación de la tarea 1
- Rojo: `bash $S/verificar.sh mfa-minimo-por-rol 1 --rojo 'XDEBUG_MODE=off vendor/bin/pest tests/Feature/MinimoPorRolTest.php'`
- Verde: `bash $S/verificar.sh mfa-minimo-por-rol 1 'XDEBUG_MODE=off vendor/bin/pest tests/Feature/MinimoPorRolTest.php tests/Feature/MfaSeleccionTest.php tests/Feature/MfaQuitarRespetaLaPoliticaTest.php tests/Feature/MfaDesafioPorMetodoTest.php tests/Feature/MfaCodigoDeRecuperacionEnDesafioTest.php tests/Feature/StepUpNoCuentaLaRecuperacionTest.php tests/Feature/MfaBajaAtomicaTest.php tests/Feature/AjustesRespetanElMinimoTest.php tests/Feature/AjustesRespetanLaPoliticaPropiaTest.php tests/Unit/AjustesMfaTest.php'` (el archivo nuevo más los existentes que usan `PoliticaMfa`, el selector, las bajas y los ajustes)

Commit: `git -c core.fsmonitor=false commit --only -- config/muni-mfa.php src/Support/MinimoPorRol.php src/Support/PoliticaMfa.php tests/Fixtures/UsuarioConRoles.php tests/Feature/MinimoPorRolTest.php`

## Tarea 2. Los ajustes protegen los canales que exige el mapa

### Archivos
- `src/Support/AjustesMfa.php` (modificar)
- `src/Support/AjusteMfaNoPermitido.php` (modificar)
- `src/Livewire/AjustesMfa.php` (modificar)
- `resources/views/ajustes-mfa.blade.php` (modificar)
- `tests/Feature/AjustesRespetanElMinimoTest.php` (agregar casos al final; **no** tocar los existentes ni el `beforeEach`)

Imports nuevos: `use Muni\Mfa\Support\MinimoPorRol;` no hace falta en `src/Support/AjustesMfa.php`, porque está en el mismo namespace.

### Implementación
1. En `AjustesMfa` (servicio), nuevo método público `canalesProtegidosPorElMinimoPorRol(): array` (`@return array<int, string>`):
   - Si `MinimoPorRol::mapa()` está vacío, devuelve `[]`.
   - Calcula `$fuerzas` = las `MinimoPorRol::fuerzaDe($metodo)` de los valores del mapa que cumplen `1 < fuerza < PHP_INT_MAX`. Se descartan las de fuerza ≤ 1, que el correo cumple y el correo no se apaga, y los ids que nadie cumple. Si `$fuerzas` queda vacío, devuelve `[]`.
   - `$umbral = min($fuerzas)`. Hay que proteger lo que cumpliría a cualquiera de las cuentas exigentes del mapa, porque una cuenta puede tener solo uno de esos canales. Con `['funcionario' => 'email', 'super_admin' => 'passkey']` el umbral es 3, no 1.
   - Luego recorre `$this->claves()` igual que `canalesProtegidosPorLaPolitica()`. Salta `email`, `step_up`, las claves que `obtener()` no conoce y los `MetodoMfaDeUltimoRecurso`. Devuelve las claves cuya `fuerza() >= $umbral`, en el orden de `claves()`.
   - No depende del binding de la política. Rige también con una `PoliticaDeMfa` propia, porque el mapa es configuración del paquete.
2. `AjusteMfaNoPermitido::protegidoPorElMinimoPorRol(string $clave): self` con el mensaje: `'El mínimo por rol de este sistema (muni-mfa.minimo_por_rol) puede exigir «'.$clave.'» a algunas cuentas: no se puede apagar desde esta pantalla.'`
3. En `AjustesMfa::guardar()`, justo después del corte de `canalesProtegidosPorLaPolitica()` (`:356`) y antes del cerrojo: `if (! $valor && in_array($clave, $this->canalesProtegidosPorElMinimoPorRol(), true)) { throw AjusteMfaNoPermitido::protegidoPorElMinimoPorRol($clave); }`
4. En `Livewire/AjustesMfa::proyeccionValida()`, calcular `$protegidosPorRol = $ajustes->canalesProtegidosPorElMinimoPorRol();` junto a `$protegidos` (`:244`). Agregar un bloque igual al de `:253-258` con ese arreglo y el mensaje nuevo. El orden es: correo, luego política propia, luego mínimo por rol.
5. `cumpleElMinimo()` **no** se toca. La protección por canal es más estricta que proyectar el mínimo del rol: la proyección dejaría apagar TOTP si queda la passkey, y eso deja fuera a una cuenta del mapa que solo tiene TOTP.
6. Aviso para quien apaga por configuración. La pantalla no puede impedir un apagado que no pasa por `guardar()` (`canales.passkey.enabled=false` o `.env`), pero sí avisarlo. En el servicio, nuevo método público `avisoDelMinimoPorRol(): ?string`:
   - Recorre los valores **distintos** de `MinimoPorRol::mapa()`, en orden. Para cada `$metodo`, el problema es:
     - `'no existe en este sistema'` si `app(MfaChannelRegistry::class)->obtener($metodo)` lanza `InvalidArgumentException`, o si el canal es `MetodoMfaDeUltimoRecurso`;
     - `'está apagado'` si `! in_array($metodo, $this->claves(), true) || ! $this->habilitado($metodo)`;
     - `'no está permitido (metodos_permitidos)'` si `! in_array($metodo, PoliticaMfa::permitidosDelSistema(), true)`;
     - ninguno en otro caso.
   - Por cada método con problema arma `'El mínimo por rol (muni-mfa.minimo_por_rol) exige «'.$metodo.'», pero ese método '.$problema.': las cuentas con ese rol no pueden cumplirlo y, terminada la gracia, solo entran con un código de rescate. Revisa la configuración del sistema.'`
   - Une los textos con un espacio. Devuelve `null` si no hay ninguno.
7. `Livewire/AjustesMfa::render()` pasa a la vista `'avisoDelMinimoPorRol' => $ajustes->avisoDelMinimoPorRol()`. En `resources/views/ajustes-mfa.blade.php`, justo antes de `<form id="mfa-ajustes-form"` (`:25`):
   ```blade
   @if ($avisoDelMinimoPorRol)
       <p class="mfa-error mfa-aviso-minimo" role="alert">{{ $avisoDelMinimoPorRol }}</p>
   @endif
   ```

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

it('con minimo_por_rol que exige passkey, la pantalla no deja apagar la passkey', function (): void {
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);

    livewire(AjustesMfa::class)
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

it('si el canal que exige el mapa está apagado por configuración, la pantalla lo avisa en texto', function (): void {
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    config()->set('muni-mfa.canales.passkey.enabled', false);
    $texto = 'El mínimo por rol (muni-mfa.minimo_por_rol) exige «passkey», pero ese método está apagado: las cuentas con ese rol no pueden cumplirlo y, terminada la gracia, solo entran con un código de rescate. Revisa la configuración del sistema.';

    expect(app(ServicioDeAjustes::class)->avisoDelMinimoPorRol())->toBe($texto);

    livewire(AjustesMfa::class)
        ->assertSee($texto)
        ->assertSeeHtml('class="mfa-error mfa-aviso-minimo" role="alert"');
});

it('el aviso de ajustes también nombra un id que no existe o no está permitido', function (): void {
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.metodos_permitidos', ['passkey', 'email', 'recuperacion']);
    config()->set('muni-mfa.minimo_por_rol', ['admin' => 'pasky', 'jefe' => 'totp']);

    $aviso = (string) app(ServicioDeAjustes::class)->avisoDelMinimoPorRol();

    expect($aviso)->toContain('exige «pasky», pero ese método no existe en este sistema')
        ->and($aviso)->toContain('exige «totp», pero ese método no está permitido (metodos_permitidos)');
});

it('con el canal del mapa encendido y permitido no hay aviso', function (): void {
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);

    expect(app(ServicioDeAjustes::class)->avisoDelMinimoPorRol())->toBeNull();

    livewire(AjustesMfa::class)->assertDontSeeHtml('mfa-aviso-minimo');
});
```

### Verificación de la tarea 2
- Rojo: `bash $S/verificar.sh mfa-minimo-por-rol 2 --rojo 'XDEBUG_MODE=off vendor/bin/pest tests/Feature/AjustesRespetanElMinimoTest.php'`
- Verde: `bash $S/verificar.sh mfa-minimo-por-rol 2 'XDEBUG_MODE=off vendor/bin/pest tests/Feature/AjustesRespetanElMinimoTest.php tests/Feature/AjustesRespetanLaPoliticaPropiaTest.php'`

Commit: `git -c core.fsmonitor=false commit --only -- src/Support/AjustesMfa.php src/Support/AjusteMfaNoPermitido.php src/Livewire/AjustesMfa.php resources/views/ajustes-mfa.blade.php tests/Feature/AjustesRespetanElMinimoTest.php`

## Tarea 3. Exigencia en cada petición, código de rescate, mensaje fuera de gracia y auditoría

### Archivos
- `src/Support/MinimoPorRol.php` (agregar el aviso y la auditoría)
- `src/Http/Middleware/ExigirSegundoFactor.php` (modificar)
- `src/Livewire/VerificarMfa.php` (modificar)
- `resources/views/verificar-mfa.blade.php` (modificar)
- `src/Livewire/MetodosDeVerificacion.php` (modificar)
- `tests/Feature/ExigenciaDelMinimoPorRolTest.php` (nuevo)
- `tests/Feature/DocumentacionTest.php` (agregar un caso al final; no tocar los existentes)
- `CHANGELOG.md`, `README.md` (modificar)

### Implementación
1. En `MinimoPorRol`:
   - `public const CLAVE_AUDITADO = 'muni-mfa.minimo-por-rol.auditado';`
   - `public static function aviso(Authenticatable $usuario): ?string`. Si `pendiente($usuario)` es `null`, devuelve `null`. Si no, arma `$nombre` según el método: `passkey` es `'una passkey (llave de acceso)'`, `totp` es `'una aplicación autenticadora'`, `email` es `'el correo'` y cualquier otro es `'el método «'.$id.'»'`. Con esto devuelve:
     - **Método imposible** (`! self::registrable($pendiente)`), haya gracia o no: `'Tu rol exige '.$nombre.', pero en este sistema no se puede registrar: es un error de configuración. Avisa a quien administra el sistema.'` No promete el rescate ni pide agregar nada.
     - **En gracia:** `'Tu rol exige '.$nombre.' para entrar a este sistema. Agrega ese método aquí para seguir. Puedes entrar con tus otros métodos para hacerlo hasta el '.$limite.'; después necesitarás un código de rescate.'` `$limite` dice el último momento completo:
       ```php
       $limite = $fin->format('H:i:s') === '00:00:00'
           ? $fin->subDay()->format('d-m-Y').' inclusive'
           : $fin->format('d-m-Y').' a las '.$fin->format('H:i');
       ```
       Con `2027-01-15` el texto dice «hasta el 14-01-2027 inclusive». Con `2027-01-15 08:30` dice «hasta el 15-01-2027 a las 08:30».
     - **Fuera de gracia:** `'Tu rol exige '.$nombre.' para entrar a este sistema. Agrega ese método aquí para seguir.'`
   - **Decisión (objeción 4, opción a):** la gracia **no** abre el panel. Solo permite entrar con los otros métodos para inscribir el del rol, y el middleware cierra el panel desde el día en que se configura el mapa. Los textos (aviso, config, CHANGELOG y README) lo dicen así. La opción (b), dejar pasar al panel en gracia tras redirigir una vez por sesión, choca con «sin marca de sesión» y queda para que César la decida si la quiere (`## Fuera de alcance`).
   - `public static function admiteRescatePorCorreo(Authenticatable $usuario): bool`. Cuándo el código de rescate por correo vale para una cuenta a la que el selector no le ofrece el correo. Devuelve `true` solo si se cumplen las cinco:
     1. `app(PoliticaDeMfa::class) instanceof PoliticaMfa`. Con una política propia (seguridad-graneros exige TOTP a sus administradores) no se toca nada: rige `elegir()`, como hoy.
     2. `($exigido = self::para($usuario)) !== null`: la cuenta está en el mapa, **cumpla o no** su mínimo. La que lo cumple y perdió el dispositivo de su passkey (sin códigos de recuperación) también necesita la salida. Si no, solo quedaría tocar la base a mano.
     3. `self::fuerzaDe(<mínimo global>) <= self::fuerzaDe('email')`, donde el mínimo global es `config('muni-mfa.metodo_minimo')` normalizado igual que en `PoliticaMfa` (`null` vale 0). Lo que cierra el mínimo global sigue cerrado para el rescate, como hoy (`VerificarMfa.php:680-688`).
     4. `in_array('email', PoliticaMfa::permitidosDelSistema(), true)`.
     5. `self::registrable($exigido)`. Si el método exigido no se puede registrar, el rescate no tiene salida (el middleware mandaría a `mfa.metodos` para siempre) y no se promete.

     **Por qué es seguro.** El rescate no lo pide la persona: lo emite un operador con acceso a la consola (`panel:codigo-de-rescate`). Ese comando cambia la contraseña por una temporal y cierra las sesiones (`RescateDeCuenta`). El código es de un solo uso, vive poco y tiene su propio tope de fallos (`CodigoPendiente::fallosDeRescate`). Es la misma confianza que el rescate ya tiene hoy para cualquier cuenta sin mapa. Lo que no hace: no salta el mínimo global, el correo no permitido ni una política propia.

     **Después de entrar con rescate**, una cuenta del mapa no va a su destino: va a `route('mfa.metodos')` (punto 3), para reemplazar el factor perdido.
     - Si todavía no cumple el mínimo, el middleware la mantiene ahí.
     - Si lo cumple (passkey registrada en un dispositivo perdido), **registra la passkey nueva y después quita la que perdió**. En ese orden: con mínimo `passkey`, `quitar()` rechaza quitar la única passkey (`SelectorDeMetodos.php:114-140`, `seguiriaCumpliendoSin`). Con dos registradas, quitar una deja `$sigueRegistrado = true` y se acepta. La página se lo dice con `AVISO_TRAS_RESCATE`. El panel queda abierto con esa sesión, igual que hoy tras un rescate.

     Imports nuevos en `MinimoPorRol` (Tarea 3): `Illuminate\Database\Eloquent\Model` (lo usa `auditarUnaVez`) y `Muni\Mfa\Contratos\PoliticaDeMfa`.
   - `public const CLAVE_AVISO_RESCATE = 'muni-mfa.minimo-por-rol.rescate';` y `public const AVISO_TRAS_RESCATE = 'Entraste con un código de rescate. Registra el método nuevo y después quita el que perdiste.';`
   - `public static function avisoTrasRescate(): ?string`: `return session()->pull(self::CLAVE_AVISO_RESCATE) === true ? self::AVISO_TRAS_RESCATE : null;`. Lo consume `MetodosDeVerificacion::mount()` una sola vez.
   - `public static function auditarUnaVez(Model $usuario, string $minimo): void`. Primero calcula `$motivo = self::enGracia() ? 'en_gracia' : 'fuera_de_gracia'` y `$clave = (string) $usuario->getKey().':'.$motivo`. Si `session()->get(self::CLAVE_AUDITADO) === $clave`, no hace nada. Si no, llama a `Auditoria::registrar('mfa.minimo_por_rol_no_cumplido', $usuario, ['metodo' => $minimo, 'motivo' => $motivo])` y luego `session()->put(self::CLAVE_AUDITADO, $clave)`. El motivo va en la clave para que una sesión abierta en gracia que sigue viva cuando la gracia vence registre también `fuera_de_gracia`. Nada de la credencial.
2. En `ExigirSegundoFactor`:
   - Imports nuevos: `use Illuminate\Database\Eloquent\Model;` y `use Muni\Mfa\Support\MinimoPorRol;`.
   - Constante privada `RUTAS_DE_INSCRIPCION = ['mfa.metodos', 'mfa.respaldo', 'mfa.passkey.register.options', 'mfa.passkey.register']`. `mfa.verify` no va: `estaExenta()` ya la exime antes (`ExigirSegundoFactor.php:106`).
   - En `handle()`, **después** del bloque `if (! MarcaDeVerificacion::estaVerificada()) { … }` (`:82-92`) y antes del `return $next($request);` final, agregar:
     ```php
     // El mínimo de MFA del rol (`minimo_por_rol`), en CADA petición y sin
     // marca de sesión: cubre las sesiones abiertas antes de configurarlo y se
     // levanta solo al registrar el método. Las rutas para inscribirlo quedan
     // libres por nombre, para que un sistema con `mfa` en `web` no haga un bucle.
     $usuario = Auth::user();

     if ($usuario !== null && ! $request->routeIs(...self::RUTAS_DE_INSCRIPCION)) {
         $pendiente = MinimoPorRol::pendiente($usuario);

         if ($pendiente !== null) {
             if ($usuario instanceof Model) {
                 MinimoPorRol::auditarUnaVez($usuario, $pendiente);
             }

             return redirect()->route('mfa.metodos');
         }
     }
     ```
   - No se guarda `url.intended`. Las salidas y `exentas` ya salieron antes por `estaExenta()`.
3. En `VerificarMfa`:
   - Imports nuevos: `use Muni\Mfa\Support\MfaChannelRegistry;` y `use Muni\Mfa\Support\MinimoPorRol;`.
   - Método privado nuevo. El código de rescate es una salida para el mínimo del rol, no una ampliación de permisos:
     ```php
     /** Si hay un código de rescate vigente y el mapa por rol es lo único que le cierra el correo a esta cuenta. */
     private function rescateAdmitido(Model&Authenticatable $usuario): bool
     {
         return CodigoPendiente::esDeRescate($usuario)
             && MinimoPorRol::admiteRescatePorCorreo($usuario);
     }

     /** El aviso de una cuenta sin métodos: solo promete el rescate cuando el rescate sirve. */
     private function avisoSinMetodoPara(Model&Authenticatable $usuario): string
     {
         return MinimoPorRol::admiteRescatePorCorreo($usuario) ? self::AVISO_SIN_METODO : self::AVISO_SIN_METODO_DEL_SISTEMA;
     }
     ```
   - `public const AVISO_SIN_METODO = 'Esta cuenta no tiene un método de verificación que alcance el mínimo que exige su rol. Pide un código de rescate a quien administra el sistema y, al entrar, registra el método que falta.';`
   - `public const AVISO_SIN_METODO_DEL_SISTEMA = 'Esta cuenta no tiene un método de verificación que alcance el mínimo de este sistema. Avisa a quien administra el sistema: tiene que revisar tus métodos o la configuración del segundo factor.';` No promete el rescate: se usa cuando el rescate no serviría (mínimo global, correo no permitido, política propia o método exigido que no se puede registrar).
   - Propiedad `#[Locked] public ?string $avisoSinMetodo = null;`
   - `mount()` (`:175`): reemplazar la línea por
     ```php
     $primero = app(SelectorDeMetodos::class)->primero($usuario);

     // Con un rescate vigente que el mapa por rol admite, la pantalla abre
     // en el correo: es donde se escribe ese código, aunque el selector solo
     // ofrezca la passkey (la cuenta la perdió). `prepararCorreo()` reutiliza
     // el código vigente y no manda nada.
     $this->metodo = $this->rescateAdmitido($usuario) ? 'email' : ($primero?->id() ?? 'email');

     // Sin ningún método que alcance el mínimo no se manda un correo que
     // `verificar()` después rechaza. La única entrada es un código de
     // rescate vigente que el mapa por rol admite; vive en la columna del
     // correo.
     if ($primero === null && ! $this->rescateAdmitido($usuario)) {
         $this->avisoSinMetodo = $this->avisoSinMetodoPara($usuario);

         return;
     }
     ```
   - `verificar()` (`:679-689`): en el `catch (AuthorizationException)`, si `$this->metodo === 'email' && $this->rescateAdmitido($usuario)`, asignar `$metodo = app(MfaChannelRegistry::class)->obtener('email');` y seguir. `MfaChannelInterface` extiende `MetodoMfa`. El resto del flujo sigue igual: refuerzo, step-up, la rama del correo con `$deRescate` y sus topes, y el contador de fallos de rescate. En cualquier otro caso, el `catch` queda como está. Un código de correo **normal** sigue rechazándose cuando el correo no alcanza el mínimo. El rescate también se rechaza, igual que hoy, en tres casos: el sistema sacó `email` de `metodos_permitidos`, el mínimo global exige más que el correo, o el sistema usa una `PoliticaDeMfa` propia. Además, nuevo: se rechaza si el método del rol no se puede registrar.
   - `verificar()`, rama del correo al acertar (`:880-905`): después de `StepUp::completarCon('email');` y antes de `$this->redirectAfterVerification();`, agregar:
     ```php
     // Quien entró con rescate a una cuenta del mapa va primero a sus
     // métodos: perdió el factor del rol y tiene que reemplazarlo. Destino
     // fijo del servidor, nunca `url.intended`.
     if ($deRescate && MinimoPorRol::para($usuario) !== null) {
         session()->flash(MinimoPorRol::CLAVE_AVISO_RESCATE, true);
         $this->redirect(route('mfa.metodos'), navigate: false);

         return;
     }
     ```
   - `reenviar()`: después del bloque `if (CodigoPendiente::esDeRescate($usuario)) { … return; }` (`:625-631`) y antes del tope de reenvíos, agregar:
     ```php
     try {
         app(SelectorDeMetodos::class)->elegir($usuario, 'email');
     } catch (AuthorizationException) {
         $this->avisoDeReenvio = $this->avisoSinMetodoPara($usuario);
         $this->codigoReenviado = false;

         return;
     }
     ```
4. En `resources/views/verificar-mfa.blade.php`:
   - Después del bloque de `$avisoDelSistema` (`:11-13`), agregar `@if ($avisoSinMetodo)<p class="mfa-error mfa-aviso-minimo" role="alert">{{ $avisoSinMetodo }}</p>@endif`, con el mismo formato de líneas que los bloques vecinos.
   - Con `$avisoSinMetodo` la pantalla no debe anunciar un código que no se mandó. El `@else` de la bajada del correo (`:59-88`, «Escribe el código de seis dígitos que te enviamos… Vence en…») pasa a `@elseif (! $avisoSinMetodo)`. El botón «Enviar otro código» (`:317-329`) se envuelve en `@unless ($avisoSinMetodo) … @endunless`. `reenviar()` mantiene su guarda del servidor (punto 3): ocultar el botón no es la defensa.
5. En `MetodosDeVerificacion` (import nuevo: `use Muni\Mfa\Support\MinimoPorRol;`; `Authenticatable` ya está importado en `:11`). `usuario()` devuelve `?Model` (`:996`), así que se usa `instanceof Authenticatable`:
   - `mount()` (`:186`) queda así:
     `$this->aviso = RefuerzoDeSesion::avisoSinFactorFuerte() ?? MinimoPorRol::avisoTrasRescate() ?? (($cuenta = $this->usuario()) instanceof Authenticatable ? MinimoPorRol::aviso($cuenta) : null);`

     `avisoTrasRescate()` va antes del aviso del rol: quien entró con rescate tiene que leer que registre el método nuevo antes de quitar el perdido. Es de una sola vez, como `avisoSinFactorFuerte()`; en el `hydrate()` siguiente queda el aviso del rol (o `null` si cumple).
   - `hydrate()` (`:223`): reemplazar `$this->aviso = null;` por
     `$this->aviso = ($cuenta = $this->usuario()) instanceof Authenticatable ? MinimoPorRol::aviso($cuenta) : null;`

     El aviso del rol se mantiene mientras falte el método, aunque la persona toque algo. El de `avisoSinFactorFuerte` sigue siendo de una sola vez (lo saca `pull` en `mount()`). Una acción que pone su propio aviso, como «Aplicación autenticadora registrada.», lo reemplaza en esa respuesta, igual que hoy.
   - Se pinta en la región `role="status"` que ya existe (vista `:39`).
6. `CHANGELOG.md` y `README.md`: ver la sección `## CHANGELOG`. En el README, agregar una subsección «Mínimo por rol» junto a la política (`README.md:15` y `:352`) con:
   - las dos claves;
   - la variable `MFA_MINIMO_POR_ROL_GRACIA_HASTA` y los tres formatos de fecha (`AAAA-MM-DD`, `AAAA-MM-DD HH:MM`, `AAAA-MM-DD HH:MM:SS`, en la zona de la app);
   - que en gracia se entra con los otros métodos **solo para inscribir el del rol**: el panel queda cerrado hasta registrarlo desde el día en que se configura el mapa;
   - que un id mal escrito, un método de último recurso, un canal apagado por configuración o un método fuera de `metodos_permitidos` deja fuera a esas cuentas al terminar la gracia, y que `/mfa/ajustes` lo avisa en texto;
   - que la gracia termina al empezar la fecha indicada (con `2027-01-15`, el último día completo es el 14-01-2027);
  - qué hacer si un administrador perdió su passkey: primero los códigos de recuperación; si no le quedan, `php artisan panel:codigo-de-rescate`. Con ese código entra y va a `/mfa/metodos`: **registra la passkey nueva y después quita la que perdió** (al revés no se puede: quitar la única passkey deja la cuenta bajo el mínimo y `quitar()` lo rechaza);
  - que el rescate solo abre lo que cierra el mapa por rol. No sirve con un mínimo global mayor que el correo, con el correo fuera de `metodos_permitidos`, con una `PoliticaDeMfa` propia ni con un método del rol que no se puede registrar;
  - el costo por petición (igual que en el CHANGELOG);
  - el riesgo de la gracia, con el mismo texto del CHANGELOG: «Durante la gracia el correo sigue sirviendo; una passkey inscrita en ese periodo queda como el factor del rol. Revisa los eventos `mfa.metodo_registrado` de las cuentas del mapa al cerrar la gracia.»

### Test de aceptación: `tests/Feature/ExigenciaDelMinimoPorRolTest.php`
```php
<?php

declare(strict_types=1);

use Filament\Auth\MultiFactor\App\AppAuthentication;
use Illuminate\Http\Request;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Route;
use Illuminate\Testing\TestResponse;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Http\Middleware\ExigirSegundoFactor;
use Muni\Mfa\Livewire\MetodosDeVerificacion;
use Muni\Mfa\Livewire\VerificarMfa;
use Muni\Mfa\Notifications\CodigoDeAcceso;
use Muni\Mfa\Support\CodigoPendiente;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Muni\Mfa\Support\MinimoPorRol;
use Muni\Mfa\Support\SelectorDeMetodos;
use Muni\Mfa\Tests\Fixtures\PaginaConAccion;
use Muni\Mfa\Tests\Fixtures\Usuario;
use Muni\Mfa\Tests\Fixtures\UsuarioConRoles;
use Spatie\Activitylog\Models\Activity;
use Spatie\LaravelPasskeys\Models\Passkey as PasskeyModel;

use function Pest\Livewire\livewire;

/*
| La exigencia del mínimo por rol vive en `ExigirSegundoFactor` y se calcula
| en cada petición: no hay marca que falsificar ni sesión vieja que se salve.
| Fuera de gracia, la única entrada de quien no cumple es el código de
| rescate, que tiene que funcionar aunque el correo no alcance el mínimo.
*/
beforeEach(function (): void {
    config()->set('muni-mfa.enabled', true);
    config()->set('muni-mfa.show_code', false);
    config()->set('muni-mfa.step_up.enabled', false);
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', null);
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
    expect($respuesta->getStatusCode())->toBe(302);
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
    expect(Activity::query()->where('event', 'mfa.minimo_por_rol_no_cumplido')->count())->toBe(0);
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

it('fuera de gracia y sin rescate, la pantalla lo dice en texto y no manda un correo que no serviría', function (): void {
    $admin = cuentaParaLaExigencia();
    $this->actingAs($admin);

    livewire(VerificarMfa::class)
        ->assertSet('avisoSinMetodo', VerificarMfa::AVISO_SIN_METODO)
        ->assertSee(VerificarMfa::AVISO_SIN_METODO)
        ->assertSeeHtml('role="alert"')
        ->assertDontSee('te enviamos')
        ->assertDontSee('Vence en')
        ->assertDontSee('Enviar otro código')
        ->call('reenviar')
        ->assertSet('avisoDeReenvio', VerificarMfa::AVISO_SIN_METODO);

    Notification::assertNotSentTo($admin, CodigoDeAcceso::class);
    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
})->group('seguridad');

// Regresión: este caso ya pasa con el código de hoy (el catch rechaza). Se
// queda para que la rama nueva del rescate no lo rompa.
it('regresión: fuera de gracia, un código de correo normal sigue sin servir', function (): void {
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

it('si el método exigido no se puede registrar, no se promete el rescate: se avisa del error de configuración', function (array $mapa, array $configuracion, string $nombre): void {
    config()->set('muni-mfa.minimo_por_rol', $mapa);
    foreach ($configuracion as $clave => $valor) {
        config()->set($clave, $valor);
    }
    $admin = cuentaParaLaExigencia(passkey: true);
    $codigo = rescateParaLaExigencia($admin);
    entrarTrasElRescateDeLaExigencia($admin);

    expect(MinimoPorRol::admiteRescatePorCorreo($admin))->toBeFalse();

    // El aviso de la pantalla depende de si al selector le queda algo que
    // ofrecer (con `recuperacion` calcula la fuerza por cuenta y ofrece la
    // passkey). Lo que importa es que el rescate no entra.
    livewire(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();

    MarcaDeVerificacion::marcar('email');
    livewire(MetodosDeVerificacion::class)->assertSet(
        'aviso',
        'Tu rol exige '.$nombre.', pero en este sistema no se puede registrar: es un error de configuración. Avisa a quien administra el sistema.'
    );
})->with([
    'id desconocido' => [['super_admin' => 'pasky'], [], 'el método «pasky»'],
    'método de último recurso' => [['super_admin' => 'recuperacion'], [], 'el método «recuperacion»'],
    'canal apagado por configuración' => [['super_admin' => 'passkey'], ['muni-mfa.canales.passkey.enabled' => false], 'una passkey (llave de acceso)'],
])->group('seguridad');

it('con el canal del rol apagado, la pantalla de verificación no promete el rescate', function (): void {
    config()->set('muni-mfa.canales.passkey.enabled', false);
    $admin = cuentaParaLaExigencia(passkey: true);
    $this->actingAs($admin);

    livewire(VerificarMfa::class)->assertSet('avisoSinMetodo', VerificarMfa::AVISO_SIN_METODO_DEL_SISTEMA);

    Notification::assertNotSentTo($admin, CodigoDeAcceso::class);
});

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
        ->assertSet('avisoSinMetodo', null)
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors()
        ->assertRedirect(route('mfa.metodos'));

    Notification::assertNothingSent();
    expect(session()->get(MarcaDeVerificacion::CLAVE))->toBe((string) $admin->id)
        ->and(Activity::query()->where('event', 'mfa.verificado')->sole()->properties->get('via'))->toBe('rescate');

    // El orden que se le indica: registrar la nueva y después quitar la perdida.
    expect(app(SelectorDeMetodos::class)->seguiriaCumpliendoSin($admin, 'passkey'))->toBeFalse()
        ->and(app(SelectorDeMetodos::class)->seguiriaCumpliendoSin($admin, 'passkey', true))->toBeTrue();

    // La página de métodos dice qué hacer, una sola vez.
    livewire(MetodosDeVerificacion::class)->assertSet('aviso', MinimoPorRol::AVISO_TRAS_RESCATE);
    livewire(MetodosDeVerificacion::class)->assertSet('aviso', null);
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

it('fuera de gracia, el código de rescate entra y la sesión queda obligada a inscribir la passkey', function (): void {
    $admin = cuentaParaLaExigencia();
    $codigo = rescateParaLaExigencia($admin);
    entrarTrasElRescateDeLaExigencia($admin);

    livewire(VerificarMfa::class)
        ->assertSet('metodo', 'email')
        ->assertSet('avisoSinMetodo', null)
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors();

    Notification::assertNothingSent();
    expect(session()->get(MarcaDeVerificacion::CLAVE))->toBe((string) $admin->id)
        ->and(Activity::query()->where('event', 'mfa.verificado')->sole()->properties->get('via'))->toBe('rescate');

    $this->get('/admin')->assertRedirect(route('mfa.metodos'));

    livewire(MetodosDeVerificacion::class)
        ->assertSet('aviso', 'Tu rol exige una passkey (llave de acceso) para entrar a este sistema. Agrega ese método aquí para seguir.')
        ->assertSeeHtml('role="status"');
})->group('seguridad');

it('en gracia, el administrador sin passkey entra con TOTP y la página de métodos le dice hasta cuándo', function (): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2027-01-15 00:00:00');
    $this->actingAs(cuentaParaLaExigencia());

    livewire(VerificarMfa::class)
        ->assertSet('metodo', 'totp')
        ->assertSet('avisoSinMetodo', null);

    MarcaDeVerificacion::marcar('totp');
    $this->get('/admin')->assertRedirect(route('mfa.metodos'));

    livewire(MetodosDeVerificacion::class)
        ->assertSet('aviso', 'Tu rol exige una passkey (llave de acceso) para entrar a este sistema. Agrega ese método aquí para seguir. Puedes entrar con tus otros métodos para hacerlo hasta el 14-01-2027 inclusive; después necesitarás un código de rescate.');
});

it('con hora en la gracia, el aviso dice el día y la hora en que termina', function (): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2027-01-15 08:30');
    $this->actingAs(cuentaParaLaExigencia());
    MarcaDeVerificacion::marcar('totp');

    livewire(MetodosDeVerificacion::class)
        ->assertSet('aviso', 'Tu rol exige una passkey (llave de acceso) para entrar a este sistema. Agrega ese método aquí para seguir. Puedes entrar con tus otros métodos para hacerlo hasta el 15-01-2027 a las 08:30; después necesitarás un código de rescate.');
});

it('dentro de una misma petición el mínimo del rol se calcula una sola vez', function (): void {
    $admin = cuentaParaLaExigencia();
    app()->instance('request', Request::create('/admin'));
    DB::enableQueryLog();

    MinimoPorRol::pendiente($admin);
    MinimoPorRol::pendiente($admin);
    MinimoPorRol::aviso($admin);

    $deLasPasskeys = array_filter(DB::getQueryLog(), fn (array $consulta): bool => str_contains($consulta['query'], 'passkeys'));
    DB::disableQueryLog();

    expect(count($deLasPasskeys))->toBe(1);
});

it('el aviso del rol sigue a la vista después de tocar algo en la página de métodos', function (): void {
    $this->actingAs(cuentaParaLaExigencia());
    MarcaDeVerificacion::marcar('totp');
    $texto = 'Tu rol exige una passkey (llave de acceso) para entrar a este sistema. Agrega ese método aquí para seguir.';

    livewire(MetodosDeVerificacion::class)
        ->assertSet('aviso', $texto)
        ->call('iniciarTotp')
        ->assertSet('aviso', $texto)
        ->call('cancelarTotp')
        ->assertSet('aviso', $texto);
});

// Regresión: hoy `elegir()` ya lo rechaza. Fija que la rama nueva no lo abra.
it('regresión: el código de rescate no sirve si el sistema no permite el correo', function (): void {
    config()->set('muni-mfa.metodos_permitidos', ['passkey', 'totp', 'recuperacion']);
    $admin = cuentaParaLaExigencia();
    $codigo = rescateParaLaExigencia($admin);
    entrarTrasElRescateDeLaExigencia($admin);

    livewire(VerificarMfa::class)
        ->assertSet('avisoSinMetodo', VerificarMfa::AVISO_SIN_METODO_DEL_SISTEMA)
        ->set('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse()
        ->and(Activity::query()->where('event', 'mfa.verificado')->count())->toBe(0);
})->group('seguridad');

it('quien cumple el mínimo de su rol no ve ningún aviso en la página de métodos', function (): void {
    $this->actingAs(cuentaParaLaExigencia(passkey: true));
    MarcaDeVerificacion::marcar('passkey');

    livewire(MetodosDeVerificacion::class)->assertSet('aviso', null);
    $this->get('/admin')->assertSuccessful();
});

it('el bloqueo fuera de gracia se audita una vez por sesión y sin datos de la credencial', function (): void {
    $this->actingAs(cuentaParaLaExigencia());
    MarcaDeVerificacion::marcar('totp');

    $this->get('/admin')->assertRedirect(route('mfa.metodos'));
    $this->get('/admin')->assertRedirect(route('mfa.metodos'));

    $registro = Activity::query()->where('event', 'mfa.minimo_por_rol_no_cumplido')->sole();

    expect($registro->properties->get('metodo'))->toBe('passkey')
        ->and($registro->properties->get('motivo'))->toBe('fuera_de_gracia')
        ->and(array_keys($registro->properties->toArray()))
        ->toEqualCanonicalizing(['metodo', 'motivo', 'ip_hash', 'dispositivo', 'cuando']);
})->group('seguridad');

it('en gracia la redirección a inscribir se audita con su motivo', function (): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2027-01-15');
    $this->actingAs(cuentaParaLaExigencia());
    MarcaDeVerificacion::marcar('totp');

    $this->get('/admin')->assertRedirect(route('mfa.metodos'));

    expect(Activity::query()->where('event', 'mfa.minimo_por_rol_no_cumplido')->sole()->properties->get('motivo'))
        ->toBe('en_gracia');
});

it('una sesión abierta en gracia que sigue viva al vencer la gracia registra también fuera_de_gracia', function (): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2027-01-15');
    $this->actingAs(cuentaParaLaExigencia());
    MarcaDeVerificacion::marcar('totp');

    $this->get('/admin')->assertRedirect(route('mfa.metodos'));
    $this->travelTo(Carbon::parse('2027-01-15 00:00:01'));
    $this->get('/admin')->assertRedirect(route('mfa.metodos'));
    $this->get('/admin')->assertRedirect(route('mfa.metodos'));

    expect(Activity::query()->where('event', 'mfa.minimo_por_rol_no_cumplido')->orderBy('id')->pluck('properties')->map(fn ($p) => $p['motivo'])->all())
        ->toBe(['en_gracia', 'fuera_de_gracia']);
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
        ->assertSet('avisoSinMetodo', VerificarMfa::AVISO_SIN_METODO_DEL_SISTEMA)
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
    // (`CodigoPendiente.php:157-158`): es el único camino real para que la
    // columna tenga un código normal mientras había un rescate.
    $normal = CodigoPendiente::generar($admin->refresh());
    entrarTrasElRescateDeLaExigencia($admin);

    expect(CodigoPendiente::esDeRescate($admin))->toBeFalse();

    livewire(VerificarMfa::class)
        ->assertSet('avisoSinMetodo', VerificarMfa::AVISO_SIN_METODO)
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

it('sin minimo_por_rol el administrador sin passkey entra como siempre', function (): void {
    config()->set('muni-mfa.minimo_por_rol', []);
    $this->actingAs(cuentaParaLaExigencia());
    MarcaDeVerificacion::marcar('totp');

    $this->get('/admin')->assertSuccessful();
});
```

### Test de documentación: agregar al final de `tests/Feature/DocumentacionTest.php`
```php
it('el CHANGELOG de 1.27.0 y el README documentan el mínimo por rol', function (): void {
    $changelog = (string) file_get_contents(__DIR__.'/../../CHANGELOG.md');

    $sinPublicar = (int) strpos($changelog, '## [Sin publicar]');
    $nueva = strpos($changelog, '## [1.27.0] - 2026-12-06');
    $anterior = strpos($changelog, '## [1.26.3] - 2026-11-24');

    expect($nueva)->not->toBeFalse()
        ->and($anterior)->not->toBeFalse()
        ->and($nueva)->toBeGreaterThan($sinPublicar)
        ->and($nueva)->toBeLessThan($anterior)
        ->and(trim(substr($changelog, $sinPublicar + strlen('## [Sin publicar]'), (int) $nueva - $sinPublicar - strlen('## [Sin publicar]'))))->toBe('');

    $seccion = substr($changelog, (int) $nueva, (int) $anterior - (int) $nueva);

    expect($seccion)
        ->toContain('### Agregado')
        ->toContain('### Seguridad')
        ->toContain('### Actualizar')
        ->toContain('minimo_por_rol')
        ->toContain('MFA_MINIMO_POR_ROL_GRACIA_HASTA')
        ->toContain('mfa.minimo_por_rol_no_cumplido')
        ->toContain('panel:codigo-de-rescate')
        ->toContain('mfa.metodo_registrado')
        ->and(preg_match('/MFA_[A-Z_]+\s*=\s*\S/', $seccion))->toBe(0);

    $readme = (string) file_get_contents(__DIR__.'/../../README.md');

    expect($readme)
        ->toContain('Mínimo por rol')
        ->toContain('minimo_por_rol')
        ->toContain('MFA_MINIMO_POR_ROL_GRACIA_HASTA')
        ->toContain('AAAA-MM-DD HH:MM')
        ->toContain('panel:codigo-de-rescate');
});
```

### Verificación de la tarea 3
- Rojo: `bash $S/verificar.sh mfa-minimo-por-rol 3 --rojo 'XDEBUG_MODE=off vendor/bin/pest tests/Feature/ExigenciaDelMinimoPorRolTest.php'`
- Verde: `bash $S/verificar.sh mfa-minimo-por-rol 3 'XDEBUG_MODE=off vendor/bin/pest tests/Feature/ExigenciaDelMinimoPorRolTest.php tests/Feature/MfaCodigoDeRescateTest.php tests/Feature/RescateDelPanelTest.php tests/Feature/MfaSeleccionTest.php tests/Feature/MfaDesafioPorMetodoTest.php tests/Feature/MfaQuitarRespetaLaPoliticaTest.php tests/Feature/MfaCodigoDeRecuperacionEnDesafioTest.php tests/Feature/StepUpNoCuentaLaRecuperacionTest.php tests/Feature/MfaPasskeyDuenoTest.php tests/Feature/MfaVistasAccesiblesTest.php tests/Feature/TelegramEnabledTest.php tests/Feature/MfaLivewireDePuntaAPuntaTest.php tests/Feature/AjustesPidenElFactorQueFaltaTest.php tests/Feature/AjustesExigenFactorFuerteTest.php tests/Feature/MfaAjustesPanelTest.php tests/Feature/DocumentacionTest.php'`

Commit: `git -c core.fsmonitor=false commit --only -- src/Support/MinimoPorRol.php src/Http/Middleware/ExigirSegundoFactor.php src/Livewire/VerificarMfa.php resources/views/verificar-mfa.blade.php src/Livewire/MetodosDeVerificacion.php tests/Feature/ExigenciaDelMinimoPorRolTest.php tests/Feature/DocumentacionTest.php CHANGELOG.md README.md`

## Verificación final
- `bash $S/verificar.sh mfa-minimo-por-rol final 'XDEBUG_MODE=off make check'` (pint `--test`, PHPStan nivel 8 sin baseline sobre `src/`, Pest completo).
- `bash $S/verificar.sh mfa-minimo-por-rol final 'red-team-fuzzer .'`
- `bash $S/verificar.sh mfa-minimo-por-rol final 'universal-pattern-detector --with-semgrep .'`
- Revisión a mano de los tests existentes que tocan `mount()`, `reenviar()` o `verificar()` con una política restrictiva. Se buscó `metodos_permitidos` sin `email`, o `metodo_minimo` inalcanzable, junto a `livewire(VerificarMfa…)`. **Es una lectura, no una medición:** la suite base no se pudo correr (ver Paso 0). Al leer no se vio ningún choque:
  - `MfaSeleccionTest.php:14` y `MfaDesafioPorMetodoTest.php:19` y `:92-98`: la cuenta tiene TOTP, así que `primero()` no es nulo. Además `:98` ya espera que **no** se mande correo.
  - `MfaCodigoDeRescateTest.php` y `RescateDelPanelTest.php`: usan la política de fábrica sin mínimo y el correo permitido. `elegir('email')` no falla, así que la rama nueva no se toca. `reenviar()` sigue devolviendo el aviso de rescate antes del bloque nuevo (`:365` y `:387`).
  - `StepUpNoCuentaLaRecuperacionTest.php:18`: sin `email`, pero no monta `VerificarMfa`.
  - `MfaPasskeyDuenoTest.php:148-185`: solo `['email']`, y la cuenta tiene el correo, así que `primero()` es el correo.
  - `MfaCodigoDeRecuperacionEnDesafioTest.php:46`: solo el selector.
  - `MfaVistasAccesiblesTest.php:96`: cuenta con correo, `metodo = 'email'`, sin cambio. `:313` es `MetodosDeVerificacion`.
  - `TelegramEnabledTest.php:489-493`: `reenviar()` con `metodo = 'telegram'`, que no llega al bloque del correo.
  - `MfaQuitarRespetaLaPoliticaTest.php:105-125`: solo `seguiriaCumpliendoSin`, con la política de fábrica y sin mapa. Mismo resultado.
- Todos esos archivos van en el comando verde de la Tarea 3. Si alguno igual falla, el constructor no lo edita: para y lo reporta como conflicto de plan.

## CHANGELOG
La 1.27.0 está libre (la última es 1.26.3, con tag `v1.26.3`). `tests/Feature/DocumentacionTest.php:351-359` exige que `## [Sin publicar]` quede **vacío** y que la versión más nueva vaya justo debajo. Por eso `## [Sin publicar]` se deja vacío y debajo se agrega `## [1.27.0] - 2026-12-06`, igual que las 1.26.x (`DocumentacionTest.php:412-454`). No se escribe ninguna línea «Se publicará como…». Secciones:
- `### Agregado`
  - `muni-mfa.minimo_por_rol` (mapa rol → método, según `hasRole()`) y `MFA_MINIMO_POR_ROL_GRACIA_HASTA` (`AAAA-MM-DD`, `AAAA-MM-DD HH:MM` o `AAAA-MM-DD HH:MM:SS`, en la zona de la app; una fecha inválida o inexistente no da gracia).
  - En gracia, la cuenta sin el método del rol entra con sus otros métodos **solo para inscribirlo**: va a `/mfa/metodos` con un aviso en texto que dice el último día completo de gracia (con `2027-01-15`, «hasta el 14-01-2027 inclusive»), y el panel queda cerrado hasta registrarlo.
  - Fuera de gracia, `/verificar-mfa` lo dice en texto en vez de mostrar una lista vacía. La salida es `php artisan panel:codigo-de-rescate`.
  - `/mfa/ajustes` avisa en texto cuando un método que exige el mapa está apagado por configuración, no existe o no está permitido.
- `### Seguridad`
  - `ExigirSegundoFactor` revisa el mínimo del rol en cada petición, también en las sesiones abiertas antes de configurarlo. Las rutas de inscripción quedan libres por nombre. Costo, por petición de una cuenta del mapa: la comprobación del ajuste del canal exigido (`Schema::hasTable('mfa_settings')` y su caché) y una consulta a `passkeys`, calculadas una sola vez por petición. No consulta los canales de correo, Telegram ni WhatsApp. Para las cuentas que no están en el mapa solo se llama a `hasRole()`.
  - `/mfa/ajustes` no deja apagar los canales que el mapa exige, tampoco con mapas mixtos (correo a un rol, passkey a otro).
  - El código de rescate (`panel:codigo-de-rescate`) entra en una cuenta del mapa, cumpla o no su mínimo. Así tiene salida también quien perdió el dispositivo de su passkey y no tiene códigos de recuperación. Al entrar va a `/mfa/metodos` para reemplazar el factor.
  - El rescate sigue rechazado, como hoy, con un mínimo global mayor que el correo, con el correo fuera de `metodos_permitidos` o con una `PoliticaDeMfa` propia. También se rechaza cuando el método del rol no se puede registrar; en ese caso la pantalla avisa de un error de configuración en vez de prometer el rescate.
  - Un código de correo normal sigue sin servir.
  - `/verificar-mfa` ya no manda un correo que después no acepta.
  - Nuevo evento de auditoría `mfa.minimo_por_rol_no_cumplido`, una vez por sesión y motivo (`en_gracia` o `fuera_de_gracia`), sin datos de la credencial.
  - Durante la gracia el correo sigue sirviendo; una passkey inscrita en ese periodo queda como el factor del rol. Revisa los eventos `mfa.metodo_registrado` de las cuentas del mapa al cerrar la gracia.
- `### Actualizar`
  - Sin migraciones.
  - Sin configurar `minimo_por_rol` no cambia nada.
  - Para exigir passkeys a los administradores: `minimo_por_rol => ['super_admin' => 'passkey']` y `MFA_MINIMO_POR_ROL_GRACIA_HASTA` con al menos 14 días. Avisa antes a los administradores: **desde el día en que se configura, el panel les queda cerrado hasta que registren la passkey**. La gracia solo les deja entrar para registrarla. Quien tenga un equipo sin soporte de passkeys necesita otro antes de ese día.
  - Un id mal escrito, un método de último recurso (`recuperacion`), un canal apagado por configuración (`canales.<canal>.enabled` o su variable de entorno) o un método fuera de `metodos_permitidos` dejan fuera a esas cuentas cuando termina la gracia. `/mfa/ajustes` lo avisa en texto, pero no puede impedir un apagado hecho en la configuración.

El README documenta lo mismo (Tarea 3, punto 6).

## Fuera de alcance
- Activarlo en las islas: lo decide César por sistema, después del release.
- Push, PR, tag y publicación: los hace César.
- Cambiar las fuerzas de los métodos, los canales o el step-up.
- Que `/mfa/ajustes` exija también el mínimo del rol. Hoy la ruta lleva `mfa.verificado` y `ReforzarSesionParaAjustes`, no `mfa`. Un super_admin sin passkey pero con dos factores (uno fuerte) puede seguir entrando a los ajustes, aunque ya no puede apagar la passkey. **Riesgo señalado para que César decida** si va en otra versión.
- Que la sesión abierta con rescate en una cuenta que cumple el mínimo deba volver a probar el factor del rol antes del panel: exigiría una marca de sesión (decisión de César: sin marca). Hoy un rescate ya abre el panel a cualquier cuenta; este plan no lo amplía más allá del mapa.
- Opción (b) de la objeción 4: que la gracia deje usar el panel tras redirigir una vez por sesión. Choca con «sin marca de sesión». **Lo decide César**; este plan aplica la opción (a).
- Integrar el mapa en una `PoliticaDeMfa` propia: el selector solo lo aplica con la política de fábrica. El middleware y los ajustes lo aplican siempre.
- Que el selector trate un método de último recurso del mapa igual que `MinimoPorRol`: el selector calcula su fuerza por cuenta. La puerta del panel es `pendiente()` y lo cierra igual.
- Depender de `spatie/laravel-permission`.
- Exigir en gracia el factor más fuerte que la cuenta ya tiene (p. ej., TOTP) en vez del mínimo global. Hoy, en gracia, quien tenga la contraseña y el buzón de un administrador puede inscribir una passkey que después cumple el rol para siempre. No es una regresión (hoy el correo ya abre esa cuenta), pero el plan lo vuelve permanente. **Riesgo señalado; lo decide César.** El plan solo lo documenta (CHANGELOG y README).

## Objeciones descartadas
**Quinta ronda (6):** ninguna descartada. Lo verificado:
- `verificar-mfa.blade.php:59-88` y `:317-329`;
- `SelectorDeMetodos.php:114-140` (el tercer parámetro `$sigueRegistrado` existe);
- `MarcaDeVerificacion` sin vencimiento por tiempo, así que el test que viaja a `2027-01-15 00:00:01` es viable;
- los tres archivos que suma el comando verde de la Tarea 3 existen.

Un ajuste respecto de la crítica: el texto tras el rescate es genérico («Registra el método nuevo y después quita el que perdiste»), porque el mapa puede exigir TOTP y no solo passkey.

**Cuarta ronda (8):** ninguna descartada. Lo verificado contra el código:
- `MfaChannelRegistry.php:31,75`;
- `AjustesMfa.php:108`;
- `SelectorDeMetodos.php:247-251`;
- `DocumentacionTest.php:341-359`;
- `.gitignore` (`/vendor/` y `composer.lock` no se versionan).

Tres puntos se resolvieron de otra forma que la crítica, por decisión del coordinador:
- **Punto 2:** el rescate se admite para toda cuenta del mapa, cumpla o no su mínimo, en vez de documentar que hay que borrar la passkey a mano.
- **Punto 3:** quinta condición `registrable()` y aviso de error de configuración.
- **Punto 5:** el texto dice el último día completo («hasta el 14-01-2027 inclusive»), no la hora 00:00.

**Tercera ronda (6):** ninguna descartada entera. Verifiqué contra el código:
- `VerificarMfa.php:680-688`;
- `AjustesMfa.php:108`;
- `ExigirSegundoFactor.php:16-24`;
- `tests/Feature/MfaLivewireDePuntaAPuntaTest.php` (el patrón de la acción por el endpoint real);
- `tests/Fixtures/PaginaConAccion.php`.

Una parte de la objeción 5 sí se descarta, con evidencia. Sugería escribir con `forceFill` un código normal en la columna mientras sigue la marca de rescate. Ese estado no se alcanza por ningún camino del paquete: todo código que escribe el paquete pasa por `CodigoPendiente::escribir()`, que borra la marca de rescate (`CodigoPendiente.php:157-158`). Simularlo con `forceFill` probaría una base manipulada a mano, no la rama nueva. El test usa el camino real (`CodigoPendiente::generar()` después del rescate) y comprueba que la rama del rescate no lo acepta. Los tests que ya pasan con el código actual quedaron marcados como «regresión».

**Segunda ronda (11):** ninguna descartada. Lo verificado:
- `DocumentacionTest.php:351-359` y `:412-454`;
- `MetodosDeVerificacion.php:223` y `:996`;
- `SelectorDeMetodos.php:219-221` y `:249-251`;
- `MfaChannelRegistry.php:55-69`;
- `Passkey.php:62`;
- `ExigirSegundoFactor.php:106`.

**Primera ronda (12):** ninguna descartada. Dos se resolvieron distinto de lo que sugería la crítica:
- **Objeción 2:** protección por canal en vez de tocar `cumpleElMinimo()`.
- **Objeción 3:** sin marca de sesión, por decisión de César.

## Reglas para el constructor
- Sin Docker, sin red y sin `CARGA_MAX_TRABAJOS`. No leer `.env`.
- Prerrequisito: el worktree necesita `vendor/` y los repos hermanos `../laravel-muni-ui` y `../laravel-muni-shared` (repositorios `path` de `composer.json`). Al 6-dic el worktree no tiene ninguno de los tres. Si siguen faltando, parar y reportarlo: no correr `composer install` (sin red) ni copiar `vendor/` de otro checkout.
- No editar `verificacion.txt` (solo lo anexa `verificar.sh`), ni este plan, ni la skill.
- Todo comando de PHP con `XDEBUG_MODE=off`.
- Solo tocar los archivos listados en cada tarea.
- Commit por tarea con `git -c core.fsmonitor=false commit --only -- <rutas de la tarea>`, mensaje en español con el porqué y sin ninguna atribución a IA. Sin push, sin tag, sin PR.
- No relajar, borrar ni saltar aserciones existentes. Si un test existente choca con el plan, parar y reportarlo.
- Los nombres de las funciones globales de los tests nuevos son los del plan. No reutilizar helpers definidos en otros `*Test.php`: Pest carga todos los archivos en el mismo proceso y un nombre repetido es un error fatal.

PLAN_LISTO
