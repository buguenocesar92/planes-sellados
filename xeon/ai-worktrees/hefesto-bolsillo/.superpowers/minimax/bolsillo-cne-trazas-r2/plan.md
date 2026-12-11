# Plan: token de la CNE fuera de los valores anidados de Sentry (r2 de `bolsillo-cne-trazas`)

Base: `92a79e3` en `feature/cne-busqueda`.

## Diagnóstico

Copilot (cuenta 2) revisó `bolsillo-cne-trazas` y pidió cambios con un hallazgo válido:

- `app/Combustible/SentrySinTokenCne.php:56-62` (`transaccion`) solo redacta los valores `string` del primer nivel
  de `$span->getData()`. Si un valor es un array (por ejemplo `['url' => '...?token=…']`), no se toca, y como
  `Span::setData` **mezcla** con los datos existentes, el array original queda tal cual con el token.
- `app/Combustible/SentrySinTokenCne.php:37-41` (`miga`) tiene el mismo hueco con la metadata de las migas.

El resto del hallazgo ya está bien: el test es el literal salvo `new Span;` (Pint) y el `@phpstan-ignore` se acepta.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: es un helper privado recursivo dentro de la misma clase de saneamiento.

## Reglas del carril

- Las mismas de `bolsillo-cne-trazas`: TDD, Pint antes de cada commit, `git commit --only`, sin atribución a IA,
  sin Docker y sin push. El test literal se copia tal cual; solo se aceptan los cambios de formato que haga Pint.
- No toques `CneClient`, `config/sentry.php` ni los tests existentes.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Tarea 1 — Redacción recursiva

Agregar en `SentrySinTokenCne` un helper privado `redactarValor(mixed $valor): mixed` que:

- con un `string`, devuelve `redactar($valor)`;
- con un `array`, devuelve el array con la misma forma y las mismas claves, aplicando `redactarValor` a cada
  elemento; un elemento cuya clave sea `http.query`, a cualquier profundidad, queda como `'[redactado]'`;
- con cualquier otro valor (int, float, bool, null, objeto), lo devuelve sin cambios.

Usarlo en:

- `transaccion`: `$datos[$clave] = self::redactarValor($valor)` para toda clave distinta de `http.query`, no solo
  para los strings. Así `setData` reemplaza también los arrays.
- `miga`: `withMetadata($clave, self::redactarValor($valor))` para todo valor de la metadata, no solo los strings.

Test literal nuevo, `tests/Feature/Combustible/SentryAnidadoSinTokenTest.php`:

```php
<?php

declare(strict_types=1);

use App\Combustible\SentrySinTokenCne;
use Sentry\Breadcrumb;
use Sentry\Event;
use Sentry\Tracing\Span;

const CNE_ANIDADO_TOKEN = 'tkn-anidado-no-real-789';

it('quita el token de los valores anidados en los datos de un span', function () {
    $span = new Span();
    $span->setData([
        'extra' => [
            'url' => 'https://cne.example.test/api?token='.CNE_ANIDADO_TOKEN.'&x=1',
            'nivel' => ['http.query' => 'token='.CNE_ANIDADO_TOKEN, 'otra' => 'a?token='.CNE_ANIDADO_TOKEN],
            'intentos' => 2,
        ],
        'http.response.status_code' => 200,
    ]);
    $evento = Event::createTransaction();
    $evento->setSpans([$span]);

    $s = SentrySinTokenCne::transaccion($evento)?->getSpans()[0];
    $datos = $s?->getData() ?? [];

    expect(json_encode($datos))->not->toContain(CNE_ANIDADO_TOKEN)->not->toContain('anidado-no-real')
        ->and($datos['extra']['url'])->toBe('https://cne.example.test/api?token=[redactado]&x=1')
        ->and($datos['extra']['nivel']['http.query'])->toBe('[redactado]')
        ->and($datos['extra']['nivel']['otra'])->toBe('a?token=[redactado]')
        ->and($datos['extra']['intentos'])->toBe(2)
        ->and($datos['http.response.status_code'])->toBe(200);
});

it('quita el token de la metadata anidada de una miga', function () {
    $miga = new Breadcrumb(Breadcrumb::LEVEL_INFO, Breadcrumb::TYPE_HTTP, 'http', null, [
        'peticion' => ['url' => 'https://cne.example.test/api?token='.CNE_ANIDADO_TOKEN, 'intentos' => 1],
    ]);

    $limpia = SentrySinTokenCne::miga($miga);

    expect(json_encode($limpia->getMetadata()))->not->toContain(CNE_ANIDADO_TOKEN)
        ->and($limpia->getMetadata()['peticion']['url'])->toBe('https://cne.example.test/api?token=[redactado]')
        ->and($limpia->getMetadata()['peticion']['intentos'])->toBe(1);
});
```

Verificación:

```bash
bash $S/verificar.sh bolsillo-cne-trazas-r2 1 --rojo './vendor/bin/pest tests/Feature/Combustible/SentryAnidadoSinTokenTest.php'
bash $S/verificar.sh bolsillo-cne-trazas-r2 1 './vendor/bin/pest tests/Feature/Combustible'
bash $S/verificar.sh bolsillo-cne-trazas-r2 1 './vendor/bin/phpstan analyse --no-progress -c phpstan.neon app/Combustible'
```

## Tarea 2 — Cierre local

```bash
bash $S/verificar.sh bolsillo-cne-trazas-r2 final './vendor/bin/pest tests/Unit tests/Feature/Combustible tests/Feature/EnvExampleCompletoTest.php'
bash $S/verificar.sh bolsillo-cne-trazas-r2 final './vendor/bin/pint --test app/Combustible tests/Feature/Combustible config/sentry.php'
bash $S/verificar.sh bolsillo-cne-trazas-r2 final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- app config tests)\""'
```

## Fuera de alcance

Redactar otros campos del evento (contexts, tags, request): las peticiones entrantes no llevan el token de la CNE.
Push o PR.

## Crítica del plan

Se sella con `ARQ_CRITICA_PLAN=0`: es la corrección de un hallazgo puntual de la revisión de Copilot cuenta 2, con un
test literal que lo reproduce. Revisa otra vez Copilot cuenta 2 sobre el diff.

## Datos de cliente: no

PLAN_LISTO
