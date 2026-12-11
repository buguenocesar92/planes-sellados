# Revisión 1 — compuertas mecánicas
1. Verificación interrumpida (tarea final): TEST_AISLADO_DB=scaffold-laravel-filament-pwa-app-mariadb TEST_AISLADO_IMAGEN=scaffold-laravel-filament-pwa-app:latest tools/dev/test-aislado.sh frankenphp_cve tests/Feature/HigieneDeDespliegueTest.php tests/Feature/CandadosDelEcosistemaTest.php && ./vendor/bin/pint --test && git diff --check origin/develop && red-team-fuzzer . && universal-pattern-detector --with-semgrep .
2. Verificación en rojo (tarea 1, exit 2): TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh frankenphp-cve tests/Feature/HigieneDeDespliegueTest.php --filter="fijada por digest"
3. Verificación en rojo (tarea 2, exit 2): TEST_AISLADO_IMAGEN=hefesto-php-runtime:local tools/dev/test-aislado.sh frankenphp-cve tests/Feature/HigieneDeDespliegueTest.php
VEREDICTO: CAMBIOS
