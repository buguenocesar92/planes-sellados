# Revisión 1 — compuertas mecánicas
1. Verificación en rojo (tarea final, exit 1): ~/bin/carga-segura obs-phpstan -- ./vendor/bin/phpstan analyse --memory-limit=2G --no-progress app/Support/Observability app/Jobs app/Console/Commands/Smoke.php app/Http/Middleware/MedirHttp.php app/Http/Middleware/SoloRedDeMetricas.php app/Http/Controllers/MetricasController.php
VEREDICTO: CAMBIOS
