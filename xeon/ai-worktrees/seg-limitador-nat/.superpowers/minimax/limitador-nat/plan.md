# Plan: el checksum de Livewire se verifica antes que su limitador nativo (bloqueo de toda la NAT)

Rama `bugfix/livewire-limitador-nat`, base `origin/develop` (`679b7189`). Worktree:
`/home/cesar/ai-worktrees/seg-limitador-nat`. **Zona sensible** (límites de intentos, integridad del estado de Livewire).

## Diagnóstico

- `vendor/livewire/livewire/src/Mechanisms/HandleComponents/Checksum.php` (v4.4.10): `verify()` llama primero a
  `enforceRateLimit()` (línea 17) y recién después compara el checksum (línea 25). La llave es
  `'livewire-checksum-failures:'.request()->ip()` (línea 78), tope 10 fallos en 600 s (líneas 11-12). Con 10 checksums
  inválidos desde una IP, TODA petición de Livewire de esa IP responde 429 durante diez minutos, también las válidas.
  El municipio entero sale por una sola NAT: cualquiera adentro (o una pestaña vieja tras rotar `APP_KEY`) deja sin
  panel a todos. Reportado a Livewire como GHSA-phmw-mmrf-ghfv; no hay versión corregida.
- Quién llama a `Checksum::verify()`: `HandleComponents::fromSnapshot()` (línea 249, snapshot exterior y, vía
  `SupportLazyLoading::resurrectMountParams()` línea 236, el diferido de `__lazyLoad`) y
  `Filament\Livewire\ValidatePanelOrigin` (líneas 117 y 171: exterior y diferidos, en el evento `request`).
- `app/Http/Middleware/SnapshotDeLivewireBienFormado.php` ya corre ANTES de ese evento (grupo `web`,
  `bootstrap/app.php:330`), decodifica el snapshot exterior (línea 92) y los diferidos (líneas 77-80) y garantiza la
  forma mínima (`checksum` string, `data` array, `memo` array con `id` y `name`). Hoy NO compara el checksum: un
  snapshot bien formado con checksum falso pasa (línea 38) y lo cuenta Livewire.
- `tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php:83` fija el comportamiento actual («deja a Livewire
  decidir… y lo cuenta en el limitador de Livewire»): hay que reemplazar esa prueba.

## Decisiones

1. El middleware compara el checksum él mismo, después de la guardia de forma y antes de `$next`: sobre una copia del
   snapshot decodificado, saca `checksum`, y compara con `hash_equals(Checksum::generate($copia), $recibido)`.
   `Checksum::generate()` es la misma función con la que Livewire firma (quita `memo.children`), así que no hay dos
   algoritmos que mantener. No se llama a `Checksum::verify()` (es la que cobra el limitador nativo).
2. Cubre el snapshot exterior de CADA componente y CADA diferido `__lazyLoad` (los mismos que hoy pasan por
   `formaMinimaValida`). Se decodifica una sola vez por snapshot: la guardia de forma y la del checksum usan el mismo
   arreglo decodificado.
3. Un checksum inválido se cobra en el MISMO cupo que el malformado (llave `livewire-snapshot-malformado:` +
   `RedDeOrigen::de($request->ip())`, config `seguridad.snapshot_malformado`): un solo cupo de «envíos inválidos» por
   red, un cobro por petición (no por componente). Responde `419` dentro del cupo (lo que el cliente de Livewire ya
   entiende como «la página expiró») y `429` al pasarlo. Lo malformado sigue respondiendo `404`/`429` como hoy.
4. Una petición válida no consulta ni toca ningún contador (igual que hoy): quien comparte IP con el que falla sigue
   trabajando. Como el inválido nunca llega a Livewire, el contador nativo no se llena.
5. `RateLimiter::hit()` queda como está (no se cambia la primitiva del contador en este carril).
6. No se desactiva ni se parchea el limitador de Livewire en `vendor/`.
7. Riesgo aceptado y escrito: Livewire comprueba el token de release antes que el checksum
   (`SupportReleaseTokens.php:17-21`) para no contar las pestañas viejas tras un despliegue. Acá una pestaña vieja
   con checksum inválido (rotación de `APP_KEY`) SÍ cobra en el cupo de su red: pasado el cupo recibe 429 en vez de
   419 durante la ventana (60 s), y solo las peticiones inválidas; al recargar trabaja normal. No se exime por release
   porque sería una forma de esquivar el cupo. Va en el docblock y en la documentación.
8. Crítica independiente del plan: la hizo Opus (DeepSeek sin saldo), sin objeciones bloqueantes; sus objeciones
   menores están incorporadas. Por eso se sella con `ARQ_CRITICA_PLAN=0`.

## Entorno

- `vendor/` no existe en el worktree. `composer.lock` es idéntico al de `/home/cesar/ai-worktrees/seg-filament-512`:
  comprobar con `cmp composer.lock /home/cesar/ai-worktrees/seg-filament-512/composer.lock` y, si son iguales, copiar
  `cp -a --reflink=auto /home/cesar/ai-worktrees/seg-filament-512/vendor vendor`. Si difieren, escribir `bloqueo.md`.
  `vendor/` no se commitea.
- Pest SOLO así (levanta MariaDB y Redis propios del worktree), siempre el MISMO texto por verificación:
  `~/bin/carga-segura seg-nat -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-limitador-nat <rutas>`
- PHPStan y Pint en la imagen del proyecto:
  `~/bin/carga-segura seg-nat -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-limitador-nat:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
- La cola de `carga-segura` puede tardar: esperar, no cancelar. **Prohibido** definir o subir `CARGA_MAX_TRABAJOS` o
  `CARGA_MAX_HOLGADO`. Sin `pkill -f`. No tocar `phpunit.xml`, `.githooks` ni archivos de entorno reales.
- El aviso de phpdotenv «Failed to open stream» es del entorno (no hay archivo de entorno) y no es un fallo.
- Al terminar, retirar los contenedores que levantó `seg-test.sh` para este worktree
  (`docker ps --format '{{.Names}}' | grep seg-mfa-` y quitar SOLO los dos cuyo sufijo corresponde a este worktree:
  el sufijo es `printf '%s' /home/cesar/ai-worktrees/seg-limitador-nat | sha256sum | cut -c1-6`).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es una comprobación más dentro de un middleware que ya existe
  (una función privada y una rama de rechazo). No hay familia de algoritmos ni variación que justifique Strategy o
  Chain of Responsibility; el propio middleware ya es el eslabón de la cadena del framework.

## Tarea 1 — El middleware rechaza y cobra el checksum inválido; Livewire nunca lo ve

### Pruebas de aceptación (primero, en rojo)

**1a.** Crear `tests/Feature/Seguridad/ChecksumDeLivewirePorNatTest.php` con EXACTAMENTE este contenido:

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\Ingresar;
use App\Support\Seguridad\RedDeOrigen;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Testing\TestResponse;
use Livewire\Livewire;
use Livewire\Mechanisms\HandleComponents\Checksum;
use Livewire\Mechanisms\HandleRequests\HandleRequests;

/*
 * El limitador nativo de Livewire cuenta los checksums inválidos por IP literal y revisa el
 * cupo ANTES de validar: diez fallos desde la NAT municipal dejaban a toda esa IP en 429 por
 * diez minutos (GHSA-phmw-mmrf-ghfv). `SnapshotDeLivewireBienFormado` compara el checksum
 * antes que Livewire, cobra solo los fallos en su cupo por red y nunca frena una petición
 * válida. Acá el limitador nativo está ENCENDIDO (en pruebas viene apagado) para demostrar
 * que no se llena.
 */

uses(RefreshDatabase::class);

/** @return list<string> */
function natIps(): array
{
    return ['127.0.0.1', '2001:db8:1:2::1', '2001:db8:1:2::ffff', '2001:db8:9:9::1'];
}

function natLlavePropia(string $ip): string
{
    return 'livewire-snapshot-malformado:'.RedDeOrigen::de($ip);
}

function natLlaveDeLivewire(string $ip): string
{
    return 'livewire-checksum-failures:'.$ip;
}

function natLimpiarContadores(): void
{
    foreach (natIps() as $ip) {
        RateLimiter::clear(natLlavePropia($ip));
        RateLimiter::clear(natLlaveDeLivewire($ip));
    }
}

beforeEach(function () {
    Checksum::enableRateLimitingForTesting();
    config()->set('seguridad.snapshot_malformado.maximo', 10);
    natLimpiarContadores();
});

afterEach(function () {
    Checksum::disableRateLimitingForTesting();
    natLimpiarContadores();
});

/** @param list<array<string, mixed>> $componentes */
function natEnviar(array $componentes, string $ip = '127.0.0.1'): TestResponse
{
    $uri = app(HandleRequests::class)->getUpdateUri();

    return test()
        ->withServerVariables(['REMOTE_ADDR' => $ip])
        ->withHeaders(['X-Livewire' => 'true'])
        ->postJson($uri, ['components' => $componentes]);
}

/** @return array<string, mixed> */
function natSnapshotValido(): array
{
    return Livewire::test(Ingresar::class)->snapshot;
}

/**
 * @param  array<string, mixed>  $snapshot
 * @param  list<array<string, mixed>>  $calls
 * @return array<string, mixed>
 */
function natComponente(array $snapshot, array $calls = []): array
{
    return ['snapshot' => json_encode($snapshot), 'updates' => [], 'calls' => $calls];
}

/**
 * @param  array<string, mixed>  $snapshot
 * @return array<string, mixed>
 */
function natConChecksumFalso(array $snapshot): array
{
    $snapshot['checksum'] = str_repeat('0', strlen((string) $snapshot['checksum']));

    return $snapshot;
}

/**
 * @param  array<string, mixed>  $snapshot
 * @return array<string, mixed>
 */
function natDiferido(array $snapshot): array
{
    return ['method' => '__lazyLoad', 'params' => [base64_encode((string) json_encode($snapshot))], 'metadata' => []];
}

it('los checksums inválidos de alguien en la NAT no bloquean la actualización válida de otra persona en la misma IP', function () {
    $valido = natSnapshotValido();
    $falso = natConChecksumFalso($valido);

    foreach (range(1, 12) as $i) {
        expect(natEnviar([natComponente($falso)])->getStatusCode())->toBe($i <= 10 ? 419 : 429);
    }

    natEnviar([natComponente($valido)])->assertOk();

    expect(RateLimiter::attempts(natLlaveDeLivewire('127.0.0.1')))->toBe(0)
        ->and(RateLimiter::attempts(natLlavePropia('127.0.0.1')))->toBe(12);
});

it('una actualización válida responde 200 y no toca ningún contador', function () {
    $valido = natSnapshotValido();

    foreach (range(1, 3) as $i) {
        natEnviar([natComponente($valido)])->assertOk();
    }

    expect(RateLimiter::attempts(natLlavePropia('127.0.0.1')))->toBe(0)
        ->and(RateLimiter::attempts(natLlaveDeLivewire('127.0.0.1')))->toBe(0);
});

it('un snapshot con los datos alterados y el checksum original se rechaza con 419 y se cobra una vez', function () {
    $alterado = natSnapshotValido();
    $alterado['data']['propiedadQueNoExiste'] = 'x';

    expect(natEnviar([natComponente($alterado)])->getStatusCode())->toBe(419)
        ->and(RateLimiter::attempts(natLlavePropia('127.0.0.1')))->toBe(1)
        ->and(RateLimiter::attempts(natLlaveDeLivewire('127.0.0.1')))->toBe(0);
});

it('cobra una sola vez una petición con varios componentes aunque más de uno traiga el checksum inválido', function () {
    $valido = natSnapshotValido();
    $falso = natConChecksumFalso($valido);

    expect(natEnviar([natComponente($valido), natComponente($falso), natComponente($falso)])->getStatusCode())->toBe(419)
        ->and(RateLimiter::attempts(natLlavePropia('127.0.0.1')))->toBe(1)
        ->and(RateLimiter::attempts(natLlaveDeLivewire('127.0.0.1')))->toBe(0);
});

it('cuenta los checksums inválidos por /64 en IPv6 y no por dirección literal', function () {
    config()->set('seguridad.snapshot_malformado.maximo', 2);
    $valido = natSnapshotValido();
    $falso = [natComponente(natConChecksumFalso($valido))];

    expect(natEnviar($falso, '2001:db8:1:2::1')->getStatusCode())->toBe(419)
        ->and(natEnviar($falso, '2001:db8:1:2::1')->getStatusCode())->toBe(419)
        ->and(natEnviar($falso, '2001:db8:1:2::ffff')->getStatusCode())->toBe(429)
        ->and(natEnviar($falso, '2001:db8:9:9::1')->getStatusCode())->toBe(419);

    natEnviar([natComponente($valido)], '2001:db8:1:2::ffff')->assertOk();

    foreach (natIps() as $ip) {
        expect(RateLimiter::attempts(natLlaveDeLivewire($ip)))->toBe(0);
    }
    expect(RateLimiter::attempts(natLlavePropia('2001:db8:1:2::1')))->toBe(3)
        ->and(RateLimiter::attempts(natLlavePropia('2001:db8:9:9::1')))->toBe(1);
});

it('un snapshot diferido bien formado con el checksum inválido se rechaza con 419 y lo cobra este middleware', function () {
    $valido = natSnapshotValido();
    $diferido = natDiferido(natConChecksumFalso($valido));

    expect(natEnviar([natComponente($valido, [$diferido])])->getStatusCode())->toBe(419)
        ->and(RateLimiter::attempts(natLlavePropia('127.0.0.1')))->toBe(1)
        ->and(RateLimiter::attempts(natLlaveDeLivewire('127.0.0.1')))->toBe(0);
});

it('agotar el cupo con diferidos de checksum inválido da 429 y la actualización válida sigue en 200', function () {
    config()->set('seguridad.snapshot_malformado.maximo', 2);
    $valido = natSnapshotValido();
    $conDiferidoFalso = [natComponente($valido, [natDiferido(natConChecksumFalso($valido))])];

    expect(natEnviar($conDiferidoFalso)->getStatusCode())->toBe(419)
        ->and(natEnviar($conDiferidoFalso)->getStatusCode())->toBe(419)
        ->and(natEnviar($conDiferidoFalso)->getStatusCode())->toBe(429);

    natEnviar([natComponente($valido)])->assertOk();

    expect(RateLimiter::attempts(natLlaveDeLivewire('127.0.0.1')))->toBe(0);
});

it('un diferido con el checksum correcto no se cobra en ningún contador', function () {
    $valido = natSnapshotValido();

    natEnviar([natComponente($valido, [natDiferido($valido)])]);

    expect(RateLimiter::attempts(natLlavePropia('127.0.0.1')))->toBe(0)
        ->and(RateLimiter::attempts(natLlaveDeLivewire('127.0.0.1')))->toBe(0);
});

it('cambiar memo.children no invalida el checksum, igual que en Livewire', function () {
    $snapshot = natSnapshotValido();
    $snapshot['memo']['children'] = ['clave-inventada' => ['div', 'id-inventado']];

    $estado = natEnviar([natComponente($snapshot)])->getStatusCode();

    expect($estado)->not->toBe(419)->not->toBe(429)
        ->and(RateLimiter::attempts(natLlavePropia('127.0.0.1')))->toBe(0)
        ->and(RateLimiter::attempts(natLlaveDeLivewire('127.0.0.1')))->toBe(0);
});

it('un snapshot legítimo con acentos, símbolos y comillas en sus datos pasa sin cobrarse', function () {
    $snapshot = Livewire::test(Ingresar::class)->set('data.email', 'ñandú/€ "x" <b>@ejemplo.cl')->snapshot;

    natEnviar([natComponente($snapshot)])->assertOk();

    expect(RateLimiter::attempts(natLlavePropia('127.0.0.1')))->toBe(0)
        ->and(RateLimiter::attempts(natLlaveDeLivewire('127.0.0.1')))->toBe(0);
});

it('lo malformado sigue respondiendo 404 y comparte el cupo con el checksum inválido', function () {
    config()->set('seguridad.snapshot_malformado.maximo', 2);
    $valido = natSnapshotValido();
    $malformado = [['snapshot' => json_encode(['checksum' => 'x']), 'updates' => [], 'calls' => []]];

    expect(natEnviar($malformado)->getStatusCode())->toBe(404)
        ->and(natEnviar([natComponente(natConChecksumFalso($valido))])->getStatusCode())->toBe(419)
        ->and(natEnviar($malformado)->getStatusCode())->toBe(429)
        ->and(natEnviar([natComponente(natConChecksumFalso($valido))])->getStatusCode())->toBe(429);

    natEnviar([natComponente($valido)])->assertOk();
});
```

**1b.** En `tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php`, reemplazar ENTERA la prueba
`it('deja a Livewire decidir un snapshot real con checksum inválido y lo cuenta en el limitador de Livewire', …)`
(líneas 78-96; ubicarla por su nombre) por esta, sin tocar nada más del archivo:

```php
it('rechaza con 419 un snapshot real con checksum inválido, lo cobra en su cupo y no llega al limitador de Livewire', function () {
    Checksum::enableRateLimitingForTesting();
    $llaveDeLivewire = 'livewire-checksum-failures:127.0.0.1';
    RateLimiter::clear($llaveDeLivewire);

    try {
        $snapshot = Livewire::test(Ingresar::class)->snapshot;
        $snapshot['checksum'] = str_repeat('0', strlen($snapshot['checksum']));

        $estado = enviarComponentesLivewire([componenteConSnapshot(json_encode($snapshot))])->getStatusCode();

        expect($estado)->toBe(419)
            ->and(RateLimiter::attempts($llaveDeLivewire))->toBe(0)
            ->and(RateLimiter::attempts(llaveDelLimiteMalformado('127.0.0.1')))->toBe(1);
    } finally {
        Checksum::disableRateLimitingForTesting();
        RateLimiter::clear($llaveDeLivewire);
        RateLimiter::clear(llaveDelLimiteMalformado('127.0.0.1'));
    }
});
```

Rojo esperado (antes de tocar `app/`): fallan al menos la primera prueba de 1a (la válida recibe 429 de Livewire: es
la reproducción del bloqueo de la NAT), las que exigen el contador de Livewire en 0, y la de 1b. Las pruebas «una
actualización válida…», «un diferido con el checksum correcto…» y «cambiar memo.children…» pueden pasar ya: son
candados de regresión, igual que «un snapshot legítimo con acentos…». Si alguna de ESAS CUATRO falla, en rojo o en
verde, NO cambiar la aserción ni los datos: escribir `bloqueo.md` con la salida literal. (La del diferido correcto
solo fija que no se cobra en ningún contador y no mira el código de respuesta: Livewire responde 419 por su cuenta,
sin cobrar, porque `Ingresar` no es un contenedor diferido. Plan v2: la v1 exigía «no 419» y esa aserción era un
error del arquitecto, comprobado en el rojo sobre `develop` sin cambios.)

Estado al retomar (plan v2): el constructor anterior se quedó sin saldo con las dos tareas escritas y SIN commits.
Conservar ese trabajo, revisarlo contra este plan, corregir la prueba del diferido correcto con el contenido de arriba
y repetir TODAS las verificaciones con el texto EXACTO de este plan (la corrida anterior usó otra ruta de candado:
no vale). El rojo de la Tarea 1 se registra de nuevo así: `git stash push -- app/Http/Middleware/SnapshotDeLivewireBienFormado.php`,
correr el comando `--rojo`, y `git stash pop` (comprobar con `git status` que el archivo volvió).

    bash $S/verificar.sh limitador-nat 1 --rojo '~/bin/carga-segura seg-nat -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-limitador-nat tests/Feature/Seguridad/ChecksumDeLivewirePorNatTest.php tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php'

### Cambio (solo `app/Http/Middleware/SnapshotDeLivewireBienFormado.php`)

- Después de la guardia de forma y antes de `$next`, comparar el checksum del snapshot exterior de cada componente
  y de cada diferido `__lazyLoad`, según la Decisión 1 (`Livewire\Mechanisms\HandleComponents\Checksum::generate` +
  `hash_equals`, sobre una copia sin la clave `checksum`). Nunca `Checksum::verify()`.
- Orden: si ALGO de la petición está malformado → `404`/`429` como hoy (lo malformado gana sobre el checksum). Si
  todo está bien formado y algún checksum no calza → un solo `RateLimiter::hit()` en la MISMA llave y ventana de hoy,
  y `abort($intentos > $maximo ? 429 : 419)`. Si todo calza → `$next($request)` sin consultar el contador.
- No comparar checksums de un snapshot que no pasó la forma mínima (`Checksum::generate` hace
  `unset($snapshot['memo']['children'])`: `memo` tiene que ser arreglo).
- Cortar en el primer checksum que no calce (no seguir calculando HMAC del resto) y no calcular ningún HMAC en una
  petición que ya se rechaza por malformada: primero la forma de TODO, después los checksums.
- El docblock también anota: el riesgo aceptado de la Decisión 7, y que una petición sin la cabecera `X-Livewire`
  con checksum inválido se rechaza y cobra acá, antes de `RequireLivewireHeaders`.
- Decodificar cada snapshot una sola vez (reorganizar las funciones privadas lo necesario para que la forma y el
  checksum usen el mismo arreglo). Sin estado en propiedades de instancia que sobreviva a la petición (Octane).
- Actualizar el docblock de la clase: qué hace ahora con el checksum, por qué (el limitador nativo cuenta por IP
  literal y revisa el cupo antes de validar; GHSA-phmw-mmrf-ghfv), que el cupo es compartido con lo malformado, y
  que una petición válida no toca contadores. No registrar ni loguear el snapshot ni el checksum.
- PHPStan nivel 8 sin `@phpstan-ignore` ni entradas nuevas en la línea base.

### Verificación (todas con salida 0)

    bash $S/verificar.sh limitador-nat 1 '~/bin/carga-segura seg-nat -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-limitador-nat tests/Feature/Seguridad/ChecksumDeLivewirePorNatTest.php tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php'

### Commit local

`git commit --only -- app/Http/Middleware/SnapshotDeLivewireBienFormado.php tests/Feature/Seguridad/ChecksumDeLivewirePorNatTest.php tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php`
(con `git add -N` para el archivo nuevo), mensaje:

    El checksum de Livewire se verifica antes que su limitador nativo

    El limitador de Livewire cuenta los checksums inválidos por IP literal
    y revisa el cupo antes de validar: diez fallos desde la NAT municipal
    dejaban a todo el municipio sin panel por diez minutos. El middleware
    de snapshots compara el checksum primero, cobra solo los fallos en su
    cupo por red y deja pasar siempre la petición válida.

## Tarea 2 — Documentación del cupo

- `config/seguridad.php`, comentario sobre `snapshot_malformado` (líneas 90-92): decir que el cupo cubre también los
  snapshots con checksum inválido (responden 419) y por qué existe (el limitador nativo de Livewire bloquea por IP
  literal). No cambiar claves ni valores ni nombres de variables de entorno.
- `docs/seguridad/limites-de-intentos.md`: agregar al final una sección corta «Actualizaciones de Livewire inválidas»
  con: qué se cuenta (malformado → 404, checksum inválido → 419, al pasar el cupo → 429), la llave por red
  (`RedDeOrigen`, /64 en IPv6), los valores por omisión (10 por 60 s, variables `SNAPSHOT_MALFORMADO_POR_MINUTO` y
  `SNAPSHOT_MALFORMADO_VENTANA_SEGUNDOS`), que una actualización válida nunca se frena, y que el limitador nativo de
  Livewire (10 fallos / 10 min por IP literal) sigue existiendo en `vendor/` pero ya no recibe estos fallos.
- `CHANGELOG.md`: una entrada en la sección sin publicar que ya exista arriba del archivo, con el mismo estilo de las
  vecinas (si no hay sección sin publicar, NO inventar una versión: escribir la entrada bajo un encabezado
  `## Sin publicar`).

### Verificación

    bash $S/verificar.sh limitador-nat 2 '~/bin/carga-segura seg-nat -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-limitador-nat tests/Feature/Seguridad'

### Commit local

`git commit --only -- config/seguridad.php docs/seguridad/limites-de-intentos.md CHANGELOG.md`, mensaje:

    Documenta el cupo de actualizaciones de Livewire inválidas

    El cupo de snapshots malformados cubre ahora también los checksums
    inválidos; queda escrito qué responde cada caso y por qué el limitador
    nativo de Livewire ya no recibe esos fallos.

## Verificación final (todas con salida 0)

    bash $S/verificar.sh limitador-nat final '~/bin/carga-segura seg-nat -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-limitador-nat tests/Feature/Seguridad tests/Feature/GateMfaLivewireTest.php tests/Feature/Sesion/PollDelPanelConLaSesionVencidaTest.php tests/Feature/MetodoFuerte tests/Unit/RedDeOrigenTest.php'
    bash $S/verificar.sh limitador-nat final '~/bin/carga-segura seg-nat -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-limitador-nat:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
    bash $S/verificar.sh limitador-nat final 'docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-limitador-nat:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app ./vendor/bin/pint --test app/Http/Middleware/SnapshotDeLivewireBienFormado.php tests/Feature/Seguridad/ChecksumDeLivewirePorNatTest.php tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php config/seguridad.php'
    bash $S/verificar.sh limitador-nat final 'red-team-fuzzer .'
    bash $S/verificar.sh limitador-nat final 'universal-pattern-detector --with-semgrep .'

Si una prueba EXISTENTE de esas rutas falla por el cambio (por ejemplo porque enviaba a propósito un checksum
inválido y esperaba que lo contara Livewire), no adaptarla: escribir `bloqueo.md` con la salida literal y terminar
sin el commit de la tarea afectada.

Sin atribución a IA en los commits.

## Fuera de alcance

- `vendor/` (no parchear Livewire ni Filament), `composer.json`, `composer.lock`.
- `app/Support/Seguridad/LimiteDeIntentos.php`, `RedDeOrigen.php`, `bootstrap/app.php` y cualquier otro middleware.
- Cambiar la primitiva del contador (`RateLimiter::hit`), sus valores por omisión o los nombres de configuración.
- Cualquier otra prueba, `phpunit.xml`, `.githooks`, workflows.
- Push, PR y cualquier consulta a la API de GitHub.

PLAN_LISTO
