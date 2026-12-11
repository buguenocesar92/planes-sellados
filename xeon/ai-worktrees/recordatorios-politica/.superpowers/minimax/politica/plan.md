# Plan: política de workflows (recordatorios)

- Entidad: Hefesto (org Hefesto-spa).
- Repo: Hefesto-spa/recordatorios.
- Rama: `bugfix/politica-workflows`.
- Worktree: `/home/cesar/ai-worktrees/recordatorios-politica`.
- Base: `0e9f94bbcf4c80f0228b0392f0eea6a1ab0aa81c` (origin/develop al 2026-12-06).
- Rama destino del PR: `develop`.
- Preparado por el arquitecto (ignorados por git, no se commitean): `vendor/` copiado de
  `~/ai-worktrees/recordatorios-fase0/vendor` (mismo `composer.lock` que la base, blob `bbcce1e7…`) y `.env` creado
  desde `.env.example` + `php artisan key:generate` (lo mismo que hace `ci.yml`; sin secretos reales).

## Datos de cliente: no

Solo se tocan workflows, el checker y un test Pest estático. No hay datos de clientes ni secretos.

## Diagnóstico

Checker canónico: `tools/security/check-workflow-policy.sh` de hefesto-scaffold@develop
(`3fb00346d7b43901d8a75e169a1af217bb42b667`, blob `ed5936f9e576331c85d65bb20c555164dcbb2b49`,
sha256 `dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003`). Sobre la base da 14 FALLO:

- `.github/workflows/ci.yml`: no declara `permissions:` de nivel superior (1 FALLO) y 11 `uses:` sin SHA:
  `actions/checkout@v7` en las líneas 54, 135, 200 y 352; `shivammathur/setup-php@v2` en 57 y 203;
  `actions/setup-node@v7` en 73 y 253; `actions/cache@v6` en 78 y 211; `actions/upload-artifact@v7` en 330.
- `.github/workflows/desplegar.yml`: no declara `permissions:` de nivel superior (1 FALLO) y
  `actions/checkout@v4` sin SHA en la línea 34 (1 FALLO).

SHA reales de los tags que se usan hoy (resueltos con
`GH_TOKEN="$(gh auth token --user buguenocesar92)" gh api repos/<owner>/<repo>/commits/<tag> -q .sha`); no se sube
ninguna versión mayor:

| Hoy | SHA | Comentario |
|---|---|---|
| `actions/checkout@v7` | `3d3c42e5aac5ba805825da76410c181273ba90b1` | `# v7.0.1` |
| `actions/checkout@v4` | `11d5960a326750d5838078e36cf38b85af677262` | `# v4.4.0` |
| `shivammathur/setup-php@v2` | `eb7c497e18156a6bbabfef1d3a82760b9eda3962` | `# 2.40.0` |
| `actions/setup-node@v7` | `8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce` | `# v7.2.0` |
| `actions/cache@v6` | `55cc8345863c7cc4c66a329aec7e433d2d1c52a9` | `# v6.1.0` |
| `actions/upload-artifact@v7` | `cf430e030ddbb5b0abf93d22962f4752f3646cd9` | `# v7.0.2` |

Timeouts y concurrency ya cumplen: todos los jobs tienen `timeout-minutes` (30 en CI, cuyas corridas duran 5-6 min;
20 y 15 en desplegar). `ci.yml` tiene `concurrency` con `cancel-in-progress: true`; `desplegar.yml` (despliegue) tiene
`cancel-in-progress: false`: un despliegue nunca cancela otro. Runners: CI en `ubuntu-latest` hospedado (no Xeon); el
self-hosted `[self-hosted, despliegue]` de `desplegar.yml:114` es de despliegue y se conserva.

Permisos de nivel superior: `contents: read` en los dos. Los jobs que necesitan más ya los declaran a nivel de job
(`construir`: `contents: read` + `packages: write`; `desplegar`: `packages: read`), así que no cambia lo que cada job
puede hacer. Los jobs de `ci.yml` no declaran permisos y pasan a heredar `contents: read` (solo leen el repo; subir
artefactos no usa permisos del GITHUB_TOKEN).

Se comprobó además que cada SHA es el del tag exacto del comentario
(`gh api repos/<owner>/<repo>/commits/<tag exacto> -q .sha`, los seis coinciden el 2026-12-06); el criterio final 9 lo
repite.

El job nuevo usa `ubuntu-24.04` a propósito (imagen fija, igual que el job de política del scaffold); los jobs
existentes siguen en `ubuntu-latest` porque cambiarlos no es parte de esta política.

El `CLAUDE.md` del repo dice «Repo solo local: sin remoto, sin push», pero está desactualizado: el remoto
`Hefesto-spa/recordatorios` existe y la base es el merge del PR #34 a `develop`. Actualizarlo queda fuera de alcance.

Checker del repo: **ausente** (no existe `tools/security/`). Se agrega el canónico byte a byte.

Job de política en CI: no existe. Se agrega el job `politica` a `ci.yml` (corre en todo PR a main/develop). `ci.yml` no
tiene job «CI listo», así que no hay `needs` que tocar.

`actionlint` sobre la base avisa `label "despliegue" is unknown` en `desplegar.yml:114`. Se agrega
`.github/actionlint.yaml` con esa etiqueta de self-hosted.

Coordinación: otra sesión tiene ramas sin push que borran `desplegar.yml` y `migrar.yml` y crean `imagen.yml`. Este PR
va primero: deja todos los workflows actuales cumpliendo, incluido `desplegar.yml` (en esta base no existe
`migrar.yml`), y **no crea** `imagen.yml`.

Tests existentes que leen estos workflows y deben seguir en verde (se probó en un ensayo: 59 passed):
`tests/Feature/PuertaDeAccesibilidadCiTest.php`, `CiInstalaNodeParaGenerarConConsolaTest.php`,
`PoliticaDeAuditoriaDeDependenciasTest.php`, `WorkflowDeDespliegueTest.php`, `HigieneDeDespliegueTest.php`,
`ComposerEnElBuildTest.php` y `tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php`.

Test: el framework del repo es Pest 4 (`tests/Feature`, que ya tiene tests de workflows con
`Symfony\Component\Yaml\Yaml` y `Symfony\Component\Process\Process`). El test nuevo es
`tests/Feature/PoliticaDeWorkflowsTest.php`.

## Patrones de diseño (Refactoring Guru)

No. Razón: no amerita; es configuración de CI y un test estático, sin lógica que se beneficie de un patrón.

## Restricciones del constructor

- El constructor es sonnet headless.
- Sin Docker, red, push, PR, merge, stash, reset, rebase, checkout ni amend.
- Nunca `pkill`: matar solo por PID propio.
- Sin `*_OMITIR`, `SKIP_PREPUSH_TESTS`, `CARGA_MAX_*`, saltar hooks, `core.hooksPath` ni instalar dependencias
  (`vendor/` ya está; nada de `composer install`/`npm ci`).
- Solo los archivos listados en el Alcance.
- Commits en español, sin atribución a IA (ni `Co-Authored-By` ni menciones a Claude/Anthropic).
- `verificacion.txt` solo lo anexa `verificar.sh`; nunca se edita a mano.
- No leer `.env` (se creó desde `.env.example`; no hace falta abrirlo).
- No crear `imagen.yml` ni `migrar.yml`.

## Tarea 1: checker canónico, workflows conformes y job «Política de workflows»

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts`

Todos los comandos de esta tarea corren desde la raíz del worktree:

```
cd /home/cesar/ai-worktrees/recordatorios-politica
test "$(git rev-parse --show-toplevel)" = /home/cesar/ai-worktrees/recordatorios-politica
```

### 1.1 Test primero

Crear `tests/Feature/PoliticaDeWorkflowsTest.php` con este contenido exacto (ya pasa Pint):

```php
<?php

declare(strict_types=1);

use Symfony\Component\Process\ExecutableFinder;
use Symfony\Component\Process\Process;
use Symfony\Component\Yaml\Yaml;

/**
 * Política de workflows de Hefesto: el checker del repositorio es copia exacta
 * del canónico de hefesto-scaffold@develop y todos los workflows lo cumplen
 * (permisos explícitos, actions fijadas por SHA, timeouts y concurrency, y un
 * despliegue que nunca cancela otro en curso). El CI lo corre en su propio job.
 */
const CHECKER_POLITICA_CANONICO = 'dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003';

it('el checker de política es el canónico de hefesto-scaffold@develop', function () {
    $checker = base_path('tools/security/check-workflow-policy.sh');

    expect(is_file($checker))->toBeTrue('Falta tools/security/check-workflow-policy.sh');
    expect(hash_file('sha256', $checker))->toBe(
        CHECKER_POLITICA_CANONICO,
        'tools/security/check-workflow-policy.sh no es copia exacta del canónico',
    );
    expect(is_executable($checker))->toBeTrue('tools/security/check-workflow-policy.sh no es ejecutable');
});

it('todos los workflows cumplen la política', function () {
    $checker = base_path('tools/security/check-workflow-policy.sh');
    expect(is_file($checker))->toBeTrue('Falta tools/security/check-workflow-policy.sh');

    $proceso = new Process(['bash', $checker, base_path()]);
    $proceso->run();

    expect($proceso->getExitCode())->toBe(0, $proceso->getErrorOutput());
})->skip(
    (new ExecutableFinder)->find('bash') === null && getenv('CI') !== 'true',
    'bash no está instalado (imagen Alpine local); en CI corre siempre.',
);

it('ci.yml corre el checker en el job «Política de workflows»', function () {
    $workflow = Yaml::parseFile(base_path('.github/workflows/ci.yml'));
    $job = $workflow['jobs']['politica'] ?? null;

    expect($job)->toBeArray('ci.yml no tiene el job «politica»');
    expect($job['name'] ?? null)->toBe('Política de workflows');
    expect($job['runs-on'] ?? null)->toBe('ubuntu-24.04');
    expect($job['timeout-minutes'] ?? null)->toBe(5);
    expect($job['permissions'] ?? null)->toBe(['contents' => 'read']);

    $checkout = $job['steps'][0] ?? [];
    expect($checkout['uses'] ?? '')->toMatch('/^actions\/checkout@[0-9a-f]{40}$/');
    expect($checkout['with']['persist-credentials'] ?? null)->toBeFalse();

    $runs = array_column($job['steps'] ?? [], 'run');
    expect($runs)->toContain('bash tools/security/check-workflow-policy.sh');
});
```

### 1.2 Rojo (los tres tests fallan por aserción: «Falta tools/security/check-workflow-policy.sh» y «ci.yml no tiene el job «politica»»)

```
bash "$S/verificar.sh" politica 1 --rojo 'out="$(./vendor/bin/pest tests/Feature/PoliticaDeWorkflowsTest.php 2>&1)"; echo "$out"; if grep -q "Falta tools/security/check-workflow-policy.sh" <<<"$out" && grep -q "ci.yml no tiene el job «politica»" <<<"$out" && grep -qE "3 failed" <<<"$out"; then exit 1; fi'
```

### 1.3 Implementación, archivo por archivo

**a) `tools/security/check-workflow-policy.sh`** (nuevo, modo 755):

```
mkdir -p tools/security
(
  git -C /home/cesar/Dev/personal/hefesto-scaffold cat-file blob ed5936f9e576331c85d65bb20c555164dcbb2b49 > .superpowers/minimax/politica/checker.sh \
    || git -C /home/cesar/Dev/personal/hefesto-scaffold show 3fb00346d7b43901d8a75e169a1af217bb42b667:tools/security/check-workflow-policy.sh > .superpowers/minimax/politica/checker.sh \
    || cp /tmp/claude-1000/-home-cesar-Dev/34319a5e-af59-4e1b-bc56-6a2dd6166eca/scratchpad/politica/checker-scaffold-develop.sh .superpowers/minimax/politica/checker.sh
  echo 'dd77136e9630a4fad8026e7ca263a2e0d521178998f7499b01677e873bf8d003  .superpowers/minimax/politica/checker.sh' | sha256sum -c - \
    && install -m 755 .superpowers/minimax/politica/checker.sh tools/security/check-workflow-policy.sh \
    || { echo "sha del checker no coincide" > .superpowers/minimax/politica/bloqueo.md; exit 1; }
)
```

El bloque va en un subshell `( … )`: el `exit 1` no cierra el shell del constructor. Si después existe
`.superpowers/minimax/politica/bloqueo.md`, no seguir con 1.3 b ni con los pasos siguientes: terminar la tarea
informando el bloqueo. Si `sha256sum -c` falla, escribir `.superpowers/minimax/politica/bloqueo.md` con el motivo y parar (no se escribe el
checker) y no se intenta obtenerlo por red. `.superpowers/` está excluido de git.

**b) `.github/workflows/ci.yml`**

1. Permisos de nivel superior. Antes (líneas 10-15):

   ```yaml
     pull_request:
       branches: [main, develop]

   concurrency:
     group: ci-${{ github.ref }}
     cancel-in-progress: true
   ```

   Después:

   ```yaml
     pull_request:
       branches: [main, develop]

   permissions:
     contents: read

   concurrency:
     group: ci-${{ github.ref }}
     cancel-in-progress: true
   ```

2. Job nuevo, primero dentro de `jobs:`. Antes (líneas 17-19):

   ```yaml
   jobs:
     tests:
       name: Pint + Pest
   ```

   Después:

   ```yaml
   jobs:
     politica:
       name: Política de workflows
       runs-on: ubuntu-24.04
       timeout-minutes: 5
       permissions:
         contents: read
       steps:
         - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
           with:
             persist-credentials: false

         - name: Verificar la política de workflows
           run: bash tools/security/check-workflow-policy.sh

     tests:
       name: Pint + Pest
   ```

3. Fijar por SHA, reemplazando cada aparición (el texto tras `uses: ` es exactamente esto, fin de línea incluido):

   - `actions/checkout@v7` → `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1` (4 veces: jobs
     `tests`, `seguridad`, `e2e` y `secretos`; en `secretos` le sigue `with: fetch-depth: 0`, que se conserva).
   - `shivammathur/setup-php@v2` → `shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0` (2 veces).
   - `actions/setup-node@v7` → `actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0` (2 veces).
   - `actions/cache@v6` → `actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0` (2 veces).
   - `actions/upload-artifact@v7` → `actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2` (1 vez).

   Nada más cambia en `ci.yml`: ni `runs-on`, ni timeouts, ni pasos, ni comentarios.

**c) `.github/workflows/desplegar.yml`**

1. Antes (líneas 17-22):

   ```yaml
   concurrency:
     group: despliegue-${{ github.ref }}
     cancel-in-progress: false

   env:
     IMAGEN: ghcr.io/hefesto-spa/recordatorios
   ```

   Después:

   ```yaml
   concurrency:
     group: despliegue-${{ github.ref }}
     cancel-in-progress: false

   permissions:
     contents: read

   env:
     IMAGEN: ghcr.io/hefesto-spa/recordatorios
   ```

2. Línea 34: `      - uses: actions/checkout@v4` → `      - uses: actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0`.

   Nada más cambia en `desplegar.yml` (los `permissions` de job, el runner self-hosted y `cancel-in-progress: false`
   se conservan).

**d) `.github/actionlint.yaml`** (nuevo):

```yaml
# Etiqueta del runner propio del servidor de despliegue (desplegar.yml).
self-hosted-runner:
  labels:
    - despliegue
```

### 1.4 Verde

```
bash "$S/verificar.sh" politica 1 './vendor/bin/pest tests/Feature/PoliticaDeWorkflowsTest.php'
```

Debe salir 0 con 3 tests pasados. Después, regresión de los tests que leen los workflows (debe salir 0):

```
bash "$S/verificar.sh" politica 1 './vendor/bin/pest tests/Feature/PuertaDeAccesibilidadCiTest.php tests/Feature/CiInstalaNodeParaGenerarConConsolaTest.php tests/Feature/PoliticaDeAuditoriaDeDependenciasTest.php tests/Feature/WorkflowDeDespliegueTest.php tests/Feature/HigieneDeDespliegueTest.php tests/Feature/ComposerEnElBuildTest.php tests/Guardrails/MigracionesNoSeAplicanSolasEnProduccionTest.php'
```

Y que en `ci.yml`/`desplegar.yml` no cambió nada fuera de lo pedido (salen exactamente las 12 líneas `uses: …@vN` y
solo entran `uses:` fijados por SHA, el bloque `permissions:` y el job `politica`); debe salir 0. Aquí compara la base con el árbol de trabajo (aún no hay commit); el
criterio final 10 hace lo mismo con `..HEAD`:

```
bash "$S/verificar.sh" politica 1 'd="$(git diff -U0 0e9f94bbcf4c80f0228b0392f0eea6a1ab0aa81c -- .github/workflows/ci.yml .github/workflows/desplegar.yml)"; test "$(grep -cE "^-[^-]" <<<"$d")" = 12 && test -z "$(grep -E "^-[^-]" <<<"$d" | grep -vE "^-[[:space:]]+(- )?uses: (actions/(checkout|setup-node|cache|upload-artifact)|shivammathur/setup-php)@v[0-9]+\$")" && test -z "$(grep -E "^\+[^+]" <<<"$d" | grep -vE "^\+[[:space:]]*\$|uses: (actions/(checkout|setup-node|cache|upload-artifact)|shivammathur/setup-php)@[0-9a-f]{40} # v?[0-9.]+\$|^\+permissions:\$|^\+  contents: read\$|^\+  politica:\$|^\+    name: Política de workflows\$|^\+    runs-on: ubuntu-24\.04\$|^\+    timeout-minutes: 5\$|^\+    permissions:\$|^\+      contents: read\$|^\+    steps:\$|^\+        with:\$|^\+          persist-credentials: false\$|^\+      - name: Verificar la política de workflows\$|^\+        run: bash tools/security/check-workflow-policy\.sh\$")"'
```

Y que cada `uses:` es exactamente el SHA de la tabla del Diagnóstico, con la cantidad esperada (en `ci.yml` el checkout
aparece 5 veces: los 4 jobs existentes y `politica`); debe salir 0:

```
bash "$S/verificar.sh" politica 1 'for p in "ci.yml:5:actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1" "ci.yml:2:shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0" "ci.yml:2:actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0" "ci.yml:2:actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0" "ci.yml:1:actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2" "desplegar.yml:1:actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0"; do IFS=: read -r f n l <<<"$p"; test "$(grep -cF "uses: $l" ".github/workflows/$f")" = "$n" || { echo "MAL $f $l"; exit 1; }; done'
```

### 1.5 Commit

Mensaje en `.superpowers/minimax/politica/commit-1.txt`:

```
Alinea los workflows con la política canónica de Hefesto

ci.yml y desplegar.yml no declaraban permisos y usaban actions sin SHA.
El CI corre ahora el checker canónico en un job propio.
```

```
git add -- tools/security/check-workflow-policy.sh tests/Feature/PoliticaDeWorkflowsTest.php .github/actionlint.yaml
git -c core.fsmonitor=false commit --only -F .superpowers/minimax/politica/commit-1.txt -- .github/workflows/ci.yml .github/workflows/desplegar.yml .github/actionlint.yaml tools/security/check-workflow-policy.sh tests/Feature/PoliticaDeWorkflowsTest.php
```

(El pre-commit corre Pint sobre el test; el contenido de arriba ya está formateado.)

### 1.6 Alcance

Exactamente estos cinco archivos:

- `.github/workflows/ci.yml`
- `.github/workflows/desplegar.yml`
- `.github/actionlint.yaml` (nuevo)
- `tools/security/check-workflow-policy.sh` (nuevo, canónico, modo 100755)
- `tests/Feature/PoliticaDeWorkflowsTest.php` (nuevo)

## Verificación final

La corre el arquitecto, cada comando con
`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final '<cmd>'`:

1. `command -v actionlint gitleaks red-team-fuzzer universal-pattern-detector php sha256sum /home/cesar/bin/carga-segura && test -x vendor/bin/pest`
2. `actionlint`
3. `bash tools/security/check-workflow-policy.sh`
4. `~/bin/carga-segura rec-politica-test -- ./vendor/bin/pest tests/Feature/PoliticaDeWorkflowsTest.php`
5. `~/bin/carga-segura rec-politica-rtf -- red-team-fuzzer .`
6. `~/bin/carga-segura rec-politica-upd -- universal-pattern-detector --with-semgrep .`
7. `gitleaks git --redact --log-opts="0e9f94bbcf4c80f0228b0392f0eea6a1ab0aa81c..HEAD" .`
8. `test -z "$(git diff --name-only 0e9f94bbcf4c80f0228b0392f0eea6a1ab0aa81c..HEAD | grep -vxE "\.github/workflows/(ci|desplegar)\.yml|\.github/actionlint\.yaml|tools/security/check-workflow-policy\.sh|tests/Feature/PoliticaDeWorkflowsTest\.php")" && ! git log --format=%B 0e9f94bbcf4c80f0228b0392f0eea6a1ab0aa81c..HEAD | grep -iqE "co-authored-by|claude|anthropic|generated with" && test -z "$(git status --porcelain)" && test "$(git ls-files -s tools/security/check-workflow-policy.sh | cut -d' ' -f1)" = 100755`

9. `export GH_TOKEN="$(gh auth token --user buguenocesar92)"; for x in actions/checkout:v7.0.1:3d3c42e5aac5ba805825da76410c181273ba90b1 actions/checkout:v4.4.0:11d5960a326750d5838078e36cf38b85af677262 shivammathur/setup-php:2.40.0:eb7c497e18156a6bbabfef1d3a82760b9eda3962 actions/setup-node:v7.2.0:8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce actions/cache:v6.1.0:55cc8345863c7cc4c66a329aec7e433d2d1c52a9 actions/upload-artifact:v7.0.2:cf430e030ddbb5b0abf93d22962f4752f3646cd9; do IFS=: read -r r t s <<<"$x"; test "$(gh api "repos/$r/commits/$t" -q .sha)" = "$s" || { echo "MAL $r $t"; exit 1; }; done`
10. `d="$(git diff -U0 0e9f94bbcf4c80f0228b0392f0eea6a1ab0aa81c..HEAD -- .github/workflows/ci.yml .github/workflows/desplegar.yml)"; test "$(grep -cE "^-[^-]" <<<"$d")" = 12 && test -z "$(grep -E "^-[^-]" <<<"$d" | grep -vE "^-[[:space:]]+(- )?uses: (actions/(checkout|setup-node|cache|upload-artifact)|shivammathur/setup-php)@v[0-9]+\$")" && test -z "$(grep -E "^\+[^+]" <<<"$d" | grep -vE "^\+[[:space:]]*\$|uses: (actions/(checkout|setup-node|cache|upload-artifact)|shivammathur/setup-php)@[0-9a-f]{40} # v?[0-9.]+\$|^\+permissions:\$|^\+  contents: read\$|^\+  politica:\$|^\+    name: Política de workflows\$|^\+    runs-on: ubuntu-24\.04\$|^\+    timeout-minutes: 5\$|^\+    permissions:\$|^\+      contents: read\$|^\+    steps:\$|^\+        with:\$|^\+          persist-credentials: false\$|^\+      - name: Verificar la política de workflows\$|^\+        run: bash tools/security/check-workflow-policy\.sh\$")"`
11. `for p in "ci.yml:5:actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1" "ci.yml:2:shivammathur/setup-php@eb7c497e18156a6bbabfef1d3a82760b9eda3962 # 2.40.0" "ci.yml:2:actions/setup-node@8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce # v7.2.0" "ci.yml:2:actions/cache@55cc8345863c7cc4c66a329aec7e433d2d1c52a9 # v6.1.0" "ci.yml:1:actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2" "desplegar.yml:1:actions/checkout@11d5960a326750d5838078e36cf38b85af677262 # v4.4.0"; do IFS=: read -r f n l <<<"$p"; test "$(grep -cF "uses: $l" ".github/workflows/$f")" = "$n" || { echo "MAL $f $l"; exit 1; }; done`

Remoto (lo hace el arquitecto o el publicador, no el constructor: push de `bugfix/politica-workflows` y PR a
`develop`; `ci.yml` solo corre en `pull_request`, así que `ci-github.sh` va después de abrir el PR, y el job «Política
de workflows» tiene que quedar en verde en esa corrida). Comando literal del carril:

Remoto (tras el push, que no hace el constructor):

`S=/home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts; bash "$S/verificar.sh" politica final 'bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/ci-github.sh --repo Hefesto-spa/recordatorios --intervalo 120'`

## Respuesta a la crítica

Ronda 1 (opus, en el plan del cotizador, aplicada aquí por igual): bit ejecutable exigido en el test y en el criterio
final 8; rojo que exige la falla esperada; el checker se obtiene a un archivo intermedio, se comprueba con
`sha256sum -c` y recién entonces se instala con `install -m 755`.

Ronda 2 (opus), punto por punto:

1. SHA contra el tag exacto: aceptado. Los seis coinciden hoy y el criterio final 9 lo repite con red.
2. Rojo que no prueba los tres: aceptado, con el comando propuesto (imprime la salida y exige los dos mensajes y
   «3 failed»). Comprobado: sale 1 sobre la base y 0 con el cambio aplicado.
3. Job `politica` sin checkout: aceptado; el test 3 exige que el primer paso sea `actions/checkout@<sha40>` con
   `persist-credentials: false`.
4. `ubuntu-24.04` del job nuevo: es a propósito; queda dicho en el Diagnóstico.
5. Check requerido: fuera de alcance, explícito abajo.
6. Nota (gitleaks bajado con `curl | tar` sin checksum en `ci.yml:363`): fuera de alcance; se reporta para otro PR.

Ronda 3 (opus), punto por punto:

1. Sin bash en la imagen Alpine local: aceptado. El test 2 se salta solo si no hay `bash` y no es CI
   (`ExecutableFinder`, sin depender de helpers de otro archivo); en CI y en el host corre siempre.
2. Nada impedía otros cambios en los workflows: aceptado. Se agrega el criterio de diff (en 1.4 y como criterio final
   10), comprobado en el ensayo: sale 0.

Además, aplicado de la ronda 3 del registro: 1.3 a encadena `sha256sum -c && install || bloqueo`, y el criterio final 8
compara el modo con `test … = 100755` (no pasa si el archivo no está versionado).

Ronda 4 (opus), punto por punto:

1. El criterio de diff en 1.4 corría contra `..HEAD` antes del commit: aceptado y era real. En 1.4 compara la base
   con el árbol de trabajo; el criterio final 10 sigue con `..HEAD`.
2. `exit 1` en el shell del constructor: aceptado; 1.3 a va en subshell y se dice que con `bloqueo.md` se para.
3. `CLAUDE.md` desactualizado («sin remoto»): aceptado como nota en el Diagnóstico; actualizarlo es otro PR.

Ronda 5 (opus), punto por punto:

1. SHA de otro dueño o mal copiado: aceptado. Se agrega la comprobación exacta de cada pin y su cantidad (en 1.4 y
   como criterio final 11), y la lista permitida del criterio de diff solo acepta los dueños/acciones de la tabla.
   Comprobado en el ensayo: los dos salen 0.
2. `actionlint` no determinista por shellcheck: falso positivo en este host. `shellcheck` está en `/usr/bin` y
   `actionlint -verbose` solo desactiva `pyflakes`; con shellcheck activo `actionlint` sale 0 en el ensayo. Se deja
   `actionlint` tal cual, como pide el carril.
3. Paso remoto sin corrida: aceptado en texto. El push y el PR a `develop` los hace el arquitecto o el publicador;
   `ci-github.sh` corre después de abrir el PR y se exige «Política de workflows» en verde.

## Fuera de alcance

- Código de la app, tests existentes, Dockerfiles y cualquier cosa fuera de `.github/`, el checker y su test.
- Borrar `desplegar.yml` o crear `imagen.yml`/`migrar.yml` (lo hace otra rama, después de este PR).
- Cambiar `runs-on: ubuntu-latest`, timeouts o `cancel-in-progress` existentes.
- Subir de versión mayor cualquier action.
- Marcar «Política de workflows» como check requerido en la protección de `develop`/`main`: lo hace el arquitecto o
  César tras el merge.
- Verificar el checksum del gitleaks que baja `ci.yml` (se reporta aparte).
- Actualizar el `CLAUDE.md` del repo.

PLAN_LISTO
