# Plan: el test de integración de queue-prefork cae a stock en el CI (eventfd de php-zmq) + integrar el restablecimiento del segundo factor en R9

Rama `feature/queue-prefork` (PR #374, R9), base de este plan `2f8007b8`. Sin push ni PR. Sin tocar `vendor/`, `config/`,
`app/`, `.env*` ni la skill del arquitecto.

Atajos usados abajo (rutas absolutas, se copian tal cual):

```bash
WT=/home/cesar/ai-worktrees/seguridad-graneros-queue-prefork
V="bash $HOME/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh r9-prefork-eventfd"
PEST="$HOME/bin/carga-segura seg-r9-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh $WT"
REPRO="$HOME/bin/carga-segura seg-r9-pest -- flock /home/cesar/ai-worktrees/_planes/seg-suite.lock $WT/.superpowers/minimax/r9-prefork-eventfd/repro"
```

`seg-test.sh` corre Pest dentro de la imagen `seguridad-graneros-app` (PHP 8.5 ZTS, Alpine, con `/bin/bash` y `setsid`),
con MariaDB y Redis efímeros propios del worktree. Todo Pest va por `$PEST` (candado `seg-suite.lock` + `carga-segura`).
Nunca `pkill` por patrón. Nunca leer `.env`.

## Diagnóstico

1. **Síntoma (CI de #374, job «Pint + Pest», paso «Pest (integración de queue-prefork, sin paralelo)»,
   `.github/workflows/ci.yml:390-391`).** `tests/Feature/QueuePrefork/HorizonPreforkProcesaJobsTest.php:221` falla tras 60 s:
   Horizon arrancó en modo clásico. STDOUT: `WARN queue-prefork: stock mode (template unsafe: fd 11: anon_inode:[eventfd])`;
   STDERR: `[queue-prefork] the Horizon master runs as before: unsafe template: fd 3: anon_inode:[eventfd]`. La suite en
   paralelo pasó.

2. **Causa (demostrada, y NO es herencia de descriptores de Pest).** El PHP 8.5.13 NTS que instala
   `shivammathur/setup-php` (`.github/workflows/ci.yml:301-307`) trae **php-zmq activado en el CLI**
   (`etc/php/8.5/cli/conf.d/20-zmq.ini` dentro de `php_8.5-nts+ubuntu*.tar.zst` de `shivammathur/php-ubuntu`), y php-zmq
   crea un contexto de libzmq al arrancar PHP, que abre un `eventfd`. Evidencia del 29-nov:
   - Ese mismo binario, aislado, con solo zmq cargado: `fd 3 -> anon_inode:[eventfd]` antes de ejecutar una línea de PHP;
     sin extensiones, y con todas las demás extensiones del paquete que cargan, ningún descriptor. Con libzmq por FFI en el
     PHP local, `zmq_ctx_new()` abre `anon_inode:[eventfd]`.
   - Los números lo confirman: el maestro lo ve en el **fd 3** (el primero libre: se abrió al arrancar ese proceso) y el
     template en el **fd 11** (su primero libre, porque ya tiene los canales del paquete). Un descriptor heredado tendría
     el mismo número en los dos.
   - El propio paquete lo documenta: `vendor/tevkert/queue-prefork/README.md:296` («php-zmq holds an eventfd, for one»)
     y `vendor/tevkert/queue-prefork/CHANGELOG.md:49` (su CI tuvo el mismo fallo).
   - La auditoría que lo rechaza es `vendor/tevkert/queue-prefork/src/Support/Audit.php:27-43` (clasifica en `:190-209`),
     llamada desde `vendor/tevkert/queue-prefork/src/Server/Template.php:143-147` (maestro) y `:302-315` (template).
   Por eso un envoltorio que cierre los descriptores heredados **no arregla el CI**: el descriptor lo abre cada proceso
   de PHP al nacer. El arreglo del CI es que el job de Pest no cargue zmq (producción no lo tiene). No se usa
   `QUEUE_PREFORK_ALLOW_DESCRIPTORS`: un eventfd de libzmq compartido entre forks no es seguro y taparía el síntoma.

3. **Segundo defecto, real pero distinto (reproducido en local el 29-nov).** El test lanza Horizon con Symfony Process
   (`tests/Feature/QueuePrefork/HorizonPreforkProcesaJobsTest.php:117-129`) y el hijo **hereda** los descriptores
   abiertos de la suite que no son `CLOEXEC` (los streams de PHP no lo son): por eso existe el `DB::disconnect()` de
   `:112-115`. Lanzando Pest con un socket abierto en el fd 9 (`repro.sh heredado`), Horizon cae a stock:
   `unsafe template: fd 9: socket socket:[…]`. Es frágil: cualquier socket nuevo de la suite rompe el test.

4. **El fallo tarda y no dice la causa.** Con un PHP que abre un descriptor al arrancar (`repro.sh propio`, que lo imita
   con `auto_prepend_file`), el test falla en `:237` o, en el CI, a los 60 s en `:221`, con el texto en inglés del paquete
   y sin decir si el descriptor es del entorno o de la suite ni cómo arreglarlo.

5. **Producción: riesgo bajo, pero la caída a stock es silenciosa.** Revisado:
   - `worker`: `docker-compose.prod.yml:86-132` → `docker/docker-entrypoint.prod.sh:66` (`exec su-exec`) → supervisord →
     `docker/supervisord.conf:32` (`php /app/artisan horizon`). supervisord cierra en cada hijo los descriptores
     3..`minfds` antes del `exec` (`supervisor/process.py`, `_prepare_child_fds`; `minfds=1024` en
     `docker/supervisord.conf:8`).
   - `worker-lento`: `docker-compose.prod.yml:147-171`, `init: true` (docker-init no abre descriptores) → entrypoint →
     `php artisan horizon --environment=production-lento`.
   - El PHP CLI de la imagen (`Dockerfile:91`, `muni-php-runtime:1.13.6-php8.5`, más `gmp` en `Dockerfile:112`) arranca
     sin descriptores por encima del 2 y con un solo hilo; no carga zmq, grpc, swoole ni event (comprobado en
     `muni-php-runtime:1.13.6-php8.5-local` y en `seguridad-graneros-app`).
   - Pero si algún día algo no fuera seguro para el fork (una extensión nueva en la imagen base), el paquete correría
     stock y solo dejaría un `WARN` en `storage/logs/worker.log`. El runbook (`docs/DESPLIEGUE.md:778-780`) dice
     «Verificar, como el usuario del worker» sin el comando exacto, sin el contenedor y sin qué hacer si dice `stock`.

6. **Integración pendiente.** El restablecimiento del segundo factor (rama local
   `feature/claude-seg-restablecer-2fa-20261128`, punta `07ee93c5`, 11 commits sobre develop `960f1b52`, aprobado por dos
   casas: `~/Dev/reports/muni/seguridad-graneros-seg-restablecer-2fa.md`) va en R9. Ensayado con `git merge-tree`: fusiona
   sin conflictos (árbol `7d2d88dc`); `CHANGELOG.md` se combina solo, con las dos entradas bajo «Sin publicar».

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**. Es un arreglo de causa: quitar una extensión del CI, un ayudante
  estático de pruebas con tres funciones (lanzador, sonda, mensaje) y texto de runbook. No hay tres casos ni un
  acoplamiento probado que justifiquen un patrón.

## Tarea 1 — Integrar en R9 el restablecimiento del segundo factor (merge, sin reescribir nada)

Es código ya aprobado por dos casas: **no se edita, no se reformatea, no se «mejora»**.

1. En `$WT`: `git status --short` debe salir vacío (si no, parar y escribir `bloqueo.md`).
2. `git merge --no-ff feature/claude-seg-restablecer-2fa-20261128 -m "Integra en R9 el restablecimiento del segundo factor"`.
   Se espera sin conflictos. Si `CHANGELOG.md` o `docs/DESPLIEGUE.md` dieran conflicto, se conservan **las dos** partes
   enteras (las entradas de la rama bajo `## [Sin publicar]`, en su sección «Corregido»/«Agregado», y la entrada de
   queue-prefork intacta). Cualquier otro conflicto: `git merge --abort` y `bloqueo.md` con el archivo.
3. Sin atribución a IA en el mensaje. Sin push.

Criterios de aceptación:
- `git log --oneline -1 --merges` muestra el merge y `git merge-base --is-ancestor 07ee93c5 HEAD` sale 0.
- El código integrado es idéntico al aprobado:
  `git diff --exit-code 07ee93c5 HEAD -- $(git diff --name-only 960f1b52 07ee93c5 | grep -v -E '^(CHANGELOG\.md|docs/DESPLIEGUE\.md)$')`
  sale 0 (12 archivos).
- `CHANGELOG.md` conserva bajo `## [Sin publicar]` la entrada «Restablecer segundo factor» y la de queue-prefork
  («Los workers de Horizon pueden arrancar como forks…»).

Verificación (dos entradas con el número 1):
```bash
$V 1 'git merge-base --is-ancestor 07ee93c5 HEAD && git diff --exit-code 07ee93c5 HEAD -- $(git diff --name-only 960f1b52 07ee93c5 | grep -v -E "^(CHANGELOG\.md|docs/DESPLIEGUE\.md)$") && grep -q "Restablecer segundo factor" CHANGELOG.md && grep -q "queue-prefork" CHANGELOG.md'
$V 1 "$PEST tests/Feature/MetodoFuerte tests/Feature/Panel tests/Feature/QueuePrefork tests/Feature/DocumentacionAlDiaTest.php"
```
Salida esperada: la primera sale 0; la segunda, `0 failed`.

## Tarea 2 — Ayudante `EntornoDePrefork`: lanzador sin descriptores heredados, sonda y mensaje

Archivos nuevos:
- `tests/Unit/QueuePreforkEntornoLimpioTest.php` (primero, en rojo).
- `tests/Fixtures/QueuePrefork/EntornoDePrefork.php`.
- `tests/Fixtures/QueuePrefork/sonda-de-descriptores.php`.

### Test de aceptación completo (`tests/Unit/QueuePreforkEntornoLimpioTest.php`)

```php
<?php

declare(strict_types=1);

use Tests\Fixtures\QueuePrefork\EntornoDePrefork;

/*
 * queue-prefork solo forkea desde un proceso sin sockets, epoll ni eventfd abiertos
 * (`Tevkert\QueuePrefork\Support\Audit`). El 28-nov-2026 el test de integración cayó a
 * stock en el CI: el PHP de setup-php carga php-zmq, que abre un eventfd al arrancar.
 * Además, el Horizon de la prueba heredaba los descriptores abiertos de la suite.
 *
 * `EntornoDePrefork` lanza sin descriptores heredados, sondea lo que el propio PHP abre
 * al arrancar y explica el motivo. Estos tests no arrancan la aplicación.
 */

/** Lista `fd=destino` de los descriptores por encima del 2 del proceso que lo ejecuta. */
function comandoQueListaDescriptoresQueuePrefork(): array
{
    return [PHP_BINARY, '-r', 'foreach (scandir("/proc/self/fd") as $fd) { if (ctype_digit($fd) && (int) $fd > 2) { $d = @readlink("/proc/self/fd/".$fd); if ($d !== false) { echo $fd, "=", $d, "\n"; } } }'];
}

/**
 * Corre $comando con un socket abierto a propósito en su fd 9 y devuelve su STDOUT.
 *
 * @param  list<string>  $comando
 */
function correrConUnSocketEnElFd9QueuePrefork(array $comando): string
{
    $par = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);
    expect($par)->toBeArray();

    $proceso = proc_open(
        $comando,
        [0 => ['file', '/dev/null', 'r'], 1 => ['pipe', 'w'], 2 => ['file', '/dev/null', 'w'], 9 => $par[0]],
        $tubos,
    );
    expect($proceso)->toBeResource();

    $salida = (string) stream_get_contents($tubos[1]);
    fclose($tubos[1]);
    proc_close($proceso);

    return $salida;
}

it('sin el lanzador, el proceso hijo hereda el socket (control de que el test detecta)', function (): void {
    expect(correrConUnSocketEnElFd9QueuePrefork(comandoQueListaDescriptoresQueuePrefork()))
        ->toContain('9=socket:');
});

it('el lanzador cierra todo descriptor heredado por encima del 2 antes de ejecutar el comando', function (): void {
    $comando = EntornoDePrefork::sinDescriptoresHeredados(comandoQueListaDescriptoresQueuePrefork());

    expect($comando[0])->toBe('bash')
        ->and(array_slice($comando, -3))->toBe(comandoQueListaDescriptoresQueuePrefork());

    $salida = correrConUnSocketEnElFd9QueuePrefork($comando);

    expect($salida)->not->toContain('9=')
        ->not->toContain('socket:');
});

it('el lanzador conserva el pid: el proceso lanzado ES el comando, no un shell intermedio', function (): void {
    $proceso = new Symfony\Component\Process\Process(
        ['setsid', ...EntornoDePrefork::sinDescriptoresHeredados([PHP_BINARY, '-r', 'echo getmypid();'])]
    );
    $proceso->start();
    $pid = $proceso->getPid();
    $proceso->wait();

    expect($proceso->getExitCode())->toBe(0)
        ->and((int) $proceso->getOutput())->toBe($pid);
});

it('la sonda delata lo que el propio PHP abre al arrancar, aunque no herede nada', function (): void {
    $prepend = tempnam(sys_get_temp_dir(), 'qp-prepend-');
    file_put_contents($prepend, '<?php $GLOBALS["__qp_prueba"] = stream_socket_pair(STREAM_PF_UNIX, STREAM_SOCK_STREAM, 0);');

    try {
        $motivos = EntornoDePrefork::descriptoresInsegurosAlArrancar(['-d', 'auto_prepend_file='.$prepend]);
    } finally {
        @unlink($prepend);
    }

    $sockets = array_values(array_filter($motivos, fn (string $motivo): bool => preg_match('/^fd \d+: socket /', $motivo) === 1));

    expect(count($sockets))->toBeGreaterThanOrEqual(2, 'la sonda no vio el par de sockets: '.implode('; ', $motivos));
});

it('la sonda devuelve una lista de textos', function (): void {
    $motivos = EntornoDePrefork::descriptoresInsegurosAlArrancar();

    expect($motivos)->toBeArray()
        ->and(array_is_list($motivos))->toBeTrue();
    foreach ($motivos as $motivo) {
        expect($motivo)->toBeString()->toStartWith('fd ');
    }
});

it('el mensaje nombra los descriptores, la causa, la extensión sospechosa y el arreglo', function (): void {
    $mensaje = EntornoDePrefork::explicar(['fd 3: anon_inode:[eventfd]', 'fd 7: socket socket:[1]'], ['Core', 'redis', 'zmq']);

    expect($mensaje)
        ->toContain('fd 3: anon_inode:[eventfd]')
        ->toContain('fd 7: socket socket:[1]')
        ->toContain('al arrancar')
        ->toContain('stock')
        ->toContain('zmq')
        ->toContain('setup-php')
        ->toContain('QUEUE_PREFORK_ALLOW_DESCRIPTORS');
});

it('sin extensión sospechosa cargada, el mensaje manda a mirar php -m', function (): void {
    $mensaje = EntornoDePrefork::explicar(['fd 3: anon_inode:[eventfd]'], ['Core', 'redis']);

    expect($mensaje)->toContain('php -m')
        ->toContain('fd 3: anon_inode:[eventfd]');
});
```

### Contrato de `Tests\Fixtures\QueuePrefork\EntornoDePrefork` (`final`, solo métodos estáticos)

```php
/**
 * @param  list<string>  $comando
 * @return list<string>  ['bash', '-c', <guion>, 'bash', ...$comando]
 */
public static function sinDescriptoresHeredados(array $comando): array

/**
 * @param  list<string>  $opcionesDePhp  opciones para el PHP de la sonda (p. ej. ['-d', 'auto_prepend_file=…'])
 * @return list<string>  motivos «fd N: tipo»; vacío si el PHP arranca limpio
 */
public static function descriptoresInsegurosAlArrancar(array $opcionesDePhp = []): array

/**
 * @param  list<string>  $motivos
 * @param  list<string>|null  $extensiones  las cargadas; null = get_loaded_extensions()
 */
public static function explicar(array $motivos, ?array $extensiones = null): string
```

Fragmentos críticos, exactos:
- Guion de bash (probado en el host y en la imagen de test; **sin** redirecciones dentro del `eval`, porque bash guarda
  el descriptor original en uno alto mientras dura una redirección y el bucle lo cerraría):
  ```
  for d in /proc/self/fd/*; do n=${d##*/}; case "$n" in 0|1|2) ;; *) eval "exec $n>&-" ;; esac; done; exec "$@"
  ```
  Tiene que ser `bash`, no `sh`: dash no acepta descriptores de dos dígitos en una redirección. El `exec "$@"` final
  conserva el pid (lo exige el test y lo necesita el test de integración, que mata por pid).
- `descriptoresInsegurosAlArrancar()` corre, con `Symfony\Component\Process\Process` (directorio de trabajo: la raíz del
  repo; tiempo máximo 30 s; `mustRun()`), el comando
  `self::sinDescriptoresHeredados([PHP_BINARY, ...$opcionesDePhp, __DIR__.'/sonda-de-descriptores.php'])` y devuelve el
  JSON de su STDOUT decodificado (`JSON_THROW_ON_ERROR`). Tiene que ser un **archivo**, no `php -r`: `auto_prepend_file`
  no corre con `-r`.
- `sonda-de-descriptores.php`: `declare(strict_types=1);`, carga `dirname(__DIR__, 3).'/vendor/autoload.php'` e imprime
  `json_encode(\Tevkert\QueuePrefork\Support\Audit::descriptors([]), JSON_THROW_ON_ERROR)`. Es la misma auditoría que
  usa el paquete: no se reimplementa la clasificación.
- `explicar()` devuelve un texto en español que contiene: cada motivo tal cual; que los abre el propio PHP **«al
  arrancar»** (una extensión), porque la sonda corre sin descriptores heredados de la suite; que con eso queue-prefork
  corre **stock**; las extensiones sospechosas cargadas (intersección, sin distinguir mayúsculas, de `$extensiones` con
  `['zmq', 'grpc', 'swoole', 'openswoole', 'event', 'ev', 'uv']`) o, si no hay ninguna, que se revise `php -m`; y el
  arreglo: desactivar la extensión para el CLI (en el CI, `:zmq` en `extensions` de `setup-php`), **no** permitirla con
  `QUEUE_PREFORK_ALLOW_DESCRIPTORS`.
- Ninguno de los tres métodos lee ni imprime `/proc/*/cmdline` (lo vigila `tests/Unit/QueuePreforkSinArgvAjenoTest.php`).

Verificación:
```bash
$V 2 --rojo "$PEST tests/Unit/QueuePreforkEntornoLimpioTest.php"      # antes de escribir el ayudante: falla
$V 2 "$PEST tests/Unit/QueuePreforkEntornoLimpioTest.php tests/Unit/QueuePreforkSinArgvAjenoTest.php"   # 0 failed
$V 2 'php vendor/bin/pint --test tests/Unit/QueuePreforkEntornoLimpioTest.php tests/Fixtures/QueuePrefork'   # passed
```
Commit: `test: lanzador sin descriptores heredados y sonda del PHP para el test de prefork`
(`git commit --only -- tests/Unit/QueuePreforkEntornoLimpioTest.php tests/Fixtures/QueuePrefork/EntornoDePrefork.php tests/Fixtures/QueuePrefork/sonda-de-descriptores.php`).

## Tarea 3 — El test de integración lanza Horizon limpio y falla rápido con el motivo

Archivos: `tests/Feature/QueuePrefork/HorizonPreforkProcesaJobsTest.php`, `tests/Unit/QueuePreforkEntornoLimpioTest.php`.

Primero, agregar al final de `tests/Unit/QueuePreforkEntornoLimpioTest.php` (queda en rojo):

```php
it('el test de integración lanza Horizon sin descriptores heredados y sondea el PHP antes', function (): void {
    $codigo = (string) file_get_contents(dirname(__DIR__).'/Feature/QueuePrefork/HorizonPreforkProcesaJobsTest.php');

    expect($codigo)
        ->toContain('EntornoDePrefork::sinDescriptoresHeredados(')
        ->toContain('EntornoDePrefork::descriptoresInsegurosAlArrancar(')
        ->toContain('EntornoDePrefork::explicar(')
        ->toContain("'setsid'");

    // La auditoría de descriptores del paquete no se apaga para pasar el test.
    $this->assertStringNotContainsString('ALLOW_DESCRIPTORS', $codigo);
    $this->assertStringNotContainsString('THREAD_AUDIT', $codigo);
});
```

Cambios en `beforeEach` de `HorizonPreforkProcesaJobsTest.php` (y nada más de ese archivo salvo el `use` y comentarios):

1. Después de `DB::disconnect();` y antes de crear el `Process`:
   ```php
   $inseguros = EntornoDePrefork::descriptoresInsegurosAlArrancar();
   if ($inseguros !== []) {
       $motivo = EntornoDePrefork::explicar($inseguros);
       // A STDERR además del mensaje: Pest recorta los mensajes en su salida compacta.
       fwrite(STDERR, "\n===== queue-prefork / entorno inseguro =====\n".$motivo."\n===== fin =====\n");
       $this->fail($motivo);
   }
   ```
   Con eso el test falla **antes** de lanzar Horizon (segundos, no 60 s) y `afterEach` ya tolera `$this->horizon` sin definir.
2. El comando del `Process` pasa a ser
   `['setsid', ...EntornoDePrefork::sinDescriptoresHeredados([PHP_BINARY, 'artisan', 'horizon', '--environment=prefork-prueba'])]`.
   El resto de los argumentos del `Process` (directorio, entorno, sin entrada, sin tiempo máximo) no cambia.
3. El comentario de `:112-114` se actualiza: `DB::disconnect()` se conserva (las aserciones de conexiones propias lo
   suponen), y lo que quede abierto lo cierra el lanzador.
4. El comentario del encabezado del archivo menciona en una línea la sonda y el lanzador.
5. No se agrega `QUEUE_PREFORK_ALLOW_DESCRIPTORS` ni `QUEUE_PREFORK_THREAD_AUDIT` al entorno del proceso.

Criterios de aceptación (los tres se comprueban con comandos):
- **Normal:** el test de integración pasa (Horizon en prefork).
- **Descriptor heredado** (`repro.sh heredado`: lanza Pest con un socket abierto en el fd 9; hoy falla con
  `unsafe template: fd 9: socket`): con el lanzador, el test **pasa**.
- **Descriptor propio del PHP** (`comprobar-propio.sh`: PHP con un `auto_prepend_file` que abre un par de sockets,
  imitando a php-zmq; hoy falla sin explicar la causa): el test **falla en menos de 40 s** y la salida trae el bloque
  `queue-prefork / entorno inseguro`, «al arrancar» y `fd N: socket`. El script sale 0 solo en ese caso.

Los scripts de `repro/` ya existen (los dejó el arquitecto, fuera del control de versiones): **no se editan**.

Verificación:
```bash
$V 3 --rojo "$REPRO/repro.sh $WT heredado tests/Feature/QueuePrefork"     # antes del cambio: falla (stock por fd 9)
$V 3 --rojo "$REPRO/comprobar-propio.sh"                                   # antes del cambio: «MAL: falta el bloque»
$V 3 "$PEST tests/Feature/QueuePrefork tests/Unit/QueuePreforkEntornoLimpioTest.php tests/Unit/QueuePreforkSinArgvAjenoTest.php"   # 0 failed
$V 3 "$REPRO/repro.sh $WT heredado tests/Feature/QueuePrefork"            # 1 passed
$V 3 "$REPRO/comprobar-propio.sh"                                          # «BIEN: falla rapido y con el motivo»
$V 3 'php vendor/bin/pint --test tests/Feature/QueuePrefork tests/Unit/QueuePreforkEntornoLimpioTest.php'
```
Commit: `test: el test de prefork lanza Horizon sin descriptores heredados y dice por qué el PHP no sirve`.

## Tarea 4 — El job de Pest del CI no carga php-zmq

Archivos: `tests/Unit/QueuePreforkSinZmqEnElCiTest.php` (nuevo, primero, en rojo), `.github/workflows/ci.yml`.

### Test de aceptación completo (`tests/Unit/QueuePreforkSinZmqEnElCiTest.php`)

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/*
 * El PHP que instala setup-php trae php-zmq activado, y php-zmq abre un eventfd al
 * arrancar PHP: queue-prefork lo ve («template unsafe: fd N: anon_inode:[eventfd]») y
 * corre stock, así que el test de integración fallaba en el CI (28-nov-2026) y pasaba
 * en local y en la imagen de producción, que no tienen zmq.
 *
 * El job que corre el grupo `prefork` desactiva zmq (`:zmq` en `extensions`). Permitir
 * el descriptor con QUEUE_PREFORK_ALLOW_DESCRIPTORS taparía el síntoma: no va.
 */

it('el job que corre el test de prefork desactiva php-zmq en setup-php', function (): void {
    /** @var array{jobs: array<string, array{steps?: list<array<string, mixed>>}>} $ci */
    $ci = Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/ci.yml');

    $conPrefork = [];
    foreach ($ci['jobs'] as $nombre => $trabajo) {
        foreach ($trabajo['steps'] ?? [] as $paso) {
            if (str_contains((string) ($paso['run'] ?? ''), '--group=prefork')) {
                $conPrefork[$nombre] = $trabajo;
            }
        }
    }

    expect($conPrefork)->not->toBeEmpty('Ningún job del CI corre el grupo prefork.');

    foreach ($conPrefork as $nombre => $trabajo) {
        $setup = null;
        foreach ($trabajo['steps'] ?? [] as $paso) {
            if (str_starts_with((string) ($paso['uses'] ?? ''), 'shivammathur/setup-php@')) {
                $setup = $paso;
            }
        }

        expect($setup)->not->toBeNull("El job {$nombre} no usa setup-php.");

        $extensiones = array_map(trim(...), explode(',', (string) ($setup['with']['extensions'] ?? '')));

        // De PHPUnit y no `expect()->toContain()`: en Pest 4 es variádico y el mensaje sería otra aguja.
        $this->assertContains(':zmq', $extensiones, "El job {$nombre} corre el test de prefork con php-zmq cargado.");
    }
});

it('el CI no permite descriptores a queue-prefork para pasar el test', function (): void {
    $ci = (string) file_get_contents(dirname(__DIR__, 2).'/.github/workflows/ci.yml');

    $this->assertStringNotContainsString('QUEUE_PREFORK_ALLOW_DESCRIPTORS', $ci);
});
```

Cambio en `.github/workflows/ci.yml`, **solo** en el `Setup PHP` del job `tests` (`:301-307`; los otros tres `Setup PHP`
no se tocan): la línea de extensiones queda
`extensions: pdo_mysql, redis, gd, intl, zip, pcntl, bcmath, gmp, opcache, :zmq` (en setup-php, el prefijo `:` desactiva
una extensión compartida), con un comentario encima de dos o tres líneas: el PHP de setup-php trae php-zmq, que abre un
eventfd al arrancar; queue-prefork lo rechaza y Horizon corre stock; producción no lo tiene; lo ata
`tests/Unit/QueuePreforkSinZmqEnElCiTest.php`. Nada más cambia en el workflow (ni el paso de Pest ni el del grupo
`prefork`: los ata `tests/Unit/QueuePreforkFueraDelParaleloTest.php`).

Verificación:
```bash
$V 4 --rojo "$PEST tests/Unit/QueuePreforkSinZmqEnElCiTest.php"     # antes de tocar ci.yml: falla
$V 4 "$PEST tests/Unit/QueuePreforkSinZmqEnElCiTest.php tests/Unit/QueuePreforkFueraDelParaleloTest.php tests/Unit/WorkflowDeDespliegueTest.php"   # 0 failed
$V 4 'php vendor/bin/pint --test tests/Unit/QueuePreforkSinZmqEnElCiTest.php && git diff --stat 2f8007b8 HEAD -- .github/workflows/ci.yml'
```
Commit: `ci: el job de Pest no carga php-zmq, que dejaba a queue-prefork en stock`.

Límite conocido: que `:zmq` baste en el runner solo se confirma cuando corra el CI (no hay push en este plan). Si otra
extensión abriera un descriptor, el test de la Tarea 3 lo dirá en segundos, con el descriptor y las sospechosas.

## Tarea 5 — Runbook de encendido y CHANGELOG

Archivos: `tests/Unit/QueuePreforkRunbookDeEncendidoTest.php` (nuevo, primero, en rojo), `docs/DESPLIEGUE.md`,
`CHANGELOG.md`.

### Test de aceptación completo (`tests/Unit/QueuePreforkRunbookDeEncendidoTest.php`)

```php
<?php

declare(strict_types=1);

/*
 * queue-prefork cae a stock sin romper nada: solo deja un aviso en el log. Encenderlo
 * sin comprobar deja al sistema creyendo que ahorra memoria. El runbook dice el comando
 * exacto, en qué contenedor, qué tiene que decir y dónde está el motivo si dice stock.
 */

function seccionDeQueuePreforkDelRunbook(): string
{
    $doc = (string) file_get_contents(dirname(__DIR__, 2).'/docs/DESPLIEGUE.md');
    $inicio = strpos($doc, '### Workers preforkeados (queue-prefork)');
    expect($inicio)->not->toBeFalse('docs/DESPLIEGUE.md perdió la sección de queue-prefork');

    $resto = substr($doc, (int) $inicio + 4);
    $fin = strpos($resto, "\n### ");

    return $fin === false ? $resto : substr($resto, 0, $fin);
}

it('el runbook manda a correr el doctor dentro de cada contenedor de cola y dice qué debe responder', function (): void {
    $seccion = seccionDeQueuePreforkDelRunbook();

    expect($seccion)
        ->toContain('docker exec -u www-data seguridad-graneros-app-worker php artisan queue-prefork:doctor')
        ->toContain('docker exec -u www-data seguridad-graneros-app-worker-lento php artisan queue-prefork:doctor')
        ->toContain('`prefork`')
        ->toContain('hp-template');
});

it('el runbook dice dónde está el motivo si corre stock y que no se tapa permitiendo descriptores', function (): void {
    $seccion = seccionDeQueuePreforkDelRunbook();

    expect($seccion)
        ->toContain('stock mode')
        ->toContain('storage/logs/worker.log')
        ->toContain('template unsafe')
        ->toContain('QUEUE_PREFORK_ALLOW_DESCRIPTORS')
        ->toContain('QUEUE_PREFORK=false');
});

it('los contenedores que nombra el runbook son los del compose', function (): void {
    $raiz = dirname(__DIR__, 2);

    expect((string) file_get_contents($raiz.'/docker-compose.yml'))->toContain('container_name: seguridad-graneros-app-worker')
        ->and((string) file_get_contents($raiz.'/docker-compose.prod.yml'))->toContain('container_name: seguridad-graneros-app-worker-lento');
});
```

Cambio en `docs/DESPLIEGUE.md`, sección «Workers preforkeados (queue-prefork)»: reemplazar la viñeta **Verificar**
(`:778-780`) por una viñeta **«Verificar después de encender (obligatorio)»** que diga, en el estilo del documento:
- Por qué: si algo no es seguro para el fork, el paquete corre stock sin romper nada y solo avisa en el log.
- Paso 1, en los dos contenedores:
  `docker exec -u www-data seguridad-graneros-app-worker php artisan queue-prefork:doctor` y
  `docker exec -u www-data seguridad-graneros-app-worker-lento php artisan queue-prefork:doctor`; la línea `Horizon`
  debe decir `prefork`. Si dice `stock`, el doctor lista el motivo.
- Paso 2: el doctor examina su propio proceso, no al maestro que ya corre; por eso además
  `docker exec seguridad-graneros-app-worker pgrep -f hp-template` (y lo mismo en `worker-lento`) tiene que devolver al
  menos un pid, y `php artisan queue-prefork:status` muestra los templates.
- Si corre stock: el motivo está en `storage/logs/worker.log` (`worker`) o en `docker logs
  seguridad-graneros-app-worker-lento`, en la línea `stock mode (…)` o `the Horizon master runs as before: …`.
  `template unsafe: fd N: …` significa que una extensión de PHP abrió un socket o eventfd al arrancar (pasó en el CI con
  php-zmq) o que el proceso heredó uno: se vuelve a `QUEUE_PREFORK=false` y se revisa la imagen; **no** se permite con
  `QUEUE_PREFORK_ALLOW_DESCRIPTORS` sin auditar que el descriptor es seguro tras un fork.
- Estado comprobado el 29-nov-2026: el PHP CLI de la imagen arranca sin descriptores por encima del 2; supervisord cierra
  los descriptores heredados de sus hijos y `init: true` no abre ninguno.
- Se conserva la frase de los healthchecks (`pgrep -f 'artisan horizon$'` siguen valiendo).

Cambio en `CHANGELOG.md`, dentro de la entrada existente de queue-prefork bajo `## [Sin publicar]` → «Cambiado»: la frase
final «Para verificar, como el usuario del worker: `php artisan queue-prefork:doctor` y `php artisan
queue-prefork:status`.» se reemplaza por una que diga que, tras encender, hay que comprobar en `worker` y `worker-lento`
que la línea `Horizon` de `php artisan queue-prefork:doctor` diga `prefork` y que exista el proceso `hp-template`, porque
si algo no es seguro para el fork el paquete corre stock y solo avisa en el log. Se conserva «Detalle en
`docs/DESPLIEGUE.md`». No se agrega otra entrada.

Verificación:
```bash
$V 5 --rojo "$PEST tests/Unit/QueuePreforkRunbookDeEncendidoTest.php"    # antes de tocar el runbook: falla
$V 5 "$PEST tests/Unit/QueuePreforkRunbookDeEncendidoTest.php tests/Unit/QueuePreforkContenedoresTest.php tests/Unit/QueuePreforkApagadoPorDefectoTest.php tests/Feature/DocumentacionAlDiaTest.php tests/Feature/Auditoria/C7DespliegueConPasosDeLaAuditoriaTest.php"   # 0 failed
$V 5 'php vendor/bin/pint --test tests/Unit/QueuePreforkRunbookDeEncendidoTest.php'
```
Commit: `docs: tras encender queue-prefork se comprueba que Horizon corre en prefork, y dónde está el motivo si no`.

## Verificación final

```bash
$V final "$PEST tests/Feature/QueuePrefork tests/Feature/MetodoFuerte tests/Feature/Panel tests/Feature/DocumentacionAlDiaTest.php tests/Unit"   # 0 failed
$V final 'red-team-fuzzer .'
$V final 'universal-pattern-detector --with-semgrep .'
$V final 'git status --short'      # vacío
```

Reglas para quien construye:
- Un commit local por tarea, mensaje en español con el porqué, `git commit --only -- <rutas>` (salvo el merge de la
  Tarea 1). **Sin** `Co-Authored-By` ni atribución a IA. Sin push, sin `gh`, sin PR.
- No tocar `vendor/`, `config/`, `app/`, `docker*`, `.env*`, `phpunit.xml`, los scripts de `repro/` ni la skill del
  arquitecto (`~/.claude/skills/…`). No editar el plan.
- No meter en ningún archivo literales que parezcan secretos (el pre-push corre strix-guard por commit).
- Si un comando de verificación no se puede cumplir, no se cambia el test de aceptación: se escribe `bloqueo.md`.

## Fuera de alcance

- Cualquier cambio al paquete `tevkert/queue-prefork`, a `config/queue-prefork.php` o a `QUEUE_PREFORK_ALLOW_DESCRIPTORS`.
- Los otros tres `Setup PHP` del workflow y cualquier otro paso del CI.
- Quitar `DB::disconnect()` del test de integración o cambiar sus aserciones de conexiones.
- Reescribir, reformatear o ampliar el código del restablecimiento del segundo factor (pendientes en su informe).
- Encender queue-prefork en producción, desplegar, push, PR.
- Que la sonda respete `allow_descriptors`: hoy va vacío y el plan lo mantiene así.

PLAN_LISTO
