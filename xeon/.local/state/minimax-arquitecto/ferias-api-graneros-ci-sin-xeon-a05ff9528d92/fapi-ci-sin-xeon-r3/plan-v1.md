# fapi-ci-sin-xeon-r3 — CI siempre en GitHub, rama al día con develop y el despliegue al VPS exige el environment `produccion`

Repo: `Graneros-Municipalidad/ferias-api-graneros`. Worktree: `/home/cesar/ai-worktrees/ferias-api-graneros-ci-sin-xeon`.
Rama: `ci/sin-xeon`. HEAD de partida: `dacc30b` = merge limpio de `323bcfc` (develop, #145) sobre `41f8bdc` (commit de r1/r2), hecho por el
arquitecto el 2026-12-10 (sin conflictos; `rev-parse dacc30b^{tree}` = `merge-tree --write-tree 323bcfc 41f8bdc`; comprobador → `SIN_XEON_OK`).
Base remota: `origin/develop` = `323bcfc` (Merge #145, 2026-12-06).

## Datos de cliente: no

## Diagnóstico

Medido hoy (2026-12-10):

1. **Lo que quedó de r2.** `.superpowers/minimax/fapi-ci-sin-xeon-r2/revision-1.md` pidió CAMBIOS por una sola objeción:
   «Falta la verificación inicial `--rojo` ejecutada antes de modificar». El diff de r2 respetaba el alcance y los
   criterios funcionales. Esa evidencia ya no se puede generar sobre r2 (el cambio está commiteado en `41f8bdc`), así que
   r3 rehace la evidencia desde cero con un rojo real en su única tarea de código (medible ANTES de tocar nada). El cambio
   de `41f8bdc` se re-verifica como regresión en la Tarea final.
2. **La rama está 16 commits detrás de develop.** `git log --oneline 1d94bd8..origin/develop | wc -l` → `16`.
   `git merge-tree --write-tree origin/develop HEAD` → árbol `ac6f403…` **sin conflictos**, y
   `git grep -niE "RUNNER_CI|xeon" <ese árbol> -- .github` no devuelve nada: la integración es limpia y conserva el
   resultado de r2. **Resuelto antes de sellar**: el arquitecto hizo ese merge (`dacc30b`).
3. **Xeon en develop.** `git grep -niE "RUNNER_CI|xeon|runs-on" origin/develop -- .github` sigue listando
   `ci.yml:37-42,46,178,283,366,397`, `desplegar.yml:46-52,65`, `limpieza-ghcr.yml:52`, `secretos.yml:34` con la
   expresión `vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]'`. Los PR de Dependabot quedan en cola en un
   runner apagado. Esta rama ya lo arregla (`41f8bdc`); falta publicarlo.
4. **Absorbe lo pendiente de la rama `bugfix/ghcr-organizacion`** (worktree `org-ferias-api-graneros`, slug
   `org-ghcr-ferias-api-graneros`). De esa rama, las minúsculas de la imagen y la limpieza de GHCR por `/$PREFIJO`
   **ya están en develop** (PR #137 y posteriores: `desplegar.yml:217-220` «Nombre de la imagen en minúsculas»,
   `limpieza-ghcr.yml` con `$PREFIJO`) y NO se tocan. Lo que **no** está en develop es su Tarea 2: «Todo job que instala en
   el servidor declara `environment: produccion`» (exigencia de César: aprobar cada despliegue a producción).
   `git show origin/develop:.github/workflows/desplegar.yml | grep -n environment` → solo `:427` (texto dentro de un
   `run:`), ningún `environment:` de job. El job que instala es `desplegar.yml:189` (`desplegar:`), con
   `runs-on: [self-hosted, despliegue]` en `:209`, `if:` con `vars.RUTA_DESPLIEGUE` en `:205-208` y
   `working-directory: ${{ vars.RUTA_DESPLIEGUE }}` en `:240,:267`. Es el único job con runner propio (lo confirma el
   comprobador de r2: `propios=desplegar.yml:desplegar`).
5. **El environment existe.** `gh api repos/Graneros-Municipalidad/ferias-api-graneros/environments/produccion` →
   existe, `deployment_branch_policy.custom_branch_policies=true` con ramas `develop` y `main`. No hay regla
   `required_reviewers` hoy (ver «Fuera de alcance»). Como el job se dispara por `workflow_run` (cuyo `github.ref` es la
   rama por defecto, `develop`) o por `workflow_dispatch` en `main`, las dos ramas pasan la política: declarar el
   environment no bloquea el despliegue.
   Variables y secretos propios del environment (solo nombres, 2026-12-10):
   `gh api …/environments/produccion/variables --jq '[.variables[].name]'` → `[]` y
   `gh api …/environments/produccion/secrets --jq '[.secrets[].name]'` → `[]`. Ninguno sombrea `RUTA_DESPLIEGUE`,
   `RUTA_SECRETOS`, `URL_SALUD` ni `APLICAR_MIGRACIONES`, que el job lee de `vars`: declarar el environment no cambia
   ningún valor que vean los pasos. El arquitecto lo vuelve a medir justo antes del merge (ver «Antes de `revisar`», pasos 4 y 6).
   Concurrencia: `desplegar.yml` fija `concurrency` de despliegue con `cancel-in-progress: false`. Hoy no cambia nada;
   el día que César active `required_reviewers`, una corrida esperando aprobación ocupa el grupo y GitHub deja una sola
   corrida pendiente detrás (cancela las intermedias). Se informa a César en el reporte; no se cambia en este plan.
6. **Tests existentes que parsean `desplegar.yml`** (`git grep -ln desplegar.yml origin/develop -- tests`):
   `DespliegueEsperaAlCiTest` (`:33-38` exige `permissions` exactas `['contents'=>'read','packages'=>'read']` del job
   `desplegar`; `:141` orden de pasos), `WorkflowDeDespliegueTest` (`:85` lee `jobs.desplegar.if`; `:96,:127,:152` pasos
   por nombre), `HigieneDeWorkflowsTest` (`:39` `permissions` raíz; `:64` escrituras solo `packages`),
   `ImagenEnMinusculasTest`, `DespliegueVuelveAtrasTest`, `HigieneDeDespliegueTest`, `ComposerEnElBuildTest`,
   `TokenDeComposerSinDiscoTest`, `VueltaAtrasPullMissingTest`, `WorkflowRunRamaRealTest`. Ninguno compara las claves
   del job completo: agregar la clave `environment` no rompe ninguno. NO se cambian `if`, `permissions`, `steps` ni su
   orden.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: integrar una rama y agregar una clave YAML a un job no tiene modelo
  de dominio; un patrón solo sumaría indirección.

## Reglas para el constructor

- `export S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`. Todo comando se corre con la raíz del worktree
  como directorio (usa `git -C /home/cesar/ai-worktrees/ferias-api-graneros-ci-sin-xeon` o rutas absolutas; un hook
  bloquea `cd`).
- TDD: en cada tarea, PRIMERO el rojo con `bash $S/verificar.sh fapi-ci-sin-xeon-r3 <N> --rojo '<comando>'` (debe fallar
  antes del cambio), luego el cambio, luego el verde con `bash $S/verificar.sh fapi-ci-sin-xeon-r3 <N> '<comando>'`.
  El rojo de cada tarea se corre UNA sola vez; si ya existe en `verificacion.txt`, es un reintento: no se repite.
- Commit por tarea con el mensaje literal dado, en español, sin atribución a IA, con `git commit --only -- <rutas>`. Sin `--no-verify`, sin `--amend`, sin variables `*_OMITIR`.
- Prohibido: Docker, `composer install`, `npm`, `carga-segura` anidado, subir `CARGA_MAX*`, push, PR, merge a develop,
  `git reset --hard`, borrar ramas o worktrees, force-push, editar `verificacion.txt` a mano, tocar
  `.github/copilot-instructions.md`, `.githooks/`, `vendor/`, otros tests o cualquier archivo fuera de los listados.
- No hay `vendor/` en este worktree: Pest corre en el CI del PR. En local, rojo y verde los dan los comandos de abajo.
- Si un test existente contradice el plan, o un comando del plan es contradictorio, PARAR, escribir `bloqueo.md` en
  `.superpowers/minimax/fapi-ci-sin-xeon-r3/` con el detalle y reportar. No relajar aserciones.

## Base de revisión

Los escáneres (`red-team-fuzzer`, `universal-pattern-detector`) corren con `--base 323bcfc` a propósito: cubren todo lo
que la rama agrega sobre develop (r1/r2 + r3), más amplio que `dacc30b..HEAD`.

`sellar` fija como base el HEAD al sellar = `dacc30b` (el merge ya hecho). El diff propio de r3 es `dacc30b..HEAD` y abarca
solo `.github/workflows/desplegar.yml` y `tests/Unit/DespliegueExigeEnvironmentProduccionTest.php`. El trabajo de r1/r2
(`41f8bdc`, quitar el Xeon) ya pasó la revisión funcional en r2 (`revision-1.md`: «el diff respeta el alcance y los
workflows/test implementan los criterios funcionales»); r3 lo re-verifica como regresión con el comprobador.

## Tarea 1 — el job que instala en el VPS declara `environment: produccion`

**Pasos**
0. Precondición: `command -v php && php -v | head -1` (hoy: PHP 8.4.28 cli) y `python3 -c "import yaml"` (sale 0 en el
   host, medido el 10-dic). Si alguno falla o se cuelga, `bloqueo.md` y parar antes de gastar el rojo;
   no reemplazar `php -l` por otra cosa.
1. Rojo (una vez), antes de tocar nada:
   `bash $S/verificar.sh fapi-ci-sin-xeon-r3 1 --rojo 'python3 -c "import yaml,sys; j=yaml.safe_load(open(\".github/workflows/desplegar.yml\"))[\"jobs\"][\"desplegar\"]; ok=j.get(\"environment\")==\"produccion\"; print(\"CON_ENVIRONMENT\" if ok else \"SIN_ENVIRONMENT\"); sys.exit(0 if ok else 3)"'`
   El rojo válido es **salida 3 con `SIN_ENVIRONMENT`** en el bloque. Cualquier otra salida (1 por excepción de Python,
   etc.) es un rojo inválido: `bloqueo.md` y parar.
2. Crear `tests/Unit/DespliegueExigeEnvironmentProduccionTest.php` con EXACTAMENTE este contenido (la verificación
   lo compara byte a byte con este bloque; no se le pasa Pint en local: si Pint del CI pide cambios, es una ronda
   nueva del arquitecto, no un ajuste del constructor):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Yaml\Yaml;

/*
 * César aprueba cada instalación en producción: el environment `produccion` del repositorio
 * es donde vive (o vivirá) la regla de aprobación, y GitHub solo aplica las reglas de un
 * environment a los jobs que lo declaran. Todo job que instala en
 * el servidor municipal (runner propio, o que usa RUTA_DESPLIEGUE) debe declararlo. Los jobs de
 * CI, de construcción y de limpieza no lo declaran: no instalan nada y no deben esperar una
 * aprobación.
 */

/** @return array<string, array<string, mixed>> clave «archivo:job» => job */
function jobsDeTodosLosWorkflowsParaEnvironment(): array
{
    $archivos = glob(dirname(__DIR__, 2).'/.github/workflows/*.{yml,yaml}', GLOB_BRACE) ?: [];
    sort($archivos);
    $jobs = [];
    foreach ($archivos as $archivo) {
        $flujo = Yaml::parseFile($archivo);
        foreach ($flujo['jobs'] ?? [] as $nombre => $job) {
            $jobs[basename($archivo).':'.$nombre] = (array) $job;
        }
    }

    return $jobs;
}

function jobInstalaEnElServidor(array $job): bool
{
    // runs-on puede ser texto, lista o mapa {group, labels}: se normaliza a una lista de etiquetas.
    $runsOn = $job['runs-on'] ?? [];
    if (is_string($runsOn)) {
        $runsOn = [$runsOn];
    } elseif (is_array($runsOn) && ! array_is_list($runsOn)) {
        $runsOn = array_merge((array) ($runsOn['labels'] ?? []), isset($runsOn['group']) ? [(string) $runsOn['group']] : []);
    }
    $etiquetas = is_array($runsOn) ? $runsOn : [];
    if (in_array('self-hosted', $etiquetas, true) || in_array('despliegue', $etiquetas, true)) {
        return true;
    }

    return str_contains(json_encode($job, JSON_UNESCAPED_SLASHES) ?: '', 'RUTA_DESPLIEGUE');
}

function nombreDelEnvironment(array $job): ?string
{
    $environment = $job['environment'] ?? null;
    if (is_array($environment)) {
        $environment = $environment['name'] ?? null;
    }

    return is_string($environment) ? $environment : null;
}

it('instalan: solo desplegar', function (): void {
    $instalan = array_keys(array_filter(jobsDeTodosLosWorkflowsParaEnvironment(), 'jobInstalaEnElServidor'));
    sort($instalan);

    expect($instalan)->toBe(['desplegar.yml:desplegar']);
});

it('instalar exige produccion', function (): void {
    $sinEnvironment = [];
    foreach (jobsDeTodosLosWorkflowsParaEnvironment() as $clave => $job) {
        if (jobInstalaEnElServidor($job) && nombreDelEnvironment($job) !== 'produccion') {
            $sinEnvironment[] = $clave;
        }
    }

    expect($sinEnvironment)->toBe([]);
});

it('CI sin environment', function (): void {
    $conEnvironment = [];
    foreach (jobsDeTodosLosWorkflowsParaEnvironment() as $clave => $job) {
        if (! jobInstalaEnElServidor($job) && array_key_exists('environment', $job)) {
            $conEnvironment[] = $clave;
        }
    }

    expect($conEnvironment)->toBe([]);
});
```

3. En `.github/workflows/desplegar.yml`, job `desplegar` (en `dacc30b`: `runs-on: [self-hosted, despliegue]` en la línea 203 y `timeout-minutes: 15` en la 204; si ese par
   de líneas consecutivas no aparece exactamente una vez, `bloqueo.md`), insertar inmediatamente DESPUÉS de la línea `runs-on: [self-hosted, despliegue]` y ANTES de
   `timeout-minutes: 15`, con 4 espacios de sangría:
   ```yaml
       # Cada instalación en producción pasa por el environment produccion (ahí se configura la aprobación).
       environment: produccion
   ```
   No cambiar `if`, `permissions`, `steps`, su orden ni ningún otro job. No agregar `environment` a `construir` ni a
   jobs de otros workflows.

**Tests de aceptación**
- `DespliegueExigeEnvironmentProduccionTest` › «instalan: solo desplegar» (todo job que instala en el servidor):
  entrada = todos los workflows; aserción `toBe(['desplegar.yml:desplegar'])`. Regresión (ya verdadero hoy).
- › «instalar exige produccion» (todo job que instala declara environment: produccion): aserción `toBe([])`. **Rojo hoy: lo
  reproduce el comando Python del paso 1 (salida 3, `SIN_ENVIRONMENT`), que implementa la misma condición.** El rojo Pest
  no se ejecuta localmente porque no hay `vendor/`; el verde Pest lo da el CI (paso 3 de «Antes de `revisar`»).
- › «CI sin environment» (ningún job de CI, construcción o limpieza lo declara): aserción `toBe([])`. Regresión.
- Regresión: `DespliegueEsperaAlCiTest`, `WorkflowDeDespliegueTest`, `HigieneDeWorkflowsTest`, `ImagenEnMinusculasTest`
  y `CiSinXeonTest` siguen en verde. La única evidencia es el CI del PR (job «Pint + Pest», paso 2 de «Antes de
  `revisar`») y `evidencia-ci.sh` (paso 3), que rechaza cualquier `FAIL` de esas suites; en local no corren.

**Verificación**
`bash $S/verificar.sh fapi-ci-sin-xeon-r3 1 'set -e; php -l tests/Unit/DespliegueExigeEnvironmentProduccionTest.php; diff <(awk '"'"'/^```php$/{f=1;next} f&&/^```$/{exit} f'"'"' .superpowers/minimax/fapi-ci-sin-xeon-r3/plan.md) tests/Unit/DespliegueExigeEnvironmentProduccionTest.php; test "$(git diff --numstat dacc30b -- .github/workflows/desplegar.yml | cut -f1,2)" = "$(printf "2\t0")"; test "$(git diff -U0 dacc30b -- .github/workflows/desplegar.yml | grep "^+[^+]")" = "$(printf "+    # Cada instalación en producción pasa por el environment produccion (ahí se configura la aprobación).\n+    environment: produccion")"; test -z "$(git grep -nE "function (jobsDeTodosLosWorkflowsParaEnvironment|jobInstalaEnElServidor|nombreDelEnvironment)\(" -- tests ":!tests/Unit/DespliegueExigeEnvironmentProduccionTest.php")"; python3 -c "import yaml,glob,json,sys; inst=[]; bad=[]; extra=[]
def et(r):
    if isinstance(r,str): return [r]
    if isinstance(r,dict):
        l=r.get(\"labels\") or []; l=[l] if isinstance(l,str) else list(l); return l+([str(r[\"group\"])] if r.get(\"group\") else [])
    return list(r or [])
for a in sorted(glob.glob(\".github/workflows/*.y*ml\")):
    for n,j in (yaml.safe_load(open(a)).get(\"jobs\") or {}).items():
        k=a.split(\"/\")[-1]+\":\"+n; r=j.get(\"runs-on\"); e=j.get(\"environment\"); e=e.get(\"name\") if isinstance(e,dict) else e
        ins=(\"self-hosted\" in et(r)) or (\"despliegue\" in et(r)) or \"RUTA_DESPLIEGUE\" in json.dumps(j)
        if ins: inst.append(k); (e!=\"produccion\") and bad.append(k)
        elif \"environment\" in j: extra.append(k)
print(inst,bad,extra); sys.exit(0 if inst==[\"desplegar.yml:desplegar\"] and not bad and not extra else 1)"; python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar; bash /home/cesar/.local/share/arquitecto-carriles/lint-workflows.sh 323bcfc; test -z "$(git diff --name-only HEAD -- . ":!.github/workflows/desplegar.yml" ":!tests/Unit/DespliegueExigeEnvironmentProduccionTest.php")"; test -z "$(git ls-files --others --exclude-standard | grep -v "^tests/Unit/DespliegueExigeEnvironmentProduccionTest.php$")"'`

**Commit**
`git -C /home/cesar/ai-worktrees/ferias-api-graneros-ci-sin-xeon add -- tests/Unit/DespliegueExigeEnvironmentProduccionTest.php` y
`git -C /home/cesar/ai-worktrees/ferias-api-graneros-ci-sin-xeon commit --only -m "fix(despliegue): la instalación en el VPS declara el environment produccion

César aprueba cada despliegue a producción y GitHub solo aplica las reglas del environment a los jobs que lo declaran. El job desplegar (runner propio, RUTA_DESPLIEGUE) ahora lo declara, y un test impide que un job que instala quede sin él o que un job de CI lo pida." -- .github/workflows/desplegar.yml tests/Unit/DespliegueExigeEnvironmentProduccionTest.php`

## Tarea final

En este orden, cada uno registrado:
1. `bash $S/verificar.sh fapi-ci-sin-xeon-r3 final 'set -e; python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar; test -z "$(git grep -niE "RUNNER_CI|xeon" -- .github)"; git merge-base --is-ancestor 323bcfc HEAD; git merge-base --is-ancestor 41f8bdc HEAD; bash /home/cesar/.local/share/arquitecto-carriles/lint-workflows.sh 323bcfc; php -l tests/Unit/DespliegueExigeEnvironmentProduccionTest.php; php -l tests/Unit/CiSinXeonTest.php; diff <(awk '"'"'/^```php$/{f=1;next} f&&/^```$/{exit} f'"'"' .superpowers/minimax/fapi-ci-sin-xeon-r3/plan.md) tests/Unit/DespliegueExigeEnvironmentProduccionTest.php'`
2. Alcance tras los commits:
   `bash $S/verificar.sh fapi-ci-sin-xeon-r3 final 'set -e; test "$(git diff --name-only dacc30b HEAD | sort | tr "\n" " ")" = ".github/workflows/desplegar.yml tests/Unit/DespliegueExigeEnvironmentProduccionTest.php "; git merge-base --is-ancestor dacc30b HEAD; test -z "$(git rev-list --merges dacc30b..HEAD)"; test "$(git diff --numstat dacc30b -- .github/workflows/desplegar.yml | cut -f1,2)" = "$(printf "2\t0")"; test "$(git diff -U0 dacc30b -- .github/workflows/desplegar.yml | grep "^+[^+]")" = "$(printf "+    # Cada instalación en producción pasa por el environment produccion (ahí se configura la aprobación).\n+    environment: produccion")"; test -z "$(git status --porcelain --untracked-files=normal -- . ":!.superpowers")"'`
3. `bash $S/verificar.sh fapi-ci-sin-xeon-r3 final 'red-team-fuzzer --base 323bcfc .'`
4. `bash $S/verificar.sh fapi-ci-sin-xeon-r3 final 'HOME=/home/cesar universal-pattern-detector --with-semgrep --base 323bcfc .'`
   Salida 1 = hallazgo alto: si está en un archivo de este plan, se corrige con commit nuevo; si es ajeno, `bloqueo.md`.
   El detector ya corre con `HOME=/home/cesar` en el propio comando (con HOME en /tmp sale 2 por entorno). Si aun así
   sale 2, se repite **exactamente el mismo** comando una vez (la compuerta empareja por texto literal); si persiste,
   `bloqueo.md`. Los MEDIO del fuzzer en archivos ajenos al diff son ruido de base.
   Si los pasos 3 o 4 obligan a un commit de corrección, se repiten los pasos 1 y 2.
El constructor termina aquí (no hace push). Pest, Pint, PHPStan nivel 8 y E2E corren en el CI del PR.

## Antes de `revisar` (arquitecto, flujo «Suites en GitHub» de la skill; fuera de la entrega del constructor)

1. Push de `ci/sin-xeon` y PR a `develop` (borrador si hace falta).
2. `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fapi-ci-sin-xeon-r3 final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Graneros-Municipalidad/ferias-api-graneros'`
3. Evidencia de que el test nuevo corrió en la corrida del commit publicado, registrada:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh fapi-ci-sin-xeon-r3 final 'bash .superpowers/minimax/fapi-ci-sin-xeon-r3/evidencia-ci.sh'`
   (script del arquitecto en el directorio del plan: toma la corrida «CI» exitosa del SHA publicado, quita colores
   ANSI, aísla el bloque de `DespliegueExigeEnvironmentProduccionTest` cortando en `PASS|FAIL|WARN|RISKY|SKIP|TODO`,
   exige 3 `✓`, ningún `⨯`, los tres nombres cortos, y ningún `FAIL` en `DespliegueEsperaAlCi`, `WorkflowDeDespliegue`,
   `HigieneDeWorkflows`, `ImagenEnMinusculas` ni `CiSinXeon`. Nombres de 30 caracteres o menos: en Actions Collision
   trunca a 80 columnas.)
4. `export GH_TOKEN="$(gh auth token --user muni-graneros)"; gh api repos/Graneros-Municipalidad/ferias-api-graneros/environments/produccion --jq '[.protection_rules[].type]'` y
   variables/secretos del environment (solo nombres). El reporte dice textualmente: si no aparece `required_reviewers`,
   el despliegue sigue sin aprobación.
5. Condición de cierre: los pasos 2 y 3 en verde (incluye «Verificar formato (Pint)» y los tres casos del test nuevo).
   Si alguno falla, nueva ronda de construcción antes de `revisar`; recién con todo verde se corre `revisar` y se mergea.
6. Inmediatamente antes del merge, con `export GH_TOKEN="$(gh auth token --user muni-graneros)"` (nunca `gh auth switch`): repetir la lectura de variables y secretos del environment (solo nombres). Si aparece
   `RUTA_DESPLIEGUE`, `RUTA_SECRETOS`, `URL_SALUD` o `APLICAR_MIGRACIONES`, no se mergea y se reporta.

## Fuera de alcance

- Minúsculas de la imagen y limpieza de GHCR por `/$PREFIJO`: ya en develop, no se tocan.
- Configurar `required_reviewers` en el environment `produccion` (hoy solo tiene política de ramas): es ajuste de
  GitHub que hace César, no código. **Sin `required_reviewers` no hay compuerta de aprobación**: este plan solo deja el
  job atado al environment para que la regla, cuando César la configure, se aplique. Riesgo: en repos privados,
  `required_reviewers` depende del plan de GitHub de la organización; el arquitecto lo comprueba y lo reporta, no lo
  promete.
- `run-name` con el SHA real: con `workflow_run`, el deployment del environment queda sobre `github.sha` (punta de la
  rama por defecto), no sobre `workflow_run.head_sha` (lo que se instala). Cuando César active `required_reviewers`,
  la pantalla de aprobación mostrará otro SHA. Se reporta como riesgo; cambiarlo es otro plan.
- Pint local del test nuevo: no hay `vendor/` en este worktree; Pint corre en el CI («Verificar formato (Pint)»).
- Documentos fuera de `.github/` que citan el Xeon (docs/, README, `.ai/`, comentarios de tests).
- El valor de las variables `RUNNER_CI` del repo/organización.
- Push, PR, merge a develop, release a main y despliegue: a cargo del arquitecto (sin release a main).

## Crítica opus ronda 1 (10-dic): resolución

1. Líneas de `dacc30b` (203/204) con regla de `bloqueo.md` si el par no es único: aplicado.
2. Remisión a «Antes de `revisar`», paso 4, y paso 6 antes del merge: aplicado.
3. Evidencia por la corrida del SHA publicado y un `grep` por caso, sin `⨯`: aplicado (paso 3).
4. `run-name` con el SHA real: **no** se toca el workflow (decisión de alcance); queda escrito como riesgo en
   «Fuera de alcance» y el reporte a César lo dice. Hoy no hay `required_reviewers`, así que no hay pantalla de
   aprobación que confunda: no bloquea ni es de seguridad inmediata.
5. Pint local: no hay `vendor/` en el worktree y la regla del flujo (Xeon fuera; suites en GitHub) manda Pint al CI;
   el paso 5 exige «Verificar formato (Pint)» en verde antes de `revisar`. Si falla, se gasta una ronda de construcción,
   no hay riesgo de merge en rojo.
6. Base de escáneres: «Base de revisión» declara por qué es `323bcfc` (más amplia que `dacc30b`).
7. El criterio dice que el rojo lo reproduce el Python del paso 1 y que el verde Pest lo da el CI: aplicado. No se
   agrega un rojo Pest del arquitecto con `vendor/` prestado: el Python implementa la misma condición y el CI corre
   los tres casos por nombre (paso 3).

## Crítica opus ronda 2 (10-dic): resolución

1. Nombres de test de 30 caracteres o menos y evidencia por el bloque del archivo (3 `✓`, ningún `⨯`) más un
   `grep -qF` por nombre.
2. `runs-on` normalizado (texto, lista o mapa `{group, labels}`) y basta `self-hosted` **o** `despliegue`; misma lógica
   en el Python de la verificación.
3. Ruta literal del worktree en el commit (sin `<wt>`).
4. `GH_TOKEN` por `gh auth token --user muni-graneros` en los pasos 3, 4 y 6; nunca `gh auth switch`.

## Crítica opus ronda 3 (10-dic): resolución

1. `diff` byte a byte entre el bloque ```` ```php ```` del plan y el test, en la Tarea 1 y en la Tarea final paso 1.
2. `desplegar.yml` acotado a las dos líneas exactas (`--numstat` = `2 0` y las dos líneas `+` literales), en la Tarea 1
   y en la Tarea final paso 2.
3. La evidencia del CI queda en `verificacion.txt` vía `evidencia-ci.sh` (script del arquitecto en el directorio del plan).
4. `awk` robusto: sin ANSI y cortando también en `WARN|RISKY|SKIP|TODO`.
5. La regresión de las otras suites se demuestra solo por el CI; `evidencia-ci.sh` rechaza sus `FAIL`.

## Crítica opus ronda 4 (10-dic): resolución

1. El detector tiene un único literal con `HOME=/home/cesar`; un reintento repite el mismo texto.
2. `evidencia-ci.sh`: `!`/`&&` reemplazados por `if … then exit 1` y `{ …; } || { …; exit 1; }` (errexit no aplica a
   órdenes negadas ni a listas `&&`).
3. Precondición `python3 -c "import yaml"` en el paso 0 (medido: sale 0).

## Sellado forzado (César, 10-dic): re-sello tras perder el estado

El estado sellado de `~/.local/state/minimax-arquitecto/` se borró (causa desconocida) después de construir. Este plan ya
se selló a las 16:08 con la ronda 5 de Opus `SIN_OBJECIONES` (base `dacc30b`) y no cambió hasta esta sección. Se re-sella
con `ARQ_CRITICA_PLAN=0`. La ronda 6 de Opus (critica-plan.md) objetó que el plan describe el estado previo a la
construcción; sus ocho puntos se resuelven así, sin cambiar el código ni las tareas:

**Estado al re-sellar.** Rama `bugfix/claude-ci-sin-xeon-20261210` (PR #146 → `develop`), HEAD `610c2ae` = merge de
`origin/develop` (`48c1059`, #148, subida de dependencias por CVE) sobre `f832cf0`. `610c2ae..f832cf0` solo cambia
`composer.lock` (#148 ya revisado y mergeado en su PR). Las secciones «Crítica opus ronda 1-4» son históricas.

1. **Tarea 1 cerrada, no se ejecuta de nuevo.** Commit `f832cf0`; evidencia en `verificacion.txt` (rojo exit 3, verde exit 0).
2. **Base de revisión `dacc30b`** (commit previo al primer commit del constructor), escrita en `base.txt` tras sellar. El diff
   propio de r3 es `dacc30b..f832cf0` (dos archivos); `f832cf0..610c2ae` es el merge de develop (solo `composer.lock`).
3. **Alcance de la Tarea final medido sobre `f832cf0`**, no sobre HEAD: el paso 2 ya dio verde sobre `f832cf0`. El merge
   posterior no es trabajo del constructor.
4. **Escáneres:** sus verdes con `--base 323bcfc` cubren todo lo que la rama agrega sobre develop salvo `composer.lock` de #148,
   que no tiene código propio.
5. **Diagnóstico del rojo de CI sobre `f832cf0`:** el job `149439926798` («Pint + Pest») falló solo en el paso 12
   «Auditoría de dependencias (composer audit)»: «Found 14 security vulnerability advisories affecting 3 packages»
   (guzzle, laravel/framework, carbon). No fue Pint ni Pest sobre el test nuevo. #148 lo resuelve; por eso se mezcló develop.
6. **Rama publicada:** `bugfix/claude-ci-sin-xeon-20261210`, PR #146. `ci-github.sh` y `evidencia-ci.sh` corren sobre `610c2ae`.
7. **Evidencia sobre el mismo HEAD:** `ci-github.sh` y `evidencia-ci.sh` se registran con HEAD = `610c2ae` antes de `revisar`.
   Si `update-branch` mueve la punta antes del merge, la CI se espera de nuevo en verde sobre la punta nueva.
8. Esta sección es la nota de estado vigente.

PLAN_LISTO
