# Plan: familias de `/metrics` sin intercalar (slug `observabilidad-fix`)

Rama `feature/observabilidad`, worktree `/home/cesar/ai-worktrees/hefesto-observabilidad`. Entidad Hefesto: nada
municipal. Corrección sobre el carril `observabilidad` ya aprobado localmente (HEAD `42502cd`). Solo se toca
`app/Support/Observability/Indicadores.php` y se agrega un test.

## Diagnóstico

- `app/Support/Observability/Indicadores.php:119-149` (`familiaLatidos`): las muestras de las dos familias de
  latido se acumulan en un solo arreglo `$series` **por latido** (`:132` edad, `:135-136` atraso) y las dos
  cabeceras se emiten juntas al principio (`:143-148`). La salida real con dos latidos marcados es:

```
# HELP hefesto_latido_edad_segundos Segundos desde la última marca del latido.
# TYPE hefesto_latido_edad_segundos gauge
# HELP hefesto_latido_atrasado Si el latido llegó tarde o nunca llegó.
# TYPE hefesto_latido_atrasado gauge
hefesto_latido_edad_segundos{nombre="programador"} 0
hefesto_latido_atrasado{nombre="programador"} 0
hefesto_latido_edad_segundos{nombre="respaldo"} 0
hefesto_latido_atrasado{nombre="respaldo"} 0
```

  El formato de exposición de Prometheus (y OpenMetrics, que lo vuelve error fatal) exige que todas las líneas de
  una familia vayan en un solo grupo: `# HELP` y `# TYPE` una vez, y a continuación sus muestras, sin otra
  familia en medio. Aquí `hefesto_latido_edad_segundos` reaparece después de `hefesto_latido_atrasado`, y con N
  latidos cada familia reaparece N veces. Ocurre incluso con un solo latido.
- Mismo método, segundo defecto: si ningún latido tiene marca (`$edad === null` en todos, `:131`), `$series` no
  queda vacío (trae los `atrasado`) y `:143-145` declara `hefesto_latido_edad_segundos` sin ninguna muestra.
  Una familia vacía no informa nada: no debe declararse.
- El resto de la salida ya cumple: `familiaUp` (`:42-50`), `familiaColas` (`:57-77`), `familiaFallidos`
  (`:84-111`) y `familiaHttp` (`:156-185`) emiten cada familia junta, y `Metrics::prometheus()`
  (`app/Support/Observability/Metrics.php:69-94`) también. El test nuevo lo comprueba sobre la respuesta entera
  de `/metrics` (`app/Http/Controllers/MetricasController.php:22` concatena ambos) para que no se rompa después.
- Los tests existentes no lo detectan: `tests/Feature/Observabilidad/EndpointDeMetricasTest.php:129-143` solo
  busca cadenas con `toContain`, sin mirar el orden. Ese archivo **no se toca** (el plan anterior lo compara con
  `cmp` contra su adjunto).
- Rojo confirmado por el arquitecto el 29-nov con el test adjunto sobre `42502cd`
  (`.superpowers/minimax/observabilidad-fix/rojo-arquitecto.log`): `Tests: 5 failed, 2 passed (16 assertions)`,
  salida 1. Los dos que pasan son el autotest del lector y «sin latidos configurados».

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es reordenar la salida de un método y extraer un ayudante
  privado de ocho líneas (Extract Method, un refactor, no un patrón). Hay una sola forma de emitir una familia
  gauge y dos usos; no hay variantes intercambiables que justifiquen Builder ni Strategy.

## Reglas para el constructor

- `S=$HOME/.claude/skills/minimax-con-arquitecto-claude/scripts`. Toda verificación se registra con
  `bash $S/verificar.sh observabilidad-fix <1|final> [--rojo] '<cmd>'`.
- El test de aceptación es el adjunto `.superpowers/minimax/observabilidad-fix/adjuntos/FormatoDeExposicionTest.php.txt`
  (idéntico al bloque de la Tarea 1). Se copia **literalmente** con `cp` y no se edita: la verificación final lo
  compara con `cmp`. Si crees que el test está mal, no lo cambies: escribe `bloqueo.md` y detente.
- Único archivo de código que se modifica: `app/Support/Observability/Indicadores.php`, y dentro de él solo
  `familiaLatidos()` más el ayudante nuevo. No se tocan los nombres de las métricas, sus textos de ayuda, las
  etiquetas ni los valores: solo el orden de las líneas y la omisión de la familia vacía.
- No se edita ningún otro test, ni `Metrics.php`, ni los adjuntos del slug `observabilidad`.
- Commit local con `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -- <rutas>`, mensaje en
  español con el porqué, sin atribución a IA. Nunca push ni PR. No leer `.env`.
- Lo pesado va por `~/bin/carga-segura <nombre> -- <cmd>` (ya incluido en los comandos).

## Tarea 1 — Cada familia de latido junta, y ninguna vacía

1. Copiar el test:
   `cp .superpowers/minimax/observabilidad-fix/adjuntos/FormatoDeExposicionTest.php.txt tests/Feature/Observabilidad/FormatoDeExposicionTest.php`

   Contenido (para el revisor; el constructor usa `cp`):

```php
<?php

declare(strict_types=1);

use App\Support\Observability\ContadoresHttp;
use App\Support\Observability\Indicadores;
use App\Support\Observability\Latido;
use App\Support\Observability\Metrics;
use Illuminate\Support\Carbon;
use Illuminate\Support\Facades\DB;

/*
 * El formato de exposición de Prometheus exige que cada familia vaya junta:
 * su `# HELP` y su `# TYPE` una sola vez, y después todas sus muestras, sin
 * otra familia en medio. Un recolector estricto (OpenMetrics) rechaza la
 * lectura entera si una familia reaparece después de otra.
 *
 * Estos tests leen la salida como la leería un recolector, no buscan cadenas.
 */

/**
 * Lee un texto de exposición y devuelve lo que un recolector vería.
 *
 * - `tramos`: la familia de cada tramo consecutivo de líneas, en orden. Si una
 *   familia figura dos veces, reapareció después de otra.
 * - `help` y `type`: cuántas veces se declaró cada familia.
 * - `muestras`: cuántas muestras trae cada familia.
 * - `sin_tipo`: muestras que llegaron antes del `# TYPE` de su familia.
 * - `ilegibles`: líneas que no son ni comentario de familia ni muestra.
 *
 * @return array{tramos: list<string>, help: array<string, int>, type: array<string, int>, muestras: array<string, int>, sin_tipo: list<string>, ilegibles: list<string>}
 */
function leerExposicionPrometheus(string $cuerpo): array
{
    $tramos = [];
    $help = [];
    $type = [];
    $tipos = [];
    $muestras = [];
    $sinTipo = [];
    $ilegibles = [];

    foreach (explode("\n", $cuerpo) as $linea) {
        if ($linea === '') {
            continue;
        }

        if (preg_match('/\A# (HELP|TYPE) ([a-zA-Z_:][a-zA-Z0-9_:]*) (.+)\z/', $linea, $partes) === 1) {
            $familia = $partes[2];

            if ($partes[1] === 'HELP') {
                $help[$familia] = ($help[$familia] ?? 0) + 1;
            } else {
                $type[$familia] = ($type[$familia] ?? 0) + 1;
                $tipos[$familia] = $partes[3];
            }
        } elseif (preg_match('/\A([a-zA-Z_:][a-zA-Z0-9_:]*)(\{[^}]*\})? \S+\z/', $linea, $partes) === 1) {
            $familia = $partes[1];

            // Las series de un histograma llevan sufijo y pertenecen a la familia base.
            if (preg_match('/\A(.+)_(bucket|sum|count)\z/', $familia, $base) === 1
                && in_array($tipos[$base[1]] ?? null, ['histogram', 'summary'], true)) {
                $familia = $base[1];
            }

            if (! isset($tipos[$familia])) {
                $sinTipo[] = $linea;
            }

            $muestras[$familia] = ($muestras[$familia] ?? 0) + 1;
        } else {
            $ilegibles[] = $linea;

            continue;
        }

        if ($tramos === [] || $tramos[count($tramos) - 1] !== $familia) {
            $tramos[] = $familia;
        }
    }

    return [
        'tramos' => $tramos,
        'help' => $help,
        'type' => $type,
        'muestras' => $muestras,
        'sin_tipo' => $sinTipo,
        'ilegibles' => $ilegibles,
    ];
}

/**
 * Las familias que aparecen en más de un tramo: las que reaparecen tras otra.
 *
 * @param  list<string>  $tramos
 * @return list<string>
 */
function familiasQueReaparecen(array $tramos): array
{
    return array_keys(array_filter(array_count_values($tramos), fn (int $veces): bool => $veces > 1));
}

beforeEach(function (): void {
    config()->set('database.connections.exposicion_memoria', [
        'driver' => 'sqlite',
        'database' => ':memory:',
        'prefix' => '',
        'foreign_key_constraints' => false,
    ]);
    config()->set('database.default', 'exposicion_memoria');
    config()->set('queue.failed.database', 'exposicion_memoria');
    config()->set('queue.failed.table', 'failed_jobs');
    DB::purge('exposicion_memoria');
    config()->set('cache.default', 'array');
    config()->set('queue.default', 'sync');
    config()->set('observability.metrics.cidrs', '127.0.0.1/32');
    config()->set('observability.metrics.token', null);
    config()->set('observability.metrics.colas', 'default,rebuilds');
    config()->set('observability.latidos', 'programador:5,respaldo:60');
    config()->set('observability.http_metrics', true);
    ContadoresHttp::reiniciar();
    Metrics::reset();
    Carbon::setTestNow('2026-11-29 10:00:00');
});

afterEach(function (): void {
    Metrics::reset();
    Carbon::setTestNow();
});

it('el lector de la prueba detecta una familia que reaparece tras otra', function (): void {
    $intercalado = implode("\n", [
        '# HELP a_edad Edad.',
        '# TYPE a_edad gauge',
        '# HELP a_atrasado Atraso.',
        '# TYPE a_atrasado gauge',
        'a_edad{nombre="x"} 1',
        'a_atrasado{nombre="x"} 0',
    ])."\n";

    $agrupado = implode("\n", [
        '# HELP a_edad Edad.',
        '# TYPE a_edad gauge',
        'a_edad{nombre="x"} 1',
        '# HELP a_duracion Duración.',
        '# TYPE a_duracion histogram',
        'a_duracion_bucket{le="+Inf"} 2',
        'a_duracion_sum 0.5',
        'a_duracion_count 2',
    ])."\n";

    expect(familiasQueReaparecen(leerExposicionPrometheus($intercalado)['tramos']))->toBe(['a_edad', 'a_atrasado'])
        ->and(familiasQueReaparecen(leerExposicionPrometheus($agrupado)['tramos']))->toBe([])
        ->and(leerExposicionPrometheus($agrupado)['tramos'])->toBe(['a_edad', 'a_duracion'])
        ->and(leerExposicionPrometheus("a_suelta 1\n")['sin_tipo'])->toBe(['a_suelta 1'])
        ->and(leerExposicionPrometheus("esto no es una muestra\n")['ilegibles'])->toBe(['esto no es una muestra']);
});

it('con varios latidos marcados, cada familia de latido va junta y una sola vez', function (): void {
    Latido::marcar('programador');
    Latido::marcar('respaldo');
    Carbon::setTestNow('2026-11-29 10:06:00');

    $cuerpo = Indicadores::prometheus();
    $lectura = leerExposicionPrometheus($cuerpo);

    expect(familiasQueReaparecen($lectura['tramos']))->toBe([])
        ->and($lectura['help']['hefesto_latido_edad_segundos'] ?? 0)->toBe(1)
        ->and($lectura['type']['hefesto_latido_edad_segundos'] ?? 0)->toBe(1)
        ->and($lectura['help']['hefesto_latido_atrasado'] ?? 0)->toBe(1)
        ->and($lectura['type']['hefesto_latido_atrasado'] ?? 0)->toBe(1)
        ->and($lectura['muestras']['hefesto_latido_edad_segundos'] ?? 0)->toBe(2)
        ->and($lectura['muestras']['hefesto_latido_atrasado'] ?? 0)->toBe(2)
        ->and($cuerpo)->toContain('hefesto_latido_edad_segundos{nombre="programador"} 360')
        ->and($cuerpo)->toContain('hefesto_latido_edad_segundos{nombre="respaldo"} 360')
        ->and($cuerpo)->toContain('hefesto_latido_atrasado{nombre="programador"} 1')
        ->and($cuerpo)->toContain('hefesto_latido_atrasado{nombre="respaldo"} 0');
});

it('las muestras de cada familia de latido siguen inmediatamente a su TYPE', function (): void {
    Latido::marcar('programador');
    Latido::marcar('respaldo');

    $lineas = explode("\n", Indicadores::prometheus());
    $edad = array_search('# TYPE hefesto_latido_edad_segundos gauge', $lineas, true);
    $atrasado = array_search('# TYPE hefesto_latido_atrasado gauge', $lineas, true);

    expect($edad)->toBeInt()
        ->and($atrasado)->toBeInt()
        ->and(array_slice($lineas, (int) $edad - 1, 4))->toBe([
            '# HELP hefesto_latido_edad_segundos Segundos desde la última marca del latido.',
            '# TYPE hefesto_latido_edad_segundos gauge',
            'hefesto_latido_edad_segundos{nombre="programador"} 0',
            'hefesto_latido_edad_segundos{nombre="respaldo"} 0',
        ])
        ->and(array_slice($lineas, (int) $atrasado - 1, 4))->toBe([
            '# HELP hefesto_latido_atrasado Si el latido llegó tarde o nunca llegó.',
            '# TYPE hefesto_latido_atrasado gauge',
            'hefesto_latido_atrasado{nombre="programador"} 0',
            'hefesto_latido_atrasado{nombre="respaldo"} 0',
        ]);
});

it('con un latido marcado y otro nunca visto, la edad trae solo al marcado y el atraso a los dos', function (): void {
    Latido::marcar('respaldo');

    $cuerpo = Indicadores::prometheus();
    $lectura = leerExposicionPrometheus($cuerpo);

    expect(familiasQueReaparecen($lectura['tramos']))->toBe([])
        ->and($lectura['muestras']['hefesto_latido_edad_segundos'] ?? 0)->toBe(1)
        ->and($lectura['muestras']['hefesto_latido_atrasado'] ?? 0)->toBe(2)
        ->and($cuerpo)->not->toContain('hefesto_latido_edad_segundos{nombre="programador"}')
        ->and($cuerpo)->toContain('hefesto_latido_atrasado{nombre="programador"} 1')
        ->and($cuerpo)->toContain('hefesto_latido_atrasado{nombre="respaldo"} 0');
});

it('sin ningún latido marcado no se declara la familia de edad, y la de atraso sí', function (): void {
    $cuerpo = Indicadores::prometheus();
    $lectura = leerExposicionPrometheus($cuerpo);

    expect($cuerpo)->not->toContain('hefesto_latido_edad_segundos')
        ->and(familiasQueReaparecen($lectura['tramos']))->toBe([])
        ->and($lectura['help']['hefesto_latido_atrasado'] ?? 0)->toBe(1)
        ->and($lectura['type']['hefesto_latido_atrasado'] ?? 0)->toBe(1)
        ->and($lectura['muestras']['hefesto_latido_atrasado'] ?? 0)->toBe(2);
});

it('sin latidos configurados no se publica ninguna familia de latido', function (): void {
    config()->set('observability.latidos', '');

    expect(Indicadores::prometheus())->not->toContain('hefesto_latido');
});

it('la respuesta entera de /metrics no repite ni intercala ninguna familia', function (): void {
    Latido::marcar('programador');
    Latido::marcar('respaldo');
    Carbon::setTestNow('2026-11-29 10:06:00');
    ContadoresHttp::registrar(200, 0.05);
    ContadoresHttp::registrar(500, 0.3);
    Metrics::recordHealth('database', 'ok');
    Metrics::recordHttp('GET', 'api.v1.estado', 200, 0.02);
    Metrics::recordHttp('POST', 'api.v1.estado', 422, 0.04);

    $cuerpo = (string) test()->withServerVariables(['REMOTE_ADDR' => '127.0.0.1'])
        ->get('/metrics')
        ->assertOk()
        ->getContent();
    $lectura = leerExposicionPrometheus($cuerpo);

    expect($lectura['ilegibles'])->toBe([])
        ->and($lectura['sin_tipo'])->toBe([])
        ->and(familiasQueReaparecen($lectura['tramos']))->toBe([])
        ->and(array_filter($lectura['help'], fn (int $veces): bool => $veces !== 1))->toBe([])
        ->and(array_filter($lectura['type'], fn (int $veces): bool => $veces !== 1))->toBe([])
        ->and(array_keys($lectura['help']))->toBe(array_keys($lectura['type']))
        ->and($lectura['tramos'])->toContain('hefesto_process_info')
        ->and($lectura['tramos'])->toContain('hefesto_health_checks_total')
        ->and($lectura['tramos'])->toContain('hefesto_http_requests_total')
        ->and($lectura['tramos'])->toContain('hefesto_http_request_duration_seconds')
        ->and($lectura['tramos'])->toContain('hefesto_up')
        ->and($lectura['tramos'])->toContain('hefesto_cola_pendientes')
        ->and($lectura['tramos'])->toContain('hefesto_latido_edad_segundos')
        ->and($lectura['tramos'])->toContain('hefesto_latido_atrasado')
        ->and($lectura['tramos'])->toContain('hefesto_http_peticiones_total')
        ->and($lectura['tramos'])->toContain('hefesto_http_duracion_segundos');
});
```

2. Rojo:
   `bash $S/verificar.sh observabilidad-fix 1 --rojo '~/bin/carga-segura obsfix-t1 -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Observabilidad/FormatoDeExposicionTest.php'`
   Salida esperada del comando: `Tests:    5 failed, 2 passed (16 assertions)`, código 1 (con `--rojo`,
   `verificar.sh` sale 0).

3. En `app/Support/Observability/Indicadores.php`, reemplazar el método `familiaLatidos()` completo (con su
   PHPDoc, líneas 113-149) por lo siguiente, que ya pasa Pint dentro del archivo:

```php
    /**
     * La prueba de vida de cada trabajo programado: qué tan viejo es el último
     * latido y si llegó tarde.
     *
     * Son dos familias, y cada una va entera antes de la otra: el formato de
     * exposición no admite que una familia reaparezca después de otra, así que
     * las muestras se juntan por familia y no por latido.
     *
     * @return list<string>
     */
    private static function familiaLatidos(): array
    {
        $edades = [];
        $atrasados = [];

        foreach (Latido::esperados() as $nombre => $minutos) {
            try {
                $edad = Latido::edadEnSegundos($nombre);
            } catch (Throwable) {
                // Sin caché no hay edad: se omite ese latido.
                continue;
            }

            if ($edad !== null) {
                $edades[] = 'hefesto_latido_edad_segundos{nombre="'.$nombre.'"} '.$edad;
            }

            $atrasados[] = 'hefesto_latido_atrasado{nombre="'.$nombre.'"} '
                .($edad === null || $edad > $minutos * 60 ? '1' : '0');
        }

        return array_merge(
            self::familiaGauge(
                'hefesto_latido_edad_segundos',
                'Segundos desde la última marca del latido.',
                $edades,
            ),
            self::familiaGauge(
                'hefesto_latido_atrasado',
                'Si el latido llegó tarde o nunca llegó.',
                $atrasados,
            ),
        );
    }

    /**
     * Una familia gauge completa: su HELP, su TYPE y sus muestras, juntas.
     * Sin muestras no se declara nada: una familia vacía no informa.
     *
     * @param  list<string>  $muestras
     * @return list<string>
     */
    private static function familiaGauge(string $nombre, string $ayuda, array $muestras): array
    {
        if ($muestras === []) {
            return [];
        }

        return array_merge([
            '# HELP '.$nombre.' '.$ayuda,
            '# TYPE '.$nombre.' gauge',
        ], $muestras);
    }
```

   Nada más cambia en el archivo. `prometheus()` (`:24-35`) sigue llamando a `self::familiaLatidos()`.

4. Verde:
   `bash $S/verificar.sh observabilidad-fix 1 '~/bin/carga-segura obsfix-t1 -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Observabilidad'`
   Salida esperada: todos los tests del directorio en verde (`Tests:` sin `failed`), con los 7 de
   `FormatoDeExposicionTest` incluidos, código 0. `EndpointDeMetricasTest` debe seguir pasando sin tocarlo.

5. Commit de la tarea (un solo commit con las dos rutas):
   `git -c core.fsmonitor=false add -- tests/Feature/Observabilidad/FormatoDeExposicionTest.php` y luego
   `git -c core.fsmonitor=false -c core.hooksPath=/dev/null commit --only -m "<mensaje en español>" -- app/Support/Observability/Indicadores.php tests/Feature/Observabilidad/FormatoDeExposicionTest.php`

Criterios de aceptación:
- En la salida de `Indicadores::prometheus()` y de `GET /metrics`, ninguna familia reaparece después de otra y
  cada `# HELP`/`# TYPE` figura exactamente una vez.
- `hefesto_latido_edad_segundos` no se declara cuando ningún latido tiene marca; `hefesto_latido_atrasado` sí,
  con una muestra por latido esperado. Sin latidos configurados no se publica ninguna de las dos.
- El `git diff` de la tarea toca solo las dos rutas del commit.

## Verificación final

Todas con `bash $S/verificar.sh observabilidad-fix final '<cmd>'`, salida esperada código 0 en cada una:

1. `~/bin/carga-segura obsfix-final -- php -d memory_limit=1G vendor/bin/pest tests/Feature/Observabilidad tests/Generador/ObservabilidadViajaAlProyectoTest.php tests/Feature/SondasDeOrquestacionTest.php tests/Feature/EnvExampleCompletoTest.php`
   — todo en verde.
2. `~/bin/carga-segura obsfix-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress`
   — PHPStan nivel 8 **completo** (sin rutas): `[OK] No errors`. Si aparece un error en un archivo que esta
   rama no tocó, no lo arregles: déjalo en `reporte.md` con archivo:línea.
3. `./vendor/bin/pint --test app/Support/Observability/Indicadores.php tests/Feature/Observabilidad/FormatoDeExposicionTest.php`
   — `{"tool":"pint","result":"passed"}` o `PASS`.
4. `cmp .superpowers/minimax/observabilidad-fix/adjuntos/FormatoDeExposicionTest.php.txt tests/Feature/Observabilidad/FormatoDeExposicionTest.php`
   — sin salida.
5. `bash -c 'for f in LatidoTest SmokeTest ContadoresHttpTest EndpointDeMetricasTest; do cmp .superpowers/minimax/observabilidad/adjuntos/$f.php.txt tests/Feature/Observabilidad/$f.php || exit 1; done'`
   — sin salida: los tests del carril anterior siguen intactos.
6. `~/bin/carga-segura obsfix-fuzzer -- red-team-fuzzer .`
7. `~/bin/carga-segura obsfix-upd -- universal-pattern-detector --with-semgrep .`

## Fuera de alcance

- Cambiar nombres, textos de ayuda, etiquetas o valores de cualquier métrica; agregar métricas nuevas.
- `Metrics.php` (su histograma publica solo `_count` y `_sum`, sin `_bucket`: es anterior a esta rama y
  `/api/observability/metrics` depende de él), `MetricasController.php`, `SoloRedDeMetricas.php`, `Latido.php`,
  `ContadoresHttp.php`, `config/`, `routes/`, `bootstrap/`.
- Emitir `# EOF` o cambiar el `Content-Type` a OpenMetrics: `/metrics` sigue siendo texto Prometheus 0.0.4.
- Los tests existentes y los adjuntos del slug `observabilidad`.
- Todo lo de infra-contabo (scrape, alertas), `generador/`, `presets/`, documentación y CHANGELOG (la entrada
  del carril ya describe `/metrics`; el orden de las líneas no cambia el contrato).
- PHPStan: la única corrida completa registrada es la del constructor del carril anterior
  (`.superpowers/minimax/observabilidad/verificacion.txt`, entrada `obs-phpstan-full`, 29-nov 07:19, posterior
  al último commit `42502cd`): `[OK] No errors`, salida 0. El arquitecto lanzó la suya el 29-nov y quedó en la
  fila de `carga-segura` (Xeon saturado tras el reinicio de las 12:25); por eso la corrida completa es el paso 2
  obligatorio de la verificación final. Arreglar errores de archivos que esta rama no tocó queda fuera.

Crítica del plan: el reparto de roles vigente pide que la haga Antigravity, pero la skill solo integra DeepSeek;
se sella con la crítica que la skill tenga disponible (si no hay saldo o clave, con AVISO).

PLAN_LISTO
