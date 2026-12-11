# Revisión 2 — compuertas mecánicas
1. Verificación en rojo (tarea 2, exit 1): test "$(grep -rnw 1402 --exclude-dir={vendor,node_modules,.git,build,storage} -I . | grep -v "^./CHANGELOG.md:" | grep -v "defectos-encontrados.md\|PENDIENTE.md" | wc -l)" = 0
2. Verificación en rojo (tarea 2, exit 1): test "$(git grep -nIw 1402 -- . ':!CHANGELOG.md' ':!docs/manual/funcional/defectos-encontrados.md' ':!docs/PENDIENTE.md' | wc -l)" = 0
VEREDICTO: CAMBIOS
