# graduar-g5-endurece — volcados que no se truncan en silencio y Docker solo local

Rama `feature/graduar-g5` (worktree `/home/cesar/ai-worktrees/hefesto-graduar-g5`). Base: el carril `graduar-g5`
APROBADO; HEAD al escribir este plan `757440ca` (más el commit de este plan). No se hace push.

Objetivo: cerrar dos defectos conocidos del corte con datos reales antes del PR:

1. Un volcado escrito a medias (disco lleno, escritura corta, fflush que falla) hoy se da por bueno, se le saca la
   huella, se cifra y desplegar lo restauraría truncado.
2. La comprobación de que la base de paso es efímera (`docker inspect`) hereda `DOCKER_HOST`/`DOCKER_CONTEXT`/TLS del
   entorno: puede inspeccionar un contenedor de OTRO daemon (que sí es efímero) mientras los datos reales van al
   `127.0.0.1` de este host, donde puede haber una base persistente. Es decir, la guarda de §6.3 («volcados reales solo
   en el host de corte») se puede saltar sin que nadie lo note.

## Diagnóstico

- `generador/Graduar/Datos/MariaDb/VolcadorMariaDbDump.php:71-75`: el callback de `Process::run()` hace
  `fwrite($manija, $datos);` (línea 73) e ignora el resultado. Si escribe menos bytes o `false`, el proceso sigue, el
  temporal queda truncado, `:91` lo renombra a `volcado.dump` y `:96` lo deja en 0600 como si estuviera completo.
- `VolcadorMariaDbDump.php:77` y `:82`: `fclose($manija)` sin comprobar; nunca hay `fflush`. Un error al vaciar el
  búfer al cerrar también pasa en silencio.
- `VolcadorMariaDbDump.php:76-81`: el `catch (Throwable)` traduce todo a `NO_SE_PUDO` («no se pudo ejecutar
  mariadb-dump: instalar mariadb-client…»), que sería un motivo falso para un disco lleno.
- Consecuencia aguas abajo: `generador/Graduar/Datos/MariaDb/PasoVolcadoCorteMariaDb.php:101` calcula `hash_file` del
  volcado truncado (y ahí sí lanza `ErrorDeGraduacion` si falla la lectura), lo registra en `datos.json` y el paso de
  cifrado lo cifra. El borrado del volcado ante rechazo ya existe (`PasoVolcadoCorteMariaDb.php:255` y
  `motivoTrasBorrar`, `:266-281`, con `BorradoSeguro::borrar` en `:274`): basta con que el volcador LANCE para que el
  paso rechace y borre; el volcador mismo debe borrar su `.tmp`.
- **Mismo patrón, mismo defecto**: `generador/Graduar/Datos/VolcadorPgDump.php:73-77` (`fwrite` sin comprobar en `:75`),
  `fclose` sin comprobar en `:79` y `:84`. Lo usa `PasoVolcadoCorte` (motor postgres) con datos reales del corte. Entra.
- Revisados y fuera (no son el patrón): `generador/Graduar/EscrituraSegura.php:60-65` ya compara bytes escritos con
  `strlen`; `generador/Graduar/Corte/BorradoSeguro.php:84` y `:93` ya comprueban `fwrite`, `fflush` y `fsync`;
  `generador/Graduar/Corte/PasoCifradoAge.php:213-219` solo lee. No hay `file_put_contents` en `generador/Graduar/**`.
- `generador/Graduar/Datos/MariaDb/ContenedorDePaso.php:83-89`: el `docker inspect` se lanza con
  `EntornoDeLista::para(['PATH', 'HOME', 'DOCKER_HOST', 'DOCKER_CONTEXT', 'DOCKER_CONFIG', 'XDG_RUNTIME_DIR'], $this->entorno)`
  (línea 86): hereda `DOCKER_HOST` (p. ej. `tcp://198.51.100.1:2375` o `ssh://…`), `DOCKER_CONTEXT` (un contexto remoto)
  y `DOCKER_CONFIG` (cuyo `config.json` puede fijar `currentContext` remoto). `DOCKER_TLS_VERIFY`/`DOCKER_CERT_PATH` hoy
  ya no pasan (no están en la lista), pero no hay test que lo fije.
- Precedencia del CLI de Docker: `DOCKER_HOST` en el entorno manda sobre `DOCKER_CONTEXT` y sobre el `currentContext`
  de la configuración. Por eso la corrección es **fijar siempre `DOCKER_HOST` a un socket unix local** y no heredar
  ninguna otra variable `DOCKER_*`. Comprobado en este host: sin `DOCKER_HOST` el contexto `default` es
  `unix:///var/run/docker.sock`, y `env -i PATH=… HOME=… DOCKER_HOST=unix:///var/run/docker.sock docker version`
  responde (servidor 29.10.1). `/run/user/1000/docker.sock` no existe aquí (Docker con root).
- Único `Process` con Docker en `generador/Graduar/**`: `ContenedorDePaso`. `generador/Graduar/Compuerta/EjecutorDeProcesos.php:20`
  ya usa lista blanca sin `DOCKER_*` (`HEREDABLES`). `CommitDelMvp.php:30`, `PasoPrepararCifrado.php:64`,
  `PasoCifradoAge.php:136` no hablan con Docker. Fuera.
- PHPStan: con un `catch (ErrorDeGraduacion $e)` alrededor de `$proceso->run(...)` PHPStan nivel 8 da
  `catch.neverThrown` (no sigue la excepción lanzada dentro del callback). Comprobado con un prototipo. Usar un único
  `catch (Throwable $e)` y distinguir con `instanceof` (ver contrato de las tareas 1 y 2).
- Symfony Process: una excepción lanzada en el callback de `run()` sale de `run()` de inmediato con el hijo aún vivo
  (`isRunning() === true`); `$proceso->stop(0)` lo mata en el acto. Comprobado con el doble y un guion que escribe 15 s.
- Spec `docs/superpowers/specs/2026-11-28-graduar-mvp-design.md` §6.2 punto 3 (corte: datos reales cifrados en tránsito
  y reposo, conteos verificados) y §6.3 («volcados reales solo en el host de corte, cifrados, borrados al terminar»):
  este plan no los contradice; los hace cumplir en dos huecos.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: son dos arreglos de causa (comprobar el resultado de la escritura y
  fijar el entorno del proceso) en tres clases; no hay variación de comportamiento que encapsular. Un ayudante privado
  o una función estática compartida para «escribir todo o lanzar» es aceptable, pero no se introduce ninguna jerarquía.

## Reglas para el constructor (obligatorias en todas las tareas)

- Trabajar en `/home/cesar/ai-worktrees/hefesto-graduar-g5`, rama `feature/graduar-g5`. **No hacer push**, ni tag, ni PR.
- Todo lo pesado (Pest, PHPStan, `pest-mariadb.sh`, escáneres) va por `~/bin/carga-segura graduar-g5-endurece -- …`.
  **PROHIBIDO** fijar, exportar o pasar `CARGA_MAX_TRABAJOS` o `CARGA_MAX_HOLGADO` (ni en el comando, ni en el entorno,
  ni editando `carga-segura`). Antes de algo pesado: carga (`/proc/loadavg`, primer número) < 25 y ≥ 8 GB disponibles
  (`free -g`, columna *available*); si no, esperar.
- Registrar cada verificación con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh graduar-g5-endurece <N|final> [--rojo] '<comando>'`
  usando **el comando literal del plan** (la compuerta indexa por tarea + comando exacto). No renombrar ni reescribir
  los rojos; no escribir a mano marcas `### VERIFICAR`.
- TDD: crear primero los archivos de test **exactamente** como están en este plan, registrar el rojo, después el código.
  Los tests de aceptación no se cambian; si uno parece incorrecto, se detiene y se escribe `bloqueo.md`.
- PHPStan nivel 8 completo: `vendor/bin/phpstan analyse --memory-limit=2G` (sin rutas, sin baseline nuevo, sin
  `@phpstan-ignore`). Pint sobre lo tocado.
- Commits locales por tarea, en español, con `git commit --only -- <rutas>`, **sin** `Co-Authored-By` ni ninguna
  atribución a una IA. No tocar `.superpowers/minimax/graduar-g5/` ni ningún otro plan.
- No tocar el arnés de la skill (`~/.claude/skills/**`), `phpstan.neon`, `phpunit.xml`, `composer.*`, ni otros tests
  existentes salvo lo que este plan nombra.

## Tarea 1: el volcado de mariadb-dump comprueba cada escritura, el fflush y el fclose

**Archivos exactos:**

- Crear `tests/Generador/Graduar/Datos/Soporte/DiscoLleno.php` (contenido abajo, exacto).
- Crear `tests/Generador/Graduar/Datos/MariaDb/VolcadorMariaDbDumpEscrituraTest.php` (contenido abajo, exacto).
- Modificar `generador/Graduar/Datos/MariaDb/VolcadorMariaDbDump.php` (solo `volcar()` y, si se quiere, un ayudante
  privado y el docblock de la clase).

**Contrato:**

- Motivo único y exacto para cualquier escritura incompleta: `no se pudo escribir el volcado completo: ¿disco lleno?`
  (sin stderr, sin la clave, sin rutas).
- En el callback, para `Process::OUT`: si `fwrite` devuelve `false` o un número distinto de `strlen($datos)`, lanzar
  `ErrorDeGraduacion` con ese motivo (un bucle que reintente el resto es válido mientras termine en el mismo motivo
  cuando una escritura devuelve `0` o `false`). Se permite `@fwrite` para que un aviso de PHP no tape el motivo.
- Al salir de `run()` por excepción: un único `catch (Throwable $e)`; **siempre** `$proceso->stop(0)` antes de limpiar
  (no esperar a que mariadb-dump termine: puede tardar una hora), cerrar la manija, `@unlink($temporal)`, y relanzar
  `$e` si es `ErrorDeGraduacion`; si no lo es, conservar el `NO_SE_PUDO` actual. No usar
  `catch (ErrorDeGraduacion …)` separado (PHPStan `catch.neverThrown`).
- Tras `run()` sin excepción: comprobar `fflush($manija)` y `fclose($manija)` (ambos se llaman siempre; si cualquiera
  devuelve `false` → `@unlink($temporal)` y lanzar el mismo motivo). Esto va **antes** de mirar `isSuccessful()`.
- Lo demás no cambia: `xb` + `umask(0o077)`, lista blanca del entorno, `--no-defaults`, motivo `mariadb-dump falló
  (código N)`, `rename` + `chmod 0600`.

**Test completo (escrito primero):**

`tests/Generador/Graduar/Datos/Soporte/DiscoLleno.php`:

```php
<?php

declare(strict_types=1);

/*
 * Doble de un disco que se llena, para los tests de los volcadores. No es un
 * `*Test.php`. Registra el esquema `lleno://`: cada archivo acepta a lo sumo
 * `DiscoLleno::$cupo` bytes y después cada escritura devuelve 0 (lo que hace
 * write(2) con ENOSPC); con `$flushFalla` el fflush devuelve false. Todo vive
 * en memoria (`DiscoLleno::$archivos`), así que comprobar que «no queda nada»
 * no depende de la caché de stat de PHP.
 */
if (! class_exists('DiscoLleno', false)) {
    final class DiscoLleno
    {
        public static int $cupo = PHP_INT_MAX;

        public static bool $flushFalla = false;

        /** @var array<string, string> */
        public static array $archivos = [];

        /** @var resource|null */
        public $context;

        private string $ruta = '';

        public static function preparar(int $cupo, bool $flushFalla = false): void
        {
            if (! in_array('lleno', stream_get_wrappers(), true)) {
                stream_wrapper_register('lleno', self::class);
            }
            self::$cupo = $cupo;
            self::$flushFalla = $flushFalla;
            self::$archivos = [];
        }

        public static function quitar(): void
        {
            if (in_array('lleno', stream_get_wrappers(), true)) {
                stream_wrapper_unregister('lleno');
            }
            self::$cupo = PHP_INT_MAX;
            self::$flushFalla = false;
            self::$archivos = [];
        }

        public function stream_open(string $ruta, string $modo, int $opciones, ?string &$abierta): bool
        {
            if (str_contains($modo, 'x') && array_key_exists($ruta, self::$archivos)) {
                return false;
            }
            $this->ruta = $ruta;
            self::$archivos[$ruta] = '';

            return true;
        }

        public function stream_write(string $datos): int
        {
            $actual = self::$archivos[$this->ruta] ?? '';
            $n = min(max(0, self::$cupo - strlen($actual)), strlen($datos));
            self::$archivos[$this->ruta] = $actual.substr($datos, 0, $n);

            return $n;
        }

        public function stream_flush(): bool
        {
            return ! self::$flushFalla;
        }

        public function stream_close(): void {}

        /** @return array<string, int> */
        public function stream_stat(): array
        {
            return ['mode' => 0o100600, 'size' => strlen(self::$archivos[$this->ruta] ?? '')];
        }

        public function unlink(string $ruta): bool
        {
            unset(self::$archivos[$ruta]);

            return true;
        }

        public function rename(string $de, string $a): bool
        {
            if (! array_key_exists($de, self::$archivos)) {
                return false;
            }
            self::$archivos[$a] = self::$archivos[$de];
            unset(self::$archivos[$de]);

            return true;
        }

        /** @return array<string, int>|false */
        public function url_stat(string $ruta, int $flags): array|false
        {
            return array_key_exists($ruta, self::$archivos)
                ? ['mode' => 0o100600, 'size' => strlen(self::$archivos[$ruta])]
                : false;
        }

        public function stream_metadata(string $ruta, int $opcion, mixed $valor): bool
        {
            return array_key_exists($ruta, self::$archivos);
        }
    }
}
```

`tests/Generador/Graduar/Datos/MariaDb/VolcadorMariaDbDumpEscrituraTest.php`:

```php
<?php

declare(strict_types=1);

use Generador\Graduar\Datos\MariaDb\VolcadorMariaDbDump;
use Generador\Graduar\ErrorDeGraduacion;

require_once __DIR__.'/../Soporte/DiscoLleno.php';

/*
 * graduar-g5-endurece, tarea 1: un volcado truncado (disco lleno, escritura
 * corta, fflush que falla) nunca se da por bueno ni queda en el disco.
 */
const DOBLE_DUMP_ESCRITURA = __DIR__.'/../../../fixtures/graduar-mariadb/mariadb-dump-falso';
const NO_ESCRIBE_VOLCADO = 'no se pudo escribir el volcado completo: ¿disco lleno?';

afterEach(fn () => DiscoLleno::quitar());

it('una escritura incompleta del volcado rechaza y no deja ni el temporal ni el destino', function (int $cupo, bool $flushFalla) {
    DiscoLleno::preparar($cupo, $flushFalla);

    try {
        (new VolcadorMariaDbDump(DOBLE_DUMP_ESCRITURA))->volcar(['x'], 'clave-falsa-123', 'lleno://g5/volcado.dump');
        $this->fail('tenía que rechazar el volcado truncado');
    } catch (ErrorDeGraduacion $e) {
        expect($e->motivo())->toBe(NO_ESCRIBE_VOLCADO)->not->toContain('clave-falsa-123')
            ->and(DiscoLleno::$archivos)->toBe([]);
    }
})->with([
    'escritura corta' => [5, false],
    'disco sin espacio' => [0, false],
    'fflush falla' => [PHP_INT_MAX, true],
]);

it('con el disco bien el volcado sigue completo', function () {
    DiscoLleno::preparar(PHP_INT_MAX);

    (new VolcadorMariaDbDump(DOBLE_DUMP_ESCRITURA))->volcar(['x'], 'clave-falsa-123', 'lleno://g5/volcado.dump');

    expect(array_keys(DiscoLleno::$archivos))->toBe(['lleno://g5/volcado.dump'])
        ->and(DiscoLleno::$archivos['lleno://g5/volcado.dump'])->toBe("-- volcado-falso\n");
});

it('al fallar la escritura detiene mariadb-dump en vez de esperar a que termine', function () {
    $guion = (string) tempnam(sys_get_temp_dir(), 'g5-guion');
    // 300 trozos de 16 KiB cada 50 ms: unos 15 s si nadie lo detiene.
    file_put_contents($guion, '<?php for ($i = 0; $i < 300; $i++) { echo str_repeat("x", 16384); flush(); usleep(50000); }');
    DiscoLleno::preparar(5);
    $inicio = microtime(true);

    try {
        (new VolcadorMariaDbDump(DOBLE_DUMP_ESCRITURA, ['FALSO_PHP' => PHP_BINARY, 'FALSO_GUION' => $guion]))
            ->volcar(['x'], 'clave-falsa-123', 'lleno://g5/volcado.dump');
        $this->fail('tenía que rechazar el volcado truncado');
    } catch (ErrorDeGraduacion $e) {
        expect($e->motivo())->toBe(NO_ESCRIBE_VOLCADO)
            ->and(microtime(true) - $inicio)->toBeLessThan(8.0)
            ->and(DiscoLleno::$archivos)->toBe([]);
    } finally {
        @unlink($guion);
    }
});
```

**Verificación (comandos literales):**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh graduar-g5-endurece 1 --rojo '~/bin/carga-segura graduar-g5-endurece -- php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/Datos/MariaDb/VolcadorMariaDbDumpEscrituraTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh graduar-g5-endurece 1 '~/bin/carga-segura graduar-g5-endurece -- php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/Datos/MariaDb/VolcadorMariaDbDumpEscrituraTest.php tests/Generador/Graduar/Datos/MariaDb/VolcadorMariaDbDumpTest.php --fail-on-warning --fail-on-risky'
```

**Salida esperada:** el rojo falla (hoy: 4 fallos — los 3 del dataset y el de «detiene mariadb-dump», que tarda ~15 s;
«con el disco bien» pasa) y `verificar.sh --rojo` sale 0. El verde: todos pasan, 0 avisos, `exit=0`; el caso «detiene
mariadb-dump» dura < 1 s.

**Criterios de aceptación:** los 5 casos nuevos y los existentes de `VolcadorMariaDbDumpTest.php` en verde; ningún
temporal ni destino queda tras una escritura incompleta; el hijo se detiene al primer fallo.

**Commit:** `git commit --only -m "graduar(g5): el volcado de mariadb-dump rechaza una escritura incompleta y no deja restos" -- tests/Generador/Graduar/Datos/Soporte/DiscoLleno.php tests/Generador/Graduar/Datos/MariaDb/VolcadorMariaDbDumpEscrituraTest.php generador/Graduar/Datos/MariaDb/VolcadorMariaDbDump.php`

## Tarea 2: el volcado de pg_dump, la misma regla

**Archivos exactos:**

- Crear `tests/Generador/Graduar/Datos/VolcadorPgDumpEscrituraTest.php` (contenido abajo, exacto). Reusa
  `DiscoLleno.php` de la tarea 1.
- Modificar `generador/Graduar/Datos/VolcadorPgDump.php` (solo `volcar()` y, si se quiere, un ayudante privado).

**Contrato:** idéntico al de la tarea 1, con el mismo motivo exacto
`no se pudo escribir el volcado completo: ¿disco lleno?`; un `catch (Throwable $e)` que hace `$proceso->stop(0)`,
cierra, borra el `.tmp` y relanza la `ErrorDeGraduacion` o conserva el mensaje actual «no se pudo ejecutar
{binario}: instalar postgresql-client o fijar GRADUAR_PG_DUMP»; `fflush` + `fclose` comprobados antes de
`isSuccessful()`. El motivo de `pg_dump falló (código N): <última línea redactada>` no cambia. Se puede compartir el
ayudante de escritura con la tarea 1 (p. ej. un método estático en una clase `final` nueva bajo
`generador/Graduar/Datos/`), siempre que ambos tests pasen y PHPStan quede en verde.

**Test completo (escrito primero):**

`tests/Generador/Graduar/Datos/VolcadorPgDumpEscrituraTest.php`:

```php
<?php

declare(strict_types=1);

use Generador\Graduar\Datos\VolcadorPgDump;
use Generador\Graduar\ErrorDeGraduacion;

require_once __DIR__.'/Soporte/DiscoLleno.php';

/*
 * graduar-g5-endurece, tarea 2: el volcado de pg_dump tiene el mismo defecto
 * que el de mariadb-dump y la misma regla: truncado = rechazo sin restos.
 */
const DOBLE_PG_DUMP_ESCRITURA = __DIR__.'/../../fixtures/graduar-datos/pg_dump-falso';

afterEach(fn () => DiscoLleno::quitar());

it('una escritura incompleta del volcado de pg_dump rechaza y no deja nada', function (int $cupo, bool $flushFalla) {
    DiscoLleno::preparar($cupo, $flushFalla);

    try {
        (new VolcadorPgDump(DOBLE_PG_DUMP_ESCRITURA))->volcar(['--format=custom'], ['PGPASSWORD' => 'clave-falsa-123'], 'lleno://g5/volcado.dump');
        $this->fail('tenía que rechazar el volcado truncado');
    } catch (ErrorDeGraduacion $e) {
        expect($e->motivo())->toBe('no se pudo escribir el volcado completo: ¿disco lleno?')->not->toContain('clave-falsa-123')
            ->and(DiscoLleno::$archivos)->toBe([]);
    }
})->with([
    'escritura corta' => [3, false],
    'disco sin espacio' => [0, false],
    'fflush falla' => [PHP_INT_MAX, true],
]);

it('con el disco bien el volcado de pg_dump sigue completo', function () {
    DiscoLleno::preparar(PHP_INT_MAX);

    (new VolcadorPgDump(DOBLE_PG_DUMP_ESCRITURA))->volcar(['--format=custom'], ['PGPASSWORD' => 'clave-falsa-123'], 'lleno://g5/volcado.dump');

    expect(DiscoLleno::$archivos)->toBe(['lleno://g5/volcado.dump' => 'PGDMP-falso']);
});
```

**Verificación (comandos literales):**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh graduar-g5-endurece 2 --rojo '~/bin/carga-segura graduar-g5-endurece -- php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/Datos/VolcadorPgDumpEscrituraTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh graduar-g5-endurece 2 '~/bin/carga-segura graduar-g5-endurece -- php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/Datos/VolcadorPgDumpEscrituraTest.php tests/Generador/Graduar/Datos/VolcadorPgDumpTest.php tests/Generador/Graduar/Datos/PasoVolcadoCorteTest.php --fail-on-warning --fail-on-risky'
```

**Salida esperada:** rojo con 3 fallos (el dataset; «con el disco bien» pasa), `verificar.sh --rojo` sale 0. Verde:
todo pasa salvo los casos de `PasoVolcadoCorteTest.php` que necesitan Postgres real, que Pest marca *skipped* con su
motivo (sin Postgres en el host; no se usa `--fail-on-skipped` en este comando); `exit=0`. La tarea 4 corre los de base
real por `pest-mariadb.sh`.

**Criterios de aceptación:** los 4 casos nuevos y los existentes de `VolcadorPgDumpTest.php` en verde.

**Commit:** `git commit --only -m "graduar(g5): el volcado de pg_dump rechaza una escritura incompleta y no deja restos" -- tests/Generador/Graduar/Datos/VolcadorPgDumpEscrituraTest.php generador/Graduar/Datos/VolcadorPgDump.php` (más la clase del ayudante compartido si se creó).

## Tarea 3: la inspección de la base de paso habla solo con el Docker local

**Archivos exactos:**

- Modificar `tests/Generador/fixtures/graduar-mariadb/docker-falso`: añadir, después del bloque de `FALSO_REGISTRO` y
  antes del de `FALSO_FALLA`, el bloque `FALSO_VALORES` (contenido final completo abajo). Debe seguir en modo `100755`
  (`git ls-files -s`). No cambia la salida para los tests existentes (que no definen `FALSO_VALORES`).
- Crear `tests/Generador/Graduar/Datos/MariaDb/ContenedorDePasoDockerLocalTest.php` (contenido abajo, exacto).
- Modificar `generador/Graduar/Datos/MariaDb/ContenedorDePaso.php` (`inspeccionar()`, un método privado nuevo y el
  docblock de la clase, que debe decir que el inspect va siempre al Docker local por `DOCKER_HOST=unix://…`).

**Contrato:**

- Antes de crear el `Process` (y **fuera** del `try/catch (Throwable)` que traduce a `NO_INSPECCIONA`, para que el
  motivo no se pierda) se resuelve el host Docker:
  1. Valor candidato: `$this->entorno['DOCKER_HOST']` si existe; si no, el del proceso, leído igual que
     `EntornoDeLista` (`getenv('DOCKER_HOST')` y, si da `false`, `$_ENV['DOCKER_HOST']` cuando es string).
  2. Si el candidato existe y no es `''`: tiene que cumplir `#^unix:///\S*$#` (socket unix con ruta absoluta). Si no
     cumple → `ErrorDeGraduacion` con el motivo exacto
     `DOCKER_HOST no apunta al Docker local (unix://): la base de paso solo se inspecciona en este host`
     (**nunca** incluir el valor: un `ssh://usuario@host` o un host es dato del operador). Docker no se ejecuta.
     Si cumple, se usa tal cual.
  3. Sin candidato: si `XDG_RUNTIME_DIR` (leído igual) empieza por `/` y existe `<XDG_RUNTIME_DIR>/docker.sock`
     (`file_exists`), usar `unix://<XDG_RUNTIME_DIR>/docker.sock` (Docker sin root); si no,
     `unix:///var/run/docker.sock`.
- El entorno del hijo: `EntornoDeLista::para(['PATH', 'HOME'], ['DOCKER_HOST' => $host] + $this->entorno)`.
  Ya **no** se heredan `DOCKER_CONTEXT`, `DOCKER_CONFIG` ni `XDG_RUNTIME_DIR`; ninguna otra `DOCKER_*`
  (`DOCKER_TLS`, `DOCKER_TLS_VERIFY`, `DOCKER_CERT_PATH`) llega al hijo. `DOCKER_HOST` fijado manda sobre cualquier
  contexto del `config.json` de `HOME`.
- Los motivos existentes (`NO_INSPECCIONA`, `NO_EFIMERA…`, nombre no válido) no cambian; la validación del nombre sigue
  siendo lo primero de `comprobar()`.

**Fixture final** `tests/Generador/fixtures/graduar-mariadb/docker-falso`:

```sh
#!/bin/sh
# Doble de docker para los tests: registra cómo lo llamaron y devuelve una inspección fija.
if [ -n "$FALSO_REGISTRO" ]; then
    for arg in "$@"; do
        printf '%s\n' "$arg" >> "$FALSO_REGISTRO"
    done
    env | sed -n 's/^\([A-Za-z_][A-Za-z0-9_]*\)=.*/env:\1/p' >> "$FALSO_REGISTRO"
fi
if [ -n "$FALSO_VALORES" ]; then
    env | sed -n 's/^\(DOCKER_[A-Za-z0-9_]*=.*\)$/\1/p' >> "$FALSO_VALORES"
fi
if [ "$FALSO_FALLA" = "1" ]; then
    echo "Error: No such object" >&2
    exit 1
fi
cat "$FALSO_INSPECCION"
exit 0
```

**Test completo (escrito primero):**

`tests/Generador/Graduar/Datos/MariaDb/ContenedorDePasoDockerLocalTest.php`:

```php
<?php

declare(strict_types=1);

use Generador\Graduar\Datos\MariaDb\ContenedorDePaso;
use Generador\Graduar\ErrorDeGraduacion;

require_once __DIR__.'/Soporte/MariaDbDePrueba.php';

/*
 * graduar-g5-endurece, tarea 3: la inspección de la base de paso habla SOLO
 * con el Docker local. Un DOCKER_HOST/DOCKER_CONTEXT heredado haría que se
 * inspeccione un contenedor de otro daemon mientras los datos reales van al
 * 127.0.0.1 de este host. Nada de esto usa la red: el doble de docker solo
 * registra con qué entorno lo llamaron.
 */
const DOCKER_FALSO_LOCAL = __DIR__.'/../../../fixtures/graduar-mariadb/docker-falso';
const NO_ES_DOCKER_LOCAL = 'DOCKER_HOST no apunta al Docker local (unix://): la base de paso solo se inspecciona en este host';
const VARIABLES_DOCKER = ['DOCKER_HOST', 'DOCKER_CONTEXT', 'DOCKER_CONFIG', 'DOCKER_TLS', 'DOCKER_TLS_VERIFY', 'DOCKER_CERT_PATH', 'XDG_RUNTIME_DIR'];

/**
 * Corre $f con esas variables (null = sin definir) en getenv() y en $_ENV, y las deja como estaban.
 *
 * @param  array<string, string|null>  $variables
 */
function conEntornoDocker(array $variables, callable $f): mixed
{
    $antes = [];
    foreach (VARIABLES_DOCKER as $n) {
        $antes[$n] = [getenv($n), $_ENV[$n] ?? null];
        $v = $variables[$n] ?? null;
        putenv($v === null ? $n : "{$n}={$v}");
        if ($v === null) {
            unset($_ENV[$n]);
        } else {
            $_ENV[$n] = $v;
        }
    }

    try {
        return $f();
    } finally {
        foreach ($antes as $n => [$g, $e]) {
            putenv($g === false ? $n : "{$n}={$g}");
            if ($e === null) {
                unset($_ENV[$n]);
            } else {
                $_ENV[$n] = $e;
            }
        }
    }
}

/** @return array<string, string> las variables DOCKER_* que vio el doble, con su valor */
function valoresDockerVistos(string $registro): array
{
    $v = [];
    foreach (explode("\n", (string) @file_get_contents($registro.'.valores')) as $linea) {
        if (str_contains($linea, '=')) {
            [$n, $x] = explode('=', $linea, 2);
            $v[$n] = $x;
        }
    }
    ksort($v);

    return $v;
}

/** @return list<string> los nombres de todas las variables que vio el doble */
function nombresVistos(string $registro): array
{
    $n = [];
    foreach (explode("\n", (string) @file_get_contents($registro)) as $linea) {
        if (str_starts_with($linea, 'env:')) {
            $n[] = substr($linea, 4);
        }
    }

    return $n;
}

function dockerLocal(string $insp, string $registro): ContenedorDePaso
{
    return new ContenedorDePaso(DOCKER_FALSO_LOCAL, ['FALSO_INSPECCION' => $insp, 'FALSO_REGISTRO' => $registro, 'FALSO_VALORES' => $registro.'.valores']);
}

function borrarSiEsta(string ...$rutas): void
{
    foreach ($rutas as $ruta) {
        if (str_ends_with($ruta, '.txt') && file_exists($ruta.'.valores')) {
            unlink($ruta.'.valores');
        }
        if (is_dir($ruta) && ! is_link($ruta)) {
            rmdir($ruta);
        } elseif (file_exists($ruta) || is_link($ruta)) {
            unlink($ruta);
        }
    }
}

function dirXdgVacio(): string
{
    $dir = sys_get_temp_dir().'/g5-xdg-'.bin2hex(random_bytes(4));
    mkdir($dir, 0o700);

    return $dir;
}

it('un DOCKER_HOST que no es un socket unix local se rechaza sin ejecutar docker y sin repetir su valor', function (string $host) {
    $insp = inspeccionDePrueba('abc123', 53306);
    $registro = sys_get_temp_dir().'/g5-docker-'.bin2hex(random_bytes(4)).'.txt';

    try {
        $motivo = conEntornoDocker(['DOCKER_HOST' => $host], function () use ($insp, $registro): string {
            try {
                dockerLocal($insp, $registro)->comprobar('graduar-paso', 53306);
            } catch (ErrorDeGraduacion $e) {
                return $e->motivo();
            }

            return '(no lanzó)';
        });

        expect($motivo)->toBe(NO_ES_DOCKER_LOCAL)->not->toContain('198.51.100.1')
            ->and(file_exists($registro))->toBeFalse()
            ->and(file_exists($registro.'.valores'))->toBeFalse();
    } finally {
        borrarSiEsta($insp, $registro);
    }
})->with([
    'tcp remoto' => 'tcp://198.51.100.1:2375',
    'ssh remoto' => 'ssh://operador@198.51.100.1',
    'tcp en el loopback' => 'tcp://127.0.0.1:2375',
    'https' => 'https://198.51.100.1:2376',
    'unix relativo' => 'unix://docker.sock',
    'npipe' => 'npipe:////./pipe/docker_engine',
]);

it('un DOCKER_HOST remoto llegado por el entorno del constructor también se rechaza', function () {
    $insp = inspeccionDePrueba('abc123', 53306);
    $registro = sys_get_temp_dir().'/g5-docker-'.bin2hex(random_bytes(4)).'.txt';

    try {
        $c = new ContenedorDePaso(DOCKER_FALSO_LOCAL, ['FALSO_INSPECCION' => $insp, 'FALSO_REGISTRO' => $registro, 'FALSO_VALORES' => $registro.'.valores', 'DOCKER_HOST' => 'tcp://198.51.100.1:2375']);
        $motivo = conEntornoDocker([], function () use ($c): string {
            try {
                $c->comprobar('graduar-paso', 53306);
            } catch (ErrorDeGraduacion $e) {
                return $e->motivo();
            }

            return '(no lanzó)';
        });

        expect($motivo)->toBe(NO_ES_DOCKER_LOCAL)->not->toContain('198.51.100.1')
            ->and(file_exists($registro))->toBeFalse()
            ->and(file_exists($registro.'.valores'))->toBeFalse();
    } finally {
        borrarSiEsta($insp, $registro);
    }
});

it('docker no hereda contexto, TLS ni configuración y apunta al socket del sistema', function () {
    $insp = inspeccionDePrueba('abc123', 53306);
    $registro = sys_get_temp_dir().'/g5-docker-'.bin2hex(random_bytes(4)).'.txt';
    $xdg = dirXdgVacio();

    try {
        $hostname = conEntornoDocker([
            'DOCKER_CONTEXT' => 'remoto',
            'DOCKER_CONFIG' => '/tmp/config-ajena',
            'DOCKER_TLS' => '1',
            'DOCKER_TLS_VERIFY' => '1',
            'DOCKER_CERT_PATH' => '/tmp/certs-ajenos',
            'XDG_RUNTIME_DIR' => $xdg,
        ], fn () => dockerLocal($insp, $registro)->comprobar('graduar-paso', 53306));

        expect($hostname)->toBe('abc123')
            ->and(valoresDockerVistos($registro))->toBe(['DOCKER_HOST' => 'unix:///var/run/docker.sock'])
            ->and(array_values(array_diff(nombresVistos($registro), ['PATH', 'HOME', 'DOCKER_HOST', 'FALSO_INSPECCION', 'FALSO_REGISTRO', 'FALSO_VALORES', 'PWD', 'OLDPWD', 'SHLVL', '_'])))->toBe([]);
    } finally {
        borrarSiEsta($insp, $registro, $xdg);
    }
});

it('con Docker sin root usa el socket de XDG_RUNTIME_DIR', function () {
    $insp = inspeccionDePrueba('abc123', 53306);
    $registro = sys_get_temp_dir().'/g5-docker-'.bin2hex(random_bytes(4)).'.txt';
    $xdg = dirXdgVacio();
    $socket = stream_socket_server('unix://'.$xdg.'/docker.sock');

    try {
        conEntornoDocker(['XDG_RUNTIME_DIR' => $xdg], fn () => dockerLocal($insp, $registro)->comprobar('graduar-paso', 53306));

        expect(valoresDockerVistos($registro))->toBe(['DOCKER_HOST' => 'unix://'.$xdg.'/docker.sock']);
    } finally {
        if (is_resource($socket)) {
            fclose($socket);
        }
        borrarSiEsta($xdg.'/docker.sock', $xdg, $insp, $registro);
    }
});

it('un DOCKER_HOST unix:// absoluto se respeta tal cual', function () {
    $insp = inspeccionDePrueba('abc123', 53306);
    $registro = sys_get_temp_dir().'/g5-docker-'.bin2hex(random_bytes(4)).'.txt';

    try {
        conEntornoDocker(['DOCKER_HOST' => 'unix:///run/user/4242/docker.sock', 'DOCKER_CONTEXT' => 'remoto'],
            fn () => dockerLocal($insp, $registro)->comprobar('graduar-paso', 53306));

        expect(valoresDockerVistos($registro))->toBe(['DOCKER_HOST' => 'unix:///run/user/4242/docker.sock']);
    } finally {
        borrarSiEsta($insp, $registro);
    }
});
```

**Verificación (comandos literales):**

```bash
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh graduar-g5-endurece 3 --rojo '~/bin/carga-segura graduar-g5-endurece -- php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/Datos/MariaDb/ContenedorDePasoDockerLocalTest.php'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh graduar-g5-endurece 3 '~/bin/carga-segura graduar-g5-endurece -- php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/Datos/MariaDb/ContenedorDePasoDockerLocalTest.php tests/Generador/Graduar/Datos/MariaDb/ContenedorDePasoTest.php --fail-on-warning --fail-on-risky'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh graduar-g5-endurece 3 'test "$(git ls-files -s tests/Generador/fixtures/graduar-mariadb/docker-falso | awk "{print \$1}")" = 100755'
```

**Salida esperada:** el rojo falla en los 10 casos nuevos (los 7 de rechazo porque hoy docker se ejecuta y devuelve
`abc123`; los 3 de entorno porque hoy pasan `DOCKER_CONTEXT`/`DOCKER_CONFIG` o falta `DOCKER_HOST`) y `verificar.sh
--rojo` sale 0. El verde: todo pasa, 0 avisos, `exit=0`. El modo del doble: sin salida, `exit=0`.

**Criterios de aceptación:** ningún `DOCKER_HOST` que no sea `unix:///…` llega a ejecutar docker ni aparece en el
motivo; el hijo recibe exactamente un `DOCKER_HOST` local y ninguna otra `DOCKER_*`; `ContenedorDePasoTest.php` sigue
en verde sin cambios.

**Commit:** `git commit --only -m "graduar(g5): la base de paso se inspecciona solo en el Docker local; un DOCKER_HOST remoto se rechaza" -- tests/Generador/fixtures/graduar-mariadb/docker-falso tests/Generador/Graduar/Datos/MariaDb/ContenedorDePasoDockerLocalTest.php generador/Graduar/Datos/MariaDb/ContenedorDePaso.php`

## Tarea 4: cierre — suite, PHPStan, Pint, base real, contenedor real, escáneres y árbol limpio

**Archivos:** ninguno nuevo. Si Pint reformatea algo de lo tocado en las tareas 1-3, commitearlo con
`git commit --only -m "graduar(g5): formato" -- <rutas>` antes de registrar el bloque de cierre.

**Precondición:** carga < 25 y ≥ 8 GB disponibles (los bloques 4 y 5 levantan los tres contenedores de
`pest-mariadb.sh`, que los deja en tmpfs y en el loopback).

**Bloque de cierre (en una misma shell; `set -euo pipefail`; todos con `final`; sin `--rojo`):**

```bash
set -euo pipefail
cd /home/cesar/ai-worktrees/hefesto-graduar-g5
verificar='/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh'

bash "$verificar" graduar-g5-endurece final \
'~/bin/carga-segura graduar-g5-endurece -- php -d memory_limit=2G vendor/bin/pest tests/Generador'

bash "$verificar" graduar-g5-endurece final \
'~/bin/carga-segura graduar-g5-endurece -- php -d memory_limit=2G vendor/bin/phpstan analyse --memory-limit=2G --no-progress'

bash "$verificar" graduar-g5-endurece final \
'vendor/bin/pint --test generador/Graduar tests/Generador/Graduar'

bash "$verificar" graduar-g5-endurece final \
'~/bin/carga-segura graduar-g5-endurece -- bash .superpowers/minimax/graduar-g5/pest-mariadb.sh tests/Generador/Graduar/Datos'

bash "$verificar" graduar-g5-endurece final \
'~/bin/carga-segura graduar-g5-endurece -- bash -c "bash .superpowers/minimax/graduar-g5/pest-mariadb.sh --solo-levantar && GRADUAR_TEST_CONTENEDOR=graduar-g5-mariadb php -d memory_limit=2G vendor/bin/pest tests/Generador/Graduar/ContenedorDePasoRealTest.php --fail-on-skipped --fail-on-warning"'

bash "$verificar" graduar-g5-endurece final \
'red-team-fuzzer .'

bash "$verificar" graduar-g5-endurece final \
'universal-pattern-detector --with-semgrep .'

bash "$verificar" graduar-g5-endurece final \
'docker rm -f graduar-g5-pg graduar-g5-mariadb graduar-g5-mariadb-binlog >/dev/null 2>&1 || true
 rm -f .superpowers/minimax/graduar-g5/.clave .superpowers/minimax/graduar-g5/junit.xml
 for nombre in graduar-g5-pg graduar-g5-mariadb graduar-g5-mariadb-binlog; do
   ! docker inspect --type container "$nombre" >/dev/null 2>&1 || exit 1
 done
 ! find . -path ./vendor -prune -o -path ./schemas/node_modules -prune -o \( -name volcado.dump -o -name "volcado.dump.tmp" -o -name junit.xml -o -name .clave \) -print -quit | grep -q .
 test -z "$(git status --porcelain=v1 --untracked-files=all -- . ":(exclude).superpowers")"'
```

**Salida esperada por bloque:**

1. Suite `tests/Generador`: sin fallos (los casos de base real se saltan con su motivo fuera del contenedor); `exit=0`.
2. PHPStan: `[OK] No errors`; `exit=0`.
3. Pint: `passed`, sin cambios; `exit=0`.
4. MariaDB/Postgres reales: `SIN-SKIPS: ok (N casos, ninguno omitido)`; `exit=0`.
5. Contenedor real: `4 passed`, sin skip ni warning (con el `DOCKER_HOST` local fijado por el código nuevo); `exit=0`.
6. `red-team-fuzzer`: 0 hallazgos ALTO; `exit=0`.
7. `universal-pattern-detector`: 0 hallazgos ALTO (los bajos no bloquean); `exit=0`.
8. Limpieza y árbol limpio **fuera de `.superpowers/`** (el plan, `verificacion.txt` y los logs viven ahí y no se
   exigen commiteados): sin salida; `exit=0`.

**Criterios de aceptación:** los 8 bloques con `exit=0` en `verificacion.txt`; ningún contenedor `graduar-g5-*` vivo,
ni `.clave`, ni `junit.xml`, ni volcados en el árbol; `git status` limpio salvo `.superpowers/`.

## Fuera de alcance

- Sobrescribir (borrado seguro) el `.tmp` parcial en vez de `unlink`: los caminos de fallo existentes de ambos
  volcadores usan `@unlink`, y con el disco lleno sobrescribir puede fallar a su vez. Si César lo quiere, es otro plan
  (`BorradoSeguro` sobre el `.tmp` con su propio test).
- `fsync` del volcado antes del `rename` (durabilidad ante corte de luz): no es el defecto pedido.
- `EscrituraSegura::escribir` (`fclose` sin comprobar en `:61`): ya compara bytes; documentos pequeños, no volcados.
- Cambiar el runbook o `pest-mariadb.sh` para Docker sin root; validar que el socket elegido sea de verdad un socket
  (`filetype === 'socket'`) — basta `file_exists`.
- Cualquier otro `Process` del repo fuera de `generador/Graduar/**` (Consola, Generacion, ControlPlane, Operaciones).
- Push, PR, tag, y el `.superpowers/minimax/graduar-g5/` (carril ya aprobado).

PLAN_LISTO
