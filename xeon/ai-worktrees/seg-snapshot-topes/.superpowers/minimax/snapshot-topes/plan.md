# Plan: el middleware de snapshots acota tamaño y conteos antes de decodificar y el 429 dice cuánto esperar (issue #402)

Rama `bugfix/snapshot-livewire-topes`, base `origin/develop` con el PR #401 ya fusionado (`1e6e0474`). Worktree:
`/home/cesar/ai-worktrees/seg-snapshot-topes`. **Zona sensible** (límites de intentos, integridad del estado de Livewire).

## Diagnóstico

- `app/Http/Middleware/SnapshotDeLivewireBienFormado.php` (tras #401): `handle()` llama a `snapshotsDeLaPeticion()`
  y `checksumsCalzan()` sobre TODO lo que venga en `components`: un `json_decode` y un `json_encode` + HMAC por cada
  snapshot exterior y por cada diferido `__lazyLoad`, sin tope propio. (El cuerpo JSON exterior ya lo decodificó
  Laravel en sus middleware globales, acotado por `post_max_size`; lo que este plan acota es el `json_decode` de cada
  snapshot interior y el HMAC.)
- Livewire aplica sus topes DESPUÉS de este middleware: `livewire.payload.max_size` (1 MB por omisión,
  `vendor/livewire/livewire/src/Mechanisms/HandleRequests/HandleRequests.php:163-171`), `max_components` (200,
  líneas 190-195) y `max_calls` (50, `HandleComponents.php:542-546`, después de verificar el checksum; el comentario
  del paquete dice «per request», pero el código lo aplica POR COMPONENTE en `callMethods`: acá también va por
  componente). El proyecto no publica `config/livewire.php`: valen los valores por omisión del paquete; un valor
  `null` significa «sin tope».
- Consecuencia: un snapshot VÁLIDO (se obtiene de `/login` sin sesión) repetido miles de veces en `components` o en
  `calls` con `__lazyLoad`, hasta `post_max_size`, hace trabajar al middleware en proporción al cuerpo, no se cobra
  en ningún cupo (todos los checksums calzan) y después Livewire lo rechaza con sus excepciones
  `PayloadTooLargeException` / `TooManyComponentsException` / `TooManyCallsException`, que son `\Exception` planas:
  responden 500 y ensucian el registro de errores.
- El 429 del cupo (`abort($intentos > $maximo ? 429 : …)`) no trae `Retry-After`: el cliente no sabe cuánto esperar.

## Decisiones

1. Antes de leer `components`: si `livewire.payload.max_size` no es `null` y `strlen($request->getContent())` lo
   supera → `abort(413)`. Sin decodificar nada, sin HMAC y SIN cobrar en el cupo.
2. Antes de decodificar ningún snapshot: si `components` es una lista con más elementos que
   `livewire.payload.max_components` (no `null`) → `abort(413)`, sin cobrar.
3. Antes de decodificar el exterior de CUALQUIER componente: una pasada por todos los componentes que solo cuenta;
   si un componente es arreglo y su `calls` es un arreglo con más elementos que `livewire.payload.max_calls`
   (no `null`) → `abort(413)`, sin cobrar. (Livewire aplica ese tope por componente.) Esa pasada no decodifica ni
   valida forma: un componente que no es arreglo, o un `calls` que no es arreglo, se deja para la validación de
   forma que viene después.
4. Por qué 413 y no cobrar: el cupo cuenta snapshots inválidos; una petición sobre los topes no llega a evaluarse.
   413 («contenido demasiado grande») reemplaza al 500 de Livewire para estos casos y no genera un error registrado.
   Los topes se leen de la MISMA configuración de Livewire: no hay valores propios que mantener en dos lados.
5. Orden completo: tamaño → `components` es lista (si no, 404 cobrado como hoy) → conteo de componentes → conteo de
   `calls` de CADA componente (Decisión 3, sin decodificar nada) → forma de exteriores y diferidos → checksums.
   Lo malformado sigue ganando sobre el checksum; un tope superado gana sobre todo lo demás
   que venga DESPUÉS en ese orden (un `components` que no es lista sigue siendo malformado: 404 cobrado).
6. `Retry-After` en TODO 429 de este middleware (malformado o checksum inválido): segundos enteros hasta que vence la
   ventana, `max(1, RateLimiter::availableIn($llave))`. El 404 y el 419 no llevan esa cabecera.
7. Un tope se aplica si su valor de configuración no es `null`, comparando contra `(int)` del valor (igual que
   Livewire, que solo mira `!== null`); `null` = sin tope.
8. Nada de esto cambia para una petición válida dentro de los topes: sigue sin tocar contadores.

## Entorno

- `vendor/`: `cmp composer.lock /home/cesar/ai-worktrees/seg-limitador-nat/composer.lock`; si son iguales,
  `cp -a --reflink=auto /home/cesar/ai-worktrees/seg-limitador-nat/vendor vendor`. Si difieren, instalar con
  `php ~/ai-worktrees/dev26/composer/composer.phar install --no-interaction --no-progress` dentro de
  `~/bin/carga-segura seg-topes -- …` con `COMPOSER_AUTH` en el entorno (token de `gh auth token --user muni-graneros`,
  sin imprimirlo ni escribirlo). `vendor/` no se commitea.
- Pest SOLO así, siempre el MISMO texto por verificación:
  `~/bin/carga-segura seg-topes -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-snapshot-topes <rutas>`
- La cola puede tardar: esperar, no cancelar. **Prohibido** definir o subir `CARGA_MAX_TRABAJOS` o
  `CARGA_MAX_HOLGADO`. Sin `pkill -f`. No tocar `phpunit.xml`, `.githooks` ni archivos de entorno reales.
- El aviso de phpdotenv «Failed to open stream» no es un fallo.
- Al terminar, retirar los dos contenedores `seg-mfa-db-<sufijo>` y `seg-mfa-redis-<sufijo>` de ESTE worktree
  (sufijo: `printf '%s' /home/cesar/ai-worktrees/seg-snapshot-topes | sha256sum | cut -c1-6`).
- NO TOCAR (carriles de otra sesión): `resources/js/consola/**`, `app/**/Telefonia/**`, `routes/telefonia.php`,
  `infra/asterisk/**`, `infra/transcripcion-1511/**`, `app/Support/Publico/**`, `e2e/**`, migraciones.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son tres comparaciones contra la configuración y una cabecera
  en una respuesta, dentro de un middleware que ya existe.

## Tarea 1 — Topes antes de decodificar y `Retry-After`

### Pruebas de aceptación (primero, en rojo)

Crear `tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php` con EXACTAMENTE este contenido:

```php
<?php

declare(strict_types=1);

use App\Filament\Pages\Auth\Ingresar;
use App\Support\Seguridad\RedDeOrigen;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\RateLimiter;
use Illuminate\Testing\TestResponse;
use Livewire\Livewire;
use Livewire\Mechanisms\HandleRequests\HandleRequests;

use function Livewire\on;

/*
 * `SnapshotDeLivewireBienFormado` corre antes que los topes de Livewire (tamaño del cuerpo,
 * componentes por petición, llamadas por componente). Sin tope propio, un snapshot válido
 * repetido miles de veces lo hacía decodificar y firmar todo sin cobrarse en ningún cupo.
 * Acá se fija que una petición sobre esos topes se rechaza con 413 antes de calcular una
 * sola firma y sin cobrar, y que el 429 del cupo dice cuánto esperar.
 */

uses(RefreshDatabase::class);

function topesLlave(): string
{
    return 'livewire-snapshot-malformado:'.RedDeOrigen::de('127.0.0.1');
}

beforeEach(function () {
    RateLimiter::clear(topesLlave());
    config()->set('seguridad.snapshot_malformado.maximo', 10);
    config()->set('seguridad.snapshot_malformado.ventana_segundos', 60);
});

afterEach(function () {
    RateLimiter::clear(topesLlave());
});

/** @param list<array<string, mixed>> $componentes */
function topesEnviar(array $componentes): TestResponse
{
    $uri = app(HandleRequests::class)->getUpdateUri();

    return test()->withHeaders(['X-Livewire' => 'true'])->postJson($uri, ['components' => $componentes]);
}

/** @return array<string, mixed> */
function topesSnapshotValido(): array
{
    return Livewire::test(Ingresar::class)->snapshot;
}

/**
 * @param  array<string, mixed>  $snapshot
 * @param  list<array<string, mixed>>  $calls
 * @return array<string, mixed>
 */
function topesComponente(array $snapshot, array $calls = []): array
{
    return ['snapshot' => json_encode($snapshot), 'updates' => [], 'calls' => $calls];
}

/**
 * @param  array<string, mixed>  $snapshot
 * @return array<string, mixed>
 */
function topesConChecksumFalso(array $snapshot): array
{
    $snapshot['checksum'] = str_repeat('0', strlen((string) $snapshot['checksum']));

    return $snapshot;
}

/**
 * @param  array<string, mixed>  $snapshot
 * @return array<string, mixed>
 */
function topesDiferido(array $snapshot): array
{
    return ['method' => '__lazyLoad', 'params' => [base64_encode((string) json_encode($snapshot))], 'metadata' => []];
}

/** Cuenta las firmas que se calculan mientras corre $envio (Livewire avisa cada una). */
function topesFirmasDurante(Closure $envio): int
{
    $firmas = 0;
    $contar = true;
    on('checksum.generate', function () use (&$firmas, &$contar): void {
        if ($contar) {
            $firmas++;
        }
    });

    $envio();
    $contar = false;

    return $firmas;
}

it('rechaza con 413, sin firmar nada y sin cobrar, un cuerpo mayor que el tope de Livewire', function () {
    $falso = topesConChecksumFalso(topesSnapshotValido());
    config()->set('livewire.payload.max_size', 200);

    $estado = null;
    $firmas = topesFirmasDurante(function () use ($falso, &$estado): void {
        $estado = topesEnviar([topesComponente($falso)])->getStatusCode();
    });

    expect($estado)->toBe(413)
        ->and($firmas)->toBe(0)
        ->and(RateLimiter::attempts(topesLlave()))->toBe(0);
});

it('rechaza con 413, sin firmar nada y sin cobrar, más componentes que el tope de Livewire', function () {
    $valido = topesSnapshotValido();
    config()->set('livewire.payload.max_components', 2);

    $estado = null;
    $firmas = topesFirmasDurante(function () use ($valido, &$estado): void {
        $estado = topesEnviar([topesComponente($valido), topesComponente($valido), topesComponente($valido)])->getStatusCode();
    });

    expect($estado)->toBe(413)
        ->and($firmas)->toBe(0)
        ->and(RateLimiter::attempts(topesLlave()))->toBe(0);
});

it('rechaza con 413, sin firmar nada y sin cobrar, más llamadas en un componente que el tope de Livewire', function () {
    $valido = topesSnapshotValido();
    $diferidoFalso = topesDiferido(topesConChecksumFalso($valido));
    config()->set('livewire.payload.max_calls', 2);

    $estado = null;
    $firmas = topesFirmasDurante(function () use ($valido, $diferidoFalso, &$estado): void {
        $estado = topesEnviar([topesComponente($valido, [$diferidoFalso, $diferidoFalso, $diferidoFalso])])->getStatusCode();
    });

    expect($estado)->toBe(413)
        ->and($firmas)->toBe(0)
        ->and(RateLimiter::attempts(topesLlave()))->toBe(0);
});

it('en el borde exacto de los topes la petición válida sigue pasando', function () {
    $valido = topesSnapshotValido();
    $cuerpo = json_encode(['components' => [topesComponente($valido), topesComponente($valido)]]);
    config()->set('livewire.payload.max_components', 2);
    config()->set('livewire.payload.max_size', strlen((string) $cuerpo));

    $estado = null;
    $firmas = topesFirmasDurante(function () use ($valido, &$estado): void {
        $estado = topesEnviar([topesComponente($valido), topesComponente($valido)])->getStatusCode();
    });

    // Las dos firmas del middleware prueban además que el contador de firmas cuenta de verdad.
    expect($estado)->not->toBe(413)->not->toBe(429)->not->toBe(500)
        ->and($firmas)->toBeGreaterThanOrEqual(2)
        ->and(RateLimiter::attempts(topesLlave()))->toBe(0);
});

it('con exactamente max_calls llamadas en un componente no responde 413 ni cobra', function () {
    $valido = topesSnapshotValido();
    config()->set('livewire.payload.max_calls', 2);

    $respuesta = topesEnviar([topesComponente($valido, [topesDiferido($valido), topesDiferido($valido)])]);

    expect($respuesta->getStatusCode())->not->toBe(413)->not->toBe(429)
        ->and(RateLimiter::attempts(topesLlave()))->toBe(0);
});

it('sin topes configurados en Livewire el middleware no impone los suyos', function () {
    $valido = topesSnapshotValido();
    config()->set('livewire.payload.max_size', null);
    config()->set('livewire.payload.max_components', null);
    config()->set('livewire.payload.max_calls', null);

    $respuesta = topesEnviar([topesComponente($valido), topesComponente($valido), topesComponente($valido)]);

    expect($respuesta->getStatusCode())->not->toBe(413)->not->toBe(429)->not->toBe(500)
        ->and(RateLimiter::attempts(topesLlave()))->toBe(0);
});

it('un components que no es lista sigue siendo malformado aunque haya topes', function () {
    config()->set('livewire.payload.max_components', 1);
    $uri = app(HandleRequests::class)->getUpdateUri();

    $respuesta = test()->withHeaders(['X-Livewire' => 'true'])->postJson($uri, ['components' => 'texto']);

    expect($respuesta->getStatusCode())->toBe(404)
        ->and(RateLimiter::attempts(topesLlave()))->toBe(1);
});

it('el 429 por checksum inválido dice cuánto esperar y el 419 no', function () {
    config()->set('seguridad.snapshot_malformado.maximo', 1);
    $falso = [topesComponente(topesConChecksumFalso(topesSnapshotValido()))];

    $primera = topesEnviar($falso);
    $segunda = topesEnviar($falso);

    expect($primera->getStatusCode())->toBe(419)
        ->and($primera->headers->has('Retry-After'))->toBeFalse()
        ->and($segunda->getStatusCode())->toBe(429)
        ->and($segunda->headers->get('Retry-After'))->toMatch('/^\d+$/')
        ->and((int) $segunda->headers->get('Retry-After'))->toBeGreaterThanOrEqual(1)->toBeLessThanOrEqual(60);
});

it('el 429 por snapshot malformado dice cuánto esperar y el 404 no', function () {
    config()->set('seguridad.snapshot_malformado.maximo', 1);
    config()->set('seguridad.snapshot_malformado.ventana_segundos', 30);
    $malformado = [['snapshot' => json_encode(['checksum' => 'x']), 'updates' => [], 'calls' => []]];

    $primera = topesEnviar($malformado);
    $segunda = topesEnviar($malformado);

    expect($primera->getStatusCode())->toBe(404)
        ->and($primera->headers->has('Retry-After'))->toBeFalse()
        ->and($segunda->getStatusCode())->toBe(429)
        ->and((int) $segunda->headers->get('Retry-After'))->toBeGreaterThanOrEqual(1)->toBeLessThanOrEqual(30);
});
```

Rojo esperado (antes de tocar `app/`): fallan las tres pruebas de 413 (hoy responden 419 cobrado o el 500 de
Livewire) y las dos de `Retry-After`. «en el borde exacto…», «con exactamente max_calls…», «sin topes
configurados…» y «un components que no es lista…» pueden pasar ya: son candados de regresión (esas pruebas no
exigen 200 porque lo que Livewire haga con componentes repetidos o con `__lazyLoad` no es asunto de este
middleware). Si alguna de ESAS CUATRO falla, en rojo o en verde, NO cambiar la aserción ni los datos: escribir
`.superpowers/minimax/snapshot-topes/bloqueo.md` con la salida literal.

    bash $S/verificar.sh snapshot-topes 1 --rojo '~/bin/carga-segura seg-topes -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-snapshot-topes tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php'

### Cambio (solo `app/Http/Middleware/SnapshotDeLivewireBienFormado.php`)

- Implementar las Decisiones 1 a 7 en el orden de la Decisión 5. Los topes se leen con `config('livewire.payload.…')`
  en cada petición, con la regla de la Decisión 7 (`null` = sin tope; si no, `(int)` del valor).
- El tope de tamaño se comprueba antes de tocar `$request->input(...)`.
- El 413 se responde con `abort(413)`: sin cobrar, sin registrar el contenido.
- El 429 lleva `Retry-After` (`abort(429, '', ['Retry-After' => $segundos])` o equivalente), con
  `max(1, RateLimiter::availableIn($llave))`. El 404 y el 419 quedan como están.
- Sin estado en propiedades de instancia (Octane). PHPStan nivel 8 sin `@phpstan-ignore` ni línea base nueva.
- Actualizar el docblock de la clase: los tres topes, de dónde salen, por qué 413 sin cobro, y el `Retry-After`.
  Decir «antes de decodificar los snapshots y de calcular HMAC» (el cuerpo exterior ya lo decodificó Laravel).

### Verificación (salida 0)

    bash $S/verificar.sh snapshot-topes 1 '~/bin/carga-segura seg-topes -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-snapshot-topes tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php tests/Feature/Seguridad/ChecksumDeLivewirePorNatTest.php tests/Feature/Seguridad/SnapshotDeLivewireMalformadoTest.php'

### Commit local

`git commit --only -- app/Http/Middleware/SnapshotDeLivewireBienFormado.php tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php`
(con `git add -N` para el archivo nuevo), mensaje:

    El middleware de snapshots acota la petición antes de decodificarla

    Corría antes que los topes de tamaño y conteo de Livewire: un snapshot
    válido repetido miles de veces lo hacía decodificar y firmar todo sin
    cobrarse en ningún cupo. Ahora rechaza con 413 lo que supera esos
    topes antes de calcular una firma, y el 429 del cupo dice cuánto
    esperar.

## Tarea 2 — Documentación

- `docs/seguridad/limites-de-intentos.md`, sección «Actualizaciones de Livewire inválidas»: agregar los tres topes
  (se leen de la configuración de Livewire: 1 MB, 200 componentes, 50 llamadas por componente), que responden 413
  sin cobrar, y que el 429 trae `Retry-After`.
- `CHANGELOG.md`: una entrada bajo la sección `### Seguridad` sin publicar de arriba, con el estilo de las vecinas,
  terminada en «**Al desplegar:** nada.».

### Verificación

    bash $S/verificar.sh snapshot-topes 2 '~/bin/carga-segura seg-topes -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-snapshot-topes tests/Feature/Seguridad'
    bash $S/verificar.sh snapshot-topes 2 'grep -q "413" docs/seguridad/limites-de-intentos.md && grep -q "Retry-After" docs/seguridad/limites-de-intentos.md && grep -q "Retry-After" CHANGELOG.md'

### Commit local

`git commit --only -- docs/seguridad/limites-de-intentos.md CHANGELOG.md`, mensaje:

    Documenta los topes del middleware de snapshots y el Retry-After

    Queda escrito qué responde una actualización de Livewire sobre los
    topes de tamaño y conteo, y que el 429 del cupo dice cuánto esperar.

## Verificación final (todas con salida 0)

    bash $S/verificar.sh snapshot-topes final '~/bin/carga-segura seg-topes -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-snapshot-topes tests/Feature/Seguridad tests/Feature/GateMfaLivewireTest.php tests/Feature/Sesion/PollDelPanelConLaSesionVencidaTest.php tests/Feature/MetodoFuerte'
    bash $S/verificar.sh snapshot-topes final '~/bin/carga-segura seg-topes -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-snapshot-topes:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
    bash $S/verificar.sh snapshot-topes final 'docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-snapshot-topes:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app ./vendor/bin/pint --test app/Http/Middleware/SnapshotDeLivewireBienFormado.php tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php'
    bash $S/verificar.sh snapshot-topes final 'red-team-fuzzer .'
    bash $S/verificar.sh snapshot-topes final 'universal-pattern-detector --with-semgrep .'

Si una prueba EXISTENTE falla por el cambio, no adaptarla: `bloqueo.md` con la salida literal y terminar sin el
commit de la tarea afectada. Sin atribución a IA en los commits.

## Fuera de alcance

- `vendor/`, `composer.json`, `composer.lock`, publicar `config/livewire.php`, `config/seguridad.php`.
- `RedDeOrigen`, `LimiteDeIntentos`, `bootstrap/app.php`, cualquier otro middleware y cualquier otra prueba.
- Cambiar el cupo, sus valores, su llave o la primitiva del contador. Cobrar las peticiones sobre los topes.
- El tercer punto del issue #402 (cupo mantenido lleno por un tercero): es una decisión, no entra acá.
- Las rutas de «NO TOCAR» de la sección Entorno. Push, PR y cualquier consulta a la API de GitHub.

PLAN_LISTO
