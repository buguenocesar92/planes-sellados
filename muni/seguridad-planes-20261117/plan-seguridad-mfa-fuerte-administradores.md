# Plan: Seguridad — método fuerte del segundo factor para administradores

Slug: `mfa-fuerte-administradores`. Base: `<<BASE>>` (la punta de la rama de integración de la que parta la rama nueva). El diagnóstico se leyó en `release/claude-integracion-4-20261118` (punta `c06b9374`): si al partir de `<<BASE>>` una línea citada se movió, manda el contenido citado, no el número.

Origen: objetivo aprobado por el dueño (diseño `diseno-caso-unico-telefono-mfa-fuerte.md`, sección C): **una cuenta de administrador no pasa el segundo factor sólo con el código por correo; verifica con aplicación autenticadora (TOTP) o llave de acceso (passkey)**. **Zona sensible (autenticación):** cada decisión lleva escrito el vector que cierra o que deja abierto. La revisión de este plan queda provisional hasta que la confirme otra casa.

Este plan NO toca `vendor/`, no sube la versión de `muni-graneros/laravel-muni-mfa`, no agrega migraciones y no enciende nada: deja la exigencia lista detrás de un interruptor Pennant que **nace apagado**.

## Diagnóstico

### A. Quién es «administrador» en este repo

- Hay UN solo rol de administración: `App\Support\Roles::ADMINISTRADOR = 'administrador'` (`app/Support/Roles.php:22`). Es además el super administrador de Shield (`config/filament-shield.php:33-35`, `'name' => Roles::ADMINISTRADOR`). No existe un rol `super_admin` ni `admin` aparte. `User::canAccessPanel()` lo deja entrar siempre (`app/Models/User.php:186-200`) y su aterrizaje es `/admin` (`User::homePath()`, `app/Models/User.php:263-276`).
- Los demás roles (`operador`, `supervisor`, `jefatura`, `patrullero`, `app/Support/Roles.php:25-34`) quedan fuera de este plan.

### B. Qué ofrece el paquete `muni-graneros/laravel-muni-mfa` v1.25.2 (leído en `vendor/`, no de memoria)

Abreviatura: `P:` = `vendor/muni-graneros/laravel-muni-mfa/`.

- **Contrato de política, por cuenta:** `Muni\Mfa\Contratos\PoliticaDeMfa` con `metodosPermitidos(Authenticatable $usuario): array` y `metodoMinimo(Authenticatable $usuario): ?string` (`P:src/Contratos/PoliticaDeMfa.php:9-15`). La implementación de fábrica, `Muni\Mfa\Support\PoliticaMfa` (final, sin constructor), ignora a la cuenta y lee `config('muni-mfa.metodos_permitidos')` y `config('muni-mfa.metodo_minimo')` (`P:src/Support/PoliticaMfa.php:10-25`). Se registra con `bind` (`P:src/MuniMfaServiceProvider.php:66`) y `SelectorDeMetodos` la resuelve del contenedor en cada uso (`P:src/Support/SelectorDeMetodos.php:35`, `:87`): **un sistema puede reemplazarla sin tocar el paquete.** Los proveedores de paquetes se registran antes que los de la aplicación, así que un `bind` en `App\Providers\AppServiceProvider::register()` gana.
- **Fuerzas:** correo 1 (`P:src/Metodos/Email.php:19-22`), autenticador 2 (`P:src/Metodos/Totp.php:24-27`), passkey 3. Los códigos de recuperación heredan la del método fuerte registrado (`P:src/Metodos/Recuperacion.php:80-91`): con un mínimo `totp` siguen valiendo.
- **`metodoMinimo` filtra:** `SelectorDeMetodos::disponibles()` descarta lo que no llega al mínimo (`P:src/Support/SelectorDeMetodos.php:33-55`) y `elegir()` lanza `Illuminate\Auth\Access\AuthorizationException` (`:173-182`). La pantalla responde «El método MFA seleccionado no está permitido.» sin comparar nada (`P:src/Livewire/VerificarMfa.php:304-316`). **Con mínimo `totp` global, una cuenta que sólo tiene correo queda sin ningún método** y tampoco puede registrar uno, porque las rutas de registro exigen la sesión ya verificada (`P:routes/web.php:41-56`, `P:src/Http/Middleware/ExigirMfaVerificado.php:24-31`). Por eso el mínimo NO se sube en `config/muni-mfa.php:44` (`'metodo_minimo' => null`): se decide por cuenta.
- **`SelectorDeMetodos::tieneMetodoFuerte(Authenticatable $usuario): bool`** (`P:src/Support/SelectorDeMetodos.php:157-166`): passkey o autenticador registrados. No consulta la política (no hay recursión si la política lo llama).
- **Quitar métodos ya respeta la política**, bajo cerrojo y sobre la cuenta recién leída: `SelectorDeMetodos::seguiriaCumpliendoSin()` y `quitar()` (`:85-150`); lanza `Muni\Mfa\Support\BajaDeMetodoRechazada`.
- **El middleware `mfa`** es `Muni\Mfa\Http\Middleware\ExigirSegundoFactor` (`P:src/Http/Middleware/ExigirSegundoFactor.php:49-95`): con `muni-mfa.enabled` apagado deja pasar; sin la marca de sesión redirige a `mfa.verify`; con la marca deja pasar **sin mirar con qué método se ganó**. La marca es `MarcaDeVerificacion` (`P:src/Support/MarcaDeVerificacion.php:21-37`). No hay configuración, contrato ni callback para «después de verificar, exigir algo más»: `muni-mfa.destino` (`DestinoTrasVerificar`) sólo decide a dónde se va una vez, no vigila las peticiones siguientes. **La inscripción obligada tiene que ser un middleware de la aplicación.**
- **Pantalla de inscripción del paquete:** ruta `mfa.metodos` (`GET /mfa/metodos`, componente `Muni\Mfa\Livewire\MetodosDeVerificacion`, `P:routes/web.php:41-43`). Exige la marca en la ruta y en cada actualización (`P:src/Livewire/MetodosDeVerificacion.php:103-106`). Al registrar el primer método fuerte emite sola los códigos de recuperación (`:215-224`). La variante `mfa.respaldo` dice «Es opcional.» (`P:resources/views/metodos-de-verificacion.blade.php:21-24`): no sirve para una exigencia. La vista no tiene ningún gancho para un texto del sistema.
- **Rescate:** `php artisan panel:codigo-de-rescate {correo}` emite un código que se escribe con el método `email` (`P:src/Livewire/VerificarMfa.php:378-388`, `:461`). `CodigoPendiente::esDeRescate(Model $usuario): bool` (`P:src/Support/CodigoPendiente.php:102-105`) dice si hay uno vigente. En 1.25.2 el rescate NO quita los métodos de la cuenta. **Con un mínimo fuerte, el código de rescate no entraría** (la comprobación de método va antes): hay que reabrir el correo mientras hay un rescate vigente.
- **Livewire:** las acciones del panel viajan por el punto de actualización de Livewire, que sólo reaplica los middleware «persistentes» presentes en la ruta original (`vendor/livewire/livewire/src/Mechanisms/PersistentMiddleware/PersistentMiddleware.php:100-182`). El paquete registra el suyo (`P:src/MuniMfaServiceProvider.php:163`); el de la aplicación hay que registrarlo igual (`app/Providers/AppServiceProvider.php:889-892`).

### C. Cómo está cableado hoy en la aplicación

- `'mfa'` aparece en **diez** pilas de middleware, todas de la aplicación: `app/Providers/Filament/AdminPanelProvider.php:481` (`authMiddleware` del panel), `routes/consola.php:74`, `routes/api.php:31`, `routes/web.php:222`, `:227`, `:241`, `:246`, `:254`, `:284` y `bootstrap/app.php:136` (`/broadcasting/auth`).
- Tres candados fijan que el alias `mfa` sea la clase del paquete (`tests/Feature/MfaDelPaqueteTest.php:58`, `tests/Feature/MfaSinCopiaPropiaTest.php:96`, `tests/Feature/PantallaDelPatrulleroEnLaWebTest.php:80`) y `MfaSinCopiaPropiaTest.php:38`, `:81` prohíbe una clase `App\Http\Middleware\ExigirSegundoFactor`. **El alias `mfa` no se toca ni se envuelve**: la exigencia nueva va en un middleware aparte, con otro nombre.
- El patrón del interruptor administrable está en esta rama: `config/features.php:112-121` (`segundo-factor-de-terreno`), `app/Support/Interruptores/InterruptoresAdministrables.php:33-39`, `app/Support/Interruptores/CambiadorDeInterruptores.php:31-71` (sólo administrador, motivo, traza en `activity('interruptores')` con `properties.clave` y `properties.valor_nuevo`). El comando `php artisan feature` deja la misma traza (`app/Console/Commands/FeatureCommand.php:83-94`). Candados de la lista: `tests/Feature/CambiadorDeInterruptoresTest.php:29`, `:48-49`, `:61` y `tests/Feature/InterruptoresDelSistemaPaginaTest.php:104-113`. `tests/Feature/InterruptoresDeFeaturesTest.php:50-73` exige que el nombre de toda feature aparezca entre comillas en `app/`, `resources/` o `routes/`.
- `phpunit.xml:54` fuerza `MFA_ENABLED=false`: cada test que ejerce el segundo factor lo enciende con `config()->set('muni-mfa.enabled', true)`.
- El rescate y el candado del último administrador: `tests/Feature/RescateDelSegundoFactorTest.php` y `app/Support/UltimoAdministrador.php:29-53` (`tests/Feature/UltimoAdministradorProtegidoTest.php`). Este plan no cambia ninguno de los dos.
- El aviso arriba de cada página del panel se arma en `app/Providers/Filament/AdminPanelProvider.php:423-426` (`PanelsRenderHook::PAGE_START`, parciales `aviso-cola-caida` y `aviso-alerta-tecnica`); el segundo (`resources/views/partials/aviso-alerta-tecnica.blade.php`) es el modelo del aviso nuevo.
- `tests/Feature/DocumentacionAlDiaTest.php:176-198` exige que toda variable que lee `config/` esté nombrada en `.env.example`, y `:291-311` que el número de `README.md:54` («4820+ pruebas») no supere las pruebas reales ni quede más de 100 por debajo. En `c06b9374` hay **4904** declaraciones (`grep -rhE "^\s*(it|test)\(" tests/Feature tests/Unit --include=*.php | wc -l`): con las de este plan el README queda vencido y **hay que subirlo** (Tarea 4).

### D. Decisiones de este plan, con su vector

1. **Dos piezas, porque cierran cosas distintas.**
   - **La política** (`App\Support\Acceso\PoliticaDeMetodos`, reemplaza el `bind` del paquete): para una cuenta de administrador que YA tiene autenticador o passkey, el mínimo es `totp`. Efecto: el correo desaparece de sus métodos y un código de correo válido no la abre. **Vector que cierra:** quien tiene la contraseña y el buzón de un administrador inscrito ya no entra. Es la única pieza que es una frontera de seguridad, y rige en TODAS las superficies (panel, consola, descargas, canales), porque vive en el selector de métodos y no en una ruta.
   - **La inscripción obligada** (`App\Http\Middleware\ExigirMetodoFuerte`, alias `mfa.fuerte`): un administrador que todavía NO tiene método fuerte entra con el correo y, vencido el plazo, sólo llega a `mfa.metodos`. **Vector que NO cierra, y se dice:** quien tiene la contraseña y el buzón de un administrador sin inscribir puede inscribir su propio autenticador. No es peor que hoy (hoy entra directo), pero mientras la cuenta no se inscriba, la exigencia no la protege. Por eso el runbook pide inscribir a los administradores ANTES de encender.
2. **La exigencia se decide por cuenta, no con `metodo_minimo` global** (B): el mínimo se devuelve sólo si la cuenta ya lo cumple. Nadie queda sin método. Si `config('muni-mfa.metodo_minimo')` tuviera un valor, manda ese (no se afloja lo que el sistema ya exigiera).
3. **El rescate sigue abriendo:** mientras `CodigoPendiente::esDeRescate()` sea cierto, la política no sube el mínimo y el método `email` vuelve a estar disponible. **Vector:** con un rescate vigente el único código de correo que existe ES el de rescate (el paquete no deja pisarlo, `P:src/Livewire/VerificarMfa.php:249-258`), lo emite alguien con consola en el servidor, rota la contraseña, corta las sesiones, dura 5 minutos y aguanta 3 fallos (`config/muni-mfa.php:116`). No reabre el correo corriente.
4. **Los códigos de recuperación siguen valiendo** sin tocar nada: heredan la fuerza del método registrado (B). Un administrador no puede quitarse su único método fuerte (`SelectorDeMetodos::quitar()` evalúa esta misma política).
5. **El plazo de gracia es global y sin migración:** se cuenta desde el último ENCENDIDO del interruptor, leído de la traza que ya dejan el panel y la consola (`activity('interruptores')`). `seguridad.metodo_fuerte_gracia_dias` (variable `MFA_FUERTE_GRACIA_DIAS`, por omisión 14; 0 = sin plazo). Dentro del plazo el administrador sin método fuerte usa el panel y ve un aviso con los días que quedan; fuera del plazo queda obligado. **Sin traza de encendido no hay plazo** (falla cerrado: obligado). Variante respecto del diseño (que proponía una columna por cuenta): no agrega datos personales ni una migración que tendría que estar aplicada antes de desplegar. Consecuencias que se aceptan y se documentan: quien asciende a administrador después del plazo queda obligado en su primer ingreso (no queda afuera: entra a inscribir), y apagar y volver a encender reinicia el plazo (acción sólo de administrador, con motivo y traza).
6. **«Obligado» nunca es «afuera».** El administrador obligado puede: abrir `mfa.metodos` y las rutas de registro de passkey (no llevan `mfa.fuerte`), y cerrar sesión (`filament.*.auth.logout` y `salir` quedan exentas). Todo lo demás que lleve `mfa` lo devuelve a `mfa.metodos`.
7. **`mfa.fuerte` va en las diez pilas donde hoy va `mfa`** y persistente en Livewire. Un candado nuevo recorre las rutas y exige que toda ruta con `mfa` lleve `mfa.fuerte`. Excepciones declaradas, que NO se cubren: la subida y la previsualización temporal de Livewire (`livewire.upload-file`, `livewire.preview-file`) y el grupo `filament.actions`, a los que el paquete les agrega `mfa` por su cuenta. **Vector:** son subpeticiones de una página del panel a la que el administrador obligado no llega; y por la decisión 1, la inscripción obligada no es la frontera de seguridad.
8. **El orden entre `mfa` y `mfa.fuerte` no importa:** `mfa.fuerte` sólo actúa con la marca de sesión presente (`MarcaDeVerificacion::estaVerificada()`); sin ella deja pasar y es `mfa` quien manda a verificar. Una petición con token personal (app de terreno) no tiene marca: no cambia.
9. **Con `muni-mfa.enabled` apagado no se exige nada:** sin segundo factor nadie tiene la marca y `mfa.metodos` respondería 403; desviar ahí encerraría a la persona.
10. **El interruptor se administra desde «Interruptores del sistema»** (mismo patrón de `segundo-factor-de-terreno`). El texto de la casilla de confirmación (`avisoLegal`) obliga a confirmar que quien enciende y al menos otro administrador ya tienen método fuerte. Un administrador obligado no llega a esa página: no puede apagarlo para saltarse la inscripción. La salida de emergencia es la consola del servidor.
11. **Sesiones abiertas:** encender no cierra ninguna sesión. La que ya estaba verificada sigue hasta su vencimiento; al próximo ingreso rige la política.

### Cómo se construye y se verifica (vale para todas las tareas)

- Una sola terminal, en la raíz del worktree de la rama nueva. Definir una vez:
  ```bash
  S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts
  ```
- PHP: los tests se corren SIEMPRE con `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <archivos>` (MariaDB y Redis efímeros). Nunca `php artisan test` directo. El worktree necesita su `vendor/` (el mismo `composer.lock` de `<<BASE>>`).
- Cada verificación se registra con `bash "$S/verificar.sh" mfa-fuerte-administradores <N|final> [--rojo] '<comando>'`, uno por uno y en primer plano. El `--rojo` va ANTES de escribir el código de la tarea.
- Los tests de este plan se copian TAL CUAL. **No se ensayaron**: este plan se escribió sin levantar contenedores ni correr suites (sólo `php -l` de cada bloque PHP). Si un test falla por un detalle del test que contradice el código real de `<<BASE>>` (una firma, un nombre de ruta, un texto), se escribe `.superpowers/minimax/mfa-fuerte-administradores/bloqueo.md` con el error literal; no se edita el test para que pase ni se le quita una afirmación.
- No se lee ni se modifica `.env`. No se toca nada bajo `vendor/`, ni el arnés (la skill, `verificar.sh`, `seg-test.sh`). No se usa `git fetch`, `rebase`, `reset` ni `stash`. Nunca `->skip()` ni `->todo()`.
- Commits: uno por tarea, mensaje en español en Conventional Commits, sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»), con `git commit --only -- <rutas>`. Los archivos NUEVOS necesitan antes un `git add -- <esas rutas>` acotado.
- Los textos del panel van en español con «tú» (`tests/Feature/Panel/TextosDelPanelEnTuteoTest.php`).
- Si `./vendor/bin/pint --test` marca SÓLO formato en un archivo de este plan (espacios, orden de imports), se corrige con `./vendor/bin/pint <ese archivo>` antes del commit de la tarea. Eso no es editar un test: pint no cambia afirmaciones. Si pint cambiara algo más que formato, se escribe `bloqueo.md`.
- Si algo del plan resulta imposible, se escribe `.superpowers/minimax/mfa-fuerte-administradores/bloqueo.md` con el error literal y se detiene esa tarea.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Razón: el punto de extensión ya es una Strategy que trae el paquete (`PoliticaDeMfa`, resuelta del contenedor) y este plan sólo registra otra implementación, que delega en la de fábrica y agrega una regla. Lo propio son tres clases sin jerarquía: la regla (`MetodoFuerteParaAdministradores`, un servicio sin estado), la política que la consulta y un middleware. Los cuatro estados de la regla (`no-aplica`, `cumple`, `en-gracia`, `obligado`) son el resultado de una función pura sobre la cuenta y la fecha, no objetos con comportamiento: un State sería ceremonia.

## Tarea 1: el interruptor, la regla y la política de métodos (el correo deja de abrir a un administrador con método fuerte)

**Archivos:**

- Nuevo: `tests/Feature/MetodoFuerte/PoliticaDeMetodosTest.php`
- Nuevo: `app/Support/Acceso/MetodoFuerteParaAdministradores.php`
- Nuevo: `app/Support/Acceso/PoliticaDeMetodos.php`
- Modificar: `config/features.php` (una entrada)
- Modificar: `config/seguridad.php` (una clave)
- Modificar: `.env.example` (una variable comentada)
- Modificar: `app/Support/Interruptores/InterruptoresAdministrables.php` (una entrada)
- Modificar: `app/Providers/AppServiceProvider.php` (un `bind` en `register()` y dos `use`)
- Modificar: `tests/Feature/CambiadorDeInterruptoresTest.php` (tres lugares) y `tests/Feature/InterruptoresDelSistemaPaginaTest.php` (un caso)

**Contrato:**

- `MetodoFuerteParaAdministradores::INTERRUPTOR = 'metodo-fuerte-para-administradores'`; estados `NO_APLICA = 'no-aplica'`, `CUMPLE = 'cumple'`, `EN_GRACIA = 'en-gracia'`, `OBLIGADO = 'obligado'`.
- `alcanza(Authenticatable $usuario): bool` — es un `User`, tiene el rol `administrador` y el interruptor está encendido (en ese orden: el rol primero, para no consultar Pennant por cada cuenta que no es administradora).
- `tieneMetodoFuerte(Authenticatable $usuario): bool` — delega en `SelectorDeMetodos::tieneMetodoFuerte()`.
- `estado(Authenticatable $usuario): string` — uno de los cuatro estados.
- `diasDeGraciaRestantes(): int` — 0 si no hay plazo, si venció o si no hay traza de encendido; si no, los días que quedan redondeados hacia arriba.
- `static diasDeGracia(): int` — `seguridad.metodo_fuerte_gracia_dias`, nunca negativo.
- `PoliticaDeMetodos implements Muni\Mfa\Contratos\PoliticaDeMfa`, con `MINIMO_FUERTE = 'totp'`.

**Paso 1 — el test, completo (crear `tests/Feature/MetodoFuerte/PoliticaDeMetodosTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Acceso\MetodoFuerteParaAdministradores;
use App\Support\Acceso\PoliticaDeMetodos;
use App\Support\Interruptores\CambiadorDeInterruptores;
use App\Support\Interruptores\InterruptoresAdministrables;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Auth\Access\AuthorizationException;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use Laravel\Pennant\Feature;
use Livewire\Livewire;
use Muni\Mfa\Contratos\MetodoMfa;
use Muni\Mfa\Contratos\PoliticaDeMfa;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Livewire\VerificarMfa;
use Muni\Mfa\Metodos\Totp;
use Muni\Mfa\Support\BajaDeMetodoRechazada;
use Muni\Mfa\Support\CodigoPendiente;
use Muni\Mfa\Support\CodigosDeRecuperacion;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Muni\Mfa\Support\SelectorDeMetodos;

uses(RefreshDatabase::class);

/*
 * Método fuerte para administradores, primera mitad: la POLÍTICA.
 *
 * Con el interruptor `metodo-fuerte-para-administradores` encendido, una
 * cuenta de administrador que ya tiene aplicación autenticadora o passkey deja
 * de poder verificar con el código por correo. Es la pieza que de verdad
 * cierra algo: quien tenga su contraseña y su buzón ya no entra.
 *
 * Lo que este archivo cobra: que apagado nada cambia, que la regla alcanza
 * sólo al rol administrador, que quien todavía no tiene método fuerte NO queda
 * sin ninguno (sigue con el correo), que los códigos de recuperación y el
 * rescate siguen abriendo, y que el plazo de gracia se cuenta desde el
 * encendido.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    config()->set('muni-mfa.enabled', true);
    config()->set('muni-mfa.show_code', false);
    config()->set('seguridad.limitar_intentos', false);
    config()->set('seguridad.metodo_fuerte_gracia_dias', 14);
    Notification::fake();

    $this->cuenta = function (string $rol, bool $conAutenticador = false): User {
        $usuario = User::factory()->create();
        $usuario->assignRole($rol);

        if ($conAutenticador) {
            $usuario->forceFill(['app_authentication_secret' => app(Totp::class)->nuevoSecreto()])->save();
        }

        return $usuario;
    };

    /** @return list<string> */
    $this->metodos = fn (User $usuario): array => array_values(array_map(
        static fn (MetodoMfa $metodo): string => $metodo->id(),
        app(SelectorDeMetodos::class)->disponibles($usuario),
    ));

    $this->conPasskey = function (User $usuario): User {
        DB::table('passkeys')->insert([
            'authenticatable_id' => $usuario->id,
            'name' => 'Llave de prueba',
            'credential_id' => 'credencial-de-prueba-'.$usuario->id,
            'data' => '{}',
            'created_at' => now(),
            'updated_at' => now(),
        ]);

        return $usuario;
    };

    // El encendido real, el del panel: deja la traza de la que sale el plazo.
    $this->encenderDesdeElPanel = function (): void {
        // Fecha fija y lejos de un cambio de hora (en Chile son en abril y en
        // septiembre): un día de 23 o 25 horas dentro del plazo movería en uno
        // la cuenta de días según la fecha en que corra la suite.
        $this->travelTo(Carbon::parse('2026-06-01 10:00:00'));

        $quien = ($this->cuenta)(Roles::ADMINISTRADOR, true);

        (new CambiadorDeInterruptores)->cambiar(
            MetodoFuerteParaAdministradores::INTERRUPTOR,
            true,
            'Acuerdo de la Dirección de Seguridad Pública',
            $quien,
        );
    };
});

it('el interruptor nace apagado y es administrable desde el panel', function () {
    expect(config('features.metodo-fuerte-para-administradores'))->toBeFalse()
        ->and(Feature::active(MetodoFuerteParaAdministradores::INTERRUPTOR))->toBeFalse()
        ->and(InterruptoresAdministrables::buscar(MetodoFuerteParaAdministradores::INTERRUPTOR))->not->toBeNull();
});

it('la política de métodos que corre es la de este sistema, no la de fábrica', function () {
    expect(app(PoliticaDeMfa::class))->toBeInstanceOf(PoliticaDeMetodos::class);
});

it('apagado, el administrador con aplicación autenticadora conserva el código por correo', function () {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);

    expect(($this->metodos)($admin))->toBe(['totp', 'email'])
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($admin))->toBeNull();
});

it('encendido, al administrador con aplicación autenticadora ya no se le ofrece el correo', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);

    expect(($this->metodos)($admin))->toBe(['totp'])
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($admin))->toBe('totp');

    expect(fn () => app(SelectorDeMetodos::class)->elegir($admin, 'email'))
        ->toThrow(AuthorizationException::class);
});

it('encendido, al administrador con passkey tampoco se le ofrece el correo', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->conPasskey)(($this->cuenta)(Roles::ADMINISTRADOR));

    expect(($this->metodos)($admin))->toBe(['passkey']);
});

it('encendido, el administrador que todavía no tiene método fuerte no queda sin ninguno: sigue con el correo', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);

    expect(($this->metodos)($admin))->toBe(['email'])
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($admin))->toBeNull();
});

it('encendido, los demás roles no cambian aunque tengan aplicación autenticadora', function (string $rol) {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $usuario = ($this->cuenta)($rol, true);

    expect(($this->metodos)($usuario))->toBe(['totp', 'email'])
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($usuario))->toBeNull()
        ->and(app(MetodoFuerteParaAdministradores::class)->estado($usuario))->toBe(MetodoFuerteParaAdministradores::NO_APLICA);
})->with([Roles::OPERADOR, Roles::SUPERVISOR, Roles::JEFATURA, Roles::PATRULLERO]);

it('encendido, un código por correo VÁLIDO no abre la sesión de un administrador con aplicación autenticadora', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    $codigo = CodigoPendiente::generar($admin);

    $this->actingAs($admin);

    Livewire::actingAs($admin)->test(VerificarMfa::class)
        ->assertSet('metodo', 'totp')
        ->set('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasErrors(['code']);

    expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();
    Notification::assertNothingSent();
});

it('encendido, los códigos de recuperación siguen valiendo como respaldo', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    $codigos = app(CodigosDeRecuperacion::class)->generar($admin, 2);

    expect(($this->metodos)($admin))->toBe(['totp', 'recuperacion']);

    $this->actingAs($admin);

    Livewire::actingAs($admin)->test(VerificarMfa::class)
        ->set('metodo', 'recuperacion')
        ->set('code', $codigos[0])
        ->call('verificar')
        ->assertHasNoErrors()
        ->assertRedirect();

    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue();
});

it('encendido, un administrador no puede quitarse su único método fuerte', function () {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);

    expect(app(SelectorDeMetodos::class)->seguiriaCumpliendoSin($admin, 'totp'))->toBeTrue();

    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);

    expect(app(SelectorDeMetodos::class)->seguiriaCumpliendoSin($admin, 'totp'))->toBeFalse();

    expect(fn () => app(Totp::class)->quitar($admin))->toThrow(BajaDeMetodoRechazada::class);

    expect(DB::table('users')->where('id', $admin->id)->value('app_authentication_secret'))->not->toBeNull();
});

it('encendido, con una passkey además sí puede quitar la aplicación autenticadora', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->conPasskey)(($this->cuenta)(Roles::ADMINISTRADOR, true));

    expect(app(SelectorDeMetodos::class)->seguiriaCumpliendoSin($admin, 'totp'))->toBeTrue();
});

/*
 * El rescate (`panel:codigo-de-rescate`) entrega un código que se escribe con
 * el método «correo». Si la política lo cerrara, un administrador que perdió
 * el teléfono no tendría salida. Mientras hay un rescate vigente el correo se
 * reabre: el único código de correo que existe en ese momento es el de rescate.
 */
it('encendido, el código de rescate de la consola sigue abriendo a un administrador con aplicación autenticadora', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);

    expect(Artisan::call('panel:codigo-de-rescate', ['correo' => $admin->email, '--force' => true]))->toBe(0);
    expect(preg_match('/^\s*(\d{6})\s*$/m', Artisan::output(), $coincidencia))->toBe(1, 'el comando no imprimió un código de seis dígitos');
    $codigo = $coincidencia[1];

    // La persona entra con la contraseña temporal DESPUÉS del rescate (mismo
    // armado que RescateDelSegundoFactorTest).
    $this->travel(2)->seconds();
    session()->put(CerrarSesionesRevocadas::CLAVE_INGRESO, CerrarSesionesRevocadas::microsegundos(now()));
    $cuenta = $admin->fresh();
    $this->actingAs($cuenta);
    session()->put('password_hash_'.config('auth.defaults.guard'), $cuenta->getAuthPassword());

    expect(($this->metodos)($cuenta))->toBe(['totp', 'email']);

    Livewire::actingAs($cuenta)->test(VerificarMfa::class)
        ->set('metodo', 'email')
        ->set('code', $codigo)
        ->call('verificar')
        ->assertHasNoErrors()
        ->assertRedirect();

    expect(MarcaDeVerificacion::estaVerificada())->toBeTrue();

    // Usado el rescate, el correo vuelve a cerrarse.
    expect(($this->metodos)($cuenta->fresh()))->toBe(['totp']);
});

it('un mínimo fijado en la configuración del paquete manda sobre la regla', function () {
    config()->set('muni-mfa.metodo_minimo', 'passkey');
    $operador = ($this->cuenta)(Roles::OPERADOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);

    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);

    expect(app(PoliticaDeMfa::class)->metodoMinimo($operador))->toBe('passkey')
        ->and(app(PoliticaDeMfa::class)->metodoMinimo($admin))->toBe('passkey');
});

it('los métodos permitidos siguen saliendo de la configuración del paquete', function () {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);

    expect(app(PoliticaDeMfa::class)->metodosPermitidos($admin))->toBe(['passkey', 'totp', 'email', 'recuperacion']);
});

it('el estado de la regla: no aplica apagado, cumple con método fuerte y obliga sin él', function () {
    $sinMetodo = ($this->cuenta)(Roles::ADMINISTRADOR);
    $conMetodo = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    $regla = app(MetodoFuerteParaAdministradores::class);

    expect($regla->estado($sinMetodo))->toBe(MetodoFuerteParaAdministradores::NO_APLICA)
        ->and($regla->estado($conMetodo))->toBe(MetodoFuerteParaAdministradores::NO_APLICA);

    // Encendido sin pasar por el panel ni por la consola: no hay traza de
    // encendido, así que no hay plazo (falla cerrado).
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);

    expect($regla->estado($conMetodo))->toBe(MetodoFuerteParaAdministradores::CUMPLE)
        ->and($regla->estado($sinMetodo))->toBe(MetodoFuerteParaAdministradores::OBLIGADO)
        ->and($regla->diasDeGraciaRestantes())->toBe(0);
});

it('el plazo de gracia se cuenta desde que se encendió el interruptor', function () {
    ($this->encenderDesdeElPanel)();
    $sinMetodo = ($this->cuenta)(Roles::ADMINISTRADOR);
    $regla = app(MetodoFuerteParaAdministradores::class);

    expect($regla->estado($sinMetodo))->toBe(MetodoFuerteParaAdministradores::EN_GRACIA)
        ->and($regla->diasDeGraciaRestantes())->toBe(14);

    $this->travel(13)->days();

    expect($regla->estado($sinMetodo))->toBe(MetodoFuerteParaAdministradores::EN_GRACIA)
        ->and($regla->diasDeGraciaRestantes())->toBe(1);

    $this->travel(2)->days();

    expect($regla->estado($sinMetodo))->toBe(MetodoFuerteParaAdministradores::OBLIGADO)
        ->and($regla->diasDeGraciaRestantes())->toBe(0);
});

it('con el plazo en cero se exige desde el encendido', function () {
    config()->set('seguridad.metodo_fuerte_gracia_dias', 0);
    ($this->encenderDesdeElPanel)();
    $sinMetodo = ($this->cuenta)(Roles::ADMINISTRADOR);

    expect(app(MetodoFuerteParaAdministradores::class)->estado($sinMetodo))->toBe(MetodoFuerteParaAdministradores::OBLIGADO);
});

it('apagar y volver a encender empieza el plazo de nuevo, y apagado no hay plazo que contar', function () {
    ($this->encenderDesdeElPanel)();
    $this->travel(20)->days();

    $quien = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    $cambiador = new CambiadorDeInterruptores;
    $regla = app(MetodoFuerteParaAdministradores::class);

    $cambiador->cambiar(MetodoFuerteParaAdministradores::INTERRUPTOR, false, 'Vuelta atrás acordada con la Dirección', $quien);

    expect($regla->diasDeGraciaRestantes())->toBe(0);

    $cambiador->cambiar(MetodoFuerteParaAdministradores::INTERRUPTOR, true, 'Se retoma la exigencia acordada', $quien);

    expect($regla->diasDeGraciaRestantes())->toBe(14);
});

it('el plazo sale de la configuración, y un valor negativo vale cero', function () {
    expect((require base_path('config/seguridad.php'))['metodo_fuerte_gracia_dias'])->toBe(14);

    config()->set('seguridad.metodo_fuerte_gracia_dias', 30);
    expect(MetodoFuerteParaAdministradores::diasDeGracia())->toBe(30);

    config()->set('seguridad.metodo_fuerte_gracia_dias', -5);
    expect(MetodoFuerteParaAdministradores::diasDeGracia())->toBe(0);
});

it('Octane: la regla y la política no guardan estado estático entre peticiones', function () {
    foreach ([MetodoFuerteParaAdministradores::class, PoliticaDeMetodos::class] as $clase) {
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
bash "$S/verificar.sh" mfa-fuerte-administradores 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MetodoFuerte/PoliticaDeMetodosTest.php'
```

Esperado: falla (las clases no existen).

**Paso 3 — `config/features.php`:** agregar al final del arreglo, después de la entrada `'segundo-factor-de-terreno' => false,`:

```php
    // Método fuerte del segundo factor para las cuentas de administrador.
    // Nace APAGADO: apagado, el código por correo basta, como siempre.
    // Encendido, un administrador que ya tiene aplicación autenticadora o
    // passkey deja de poder verificar con el correo, y el que todavía no tiene
    // ninguna entra con el correo y, pasado el plazo de gracia
    // (`seguridad.metodo_fuerte_gracia_dias`, contado desde el encendido),
    // sólo para registrar una. Los códigos de recuperación y
    // `panel:codigo-de-rescate` siguen abriendo. NO se enciende antes de que
    // los administradores hayan registrado su método (docs/DESPLIEGUE.md,
    // «Método fuerte para administradores»). Se administra desde el panel
    // («Interruptores del sistema»). Ver
    // App\Support\Acceso\MetodoFuerteParaAdministradores.
    'metodo-fuerte-para-administradores' => false,
```

**Paso 4 — `config/seguridad.php`:** agregar dentro del arreglo, después de la entrada `'recuperaciones_por_hora' => VariableDeEntorno::entero(env('SEGURIDAD_RECUPERACIONES_POR_HORA'), 3),` y antes del `];` final:

```php

    // Método fuerte para administradores (interruptor Pennant
    // `metodo-fuerte-para-administradores`): días, contados desde que se
    // encendió el interruptor, en que un administrador que todavía no registró
    // aplicación autenticadora ni passkey puede seguir usando el panel, con un
    // aviso. Pasado el plazo entra con el código por correo sólo para
    // registrar un método. 0 = sin plazo: se exige desde el encendido. La
    // variable vacía vale como ausente (14), no como 0.
    'metodo_fuerte_gracia_dias' => VariableDeEntorno::entero(env('MFA_FUERTE_GRACIA_DIAS'), 14),
```

**Paso 5 — `.env.example`:** inmediatamente DESPUÉS de la línea `# MFA_OFRECER_RESPALDO=true`, agregar estas cuatro líneas (las cuatro empiezan con `#`: la variable queda comentada):

```
# Método fuerte para administradores (interruptor del panel, nace apagado): días
# de plazo, desde el encendido, para que cada administrador registre aplicación
# autenticadora o passkey. 0 = sin plazo. Vacía o ausente = 14.
# MFA_FUERTE_GRACIA_DIAS=14
```

**Paso 6 — `app/Support/Interruptores/InterruptoresAdministrables.php`:** dentro de `$interruptores = [ ... ]`, después de la entrada de `segundo-factor-de-terreno`:

```php
            new InterruptorAdministrable(
                clave: 'metodo-fuerte-para-administradores',
                nombre: 'Método fuerte para administradores',
                descripcion: 'Exige a las cuentas de administrador verificar su ingreso con una aplicación autenticadora o una passkey. Quien ya tiene una deja de poder entrar con el código por correo. Quien todavía no tiene ninguna entra con el código por correo y, pasado el plazo, solo para registrar una. Apagado, el código por correo basta.',
                avisoLegal: 'Confirma que tú y al menos otro administrador ya registraron una aplicación autenticadora o una passkey y guardaron sus códigos de recuperación. Pasado el plazo, quien no lo haya hecho tendrá que registrar una antes de usar el panel.',
                consecuenciaAlApagar: 'Los administradores vuelven a poder entrar solo con el código por correo. Los métodos ya registrados se conservan. Si se vuelve a encender, el plazo empieza de nuevo.',
            ),
```

No se toca nada más de ese archivo. `avisoLegal` es el texto de la casilla que el panel obliga a marcar al ENCENDER (`InterruptorAdministrable.php:10-11`): acá se usa para que nadie lo encienda sin confirmar que hay dos administradores con método fuerte.

**Paso 7 — `app/Support/Acceso/MetodoFuerteParaAdministradores.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Acceso;

use App\Models\User;
use App\Support\Roles;
use Carbon\CarbonImmutable;
use Illuminate\Contracts\Auth\Authenticatable;
use Laravel\Pennant\Feature;
use Muni\Mfa\Support\SelectorDeMetodos;
use Spatie\Activitylog\Models\Activity;

/**
 * La regla «un administrador verifica con un método fuerte».
 *
 * Con el interruptor `metodo-fuerte-para-administradores` encendido, una cuenta
 * con el rol administrador tiene que verificar su ingreso con aplicación
 * autenticadora o passkey; el código por correo no le basta. Esta clase sólo
 * RESPONDE en qué estado está cada cuenta; quienes actúan son dos:
 *
 * - `PoliticaDeMetodos`: a quien ya tiene método fuerte le quita el correo;
 * - `App\Http\Middleware\ExigirMetodoFuerte`: a quien todavía no lo tiene,
 *   vencido el plazo, lo manda a registrarlo.
 *
 * El plazo de gracia es GLOBAL: se cuenta desde el último encendido del
 * interruptor, que queda en `activity('interruptores')` lo encienda el panel
 * (`CambiadorDeInterruptores`) o la consola (`php artisan feature`). No se
 * guarda nada por persona (Ley 21.719: minimización) y no hay migración. Sin
 * traza de encendido no hay plazo: se exige de inmediato (falla cerrado).
 *
 * Sin estado: bajo Octane se resuelve en cada uso.
 */
final class MetodoFuerteParaAdministradores
{
    public const INTERRUPTOR = 'metodo-fuerte-para-administradores';

    /** La regla no alcanza a la cuenta: apagada, u otro rol. */
    public const NO_APLICA = 'no-aplica';

    /** Ya tiene aplicación autenticadora o passkey. */
    public const CUMPLE = 'cumple';

    /** No tiene método fuerte y todavía corre el plazo: usa el panel, con aviso. */
    public const EN_GRACIA = 'en-gracia';

    /** No tiene método fuerte y el plazo venció: sólo puede registrarlo. */
    public const OBLIGADO = 'obligado';

    /** El canal donde el panel y la consola dejan cada cambio de interruptor. */
    private const LOG_DE_INTERRUPTORES = 'interruptores';

    /**
     * Si la regla alcanza a esta cuenta. El rol va primero: así las cuentas que
     * no son administradoras no cuestan una consulta a Pennant.
     */
    public function alcanza(Authenticatable $usuario): bool
    {
        return $usuario instanceof User
            && $usuario->hasRole(Roles::ADMINISTRADOR)
            && Feature::active(self::INTERRUPTOR);
    }

    /** Aplicación autenticadora o passkey registradas (lo dice el paquete). */
    public function tieneMetodoFuerte(Authenticatable $usuario): bool
    {
        return app(SelectorDeMetodos::class)->tieneMetodoFuerte($usuario);
    }

    public function estado(Authenticatable $usuario): string
    {
        if (! $this->alcanza($usuario)) {
            return self::NO_APLICA;
        }

        if ($this->tieneMetodoFuerte($usuario)) {
            return self::CUMPLE;
        }

        return $this->diasDeGraciaRestantes() > 0 ? self::EN_GRACIA : self::OBLIGADO;
    }

    /**
     * Días que quedan del plazo, redondeados hacia arriba (un minuto de plazo
     * es «1 día»). 0 = no hay plazo, venció, o no se sabe cuándo se encendió.
     */
    public function diasDeGraciaRestantes(): int
    {
        $dias = self::diasDeGracia();

        if ($dias === 0) {
            return 0;
        }

        $desde = $this->encendidoDesde();

        if ($desde === null) {
            return 0;
        }

        $segundos = $desde->addDays($dias)->getTimestamp() - now()->getTimestamp();

        return $segundos > 0 ? (int) ceil($segundos / 86400) : 0;
    }

    /** El plazo configurado, nunca negativo. */
    public static function diasDeGracia(): int
    {
        $dias = config('seguridad.metodo_fuerte_gracia_dias', 14);

        return max(0, is_numeric($dias) ? (int) $dias : 14);
    }

    /**
     * Cuándo se encendió por última vez, o null si el último cambio registrado
     * no es un encendido (o no hay ninguno). Una consulta sobre el canal
     * `interruptores`, igual que `CambiadorDeInterruptores::ultimoCambio()`.
     */
    private function encendidoDesde(): ?CarbonImmutable
    {
        $ultimo = Activity::query()
            ->where('log_name', self::LOG_DE_INTERRUPTORES)
            ->where('properties->clave', self::INTERRUPTOR)
            ->latest('id')
            ->first();

        if ($ultimo === null || $ultimo->created_at === null) {
            return null;
        }

        if ($ultimo->properties?->get('valor_nuevo') !== true) {
            return null;
        }

        return $ultimo->created_at->toImmutable();
    }
}
```

**Paso 8 — `app/Support/Acceso/PoliticaDeMetodos.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Support\Acceso;

use Illuminate\Contracts\Auth\Authenticatable;
use Illuminate\Database\Eloquent\Model;
use Muni\Mfa\Contratos\PoliticaDeMfa;
use Muni\Mfa\Support\CodigoPendiente;
use Muni\Mfa\Support\PoliticaMfa;

/**
 * La política de métodos del segundo factor de este sistema.
 *
 * Es la de fábrica del paquete (`PoliticaMfa`, que lee `config/muni-mfa.php`)
 * más UNA regla: una cuenta de administrador que ya tiene aplicación
 * autenticadora o passkey tiene `totp` como método mínimo. Con eso el paquete
 * deja de ofrecerle el código por correo y rechaza un código de correo aunque
 * sea válido (`SelectorDeMetodos::disponibles()` y `elegir()`), en todas las
 * superficies. Los códigos de recuperación siguen valiendo: heredan la fuerza
 * del método registrado.
 *
 * Lo que NO hace, a propósito:
 *
 * - No sube el mínimo a quien todavía no tiene método fuerte: quedaría sin
 *   ningún método y sin poder registrar uno. A esa cuenta la conduce
 *   `App\Http\Middleware\ExigirMetodoFuerte`.
 * - No sube el mínimo mientras hay un código de RESCATE vigente
 *   (`panel:codigo-de-rescate`): ese código se escribe con el método «correo»
 *   y es la salida de quien perdió su teléfono. En ese rato el único código de
 *   correo que existe es el de rescate; el corriente no se reabre.
 * - No afloja un mínimo que ya exija la configuración del paquete.
 *
 * Sin estado: bajo Octane se resuelve en cada uso.
 */
final class PoliticaDeMetodos implements PoliticaDeMfa
{
    /** El método más débil que se le acepta a un administrador ya inscrito. */
    public const MINIMO_FUERTE = 'totp';

    public function __construct(
        private readonly PoliticaMfa $deFabrica,
        private readonly MetodoFuerteParaAdministradores $regla,
    ) {}

    public function metodosPermitidos(Authenticatable $usuario): array
    {
        return $this->deFabrica->metodosPermitidos($usuario);
    }

    public function metodoMinimo(Authenticatable $usuario): ?string
    {
        $deFabrica = $this->deFabrica->metodoMinimo($usuario);

        if ($deFabrica !== null) {
            return $deFabrica;
        }

        if (! $this->regla->alcanza($usuario) || ! $this->regla->tieneMetodoFuerte($usuario)) {
            return null;
        }

        if ($usuario instanceof Model && CodigoPendiente::esDeRescate($usuario)) {
            return null;
        }

        return self::MINIMO_FUERTE;
    }
}
```

**Paso 9 — `app/Providers/AppServiceProvider.php`:**

1. Agregar dos `use`, cada uno en su lugar alfabético: `use App\Support\Acceso\PoliticaDeMetodos;` (inmediatamente ANTES de `use App\Support\Acceso\SoloCuentasVigentes;`) y `use Muni\Mfa\Contratos\PoliticaDeMfa;` (inmediatamente ANTES de `use Muni\Shared\Auditoria\ActivityPolicy;`).
2. En `register()`, inmediatamente DESPUÉS de la línea `$this->app->singleton(LimiteComunal::class);`, insertar:

```php

        // Método fuerte para administradores: la política de métodos del
        // segundo factor es la de este sistema, que envuelve a la de fábrica
        // de laravel-muni-mfa (ver App\Support\Acceso\PoliticaDeMetodos). El
        // paquete la registra con `bind` en su register() y la resuelve del
        // contenedor en cada uso; los proveedores de paquetes se registran
        // antes que éste, así que este `bind` es el que queda.
        $this->app->bind(PoliticaDeMfa::class, PoliticaDeMetodos::class);
```

No se toca nada más de ese archivo en esta tarea.

**Paso 10 — candados de la lista de interruptores (se amplían, no se aflojan):**

En `tests/Feature/CambiadorDeInterruptoresTest.php`:

1. Después de la línea `const CLAVE_SEGUNDO_FACTOR_DE_TERRENO = 'segundo-factor-de-terreno';` agregar:
   ```php
   const CLAVE_METODO_FUERTE = 'metodo-fuerte-para-administradores';
   ```
2. Reemplazar el caso completo `it('la allowlist de hoy es exactamente grabacion-de-terreno y segundo-factor-de-terreno', ...)` por:
   ```php
   it('la allowlist de hoy es exactamente grabacion-de-terreno, segundo-factor-de-terreno y metodo-fuerte-para-administradores', function () {
       expect(array_keys(InterruptoresAdministrables::todos()))->toBe([CLAVE_GRABACION, CLAVE_SEGUNDO_FACTOR_DE_TERRENO, CLAVE_METODO_FUERTE]);
   });
   ```
3. En el caso `it('la allowlist no expone el resto de las features', ...)`, reemplazar `in_array($clave, [CLAVE_GRABACION, CLAVE_SEGUNDO_FACTOR_DE_TERRENO], true)` por `in_array($clave, [CLAVE_GRABACION, CLAVE_SEGUNDO_FACTOR_DE_TERRENO, CLAVE_METODO_FUERTE], true)`.

En `tests/Feature/InterruptoresDelSistemaPaginaTest.php`, reemplazar el caso completo `it('muestra solo los interruptores administrables: grabación y segundo factor de terreno', ...)` por:

```php
it('muestra solo los interruptores administrables: grabación, segundo factor de terreno y método fuerte', function () {
    $this->actingAs($this->admin);

    livewire(InterruptoresDelSistema::class)
        ->assertSee('Grabación de voz en terreno (Dictar)')
        ->assertSee('Segundo factor en la app de terreno')
        ->assertSee('Método fuerte para administradores')
        ->assertSee('Apagado')
        ->assertDontSee('modo-demostracion')
        ->assertDontSee('patente-por-foto')
        ->assertDontSee('consola-react');
});
```

Ninguna afirmación se quita: sólo se agrega el tercer interruptor.

**Paso 11 — verde y vecinos:**

```bash
bash "$S/verificar.sh" mfa-fuerte-administradores 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MetodoFuerte/PoliticaDeMetodosTest.php'
bash "$S/verificar.sh" mfa-fuerte-administradores 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Feature/RescateDelSegundoFactorTest.php tests/Feature/CodigoDeRescateTest.php tests/Feature/MfaTresMetodosAdopcionTest.php tests/Feature/MfaRespaldoCuentaNuevaTest.php tests/Feature/MfaMetodosProtegidosTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/MfaSinCopiaPropiaTest.php tests/Feature/MfaTopesDeIntentosTest.php tests/Feature/ConfiguracionDelSegundoFactorTest.php tests/Feature/SegundoFactorDeTerreno tests/Feature/UltimoAdministradorProtegidoTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Unit/ConfigEnvVaciaTest.php'
bash "$S/verificar.sh" mfa-fuerte-administradores 1 './vendor/bin/pint --test app/Support/Acceso app/Support/Interruptores/InterruptoresAdministrables.php app/Providers/AppServiceProvider.php config/features.php config/seguridad.php tests/Feature/MetodoFuerte tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php'
bash "$S/verificar.sh" mfa-fuerte-administradores 1 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Esperado: `exit=0` en los cuatro. En el segundo, `DocumentacionAlDiaTest` puede fallar SÓLO en el caso «el README no declara una cantidad de pruebas ya vencida»: ese número se corrige en la Tarea 4 y hasta entonces ese único fallo se anota en `reporte.md` y no detiene la tarea. Cualquier otro fallo de ese archivo (por ejemplo, que `.env.example` no nombre `MFA_FUERTE_GRACIA_DIAS`) sí es de esta tarea.

**Paso 12 — commit:**

```bash
git add -- tests/Feature/MetodoFuerte/PoliticaDeMetodosTest.php app/Support/Acceso/MetodoFuerteParaAdministradores.php app/Support/Acceso/PoliticaDeMetodos.php
git commit --only -- tests/Feature/MetodoFuerte/PoliticaDeMetodosTest.php app/Support/Acceso/MetodoFuerteParaAdministradores.php app/Support/Acceso/PoliticaDeMetodos.php config/features.php config/seguridad.php .env.example app/Support/Interruptores/InterruptoresAdministrables.php app/Providers/AppServiceProvider.php tests/Feature/CambiadorDeInterruptoresTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php -m "feat(mfa): el correo deja de abrir a un administrador con método fuerte (interruptor apagado)"
```

**Aceptación:**

- Apagado, `SelectorDeMetodos::disponibles()` devuelve lo mismo que antes para toda cuenta.
- Encendido, un administrador con autenticador o passkey no tiene `email` entre sus métodos y un código de correo válido no lo verifica; sí lo verifican un código de recuperación y el código de rescate.
- Encendido, un administrador sin método fuerte conserva `email`; los demás roles no cambian.
- `RescateDelSegundoFactorTest` y `UltimoAdministradorProtegidoTest` siguen en verde sin tocarlos.

## Tarea 2: la inscripción obligada (el administrador sin método fuerte no usa el panel hasta registrarlo)

**Archivos:**

- Nuevo: `tests/Feature/MetodoFuerte/InscripcionObligadaTest.php`
- Nuevo: `app/Http/Middleware/ExigirMetodoFuerte.php`
- Modificar: `bootstrap/app.php` (un `use`, un alias y la pila de `/broadcasting/auth`)
- Modificar: `app/Providers/Filament/AdminPanelProvider.php` (`authMiddleware`)
- Modificar: `routes/consola.php`, `routes/api.php`, `routes/web.php` (agregar `'mfa.fuerte'` después de cada `'mfa'`)
- Modificar: `app/Providers/AppServiceProvider.php` (un `use` y el middleware persistente de Livewire)

**Contrato:**

- `App\Http\Middleware\ExigirMetodoFuerte::handle(Request $request, Closure $next): Response`, alias de ruta `mfa.fuerte`, persistente en Livewire.
- Deja pasar si: el segundo factor está apagado; no hay cuenta autenticada; la sesión no tiene la marca del segundo factor; la ruta es una salida o una pantalla del segundo factor; o el estado de la cuenta no es `OBLIGADO`.
- Si no: redirige a `route('mfa.metodos')` (con `X-Inertia`, un 409 con `X-Inertia-Location`).

**Paso 1 — el test, completo (crear `tests/Feature/MetodoFuerte/InscripcionObligadaTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Http\Middleware\ExigirMetodoFuerte;
use App\Models\User;
use App\Support\Acceso\MetodoFuerteParaAdministradores;
use App\Support\Interruptores\CambiadorDeInterruptores;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Routing\Route as RutaDeLaravel;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Route;
use Illuminate\Testing\TestResponse;
use Laravel\Pennant\Feature;
use Livewire\Livewire;
use Livewire\Mechanisms\HandleComponents\Checksum;
use Livewire\Mechanisms\HandleRequests\HandleRequests;
use Muni\Mfa\Livewire\VerificarMfa;
use Muni\Mfa\Metodos\Totp;
use Muni\Mfa\Support\MarcaDeVerificacion;

uses(RefreshDatabase::class);

/*
 * Método fuerte para administradores, segunda mitad: la INSCRIPCIÓN OBLIGADA.
 *
 * Un administrador que todavía no tiene aplicación autenticadora ni passkey
 * entra con el código por correo (si no, quedaría afuera), pero vencido el
 * plazo no usa el panel: toda ruta protegida lo devuelve a «Métodos de
 * verificación», la pantalla del paquete donde registra uno.
 *
 * Lo que este archivo cobra: que apagado nada cambia, que el desvío alcanza
 * sólo al administrador sin método fuerte, que nunca lo deja encerrado (puede
 * registrar y puede salir), que las acciones de Livewire y la consola tampoco
 * pasan, y que ninguna ruta con segundo factor queda sin la exigencia.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    config()->set('muni-mfa.enabled', true);
    config()->set('muni-mfa.show_code', false);
    config()->set('seguridad.metodo_fuerte_gracia_dias', 14);
    Notification::fake();

    $this->cuenta = function (string $rol, bool $conAutenticador = false): User {
        $usuario = User::factory()->create();
        $usuario->assignRole($rol);

        if ($conAutenticador) {
            $usuario->forceFill(['app_authentication_secret' => app(Totp::class)->nuevoSecreto()])->save();
        }

        return $usuario;
    };

    // Sesión con el segundo factor ya pasado: la marca es el id de la cuenta.
    $this->entrar = function (User $usuario): void {
        $this->actingAs($usuario)->withSession([MarcaDeVerificacion::CLAVE => (string) $usuario->id]);
    };

    // El encendido real, el del panel: deja la traza de la que sale el plazo.
    $this->encenderDesdeElPanel = function (): void {
        // Fecha fija y lejos de un cambio de hora (en Chile son en abril y en
        // septiembre): un día de 23 o 25 horas dentro del plazo movería en uno
        // la cuenta de días según la fecha en que corra la suite.
        $this->travelTo(Carbon::parse('2026-06-01 10:00:00'));

        $quien = ($this->cuenta)(Roles::ADMINISTRADOR, true);

        (new CambiadorDeInterruptores)->cambiar(
            MetodoFuerteParaAdministradores::INTERRUPTOR,
            true,
            'Acuerdo de la Dirección de Seguridad Pública',
            $quien,
        );
    };

    // Una actualización de Livewire real y firmada, como si el componente se
    // hubiera montado en $ruta (mismo armado que GateMfaLivewireTest).
    $this->actualizarDesde = function (string $ruta): TestResponse {
        $snapshot = Livewire::test(VerificarMfa::class)->snapshot;
        $snapshot['memo']['path'] = ltrim($ruta, '/');
        $snapshot['memo']['method'] = 'GET';
        unset($snapshot['checksum']);
        $snapshot['checksum'] = Checksum::generate($snapshot);

        return $this->withHeaders(['X-Livewire' => 'true'])->postJson(app(HandleRequests::class)->getUpdateUri(), [
            'components' => [[
                'snapshot' => json_encode($snapshot),
                'updates' => [],
                'calls' => [],
            ]],
        ]);
    };
});

it('apagado, el administrador con solo correo entra al panel como siempre', function () {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);
    ($this->entrar)($admin);

    $this->get('/admin')->assertOk();
});

it('encendido y sin plazo, el administrador con solo correo no llega al panel: va a registrar un método', function (string $ruta) {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);
    ($this->entrar)($admin);

    $this->get($ruta)->assertRedirect(route('mfa.metodos'));
})->with([
    'el panel' => ['/admin'],
    'la portada de su cuenta' => ['/dashboard'],
    'la sala de la consola' => ['/consola/sala'],
    'la descarga del histórico' => ['/admin/reporte-operacion/exportar?desde=2026-10-01&hasta=2026-10-01'],
]);

it('obligado no es encerrado: abre la pantalla donde registra su método', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);
    ($this->entrar)($admin);

    $this->get(route('mfa.metodos'))->assertOk()->assertSee('Métodos de verificación');
});

it('obligado no es encerrado: puede cerrar la sesión del panel', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);
    ($this->entrar)($admin);

    $respuesta = $this->post(route('filament.admin.auth.logout'));

    expect($respuesta->headers->get('Location'))->not->toBe(route('mfa.metodos'));
    $this->assertGuest();
});

it('al registrar la aplicación autenticadora, el mismo administrador ya entra al panel', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);
    ($this->entrar)($admin);

    $this->get('/admin')->assertRedirect(route('mfa.metodos'));

    $admin->forceFill(['app_authentication_secret' => app(Totp::class)->nuevoSecreto()])->save();

    $this->get('/admin')->assertOk();
});

it('encendido, el administrador con aplicación autenticadora entra al panel', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    ($this->entrar)($admin);

    $this->get('/admin')->assertOk();
});

it('encendido, el administrador con passkey entra al panel', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);
    DB::table('passkeys')->insert([
        'authenticatable_id' => $admin->id,
        'name' => 'Llave de prueba',
        'credential_id' => 'credencial-de-prueba',
        'data' => '{}',
        'created_at' => now(),
        'updated_at' => now(),
    ]);
    ($this->entrar)($admin);

    $this->get('/admin')->assertOk();
});

it('encendido, los demás roles entran al panel con solo correo, sin cambios', function (string $rol) {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $usuario = ($this->cuenta)($rol);
    ($this->entrar)($usuario);

    $this->get('/admin')->assertOk();
})->with([Roles::JEFATURA, Roles::OPERADOR]);

it('dentro del plazo de gracia, el administrador con solo correo sigue usando el panel', function () {
    ($this->encenderDesdeElPanel)();
    $this->travel(13)->days();

    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);
    ($this->entrar)($admin);

    $this->get('/admin')->assertOk();
});

it('vencido el plazo de gracia, el administrador con solo correo queda obligado a registrar', function () {
    ($this->encenderDesdeElPanel)();
    $this->travel(15)->days();

    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);
    ($this->entrar)($admin);

    $this->get('/admin')->assertRedirect(route('mfa.metodos'));
});

it('sin el segundo factor superado manda la verificación, no la inscripción', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);

    $this->actingAs($admin)->get('/admin')->assertRedirect(route('mfa.verify'));
});

it('con el segundo factor apagado no se desvía a nadie', function () {
    config()->set('muni-mfa.enabled', false);
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);

    $this->actingAs($admin)->get('/admin')->assertOk();
});

it('una acción de Livewire montada en una página protegida tampoco pasa', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);
    ($this->entrar)($admin);

    ($this->actualizarDesde)('/dashboard')->assertRedirect(route('mfa.metodos'));
});

it('la acción de Livewire de un administrador con método fuerte sí pasa', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    ($this->entrar)($admin);

    expect(($this->actualizarDesde)('/dashboard')->status())->not->toBe(302);
});

it('la consola (Inertia) recibe una navegación completa a la pantalla de registro, no una página incrustada', function () {
    Feature::activate(MetodoFuerteParaAdministradores::INTERRUPTOR);
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);
    ($this->entrar)($admin);

    $this->withHeaders(['X-Inertia' => 'true'])
        ->get('/consola/sala')
        ->assertStatus(409)
        ->assertHeader('X-Inertia-Location', route('mfa.metodos'));
});

it('el alias mfa.fuerte es el middleware propio y es persistente en Livewire', function () {
    expect(app('router')->getMiddleware()['mfa.fuerte'] ?? null)->toBe(ExigirMetodoFuerte::class)
        ->and(Livewire::getPersistentMiddleware())->toContain(ExigirMetodoFuerte::class);
});

/*
 * El candado: si mañana aparece una ruta con segundo factor y sin la exigencia,
 * esto se pone rojo antes de que se despliegue. Quedan fuera, a propósito, la
 * subida y la previsualización temporal de Livewire: el paquete les agrega
 * `mfa` por su cuenta y son subpeticiones de una página a la que el
 * administrador obligado no llega.
 */
it('toda ruta de la aplicación que exige el segundo factor exige también el método fuerte', function () {
    $conSegundoFactor = collect(Route::getRoutes()->getRoutes())
        ->filter(fn (RutaDeLaravel $ruta): bool => in_array('mfa', $ruta->gatherMiddleware(), true))
        ->reject(fn (RutaDeLaravel $ruta): bool => str_contains($ruta->uri(), 'livewire'));

    $sinMetodoFuerte = $conSegundoFactor
        ->reject(fn (RutaDeLaravel $ruta): bool => in_array('mfa.fuerte', $ruta->gatherMiddleware(), true))
        ->map(fn (RutaDeLaravel $ruta): string => $ruta->uri())
        ->values()
        ->all();

    expect($conSegundoFactor->count())->toBeGreaterThan(10)
        ->and($sinMetodoFuerte)->toBe([], 'rutas con segundo factor y sin mfa.fuerte: '.implode(', ', $sinMetodoFuerte));
});

it('las rutas donde se registra el método y las salidas no llevan la exigencia', function (string $nombre) {
    $ruta = Route::getRoutes()->getByName($nombre);

    expect($ruta)->not->toBeNull("No existe la ruta {$nombre}")
        ->and(in_array('mfa.fuerte', $ruta->gatherMiddleware(), true))->toBeFalse();
})->with(['mfa.verify', 'mfa.metodos', 'mfa.respaldo', 'mfa.passkey.register.options', 'mfa.passkey.register', 'salir']);

it('Octane: el middleware no guarda estado estático entre peticiones', function () {
    $estaticasPropias = array_filter(
        (new ReflectionClass(ExigirMetodoFuerte::class))->getProperties(),
        fn (ReflectionProperty $propiedad): bool => $propiedad->isStatic() && $propiedad->getDeclaringClass()->getName() === ExigirMetodoFuerte::class,
    );

    expect($estaticasPropias)->toBe([]);
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" mfa-fuerte-administradores 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MetodoFuerte/InscripcionObligadaTest.php'
```

Esperado: falla (la clase `App\Http\Middleware\ExigirMetodoFuerte` no existe).

**Paso 3 — `app/Http/Middleware/ExigirMetodoFuerte.php` (crear):**

```php
<?php

declare(strict_types=1);

namespace App\Http\Middleware;

use App\Support\Acceso\MetodoFuerteParaAdministradores;
use Closure;
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Auth;
use Inertia\Inertia;
use Muni\Mfa\Support\MarcaDeVerificacion;
use Symfony\Component\HttpFoundation\Response;

/**
 * La inscripción obligada del método fuerte (alias `mfa.fuerte`).
 *
 * Un administrador que todavía no tiene aplicación autenticadora ni passkey
 * entra con el código por correo —si no, quedaría afuera—, pero vencido el
 * plazo de gracia no usa el sistema: toda ruta que lleve este middleware lo
 * devuelve a «Métodos de verificación» (`mfa.metodos`, la pantalla de
 * laravel-muni-mfa), donde registra uno. Con eso registrado, el correo deja de
 * abrirle (`App\Support\Acceso\PoliticaDeMetodos`).
 *
 * Va JUNTO a `mfa` en cada pila (candado: InscripcionObligadaTest) y es
 * persistente en Livewire, porque las acciones del panel viajan por el punto de
 * actualización de Livewire y no por la ruta de la página.
 *
 * Sólo actúa con el segundo factor YA superado. Sin la marca de sesión deja
 * pasar y es `mfa` quien manda a verificar: por eso el orden entre los dos no
 * importa, y una petición con token personal (la app de terreno, que no tiene
 * marca) no cambia.
 *
 * LO QUE NO ES, dicho explícitamente: no es la frontera de seguridad. Quien
 * tenga la contraseña y el buzón de un administrador que todavía no registró
 * nada llega a esta misma pantalla y puede registrar SU autenticador. Eso no es
 * peor que antes (antes entraba directo al panel), pero significa que la
 * protección real empieza cuando la cuenta registra su método; este middleware
 * sólo se asegura de que lo haga.
 *
 * Nunca encierra: las pantallas del segundo factor y las salidas no llevan este
 * middleware, y si lo llevaran quedan exentas acá.
 *
 * Sin estado: bajo Octane se construye en cada petición.
 */
final class ExigirMetodoFuerte
{
    /** Las pantallas del segundo factor (laravel-muni-mfa) y la salida del panel. */
    private const EXENTAS = [
        'mfa.verify',
        'mfa.metodos',
        'mfa.respaldo',
        'mfa.passkey.options',
        'mfa.passkey.verify',
        'mfa.passkey.register.options',
        'mfa.passkey.register',
        'filament.*.auth.logout',
    ];

    public function __construct(private readonly MetodoFuerteParaAdministradores $regla) {}

    public function handle(Request $request, Closure $next): Response
    {
        // Con el segundo factor apagado nadie tiene la marca de sesión y
        // `mfa.metodos` respondería 403: desviar ahí encerraría a la persona.
        if (! config('muni-mfa.enabled', true)) {
            return $next($request);
        }

        $usuario = Auth::user();

        if ($usuario === null || ! MarcaDeVerificacion::estaVerificada()) {
            return $next($request);
        }

        if ($this->estaExenta($request)) {
            return $next($request);
        }

        if ($this->regla->estado($usuario) !== MetodoFuerteParaAdministradores::OBLIGADO) {
            return $next($request);
        }

        // El destino es una ruta fija del servidor: nunca sale de la petición.
        $destino = route('mfa.metodos');

        // La consola es Inertia: un 302 a una página que no es Inertia se
        // pintaría incrustada. El 409 con `X-Inertia-Location` es una
        // navegación completa. La cabecera sólo elige la FORMA del desvío;
        // con ella o sin ella, la petición no pasa.
        if ($request->hasHeader('X-Inertia')) {
            return Inertia::location($destino);
        }

        return redirect()->to($destino);
    }

    private function estaExenta(Request $request): bool
    {
        if ($request->routeIs(...self::EXENTAS)) {
            return true;
        }

        // La salida propia del sistema (`muni-mfa.ruta_de_salida`, hoy
        // `salir`). Sólo un nombre exacto: un comodín en la configuración no
        // puede eximir al panel entero.
        $salida = config('muni-mfa.ruta_de_salida');

        return is_string($salida)
            && $salida !== ''
            && ! str_contains($salida, '*')
            && $request->routeIs($salida);
    }
}
```

**Paso 4 — `bootstrap/app.php`:**

1. Agregar `use App\Http\Middleware\ExigirMetodoFuerte;` inmediatamente ANTES de `use App\Http\Middleware\ExigirTokenDeSalud;`.
2. En `$middleware->alias([ ... ])`, inmediatamente DESPUÉS de la línea `'sesion.pendiente' => CerrarSesionPendienteDeSegundoFactor::class,`, insertar:

```php
            // Va junto a `mfa` en cada pila: el administrador que todavía no
            // registró aplicación autenticadora ni passkey, vencido el plazo,
            // sólo llega a «Métodos de verificación». Ver el docblock del
            // middleware. `mfa` sigue siendo el de laravel-muni-mfa.
            'mfa.fuerte' => ExigirMetodoFuerte::class,
```

3. En `->withBroadcasting(...)`, reemplazar la línea

```php
            'middleware' => ['web', 'auth:sanctum,web', 'mfa', CanalesPorTokenSoloDeTerreno::class, 'throttle:broadcasting-auth'],
```

por

```php
            'middleware' => ['web', 'auth:sanctum,web', 'mfa', 'mfa.fuerte', CanalesPorTokenSoloDeTerreno::class, 'throttle:broadcasting-auth'],
```

**Paso 5 — `app/Providers/Filament/AdminPanelProvider.php`:** en `->authMiddleware([ ... ])`, reemplazar

```php
                'sesion.no.recordada',
                'mfa',
            ]);
```

por

```php
                'sesion.no.recordada',
                'mfa',
                // Después del segundo factor: el administrador que todavía no
                // registró un método fuerte, vencido el plazo, va a registrarlo
                // (ver App\Http\Middleware\ExigirMetodoFuerte).
                'mfa.fuerte',
            ]);
```

**Paso 6 — las rutas.** En cada lugar se agrega `'mfa.fuerte'` inmediatamente después de `'mfa'`; no se cambia nada más.

- `routes/consola.php`: reemplazar

  ```php
          'sesion.no.recordada',
          'mfa',
  ```

  por

  ```php
          'sesion.no.recordada',
          'mfa',
          'mfa.fuerte',
  ```

- `routes/api.php`: reemplazar `Route::middleware(['web', 'auth', 'mfa', 'sin-cache'])` por `Route::middleware(['web', 'auth', 'mfa', 'mfa.fuerte', 'sin-cache'])`.
- `routes/web.php`: hay exactamente SEIS apariciones del texto `'auth', 'mfa'` (comprobar con `grep -c "'auth', 'mfa'" routes/web.php`, que debe decir `6`). Reemplazar las seis por `'auth', 'mfa', 'mfa.fuerte'`. Quedan así: tres `Route::middleware(['auth', 'mfa', 'mfa.fuerte'])`, un `Route::middleware(['auth', 'mfa', 'mfa.fuerte', 'signed'])`, un `Route::middleware(['auth', 'mfa', 'mfa.fuerte', 'sin-cache'])->group(function () {` y un `Route::middleware(['auth', 'mfa', 'mfa.fuerte', 'throttle:6,1'])`. Los comentarios del archivo no se tocan.

Si el `grep -c` no dice `6`, no se adivina: se escribe `bloqueo.md` con la salida de `grep -n "'mfa'" routes/web.php`.

**Paso 7 — `app/Providers/AppServiceProvider.php`:**

1. Agregar `use App\Http\Middleware\ExigirMetodoFuerte;` inmediatamente ANTES de `use App\Http\Middleware\RechazarSesionRecordada;`.
2. En `boot()`, reemplazar

```php
        Livewire::addPersistentMiddleware([
            RechazarSesionRecordada::class,
            SinCacheParaAutenticados::class,
        ]);
```

por

```php
        Livewire::addPersistentMiddleware([
            RechazarSesionRecordada::class,
            SinCacheParaAutenticados::class,
            // La inscripción obligada del método fuerte también rige en cada
            // acción del panel, que viaja por Livewire y no por la ruta.
            ExigirMetodoFuerte::class,
        ]);
```

El comentario que antecede a ese bloque no se toca.

**Paso 8 — verde y vecinos:**

```bash
bash "$S/verificar.sh" mfa-fuerte-administradores 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MetodoFuerte'
bash "$S/verificar.sh" mfa-fuerte-administradores 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/GateMfaLivewireTest.php tests/Feature/GateMfaBroadcastingTest.php tests/Feature/MfaDelPaqueteTest.php tests/Feature/MfaSinCopiaPropiaTest.php tests/Feature/MfaMetodosEnElPanelTest.php tests/Feature/MfaMetodosProtegidosTest.php tests/Feature/MfaRespaldoCuentaNuevaTest.php tests/Feature/ApiExigeSegundoFactorTest.php tests/Feature/RescateDelSegundoFactorTest.php tests/Feature/PantallaDelPatrulleroEnLaWebTest.php tests/Feature/TiempoRealAppTest.php tests/Feature/LimiteAutenticacionCanalesTest.php tests/Feature/CerrarSesionesRevocadasTest.php tests/Feature/RotarLaContrasenaCierraLasSesionesTest.php tests/Feature/InertiaVaSoloDondeCorrespondeTest.php tests/Feature/UltimoAdministradorProtegidoTest.php tests/Feature/InterruptoresDelSistemaPaginaTest.php'
bash "$S/verificar.sh" mfa-fuerte-administradores 2 './vendor/bin/pint --test app/Http/Middleware/ExigirMetodoFuerte.php app/Providers/AppServiceProvider.php app/Providers/Filament/AdminPanelProvider.php bootstrap/app.php routes/web.php routes/api.php routes/consola.php tests/Feature/MetodoFuerte'
bash "$S/verificar.sh" mfa-fuerte-administradores 2 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Esperado: `exit=0` en los cuatro.

**Paso 9 — commit:**

```bash
git add -- tests/Feature/MetodoFuerte/InscripcionObligadaTest.php app/Http/Middleware/ExigirMetodoFuerte.php
git commit --only -- tests/Feature/MetodoFuerte/InscripcionObligadaTest.php app/Http/Middleware/ExigirMetodoFuerte.php bootstrap/app.php app/Providers/Filament/AdminPanelProvider.php app/Providers/AppServiceProvider.php routes/web.php routes/api.php routes/consola.php -m "feat(mfa): el administrador sin método fuerte registra uno antes de usar el panel"
```

**Aceptación:**

- Apagado, ninguna respuesta cambia.
- Encendido y vencido el plazo, un administrador con sólo correo recibe un desvío a `mfa.metodos` en el panel, la consola, su portada, la descarga del histórico y las acciones de Livewire; puede abrir `mfa.metodos` y cerrar sesión.
- Con autenticador o passkey entra. Dentro del plazo entra. Los demás roles no cambian.
- Toda ruta con `mfa` (salvo las dos de archivos temporales de Livewire) lleva `mfa.fuerte`.

## Tarea 3: el aviso en el panel durante el plazo de gracia

**Archivos:**

- Nuevo: `tests/Feature/MetodoFuerte/AvisoDeGraciaEnElPanelTest.php`
- Nuevo: `resources/views/partials/aviso-metodo-fuerte.blade.php`
- Modificar: `app/Providers/Filament/AdminPanelProvider.php` (una línea del `renderHook` de `PAGE_START`)

**Contrato:** arriba de cada página del panel, SÓLO a la cuenta en estado `EN_GRACIA`, un aviso en texto con los días que quedan y un enlace a `mfa.metodos`. Sin `role="alert"` (es un estado, no un evento) y con texto e icono además del color, igual que `aviso-alerta-tecnica`.

**Paso 1 — el test, completo (crear `tests/Feature/MetodoFuerte/AvisoDeGraciaEnElPanelTest.php`):**

```php
<?php

declare(strict_types=1);

use App\Models\User;
use App\Support\Acceso\MetodoFuerteParaAdministradores;
use App\Support\Interruptores\CambiadorDeInterruptores;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Notification;
use Muni\Mfa\Metodos\Totp;
use Muni\Mfa\Support\MarcaDeVerificacion;

uses(RefreshDatabase::class);

/*
 * Durante el plazo de gracia el administrador que todavía no tiene método
 * fuerte sigue usando el panel. Sin un aviso, se enteraría el día en que el
 * panel dejara de abrirle: el panel se lo dice antes, con los días que quedan.
 */
beforeEach(function () {
    $this->seed(RolesSeeder::class);
    config()->set('muni-mfa.enabled', true);
    config()->set('seguridad.metodo_fuerte_gracia_dias', 14);
    Notification::fake();

    $this->cuenta = function (string $rol, bool $conAutenticador = false): User {
        $usuario = User::factory()->create();
        $usuario->assignRole($rol);

        if ($conAutenticador) {
            $usuario->forceFill(['app_authentication_secret' => app(Totp::class)->nuevoSecreto()])->save();
        }

        return $usuario;
    };

    $this->entrar = function (User $usuario): void {
        $this->actingAs($usuario)->withSession([MarcaDeVerificacion::CLAVE => (string) $usuario->id]);
    };

    $this->encenderDesdeElPanel = function (): void {
        // Fecha fija y lejos de un cambio de hora (en Chile son en abril y en
        // septiembre): un día de 23 o 25 horas dentro del plazo movería en uno
        // la cuenta de días según la fecha en que corra la suite.
        $this->travelTo(Carbon::parse('2026-06-01 10:00:00'));

        $quien = ($this->cuenta)(Roles::ADMINISTRADOR, true);

        (new CambiadorDeInterruptores)->cambiar(
            MetodoFuerteParaAdministradores::INTERRUPTOR,
            true,
            'Acuerdo de la Dirección de Seguridad Pública',
            $quien,
        );
    };
});

it('dentro del plazo, el panel le dice al administrador qué tiene que hacer y cuántos días le quedan', function () {
    ($this->encenderDesdeElPanel)();
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);
    ($this->entrar)($admin);

    $this->get('/admin')
        ->assertOk()
        ->assertSee('Registra una aplicación autenticadora o una passkey')
        ->assertSee('Te quedan 14 días')
        ->assertSee('Registrar un método');
});

it('el último día lo dice en singular', function () {
    ($this->encenderDesdeElPanel)();
    $this->travel(13)->days();

    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);
    ($this->entrar)($admin);

    $this->get('/admin')->assertOk()->assertSee('Te queda 1 día');
});

it('quien ya tiene método fuerte no ve el aviso', function () {
    ($this->encenderDesdeElPanel)();
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR, true);
    ($this->entrar)($admin);

    $this->get('/admin')
        ->assertOk()
        ->assertDontSee('Registra una aplicación autenticadora o una passkey');
});

it('los demás roles no ven el aviso', function (string $rol) {
    ($this->encenderDesdeElPanel)();
    $usuario = ($this->cuenta)($rol);
    ($this->entrar)($usuario);

    $this->get('/admin')
        ->assertOk()
        ->assertDontSee('Registra una aplicación autenticadora o una passkey');
})->with([Roles::JEFATURA, Roles::OPERADOR]);

it('con el interruptor apagado nadie ve el aviso', function () {
    $admin = ($this->cuenta)(Roles::ADMINISTRADOR);
    ($this->entrar)($admin);

    $this->get('/admin')
        ->assertOk()
        ->assertDontSee('Registra una aplicación autenticadora o una passkey');
});
```

**Paso 2 — rojo:**

```bash
bash "$S/verificar.sh" mfa-fuerte-administradores 3 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MetodoFuerte/AvisoDeGraciaEnElPanelTest.php'
```

Esperado: fallan los dos primeros casos (el aviso no existe); los otros tres pasan desde ya.

**Paso 3 — `resources/views/partials/aviso-metodo-fuerte.blade.php` (crear):**

```blade
@php
    use App\Support\Acceso\MetodoFuerteParaAdministradores;

    /*
     * Sólo para la cuenta de administrador que todavía no registró aplicación
     * autenticadora ni passkey y está dentro del plazo de gracia. Vencido el
     * plazo no llega a ver el panel (App\Http\Middleware\ExigirMetodoFuerte).
     */
    $reglaDelMetodoFuerte = app(MetodoFuerteParaAdministradores::class);
    $cuentaDelAviso = auth()->user();
    $enGracia = $cuentaDelAviso !== null
        && $reglaDelMetodoFuerte->estado($cuentaDelAviso) === MetodoFuerteParaAdministradores::EN_GRACIA;
    $diasDelPlazo = $enGracia ? $reglaDelMetodoFuerte->diasDeGraciaRestantes() : 0;
@endphp

@if ($enGracia)
    {{-- Sin `role="alert"` y sin encabezado, por los mismos motivos que
         `aviso-alerta-tecnica`: es un estado, no un evento, y va antes del h1. --}}
    <div class="mb-4">
        <x-filament::section>
            <div class="flex items-start justify-between gap-3">
                <div>
                    <p class="text-sm font-semibold text-gray-950 dark:text-white">
                        Registra una aplicación autenticadora o una passkey
                    </p>

                    <p class="mt-1 text-sm text-gray-500 dark:text-gray-400">
                        Las cuentas de administrador deben confirmar su ingreso con una aplicación autenticadora o una passkey: el código por correo dejará de bastar.
                        {{ $diasDelPlazo === 1 ? 'Te queda 1 día' : "Te quedan {$diasDelPlazo} días" }} para registrar una. Después tendrás que hacerlo antes de usar el panel.
                    </p>

                    <div class="mt-3">
                        <x-filament::button
                            tag="a"
                            :href="route('mfa.metodos')"
                            color="primary"
                            icon="heroicon-m-arrow-right"
                            icon-position="after"
                            size="sm"
                        >
                            Registrar un método
                        </x-filament::button>
                    </div>
                </div>

                {{-- Icono y texto además del color (WCAG 2.2, 1.4.1). --}}
                <x-filament::badge class="shrink-0" color="warning" icon="heroicon-m-exclamation-triangle">
                    Pendiente
                </x-filament::badge>
            </div>
        </x-filament::section>
    </div>
@endif
```

**Paso 4 — `app/Providers/Filament/AdminPanelProvider.php`:** en el `renderHook` de `PanelsRenderHook::PAGE_START`, reemplazar la línea

```php
                fn (): string => Blade::render("@include('partials.aviso-cola-caida')@include('partials.aviso-alerta-tecnica')"),
```

por

```php
                fn (): string => Blade::render("@include('partials.aviso-cola-caida')@include('partials.aviso-alerta-tecnica')@include('partials.aviso-metodo-fuerte')"),
```

El comentario que antecede a ese `renderHook` no se toca.

**Paso 5 — verde y vecinos:**

```bash
bash "$S/verificar.sh" mfa-fuerte-administradores 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MetodoFuerte'
bash "$S/verificar.sh" mfa-fuerte-administradores 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/MfaMetodosEnElPanelTest.php tests/Feature/Panel tests/Feature/InterruptoresDelSistemaPaginaTest.php'
bash "$S/verificar.sh" mfa-fuerte-administradores 3 './vendor/bin/pint --test app/Providers/Filament/AdminPanelProvider.php tests/Feature/MetodoFuerte'
bash "$S/verificar.sh" mfa-fuerte-administradores 3 './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
```

Esperado: `exit=0` en los cuatro.

**Paso 6 — commit:**

```bash
git add -- tests/Feature/MetodoFuerte/AvisoDeGraciaEnElPanelTest.php resources/views/partials/aviso-metodo-fuerte.blade.php
git commit --only -- tests/Feature/MetodoFuerte/AvisoDeGraciaEnElPanelTest.php resources/views/partials/aviso-metodo-fuerte.blade.php app/Providers/Filament/AdminPanelProvider.php -m "feat(mfa): el panel avisa al administrador cuántos días le quedan para registrar un método fuerte"
```

**Aceptación:**

- Dentro del plazo, el administrador sin método fuerte ve el aviso con los días (singular y plural) y el enlace a «Métodos de verificación».
- No lo ve quien ya tiene método fuerte, ningún otro rol, ni nadie con el interruptor apagado.

## Tarea 4: runbook de encendido, registro de cambios y contador del README

**Archivos:**

- Modificar: `docs/DESPLIEGUE.md` (una sección nueva)
- Modificar: `CHANGELOG.md` (una viñeta)
- Modificar: `README.md` (el número de pruebas)

**Paso 1 — `docs/DESPLIEGUE.md`:** insertar el bloque siguiente inmediatamente ANTES del encabezado `### Paso puntual: cifrado de texto libre en Privacidad (muni-shared ≥1.18.0)`. En el bloque, `§§§` es un encabezado de tercer nivel: al copiarlo, reemplazar `§§§` por `###`.

```markdown
§§§ Método fuerte para administradores

Una cuenta con el rol `administrador` puede quedar obligada a confirmar su ingreso con aplicación autenticadora o
passkey. Lo gobierna el interruptor `metodo-fuerte-para-administradores` (`config/features.php`), que **nace
apagado** y se cambia desde el panel: «Interruptores del sistema», sólo el administrador, con motivo; queda en el
registro de actividad (`interruptores`). También por consola:
`php artisan feature metodo-fuerte-para-administradores encendida|apagada`. No hay migraciones.

**Qué cambia, encendido:**

- Un administrador que **ya tiene** aplicación autenticadora o passkey deja de poder entrar con el código por
  correo: no se le ofrece, y un código de correo válido no lo verifica. Tampoco puede quitarse su único método
  fuerte. Sus códigos de recuperación siguen valiendo.
- Un administrador que **todavía no tiene** ninguna sigue entrando con el código por correo. Durante el plazo de
  gracia usa el panel y ve arriba un aviso con los días que quedan. Vencido el plazo, todo lo que pide el segundo
  factor (panel, consola, descargas) lo devuelve a «Métodos de verificación» hasta que registre una. Puede cerrar
  sesión en cualquier momento. Al registrar la primera, el sistema le entrega sus códigos de recuperación.
- Los demás roles no cambian. La app de terreno no cambia.

**El plazo de gracia** se cuenta desde el último encendido del interruptor y es el mismo para todos:
`MFA_FUERTE_GRACIA_DIAS` (por omisión 14; `0` = sin plazo). Apagar y volver a encender lo reinicia. Quien recibe
el rol de administrador después de vencido el plazo queda obligado en su primer ingreso (no queda afuera: entra a
registrar). Si el interruptor se enciende por un camino que no deja traza (ni el panel ni `php artisan feature`),
no hay plazo: se exige de inmediato.

**Lo que NO protege, y por qué importa el orden:** mientras un administrador no registra su método, quien tenga
su contraseña y su buzón puede entrar con el correo y registrar el suyo. La protección empieza cuando la cuenta
registra su método. Por eso:

**Orden para encenderlo (no saltarse pasos):**

1. Desplegar con el interruptor **apagado**. Nada cambia.
2. Cada administrador entra a «Métodos de verificación» (menú de usuario), registra aplicación autenticadora o
   passkey y **guarda sus códigos de recuperación** fuera del teléfono. Lo ideal es registrar dos métodos (passkey
   y aplicación autenticadora).
3. Comprobar que **al menos dos** administradores ya lo hicieron. El panel lo pide como confirmación al encender.
4. Encender el interruptor desde el panel, con el motivo.
5. Probar con una cuenta de administrador real: entra con su aplicación o su passkey, y el correo ya no aparece
   entre sus métodos.

**Si un administrador pierde el teléfono:**

1. Entra con un código de recuperación, o
2. alguien con acceso al servidor corre `php artisan panel:codigo-de-rescate <correo>`: rota la contraseña, corta
   las sesiones y entrega un código que se escribe eligiendo «Código por correo» (ese método reaparece sólo
   mientras el código de rescate está vigente: 5 minutos, 3 intentos).
3. Ya dentro, el autenticador perdido sigue registrado y no se puede quitar si es el único método fuerte:
   primero registrar una passkey, después quitar el autenticador viejo y registrar el nuevo.

**Si todos los administradores quedan sin poder registrar** (no debería: el correo siempre los deja llegar a
«Métodos de verificación»): `php artisan feature metodo-fuerte-para-administradores apagada` desde el servidor.

**Vuelta atrás:** apagar el interruptor. Surte efecto en la petición siguiente, sin desplegar; el código por
correo vuelve a bastar. Los métodos registrados se conservan.

**Lo que NO hace:** no cierra las sesiones abiertas al encender (rige desde el próximo ingreso); no cubre la
subida temporal de archivos de Livewire ni las descargas de exportaciones de Filament, que cuelgan de páginas a
las que el administrador obligado no llega; la pantalla «Métodos de verificación» es la del paquete y no explica
por qué se llegó a ella (el aviso del panel lo anticipa durante el plazo). En el entorno de demostración, una
cuenta administradora de demo sin método fuerte también queda obligada si el interruptor se enciende ahí.
```

**Paso 2 — `CHANGELOG.md`:** agregar como PRIMERA viñeta de `## [Sin publicar]` → `### Agregado` (antes de la viñeta que empieza con «**Botón «Emergencia» en la denuncia ciudadana**»):

```markdown
- **Método fuerte del segundo factor para administradores.** Con el interruptor `metodo-fuerte-para-administradores` encendido («Interruptores del sistema», sólo el administrador, con motivo), una cuenta de administrador que ya tiene aplicación autenticadora o passkey deja de poder entrar con el código por correo, y la que todavía no tiene ninguna entra con el correo y, pasado un plazo de gracia, sólo para registrar una en «Métodos de verificación». Durante el plazo el panel muestra un aviso con los días que quedan. Los códigos de recuperación y `panel:codigo-de-rescate` siguen abriendo; los demás roles y la app de terreno no cambian. **Nace apagado: al desplegar no cambia nada.** No hay migraciones. Variable opcional: `MFA_FUERTE_GRACIA_DIAS` (días de plazo desde el encendido; por omisión 14, `0` = sin plazo). **Antes de encenderlo** cada administrador debe registrar su método y guardar sus códigos de recuperación: mientras una cuenta no lo registra, la exigencia no la protege. Orden, pérdida del teléfono y vuelta atrás: `docs/DESPLIEGUE.md`, «Método fuerte para administradores». Candados: `tests/Feature/MetodoFuerte/`.
```

**Paso 3 — el contador del README.** `tests/Feature/DocumentacionAlDiaTest.php:291-311` exige que el número de `README.md` no supere las pruebas reales ni quede más de 100 por debajo. Contar las reales:

```bash
grep -rhE "^\s*(it|test)\(" tests/Feature tests/Unit --include=*.php | wc -l
```

En `c06b9374` da 4904; este plan agrega 44 (20 + 19 + 5). En `README.md`, en la línea `make test      # suite Pest (4820+ pruebas) en BD aislada sistema_test`, reemplazar el número por **el múltiplo de 50 inmediatamente inferior o igual al total que dio el comando** (con 4948 queda `4900+`). Sólo cambia el número; el resto de la línea queda igual. Si el README de `<<BASE>>` ya declara un número que cumple (no mayor que el total y a no más de 100 por debajo), no se toca.

**Paso 4 — verde:**

```bash
bash "$S/verificar.sh" mfa-fuerte-administradores 4 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/DocumentacionAlDiaTest.php tests/Unit/ChangelogTest.php tests/Feature/InterruptoresDeFeaturesTest.php tests/Unit/ConfigEnvVaciaTest.php tests/Feature/MetodoFuerte'
```

Esperado: `exit=0`.

**Paso 5 — commit:**

```bash
git commit --only -- docs/DESPLIEGUE.md CHANGELOG.md README.md -m "docs(mfa): encendido, pérdida del teléfono y vuelta atrás del método fuerte para administradores"
```

Si el README no se tocó (Paso 3), quitar `README.md` de la lista del commit.

**Aceptación:**

- `docs/DESPLIEGUE.md` tiene la sección «Método fuerte para administradores» con lo que cambia, el plazo, lo que no protege, el orden de encendido, la pérdida del teléfono y la vuelta atrás.
- `CHANGELOG.md` lo anota en «Sin publicar» diciendo que nace apagado.
- Los candados de documentación siguen en verde, incluido el contador del README.

## Verificación final

Después del commit de la Tarea 4, uno por uno y en primer plano; cada uno debe terminar en `exit=0`:

```bash
bash "$S/verificar.sh" mfa-fuerte-administradores final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Unit tests/Feature/[A-I]*'
bash "$S/verificar.sh" mfa-fuerte-administradores final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia tests/Feature/[J-Z]*'
bash "$S/verificar.sh" mfa-fuerte-administradores final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --group=concurrencia'
bash "$S/verificar.sh" mfa-fuerte-administradores final 'npm run test:js'
bash "$S/verificar.sh" mfa-fuerte-administradores final 'npx tsc --noEmit'
bash "$S/verificar.sh" mfa-fuerte-administradores final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" mfa-fuerte-administradores final './vendor/bin/pint --test'
bash "$S/verificar.sh" mfa-fuerte-administradores final 'red-team-fuzzer --base <<BASE>> .'
bash "$S/verificar.sh" mfa-fuerte-administradores final 'universal-pattern-detector --with-semgrep --base <<BASE>> .'
bash "$S/verificar.sh" mfa-fuerte-administradores final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|node_modules/|public/build/)")"'
```

- Las dos primeras son la suite de Pest en dos mitades por orden alfabético (un solo proceso con toda la suite agota la memoria). `tests/Feature/MetodoFuerte/` cae en la segunda mitad.
- Este plan no toca JavaScript ni TypeScript: `npm run test:js` y `npx tsc --noEmit` se corren para confirmar que nada se movió.
- Antes de correr, reemplazar `<<BASE>>` por el commit real del que partió la rama (el mismo de `base.txt`).
- Si falla un test que no es de este cambio, se comprueba en un worktree limpio de `<<BASE>>` con el mismo comando; si allá también falla, se anota en `reporte.md` y no se toca.
- Si `pint --test` marca un archivo de este plan, se corrige con `./vendor/bin/pint <archivo>` y se deja en un commit `style(mfa): ...` aparte, sólo de esos archivos.
- Un escáner con salida 1 es un hallazgo alto: se corrige en el código de este plan. Del detector de patrones sólo obliga un hallazgo con `conveniencia.conveniente == true`.
- En `.superpowers/minimax/mfa-fuerte-administradores/reporte.md`: `git log --oneline -5` y las últimas 30 líneas de `verificacion.txt`.
- UI: este plan no verifica el aviso del panel en un navegador. Queda para la revisión de rama: capturas del aviso en escritorio y móvil, claro y oscuro, foco visible del botón «Registrar un método», recorrido con teclado y medición de contraste (`revisor-a11y`).
- Zona sensible: la aprobación del revisor queda provisional hasta que la confirme otra casa. Después del `APROBADO`, reproducir a mano contra el stack de pruebas los casos frontera: administrador con autenticador y código de correo válido (no entra), administrador sin método vencido el plazo (sólo `mfa.metodos` y salir), rescate con autenticador registrado (entra), acción de Livewire de un administrador obligado (no pasa). El arquitecto aprueba el plan, no ejecuta el código.
- Después de construir, comprobar que la skill y el arnés no cambiaron (`git -C ~/.claude/skills/minimax-con-arquitecto-claude status --porcelain` vacío).

## Decisiones para el dueño

Ninguna bloquea la construcción; todas se pueden cambiar después sin rehacer el plan.

1. **El plazo de gracia es global, desde el encendido, y no por cuenta.** El diseño proponía una columna por cuenta (`users.mfa_fuerte_exigido_desde`). Este plan no la agrega: evita una migración que tendría que aplicarse antes de desplegar y un dato más por persona. A cambio, quien asciende a administrador después del plazo queda obligado en su primer ingreso (entra a registrar, no queda afuera) y reencender reinicia el plazo. Si se prefiere por cuenta, es un plan aparte con migración.
2. **Cuántos días.** Por omisión 14 (la recomendación del diseño). Con `MFA_FUERTE_GRACIA_DIAS=0` se exige desde el encendido.
3. **La pantalla donde se registra no dice por qué se llegó.** Es la del paquete («Métodos de verificación») y no admite un texto del sistema. El aviso del panel lo anticipa durante el plazo. Un texto propio en esa pantalla requiere una versión nueva del paquete (la 1.27 del diseño) o una pantalla intermedia: plan aparte.
4. **Apagar desde el panel.** Un administrador ya inscrito puede apagar la exigencia con un clic (con motivo y traza). Alternativa: dejarlo sólo por consola (quitarlo de la lista administrable).
5. **Antes de encender, inscribir.** La exigencia no protege a una cuenta que todavía no registró su método (quien tenga contraseña y buzón registra el suyo). Recomendación: no encender hasta que todos los administradores estén inscritos; con el plazo en 0 el encendido es entonces un cierre limpio.
6. **Pérdida del teléfono.** Hoy el rescate no quita el autenticador perdido: el administrador entra, registra una passkey y recién entonces puede reemplazarlo. La salida limpia («el rescate quita los métodos») es la 1.26.0 del paquete, que está planificada aparte.
7. **Alcance de roles.** Sólo `administrador`. Jefatura y supervisor (que ven datos sensibles) quedan fuera; sumarlos es cambiar una línea de la regla, con su propio aviso a las personas.

## Lo que nunca se afloja

- **Encendido, un código de correo no verifica a un administrador que tiene método fuerte.** La única excepción es un código de RESCATE vigente (`CodigoPendiente::esDeRescate()`); no se agregan otras (ni «la primera vez», ni «desde la red municipal», ni una lista de cuentas exentas).
- **La política nunca deja a una cuenta sin ningún método:** el mínimo se sube sólo a quien ya lo cumple. No se cambia `'metodo_minimo' => null` en `config/muni-mfa.php`.
- **`mfa.fuerte` nunca deja pasar por una cabecera del cliente.** `X-Inertia` sólo elige la forma del desvío. No se exime a Livewire ni a las peticiones JSON.
- **El destino del desvío es `route('mfa.metodos')`, fijo.** Nunca sale de la petición ni de la sesión.
- **Las exenciones de `mfa.fuerte` son nombres de ruta exactos** (más `filament.*.auth.logout`). No se agrega un comodín que alcance al panel.
- **El alias `mfa` sigue siendo el del paquete.** No se envuelve, no se reemplaza y no se crea `App\Http\Middleware\ExigirSegundoFactor`.
- **Sin migraciones y sin tocar `vendor/`.** Si algo pareciera necesitarlo, se escribe `bloqueo.md`.
- **Sin estado en memoria del servidor.** Ninguna clase nueva guarda propiedades estáticas ni se registra como singleton.
- **El interruptor nace apagado** en `config/features.php`. No se enciende en ningún seeder, comando ni prueba que deje estado, y no se suma a `demo:preparar-contexto`.
- **Los tests no se debilitan.** Los archivos nuevos se copian tal cual. De los existentes sólo cambian `CambiadorDeInterruptoresTest.php` (la lista pasa a nombrar tres interruptores) e `InterruptoresDelSistemaPaginaTest.php` (un caso ve los tres). `RescateDelSegundoFactorTest.php`, `UltimoAdministradorProtegidoTest.php`, `MfaDelPaqueteTest.php`, `MfaSinCopiaPropiaTest.php`, `GateMfaLivewireTest.php` y `ApiExigeSegundoFactorTest.php` no se tocan.
- **Nada de datos personales nuevos:** no se guarda una fecha por persona ni se registra en ningún log el correo de quien quedó obligado.

## Fuera de alcance

- **Encender el interruptor** en cualquier ambiente y avisar a los administradores.
- **Cualquier cambio en `muni-graneros/laravel-muni-mfa`**: la política por rol dentro del paquete (1.27.0), el rescate que quita los métodos (1.26.0), un texto propio en «Métodos de verificación», el comando `panel:mfa-fuerte-pendientes` y los eventos de auditoría `mfa.fuerte_*` del diseño.
- **La adopción en los otros sistemas municipales** (paginaweb, discapacidad, dispositivos, rrhh, control-acceso).
- **Un plazo de gracia por cuenta** (columna `users.mfa_fuerte_exigido_desde` y su migración).
- **Extender la exigencia a jefatura, supervisor u operador**, y a la app de terreno (su segundo factor es otro interruptor, `segundo-factor-de-terreno`).
- **Cerrar las sesiones abiertas al encender** y avisar por correo al titular cada vez que se registra un método.
- **Cubrir la subida y la previsualización temporal de Livewire y el grupo `filament.actions`** con `mfa.fuerte`.
- **Una pantalla intermedia propia** que explique la exigencia antes de «Métodos de verificación», y sumar el aviso a los recorridos visuales, al manual o al video tutorial.
- **Un listado en el panel de qué administradores siguen sin método fuerte.**
- **La cuenta administradora del entorno de demostración** (`CuentasDemo`, `SesionesDeDemoController`): no se le registra un método ni se la exime.
- `git push`, PR, merge, despliegue y cualquier acción sobre producción o sobre el repositorio de secretos.

PLAN_LISTO
