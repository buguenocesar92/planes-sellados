# seg-android-runner-r3 — La instantánea del AVD se crea en la misma clase de runner que el emulador del CI, con la clase en la clave

Worktree `/home/cesar/ai-worktrees/seg-android-runner`, rama `fix/emulador-runner-grande` (PR #411). Base: `9ea8c26a` (develop con el #412 ya mezclado).

## Diagnóstico

- Con Pest ya en fragmentos (#412), el CI del #411 llegó por primera vez a la suite completa: run `47225074311`, job `144677200575`, fragmento 4/4, `1 failed, 2239 passed`.
- El test que falla es `tests/Feature/PuertaDelEmuladorAndroidCiTest.php:304`: `expect($job['runs-on'])->toBe($ci['runs-on'])`. Exige que el job `instantanea` de `.github/workflows/avd.yml:54` tenga el mismo `runs-on` que `e2e-android` de `ci.yml`.
- El #411 cambió solo `e2e-android` (`… || vars.RUNNER_ANDROID || 'ubuntu-latest'`), y su test nuevo `ningún otro job ni workflow usa RUNNER_ANDROID` (`tests/Feature/RunnersPropiosDelCiTest.php`) prohíbe que `avd.yml` lo use. Los dos tests se contradicen.
- **Clave del caché.** La clave es `avd-${{ runner.os }}-${{ runner.environment }}-${{ hashFiles('tools/e2e-android/avd.conf') }}` (`ci.yml:1511`, `avd.yml:77`, constante `CLAVE_DEL_AVD` en `PuertaDelEmuladorAndroidCiTest.php:167`).
  - `ubuntu-latest` y `ubuntu-4-cores` dan los dos `runner.environment == github-hosted`, así que comparten la clave.
  - Las claves de Actions Cache son inmutables. La instantánea creada en 2 vCPU seguiría restaurándose en el runner de 4 núcleos, y `lookup-only` impediría crear otra.
  - Hay que meter la **clase de runner** en la clave. Eso cambia la clave e invalida en la práctica la entrada vieja.
- Dos jobs de GitHub nunca comparten la máquina física; son VM efímeras. Lo que se puede garantizar es la misma **clase/imagen** de runner y una clave que la distinga.
- **Corrección:**
  - `instantanea` lleva el mismo `runs-on` que `e2e-android`;
  - la clave en los dos workflows pasa a ser `avd-${{ runner.os }}-${{ runner.environment }}-${{ vars.RUNNER_ANDROID || 'estandar' }}-${{ hashFiles('tools/e2e-android/avd.conf') }}`;
  - el candado de `RUNNER_ANDROID` pasa a una lista blanca exacta de dos jobs;
  - la etiqueta literal `ubuntu-4-cores` no puede aparecer en ningún `runs-on`.
- **Costo y seguridad:**
  - `avd.yml` corre en push a develop solo cuando cambia la definición del AVD, una vez por semana (`schedule`) y a mano (`workflow_dispatch`), con 30 min de tope. Pagar el runner de 4 núcleos ahí es lo mínimo para que la instantánea sirva.
  - `vars.RUNNER_ANDROID` es una variable de repositorio que solo cambian los administradores. Hoy vale `ubuntu-4-cores`: `gh variable list`, 2026-12-03T16:53:08Z.
  - Si alguien la apuntara a una etiqueta self-hosted, `avd.yml` y `e2e-android` correrían ahí. Por eso la verificación final comprueba el valor exacto y el runbook lo documenta.

## Patrones de diseño (Refactoring Guru)

¿Amerita patrón? No, porque es configuración de CI.

## Datos de cliente: no

Solo workflows y tests de su forma.

## Docker permitido

Solo para la base y Redis de prueba de Pest, a través de `~/bin/carga-segura` con `/home/cesar/.local/share/seg-mfa/seg-test.sh`.

## Hooks omitidos: ninguno

Commits con `git -c core.fsmonitor=false commit --only -- <rutas>`, con el pre-commit activo. Sin `--no-verify` ni `core.hooksPath=/dev/null`.

## Tarea 1 — Misma clase de runner para la instantánea, clase en la clave y lista blanca exacta

### Cambios exactos

1. `.github/workflows/avd.yml`, job `instantanea`:
   - el `runs-on` pasa a ser byte a byte el de `e2e-android` en `ci.yml`: `${{ ((inputs.runner == 'xeon' || (inputs.runner != 'github' && vars.RUNNER_CI == 'xeon')) || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci","xeon-android"]') || vars.RUNNER_ANDROID || 'ubuntu-latest' }}`;
   - la clave del paso `avd` (línea 77) pasa a ser la clave nueva;
   - el comentario del job deja de decir «misma máquina» y explica que es la misma clase de runner, que la clase va en la clave y que `RUNNER_ANDROID` debe ser una etiqueta de runner de GitHub (`ubuntu-4-cores`), nunca self-hosted.
2. `.github/workflows/ci.yml`, paso `avd` de `e2e-android` (línea 1511): la clave nueva. No cambia nada más.
3. `tests/Feature/PuertaDelEmuladorAndroidCiTest.php`:
   - `CLAVE_DEL_AVD` pasa a ser la clave nueva;
   - el nombre del caso de la línea 220 pasa a «la clave del caché del emulador es el sistema, el tipo de runner, la clase de runner y el hash de la definición, nada más»;
   - el comentario de arriba explica por qué la clase va en la clave (claves inmutables y `ubuntu-latest`/`ubuntu-4-cores` con el mismo `runner.environment`).
4. `tests/Feature/RunnersPropiosDelCiTest.php`: el caso `ningún otro job ni workflow usa RUNNER_ANDROID` se reemplaza por `RUNNER_ANDROID y el larger runner sólo los usan el emulador del CI y su instantánea`. El test:
   - recorre todos los `.github/workflows/*.y*ml` y, en cada uno, cada job (`Yaml::dump($job, 10)`), y arma la lista de pares `"<archivo>:<job>"` cuyo YAML contiene `RUNNER_ANDROID`;
   - exige que esa lista, ordenada, sea exactamente `['avd.yml:instantanea', 'ci.yml:e2e-android']`;
   - exige que el workflow sin la clave `jobs` (`Yaml::dump`) no contenga `RUNNER_ANDROID`;
   - exige que ningún `runs-on` de ningún job de ningún workflow (pasado a texto con `json_encode` si es lista) contenga `ubuntu-4-cores` ni otra etiqueta `ubuntu-<n>-cores` (regex `/ubuntu-\d+-cores/`).
   - El caso `e2e-android usa RUNNER_ANDROID sólo como respaldo después del Xeon` no cambia.
5. `docs/CI-RUNNERS-XEON.md`: una viñeta en «## Diferencias con `ubuntu-latest` que hay que saber». Explica que el emulador y la instantánea van al larger runner por `RUNNER_ANDROID`, que la clase entra en la clave del caché, y que la variable debe ser una etiqueta de GitHub, nunca self-hosted (riesgo de ejecutar en una máquina propia). Cierra con «Candado: `tests/Feature/RunnersPropiosDelCiTest.php`.».

### Rojos exigidos (mutaciones del arquitecto sobre el árbol commiteado, con restauración)

Cada rojo: `verificar.sh seg-android-runner-r3 1 --rojo '<cmd Pest>'`.

Razón: `bash /home/cesar/ai-worktrees/seg-android-runner/.superpowers/minimax/seg-android-runner-r3/razon-del-rojo.sh <verificacion.txt> <N> "<texto>"`, registrado también con `verificar.sh … 1`. N es el número de fallos que da el bloque (lo mide el arquitecto del propio bloque) y `<texto>` es el que fija cada mutación.

- **R1:** el `runs-on` de `avd.yml` sin `|| vars.RUNNER_ANDROID`. Falla `develop tiene su propia instantánea…` de `PuertaDelEmuladorAndroidCiTest` (los dos `runs-on` difieren). La lista blanca no cambia, porque la clave de `avd.yml` sigue nombrando `RUNNER_ANDROID`. Texto: `PuertaDelEmuladorAndroidCiTest.php:307`.
- **R2:** `|| vars.RUNNER_ANDROID` antes del `|| 'ubuntu-latest'` final del `runs-on` del job `e2e` (Playwright) de `ci.yml`. Falla el caso nuevo. Texto: `ci.yml:e2e`.
- **R3:** la clave de `ci.yml` sin `-${{ vars.RUNNER_ANDROID || 'estandar' }}`. Falla `la clave del caché del emulador…`. Texto: `RUNNER_ANDROID || 'estandar'`.
- **R4:** el `runs-on` del job `e2e` de `ci.yml` con `|| 'ubuntu-4-cores'` en lugar del `|| 'ubuntu-latest'` final. Falla el caso nuevo (etiqueta literal) y también `cada job del CI elige el runner…` (pierde el respaldo a `ubuntu-latest`). Texto: `fija una etiquet`.

### Verificación de la tarea

Se corre después del commit de la tarea: el control de alcance mira commits.

- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-android-runner-r3 1 '~/bin/carga-segura seg-andr2-pest -- flock -w 7200 /home/cesar/ai-worktrees/_planes/seg-suite.lock /home/cesar/.local/share/seg-mfa/seg-test.sh /home/cesar/ai-worktrees/seg-android-runner tests/Feature/PuertaDelEmuladorAndroidCiTest.php tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/JobsLivianosEnGitHubTest.php tests/Feature/AccionesDeTercerosFijadasTest.php tests/Feature/PestEnFragmentosTest.php'`

## Verificación final

Todo con el árbol limpio y la tarea commiteada.

- La misma línea de Pest, con `final`.
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-android-runner-r3 final 'php8.4 vendor/bin/pint --test tests/Feature/RunnersPropiosDelCiTest.php tests/Feature/PuertaDelEmuladorAndroidCiTest.php'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-android-runner-r3 final 'actionlint -ignore SC2012 .github/workflows/ci.yml .github/workflows/avd.yml'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-android-runner-r3 final 'git diff --quiet && git diff --cached --quiet && git diff --name-only 9ea8c26a..HEAD | grep -v "^\.superpowers/" | LC_ALL=C sort | diff - <(printf "%s\n" .github/workflows/avd.yml .github/workflows/ci.yml docs/CI-RUNNERS-XEON.md tests/Feature/PuertaDelEmuladorAndroidCiTest.php tests/Feature/RunnersPropiosDelCiTest.php)'`
- **Valor de la variable:** `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-android-runner-r3 final 'test "$(GH_TOKEN="$(gh auth token --user muni-graneros)" gh variable get RUNNER_ANDROID -R Graneros-Municipalidad/seguridad-graneros)" = ubuntu-4-cores'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-android-runner-r3 final 'red-team-fuzzer .'`
- `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh seg-android-runner-r3 final 'universal-pattern-detector --with-semgrep --todo tests/Feature/RunnersPropiosDelCiTest.php'`

Los escáneres y `verificar.sh` los corre el arquitecto en el host: el sandbox del constructor no tiene un temporal escribible ni systemd.

**Cierre en el CI (arquitecto):**
- El #411 queda en verde estricto: `bash /home/cesar/ai-worktrees/_planes/pr-verde-estricto.sh 411 /home/cesar/ai-worktrees/seg-android-runner HEAD`, con los 4 `Pint + Pest (k/4)` en success.
- `E2E del APK en emulador Android` corre solo si cambió lo que instala el teléfono; si se salta, queda como `skipping`.

## Fuera de alcance

- La prueba del emulador en `ubuntu-4-cores`: la corre el CI del #407, que sí cambia lo que instala el teléfono.
- Borrar a mano la entrada vieja del caché: la clave nueva ya no la encuentra.
- `apk.yml`.
- La clave del AVD horneado del Xeon (`SELLO_DEL_AVD_HORNEADO`).
- No cambiar `CARGA_MAX_TRABAJOS`.
- `verificacion.txt` es de solo anexar.

## Crítica registrada (Codex; Gemini sin cuota)

Excepción de Brain: crítica de Codex registrada + `ARQ_CRITICA_PLAN=0`; re-crítica de Gemini cuando vuelva su cuota.
Log: `/home/cesar/ai-worktrees/_logs/codex-critica-seg-android-runner-r3.log`. Veredicto literal: `CRITICA: OBJECIONES`.
1. La clave no distinguía la clase de runner (claves inmutables) → clase en la clave de los dos workflows, constante y test actualizados, R3.
2. «Misma máquina» era falso → «misma clase/imagen de runner», también en el comentario.
3. La aceptación no probaba la clave → `CLAVE_DEL_AVD` nueva, exigida en los dos workflows (líneas 224 y 305 del test).
4. La lista blanca no bloqueaba la etiqueta literal → regex `ubuntu-\d+-cores` en todo `runs-on`, R4.
5. Conteos y procedimiento de los rojos → N medido del bloque y texto fijo por mutación, con comandos explícitos (así se aprobó `seg-pest-shards-r2`).
6. Rutas de herramientas → `razon-del-rojo.sh` está en la carpeta del slug y `pr-verde-estricto.sh` en `_planes`, con rutas absolutas.
7. El diff miraba solo commits → la verificación corre tras el commit y exige el árbol limpio.
8. Seguridad y costo de `RUNNER_ANDROID` → valor exacto comprobado en la verificación final y documentado en el runbook.

## Por qué r3

`seg-android-runner-r2` se construyó (commit `18bb2de4`) y sus 4 rojos fallaron por la razón correcta. Pero los textos esperados de R1 y R4 del plan estaban mal (error del arquitecto, no del constructor):
- en R1 la lista blanca no cambia, porque la clave de `avd.yml` sigue nombrando `RUNNER_ANDROID`;
- en R4 el mensaje es «fija una etiqueta larger literal», sin el nombre de la etiqueta.

Dos comprobaciones de razón quedaron con exit 1 en un `verificacion.txt` de solo anexar. r3 es el mismo plan, con esos dos textos corregidos, sobre el mismo commit de código, y la evidencia se repite desde cero. Se sella con `ARQ_CRITICA_PLAN=0` por eso.

PLAN_LISTO
