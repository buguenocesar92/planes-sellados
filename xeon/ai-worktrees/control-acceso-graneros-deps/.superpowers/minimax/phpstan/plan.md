# Plan: dejar PHPStan nivel 8 en verde tras subir larastan a 3.15.0 — control-acceso-graneros

Rama `bugfix/claude-deps-20261128` (PR #183 a develop), worktree
`/home/cesar/ai-worktrees/control-acceso-graneros-deps`, HEAD `266e6ac`.
**Solo local: commits locales, sin push**, sin PR ni CI (los publica el arquitecto).

`verificar.sh` es `/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh`. Todo comando pesado (PHPStan, Pest,
escáneres, el commit con su hook) va envuelto en `~/bin/carga-segura <nombre> -- <comando>`.

## Diagnóstico

El CI corre (`.github/workflows/ci.yml:119`) `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress`
(`phpstan.neon`: nivel 8, `paths: app`, sin baseline). Reproducido en local sobre `266e6ac` con PHP 8.4, salida 1:

```
 ------ -----------------------------------------------------------------------
  Line   Console/Commands/DetectarAnomalias.php
 ------ -----------------------------------------------------------------------
  26     Call to function is_string() with string will always evaluate to
         true.
         🪪  function.alreadyNarrowedType
         💡  Because the type is coming from a PHPDoc, you can turn off this
         check by setting treatPhpDocTypesAsCertain: false in your phpstan.neo
         n.
  26     Result of && is always false.
         🪪  booleanAnd.alwaysFalse
         💡  Because the type is coming from a PHPDoc, you can turn off this
         check by setting treatPhpDocTypesAsCertain: false in your phpstan.neo
         n.
 ------ -----------------------------------------------------------------------

 ------ -----------------------------------------------------------------------
  Line   Console/Commands/ReconstruirRollups.php
 ------ -----------------------------------------------------------------------
  27     Call to function is_string() with string will always evaluate to
         true.
         🪪  function.alreadyNarrowedType
         💡  Because the type is coming from a PHPDoc, you can turn off this
         check by setting treatPhpDocTypesAsCertain: false in your phpstan.neo
         n.
  27     Result of && is always false.
         🪪  booleanAnd.alwaysFalse
         💡  Because the type is coming from a PHPDoc, you can turn off this
         check by setting treatPhpDocTypesAsCertain: false in your phpstan.neo
         n.
 ------ -----------------------------------------------------------------------

 [ERROR] Found 4 errors
```

Son 4 errores en 2 archivos; no hay más. Mismo patrón en los dos:

- `app/Console/Commands/DetectarAnomalias.php:24-30`: `$fechaOption = $this->option('fecha');` y luego
  `if ($fechaOption !== null && ! is_string($fechaOption)) { error + return self::FAILURE; }`.
- `app/Console/Commands/ReconstruirRollups.php:25-31`: lo mismo con `$desdeOption = $this->option('desde');`.

**Causa.** `larastan` 3.15.0 (`OptionDynamicReturnTypeExtension`) tipa `$this->option('fecha')` como `string|null`
a partir de la firma `{--fecha=}`; con 3.13.0 era `array|bool|float|int|string|null`. Con el tipo nuevo, PHPStan da
`! is_string()` por imposible. La guarda la agregó el commit `517aa39` justamente para tipar la opción sin castear.

**¿Es un bug real el «&& is always false»? No.** No oculta código que debía ejecutarse en el uso normal: desde la
terminal y desde el scheduler (`routes/console.php:24`) Symfony entrega siempre texto o `null`. Pero la guarda
**tampoco es código muerto**: una llamada programática pasa por `ArrayInput`, que no valida el tipo. Medido sobre
`266e6ac` con `Kernel::call($comando, [$opcion => $valor])` para `['a']`, `true` y `5`: los dos comandos devuelven
1 con «La opción --fecha/--desde tiene que ser una fecha YYYY-MM-DD.». El tipo de larastan es más estrecho que la
realidad en tiempo de ejecución; PHPStan lo marca como certeza de PHPDoc. Hoy nadie en `app/`, `routes/` ni
`database/` llama a estos comandos con arreglo (solo `ProvisionEnvironment` llama a `shield:generate` y `db:seed`).

**Por qué no borrar la guarda.** Cambiaría el comportamiento en llamadas programáticas: con una lista,
`Carbon::parse()` lanza `TypeError`, que el `catch (\Exception)` no atrapa; con un entero, `rollups:reconstruir`
lo interpretaría como fecha y pasaría a borrar y reconstruir rollups. La guarda no tiene hoy ningún test.

**Corrección elegida (sin cambio de comportamiento).** Leer la opción con `$this->input->getOption('…')`, que
Symfony declara `mixed` (`vendor/symfony/console/Input/InputInterface.php:108`) y larastan no estrecha; la guarda
se conserva tal cual. Probado en copias de los dos archivos con solo ese cambio: PHPStan `[OK] No errors` y
`pint --test` en verde. Se agrega un test de caracterización que fija la guarda.

Descartados: `treatPhpDocTypesAsCertain: false` (debilita el análisis de todo el repo), `@phpstan-ignore`,
`ignoreErrors`, baseline, `@var mixed` o `assert()` en línea (los prohíbe la propia salida de PHPStan), y bajar
larastan a 3.13.0 (el PR exige versiones iguales o mayores a las de dependabot).

`ImportarTopologiaRed.php:37` y `ProvisionEnvironment.php` usan `$this->option()` sin error: no se tocan.

## Patrones de diseño (Refactoring Guru)

No. Es cambiar la lectura de una opción en dos líneas y agregar un test de caracterización; no hay estructura
nueva, ni duplicación que justifique extraer un método o un trait para dos usos.

## Tarea 1: leer las opciones de fecha como `mixed` y fijar la guarda con un test

Archivos permitidos: `app/Console/Commands/DetectarAnomalias.php`, `app/Console/Commands/ReconstruirRollups.php` y
el archivo nuevo `tests/Unit/OpcionesDeConsolaQueNoSonTextoTest.php`. Ningún otro.

### Pasos

1. **Rojo previo estricto (antes de tocar nada).** Registrar la verificación 1 de abajo: tiene que salir 0, es
   decir, PHPStan sale 1 con exactamente los 4 errores esperados. Sin `--rojo`.

2. **Test de caracterización.** Crear `tests/Unit/OpcionesDeConsolaQueNoSonTextoTest.php` con este contenido
   literal:

```php
<?php

use Illuminate\Console\Command;
use Tests\TestCase;

uses(TestCase::class);

/*
 * `--fecha=` y `--desde=` llegan como texto (o null) desde la terminal y desde
 * el scheduler, pero una llamada programática (`Artisan::call()`, o
 * `$this->artisan()` con arreglo) pasa por `ArrayInput`, que no valida el tipo:
 * puede entregar una lista, un booleano o un número. Los dos comandos lo
 * rechazan con un mensaje explícito antes de interpretar la fecha y antes de
 * tocar la base (por eso corre en la suite Unit, sin RefreshDatabase).
 *
 * Fija ese comportamiento: larastan 3.15 tipa `$this->option()` como
 * `string|null` a partir de la firma y da el chequeo por «siempre falso»; si
 * alguien lo borra para callar a PHPStan, estos tests caen.
 */
dataset('valores que no son texto', [
    'una lista' => [['2026-01-05']],
    'un booleano' => [true],
    'un entero' => [5],
]);

it('anomalias:detectar rechaza un --fecha que no es texto', function (mixed $valor) {
    $this->artisan('anomalias:detectar', ['--fecha' => $valor])
        ->expectsOutputToContain('La opción --fecha tiene que ser una fecha YYYY-MM-DD.')
        ->assertExitCode(Command::FAILURE);
})->with('valores que no son texto');

it('rollups:reconstruir rechaza un --desde que no es texto', function (mixed $valor) {
    $this->artisan('rollups:reconstruir', ['--desde' => $valor])
        ->expectsOutputToContain('La opción --desde tiene que ser una fecha YYYY-MM-DD.')
        ->assertExitCode(Command::FAILURE);
})->with('valores que no son texto');
```

   Es caracterización, no un test en rojo: pasa **antes y después** del cambio (no hay bug que reproducir).
   Registrar la verificación 2 ahora, antes del paso 3, y tiene que salir 0. En local salen 6 «warnings» de
   `file_get_contents(.env)` porque el worktree no tiene `.env`; no son fallos y no hay que crear un `.env`.

3. **Cambio de código (dos líneas y sus comentarios).**

   En `app/Console/Commands/DetectarAnomalias.php`, reemplazar las líneas 22-24 por:

```php
        // `--fecha=` omitida llega como null (es «ayer»); cualquier otra cosa que
        // no sea texto no es una fecha que se pueda interpretar. Se lee del input
        // (mixed) y no con `$this->option()`: por la firma sería `string|null`,
        // pero una llamada programática (`Artisan::call()` con arreglo) no valida
        // el tipo y puede traer una lista, un booleano o un número.
        $fechaOption = $this->input->getOption('fecha');
```

   En `app/Console/Commands/ReconstruirRollups.php`, reemplazar las líneas 23-25 por:

```php
        // `--desde=` omitida llega como null (es «todo»); cualquier otra cosa que
        // no sea texto no es una fecha que se pueda interpretar. Se lee del input
        // (mixed) y no con `$this->option()`: por la firma sería `string|null`,
        // pero una llamada programática (`Artisan::call()` con arreglo) no valida
        // el tipo y puede traer una lista, un booleano o un número.
        $desdeOption = $this->input->getOption('desde');
```

   No tocar el `if` de la guarda ni nada más de esos archivos. No agregar `@var`, `assert()`, casts ni
   `@phpstan-ignore`, y no tocar `phpstan.neon`.

4. Registrar las verificaciones 2 a 5: las cuatro tienen que salir 0; si alguna no, detenerse y reportar, sin
   commitear.

5. **Commit local.** `--only` no acepta un archivo sin seguimiento, así que primero se agrega el test:

```bash
git -c core.fsmonitor= add -- tests/Unit/OpcionesDeConsolaQueNoSonTextoTest.php
~/bin/carga-segura ctrl-commit -- git -c core.fsmonitor= commit --only \
  -m "fix(consola): lee --fecha y --desde como mixed para conservar la guarda de tipo" \
  -m "larastan 3.15 tipa \$this->option() como string|null por la firma y PHPStan nivel 8 daba la guarda is_string() por imposible (4 errores, CI en rojo). La guarda sí se ejecuta en llamadas programáticas con arreglo, así que se conserva y la opción se lee del input, que es mixed. Se agrega un test que fija ese rechazo." \
  -- app/Console/Commands/DetectarAnomalias.php app/Console/Commands/ReconstruirRollups.php tests/Unit/OpcionesDeConsolaQueNoSonTextoTest.php
```

   El commit ejecuta `.githooks/pre-commit` (gitleaks, Pint y PHPStan sobre lo que entra) y `.githooks/commit-msg`.
   **Si un hook falla: detenerse y reportar la salida. Prohibido `--no-verify`.** Sin atribución a IA en el mensaje.
   Si Pint reformatea algo dentro del hook, queda incluido en el commit. Después del commit,
   `git -c core.fsmonitor= status --short` tiene que quedar vacío; si no, correr
   `git -c core.fsmonitor= add -- app/Console/Commands/DetectarAnomalias.php app/Console/Commands/ReconstruirRollups.php tests/Unit/OpcionesDeConsolaQueNoSonTextoTest.php`
   y volver a comprobar. No hacer un segundo commit.

### Verificación (cada una con `verificar.sh … 1`)

Forma: `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh phpstan 1 '<comando>'`. Ningún comando lleva comillas simples por dentro.

1. Rojo previo estricto, **solo antes del paso 3** (ejecutado sobre `266e6ac`: sale 0). Exige que PHPStan salga 1
   con exactamente 4 líneas de error y que las 4 sean las esperadas; lanzar el `verificar.sh` completo dentro de
   `~/bin/carga-segura ctrl-rojo -- …`:
   `set -o pipefail; s=$(./vendor/bin/phpstan analyse --memory-limit=1G --no-progress --error-format=raw 2>/dev/null); test $? -eq 1 && grep -c . <<<"$s" | grep -qx 4 && grep -cE "app/Console/Commands/(DetectarAnomalias\.php:26|ReconstruirRollups\.php:27):(Call to function is_string\(\) with string will always evaluate to true\.|Result of && is always false\.)" <<<"$s" | grep -qx 4`
2. Test de caracterización, antes y después del paso 3 (ejecutado con el test puesto temporalmente sobre
   `266e6ac`: sale 0, `Tests: 6 warnings (12 assertions)`):
   `~/bin/carga-segura ctrl-pest -- /home/cesar/ai-worktrees/dev26/php85 -d memory_limit=1G vendor/bin/pest --colors=never tests/Unit/OpcionesDeConsolaQueNoSonTextoTest.php`
3. PHPStan del CI, después del paso 3, tiene que salir 0 (hoy sale 1 con los 4 errores; en copias de los dos
   archivos con el cambio dio `[OK] No errors`):
   `~/bin/carga-segura ctrl-stan -- ./vendor/bin/phpstan analyse --memory-limit=1G --no-progress`
4. Formato (ejecutado sobre el test y sobre las copias con el cambio: `passed`):
   `./vendor/bin/pint --test app/Console/Commands/DetectarAnomalias.php app/Console/Commands/ReconstruirRollups.php tests/Unit/OpcionesDeConsolaQueNoSonTextoTest.php`
5. La ruta de siempre no cambia: fecha inválida por terminal sigue saliendo 1 con su mensaje (ejecutado sobre
   `266e6ac`: sale 0; no necesita base de datos):
   `s=$(php artisan anomalias:detectar --fecha=no-es-una-fecha 2>&1); a=$?; t=$(php artisan rollups:reconstruir --desde=no-es-una-fecha 2>&1); b=$?; test $a -eq 1 && test $b -eq 1 && grep -q "Fecha inválida en --fecha" <<<"$s" && grep -q "Fecha inválida en --desde" <<<"$t"`

## Final

Registrar con `final` (`bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh phpstan final '<comando>'`), cada uno dentro de `~/bin/carga-segura`:

1. `./vendor/bin/phpstan analyse --memory-limit=1G --no-progress` (el comando del CI; tiene que salir 0).
2. `bash /home/cesar/ai-worktrees/dev26/comparar-unit.sh control-acceso-graneros /home/cesar/ai-worktrees/control-acceso-graneros-deps`
   (sin fallos nuevos frente a develop; el archivo nuevo corre dentro de esta suite).
3. `red-team-fuzzer .`
4. `universal-pattern-detector --with-semgrep .`

Además, sin `verificar.sh`: `git -c core.fsmonitor= status --short` debe quedar vacío y
`git -c core.fsmonitor= diff --name-only 266e6ac..HEAD` debe listar solo los tres archivos de la tarea 1.

## Fuera de alcance

- Push, PR, CI y cualquier comentario en el PR #183.
- `phpstan.neon`, baseline, `ignoreErrors`, `treatPhpDocTypesAsCertain`, `@phpstan-ignore`, `@var` o `assert()`
  para forzar tipos, y bajar o fijar la versión de larastan o de PHPStan.
- Borrar o reescribir las guardas `is_string()`; `ImportarTopologiaRed`, `ProvisionEnvironment` y el resto de
  comandos; `composer.json`, `composer.lock`, workflows y `.githooks/`.
- Los tests Feature existentes (`AnomaliasComandoTest`, `RollupsTest`): piden MariaDB y los corre el CI.
- Los fallos previos de la suite Unit listados en `/home/cesar/ai-worktrees/dev26/base-fallos-control-acceso.txt`.
- Crear un `.env` en el worktree para callar los avisos locales de Pest.
- El directorio `.superpowers/minimax/` salvo los archivos propios de este carril (`phpstan/`); no tocar la skill
  ni sus scripts.

> Crítica del plan (29-nov): la hizo un crítico Fable independiente (sin objeciones; 4 menores incorporadas). Copilot no está habilitado en muni-graneros, Antigravity sin cuota (~4-dic), Codex y DeepSeek sin cuota: por eso se sella con ARQ_CRITICA_PLAN=0.

PLAN_LISTO
