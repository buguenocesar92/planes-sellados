Revisión completada contra [plan.md](file:///home/cesar/.local/state/minimax-arquitecto/xeon-monitor-a608c1cad533/monitor-cicd/plan.md) y [revision-3.md](file:///home/cesar/.local/state/minimax-arquitecto/xeon-monitor-a608c1cad533/monitor-cicd/revision-3.md), contrastando [diff.patch](file:///home/cesar/.local/state/minimax-arquitecto/xeon-monitor-a608c1cad533/monitor-cicd/diff.patch), [log.txt](file:///home/cesar/.local/state/minimax-arquitecto/xeon-monitor-a608c1cad533/monitor-cicd/log.txt) y [verificacion.txt](file:///home/cesar/xeon-monitor/.superpowers/minimax/monitor-cicd/verificacion.txt).

### Verificación de hallazgos previos y criterios del plan

1. **Corrección de [revision-3.md](file:///home/cesar/.local/state/minimax-arquitecto/xeon-monitor-a608c1cad533/monitor-cicd/revision-3.md) ([README.md](file:///home/cesar/xeon-monitor/README.md#L65-L71)):**
   - La sección `## CI y despliegue` ahora tiene 6 líneas de contenido (dentro del rango 5–10), coincide literalmente con el bloque especificado en el plan, conserva CI Xeon (`buguenocesar92`, `xeon-ci`), fallback `ubuntu-latest`, `pytest`, despliegue solo en verde, instalación, pausa y `$CD_ESTADO/desplegado`, sin alterar el resto del archivo.
   - `test_readme_ci_y_despliegue_cabe_en_diez_lineas` ([test_cicd.py](file:///home/cesar/xeon-monitor/tests/test_cicd.py#L253-L267)) falló antes del cambio y pasó tras aplicarlo ([verificacion.txt](file:///home/cesar/xeon-monitor/.superpowers/minimax/monitor-cicd/verificacion.txt#L443-L472)).

2. **Tarea 1 — Workflow de CI ([ci.yml](file:///home/cesar/xeon-monitor/.github/workflows/ci.yml#L1-L36), [requirements-dev.txt](file:///home/cesar/xeon-monitor/requirements-dev.txt#L1-L3)):**
   - Mantiene `workflow_dispatch`, `push`/`pull_request` sobre `main`, `permissions: contents: read`, `runs-on` con `&&` literal (sin entidades HTML) restringiendo `xeon-ci` a `RUNNER_CI == 'xeon'` y PRs del mismo repositorio, `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1`, `.venv`, `pytest`, `bash -n scripts/cd-desplegar.sh` y `docker build`, sin `secrets.` ni `pull_request_target`, ni interpolaciones `${{ }}` en `run:`.
   - `PyYAML==6.0.2` añadido en [requirements-dev.txt](file:///home/cesar/xeon-monitor/requirements-dev.txt#L3) y `test_workflow_ci` ([test_cicd.py](file:///home/cesar/xeon-monitor/tests/test_cicd.py#L218-L242)) valida con `yaml.safe_load`.

3. **Tarea 2 — CD y pruebas de contrato ([cd-desplegar.sh](file:///home/cesar/xeon-monitor/scripts/cd-desplegar.sh#L1-L117), [test_cicd.py](file:///home/cesar/xeon-monitor/tests/test_cicd.py#L21-L216), unidades systemd):**
   - [cd-desplegar.sh](file:///home/cesar/xeon-monitor/scripts/cd-desplegar.sh) conserva exactamente la consulta `gh auth token` + `GH_TOKEN="$tok" gh api` (sin filtrar ni exportar el token), el `sleep` solo cuando `intento < CD_INTENTOS`, y `docker compose -f "$CD_REPO/docker-compose.yml" --project-directory "$CD_REPO" up -d --build`.
   - La fixture `cd` ([test_cicd.py](file:///home/cesar/xeon-monitor/tests/test_cicd.py#L21-L65)) omite `CD_REPO` del `env` (probando el cálculo por `BASH_SOURCE`), usa `>>` real en los stubs configurables (`FETCH`, `GH_AUTH`, `GH_API`, `sleep`) y token generado por `uuid`.
   - Incorpora `test_fetch_falla_sin_aviso`, `test_gh_falla_sin_aviso` (`GH_AUTH`, `GH_API`), `test_no_duerme_despues_del_ultimo_intento`, y las comprobaciones reforzadas en `test_consulta_ci_con_la_cuenta_personal` (sin token en `log`, `stdout` ni `stderr`) y `test_despliega_si_ci_verde`.
   - Unidades [xeon-monitor-cd.service](file:///home/cesar/xeon-monitor/deploy/systemd/xeon-monitor-cd.service) y [xeon-monitor-cd.timer](file:///home/cesar/xeon-monitor/deploy/systemd/xeon-monitor-cd.timer) intactas.

4. **Verificaciones y alcance:**
   - [verificacion.txt](file:///home/cesar/xeon-monitor/.superpowers/minimax/monitor-cicd/verificacion.txt#L434-L504) registra `21 passed` en `tests/test_cicd.py` antes de Tarea 3, `100 passed` en la suite completa tras Tarea 3 (incluyendo `test_script_ejecutable_y_sintaxis` que ejecuta `bash -n`), `shellcheck scripts/cd-desplegar.sh` con salida `0` y sin hallazgos en `red-team-fuzzer` ni `universal-pattern-detector`.
   - Sin cambios en archivos fuera de alcance (`app/`, `docker-compose.yml`, `Dockerfile`, `scripts/generar-env.sh`, credenciales) ni secretos expuestos en el código.

VEREDICTO: APROBADO
