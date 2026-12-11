# Revisión 1 — compuertas mecánicas
1. Verificación interrumpida (tarea final): ~/bin/carga-segura inv-e -- docker run --rm --user "$(id -u):$(id -g)" --entrypoint "" -v "$PWD:/app" -w /app -e HOME=/tmp inventario-graneros-app php -d memory_limit=2G ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress
VEREDICTO: CAMBIOS
