Revisé todo el diff desde `578fe08` contra el plan sellado. No hay que cambiar nada.

**Tarea 1: guardia, su test y el workflow**
- `.github/scripts/guardia-runs-on.sh` y `.github/scripts/guardia-runs-on.test.sh` coinciden línea por línea con el contenido exacto del plan. Los dos son ejecutables (modo `100755`).
- `.github/workflows/guardia-runner.yml` también es idéntico. Tiene `permissions: contents: read`, `persist-credentials: false`, el checkout fijado por SHA y `runs-on: ubuntu-latest` fijo, como pide el plan.
- El commit `b032c2d` lleva solo esos tres archivos, con el mensaje que pide el plan y sin atribución a IA.
- El test prueba de verdad el comportamiento:
  - Casos que deben fallar: Dependabot en una línea, con `triggering_actor`, en un bloque `>-` partido en varias líneas, y dentro de una plantilla en un directorio extra.
  - Casos que deben pasar: menciones de Dependabot fuera de `runs-on` (en un `if:`, un comentario o un `run`) y un comentario después de `runs-on`.
  - Un repo sin workflows, que debe dar error.
- El rojo de la guardia quedó registrado antes del arreglo (`verificacion.txt:12-16`, salida 1 en `ci.yml:39` y `ci.yml:84`).

**Tarea 2: `ci.yml` y CHANGELOG**
- En `.github/workflows/ci.yml:39` y `.github/workflows/ci.yml:84` el reemplazo es exacto: `(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]')` pasa a `vars.RUNNER_CI == 'xeon'`. El resto de la expresión queda igual, incluida la condición que manda las PR de forks siempre a GitHub.
- El comentario de `ci.yml:29-30` ya no dice que Dependabot va al Xeon. Conserva la parte de los forks y cómo volver a GitHub (`gh variable delete RUNNER_CI`).
- `CHANGELOG.md` suma una línea en la sección sin publicar, bajo `### Arreglado`, con el estilo del archivo.
- El commit `9b4f77c` toca solo esos dos archivos.

**Verificaciones**

`verificacion.txt` trae todas las que pide el plan, y lo que muestra es consistente con el diff:
- Las 6 de la Tarea 2 salen 0, igual que los dos escáneres (red-team-fuzzer y universal-pattern-detector).
- Hay además evidencia del CI del PR #14 en verde, incluido el job `guardia`.
- Que la guardia revise «2 workflows» cuadra con los dos archivos que existen ahora: `ci.yml` y `guardia-runner.yml`.

**Seguridad y alcance**
- No hay secretos, ni inyección de expresiones en los `run:`, ni permisos de más.
- No se tocaron las condiciones `if:` que excluyen a Dependabot, ni `.github/dependabot.yml`, ni `.githooks/`, ni ningún archivo fuera de lo planificado.

La revisión anterior no tenía ítems pendientes, así que no hay nada repetido.

VEREDICTO: APROBADO
