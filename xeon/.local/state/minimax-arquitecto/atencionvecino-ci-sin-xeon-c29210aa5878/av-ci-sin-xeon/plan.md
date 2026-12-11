# av-ci-sin-xeon — el CI de atencionvecino corre siempre en runners de GitHub

Base: `daa63dd5f96c75499b0a75f6520284967422be34` (rama `ci/sin-xeon`).

## Diagnóstico

El CI/CD del Xeon está apagado desde el 2-dic-2026 y César decidió el 4-dic que el Xeon deja de usarse. Los workflows de
este repo todavía pueden elegir un runner del Xeon (`self-hosted` + `xeon-ci`) según `vars.RUNNER_CI`, un input `runner`
o el actor `dependabot[bot]`: un PR enviado a ese runner apagado queda en cola y termina cancelado. Además, comentarios
y descripciones citan el Xeon o `RUNNER_CI`.

Líneas de `.github/` con `RUNNER_CI`, `xeon` o `runs-on` sobre la base (salida de `git grep -niE "RUNNER_CI|xeon|runs-on" -- .github`):

```
    .github/workflows/ci.yml:32:# del Xeon) no necesita más que leer el código.
    .github/workflows/ci.yml:36:# Runner de los jobs de prueba: VMs efímeras del Xeon (etiqueta xeon-ci, gratis; una VM limpia
    .github/workflows/ci.yml:37:# por job, sin red hacia la LAN ni Tailscale) si la variable de repositorio RUNNER_CI vale
    .github/workflows/ci.yml:38:# `xeon`; si no, `ubuntu-latest` de GitHub. Dependabot va a GitHub como todos los demás: con el
    .github/workflows/ci.yml:39:# Xeon apagado sus PR se quedarían en la cola del runner autoalojado para siempre. Las PR desde
    .github/workflows/ci.yml:40:# forks siguen yendo SIEMPRE a GitHub. Volver a GitHub es `gh variable delete RUNNER_CI`,
    .github/workflows/ci.yml:42:# docs/CI-RUNNERS-XEON.md.
    .github/workflows/ci.yml:46:    runs-on: ${{ (vars.RUNNER_CI == 'xeon') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/ci.yml:177:    runs-on: ${{ (vars.RUNNER_CI == 'xeon') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/ci.yml:222:    # runner del Xeon y `ubuntu-latest` ya traen. Si el job falla, el CI queda
    .github/workflows/ci.yml:224:    runs-on: ${{ (vars.RUNNER_CI == 'xeon') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/ci.yml:230:      # El runner del Xeon es una VM efímera: puede que no traiga las dos
    .github/workflows/ci.yml:231:      # herramientas. Se instalan SOLO si faltan (en el runner del Xeon ya
    .github/workflows/imagen.yml:47:# Runner de los jobs de prueba: VMs efímeras del Xeon (etiqueta xeon-ci, gratis; una VM limpia
    .github/workflows/imagen.yml:48:# por job, sin red hacia la LAN ni Tailscale) si la variable de repositorio RUNNER_CI vale
    .github/workflows/imagen.yml:49:# `xeon`; si no, `ubuntu-latest` de GitHub. Este job publica con `packages: write`: Dependabot
    .github/workflows/imagen.yml:50:# nunca llega acá (lo corta el `if`) y su rama del `runs-on` se quitó. Volver a GitHub es `gh variable delete RUNNER_CI`,
    .github/workflows/imagen.yml:52:# docs/CI-RUNNERS-XEON.md.
    .github/workflows/imagen.yml:63:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/imagen.yml:215:    runs-on: [self-hosted, municipal]
    .github/workflows/limpieza-ghcr.yml:49:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/secretos.yml:34:    runs-on: ${{ (vars.RUNNER_CI == 'xeon') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
```

Jobs de despliegue en runner propio que **NO se tocan** (viven en el VPS municipal): `imagen.yml:desplegar`.

**Despliegue que se conserva:** `imagen.yml:desplegar` (`[self-hosted, municipal]`, VPS). NO se toca.

**Paso «Instalar shellcheck y bats» (`ci.yml:230-240`):** se CONSERVA tal cual (en `ubuntu-latest` bats no viene de
fábrica: el paso instala lo que falte). Solo su comentario de `:230-232` se reescribe sin el Xeon, p. ej.
«El runner puede no traer las dos herramientas: se instalan SOLO si faltan.» Lo mismo para el comentario de `:222`
(«que el runner del Xeon y `ubuntu-latest` ya traen» → «que `ubuntu-latest` ya trae»).

Tests existentes: `tests/Unit/DespliegueTrasCiTest.php:109` e `ImagenOrganizacionTest.php:659` exigen que ningún
`runs-on` mencione dependabot: siguen valiendo y no se tocan.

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
    expect($propios)->toBe(['imagen.yml:desplegar']);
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
6. Nada fuera de `.github/` y `tests/Unit/CiSinXeonTest.php`.

### Cierre de la tarea 1 (en este orden)

0. Rojo, una sola vez, antes de tocar nada:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon 1 --rojo 'python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . imagen.yml:desplegar'`
1. Aplicar el cambio y escribir el test.
2. Verificación de la tarea 1:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon 1 'set -e; python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . imagen.yml:desplegar; ! git grep -niE "RUNNER_CI|xeon" -- .github; for f in .github/workflows/*.yml; do timeout 90 "$HOME/.local/bin/actionlint" -shellcheck= -pyflakes= -ignore "label \"municipal\" is unknown" "$f"; done; test -z "$(git diff --name-only daa63dd5f96c75499b0a75f6520284967422be34 -- . ":!.github" ":!tests/Unit/CiSinXeonTest.php")"'`
3. Commit: `git -c core.fsmonitor=false add -- tests/Unit/CiSinXeonTest.php` y luego `git -c core.fsmonitor=false commit --only -- .github tests/Unit/CiSinXeonTest.php`
   (mensaje en español con el porqué —los PR de dependabot quedaban en cola en un runner apagado y el Xeon deja de
   usarse—, sin atribución a IA). Si `git commit` falla por el sandbox (índice de solo lectura), no se insiste: se deja el
   árbol listo, se escribe `.superpowers/minimax/av-ci-sin-xeon/listo-tarea-1.txt` con las rutas y el arquitecto hace el commit.

## Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon final 'set -e; python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . imagen.yml:desplegar; ! git grep -niE "RUNNER_CI|xeon" -- .github'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh av-ci-sin-xeon final 'universal-pattern-detector --with-semgrep .'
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
