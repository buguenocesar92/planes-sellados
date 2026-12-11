# Revisión 1 — compuertas mecánicas
1. Verificación en rojo (tarea 1, exit 1): bash -c "out=\$(~/bin/carga-segura cfd2-firma-develop-motivo -- php -d memory_limit=1G vendor/bin/pest tests/Generador/Contrato/FirmaVectoresTest.php 2>&1); echo \"\$out\" | grep -qE \"FAILED.*los archivos de firma que lee la app solo traen las funciones\" && echo \"\$out\" | grep -qE \"Tests:[[:space:]]+1 failed\""
2. Verificación en rojo (tarea 5, exit 1): bash -c "out=\$(~/bin/carga-segura cfd2-astro5-motivo -- php -d memory_limit=1G vendor/bin/pest tests/Generador/FrontendAstroReactTest.php 2>&1); echo \"\$out\" | grep -qE \"FAILED.*el contrato del webhook CMS declara las respuestas\" && echo \"\$out\" | grep -qE \"Tests:[[:space:]]+1 failed\""
VEREDICTO: CAMBIOS
