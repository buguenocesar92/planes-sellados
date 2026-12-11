# Revisión 2 — compuertas mecánicas
1. Verificación en rojo (tarea 5, exit 2): test "$(git rev-parse HEAD^{tree})" = 2b8010e031dda8e2a76820a2ce81a4f02a0dd882 && test -z "$(git ls-files .superpowers)" && test "$(sha256sum < Makefile | cut -c1-64)" = dbc5764809b7d0f876bb8cea6c98bb12d5ad4cc5d8697e7ddd909a2d8350e551"
VEREDICTO: CAMBIOS
