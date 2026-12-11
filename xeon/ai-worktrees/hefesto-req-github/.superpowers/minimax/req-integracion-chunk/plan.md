# Plan `req-integracion-chunk`: el adaptador Laravel trocea por oración y nunca supera el tope del anonimizador

Rama `feature/req-integracion` (HEAD 7f318ba). Worktree `/home/cesar/ai-worktrees/hefesto-req-integracion`.
Todo local: **sin push, sin PR, sin lanzar CI**.

## Diagnóstico

- El servicio real `hefesto-anonimizador` rechaza con `422 {"error":"entrada_invalida"}` todo `texto` de más de
  `max_caracteres` (500 por defecto): `anonimizador/app.py:157,161-163` y `config.py:56`. Se comprobó en vivo el
  27-nov con 501 caracteres.
- `AnonimizadorHttp::bloques()` (`presets/modulos/requerimientos/src/Anonimizacion/AnonimizadorHttp.php`) ya
  trocea. Usa `preg_split('/(?<=[.!?]\s)|(?<=\n)/u', …)`, junta oraciones hasta `max_caracteres` medidos con
  `mb_strlen`, y si una oración sola pasa el tope falla con `oracion_sobre_tope` sin llamar al servicio. Cada bloque
  se pide por separado y el resultado se concatena en orden. Hay dos huecos:
  1. **El separador es más amplio que la decisión de arquitectura.** `[.!?]\s` también corta después de un
     tabulador o de `\r`. La decisión de César (27-nov, vía coordinador) es cortar solo en `\n`, `. `, `? ` y `! `.
  2. **No hay test con un texto realista largo.** Falta un caso de unos 3000 caracteres con un RUT y un nombre justo
     en el borde de un trozo, que pruebe que ningún trozo pasa de 500, que el RUT y el nombre nunca quedan
     partidos ni llegan crudos a la salida, y que el reensamblado es fiel byte a byte. Tampoco hay prueba de humo con
     un texto así contra el servicio real, ni un test del puente con una especificación larga.
- El puente (`GitHubBridgeService`) anonimiza la especificación como **un** texto: el JSON con
  `JSON_PRETTY_PRINT`, que lleva una clave por línea. Ese texto pasa por `bloques()`, así que una especificación real
  de varios miles de caracteres funciona mientras ninguna línea u oración supere 500.
- Http::fake se apila: el primer callback que responde no nulo gana. Para combinar el anonimizador falso con el
  GitHub falso de `EscenarioGitHub::github()`, que responde 599 a todo host ajeno, el falso del anonimizador se
  registra **antes**, con patrón de URL.
- Entorno verificado antes de sellar:
  - `bash .superpowers/minimax/req-integracion-chunk/pest.sh tests/Generador/Modulos/Requerimientos` → 152 pasan y 3 se saltan en HEAD.
  - `humo.sh` (copia del de `req-integracion-anon`, con contenedor `req-integracion-chunk-humo`) levanta el servicio
    real con token efímero y corre `AnonimizadorHumoTrozosTest.php`.

- v2 del plan (27-nov): la v1 tenía dos tests con un servicio de eco que devolvía el RUT crudo. Con eso disparaban la
  guardia `pii_residual` de `AnonimizadorHttp.php:70-74`, que es correcta y se mantiene. Lo detectó el constructor en
  `bloqueo.md`. En la v2, «reensambla fiel» usa un texto sin RUT y el test de los puntos de corte usa el servicio falso
  que reemplaza el RUT. Lo que afirman los dos tests no cambia.

- v3 del plan (27-nov): en la v2, la prueba de humo contaba la frase de relleno hasta «sector norte». El servicio real
  etiqueta «norte» como `DIRECCION` (lo mostró `bloqueo.md` y lo verificó el arquitecto en vivo:
  `… del sector <DIRECCION_1> con …`). En la v3 se cuenta el tramo «Se revisa el conteo de puestos en la feria», que
  el servicio devuelve intacto. La Tarea 1 (817a01c) ya está hecha y sigue valiendo.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Es un ajuste de una expresión regular en un adaptador existente
  más tests.

## Reglas comunes

- Verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-integracion-chunk <N> '<comando>'`.
  Commit local por tarea con `git commit --only -- <rutas>`, en Conventional Commits y en español, sin atribución.
- PHPStan: `vendor/bin/phpstan analyse -c .superpowers/minimax/req-integracion/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos` → `[OK] No errors`.
- Pint: `vendor/bin/pint --test presets/modulos/requerimientos tests/Generador/Modulos/Requerimientos` → `passed`.
- No se tocan `.superpowers/minimax/req-integracion-chunk/{plan.md,pest.sh,humo.sh}`, los planes anteriores ni los
  tests de aceptación de este plan. Pint solo puede reordenar `use`.

## Tarea 1: cortar solo en `\n`, `. `, `? `, `! ` y probarlo con un texto real largo

Cambio: en `AnonimizadorHttp::bloques()` el separador pasa a ser exactamente `'/(?<=[.!?] )|(?<=\n)/u'`. Es un
espacio literal después del signo, no `\s`. Lo demás no cambia: se juntan oraciones hasta el tope, una oración de más
de `max_caracteres` lanza `oracion_sobre_tope` sin llamar al servicio, y el resultado se concatena en orden.

Test de aceptación: `tests/Generador/Modulos/Requerimientos/AnonimizadorTrozosTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Anonimizacion\AnonimizacionFallida;
use Hefesto\Modulos\Requerimientos\Anonimizacion\Anonimizador;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Facades\Http;
use Tests\Generador\Modulos\Requerimientos\Arranque;

beforeEach(function () {
    Arranque::preparar();
    config(['requerimientos.anonimizador' => [
        'url' => 'https://anon.test',
        'token' => 'Tk-'.str_repeat('a1B2c3D4e5', 4),
        'max_caracteres' => 500,
        'timeout' => 10,
    ]]);
    Http::preventStrayRequests();
    $this->trozos = [];
    // Imita al servicio real: 422 sobre 500 caracteres y marcadores <TIPO_n> para el RUT y el nombre.
    $this->servicioFalso = function (Request $r) {
        $texto = (string) $r->data()['texto'];
        $this->trozos[] = $texto;
        if (mb_strlen($texto) > 500) {
            return Http::response(['error' => 'entrada_invalida'], 422);
        }
        $salida = str_replace(['12.345.678-5', 'Juana Pérez'], ['<RUT_1>', '<PERSONA_1>'], $texto);

        return Http::response(['texto' => $salida, 'ref' => null, 'entidades' => [], 'expira_en_segundos' => 300], 200);
    };
    // 5 oraciones de relleno de 86 caracteres = 430; la oración con PII cruza el borde de 500.
    $relleno = 'Se revisa el conteo de puestos en la feria del sector norte con la jefatura de turno. ';
    $pii = 'La solicitud la firma Juana Pérez, RUT 12.345.678-5, jefa de Rentas, en nombre del departamento. ';
    $parrafo = str_repeat($relleno, 5).$pii;
    $this->texto = '';
    while (mb_strlen($this->texto) < 3000) {
        $this->texto .= $parrafo;
    }
    $this->texto .= "¿Quién revierte el bloqueo? La jefatura.\n¡Urgente! Fin del pedido.";
});

it('un texto de 3000 caracteres con RUT y nombre en el borde de un trozo nunca supera 500 ni los deja partidos o crudos', function () {
    Http::fake(['https://anon.test/*' => $this->servicioFalso]);

    $salida = app(Anonimizador::class)->anonimizar($this->texto);

    expect(mb_strlen($this->texto))->toBeGreaterThanOrEqual(3000)
        ->and(count($this->trozos))->toBeGreaterThan(5);
    foreach ($this->trozos as $trozo) {
        expect(mb_strlen($trozo))->toBeLessThanOrEqual(500)
            ->and(substr_count($trozo, '12.345'))->toBe(substr_count($trozo, '12.345.678-5'))
            ->and(substr_count($trozo, 'Juana'))->toBe(substr_count($trozo, 'Juana Pérez'));
    }
    expect($salida)->not->toContain('12.345.678-5')
        ->and($salida)->not->toContain('Juana Pérez')
        ->and($salida)->not->toContain('12.345')
        ->and(substr_count($salida, '<RUT_1>'))->toBe(substr_count($this->texto, '12.345.678-5'))
        ->and(substr_count($salida, '<PERSONA_1>'))->toBe(substr_count($this->texto, 'Juana Pérez'));
});

it('reensambla fiel: con un servicio que no cambia nada, la salida es idéntica byte a byte y los trozos suman el texto', function () {
    Http::fake(['https://anon.test/*' => function (Request $r) {
        $this->trozos[] = (string) $r->data()['texto'];

        return Http::response(['texto' => (string) $r->data()['texto'], 'entidades' => []], 200);
    }]);
    // Sin RUT: un eco que devolviera el RUT crudo dispararía (con razón) la guardia pii_residual del adaptador.
    $sinRut = str_replace('RUT 12.345.678-5', 'folio interno', $this->texto);

    $salida = app(Anonimizador::class)->anonimizar($sinRut);

    expect($salida)->toBe($sinRut)
        ->and(implode('', $this->trozos))->toBe($sinRut);
    foreach ($this->trozos as $trozo) {
        expect(mb_strlen($trozo))->toBeLessThanOrEqual(500)->toBeGreaterThan(0);
    }
});

it('una oración sola de más de 500 caracteres falla cerrado con oracion_sobre_tope sin llamar al servicio', function () {
    Http::fake();
    $larga = 'Contexto inicial. '.str_repeat('palabra ', 70).'con Juana Pérez al final. Cierre.';
    $codigo = null;

    try {
        app(Anonimizador::class)->anonimizar($larga);
    } catch (AnonimizacionFallida $e) {
        $codigo = $e->codigo;
        expect($e->getMessage())->not->toContain('Juana');
    }

    expect($codigo)->toBe('oracion_sobre_tope');
    Http::assertNothingSent();
});

it('solo corta en salto de línea o en ". ", "? ", "! ": nunca dentro de un RUT, un decimal ni tras un tabulador', function () {
    config(['requerimientos.anonimizador.max_caracteres' => 45]);
    // El falso registra cada trozo crudo y devuelve el RUT ya reemplazado (como el servicio real).
    Http::fake(['https://anon.test/*' => $this->servicioFalso]);

    app(Anonimizador::class)->anonimizar("El RUT 12.345.678-5 vale 3.5 puntos.\tSigue. ¿Listo? ¡Sí! Fin.\nOtra línea.");

    expect($this->trozos)->toBe([
        "El RUT 12.345.678-5 vale 3.5 puntos.\tSigue. ",
        "¿Listo? ¡Sí! Fin.\nOtra línea.",
    ]);
});

it('un tabulador después del punto no es punto de corte: la oración sigue entera y, si pasa el tope, falla cerrado', function () {
    config(['requerimientos.anonimizador.max_caracteres' => 5]);
    Http::fake();
    $codigo = null;

    try {
        // Con el corte viejo ([.!?]\s) esto se partía en "A.\t" y "B. C."; con la decisión nueva "A.\tB. " es una sola oración de 6.
        app(Anonimizador::class)->anonimizar("A.\tB. C.");
    } catch (AnonimizacionFallida $e) {
        $codigo = $e->codigo;
    }

    expect($codigo)->toBe('oracion_sobre_tope');
    Http::assertNothingSent();
});
```

Verificación:
- Antes del cambio: `verificar.sh req-integracion-chunk 1 --rojo 'bash .superpowers/minimax/req-integracion-chunk/pest.sh tests/Generador/Modulos/Requerimientos/AnonimizadorTrozosTest.php'`.
  El test del tabulador falla con el separador viejo, porque corta después del tabulador y no falla cerrado.
- Después: `bash .superpowers/minimax/req-integracion-chunk/pest.sh tests/Generador/Modulos/Requerimientos` → 0 fallos.
- PHPStan y Pint.

## Tarea 2: el puente sube una especificación real larga, y la prueba de humo con 3000 caracteres

Test de aceptación 1, el puente de punta a punta con el adaptador HTTP real y servicios falsos:
`tests/Generador/Modulos/Requerimientos/PuenteEspecificacionLargaTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Anonimizacion\Anonimizador;
use Hefesto\Modulos\Requerimientos\Anonimizacion\AnonimizadorHttp;
use Hefesto\Modulos\Requerimientos\GitHub\GitHubBridgeService;
use Illuminate\Http\Client\Request;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\Http;
use Tests\Generador\Modulos\Requerimientos\Arranque;
use Tests\Generador\Modulos\Requerimientos\Soporte\EscenarioGitHub;

beforeEach(function () {
    Arranque::preparar();
    Carbon::setTestNow('2026-11-26 10:00:00');
    $this->tenant = 'muni-a';
    EscenarioGitHub::tenant($this);
    $this->jefatura = EscenarioGitHub::usuario('jefatura');
    $oracion = 'Bloquear los puestos del sector norte que informó Juana Pérez, RUT 12.345.678-5, por ajuste de conteo. ';
    $this->req = EscenarioGitHub::aprobado(EscenarioGitHub::requerimiento([
        'solicitante_id' => $this->jefatura->id,
        'especificacion_json' => [
            'contexto' => str_repeat($oracion, 12),
            'reglas' => str_repeat('Si hay una venta activa se omite el puesto y se informa a la jefatura. ', 15),
        ],
    ]), $this->jefatura);
    EscenarioGitHub::configurar();
    config(['requerimientos.anonimizador' => [
        'url' => 'https://anon.test',
        'token' => 'Tk-'.str_repeat('a1B2c3D4e5', 4),
        'max_caracteres' => 500,
        'timeout' => 10,
    ]]);
    app()->forgetInstance(Anonimizador::class);
    app()->bind(Anonimizador::class, fn () => AnonimizadorHttp::desdeConfig());
    Http::preventStrayRequests();
});

afterEach(fn () => Carbon::setTestNow());

it('una especificación de varios miles de caracteres sube anonimizada, sin pedidos de más de 500 al anonimizador', function () {
    $trozos = [];
    // Primero el anonimizador (patrón de URL); después el GitHub falso, que atiende todo lo demás.
    Http::fake(['https://anon.test/*' => function (Request $r) use (&$trozos) {
        $texto = (string) $r->data()['texto'];
        $trozos[] = $texto;
        if (mb_strlen($texto) > 500) {
            return Http::response(['error' => 'entrada_invalida'], 422);
        }

        return Http::response([
            'texto' => str_replace(['12.345.678-5', 'Juana Pérez'], ['<RUT_1>', '<PERSONA_1>'], $texto),
            'ref' => null, 'entidades' => [], 'expira_en_segundos' => 300,
        ], 200);
    }]);
    $gh = EscenarioGitHub::github();

    app(GitHubBridgeService::class)->abrir($this->req->fresh());

    $doc = $gh['archivos'][EscenarioGitHub::rama($this->req).':docs/requerimientos/'.$this->req->codigo.'.md'];
    expect(mb_strlen(json_encode($this->req->especificacion_json, JSON_UNESCAPED_UNICODE)))->toBeGreaterThan(2000)
        ->and($doc)->toContain('<PERSONA_1>')
        ->and($doc)->toContain('<RUT_1>')
        ->and($doc)->not->toContain('Juana Pérez')
        ->and($doc)->not->toContain('12.345.678-5');
    foreach ($trozos as $trozo) {
        expect(mb_strlen($trozo))->toBeLessThanOrEqual(500);
    }
});
```

Test de aceptación 2, la prueba de humo contra el servicio real. Se salta solo cuando faltan las variables:
`tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTrozosTest.php`

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Anonimizacion\Anonimizador;
use Illuminate\Support\Facades\Http;
use Tests\Generador\Modulos\Requerimientos\Arranque;

beforeEach(function () {
    Arranque::preparar();
    $url = getenv('REQUERIMIENTOS_ANONIMIZADOR_HUMO_URL');
    $token = getenv('REQUERIMIENTOS_ANONIMIZADOR_HUMO_TOKEN');
    if (! is_string($url) || $url === '' || ! is_string($token) || $token === '') {
        $this->markTestSkipped('Sin anonimizador real: se corre con .superpowers/minimax/req-integracion-chunk/humo.sh');
    }
    config(['requerimientos.anonimizador' => ['url' => $url, 'token' => $token, 'max_caracteres' => 500, 'timeout' => 30]]);
    Http::allowStrayRequests();
});

it('el servicio real anonimiza un texto de 3000 caracteres troceado por oración', function () {
    $relleno = 'Se revisa el conteo de puestos en la feria del sector norte con la jefatura de turno. ';
    $pii = 'La solicitud la firma Juana Pérez, RUT 12.345.678-5, jefa de Rentas, en nombre del departamento. ';
    $texto = '';
    while (mb_strlen($texto) < 3000) {
        $texto .= str_repeat($relleno, 5).$pii;
    }

    $salida = app(Anonimizador::class)->anonimizar($texto);

    expect($salida)->not->toContain('12.345.678-5')
        ->and($salida)->not->toContain('Juana Pérez')
        ->and(preg_match_all('/<RUT_\d+>/', $salida))->toBe(substr_count($texto, '12.345.678-5'))
        // El servicio real marca «norte» (tras «sector») como DIRECCION: se compara el tramo anterior, verificado en vivo.
        ->and(substr_count($salida, 'Se revisa el conteo de puestos en la feria'))
        ->toBe(substr_count($texto, 'Se revisa el conteo de puestos en la feria'));
});
```

Verificación:
- `bash .superpowers/minimax/req-integracion-chunk/pest.sh tests/Generador/Modulos/Requerimientos` → 0 fallos, con los de humo saltados.
- `bash .superpowers/minimax/req-integracion-chunk/humo.sh` → `Tests: 1 passed`. Al terminar no queda el contenedor
  `req-integracion-chunk-humo` ni el archivo `humo.env`.
- PHPStan y Pint.

Si el servicio real responde distinto de lo que afirma el test de humo, **el test no se cambia**: se escribe
`bloqueo.md` con lo observado, sin token y sin el texto, y el arquitecto replanifica.

Verificación `final`, cada paso con `verificar.sh req-integracion-chunk final`:
- `bash .superpowers/minimax/req-integracion-chunk/pest.sh tests/Generador/Modulos/Requerimientos`
- `bash .superpowers/minimax/req-integracion-chunk/humo.sh`
- PHPStan y Pint
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`
- `docker stop req-integracion-mariadb-test req-integracion-pgsql-test`

## Fuera de alcance

- El cliente de data-py: tiene su propio plan, `req-datapy-chunk`, en `feature/req-datapy`.
- Cambiar el servicio `hefesto-anonimizador` o su tope.
- Push, PR y CI.

PLAN_LISTO
