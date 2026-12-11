# Plan: dejar PHPStan nivel 8 en verde tras subir Laravel 13.44.1 sin perder la validación de argumentos de consola

Solo local: commits locales, sin push.

Repo `muni-graneros/rrhh-graneros`, worktree `/home/cesar/ai-worktrees/rrhh-graneros-deps`, rama
`bugfix/claude-deps-20261128` (PR #131 a `develop`). Slug del carril: `phpstan`.

## Diagnóstico

El CI corre, en `.github/workflows/ci.yml:116-117` (paso «Análisis estático (PHPStan nivel 8, sin baseline)», PHP 8.5):

```
./vendor/bin/phpstan analyse --memory-limit=1G --no-progress
```

Reproducido en local con el contenedor PHP 8.5 (`/home/cesar/ai-worktrees/dev26/php85`), salida real, código de salida 1:

```
Note: Using configuration file /home/cesar/ai-worktrees/rrhh-graneros-deps/phpstan.neon.
 ------ -----------------------------------------------------------------------
  Line   Console/Commands/GeocodeAddresses.php
 ------ -----------------------------------------------------------------------
  26     Call to function is_string() with string will always evaluate to
         true.
         🪪  function.alreadyNarrowedType
         💡  Because the type is coming from a PHPDoc, you can turn off this
         check by setting treatPhpDocTypesAsCertain: false in your phpstan.neo
         n.
 ------ -----------------------------------------------------------------------

 ------ -----------------------------------------------------------------------
  Line   Console/Commands/ImportarLegado.php
 ------ -----------------------------------------------------------------------
  55     Call to function is_string() with string will always evaluate to
         true.
         🪪  function.alreadyNarrowedType
         💡  Because the type is coming from a PHPDoc, you can turn off this
         check by setting treatPhpDocTypesAsCertain: false in your phpstan.neo
         n.
 ------ -----------------------------------------------------------------------

 [ERROR] Found 2 errors
```

La misma corrida con `--error-format=raw` (formato que usa el rojo estricto de abajo):

```
/home/cesar/ai-worktrees/rrhh-graneros-deps/app/Console/Commands/GeocodeAddresses.php:26:Call to function is_string() with string will always evaluate to true.
/home/cesar/ai-worktrees/rrhh-graneros-deps/app/Console/Commands/ImportarLegado.php:55:Call to function is_string() with string will always evaluate to true.
```

Causa, con archivo:línea:

- `app/Console/Commands/GeocodeAddresses.php:25-30`: `$modelClass = $this->argument('model');` seguido de
  `if (! is_string($modelClass)) { … return self::FAILURE; }`. `model` es un argumento obligatorio (`GeocodeAddresses.php:15`).
- `app/Console/Commands/ImportarLegado.php:54-59`: `$ruta = $this->argument('ruta');` seguido de
  `if (! is_string($ruta)) { … return self::FAILURE; }`. `ruta` es un argumento obligatorio (`ImportarLegado.php:38`).
- Con las versiones de esta rama (laravel/framework v13.44.1, larastan v3.15.0, phpstan 2.3.7), larastan tipa
  `Command::argument('<obligatorio no array>')` como `string`
  (`vendor/larastan/larastan/src/Internal/ConsoleApplicationHelper.php:63-68`), leyendo la firma del comando. Que el
  error diga «with string» confirma que larastan sí levantó la aplicación de consola en la medición (contenedor sin red
  y PHP 8.4 del host): si no la levantara caería al tipo del docblock (`array|string|float|int|bool|null`,
  `vendor/laravel/framework/src/Illuminate/Console/Concerns/InteractsWithIO.php:89`) y el error no existiría.
- Ese tipo es más estrecho que la realidad: `vendor/symfony/console/Input/Input.php:66` solo exige que la clave del
  argumento exista, así que una llamada programática (`Artisan::call('rrhh:importar-legado', ['ruta' => null])`,
  o un array) entrega a `handle()` un valor que no es texto. Las dos guardas cubren ese caso y **se conservan**.
  Sin la de `ImportarLegado`, un `null` dejaría la ruta en `''` y el comando leería `/calendario.json` y `/flegal.json`.
- No está en rojo y no se toca: `GeocodeAddresses.php:41` (validación de `--address`, `--lat`, `--lng`, que son de
  valor opcional y pueden llegar `null`).

No se determinó cuál de los paquetes subidos (framework o larastan) volvió visible el error; la corrección no depende
de eso ni de si larastan logra o no levantar el kernel.

## Patrones de diseño (Refactoring Guru)

No. El cambio es de una línea por archivo: leer el argumento desde el `InputInterface` de Symfony
(`$this->input->getArgument()`, que devuelve `mixed`, `vendor/symfony/console/Input/Input.php:88`) en vez de
`$this->argument()`, que hace exactamente esa llamada por dentro
(`vendor/laravel/framework/src/Illuminate/Console/Concerns/InteractsWithIO.php:97`). El comportamiento en ejecución es
idéntico y la guarda `is_string()` vuelve a ser una validación legítima para el analizador. No hay variación,
jerarquía ni duplicación que justifique un patrón. No se usa `@phpstan-ignore`, baseline ni
`treatPhpDocTypesAsCertain: false`: el CI es «sin baseline» a propósito.

## Tarea 1: leer `model` y `ruta` desde `$this->input` y fijar la validación con un test

### Tests de aceptación

Test de caracterización nuevo (pasa antes y después del cambio: fija el comportamiento que NO debe cambiar). El rojo
de la tarea es PHPStan. Crear `tests/Unit/ArgumentosDeConsolaNoTextoTest.php` con este contenido literal:

```php
<?php

declare(strict_types=1);

use Illuminate\Console\Command;
use Tests\TestCase;

/**
 * Test de caracterización: los argumentos `ruta` y `model` son obligatorios y por la
 * línea de comandos siempre llegan como texto, pero una llamada programática
 * (`Artisan::call('…', ['ruta' => null])`) puede entregar cualquier cosa: Symfony solo
 * exige que la clave exista. Los dos comandos lo rechazan con un mensaje claro antes
 * de tocar nada. No usa la base: ambos cortan antes de consultar.
 */
uses(TestCase::class);

it('rechaza rrhh:importar-legado cuando el argumento ruta no es texto', function () {
    $this->artisan('rrhh:importar-legado', ['ruta' => null])
        ->expectsOutputToContain("El argumento 'ruta' debe ser texto.")
        ->assertExitCode(Command::FAILURE);
});

it('rechaza geo:geocode cuando el argumento model no es texto', function () {
    $this->artisan('geo:geocode', ['model' => ['App\\Models\\User']])
        ->expectsOutputToContain("El argumento 'model' debe ser texto.")
        ->assertExitCode(Command::FAILURE);
});
```

Medido por el arquitecto (mismo contenido, ejecutado desde una copia temporal ya borrada, contenedor PHP 8.5 sin red):
arranca sin base de datos, `Tests: 2 warnings (4 assertions)`, salida 0. Los 2 avisos son
`file_get_contents(…/.env): Failed to open stream` porque este worktree no tiene `.env`; no son fallos y NO se
«arreglan» creando un `.env`. `pint --test` sobre ese contenido: PASS.

### Pasos exactos

1. Rojo previo estricto (antes de editar nada): correr el primer comando de «Verificación».
2. Crear `tests/Unit/ArgumentosDeConsolaNoTextoTest.php` con el contenido de arriba y correr su comando de
   verificación: debe salir 0 ya ahora (es caracterización).
3. `app/Console/Commands/GeocodeAddresses.php`, línea 25. Cambiar SOLO esa línea:

   ```php
   // antes
           $modelClass = $this->argument('model');
   // después
           $modelClass = $this->input->getArgument('model');
   ```

   Las líneas 26-30 (`if (! is_string($modelClass)) { … }`) y todo lo demás quedan intactos.

4. `app/Console/Commands/ImportarLegado.php`, línea 54. Cambiar SOLO esa línea:

   ```php
   // antes
           $ruta = $this->argument('ruta');
   // después
           $ruta = $this->input->getArgument('ruta');
   ```

   Las líneas 55-60 (la guarda y `$ruta = rtrim($ruta, '/');`) y todo lo demás quedan intactos.

5. No tocar nada más: ni `phpstan.neon`, ni workflows, ni otros tests, ni `composer.*`, ni crear `.env`. No añadir
   `@phpstan-ignore` ni baseline.
6. Correr las verificaciones en verde de abajo. Si PHPStan reporta un error distinto de los dos del diagnóstico,
   detenerse y reportarlo; no «arreglarlo» fuera del alcance.
7. Commit local (sin push, sin atribución a IA). El test es un archivo nuevo sin seguimiento: `commit --only` no
   acepta rutas desconocidas para git, así que primero se agrega solo ese archivo:

   ```
   git -c core.fsmonitor= add -- tests/Unit/ArgumentosDeConsolaNoTextoTest.php
   git -c core.fsmonitor= commit --only -m "fix(phpstan): lee los argumentos de consola desde el input para conservar su validación

   Con Laravel 13.44.1 y larastan 3.15, argument() de un argumento obligatorio es string para
   el analizador y PHPStan nivel 8 (sin baseline) rechazaba el is_string() que lo valida. Pero
   una llamada programática sí puede entregar null o un array: se lee desde el InputInterface
   (mixed), que es lo que argument() hace por dentro, y un test fija el rechazo." -- app/Console/Commands/GeocodeAddresses.php app/Console/Commands/ImportarLegado.php tests/Unit/ArgumentosDeConsolaNoTextoTest.php
   ```

   El repo tiene `core.hooksPath=.githooks`: `.githooks/pre-commit` corre gitleaks, Pint y PHPStan con el PHP del
   host (8.4.28) sobre los `.php` del commit. **Si el pre-commit falla, detenerse y reportar; prohibido `--no-verify`.**
   Medido por el arquitecto con el PHP del host: `bash .githooks/pre-commit` sin nada en el índice sale 0 (gitleaks
   «no leaks found»); `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` sobre los dos comandos actuales
   sale 1 con los mismos dos errores, y sobre copias con la corrección de los pasos 3 y 4 sale 0 (`[OK] No errors`);
   `./vendor/bin/pint --test` sobre los dos comandos sale 0. El hook completo con los archivos en el índice no se
   ejecutó (el arquitecto no edita código ni commitea).

### Verificación (cada una con `verificar.sh … 1`)

Desde `/home/cesar/ai-worktrees/rrhh-graneros-deps`, con `S=~/.claude/skills/minimax-con-arquitecto-claude/scripts`.
Todo comando pesado va envuelto en `~/bin/carga-segura plan-rrhh --` (hace fila; puede tardar en arrancar).

Rojo previo estricto, ANTES de editar (sin `--rojo`: el comando sale 0 solo si PHPStan reporta exactamente los dos
errores esperados). Va sin `pipefail` a propósito: con `pipefail` el código 1 de PHPStan tumba la tubería aunque el
conteo sea 2 (medido: salía 1). Ejecutado por el arquitecto: salida 0.

```
bash $S/verificar.sh phpstan 1 '~/bin/carga-segura plan-rrhh -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress --error-format=raw | grep -c "is_string() with string will always evaluate to true" | grep -qx 2'
```

Verde, DESPUÉS de editar:

```
bash $S/verificar.sh phpstan 1 '~/bin/carga-segura plan-rrhh -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
bash $S/verificar.sh phpstan 1 '~/bin/carga-segura plan-rrhh -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/ArgumentosDeConsolaNoTextoTest.php'
bash $S/verificar.sh phpstan 1 '~/bin/carga-segura plan-rrhh -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test'
```

Resultados medidos por el arquitecto:

- PHPStan del CI, estado actual: salida 1, `[ERROR] Found 2 errors`. Sobre copias de los dos archivos con la
  corrección (mismo `phpstan.neon`, contenedor 8.5): salida 0, `[OK] No errors`. El análisis completo de `app` con la
  corrección aplicada no se pudo ejecutar; debe dar salida 0.
- Test: salida 0, `2 warnings (4 assertions)` (ver arriba), ejecutado desde una ruta temporal, no desde `tests/Unit`.
- Pint (`pint --test`, otro paso del mismo job del CI): salida 0, `PASS … 290 files` hoy; PASS también sobre el test
  nuevo y las copias corregidas.

## Final

Comandos para `verificar.sh phpstan final`:

```
bash $S/verificar.sh phpstan final '~/bin/carga-segura plan-rrhh -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress'
bash $S/verificar.sh phpstan final '~/bin/carga-segura plan-rrhh -- /home/cesar/ai-worktrees/dev26/php85 ./vendor/bin/pint --test'
bash $S/verificar.sh phpstan final '~/bin/carga-segura plan-rrhh -- bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh rrhh-graneros /home/cesar/ai-worktrees/rrhh-graneros-deps'
bash $S/verificar.sh phpstan final '~/bin/carga-segura plan-rrhh -- red-team-fuzzer .'
bash $S/verificar.sh phpstan final 'set -o pipefail; ~/bin/carga-segura plan-rrhh -- universal-pattern-detector --with-semgrep . | { ! grep -E "^\[[0-9]+\] \[(ALTO|MEDIO)\] (app/Console/Commands/(GeocodeAddresses|ImportarLegado)\.php|tests/Unit/ArgumentosDeConsolaNoTextoTest\.php):"; }'
```

Línea base medida hoy (antes del arreglo) y resultado esperado:

- PHPStan del CI: salida 1 (los dos errores). Tras la Tarea 1: salida 0.
- Pint: salida 0. Debe seguir en 0.
- Suite Unit: salida 0, `Tests: 20 skipped, 181 passed (3631 assertions)`, «suite Unit verde». No hay línea base
  `base-fallos-rrhh.txt`, así que el script exige salida 0 de Pest. Tras la tarea la suite incluye el test nuevo: se
  esperan 2 tests más, con los 2 avisos del `.env` ausente, y salida 0.
- `red-team-fuzzer .`: salida 0, «Hallazgos: 0 ALTO, 0 MEDIO» (diff contra e7d61db7a676, 27 archivos).
- `universal-pattern-detector --with-semgrep .`: el detector sale 0 con «0 ALTO, 14 MEDIO, 35 BAJO», todos en
  `public/js/filament/**` (assets minificados de Filament 5.12.0, de terceros; 7 quedan sin analizar por timeout de
  semgrep). Formato real de cada hallazgo: `[N] [SEVERIDAD] ruta:línea`. Criterio verificable: ningún hallazgo ALTO ni
  MEDIO en los tres archivos de la tarea (el comando de arriba, ejecutado hoy: salida 0). No se puede exigir que los
  dos comandos «no aparezcan»: al entrar al diff traen 4 hallazgos BAJO previos, medidos con `--todo` sobre cada
  archivo y que esta tarea no corrige: `GeocodeAddresses.php:23` (método `handle` de 73 líneas),
  `ImportarLegado.php:52` (`handle`, 60 líneas), `ImportarLegado.php:166` (`importarSolicitud`, 91 líneas) e
  `ImportarLegado.php:225` (`match` de 4 ramas). El test nuevo, medido solo: 0 hallazgos.

## Fuera de alcance

- Borrar o modificar las guardas `is_string()` (`GeocodeAddresses.php:26-30`, `ImportarLegado.php:55-59`) o la
  validación de opciones de `GeocodeAddresses.php:41`.
- Cualquier otro cambio en los dos comandos (lógica, mensajes, firmas) y los 4 olores BAJO previos del detector.
- `phpstan.neon`, baseline, `treatPhpDocTypesAsCertain`, `@phpstan-ignore`: no se relaja el análisis.
- Otros tests, workflows de CI, `.githooks/`, `composer.json` / `composer.lock`, crear un `.env` en el worktree.
- Los hallazgos MEDIO/BAJO del detector en `public/js/filament/**` (assets de terceros).
- Push, PR, merge o cualquier publicación: solo commit local.

> Crítica del plan (29-nov): la hizo un crítico Fable independiente (7 objeciones, todas incorporadas; se conservan las guardas y se agrega test de caracterización). Copilot no está habilitado en muni-graneros, Antigravity sin cuota (~4-dic), Codex y DeepSeek sin cuota: por eso se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
