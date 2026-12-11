# Plan `req-integracion-anon`: contrato real del anonimizador y README del módulo

Rama `feature/req-integracion` (HEAD 33c55df, `req-integracion` aprobado). Worktree `/home/cesar/ai-worktrees/hefesto-req-integracion`.
Todo local: **sin push, sin PR, sin lanzar CI**.

## Diagnóstico

Contrato real de `hefesto-anonimizador`, leído en `/home/cesar/Dev/personal/hefesto-anonimizador/anonimizador/app.py`
(commit 92ba07b) y capturado en vivo el 27-nov con la imagen `hefesto-anonimizador:local` y un token efímero:
- `POST /anonimizar` (`app.py:212`) exige `Authorization: Bearer <token>` comparado byte a byte con
  `hmac.compare_digest` (`app.py:155,174-177`). El servicio recorta el token que lee (`config.py:79`), así que un salto
  de línea final no lo cambia.
- El cuerpo es `{"texto": str}` y nada más: `extra="forbid", strict=True` (`app.py:161-163`). Exige entre 1 y
  `max_caracteres` caracteres, con 500 por defecto (`config.py:56`). El servidor lo puede cambiar con
  `ANONIMIZADOR_MAX_CARACTERES` (`config.py:104`).
- Respuesta 200 (`app.py:230-237`): `{"texto": str, "ref": str|null, "entidades": {TIPO: int}, "expira_en_segundos": int}`.
  Los marcadores tienen la forma `<TIPO_n>`. Capturado en vivo:
  - Entrada `Escribir a juana.perez@graneros.cl o al +56 9 8765 4321, RUT 12.345.678-5, de Juana Pérez.`
  - Salida `{"texto":"Escribir a <EMAIL_1> o al <FONO_1>, RUT <RUT_1>, de <PERSONA_1>.","ref":"…","entidades":{"EMAIL":1,"FONO":1,"RUT":1,"PERSONA":1},"expira_en_segundos":300}`.
  - Sin PII: `{"texto":"Bloquear 8 puestos en El Molino por ajuste de conteo.","ref":null,"entidades":{},"expira_en_segundos":300}`.
- Errores en vivo: token malo → `401 {"error":"no_autorizado"}`. Campo extra o texto de 501 caracteres →
  `422 {"error":"entrada_invalida"}`. Por código: motor fallido o no listo → `503 {"error":"anonimizacion_fallida"}`
  (`app.py:215-224`), cuerpo grande → `413`, excepción → `500 {"error":"error_interno"}`.

`AnonimizadorHttp` (`presets/modulos/requerimientos/src/Anonimizacion/AnonimizadorHttp.php`) ya habla ese contrato:
ruta, Bearer, `{"texto"}` sin extras, tope de 500 medido con `mb_strlen` (son code points, como `len` en Python) y
validación de `texto`/`entidades`. Ignora `ref` y `expira_en_segundos`, que está bien porque no restituimos. Tiene
tres diferencias:
1. El token no se recorta. Un `.env` con espacio o salto de línea final daría siempre 401, mientras el servicio
   recorta el suyo.
2. 401 y 422 se reportan como `anonimizador_no_disponible`. Así el operador no distingue un token equivocado ni un
   tope del servidor menor que el del cliente.
3. El README del módulo no documenta `REQUERIMIENTOS_ANONIMIZADOR_URL`, `REQUERIMIENTOS_ANONIMIZADOR_TOKEN`, el
   fallo cerrado ni `--motivo-lote` (observación de la revisión de `req-integracion`).

Entorno verificado antes de sellar:
- `bash .superpowers/minimax/req-integracion-anon/pest.sh tests/Generador/Modulos/Requerimientos` corre la suite,
  que da 146 pasados en HEAD.
- `bash .superpowers/minimax/req-integracion-anon/humo.sh` levanta el anonimizador real en 127.0.0.1:18089 con
  token efímero, escribe `humo.env` (0600), corre `AnonimizadorHumoTest.php` y siempre detiene el contenedor y
  borra el token y `humo.env`. Probado: arranca, `/salud` responde 200 y la limpieza funciona.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No.** Son ajustes de contrato en un adaptador existente y documentación.

## Reglas comunes

- Verificación con `bash ~/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh req-integracion-anon <N> '<comando>'`.
  Commit local por tarea con `git commit --only -- <rutas>`, en Conventional Commits y en español, sin atribución.
- PHPStan: `vendor/bin/phpstan analyse -c .superpowers/minimax/req-integracion/phpstan-modulo.neon --memory-limit=2G --no-progress presets/modulos/requerimientos` → `[OK] No errors`.
- Pint: `vendor/bin/pint --test presets/modulos/requerimientos tests/Generador/Modulos/Requerimientos` → `passed`.
- No se tocan `.superpowers/minimax/req-integracion-anon/{plan.md,pest.sh,humo.sh}`, `.superpowers/minimax/req-integracion/*`
  ni los tests de aceptación de este plan. Pint puede reordenar `use`.
- Ningún mensaje cita el texto ni el token. El token de `humo.sh` es efímero y nunca se imprime.

## Tarea 1: el adaptador calza el contrato real, con test de contrato sobre respuestas reales

Cambios en `AnonimizadorHttp`:
- `desdeConfig()`: si el token es string, se recorta con `trim()` **antes** de comprobar el largo mínimo de 32.
- `pedir()`: 401 → `AnonimizacionFallida('anonimizador_no_autorizado')`; 422 → `AnonimizacionFallida('entrada_rechazada')`;
  cualquier otro estado distinto de 200 → `anonimizador_no_disponible`. El resto no cambia.
- `AnonimizacionFallida`: el docblock agrega los códigos `anonimizador_no_autorizado` y `entrada_rechazada`.

Fixtures nuevos en `tests/Generador/Modulos/Requerimientos/fixtures/anonimizador/`, con este contenido exacto. Son
respuestas del servicio real del 27-nov, salvo `ref`, que se reemplazó por un valor ficticio, y el 503, que sale del
código (`app.py:224`):
- `anonimizar-200-con-pii.json`:
  `{"texto":"Escribir a <EMAIL_1> o al <FONO_1>, RUT <RUT_1>, de <PERSONA_1>.","ref":"ref-ficticia-de-prueba","entidades":{"EMAIL":1,"FONO":1,"RUT":1,"PERSONA":1},"expira_en_segundos":300}`
- `anonimizar-200-sin-pii.json`:
  `{"texto":"Bloquear 8 puestos en El Molino por ajuste de conteo.","ref":null,"entidades":{},"expira_en_segundos":300}`
- `error-401.json`: `{"error":"no_autorizado"}`
- `error-422.json`: `{"error":"entrada_invalida"}`
- `error-503.json`: `{"error":"anonimizacion_fallida"}`

Test de aceptación: `tests/Generador/Modulos/Requerimientos/AnonimizadorContratoTest.php`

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
    $this->token = 'Tk-'.str_repeat('a1B2c3D4e5', 4);
    config(['requerimientos.anonimizador' => [
        'url' => 'https://anon.test',
        'token' => $this->token,
        'max_caracteres' => null,
        'timeout' => 10,
    ]]);
    Http::preventStrayRequests();
    $this->fixture = fn (string $nombre): string => (string) file_get_contents(__DIR__.'/fixtures/anonimizador/'.$nombre);
});

it('habla el contrato real de POST /anonimizar: solo texto en el cuerpo, Bearer exacto y JSON', function () {
    Http::fake(['https://anon.test/anonimizar' => Http::response(
        ($this->fixture)('anonimizar-200-con-pii.json'), 200, ['Content-Type' => 'application/json'],
    )]);

    $salida = app(Anonimizador::class)->anonimizar(
        'Escribir a juana.perez@graneros.cl o al +56 9 8765 4321, RUT 12.345.678-5, de Juana Pérez.',
    );

    expect($salida)->toBe('Escribir a <EMAIL_1> o al <FONO_1>, RUT <RUT_1>, de <PERSONA_1>.');
    Http::assertSentCount(1);
    Http::assertSent(fn (Request $r) => $r->method() === 'POST'
        && $r->url() === 'https://anon.test/anonimizar'
        && $r->header('Authorization') === ['Bearer '.$this->token]
        && str_starts_with($r->header('Content-Type')[0] ?? '', 'application/json')
        && array_keys($r->data()) === ['texto']);
});

it('acepta la respuesta real sin entidades (entidades vacío y ref nulo)', function () {
    Http::fake(['https://anon.test/anonimizar' => Http::response(
        ($this->fixture)('anonimizar-200-sin-pii.json'), 200, ['Content-Type' => 'application/json'],
    )]);

    expect(app(Anonimizador::class)->anonimizar('Bloquear 8 puestos en El Molino por ajuste de conteo.'))
        ->toBe('Bloquear 8 puestos en El Molino por ajuste de conteo.');
});

it('traduce los errores reales del servicio a códigos fijos', function () {
    $casos = [
        ['anonimizador_no_autorizado', 401, 'error-401.json'],
        ['entrada_rechazada', 422, 'error-422.json'],
        ['anonimizador_no_disponible', 503, 'error-503.json'],
    ];
    $actual = null;
    Http::fake(function () use (&$actual) {
        return Http::response(($this->fixture)($actual[2]), $actual[1], ['Content-Type' => 'application/json']);
    });

    foreach ($casos as $caso) {
        $actual = $caso;
        $codigo = null;
        try {
            app(Anonimizador::class)->anonimizar('Texto con Juana Pérez.');
        } catch (AnonimizacionFallida $e) {
            $codigo = $e->codigo;
            expect($e->getMessage())->not->toContain('Juana')->not->toContain($this->token);
        }
        expect($codigo)->toBe($caso[0]);
    }
});

it('recorta el token igual que el servicio: un salto de línea final no lo cambia', function () {
    config(['requerimientos.anonimizador.token' => $this->token."\n"]);
    Http::fake(['https://anon.test/anonimizar' => Http::response(
        ($this->fixture)('anonimizar-200-sin-pii.json'), 200, ['Content-Type' => 'application/json'],
    )]);

    app(Anonimizador::class)->anonimizar('Bloquear 8 puestos en El Molino por ajuste de conteo.');

    Http::assertSent(fn (Request $r) => $r->header('Authorization') === ['Bearer '.$this->token]);
});

it('sin tope configurado usa el del servicio (500) y ningún pedido lo pasa', function () {
    $vistos = [];
    Http::fake(function (Request $r) use (&$vistos) {
        $vistos[] = (string) $r->data()['texto'];

        return Http::response(['texto' => (string) $r->data()['texto'], 'entidades' => []], 200);
    });
    $oracion = str_repeat('Áreas de atención ñandú. ', 8);
    $texto = $oracion.$oracion.$oracion;

    expect(app(Anonimizador::class)->anonimizar($texto))->toBe($texto)
        ->and(count($vistos))->toBeGreaterThan(1);
    foreach ($vistos as $parte) {
        expect(mb_strlen($parte))->toBeLessThanOrEqual(500)->toBeGreaterThan(0);
    }
});
```

Verificación: `bash .superpowers/minimax/req-integracion-anon/pest.sh tests/Generador/Modulos/Requerimientos` → 0 fallos.
Además PHPStan y Pint.

## Tarea 2: prueba de humo contra el anonimizador real

Test nuevo `tests/Generador/Modulos/Requerimientos/AnonimizadorHumoTest.php`. Se salta solo, con motivo, cuando faltan
las variables, así que en la suite normal y en CI queda como `skipped`:

```php
<?php

declare(strict_types=1);

use Hefesto\Modulos\Requerimientos\Anonimizacion\AnonimizacionFallida;
use Hefesto\Modulos\Requerimientos\Anonimizacion\Anonimizador;
use Illuminate\Support\Facades\Http;
use Tests\Generador\Modulos\Requerimientos\Arranque;

beforeEach(function () {
    Arranque::preparar();
    $url = getenv('REQUERIMIENTOS_ANONIMIZADOR_HUMO_URL');
    $token = getenv('REQUERIMIENTOS_ANONIMIZADOR_HUMO_TOKEN');
    if (! is_string($url) || $url === '' || ! is_string($token) || $token === '') {
        $this->markTestSkipped('Sin anonimizador real: se corre con .superpowers/minimax/req-integracion-anon/humo.sh');
    }
    config(['requerimientos.anonimizador' => ['url' => $url, 'token' => $token, 'max_caracteres' => 500, 'timeout' => 30]]);
    Http::allowStrayRequests();
    $this->pii = ['juana.perez@graneros.cl', '+56 9 8765 4321', '12.345.678-5', 'Juana Pérez'];
});

it('el anonimizador real reemplaza correo, teléfono, RUT y nombre por marcadores', function () {
    $salida = app(Anonimizador::class)->anonimizar(
        'Escribir a juana.perez@graneros.cl o al +56 9 8765 4321, RUT 12.345.678-5, de Juana Pérez.',
    );

    foreach ($this->pii as $dato) {
        expect($salida)->not->toContain($dato);
    }
    expect($salida)->toMatch('/<EMAIL_\d+>/')
        ->and($salida)->toMatch('/<FONO_\d+>/')
        ->and($salida)->toMatch('/<RUT_\d+>/')
        ->and($salida)->toMatch('/<PERSONA_\d+>/');
});

it('un texto de varias oraciones que pasa el tope vuelve completo y sin PII', function () {
    $oracion = 'La jefatura de Rentas pide bloquear el puesto de Juana Pérez, RUT 12.345.678-5, '
        .'por un ajuste de conteo informado por juana.perez@graneros.cl y confirmado al +56 9 8765 4321. ';
    $salida = app(Anonimizador::class)->anonimizar(str_repeat($oracion, 5));

    foreach ($this->pii as $dato) {
        expect($salida)->not->toContain($dato);
    }
    expect(substr_count($salida, 'por un ajuste de conteo informado por'))->toBe(5);
});

it('con un token equivocado el adaptador falla con anonimizador_no_autorizado', function () {
    config(['requerimientos.anonimizador.token' => str_repeat('x', 48)]);
    $codigo = null;

    try {
        app(Anonimizador::class)->anonimizar('Juana Pérez');
    } catch (AnonimizacionFallida $e) {
        $codigo = $e->codigo;
    }

    expect($codigo)->toBe('anonimizador_no_autorizado');
});
```

Verificación:
- `bash .superpowers/minimax/req-integracion-anon/humo.sh` → `Tests: 3 passed`, con el anonimizador real.
  Al terminar no queda el contenedor `req-integracion-anon-humo` ni el archivo `humo.env`.
- `bash .superpowers/minimax/req-integracion-anon/pest.sh tests/Generador/Modulos/Requerimientos` → 0 fallos, con los 3 de humo saltados.
- PHPStan y Pint.

Si el anonimizador real devuelve algo distinto a lo que afirma el test (por ejemplo, no detecta el nombre), **no se
cambia el test**: se escribe `bloqueo.md` con la respuesta observada, sin el token, y el arquitecto replanifica.

## Tarea 3: README del módulo

En `presets/modulos/requerimientos/README.md` se agrega la sección `## Anonimizador (obligatorio para el puente GitHub)`, que cubre:
- Variables `REQUERIMIENTOS_ANONIMIZADOR_URL`, que es la URL base del servicio interno sin usuario ni clave (http o
  https), y `REQUERIMIENTOS_ANONIMIZADOR_TOKEN`, que es el secreto compartido de 32 caracteres o más, el mismo de
  `ANONIMIZADOR_TOKEN` del servicio, y va solo en `.env`.
- Contrato: `POST <url>/anonimizar` con `{"texto"}` y Bearer. El texto se parte por oraciones, con a lo más
  `max_caracteres` caracteres (500) por pedido. Ese tope debe ser menor o igual al `ANONIMIZADOR_MAX_CARACTERES` del servicio.
- **Falla cerrado.** Sin anonimizador configurado, o si el anonimizador falla, no se sube nada a GitHub y queda el evento
  `github_anonimizacion_fallida` en la bitácora, con el código en el motivo. El job reintenta.
- Tabla de códigos: `anonimizador_no_configurado`, `anonimizador_no_autorizado`, `entrada_rechazada`,
  `anonimizador_no_disponible`, `respuesta_invalida`, `oracion_sobre_tope` y `pii_residual`, cada uno con su causa
  y qué revisar.
- Qué pasa por el anonimizador: descripción, especificación, borrador `.tsp`, preguntas y respuestas. Los encabezados no.
- En la sección del comando `requerimientos:sincronizar-trazas`, la opción `--lote` (exige `--requerimiento`; vale
  también después del despliegue; repetirla es idempotente) y `--motivo-lote` (obligatorio para reemplazar un lote ya
  fijado, con un mínimo de 10 caracteres, y queda como `lote_reemplazado` en la bitácora), con un ejemplo de cada una.

Test de aceptación: `tests/Generador/Modulos/Requerimientos/ReadmeModuloTest.php`

```php
<?php

declare(strict_types=1);

it('el README documenta el anonimizador, su fallo cerrado y las opciones de lote', function () {
    $readme = (string) file_get_contents(dirname(__DIR__, 4).'/presets/modulos/requerimientos/README.md');

    foreach ([
        '## Anonimizador (obligatorio para el puente GitHub)',
        'REQUERIMIENTOS_ANONIMIZADOR_URL',
        'REQUERIMIENTOS_ANONIMIZADOR_TOKEN',
        'ANONIMIZADOR_MAX_CARACTERES',
        'github_anonimizacion_fallida',
        'anonimizador_no_configurado',
        'anonimizador_no_autorizado',
        'entrada_rechazada',
        'pii_residual',
        '--motivo-lote',
        'lote_reemplazado',
    ] as $texto) {
        expect($readme)->toContain($texto);
    }
    expect(mb_strtolower($readme))->toContain('falla cerrado');
});
```

Verificación: `bash .superpowers/minimax/req-integracion-anon/pest.sh tests/Generador/Modulos/Requerimientos` → 0 fallos.

Verificación `final`, cada paso con `verificar.sh req-integracion-anon final`:
- `bash .superpowers/minimax/req-integracion-anon/pest.sh tests/Generador/Modulos/Requerimientos`
- `bash .superpowers/minimax/req-integracion-anon/humo.sh`
- PHPStan y Pint
- `red-team-fuzzer .`
- `universal-pattern-detector --with-semgrep .`
- `docker stop req-integracion-mariadb-test req-integracion-pgsql-test`

## Fuera de alcance

- `/restituir` y `/embeber` del anonimizador. No usamos `ref`.
- Cambiar el servicio `hefesto-anonimizador`.
- Push, PR y CI.

PLAN_LISTO
