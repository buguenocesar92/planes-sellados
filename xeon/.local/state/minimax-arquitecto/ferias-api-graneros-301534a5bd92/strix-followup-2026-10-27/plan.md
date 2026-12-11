## Diagnóstico

- Estado leído: rama `feature/claude-api-inscripciones`, commit actual `fc54069`; el árbol ya tiene cambios ajenos en `.env.example` y `.worktrees/` sin trackear. No deben tocarse.
- No existe en el repositorio un informe Strix ni una crítica anterior versionada. Los informes mencionados están fuera del alcance de lectura indicado; por tanto, el commit exacto analizado por la corrida del 27-oct no puede demostrarse desde este repositorio.
- Hallazgo 1: ya corregido en `ea4e7a7`, commit que introdujo el estado actual de `app/Policies/UserPolicy.php:28-49`. `update()`:
  - rechaza cuentas `super_admin` en `app/Policies/UserPolicy.php:48`;
  - rechaza que el delegado se edite a sí mismo en `app/Policies/UserPolicy.php:48`;
  - permite al `super_admin` administrar cuentas en `app/Policies/UserPolicy.php:40-42`.
  La creación/asignación del rol también está protegida por `app/Filament/Resources/UserResource.php:102-127` y por el candado de modelo cubierto en `tests/Feature/CandadoDeRolAdministradorTest.php:52-84`.
  Cobertura existente:
  - `tests/Feature/EscaladaDePrivilegiosTest.php:34-63`;
  - `tests/Feature/EscaladaDeRolesTest.php:64-154`;
  - `tests/Feature/CandadoDeRolAdministradorTest.php:52-84`.
- Hallazgo 2: pendiente. `app/Listeners/RegistrarAcceso.php:39-47` persiste el correo crudo en `properties['cuenta']`. El test actual `tests/Feature/RegistroDeAccesosTest.php:27-36` exige precisamente ese comportamiento y debe cambiarse.
- Hallazgo 3: pendiente. `app/Notifications/Auth/RestablecerContrasenaNotification.php:37-39` delega la URL a `Filament::getResetPasswordUrl()`, cuyo origen puede depender del host de la petición. `config/app.php:17-29` no declara `url`; `AppServiceProvider` solo fuerza HTTPS en `app/Providers/AppServiceProvider.php:365-368`.
- La aplicación ya considera `APP_URL` obligatorio y público en producción: `app/Support/Seguridad/ArranqueDeProduccion.php:203-214` rechaza URLs no HTTPS o locales. Por eso corresponde fijar el origen raíz con `APP_URL`; no introducir `TrustHosts` con una lista nueva de dominios que no existe en el repositorio.

## Tarea 1: Triage verificable de los tres hallazgos

Archivos a modificar: ninguno.

Archivos a revisar:

- `app/Policies/UserPolicy.php`
- `app/Filament/Resources/UserResource.php`
- `app/Listeners/RegistrarAcceso.php`
- `app/Notifications/Auth/RestablecerContrasenaNotification.php`
- `config/app.php`
- `app/Providers/AppServiceProvider.php`
- `tests/Feature/EscaladaDePrivilegiosTest.php`
- `tests/Feature/EscaladaDeRolesTest.php`
- `tests/Feature/CandadoDeRolAdministradorTest.php`
- `tests/Feature/RegistroDeAccesosTest.php`
- `tests/Feature/CorreosDeCuentaTest.php`
- `tests/Feature/CorreoRestablecerContrasenaTest.php`

Resultado obligatorio:

| Hallazgo | Estado | Evidencia |
|---|---|---|
| Escalada horizontal→vertical | Ya corregido | `UserPolicy.php:40-48`; commits `ea4e7a7` y estado actual `fc54069`; tests indicados arriba |
| Correo crudo en `activity_log` | Pendiente | `RegistrarAcceso.php:42-46` |
| Host header en enlace de recuperación | Pendiente | `RestablecerContrasenaNotification.php:37-39`; falta raíz URL fija |

La corrida Strix del 27-oct no debe darse por válida todavía: el repositorio no contiene su commit objetivo ni el informe. Como el estado actual aún contiene los hallazgos 2 y 3, debe repetirse sobre el commit final.

Comando de verificación del triage:

```bash
git rev-parse HEAD
git log --oneline -- app/Policies/UserPolicy.php app/Listeners/RegistrarAcceso.php app/Notifications/Auth/RestablecerContrasenaNotification.php
```

Salida esperada:

- `fc54069...` como commit actual antes de implementar;
- solo `ea4e7a7` como commit histórico que contiene la corrección de `UserPolicy`;
- ningún commit posterior que corrija los hallazgos 2 o 3.

Criterios de aceptación:

- El hallazgo 1 no genera cambios de código.
- Los tests existentes de escalada permanecen intactos y siguen cubriendo actualización, creación y asignación de `super_admin`.
- Los hallazgos 2 y 3 quedan explícitamente marcados como pendientes antes de las tareas siguientes.
- No se afirma que Strix está limpio hasta ejecutar una corrida nueva sobre el estado final.

## Tarea 2: Minimizar el identificador del login fallido

Archivos exactos a modificar:

- `app/Listeners/RegistrarAcceso.php`
- `tests/Feature/RegistroDeAccesosTest.php`

Zona sensible: `app/Listeners/` requiere revisión reforzada porque procesa autenticación y auditoría.

Cambio exacto:

En `RegistrarAcceso::alFallar()`, eliminar `cuenta` con el correo crudo y reemplazarlo por `cuenta_hash`.

Contrato:

```php
'cuenta_hash' => hash_hmac(
    'sha256',
    mb_strtolower(trim((string) ($evento->credentials['email'] ?? ''))),
    (string) config('app.key'),
),
```

Si no existe correo, no debe crearse un hash de cadena vacía. El contrato recomendado es:

```php
'cuenta_hash' => filled($evento->credentials['email'] ?? null)
    ? hash_hmac(
        'sha256',
        mb_strtolower(trim((string) $evento->credentials['email'])),
        (string) config('app.key'),
    )
    : null,
```

No guardar `password`, `email`, `cuenta` ni ningún otro identificador crudo.

Trade-off forense: se conserva la capacidad de correlacionar intentos contra el mismo identificador normalizado, pero se pierde la lectura directa del correo. El HMAC evita exponer PII y dificulta tablas de diccionario sin la clave de aplicación; la clave debe seguir únicamente en configuración de entorno, nunca en código, logs o tests de producción.

Test TDD completo para reemplazar el test actual de correo crudo en `tests/Feature/RegistroDeAccesosTest.php`:

```php
it('registra una huella correlacionable sin guardar el correo crudo', function () {
    config(['app.key' => 'clave-de-prueba-no-productiva']);

    event(new Failed('web', null, [
        'email' => '  Quien@Ejemplo.cl ',
    ]));

    $registro = Activity::query()
        ->where('description', 'ingreso fallido')
        ->first();

    $esperada = hash_hmac(
        'sha256',
        'quien@ejemplo.cl',
        'clave-de-prueba-no-productiva',
    );

    expect($registro)->not->toBeNull()
        ->and($registro->properties['cuenta_hash'])->toBe($esperada)
        ->and($registro->properties->toJson())->not->toContain('Quien@Ejemplo.cl')
        ->and($registro->properties->toJson())->not->toContain('quien@ejemplo.cl')
        ->and($registro->properties->toJson())->not->toContain('"cuenta"');
});
```

Test adicional completo para entrada sin correo:

```php
it('no crea una huella de cuenta cuando el fallo no trae correo', function () {
    event(new Failed('web', null, []));

    $registro = Activity::query()
        ->where('description', 'ingreso fallido')
        ->first();

    expect($registro)->not->toBeNull()
        ->and($registro->properties->get('cuenta_hash'))->toBeNull()
        ->and($registro->properties->toJson())->not->toContain('"cuenta"');
});
```

Debe conservarse el test existente `no guarda la contraseña intentada`; únicamente debe dejar de esperar `properties['cuenta']`.

Comandos exactos:

```bash
php -d memory_limit=1G ./vendor/bin/pest tests/Feature/RegistroDeAccesosTest.php
./vendor/bin/phpstan analyse --level=8 --memory-limit=1G --no-progress
```

Salida esperada:

```text
Tests: ... passed
PHPStan: No errors
```

Criterios de aceptación:

- `activity_log.properties` nunca contiene el correo crudo.
- El mismo correo, con mayúsculas o espacios distintos, produce la misma huella.
- Correos distintos producen huellas distintas.
- No se persiste la contraseña.
- Se conserva `ip_hash`, `dispositivo`, `cuando` y la descripción `ingreso fallido`.
- No se añaden valores sensibles a fixtures, logs, allowlists ni código.

## Tarea 3: Fijar el origen de enlaces de recuperación

Archivos exactos a modificar:

- `config/app.php`
- `app/Providers/AppServiceProvider.php`
- `tests/Feature/CorreoRestablecerContrasenaTest.php`
- `tests/Feature/CorreosDeCuentaTest.php`, solo si el ajuste requiere actualizar la expectativa existente.

No modificar `bootstrap/app.php` para añadir `TrustHosts`: el despliegue municipal ya tiene `APP_URL` validado por `ArranqueDeProduccion`, pero no tiene una lista versionada de hosts reales. `TrustHosts` exigiría crear y mantener un nuevo contrato de configuración de dominios y aliases.

Cambios exactos:

En `config/app.php`, añadir junto a `name`:

```php
'url' => env('APP_URL', 'http://localhost'),
```

En `AppServiceProvider::boot()`, antes de generar enlaces y junto a la configuración de URL existente:

```php
URL::forceRootUrl((string) config('app.url'));

if ($this->app->environment('production')) {
    URL::forceScheme('https');
}
```

El origen debe salir de `config('app.url')`, nunca de `Request::getHost()`, `url()->current()` ni de un `Host` recibido.

Test TDD completo de comportamiento en `tests/Feature/CorreoRestablecerContrasenaTest.php`:

```php
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use Illuminate\Support\Facades\URL;
use Illuminate\Support\Str;

it('no usa un Host falsificado para el enlace de recuperación', function () {
    config(['app.url' => 'https://sistema.ejemplo.cl']);
    URL::forceRootUrl('https://sistema.ejemplo.cl');

    $usuario = User::factory()->create();
    $token = Str::uuid()->toString();

    $respuesta = $this
        ->withHeader('Host', 'atacante.example')
        ->get('/__prueba-enlace-recuperacion', function () use ($usuario, $token) {
            $correo = (new RestablecerContrasenaNotification($token))->toMail($usuario);

            return response((string) collect($correo->viewData)->get('url'));
        });

    expect($respuesta->getContent())
        ->toStartWith('https://sistema.ejemplo.cl/')
        ->not->toContain('atacante.example');
});
```

Si el helper de ruta anterior no es compatible con la versión instalada, usar este test completo equivalente con una ruta registrada dentro del test:

```php
use App\Models\User;
use App\Notifications\Auth\RestablecerContrasenaNotification;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\Facades\URL;
use Illuminate\Support\Str;

it('no usa un Host falsificado para el enlace de recuperación', function () {
    config(['app.url' => 'https://sistema.ejemplo.cl']);
    URL::forceRootUrl('https://sistema.ejemplo.cl');

    $usuario = User::factory()->create();
    $token = Str::uuid()->toString();

    Route::get('/__prueba-enlace-recuperacion', function () use ($usuario, $token) {
        $correo = (new RestablecerContrasenaNotification($token))->toMail($usuario);

        return response((string) collect($correo->viewData)->get('url'));
    });

    $respuesta = $this
        ->withHeader('Host', 'atacante.example')
        ->get('/__prueba-enlace-recuperacion');

    expect($respuesta->getContent())
        ->toStartWith('https://sistema.ejemplo.cl/')
        ->not->toContain('atacante.example');
});
```

Test completo de contrato de configuración en el mismo archivo:

```php
it('el proveedor fija el origen de URLs desde APP_URL', function () {
    $proveedor = (string) file_get_contents(app_path('Providers/AppServiceProvider.php'));

    expect($proveedor)
        ->toContain("URL::forceRootUrl((string) config('app.url'));")
        ->toContain("URL::forceScheme('https');");
});
```

Comandos exactos:

```bash
php -d memory_limit=1G ./vendor/bin/pest tests/Feature/CorreoRestablecerContrasenaTest.php tests/Feature/CorreosDeCuentaTest.php
./vendor/bin/phpstan analyse --level=8 --memory-limit=1G --no-progress
```

Salida esperada:

```text
Tests: ... passed
PHPStan: No errors
```

Criterios de aceptación:

- Un `Host: atacante.example` nunca aparece como host del enlace.
- El enlace conserva la ruta del panel, el token generado en runtime y la firma.
- En producción, `APP_URL` debe ser HTTPS y dominio municipal; `ArranqueDeProduccion` sigue siendo la validación de despliegue.
- No se añade una allowlist de hosts inventada.
- No se modifica `bootstrap/app.php` ni se confía en `TrustHosts` sin conocer los hosts reales del municipio.

## Tarea 4: Suite completa, análisis estático y estado verificable de Strix

Archivos a modificar: ninguno, salvo que el preflight identifique un secreto real en un archivo concreto. No modificar `.env.example` ni `.worktrees/` por su estado ajeno actual.

Preflight de secretos:

```bash
gitleaks dir . --no-banner --redact --config .gitleaks.toml
gitleaks git . --no-banner --redact --config .gitleaks.toml
```

Salida esperada:

```text
no leaks found
```

Si gitleaks bloquea:

1. Usar únicamente la ruta y línea reportadas por gitleaks; no imprimir el valor.
2. Redactar el valor en ese archivo exacto, sin tocar la historia.
3. No agregarlo a `.gitleaks.toml`; la allowlist solo admite falsos positivos.
4. Repetir ambos comandos hasta obtener `no leaks found`.

Verificación completa:

```bash
php -d memory_limit=1G ./vendor/bin/pest
./vendor/bin/phpstan analyse --level=8 --memory-limit=1G --no-progress
```

Salida esperada:

```text
Tests: ... passed
PHPStan: No errors
```

Corrida final de Strix:

```bash
export STRIX_GUARD_MAX_BUDGET=20
export STRIX_GUARD_API_KEY_FILE="$HOME/.config/anthropic/arquitecto-api.key"

/home/cesar/Dev/reports/seguridad-octubre-2026/strix/campana-claude.sh \
    /home/cesar/Dev/muni/ferias-api-graneros
```

Precondiciones obligatorias:

- al menos 12 GB libres;
- `STRIX_GUARD_API_KEY_FILE` apunta a un archivo legible, sin imprimir su contenido;
- existe y se usa la allowlist `~/Dev/scripts/strix-guard/allowlist/ferias-api-graneros.toml`;
- la corrida es deep y usa el repositorio final, después de los cambios;
- el tope no puede aumentarse sin autorización explícita.

Informe esperado:

```text
/home/cesar/Dev/informes/strix-guard/2026-10-27/ferias-api-graneros.md
```

Si la ejecución se realiza en otra fecha, usar:

```text
/home/cesar/Dev/informes/strix-guard/<YYYY-MM-DD>/ferias-api-graneros.md
```

Criterios de aceptación:

- El informe se genera sobre el commit final, no sobre `fc54069`.
- El informe identifica el commit analizado.
- No quedan hallazgos `HIGH` pendientes.
- Los tres hallazgos MEDIUM del 26-oct aparecen como corregidos o descartados con evidencia.
- El resultado de Strix, la salida de Pest, PHPStan y gitleaks quedan registrados sin secretos.
- No hacer commit, push, PR, merge, deploy ni modificar Coolify.

## Fuera de alcance

- No tocar `.env.example`, `.worktrees/` ni cambios ajenos.
- No leer, copiar, imprimir ni resumir contraseñas, tokens, API keys, certificados, `.env` o archivos SOPS.
- No modificar la historia Git ni usar `git reset --hard`, `git checkout`, `git clean` o `stash`.
- No cambiar ramas troncales ni crear commits directamente en `main`, `master` o `develop`.
- No introducir `TrustHosts` sin una lista municipal real de hosts.
- No cambiar políticas no relacionadas, rutas públicas, Filament UI, Livewire, base de datos ni despliegue.
- No publicar, hacer push, abrir PR, fusionar ni desplegar.

PLAN_LISTO
