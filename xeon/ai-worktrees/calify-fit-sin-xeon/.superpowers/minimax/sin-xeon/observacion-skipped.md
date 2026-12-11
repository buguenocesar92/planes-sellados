# Bloqueo: «CI listo» acepta `skipped` y queda fail-open

Detectado al terminar la construcción de `sin-xeon` (2026-12-04), por el revisor automático de seguridad sobre
`.github/workflows/ci.yml`. **No se cambió el código**: el comportamiento está fijado por un criterio de aceptación
del plan sellado (test 7) y endurecerlo exige decisión del arquitecto. Detalle abajo.

## Qué pasa

`ci.yml`, job `ci-listo` (el único check que exige el ruleset de la organización):

```yaml
  ci-listo:
    name: CI listo
    if: always()
    needs: [build]
    ...
        run: |
          for r in $RESULTADOS; do
            case "$r" in
              success|skipped) ;;      # <-- skipped cuenta como válido
              *) echo "::error::un job de CI terminó en $r"; exit 1 ;;
            esac
          done
```

Si `build` termina en `skipped`, `ci-listo` corre igual (por `if: always()`), ve `RESULTADOS="skipped"`, sale 0 y el
check «CI listo» queda en **verde** sin que se haya corrido ni el check, ni vitest, ni el build.

## Evidencia

1. **Doc oficial de GitHub** (branch protection): «Required status checks must have a successful, **skipped**, or
   **neutral** status before collaborators can make changes to a protected branch.» O sea, un required check en
   `skipped` cuenta como aprobado: el ruleset no frena nada.
2. **Doc oficial de GitHub** (workflow syntax): «If a job fails or is skipped, all jobs that need it are skipped unless
   the jobs use a conditional expression that causes the job to continue», y `always()` «always runs after job1 and job2
   have completed, regardless of whether they were successful». El gate corre justamente en ese caso.
3. **Simulación local** (workflow temporal con `build: if: false` y el `case` del plan, ejecutado con
   `RESULTADOS="skipped"`): el gate termina con **exit 0**. Es el mismo `case` que el test 7 del plan ya fija en verde
   (`bats --tap tests/ci/ci-sin-xeon.bats` → `ok 7 el paso de «CI listo» pasa con success y skipped`).

## Explotabilidad hoy

**No es explotable con el workflow actual**: `build` no tiene `if`, ni `needs`, ni matriz, así que no puede terminar en
`skipped`; sus resultados son `success` o `failure`. La debilidad es **estructural**, y se activa con un cambio
razonable y revisable:

- Si alguien añade un `if` a `build` (lo habitual: «no correr el CI en PRs de fork», `if: github.event.pull_request.head.repo.full_name == github.repository`,
  o una ventana de mantenimiento), el gate se vuelve fail-open **en silencio**: `build` skipped → «CI listo» verde →
  el ruleset acepta un merge sin CI.
- Ese cambio es mucho menos visible para un revisor que editar el gate, que es justo lo que el gate debería impedir:
  hoy el candado solo protege del editor del workflow, no del editor del job que vigila.

El hook propose además no dejar el job agregado susceptible de omitirse; con `if: always()` esa parte ya está cubierta.

## Corrección propuesta (para el arquitecto)

Endurecer el `case` a solo `success` y **cambiar el test 7 del plan**, que hoy exige que `skipped` pase:

```yaml
          for r in $RESULTADOS; do
            case "$r" in
              success) ;;
              *) echo "::error::un job de CI terminó en $r"; exit 1 ;;
            esac
          done
```

Consecuencias a decidir:

1. `tests/ci/ci-sin-xeon.bats`, test 7 («el paso de «CI listo» pasa con success y skipped»): pasaría a exigir que
   `skipped` **falle**. Es un cambio de criterio de aceptación, no una corrección de un test.
2. Si `build` puede quedar legítimamente `skipped` en algún evento (hoy no puede), la alternativa es tratar
   `skipped` como válido solo cuando el evento lo justify, por ejemplo comparando `github.event_name` o exigiendo que
   el job omitido sea el esperado.

## Qué no se hizo y por qué

- **No se endureció el `case`**: el plan sellado fija el bloque literal y su test 7 (`success|skipped` → exit 0).
  Cambiarlo sin replanificar rompe un criterio de aceptación y deja el código fuera de lo aprobado.
- **No se tocó el plan** (`plan.md`) ni los archivos de `revision-*.md`, por la misma razón y por las restricciones del
  constructor.
- Todo lo demás del plan quedó construido y verificado en verde (2 commits: `ebe75b8`, `7f0622c`; 16 verificaciones en
  `verificacion.txt`, con `red-team-fuzzer` y `universal-pattern-detector --with-semgrep` sin hallazgos).

## Lo que falta para cerrar

Decisión del arquitecto sobre el punto 1 o 2 de arriba y, si se endurece, un replan mínimo que actualice el test 7.
