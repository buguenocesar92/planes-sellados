# plat-ci-sin-xeon — el CI de plataforma-graneros corre siempre en runners de GitHub

Base: `5c91a0bb31d1ff4a4d605a247856620440ab9764` (rama `ci/sin-xeon`).

## Diagnóstico

El CI/CD del Xeon está apagado desde el 2-dic-2026 y César decidió el 4-dic que el Xeon deja de usarse. Los workflows de
este repo todavía pueden elegir un runner del Xeon (`self-hosted` + `xeon-ci`) según `vars.RUNNER_CI`, un input `runner`
o el actor `dependabot[bot]`: un PR enviado a ese runner apagado queda en cola y termina cancelado. Además, comentarios
y descripciones citan el Xeon o `RUNNER_CI`.

Líneas de `.github/` con `RUNNER_CI`, `xeon` o `runs-on` sobre la base (salida de `git grep -niE "RUNNER_CI|xeon|runs-on" -- .github`):

```
    .github/workflows/ci.yml:33:# Runner de los jobs de prueba: VMs efímeras del Xeon (etiqueta xeon-ci, gratis; una VM limpia
    .github/workflows/ci.yml:34:# por job, sin red hacia la LAN ni Tailscale) si la variable de repositorio RUNNER_CI vale
    .github/workflows/ci.yml:35:# `xeon`; si no, `ubuntu-latest` de GitHub. Dependabot también va al Xeon (VM efímera sin LAN ni Tailscale y sin
    .github/workflows/ci.yml:36:# secretos de Actions); las PR desde forks siguen yendo SIEMPRE a GitHub. Volver a GitHub es `gh variable delete RUNNER_CI`,
    .github/workflows/ci.yml:38:# docs/CI-RUNNERS-XEON.md.
    .github/workflows/ci.yml:49:    runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]')
    .github/workflows/ci.yml:87:    runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]')
    .github/workflows/ci.yml:199:    runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]'
    .github/workflows/ci.yml:301:    runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]'
    .github/workflows/ci.yml:325:    runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]'
    .github/workflows/ci.yml:347:    runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]'
    .github/workflows/imagen-escaneo-archivos.yml:48:# Runner del build: VMs efímeras del Xeon (etiqueta xeon-ci, gratis; una VM limpia
    .github/workflows/imagen-escaneo-archivos.yml:50:# RUNNER_CI vale `xeon`; si no, `ubuntu-latest` de GitHub. A diferencia del CI acá
    .github/workflows/imagen-escaneo-archivos.yml:53:# `gh variable delete RUNNER_CI`. Runbook: seguridad-graneros, docs/CI-RUNNERS-XEON.md.
    .github/workflows/imagen-escaneo-archivos.yml:68:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/imagen-escaneo-archivos.yml:146:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/imagen-escaneo-archivos.yml:289:    runs-on: [self-hosted, escaneo]
    .github/workflows/imagen-monitoreo.yml:51:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/imagen-monitoreo.yml:186:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/imagen-monitoreo.yml:235:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/imagen-registro-accesos.yml:47:# Runner del build: VMs efímeras del Xeon (etiqueta xeon-ci, gratis; una VM limpia
    .github/workflows/imagen-registro-accesos.yml:49:# RUNNER_CI vale `xeon`; si no, `ubuntu-latest` de GitHub. A diferencia del CI acá
    .github/workflows/imagen-registro-accesos.yml:52:# `gh variable delete RUNNER_CI`. Runbook: seguridad-graneros, docs/CI-RUNNERS-XEON.md.
    .github/workflows/imagen-registro-accesos.yml:67:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/imagen-registro-accesos.yml:145:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/imagen-registro-accesos.yml:287:    runs-on: [self-hosted, accesos]
    .github/workflows/limpieza-ghcr.yml:49:    runs-on: ${{ vars.RUNNER_CI == 'xeon' && fromJSON('["self-hosted","xeon-ci"]') || 'ubuntu-latest' }}
    .github/workflows/secretos.yml:35:    # Mismo runner que el resto del CI (vars.RUNNER_CI), como ya hacía el job en ci.yml.
    .github/workflows/secretos.yml:36:    runs-on: ${{ (vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]') && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) && fromJSON('["self-hosted","xeon-
```

Jobs de despliegue en runner propio que **NO se tocan** (viven en el VPS municipal): `imagen-escaneo-archivos.yml:desplegar`, `imagen-registro-accesos.yml:desplegar`.

**Runners propios de despliegue que se conservan:** `imagen-escaneo-archivos.yml:desplegar` (`[self-hosted, escaneo]`,
«Instalar en la isla app-escaneo», `environment: produccion`) e `imagen-registro-accesos.yml:desplegar`
(`[self-hosted, accesos]`, «Instalar en la isla app-accesos», `environment: produccion`). Viven en el VPS: NO se tocan.

`imagen-monitoreo.yml:51` (`construir`) usa una variante con la cláusula de fork: también pasa a `ubuntu-latest`.
`secretos.yml:35` es un comentario sobre `vars.RUNNER_CI`: se reescribe sin esa palabra (o se borra).

### Test de candado — `deploy/tests/ci-sin-xeon.bats` (archivo nuevo, contenido exacto)

Este repo no tiene Pest en la raíz; sus candados de workflows son bats en `deploy/tests/` y el CI los corre con
`make deploy-test` (imagen `bats/bats`, sin python ni jq): el test usa solo `grep`.

```bash
#!/usr/bin/env bats
#
# El CI corre siempre en runners hospedados por GitHub (decisión de César,
# 4-dic-2026). Ningún workflow puede volver a elegir el runner del Xeon —ni por
# la variable RUNNER_CI ni por el actor dependabot—: un PR mandado a un runner
# apagado se queda en cola y termina cancelado. Los únicos runners propios
# permitidos son los de despliegue de las islas del VPS (escaneo y accesos).

setup() {
  RAIZ="$(cd "${BATS_TEST_DIRNAME}/../.." && pwd)"
  WF="$RAIZ/.github/workflows"
}

@test "ningún workflow menciona RUNNER_CI ni el Xeon" {
  run grep -rniE 'RUNNER_CI|xeon' "$WF"
  [ "$status" -eq 1 ]
  [ -z "$output" ]
}

@test "todo runs-on es ubuntu-latest salvo el despliegue en las islas del VPS" {
  run bash -c "grep -rhE '^[[:space:]]*runs-on:' '$WF' | sed -E 's/^[[:space:]]+//' | grep -vxF 'runs-on: ubuntu-latest' | sort"
  [ "$status" -eq 0 ]
  [ "$output" = "runs-on: [self-hosted, accesos]
runs-on: [self-hosted, escaneo]" ]
}

@test "los runners de las islas son exactamente los jobs desplegar" {
  run bash -c "cd '$WF' && grep -lE '^[[:space:]]*runs-on: \[self-hosted' *.yml | sort"
  [ "$status" -eq 0 ]
  [ "$output" = "imagen-escaneo-archivos.yml
imagen-registro-accesos.yml" ]
}
```

En local se corre con `bats deploy/tests/ci-sin-xeon.bats` (bats instalado en el host; sin Docker). Sobre la base, los
casos 1 y 2 fallan (rojo).

## Patrones de diseño (Refactoring Guru)

¿Amerita un patrón? **No**: es quitar una rama de configuración en YAML (y, si corresponde, agregar un test de contrato).
No hay modelo de dominio.

## Tarea 1 — quitar el Xeon de los workflows

### Test

El test de candado es `deploy/tests/ci-sin-xeon.bats` (ver Diagnóstico, contenido exacto). Rojo y verde locales los da el comprobador del
arquitecto (`/home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py`), que exige que ninguna línea de `.github/` mencione `RUNNER_CI|xeon`, que todo job corra en
`ubuntu-latest` y que los únicos runners propios sean exactamente los de despliegue permitidos.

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
6. Nada fuera de `.github/`, `deploy/tests/ci-sin-xeon.bats`.

### Cierre de la tarea 1 (en este orden)

0. Rojo, una sola vez: primero escribir `deploy/tests/ci-sin-xeon.bats` (sin tocar aún los workflows) y luego:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-ci-sin-xeon 1 --rojo 'bats deploy/tests/ci-sin-xeon.bats && python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . imagen-escaneo-archivos.yml:desplegar imagen-registro-accesos.yml:desplegar'`
1. Aplicar el cambio en los workflows.
2. Verificación de la tarea 1:
   `bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-ci-sin-xeon 1 'set -e; bats deploy/tests/ci-sin-xeon.bats deploy/tests/limpieza-ghcr-dueno.bats deploy/tests/vigencia-imagenes.bats deploy/tests/imagen-en-minusculas.bats deploy/tests/monitoreo.bats; python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . imagen-escaneo-archivos.yml:desplegar imagen-registro-accesos.yml:desplegar; ! git grep -niE "RUNNER_CI|xeon" -- .github; for f in .github/workflows/*.yml; do timeout 90 "$HOME/.local/bin/actionlint" -shellcheck= -pyflakes= -ignore "label \"escaneo\" is unknown" -ignore "label \"accesos\" is unknown" "$f"; done; test -z "$(git diff --name-only 5c91a0bb31d1ff4a4d605a247856620440ab9764 -- . ":!.github" ":!deploy/tests/ci-sin-xeon.bats")"'`
3. Commit: `git -c core.fsmonitor=false add -- deploy/tests/ci-sin-xeon.bats` y luego `git -c core.fsmonitor=false commit --only -- .github deploy/tests/ci-sin-xeon.bats`
   (mensaje en español con el porqué —los PR de dependabot quedaban en cola en un runner apagado y el Xeon deja de
   usarse—, sin atribución a IA). Si `git commit` falla por el sandbox (índice de solo lectura), no se insiste: se deja el
   árbol listo, se escribe `.superpowers/minimax/plat-ci-sin-xeon/listo-tarea-1.txt` con las rutas y el arquitecto hace el commit.

## Verificación final

```
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-ci-sin-xeon final 'set -e; bats deploy/tests/ci-sin-xeon.bats; python3 /home/cesar/.local/share/sin-xeon/comprobar-sin-xeon.py . imagen-escaneo-archivos.yml:desplegar imagen-registro-accesos.yml:desplegar; ! git grep -niE "RUNNER_CI|xeon" -- .github'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-ci-sin-xeon final 'red-team-fuzzer .'
bash /home/cesar/.claude/skills/minimax-con-arquitecto-claude/scripts/verificar.sh plat-ci-sin-xeon final 'universal-pattern-detector --with-semgrep .'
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
