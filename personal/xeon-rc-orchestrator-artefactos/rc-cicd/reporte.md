# Reporte de construcción rc-cicd

Commits (locales, sin push):
- b924b1e Tarea 1 — `.github/workflows/ci.yml`, `tests/test_ci_workflow.py`
- 723c0b8 Tarea 2 — `scripts/cd-desplegar.sh`, `tests/test_cd.py`
- e7274fb Tarea 3 — `deploy/xeon-rc-orchestrator-cd.service.in`, `deploy/xeon-rc-orchestrator-cd.timer`,
  `install.sh`, `tests/test_install.py`, `tests/test_cd_units.py`
- 76e0924 Tarea 4 — `README.md` (sección «CI/CD»)

Verificación final (en `verificacion.txt`, con código de salida): `uv run pytest -q` 283 passed; `ruff` limpio;
`shellcheck install.sh scripts/*.sh termux/*.sh` limpio; `red-team-fuzzer` y `universal-pattern-detector` sin hallazgos.

## Desvíos respecto del plan

1. `tests/test_cd.py`: el test literal del plan tiene 5 líneas de más de 110 columnas y `ruff check .` (criterio de
   aceptación) falla con E501. Se partieron esas líneas sin cambiar ninguna aserción ni el contenido de los dobles
   (la aserción compuesta de `test_dirty_tree_postpones` quedó en dos `assert`). El rojo de la tarea 2 se registró
   con el texto literal, antes del reflujo.
2. Tarea 4 no trae test en el plan: el rojo/verde registrado es un `grep` del encabezado `## CI/CD`.

## Observaciones para el arquitecto (no corregidas: el plan las fija literalmente)

- `bash -n install.sh scripts/*.sh termux/*.sh` solo comprueba la sintaxis de `install.sh`: bash toma el primer
  archivo como script y el resto como argumentos posicionales. El test exige esa cadena literal. La cobertura real de
  los demás scripts la da `shellcheck`, que en el runner se omite si no hay sudo. Arreglo sugerido: un `for`.
- `universal-pattern-detector --base develop` reportó «0 archivos analizados» (el fuzzer sí vio 12): su filtro de
  extensiones no parece cubrir `.sh`/`.yml`/`.py` de tests; el resultado «sin hallazgos» de esa herramienta no dice nada.
- El CD corre `install.sh` dentro de la unidad `xeon-rc-orchestrator-cd.service`; `install.sh` hace `daemon-reload` y
  `enable --now` del propio timer desde ahí. Es idempotente, pero no se probó contra systemd real (fuera de alcance).
- No se ejecutaron el CD ni `install.sh` reales, ni se validó el workflow en GitHub (sin push).
