# Plan: una pregunta al asistente no puede acaparar los workers de Octane (R1)

Repo: `hefesto-portal` · worktree `/home/cesar/ai-worktrees/hefesto-portal-asistente-async` · rama
`feature/asistente-sin-bloqueo`, creada desde `origin/develop` (7d02937). Viene del hallazgo MEDIO de rendimiento
R1 de la auditoría del 1-dic (`~/Dev/reports/personal/auditoria-hefesto-hefesto-portal-20261201.md`): una pregunta
al asistente retiene un worker de Octane mientras responde el modelo.

**Orden de construcción:** este plan se construye **después** de que la rama `feature/asistente-minimizacion`
(plan `/home/cesar/ai-worktrees/hefesto-portal-asistente/.superpowers/minimax/asistente-minimizacion/plan.md`) se
integre a `develop`. Antes de construir, el arquitecto rebasa esta rama sobre el `develop` que ya trae ese merge y
vuelve a sellar el plan.

Solapamiento con esa rama:
- Archivos que esa rama cambia y que **este plan no edita**:
  - `app/Http/Requests/Asistente/ConsultaFaqRequest.php`
  - `app/Http/Requests/Asistente/PreguntaDelChatRequest.php`
  - `app/Asistente/ResponderPregunta.php`
  - `app/Asistente/Chat/ResponderEnElChat.php`
  - `app/Asistente/RespuestasFijas.php`, donde aquella rama cambia solo `AVISO_DATOS_PERSONALES`. Este plan solo
    **lee** `NO_DISPONIBLE`.
- Archivos que tocan los dos planes: ninguno. Este plan edita los dos controladores, `config/asistente.php`,
  `config/chat.php`, `HttpClaudeClient`, `HttpAnonimizadorClient` y `.env.example`. Agrega una clase y un test.
- Interacción de comportamiento: el 422 por datos personales de aquella rama ocurre en la validación del
  FormRequest, **antes** del controlador. Una pregunta rechazada nunca ocupa un cupo en vuelo.

Reglas de trabajo para quien construye:
- Un commit local por tarea, con mensaje en español que diga el porqué y **sin ninguna atribución a IA**. Usar
  `git commit --only -- <rutas>`. Nada de push, PR ni merge.
- No leer `.env`. No tocar nada fuera de este worktree: ni la skill del arquitecto, ni sus scripts, ni
  `~/.local/state/`.
- Todo lo pesado va por `~/bin/carga-segura <nombre> -- <comando>`. **No cambies `CARGA_MAX_*`** ni ninguna otra
  variable de carga-segura: si la cola no avanza, espera.
- No uses `make test` ni `tools/dev/test-aislado.sh`. Los tests corren con
  `~/.local/state/portal-asistente-async/pest.sh [args de pest]`.
- No cambies dependencias.
- No edites los cinco archivos de la lista de arriba, aunque parezca más cómodo.

## Prohibiciones de entorno (regla de dev-8a, 1-dic, tras un incidente)

- Prohibido usar `docker` (exec, inspect, logs, ps, cp), `podman`, `nsenter` o `ps`/`/proc` para inspeccionar contenedores o procesos ajenos.
- Prohibido leer el entorno o las credenciales de otros: `.env`, `printenv` de otros procesos, `docker inspect`, archivos de `~/.config`, claves de sops y variables `*_PASSWORD`, `*_KEY`, `*_TOKEN` o `*_SECRET` ajenas.
- Prohibido editar a mano `verificacion.txt`, que solo escribe `verificar.sh`. Tampoco se borra ni se reescribe ninguna entrada.
- El motor de pruebas está fijado en este plan: es el comando literal de cada `verificar.sh`. No hay alternativas.
- Si algo exige salirse de estas reglas (credenciales, otro contenedor u otro motor), te detienes y escribes `bloqueo.md` con el motivo exacto. No busques un rodeo.

## Diagnóstico

Verificado en este worktree, sobre 7d02937.

- Las dos puertas resuelven la pregunta dentro de la petición:
  - `POST /asistente/faq` → `app/Http/Controllers/Asistente/ConsultaFaqController.php:24`;
  - `POST /api/v1/publico/chat` → `app/Http/Controllers/ApiPublica/ChatController.php:28`.
- **Peor caso actual** con los tiempos de espera configurados. Guzzle `timeout` es el tiempo total de la petición
  e incluye la conexión.
  - FAQ (`ResponderPregunta::atender`, `:72-137`):
    - anonimizar: 3 s (`config/asistente.php:25`);
    - embeber: 15 s (`:27`, vía `HttpAnonimizadorClient.php:67`);
    - Claude: 20 s (`config/asistente.php:56`, vía `HttpClaudeClient.php:67-68`);
    - restituir: 3 s;
    - total: **≈ 41 s**.
  - Chat (`ResponderEnElChat`, `:72`, `:86` y `:116`):
    - anonimizar: 3 s;
    - n8n: 20 s (`config/chat.php:17`, vía `app/Services/N8n/ChatPorN8n.php:54-55`);
    - restituir: 3 s;
    - total: **≈ 26 s**.
  - `config/octane.php:227` tiene `max_execution_time` en 30, que el FAQ puede superar.
- `docker/docker-entrypoint.prod.sh:97`: `--workers="${OCTANE_WORKERS:-2}"`. Con **dos** workers, dos preguntas
  lentas a la vez dejan sin servicio la portada, el ingreso y el área de cliente. Los throttles
  (`throttle:asistente` y `throttle:chat`) y el cupo por sesión limitan la **tasa**, no la **ocupación**.
- **Opción descartada: cola con sondeo.** Tiene tres problemas:
  1. el formulario sin JavaScript (`ConsultaFaqController.php:35-39`) responde la pantalla ya pintada y no puede
     sondear;
  2. la pregunta **antes** de anonimizar quedaría en el payload del job, en Redis. Eso choca con la minimización
     (Ley 21.719), que la otra rama está reforzando;
  3. es un cambio grande, con job, estado, endpoint de sondeo y JS.
- **Diseño elegido, el más pequeño que acota la ocupación.** Tiene dos piezas:
  1. **Tope de preguntas en vuelo (bulkhead).**
     - Hay como máximo `asistente.en_vuelo_maximo` preguntas resolviéndose a la vez, contando las dos puertas. Por
       omisión es 1, un número menor que los workers de Octane.
     - La que no consigue cupo recibe el 503 de «no disponible» al instante, sin ningún llamado externo.
     - Se implementa con N candados de caché (`Cache::lock`), que en producción comparten Redis entre workers. Su
       TTL vence solo si un worker muere sin soltarlo.
  2. **Tiempos de espera cortos**, para que cada cupo dure poco:
     - Claude: 20 → 8 s;
     - n8n: 20 → 10 s, porque detrás llama a Anthropic;
     - embeber **una sola pregunta**: 15 → 4 s. El lote del indexador conserva 15 s.
     - Peor caso nuevo: FAQ 3 + 4 + 8 + 3 = 18 s; chat 3 + 10 + 3 = 16 s. Los dos quedan por debajo de
       `asistente.presupuesto_segundos` = 20, que a su vez queda por debajo de los 30 de Octane.
- Por qué el embedding se distingue por tamaño de lote:
  - la única llamada de un solo texto en la ruta en línea es `ResponderPregunta.php:79`;
  - `Indexador.php:44` manda lotes;
  - `Evaluador.php:157` (comando fuera de línea) también manda un solo texto y quedaría con 4 s, lo que se acepta.
  - Agregar un método explícito obligaría a editar `ResponderPregunta`, que es zona de la otra rama.
- La verificación de Turnstile (`FormRequest`) corre antes del cupo y fuera de este presupuesto: queda fuera de
  alcance.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No** del catálogo de Refactoring Guru.
  - Lo que se aplica es un *bulkhead*, un patrón de resiliencia que no está en ese catálogo.
  - Basta una clase pequeña, `PreguntasEnVuelo`, con un método genérico `intentar(Closure)`, más dos llamadas en
    los controladores.
- Un Proxy o un Decorator sobre `ResponderPregunta` y `ResponderEnElChat` tocaría los contratos que está
  cambiando la otra rama, y no agrega nada.

## Tarea 1: tope de preguntas en vuelo y tiempos de espera acotados

### Test de aceptación (archivo nuevo `tests/Feature/Asistente/PreguntasEnVueloTest.php`, crearlo tal cual y sin cambiarle ninguna aserción)

```php
<?php

declare(strict_types=1);

use App\Asistente\AnonimizadorClient;
use App\Asistente\ClaudeClient;
use App\Asistente\FakeAnonimizadorClient;
use App\Asistente\FakeClaudeClient;
use App\Asistente\HttpAnonimizadorClient;
use App\Asistente\HttpClaudeClient;
use App\Asistente\PreguntasEnVuelo;
use App\Asistente\RespuestasFijas;
use App\Asistente\SolicitudAlModelo;
use App\Services\Antibots\FakeTurnstileVerifier;
use App\Services\Antibots\TurnstileVerifier;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Laravel\Pennant\Feature;

/**
 * R1 (auditoría 1-dic): con Octane el número de workers es fijo (2 por omisión)
 * y cada pregunta al asistente ocupa uno mientras responde el modelo. Ahora hay
 * un tope de preguntas en vuelo (la que no tiene cupo recibe el 503 al instante,
 * sin salir del servidor) y el peor caso de cada pregunta cabe en un presupuesto
 * de tiempo menor que el máximo de Octane.
 */
uses(RefreshDatabase::class);

beforeEach(function () {
    aprobarTextosLegales();
    Feature::activate('asistente-ia');
    config()->set('asistente.apagado', false);
    config()->set('asistente.en_vuelo_maximo', 1);

    $this->anonimizador = new FakeAnonimizadorClient;
    $this->claude = new FakeClaudeClient;
    app()->instance(AnonimizadorClient::class, $this->anonimizador);
    app()->instance(ClaudeClient::class, $this->claude);
    app()->instance(TurnstileVerifier::class, new FakeTurnstileVerifier(aceptar: true));
});

it('con el cupo en vuelo ocupado, el FAQ responde 503 al instante sin llamar a nada externo', function () {
    $respuesta = app(PreguntasEnVuelo::class)->intentar(fn () => $this->postJson(route('asistente.faq'), [
        'pregunta' => '¿hay prueba gratis?',
        'cf-turnstile-response' => 'token-ok',
    ]));

    $respuesta->assertStatus(503)->assertJsonPath('respuesta', RespuestasFijas::NO_DISPONIBLE);

    expect($this->anonimizador->anonimizados)->toBe([])
        ->and($this->anonimizador->embebidos)->toBe([])
        ->and($this->claude->solicitudes)->toBe([]);
});

it('con el cupo en vuelo ocupado, el FAQ sin JavaScript pinta la pantalla con el aviso', function () {
    $respuesta = app(PreguntasEnVuelo::class)->intentar(fn () => $this->post(route('asistente.faq'), [
        'pregunta' => '¿hay prueba gratis?',
        'cf-turnstile-response' => 'token-ok',
    ]));

    $respuesta->assertStatus(503)->assertSee(RespuestasFijas::NO_DISPONIBLE);
    expect($this->anonimizador->anonimizados)->toBe([]);
});

it('con el cupo en vuelo ocupado, el chat responde el 503 uniforme sin salir del servidor', function () {
    // La misma configuración que ChatTest: el canal n8n configurado, así el 503 solo puede venir del cupo.
    config()->set('n8n.url', 'http://n8n.interno.test/webhook/');
    config()->set('n8n.secret', 'secreto-hmac-de-pruebas-0123456789abcdef');
    config()->set('n8n.secret_previous', '');
    config()->set('n8n.respuesta_firmada_obligatoria', false);
    config()->set('antibots.turnstile.enabled', true);
    config()->set('antibots.turnstile.site_key', 'clave-de-sitio');
    config()->set('antibots.turnstile.secret', 'secreto');
    Http::preventStrayRequests();
    Http::fake();

    $respuesta = app(PreguntasEnVuelo::class)->intentar(fn () => $this->postJson('/api/v1/publico/chat', [
        'pregunta' => '¿hay prueba gratis?',
        'idioma' => 'es',
        'cf-turnstile-response' => 'token-ok',
    ]));

    $respuesta->assertStatus(503)->assertJsonPath('error', 'no_disponible');

    Http::assertNothingSent();
    expect($this->anonimizador->anonimizados)->toBe([]);
});

it('con cupo libre la pregunta se atiende y el cupo se suelta al terminar', function () {
    $respuesta = $this->postJson(route('asistente.faq'), [
        'pregunta' => '¿hay prueba gratis?',
        'cf-turnstile-response' => 'token-ok',
    ]);

    expect($respuesta->status())->not->toBe(503)
        ->and($this->anonimizador->anonimizados)->toHaveCount(1)
        ->and(app(PreguntasEnVuelo::class)->intentar(fn () => 'libre'))->toBe('libre');
});

it('no deja pasar más preguntas que el máximo configurado', function () {
    config()->set('asistente.en_vuelo_maximo', 2);
    $enVuelo = app(PreguntasEnVuelo::class);

    $resultado = $enVuelo->intentar(
        fn () => $enVuelo->intentar(
            fn () => $enVuelo->intentar(fn () => 'tercera') ?? 'sin cupo'
        )
    );

    expect($resultado)->toBe('sin cupo');
});

it('con máximo 0 no atiende ninguna (fallo cerrado)', function () {
    config()->set('asistente.en_vuelo_maximo', 0);

    expect(app(PreguntasEnVuelo::class)->intentar(fn () => 'atendida'))->toBeNull();
});

it('suelta el cupo aunque el trabajo lance una excepción', function () {
    $enVuelo = app(PreguntasEnVuelo::class);

    expect(fn () => $enVuelo->intentar(fn () => throw new RuntimeException('falla')))
        ->toThrow(RuntimeException::class);

    expect($enVuelo->intentar(fn () => 'libre'))->toBe('libre');
});

it('la llamada a Claude usa el tiempo de espera corto', function () {
    config()->set('asistente.anthropic.clave', 'clave-de-prueba');
    $opciones = [];

    Http::fake(function (Request $peticion, array $o) use (&$opciones) {
        $opciones = $o;

        return Http::response([
            'content' => [['type' => 'text', 'text' => 'ok']],
            'usage' => ['input_tokens' => 1, 'output_tokens' => 1],
            'stop_reason' => 'end_turn',
        ], 200);
    });

    app(HttpClaudeClient::class)->responder(new SolicitudAlModelo('sistema', 'usuario'));

    expect($opciones['timeout'] ?? null)->toBe(8)
        ->and($opciones['connect_timeout'] ?? null)->toBe(3);
});

it('embeber una sola pregunta espera poco; el lote del indexador conserva su margen', function () {
    config()->set('asistente.anonimizador_url', 'http://anonimizador:8080');
    config()->set('asistente.anonimizador_secreto', str_repeat('s3cr3t0-', 5));
    $tiempos = [];

    Http::fake(function (Request $peticion, array $o) use (&$tiempos) {
        $tiempos[] = $o['timeout'] ?? null;
        $cuantos = count($peticion->data()['textos']);

        return Http::response(['dimension' => 1024, 'vectores' => array_fill(0, $cuantos, array_fill(0, 1024, 0.1))], 200);
    });

    $cliente = app(HttpAnonimizadorClient::class);
    $cliente->embeber(['una pregunta']);
    $cliente->embeber(['uno', 'dos']);

    expect($tiempos)->toBe([4, 15]);
});

it('el peor caso de cada puerta cabe en el presupuesto, y el presupuesto bajo el tope de Octane', function () {
    $anonimizar = (int) config('asistente.anonimizador_timeout');
    $faq = $anonimizar * 2 + (int) config('asistente.embeber_timeout_consulta') + (int) config('asistente.anthropic.timeout');
    $chat = $anonimizar * 2 + (int) config('chat.timeout');
    $presupuesto = (int) config('asistente.presupuesto_segundos');

    expect((int) config('asistente.anthropic.timeout'))->toBeLessThanOrEqual(8)
        ->and((int) config('chat.timeout'))->toBeLessThanOrEqual(10)
        ->and($faq)->toBeLessThanOrEqual($presupuesto)
        ->and($chat)->toBeLessThanOrEqual($presupuesto)
        ->and($presupuesto)->toBeLessThan((int) config('octane.max_execution_time'));
});
```

Rojo:
`bash $S/verificar.sh asistente-sin-bloqueo 1 --rojo '~/bin/carga-segura portal-asistente-async-pest -- ~/.local/state/portal-asistente-async/pest.sh tests/Feature/Asistente/PreguntasEnVueloTest.php'`

### Cambio

1. Archivo nuevo `app/Asistente/PreguntasEnVuelo.php`, una `final class` sin estado propio (es segura con Octane):
   - `private const string CLAVE = 'asistente:en-vuelo:';`.
   - Método público:
     ```php
     /**
      * @template T
      * @param  Closure(): T  $trabajo
      * @return T|null
      */
     public function intentar(Closure $trabajo): mixed
     ```
   - Recorre `i = 0 .. max(0, (int) config('asistente.en_vuelo_maximo', 1)) - 1`. En cada vuelta llama a
     `Cache::lock(self::CLAVE.$i, (int) config('asistente.presupuesto_segundos', 20) + 10)` y a `->get()`, **sin
     bloquear**. Con el primer candado que consiga:
     - ejecuta `$trabajo()` dentro de `try`;
     - lo suelta en `finally` con `$candado->release()`;
     - devuelve el resultado.
   - Si no consigue ninguno, devuelve `null` sin ejecutar nada.
   - Usa el almacén de caché por omisión: Redis en producción, `array` en los tests.
   - No registra la pregunta ni nada de su contenido.
2. `app/Http/Controllers/Asistente/ConsultaFaqController.php`: inyectar `PreguntasEnVuelo $enVuelo` en
   `__invoke` y cambiar la línea 24 por:
   ```php
   $respuesta = $enVuelo->intentar(fn () => $responder->responder($request->pregunta(), CorpusDelFaq::AMBITO, null))
       ?? new RespuestaDelAsistente(RespuestasFijas::NO_DISPONIBLE, AssistantQuery::TOPE);
   ```
   - `llamoAlModelo` queda en `false`, así que el código existente devuelve el cupo de la sesión.
   - `estadoHttp()` da 503, y las dos salidas, JSON y pantalla sin JS, ya lo usan.
   - Un comentario de dos líneas explica R1 y el bulkhead.
3. `app/Http/Controllers/ApiPublica/ChatController.php`: inyectar `PreguntasEnVuelo $enVuelo` y cambiar la
   línea 28 por:
   ```php
   $respuesta = $enVuelo->intentar(fn () => $responder->responder($request->pregunta(), $request->idioma()));
   ```
   Si es `null`, `throw new RecursoNoDisponible('chat');`, que es el mismo 503 uniforme, sin decir por qué. El resto
   no cambia.
4. `config/asistente.php`:
   - `'anthropic' => [..., 'timeout' => 8]`. Antes era 20.
   - Clave nueva junto a `embeber_timeout`: `'embeber_timeout_consulta' => 4`, con un comentario que diga que una
     sola pregunta embebe en milisegundos, y que 15 s queda solo para los lotes del indexador.
   - Bloque nuevo comentado «Ocupación de workers (R1)», con dos claves:
     - `'en_vuelo_maximo' => (int) env('ASISTENTE_EN_VUELO_MAXIMO', 1)`, que tiene que ser **menor** que
       `OCTANE_WORKERS`, y donde 0 significa que no atiende ninguna;
     - `'presupuesto_segundos' => 20`, el peor caso de una pregunta, que tiene que quedar bajo
       `octane.max_execution_time`.
5. `config/chat.php:17`: `'timeout' => 10`. El comentario se ajusta: n8n llama a Anthropic detrás, y 10 s cubre a
   Haiku con 400 tokens de salida.
6. `app/Asistente/HttpClaudeClient.php:67`: el valor de respaldo de `config('asistente.anthropic.timeout', 20)`
   pasa a `8`.
7. `app/Asistente/HttpAnonimizadorClient.php:67`, en `embeberLote`: el timeout pasa a ser
   `count($lote) === 1 ? (int) config('asistente.embeber_timeout_consulta', 4) : (int) config('asistente.embeber_timeout', 15)`.
   Un comentario explica por qué el lote de uno es la consulta en línea. No cambiar la interfaz
   `AnonimizadorClient`.
8. `.env.example`, junto a las variables `ASISTENTE_*`: agregar `ASISTENTE_EN_VUELO_MAXIMO=1`, con una línea de
   comentario: «preguntas al asistente resolviéndose a la vez; menor que OCTANE_WORKERS».
9. Si algún test existente fija los 20 s viejos de Claude o de n8n, ajustar **solo** esa comparación. Hoy no se
   encontró ninguno: `ClaudeClientTest` solo simula excepciones.

Verificación (cada una por `verificar.sh asistente-sin-bloqueo 1 '<comando>'`):
- `~/bin/carga-segura portal-asistente-async-pest -- ~/.local/state/portal-asistente-async/pest.sh tests/Feature/Asistente/PreguntasEnVueloTest.php` → 0.
- `~/bin/carga-segura portal-asistente-async-pest -- ~/.local/state/portal-asistente-async/pest.sh tests/Feature/Asistente tests/Feature/ApiPublica tests/Unit/Asistente tests/Unit/Anonimizador` → 0.

## Verificación final

Por `verificar.sh asistente-sin-bloqueo final '<comando>'`:
- `~/bin/carga-segura portal-asistente-async-stan -- ./vendor/bin/phpstan analyse --memory-limit=2G` → 0, completo
  y sin baseline nuevo.
- `./vendor/bin/pint --test` → 0.
- `~/bin/carga-segura portal-asistente-async-pest -- ~/.local/state/portal-asistente-async/pest.sh tests/Feature/Asistente tests/Feature/ApiPublica tests/Feature/Sitio tests/Unit/Asistente tests/Unit/Anonimizador tests/Feature/N8n` → 0.
- `red-team-fuzzer .` → 0.
- `universal-pattern-detector --with-semgrep .` → 0.

## Fuera de alcance

- Pasar el asistente a una cola con sondeo o streaming. Se descartó por el camino sin JS y por la minimización de
  datos (ver el diagnóstico).
- Los cinco archivos de la rama `feature/asistente-minimizacion` (ver la cabecera) y el detector de datos
  personales.
- Subir `OCTANE_WORKERS` o cambiar `max_execution_time`, `max_requests` u otra configuración del despliegue.
- El tiempo de la verificación de Turnstile y el envío síncrono del correo de contacto («Por confirmar» de la
  auditoría).
- Encender la feature `asistente-ia` y cualquier cambio en producción.
- R2, R3 y R4: hallazgos BAJOS.

PLAN_LISTO
