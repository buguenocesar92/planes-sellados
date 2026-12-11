# Plan: vuelta atrás sin depender del registro y limpieza de GHCR sin cron ni prefijo fijo (porta «rollback-limpieza» de paginaweb)

## Ronda r2
El plan sellado `fa-rollback-limpieza` se detuvo en `bloqueo.md`: el harness niega crear `.env` en el worktree, y
el plan lo pedía. Esta ronda trabaja SIN `.env`. Medido por el arquitecto sin `.env`, la suite de no regresión da
2 fallos, los dos de `HigieneDeDespliegueTest` («la contraseña de plantilla … no puede llegar a producción», que
leen `.env` y no tienen relación con el cambio). Con `--exclude-filter="plantilla.*(no.puede|no_puede)"` pasan
los 59 restantes (55 con warnings por la falta de `.env`). Esos 2 casos se corren en el CI.
`tests/Unit/VueltaAtrasPullMissingTest.php` quedó creado sin commitear por la ronda anterior: se escribe igual con
el contenido de la Tarea 1 (si ya es idéntico, el resultado es el mismo).
Conteo medido por el arquitecto sin `.env` sobre la base, con la lista completa de no regresión (10 archivos) y el
filtro: 88 tests (70 con warnings + 18), 0 fallos, 0 omitidos; sin el filtro fallan exactamente 2. `contar.sh`
(en esta carpeta) lo comprueba: sale 0 solo si pest sale 0, sin failed/skipped y passed+warnings == el total dado.

## Datos de cliente: no
El plan no contiene datos personales ni de clientes: solo workflows, tests y nombres ficticios (`ejemplo`).

## Objetivo
Portar a `ferias-api-graneros` el carril «rollback-limpieza» ya hecho en paginaweb (commits `1ffe282`, `f86aefd` y
`4135a01` de `~/Dev/muni/paginaweb-graneros`), adaptado a lo que este repo realmente tiene:

1. La vuelta atrás de `desplegar.yml` levanta la imagen anterior con `--pull missing`: usa la copia local y solo va al
   registro si falta. Hoy depende del registro (ver Diagnóstico) y la limpieza de GHCR puede haber borrado esa versión.
2. `limpieza-ghcr.yml` elige `/orgs/` o `/users/` según el tipo de dueño. Hoy usa `/users/$OWNER` fijo. Con el repo en
   una organización, la API responde 404, el paquete se omite con un `::warning::` y el job queda verde sin haber
   borrado nada. Si no puede saber el tipo de dueño, falla de forma explícita.
3. `limpieza-ghcr.yml` pierde el `schedule` y queda solo con `workflow_dispatch`, que por omisión simula. Borrar imágenes
   sin que nadie lo pida no está autorizado, y hoy la ejecución programada borra de verdad.
   - `SIMULAR` pasa a ser «simula salvo que alguien desmarque `simular` a mano». Así, un disparador que se agregue en el
     futuro (schedule, push, workflow_call) tampoco borra.

Base: `graneros/develop` = `0cf0fae379f6e08d215c4f956ca6eb3273be2fac` (al sellar). Abajo, `BASE` es ese SHA.

Antecedente: la rama local `bugfix/ghcr-organizacion` (commit `70f2458`, del 2-dic) ya traía la elección `/orgs` o
`/users` en `limpieza-ghcr.yml`, mezclada con cambios de `ci.yml`, `desplegar.yml` y `secretos.yml`. Nunca se publicó:
no hay rama remota ni PR. Su parte de minúsculas ya llegó a develop por otro camino (`tests/Unit/ImagenEnMinusculasTest.php`).
Este plan no la reutiliza: la Tarea 2 implementa lo mismo, con tests. La rama queda sin tocar; César decide si se borra.

Zona sensible: `.github/workflows/` (despliegue y borrado de paquetes).

## Diagnóstico
- `docker-compose.prod.yml:11-12` y `:82-83`: `app` y `worker` declaran `image: ${APP_IMAGE:?...}` con
  `pull_policy: always`. Por eso **cualquier** `up -d` pide la imagen al registro, aunque ya esté en el servidor.
- `.github/workflows/desplegar.yml:365-369` (`volver_atras()`, :350-380): hace `export APP_IMAGE="${IMAGEN}:${SHA_ANTERIOR}"`
  y `$COMPOSE up -d --wait --wait-timeout 240` **sin** `--pull missing`. Con `pull_policy: always` la vuelta atrás depende
  del registro; según cómo trate Compose los servicios con `build:` (`docker-compose.yml:9,63`), cae a la copia local
  o intenta un build en el servidor. `--pull missing` elimina esa dependencia de forma explícita. El fallo original
  no se reprodujo con un daemon real: el `docker` falso del test 3 lo programa como supuesto. Todo lo que sigue en la función corre con `set +e` (:353), así que el fallo queda tapado y solo se ve en el
  mensaje final de salud (:374-378).
- No hay `docker tag` de la imagen en pie ni override `pull_policy: never` en este repo (`grep -n "docker tag\|pull_policy"
  .github/workflows/desplegar.yml` solo encuentra `docker tag "$ETIQUETA" "$ULTIMA"` de :177, que es del job
  `construir`, no del rollback). A diferencia de paginaweb, aquí no hay nada que quitar: solo falta el `--pull missing`.
  La copia local de la imagen anterior existe porque es la que corría (se bajó en el despliegue anterior con el
  `$COMPOSE pull` de :401); `--pull missing` la usa y solo baja si falta. No se añade `docker tag` (ver Fuera de alcance).
- `.github/workflows/desplegar.yml:500`: el `up -d --wait --wait-timeout 240` del despliegue normal NO debe llevar
  `--pull missing`: tras `$COMPOSE pull` (:401) la imagen nueva ya está y la política `always` se mantiene.
- `.github/workflows/limpieza-ghcr.yml:22-25`: `schedule: cron '17 5 * * 0'` (semanal) además de `workflow_dispatch`.
- `.github/workflows/limpieza-ghcr.yml:62-63`: `SIMULAR: ${{ github.event_name == 'workflow_dispatch' && inputs.simular || 'false' }}`;
  el comentario de :62 dice «En la ejecución programada ... se borra de verdad». Sin schedule, solo borra quien
  lanza a mano y desmarca «simular».
- `.github/workflows/limpieza-ghcr.yml:73` (listar) y `:124` (borrar): `/users/$OWNER/packages/container/...` fijo.
  `OWNER="${GITHUB_REPOSITORY_OWNER,,}"` en :66.
- El repo cambió de dueño. `README-despliegue.md:18` cita `ghcr.io/muni-graneros/…`, pero hoy el repo está en
  `Graneros-Municipalidad`. La limpieza actúa solo sobre `ghcr.io/<dueño actual>/<repo>`; los paquetes del dueño
  anterior quedan fuera de alcance. `reporte.md` lo dice.
- La primera vuelta atrás después del cambio de dueño no se arregla con `--pull missing`:
  - La imagen en pie se llama `ghcr.io/muni-graneros/…` (`README-despliegue.md:18`).
  - `IMAGEN` se arma con el dueño nuevo (`desplegar.yml:220`), así que `${IMAGEN}:${SHA_ANTERIOR}` no existe en el
    servidor con ese nombre y tampoco en el registro nuevo si ese SHA nunca se publicó ahí.
  - Prerrequisito antes del merge a `main`: comprobar en el servidor que existe
    `ghcr.io/graneros-municipalidad/ferias-api-graneros:<SHA en pie>` (`docker image ls`). Si no existe, hacer un
    `docker tag` manual de la imagen en pie (lo hace César).
  - `reporte.md` lo dice literalmente.
- Cabecera `.github/workflows/limpieza-ghcr.yml:3-5` dice «Una vez por semana»: hay que actualizarla.
- Referencia paginaweb (leída con `git show`): `tests/Unit/VueltaAtrasPullMissingTest.php`,
  `tests/Feature/DespliegueSinDependenciaDelRegistroTest.php`, `tests/Unit/LimpiezaGhcrTest.php` (5 casos de dueño +
  test sin schedule). Se porta el equivalente que aplica; `DespliegueSinDependenciaDelRegistroTest` no se porta
  entero porque presupone el `docker tag` y el override que este repo no tiene.
- Tests existentes que el cambio tiene que respetar (medidos en esta rama sin `.env`; ver «Ronda r2»):
  - `tests/Feature/DespliegueVuelveAtrasTest.php:147` exige `up -d --wait` tras volver, y `:132` y `:157`
    `up -d --wait --wait-timeout`. Por eso el flag va **al final**: `up -d --wait --wait-timeout 240 --pull missing`
    (en paginaweb iba antes y hubo que editar el test; aquí no hace falta tocarlo). El patrón de falla de `:157`
    solo apunta al SHA nuevo.
  - `tests/Feature/WorkflowDeDespliegueTest.php:59-63` prohíbe `graneros`, `paginaweb` y `municipal` en
    `desplegar.yml` (solo se descuenta `secretos-graneros`): el comentario nuevo de `desplegar.yml` no puede
    contenerlas. Los tests nuevos (otros archivos) tampoco las usan: usan `ejemplo`.
  - `tests/Feature/HigieneDeWorkflowsTest.php:43-67`: el job `limpiar` puede pedir `packages: write`. No se toca.
  - `tests/Feature/HigieneDeWorkflowsTest.php:105-115`: `limpieza-ghcr.yml` debe contener `GITHUB_REPOSITORY#*/` y no
    el paquete fijo del scaffold. No se toca.
- `.github/workflows/limpieza-ghcr.yml:73-76`: si `gh api` falla (404 con el prefijo equivocado), escribe
  `::warning::No se pudo listar $PKG (...); se omite.` y sigue: el job termina verde.
  - `tests/Feature/HigieneDeDespliegueTest.php` y `tests/Unit/ImagenEnMinusculasTest.php`: no tocan lo editado.
- Los tests no necesitan base de datos: `tests/Pest.php` solo extiende `TestCase` en Feature/Generador, sin
  `RefreshDatabase` (comentado, :19), y `tests/TestCase.php` solo hace `withoutVite()`. Corrieron 61 tests en verde
  (502 aserciones) sin MariaDB. Esta ronda trabaja sin `.env` (ver «Ronda r2»): los 2 casos de `HigieneDeDespliegueTest`
  que leen `.env` se excluyen con `--exclude-filter` y corren en el CI; el resto pasa con warnings.
- Barrido de tests que leen `desplegar.yml` o `limpieza-ghcr.yml` (`grep -rlE "limpieza-ghcr|desplegar\.yml" tests`):
  además de los de arriba, `tests/Feature/ComposerEnElBuildTest.php`, `tests/Feature/DespliegueEsperaAlCiTest.php`, `tests/Unit/TokenDeComposerSinDiscoTest.php`, `tests/Unit/WorkflowRunRamaRealTest.php`, `tests/Feature/Integracion/MigracionDeSeudonimizacionPendeTest.php`.
  Medidos por el arquitecto sin `.env` en la base: 14 en verde, 0 omitidos, salida 0. Entran a la no regresión.
  `tests/despliegue/redis-datos-de-root.sh` solo lo nombra en un comentario y usa Docker: queda fuera (no hay Docker).

## Patrones de diseño (Refactoring Guru)
No aplica: son cambios de configuración de workflows y sus tests. No se introducen clases.

## Entorno
- `PHP=/tmp/pest-privado-develop-verde/bin/php` (PHP 8.5.13). Composer:
  `/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer/composer`.
  `COMPOSER_NO_INTERACTION=1`. En comandos de `verificar.sh` usar rutas absolutas a `php` (sin depender de `$PATH`).
- Sin Docker (los tests usan `docker`, `git`, `gh`, `curl` falsos dentro del PATH del proceso). Sin push ni PR. No
  tocar `.githooks` ni `~/.claude`. No escribir fuera del worktree
  `/home/cesar/ai-worktrees/fa-rollback`, salvo directorios temporales que los propios tests crean y borran.
- Preparación (una vez): comprobar `vendor/`. El arquitecto ya corrió `composer install --no-scripts` en este worktree.
  - Si falta, correr
    `PATH=/tmp/claude-1000/-home-cesar-Dev/06f61a32-486b-430f-b4f3-cf92d2530d97/scratchpad/bin-composer:/tmp/pest-privado-develop-verde/bin:$PATH composer install --no-scripts`.
    Sin scripts no se republican los assets de Filament en `public/`.
  - Si esa ruta de composer no existe, usar el `composer` del `PATH` con `PATH=/tmp/pest-privado-develop-verde/bin:$PATH`.
  - Si nada funciona, o un comando falla con «No queda espacio en el dispositivo»: `bloqueo.md` y detenerse. No
    borrar nada en `/tmp`. NO crear `.env` (el harness lo niega): se trabaja sin él, ver «Ronda r2».
- `git status --short` debe mostrar solo los archivos de cada tarea (`vendor/` y `.superpowers/` están ignorados); tras cada commit se
  comprueba con `verificar.sh` que el árbol quedó limpio (paso «Árbol limpio» de cada tarea).
- Commit: `PATH=/tmp/pest-privado-develop-verde/bin:$PATH git -c core.fsmonitor=false commit --only -m "<mensaje>" -- <rutas>` (el hook
  pre-commit corre Pint con el `php` del `PATH` y termina en `|| true`: sin este `PATH` podría fallar sin avisar). Mensaje en español, concisos, con el
  porqué, sin ninguna atribución a IA. Nunca `--no-verify`. Si el hook pre-commit falla, corregir la causa.
- Toda verificación con
  `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fa-rollback-limpieza-r2 <N|final> [--rojo] '<comando>'`.
  `verificacion.txt` es de solo anexar. En cada tarea, el paso `--rojo` va ANTES de tocar el workflow.
- Comando de tests de workflows (verificado, 61 en verde en la rama sin cambios):
  `/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Unit/TokenDeComposerSinDiscoTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Feature/Integracion/MigracionDeSeudonimizacionPendeTest.php`
  (`DB_DATABASE` ya lo fija `phpunit.xml` con `force`).

## Tarea 1: la vuelta atrás usa la copia local con `--pull missing`

### Pasos
1. Escribir `tests/Unit/VueltaAtrasPullMissingTest.php` con el contenido de abajo (ya existe sin commitear, residuo
   del intento anterior; si es idéntico, el resultado es el mismo). El paso 6 compara el commiteado con el del disco.
2. Rojo: `verificar.sh fa-rollback-limpieza-r2 1 --rojo '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/VueltaAtrasPullMissingTest.php'`.
   Tienen que fallar 2 tests (el 1.º y el 3.º); el 2.º y el 4.º pasan ya (son guardas del despliegue normal).
   2b. Cantidad exacta: `verificar.sh fa-rollback-limpieza-r2 1 'bash -c "COLUMNS=200 /tmp/pest-privado-develop-verde/bin/php vendor/bin/pest --colors=never tests/Unit/VueltaAtrasPullMissingTest.php 2>&1 | grep -qE \"2 failed, 2 passed\""'` (salida 0).
3. En `.github/workflows/desplegar.yml`, dentro de `volver_atras()`, sustituir (:368-369)
   ```
                 export APP_IMAGE="${IMAGEN}:${SHA_ANTERIOR}"
                 $COMPOSE up -d --wait --wait-timeout 240
   ```
   por (misma sangría de 14 espacios; `--pull missing` al FINAL):
   ```
                 export APP_IMAGE="${IMAGEN}:${SHA_ANTERIOR}"
                 # `--pull missing` pisa el `pull_policy: always` de docker-compose.prod.yml
                 # solo acá: la imagen anterior ya está en el servidor (era la que corría)
                 # y se usa tal cual; solo se baja del registro si falta. Sin esto la vuelta
                 # atrás dependía de que la limpieza de paquetes no hubiera borrado esa versión.
                 $COMPOSE up -d --wait --wait-timeout 240 --pull missing
   ```
   No tocar el `up -d --wait --wait-timeout 240` de :500 (despliegue normal). El comentario no puede contener
   «graneros», «paginaweb» ni «municipal».
4. Verde: `verificar.sh fa-rollback-limpieza-r2 1 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/VueltaAtrasPullMissingTest.php'` (4 en verde).
5. No regresión: `verificar.sh fa-rollback-limpieza-r2 1 'bash -c "/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Unit/TokenDeComposerSinDiscoTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Feature/Integracion/MigracionDeSeudonimizacionPendeTest.php --exclude-filter=\"plantilla.*(no.puede|no_puede)\""'`.
   5b. Conteo exacto: `verificar.sh fa-rollback-limpieza-r2 1 'bash -c "bash .superpowers/minimax/fa-rollback-limpieza-r2/contar.sh 88 tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Unit/TokenDeComposerSinDiscoTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Feature/Integracion/MigracionDeSeudonimizacionPendeTest.php --exclude-filter=\"plantilla.*(no.puede|no_puede)\""'` (salida 0; 88 medido).
   Si algún test existente falla por el cambio, NO editarlo: `bloqueo.md` y detenerse.
6. Formato antes del commit: `verificar.sh fa-rollback-limpieza-r2 1 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pint --test tests/Unit/VueltaAtrasPullMissingTest.php'` (salida 0; si no, correr `/tmp/pest-privado-develop-verde/bin/php vendor/bin/pint tests/Unit/VueltaAtrasPullMissingTest.php`, re-correr el verde de la tarea y repetir este paso).
   Commit: `PATH=/tmp/pest-privado-develop-verde/bin:$PATH git -c core.fsmonitor=false commit --only -m "fix(despliegue): la vuelta atrás usa la imagen local y la baja solo si falta" -- .github/workflows/desplegar.yml tests/Unit/VueltaAtrasPullMissingTest.php`.
   Después: `verificar.sh fa-rollback-limpieza-r2 1 'bash -c "git show HEAD:tests/Unit/VueltaAtrasPullMissingTest.php | diff - tests/Unit/VueltaAtrasPullMissingTest.php"'` (salida 0).
   Árbol limpio tras el commit: `verificar.sh fa-rollback-limpieza-r2 1 'bash -c "test -z \"\$(git status --short --untracked-files=all)\""'` (salida 0; `.superpowers/` y `vendor/` están ignorados).

### Tests de aceptación: `tests/Unit/VueltaAtrasPullMissingTest.php`
```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/*
 * La vuelta atrás no puede depender de que el registro conserve la imagen
 * anterior. docker-compose.prod.yml declara `pull_policy: always` en `app` y
 * en `worker`: sin más, `up -d` de la vuelta atrás pide la imagen al registro
 * aunque ya esté en el servidor, y si la limpieza de paquetes la borró la
 * vuelta atrás falla justo cuando hace falta. `--pull missing` pisa esa
 * política solo en la vuelta atrás: usa la copia local y baja la imagen
 * únicamente si falta.
 */

const VUELTA_PM_SHA_NUEVO = 'aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa';
const VUELTA_PM_SHA_VIEJO = 'bbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbbb';

function vueltaAtrasPmGuion(): string
{
    $flujo = Yaml::parseFile(dirname(__DIR__, 2).'/.github/workflows/desplegar.yml');

    foreach ($flujo['jobs']['desplegar']['steps'] as $paso) {
        if (($paso['name'] ?? '') === 'Desplegar y verificar') {
            return (string) $paso['run'];
        }
    }

    throw new RuntimeException('no está el paso «Desplegar y verificar»');
}

/** Cuerpo de la función volver_atras(), hasta la línea que arma la trampa. */
function vueltaAtrasPmCuerpo(): string
{
    $codigo = vueltaAtrasPmGuion();
    $inicio = strpos($codigo, 'volver_atras() {');
    $fin = strpos($codigo, 'trap volver_atras EXIT');

    if ($inicio === false || $fin === false || $fin <= $inicio) {
        throw new RuntimeException('no se encontró volver_atras() en el paso de despliegue');
    }

    return substr($codigo, $inicio, $fin - $inicio);
}

function vueltaAtrasPmSinBash(): bool
{
    return trim((string) shell_exec('command -v bash')) === '';
}

/**
 * Corre el paso de despliegue con `docker`, `git`, `curl` y `sleep` falsos. El
 * `docker` falso imita el registro SIN la imagen anterior y la copia local SÍ
 * presente: la levanta solo si la invocación pide `--pull missing`; si no, la
 * pide al registro y falla.
 *
 * @return array{codigo:int, bitacora:string, salida:string}
 */
function vueltaAtrasPmCorrer(string $fallaSi): array
{
    $dir = sys_get_temp_dir().'/vuelta-pm-'.bin2hex(random_bytes(4));
    $bin = "$dir/bin";
    mkdir("$dir/trabajo/.git", 0777, true);
    mkdir($bin);
    touch("$dir/trabajo/.env.host");
    file_put_contents("$dir/trabajo/.ultimo-sha-desplegado", VUELTA_PM_SHA_VIEJO."\n");

    $bitacora = "$dir/bitacora";
    $viejo = 'ghcr.io/ejemplo/sistema:'.VUELTA_PM_SHA_VIEJO;

    file_put_contents("$bin/docker", <<<SH
#!/bin/bash
linea="APP_IMAGE=\${APP_IMAGE:-} \$*"
echo "docker \$linea" >> '$bitacora'
if echo "\$linea" | grep -qE '$fallaSi'; then exit 1; fi
case "\$*" in
  *"migrate:status --no-ansi"*) echo '[1] Ran' ;;
esac
if echo "\$linea" | grep -q "APP_IMAGE=$viejo " && echo "\$linea" | grep -q ' up -d'; then
    if echo "\$linea" | grep -q -- '--pull missing'; then
        echo "usa-copia-local" >> '$bitacora'
    else
        echo "pull-del-registro" >> '$bitacora'
        echo "Error response from daemon: failed to resolve reference \"$viejo\": not found" >&2
        exit 1
    fi
fi
exit 0
SH);
    file_put_contents("$bin/git", "#!/bin/bash\necho \"git \$*\" >> '$bitacora'\nexit 0\n");
    file_put_contents("$bin/sleep", "#!/bin/bash\n");
    file_put_contents("$bin/curl", "#!/bin/bash\nexit 0\n");
    foreach (['docker', 'git', 'sleep', 'curl'] as $falso) {
        chmod("$bin/$falso", 0755);
    }

    $proceso = new Process(['bash', '-c', vueltaAtrasPmGuion()], "$dir/trabajo", [
        'PATH' => "$bin:".getenv('PATH'),
        'IMAGEN' => 'ghcr.io/ejemplo/sistema',
        'SHA' => VUELTA_PM_SHA_NUEVO,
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

it('la vuelta atrás levanta la imagen anterior con --pull missing', function (): void {
    expect(vueltaAtrasPmCuerpo())
        ->toContain('$COMPOSE up -d --wait --wait-timeout 240 --pull missing');
});

it('solo la vuelta atrás usa --pull missing: el despliegue normal sigue bajando la imagen nueva', function (): void {
    $codigo = vueltaAtrasPmGuion();
    $despuesDeLaTrampa = substr($codigo, (int) strpos($codigo, 'trap volver_atras EXIT'));

    expect($despuesDeLaTrampa)
        ->toContain('$COMPOSE up -d --wait --wait-timeout 240')
        ->not->toContain('--pull missing')
        ->not->toContain('pull_policy');
});

it('si el registro ya no tiene la imagen anterior, la vuelta atrás usa la copia local', function (): void {
    $r = vueltaAtrasPmCorrer(
        fallaSi: 'APP_IMAGE=\S+:'.VUELTA_PM_SHA_NUEVO.' .* up -d --wait --wait-timeout',
    );

    expect($r['codigo'])->not->toBe(0, $r['salida'])
        ->and($r['bitacora'])->toContain('usa-copia-local')
        ->and($r['bitacora'])->not->toContain('pull-del-registro')
        ->and($r['salida'])->toContain('El sitio volvió a '.VUELTA_PM_SHA_VIEJO);
})->skip(fn (): bool => vueltaAtrasPmSinBash(), 'sin bash en este entorno');

it('un despliegue sano no usa --pull missing', function (): void {
    $r = vueltaAtrasPmCorrer(fallaSi: '^$');

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['bitacora'])->not->toContain('--pull missing');
})->skip(fn (): bool => vueltaAtrasPmSinBash(), 'sin bash en este entorno');
```
(Probado por el arquitecto en una copia del repo: sin el cambio fallan el 1.º y el 3.º; con el cambio, los 4 pasan.)

## Tarea 2: la limpieza elige `/orgs` o `/users` según el dueño

### Pasos
1. Crear `tests/Unit/LimpiezaGhcrTest.php` con el contenido de abajo.
2. Rojo: `verificar.sh fa-rollback-limpieza-r2 2 --rojo '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/LimpiezaGhcrTest.php'`.
   Tienen que fallar 4 tests (organización, falla de consulta, tipo inesperado, prefijo de borrar); el de `/users` pasa ya.
   2b. Cantidad exacta: `verificar.sh fa-rollback-limpieza-r2 2 'bash -c "COLUMNS=200 /tmp/pest-privado-develop-verde/bin/php vendor/bin/pest --colors=never tests/Unit/LimpiezaGhcrTest.php 2>&1 | grep -qE \"4 failed, 1 passed\""'` (salida 0).
3. En `.github/workflows/limpieza-ghcr.yml`, justo ANTES de `for PKG in $PAQUETES; do` (:71) y después de la línea
   `ACCEPT=...` (:69), insertar (sangría de 10 espacios, como el resto del script):
   ```
             # El dueño puede ser una organización o una cuenta de usuario, y la API de
             # paquetes usa un prefijo distinto para cada caso: con el equivocado responde
             # 404, el paquete se omite con un aviso y el job queda verde sin borrar nada.
             # Por eso el tipo se consulta antes y, si no se puede, se falla en vez de adivinar.
             if ! TIPO="$(gh api "users/$OWNER" --jq .type 2>err.txt)"; then
               echo "::error::No se pudo consultar el tipo de $OWNER ($(head -c 200 err.txt | tr '\n\r' '  ')): la API de paquetes necesita /orgs o /users. No se borró nada."
               exit 1
             fi
             case "$TIPO" in
               Organization) PREFIJO='orgs' ;;
               User) PREFIJO='users' ;;
               *)
                 echo "::error::Tipo de dueño inesperado para $OWNER: ${TIPO//[$'\n\r']/ }. No se borró nada."
                 exit 1
                 ;;
             esac

   ```
   Y cambiar las dos rutas fijas: `gh api --paginate "/users/$OWNER/packages/container/$PKG/versions?per_page=100"` (:73) →
   `"/$PREFIJO/$OWNER/packages/container/..."`, y `gh api -X DELETE "/users/$OWNER/packages/container/$PKG/versions/$ID"`
   (:124) → `"/$PREFIJO/$OWNER/packages/container/$PKG/versions/$ID"`. No tocar nada más (KEEP, jq, manifiestos,
   `GITHUB_REPOSITORY#*/`).
4. Verde: `verificar.sh fa-rollback-limpieza-r2 2 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/LimpiezaGhcrTest.php'` (5 en verde).
5. No regresión: `verificar.sh fa-rollback-limpieza-r2 2 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Unit/TokenDeComposerSinDiscoTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Feature/Integracion/MigracionDeSeudonimizacionPendeTest.php'` (exige `GITHUB_REPOSITORY#*/` y permisos).
6. Formato antes del commit: `verificar.sh fa-rollback-limpieza-r2 2 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pint --test tests/Unit/LimpiezaGhcrTest.php'` (salida 0; si no, correr `/tmp/pest-privado-develop-verde/bin/php vendor/bin/pint tests/Unit/LimpiezaGhcrTest.php`, re-correr el verde de la tarea y repetir este paso).
   Commit: `PATH=/tmp/pest-privado-develop-verde/bin:$PATH git -c core.fsmonitor=false commit --only -m "fix(ghcr): la limpieza usa /orgs o /users según el tipo de dueño" -- .github/workflows/limpieza-ghcr.yml tests/Unit/LimpiezaGhcrTest.php`.
   Después: `verificar.sh fa-rollback-limpieza-r2 2 'bash -c "git show HEAD:tests/Unit/LimpiezaGhcrTest.php | diff - tests/Unit/LimpiezaGhcrTest.php"'`
   tiene que salir 0: comprueba que lo commiteado coincide con el disco (el formato ya lo garantizó `pint --test`).
   Árbol limpio tras el commit: `verificar.sh fa-rollback-limpieza-r2 2 'bash -c "test -z \"\$(git status --short --untracked-files=all)\""'` (salida 0; `.superpowers/` y `vendor/` están ignorados).

### Tests de aceptación: `tests/Unit/LimpiezaGhcrTest.php`
```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/*
 * La limpieza de paquetes de GHCR borra imágenes: la API de paquetes usa
 * /orgs/<dueño> para una organización y /users/<dueño> para una cuenta de
 * usuario. Con el prefijo equivocado la API responde 404, el paquete se omite
 * con un aviso y el job queda verde sin haber borrado nada.
 */

$flujoLimpieza = static fn (): array => (array) Yaml::parseFile(
    dirname(__DIR__, 2).'/.github/workflows/limpieza-ghcr.yml'
);

$scriptLimpieza = static function () use ($flujoLimpieza): string {
    foreach ((array) $flujoLimpieza()['jobs']['limpiar']['steps'] as $paso) {
        if (isset($paso['run'])) {
            return (string) $paso['run'];
        }
    }

    throw new RuntimeException('no hay ningún paso con script en el job «limpiar»');
};

function limpiezaGhcrSinBashOJq(): bool
{
    return trim((string) shell_exec('command -v bash')) === '' || trim((string) shell_exec('command -v jq')) === '';
}

/**
 * Corre el script de limpieza con un `gh` falso que anota cada llamada. La
 * lista de paquetes sale vacía: basta para saber qué prefijo se usó.
 *
 * @param  string  $tipo  lo que responde la consulta del tipo de dueño; «falla» la hace fallar
 * @return array{codigo:int, bitacora:string, salida:string}
 */
function limpiezaGhcrCorrer(string $script, string $tipo): array
{
    $dir = sys_get_temp_dir().'/limpieza-ghcr-'.bin2hex(random_bytes(4));
    $bin = "$dir/bin";
    mkdir($bin, 0777, true);
    $bitacora = "$dir/bitacora";
    file_put_contents("$bin/gh", <<<'SH'
#!/bin/bash
echo "gh $*" >> "$BITACORA_FALSA"
if [[ "$*" == *packages* ]]; then
    exit 0
fi
if [[ "$*" == *users/ejemplo-org* ]]; then
    if [ "$FALSO_TIPO" = falla ]; then
        exit 1
    fi
    echo "$FALSO_TIPO"
    exit 0
fi
exit 0
SH);
    chmod("$bin/gh", 0755);

    $proceso = new Process(['bash', '-c', $script], $dir, [
        'PATH' => "$bin:".getenv('PATH'),
        'GITHUB_REPOSITORY' => 'Ejemplo-Org/sistema-ejemplo',
        'GITHUB_REPOSITORY_OWNER' => 'Ejemplo-Org',
        'PAQUETES_GHCR' => '',
        'KEEP' => '3',
        'SIMULAR' => 'true',
        'GH_TOKEN' => 'x',
        'GITHUB_ACTOR' => 'x',
        'FALSO_TIPO' => $tipo,
        'BITACORA_FALSA' => $bitacora,
    ]);
    $proceso->setTimeout(30)->run();

    $resultado = [
        'codigo' => (int) $proceso->getExitCode(),
        'bitacora' => (string) @file_get_contents($bitacora),
        'salida' => $proceso->getOutput().$proceso->getErrorOutput(),
    ];

    (new Process(['rm', '-rf', $dir]))->run();

    return $resultado;
}

it('con dueño organización lista los paquetes por /orgs', function () use ($scriptLimpieza): void {
    $r = limpiezaGhcrCorrer($scriptLimpieza(), 'Organization');

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['bitacora'])->toContain('/orgs/ejemplo-org/packages/container/sistema-ejemplo/versions?per_page=100')
        ->and($r['bitacora'])->not->toContain('/users/ejemplo-org/packages');
})->skip(fn (): bool => limpiezaGhcrSinBashOJq(), 'sin bash o jq');

it('con dueño usuario lista los paquetes por /users', function () use ($scriptLimpieza): void {
    $r = limpiezaGhcrCorrer($scriptLimpieza(), 'User');

    expect($r['codigo'])->toBe(0, $r['salida'])
        ->and($r['bitacora'])->toContain('/users/ejemplo-org/packages/container/sistema-ejemplo/versions?per_page=100')
        ->and($r['bitacora'])->not->toContain('/orgs/ejemplo-org/packages');
})->skip(fn (): bool => limpiezaGhcrSinBashOJq(), 'sin bash o jq');

it('si no puede consultar el tipo de dueño falla sin listar ni borrar nada', function () use ($scriptLimpieza): void {
    $r = limpiezaGhcrCorrer($scriptLimpieza(), 'falla');

    expect($r['codigo'])->not->toBe(0)
        ->and($r['salida'])->toContain('No se pudo consultar el tipo de ejemplo-org')
        ->and($r['salida'])->toContain('No se borró nada')
        ->and($r['bitacora'])->not->toContain('packages');
})->skip(fn (): bool => limpiezaGhcrSinBashOJq(), 'sin bash o jq');

it('con un tipo de dueño inesperado falla sin listar ni borrar nada', function () use ($scriptLimpieza): void {
    $r = limpiezaGhcrCorrer($scriptLimpieza(), 'Bot');

    expect($r['codigo'])->not->toBe(0)
        ->and($r['salida'])->toContain('Tipo de dueño inesperado para ejemplo-org: Bot')
        ->and($r['bitacora'])->not->toContain('packages');
})->skip(fn (): bool => limpiezaGhcrSinBashOJq(), 'sin bash o jq');

it('borrar usa el mismo prefijo que listar y no queda ningún /users/$OWNER fijo', function () use ($scriptLimpieza): void {
    $codigo = $scriptLimpieza();

    expect($codigo)
        ->not->toContain('/users/$OWNER/')
        ->toContain('gh api --paginate "/$PREFIJO/$OWNER/packages/container/$PKG/versions?per_page=100"')
        ->toContain('gh api -X DELETE "/$PREFIJO/$OWNER/packages/container/$PKG/versions/$ID"');
});
```
(Probado por el arquitecto en una copia del repo: sin el cambio fallan 4 y pasa el de `/users`; con el cambio pasan los 5.)

## Tarea 3: la limpieza solo corre a mano (sin `schedule`)

### Pasos
1. Añadir `use Tests\Support\ExpresionDeActions;` junto a los otros `use` del archivo (después de
   `use Symfony\Component\Yaml\Yaml;`). Añadir a `tests/Unit/LimpiezaGhcrTest.php` los dos tests de abajo, justo después de la definición de `$flujoLimpieza`
   (antes de `$scriptLimpieza`). No tocar los demás.
2. Rojo, con el archivo entero y sin `--filter`:
   `verificar.sh fa-rollback-limpieza-r2 3 --rojo '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/LimpiezaGhcrTest.php'`.
   - Se espera que fallen exactamente los 2 tests nuevos y pasen los 5 de la Tarea 2.
   - Comprobarlo:
     `verificar.sh fa-rollback-limpieza-r2 3 'bash -c "COLUMNS=200 /tmp/pest-privado-develop-verde/bin/php vendor/bin/pest --colors=never tests/Unit/LimpiezaGhcrTest.php 2>&1 | grep -qE \"2 failed, 5 passed\""'`.
   - Si el resultado es otro: `bloqueo.md`.
3. En `.github/workflows/limpieza-ghcr.yml`, ubicando cada cambio por su TEXTO (no por número de línea; la Tarea 2 ya
   movió las líneas) y en este orden:
   - (a) Borrar exactamente las dos líneas cuyo texto es `  schedule:` y `    - cron: '17 5 * * 0'` (en la base, :23-24),
     sin tocar `on:` ni `  workflow_dispatch:`. `on:` queda solo con `workflow_dispatch` (con su input `simular`,
     `default: true`). Control inmediato:
     `verificar.sh fa-rollback-limpieza-r2 3 'bash -c "grep -c \"^on:\$\" .github/workflows/limpieza-ghcr.yml | grep -qx 1 && ! grep -qE \"schedule:|cron:\" .github/workflows/limpieza-ghcr.yml"'` (salida 0).
   - (b) Cabecera: reemplazar las dos líneas que empiezan con `# sube una imagen nueva etiquetada` y
     `# se conservan las últimas versiones etiquetadas` (en la base, :4-5) por estas 3 líneas (la línea
     «# Ahorro de almacenamiento…» no se toca):
     ```
     # sube una imagen nueva etiquetada con el SHA y nunca se borra ninguna. Se corre solo a mano
     # (workflow_dispatch; por omisión simula y no borra nada): conserva las últimas versiones
     # etiquetadas y borra el resto. No tiene cron: borrar imágenes sin que nadie lo pida no está autorizado.
     ```
     (la línea 3, «# Ahorro de almacenamiento…», queda igual; la frase «nunca se borra ninguna» debe quedar UNA sola vez).
   - (c) Reemplazar la línea `          # En la ejecución programada no hay input: ahí se borra de verdad.` y la línea
     siguiente, que empieza con `          SIMULAR:` (en la base, :62-63), por este bloque (misma sangría):
     ```
               # Solo se borra si quien lo lanza a mano desmarca «simular». Cualquier otro
               # evento (o un disparador que se agregue en el futuro) solo simula.
               SIMULAR: ${{ (github.event_name == 'workflow_dispatch' && format('{0}', inputs.simular) == 'false') && 'false' || 'true' }}
     ```
4. Verde: `verificar.sh fa-rollback-limpieza-r2 3 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/LimpiezaGhcrTest.php'` (7 en verde).
   4b. No regresión: `verificar.sh fa-rollback-limpieza-r2 3 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Feature/HigieneDeWorkflowsTest.php tests/Unit/LimpiezaGhcrTest.php'`
   tiene que salir 0 antes del commit.
5. Formato antes del commit: `verificar.sh fa-rollback-limpieza-r2 3 '/tmp/pest-privado-develop-verde/bin/php vendor/bin/pint --test tests/Unit/LimpiezaGhcrTest.php'` (salida 0; si no, correr `/tmp/pest-privado-develop-verde/bin/php vendor/bin/pint tests/Unit/LimpiezaGhcrTest.php`, re-correr el verde de la tarea y repetir este paso).
   Commit: `PATH=/tmp/pest-privado-develop-verde/bin:$PATH git -c core.fsmonitor=false commit --only -m "chore(ghcr): la limpieza solo corre a mano, sin cron" -- .github/workflows/limpieza-ghcr.yml tests/Unit/LimpiezaGhcrTest.php`.
   Después: `verificar.sh fa-rollback-limpieza-r2 3 'grep -q "use Tests.Support.ExpresionDeActions;" tests/Unit/LimpiezaGhcrTest.php'` (salida 0).
   Y: `verificar.sh fa-rollback-limpieza-r2 3 'bash -c "git show HEAD:tests/Unit/LimpiezaGhcrTest.php | diff - tests/Unit/LimpiezaGhcrTest.php"'` (salida 0).
   Árbol limpio tras el commit: `verificar.sh fa-rollback-limpieza-r2 3 'bash -c "test -z \"\$(git status --short --untracked-files=all)\""'` (salida 0; `.superpowers/` y `vendor/` están ignorados).

### Test de aceptación (añadir a `tests/Unit/LimpiezaGhcrTest.php`)
```php
it('la limpieza solo corre a mano: sin schedule ni cron', function () use ($flujoLimpieza): void {
    // Symfony Yaml puede leer `on:` como `true` (ver tests/Feature/DespliegueEsperaAlCiTest.php:21-29).
    $f = $flujoLimpieza();
    $disparadores = (array) ($f['on'] ?? $f[true] ?? []);

    expect($disparadores)->toHaveKey('workflow_dispatch')
        ->and($disparadores)->not->toHaveKey('schedule')
        ->and(array_keys($disparadores))->toBe(['workflow_dispatch'])
        ->and((bool) ($disparadores['workflow_dispatch']['inputs']['simular']['default'] ?? false))->toBeTrue();
});

it('por omisión simula: solo borra quien desmarca simular a mano, y los comentarios no prometen cron', function () use ($flujoLimpieza): void {
    $env = (array) ($flujoLimpieza()['jobs']['limpiar']['steps'][0]['env'] ?? []);
    $crudo = (string) file_get_contents(dirname(__DIR__, 2).'/.github/workflows/limpieza-ghcr.yml');

    expect((string) ($env['SIMULAR'] ?? ''))
        ->toBe("\${{ (github.event_name == 'workflow_dispatch' && format('{0}', inputs.simular) == 'false') && 'false' || 'true' }}");

    // En Actions `null == false` es verdadero: sin `format`, un input ausente borraría de verdad.
    $valor = static fn (array $ctx): string => ExpresionDeActions::interpolar((string) ($env['SIMULAR'] ?? ''), $ctx);
    expect($valor(['github.event_name' => 'workflow_dispatch', 'inputs.simular' => false]))->toBe('false')
        ->and($valor(['github.event_name' => 'workflow_dispatch', 'inputs.simular' => true]))->toBe('true')
        ->and($valor(['github.event_name' => 'workflow_dispatch']))->toBe('true')
        ->and($valor(['github.event_name' => 'schedule']))->toBe('true')
        ->and($valor(['github.event_name' => 'workflow_call', 'inputs.simular' => false]))->toBe('true');
    expect($crudo)->not->toContain('Una vez por semana')
        ->and($crudo)->not->toContain('ejecución programada')
        ->and($crudo)->toContain('Se corre solo a mano')
        ->and(substr_count($crudo, 'nunca se borra ninguna'))->toBe(1);
});
```
(`limpieza-ghcr.yml` tiene un solo paso: `steps[0]` es el que lleva `env.SIMULAR`.)

## Verificación final
1. Suite de workflows completa (todos los archivos tocados y los que los vigilan):
   `verificar.sh fa-rollback-limpieza-r2 final 'bash -c "/tmp/pest-privado-develop-verde/bin/php vendor/bin/pest tests/Unit/VueltaAtrasPullMissingTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Unit/TokenDeComposerSinDiscoTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Feature/Integracion/MigracionDeSeudonimizacionPendeTest.php --exclude-filter=\"plantilla.*(no.puede|no_puede)\""'`
   (salida 0; no necesita base de datos ni `.env`; los 2 casos excluidos van al CI).
   Conteo exacto: `verificar.sh fa-rollback-limpieza-r2 final 'bash -c "bash .superpowers/minimax/fa-rollback-limpieza-r2/contar.sh 99 tests/Unit/VueltaAtrasPullMissingTest.php tests/Unit/LimpiezaGhcrTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeWorkflowsTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Feature/ComposerEnElBuildTest.php tests/Feature/DespliegueEsperaAlCiTest.php tests/Unit/TokenDeComposerSinDiscoTest.php tests/Unit/WorkflowRunRamaRealTest.php tests/Feature/Integracion/MigracionDeSeudonimizacionPendeTest.php --exclude-filter=\"plantilla.*(no.puede|no_puede)\""'`
   (salida 0; 99 = 88 medidos + 4 de `VueltaAtrasPullMissingTest` + 7 de `LimpiezaGhcrTest`). Si da otro número,
   `bloqueo.md` con la salida; no se ajusta el número.
   Nombres globales sin duplicar en `tests/` (cada función/constante de los dos tests nuevos aparece una sola vez):
   `verificar.sh fa-rollback-limpieza-r2 final 'bash -c "test \$(grep -rhoE \"^function (vueltaAtrasPm|limpiezaGhcr)[A-Za-z]*|^const VUELTA_PM_[A-Z_]+\" tests/ | sort | uniq -d | wc -l) -eq 0"'` (salida 0).
2. Alcance exacto:
   `verificar.sh fa-rollback-limpieza-r2 final 'bash -c "diff <(git diff --name-only 0cf0fae379f6e08d215c4f956ca6eb3273be2fac...HEAD | sort) <(printf \"%s\n\" .github/workflows/desplegar.yml .github/workflows/limpieza-ghcr.yml tests/Unit/LimpiezaGhcrTest.php tests/Unit/VueltaAtrasPullMissingTest.php | sort)"'`.
   Sale 0 solo si aparecen exactamente esos cuatro archivos.
3. `verificar.sh fa-rollback-limpieza-r2 final 'red-team-fuzzer --base 0cf0fae379f6e08d215c4f956ca6eb3273be2fac .'`
4. `verificar.sh fa-rollback-limpieza-r2 final 'HOME=/home/cesar universal-pattern-detector --with-semgrep --base 0cf0fae379f6e08d215c4f956ca6eb3273be2fac .'`
   - Salida 1 = hallazgo alto: se corrige.
   - Salida 2 = fallo del entorno: `bloqueo.md` con la salida real. No se cambia código.
5. Ningún test local prueba que `--pull missing` gane sobre `pull_policy: always`: los tests usan un `docker` falso.
   Queda sin probar hasta la primera vuelta atrás real o una prueba con un daemon de verdad. `reporte.md` lo dice
   explícitamente y dice también que el fallo original **no se reprodujo** con un daemon real (el test 3 lo supone).
   `reporte.md` incluye literal: «si la copia local se podó y el registro tampoco la tiene, Compose intenta construir
   la imagen en el servidor (`build:` de `docker-compose.yml:9,63`). Añadir `--no-build` a la vuelta atrás queda como
   mejora aparte».
6. PHPStan nivel 8 y las suites completas (Pest/Playwright/E2E) van al CI de GitHub sobre el commit publicado
   (`ci-github.sh`); no se corren en local. Los dos workflows no se pueden ejecutar de verdad sin Docker/GitHub: la
   prueba real de `--pull missing` y de `gh api users/<dueño>` queda a cargo del CI y de la primera ejecución a mano.
7. `.superpowers/minimax/fa-rollback-limpieza-r2/reporte.md` con las salidas tal cual (no versionar `.superpowers`).

## Fuera de alcance
- Añadir un `docker tag` de la imagen en pie antes de tocar nada (paginaweb ya lo tenía; aquí no). Con `--pull missing`
  y la imagen local del despliegue anterior basta; si la copia local se podó y el registro tampoco la tiene,
  Compose intenta construir la imagen en el servidor (`build:` de `docker-compose.yml:9,63`). Añadir `--no-build` a la
  vuelta atrás queda como mejora aparte (cambia el alcance y los tests existentes no lo cubren). No se hace.
- Cambiar `pull_policy: always` de `docker-compose.prod.yml:12,83` ni el `$COMPOSE pull` de :401.
- Cambiar `KEEP`, la lógica de conservación de la limpieza o los permisos `packages: write`.
- Portar `DespliegueSinDependenciaDelRegistroTest.php` de paginaweb entero (presupone `docker tag` + override).
- Un test que ejecute la rama de borrado real (`SIMULAR=false` con una versión vieja). La URL del `DELETE` se valida
  solo por su texto (quinto test de la Tarea 2): riesgo aceptado, porque la rama la cubre la revisión y la primera
  ejecución a mano corre en modo simulación.
- Editar `DespliegueVuelveAtrasTest.php` y los demás tests existentes (no hace falta: el flag va al final).
- Entradas de `CHANGELOG.md`, README, Dependabot, deshabilitar el workflow en GitHub (acción operativa de César), push/PR/merge.
- Cualquier otro archivo de `.github/workflows/`.
- Que `volver_atras()` revise el código de salida del `up` y deje de anunciar «El sitio volvió…» cuando no volvió.
  - Ya pasa hoy (`set +e`, `desplegar.yml:353`, aviso en `:375`).
  - Va como mejora aparte y `reporte.md` lo cita.
- Cambiar `err.txt` por `mktemp`. El script ya usa `err.txt` en `:74`; el paso nuevo sigue el mismo patrón.

## Crítica del plan
- Riesgo principal: `--pull missing` requiere un Compose v2 con `up --pull`. Con uno más viejo, `up` termina con
  «unknown flag».
  - No se agrega un respaldo `|| up …`: se activaría con cualquier fallo del `up` y sumaría otros 240 s. El job
    tiene `timeout-minutes: 15` (`desplegar.yml:210`) y podría morir en medio de la vuelta atrás.
  - Prerrequisito antes del merge a `main`: César confirma en el servidor de la app que `docker compose up --help`
    muestra `--pull`. `reporte.md` lo dice.
- La vuelta atrás sigue dependiendo de que la imagen anterior esté en el disco del servidor si el registro ya no la
  tiene; es lo que se acepta y lo dice el comentario.
- Zona sensible (`.github/workflows`). Quién construye y quién revisa lo decide el arquitecto, según la orden vigente
  del coordinador. Este plan no instruye al constructor sobre eso.
- Los tests de aceptación se probaron en una copia del repo, no en este worktree: el paso `--rojo` de cada tarea
  confirma que fallan antes del cambio.
- Si `composer install` o el hook pre-commit de este repo fallan por razones ajenas al cambio: `bloqueo.md` y detenerse.

- Primer sellado objetado por Opus. Se corrigieron sus 8 puntos:
  - `SIMULAR` simula por omisión ante cualquier evento, con test.
  - Descripción del 404, que deja el job en verde.
  - Test de los comentarios.
  - Base fija por SHA y diff con tres puntos.
  - Rojo sin `--filter`.
  - Alternativa a composer.
  - Antecedente `bugfix/ghcr-organizacion` documentado.
  - Citas de línea corregidas.
- Cuarta ronda de Opus:
  - Se quitó el respaldo `||` (riesgo de timeout).
  - Prerrequisito del cambio de dueño.
  - Aviso falso de «volvió» y `err.txt` quedan fuera de alcance, con su motivo.
  - Revisión de README: `grep -rni "limpieza\|semana" README*.md docs/`. Solo `README.md:119` nombra
    `limpieza-ghcr.yml`, sin decir que sea semanal ni automática. No hay documentación que actualizar.
  - `HOME` para semgrep y qué hacer con la salida 2.
  - Lo pendiente queda como prerrequisito de César o como mejora aparte.
- Sexta ronda de Opus: el `use` de `ExpresionDeActions` se agrega en la Tarea 3, porque Pint (`no_unused_imports`,
  en el hook pre-commit) lo borraría en la Tarea 2. Se suman los controles posteriores al commit.
- Quinta ronda de Opus:
  - `SIMULAR` usa `format('{0}', inputs.simular) == 'false'`, porque en Actions `null == false` es verdadero y un
    input ausente borraría.
  - El arquitecto lo comprobó con `tests/Support/ExpresionDeActions.php`. Con la expresión anterior, el input ausente
    daba `false` (borra); con la nueva da `true` (simula).
  - El test lo prueba con el evaluador y `reporte.md` lo dice.
- Tercera ronda de Opus:
  - Prerrequisito de Compose (el respaldo `||` se quitó en la cuarta ronda).
  - Alcance exacto con `diff`.
  - `SIMULAR` con igualdad exacta.
  - Paso 4b de no regresión.
  - Numeración.
  - `err.txt` en el error.
  - Dueño anterior de los paquetes.
- Segunda ronda de Opus:
  - Cabecera reemplazada completa, con test de no duplicado.
  - Lectura de `on` como en `DespliegueEsperaAlCiTest`.
  - `reporte.md` dice que `--pull missing` no se probó con un daemon real.
  - `COLUMNS=200` en el grep.
  - El test de la rama de borrado queda fuera de alcance, con su motivo.

- Ronda r2: sin `.env` (lo niega el harness); exclusión medida de los 2 casos que lo leen; notas menores del sellado
  anterior aplicadas (cita `:59-63`, sin la nota de `steps[0]`, control tras el commit de la Tarea 1, funciones globales).
- Ronda r2, segundo sellado (opus): premisa del diagnóstico corregida (`build:` en docker-compose.yml), riesgo de
  build en el servidor documentado, instrucción única del archivo residual, control `git show` en la Tarea 3 y
  conteo exacto medido (88/99) con `contar.sh`.
- Ronda r2, tercer sellado (opus): `pint --test` registrado antes de cada commit, `PATH` con el php 8.5 en los
  commits (el hook corre Pint con `|| true`), frase del control post-commit corregida, argumento de `contar.sh` entre comillas.
- Ronda r2, cuarto sellado (opus): cambios de la Tarea 3 ubicados por texto y en orden, `PLAN_LISTO` al final,
  control real de nombres globales duplicados, `::error::` sin saltos de línea de la API.

PLAN_LISTO
