# scaf-ci-sin-xeon — el CI de scaffold-laravel-filament-pwa corre siempre en runners de GitHub

Base: `ac529fcb80eff353961102a080ebea5012bf5239` (rama `ci/sin-xeon`).

## Diagnóstico

El CI/CD del Xeon está apagado desde el 2-dic-2026 y César decidió el 4-dic que el Xeon deja de usarse. Los workflows de
este repo todavía pueden elegir un runner del Xeon (`self-hosted` + `xeon-ci`) según `vars.RUNNER_CI`, un input `runner`
o el actor `dependabot[bot]`: un PR enviado a ese runner apagado queda en cola y termina cancelado. Además, comentarios
y descripciones citan el Xeon o `RUNNER_CI`.

Líneas de `.github/` con `RUNNER_CI`, `xeon` o `runs-on` sobre la base (salida de `git grep -niE "RUNNER_CI|xeon|runs-on" -- .github`):

```
    .github/scripts/guardia-runs-on.sh:2:# Guardia de runners: ningún `runs-on` puede elegir runner según el actor
    .github/scripts/guardia-runs-on.sh:6:# self-hosted del Xeon con `|| github.actor == 'dependabot[bot]'`. Con el CI del
    .github/scripts/guardia-runs-on.sh:7:# Xeon apagado esos jobs quedaban en cola para siempre y las PR de Dependabot
    .github/scripts/guardia-runs-on.sh:8:# no tenían checks. Dependabot sigue la misma regla que el resto (RUNNER_CI).
    .github/scripts/guardia-runs-on.sh:10:# Uso: guardia-runs-on.sh [raiz] [directorio-extra...]
    .github/scripts/guardia-runs-on.sh:25:  # Junta cada `runs-on` con sus líneas de continuación (más indentadas) y
    .github/scripts/guardia-runs-on.sh:32:        printf "%s:%d: runs-on elige runner según Dependabot\n", archivo, inicio
    .github/scripts/guardia-runs-on.sh:37:    /^[ ]*runs-on:/ { revisar(); valor = $0; inicio = NR; nivel = sangria($0); next }
    .github/scripts/guardia-runs-on.sh:47:  echo "guardia-runs-on: no encontré workflows en: ${dirs[*]}" >&2
    .github/scripts/guardia-runs-on.sh:51:  echo "guardia-runs-on: Dependabot debe seguir la misma regla que el resto (vars.RUNNER_CI)." >&2
    .github/scripts/guardia-runs-on.sh:54:echo "guardia-runs-on: ${revisados} workflows revisados, sin hallazgos."
    .github/scripts/guardia-runs-on.test.sh:2:# Test de .github/scripts/guardia-runs-on.sh con workflows de ejemplo.
    .github/scripts/guardia-runs-on.test.sh:6:guardia="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/guardia-runs-on.sh"
    .github/scripts/guardia-runs-on.test.sh:17:    printf 'jobs:\n  a:\n    runs-on: ubuntu-latest\n' > "$dir/.github/workflows/ok.yml"
    .github/scripts/guardia-runs-on.test.sh:30:    runs-on: \${{ vars.RUNNER_CI == 'xeon' && $FORK && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-latest' }}"
    .github/scripts/guardia-runs-on.test.sh:34:    runs-on: \${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && $FORK && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-latest' }}"
    .github/scripts/guardia-runs-on.test.sh:38:    runs-on: \${{ github.triggering_actor == 'dependabot[bot]' && 'self-hosted' || 'ubuntu-latest' }}"
    .github/scripts/guardia-runs-on.test.sh:42:    runs-on: >-
    .github/scripts/guardia-runs-on.test.sh:43:      \${{ (vars.RUNNER_CI == 'xeon' ||
    .github/scripts/guardia-runs-on.test.sh:44:      github.actor == 'dependabot[bot]') && $FORK && fromJSON('[\"self-hosted\",\"xeon-ci\"]') || 'ubuntu-latest' }}
    .github/scripts/guardia-runs-on.test.sh:48:caso dependabot-fuera-de-runs-on 0 "jobs:
    .github/scripts/guardia-runs-on.test.sh:52:    runs-on: ubuntu-latest
    .github/scripts/guardia-runs-on.test.sh:56:caso comentario-tras-runs-on 0 "jobs:
    .github/scripts/guardia-runs-on.test.sh:58:    runs-on: ubuntu-latest
    .github/scripts/guardia-runs-on.test.sh:65:    runs-on: \${{ github.actor == 'dependabot[bot]' && 'self-hosted' || 'ubuntu-latest' }}" plantillas/wf
    .github/scripts/guardia-runs-on.test.sh:71:[[ $fallos -eq 0 ]] && echo "guardia-runs-on.test: todos los casos pasan" || echo "guardia-runs-on.test: $fallos casos fallan"
    .github/workflows/ci.yml:37:# Runner de los jobs de prueba: VMs efímeras del Xeon (etiqueta xeon-ci, gratis; una VM limpia
    .github/workflows/ci.yml:38:# por job, sin red hacia la LAN ni Tailscale) si la variable de repositorio RUNNER_CI vale
    .github/workflows/ci.yml:39:# `xeon`; si no, `ubuntu-latest` de GitHub. Dependabot sigue esa misma regla (desde el 2-dic-2026, con el CI del
    .github/workflows/ci.yml:40:# Xeon apagado, ya no va al Xeon); las PR desde forks siguen yendo SIEMPRE a GitHub. Volver a GitHub es `gh variable delete RUNNER_CI`,
    .github/workflows/ci.yml:41:# sin tocar este archivo. Runbook y modelo de amenaza: en el Xeon,
    .github/workflows/ci.yml:42:# ~/Dev/scripts/ci-xeon/ y el runbook CI-RUNNERS-XEON.md del sistema de seguridad.
    .github/workflows/ci.yml:46:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/ci.yml:175:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/ci.yml:206:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/desplegar.yml:47:# Runner de los jobs de prueba: VMs efímeras del Xeon (etiqueta xeon-ci, gratis; una VM limpia
    .github/workflows/desplegar.yml:48:# por job, sin red hacia la LAN ni Tailscale) si la variable de repositorio RUNNER_CI vale
    .github/workflows/desplegar.yml:49:# `xeon`; si no, `ubuntu-latest` de GitHub. Dependabot NUNCA llega acá: la construcción
    .github/workflows/desplegar.yml:51:# `packages: write`. Volver a GitHub es `gh variable delete RUNNER_CI`, sin tocar este
    .github/workflows/desplegar.yml:52:# archivo. Runbook y modelo de amenaza: en el Xeon,
    .github/workflows/desplegar.yml:53:# ~/Dev/scripts/ci-xeon/ y el runbook CI-RUNNERS-XEON.md del sistema de seguridad.
    .github/workflows/desplegar.yml:66:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/desplegar.yml:204:    runs-on: [self-hosted, despliegue]
    .github/workflows/generador.yml:39:# Runner de los jobs de prueba: VMs efímeras del Xeon (etiqueta xeon-ci, gratis; una VM limpia
    .github/workflows/generador.yml:40:# por job, sin red hacia la LAN ni Tailscale) si la variable de repositorio RUNNER_CI vale
    .github/workflows/generador.yml:41:# `xeon`; si no, `ubuntu-latest` de GitHub. Dependabot sigue esa misma regla (desde el 2-dic-2026, con el CI del
    .github/workflows/generador.yml:42:# Xeon apagado, ya no va al Xeon); las PR desde forks siguen yendo SIEMPRE a GitHub. Volver a GitHub es `gh variable delete RUNNER_CI`,
    .github/workflows/generador.yml:43:# sin tocar este archivo. Runbook y modelo de amenaza: en el Xeon,
    .github/workflows/generador.yml:44:# ~/Dev/scripts/ci-xeon/ y el runbook CI-RUNNERS-XEON.md del sistema de seguridad.
    .github/workflows/generador.yml:59:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/guardia-runner.yml:3:# Impide reintroducir un `runs-on` que elija runner según Dependabot (ver
    .github/workflows/guardia-runner.yml:4:# .github/scripts/guardia-runs-on.sh). Corre siempre en GitHub a propósito:
    .github/workflows/guardia-runner.yml:18:    runs-on: ubuntu-latest
    .github/workflows/guardia-runner.yml:25:        run: bash .github/scripts/guardia-runs-on.test.sh
    .github/workflows/guardia-runner.yml:26:      - name: Ningún runs-on elige runner según Dependabot
    .github/workflows/guardia-runner.yml:27:        run: bash .github/scripts/guardia-runs-on.sh . presets
    .github/workflows/imagen-base.yml:37:    # Mismo criterio de runner que el job de prueba del CI: VMs efímeras del Xeon si la variable
    .github/workflows/imagen-base.yml:38:    # de repositorio RUNNER_CI vale «xeon» (Dependabot sigue esa misma regla: desde el 2-dic-2026 ya no va al Xeon); las PR desde forks siguen yendo
    .github/workflows/imagen-base.yml:40:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/imagen-base.yml:50:      # escanear con Trivy) no cabe. Se borran SDK que este job no usa. En el Xeon no corre.
    .github/workflows/imagen-base.yml:77:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/imagen-base.yml:89:      # escanear con Trivy) no cabe. Se borran SDK que este job no usa. En el Xeon no corre.
    .github/workflows/imagen-base.yml:102:      # La VM efímera del Xeon no trae PHP, y el lector de digests (tools/dev/digests-bake.php)
    .github/workflows/limpieza-ghcr.yml:56:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/secretos.yml:34:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
```

Jobs de despliegue en runner propio que **NO se tocan** (viven en el VPS municipal): `desplegar.yml:desplegar`.

**Despliegue que se conserva:** `desplegar.yml:desplegar` (`[self-hosted, despliegue]`, «Instalar en el servidor de
despliegue»). NO se toca.

**Este repo es el scaffold: además de sus workflows, la plantilla
`presets/inertia-react/archivos/.github/workflows/consola.yml` (job `consola`, `:67-72`) lleva la misma expresión del
Xeon** y se copia a los sistemas generados. Pasa a `runs-on: ubuntu-latest` y su comentario (`:6x-71`) se reescribe sin
`RUNNER_CI` ni Xeon. Ningún otro archivo de `presets/` se toca.

**`.github/scripts/guardia-runs-on.sh` y `guardia-runs-on.test.sh`** (guardia: ningún `runs-on` elige runner según
dependabot) se CONSERVAN con su lógica intacta. Solo cambia texto:
- `guardia-runs-on.sh:6-8` y `:51`: comentarios/mensajes que citan el Xeon o `RUNNER_CI` se reescriben sin esas palabras
  (p. ej. `:51` → «guardia-runs-on: Dependabot debe correr en el mismo runner que el resto.»).
- `guardia-runs-on.test.sh`: en los ejemplos de workflow (`:30`, `:34`, `:43-44` y cualquier otro), `vars.RUNNER_CI ==
  'xeon'` pasa a `vars.RUNNER_PROPIO == 'si'` y `"xeon-ci"` a `"propio"`. Los resultados esperados de cada caso NO
  cambian (la guardia mira `dependabot`, no estas cadenas). Debe seguir imprimiendo «todos los casos pasan».

**Tests existentes que exigen el Xeon (se cambian en este mismo commit, y el commit lo dice):**
- `tests/Feature/ImagenBaseTest.php:285-286`: el comentario «Mismo criterio de runner que el resto del repo.» y
  `->and($yml)->toContain("vars.RUNNER_CI == 'xeon'")` pasan a
  `// Corre en un runner hospedado por GitHub, como el resto del repo.` y
  `->and($yml)->toContain('runs-on: ubuntu-latest')->and($yml)->not->toContain('RUNNER_CI')`.
- `tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php:114-131` (caso «elige runner con la misma expresión
  que ci.yml»): se conserva la comparación `consola.runs-on === ci.tests.runs-on` y el `timeout-minutes` 30; las dos
  líneas `->toContain("vars.RUNNER_CI == 'xeon'")` y `->toContain('github.event.pull_request.head.repo.full_name ==
  github.repository')` se reemplazan por `->toBe('ubuntu-latest')`, y el comentario de `:115-119` por: «La plantilla de
  la consola corre en el mismo runner que ci.yml: un runner hospedado por GitHub.» El nombre del caso no cambia.

En local no hay `vendor/` (sin `composer install`): estos Pest corren en el CI del PR. En local: comprobador, guardia,
su test y un `grep` sobre la plantilla.

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**: es quitar una rama de configuración en YAML (y, si corresponde, agregar un test de contrato).
No hay modelo de dominio.

## Tarea 1 — quitar el Xeon de los workflows

### Test — `tests/Unit/CiSinXeonTest.php` (archivo nuevo, contenido exacto)

```php
<?php

use Symfony\Component\Yaml\Yaml;

/*
 * El CI corre siempre en runners hospedados por GitHub (decisión de César, 4-dic-2026). Ningún
 * workflow puede volver a elegir un runner propio de pruebas —ni por una variable de repositorio ni
 * por el actor (dependabot)—: un PR mandado a un runner apagado se queda en cola y termina
 * cancelado. Los únicos runners propios permitidos son los de despliegue del VPS municipal.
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
            if (! array_key_exists('runs-on', $job) && isset($job['uses'])) {
                continue;
            }
            $runsOn = $job['runs-on'] ?? null;
            if ($runsOn === 'ubuntu-latest') {
                continue;
            }
            if (is_array($runsOn) && in_array('self-hosted', $runsOn, true)) {
                $propios[] = $clave;

                continue;
            }
            $otros[] = $clave.' => '.json_encode($runsOn);
        }
    }

    sort($propios);
    expect($otros)->toBe([]);
    expect($propios)->toBe(['desplegar.yml:desplegar']);
});
```

Este test corre en el CI del PR (en local no hay `vendor/` de este repo). En local, rojo y verde los da el comprobador
del arquitecto (`/home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py`), que aplica las mismas dos reglas a todo `.github/` y exige exactamente los jobs de despliegue
permitidos.

### Cambio

1. Toda línea `runs-on:` cuya expresión mencione `xeon` o `RUNNER_CI` pasa a `runs-on: ubuntu-latest` (misma sangría).
   Si un job usa una matriz u otra expresión de runner que solo existe para elegir el Xeon, queda `ubuntu-latest`.
2. Todo input `runner` de `workflow_dispatch` que solo sirve para elegir entre Xeon y GitHub desaparece (si el bloque
   `inputs:` queda vacío, se quita y queda `workflow_dispatch:` solo). Antes de quitarlo, comprobar con
   `git grep -n "inputs.runner" -- .github` que ningún paso lo use fuera de `runs-on`; si algún paso lo usa, `bloqueo.md`.
3. Comentarios: todo bloque de comentario que describe la elección de runner por `RUNNER_CI`/Xeon (o que cita
   `docs/CI-RUNNERS-XEON.md`) se reemplaza por UNA línea:
   `# Los jobs de prueba y de construcción corren en runners hospedados por GitHub (ubuntu-latest).`
   Cualquier otra mención suelta de «Xeon» o `RUNNER_CI` en `.github/` (comentarios, `name:`, `description:`) se
   reescribe sin esa palabra, conservando el sentido, o se borra si solo hablaba del Xeon.
4. Pasos que solo existen para el runner del Xeon (p. ej. un `if:` que pregunta por `runner.labels`/`RUNNER_CI`, o un
   paso de limpieza propio del runner efímero): si su condición queda siempre falsa en GitHub, se quita el paso; si
   queda siempre verdadera, se quita la condición. Ante la duda, `bloqueo.md`.
5. Los jobs de despliegue listados arriba quedan idénticos (su `runs-on` y sus pasos).
6. Nada fuera de `.github/` y `tests/Unit/CiSinXeonTest.php`, `tests/Feature/ImagenBaseTest.php`, `tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php`, `presets/inertia-react/archivos/.github/workflows/consola.yml`.

### Cierre de la tarea 1 (en este orden)

0. Rojo, una sola vez, antes de tocar nada:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh scaf-ci-sin-xeon 1 --rojo 'python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar'`
1. Aplicar el cambio y escribir el test.
2. Verificación de la tarea 1:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh scaf-ci-sin-xeon 1 'set -e; bash .github/scripts/guardia-runs-on.test.sh | tail -1 | grep -q "todos los casos pasan"; bash .github/scripts/guardia-runs-on.sh . presets; ! grep -niE "RUNNER_CI|xeon" presets/inertia-react/archivos/.github/workflows/consola.yml; grep -q "runs-on: ubuntu-latest" presets/inertia-react/archivos/.github/workflows/consola.yml; python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar; ! git grep -niE "RUNNER_CI|xeon" -- .github; for f in .github/workflows/*.yml; do timeout 90 "$HOME/.local/bin/actionlint" -shellcheck= -pyflakes= -ignore "label \"despliegue\" is unknown" "$f"; done; test -z "$(git diff --name-only ac529fcb80eff353961102a080ebea5012bf5239 -- . ":!.github" ":!tests/Unit/CiSinXeonTest.php" ":!tests/Feature/ImagenBaseTest.php" ":!tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php" ":!presets/inertia-react/archivos/.github/workflows/consola.yml")"'`
3. Commit: `git -c core.fsmonitor=false add -- tests/Unit/CiSinXeonTest.php` y luego `git -c core.fsmonitor=false commit --only -- .github tests/Unit/CiSinXeonTest.php tests/Feature/ImagenBaseTest.php tests/Generador/Nucleo/WorkflowDeConsolaInstalaVendorTest.php presets/inertia-react/archivos/.github/workflows/consola.yml`
   (mensaje en español con el porqué —los PR de dependabot quedaban en cola en un runner apagado y el Xeon deja de
   usarse—, sin atribución a IA). Si `git commit` falla por el sandbox (índice de solo lectura), no se insiste: se deja el
   árbol listo, se escribe `.superpowers/minimax/scaf-ci-sin-xeon/listo-tarea-1.txt` con las rutas y el arquitecto hace el commit.

## Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh scaf-ci-sin-xeon final 'set -e; python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . desplegar.yml:desplegar; ! git grep -niE "RUNNER_CI|xeon" -- .github'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh scaf-ci-sin-xeon final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh scaf-ci-sin-xeon final 'universal-pattern-detector --with-semgrep .'
```

En los escáneres, salida 1 = hallazgo alto: si está en un archivo de esta tarea se corrige; si es ajeno, `bloqueo.md`.

## Reintentos

El paso 0 se ejecuta una sola vez. Si ya hay un bloque `--rojo` de la tarea 1 en `verificacion.txt`, es un reintento: no
se repite, se corrige lo que observó la revisión y se sigue con la verificación y un commit nuevo (no `--amend`).

## Reglas

- Sin Docker, sin `composer install`/`npm`, sin `carga-segura` anidado ni `CARGA_MAX_*`.
- No tocar `.githooks`, `vendor/`, `.github/dependabot.yml` (salvo que mencione el Xeon), otros tests ni los jobs de
  despliegue. No editar `verificacion.txt`.
- No relajar aserciones de tests existentes. Commits locales, en español, sin atribución a IA. Sin push.

## Fuera de alcance

- Documentos que citan `RUNNER_CI` o el Xeon fuera de `.github/` (docs/, README, `.ai/`): otro carril.
- El valor de la variable `RUNNER_CI` del repo y de la organización (deja de leerse).
- Relanzar los PR de dependabot cancelados: lo hace el arquitecto después del merge.
- PR y merge a develop: a cargo del arquitecto. Sin release a main ni despliegue.

## Por qué se sella con ARQ_CRITICA_PLAN=0

Cambio mecánico pedido explícitamente por César vía Brain (quitar el Xeon del CI en ~20 repos), con un comprobador de
contrato cuyo rojo sobre la base el arquitecto comprobó. Se evita gastar Opus (último recurso) en criticar una
sustitución de líneas `runs-on`.

PLAN_LISTO
