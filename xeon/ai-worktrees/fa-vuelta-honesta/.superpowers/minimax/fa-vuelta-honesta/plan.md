# Plan: la vuelta atrás dice la verdad y no construye en el servidor (`volver_atras()` de `desplegar.yml`)

Base: `origin/develop` = `323bcfcf7d38b683903b2afac6060cb2eec09330` (merge del PR #145). Abajo, `BASE` es ese SHA.
Rama: `bugfix/claude-vuelta-atras-honesta-20261206`. Worktree: `/home/cesar/ai-worktrees/fa-vuelta-honesta`.
Zona sensible: `.github/workflows/desplegar.yml` (despliegue a producción).

## Datos de cliente: no
El plan no contiene datos personales ni de clientes: solo un workflow, tests y nombres ficticios (`ejemplo`).

## Docker permitido: no
Ni el constructor ni los tests usan Docker: los tests ponen un `docker` falso en el `PATH`.

## Objetivo
1. `volver_atras()` revisa el código de salida del `up` de la imagen anterior. Si falla, emite
   `::error::La vuelta atrás a <SHA_ANTERIOR> FALLÓ: …`, NO sigue con `exec`/salud y NO anuncia «El sitio volvió». Si la
   salud de la versión anterior falla, el `::error::` también dice «La vuelta atrás a <SHA_ANTERIOR> FALLÓ» (conserva
   «TAMPOCO responde»). El job sigue terminando con el código original (`exit "$rc"`), como hoy.
2. El `up` de la vuelta atrás lleva `--no-build` (además de `--pull missing`). El `up` del despliegue normal no cambia.

## Diagnóstico
- `.github/workflows/desplegar.yml:350-385` define `volver_atras()`, armada como trampa en `:386` (`trap volver_atras EXIT`)
  y desarmada en `:431` (preflight fallido) y `:537` (despliegue sano).
  - `:351-353`: guarda `rc=$?`, desarma la trampa y hace `set +e`: desde ahí ningún fallo corta la función.
  - `:358-360`: si se migró, avisa que el esquema no vuelve. `:361-364`: sin `SHA_ANTERIOR`, `::error::` y sale.
  - `:367-368`: vuelve el checkout a `SHA_ANTERIOR` y exporta `APP_IMAGE="${IMAGEN}:${SHA_ANTERIOR}"`.
  - `:373`: `$COMPOSE up -d --wait --wait-timeout 240 --pull missing`. **Su código de salida no se mira.**
  - `:374-377`: `cache:clear`, `ferias:vigilar --simular` (latido) y `octane:reload` sobre `app`, sin mirar códigos.
  - `:378-382`: `esperar_salud` (definida en `:340-348`: 12 intentos de `curl -fsS` a `$URL_SALUD`). Si responde:
    `::warning::El sitio volvió a ${SHA_ANTERIOR} y responde…` (`:379`); si no:
    `::error::Se volvió a ${SHA_ANTERIOR} pero ${URL_SALUD} TAMPOCO responde…` (`:381`).
  - `:384`: `exit "$rc"`.
- Falso verde: si el `up` de `:373` falla pero algo contesta en `$URL_SALUD` (el proxy, o la versión nueva que quedó en
  pie a medias), `:379` anuncia «El sitio volvió» sin que haya vuelto. Y si la salud falla, `:381` dice «Se volvió a …»,
  falso cuando el `up` no levantó nada.
- `docker-compose.yml:9` y `:63` declaran `build:` en `app` y `worker`. Si la imagen anterior falta en el servidor y en
  el registro, `up` (con `--pull missing`) intentaría construirla en producción. `--no-build` lo impide: falla y el
  `::error::` nuevo lo dice.
- `:504`: `$COMPOSE up -d --wait --wait-timeout 240` del despliegue normal. No se toca.
- Tests que leen el workflow (`grep -rlE "desplegar\.yml" tests`, medido): 11 archivos Pest más
  `tests/despliegue/redis-datos-de-root.sh` (lo nombra en un comentario y usa Docker: fuera).
  - `tests/Unit/VueltaAtrasPullMissingTest.php` (PR #145): exige que el cuerpo de la función contenga
    `$COMPOSE up -d --wait --wait-timeout 240 --pull missing` (subcadena: por eso `--no-build` va **al final**) y que
    tras la trampa no haya `--pull missing`. Su `docker` falso solo mira `--pull missing`: sigue verde.
  - `tests/Feature/DespliegueVuelveAtrasTest.php:147,151,176`: tras volver exige `up -d --wait`, «volvió a <SHA viejo>»
    (salud responde) y «TAMPOCO responde» (no responde). El mensaje nuevo de salud conserva «TAMPOCO responde».
  - `tests/Feature/WorkflowDeDespliegueTest.php:116`: busca `"\n$COMPOSE up -d --wait --wait-timeout 240\n"` (el de
    `:504`, sin sangría tras parsear el YAML). El de la vuelta atrás está sangrado: no interfiere.
  - `tests/Feature/WorkflowDeDespliegueTest.php:59-63` prohíbe «graneros», «paginaweb» y «municipal» en
    `desplegar.yml`: el comentario nuevo no las usa.
- Medido por el arquitecto sin `.env` en la base, con los 11 archivos y
  `--exclude-filter="plantilla.*(no.puede|no_puede)"`: `Tests: 70 warnings, 22 passed` = **92**, salida 0. Sin el
  filtro fallan exactamente 2 (los dos «la contraseña de plantilla … no puede llegar a producción» de
  `HigieneDeDespliegueTest`, que leen `.env`). Con el test nuevo y el cambio aplicado (simulado en una copia): **97**
  (70 warnings + 27 passed), salida 0.
- Los tests no necesitan base de datos ni Docker: `docker`, `git`, `curl` y `sleep` son falsos en el `PATH` del proceso.

## Patrones de diseño (Refactoring Guru)
¿Amerita un patrón? No. Es una guarda de código de salida (retorno temprano) dentro de una función bash de un
workflow; no hay clases ni variación de comportamiento que encapsular. Una abstracción haría más difícil de leer un
script de despliegue.

## Entorno
- Directorio: `/home/cesar/ai-worktrees/fa-vuelta-honesta`. `vendor/` ya instalado por el arquitecto
  (`composer install --no-scripts`). Si faltara:
  `PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH COMPOSER_NO_INTERACTION=1 composer install --no-scripts`.
  No copiar `vendor/` de otro worktree. Si falla: `bloqueo.md` y detenerse.
- Sin `.env` (el harness lo niega; NO crearlo). Sin Docker. Sin push, PR ni merge. No tocar `.githooks`, `.env` ni `~/.claude`.
- No borrar nada en `/tmp` (los tests crean y borran sus propios directorios en `sys_get_temp_dir()`).
- PHP: `/tmp/pest-privado-develop-verde/bin/php` (rutas absolutas en los comandos de `verificar.sh`).
- No usar `cd X && …` (lo bloquea un hook): los comandos corren en la raíz del worktree; para otra ruta, `git -C`.
- Toda verificación con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta <1|final> [--rojo] '<comando>'`,
  escrito completo. `verificacion.txt` es de solo anexar.
- `contar.sh` (copiado del r3 de `fa-rollback-limpieza` a `.superpowers/minimax/fa-vuelta-honesta/contar.sh`): sale 0
  solo si pest sale 0, sin failed/skipped/incomplete/risky, y passed+warnings == el total dado.
- Commit: `PATH=/tmp/pest-privado-develop-verde/bin:$PATH git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>`.
  Mensaje en español, con el porqué, sin ninguna atribución a IA. Nunca `--no-verify`. El hook pre-commit corre Pint con
  el `php` del `PATH`.

## Tarea 1: la vuelta atrás revisa el `up` y la salud, y nunca construye

### Pasos
0. Punto de partida (si sale ≠0: `bloqueo.md` y detenerse). Primero comprueba que `.superpowers/` está ignorado
   (medido: `.gitignore:60:.superpowers/`), para que un fallo por esa causa no se confunda con trabajo ajeno:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta 1 'bash -c "git check-ignore -q .superpowers/minimax/fa-vuelta-honesta/contar.sh && test \"\$(git rev-parse HEAD)\" = 323bcfcf7d38b683903b2afac6060cb2eec09330 && test -z \"\$(git status --short --untracked-files=all)\""'` (salida 0).
1. Crear `tests/Unit/VueltaAtrasHonestaTest.php` con el contenido EXACTO de «Tests de aceptación» (abajo).
2. Rojo (antes de tocar el workflow):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta 1 --rojo '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/VueltaAtrasHonestaTest.php'`
   Medido por el arquitecto: `Tests: 3 failed, 2 passed (14 assertions)`. Fallan el 1.º y el 3.º (falta
   `::error::La vuelta atrás a … FALLÓ`) y el 4.º (falta `--no-build`). (El 1.º corta en su segunda aserción, por eso
   el total de aserciones del rojo es menor que el del verde.) El 2.º y el 5.º pasan ya: son guardas (el
   anuncio cuando sí volvió y el despliegue normal sin `--no-build`).
   2b. Cantidad exacta:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta 1 'bash -c "COLUMNS=200 /tmp/pest-privado-develop-verde/bin/php vendor/bin/pest --colors=never tests/Unit/VueltaAtrasHonestaTest.php 2>&1 | grep -qE \"Tests: +3 failed, 2 passed\""'` (salida 0).
   Si da otra cifra: `bloqueo.md` con la salida y detenerse.
3. Cambio en `.github/workflows/desplegar.yml`, dentro de `volver_atras()`. Ubicar por TEXTO (cada bloque «antes»
   aparece una sola vez en el archivo). Sangría: 14 espacios en el nivel de la función, 18 dentro del `if`/`else`.
   La sangría real es la del archivo (14 y 18 espacios); los 3 espacios iniciales de cada línea de los bloques de este
   plan son del markdown y NO se copian.
   3(a). Sustituir:
   ```
                 $COMPOSE up -d --wait --wait-timeout 240 --pull missing
                 $COMPOSE exec -T --user www-data app php artisan cache:clear
   ```
   por:
   ```
                 # `--no-build`: si la imagen anterior no está ni acá ni en el registro, falla
                 # en vez de construirla en el servidor (docker-compose.yml declara `build:`).
                 # Con `set +e` un fallo no corta la función: se revisa el código de salida y
                 # no se anuncia una vuelta que no ocurrió.
                 $COMPOSE up -d --wait --wait-timeout 240 --pull missing --no-build
                 up_rc=$?
                 if [ "$up_rc" -ne 0 ]; then
                     echo "::error::La vuelta atrás a ${SHA_ANTERIOR} FALLÓ: docker compose up terminó con código ${up_rc} (la imagen ${IMAGEN}:${SHA_ANTERIOR} falta o no quedó sana). No se puede confirmar que el sitio haya vuelto (no se revisó la salud): revisar el servidor a mano."
                     exit "$rc"
                 fi
                 $COMPOSE exec -T --user www-data app php artisan cache:clear
   ```
   3(b). Sustituir:
   ```
                     echo "::error::Se volvió a ${SHA_ANTERIOR} pero ${URL_SALUD} TAMPOCO responde: revisar el servidor a mano."
   ```
   por:
   ```
                     echo "::error::La vuelta atrás a ${SHA_ANTERIOR} FALLÓ: ${URL_SALUD} TAMPOCO responde tras levantar esa versión. Revisar el servidor a mano."
   ```
   No tocar nada más: ni el comentario de `--pull missing` de arriba, ni `cache:clear`/`ferias:vigilar`/`octane:reload`,
   ni el `::warning::El sitio volvió…`, ni el `$COMPOSE up -d --wait --wait-timeout 240` del despliegue normal (después
   de `trap volver_atras EXIT`). Los comentarios no pueden contener «graneros», «paginaweb» ni «municipal».
   3(c). Control del tamaño del cambio (11 líneas añadidas, 2 quitadas; medido):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta 1 'bash -c "test \"\$(git diff --numstat -- .github/workflows/desplegar.yml | cut -f1,2 | tr \"\t\" \" \")\" = \"11 2\""'`
   (salida 0). Si sale ≠0: comparar con 3(a)/3(b) y corregir; si no cuadra, `bloqueo.md`.
   Y la sangría de cada línea añadida (exactamente 14 o 18 espacios):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta 1 'bash -c "test \$(git diff -U0 -- .github/workflows/desplegar.yml | grep -E \"^\+[^+]\" | grep -cvE \"^\+( {14}| {18})[^ ]\") -eq 0"'`
   (salida 0). Si sale ≠0: corregir la sangría; si no cuadra, `bloqueo.md`.
4. Verde:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta 1 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/VueltaAtrasHonestaTest.php'`
   (medido en copia: `Tests: 5 passed (23 assertions)`).
5. No regresión (los 11 archivos que leen el workflow):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta 1 'bash -c "/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/VueltaAtrasPullMissingTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/TokenDeComposerSinDiscoTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/Integracion/MigracionDeSeudonimizacionPendeTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Feature/HigieneDeDespliegueTest.php --exclude-filter=\"plantilla.*(no.puede|no_puede)\""'` (salida 0).
   5b. Conteo exacto:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta 1 'bash -c "bash .superpowers/minimax/fa-vuelta-honesta/contar.sh 92 tests/Unit/VueltaAtrasPullMissingTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/TokenDeComposerSinDiscoTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/Integracion/MigracionDeSeudonimizacionPendeTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Feature/HigieneDeDespliegueTest.php --exclude-filter=\"plantilla.*(no.puede|no_puede)\""'`
   (salida 0; 92 medido en la base y con el cambio). Si algún test existente falla, NO editarlo: `bloqueo.md` y detenerse.
6. Formato antes del commit:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta 1 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pint --test tests/Unit/VueltaAtrasHonestaTest.php'`
   (salida 0, medido; si no, correr `/tmp/pest-privado-develop-verde/bin/php vendor/bin/pint tests/Unit/VueltaAtrasHonestaTest.php`,
   repetir el paso 4 y este paso).
7. Commit. El test es nuevo: primero `git add -- tests/Unit/VueltaAtrasHonestaTest.php`; después
   `PATH=/tmp/pest-privado-develop-verde/bin:$PATH git -c core.fsmonitor=false commit --only -m "fix(despliegue): la vuelta atrás no anuncia que volvió si el up o la salud fallan, y nunca construye en el servidor" -- .github/workflows/desplegar.yml tests/Unit/VueltaAtrasHonestaTest.php`
8. Controles posteriores al commit (cada uno: si sale ≠0, `bloqueo.md` con la salida y detenerse; no hacer `--amend`
   ni tocar los archivos):
   - Lo commiteado es lo del disco (detecta que el hook de Pint haya dejado otra cosa):
     `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta 1 'bash -c "git show HEAD:tests/Unit/VueltaAtrasHonestaTest.php | diff - tests/Unit/VueltaAtrasHonestaTest.php && git show HEAD:.github/workflows/desplegar.yml | diff - .github/workflows/desplegar.yml"'` (salida 0).
   - Alcance del commit:
     `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta 1 'bash -c "test \"\$(git diff --name-only HEAD~1 HEAD | sort | tr \"\n\" \" \")\" = \".github/workflows/desplegar.yml tests/Unit/VueltaAtrasHonestaTest.php \""'` (salida 0).
   - Árbol limpio:
     `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta 1 'bash -c "test -z \"\$(git status --short --untracked-files=all)\""'` (salida 0; `.superpowers/` y `vendor/` están ignorados).

### Tests de aceptación: `tests/Unit/VueltaAtrasHonestaTest.php`
Prefijo global único: funciones `vueltaHonesta*`, constantes `VUELTA_HONESTA_*` (comprobado: no existen en `tests/`).
Ejecutan el paso «Desplegar y verificar» completo con `bash` y comandos falsos; el `up` de la imagen nueva falla a
propósito para disparar `trap volver_atras EXIT` (patrón de `VueltaAtrasPullMissingTest`). Correspondencia con lo
pedido: (a) = 1.º, (b) = 2.º, salud fallida = 3.º, (c) = 4.º, (d) = 5.º.
```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/*
 * La vuelta atrás tiene que decir la verdad. `volver_atras()` corre con
 * `set +e`: antes, si el `up` de la imagen anterior fallaba, seguía igual y
 * anunciaba «El sitio volvió…» en cuanto el curl contestaba (o lo intentaba).
 * Ahora revisa el código de salida del `up` y de la salud, y si alguno falla
 * emite `::error::La vuelta atrás a <SHA> FALLÓ…`. Además el `up` de la vuelta
 * atrás lleva `--no-build`: si la imagen anterior no está ni en el servidor ni
 * en el registro, Compose no puede ponerse a construirla en producción
 * (`build:` en docker-compose.yml).
 */

const VUELTA_HONESTA_SHA_NUEVO = 'aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';
const VUELTA_HONESTA_SHA_VIEJO = 'bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb';
const VUELTA_HONESTA_IMAGEN = 'ghcr.io/ejemplo/sistema';

function vueltaHonestaGuion(): string
{
    $flujo = Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/desplegar.yml');

    foreach ($flujo['jobs']['desplegar']['steps'] as $paso) {
        if (($paso['name'] ?? '') === 'Desplegar y verificar') {
            return (string) $paso['run'];
        }
    }

    throw new RuntimeException('no está el paso «Desplegar y verificar»');
}

function vueltaHonestaSinBash(): bool
{
    return trim((string) shell_exec('command -v bash')) === '';
}

/** Patrón (grep -E) del `up` de la imagen nueva: al fallar, arma la vuelta atrás. */
function vueltaHonestaUpNuevo(): string
{
    return 'APP_IMAGE=\S+:'.VUELTA_HONESTA_SHA_NUEVO.' .* up -d --wait --wait-timeout';
}

/** Patrón (grep -E) del `up` de la imagen anterior, el de la vuelta atrás. */
function vueltaHonestaUpViejo(): string
{
    return 'APP_IMAGE=\S+:'.VUELTA_HONESTA_SHA_VIEJO.' .* up -d';
}

/**
 * Corre el paso de despliegue con `docker`, `git`, `curl` y `sleep` falsos.
 *
 * @param  string  $fallaSi  patrón (grep -E) de la llamada a docker que debe fallar (sale 1), sobre «APP_IMAGE=… args»
 * @param  int  $upViejoSale  si no es 0, código con que sale el `up` de la imagen anterior (distinto de 1 a propósito,
 *                            para distinguir el código del `up` del código original del despliegue)
 * @return array{codigo:int, bitacora:string, salida:string}
 */
function vueltaHonestaCorrer(string $fallaSi, bool $saludResponde = true, int $upViejoSale = 0): array
{
    $dir = sys_get_temp_dir().'/vuelta-honesta-'.bin2hex(random_bytes(4));
    $bin = "$dir/bin";
    mkdir("$dir/trabajo/.git", 0777, true);
    mkdir($bin);
    touch("$dir/trabajo/.env.host");
    file_put_contents("$dir/trabajo/.ultimo-sha-desplegado", VUELTA_HONESTA_SHA_VIEJO."\n");

    $bitacora = "$dir/bitacora";
    $upViejo = vueltaHonestaUpViejo();

    file_put_contents("$bin/docker", <<<SH
#!/bin/bash
linea="APP_IMAGE=\${APP_IMAGE:-} \$*"
echo "docker \$linea" >> '$bitacora'
if [ $upViejoSale -ne 0 ] && echo "\$linea" | grep -qE '$upViejo'; then exit $upViejoSale; fi
if echo "\$linea" | grep -qE '$fallaSi'; then exit 1; fi
case "\$*" in
  *"migrate:status --no-ansi"*) echo '[1] Ran' ;;
esac
exit 0
SH);
    file_put_contents("$bin/git", "#!/bin/bash\necho \"git \$*\" >> '$bitacora'\nexit 0\n");
    file_put_contents("$bin/sleep", "#!/bin/bash\n");
    file_put_contents("$bin/curl", "#!/bin/bash\necho \"curl\" >> '$bitacora'\n".($saludResponde ? 'exit 0' : 'exit 7')."\n");
    foreach (['docker', 'git', 'sleep', 'curl'] as $falso) {
        chmod("$bin/$falso", 0755);
    }

    $proceso = new Process(['bash', '-c', vueltaHonestaGuion()], "$dir/trabajo", [
        'PATH' => "$bin:".getenv('PATH'),
        'IMAGEN' => VUELTA_HONESTA_IMAGEN,
        'SHA' => VUELTA_HONESTA_SHA_NUEVO,
        'URL_SALUD' => 'http://127.0.0.1/up',
        'APLICAR_MIGRACIONES' => '',
        'EVENTO' => 'workflow_run',
    ]);
    $proceso->setTimeout(60)->run();

    $resultado = [
        'codigo' => (int) $proceso->getExitCode(),
        'bitacora' => (string) @file_get_contents($bitacora),
        'salida' => $proceso->getOutput().$proceso->getErrorOutput(),
    ];

    (new Process(['rm', '-rf', $dir]))->run();

    return $resultado;
}

/**
 * Líneas de la bitácora con un `up -d --wait --wait-timeout` de la imagen dada.
 *
 * @return list<string>
 */
function vueltaHonestaLineasUp(string $bitacora, string $sha): array
{
    return array_values(array_filter(
        explode("\n", $bitacora),
        fn (string $linea): bool => str_contains($linea, 'APP_IMAGE='.VUELTA_HONESTA_IMAGEN.':'.$sha.' ')
            && str_contains($linea, ' up -d --wait --wait-timeout'),
    ));
}

it('si el up de la vuelta atrás falla, lo dice con ::error:: y no anuncia que el sitio volvió', function (): void {
    $r = vueltaHonestaCorrer(fallaSi: vueltaHonestaUpNuevo(), upViejoSale: 7);

    // El job termina con el código ORIGINAL (el `up` nuevo salió 1), no con el 7 del `up` de la vuelta atrás.
    expect($r['codigo'])->toBe(1, $r['salida'])
        ->and($r['salida'])->toContain('::error::La vuelta atrás a '.VUELTA_HONESTA_SHA_VIEJO.' FALLÓ')
        ->and($r['salida'])->toContain('terminó con código 7')
        ->and($r['salida'])->not->toContain('El sitio volvió')
        // Sin contenedor arriba no hay nada que recargar ni salud que esperar: la
        // función se corta antes de los `exec`. El despliegue normal falló en su
        // `up`, antes de sus propias cachés, así que ninguno puede aparecer.
        ->and($r['bitacora'])->not->toContain(' exec ')
        ->and($r['bitacora'])->not->toContain('cache:clear')
        ->and($r['bitacora'])->not->toContain('ferias:vigilar')
        ->and($r['bitacora'])->not->toContain('octane:reload')
        ->and($r['bitacora'])->not->toContain('curl');
})->skip(fn (): bool => vueltaHonestaSinBash(), 'sin bash en este entorno');

it('si el up de la vuelta atrás funciona y la salud responde, anuncia que el sitio volvió', function (): void {
    $r = vueltaHonestaCorrer(fallaSi: vueltaHonestaUpNuevo());

    expect($r['codigo'])->not->toBe(0, $r['salida'])
        ->and($r['salida'])->toContain('El sitio volvió a '.VUELTA_HONESTA_SHA_VIEJO)
        ->and($r['salida'])->not->toContain('FALLÓ');
})->skip(fn (): bool => vueltaHonestaSinBash(), 'sin bash en este entorno');

it('si la versión anterior tampoco responde, la vuelta atrás se declara fallida', function (): void {
    $r = vueltaHonestaCorrer(fallaSi: vueltaHonestaUpNuevo(), saludResponde: false);

    expect($r['codigo'])->not->toBe(0, $r['salida'])
        ->and($r['salida'])->toContain('::error::La vuelta atrás a '.VUELTA_HONESTA_SHA_VIEJO.' FALLÓ')
        ->and($r['salida'])->toContain('TAMPOCO responde')
        ->and($r['salida'])->not->toContain('El sitio volvió');
})->skip(fn (): bool => vueltaHonestaSinBash(), 'sin bash en este entorno');

it('el up de la vuelta atrás lleva --pull missing y --no-build', function (): void {
    $r = vueltaHonestaCorrer(fallaSi: vueltaHonestaUpNuevo());
    $lineas = vueltaHonestaLineasUp($r['bitacora'], VUELTA_HONESTA_SHA_VIEJO);

    expect($lineas)->toHaveCount(1, $r['bitacora'])
        ->and($lineas[0])->toContain('--pull missing')
        ->and($lineas[0])->toContain('--no-build');
})->skip(fn (): bool => vueltaHonestaSinBash(), 'sin bash en este entorno');

it('el up del despliegue normal no lleva --no-build', function (): void {
    $r = vueltaHonestaCorrer(fallaSi: '^$');
    $lineas = vueltaHonestaLineasUp($r['bitacora'], VUELTA_HONESTA_SHA_NUEVO);
    $codigo = vueltaHonestaGuion();
    $despuesDeLaTrampa = substr($codigo, (int) strpos($codigo, 'trap volver_atras EXIT'));

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($lineas)->toHaveCount(1, $r['bitacora'])
        ->and($lineas[0])->not->toContain('--no-build')
        ->and($despuesDeLaTrampa)->not->toContain('--no-build');
})->skip(fn (): bool => vueltaHonestaSinBash(), 'sin bash en este entorno');
```

## Verificación final
1. Suite de workflows (test nuevo + no regresión):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta final 'bash -c "/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/VueltaAtrasHonestaTest.php tests/Unit/VueltaAtrasPullMissingTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/TokenDeComposerSinDiscoTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/Integracion/MigracionDeSeudonimizacionPendeTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Feature/HigieneDeDespliegueTest.php --exclude-filter=\"plantilla.*(no.puede|no_puede)\""'`
   (salida 0; sin base de datos ni `.env`; los 2 casos excluidos van al CI).
   Conteo exacto:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta final 'bash -c "bash .superpowers/minimax/fa-vuelta-honesta/contar.sh 97 tests/Unit/VueltaAtrasHonestaTest.php tests/Unit/VueltaAtrasPullMissingTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Unit/TokenDeComposerSinDiscoTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/Integracion/MigracionDeSeudonimizacionPendeTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Feature/HigieneDeDespliegueTest.php --exclude-filter=\"plantilla.*(no.puede|no_puede)\""'`
   (salida 0; 97 = 92 medidos + 5 del test nuevo; medido en copia: `rc=0 Tests: 70 warnings, 27 passed`). Si da otro
   número, `bloqueo.md` con la salida; no se ajusta el número.
   Nombres globales sin duplicar:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta final 'bash -c "test \$(grep -rhoE \"^function vueltaHonesta[A-Za-z]*|^const VUELTA_HONESTA_[A-Z_]+\" tests/ | sort | uniq -d | wc -l) -eq 0"'` (salida 0).
2. Alcance exacto contra la base:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta final 'bash -c "diff <(git diff --name-only 323bcfcf7d38b683903b2afac6060cb2eec09330...HEAD | sort) <(printf \"%s\n\" .github/workflows/desplegar.yml tests/Unit/VueltaAtrasHonestaTest.php | sort)"'`
   (sale 0 solo si aparecen exactamente esos dos archivos).
3. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta final 'red-team-fuzzer --base 323bcfcf7d38b683903b2afac6060cb2eec09330 .'`
   Salida ≠0 → `bloqueo.md` con la salida real y detenerse. (Medido en copia con el mismo diff: «0 ALTO, 0 MEDIO», exit 0.)
4. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-vuelta-honesta final 'HOME=/home/cesar universal-pattern-detector --with-semgrep --base 323bcfcf7d38b683903b2afac6060cb2eec09330 .'`
   Salida ≠0 → `bloqueo.md` con la salida real y detenerse. (Medido en copia: «0 ALTO, 0 MEDIO, 0 BAJO», exit 0.)
5. PHPStan nivel 8 y las suites completas van al CI de GitHub sobre el commit publicado (`ci-github.sh`); no se corren
   en local. El workflow no se puede ejecutar de verdad sin Docker ni servidor.
6. `.superpowers/minimax/fa-vuelta-honesta/reporte.md` (no versionar `.superpowers`) con las salidas tal cual y estas
   frases literales:
   - «Los tests usan un `docker` falso: que `docker compose up --no-build` falle (y no construya) cuando la imagen falta
     en el servidor y en el registro no se probó con un daemon real.»
   - «Prerrequisito PENDIENTE (no verificado en esta tarea) antes del merge a `main`: César, o quien opere el servidor,
     comprueba en el servidor que `docker compose up --help` lista `--no-build` y `--pull` (Compose v2). Con uno más
     viejo, la vuelta atrás falla con "unknown flag" y ahora lo dice con `::error::`.»
   - «Los `exec` posteriores al `up` (`cache:clear`, `ferias:vigilar --simular`, `octane:reload`) siguen sin revisar su
     código: decide la salud pública, como antes.»
   - «Si falla la vuelta del checkout a `SHA_ANTERIOR` (`desplegar.yml:367`), la vuelta atrás sigue con el compose del
     commit fallido; queda como mejora aparte.»
   - «Si `--wait` falla solo por un servicio distinto de `app` (por ejemplo, el `worker`), la vuelta atrás se declara
     fallida sin revisar la salud pública, aunque `app` pueda estar sirviendo la versión anterior.»
7. Rutas fijas: reporte en `.superpowers/minimax/fa-vuelta-honesta/reporte.md`; ante cualquier detención,
   `.superpowers/minimax/fa-vuelta-honesta/bloqueo.md` con la salida real.

## Fuera de alcance
- El `up` del despliegue normal (`$COMPOSE up -d --wait --wait-timeout 240` tras la trampa), `pull_policy: always` de
  `docker-compose.prod.yml` y el `$COMPOSE pull` del despliegue normal.
- Revisar el código de salida de la vuelta del checkout (`desplegar.yml:367`) y de los `exec` (`cache:clear`,
  `ferias:vigilar`, `octane:reload`) dentro de `volver_atras()`.
- Reintentos o respaldo `|| up …` en la vuelta atrás: sumaría hasta 240 s con `timeout-minutes: 15`
  (`desplegar.yml:210`) y el job podría morir en medio.
- Quitar `build:` de `docker-compose.yml` (lo usa el desarrollo local).
- Editar `DespliegueVuelveAtrasTest.php`, `VueltaAtrasPullMissingTest.php` u otro test existente (no hace falta).
- `CHANGELOG.md`, README, push, PR, merge, despliegue.

## Crítica del plan
- `--no-build` cambia el comportamiento ante imagen ausente: antes Compose podía construirla en producción (lento, sin
  registro de que pasó); ahora falla de inmediato y el `::error::` lo hace visible. Es lo pedido.
- El 3.º test (salud fallida) va más allá de (a)-(d): cubre «lo que verifique la salud». Cambia el texto de `:381` pero
  conserva «TAMPOCO responde», que exige `DespliegueVuelveAtrasTest.php:176`.
- El 4.º y el 5.º test miran la bitácora del `docker` falso (lo que de verdad se invocó), no solo el YAML; el 5.º además
  comprueba el texto posterior a la trampa.
- El rojo (3 failed, 2 passed), el verde (5), la no regresión (92), el total (97), `pint --test`, el numstat (11/2) y los
  escáneres se midieron en una copia de la base (`git archive` de `323bcfc` en el scratchpad) con 3(a)/3(b) aplicados por
  script e historia `base → cambio`. El worktree quedó como la base (solo `vendor/` y esta carpeta, ambos ignorados).
- Riesgo: Compose sin `--no-build` en `up` (muy viejo). Mitigación: prerrequisito explícito en `reporte.md`; el fallo
  ya no queda tapado.
- Zona sensible (`.github/workflows/`): quién construye y quién revisa lo decide el arquitecto según la orden vigente.

- Primer sellado (opus), 4 objeciones aplicadas:
  1. El 1.º test prueba que la función se corta antes de los `exec`: la bitácora del `docker` falso no tiene ningún
     ` exec `, ni `cache:clear`, `ferias:vigilar`, `octane:reload` ni `curl`. Mutación medida en la copia (seguir con
     `cache:clear` y salir después): el 1.º falla en la aserción ` exec ` (`1 failed, 4 passed`).
  2. Código original del job: el `docker` falso tiene `$upViejoSale`; en el 1.º test el `up` de la vuelta atrás sale
     7 y el `up` nuevo sale 1. Se afirma `codigo === 1` y «terminó con código 7». Mutación medida (`exit "$up_rc"`):
     el 1.º falla en `toBe(1)` (`1 failed, 4 passed`).
  3. El paso 0 comprueba con `git check-ignore -q` que `.superpowers/` está ignorado (medido: `.gitignore:60`).
  4. El prerrequisito de Compose queda como PENDIENTE y lo comprueba César, o quien opere el servidor, antes del merge
     a `main`.
  Se volvió a medir en la copia: rojo `3 failed, 2 passed (14 assertions)`, verde `5 passed (23 assertions)`, total
  `contar.sh 97` → `rc=0 Tests: 70 warnings, 27 passed`, `pint --test` passed. Se agregó `## Docker permitido: no`.

- Segundo sellado (opus): el `::error::` del `up` fallido ya no afirma «El sitio NO volvió» (puede fallar por el `worker`
  con `app` sana); dice que no se puede confirmar. Frase literal nueva en `reporte.md`. El numstat 11/2 no cambia.
- Tercer sellado (opus): sangría real (14/18) aclarada y controlada línea a línea en 3(c).
PLAN_LISTO
