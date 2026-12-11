# Revisión 2 — compuertas mecánicas
1. Verificación en rojo (tarea 1, exit 1): docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest tests/Feature --filter="Filament|Panel|Shield|Policies|Roles|Login|Mfa"
2. Verificación en rojo (tarea final, exit 1): ~/bin/carga-segura pb-suite -- docker compose exec -T -e DB_DATABASE=sistema_test app php -d memory_limit=1G ./vendor/bin/pest
3. Tarea 1 sin verificación en verde.
VEREDICTO: CAMBIOS
