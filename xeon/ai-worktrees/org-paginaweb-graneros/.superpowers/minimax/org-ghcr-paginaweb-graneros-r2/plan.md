# org-ghcr-paginaweb-graneros-r2 — el job que instala en el VPS declara el environment `produccion`

Repo: `Graneros-Municipalidad/paginaweb-graneros`. Worktree: `/home/cesar/ai-worktrees/org-paginaweb-graneros`.
Rama: `bugfix/ghcr-organizacion`. HEAD al sellar: `97895d5`.

## Datos de cliente: no

## Diagnóstico

Medido hoy (2026-12-10):

1. **Qué quedó de r1 (slug `org-ghcr-paginaweb-graneros`).** La PR #198 se cerró sin merge el 2026-12-04 con el
   comentario «Superado: el nombre de la imagen en minúsculas ya está en develop por #201, y la limpieza de GHCR con
   /orgs la trae el carril web-rollback-limpieza». De las 3 tareas de r1, la Tarea 1 (minúsculas) y la limpieza `/orgs`
   están en develop; la Tarea 3 (Dependabot fuera del Xeon) la cubre la rama `ci/sin-xeon` (worktree
   `paginaweb-graneros-ci-sin-xeon`, slug `pweb-ci-sin-xeon`, revisión APROBADO, sin publicar): NO se repite acá para no
   chocar con ella. Lo único que falta es la **Tarea 2 de r1**: «todo job que instala en el servidor declara
   `environment: produccion`» (exigencia de César).
2. **Integración ya hecha por el arquitecto.** `97895d5` = merge de `88d7eb0` (origin/develop, #209) con el árbol de
   develop tal cual (`git rev-parse 97895d5^{tree}` = `git rev-parse 88d7eb0^{tree}`, comprobado: `TREE_EQ_DEVELOP`).
   Lo viejo de r1 (runs-on, minúsculas propias, `ImagenOrganizacionTest.php`) quedó descartado: develop lo cubre con
   `tests/Unit/ImagenEnMinusculasTest.php` y `tests/Unit/LimpiezaGhcrTest.php`. Para que el hook `pre-commit` (PHPStan
   sobre lo staged) corriera sin Docker, el arquitecto copió `vendor/` de `paginaweb-graneros-shared-min`, que tiene el
   mismo `composer.lock` que develop (`6696d3d7…`); `vendor/` está en `.gitignore`.
3. **El job que instala.** `git grep -n environment: -- .github` → nada: ningún job declara environment. Único job con
   runner propio o `RUTA_DESPLIEGUE` (medido con Python sobre todos los workflows): `desplegar.yml:desplegar`
   (`desplegar.yml:244` `desplegar:`, `:245` `name: Instalar en el VPS municipal`, `:246` `needs: construir`,
   `:247` `runs-on: [self-hosted, municipal]`, `:248` `timeout-minutes: 15`; `working-directory: ${{ vars.RUTA_DESPLIEGUE }}`
   en `:276` y `:298`). Los jobs `vigencia` (`:51`) y `construir` (`:85`) eligen runner por expresión (Xeon o GitHub):
   no instalan y no llevan environment.
4. **El environment existe.** `gh api repos/Graneros-Municipalidad/paginaweb-graneros/environments` → `["produccion"]`;
   reglas: solo `branch_policy` (ramas `develop` y `main`), **sin `required_reviewers`**. El job corre por `workflow_run`
   filtrado a `branches: [main]` (`desplegar.yml:26`) y corre con el ref de la rama por defecto, que es **`main`**
   (`gh api repos/Graneros-Municipalidad/paginaweb-graneros --jq .default_branch` → `main`), o por `workflow_dispatch`.
   `main` está en la política de ramas (`["develop","main"]`): el despliegue no se bloquea.
   Variables y secretos propios del environment (solo nombres): `[]` y `[]`. Nada sombrea `RUTA_DESPLIEGUE` ni las demás
   `vars` que lee el job.
5. Los tests de workflows en `tests/Unit` no levantan Laravel (`tests/Pest.php:16-18` extiende `TestCase` solo en
   `Feature`): arman la ruta con `dirname(__DIR__, 2)` (`ImagenEnMinusculasTest.php:12`, `LimpiezaGhcrTest.php:19`), no
   con `base_path()`. El test nuevo sigue ese estilo.
   **Tests que parsean workflows** (`git grep -ln "workflows/" -- tests`): `NingunJobFijoEnGithubTest` (prohíbe
   `runs-on: ubuntu-latest` a secas: no se toca ningún `runs-on`), `CiE2eBloqueaEnPushAMainTest`,
   `DespliegueSinDependenciaDelRegistroTest`, `DespliegueVuelveAtrasTest`, `PaquetePrivadoEnCiYDespliegueTest`,
   `ImagenEnMinusculasTest`, `LimpiezaGhcrTest`, `VueltaAtrasPullMissingTest`, entre otros. Ninguno compara todas las
   claves de un job (`grep -rnE "\['desplegar'\]" tests | grep -E "toBe\(|array_keys|toHaveKeys|toEqual"` → nada).
   Ninguno declara las funciones globales que usa el test nuevo (grep sin resultados).
6. **Concurrencia.** `desplegar.yml:32-34` fija `concurrency` con `cancel-in-progress: false`. Sin efecto hoy; cuando
   César active `required_reviewers`, una corrida esperando aprobación ocupa el grupo y GitHub deja solo una pendiente
   detrás. Se reporta, no se cambia.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: agregar una clave YAML a un job y un test de contrato no tiene modelo
  de dominio; un patrón solo sumaría indirección.

## Base de revisión

`sellar` fija como base `97895d5` (HEAD al sellar, árbol idéntico a develop `88d7eb0`). El diff propio de r2 es
`97895d5..HEAD` y abarca solo `.github/workflows/desplegar.yml` y `tests/Unit/DespliegueExigeEnvironmentProduccionTest.php`.
Los escáneres corren con `--base 97895d5`.

## Reglas para el constructor

- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Usar `git -C /home/cesar/ai-worktrees/org-paginaweb-graneros`
  o rutas absolutas (un hook bloquea `cd`); `verificar.sh` corre los comandos en la raíz del repo.
- TDD: PRIMERO el rojo con `bash $S/verificar.sh org-ghcr-paginaweb-graneros-r2 1 --rojo '<comando>'`, luego el cambio,
  luego el verde. El rojo se corre UNA sola vez; si ya está en `verificacion.txt`, es un reintento y no se repite.
- Un commit para la tarea, con el mensaje literal dado, `git commit --only -- <rutas>`. Sin `--no-verify`, sin `--amend`,
  sin `*_OMITIR`. El hook `pre-commit` usa `vendor/` (ya presente): no borrarlo ni reinstalarlo.
- Prohibido: Docker, `composer install`/`update`, `npm`, `carga-segura` anidado, subir `CARGA_MAX*`, push, PR, merge,
  `git reset --hard`, borrar ramas/worktrees, force-push, editar `verificacion.txt` a mano, tocar cualquier `runs-on`,
  otros workflows, otros tests, `.githooks/` o archivos fuera de los dos listados.
- Si un test existente contradice el plan o un comando es contradictorio: PARAR, `bloqueo.md` en
  `.superpowers/minimax/org-ghcr-paginaweb-graneros-r2/` y reportar. No relajar aserciones.

## Tarea 1 — el job `desplegar` declara `environment: produccion`

**Pasos**
0. Precondición: `command -v php && php -v | head -1`, `test -x vendor/bin/pest` y
   `test -z "$(git grep -nE 'function (jobsDeTodosLosWorkflowsParaEnvironment|jobInstalaEnElServidor|nombreDelEnvironment)\(' -- tests)"`. Si falla, `bloqueo.md` y parar.
1. Crear `tests/Unit/DespliegueExigeEnvironmentProduccionTest.php` con EXACTAMENTE este contenido:

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/*
 * El environment `produccion` es donde se configurará la aprobación de César de cada instalación
 * en producción, y GitHub solo aplica las reglas de un
 * environment a los jobs que lo declaran. Todo job que instala en el servidor municipal
 * (runner propio, o que usa RUTA_DESPLIEGUE) debe declararlo. Los jobs de CI, de construcción
 * y de limpieza no lo declaran: no instalan nada y no deben esperar una aprobación.
 */

/** @return array<string, array<string, mixed>> clave «archivo:job» => job */
function jobsDeTodosLosWorkflowsParaEnvironment(): array
{
    $archivos = glob(dirname(__DIR__, 2).'/.github/workflows/*.yml') ?: [];
    sort($archivos);
    $jobs = [];
    foreach ($archivos as $archivo) {
        foreach (Yaml::parseFile($archivo)['jobs'] ?? [] as $nombre => $job) {
            $jobs[basename($archivo).':'.$nombre] = (array) $job;
        }
    }

    return $jobs;
}

/** @param array<string, mixed> $job */
function jobInstalaEnElServidor(array $job): bool
{
    $runsOn = $job['runs-on'] ?? null;
    $etiquetas = is_array($runsOn) ? ($runsOn['labels'] ?? $runsOn) : [$runsOn];
    if (in_array('self-hosted', (array) $etiquetas, true) || in_array('municipal', (array) $etiquetas, true)) {
        return true;
    }

    if (is_string($runsOn) && str_contains($runsOn, 'municipal')) {
        return true;
    }

    return str_contains(json_encode($job, JSON_UNESCAPED_SLASHES) ?: '', 'RUTA_DESPLIEGUE');
}

/** @param array<string, mixed> $job */
function nombreDelEnvironment(array $job): ?string
{
    $environment = $job['environment'] ?? null;
    if (is_array($environment)) {
        $environment = $environment['name'] ?? null;
    }

    return is_string($environment) ? $environment : null;
}

it('los jobs que instalan en el servidor son exactamente los esperados', function (): void {
    $instalan = array_keys(array_filter(jobsDeTodosLosWorkflowsParaEnvironment(), 'jobInstalaEnElServidor'));
    sort($instalan);

    expect($instalan)->toBe(['desplegar.yml:desplegar']);
});

it('detecta un runner municipal elegido por expresión', function (): void {
    expect(jobInstalaEnElServidor(['runs-on' => "\${{ vars.X && fromJSON('[\"self-hosted\",\"municipal\"]') || 'ubuntu-latest' }}"]))->toBeTrue()
        ->and(jobInstalaEnElServidor(['runs-on' => "\${{ vars.RUNNER_CI == 'xeon' && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-latest' }}"]))->toBeFalse();
});

it('todo job que instala en el servidor declara environment: produccion', function (): void {
    $sinEnvironment = [];
    foreach (jobsDeTodosLosWorkflowsParaEnvironment() as $clave => $job) {
        if (jobInstalaEnElServidor($job) && nombreDelEnvironment($job) !== 'produccion') {
            $sinEnvironment[] = $clave;
        }
    }

    expect($sinEnvironment)->toBe([]);
});

it('ningún job de CI, construcción o limpieza declara un environment', function (): void {
    $conEnvironment = [];
    foreach (jobsDeTodosLosWorkflowsParaEnvironment() as $clave => $job) {
        if (! jobInstalaEnElServidor($job) && array_key_exists('environment', $job)) {
            $conEnvironment[] = $clave;
        }
    }

    expect($conEnvironment)->toBe([]);
});
```

2. Rojo (una vez), con el test ya escrito y el YAML sin tocar:
   `bash $S/verificar.sh org-ghcr-paginaweb-graneros-r2 1 --rojo 'vendor/bin/pest tests/Unit/DespliegueExigeEnvironmentProduccionTest.php'`
   Rojo válido: **1 fallo** («todo job que instala en el servidor declara environment: produccion», con
   `desplegar.yml:desplegar`) y **3 pasados**. Si falla otro caso o hay error fatal (p. ej. «Cannot redeclare»),
   `bloqueo.md` y parar.
3. En `.github/workflows/desplegar.yml`, job `desplegar`: entre la línea 247 (`    runs-on: [self-hosted, municipal]`) y
   la 248 (`    timeout-minutes: 15`) insertar exactamente estas dos líneas, cada una con **4 espacios** al inicio (la misma
   columna que `runs-on` en la línea 247; el bloque de abajo NO lleva sangría heredada de la lista):

```yaml
    # Cada instalación en producción pasa por el environment produccion (ahí se configurará la aprobación).
    environment: produccion
```

   Si ese par de líneas consecutivas no aparece exactamente una vez, `bloqueo.md`. No cambiar `name`, `needs`,
   `runs-on`, `permissions`, `steps` ni ningún otro job.
4. `vendor/bin/pint tests/Unit/DespliegueExigeEnvironmentProduccionTest.php` (formatea solo ese archivo; si cambia algo,
   queda así).

**Tests de aceptación**
- «los jobs que instalan en el servidor son exactamente los esperados»: todos los workflows; `toBe(['desplegar.yml:desplegar'])`. Regresión (verde hoy).
- «detecta un runner municipal elegido por expresión»: job fabricado con `fromJSON('["self-hosted","municipal"]')` → `true`; el del Xeon → `false`. Regresión (verde hoy).
- «todo job que instala en el servidor declara environment: produccion»: `toBe([])`. **Rojo hoy** (paso 2), verde tras el paso 3.
- «ningún job de CI, construcción o limpieza declara un environment»: `toBe([])`. Regresión.
- Regresión: todos los tests que parsean workflows (`git grep -ln "workflows/" -- tests`, 16 archivos, incluidos
  `DespliegueVuelveAtrasTest` y `VueltaAtrasPullMissingTest`) siguen verdes. Medido hoy sobre `97895d5`: 53 pasados.

**Verificación**
`bash $S/verificar.sh org-ghcr-paginaweb-graneros-r2 1 'set -e; vendor/bin/pest tests/Unit/DespliegueExigeEnvironmentProduccionTest.php tests/Feature/CiE2eBloqueaEnPushAMainTest.php tests/Feature/DespliegueSinDependenciaDelRegistroTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/NingunJobFijoEnGithubTest.php tests/Feature/PaquetePrivadoEnCiYDespliegueTest.php tests/Feature/ShieldNoReescribeLasPoliciesTest.php tests/Unit/CiSinTokenEnDiscoTest.php tests/Unit/ComposeProduccionTest.php tests/Unit/CredencialesDeDesarrolloTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/MigracionesNuncaSolasTest.php tests/Unit/PlatformDePhpEnComposerTest.php tests/Unit/RedisSobreviveAlReinicioTest.php tests/Unit/VueltaAtrasPullMissingTest.php; test "$(git diff -U0 97895d5 -- .github/workflows/desplegar.yml | grep -E "^\+[^+]" | grep -cvE "^\+    (# Cada instalación en producción pasa por el environment produccion|environment: produccion$)")" = 0; test "$(git diff -U0 97895d5 -- .github/workflows/desplegar.yml | grep -cE "^[-+][^-+]")" = 2; vendor/bin/pint --test tests/Unit/DespliegueExigeEnvironmentProduccionTest.php; bash /home/cesar/.local/share/arquitecto-carriles/lint-workflows.sh 97895d5; test -z "$(git diff --name-only HEAD -- . ":!.github/workflows/desplegar.yml" ":!tests/Unit/DespliegueExigeEnvironmentProduccionTest.php")"; test -z "$(git ls-files --others --exclude-standard -- . ":!.superpowers" ":!vendor" | grep -v "^tests/Unit/DespliegueExigeEnvironmentProduccionTest.php$")"'`

**Commit**
`git -C <wt> add -- tests/Unit/DespliegueExigeEnvironmentProduccionTest.php` y luego
`git -C <wt> commit --only -m "fix(despliegue): la instalación en el VPS declara el environment produccion

El job desplegar (runner municipal, RUTA_DESPLIEGUE) declara el environment produccion, donde se configurará la aprobación de César; GitHub solo aplica las reglas del environment a los jobs que lo declaran. Un test impide que un job que instala quede sin él o que un job de CI lo pida." -- .github/workflows/desplegar.yml tests/Unit/DespliegueExigeEnvironmentProduccionTest.php`

## Tarea final

1. Alcance: `bash $S/verificar.sh org-ghcr-paginaweb-graneros-r2 final 'set -e; test "$(git diff --name-only 97895d5 HEAD | sort | tr "\n" " ")" = ".github/workflows/desplegar.yml tests/Unit/DespliegueExigeEnvironmentProduccionTest.php "; test -z "$(git rev-list --merges 97895d5..HEAD)"; test -z "$(git status --porcelain --untracked-files=normal -- . ":!.superpowers" ":!vendor")"'`
2. Suite focal y lint: `bash $S/verificar.sh org-ghcr-paginaweb-graneros-r2 final 'set -e; vendor/bin/pest tests/Unit/DespliegueExigeEnvironmentProduccionTest.php tests/Feature/CiE2eBloqueaEnPushAMainTest.php tests/Feature/DespliegueSinDependenciaDelRegistroTest.php tests/Feature/DespliegueVuelveAtrasTest.php tests/Feature/NingunJobFijoEnGithubTest.php tests/Feature/PaquetePrivadoEnCiYDespliegueTest.php tests/Feature/ShieldNoReescribeLasPoliciesTest.php tests/Unit/CiSinTokenEnDiscoTest.php tests/Unit/ComposeProduccionTest.php tests/Unit/CredencialesDeDesarrolloTest.php tests/Unit/HealthcheckDeArranqueTest.php tests/Unit/ImagenEnMinusculasTest.php tests/Unit/LimpiezaGhcrTest.php tests/Unit/MigracionesNuncaSolasTest.php tests/Unit/PlatformDePhpEnComposerTest.php tests/Unit/RedisSobreviveAlReinicioTest.php tests/Unit/VueltaAtrasPullMissingTest.php; test -z "$(git diff --name-only 97895d5 HEAD -- tests/Unit/RedisProduccionE2eTest.php)"; bash /home/cesar/.local/share/arquitecto-carriles/lint-workflows.sh 97895d5'`
3. `bash $S/verificar.sh org-ghcr-paginaweb-graneros-r2 final 'red-team-fuzzer --base 97895d5 .'`
4. `bash $S/verificar.sh org-ghcr-paginaweb-graneros-r2 final 'universal-pattern-detector --with-semgrep --base 97895d5 .'`
   Salida 1 = hallazgo alto: si está en un archivo de este plan se corrige con commit nuevo y se repiten 1-4; si es
   ajeno, `bloqueo.md`. Salida 2 del detector = entorno (HOME): repetir con `HOME=/home/cesar`; si persiste, `bloqueo.md`.

PHPStan nivel 8 no aplica al diff (`tests/` y `.github/` fuera de sus `paths`); la suite completa y E2E corren en el CI
del PR. El constructor termina aquí (no hace push).

## Antes de `revisar` (arquitecto, flujo «Suites en GitHub»; fuera de la entrega del constructor)

0. Solo lectura: `gh api repos/Graneros-Municipalidad/paginaweb-graneros --jq .default_branch` y
   `gh api repos/Graneros-Municipalidad/paginaweb-graneros/environments/produccion/deployment-branch-policies --jq '[.branch_policies[].name]'`:
   la rama por defecto tiene que estar en la lista; si no, no se mergea y se reporta.
1. Push de la rama y PR a `develop`.
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh org-ghcr-paginaweb-graneros-r2 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/paginaweb-graneros'`
3. Si `ci/sin-xeon` (pweb-ci-sin-xeon) llegó a develop antes que esta rama: integrar develop y volver a correr
   `vendor/bin/pest tests/Unit/DespliegueExigeEnvironmentProduccionTest.php` antes del merge.
4. Releer variables/secretos del environment (solo nombres) inmediatamente antes del merge; si aparece alguno que el job
   lee de `vars`, no se mergea. El reporte dice textualmente: sin `required_reviewers`, el despliegue sigue sin aprobación.

## Fuera de alcance

- Sacar Dependabot / el Xeon de los `runs-on`: lo hace la rama `ci/sin-xeon` (slug `pweb-ci-sin-xeon`, APROBADO, sin publicar).
- Configurar `required_reviewers` en el environment (ajuste de GitHub que hace César). Riesgo: en repos privados depende
  del plan de GitHub de la organización.
- `run-name` con el SHA real: con `workflow_run`, el deployment del environment queda sobre `github.sha` (punta de la rama
  por defecto), no sobre el commit que se instala. Se reporta como riesgo.
- Minúsculas y limpieza de GHCR: ya en develop.
- Release a `main` y despliegue.

PLAN_LISTO
