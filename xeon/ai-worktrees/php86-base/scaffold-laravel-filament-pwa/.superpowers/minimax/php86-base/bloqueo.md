# Bloqueo parcial: candados de sincronía del lock

Revisión 1, ítem 1: al restaurar `composer.lock` a `81b1df6` (sin tocar lock ni tests) fallan dos candados:

- `Tests\Generador\ElProyectoGeneradoTraePwaYTiempoRealTest`
- `Tests\Generador\UsarPaqueteCompartidoNoDuplicaRepositoriosTest`

Causa: `composer.json` exige `predis/predis` (Tarea 4.1) y el plan prohíbe regenerar el lock. Es el efecto esperado del plan.
Salida completa en `verificacion.txt` (corridas «rama» y «81b1df6 + predis con el lock intacto»: mismos 2 fallos).
Se resuelve regenerando el lock tras traer la rama de dev-48. Sin fallos nuevos respecto de la base.
