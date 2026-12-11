# Plan — Bolsillo: token CNE fuera de las trazas de Sentry (`bolsillo-cne-trazas`)

> 6-dic-2026. Arquitecto: Claude Opus. Constructor: sonnet. Revisor: Copilot cuenta 2. Rama `feature/cne-busqueda`
> (PR #7), sobre `bolsillo-cne-busqueda` ya aprobado.

## Diagnóstico

- `app/Combustible/CneClient.php:41` manda el token en la query (`->get($this->url, ['token' => $this->token])`),
  porque así lo exige la API v3 de la CNE.
- `config/sentry.php` solo registra `before_breadcrumb` (`SentrySinTokenCne::miga`), que limpia las migas.
- Las trazas de las peticiones HTTP salientes (spans `http.client` de sentry-laravel) guardan la URL y `http.query`
  en `data` y en `description`. Hoy no se envían porque el scaffold no fija `traces_sample_rate`, pero el día que se
  active el tracing el token viajaría a Sentry. Lo marcó la revisión de seguridad automática del push del 6-dic.
- API del SDK, verificada en `vendor/sentry/sentry/src`: `Event::getSpans()`, `Event::setSpans()` (`Event.php:953,963`)
  y `Span::getData()`, `Span::setData()` (esta última **fusiona**, `Tracing/Span.php:417`), `Span::getDescription()` y
  `Span::setDescription()`. La opción es `before_send_transaction` (`Options.php:613`).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? No: se agrega un método estático más a la clase de saneamiento que ya existe.

## Reglas del carril

- Las mismas de `bolsillo-cne-busqueda`: TDD, Pint antes de cada commit, `git commit --only`, sin atribución a IA,
  sin Docker y sin push. El test literal se copia tal cual; solo se aceptan los cambios de formato que haga Pint.
- No toques `CneClient` ni el resto de `config/sentry.php`.

`S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`

## Tarea 1 — `SentrySinTokenCne::transaccion`

- En `app/Combustible/SentrySinTokenCne.php`, agregar
  `public static function transaccion(\Sentry\Event $evento, ?\Sentry\EventHint $pista = null): ?\Sentry\Event`.
  Para cada span de `getSpans()`:
  - `description`: aplicarle la regex `/token=[^&#\s"]*/i` → `token=[redactado]`;
  - `data`: aplicar la misma regex a todo valor string, y si existe la clave `http.query`, reemplazar su valor por
    `[redactado]` (como `setData` fusiona, se sobrescribe; no se puede quitar).

  Devuelve el mismo evento.
- En `config/sentry.php`, agregar
  `'before_send_transaction' => [App\Combustible\SentrySinTokenCne::class, 'transaccion'],`
  junto a `before_breadcrumb`, y actualizar el docblock.
- Test literal `tests/Feature/Combustible/SentryTrazasSinTokenTest.php`:

```php
<?php

declare(strict_types=1);

use App\Combustible\SentrySinTokenCne;
use Sentry\Event;
use Sentry\Tracing\Span;

const CNE_TRAZA_TOKEN = 'tkn-traza-no-real-456';

it('quita el token de la descripción y los datos de los spans', function () {
    $span = new Span();
    $span->setDescription('GET https://cne.example.test/api?token='.CNE_TRAZA_TOKEN.'&x=1');
    $span->setData([
        'http.query' => 'token='.CNE_TRAZA_TOKEN,
        'url' => 'https://cne.example.test/api?token='.CNE_TRAZA_TOKEN,
        'http.request.method' => 'GET',
    ]);
    $evento = Event::createTransaction();
    $evento->setSpans([$span]);

    $limpio = SentrySinTokenCne::transaccion($evento);

    $s = $limpio?->getSpans()[0];
    expect($limpio)->not->toBeNull()
        ->and(json_encode([$s?->getDescription(), $s?->getData()]))->not->toContain(CNE_TRAZA_TOKEN)->not->toContain('traza-no-real')
        ->and($s?->getDescription())->toContain('token=[redactado]')->toContain('&x=1')
        ->and($s?->getData()['http.query'])->toBe('[redactado]')
        ->and($s?->getData()['http.request.method'])->toBe('GET');
});

it('registra el callback de transacciones en la config de Sentry', function () {
    expect(config('sentry.before_send_transaction'))->toBe([SentrySinTokenCne::class, 'transaccion'])
        ->and(config('sentry.before_breadcrumb'))->toBe([SentrySinTokenCne::class, 'miga']);
});
```

Verificación:

```bash
bash $S/verificar.sh bolsillo-cne-trazas 1 --rojo './vendor/bin/pest tests/Feature/Combustible/SentryTrazasSinTokenTest.php'
bash $S/verificar.sh bolsillo-cne-trazas 1 './vendor/bin/pest tests/Feature/Combustible'
bash $S/verificar.sh bolsillo-cne-trazas 1 './vendor/bin/phpstan analyse --no-progress -c phpstan.neon app/Combustible'
```

## Tarea 2 — Cierre local

```bash
bash $S/verificar.sh bolsillo-cne-trazas final './vendor/bin/pest tests/Unit tests/Feature/Combustible tests/Feature/EnvExampleCompletoTest.php'
bash $S/verificar.sh bolsillo-cne-trazas final './vendor/bin/pint --test app/Combustible tests/Feature/Combustible config/sentry.php'
bash $S/verificar.sh bolsillo-cne-trazas final 'bash -c "test -z \"$(git status --porcelain --untracked-files=all -- app config tests)\""'
```

## Fuera de alcance

Cambiar el token a una cabecera (la API v3 lo pide en la query; se revisa con el token real), activar el tracing,
push o PR.

## Crítica del plan

Se sella con `ARQ_CRITICA_PLAN=0`: es un parche de una tarea que cierra el residual ya registrado en la crítica de
`bolsillo-cne-busqueda`, con la API del SDK verificada en `vendor`. La revisión la hace Copilot cuenta 2 sobre el
diff.

## Datos de cliente: no

PLAN_LISTO
