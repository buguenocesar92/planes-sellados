Revisé todo el diff desde 11e1333 comparándolo con el plan sellado rc-cicd3. No encontré nada que corregir. La revisión anterior aprobó sin ítems, así que no hay pendientes que arrastrar.

**Tarea 1, comprobada en el diff y en el archivo actual:**
- **Runner fijo al Xeon:** `.github/workflows/ci.yml:40` usa `runs-on: [self-hosted, xeon-ci]` y el interruptor que caía a `ubuntu-latest` ya no está.
- **Forks fuera:** `ci.yml:39` agrega el `if` exacto que pide el plan, así que una PR desde un fork no corre ni en el Xeon ni en GitHub.
- **Comentario de cabecera:** `ci.yml:3-7` explica la política, que `RUNNER_CI=xeon` queda solo como marca para el despachador y por qué se descartan los forks.
- **Tests:** `tests/test_ci_workflow.py:6-10` tiene `test_workflow_runs_only_on_xeon` con las tres aserciones del plan. `RUNS_ON` se eliminó. El test antiguo pasó a llamarse `test_workflow_least_privilege` y sigue revisando permisos, SHAs y `persist-credentials`.
- **README (CI/CD):** dice que el CI corre solo en las VMs del Xeon, sin respaldo a GitHub, y que las PR de forks no corren.

**Verificaciones según `verificacion.txt` (las corrió MiniMax, no yo):**
- **Rojo creíble:** el fallo es la primera aserción contra el `ci.yml` anterior, que todavía tenía el comentario «Interruptor RUNNER_CI». Cuadra con el diff.
- **Verde:** 5 tests pasan en la tarea 1; la suite completa pasa con 306 y `ruff` queda limpio.
- **Escáneres:** `red-team-fuzzer` y `universal-pattern-detector` dan 0 hallazgos.
- **Detalle menor, no bloquea:** `universal-pattern-detector` dice «0 archivos analizados» y `red-team-fuzzer` dice 17, ambos contra la misma base. Lo más probable es que excluya tests y YAML, pero no lo verifiqué.

**Commits, alcance y seguridad:** son dos, en español y sin atribución a IA. Solo tocan `ci.yml`, `README.md`, el test y el archivo de evidencia, todo dentro de lo que pide el plan. No hay secretos y los permisos siguen en `contents: read` con las acciones fijadas por SHA.

VEREDICTO: APROBADO
