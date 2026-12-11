# hefesto-laravel-onboarding — calidad-onboarding-r2 (2-dic-2026)

**Estado:** APROBADO. Codex dio la aprobación provisional por zona sensible y Claude (opus) la confirmó. PR #5 contra `main`, head `4565e15`, con CI verde: Pest, PHPStan, Pint y audit en PHP 8.3, 8.4 y 8.5.

## Qué entra
- **Lista blanca de pre-acciones:** se valida en el modelo, en el formulario (solo si el valor cambió) y en el API, este último también para filas heredadas.
- **Saneo de datos:** una migración limpia las pre-acciones existentes, con respaldo y un `down()` exacto.
- **Módulo JS opcional:** vuelve a validar la pre-acción en el navegador antes de ejecutarla.
- **Permisos:** resetear el progreso de otra persona exige permiso de edición, no de lectura.
- **Correcciones de la revisión 1:** documentación corregida y botón con `type`.

## Por qué r2
Una verificación con `carga-segura` quedó interrumpida, lo que deja un «inicio sin fin» que bloquea la compuerta. La evidencia se rehízo desde cero en un slug nuevo.

## Riesgos pendientes
- El CI no corre el test de Node `tests/js/pre-accion.test.mjs`.
- La migración de saneo no se probó contra datos reales.
