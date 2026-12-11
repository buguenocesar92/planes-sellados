# Revisión 2 — compuertas mecánicas
1. Verificación interrumpida (tarea final): ~/bin/carga-segura pb-suite -- docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest
2. Verificación interrumpida (tarea final): ~/bin/carga-segura pb-stan -- docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G
3. Verificación interrumpida (tarea final): ~/bin/carga-segura pb-stan -- docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G
4. Verificación interrumpida (tarea final): ~/bin/carga-segura pb-suite -- docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest
5. Verificación interrumpida (tarea final): ~/bin/carga-segura pb-stan -- docker compose exec -T app ./vendor/bin/phpstan analyse --memory-limit=2G
6. Verificación en rojo (tarea 2, exit 2): docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature/Contenido
7. Tarea 2 sin verificación en verde.
VEREDICTO: CAMBIOS
