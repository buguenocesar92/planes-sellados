# vault2fa-ci-bats (10-dic)

- Causa: `.github/workflows/ci.yml:51` llamaba a `bats --version` en el mismo paso que escribe en `$GITHUB_PATH` (rige desde el paso siguiente) → 127.
- Arreglo: `"$RUNNER_TEMP/bats/bin/bats" --version`; bats sigue fijado por etiqueta v1.13.0 + sha 3bca150e.
- Prueba: dos tests en `tests/test_ci.py` (ningún `bats` por nombre en el bloque `run:` del paso que agrega su directorio; la ruta llamada coincide con el prefijo de `install.sh`). Rojo `failures=2`, mutación cae, ruff y actionlint 0.
- Commit `ba08721`, revisión Opus APROBADO, push a la PR #1; CI verde (run 48642558576). Sin merge: toca CI.
