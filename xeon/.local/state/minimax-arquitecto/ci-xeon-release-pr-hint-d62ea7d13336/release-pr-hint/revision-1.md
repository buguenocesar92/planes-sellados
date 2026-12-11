# Revisión 1 — compuertas mecánicas
1. Verificación interrumpida (tarea final): bats tests/ && shellcheck_delta(){ f="$1"; diff <(git show b3d7528:$f | shellcheck -S warning -f gcc - 2>&1 | sed -E "s/^[^:]+:[0-9]+:[0-9]+: //" | sort) <(shellcheck -S warning -f gcc "$f" 2>&1 | sed -E "s/^[^:]+:[0-9]+:[0-9]+: //" | sort); }; for f in release-main.sh tren.sh paso-cve.sh cved-merge-release.sh; do shellcheck_delta "$f" || { echo "SHELLCHECK: hay avisos nuevos en $f"; shellcheck -S warning "$f"; exit 1; }; done; echo "shellcheck: sin avisos nuevos respecto de b3d7528" && red-team-fuzzer . && universal-pattern-detector --with-semgrep .
2. Falta el escáner red-team-fuzzer con salida 0.
3. Falta el escáner universal-pattern-detector con salida 0.
VEREDICTO: CAMBIOS
