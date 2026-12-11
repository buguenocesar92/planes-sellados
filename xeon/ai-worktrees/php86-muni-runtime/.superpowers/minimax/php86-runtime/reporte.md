# Reporte php86-runtime

## Tarea 1 — completada
- Commit: f98790a "Añade el target php86 de evaluación al bake de la base"
- Archivo tocado: docker/base/docker-bake.hcl (+19 líneas, solo al final; grupo default intacto: php85, php84).
- Rojo: `grep -c 'target "php86"'` → 0; `bake --print php86` → `failed to find target php86`.
- Verde: grep → 1; `bake --print php86` → exit 0 con tags `ghcr.io/muni-graneros/muni-php-runtime:1.13.6-php8.6-local` y los dos args de FrankenPHP 1.13.6 / PHP 8.6.0.
- Salida completa en verificacion.txt.

## Pendiente / notas
- No se ejecutó `php artisan test` (ImagenBaseTest): el plan no lo pide y su aserción sobre targets (`target "php85"`/`"php84"` con dos args) no cambia con el añadido. No se verificó con Docker que la imagen se construya (no se pidió; sin push ni build).
- Las etiquetas de PHP 8.6 no tienen digest; el target está fuera de `default` a propósito.
