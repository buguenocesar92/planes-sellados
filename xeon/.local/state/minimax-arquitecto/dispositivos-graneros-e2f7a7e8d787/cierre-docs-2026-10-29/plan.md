# Plan: cierre de rama, doc de la migración (dispositivos-graneros, 2026-10-29)

## Diagnóstico
Revisión de cierre: `docs/migraciones/2026-10-29-seudonimizar-correos-del-registro-de-accesos.sql.txt`:
1. El conteo de control dice que después "debe dar 0", pero las filas omitidas por tipo (incluidas `cuenta: null` que escribía el listener viejo; `JSON_EXTRACT` de un null JSON no es SQL NULL) siguen ahí.
2. Dice a la vez "sin ventana de mantenimiento" y "correr en ventana controlada".

## Tarea 1
- Corregir el conteo de control (que cuente solo `cuenta` de tipo string no vacío, p. ej. con `JSON_TYPE(JSON_EXTRACT(properties,'$.cuenta')) = 'STRING'`, y explique que las omitidas por tipo quedan a propósito) y dejar una sola indicación: ventana controlada. Solo documentación.

## Verificación
Pint y PHPStan nivel 8 si se tocó PHP; Pest de los archivos tocados si existe test relacionado (MariaDB desechable con PID en el nombre, detenida al terminar). `verificacion.txt` con `tee -a` y `echo "EXIT=$?"`. Commit `git commit --only -- <rutas>`, en español, sin atribución a IA. No toques `.githooks/` ni symlinks versionados.

## Fuera de alcance
Código, `.githooks/strix-guard.sha256` (cambio ajeno sin commitear: no tocar), publicar.

PLAN_LISTO
