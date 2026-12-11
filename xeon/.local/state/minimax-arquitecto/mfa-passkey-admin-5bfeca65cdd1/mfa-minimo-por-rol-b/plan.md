# Plan B: laravel-muni-mfa, mínimo de MFA por rol: gracia, avisos, auditoría y documentación

## Datos de cliente: no

## Zona sensible: sí (autenticación y segundo factor)

## Objetivo
El plan A (`mfa-minimo-por-rol-a`, versión 1.27.0) trae el núcleo: el mapa `minimo_por_rol`, la política, la protección de los ajustes, la exigencia en cada petición y el rescate. **A no trae gracia**: configurado el mapa, quien no cumple solo entra con un código de rescate, y las pantallas no dicen por qué.

Este plan B (versión 1.28.0) completa la transición:
1. **Gracia** (`MFA_MINIMO_POR_ROL_GRACIA_HASTA`). Hasta esa fecha, la cuenta del rol sin el método entra **solo para inscribirlo**: el panel sigue cerrado hasta registrarlo.
   - **Decisión de César (6-dic):** en gracia se exige el factor más fuerte que la cuenta ya tiene. Si tiene TOTP, se exige TOTP; no basta el correo. Rige para entrar (Tarea 1) y para inscribir desde una sesión ya abierta (Tarea 2). La comprobación al inscribir rige también fuera de gracia (ronda 8, objeción 1; decisión pendiente de César, se aplica la opción más segura). El código de rescate sigue siendo la salida.
2. **Avisos en texto:**
   - `/mfa/metodos` dice qué método exige el rol, hasta cuándo dura la gracia o qué hacer tras un rescate.
   - `/verificar-mfa` dice que no hay método en vez de mandar un correo que no acepta.
   - `/mfa/ajustes` avisa cuando el método del mapa está apagado, no existe o no está permitido.
3. **Auditoría** `mfa.minimo_por_rol_no_cumplido`, una vez por sesión y motivo.
4. **Documentación** completa, incluido el aviso a quien publicó las vistas.

Es zona sensible (autenticación). La construye el constructor del flujo y la revisa otra casa (revisión en zona sensible). El push, el PR y el tag los hace César.

## Dependencia
**B se sella y se construye en un worktree nuevo, creado desde `develop` después de mergear A.** No se sella ni se construye en `/home/cesar/ai-worktrees/mfa-passkey-admin`: ese worktree está en `4bc09b0`, sin A, sin `vendor/` y sin `composer.lock`.

Cómo crearlo (lo hace quien coordina, no el constructor):
```bash
git -C /home/cesar/Dev/muni/laravel-muni-mfa fetch origin
git -C /home/cesar/Dev/muni/laravel-muni-mfa worktree add /home/cesar/ai-worktrees/mfa-minimo-por-rol-b -b feature/claude-mfa-minimo-por-rol-b origin/develop
mkdir -p /home/cesar/ai-worktrees/mfa-minimo-por-rol-b/.superpowers/minimax/mfa-minimo-por-rol-b
cp /home/cesar/ai-worktrees/mfa-passkey-admin/.superpowers/minimax/mfa-minimo-por-rol-b/plan.md /home/cesar/ai-worktrees/mfa-minimo-por-rol-b/.superpowers/minimax/mfa-minimo-por-rol-b/
```
Después, `vendor/` y los repos hermanos `../laravel-muni-ui` y `../laravel-muni-shared` (por ruta, junto al worktree nuevo). Si `src/Support/MinimoPorRol.php` no existe o no tiene `admiteRescatePorCorreo`, el Paso 0 para.

## Diagnóstico (archivo:línea; los archivos que A no toca citan la base `4bc09b0`, los que A toca citan sus métodos)
1. Después de A, `PoliticaMfa::metodoMinimo()` devuelve el más fuerte entre el global y `MinimoPorRol::para()`, sin gracia. No hay `minimo_por_rol_gracia_hasta` en `config/muni-mfa.php`.
2. `MinimoPorRol` (A) tiene `mapa`, `fuerzaDe`, `para`, `cumple`, `pendiente` (memo en `request()->attributes`, clave `MEMO_PENDIENTE`), `registrable` y `admiteRescatePorCorreo`.
3. `ExigirSegundoFactor` (A) redirige a `mfa.metodos` con este bloque, sin auditar:
   ```php
   if ($usuario !== null
       && ! $request->routeIs(...self::RUTAS_DE_INSCRIPCION)
       && MinimoPorRol::pendiente($usuario) !== null) {
       return redirect()->route('mfa.metodos');
   }
   ```
4. `VerificarMfa` (A):
   - `mount()` tiene `$primero = …->primero($usuario);` y `$this->metodo = $this->rescateAdmitido($usuario) ? 'email' : ($primero?->id() ?? 'email');`. Sin método y sin rescate cae a `'email'`, y `prepararCorreo()` manda un código que `verificar()` rechaza. Esto ya pasa hoy con un mínimo global inalcanzable.
   - En `verificar()`, la rama del correo al acertar tiene el bloque `if ($deRescate && MinimoPorRol::para($usuario) !== null) { $this->redirect(route('mfa.metodos'), navigate: false); return; }`.
   - `reenviar()` (`:625-631` en la base): respeta el rescate, pero no comprueba si el correo está permitido.
5. `resources/views/verificar-mfa.blade.php`:
   - `:11-13`: bloque de `$avisoDelSistema`.
   - `:59-88`: el `@else` de la bajada del correo (región `role="status"`, «Escribe el código de seis dígitos que te enviamos… Vence en…»).
   - `:177-312`: el `@else` del formulario `<form wire:submit="verificar">` («Verificar e ingresar»).
   - `:317-329`: el botón «Enviar otro código».
   - `:338-347`: la ayuda «¿No te llega el correo? … pide un código de rescate…».
5b. Para la decisión de César:
   - `src/Support/MarcaDeVerificacion.php:20-22`: `CLAVE` y `CLAVE_METODO`; `:54-70`: `metodo()` devuelve el id del método que verificó la sesión, o `null` (marcas de antes de 1.26.0).
   - `routes/web.php:67-82`: `mfa.metodos`, `mfa.passkey.register.options` y `mfa.passkey.register` solo llevan `mfa.verificado`. Una sesión verificada con el correo los alcanza.
   - `src/Http/Controllers/PasskeyMfaController.php:40-50` (`opcionesDeRegistro`) y `:52-…` (`registrar`).
   - `src/Livewire/VerificarMfa.php:873`: `session()->regenerate()` antes de marcar la sesión al acertar el correo. `:876`: `MarcaDeVerificacion::marcar('email')`, también tras un rescate.
   - `src/Support/SelectorDeMetodos.php:51` y `:117`: la política se consulta en cada `disponibles()` y `seguiriaCumpliendoSin()`.
6. `src/Livewire/MetodosDeVerificacion.php`:
   - `:186`: `mount()` asigna `$this->aviso = RefuerzoDeSesion::avisoSinFactorFuerte();`.
   - `:223`: `hydrate()` hace `$this->aviso = null;`.
   - `:996`: `usuario()` devuelve `?Model`.
   - `:11`: `Authenticatable` ya está importado.
   - La vista `metodos-de-verificacion.blade.php:39` pinta `$aviso` en `role="status"`.
7. `src/Support/AjustesMfa.php:108`: `habilitado()` lee `mfa_settings` o su caché. `resources/views/ajustes-mfa.blade.php:25`: `<form id="mfa-ajustes-form"`.
8. `src/Support/Auditoria.php:48-54`: solo deja pasar `metodo`, `motivo`, `via`, `ip_hash`, `dispositivo`, `cuando`, `clave`, `valor_anterior` y `valor_nuevo`.
9. `src/MuniMfaServiceProvider.php:391-393` publica las vistas con la etiqueta `muni-mfa-views`. Un sistema que las publicó no verá los avisos nuevos hasta volver a publicarlas.
10. `Illuminate\Session\Store`: el flash pasa de `new` a `old` al guardar la sesión. El arnés de Livewire en tests no pasa necesariamente por `StartSession`, así que un flash puede seguir vivo en el `mount()` siguiente del mismo test. Por eso el flash del rescate solo se escribe cuando su texto es verdad (objeción 1 de la ronda 6).

## Patrones de diseño (Refactoring Guru)
- **Strategy** (ya existe: `PoliticaDeMfa`). `PoliticaMfa` suma la gracia. No se crea otra estrategia.
- **Chain of Responsibility** (ya existe: la pila de middleware). El eslabón de A suma la auditoría. No se crea otro middleware.
- **La regla en un solo lugar:** `MinimoPorRol`, con métodos estáticos que no son puros (leen configuración, contenedor, petición y sesión).
  - Métodos de A: `mapa`, `fuerzaDe`, `para`, `cumple`, `pendiente`, `registrable`, `admiteRescatePorCorreo`.
  - Métodos que agrega B: `finDeLaGracia`, `enGracia`, `factorMasFuerte`, `faltaFactorParaInscribir`, `aviso`, `avisoTrasRescate`, `auditarUnaVez`.
- **Sin recursión:** `MinimoPorRol` no invoca métodos de `PoliticaDeMfa` ni de `SelectorDeMetodos`. Solo puede comprobar con `instanceof` qué política está enlazada. Las fuerzas las lee del registro de canales.

## Paso 0. Base (antes de la Tarea 1)
- Comprobar que existen `vendor/` y los repos hermanos `../laravel-muni-ui` y `../laravel-muni-shared`. Si falta alguno, **parar y reportarlo**: no correr `composer install` ni copiar `vendor/` de otro checkout.
- Comprobar que A está en la base: `bash $S/verificar.sh mfa-minimo-por-rol-b 0 'grep -q "function admiteRescatePorCorreo" src/Support/MinimoPorRol.php && grep -q "1.27.0" CHANGELOG.md'`. Si falla, **parar y reportarlo**: B depende del merge de A.
- Correr la suite base: `bash $S/verificar.sh mfa-minimo-por-rol-b 0 'XDEBUG_MODE=off vendor/bin/pest --colors=never'`. Si falla, **parar y reportarlo**.

## Tarea 1. La gracia, con el factor más fuerte de la cuenta

### Archivos
- `config/muni-mfa.php` (modificar)
- `src/Support/MinimoPorRol.php` (modificar)
- `src/Support/PoliticaMfa.php` (modificar)
- `tests/Feature/GraciaDelMinimoPorRolTest.php` (nuevo)

### Implementación
1. En `config/muni-mfa.php`, justo después de `'minimo_por_rol' => [],` (que agregó A), agregar un comentario y la clave `'minimo_por_rol_gracia_hasta' => env('MFA_MINIMO_POR_ROL_GRACIA_HASTA'),`.
   - En el comentario de `minimo_por_rol`, la frase de A «Mientras tanto solo entra con un código de rescate» pasa a decir «Terminada la gracia, solo entra con un código de rescate».
   - El comentario nuevo debe decir, literalmente:
     - Fecha `AAAA-MM-DD`, `AAAA-MM-DD HH:MM` o `AAAA-MM-DD HH:MM:SS`, en la zona horaria de la app. Una fecha sola vale desde las 00:00 de ese día.
     - Una fecha inválida, inexistente (`2026-02-30`) o con otro formato equivale a «sin gracia» (falla cerrado).
     - La gracia termina al **empezar** la fecha indicada: con `2027-01-15` el último día completo es el 14-01-2027. Con hora (`2027-01-15 08:30`) termina a esa hora.
     - En gracia, la cuenta que no tiene el método del rol entra **solo para inscribirlo**, y con el factor más fuerte que ya tiene (si tiene TOTP, TOTP; el correo no basta). El panel queda cerrado hasta registrarlo.
2. En `MinimoPorRol`, import nuevo `Carbon\CarbonImmutable` (`InvalidArgumentException` ya está). Métodos nuevos:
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

         // `createFromFormat` desborda (2026-02-30 → 02-03-2026, 24:00 → día
         // siguiente) sin lanzar. La garantía es volver a escribir la fecha:
         // solo vale si queda igual a lo configurado. No se usa
         // `getLastErrors()`, que Carbon puede haber limpiado al crear la
         // instancia.
         if (! $fecha instanceof CarbonImmutable || $fecha->format(ltrim($formato, '!')) !== $valor) {
             return null;
         }
     } catch (InvalidArgumentException) {
         return null;
     }

     return $fecha;
     ```
   - `public static function enGracia(): bool`: `$fin = self::finDeLaGracia(); return $fin !== null && now()->lt($fin);`.
   - `public static function factorMasFuerte(Authenticatable $usuario): ?string`. **Decisión de César (6-dic):** en gracia no basta el correo. Se exige el factor más fuerte que la cuenta ya tiene: si tiene TOTP, TOTP. Este método devuelve ese factor. Solo tiene sentido con el rol pendiente; si no, devuelve `null`.
     ```php
     public const MEMO_FACTOR = 'muni-mfa.minimo-por-rol.factor-mas-fuerte';

     public static function factorMasFuerte(Authenticatable $usuario): ?string
     {
         $pendiente = self::pendiente($usuario);

         if ($pendiente === null) {
             return null;
         }

         $peticion = request();
         $cuenta = (string) $usuario->getAuthIdentifier();
         $memo = $peticion->attributes->get(self::MEMO_FACTOR);

         if (is_array($memo) && ($memo['cuenta'] ?? null) === $cuenta) {
             return is_string($memo['valor'] ?? null) ? $memo['valor'] : null;
         }

         // Con el rol pendiente, ningún canal de fuerza >= la exigida pasa:
         // `cumple()` ya los revisó. Se saltan sin consultarlos (la passkey no
         // se vuelve a buscar en la base). Con un método imposible el techo es
         // PHP_INT_MAX y se miran todos.
         $techo = self::fuerzaDe($pendiente);
         $mejor = null;
         $fuerzaDelMejor = -1;

         foreach (app(MfaChannelRegistry::class)->registrados() as $canal) {
             $fuerza = $canal->fuerza();

             if ($canal instanceof MetodoMfaDeUltimoRecurso || $fuerza >= $techo || $fuerza <= $fuerzaDelMejor) {
                 continue;
             }

             if (! in_array($canal->clave(), PoliticaMfa::permitidosDelSistema(), true)
                 || ! $canal->habilitado()
                 || ! $canal->disponiblePara($usuario)) {
                 continue;
             }

             $mejor = $canal->clave();
             $fuerzaDelMejor = $fuerza;
         }

         $peticion->attributes->set(self::MEMO_FACTOR, ['cuenta' => $cuenta, 'valor' => $mejor]);

         return $mejor;
     }
     ```
3. En `PoliticaMfa::metodoMinimo()`, agregar entre `if ($delRol === null) { return $global; }` y `if ($global === null) { return $delRol; }`. Usa `pendiente()` y no `cumple()`: la misma semántica, pero reutiliza el memo de la petición. `SelectorDeMetodos` llama a la política en cada `disponibles()`, `seguiriaCumpliendoSin()`, `primero()` y `elegir()` (`SelectorDeMetodos.php:51` y `:117`).
   ```php
   // En gracia, quien todavía no tiene el método del rol entra para
   // inscribirlo, pero con el factor más fuerte que ya tiene (decisión de
   // César, 6-dic): con TOTP no basta el correo. La exigencia de inscribirlo
   // la impone ExigirSegundoFactor en cada petición.
   if (MinimoPorRol::enGracia() && MinimoPorRol::pendiente($usuario) !== null) {
       $tiene = MinimoPorRol::factorMasFuerte($usuario);

       if ($tiene === null) {
           return $global;
       }

       if ($global === null) {
           return $tiene;
       }

       return MinimoPorRol::fuerzaDe($tiene) > MinimoPorRol::fuerzaDe($global) ? $tiene : $global;
   }
   ```
   Sin recursión: `pendiente()` y `factorMasFuerte()` leen el registro de canales, nunca la política ni el selector.

### Test de aceptación: `tests/Feature/GraciaDelMinimoPorRolTest.php`
```php
<?php

declare(strict_types=1);

use Filament\Auth\MultiFactor\App\AppAuthentication;
use Illuminate\Http\Request;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Muni\Mfa\Contratos\PoliticaDeMfa;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Muni\Mfa\Support\MinimoPorRol;
use Muni\Mfa\Support\SelectorDeMetodos;
use Muni\Mfa\Tests\Fixtures\Usuario;
use Muni\Mfa\Tests\Fixtures\UsuarioConRoles;
use Spatie\LaravelPasskeys\Models\Passkey as PasskeyModel;

/*
| La gracia deja entrar a inscribir el método del rol con el factor más fuerte
| que la cuenta ya tiene (decisión de César, 6-dic): con TOTP no basta el
| correo. Una fecha inválida no da gracia.
*/
beforeEach(function (): void {
    config()->set('auth.providers.users.model', UsuarioConRoles::class);
    config()->set('muni-mfa.step_up.enabled', false);
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', null);
    UsuarioConRoles::olvidarRoles();
    $this->travelTo(Carbon::parse('2026-12-06 10:00:00'));
});

/** @param  array<int, string>  $roles */
function cuentaParaLaGracia(array $roles, bool $passkey = false, bool $totp = true): UsuarioConRoles
{
    $cuenta = UsuarioConRoles::query()->findOrFail(Usuario::factory()->create()->id);
    UsuarioConRoles::asignarRoles($cuenta, $roles);

    if ($totp) {
        $cuenta->saveAppAuthenticationSecret(AppAuthentication::make()->generateSecret());
    }

    if ($passkey) {
        $llave = new PasskeyModel;
        $llave->setRawAttributes([
            'authenticatable_id' => $cuenta->getKey(),
            'name' => 'Llave de la gracia',
            'credential_id' => 'cred-gracia-'.$cuenta->getKey(),
            'data' => '{}',
        ]);
        $llave->saveQuietly();
    }

    return $cuenta->refresh();
}

/** @return array<int, string> */
function idsDelSelectorEnGracia(Usuario $cuenta): array
{
    return array_map(fn ($metodo): string => $metodo->id(), app(SelectorDeMetodos::class)->disponibles($cuenta));
}

it('en gracia, el administrador sin passkey entra con su factor más fuerte (TOTP), no con el correo; el que ya la tiene no puede quitarla', function (): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2027-01-15 00:00:00');
    $sinPasskey = cuentaParaLaGracia(['super_admin']);
    $conPasskey = cuentaParaLaGracia(['super_admin'], passkey: true);
    $selector = app(SelectorDeMetodos::class);

    expect(MinimoPorRol::enGracia())->toBeTrue()
        ->and(MinimoPorRol::pendiente($sinPasskey))->toBe('passkey')
        ->and(MinimoPorRol::factorMasFuerte($sinPasskey))->toBe('totp')
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($sinPasskey))->toBe('totp')
        ->and(idsDelSelectorEnGracia($sinPasskey))->toBe(['totp'])
        // Tampoco puede soltar TOTP para bajar al correo durante la gracia.
        ->and($selector->seguiriaCumpliendoSin($sinPasskey, 'totp'))->toBeFalse()
        ->and(MinimoPorRol::factorMasFuerte($conPasskey))->toBeNull()
        ->and(MinimoPorRol::pendiente($conPasskey))->toBeNull()
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($conPasskey))->toBe('passkey')
        ->and(idsDelSelectorEnGracia($conPasskey))->toBe(['passkey'])
        ->and($selector->seguiriaCumpliendoSin($conPasskey, 'passkey'))->toBeFalse();
});

it('en gracia, quien solo tiene el correo entra con el correo: es su factor más fuerte', function (): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2027-01-15');
    $soloCorreo = cuentaParaLaGracia(['super_admin'], totp: false);

    expect(MinimoPorRol::factorMasFuerte($soloCorreo))->toBe('email')
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($soloCorreo))->toBe('email')
        ->and(idsDelSelectorEnGracia($soloCorreo))->toBe(['email']);
});

it('en gracia, un mínimo global más fuerte que el factor de la cuenta sigue mandando', function (): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2027-01-15');
    config()->set('muni-mfa.metodo_minimo', 'totp');
    $soloCorreo = cuentaParaLaGracia(['super_admin'], totp: false);

    expect(app(PoliticaDeMfa::class)->metodoMinimo($soloCorreo))->toBe('totp')
        ->and(idsDelSelectorEnGracia($soloCorreo))->toBe([]);
});

it('en gracia, la política reutiliza el cálculo de la petición y no vuelve a consultar la passkey', function (): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2027-01-15');
    $admin = cuentaParaLaGracia(['super_admin']);
    app()->instance('request', Request::create('/admin'));
    DB::enableQueryLog();

    app(PoliticaDeMfa::class)->metodoMinimo($admin);
    app(PoliticaDeMfa::class)->metodoMinimo($admin);
    MinimoPorRol::factorMasFuerte($admin);

    $deLasPasskeys = array_filter(DB::getQueryLog(), fn (array $consulta): bool => str_contains($consulta['query'], 'passkeys'));
    DB::disableQueryLog();

    expect(count($deLasPasskeys))->toBe(1);
});

it('vencida la gracia, el administrador sin passkey no tiene métodos', function (): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2026-12-01');
    $admin = cuentaParaLaGracia(['super_admin']);

    expect(MinimoPorRol::enGracia())->toBeFalse()
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($admin))->toBe('passkey')
        ->and(idsDelSelectorEnGracia($admin))->toBe([]);
});

it('una fecha de gracia inválida no da gracia: falla cerrado', function (mixed $fecha): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', $fecha);
    $admin = cuentaParaLaGracia(['super_admin']);

    expect(MinimoPorRol::finDeLaGracia())->toBeNull()
        ->and(MinimoPorRol::enGracia())->toBeFalse()
        ->and(idsDelSelectorEnGracia($admin))->toBe([]);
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

it('en gracia, la sesión verificada con TOTP sigue sin recibir el panel', function (): void {
    config()->set('muni-mfa.enabled', true);
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2027-01-15');
    $this->actingAs(cuentaParaLaGracia(['super_admin']));
    MarcaDeVerificacion::marcar('totp');

    $this->get('/admin')->assertRedirect(route('mfa.metodos'));
})->group('seguridad');
```

### Verificación de la tarea 1
- Rojo: `bash $S/verificar.sh mfa-minimo-por-rol-b 1 --rojo 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/GraciaDelMinimoPorRolTest.php'`
- Verde: `bash $S/verificar.sh mfa-minimo-por-rol-b 1 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/GraciaDelMinimoPorRolTest.php tests/Feature/MinimoPorRolTest.php tests/Feature/ExigenciaDelMinimoPorRolTest.php tests/Feature/MfaSeleccionTest.php tests/Feature/MfaQuitarRespetaLaPoliticaTest.php tests/Feature/MfaDesafioPorMetodoTest.php tests/Feature/AjustesRespetanElMinimoTest.php tests/Unit/AjustesMfaTest.php'`

Commit: `git -c core.fsmonitor=false commit --only -- config/muni-mfa.php src/Support/MinimoPorRol.php src/Support/PoliticaMfa.php tests/Feature/GraciaDelMinimoPorRolTest.php`

## Tarea 2. Inscribir el método del rol exige el factor más fuerte que la cuenta ya tiene (decisión de César, también fuera de gracia)

**Decisión de César (6-dic):** durante la gracia, para inscribir el método del rol se exige el factor más fuerte que la cuenta ya tiene. Si tiene TOTP, se exige TOTP; no basta el correo. La Tarea 1 lo aplica al ingreso: la política sube el mínimo de la cuenta pendiente a `factorMasFuerte()`. Esta tarea cubre las sesiones que **ya** están verificadas con un factor más débil, por ejemplo con el correo antes de configurar el mapa. Esas sesiones podrían llegar a `/mfa/metodos` y registrar una passkey, porque las rutas de inscripción solo llevan `mfa.verificado` (`routes/web.php:67-82`).

**La comprobación rige también fuera de gracia** (crítica ronda 8, objeción 1; **Decisión pendiente de César**, se aplica la opción más segura). Si solo rigiera en gracia, la misma sesión del correo que en gracia recibe 403 podría inscribir la passkey en cuanto la gracia vence, o cuando el mapa se configura sin gracia: la regla sería más laxa justo cuando debería ser más estricta. Fuera de gracia, esa sesión pierde la marca y vuelve a `/verificar-mfa`, donde la política (sin gracia) solo deja entrar con el código de rescate, igual que a quien inicia sesión de cero. Una sesión verificada con TOTP o con passkey sigue inscribiendo como en A (los tests de A usan `marcar('totp')`, `ExigenciaDelMinimoPorRolTest`, plan A líneas 783-880). Opción descartada, por si César la prefiere: acotarla a la gracia, como estaba, y documentar que fuera de gracia una sesión del correo abierta antes de configurar el mapa puede inscribir.

Una sola salida queda exenta: la sesión que acaba de entrar con un código de rescate. El rescate lo emite un operador, cambia la contraseña y cierra las sesiones (plan A). Si se le exigiera TOTP, la cuenta que perdió TOTP no tendría salida. Para reconocerla, el servidor escribe una marca en la sesión **después** de aceptar el rescate (`session()->regenerate()` ya corrió, `VerificarMfa.php:873`). No es una marca para exigir el mínimo, que sigue calculándose en cada petición sin marca de sesión. Solo exime de esta comprobación.

### Archivos
- `src/Support/MinimoPorRol.php` (modificar)
- `src/Livewire/MetodosDeVerificacion.php` (modificar)
- `src/Http/Controllers/PasskeyMfaController.php` (modificar)
- `src/Livewire/VerificarMfa.php` (modificar)
- `tests/Feature/InscripcionEnGraciaTest.php` (nuevo)

### Implementación
1. En `MinimoPorRol`:
   - Constantes:
     - `public const CLAVE_ENTRO_CON_RESCATE = 'muni-mfa.minimo-por-rol.entro-con-rescate';`
     - `public const AVISO_FACTOR_PARA_INSCRIBIR = 'Para registrar el método que exige tu rol, esta sesión tiene que volver a verificarse con el método más fuerte que ya tienes; el correo o un código de recuperación no bastan. Si ya no lo tienes, pide un código de rescate a quien administra el sistema.';`
       (Sin «Durante la gracia»: la regla rige también fuera de ella, objeción 1 de la ronda 8.)
   - Método nuevo (`MarcaDeVerificacion` está en el mismo namespace). **Sin** un corte por `enGracia()`: con la cuenta que cumple o que no está en el mapa, `factorMasFuerte()` ya devuelve `null` (`pendiente()` es `null`).
     ```php
     /**
      * El factor que le falta a ESTA sesión para inscribir el método del rol,
      * haya gracia o no: el más fuerte que la cuenta ya tiene, si la sesión se
      * verificó con uno más débil. Null si no falta nada (la cuenta cumple su
      * mínimo o no está en el mapa). Una marca sin método (sesiones de antes
      * de 1.26.0), un método de último recurso o uno desconocido cuentan como
      * fuerza 0. La sesión que acaba de entrar con un código de rescate queda
      * exenta: es la salida de quien perdió su factor.
      */
     public static function faltaFactorParaInscribir(Authenticatable $usuario): ?string
     {
         $exigido = self::factorMasFuerte($usuario);

         if ($exigido === null) {
             return null;
         }

         if (session()->get(self::CLAVE_ENTRO_CON_RESCATE) === (string) $usuario->getAuthIdentifier()) {
             return null;
         }

         $verificado = MarcaDeVerificacion::metodo();
         $fuerza = $verificado === null ? 0 : self::fuerzaDe($verificado);

         if ($fuerza === PHP_INT_MAX) {
             $fuerza = 0;
         }

         return $fuerza >= self::fuerzaDe($exigido) ? null : $exigido;
     }
     ```
2. En `MetodosDeVerificacion::mount()` (`:179`), como **primeras** líneas del método. `MarcaDeVerificacion` (`:34`) y `StepUp` (`:39`) ya están importados; agregar `use Muni\Mfa\Support\MinimoPorRol;`.
   ```php
   // Decisión de César (6-dic): inscribir el método del rol exige el factor
   // más fuerte que la cuenta ya tiene. La sesión verificada con uno más
   // débil pierde la marca y vuelve a verificarse; la política ya no le
   // ofrece el débil. También se borra un refuerzo a medias: un
   // `StepUp::forzado()` sin marca deja `RefuerzoDeSesion::admitidos()` vacío
   // y `/verificar-mfa` no aceptaría ningún método hasta que venza la
   // ventana. El aviso va por el flash `error`, que `VerificarMfa::mount()`
   // pinta en `role="alert"` (`VerificarMfa.php:148-149`).
   $cuenta = $this->usuario();

   if ($cuenta instanceof Authenticatable && MinimoPorRol::faltaFactorParaInscribir($cuenta) !== null) {
       session()->forget([MarcaDeVerificacion::CLAVE, MarcaDeVerificacion::CLAVE_METODO]);
       StepUp::limpiar();
       session()->flash('error', MinimoPorRol::AVISO_FACTOR_PARA_INSCRIBIR);
       $this->redirect(route('mfa.verify'), navigate: false);

       return;
   }
   ```
3. En `PasskeyMfaController::opcionesDeRegistro()` (`:40-50`) y `registrar()` (`:52-…`), justo después de `abort_unless($usuario instanceof HasPasskeys, 422);`. Import `use Muni\Mfa\Support\MinimoPorRol;`; `Authenticatable` ya está importado (`:8`).
   ```php
   // La defensa no depende de la página: quien llame directo a la ruta con
   // una sesión verificada con un factor más débil tampoco registra.
   if ($usuario instanceof Authenticatable && MinimoPorRol::faltaFactorParaInscribir($usuario) !== null) {
       return response()->json(['message' => MinimoPorRol::AVISO_FACTOR_PARA_INSCRIBIR], 403);
   }
   ```
4. En `VerificarMfa::verificar()`, en el bloque de A tras el rescate (`if ($deRescate && MinimoPorRol::para($usuario) !== null) { … }`), agregar como primera línea dentro del `if`:
   `session()->put(MinimoPorRol::CLAVE_ENTRO_CON_RESCATE, (string) $usuario->getAuthIdentifier());`
   Se escribe con `getAuthIdentifier()`, el mismo identificador con que `faltaFactorParaInscribir()` la lee y con que el paquete marca la sesión (`MarcaDeVerificacion.php:26,48,63`, vía `Auth::id()`). Con `getKey()` no coincidiría en un `User` cuyo `getAuthIdentifierName()` no sea la clave primaria.
5. TOTP no se cubre con una guarda aparte, y no hace falta. Con el rol pendiente, el factor más fuerte de la cuenta está por debajo del exigido. Si el mapa exige TOTP, ese factor es de fuerza 1, y cualquier sesión verificada con un canal ya tiene fuerza 1. Si el mapa exige passkey, inscribir TOTP no cumple el rol. La guarda de `mount()` cubre igual la página entera.

### Test de aceptación: `tests/Feature/InscripcionEnGraciaTest.php`
```php
<?php

declare(strict_types=1);

use Filament\Auth\MultiFactor\App\AppAuthentication;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\Notification;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Livewire\MetodosDeVerificacion;
use Muni\Mfa\Livewire\VerificarMfa;
use Muni\Mfa\Support\CodigoPendiente;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Muni\Mfa\Support\MinimoPorRol;
use Muni\Mfa\Support\StepUp;
use Muni\Mfa\Tests\Fixtures\Usuario;
use Muni\Mfa\Tests\Fixtures\UsuarioConRoles;
use Spatie\LaravelPasskeys\Models\Passkey as PasskeyModel;

use function Pest\Livewire\livewire;

/*
| Decisión de César (6-dic): en gracia, para inscribir el método del rol se
| exige el factor más fuerte que la cuenta ya tiene. Con TOTP no basta el
| correo, tampoco en una sesión que ya estaba abierta. El rescate es la salida.
*/
beforeEach(function (): void {
    config()->set('muni-mfa.enabled', true);
    config()->set('muni-mfa.show_code', false);
    config()->set('muni-mfa.step_up.enabled', false);
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2027-01-15');
    config()->set('auth.providers.users.model', UsuarioConRoles::class);
    UsuarioConRoles::olvidarRoles();
    Notification::fake();
    $this->travelTo(Carbon::parse('2026-12-06 10:00:00'));
});

/** @param  array<int, string>  $roles */
function cuentaParaInscribirEnGracia(array $roles = ['super_admin'], bool $totp = true): UsuarioConRoles
{
    $cuenta = UsuarioConRoles::query()->findOrFail(Usuario::factory()->create()->id);
    UsuarioConRoles::asignarRoles($cuenta, $roles);

    if ($totp) {
        $cuenta->saveAppAuthenticationSecret(AppAuthentication::make()->generateSecret());
    }

    return $cuenta->refresh();
}

function rescateParaInscribirEnGracia(UsuarioConRoles $cuenta): string
{
    expect(Artisan::call('panel:codigo-de-rescate', ['correo' => $cuenta->email, '--force' => true]))->toBe(0);
    preg_match('/\b(\d{6})\b/', Artisan::output(), $coincidencia);

    return $coincidencia[1] ?? '';
}

function entrarTrasElRescateParaInscribirEnGracia(UsuarioConRoles $cuenta): void
{
    test()->travel(2)->seconds();
    test()->actingAs($cuenta->refresh());
    session()->put(CerrarSesionesRevocadas::CLAVE_INGRESO, (int) now()->getPreciseTimestamp(6));
}

it('en gracia, una sesión verificada con el correo no inscribe: pierde la marca y vuelve a verificarse con TOTP', function (): void {
    $admin = cuentaParaInscribirEnGracia();
    $this->actingAs($admin);
    MarcaDeVerificacion::marcar('email');

    expect(MinimoPorRol::faltaFactorParaInscribir($admin))->toBe('totp');

    livewire(MetodosDeVerificacion::class)->assertRedirect(route('mfa.verify'));

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();

    // La pantalla de verificación dice por qué volvió (objeción 4, ronda 8).
    livewire(VerificarMfa::class)
        ->assertSet('metodo', 'totp')
        ->assertSet('avisoDelSistema', MinimoPorRol::AVISO_FACTOR_PARA_INSCRIBIR)
        ->assertSee(MinimoPorRol::AVISO_FACTOR_PARA_INSCRIBIR);
})->group('seguridad');

it('con un refuerzo forzado a medias, volver a verificarse no queda bloqueado', function (): void {
    // Objeción 2, ronda 8: `ReforzarSesionParaAjustes` pudo dejar un step-up
    // forzado. Sin limpiarlo, la marca borrada deja `RefuerzoDeSesion::admitidos()`
    // vacío y `/verificar-mfa` no ofrece ni acepta ningún método.
    $admin = cuentaParaInscribirEnGracia();
    $this->actingAs($admin);
    MarcaDeVerificacion::marcar('email');
    StepUp::forzarSegundoFactor('email');

    expect(StepUp::forzado())->toBeTrue();

    livewire(MetodosDeVerificacion::class)->assertRedirect(route('mfa.verify'));

    expect(StepUp::forzado())->toBeFalse();

    livewire(VerificarMfa::class)
        ->assertSet('metodo', 'totp')
        ->assertViewHas('metodosDisponibles', fn (array $metodos): bool => array_map(fn ($metodo): string => $metodo->id(), $metodos) === ['totp']);
})->group('seguridad');

it('en gracia, registrar una passkey con una sesión del correo se rechaza también por la ruta directa', function (): void {
    $admin = cuentaParaInscribirEnGracia();
    $this->actingAs($admin);
    MarcaDeVerificacion::marcar('email');

    $this->getJson(route('mfa.passkey.register.options'))
        ->assertForbidden()
        ->assertJson(['message' => MinimoPorRol::AVISO_FACTOR_PARA_INSCRIBIR]);
    $this->postJson(route('mfa.passkey.register'), ['credential' => '{"id":"c"}'])->assertForbidden();

    expect(PasskeyModel::query()->where('authenticatable_id', $admin->getKey())->count())->toBe(0);
})->group('seguridad');

it('una marca sin método o un código de recuperación tampoco alcanzan para inscribir', function (?string $metodo): void {
    $admin = cuentaParaInscribirEnGracia();
    $this->actingAs($admin);
    MarcaDeVerificacion::marcar($metodo);

    expect(MinimoPorRol::faltaFactorParaInscribir($admin))->toBe('totp');
    $this->getJson(route('mfa.passkey.register.options'))->assertForbidden();

    // Quien gastó un código de recuperación no vuelve en silencio: lee por qué.
    livewire(MetodosDeVerificacion::class)->assertRedirect(route('mfa.verify'));
    livewire(VerificarMfa::class)->assertSet('avisoDelSistema', MinimoPorRol::AVISO_FACTOR_PARA_INSCRIBIR);
})->with([
    'marca sin método' => [null],
    'código de recuperación' => ['recuperacion'],
])->group('seguridad');

it('verificada con TOTP, la sesión inscribe la passkey', function (): void {
    $admin = cuentaParaInscribirEnGracia();
    $this->actingAs($admin);
    MarcaDeVerificacion::marcar('totp');

    expect(MinimoPorRol::faltaFactorParaInscribir($admin))->toBeNull();

    livewire(MetodosDeVerificacion::class)->assertNoRedirect();
    $this->getJson(route('mfa.passkey.register.options'))->assertOk();
});

it('en gracia, el código del correo no sirve a quien tiene TOTP', function (): void {
    $admin = cuentaParaInscribirEnGracia();
    $normal = CodigoPendiente::generar($admin);
    $this->actingAs($admin->refresh());

    livewire(VerificarMfa::class)
        ->assertSet('metodo', 'totp')
        ->set('metodo', 'email')
        ->set('code', $normal)
        ->call('verificar')
        ->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
})->group('seguridad');

it('quien solo tiene el correo inscribe con una sesión del correo', function (): void {
    $soloCorreo = cuentaParaInscribirEnGracia(totp: false);
    $this->actingAs($soloCorreo);
    MarcaDeVerificacion::marcar('email');

    expect(MinimoPorRol::faltaFactorParaInscribir($soloCorreo))->toBeNull();

    livewire(MetodosDeVerificacion::class)->assertNoRedirect();
    $this->getJson(route('mfa.passkey.register.options'))->assertOk();
});

it('el rescate es la salida: tras él se inscribe sin pasar por TOTP', function (): void {
    $admin = cuentaParaInscribirEnGracia();
    $codigo = rescateParaInscribirEnGracia($admin);
    entrarTrasElRescateParaInscribirEnGracia($admin);

    livewire(VerificarMfa::class)
        ->assertSet('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors()
        ->assertRedirect(route('mfa.metodos'));

    expect(session()->get(MinimoPorRol::CLAVE_ENTRO_CON_RESCATE))->toBe((string) $admin->getAuthIdentifier())
        ->and(MinimoPorRol::faltaFactorParaInscribir($admin))->toBeNull();

    livewire(MetodosDeVerificacion::class)->assertNoRedirect();
    $this->getJson(route('mfa.passkey.register.options'))->assertOk();
})->group('seguridad');

it('la marca del rescate de otra cuenta no exime', function (): void {
    $admin = cuentaParaInscribirEnGracia();
    $this->actingAs($admin);
    MarcaDeVerificacion::marcar('email');
    session()->put(MinimoPorRol::CLAVE_ENTRO_CON_RESCATE, (string) ($admin->getKey() + 1000));

    expect(MinimoPorRol::faltaFactorParaInscribir($admin))->toBe('totp');
})->group('seguridad');

it('sin rol del mapa, la regla no se aplica', function (): void {
    $funcionario = cuentaParaInscribirEnGracia(['funcionario']);
    $this->actingAs($funcionario);
    MarcaDeVerificacion::marcar('email');

    expect(MinimoPorRol::faltaFactorParaInscribir($funcionario))->toBeNull();
    livewire(MetodosDeVerificacion::class)->assertNoRedirect();
});

// Objeción 1, ronda 8: la regla no se relaja al vencer la gracia ni cuando el
// mapa se configura sin gracia. Rojo con un corte por `enGracia()`.
it('fuera de gracia, una sesión del correo tampoco inscribe: ni por la página ni por la ruta directa', function (?string $gracia): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', $gracia);
    $admin = cuentaParaInscribirEnGracia();
    $this->actingAs($admin);
    MarcaDeVerificacion::marcar('email');

    expect(MinimoPorRol::enGracia())->toBeFalse()
        ->and(MinimoPorRol::faltaFactorParaInscribir($admin))->toBe('totp');

    $this->getJson(route('mfa.passkey.register.options'))->assertForbidden();
    $this->postJson(route('mfa.passkey.register'), ['credential' => '{"id":"c"}'])->assertForbidden();
    expect(PasskeyModel::query()->where('authenticatable_id', $admin->getKey())->count())->toBe(0);

    livewire(MetodosDeVerificacion::class)->assertRedirect(route('mfa.verify'));
    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
})->with([
    'sin gracia' => [null],
    'gracia vencida' => ['2026-12-01'],
])->group('seguridad');

it('fuera de gracia, la sesión verificada con TOTP sigue inscribiendo, y el rescate sigue eximiendo', function (): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', null);
    $admin = cuentaParaInscribirEnGracia();
    $this->actingAs($admin);
    MarcaDeVerificacion::marcar('totp');

    expect(MinimoPorRol::faltaFactorParaInscribir($admin))->toBeNull();
    livewire(MetodosDeVerificacion::class)->assertNoRedirect();
    $this->getJson(route('mfa.passkey.register.options'))->assertOk();

    MarcaDeVerificacion::marcar('email');
    session()->put(MinimoPorRol::CLAVE_ENTRO_CON_RESCATE, (string) $admin->getAuthIdentifier());

    expect(MinimoPorRol::faltaFactorParaInscribir($admin))->toBeNull();
});
```

### Verificación de la tarea 2
- Rojo: `bash $S/verificar.sh mfa-minimo-por-rol-b 2 --rojo 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/InscripcionEnGraciaTest.php'`
- Verde: `bash $S/verificar.sh mfa-minimo-por-rol-b 2 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/InscripcionEnGraciaTest.php tests/Feature/GraciaDelMinimoPorRolTest.php tests/Feature/ExigenciaDelMinimoPorRolTest.php tests/Feature/MinimoPorRolTest.php tests/Feature/MfaPasskeyLimitadorPropioTest.php tests/Feature/MfaPasskeyDuenoTest.php tests/Feature/MfaRespaldoCuentaNuevaTest.php tests/Feature/MfaCodigoDeRescateTest.php tests/Feature/RescateDelPanelTest.php tests/Feature/MfaVistasAccesiblesTest.php tests/Feature/AjustesPidenElFactorQueFaltaTest.php tests/Feature/AjustesExigenFactorFuerteTest.php'`

Commit: `git -c core.fsmonitor=false commit --only -- src/Support/MinimoPorRol.php src/Livewire/MetodosDeVerificacion.php src/Http/Controllers/PasskeyMfaController.php src/Livewire/VerificarMfa.php tests/Feature/InscripcionEnGraciaTest.php`

## Tarea 3. Avisos de /verificar-mfa y /mfa/metodos, y auditoría

### Archivos
- `src/Support/MinimoPorRol.php` (modificar)
- `src/Http/Middleware/ExigirSegundoFactor.php` (modificar)
- `src/Livewire/VerificarMfa.php` (modificar)
- `resources/views/verificar-mfa.blade.php` (modificar)
- `src/Livewire/MetodosDeVerificacion.php` (modificar)
- `tests/Feature/AvisosDelMinimoPorRolTest.php` (nuevo)

### Implementación
1. En `MinimoPorRol` (import nuevo: `Illuminate\Database\Eloquent\Model`):
   - Constantes:
     - `public const CLAVE_AUDITADO = 'muni-mfa.minimo-por-rol.auditado';`
     - `public const CLAVE_AVISO_RESCATE = 'muni-mfa.minimo-por-rol.rescate';`
     - `public const AVISO_TRAS_RESCATE = 'Entraste con un código de rescate. Registra el método nuevo y después quita el que perdiste.';`
   - `public static function aviso(Authenticatable $usuario): ?string`. Si `pendiente($usuario)` es `null`, devuelve `null`. Si no, arma `$nombre` según el método:
     - `passkey`: `'una passkey (llave de acceso)'`;
     - `totp`: `'una aplicación autenticadora'`;
     - `email`: `'el correo'`;
     - cualquier otro: `'el método «'.$id.'»'`.

     Con eso devuelve, según el caso:
     - **Método imposible** (`! self::registrable($pendiente)`), haya gracia o no: `'Tu rol exige '.$nombre.', pero en este sistema no se puede registrar: es un error de configuración. Avisa a quien administra el sistema.'`
     - **En gracia:** `'Tu rol exige '.$nombre.' para entrar a este sistema. Agrega ese método aquí para seguir. Puedes entrar con tu método más fuerte para hacerlo hasta el '.$limite.'; después necesitarás un código de rescate.'`, con:
       ```php
       $fin = self::finDeLaGracia();
       $limite = $fin->format('H:i:s') === '00:00:00'
           ? $fin->subDay()->format('d-m-Y').' inclusive'
           : $fin->format('d-m-Y').' a las '.$fin->format('H:i');
       ```
       (`enGracia()` garantiza que `$fin` no es `null`; para PHPStan, leer `$fin` antes y comprobarlo).
     - **Fuera de gracia:** `'Tu rol exige '.$nombre.' para entrar a este sistema. Agrega ese método aquí para seguir.'`
   - `public static function avisoTrasRescate(): ?string`: `return session()->pull(self::CLAVE_AVISO_RESCATE) === true ? self::AVISO_TRAS_RESCATE : null;`
   - `public static function auditarUnaVez(Model $usuario, string $minimo): void`:
     1. Calcula `$motivo = self::enGracia() ? 'en_gracia' : 'fuera_de_gracia'` y `$clave = (string) $usuario->getKey().':'.$motivo`.
     2. Si `session()->get(self::CLAVE_AUDITADO) === $clave`, no hace nada.
     3. Si no, llama a `Auditoria::registrar('mfa.minimo_por_rol_no_cumplido', $usuario, ['metodo' => $minimo, 'motivo' => $motivo])` y luego a `session()->put(self::CLAVE_AUDITADO, $clave)`.

     Nada de la credencial. El motivo va en la clave para que una sesión abierta en gracia que sigue viva cuando la gracia vence registre también `fuera_de_gracia`.
2. En `ExigirSegundoFactor` (import nuevo: `use Illuminate\Database\Eloquent\Model;`), reemplazar el bloque de A por:
   ```php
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
   Se conserva el comentario de A encima del bloque.
3. En `VerificarMfa`:
   - Constantes:
     - `public const AVISO_SIN_METODO = 'Esta cuenta no tiene un método de verificación que alcance el mínimo que exige su rol. Pide un código de rescate a quien administra el sistema y, al entrar, registra el método que falta.';`
     - `public const AVISO_SIN_METODO_DEL_SISTEMA = 'Esta cuenta no tiene un método de verificación que alcance el mínimo de este sistema. Avisa a quien administra el sistema: tiene que revisar tus métodos o la configuración del segundo factor.';`
   - Propiedad `#[Locked] public ?string $avisoSinMetodo = null;` (`Locked` ya se usa en el componente; si no está importado, agregar `use Livewire\Attributes\Locked;`).
   - Método privado:
     ```php
     /** El aviso de una cuenta sin métodos: solo promete el rescate cuando el rescate sirve. */
     private function avisoSinMetodoPara(Model&Authenticatable $usuario): string
     {
         return MinimoPorRol::admiteRescatePorCorreo($usuario) ? self::AVISO_SIN_METODO : self::AVISO_SIN_METODO_DEL_SISTEMA;
     }
     ```
   - `mount()`, justo después de la línea de A `$this->metodo = $this->rescateAdmitido($usuario) ? …;`:
     ```php
     // Sin ningún método que alcance el mínimo no se manda un correo que
     // `verificar()` después rechaza. La única entrada es un código de
     // rescate vigente que el mapa por rol admite.
     if ($primero === null && ! $this->rescateAdmitido($usuario)) {
         $this->avisoSinMetodo = $this->avisoSinMetodoPara($usuario);

         return;
     }
     ```
   - `reenviar()`: después del bloque `if (CodigoPendiente::esDeRescate($usuario)) { … return; }` (`:625-631` en la base) y antes del tope de reenvíos:
     ```php
     try {
         app(SelectorDeMetodos::class)->elegir($usuario, 'email');
     } catch (AuthorizationException) {
         $this->avisoDeReenvio = $this->avisoSinMetodoPara($usuario);
         $this->codigoReenviado = false;

         return;
     }
     ```
   - En `verificar()`, reemplazar el bloque tras el rescate (el de A, con la línea que agregó la Tarea 2) por este. La marca de la Tarea 2 se conserva. El flash solo va si la cuenta **cumple**: a quien nunca tuvo el método, «quita el que perdiste» sería falso, y además lo cubre el aviso del rol.
     ```php
     if ($deRescate && MinimoPorRol::para($usuario) !== null) {
         session()->put(MinimoPorRol::CLAVE_ENTRO_CON_RESCATE, (string) $usuario->getAuthIdentifier());

         if (MinimoPorRol::pendiente($usuario) === null) {
             session()->flash(MinimoPorRol::CLAVE_AVISO_RESCATE, true);
         }

         $this->redirect(route('mfa.metodos'), navigate: false);

         return;
     }
     ```
4. En `resources/views/verificar-mfa.blade.php`:
   - Después del bloque de `$avisoDelSistema` (`:11-13`), con el mismo formato de líneas que los vecinos:
     ```blade
     @if ($avisoSinMetodo)
         <p class="mfa-error mfa-aviso-minimo" role="alert">{{ $avisoSinMetodo }}</p>
     @endif
     ```
   - Con el aviso, la pantalla no anuncia un código que no se mandó, no pide un código que no existe y no promete un rescate que quizás no sirve. Cuatro cambios, con las líneas de la base:
     - El `@else` de la bajada del correo (`:59`, bloque `:59-88`) pasa a `@elseif (! $avisoSinMetodo)`.
     - El `@else` del formulario `<form wire:submit="verificar">` (`:177`, bloque `:177-312`, con las seis casillas y «Verificar e ingresar») pasa a `@elseif (! $avisoSinMetodo)`.
     - El `@if` del botón «Enviar otro código» (`:317`) pasa a `@if (! $avisoSinMetodo && ($metodo === 'email' || $metodo === 'telegram' || $metodo === 'whatsapp'))`.
     - El `@if ($metodo === 'email')` de la ayuda «¿No te llega el correo?…» (`:338`, bloque `:338-347`) pasa a `@if ($metodo === 'email' && ! $avisoSinMetodo)`.
   - La defensa sigue en el servidor. Están la guarda de `reenviar()` y, para un `$set('metodo', …)` desde el navegador, `updatedMetodo()` (`:211-266`), que corta con `elegir()` (`:252-256`). Ese camino existe porque la propiedad no es `#[Locked]` (`VerificarMfa.php:71`). El test lo fija.
5. En `MetodosDeVerificacion` (`MinimoPorRol` ya está importado desde la Tarea 2). La guarda de la Tarea 2 sigue siendo lo primero de `mount()`:
   - `mount()`, la línea del aviso (`:186` en la base):
     `$this->aviso = RefuerzoDeSesion::avisoSinFactorFuerte() ?? MinimoPorRol::avisoTrasRescate() ?? (($cuenta = $this->usuario()) instanceof Authenticatable ? MinimoPorRol::aviso($cuenta) : null);`
   - `hydrate()` (`:223`): reemplazar `$this->aviso = null;` por
     `$this->aviso = ($cuenta = $this->usuario()) instanceof Authenticatable ? MinimoPorRol::aviso($cuenta) : null;`
   - El aviso del rol se mantiene mientras falte el método. `avisoSinFactorFuerte` y `avisoTrasRescate` son de una sola vez. Una acción que pone su propio aviso lo reemplaza en esa respuesta, igual que hoy.

### Test de aceptación: `tests/Feature/AvisosDelMinimoPorRolTest.php`
```php
<?php

declare(strict_types=1);

use Filament\Auth\MultiFactor\App\AppAuthentication;
use Illuminate\Http\Request;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Livewire\MetodosDeVerificacion;
use Muni\Mfa\Livewire\VerificarMfa;
use Muni\Mfa\Notifications\CodigoDeAcceso;
use Muni\Mfa\Support\CodigoPendiente;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Muni\Mfa\Support\MinimoPorRol;
use Muni\Mfa\Tests\Fixtures\Usuario;
use Muni\Mfa\Tests\Fixtures\UsuarioConRoles;
use Spatie\Activitylog\Models\Activity;
use Spatie\LaravelPasskeys\Models\Passkey as PasskeyModel;

use function Pest\Livewire\livewire;

/*
| Lo que el mínimo por rol le dice a la persona, en texto, y lo que deja en la
| auditoría. La exigencia misma está en ExigenciaDelMinimoPorRolTest (plan A).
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

/** @param  array<int, string>  $roles */
function cuentaParaLosAvisos(array $roles = ['super_admin'], bool $passkey = false): UsuarioConRoles
{
    $cuenta = UsuarioConRoles::query()->findOrFail(Usuario::factory()->create()->id);
    $cuenta->saveAppAuthenticationSecret(AppAuthentication::make()->generateSecret());
    UsuarioConRoles::asignarRoles($cuenta, $roles);

    if ($passkey) {
        $llave = new PasskeyModel;
        $llave->setRawAttributes([
            'authenticatable_id' => $cuenta->getKey(),
            'name' => 'Llave de los avisos',
            'credential_id' => 'cred-avisos-'.$cuenta->getKey(),
            'data' => '{}',
        ]);
        $llave->saveQuietly();
    }

    return $cuenta->refresh();
}

function rescateParaLosAvisos(UsuarioConRoles $cuenta): string
{
    expect(Artisan::call('panel:codigo-de-rescate', ['correo' => $cuenta->email, '--force' => true]))->toBe(0);
    preg_match('/\b(\d{6})\b/', Artisan::output(), $coincidencia);

    return $coincidencia[1] ?? '';
}

function entrarTrasElRescateParaLosAvisos(UsuarioConRoles $cuenta): void
{
    test()->travel(2)->seconds();
    test()->actingAs($cuenta->refresh());
    session()->put(CerrarSesionesRevocadas::CLAVE_INGRESO, (int) now()->getPreciseTimestamp(6));
}

it('fuera de gracia y sin rescate, la pantalla lo dice en texto y no manda un correo que no serviría', function (): void {
    $admin = cuentaParaLosAvisos();
    $this->actingAs($admin);

    livewire(VerificarMfa::class)
        ->assertSet('avisoSinMetodo', VerificarMfa::AVISO_SIN_METODO)
        ->assertSee(VerificarMfa::AVISO_SIN_METODO)
        ->assertSeeHtml('role="alert"')
        ->assertDontSee('te enviamos')
        ->assertDontSee('Vence en')
        ->assertDontSee('Enviar otro código')
        ->assertDontSee('Verificar e ingresar')
        ->assertDontSee('¿No te llega el correo?')
        // Desde el navegador se puede pedir el correo igual: el servidor no lo manda.
        ->set('metodo', 'email')
        ->call('reenviar')
        ->assertSet('avisoDeReenvio', VerificarMfa::AVISO_SIN_METODO);

    Notification::assertNotSentTo($admin, CodigoDeAcceso::class);
    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
})->group('seguridad');

it('con el canal del rol apagado, la pantalla de verificación no promete el rescate', function (): void {
    config()->set('muni-mfa.canales.passkey.enabled', false);
    $admin = cuentaParaLosAvisos(passkey: true);
    $this->actingAs($admin);

    livewire(VerificarMfa::class)->assertSet('avisoSinMetodo', VerificarMfa::AVISO_SIN_METODO_DEL_SISTEMA);

    Notification::assertNotSentTo($admin, CodigoDeAcceso::class);
});

it('el aviso no promete el rescate cuando el rescate no serviría', function (array $configuracion): void {
    foreach ($configuracion as $clave => $valor) {
        config()->set($clave, $valor);
    }
    $admin = cuentaParaLosAvisos();
    rescateParaLosAvisos($admin);
    entrarTrasElRescateParaLosAvisos($admin);

    livewire(VerificarMfa::class)->assertSet('avisoSinMetodo', VerificarMfa::AVISO_SIN_METODO_DEL_SISTEMA);
})->with([
    'correo no permitido' => [['muni-mfa.metodos_permitidos' => ['passkey', 'totp', 'recuperacion']]],
    'mínimo global passkey' => [['muni-mfa.metodo_minimo' => 'passkey']],
])->group('seguridad');

it('con un código normal emitido después del rescate, la pantalla vuelve al aviso sin método', function (): void {
    $admin = cuentaParaLosAvisos();
    rescateParaLosAvisos($admin);
    CodigoPendiente::generar($admin->refresh());
    entrarTrasElRescateParaLosAvisos($admin);

    livewire(VerificarMfa::class)->assertSet('avisoSinMetodo', VerificarMfa::AVISO_SIN_METODO);
})->group('seguridad');

it('si el método exigido no se puede registrar, la página de métodos avisa del error de configuración', function (array $mapa, array $configuracion, string $nombre): void {
    config()->set('muni-mfa.minimo_por_rol', $mapa);
    foreach ($configuracion as $clave => $valor) {
        config()->set($clave, $valor);
    }
    $this->actingAs(cuentaParaLosAvisos(passkey: true));
    // Verificada con la passkey: con el correo, la guarda de la Tarea 2 (que
    // rige también fuera de gracia) la mandaría a verificarse de nuevo.
    MarcaDeVerificacion::marcar('passkey');

    livewire(MetodosDeVerificacion::class)->assertSet(
        'aviso',
        'Tu rol exige '.$nombre.', pero en este sistema no se puede registrar: es un error de configuración. Avisa a quien administra el sistema.'
    );
})->with([
    'id desconocido' => [['super_admin' => 'pasky'], [], 'el método «pasky»'],
    'método de último recurso' => [['super_admin' => 'recuperacion'], [], 'el método «recuperacion»'],
    'canal apagado por configuración' => [['super_admin' => 'passkey'], ['muni-mfa.canales.passkey.enabled' => false], 'una passkey (llave de acceso)'],
]);

it('quien perdió su passkey y entra con rescate lee, una sola vez, que registre la nueva antes de quitar la perdida', function (): void {
    $admin = cuentaParaLosAvisos(passkey: true);
    $codigo = rescateParaLosAvisos($admin);
    entrarTrasElRescateParaLosAvisos($admin);

    livewire(VerificarMfa::class)
        ->assertSet('avisoSinMetodo', null)
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors()
        ->assertRedirect(route('mfa.metodos'));

    livewire(MetodosDeVerificacion::class)->assertSet('aviso', MinimoPorRol::AVISO_TRAS_RESCATE);
    livewire(MetodosDeVerificacion::class)->assertSet('aviso', null);
})->group('seguridad');

it('quien entra con rescate sin tener el método no recibe el aviso de reemplazo, sino el del rol', function (): void {
    $admin = cuentaParaLosAvisos();
    $codigo = rescateParaLosAvisos($admin);
    entrarTrasElRescateParaLosAvisos($admin);

    livewire(VerificarMfa::class)
        ->assertSet('avisoSinMetodo', null)
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors();

    expect(session()->has(MinimoPorRol::CLAVE_AVISO_RESCATE))->toBeFalse();

    $this->get('/admin')->assertRedirect(route('mfa.metodos'));

    livewire(MetodosDeVerificacion::class)
        ->assertSet('aviso', 'Tu rol exige una passkey (llave de acceso) para entrar a este sistema. Agrega ese método aquí para seguir.')
        ->assertSeeHtml('role="status"');
})->group('seguridad');

it('en gracia, el administrador sin passkey entra con TOTP y la página de métodos le dice hasta cuándo', function (): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2027-01-15 00:00:00');
    $this->actingAs(cuentaParaLosAvisos());

    livewire(VerificarMfa::class)
        ->assertSet('metodo', 'totp')
        ->assertSet('avisoSinMetodo', null);

    MarcaDeVerificacion::marcar('totp');
    $this->get('/admin')->assertRedirect(route('mfa.metodos'));

    livewire(MetodosDeVerificacion::class)
        ->assertSet('aviso', 'Tu rol exige una passkey (llave de acceso) para entrar a este sistema. Agrega ese método aquí para seguir. Puedes entrar con tu método más fuerte para hacerlo hasta el 14-01-2027 inclusive; después necesitarás un código de rescate.');
});

it('con hora en la gracia, el aviso dice el día y la hora en que termina', function (): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2027-01-15 08:30');
    $this->actingAs(cuentaParaLosAvisos());
    MarcaDeVerificacion::marcar('totp');

    livewire(MetodosDeVerificacion::class)
        ->assertSet('aviso', 'Tu rol exige una passkey (llave de acceso) para entrar a este sistema. Agrega ese método aquí para seguir. Puedes entrar con tu método más fuerte para hacerlo hasta el 15-01-2027 a las 08:30; después necesitarás un código de rescate.');
});

it('el aviso no agrega consultas: el mínimo del rol sigue calculándose una vez por petición', function (): void {
    $admin = cuentaParaLosAvisos();
    app()->instance('request', Request::create('/admin'));
    DB::enableQueryLog();

    MinimoPorRol::pendiente($admin);
    MinimoPorRol::aviso($admin);
    MinimoPorRol::aviso($admin);

    $deLasPasskeys = array_filter(DB::getQueryLog(), fn (array $consulta): bool => str_contains($consulta['query'], 'passkeys'));
    DB::disableQueryLog();

    expect(count($deLasPasskeys))->toBe(1);
});

it('el aviso del rol sigue a la vista después de tocar algo en la página de métodos', function (): void {
    $this->actingAs(cuentaParaLosAvisos());
    MarcaDeVerificacion::marcar('totp');
    $texto = 'Tu rol exige una passkey (llave de acceso) para entrar a este sistema. Agrega ese método aquí para seguir.';

    livewire(MetodosDeVerificacion::class)
        ->assertSet('aviso', $texto)
        ->call('iniciarTotp')
        ->assertSet('aviso', $texto)
        ->call('cancelarTotp')
        ->assertSet('aviso', $texto);
});

it('quien cumple el mínimo de su rol no ve ningún aviso en la página de métodos', function (): void {
    $this->actingAs(cuentaParaLosAvisos(passkey: true));
    MarcaDeVerificacion::marcar('passkey');

    livewire(MetodosDeVerificacion::class)->assertSet('aviso', null);
});

it('el bloqueo fuera de gracia se audita una vez por sesión y sin datos de la credencial', function (): void {
    $this->actingAs(cuentaParaLosAvisos());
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
    $this->actingAs(cuentaParaLosAvisos());
    MarcaDeVerificacion::marcar('totp');

    $this->get('/admin')->assertRedirect(route('mfa.metodos'));

    expect(Activity::query()->where('event', 'mfa.minimo_por_rol_no_cumplido')->sole()->properties->get('motivo'))
        ->toBe('en_gracia');
});

it('una sesión abierta en gracia que sigue viva al vencer la gracia registra también fuera_de_gracia', function (): void {
    config()->set('muni-mfa.minimo_por_rol_gracia_hasta', '2027-01-15');
    $this->actingAs(cuentaParaLosAvisos());
    MarcaDeVerificacion::marcar('totp');

    $this->get('/admin')->assertRedirect(route('mfa.metodos'));
    $this->travelTo(Carbon::parse('2027-01-15 00:00:01'));
    $this->get('/admin')->assertRedirect(route('mfa.metodos'));
    $this->get('/admin')->assertRedirect(route('mfa.metodos'));

    expect(Activity::query()->where('event', 'mfa.minimo_por_rol_no_cumplido')->orderBy('id')->pluck('properties')->map(fn ($p) => $p['motivo'])->all())
        ->toBe(['en_gracia', 'fuera_de_gracia']);
})->group('seguridad');

it('una cuenta sin rol del mapa, o con el segundo factor apagado, no deja eventos del mínimo por rol', function (): void {
    $this->actingAs(cuentaParaLosAvisos(['funcionario']));
    MarcaDeVerificacion::marcar('totp');
    $this->get('/admin')->assertSuccessful();

    config()->set('muni-mfa.enabled', false);
    $this->actingAs(cuentaParaLosAvisos());
    $this->get('/admin')->assertSuccessful();

    expect(Activity::query()->where('event', 'mfa.minimo_por_rol_no_cumplido')->count())->toBe(0);
});
```

### Verificación de la tarea 3
- Rojo: `bash $S/verificar.sh mfa-minimo-por-rol-b 3 --rojo 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/AvisosDelMinimoPorRolTest.php'`
- Verde: `bash $S/verificar.sh mfa-minimo-por-rol-b 3 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/AvisosDelMinimoPorRolTest.php tests/Feature/ExigenciaDelMinimoPorRolTest.php tests/Feature/GraciaDelMinimoPorRolTest.php tests/Feature/MinimoPorRolTest.php tests/Feature/MfaCodigoDeRescateTest.php tests/Feature/RescateDelPanelTest.php tests/Feature/MfaSeleccionTest.php tests/Feature/MfaDesafioPorMetodoTest.php tests/Feature/MfaCodigoDeRecuperacionEnDesafioTest.php tests/Feature/MfaPasskeyDuenoTest.php tests/Feature/MfaVistasAccesiblesTest.php tests/Feature/TelegramEnabledTest.php tests/Feature/MfaLivewireDePuntaAPuntaTest.php tests/Feature/AjustesPidenElFactorQueFaltaTest.php tests/Feature/AjustesExigenFactorFuerteTest.php tests/Feature/MfaAjustesPanelTest.php'`

Commit: `git -c core.fsmonitor=false commit --only -- src/Support/MinimoPorRol.php src/Http/Middleware/ExigirSegundoFactor.php src/Livewire/VerificarMfa.php resources/views/verificar-mfa.blade.php src/Livewire/MetodosDeVerificacion.php tests/Feature/AvisosDelMinimoPorRolTest.php`

## Tarea 4. Aviso en /mfa/ajustes

### Archivos
- `src/Support/AjustesMfa.php` (modificar)
- `src/Livewire/AjustesMfa.php` (modificar)
- `resources/views/ajustes-mfa.blade.php` (modificar)
- `tests/Feature/AjustesRespetanElMinimoTest.php` (agregar casos al final; no tocar los existentes)

### Implementación
1. La pantalla no puede impedir un apagado hecho en la configuración (`canales.passkey.enabled=false` o `.env`), pero sí avisarlo. En el servicio `AjustesMfa`, nuevo método público `avisoDelMinimoPorRol(): ?string`. `InvalidArgumentException` y `Muni\Mfa\Contratos\MetodoMfaDeUltimoRecurso` ya están importados (`src/Support/AjustesMfa.php:15-16`): no se agrega ningún import. `MinimoPorRol`, `MfaChannelRegistry` y `PoliticaMfa` están en el mismo namespace.
   - Recorre los valores **distintos** de `MinimoPorRol::mapa()`, en orden.
   - **Solo avisa de los métodos que nadie puede cumplir:** si `MinimoPorRol::registrable($metodo)` es `true`, ese método no lleva texto. Es la misma regla que `cumple()`. Ejemplo: con el mapa `'totp'`, TOTP apagado y la passkey encendida y permitida, la passkey cumple y no hay aviso.
   - Para los demás, el problema es, en este orden:
     - `'no existe en este sistema'`, si `app(MfaChannelRegistry::class)->obtener($metodo)` lanza `InvalidArgumentException`;
     - `'es de último recurso y no cuenta para el mínimo'`, si el canal es `MetodoMfaDeUltimoRecurso`;
     - `'está apagado'`, si `! in_array($metodo, $this->claves(), true) || ! $this->habilitado($metodo)`. El `in_array` va primero en el `||`: con una clave que `claves()` no tiene, `habilitado()` no se llama, y así no corre `exigirClaveValida`;
     - `'no está permitido (metodos_permitidos)'`, si `! in_array($metodo, PoliticaMfa::permitidosDelSistema(), true)`;
     - en otro caso, `'no se puede cumplir con los canales encendidos y permitidos'`.
   - Por cada método con problema arma `'El mínimo por rol (muni-mfa.minimo_por_rol) exige «'.$metodo.'», pero ese método '.$problema.': las cuentas con ese rol no pueden cumplirlo y tampoco sirve el código de rescate. Revisa la configuración del sistema.'`. No promete el rescate: `admiteRescatePorCorreo()` lo niega cuando el método no es registrable (plan A, condición 5).
   - Une los textos con un espacio. Devuelve `null` si no hay ninguno.
2. `Livewire/AjustesMfa::render()` pasa a la vista `'avisoDelMinimoPorRol' => $ajustes->avisoDelMinimoPorRol()`. Usar la misma instancia del servicio que ya resuelve `render()`; si no la tiene, `app(\Muni\Mfa\Support\AjustesMfa::class)` con el alias que ya use el archivo.
3. En `resources/views/ajustes-mfa.blade.php`, justo antes de `<form id="mfa-ajustes-form"` (`:25`):
   ```blade
   @if ($avisoDelMinimoPorRol)
       <p class="mfa-error mfa-aviso-minimo" role="alert">{{ $avisoDelMinimoPorRol }}</p>
   @endif
   ```

### Test de aceptación: agregar al final de `tests/Feature/AjustesRespetanElMinimoTest.php`
```php
it('si el canal que exige el mapa está apagado por configuración, la pantalla lo avisa en texto', function (): void {
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);
    config()->set('muni-mfa.canales.passkey.enabled', false);
    $texto = 'El mínimo por rol (muni-mfa.minimo_por_rol) exige «passkey», pero ese método está apagado: las cuentas con ese rol no pueden cumplirlo y tampoco sirve el código de rescate. Revisa la configuración del sistema.';

    expect(app(ServicioDeAjustes::class)->avisoDelMinimoPorRol())->toBe($texto);

    livewire(AjustesMfa::class)
        ->assertSee($texto)
        ->assertSeeHtml('class="mfa-error mfa-aviso-minimo" role="alert"');
});

it('el aviso de ajustes también nombra un id que no existe, uno de último recurso o uno no permitido', function (): void {
    config()->set('muni-mfa.metodo_minimo', null);
    // Sin passkey ni TOTP permitidos, nada de fuerza >= 2 puede cumplir «totp».
    config()->set('muni-mfa.metodos_permitidos', ['email', 'recuperacion']);
    config()->set('muni-mfa.minimo_por_rol', ['admin' => 'pasky', 'jefe' => 'totp', 'auditor' => 'recuperacion']);

    $aviso = (string) app(ServicioDeAjustes::class)->avisoDelMinimoPorRol();

    expect($aviso)->toContain('exige «pasky», pero ese método no existe en este sistema')
        ->and($aviso)->toContain('exige «totp», pero ese método no está permitido (metodos_permitidos)')
        ->and($aviso)->toContain('exige «recuperacion», pero ese método es de último recurso')
        ->and($aviso)->not->toContain('«recuperacion», pero ese método no existe');
});

it('no avisa en falso: con TOTP apagado, la passkey encendida y permitida cumple un mapa que exige TOTP', function (): void {
    config()->set('muni-mfa.metodo_minimo', null);
    config()->set('muni-mfa.minimo_por_rol', ['jefe' => 'totp']);
    config()->set('muni-mfa.canales.totp.enabled', false);

    expect(app(ServicioDeAjustes::class)->avisoDelMinimoPorRol())->toBeNull();
});

it('con el canal del mapa encendido y permitido no hay aviso', function (): void {
    config()->set('muni-mfa.minimo_por_rol', ['super_admin' => 'passkey']);

    expect(app(ServicioDeAjustes::class)->avisoDelMinimoPorRol())->toBeNull();

    livewire(AjustesMfa::class)->assertDontSeeHtml('mfa-aviso-minimo');
});
```

### Verificación de la tarea 4
- Rojo: `bash $S/verificar.sh mfa-minimo-por-rol-b 4 --rojo 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/AjustesRespetanElMinimoTest.php'`
- Verde: `bash $S/verificar.sh mfa-minimo-por-rol-b 4 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/AjustesRespetanElMinimoTest.php tests/Feature/AjustesRespetanLaPoliticaPropiaTest.php tests/Feature/AjustesPidenElFactorQueFaltaTest.php tests/Feature/AjustesExigenFactorFuerteTest.php tests/Feature/MfaAjustesPanelTest.php tests/Feature/MfaVistasAccesiblesTest.php tests/Unit/AjustesMfaTest.php'`

Commit: `git -c core.fsmonitor=false commit --only -- src/Support/AjustesMfa.php src/Livewire/AjustesMfa.php resources/views/ajustes-mfa.blade.php tests/Feature/AjustesRespetanElMinimoTest.php`

## Tarea 5. Documentación

### Archivos
- `CHANGELOG.md`, `README.md` (modificar)
- `tests/Feature/DocumentacionTest.php` (agregar un caso al final; no tocar los existentes)

### Implementación
1. `CHANGELOG.md`: ver `## CHANGELOG`.
2. `README.md`: ampliar la subsección «Mínimo por rol» que agregó A con:
   - la variable `MFA_MINIMO_POR_ROL_GRACIA_HASTA` y los tres formatos de fecha (`AAAA-MM-DD`, `AAAA-MM-DD HH:MM`, `AAAA-MM-DD HH:MM:SS`, en la zona de la app);
   - que en gracia se entra **solo para inscribir el del rol**, y que el panel queda cerrado hasta registrarlo desde el día en que se configura el mapa;
   - con estas palabras: «En gracia, para entrar e inscribir el método del rol se exige el factor más fuerte que la cuenta ya tiene: si tiene TOTP, TOTP; el correo no basta. Una sesión abierta con un factor más débil vuelve a verificarse. El código de rescate sigue siendo la salida.»;
   - con estas palabras: «Fuera de gracia, una sesión abierta con un factor más débil que el más fuerte de la cuenta tampoco inscribe el método del rol: vuelve a verificarse y, sin gracia, solo entra con el código de rescate.»;
   - que la gracia termina al empezar la fecha indicada (con `2027-01-15`, el último día completo es el 14-01-2027);
   - que `/mfa/ajustes` avisa en texto cuando el método del mapa no lo puede cumplir nadie;
   - el aviso de vistas publicadas, con el mismo texto del CHANGELOG.

   Quitar la frase de A que dice que la versión no tiene gracia. **No quitar** la frase de A «tampoco sirve el código de rescate», ni en el README ni en el comentario de `config/muni-mfa.php`: el test de documentación de A la exige.

### Test de documentación: agregar al final de `tests/Feature/DocumentacionTest.php`
```php
it('el CHANGELOG de 1.28.0 y el README documentan la gracia, los avisos y las vistas publicadas', function (): void {
    $changelog = (string) file_get_contents(__DIR__.'/../../CHANGELOG.md');

    $sinPublicar = (int) strpos($changelog, '## [Sin publicar]');
    preg_match('/^## \[1\.28\.0\] - \d{4}-\d{2}-\d{2}$/m', $changelog, $nuevaEncontrada, PREG_OFFSET_CAPTURE);
    preg_match('/^## \[1\.27\.0\] - \d{4}-\d{2}-\d{2}$/m', $changelog, $anteriorEncontrada, PREG_OFFSET_CAPTURE);
    $nueva = $nuevaEncontrada[0][1] ?? false;
    $anterior = $anteriorEncontrada[0][1] ?? false;

    expect($nueva)->not->toBeFalse()
        ->and($anterior)->not->toBeFalse()
        ->and($nueva)->toBeGreaterThan($sinPublicar)
        ->and($nueva)->toBeLessThan($anterior);
    // Que `## [Sin publicar]` quede vacío lo exige el test general (`:351-359`).

    $seccion = substr($changelog, (int) $nueva, (int) $anterior - (int) $nueva);

    expect($seccion)
        ->toContain('### Agregado')
        ->toContain('### Seguridad')
        ->toContain('### Actualizar')
        ->toContain('MFA_MINIMO_POR_ROL_GRACIA_HASTA')
        ->toContain('factor más fuerte')
        ->toContain('mfa.minimo_por_rol_no_cumplido')
        ->toContain('muni-mfa-views')
        // El riesgo de la gracia quedó cerrado (decisión de César): no se documenta como pendiente.
        ->not->toContain('Durante la gracia el correo sigue sirviendo')
        ->and(preg_match('/MFA_[A-Z_]+\s*=\s*\S/', $seccion))->toBe(0);

    $readme = (string) file_get_contents(__DIR__.'/../../README.md');

    expect($readme)
        ->toContain('Mínimo por rol')
        ->toContain('MFA_MINIMO_POR_ROL_GRACIA_HASTA')
        ->toContain('AAAA-MM-DD HH:MM')
        ->toContain('factor más fuerte')
        ->toContain('muni-mfa-views')
        ->toContain('tampoco sirve el código de rescate')
        ->toContain('Fuera de gracia, una sesión abierta con un factor más débil')
        ->not->toContain('Durante la gracia el correo sigue sirviendo');
});
```

### Verificación de la tarea 5
- Rojo, después de agregar el caso y **antes** de editar `CHANGELOG.md` y `README.md`: `bash $S/verificar.sh mfa-minimo-por-rol-b 5 --rojo 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/DocumentacionTest.php --filter="1.28.0"'`
- Verde: `bash $S/verificar.sh mfa-minimo-por-rol-b 5 'XDEBUG_MODE=off vendor/bin/pest --colors=never tests/Feature/DocumentacionTest.php'`

Commit: `git -c core.fsmonitor=false commit --only -- CHANGELOG.md README.md tests/Feature/DocumentacionTest.php`

## Verificación final
- `bash $S/verificar.sh mfa-minimo-por-rol-b final 'XDEBUG_MODE=off make check'` (pint `--test`, PHPStan nivel 8 sin baseline sobre `src/`, Pest completo).
- `bash $S/verificar.sh mfa-minimo-por-rol-b final 'red-team-fuzzer .'`
- `bash $S/verificar.sh mfa-minimo-por-rol-b final 'universal-pattern-detector --with-semgrep .'`
- Si un test existente falla, el constructor no lo edita: para y lo reporta como conflicto de plan.

## CHANGELOG
`## [Sin publicar]` queda **vacío** (`DocumentacionTest.php:351-359`). Debajo va `## [1.28.0] - AAAA-MM-DD`, con la fecha del día en que se escribe, encima de la 1.27.0 de A. Secciones:
- `### Agregado`
  - `MFA_MINIMO_POR_ROL_GRACIA_HASTA` (`AAAA-MM-DD`, `AAAA-MM-DD HH:MM` o `AAAA-MM-DD HH:MM:SS`, en la zona de la app). Una fecha inválida o inexistente no da gracia.
  - En gracia, la cuenta sin el método del rol entra **solo para inscribirlo**. Va a `/mfa/metodos` con un aviso en texto que dice el último día completo de gracia (con `2027-01-15`, «hasta el 14-01-2027 inclusive»), y el panel queda cerrado hasta registrarlo.
  - Sin método que alcance el mínimo, `/verificar-mfa` lo dice en texto y solo promete el rescate cuando el rescate sirve.
  - Tras un rescate, quien cumple su mínimo lee en `/mfa/metodos` que registre el método nuevo y después quite el perdido.
  - `/mfa/ajustes` avisa en texto cuando un método que exige el mapa está apagado por configuración, no existe o no está permitido.
- `### Seguridad`
  - `/verificar-mfa` ya no manda un correo que después no acepta.
  - Nuevo evento de auditoría `mfa.minimo_por_rol_no_cumplido`, una vez por sesión y motivo (`en_gracia` o `fuera_de_gracia`), sin datos de la credencial.
  - En gracia, para entrar e inscribir el método del rol se exige el factor más fuerte que la cuenta ya tiene: si tiene TOTP, TOTP; el correo no basta. Una sesión abierta con un factor más débil vuelve a verificarse antes de inscribir, también si llama directo a las rutas de registro de passkey. Esa comprobación rige también fuera de gracia. Al volver, `/verificar-mfa` dice por qué en texto, y se descarta un refuerzo de `/mfa/ajustes` a medias para que la sesión no quede sin método. El código de rescate sigue siendo la salida.
- `### Actualizar`
  - Sin migraciones.
  - Para exigir passkeys a los administradores: `minimo_por_rol => ['super_admin' => 'passkey']` y `MFA_MINIMO_POR_ROL_GRACIA_HASTA` con al menos 14 días. Avisa antes a los administradores: **desde el día en que se configura, el panel les queda cerrado hasta que registren la passkey**. La gracia solo les deja entrar para registrarla.
  - Un id mal escrito, un método de último recurso (`recuperacion`), un canal apagado por configuración o un método fuera de `metodos_permitidos` no lo cumple nadie, y tampoco sirve el código de rescate. `/mfa/ajustes` lo avisa en texto.
  - Si publicaste las vistas (`--tag=muni-mfa-views`), vuelve a publicar `verificar-mfa.blade.php` y `ajustes-mfa.blade.php` o copia los bloques nuevos. Si no lo haces, no verás los avisos nuevos y `/verificar-mfa` seguirá anunciando «te enviamos» a una cuenta sin método.

## Fuera de alcance
- Lo que ya entregó A (mapa, política, protección de ajustes, exigencia, rescate): no se rehace.
- Activarlo en las islas: lo decide César por sistema, después de este release.
- Push, PR, tag y publicación: los hace César.
- Opción (b) de la gracia: dejar usar el panel en gracia tras redirigir una vez por sesión. Choca con «sin marca de sesión». **Lo decide César.**
- Que la sesión abierta con rescate en una cuenta que cumple el mínimo deba volver a probar el factor del rol antes del panel. Exigiría una marca de sesión para exigir el mínimo. La marca `CLAVE_ENTRO_CON_RESCATE` de la Tarea 2 solo exime de pedir el factor más fuerte para inscribir.
- Una guarda aparte para inscribir TOTP en gracia: no hace falta, por la cuenta de fuerzas de la Tarea 2, punto 5.
- Que un código de recuperación sirva para inscribir el método del rol: cuenta como fuerza 0, aunque el selector le dé la fuerza del TOTP de la cuenta (`Recuperacion.php:76-91`, `SelectorDeMetodos.php:247-252`) y por eso `/verificar-mfa` lo ofrezca y lo acepte. Quien entra con uno vuelve a `/verificar-mfa` con el aviso `AVISO_FACTOR_PARA_INSCRIBIR` («un código de recuperación no basta»; ronda 8, objeción 4) y, si perdió el TOTP, usa el rescate. **Decisión pendiente de César:** si el código de recuperación debe contar como el TOTP que respalda (más cómodo) o si `/verificar-mfa` debe dejar de ofrecerlo a la cuenta con el rol pendiente (evita gastar códigos). Se mantiene la opción más segura (fuerza 0).
- Hasta el merge de A y la creación del worktree de B, nada de este plan se puede sellar ni construir (ver `## Dependencia`).

## Objeciones descartadas
Este plan sale de partir `mfa-minimo-por-rol` (rondas 1 a 5, sin objeciones descartadas salvo una parte de la objeción 5 de la ronda 3, ya resuelta con el camino real de `CodigoPendiente::generar()`).

**Sexta ronda (5):** ninguna descartada. Las que tocan a B:
- **Objeción 1:** el flash `CLAVE_AVISO_RESCATE` solo se escribe si `pendiente()` es `null`. Un test comprueba que, sin el método, la sesión no lo tiene tras el rescate y la persona lee el aviso del rol. Así el texto «quita el que perdiste» nunca le llega a quien nunca tuvo el método, y el test no depende de si el arnés de Livewire pasa por `StartSession`.
- **Objeción 3:** la sección de patrones corregida, igual que en A.
- **Objeción 4:** `### Actualizar` y el README dicen que hay que volver a publicar las vistas (`muni-mfa-views`, `MuniMfaServiceProvider.php:391-393`). El test de documentación lo exige.

Las objeciones 2 (`catch` exacto) y 5 (segundo factor apagado) quedaron en A.

**Séptima ronda, primer sellado de B (9):** ninguna descartada.
- **Objeción 1** (el test de documentación de A no deja poner la 1.28.0 encima): se resolvió en el origen. El test de A ya no exige que el tramo bajo `## [Sin publicar]` esté vacío; eso lo exige el test general (`DocumentacionTest.php:351-359`). B no edita ningún test de A y no necesita excepción en las reglas. El test de B tampoco repite esa comprobación.
- **Objeción 2:** con `$avisoSinMetodo` se ocultan también el formulario (`verificar-mfa.blade.php:177-312`) y la ayuda del correo (`:338-347`). Se verificaron esas líneas, más la bajada (`:59-88`) y el botón (`:317-329`). El test exige que no aparezcan «Verificar e ingresar» ni «¿No te llega el correo?».
- **Objeción 3:** `avisoDelMinimoPorRol` solo avisa si `! MinimoPorRol::registrable($metodo)`. El test que fijaba el aviso falso ahora usa `metodos_permitidos = ['email', 'recuperacion']`, y hay un caso que exige `null` con TOTP apagado y la passkey encendida.
- **Objeción 4:** `recuperacion` recibe «es de último recurso y no cuenta para el mínimo», con su aserción.
- **Objeción 5:** la gracia usa `pendiente()` (con memo) en vez de `cumple()`. `factorMasFuerte()` también va memorizado y salta los canales de fuerza mayor o igual a la exigida, así que la passkey no se vuelve a consultar. Hay un test de una sola consulta a `passkeys` con dos llamadas a la política en gracia.
- **Objeción 6:** el primer test de avisos hace `->set('metodo', 'email')` antes de `reenviar` y comprueba que no se mandó nada.
- **Objeción 7:** `## Dependencia` dice dónde no sellar ni construir y trae los comandos que crean el worktree desde `origin/develop` después del merge de A.
- **Objeción 8:** se quitó `getLastErrors()` y el import de `DateTimeImmutable`. La garantía es la reescritura de la fecha, y los casos `2026-02-30` y `24:00` del test la cubren.
- **Objeción 9:** imports de `InvalidArgumentException` y `MetodoMfaDeUltimoRecurso` en la Tarea 4, y nota sobre el orden del `||` frente a `exigirClaveValida`.

**Decisión de César (6-dic), incorporada:** en gracia, para entrar e inscribir el método del rol se exige el factor más fuerte que la cuenta ya tiene.
- La Tarea 1 la aplica al ingreso, porque la política sube el mínimo de la cuenta pendiente a `factorMasFuerte()`.
- La Tarea 2 la aplica a las sesiones ya abiertas con un factor más débil: `mount()` de `/mfa/metodos` y las dos rutas de registro de passkey. El rescate queda exento.
- Se quitaron del CHANGELOG, del README y de `## Fuera de alcance` la advertencia de ese riesgo, y el test de documentación exige que no vuelva.
- A cambio, ahora el aviso de la gracia dice «con tu método más fuerte».

## Reglas para el constructor
- Sin Docker, sin red y sin `CARGA_MAX_TRABAJOS`. No leer `.env`.
- Prerrequisito: worktree desde `develop` con A mergeado, con `vendor/` y los repos hermanos `../laravel-muni-ui` y `../laravel-muni-shared`. Si falta algo, parar y reportarlo: no correr `composer install` ni copiar `vendor/` de otro checkout.
- No editar `verificacion.txt` (solo lo anexa `verificar.sh`), ni este plan, ni la skill.
- Todo comando de PHP con `XDEBUG_MODE=off`.
- Solo tocar los archivos listados en cada tarea.
- Commit por tarea con `git -c core.fsmonitor=false commit --only -- <rutas de la tarea>`, mensaje en español con el porqué y sin ninguna atribución a IA. Sin push, sin tag, sin PR.
- No relajar, borrar ni saltar aserciones existentes, tampoco las de los tests de A. Si un test existente choca con el plan, parar y reportarlo.
- Los nombres de las funciones globales de los tests nuevos son los del plan (`cuentaParaLaGracia`, `idsDelSelectorEnGracia`, `cuentaParaInscribirEnGracia`, `rescateParaInscribirEnGracia`, `entrarTrasElRescateParaInscribirEnGracia`, `cuentaParaLosAvisos`, `rescateParaLosAvisos`, `entrarTrasElRescateParaLosAvisos`). No reutilizar helpers de otros `*Test.php`: Pest carga todos los archivos en el mismo proceso y un nombre repetido es un error fatal.

## Respuesta a la crítica ronda 8 (Gemini, sha256 11969508148303de)
Las 5 objeciones se contrastaron con el código del worktree (base `4bc09b0`; los métodos de A, con su plan corregido por su ronda 8). Todas se aceptan; ninguna es falso positivo. Ninguna obliga a cambiar el plan A.
1. **[FONDO] aceptada, con prioridad. Decisión pendiente de César (se aplica la más segura).** Era cierto: con `if (! self::enGracia()) { return null; }`, una sesión del correo (o con marca sin método, o con `recuperacion`) de un `super_admin` con TOTP recibía 403 en gracia y podía inscribir la passkey en cuanto la gracia vencía o sin gracia, porque `routes/web.php:67-82` solo exige `mfa.verificado` y A exime esas rutas en `ExigirSegundoFactor`. Se quita el corte: `faltaFactorParaInscribir()` rige siempre, y `factorMasFuerte()` ya devuelve `null` si la cuenta cumple o no está en el mapa. `AVISO_FACTOR_PARA_INSCRIBIR` ya no dice «Durante la gracia». Test nuevo con dos casos (sin gracia y gracia vencida) que exige `'totp'`, 403 en las dos rutas de passkey y la redirección de `/mfa/metodos`; otro fija que TOTP sigue inscribiendo fuera de gracia (lo que exigen los tests de A, que usan `marcar('totp')`) y que el rescate sigue eximiendo. Un test de la Tarea 3 que usaba `marcar('email')` con una cuenta que tiene passkey pasa a `marcar('passkey')`, porque la guarda ahora rige sin gracia. Esto extiende la decisión de César fuera de la gracia; no la contradice.
2. **[FONDO] aceptada.** `RefuerzoDeSesion::iniciar()` (`RefuerzoDeSesion.php:108-127`) deja `StepUp::forzarSegundoFactor()` (`StepUp.php:190-198`). Al borrar la marca, `MarcaDeVerificacion::metodo()` da `null` (`MarcaDeVerificacion.php:54-58`), `RefuerzoDeSesion::admitidos()` da `[]` (`RefuerzoDeSesion.php:69-73`), `VerificarMfa::render()` filtra todo (`VerificarMfa.php:1028-1034`) y `verificar()` rechaza con `METODO_NO_ADMITIDO` (`:694-697`). `mount()` de `/mfa/metodos` llama ahora a `StepUp::limpiar()` (`StepUp.php:207-210`; `StepUp` ya importado en `MetodosDeVerificacion.php:39`). Test con `forzarSegundoFactor('email')` que exige `forzado()` en `false` y `metodosDisponibles` igual a `['totp']`.
3. **[FONDO] aceptada.** La marca se escribe y se lee con `getAuthIdentifier()`, como la marca de verificación (`MarcaDeVerificacion.php:26,48,63`, `Auth::id()`) y `CerrojoDeCuenta.php:51`. Matiz: el paquete no es uniforme (`VerificarMfa.php:375,536,633` usan `getKey()` en llaves de limitador), pero lo que importa es que escritura y lectura de esta marca coincidan. Sin rojo propio: la fixture `Usuario` tiene `getAuthIdentifier() === getKey()`; la aserción del test del rescate pasa a `getAuthIdentifier()`.
4. **[FONDO] aceptada.** `Recuperacion::fuerzaPara()` (`Recuperacion.php:76-91`) da la fuerza del TOTP y `SelectorDeMetodos.php:57-59` y `:247-252` la usan, así que en gracia `/verificar-mfa` ofrece y acepta el código de recuperación, y la Tarea 2 lo trataba como fuerza 0 y devolvía a la persona sin explicación. `mount()` hace `session()->flash('error', MinimoPorRol::AVISO_FACTOR_PARA_INSCRIBIR)` antes de redirigir; `VerificarMfa::mount()` lo pinta en `avisoDelSistema` (`VerificarMfa.php:148-149`). Tests: el primero de la Tarea 2 y el caso `recuperacion` exigen `avisoDelSistema`. Que el código de recuperación cuente o no como TOTP queda como decisión pendiente de César (ver `## Fuera de alcance`).
5. **[FORMA] aceptada.** `InvalidArgumentException` y `MetodoMfaDeUltimoRecurso` ya están en `src/Support/AjustesMfa.php:15-16`; la Tarea 4 lo dice sin condicional.

Además, todos los comandos de Pest van con `--colors=never`, como en A.

PLAN_LISTO
