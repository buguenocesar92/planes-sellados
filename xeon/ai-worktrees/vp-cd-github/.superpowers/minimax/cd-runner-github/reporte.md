# Reporte de construcción — cd-runner-github

Constructor (MiniMax). Plan sellado: `.superpowers/minimax/cd-runner-github/plan.md`.
Evidencia: `verificacion.txt` (código de salida real de cada comando).

## Qué se hizo

**Tarea 1 — el job `deploy` corre en `ubuntu-latest`.**
`.github/workflows/ci-cd.yml`: `runs-on: ubuntu-latest` (literal, sin expresión) en el job
`deploy`. Se conservan sin cambios el `if:` (`workflow_dispatch` + `refs/heads/main` +
`DEPLOY_FIREBASE`), `environment: production`, el grupo de concurrencia con
`cancel-in-progress: false`, el primer paso «Verificar que el workflow que se ejecuta viene
de main», el `umask 077` y el paso «Borrar credencial temporal» con `if: always()`.
Comentarios reescritos: la cabecera de la política de runners, el del `runs-on` del deploy y
el del borrado de la credencial (ya no dice «self-hosted»).

**Tarea 2 — los workflows manuales salen del Xeon.**
`backfill-grilla.yml`, `backfill-tenant.yml` y `diagnostico-cuentas.yml` pasan a
`runs-on: ubuntu-latest`, conservando `environment: production`, el `on: workflow_dispatch`,
el guard de `GITHUB_WORKFLOW_REF`, la autorización del owner y el manejo de la credencial.
`.github/actionlint.yaml`: fuera las etiquetas `munigraneros` y `despliegue` (y sus líneas
de comentario), con una línea nueva que dice que el despliegue y los workflows manuales
corren en `ubuntu-latest` desde 2026-12-02.

**Tarea 3 — documentación.**
`docs/ci-y-despliegue.md`: el deploy en `ubuntu-latest` en la intro de la sección 1, en la
tabla «Dónde corre cada job» y en la sección 10; el runner `munigraneros` queda **retirado**
del uso y el residual 4 se cierra cuando dev-1f lo desregistre (hasta entonces sigue
registrado pero SIN JOBS). `docs/bitacora.md`: entrada del 2026-12-02 «El despliegue y los
workflows manuales salen del Xeon» (motivo: orden de César; sin datos ni secretos).
`CHANGELOG.md`: línea en la sección sin publicar («Pruebas y CI»).

## Huecos del plan que hubo que resolver (no invalidan el plan)

El plan inventarió los tests que fijan el runner viejo, pero se le quedaron cuatro
aserciones que también morían con el cambio. Se adaptaron en el sentido del plan (el
deploy al runner hospedado, `munigraneros` como runner retirado):

| Archivo:línea | Qué decía | Qué dice ahora |
|---|---|---|
| `app/tests/unit/ciPoliticaRunners.test.js:453` (fixture «una suite movida a munigraneros») | `jobsQueCorrenEn(mut, "munigraneros")` → `[s, "deploy"]` | → `[s]`: el deploy ya no usa esa etiqueta |
| `app/tests/unit/ciPoliticaRunners.test.js:674` (describe «CI en las VMs efímeras del Xeon») | `runs-on` del deploy = `[self-hosted, munigraneros]` | → `ubuntu-latest` |
| `app/tests/unit/ciPoliticaRunners.test.js:592,601,615,643` (coherencia de la documentación) | el deploy en `[self-hosted, munigraneros]` y la fila vieja de la tabla | → `ubuntu-latest` y la fila nueva |
| `app/tests/unit/diagnosticoCuentasWorkflow.test.js:37` | `runs-on: [self-hosted, munigraneros]` | → `runs-on: ubuntu-latest` + `not.toContain("munigraneros")` (el plan citaba el workflow `diagnostico-cuentas.yml` pero no nombraba su test) |

## Verificación

- Tarea 1: rojo (7 fallos) antes del YAML → verde (69 pruebas) después.
- Tarea 2: rojo (9 fallos) antes de los workflows → verde (18 + 5 pruebas) después.
- Tarea 3: rojo (3 fallos de documentación) antes del doc → verde (87 pruebas) después.
- Final: los 5 archivos del plan en verde (87 pruebas), más los 14 unitarios que tocan
  workflows o documentación (`diagnosticoCuentasWorkflow`, `ci.test`, `documentacionDespliegue`,
  `bitacoraDespliegue`, …) en verde (103 + 5).
- Escáneres: `red-team-fuzzer .` → 0 ALTO, 0 MEDIO (exit 0);
  `universal-pattern-detector --with-semgrep .` → 0 hallazgos (exit 0).
- `comprobar-entrega.sh` → 0 (sin motivos).
- `git diff --stat graneros/develop`: 14 archivos, todos los del plan más
  `app/tests/unit/diagnosticoCuentasWorkflow.test.js` (el hueco de arriba).

## Ronda de corrección (revision-1)

La revisión pidió un solo cambio: faltaba registrar en `verificacion.txt` la verificación final
que exige el plan, `git diff --stat graneros/develop`. Quedó anexada con su salida y su código de
salida real (`exit=0`), más una comprobación estricta de que la lista de archivos del diff es
exactamente la de los 14 archivos permitidos (comparación con `diff`, `exit=0`). No hubo cambios
de código en esta ronda: el diff contra `graneros/develop` sigue siendo el mismo de arriba.

## Fuera de alcance (no tocado)

Quitar `xeon-ci` de la expresión `RUNS_ON_CI`; desregistrar el runner `munigraneros` (lo
hace dev-1f); mover secretos al environment `production`; suites, `build` y app.

Sin push: el plan lo pide así («Sin push») y la publicación va después de la revisión.
