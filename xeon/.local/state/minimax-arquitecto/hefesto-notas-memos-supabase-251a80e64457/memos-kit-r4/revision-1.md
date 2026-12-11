# Revisión 1 — compuertas mecánicas
1. Verificación interrumpida (tarea final): set -o pipefail; t=$(mktemp) && bats --tap tests/ | tee "$t" && ! grep -qE "^ok [0-9]+ .* # skip" "$t" && grep -qE "^ok [0-9]+ " "$t" && taskset -c 0-3 actionlint .github/workflows/ci.yml && mapfile -t f < <(find scripts ops tests -type f \( -name "*.sh" -o -name "*.bash" \)) && shellcheck -S style -x "${f[@]}" && python3 -m compileall -q scripts && red-team-fuzzer . && universal-pattern-detector --with-semgrep . && gitleaks detect --source . --no-banner --redact --config .gitleaks.toml
2. Falta el escáner red-team-fuzzer con salida 0.
3. Falta el escáner universal-pattern-detector con salida 0.
VEREDICTO: CAMBIOS
