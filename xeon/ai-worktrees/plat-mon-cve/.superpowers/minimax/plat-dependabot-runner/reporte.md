# plat-dependabot-runner — informe de construcción

**Rama:** `bugfix/dependabot-runner-github` · **Base:** `origin/develop` `5c91a0b`
**Commit:** `8df51f0` — *fix(ci): Dependabot deja de apuntar al runner apagado del Xeon*

## Qué se hizo (Tarea 1)

Se sacó la cláusula `|| github.actor == 'dependabot[bot]'` de las 7 líneas
`runs-on:` (6 en `.github/workflows/ci.yml`, 1 en `.github/workflows/secretos.yml`).
El resto de cada expresión quedó idéntico byte a byte:
`git diff origin/develop -- .github/workflows` muestra **exactamente 7 líneas `-`
y 7 líneas `+`**.

Se creó `deploy/tests/dependabot-runner.bats` (bats puro: sin Docker, sin red,
solo lectura del repo; lo único que escribe es un fixture temporal). Casos:

1. Ninguna línea `runs-on:` de `.github/workflows/*.yml` menciona `dependabot`.
2. `ci.yml` tiene 6 y `secretos.yml` 1 líneas `runs-on:` con la expresión exacta
   `(vars.RUNNER_CI == 'xeon') && …` (cuenta con `grep -cF`, cadena fija).
3. Las guardas de publicación siguen ahí: `github.actor != 'dependabot[bot]'` en
   `imagen-monitoreo.yml`, y `workflow_run.actor.login != 'dependabot[bot]'` en
   `imagen-escaneo-archivos.yml` e `imagen-registro-accesos.yml`.
4. Los mensajes de fallo solo dicen `archivo:línea` (`:0` cuando no hay línea
   concreta): nunca imprimen el contenido de un workflow. El caso 4 lo
   comprueba con un fixture que lleva un marcador único.

## Verificación (todo en `verificacion.txt`)

| Verificación | Resultado |
|---|---|
| Tarea 1 en rojo (test antes del código) | exit=1 — falla por los casos 1 y 2 |
| Tarea 1 en verde | exit=0 — 4/4 casos, shellcheck limpio |
| `red-team-fuzzer .` | exit=0 — 0 ALTO, 0 MEDIO |
| `universal-pattern-detector --with-semgrep .` | exit=0 — 0 hallazgos |
| `universal-pattern-detector .` | exit=0 — 0 hallazgos |
| Suite completa `bats deploy/tests/` | 66/66 en verde |

## Lo que queda para el arquitecto

Push, PR a `develop` y merge con `ci-github.sh` + `--match-head-commit`
(si lo incluye el flujo del plan). **No se hizo push**: el plan prohíbe el push
al constructor y deja esa parte al arquitecto.

## Aviso de coordinación (no bloquea este PR)

La rama `ci/sin-xeon` (commit `2ed0be4`, la decisión de César del 4-dic: el CI
de la plataforma corre siempre en runners de GitHub) ya deja **todos** los
`runs-on:` en `ubuntu-latest` y borra `RUNNER_CI` de los workflows. Los dos
cambios van en la misma dirección, pero:

- Si `ci/sin-xeon` entra a `develop` **antes** que este PR, este PR hay que
  rebasarlo: el caso 2 de `dependabot-runner.bats` busca la expresión con
  `vars.RUNNER_CI == 'xeon'`, que ahí ya no existe.
- Si este PR entra **antes**, `ci/sin-xeon` hay que rebasarlo: el conflicto de
  texto queda en las mismas 7 líneas de `ci.yml` y `secretos.yml`, y
  `ci-sin-xeon.bats` falla mientras quede un `RUNNER_CI` en los workflows.

Este PR no empeora ninguno de los dos estados: en `develop` los dos candados
fallan hoy y siguen fallando igual después de este cambio.

## Observación (fuera de alcance, no se tocó)

El comentario de `ci.yml:35` sigue diciendo «Dependabot también va al Xeon»,
que ya no es cierto. El plan exige que el diff de `.github/workflows` tenga
exactamente 7 líneas `-` y 7 `+`, así que no se tocó esa línea. Se corrige en
el carril `ci/sin-xeon`, que elimina el párrafo entero.
