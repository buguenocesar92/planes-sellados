# rrhh-ci-sin-xeon-r2 — el CI corre siempre en runners de GitHub

Base: `origin/develop` 439bbbcf (rama `ci/sin-xeon`).

## Por qué r2

El plan r1 (`rrhh-ci-sin-xeon`) tenía un error del arquitecto en la verificación final: corría `tests/Unit` completo, y
`tests/Unit/ActividadActivitylog5Test.php` arranca el modelo `User`, que usa `spatie/laravel-passkeys`, ausente del
`vendor/` local (sale con error fatal, no por el cambio). El constructor (MiniMax) ya hizo la tarea 1 en el commit
`349a5d7` con rojo y verde registrados en r1. En r2 la tarea 1 está **hecha**: no se reconstruye; solo se registran sus
verificaciones y la final corregida (los mismos cinco archivos Unit de la tarea 1, que no arrancan la aplicación).

## Diagnóstico

El CI/CD del Xeon está apagado desde el 2-dic-2026, y César decidió el 4-dic que el Xeon deja de usarse. Aun así, los
workflows siguen eligiendo un runner del Xeon (`["self-hosted","xeon-ci"]`) en dos casos: si `vars.RUNNER_CI == 'xeon'`,
o si el actor es `dependabot[bot]`. Hoy `RUNNER_CI=github`, así que los PR de personas corren en GitHub, pero **todo PR de
dependabot queda en cola en un runner apagado y termina cancelado** (#136 nunca tuvo CI).

Sitios (todos en `.github/workflows/`):

- `ci.yml:31-36`: comentario que describe la elección por `RUNNER_CI` y la regla de Dependabot hacia el Xeon.
- `ci.yml:40` (`tests`), `:135` (`seguridad`), `:165` (`e2e`), `:338` (`imagen`): `runs-on` con la expresión
  `(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (...) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest'`.
- `cd.yml:51-56`: comentario equivalente; `cd.yml:71` (`vigencia`) y `:129` (`construir`):
  `vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest'`.
- `cd.yml:285` (`desplegar`): `runs-on: [self-hosted, municipal]`. **Es el runner de despliegue que vive en el VPS: NO se toca.**
- `limpieza-ghcr.yml:49` (`limpiar`): la misma expresión de `cd.yml:71`.
- `secretos.yml:9-13`: input `runner` del `workflow_dispatch` («xeon o github (vacio = segun la variable RUNNER_CI)»);
  `secretos.yml:39` (`secretos`): `runs-on` que usa ese input, `RUNNER_CI` y la regla de dependabot.

Ningún test actual exige `RUNNER_CI` ni el Xeon: `tests/Unit/ImagenDeProduccionTest.php:166-168` exige que el job `imagen`
use el mismo `runs-on` que `tests` (seguirá cumpliéndose con `ubuntu-latest` en ambos); su mensaje cita `vars.RUNNER_CI`
pero es solo texto y no se toca.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**: es quitar una rama de configuración en YAML y agregar un test de contrato. No hay modelo de dominio.

## Tarea 1 — quitar el Xeon de los workflows

### Test — `tests/Unit/CiSinXeonTest.php` (archivo nuevo, contenido exacto)

```php
<?php

use Symfony\Component\Yaml\Yaml;

/*
 * El CI corre siempre en runners hospedados por GitHub (decisión de César, 4-dic-2026). Ningún
 * workflow puede volver a elegir un runner propio de pruebas —ni por una variable de repositorio ni
 * por el actor (dependabot)—: un PR mandado a un runner apagado se queda en cola y termina
 * cancelado. El único runner propio permitido es el de despliegue del VPS municipal (`desplegar`
 * en cd.yml, etiquetas self-hosted + municipal).
 */

function ciSinXeonWorkflows(): array
{
    $archivos = glob(dirname(__DIR__, 2).'/.github/workflows/*.{yml,yaml}', GLOB_BRACE) ?: [];
    sort($archivos);

    return $archivos;
}

it('ningún workflow menciona RUNNER_CI ni el Xeon', function () {
    $archivos = ciSinXeonWorkflows();
    expect($archivos)->not->toBeEmpty();

    $hallazgos = [];
    foreach ($archivos as $archivo) {
        foreach (preg_split('/\R/', (string) file_get_contents($archivo)) ?: [] as $n => $linea) {
            if (preg_match('/RUNNER_CI|xeon/i', $linea) === 1) {
                $hallazgos[] = basename($archivo).':'.($n + 1).': '.trim($linea);
            }
        }
    }

    expect($hallazgos)->toBe([]);
});

it('todo job corre en ubuntu-latest salvo el despliegue en el runner municipal', function () {
    $propios = [];
    $otros = [];

    foreach (ciSinXeonWorkflows() as $archivo) {
        $workflow = Yaml::parseFile($archivo);
        foreach ($workflow['jobs'] ?? [] as $nombre => $job) {
            $clave = basename($archivo).':'.$nombre;
            $runsOn = $job['runs-on'] ?? null;
            if ($runsOn === 'ubuntu-latest') {
                continue;
            }
            if ($runsOn === ['self-hosted', 'municipal']) {
                $propios[] = $clave;

                continue;
            }
            $otros[] = $clave.' => '.json_encode($runsOn);
        }
    }

    expect($otros)->toBe([]);
    expect($propios)->toBe(['cd.yml:desplegar']);
});
```

El arquitecto comprobó la lógica sobre la base con un script equivalente: 18 líneas con `RUNNER_CI|xeon`, 8 jobs fuera de
`ubuntu-latest` (`cd.yml:vigencia`, `cd.yml:construir`, `ci.yml:tests`, `ci.yml:seguridad`, `ci.yml:e2e`, `ci.yml:imagen`,
`limpieza-ghcr.yml:limpiar`, `secretos.yml:secretos`) y `cd.yml:desplegar` como único propio. Sobre la base, los dos casos
fallan.

### Cambio

1. En `ci.yml`, `cd.yml` y `limpieza-ghcr.yml`: cada línea `runs-on: ${{ ... xeon ... }}` pasa a `runs-on: ubuntu-latest`
   (misma sangría). Son 7 líneas: `ci.yml:40,135,165,338`, `cd.yml:71,129`, `limpieza-ghcr.yml:49`.
2. `secretos.yml:39`: `runs-on: ubuntu-latest`. Y en `secretos.yml:9-13`, el bloque `inputs:` con el input `runner`
   desaparece: queda solo `  workflow_dispatch:` (sin inputs). Ningún paso de `secretos.yml` usa `inputs.runner` fuera de
   `runs-on` (comprobado).
3. Comentarios: en `ci.yml:31-36` y `cd.yml:51-56`, el bloque que empieza con `# Runner de los jobs de prueba` y termina
   en `# docs/CI-RUNNERS-XEON.md.` se reemplaza por UNA línea:
   `# Los jobs de prueba y de construcción corren en runners hospedados por GitHub (ubuntu-latest).`
4. Nada más cambia. `cd.yml:285` (`desplegar`, `[self-hosted, municipal]`) queda idéntico.

### Cierre de la tarea 1 (en este orden)

0. Punto de partida (una sola vez):
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-ci-sin-xeon-r2 1 'test "$(git rev-parse HEAD)" = 439bbbcfd05462dedbd99aea0301f61bd50e4dd6 || test "$(git rev-parse HEAD^)" = 439bbbcfd05462dedbd99aea0301f61bd50e4dd6'`
   a. Con el test escrito y antes de tocar los workflows, rojo:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-ci-sin-xeon-r2 1 --rojo './vendor/bin/pest tests/Unit/CiSinXeonTest.php'`
1. Aplicar el cambio.
2. Verificación de la tarea 1:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-ci-sin-xeon-r2 1 'set -e; ./vendor/bin/pest tests/Unit/CiSinXeonTest.php tests/Unit/ImagenDeProduccionTest.php tests/Unit/CdEsperaAlCiYVuelveAtrasTest.php tests/Unit/CiSinTokenEnDiscoTest.php tests/Unit/WorkflowRunRamaRealTest.php --fail-on-skipped --fail-on-incomplete; ./vendor/bin/pint --test tests/Unit/CiSinXeonTest.php; ! git grep -niE "RUNNER_CI|xeon" -- .github; test "$(git diff 439bbbcf -- .github/workflows/cd.yml | grep -c "^[-+].*municipal")" = 0; for f in ci.yml cd.yml limpieza-ghcr.yml secretos.yml; do timeout 90 "$HOME/.local/bin/actionlint" -shellcheck= -pyflakes= -ignore "label \"municipal\" is unknown" .github/workflows/$f; done'`
3. Commit: `git -c core.fsmonitor=false add -- tests/Unit/CiSinXeonTest.php` y
   `git -c core.fsmonitor=false commit --only -- .github/workflows/ci.yml .github/workflows/cd.yml .github/workflows/limpieza-ghcr.yml .github/workflows/secretos.yml tests/Unit/CiSinXeonTest.php`
   (mensaje en español con el porqué —dependabot quedaba en cola en un runner apagado—, sin atribución a IA).

Si `git commit` falla por el sandbox (índice de solo lectura), no se insiste: se deja el árbol listo, se escribe
`listo-tarea-1.txt` con las rutas y el arquitecto hace el commit con el comando exacto de arriba.

## Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-ci-sin-xeon-r2 final 'set -e; ./vendor/bin/pest tests/Unit/CiSinXeonTest.php tests/Unit/ImagenDeProduccionTest.php tests/Unit/CdEsperaAlCiYVuelveAtrasTest.php tests/Unit/CiSinTokenEnDiscoTest.php tests/Unit/WorkflowRunRamaRealTest.php --fail-on-skipped --fail-on-incomplete; ! git grep -niE "RUNNER_CI|xeon" -- .github'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-ci-sin-xeon-r2 final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh rrhh-ci-sin-xeon-r2 final 'universal-pattern-detector --with-semgrep .'
```

En los escáneres, salida 1 = hallazgo alto: si está en un archivo de esta tarea se corrige; si es ajeno, `bloqueo.md`.

## Entorno local

- `vendor/` copiado de otro worktree de rrhh (sin `spatie/laravel-passkeys`) y `php` 8.4: solo `tests/Unit/` arranca en
  local; los Feature corren en el CI del PR. Sobre la base, `tests/Unit/ImagenDeProduccionTest.php` pasa (4 tests).
- `actionlint` en `$HOME/.local/bin/actionlint`, siempre con `timeout` y sin shellcheck (se cuelga en este host).

## Reintentos

El paso 0a se ejecuta una sola vez. Si ya hay un bloque `--rojo` de la tarea 1 en `verificacion.txt`, es un reintento: no
se repite, se corrige lo que observó la revisión y se sigue con la verificación y un commit nuevo (no `--amend`).

## Reglas

- Sin Docker, sin `composer install`/`npm`, sin `carga-segura` anidado ni `CARGA_MAX_*`.
- No tocar `.githooks`, `vendor/`, `.github/dependabot.yml`, otros tests ni el job `desplegar`. No editar `verificacion.txt`.
- No relajar aserciones de tests existentes. Commits locales, en español, sin atribución a IA. Sin push.

## Fuera de alcance

- Documentos que citan `RUNNER_CI` o el Xeon fuera de `.github/` (docs/, `.ai/`): otro carril.
- El valor de la variable `RUNNER_CI` del repo y de la organización: no se borra acá (deja de leerse).
- Relanzar los PR de dependabot cancelados: lo hace el arquitecto después del merge.
- PR y merge a develop: a cargo del arquitecto. Sin release a main ni despliegue.

## Por qué se sella con ARQ_CRITICA_PLAN=0

Cambio mecánico pedido explícitamente por César vía Brain (quitar el Xeon del CI en ~25 repos), con un test de contrato
cuyo comportamiento en rojo el arquitecto comprobó sobre la base. Se evita gastar Opus (último recurso) en criticar una
sustitución de siete líneas `runs-on`.

PLAN_LISTO
