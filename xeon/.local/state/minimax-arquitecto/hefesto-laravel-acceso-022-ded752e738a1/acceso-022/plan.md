# Plan: acceso **versión 0.3.0** — tope atómico, tokens exentos explícitos, marca atada a la política y convivencia con hefesto-laravel-mfa

v9 (v2: crítica informal de Gemini; v3, v4, v6, v7, v8 y v9: críticas de Copilot; v5: crítica informal de Opus). v2 incorporó una crítica informal de Gemini (gemini-4-neon-high, `critica-gemini.md`, 9 objeciones,
todas aceptadas). Zona sensible: la crítica formal antes de sellar la hace un subagente Opus de
solo lectura (regla de dev-8a; agy solo revisa) y se anota en la sección «Crítica de Opus».

**Versión: 0.3.0** (decisión de dev-8a: cambio incompatible en 0.x). El slug
`acceso-022` y la rama se conservan por nombre; no indican la versión.

Rama `feature/acceso-022-seguridad` desde `origin/develop` @ 93df29d. Worktree
`~/ai-worktrees/hefesto-laravel-acceso-022`.

**Dependencia: acceso 0.2.1** (`feature/acceso-sso-exige-mfa`, worktree
`~/ai-worktrees/hefesto-laravel-acceso-sso-mfa`) toca `config/acceso.php`,
`src/Http/Middleware/TwoFactorAuthentication.php` (solo comentarios, `:32-34` y
`:87-88`), `src/Exenciones/SesionSso.php` y `tests/Http/ExencionesTest.php`. Este
plan no se sella ni se construye hasta que 0.2.1 esté en `origin/develop`. Al
entrar: `git merge origin/develop` en esta rama, ajustar las líneas citadas acá
si se movieron (los nombres de símbolo mandan sobre los números) y recién ahí sellar.

Origen: auditoría dev-e7 (`~/Dev/reports/personal/auditoria-hefesto-indice-20261201.md:41-43`,
tablero `auditoria-hefesto-medias-tablero-20261201.md:92-98`) y
`~/ai-worktrees/hefesto-laravel-acceso-sso-mfa/.superpowers/minimax/acceso-sso-mfa/siguientes.md`.
Coordinado con la spec de mfa 0.3.0
(`~/ai-worktrees/hefesto-laravel-mfa-todos-los-canales/docs/superpowers/specs/2026-12-01-mfa-todos-los-canales-design.md:80-82,143-144,189-192`).

Comandos: `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts` (ruta fija de la skill); todos
los `bash $S/...` del plan se corren desde la raíz del worktree.

## Diagnóstico

- **ACC-01, tope de contraseña con carrera.** `src/Filament/Ingresar.php:68`
  llama a `puedeSeguirIntentando()`, que decide con `RateLimiter::tooManyAttempts`
  (`:167`); el intento se cuenta recién en el `catch` (`:87` → `contarIntentoFallido`,
  `RateLimiter::hit` en `:197-198`), después de `parent::authenticate()` (`:81`,
  bcrypt de decenas de ms). N peticiones paralelas leen el contador en cero y
  TODAS comparan la contraseña antes de que cuente la primera: el tope por
  cuenta (5) y por origen (20) se atraviesan con concurrencia. El patrón correcto
  ya está en el paquete: `src/Livewire/VerificarMfa.php:111-125` y `:138`
  (`RateLimiter::hit(...) > $tope`, incremento atómico de la caché, antes de comparar).
  Filament dispara `Illuminate\Auth\Events\Attempting` justo antes de comparar
  la credencial (`vendor/filament/filament/src/Auth/Pages/Login.php`, `fireAttemptingEvent`
  antes de `validateCredentials`): es el punto de la ventana que miden los tests.
- **ACC-02, cualquier token Sanctum exime.** `src/Http/Middleware/TwoFactorAuthentication.php:83`
  y `:152-161` (`entroConTokenDeApi`): con `acceso.mfa.eximir_tokens_api` (`config/acceso.php:161`)
  basta `is_a($token, 'Laravel\Sanctum\PersonalAccessToken')`, sin mirar habilidades:
  un token `*` (lo que deja `createToken()` sin habilidades) o con habilidades
  vacías salta el segundo factor. mfa 0.3.0 corrige lo mismo (MFA-02) con
  `abilities_exentas`; este plan usa la misma regla y el mismo nombre.
- **ACC-03, MFA apagada deja sesiones «verificadas».** `src/Livewire/VerificarMfa.php:67-68`
  llama a `TwoFactorAuthentication::marcar()` cuando `acceso.mfa.activa` es false.
  La marca (`TwoFactorAuthentication.php:43-49`) guarda solo el id de la cuenta y
  vive toda la sesión; `estaVerificada()` (`:55-67`) no sabe bajo qué política se
  escribió. Al reencender el factor, esas sesiones pasan sin haber visto un código.
  El middleware ya deja pasar todo con el factor apagado (`:73-75`), así que la
  marca no hace falta para nada en ese estado.
- **Choque con hefesto-laravel-mfa.** Mismo alias `mfa`
  (`src/HefestoAccesoServiceProvider.php:56`), misma ruta `mfa.verify`
  (`:131-133`, redirección en `TwoFactorAuthentication.php:109`), misma marca
  `auth.two_factor_verified` (`TwoFactorAuthentication.php:43`) y mismas llaves
  de limitador `mfa:{id}` y `mfa-dia:{id}` (`VerificarMfa.php:116,135`; la spec de
  mfa las usa en `:304-306`). Además `mfa-envio:{id}` (`:240`) y la clave de sesión
  `mfa.codigo_visible` (`:42`) están en el espacio de nombres del otro paquete.
  El que arranca segundo pisa el alias; una marca de uno cuenta para el otro; los
  topes de uno bloquean al otro. Usos del alias: `src/Filament/HefestoAcceso.php:39`,
  `HefestoAccesoServiceProvider.php:99,105`; de la ruta: `src/Candados/CandadosDeAcceso.php:216,433,472,497`,
  `config/acceso.php:158`; del alias en candados: `CandadosDeAcceso.php:396`.
  mfa 0.3.0 se queda con `hefesto-mfa`, `hefesto-mfa.verificado`, `hefesto-mfa.verify`
  en `/mfa/verificar` y llaves `hefesto-mfa.*`; acceso toma `hefesto-acceso.*`.
- **Adoptantes.** Ningún `composer.json` de `~/Dev/personal/*` (checkout actual)
  ni `hefesto-scaffold` requiere `hefesto/laravel-acceso` (grep de 2026-12-01): los
  renombres no rompen ningún sistema hoy. Se documentan igual como incompatibles.
- Línea base: suite completa en verde sobre `origin/develop` con 0.2.1 integrada; `verificacion.txt`
  registra ese commit al sellar.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No.** Son cuatro arreglos de causa: decidir con el valor de
`hit` (patrón ya usado en `VerificarMfa`), una condición más en una función,
un valor de marca más rico con su comparación, y constantes de nombre. No hay
tres variantes ni acoplamiento probado que pida Strategy/Adapter.

## Contrato final (lo que implementa el constructor)

### Nombres públicos (Tarea 4)

| Qué | 0.2.x | 0.3.0 | Dónde |
|---|---|---|---|
| Alias del middleware de segundo factor | `mfa` | `hefesto-acceso.mfa` | `TwoFactorAuthentication::ALIAS` (constante pública nueva) |
| Nombre de la ruta de verificación | `mfa.verify` | `hefesto-acceso.mfa.verify` | config `acceso.mfa.nombre_ruta` (nueva, ese valor por omisión) |
| URI de la pantalla | `/verificar-mfa` | sin cambio | `acceso.mfa.ruta_verificacion` (mfa 0.3.0 usa `/mfa/verificar`) |
| Marca de sesión | `auth.two_factor_verified` | `hefesto-acceso.mfa.verificado` | `TwoFactorAuthentication::MARCA` |
| Limitadores del código | `mfa:{id}`, `mfa-dia:{id}`, `mfa-envio:{id}` | `hefesto-acceso.mfa:{id}`, `hefesto-acceso.mfa-dia:{id}`, `hefesto-acceso.mfa-envio:{id}` | `VerificarMfa`, constantes públicas `LIMITADOR = 'hefesto-acceso.mfa:'`, `LIMITADOR_DIARIO = 'hefesto-acceso.mfa-dia:'`, `LIMITADOR_ENVIOS = 'hefesto-acceso.mfa-envio:'` (con los dos puntos; se les concatena el id) |
| Código visible en sesión | `mfa.codigo_visible` | `hefesto-acceso.mfa.codigo_visible` | `VerificarMfa::CLAVE_CODIGO_VISIBLE` |

- `HefestoAccesoServiceProvider`: `aliasMiddleware(TwoFactorAuthentication::ALIAS, ...)`;
  NO registra el alias `mfa` ni la ruta `mfa.verify` (sin nombres heredados:
  no hay adoptantes). La subida y la previsualización de Livewire (`:96-106`) usan
  `TwoFactorAuthentication::ALIAS`. La ruta se nombra con `acceso.mfa.nombre_ruta`
  (si no es string no vacío, `'hefesto-acceso.mfa.verify'`).
- `HefestoAcceso::register()` (`src/Filament/HefestoAcceso.php:39`):
  `->authMiddleware(['sesion.acotada', TwoFactorAuthentication::ALIAS])`.
- `TwoFactorAuthentication`: método estático público `nombreDeRuta(): string`
  (config `acceso.mfa.nombre_ruta`, con el mismo respaldo); la redirección de `:109`
  usa `redirect()->route(self::nombreDeRuta())`. `nombreDeRuta()` cae a
  `'hefesto-acceso.mfa.verify'` si el valor no es string, está vacío o contiene `*`.
  `estaExento()` exime SIEMPRE la ruta de ese nombre, por comparación EXACTA (no `routeIs`, que
  acepta comodines): `$ruta = $request->route(); if ($ruta instanceof \Illuminate\Routing\Route
  && $ruta->getName() === self::nombreDeRuta()) { return true; }`, además de `rutas_exentas` (un
  sistema con TOTP que cambia el nombre no puede quedar en bucle).
- `config/acceso.php`: `'nombre_ruta' => 'hefesto-acceso.mfa.verify'` en el bloque
  `mfa` (junto a `ruta_verificacion`); `rutas_exentas` por omisión pasa a
  `['hefesto-acceso.mfa.verify', 'mfa.setup', 'filament.*.auth.logout']`. Comentario
  del bloque: qué es `nombre_ruta`, que los sistemas con TOTP ponen ahí el nombre de su ruta
  y que esa ruta queda EXENTA del segundo factor (nunca el nombre de una pantalla protegida).
- `CandadosDeAcceso`: toda `route('mfa.verify'...)` → `route(TwoFactorAuthentication::nombreDeRuta()...)`;
  `:396` lee `getMiddleware()[TwoFactorAuthentication::ALIAS]`; `:456` usa
  `->withSession(TwoFactorAuthentication::sesionVerificada($usuario))` (ver ACC-03).
  Docblocks y mensajes que digan «mfa» como nombre de alias/ruta, actualizados.
- `sesion.acotada`, `sesion.no.recordada`, el evento de navegador `mfa-fallido`,
  `ruta_enrolamiento` (`mfa.setup`, ruta del sistema) y las clases CSS `mfa*` NO
  cambian (no chocan con mfa 0.3.0).

### ACC-01 (Tarea 1)

En `Ingresar::authenticate()` (`src/Filament/Ingresar.php:63-114`):
- `puedeSeguirIntentando()` se reemplaza por `private function reservarIntento(string $llaveCuenta, string $llaveOrigen): bool`:
  - con `acceso.intentos.limitar` apagado devuelve `true` sin contar;
  - `$ventana = max(1, (int) config('acceso.intentos.ventana_segundos', 60))`;
  - topes con piso 1: `max(1, (int) config('acceso.intentos.por_origen', 20))` y
    `max(1, (int) config('acceso.intentos.por_cuenta', 5))`;
  - en orden **origen → cuenta**: `if (RateLimiter::hit($llave, $ventana) > $tope)` envía la
    misma notificación de hoy (`getRateLimitedNotification(new TooManyRequestsException(...))?->send()`)
    y devuelve `false`. Si el origen ya rebasó, la llave de la cuenta NO se toca: un origen
    bloqueado no puede seguir gastando el cupo de cuentas ajenas (sin esto, una sola IP
    bloquearía todas las cuentas con 5 peticiones por correo, saltándose el tope por origen);
  - si no, `true`.
- Se llama ANTES de leer `remember` y de `parent::authenticate()`, como hoy `:68`.
- Atomicidad: `RateLimiter::hit` usa `Cache::increment`, atómico en Redis (store de producción de
  Hefesto, colas Redis/Horizon), memcached y database con bloqueo; NO entre workers con `array` o
  `file`. El docblock de `reservarIntento()` y el README lo dicen: el tope exige un store de caché
  compartido y atómico. Los tests prueban el orden, no la concurrencia real.
- `contarIntentoFallido()` desaparece. El `try/catch (ValidationException)` también: queda
  `$respuesta = parent::authenticate();` y se borra el `use Illuminate\Validation\ValidationException;`
  si queda sin uso.
- Un acierto sigue limpiando los dos cupos (`:104-105`). Si `parent::authenticate()`
  devuelve `null` (desafío MFA propio de Filament, que estos sistemas no usan) el
  intento queda contado: es aceptable y se dice en el comentario.
- Actualizar el docblock de clase (`:32-41`: «cuentan SOLO los fallos» pasa a «cuentan
  cada intento ANTES de comparar —con el incremento atómico de `hit`— y un acierto
  limpia el cupo») y los de los métodos tocados. `rateLimit()` vacío (`:135-138`) se queda.

### ACC-02 (Tarea 2)

- `config/acceso.php`: se BORRA `'eximir_tokens_api' => false` y se agrega
  `'abilities_exentas' => []` en el bloque `mfa`, con comentario: vacía = ningún
  token se exime; un token se exime solo si es un `PersonalAccessToken` real con
  habilidades explícitas, TODAS en esta lista, ninguna `*`; `*` en la lista se ignora.
  Sin variable de entorno.
- `TwoFactorAuthentication::entroConTokenDeApi()` (`:152-161`):
  - `$exentas` = strings no vacíos de `(array) config('acceso.mfa.abilities_exentas', [])`, sin `'*'`; vacío → `false`;
  - `$usuario` sin `currentAccessToken` → `false`; el token debe ser `is_a(..., 'Laravel\Sanctum\PersonalAccessToken')`;
  - `$abilities = $token->abilities ?? null` (en Sanctum es un atributo con cast a array;
    leer con `data_get($token, 'abilities')` para no depender de la clase);
  - `false` si `$abilities` no es array o no es lista (`array_is_list`), está vacía, contiene `'*'`, o algún elemento
    no es string no vacío o no está (`in_array(..., true)`) en `$exentas`; si no, `true`.
  - además la petición tiene que haberse autenticado con ESE token (`entroConTokenDeApi` recibe la
    `Request`). Con Sanctum real, el guard solo cuelga un `PersonalAccessToken` cuando autenticó
    por bearer (`findToken`: id del prefijo y sha256 del secreto); por cookie cuelga un
    `TransientToken`. Defensa en profundidad, réplica de `findToken` sin llamarla: `bearerToken()`
    no vacío; si trae `|`, el prefijo es igual (como string) a `data_get($token, 'id')` y el secreto
    es lo que sigue; si no, el valor entero; `hash_equals(data_get($token, 'token'), hash('sha256', $secreto))`;
    y el token es de esta cuenta (`tokenable_id` igual como string a `getAuthIdentifier()`,
    `tokenable_type` igual a `$usuario->getMorphClass()` si es Eloquent).
  - y la ruta autentica con el guard `sanctum`: alguno de sus `gatherMiddleware()` es string
    `auth:...` cuya lista de guards (lo que sigue a `auth:`, separado por comas) contiene `sanctum`.
    Con `auth:web` (o sin `auth:sanctum`) el token no se exime aunque todo lo demás coincida;
  - y la ruta exige habilidades de Sanctum: `$request->route()` es `Illuminate\Routing\Route` y
    alguno de sus `gatherMiddleware()` es string que empieza con `abilities:`, `ability:`,
    `Laravel\Sanctum\Http\Middleware\CheckAbilities` o `Laravel\Sanctum\Http\Middleware\CheckForAnyAbility`.
    En una ruta sin esa autorización, el token no se exime aunque sus habilidades estén en la lista.
  - Cualquier fallo → no exime.
  - `eximir_tokens_api` ya no se lee en ningún lado (un `.env`/config viejo con `true` no exime nada).
  - Docblock: la regla nueva y que es la misma de mfa 0.3.0 (MFA-02).

### ACC-03 (Tarea 3)

- `TwoFactorAuthentication::marcar(Authenticatable $usuario)`: si `! config('acceso.mfa.activa', true)`
  hace `session()->forget(self::MARCA)` y vuelve sin marcar. Si no, guarda
  `['tipo' => $usuario::class, 'cuenta' => $usuario->getAuthIdentifier(), 'politica' => self::huellaDePolitica()]`.
  `tipo` distingue dos modelos (o guards con proveedores distintos) que comparten id.
- `public static function huellaDePolitica(): string` = `hash('sha256', 'hefesto-acceso.mfa|activa|'.$version)`
  con `$version = (string) config('acceso.mfa.version_politica', '1')` (escalares; otro tipo → `'1'`).
- `estaVerificada()`: `true` solo si la marca es array, `tipo` es string idéntico a `$usuario::class`,
  `cuenta` es `int|string` igual
  (comparando como string) al id `int|string` de la cuenta, y `politica` es string
  idéntico (`hash_equals`) a `huellaDePolitica()`. Una marca escalar (formato 0.2.1) no vale.
- `public static function sesionVerificada(Authenticatable $usuario): array`, con PHPDoc
  `@return array<string, array{tipo: class-string, cuenta: int|string, politica: string}>` (PHPStan nivel 8), devuelve
  `[self::MARCA => <el mismo valor que escribiría marcar() con el factor encendido>]`,
  para `withSession()` en candados y pruebas.
- `config/acceso.php`, bloque `mfa`: `'version_politica' => env('MFA_VERSION_POLITICA', '1')`,
  con comentario: subirla invalida todas las marcas (todas las sesiones vuelven a
  pedir el código). Subirla (README y comentario, lista explícita): (a) tras encender el factor en
  un sistema que lo tuvo apagado; (b) tras ampliar `roles_exigidos` o quitar exenciones
  (`acceso.exenciones`, `rutas_exentas`, `paths_exentos`); (c) ante sospecha de un código o casilla
  comprometidos o un incidente de sesión. Se sube en el mismo despliegue que el cambio de config.
  `version_politica` NO invalida tokens de API: ampliar `abilities_exentas` exime de inmediato a
  los tokens ya emitidos con esas habilidades (es retroactivo). Antes de ampliarla se revisan los
  tokens existentes con esas habilidades y se revocan o reemiten los que no deban quedar exentos;
  el README y el comentario de la config lo dicen con esas palabras.
  Las marcas no hashean esa config a propósito: cambios que no tocan la seguridad (agregar una
  salida exenta) no deben desconectar a toda la organización.
- `VerificarMfa::mount()` (`:67-72`): con el factor apagado ya NO llama a `marcar()`;
  solo redirige (`redirigirTrasVerificar()`).

## Tarea 1: ACC-01 — el tope de contraseña se cuenta antes de comparar

Archivos: `tests/Filament/IngresarCarreraTest.php` (nuevo), `src/Filament/Ingresar.php`.

Primero el test, archivo nuevo `tests/Filament/IngresarCarreraTest.php`, exactamente:

```php
<?php

use Hefesto\Acceso\Candados\CandadosDeAcceso;
use Hefesto\Acceso\Filament\Ingresar;
use Hefesto\Acceso\Support\Acceso;
use Hefesto\Acceso\Tests\Fixtures\Usuario;
use Illuminate\Auth\Events\Attempting;
use Illuminate\Support\Facades\Event;
use Illuminate\Support\Facades\RateLimiter;
use Spatie\Permission\Models\Role;

/**
 * ACC-01: el tope de intentos de contraseña no se puede atravesar con
 * peticiones concurrentes.
 *
 * Comprobar el tope (`tooManyAttempts`) y contar recién en el `catch` deja una
 * ventana del tamaño del bcrypt: N peticiones paralelas leen el contador en
 * cero y TODAS llegan a comparar la contraseña antes de que la primera cuente.
 * El arreglo cuenta primero, con el incremento atómico de `RateLimiter::hit`,
 * y decide por el valor que devuelve (el mismo patrón que `VerificarMfa`).
 *
 * `Attempting` lo dispara Filament justo antes de comparar la credencial: es
 * el punto exacto de la ventana.
 */
function cuentaDeCarrera(string $correo, string $clave = 'Prueba-Segura-2026-x9'): Usuario
{
    Role::findOrCreate(Acceso::rolAdministrador(), 'web');
    $usuario = Usuario::factory()->create(['email' => $correo, 'password' => $clave]);
    $usuario->assignRole(Acceso::rolAdministrador());

    return $usuario;
}

beforeEach(function () {
    config()->set('acceso.intentos.limitar', true);
    config()->set('acceso.intentos.por_cuenta', 5);
    config()->set('acceso.intentos.por_origen', 20);

    RateLimiter::clear(Ingresar::llaveDelOrigen());
});

it('el intento ya está contado en los dos limitadores cuando se compara la contraseña', function () {
    cuentaDeCarrera('ana@example.com');
    $vistos = [];

    Event::listen(Attempting::class, function () use (&$vistos): void {
        $vistos[] = [
            RateLimiter::attempts(Ingresar::llaveDeCuenta('ana@example.com')),
            RateLimiter::attempts(Ingresar::llaveDelOrigen()),
        ];
    });

    CandadosDeAcceso::intentarAcceso('ana@example.com', 'contrasena-que-no-es');

    expect($vistos)->toBe([[1, 1]], 'la contraseña se compara antes de que el intento quede contado');
});

it('CARRERA: una segunda petición que entra mientras la primera compara no pasa del tope', function () {
    // NO es una prueba de concurrencia entre workers: es una simulación
    // determinista del entrelazado. Lo que prueba es el ORDEN (contar antes de
    // comparar). La atomicidad entre workers la da el store de caché de
    // producción (Redis: INCR atómico), no esta prueba.
    // Simulación determinista de dos peticiones concurrentes: la segunda
    // arranca DENTRO de la ventana de la primera (entre su decisión y su
    // conteo). Con tope 1, solo una de las dos puede llegar a comparar.
    config()->set('acceso.intentos.por_cuenta', 1);
    cuentaDeCarrera('ana@example.com');

    $comparaciones = 0;
    $anidada = false;

    Event::listen(Attempting::class, function () use (&$comparaciones, &$anidada): void {
        $comparaciones++;

        if (! $anidada) {
            $anidada = true;
            CandadosDeAcceso::intentarAcceso('ana@example.com', 'otra-contrasena-que-no-es');
        }
    });

    CandadosDeAcceso::intentarAcceso('ana@example.com', 'contrasena-que-no-es');

    expect($comparaciones)->toBe(1, 'dos peticiones concurrentes compararon la contraseña con tope 1')
        ->and(RateLimiter::attempts(Ingresar::llaveDeCuenta('ana@example.com')))->toBe(2, 'la petición anidada no corrió');
});

it('pasado el tope no se compara la contraseña y el rechazo también cuenta', function () {
    config()->set('acceso.intentos.por_cuenta', 2);
    cuentaDeCarrera('ana@example.com');
    $comparaciones = 0;

    Event::listen(Attempting::class, function () use (&$comparaciones): void {
        $comparaciones++;
    });

    CandadosDeAcceso::fallarVeces(4, 'ana@example.com');

    expect($comparaciones)->toBe(2)
        ->and(RateLimiter::attempts(Ingresar::llaveDeCuenta('ana@example.com')))->toBe(4);
});

it('CARRERA por origen: una segunda petición desde el mismo origen no pasa del tope', function () {
    config()->set('acceso.intentos.por_origen', 1);
    cuentaDeCarrera('ana@example.com');
    cuentaDeCarrera('beto@example.com');

    $comparaciones = 0;
    $anidada = false;

    Event::listen(Attempting::class, function () use (&$comparaciones, &$anidada): void {
        $comparaciones++;

        if (! $anidada) {
            $anidada = true;
            CandadosDeAcceso::intentarAcceso('beto@example.com', 'otra-contrasena-que-no-es');
        }
    });

    CandadosDeAcceso::intentarAcceso('ana@example.com', 'contrasena-que-no-es');

    expect($comparaciones)->toBe(1, 'dos peticiones concurrentes del mismo origen compararon con tope 1')
        ->and(RateLimiter::attempts(Ingresar::llaveDelOrigen()))->toBe(2, 'la petición anidada no corrió');
});

it('un origen ya bloqueado no gasta el cupo de la cuenta que prueba', function () {
    config()->set('acceso.intentos.por_origen', 2);
    cuentaDeCarrera('ana@example.com');
    cuentaDeCarrera('beto@example.com');

    CandadosDeAcceso::fallarVeces(2, 'ana@example.com');
    CandadosDeAcceso::fallarVeces(3, 'beto@example.com');

    expect(RateLimiter::attempts(Ingresar::llaveDeCuenta('beto@example.com')))
        ->toBe(0, 'un origen bloqueado siguió sumando en la cuenta de otra persona');
});

it('un acierto sigue limpiando los dos cupos', function () {
    $ana = cuentaDeCarrera('ana@example.com');

    CandadosDeAcceso::fallarVeces(2, 'ana@example.com');
    CandadosDeAcceso::intentarAcceso('ana@example.com', 'Prueba-Segura-2026-x9');

    expect(auth()->id())->toBe($ana->getAuthIdentifier(), 'el acceso correcto no autenticó a nadie')
        ->and(RateLimiter::attempts(Ingresar::llaveDeCuenta('ana@example.com')))->toBe(0)
        ->and(RateLimiter::attempts(Ingresar::llaveDelOrigen()))->toBe(0);
});
```

Rojo esperado sobre `origin/develop` con 0.2.1 integrada: falla «el intento ya está contado…» (`[[0, 0]]`),
«CARRERA…» y «CARRERA por origen…» (2 comparaciones) y «pasado el tope…» (el
contador queda en 2: los rechazos no cuentan). «un origen ya bloqueado…» y «un
acierto…» pasan ya: son contrapruebas de que el arreglo (orden origen → cuenta) no
introduce el bloqueo masivo de cuentas que sí causaría el orden cuenta → origen.

```bash
bash $S/verificar.sh acceso-022 1 --rojo '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Filament/IngresarCarreraTest.php'
```

Luego el código (Contrato, ACC-01). Verde:

```bash
bash $S/verificar.sh acceso-022 1 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Filament/IngresarCarreraTest.php tests/Candados'
```

Criterios: los seis casos en verde; la batería `tests/Candados` (candado 3, intentos
por cuenta y por origen) sigue verde sin tocarla.

Salida de respaldo (solo si un caso «CARRERA…» falla en verde con un error que NO es de aserción,
por el `Livewire::test` anidado: Livewire 4 vacía su estado al terminar la petición interna,
`SupportRedirects.php:52`): NO se toca nada de `src/` para arreglar la infraestructura de pruebas.
`reservarIntento` se divide en `public static function reservar(string $llaveCuenta, string $llaveOrigen): ?string`
(sin efectos visuales; devuelve la llave rebasada o `null`) más el envío de la notificación en la
instancia; en esos dos casos el listener llama `Ingresar::reservar(...)` en vez de `intentarAcceso`
y espera que devuelva la llave rebasada. El caso `[[1, 1]]` sigue probando que `authenticate()`
cuenta antes de comparar. El cambio de test se informa en el commit.

## Tarea 2: ACC-02 — solo se exime un token Sanctum real, con habilidades explícitas, en una ruta con `abilities:`

Archivos: `composer.json` (solo `require-dev`), `tests/Fixtures/UsuarioConApiTokens.php` (nuevo),
`tests/Http/TokensDeApiTest.php` (nuevo), `tests/Pest.php`, `tests/Http/TwoFactorAuthenticationTest.php`,
`tests/Fixtures/Sanctum/PersonalAccessToken.php` y `tests/Fixtures/Sanctum/TransientToken.php` y
`tests/Fixtures/UsuarioConToken.php` (se BORRAN), `config/acceso.php`,
`src/Http/Middleware/TwoFactorAuthentication.php`.

Las pruebas usan **Sanctum de verdad** (`laravel/sanctum ^4.5`, que acepta `illuminate/* ^13.0`;
comprobado con `composer show -a laravel/sanctum v4.5.0`) en `require-dev`: guard `sanctum`,
`createToken()` real, tabla `personal_access_tokens` real y el middleware `abilities:` real. El
paquete sigue sin depender de Sanctum en `require` (reconoce las clases por nombre). Los dobles con
el namespace `Laravel\Sanctum` se BORRAN: con Sanctum instalado redeclararían sus clases.

Primero los tests:

a) `composer.json`, `require-dev`: agregar `"laravel/sanctum": "^4.5"` (orden alfabético). Instalar con
`pesado-8c.sh ~/bin/carga-segura acceso022 -- composer update laravel/sanctum --with-dependencies`
(lo corre la sesión arquitecta antes de construir si el constructor no puede; el `vendor/` del
worktree no se versiona).

b) Borrar `tests/Fixtures/Sanctum/PersonalAccessToken.php`, `tests/Fixtures/Sanctum/TransientToken.php`
y `tests/Fixtures/UsuarioConToken.php`; en `tests/Http/TwoFactorAuthenticationTest.php` se BORRA el
bloque `describe('tokens de API', ...)` (`:107-139`), los `require_once` de `:15-16` y los `use` de
`UsuarioConToken`, `PersonalAccessToken` y `TransientToken`.

c) `tests/Fixtures/UsuarioConApiTokens.php`, exactamente:

```php
<?php

namespace Hefesto\Acceso\Tests\Fixtures;

use Laravel\Sanctum\HasApiTokens;

/** Un usuario con tokens personales de Sanctum, como el de una app de terreno. */
class UsuarioConApiTokens extends Usuario
{
    use HasApiTokens;
}
```

d) Al final de `tests/Pest.php`:

```php

/**
 * La URL de la pantalla del segundo factor del paquete, por el nombre de ruta
 * configurado (`acceso.mfa.nombre_ruta`). Antes de 0.3.0 la ruta se llamaba
 * `mfa.verify`; las pruebas nuevas no dependen del nombre.
 */
function rutaDelSegundoFactor(): string
{
    $nombre = config('acceso.mfa.nombre_ruta');

    return route(is_string($nombre) && $nombre !== '' ? $nombre : 'mfa.verify');
}
```

(En la Tarea 4 pasa a `route(TwoFactorAuthentication::nombreDeRuta())`.)

e) `tests/Http/TokensDeApiTest.php`, exactamente:

```php
<?php

use Hefesto\Acceso\Http\Middleware\TwoFactorAuthentication;
use Hefesto\Acceso\Support\Acceso;
use Hefesto\Acceso\Tests\Fixtures\Usuario;
use Hefesto\Acceso\Tests\Fixtures\UsuarioConApiTokens;
use Illuminate\Support\Facades\Route;
use Laravel\Sanctum\Http\Middleware\CheckAbilities;
use Laravel\Sanctum\SanctumServiceProvider;
use Spatie\Permission\Models\Role;

/**
 * ACC-02, con Sanctum de verdad: ningún token personal se exime del segundo
 * factor por omisión. Se exime SOLO un token que el guard `sanctum` autenticó
 * en ESTA petición (bearer `{id}|{secreto}` de ese token y de esa cuenta), con
 * habilidades explícitas, todas en `acceso.mfa.abilities_exentas`, ninguna `*`,
 * y en una ruta que además exige habilidades con `abilities:`/`ability:`.
 * Misma regla que hefesto-laravel-mfa 0.3.0 (MFA-02).
 */
function cuentaDeTerreno(): UsuarioConApiTokens
{
    Role::findOrCreate(Acceso::rolAdministrador(), 'web');
    $usuario = UsuarioConApiTokens::query()->create(Usuario::factory()->raw());
    $usuario->assignRole(Acceso::rolAdministrador());

    return $usuario;
}

beforeEach(function () {
    $this->app->register(SanctumServiceProvider::class);
    $this->artisan('migrate', [
        '--path' => dirname(__DIR__, 2).'/vendor/laravel/sanctum/database/migrations',
        '--realpath' => true,
    ])->assertSuccessful();

    config()->set('acceso.mfa.activa', true);
    app('router')->aliasMiddleware('abilities', CheckAbilities::class);

    Route::middleware(['auth:sanctum', TwoFactorAuthentication::class, 'abilities:terreno:leer'])
        ->get('/api/terreno', fn (): string => 'terreno');
    Route::middleware(['auth:sanctum', TwoFactorAuthentication::class])
        ->get('/api/sin-habilidades', fn (): string => 'sin habilidades');
    app('router')->getRoutes()->refreshNameLookups();
});

it('BYPASS: el interruptor viejo eximir_tokens_api ya no exime un token de alcance total', function () {
    config()->set('acceso.mfa.eximir_tokens_api', true);
    $bearer = cuentaDeTerreno()->createToken('terreno')->plainTextToken; // abilities = ['*']

    $this->withToken($bearer)->get('/api/sin-habilidades')->assertRedirect(rutaDelSegundoFactor());
});

it('de fábrica ningún token se exime', function () {
    expect(config('acceso.mfa.abilities_exentas'))->toBe([]);
    $bearer = cuentaDeTerreno()->createToken('terreno', ['terreno:leer'])->plainTextToken;

    $this->withToken($bearer)->get('/api/terreno')->assertRedirect(rutaDelSegundoFactor());
});

it('un token real con solo habilidades exentas, en una ruta con abilities:, pasa', function () {
    config()->set('acceso.mfa.abilities_exentas', ['terreno:leer', 'terreno:escribir']);
    $bearer = cuentaDeTerreno()->createToken('terreno', ['terreno:leer'])->plainTextToken;

    $this->withToken($bearer)->get('/api/terreno')->assertOk();
});

it('el mismo token exento no exime en una ruta sin abilities:', function () {
    config()->set('acceso.mfa.abilities_exentas', ['terreno:leer']);
    $bearer = cuentaDeTerreno()->createToken('terreno', ['terreno:leer'])->plainTextToken;

    $this->withToken($bearer)->get('/api/sin-habilidades')->assertRedirect(rutaDelSegundoFactor());
});

it('una sesión de cookie en una ruta auth:sanctum no se exime (TransientToken)', function () {
    config()->set('acceso.mfa.abilities_exentas', ['terreno:leer']);
    $usuario = cuentaDeTerreno();
    $usuario->createToken('terreno', ['terreno:leer']);

    $this->actingAs($usuario, 'web')->get('/api/terreno')->assertRedirect(rutaDelSegundoFactor());
});

it('en una ruta auth:web con abilities:, el mismo token y su bearer NO eximen', function () {
    // Sin el requisito de auth:sanctum, todo lo demás (token real, bearer, abilities:)
    // coincidiría y la exención se concedería en una ruta que no autentica por token.
    config()->set('acceso.mfa.abilities_exentas', ['terreno:leer']);
    Route::middleware(['auth:web', TwoFactorAuthentication::class, 'abilities:terreno:leer'])
        ->get('/web/terreno', fn (): string => 'web');
    app('router')->getRoutes()->refreshNameLookups();

    $usuario = cuentaDeTerreno();
    $nuevo = $usuario->createToken('terreno', ['terreno:leer']);
    $usuario->withAccessToken($nuevo->accessToken);

    $this->actingAs($usuario, 'web')
        ->withToken($nuevo->plainTextToken)
        ->get('/web/terreno')
        ->assertRedirect(rutaDelSegundoFactor());
});

it('un bearer con el id de otro token o un secreto falso no autentica', function () {
    config()->set('acceso.mfa.abilities_exentas', ['terreno:leer']);
    $usuario = cuentaDeTerreno();
    $bearer = $usuario->createToken('terreno', ['terreno:leer'])->plainTextToken;
    [$id, $secreto] = explode('|', $bearer, 2);
    $otro = $usuario->createToken('otro', ['terreno:leer'])->accessToken->getKey();

    foreach ([$otro.'|'.$secreto, $id.'|secreto-falso', 'secreto-falso'] as $falso) {
        // getJson: sin token válido el guard responde 401 (con get() redirigiría al acceso).
        $this->withToken($falso)->getJson('/api/terreno')->assertStatus(401);
    }
});

it('* en la lista no funciona como comodín', function () {
    config()->set('acceso.mfa.abilities_exentas', ['*']);
    $bearer = cuentaDeTerreno()->createToken('terreno', ['terreno:leer'])->plainTextToken;

    $this->withToken($bearer)->get('/api/terreno')->assertRedirect(rutaDelSegundoFactor());
});

it('un token con * no pasa aunque la lista lo nombre', function () {
    config()->set('acceso.mfa.abilities_exentas', ['*', 'terreno:leer']);

    foreach ([['*'], ['terreno:leer', '*']] as $habilidades) {
        $bearer = cuentaDeTerreno()->createToken('terreno', $habilidades)->plainTextToken;

        $this->withToken($bearer)->get('/api/terreno')->assertRedirect(rutaDelSegundoFactor());
    }
});

it('un token con alguna habilidad fuera de la lista no pasa', function () {
    config()->set('acceso.mfa.abilities_exentas', ['terreno:leer']);
    $bearer = cuentaDeTerreno()->createToken('terreno', ['terreno:leer', 'usuarios:borrar'])->plainTextToken;

    $this->withToken($bearer)->get('/api/terreno')->assertRedirect(rutaDelSegundoFactor());
});

it('un token con habilidades vacías no pasa', function () {
    config()->set('acceso.mfa.abilities_exentas', ['terreno:leer']);
    $bearer = cuentaDeTerreno()->createToken('terreno', [])->plainTextToken;

    $this->withToken($bearer)->get('/api/sin-habilidades')->assertRedirect(rutaDelSegundoFactor());
});
```

Rojo esperado sobre `origin/develop` con 0.2.1 integrada (y Sanctum ya en `vendor/`): `BYPASS…`
(hoy 200), «de fábrica…» (la clave no existe) y «un token real con solo habilidades exentas…»
(hoy redirige: la clave nueva no existe). Los demás son contrapruebas y pueden pasar ya.

```bash
bash $S/verificar.sh acceso-022 2 --rojo '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Http/TokensDeApiTest.php'
```

Luego el código (Contrato, ACC-02). Verde:

```bash
bash $S/verificar.sh acceso-022 2 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Http'
```

## Tarea 3: ACC-03 — la marca vale solo con el factor encendido y la política vigente

Archivos: `tests/Http/MarcaAtadaALaPoliticaTest.php` (nuevo),
`tests/Livewire/VerificarMfaTest.php`, `tests/Http/TwoFactorAuthenticationTest.php`,
`tests/Http/AcotarVidaDeSesionTest.php`, `tests/Http/ExencionesTest.php`,
`src/Http/Middleware/TwoFactorAuthentication.php`, `src/Livewire/VerificarMfa.php`,
`src/Candados/CandadosDeAcceso.php`, `config/acceso.php`.

Primero los tests:

a) Archivo nuevo `tests/Http/MarcaAtadaALaPoliticaTest.php`, exactamente:

```php
<?php

use Hefesto\Acceso\Http\Middleware\TwoFactorAuthentication;
use Hefesto\Acceso\Livewire\VerificarMfa;
use Hefesto\Acceso\Support\Acceso;
use Hefesto\Acceso\Tests\Fixtures\Usuario;
use Hefesto\Acceso\Tests\Fixtures\UsuarioConApiTokens;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\Route;
use Livewire\Livewire;
use Spatie\Permission\Models\Role;

/**
 * ACC-03: la marca del segundo factor vale solo si se ganó con el segundo
 * factor ENCENDIDO y bajo la política vigente.
 *
 * Antes, con `acceso.mfa.activa` apagado, la pantalla marcaba la sesión como
 * verificada; al volver a encenderlo esas sesiones seguían sin haber pasado
 * nunca un segundo factor. Ahora la marca guarda la cuenta y la huella de la
 * política (`acceso.mfa.version_politica`), y con el factor apagado no se
 * escribe.
 */
function cuentaDePolitica(): Usuario
{
    Role::findOrCreate(Acceso::rolAdministrador(), 'web');
    $usuario = Usuario::factory()->create();
    $usuario->assignRole(Acceso::rolAdministrador());

    return $usuario;
}

beforeEach(function () {
    config()->set('acceso.mfa.activa', true);
    Notification::fake();
    Route::middleware(['web', 'auth', TwoFactorAuthentication::class])
        ->get('/algo-de-politica', fn (): string => 'protegido');
});

it('BYPASS: una sesión que pasó por la pantalla con el factor apagado no queda verificada al encenderlo', function () {
    $usuario = cuentaDePolitica();
    $this->actingAs($usuario);

    config()->set('acceso.mfa.activa', false);
    Livewire::test(VerificarMfa::class)->assertRedirect('/admin');

    config()->set('acceso.mfa.activa', true);

    expect(TwoFactorAuthentication::estaVerificada($usuario))->toBeFalse('la sesión quedó verificada sin segundo factor');
    $this->get('/algo-de-politica')->assertRedirect(rutaDelSegundoFactor());
});

it('marcar() con el factor apagado no escribe la marca', function () {
    $usuario = cuentaDePolitica();
    $this->actingAs($usuario);

    config()->set('acceso.mfa.activa', false);
    TwoFactorAuthentication::marcar($usuario);
    config()->set('acceso.mfa.activa', true);

    expect(session()->has(TwoFactorAuthentication::MARCA))->toBeFalse()
        ->and(TwoFactorAuthentication::estaVerificada($usuario))->toBeFalse();
});

it('con el factor apagado la pantalla sigue de largo sin pedir ni mandar código', function () {
    config()->set('acceso.mfa.activa', false);
    $this->actingAs(cuentaDePolitica());

    Livewire::test(VerificarMfa::class)->assertRedirect('/admin');

    Notification::assertNothingSent();
});

it('cambiar la versión de la política invalida las marcas anteriores', function () {
    $usuario = cuentaDePolitica();
    $this->actingAs($usuario);

    config()->set('acceso.mfa.version_politica', '1');
    TwoFactorAuthentication::marcar($usuario);
    $this->get('/algo-de-politica')->assertOk();

    config()->set('acceso.mfa.version_politica', '2');

    expect(TwoFactorAuthentication::estaVerificada($usuario))->toBeFalse();
    $this->get('/algo-de-politica')->assertRedirect(rutaDelSegundoFactor());
});

it('una marca ganada con el factor encendido sobrevive a apagarlo y volver a encenderlo', function () {
    // Contraprueba: quien sí pasó el segundo factor no tiene por qué repetirlo.
    $usuario = cuentaDePolitica();
    $this->actingAs($usuario);

    TwoFactorAuthentication::marcar($usuario);
    config()->set('acceso.mfa.activa', false);
    config()->set('acceso.mfa.activa', true);

    $this->get('/algo-de-politica')->assertOk();
});

it('la marca solo con el id de la cuenta (formato anterior) ya no vale', function () {
    $usuario = cuentaDePolitica();

    $this->actingAs($usuario)
        ->withSession([TwoFactorAuthentication::MARCA => $usuario->getAuthIdentifier()])
        ->get('/algo-de-politica')
        ->assertRedirect(rutaDelSegundoFactor());
});

it('la marca de otro modelo con el mismo id no vale', function () {
    // Usuario y UsuarioConApiTokens comparten tabla: mismo id, distinta clase de cuenta.
    $ana = cuentaDePolitica();
    $otra = UsuarioConApiTokens::query()->findOrFail($ana->getAuthIdentifier());
    // spatie guarda el rol por clase de modelo: se le da también a la otra clase,
    // para que la redirección dependa de la marca y no de que le falte el rol.
    $otra->assignRole(Acceso::rolAdministrador());

    $this->actingAs($ana);
    TwoFactorAuthentication::marcar($ana);

    expect(TwoFactorAuthentication::estaVerificada($otra))->toBeFalse();
    $this->actingAs($otra)->get('/algo-de-politica')->assertRedirect(rutaDelSegundoFactor());
});

it('la marca de otra cuenta con la misma política no vale', function () {
    $ana = cuentaDePolitica();
    $beto = cuentaDePolitica();

    $this->actingAs($ana);
    TwoFactorAuthentication::marcar($ana);

    $this->actingAs($beto)->get('/algo-de-politica')->assertRedirect(rutaDelSegundoFactor());
});
```

b) Tests existentes que cambian (mismo sentido, formato nuevo de marca):
- `tests/Livewire/VerificarMfaTest.php:51-59`: el caso pasa a llamarse
  `'con el segundo factor apagado sigue de largo SIN marcar la sesión'` y su
  expectativa a `expect(TwoFactorAuthentication::estaVerificada(auth()->user()))->toBeFalse();`
  (se conserva `Notification::assertNothingSent()`).
- `tests/Livewire/VerificarMfaTest.php:109`: `expect(TwoFactorAuthentication::estaVerificada($usuario))->toBeTrue()`
  en vez de comparar la marca con el id.
- `tests/Http/TwoFactorAuthenticationTest.php:163-171` («la marca guarda el id…»):
  pasa a comprobar que `session()->get(TwoFactorAuthentication::MARCA)` es
  `['tipo' => $ana::class, 'cuenta' => $ana->getAuthIdentifier(), 'politica' => TwoFactorAuthentication::huellaDePolitica()]`
  y que `estaVerificada($ana)` es `true`.
- Todo `withSession([TwoFactorAuthentication::MARCA => $x->getAuthIdentifier()])`
  pasa a `withSession(TwoFactorAuthentication::sesionVerificada($x))`:
  `tests/Http/TwoFactorAuthenticationTest.php:55`, `tests/Http/AcotarVidaDeSesionTest.php:19`,
  `tests/Livewire/VerificarMfaTest.php:63`, `tests/Http/ExencionesTest.php` (buscar
  `TwoFactorAuthentication::MARCA =>`; con 0.2.1 integrada pueden ser varias) y
  `src/Candados/CandadosDeAcceso.php:456`. EXCEPCIÓN: los casos que prueban que
  una marca vieja o booleana NO vale (`TwoFactorAuthenticationTest.php:156-161` y el
  último del archivo nuevo) se quedan con el formato viejo a propósito.

Rojo esperado sobre `origin/develop` con 0.2.1 integrada: `BYPASS…`, «marcar() con el factor apagado…»,
«cambiar la versión…» y «la marca solo con el id…» (las dos últimas: hoy la marca
es el id). Las demás pasan ya (contrapruebas).

```bash
bash $S/verificar.sh acceso-022 3 --rojo '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/Http/MarcaAtadaALaPoliticaTest.php'
```

Luego el código (Contrato, ACC-03) y los cambios de b). Verde:

```bash
bash $S/verificar.sh acceso-022 3 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest'
```

## Tarea 4: convivencia con hefesto-laravel-mfa — nombres con prefijo `hefesto-acceso.`

Archivos: `tests/Fixtures/PaqueteMfaSimulado.php` y `tests/Fixtures/MiddlewareMfaAjeno.php`
(nuevos), `tests/CoexistenciaConMfaTest.php` (nuevo), `tests/CableadoTest.php`,
`tests/Http/TwoFactorAuthenticationTest.php`, `tests/Http/ExencionesTest.php`,
`tests/Livewire/VerificarMfaTest.php`, `src/HefestoAccesoServiceProvider.php`,
`src/Filament/HefestoAcceso.php`, `src/Http/Middleware/TwoFactorAuthentication.php`,
`src/Livewire/VerificarMfa.php`, `src/Candados/CandadosDeAcceso.php`, `config/acceso.php`.

Primero los tests:

a) `tests/Fixtures/PaqueteMfaSimulado.php`, exactamente:

```php
<?php

namespace Hefesto\Acceso\Tests\Fixtures;

use Illuminate\Routing\Router;
use Illuminate\Support\Facades\Route;
use Illuminate\Support\ServiceProvider;

/**
 * Doble de hefesto/laravel-mfa instalado en el mismo sistema que este paquete.
 *
 * Registra los nombres públicos de la 0.3.0 (`hefesto-mfa`,
 * `hefesto-mfa.verificado`, la ruta `hefesto-mfa.verify` en `/mfa/verificar`)
 * y, además, los nombres sin prefijo que usaban la 0.2.x y laravel-muni-mfa
 * (`mfa`, `mfa.verificado`, `mfa.verify`): los dos lados tienen que poder
 * convivir con cualquiera de ellos. Se registra DESPUÉS del provider de acceso,
 * que es el orden en que un alias o un nombre de ruta repetido pisa al otro.
 */
final class PaqueteMfaSimulado extends ServiceProvider
{
    /** Marcas de sesión que escribe el otro paquete. */
    public const MARCAS = ['hefesto-mfa.verificado', 'auth.two_factor_verified'];

    /** Llaves de limitador que usa el otro paquete, por cuenta. */
    public const LIMITADORES = ['mfa:', 'mfa-dia:', 'mfa-hora:', 'mfa-envio:', 'hefesto-mfa:', 'hefesto-mfa-dia:', 'hefesto-mfa-hora:'];

    public function boot(): void
    {
        /** @var Router $router */
        $router = $this->app->make('router');

        foreach (['hefesto-mfa', 'hefesto-mfa.verificado', 'mfa', 'mfa.verificado'] as $alias) {
            $router->aliasMiddleware($alias, MiddlewareMfaAjeno::class);
        }

        Route::middleware(['web', 'auth'])->get('/mfa/verificar', fn (): string => 'pantalla ajena')->name('hefesto-mfa.verify');
        Route::middleware(['web', 'auth'])->get('/mfa-ajeno/verificar', fn (): string => 'pantalla ajena vieja')->name('mfa.verify');

        $router->getRoutes()->refreshNameLookups();
    }
}
```

b) `tests/Fixtures/MiddlewareMfaAjeno.php`, exactamente:

```php
<?php

namespace Hefesto\Acceso\Tests\Fixtures;

use Closure;
use Illuminate\Http\Request;
use Symfony\Component\HttpFoundation\Response;

/** El middleware del otro paquete: aquí solo importa que NO es el de acceso. */
final class MiddlewareMfaAjeno
{
    public function handle(Request $request, Closure $next): Response
    {
        return $next($request);
    }
}
```

c) `tests/CoexistenciaConMfaTest.php`, exactamente:

```php
<?php

use Filament\Facades\Filament;
use Hefesto\Acceso\Http\Middleware\TwoFactorAuthentication;
use Hefesto\Acceso\Livewire\VerificarMfa;
use Hefesto\Acceso\Support\Acceso;
use Hefesto\Acceso\Tests\Fixtures\PaqueteMfaSimulado;
use Hefesto\Acceso\Tests\Fixtures\Usuario;
use Illuminate\Support\Facades\Notification;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Support\Facades\Route;
use Livewire\Features\SupportFileUploads\FilePreviewController;
use Livewire\Livewire;
use Spatie\Permission\Models\Role;

/**
 * acceso y hefesto/laravel-mfa instalados en el mismo sistema.
 *
 * Hasta 0.2.1 los dos registraban el alias `mfa`, la ruta `mfa.verify` y la
 * marca de sesión `auth.two_factor_verified`: el que arrancaba segundo pisaba
 * al primero, y una marca escrita por uno contaba como segundo factor para el
 * otro. Desde 0.3.0 todo nombre público de acceso lleva el prefijo
 * `hefesto-acceso.`; mfa 0.3.0 usa `hefesto-mfa`. Ninguno pisa al otro ni le
 * cree al otro.
 */
function cuentaDeCoexistencia(): Usuario
{
    Role::findOrCreate(Acceso::rolAdministrador(), 'web');
    $usuario = Usuario::factory()->create();
    $usuario->assignRole(Acceso::rolAdministrador());

    return $usuario;
}

beforeEach(function () {
    config()->set('acceso.mfa.activa', true);
    Notification::fake();
});

it('todos los nombres públicos de acceso llevan su prefijo y ninguno es del otro paquete', function () {
    $nombres = [
        'alias' => TwoFactorAuthentication::ALIAS,
        'ruta' => config('acceso.mfa.nombre_ruta'),
        'marca' => TwoFactorAuthentication::MARCA,
        'codigo visible' => VerificarMfa::CLAVE_CODIGO_VISIBLE,
        'limitador' => VerificarMfa::LIMITADOR,
        'limitador diario' => VerificarMfa::LIMITADOR_DIARIO,
        'limitador envios' => VerificarMfa::LIMITADOR_ENVIOS,
    ];

    foreach ($nombres as $que => $nombre) {
        expect($nombre)->toBeString()
            ->and(str_starts_with((string) $nombre, 'hefesto-acceso.'))->toBeTrue("{$que} «{$nombre}» no lleva el prefijo hefesto-acceso.")
            ->and(str_starts_with((string) $nombre, 'hefesto-mfa'))->toBeFalse();
    }

    expect(Route::has('hefesto-acceso.mfa.verify'))->toBeTrue()
        ->and(app('router')->getMiddleware()['hefesto-acceso.mfa'] ?? null)->toBe(TwoFactorAuthentication::class);
});

it('acceso ya no registra los nombres sin prefijo', function () {
    expect(Route::has('mfa.verify'))->toBeFalse('acceso sigue registrando la ruta mfa.verify')
        ->and(array_key_exists('mfa', app('router')->getMiddleware()))->toBeFalse('acceso sigue registrando el alias mfa');
});

describe('con el otro paquete arrancado DESPUÉS de acceso', function () {
    beforeEach(function () {
        $this->app->register(PaqueteMfaSimulado::class);
    });

    it('el alias, la ruta y el cableado de acceso siguen siendo de acceso', function () {
        $alias = app('router')->getMiddleware();
        $ruta = Route::getRoutes()->getByName((string) config('acceso.mfa.nombre_ruta'));

        expect($alias[TwoFactorAuthentication::ALIAS] ?? null)->toBe(TwoFactorAuthentication::class)
            ->and($ruta?->uri())->toBe('verificar-mfa')
            ->and(str_starts_with((string) $ruta?->getActionName(), VerificarMfa::class))->toBeTrue();

        $panel = Filament::getCurrentOrDefaultPanel()?->getAuthMiddleware() ?? [];
        $subida = (array) config('livewire.temporary_file_upload.middleware');

        expect(in_array(TwoFactorAuthentication::ALIAS, $panel, true))->toBeTrue()
            ->and(in_array('mfa', $panel, true))->toBeFalse('el panel cuelga del alias mfa, que es del otro paquete')
            ->and(in_array(TwoFactorAuthentication::ALIAS, $subida, true))->toBeTrue()
            ->and(in_array('mfa', $subida, true))->toBeFalse('la subida de Livewire cuelga del alias mfa ajeno')
            ->and(in_array(TwoFactorAuthentication::ALIAS, FilePreviewController::$middleware, true))->toBeTrue()
            ->and(in_array('mfa', FilePreviewController::$middleware, true))->toBeFalse('la previsualización cuelga del alias mfa ajeno');
    });

    it('sin la marca de acceso el panel manda a la pantalla de acceso', function () {
        $usuario = cuentaDeCoexistencia();

        $this->actingAs($usuario)->get('/admin')->assertRedirect(route('hefesto-acceso.mfa.verify'));
    });

    it('las marcas del otro paquete no cuentan como segundo factor de acceso', function () {
        $usuario = cuentaDeCoexistencia();
        // Con el valor del formato 0.3.0 de acceso, no un escalar: si la clave de
        // acceso coincidiera con una ajena, este caso tiene que fallar.
        $valorValido = TwoFactorAuthentication::sesionVerificada($usuario)[TwoFactorAuthentication::MARCA];

        foreach ([$usuario->getAuthIdentifier(), $valorValido] as $valor) {
            $this->actingAs($usuario)
                ->withSession(array_fill_keys(PaqueteMfaSimulado::MARCAS, $valor))
                ->get('/admin')
                ->assertRedirect(route('hefesto-acceso.mfa.verify'));
        }

        expect(TwoFactorAuthentication::estaVerificada($usuario))->toBeFalse();
    });

    it('la marca de acceso no escribe ninguna marca del otro paquete', function () {
        $usuario = cuentaDeCoexistencia();
        $this->actingAs($usuario);

        TwoFactorAuthentication::marcar($usuario);

        foreach (PaqueteMfaSimulado::MARCAS as $marca) {
            expect(session()->has($marca))->toBeFalse("acceso escribió la marca «{$marca}» del otro paquete");
        }

        $this->get('/admin')->assertSuccessful();
    });

    it('los limitadores de uno no gastan ni bloquean los del otro', function () {
        $usuario = cuentaDeCoexistencia();
        $id = $usuario->getAuthIdentifier();

        // El otro paquete agotó sus topes para esta cuenta.
        foreach (PaqueteMfaSimulado::LIMITADORES as $prefijo) {
            for ($i = 0; $i < 200; $i++) {
                RateLimiter::hit($prefijo.$id, 3600);
            }
        }

        // Encendido: en testing `limitar` viene apagado y el tope de envíos ni se consultaría.
        config()->set('acceso.intentos.limitar', true);
        config()->set('acceso.mfa.mostrar_codigo', true);
        $this->actingAs($usuario);
        $pantalla = Livewire::test(VerificarMfa::class);
        $codigo = session()->get(VerificarMfa::CLAVE_CODIGO_VISIBLE);

        expect($codigo)->toBeString('acceso no emitió código: lo frenó el tope de envíos del otro paquete');

        $pantalla->set('code', $codigo)->call('verificar')->assertHasNoErrors();

        expect(TwoFactorAuthentication::estaVerificada($usuario))->toBeTrue('el tope del otro paquete bloqueó el código de acceso');

        foreach (PaqueteMfaSimulado::LIMITADORES as $prefijo) {
            RateLimiter::clear($prefijo.$id);
        }

        // Y al revés: un fallo en acceso no suma en las llaves del otro.
        $this->actingAs(cuentaDeCoexistencia());
        Livewire::test(VerificarMfa::class)->set('code', '000000')->call('verificar');
        $otro = auth()->id();

        foreach (PaqueteMfaSimulado::LIMITADORES as $prefijo) {
            expect(RateLimiter::attempts($prefijo.$otro))->toBe(0, "acceso contó en la llave «{$prefijo}» del otro paquete");
        }
    });
});
```

d) Tests existentes que siguen a los nombres nuevos (mismo sentido):
- `tests/CableadoTest.php:41` → `$alias[TwoFactorAuthentication::ALIAS]`; `:69-70` y `:95`
  → `TwoFactorAuthentication::ALIAS` en vez de `'mfa'`; `:74,76` → `TwoFactorAuthentication::nombreDeRuta()`.
- `tests/Http/TwoFactorAuthenticationTest.php:39-40`: middleware `TwoFactorAuthentication::ALIAS`;
  todo `route('mfa.verify')` → `rutaDelSegundoFactor()`; `:66` `rutas_exentas` → `[TwoFactorAuthentication::nombreDeRuta()]`.
- `tests/Http/ExencionesTest.php` y `tests/Livewire/VerificarMfaTest.php`: todo
  `route('mfa.verify'...)` → `rutaDelSegundoFactor()` (o `route(TwoFactorAuthentication::nombreDeRuta(), ...)`
  si lleva argumentos); en `VerificarMfaTest` las llaves `'mfa:'`, `'mfa-dia:'`, `'mfa-envio:'`
  → `VerificarMfa::LIMITADOR`, `VerificarMfa::LIMITADOR_DIARIO`, `VerificarMfa::LIMITADOR_ENVIOS`.
- `route('mfa.setup')` (ruta del sistema de prueba) NO cambia.
- `tests/Pest.php`: `rutaDelSegundoFactor()` pasa a `return route(TwoFactorAuthentication::nombreDeRuta());`
  (con su `use`), sin el respaldo `'mfa.verify'`.
- `tests/Http/TwoFactorAuthenticationTest.php`, casos nuevos al final:

```php
describe('el nombre de la ruta del segundo factor', function () {
    it('la ruta de verificación queda exenta aunque rutas_exentas esté vacía', function () {
        // A mano y no con ->get(): la ruta del paquete no lleva este middleware, así que
        // un 200 por HTTP no probaría nada.
        config()->set('acceso.mfa.rutas_exentas', []);
        config()->set('acceso.mfa.paths_exentos', []);
        $this->actingAs(administrador());

        $peticion = Illuminate\Http\Request::create('/verificar-mfa');
        $ruta = Route::getRoutes()->getByName(TwoFactorAuthentication::nombreDeRuta());
        $peticion->setRouteResolver(fn () => $ruta?->bind($peticion));

        $respuesta = (new TwoFactorAuthentication)->handle($peticion, fn () => response('ok'));

        expect($respuesta->getStatusCode())->toBe(200, 'la pantalla del código no se eximió sola');
    });

    it('un sistema con ruta propia la nombra en acceso.mfa.nombre_ruta y queda exenta', function () {
        Route::middleware(['web', 'auth', TwoFactorAuthentication::ALIAS])
            ->get('/totp', fn (): string => 'pantalla totp')->name('totp.verify');
        app('router')->getRoutes()->refreshNameLookups();
        config()->set('acceso.mfa.nombre_ruta', 'totp.verify');
        config()->set('acceso.mfa.rutas_exentas', []);
        config()->set('acceso.mfa.paths_exentos', []);

        $this->actingAs(administrador());
        $this->get('/algo-protegido')->assertRedirect(route('totp.verify'));
        $this->get('/totp')->assertOk();
    });

    it('un nombre vacío o que no es texto cae al del paquete', function () {
        // Ni comodines: un `*` en el nombre eximiría el panel entero en silencio.
        foreach (['', null, 42, '*', 'filament.*'] as $valor) {
            config()->set('acceso.mfa.nombre_ruta', $valor);

            expect(TwoFactorAuthentication::nombreDeRuta())->toBe('hefesto-acceso.mfa.verify');
        }
    });
});
```

Rojo esperado sobre `origin/develop` con 0.2.1 integrada: el archivo no carga o
falla entero (no existen `TwoFactorAuthentication::ALIAS` ni `acceso.mfa.nombre_ruta`;
hoy acceso registra `mfa` y `mfa.verify`, y el doble pisa el alias `mfa`).

```bash
bash $S/verificar.sh acceso-022 4 --rojo '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/CoexistenciaConMfaTest.php'
```

Luego el código (Contrato, «Nombres públicos») y los cambios de d). Verde:

```bash
bash $S/verificar.sh acceso-022 4 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest'
```

Criterios:
- `grep -rnE "'mfa'|(^|[^-.[:alnum:]])mfa\.verify|auth\.two_factor_verified|'mfa[:-]|'mfa\.codigo_visible'" src`
  solo devuelve el evento `'mfa-fallido'`.
- `grep -rnE "(^|[^-.[:alnum:]])mfa\.verify|auth\.two_factor_verified|eximir_tokens_api" config` no devuelve nada
  (la clave `'mfa' => [` del bloque de config es legítima y no entra en el patrón).
- Docblocks y comentarios actualizados: `src/HefestoAccesoServiceProvider.php:110` («La pantalla
  del código, en mfa.verify») y `config/acceso.php:110-137` (bloque del segundo factor: `mfa.verify`,
  `eximir_tokens_api`).

### Tarea 4b (misma tarea): la migración no borra columnas compartidas

`database/migrations/2026_09_05_000000_agregar_columnas_del_segundo_factor.php:33-42`: `down()`
hace `dropColumn(['two_factor_code', 'two_factor_expires_at'])`, columnas que hefesto-laravel-mfa
también usa (spec mfa 0.3.0, «Tablas…»). Un rollback de acceso rompería a mfa. `down()` pasa a
ser un no-op documentado (columnas compartidas con hefesto/laravel-mfa y con esquemas previos al
paquete). Test nuevo al final de `tests/MigracionesTest.php`:

```php
it('revertir la migración de columnas no las borra: son compartidas con hefesto/laravel-mfa', function () {
    $migracion = require dirname(__DIR__).'/database/migrations/2026_09_05_000000_agregar_columnas_del_segundo_factor.php';

    $migracion->down();

    expect(Illuminate\Support\Facades\Schema::hasColumns('users', ['two_factor_code', 'two_factor_expires_at']))
        ->toBeTrue('el down() borró columnas que usa hefesto/laravel-mfa');
});
```

Va en el mismo rojo/verde de la Tarea 4 (agregar `tests/MigracionesTest.php` a los dos comandos
no cambia el literal: se corre aparte):

```bash
bash $S/verificar.sh acceso-022 4 --rojo '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/MigracionesTest.php'
bash $S/verificar.sh acceso-022 4 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/MigracionesTest.php'
```

## Tarea 5: README, CHANGELOG y la prueba del README

Archivos: `tests/ReadmeTest.php`, `README.md`, `CHANGELOG.md`.

Primero el test: en `tests/ReadmeTest.php:13-21` agregar a la lista
`'hefesto-acceso.mfa'`, `'hefesto-acceso.mfa.verify'`, `'abilities_exentas'`,
`'version_politica'`, `'MFA_VERSION_POLITICA'`, `'hefesto/laravel-mfa'` y
`'Actualizar desde 0.2.x'`; y tres casos nuevos:

```php
it('fuera de «Actualizar desde 0.2.x» ya no documenta los nombres que chocaban con hefesto-laravel-mfa', function () {
    // La sección de actualización SÍ nombra los viejos (es su tabla); el resto no.
    $partes = preg_split('/^## Actualizar desde 0\.2\.x.*?(?=^## |\z)/ms', readme());
    $vigente = implode("\n", is_array($partes) ? $partes : [readme()]);

    foreach (['eximir_tokens_api', 'auth.two_factor_verified', "alias `mfa`"] as $viejo) {
        expect(str_contains($vigente, $viejo))->toBeFalse("el README todavía nombra «{$viejo}» fuera de la sección de actualización");
    }

    // `mfa.verify` suelto, no como parte de `hefesto-acceso.mfa.verify` ni `hefesto-mfa.verify`.
    expect(preg_match('/(?<![\w.\-])mfa\.verify/', $vigente))
        ->toBe(0, 'el README todavía nombra «mfa.verify» fuera de la sección de actualización');
});

it('la guía «Actualizar desde 0.2.x» cubre cada cambio incompatible y su paso', function () {
    preg_match('/^## Actualizar desde 0\.2\.x.*?(?=^## |\z)/ms', readme(), $seccion);
    $guia = $seccion[0] ?? '';

    expect($guia)->not->toBe('', 'falta la sección ## Actualizar desde 0.2.x');

    foreach ([
        '`mfa`', '`hefesto-acceso.mfa`',
        '`mfa.verify`', '`hefesto-acceso.mfa.verify`', 'nombreDeRuta()', '`acceso.mfa.nombre_ruta`',
        '`auth.two_factor_verified`', '`hefesto-acceso.mfa.verificado`',
        '`acceso.mfa.eximir_tokens_api`', '`acceso.mfa.abilities_exentas`',
        '`MFA_VERSION_POLITICA`',
    ] as $pista) {
        expect(str_contains($guia, $pista))->toBeTrue("la guía de actualización no nombra {$pista}");
    }

    // Cada cambio en UNA fila de la tabla: el nombre viejo y el nuevo en la misma línea.
    $filas = array_filter(explode("\n", $guia), fn (string $l): bool => str_starts_with(trim($l), '|'));
    foreach (paresIncompatibles() as [$viejo, $nuevo]) {
        filaConAccion($filas, $viejo, $nuevo, 'la guía del README');
    }

    // Y los pasos, en texto: qué hace quien actualiza.
    foreach (["'hefesto-acceso.mfa'", 'route(TwoFactorAuthentication::nombreDeRuta())', "'abilities:"] as $paso) {
        expect(str_contains($guia, $paso))->toBeTrue("la guía no muestra el paso «{$paso}»");
    }

    // El ejemplo emite el token CON habilidades explícitas, y esas mismas habilidades
    // aparecen en abilities_exentas: la guía conecta token, config y ruta.
    expect(preg_match("/createToken\\(\\s*'[^']+'\\s*,\\s*\\[\\s*'([^'*]+)'/", $guia, $m))
        ->toBe(1, 'el ejemplo de createToken no lleva habilidades explícitas');
    expect(preg_match("/'abilities_exentas'\\s*=>\\s*\\[[^\\]]*'".preg_quote($m[1], '/')."'/", $guia))
        ->toBe(1, 'la guía no pone en abilities_exentas la habilidad del ejemplo');
    expect(str_contains($guia, "'abilities:".$m[1]."'"))
        ->toBeTrue('la ruta del ejemplo no exige la misma habilidad que el token y la config');
    expect(str_contains($guia, "'auth:sanctum'"))->toBeTrue('la ruta del ejemplo no autentica con auth:sanctum');

    expect(preg_match('/vuelve[n]? a pedir el código|piden el código una vez/u', $guia))
        ->toBe(1, 'la guía no avisa que las sesiones piden el código otra vez');
});

it('el CHANGELOG publica la 0.3.0 con la tabla de nombres incompatibles', function () {
    $changelog = (string) file_get_contents(dirname(__DIR__).'/CHANGELOG.md');

    expect(str_contains($changelog, '## [0.3.0]'))->toBeTrue('falta el encabezado ## [0.3.0]')
        ->and(str_contains($changelog, '### Cambios incompatibles'))->toBeTrue();

    // Solo cuenta lo que está bajo ## [0.3.0], hasta el siguiente ## [.
    expect(preg_match('/^## \[0\.3\.0\][^\n]*\n(.*?)(?=^## \[|\z)/ms', $changelog, $b))->toBe(1);
    $bloque = $b[1];

    expect(preg_match('/^### Cambios incompatibles\n(.*?)(?=^### |\z)/ms', $bloque, $inc))
        ->toBe(1, 'el bloque 0.3.0 no tiene ### Cambios incompatibles');
    $filas = array_filter(explode("\n", $inc[1]), fn (string $l): bool => str_starts_with(trim($l), '|'));

    expect($inc[1])->toContain('| Qué | 0.2.x | 0.3.0 | Acción al actualizar |');

    foreach (paresIncompatibles() as [$viejo, $nuevo]) {
        filaConAccion($filas, $viejo, $nuevo, 'el CHANGELOG 0.3.0');
    }

    expect(str_contains($inc[1], '`acceso.mfa.nombre_ruta`'))->toBeTrue();

    expect(preg_match('/^### Seguridad\n(.*?)(?=^### |\z)/ms', $bloque, $seg))
        ->toBe(1, 'el bloque 0.3.0 no tiene ### Seguridad');
    foreach (['ACC-01', 'ACC-02', 'ACC-03'] as $hallazgo) {
        expect(str_contains($seg[1], $hallazgo))->toBeTrue("### Seguridad de 0.3.0 no nombra {$hallazgo}");
    }
});

/** Los pares viejo → nuevo de la tabla «Nombres incompatibles». @return list<array{0: string, 1: string}> */
function paresIncompatibles(): array
{
    return [
        ['`mfa`', '`hefesto-acceso.mfa`'],
        ['`mfa.verify`', '`hefesto-acceso.mfa.verify`'],
        ['`auth.two_factor_verified`', '`hefesto-acceso.mfa.verificado`'],
        ['`mfa.codigo_visible`', '`hefesto-acceso.mfa.codigo_visible`'],
        ['`mfa:{id}`', '`hefesto-acceso.mfa:{id}`'],
        ['`mfa-dia:{id}`', '`hefesto-acceso.mfa-dia:{id}`'],
        ['`mfa-envio:{id}`', '`hefesto-acceso.mfa-envio:{id}`'],
        ['`acceso.mfa.eximir_tokens_api`', '`acceso.mfa.abilities_exentas`'],
    ];
}

/**
 * Exige UNA fila de tabla con el nombre viejo en la 2.ª celda, el nuevo en la 3.ª y una
 * acción no vacía (ni «—») en la 4.ª: «Qué | 0.2.x | 0.3.0 | Acción al actualizar».
 *
 * @param  array<int, string>  $filas
 */
function filaConAccion(array $filas, string $viejo, string $nuevo, string $donde): void
{
    foreach ($filas as $fila) {
        $celdas = array_map('trim', explode('|', trim($fila, " |")));

        if (count($celdas) === 4 && str_contains($celdas[1], $viejo) && str_contains($celdas[2], $nuevo)) {
            expect($celdas[3])->not->toBe('', "{$donde}: la fila {$viejo} → {$nuevo} no dice qué hacer")
                ->and($celdas[3])->not->toBe('—', "{$donde}: la fila {$viejo} → {$nuevo} no dice qué hacer");

            return;
        }
    }

    expect(false)->toBeTrue("{$donde}: falta la fila {$viejo} → {$nuevo} con su acción");
}
```

Ningún otro test del paquete menciona la versión (grep de `0\.2\.|0\.3\.` en `tests/`: vacío);
si 0.2.1 trae alguno al integrarla, pasa a 0.3.0.

(Si 0.2.1 ya trajo pistas nuevas a esa lista, se conservan.)

```bash
bash $S/verificar.sh acceso-022 5 --rojo '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/ReadmeTest.php'
```

Luego:
- README: fila de Provider (`:27`), pasos de adopción (`:109-128`: alias, ruta, `rutaDeAccion`
  protegida por `hefesto-acceso.mfa`), tabla de configuración (`:141-155`: `mfa.nombre_ruta`,
  `mfa.abilities_exentas` en lugar de `mfa.eximir_tokens_api`, `mfa.version_politica`
  con `MFA_VERSION_POLITICA`), sección «Sistemas con TOTP» (`:183-196`: la ruta propia se
  nombra en `acceso.mfa.nombre_ruta`). Sección nueva «Convive con hefesto/laravel-mfa»:
  tabla de nombres con SOLO las columnas `Qué | hefesto/laravel-acceso 0.3.0 | hefesto/laravel-mfa 0.3.0`
  (sin columna 0.2.x: los nombres viejos solo aparecen en «Actualizar desde 0.2.x»). Lado mfa:
  `hefesto-mfa`, `hefesto-mfa.verify` en `/mfa/verificar`, `hefesto-mfa.verificado`, llaves
  `hefesto-mfa.*`; que las columnas `two_factor_code`/`two_factor_expires_at` son
  las mismas en los dos y la migración de acceso no las duplica (`hasColumn`); y que un
  sistema elige UN segundo factor para su panel (si usa el de mfa, pone
  `acceso.mfa.activa=false` y `acceso.mfa.registrar_ruta=false`).
- README `:19` (fila de `Filament\Ingresar`): «cuenta solo los fallos» pasa a «cuenta cada intento
  antes de comparar (incremento atómico), primero por origen y luego por cuenta; un acierto limpia
  el cupo». README `:130-136` (variables de entorno): agregar `MFA_VERSION_POLITICA`.
- README, sección nueva `## Actualizar desde 0.2.x` (seguida de otra sección `## `, no al final del archivo): la tabla «Nombres incompatibles» de
  abajo, más los pasos (cambiar `'mfa'` por `'hefesto-acceso.mfa'` en rutas propias;
  `route('mfa.verify')` por `route(TwoFactorAuthentication::nombreDeRuta())`; sistemas con
  TOTP ponen su ruta en `acceso.mfa.nombre_ruta`; reemplazar `eximir_tokens_api` por
  `abilities_exentas` y emitir los tokens con habilidades explícitas, mostrando tres bloques de
  código conectados: `createToken('terreno', ['terreno:leer'])`, `'abilities_exentas' => ['terreno:leer']`
  en `config/acceso.php` y la ruta con `->middleware(['auth:sanctum', 'hefesto-acceso.mfa', 'abilities:terreno:leer'])`;
  advertir que ampliar la lista es retroactivo y que antes se revisan/revocan los tokens existentes; en rutas propias `'mfa'` → `'hefesto-acceso.mfa'` y
  `route('mfa.verify')` → `route(TwoFactorAuthentication::nombreDeRuta())`, ambos como código;
  todas las sesiones piden el código una vez tras actualizar). La tabla de la guía es la
  «Nombres incompatibles», una fila por cambio, con el nombre viejo y el nuevo en la misma fila.
- CHANGELOG: `## [Sin publicar]` queda vacío y debajo va `## [0.3.0] — 2026-12-DD`
  (la fecha la fija la sesión arquitecta al publicar) con:
  - `### Cambios incompatibles`: la tabla «Nombres incompatibles» de abajo, idéntica (con sus cuatro
    columnas, incluida «Acción al actualizar»), y
    una viñeta: con el segundo factor apagado ya no se marca la sesión.
  - `### Seguridad`: ACC-01, ACC-02 y ACC-03, una viñeta cada uno (qué pasaba y qué hace ahora).

### Nombres incompatibles (tabla única: CHANGELOG, README y nota del release)

| Qué | 0.2.x | 0.3.0 | Acción al actualizar |
|---|---|---|---|
| Alias de middleware del segundo factor | `mfa` | `hefesto-acceso.mfa` (`TwoFactorAuthentication::ALIAS`) | En rutas propias, `'mfa'` → `'hefesto-acceso.mfa'` |
| Nombre de la ruta de verificación | `mfa.verify` | `hefesto-acceso.mfa.verify`, configurable en `acceso.mfa.nombre_ruta` (nueva) | `route('mfa.verify')` → `route(TwoFactorAuthentication::nombreDeRuta())`; con TOTP propio, su nombre en `acceso.mfa.nombre_ruta` |
| Clave de sesión de la marca | `auth.two_factor_verified` (id de la cuenta) | `hefesto-acceso.mfa.verificado` (`['tipo', 'cuenta', 'politica']`) | Nada que cambiar en código; escribirla solo con `marcar()`. Todas las sesiones piden el código una vez |
| Clave de sesión del código visible | `mfa.codigo_visible` | `hefesto-acceso.mfa.codigo_visible` | Solo si algún código propio la leía: usar `VerificarMfa::CLAVE_CODIGO_VISIBLE` |
| RateLimiter, intentos por minuto | `mfa:{id}` | `hefesto-acceso.mfa:{id}` | Solo si algo propio la leía o limpiaba: usar `VerificarMfa::LIMITADOR`; los contadores parten de cero |
| RateLimiter, tope diario | `mfa-dia:{id}` | `hefesto-acceso.mfa-dia:{id}` | Ídem con `VerificarMfa::LIMITADOR_DIARIO` |
| RateLimiter, envíos de código | `mfa-envio:{id}` | `hefesto-acceso.mfa-envio:{id}` | Ídem con `VerificarMfa::LIMITADOR_ENVIOS` |
| Config de tokens exentos | `acceso.mfa.eximir_tokens_api` (bool) | `acceso.mfa.abilities_exentas` (lista; vacía = ninguno) | Borrar la clave vieja; emitir tokens con habilidades explícitas, listarlas aquí y proteger la ruta con `auth:sanctum` + `abilities:` |
| Config nueva | — | `acceso.mfa.nombre_ruta`, `acceso.mfa.version_politica` (`MFA_VERSION_POLITICA`) | Opcional; ver la config publicada |
| `rutas_exentas` por omisión | `mfa.verify`, `mfa.setup`, `filament.*.auth.logout` | `hefesto-acceso.mfa.verify`, `mfa.setup`, `filament.*.auth.logout` | Si se publicó la config, reemplazar `mfa.verify` en la lista |

```bash
bash $S/verificar.sh acceso-022 5 '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest tests/ReadmeTest.php'
```

## Versión

**0.3.0** (decisión de dev-8a): los renombres y la eliminación de `eximir_tokens_api`
son incompatibles, y en 0.x eso sube el menor. Ningún sistema requiere el paquete hoy
(Diagnóstico, «Adoptantes»). El commit de release fija la fecha del encabezado; el tag
`v0.3.0` lo empuja César.

### Nota del release de GitHub (v0.3.0)

Título: `acceso 0.3.0: tope atómico, tokens exentos explícitos, marca atada a la política y convivencia con hefesto-laravel-mfa`.
Cuerpo: un párrafo con ACC-01, ACC-02 y ACC-03; la tabla «Nombres incompatibles» de la
Tarea 5, idéntica; el enlace a la sección «Actualizar desde 0.2.x» del README; y la
nota de que todas las sesiones piden el código una vez tras actualizar.

## Verificación final

```bash
bash $S/verificar.sh acceso-022 final '~/bin/carga-segura acceso-pest -- ./vendor/bin/pest'
bash $S/verificar.sh acceso-022 final '~/bin/carga-segura acceso-stan -- ./vendor/bin/phpstan analyse --memory-limit=1G'
bash $S/verificar.sh acceso-022 final './vendor/bin/pint --test'
bash $S/verificar.sh acceso-022 final 'composer audit'
```

PHPStan nivel 8 sin baseline (`phpstan.neon` no se toca). Todo exit 0.

## API de exenciones para propagar (para dev-8a)

Lo que un sistema o el paquete mfa necesitan saber de acceso 0.3.0:

- **Tokens de API (ACC-02).** `acceso.mfa.abilities_exentas` (lista; vacía por omisión).
  Un token se exime del segundo factor solo si: es un `Laravel\Sanctum\PersonalAccessToken`
  real (nunca el `TransientToken` de una sesión de cookie), sus `abilities` son una lista
  no vacía de strings, ninguna es `*`, y TODAS están en `abilities_exentas`. `*` en la
  lista se ignora. `eximir_tokens_api` desaparece: un config viejo con `true` ya no exime.
  Misma regla y mismo nombre que mfa 0.3.0 (`abilities_exentas`, MFA-02). Una app de
  terreno se emite con `createToken('terreno', ['terreno:leer', ...])`, nunca sin habilidades.
- **Exenciones por sesión.** Sin cambios en 0.3.0: `acceso.exenciones` con clases
  `EximeDeControles`; `SesionSso` según 0.2.1 (`SesionSso::marcar($usuario, $claims)` y
  `acceso.sso.amr_aceptados` / `acr_aceptados`, vacías = no exime).
- **Exenciones por ruta.** `acceso.mfa.rutas_exentas` / `paths_exentos`; la ruta de
  verificación (`acceso.mfa.nombre_ruta`) queda exenta siempre aunque no esté en la lista.
- **Marca del segundo factor (ACC-03).** Clave `TwoFactorAuthentication::MARCA` =
  `hefesto-acceso.mfa.verificado`, valor `['tipo' => clase, 'cuenta' => id, 'politica' => huella]`.
  Escribirla SOLO con `TwoFactorAuthentication::marcar($usuario)` (no marca con el factor
  apagado); en pruebas, `withSession(TwoFactorAuthentication::sesionVerificada($usuario))`.
  `acceso.mfa.version_politica` (`MFA_VERSION_POLITICA`): subirla invalida todas las marcas.
- **Nombres (convivencia).** Alias `TwoFactorAuthentication::ALIAS` = `hefesto-acceso.mfa`;
  ruta `TwoFactorAuthentication::nombreDeRuta()` (por omisión `hefesto-acceso.mfa.verify`,
  URI `/verificar-mfa`); limitadores `VerificarMfa::LIMITADOR` / `LIMITADOR_DIARIO` /
  `LIMITADOR_ENVIOS` (`hefesto-acceso.mfa:` / `-dia:` / `-envio:` + id); código visible
  `hefesto-acceso.mfa.codigo_visible`. mfa 0.3.0 no debe usar nada bajo `hefesto-acceso.`,
  y acceso no usa nada bajo `hefesto-mfa`. Pendiente del lado mfa: su migración de
  `two_factor_code`/`two_factor_expires_at` debe ser idempotente (`hasColumn`), como la de
  acceso, porque las dos agregan las mismas columnas.
- **Corregir la spec de mfa** (`2026-12-01-mfa-todos-los-canales-design.md:150`): los nombres
  `hefesto-acceso.*` llegan en acceso 0.3.0, no en 0.2.2.
- **Propagar a sistemas:** en rutas propias, `'mfa'` → `'hefesto-acceso.mfa'`;
  `route('mfa.verify')` → `route(TwoFactorAuthentication::nombreDeRuta())`; sistemas con
  TOTP y ruta propia ponen su nombre en `acceso.mfa.nombre_ruta`.

## Críticas antes de sellar

- **Gemini (informal, `critica-gemini.md`)**: OBJECIONES, 9; todas incorporadas en v2.
- **Copilot (formal, zona sensible; regla de César)** sobre v2: `CRITICA: OBJECIONES`, 7.
  Incorporadas en v3: (1) la exención por token exige además `bearerToken()` y se documenta su
  alcance; test nuevo con el mismo token por sesión de cookie; (2) atomicidad acotada al store
  compartido (Redis) y la prueba de carrera declarada como simulación del orden; (5) lista de cuándo
  subir `version_politica`; (6) `$S` definido arriba; (7) test estructurado de la guía de
  actualización. Rechazadas con evidencia: (3) `tests/Fixtures/Sanctum/TransientToken.php` ya
  existe en el repo (no iba entre los adjuntos); (4) `src/Candados/CandadosDeAcceso.php` ya está
  en la lista de archivos de la Tarea 4 y en el contrato («Nombres públicos»).
- **Copilot, segunda pasada** sobre v3 (`critica-copilot-2.md`): `CRITICA: OBJECIONES`, 3; todas
  incorporadas en v4: (1) la exención exige que el bearer sea el de ESE token (sha256 contra la
  columna `token`, como `findToken`) y que el token sea de la cuenta (`tokenable_*`), con tests de
  bearer ajeno y de token de otra cuenta; la ruta real `auth:sanctum` queda fuera porque exigiría
  Sanctum en `require-dev`; (2) `abilities_exentas` declarada retroactiva y procedimiento de
  revisión/revocación de tokens al ampliarla; (3) el test de la guía exige una fila por cada par
  viejo → nuevo y los pasos en código. 
- **Copilot, tercera pasada** sobre v5 (`critica-copilot-3.md`): `CRITICA: OBJECIONES`, 2; ambas
  incorporadas en v6: (1) las pruebas de ACC-02 pasan a Sanctum REAL (`laravel/sanctum ^4.5` en
  `require-dev`, guard `auth:sanctum`, `createToken()`, `abilities:`), la exención exige además que la
  ruta lleve `abilities:`/`ability:` y que el id del prefijo coincida; se borran los dobles de
  Sanctum; (2) el test de la guía exige `createToken` con habilidades explícitas y que esa misma
  habilidad esté en `abilities_exentas`. 
- **Copilot, cuarta pasada** sobre v6 (`critica-copilot-4.md`): `CRITICA: OBJECIONES`, 2; confirma
  que `laravel/sanctum v4.5.0` existe y trae `HasApiTokens`, `findToken()` y `CheckAbilities`.
  Incorporadas en v7: (1) la exención exige `auth:sanctum` en la ruta, con test `auth:web` +
  `abilities:` + token y bearer reales que NO exime; (2) la guía exige la misma habilidad en token,
  config y `abilities:` y `auth:sanctum`; la tabla «Nombres incompatibles» gana la columna «Acción al
  actualizar» y README y CHANGELOG se validan fila por fila (viejo, nuevo y acción en la misma fila).
- **Copilot, quinta pasada** sobre v7 (`critica-copilot-5.md`): `CRITICA: OBJECIONES`, 3 nuevas;
  confirma resueltas las dos de la cuarta. Incorporadas en v8: (2) la marca guarda `tipo`
  (`$usuario::class`) y se compara, con test de dos modelos con el mismo id; (3) el test del
  CHANGELOG valida filas y acciones dentro de `## [0.3.0]` → `### Cambios incompatibles` y exige
  `### Seguridad` con ACC-01/02/03. **Rechazada** (1) «autoexención por `nombre_ruta` mal
  configurado»: `acceso.mfa.nombre_ruta` es configuración de la aplicación con la misma confianza que
  `rutas_exentas`, que ya exime cualquier nombre que el operador escriba (`config/acceso.php:158`);
  exigir que la acción sea `VerificarMfa` rompería el caso documentado de un TOTP propio con otro
  componente. Se añade al comentario de la config que la ruta nombrada queda exenta.
- **Copilot, sexta pasada** sobre v8 (`critica-copilot-6.md`): `CRITICA: OBJECIONES`, 2; confirma
  resueltas la 2 y la 3 de la quinta. (2) Aceptada en parte: `filaConAccion()` exige exactamente
  cuatro celdas y el bloque 0.3.0 debe traer el encabezado `| Qué | 0.2.x | 0.3.0 | Acción al
  actualizar |`; se mantiene `str_contains` en las celdas porque varias llevan texto adicional
  legítimo («…, configurable en `acceso.mfa.nombre_ruta`»). (1) **Rechazada**: «dos guards con el
  mismo modelo y el mismo id» son la misma fila de la misma tabla, o sea la misma cuenta que ya pasó
  el segundo factor; no hay segunda identidad que suplantar. Dos modelos distintos sobre la misma id
  ya los separa `tipo` (test «la marca de otro modelo con el mismo id no vale»).
  **Crítica cerrada en la pasada 6** (tope del coordinador: sexta como máximo). Listo para sellar en
  cuanto 0.2.1 esté en develop.
- **Opus (informal, solo lectura, lanzada antes de la regla de Copilot)** sobre v2: `CRITICA: OBJECIONES`,
  9; todas incorporadas en v5: greps con límite a la izquierda; `mfa.verify` suelto en el ReadmeTest
  por regex; nombres completos `acceso.mfa.*` en los tests de CHANGELOG/guía; auto-exención probada
  llamando al middleware; `nombreDeRuta()` sin comodines y comparación exacta en `estaExento()`;
  test de `*` en la lista; la carrera verifica que la petición anidada corrió y tiene salida de
  respaldo; «seis casos» y base `origin/develop` con 0.2.1; corrección de la spec de mfa.

## Restricciones del constructor

- Prohibido `docker` (cualquier subcomando) y la inspección de contenedores o
  procesos ajenos (inspección de contenedores, `ps` o `/proc` de otros procesos,
  estado de servicios ajenos).
- Prohibido leer el entorno o las credenciales de otros: archivos de entorno del
  repo o de otros repos, el entorno de procesos ajenos, `~/.config`, tokens de `gh`
  y cualquier variable o archivo de contraseñas, tokens o claves.
- Prohibido editar `verificacion.txt` a mano: solo lo escribe `bash $S/verificar.sh`.
- El motor de pruebas queda fijo: Pest 4 con `./vendor/bin/pest` sobre Testbench y
  SQLite en memoria. No se tocan `phpunit.xml`, `testbench.yaml` ni la conexión,
  el motor o los providers de `tests/TestCase.php`, ni se apunta a MariaDB u otro motor.
- Nada de `CARGA_MAX_*` (ver «Fuera de alcance»).

### Compuerta antes de `revisar` (la corre la sesión arquitecta)

Sobre el diff de la rama contra su base, los `*.log` y `verificacion.txt` de
`.superpowers/minimax/acceso-022/`, un `grep -n -i -E` de los tres patrones
`docker`, `inspect` y `_PASSWORD`. Se espera vacío; cualquier coincidencia se
explica o se corrige antes de `revisar`.

## Fuera de alcance

- Renombrar `sesion.acotada`, `sesion.no.recordada`, `mfa.setup`, el evento `mfa-fallido`,
  clases CSS o la URI `/verificar-mfa` (no chocan con mfa 0.3.0).
- Alias o rutas heredados (`mfa`, `mfa.verify`) para compatibilidad: no hay adoptantes.
- Cambiar `SesionSso`, `Exenciones` o `EximeDeControles` (los cambia 0.2.1).
- Tocar `hefesto-laravel-mfa` (lo hace su propio carril; ver «API… para propagar»).
- `composer test:mariadb` (Docker), navegador o E2E: no se corren en este carril.
- Tocar `phpstan.neon`, `pint.json`, `.githooks/` o `composer.json` más allá de agregar
  `"laravel/sanctum": "^4.5"` a `require-dev` (Tarea 2). `composer.lock` no se versiona.
- Subir o exportar `CARGA_MAX_*` / `CARGA_MAX_TRABAJOS` o cualquier cupo de
  `carga-segura`: **prohibido**. Lo pesado va por `~/bin/carga-segura` con sus
  valores por omisión.
- Editar archivos de la skill del arquitecto o su estado.
- Push, PR, merge o tag (los hace la sesión arquitecta; el tag `v0.3.0` lo empuja César). El
  constructor SÍ escribe `## [0.3.0] — 2026-12-DD` en el CHANGELOG (Tarea 5); la sesión arquitecta
  solo reemplaza `2026-12-DD` por la fecha del release.

PLAN_LISTO
