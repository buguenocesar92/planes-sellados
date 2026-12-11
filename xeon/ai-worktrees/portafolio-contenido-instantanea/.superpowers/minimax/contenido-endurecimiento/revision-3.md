# Revisión 3 — compuertas mecánicas
1. Verificación interrumpida (tarea final): D=$(mktemp -d)/inst && node scripts/instantanea-demo.mjs "$D" && CONTENIDO_DIR="$D" CONTENIDO_CLAVE_PUBLICA="$D.pub.pem" CONTENIDO_EXIGIR=true ~/bin/carga-segura pci-build2 -- npm run build
VEREDICTO: CAMBIOS
