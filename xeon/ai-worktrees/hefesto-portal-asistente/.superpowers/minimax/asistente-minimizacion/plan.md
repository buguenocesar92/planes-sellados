# Plan: el asistente rechaza RUT, correos y teléfonos antes de cualquier llamado externo (AN-01)

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-asistente` · rama
`feature/asistente-minimizacion`, creada desde `origin/develop` (7d02937). Viene del hallazgo ALTO AN-01 de la
auditoría de dev-e7 (1-dic): el detector del anonimizador no ve todos los nombres y direcciones (recall de persona
0,65), así que una parte llega en claro a Anthropic. El arreglo del detector lo lleva otra sesión. Este plan
minimiza lo que entra.

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA**. Usar
  `git commit --only -- <rutas>`. Nada de push, PR ni merge.
- No leer `.env`. No tocar nada fuera de este worktree: ni la skill del arquitecto, ni sus scripts, ni
  `~/.local/state/`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`** ni ninguna otra
  variable de carga-segura: si la cola no avanza, espera.
- No uses `make test` ni `tools/dev/test-aislado.sh`. Los tests corren con
  `~/.local/state/portal-asistente/pest.sh [args de pest]`.
- No cambies dependencias.

## Diagnóstico

- En producción el asistente no está expuesto. El 1-dic, desde afuera:
  - `https://hefesto-studio.cl/asistente` y `/api/v1/publico/chat` devuelven la landing estática con fallback 200,
    y un POST a chat responde 405;
  - los hosts `portal.`, `app.` y `api.` responden 404;
  - además, en el código las dos rutas nacen apagadas (`feature:asistente-ia`, `routes/web.php:159-161`,
    `routes/api-publica.php:33-35`) y detrás del candado L19.
  Por eso esta corrección no es una emergencia de producción, pero tiene que estar antes de encender la feature.
- Hay dos puertas por donde entra texto libre:
  - `POST /asistente/faq` → `ConsultaFaqRequest` (`app/Http/Requests/Asistente/ConsultaFaqRequest.php`) →
    `ResponderPregunta` (`app/Asistente/ResponderPregunta.php:60-140`), que anonimiza, hace embedding y llama a
    Claude;
  - `POST /api/v1/publico/chat` → `PreguntaDelChatRequest` (`rules()` en `:30-38`) → `ResponderEnElChat`, que llama
    a n8n y de ahí a Anthropic.
- Ya existe un aviso visible y asociado al campo: `RespuestasFijas::AVISO_DATOS_PERSONALES`
  (`app/Asistente/RespuestasFijas.php:19`), que se muestra en `#asistente-ayuda` con `aria-describedby`
  (`resources/views/components/sitio/asistente.blade.php:47-53`). Le faltan dos cosas: no menciona el nombre, y no
  dice que la pregunta va a un servicio externo.
- No hay ninguna regla que rechace una pregunta con RUT, correo o teléfono: hoy todo queda en manos del anonimizador.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Basta una clase de detección y una regla de validación que la
  usa; las dos puertas llaman a la misma clase. Un patrón no agregaría nada.

## Tarea 1: detector de datos personales, regla de validación y aviso

### Test de aceptación (archivo nuevo `tests/Feature/Asistente/MinimizacionDeLaPreguntaTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

use App\Asistente\AnonimizadorClient;
use App\Asistente\ClaudeClient;
use App\Asistente\DatosPersonalesEnLaPregunta;
use App\Asistente\FakeAnonimizadorClient;
use App\Asistente\FakeClaudeClient;
use App\Asistente\RespuestasFijas;
use App\Services\Antibots\FakeTurnstileVerifier;
use App\Services\Antibots\TurnstileVerifier;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Http;
use Laravel\Pennant\Feature;

uses(RefreshDatabase::class);

beforeEach(function () {
    aprobarTextosLegales();
    Feature::activate('asistente-ia');
    config()->set('asistente.apagado', false);

    $this->anonimizador = new FakeAnonimizadorClient;
    $this->claude = new FakeClaudeClient;
    app()->instance(AnonimizadorClient::class, $this->anonimizador);
    app()->instance(ClaudeClient::class, $this->claude);
    app()->instance(TurnstileVerifier::class, new FakeTurnstileVerifier);
});

it('detecta RUT, correo y teléfono', function (string $texto) {
    expect(app(DatosPersonalesEnLaPregunta::class)->contiene($texto))->toBeTrue();
})->with([
    'rut con puntos' => ['mi rut es 12.345.678-5, ¿puedo pagar?'],
    'rut sin puntos' => ['rut 12345678-5'],
    'rut con k' => ['soy 9.876.543-K'],
    'rut con dígito equivocado igual cuenta' => ['12.345.678-9'],
    'correo' => ['escríbeme a ana.perez@ejemplo.cl'],
    'correo en mayúsculas' => ['ANA@EJEMPLO.COM'],
    'correo con etiqueta y subdominio' => ['ana+ventas@correo.ejemplo.cl.'],
    'correo pegado al texto' => ['(ana@ejemplo.cl)'],
    'celular chileno' => ['llámame al +56 9 8765 4321'],
    'celular sin prefijo' => ['mi número es 987654321'],
    'celular con espacios' => ['9 8765 4321'],
    'fijo internacional' => ['+56 2 2345 6789'],
]);

it('no confunde preguntas normales con datos personales', function (string $texto) {
    expect(app(DatosPersonalesEnLaPregunta::class)->contiene($texto))->toBeFalse();
})->with([
    'precio' => ['¿el plan cuesta $12.345.678 al año?'],
    'cantidad' => ['¿cuántos usuarios entran? somos 9'],
    'año' => ['¿funciona desde el 2026?'],
    'arroba suelta' => ['¿puedo usar @ en el nombre del negocio?'],
    'código corto' => ['el error dice 404'],
    'número largo que contiene un celular' => ['pedido 1987654321000'],
    'precio con guion' => ['¿entre $10.000-20.000?'],
    'correo incompleto' => ['¿sirve ana@ o @ejemplo?'],
]);

it('el chat acepta la misma pregunta sin datos personales (el 422 es por los datos)', function () {
    Http::fake();

    $limpia = $this->postJson(route('api.publico.chat'), [
        'pregunta' => '¿hay prueba gratis?',
        'idioma' => 'es',
        'cf-turnstile-response' => 'token-ok',
    ]);

    expect($limpia->status())->not->toBe(422);
});

it('ResponderEnElChat no sale del servidor con datos personales', function () {
    Http::preventStrayRequests();
    Http::fake();

    $respuesta = app(\App\Asistente\Chat\ResponderEnElChat::class)->responder('escríbeme a ana@ejemplo.cl', 'es');

    Http::assertNothingSent();
    expect($respuesta->resultado)->not->toBe(\App\Models\AssistantQuery::OK);
});

it('lo rechazado no queda en la base ni en la sesión', function () {
    $this->postJson(route('asistente.faq'), [
        'pregunta' => 'mi correo es ana@ejemplo.cl',
        'cf-turnstile-response' => 'token-ok',
    ])->assertStatus(422)->assertSessionMissing('_old_input');

    foreach (\Illuminate\Support\Facades\DB::table('assistant_queries')->get() as $fila) {
        expect(json_encode($fila))->not->toContain('ana@ejemplo.cl');
    }
});

it('el FAQ rechaza la pregunta con datos personales sin llamar al anonimizador ni a Claude', function () {
    $this->postJson(route('asistente.faq'), [
        'pregunta' => 'Hola, soy Ana, mi correo es ana@ejemplo.cl, ¿hay prueba gratis?',
        'cf-turnstile-response' => 'token-ok',
    ])->assertStatus(422)->assertJsonValidationErrors(['pregunta']);

    expect($this->anonimizador->anonimizados)->toBe([])
        ->and($this->anonimizador->embebidos)->toBe([])
        ->and($this->claude->solicitudes)->toBe([]);
});

it('el chat público rechaza la pregunta con datos personales sin salir del servidor', function () {
    Http::preventStrayRequests();
    Http::fake();

    $this->postJson(route('api.publico.chat'), [
        'pregunta' => 'mi rut es 12.345.678-5',
        'idioma' => 'es',
        'cf-turnstile-response' => 'token-ok',
    ])->assertStatus(422)->assertSee('Por tu privacidad', false);

    Http::assertNothingSent();
});

it('el orquestador también la bloquea si alguien se salta la validación', function () {
    $respuesta = app(\App\Asistente\ResponderPregunta::class)
        ->responder('llámame al +56 9 8765 4321', \App\Asistente\CorpusDelFaq::AMBITO, null);

    expect($respuesta->llamoAlModelo)->toBeFalse()
        ->and($this->anonimizador->anonimizados)->toBe([])
        ->and($this->claude->solicitudes)->toBe([]);
});

it('el aviso visible pide no escribir nombre ni datos y dice que la pregunta sale a un servicio externo', function () {
    $html = $this->get(route('asistente.pagina'))->assertOk()->getContent();

    expect(RespuestasFijas::AVISO_DATOS_PERSONALES)->toBe(
        'No escribas datos personales: ni tu nombre, RUT, correo, teléfono ni dirección. '
        .'Tu pregunta se procesa con un servicio de inteligencia artificial externo (Anthropic, EE. UU.).'
    );
    expect($html)->toContain(e(RespuestasFijas::AVISO_DATOS_PERSONALES))
        ->and($html)->toMatch('/<p id="asistente-ayuda"[^>]*>\s*'.preg_quote(e(RespuestasFijas::AVISO_DATOS_PERSONALES), '/').'/u')
        ->and($html)->toMatch('/<textarea id="asistente-pregunta"[^>]*aria-describedby="asistente-ayuda"/');
});
```

Rojo:
`bash $S/verificar.sh asistente-minimizacion 1 --rojo '~/bin/carga-segura portal-asistente-pest -- ~/.local/state/portal-asistente/pest.sh tests/Feature/Asistente/MinimizacionDeLaPreguntaTest.php'`

### Cambio

1. `app/Asistente/DatosPersonalesEnLaPregunta.php`: `final class`, con el método público `contiene(string $texto): bool`.
   No registra ni devuelve el texto en ningún lado. Detecta:
   - **RUT** con separadores: `\b\d{1,2}(?:\.?\d{3}){2}-[\dkK]\b`. Se rechaza aunque el dígito verificador esté
     malo, porque un RUT mal tipeado sigue siendo de alguien. Un número con puntos y **sin guion** (`12.345.678`) no
     cuenta: es un precio.
   - El cuerpo del RUT tiene 7 u 8 dígitos a propósito: los RUT reales son mayores a 1.000.000, y aceptar cuerpos
     más cortos bloquearía precios como `12.345-6`.
   - **Correo**: `/(?<![\w.+-])[\w.+-]+@[A-Za-z0-9-]+(?:\.[A-Za-z0-9-]+)*\.[A-Za-z]{2,}(?![\w-])/iu`. Exige un TLD
     de letras, así que `ana@ejemplo` no cuenta.
   - **Teléfono**: celular chileno `(?:\+?56[\s-]?)?9[\s-]?\d{4}[\s-]?\d{4}` y cualquier número que empiece con `+`
     seguido de 8 a 15 dígitos, con espacios o guiones entre medio.
   - Todos los patrones usan `u` y lookarounds `(?<!\d)` y `(?!\d)`, para no dispararse dentro de números más
     largos (ver el caso «número largo de pedido»).
   - Riesgo residual, que queda dicho: los **nombres y direcciones** no se pueden detectar con patrones. Para eso
     están el aviso y el detector del anonimizador, que mejora otra sesión. Este plan no promete bloquearlos.
   - Turnstile valida en la misma pasada de reglas. Esa llamada a Cloudflare lleva solo el token, nunca la
     pregunta, y es aceptable.
2. `app/Rules/SinDatosPersonales.php` (`ValidationRule`): usa la clase anterior. Su mensaje es fijo y no repite lo
   que se escribió: «Por tu privacidad, borra el RUT, correo o teléfono de la pregunta y vuelve a enviarla.».
3. Agregar `new SinDatosPersonales` a `pregunta` en `ConsultaFaqRequest::rules()` y en
   `PreguntaDelChatRequest::rules()`.
   - `ConsultaFaqRequest` ya evita guardar la entrada en la sesión (`failedValidation`); eso se conserva.
   - En el chat, mantén el formato de error que la API pública ya usa para un 422.
4. Defensa en profundidad en `ResponderPregunta::atender()`: justo después del interruptor y **antes** del
   anonimizador, si `contiene()` es verdadero, devolver el registro con `AssistantQuery::BLOQUEADO_ANON`, sin
   llamar a nada externo. Aplica lo mismo en `ResponderEnElChat`, antes del llamado a n8n, con su resultado
   equivalente de bloqueo.
5. Cambiar `RespuestasFijas::AVISO_DATOS_PERSONALES` por:
   «No escribas datos personales: ni tu nombre, RUT, correo, teléfono ni dirección. Tu pregunta se procesa con un
   servicio de inteligencia artificial externo (Anthropic, EE. UU.).»
   Ajusta cualquier test existente que compare el texto viejo **literalmente**, solo en esa comparación.

Verificación (cada una por `verificar.sh asistente-minimizacion 1 '<comando>'`):
- `~/bin/carga-segura portal-asistente-pest -- ~/.local/state/portal-asistente/pest.sh tests/Feature/Asistente/MinimizacionDeLaPreguntaTest.php` → 0.
- `~/bin/carga-segura portal-asistente-pest -- ~/.local/state/portal-asistente/pest.sh tests/Feature/Asistente tests/Feature/ApiPublica` → 0.

## Verificación final

Por `verificar.sh asistente-minimizacion final '<comando>'`:
- `~/bin/carga-segura portal-asistente-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0, completo y sin
  baseline nuevo.
- `./vendor/bin/pint --test` → 0.
- `~/bin/carga-segura portal-asistente-pest -- ~/.local/state/portal-asistente/pest.sh tests/Feature/Asistente tests/Feature/ApiPublica tests/Feature/Sitio` → 0.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.

## Fuera de alcance

- Mejorar el detector de nombres y direcciones del anonimizador: lo lleva otra sesión.
- Encender la feature `asistente-ia` y cualquier cambio en producción.
- La base de licitud y la revisión legal L4/L10: las decide César con el abogado.
- El widget del Astro (PR #31): cuando se integre, consume el mismo 422 de la API.

PLAN_LISTO
