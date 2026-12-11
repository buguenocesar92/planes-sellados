Revisé todo el diff desde `0a19f1f` contra el plan sellado (ronda 2). La revisión anterior no dejó ítems pendientes, y no encontré ninguno nuevo que corregir.

**Tarea 1: guardia, test y workflow**
- Los dos scripts nuevos, `.github/scripts/guardia-runs-on.sh` y `.github/scripts/guardia-runs-on.test.sh`, son idénticos al plan y tienen permiso de ejecución (`100755`).
- `.github/workflows/guardia-runner.yml` también es idéntico al plan. Es un archivo de configuración y no necesita permiso de ejecución.
- El test prueba de verdad el comportamiento con 8 casos:
  - con Dependabot dentro de `runs-on`: en una línea, con `triggering_actor`, en bloque de varias líneas y en una carpeta extra de plantillas;
  - con Dependabot fuera de `runs-on`: en un `if:`, en un comentario y en un `run:` (no debe dar falso positivo);
  - sin ningún workflow.
- La salida en rojo registrada señala exactamente `ci.yml:41` y `secretos.yml:30`, las dos líneas del diagnóstico.
- Seguridad del workflow nuevo: solo pide `contents: read`, el checkout está fijado por SHA con su versión en comentario (`# v7.0.1`), usa `persist-credentials: false` y ningún `run:` mete valores de contexto en el comando. Cumple `tests/test_workflows.py`.

**Tarea 2: Dependabot sigue `RUNNER_CI`**
- `ci.yml:41` y `secretos.yml:30` cambian `(vars.RUNNER_CI == 'xeon' || github.actor == 'dependabot[bot]')` por `vars.RUNNER_CI == 'xeon'`. El resto de la expresión no cambia, incluida la condición que manda siempre a GitHub las PR desde forks.
- El comentario de `ci.yml:34-35` ahora dice la verdad: Dependabot sigue `RUNNER_CI` y ya no va al Xeon, que está apagado desde el 2-dic-2026. Conserva lo de los forks y cómo volver a GitHub.
- El comentario de `secretos.yml` no mencionaba a Dependabot y sigue siendo correcto.
- No hay `CHANGELOG.md` en el repo y no se creó ninguno, como pide el plan.

**Evidencia y alcance**
- `verificacion.txt` trae todos los comandos del plan con el texto exacto, el código de salida esperado y salidas coherentes con el diff. Los dos escáneres finales no dan hallazgos y los checks de la PR están en verde.
- Hay una línea «inicio» de la tarea 1 repetida sin su «fin» (líneas 1-2). Parece una corrida interrumpida que se volvió a lanzar, no evidencia editada, así que no bloquea.
- Hay dos commits, con mensajes en español y sin atribución a IA. No toca nada fuera de alcance: ni los `if:` de Dependabot, ni la variable `RUNNER_CI`, ni otros runners o acciones.

VEREDICTO: APROBADO
