# Revisión 2 — compuertas mecánicas
1. Verificación en rojo (tarea final, exit 1): M2=$(sed -n "s/^M2=//p" .superpowers/minimax/mejora-primer-uso-r4/reporte.md | tail -n1); test -n "$M2" || exit 2; T=$(mktemp -d "$HOME/.cache/r4-escaneo.XXXXXX"); git diff --name-only --diff-filter=d "$M2" HEAD | while read -r f; do mkdir -p "$T/$(dirname "$f")"; cp "$f" "$T/$f"; done; red-team-fuzzer "$T"; r1=$?; universal-pattern-detector --with-semgrep "$T"; r2=$?; rm -rf "$T"; test $r1 -eq 0 && test $r2 -eq 0
VEREDICTO: CAMBIOS
