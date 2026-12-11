# Reporte r2

- T1: `tests/Feature/Seguridad/MenuDeTokensHeadlessTest.php` pasó sin cambiar código (commit 78b9140). Pest exit 0 con 2 warnings de entorno (falta /app/.env en el contenedor), no de la prueba.
- T2: comando con `--actor` obligatorio, bitácora de emisión/revocación (commit 66ce637).
- Usos de `hefesto:api-token` actualizados con `--actor`: `tests/Feature/HeadlessApiAutoEndpointsTest.php`, `README.md`, `docs/ARQUITECTURA-HEADLESS-ASTRO-CLI-ANYTHING.md` (se quitó `--expires-days=90` y se documentó la atribución declarada), `docs/OBSERVABILIDAD.md`. `schemas/openapi/headless-v1.json:156` solo nombra el comando en una descripción; sin cambio.
- `tests/Feature/ObservabilidadTest.php` existe: comando de la verificación final sin cambios.
- Verificación final: pest, phpstan, pint, red-team-fuzzer y universal-pattern-detector con exit 0 (este último avisa Long Method en `revokeToken`, 55 líneas, sin fallo); árbol limpio.
