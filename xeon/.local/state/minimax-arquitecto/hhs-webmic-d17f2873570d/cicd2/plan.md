# Plan cicd2: el CI corre solo en el Xeon y con menos carga

## Diagnóstico

- `.github/workflows/ci.yml:6` dispara push en `[main, develop, 'feature/**']`; con PR abierta, una rama
  `feature/**` dispara push y `pull_request` a la vez (16 jobs). La instancia personal del CI del Xeon tiene un
  solo slot (`journalctl --user -u ci-xeon-despachador-personal`: `slots=6 … primer_slot=6`).
- `.github/workflows/ci.yml:32,72,98,119,141` (y el resto de jobs): `runs-on` cae a `'ubuntu-latest'` si
  `RUNNER_CI != 'xeon'` o si la PR viene de un fork. Regla de César (22-nov): todo CI/CD corre en el Xeon; nada
  de runners de GitHub nuevos.
- `scripts/tests/ci_workflow.bats:55-56` y `:75-80` fijan hoy el comportamiento anterior; se ajustan aquí.

## Patrones de diseño (Refactoring Guru)

- ¿La solución amerita un patrón de diseño? **No**: es un cambio de configuración de un workflow, sin lógica.

## Tarea 1

Archivos: `.github/workflows/ci.yml`, `scripts/tests/ci_workflow.bats`.

Cambios exactos en `ci.yml`:
1. Línea `branches: [main, develop, 'feature/**']` → `branches: [main, develop]`. `pull_request:` y
   `workflow_dispatch:` se mantienen.
2. En **todos** los jobs, `runs-on:` pasa a la línea exacta `    runs-on: [self-hosted, xeon-ci]`, y cada job
   (incluido `gate`) gana, justo antes de `runs-on`, la línea exacta
   `    if: github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository`.
   En `gate`, que ya tiene un `if:` con `!cancelled()`, se combinan en una sola línea:
   `    if: ${{ !cancelled() && (github.event_name != 'pull_request' || github.event.pull_request.head.repo.full_name == github.repository) }}`.
3. El comentario de cabecera sobre el runner se reescribe: «Runner: solo las VMs efímeras del Xeon (etiqueta
   xeon-ci). Nunca runners de GitHub. Una PR desde un fork no corre: el código ajeno no entra al runner
   propio.» Ninguna aparición de `ubuntu-latest` queda en el archivo.

Tests: en `scripts/tests/ci_workflow.bats`, reemplazar el test de la línea 55 y el de la línea 75 por estos
(el resto del archivo no cambia):

```bash
@test "se dispara con push solo a main y develop, y con pull_request" {
  grep -qF "branches: [main, develop]" "$WF"
  ! grep -qF "feature/**" "$WF"
  grep -qE '^  pull_request:' "$WF"
}

@test "cada job tiene timeout-minutes, corre solo en el Xeon y salta las PR de forks" {
  n="$(grep -cE '^  [a-z][a-z0-9_-]*:$' <(sed -n '/^jobs:/,$p' "$WF"))"
  [ "$(grep -cE '^    timeout-minutes: [0-9]+' "$WF")" -eq "$n" ]
  [ "$(grep -cxF '    runs-on: [self-hosted, xeon-ci]' "$WF")" -eq "$n" ]
  [ "$(grep -cF "github.event.pull_request.head.repo.full_name == github.repository" "$WF")" -eq "$n" ]
  ! grep -q 'ubuntu-latest' "$WF"
  ! grep -q 'RUNNER_CI' "$WF"
}
```

Si el conteo `n` de jobs del test original usaba otra expresión, conservar la del original y solo cambiar
las aserciones. Verificación:

- Rojo: `bash $S/verificar.sh cicd2 1 --rojo 'bats scripts/tests/ci_workflow.bats'` (antes de tocar ci.yml).
- Verde: `bash $S/verificar.sh cicd2 1 'bats scripts/tests && actionlint .github/workflows/ci.yml && shellcheck scripts/*.sh'`
  → salida 0.

Criterios: cero `ubuntu-latest` y cero `RUNNER_CI` en el workflow; todos los jobs con el `runs-on` fijo y el
`if` de forks; `actionlint` limpio; la suite bats completa en verde.

## Verificación final

- `bash $S/verificar.sh cicd2 final 'bats scripts/tests && actionlint .github/workflows/ci.yml && shellcheck scripts/*.sh'`
- `bash $S/verificar.sh cicd2 final 'red-team-fuzzer .'`
- `bash $S/verificar.sh cicd2 final 'universal-pattern-detector --with-semgrep .'`

Commit: `git commit --only -- .github/workflows/ci.yml scripts/tests/ci_workflow.bats` con mensaje en español,
sin atribución a IA.

## Fuera de alcance

- Cambiar los jobs, las acciones fijadas o el CD.
- La variable de repo `RUNNER_CI` (sigue en `xeon`; el workflow ya no la lee).

PLAN_LISTO
