# Plan: Seguridad, etapa 1b del segundo factor (terreno con cuenta rescatada, topes fijos y rescate de 5 minutos)

## Diagnóstico

Base: rama `feature/claude-mfa-tres-metodos-20261116`, punta `e6361bac`, con
`muni-graneros/laravel-muni-mfa` en `v1.25.1` (`composer.json:30`, `composer.lock:5582-5583`). Una
auditoría de seguridad encontró tres cosas que se corrigen ANTES de publicar la etapa 1.

**1. ALTO — la app de terreno de una cuenta con corte recibe un 500 al autorizar su canal.**

- `bootstrap/app.php:135`: `/broadcasting/auth` lleva
  `['web', 'auth:sanctum,web', 'mfa', CanalesPorTokenSoloDeTerreno::class, 'throttle:broadcasting-auth']`.
- Con Bearer, `auth:sanctum,web` deja como guard por omisión el de Sanctum, que es un
  `RequestGuard` (lo dice el propio comentario de `bootstrap/app.php:141-147`).
- `vendor/muni-graneros/laravel-muni-mfa/src/Http/Middleware/ExigirSegundoFactor.php:55` (alias
  `mfa`) llama `CerrarSesionesRevocadas::cerrarSiFueRevocada($request)` ANTES de mirar la exención de
  tokens personales (`ExigirSegundoFactor.php:72`).
- `vendor/muni-graneros/laravel-muni-mfa/src/Http/Middleware/CerrarSesionesRevocadas.php:78-90`: la
  petición tiene sesión (grupo `web`), `Auth::guard()` es el `RequestGuard` de Sanctum, la sesión de
  una petición por Bearer no trae `auth.ingreso_en`, así que con `users.sesiones_validas_desde` no
  nulo `ingresoPosteriorAlCorte()` da `false` (`:139-148`) y se ejecuta `$guard->logout()` (`:90`).
  `RequestGuard` no tiene `logout()`: excepción, respuesta 500. El teléfono de un patrullero rescatado
  con `panel:codigo-de-rescate` deja de recibir su turno en vivo.
- Se corrige en el paquete, versión **1.25.2** (etiqueta `v1.25.2`). Acá: subir la dependencia y
  dejar el test de punta a punta por HTTP.
- `tests/Feature/GateMfaBroadcastingTest.php:71-88` cubre el token SIN corte y con
  `Sanctum::actingAs()` (`:82`), no con un token real por cabecera. El patrón de token real por
  Bearer es el de `tests/Feature/AvisarActualizacionTerrenoTest.php:131-141`
  (`createToken(..., ['terreno'])->plainTextToken` + `Authorization: Bearer` + `postJson`).
- La sesión de COOKIE anterior al corte no pasa por ese camino: `CerrarSesionesRevocadas` está en el
  grupo `web` y en la prioridad ANTES de autenticar
  (`vendor/muni-graneros/laravel-muni-mfa/src/MuniMfaServiceProvider.php:223-224`); ahí el guard es
  `web` (`SessionGuard`), `logout()` existe, la sesión se invalida y `auth:sanctum,web` ya no
  encuentra a nadie: `AuthenticationException` → 302 a `/login` (`bootstrap/app.php:363`, ruta
  `ingresar`). Es lo mismo que afirma `tests/Feature/CerrarSesionesRevocadasTest.php:46-55` para
  `mfa.verify`. Ese comportamiento es correcto con 1.25.1 y debe seguir igual con 1.25.2.

**2. BAJO — los topes del código quedaron ajustables desde el entorno.**

- `config/muni-mfa.php:94-98`: `intentos_por_dia.maximo` sale de `MFA_TOPE_DIARIO` y
  `fallos_por_codigo` de `MFA_FALLOS_POR_CODIGO`.
- `git show origin/develop:config/mfa.php`, líneas 46-54: `'intentos_por_dia' => 30` e
  `'intentos_por_codigo' => 5`, con «Fijos a propósito: no se aflojan desde el .env.».
- `.env.example:194-199`: la etapa 1 agregó las dos variables comentadas (no estaban en
  `origin/develop`). Nada más en el repo las nombra (`git grep` fuera de `vendor/`).

**3. BAJO — el código de rescate vive el doble.**

- `config/muni-mfa.php:111`: `'rescate' => ['vigencia_minutos' => 10, 'fallos' => 3]`.
- `git show origin/develop:app/Support/RescateDelSegundoFactor.php`, línea 68:
  `public const MINUTOS_VIGENCIA = 5;`.
- El paquete lo lee con `Muni\Mfa\Support\CodigoPendiente::minutosDeRescate()`
  (`vendor/muni-graneros/laravel-muni-mfa/src/Support/CodigoPendiente.php:89-98`);
  `tests/Feature/CodigoDeRescateTest.php:351` viaja `minutosDeRescate() * 60 + 1` segundos, así que no
  depende del número.

Hechos que el constructor debe respetar:

- `users.sesiones_validas_desde` es un entero en microsegundos (`app/Models/User.php:177`) y no es
  fillable: se siembra con `forceFill([...])->save()` y `CerrarSesionesRevocadas::microsegundos()`,
  como `tests/Feature/CerrarSesionesRevocadasTest.php:48`.
- `canalesQueDecidenDeVerdad()` (`tests/Pest.php:167-172`) pone el broadcaster en `reverb` y vuelve a
  registrar `routes/channels.php`; sin eso la regla del canal no se evalúa.
- El canal del teléfono es `private-turno.{id}` (`routes/channels.php:85-97`): lo autoriza ser
  ocupante de un turno abierto.
- La marca del segundo factor es `Muni\Mfa\Support\MarcaDeVerificacion::CLAVE` con el id como TEXTO.
- Los tests se corren SIEMPRE con
  `/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" <argumentos de pest>` (stack efímero con
  MariaDB, Redis y credenciales de Reverb de mentira). Nunca `php artisan test` ni `./vendor/bin/pest`
  directo, y nunca contra una base que no sea la de ese script.
- No se lee ni se modifica `.env`.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Son correcciones puntuales de configuración, una subida de dependencia y tests; no hay estructura que diseñar.

## Tarea 1

La app de terreno de una cuenta con corte sigue autorizando su canal: test por HTTP y dependencia a
`^1.25.2`.

**Archivos:** `tests/Feature/TerrenoConCuentaRescatadaAutorizaSuCanalTest.php` (nuevo),
`composer.json`, `composer.lock`.

1. Crear `tests/Feature/TerrenoConCuentaRescatadaAutorizaSuCanalTest.php` con EXACTAMENTE este
   contenido:

```php
<?php

declare(strict_types=1);

use App\Enums\RolOcupante;
use App\Models\Turno;
use App\Models\User;
use App\Models\Vehiculo;
use App\Support\Roles;
use Database\Seeders\RolesSeeder;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Muni\Mfa\Http\Middleware\CerrarSesionesRevocadas;
use Muni\Mfa\Support\MarcaDeVerificacion;

/**
 * El rescate del segundo factor (`panel:codigo-de-rescate`) deja un corte en la
 * cuenta (`users.sesiones_validas_desde`): toda SESIÓN que ingresó antes se
 * cierra. Un token personal no es una sesión: la app de terreno entra por
 * Bearer, sin instante de ingreso que comparar, y su token se revoca por su
 * propio camino (`terreno:revocar-tokens`).
 *
 * Con laravel-muni-mfa 1.25.1, `/broadcasting/auth` por Bearer de una cuenta
 * con corte terminaba en 500: el middleware `mfa` aplicaba el corte sobre el
 * guard de Sanctum (un `RequestGuard`, sin `logout()`). El teléfono del
 * patrullero rescatado dejaba de recibir su turno en vivo. Corregido en 1.25.2.
 *
 * El segundo caso cuida que el arreglo no afloje lo que el corte sí debe
 * cerrar: la sesión de cookie anterior al rescate no firma ningún canal.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    canalesQueDecidenDeVerdad();

    $this->seed(RolesSeeder::class);

    config()->set('muni-mfa.enabled', true);

    $this->patrullero = User::factory()->create();
    $this->patrullero->assignRole(Roles::PATRULLERO);

    $this->turno = Turno::abrir(
        [[$this->patrullero, RolOcupante::Conductor]],
        Vehiculo::factory()->create(),
        User::factory()->create(),
    );

    $this->corte = CerrarSesionesRevocadas::microsegundos(now());
    $this->patrullero->forceFill(['sesiones_validas_desde' => $this->corte])->save();
    $this->patrullero = $this->patrullero->fresh();
});

it('la app de terreno de una cuenta con corte sigue autorizando su canal', function () {
    $credencial = $this->patrullero->createToken('app-terreno', ['terreno'])->plainTextToken;

    $this->withHeader('Authorization', "Bearer {$credencial}")
        ->postJson('/broadcasting/auth', [
            'socket_id' => '123.456',
            'channel_name' => 'private-turno.'.$this->turno->id,
        ])
        ->assertOk()
        ->assertJsonStructure(['auth']);

    // El corte no es quien revoca tokens: el del teléfono sigue en la base.
    expect($this->patrullero->tokens()->count())->toBe(1);
});

it('una sesión de cookie anterior al corte no autoriza el canal', function () {
    $this->actingAs($this->patrullero)
        ->withSession([
            // Con el segundo factor ya pasado: lo único que puede frenarla es el corte.
            MarcaDeVerificacion::CLAVE => (string) $this->patrullero->id,
            CerrarSesionesRevocadas::CLAVE_INGRESO => $this->corte - 60_000_000,
        ])
        ->post('/broadcasting/auth', [
            'socket_id' => '123.456',
            'channel_name' => 'private-turno.'.$this->turno->id,
        ])
        ->assertRedirect(route('ingresar'));

    $this->assertGuest('web');
});

it('una sesión de cookie posterior al corte sí lo autoriza', function () {
    $this->actingAs($this->patrullero)
        ->withSession([
            MarcaDeVerificacion::CLAVE => (string) $this->patrullero->id,
            CerrarSesionesRevocadas::CLAVE_INGRESO => $this->corte + 1_000_000,
        ])
        ->post('/broadcasting/auth', [
            'socket_id' => '123.456',
            'channel_name' => 'private-turno.'.$this->turno->id,
        ])
        ->assertOk();
});
```

2. **Rojo de partida, ANTES de tocar `composer.json`** (con el paquete todavía en 1.25.1). El primer
   caso debe fallar con un 500 en lugar del 200:

```bash
bash "$S/verificar.sh" mfa-etapa-1b 1 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TerrenoConCuentaRescatadaAutorizaSuCanalTest.php --filter="la app de terreno de una cuenta con corte"'
```

   Si ese caso pasa en verde con 1.25.1, o falla por otra cosa que no sea el 500 (un 403 del canal,
   un error de fábrica, credenciales de Reverb), NO seguir: escribir `bloqueo.md` con la salida. No
   se ajusta el test para forzar el rojo.
   Los otros dos casos (cookie anterior y posterior al corte) se esperan en verde ya con 1.25.1: son
   candados de no regresión, no parte del rojo. Si alguno falla con 1.25.1, anotarlo en `reporte.md`
   con la salida y seguir; deben quedar verdes tras el paso 4. No se cambia lo que afirman.
3. En `composer.json:30` cambiar `"muni-graneros/laravel-muni-mfa": "^1.25.1"` por
   `"muni-graneros/laravel-muni-mfa": "^1.25.2"`. Nada más en ese archivo.
4. `composer update muni-graneros/laravel-muni-mfa --no-interaction` (SIN `--with-dependencies` ni
   `--with-all-dependencies`). En `composer.lock` debe cambiar solo ese paquete. Si composer no
   encuentra una versión etiquetada ≥ 1.25.2, o exige mover otro paquete, detenerse y escribir
   `bloqueo.md` con la salida. NUNCA sustituir por una rama `dev-*`, un commit ni un repositorio
   `path`.
5. Los scripts de composer republican assets en `public/`: dejarlo como estaba, igual que la Tarea 1
   de la etapa 1: `git checkout -- public` y
   `git clean -f -- public/js/filament public/css/filament`.
6. Commit: `git commit --only -- composer.json composer.lock tests/Feature/TerrenoConCuentaRescatadaAutorizaSuCanalTest.php`
   con el mensaje `fix(mfa): la app de terreno de una cuenta rescatada vuelve a autorizar su canal`.

**Verificación:**

```bash
bash "$S/verificar.sh" mfa-etapa-1b 1 'composer show muni-graneros/laravel-muni-mfa | grep -E "^versions *: \* v?1\.(25\.([2-9]|[1-9][0-9])|2[6-9])"'
bash "$S/verificar.sh" mfa-etapa-1b 1 'composer validate --no-check-publish'
bash "$S/verificar.sh" mfa-etapa-1b 1 'test "$(git diff e6361bac -- composer.lock | grep -c -E "^[-+] +\"name\":")" = 0 && test "$(git diff e6361bac -- composer.lock | grep -c -E "^[-+] +\"version\":")" = 2'
bash "$S/verificar.sh" mfa-etapa-1b 1 'test -z "$(git status --porcelain -- public)"'
bash "$S/verificar.sh" mfa-etapa-1b 1 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/TerrenoConCuentaRescatadaAutorizaSuCanalTest.php tests/Feature/GateMfaBroadcastingTest.php tests/Feature/CerrarSesionesRevocadasTest.php tests/Feature/AvisarActualizacionTerrenoTest.php tests/Feature/MfaDelPaqueteTest.php'
```

## Tarea 2

Topes fijos y rescate de 5 minutos.

**Archivos:** `tests/Feature/ConfiguracionDelSegundoFactorTest.php`, `config/muni-mfa.php`,
`.env.example`, `CHANGELOG.md`.

1. En `tests/Feature/ConfiguracionDelSegundoFactorTest.php`, agregar el import
   `use Muni\Mfa\Support\CodigoPendiente;` (orden alfabético, antes de `use Spatie\Csp\AddCspHeaders;`)
   y, al FINAL del archivo, este caso (sin tocar los tres existentes):

```php
/*
 * Los topes del código eran literales en el `config/mfa.php` propio («fijos a
 * propósito: no se aflojan desde el .env») y el rescate vivía 5 minutos. La
 * copia publicada del paquete los trae ajustables por `MFA_TOPE_DIARIO` y
 * `MFA_FALLOS_POR_CODIGO`, y el rescate en 10: un `.env` mal copiado dejaba
 * probar miles de códigos al día. Acá se carga el archivo con esas variables
 * en 9999, igual que `tests/Unit/ConfigEnvVaciaTest.php` (env() lee $_SERVER,
 * $_ENV y getenv(): se fijan y se restauran los tres).
 */
it('los topes del código y la vigencia del rescate no se aflojan desde el entorno', function () {
    $variables = ['MFA_TOPE_DIARIO', 'MFA_FALLOS_POR_CODIGO'];

    $previos = [];
    foreach ($variables as $variable) {
        $previos[$variable] = [$_SERVER[$variable] ?? null, $_ENV[$variable] ?? null, getenv($variable)];
    }

    try {
        foreach ($variables as $variable) {
            $_SERVER[$variable] = '9999';
            $_ENV[$variable] = '9999';
            putenv($variable.'=9999');
        }

        $config = require config_path('muni-mfa.php');
    } finally {
        foreach ($previos as $variable => [$server, $env, $getenv]) {
            if ($getenv === false) {
                putenv($variable);
            } else {
                putenv($variable.'='.$getenv);
            }

            foreach ([['_SERVER', $server], ['_ENV', $env]] as [$tabla, $valor]) {
                if ($valor === null) {
                    unset($GLOBALS[$tabla][$variable]);
                } else {
                    $GLOBALS[$tabla][$variable] = $valor;
                }
            }
        }
    }

    expect($config['intentos_por_dia'])->toBe(['maximo' => 30, 'segundos' => 86400])
        ->and($config['fallos_por_codigo'])->toBe(5)
        ->and($config['rescate'])->toBe(['vigencia_minutos' => 5, 'fallos' => 3]);

    // Y lo que la aplicación ya cargó dice lo mismo.
    expect(config('muni-mfa.intentos_por_dia.maximo'))->toBe(30)
        ->and(config('muni-mfa.fallos_por_codigo'))->toBe(5)
        ->and(config('muni-mfa.rescate.vigencia_minutos'))->toBe(5)
        ->and(CodigoPendiente::minutosDeRescate())->toBe(5);

    // Nadie las ofrece como perilla.
    expect((string) file_get_contents(config_path('muni-mfa.php')))->not->toContain('MFA_TOPE_DIARIO')
        ->and((string) file_get_contents(config_path('muni-mfa.php')))->not->toContain('MFA_FALLOS_POR_CODIGO')
        ->and((string) file_get_contents(base_path('.env.example')))->not->toContain('MFA_TOPE_DIARIO')
        ->and((string) file_get_contents(base_path('.env.example')))->not->toContain('MFA_FALLOS_POR_CODIGO');
});
```

2. Rojo, antes de tocar la configuración (debe fallar: hoy da 9999 y 10):

```bash
bash "$S/verificar.sh" mfa-etapa-1b 2 --rojo '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ConfiguracionDelSegundoFactorTest.php --filter="no se aflojan desde el entorno"'
```

3. En `config/muni-mfa.php`, reemplazar las líneas 94-98 (el comentario de dos líneas y las dos
   claves) por:

```php
    // Fijos a propósito: no se aflojan desde el .env. El paquete los publica
    // ajustables por entorno; acá vuelven a ser literales, como en el
    // `config/mfa.php` que este archivo reemplazó: un `.env` mal copiado no
    // puede regalar miles de intentos.
    'intentos_por_dia' => ['maximo' => 30, 'segundos' => 86400],

    'fallos_por_codigo' => 5,
```

   y la línea 111 por:

```php
    // 5 minutos, como el rescate propio que este paquete reemplazó (el
    // paquete publica 10): es la salida de quien agotó el tope diario.
    'rescate' => ['vigencia_minutos' => 5, 'fallos' => 3],
```

   No tocar nada más del archivo: `use Muni\Mfa\Support\VariableDeEntorno;` se sigue usando en
   `enabled`, `ofrecer_respaldo` y `show_code`; `vigencia_minutos` (código normal) sigue en 10.
4. En `.env.example`, borrar las seis líneas 194-199 (los dos comentarios de dos líneas y
   `# MFA_TOPE_DIARIO=30`, `# MFA_FALLOS_POR_CODIGO=5`). Quedan `MFA_ENABLED`, `MFA_SHOW_CODE` y el
   bloque de `MFA_OFRECER_RESPALDO`, seguido de la línea en blanco y `# Respaldos`.
5. Si `git grep -n -i -E "rescate.{0,80}10 minutos|10 minutos.{0,80}rescate" -- docs README.md resources lang`
   encuentra un texto que prometa 10 minutos para el código de RESCATE, corregirlo a 5 y sumar ese
   archivo al commit. Los 10 minutos del código normal no se tocan.
6. En `CHANGELOG.md`, sección `## [Sin publicar]` → `### Cambiado`, entrada «**El segundo factor es
   el de `laravel-muni-mfa`.**» (línea 10): insertar, justo ANTES de `Candados:`, este texto (una sola
   línea, dentro del mismo párrafo):

```text
Requiere `laravel-muni-mfa` **1.25.2 o posterior**: con 1.25.1, la app de terreno de una cuenta rescatada (`panel:codigo-de-rescate`) recibía un error 500 al autorizar su canal en vivo, porque el corte de sesiones se aplicaba también a la petición por token; el corte sigue cerrando las sesiones de navegador anteriores al rescate. Los topes del código siguen **fijos** (30 códigos por cuenta al día, 5 fallos por código): no se ajustan desde el `.env`, y `MFA_TOPE_DIARIO` y `MFA_FALLOS_POR_CODIGO` no tienen efecto en este sistema. El código de rescate sigue venciendo a los **5 minutos**.
```

   y agregar al final de la lista de candados de esa misma entrada, antes del punto final:
   `, `tests/Feature/TerrenoConCuentaRescatadaAutorizaSuCanalTest.php``.
7. Commit: `git commit --only -- config/muni-mfa.php .env.example CHANGELOG.md tests/Feature/ConfiguracionDelSegundoFactorTest.php`
   (más lo que haya corregido el paso 5) con el mensaje
   `fix(mfa): los topes del código vuelven a ser fijos y el rescate dura 5 minutos`.

**Verificación:**

```bash
bash "$S/verificar.sh" mfa-etapa-1b 2 'php -l config/muni-mfa.php'
bash "$S/verificar.sh" mfa-etapa-1b 2 'test -z "$(git grep -n -E "MFA_TOPE_DIARIO|MFA_FALLOS_POR_CODIGO" -- config .env.example app routes bootstrap docker .github)"'
bash "$S/verificar.sh" mfa-etapa-1b 2 'grep -q "1.25.2 o posterior" CHANGELOG.md && grep -q "TerrenoConCuentaRescatadaAutorizaSuCanalTest" CHANGELOG.md'
bash "$S/verificar.sh" mfa-etapa-1b 2 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/ConfiguracionDelSegundoFactorTest.php tests/Unit/ConfigEnvVaciaTest.php tests/Feature/CodigoDeRescateTest.php tests/Feature/MfaTopesDeIntentosTest.php tests/Feature/MfaDelPaqueteTest.php'
```

### Verificación final (toda la etapa)

```bash
bash "$S/verificar.sh" mfa-etapa-1b final '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" --exclude-group=concurrencia'
bash "$S/verificar.sh" mfa-etapa-1b final './vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
bash "$S/verificar.sh" mfa-etapa-1b final './vendor/bin/pint --test'
bash "$S/verificar.sh" mfa-etapa-1b final 'test -z "$(git status --porcelain | grep -v -E "^\?\? (vendor/|public/build/)")"'
bash "$S/verificar.sh" mfa-etapa-1b final 'red-team-fuzzer --base origin/develop .'
bash "$S/verificar.sh" mfa-etapa-1b final 'universal-pattern-detector --with-semgrep --base origin/develop .'
```

### Reglas

- `reporte.md` y `bloqueo.md` van en `.superpowers/minimax/mfa-etapa-1b/` (carpeta ignorada por git).
- Si `composer update` no encuentra `1.25.2` (etiqueta sin publicar, credenciales, red): `bloqueo.md`
  con la salida completa y detenerse. Nunca una rama `dev-*`. La Tarea 2 no depende de la 1 y se
  puede completar igual; se reporta la 1 como bloqueada.
- Un test que falle y no sea de este cambio se comprueba en la copia limpia de la base:
  `/home/cesar/.local/share/seg-mfa/seg-test.sh /tmp/ai-worktrees/seguridad-assets-filament <ruta del test>`
  (no escribir nada en ese worktree). Si allá también falla, va a `reporte.md`; si allá pasa, lo
  rompió este cambio y se arregla. No se usa `->todo()`, `->skip()` ni se borra un test.
- No se modifica nada bajo `vendor/`, ni el arnés de revisión (la skill, `verificar.sh`,
  `seg-test.sh`), ni `.env`.
- Commits: uno por tarea, `git commit --only -- <rutas>`, mensaje en español, Conventional Commits,
  sin atribución a ninguna IA (ni `Co-Authored-By` ni «Generated with»).

### Criterios de aceptación (toda la etapa)

- `composer.json` exige `muni-graneros/laravel-muni-mfa` `^1.25.2` y `composer.lock` lo fija en una
  versión etiquetada ≥ 1.25.2, nunca una rama `dev-*`; respecto de `e6361bac`, en `composer.lock` no
  cambió la versión de ningún otro paquete.
- `tests/Feature/TerrenoConCuentaRescatadaAutorizaSuCanalTest.php` existe con sus tres casos en
  verde, y `verificacion.txt` registra el rojo del primero tomado con 1.25.1.
- `config/muni-mfa.php` tiene `intentos_por_dia.maximo` = 30 y `fallos_por_codigo` = 5 como
  literales, con el comentario «Fijos a propósito: no se aflojan desde el .env», y
  `rescate.vigencia_minutos` = 5. Ni ese archivo ni `.env.example` nombran `MFA_TOPE_DIARIO` ni
  `MFA_FALLOS_POR_CODIGO`.
- `tests/Feature/ConfiguracionDelSegundoFactorTest.php` conserva sus tres casos y suma el cuarto,
  con su rojo registrado.
- `CHANGELOG.md` cuenta la versión mínima del paquete, los topes fijos y los 5 minutos del rescate.
- `public/` sin cambios; árbol limpio salvo `vendor/` y `public/build/`.
- Dos commits nuevos sobre `e6361bac`, en español, Conventional Commits, sin atribución a ninguna IA.

## Tarea 3

Dos afirmaciones que pasan sin probar nada (hallazgo de la revisión de Antigravity sobre la etapa 1).

Con el paquete, la marca de sesión (`MarcaDeVerificacion::CLAVE`) vale el id de la cuenta como texto
o no existe; nunca `true`. Dos tests siguen comparando contra `true`, así que pasarían aunque la
sesión quedara verificada por error:

- `tests/Feature/GateMfaLivewireTest.php:149`:
  `expect(session(MarcaDeVerificacion::CLAVE))->not->toBeTrue();`
  → `expect(session(MarcaDeVerificacion::CLAVE))->toBeNull();`
  y, en la línea siguiente, agregar `expect(MarcaDeVerificacion::estaVerificada())->toBeFalse();`
- `tests/Feature/SesionAMediasNoAtrapaTest.php:83`:
  `->and(session()->get(MarcaDeVerificacion::CLAVE))->not->toBe(true);`
  → `->and(session()->get(MarcaDeVerificacion::CLAVE))->toBeNull();`

Después, buscar el mismo patrón en todo `tests/`:
`git grep -n -E "not->toBe\(true\)|not->toBeTrue\(\)" -- tests` y, en cada ocurrencia que compare la
marca del segundo factor (`MarcaDeVerificacion::CLAVE` o `'auth.two_factor_verified'`), aplicar la
misma corrección. Las que comparen otra cosa no se tocan.

Si alguno de los dos tests FALLA con la afirmación corregida, no volver a la afirmación débil:
significa que la sesión queda marcada cuando no debe. Escribir `bloqueo.md` con el test y el valor
que tiene la marca.

**Verificación:**

```bash
bash "$S/verificar.sh" mfa-etapa-1b 3 '/home/cesar/.local/share/seg-mfa/seg-test.sh "$PWD" tests/Feature/GateMfaLivewireTest.php tests/Feature/SesionAMediasNoAtrapaTest.php'
bash "$S/verificar.sh" mfa-etapa-1b 3 'test -z "$(git grep -n -E "(MarcaDeVerificacion::CLAVE|two_factor_verified).*not->toBe(True)?\(" -- tests)"'
```

Commit: `git commit --only -- tests/Feature/GateMfaLivewireTest.php tests/Feature/SesionAMediasNoAtrapaTest.php`
(más cualquier otro test corregido por el mismo patrón), mensaje en español Conventional Commits,
sin atribución a ninguna IA. La «Verificación final» de la Tarea 2 se corre DESPUÉS de esta tarea.

## Fuera de alcance

- El paquete `laravel-muni-mfa` (el arreglo de 1.25.2 se hace y se etiqueta allá) y cualquier cosa
  bajo `vendor/`.
- La etapa 2: passkey, autenticador, códigos de recuperación, sus migraciones, el ítem de menú y las
  interfaces del `User`.
- Los assets de Filament en `public/`.
- `git push`, PR, merge, despliegue y cualquier acción sobre producción.
- Los demás repos y sistemas que usan el paquete.

PLAN_LISTO
