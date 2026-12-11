# Plan: lo que Livewire rechaza por forma también se cobra, y los bordes de los topes exigen 200 (ronda de la segunda casa sobre #406)

Rama `bugfix/snapshot-livewire-topes` (PR #406), base de este plan `043979b8`. Worktree:
`/home/cesar/ai-worktrees/seg-snapshot-topes`. **Zona sensible**. Continúa el plan `snapshot-topes` (ya construido y
aprobado); este plan recoge los dos hallazgos de la revisión de la segunda casa sobre el diff completo.

## Diagnóstico

- `app/Http/Middleware/SnapshotDeLivewireBienFormado.php`, `snapshotsDeLaPeticion()`: una lista `components` VACÍA
  devuelve `[]`, `checksumsCalzan([])` da `true` y la petición pasa a Livewire sin cobrarse. Livewire la rechaza con
  404 (`vendor/livewire/livewire/src/Mechanisms/HandleRequests/HandleRequests.php:176-178`,
  `! is_array($requestPayload) || empty($requestPayload)`).
- Mismo archivo: un componente sin `calls` se trata como `calls = []` (`array_key_exists('calls', …) ? … : []`) y
  `updates` no se mira nunca. Con un snapshot válido se calcula su HMAC, pasa, y Livewire lo rechaza con 404
  (`HandleRequests.php:180-187`: exige `snapshot` string, `updates` arreglo y `calls` arreglo). Tampoco se cobra.
- Consecuencia: hay peticiones que Livewire rechaza por forma y que el cupo de lo malformado no cuenta. El costo
  por petición es bajo (cero o un HMAC), pero el cupo existe justamente para lo malformado y estas formas se le escapan.
- `tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php`: «en el borde exacto…», «con exactamente max_calls…» y
  «sin topes configurados…» solo excluyen códigos (413/429/500); pasarían también con 404 o 419, así que no prueban
  que la petición legítima atraviese. Usan el MISMO snapshot repetido y `__lazyLoad` sobre un componente que no es
  diferido, por eso no podían exigir 200.

## Decisiones

1. El middleware exige la MISMA forma por componente que Livewire, antes de decodificar nada de ese componente y de
   calcular cualquier HMAC: `components` lista NO vacía; cada componente arreglo con `snapshot` string, `updates`
   arreglo y `calls` arreglo. Lo que no cumple es malformado: 404 cobrado en el cupo existente (429 con `Retry-After`
   al pasarlo), igual que el resto de lo malformado.
2. No cambia el orden del plan anterior: tamaño → `components` es lista → conteo de componentes → conteo de `calls` →
   forma (ahora con estas exigencias) → checksums. Una lista vacía no supera ningún tope: cae en forma.
3. Ninguna petición legítima cambia: Livewire ya respondía 404 a todas estas formas.
4. Las tres pruebas de borde pasan a exigir 200, con componentes DISTINTOS (un `Livewire::test()` por componente) y,
   para `max_calls`, con llamadas `$refresh` en vez de diferidos.

## Entorno

- `vendor/` ya está. Pest SOLO así, siempre el MISMO texto por verificación:
  `~/bin/carga-segura seg-topes -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-snapshot-topes <rutas>`
- La cola puede tardar: esperar, no cancelar. **Prohibido** definir o subir `CARGA_MAX_TRABAJOS` o
  `CARGA_MAX_HOLGADO`. Sin `pkill -f`. No tocar `phpunit.xml`, `.githooks` ni archivos de entorno reales.
- El aviso de phpdotenv «Failed to open stream» no es un fallo.
- Al terminar, retirar los dos contenedores `seg-mfa-db-<sufijo>` y `seg-mfa-redis-<sufijo>` de ESTE worktree
  (sufijo: `printf '%s' /home/cesar/ai-worktrees/seg-snapshot-topes | sha256sum | cut -c1-6`).
- NO TOCAR (carriles de otra sesión): `resources/js/consola/**`, `app/**/Telefonia/**`, `routes/telefonia.php`,
  `infra/asterisk/**`, `infra/transcripcion-1511/**`, `app/Support/Publico/**`, `e2e/**`, migraciones.
- No tocar `.superpowers/minimax/snapshot-topes/` (el plan anterior y su registro).

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son tres condiciones más en una validación de forma que ya existe.

## Tarea 1 — Forma igual a la de Livewire y bordes que exigen 200

### Pruebas de aceptación (primero, en rojo)

En `tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php`:

**(a)** REEMPLAZAR las tres pruebas «en el borde exacto de los topes la petición válida sigue pasando», «con
exactamente max_calls llamadas en un componente no responde 413 ni cobra» y «sin topes configurados en Livewire el
middleware no impone los suyos» por EXACTAMENTE estas tres (mismo lugar del archivo):

```php
it('en el borde exacto de los topes la petición válida sigue pasando', function () {
    $componentes = [topesComponente(topesSnapshotValido()), topesComponente(topesSnapshotValido())];
    config()->set('livewire.payload.max_components', 2);
    config()->set('livewire.payload.max_size', strlen((string) json_encode(['components' => $componentes])));

    $estado = null;
    $firmas = topesFirmasDurante(function () use ($componentes, &$estado): void {
        $estado = topesEnviar($componentes)->getStatusCode();
    });

    // Las dos firmas del middleware prueban además que el contador de firmas cuenta de verdad.
    expect($estado)->toBe(200)
        ->and($firmas)->toBeGreaterThanOrEqual(2)
        ->and(RateLimiter::attempts(topesLlave()))->toBe(0);
});

it('con exactamente max_calls llamadas en un componente la petición válida sigue pasando', function () {
    $refrescar = ['method' => '$refresh', 'params' => [], 'metadata' => []];
    config()->set('livewire.payload.max_calls', 2);

    $respuesta = topesEnviar([topesComponente(topesSnapshotValido(), [$refrescar, $refrescar])]);

    expect($respuesta->getStatusCode())->toBe(200)
        ->and(RateLimiter::attempts(topesLlave()))->toBe(0);
});

it('sin topes configurados en Livewire el middleware no impone los suyos', function () {
    config()->set('livewire.payload.max_size', null);
    config()->set('livewire.payload.max_components', null);
    config()->set('livewire.payload.max_calls', null);

    $respuesta = topesEnviar([
        topesComponente(topesSnapshotValido()),
        topesComponente(topesSnapshotValido()),
        topesComponente(topesSnapshotValido()),
    ]);

    expect($respuesta->getStatusCode())->toBe(200)
        ->and(RateLimiter::attempts(topesLlave()))->toBe(0);
});
```

**(b)** AGREGAR al final del archivo EXACTAMENTE estas pruebas:

```php
it('una lista de componentes vacía es malformada: 404 cobrado', function () {
    $respuesta = topesEnviar([]);

    expect($respuesta->getStatusCode())->toBe(404)
        ->and(RateLimiter::attempts(topesLlave()))->toBe(1);
});

it('un componente sin calls es malformado: 404 cobrado y sin firmar nada', function () {
    $componente = topesComponente(topesSnapshotValido());
    unset($componente['calls']);

    $estado = null;
    $firmas = topesFirmasDurante(function () use ($componente, &$estado): void {
        $estado = topesEnviar([$componente])->getStatusCode();
    });

    expect($estado)->toBe(404)
        ->and($firmas)->toBe(0)
        ->and(RateLimiter::attempts(topesLlave()))->toBe(1);
});

it('un componente sin updates, o con updates que no es arreglo, es malformado: 404 cobrado y sin firmar nada', function (mixed $updates) {
    $componente = topesComponente(topesSnapshotValido());

    if ($updates === null) {
        unset($componente['updates']);
    } else {
        $componente['updates'] = $updates;
    }

    $estado = null;
    $firmas = topesFirmasDurante(function () use ($componente, &$estado): void {
        $estado = topesEnviar([$componente])->getStatusCode();
    });

    expect($estado)->toBe(404)
        ->and($firmas)->toBe(0)
        ->and(RateLimiter::attempts(topesLlave()))->toBe(1);
})->with([
    'sin la clave' => [null],
    'texto' => ['texto'],
]);
```

Rojo esperado (antes de tocar `app/`): fallan las cuatro de (b) (hoy la lista vacía y los componentes sin `calls` o
sin `updates` responden 404 de Livewire SIN cobrar: `attempts` 0, y con firmas). Las tres de (a) deben PASAR ya (el
middleware no cambia para ellas). Si alguna de (a) no da 200, en rojo o en verde, NO cambiar la aserción ni los
datos: escribir `.superpowers/minimax/snapshot-topes-forma/bloqueo.md` con el código de estado real y la salida
literal, y terminar sin commit.

    bash $S/verificar.sh snapshot-topes-forma 1 --rojo '~/bin/carga-segura seg-topes -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-snapshot-topes tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php'

### Cambio (solo `app/Http/Middleware/SnapshotDeLivewireBienFormado.php`)

- Implementar la Decisión 1 dentro de la validación de forma existente (`snapshotsDeLaPeticion()`): lista vacía →
  `null`; componente sin `updates` arreglo o sin `calls` arreglo → `null`, comprobado ANTES de decodificar el
  `snapshot` de ese componente. Quitar el valor por omisión `[]` para `calls`.
- `rechazarSiSuperaLosTopesDeConteo()` no cambia.
- Actualizar el docblock de la clase con una frase: la forma por componente es la misma que exige Livewire
  (`snapshot`, `updates`, `calls`) y una lista vacía es malformada.
- Sin estado en propiedades de instancia. PHPStan nivel 8 sin `@phpstan-ignore` ni línea base nueva.

### Documentación (misma tarea)

- `docs/seguridad/limites-de-intentos.md`, sección «Actualizaciones de Livewire inválidas»: una frase que diga que
  una lista de componentes vacía, o un componente sin `updates` o sin `calls`, cuenta como malformado.
- `CHANGELOG.md`: ampliar la entrada que agregó el plan anterior (la de los topes y el `Retry-After`) con esa misma
  frase; no crear una entrada nueva.

### Verificación (todas con salida 0)

    bash $S/verificar.sh snapshot-topes-forma 1 '~/bin/carga-segura seg-topes -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-snapshot-topes tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php'
    bash $S/verificar.sh snapshot-topes-forma final '~/bin/carga-segura seg-topes -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-snapshot-topes tests/Feature/Seguridad tests/Feature/GateMfaLivewireTest.php tests/Feature/Sesion/PollDelPanelConLaSesionVencidaTest.php tests/Feature/MetodoFuerte tests/Feature/PantallasAutenticadasSinCacheTest.php'
    bash $S/verificar.sh snapshot-topes-forma final '~/bin/carga-segura seg-topes -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-snapshot-topes:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress'
    bash $S/verificar.sh snapshot-topes-forma final 'docker run --rm -u "$(id -u):$(id -g)" -v /home/cesar/ai-worktrees/seg-snapshot-topes:/app -w /app -e HOME=/tmp --entrypoint php seguridad-graneros-app ./vendor/bin/pint --test app/Http/Middleware/SnapshotDeLivewireBienFormado.php tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php'
    bash $S/verificar.sh snapshot-topes-forma final 'red-team-fuzzer .'
    bash $S/verificar.sh snapshot-topes-forma final 'universal-pattern-detector --with-semgrep .'

Si una prueba EXISTENTE de otro archivo falla por el cambio (por ejemplo, porque enviaba un componente sin `updates`
o sin `calls`), no adaptarla: `bloqueo.md` con la salida literal y terminar sin commit.

### Commit local

`git commit --only -- app/Http/Middleware/SnapshotDeLivewireBienFormado.php tests/Feature/Seguridad/SnapshotDeLivewireTopesTest.php docs/seguridad/limites-de-intentos.md CHANGELOG.md`,
mensaje (sin atribución a IA):

    Lo que Livewire rechaza por forma también cuenta como malformado

    Una lista de componentes vacía, o un componente sin updates o sin
    calls, pasaba el middleware y Livewire la rechazaba con 404 sin que
    se cobrara en el cupo. Ahora el middleware exige la misma forma que
    Livewire antes de firmar nada. Las pruebas de borde de los topes
    pasan a exigir 200.

## Fuera de alcance

- `vendor/`, `composer.json`, `composer.lock`, `config/**`, `bootstrap/app.php`, cualquier otro middleware y
  cualquier otra prueba.
- Los topes, el 413, el `Retry-After`, el cupo, su llave y sus valores: quedan como los dejó el plan anterior.
- Validar el contenido de `updates` o de las llamadas que no son `__lazyLoad`: eso lo decide Livewire.
- Las rutas de «NO TOCAR» de la sección Entorno. Push, PR y cualquier consulta a la API de GitHub.

PLAN_LISTO
